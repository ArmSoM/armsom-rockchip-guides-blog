---
title: 'Développer sur NPU ArmSoM : RKNN2 et RKNN3 pour RK3588, RK3576 et RK3572'
description: 'Préparez vos projets Sige7, CM5 et Zero5 : choix RKNN2/RKNN3, déploiement YOLO, Android JNI, zéro copie et LLM local sur RK3572.'
evidence_label: Référence de plateforme
excerpt: 'Préparez vos projets Sige7, CM5 et Zero5 : choix RKNN2/RKNN3, déploiement YOLO, Android JNI, zéro copie et LLM local sur RK3572.'
translation_key: rockchip-npu-rknn2-rknn3-getting-started
slug: rockchip-npu-rknn2-rknn3-getting-started
lang: fr
date: '2026-11-17'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- RKNN2
- RKNN3
- RK3588
- RK3576
- RK3572
- NPU
- Android
- ArmSoM
- Zero5
content_type: platform-reference
image: /assets/npu-rknn2-rknn3/route-en.webp
social_image: /assets/npu-rknn2-rknn3/route-en.webp
social_image_alt: RKNN2 pour RK3588 et RK3576 ; RKNN3 pour RK3572
last_modified_at: '2026-12-01'
---

**Choisissez la pile logicielle selon la puce qui exécutera réellement l’inférence : RK3588/RK3588S et RK3576 utilisent RKNN-Toolkit2 ; RK3572 utilise RKNN3-Toolkit.** Lorsqu’un hôte RK3588 est relié à un coprocesseur RK1820/RK1828, RKNN3 pilote cet accélérateur externe. Le NPU intégré à l’hôte reste sur RKNN2.

Pour les appareils compacts d’IA embarquée, ArmSoM développe **Zero5** autour du RK3572, avec un format de carte de type Raspberry Pi Zero. Le parcours RKNN3 présenté ici permet aussi de préparer les modèles et les applications destinés à Zero5.

Ce guide suit un ordre pratique : choisir la pile, inspecter la carte, créer un environnement isolé, exécuter un modèle de référence, puis l’intégrer à une application. Il prend pour référence RKNN-Toolkit2 2.5.0 et RKNN3-Toolkit 1.2.0. Les commandes côté hôte supposent Ubuntu x86_64 et Python 3.10.

> Périmètre : guide de plateforme pour les développeurs utilisant des produits RK3588 tels que Sige7, AIM7 et LM7, ou RK3576 tels que CM5 et Sige5. La partie RK3572 s’appuie sur le SDK officiel. Vérifiez séparément l’image système, le pilote du noyau et le Runtime de votre carte. Cet article a été confronté à la documentation et aux exemples de code ; il ne rapporte pas de mesure d’inférence réalisée sur du matériel ArmSoM et ne présente pas les mesures d’un tiers comme des résultats ArmSoM.

![Choisir RKNN2 ou RKNN3 selon la puce qui exécute l’inférence](/assets/npu-rknn2-rknn3/route-en.svg)

## 1. Choisir la pile avant d’installer les paquets

| Composant | Parcours RKNN2 | Parcours RKNN3 |
| --- | --- | --- |
| Cibles principales de cet article | RK3588/RK3588S et RK3576 ; la liste officielle comprend aussi RK3566/3568, RK3562, certaines familles RV et RK2118 | RK3572 ; RK1820/RK1828 fonctionnent comme coprocesseurs |
| Outil de conversion sur PC | RKNN-Toolkit2 | RKNN3-Toolkit |
| Bibliothèques Runtime | `librknnrt.so` | `librknn3_api.so` ; l’exécution native sur RK3572 fait aussi intervenir `librknn3_api_native.so` |
| Débogage avec carte connectée | `rknn_server` | `rknn3-server` pour RK3572 ; `rknn3_transfer_proxy` pour la communication avec RK182X |
| Python sur la carte | RKNN-Toolkit-Lite2 | RKNN3-Toolkit Lite |
| Fichiers utilisés ci-dessous | `.rknn` | `.rknn` et son fichier `.weight` correspondant |
| Grands modèles de langage | SDK RKNN-LLM distinct | Parcours LLM de RKNN3 et `rkllm3-server` ; la prise en charge du modèle et de la plateforme reste à vérifier |

Les exemples des deux outils peuvent contenir `from rknn.api import RKNN`. **Une instruction d’importation ou une extension identique ne prouve aucune compatibilité entre formats de modèles ou Runtime.** Changer de famille de Toolkit ou de puce cible exige une nouvelle conversion depuis le modèle source. Renommer un fichier `.rknn` ne constitue pas une migration. Consultez les listes propres à chaque version : [RKNN2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) et [RKNN3](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191).

| Produits ArmSoM pour démarrer | Pile du NPU intégré | Vérifications du projet |
| --- | --- | --- |
| [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7), [LM7](https://www.armsom.org/lm7) | RK3588 → RKNN2 | Carte ou carte porteuse, alimentation, refroidissement, image système et pilote |
| [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5) | RK3576 → RKNN2 | Révision du module et de la carte porteuse, entrée caméra, SDK et interface de déploiement |
| [Projet ArmSoM Zero5](/fr/articles/rockchip-rk3572-armsom-zero-preview/) | RK3572 → RKNN3 | Préparation de projets d’IA compacte ; configurations et systèmes pris en charge à confirmer dans la documentation produit définitive |

Pour les caractéristiques des produits, consultez les documentations [Sige7](https://docs.armsom.org/armsom-sige7) et [CM5](https://docs.armsom.org/armsom-cm5). Si une image RK3588 contient `librknn3_api.so`, vérifiez si cette bibliothèque sert à un RK182X externe. Sa présence ne change pas la famille logicielle du NPU intégré.

## 2. Distinguer conversion, évaluation connectée et déploiement

![Trois étapes : conversion du modèle, évaluation connectée et déploiement sur la carte](/assets/npu-rknn2-rknn3/workflow-en.svg)

| Étape | Lieu d’exécution | Résultat attendu |
| --- | --- | --- |
| Conversion | Environnement PC du Toolkit choisi | Plateforme cible, format d’entrée, prétraitement, données de calibration et modèle exporté |
| Évaluation connectée | PC et carte de développement | Validation des sorties sur la cible réelle, avec les composants de communication adaptés |
| Déploiement autonome | Runtime/C++ ou Lite Python sur la carte | L’application gère le chargement du modèle, les entrées, les sorties et la durée de vie des ressources |

`rknn_server` est le proxy de débogage connecté de RKNN2, pas l’application finale. Une application C/C++ autonome appelle directement le Runtime. L’absence d’un service permanent de débogage PC ne suffit donc pas à conclure à un échec du déploiement. RKNN3 distingue également l’exécution connectée de l’exécution locale.

Commencez avec une image d’entrée fixe. Ajoutez ensuite la caméra, le décodeur, les requêtes réseau et les threads. Cette progression sépare les erreurs de modèle des problèmes d’acquisition, d’ordre des couleurs, de redimensionnement et de copies mémoire.

## 3. Inspecter d’abord la carte Android

Exécutez ces vérifications en lecture seule depuis l’hôte de développement. Pour une carte Linux, inspectez les emplacements correspondants sous `/usr/lib` et `/usr/bin` via SSH : les chemins Android sous `/vendor` ne sont pas des chemins Linux universels.

```bash
adb devices
adb shell getprop ro.board.platform
adb shell uname -m
adb shell 'ls -l /vendor/lib64/librknn* /vendor/bin/rknn* /dev/rknpu* /dev/dri/renderD*'
adb shell 'cat /sys/kernel/debug/rknpu/version'
```

La dernière commande peut échouer si debugfs n’est pas monté, si les droits sont insuffisants ou si le BSP utilise un autre chemin. Le nœud du périphérique ne porte pas nécessairement le nom `/dev/rknpu` ni un numéro `renderD` particulier. Croisez les journaux du pilote, la documentation du firmware et les périphériques réellement présents. L’absence d’un chemin supposé ne prouve pas l’absence du NPU.

Consignez la révision de la carte et de sa porteuse, l’origine de l’image, le noyau et les versions du pilote NPU, du Runtime et du Toolkit. Privilégiez les composants fournis dans une même version du SDK. En cas de mélange, consultez les règles de compatibilité au lieu de considérer l’égalité des numéros de version comme une obligation universelle.

## 4. RK3588 / RK3576 : parcours de référence RKNN2

### 4.1 Préparer les dépôts et l’environnement Python

Placez les dépôts officiels [Toolkit2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) et [Model Zoo](https://github.com/airockchip/rknn_model_zoo/tree/837db8e992815ff8647eadb709f07067f4bc3a71), ou les répertoires complets équivalents du SDK, dans `~/Projects/rknn-toolkit2` et `~/Projects/rknn_model_zoo`. Si vous disposez déjà du SDK correspondant, inutile de les télécharger à nouveau. Python 3.10 et la prise en charge de venv doivent être installés.

```bash
python3.10 -m venv ~/venvs/armsom-rknn2
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn-toolkit2/rknn-toolkit2
python -m pip install -r packages/x86_64/requirements_cp310.txt
python -m pip install packages/x86_64/rknn_toolkit2-2.5.0-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn-toolkit2'))"
```

Installez les dépendances de la version avant le wheel correspondant. Un paquet `cp310` ne vise pas Python 3.8, et un wheel pour hôte x86_64 n’est pas un paquet pour carte aarch64. Les exemples utilisent venv ; Conda permet aussi de séparer les environnements.

### 4.2 Démarrer rknn_server lorsque le débogage connecté le nécessite

Vérifiez d’abord si le firmware fournit déjà un service actif. S’il manque et si l’image de développement permet l’accès au NPU depuis le shell, copiez le binaire Android arm64 du SDK dans un répertoire temporaire. Lancez-le au premier plan dans un terminal distinct pour conserver les erreurs visibles :

```bash
cd ~/Projects/rknn-toolkit2
adb push rknpu2/runtime/Android/rknn_server/arm64/rknn_server /data/local/tmp/rknn_server
adb shell 'chmod +x /data/local/tmp/rknn_server'
adb shell /data/local/tmp/rknn_server
```

Gardez ce terminal ouvert et lancez l’inférence PC depuis un autre. Un répertoire temporaire ne résout ni les bibliothèques manquantes, ni les droits sur le périphérique, ni la politique SELinux. Identifiez la couche en cause. En production, intégrez les composants et leur démarrage dans la construction du BSP ; l’écriture dans une partition `/vendor` en lecture seule ou la désactivation de la sécurité ne doivent pas devenir des procédures d’installation ordinaires.

### 4.3 Valider une première cible avec YOLOv5

Cet exemple utilise `yolov5s_relu.onnx` du Model Zoo officiel. Avant la conversion, vérifiez la présence de `datasets/COCO/coco_subset_20.txt` et de toutes les images référencées. Ce petit jeu de calibration constitue un point de départ ; un modèle de production exige des données représentatives. [Exemple et arguments](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5/README.md)

```bash
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn_model_zoo/examples/yolov5/model
bash download_model.sh
cd ../python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_save
```

`i8` active la quantification. `--img_save` convient à un hôte sans affichage, alors que `--img_show` nécessite une interface graphique. Pour le RK3576 de CM5/Sige5, changez **à la fois** la cible de conversion et celle d’inférence, puis utilisez un nom de sortie distinct :

```bash
python convert.py ../model/yolov5s_relu.onnx rk3576 i8 ../model/yolov5s_relu_rk3576.rknn
python yolov5.py --model_path ../model/yolov5s_relu_rk3576.rknn --target rk3576 --img_save
```

La validation comprend une sortie du processus sans erreur, des classes cohérentes avec l’entrée, une image de résultat consultable et la cible/version attendue dans les journaux. Aucun FPS ni temps de latence ArmSoM n’est revendiqué ici. Poursuivez avec le [déploiement C/C++](/fr/articles/rknn-v250-sdk-guide-c-deployment/) ou le [déploiement Lite2 sur carte](/fr/articles/rknn-v250-sdk-guide-lite-deployment/).

### 4.4 Exécuter une application C++ autonome sur la carte

Après l’évaluation connectée, exécutez le même modèle dans la démonstration Android arm64 pour vérifier l’intégration directe du Runtime. Installez un NDK Android et CMake pris en charge par le SDK, puis définissez `ANDROID_NDK_PATH`. Les commandes suivantes s’exécutent sur l’hôte ; la carte doit posséder les pilotes, les bibliothèques et les droits correspondants :

```bash
cd ~/Projects/rknn_model_zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/local/tmp/
adb shell 'cd /data/local/tmp/rknn_yolov5_demo && LD_LIBRARY_PATH=./lib ./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg'
adb pull /data/local/tmp/rknn_yolov5_demo/out.png .
```

Comparez le fichier `out.png` récupéré au résultat précédent : classes, position des cadres et prétraitement. Pour CM5/Sige5, modifiez ensemble la cible de compilation, le répertoire d’installation et le modèle. Changer le nom de la puce tout en conservant un modèle RK3588 ne suffit pas. Déplacez ensuite l’initialisation, l’inférence et le post-traitement vers un thread de travail de l’application.

## 5. RK3572 : un environnement et un modèle RKNN3 distincts

### 5.1 Créer le second environnement Python

Placez [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191) et [RKNN3 Model Zoo](https://github.com/airockchip/rknn3-model-zoo/tree/7f8c7d848448fa14cf16ba359ca98405c8bb94b5) dans `~/Projects/rknn3-toolkit` et `~/Projects/rknn3-model-zoo`. Ignorez la première ligne `deactivate` si aucun venv n’est actif.

```bash
deactivate
python3.10 -m venv ~/venvs/armsom-rknn3
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-toolkit/rknn3-toolkit
python -m pip install -r packages/requirements_cp310-1.2.0.txt
python -m pip install packages/x86_64/rknn3_toolkit-1.2.0-cp310-cp310-manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn3-toolkit'))"
```

Les dépendances Python 3.10 vérifiées imposent `numpy<=1.26.4` pour RKNN2 2.5.0 et `numpy>=2.0` pour RKNN3 1.2.0. Ces versions ne peuvent donc pas partager un environnement. Après l’importation, contrôlez le paquet installé et sa version : un autre module `rknn` ne doit pas être confondu avec le Toolkit voulu.

Les commandes suivantes inspectent les composants Android du mode connecté sur RK3572. Adaptez les chemins au BSP. La démonstration C++ présentée ensuite s’exécute localement et n’utilise pas le service de connexion PC comme application :

```bash
adb shell 'ls -l /vendor/lib64/librknn3_api.so /vendor/lib64/librknn3_api_native.so'
adb shell 'ps -A | grep -E "rknn_server|rknn3-server"'
```

La liste des processus indique seulement si un service fonctionne, pas s’il est compatible. Vérifiez le manifeste du SDK, les journaux de démarrage et les binaires correspondants. Ne supposez pas que chaque `rknn3-server` accepte `-v` uniquement pour afficher sa version. Si l’évaluation PC exige un service absent, vous pouvez lancer temporairement le binaire officiel Android arm64 sur une image de développement qui l’autorise :

```bash
cd ~/Projects/rknn3-toolkit
adb push rknn3-runtime/rknn3-server/Android/arm64-v8a/rknn3-server /data/local/tmp/rknn3-server
adb shell 'chmod +x /data/local/tmp/rknn3-server'
adb shell /data/local/tmp/rknn3-server
```

Laissez ce terminal ouvert pour observer les erreurs. Évitez un second lancement si l’image fournit déjà le service. Les bibliothèques partagées et les droits sur le périphérique restent soumis à la configuration du BSP. L’application C++ autonome appelle directement le Runtime.

### 5.2 Choisir explicitement le modèle YOLOv6 pour RK3572

Le guide officiel 1.2.0 utilise **`yolov6n.onnx`** pour RK3572. Dans le script de téléchargement inspecté, la commande active récupère `yolov6n_rknn3.onnx`, optimisé pour RK182X ; celle du modèle standard est commentée. Exécuter le script sans modification ne suffit donc pas pour obtenir le modèle RK3572. Utilisez l’URL du modèle standard fournie dans ce script :

```bash
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-model-zoo/examples/yolov6/model
wget -O yolov6n.onnx https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov6/yolov6n.onnx
cd ../python
python convert.py ../model/yolov6n.onnx rk3572 i8
ls -lh ../model/yolov6n.rknn ../model/yolov6n.weight
```

Vérifiez que `.rknn` et `.weight` proviennent de la même conversion. Un ancien texte d’aide de `convert.py` ne cite que `rk1820`, mais le guide 1.2.0 documente explicitement `rk3572` et le script transmet cet argument à `target_platform`. [Documents officiels RKNN3](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc) · [Script de conversion inspecté](https://github.com/airockchip/rknn3-model-zoo/blob/7f8c7d848448fa14cf16ba359ca98405c8bb94b5/examples/yolov6/python/convert.py)

### 5.3 Compiler et exécuter l’exemple Android arm64

Installez CMake et un NDK Android pris en charge, puis définissez `ANDROID_NDK_PATH` vers le répertoire réel du NDK. La carte nécessite les bibliothèques Runtime, le pilote et les droits adaptés. Le script reconstruit son propre répertoire d’installation de la démonstration.

```bash
cd ~/Projects/rknn3-model-zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3572 -a arm64-v8a -b Release -d yolov6
adb push install/rk3572_android_arm64-v8a/rknn_yolov6_demo /data/local/tmp/
```

Exécutez le programme dans le shell de la carte, puis revenez sur l’hôte pour récupérer l’image :

```bash
adb shell
cd /data/local/tmp/rknn_yolov6_demo
export LD_LIBRARY_PATH=./lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
./rknn_yolov6_demo model/yolov6n.rknn model/yolov6n.weight model/bus.jpg 1
exit
adb pull /data/local/tmp/rknn_yolov6_demo/out.png .
```

Le `1` final est le masque de cœur de cet exemple ; il correspond à la conversion avec `core_num=1`. Ne recopiez pas le masque multicœur d’une autre plateforme. Contrôlez `out.png`, les classes, les scores de confiance et les coordonnées, puis conservez les journaux. Les sorties officielles ou les chronométrages d’un tiers ne sont pas des mesures de votre carte.

Sous Linux, utilisez le `build-linux.sh` correspondant, une chaîne de compilation croisée aarch64 et le Runtime Linux. Les binaires ELF et les bibliothèques Android ne se réutilisent pas tels quels. Le [guide du Runtime RKNN3](/fr/articles/rknn3-v120-runtime-c-lifecycle/) détaille l’API et la durée de vie des ressources.

### 5.4 LLM local sur RK3572 : exposer un modèle préparé via HTTP

Une démonstration YOLO fonctionnelle constitue une base pour étudier un parcours de modèle de langage distinct. `rkllm3-server` sert les traitements LLM/VLM ; charger un modèle de détection n’en fait pas un service de conversation. Préparez d’abord un modèle RK3572 avec les outils de conversion RKNN3 correspondants. Les fichiers habituels sont `.rknn`, `.weight` et un tokenizer `.gguf`. Une configuration dont les poids d’embedding ne sont pas partagés exige aussi `.embed.bin`. Conservez un ensemble issu de la même configuration d’export.

La commande suivante reprend l’exemple Qwen2.5-3B de RKLLM3 Server V1.2.0 et suppose qu’un paquet de modèle adapté est déjà disponible. Remplacez les noms par ceux de vos fichiers et validez la prise en charge du modèle, la mémoire nécessaire et la longueur de contexte sur la cible. Exécutez-la **sur la carte qui héberge le service** :

```bash
./rkllm3-server \
  -m qwen2.5-3b.rknn \
  --weight qwen2.5-3b.weight \
  --vocab qwen2.5-3b.tokenizer.gguf \
  --embed qwen2.5-3b.embed.bin \
  --host 127.0.0.1 --port 8080 \
  -c 768 --n-predict 512
```

`-c 768` et `--n-predict 512` sont des réglages d’exemple, pas des recommandations universelles. L’option de ligne de commande s’écrit avec un tiret : `--n-predict`. Les options de démarrage et les champs JSON des requêtes sont deux interfaces distinctes. Gardez le service actif et ouvrez un autre terminal sur la carte :

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
curl --fail --max-time 120 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}],"stream":false,"max_tokens":128}'
```

Attendez la fin du chargement, puis vérifiez l’état du service, la liste des modèles et une réponse courte. Testez ensuite le streaming, les délais d’attente et la concurrence. L’écoute sur `127.0.0.1` limite l’accès au même appareil. Pour déboguer depuis le PC par ADB, transférez le port :

```bash
adb forward tcp:8080 tcp:8080
curl --fail --max-time 10 http://127.0.0.1:8080/health
```

L’adresse de boucle locale du PC atteint alors la carte par ADB. Sans ce transfert, il s’agit de deux hôtes différents. Consultez le [déploiement du service RKLLM3](/fr/articles/rknn3-v120-rkllm-server/) et la [documentation officielle du serveur](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf) pour les autres modèles et comportements.

### 5.5 ArmSoM Zero5 : intégrer l’IA dans des appareils compacts

ArmSoM Zero5 est notre projet de carte au format Zero, fondé sur RK3572, pour les développeurs qui intègrent l’inférence IA dans de petits appareils. La préparation logicielle peut commencer avant la conception définitive du boîtier : choisissez le modèle, vérifiez les opérateurs RKNN3, puis planifiez l’acquisition des entrées, les résultats d’inférence et les interactions avec l’application.

Plusieurs pistes de développement se prêtent à Zero5 :

- **Nœuds de vision compacts :** détection, classification et déclenchement d’événements. Validez une image fixe avant de passer à l’acquisition caméra et à l’inférence continue.
- **Modules de perception robotique :** fournir aux tâches de niveau supérieur les objets reconnus et les informations d’état. Concevez séparément la commande du mouvement et la logique de sécurité selon leurs exigences temps réel.
- **Terminaux interactifs hors ligne :** explorer la reconnaissance ou les modèles de langage locaux pour la domotique, les assistants de bureau et les terminaux portables. Vérifiez mémoire, temps de réponse et refroidissement avec le modèle réel.

Zero5 est présenté ici comme un produit en préparation. Ses interfaces définitives, options mémoire, images système et disponibilités suivront l’annonce officielle. Les équipes peuvent préparer la conversion RKNN3 et les interfaces applicatives avec ce guide, puis terminer l’intégration à partir de la documentation de la carte.

[Projet RK3572 / format Zero d’ArmSoM Zero5](/fr/articles/rockchip-rk3572-armsom-zero-preview/) · [Série de conception matérielle RK3572](/fr/articles/rk3572-hardware-design-series/) · [Contacter ArmSoM pour votre projet et les prochaines annonces](https://www.armsom.org/)

## 6. Intégrer l’inférence NPU dans une application Android

Identifiez l’appelant avant de choisir l’interface : APK avec vue caméra, processus système partagé ou client d’un modèle de langage local. Ce choix détermine la propriété du modèle, l’accès au périphérique, la transmission des résultats et la reprise après erreur.

![Trois voies Android vers le NPU : JNI, service système et HTTP local](/assets/npu-rknn2-rknn3/android-en.svg)

| Intégration | Usage typique | Répartition des responsabilités |
| --- | --- | --- |
| APK + JNI/NDK | Détection caméra et vision interactive | Java/Kotlin gère l’interface et les entrées ; C/C++ possède les tenseurs, modèles et appels Runtime |
| Processus vendor natif + IPC | Inférence partagée entre plusieurs applications | Le BSP configure les accès et le démarrage ; le service gère modèles, files et reprise |
| HTTP local + RKLLM3 | Conversation ou étape linguistique d’un assistant vocal | Le client envoie les requêtes ; le service gère l’inférence LLM/VLM et les sessions |

### 6.1 RKNN2 : comprendre le projet APK officiel

L’[exemple officiel YOLOv5 pour Android](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/examples/rknn_yolov5_android_apk_demo) cite RK3588, RK3566/RK3568 et RK3562. Son pipeline caméra → prétraitement RGA → NPU → affichage illustre la frontière Java/JNI. Les projets RK3576 sur CM5/Sige5 nécessitent leurs propres vérifications d’image et de portage : la liste de plateformes de l’exemple ne s’étend pas automatiquement à ces cartes.

| Élément du projet | Emplacement ou réglage | Points à vérifier |
| --- | --- | --- |
| Runtime et prétraitement | `app/src/main/jniLibs/arm64-v8a/` | `librknnrt.so`, plus un `librga.so` correspondant si RGA est utilisé |
| En-tête NPU | `app/src/main/cpp/rknn_api.h` | Cohérence avec le Runtime lié |
| Bibliothèque JNI | `rknn4j` dans `app/CMakeLists.txt` | Liaison au Runtime, à RGA si nécessaire et à Android `log` |
| ABI | `abiFilters "arm64-v8a"` | Même architecture pour l’APK, les binaires natifs et toutes les dépendances |
| Adaptateur Java | `InferenceWrapper` | Un même cycle de vie pour initialisation, inférence et libération |
| Caméra et fichiers | Manifest et permissions à l’exécution | Règles caméra et stockage de la version Android cible |

Cette version définit `minSdkVersion 25`. C’est un réglage du projet, pas une exigence universelle de RKNN. Son README demande un pilote RGA plus récent que 1.2.4 et un `librga.so` plus récent que 1.4 ; vérifiez-les dans votre BSP. Actualisez au besoin les anciennes conventions de permissions de stockage et de Gradle.

Chargez le modèle à l’initialisation et exécutez l’inférence vidéo dans un thread de travail. Copiez ou convertissez les résultats en données possédées par Java avant de les transmettre à l’interface. Évitez chargement, conversion et attente NPU sur le thread graphique. Si la caméra produit plus vite que l’inférence, limitez la file pour empêcher une accumulation de retard à l’affichage.

### 6.2 Valider l’API C classique avant de réduire les copies

Le cycle RKNN2 suivant décrit l’ordre des appels ; ce n’est pas un programme complet compilable. Vérifiez chaque code de retour et libérez les ressources déjà obtenues dans les chemins d’erreur.

```text
rknn_init
  -> rknn_query (input/output count, shape, type, layout)
  -> preprocess input
  -> rknn_inputs_set
  -> rknn_run
  -> rknn_outputs_get
  -> postprocess / copy results
  -> rknn_outputs_release
  -> rknn_destroy (after the last inference)
```

Interrogez toutes les entrées et sorties, sans supposer un modèle à sortie unique. Après avoir exploité ou copié les données de `rknn_outputs_get`, appelez `rknn_outputs_release`. Ne relisez jamais des pointeurs libérés et ne transmettez pas à Java un tampon natif dont la durée de vie est terminée.

### 6.3 Le zéro copie dépend des octets, du stride et du format

Pour la vidéo, `rknn_create_mem`, `rknn_set_io_mem` et les interfaces d’importation de tampons externes peuvent réduire les copies. **`n_elems` compte des éléments ; ce n’est pas une taille générale de tampon en octets.** FP16, FP32, le remplissage des lignes et les dispositions de sortie natives peuvent rendre ces quantités différentes.

Déterminez si les attributs interrogés décrivent les tenseurs logiques ou natifs. Vérifiez ensuite le type, la disposition, le pas de ligne, les octets requis et la correspondance entre sortie RGA et entrée NPU. Utilisez `size`, `size_with_stride` et les champs associés selon le mode d’API choisi. Recalculez lors d’un changement de type ou de disposition plutôt que de passer systématiquement `n_elems` aux allocations.

Le zéro copie ne règle pas automatiquement la cohérence du cache, le post-traitement quantifié ni la propriété des ressources. Obtenez d’abord des résultats corrects avec l’API classique, puis remplacez les étapes une par une avec les mêmes entrées et mesures. Poursuivez avec le [déploiement zéro copie RKNN2](/fr/articles/rknn-v250-sdk-guide-zero-copy/) et l’[en-tête officiel du Runtime](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Android/librknn_api/include/rknn_api.h).

### 6.4 Processus système natifs : dépendances et droits d’exécution

Si le BSP définit déjà un module `librknnrt`, le fragment suivant déclare un exécutable vendor. Implémentez l’inférence dans `main.cpp` ; ce fragment concerne la compilation et ne constitue pas un service Binder complet.

```bp
cc_binary {
    name: "armsom_npu_demo",
    srcs: ["main.cpp"],
    shared_libs: ["librknnrt", "liblog"],
    vendor: true,
}
```

Ajoutez les modules à installer dans la configuration produit :

```makefile
PRODUCT_PACKAGES += librknnrt armsom_npu_demo
```

Respectez les noms et la disponibilité vendor définis dans le véritable `Android.bp` du SDK. Un service permanent exige aussi une configuration init, une identité de processus, un domaine SELinux, les accès aux périphériques et un comportement de reprise. Un appelant APK a besoin d’une interface IPC. Une compilation réussie ou une exécution depuis adb shell ne prouve pas qu’un APK ordinaire possède les mêmes droits. [Isolation des bibliothèques Android](https://source.android.com/docs/core/architecture/vndk/linker-namespace) · [SELinux](https://source.android.com/docs/security/features/selinux)

`rknn_server` est un proxy de débogage connecté ; il n’a pas à rester actif si l’application appelle le Runtime directement. Vérifiez les noms et droits des nœuds dans le BSP. N’ouvrez pas systématiquement leur écriture et ne désactivez pas SELinux.

### 6.5 RK3572 : JNI doit suivre les bibliothèques et le cycle RKNN3

Les bibliothèques Android arm64 se trouvent dans `rknn3-runtime/rknn3-api/Android/arm64-v8a/`. L’inférence locale RK3572 utilise des versions correspondantes de `librknn3_api.so`, `librknn3_api_native.so` et `rknn3_api.h`. L’architecture Java/Kotlin → JNI → API C peut rester, mais le chargement, les appels et la gestion des tenseurs doivent suivre RKNN3.

```text
rknn3_init
  -> rknn3_load_model_from_path (.rknn + .weight)
  -> rknn3_model_init
  -> rknn3_query
  -> allocate/configure input and output tensors
  -> rknn3_mem_sync (TO_DEVICE, when required)
  -> rknn3_run
  -> rknn3_mem_sync (FROM_DEVICE, when required)
  -> postprocess / copy results
  -> rknn3_destroy_mem (application-owned tensor memory)
  -> rknn3_destroy
```

Déterminez, à partir des indicateurs d’allocation et de la documentation Runtime, si une synchronisation explicite du cache est nécessaire. Celle qui suit l’écriture CPU des entrées diffère de celle qui précède la lecture CPU des sorties. Terminez l’inférence et libérez les mémoires de tenseurs gérées par l’application avant de détruire le contexte. Voir le [cycle de vie RKNN3](/fr/articles/rknn3-v120-runtime-c-lifecycle/) et l’[en-tête officiel](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/rknn3-runtime/rknn3-api/include/rknn3_api.h).

### 6.6 Appeler un LLM local depuis Android

Un client de modèle de langage peut utiliser OkHttp ou Retrofit pour appeler `http://127.0.0.1:8080/v1/chat/completions`, sans encapsuler l’accès NPU en JNI dans l’APK. Le service de modèle doit tourner sur le même appareil Android. Gérez les délais, l’annulation, le streaming et les redémarrages du service côté client.

Déclarez l’accès réseau dans le manifeste :

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Vérifiez aussi la politique HTTP en clair de la version Android cible. Si la boucle locale nécessite une exception, limitez-la strictement au besoin au lieu d’autoriser le trafic en clair pour tous les domaines. [Configuration de sécurité réseau Android](https://developer.android.com/privacy-and-security/security-config)

Cette interface concerne les traitements LLM/VLM. Une enveloppe HTTP pour YOLO doit définir ses propres entrées image, prétraitements et résultats de détection. Un fichier de modèle arbitraire n’est pas une requête de conversation.

## 7. API RKNN2 et RKNN3 : concepts proches, contrats différents

| Étape | RKNN2 | RKNN3 |
| --- | --- | --- |
| Contexte et modèle | `rknn_init` | `rknn3_init` → `rknn3_load_model_from_path` → `rknn3_model_init` |
| Consultation des attributs | `rknn_query` | `rknn3_query` |
| Inférence classique | `rknn_inputs_set` → `rknn_run` → `rknn_outputs_get` | Configurer les tableaux `rknn3_tensor` d’entrée/sortie, puis appeler `rknn3_run` |
| Mémoire | `rknn_create_mem`, `rknn_set_io_mem`, `rknn_destroy_mem` | `rknn3_create_mem`, `rknn3_mem_sync`, `rknn3_destroy_mem` |
| Libération | `rknn_outputs_release` pour les sorties classiques, puis `rknn_destroy` | Libérer les tenseurs selon leur propriétaire, puis `rknn3_destroy` |

Autre confusion fréquente : **nombre de cœurs et masque de cœurs**. Le masque RKNN2 du RK3588 sélectionne ses trois cœurs par bits. La valeur décimale `3`, soit `0x3`, sélectionne les cœurs 0 et 1 ; elle ne signifie pas « les trois cœurs ».

```text
RKNN2 / RK3588
core 0       = 0x1
core 1       = 0x2
core 2       = 0x4
core 0+1     = 0x3
core 0+1+2   = 0x7

RKNN3 / RK3572 example
conversion: core_num = 1
runtime:    run_core_mask = 0x1
```

L’exemple RKNN3 ci-dessus vise RK3572 : ne lui appliquez pas les réglages multicœurs de RK182X. RKNN2 définit aussi des valeurs AUTO/ALL dont le comportement dépend de la plateforme, du modèle et du Runtime. Attribuer davantage de cœurs ne garantit pas une accélération proportionnelle du traitement complet.

## 8. Diagnostiquer les problèmes par couche

| Symptôme | Premières vérifications |
| --- | --- |
| `No module named 'torch'` | Bon venv, dépendances complètes de la version et emploi accidentel de `--no-deps` |
| `libcublas.so` ou équivalent absent | Paquet PyTorch et dépendances ; si CUDA est inutile, envisager une version CPU officielle compatible |
| Importation réussie, aucune carte connectée | Autorisation ADB, câble et port, service, Runtime, droits sur les périphériques et journaux |
| Impossible de charger `.rknn` | Famille Toolkit, puce cible, version d’export et `.weight` RKNN3 correspondant |
| Détections incorrectes | RGB/BGR, redimensionnement/remplissage, normalisation, disposition des tenseurs, calibration et post-traitement |
| Images fixes correctes, vidéo bloquée | Mesurer séparément acquisition, prétraitement, inférence, post-traitement, copies et affichage |
| Écriture impossible sous `/vendor` | Politique de partition et intégration BSP ; un test temporaire dans le shell ne valide pas les droits de l’APK de production |
| Erreur APK `2 files found` | Vérifier si jniLibs et les cibles CMake IMPORTED embarquent le même `.so` ; garder une seule source d’empaquetage pour Gradle |
| Erreur de nombre ou masque de cœurs | Distinguer le nombre à la conversion du masque à l’exécution ; faire correspondre le modèle aux réglages monocœur RK3572 |
| Échec de chargement d’une bibliothèque ou `avc: denied` | Distinguer ABI/dépendances, espace de noms du linker, droits du périphérique et SELinux ; vérifier l’identité réelle du processus |

Par exemple, uniquement dans l’environnement Python 3.10 de RKNN2, après avoir confirmé que CUDA est inutile et que le projet accepte cette version, vous pouvez sélectionner le paquet CPU officiel suivant. Ce n’est pas une consigne générale de réinstallation :

```bash
python -m pip install --force-reinstall torch==2.4.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip check
```

Consultez les [instructions officielles de versions PyTorch](https://pytorch.org/get-started/previous-versions/). Une préparation hors ligne exige toutes les dépendances correspondant à l’architecture et à Python, les modèles, les images de calibration et les fichiers des dépôts. Copier un seul wheel ne reproduit pas un environnement.

[Empaquetage des bibliothèques natives Android](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)

## 9. Transformer le premier modèle en projet reproductible

Conservez l’identité de la carte et de sa porteuse, l’image système, les versions Toolkit/Runtime/service/pilote, les commits des dépôts, les sommes de contrôle des modèles et entrées, les paramètres de prétraitement, les commandes et les résultats. Séparez le premier chargement, l’inférence après échauffement et le temps de bout en bout. Deux valeurs de FPS sans ces conditions ne sont généralement pas comparables directement.

Choisissez votre prochaine plateforme : [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5) ou [Sige7](https://www.armsom.org/sige7). Poursuivez avec [RKNN2 YOLOv5 et évaluation de précision](/fr/articles/rknn-v250-sdk-quickstart-yolov5/) et [les plateformes et la pile RKNN3](/fr/articles/rknn3-v120-platform-guide/).
