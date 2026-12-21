---
title: 'RKLLM SDK 1.2.3 Guide complet : Conversion du modèle, Inférence NPU et déploiement du serveur'
description: 'RKLLM SDK 1.2.3 Guide complet: Conversion de modèles, Inférence NPU et déploiement de serveurs — RK3576, RK3588, RK3562, RV1126B; SDK 1.2.3.'
translation_key: 096-rockchip-rkllm-sdk
slug: 096-rockchip-rkllm-sdk
lang: fr
date: '2026-10-22'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- AIM5
- LM7
- W3
products: []
tags:
- ArmSoM
- Rockchip
- RKLLM
- RK3588
- RK3576
- NPU
excerpt: 'RKLLM SDK 1.2.3 Guide complet: Conversion de modèles, Inférence NPU et déploiement de serveurs — RK3576, RK3588, RK3562, RV1126B; SDK 1.2.3.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RKLLM SDK 1.2.3 Guide complet : Conversion du modèle, Inférence NPU et déploiement du serveur

Cet article technique complet suit RKLLM SDK 1.2.3. Le chinois suit le PDF chinois; l'anglais suit le PDF anglais; le russe et l'allemand traduisent pleinement le corps anglais. Le chinois utilise des chiffres originaux en chinois; les trois autres langues utilisent des chiffres originaux en anglais. Les deux PDF sont la version 1.2.3, mais l'exemple de mise en page, les commentaires et certaines descriptions diffèrent; ils n'ont pas été mélangés silencieusement. La source liste RK3576, RK3588, RK3562 et RV1126B, nécessite de vérifier RKNPU 0.9.8, et discute Linux 5.10.209/6.1.84, GCC 10.2 et Android NDK. Il s'agit d'une référence d'adaptation de plate-forme ArmSoM uniquement : la carte exacte, SDK/BSP, noyau et la combinaison de modèles restent non vérifiées. Aucun test matériel ou mesure n'a été effectué. -Latest , dans la source, se réfère à son contexte de version, et non à la dernière version actuelle.

> Mise en garde à la source : l'indentation Python originale, une parenthèse pleine largeur, des constantes mixtes JSON/Python, des types d'interface et des références croisées n'ont pas été documentées dans les notes éditoriales ; les exemples ne sont pas garantis. verifie=False désactive la vérification du certificat ; trust_remote_code=True autorise le code externe ; chmod 777 élargit les permissions. Le remplacement du pilote, le clignage du noyau, l'écoute sur 0.0.0.0 et le partage public avec share=True nécessitent un examen séparé.

[ArmSoM Docs](https://docs.armsom.org/) · [RKLLM](https://github.com/airockchip/rknn-llm) · [NOTES ÉDITORIELS](/docs/rockchip-rkllm-sdk/EDITORIAL-NOTES.md)

<!-- PDF p.7; extraction unit 0 -->

## 1 Introduction à la RKLLM {#1-introduction-to-rkllm}

<!-- PDF p.7; extraction unit 1 -->

### 1.1 Introduction à la chaîne d'outils RKLLM {#11-introduction-to-rkllm-toolchain}

<!-- PDF p.7; extraction unit 2 -->

#### 1.1.1 Introduction à la trousse d'outils RKLLM {#111-introduction-to-rkllm-toolkit}

<!-- PDF p.7; extraction unit 3 -->

RKLLM-Toolkit est un kit de développement qui permet aux utilisateurs de quantifier et de convertir les modèles de grande langue sur le PC. Grâce à l'interface Python fournie par l'outil, les fonctions suivantes peuvent être facilement accomplies:

<!-- PDF p.7; extraction unit 4 -->

1) Conversion du modèle : Il prend en charge la conversion du modèle de grande langue (LLM) en format Hugging Face ou GGUF au modèle RKLLM, et les modèles pris en charge comprennent LLaMA, Qwen, Qwen2, Qwen3, Qwen2-VL, Qwen3-VL, Phi-2, Phi-3, ChatGLM3, Gemma, Gemma2, Gemma3, Gemma3n, InternLM2, TeleChat2, MiniCPM-S, MiniCPM, MiniCPM3, MiniCPM4, DeepSeekOCR, InternVL3. Les modèles RKLLM convertis peuvent être chargés et utilisés sur la plate-forme NPU Rockchip.

<!-- PDF p.7; extraction unit 5 -->

2) Fonction de quantification: prend en charge la quantisation des modèles à point flottant en modèles à point fixe. Actuellement pris en charge les types de quantification comprennent: a. w4a16; b. w4a16 quantification groupée (tailles de groupe supportées: 32, 64, 128); c. w8a8; d. w8a8 quantification groupée (tailles de groupe supportées: 128, 256, 512);

<!-- PDF p.7; extraction unit 6 -->

#### 1.1.2 Introduction à l'heure de RKLLM {#112-introduction-to-rkllm-runtime}

<!-- PDF p.7; extraction unit 7 -->

Le RKLLM Runtime est principalement responsable du chargement des modèles RKLLM obtenus à partir de la conversion et de l'exécution de la boîte d'outils RKLLM via le NPU Rockchip. Tout au long du processus d'inférence du modèle RKLLM, les utilisateurs conservent l'autonomie nécessaire pour spécifier les configurations des paramètres d'inférence, définir diverses méthodologies de génération de texte et récupérer les résultats d'inférences sans failles du modèle via des fonctions de rappel pré-définies.

<!-- PDF p.8; extraction unit 8 -->

### 1.2 Introduction au processus de développement du RKLLM {#12-introduction-to-the-rkllm-development-process}

<!-- PDF p.8; extraction unit 9 -->

Le processus de développement global de RKLLM comprend principalement deux phases : la conversion du modèle en PC et le déploiement et l'exécution en bord de carte :

<!-- PDF p.8; extraction unit 10 -->

1) Conversion du modèle en PC : Pendant cette phase, le LLM formaté Hugging Face fourni est converti en format RKLLM pour une inférence efficace sur la plateforme NPU Rockchip. Cette étape comprend : a. Acquisition du modèle : Obtenir le modèle grand langage de : a) modèles grand langage open-source en format Hugging Face. b) modèles grand langage auto-entraînement, avec l'exigence que la structure du modèle sauvegardé est compatible avec les modèles sur la plate-forme Hugging Face. c) modèles GGUF, qui ne supportent actuellement que les types q4_0 et fp16. b. Chargement du modèle : Chargez le modèle en format hidgingface avec la fonction rkllm.load_huggingface() et chargez le modèle format gguf avec la fonction rkllm.load_gguf(); c. Configuration de quantification du modèle : Utilisez la fonction rkllm.build() pour construire le modèle RKLLM, avec l'option d'effectuer la quantification du modèle pour améliorer les performances de déploiement matériel. En outre, choisissez différents niveaux d'optimisation et types de quantification pendant le processus de construction. d. Exporter le modèle RKLLM comme fichier format .rkllm en utilisant la fonction rkllm.export_rkllm() pour le déploiement ultérieur.

<!-- PDF p.8; extraction unit 11 -->

2) Déploiement et exécution en bloc : Cette phase comprend le déploiement et l'exécution réels du modèle, qui implique généralement les étapes suivantes : a. Initialisation du modèle : Charger le modèle RKLLM sur la plate-forme NPU Rockchip, configurer les paramètres du modèle en conséquence pour définir les méthodes de génération de texte souhaitées, et les fonctions de callback prédéfinies pour recevoir des résultats d'inférence en temps réel, en se préparant à l'inférence. b. Inférence du modèle : Exécuter l'opération d'inférence en passant les données d'entrée au modèle et

<!-- PDF p.9; extraction unit 12 -->

Les utilisateurs peuvent récupérer en permanence les résultats de l'inférence par des fonctions de callback prédéfinies. c. Version du modèle : Après avoir terminé le processus d'inférence, relâchez les ressources du modèle pour permettre à d'autres tâches d'utiliser les ressources informatiques du NPU. Ces deux étapes constituent le processus complet de développement de RKLLM, assurant la conversion réussie, le débogage et finalement le déploiement efficace des LLM sur le NPU Rockchip.

<!-- PDF p.9; extraction unit 13 -->

### 1.3 Plateformes matérielles applicables {#13-applicable-hardware-platforms}

<!-- PDF p.9; extraction unit 14 -->

Les plateformes matérielles auxquelles ce document s'applique comprennent principalement: RK3576, RK3588, RK3562, RV1126B. .

<!-- PDF p.10; extraction unit 15 -->

## 2 Préparation de l'environnement au développement {#2-development-environment-preparation}

<!-- PDF p.10; extraction unit 16 -->

Le fichier zip de la chaîne d'outils RKLLM contient l'installation whl pour la boîte à outils RKLLM, les fichiers associés de la bibliothèque RKLLM Runtime et le code d'exemple de référence. La structure spécifique du dossier est présentée ci-dessous :

<!-- PDF p.10; extraction unit 17 -->

```text
doc
└──Rockchip_RKLLM_SDK_CN.pdf   # RKLLM SDK Documentation(Chinese)
└──Rockchip_RKLLM_SDK_EN.pdf   # RKLLM SDK Documentation(English)

examples
├──multimodal_model_demo    # Multimodal Inference Example
├──rkllm_api_demo           # Board-side Inference Example
└──rkllm_server_demo        # RKLLM-Server Deployment Example

rkllm-runtime
│   └── Android
│        └── librkllm_api
│             └──arm64-v8a
│                  └── librkllmrt.so  # 64位 Runtime库
│             └──armeabi-v7a
│                  └── librkllmrt.so   # 32 位Runtime库
│             └──include
│                  └── rkllm.h
│   └── Linux
│        └── librkllm_api
│             └──aarch64
│                  └── librkllmrt.so  # 64位Runtime库
│             └──armhf
│                  └── librkllmrt.so  # 32位Runtime库
│             └──include
│                  └── rkllm.h

rkllm-toolkit
│   └── packages
│        └──rkllm_toolkit-x.x.x-cp3xx-cp3xx-linux_x86_64.whl
│   └── examples

rknpu-driver
└──rknpu_driver_x.x.x_xxxxxxx.tar.bz2

scripts
├──fix_freq_rk3576.sh   # Fixed-frequency Script for RK3576
└──fix_freq_rk3588.sh   # Fixed-frequency Script for RK3588
└──fix_freq_rk3562.sh   # Fixed-frequency Script for RK3562
└──fix_freq_rv1126b.sh  # Fixed-frequency Script for RV1126B
```

<!-- PDF p.10; extraction unit 18 -->

Ce chapitre fournit des instructions détaillées pour l'installation de la trousse d'outils RKLLM et du temps d'exécution RKLLM. Pour des instructions d'utilisation spécifiques, veuillez consulter les instructions du chapitre 3.

<!-- PDF p.11; extraction unit 19 -->

### 2.1 Installation de la trousse d'outils RKLLM {#21-installation-of-rkllm-toolkit}

<!-- PDF p.11; extraction unit 20 -->

Cette section décrit principalement comment installer la RKLLM-Toolkit avec la commande pip install. Les utilisateurs peuvent se référer aux instructions détaillées suivantes pour terminer l'installation de la chaîne d'outils RKLLM-Toolkit.

<!-- PDF p.11; extraction unit 21 -->

#### 2.1.1 Installation par Pip {#211-installation-via-pip}

<!-- PDF p.11; extraction unit 22 -->

##### 2.1.1.1 Installation de Miniforge3 {#2111-installation-of-miniforge3}

<!-- PDF p.11; extraction unit 23 -->

Pour éviter la nécessité de plusieurs versions d'environnements Python, il est recommandé d'utiliser miniforge3 pour gérer vos environnements Python. Vérifiez si miniforge3 est installé et les informations de version de conda. Si elle est déjà installée, vous pouvez sauter cette section.

<!-- PDF p.11; extraction unit 24 -->

```text
conda -V
# If "conda: command not found" is displayed, it indicates that conda is not installed.
# For example, version information could be displayed as conda 23.9.0
```

<!-- PDF p.11; extraction unit 25 -->

Téléchargez le paquet d'installation miniforge3.

<!-- PDF p.11; extraction unit 26 -->

```text
wget -c https://mirrors.bfsu.edu.cn/github-release/conda-forge/miniforge/LatestRelease/Miniforge3-Linux-x86_64.sh
```

<!-- PDF p.11; extraction unit 27 -->

Installez miniforge3.

<!-- PDF p.11; extraction unit 28 -->

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

<!-- PDF p.11; extraction unit 29 -->

##### 2.1.1.2 Créer un environnement de conda RKLLM-Toolkit {#2112-create-rkllm-toolkit-conda-environment}

<!-- PDF p.11; extraction unit 30 -->

Activer l'environnement de base de Coda.

<!-- PDF p.11; extraction unit 31 -->

```text
source ~/miniforge3/bin/activate # directory of miniforge3
# (base) xxx@xxx-pc:~$
```

<!-- PDF p.11; extraction unit 32 -->

Créer un environnement Coda nommé RKLLM-Toolkit avec la version 3.8 de Python (recommandé).

<!-- PDF p.11; extraction unit 33 -->

```text
conda create -n RKLLM-Toolkit python=3.8
```

<!-- PDF p.11; extraction unit 34 -->

Activer l'environnement RKLLM-Toolkit Coda.

<!-- PDF p.11; extraction unit 35 -->

```text
conda activate RKLLM-Toolkit
# (RKLLM-Toolkit) xxx@xxx-pc:~$
```

<!-- PDF p.11; extraction unit 36 -->

##### 2.1.1.3 Installation de la trousse d'outils RKLLM {#2113-installing-rkllm-toolkit}

<!-- PDF p.11; extraction unit 37 -->

Dans l'environnement RKLLM-Toolkit Coda, utilisez la commande pip pour installer le

<!-- PDF p.12; extraction unit 38 -->

Toolchain .whl paquet directement. Pendant le processus d'installation, l'installateur téléchargera automatiquement les dépendances nécessaires pour les outils RKLLM-Toolkit.

<!-- PDF p.12; extraction unit 39 -->

```text
pip3 install rkllm_toolkit-x.x.x-cp3xx-cp3xx-linux_x86_64.whl
```

<!-- PDF p.12; extraction unit 40 -->

Si l'exécution de la commande suivante ne provoque aucune erreur, l'installation est réussie.

<!-- PDF p.12; extraction unit 41 -->

```text
python
from rkllm.api import RKLLM
```

<!-- PDF p.12; extraction unit 42 -->

### 2.2 Introduction pour l'utilisation de RKLLM {#22-introduction-for-rkllm-runtime-usage}

<!-- PDF p.12; extraction unit 43 -->

Dans les fichiers RKLLM fournis, les composants suivants sont inclus pour l'exécution de RKLLM:

<!-- PDF p.12; extraction unit 44 -->

1) librkllmrt.so: Bibliothèque Runtime RKLLM adaptée.

<!-- PDF p.12; extraction unit 45 -->

2) include/rkllm.h: fichier d'en-tête correspondant à librkllmrt.so, contenant des descriptions de structures et de définitions de fonctions connexes. Lors de la construction du code d'inférence de déploiement à l'aide de la chaîne d'outils RKLLM, il est essentiel d'assurer un lien approprié avec le fichier d'en-tête et la bibliothèque de fonctions ci-dessus pour assurer l'exactitude de la compilation. Pendant le temps d'exécution réel du code, il est tout aussi important de garantir le transfert des fichiers de bibliothèque de fonctions ci-dessus vers la carte et de remplir la déclaration de bibliothèque à travers les paramètres de variables d'environnement suivants:

<!-- PDF p.12; extraction unit 46 -->

```text
export LD_LIBRARY_PATH=/path/to/your/lib
```

<!-- PDF p.12; extraction unit 47 -->

### 2.3 Exigences de compilation pour le temps d'exécution de RKLLM {#23-compilation-requirements-for-rkllm-runtime}

<!-- PDF p.12; extraction unit 48 -->

Lorsque vous utilisez RKLLM Runtime, il est essentiel de prêter attention à la version de l'outil de compilation de gcc. Nous recommandons l'outil de compilation croisée gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu. Veuillez noter que les outils de compilation croisée ont souvent une compatibilité en arrière, mais pas en amont, donc évitez d'utiliser les versions ci-dessous 10.2. Si vous choisissez d'utiliser la plate-forme Android, et que vous devez compiler des fichiers exécutables Android, nous vous recommandons d'utiliser l'outil NDK Android pour la compilation croisée. Vous pouvez le télécharger à partir du lien suivant : Android NDK Cross-Compilation Tool Download Link. Nous vous recommandons d'utiliser la version r21e. Vous pouvez également vous référer aux méthodes de compilation spécifiques dans les scripts de compilation situés dans le

<!-- PDF p.13; extraction unit 49 -->

exemples/rkllm_api_demo/dossier de déploiement.

<!-- PDF p.13; extraction unit 50 -->

### 2.4 Mise à jour du noyau {#24-kernel-update}

<!-- PDF p.13; extraction unit 51 -->

En raison de l'exigence d'une version plus élevée du noyau NPU pour le RKLLM fourni, les utilisateurs doivent vérifier que le noyau NPU sur le tableau est la version v0.9.8 avant d'utiliser RKLLM Runtime pour l'inférence du modèle. La commande de requête spécifique est la suivante :

<!-- PDF p.13; extraction unit 52 -->

```text
# Execute the following command to query the NPU kernel version.
cat /sys/kernel/debug/rknpu/version

# Confirm that the command output is as follows:
# RKNPU driver: v0.9.8
```

<!-- PDF p.13; extraction unit 53 -->

Si la version du noyau NPU est inférieure à v0.9.8, veuillez vous rendre à l'adresse officielle du firmware pour télécharger le dernier firmware pour la mise à jour. Pour les utilisateurs utilisant un firmware non officiel, il est nécessaire de mettre à jour le noyau. Le paquetage du pilote RKNPU prend en charge deux versions principales du noyau : kernel-5.10 et kernel-6.1. Pour le noyau-5.10, il est recommandé d'utiliser une version spécifique à GitHub-rockchip-linux/kernelatdevelop-5.10 et 5.10.209. Pour le noyau 6.1, il est recommandé d'utiliser une version spécifique telle que 6.1.84. Les utilisateurs peuvent confirmer le numéro de version spécifique dans le Makefile dans le répertoire racine du noyau. Les étapes spécifiques pour mettre à niveau le noyau sont les suivantes:

<!-- PDF p.13; extraction unit 54 -->

1) Téléchargez le rknpu_driver_0.9.8_20241009.tar.bz2.

<!-- PDF p.13; extraction unit 55 -->

2) Décompresser le fichier compressé et écraser le pilote RKNPU dans le répertoire courant du code du noyau (kernel/drivers/rknpu).

<!-- PDF p.13; extraction unit 56 -->

3) Recompiler le noyau.

<!-- PDF p.13; extraction unit 57 -->

4) Flashez le noyau nouvellement compilé sur le périphérique. Si un journal d'erreurs, comme indiqué à la figure 2-1, est rencontré pendant le processus de compilation du noyau:

<!-- PDF p.13; extraction unit 58 -->

![Figure technique originale de RKLLM — PDF p.13](/docs/rockchip-rkllm-sdk/assets/en-p013-figure-02.webp)

transcription copieuse du journal original (pas une mesure ArmSoM; compte flou non reconstruit):

```text
drivers/rknpu/rknpu_gem.c: In function 'rknpu_gem_mmap_pages':
drivers/rknpu/rknpu_gem.c:891:2: error: implicit declaration of function 'vm_flags_set' [-Werror=implicit-function-declaration]
  891 |  vm_flags_set(vma, VM_MIXEDMAP);
      |  ^~~~~~~~~~~~
drivers/rknpu/rknpu_gem.c: In function 'rknpu_gem_mmap_buffer':
drivers/rknpu/rknpu_gem.c:988:2: error: implicit declaration of function 'vm_flags_clear' [-Werror=implicit-function-declaration]
  988 |  vm_flags_clear(vma, VM_PFNMAP);
      |  ^~~~~~~~~~~~~~
cc1: all warnings being treated as errors
make[2]: *** [scripts/Makefile.build:273: drivers/rknpu/rknpu_gem.o] Error 1
make[1]: *** [scripts/Makefile.build:516: drivers/rknpu] Error 2
make[1]: *** Waiting for unfinished jobs....
  AR      drivers/iio/built-in.a
make: *** [Makefile:1929: drivers] Error 2
MAKE KERNEL IMAGE FAILED.
```

<!-- PDF p.14; extraction unit 59 -->

Figure 2-1 : Exemple d'erreur de compilation du noyau Ensuite, il faut modifier le fichier d'en-tête du noyau kernel/include/linux/mm.h en ajoutant le code suivant :

<!-- PDF p.14; extraction unit 60 -->

```text
static inline void vm_flags_set(struct vm_area_struct *vma,
                          vm_flags_t flags){
      vma->vm_flags |= flags;
}

static inline void vm_flags_clear(struct vm_area_struct *vma,
                            vm_flags_t flags){
      vma->vm_flags &= ~flags;
}
```

<!-- PDF p.15; extraction unit 61 -->

## 3 Guide d'instructions RKLLM {#3-rkllm-instruction-guide}

<!-- PDF p.15; extraction unit 62 -->

### 3.1 Conversion du modèle {#31-model-conversion}

<!-- PDF p.15; extraction unit 63 -->

RKLLM-Toolkit fournit des fonctionnalités de conversion et de quantification de modèles. L'une des caractéristiques principales de RKLLM-Toolkit permet aux utilisateurs de convertir les LLM en format Hugging Face ou GGUF en modèles RKLLM, permettant le déploiement et l'exécution de modèles RKLLM sur Rockchip NPU. Cette section sera axée sur la mise en œuvre spécifique de la conversion de modèles par RKLLM-Toolkit pour les LLM, servant de référence pour les utilisateurs.

<!-- PDF p.15; extraction unit 64 -->

#### 3.1.1 Initialisation de la RKLLM {#311-rkllm-initialization}

<!-- PDF p.15; extraction unit 65 -->

Dans cette section, les utilisateurs doivent initialiser l'objet RKLLM, qui est la première étape de tout le workflow. Dans le code exemple, utilisez la fonction de constructeur RKLLM() pour initialiser l'objet RKLLM.

<!-- PDF p.15; extraction unit 66 -->

#### 3.1.2 Modèles de chargement {#312-loading-models}

<!-- PDF p.15; extraction unit 67 -->

Après initialisation de RKLLM, les utilisateurs doivent appeler la fonction rkllm.load_huggingface() pour passer le chemin spécifique du modèle. RKLLM-Toolkit va ensuite charger avec succès le modèle de langue en format Hugging Face ou GGUF en fonction du chemin correspondant, ce qui permettra des opérations de conversion et de quantification ultérieures. La définition de la fonction spécifique est la suivante:

<!-- PDF p.16; extraction unit 68 -->

Tableau 3-1 Spécifications d'interface pour la fonction load_huggingface

<!-- PDF p.16; extraction unit 69 -->

| Fonction | load_huggingface |
| --- | --- |
| Présentation | Utilisé pour charger des LLM open-source au format Hugging Face. |
| Paramètres | modèle : Le chemin où les fichiers LLM sont stockés, utilisé pour charger le modèle pour la conversion et la quantification subséquentes. model_lora: Le chemin de fichier des poids LoRA. lors de la conversion, le modèle doit pointer vers le chemin correspondant du modèle de base. périphérique: Spécifie le périphérique à utiliser pour la conversion du modèle, prenant en charge deux options: cuda et cpu. dtype: Le type de données des poids. Les options disponibles incluent le flotteur32, le flotteur16 et le bfloat16. L'utilisation de float16 ou bfloat16 peut réduire la consommation de mémoire, mais peut affecter la précision de quantification. custom_config: Fichier de configuration personnalisé pour le modèle. Pour plus de détails, consultez la section Conversion de modèles personnalisés. load_weight : Indique s'il faut charger les poids. Si Faux est réglé, les poids réels ne seront pas chargés. |
| Retourne | 0 indique une charge réussie du modèle; -1 indique une défaillance du modèle. |

<!-- PDF p.16; extraction unit 70 -->

Le code exemple est le suivant:

<!-- PDF p.16; extraction unit 71 -->

```text
ret = rkllm.load_huggingface(
   model = './huggingface_model_dir',
   model_lora = './huggingface_lora_model_dir')
if ret != 0:
   print('Load model failed!')
```

<!-- PDF p.17; extraction unit 72 -->

Tableau 3-2 Spécifications de l'interface pour la fonction load_gguf

<!-- PDF p.17; extraction unit 73 -->

| Fonction | load_gguf |
| --- | --- |
| Présentation | Utilisé pour charger des modèles de langages grand format en open-source au format GGUF, prenant en charge les types numériques q4_0 et fp16. Les modèles LoRA au format GGUF peuvent également être chargés et convertis en modèles RKLLM via cette interface. |
| Paramètres | modèle : Le chemin où les fichiers LLM sont stockés, utilisé pour charger le modèle pour la conversion et la quantification subséquentes. |
| Retourne | 0 indique une charge réussie du modèle; -1 indique une défaillance du modèle. |

<!-- PDF p.17; extraction unit 74 -->

Le code exemple est le suivant:

<!-- PDF p.17; extraction unit 75 -->

```text
ret = rkllm.load_gguf(model = './model-Q4_0.gguf')
if ret != 0:
   print('Load model failed!')
```

<!-- PDF p.17; extraction unit 76 -->

#### 3.1.3 Construction pour le modèle RKLLM {#313-construction-for-rkllm-model}

<!-- PDF p.17; extraction unit 77 -->

Après avoir chargé le modèle original à travers la fonction rkllm.load_huggingface(), l'étape suivante est de construire le modèle RKLLM en utilisant la fonction rkllm.build(). Lors de la conversation sur le modèle, les utilisateurs peuvent choisir s'ils doivent effectuer une quantification, ce qui aide à réduire la taille du modèle et à améliorer les performances d'inférence sur le NPU Rockchip. La définition spécifique de la fonction rkllm.build() est la suivante:

<!-- PDF p.18; extraction unit 78 -->

Tableau 3-3 Spécifications de l'interface pour la fonction de construction

<!-- PDF p.18; extraction unit 79 -->

| Fonction | construire |
| --- | --- |
| Présentation | Utilisé pour construire le modèle RKLLM et définir des opérations de quantification spécifiques pendant le processus de conversion. |
| Paramètres | do_quantization : Ce paramètre contrôle si vous devez effectuer des opérations de quantification sur le modèle, et il est recommandé de le régler à True. optimization_level: Ce paramètre est utilisé pour définir s'il faut effectuer l'optimisation de précision de quantification. Les paramètres disponibles sont {0, 1}, où 0 signifie aucune optimisation et 1 signifie optimisation de précision. L'optimisation de la précision peut entraîner une diminution des performances d'inférence du modèle. quantized_dtype : Ce paramètre est utilisé pour définir le type spécifique de quantification. Les types actuellement pris en charge comprennent "w4a16", "w4a16_g32", "w4a16_g64", "w4a16_g128", "w8a8, "w8a8_g128", "w8a8_g256", "w8a8_g512". "w4a16" signifie quantification à 4 bits pour les poids et aucune quantification pour les activations. "w4a16_g64" signifie quantification à 4 bits pour les poids (taille du groupe=64) et aucune quantification pour les activations. "w8a8" signifie quantification à 8 bits pour les poids et les activations. "w8a8_g128" signifie quantification à 8 bits pour les poids et les activations (taille du groupe=128). Les plateformes RK3576 et RV1126B prennent en charge cinq types de quantification : "w4a16", "w4a16_g32", "w4a16_g64", "w4a16_g128" et "w8a8". La plateforme RK3588 prend en charge quatre types de quantification : "w8a8", "w8a8_g128", "w8a8_g256" et "w8a8_g512". La plate-forme RK3562 prend en charge ces types de quantification:"w8a8=", "w4a16_g32", "w4a16_g64", "w4a16_g128", "w4a8_g32". Pour les modèles GGUF, le type de quantification correspondant à q4_0 est "w4a16_g32". Note : La taille du groupe doit diviser la dimension de sortie de la couche linéaire ; sinon, la quantification échouera ! quantized_algorithm: Algorithme d'optimisation de précision de quantification, avec des options sélectionnables "normal" "grq" ou "gdq". Tous les types de quantification peuvent choisir "normal", mais l'algorithme "gdq" et "grq" ne prend en charge que "w4a16" et regroupe la quantisation "w4a16", et il nécessite une puissance de calcul élevée, avec une accélération GPU étant nécessaire.L'algorithme grq est plus rapide et consomme moins de mémoire par rapport à l'algorithme gdq. Pour la quantification 4 bits, l'algorithme grq devrait être préféré. Il permet d'améliorer la précision de quantification à l'aide des modules LoRA. En l'absence de tout autre modèle LoRA importé, vous pouvez utiliser des algorithmes tels que "normal_r[164]", ou "gdq_r[1~64]" — par exemple, "normal_r8", "grq_r8" ou "gdq_r8". Au final, le modèle quantifié et le modèle LoRA seront exportés, et l'exécution chargera les deux modèles pour effectuer une inférence. num_npu_core : Nombre de noyaux NPU à utiliser pour l'inférence du modèle. Pour "RK3576", les options sont [1, 2], pour "RK3562", les options sont [1] , pour "RK3588", les options sont [1, 2, 3] et pour "RV1126B, les options sont[1]. extra_qparams : L'utilisation de l'algorithme "gdq" et "grq" génère un fichier de cache quantifié *.qparams. Ce paramètre peut être défini sur le chemin *.qparams pour recommencer l'exportation du modèle. dataset: The dataset used for quantization calibration, formated as JSON. Un exemple du contenu est le suivant, où l'entrée est la question (avec une prompte), et la cible est la réponse. Plusieurs entrées de données sont enregistrées comme dictionnaires dans une liste; hybrid_rate: Le taux de quantification hybride ( -[0,1). Lorsque le type de quantification est "w4a16"/"w8a8, le modèle mélange les types "w4a16_g"/"w8a8_g" au taux spécifié pour améliorer la précision. Lorsque le type de quantification est groupé "w4a16_g"/"w8a8_g", le modèle mélange les types "w4a16"/"w8a8" au taux spécifié pour améliorer les performances d'inférence. Lorsque la valeur hybrid_rate est 0, aucune quantification hybride ne sera effectuée. target_platform: La plate-forme matérielle pour exécuter le modèle, avec des options sélectionnables incluant "RK3576 ,"RK3588", "RK3562" et "RV1126B". max_context : La longueur maximale du contexte, prise en charge jusqu'à 16 384 et doit être alignée à 32. |
| Retourne | 0 indique la conversion et la quantification réussies du modèle; -1 indique l'échec de la conversion du modèle. |

<!-- PDF p.20; extraction unit 82 -->

Le code exemple est le suivant:

<!-- PDF p.20; extraction unit 83 -->

```text
ret = rkllm.build(
       do_quantization=True,
       optimization_level=1,
       quantized_dtype='w8a8',
       quantized_algorithm="normal",
       num_npu_core=3,
       extra_qparams=None,
       dataset="quant_data.json",
       hybrid_rate=0,
       target_platform='rk3588')
```

<!-- PDF p.20; extraction unit 84 -->

#### 3.1.4 Modèle d'exportation {#314-exporting-model}

<!-- PDF p.20; extraction unit 85 -->

Après avoir construit le modèle RKLLM en utilisant la fonction rkllm.build(), les utilisateurs peuvent enregistrer le modèle RKNN comme fichier .rkllm pour le déploiement ultérieur du modèle en utilisant la fonction rkllm.export_rkllm(). La définition de paramètre spécifique de la fonction rkllm.export_rkllm() est la suivante:

<!-- PDF p.20; extraction unit 86 -->

Tableau 3-4 Spécifications d'interface pour la fonction export_rkllm

<!-- PDF p.20; extraction unit 87 -->

| Fonction | export_rkllm |
| --- | --- |
| Présentation | Utilisé pour enregistrer le modèle RKLLM converti et quantifié pour une inférence ultérieure. |
| Paramètres | export_path: Le chemin de sauvegarde pour exporter le fichier modèle RKLLM. Les modèles LoRA seront automatiquement enregistrés avec un suffixe _lora dans le nom de fichier du modèle RKLLM. |
| Retourne | 0 indique que le modèle a été exporté et économisé; -1 indique que le modèle a échoué. |

<!-- PDF p.20; extraction unit 88 -->

Le code exemple est le suivant:

<!-- PDF p.20; extraction unit 89 -->

```text
ret = rkllm.export_rkllm(export_path = './model.rkllm'）
if ret != 0:
   print('Export model failed!')
```

<!-- PDF p.21; extraction unit 90 -->

#### 3.1.5 Conversion du modèle GPTQ {#315-gptq-model-conversion}

<!-- PDF p.21; extraction unit 91 -->

L'utilisateur peut convertir un modèle à point flottant en un modèle 4 bits/8 bits en utilisant l'outil de quantification open-source AutoGPTQ avant de le convertir en modèle RKLLM, en plus d'utiliser les algorithmes de quantification fournis dans les outils ci-dessus. Lorsque vous utilisez AutoGPTQ pour quantifier le modèle à point flottant, les paramètres suivants doivent être configurés :

<!-- PDF p.21; extraction unit 92 -->

```text
bits=4
sym=true
group_size=32/64/128
desc_act=false
bits=8
sym=true
group_size=128/256/512
desc_act=false
```

<!-- PDF p.21; extraction unit 93 -->

Voici un exemple de code pour convertir un modèle GPTQ au format HuggingFace en modèle RKLLM:

<!-- PDF p.21; extraction unit 94 -->

```text
modelpath = '/path/to/Model-Instruct-GPTQ-Int4'
llm = RKLLM()
ret = llm.load_huggingface(model=modelpath, model_lora = None,
device='cuda')
if ret != 0:
   print('Load model failed!')
   exit(ret)
# Build model
dataset = None
qparams = None
target_platform = "RK3576"
optimization_level = 1
quantized_dtype = "w4a16_g32" #w4a16_g64 or w4a16_g128
quantized_algorithm = "normal"
num_npu_core = 2
ret = llm.build(do_quantization=True,
optimization_level=optimization_level, quantized_dtype=quantized_dtype,
             quantized_algorithm=quantized_algorithm,
target_platform=target_platform, num_npu_core=num_npu_core,
extra_qparams=qparams, dataset=dataset)
if ret != 0:
   print('Build model failed!')
   exit(ret)
# Export rkllm model
ret = llm.export_rkllm(f"./{os.path.basename(modelpath)}_{quantized_dtype}_{target_platform}.rkllm")
if ret != 0:
   print('Export model failed!')
   exit(ret)
```

<!-- PDF p.22; extraction unit 95 -->

#### 3.1.6 Conversion de modèles personnalisés {#316-custom-model-conversion}

<!-- PDF p.22; extraction unit 96 -->

Si l'utilisateur a modifié la structure ou le nom du modèle, et que l'architecture globale modifiée est la suivante, il peut utiliser la fonction personnalisée pour convertir le modèle.

<!-- PDF p.22; extraction unit 97 -->

```text
           TOKEN_EMBD
             ↓
        embd_scale(optional)
             ↓
         ┌─ x
         │  ↓
         │  ATTN_NORM
         │  ↓
         │  attn
         │  ↓
         │  ATTN_POST_NORM(optional)
         │  ↓
         │  hidden_state_scale(optional)
         │  ↓
         │  cross attn(optional)
         │  ↓
   ┌─   └► +
   │
   │        ↓
   │     FFN_NORM
   │        ↓
   │        MLP
   │        ↓
   │   FFN_POST_NORM(optional)
   │        ↓
   │   hidden_state_scale(optional)
   │        ↓
   └───►   +

             ...
             ↓
         OUTPUT_NORM
             ↓
        lm_head_scale(optional)
             ↓
           OUTPUT
```

<!-- PDF p.22; extraction unit 98 -->

En prenant le modèle Qwen comme exemple, les noms de variables correspondants dans le fichier modeling_qwen.py doivent être remplis dans le fichier de configuration personnalisé comme suit.

<!-- PDF p.23; extraction unit 99 -->

```text
{
   "BLOCKNAME": "QWenBlock",
   "TOKEN_EMBD": "wte",
   "ATTN_NORM": "ln_1",
   "ATTN_Q_NORM": "",
   "ATTN_K_NORM": "",
   "CROSS_ATTN_NORM": "",
   "CROSS_ATTN_Q": "",
   "ATTN_Q": "",
   "ATTN_K": "",
   "ATTN_V": "",
   "ATTN_QKV": "attn.c_attn",
   "ATTN_KV": "",
   "KV_CONTINUOUS": "true",
   "ATTN_OUT": "attn.c_proj",
   "CROSS_ATTN_OUT": "",
   "ATTN_POST_NORM": "",
   "FFN_NORM": "ln_2",
   "FFN_UP": "mlp.w1",
   "FFN_GATE": "mlp.w2",
   "ACT_TYPE": "silu",
   "FFN_DOWN": "mlp.c_proj",
   "FFN_POST_NORM": "",
   "OUTPUT_NORM": "ln_f",
   "OUTPUT": "lm_head"
}
```

<!-- PDF p.23; extraction unit 100 -->

Les options disponibles pour ACT_TYPE sont ["silu", "gelu", "relu", "fatrelu", "squarelu", "swiglu"]. ATTN_NORM et FFN_NORM ne prennent en charge que RMSNorm.

<!-- PDF p.23; extraction unit 101 -->

Si ATTN_QKV ou ATTN_KV est utilisé, il faut confirmer si les poids peuvent être divisés en K&#124;V contigus. S'ils sont contigus, définissez KV_CONTINUOUS à true. Par exemple, les poids c_attn dans le modèle Qwen sont stockés de façon contiguë et peuvent être séquentiellement divisés en Q, K et V par taille. En revanche, les poids wqkv dans le modèle InternLM2 sont stockés de manière non continue, avec Q, K et V entrelacés par head_dim.

<!-- PDF p.23; extraction unit 102 -->

La définition de fichier modeling_qwen.py pour le modèle Qwen 1.8B est la suivante:

<!-- PDF p.24; extraction unit 103 -->

```text
class QWenLMHeadModel(QWenPreTrainedModel):
     def __init__(self, config):
       super().__init__(config)
         self.transformer = QWenModel(config)
         self.lm_head = nn.Linear(config.hidden_size,
config.vocab_size, bias=False)
class QWenModel(QWenPreTrainedModel):
   _keys_to_ignore_on_load_missing = ["attn.masked_bias"]

   def __init__(self, config):
       super().__init__(config)
       self.wte = nn.Embedding(self.vocab_size, self.embed_dim)
       self.ln_f = RMSNorm(
          self.embed_dim,
          eps=config.layer_norm_epsilon,
       )
class QWenBlock(nn.Module):
   def __init__(self, config):
       super().__init__()
       hidden_size = config.hidden_size
       self.bf16 = config.bf16

       self.ln_1 = RMSNorm(
          hidden_size,
          eps=config.layer_norm_epsilon,
       )
       self.attn = QWenAttention(config)
       self.ln_2 = RMSNorm(
          hidden_size,
          eps=config.layer_norm_epsilon,
       )
       self.mlp = QWenMLP(config)
class QWenAttention(nn.Module):
   def __init__(self, config):
       super().__init__()

       self.c_attn = nn.Linear(config.hidden_size, 3 *
self.projection_size)

       self.c_proj = nn.Linear(
          config.hidden_size, self.projection_size, bias=not
config.no_bias
       )

class QWenMLP(nn.Module):
   def __init__(self, config):
       super().__init__()
       self.w1 = nn.Linear(
          config.hidden_size, config.intermediate_size // 2, bias=not
config.no_bias
       )
       self.w2 = nn.Linear(
          config.hidden_size, config.intermediate_size // 2, bias=not
config.no_bias
       )
       ff_dim_in = config.intermediate_size // 2
       self.c_proj = nn.Linear(ff_dim_in, config.hidden_size, bias=not
config.no_bias)
```

<!-- PDF p.25; extraction unit 104 -->

Pour la conversion de modèles sur mesure, y compris les modèles avec support d'attention croisée, nous fournissons une structure de référence de modèle Hugging Face. Le fichier de configuration pour la personnalisation est le suivant:

<!-- PDF p.25; extraction unit 105 -->

```text
{
   "BLOCKNAME": "CustomDecoderLayer",
   "TOKEN_EMBD": "embed_tokens",
   "ATTN_NORM": "input_layernorm",
   "ATTN_Q_NORM": "",
   "ATTN_K_NORM": "",
   "CROSS_ATTN_NORM": "cross_layernorm",
   "CROSS_ATTN_Q": "cross_attn.cross_q_proj",
   "ATTN_Q": "",
   "ATTN_K": "",
   "ATTN_V": "",
   "ATTN_QKV": "self_attn.qkv_proj",
   "ATTN_KV": "",
   "KV_CONTINUOUS": "true",
   "ATTN_OUT": "self_attn.o_proj",
   "CROSS_ATTN_OUT": "cross_attn.cross_o_proj",
   "ATTN_POST_NORM": "",
   "FFN_NORM": "post_attention_layernorm",
   "FFN_UP": "mlp.up_proj",
   "FFN_GATE": "mlp.gate_proj",
   "ACT_TYPE": "silu",
   "FFN_DOWN": "mlp.down_proj",
   "FFN_POST_NORM": "",
   "OUTPUT_NORM": "norm",
   "OUTPUT": "lm_head"
}
```

<!-- PDF p.25; extraction unit 106 -->

#### 3.1.7 Mise à jour pour le modèle de l'ancienne version {#317-update-for-old-version-model}

<!-- PDF p.25; extraction unit 107 -->

Comme la version 1.0.2 diffère considérablement de la version 1.1 et des versions ultérieures, la fonction rkllm.update_rkllm() est fournie pour mettre à jour le modèle 1.0.2 vers la dernière version. Lors de la mise à jour du modèle, il n'est pas nécessaire d'effectuer les étapes de chargement et de construction du modèle mentionnées plus haut. La mise à jour peut être effectuée directement via cette interface, et après la mise à jour, les paramètres tels que le type de quantification du modèle restent inchangés. Voici une description de la fonction et de ses paramètres:

<!-- PDF p.26; extraction unit 108 -->

Tableau 3-5 Spécifications de l'interface pour la fonction update_rkllm

<!-- PDF p.26; extraction unit 109 -->

| Fonction | update_rkllm |
| --- | --- |
| Présentation | Mettre à jour le modèle de la version 1.0.2 à la dernière version |
| Paramètres | modèle: Le chemin vers le modèle RKLLM de la version 1.0.2. |
| Retourne | 0 indique que la mise à jour du modèle a été réussie; -1 indique que la mise à jour du modèle a échoué. |

<!-- PDF p.26; extraction unit 110 -->

Le code exemple est le suivant:

<!-- PDF p.26; extraction unit 111 -->

```text
ret = llm.update_rkllm(model = "./model_1.0.2version.rkllm")
if ret != 0:
   print('Load model failed!')
   exit(ret)
```

<!-- PDF p.26; extraction unit 112 -->

#### 3.1.8 Évaluation de l'exactitude de la simulation {#318-simulation-accuracy-evaluation}

<!-- PDF p.26; extraction unit 113 -->

Après avoir construit le modèle RKLLM par la fonction rkllm.build(), l'utilisateur peut effectuer une évaluation de la précision de simulation sur le PC en utilisant la fonction rkllm.get_logits(). Les définitions de paramètres spécifiques pour la fonction rkllm.get_logits() sont les suivantes:

<!-- PDF p.26; extraction unit 114 -->

Tableau 3-6 Spécifications de l'interface pour la fonction get_logits

<!-- PDF p.26; extraction unit 115 -->

| Fonction | get_logits |
| --- | --- |
| Présentation | Utilisé pour l'évaluation de la précision de simulation sur le PC. |
| Paramètres | entrées : Le format d'entrée de simulation est le même que l'inférence du modèle Hugging Face. Un exemple est le suivant : {"input_ids" : "", "top_k" : 1, ...} |
| Retourne | Les valeurs logits déduites par le modèle. |

<!-- PDF p.26; extraction unit 116 -->

Exemple de code pour l'utilisation de cette fonction pour effectuer des tests PPL (perplexité) sur l'ensemble de données Wikitext est comme suit:

<!-- PDF p.27; extraction unit 117 -->

```text
def eval_wikitext(llm):
   seqlen = 512
   tokenizer = AutoTokenizer.from_pretrained(
       modelpath,
       trust_remote_code=True
       )
   #Dataset download link:
   #https://huggingface.co/datasets/Salesforce/wikitext/tree/main/wikitext-2-raw-v1
   testenc = load_dataset("parquet", data_files='./wikitext/wikitext-2-raw-1/test-00000-of-00001.parquet', split='train')
   testenc = tokenizer(
       "\n\n".join(testenc['text']),
       return_tensors="pt").input_ids
   nsamples = testenc.numel() // seqlen
   nlls = []
   for i in tqdm(range(nsamples), desc="eval_wikitext: "):
       batch = testenc[:, (i * seqlen): ((i + 1) * seqlen)]
       inputs = {"input_ids": batch}
       lm_logits = llm.get_logits(inputs)
       if lm_logits is None:
          print("get logits failed!")
          return
       shift_logits = lm_logits[:, :-1, :]
       shift_labels = batch[:, 1:].to(lm_logits.device)
       loss_fct = nn.CrossEntropyLoss().to(lm_logits.device)
       loss = loss_fct(shift_logits.view(-1, shift_logits.size(-1)),
shift_labels.view(-1))
       neg_log_likelihood = loss.float() * seqlen
       nlls.append(neg_log_likelihood)
   ppl = torch.exp(torch.stack(nlls).sum() / (nsamples * seqlen))
   print(f'wikitext-2-raw-1-test ppl: {round(ppl.item(), 2)}')
```

<!-- PDF p.27; extraction unit 118 -->

#### 3.1.9 Inférence simulée du modèle {#319-simulated-model-inference}

<!-- PDF p.27; extraction unit 119 -->

Après que l'utilisateur ait construit le modèle RKLLM en utilisant la fonction rkllm.build(), il peut effectuer une inférence simulée sur le PC en utilisant la fonction rkllm.chat_model(). Les définitions de paramètres spécifiques pour la fonction rkllm.chat_model() sont les suivantes:

<!-- PDF p.27; extraction unit 120 -->

Tableau 3-7 Spécifications de l'interface pour la fonction chat_model

<!-- PDF p.27; extraction unit 121 -->

| Fonction | chat_model |
| --- | --- |
| Présentation | Utilisé pour simuler l'inférence du modèle sur le PC. |
| Paramètres | messages : L'entrée de texte, qui doit inclure les instructions appropriées. args : Paramètres de configuration d'inférence, tels que les paramètres d'échantillonnage comme top_k. |
| Retourne | Les valeurs logits déduites par le modèle. |

<!-- PDF p.28; extraction unit 122 -->

Le code exemple est le suivant:

<!-- PDF p.28; extraction unit 123 -->

```text
args ={
   "max_length":128,
   "top_k":1,
   "temperature":0.8,
   "do_sample":True,
   "repetition_penalty":1.1
   }

mesg = "Human: How’s the weather today?\nAssistant:"
print(llm.chat_model(mesg, args))
```

<!-- PDF p.28; extraction unit 124 -->

Les opérations ci-dessus couvrent toutes les étapes de conversion et de quantification des modèles dans la boîte à outils RKLLM. Selon les différentes exigences et les différents scénarios d'application, les utilisateurs peuvent choisir différentes options de configuration et méthodes de quantification pour les paramètres personnalisés, ce qui facilite le déploiement ultérieur.

<!-- PDF p.28; extraction unit 125 -->

### 3.2 Mise en oeuvre de l'inférence côté conseil {#32-inference-implementation-in-board-side}

<!-- PDF p.28; extraction unit 126 -->

Ce chapitre présente l'utilisation des fonctions générales d'interface API. Les utilisateurs peuvent se référer au contenu de ce chapitre pour construire le code C++ et mettre en œuvre l'inférence des modèles RKLLM sur le tableau pour obtenir des résultats d'inférence. La mise en oeuvre de l'inférence côté conseil RKLLM est la suivante :

1) Définir la fonction callback callback().

2) Définir la structure du paramètre RKLLM RKLLMMParam.

3) Initialiser le modèle RKLLM avec rkllm_init().

4) Effectuer l'inférence du modèle avec rkllm_run().

5) Traiter les résultats d'inférence en temps réel retournés par la fonction callback callback().

6) Détruire le modèle RKLLM et libérer les ressources avec rkllm_destroy(). Dans les parties suivantes du présent chapitre, le document fournira des explications détaillées sur chaque étape du processus et des explications détaillées sur les fonctions en cause.

<!-- PDF p.29; extraction unit 127 -->

#### 3.2.1 Définir la fonction de rappel {#321-define-callback-function}

<!-- PDF p.29; extraction unit 128 -->

La fonction callback est utilisée pour recevoir les résultats en temps réel du modèle RKLLM. Il est lié pendant l'initialisation de RKLLM et produit en continu des résultats à la fonction callback pendant le processus d'inférence du modèle RKLLM, ne retournant qu'un jeton à chaque fois. Voici un exemple que la fonction callback imprime les résultats de sortie en temps réel sur le terminal :

<!-- PDF p.29; extraction unit 129 -->

```text
int callback(RKLLMResult* result, void* userdata, LLMCallState state)
{
   if(state == LLM_RUN_NORMAL){
       printf("%s", result->text);
   }
   if (state == LLM_RUN_FINISH) {
       printf("finish\n");
   } else if (state == LLM_RUN_ERROR){
       printf("\run error\n");
   }
   return 0;
}
```

<!-- PDF p.29; extraction unit 130 -->

1) LLMCallState est un drapeau de statut, dont la définition spécifique est la suivante:

<!-- PDF p.29; extraction unit 131 -->

Tableau 3-8 Explication des drapeaux de statut de l'État de LLMCall

<!-- PDF p.29; extraction unit 132 -->

| Définition | LLMCallÉtat |
| --- | --- |
| Présentation | Utilisé pour indiquer l'état d'exécution actuel de RKLLM. |
| Valeurs de dénombrement | LLM_RUN_NORMAL : indique que le modèle RKLLM est actuellement en train de déduire ; LLM_RUN_FINISH : indique que le modèle RKLLM a terminé l'inférence ; LLM_RUN_WAITING : indique que le caractère actuellement décodé de RKLLM n'est pas un codage UTF-8 complet et doit être concaténé avec le résultat suivant du décodage ; LLM_RUN_ERROR : indique qu'une erreur s'est produite pendant l'inférence ; |

<!-- PDF p.29; extraction unit 133 -->

Pendant le processus de conception de la fonction callback, les utilisateurs peuvent définir différents comportements post-traitement en fonction des différents états de LLMCallState.

<!-- PDF p.29; extraction unit 134 -->

2) RKLLMResult est une structure de valeur de retour, et sa définition spécifique est la suivante:

<!-- PDF p.30; extraction unit 135 -->

Tableau 3-9 Explication de la structure des résultats de RKLLM

<!-- PDF p.30; extraction unit 136 -->

| Définition | RKLLMRésultat |
| --- | --- |
| Présentation | Utilisé pour renvoyer le résultat généré par l'inférence courante. |
| Champs de structure | texte de const char* : indique le contenu du texte généré par l'inférence courante ; int32_t token_id : indique le token_id généré par l'inférence courante ; RKLLMResultLogits logits : Représente les informations logits générées pendant l'inférence courante, seulement renvoyées lorsque RKLLMInferMode est défini à RKLLM_INFER_GET_LOGITS ; RKLLMPerfStat perf: Indique les statistiques de performance à la fin de l'inférence actuelle; les données ne sont retournées que dans l'état RKLLM_RUN_FINISH. |

<!-- PDF p.30; extraction unit 137 -->

3) RKLLMResultLogits est une structure de valeur de retour, et sa définition spécifique est la suivante:

<!-- PDF p.30; extraction unit 138 -->

Tableau 3-9 Explication des résultatsLogits de RKLLMStructure

<!-- PDF p.30; extraction unit 139 -->

| Définition | RKLLMResultLogits |
| --- | --- |
| Présentation | Utilisé pour renvoyer les logits générés par inférence. |
| Champs de structure | const float* logits: indique les logits générés par l'inférence courante; int vocab_size:indique le token_id généré par l'inférence courante; int num_tokens: indique le nombre de jetons retournés; les utilisateurs peuvent calculer la taille des logits en fonction de vocab_size et num_tokens; |

<!-- PDF p.30; extraction unit 140 -->

Pendant le processus de conception de la fonction callback, les utilisateurs peuvent définir différents comportements post-traitement en fonction des valeurs dans RKLLMResult.

<!-- PDF p.30; extraction unit 141 -->

#### 3.2.2 Définir RKLLMParam {#322-define-rkllmparam}

<!-- PDF p.30; extraction unit 142 -->

La structure RKLLMParam est utilisée pour décrire et définir l'information détaillée de RKLLM. La définition spécifique est la suivante:

<!-- PDF p.31; extraction unit 143 -->

Tableau 3-10 Explication de la structure RKLLMParam

<!-- PDF p.31; extraction unit 144 -->

| Définition | RKLLMParam |
| --- | --- |
| Présentation | Utilisé pour définir les paramètres détaillés du modèle RKLLM. |
| Champs de structure | const char* model_path: le chemin vers le fichier modèle RKLLM; int32_t num_npu_core: le nombre de cœurs NPU utilisés lors de l'inférence du modèle; La plate-forme "RK3576" a une plage configurable [1, 2]; tandis que la "RK3588" est [1, 3]; bool use_gpu: si utiliser GPU pour l'accélération préremplie, l'option par défaut est fausse; int32_t max_context_len : la longueur maximale du contexte pendant l'inférence; int32_t max_new_tokens : le nombre maximal de jetons générés dans l'inferencing; int32_t top_k : l'échantillonnage de la partie supérieure du k est une méthode de génération de texte qui ne sélectionne la partie suivante que des jetons de la partie supérieure du k avec les probabilités les plus élevées prévues par le modèle. Cette méthode permet de réduire le risque de générer des jetons peu probables ou sans signification. Une valeur supérieure à la k (p. ex. 100) tiendra compte de choix plus nombreux, ce qui entraînera une génération de texte plus diversifiée, tandis qu'une valeur inférieure (p. ex. 10) se concentrera sur les jetons les plus probables, générant ainsi un texte plus conservateur. La valeur par défaut est 40; float top_p: top-p samplement, également connu sous le nom d'échantillonnage de noyau, est une autre méthode de génération de texte qui sélectionne le jeton suivant à partir d'un groupe de jetons avec des probabilités cumulatives d'au moins p. Cette méthode permet d'équilibrer la diversité et la qualité en tenant compte des probabilités de jetons et du nombre de jetons échantillonnés. Une valeur supérieure à la valeur de p (p. ex. 0,95) donne lieu à une génération de texte plus diversifiée, tandis qu'une valeur inférieure (p. ex. 0,5) génère un texte plus ciblé et plus conservateur. La valeur par défaut est 0,9; température de flottement: un hyperparamètre qui contrôle le caractère aléatoire du texte généré en ajustant la distribution de probabilité des jetons de sortie. Une température plus élevée (p. ex. 1,5) rend la sortie plus aléatoire et créative. Lorsque la température est élevée, le modèle envisage davantage d'options avec des probabilités plus faibles lors de la sélection du jeton suivant, ce qui entraîne des sorties plus diverses et inattendues. Une température plus basse (p. ex. 0,5) rend la production plus ciblée et plus prudente. Les températures plus basses signifient que le modèle est plus susceptible de choisir des jetons à haute probabilité, ce qui donne des résultats plus cohérents et prévisibles. Dans le cas extrême d'une température de 0, le modèle choisit toujours le jeton le plus probable, ce qui donne des sorties identiques à chaque fois. Pour équilibrer le caractère aléatoire et le déterminisme et s'assurer que la sortie n'est ni trop uniforme et prévisible, ni trop aléatoire et chaotique, la valeur par défaut est 0,8; flotter repeat_penalty: contrôle l'apparition de répétitions de séquences symboliques dans le texte généré, aidant ainsi à empêcher le modèle de générer du texte répétitif ou monotone. Une valeur plus élevée (p. ex. 1,5) impose une pénalité plus forte aux répétitions, tandis qu'une valeur plus faible (p. ex. 0,9) est plus clémente. La valeur par défaut est 1.1; flotter frequency_penalty: un facteur de pénalisation de la répétition mot/phrase, réduisant la probabilité d'utiliser des mots/phrases avec des fréquences plus élevées dans l'ensemble et augmentant la probabilité d'utiliser ceux avec des fréquences plus basses. Cela peut conduire à une diversification du texte généré, mais pourrait aussi entraîner des textes difficiles à comprendre ou non comme prévu. La plage est [-2.0, 2.0], avec une valeur par défaut de 0; int32_t mirostat: un algorithme qui maintient activement la qualité du texte généré dans la plage prévue pendant le processus de génération de texte. Il vise à trouver un équilibre entre cohérence et diversité, en évitant les productions de mauvaise qualité causées par des répétitions excessives (piège de buse) ou des incohérences (piège de confusion). L'espace des valeurs est {0, 1, 2}, où 0 indique ne pas activer l'algorithme, 1 indique utiliser l'algorithme du mirostat, et 2 indique utiliser l'algorithme du mirostat 2.0; flotter mirostat_tau: une option définissant l'entropie cible pour le mirostat, représentant la valeur de perplexité attendue du texte généré. L'ajustement de l'entropie cible permet de contrôler l'équilibre entre cohérence et diversité dans le texte généré. Des valeurs plus basses se traduiraient par un texte plus concentré et cohérent, tandis que des valeurs plus élevées mèneraient à une plus grande diversification du texte, éventuellement avec une cohérence moindre. La valeur par défaut est 5.0; flotter mirostat_eta: une option qui définit le taux d'apprentissage du mirostat, ce qui influence la réactivité de l'algorithme à la rétroaction sur le texte généré. Un taux d'apprentissage plus faible se traduira par un ajustement plus lent, tandis qu'un taux d'apprentissage plus élevé rendra l'algorithme plus sensible. La valeur par défaut est 0.1; bool skip_special_token: si vous devez sauter des jetons spéciaux et ne pas les afficher, comme le jeton de fin de séquence &lt;EOS&gt;. bool is_async: si vous devez utiliser le mode asynchrone. const char img_start*: option pour définir le marqueur de démarrage pour l'encodage d'image multimodale, qui doit être configuré en mode d'entrée multimodal. const char img_end*: option pour définir le marqueur final pour l'encodage d'image multimodale, qui doit être configuré en mode d'entrée multimodal. const char img_content*: option pour définir le marqueur de contenu pour l'encodage d'image multimodale, qui doit être configuré en mode d'entrée multimodal. n_keep: Le nombre d'entrées de cache à conserver au début lors de la suppression du cache KV. Dans les conversations multi-tours, la valeur n_keep doit être au moins aussi longue que la longueur system_prompt. RKLLMExtendParam extend_param: les paramètres spéciaux pour contrôler l'inférence. |

<!-- PDF p.34; extraction unit 147 -->

Tableau 3-11 Explication de la structure de RKLLMExtendParam

<!-- PDF p.34; extraction unit 148 -->

| Définition | RKLLMExtendParam |
| --- | --- |
| Présentation | Les paramètres spéciaux pour contrôler l'inférence. |
| Champs de structure | int32_t base_domain_id : contrôle à partir de quel domaine le modèle RKLLM commence l'initialisation, par défaut 0. int8_t embed_flash: Contrôle l'opportunité de stocker le vocabulaire du modèle en mémoire flash pour sauvegarder la mémoire. Régler à 0 pour désactiver et 1 pour activer. int8_t enabled_cpus_num : Définit le nombre de processeurs à utiliser pour l'inférence. La gamme varie selon le modèle de puce. Pour RK3588/3576, la plage est de 1-8; pour RK3562, la plage est de 1-4, avec la valeur par défaut de 4. uint32_t enabled_cpus_mask : Utilise un masque binaire pour configurer les cœurs CPU spécifiques utilisés pour l'inférence. Dans rkllm.h, les macros sont prédéfinies pour représenter les numéros CPU, et vous pouvez les configurer en utilisant le format CPU4 &#124; CPU5 &#124; CPU6 &#124; CPU7. uint8_t n_batch : Définit le niveau de l'inférence parallèle; la valeur par défaut est 1. int8_t use_cross_attn : Définit s'il faut activer l'attention croisée. |

<!-- PDF p.34; extraction unit 149 -->

Dans la construction du code réel, RKLLMParam doit appeler la fonction rkllm_createDefaultParam() pour initialiser sa définition et définir les paramètres correspondants du modèle selon les exigences. Le code de l'échantillon est le suivant:

<!-- PDF p.34; extraction unit 150 -->

```text
RKLLMParam param = rkllm_createDefaultParam();
param.model_path = "model.rkllm";
param.top_k = 1;
param.max_new_tokens = 256;
param.max_context_len = 512;
```

<!-- PDF p.34; extraction unit 151 -->

#### 3.2.3 Définir la structure d'entrée {#323-define-input-struct}

<!-- PDF p.34; extraction unit 152 -->

Pour pouvoir utiliser différents types de données d'entrée, la structure d'entrée RKLLMInput est définie, qui accepte actuellement quatre types d'entrées : texte, image et texte, identifiants de jeton et vecteurs codés. La définition spécifique est la suivante:

<!-- PDF p.35; extraction unit 153 -->

Tableau 3-12 Explication de la structure d'entrée RKLLM

<!-- PDF p.35; extraction unit 154 -->

| Définition | RKLLMInput |
| --- | --- |
| Présentation | Utilisé pour recevoir différentes formes de données d'entrée. |
| Champs de structure | RKLLMInputType input_type: mode d'entrée; rôle de char* const: type d'entrée, valeurs optionnelles: ["utilisateur", "outil"]; bool enable_thinking: si activer le mode de pensée de Qwen3; union: Utilisé pour stocker différents types de données d'entrée, notamment les formulaires suivants: char de const prompt_input*: entrée de l'invite de texte, utilisé pour passer le texte en langage naturel; RKLLMMBedInput embed_input: Entrée vectorielle d'intégration, représentant les vecteurs de fonctionnalités traitées; RKLLMTokenInput token_input: Entrée token, utilisée pour passer la séquence tokenized tokenized tokenized token; RKLLMMultiModalInput multimodal_input: Entrée multimodale, qui peut passer des données multimodales, telles que l'entrée combinée d'images et de texte; |

<!-- PDF p.35; extraction unit 155 -->

Tableau 3-13 Explication de la structure du type d'entrée RKLLM

<!-- PDF p.35; extraction unit 156 -->

| Définition | Type d'entrée RKLLM |
| --- | --- |
| Présentation | Utilisé pour représenter le type de données d'entrée. |
| Valeurs de dénombrement | RKLLM_INPUT_PROMPT : Indique que les données d'entrée sont du texte simple. RKLLM_INPUT_TOKEN : Indique que les données d'entrée sont des identifiants de jeton. RKLLM_INPUT_EMBED : Indique que les données d'entrée sont des vecteurs encodés. RKLLM_INPUT_MULTIMODAL : Indique que les données d'entrée sont constituées d'images et de texte. |

<!-- PDF p.36; extraction unit 157 -->

Lorsque les données d'entrée sont du texte simple, elles peuvent être entrées directement en utilisant input_data. Lorsque les données d'entrée sont constituées d'ID jeton, de vecteurs codés, ou d'images et de texte, l'entrée RKLLM doit être utilisée en conjonction avec les structures RKLLMTokenInput, RKLLMembredInput et RKLLMMultiModalInput. L'introduction spécifique est la suivante:

<!-- PDF p.36; extraction unit 158 -->

1) RKLLMTokenInput est la structure d'entrée qui reçoit les identifiants de jeton. La définition spécifique est la suivante:

<!-- PDF p.36; extraction unit 159 -->

Tableau 3-14 Explication de la structure d'entrée RKLLM

<!-- PDF p.36; extraction unit 160 -->

| Définition | RKLLMInput d'entrée |
| --- | --- |
| Présentation | Utilisé pour recevoir les données token_id. |
| Champs de structure | int32_t input_ids*: Pointeur mémoire pour les identifiants de jeton d'entrée. size_t n_tokens : Le nombre de jetons dans les données d'entrée. |

<!-- PDF p.36; extraction unit 161 -->

2) RKLLMembedInput est la structure d'entrée qui reçoit les vecteurs encodés. La définition spécifique est la suivante:

<!-- PDF p.36; extraction unit 162 -->

Tableau 3-15 Explication de la structure d'entrée RKLLMEMombed

<!-- PDF p.36; extraction unit 163 -->

| Définition | RKLLMEMombedInput |
| --- | --- |
| Présentation | Utilisé pour recevoir des données d'intégration. |
| Champs de structure | float edge*: Pointeur mémoire pour les edenses de jeton d'entrée. size_t n_tokens: Le nombre de jetons dans les données d'entrée. |

<!-- PDF p.36; extraction unit 164 -->

3) RKLLMMultiModalInput est la structure d'entrée qui reçoit les images et le texte. La définition spécifique est la suivante:

<!-- PDF p.37; extraction unit 165 -->

Tableau 3-16 Explication de la structure d'entrée multimodale RKLLM

<!-- PDF p.37; extraction unit 166 -->

| Définition | RKLLMMultiModalInput |
| --- | --- |
| Présentation | Utilisé pour recevoir des images et des données texte. |
| Champs de structure | char prompt*: Pointeur mémoire pour le texte d'entrée. flotter image_embed*: Pointeur mémoire pour l'intégration de l'image d'entrée. size_t n_image_tokens : Le nombre de jetons pour l'intégration d'image en entrée. size_t n_image : nombre d'images d'entrée ; prend en charge l'entrée de plusieurs images consécutives. size_t image_width: largeur de l'image d'entrée utilisée pour le calcul des emboîtements, utilisée pour les paramètres de calcul de mrope. size_t image_height: hauteur de l'image d'entrée utilisée pour l'intégration des données, utilisée pour les paramètres de calcul de mrope. |

<!-- PDF p.37; extraction unit 167 -->

RKLLM prend en charge différents modes d'inférence et définit la structure RKLLMInferParam. Il supporte actuellement l'inférence conjointe avec les modèles LoRA préchargés pendant le processus d'inférence, ou enregistrant un Cache Prompt pour une accélération ultérieure de l'inférence. La définition spécifique est la suivante:

<!-- PDF p.38; extraction unit 168 -->

Tableau 3-17 Explication de la structure de l'inferParam RKLLM

<!-- PDF p.38; extraction unit 169 -->

| Définition | RKLLMInferParam |
| --- | --- |
| Présentation | Utilisé pour définir différents modes d'inférence. |
| Champs de structure | Mode RKLLMInferMode: Mode d'inférence, prenant en charge le mode d'inférence normal RKLLM_INFER_GENERATE et le mode d'inférence supplémentaire RKLLM_INFER_GET_LOGITS. RKLLMLORAParam lora_params*: Configuration du paramètre pour la LoRA utilisée lors de l'inférence, utilisée pour sélectionner la LoRA à déduire lorsque plusieurs LoRA sont chargés. Réglez à NULL si LoRA n'est pas nécessaire. RKLLMPromptCacheParam prompt_cache_params*: Configuration du paramètre pour utiliser le Cache Prompt pendant l'inférence. Réglez à NULL si la génération de Cache de Prompt n'est pas nécessaire. keep_history : Indique s'il faut conserver le contexte historique pendant l'inférence. Réglé à 1 pour les conversations multi-tours. |

<!-- PDF p.38; extraction unit 170 -->

Tableau 3-18 Explication de la structure du RKLLMLORAParam

<!-- PDF p.38; extraction unit 171 -->

| Définition | RKLLMLORAParam |
| --- | --- |
| Présentation | Utilisé pour définir les paramètres d'utilisation de LoRA pendant l'inférence. |
| Champs de structure | omble de mèche lora_adapter_name *: Le nom de la LoRA utilisée lors de l'inférence. |

<!-- PDF p.38; extraction unit 172 -->

Tableau 3-19 Explication de la structure de la Param RKLLMPromptCache

<!-- PDF p.38; extraction unit 173 -->

| Définition | RKLLMPromptCacheParam |
| --- | --- |
| Présentation | Utilisé pour définir les paramètres d'utilisation de Prompt Cache pendant l'inférence. |
| Champs de structure | int save_prompt_cache : Indique s'il faut enregistrer le cache Prompt pendant l'inférence. 1 signifie qu'il est nécessaire, et 0 signifie qu'il n'est pas. const char prompt_cache_path*: Chemin pour enregistrer la cache de la pompe. Si elle n'est pas définie, elle est par défaut "./prompt_cache.bin=". |

<!-- PDF p.39; extraction unit 174 -->

Voici un exemple d'utilisation de RKLLMPromptCacheParam pour l'inférence:

<!-- PDF p.39; extraction unit 175 -->

```text
// Initialize and Set Prompt Cache Parameters(if needed)
RKLLMPromptCacheParam prompt_cache_params;
// Enable saving Prompt Cache
prompt_cache_params.save_prompt_cache = true;
// Specify cache file path
prompt_cache_params.prompt_cache_path = "./prompt_cache.bin";
rkllm_infer_params.prompt_cache_params = &prompt_cache_params;
```

<!-- PDF p.39; extraction unit 176 -->

#### 3.2.4 Initialiser le modèle {#324-initialize-model}

<!-- PDF p.39; extraction unit 177 -->

Avant d'initialiser le modèle, il est nécessaire de définir la poignée LLMHandle à l'avance. Cette poignée est utilisée pour les processus d'initialisation, d'inférence et de libération des ressources du modèle. Il est important de noter que ce n'est qu'en unifiant l'objet de la poignée LLMHandle sur ces trois processus que le processus d'inférence du modèle peut être complété correctement. Avant l'inférence du modèle, les utilisateurs doivent terminer l'initialisation du modèle par la fonction rkllm_init(). La définition de la fonction spécifique est la suivante:

<!-- PDF p.39; extraction unit 178 -->

Tableau 3-20 Spécifications d'interface pour la fonction rkllm_init

<!-- PDF p.39; extraction unit 179 -->

| Fonction | rkllm_init |
| --- | --- |
| Présentation | Utilisé pour initialiser les paramètres spécifiques et les paramètres d'inférence pour le modèle RKLLM. |
| Paramètres | Poignée LLMHandle* : modèle de registre à la poignée correspondante pour les appels ultérieurs d'inférence et de sortie ; RKLLMParam* param : la structure de paramètre définie pour le modèle ; LLMResultCallback callback : fonction callback utilisée pour recevoir et traiter les sorties en temps réel du modèle ; |
| Retourne | 0 indique que le processus d'initialisation est normal; -1 indique une défaillance d'initialisation; |

<!-- PDF p.39; extraction unit 180 -->

Le code exemple est le suivant:

<!-- PDF p.39; extraction unit 181 -->

```text
LLMHandle llmHandle = nullptr;
rkllm_init(&llmHandle, &param, callback);
```

<!-- PDF p.40; extraction unit 182 -->

#### 3.2.5 Modèle d'inférence {#325-inference-model}

<!-- PDF p.40; extraction unit 183 -->

Après avoir terminé le processus d'initialisation du modèle RKLLM, les utilisateurs peuvent effectuer une inférence de modèle en utilisant la fonction rkllm_run(). Les résultats de l'inférence en temps réel peuvent être traités en utilisant la fonction callback prédéfinie lors de l'initialisation. La définition de la fonction spécifique de rkllm_run() est la suivante:

<!-- PDF p.40; extraction unit 184 -->

Tableau 3-21 Spécification de l'interface pour la fonction rkllm_run

<!-- PDF p.40; extraction unit 185 -->

| Fonction | rkllm_run |
| --- | --- |
| Présentation | Utilisé pour réaliser l'inférence de résultat en utilisant le modèle initialisé RKLLM. |
| Paramètres | Poignée LLMHandle : la poignée cible enregistrée lors de l'initialisation du modèle. RKLLMInput rkllm_input*: Données d'entrée pour l'inférence du modèle. Pour plus de détails, voir la section 3.2.3 sur la définition de la structure d'entrée. RKLLMInferParam rkllm_infer_params*: Paramètre passant pendant le processus d'inférence du modèle. Pour plus de détails, voir la section 3.2.3 sur la définition de la structure d'entrée. vali* userdata: le pointeur de fonction défini par l'utilisateur, généralement défini à NULL par défaut. |
| Retourne | 0 indique que l'inférence du modèle fonctionne normalement; -1 indique une défaillance dans l'appel de l'inférence du modèle; |

<!-- PDF p.40; extraction unit 186 -->

#### 3.2.6 Inférence de modèle intermittente {#326-interrupt-model-inference}

<!-- PDF p.40; extraction unit 187 -->

Pendant l'inférence du modèle, les utilisateurs peuvent appeler la fonction rkllm_abort() pour interrompre le processus d'inférence. La définition de la fonction spécifique est la suivante:

<!-- PDF p.40; extraction unit 188 -->

Tableau 3-22 Spécifications d'interface pour la fonction rkllm_abort

<!-- PDF p.40; extraction unit 189 -->

| Fonction | Abandon |
| --- | --- |
| Présentation | Utilisé pour interrompre le processus d'inférence du modèle RKLLM. |
| Paramètres | Poignée LLMHandle : la poignée cible enregistrée lors de l'initialisation du modèle; |
| Retourne | 0 indique une interruption réussie du modèle; -1 indique une défaillance du modèle. |

<!-- PDF p.41; extraction unit 190 -->

#### 3.2.7 Modèle de libération {#327-release-model}

<!-- PDF p.41; extraction unit 191 -->

Après avoir terminé tous les appels d'inférence de modèle, les utilisateurs doivent appeler la fonction rkllm_destroy() pour détruire le modèle RKLLM et libérer les ressources informatiques CPU, GPU et NPU allouées, pour utilisation par d'autres processus ou modèles. La définition de la fonction spécifique est la suivante:

<!-- PDF p.41; extraction unit 192 -->

Tableau 3-23 Spécification de l'interface pour la fonction rkllm_destroy

<!-- PDF p.41; extraction unit 193 -->

| Fonction | rkllm_ détruire |
| --- | --- |
| Présentation | Utilisé pour détruire le modèle RKLLM et libérer toutes les ressources informatiques. |
| Paramètres | Poignée LLMHandle : la poignée cible enregistrée lors de l'initialisation du modèle; |
| Retourne | 0 indique la destruction et la libération réussies du modèle RKLLM; -1 indique une défaillance dans la libération du modèle. |

<!-- PDF p.41; extraction unit 194 -->

Le code exemple est le suivant:

<!-- PDF p.41; extraction unit 195 -->

```text
// llmHandle is the the target handle registered
rkllm_destroy(llmHandle);
```

<!-- PDF p.41; extraction unit 196 -->

#### 3.2.8 Modèle LoRA de charge {#328-load-lora-model}

<!-- PDF p.41; extraction unit 197 -->

RKLLM prend en charge l'exécution des modèles LoRA en même temps que le modèle de base pendant l'inférence. Avant d'invoquer l'interface rkllm_run, vous pouvez charger un modèle LoRA via l'interface rkllm_load_lora. RKLLM permet de charger plusieurs modèles LoRA ; chaque appel à rkllm_load_lora charge un modèle LoRA. La définition de la fonction spécifique est la suivante:

<!-- PDF p.41; extraction unit 198 -->

Tableau 3-24 Spécifications d'interface pour la fonction rkllm_load_lora

<!-- PDF p.41; extraction unit 199 -->

| Fonction | rkllm_load_lora |
| --- | --- |
| Présentation | Utilisé pour charger le modèle LoRA pour le modèle de base. |
| Paramètres | Poignée LLMHandle : La poignée cible enregistrée lors de l'initialisation du modèle. Voir la section 3.2.4 sur l'initialisation du modèle. RKLLMLORAAdaptateur lora_adapter*: Paramètre pour charger le modèle LoRA. |
| Retourne | 0 indique que le modèle LoRA a été chargé avec succès. -1 indique que le chargement du modèle a échoué. |

<!-- PDF p.42; extraction unit 200 -->

Tableau 3-25 Explication de la structure de l'adaptateur RKLLMLORa

<!-- PDF p.42; extraction unit 201 -->

| Définition | RKLLMLORAAdaptateur |
| --- | --- |
| Présentation | Utilisé pour configurer les paramètres lors du chargement d'un modèle LoRA. |
| Champs de structure | const char* lora_adapter_path: Le chemin vers le modèle LoRA à charger. const char* lora_adapter_name: Le nom du modèle LoRA à charger, défini par l'utilisateur, utilisé pour sélectionner le LoRA spécifié lors de l'inférence. échelle de flottement: Le degré auquel le modèle LoRA ajuste les paramètres du modèle de base pendant l'inférence. |

<!-- PDF p.42; extraction unit 202 -->

Voici un exemple de code pour Loading LoRA:

<!-- PDF p.42; extraction unit 203 -->

```text
RKLLMLoraAdapter lora_adapter;
memset(&lora_adapter, 0, sizeof(RKLLMLoraAdapter));
lora_adapter.lora_adapter_path = "lora.rkllm";
lora_adapter.lora_adapter_name = "lora_name";
lora_adapter.scale = 1.0;
ret = rkllm_load_lora(llmHandle, &lora_adapter);
if (ret != 0) {
   printf("\nload lora failed\n");
}
```

<!-- PDF p.42; extraction unit 204 -->

#### 3.2.9 Cache de chargement rapide {#329-load-prompt-cache}

<!-- PDF p.42; extraction unit 205 -->

Au cours du processus d'inférence du modèle, l'étape de préremplissage consomme généralement une quantité importante de ressources et de temps de calcul, surtout lorsque la Prompt est longue. Pour accélérer ce processus, RKLLM prend en charge le chargement de Prompt Cache à partir de fichiers. En réutilisant le contenu en cache, vous pouvez réduire considérablement le temps passé à l'étape de préremplissage, améliorant ainsi l'efficacité globale de l'inférence. Avant d'invoquer l'interface rkllm_run pour l'inférence, assurez-vous que les paramètres prompt_cache_params sont correctement configurés. Cette étape permet au modèle de générer le fichier Prompt Cache correspondant après inférence. Lors de l'exécution de l'inférence pour la première fois, le système générera automatiquement un fichier Prompt Cache. Ce fichier contient les résultats intermédiaires requis pour l'étape de préremplis, qui peuvent être réutilisés dans des tâches ultérieures. Dans les tâches d'inférence subséquentes, vous pouvez charger des fichiers Prompt Cache générés précédemment en appelant l'interface rkllm_load_prompt_cache. Les définitions de fonctions spécifiques sont les suivantes:

<!-- PDF p.43; extraction unit 206 -->

Tableau 3-26 Spécifications d'interface pour la fonction rkllm_load_prompt_cache

<!-- PDF p.43; extraction unit 207 -->

| Fonction | rkllm_load_prompt_cache |
| --- | --- |
| Présentation | Utilisé pour charger le fichier Prompt Cache. |
| Paramètres | Poignée LLMHandle : La poignée cible enregistrée lors de l'initialisation du modèle (voir section 3.2.4.Modèle d'initialisation). const char* prompt_cache_path : Le chemin vers le fichier Prompt Cache à charger. |
| Retourne | 0 indique que le fichier Prompt Cache a été chargé avec succès. -1 indique que le chargement a échoué. |

<!-- PDF p.43; extraction unit 208 -->

Tableau 3-27 Spécifications de l'interface pour la fonction rkllm_release_prompt_cache

<!-- PDF p.43; extraction unit 209 -->

| Fonction | rkllm_release_prompt_cache |
| --- | --- |
| Présentation | Utilisé pour libérer la Cache de la Prompt. |
| Paramètres | Poignée LLMHandle : La poignée cible enregistrée lors de l'initialisation du modèle (voir la section 3.2.4 Modèle d'initialisation). |
| Retourne | 0 indique que le modèle Prompt Cache a été libéré avec succès. -1 indique que la version du modèle a échoué. |

<!-- PDF p.43; extraction unit 210 -->

Remarque : RKLLM détecte les parties de l'entrée qui sont les mêmes que celles du prompt_cache dès le début. Si votre format d'entrée est fixé comme PROMPT_PREFIX + texte + PROMPT_POSTFIX, vous pouvez générer la Cache Prompt pour la partie PROMPT_PREFIX. Après le chargement, vous pouvez réutiliser cette partie du résultat dans des inférences ultérieures. RKLLM prend en charge la génération de plusieurs fichiers Prompt Cache. Lorsque différents fichiers Prompt Cache sont nécessaires, vous pouvez simplement charger le fichier correspondant. Si vous devez passer à un autre fichier Prompt Cache ou n'avez plus besoin de la Cache Prompt chargée, veuillez appeler explicitement l'interface rkllm_release_prompt_cache pour le libérer.

<!-- PDF p.44; extraction unit 211 -->

Voici un exemple de code pour Loading Prompt Cache:

<!-- PDF p.44; extraction unit 212 -->

```text
// Initialize and set the Prompt Cache parameters, then call the run interface to generate the Prompt Cache file.

RKLLMPromptCacheParam prompt_cache_params;
// Whether to save the prompt cache
prompt_cache_params.save_prompt_cache = true;
// If you need to save the prompt cache, specify the absolute path of the cache file.
prompt_cache_params.prompt_cache_path = "/data/prompt_cache.bin";
rkllm_infer_params.prompt_cache_params = &prompt_cache_params;
rkllm_infer_params.mode = RKLLM_INFER_GENERATE;
rkllm_input.input_type = RKLLM_INPUT_PROMPT;
rkllm_input.prompt_input = (char *)prompt.c_str();
rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);
// Load the prompt cache file to reduce prefill time.
rkllm_load_prompt_cache(llmHandle, "./prompt_cache.bin");
if (ret != 0) {
   printf("\nload Prompt Cache failed\n");
}
rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);
```

<!-- PDF p.44; extraction unit 213 -->

#### 3.2.10 Gestion des caches KV {#3210-kv-cache-management}

<!-- PDF p.44; extraction unit 214 -->

RKLLM prend en charge la compensation manuelle du cache KV, qui peut être utilisé pour les dialogues à un seul tour et multi-tours. Lorsque vous invoquez la fonction de suppression du cache, si keep_system_prompt est réglé à 1, l'invite système (si présente) sera conservée; sinon, le cache entier sera effacé. La définition de la fonction est la suivante :

<!-- PDF p.45; extraction unit 215 -->

Tableau 3-28 Spécifications d'interface pour la fonction rkllm_clear_kv_cache

<!-- PDF p.45; extraction unit 216 -->

| Fonction | rkllm_clear_kv_cache |
| --- | --- |
| Présentation | Utilisé pour effacer le cache KV. |
| Paramètres | Poignée LLMHandle : La poignée cible enregistrée lors de l'initialisation du modèle (voir la section 3.2.4 Modèle d'initialisation). keep_system_prompt : si vous devez conserver l'invite système (1 à retenir, 0 à effacer). start_pos: L'ID de position de départ du cache KV à supprimer, y compris la position start_pos, Si vous n'avez pas besoin de l'utiliser, veuillez le configurer manuellement à nullptr. end_pos: L'ID de position de fin du cache KV à supprimer, en excluant la position end_pos, Si vous n'avez pas besoin de l'utiliser, veuillez le régler manuellement à nullptr. Note : la suppression du cache KV à des positions spécifiées n'est prise en charge que lorsque l'on utilise la fonction d'inférence de pause en mode monoturne. Si une plage spécifique [start_pos, end_pos) est fournie, keep_system_prompt sera ignoré et le cache kv dans cette plage sera effacé à la place. |
| Retourne | 0: Indique la suppression réussie du cache KV. -1: Indique l'échec à effacer le cache KV. |

<!-- PDF p.45; extraction unit 217 -->

#### 3.2.11 Paramètres des modèles de discussion {#3211-chat-template-settings}

<!-- PDF p.45; extraction unit 218 -->

Lorsque l'utilisateur entre le texte, RKLLM préprocéde le texte. Lors du prétraitement, il analyse automatiquement et applique le modèle d'invite basé sur le champ chat_template dans le fichier HuggingFace - tokenizer_config.json. Si une personnalisation est nécessaire, vous pouvez le réinitialiser en utilisant la fonction suivante. Ici, system_prompt agit comme l'invite système pour guider le comportement du modèle, prompt_prefix est le préfixe ajouté avant l'entrée de l'utilisateur, et prompt_postfix est le suffixe ajouté après l'entrée de l'utilisateur. La définition de fonction spécifique est la suivante. Après que l'utilisateur réinitialise le modèle, l'option enable_thinking devient inefficace et les utilisateurs doivent le configurer dans leur prompt personnalisé.

<!-- PDF p.46; extraction unit 219 -->

Tableau 3-29 Spécification de l'interface pour la fonction rkllm_set_chat_template

<!-- PDF p.46; extraction unit 220 -->

| Fonction | rkllm_set_chat_template |
| --- | --- |
| Présentation | Utilisé pour définir le modèle d'invite. |
| Paramètres | Poignée LLMHandle : La poignée cible enregistrée lors de l'initialisation du modèle (voir la section 3.2.4 Modèle d'initialisation). system_prompt: Le système invite à guider le comportement du modèle. prompt_prefix : Préfixe avant l'entrée de l'utilisateur. prompt_postfix : le suffixe après l'entrée de l'utilisateur. |
| Retourne | 0: Indique le succès du modèle de chat. -1: Indique l'échec à définir le modèle de chat. |

<!-- PDF p.46; extraction unit 221 -->

#### 3.2.12 Paramètres d'appel de fonction {#3212-function-calling-settings}

<!-- PDF p.46; extraction unit 222 -->

RKLLM prend en charge l'interaction structurée entre le modèle et les systèmes externes par l'appel de fonctions, élargissant les capacités des grands modèles de langage et améliorant leurs performances dans des tâches telles que l'augmentation des connaissances et la récupération précise des données. lorsque le mode appel de fonctions est activé, l'application peut transmettre les définitions de fonctions au modèle. Sur la base de la requête de l'utilisateur, le modèle détermine si un appel de fonctions est nécessaire et produit une demande d'appel dans le format spécifié. L'application appelle alors la fonction correspondante en fonction de l'intention du modèle et renvoie le résultat. Le modèle poursuit la conversation basée sur le résultat retourné. la fonction utilisée pour configurer l'appel de fonctions dans RKLLM est définie comme suit:

<!-- PDF p.47; extraction unit 223 -->

Tableau 3-30 Spécifications d'interface pour la fonction rkllm_set_chat_template

<!-- PDF p.47; extraction unit 224 -->

| Fonction | rkllm_set_function_tools |
| --- | --- |
| Présentation | Fonction Configuration d'appel, y compris l'invite du système, les définitions de fonction d'outil et l'identificateur de réponse d'outil. |
| Paramètres | Poignée LLMHandle : La poignée cible enregistrée lors de l'initialisation du modèle (voir la section 3.2.4 Modèle d'initialisation). system_prompt: Le système invite à guider le comportement du modèle. outils: chaîne de définition de fonction formatée par json qui décrit les fonctions disponibles, y compris leurs noms, buts et formats de paramètres. tool_response_str: balise d'identification pour les résultats d'appel de fonction d'outil, utilisée pour les distinguer du contenu de conversation régulier. |
| Retourne | 0: indique la configuration réussie; -1: indique la défaillance de configuration. |

<!-- PDF p.47; extraction unit 225 -->

Exemple : d'abord configurer les outils.

```text
std::string system_prompt = "You are Qwen, created by Alibaba Cloud. You are a helpful assistant.\n\nCurrent Date: 2024-09-30";
std::string tools = R"([
   {
       "type": "function",
       "function": {
          "name": "get_current_temperature",
          "description": "Get current temperature at a location.",
          "parameters": {
             "type": "object",
             "properties": {
                 "location": {
                    "type": "string",
                    "description": "The location to get the temperature for, in the format \"City, State, Country\"."
                 },
                 "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "description": "The unit to return the temperature in. Defaults to \"celsius\"."
                 }
             },
             "required": ["location"]
          }
       }
   },
   {
       "type": "function",
       "function": {
          "name": "get_temperature_date",
          "description": "Get temperature at a location and date.",
          "parameters": {
             "type": "object",
             "properties": {
                 "location": {
                    "type": "string",
                    "description": "The location to get the temperature for, in the format \"City, State, Country\"."
                 },
                 "date": {
                    "type": "string",
                    "description": "The date to get the temperature for, in the format \"Year-Month-Day\"."
                 },
                 "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "description": "The unit to return the temperature in. Defaults to \"celsius\"."
                 }
             },
             "required": ["location", "date"]
          }
       }
   }
])";

rkllm_set_function_tools(llmHandle, system_prompt.c_str(),
tools.c_str(), "tool_response");
```

<!-- PDF p.48; extraction unit 227 -->

Ensuite, pendant le processus d'inférence, intégrer avec rkllm_run pour implémenter la chaîne d'appel de fonction:

<!-- PDF p.49; extraction unit 228 -->

```text
// User's question
RKLLMInferParam rkllm_infer_params;
memset(&rkllm_infer_params, 0, sizeof(RKLLMInferParam));
rkllm_infer_params.mode = RKLLM_INFER_GENERATE;
rkllm_infer_params.keep_history = 0;

RKLLMInput rkllm_input;
rkllm_input.input_type = RKLLM_INPUT_PROMPT;
rkllm_input.enable_thinking = false;

rkllm_input.role = "user";
rkllm_input.prompt_input = "What's the temperature in San Francisco now? How about tomorrow?";

rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);

// the first call to rkllm_run will return the name of the tool function that needs to be called;

<tool_call>
{"name": "get_current_temperature", "arguments": {"location": "San Francisco"}}
</tool_call>
<tool_call>
{"name": "get_temperature_date", "arguments": {"location": "San Francisco", "date": "2024-10-01"}}
</tool_call>

// return the tool call result to llm, and the role must be set to "tool"

rkllm_input.role = "tool";
rkllm_input.prompt_input = R"([
   {
       "temperature": 26.1,
       "location": "San Francisco",
       "unit": "celsius"
   },
   {
       "temperature": 25.9,
       "location": "San Francisco",
       "date": "2024-09-30",
       "unit": "celsius"
   }
])";

rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);

// final result
"The current temperature in San Francisco is 26.1°C. Tomorrow, the temperature is expected to be 25.9°C."
```

<!-- PDF p.50; extraction unit 229 -->

#### 3.2.13 Paramètres de l'attention croisée {#3213-cross-attention-settings}

<!-- PDF p.50; extraction unit 230 -->

RKLLM prend en charge l'inférence de l'attention croisée. Les utilisateurs peuvent saisir les informations de cache, de masque et de position K/V générées par l'encodeur dans le décodeur pour le calcul de l'attention croisée par la fonction suivante. L'attention croisée n'est prise en charge que pour l'inférence de modèle personnalisée. La méthode de conversion du modèle est détaillée dans la section 3.1.6.

<!-- PDF p.50; extraction unit 231 -->

Tableau 3-31 Spécifications de l'interface pour la fonction rkllm_set_cross_attn_params

<!-- PDF p.50; extraction unit 232 -->

| Fonction | rkllm_set_cross_attn_params |
| --- | --- |
| Présentation | Utilisé pour configurer les paramètres d'écoute croisée. |
| Paramètres | Poignée LLMHandle : La poignée cible enregistrée lors de l'initialisation du modèle (voir la section 3.2.4 Modèle d'initialisation). RKLLMcrossAttnParam* cross_attn_params: Paramètres d'attention croisée. |
| Retourne | 0: indique la configuration réussie; -1: indique la défaillance de configuration. |

<!-- PDF p.50; extraction unit 233 -->

Tableau 3-32 Explication de la structure RKLLMCrossAttnParam

<!-- PDF p.50; extraction unit 234 -->

| Fonction | RKLLMCrossAttnParam |
| --- | --- |
| Présentation | Paramètres d'attention croisée |
| Champs de structure | - float* encoder_k_cache: pointeur vers le cache clé de sortie encodeur - float* encoder_v_cache: pointeur vers le cache valeur de sortie encodeur - float* masque encodeur: masque d'attention pour l'encodeur - int32_t* encoder_pos: informations de position des jetons d'entrée vers l'encodeur - int* num_tokens: nombre de jetons d'entrée vers l'encodeur |

<!-- PDF p.51; extraction unit 235 -->

#### 3.2.14 Inférence parallèle multi-lots {#3214-multi-batch-parallel-inference}

<!-- PDF p.51; extraction unit 236 -->

RKLLM supporte l'inférence simultanée de plusieurs lots (il est recommandé que le nombre de lots ne dépasse pas 8). Ci-dessous, un exemple de code pour l'inférence utilisant deux lots:

<!-- PDF p.51; extraction unit 237 -->

- Lors de l'initialisation du modèle, le paramètre param.extend_param.n_batch doit être réglé à 2. -- Lorsque vous utilisez plusieurs lots pour l'inférence, RKLLMInput et RKLLMResult dans le callback sont des tableaux de taille n_batch. -- Les résultats de l'inférence pour tous les lots sont retournés synchronement dans le callback. Lorsque l'ID de jeton d'un lot donné est négatif, il indique que l'inférence pour ce lot est complète. L'inférence ne s'arrêtera qu'une fois que tous les lots auront terminé. - Lorsque vous traitez le texte retourné dans le callback, il est nécessaire de vérifier d'abord si le texte renvoyé est un pointeur nul avant d'effectuer des opérations d'assignation.

<!-- PDF p.52; extraction unit 238 -->

```text
#include <string.h>
#include <unistd.h>
#include <string>
#include "rkllm.h"
#include <fstream>
#include <iostream>
#include <csignal>
#include <vector>

using namespace std;
LLMHandle llmHandle = nullptr;

std::string output_texts[10];

int callback(RKLLMResult *result, void *userdata, LLMCallState state)
{
   if (state == RKLLM_RUN_FINISH)
   {
       printf("\nrkllm run finish\n");
   } else if (state == RKLLM_RUN_ERROR) {
       printf("\nrkllm run error\n");
   } else if (state == RKLLM_RUN_NORMAL) {
       RKLLMResult batch1 = result[0];
       RKLLMResult batch2 = result[1];
       if (batch1.text) {
          output_texts[0] += batch1.text;
          printf("batch 0 %s\n", output_texts[0].c_str());
       }
       if (batch2.text) {
          output_texts[1] += batch2.text;;
          printf("batch 1 %s\n", output_texts[1].c_str());
       }
   }
   return 0;
}

int main(int argc, char **argv)
{
   if (argc < 4) {
       std::cerr << "Usage: " << argv[0] << " model_path max_new_tokens max_context_len\n";
       return 1;
   }

   RKLLMParam param = rkllm_createDefaultParam();
   param.model_path = argv[1];
   param.top_k = 1;
   param.top_p = 0.95;
   param.temperature = 0.8;
   param.repeat_penalty = 1.1;
   param.frequency_penalty = 0.0;
   param.presence_penalty = 0.0;
   param.max_new_tokens = std::atoi(argv[2]);
   param.max_context_len = std::atoi(argv[3]);
   param.skip_special_token = true;
   param.extend_param.base_domain_id = 0;
   param.extend_param.embed_flash = 1;
   param.extend_param.n_batch = 2;
   int ret = rkllm_init(&llmHandle, &param, callback);
   if (ret == 0){
       printf("rkllm init success\n");
   } else {
       printf("rkllm init failed\n");
       exit_handler(-1);
   }

   RKLLMInput rkllm_input[2];
   memset(&rkllm_input, 0, sizeof(RKLLMInput)*2);
   RKLLMInferParam rkllm_infer_params;
   memset(&rkllm_infer_params, 0, sizeof(RKLLMInferParam));
   output_texts[0].clear();
   output_texts[1].clear();

   rkllm_infer_params.mode = RKLLM_INFER_GENERATE;
   rkllm_infer_params.keep_history = 0;

   rkllm_input[0].input_type = RKLLM_INPUT_PROMPT;
   rkllm_input[0].role = "user";
   rkllm_input[0].enable_thinking = false;
   rkllm_input[0].prompt_input = "上联: 江边惯看千帆过";

   rkllm_input[1].input_type = RKLLM_INPUT_PROMPT;
   rkllm_input[1].role = "user";
   rkllm_input[1].enable_thinking = false;
   rkllm_input[1].prompt_input = "以咏梅为题目，帮我写一首古诗，要求包含梅花、白雪等元素。";

   printf("robot: ");
   rkllm_run(llmHandle, &rkllm_input[0], &rkllm_infer_params, NULL);

   rkllm_destroy(llmHandle);
   return 0;
}
```

<!-- PDF p.53; extraction unit 240 -->

#### 3.2.15 Pause à inférence du modèle {#3215-model-inference-pause}

<!-- PDF p.53; extraction unit 241 -->

RKLLM prend en charge l'inférence en mode simple tour en retournant 1 dans le callback. Lorsque l'inférence est interrompue, le cache KV ne sera pas effacé, permettant à l'utilisateur de modifier l'entrée et ensuite d'appeler rkllm_run pour reprendre l'inférence.

<!-- PDF p.53; extraction unit 242 -->

#### 3.2.16 Callback des données de rendement du modèle {#3216-model-performance-data-callback}

<!-- PDF p.53; extraction unit 243 -->

RKLLM prend en charge le retour des données de performance pour une seule inférence à la fin du processus d'inférence. Cela comprend le temps total consacré à l'inférence de préremplis et de décodage, le nombre de jetons et l'utilisation de la mémoire. La structure des données retournées est définie comme suit:

<!-- PDF p.54; extraction unit 244 -->

Tableau 3-33 Explication de la structure RKLLMPerStat

<!-- PDF p.54; extraction unit 245 -->

| Définition | RKLLMPerfStat |
| --- | --- |
| Présentation | données de performance d'inférence du modèle de retour |
| Champs de structure | - float prefill_time_ms: temps total passé dans l'étape de préremplissage, en millisecondes - int prefill_tokens: nombre total de jetons dans l'étape de préremplissage - float generate_time_ms: temps total passé dans l'étape de génération, en millisecondes - int generate_tokens: nombre total de jetons dans l'étape de génération - float memory_usage_mb: Utilisation de la mémoire pendant le processus d'inférence,mesuré par VmHWM, en mégaoctets |

<!-- PDF p.54; extraction unit 246 -->

### 3.3 Exemple d'inférence côté chambre {#33-board-side-inference-example}

<!-- PDF p.54; extraction unit 247 -->

Le répertoire, examples/rkllm_api_demo, inclut le projet C++ pour l'inférence sur le site de la carte et est mis à jour synchronement avec cette documentation. De plus, des scripts de compilation sont fournis aux utilisateurs pour faciliter la compilation du projet et l'achèvement de l'inférence côté de la carte du modèle RKLLM.

<!-- PDF p.54; extraction unit 248 -->

#### 3.3.1 Compléter le code d'exemple du projet {#331-complete-code-of-example-project}

<!-- PDF p.54; extraction unit 249 -->

L'exemple complet de code C++ pour les appels d'inférence est situé dans le répertoire exemple/rkllm_api_demo/deploy/src de la chaîne d'outils. Le fichier llm_demo.cpp sert d'exemple de grande inférence de modèle de langue. Ces exemples comprennent le processus complet, y compris l'initialisation du modèle, l'inférence, la gestion des extrants avec des fonctions de rappel et la publication des ressources du modèle. Les utilisateurs peuvent se référer au code pertinent pour mettre en œuvre des fonctionnalités personnalisées.

<!-- PDF p.54; extraction unit 250 -->

#### 3.3.2 Instructions pour un projet exemple {#332-instructions-for-example-project}

<!-- PDF p.54; extraction unit 251 -->

Dans le répertoire des exemples/rkllm_api_demo/déploiement, non seulement il contient un code d'exemple pour invoquer l'inférence du modèle RKLLM, mais il inclut également les scripts de compilation build-android.sh et build- linux.sh. Cette section fournira une brève explication de la façon d'utiliser le code échantillon, en tenant compte de la

<!-- PDF p.55; extraction unit 252 -->

exécutable pour les systèmes Linux comme exemple en utilisant le script build-linux.sh: Premièrement, les utilisateurs doivent préparer des outils de compilation croisée eux-mêmes, en notant que la version recommandée des outils de compilation dans la section 2.3 est 10.2 ou plus. Par la suite, avant le processus de compilation, les utilisateurs doivent remplacer le chemin vers les outils de compilation croisée dans build-linux.sh eux-mêmes:

<!-- PDF p.55; extraction unit 253 -->

```text
# Set the path of the cross-compiler GCC_COMPILER_PATH=~/gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu
```

<!-- PDF p.55; extraction unit 254 -->

Ensuite, les utilisateurs peuvent utiliser build-linux.sh pour lancer le processus de compilation. Une fois la compilation terminée, les utilisateurs obtiendront le programme llm_demo correspondant, qui sera installé dans le répertoire install/demo_linux_aarch64/llm_demo. Ensuite, le fichier exécutable, le dossier de bibliothèque et le modèle RKLLM (précédemment converti et quantifié à l'aide de l'outil RKLLM-Toolkit) doivent être poussés vers le côté du tableau.

<!-- PDF p.55; extraction unit 255 -->

```text
adb push install/demo_Linux_aarch64  /data
adb push /PC/path/to/your/rkllm/model /data/demo_Linux_aarch64
```

<!-- PDF p.55; extraction unit 256 -->

Après avoir complété les étapes ci-dessus, les utilisateurs peuvent entrer l'interface terminal de la carte en utilisant adb, et naviguer dans le répertoire /data/demo_linux_aarch64 correspondant. Ensuite, l'inférence du modèle RKLLM sur le tableau peut être invoquée en utilisant la commande suivante:

<!-- PDF p.55; extraction unit 257 -->

```text
adb shell
cd /data/demo_linux_aarch64
export LD_LIBRARY_PATH=./lib
./llm_demo /path/to/your/rkllm/model 1024 2048
```

<!-- PDF p.55; extraction unit 258 -->

Avec les opérations ci-dessus, les utilisateurs peuvent entrer l'interface d'inférence exemple, interagir avec le modèle côté carte pour inférence, et obtenir des résultats d'inférence en temps réel du modèle RKLLM.

<!-- PDF p.55; extraction unit 259 -->

#### 3.3.3 Surveillance des performances de l'inférence et visionnement des journaux {#333-monitor-inference-performance-and-log-viewing}

<!-- PDF p.55; extraction unit 260 -->

Si vous devez afficher les performances de RKLLM ou les journaux pendant l'inférence sur le tableau, vous pouvez utiliser les commandes suivantes:

<!-- PDF p.55; extraction unit 261 -->

```text
# View only TTFT, TPS, and memory usage data
export RKLLM_LOG_LEVEL=1
# In addition to performance data, also prints cache length and more details
export RKLLM_LOG_LEVEL=2
```

<!-- PDF p.56; extraction unit 262 -->

![Figure technique originale de RKLLM — PDF p.56](/docs/rockchip-rkllm-sdk/assets/en-p056-figure-02.webp)

transcription copieuse du journal original (pas une mesure ArmSoM; compte flou non reconstruit):

```text
Model initialization: 834.82 ms
Stage       Total Time (ms)  Tokens  Time per Token (ms)  Tokens per Second
Prefill     306.31           13      23.56                42.44
Generate    1918.31          9       213.15               4.69
Peak Memory Usage (GB): 0.52
```

<!-- PDF p.56; extraction unit 263 -->

Figure 3-1 Registres de performance des inférences RKLLM sur la plate-forme matérielle

<!-- PDF p.56; extraction unit 264 -->

### 3.4 Mise en œuvre du serveur côté carte {#34-implementation-of-board-side-server}

<!-- PDF p.56; extraction unit 265 -->

Après avoir utilisé RKLLM-Toolkit pour convertir le modèle et obtenir le modèle RKLLM, les utilisateurs peuvent déployer des services côté serveur sur les cartes de développement Linux. Cela implique la configuration d'un serveur sur un périphérique Linux et l'exposition d'interfaces réseau à tous les membres du réseau local. Par la suite, le modèle RKLLM peut être consulté par d'autres utilisateurs via l'adresse spécifiée, facilitant ainsi une interaction efficace et concise. Cette section introduit deux implémentations de déploiement de serveurs différentes.

<!-- PDF p.56; extraction unit 266 -->

1) RLM-Server-Flask basé sur Flask: Les utilisateurs peuvent obtenir l'accès à l'API entre le client et le serveur en utilisant des requêtes. L'exemple RKLLM-Server-Flask fourni comprend un exemple de conversation commun et un exemple de conversation à un tour qui prend en charge la fonction Appel de fonction.

<!-- PDF p.56; extraction unit 267 -->

2) RKLLM-Server-Gradio basé sur Gradio : En référence à l'exemple fourni, les utilisateurs peuvent construire rapidement un serveur Web pour l'interaction visuelle. De plus, l'exemple illustre l'utilisation de l'interface API Gradio, qui permet aux utilisateurs d'entreprendre un développement secondaire. Les deux exemples d'implémentations de serveur mentionnés ci-dessus se trouvent dans le répertoire examples/rkllm_server_demo. Ce répertoire contient du code spécifique pour les deux implémentations, des scripts de déploiement en un clic et des exemples d'appel d'interface API. Les utilisateurs peuvent choisir différents exemples pour référence et développement ultérieur. La structure du répertoire est la suivante:

<!-- PDF p.57; extraction unit 268 -->

```text
examples/rkllm_server_demo
├──rkllm_server          # Board-side Deployment Required Files
│   └── lib                    # RKLLM Runtime
│   └── flask_server.py            # RKLLM-Server-Flask Example
│   └── gradio_server.py           # RKLLM-Server-Gradio Example
├──build_rkllm_server_flask.sh # One-click Deployment Script -Flask
├──build_rkllm_server_gradio.sh# One-click Deployment Script -Gradio
├──chat_api_flask.py           # API Interface Example -Flask
├──chat_api_gradio.py          # API Interface Example -Gradio
└──Readme.md
```

<!-- PDF p.57; extraction unit 269 -->

#### 3.4.1 Exemple de déploiement du RKLLM-Serveur-Flasque {#341-deployment-example-of-rkllm-server-flask}

<!-- PDF p.57; extraction unit 270 -->

Dans l'exemple de déploiement de RKLLM-Server-Flask, l'accent est mis sur l'utilisation du cadre Flask pour configurer le côté serveur. Du côté du client, les données sont transmises en utilisant la structure request-response pour obtenir l'accès à l'API. Les utilisateurs envoient des structures de données spécifiques au serveur pendant le processus d'appel API. Les principaux éléments sont les suivants:

<!-- PDF p.57; extraction unit 271 -->

```text
{
   "model": "No models available",
   "messages": [
     {"role": "system",
       "content": "You are a helpful assistant."
     },
     {
       "role": "user",
       "content": "Hello!"
     }
   ],
   "stream": false,
   "enable_thinking": False,
   "tools": None

}
```

<!-- PDF p.57; extraction unit 272 -->

Les champs "model" et "stream" précisent le modèle à appeler et l’activation éventuelle de la réponse en streaming. Le champ "content" dans "messages" contient la saisie de l’utilisateur. "enable_thinking" indique si le modèle effectue une réflexion approfondie ; cette option doit être réglée selon les capacités du modèle. "tools" décrit les fonctions définies par l’utilisateur pour le Function Calling ; les règles de définition figurent à la section 3.4.1.3.2. Ce paramètre doit également être configuré selon la prise en charge du Function Calling par le modèle. Si cette fonction n’est pas prise en charge ou n’est pas utilisée, sa valeur doit être "None".

<!-- PDF p.58; extraction unit 273 -->

Quant aux données retournées par le serveur, la structure de la sortie des données varie selon que la transmission de l'inférence de diffusion est sélectionnée. Le contenu des données renvoyées sous des paramètres d'inférence non encastrables est le suivant:

<!-- PDF p.58; extraction unit 274 -->

```text
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-3.5-turbo-0125",
  "system_fingerprint": "fp_44709d6fcb",
  "choices": [{
   "index": 0,
   "message": {
     "role": "assistant",
     "content": "\n\nHello there, how may I assist you today?",},
   "logprobs": null,
   "finish_reason": "stop"
  }],
  "usage": {
   "prompt_tokens": 9,
   "completion_tokens": 12,
   "total_tokens": 21
  }
}
```

<!-- PDF p.58; extraction unit 275 -->

Lorsque la transmission de l'inférence en streaming n'est pas sélectionnée, la partie la plus importante est le contenu de « messages » dans la section « choix », qui représente les résultats de l'inférence fournis par le modèle. En revanche, lorsque la transmission de l'inférence de streaming est activée, le serveur retourne un objet Response, qui inclut les résultats de sortie du modèle à différents points dans le temps pendant le processus d'inférence de streaming. Le contenu des données à chaque moment est le suivant:

<!-- PDF p.58; extraction unit 276 -->

```text
{
"id": "chatcmpl-123",
  "object": "chat.completion.chunk",
  "created": 1677652288,
  "model": "gpt-3.5-turbo-0125",
  "system_fingerprint": "fp_44709d6fcb",
  "choices": [{
   "index": 0,
   "delta": {
     "role": "assistant",
     "content": "\n\nHello there, how may I assist you today?",},
   "logprobs": null,
   "finish_reason": "stop"
  }]
}
```

<!-- PDF p.58; extraction unit 277 -->

Après avoir reçu les données de la transmission en continu, les utilisateurs doivent se concentrer sur la section «delta» dans la partie «choix». De plus, lorsque "finish_reason" est vide (Aucun), cela indique que le modèle est toujours dans l'état d'inférence et que les données n'ont pas encore été entièrement générées. C'est seulement quand "finish_reason"

<!-- PDF p.59; extraction unit 278 -->

retourne "stop" que l'inférence de streaming est considérée comme terminée. Dans le code d'exemple de déploiement et les exemples d'accès API fournis pour RKLLM-Server-Flask, vous pouvez voir des définitions identiques de la structure de données de transmission, assurant la généralité du RKLLM-Server-Flask déployé. Dans les sections suivantes de ce chapitre, nous allons introduire séparément le script de déploiement d'un clic pour le serveur, les paramètres importants pour l'implémentation du déploiement du serveur et la conception du script pour l'accès à l'API côté client.

<!-- PDF p.59; extraction unit 279 -->

##### 3.4.1.1 Côté serveur : Script de déploiement en un clic pour RKLLM-Server-Flasque {#3411-server-side-one-click-deployment-script-for-rkllm-server-flask}

<!-- PDF p.59; extraction unit 280 -->

Le script de déploiement en un clic pour RKLLM-Server-Flask est nommé build_rkllm_server_flask.sh et se trouve dans le répertoire rkllm_server_demo. Ce script aide les utilisateurs à configurer rapidement le serveur RKLLM- Server-Flask sur une carte de développement Linux. Avant d'utiliser ce script, les utilisateurs doivent noter ce qui suit :

<!-- PDF p.59; extraction unit 281 -->

1) Assurez-vous que la carte de développement est connectée au réseau via un câble Ethernet. Utilisez la commande "ifconfig" dans le shell adb pour déterminer l'adresse IP spécifique de la carte de développement. Le RKLLM-Server-Flask configurera ensuite le serveur avec cette adresse IP dans le réseau local et acceptera l'accès client.

<!-- PDF p.59; extraction unit 282 -->

2) Les utilisateurs devraient avoir converti le modèle RKLLM avec succès au préalable. Avant d'exécuter le script de déploiement en un clic, assurez-vous que le modèle RKLLM a été poussé sur le tableau Linux. Les utilisateurs peuvent directement invoquer le script build_rkllm_server_flask.sh depuis leur PC (pas sur une carte de développement) pour déployer rapidement le serveur RKLLM-Server-Flask sur une carte de développement Linux. L'utilisation spécifique du script de déploiement à un clic build_rkllm_server_flask.sh est la suivante:

<!-- PDF p.59; extraction unit 283 -->

```text
./build_rkllm_server_flask.sh
   --workshop [RKLLM-Server Working Path]
   --model_path [Absolute Path of Converted RKLLM Model on Board] --platform [Target Platform: RK3588/RK3576/RK3562/RV1126B]
   [--lora_model_path [LoRA Model Path]]
   [--prompt_cache_path [Prompt Cache File Path]]
```

<!-- PDF p.59; extraction unit 284 -->

Le paramètre `workshop` spécifie le répertoire de travail suivant de RKLLM-Server-Flask sur la carte. Le paramètre `model_path` indique le chemin absolu du modèle RKLLM sur la carte, qui a été converti à l'aide de la boîte à outils RKLLM, et RKLLM-Server-Flask lira le modèle à partir de ce

<!-- PDF p.60; extraction unit 285 -->

chemin pendant l'opération. Le paramètre `platform` spécifie le type de plate-forme actuel, soit RK3588, RK3576, RK3562 ou RV1126B. Les paramètres `lora_model_path` et `prompt_cache_path` sont optionnels et peuvent être utilisés pour spécifier les chemins de fichiers lorsque l'utilisateur a besoin de charger un modèle LoRA ou d'utiliser la fonction d'invite. Voici un exemple simple de la façon d'utiliser le script de déploiement à un clic `build_rkllm_server_flask.sh` :

<!-- PDF p.60; extraction unit 286 -->

```text
./build_rkllm_server_flask.sh
   --workshop /path/to/workshop
   --model_path /path/to/model.rkllm
   --platform rk3588
```

<!-- PDF p.60; extraction unit 287 -->

Après l'exécution de la commande ci-dessus, le script de déploiement en un clic effectuera les étapes suivantes :

<!-- PDF p.60; extraction unit 288 -->

1) Vérifiez l'environnement Linux sur le tableau.

<!-- PDF p.60; extraction unit 289 -->

2) Installez automatiquement la bibliothèque Flask si elle n'est pas déjà installée.

<!-- PDF p.60; extraction unit 290 -->

3) Poussez les fichiers nécessaires sous rkllm_server_demo/rkllm_server sur le tableau.

<!-- PDF p.60; extraction unit 291 -->

4) Indexer le modèle RKLLM dans le répertoire de travail préréglé pour RKLLM-Server-Flask. Une fois que vous voyez le message "RKLLM Model a été initialisé avec succès!" dans le terminal, il indique que l'exemple RKLLM-Server-Flask a été lancé avec succès.

<!-- PDF p.60; extraction unit 292 -->

![Figure technique originale de RKLLM — PDF p.60](/docs/rockchip-rkllm-sdk/assets/en-p060-figure-02.webp)

transcription copieuse du journal original (pas une mesure ArmSoM; compte flou non reconstruit):

```text
=========init....===========
rkllm-runtime version: 1.0.2b9, rknpu driver version: 0.9.7, platform: RK3588
load prompt cache from '/data/cw/prompt_cache.bin'
loaded a prompt cache with prompt size of 27 tokens
RKLLM Model has been initialized successfully!
===========================
 * Serving Flask app 'flask_server'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8080
 * Running on http://172.16.10.79:8080
Press CTRL+C to quit
```

<!-- PDF p.60; extraction unit 293 -->

Figure 3-2 Déploiement réussi de RKLLM-Server-Flask dans le terminal En se référant à la logique de code spécifique dans build_rkllm_server_flask.sh, les utilisateurs peuvent comprendre le processus de déploiement détaillé de l'exemple RKLLM-Server-Flask. Cela permet aux utilisateurs de personnaliser l'implémentation du déploiement de leur serveur de manière plus flexible. Il est important de souligner qu'à l'étape 3 du script de déploiement à un clic, le script synchronise automatiquement la version actuelle de RKLLM Runtime vers rkllm_server/lib/librkllmrt.so. Cela garantit que flask_server.py appelle la version actuelle de librkllmrt.so pendant l'exécution.

<!-- PDF p.61; extraction unit 294 -->

##### 3.4.1.2 Côté serveur: Introductions pour l'exemple RKLLM-Server-Flasque {#3412-server-side-introductions-for-rkllm-server-flask-example}

<!-- PDF p.61; extraction unit 295 -->

Dans cette section, nous allons décrire et introduire l'approche de mise en œuvre de l'exemple de déploiement pour RKLLM-Server-Flask, aidant les utilisateurs à comprendre la logique de construction du code exemple pour le développement secondaire potentiel. L'exemple de déploiement de RKLLM-Server-Flask repose principalement sur la bibliothèque Flask pour réaliser l'implémentation de base du serveur. De plus, pour l'inférence du modèle RKLLM, la bibliothèque ctypes de Python est choisie pour appeler directement la bibliothèque RKLLM Runtime. Dans l'implémentation globale de rkllm_server/flask_server.py, pour appeler librkllmrt.so via ctypes, il est nécessaire de définir les structures pertinentes en Python en se basant sur le fichier d'en-tête rkllm.h correspondant à librkllmrt.so préalablement. Après réception des données de structure envoyées par les utilisateurs, le serveur Flask appelle les fonctions pertinentes à effectuer une inférence avec le modèle RKLLM. La mise en œuvre spécifique du code flask_server.py comprend principalement les étapes suivantes:

<!-- PDF p.61; extraction unit 296 -->

![Figure technique originale de RKLLM — PDF p.61](/docs/rockchip-rkllm-sdk/assets/en-p061-figure-02.webp)

<!-- PDF p.61; extraction unit 297 -->

Figure 3-3 Aperçu du processus de mise en oeuvre du déploiement RKLLM-Serveur-Flasque

<!-- PDF p.61; extraction unit 298 -->

1) Charger RKLLM Runtime: Définissez le chemin de la bibliothèque dynamique et chargez la bibliothèque dynamique librkllmrt.so en utilisant des ctypes pour réaliser l'analyse de RKLLM Runtime.

<!-- PDF p.61; extraction unit 299 -->

2) Compléter l'implémentation externe du Runtime: Dans le code Python, utiliser ctypes pour compléter les définitions externes des implémentations pertinentes à partir des fichiers d'en-tête RKLLM Runtime, y compris les définitions des structures de données, fonctions de rappel, fonctions d'initialisation, fonctions d'inférence, de destruction des fonctions et fonctions de chargement pour LoRA/Prompt Cache.

<!-- PDF p.61; extraction unit 300 -->

3) Encapsuler une fonction de classe complète : Basé sur les différents types de données et fonctions Runtime

<!-- PDF p.62; extraction unit 301 -->

interfaces implémentées à l'étape 2), encapsuler des fonctions de classe complètes qui intègrent l'initialisation, l'inférence, la destruction et d'autres opérations pour des appels ultérieurs plus faciles.

<!-- PDF p.62; extraction unit 302 -->

4) Configuration RKLLM-Server-Flask: En utilisant les fonctions de classe complètes encapsulées à l'étape 3, construire le serveur Flask, y compris charger le modèle RKLLM basé sur des paramètres spécifiés par l'utilisateur au démarrage de Flask, définir le format de l'entrée utilisateur et la méthode d'analyse de l'entrée, différencier entre les méthodes d'appel d'inférence en streaming/non en streaming, définir le format de retour pour la sortie d'inférence et l'implémentation spécifique des fonctions de rappel, et gérer la version RKLLM. Les implémentations spécifiques des modules ci-dessus forment le corps principal du code dans rkllm_server/flask_server.py, complétant ainsi le déploiement de l'exemple RKLLM-Server-Flasque. Les utilisateurs peuvent modifier les définitions d'initialisation du modèle RKLLM pour mettre en œuvre différents modèles personnalisés. De plus, les utilisateurs peuvent se référer à l'exemple de déploiement RKLLM-Server-Flask pour mettre en œuvre leur propre déploiement de serveur personnalisé.

<!-- PDF p.62; extraction unit 303 -->

##### 3.4.1.3 Côté client : Exemple d'accès à l'API {#3413-client-side-api-access-example}

<!-- PDF p.62; extraction unit 304 -->

Le fichier rkllm_server_demo/chat_api_flask.py contient une démo de conversation de base (avec le code principal dans main_demo1) ainsi qu'une démo de conversation à un tour qui prend en charge l'appel de fonction (avec le code principal dans main_demo2).

<!-- PDF p.62; extraction unit 305 -->

###### 3.4.1.3.1 Exemple 1 - conversation normale {#34131-example-1---normal-conversation}

<!-- PDF p.62; extraction unit 306 -->

L'exemple est une conversation de questions et réponses. Cette section décrit en détail l'exemple de conversation générale :

<!-- PDF p.62; extraction unit 307 -->

1) Définir l'adresse réseau de RKLLM-Server-Flask. Les utilisateurs doivent définir l'adresse cible en fonction de l'IP spécifique du tableau de développement Linux, du numéro de port défini par le cadre Flask et du nom de la fonction pour accéder.

<!-- PDF p.62; extraction unit 308 -->

```text
server_url = 'http://172.16.10.xx:8080/rkllm_chat'
```

<!-- PDF p.62; extraction unit 309 -->

2) Définir la forme de l'accès aux API, avec des options pour la transmission et la diffusion en continu, par défaut pour la transmission non en continu.

<!-- PDF p.63; extraction unit 310 -->

```text
main_demo1(is_streaming=True)
```

<!-- PDF p.63; extraction unit 311 -->

3) Définir l'objet de session en utilisant des requêtes.Session() pour configurer le processus de communication entre l'interface d'accès API et le serveur. Les utilisateurs peuvent personnaliser les modifications en fonction de leurs besoins de développement réels.

<!-- PDF p.63; extraction unit 312 -->

```text
session = requests.Session()
session.keep_alive = False  # Close the connection pool
adapter = requests.adapters.HTTPAdapter(max_retries=5)
session.mount('https://', adapter)
session.mount('http://', adapter)
```

<!-- PDF p.63; extraction unit 313 -->

4) Définir la structure utilisée pour envelopper les données envoyées lors des appels API. L'accès de l'utilisateur à RKLLM-Server- Flask sera encapsulé dans cette structure.

<!-- PDF p.63; extraction unit 314 -->

```text
# Prepare the data to be sent
# model: the model defined by the user when setting up RKLLM-Server, which has no effect here
# messages: the questions input by the user; supports adding multiple questions to messages
# stream: whether to enable streaming dialogue, same as the OpenAI interface
# enable_thinking: whether to enable deep thinking
# tools: user's description of custom functions
data = {
   "model": 'your_model_deploy_with_RKLLM_Server',
   "messages": [{"role": "user", "content": user_message}],
   "stream": is_streaming,
   "enable_thinking": False,
   "tools": None
}
```

<!-- PDF p.63; extraction unit 315 -->

5) Envoyez une demande au serveur RKLLM-Server-Flask et récupérez les données retournées.

<!-- PDF p.63; extraction unit 316 -->

```text
responses = session.post(server_url, json=data, headers=headers,
stream=is_streaming, verify=False)
```

<!-- PDF p.63; extraction unit 317 -->

6) Définir la méthode d'analyse pour la structure des données retournées.

<!-- PDF p.64; extraction unit 318 -->

```text
# Parse the response
# Non-streaming transmission
if not is_streaming:
       if responses.status_code == 200:
       print("Q:", data["messages"][-1]["content"])
       print("A:", json.loads(responses.text)["choices"][-1]["message"]["content"])
   else:
       print("Error:", responses.text)

# Streaming transmission
else:
   if responses.status_code == 200:
       print("Q:", data["messages"][-1]["content"])
       print("A:", end="")
       for line in responses.iter_lines():
if line:
             line = json.loads(line.decode('utf-8'))
             if line["choices"][-1]["finish_reason"] != "stop":
                 print(line["choices"][-1]["delta"]["content"], end="")

                 sys.stdout.flush()
   else:
       print('Error:', responses.text)
```

<!-- PDF p.64; extraction unit 319 -->

Le processus global des étapes 1 à 6 représente la méthode d'accès API pour le serveur RKLLM-Server-Flask. Les utilisateurs peuvent développer des fonctionnalités personnalisées en fonction du code d'exemple fourni ci-dessus. Il est important que les utilisateurs vérifient l'adresse spécifique du serveur RKLLM-Server-Flask, à savoir l'adresse IP, le numéro de port et l'interface de fonction dont le serveur accepte l'entrée. En outre, lorsqu'ils rencontrent des exigences spécifiques pour les structures de réception d'envoi, les utilisateurs peuvent personnaliser les structures de données requises sur les côtés du serveur et du client pour assurer la mise en œuvre de fonctionnalités personnalisées.

<!-- PDF p.64; extraction unit 320 -->

###### 3.4.1.3.2 Exemple 2 - conversation à un seul virage avec appel de fonction {#34132-example-2---single-turn-conversation-with-function-calling}

<!-- PDF p.64; extraction unit 321 -->

Les GAL ne connaissent pas les renseignements qui n'étaient pas inclus dans leurs données de formation, y compris les événements survenus après la fin de la formation. De plus, ils apprennent par des méthodes probabilistes, ce qui signifie qu'ils ne sont peut-être pas assez précis pour les tâches régies par des règles fixes, comme les calculs mathématiques. Pour remédier à cette limitation, l'appel de fonctions permet au modèle d'invoquer automatiquement des fonctions prédéfinies en fonction des demandes des utilisateurs, afin de récupérer des informations plus précises et en temps réel. Dans cette section, nous illustrons la fonction Fonction Appel en utilisant comme exemple une tâche de requête météorologique. Scénario: Supposons qu'un utilisateur veuille demander au LLM la température actuelle et future à San Francisco. Normalement, le modèle ne peut répondre à ces questions en temps réel. Toutefois,

<!-- PDF p.65; extraction unit 322 -->

l'utilisateur a deux fonctions : une qui récupère la température actuelle d'une ville, et une autre qui récupère la température pour une date précise. L'objectif est que le modèle utilise ces deux fonctions pour générer une réponse précise.

1) Définir l'adresse réseau de RKLLM-Server-Flask. Les utilisateurs doivent définir l'adresse cible en fonction de l'IP spécifique du tableau de développement Linux, du numéro de port défini par le cadre Flask et du nom de la fonction d'accès.

<!-- PDF p.65; extraction unit 323 -->

```text
server_url = 'http://172.16.10.166:8080/rkllm_chat'
```

<!-- PDF p.65; extraction unit 324 -->



2) Définir la forme de l'accès aux API, avec des options pour la transmission non-streaming et la transmission en continu, par défaut à la transmission non-streaming.

<!-- PDF p.65; extraction unit 325 -->

```text
main_demo2(is_streaming=True)
```

<!-- PDF p.65; extraction unit 326 -->



3) Définir l'objet de session en utilisant les requêtes.Session() pour configurer le processus de communication entre l'interface d'accès API et le serveur. Les utilisateurs peuvent personnaliser les modifications en fonction de leurs besoins de développement réels.

<!-- PDF p.65; extraction unit 327 -->

```text
session = requests.Session()
session.keep_alive = False
adapter = requests.adapters.HTTPAdapter(max_retries=5)
session.mount('https://', adapter)
session.mount('http://', adapter)
```

<!-- PDF p.65; extraction unit 328 -->



4) Définir les fonctions nécessaires pour que le LLM appelle :La fonction get_current_temperature retourne la température actuelle d'une ville spécifiée, et la fonction get_temperature_date renvoie la température d'une ville spécifiée à une date spécifiée.

<!-- PDF p.66; extraction unit 329 -->

```text
def get_current_temperature(location: str, unit: str = "celsius"):
       """
       Get current temperature at a location.

       Args:
          location: The location to get the temperature for, in the
format "City, State, Country".
          unit: The unit to return the temperature in. Defaults to
"celsius". (choices: ["celsius", "fahrenheit"])

       Returns:
          the temperature, the location, and the unit in a dict
       """
       return {
          "temperature": 26.1,
          "location": location,
          "unit": unit,
       }

def get_temperature_date(location: str, date: str, unit: str =
"celsius"):
       """
       Get temperature at a location and date.

       Args:
          location: The location to get the temperature for, in the
format "City, State, Country".
          date: The date to get the temperature for, in the format
"Year-Month-Day".
          unit: The unit to return the temperature in. Defaults to
"celsius". (choices: ["celsius", "fahrenheit"])

       Returns:
          the temperature, the location, the date and the unit in a
dict
       """
       return {
          "temperature": 25.9,
          "location": location,
          "date": date,
          "unit": unit}
```

<!-- PDF p.66; extraction unit 330 -->



5) Définir la description de la fonction personnalisée Dans cet exemple, TOOLS contient des descriptions de deux fonctions. Chaque description de fonction contient un objet JSON avec deux champs : type: chaîne, utilisé pour spécifier le type d'outil, actuellement seule "fonction" est une fonction valide : objet, description détaillée de la façon d'utiliser la fonction. Pour chaque fonction, il s'agit d'un objet JSON avec trois champs : name: string indique le nom de la fonction; description: string décrit le but de la fonction; paramètres: JSON Schema (https://json-schema.org/learn/getting-started-step-by-step), utilisé pour

<!-- PDF p.67; extraction unit 331 -->

spécifiez les paramètres acceptés par la fonction. Consultez le lien pour apprendre à construire un schéma JSON. Les champs à noter incluent le type, le besoin et le nombre.

<!-- PDF p.68; extraction unit 332 -->

```text
TOOLS = [
       {
          "type": "function",
          "function": {
             "name": "get_current_temperature",
             "description": "Get current temperature at a location.",
             "parameters": {
                 "type": "object",
                 "properties": {
                    "location": {
                       "type": "string",
                       "description": 'The location to get the temperature for, in the format "City, State, Country".',
                    },
                    "unit": {
                       "type": "string",
                       "enum": ["celsius", "fahrenheit"],
                       "description": 'The unit to return the temperature in. Defaults to "celsius".',
                    },
                 },
                 "required": ["location"],
             },
          },
       },
       {
          "type": "function",
          "function": {
             "name": "get_temperature_date",
             "description": "Get temperature at a location and date.",
             "parameters": {
                 "type": "object",
                 "properties": {
                    "location": {
                       "type": "string",
                       "description": 'The location to get the temperature for, in the format "City, State, Country".',
                    },
                    "date": {
                       "type": "string",
                       "description": 'The date to get the temperature for, in the format "Year-Month-Day".',
                    },
                    "unit": {
                       "type": "string",
                       "enum": ["celsius", "fahrenheit"],
                       "description": 'The unit to return the temperature in. Defaults to "celsius".',
                    },
                 },
                 "required": ["location", "date"],
             },
          },
       },
   ]
```

<!-- PDF p.68; extraction unit 333 -->



6) Définir la structure utilisée pour emballer les données envoyées pendant le processus d'appel de l'API. Accès de l'utilisateur

<!-- PDF p.69; extraction unit 334 -->

vers RKLLM-Server-Flask sera inclus dans cette structure, commençant le premier appel à LLM.

<!-- PDF p.69; extraction unit 335 -->

```text
# Prepare the data to be sent
# model: The model defined by the user when setting up RKLLM-Server, which has no effect here
# messages: Questions entered by the user; this example only supports one question, i.e., a single round of dialogue
# stream: Whether to enable streaming dialogue
# enable_thinking: Whether to enable deep thinking
# tools: User description of custom functions

messages = [
   {"role": "system", "content": "You are Qwen, created by Alibaba Cloud. You are a helpful assistant.\n\nCurrent Date: 2024-09-30"},
   {"role": "user",  "content": "What's the temperature in San Francisco now? How about tomorrow?"},
   ]

data = {
       "model": 'your_model_deploy_with_RKLLM_Server',
       "messages": messages,
       "stream": False,
       "enable_thinking": False,
       "tools": TOOLS
   }

# Send a POST request
responses = session.post(server_url, json=data, headers=headers,
stream=False, verify=False)
```

<!-- PDF p.69; extraction unit 336 -->

Le premier appel à LLM renvoie les données suivantes : c'est-à-dire qu'il retourne les paramètres d'entrée de la fonction définie par l'utilisateur.

<!-- PDF p.69; extraction unit 337 -->

```text
server_answer = json.loads(responses.text)["choices"][-1]["message"]["content"]
matches = re.findall(r"<tool_call>\s*(\{.*?\})\s*</tool_call>",
''.join(server_answer), re.DOTALL)
print("server_answer:", server_answer, '\n')

'''
The following is the output of print("server_answer:", server_answer,
'\n')

server_answer: <tool_call>
{"name": "get_current_temperature", "arguments": {"location": "San Francisco"}}
</tool_call>
<tool_call>
{"name": "get_temperature_date", "arguments": {"location": "San Francisco", "date": "2024-10-01"}}
</tool_call>
'''
```

<!-- PDF p.69; extraction unit 338 -->



7) Ensuite, analysez le retour LLM, construisez l'entrée pour le deuxième appel à LLM, et lancez le deuxième appel à LLM.

<!-- PDF p.70; extraction unit 339 -->

```text
result = [json.loads(match) for match in matches]
for function_call in result:
   messages.append({'role': 'assistant', 'content': '',
'function_call':function_call})

tool_calls = [{'function': result[i]} for i in range(len(result))]
function_call = []
for tool_call in tool_calls:
   if fn_call := tool_call.get("function"):
       fn_name: str = fn_call["name"]
       fn_args: dict = fn_call["arguments"]
       fn_res: str = json.dumps(get_function_by_name(fn_name)(**fn_args))
       messages.append({'role': 'tool', 'name': fn_name,
'content':fn_res})

print("messages:", messages, '\n')

'''
The following is the output of print("messages:", messages, '\n')

messages: [{'role': 'system', 'content': 'You are Qwen, created by
Alibaba Cloud. You are a helpful assistant.\n\nCurrent Date: 2024-09-30'}, {'role': 'user', 'content': "What's the temperature in San Francisco now? How about tomorrow?"}, {'role': 'assistant', 'content':
'', 'function_call': {'name': 'get_current_temperature', 'arguments':
{'location': 'San Francisco'}}}, {'role': 'assistant', 'content': '',
'function_call': {'name': 'get_temperature_date', 'arguments':
{'location': 'San Francisco', 'date': '2024-10-01'}}}, {'role': 'tool',
'name': 'get_current_temperature', 'content': '{"temperature": 26.1,
"location": "San Francisco", "unit": "celsius"}'}, {'role': 'tool',
'name': 'get_temperature_date', 'content': '{"temperature": 25.9,
"location": "San Francisco", "date": "2024-10-01", "unit":
"celsius"}'}]
'''

data = {
"model": 'your_model_deploy_with_RKLLM_Server',
"messages": messages,
"stream": is_streaming,
"enable_thinking": False,
"tools": TOOLS
}

# Send a POST request
responses = session.post(server_url, json=data, headers=headers,
stream=is_streaming, verify=False)
```

<!-- PDF p.70; extraction unit 340 -->



8) Parse la structure des données retournées du deuxième appel à LLM pour obtenir la réponse finale du modèle sur la température actuelle de San Francisco et la température de demain.

<!-- PDF p.71; extraction unit 341 -->

```text
if not is_streaming:
       # Parse the response
       if responses.status_code == 200:
          print("A:", json.loads(responses.text)["choices"][-1]["message"]["content"])
       else:
          print("Error:", responses.text)
else:
   if responses.status_code == 200:
       print("A:", end="")
       for line in responses.iter_lines():
       if line:
          line = json.loads(line.decode('utf-8'))
          if line["choices"][-1]["finish_reason"] != "stop":
             print(line["choices"][-1]["delta"]["content"], end="")
             sys.stdout.flush()
   else:
       print('Error:', responses.text)

'''
The following is the output of print()

A:The current temperature in San Francisco is 26.1°C. Tomorrow, the temperature is expected to be 25.9°C.
'''
```

<!-- PDF p.71; extraction unit 342 -->

Le processus global décrit aux étapes 1 à 8 sert d'exemple pour l'utilisation de l'appel de fonction avec le moteur RKLLM-Server-Flask. Les utilisateurs peuvent développer des fonctionnalités personnalisées en fonction du code d'exemple fourni ci-dessus. Il est important de noter que les utilisateurs doivent s'assurer que la LLM sélectionnée supporte la fonction d'appel de fonction. De plus, pour les modèles ayant des capacités relativement limitées – comme Qwen3-0.6B – l'appel de fonction peut échouer parce que le modèle ne peut pas renvoyer avec précision les paramètres d'entrée pour les fonctions définies par l'utilisateur après le premier appel.

<!-- PDF p.71; extraction unit 343 -->

#### 3.4.2 Exemple de déploiement de RKLLM-Server-Gradio {#342-deployment-example-of-rkllm-server-gradio}

<!-- PDF p.71; extraction unit 344 -->

Gradio est une bibliothèque Python simple et facile à utiliser utilisée pour construire rapidement des interfaces interactives pour les modèles d'apprentissage automatique. Dans cette section, nous allons spécifiquement introduire comment déployer rapidement RKLLM- Server-Gradio sur un appareil Linux utilisant Gradio, et accéder directement au serveur dans le réseau local pour effectuer l'inférence de modèle RKLLM. La figure suivante montre un exemple d'interface web après avoir déployé avec succès RKLLM-Server-Gradio:

<!-- PDF p.72; extraction unit 345 -->

![Figure technique originale de RKLLM — PDF p.72](/docs/rockchip-rkllm-sdk/assets/en-p072-figure-02.webp)

<!-- PDF p.72; extraction unit 346 -->

Figure 3-4 Page d'accès externe pour l'exemple de déploiement RKLLM-Server Dans le répertoire rkllm_server_demo actuel, le code d'implémentation spécifique pour l'exemple de déploiement RKLLM- Server-Gradio montré à la figure 3-3 est inclus. Les utilisateurs peuvent également utiliser directement le script de déploiement à un clic build_rkllm_server_gradio.sh pour configurer rapidement RKLLM-Server-Gradio. Après un déploiement réussi, les utilisateurs peuvent choisir d'accéder au modèle RKLLM pour inférence soit par l'interface web soit via l'accès API.

<!-- PDF p.72; extraction unit 347 -->

##### 3.4.2.1 Côté serveur: Introductions pour l'exemple RKLLM-Server-Gradio {#3421-server-side-introductions-for-rkllm-server-gradio-example}

<!-- PDF p.72; extraction unit 348 -->

Le script de déploiement en un clic build_rkllm_server_gradio.sh est conçu pour faciliter la configuration rapide de RKLLM-Server-Gradio sur une carte de développement Linux. Comme pour le processus de configuration de RKLLM-Server-Flask, les utilisateurs doivent prêter attention aux points suivants avant d'utiliser le script de déploiement en un clic :

<!-- PDF p.72; extraction unit 349 -->

1) Assurez-vous que la carte de développement est connectée au réseau via un câble Ethernet. Utilisez la commande ifconfig dans le shell adb pour interroger l'adresse IP spécifique de la carte de développement. RKLLM- Server-Gradio sera configuré comme un serveur dans le réseau local en utilisant cette adresse IP pour accepter l'accès du client.

<!-- PDF p.72; extraction unit 350 -->

2) Les utilisateurs doivent effectuer la conversion en douceur du modèle RKLLM et ont poussé le modèle RKLLM vers le tableau Linux avant d'exécuter le script de déploiement en un clic.

<!-- PDF p.73; extraction unit 351 -->

L'utilisation du script de déploiement en un clic build_rkllm_server_gradio.sh est similaire à celle de build_rkllm_server_flask.sh:

<!-- PDF p.73; extraction unit 352 -->

```text
./build_rkllm_server_gradio.sh
   --workshop [RKLLM-Server Working Path]
   --model_path [Absolute Path of Converted RKLLM Model on Board] --platform [Target Platform: RK3588/RK3576/RK3562/RV1126B]
   [--lora_model_path [LoRA Model Path]]
   [--prompt_cache_path [Prompt Cache File Path]]
```

<!-- PDF p.73; extraction unit 353 -->

De même, le paramètre atelier spécifie le répertoire de travail de RKLLM-Server-Gradio sur l'appareil; le paramètre model_path indique le chemin absolu du modèle RKLLM sur l'appareil, qui a été converti en utilisant RKLLM-Toolkit, et RKLLM-Server-Gradio lit le modèle à partir de ce chemin pendant l'opération; le paramètre plate-forme spécifie le type de plate-forme utilisé, comme RK3588, RK3576, RK3562 ou RV1126B; lora_model_path et prompt_cache_path sont des paramètres optionnels, permettant à l'utilisateur de spécifier les chemins de fichiers pour charger un modèle LoRA ou d'utiliser la fonction Prompt si nécessaire. Les utilisateurs peuvent appeler directement le script build_rkllm_server_gradio.sh du côté PC (pas sur le tableau de développement) en utilisant la commande suivante pour déployer rapidement l'exemple RKLLM-Server-Gradio :

<!-- PDF p.73; extraction unit 354 -->

```text
./build_rkllm_server_gradio.sh
   --workshop /user/data
   --model_path /user/data/model.rkllm
   --platform rk3588
```

<!-- PDF p.73; extraction unit 355 -->

Après l'exécution de la commande ci-dessus, le script de déploiement en un clic effectuera les étapes suivantes :

<!-- PDF p.73; extraction unit 356 -->

1) Vérifiez l'environnement Linux sur le tableau.

<!-- PDF p.73; extraction unit 357 -->

2) Installez automatiquement la bibliothèque Gradio si elle n'est pas déjà installée.

<!-- PDF p.73; extraction unit 358 -->

3) Poussez les fichiers nécessaires sous rkllm_server_demo/rkllm_server sur le tableau.

<!-- PDF p.73; extraction unit 359 -->

4) Indexer le modèle RKLLM dans le répertoire de travail préréglé pour RKLLM-Server-Gradio. Une fois que vous voyez le message "RKLLM Model a été initialisé avec succès!" dans le terminal, il indique que l'exemple RKLLM-Server-Gradio a été lancé avec succès.

<!-- PDF p.74; extraction unit 360 -->

![Figure technique originale de RKLLM — PDF p.74](/docs/rockchip-rkllm-sdk/assets/en-p074-figure-02.webp)

transcription copieuse du journal original (pas une mesure ArmSoM; compte flou non reconstruit):

```text
warnings.warn(
=========init....===========
rkllm-runtime version: 1.0.2b9, rknpu driver version: 0.9.7, platform: RK3588
load prompt cache from '/data/cw/prompt_cache.bin'
loaded a prompt cache with prompt size of 27 tokens
RKLLM Model has been initialized successfully!
===========================
Running on local URL:  http://0.0.0.0:8080
To create a public link, set `share=True` in `launch()`.
```

<!-- PDF p.74; extraction unit 361 -->

Figure 3-5 Déploiement réussi de RKLLM-Server-Gradio dans le terminal En référant le code spécifique de build_rkllm_server_gradio.sh, les utilisateurs peuvent comprendre le processus de déploiement détaillé de l'exemple RKLLM-Server-Gradio. Cela peut aider les utilisateurs à déployer des serveurs personnalisés de façon plus flexible. Il est important de souligner qu'à l'étape 3 de build_rkllm_server_gradio.sh, le script de déploiement en un clic synchronise automatiquement la version actuelle de RKLLM Runtime vers rkllm_server/lib/librkllmrt.so. Cela garantit que gradio_server.py indexe librkllmrt.so lors de l'exécution, et les utilisateurs doivent prêter attention à l'invocation de librkllmrt.so lors de la personnalisation du serveur.

<!-- PDF p.74; extraction unit 362 -->

##### 3.4.2.2 Côté serveur: Introductions pour l'exemple RKLLM-Server-Gradio {#3422-server-side-introductions-for-rkllm-server-gradio-example}

<!-- PDF p.74; extraction unit 363 -->

La mise en œuvre du déploiement de RKLLM-Server-Gradio est similaire à celle de RKLLM-Server-Flask. Il utilise également la bibliothèque ctypes pour appeler directement la bibliothèque RKLLM Runtime pour effectuer l'inférence de modèle RKLLM. Le processus de mise en oeuvre du déploiement spécifique peut être mentionné dans la figure ci-dessous :

<!-- PDF p.74; extraction unit 364 -->

![Figure technique originale de RKLLM — PDF p.74](/docs/rockchip-rkllm-sdk/assets/en-p074-figure-03.webp)

<!-- PDF p.74; extraction unit 365 -->

Figure 3-6 Aperçu du processus de mise en oeuvre du déploiement RKLLM-Server-Flask La différence est que RKLLM-Server-Gradio choisit d'utiliser la bibliothèque gradio pour mettre en œuvre la configuration du serveur et terminer la communication avec le client, fournissant un service Web simple. Cela nécessite une manipulation spécifique de l'interface Gradio dans RKLLM-Server-Gradio comme suit:

<!-- PDF p.75; extraction unit 366 -->



1)La bibliothèque de fonctions Gradio fournit une communication complète pour les données d'entrée et de sortie, il n'est donc pas nécessaire de définir des implémentations d'entrée-sortie complexes pour le serveur via Flask.

2)Gradio est un cadre de déploiement basé sur différents éléments de contrôle. Pendant l'utilisation, il est nécessaire d'appeler différents composants Gradio pour compléter la conception de l'interface et spécifier les conditions de déclenchement, la logique d'appel de fonction, et la logique de flux de données entre différents composants pour chaque élément. Les utilisateurs peuvent se référer au code principal de rkllm_server/gradio_server.py pour comprendre l'implémentation spécifique de RKLLM-Server-Gradio, et en modifiant les définitions d'initialisation du modèle RKLLM à l'intérieur, ils peuvent mettre en œuvre différents modèles personnalisés. De plus, les utilisateurs peuvent se référer à l'exemple de déploiement du RKLLM-Server-Gradio pour déployer leur propre serveur personnalisé.

<!-- PDF p.75; extraction unit 367 -->

##### 3.4.2.3 Client: RKLLM-Server-Gradio Instructions d'utilisation {#3423-client-rkllm-server-gradio-usage-instructions}

<!-- PDF p.75; extraction unit 368 -->

Après avoir déployé avec succès le RKLLM-Server-Gradio sur une carte de développement Linux, les utilisateurs peuvent y accéder par deux méthodes : "Interface Access" et "API Access".

<!-- PDF p.75; extraction unit 369 -->

1) Accès à l'interface : Après avoir réussi à démarrer le RKLLM-Server-Gradio avec le script de déploiement en un clic, les utilisateurs peuvent accéder directement au modèle RKLLM pour une interaction rapide en ouvrant n'importe quel navigateur Web sur un ordinateur dans le réseau local actuel et en naviguant vers "board_IP:8080" (par exemple, "172.16.10.178:8080" comme indiqué à la figure 3-2). Gradio intègre automatiquement Markdown, HTML et d'autres syntaxes, s'adaptant au format des résultats de sortie du modèle RKLLM, comme les extraits de code et le texte Markdown. De plus, lors de la configuration de RKLLM-Server, une file d'attente d'accès est lancée. Lorsque plusieurs utilisateurs interagissent avec le serveur RKLLM simultanément, les entrées sont traitées et retournées dans l'ordre où elles ont été soumises. Il est important de noter que lorsque l'interaction d'un utilisateur avec le serveur RKLLM est dans l'état d'inférence (c.-à-d. que la boîte de dialogue est surlignée), le serveur n'acceptera pas la prochaine entrée de l'utilisateur avant que l'inférence actuelle ne soit terminée.

<!-- PDF p.75; extraction unit 370 -->

2) API Access : Dans le répertoire rkllm_server_demo, chat_api_gradio.py est fourni. Après avoir installé gradio_client sur le PC (en utilisant la commande : pip install gradio_client), les utilisateurs peuvent interagir avec le serveur RKLLM-Server uniquement via l'interface API sans s'appuyer sur l'interface graphique, comme indiqué dans

<!-- PDF p.76; extraction unit 371 -->

Voir figure ci-après. Avant d'utiliser chat_api_gradio.py, il est important de modifier l'adresse IP du code pour correspondre à l'adresse IP actuelle du tableau de développement, comme indiqué dans le code suivant.

<!-- PDF p.76; extraction unit 372 -->

```text
from gradio_client import Client
client = Client("http://172.16.10.xx:8080/")
```

<!-- PDF p.76; extraction unit 373 -->

![Figure technique originale de RKLLM — PDF p.76](/assets/localized/figures/en/0593f27d5a192716617a.webp)

transcription copieuse du journal original (pas une mesure ArmSoM; compte flou non reconstruit):

```text
(base) [原图已模糊 / blurred in original]/rkllm/rkllm-runtime/examples/rkllm_server_demo$ python chat_api.py
===========================
在终端中输入您的问题，即可与 RKLLM 模型进行对话....
===========================
请输入您的问题: 请给出福州的介绍
Loaded as API: http://172.16.10.102:8080/ ✓
Q: 请给出福州的介绍
A: 福州，福建省省会，位于中国东南沿海的大陆架上，东临太平洋，西隔台湾海峡与台湾岛相望；北濒东海，南界巴士海峡与菲律宾群岛相对。全市总面积13247平方千米，其中市区面积6580平方千米。福州市气候温暖湿润，四季分明，是著名的“鱼米之乡”。福州是中国东南沿海重要的港口城市和风景名胜区，拥有众多的历史文化遗产和自然景观。
请输入您的问题:
```

<!-- PDF p.76; extraction unit 374 -->

Figure 3-7 Accès à la radio RKLLM-Server-Gradio via les appels API dans le terminal Les utilisateurs peuvent choisir entre les deux méthodes d'invocation client en fonction de leurs besoins spécifiques. Par exemple, lorsqu'il s'agit de fournir des services interactifs au sein d'un réseau local, il est recommandé d'utiliser la méthode d'accès à l'interface. D'autre part, si la personnalisation des comportements d'accès à RKLLM-Server-Gradio est nécessaire, il est conseillé d'utiliser API Access pour le développement ultérieur. Enfin, il est important de noter que dans la mise en œuvre de RKLLM-Server-Gradio, il n'y a pas de définition des structures de données pour l'envoi et la réception de données similaires à OpenAI-API. Par conséquent, cette mise en œuvre de déploiement n'est pas compatible avec l'interface OpenAI-API. Lors de la poursuite du développement, les utilisateurs devraient se référer à l'implémentation spécifique de la fonction dans chat_api_gradio.py. Si la compatibilité avec l'interface OpenAI-API est requise, veuillez vous référer à la mise en œuvre de RKLLM- Server-Flask.

<!-- PDF p.77; extraction unit 375 -->

## 4 Référence {#4-reference}

<!-- PDF p.77; extraction unit 376 -->

- Oui. https://github.com/airockchip/rknn-llm - C'est pas vrai. https://github.com/airockchip/rknn-toolkit2

## Index des liens source originale {#original-source-link-index}

[developer.arm.com: 10-2-2020-11](https://developer.arm.com/downloads/-/gnu-a/10-2-2020-11)

[github.com: AutoGPTQ](https://github.com/AutoGPTQ/AutoGPTQ)

[github.com: rknn-llm](https://github.com/airockchip/rknn-llm)

[github.com: rknpu-driver](https://github.com/airockchip/rknn-llm/tree/main/rknpu-driver)

[github.com: rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2)

[github.com: téléchargement non pris en charge](https://github.com/android/ndk/wiki/Unsupported-Downloads)

[github.com: develop-5.10](https://github.com/rockchip-linux/kernel/tree/develop-5.10)

{% endraw %}
