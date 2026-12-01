---
title: RKNN2 SDK V2.5.0 · Environnement, versions et connexion de carte
description: RKNN2 SDK V2.5.0 · Environnement, versions et connexion de carte · Série complète de guides de développement
excerpt: Environnement, versions et connexion de carte
translation_key: rknn-v250-sdk-guide-environment
slug: rknn-v250-sdk-guide-environment
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence plate-forme : cet article suit le guide de développement de Rockchip RKNN2 SDK V2.5.0, incluant seulement les combinaisons SoCs, Linux/Android Runtime et Toolkit indiquées par la source. Les fonctionnalités s'appliquent dans les conditions de puce, SDK, pilote et noyau dans chaque section, pas automatiquement à chaque carte ArmSoM. Vérifiez les versions BSP, NPU, Runtime et modèle avant le déploiement. Aucune validation matérielle ArmSoM n'a été effectuée; les journaux, les figures de performance et les exemples appartiennent à la source.

Sources et correction: le chinois suit le chinois V2.5.0 (182 pages); l'anglais, le russe et l'allemand suivent le français V2.5.0 (208 pages). Les informations techniques propres à une source sont conservées; le contenu de la version antérieure n'est pas présenté comme un fait nouveau. Les chiffres chinois proviennent du PDF chinois; les chiffres EN/RU/DE proviennent du PDF anglais, y compris les diagrammes de flux vectoriels extraits séparément. Les numéros de section et d'équation originaux demeurent. Certaines références croisées de sources utilisent encore des numéros de chapitres anciens; les exemples de capacité en forme dynamique contiennent -1224+140=264, TP_NORM les états de support conflit, et des noms tels que init()/rknn.val_perf() diffèrent des descriptions ultérieures de l'API. Ces problèmes de source sont conservés et doivent être vérifiés par rapport aux en-têtes/références API réels de V2.5.0 SDK avant l'exécution. Le code et les paramètres restent; les emballages PDF et les continuations de table sont réparés.

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RKNN2 SDK V2.5.0 · 2/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

**Environnement, versions et connexion au tableau**

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

[7. Cycle de vie du runtime, dispositions des données et mémoire](/fr/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. Interfaces zéro copie et contraintes d’entrée-sortie](/fr/articles/rknn-v250-sdk-guide-zero-copy/)

[9. Déploiement avec l’API C et génération de code](/fr/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Déploiement Python avec Toolkit Lite2](/fr/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. API Matmul et dispositions des matrices](/fr/articles/rknn-v250-sdk-guide-matmul/)

[12. Configuration multicœur du NPU et performances](/fr/articles/rknn-v250-sdk-guide-multicore/)

[13. Modèles à formes dynamiques et déploiement](/fr/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. Inférence multibatch](/fr/articles/rknn-v250-sdk-guide-multi-batch/)

[15. SRAM du NPU RK3588/RK3576](/fr/articles/rknn-v250-sdk-guide-sram/)

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 1.2 Versions et environnement de développement {#12-versions-and-development-environment}

RKNN-Toolkit2 prend en charge deux versions différentes, l'une est pour le x86, l'autre pour le ARM64. Les deux ont la même configuration d'installation, sauf pour ARM64 n'a pas encore pris en charge docker. En outre, ARM64 prend en charge uniquement les modèles à partir de la structure onnx et pytorch pour la conversion. Les modèles d'autres cadres ne sont pas en accord pour le moment.

La différence entre la version de x86 et ARM64:

| Cadre de développement | x86 | ARM64 |
| --- | --- | --- |
| Café | ✔ | ✗ |
| TensorFlow | ✔ | ✗ |
| TF Lite | ✔ | ✗ |
| ONNX | ✔ | ✔ |
| DarkNet | ✔ | ✗ |
| PyTorch | ✔ | ✔ |

La différence entre les outils :

| Outils dépendants | x86 | ARM64 |
| --- | --- | --- |
| adb | ✔ | ✗ |
| rknn_server | ✔ | ✗ |
| rknn durée d'exécution | ✔ | ✔ |

La différence lors de l'utilisation de x86 ou ARM64:

La principale différence est d'utiliser la fonction de débogage, comme l'analyse de précision ou l'inférence, ARM64 est installé sur ARM64 Linux, puis d'utiliser ces fonctions mentionnées ci-dessus, il suffit de s'assurer que le librknnrt.so est situé sur '/usr/lib64'. Puisque le ARM64 ne supporte pas adb, il ne fonctionne que sur le tableau actuel. Mais x86 nécessite la mise à jour et l'utilisation du rknn_server et s'assure que adb est disponible pour utiliser ces fonctions de débogage et se connecter à d'autres cartes si nécessaire.

En dehors de cela, x86 et ARM64 peuvent avoir des différences de performance en ce qui concerne l'analyse de précision ou la quantification.

Remarque : Pour la préparation de l'environnement de développement RK2118, veuillez consulter -01_RKNN2_RK2118_QuickStart_V2.5.0.

### 1.2.1 Installation de la trousse d'outils RKNN2 {#121-installing-rknn-toolkit2}

Ce chapitre fournit deux méthodes pour installer RKNN-Toolkit2: Docker et Pip. Les utilisateurs peuvent choisir l'une ou l'autre méthode selon leurs préférences.

#### 1.2.1.1 INSTALLATION PAR LE DOCKER {#1211-installation-via-docker}

##### 1.2.1.1.1 Installation de Docker {#12111-install-docker}

Les utilisateurs qui ont déjà installé Docker peuvent sauter cette étape. Pour les utilisateurs qui n'ont pas installé Docker, veuillez suivre le manuel d'installation officiel. Lien manuel officiel d'installation Docker: https://docs.docker.com/install/linux/docker-ce/ubuntu/.

Remarque : Assurez-vous d'ajouter l'utilisateur au groupe de branleurs.

```text
# Create docker group
sudo groupadd docker
# Add the current user to the docker group
sudo usermod -aG docker $USER
# Update and activate the docker group
newgrp docker
# Verify that sudo is not needed to execute docker commands
docker run hello-world
```

Si cela fonctionne, les résultats sont les suivants:

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
```

##### 1.2.1.1.2 Préparation de l'image {#12112-image-preparation}

Cette section présente deux méthodes de préparation de l'environnement d'image RKNN-Toolkit2, et l'une ou l'autre peut être choisie.

**1. Création d'un environnement image via Dockerfile**

Dans le dossier Docker/docker_file du projet RKNN-Toolkit2, Dockerfiles pour la construction de l'environnement de développement RKNN- Toolkit2 sont fournis. Les utilisateurs créent l'image avec la commande Docker comme suit.

```text
# Note: xx and x.x.x below represent version numbers, please replace them with actual values
cd docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

**2. Chargement d'une image Docker avec tous les environnements de développement préemballés**

Télécharger la version correspondante du fichier de projet RKNN-Toolkit2. Après la décompression, obtenez l'image Docker avec tous les environnements de développement préemballés dans le dossier docker/docker_image.

Lien de téléchargement du disque réseau: https://console.zbox.filez.com/l/I00fc3. Code d'extraction: rknn

Exécutez la commande suivante pour charger le fichier image correspondant à la version Python.

```text
# Note: x.x.x represents the version number of RKNN-Toolkit2, and cpxx represents the Python version number
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

##### 1.2.1.1.3 Interroger l'information sur l'image {#12113-querying-image-information}

Une fois l'image créée ou chargée avec succès, vérifiez les informations de l'image Docker :

```text
docker images
```

Les informations pertinentes de l'image RKNN-Toolkit2 seront affichées:

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

##### 1.2.1.1.4 Exécution de l ' image {#12114-running-the-image}

Exécutez la commande suivante pour exécuter l'image Docker, les utilisateurs entreront dans l'environnement bash de l'image.

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb rknn-toolkit2:x.x.x-cpxx /bin/bash
```

Les utilisateurs peuvent cartographier le code de dossier "exemples" dans l'environnement de docker en ajoutant le paramètre "-v &lt;host src folder&gt;:&lt;image dst folder&gt;".

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb -v /your/rknn-toolkit2-x.x.x/examples:/examples rknn-
toolkit2:x.x.x-cpxx /bin/bash
```

##### 1.2.1.1.5 Exécution de la démo {#12115-running-the-demo}

```text
cd examples/onnx/yolov5
python test.py
```

Après avoir réussi le script, les résultats doivent être les suivants:

```text
class score xmin, ymin, xmax, ymax
--------------------------------------------------
person 0.884 [ 208, 244, 286, 506]
person 0.868 [ 478, 236, 559, 528]
person 0.825 [ 110, 238, 230, 534]
person 0.339 [ 79, 353, 122, 516]
bus 0.705 [ 92, 128, 554, 467]
```

#### 1.2.1.2 INSTALLATION VIA PIP {#1212-installation-via-pip}

##### 1.2.1.2.1 Installation de l'environnement Python {#12121-install-python-environment}

Si l'environnement Python est déjà installé, les utilisateurs peuvent sauter cette étape.

```text
sudo apt-get update
sudo apt-get install python3 python3-dev python3-pip
sudo apt-get install libxslt1-dev zlib1g zlib1g-dev libglib2.0-0 libsm6 libgl1-mesa-glx libprotobuf-dev gcc
```

Si les utilisateurs veulent installer le RKNN-Toolkit2 dans l'environnement local (environnement virtuel non-Conda), veuillez passer à l'étape 2.1.2.4 après avoir installé Python avec succès.

##### 1.2.1.2.2 Installer l'outil Conde {#12122-install-conda-tool}

S'il y a plusieurs versions de Python installées sur le système, il est recommandé d'utiliser Conde pour gérer l'environnement Python.

Vérifiez si Conde est installé et la version. Si elle est déjà installée, les utilisateurs peuvent sauter cette étape.

```text
conda -V
# Prompt conda: command not found means conda is not installed.
# Successful installation will display the version such as: conda X.X.X
# X.X.X means version number, such as 23.9.0.
```

Téléchargez le paquet d'installation de Conde:

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

Installer Conde :

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

Version ARM64 :

Téléchargez le paquet d'installation de Conde:

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-aarch64.sh
```

Installer Conde :

```text
chmod 777 Miniforge3-Linux-aarch64.sh
bash Miniforge3-Linux-aarch64.sh
```

##### 1.2.1.2.3 Créer un environnement de conda RKNN-Toolkit2 {#12123-create-rknn-toolkit2-conda-environment}

Entrez l'environnement de base de Coda :

```text
source ~/miniforge3/bin/activate # Miniforge install directory path
# (base) xxx@xxx-pc:~$
```

Créer un environnement Coda nommé "RKNN-Toolkit2" avec la version Python 3.8 (version de recommandation):

```text
conda create -n RKNN-Toolkit2 python=3.8
```

Entrez l'environnement 'RKNN-Toolkit2' Conde:

```text
conda activate RKNN-Toolkit2
# (RKNN-Toolkit2) xxx@xxx-pc:~$
```

##### 1.2.1.2.4 Installer la trousse d'outils RKNN2 {#12124-install-rknn-toolkit2}

Après avoir activé l'environnement 'RKNN-Toolkit2' Conda, vous pouvez installer RKNN-Toolkit2 en utilisant soit la source pip, soit un paquet de roues local: - Installer via la source pip

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

Installer via un paquet de roues local

```text
# Please choose the appropriate requirements file based on the Python version and processor architecture:
# where cpxx is the Python version
pip install -r /rknn-toolkit2/packages/x86_64/requirements_cpxx.txt
# pip install -r /rknn-toolkit2/packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# Please choose the appropriate wheel package file based on the Python version and processor architecture:
# where x.x.x is the RKNN-Toolkit2 version number, cpxx is the Python version
pip install /rknn-toolkit2/packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-
manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install /rknn-toolkit2/packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-
manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

Si aucune erreur ne se produit après l'exécution de la commande suivante, l'installation est réussie.

```text
$ python
>>> from rknn.api import RKNN
```

### 1.2.2 Configuration de l'environnement des périphériques NPU {#122-npu-device-environment-setup}

#### 1.2.2.1 CONFIRMATION DE LA VERSION DÉRIVÉE DU NPU {#1221-npu-driver-version-confirmation}

Commandes de requête & #160;:

```text
dmesg | grep -i rknpu
# or
cat /sys/kernel/debug/rknpu/version
# or
cat /sys/kernel/debug/rknpu/driver_version
# or
cat /proc/debug/rknpu/driver_version
```

Résultats de la demande de renseignements :

```text
RKNPU driver: vX.X.X
```

X.X.X signifie le numéro de version tel que 0.9.2.

Le firmware de Rockchip est livré avec le pilote RKNPU préinstallé. Si les commandes ci-dessus ne peuvent pas interroger la version du pilote NPU, il se peut que le firmware tiers n'ait pas installé le pilote RKNPU. Ouvrez le fichier de configuration du noyau avec l'option "CONFIG_ROCKCHIP_RKNPU=y", recompilez le pilote du noyau et clignez-le. Il est recommandé que la version du pilote RKNPU soit &gt;=0.9.2.

#### 1.2.2.2 CONFIANCE DE L'ENVIRONNEMENT EN MATIÈRE DE CONNEXION DES PPU {#1222-npu-device-connection-environment-confirmation}

La fonction de débogage PC-à-bord de RKNN-Toolkit2 nécessite le serveur RKNN du côté du développement. C'est un service proxy de fond qui fonctionne sur l'appareil, responsable de la réception des commandes et des données transmises depuis l'ordinateur via USB, de l'exécution des interfaces correspondantes, et de la restitution des résultats à l'ordinateur. Il faut donc confirmer si l'appareil a démarré le serveur RKNN.

Remarque : ARM64 n'a pas besoin d'utiliser le serveur RKNN pour déboger, en sautant cette étape si vous utilisiez ARM64 pour la boîte à outils RKNN2.

Vérifiez s'il y a un processus RKNN Server qui fonctionne sur le tableau de développement.

```text
adb shell
ps | grep rknn_server
```

Résultats de la demande de renseignements :

```text
702 root 1192 S grep rknn_server
```

Si l'identifiant de processus RKNN Server est interrogé, cela signifie que RKNN Server démarre normalement. Si l'identifiant de processus RKNN Server n'est pas interrogé, exécutez la commande suivante pour démarrer manuellement le serveur RKNN Server et ensuite la requête.

Démarrer manuellement le serveur RKNN sur Android :

```text
su
setenforce 0
nohup /vendor/bin/rknn_server >/dev/null&
```

RK356X/RK3576/RK3588/RV1126B Système Linux pour démarrer manuellement le serveur RKNN :

```text
nohup /usr/bin/rknn_server >/dev/null&
```

RV1103/RV1103B/RV1106/RV1106B Système Linux pour démarrer manuellement le serveur RKNN :

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

En général, les firmwares de Rockchip intègrent le serveur RKNN qui démarre automatiquement pendant le démarrage. S'il n'y a pas de démarrage automatique ou aucun fichier pertinent pour le démarrage manuel, veuillez installer ou mettre à jour manuellement le serveur RKNN.

#### 1.2.2.3 INSTALLATION ET MISE À JOUR DES SERVICES RKNN {#1223-rknn-server-installation-and-update}

La fonction de débogage connectée à la carte de RKNN-Toolkit2 nécessite l'installation de l'environnement RKNPU2 sur la carte et le démarrage du service RKNN Server. Voici deux concepts fondamentaux de l'environnement RKNPU2 :

1. RKNN Server: Un service proxy de fond qui fonctionne sur le tableau de développement. Il reçoit les données transmises par le PC via USB, exécute l'interface correspondante de l'exécution à bord, et retourne les résultats au PC.

2. RKNPU2 Bibliothèque d'exécution

librknnrt.so: La bibliothèque Runtime pour les cartes RK3562 / RK3566 / RK3568 / RK3576 / RK3588 / RV1126B.

librknnmrt.so: La bibliothèque Runtime pour les cartes RV1103 / RV1103B / RV1106 / RV1106B.

Si RKNN Server n'est pas installé sur le tableau, la bibliothèque Runtime n'existe pas, ou les versions de RKNN Server et la bibliothèque Runtime sont incohérentes, vous devez les réinstaller ou les mettre à jour.

Remarque :

1. Si un modèle RKNN avec entrée de dimension dynamique est utilisé, les versions de RKNN Server et de la bibliothèque RKNPU2 Runtime doivent être &gt;= 1.5.0.

2. Si un modèle plus grand que 2 GB est utilisé, la version rknn_server doit être &gt;= 2.0.0b0.

3. Sur les plates-formes à petite mémoire telles que RV1103 / RV1103B / RV1106 / RV1106B, il est recommandé d'utiliser la version rknn_server &gt;= 2.1.0.

4. Assurez-vous que les versions de RKNN Server, de la bibliothèque Runtime et de RKNN-Toolkit2 sont cohérentes; il est recommandé d'installer les dernières versions de toutes ces versions.

5. Le serveur RKNN dans RK2118 n'est pas utilisé pour la fonction de débogage connectée à la carte de RKNN- Toolkit2; c'est le service pour le DSP d'interagir avec le MCU.

6. La version ARM64 ne dépend pas du serveur RKNN, il n'est donc pas nécessaire de la démarrer ou de la mettre à jour. Cependant, la fonction de débogage dépend de la bibliothèque de bord RKNPU2 Runtime, alors assurez-vous que cette bibliothèque existe sur le tableau et est mise à jour à la dernière version.

##### 1.2.2.3.1 Plateforme RK356X/RK3576/RK3588/RV1126B {#12231-rk356xrk3576rk3588rv1126b-platform}

1. Système Android

Vérifiez les versions du serveur RKNN et de la bibliothèque librknnrt.so. Si les numéros de version sont incohérents, mettez-les à jour pour la même version.

```text
# Query the rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"
# Display the rknn_server version as X.X.X
# rknn_server version: X.X.X

# Query the librknnrt.so library version
# 64-bit system
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"
# 32-bit system
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt library version as X.X.X
# librknnrt version: X.X.X
```

Mettre à jour le serveur RKNN et la bibliothèque librknnrt.so.

```text
adb root
adb remount

# 64-bit system:
adb push runtime/Android/rknn_server/arm64/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64

# 32-bit system:
adb push runtime/Android/rknn_server/arm/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib

# Restart the RKNN Server:
adb shell
su
chmod +x /vendor/bin/rknn_server
nohup /vendor/bin/rknn_server >/dev/null&
sync
reboot
```

2. Système Linux

Vérifiez les versions du serveur RKNN et de la bibliothèque librknnrt.so. S'ils sont incohérents, mettez-les à jour dans la même version.

```text
# Query the rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"
# Display the rknn_server version as X.X.X
# rknn_server version: X.X.X

# Query the librknnrt.so library version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt library version as X.X.X
# librknnrt version: X.X.X
```

Mettre à jour le serveur RKNN et la bibliothèque librknnrt.so.

Système 64 bits:

```text
adb push runtime/Linux/rknn_server/aarch64/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/aarch64/librknnrt.so /usr/lib64
```

Système 32 bits:

```text
adb push runtime/Linux/rknn_server/armhf/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/armhf/librknnrt.so /usr/lib
```

Redémarrer le serveur RKNN :

```text
adb shell
chmod +x /usr/bin/rknn_server
nohup /usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

##### 1.2.2.3.2 Plateforme RV1103/RV1103B/RV1106/RV1106B {#12232-rv1103rv1103brv1106rv1106b-platform}

Vérifiez les versions du serveur RKNN et de la bibliothèque librknnmrt.so. S'ils sont incohérents, mettez-les à jour dans la même version.

```text
# Query the rknn_server version
strings /oem/usr/bin/rknn_server | grep -i "rknn_server version"
# Display the rknn_server version as X.X.X
# rknn_server version: X.X.X

# Query the librknnmrt.so library version
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
# Display the librknnmrt library version as X.X.X
# librknnmrt version: X.X.X
```

Mettre à jour le serveur RKNN et la bibliothèque librknnmrt.so. RV1103 / RV1103B et RV1106 / RV1106B utilisent la même bibliothèque RKNN Server et librknnmrt.so.

```text
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/* /oem/usr/bin
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib

# Restart the RKNN Server:
adb shell
chmod +x /oem/usr/bin/rknn_server
nohup /oem/usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

#### 1.2.2.4 VUE DE LOGES DE SERVEURS DE RKNN DÉTAILLÉES {#1224-view-detailed-rknn-server-logs}

##### 1.2.2.4.1 Système Android {#12241-android-system}

Entrez le terminal de l'appareil et définissez le niveau de journal :

```text
adb shell
su
setenforce 0
setprop persist.vendor.rknn.server.log.level 5
```

Tuer le processus de service actuel du serveur RKNN :

```text
kill -9 `pgrep rknn_server`
```

Si le serveur RKNN ne redémarre pas automatiquement, les utilisateurs peuvent le démarrer manuellement et afficher les journaux détaillés:

```text
nohup /vendor/bin/rknn_server >/dev/null&
logcat
```

##### 1.2.2.4.2 Système Linux {#12242-linux-system}

Entrez le terminal de l'appareil et définissez le niveau de journal :

```text
adb shell
export RKNN_SERVER_LOGLEVEL=5
```

Redémarrer le serveur RKNN pour afficher les journaux détaillés :

Pour la plateforme RK356X / RK3576 / RK3588 / RV1126B, exécutez la commande suivante:

```text
nohup /usr/bin/rknn_server >/dev/null&
```

Pour la plateforme RV1103 / RV1103B / RV1106 / RV1106B, exécutez les commandes suivantes:

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

### 1.2.3 Vérification de l'environnement {#123-environment-verification}

Une fois l'environnement mis en place, il est recommandé de vérifier que tous les composants sont prêts comme suit:

**1. Vérifier l'installation de RKNN-Toolkit2**

```text
# Enter Python interactive mode and import the RKNN class
python
>>> from rknn.api import RKNN
# No error means the installation succeeded
```

**2. Vérifier la connexion de l'appareil**

```text
# Query adb-connected devices on the PC
adb devices
# The connection is normal if device IDs are listed
```

Note : La version ARM64 de Toolkit2 ne supporte pas adb ; la fonction de débogage est utilisée localement sur le tableau seulement, donc cette étape n'a pas besoin d'être vérifiée.

**3. Vérifier l'environnement embarqué**

Vérifiez si la version du pilote NPU, l'état du processus RKNN Server et la bibliothèque Runtime sont prêts. Pour les méthodes de vérification, d'installation et de mise à jour, voir 1.2.2 Préparation de l'environnement NPU côté appareil.

**4. Les versions des composants de requête**

Lors du dépannage, vous pouvez interroger les informations de chaque version de chaque composant comme suit:

```text
# Query the RKNN-Toolkit2 version
pip list | grep rknn-toolkit2

# Query the on-board rknn_server version (paths subject to 1.2.2)
strings /usr/bin/rknn_server | grep -i "rknn_server version"

# Query the on-board Runtime library version (RK356X / RK3576 / RK3588 / RV1126B platforms, path subject to 1.2.2)
strings /usr/lib64/librknnrt.so | grep -i "librknnrt version"

# Query the on-board Runtime library version (RV1103 / RV1103B / RV1106 / RV1106B platforms)
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
```

Note : Le fichier modèle RKNN enregistre la version Toolkit2 utilisée lors de la conversion. Lorsque vous dépannez des problèmes de fonctionnement à bord, comparez la version de conversion du modèle avec la version de bibliothèque à bord pour vérifier si elle est cohérente.

{% endraw %}
