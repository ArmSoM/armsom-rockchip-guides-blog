---
title: 'Rockchip RKNN SDK V2.3.2: Guide utilisateur complet pour la conversion, le déploiement, la quantification et le débogage'
description: 'Référence complète de la plate-forme RKNN SDK V2.3.2: RKNN-Toolkit2, Runtime, C API, MatMul, opérateurs personnalisés, inférence clairsemée, quantification, précision, performances et FAQ.'
translation_key: 092-rockchip-rknn-sdk-user-guide
slug: 092-rockchip-rknn-sdk-user-guide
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
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- RKNN
- NPU
- Boîte à outils RKNN2
- RK3588
- RK3576
keywords: ArmSoM Rockchip RKNN SDK RKNN-Toolkit2 NPU quantification
excerpt: 'Référence complète de la plate-forme RKNN SDK V2.3.2: RKNN-Toolkit2, Runtime, C API, MatMul, opérateurs personnalisés, inférence clairsemée, quantification, précision, performances et FAQ.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN SDK V2.3.2: Guide utilisateur complet pour la conversion, le déploiement, la quantification et le débogage

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

C'est une référence de plateforme Rockchip, pas un test matériel ArmSoM. La source est le guide d'utilisation V2.3.2, 165 pages en chinois et 178 pages en anglais. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Les chiffres originaux chinois sont utilisés uniquement en chinois; toutes les autres versions utilisent les originaux anglais. Les exigences des SoC et des logiciels pris en charge dans la source sont conservées ci-dessous; la prise en charge d'une carte ArmSoM spécifique, SDK/BSP, pilote du noyau et combinaison RKNN Runtime n'a pas été vérifiée. Confirmez le tableau SoC, le pilote NPU, les versions SDK/Runtime et les opérateurs supportés avant le déploiement. Tous les exemples de performances, d'exactitude, de mémoire, d'adresse et de log proviennent de la source; aucun code n'a été exécuté et aucun matériel n'a été testé.

Les sources de même version ne sont pas identiques : le diagramme de flux d'analyse des performances en chinois est absent de l'anglais; le texte à inférence clairsemée en anglais ajoute une limite de canal de poids supérieure à 32; l'exemple d'évaluation de la mémoire diffère. Les typos sources, les descriptions d'API incohérentes, les valeurs manquantes et le texte de capture d'écran codé sont conservés et documentés, et non corrigés en silence. Les équations sont fournies en tant que notation modifiable aux côtés des cultures sources; ronde indique l'opération d'arrondi de la source. Voir les notes de rédaction pour des détails spécifiques à la page.

[NOTES EDITORIELS](/docs/rockchip-rknn-sdk-user-guide/EDITORIAL-NOTES.md) · [ArmSoM](https://docs.armsom.org/) · [RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

<!-- source: EN PDF p7; unit 0 -->

## 1 Introduction au RKNN {#1-introduction-to-rknn}

<!-- source: EN PDF p7; unit 1 -->

### 1\.1 Introduction à la chaîne d'outils RKNN {#11-introduction-to-rknn-toolchain}

<!-- source: EN PDF p7; unit 2 -->

#### 1\.1.1 Aperçu de l'ensemble du logiciel RKNN {#111-overview-of-the-rknn-software-stack}

<!-- source: EN PDF p7; unit 3 -->

La pile logicielle RKNN permet aux utilisateurs de déployer rapidement des modèles AI sur des puces Rockchip. Le cadre général est le suivant :

<!-- source: EN PDF p7; unit 4 -->

![Figure 1-1 Support logiciel RKNN](/docs/rockchip-rknn-sdk-user-guide/assets/en-p007-figure-01.webp)

<!-- source: EN PDF p7; unit 5 -->

Figure 1-1 Support logiciel RKNN

<!-- source: EN PDF p7; unit 6 -->

Pour utiliser RKNPU, les utilisateurs doivent d'abord lancer l'outil RKNN-Toolkit2 sur l'ordinateur, convertir le modèle formé en un modèle de format RKNN, puis l'installer sur la carte de développement en utilisant l'API ou Python RKNN C.

<!-- source: EN PDF p7; unit 7 -->

#### 1\.1.2 Introduction à la trousse d'outils RKNN2 {#112-introduction-to-rknn-toolkit2-features}

<!-- source: EN PDF p7; unit 8 -->

RKNN-Toolkit2 est une suite de développement qui permet aux utilisateurs de convertir, d'inférer et d'évaluer des modèles sur ordinateur. Le diagramme principal de la trousse d'outils RKNN2 est le suivant:

<!-- source: EN PDF p7; unit 9 -->

![Figure 1-2 Schéma logiciel RKNN-Toolkit2](/docs/rockchip-rknn-sdk-user-guide/assets/en-p007-figure-02.webp)

<!-- source: EN PDF p7; unit 10 -->

Figure 1-2 Schéma logiciel RKNN-Toolkit2

<!-- source: EN PDF p7; unit 11 -->

La boîte à outils fournit une interface Python pratique pour exécuter les fonctions suivantes:

<!-- source: EN PDF p7; unit 12 -->

1\. Conversion du modèle: Supportez la conversion de PyTorch, ONX, TensorFlow, TensorFlow Lite, Caffe, DarkNet et d'autres modèles en modèles RKNN.

<!-- source: EN PDF p8; unit 13 -->

2\. Fonctionnalité quantification: Supporter la quantification des modèles en points flottants dans les modèles en points fixes. Il prend également en charge la fonctionnalité de quantification mixte.

<!-- source: EN PDF p8; unit 14 -->

3\. Inférence du modèle : Distribuer le modèle RKNN au dispositif NPU désigné pour l'inférence et obtenir les résultats de l'inférence; ou simuler le NPU sur l'ordinateur pour exécuter le modèle RKNN et obtenir les résultats de l'inférence.

<!-- source: EN PDF p8; unit 15 -->

4\. Évaluation des performances et de la mémoire : distribue le modèle RKNN à un appareil NPU désigné pour évaluer les performances et l'utilisation de la mémoire du modèle lors de l'exécution sur le dispositif réel.

<!-- source: EN PDF p8; unit 16 -->

5\. Analyse de précision de quantification : Cette fonction donnera la distance cosinusienne et la distance euclidienne entre les résultats d'inférence de chaque couche de modèle quantisé et celui du modèle à point flottant, afin de faciliter l'analyse de la façon dont les erreurs de quantification se produisent et fournir des informations pour améliorer la précision du modèle de quantification.

<!-- source: EN PDF p8; unit 17 -->

6\. Chiffrement du modèle : chiffrer le modèle RKNN dans son ensemble en utilisant le niveau de chiffrement spécifié.

<!-- source: EN PDF p8; unit 18 -->

#### 1\.1.3 Introduction aux fonctionnalités RKNN Durée {#113-introduction-to-rknn-runtime-features}

<!-- source: EN PDF p8; unit 19 -->

RKNN Runtime est principalement responsable du chargement du modèle RKNN et de l'appel du pilote NPU pour l'inferer sur le modèle RKNN. Lorsqu'on l'infert, les données originales doivent passer par trois processus majeurs : prétraitement d'entrée, modèle de fonctionnement NPU et post-traitement de sortie. Actuellement, RKNN Runtime fournit deux flux de traitement, API générale et API à copie zéro, basés sur différents formats d'entrée et méthodes de quantification de modèles.

<!-- source: EN PDF p8; unit 20 -->

API générale : Fournit un ensemble simple et simple d'APIs d'inférence qui sont faciles à utiliser. Le processus est montré dans la figure 1-3. Normalisation des données, quantification, conversion de format de mise en page de données et déquantisation sont effectuées sur le processeur, tandis que l'inférence du modèle est exécutée sur le NPU.

<!-- source: EN PDF p8; unit 21 -->

![Figure 1-3 Flux de traitement des données de l'API générale à copie zéro : Le processus est illustré à la figure 1-4. Il optimise le flux de traitement des données de l'API générale. La normalisation des données, la quantification et l'inférence du modèle sont toutes effectuées sur le NPU, tandis que la conversion de la disposition des données et la déquantisation de la sortie du NPU sont exécutées sur le CPU ou le NPU. L'API à copie zéro a une plus grande efficacité dans le traitement du flux de données d'entrée. Il permet d'obtenir des données entre différents cœurs IP sans copie de données pour réduire la consommation de CPU et de bande passante DDR. Par exemple, les données obtenues par une caméra ou des données décodées peuvent être directement importées dans le NPU par l'API à copie zéro.](/docs/rockchip-rknn-sdk-user-guide/assets/en-p008-figure-01.webp)

<!-- source: EN PDF p8; unit 22 -->

Figure 1-3 Flux de traitement des données de l'API générale à copie zéro : Le processus est illustré à la figure 1-4. Il optimise le flux de traitement des données de l'API générale. La normalisation des données, la quantification et l'inférence du modèle sont toutes effectuées sur le NPU, tandis que la conversion de la disposition des données et la déquantisation de la sortie du NPU sont exécutées sur le CPU ou le NPU. L'API à copie zéro a une plus grande efficacité dans le traitement du flux de données d'entrée. Il permet d'obtenir des données entre différents cœurs IP sans copie de données pour réduire la consommation de CPU et de bande passante DDR. Par exemple, les données obtenues par une caméra ou des données décodées peuvent être directement importées dans le NPU par l'API à copie zéro.

<!-- source: EN PDF p9; unit 23 -->

![Figure 1-4 Flux de traitement des données de l'API à copie zéro](/docs/rockchip-rknn-sdk-user-guide/assets/en-p009-figure-02.webp)

<!-- source: EN PDF p9; unit 24 -->

Figure 1-4 Flux de traitement des données de l'API à copie zéro

<!-- source: EN PDF p9; unit 25 -->

Lorsque les données d'entrée n'ont qu'une adresse virtuelle, seule l'API générale peut être utilisée. Lorsque les données d'entrée ont une adresse physique ou des descripteurs de fichiers (fd), les deux ensembles d'API peuvent être utilisés.

<!-- source: EN PDF p9; unit 26 -->

### 1\.2 Introduction au processus de développement du RKNN {#12-introduction-to-rknn-development-process}

<!-- source: EN PDF p9; unit 27 -->

Les utilisateurs peuvent se référer au diagramme de flux pour comprendre les étapes de développement de RKNN, qui comprennent principalement la conversion des modèles, l'évaluation des modèles, le déploiement et l'exécution à bord.

<!-- source: EN PDF p9; unit 28 -->

![Figure 1-5 Diagramme de flux de développement du RKNN](/docs/rockchip-rknn-sdk-user-guide/assets/en-p009-figure-01.webp)

<!-- source: EN PDF p9; unit 29 -->

Figure 1-5 Diagramme de flux de développement du RKNN

<!-- source: EN PDF p9; unit 30 -->

#### 1\.2.1 Conversion du modèle {#121-model-conversion}

<!-- source: EN PDF p9; unit 31 -->

À cette étape, le modèle d'apprentissage profond original est converti en format RKNN pour une inférence efficace sur les plateformes RKNPU. Cette étape comprend :

<!-- source: EN PDF p9; unit 32 -->

Obtenir le modèle original : Obtenir ou former un modèle d'apprentissage profond en utilisant des cadres populaires comme ONNX, PyTorch ou TensorFlow.

<!-- source: EN PDF p9; unit 33 -->

Configuration du modèle : Remplissez les paramètres de configuration nécessaires dans RKNN-Toolkit2, tels que les valeurs moyennes, la normalisation, l'option de quantification, la plate-forme cible, etc.

<!-- source: EN PDF p9; unit 34 -->

Chargement du modèle : Importez le modèle dans RKNN-Toolkit2 en utilisant l'interface de chargement appropriée et sélectionnez la méthode de chargement correcte selon le type de modèle.

<!-- source: EN PDF p9; unit 35 -->

Construction de modèles : Construisez le modèle RKNN en utilisant l'interface rknn.build(). Les utilisateurs peuvent choisir d'effectuer une quantification pour améliorer les performances du modèle sur le matériel.

<!-- source: EN PDF p9; unit 36 -->

Modèle Export : Exportez le modèle RKNN en tant que fichier (format.rknn) en utilisant l'interface rknn.export\_rknn() pour un déploiement futur.

<!-- source: EN PDF p9; unit 37 -->

Pour plus de détails, veuillez consulter les chapitres 3.1 et 4.2.1.

<!-- source: EN PDF p10; unit 38 -->

#### 1\.2.2 Évaluation du modèle {#122-model-evaluation}

<!-- source: EN PDF p10; unit 39 -->

L'étape d'évaluation du modèle aide les utilisateurs à analyser la performance du modèle, la précision de quantification et l'utilisation de la mémoire sur le tableau. Les principales étapes de l'évaluation sont les suivantes :

<!-- source: EN PDF p10; unit 40 -->

Débogue de modèles PC-to-Board : Cette phase implique l'utilisation de Python pour connecter le PC à la plate-forme RKNPU pour l'inférence et la validation du modèle, qui couvre le prétraitement des données d'entrée et le post-traitement des résultats de sortie pour s'assurer que le modèle fonctionne correctement sur la carte.

<!-- source: EN PDF p10; unit 41 -->

Évaluation de l'exactitude : utiliser l'interface rknn.acy\_analysis() pour comparer l'analyse des erreurs de quantification entre les modèles de quantification et les modèles à point flottant.

<!-- source: EN PDF p10; unit 42 -->

Évaluation des performances : Utilisez l'interface rknn.eval\_perf() pour comprendre les performances d'inférence du modèle sur la plateforme, aidant ainsi les utilisateurs à optimiser davantage la structure du modèle et à accélérer les performances d'inférence.

<!-- source: EN PDF p10; unit 43 -->

Évaluation de la mémoire : Utilisez l'interface rknn.eval\_memory() pour comprendre l'utilisation du modèle sur la carte, aidant ainsi les utilisateurs à optimiser davantage la structure du modèle et à minimiser l'utilisation de la mémoire.

<!-- source: EN PDF p10; unit 44 -->

Pour plus de détails, voir les chapitres 3.2, 3.3, 4.2.2 et 4.2.3.

<!-- source: EN PDF p10; unit 45 -->

#### 1\.2.3 Déploiement et exécution côté commission {#123-board-side-deployment-and-execution}

<!-- source: EN PDF p10; unit 46 -->

Cette étape couvre le déploiement et l'exécution du modèle. Il comprend généralement les étapes suivantes:

<!-- source: EN PDF p10; unit 47 -->

Initialisation du modèle : Chargez le modèle RKNN dans la plate-forme RKNPU et préparez-vous au prétraitement.

<!-- source: EN PDF p10; unit 48 -->

Prétraitement du modèle : Chargez les données d'entrée dans la plate-forme RKNPU et préparez-vous à l'inférence.

<!-- source: EN PDF p10; unit 49 -->

Inférence du modèle : Effectuez l'opération d'inférence en transmettant les données d'entrée au modèle et en obtenant les résultats de l'inférence.

<!-- source: EN PDF p10; unit 50 -->

Modèle Post-traitement : Obtenez les résultats de l'inférence pour le post-traitement et passez les résultats post-traitement au côté application.

<!-- source: EN PDF p10; unit 51 -->

Version du modèle : Après avoir terminé le processus d'inférence, relâchez les ressources du modèle pour d'autres tâches afin d'utiliser le modèle RKNN.

<!-- source: EN PDF p10; unit 52 -->

Pour plus de détails, voir les chapitres 3.4 et 4.2.3.

<!-- source: EN PDF p10; unit 53 -->

Ces trois étapes constituent le processus complet de développement du RKNN, assurant la conversion réussie, le débogage, l'évaluation et le déploiement efficace des modèles d'intelligence artificielle sur le RKNPU.

<!-- source: EN PDF p10; unit 54 -->

### 1\.3 Plates-formes matérielles supportées {#13-supported-hardware-platforms}

<!-- source: EN PDF p10; unit 55 -->

Ce document s'applique aux plateformes matérielles suivantes:

<!-- source: EN PDF p10; unit 56 -->

RV1103, RV1103B, RV1106, RV1106B, RK2118, RK3562, RK3566 série, RK3568 série, RK3576, RK3588 série, RV1126B

<!-- source: EN PDF p10; unit 57 -->

Note: RK3566\_RK3568 est utilisé pour indiquer la série RK3566/RK3568 dans ce document. RK3588 est utilisé pour indiquer la série RK3588/RK3588S dans ce document.

<!-- source: EN PDF p10; unit 58 -->

### 1\.4 Glossaire {#14-glossary}

<!-- source: EN PDF p10; unit 59 -->

Modèle RKNN : C'est le fichier binaire qui tourne sur le RKNPU, avec le suffixe .rknn.

<!-- source: EN PDF p10; unit 60 -->

Inférence avec le tableau : Il se réfère à l'utilisation de l'interface API RKNN-Toolkit2 pour exécuter le modèle. En fait, le modèle fonctionne sur le NPU du tableau de développement.

<!-- source: EN PDF p10; unit 61 -->

DRM : C'est le Direct Rendering Manager, un flux principal de graphiques affichant le cadre sur linux.

<!-- source: EN PDF p11; unit 62 -->

tensor: Un tableau multidimensionnel de données.

<!-- source: EN PDF p11; unit 63 -->

fd : C'est le descripteur du fichier pour représenter le tampon.

<!-- source: EN PDF p11; unit 64 -->

NATIVE\_LAYOUT: Il se réfère à la mise en page native de NPU. En d'autres termes, il a les meilleures performances lorsque NPU traite des données avec cette mise en page mémoire.

<!-- source: EN PDF p11; unit 65 -->

i8 : Modèle RKNN quantifié qui fonctionne avec des données entières signées 8 bits.

<!-- source: EN PDF p11; unit 66 -->

Modèle fp16 : Modèle RKNN non quantifié qui fonctionne avec des données à mi-float 16 bits.

<!-- source: EN PDF p11; unit 67 -->

## 2 Aménagement de l'environnement de développement {#2-development-environment-setup}

<!-- source: EN PDF p11; unit 68 -->

RKNN-Toolkit2 prend en charge deux versions différentes, l'une est pour le x86, l'autre pour le ARM64. Les deux ont la même configuration d'installation, sauf pour ARM64 n'a pas encore pris en charge docker. En outre, ARM64 prend en charge uniquement les modèles à partir de la structure onnx et pytorch pour la conversion. Les modèles d'autres cadres ne sont pas en accord pour le moment.

<!-- source: EN PDF p11; unit 69 -->

La différence entre la version de x86 et ARM64:

<!-- source: EN PDF p11; unit 70 -->

| Cadre de développement | x86 | ARM64 |
| --- | --- | --- |
| Café | ✔ | ✗ |
| TensorFlow | ✔ | ✗ |
| TF Lite | ✔ | ✗ |
| ONNX | ✔ | ✔ |
| DarkNet | ✔ | ✗ |
| PyTorch | ✔ | ✔ |

<!-- source: EN PDF p11; unit 71 -->

La différence entre les outils :

<!-- source: EN PDF p11; unit 72 -->

| Outils dépendants | x86 | ARM64 |
| --- | --- | --- |
| adb | ✔ | ✗ |
| _serveur rknn\ | ✔ | ✗ |
| rknn durée d'exécution | ✔ | ✔ |

<!-- source: EN PDF p11; unit 73 -->

La différence lors de l'utilisation de x86 ou ARM64:

<!-- source: EN PDF p11; unit 74 -->

La principale différence est d'utiliser la fonction de débogage, comme l'analyse de précision ou l'inférence, ARM64 est installé sur ARM64 Linux, puis d'utiliser ces fonctions mentionnées ci-dessus, il suffit de s'assurer que le librknnrt.so est situé sur '/usr/lib64'. Puisque le ARM64 ne supporte pas adb, il ne fonctionne que sur le tableau actuel. Mais x86 nécessite la mise à jour et l'utilisation du serveur rknn\_ et s'assure que adb est disponible pour utiliser ces fonctions de débogage et se connecter à d'autres tableaux si nécessaire.

<!-- source: EN PDF p11; unit 75 -->

En dehors de cela, x86 et ARM64 peuvent avoir des différences de performance en ce qui concerne l'analyse de précision ou la quantification.

<!-- source: EN PDF p12; unit 76 -->

Note: Pour la préparation de l'environnement de développement RK2118, veuillez consulter "Rockchip\_RK2118\_Quick\_Start\_RKNN\_SDK\_FR".

<!-- source: EN PDF p12; unit 77 -->

### 2\.1 Installation de la trousse d'outils RKNN2 {#21-installation-of-rknn-toolkit2}

<!-- source: EN PDF p12; unit 78 -->

Ce chapitre fournit deux méthodes pour installer RKNN-Toolkit2: Docker et Pip. Les utilisateurs peuvent choisir l'une ou l'autre méthode selon leurs préférences.

<!-- source: EN PDF p12; unit 79 -->

#### 2\.1.1 Installation via Docker {#211-installation-via-docker}

<!-- source: EN PDF p12; unit 80 -->

##### 2\1.1.1 Installer Docker {#2111-install-docker}

<!-- source: EN PDF p12; unit 81 -->

Les utilisateurs qui ont déjà installé Docker peuvent sauter cette étape. Pour les utilisateurs qui n'ont pas installé Docker, veuillez suivre le manuel d'installation officiel. Lien manuel d'installation officiel Docker: https://docs.docker.com/install/linux/ docker-ce/ubuntu/.

<!-- source: EN PDF p12; unit 82 -->

Remarque : Assurez-vous d'ajouter l'utilisateur au groupe de branleurs.

<!-- source: EN PDF p12; unit 83 -->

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

<!-- source: EN PDF p12; unit 84 -->

Si cela fonctionne, les résultats sont les suivants:

<!-- source: EN PDF p12; unit 85 -->

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
```

<!-- source: EN PDF p12; unit 86 -->

##### 2\.1.1.2 Préparation de l'image {#2112-image-preparation}

<!-- source: EN PDF p12; unit 87 -->

Cette section présente deux méthodes pour préparer l'environnement d'image RKNN-Toolkit2, et les utilisateurs peuvent choisir l'une ou l'autre méthode.

<!-- source: EN PDF p12; unit 88 -->

1\. Création d'un environnement image via Dockerfile

<!-- source: EN PDF p12; unit 89 -->

Dans le dossier docker/docker\_file du projet RKNN-Toolkit2, le fichier Dockerfile pour la construction de l'environnement de développement RKNN- Toolkit2 est fourni. Les utilisateurs peuvent créer l'image en utilisant la commande suivante :

<!-- source: EN PDF p12; unit 90 -->

```text
cd docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

<!-- source: EN PDF p12; unit 91 -->

2\. Charger l'image Docker préemballée avec tous les environnements de développement

<!-- source: EN PDF p12; unit 92 -->

Téléchargez la version correspondante du fichier de projet RKNN-Toolkit2. Après la décompression, une image Docker qui a emballé tous les environnements de développement est fournie dans le dossier docker/docker\_image.

<!-- source: EN PDF p12; unit 93 -->

Lien de téléchargement du disque réseau: https://console.zbox.filez.com/l/I00fc3. Code d'extraction: rknn.

<!-- source: EN PDF p12; unit 94 -->

Exécutez la commande suivante pour charger le fichier image correspondant à la version Python :

<!-- source: EN PDF p13; unit 95 -->

```text
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

<!-- source: EN PDF p13; unit 96 -->

##### 2\.1.1.3 Interroger l'information sur l'image {#2113-querying-image-information}

<!-- source: EN PDF p13; unit 97 -->

Une fois l'image créée ou chargée avec succès, vérifiez les informations de l'image Docker :

<!-- source: EN PDF p13; unit 98 -->

```text
docker images
```

<!-- source: EN PDF p13; unit 99 -->

Les informations pertinentes de l'image RKNN-Toolkit2 seront affichées:

<!-- source: EN PDF p13; unit 100 -->

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

<!-- source: EN PDF p13; unit 101 -->

##### 2\.1.1.4 Exécution de l'image {#2114-running-the-image}

<!-- source: EN PDF p13; unit 102 -->

Exécutez la commande suivante pour exécuter l'image Docker, les utilisateurs entreront dans l'environnement bash de l'image.

<!-- source: EN PDF p13; unit 103 -->

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb rknn-toolkit2:x.x.x-cpxx /bin/bash
```

<!-- source: EN PDF p13; unit 104 -->

Les utilisateurs peuvent cartographier le code de dossier "exemples" dans l'environnement de docker en ajoutant le paramètre "-v &lt;host src folder&gt;: &lt;image dst folder&gt;".

<!-- source: EN PDF p13; unit 105 -->

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb -v /your/rknn-toolkit2-x.x.x/examples:/examples rknn-toolkit2:x.x.x-cpxx /bin/bash
```

<!-- source: EN PDF p13; unit 106 -->

##### 2\.1.1.5 Exécution de la démo {#2115-running-the-demo}

<!-- source: EN PDF p13; unit 107 -->

```text
cd examples/onnx/yolov5
python test.py
```

<!-- source: EN PDF p13; unit 108 -->

Après avoir réussi le script, les résultats doivent être les suivants:

<!-- source: EN PDF p13; unit 109 -->

```text
class score xmin, ymin, xmax, ymax
--------------------------------------------------
person 0.884 [ 208, 244, 286, 506]
person 0.868 [ 478, 236, 559, 528]
person 0.825 [ 110, 238, 230, 534]
person 0.339 [ 79, 353, 122, 516]
bus 0.705 [ 92, 128, 554, 467]
```

<!-- source: EN PDF p13; unit 110 -->

#### 2\.1.2 Installation par Pip {#212-installation-via-pip}

<!-- source: EN PDF p13; unit 111 -->

##### 2\.1.2.1 Installer l'environnement Python {#2121-install-python-environment}

<!-- source: EN PDF p13; unit 112 -->

Si l'environnement Python est déjà installé, les utilisateurs peuvent sauter cette étape.

<!-- source: EN PDF p13; unit 113 -->

```text
sudo apt-get update
sudo apt-get install python3 python3-dev python3-pip
sudo apt-get install libxslt1-dev zlib1g zlib1g-dev libglib2.0-0 libsm6 libgl1-mesa-glx libprotobuf-dev gcc
```

<!-- source: EN PDF p13; unit 114 -->

Si les utilisateurs veulent installer le RKNN-Toolkit2 dans l'environnement local (environnement virtuel non-Conda), veuillez passer à l'étape 2.1.2.4 après avoir installé Python avec succès.

<!-- source: EN PDF p14; unit 115 -->

##### 2\.1.2.2 Installer l'outil Coda {#2122-install-conda-tool}

<!-- source: EN PDF p14; unit 116 -->

S'il y a plusieurs versions de Python installées sur le système, il est recommandé d'utiliser Conde pour gérer l'environnement Python.

<!-- source: EN PDF p14; unit 117 -->

Vérifiez si Conde est installé et la version. Si elle est déjà installée, les utilisateurs peuvent sauter cette étape.

<!-- source: EN PDF p14; unit 118 -->

```text
conda -V
# Prompt conda: command not found means conda is not installed.
# Successful installation will display the version such as: conda X.X.X
# X.X.X means version number, such as 23.9.0.
```

<!-- source: EN PDF p14; unit 119 -->

Téléchargez le paquet d'installation de Conde:

<!-- source: EN PDF p14; unit 120 -->

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p14; unit 121 -->

Installer Conde :

<!-- source: EN PDF p14; unit 122 -->

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p14; unit 123 -->

Version ARM64 :

<!-- source: EN PDF p14; unit 124 -->

Téléchargez le paquet d'installation de Conde:

<!-- source: EN PDF p14; unit 125 -->

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-aarch64.sh
```

<!-- source: EN PDF p14; unit 126 -->

Installer Conde :

<!-- source: EN PDF p14; unit 127 -->

```text
chmod 777 Miniforge3-Linux-aarch64.sh
bash Miniforge3-Linux-aarch64.sh
```

<!-- source: EN PDF p14; unit 128 -->

##### 2\.1.2.3 Créer un environnement de conda RKNN-Toolkit2 {#2123-create-rknn-toolkit2-conda-environment}

<!-- source: EN PDF p14; unit 129 -->

Entrez l'environnement de base de Coda :

<!-- source: EN PDF p14; unit 130 -->

```text
source ~/miniforge3/bin/activate # Miniforge install directory path
# (base) xxx@xxx-pc:~$
```

<!-- source: EN PDF p14; unit 131 -->

Créer un environnement Coda nommé "RKNN-Toolkit2" avec la version Python 3.8 (version de recommandation):

<!-- source: EN PDF p14; unit 132 -->

```text
conda create -n RKNN-Toolkit2 python=3.8
```

<!-- source: EN PDF p14; unit 133 -->

Entrez l'environnement 'RKNN-Toolkit2' Conde:

<!-- source: EN PDF p14; unit 134 -->

```text
conda activate RKNN-Toolkit2
# (RKNN-Toolkit2) xxx@xxx-pc:~$
```

<!-- source: EN PDF p15; unit 135 -->

##### 2\1.2.4 Installer la trousse d'outils RKNN2 {#2124-install-rknn-toolkit2}

<!-- source: EN PDF p15; unit 136 -->

Après avoir activé l'environnement de Conda 'RKNN-Toolkit2', vous pouvez installer RKNN-Toolkit2 en utilisant la source pip ou un paquet de roues local:

<!-- source: EN PDF p15; unit 137 -->

Installer via la source pip

<!-- source: EN PDF p15; unit 138 -->

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

<!-- source: EN PDF p15; unit 139 -->

Installer via un paquet de roues local

<!-- source: EN PDF p15; unit 140 -->

```text
# Please choose the appropriate requirements file based on the Python version and processor architecture:
# where cpxx is the Python version
pip install -r /rknn-toolkit2/packages/x86_64/requirements_cpxx.txt
# pip install -r /rknn-toolkit2/packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# Please choose the appropriate wheel package file based on the Python version and processor architecture:
# where x.x.x is the RKNN-Toolkit2 version number, cpxx is the Python version
pip install /rknn-toolkit2/packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install /rknn-toolkit2/packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

<!-- source: EN PDF p15; unit 141 -->

Si aucune erreur ne se produit après l'exécution de la commande suivante, l'installation est réussie.

<!-- source: EN PDF p15; unit 142 -->

```text
$ python
>>> from rknn.api import RKNN
```

<!-- source: EN PDF p15; unit 143 -->

### 2\.2 Configuration de l'environnement du périphérique NPU {#22-npu-device-environment-setup}

<!-- source: EN PDF p15; unit 144 -->

#### 2\.2.1 Confirmation de la version du pilote NPU {#221-npu-driver-version-confirmation}

<!-- source: EN PDF p15; unit 145 -->

Commandes de requête & #160;:

<!-- source: EN PDF p15; unit 146 -->

```text
dmesg | grep -i rknpu
# or
cat /sys/kernel/debug/rknpu/version
# or
cat /sys/kernel/debug/rknpu/driver_version
# or
cat /proc/debug/rknpu/driver_version
```

<!-- source: EN PDF p15; unit 147 -->

Résultats de la demande de renseignements :

<!-- source: EN PDF p15; unit 148 -->

```text
RKNPU driver: vX.X.X
```

<!-- source: EN PDF p15; unit 149 -->

X.X.X signifie le numéro de version tel que 0.9.2.

<!-- source: EN PDF p16; unit 150 -->

Le firmware de Rockchip est livré avec le pilote RKNPU préinstallé. Si les commandes ci-dessus ne peuvent pas interroger la version du pilote NPU, il se peut que le firmware tiers n'ait pas installé le pilote RKNPU. Ouvrez le fichier de configuration du noyau avec l'option "CONFIG\_ROCKCHIP\_RKNPU=y", recompilez le pilote du noyau et clignez-le. Il est recommandé que la version du pilote RKNPU soit &gt;=0.9.2.

<!-- source: EN PDF p16; unit 151 -->

#### 2\.2.2 Confirmation de l'environnement de connexion des périphériques NPU {#222-npu-device-connection-environment-confirmation}

<!-- source: EN PDF p16; unit 152 -->

La fonction de débogage PC-à-bord de RKNN-Toolkit2 nécessite le serveur RKNN du côté du développement. C'est un service proxy de fond qui fonctionne sur l'appareil, responsable de la réception des commandes et des données transmises depuis l'ordinateur via USB, de l'exécution des interfaces correspondantes, et de la restitution des résultats à l'ordinateur. Il faut donc confirmer si l'appareil a démarré le serveur RKNN.

<!-- source: EN PDF p16; unit 153 -->

Remarque : ARM64 n'a pas besoin d'utiliser le serveur RKNN pour déboger, en sautant cette étape si vous utilisiez ARM64 pour la boîte à outils RKNN2.

<!-- source: EN PDF p16; unit 154 -->

Vérifiez s'il y a un processus RKNN Server qui fonctionne sur le tableau de développement.

<!-- source: EN PDF p16; unit 155 -->

```text
adb shell
ps | grep rknn_server
```

<!-- source: EN PDF p16; unit 156 -->

Résultats de la demande de renseignements :

<!-- source: EN PDF p16; unit 157 -->

```text
702 root 1192 S grep rknn_server
```

<!-- source: EN PDF p16; unit 158 -->

Si l'identifiant de processus RKNN Server est interrogé, cela signifie que RKNN Server démarre normalement. Si l'identifiant de processus RKNN Server n'est pas interrogé, exécutez la commande suivante pour démarrer manuellement le serveur RKNN Server et ensuite la requête.

<!-- source: EN PDF p16; unit 159 -->

Démarrer manuellement le serveur RKNN sur Android :

<!-- source: EN PDF p16; unit 160 -->

```text
su
setenforce 0
nohup /vendor/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p16; unit 161 -->

RK356X/RK3576/RK3588/RV1126B Système Linux pour démarrer manuellement le serveur RKNN :

<!-- source: EN PDF p16; unit 162 -->

```text
nohup /usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p16; unit 163 -->

RV1103/RV1103B/RV1106/RV1106B Système Linux pour démarrer manuellement le serveur RKNN :

<!-- source: EN PDF p16; unit 164 -->

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p16; unit 165 -->

En général, les firmwares de Rockchip intègrent le serveur RKNN qui démarre automatiquement pendant le démarrage. S'il n'y a pas de démarrage automatique ou aucun fichier pertinent pour le démarrage manuel, veuillez installer ou mettre à jour manuellement le serveur RKNN.

<!-- source: EN PDF p16; unit 166 -->

#### 2\.2.3 Installation et mise à jour du serveur RKNN {#223-rknn-server-installation-and-update}

<!-- source: EN PDF p16; unit 167 -->

Si le serveur RKNN n'est pas installé sur le tableau de développement, la bibliothèque Runtime est manquante ou il y a un décalage de version entre le serveur RKNN et la bibliothèque Runtime, les utilisateurs devront les réinstaller ou les mettre à jour. Voici deux concepts fondamentaux :

<!-- source: EN PDF p17; unit 168 -->

1\. RKNN Server: Un service proxy de fond qui fonctionne sur le tableau de développement. Il reçoit les données transmises par l'ordinateur via USB, exécute l'interface correspondante du tableau Runtime, et retourne les résultats au PC.

<!-- source: EN PDF p17; unit 169 -->

2\. Bibliothèque RKNPU2 Durée

<!-- source: EN PDF p17; unit 170 -->

librknnrt.so: La bibliothèque Runtime pour les cartes de développement RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B.

<!-- source: EN PDF p17; unit 171 -->

librknnmrt.so: La bibliothèque Runtime pour les cartes de développement RV1103/RV1103B/RV1106/RV1106B.

<!-- source: EN PDF p17; unit 172 -->

Si RKNN Server n'est pas installé sur le tableau, la bibliothèque Runtime n'existe pas ou les versions de RKNN Server et de la bibliothèque Runtime sont incohérentes, vous devez réinstaller ou mettre à jour.

<!-- source: EN PDF p17; unit 173 -->

Remarque :

<!-- source: EN PDF p17; unit 174 -->

1\. Si les utilisateurs utilisent un modèle RKNN avec des dimensions d'entrée dynamiques, les versions de la bibliothèque RKNN Server et RKNPU2 Runtime doivent être &gt;= 1.5.0.

<!-- source: EN PDF p17; unit 175 -->

2\. Si vous utilisez un modèle plus grand que 2 GB, vous devez utiliser la version rknn\_server &gt;=2.0.0b0.

<!-- source: EN PDF p17; unit 176 -->

3\. Sur les petites plateformes de mémoire telles que RV1103, RV1106, RV1103B et RV1106B, nous vous recommandons de vous rknn\_server version &gt;=2.1.0.

<!-- source: EN PDF p17; unit 177 -->

4\. Il est important d'assurer la cohérence entre les versions de RKNN Server, Runtime et RKNN- Toolkit2. Il est recommandé d'installer les dernières versions de tous les composants.

<!-- source: EN PDF p17; unit 178 -->

5\. Le service rknn\_server sur RK2118 n'est pas utilisé pour le débogage de carte avec RKNN-Toolkit2. Il facilite plutôt le service de communication entre le DSP et le MCU.

<!-- source: EN PDF p17; unit 179 -->

6\. La version ARM64 n'exige pas le serveur RKNN. Ainsi, il n'a pas besoin de mettre à jour et utiliser le serveur RKNN. Mais la fonction de débogage dépend de la bibliothèque RKNPU Runtime et s'assure qu'il est la dernière vérification sur le tableau.

<!-- source: EN PDF p17; unit 180 -->

##### 2\.2.3.1 Plateforme RK356X/RK3576/RK3588/RV1126B {#2231-rk356xrk3576rk3588rv1126b-platform}

<!-- source: EN PDF p17; unit 181 -->

1\. Système Android

<!-- source: EN PDF p17; unit 182 -->

Vérifiez les versions du serveur RKNN et du librknnrt.so. Si les numéros de version sont incohérents, mettez-les à jour dans la même version.

<!-- source: EN PDF p17; unit 183 -->

```text
# Query rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"
# Display rknn_server version is X.X.X, such as 1.6.0
# rknn_server version: X.X.X
# Query the librknnrt.so library version

# 64-bit system
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"
# 32-bit system
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt library version is X.X.X, such as 1.6.0
# librknnrt version: X.X.X
```

<!-- source: EN PDF p17; unit 184 -->

Mettre à jour le serveur RKNN et librknnrt.so.

<!-- source: EN PDF p17; unit 185 -->

```text
adb root
adb remount
```

<!-- source: EN PDF p17; unit 186 -->

Système 64 bits:

<!-- source: EN PDF p18; unit 187 -->

```text
adb push runtime/Android/rknn_server/arm64/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64
```

<!-- source: EN PDF p18; unit 188 -->

Système 32 bits:

<!-- source: EN PDF p18; unit 189 -->

```text
adb push runtime/Android/rknn_server/arm/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib
```

<!-- source: EN PDF p18; unit 190 -->

Redémarrer le serveur RKNN :

<!-- source: EN PDF p18; unit 191 -->

```text
adb shell
su
chmod +x /vendor/bin/rknn_server
nohup /vendor/bin/rknn_server >/dev/null&
sync
reboot
```

<!-- source: EN PDF p18; unit 192 -->

2\. Système Linux

<!-- source: EN PDF p18; unit 193 -->

Vérifiez les versions de RKNN Server et de librknnrt.so. Si les numéros de version sont incohérents, mettez-les à jour dans la même version.

<!-- source: EN PDF p18; unit 194 -->

```text
# Check rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"
# Display rknn_server version is X.X.X, such as 1.6.0
# rknn_server version: X.X.X

# Query the librknnrt.so version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt version is X.X.X, such as 1.6.0
# librknnrt version: X.X.X
```

<!-- source: EN PDF p18; unit 195 -->

Mettre à jour le serveur RKNN et librknnrt.so.

<!-- source: EN PDF p18; unit 196 -->

Système 64 bits:

<!-- source: EN PDF p18; unit 197 -->

```text
adb push runtime/Linux/rknn_server/aarch64/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/aarch64/librknnrt.so /usr/lib64
```

<!-- source: EN PDF p18; unit 198 -->

Système 32 bits:

<!-- source: EN PDF p18; unit 199 -->

```text
adb push runtime/Linux/rknn_server/armhf/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/armhf/librknnrt.so /usr/lib
```

<!-- source: EN PDF p18; unit 200 -->

Redémarrer le serveur RKNN :

<!-- source: EN PDF p18; unit 201 -->

```text
adb shell
chmod +x /usr/bin/rknn_server
nohup /usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

<!-- source: EN PDF p19; unit 202 -->

##### 2\2.3.2 Plateforme RV1103/RV1103B/RV1106/RV1106B {#2232-rv1103rv1103brv1106rv1106b-platform}

<!-- source: EN PDF p19; unit 203 -->

Vérifiez les versions du serveur rknn\_ et du librknnmrt.so. Si les numéros de version sont incohérents, mettez-les à jour dans la même version.

<!-- source: EN PDF p19; unit 204 -->

```text
# Query rknn_server version
strings /oem/usr/bin/rknn_server | grep -i "rknn_server version"
# Display rknn_server version is X.X.X, such as 1.6.0
# rknn_server version: X.X.X

# Query the librknnrt.so version
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
# Display the librknnrt version is X.X.X, such as 1.6.0
# librknnmrt version: X.X.X
```

<!-- source: EN PDF p19; unit 205 -->

Mettre à jour le serveur RKNN et librknnmrt.so. RV1103, RV1103B, RV1106 et RV1106B utilisent les mêmes serveurs RKNN et librknnmrt.so.

<!-- source: EN PDF p19; unit 206 -->

```text
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/* /oem/usr/bin
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib
```

<!-- source: EN PDF p19; unit 207 -->

Redémarrer le serveur RKNN :

<!-- source: EN PDF p19; unit 208 -->

```text
adb shell
chmod +x /oem/usr/bin/rknn_server
nohup /oem/usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

<!-- source: EN PDF p19; unit 209 -->

#### 2\.2.4 Afficher les journaux de serveurs RKNN détaillés {#224-view-detailed-rknn-server-logs}

<!-- source: EN PDF p19; unit 210 -->

##### Système Android {#2241-android-system}

<!-- source: EN PDF p19; unit 211 -->

Entrez le terminal de l'appareil et définissez le niveau de journal :

<!-- source: EN PDF p19; unit 212 -->

```text
adb shell
su
setenforce 0
setprop persist.vendor.rknn.server.log.level 5
```

<!-- source: EN PDF p19; unit 213 -->

Tuer le processus de service actuel du serveur RKNN :

<!-- source: EN PDF p19; unit 214 -->

```text
kill -9 `pgrep rknn_server`
```

<!-- source: EN PDF p19; unit 215 -->

Si le serveur RKNN ne redémarre pas automatiquement, les utilisateurs peuvent le démarrer manuellement et afficher les journaux détaillés:

<!-- source: EN PDF p19; unit 216 -->

```text
nohup /vendor/bin/rknn_server >/dev/null&
logcat
```

<!-- source: EN PDF p20; unit 217 -->

##### 2\.2.4.2 Système Linux {#2242-linux-system}

<!-- source: EN PDF p20; unit 218 -->

Entrez le terminal de l'appareil et définissez le niveau de journal :

<!-- source: EN PDF p20; unit 219 -->

```text
adb shell
export RKNN_SERVER_LOGLEVEL=5
```

<!-- source: EN PDF p20; unit 220 -->

Redémarrer le serveur RKNN pour afficher les journaux détaillés :

<!-- source: EN PDF p20; unit 221 -->

Pour la plateforme RK356X / RK3576 / RK3588 / RV1126B, exécutez la commande suivante:

<!-- source: EN PDF p20; unit 222 -->

```text
nohup /usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p20; unit 223 -->

Pour la plateforme RV1103 / RV1103B / RV1106 / RV1106B, exécutez les commandes suivantes:

<!-- source: EN PDF p20; unit 224 -->

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p20; unit 225 -->

## 3 Guide d'instructions de base RKNN {#3-rknn-basic-instruction-guide}

<!-- source: EN PDF p20; unit 226 -->

### 3\.1 Conversion du modèle {#31-model-conversion}

<!-- source: EN PDF p20; unit 227 -->

RKNN-Toolkit2 fournit de nombreuses fonctions, y compris la conversion de modèles, l'analyse des performances, le déploiement et le débogage, etc. Cette section sera axée sur la fonction de conversion du modèle RKNN-Toolkit2. La conversion de modèles est l'une des fonctions principales de RKNN-Toolkit2, qui permet aux utilisateurs de convertir différents modèles d'apprentissage profond de différents cadres en format RKNN fonctionnant sur RKNPU. Les utilisateurs peuvent se référer au diagramme de flux de conversion du modèle pour aider à comprendre comment effectuer la conversion du modèle.

<!-- source: EN PDF p21; unit 228 -->

![Figure 3-1 Le diagramme de conversion du modèle](/docs/rockchip-rknn-sdk-user-guide/assets/en-p021-figure-01.webp)

<!-- source: EN PDF p21; unit 229 -->

Figure 3-1 Le diagramme de conversion du modèle

<!-- source: EN PDF p21; unit 230 -->

Actuellement, RKNN-Toolkit2 prend en charge la conversion de modèles pour plusieurs cadres d'apprentissage profond populaires, notamment:

<!-- source: EN PDF p21; unit 231 -->

Caffe (version recommandée est 1.0)

<!-- source: EN PDF p21; unit 232 -->

TensorFlow (version recommandée : 1.12.0~ 2.8.0)

<!-- source: EN PDF p21; unit 233 -->

TensorFlow Lite (version recommandée est Schema version = 3)

<!-- source: EN PDF p21; unit 234 -->

ONNEX (version recommandée est 1.7.0 ~ 1.10.0)

<!-- source: EN PDF p21; unit 235 -->

PyTorch (version recommandée est 1.6.0~1.13.1)

<!-- source: EN PDF p21; unit 236 -->

Darknet (version recommandée est l'ID de Commit = 810d7f7)

<!-- source: EN PDF p21; unit 237 -->

Les utilisateurs peuvent utiliser le cadre ci-dessus pour former ou obtenir des modèles pré-formés et les convertir en format RKNN pour un déploiement et une inférence plus efficaces sur la plateforme RKNPU.

<!-- source: EN PDF p21; unit 238 -->

#### 3\.1.1 RKNN Initialisation et libération de l'objet {#311-rknn-initialization-and-release-of-object}

<!-- source: EN PDF p21; unit 239 -->

Dans cette partie, les utilisateurs doivent initialiser l'objet RKNN en premier. C'est la première étape de tout le workflow.

<!-- source: EN PDF p21; unit 240 -->

Initialiser l'objet RKNN :

<!-- source: EN PDF p21; unit 241 -->

Utiliser le constructeur RKNN() pour initialiser l'objet RKNN. Les utilisateurs peuvent passer dans les paramètres verbose et verbose\_file.

<!-- source: EN PDF p22; unit 242 -->

verbose détermine s'il faut afficher des informations détaillées sur le journal à l'écran.

<!-- source: EN PDF p22; unit 243 -->

Si le paramètre verbose\_file est défini et que verbose est défini à True, les informations du journal seront également écrites dans le fichier spécifié.

<!-- source: EN PDF p22; unit 244 -->

Exemple de code :

<!-- source: EN PDF p22; unit 245 -->

```text
rknn = RKNN(verbose=True, verbose_file='./mobilenet_build.log')
```

<!-- source: EN PDF p22; unit 246 -->

Lorsque toutes les opérations liées à RKNN sont terminées, l'utilisateur doit libérer des ressources. C'est la dernière étape de tout le workflow:

<!-- source: EN PDF p22; unit 247 -->

Ressources de publication :

<!-- source: EN PDF p22; unit 248 -->

Utiliser release() pour libérer l'objet rknn.

<!-- source: EN PDF p22; unit 249 -->

Exemple de code :

<!-- source: EN PDF p22; unit 250 -->

```text
rknn.release()
```

<!-- source: EN PDF p22; unit 251 -->

#### 3\.1.2 Explication de configuration de la configuration de configuration {#312-config-configuration-explanation}

<!-- source: EN PDF p22; unit 252 -->

Avant la conversion du modèle, les utilisateurs doivent définir certaines configurations pour assurer la justesse et la performance de la conversion du modèle. Les paramètres de configuration peuvent être définis par l'interface rknn.config(), y compris la valeur moyenne d'entrée, la valeur normalisée, la quantification, etc. Voici quelques paramètres de configuration couramment utilisés :

<!-- source: EN PDF p22; unit 253 -->

Les valeurs moyennes et normalisées de l'entrée sont utilisées pour définir les valeurs moyennes et normalisées. Ces valeurs sont utilisées dans le processus de quantification, et les images n'ont plus besoin d'être moyennes et normalisées pendant l'interface API C en raison de la réduction du temps de déploiement.

<!-- source: EN PDF p22; unit 254 -->

Quant\_img\_RGB2GR est utilisé pour contrôler si la conversion RGB en BGR doit être effectuée en premier lors du chargement d'une image de quantification pendant la quantification. La valeur par défaut est fausse. Cette configuration prend effet lors de la correction de quantification et ne prendra pas effet pendant l'étape d'inférence du modèle. Elle doit être traitée par les utilisateurs dans le traitement pré-input. Veuillez consulter le chapitre 10.3 pour des précautions détaillées. Note : Remarque : Lorsque quant\_img\_RGB2BGR= Vrai, la séquence d'inférence du modèle est d'effectuer la conversion RGB2BGR d'abord puis effectuer les opérations moyennes\_valueset std\_values plus tard.

<!-- source: EN PDF p22; unit 255 -->

cible\_platform est utilisé pour spécifier la plate-forme cible du modèle RKNN, prenant en charge RV1103, RV1103B, RV1106, RV1106B, RV1126B, RK2118, RK3562, RK3566, RK3568, RK3576 et RK3588 pour le moment.

<!-- source: EN PDF p22; unit 256 -->

Quantized\_algorithm est utilisé pour spécifier l'algorithme de quantification utilisé pour calculer les paramètres quantifiés de chaque couche. Vous pouvez choisir normal, mmse ou kl\_diversence. L'algorithme par défaut est normal. Pour une description détaillée, voir les chapitres 3.1.7, 6.1 et 6.2.

<!-- source: EN PDF p22; unit 257 -->

quantized\_method prend en charge la couche ou le canal, utilisé pour déterminer si les poids de chaque paramètre de partage de calque. La valeur par défaut est canal. Pour plus de détails, voir les chapitres 3.1.7, 6.1 et 6.2.

<!-- source: EN PDF p22; unit 258 -->

optimisation\_level est utilisé pour modifier le niveau d'optimisation du modèle, vous pouvez désactiver une partie ou la totalité des règles d'optimisation utilisées dans le processus de conversion du modèle. La valeur par défaut de ce paramètre est 3, qui active toutes les options d'optimisation. Lorsque la valeur est 2 ou 1, certaines options d'optimisation qui peuvent affecter la précision de certains modèles sont désactivées. Lorsque la valeur est 0, toutes les options d'optimisation sont désactivées.

<!-- source: EN PDF p22; unit 259 -->

Quantized\_dtype est utilisé pour spécifier le type de quantification. Actuellement, INT8 pour la quantisation asymétrique linéaire est supporté, et la valeur par défaut est 'asymétrique\_quantized-8'.

<!-- source: EN PDF p23; unit 260 -->

custom\_string est utilisé pour ajouter des informations de chaîne personnalisées au modèle RKNN, comme les informations de version de la propre itération du modèle, etc. Cette information peut être obtenue en interrogeant RKNN\_QUERY\_CUSTOM\_STRING qui facilite le traitement spécial selon différents modèles RKNN pendant le déploiement. La valeur par défaut est None.

<!-- source: EN PDF p23; unit 261 -->

dynamitage\_input prend en charge l'entrée dynamique et simule la fonction d'entrée dynamique selon plusieurs ensembles de formes d'entrée spécifiées par les utilisateurs. La valeur par défaut est None. Voir le chapitre 5.4 pour plus de détails.

<!-- source: EN PDF p23; unit 262 -->

Pour plus de spécifications de rknn.config(), veuillez consulter le manuel de l'API. Seuls quelques paramètres communs sont listés ci-dessus.

<!-- source: EN PDF p23; unit 263 -->

Exemple de code :

<!-- source: EN PDF p23; unit 264 -->

```text
rknn.config(
    mean_values=[[103.94, 116.78, 123.68]],
    std_values=[[58.82, 58.82, 58.82]],
    quant_img_RGB2BGR=False,
    target_platform='rk3566')
```

<!-- source: EN PDF p23; unit 265 -->

#### 3\.1.3 Introduction à l'interface du chargement du modèle {#313-introduction-to-interface-of-model-loading}

<!-- source: EN PDF p23; unit 266 -->

Selon différents types de modèles, les utilisateurs doivent utiliser l'interface de chargement correspondante pour charger des fichiers de modèles. RKNN-Toolkit2 fournit différentes interfaces de chargement, notamment Caffe, TensorFlow, TensorFlow Lite, ONNX, PyTorch, etc. Voici une brève introduction à divers types d'interfaces de chargement de modèles :

<!-- source: EN PDF p23; unit 267 -->

Chargement en Caffe:

<!-- source: EN PDF p23; unit 268 -->

Utiliser rknn.load\_caffe() pour charger le modèle Caffe.

<!-- source: EN PDF p23; unit 269 -->

Besoin de fournir le chemin du fichier modèle (.prototxt suffix) et le chemin du fichier de poids (.caffemodel suffix).

<!-- source: EN PDF p23; unit 270 -->

Si le modèle a plusieurs couches d'entrée, vous pouvez spécifier l'ordre des noms de couches d'entrée.

<!-- source: EN PDF p23; unit 271 -->

Exemple de code :

<!-- source: EN PDF p23; unit 272 -->

```text
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt', blobs='./mobilenet_v2.caffemodel')
```

<!-- source: EN PDF p23; unit 273 -->

Chargement en tension:

<!-- source: EN PDF p23; unit 274 -->

Utiliser rknn.load\_tensorflow() pour charger le modèle TensorFlow.

<!-- source: EN PDF p23; unit 275 -->

Besoin de fournir le chemin de fichier de modèle TensorFlow (.pb suffixe), nom de noeud d'entrée, forme de nœud d'entrée et nom de noeud de sortie.

<!-- source: EN PDF p23; unit 276 -->

Exemple de code :

<!-- source: EN PDF p23; unit 277 -->

```text
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
              inputs=['Preprocessor/sub'],
              outputs=['concat', 'concat_1'],
              input_size_list=[[1, 300, 300, 3]])
```

<!-- source: EN PDF p23; unit 278 -->

Chargement de la tensiture Lite:

<!-- source: EN PDF p23; unit 279 -->

Utiliserrknn.load\_tflite() pour charger le modèle TensorFlow Lite.

<!-- source: EN PDF p23; unit 280 -->

Nécessité de fournir le chemin du fichier modèle TensorFlow (.tflite suffixe).

<!-- source: EN PDF p23; unit 281 -->

Exemple de code :

<!-- source: EN PDF p24; unit 282 -->

```text
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source: EN PDF p24; unit 283 -->

Chargement ONNX:

<!-- source: EN PDF p24; unit 284 -->

Utiliserrknn.load\_onnx() pour charger le modèle ONNX.

<!-- source: EN PDF p24; unit 285 -->

Nécessité de fournir le chemin du fichier modèle ONNX (.onnx suffixe).

<!-- source: EN PDF p24; unit 286 -->

Exemple de code :

<!-- source: EN PDF p24; unit 287 -->

```text
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source: EN PDF p24; unit 288 -->

Chargement de DarkNet & #160;:

<!-- source: EN PDF p24; unit 289 -->

Utiliserrknn.load\_darknet() pour charger le modèle DarkNet.

<!-- source: EN PDF p24; unit 290 -->

Nécessité de fournir le chemin vers le fichier modèle DarkNet (.cfg suffix) et le fichier poids (.weights suffix).

<!-- source: EN PDF p24; unit 291 -->

Exemple de code :

<!-- source: EN PDF p24; unit 292 -->

```text
ret = rknn.load_darknet(model='./yolov3-tiny.cfg', weight='./yolov3.weights')
```

<!-- source: EN PDF p24; unit 293 -->

Chargement PyTorch:

<!-- source: EN PDF p24; unit 294 -->

Utiliserrknn.load\_pytorch() pour charger le modèle PyTorch.

<!-- source: EN PDF p24; unit 295 -->

Nécessité de fournir le chemin vers le fichier modèle PyTorch (suffixe.pt), et le modèle doit être au format torchscript.

<!-- source: EN PDF p24; unit 296 -->

Exemple de code :

<!-- source: EN PDF p24; unit 297 -->

```text
ret = rknn.load_pytorch(model='./resnet18.pt', input_size_list=[[1, 3, 224, 224]])
```

<!-- source: EN PDF p24; unit 298 -->

Les utilisateurs peuvent sélectionner les interfaces appropriées à charger selon différents types de modèles pour s'assurer que le modèle peut être converti.

<!-- source: EN PDF p24; unit 299 -->

#### 3\.1.4 Modèle de construction RKNN {#314-construct-rknn-model}

<!-- source: EN PDF p24; unit 300 -->

Après que l'utilisateur ait chargé le modèle original, le suivant est de construire le modèle RKNN à travers l'interface rknn.build(). Lors de la construction d'un modèle, les utilisateurs peuvent choisir s'ils doivent effectuer une quantification, ce qui aide à réduire la taille du modèle et à améliorer les performances sur RKNPU. Les paramètres d'interface rknn.build() sont les suivants:

<!-- source: EN PDF p24; unit 301 -->

do\_quantization contrôle s'il faut quantifier le modèle, et il est recommandé de le définir à True.

<!-- source: EN PDF p24; unit 302 -->

Les données sont utilisées pour fournir l'ensemble de données utilisé pour l'étalonnage quantitatif. Le format de l'ensemble de données est un fichier texte.

<!-- source: EN PDF p24; unit 303 -->

Exemple de dataset.txt :

<!-- source: EN PDF p24; unit 304 -->

```text
./imgs/ILSVRC2012_val_00000665.JPEG
./imgs/ILSVRC2012_val_00001123.JPEG
./imgs/ILSVRC2012_val_00001129.JPEG
./imgs/ILSVRC2012_val_00001284.JPEG
./imgs/ILSVRC2012_val_00003026.JPEG
./imgs/ILSVRC2012_val_00005276.JPEG
```

<!-- source: EN PDF p24; unit 305 -->

Exemple de code

<!-- source: EN PDF p24; unit 306 -->

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

<!-- source: EN PDF p25; unit 307 -->

#### 3\.1.5 Modèle RKNN d'exportation {#315-export-rknn-model}

<!-- source: EN PDF p25; unit 308 -->

Après avoir construit le modèle RKNN à travers l'interface rknn.build(), le modèle RKNN peut être enregistré en tant que fichier (.rknn suffix) à travers l'interface rknn.export\_rknn() pour le déploiement. Les paramètres d'interface de rknn.export\_rknn() sont les suivants:

<!-- source: EN PDF p25; unit 309 -->

export\_pathCeci est le chemin vers le fichier modèle exporté.

<!-- source: EN PDF p25; unit 310 -->

cpp\_gen\_cfgcan génère en option des exemples de déploiement C++.

<!-- source: EN PDF p25; unit 311 -->

Exemple de code

<!-- source: EN PDF p25; unit 312 -->

```text
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

<!-- source: EN PDF p25; unit 313 -->

Ces opérations et interfaces couvrent les étapes de conversion du modèle RKNN-Toolkit2. Selon différentes exigences et différents scénarios d'application, les utilisateurs peuvent choisir différentes options de configuration et algorithmes de quantification pour des paramètres personnalisés afin de faciliter le déploiement ultérieur.

<!-- source: EN PDF p25; unit 314 -->

#### 3\.1.6 Outil de conversion de modèles: RKNN\_Convert {#316-model-conversion-tool-rknn_convert}

<!-- source: EN PDF p25; unit 315 -->

RKNN\_CONVERT est un outil de conversion de modèles fourni par RKNN-Toolkit2. En encapsulant l'interface API ci-dessus, les utilisateurs n'ont besoin que de modifier le fichier de configuration yml correspondant au modèle pour convertir le modèle par des instructions. Voici une commande exemple de la façon d'utiliser l'outil rknn\_convert et les paramètres de commande supportés :

<!-- source: EN PDF p25; unit 316 -->

```text
python -m rknn.api.rknn_convert -t rk3588 -i ./model_config.yml -o ./output_path
```

<!-- source: EN PDF p25; unit 317 -->

En utilisant les commandes et paramètres ci-dessus, les utilisateurs peuvent convertir le modèle en format RKNN et enregistrer le modèle converti sur le chemin de sortie spécifié. Les paramètres de commande pris en charge sont décrits comme suit :

<!-- source: EN PDF p25; unit 318 -->

-i: Le chemin du fichier de configuration du modèle (.yml).

<!-- source: EN PDF p25; unit 319 -->

-o: Le répertoire de sortie du modèle converti.

<!-- source: EN PDF p25; unit 320 -->

-t: cible\_platform, la plate-forme cible peut être rv1103, rv1103b, rv1106, rv1106b, rv1126b, rk2118, rk3562, rk3566, rk3568, rk3576 ou rk3588.

<!-- source: EN PDF p25; unit 321 -->

-e: (Facultatif) Évaluer le temps de fonctionnement du modèle et l'utilisation de la mémoire du modèle lors de son exécution sur le tableau. Veuillez saisir -e si elle est activée. Remarque : Assurez-vous de connecter le tableau et de définir correctement la cible\_platform, sinon une erreur sera signalée. Lorsque vous utilisez plusieurs périphériques, l'utilisateur doit définir -d device\_id pour sélectionner l'identifiant du périphérique.

<!-- source: EN PDF p25; unit 322 -->

-a: (Facultatif) Évaluer la précision du modèle rknn généré. Pour activer l'évaluation de la précision du simulateur, veuillez entrer sur la ligne de commande avec -a "xx1.jpg xx2.jpg". Si les utilisateurs veulent utiliser l'analyse de la précision, veuillez l'utiliser avec le paramètre -d.

<!-- source: EN PDF p25; unit 323 -->

-v: (Facultatif) Indiquez s'il faut imprimer les informations détaillées du journal à l'écran. Pour activer le mode d'impression, les utilisateurs doivent entrer -v en ligne de commande.

<!-- source: EN PDF p25; unit 324 -->

-d: (Facultatif) Utiliser -d pour un appareil adb unique, -d device\_id pour plusieurs appareils adb et demander device\_id à travers des appareils adb.

<!-- source: EN PDF p25; unit 325 -->

Le code ci-dessous est un exemple de configuration pour yaml:

<!-- source: EN PDF p25; unit 326 -->

```text
models:
  # model output name
  name: object_detection
  # Original model framework
  platform: onnx
  # Model input file path
  model_file_path: ./object_detection.onnx
  # Describe information such as input and output shapes
  subgraphs:
   # model input tensor shape
   input_size_list:
    - 1,3,512,512
   # input tensor name
   inputs:
    - data
   # output tensor name
   outputs:
    - conv6-1
    - conv6-2
    - conv6-3
  # quantification flag
  quantize: true
  # Quantify dataset file path (relative yml path)
  dataset: ./dataset.txt
  configs:
   quantized_dtype: asymmetric_quantized-8
   # rknn.config mean_values
   mean_values: [127.5,127.5,127.5]
   # rknn.config std_values
   std_values: [128.0,128.0,128.0]
   # rknn.config quant_img_RGB2BGR
   quant_img_RGB2BGR: false
   # rknn.config quantized_algorithm
   quantized_algorithm: normal
```

<!-- source: EN PDF p26; unit 328 -->

Ce fichier de configuration contient des informations détaillées telles que le nom du modèle, le cadre utilisé par le modèle original, le chemin du fichier modèle, les informations d'entrée et de sortie et l'opportunité d'effectuer une quantification. Les utilisateurs peuvent modifier les fichiers de configuration correspondants en fonction des besoins spécifiques du modèle.

<!-- source: EN PDF p26; unit 329 -->

L'annexe de fichier pour la configuration yml est présentée ci-dessous:

<!-- source: EN PDF p26; unit 330 -->

Tableau 3-1 Description du paramètre yml de la configuration de conversion du modèle

<!-- source: EN PDF p26; unit 331 -->

| Paramètre | Contenu à remplir |
| --- | --- |
| -nom | Nom du fichier de sortie du modèle |
| -plateforme | Le cadre utilisé par le modèle original, supportant tensorflow, tflite, caffe, onnx, pytorch, darknet |
| -model\_file\_path | Chemin de fichier modèle original, adapté pour un seul fichier modèle, par exemple: tensorflow, tflite, onnx, pytorch |
| -quantiser | Indique s'il faut utiliser la quantification |
| -ensemble de données | Le chemin de l'ensemble de données pour la quantification (uniquement le chemin relatif requis). Si l'analyse\_précision a été activée, cette option est requise |
| -prototxt\_file\_path | Lorsque vous utilisez le modèle caffe, le fichier prototxt du modèle |
| -caffemodel\_file\_path | Lorsque vous utilisez le modèle caffe, le fichier caffemodel du modèle |
| -darknet\_cfg\_path | Lorsque vous utilisez le modèle darknet, le fichier cfg du modèle |
| -darknet\_weights\_path | Lorsque vous utilisez le modèle darknet, le fichier de poids du modèle |
| -sous-graphes | Cette section décrit la forme des entrées et sorties et d'autres informations relatives au modèle. En général, ce paramètre et les sous-paramètres qui l'accompagnent sont facultatifs. Ces valeurs peuvent être remplies avec des valeurs par défaut du modèle, sauf pour des cadres spécifiques |
| ----input\_size\_list (Sous-paramètre) | Forme du tenseur d'entrée |
| ----inputs (sous-paramètre) | Le nom de l'entrée tensor |
| ----outputs (sous-paramètre) | Le nom de sortie du tensor |
| -configs | La configuration rknn.config() correspondante |
| ----quantized\_dtype (sous-paramètre) | Type de quantification pour RKNN-Toolkit2 : L'utilisateur peut remplir [asymétrique\_quantized- 8]. Si elle n'est pas saisie, utilisez la valeur par défaut |
| Valeur de ----mean\_ (sous-paramètre) | La moyenne de l'entrée du modèle, p.ex., l'entrée du modèle unique est RGB, comme [123.675,116.28,103.53], si c'était un modèle à entrées multiples, p.ex. [[123,116,103],[255,255]] |
| Valeur de ----std\_ (sous-paramètre) | La valeur de l'entrée du modèle. Par exemple, le modèle est un RGB à entrée unique, tel que [58.395,58.295,58.391], et le modèle est un intrant multiple tel que [[127,127,127], [255,255,255]] |
| ---- quant\_img\_RGB2BGR (sous-paramètre) | Il indique si les utilisateurs doivent faire RGB2BGR lors du chargement des images pour la quantisation. La valeur par défaut est false |
| ----Quantized\_algorithm (Sous-paramètre) | Algorithme de quantification, option comprenant ['normal', 'kl\_diversence', 'mmse'], valeur par défaut est normale |
| ----quantized\_method (Sous-paramètre) | Méthode de quantification, option RKNN\_toolkit2 comprenant ['layer', 'channel'], utilisant canal par défaut |
| ----optimisation\_niveau (sous-paramètre) | Définir le niveau d'optimisation. La valeur par défaut est 3, en utilisant toutes les options d'optimisation par défaut |
| ----model\_prunning (Sous-paramètre) | Prune le modèle pour réduire la taille du modèle, par défaut à faux, tourne à true |
| ----quantize\_weight (Sous-paramètre) | Lorsque le paramètre quantize est faux, la taille du modèle rknn est réduite en quantifiant certains poids. Par défaut, c'est faux, c'est vrai. |
| ----single\_core\_mode (Sous-paramètre) | Indique s'il ne faut générer que des modèles à noyau unique peut réduire la taille et la consommation de mémoire des modèles RKNN. La valeur par défaut est false. Actuellement valide uniquement pour RK3576/RK3588. La valeur par défaut est false. |

<!-- source: EN PDF p28; unit 334 -->

#### 3\.1.7 Fonction de quantification du modèle RKNN-Toolkit2 {#317-model-quantization-function-of-rknn-toolkit2}

<!-- source: EN PDF p28; unit 335 -->

RKNN-Toolkit2 fournit deux méthodes de quantification et trois algorithmes de quantification, que les utilisateurs peuvent choisir à travers les paramètres quantized\_algorithm et quantized\_method dans rknn.config(). Voici une introduction à ces algorithmes de quantification et aux méthodes de quantification des caractéristiques :

<!-- source: EN PDF p28; unit 336 -->

Trois algorithmes de quantification:

<!-- source: EN PDF p28; unit 337 -->

1\. Algorithme de quantification normal: Déterminer les valeurs maximales et minimales de la plage de quantification en calculant les valeurs maximales et minimales flottantes des caractéristiques du modèle. L'algorithme se caractérise par une vitesse rapide, mais l'effet est faible lorsque la distribution des caractéristiques est inégale. La quantité recommandée de données quantifiées est généralement d'environ 20-100 échantillons de données.

<!-- source: EN PDF p28; unit 338 -->

2\. Algorithme de quantification MMSE : Déterminer les valeurs maximales et minimales de la plage de quantification en minimisant la perte d'erreur carrée moyenne des nombres de points flottants et des nombres de points flottants quantifiés et déquantisés, ce qui peut atténuer le problème de la perte de précision de quantification causée par de grands aberrations dans une certaine mesure. En raison de la méthode d'itération violente, la vitesse est plus lente, mais elle a généralement une précision plus élevée que la normale. La quantité recommandée de données quantifiées est généralement de 20 à 50 échantillons de données. Les utilisateurs peuvent également augmenter ou diminuer la quantité de données quantifiées de façon appropriée en fonction de la durée de la quantification.

<!-- source: EN PDF p28; unit 339 -->

3\. Algorithme de quantification KL-Divergence : abstraction des nombres flottants et des nombres fixes dans la caractéristique du modèle en deux distributions, mise à jour de la distribution des nombres flottants et des nombres fixes en ajustant différents seuils, et mesure les deux selon la divergence KL La similitude des distributions est utilisée pour déterminer les valeurs maximales et minimales de l'intervalle de quantification. Le temps nécessaire sera plus long que la normale, mais beaucoup moins long que mmse. Dans certains scénarios (lorsque la distribution des fonctionnalités n'est pas idéale), de meilleurs résultats d'amélioration peuvent être obtenus. La quantité recommandée de données quantifiées est généralement de 20 à 100 images.

<!-- source: EN PDF p28; unit 340 -->

Deux méthodes de quantification:

<!-- source: EN PDF p28; unit 341 -->

1\. Méthode de quantification des couches : La méthode de quantification des couches quantifie tous les canaux du même réseau de couches dans leur ensemble, et tous les canaux partagent les mêmes paramètres de quantification.

<!-- source: EN PDF p28; unit 342 -->

2\. Méthode de quantification des canaux: La méthode de quantification des canaux quantifie chaque canal du même réseau de couches indépendamment, et chaque canal a ses propres paramètres de quantification. Habituellement, la méthode de quantification des canaux a une plus grande précision que la méthode de quantisation des couches.

<!-- source: EN PDF p28; unit 343 -->

En fonction de l'effet de quantification du modèle et des exigences, les utilisateurs peuvent choisir des algorithmes de quantification appropriés et des méthodes de quantification. Pour des instructions et des principes plus détaillés, veuillez vous adresser à seeChapter 6.

<!-- source: EN PDF p29; unit 344 -->

### 3\.2 Évaluation du modèle {#32-model-assessment}

<!-- source: EN PDF p29; unit 345 -->

#### 3\.2.1 Infraction du modèle {#321-model-inferencing}

<!-- source: EN PDF p29; unit 346 -->

Une fois le modèle original converti en modèle RKNN, l'inférence du modèle peut être effectuée sur le simulateur ou sur la carte, et les résultats de l'inférence peuvent être post-traités pour vérifier si elles sont correctes. Si les résultats de l'inférence sont incorrects, vous pouvez utiliser l'analyse de précision sur le modèle quantitatif et vérifier si les processus de pré- et post-traitement sont corrects ou non.

<!-- source: EN PDF p29; unit 347 -->

Initialiser les paramètres de l'interface rknn.init\_runtime() comme suit:

<!-- source: EN PDF p29; unit 348 -->

cible : plate-forme matérielle cible. La valeur par défaut est None, inférence sera exécutée sur le simulateur. Lorsque les utilisateurs doivent obtenir les résultats d'inférence réels du côté de la carte, les utilisateurs doivent remplir la plate-forme correspondante (RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588).

<!-- source: EN PDF p29; unit 349 -->

Device\_id: device number. La valeur par défaut n'est pas définie. Si la cible est définie, un seul périphérique sera sélectionné pour inférence. Si l'ordinateur est connecté à plusieurs périphériques pour inférence de carte, l'ID correspondant de l'appareil doit être spécifié. Si l'inférence du modèle sur un périphérique utilisant ADB sur le réseau, l'utilisateur doit exécuter manuellement la commande "adb connect [IP]" pour se connecter à l'appareil, puis entrer l'identificateur de l'appareil, généralement sous la forme d'une adresse IP ou d'une adresse IP suivie d'un numéro de port. Utilisez la commande adb de périphériques pour lister tous les périphériques connectés.

<!-- source: EN PDF p29; unit 350 -->

perf\_debug: Indique s'il faut activer le mode de débogage lors de l'évaluation des performances. La valeur par défaut est Faux, et le temps total d'exécution du modèle peut être obtenu en appelant l'interface rknn.eval\_perf(). Lorsqu'elle est définie à True, les utilisateurs peuvent obtenir en outre le temps d'exécution de chaque couche, qui n'est pas supporté par les plateformes RV1103, RV1103B , RV1106 et RV1106B.

<!-- source: EN PDF p29; unit 351 -->

eval\_mem: Indique s'il faut entrer en mode d'évaluation de la mémoire. La valeur par défaut est fausse. Après avoir défini True pour entrer en mode d'évaluation de la mémoire, les utilisateurs peuvent appeler l'interface rknn.eval\_memory() pour obtenir l'utilisation de la mémoire lorsque le modèle est en cours d'exécution.

<!-- source: EN PDF p29; unit 352 -->

rknn.inference() paramètres d'interface sont les suivants:

<!-- source: EN PDF p29; unit 353 -->

entrées : Liste des entrées à déduire, en format ndarray.

<!-- source: EN PDF p29; unit 354 -->

data\_format: La liste de mise en page des données d'entrée, qui est valide uniquement pour les entrées 4 dimensions. Le format peut être "NCHW" ou "NHWC". La valeur par défaut est None, ce qui signifie que toutes les mises en page d'entrée sont NHWC.

<!-- source: EN PDF p29; unit 355 -->

Exemple de code :

<!-- source: EN PDF p29; unit 356 -->

```text
ret = rknn.init_runtime(target=platform, device_id='515e9b401c060c0b')

# Preprocess
image_src = cv2.imread(IMG_PATH)
img = preprocess(image_src)

# Inference
outputs = rknn.inference(inputs=[img])

# Postprocess
outputs = postprocess(outputs)
```

<!-- source: EN PDF p29; unit 357 -->

Remarque :

<!-- source: EN PDF p29; unit 358 -->

1\.Si les utilisateurs rencontrent l'erreur "E RKNN: n'a pas attribué fd, ret: -1, errno: 12" lors de l'insertion sur la plate-forme RV1103 ou RV1106, les utilisateurs peuvent excuter le script RkLunch-stop.sh dans le terminal de carte pour fermer d'autres applications qui occupent la mémoire.

<!-- source: EN PDF p30; unit 359 -->

2\.Dans la version ARM64, rknn.init\_runtime() n'est pas prise en charge pour device\_id

<!-- source: EN PDF p30; unit 360 -->

#### 3\.2.2 Analyse de l'exactitude du modèle {#322-model-accuracy-analysis}

<!-- source: EN PDF p30; unit 361 -->

Si les résultats de l'inférence quantitative du modèle posent des problèmes, vous pouvez utiliser le rknn.accuracy\_analysis() pour analyser la précision et vérifier la précision de chaque couche d'opérateurs.

<!-- source: EN PDF p30; unit 362 -->

Analyse de l'exactituderknn.précision\_analyse()Les paramètres d'interface sont les suivants:

<!-- source: EN PDF p30; unit 363 -->

inputs : une liste de chemins d'entrée de fichier (formats comprenant jpg, png, bmp et npy).

<!-- source: EN PDF p30; unit 364 -->

output\_dir: Le répertoire enregistré, la valeur par défaut est './snapshot'.

<!-- source: EN PDF p30; unit 365 -->

Cible : Plateforme matérielle cible. La valeur par défaut n'est pas la même. Si la cible (RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588) est définie, les résultats de chaque calque au moment de l'exécution seront obtenus et une analyse de précision sera effectuée.

<!-- source: EN PDF p30; unit 366 -->

Device\_id: Device ID. La valeur par défaut n'est nulle, uniquement en utilisant l'émulateur pour l'analyse de précision. Si la cible est définie, un seul appareil sera sélectionné pour l'analyse de précision. Si l'ordinateur est connecté à plusieurs appareils, l'identifiant correspondant doit être spécifié. Si l'utilisateur effectue une analyse de précision sur un appareil utilisant ADB sur le réseau, il doit exécuter manuellement la commande «adb connect [IP]» pour se connecter à l'appareil, puis entrer l'identificateur de l'appareil, généralement sous la forme d'une adresse IP ou d'une adresse IP suivie d'un numéro de port.

<!-- source: EN PDF p30; unit 367 -->

Remarque :

<!-- source: EN PDF p30; unit 368 -->

1\. Lors de l'analyse de précision, l'opération peut échouer parce que le modèle est trop grand et la capacité de stockage sur la carte est insuffisante. Les utilisateurs peuvent utiliser la commande df -h sur le terminal de la carte pour confirmer la capacité de stockage. S'il y a un espace insuffisant, supprimer les fichiers inutiles pour s'assurer que la partition correspondante de sortie\_dir a suffisamment d'espace pour enregistrer les fichiers de résultat.

<!-- source: EN PDF p30; unit 369 -->

2\. Après avoir chargé le modèle RKNN à travers rknn.load\_rknn(), la fonction d'analyse de précision du modèle ne peut pas être utilisée parce que le modèle RKNN manque des informations du modèle original.

<!-- source: EN PDF p30; unit 370 -->

3\. Dans la version ARM64, rknn.exactitude\_analyse() n'est pas prise en charge pour device\_id

<!-- source: EN PDF p30; unit 371 -->

Exemple de code :

<!-- source: EN PDF p30; unit 372 -->

```text
ret = rknn.accuracy_analysis(inputs=[img_path], target=platform, device_id='515e9b401c060c0b')
```

<!-- source: EN PDF p30; unit 373 -->

Résultats d'analyse de l'exactitude présentés ci-dessous :

<!-- source: EN PDF p30; unit 374 -->

![Figure 3-2 Résultats de l'analyse de l'exactitude](/docs/rockchip-rknn-sdk-user-guide/assets/en-p030-figure-01.webp)

```text
# simulator_error: calculate the output error of each layer of the simulator (compared to the 'golden' value).
# entire: output error of each layer between 'golden' and 'simulator', these errors will accumulate layer by layer.
# single: single-layer output error between 'golden' and 'simulator', can better reflect the single-layer accuracy of the simulator.
# runtime_error: calculate the output error of each layer of the runtime.
# entire: output error of each layer between 'golden' and 'runtime', these errors will accumulate layer by layer.
# single_sim: single-layer output error between 'simulator' and 'runtime', can better reflect the single-layer accuracy of runtime.
```

| nom_de_couche | simulateur\_error entier cos | simulateur\_error euc entier | Simulateur\_error simple cos | simulateur\_error seul euc | runtime\_error entier cos | runtime\_error euc entier | runtime\_error single\_sim cos | runtime\_error single\_sim euc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Input] images | 1\.00000 | 0\.0 | 1\.00000 | 0\.0 |  |  |  |  |
| [exDataConvert] images\_int8 | 1\.00000 | 2\.5780 | 1\.00000 | 2\.5780 |  |  |  |  |
| [Conv] 128 | 1\.00000 | 2\.5780 | 1\.00000 | 2\.5780 | 1\.00000 | 2\.5780 | 1\.00000 | 0\.0 |
| [Conv] 286 |  |  |  |  |  |  |  |  |
| [Relu] 131 | 0\.99977 | 37\.674 | 0\.99977 | 37\.674 | 0\.99977 | 37\.682 | 1\.00000 | 2\.0193 |
| [Conv] 132 |  |  |  |  |  |  |  |  |
| [Relu] 133 | 0\.99949 | 53\.789 | 0\.99960 | 47\.679 | 0\.99949 | 53\.790 | 1\.00000 | 3\.2487 |
| ... |  |  |  |  |  |  |  |  |
| [Sigmoïde] 283\_int8 | 0\.99903 | 3\.6972 | 0\.99995 | 0\.8721 |  |  |  |  |
| [exDataConvert] 283 | 0\.99903 | 3\.6972 | 0\.99996 | 0\.7372 | 0\.99908 | 3\.5866 | 1\.00000 | 0\.1702 |
| [Conv] 280 |  |  |  |  |  |  |  |  |
| [Sigmoïde] sortie\_int8 | 0\.99934 | 6\.3987 | 0\.99995 | 1\.7267 |  |  |  |  |
| sortie [exDataConvert] | 0\.99934 | 6\.3987 | 0\.99996 | 1\.4713 | 0\.99932 | 6\.4315 | 1\.00000 | 0\.3788 |

<!-- source: EN PDF p30; unit 375 -->

Figure 3-2 Résultats de l'analyse de l'exactitude

<!-- source: EN PDF p30; unit 376 -->

Il est divisé en 4 colonnes de précision, comme suit:

<!-- source: EN PDF p31; unit 377 -->

|  |  |  |
| --- | --- | --- |
| simulateur\_erreur | entier | La distance cosinus et la distance euclidienne du début au résultat du simulateur de couche actuel par rapport au résultat doré. |
|  | unique | Lorsque vous utilisez la couche d'or courante, la distance cosinus et la distance euclidienne sont comparées entre le résultat du simulateur et le résultat doré. |
| _erreur d'exécution | entier | La distance cosinus et la distance euclidienne entre le résultat réel et le résultat doré du début à la fin de la couche actuelle. |
|  | _sim_unique | Lorsque l'entrée en or de la couche courante est utilisée, on compare la distance cosinus et la distance euclidienne entre le résultat réel de la couche courante à l'extrémité du tableau et le résultat du simulateur. |

<!-- source: EN PDF p31; unit 378 -->

#### 3\.2.3 Évaluation du rendement du modèle {#323-model-performance-evaluation}

<!-- source: EN PDF p31; unit 379 -->

L'interface rknn.eval\_perf() va afficher la fréquence matérielle actuelle et obtenir les résultats d'évaluation de performance du modèle. Le paramètre fix\_freq indique si vous devez essayer de fixer la fréquence du matériel (y compris CPU/NPU/DRD). Si vous voulez définir la fréquence matérielle à True, autrement défini à False, la valeur par défaut est True. Si le paramètre perf\_debug de rknn.init\_runtime() est défini à True lors de l'initialisation, la consommation de temps de chaque couche et la consommation totale de temps seront en sortie. Si elle est Faux, seule la consommation totale de temps sera sortie.

<!-- source: EN PDF p31; unit 380 -->

Remarque :

<!-- source: EN PDF p31; unit 381 -->

1\. Plateforme RV1103, RV1103B , RV1106 et RV1106B ne prennent pas en charge perf\_debug en mode True, et ne peuvent que produire la consommation totale de temps du modèle.

<!-- source: EN PDF p31; unit 382 -->

Exemple de code :

<!-- source: EN PDF p31; unit 383 -->

```text
ret = rknn.init_runtime(target=platform, perf_debug=True)
perf_detail = rknn.eval_perf()
```

<!-- source: EN PDF p31; unit 384 -->

En prenant RK3588 comme exemple, la sortie de fréquence matérielle après exécution eval\_perf est la suivante (les fréquences prises en charge par différents firmware peuvent varier). Parmi eux, puisque le processeur RK3588 a une architecture de noyau grande et petite, la colonne de fréquence CPU va afficher plusieurs valeurs de fréquence en KHz. Les unités de fréquence NPU et DDR sont toutes deux Hz.

<!-- source: EN PDF p31; unit 385 -->

```text
CPU Current Frequency List:
  - 1800000
  - 2256000
  - 2304000
NPU Current Frequency List:
  - 1000000000
DDR Current Frequency List:
  - 2112000000
```

<!-- source: EN PDF p31; unit 386 -->

L'évaluation des résultats est présentée ci-dessous :

<!-- source: EN PDF p32; unit 387 -->

![Figure 3-3 Résultats de l'évaluation du rendement](/docs/rockchip-rknn-sdk-user-guide/assets/en-p032-figure-01.webp)

```text
Network Layer Information Table
ID | OpType | DataType | Target | InputShape | OutputShape | DDRCycles | NPUCycles | MaxCycles | Time(us) | MacUsage(%) | WorkLoad(0/1/2)--ImproveTherical | TaskNumber | RW(KB) | FullName
1 | InputOperator | UINT8 | CPU | \ | (1,3,224,224) | 0 | 0 | 0 | 22 | \ | 0.0%/0.0%/0.0%--Up:0.0% | 0/0 | 0 | InputOperator:data
2 | ConvRelu | UINT8 | NPU | (1,3,224,224),(32,3,3,3),(32) | (1,32,112,112) | 94150 | 112896 | 112896 | 428 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 3/0 | 151 | Conv:conv1
3 | ConvRelu | INT8 | NPU | (1,32,112,112),(32,32,1,1),(32) | (1,32,112,112) | 135965 | 50176 | 135965 | 351 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 393 | Conv:conv2_1/expand
4 | ConvRelu | INT8 | NPU | (1,32,112,112),(1,32,3,3),(32) | (1,32,112,112) | 135884 | 112896 | 135884 | 383 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 392 | Conv:conv2_1/dwise
5 | Conv | INT8 | NPU | (1,32,112,112),(16,32,1,1),(16) | (1,16,112,112) | 101942 | 50176 | 101942 | 219 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 392 | Conv:conv2_1/linear
...
52 | ConvRelu | INT8 | NPU | (1,960,7,7),(1,960,3,3),(960) | (1,960,7,7) | 18668 | 8640 | 18668 | 268 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 61 | Conv:conv6_3/dwise
53 | Conv | INT8 | NPU | (1,960,7,7),(320,960,1,1),(320) | (1,320,7,7) | 62983 | 19200 | 62983 | 295 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 348 | Conv:conv6_3/linear
54 | ConvRelu | INT8 | NPU | (1,320,7,7),(1280,320,1,1),(1280) | (1,1280,7,7) | 84248 | 25600 | 84248 | 322 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 425 | Conv:conv6_4
55 | Conv | INT8 | NPU | (1,1280,7,7),(1,1280,7,7),(1280) | (1,1280,1,1) | 23159 | 15680 | 23159 | 281 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 132 | Conv:pool6
56 | Conv | INT8 | NPU | (1,1280,1,1),(1000,1280,1,1),(1000) | (1,1000,1,1) | 218208 | 20480 | 218208 | 418 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 1259 | Conv:fc7
57 | exDataConvert | INT8 | NPU | (1,1000,1,1) | (1,1000,1,1) | 509 | 0 | 509 | 257 | \ | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 0 | exDataConvert:fc7__cv
58 | exSoftmax13 | FLOAT16 | NPU | (1,1000,1,1),(1,1000,1,1) | (1,1000,1,1) | 1012 | 0 | 1012 | 287 | \ | 300.0%/0.0%/0.0%--Up:-200.0% | 7/1 | 3 | exSoftmax13:prob
59 | OutputOperator | FLOAT16 | CPU | (1,1000,1,1) | \ | 0 | 0 | 0 | 67 | \ | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 1 | OutputOperator:prob

Total Operator Elapsed Per Frame Time(us): 14374
Total Memory Read/Write Per Frame Size(KB): 12872.1

Operator Time Consuming Ranking Table
OpType | CallNumber | CPUTime(us) | GPUTime(us) | NPUTime(us) | TotalTime(us) | TimeRatio(%)
ConvRelu | 36 | 0 | 0 | 9319 | 9319 | 64.83%
Conv | 9 | 0 | 0 | 2238 | 2238 | 15.57%
ConvAdd | 10 | 0 | 0 | 2184 | 2184 | 15.19%
exSoftmax13 | 1 | 0 | 0 | 287 | 287 | 2.00%
exDataConvert | 1 | 0 | 0 | 257 | 257 | 1.79%
OutputOperator | 1 | 67 | 0 | 0 | 67 | 0.47%
InputOperator | 1 | 22 | 0 | 0 | 22 | 0.15%
```

<!-- source: EN PDF p32; unit 388 -->

Figure 3-3 Résultats de l'évaluation du rendement

<!-- source: EN PDF p32; unit 389 -->

Voici quelques descriptions de paramètres :

<!-- source: EN PDF p32; unit 390 -->

| Paramètre | Descriptif |
| --- | --- |
| ID | L'ID de chaque opérateur |
| Optype | Le type de chaque opérateur |
| Type de données | Type de données à saisir |
| Objectif | Le matériel dans lequel l'opérateur exécute(CPU/NPU/GPU) |
| Forme d'entrée | Forme de l'entrée |
| Forme de sortie | Forme de la sortie |
| DRDCycles | Cycles de lecture et d'écriture des horloges |
| NPUCycles | Nombre de NPU cycles d'horloge |
| MaxCycles | Valeurs maximales des cycles de DDR et des cycles NPU |
| Heure(s) | Temps de calcul de l'opérateur (nous) |
| MacUsage(%) | Utilisation de la MAC |
| Charge de travail(0/1/2) | 0/1/2 État de charge du cœur (plateforme RK3588 seulement) |
| Charge de travail(0/1/2) | 0/1 État de charge du noyau (plateforme RK3576 seulement) |
| RW(KB) | Nombre total de données lues et écrites (KO) |
| Nom complet | Nom complet de l'opérateur |
| Total des émissions de l'opérateur par période d'exécution(s) | Temps total passé dans un seul cadre d'inférence de modèle |
| Total de la mémoire lire/écrire par taille de cadre (KB) | Consommation totale de bande passante d'un seul cadre pour l'inférence du modèle |
| Numéro d'appel | Nombre de fois que cet opérateur est exécuté dans un seul cadre |
| CPUTime(us) | Le temps total passé par cet opérateur sur le CPU en un seul cadre |
| GPUTime(us) | Le temps total passé par cet opérateur sur le GPU en un seul cadre |
| NPUTime(us) | Le temps total passé par cet opérateur sur le NPU en un seul cadre |
| Temps total(us) | Le temps total passé par cet opérateur dans un seul cadre |
| Taux de temps(%) | Le rapport entre la consommation totale de temps de cet opérateur dans un seul cadre et la consommation totale de temps dans un seul cadre |

<!-- source: EN PDF p33; unit 392 -->

#### 3\.2.4 Évaluation de la mémoire du modèle {#324-model-memory-evaluation}

<!-- source: EN PDF p33; unit 393 -->

L'interface rknn.eval\_memory() peut obtenir les résultats de l'évaluation de la consommation de mémoire du modèle. Si le paramètre eval\_mem de rknn.init\_runtime() est défini à True, la consommation de mémoire de chaque partie sera également sortie.

<!-- source: EN PDF p33; unit 394 -->

Exemple de code :

<!-- source: EN PDF p33; unit 395 -->

```text
ret = rknn.init_runtime(target=platform, eval_mem=True)
memory_detail = rknn.eval_memory()
```

<!-- source: EN PDF p33; unit 396 -->

Le résultat de l'évaluation de la mémoire est présenté ci-dessous:

<!-- source: EN PDF p33; unit 397 -->

```text
======================================================
      Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
  Weight Memory: 8.67 MiB
  Internal Tensor Memory: 7.42 MiB
  Other Memory: 3.03 MiB
  Total Memory: 19.12 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 11.86 MiB
======================================================
```

<!-- source: EN PDF p33; unit 398 -->

Voici quelques descriptions de paramètres :

<!-- source: EN PDF p33; unit 399 -->

| Mémoire de poids total | Utilisation de la mémoire dans le modèle (MB) |
| --- | --- |
| Mémoire de tension interne totale | Utilisation de mémoire de tension pour les caractéristiques du modèle (MB) |
| Autres mémoires | Autre utilisation de la mémoire (configuration, entrée et sortie de registre, etc.) (MB) |
| Mémoire totale | Utilisation totale de la mémoire du modèle (MB) |

<!-- source: EN PDF p33; unit 400 -->

### 3\.3 La mise à l'épreuve à bord avec la démo C {#33-the-inferencing-on-board-with-c-demo}

<!-- source: EN PDF p33; unit 401 -->

Ce chapitre présente le processus d'appel de l'interface générale de l'API. Veuillez consulter le chapitre 5.2 pour le processus d'appel à copie zéro. Processus d'appel général de l'interface API RKNN :

<!-- source: EN PDF p33; unit 402 -->

1\. rknn\_init() pour initialiser le modèle;

<!-- source: EN PDF p33; unit 403 -->

2\. rknn\_query() pour interroger les attributs d'entrée et de sortie du modèle;

<!-- source: EN PDF p34; unit 404 -->

3\. Pré-procéder à l'entrée;

<!-- source: EN PDF p34; unit 405 -->

4\. rknn\_inputs\_set() pour configurer les données d'entrée;

<!-- source: EN PDF p34; unit 406 -->

5\. rknn\_run() pour inférencer le modèle;

<!-- source: EN PDF p34; unit 407 -->

6\. rknn\_outputs\_get() pour obtenir les résultats des données de sortie;

<!-- source: EN PDF p34; unit 408 -->

7\. Après traitement de la sortie;

<!-- source: EN PDF p34; unit 409 -->

8\. rknn\_outputs\_release() pour libérer la mémoire de données de sortie;

<!-- source: EN PDF p34; unit 410 -->

9\. rknn\_destroy() pour détruire les ressources liées à RKNN;

<!-- source: EN PDF p34; unit 411 -->

Le processus d'appel général de l'API est montré à la figure 3-4. Le processus en police jaune indique que le comportement de l'utilisateur peut être utilisé pour entrer des données dans une boucle.

<!-- source: EN PDF p34; unit 412 -->

![Figure 3-4 Le diagramme de flux de l'API générale](/docs/rockchip-rknn-sdk-user-guide/assets/en-p034-figure-01.webp)

<!-- source: EN PDF p34; unit 413 -->

Figure 3-4 Le diagramme de flux de l'API générale

<!-- source: EN PDF p34; unit 414 -->

Exemple de code d'utilisation de l'API générale:

<!-- source: EN PDF p34; unit 415 -->

```text
// Init RKNN model
ret = rknn_init(&ctx, model, model_len, 0, NULL);

// Get Model Input Output Number
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));

// Get Model Input Info
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++)
{
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}

// Get Model Output Info
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++)
{
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}

rknn_input inputs[io_num.n_input];
rknn_output outputs[io_num.n_output];
memset(inputs, 0, sizeof(inputs));
memset(outputs, 0, sizeof(outputs));

// Pre-process
// Read Image
image_buffer_t src_image;
memset(&src_image, 0, sizeof(image_buffer_t));
ret = read_image(image_path, &src_image);

// Set Input Data
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].size = src_image.size;
inputs[0].buf = src_image.virt_addr;

ret = rknn_inputs_set(rknn_ctx, io_num.n_input, inputs);

// Run
ret = rknn_run(rknn_ctx, nullptr);

// Get Output Data
ret = rknn_outputs_get(rknn_ctx, io_num.n_output, outputs, NULL);

// Post-process
post_process(outputs, results);

// Release RKNN Output
rknn_outputs_release(rknn_ctx, io_num.n_output, outputs);

if (rknn_ctx != 0)
{
  rknn_destroy(rknn_ctx);
}
```

<!-- source: EN PDF p36; unit 417 -->

### 3\.4 Python Inferencing sur le brad {#34-python-inferencing-on-borad}

<!-- source: EN PDF p36; unit 418 -->

RKNN-Toolkit Lite2 fournit aux utilisateurs une interface Python pour l'inférence de modèles côté carte, ce qui permet aux utilisateurs d'utiliser le langage Python pour le développement d'applications AI.

<!-- source: EN PDF p36; unit 419 -->

Remarque : Avant d'utiliser RKNN-Toolkit Lite2 pour développer des applications d'IA, vous devez convertir les modèles exportés par chaque cadre d'apprentissage profond en modèles RKNN via RKNN-Toolkit2. Veuillez consulter le chapitre 3.1 pour des méthodes de conversion détaillées.

<!-- source: EN PDF p36; unit 420 -->

#### 3\.4.1 Exigences relatives à l'environnement du système {#341-requirement-of-system-environment}

<!-- source: EN PDF p36; unit 421 -->

Les exigences environnementales suivantes doivent être utilisées :

<!-- source: EN PDF p36; unit 422 -->

Tableau 3-2 RKNN-Toolkit Lite2 environnement de fonctionnement

<!-- source: EN PDF p36; unit 423 -->

| OS | Debian 10 / 11 (aarch64) |
| --- | --- |
| Version Python | 3\.7 / 3.8 / 3.9 / 3.10 / 3.11 |
| Dépendances des pythons | "numpy" "ruamel.yaml" "psutils" |

<!-- source: EN PDF p36; unit 424 -->

#### 3\.4.2 Installation des outils {#342-installation-of-tools}

<!-- source: EN PDF p36; unit 425 -->

Veuillez installer RKNN-Toolkit Lite2 via la commande pip3 install. Les étapes d'installation sont les suivantes:

<!-- source: EN PDF p36; unit 426 -->

Si python3/pip3 et d'autres programmes ne sont pas installés dans le système, veuillez l'installer par apt-get en premier. L'exemple d'installation est le suivant:

<!-- source: EN PDF p36; unit 427 -->

```text
sudo apt-get update
sudo apt-get install -y python3 python3-dev python3-pip gcc
```

<!-- source: EN PDF p36; unit 428 -->

Remarque : Lors de l'installation de certains modules dépendants, vous devez compiler le code source. Pour l'instant, python3-dev et gcc seront utilisés, donc ces deux paquets sont également installés dans cette étape pour éviter la défaillance de compilation lors de l'installation ultérieure des modules dépendants.

<!-- source: EN PDF p36; unit 429 -->

Installer les modules dépendants: opencv-python et numpy,exemple comme indiqué ci-dessous:

<!-- source: EN PDF p36; unit 430 -->

```text
sudo apt-get install -y python3-opencv
sudo apt-get install -y python3-numpy
```

<!-- source: EN PDF p36; unit 431 -->

Remarque :

<!-- source: EN PDF p36; unit 432 -->

1\. RKNN-Toolkit Lite2 lui-même ne se fonde pas sur opencv-python, mais ce module doit être utilisé pour traiter les images dans cet exemple.

<!-- source: EN PDF p36; unit 433 -->

2\. L'installation de numpy par pip3 sur le firmware Debian10 peut échouer. Il est recommandé d'utiliser la méthode ci-dessus pour l'installer.

<!-- source: EN PDF p36; unit 434 -->

Installer RKNN-Toolkit Lite2

<!-- source: EN PDF p36; unit 435 -->

Les paquets d'installation pour chaque plateforme sont placés dans le dossier rknn-toolkit-lite2/packages du SDK. Saisissez le dossier des paquets et exécutez la commande suivante pour installer RKNN-Toolkit Lite2 :

<!-- source: EN PDF p37; unit 436 -->

```text
# Python 3.7
pip3 install rknn_toolkit_lite2-x.y.z-cp37-cp37m-linux_aarch64.whl
# Python 3.8
pip3 install rknn_toolkit_lite2-x.y.z-cp38-cp38-linux_aarch64.whl
# Python 3.9
pip3 install rknn_toolkit_lite2-x.y.z-cp39-cp39-linux_aarch64.whl
# Python 3.10
pip3 install rknn_toolkit_lite2-x.y.z-cp310-cp310-linux_aarch64.whl
# Python 3.11
pip3 install rknn_toolkit_lite2-x.y.z-cp311-cp311-linux_aarch64.whl
```

<!-- source: EN PDF p37; unit 437 -->

#### 3\.4.3 Diagramme de base de l'utilisation de la trousse d'outils RKNN Lite2 {#343-basic-flow-chart-of-using-rknn-toolkit-lite2}

<!-- source: EN PDF p37; unit 438 -->

Le processus de base du déploiement d'un modèle RKNN à l'aide de la trousse d'outils RKNN Lite2 est illustré dans le diagramme ci-dessous:

<!-- source: EN PDF p37; unit 439 -->

![Figure 3-5 : diagramme de flux de la trousse d'outils RKNN Lite2](/docs/rockchip-rknn-sdk-user-guide/assets/en-p037-figure-01.webp)

<!-- source: EN PDF p37; unit 440 -->

Figure 3-5 : diagramme de flux de la trousse d'outils RKNN Lite2

<!-- source: EN PDF p37; unit 441 -->

Remarque :

<!-- source: EN PDF p37; unit 442 -->

1\. Avant d'appeler l'interface d'inférence pour inférence, les utilisateurs doivent charger les données d'entrée, effectuer le prétraitement correspondant et définir les paramètres de l'interface d'inférence en fonction des informations d'entrée.

<!-- source: EN PDF p37; unit 443 -->

2\. Après avoir appelé l'interface d'inférence, les résultats d'inférence doivent généralement être traités en conséquence pour compléter les fonctions liées à l'application de la couche supérieure.

<!-- source: EN PDF p37; unit 444 -->

#### 3\.4.4 Exemple de RKNN-Toolkit Lite2 {#344-example-of-running-rknn-toolkit-lite2}

<!-- source: EN PDF p37; unit 445 -->

Dans le répertoire de SDK/rknn-toolkit-lite2/exemples, une application de classification d'images développée sur la base de RKNN-Toolkit Lite2 est fournie. L'application appelle l'interface de RKNN-Toolkit Lite2 pour charger le modèle Resnet18 RKNN, prédire l'image d'entrée et imprimer les résultats de classement top5.

<!-- source: EN PDF p37; unit 446 -->

Les étapes pour exécuter cette démo:

<!-- source: EN PDF p37; unit 447 -->

1\. Préparer un tableau de développement avec l'installation de RKNN-Toolkit Lite2;

<!-- source: EN PDF p37; unit 448 -->

2\. Poussez le répertoire SDK/rknn-toolkit-lite2/exemples sur la carte de développement;

<!-- source: EN PDF p37; unit 449 -->

3\. Allez dans le répertoire d'exemples/résent18, en exécutant les commandes suivantes pour exécuter la démo;

<!-- source: EN PDF p37; unit 450 -->

```text
python test.py
```

<!-- source: EN PDF p37; unit 451 -->

Le résultat est présenté ci-dessous:

<!-- source: EN PDF p38; unit 452 -->

```text
model: resnet18
-----TOP 5-----
[812]: 0.999676 [class: space shuttle]
[404]: 0.000249 [class: airliner]
[657]: 0.000014 [class: missile]
[833]: 0.000009 [class: bullet train, bullet | submarine, pigboat, sub, U-boat]
[466]: 0.000009 [class: bullet train, bullet | submarine, pigboat, sub, U-boat]
```

<!-- source: EN PDF p38; unit 453 -->

#### 3\.4.5 RKNN-Toolkit API Lite2 Description détaillée {#345-rknn-toolkit-lite2-api-detailed-description}

<!-- source: EN PDF p38; unit 454 -->

Ce chapitre expliquera en détail l'utilisation de toutes les API fournies par RKNN-Toolkit Lite2.

<!-- source: EN PDF p38; unit 455 -->

##### 3\.4.5.1 Initialisation et libération du RKNNLite {#3451-rknnlite-initialization-and-release}

<!-- source: EN PDF p38; unit 456 -->

Lorsque vous utilisez RKNN-Toolkit Lite2, les utilisateurs doivent appeler la méthode RKNNLite() pour initialiser un objet RKNNLite, puis appeler la méthode rknn\_lite.release() de l'objet pour libérer les ressources après utilisation.

<!-- source: EN PDF p38; unit 457 -->

Lors de l'initialisation de l'objet RKNNLite, les utilisateurs peuvent définir les paramètres verbe et verbe\_file pour imprimer les informations détaillées du journal. Le paramètre verbe indique s'il faut imprimer les informations détaillées du journal à l'écran; si le paramètre verbe\_file est défini et que la valeur du paramètre verbe est vraie, les informations du journal seront également écrites dans le fichier spécifié par ce paramètre.

<!-- source: EN PDF p38; unit 458 -->

Exemple de code :

<!-- source: EN PDF p38; unit 459 -->

```text
# Output detailed log information to the screen and write it to the inference.log file
rknn_lite = RKNNLite(verbose=True, verbose_file='./inference.log')
# Only print detailed log information on the screen
rknn_lite = RKNNLite(verbose=True)
…
rknn_lite.release()
```

<!-- source: EN PDF p38; unit 460 -->

##### 3\.4.5.2 Modèle RKNN de chargement {#3452-loading-rknn-model}

<!-- source: EN PDF p38; unit 461 -->

| API | charger\_rknn |
| --- | --- |
| Descriptif | Charger le modèle RKNN |
| Paramètre | Voie vers le modèle RKNN |
| Retour | 0: indiquant le succès -1: indiquant l'échec |

<!-- source: EN PDF p38; unit 462 -->

Exemple de code :

<!-- source: EN PDF p38; unit 463 -->

```text
# Load the resnet18.rknn model from the current directory
ret = rknn_lite.load_rknn('./resnet_18.rknn')
```

<!-- source: EN PDF p38; unit 464 -->

##### 3\.4.5.3 Initialisation de l'initialisation init\_runtime {#3453-initializing-the-init_runtime}

<!-- source: EN PDF p38; unit 465 -->

L'init\_runtime doit appeler avant l'inférence du modèle.

<!-- source: EN PDF p38; unit 466 -->

| API | init\_runtime |
| --- | --- |
| Descriptif | Initialiser l'environnement d'exécution |
| Paramètre | core\_mask: la spécification pour le réglage du noyau NPU. Il a les choix suivants: - RKNNLite.NPU\_CORE\_AUTO: Se référant au mode automatique, signifie qu'il sélectionnera le noyau de ralenti à l'intérieur du NPU - RKNNLite.NPU\_CORE\_0: Exécutant sur le noyau NPU0 - RKNNLite.NPU\_CORE\_1: Exécutant sur le noyau NPU1 - RKNNLite.NPU\_CORE\_2: Exécutant sur le noyau NPU2 - RKNNLite.NPU\_CORE\_↓_1: Exécutant simultanément sur le noyau NPU0 et NPU1 - RKNNLite.NPU\_CORE\_0\_1\_2: Exécutant simultanément sur le noyau NPU0, NPU1 et NPU2 simultanément - RKNNLite.NPU\_CORE\_ALL: Exécuter sur tous les cœurs npu La valeur par défaut est NPU\_CORE\_AUTO, ce qui signifie que le mode de programmation automatique est utilisé par défaut Note: Ce paramètre n'est valable que pour RK3576/RK3588 |
| Retour | 0: indiquant le succès -1: indiquant l'échec |

<!-- source: EN PDF p39; unit 468 -->

Exemple de code :

<!-- source: EN PDF p39; unit 469 -->

```text
# to initialize the init_runtime
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_AUTO)
if ret != 0:
  print('Init runtime environment failed')
  exit(ret)
```

<!-- source: EN PDF p39; unit 470 -->

##### 3\.4.5.4 Inférence du modèle {#3454-model-inference}

<!-- source: EN PDF p39; unit 471 -->

| API | inférence |
| --- | --- |
| Descriptif | Effectuer l'inférence sur l'entrée spécifiée et retourner le résultat de l'inférence |
| Paramètre | entrées : données d'entrée, telles que les images lues par OpenCV (si l'entrée est en quatre dimensions, il faut l'étendre manuellement à 4 dimensions). Le type est liste, et les membres de la liste sont ndarray |
|  | data\_format: Format de données, type est liste, valeurs optionnelles "nhwc", "nchw" pour chaque entrée, valable uniquement pour l'entrée en quatre dimensions. La valeur par défaut est None. Si ce paramètre n'est pas rempli, pour une entrée en 4 dimensions, le tampon de données doit être disposé selon la NHWC. Pour les données non-dimensionnelles, le tampon de données doit être disposé selon le format requis par l'entrée du modèle. Si vous voulez remplir ce paramètre, pour une entrée non-dimensionnelle, le tampon de données doit être disposé selon le format requis par l'entrée du modèle (quand vous remplissez "nhwc" ou "nchw"); pour une entrée 4 dimensions, le tampon de données doit être organisé selon le format défini par ce paramètre. Pour les modèles multi-entrées, inclure toutes les entrées lors du remplissage de ce paramètre |
| Retour | résultats : inférer les résultats avec le type de liste de python et son membre est le type de ndarray |

<!-- source: EN PDF p39; unit 472 -->

En utilisant la classification comme exemple, le code d'exemple d'inférence de modèle est indiqué ci-dessous :

<!-- source: EN PDF p40; unit 473 -->

```text
# Get input data
img = cv2.imread('./space_shuttle_224.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img = np.expand_dims(img, 0)

# Inference
outputs = rknn_lite.inference(inputs=[img])

# Show the classification results
show_top5(outputs)
```

<!-- source: EN PDF p40; unit 474 -->

##### 3\.4.5.5 Requête de la version SDK {#3455-query-sdk-version}

<!-- source: EN PDF p40; unit 475 -->

| API | get\_sdk\_version |
| --- | --- |
| Descriptif | Obtenez les informations sur le temps d'exécution, le pilote et la version de modèle RKNN. Remarque : L'initialisation de l'environnement de chargement et d'exécution du modèle doit être terminée avant d'utiliser cette interface. |
| Paramètre | Aucun |
| Retour | sdk\_version: contenant des informations sur les modèles runtime, driver et RKNN avec type de chaîne de python |

<!-- source: EN PDF p40; unit 476 -->

Exemple de code :

<!-- source: EN PDF p40; unit 477 -->

```text
# Get SDK version information
……
sdk_version = rknn_lite.get_sdk_version()
……
```

<!-- source: EN PDF p40; unit 478 -->

Renseignements sur les retours, comme indiqué ci-dessous :

<!-- source: EN PDF p40; unit 479 -->

```text
==============================================
RKNN VERSION:
 API: 1.5.2 (71720f3fc@2023-08-21T09:29:52)
 DRV: 0.7.2
==============================================
```

<!-- source: EN PDF p40; unit 480 -->

##### 3\.4.5.6 Plateforme de demande disponible pour le modèle de course {#3456-query-available-platform-for-running-model}

<!-- source: EN PDF p40; unit 481 -->

| API | list\_support\_cible\_platform |
| --- | --- |
| Descriptif | Interroger la plateforme de puce sur laquelle le modèle RKNN donné peut fonctionner |
| Paramètre | rknn\_model: chemin du modèle RKNN. Si le chemin du modèle n'est pas spécifié, les plateformes de puces actuellement prises en charge par RKNN-Toolkit Lite2 sont imprimées par catégorie |
| Retour | support\_target\_platform: Retourne la plateforme de puce sur laquelle le modèle peut fonctionner. Si le chemin du modèle RKNN est vide ou n'existe pas, Aucun n'est retourné |

<!-- source: EN PDF p40; unit 482 -->

Exemple de code :

<!-- source: EN PDF p41; unit 483 -->

```text
rknn_lite.list_support_target_platform(rknn_model=’mobilenet_v1.rknn’)
```

<!-- source: EN PDF p41; unit 484 -->

Le résultat ci-dessous est présenté:

<!-- source: EN PDF p41; unit 485 -->

```text
**************************************************
Target platforms filled in RKNN model: ['rk3566']
Target platforms supported by this RKNN model: ['RK3566', 'RK3568']
**************************************************
```

<!-- source: EN PDF p41; unit 486 -->

### 3\.5 API de multiplication de matrice {#35-matrix-multiplication-api}

<!-- source: EN PDF p41; unit 487 -->

L'API Matmul est un ensemble distinct d'API C fourni par Runtime, qui est utilisé pour exécuter des opérations de multiplication de matrices sur le NPU (RV1103/RV1103B/RV1106/RV1106B/RK2118 ne le supporte pas encore). La multiplication par matrice est une opération importante dans l'algèbre linéaire. L'opération est définie comme suit:

<!-- source: EN PDF p41; unit 488 -->

C=AB,

<!-- source: EN PDF p41; unit 489 -->

où A est une matrice M×K, B est une matrice K×N, et C est une matrice M×N.

<!-- source: EN PDF p41; unit 490 -->

#### 3\.5.1 Caractéristiques et utilisation {#351-features-and-usage}

<!-- source: EN PDF p41; unit 491 -->

L'API Matmul est principalement utilisée pour les tâches de calcul des paramètres dans l'apprentissage profond. Par exemple, la multiplication matricielle est largement utilisée dans les principaux modules de la structure du modèle Transformer actuellement largement utilisée (mécanisme d'auto-attention et couche réseau neuronale de flux), de sorte que l'efficacité de la multiplication matricielle est cruciale pour la performance globale du modèle Transformer. Elle présente les caractéristiques suivantes:

<!-- source: EN PDF p41; unit 492 -->

Efficace : La couche inférieure de l'API Matmul est implémentée en utilisant RKNPU, qui a les caractéristiques de haute performance et de faible consommation d'énergie.

<!-- source: EN PDF p41; unit 493 -->

Flexible : Pas besoin de charger des modèles RKNN, support int4, int8 et float16 trois types de données d'entrée couramment utilisés pour l'informatique de bord, fournir une interface d'allocation de mémoire séparée ou un mécanisme pour utiliser la mémoire externe, et les utilisateurs peuvent gérer et réutiliser la mémoire d'entrée et de sortie de la matrice.

<!-- source: EN PDF p41; unit 494 -->

#### 3\.5.2 Diagramme de flux de l'API matmul {#352-matmul-api-flow-chart}

<!-- source: EN PDF p41; unit 495 -->

Les développeurs doivent inclure rknn\_matmul\_api.h fichier d'en-tête lors de la compilation de leurs programmes puisque la structure et l'interface de l'API Matmul sont situés dans ce fichier d'en-tête.

<!-- source: EN PDF p42; unit 496 -->

![Figure technique originale (EN PDF p42)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p042-vector-01.webp)

<!-- source: EN PDF p42; unit 510 -->

Figure 3-6 Le diagramme de flux de l'API Matmul de base

<!-- source: EN PDF p42; unit 511 -->

Étapes pour utiliser l'API Matmul :

<!-- source: EN PDF p42; unit 512 -->

1\. Créer un contexte : Définir la structure rknn\_matmul\_info, y compris M, K, N, le type de données des matrices d'entrée et de sortie, l'arrangement de données utilisé par les matrices d'entrée et de sortie, et d'autres informations, puis appeler l'interface rknn\_matmul\_create pour initialiser le contexte. Après initialisation, obtenir le pointeur de structure rknn\_matmul\_io\_attr, qui contient les informations de tenseur de matrice d'entrée et de sortie.

<!-- source: EN PDF p43; unit 513 -->

2\. Spécifiez le noyau NPU à exécuter (seulement valide sur les plateformes de puces NPU multi-core): appelez rknn\_matmul\_set\_core\_mask et définissez le masque pour spécifier un certain noyau NPU pour effectuer des opérations. Le comportement par défaut des plateformes de puces NPU multi-core qui n'appellent pas cette interface est de sélectionner automatiquement le noyau inactif.

<!-- source: EN PDF p43; unit 514 -->

3\. Définissez les paramètres de quantification des matrices A, B et C: appel rknn\_matmul\_set\_quant\_params à passer dans la structure rknn\_quant\_params contenant les valeurs correspondantes des paramètres de quantification de matrice. Le comportement par défaut de ne pas appeler cette interface est scale=1.0, zéro\_point=0 pour chaque matrice.

<!-- source: EN PDF p43; unit 515 -->

4\. Création de mémoire d'entrée et de sortie : En appelant l'interface rknn\_create\_mem pour créer de la mémoire en fonction de la taille de l'information de tenseur de matrice d'entrée et de sortie.

<!-- source: EN PDF p43; unit 516 -->

5\. Remplissage des données d'entrée : Remplissez les données des matrices d'entrée A et B selon la forme et le type de données.Et la méthode de quantification définit les paramètres de quantification.

<!-- source: EN PDF p43; unit 517 -->

6\. Configuration de la mémoire d'entrée et de sortie : Définir la mémoire d'entrée et de sortie : Appeler rknn\_matmul\_set\_io\_mem pour enregistrer la matrice d'entrée remplie de données dans le contexte, et la mémoire de sortie est également enregistrée dans le contexte. En plus d'enregistrer l'adresse mémoire, cette interface réarrangera également les données selon la disposition de l'ensemble. Il doit être appelé après avoir rempli ou mis à jour les données d'entrée. Le comportement est différent de l'interface rknn\_set\_io\_mem dans l'API à copie zéro.

<!-- source: EN PDF p43; unit 518 -->

7\. Multiplication de matrices d'exécution : Après avoir finalisé la mémoire d'entrée et de sortie, appeler rknn\_matmul\_run pour effectuer la multiplication de matrices.

<!-- source: EN PDF p43; unit 519 -->

8\. Sortie de traitement: Après avoir effectué la multiplication de matrice, lire le résultat de la mémoire de sortie selon la disposition définie.

<!-- source: EN PDF p43; unit 520 -->

9\. Détruire les ressources: Après exécution, appeler rknn\_destroy\_mem et rknn\_matmul\_destroy pour détruire les ressources de mémoire et de contexte respectivement.

<!-- source: EN PDF p43; unit 521 -->

#### 3\.5.3 Utilisation avancée de l'API Matmul {#353-advanced-usage-of-matmul-api}

<!-- source: EN PDF p43; unit 522 -->

Lors de la création du contexte, l'utilisateur est tenu de définir la structure rknn\_matmul\_info. Il représente les informations de spécification utilisées pour exécuter la multiplication matricielle. Il comprend la taille de la multiplication matricielle, le type de données et la disposition des données des matrices d'entrée et de sortie. Parmi eux, B\_layout et AC\_layout sont utilisés pour définir des mises en page de données haute performance. La définition de la structure spécifique est présentée dans le tableau suivant:

<!-- source: EN PDF p43; unit 523 -->

Tableau 3-3 rknn\_matmul\_info membres de la structure

<!-- source: EN PDF p43; unit 524 -->

| État | Type de données | Descriptif |
| --- | --- | --- |
| M | nt32\_t | Le nombre de lignes de la matrice A |
| K | nt32\_t | Le nombre de colonnes de la matrice A |
| N | nt32\_t | Nombre de colonnes de la matrice B |
| type | Type de rknn\_matmul\_ | Les types de données des matrices d'entrée et de sortie: RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32: Les matrices A et B sont des types float16, et la matrice C est du type float32; RKNN\_INT8\_MM\_INT8\_TO\_INT32: Indique que les matrices A et B sont du type int8, et la matrice C est du type int32; RKNN\_INT8\_MM\_INT8\_TO\_INT8: indique que les matrices A, B et C sont de type int8; RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT16: indique que les matrices A, B et C sont de type flotteur16; RKNN\_FLOAT16\_MM\_INT8\_TO\_FLOAT32: Matrix A est float16, matrix B est int8, et matrix C est float32. RKNN\_FLOAT16\_MM\_INT8\_TO\_FLOAT16: Matrix A est de type float16, matrix B est de type int8, et matrix C est de type float16; RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT32: Matrix A est de type float16, matrix B est de type float4, et matrix C est de type float32. RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT16: Matrix A est de type float16, matrix B est de type int4, et matrix C est de type float16; RKNN\_INT8\_MM\_INT8\_TO\_FLOAT32: Matrix A et B sont de type int8, et matrix C est de type float32; RKNN\_INT4\_MM\_INT4\_TO\_INT16: Indique que les matrices A et B sont des types int4, et la matrice C est des types int16; RKNN\_INT8\_MM\_INT4\_TO\_INT32: La matrice A est du type int8, le type B est du type int4, et la matrice C est du type int32 |
| _Remise en _œuvre | Int16\_t | Comment les données sont disposées en matrice B. RKNN\_MM\_LAYOUT\_NORM: La matrice B est disposée selon la forme originale, c'est-à-dire la forme de KxN; RKNN\_MM\_LAYOUT\_NATIVE: La matrice B est disposée selon les formes à haute performance; RKNN\_MM\_LAYOUT\_TP\_NORM: Indique que la matrice B est disposée selon la forme après transposition, c'est-à-dire la forme de NxK |
| Type de B\_quant\_ | Int16\_t | Le type de méthode de quantification de la matrice B. RKNN\_QUANT\_TYPE\_PER\_LAYER\_SYM: La matrice B est quantifiée symétriquement selon la méthode par layer; RKNN\_QUANT\_TYPE\_PER\_LAYER\_ASYM: La matrice B est quantifiée asymétriquement selon la méthode par layer. RKNN\_QUANT\_TYPE\_PER\_CHANNEL\_SYM: La matrice B est quantifiée symétriquement selon le mode par canal. RKNN\_QUANT\_TYPE\_PER\_CHANNEL\_ASYM: La matrice B est quantifiée asymétriquement selon la méthode par canal. RKNN\_QUANT\_TYPE\_PER\_GROUP\_SYM: matrice de représentation B est symétriquement quantifiée selon la méthode par groupe; RKNN\_QUANT\_TYPE\_PER\_GROUP\_ASYM: la matrice B est asymétriquement quantifiée selon la méthode par groupe |
| _Relèvement | Int16\_t | Comment les données sont disposées pour les matrices A et C. RKNN\_MM\_LAYOUT\_NORM: Indique que les matrices A et C sont disposées selon leurs formes originales; RKNN\_MM\_LAYOUT\_NATIVE: représente les matrices A et C disposées en formes hautes performances La spécification peut être référencée à 3.5.4 |
| Type de code AC\_quant\_ | Int16\_t | Comment les données sont disposées pour les matrices A et C. RKNN\_MM\_LAYOUT\_NORM: Indique que les matrices A et C sont disposées selon leurs formes originales; RKNN\_MM\_LAYOUT\_NATIVE: représente les matrices A et C disposées en formes hautes performances |
| oommu\_domaine\_id | nt32\_t | L'index du domaine spatial de l'OIMMU indique où réside le contexte de la matrice. L'espace d'adresse IOMMU correspond au contexte un à un, et la taille de chaque espace d'adresse IOMMU est 4GB. Ce paramètre est principalement utilisé lorsque les spécifications des paramètres des matrices A, B et C sont grandes, et que la mémoire attribuée par le NPU dans un domaine donné dépasse 4GB et doit être commutée vers un autre domaine. |
| _dimensionner le groupe | Int16\_t | Le nombre d'éléments d'un groupe ne prend effet que lorsque la quantification du groupe est activée. |
| réservé | Le texte est modifié comme suit: | Champs réservés |

<!-- source: EN PDF p45; unit 527 -->

La forme originale de la matrice A est MxK, la forme originale de la matrice B est KxN et la forme originale de la matrice C est MxN.

<!-- source: EN PDF p46; unit 528 -->

##### 3\.5.3.1 Multiplication de matrices avec paramètres de quantification spécifiés {#3531-matrix-multiplication-with-specified-quantization-parameters}

<!-- source: EN PDF p46; unit 529 -->

Si les données à haute bit du produit matriciel doivent être quantifiées en données à faible bit selon le paramètre de quantification, par exemple, les matrices A et B sont de type int8, et la matrice C est de type int8, vous devez définir les paramètres de quantification de la matrice. Les paramètres de quantification sont constitués d'échelle et de zéro\_point, utilisez rknn\_quant\_params La structure indique que les paramètres de quantification des matrices A et C sont définis par l'interface rknn\_matmul\_set\_quant\_params. Une fois les paramètres de quantification réglés avec succès, les paramètres de quantification de la matrice B en mode de quantification par canal peuvent être lus via l'interface rknn\_matmul\_get\_quant\_params. La définition de la structure des données rknn\_quant\_params est présentée dans le tableau suivant:

<!-- source: EN PDF p46; unit 530 -->

Tableau 3-4 rknn\_quant\_params définition de la structure

<!-- source: EN PDF p46; unit 531 -->

| État | Type de données | Descriptif |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de la matrice |
| Échelle | flotteur | La première adresse du tableau d'échelle des paramètres de quantification |
| scale\_len | nt32\_t | La longueur du tableau d'échelle des paramètres de quantification |
| zp | Le présent règlement entre en vigueur le jour suivant celui de sa publication au Journal officiel de l'Union européenne. | La première adresse du paramètre de quantification zéro\_point |
| __len | nt32\_t | La longueur du paramètre de quantification zéro\_point tableau |

<!-- source: EN PDF p46; unit 532 -->

Il existe trois méthodes de quantification de Matmul : Per-Layer, Per-Channel et Per-Group, et les paramètres de quantification sont les suivants :

<!-- source: EN PDF p46; unit 533 -->

Méthode par layer : La longueur des tableaux d'échelle et de zp est 1.

<!-- source: EN PDF p46; unit 534 -->

Méthode par canal : Les tableaux d'échelle et zp sont de longueur N.

<!-- source: EN PDF p46; unit 535 -->

Mode par groupe : La longueur des tableaux d'échelle et de zp est N\*K/group\_size, le nombre d'éléments dans chaque groupe est spécifié par groupe\_size, et les éléments du même groupe partagent les mêmes paramètres de quantification group\_size.

<!-- source: EN PDF p46; unit 536 -->

Il existe deux façons de quantifier symétrique et asymétrique, la quantisation symétrique signifie que zp est tous 0, et la quantification asymétrique signifie que zp n'est pas tous 0.

<!-- source: EN PDF p47; unit 537 -->

##### 3\.5.3.2 Multiplication de matrice de l'entrée de forme dynamique {#3532-matrix-multiplication-of-dynamic-shape-input}

<!-- source: EN PDF p47; unit 538 -->

![Figure technique originale (EN PDF p47)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p047-vector-01.webp)

<!-- source: EN PDF p47; unit 554 -->

Figure 3-7 Processus d'appel de l'API Matmul pour l'entrée de forme dynamique

<!-- source: EN PDF p47; unit 555 -->

Le débit de l'utilisation de l'API Matmul pour l'entrée de forme dynamique est montré dans la figure ci-dessus. Les différences de processus entre l'API Matmul de forme dynamique et l'API Matmul de base sont les suivantes :

<!-- source: EN PDF p47; unit 556 -->

1\. Créer un contexte : configurer le nombre de formes et les formes requises, et définir la structure rknn\_matmul\_info, qui contient des informations telles que le type de données des matrices d'entrée et de sortie, l'arrangement de données utilisé par les matrices d'entrée et de sortie, et d'autres informations. Notez que M, K et N dans le paramètre d'interface Matmul de forme dynamique rknn\_matmul\_info n'ont pas besoin d'être configurés. Ensuite, appelez l'interface rknn\_matmul\_create\_dynamic\_shape pour initialiser le contexte. Après initialisation, obtenir le

<!-- source: EN PDF p48; unit 557 -->

rknn\_matmul\_io\_attr tableau de structure, qui contient des informations de matrice d'entrée et de sortie sous toutes les configurations de forme.

<!-- source: EN PDF p48; unit 558 -->

2\. Créer une mémoire d'entrée et de sortie : d'abord obtenir la taille maximale de Tensor à partir du tableau de structure rknn\_matmul\_io\_attr, appeler l'interface rknn\_create\_mem et créer la mémoire en utilisant la taille maximale de la matrice d'entrée et de sortie de Tensor.

<!-- source: EN PDF p48; unit 559 -->

3\. Réglez la forme d'entrée : En appelant l'interface rknn\_matmul\_set\_dynamic\_shape et en passant dans le pointeur rknn\_matmul\_shape, définissez la forme utilisée dans le processus d'inférence courant.

<!-- source: EN PDF p48; unit 560 -->

4\. Définir la mémoire d'entrée et de sortie : Appeler rknn\_matmul\_set\_io\_mem pour enregistrer la matrice d'entrée remplie de données dans le contexte, et la mémoire de sortie est également enregistrée dans le contexte. Le paramètre passé rknn\_tensor\_mem\* est la mémoire d'entrée et de sortie de la taille maximale créée précédemment, et le paramètre rknn\_matmul\_tensor\_attr\* est l'information d'attribut de matrice correspondant à la forme courante.

<!-- source: EN PDF p48; unit 561 -->

#### 3\.5.4 La présentation des données pour une performance élevée {#354-the-data-layout-for-high-performance}

<!-- source: EN PDF p48; unit 562 -->

Comme le NPU est une architecture matérielle dédiée, il n'est pas le plus efficace pour lire les données de forme originales de MxK et KxN. De même, il n'est pas le plus efficace pour écrire la matrice C de la forme MxN. Les utilisateurs peuvent utiliser des méthodes spéciales d'arrangement de données pour obtenir des résultats plus efficaces pour atteindre des performances élevées. Le paramètre AC\_layout contrôle si les matrices A et C utilisent la disposition des données haute performance, et le paramètre B\_layout contrôle si la matrice B utilise la disposition des données haute performance.

<!-- source: EN PDF p48; unit 563 -->

En supposant que la forme originale de la matrice A est MxK, la matrice B est KxN et la matrice C est MxN. La présentation des données requise est la suivante :

<!-- source: EN PDF p48; unit 564 -->

1\. Si AC\_layout=RKNN\_MM\_LAYOUT\_NORM et B\_layout=RKNN\_MM\_LAYOUT\_NORM, la forme de la matrice A est [M,K], la forme de la matrice B est [K,N], et la forme de la matrice C est [M,N].

<!-- source: EN PDF p48; unit 565 -->

2\. Si AC\_layout=RKNN\_MM\_LAYOUT\_NATIVE et B\_layout=RKNN\_MM\_LAYOUT\_NATIVE, les données de haute performance des matrices A, B et C sous différents types de puces et de données sont classées dans le tableau suivant (les résultats de la division dans le tableau sont arrondis, et la partie supplémentaire est remplie de 0):

<!-- source: EN PDF p48; unit 566 -->

3\. La différence entre B\_layout=RKNN\_MM\_LAYOUT\_NORM et B\_layout=RKNN\_MM\_LAYOUT\_TP\_NORM est que l'ancienne matrice B est en forme de [K,N], et la dernière matrice B est en forme de [N,K], et cette dernière est plus efficace dans l'exécution.

<!-- source: EN PDF p49; unit 567 -->

Tableau 3-5 Formes haute performance pour matrices de plate-forme à puces individuelles A, B et C

<!-- source: EN PDF p49; unit 568 -->

| Forme | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| (int4) | non pris en charge | non pris en charge | [K/32,M,32] | [K/32,M,32] |
| B(int4) | non pris en charge | non pris en charge | [N/64,K/32,64,32]\* | [N/64,K/32,64,32] |
| C(int16) | non pris en charge | non pris en charge | [N/8,M,8] | [N/8,M,8] |
| (int8) | [K/16,M,16] | [K/8, M, 8] | [K/16,M,16] | [K/16,M,16] |
| B(int8) | [N/16,K/32,16,32] | [N/16,K/32,16,32] | [N/32,K/32,32,32]\* | [N/32,K/32,32,32] |
| C(int32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |
| A(float16) | [K/8,M,8] | [K/4,M,4] | [K/8,M,8] | [K/8,M,8] |
| B(float16) | [N/8,K/32,8,32] | [N/8,K/16,8,16] | [N/16,K/32,16,32] | [N/16,K/32,16,32] |
| C(flouage32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |

<!-- source: EN PDF p49; unit 569 -->

Remarque

<!-- source: EN PDF p49; unit 570 -->

Les données du tableau ci-dessus sont disposées dans le même type que les entrées A et B (c'est-à-dire que les données A et B sont du même type). La configuration de données haute performance de RK3576/RV1126B prend en charge les entrées de type différent, c'est-à-dire permettant à A et B d'avoir différents types de données, et dans le cas des "différents types" d'entrées, la configuration de données haute performance de B est la même que celle de B dans le cas du "même type" correspondant au type C. Par exemple, si A est du type int4, B est du type lat16, et C est du type lat32, alors la configuration de données de B est [N/16,K/32,16,32]. L'interface de "rknn\_B\_normal\_layout\_to\_native\_layout" permet de convertir la forme originale de B en une configuration haute performance.

<!-- source: EN PDF p49; unit 571 -->

En utilisant la plate-forme RK3566/RK3568 et le type de données int8 comme exemple, la relation élément de la matrice A transformée de [M,K] à [K/8,M,8] est comme indiqué dans la figure ci-dessous:

<!-- source: EN PDF p50; unit 572 -->

![Figure technique originale (EN PDF p50)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p050-vector-01.webp)

<!-- source: EN PDF p50; unit 581 -->

Figure 3-8 Diagramme de correspondance des éléments de la matrice de type int8 A transformée de [M,K] à [K/8,M,8]

<!-- source: EN PDF p50; unit 582 -->

Les données correspondant à l'élément (i, j)-ème de la matrice A sont Di, j. L'image de gauche est une matrice avec forme=[M,K], et chaque sous-matrice de l'image de droite a forme=[M,8], de haut en bas, avec le nombre de sous-matrices K/8 au total.

<!-- source: EN PDF p50; unit 583 -->

Le code exemple pour convertir la matrice A ou C de forme originale à forme haute performance est le suivant:

<!-- source: EN PDF p50; unit 584 -->

```text
template <typename Ti, typename To>
void norm_layout_to_perf_layout(Ti *src, To *dst, int32_t M, int32_t K, int32_t subK)
{
  int outter_size = (int)std::ceil(K * 1.0f / subK);
  for (int i = 0; i < outter_size; i++)
  {
    for (int m = 0; m < M; m++)
    {
      for (int j = 0; j < subK; j++)
      {
        int ki = i * subK + j;
        if (ki >= K)
        {
          dst[i * M * subK + m * subK + j] = 0;
        }
        else
        {
          dst[i * M * subK + m * subK + j] = src[m * K + ki];
        }
      }
    }
  }
}
```

<!-- source: EN PDF p51; unit 586 -->

Sur la base de la plate-forme RK3566/RK3568, la correspondance des éléments de la matrice B du type de données int8 transformée de [K, N] à [N/16, K/32, 16, 32] est représentée dans la figure ci-dessous:

<!-- source: EN PDF p51; unit 587 -->

![Figure technique originale (EN PDF p51)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p051-vector-01.webp)

<!-- source: EN PDF p51; unit 595 -->

Figure 3-9 Diagramme de correspondance des éléments de la matrice de type int8 B transformée de [K, N] à [N/16, K/32, 16, 32]

<!-- source: EN PDF p51; unit 596 -->

Les données correspondant à l'élément (i, j) de la matrice B sont Di, j. L'image de gauche est une matrice avec forme=[K, N], et chaque petit cube de l'image de droite a forme=[K/32,16,32]. Il y a N/16 au total de haut en bas.

<!-- source: EN PDF p51; unit 597 -->

Le code exemple pour convertir la matrice B de sa forme originale à une forme haute performance est le suivant:

<!-- source: EN PDF p51; unit 598 -->

```text
template <typename Ti, typename To>
void norm_layout_to_native_layout(Ti *src, To *dst, int32_t K, int32_t N, int32_t subN, int32_t subK)
{
  int N_remain = (int)std::ceil(N * 1.0f / subN);
  int K_remain = (int)std::ceil(K * 1.0f / subK);
  for (int i = 0; i < N_remain; i++)
  {
    for (int j = 0; j < K_remain; j++)
    {
      for (int n = 0; n < subN; n++)
      {
        int ni = i * subN + n;
        for (int k = 0; k < subK; k++)
        {
          int ki = j * subK + k;
          if (ki < K && ni < N)
          {
            dst[((i * K_remain + j) * subN + n) * subK + k] = src[ki * N + ni];
          }
          else
          {
            dst[((i * K_remain + j) * subN + n) * subK + k] = 0;
          }
        }
      }
    }
  }
}
```

<!-- source: EN PDF p52; unit 600 -->

Remarque

<!-- source: EN PDF p52; unit 601 -->

Le code d'exemple complet de l'API Matmul peut être vu par ce lien. https://github.com/airockchip/rknn-toolkit2/tre e/master/rknpu2/examples/rknn\_matmul\_api\_demo

<!-- source: EN PDF p52; unit 602 -->

##### 3\.5.4.1 Restrictions concernant les spécifications des matrices {#3541-matrix-specification-restrictions}

<!-- source: EN PDF p52; unit 603 -->

L'API Matmul est une architecture matérielle basée sur le NPU et est soumise aux spécifications matérielles.Il y a les limites suivantes sur les paramètres:

<!-- source: EN PDF p52; unit 604 -->

Les systèmes AC\_layout et B\_layout peuvent être configurés indépendamment. RKNN\_MM\_LAYOUT\_NORM ou RKNN\_MM\_LAYOUT\_TP\_NORM sont supportés sur les plateformes AC\_layout et B\_layout sur toutes les plateformes matérielles, et RKNN\_MM\_LAYOUT\_TP\_NORM sont supportés sur toutes les plateformes sauf la plateforme RK3566/RK3568.

<!-- source: EN PDF p52; unit 605 -->

L'interface MATMUL prend en charge une variété de largeurs de bits de données d'entrée et de sortie, et les types de données matricielles supportés par chaque plateforme sont combinés dans le tableau suivant:

<!-- source: EN PDF p52; unit 606 -->

Tableau 3-6 Types de données des matrices A, B et C supportées par l'interface Matmul

<!-- source: EN PDF p52; unit 607 -->

| Numéro de série | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| 1 | La Commission a adopté une décision concernant la mise en œuvre de l'article 10 du règlement (CE) no 795/2008. | La Commission a adopté une décision concernant la mise en œuvre de l'article 10 du règlement (CE) no 795/2008. | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT16 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT16 |
| 2 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 |
| 3 |  |  | La Commission a adopté une décision concernant la mise en œuvre de l'article 10 du règlement (CE) no 795/2008. | La Commission a adopté une décision concernant la mise en œuvre de l'article 10 du règlement (CE) no 795/2008. |
| 4 |  |  | RKNN\_FLOAT16\_MM\_INT8\_TO\_FLOAT32 | La Commission a adopté une décision concernant la mise en œuvre de l'article 8, paragraphe 1, du règlement (CE) no 795/2008. |
| 5 |  |  | RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT16 | RKNN\_INT8\_MM\_INT8\_TO\_INT8 |
| 6 |  |  | Les données de la base de données sont disponibles sur le site Web de l'OMPI. | La Commission a décidé de ne pas modifier le règlement (CE) no 796/2008 du Conseil du 21 décembre 2008 relatif à la mise en œuvre de l'article 85, paragraphe 2, du traité sur le fonctionnement de l'Union européenne. |
| 7 |  |  | La Commission a décidé de ne pas modifier la directive sur les produits chimiques. |  |

<!-- source: EN PDF p52; unit 608 -->

Le format de point flottant float16 suit la norme IEEE-754. Veuillez vous référer au format spécifique IEEE-754 moitié

<!-- source: EN PDF p53; unit 609 -->

Les dimensions des restrictions pour K et N sont les suivantes:

<!-- source: EN PDF p53; unit 610 -->

Tableau 3-7 Limites de taille de K et de N pour chaque plateforme de puce

<!-- source: EN PDF p53; unit 611 -->

|  | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| K limite de taille (int4) | non pris en charge | non pris en charge | \* | 32 aligné |
| K limite de taille (int8) | K &lt;= 10240 et K mod 32 = 0 | K &lt;= 10240 et K mod 32 = 0 | 32 aligné | 32 aligné |
| Limite de calibre K (float16) | K &lt;= 10240 et K mod 32 = 0 | K &lt;= 10240 et K mod 32 = 0 | 32 aligné | 32 aligné |
| Limite de taille de l'azote (int4) | non pris en charge | non pris en charge | \* | N &lt;= 8192 et N mod 64 = 0 |
| N limite de taille (int8) | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 32 = 0 | N &lt;= 4096 et N mod 32 = 0 |
| N limite de taille (float16) | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 32 = 0 | N &lt;= 4096 et N mod 32 = 0 |

<!-- source: EN PDF p53; unit 612 -->

Remarque

<!-- source: EN PDF p53; unit 613 -->

\* indique que les limites de taille et d'alignement sont les mêmes que celles de B correspondant au type de données A sur la même plateforme. Par exemple, la combinaison RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT32 type B a les mêmes limites de taille et d'alignement que la combinaison RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32.

<!-- source: EN PDF p53; unit 614 -->

pour RK3588:

<!-- source: EN PDF p53; unit 615 -->

lorsque K &gt; 8192, les données B seront divisées en segments T.

<!-- source: EN PDF p53; unit 616 -->

```text
int T = std::ceil(K / 8192);
```

<!-- source: EN PDF p53; unit 617 -->

Par exemple : mise en page normale -&gt; mise en page native K = 20488, N = 4096, T = 3, les données seront divisées en 3 segments.

<!-- source: EN PDF p53; unit 618 -->

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

<!-- source: EN PDF p53; unit 619 -->

La forme de K,N pendant la conversion,

<!-- source: EN PDF p53; unit 620 -->

```text
                     (8196, 4096) (4096 / subN, 8196 / subK, subN, subK)
 (K, N) = (20488, 4096)->(8196, 4096)->(4096 / subN, 8196 / subK, subN, subK)
         normal layout (4096, 4096) (4096 / subN, 4096 / subK, subN, subK)
                   T normal layout T native layout
```

<!-- source: EN PDF p54; unit 621 -->

Il est recommandé d'utiliser l'interface rknn\_B\_normal\_layout\_to\_native\_layout pour la conversion directe des données.

<!-- source: EN PDF p54; unit 622 -->

pour RK3576/RV1126B:

<!-- source: EN PDF p54; unit 623 -->

lorsque K &gt; 4096, les données B seront divisées en segments T.

<!-- source: EN PDF p54; unit 624 -->

```text
int T = std::ceil(K / 4096);
```

<!-- source: EN PDF p54; unit 625 -->

Par exemple : mise en page normale -&gt; mise en page native K = 10240, N = 2048, T = 3, les données seront divisées en 3 segments.

<!-- source: EN PDF p54; unit 626 -->

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

<!-- source: EN PDF p54; unit 627 -->

La forme de K,N pendant la conversion,

<!-- source: EN PDF p54; unit 628 -->

```text
                        (4096, 2048) (2048 / subN, 4096 / subK, subN, subK)
(K, N) = (10240, 2048) -> (4096, 2048) -> (2048 / subN, 4096 / subK, subN, subK)
        normal layout (2048, 2048) (2048 / subN, 2048 / subK, subN, subK)
                     T normal layout T native layout
```

<!-- source: EN PDF p54; unit 629 -->

Il est recommandé d'utiliser l'interface rknn\_B\_normal\_layout\_to\_native\_layout pour la conversion directe des données.

<!-- source: EN PDF p54; unit 630 -->

## 4 Exemple {#4-example}

<!-- source: EN PDF p54; unit 631 -->

RKNN fournit des exemples de différents modèles, y compris MobileNet, YOLOv5, etc. Le projet de code est situé dans le répertoire https://github.com/airockchip/rknn\_model\_zoo/tree/main/examples.

<!-- source: EN PDF p54; unit 632 -->

Les opérations suivantes prennent comme exemples les plateformes Linux RK3588, Ubuntu22.04 et Python3.8 dans l'environnement de Coda. Pour l'installation de l'environnement de développement, veuillez consulter le chapitre 2. Pour le processus de déploiement d'autres plateformes, veuillez consulter &lt;Rockchip\_RKNPU\_Quick\_Start\_RKNN\_SDK&gt;.

<!-- source: EN PDF p54; unit 633 -->

### 4\.1 Exemple de déploiement du modèle: MobileNet {#41-model-deployment-example-mobilenet}

<!-- source: EN PDF p54; unit 634 -->

Ce chapitre prend comme exemple le déploiement de modèles MobileNet pour présenter comment commencer rapidement avec la conversion de modèles, le fonctionnement de modèles avec la carte, l'évaluation de modèles et le déploiement de modèles.

<!-- source: EN PDF p54; unit 635 -->

#### 4\.1.1 Conversion du modèle {#411-model-conversion}

<!-- source: EN PDF p54; unit 636 -->

1\. Passez au répertoire rknn\_model\_zoo/examples/mobilenet/python :

<!-- source: EN PDF p54; unit 637 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p54; unit 638 -->

2\. Exécuter la conversion du modèle et effectuer l'inférence d'image:

<!-- source: EN PDF p54; unit 639 -->

```text
python mobilenet.py --model ../model/mobilenetv2-12.onnx --target rk3588
```

<!-- source: EN PDF p54; unit 640 -->

Après l'exécution de cette commande, le modèle effectuera une inférence sur le simulateur d'ordinateur. Le modèle converti est enregistré par défaut au chemin rknn\_model\_zoo/examples/mobilenet/model/mobilenet\_v2.rknn.

<!-- source: EN PDF p55; unit 641 -->

#### 4\.1.2 Modèle en cours d'exécution avec dispositif {#412-model-running-with-device}

<!-- source: EN PDF p55; unit 642 -->

1\. Passez au répertoire rknn\_model\_zoo/examples/mobilenet/python :

<!-- source: EN PDF p55; unit 643 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p55; unit 644 -->

2\. Exécutez le modèle sur l'appareil:

<!-- source: EN PDF p55; unit 645 -->

```text
python mobilenet.py --target rk3588 --npu_device_test
```

<!-- source: EN PDF p55; unit 646 -->

Après avoir exécuté cette commande, le modèle effectue une inférence sur le périphérique.

<!-- source: EN PDF p55; unit 647 -->

La sortie est la suivante :

<!-- source: EN PDF p55; unit 648 -->

```text
-----TOP 5-----
[494] score=0.99 class="n03017168 chime, bell, gong"
[469] score=0.00 class="n02939185 caldron, cauldron"
[653] score=0.00 class="n03764736 milk can"
[747] score=0.00 class="n04023962 punching bag, punch bag, punching ball, punchball"
[505] score=0.00 class="n03063689 coffeepot"
```

<!-- source: EN PDF p55; unit 649 -->

#### 4\.1.3 Évaluation du modèle {#413-model-evaluation}

<!-- source: EN PDF p55; unit 650 -->

RKNN fournit une évaluation de la précision (simulateur et sur le dispositif), une évaluation longue et des fonctions d'évaluation de la mémoire pour faciliter l'optimisation et le déploiement des modèles RKNN.

<!-- source: EN PDF p55; unit 651 -->

##### 4\.1.3.1 Évaluation de l'exactitude {#4131-accuracy-evaluation}

<!-- source: EN PDF p55; unit 652 -->

1\. Passez au répertoire rknn\_model\_zoo/examples/mobilenet/python :

<!-- source: EN PDF p55; unit 653 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p55; unit 654 -->

2\. Effectuer une analyse de précision du modèle :

<!-- source: EN PDF p55; unit 655 -->

```text
python mobilenet.py --target rk3588 --accuracy_analysis --npu_device_test
```

<!-- source: EN PDF p55; unit 656 -->

Les résultats de l'analyse de précision du modèle sont les suivants :

<!-- source: EN PDF p55; unit 657 -->

```text
# simulator_error: calculate the output error of each layer of the simulator (compared to the 'golden' value).
# entire: output error of each layer between 'golden' and 'simulator', these errors will accumulate layer by layer.
# single: single-layer output error between 'golden' and 'simulator', can better reflect the single-layer accuracy of the simulator.
layer_name simulator_error
                  entire single
                cos euc cos euc
---------------------------------------------------------------
...
[Conv] 464 0.99202 | 4.1079 0.99998 | 0.1981
[Conv] output_conv 0.99308 | 13.235 0.99992 | 1.4133
[Reshape] output_int8 0.99308 | 13.235 0.99993 | 1.3043
[exDataConvert] output 0.99308 | 13.235 0.99993 | 1.3043

# runtime_error: calculate the output error of each layer of the runtime.
# entire: output error of each layer between 'golden' and 'runtime', these errors will accumulate layer by layer.
# single_sim: single-layer output error between 'simulator' and 'runtime', can better reflect the single-layer accuracy of runtime.
layer_name runtime_error
                  entire single_sim
                cos euc cos euc
---------------------------------------------------------------
...
[Conv] 464 0.99210 | 4.2718 1.00000 | 0.0
[Conv] output_conv 0.99203 | 14.847 1.00000 | 0.2007
[Reshape] output_int8
[exDataConvert] output 0.99203 | 14.847 1.00000 | 0.0
```

<!-- source: EN PDF p56; unit 659 -->

##### 4\.1.3.2 Évaluation longue {#4132-time-consuming-evaluation}

<!-- source: EN PDF p56; unit 660 -->

1\. Passez au répertoire rknn\_model\_zoo/examples/mobilenet/python :

<!-- source: EN PDF p56; unit 661 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p56; unit 662 -->

2\. Effectuer une évaluation du modèle qui prend beaucoup de temps :

<!-- source: EN PDF p56; unit 663 -->

```text
python mobilenet.py --target rk3588 --eval_perf
```

<!-- source: EN PDF p56; unit 664 -->

Les résultats obtenus grâce à l'évaluation du modèle sont les suivants :

<!-- source: EN PDF p56; unit 665 -->

```text
---------------------------------------------------------------
    Network Layer Information Table
---------------------------------------------------------------
ID OpType DataType Target Time(us) ...
---------------------------------------------------------------
1 InputOperator UINT8 CPU 17
2 ConvClip UINT8 NPU 331
3 ConvClip INT8 NPU 429
4 Conv INT8 NPU 292
....
55 Conv INT8 NPU 374
56 Reshape INT8 CPU 61
57 OutputOperator INT8 CPU 11
---------------------------------------------------------------
Total Operator Elapsed Per Frame Time(us): 12631
Total Memory Read/Write Per Frame Size(KB): 10563
---------------------------------------------------------------

---------------------------------------------------------------
    Operator Time Consuming Ranking Table
---------------------------------------------------------------
OpType CallNumber ... NPUTime(us) TotalTime(us) TimeRatio(%)
---------------------------------------------------------------
ConvClip 35 8436 8436 66.79%
Conv 9 2093 2093 16.57%
ConvAdd 10 2013 2013 15.94%
Reshape 1 0 61 0.48%
InputOperator 1 0 17 0.13%
OutputOperator 1 0 11 0.09%
---------------------------------------------------------------
```

<!-- source: EN PDF p57; unit 667 -->

##### 4\1.3.3 Évaluation de la mémoire {#4133-memory-evaluation}

<!-- source: EN PDF p57; unit 668 -->

1\. Passez au répertoire rknn\_model\_zoo/examples/mobilenet/python :

<!-- source: EN PDF p57; unit 669 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p57; unit 670 -->

2\. Effectuer une évaluation de la mémoire du modèle :

<!-- source: EN PDF p57; unit 671 -->

```text
python mobilenet.py --target rk3588 --eval_memory
```

<!-- source: EN PDF p57; unit 672 -->

Les résultats de l'évaluation de la mémoire du modèle sont les suivants :

<!-- source: EN PDF p57; unit 673 -->

```text
---------------------------------------------------------------
    Network Layer Information Table
---------------------------------------------------------------
ID OpType DataType Target Time(us) ...
---------------------------------------------------------------
1 InputOperator UINT8 CPU 17
2 ConvClip UINT8 NPU 331
3 ConvClip INT8 NPU 429
4 Conv INT8 NPU 292
....
55 Conv INT8 NPU 374
56 Reshape INT8 CPU 61
57 OutputOperator INT8 CPU 11
---------------------------------------------------------------
Total Operator Elapsed Per Frame Time(us): 12631
Total Memory Read/Write Per Frame Size(KB): 10563
---------------------------------------------------------------

---------------------------------------------------------------
    Operator Time Consuming Ranking Table
---------------------------------------------------------------
OpType CallNumber ... NPUTime(us) TotalTime(us) TimeRatio(%)
---------------------------------------------------------------
ConvClip 35 8436 8436 66.79%
Conv 9 2093 2093 16.57%
ConvAdd 10 2013 2013 15.94%
Reshape 1 0 61 0.48%
InputOperator 1 0 17 0.13%
OutputOperator 1 0 11 0.09%
---------------------------------------------------------------
```

<!-- source: EN PDF p57; unit 674 -->

#### 4\.1.4 Déploiement du modèle sur le périphérique {#414-model-deployment-on-the-device}

<!-- source: EN PDF p57; unit 675 -->

1\. Spécifiez le chemin de compilateur croisé de gcc dans le script build-linsx.sh sous le projet rknn\_model\_zoo:

<!-- source: EN PDF p57; unit 676 -->

```text
GCC_COMPILER=~/opts/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu
```

<!-- source: EN PDF p57; unit 677 -->

Pour plus d'informations sur la façon de télécharger et d'installer le compilateur croisé gcc, veuillez consulter &lt;Rockchip\_RKNPU\_Quick\_Start\_RKNN\_SDK&gt;.

<!-- source: EN PDF p58; unit 678 -->

2\. Compilation

<!-- source: EN PDF p58; unit 679 -->

```text
cd rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d mobilenet
```

<!-- source: EN PDF p58; unit 680 -->

3\. Poussez le fichier exécutable sur le tableau :

<!-- source: EN PDF p58; unit 681 -->

```text
adb push install/rk3588_linux_aarch64/rknn_mobilenet_demo /userdata/
```

<!-- source: EN PDF p58; unit 682 -->

4\. Exécutez le modèle sur l'appareil:

<!-- source: EN PDF p58; unit 683 -->

```text
adb shell

cd /userdata/rknn_mobilenet_demo
export LD_LIBRARY_PATH=./lib
./rknn_mobilenet_demo model/mobilenet_v2.rknn model/bell.jpg
```

<!-- source: EN PDF p58; unit 684 -->

La sortie est la suivante :

<!-- source: EN PDF p58; unit 685 -->

```text
-----TOP 5-----
[494] score=0.993227 class=n03017168 chime, bell, gong
[469] score=0.002560 class=n02939185 caldron, cauldron
[747] score=0.000466 class=n04023962 punching bag, punch bag, punching ball, punchball
[792] score=0.000466 class=n04208210 shovel
[618] score=0.000405 class=n03633091 ladle
```

<!-- source: EN PDF p58; unit 686 -->

### 4\.2 Exemple de déploiement du modèle : YOLOV5 {#42-model-deployment-example-yolov5}

<!-- source: EN PDF p58; unit 687 -->

#### 4\.2.1 Conversion du modèle {#421-model-conversion}

<!-- source: EN PDF p58; unit 688 -->

1\. Télécharger le modèle.

<!-- source: EN PDF p58; unit 689 -->

```text
cd rknn_model_zoo/examples/yolov5/model
./download_model.sh
```

<!-- source: EN PDF p58; unit 690 -->

2\. Effectuer la conversion du modèle :

<!-- source: EN PDF p58; unit 691 -->

```text
cd rknn_model_zoo/examples/yolov5/python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5.rknn
```

<!-- source: EN PDF p58; unit 692 -->

Le chemin de sauvegarde du modèle converti est rknn\_model\_zoo/examples/yolov5/model/yolov5.rknn.

<!-- source: EN PDF p58; unit 693 -->

#### 4\.2.2 Modèle en cours d'exécution avec dispositif {#422-model-running-with-device}

<!-- source: EN PDF p58; unit 694 -->

1\. Passez au répertoire rknn\_model\_zoo/examples/yolov5/python :

<!-- source: EN PDF p58; unit 695 -->

```text
cd rknn_model_zoo/examples/yolov5/python
```

<!-- source: EN PDF p58; unit 696 -->

2\. Exécutez le modèle sur l'appareil:

<!-- source: EN PDF p58; unit 697 -->

```text
python yolov5.py --model_path ../model/yolov5.rknn --target rk3588 --img_show
```

<!-- source: EN PDF p59; unit 698 -->

L'image d'entrée par défaut est model/bus.jpg, et l'image de résultat est la suivante :

<!-- source: EN PDF p59; unit 699 -->

![Figure 4-1 Image de sortie RKNN de la démo python](/docs/rockchip-rknn-sdk-user-guide/assets/en-p059-figure-01.webp)

<!-- source: EN PDF p59; unit 700 -->

Figure 4-1 Image de sortie RKNN de la démo python

<!-- source: EN PDF p59; unit 701 -->

#### 4\.2.3 Déploiement du modèle sur l'appareil {#423-model-deployment-on-the-device}

<!-- source: EN PDF p59; unit 702 -->

1\. Spécifiez le chemin de compilateur croisé de gcc dans le script build-linsx.sh sous le projet rknn\_model\_zoo:

<!-- source: EN PDF p59; unit 703 -->

```text
GCC_COMPILER=~/opts/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu
```

<!-- source: EN PDF p59; unit 704 -->

Pour plus d'informations sur la façon de télécharger et d'installer le compilateur croisé gcc, veuillez consulter &lt;Rockchip\_RKNPU\_Quick\_Start\_RKNN\_SDK&gt;.

<!-- source: EN PDF p59; unit 705 -->

2\. Compilation:

<!-- source: EN PDF p59; unit 706 -->

```text
cd rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d yolov5
```

<!-- source: EN PDF p59; unit 707 -->

3\. Poussez le fichier exécutable sur le périphérique :

<!-- source: EN PDF p59; unit 708 -->

```text
adb push install/rk3588_linux_aarch64/rknn_yolov5_demo /userdata/
```

<!-- source: EN PDF p60; unit 709 -->

4\. Exécutez le modèle sur l'appareil:

<!-- source: EN PDF p60; unit 710 -->

```text
adb shell
cd userdata/rknn_yolov5_demo
export LD_LIBRARY_PATH=./lib
./rknn_yolov5_demo model/yolov5.rknn model/bus.jpg
```

<!-- source: EN PDF p60; unit 711 -->

5\. Tirez-le de l'extrémité du tableau et voyez-le localement. Dans le terminal de l'ordinateur local, exécutez la commande suivante :

<!-- source: EN PDF p60; unit 712 -->

```text
adb pull /userdata/rknn_yolov5_demo/out.png .
```

<!-- source: EN PDF p60; unit 713 -->

L'image de sortie est la suivante:

<!-- source: EN PDF p60; unit 714 -->

![Figure 4-2 Image de sortie RKNN de la démo C](/docs/rockchip-rknn-sdk-user-guide/assets/en-p060-figure-01.webp)

<!-- source: EN PDF p60; unit 715 -->

Figure 4-2 Image de sortie RKNN de la démo C

<!-- source: EN PDF p61; unit 716 -->

## 5 RKNN Instructions avancées {#5-rknn-advanced-instructions}

<!-- source: EN PDF p61; unit 717 -->

### 5\.1 Formats de données {#51-data-formats}

<!-- source: EN PDF p61; unit 718 -->

Actuellement, il existe quatre formats de données de RKNN : NHWC, NCHW, NC1HWC2 et UNDEFINE. Le format des données du NHWC et du NCHW est un format commun de données pour l'apprentissage profond, donc ne fournira pas d'explications supplémentaires. Ce chapitre se concentre sur le stockage et la conversion du format de données NC1HWC2 dédié au matériel RKNPU.

<!-- source: EN PDF p61; unit 719 -->

![Figure 5-1 Format et stockage des données RKNPU NC1HWC2](/docs/rockchip-rknn-sdk-user-guide/assets/en-p061-figure-01.webp)

<!-- source: EN PDF p61; unit 720 -->

Figure 5-1 Format et stockage des données RKNPU NC1HWC2

<!-- source: EN PDF p61; unit 721 -->

Comme le montre la figure 5-1, le nombre 0 représente le stockage du bloc de données C2, où C2 est déterminé par la plate-forme. Les contraintes de règle de C2 sur différentes plates-formes matérielles RKNPU sont comme le montre le tableau 5-1, et C1 est la valeur arrondie de C/C2. L'ordre de stockage des données NC1HWC2 est conforme à l'ordre de croissance numérique dans la figure 5-1. Les données de 0-15 sont stockées d'abord, puis les données de 16-31 sont stockées. Prenons comme exemple la plate-forme RK3568 correspondante NC1HWC2 (1, 2, 4, 4, 8) lorsque les données de caractéristique int8 sont (1, 13, 4, 4). Dans ce cas, C2 est 8, C1 est 2. Et pour le bloc de données C2 de 16-31, seules les cinq premières données de chaque bloc de données C2 correspondant sont valides, les trois autres données sont des données supplémentaires alignées non valides.

<!-- source: EN PDF p61; unit 722 -->

Tableau 5-1 C2 sur différentes plates-formes matérielles RKNPU

<!-- source: EN PDF p61; unit 723 -->

|  | RV1103/RV1106 | RV1103B/RV1106B | RK2118 | RK3562 | RK3566/RK3568 | RK3576/RK3588/RV1126B |
| --- | --- | --- | --- | --- | --- | --- |
| Int8 | 16 | 8 | / | 16 | 8 | 16 |
| flotteur16 | 8 | / | 4 | 8 | 4 | 8 |

<!-- source: EN PDF p61; unit 724 -->

Ensuite, nous allons introduire le processus de conversion des données NC1HWC2 en formats NCHW et NHWC en mémoire. Prenons la plateforme RK3568 comme exemple, selon les exigences d'alignement précédentes, le NC1HWC2 correspondant est (1, 2, 2, 2, 8) lorsque les données de fonction int8 sont (1, 13, 2, 2). Le stockage de NC1HWC2 est comme indiqué dans la figure ci-dessous, où les parties rouges sont des données supplémentaires alignées invalides.

<!-- source: EN PDF p62; unit 725 -->

![Figure 5-2 Extension de l'arrangement de données NC1HWC2](/docs/rockchip-rknn-sdk-user-guide/assets/en-p062-figure-01.webp)

<!-- source: EN PDF p62; unit 726 -->

Figure 5-2 Extension de l'arrangement de données NC1HWC2

<!-- source: EN PDF p62; unit 727 -->

Enlever les données invalides et convertir en NCHW, c'est-à-dire (1, 13, 2, 2) les données de format qui sont disposées dans la mémoire comme suit:

<!-- source: EN PDF p62; unit 728 -->

![Figure 5-3 Mise en page des NCHW](/docs/rockchip-rknn-sdk-user-guide/assets/en-p062-figure-02.webp)

<!-- source: EN PDF p62; unit 729 -->

Figure 5-3 Mise en page des NCHW

<!-- source: EN PDF p62; unit 730 -->

Enlever les données invalides et les convertir en NHWC, c'est-à-dire (1, 2, 2, 13) des données de format qui sont disposées dans la mémoire comme suit:

<!-- source: EN PDF p63; unit 731 -->

![Figure 5-4 Mise en page des NHWC](/docs/rockchip-rknn-sdk-user-guide/assets/en-p063-figure-01.webp)

<!-- source: EN PDF p63; unit 732 -->

Figure 5-4 Mise en page des NHWC

<!-- source: EN PDF p63; unit 733 -->

Le code de l'échantillon pour la conversion est le suivant:

<!-- source: EN PDF p63; unit 734 -->

1\.NC1HWC2 en NCHW: Convertir NC1HWC2 avec le format de données int8 en NCHW avec les données int8

<!-- source: EN PDF p63; unit 735 -->

```text
/*
 *src: represents the address of NC1HWC2 tensor
 *dst: represents the address of the NCHW tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NCHW
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NCHW(const int8_t* src, int8_t* dst, int* dims, int channel, int h, int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int c = 0; c < channel; ++c) {
    int plane = c / C2;
    const int8_t* src_c = plane * hw_src * C2 + src;
    int offset = c % C2;
    for (int cur_h = 0; cur_h < h; ++cur_h)
      for (int cur_w = 0; cur_w < w; ++cur_w) {
      int cur_hw = cur_h * w + cur_w;
      dst[c * hw_dst + cur_h * w + cur_w] = src_c[C2 * cur_hw + offset];
      }
    }
  }

  return 0;
}
```

<!-- source: EN PDF p63; unit 736 -->

2\.NC1HWC2 en NHWC: Convertir NC1HWC2 avec le format de données int8 en NHWC avec les données int8

<!-- source: EN PDF p63; unit 737 -->

```text
/*
 *src: represents the address of NC1HWC2 tensor
 *dst: represents the address of the NCHW tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NCHW
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NHWC(const int8_t* src, int8_t* dst, int* dims, int channel, int h, int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int cur_h = 0; cur_h < h; ++cur_h) {
      for (int cur_w = 0; cur_w < w; ++cur_w) {
        int cur_hw = cur_h * dims[3] + cur_w;
        for (int c = 0; c < channel; ++c) {
          int plane = c / C2;
          const auto* src_c = plane * hw_src * C2 + src;
          int offset = c % C2;
          dst[cur_h * w * channel + cur_w * channel + c] = src_c[C2 * cur_hw + offset];
        }
      }
    }
  }
  return 0;
}
```

<!-- source: EN PDF p64; unit 739 -->

### 5\.2 Interface RKNN temps d'exécution zéro-copie {#52-rknn-runtime-zero-copy-interface}

<!-- source: EN PDF p64; unit 740 -->

#### 5\.2.1 Introduction au zéro-copie {#521-zero-copy-introduction}

<!-- source: EN PDF p64; unit 741 -->

Il existe deux groupes d'API qui peuvent être utilisés sur RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B, à savoir l'interface générale de l'API et l'interface de l'API à copie zéro, mais RV1103/RV1103B/RV1106/RV1106B ne prend en charge que l'interface de l'API à copie zéro. Pour un code exemple de copie zéro, veuillez consulter le répertoire examples/rknn\_zero\_copy dans le cadre du projet rknpu2. Pour des informations détaillées et une bibliothèque de codes de rknpu2, veuillez consulter le lien: https://github. com/airockchip/rknn-toolkit2/tree/master/rknpu2.

<!-- source: EN PDF p64; unit 742 -->

Lorsqu'on introduit le modèle RKNN, les données originales doivent passer par trois processus majeurs : le traitement d'entrée, le modèle de fonctionnement NPU et le traitement de sortie. Actuellement, selon différents formats d'entrée et méthodes de quantification du modèle, il y a deux processus de traitement dans l'interface : API générale et API à copie zéro, comme le montre

<!-- source: EN PDF p64; unit 743 -->

La principale différence entre les deux API est que chaque fois que l'interface générale met à jour les données du cadre, les données attribuées de l'extérieur doivent être copiées dans la mémoire d'entrée du NPU pendant l'exécution, tandis que l'interface de la copie zéro utilise directement la mémoire préallotée (y compris la mémoire créée par le NPU ou un autre cadre, comme DRM), réduisant le coût de la copie de la mémoire, une meilleure performance et moins de bande passante. Lorsque les données d'entrée de l'utilisateur n'ont qu'une adresse virtuelle, seule l'interface générale de l'API peut être utilisée; lorsque les données d'entrée de l'utilisateur ont une adresse physique ou fd, les deux ensembles d'interfaces peuvent être utilisés. L'interface générale API et l'interface de l'API à copie zéro ne peuvent pas être appelées ensemble.

<!-- source: EN PDF p65; unit 744 -->

![Figure 5-5 Flux de traitement des données de l'API générale](/docs/rockchip-rknn-sdk-user-guide/assets/en-p065-figure-01.webp)

<!-- source: EN PDF p65; unit 745 -->

Figure 5-5 Flux de traitement des données de l'API générale

<!-- source: EN PDF p65; unit 746 -->

![Figure 5-6 Débit de traitement des données de l'API à copie zéro](/docs/rockchip-rknn-sdk-user-guide/assets/en-p065-figure-02.webp)

<!-- source: EN PDF p65; unit 747 -->

Figure 5-6 Débit de traitement des données de l'API à copie zéro

<!-- source: EN PDF p65; unit 748 -->

API générale

<!-- source: EN PDF p65; unit 749 -->

Le flux de traitement de l'API générale est illustré à la figure 5-5. La normalisation, la quantification, la conversion des formats de données et la déquantisation des données sont effectuées sur le processeur, sauf pour l'inférence du modèle qui fonctionne sur le NPU (Lorsque les exigences d'alignement pour l'entrée à copie zéro sont satisfaites, la normalisation et la quantisation seront effectuées sur le processeur, mais les données d'entrée doivent encore être copiées dans le tampon d'entrée du modèle à l'aide du processeur).

<!-- source: EN PDF p65; unit 750 -->

API de copie zéro

<!-- source: EN PDF p65; unit 751 -->

Le flux de traitement de l'API à copie zéro est illustré à la figure 5-6. Le flux de traitement des données de l'API générale est optimisé. La normalisation, la quantification et l'inférence du modèle de l'API à copie zéro sont toutes exécutées sur le NPU. Le format de sortie et le processus de déquantisation des données sont exécutés sur le CPU ou le NPU. L'API à copie zéro traitera le flux de données d'entrée plus efficacement que l'API générale.

<!-- source: EN PDF p65; unit 752 -->

Les conditions du scénario de la copie à zéro sont indiquées dans le tableau suivant:

<!-- source: EN PDF p65; unit 753 -->

Tableau 5-2 Exigences relatives à l'alignement des entrées de zéro-copie

<!-- source: EN PDF p65; unit 754 -->

| Dimensions d'entrée | Exigences relatives à l'alignement des entrées |  |
| --- | --- | --- |
|  | RV1103B/RV1106B/RK3566/RK3568 | RV1103/RV1106/RV1126B/RK3562/RK3576/RK3588 |
| 4 dimensions, le nombre de canaux est 1, 3, 4 | Largeur alignée de 8 octets | Largeur alignée de 16 octets |
| Pas 4 dimensions | Taille totale alignée sur 8 octets | Taille totale alignée sur 16 octets |

<!-- source: EN PDF p66; unit 755 -->

#### 5\.2.2 C Processus de copie zéro de l'API {#522-c-api-zero-copy-process}

<!-- source: EN PDF p66; unit 756 -->

L'interface API à copie zéro utilise la structure rknn\_tensor\_memory, il est nécessaire de créer et de définir la structure avant l'inférence, et de lire les informations de mémoire dans la structure après inférence. Selon que l'utilisateur doit attribuer la mémoire modulaire du modèle (entrée/sortie/poids/résultat interne) et la représentation de la mémoire différente (descripteur de fichier/adresse physique, etc.), il y a les trois processus d'appel à copie zéro suivants, comme le montre la figure 5-7 à la figure 5-9. La police rouge indique l'interface et la structure des données spécialement ajoutées pour la copie zéro et l'italique indique la structure des données passées entre les appels d'interface.

<!-- source: EN PDF p66; unit 757 -->

1\. La mémoire entrée/sortie est attribuée pendant l'exécution

<!-- source: EN PDF p66; unit 758 -->

![Figure 5-7 : Processus d'interface API à copie nulle (entrée/sortie attribuée en interne)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p066-figure-01.webp)

<!-- source: EN PDF p66; unit 759 -->

Figure 5-7 : Processus d'interface API à copie nulle (entrée/sortie attribuée en interne)

<!-- source: EN PDF p66; unit 760 -->

Comme le montre la figure 5-7, la mémoire d'entrée/sortie attribuée par l'exécution s'appelle rknn\_create\_mem() interface pour créer la structure rknn\_tensor\_memory, et rknn\_set\_io\_mem() définit la structure d'entrée et de sortie rknn\_tensor\_memory.

<!-- source: EN PDF p67; unit 761 -->

La structure d'information de mémoire entrée/sortie créée par l'interface rknn\_create\_mem() contient un descripteur de fichier et des adresses physiques. L'interface RGA utilise les informations de mémoire attribuées par le NPU, preprocess\_rga() représente l'interface RGA, et stream\_fd représente le tampon source d'entrée de l'interface RGA, postprocess\_cpu() représente l'implémentation CPU du postprocess.

<!-- source: EN PDF p67; unit 762 -->

2\. La mémoire entrée/sortie est attribuée à l'extérieur

<!-- source: EN PDF p67; unit 763 -->

![Figure 5-8 Interface IPA du processus à copie zéro (entrée/sortie attribuée à l'extérieur)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p067-figure-01.webp)

<!-- source: EN PDF p67; unit 764 -->

Figure 5-8 Interface IPA du processus à copie zéro (entrée/sortie attribuée à l'extérieur)

<!-- source: EN PDF p67; unit 765 -->

Comme le montre la figure 5-8, la mémoire entrée/sortie est appelée par l'allocation externe en utilisant l'interface rknn\_create\_mem\_from\_fd()/rknn\_create\_mem\_from\_phys() pour créer la structure rknn\_tensor\_memory, et rknn\_set\_io\_mem() pour définir la structure entrée et sortie rknn\_tensor\_memory, rinsh\_cache indique que l'utilisateur doit appeler l'interface associée au type de mémoire attribué pour rincer le cache de sortie.

<!-- source: EN PDF p67; unit 766 -->

3\. Entrée/sortie/poids/mémoire de tenseur interne est attribué à l'extérieur

<!-- source: EN PDF p68; unit 767 -->

![Figure 5-9 Processus d'interface API à copie nulle (entrée/sortie/poids/tenseur interne attribué à l'extérieur)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p068-figure-01.webp)

<!-- source: EN PDF p68; unit 768 -->

Figure 5-9 Processus d'interface API à copie nulle (entrée/sortie/poids/tenseur interne attribué à l'extérieur)

<!-- source: EN PDF p68; unit 769 -->

Comme le montre la figure 5-9, l'interface entrée/sortie/poids/résultat interne est attribuée de façon externe par l'intermédiaire de l'interface rknn\_create\_mem\_from\_fd()/rknn\_create\_mem\_from\_phys() pour créer la structure rknn\_tensor\_memory, et rknn\_set\_io\_mem() définit l'entrée et la sortie rknn\_tensor\_memory structure, rknn\_set\_weight\_mem()/rknn\_set\_internal\_mem() définit le poids/résultat interne rknn\_tensor\_memory structure.

<!-- source: EN PDF p69; unit 770 -->

#### 5\.2.3 Utilisation de l'API Zéro-Copier {#523-c-api-zero-copy-usage}

<!-- source: EN PDF p69; unit 771 -->

En prenant comme exemple la figure 5-6 le processus de l'interface API à copie nulle (entrée/sortie attribuée en interne), l'utilisation est la suivante :

<!-- source: EN PDF p69; unit 772 -->

rknn\_query()

<!-- source: EN PDF p69; unit 773 -->

Entrée :

<!-- source: EN PDF p69; unit 774 -->

Utilisez RKNN\_QUERY\_NATIVE\_INPUT\_ATTR pour rechercher des attributs liés (note, pas RKNN\_QUERY\_INPUT\_ATTR). Lorsque le format (ou la mise en page) demandé est différent, la façon de préprocéder est également différente. La mise en page d'entrée et le type demandé de cette manière sont l'efficacité matérielle optimale.

<!-- source: EN PDF p69; unit 775 -->

La situation d'entrée de rknn\_query() est la suivante:

<!-- source: EN PDF p69; unit 776 -->

1\. Lorsque la mise en page est RKNN\_TENSOR\_NCHW, l'entrée est généralement 4 dimensionnelle et le type de données est bool ou int64. Lors du transfert des données vers le NPU, il faut aussi les organiser au format NCHW.

<!-- source: EN PDF p69; unit 777 -->

2\. Lorsque la mise en page est RKNN\_TENSOR\_NHWC, l'entrée est généralement 4 dimensionnelle et le type de données est un des float32/float16/int8/uint8. Et le nombre de canaux d'entrée est 1, 3 ou 4. Lors du transfert de données au NPU, il doit également être organisé au format NHWC et envoyé au NPU. Il faut noter que lorsque pass\_through=1, la largeur peut devoir être alignée sur la marche, selon la valeur de w\_stride interrogée.

<!-- source: EN PDF p69; unit 778 -->

3\. Lorsque la mise en page est RKNN\_TENSOR\_NC1HWC2, l'entrée est généralement 4 dimensions et le type de données est flot16/int8. Et le nombre de canaux d'entrée n'est pas 1, 3, ou 4. Lorsque pass\_through=0, les données d'entrée sont disposées au format NHWC, et l'interface effectuera la conversion CPU de NHWC à NC1HWC2; lorsque pass\_through=1, les données d'entrée sont disposées au format NC1HWC2, et l'utilisateur doit les convertir à l'extérieur.

<!-- source: EN PDF p69; unit 779 -->

4\. Lorsque la mise en page est RKNN\_TENSOR\_UNDEFINED, l'entrée n'est généralement pas 4-dimensionnelle. Lors du transfert des données vers le NPU, il faut les transmettre au NPU selon le format d'entrée du modèle ONNX. Le NPU n'effectue aucune conversion moyenne/std.

<!-- source: EN PDF p69; unit 780 -->

Si la configuration d'entrée requise par l'utilisateur est différente de la structure rknn\_tensor\_attr obtenue par l'interface de requête, la structure rknn\_tensor\_attr peut être modifiée. Les types de données d'entrée modifiables actuellement pris en charge sont indiqués dans le tableau 5-3. Attention particulière : Si le type de données de la requête est uint8, mais que l'utilisateur veut passer en type float32, la taille de la structure rknn\_tensor\_attr doit être modifiée à quatre fois la taille originale et le type de données doit être modifié en RKNN\_TENSOR\_FLOAT32. Après modification de cette façon, l'efficacité matérielle n'est pas optimale, et le processeur sera appelé en interne dans l'interface pour effectuer la conversion de type de données.

<!-- source: EN PDF p69; unit 781 -->

Tableau 5-3 Tableau de type de données modifiables à l'entrée

<!-- source: EN PDF p69; unit 782 -->

|  | Type de données d'entrée obtenu par rknn\_query |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | Bool | Int8 | flotteur16 | Int16 | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () | Int64 |
| Type de données d'entrée modifié par l'utilisateur | Bool | Y |  |  |  |  |  |
|  | Int8 |  | Y |  |  |  |  |
|  | uint8 |  | Y | Y |  |  |  |
|  | flotteur32 |  | Y | Y |  |  |  |
|  | flotteur16 |  |  | Y |  |  |  |
|  | Int16 |  |  |  | Y |  |  |
|  | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () |  |  |  |  | Y |  |
|  | Int64 |  |  |  |  |  | Y |

<!-- source: EN PDF p70; unit 784 -->

Produit :

<!-- source: EN PDF p70; unit 785 -->

Utilisez RKNN\_QUERY\_NATIVE\_OUTPUT\_ATTR pour rechercher des attributs liés (note, pas RKNN\_QUERY\_OUTPUT\_ATTR). Lorsque le format (ou la mise en page) demandé est différent, la façon de préprocéder est également différente. La mise en page de sortie et le type demandé de cette manière sont l'efficacité matérielle optimale.

<!-- source: EN PDF p70; unit 786 -->

Lorsque la sortie est en 4 dimensions et que l'utilisateur a besoin de la sortie de mise en page NHWC, peut utiliser RKNN\_QUERY\_NATIVE\_NHWC\_OUTPUT\_ATTR pour les attributs liés à la requête. Cette façon peut directement demander la mise en page native de sortie nhwc à partir du NPU.

<!-- source: EN PDF p70; unit 787 -->

La situation de sortie de rknn\_query() est la suivante:

<!-- source: EN PDF p70; unit 788 -->

1\. Lorsque la mise en page est RKNN\_TENSOR\_NC1HWC2, la sortie est généralement 4 dimensions et la

<!-- source: EN PDF p70; unit 789 -->

Le type de données est float16/int8. Lorsque l'utilisateur nécessite la mise en page de NCHW, la conversion de NC1HWC2 en NCHW doit être effectuée de manière externe.

<!-- source: EN PDF p70; unit 790 -->

2\. Lorsque la mise en page est RKNN\_TENSOR\_UNDEFINED, la sortie n'est généralement pas 4 dimensions et la

<!-- source: EN PDF p70; unit 791 -->

type de données est flot16/int8. L'utilisateur n'a pas besoin d'effectuer la conversion de la mise en page externe.

<!-- source: EN PDF p70; unit 792 -->

3\. Lorsque la mise en page est RKNN\_TENSOR\_NCHW, la sortie est généralement 4 dimensions et le type de données est

<!-- source: EN PDF p70; unit 793 -->

float16/int8. L'utilisateur n'a pas besoin d'effectuer la conversion de la mise en page externe.

<!-- source: EN PDF p70; unit 794 -->

4\. Lorsque la mise en page est RKNN\_TENSOR\_NHWC, la sortie est généralement 4 dimensions et les données

<!-- source: EN PDF p70; unit 795 -->

type est flot16/int8. Cette situation est généralement causée par l'utilisateur appelant l'interface RKNN\_QUERY\_NATIVE\_NHWC\_OUTPUT\_ATTR pour requêtener la mise en page.

<!-- source: EN PDF p70; unit 796 -->

Si la configuration de sortie requise par l'utilisateur est différente de la structure rknn\_tensor\_attr obtenue par l'interface de requête, la structure rknn\_tensor\_attr peut être modifiée. Les informations de configuration modifiables sont indiquées dans les tableaux 5-4 et 5-5. Attention particulière : Si le type de données de la sortie de requête est int8, et que l'utilisateur veut obtenir la sortie de type float32, la taille de la structure rknn\_tensor\_attr doit être modifiée à quatre fois la taille d'origine, et le type de données doit être modifié en RKNN\_TENSOR\_FLOAT32. Après modification de cette façon, l'efficacité matérielle n'est pas optimale, et le CPU sera appelé en interne dans l'interface pour effectuer la conversion de type de données.

<!-- source: EN PDF p70; unit 797 -->

Tableau 5-4 Tableau de type de données modifiables pour les produits

<!-- source: EN PDF p70; unit 798 -->

|  | Le type de données de sortie obtenu par rknn\_query |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | Bool | Int8 | flotteur16 | Int16 | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () | Int64 |
| Le type de données de sortie modifié par l'utilisateur | Bool | Y |  |  |  |  |  |
|  | Int8 |  | Y |  |  |  |  |
|  | uint8 |  |  |  |  |  |  |
|  | flotteur32 |  | Y | Y |  |  |  |
|  | flotteur16 |  |  | Y |  |  |  |
|  | Int16 |  |  |  | Y |  |  |
|  | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () |  |  |  |  | Y |  |
|  | Int64 |  |  |  |  |  | Y |

<!-- source: EN PDF p71; unit 800 -->

Tableau 5-5

<!-- source: EN PDF p71; unit 801 -->

|  | La mise en page de sortie obtenue par rknn\_query |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
|  | NC1HWC2 | NCHW | NHWC | UNDEFINED |  |
| La disposition de sortie définie par l'utilisateur | NC1HWC2 | Y |  |  |  |
|  | NCHW | Y | Y |  |  |
|  | NHWC |  |  | Y |  |
|  | UNDEFINED |  |  |  | Y |

<!-- source: EN PDF p71; unit 802 -->

La configuration de sortie NPU de l'interface à copie zéro prise en charge par RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B est présentée dans le tableau 5-6. La configuration de sortie NPU de l'interface à copie zéro prise en charge par RV1103/RV1103B/RV1106/RV1106B est présentée dans le tableau 5-7.

<!-- source: EN PDF p71; unit 803 -->

Tableau 5-6 Configurations de sortie prises en charge par RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B interface à copie zéro NPU

<!-- source: EN PDF p71; unit 804 -->

| Type de modèle | Type de données de sortie | Dimensions des produits | Mise en page des produits pris en charge |
| --- | --- | --- | --- |
| Modèle int8 | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d)) (c) (d) (d)) (c) (d) (c) (d) (d)) (c) (d) (d) (d)) (d) (d)) (d) (d) (d) (d)) (d)) (d) (d)) (d) (d) (d))) (d))) (d) (d) (d) (d) (d) (d)) (d) (d)) | 4 dimensions | NCHW/NC1HWC2/NHWC |
|  |  | Pas 4 dimensions | UNDEFINE |
| modèle float16 | flotteur16/float32 | 4 dimensions | NCHW/NC1HWC2/NHWC |
|  |  | Pas 4 dimensions | UNDEFINE |

<!-- source: EN PDF p72; unit 806 -->

Tableau 5-7 Configurations de sortie prises en charge par l'interface à copie zéro RV1103/RV1103B/RV1106/RV1106B NPU

<!-- source: EN PDF p72; unit 807 -->

```text
| Model type | Output data type | Output dimensions | Supported output layout |
|------------|------------------|-------------------|-------------------------|
| int8 Model | int8/float16 | 4 dimensions | NCHW/NC1HWC2/NHWC |
| | | Not 4 dimensions | UNDEFINE |
```

<!-- source: EN PDF p72; unit 808 -->

rknn\_create\_mem

<!-- source: EN PDF p72; unit 809 -->

L'interface API à copie zéro utilise la structure rknn\_tensor\_memory, doit créer et configurer la structure avant l'inférence, et lire les informations de mémoire dans la structure après inférence. Lorsqu'il n'est pas nécessaire de modifier la mise en page et le type de RKNN\_QUERY\_NATIVE\_INPUT\_ATTR, RKNN\_QUERY\_NATIVE\_OUTPUT\_ATTR, la taille configurée par défaut\_with\_stride est utilisée directement pour créer la taille de mémoire. Si la mise en page et le type correspondants sont modifiés, la taille de mémoire doit être créée en fonction de la taille correspondante. (Par exemple, le type de données de sortie est int8. Si l'utilisateur veut obtenir la sortie de type flot32, la taille doit être modifiée à quatre fois la taille originale)

<!-- source: EN PDF p72; unit 810 -->

rknn\_set\_io\_mem

<!-- source: EN PDF p72; unit 811 -->

rknn\_set\_io\_mem() est utilisé pour définir la structure rknn\_tensor\_mem contenant les informations de mémoire d'entrée/sortie du modèle. Comme rknn\_init(), vous n'avez qu'à l'appeler une fois au début, puis exécuter rknn\_run() à plusieurs reprises.

<!-- source: EN PDF p72; unit 812 -->

### Configuration NPU multi-correspondant {#53-npu-multi-core-configuration}

<!-- source: EN PDF p72; unit 813 -->

RK3588 fournit une puissance de calcul plus forte grâce à 3 cœurs NPU, RK3576 fournit une puissance de calcul plus forte grâce à 2 cœurs NPU. Ce chapitre présentera en détail la méthode de configuration du multi-core NPU pour améliorer l'efficacité d'inférence du modèle.

<!-- source: EN PDF p72; unit 814 -->

Remarque : Le fonctionnement multi-cœur est adapté aux réseaux avec une grande quantité de calculs. Un peu d'amélioration pour les petits réseaux, et peut même conduire à la dégradation des performances en raison du simple noyau et du multi-cœur (ce changement nécessite une intervention du CPU).

<!-- source: EN PDF p72; unit 815 -->

#### 5\.3.1 Méthode de configuration de fonctionnement multi-cœur {#531-multi-core-operation-configuration-method}

<!-- source: EN PDF p72; unit 816 -->

Si vous utilisez Python comme langage de développement d'application, vous pouvez définir le noyau NPU pour le modèle en cours d'exécution à travers le paramètre "core\_mask" dans l'interface init\_runtime() de RKNN-Toolkit2 ou RKNN-Toolkit Lite2. La description détaillée de ce paramètre est la suivante:

<!-- source: EN PDF p72; unit 817 -->

Si vous utilisez Python comme langage de développement d'application, vous pouvez définir le noyau NPU pour le modèle en cours d'exécution à travers le paramètre "core\_mask" dans l'interface init\_runtime() de RKNN-Toolkit2 ou RKNN-Toolkit Lite2. La description détaillée de ce paramètre est la suivante:

<!-- source: EN PDF p72; unit 818 -->

Tableau 5-8 init\_runtime description du paramètre core\_mask

<!-- source: EN PDF p73; unit 819 -->

| Paramètre | Descriptif |
| --- | --- |
| _Masque de base | Définit les cœurs NPU au moment de l'exécution du modèle. Les configurations prises en charge sont les suivantes : - NPU\_CORE\_AUTO: Indique le modèle de programmation automatique, NPU\_CORE\_0: Modèle fonctionnant sur le noyau NPU. - NPU\_CORE\_1: Modèle fonctionnant sur le noyau NPU1. - NPU\_CORE\_2: Modèle fonctionnant sur le noyau NPU2. - NPU\_CORE\_ю_1: Modèle fonctionnant sur le noyau NPU en même temps. - NPU\_CORE\_↓_1: Modèle fonctionnant sur le noyau NPU0 et le noyau 1. NPU\_CORE\_ю_1\_2: Modèle fonctionnant simultanément sur les cœurs NPU, Core1 et Core2. - NPU\_CORE\_ALL: Sélection du nombre de cœurs NPU à exécuter selon la plate-forme. La valeur par défaut est NPU\_CORE\_AUTO. Note : Lors de la mise en place de ce paramètre sur RKNN-Toolkit Lite2, RKNNLite doit être ajouté devant la valeur, comme RKNNLite.NPU\_CORE\_AUTO; si ce paramètre est défini sur RKNN-Toolkit2, RKNN doit être ajouté devant la valeur, comme RKNN.NPU\_CORE\_AUTO. |

<!-- source: EN PDF p73; unit 820 -->

RKNN-Toolkit2 définit le noyau NPU. Le code de référence est le suivant:

<!-- source: EN PDF p73; unit 821 -->

```text
# Init runtime environment
print('--> Init runtime environment')
ret = rknn.init_runtime(target='rk3588', core_mask=RKNN.NPU_CORE_0)
if ret != 0:
  print('Init runtime environment failed!')
  exit(ret)
print('done')
```

<!-- source: EN PDF p73; unit 822 -->

RKNN-Toolkit Lite2 définit le noyau NPU. Le code de référence est le suivant:

<!-- source: EN PDF p73; unit 823 -->

```text
......
# Init runtime environment
print('--> Init runtime environment')
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_0)
if ret != 0:
  print('Init runtime environment failed')
  exit(ret)
print('done')
......
```

<!-- source: EN PDF p73; unit 824 -->

Si vous utilisez C/C++ comme langage de développement d'application, vous pouvez appeler l'interface rknn\_set\_core\_mask() pour définir le noyau NPU pour le modèle en cours d'exécution. La description détaillée du noyau d'interface\_mask est la suivante:

<!-- source: EN PDF p73; unit 825 -->

Tableau 5-9 rknn\_set\_core\_mask description des paramètres de l'interface core\_mask

<!-- source: EN PDF p74; unit 826 -->

| Paramètre | Descriptif |
| --- | --- |
| _Masque de base | Définit les cœurs NPU au moment de l'exécution du modèle. Les configurations prises en charge sont les suivantes : - RKNN\_NPU\_CORE\_AUTO: Indique le modèle de planification automatique, qui fonctionne automatiquement sur le noyau NPU actuellement en panne. - RKNN\_NPU\_CORE\_0: Modèle fonctionnant sur le noyau NPU0. - RKNN\_NPU\_CORE\_1: Modèle fonctionnant sur le noyau NPU1. - RKNN\_NPU\_CORE\_2: Modèle fonctionnant sur le noyau NPU2. - RKNN\_NPU\_CORE\_0\_1: Modèle fonctionnant sur le noyau NPU0 et Core1 en même temps. - RKNN\_NPU\_CORE\_ю_1\_2: Modèle fonctionnant simultanément sur les cœurs NPU, Core1 et Core2. - RKNN\_NPU\_CORE\_ALL: Sélection du nombre de cœurs NPU à exécuter en fonction de la plateforme. |

<!-- source: EN PDF p74; unit 827 -->

Utilisez l'API C/C++ pour configurer le modèle en cours d'exécution sur le noyau NPU. Le code de référence est le suivant:

<!-- source: EN PDF p74; unit 828 -->

```text
// rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

<!-- source: EN PDF p74; unit 829 -->

#### 5\.3.2 Vérifier l'état de fonctionnement à plusieurs niveaux {#532-check-multi-core-running-status}

<!-- source: EN PDF p74; unit 830 -->

Ce chapitre détaillera l'effet du modèle RKNN lors de l'exécution en mode multi-cœur.

<!-- source: EN PDF p74; unit 831 -->

Si vous utilisez RKNN-Toolkit2 pour vous connecter au périphérique RKNPU pour l'inférence du modèle, vous devez définir le paramètre perf\_debug à True lors de l'appel à l'interface rknn.init\_runtime() et ensuite appeler l'interface rknn.eval\_perf() pour imprimer les informations d'exécution de chaque calque. Le code de référence est le suivant:

<!-- source: EN PDF p74; unit 832 -->

```text
# Init runtime environment
ret = rknn.init_runtime(target='rk3588', device_id='29d5dd97766a5c27', perf_debug=True)
if ret != 0:
  print('Init runtime environment failed!')
  exit(ret)

# Eval performance
rknn.eval_perf()
```

<!-- source: EN PDF p74; unit 833 -->

Si vous effectuez une inférence de modèle directement sur l'appareil, vous devez définir RKNN\_LOG\_LEVEL à 4 ou plus avant d'exécuter l'application. Les informations de fonctionnement de chaque couche du modèle seront imprimées. La méthode de réglage est la suivante:

<!-- source: EN PDF p74; unit 834 -->

```text
# Using the python interface provided by RKNN-Toolkit Lite2, just set verbose to True when creating the RKNNLite object.
rknnlite = RKNNLite(verbose=True)

# Using the C/C++ interface, you need to set the following environment variables before running the binary program
export RKNN_LOG_LEVEL=4
```

<!-- source: EN PDF p74; unit 835 -->

En prenant le modèle de lenet comme exemple, après avoir passé les paramètres ci-dessus, le terminal va imprimer un journal similaire à ce qui suit (pour la commodité de l'affichage, InputShape, OutputShape, Cycles DDR, Cycles NPU, Cycles Total, Time(us), MacUsage(%), Numéro de tâche, Numéro de lut, RW(kb), FullName et d'autres champs ont été supprimés):

<!-- source: EN PDF p75; unit 836 -->

```text
ID OpType DataType Target WorkLoad(0/1/2)-ImproveTherical
1 InputOperator UINT8 CPU 100.0%/0.0%/0.0% - Up:0.0%
2 Conv UINT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
3 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
4 Conv INT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
5 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
6 ConvRelu INT8 NPU 48.1%/51.9%/0.0% - Up:48.1%
7 Conv INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
8 Softmax INT8 CPU 0.0%/0.0%/0.0% - Up:0.0%
9 OutputOperator FLOAT16 CPU 0.0%/0.0%/0.0% - Up:0.0%
Total Operator Elapsed Time(us): 591
Total Memory RW Amount(MB): 0
```

<!-- source: EN PDF p75; unit 837 -->

La colonne "WorkLoad(0/1/2)-ImproveTherical" dans les informations de fonctionnement de chaque couche du modèle est imprimée uniquement sur des NPU multi-cœurs. Il enregistre la répartition des tâches de chaque couche du modèle sur le noyau de l'unité centrale et son amélioration théorique des performances. Par exemple, « 50.0%/50.0%/0.0% - Up:50.0% » signifie que le montant de calcul de cette couche est distribué avec Core0 responsable de 50% et Core1 responsable de 50%. Par rapport à l'opération mono-cœur, les performances de cette couche peuvent théoriquement être améliorées de 50%. Si les performances d'un certain calque n'ont pas été améliorées, comme "100,0%/0.0%/0.0% - Up:0.0%", les situations suivantes peuvent exister:

<!-- source: EN PDF p75; unit 838 -->

La charge de cette couche est trop petite, plus petite que la granularité de l'attribution des tâches multicœur NPU, donc cette couche fonctionne sur un seul noyau;

<!-- source: EN PDF p75; unit 839 -->

Ce type d'opérateur n'implémente pas de segmentation multi-cœur dans le pilote NPU et sera pris en charge dans les versions suivantes. Les opérateurs existants qui supportent la segmentation multi-cœur incluent : Conv, ProfondeurConvolution, Add, Concat, Relu, Clip, Relu6, ThresholdedRelu, PRelu, et LeakyRelu.

<!-- source: EN PDF p75; unit 840 -->

#### 5\.3.3 Conseils pour améliorer le rendement à plusieurs niveaux {#533-multi-core-performance-improvement-tips}

<!-- source: EN PDF p75; unit 841 -->

Vous pouvez essayer les méthodes suivantes pour obtenir des performances de fonctionnement multi-cœur plus élevées:

<!-- source: EN PDF p75; unit 842 -->

Réglez la fréquence CPU/DDR/NPU à la plus haute

<!-- source: EN PDF p75; unit 843 -->

Reliure l'application au grand coeur du processeur

<!-- source: EN PDF p75; unit 844 -->

Reliure l'interruption NPU au grand coeur CPU correspondant ci-dessus

<!-- source: EN PDF p75; unit 845 -->

Les commandes de fréquence fixes correspondant à différents firmware sont différentes, veuillez vous référer au chapitre 8.1.1.

<!-- source: EN PDF p75; unit 846 -->

Prenez comme exemple la liaison de l'application au noyau CPU4. Pour les deux derniers points mentionnés ci-dessus, vous pouvez vous référer au script suivant:

<!-- source: EN PDF p75; unit 847 -->

```text
interrupts=$(cat /proc/interrupts | grep npu)
interrupts_array=($interrupts)

irq1=$(echo ${interrupts_array[0]} | awk -F ':' '{print $1}')
irq2=$(echo ${interrupts_array[14]} | awk -F ':' '{print $1}')
irq3=$(echo ${interrupts_array[28]} | awk -F ':' '{print $1}')

for irq in $irq1 $irq2 $irq3; do
 echo 4 > /proc/irq/$irq/smp_affinity_list
done

taskset 10 ./rknn_benchmark lenet.rknn "" 10 3 # The taskset mask value corresponding to CPU4 is 0x10
```

<!-- source: EN PDF p76; unit 848 -->

Le script ci-dessus effectuera les opérations suivantes:

<!-- source: EN PDF p76; unit 849 -->

Exécuter la commande npu de chat /proc/interrupts &#124; grep npu et analyser trois numéros d'interruption (supprimer les colones)

<!-- source: EN PDF p76; unit 850 -->

Utilisez une boucle pour définir la smp\_affinity\_list de chaque numéro d'interruption à 4 (l'ID correspondant de CPU4 est 4)

<!-- source: EN PDF p76; unit 851 -->

Enfin exécutez la commande tasket 10 ./rknn\_benchmark lenet.rknn "" 10 3 . Le paramètre de tasket correspondant à CPU4 est 10 (Pour une utilisation spécifique du tasket, veuillez vous référer à: https://man7.org/linux/man-page s/man1/taskset.1.html)

<!-- source: EN PDF p76; unit 852 -->

Grâce à l'opération ci-dessus, l'interruption NPU et l'application "rknn\_benchmark" fonctionneront sur CPU4, ce qui peut éliminer le passage de cœur en hauteur du traitement d'interruption NPU.

<!-- source: EN PDF p76; unit 853 -->

### 5\.4 Forme dynamique {#54-dynamic-shape}

<!-- source: EN PDF p76; unit 854 -->

#### 5\.4.1 Forme dynamique Introduction {#541-dynamic-shape-introduction}

<!-- source: EN PDF p76; unit 855 -->

La forme dynamique signifie que la forme des données d'entrée du modèle peut changer au moment de l'exécution. Il peut aider à gérer des situations où la taille des données d'entrée n'est pas fixe et augmenter la flexibilité du modèle. Dans le cas du modèle RKNN qui n'a pris en charge que la forme statique avant, si l'utilisateur doit utiliser plusieurs formes d'entrée, l'approche traditionnelle est de générer plusieurs modèles RKNN et initialiser plusieurs contextes pour effectuer l'inférence séparément lors du déploiement du modèle. Cependant, après l'introduction de la forme dynamique, ne peut conserver qu'une copie du modèle RKNN de forme dynamique qui est similaire en taille au modèle RKNN de forme statique, et utiliser un contexte pour inférence, permettant ainsi d'enregistrer l'occupation Flash et DDR. La forme dynamique joue un rôle important dans le traitement d'images et le raisonnement des modèles de séquence. Les scénarios d'application typiques comprennent :

<!-- source: EN PDF p76; unit 856 -->

Modèles avec des longueurs de séquence changeantes, communs aux modèles NLP, tels que BERT, GPT

<!-- source: EN PDF p76; unit 857 -->

Modèles qui varient en dimensions spatiales, tels que la segmentation et le transfert de style

<!-- source: EN PDF p76; unit 858 -->

Le modèle avec lot, la dimension du lot change

<!-- source: EN PDF p76; unit 859 -->

Modèle de détection d'objets avec numéro de sortie variable

<!-- source: EN PDF p76; unit 860 -->

#### 5\.4.2 Exigences de la version et de la plate-forme SDK RKNN {#542-rknn-sdk-version-and-platform-requirements}

<!-- source: EN PDF p76; unit 861 -->

RKNN-Toolkit2 version&gt;=1.5.0

<!-- source: EN PDF p76; unit 862 -->

RKNPU Library Runtime (librknnrt.so) version &gt;=1.5.0

<!-- source: EN PDF p76; unit 863 -->

La plate-forme RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B prend en charge cette fonction

<!-- source: EN PDF p76; unit 864 -->

#### 5\.4.3 Générer un modèle RKNN de forme dynamique {#543-generate-rknn-model-of-dynamic-shape}

<!-- source: EN PDF p76; unit 865 -->

Ce chapitre présente les étapes pour générer un modèle RKNN à forme dynamique en utilisant l'interface python de RKNN-Toolkit2:

<!-- source: EN PDF p76; unit 866 -->

1\. Confirmer que le modèle supporte la forme dynamique

<!-- source: EN PDF p76; unit 867 -->

Si le fichier modèle lui-même n'est pas une forme dynamique, RKNN-Toolkit2 prend en charge les modèles RKNN élargis en forme dynamique. Premièrement, l'utilisateur doit confirmer que le modèle lui-même n'a pas d'opérateurs ou de structures de sous-graphes qui limitent la forme dynamique. Par exemple, la forme de la constante ne peut pas être modifiée, l'outil RKNN- Toolkit2 signalera une erreur pendant le processus de conversion. Si l'expansion dynamique de la forme n'est pas prise en charge, selon le message d'erreur, les utilisateurs modifient la structure du modèle et reforment le modèle pour le supporter. Il est recommandé d'utiliser un modèle qui est une forme dynamique.

<!-- source: EN PDF p76; unit 868 -->

2\. Régler la forme d'entrée à utiliser

<!-- source: EN PDF p77; unit 869 -->

En raison des caractéristiques matérielles du NPU, le modèle RKNN de forme dynamique ne supporte pas les changements arbitraires dans les formes d'entrée et exige que les utilisateurs fixent un nombre limité de formes d'entrée. Pour les modèles multi-entrées, le nombre de formes pour chaque entrée doit être le même. Par exemple, lorsque vous utilisez RKNN-Toolkit2 pour convertir un modèle Caffe, l'exemple de code python est le suivant :

<!-- source: EN PDF p77; unit 870 -->

```text
dynamic_input = [
  [[1,3,224,224]], # set the first shape for all inputs
  [[1,3,192,192]], # set the second shape for all inputs
  [[1,3,160,160]], # set the third shape for all inputs
]

# Pre-process config
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82],
      quant_img_RGB2BGR=True, dynamic_input=dynamic_shapes)
```

<!-- source: EN PDF p77; unit 871 -->

La configuration de l'interface ci-dessus générera un modèle RKNN de forme dynamique qui supporte trois formes : [1,3224,224], [1,3192 192] et [1,3160 160]. La forme en dynamique\_entrée est compatible avec la disposition du cadre du modèle original. Par exemple, pour les images RGB classifiées de même taille 224x224, l'entrée du modèle TensorFlow/TFLite est [1,224,224,3], tandis que l'entrée du modèle ONNX est [1,324,224].

<!-- source: EN PDF p77; unit 872 -->

3\. Quantification

<!-- source: EN PDF p77; unit 873 -->

Après avoir défini la forme d'entrée, si vous voulez quantifier, vous devez définir l'ensemble de données d'étalonnage de quantification. La boîte à outils lira l'entrée de résolution maximale définie par l'utilisateur pour la quantification (l'ensemble de formes le plus important qui est la somme de toutes les tailles d'entrée). Par exemple, le modèle a deux entrées, une forme d'entrée est [1,224] et [1,112], et l'autre forme d'entrée est [1,40] et [1,80] respectivement. La somme de toutes les dimensions d'entrée pour les formes du premier groupe est 1224+140=264, la somme de toutes les tailles d'entrée pour les formes du deuxième groupe est 1112+180=192, la somme de toutes les tailles d'entrée pour les formes du premier groupe est plus grande, de sorte que les deux entrées de [1,224] et [1,40] pour quantifier.

<!-- source: EN PDF p77; unit 874 -->

Si le jeu de données d'étalonnage de quantification est en format jpg/png, l'utilisateur peut utiliser des images de différentes résolutions pour la quantification, car la boîte à outils utilisera la méthode de redimensionnement de opencv pour faire passer l'image à la résolution maximale avant de la quantifier.

<!-- source: EN PDF p77; unit 875 -->

Si l'ensemble de données d'étalonnage de quantification est en format npy, l'utilisateur doit utiliser la forme d'entrée de résolution maximale. Après la quantification, toutes les formes du modèle utilisent le même ensemble de paramètres de quantification pour l'inférence au moment de l'exécution.

<!-- source: EN PDF p77; unit 876 -->

De plus, la forme d'entrée de résolution maximale sera également imprimée lors de l'appel à rknn.config, comme suit:

<!-- source: EN PDF p77; unit 877 -->

```text
W config: The 'dynamic_input' function has been enabled, the MaxShape is dynamic_input[0] = [[1,224],[1,40]]!
The following functions are subject to the MaxShape:
1. The quantified dataset needs to be configured according to MaxShape
2. The eval_perf or eval_memory return the results of MaxShape
```

<!-- source: EN PDF p77; unit 878 -->

4\. Analyse des inférences ou de l'exactitude

<!-- source: EN PDF p77; unit 879 -->

Lorsque l'utilisateur utilise le modèle RKNN de forme dynamique pour l'analyse d'inférence ou de précision, il doit fournir un des ensembles de formes entrant à l'étape 2. L'utilisation de l'interface est compatible avec le modèle RKNN de forme statique et ne sera pas décrite en détail ici.

<!-- source: EN PDF p77; unit 880 -->

Pour un exemple complet de création d'un modèle RKNN de forme dynamique, veuillez vous référer à (https://github.com/airoc kchip/rknn-toolkit2/tree/master/rknn-toolkit2/examples/fonctions/dynamic\_shape)

<!-- source: EN PDF p78; unit 881 -->

#### 5\.4.4 C Déploiement de l'API {#544-c-api-deployment}

<!-- source: EN PDF p78; unit 882 -->

Après avoir obtenu le modèle RKNN de forme dynamique, utilisez l'API RKNPU2 C pour le déployer. Selon le formulaire d'interface, il est divisé en processus généraux de déploiement API et API à copie zéro.

<!-- source: EN PDF p78; unit 883 -->

##### 5\.4.4.1 API générale {#5441-general-api}

<!-- source: EN PDF p78; unit 884 -->

Le processus de déploiement d'un modèle RKNN en forme dynamique à l'aide d'une API générale est illustré dans la figure ci-dessous:

<!-- source: EN PDF p79; unit 885 -->

![Figure 5-10 Processus d'appel général de l'API de l'interface d'entrée de forme dynamique)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p079-figure-01.webp)

<!-- source: EN PDF p79; unit 886 -->

Figure 5-10 Processus d'appel général de l'API de l'interface d'entrée de forme dynamique)

<!-- source: EN PDF p80; unit 887 -->

Après avoir chargé le modèle RKNN de forme dynamique, la forme d'entrée peut être modifiée dynamiquement à l'exécution. D'abord, la liste de forme d'entrée prise en charge par le modèle RKNN peut être interrogée par rknn\_query(). Les informations de la liste de forme prises en charge par chaque entrée sont retournées sous la forme de la structure rknn\_input\_range, qui contient le nom de chaque entrée, les informations de mise en page des données, le nombre de formes et les formes spécifiques. Ensuite, en appelant l'interface rknn\_set\_input\_shapes() et en passant dans le pointeur de tableau rknn\_tensor\_attr contenant chaque information de forme d'entrée pour définir la forme utilisée pour l'inférence courante. Ensuite, vous pouvez appeler rknn\_query() pour interroger à nouveau les formes d'entrée et de sortie après le réglage réussi.

<!-- source: EN PDF p80; unit 888 -->

Enfin, l'inférence est effectuée selon le processus général de l'API. Chaque fois que vous changez de forme d'entrée, vous devez définir une nouvelle forme, préparer les données de la nouvelle forme et appeler à nouveau l'interface rknn\_inputs\_set(). S'il n'est pas nécessaire de changer de forme d'entrée avant l'inférence, il n'est pas nécessaire d'appeler l'interface rknn\_set\_input\_shapes() à plusieurs reprises.

<!-- source: EN PDF p80; unit 889 -->

1\. Initialisation

<!-- source: EN PDF p80; unit 890 -->

Appelez l'interface rknn\_init() pour initialiser le modèle RKNN de forme dynamique.

<!-- source: EN PDF p80; unit 891 -->

Pour le modèle RKNN de forme dynamique, il existe les restrictions suivantes lors de l'initialisation du contexte:

<!-- source: EN PDF p80; unit 892 -->

La fonction de partage du poids n'est pas prise en charge(initialisation avec le drapeau RKNN\_FLAG\_SHARE\_WEIGHT\_MEM).

<!-- source: EN PDF p80; unit 893 -->

La fonction de réutilisation du contexte n'est pas prise en charge (voir l'interface rknn\_dup\_context pour plus de détails).

<!-- source: EN PDF p80; unit 894 -->

2\. Interroger la liste de formes d'entrée prise en charge par le modèle RKNN

<!-- source: EN PDF p80; unit 895 -->

Après une initialisation réussie, la liste de formes d'entrée prise en charge par le modèle RKNN peut être interrogée via rknn\_query(). Les informations de la liste de formes prises en charge par chaque entrée sont retournées sous la forme de la structure rknn\_input\_range, qui contient le nom de chaque entrée, les informations de mise en page, les nombres de formes et les formes spécifiques. L'exemple de code C est le suivant :

<!-- source: EN PDF p80; unit 896 -->

```text
// Query the input shape supported by the model
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
  dyn_range[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i],
sizeof(rknn_input_range));
  if (ret != RKNN_SUCC)
  {
    fprintf(stderr, "rknn_query error! ret=%d\n", ret);
    return -1;
  }
  dump_input_dynamic_range(&dyn_range[i]);
}
```

<!-- source: EN PDF p80; unit 897 -->

Note: Pour les modèles multi-entrées, toutes les formes d'entrée correspondent à une seule et même dans l'ordre. Par exemple, dans un modèle RKNN à deux entrées et à plusieurs formes, la première forme de la première entrée et la première forme des combinaisons de la seconde entrée sont valables, et il n'y a pas de combinaisons de formes entre elles. Par exemple, le modèle comporte deux entrées A et B. Les formes de A sont respectivement [1,224] et [1,112], et celles de B sont [1,40] et [1,80] respectivement. Pour l'instant, seuls les deux cas suivants de formes d'entrée sont pris en charge :

<!-- source: EN PDF p80; unit 898 -->

Une forme = [1,224], une forme B = [1,40]

<!-- source: EN PDF p80; unit 899 -->

Une forme = [1,112], une forme B = [1,80]

<!-- source: EN PDF p80; unit 900 -->

3\. Définir la forme de l'entrée

<!-- source: EN PDF p81; unit 901 -->

Lorsque les données d'entrée sont définies pour la première fois ou que la forme d'entrée change, l'interface rknn\_set\_input\_shapes() doit être appelée pour modifier dynamiquement la forme d'entrée. Après avoir chargé le modèle RKNN de forme dynamique, la forme d'entrée peut être modifiée dynamiquement au moment de l'exécution. En appelant l'interface rknn\_set\_input\_shapes(), passez dans le tableau rknn\_tensor\_attr de toutes les entrées. Les trois informations de membres(dims, n\_dims et fmt) dans chaque rknn\_tensor\_attr représentent la forme de l'inférence courante. L'exemple de code C est le suivant :

<!-- source: EN PDF p81; unit 902 -->

```text
/**
 dynamic inputs shape range:
 index=0, name=data, shape_number=2, range=[[1, 224, 224, 3],[1, 112, 224, 3]], fmt = NHWC
**/
input_attrs[0].dims[0] = 1;
input_attrs[0].dims[1] = 224;
input_attrs[0].dims[2] = 224;
input_attrs[0].dims[3] = 3;
input_attrs[0].fmt=RKNN_TENSOR_NHWC;
ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
if (ret < 0) {
  fprintf(stderr, "rknn_set_input_shapes error! ret=%d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p81; unit 903 -->

Parmi io\_num.n\_input est le nombre d'entrées, et input\_attrs est le tableau de structure rknn\_tensor\_attr de l'entrée du modèle.

<!-- source: EN PDF p81; unit 904 -->

Remarque : La forme définie ici doit être incluse dans la liste de formes demandée à l'étape 2.

<!-- source: EN PDF p81; unit 905 -->

Après avoir défini la forme d'entrée, peut appeler rknn\_query à nouveau pour interroger les formes d'entrée et de sortie que le réglage courant est réussi. L'exemple de code C est le suivant :

<!-- source: EN PDF p81; unit 906 -->

```text
// Get the input and output shape of the current inference
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
  cur_input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]),
sizeof(rknn_tensor_attr));
  if (ret < 0)
  {
    printf("rknn_init error! ret=%d\n", ret);
    return -1;
  }
  dump_tensor_attr(&cur_input_attrs[i]);
}

rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++)
{
  cur_output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
  if (ret != RKNN_SUCC)
  {
    printf("rknn_query fail! ret=%d\n", ret);
    return -1;
  }
  dump_tensor_attr(&cur_output_attrs[i]);
}
```

<!-- source: EN PDF p82; unit 908 -->

Remarque :

<!-- source: EN PDF p82; unit 909 -->

Lorsque l'interface rknn\_set\_input\_shapes nécessite que le tenseur d'entrée soit 4 dimensions et fmt est NHWC ou qu'il ne soit pas 4 dimensions et fmt est UNDEFINED.

<!-- source: EN PDF p82; unit 910 -->

Avant que rknn\_set\_input\_shapes ne soit appelé, l'information de forme interrogée à l'aide de la commande avec le préfixe RKNN\_QUERY\_CURRENT est invalide.

<!-- source: EN PDF p82; unit 911 -->

4\. Inférence

<!-- source: EN PDF p82; unit 912 -->

Après avoir défini la forme courante de l'entrée, supposons que les informations de forme de l'entrée Tensor sont stockées dans le tableau cur\_input\_attrs. En prenant l'interface générale de l'API comme exemple, l'exemple de code C est le suivant:

<!-- source: EN PDF p82; unit 913 -->

```text
// Set input information
rknn_input inputs[io_num.n_input];
memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
for (int i = 0; i < io_num.n_input; i++)
{
  int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] :
cur_input_attrs[i].dims[2];
  int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] :
cur_input_attrs[i].dims[3];
  cv::resize(imgs[i], imgs[i], cv::Size(width, height));
  inputs[i].index = i;
  inputs[i].pass_through = 0;
  inputs[i].type = RKNN_TENSOR_UINT8;
  inputs[i].fmt = RKNN_TENSOR_NHWC;
  inputs[i].buf = imgs[i].data;
  inputs[i].size = imgs[i].total() * imgs[i].channels();
}

// After converting the input data into the correct format, put it into the input buffer
ret = rknn_inputs_set(ctx, io_num.n_input, inputs);
if (ret < 0)
{
  printf("rknn_input_set fail! ret=%d\n", ret);
  return -1;
}

// Inferences
printf("Begin perf ...\n");
double total_time = 0;
for (int i = 0; i < loop_count; ++i)
{
  int64_t start_us = getCurrentTimeUs();
  ret = rknn_run(ctx, NULL);
  int64_t elapse_us = getCurrentTimeUs() - start_us;
  if (ret < 0)
  {
    printf("rknn run error %d\n", ret);
    return -1;
  }
  total_time += elapse_us / 1000.f;
  printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f * 1000.f / elapse_us);
}
printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);

// Get output results
rknn_output outputs[io_num.n_output];
memset(outputs, 0, io_num.n_output * sizeof(rknn_output));
for (uint32_t i = 0; i < io_num.n_output; ++i)
{
  outputs[i].want_float = 1;
  outputs[i].index = i;
  outputs[i].is_prealloc = 0;
}

ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
if (ret < 0)
{
  printf("rknn_outputs_get fail! ret=%d\n", ret);
  return ret;
}

//Release the output buffer
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

<!-- source: EN PDF p83; unit 915 -->

##### 5\.4.4.2 API de copie zéro {#5442-zero-copy-api}

<!-- source: EN PDF p83; unit 916 -->

Pour l'API à copie zéro, pouvez interroger la liste de formes d'entrée prise en charge par le modèle RKNN via rknn\_query() après une initialisation réussie, et la mémoire d'entrée et de sortie attribuée en appelant l'interface rknn\_create\_mem(). Ensuite, en appelant l'interface rknn\_set\_input\_shapes() et en passant dans le pointeur du tableau rknn\_tensor\_attr contenant chaque information de forme d'entrée pour définir la forme utilisée pour l'inférence courante. Ensuite, vous pouvez appeler rknn\_query() pour interroger les formes d'entrée et de sortie après avoir réussi le réglage. Enfin, appelez l'interface rknn\_set\_io\_mem() pour définir la mémoire d'entrée et de sortie requise. Chaque fois que vous changez de forme d'entrée, vous devez définir une nouvelle forme, préparer les données de la nouvelle forme et appeler à nouveau l'interface rknn\_set\_io\_mem(). S'il n'est pas nécessaire de changer de forme d'entrée avant l'inférence, il n'est pas nécessaire d'appeler l'interface rknn\_set\_input\_shapes() à plusieurs reprises.Le processus d'utilisation typique est montré dans la figure ci-dessous:

<!-- source: EN PDF p84; unit 917 -->

![Figure 5-11 Processus d'appel de l'API à copie zéro de l'interface d'entrée de forme dynamique](/docs/rockchip-rknn-sdk-user-guide/assets/en-p084-figure-01.webp)

<!-- source: EN PDF p84; unit 918 -->

Figure 5-11 Processus d'appel de l'API à copie zéro de l'interface d'entrée de forme dynamique

<!-- source: EN PDF p85; unit 919 -->

Initialisation, requête de la liste de formes d'entrée prise en charge par le modèle RKNN, et définir la forme d'entrée sont les mêmes que l'API générale ci-dessus, donc ne sera pas décrit ici. La différence est que l'interface utilisée après avoir défini la forme d'entrée. Un exemple de code de l'inférence C à zéro est le suivant:

<!-- source: EN PDF p85; unit 920 -->

```text
// Create the largest input tensor memory
rknn_tensor_mem *input_mems[io_num.n_input];
for (int i = 0; i < io_num.n_input; i++) {
  // default input type is int8 (normalize and quantize need compute in outside)
  // if set uint8, will fuse normalize and quantize to npu
  input_attrs[i].type = RKNN_TENSOR_UINT8;
  // default fmt is NHWC, npu only support NHWC in zero copy mode
  input_attrs[i].fmt = RKNN_TENSOR_NHWC;
  input_mems[i] = rknn_create_mem(ctx, input_attrs[i].size_with_stride);
...
// Create the largest output tensor memory
rknn_tensor_mem *output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
  // default output type is depend on model, this require float32 to compute top5
  // allocate float32 output tensor
  int output_size = output_attrs[i].size * sizeof(float);
  output_mems[i] = rknn_create_mem(ctx, output_size);
...
// Load the input and set the model input shape. This is called once each time the input shape is switched.
for (int s = 0; s < shape_num; ++s) {
  for (int i = 0; i < io_num.n_input; i++) {
    for (int j = 0; j < input_attrs[i].n_dims; ++j) {
      input_attrs[i].dims[j] = shape_range[i].dyn_range[s][j];
  ....
  ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
  if (ret < 0) {
    fprintf(stderr, "rknn_set_input_shape error! ret=%d\n", ret);
    return -1;
  ...
  // Get the input and output shape of the current inference
  printf("current input tensors:\n");
  rknn_tensor_attr cur_input_attrs[io_num.n_input];
  memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
  for (uint32_t i = 0; i < io_num.n_input; i++) {
    cur_input_attrs[i].index = i;
    // query info
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]), sizeof(rknn_tensor_attr));

    if (ret < 0) {
      printf("rknn_init error! ret=%d\n", ret);
      return -1;
  dump_tensor_attr(&cur_input_attrs[i]);
  ...
  printf("current output tensors:\n");
  rknn_tensor_attr cur_output_attrs[io_num.n_output];
  memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
  for (uint32_t i = 0; i < io_num.n_output; i++) {
    cur_output_attrs[i].index = i;
    // query info
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
     if (ret != RKNN_SUCC) {
       printf("rknn_query fail! ret=%d\n", ret);
       return -1;
   dump_tensor_attr(&cur_output_attrs[i]);
   ...
   // Specify the number of NPU cores, only 3588/3576 is supported
   rknn_set_core_mask(ctx, (rknn_core_mask)core_mask);

   // Set input information
   rknn_input inputs[io_num.n_input];
   memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
   std::vector<cv::Mat> resize_imgs;
   resize_imgs.resize(io_num.n_input);
   for (int i = 0; i < io_num.n_input; i++) {
     int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] :
 cur_input_attrs[i].dims[2];
     int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] :
 cur_input_attrs[i].dims[3];
     int stride = cur_input_attrs[i].w_stride;
     cv::resize(imgs[i], resize_imgs[i], cv::Size(width, height));
     int input_size = resize_imgs[i].total() * resize_imgs[i].channels();
     // Copy external data to zero-copy input buffer
     if (width == stride)
       memcpy(input_mems[i]->virt_addr, resize_imgs[i].data, input_size);
     else {
       int height = cur_input_attrs[i].dims[1];
       int channel = cur_input_attrs[i].dims[3];
       // copy from src to dst with stride
       uint8_t *src_ptr = resize_imgs[i].data;
       uint8_t *dst_ptr = (uint8_t *)input_mems[i]->virt_addr;
       // width-channel elements
       int src_wc_elems = width * channel;
       int dst_wc_elems = stride * channel;
       for (int b = 0; b < cur_input_attrs[i].dims[0]; b++) {
         for (int h = 0; h < height; ++h) {
           memcpy(dst_ptr, src_ptr, src_wc_elems);
           src_ptr += src_wc_elems;
           dst_ptr += dst_wc_elems;
    ....
   // Update input zero-copy buffer
   for (int i = 0; i < io_num.n_input; i++) {
     cur_input_attrs[i].type = RKNN_TENSOR_UINT8;
     ret = rknn_set_io_mem(ctx, input_mems[i], &cur_input_attrs[i]);
     if (ret < 0) {
       printf("rknn_set_io_mem fail! ret=%d\n", ret);
       return -1;
   ....
   // Update output zero-copy buffer
   for (uint32_t i = 0; i < io_num.n_output; ++i) {
     // default output type is depend on model, this require float32 to compute top5
     cur_output_attrs[i].type = RKNN_TENSOR_FLOAT32;
     cur_output_attrs[i].fmt = RKNN_TENSOR_NCHW;
     // set output memory and attribute
     ret = rknn_set_io_mem(ctx, output_mems[i], &cur_output_attrs[i]);
     if (ret < 0) {
       printf("rknn_set_io_mem fail! ret=%d\n", ret);
      return -1;
  ....
  // Inference
  printf("Begin perf ...\n");
  double total_time = 0;
  for (int i = 0; i < loop_count; ++i) {
    int64_t start_us = getCurrentTimeUs();
    ret = rknn_run(ctx, NULL);
    int64_t elapse_us = getCurrentTimeUs() - start_us;
    if (ret < 0) {
      printf("rknn run error %d\n", ret);
      return -1;
    ...
    total_time += elapse_us / 1000.f;
    printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f * 1000.f / elapse_us);
  ...
  printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);
```

<!-- source: EN PDF p87; unit 923 -->

Remarque :

<!-- source: EN PDF p87; unit 924 -->

1\. L'interface rknn\_set\_io\_mem() dans le cas de la forme dynamique, la description de la forme et de la taille du tampon d'entrée:

<!-- source: EN PDF p87; unit 925 -->

Après l'initialisation, et avant d'appeler l'interface rknn\_set\_input\_shapes(), l'interface rknn\_query() utilise RKNN\_QUERY\_INPUT\_ATTR et RKNN\_QUERY\_OUTPUT\_ATTR pour interroger la forme de la tension d'entrée et de sortie est généralement la plus grande taille. Les utilisateurs peuvent utiliser les tailles obtenues par ces deux commandes pour attribuer la mémoire d'entrée et de sortie. S'il existe un modèle multi-entrées, la forme de certaines entrées peut ne pas être la plus grande. Dans ce cas, vous devez rechercher la plus grande taille parmi les formes prises en charge et allouer la plus grande mémoire d'entrée et de sortie.

<!-- source: EN PDF p87; unit 926 -->

Si l'entrée n'est pas en 4 dimensions, utilisez fmt=UNDEFINED, passez la taille tampon de la forme d'entrée du modèle original est calculée en fonction de la forme et du type d'entrée.

<!-- source: EN PDF p87; unit 927 -->

Si l'entrée est de 4 dimensions, fmt=NHWC ou NC1HWC2 est prise en charge, les champs correspondants via rknn\_query pour obtenir la forme et la taille passent à la forme NHWC ou NC1HWC2 et le tampon de taille correspondant.

<!-- source: EN PDF p87; unit 928 -->

Dans l'interface rknn\_query(), lorsque les drapeaux sont RKNN\_QUERY\_CURRENT\_INPUT\_ATTR et RKNN\_QUERY\_CURRENT\_OUTPUT\_ATTR, la forme entrée/sortie du modèle original est obtenue et le format est NHWC ou UNDEFINED; lorsque les drapeaux sont RKNN\_QUERY\_CURRENT\_NATIVE\_INPUT\_ATTR et RKNN\_QUERY\_CURRENT\_NATIVE\_OUTPUT\_ATTR, obtenir l'entrée/sortie du modèle avec une performance optimale pour NPU et le format est NHWC ou NC1HWC2.

<!-- source: EN PDF p87; unit 929 -->

2\. Lorsque le format de configuration du tampon utilisé dans l'interface rknn\_set\_io\_mem() est NHWC, la forme et fmt dans rknn\_tensor\_attr doivent être définis en fonction des informations que RKNN\_QUERY\_CURRENT\_INPUT\_ATTR. Si le format de configuration du tampon utilisé est NC1HWC2, la forme et fmt dans rknn\_tensor\_attr doivent être définis en fonction des informations que RKNN\_QUERY\_CURRENT\_NATIVE\_INPUT\_ATTR.

<!-- source: EN PDF p87; unit 930 -->

Pour la démo complète de l'API C en forme dynamique, veuillez vous référer à (https://github.com/airockchip/rknn-toolkit2/tree/ma ster/rknpu2/examples/rknn\_dynamic\_shape\_input\_demo)

<!-- source: EN PDF p88; unit 931 -->

### 5\.5 Opérateurs sur mesure {#55-custom-operators}

<!-- source: EN PDF p88; unit 932 -->

#### 5\.5.1 Introduction {#551-introduction}

<!-- source: EN PDF p88; unit 933 -->

RKNN SDK fournit un mécanisme pour les opérateurs personnalisés, qui permet aux développeurs de définir et d'exécuter des opérateurs personnalisés dans l'inférence du modèle RKNN. En mettant en œuvre des opérateurs personnalisés, les développeurs peuvent étendre et optimiser les fonctions de modèle pour le matériel spécifique (CPU ou GPU) pour faire plein usage des ressources matérielles et augmenter la vitesse d'inférence. Parallèlement, le développement d'opérateurs personnalisés nécessite une compréhension approfondie des principes informatiques de l'apprentissage profond et des caractéristiques de la plateforme matérielle cible pour assurer la justesse et les performances. Actuellement, seuls les opérateurs personnalisés du modèle ONNX sont pris en charge.

<!-- source: EN PDF p88; unit 934 -->

Les opérateurs personnalisés RKNN comprennent principalement deux étapes principales:

<!-- source: EN PDF p88; unit 935 -->

Utilisez RKNN-Toolkit2 pour enregistrer les opérateurs personnalisés et exporter des modèles RKNN.

<!-- source: EN PDF p88; unit 936 -->

Écrivez l'implémentation de code C de l'opérateur personnalisé, chargez, enregistrez et exécutez-le via l'API RKNN.

<!-- source: EN PDF p89; unit 937 -->

![Figure 5-12 Processus complet d'enregistrement des opérateurs personnalisés](/docs/rockchip-rknn-sdk-user-guide/assets/en-p089-figure-01.webp)

<!-- source: EN PDF p89; unit 938 -->

Figure 5-12 Processus complet d'enregistrement des opérateurs personnalisés

<!-- source: EN PDF p90; unit 939 -->

#### 5\.5.2 Processus global {#552-overall-process}

<!-- source: EN PDF p90; unit 940 -->

##### 5\.5.2.1 Utiliser RKNN-Toolkit2 pour enregistrer les opérateurs personnalisés et exporter des modèles RKNN {#5521-use-rknn-toolkit2-to-register-custom-operators-and-export-rknn-models}

<!-- source: EN PDF p90; unit 941 -->

1\. Préparer le modèle onnx: Selon la spécification ONNX, l'utilisateur conçoit le type d'op, le nom, les attributs, le numéro d'entrée/sortie de l'opérateur personnalisé, et insère l'opérateur dans la position du graphique topologique en onnx. L'utilisateur conçoit et exporte les modèles onnx à l'aide de l'API fournie par le paquet onnx.

<!-- source: EN PDF p90; unit 942 -->

2\. Implémenter la classe Python de l'opérateur personnalisé, qui comprend principalement deux interfaces de fonction : shape\_infer() et compute(), et appeler rknn.reg\_custom\_op() pour enregistrer l'opérateur.

<!-- source: EN PDF p90; unit 943 -->

3\. Si rknn.build() est exécuté avec succès, l'inférence peut être exécutée, sinon vous devez vérifier l'implémentation du code shape\_infer() à l'étape 2. Ensuite, exécutez la simulation. Si les résultats de la simulation sont corrects, vous pouvez appeler l'interface rknn.export\_rknn() pour exporter le modèle RKNN. Sinon, vous devez vérifier le code compute() à l'étape 2.

<!-- source: EN PDF p90; unit 944 -->

##### 5\.5.2.2 Implémentation du code C de l'opérateur personnalisé, charger, enregistrer et exécuter via l'API RKNN. {#5522-c-code-implementation-of-the-custom-operator-load-register-and-execute-through-rknn-api}

<!-- source: EN PDF p90; unit 945 -->

1\. Basé sur la classe rknn\_custom\_op de rknn\_custom\_op.h, écrivez l'implémentation du code C de l'opérateur personnalisé. Une fois l'écriture terminée, remplissez les informations de la classe rknn\_custom\_op.

<!-- source: EN PDF p90; unit 946 -->

2\. Appelez rknn\_register\_custom\_ops() pour enregistrer les informations de la classe rknn\_custom\_op.

<!-- source: EN PDF p90; unit 947 -->

3\. Se référer au processus de l'API générale ou de l'API à copie zéro pour construire et déduire le modèle. Vous pouvez activer la fonction de journal détaillé du modèle et dump pour confirmer la justesse de l'implémentation de l'opérateur personnalisé.

<!-- source: EN PDF p90; unit 948 -->

##### 5\.5.2.3 Utiliser un appareil RKNN-Toolkit2 connecté à l'inférence ou à l'analyse de précision {#5523-use-rknn-toolkit2-device-connected-inference-or-accuracy-analysis}

<!-- source: EN PDF p90; unit 949 -->

Si l'utilisateur doit effectuer une analyse de précision connectée sur un modèle contenant un opérateur personnalisé, il doit compiler le code d'implémentation de la fonction callback de l'opérateur personnalisé dans .so, le placer dans le chemin spécifié, et redémarrer rknn\_server. Veuillez consulter le chapitre 5.5.4.4 pour plus de détails.

<!-- source: EN PDF p90; unit 950 -->

#### 5\.5.3 Processus de Python {#553-python-process}

<!-- source: EN PDF p90; unit 951 -->

Actuellement, seul le modèle onnx prend en charge les opérateurs personnalisés, permettant aux utilisateurs d'ajouter des opérateurs standard non-ONNX supportés par RKNN.

<!-- source: EN PDF p90; unit 952 -->

L'ajout d'un opérateur personnalisé standard non-ONNX est utilisé pour ajouter un nouvel opérateur qui n'existe pas dans la liste des opérateurs ONNX. En plus de satisfaire aux spécifications ONNX, l'opérateur doit également respecter les règles suivantes:

<!-- source: EN PDF p90; unit 953 -->

Le type op\_ de l'opérateur ne peut pas être le même que l'opérateur standard ONNX. Il est recommandé de commencer par le caractère "cst".

<!-- source: EN PDF p90; unit 954 -->

L'opérateur doit avoir une relation de connexion avec d'autres opérateurs, y compris la forme de chaque entrée/sortie, le type de données, etc.

<!-- source: EN PDF p90; unit 955 -->

Les attributs d'entrée de l'opérateur prennent en charge des valeurs uniques ou des tableaux de types bool, int32, float32 et int64.

<!-- source: EN PDF p90; unit 956 -->

La constante d'entrée de l'opérateur prend en charge les types bool, int32, float32 et int64. Ce type se réfère au type de données du modèle ONNX non quantifié.

<!-- source: EN PDF p90; unit 957 -->

Parce que l'opérateur standard non-ONNX n'est pas un opérateur standard dans le SPEC ONNX. Par conséquent, les utilisateurs doivent construire et exporter un modèle ONNX contenant l'opérateur standard non-ONNX via l'API ONNX ou l'API d'autres cadres.

<!-- source: EN PDF p90; unit 958 -->

Pour plus de commodité, une simple modification de la définition de Softmax est utilisée comme exemple pour construire un modèle ONNX contenant l'opérateur standard cstSoftmax non-ONNX. La méthode de modification est la suivante:

<!-- source: EN PDF p91; unit 959 -->

```text
import onnx

path="test_softmax.onnx"
model=onnx.load(path)

for node in model.graph.node:
  if node.op_type =="Softmax":
    node.op_type = "cstSoftmax"
    ... # Modify the attribute definition of cstSoftmax, etc
onnx.save(model, "./test_softmax_custom.onnx")
```

<!-- source: EN PDF p91; unit 960 -->

Après avoir construit un modèle onnx contenant des opérateurs personnalisés, vous pouvez utiliser Netron pour ouvrir le modèle ONNX et vérifier si l'opérateur personnalisé répond aux spécifications. Ensuite, vous pouvez implémenter la classe d'opérateur personnalisée, comme suit (en prenant Softmax comme exemple) :

<!-- source: EN PDF p91; unit 961 -->

```text
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
  op_type = 'cstSoftmax'
  def shape_infer(self, node, in_shapes, in_dtypes):
    out_shapes = in_shapes.copy()
    out_dtypes = in_dtypes.copy()
    return out_shapes, out_dtypes
  def compute(self, node, inputs):
    x = inputs[0]
    axis = get_node_attr(node, 'axis')
    x_max = np.max(x, axis=axis, keepdims=True)
    tmp = np.exp(x - x_max)
    s = np.sum(tmp, axis=axis, keepdims=True)
    outputs = [tmp / s]
    return outputs
```

<!-- source: EN PDF p91; unit 962 -->

L'opérateur personnalisé doit être une classe Python.

<!-- source: EN PDF p91; unit 963 -->

La classe opérateur personnalisée doit contenir une variable de chaîne nommée op\_type, qui est compatible avec le nom du type opérateur personnalisé dans l'ONNX.

<!-- source: EN PDF p91; unit 964 -->

La classe d'opérateur personnalisée doit contenir la fonction de membre shape\_infer(self, noeud, in\_shapes, in\_dtypes). Le nom de la fonction et le nom du paramètre doivent être cohérents, sinon une erreur sera signalée. Cette fonction est utilisée pour l'inférence de forme des opérateurs personnalisés. Parmi les nœuds, on trouve l'objet de l'opérateur ONNX, qui contient les attributs et les informations d'entrée et de sortie de l'opérateur personnalisé; in\_shapes est l'information de forme de toutes les entrées de l'opérateur, le format est [shape\_0, shape\_1 ...], et le type de forme de la liste est une liste; in\_dtypes est l'information de type d de toutes les entrées à l'opérateur, le format est [dtype\_0, dtype\_1 ...], et le type de dtype dans la liste est le dtype de numpy. De plus, cette fonction doit renvoyer toutes les informations de forme de sortie et les informations de dtype de l'opérateur, et le format est compatible avec in\_shapes et in\_dtypes.

<!-- source: EN PDF p91; unit 965 -->

La classe d'opérateur personnalisée doit contenir la fonction de calcul de membre (self, noeud, entrées), et le nom de la fonction et le nom du paramètre doivent être cohérents, sinon une erreur sera signalée. Cette fonction est utilisée pour inférence des opérateurs personnalisés. Parmi les nœuds, on trouve l'objet de noeud d'opérateur d'ONNX, qui contient les attributs et les informations d'entrée et de sortie de l'opérateur personnalisé; les entrées sont les données d'entrée de l'opérateur, et le format est [array\_0, array\_1, ...], et le type de dtype dans la liste est le ndarray de numpy. En outre, cette fonction doit renvoyer toutes les données de sortie de l'opérateur, dans le même format que les entrées.

<!-- source: EN PDF p92; unit 966 -->

Si l'opérateur personnalisé contient des attributs personnalisés, vous pouvez obtenir la valeur d'attribut de l'opérateur personnalisé à partir de rknn.api.custom\_op import get\_node\_attr.

<!-- source: EN PDF p92; unit 967 -->

Après avoir complété la classe d'opérateur personnalisée, vous pouvez enregistrer la classe d'opérateur via rknn.reg\_custom\_op(). Après l'enregistrement, vous pouvez appeler rknn.build() pour convertir et générer le modèle RKNN. Les classes d'opérateurs personnalisés peuvent assurer des fonctions normales telles que la conversion et l'inférence de modèles. L'implémentation spécifique est la suivante (en prenant Softmax comme exemple) :

<!-- source: EN PDF p92; unit 968 -->

```text
from rknn.api import RKNN
# Create RKNN object
rknn = RKNN(verbose=True)

# Pre-process config
print('--> Config model')
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82], quant_img_RGB2BGR=True,
target_platform='rk3566')
print('done')

print('--> Register cstSoftmax op')
ret = rknn.reg_custom_op(cstSoftmax())
if ret != 0:
  print('Register cstSoftmax op failed!')
  exit(ret)
print('done')

print('--> Loading model')
ret = rknn.load_onnx(model='mobilenet_v2.onnx')
if ret != 0:
  print('Load model failed!')
  exit(ret)
print('done')

# Build model
print('--> Building model')
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
if ret != 0:
  print('Build model failed!')
  exit(ret)
print('done')
```

<!-- source: EN PDF p92; unit 969 -->

rknn.reg\_custom\_op() doit être appelé entre rknn.config() et rknn.load\_xxx().

<!-- source: EN PDF p92; unit 970 -->

#### 5\.5.4 C Déploiement de l'API {#554-c-api-deployment}

<!-- source: EN PDF p92; unit 971 -->

Après avoir obtenu le modèle RKNN avec des opérateurs personnalisés, commencez à appeler l'API C pour le déploiement. Tout d'abord, la structure et l'interface des opérateurs personnalisés sont situées dans le rknn\_custom\_op.h, et le programme de développement doit inclure ce fichier tête. Le processus d'utilisation des opérateurs personnalisés est illustré dans la figure ci-dessous:

<!-- source: EN PDF p93; unit 972 -->

![Figure 5-13 C Processus d'appel API pour l'enregistrement des opérateurs personnalisés](/docs/rockchip-rknn-sdk-user-guide/assets/en-p093-figure-01.webp)

<!-- source: EN PDF p93; unit 973 -->

Figure 5-13 C Processus d'appel API pour l'enregistrement des opérateurs personnalisés

<!-- source: EN PDF p94; unit 974 -->

##### 5\.5.4.1 Initialiser la structure de l'opérateur personnalisé {#5541-initialize-custom-operator-structure}

<!-- source: EN PDF p94; unit 975 -->

Après avoir créé le contexte rknn, les développeurs doivent créer la structure rknn\_custom\_op et définir des informations d'opérateur personnalisées. Les informations de l'exploitant comprennent les suivantes:

<!-- source: EN PDF p94; unit 976 -->

version: La version de l'opérateur.

<!-- source: EN PDF p94; unit 977 -->

cible: Le moteur d'exécution de l'opérateur, prend actuellement en charge CPU et GPU.

<!-- source: EN PDF p94; unit 978 -->

op\_type: Le type d'opérateur, qui est le même que le type dans le modèle ONNX.

<!-- source: EN PDF p94; unit 979 -->

cl\_kernel\_name: cl\_kernel nom de la fonction du code OpenCL. Doit être configuré lors de l'enregistrement d'un opérateur GPU.

<!-- source: EN PDF p94; unit 980 -->

cl\_kernel\_source: Le chemin complet du fichier .cl de l'opérateur personnalisé ou de la chaîne du noyau OpenCL. Lorsque cl\_source\_size=0, il représente le chemin complet du fichier .cl; lorsque cl\_source\_size&gt;0, il représente la chaîne du code du noyau OpenCL. Doit être configuré lors de l'enregistrement d'un opérateur GPU.

<!-- source: EN PDF p94; unit 981 -->

cl\_source\_size: La taille de cl\_kernel\_source. La taille égale à 0 est un cas particulier, cela signifie que cl\_kernel\_source est le chemin.

<!-- source: EN PDF p94; unit 982 -->

cl\_build\_options: Options de compilation du noyau OpenCL, transmises en chaîne. Doit être configuré lors de l'enregistrement d'un opérateur GPU.

<!-- source: EN PDF p94; unit 983 -->

init: optionnel, appelé une fois dans rknn\_register\_custom\_ops.

<!-- source: EN PDF p94; unit 984 -->

prepare: optional, c'est une fonction de prétraitement callback. Chaque fois que rknn\_run exécutera prepare/compute\_native callback fonctions, l'ordre d'exécution est prepare, calcule/compute\_native last.

<!-- source: EN PDF p94; unit 985 -->

calcul : Doit être mis en œuvre, fonction de callback de calcul de l'opérateur, son entrée/sortie sont des données de format NCHW flot32 (onnx model si l'entrée/sortie est de type de données int64, il sera des données de format int64)

<!-- source: EN PDF p94; unit 986 -->

calcul\_native: réservé, veuillez définir NULL.

<!-- source: EN PDF p94; unit 987 -->

détruire : optionnel, exécuté une fois dans rknn\_destory.

<!-- source: EN PDF p94; unit 988 -->

Les spécifications de définition des paramètres de la fonction callback init/prepare/compute sont les suivantes:

<!-- source: EN PDF p94; unit 989 -->

rknn\_custom\_op\_context\* op\_ctx: informations contextuelles de la fonction callback op

<!-- source: EN PDF p94; unit 990 -->

rknn\_custom\_op\_tensor\* entrées: op entrées tensor données et informations

<!-- source: EN PDF p94; unit 991 -->

uint32\_t n\_inputs: nombre d'entrées op

<!-- source: EN PDF p94; unit 992 -->

rknn\_custom\_op\_tensor\* sorties: op sortie tensor données et informations

<!-- source: EN PDF p94; unit 993 -->

uint32\_t n\_outputs: nombre de sorties op

<!-- source: EN PDF p94; unit 994 -->

La fonction de callback de destruction n'a qu'un seul paramètre : rknn\_custom\_op\_context\* op\_ctx.

<!-- source: EN PDF p94; unit 995 -->

rknn\_custom\_op\_context

<!-- source: EN PDF p94; unit 996 -->

Contient une cible (dispositif de sauvegarde d'exécution), un contexte GPU, un contexte privé d'opérateur personnalisé et priv\_data, dont priv\_data est géré par le développeur (attribution, lecture, écriture et destruction). Le contexte GPU comprend cl\_context, cl\_command\_queue, et cl\_kernel pointeurs, qui peuvent être passés à conversion forcée de type pour obtenir l'objet OpenCL correspondant.

<!-- source: EN PDF p94; unit 997 -->

priv\_data est un pointeur que l'utilisateur peut choisir de configurer ou non. L'usage habituel est que l'utilisateur crée une ressource dans la fonction callback init(), pointe priv\_data à l'adresse mémoire et s'applique dans la fonction callback prepar()/compute(), finalement dans détruire des ressources dans la fonction callback de destruction().

<!-- source: EN PDF p94; unit 998 -->

rknn\_custom\_op\_tensor

<!-- source: EN PDF p94; unit 999 -->

Représente les informations de tenseur entrées/sorties, y compris le nom du tenseur, la forme, la taille, les paramètres de quantification, l'adresse de base virtuelle, fd, le décalage des données et d'autres informations.

<!-- source: EN PDF p95; unit 1000 -->

L'utilisateur n'a pas besoin de créer la mémoire d'entrée et de sortie de l'opérateur dans la fonction callback compute() . Les données correspondant à l'adresse virtuelle sont prêtes lors de l'entrée de la fonction callback compute(). La formule de calcul de l'adresse virtuelle est l'adresse effective de Tensor=adresse de base virtuelle + offset de données. Le virt\_addr du membre mem représente l'adresse de base virtuelle, et le offset du membre mem représente l'offset de données (en octets). L'utilisateur peut lire l'adresse effective du tenseur d'entrée dans la fonction callback, qui pointe vers les données de sortie calculées par l'opérateur de couche précédent, et l'adresse efficace du tenseur de sortie pour les points d'entrée qui seront envoyés à l'opérateur de couche suivant.

<!-- source: EN PDF p95; unit 1001 -->

rknn\_custom\_op\_attr

<!-- source: EN PDF p95; unit 1002 -->

Le développeur obtient les informations d'attribut en appelant l'interface rknn\_custom\_op\_get\_op\_attr() et en passant dans le champ d'attribut. Les informations d'attribut sont représentées par rknn\_custom\_op\_attr. Le tampon de type vide, dtype et nombre d'éléments dans rknn\_custom\_op\_attr représentent un segment de mémoire. Les développeurs peuvent obtenir un tableau du type numérique correspondant en cassant avec force le type de pointeur tampon en C/C++ basé sur le dtype.

<!-- source: EN PDF p95; unit 1003 -->

###### 5\.5.4.1.1 Fonction de rappel d'initialisation {#55411-init-callback-function}

<!-- source: EN PDF p95; unit 1004 -->

Il est utilisé pour analyser les informations de l'opérateur ou initialiser des tampons temporaires ou des tampons entrées/sorties, par exemple pour l'attribution d'un tampon temporaire. Le code de la fonction de rappel init est le suivant:

<!-- source: EN PDF p95; unit 1005 -->

Opérateur du processeur:

<!-- source: EN PDF p95; unit 1006 -->

```text
/**
* cpu kernel init callback for custom op
*/
int custom_op_init_callback(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
              rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("custom_op_init_callback\n");
  // create tmp buffer
  float* tmp_buffer = (float*)malloc(inputs[0].attr.n_elems * sizeof(float));
  op_ctx->priv_data = tmp_buffer;
  return 0;
}
```

<!-- source: EN PDF p95; unit 1007 -->

Opérateur du GPU:

<!-- source: EN PDF p95; unit 1008 -->

```text
/**
* opencl kernel init callback for custom op
* */
int relu_init_callback_gpu(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
             rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("relu_init_callback_gpu\n");
  // 获取opencl context
  cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

  // create tmp cl buffer
  cl_mem* memObject = (cl_mem*)malloc(sizeof(cl_mem) * 2);
  memObject[0] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, inputs[0].attr.size, NULL, NULL);
  memObject[1] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, outputs[0].attr.size, NULL, NULL);
  op_ctx->priv_data = memObject;
  return 0;
}
```

<!-- source: EN PDF p96; unit 1009 -->

###### 5\.5.4.1.2 Préparer la fonction de rappel {#55412-prepare-callback-function}

<!-- source: EN PDF p96; unit 1010 -->

Cette fonction de callback est appelée pour chaque inférence de cadre et est actuellement réservée pour l'avenir.

<!-- source: EN PDF p96; unit 1011 -->

###### 5\.5.4.1.3 Fonction de rappel de calcul {#55413-compute-callback-function}

<!-- source: EN PDF p96; unit 1012 -->

C'est la fonction de calcul pour un opérateur personnalisé, et les développeurs doivent compléter la fonction de base pour l'entrée/sortie avec le format NCHW ou UNDEFINED et le type de données float32.

<!-- source: EN PDF p96; unit 1013 -->

1\. Calculer le callback(CPU)

<!-- source: EN PDF p96; unit 1014 -->

En supposant que la fonction softmax fonctionne, la fonction de calcul de l'opérateur CPU comme exemple ci-dessous:

<!-- source: EN PDF p96; unit 1015 -->

```text
/**
* float32 kernel implemetation sample for custom op
* */
int compute_custom_softmax_float32(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t
n_inputs,
                 rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  unsigned char* in_ptr = (unsigned char*)inputs[0].mem.virt_addr + inputs[0].mem.offset;
  unsigned char* out_ptr = (unsigned char*)outputs[0].mem.virt_addr + outputs[0].mem.offset;
  int axis = 0;
  const float* in_data = (const float*)in_ptr;
  float* out_data = (float*)out_ptr;
  std::string name = "";
  rknn_custom_op_attr op_name;
  rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
  if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
    name = (char*)op_name.data;
  }

  rknn_custom_op_attr op_attr;
  rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
  if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
    axis = ((int64_t*)op_attr.data)[0];
  }

  printf("op name = %s, axis = %d\n", name.c_str(), axis);
  float* tmp_buffer = (float*)op_ctx->priv_data;
  // kernel implemetation for custom op
  {
    int inside = 1;
    int outside = 1;
    int channel = 1;

    while (axis < 0) {
      axis += inputs[0].attr.n_dims;
    }

    for (int i = 0; i < axis; i++) {
      outside *= inputs[0].attr.dims[i];
    }
    channel = inputs[0].attr.dims[axis];
    for (int i = axis; i < inputs[0].attr.n_dims; i++) {
      inside *= inputs[0].attr.dims[i];
    }
    for (int y = 0; y < outside; y++) {
      const float* src_y = in_data + y * inside;
      float* dst_y = out_data + y * inside;
      float max_data = -FLT_MAX;
      float sum_data = 0.0f;

      for (int i = 0; i < inside; ++i) {
        max_data = fmaxf(max_data, src_y[i]);
      }
      for (int i = 0; i < inside; ++i) {
        tmp_buffer[i] = expf(src_y[i] - max_data);
        sum_data += tmp_buffer[i];
      }
      for (int i = 0; i < inside; ++i) {
        dst_y[i] = tmp_buffer[i] / sum_data;
      }
    }
  }
  return 0;
}
```

<!-- source: EN PDF p97; unit 1017 -->

2\. Calculer le callback(GPU)

<!-- source: EN PDF p97; unit 1018 -->

Pour les opérateurs GPU, les développeurs peuvent effectuer les étapes suivantes de la fonction callback :

<!-- source: EN PDF p97; unit 1019 -->

Les développeurs peuvent récupérer les objets cl\_context, cl\_command\_queue et cl\_kernel à partir du gpu\_ctx dans le rknn\_custom\_op\_context. Ce processus exige des développeurs pour effectuer des conversions de type de données.

<!-- source: EN PDF p97; unit 1020 -->

Si nécessaire, cl\_mem tampon objet d'entrée ou de sortie op créé par l'utilisateur.

<!-- source: EN PDF p97; unit 1021 -->

Définissez les paramètres de fonction du cl\_kernel.

<!-- source: EN PDF p97; unit 1022 -->

Les données tampons d'entrée du noyau OpenCL ne prennent actuellement en charge que le type de données flottantes; d'autres types ne sont pas pris en charge.

<!-- source: EN PDF p97; unit 1023 -->

Dans le cas d'une utilisation à copie zéro, les développeurs peuvent utiliser clImportMemoryARM pour aider à cartographier la mémoire du tenseur d'entrée à la structure cl\_mem dans OpenCL. Le tenseur d'entrée contient déjà les données d'entrée, de sorte que les développeurs n'ont pas besoin de copier à nouveau. Ce processus peut également être géré dans la fonction callback init, et ensuite la structure cl\_mem peut être enregistrée dans le membre priv\_data. Enfin, récupérer et utiliser les données priv\_data dans le callback de calcul.

<!-- source: EN PDF p97; unit 1024 -->

Exécuter le cl\_kernel de manière à bloquer.

<!-- source: EN PDF p97; unit 1025 -->

Les données d'entrée dans le noyau CL sont fournies au format NCHW.

<!-- source: EN PDF p97; unit 1026 -->

Si le développeur a besoin du processeur pour accéder aux données après la fin de l'opération GPU, le développeur doit actualiser le cache de la sortie Tensor en appelant la fonction rknn\_mem\_sync avant de lire les données.

<!-- source: EN PDF p97; unit 1027 -->

Supposons que le développeur veut implémenter un calque personnalisé pour compléter la fonction relu. Voici des exemples de fonctions de calcul de l'opérateur GPU :

<!-- source: EN PDF p97; unit 1028 -->

```text
/**
* opencl kernel init callback for custom op
* */
int compute_custom_relu_float32(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t
num_inputs,
                rknn_custom_op_tensor* outputs, uint32_t num_outputs)
{
   std::string name = "";
   rknn_custom_op_attr op_name;
   rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
   if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
     name = (char*)op_name.data;
   }

   // // save input npy
   // char output_path[PATH_MAX];
   // sprintf(output_path, "%s/cpu_input%d.npy", ".", 0);
   // save_npy(output_path, (float*)in_data, &inputs[0].attr);

   // get context
   cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

   // get command queue
   cl_command_queue queue = (cl_command_queue)op_ctx->gpu_ctx.cl_command_queue;

   // get kernel
   cl_kernel kernel = (cl_kernel)op_ctx->gpu_ctx.cl_kernel;

   // import input/output buffer
   const cl_import_properties_arm props[3] = {
     CL_IMPORT_TYPE_ARM,
     CL_IMPORT_TYPE_DMA_BUF_ARM,
     0,
   };

   cl_int status;
   cl_mem inObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props, &inputs[0].mem.fd,
                     inputs[0].mem.offset + inputs[0].mem.size, &status);
   if (status != CL_SUCCESS) {
     printf("Tensor: %s clImportMemoryARM failed\n", inputs[0].attr.name);
   }
   cl_mem outObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props, &outputs[0].mem.fd,
                     outputs[0].mem.offset + outputs[0].mem.size, &status);
   if (status != CL_SUCCESS) {
     printf("Tensor: %s clImportMemoryARM failed\n", outputs[0].attr.name);
   }

   int in_type_bytes = get_type_bytes(inputs[0].attr.type);
   int out_type_bytes = get_type_bytes(outputs[0].attr.type);
   int in_offset = inputs[0].mem.offset / in_type_bytes;
   int out_offset = outputs[0].mem.offset / out_type_bytes;
   unsigned int elems = inputs[0].attr.n_elems;

   // set kernel args
   int argIndex = 0;
   clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &inObject);
   clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &outObject);
   clSetKernelArg(kernel, argIndex++, sizeof(int), &in_offset);
   clSetKernelArg(kernel, argIndex++, sizeof(int), &out_offset);
   clSetKernelArg(kernel, argIndex++, sizeof(unsigned int), &elems);

   // set global worksize
   const size_t global_work_size[3] = {elems, 1, 1};
  // enqueueNDRangeKernel
  clEnqueueNDRangeKernel(queue, kernel, 1, NULL, global_work_size, NULL, 0, NULL, NULL);

  // finish command queue
  clFinish(queue);

  // //cpu access data after sync to device
  // rknn_mem_sync(&outputs[0].mem, RKNN_MEMORY_SYNC_FROM_DEVICE);
  // // save output npy
  // char output_path[PATH_MAX];
  // sprintf(output_path, "%s/cpu_output%d.npy", ".", 0);
  // unsigned char* out_data = (unsigned char*)outputs[0].mem.virt_addr+outputs[0].mem.offset;
  // save_npy(output_path, (float*)out_data, &inputs[0].attr);
  return 0;
}
```

<!-- source: EN PDF p99; unit 1031 -->

###### 5\.5.4.1.4 Détruire la fonction de rappel {#55414-destroy-callback-function}

<!-- source: EN PDF p99; unit 1032 -->

Il est utilisé pour détruire les tampons temporaires ou les tampons d'entrée/sortie des opérateurs personnalisés. Le code d'échantillonnage pour détruire le tampon temporaire est le suivant:

<!-- source: EN PDF p99; unit 1033 -->

Opérateur de processeur

<!-- source: EN PDF p99; unit 1034 -->

```text
/**
* cpu kernel destroy callback for custom op
*/
int custom_op_destroy_callback(rknn_custom_op_context* op_ctx)
{
  printf("custom_op_destroy_callback\n");
  // clear tmp buffer
  free(op_ctx->priv_data);
  return 0;
}
```

<!-- source: EN PDF p99; unit 1035 -->

Opérateur GPU

<!-- source: EN PDF p99; unit 1036 -->

```text
/**
* opencl kernel destroy callback for custom op
*/
int relu_destroy_callback_gpu(rknn_custom_op_context* op_ctx)
{
  // clear tmp buffer
  printf("relu_destroy_callback_gpu\n");
  cl_mem* memObject = (cl_mem*)op_ctx->priv_data;
  clReleaseMemObject(memObject[0]);
  clReleaseMemObject(memObject[1]);
  free(memObject);
  return 0;
}
```

<!-- source: EN PDF p100; unit 1037 -->

##### 5\.5.4.2 Enregistrer l'opérateur personnalisé {#5542-register-custom-operator}

<!-- source: EN PDF p100; unit 1038 -->

Après avoir défini la structure rknn\_custom\_op, vous devez appeler rknn\_register\_custom\_ops() pour l'enregistrer dans rknn\_context. Cette interface permet d'enregistrer plusieurs opérateurs personnalisés en même temps.

<!-- source: EN PDF p100; unit 1039 -->

Après avoir complété la fonction de callback de calcul du CPU, l'exemple de code pour enregistrer un opérateur personnalisé du CPU nommé "cstSoftmax" et "ArgMax" est le suivant:

<!-- source: EN PDF p100; unit 1040 -->

Opérateur de processeur

<!-- source: EN PDF p100; unit 1041 -->

```text
// CPU operators
rknn_custom_op user_op[2];
memset(user_op, 0, 2 * sizeof(rknn_custom_op));
strncpy(user_op[0].op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op[0].version = 1;
user_op[0].target = RKNN_TARGET_TYPE_CPU;
user_op[0].init = custom_op_init_callback;
user_op[0].compute = compute_custom_softmax_float32;
user_op[0].destroy = custom_op_destroy_callback;

strncpy(user_op[1].op_type, "ArgMax", RKNN_MAX_NAME_LEN - 1);
user_op[1].version = 1;
user_op[1].target = RKNN_TARGET_TYPE_CPU;
user_op[1].init = custom_op_init_callback;
user_op[1].compute = compute_custom_argmax_float32;
user_op[1].destroy = custom_op_destroy_callback;

ret = rknn_register_custom_ops(ctx, user_op, 2);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p100; unit 1042 -->

Opérateur GPU

<!-- source: EN PDF p100; unit 1043 -->

Pour les opérateurs GPU, l'enregistrement du noyau OpenCL est supporté de deux manières : chaîne constante ou chemin de fichier. Lorsque cl\_source\_size dans la structure rknn\_custom\_op est égale à 0, cl\_kernel\_source représente le chemin de fichier du noyau OpenCL. Lorsque cl\_source\_size est supérieur à 0, cl\_kernel\_source représente la chaîne de fonction du noyau OpenCL. Le code d'exemple du noyau OpenCL avec fonction relu enregistrée comme une chaîne est le suivant:

<!-- source: EN PDF p100; unit 1044 -->

```text
char* cl_kernel_source = "#pragma OPENCL EXTENSION cl_arm_printf : enable"
  "#pragma OPENCL EXTENSION cl_khr_fp16 : enable "
  " __kernel void relu_float(__global const float* input, __global float* output, int "
  "in_offset, int out_offset, const unsigned int elems) "
  "{"
  " int gid = get_global_id(0);"
  " if (gid < elems) {"
  " float in_value = input[in_offset + gid];"
  " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
  " }"
  "}"
  "__kernel void relu_half(__global const half* input, __global half* output, int in_offset, "
  "int out_offset, const unsigned int elems)"
  "{"
  " int gid = get_global_id(0);"
  " if (gid < elems) {"
  " half in_value = input[in_offset + gid];"
  " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
  " }"
  "}";
```

<!-- source: EN PDF p101; unit 1046 -->

Après avoir complété la fonction du noyau OpenCL et la fonction de callback de calcul GPU, vous pouvez définir le tableau de structure rknn\_custom\_op et enregistrer l'opérateur GPU. Le code type pour l'enregistrement de l'opérateur GPU est le suivant:

<!-- source: EN PDF p101; unit 1047 -->

```text
// GPU operators
rknn_custom_op user_op[1];
memset(user_op, 0, sizeof(rknn_custom_op));
strncpy(user_op->op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op->version = 1;
user_op->target = RKNN_TARGET_TYPE_GPU;
user_op->init = relu_init_callback_gpu;
user_op->compute = compute_custom_relu_float32;
user_op->destroy = relu_destroy_callback_gpu;
#ifdef LOAD_FROM_PATH
user_op->cl_kernel_source = "./custom_op.cl";
user_op->cl_source_size = 0;
#else
user_op->cl_kernel_source = cl_kernel_source;
user_op->cl_source_size = strlen(cl_kernel_source);
#endif
strcpy(user_op->cl_kernel_name, "relu_float");

ret = rknn_register_custom_ops(ctx, user_op, 1);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p101; unit 1048 -->

Avant d'enregistrer et d'appeler cette interface, vous devez définir clairement le type op\_type de l'opérateur personnalisé, préparer les informations de l'opérateur et configurer le tableau rknn\_custom\_op. Chaque type d'opérateur personnalisé doit appeler l'interface d'enregistrement une fois, et les opérateurs du même type sur le réseau doivent être appelés une seule fois.

<!-- source: EN PDF p101; unit 1049 -->

##### 5\.5.4.3 Inférence du modèle {#5543-model-inference}

<!-- source: EN PDF p101; unit 1050 -->

Après avoir enregistré tous les opérateurs, vous pouvez utiliser l'API générale ou le processus d'API à copie zéro pour compléter l'inférence.

<!-- source: EN PDF p101; unit 1051 -->

##### 5\.5.4.4 Analyse de l'exactitude des dispositifs connectés {#5544-connected-device-accuracy-analysis}

<!-- source: EN PDF p101; unit 1052 -->

La fonction de débogage connectée par carte des opérateurs personnalisés exige que la version rknn\_server &gt;= 1.6.0.

<!-- source: EN PDF p101; unit 1053 -->

Lors du débogage connecté, rknn\_server utilisera dlopen pour ouvrir la bibliothèque de plugins utilisateur personnalisée d'un répertoire spécifique afin d'obtenir des informations sur les opérateurs. Pour l'enregistrement des opérateurs personnalisés dans la bibliothèque de plugins, l'utilisateur doit implémenter une fonction appelée get\_rknn\_custom\_op( ).

<!-- source: EN PDF p101; unit 1054 -->

Si l'utilisateur doit effectuer une analyse de précision de l'appareil connecté sur un modèle contenant des opérateurs personnalisés, les étapes spécifiques sont les suivantes:

<!-- source: EN PDF p101; unit 1055 -->

1\. Implémentez une fonction get\_rknn\_custom\_op() et la fonction callback nécessaire, et compilez-la dans une bibliothèque correspondant au système. Le nom de la bibliothèque de plugin compilé doit être préfixé avec "librkcst\_", par exemple, le nom de la bibliothèque est librkcst\_relu.so.

<!-- source: EN PDF p101; unit 1056 -->

2\. Placez le plugin dans /vendor/lib64/ (bras Android64-v8a) ou /usr/lib/rknpu/op\_plugins (Linux)

<!-- source: EN PDF p102; unit 1057 -->

3\. Utilisez l'interface Python de RKNN-Toolkit2 sur l'ordinateur pour effectuer une analyse de précision de l'appareil connecté.

<!-- source: EN PDF p102; unit 1058 -->

Le code type de la fonction get\_rknn\_custom\_op est le suivant:

<!-- source: EN PDF p102; unit 1059 -->

```text
/**
 * To obtain operator information to be registered, a plugin library must have one and only one of this function.
 */
RKNN_CUSTOM_OP_EXPORT rknn_custom_op* get_rknn_custom_op()
{
  // register a custom op
  memset(&user_op, 0, sizeof(rknn_custom_op));
  strncpy(user_op.op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
  user_op.version = 1;
  user_op.target = RKNN_TARGET_TYPE_CPU;
  user_op.init = custom_op_init_callback;
  user_op.compute = compute_custom_softmax_float32;
  user_op.destroy = custom_op_destroy_callback;
  return &user_op;
}
```

<!-- source: EN PDF p102; unit 1060 -->

La fonction get\_rknn\_custom\_op doit ajouter l'attribut RKNN\_CUSTOM\_OP\_EXPORT pour permettre au plugin d'exporter le symbole de fonction get\_rknn\_custom\_op.

<!-- source: EN PDF p102; unit 1061 -->

rknn\_server appelle dlopen pour obtenir tous les fichiers de bibliothèque dans un répertoire spécifique, puis utilise la fonction dlsym pour obtenir le pointeur de fonction get\_rknn\_custom\_op. La structure de l'opérateur personnalisé peut être obtenue en appelant le pointeur de fonction. Le code de l'échantillon est le suivant:

<!-- source: EN PDF p102; unit 1062 -->

```text
std::vector<std::string> get_all_plugin_paths(std::string plugin_dir)
{
  std::vector<std::string> plugin_paths;
  if (access(plugin_dir.c_str(), 0) != 0) {
    fprintf(stderr, "Can not access plugin directory: %s, please check it!\n", plugin_dir.c_str());
  }

  DIR* dir;
  struct dirent* ent;
  const char* prefix = RKNN_CSTOP_PLUGIN_PREFIX; // All library file names should start with this prefix

  if ((dir = opendir(plugin_dir.c_str())) != NULL) {
    while ((ent = readdir(dir)) != NULL) {
      if (ent->d_type == DT_REG) {
        const char* filename = ent->d_name;
        size_t len = strlen(filename);

        if (len > 10 && strncmp(filename, prefix, strlen(prefix)) == 0) {
          printf("Found plugin: %s file in %s\n", filename, plugin_dir.c_str());
          plugin_paths.push_back(plugin_dir + "/" + filename);
        }
      }
    }
    closedir(dir);
  } else {
    fprintf(stderr, "Unable to open directory");
  }
  return plugin_paths;
}

// the default path of the custom operator plugin libraries
std::string plugin_dir =
#if defined(__ANDROID__)
# if defined(__aarch64__)
  "/vendor/lib64/";
# else
  "/vendor/lib/";
# endif // __aarch64__
#elif defined(__linux__)
  "/usr/lib/rknpu/op_plugins/";
#endif

std::vector<std::string> plugin_paths = get_all_plugin_paths(plugin_dir);
std::vector<void*> so_handles;
for (auto path : plugin_paths) {
  printf("load plugin %s\n", path.c_str());
  void* plugin_lib = dlopen(path.c_str(), RTLD_NOW);
  char* error = dlerror();
  if (error != NULL) {
    fprintf(stderr, "dlopen %s fail: %s.\nPlease try to set 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:%s'\n",
        path.c_str(), error, plugin_dir.c_str());
    dlclose(plugin_lib);
    return -1;
  }
  printf("dlopen %s successfully!\n", path.c_str());
  get_custom_op_func custom_op_func = (get_custom_op_func)dlsym(plugin_lib, "get_rknn_custom_op");
  error = dlerror();
  if (error != NULL) {
    fprintf(stderr, "dlsym fail: %s\n", error);
    dlclose(plugin_lib);
    return -1;
  }

  rknn_custom_op* user_op = custom_op_func();
  ret = rknn_register_custom_ops(ctx, user_op, 1);
  if (ret < 0) {
    printf("rknn_register_custom_ops fail! ret = %d\n", ret);
    return -1;
  }
  so_handles.push_back(plugin_lib);
}
```

<!-- source: EN PDF p103; unit 1064 -->

La bibliothèque plugin a les avis suivants:

<!-- source: EN PDF p103; unit 1065 -->

Une bibliothèque de plugins opérateur personnalisé ne peut enregistrer qu'un seul opérateur personnalisé. Si vous devez enregistrer plusieurs opérateurs personnalisés, vous devez créer plusieurs bibliothèques de plugins.

<!-- source: EN PDF p103; unit 1066 -->

Le nom de la bibliothèque du plugin doit commencer par "librkcst\_" et se terminer par .so.

<!-- source: EN PDF p103; unit 1067 -->

Si c'est une bibliothèque de plugins implémentée en code C++, afin d'ouvrir correctement les symboles de fonction dans l'interface C, les macros suivantes doivent être ajoutées avant et après la définition de la fonction:

<!-- source: EN PDF p104; unit 1068 -->

```text
#ifdef __cplusplus
extern "C" {
#endif

//code

#ifdef __cplusplus
} // extern "C"
#endif
```

<!-- source: EN PDF p104; unit 1069 -->

Si la dlopen ne charge pas la bibliothèque de plugins, il est nécessaire de vérifier si la variable d'environnement LD\_LIBRARY\_PATH est définie et de vérifier que le répertoire contenant la bibliothèque de plugins est inclus dans le chemin spécifié.

<!-- source: EN PDF p104; unit 1070 -->

### 5\.6 Enseignement multi-lots {#56-multi-batch-instruction}

<!-- source: EN PDF p104; unit 1071 -->

#### 5\.6.1 Principe multi-lots {#561-multi-batch-principle}

<!-- source: EN PDF p104; unit 1072 -->

Il y a trois cœurs dans le NPU RK3588 et deux coeurs dans le NPU RK3576. Pour rendre l'inférence multi- lots plus efficace, une méthode d'inférence multi-lots est fournie. Lorsque plusieurs lots sont activés, rknn\_dup\_context sera appelé en interne pour copier le contexte (rknn\_dup\_context ne copie que l'Internal du contexte, et le Poids sera réutilisé). Copier une fois lorsque rknn\_batch\_size=2, et copier deux fois lorsque rknn\_batch\_size &gt;=3 (il n'y a que 3 cœurs fonctionnant en même temps et copie seulement deux fois pour éviter les gaspillages de mémoire). Chaque noyau de contexte\_mask sera réglé à 0 pour permettre l'établissement automatique de programmation dans plusieurs cœurs. Lorsque rknn\_run() est exécuté, un pool de threads sera créé en interne et trois threads seront appelés à infernence trois contextes en même temps.

<!-- source: EN PDF p104; unit 1073 -->

![Figure 5-14 Principe interne multi-lots](/docs/rockchip-rknn-sdk-user-guide/assets/en-p104-figure-01.webp)

<!-- source: EN PDF p104; unit 1074 -->

Figure 5-14 Principe interne multi-lots

<!-- source: EN PDF p105; unit 1075 -->

#### 5\.6.2 Utilisation multi-lots {#562-multi-batch-usage}

<!-- source: EN PDF p105; unit 1076 -->

L'utilisation de multi-lots est la suivante:

<!-- source: EN PDF p105; unit 1077 -->

1\. Activer les paramètres multi-lots sur Python :

<!-- source: EN PDF p105; unit 1078 -->

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', rknn_batch_size=3)
```

<!-- source: EN PDF p105; unit 1079 -->

Afin d'obtenir des performances optimales, il est recommandé que rknn\_batch\_size soit un multiple de 3 pour RK3588 et de 2 pour RK3576.

<!-- source: EN PDF p105; unit 1080 -->

2\. Il est recommandé d'utiliser l'interface à copie zéro

<!-- source: EN PDF p105; unit 1081 -->

#### 5\.6.3 Paramètres d'entrée et de sortie multi-lots {#563-multi-batch-input-and-output-settings}

<!-- source: EN PDF p105; unit 1082 -->

Lorsque la fonction multi-batch est activée, la taille d'entrée et de sortie est rknn\_batch\_size fois quand elle est désactivée. Chaque contexte calculera son propre décalage d'entrée, prendra les données d'entrée selon ce décalage d'entrée pour l'inférence, puis calculera son propre décalage de sortie, et écrira sa propre sortie selon ce décalage de sortie. Prenant le deuxième lot comme exemple, le décalage d'entrée est l'entrée\_size interrogée divisée par rknn\_batch\_size, et l'offset de sortie est la sortie\_size interrogée divisée par rknn\_batch\_size.

<!-- source: EN PDF p105; unit 1083 -->

![Figure 5-15 Dépassement de l'adresse interne d'entrée et de sortie multi-blocs](/docs/rockchip-rknn-sdk-user-guide/assets/en-p105-figure-01.webp)

<!-- source: EN PDF p105; unit 1084 -->

Figure 5-15 Dépassement de l'adresse interne d'entrée et de sortie multi-blocs

<!-- source: EN PDF p106; unit 1085 -->

### 5\.7 RK3588/RK3576 NPU SRAM {#57-rk3588rk3576-npu-sram}

<!-- source: EN PDF p106; unit 1086 -->

RK3588 SOC contient 1MB de SRAM en interne, dont 956KB peut être utilisé par diverses IP sur le SOC. Il prend en charge l'allocation désignée pour RKNPU.

<!-- source: EN PDF p106; unit 1087 -->

RK3576 SOC contient 512KB de SRAM en interne, dont 480KB peut être utilisé par diverses IP sur le SOC. Il prend en charge l'allocation désignée pour RKNPU.

<!-- source: EN PDF p106; unit 1088 -->

SRAM peut aider les applications RKNPU à réduire la pression de bande passante DDR, mais il peut avoir un certain impact sur le temps d'inférence.

<!-- source: EN PDF p106; unit 1089 -->

#### 5\.7.1 RKNPU Exigences environnementales {#571-rknpu-environmental-requirements}

<!-- source: EN PDF p106; unit 1090 -->

##### 5\.7.1.1 Exigences relatives à l'environnement du noyau {#5711-kernel-environment-requirements}

<!-- source: EN PDF p106; unit 1091 -->

RKNPU pilote version&gt;=0,8.0

<!-- source: EN PDF p106; unit 1092 -->

La configuration du noyau doit activer CONFIG\_ROCKCHIP\_RKNPU\_SRAM=y

<!-- source: EN PDF p106; unit 1093 -->

Le chemin de configuration du système Android est comme suit:

<!-- source: EN PDF p106; unit 1094 -->

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_defconfig
```

<!-- source: EN PDF p106; unit 1095 -->

Le chemin de configuration du système Linux est le suivant:

<!-- source: EN PDF p106; unit 1096 -->

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_linux_defconfig
```

<!-- source: EN PDF p106; unit 1097 -->

Le DTS correspondant du noyau doit être attribué à RKNPU à partir du système SRAM.

<!-- source: EN PDF p106; unit 1098 -->

Abandonnez la taille requise de SRAM du système à RKNPU. La taille maximale qui peut être attribuée à RK3588 est 956KB, et la taille maximale qui peut être attribuée à RK3576 est 480KB, et la taille doit être alignée 4K.

<!-- source: EN PDF p106; unit 1099 -->

Note : SRAM peut avoir été attribué à d'autres IPs du système par défaut, comme le module codec. Les zones SRAM attribuées à chaque IP ne peuvent pas se chevaucher, sinon il y aura confusion des données provoquée par la lecture et l'écriture simultanées.

<!-- source: EN PDF p106; unit 1100 -->

Voici un exemple d'attribution de 956KB à RK3588 et 480KB à RK3576 pour RKNPU

<!-- source: EN PDF p106; unit 1101 -->

RK3588:

<!-- source: EN PDF p106; unit 1102 -->

```text
syssram: sram@ff001000 {
  compatible = "mmio-sram";
  reg = <0x0 0xff001000 0x0 0xef000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0xff001000 0xef000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu_sram@0 {
    reg = <0x0 0xef000>; // 956KB
  };
};
```

<!-- source: EN PDF p106; unit 1103 -->

Montez le SRAM alloué au nœud RKNPU et modifiez le fichier dtsi comme indiqué ci-dessous:

<!-- source: EN PDF p107; unit 1104 -->

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
```

<!-- source: EN PDF p107; unit 1105 -->

```text
rknpu: npu@fdab0000 {
  compatible = "rockchip,rk3588-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

<!-- source: EN PDF p107; unit 1106 -->

RK3576:

<!-- source: EN PDF p107; unit 1107 -->

```text
sram: sram@3ff88000 {
  compatible = "mmio-sram";
  reg = <0x0 0x3ff88000 0x0 0x78000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0x3ff88000 0x78000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu-sram@0 {
      reg = <0x0 0x78000>; // 480KB
  };
};
```

<!-- source: EN PDF p107; unit 1108 -->

Montez le SRAM alloué au nœud RKNPU et modifiez le fichier dtsi comme indiqué ci-dessous:

<!-- source: EN PDF p107; unit 1109 -->

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3576.dtsi
```

<!-- source: EN PDF p107; unit 1110 -->

```text
rknpu: npu@27700000 {
  compatible = "rockchip,rk3576-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

<!-- source: EN PDF p107; unit 1111 -->

##### 5\.7.1.2 RKNN SDK Version Exigences {#5712-rknn-sdk-version-requirments}

<!-- source: EN PDF p107; unit 1112 -->

RKNPU Library Runtime (librknnrt.so) version &gt;=1.6.0

<!-- source: EN PDF p107; unit 1113 -->

#### 5\.7.2 Utilisation {#572-usage}

<!-- source: EN PDF p107; unit 1114 -->

Spécifiez RKNN\_FLAG\_ENABLE\_SRAM dans le paramètre drapeaux de l'interface rknn\_init() pour activer SRAM dans ce contexte.

<!-- source: EN PDF p107; unit 1115 -->

Par exemple :

<!-- source: EN PDF p107; unit 1116 -->

```text
ret = rknn_init(&ctx, rknn_model, size, RKNN_FLAG_ENABLE_SRAM, NULL);
```

<!-- source: EN PDF p107; unit 1117 -->

Lorsque RKNN\_FLAG\_ENABLE\_SRAM est configuré, le maximum de mémoire sera attribué à partir de la mémoire SRAM disponible du système comme mémoire de tension interne du modèle.

<!-- source: EN PDF p108; unit 1118 -->

Remarque :

<!-- source: EN PDF p108; unit 1119 -->

Lorsque SRAM est occupé par un certain contexte rknn, d'autres contextes rknn ne supportent pas la réutilisation de SRAM de ce segment. La fonction RKNN\_FLAG\_SHARE\_SRAM dans rknn\_api.h n'a pas encore été implémentée.

<!-- source: EN PDF p108; unit 1120 -->

Lorsqu'un certain contexte de rknn n'occupe pas tous les SRAM, le reste de ces SRAM peut être utilisé par d'autres contextes de rknn.

<!-- source: EN PDF p108; unit 1121 -->

#### 5\.7.3 Débogue {#573-debug}

<!-- source: EN PDF p108; unit 1122 -->

##### 5\.7.3.1 Activer la requête SRAM {#5731-query-sram-enable}

<!-- source: EN PDF p108; unit 1123 -->

Vérifiez si SRAM est activé dans le journal du noyau de démarrage, y compris la plage d'adresses et les informations de taille du SRAM spécifié pour RKNPU, comme indiqué ci-dessous:

<!-- source: EN PDF p108; unit 1124 -->

```text
rk3588_s:/ # dmesg | grep rknpu -i
RKNPU fdab0000.npu: RKNPU: sram region: [0x00000000ff001000, 0x00000000ff0f0000), sram size: 0xef000
```

<!-- source: EN PDF p108; unit 1125 -->

##### 5\.7.3.2 Requête sur l'utilisation de la RAM {#5732-query-sram-usage}

<!-- source: EN PDF p108; unit 1126 -->

L'utilisation de SRAM peut être interrogée par des nœuds

<!-- source: EN PDF p108; unit 1127 -->

Voici un diagramme de BRAM inutilisé, chaque point représente la taille de 4K

<!-- source: EN PDF p108; unit 1128 -->

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [................................]
[001] [................................]
[002] [................................]
[003] [................................]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 0, free: 978944
# Unit is Byte
```

<!-- source: EN PDF p108; unit 1129 -->

Ce qui suit est un diagramme de bits après l'utilisation de 512KB SRAM

<!-- source: EN PDF p108; unit 1130 -->

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [********************************]
[001] [********************************]
[002] [********************************]
[003] [********************************]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 524288, free: 454656
# Unit is Byte
```

<!-- source: EN PDF p109; unit 1131 -->

##### 5\.7.3.3 Requête de la taille de SRAM par l'intermédiaire de l'API RKNN {#5733-query-sram-size-through-rknn-api}

<!-- source: EN PDF p109; unit 1132 -->

Interroger les informations de taille de SRAM par l'intermédiaire de l'interface RKNN\_QUERY\_MEM\_SIZE de rknn\_query()

<!-- source: EN PDF p109; unit 1133 -->

```text
typedef struct _rknn_mem_size {
  uint32_t total_weight_size;
  uint32_t total_internal_size;
  uint64_t total_dma_allocated_size;
  uint32_t total_sram_size;
  uint32_t free_sram_size;
  uint32_t reserved[10];
} rknn_mem_size;
```

<!-- source: EN PDF p109; unit 1134 -->

Parmi le total\_sram\_size indique la taille totale de SRAM attribuée par le système à RKNPU, l'unité est Byte.

<!-- source: EN PDF p109; unit 1135 -->

free\_sram\_size indique la taille de SRAM qui peut être utilisée par le RKNPU restant, unité est Byte

<!-- source: EN PDF p109; unit 1136 -->

##### 5\.7.3.4 Modèle de requête OCUPANCE DE LA RAM {#5734-query-model-sram-occupancy}

<!-- source: EN PDF p109; unit 1137 -->

Dans l'environnement de périphérique RKNPU, définissez les variables d'environnement suivantes avant d'exécuter l'application RKNN pour imprimer la prédiction d'utilisation SRAM:

<!-- source: EN PDF p109; unit 1138 -->

```text
export RKNN_LOG_LEVEL=3
```

<!-- source: EN PDF p109; unit 1139 -->

Occupation de la couche de SRAM interne, comme indiqué dans le journal suivant:

<!-- source: EN PDF p109; unit 1140 -->

```text
---------------------------------------------------------------------------
Total allocated Internal SRAM Size: 524288, Addr: [0xff3e0000, 0xff460000)
---------------------------------------------------------------------------
---------------------------------------------------------------------+----------------------------------+-----------
ID User Tensor DataType OrigShape NativeShape | [Start End) Size | SramHit
---------------------------------------------------------------------+----------------------------------+-----------
1 ConvRelu input0 INT8 (1,3,224,224) (1,1,224,224,3) | 0xff3b0000 0xff3d4c00 0x00024c00 | \
2 ConvRelu output2 INT8 (1,32,112,112) (1,2,112,112,16) | 0xff404c00 0xff466c00 0x00062000 |
0x0005b400
3 ConvRelu output4 INT8 (1,32,112,112) (1,4,112,112,16) | 0xff466c00 0xff52ac00 0x000c4000 |
0x00000000
4 ConvRelu output6 INT8 (1,64,112,112) (1,4,112,112,16) | 0xff52ac00*0xff5eec00 0x000c4000 |
0x00000000
5 ConvRelu output8 INT8 (1,64,56,56) (1,4,56,56,16) | 0xff3e0000 0xff411000 0x00031000 |
0x00031000
6 ConvRelu output10 INT8 (1,128,56,56) (1,8,56,56,16) | 0xff411000 0xff473000 0x00062000 |
0x0004f000
7 ConvRelu output12 INT8 (1,128,56,56) (1,8,56,56,16) | 0xff473000 0xff4d5000 0x00062000 |
0x00000000
8 ConvRelu output14 INT8 (1,128,56,56) (1,8,56,56,16) | 0xff3e0000 0xff442000 0x00062000 |
0x00062000
9 ConvRelu output16 INT8 (1,128,28,28) (1,8,28,28,16) | 0xff442000 0xff45a800 0x00018800 |
0x00018800
10 ConvRelu output18 INT8 (1,256,28,28) (1,16,28,28,16) | 0xff3e0000 0xff411000 0x00031000 |
0x00031000
11 ConvRelu output20 INT8 (1,256,28,28) (1,16,28,28,16) | 0xff411000 0xff442000 0x00031000 |
0x00031000
12 ConvRelu output22 INT8 (1,256,28,28) (1,16,28,28,16) | 0xff3e0000 0xff411000 0x00031000 |
0x00031000
13 ConvRelu output24 INT8 (1,256,14,14) (1,16,14,14,16) | 0xff411000 0xff41d400 0x0000c400 |
0x0000c400
14 ConvRelu output26 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
15 ConvRelu output28 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
16 ConvRelu output30 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
17 ConvRelu output32 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
18 ConvRelu output34 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
19 ConvRelu output36 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
20 ConvRelu output38 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
21 ConvRelu output40 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
22 ConvRelu output42 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
23 ConvRelu output44 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
24 ConvRelu output46 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
25 ConvRelu output48 INT8 (1,512,7,7) (1,33,7,7,16) | 0xff3f8800 0xff3ff000 0x00006800 | 0x00006800
26 ConvRelu output50 INT8 (1,1024,7,7) (1,67,7,7,16) | 0xff3e0000 0xff3ed000 0x0000d000 |
0x0000d000
27 ConvRelu output52 INT8 (1,1024,7,7) (1,67,7,7,16) | 0xff3ed000 0xff3fa000 0x0000d000 |
0x0000d000
28 AveragePool output54 INT8 (1,1024,7,7) (1,67,7,7,16) | 0xff3e0000 0xff3ed000 0x0000d000 |
0x0000d000
29 Conv output55 INT8 (1,1024,1,1) (1,64,1,1,16) | 0xff3ed000 0xff3ed400 0x00000400 | 0x00000400
30 Softmax output56 INT8 (1,1000,1,1) (1,64,1,1,16) | 0xff3e0000 0xff3e0400 0x00000400 |
0x00000400
31 OutputOperator output57 FLOAT (1,1000,1,1) (1,1000,1,1) | 0xff3ae000 0xff3aefa0 0x00000fa0 | \
---------------------------------------------------------------------+----------------------------------+-----------
----------------------------------------
Total Weight Memory Size: 4260864
Total Internal Memory Size: 2157568
Predict Internal Memory RW Amount: 11068320
Predict Weight Memory RW Amount: 4260832
Predict SRAM Hit RW Amount: 6688768
----------------------------------------
```

<!-- source: EN PDF p110; unit 1142 -->

Le bouton SRAM dans le graphique de texte ci-dessus est la taille SRAM occupée par le tenseur de couche actuel, ce qui signifie que par rapport à ne pas activer SRAM, la quantité de données de lecture et d'écriture de DDR correspondant à la taille sera enregistrée.

<!-- source: EN PDF p110; unit 1143 -->

Prévoir SRAM Hit RW Le montant est la prédiction de lecture et d'écriture de l'ensemble du modèle SRAM, indiquant la quantité de données de lecture et d'écriture de DDR qui peuvent être enregistrées dans chaque image par rapport à SRAM non activé.

<!-- source: EN PDF p110; unit 1144 -->

Remarque : les journaux d'environnement Linux sont redirigés vers le terminal, et les journaux d'environnement Android sont redirigés vers logcat.

<!-- source: EN PDF p111; unit 1145 -->

### 5\.8 Taille du modèle {#58-model-pruning}

<!-- source: EN PDF p111; unit 1146 -->

La taille du modèle peut généralement être divisée en deux méthodes : la taille perdue et la taille sans perte. La taille du modèle de RKNN-Toolkit2 est la taille sans perte, ce qui signifie qu'elle peut réduire la taille du modèle et la quantité de calcul sans dégrader la précision flottante du modèle. Et la précision quantifiée du modèle peut même être améliorée.

<!-- source: EN PDF p111; unit 1147 -->

Cependant, tous les modèles ne peuvent pas être utilisés pour la taille sans perte. La taille sans perte est basée sur le degré de dispersion des poids du modèle pour enlever certains poids et canaux de caractéristiques qui n'ont aucun impact sur le modèle, résultats pour réduire la taille et le calcul du modèle Après que la configuration de taille du modèle est activée (définir le paramètre de taille du modèle de rknn.config() à True), le modèle sera automatiquement taillé en fonction du degré de sparsification du poids lors de la conversion du modèle.

<!-- source: EN PDF p111; unit 1148 -->

Si le modèle est taillé avec succès, les résultats seront imprimés comme suit :

<!-- source: EN PDF p111; unit 1149 -->

```text
I model_pruning results:

I Weight: -1.12145 MB (-6.9%)

I GFLOPs: -0.15563 (-13.4%)
```

<!-- source: EN PDF p111; unit 1150 -->

Parmi les poids coupés 1.12145 MB (pour 6,9 %), le calcul du modèle a été réduit de 0,15563 GFLOP (pour 13,4 %).

<!-- source: EN PDF p111; unit 1151 -->

Si la taille échoue en raison de la sparité insuffisante du modèle, aucun traitement ne sera effectué (et les informations ci-dessus ne seront pas imprimées), donc cette configuration n'affectera pas la conversion normale du modèle.

<!-- source: EN PDF p111; unit 1152 -->

### 5\.9 Chiffrement du modèle {#59-model-encryption}

<!-- source: EN PDF p111; unit 1153 -->

Le chiffrement du modèle fait référence à un traitement ultérieur après avoir généré le modèle RKNN. En utilisant le modèle généré par rknn.export\_rknn(), la structure graphique peut être vue à l'aide d'outils tiers tels que Netron. Une fois le modèle chiffré, des outils tiers tels que Netron ne pourront pas voir la structure réseau correspondante et obtenir des poids, ce qui protégera le modèle. Le modèle RKNN chiffré actuel peut être utilisé de la même manière que le modèle non chiffré. Il n'est pas nécessaire de faire de modifications lors de l'inférence de périphérique RKNPU. La protection par mot de passe sera envisagée dans l'avenir.

<!-- source: EN PDF p111; unit 1154 -->

Utilisation comme suit:

<!-- source: EN PDF p111; unit 1155 -->

```text
# Create RKNN object
rknn = RKNN()
# Export encrypted RKNN model
crypt_level= 1
ret = rknn.export_encrypted_rknn_model("input.rknn", "encrypt.rknn", crypt_level)
if ret != 0:
  print('Encrypt RKNN model failed!')
```

<!-- source: EN PDF p111; unit 1156 -->

crypt\_level est utilisé pour spécifier le niveau de chiffrement, qui a trois niveaux: 1, 2 et 3. La valeur par défaut est 1. Plus le niveau est élevé, plus la sécurité est élevée et plus le déchiffrement prend du temps, vice versa.

<!-- source: EN PDF p111; unit 1157 -->

Plateformes prises en charge: RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B

<!-- source: EN PDF p112; unit 1158 -->

### 5\.10 Cohérence de la mémoire cacheable {#510-cacheable-memory-consistency}

<!-- source: EN PDF p112; unit 1159 -->

Le problème de cohérence de la mémoire cache signifie que lorsque les périphériques CPU et NPU accèdent à la même mémoire avec le drapeau cache, le CPU cache les données dans le cache de données. Si les données de DDR auxquelles le NPU a accès ne sont pas compatibles avec le cache du CPU, cela causera des erreurs de lecture des données. Il est donc nécessaire d'appeler l'interface de cache de rafraîchissement pour s'assurer que les données de mémoire DDR auxquelles le CPU et le NPU accèdent sont cohérentes. Ce chapitre présente la direction des données synchronisées et comment utiliser l'interface rknn\_mem\_sync pour rafraîchir le cache.

<!-- source: EN PDF p112; unit 1160 -->

#### 5\.10.1 Direction de la synchronisation de mémoire cache {#5101-direction-of-cacheable-memory-synchronization}

<!-- source: EN PDF p112; unit 1161 -->

Lorsque le CPU écrit des données dans la mémoire cache, puis lorsque le NPU accède à la mémoire, il doit s'assurer que les données du cache du CPU sont synchronisées avec le DDR. La direction de synchronisation à ce moment est du processeur au périphérique NPU; lorsque le processeur termine l'écriture des données, le processeur commence à accéder à la mémoire. Lors de l'accès à la mémoire, assurez-vous que les données DDR sont compatibles avec les données du cache CPU. Pour l'instant, la direction de synchronisation est du périphérique NPU au processeur. L'API C RKNN fournit le type d'énumération rknn\_mem\_sync\_mode pour indiquer la direction de la synchronisation de mémoire en cache. La structure des données est la suivante:

<!-- source: EN PDF p112; unit 1162 -->

```text
/*
  The mode to sync cacheable rknn memory.
*/
typedef enum _rknn_mem_sync_mode {
RKNN_MEMORY_SYNC_TO_DEVICE = 0x1, /* the mode used for consistency of device access after CPU accesses
data. */
RKNN_MEMORY_SYNC_FROM_DEVICE = 0x2, /* the mode used for consistency of CPU access after device
accesses data. */
RKNN_MEMORY_SYNC_BIDIRECTIONAL =
  RKNN_MEMORY_SYNC_TO_DEVICE | RKNN_MEMORY_SYNC_FROM_DEVICE, /* the mode used for
consistency of data access
between device and CPU in both directions. */
} rknn_mem_sync_mode;
```

<!-- source: EN PDF p112; unit 1163 -->

RKNN\_MEMORY\_SYNC\_TO\_DEVICE: Indique que la direction de synchronisation des données est du processeur au périphérique NPU

<!-- source: EN PDF p112; unit 1164 -->

RKNN\_MEMORY\_SYNC\_FROM\_DEVICE: Indique que la direction de synchronisation des données est du périphérique NPU au processeur

<!-- source: EN PDF p112; unit 1165 -->

RKNN\_MEMORY\_SYNC\_BIDIRECTIONAL: Indique que les données sont synchronisées dans les deux directions entre NPU et CPU. Ce dénombrement peut être utilisé lorsque l'utilisateur n'est pas sûr de la direction des données synchronisées.

<!-- source: EN PDF p112; unit 1166 -->

Pour clarifier la direction de synchronisation des données, il est recommandé d'utiliser le mode de rafraîchissement du cache CPU à sens unique pour éviter les pertes de performance causées par les actions de rafraîchissement du cache CPU redondantes.

<!-- source: EN PDF p112; unit 1167 -->

#### 5\.10.2 Synchronisation de la mémoire cache {#5102-synchronizing-cacheable-memory}

<!-- source: EN PDF p112; unit 1168 -->

Après avoir clarifié la direction de synchronisation des données, vous pouvez utiliser l'interface rknn\_mem\_sync pour synchroniser la mémoire cache. Le formulaire d'interface est le suivant:

<!-- source: EN PDF p112; unit 1169 -->

```text
int rknn_mem_sync(rknn_context context, rknn_tensor_mem* mem, rknn_mem_sync_mode mode);
```

<!-- source: EN PDF p113; unit 1170 -->

Parmi eux, le contexte est le contexte (réglage à NULL par défaut sur les plateformes non-RV1103/RV1103B/RV1106/RV1106B), mem est le type de pointeur rknn\_tensor\_mem\* retourné par l'interface rknn\_create\_mem, et le mode se réfère à la direction des données synchronisées.

<!-- source: EN PDF p113; unit 1171 -->

### 5\.11 Inférence de la sciure du modèle {#511-model-sparse-inference}

<!-- source: EN PDF p113; unit 1172 -->

Cette fonction est utilisée par le modèle Torch pour éparpiller automatiquement les poids du modèle pendant la phase d'entraînement et utiliser RKNN pour le raisonnement éparse, réduisant ainsi le temps de inférence du modèle. Actuellement, la fonction ne prend en charge que RK3576.

<!-- source: EN PDF p113; unit 1173 -->

#### 5\.11.1 Principe de sparté {#5111-sparsity-principle}

<!-- source: EN PDF p113; unit 1174 -->

La perte de poids du modèle est ramenée à zéro, de manière définie par l'utilisateur pendant la formation. Les méthodes spécifiques comprennent la sparsification de direction d'entrée 4:2, la sparsification de direction de sortie 4:2, la sparsification d'entrée et de sortie 16:4 et la sparsification de 16:4. Sparsification de sortie et d'entrée. Le principe de mise en œuvre de la sparsification de la direction d'entrée 4:2 est illustré à la figure 5-16. Réglez le poids du modèle le long de la direction d'entrée et sélectionnez deux des quatre valeurs consécutives à zéro. Il convient de noter que lorsque la direction spécifiée du modèle d'entraînement à poids réduit n'est pas alignée sur 4-, une opération de rembourrage sera effectuée et le nombre de canaux à poids réduit doit être supérieur à 32 pour prendre effet.

<!-- source: EN PDF p113; unit 1175 -->

![Figure 5-16 4:2 Schéma de principe de la sparsité de direction d'entrée](/docs/rockchip-rknn-sdk-user-guide/assets/en-p113-figure-01.webp)

<!-- source: EN PDF p113; unit 1176 -->

Figure 5-16 4:2 Schéma de principe de la sparsité de direction d'entrée

<!-- source: EN PDF p113; unit 1177 -->

Les quatre types de descriptions de poids clairsemée sont présentés dans le tableau 5-10, où les directions d'entrée et de sortie sont les directions des poids. Par exemple, la forme de convolution 2 dimensions est C\_out × C\_in × K\_h × K\_w, la direction d'entrée est C\_in, et la direction de sortie est C\_out. Dans la méthode avec un taux de sparsité de 75%, le modèle de pré-formation peut être un modèle non parse ou un modèle clairsemé. Il est recommandé d'utiliser un modèle de sparsification de direction d'entrée/sortie de 4:2 comme modèle de pré-formation pour réduire la perte d'exactitude après sparsification.

<!-- source: EN PDF p113; unit 1178 -->

Tableau 5-10 Instructions de sparsification du poids du modèle

<!-- source: EN PDF p113; unit 1179 -->

| Méthode de sparsification | Taux de sparcité | Spécification |
| --- | --- | --- |
| 4:2 Sparsification de la direction d'entrée | 50% | Éparpillement des poids le long de la direction d'entrée |
| 4 :2 Sparsification de la direction de sortie | 50% | Éparpillement des poids le long de la direction de sortie |
| 16:4 sparsification d'entrée et de sortie | 75% | D'abord clairsemée 4:2 le long de la direction d'entrée, puis clairsemée 4:2 le long de la direction de sortie |
| 16:4 sparsification de sortie et d'entrée | 75% | D'abord clairsemée 4:2 le long de la direction de sortie, puis clairsemée 4:2 le long de la direction d'entrée |

<!-- source: EN PDF p114; unit 1181 -->

#### 5\.11.2 Formation du modèle à faible densité {#5112-training-the-sparse-model}

<!-- source: EN PDF p114; unit 1182 -->

1\. Assurez-vous d'abord que cuda peut être utilisé et installer le paquet autosparsity

<!-- source: EN PDF p114; unit 1183 -->

```text
pip install autosparsity-1.0-cp38-cp38m-linux_x86_64.whl
```

<!-- source: EN PDF p114; unit 1184 -->

Le chemin d'installation du paquet d'autosparsity est https://github.com/airockchip/rknn-toolkit2/tree/master/autospa rsity/packages

<!-- source: EN PDF p114; unit 1185 -->

2\. Prendre la sparsification direction 4:2 d'entrée de resnet50 dans torchvision comme exemple à l'autosparsity

<!-- source: EN PDF p114; unit 1186 -->

```text
import torch
import torchvision.models as models
from autosparsity.sparsity import sparsity_model

if __name__ == "__main__":
  model = models.resnet50(pretrained=True).cuda()
  optimizer = None
  mode = 0
  sparsity_model(model, optimizer, mode)
  model.eval()
  x = torch.randn((1,3,224,224)).cuda()
  torch.onnx.export(
  model, x, 'resnet50.onnx', input_names=['inputs'], output_names=['outputs']
  )
```

<!-- source: EN PDF p114; unit 1187 -->

Pour sparifier un modèle personnalisé, il suffit d'ajouter la fonction sparsity\_model avant l'entraînement du modèle. L'exemple de référence est le suivant:

<!-- source: EN PDF p114; unit 1188 -->

```text
# insert model autosparsity code before training
import torch
import torchvision.models as models
from autosparsity.sparsity import sparsity_model

...

model = models.resnet34(pretrained=True).cuda()
mode = 0
sparsity_model(model, optimizer, mode)

# normal training
x, y = DataLoader(args)
for epoch in range(epochs):
  y_pred = model(x)
  loss = loss_func(y_pred, y)
  loss.backward()
  optimizer.step()
  ...
```

<!-- source: EN PDF p115; unit 1190 -->

Remarque : La formation à faible intensité de l'attention repose sur un modèle de tête de train formé. Par conséquent, avant de faire de la formation à faible intensité de l'attention, veuillez d'abord former un modèle avec un « bon » effet et effectuer une formation à faible intensité de l'attention basée sur ce modèle.

<!-- source: EN PDF p115; unit 1191 -->

La description du paramètre de la fonction sparsity\_model est la suivante:

<!-- source: EN PDF p115; unit 1192 -->

Tableau 5-11 Description des paramètres de la fonction sparsity\_model

<!-- source: EN PDF p115; unit 1193 -->

| Paramètres | Spécification |
| --- | --- |
| modèle | Modèle de formation original |
| optimiser | Optimisateur original, par défaut Aucun |
| mode | Méthode de sparsification, valeurs optionnelles sont 0, 1, 2, 3, par défaut est 0 0: 4:2 sparsification direction d'entrée(50% sparsity rate) 1: 4:2 sparsification direction de sortie(50% sparsity rate) 2: 16:4 sparsification entrée et sortie(75% sparsity rate) 3: 16:4 sparsification sortie et entrée(75% sparsity rate) |
| verbe | Niveau de journal, les valeurs optionnelles sont 0, 1, 2, par défaut est 2 0: Erreurs 1: Erreurs et Avertissements 2: Erreurs, avertissements et info |
| liste blanche | Liste des modules supportés par la sparsification, supportant 1d conv, 2d conv, 3d conv, linéaire, MultiheadAttention, par défaut [torch.nn.Linear, torch.nn.Conv2d] |
| nom__layer\_accepté | Le nom de calque qui permet la sparsification. Lorsque l'utilisateur le configure, seules les couches autorisées seront clairsemées. La valeur par défaut est None. |
| Noms non autorisés\_layer\_ | Les noms de calques sparsés ne sont pas autorisés. Ce calque sera ignoré lorsque configuré par l'utilisateur. Par défaut [] |
| rapide | Définir à True pour utiliser une méthode rapide pour calculer le masque, la valeur par défaut est Faux (la méthode de calcul par défaut du masque sera invalide pour certains modèles, si une erreur éparse est rapportée, essayez de définir ce paramètre à True) |

<!-- source: EN PDF p115; unit 1194 -->

#### 5\.11.3 Utilisation de l'inférence de la fraction RKNN {#5113-rknn-sparse-inference-usage}

<!-- source: EN PDF p115; unit 1195 -->

Réglez l'ouverture et la fermeture de la sparse du modèle à travers le paramètre "sparse\_infer" de l'interface config() dans RKNN-Toolkit2. Le paramètre correspondant est True/False, et la valeur par défaut est False. Le code de référence permettant une inférence faible est le suivant:

<!-- source: EN PDF p115; unit 1196 -->

```text
rknn.config(target_platform=’rk3576’, sparse_infer=True)
```

<!-- source: EN PDF p115; unit 1197 -->

La toute petite inférence du code Python se trouve à l'adresse suivante : https://github.com/airockchip/rknn-toolkit2/tree/m aster/autosparsity/examples

<!-- source: EN PDF p115; unit 1198 -->

Lors du déploiement en utilisant l'API C, utilisez d'abord RKNN-Toolkit2 pour définir le paramètre "sparse\_infer" à True dans l'interface config() pour générer un modèle RKNN avec une inférenciation clairsemée, puis appelez normalement le processus général d'interface API ou d'interface à copie zéro.

<!-- source: EN PDF p116; unit 1199 -->

Lorsque vous utilisez le code Python pour l'inférence, vous pouvez définir verbose=True lors de la construction de l'objet RKNN pour permettre l'impression en journal de la rareté de chaque calque. Lorsque vous utilisez l'API C pour l'inférence, définissez la variable d'environnement RKNN\_LOG\_LEVEL=4 pour permettre l'impression en journal de la rareté de chaque calque. Les renseignements du journal sont les suivants :

<!-- source: EN PDF p116; unit 1200 -->

![Figure 5-17 4:2 Log d'impression de Python à faible direction d'entrée](/docs/rockchip-rknn-sdk-user-guide/assets/en-p116-figure-01.webp)

| Préfixe du journal | ID | Optype | Type de données | Objectif | Forme d'entrée | Forme de sortie | Cycles (DDR/NPU/Total) | Rapport de la taille | RW(KB) | Nom complet |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D RKNN: [14:58:09.324] | 0 | Opérateur d'entrée | INT8 | CPU | \ | (1,3,224,224) | 0/0/0 | \ | 0 | EntréeOperator:intrants |
| D RKNN: [14:58:09.324] | 1 | ConvRelu | INT8 | NPU | (1,3,224,224),(64,3,7,7),(64) | (1,64,112,112) | 129458/1229312/1229312 | 0% | 159 | Conv.:/conv1/Conv |
| D RKNN: [14:58:09.324] | 2 | MaxPool | INT8 | NPU | (1,64,112,112) | (1,64,56,56) | 134430/0/134430 | \ | 784 | Pool max:/pool max/pool max |
| D RKNN: [14:58:09.324] | 3 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,1,1),(64) | (1,64,56,56) | 53807/25088/53807 | 50 %(IC) | 196 | Conv:/couche1/couche1.0/conv1/Conv |
| D RKNN: [14:58:09.324] | 4 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 53532/112896/112896 | 50 %(IC) | 194 | Conv:/couche1/couche1.0/conv2/Conv |
| D RKNN: [14:58:09.324] | 5 | Conv. | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256) | (1,256,56,56) | 134568/100352/134568 | 50 %(IC) | 197 | Conv:/couche1/couche1.0/conv3/Conv |
| D RKNN: [14:58:09.324] | 6 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 242112/100352/242112 | 50 %(IC) | 981 | Conv:/couche1/couche1.0/échantillon/échantillon/échantillon/conv |
| D RKNN: [14:58:09.324] | 7 | ConvRelu | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 134362/50176/134362 | 50 %(IC) | 783 | Conv:/couche1/couche1.1/conv1/Conv |
| D RKNN: [14:58:09.324] | 8 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 53532/112896/112896 | 50 %(IC) | 194 | Conv:/couche1/couche1.1/conv2/Conv |
| D RKNN: [14:58:09.324] | 9 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 242112/100352/242112 | 50 %(IC) | 981 | Conv:/couche1/couche1.1/conv3/Conv |
| D RKNN: [14:58:09.324] | 10 | ConvRelu | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 134362/50176/134362 | 50 %(IC) | 783 | Conv:/couche1/couche1.2/conv1/Conv |
| D RKNN: [14:58:09.324] | 11 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 53532/112896/112896 | 50 %(IC) | 194 | Conv:/couche1/couche1.2/conv2/Conv |
| D RKNN: [14:58:09.324] | 12 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 242112/100352/242112 | 50 %(IC) | 981 | Conv:/couche1/couche1.2/conv3/Conv |
| D RKNN: [14:58:09.324] | 13 | ConvRelu | INT8 | NPU | (1,256,56,56),(128,128,1,1),(128) | (1,128,56,56) | 161179/100352/161179 | 50 %(IC) | 783 | Conv:/couche2/couche2.0/conv1/Conv |
| D RKNN: [14:58:09.324] | 14 | ConvRelu | INT8 | NPU | (1,128,56,56),(128,64,3,3),(128) | (1,128,28,28) | 66118/112896/112896 | 50 %(IC) | 384 | Conv:/couche2/couche2.0/conv2/Conv |
| D RKNN: [14:58:09.324] | 15 | Conv. | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512) | (1,512,28,28) | 67215/50176/67215 | 50 %(IC) | 98 | Conv:/couche2/couche2.0/conv3/Conv |
| D RKNN: [14:58:09.324] | 16 | ConvAddRelu | INT8 | NPU | (1,256,56,56),(512,128,1,1),(512),... | (1,512,28,28) | 214540/100352/214540 | 50 %(IC) | 1172 | Conv:/couche2/couche2.0/échantillon/échantillon/échantillon/conv |
| D RKNN: [14:58:09.324] | 17 | ConvRelu | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 66804/50176/66804 | 50 %(IC) | 389 | Conv:/couche2/couche2.1/conv1/Conv |
| D RKNN: [14:58:09.324] | 18 | ConvRelu | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 25789/112896/112896 | 50 %(IC) | 90 | Conv:/couche2/couche2.1/conv2/Conv |
| D RKNN: [14:58:09.324] | 19 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 120988/50176/120988 | 50 %(IC) | 490 | Conv:/couche2/couche2.1/conv3/Conv |
| D RKNN: [14:58:09.324] | 20 | ConvRelu | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 66804/50176/66804 | 50 %(IC) | 389 | Conv:/couche2/couche2.2/conv1/Conv |
| D RKNN: [14:58:09.324] | 21 | ConvRelu | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 25789/112896/112896 | 50 %(IC) | 90 | Conv:/couche2/couche2.2/conv2/Conv |
| D RKNN: [14:58:09.324] | 22 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 120988/50176/120988 | 50 %(IC) | 490 | Conv:/couche2/couche2.2/conv3/Conv |
| D RKNN: [14:58:09.324] | 23 | ConvRelu | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 66804/50176/66804 | 50 %(IC) | 389 | Conv:/couche2/couche2.3/conv1/Conv |
| D RKNN: [14:58:09.324] | 24 | ConvRelu | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 25789/112896/112896 | 50 %(IC) | 90 | Conv:/couche2/couche2.3/conv2/Conv |
| D RKNN: [14:58:09.324] | 25 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 120988/50176/120988 | 50 %(IC) | 490 | Conv:/couche2/couche2.3/conv3/Conv |
| D RKNN: [14:58:09.324] | 26 | ConvRelu | INT8 | NPU | (1,512,28,28),(256,256,1,1),(256) | (1,256,28,28) | 79835/100352/100352 | 50 %(IC) | 386 | Conv:/couche3/couche3.0/conv1/Conv |
| D RKNN: [14:58:09.324] | 27 | ConvRelu | INT8 | NPU | (1,256,28,28),(256,256,3,3),(256) | (1,256,14,14) | 112894/119808/119808 | 0% | 774 | Conv.:/couche3/couche3.0/conv2/Conv |

<!-- source: EN PDF p116; unit 1201 -->

Figure 5-17 4:2 Log d'impression de Python à faible direction d'entrée

<!-- source: EN PDF p116; unit 1202 -->

![Figure 5-18 4:2 Log d'impression de l'API à faible direction d'entrée C](/docs/rockchip-rknn-sdk-user-guide/assets/en-p116-figure-02.webp)

| ID | Optype | Type de données | Objectif | Forme d'entrée | Forme de sortie | Cycles (DDR/NPU/Total) | Heure(s) | MacUsage(%) | Charge de travail(0/1) | Rapport de la taille | RW(KB) | Nom complet |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Opérateur d'entrée | UINT8 | CPU | \ | (1,3,224,224) | 0/0/0 | 6 | \ | 0\.0%/0.0% | \ | 0 | EntréeOperator:intrants |
| 2 | ConvRelu | INT8 | NPU | (1,3,224,224),(64,3,7,7),(64) | (1,64,112,112) | 70436/1229312/1229312 | 4281 | 9\.06/0.00 | 100\.0%/0.0% | 0% | 944 | Conv.:/conv1/Conv |
| 3 | MaxPool | INT8 | NPU | (1,64,112,112) | (1,64,56,56) | 47923/0/47923 | 715 | \ | 100\.0%/0.0% | \ | 980 | Pool max:/pool max/pool max |
| 4 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,1,1),(64) | (1,64,56,56) | 24118/25088/25088 | 164 | 12\.88/0.00 | 100\.0%/0.0% | 50 %(IC) | 395 | Conv:/couche1/couche1.0/conv1/Conv |
| 5 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 24846/112896/112896 | 280 | 67\.88/0.00 | 100\.0%/0.0% | 50 %(IC) | 413 | Conv:/couche1/couche1.0/conv2/Conv |
| 6 | Conv. | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256) | (1,256,56,56) | 72375/100352/100352 | 426 | 19\.83/0.00 | 100\.0%/0.0% | 50 %(IC) | 992 | Conv:/couche1/couche1.0/conv3/Conv |
| 7 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 104319/100352/104319 | 498 | 16\.96/0.00 | 100\.0%/0.0% | 50 %(IC) | 1776 | Conv:/couche1/couche1.0/échantillon/échantillon/échantillon/conv |
| 8 | ConvRelu | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 48494/50176/50176 | 300 | 28\.16/0.00 | 100\.0%/0.0% | 50 %(IC) | 994 | Conv:/couche1/couche1.1/conv1/Conv |
| 9 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 24903/112896/112896 | 279 | 68\.12/0.00 | 100\.0%/0.0% | 50 %(IC) | 415 | Conv:/couche1/couche1.1/conv2/Conv |
| 10 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 104336/100352/104336 | 492 | 17\.17/0.00 | 100\.0%/0.0% | 50 %(IC) | 1776 | Conv:/couche1/couche1.1/conv3/Conv |
| 11 | ConvRelu | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 48522/50176/50176 | 297 | 28\.44/0.00 | 100\.0%/0.0% | 50 %(IC) | 995 | Conv:/couche1/couche1.2/conv1/Conv |
| 12 | ConvRelu | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 24931/112896/112896 | 275 | 69\.11/0.00 | 100\.0%/0.0% | 50 %(IC) | 415 | Conv:/couche1/couche1.2/conv2/Conv |
| 13 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 104338/100352/104338 | 497 | 17\.00/0.00 | 100\.0%/0.0% | 50 %(IC) | 1777 | Conv:/couche1/couche1.2/conv3/Conv |
| 14 | ConvRelu | INT8 | NPU | (1,256,56,56),(128,128,1,1),(128) | (1,128,56,56) | 64949/100352/100352 | 391 | 43\.21/0.00 | 100\.0%/0.0% | 50 %(IC) | 1202 | Conv:/couche2/couche2.0/conv1/Conv |
| 15 | ConvRelu | INT8 | NPU | (1,128,56,56),(128,64,3,3),(128) | (1,128,28,28) | 31355/112896/112896 | 354 | 53\.69/0.00 | 100\.0%/0.0% | 50 %(IC) | 671 | Conv:/couche2/couche2.0/conv2/Conv |
| 16 | Conv. | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512) | (1,512,28,28) | 37642/50176/50176 | 236 | 35\.79/0.00 | 100\.0%/0.0% | 50 %(IC) | 531 | Conv:/couche2/couche2.0/conv3/Conv |
| 17 | ConvAddRelu | INT8 | NPU | (1,256,56,56),(512,128,1,1),(512),... | (1,512,28,28) | 81157/100352/100352 | 417 | 40\.51/0.00 | 100\.0%/0.0% | 50 %(IC) | 1600 | Conv:/couche2/couche2.0/échantillon/échantillon/échantillon/conv |
| 18 | ConvRelu | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 25689/50176/50176 | 220 | 38\.40/0.00 | 100\.0%/0.0% | 50 %(IC) | 532 | Conv:/couche2/couche2.1/conv1/Conv |
| 19 | ConvRelu | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 15434/112896/112896 | 267 | 71\.18/0.00 | 100\.0%/0.0% | 50 %(IC) | 280 | Conv:/couche2/couche2.1/conv2/Conv |
| 20 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 53704/50176/53704 | 268 | 31\.52/0.00 | 100\.0%/0.0% | 50 %(IC) | 926 | Conv:/couche2/couche2.1/conv3/Conv |
| 21 | ConvRelu | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 25694/50176/50176 | 218 | 38\.75/0.00 | 100\.0%/0.0% | 50 %(IC) | 532 | Conv:/couche2/couche2.2/conv1/Conv |
| 22 | ConvRelu | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 15508/112896/112896 | 267 | 71\.18/0.00 | 100\.0%/0.0% | 50 %(IC) | 282 | Conv:/couche2/couche2.2/conv2/Conv |
| 23 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 53765/50176/53765 | 270 | 31\.29/0.00 | 100\.0%/0.0% | 50 %(IC) | 927 | Conv:/couche2/couche2.2/conv3/Conv |
| 24 | ConvRelu | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 25728/50176/50176 | 217 | 38\.93/0.00 | 100\.0%/0.0% | 50 %(IC) | 533 | Conv:/couche2/couche2.3/conv1/Conv |
| 25 | ConvRelu | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 15655/112896/112896 | 267 | 71\.18/0.00 | 100\.0%/0.0% | 50 %(IC) | 286 | Conv:/couche2/couche2.3/conv2/Conv |
| 26 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 53772/50176/53772 | 273 | 30\.94/0.00 | 100\.0%/0.0% | 50 %(IC) | 927 | Conv:/couche2/couche2.3/conv3/Conv |
| 27 | ConvRelu | INT8 | NPU | (1,512,28,28),(256,256,1,1),(256) | (1,256,28,28) | 35358/100352/100352 | 316 | 53\.46/0.00 | 100\.0%/0.0% | 50 %(IC) | 671 | Conv:/couche3/couche3.0/conv1/Conv |
| 28 | ConvRelu | INT8 | NPU | (1,256,28,28),(256,256,3,3),(256) | (1,256,14,14) | 35572/119808/119808 | 531 | 71\.59/0.00 | 100\.0%/0.0% | 0% | 824 | Conv.:/couche3/couche3.0/conv2/Conv |

<!-- source: EN PDF p116; unit 1203 -->

Figure 5-18 4:2 Log d'impression de l'API à faible direction d'entrée C

<!-- source: EN PDF p116; unit 1204 -->

Parmi eux, la SparseRation représente le taux de dispersion, la dispersion de la direction d'entrée 4:2 correspond à 50%(IC), la dispersion de la direction de sortie 4:2 correspond à 50%(OC), la dispersion de la sortie de 16:4 correspond à la dispersion de l'entrée de sortie 16:4. 75%. 0% signifie qu'aucune sparification n'est effectuée.

<!-- source: EN PDF p116; unit 1205 -->

#### 5\.11.4 RKNN restrictions à l'inférence clairsemée {#5114-rknn-sparse-inference-restrictions}

<!-- source: EN PDF p116; unit 1206 -->

L'inferencing sparse est mis en œuvre sur la base de l'architecture matérielle NPU. Limité par les spécifications matérielles, l'inférence clairsemée de RK3576 supporte actuellement seulement 2d Conv et le paramètre de groupe est 1. Les autres restrictions sont les suivantes :

<!-- source: EN PDF p116; unit 1207 -->

Tableau 5-12 RK3576 restrictions à l'inférence clairsemée

<!-- source: EN PDF p116; unit 1208 -->

|  | Nombre de chaînes | Type de données |
| --- | --- | --- |
| 4:2 Sparsification de la direction d'entrée | Entrée alignée 32, sortie alignée 32 | Int8 Float16 non pris en charge |
| 4 :2 Sparsification de la direction de sortie | Entrée alignée 32, sortie alignée 32 | Int8 Float16 non pris en charge |
| 16:4 sparsification d'entrée et de sortie | Entrée alignée 32, sortie alignée 32 | Int8 Float16 non pris en charge |
| 16:4 sparsification de sortie et d'entrée | Entrée alignée 32, sortie alignée 32 | Int8 Float16 non pris en charge |

<!-- source: EN PDF p117; unit 1209 -->

### 5\.12 Codegen {#512-codegen}

<!-- source: EN PDF p117; unit 1210 -->

La version 2.0.0 de RKNN-Toolkit2 ajoute une nouvelle interface Codegen, qui est utilisée pour générer le code de déploiement du modèle et simplifier la difficulté pour les développeurs de commencer. Codegen est reencapsulé sur la base de l'interface à copie zéro CAPI, et le style d'interface est compatible avec la démo dans RKNN\_Model\_Zoo. Le code de déploiement généré peut être utilisé pour tester directement les performances et vérifier la précision de l'inférence, et les développeurs peuvent également effectuer un développement secondaire basé sur le code généré.

<!-- source: EN PDF p117; unit 1211 -->

Exemple d'utilisation :

<!-- source: EN PDF p117; unit 1212 -->

```text
ret = rknn.codegen(output_path='./rknn_app_demo',
          inputs=['../../caffe/mobilenet_v2/dog_224x224.jpg'], overwrite=True)
```

<!-- source: EN PDF p117; unit 1213 -->

Avant d'appeler l'interface de codegen, vous devez d'abord appeler l'interface rknn.export pour enregistrer le modèle RKNN.

<!-- source: EN PDF p117; unit 1214 -->

output\_path est le répertoire de dossiers de sortie, l'utilisateur peut configurer le nom du répertoire

<!-- source: EN PDF p117; unit 1215 -->

Les entrées remplissent la liste de chemin de l'entrée du modèle. Il est permis de laisser vide. Le format de fichier valide est jpg/png/npy. Lorsque les fichiers npy sont utilisés comme entrée, les informations de dimension des données npy doivent être cohérentes avec les informations de dimension de l'entrée du modèle.

<!-- source: EN PDF p117; unit 1216 -->

Lorsque l'écrasement est défini à True, les fichiers du répertoire spécifié par output\_path seront écrasés. La valeur par défaut est Faux

<!-- source: EN PDF p117; unit 1217 -->

Après avoir généré le code de déploiement, veuillez consulter les instructions du document README.md dans le répertoire de génération pour compiler et tester

<!-- source: EN PDF p117; unit 1218 -->

Si les entrées sont remplies de valeurs valides, après inférence, l'exemple de code de déploiement évaluera la différence des résultats d'inférence entre l'interface CAPI et le simulateur RKNN-Toolkit2. La méthode d'évaluation consiste à comparer la similitude cosine de chaque sortie.

<!-- source: EN PDF p117; unit 1219 -->

Aucune restriction de plate-forme matérielle NPU, le système de carte est nécessaire pour être Linux ou Android

<!-- source: EN PDF p117; unit 1220 -->

Soutient des modèles quantitatifs et non quantitatifs

<!-- source: EN PDF p117; unit 1221 -->

### 5\.13 Édition ONNEX {#513-onnx-edit}

<!-- source: EN PDF p117; unit 1222 -->

Certains modèles peuvent avoir des ops redondants après avoir été convertis en modèle RKNN. Il est courant que des ops redondants soient reformés et transposables aux nœuds d'entrée et de sortie du modèle, ce qui affecte les performances d'inférence du modèle RKNN. RKNN-Toolkit2 fournit l'interface onnx\_edit, qui est utilisée pour modifier les définitions des dimensions d'entrée et de sortie du modèle ONNX, de sorte que le modèle onnx ajusté puisse être converti en un modèle RKNN avec de meilleures performances et réduire les ops redondants.

<!-- source: EN PDF p117; unit 1223 -->

#### 5\.13.1 Description de l'interface {#5131-interface-description}

<!-- source: EN PDF p117; unit 1224 -->

Exemple d'utilisation :

<!-- source: EN PDF p117; unit 1225 -->

```text
from rknn.utils import onnx_edit
ret = onnx_edit(model = './concat_block.onnx',
  export_path = './concat_block_edited.onnx',
  inputs_transform = {'k_in': 'a,b,c,d->1,ad,b,c'},
  outputs_transform = {'k_cache': 'a,b,c,d->1,ab,c,d'},
  dataset = './dataset.txt'
)
```

<!-- source: EN PDF p117; unit 1226 -->

Le modèle remplit le modèle à modifier, qui est un paramètre requis.

<!-- source: EN PDF p117; unit 1227 -->

Exporter\_path remplit le chemin de génération du nouveau modèle, qui est un paramètre nécessaire.

<!-- source: EN PDF p118; unit 1228 -->

Entrées\_transform remplit le dictionnaire de la formule de transformation du noeud d'entrée, la clé est le nom du nœud et la valeur est la formule de transformation. C'est un paramètre optionnel et par défaut pour un dictionnaire vide.

<!-- source: EN PDF p118; unit 1229 -->

Outputs\_transform remplit le dictionnaire de la formule de transformation du noeud de sortie. C'est un paramètre optionnel et par défaut pour un dictionnaire vide.

<!-- source: EN PDF p118; unit 1230 -->

Dataset remplit le fichier de chemin de la saisie des données. Les exigences de format de fichier sont conformes aux exigences de l'interface rknn.build pour l'ensemble de données. Après avoir rempli, l'interface onnx\_edit non seulement ajustera les définitions d'entrée et de sortie du modèle, mais aussi ajustera les données correspondantes dans l'ensemble de données, et générera de nouvelles données de l'ensemble de données au même niveau que export\_path, qui peuvent être utilisées pour la vérification et la quantification du nouveau modèle. Il s'agit d'un paramètre optionnel et est vide par défaut.

<!-- source: EN PDF p118; unit 1231 -->

#### 5\.13.2 Description de la formule de transformation {#5132-transformation-formula-description}

<!-- source: EN PDF p118; unit 1232 -->

Les entrées\_transform et les sorties\_transform dans l'interface onnx\_edit doivent être remplies de formules de transformation. La définition de la formule de transformation est semblable à celle de l'opérateur einsum. Par exemple, la formule « a,b,c,d-&gt;1,ad,b,c» fait référence à la transformation des dimensions originales en «a,b,c,d». Les règles pour remplir la formule de transformation sont les suivantes:

<!-- source: EN PDF p118; unit 1233 -->

Doit être composé de deux parties de caractères, séparées par '-&gt;'. Le côté gauche est la forme originale du caractère, et le côté droit est la forme transformée du caractère.

<!-- source: EN PDF p118; unit 1234 -->

Les symboles de la forme du caractère ne peuvent être que [a-z] ou ',' '1'. Sauf pour '1', les autres caractères de forme numérique ne sont pas supportés. La raison est que les mêmes caractères numériques ne peuvent pas déterminer le contexte de transposition.

<!-- source: EN PDF p118; unit 1235 -->

Les caractères [a-z] sont considérés comme indépendants et n'ont aucune relation séquentielle, c'est-à-dire que 'a,b-&gt;b,a' et 'c,a- &gt;a,c' représentent la même transformation

<!-- source: EN PDF p118; unit 1236 -->

La forme originale du caractère sur le côté gauche de l'équation est séparée en n parties par ','. Le nombre de n doit correspondre aux dimensions du modèle. Par exemple, la définition d'entrée du modèle est [32,4,1,64], et le caractère d'entrée peut être 'a ,b,c,d' ou 'a,b,1,d'

<!-- source: EN PDF p118; unit 1237 -->

Chaque symbole de la forme originale du caractère, à l'exception de '1', doit exister dans la forme transformée du caractère. Par exemple, 'a,1,c,d-&gt;ac,d,1' est valide, 'a,1,c,d-&gt;ac,1' est invalide, 'd' est manquant

<!-- source: EN PDF p118; unit 1238 -->

La forme transformée du caractère permet l'insertion de n'importe quel nombre de '1's pour obtenir l'effet d'expansion de dimension, comme 'a,b,c-&gt; a,1,cb,1,1'

<!-- source: EN PDF p118; unit 1239 -->

La forme originale permet d'utiliser plusieurs lettres et formules d'assignation pour exprimer la division de la forme. Par exemple, la définition initiale de l'entrée est [32,4,1,64], «ab,c,d,qk[a=2,k =8]-&gt;aq,cd,1,kb», ce qui signifie diviser 32 en 2x16, diviser 64 en 8x8, puis effectuer des opérations de transposition et de remodelage. La partie «[ ]» est appelée formule d'assignation, et plusieurs formules sont séparées par des symboles «,». De plus, il est permis qu'un certain caractère dans la fraction ne soit pas attribué une valeur. À ce moment, la forme correspondante sera automatiquement déduite. Par exemple, la formule d'assignation donne seulement a=2, et on sait que ab=32 dans le modèle, alors b=16 est automatiquement déduit; si l'exception de forme inférée signalera directement une erreur. Par exemple, ab=32. Si a=5 est assigné, alors b=6.4, et la dimension doit être un entier. Dans ce cas, une erreur d'exception sera lancée.

<!-- source: EN PDF p118; unit 1240 -->

#### 5\.13.3 Exemple de formule de transformation {#5133-transformation-formula-example}

<!-- source: EN PDF p118; unit 1241 -->

Modifier l'entrée tridimensionnelle en entrée 4 dimensions: 'a,b,c-&gt;a,b,1,c'

<!-- source: EN PDF p118; unit 1242 -->

Modifier l'entrée 5 dimensions en entrée 4 dimensions: 'a,b,c,d,e-&gt;ab,c,d,e'

<!-- source: EN PDF p118; unit 1243 -->

Effectuer une opération de transposition(0,3,1,2): 'a,b,c,d-&gt;a,d,b,c'

<!-- source: EN PDF p118; unit 1244 -->

Transposer et fusionner certaines dimensions: 'a,b,c,d-&gt;d,acb,1'

<!-- source: EN PDF p118; unit 1245 -->

Dimensions fractionnées, transposables, fusionnées: 'a,bc,de,f[b=2,d=4]-&gt;ab,fe,dc,1'

<!-- source: EN PDF p119; unit 1246 -->

## 6 Introduction à la quantification {#6-introduction-to-quantization}

<!-- source: EN PDF p119; unit 1247 -->

### 6\.1 Explication de la quantification {#61-quantization-explanation}

<!-- source: EN PDF p119; unit 1248 -->

#### 6\.1.1 Définition de la quantification {#611-quantization-definition}

<!-- source: EN PDF p119; unit 1249 -->

La quantisation du modèle se réfère au processus de conversion des paramètres et opérations en point flottant dans un modèle d'apprentissage profond en représentations à points fixes, comme la conversion de FLOAT32 en INT8. La quantisation peut réduire l'utilisation de la mémoire, atteindre la compression du modèle et l'accélération de l'inférence, mais elle peut aussi causer une perte de précision.

<!-- source: EN PDF p119; unit 1250 -->

#### 6\.1.2 Principe de calcul de la quantification {#612-quantization-calculation-principle}

<!-- source: EN PDF p119; unit 1251 -->

Prenant comme exemple la quantification asymétrique linéaire, le principe de calcul de la quantification des numéros de points flottants aux numéros de points fixes signés est le suivant:

![Équation (6-1)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-01.webp)

```text
x_int = clamp(round(x / s) + z; -2^(b-1), 2^(b-1) - 1)
```

<!-- source: EN PDF p119; unit 1252 -->

Lorsque x est le nombre de points flottants, x\_int est le nombre de points fixes quantifiés, round(·) indique l'opération ronde, s est le facteur d'échelle de quantification, z est le point zéro quantification et b est la largeur du bits de quantification, telle que 8 dans le type de données INT8.

![Équation (6-2)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-02.webp)

```text
clamp(x; a, c) = a, if x < a
                 x, if a <= x <= c
                 c, if x > c
```

<!-- source: EN PDF p119; unit 1253 -->

Le processus de conversion des numéros de points fixes en numéros de points flottants est appelé déquantisation, définie comme suit:

![Équation (6-3)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-03.webp)

```text
x ≈ x_hat = s (x_int - z)
```

<!-- source: EN PDF p119; unit 1254 -->

Compte tenu d'une plage de quantification (q\_min) et d'une plage de coupure (c\_min), les formules de calcul des paramètres de quantification s et z sont les suivantes:

![Équation (6-4)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-04.webp)

```text
s = (q_max - q_min) / (c_max - c_min) = (q_max - q_min) / (2^b - 1)
```

![Équation (6-5)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-05.webp)

```text
z = c_max - round(q_max / s) OR z = c_min - round(q_min / s)
```

<!-- source: EN PDF p119; unit 1256 -->

Lorsque la plage de tronquage est déterminée par le type de données de quantification, par exemple, la plage de troncation pour INT8 est (-128, 127). La plage de quantification est déterminée par différents algorithmes de quantification se référant au chapitre 6.1.6 Algorithmes de quantification pour des détails spécifiques.

<!-- source: EN PDF p119; unit 1257 -->

#### 6\.1.3 Erreur de quantification {#613-quantization-error}

<!-- source: EN PDF p119; unit 1258 -->

La quantification introduit un certain niveau de perte de précision dans le modèle. Selon l'équation (6-1), l'erreur de quantification provient de l'erreur d'arrondi et d'erreur de tronquage, c'est-à-dire des opérations de rond(·) et de pince. L'opération d'arrondi introduit une erreur d'arrondi, qui a une gamme de (-s/2, s/2). Lorsque le nombre de points flottants x est trop grand et que le facteur d'échelle s est trop petit, il peut faire dépasser le nombre de points fixes quantifiés, ce qui entraîne une erreur de tronquage. En théorie, augmenter le facteur d'échelle s peut réduire l'erreur de troncation mais augmenter l'erreur d'arrondi. Par conséquent, pour équilibrer les deux erreurs, il faut concevoir des facteurs d'échelle appropriés et des points zéro pour minimiser l'erreur de quantification.

<!-- source: EN PDF p120; unit 1259 -->

#### 6\.1.4 Quantification symétrique linéaire et quantisation asymétrique linéaire {#614-linear-symmetric-quantization-and-linear-asymmetric-quantization}

<!-- source: EN PDF p120; unit 1260 -->

Dans la quantification linéaire, les intervalles entre les nombres à points fixes sont uniformes. Par exemple, la quantisation linéaire INT8 divise uniformément la plage de quantification en 256 nombres. Dans la quantification symétrique linéaire, le point zéro est déterminé sur la base du type de données de quantification et se situe au point central symétrique de la plage de nombres à points fixes quantifiés. Par exemple, le point zéro de INT8 est 0. Dans la quantification asymétrique linéaire, le point zéro est calculé sur la base de l'équation (6-5) et ne se trouve généralement pas sur le point central symétrique de la plage de nombres à points fixes quantifiés.

<!-- source: EN PDF p120; unit 1261 -->

La quantisation symétrique est une version simplifiée de la quantification asymétrique. En théorie, la quantisation asymétrique peut mieux gérer les distributions de données non uniformes, donc la quantification asymétrique est couramment utilisée dans la pratique.

<!-- source: EN PDF p120; unit 1262 -->

![Figure 6-1 Quantification symmétrique linéaire et quantisation asymétrique linéaire](/docs/rockchip-rknn-sdk-user-guide/assets/en-p120-figure-01.webp)

<!-- source: EN PDF p120; unit 1263 -->

Figure 6-1 Quantification symmétrique linéaire et quantisation asymétrique linéaire

<!-- source: EN PDF p120; unit 1264 -->

#### 6\.1.5 Quantification par layer et quantification par le canal {#615-per-layer-quantization-and-per-channel-quantization}

<!-- source: EN PDF p120; unit 1265 -->

La quantisation par canal quantifie tous les canaux d'une couche réseau dans son ensemble, et tous les canaux partagent les mêmes paramètres de quantification. La quantisation par canal quantifie chaque canal d'une couche réseau indépendamment, et chaque canal a ses propres paramètres de quantification. La quantisation par canal préserve mieux l'information de chaque canal, s'adapte aux différences entre les différents canaux et fournit de meilleurs résultats de quantification.

<!-- source: EN PDF p120; unit 1266 -->

![Figure 6-2 Quantification par layer et quantification par canal](/docs/rockchip-rknn-sdk-user-guide/assets/en-p120-figure-02.webp)

<!-- source: EN PDF p120; unit 1267 -->

Figure 6-2 Quantification par layer et quantification par canal

<!-- source: EN PDF p120; unit 1268 -->

Note : Dans RKNN-Toolkit2, la quantification par canal n'est appliquée qu'aux poids, tandis que les valeurs d'activation et les valeurs intermédiaires sont encore quantifiées en utilisant la quantisation par canal.

<!-- source: EN PDF p120; unit 1269 -->

#### 6\.1.6 Algorithmes de quantification {#616-quantization-algorithms}

<!-- source: EN PDF p120; unit 1270 -->

Le facteur d'échelle de quantification et le point zéro sont des paramètres cruciaux qui affectent l'erreur de quantification, et la solution à la plage de quantification joue un rôle décisif dans la détermination des paramètres de quantification. Cette section présente trois algorithmes pour résoudre la gamme de quantification : Normal, KL-Divergence et MMSE.

<!-- source: EN PDF p121; unit 1271 -->

L'algorithme de quantification normale détermine directement les valeurs maximales et minimales de la plage de quantification en calculant les valeurs maximales et minimales des nombres de points flottants. D'après le principe de calcul de la quantification du chapitre 6.1.2, on peut constater que l'algorithme de quantification normale n'introduise pas d'erreur de tronquage mais est sensible aux valeurs aberrantes parce que de grands valeurs aberrantes peuvent causer des erreurs d'arrondis significatives.

![Équation (6-6)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-06.webp)

```text
q_min = min V
```

![Équation (6-7)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-07.webp)

```text
q_max = max V
```

<!-- source: EN PDF p121; unit 1272 -->

Où V est le tenseur de point flottant.

<!-- source: EN PDF p121; unit 1273 -->

L'algorithme de quantification KL-Divergence calcule les distributions des nombres à virgule flottante et des nombres à virgule fixe. Il met à jour les distributions en ajustant différents seuils et détermine les valeurs maximales et minimales de la plage de quantification en minimisant la divergence KL pour maximiser la similitude entre les deux distributions. L'algorithme de quantification KL-Divergence minimise la différence de distribution entre les nombres à virgule flottante et les nombres à virgule fixe, ce qui lui permet de mieux s'adapter aux distributions de données non uniformes et d'atténuer l'impact de quelques valeurs aberrantes.

![Équation (6-8)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-08.webp)

```text
arg min_(q_min,q_max) H(Ψ(V), Ψ(V_int))
```

<!-- source: EN PDF p121; unit 1274 -->

où H(·) est la formule de calcul de divergence KL, -(·) est la fonction de distribution qui distrete les données correspondantes en une distribution discrète, et V\_int est le tenseur quantifié du nombre de points fixes.

<!-- source: EN PDF p121; unit 1275 -->

L'algorithme de quantification MMSE (Minimum Mean Square Error) détermine les valeurs maximales et minimales de la plage de quantification en minimisant la perte d'erreur carrée moyenne entre les nombres de points flottants et les nombres de points flottants quantifiés et déquantisés. Il atténue dans une certaine mesure la perte de précision de quantification causée par les grandes valeurs aberrantes. L'algorithme de quantification MMSE est mis en œuvre par une recherche itérative de force brute pour une solution approximative, ce qui entraîne une vitesse plus lente et un dépassement de mémoire plus élevé. Cependant, il atteint généralement une précision de quantification plus élevée que l'algorithme de quantification normal.

![Équation (6-9)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-09.webp)

```text
arg min_(q_min,q_max) ||V - V_hat(q_min, q_max)||_F^2
```

<!-- source: EN PDF p121; unit 1276 -->

Lorsque V.q._min. q.\.max. représente la forme quantifiée et déquantisée et que .·._F. désigne la norme Frobenius.

<!-- source: EN PDF p121; unit 1277 -->

### 6\.2 Configuration de quantification {#62-quantization-configuration}

<!-- source: EN PDF p121; unit 1278 -->

#### 6\.2.1 Types de données de quantification {#621-quantization-data-types}

<!-- source: EN PDF p121; unit 1279 -->

RKNN-Toolkit2 prend en charge INT8 comme type de données de quantification.

<!-- source: EN PDF p121; unit 1280 -->

#### 6\.2.2 Recommandations relatives à l'algorithme de quantification {#622-quantization-algorithm-recommendations}

<!-- source: EN PDF p121; unit 1281 -->

L'algorithme de quantification normal fonctionne rapidement et convient aux scénarios généraux.

<!-- source: EN PDF p121; unit 1282 -->

L'algorithme de quantification KL-Divergence fonctionne légèrement plus lentement que l'algorithme normal. Il améliore la précision de quantification pour les modèles avec des distributions non uniformes et peut atténuer la perte de précision de quantisation causée par quelques valeurs aberrantes.

<!-- source: EN PDF p121; unit 1283 -->

L'algorithme de quantification MMSE fonctionne plus lentement et consomme plus de mémoire. Comparé à l'algorithme KL-Divergence, il permet d'atténuer la perte de précision de quantification causée par des valeurs aberrantes. Pour les modèles qui sont faciles à quantifier, les utilisateurs peuvent essayer d'utiliser l'algorithme de quantification MMSE pour améliorer la précision de la quantification. Dans la plupart des scénarios, l'algorithme MMSE fournit une précision de quantification plus élevée que les algorithmes Normal et KL- Divergence.

<!-- source: EN PDF p121; unit 1284 -->

L'algorithme de quantification normal est utilisé par défaut. Lorsqu'il rencontre des problèmes de précision de quantification, les utilisateurs peuvent essayer d'utiliser les algorithmes de quantification KL-Divergence et MMSE.

<!-- source: EN PDF p122; unit 1285 -->

#### 6\.2.3 Recommandations de l'ensemble d'étalonnage de quantification {#623-quantization-calibration-set-recommendations}

<!-- source: EN PDF p122; unit 1286 -->

L'ensemble d'étalonnage de quantification est utilisé pour calculer la plage de quantification des valeurs d'activation. Lors de la sélection de l'ensemble d'étalonnage de quantification, il devrait couvrir différentes distributions de données dans les scénarios d'application réels du modèle. Par exemple, pour un modèle de classification, l'ensemble d'étalonnage de quantification devrait inclure des images de différentes catégories dans le scénario d'application réel. Il est généralement recommandé d'utiliser un ensemble de calibrage de 20 à 200 images, qui peut être ajusté en fonction du temps d'exécution de l'algorithme de quantification. Il convient de noter que l'augmentation du nombre d'images dans l'ensemble d'étalonnage de quantification augmentera le temps d'exécution de l'algorithme de quantification, mais ne pourra pas nécessairement améliorer la précision de la quantification.

<!-- source: EN PDF p122; unit 1287 -->

#### 6\.2.4 Méthode de configuration de la quantification {#624-quantization-configuration-method}

<!-- source: EN PDF p122; unit 1288 -->

Les méthodes de configuration quantification dans RKNN-Toolkit2 sont implémentées dans les interfaces rknn.config() et rknn.build(). La configuration de la méthode de quantisation est implémentée par l'interface rknn.config(), et le commutateur de quantification et la sélection du chemin de réglage de calibration sont implémentés par l'interface rknn.build().

<!-- source: EN PDF p122; unit 1289 -->

L'interface rknn.config() comprend les options de configuration de quantification suivantes:

<!-- source: EN PDF p122; unit 1290 -->

Quantized\_dtype: Sélectionnez le type de données de quantification. Actuellement, seule la quantification linéaire asymétrique INT8 est prise en charge et la valeur par défaut est 'asymétrique\_quantized-8'.

<!-- source: EN PDF p122; unit 1291 -->

quantized\_algorithm: Sélectionnez l'algorithme de quantification, y compris les algorithmes de quantification Normal, KL-Divergence et MMSE. Les valeurs optionnelles sont 'normal', 'kl\_diversence' et 'mmse', la valeur par défaut étant 'normale'.

<!-- source: EN PDF p122; unit 1292 -->

quantized\_method: Sélectionnez la quantification par layer ou par le canal. Les valeurs optionnelles sont 'layer' et 'channel', la valeur par défaut étant 'channel'.

<!-- source: EN PDF p122; unit 1293 -->

L'interface rknn.build() comprend les options de configuration de quantification suivantes:

<!-- source: EN PDF p122; unit 1294 -->

do\_quantization: Spécifiez s'il faut activer la quantification, la valeur par défaut étant 'False'.

<!-- source: EN PDF p122; unit 1295 -->

dataset: Spécifie le chemin vers l'ensemble d'étalonnage de quantification, la valeur par défaut étant «Aucun».

<!-- source: EN PDF p122; unit 1296 -->

Actuellement, le format de fichier texte est pris en charge. Les utilisateurs peuvent mettre les chemins des images (au format jpg ou png) ou npy pour l'étalonnage dans un fichier .txt. Chaque ligne du fichier texte représente un chemin. Par exemple:

<!-- source: EN PDF p122; unit 1297 -->

```text
a.jpg
b.jpg
```

<!-- source: EN PDF p122; unit 1298 -->

S'il y a plusieurs entrées, chaque fichier correspondant pour chaque entrée est séparé par un espace, comme ceci:

<!-- source: EN PDF p122; unit 1299 -->

```text
a0.jpg a1.jpg
b0.jpg b1.jpg
```

<!-- source: EN PDF p122; unit 1300 -->

### 6\.3 Quantification hybride {#63-hybrid-quantization}

<!-- source: EN PDF p122; unit 1301 -->

La quantification hybride applique différents types de données de quantification à différentes couches du modèle. Elle utilise des types de données de plus grande précision pour les couches qui ne conviennent pas à la quantisation pour atténuer la perte de précision de quantification. Cependant, la quantification de précision hybride augmentera les frais généraux supplémentaires et obligera les utilisateurs à déterminer les types de données de quantification pour différentes couches.

<!-- source: EN PDF p123; unit 1302 -->

#### 6\.3.1 Utilisation de la quantification hybride {#631-usage-of-hybrid-quantization}

<!-- source: EN PDF p123; unit 1303 -->

Pour mieux équilibrer les performances et la précision, RKNN-Toolkit2 fournit une fonction de quantification hybride. Les utilisateurs peuvent spécifier manuellement si chaque couche doit être quantifiée en fonction des résultats de sortie de l'analyse de précision.

<!-- source: EN PDF p123; unit 1304 -->

Actuellement, la fonction de quantification hybride prend en charge les utilisations suivantes:

<!-- source: EN PDF p123; unit 1305 -->

Changer les couches quantifiées spécifiées en couches non quantifiées, en utilisant FLOAT16 pour le calcul. (Notez que le calcul non quantifié sur le NPU a des performances plus faibles, ce qui réduit la vitesse d'inférence.)

<!-- source: EN PDF p123; unit 1306 -->

Les paramètres de quantification pour chaque couche peuvent également être modifiés. (Il n'est pas recommandé de modifier les paramètres de quantification.)

<!-- source: EN PDF p123; unit 1307 -->

#### 6\.3.2 Processus d'utilisation de la quantification hybride {#632-process-of-hybrid-quantization-usage}

<!-- source: EN PDF p123; unit 1308 -->

Lorsqu'on utilise la fonction de quantification hybride, elle comporte quatre étapes spécifiques.

<!-- source: EN PDF p123; unit 1309 -->

1\. Chargez le modèle original et générer le fichier de configuration de quantification, le fichier temporaire de modèle et le fichier de données. Le processus d'appel d'interface spécifique est le suivant:

<!-- source: EN PDF p123; unit 1310 -->

![Figure 6-3 Mesure de quantification hybride 1](/docs/rockchip-rknn-sdk-user-guide/assets/en-p123-figure-01.webp)

<!-- source: EN PDF p123; unit 1311 -->

Figure 6-3 Mesure de quantification hybride 1

<!-- source: EN PDF p123; unit 1312 -->

2\. Modifier le fichier de configuration de quantification généré dans la première étape.

<!-- source: EN PDF p123; unit 1313 -->

Après avoir appelé l'interface hybrid\_quantization\_step1 dans la première étape, un fichier de configuration nommé {model\_name}.quantization.cfg sera généré dans le répertoire courant. Le format du fichier de configuration est le suivant:

<!-- source: EN PDF p124; unit 1314 -->

```text
custom_quantize_layers:
  Conv__350:0: float16
  Conv__358:0: float16
  ....
quantize_parameters:
  ....
  FeatureExtractor/MobilenetV2/Conv/Relu6:0:
    qtype: asymmetric_quantized
    qmethod: layer
    dtype: int8
    min:
    - 0.0
    max:
    - 6.0
    scale:
    - 0.023529411764705882
    zero_point:
    - -128
  ....
```

<!-- source: EN PDF p124; unit 1315 -->

Dans la section "custom\_quantize\_layers", les utilisateurs peuvent ajouter des calques de quantification personnalisés en spécifiant le nom du tenseur suivi du type de quantification. Cela changera le type d'opération du calque correspondant au type spécifié. Actuellement, le type de données de quantification disponible est "float16".

<!-- source: EN PDF p124; unit 1316 -->

La section "quantize\_parameters" contient les paramètres de quantification pour chaque tenseur du modèle. Les paramètres de quantisation pour chaque tenseur sont présentés dans le format "tensor\_name: quantization\_properties\_and\_parameters". Les "min" et "max" représentent les valeurs minimales et maximales de la plage de quantification. Les utilisateurs peuvent se référer aux résultats de sortie de l'analyse de précision ou utiliser Netron pour ouvrir le fichier temporaire du modèle nommé {model\_name}.model pour afficher les noms correspondants de tenseur de sortie.

<!-- source: EN PDF p124; unit 1317 -->

3\. Générer le modèle RKNN. Le processus d'appel d'interface spécifique est le suivant:

<!-- source: EN PDF p124; unit 1318 -->

![Figure 6-4 Quantification hybride étape 3](/docs/rockchip-rknn-sdk-user-guide/assets/en-p124-figure-01.webp)

<!-- source: EN PDF p124; unit 1319 -->

Figure 6-4 Quantification hybride étape 3

<!-- source: EN PDF p125; unit 1320 -->

4\. Effectuer l'inférence en utilisant le modèle RKNN généré à la troisième étape.

<!-- source: EN PDF p125; unit 1321 -->

Note : Dans le projet RKNN-Toolkit2, sous le répertoire "exemples/fonctions/hybrid\_quant", il y a un exemple de quantification hybride. Les utilisateurs peuvent se référer à cet exemple pour effectuer la quantisation hybride.

<!-- source: EN PDF p125; unit 1322 -->

#### 6\.3.3 Quantification hybride automatique {#633-automatic-hybrid-quantization}

<!-- source: EN PDF p125; unit 1323 -->

Pour simplifier l'utilisation de la quantification hybride et résoudre les problèmes de débordement de modèles, RKNN-Toolkit2 fournit une fonction automatique de quantification hybride. Les utilisateurs peuvent utiliser l'interface auto\_hybride pour ajuster automatiquement le modèle de quantification hybride lors de la quantisation du modèle en fonction des seuils de distance euclidienne et de distance cosine. Pour les modèles non quantifiés, il vérifiera chaque couche du modèle pour le débordement fp16 et convertira les couches de débordement en calcul int16.

<!-- source: EN PDF p125; unit 1324 -->

Actuellement, la fonction de quantification hybride automatique prend en charge les scénarios d'utilisation suivants:

<!-- source: EN PDF p125; unit 1325 -->

1\. Lors de la quantification du modèle, le modèle de quantification hybride peut être automatiquement ajusté en fonction des seuils de distance euclidienne et de distance cosine. Actuellement, seul le réglage automatique de la quantisation int8 à fp16 est pris en charge.

<!-- source: EN PDF p125; unit 1326 -->

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', auto_hybrid=True)
```

<!-- source: EN PDF p125; unit 1327 -->

Les seuils de distance cosine et euclidienne peuvent être configurés en utilisant auto\_hybrid\_cos\_thresh et auto\_hybrid\_euc\_thresh dans l'interface de configuration. La valeur par défaut de distance cosine est 0,98, et la valeur par défaut de distance euclidienne n'est pas activée, ce qui signifie qu'elle n'est pas activée. Autrement dit, seuls les opérateurs dont la précision de distance cosine est inférieure au seuil sont convertis par défaut en fp16 et le seuil de distance euclidienne est alors désactivé. Lorsque le seuil de distance euclidienne est activé, les opérateurs inférieurs au seuil de distance cosine ou au seuil de distance euclidienne supérieur sont convertis en fp16.

<!-- source: EN PDF p125; unit 1328 -->

2\. Pour les modèles non quantifiés, il vérifie chaque couche du modèle pour le débordement fp16 et convertit les couches de débordement en calcul int16. Pour l'instant, vous devez fournir un ensemble de données pour calculer la plage numérique de chaque couche.

<!-- source: EN PDF p125; unit 1329 -->

```text
ret = rknn.build(do_quantization=False, dataset='./dataset.txt', auto_hybrid=True)
```

<!-- source: EN PDF p125; unit 1330 -->

Calculer les valeurs maximales et minimales couche par couche en fonction de l'entrée donnée. Lorsque la valeur maximale ou minimale dépasse la valeur supérieure ou inférieure de fp16, l'opérateur de la couche correspondante sera converti en int16.

<!-- source: EN PDF p125; unit 1331 -->

### 6\.4 Formation sur la quantification et leware (QAT) {#64-quantization-aware-training-qat}

<!-- source: EN PDF p125; unit 1332 -->

#### 6\.4.1 Introduction à la QAT {#641-introduction-to-qat}

<!-- source: EN PDF p125; unit 1333 -->

Quantization-Aware Training (QAT) est une méthode de formation visant à résoudre le problème de perte de précision dans la quantification à faible débit. La quantification à faible débit peut entraîner une perte de précision, car la conversion de la gamme de valeurs des nombres flottants en nombres à points fixes entraîne une perte de précision. Pendant la formation QAT, l'erreur de quantification est intégrée à la fonction perte de formation, permettant la formation d'un modèle avec des paramètres de quantification.

<!-- source: EN PDF p125; unit 1334 -->

Contrastant avec la Quantification Post Training (PTQ) fournie par RKNN-Toolkit2, les caractéristiques de ces deux méthodes de quantification sont les suivantes :

<!-- source: EN PDF p126; unit 1335 -->

| Méthode de quantification | Formation secondaire basée sur le cadre initial | Ensemble de données | Régler les paramètres de poids | Fonction perte | Résultats |
| --- | --- | --- | --- | --- | --- |
| Quantification des formations post-formation (PTQ) | Non | Petite quantité de données non marquées | Non | Sans objet | Optimisé |
| Quantification- Formation consciente (QAT) | Oui | Ensemble de données complet sur la formation | Oui | La perte de quantification est incluse dans la fonction de perte de formation. | Lorsqu'il y a des opérateurs qui ne supportent pas la QAT, la performance est légèrement inférieure à PTQ. |

<!-- source: EN PDF p126; unit 1336 -->

#### 6\.4.2 Principe de la TQ {#642-qat-principle}

<!-- source: EN PDF p126; unit 1337 -->

Pendant la formation QAT, tous les poids sont stockés et les calculs sont effectués en format flottant, ce qui garantit que les fonctions de rétropropagation sont correctes et que le modèle peut être entraîné efficacement. Contrairement à l'entraînement d'un modèle à point flottant, QAT insère des modules FakeQuantize à des emplacements quantifiables dans le modèle pour simuler la perte de précision lors de la conversion des nombres à point flottant en nombres à point fixe. Cela permet à la fonction perte de reconnaître et d'optimiser la quantification, assurant des résultats d'inférence précis lorsque le modèle est converti en un modèle à point fixe.

<!-- source: EN PDF p126; unit 1338 -->

La formation QAT est largement utilisée et soutenue par des cadres d'inférences. Les utilisateurs peuvent se référer aux liens ci-dessous pour des instructions d'utilisation plus détaillées.

<!-- source: EN PDF p126; unit 1339 -->

Pytorch - https://pytorch.org/blog/quantization-in-practice/#quantization-aware-training-qat

<!-- source: EN PDF p126; unit 1340 -->

Paddle - https://paddleslim.readthedocs.io/zh-cn/develop/api\_cn/dygraph/quanter/qat.html

<!-- source: EN PDF p126; unit 1341 -->

Flux de tension - https://www.tensorflow.org/model\_optimization/guide/quantization/training

<!-- source: EN PDF p126; unit 1342 -->

#### 6\.4.3 Lignes directrices sur l'utilisation de la TQA {#643-qat-usage-guidelines}

<!-- source: EN PDF p126; unit 1343 -->

Comme l'utilisation de QAT nécessite un code de formation supplémentaire et qu'il peut y avoir des conflits avec la fonctionnalité de certains dépôts à source ouverte, il est recommandé d'envisager d'utiliser QAT lorsque les deux conditions suivantes sont remplies:

<!-- source: EN PDF p126; unit 1344 -->

Voir le chapitre 7 pour une enquête de précision quantifiée afin de confirmer que la fonction PTQ de RKNN ne satisfait pas aux exigences de précision.

<!-- source: EN PDF p126; unit 1345 -->

Voir le chapitre 6.3 pour explorer la quantification hybride et confirmer que la fonction de quantification hybride de RKNN ne répond pas aux exigences de précision et de performance.

<!-- source: EN PDF p126; unit 1346 -->

#### 6\.4.4 Exemple de mise en oeuvre de la TQA et instructions de configuration {#644-qat-implementation-example-and-configuration-instructions}

<!-- source: EN PDF p126; unit 1347 -->

Voici les documents pour les fonctions QAT dans différents cadres. Veuillez consulter la documentation officielle pour une utilisation réelle.

<!-- source: EN PDF p127; unit 1348 -->

PyTorch: https://pytorch.org/docs/stable/quantization.html (PyTorch a plusieurs jeux d'interfaces de quantification. RKNN prend actuellement en charge les modèles quantifiés générés par l'interface FX, en particulier l'interface prepar\_qat\_fx et ses interfaces associées.)

<!-- source: EN PDF p127; unit 1349 -->

Paddle: https://www.paddlepaddle.org.cn/tutorials/projectdetail/3949129#anchor-14

<!-- source: EN PDF p127; unit 1350 -->

TensorFlow: https://www.tensorflow.org/model\_optimization/guide/quantization/training

<!-- source: EN PDF p127; unit 1351 -->

Prendre PyTorch comme exemple pour démontrer le processus de mise en oeuvre de la TAQ et quelques considérations importantes.

<!-- source: EN PDF p127; unit 1352 -->

```text
# for 1.10 <= torch <= 1.13
import torch
class M(torch.nn.Module):
 def __init__(self):
 super().__init__()
 self.conv = torch.nn.Conv(3, 8, 3, 1)

 def forward(self, x):
 x = self.conv(x)
 return x

# initialize a floating point model
float_model = M().train()

from torch.quantization import quantize_fx, QConfig, FakeQuantize, MovingAverageMinMaxObserver, MovingAveragePerChannelMinMaxObserver

qconfig = QConfig(activation=FakeQuantize.with_args(observer=
        MovingAverageMinMaxObserver,
        quant_min=0,
        quant_max=255,
        reduce_range=False), # reudece_range -> the default is True

 weight=FakeQuantize.with_args(observer=
      MovingAveragePerChannelMinMaxObserver,
      quant_min=-128,
      quant_max=127,
      dtype=torch.qint8,
      qscheme=torch.per_channel_affine,
      #qscheme->the default is torch.per_channel_symmetric
      reduce_range=False))
qconfig_dict = {"": qconfig}
model_qat = quantize_fx.prepare_qat_fx(float_model, qconfig_dict)

# define the training loop for quantization aware training
def train_loop(model, train_data):
 model.train()
 for image, target in data_loader:
  ...
# Run training
train_loop(model_qat, train_loop)

model_qat = quantize_fx.convert_fx(model_qat)
```

<!-- source: EN PDF p128; unit 1353 -->

Dans le flux de code ci-dessus, sauf pour les ajustements apportés à la configuration qconfig pour le matériel RKNN, toutes les autres opérations sont mises en œuvre selon les indications fournies dans les codes officiels. Il y a deux principales modifications dans le qconfig :

<!-- source: EN PDF p128; unit 1354 -->

La configuration de quantification d'activation spécifie reduce\_range comme Faux. Lorsque reduce\_range est Faux, la plage de quantification efficace est de -128 à 127. Lorsque reduce\_range est vrai, la plage de quantification efficace est de -64 à 63, ce qui entraîne une performance de quantification plus faible. Les supports matériels RKNN réduisent\_range comme Faux.

<!-- source: EN PDF p128; unit 1355 -->

La configuration de quantification de poids spécifie qscheme comme torch.per\_channel\_affine. La valeur par défaut torch.per\_channel\_symétrie limite le point zéro à 0, mais le matériel RKNN supporte le point zéro non zéro. Par conséquent, torch.per\_channel\_affine est choisi.

<!-- source: EN PDF p128; unit 1356 -->

#### 6\.4.5 Opérateurs soutenus dans le TQA {#645-supported-operators-in-qat}

<!-- source: EN PDF p128; unit 1357 -->

En prenant PyTorch comme exemple, pendant le processus QAT, les opérateurs Conv et Linear avec des paramètres de poids sont d'abord quantifiés selon les règles QAT. Ensuite, d'autres opérateurs sont examinés. S'ils respectent les règles de quantification régulières, ils seront quantifiés en quantification régulière. Si un opérateur ne respecte pas les règles QAT et de quantification régulière, il maintiendra la règle de calcul FP32.

<!-- source: EN PDF p128; unit 1358 -->

Les différents cadres ont des niveaux d'appui différents. Les utilisateurs peuvent consulter les liens suivants pour obtenir des informations plus détaillées sur les opérateurs de quantification supportés en fonction du cadre et de la version qu'ils utilisent:

<!-- source: EN PDF p128; unit 1359 -->

Pytorch: https://github.com/pytorch/pytorch/blob/main/torch/ao/quantization/quantization\_mappings.py

<!-- source: EN PDF p128; unit 1360 -->

Paddle: https://github.com/PaddlePaddle/Paddle/blob/86df789a567f1285101c57b6e3ada4b952c58f48/python/pad dle/quantization/config.py

<!-- source: EN PDF p128; unit 1361 -->

Flux de tension: https://www.tensorflow.org/model\_optimization/api\_docs/python/tfmot/quantization/keras/QuantizeC onfig

<!-- source: EN PDF p128; unit 1362 -->

#### 6\.4.6 Manipulation des opérateurs en point flottant dans le modèle QAT {#646-handling-of-floating-point-operators-in-qat-model}

<!-- source: EN PDF p128; unit 1363 -->

Dans le modèle QAT, lorsqu'un opérateur ne peut pas être quantifié, le calcul en point flottant sera utilisé. Lors de la conversion de ces opérateurs en modèles RKNN, il y a deux scénarios à considérer.

<!-- source: EN PDF p128; unit 1364 -->

1\. Les opérateurs précédents et suivants sont quantifiables:

<!-- source: EN PDF p129; unit 1365 -->

![Figure 6-5 Le PO QAT est précédé et suivi par des opérateurs quantifiables](/docs/rockchip-rknn-sdk-user-guide/assets/en-p129-figure-01.webp)

<!-- source: EN PDF p129; unit 1366 -->

Figure 6-5 Le PO QAT est précédé et suivi par des opérateurs quantifiables

<!-- source: EN PDF p129; unit 1367 -->

Comme le montre l'image de gauche ci-dessus, l'opérateur gelu dans le modèle original est un opérateur à point flottant, tandis que les opérateurs conv2d précédents et suivants sont quantifiés. Lors du chargement du modèle avec RKNN-Toolkit2, l'opérateur à point flottant entre les deux opérateurs quantifiés est converti en un opérateur quantisé pour améliorer les performances d'inférence sans perte de précision. Après conversion en modèle RKNN, la structure est comme montrée dans l'image de droite ci-dessus.

<!-- source: EN PDF p129; unit 1368 -->

1\. Les opérateurs non quantifiables existent avant ou après:

<!-- source: EN PDF p130; unit 1369 -->

![Figure 6-6 Le PO QAT est précédé et suivi par des opérateurs non quantifiables](/docs/rockchip-rknn-sdk-user-guide/assets/en-p130-figure-01.webp)

<!-- source: EN PDF p130; unit 1370 -->

Figure 6-6 Le PO QAT est précédé et suivi par des opérateurs non quantifiables

<!-- source: EN PDF p130; unit 1371 -->

Comme le montre l'image de gauche ci-dessus, les opérateurs gelu et softmax du modèle original sont des opérateurs flottants, tandis que les opérateurs conv2d précédents et suivants sont quantifiés. Lors du chargement du modèle avec RKNN-Toolkit2, puisque les paramètres de quantification sont manquants en gelu et softmax, ils resteront en format flottant. Après conversion à un modèle RKNN, comme le montre l'image de droite ci-dessus, un opérateur de déquantisation exDataConvert est inséré avant exGelu et un opérateur de quantisation exDataConvert est inséré après Softmax. Ces opérateurs de quantisation et de déquantisation insérés introduitront des latences supplémentaires.

<!-- source: EN PDF p130; unit 1372 -->

#### 6\.4.7 Résumé de l'expérience du TQA {#647-summary-of-qat-experience}

<!-- source: EN PDF p130; unit 1373 -->

1\. Configurations QAT

<!-- source: EN PDF p130; unit 1374 -->

Pour la formation QAT, il faut souvent ajuster les configurations pour obtenir de meilleurs résultats en fonction des caractéristiques des différents matériels. Pour RKNPU, il est recommandé de se référer aux instructions de code du chapitre 6.4.4 pour configurer les paramètres qconfig.

<!-- source: EN PDF p130; unit 1375 -->

2\. Réglage des paramètres de quantification sauvegardés dans le modèle

<!-- source: EN PDF p130; unit 1376 -->

Par exemple, dans la fonction sigmoïde, les paramètres de quantification enregistrés par l'opérateur sigmoïde dans le modèle ne sont peut-être pas les paramètres de quantification réels utilisés pendant l'inférence. Dans le code officiel (https://github.com/pytor ch/pytorch/blob/main/aten/src/ATen/native/quantized/cpu/qsigmoid.cpp), les paramètres de quantification de la fonction sigmoïde sont ajustés pendant l'inférence, en réglant min à 0 et max à

<!-- source: EN PDF p130; unit 1377 -->

3\. Pour aborder ce phénomène, RKNN-Toolkit2 ajustera les paramètres de quantification pour ces opérateurs pendant la phase de conversion du modèle pour rapprocher les résultats de l'inférence des résultats de l'inférence PyTorch d'origine.

<!-- source: EN PDF p131; unit 1378 -->

## 7 Dépannage de l'exactitude {#7-accuracy-troubleshooting}

<!-- source: EN PDF p131; unit 1379 -->

Le dépannage des problèmes de précision du modèle comporte généralement deux aspects : le dépannage de la précision du simulateur et le dépannage de la précision du temps d'exécution côté carte. Les résultats corrects de l'inférence du simulateur sont la condition préalable pour une inférence correcte de l'exécution côté carte. Il est donc essentiel de prioriser les résultats corrects dans le simulateur avant de résoudre les problèmes de précision des temps d'exécution côté carte.

<!-- source: EN PDF p131; unit 1380 -->

Par conséquent, ce chapitre donnera des suggestions et des solutions de dépannage pour la précision du simulateur et le dépannage de la précision d'exécution. La figure suivante montre les étapes spécifiques de dépannage:

<!-- source: EN PDF p131; unit 1381 -->

![Figure 7-1 L'étape de l'analyse de précision](/docs/rockchip-rknn-sdk-user-guide/assets/en-p131-figure-01.webp)

<!-- source: EN PDF p131; unit 1382 -->

Figure 7-1 L'étape de l'analyse de précision

<!-- source: EN PDF p131; unit 1383 -->

Le dépannage de précision du simulateur est principalement divisé en deux sous-étapes : le dépannage de précision du simulateur FP16 et le dépannage de précision de quantification du simulateur (la boîte de couleur foncée de la figure ci-dessus).

<!-- source: EN PDF p131; unit 1384 -->

Le dépannage de la précision d'exécution est principalement divisé en deux sous-étapes : le dépannage de la précision de la carte de connexion et le dépannage de la précision d'exécution (boîte de couleur claire dans la figure ci-dessus).

<!-- source: EN PDF p131; unit 1385 -->

La distance de cosine peut être utilisée comme critère de base pour juger de la précision, mais l'impact final de la quantification sur la précision doit encore être validé sur l'ensemble de données.

<!-- source: EN PDF p131; unit 1386 -->

### 7\.1 Dépannage des problèmes d'exactitude du simulateur {#71-simulator-accuracy-troubleshooting}

<!-- source: EN PDF p131; unit 1387 -->

Les résultats corrects de l'inférence du simulateur sont la condition préalable à une inférence correcte de l'exécution côté carte, de sorte que la priorité doit être donnée à la justesse des résultats de l'inférence du simulateur.

<!-- source: EN PDF p131; unit 1388 -->

L'inférence du simulateur sur RKNN-Toolkit2 peut être divisée en inférence et inférence de quantification FP16. Les résultats de l'inférence FP16 doivent être exacts pour que l'inférence de quantisation soit correcte. Par conséquent, lorsqu'il y a des problèmes de précision avec l'inférence de quantification, il est essentiel de vérifier d'abord l'inférence de FP16 et de résoudre ensuite les problèmes de précision avec l'inférence de quantisation.

<!-- source: EN PDF p131; unit 1389 -->

#### 7\.1.1 Précision du simulateur FP16 {#711-simulator-fp16-accuracy}

<!-- source: EN PDF p131; unit 1390 -->

RKNPU ne supporte pas actuellement les calculs FP32, de sorte que le simulateur par défaut est en FP16 lorsque la quantification n'est pas activée. Pour convertir le modèle original en modèle FP16 RKNN, utilisez l'interface rknn.build() avec le paramètre do\_quantization set False. Ensuite, appelez rknn.init\_runtime(target=None) et rknn.inference()interfaces pour l'inférence de simulation FP16 et pour obtenir les résultats de sortie.

<!-- source: EN PDF p132; unit 1391 -->

Si la sortie d'inférence FP16 est incorrecte, les utilisateurs peuvent effectuer le dépannage suivant :

<!-- source: EN PDF p132; unit 1392 -->

Erreur de configuration

<!-- source: EN PDF p132; unit 1393 -->

Les informations de configuration du modèle sont principalement concentrées dans l'interface rknn.config(). En même temps, il y a aussi une petite quantité d'informations de configuration dans d'autres API qui peuvent affecter la précision de FP16. Les principaux paramètres sont les suivants:

<!-- source: EN PDF p132; unit 1394 -->

valeur moyenne / valeur std\_ : Paramètres de normalisation du modèle. Généralement, le fonctionnement de normalisation d'entrée du modèle original est implémenté dans le prétraitement d'entrée du modèle. Cependant, pour les modèles RKNN pendant l'inférence, ce fonctionnement de normalisation peut être inclus (lorsque la quantification est activée, l'ensemble de données de correction de quantification sera normalisé en premier). Par conséquent, lorsque le modèle original a une étape de normalisation, assurez-vous que ces paramètres sont conformes aux paramètres de normalisation utilisés dans le modèle original.

<!-- source: EN PDF p132; unit 1395 -->

input\_size\_list: Si les informations de forme de noeud d'entrée des interfaces rknn.load\_tensorflow(), rknn.load\_pytorch() et rknn.load\_onnx() sont configurées incorrectement, elles entraîneront des résultats d'inférence incorrects.

<!-- source: EN PDF p132; unit 1396 -->

entrées / sorties : Si les noms de nœuds d'entrée et de sortie des interfaces rknn.load\_tensorflow() et rknn.load\_onnx() sont configurés incorrectement, cela entraînera des résultats d'inférence incorrects.

<!-- source: EN PDF p132; unit 1397 -->

paramètres de l'interface d'inférence : Les paramètres d'entrée pour l'interface rknn.inference() comprennent principalement les entrées et le format data\_format.

<!-- source: EN PDF p132; unit 1398 -->

Généralement dans l'environnement Python, les données image sont lues en utilisant cv2.imread(). Dans ce cas, il est important de noter que le format d'image lu par cv2.imread() est BGR. Si l'entrée du modèle original est BGR (comme dans la plupart des modèles caffe), il n'est pas nécessaire de régler l'ordre RGB. Cependant, si l'entrée du modèle original est RGB, les utilisateurs doivent utiliser cv2.cvtColor(img, cv2.COLOR\_BGR2RGB) pour convertir les données d'image en RGB. De plus, les dimensions de forme de l'image lue par cv2.imread() sont de 3 dimensions, mais la forme d'entrée de la plupart des modèles est de 4 dimensions. Par conséquent, les utilisateurs doivent utiliser np.expand\_dims(img, 0) pour étendre la forme d'entrée à 4 dimensions avant de la passer à l'interface rknn.inference(). La mise en page de l'image lue par cv2.imread() est NHWC, et la valeur par défaut de data\_format est également NHWC, donc il n'est pas nécessaire de définir le paramètre data\_format.

<!-- source: EN PDF p132; unit 1399 -->

Si les données d'entrée du modèle ne sont pas lues par cv2.imread(), il est nécessaire de connaître la disposition des données d'entrée et de définir correctement le paramètre data\_format. Assurez-vous également que la forme des données d'entrée est conforme au modèle original. Si les données d'entrée sont des données d'image, assurez-vous que son ordre RGB est compatible avec le modèle original.

<!-- source: EN PDF p132; unit 1400 -->

La vérification des configurations des paramètres est une étape cruciale et est la principale raison pour laquelle de nombreux utilisateurs rencontrent des résultats d'inférence FP16 incorrects. Les étapes spécifiques de dépannage sont les suivantes:

<!-- source: EN PDF p132; unit 1401 -->

1\. Effectuez l'inférence en utilisant le modèle original dans le cadre d'inférence original et enregistrez les résultats de l'inférence.

<!-- source: EN PDF p132; unit 1402 -->

2\. Utilisez le RKNN-Toolkit2 pour convertir et déduire le modèle original. Utilisez les mêmes données d'entrée que dans l'étape précédente et définissez le mode d'inférence FP16 (set do\_quantization to False in rknn.build()). De plus, le paramètre cible de rknn.init\_runtime() est défini à None pour appeler le simulateur RKNN-Toolkit2 pour l'inférence, et enregistrer les résultats de l'inférence.

<!-- source: EN PDF p132; unit 1403 -->

3\. Comparer les résultats des deux inférences. Si les résultats sont relativement cohérents (la distance de lacosine peut être utilisée pour juger de la cohérence), cela indique que les configurations ci-dessus sont correctes.

<!-- source: EN PDF p132; unit 1404 -->

4\. Si les résultats sont incohérents, vérifiez si les paramètres ci-dessus sont corrects.

<!-- source: EN PDF p132; unit 1405 -->

Si les configurations des paramètres ci-dessus sont correctes et que les résultats sont toujours incohérents, cela peut être dû à des tenseurs dans le modèle dépassant la plage d'expression FP16.

<!-- source: EN PDF p132; unit 1406 -->

Dépassant la plage d'expression FP16

<!-- source: EN PDF p133; unit 1407 -->

Lorsqu'il est converti de FP32 à FP16, les tenseurs intermédiaires du modèle peuvent rencontrer des problèmes de débordement. Puisque le type de données typique pour l'inférence du modèle est FP32, si les tenseurs du modèle pendant l'inférence ont des valeurs dépassant la plage d'expression FP16 (-65504=65504), le tenseur débordera, ce qui entraînera des résultats anormaux d'inférence du modèle.

<!-- source: EN PDF p133; unit 1408 -->

Pour les problèmes de débordement, les utilisateurs peuvent utiliser l'interface rknn.accuracy\_analysis(..., cible=None) (voir l'analyse de précision du modèle) pour l'analyse de précision du simulateur FP16. Si la colonne entière ou une colonne unique de simulateur\_error dans les résultats d'analyse a une valeur anormale (si des mots tels que « inf » apparaissent), un débordement FP16 peut se produire. Dans ce cas, les utilisateurs peuvent essayer de modifier la structure du modèle pour s'assurer que tous les tenseurs du modèle ne débordent pas dans FP16 (comme ajouter quelques couches BN, etc.).

<!-- source: EN PDF p133; unit 1409 -->

Si les configurations des paramètres ci-dessus sont correctes et qu'il n'y a pas de dépassement FP16, mais que les résultats sont toujours incohérents, il peut s'agir d'un problème avec l'implémentation interne du simulateur. Veuillez fournir le fichier de reproduction du modèle à l'équipe NPU Rockchip pour analyse et résolution.

<!-- source: EN PDF p133; unit 1410 -->

#### 7\.1.2 Précision de quantification des simulateurs {#712-simulator-quantization-accuracy}

<!-- source: EN PDF p133; unit 1411 -->

Après avoir exclu les problèmes de précision FP16, le modèle peut être quantifié (lorsqu'il utilise l'interface rknn.build(), définissez le paramètre do\_quantization à True), puis appelez l'interface rknn.accuracy\_analysis(..., cible=None) (voir l'analyse de précision du modèle) pour effectuer l'analyse de précision de la quantification du simulateur.

<!-- source: EN PDF p133; unit 1412 -->

Si dans les résultats d'analyse, les utilisateurs trouvent que la précision de toute la colonne de simulateur\_error a chuté de façon significative, et il n'y a pas de couche spécifique avec une diminution considérable de la précision dans la colonne unique de simulateur\_error, enquêtent principalement dans les domaines suivants:

<!-- source: EN PDF p133; unit 1413 -->

Erreurs de configuration

<!-- source: EN PDF p133; unit 1414 -->

Comme pour les problèmes de configuration avec l'inférence FP16, les configurations incorrectes peuvent entraîner des problèmes de précision de l'inférence quantifiée. Par conséquent, en s'assurant de la bonne configuration de l'inférence FP16, il reste à vérifier les paramètres de configuration suivants.

<!-- source: EN PDF p133; unit 1415 -->

Quant\_img\_RGB2GR: Indique s'il faut effectuer l'opération RGB2BGR lors du chargement des images quantisées, généralement utilisées pour les modèles caffe. Pour plus d'informations, reportez-vous à l'explication du paramètre quant\_img\_RGB2BGR. Ce paramètre doit être cohérent avec l'ordre des canaux des images d'entraînement. Les erreurs de configuration peuvent entraîner une diminution significative de la précision de quantification.

<!-- source: EN PDF p133; unit 1416 -->

optimisation\_level: Le choix du niveau d'optimisation, par défaut à 3, représentant la priorité de vitesse. Dans ce cas, certaines règles d'optimisation qui affectent légèrement la précision sont activées pour améliorer les performances. Si cette configuration est abaissée (par exemple, définie à 0), ces règles d'optimisation seront désactivées.

<!-- source: EN PDF p133; unit 1417 -->

dataset: Configuration de l'ensemble de données de correction de quantification pour l'interface rknn.build(). Il est utilisé pour calculer les paramètres de quantification appropriés (échelle/zero\_point) pour chaque tenseur pendant le processus de quantification. Si un ensemble de données de correction avec des différences significatives par rapport au scénario de déploiement réel est sélectionné, il peut entraîner une diminution de la précision. De plus, avoir trop ou trop peu d'images de correction peut affecter la précision (en général choisir 20 à 200 images).

<!-- source: EN PDF p133; unit 1418 -->

Pour vérifier spécifiquement les problèmes de configuration des paramètres de quantification, suivez généralement les étapes suivantes :

<!-- source: EN PDF p133; unit 1419 -->

1\. Effectuez directement l'inférence de quantification, puis vérifiez les résultats de l'inférence et comparez-les avec les résultats de l'inférence du modèle original dans le cadre de l'inférence originale. Si la différence de résultats n'est pas très grande, on peut considérer que les paramètres quant\_img\_RGB2GR et dataset sont fondamentalement corrects.

<!-- source: EN PDF p133; unit 1420 -->

2\. Si la différence de résultats est encore évidente :

<!-- source: EN PDF p133; unit 1421 -->

Si le format d'entrée du modèle original est BGR (commun dans les modèles caffe), modifiez quant\_img\_RGB2BGR en True. En ce qui concerne l'ordre RGB de l'entrée du modèle, les utilisateurs peuvent se référer au code de traitement des données d'entrée à l'étape précédente de vérification de la précision de l'inférence FP16.

<!-- source: EN PDF p134; unit 1422 -->

Au départ, utilisez une seule image pour la quantification (leave only one line in dataset.txt) et effectuez une inférence à l'aide de cette image. Si la précision d'une image unique s'améliore de façon significative, elle indique que le choix précédent de l'ensemble de données de correction de quantification pourrait ne pas être optimal. Envisager de recapter les images qui correspondent mieux au scénario de déploiement (si l'amélioration n'est pas évidente, il se peut que ce ne soit pas un problème avec l'ensemble de données).

<!-- source: EN PDF p134; unit 1423 -->

Si une seule image a été utilisée à l'origine pour la quantification (il n'y a qu'une ligne dans dataset.txt), les utilisateurs peuvent essayer d'utiliser plus d'images pour la quantification, qui peut être augmentée à environ 20 à 200 images.

<!-- source: EN PDF p134; unit 1424 -->

Après vérification de la configuration ci-dessus, il ne devrait pas y avoir de résultats de quantification complètement erronés. Si la situation est complètement erronée, veuillez vérifier à nouveau la configuration ci-dessus. Après avoir confirmé que la configuration est correcte, si la précision du modèle n'est pas encore suffisante, les utilisateurs peuvent essayer de modifier les configurations connexes telles que les méthodes de quantification et les algorithmes. Méthodes de quantification et algorithmes de quantisation

<!-- source: EN PDF p134; unit 1425 -->

Certains modèles ne sont pas faciles à quantifier. Dans de tels cas, essayez de passer à différentes méthodes de quantification et algorithmes. Actuellement, il existe deux méthodes principales de quantification : calque et canal, qui peuvent être définis par le paramètre quantized\_method dans l'interface rknn.config() (par défaut, canal). Les algorithmes de quantification comprennent principalement la normale, kl\_diversence et mmse, qui peuvent être configurés à travers le paramètre quantized\_algorithm dans l'interface rknn.config() (par défaut est normal).Voici les étapes :

<!-- source: EN PDF p134; unit 1426 -->

1\. Si la méthode originale était la quantification des couches, essayez de passer à la quantisation des canaux. En général, la quantisation des canaux fournit souvent une précision significativement plus élevée que la quantification des couches.

<!-- source: EN PDF p134; unit 1427 -->

2\. Si la méthode de quantification est déjà canalisée, mais que la précision est encore insuffisante, envisager de changer l'algorithme de quantification de la normale à kl\_diversence ou mmse. Notez que cela peut augmenter de façon significative le temps de quantification, mais peut donner une meilleure précision que la normale. La performance d'exécution n'est pas affectée.

<!-- source: EN PDF p134; unit 1428 -->

Si, après avoir utilisé la méthode ci-dessus, la précision de toute la colonne dans simulateur\_error reste insatisfaisante, et que certaines couches de la colonne unique montrent une diminution significative de la précision, elle peut être due à une mauvaise répartition du poids dans ces couches, ce qui entraîne une perte substantielle de précision après quantification. Par exemple, si la répartition du poids des poids Conv est très inégale, les utilisateurs peuvent envisager d'utiliser la quantification hybride pour améliorer encore la précision du modèle. Voici les étapes:

<!-- source: EN PDF p134; unit 1429 -->

1\. Utilisez l'interface d'analyse de précision pour analyser la précision, découvrir le calque qui provoque une diminution de la précision et enregistrer le nom du tenseur de sortie du calque correspondant. (Note : parce que les erreurs accumulent couche par couche, les couches plus proches de l'avant ont un impact plus important sur la précision finale. Considérez donc à la fois la perte de précision de la colonne unique de simulateur\_error et la position du calque dans le modèle.)

<!-- source: EN PDF p134; unit 1430 -->

2\. Utilisez la méthode de quantification hybride et écrivez le nom du tenseur obtenu à l'étape précédente dans le fichier de configuration de quantisation hybride (voir la Quantisation hybride).

<!-- source: EN PDF p134; unit 1431 -->

3\. Terminez les étapes de quantification hybride et testez la précision (les utilisateurs peuvent continuer à utiliser l'interface d'analyse de précision pour voir les changements de précision).

<!-- source: EN PDF p134; unit 1432 -->

En général, la précision du modèle peut être améliorée après une quantification hybride. Si l'amélioration n'est pas évidente ou pas suffisante, les utilisateurs peuvent essayer d'effectuer une quantification hybride sur plus de couches. Cependant, cela entraînera également une diminution des performances d'inférence. Par conséquent, les utilisateurs doivent équilibrer la précision et la vitesse lors de l'application de la quantification hybride. Une autre méthode spéciale est que lorsque l'Op avec une précision réduite est dans le dernier calque, les utilisateurs peuvent choisir de déplacer l'exécution de l'opération de ce calque à post-traitement, ce qui permettra également d'éviter efficacement le problème de précision de ce calque.

<!-- source: EN PDF p134; unit 1433 -->

QAT (Formation de qualité) :

<!-- source: EN PDF p135; unit 1434 -->

Si la précision est encore insuffisante après la quantification hybride, ou si la précision est suffisante, mais que la performance ne répond pas aux exigences en raison de la quantification hybride, les utilisateurs peuvent envisager d'utiliser Quantization-Aware Training (QAT) pour reformer le modèle. Exporter le modèle avec des paramètres de quantification (p. ex. dans des formats comme ONNX, PyTorch, TensorFlow Lite).

<!-- source: EN PDF p135; unit 1435 -->

### 7\.2 Dépannage des problèmes d'exactitude du temps de fonctionnement {#72-runtime-accuracy-troubleshooting}

<!-- source: EN PDF p135; unit 1436 -->

Lorsque la précision du simulateur est normale, des résultats d'inférence anormales peuvent encore se produire lors du déploiement de l'API C côté carte. Il y a généralement trois raisons pour ce problème. La première est causée par un bogue dans le temps d'exécution du tableau. La seconde est une utilisation incorrecte de l'API C RKNPU2 lors de la programmation de l'interface. La troisième est un pré-traitement incorrect ou un post-traitement du modèle.

<!-- source: EN PDF p135; unit 1437 -->

Lors de la rencontre de tels problèmes, les utilisateurs peuvent d'abord utiliser la fonction connectée au tableau pour vérifier rapidement si elle est causée par un bug dans l'exécution du tableau. S'il n'y a pas de problème avec le tableau connecté, alors vérifiez le problème de déploiement de l'API C.

<!-- source: EN PDF p135; unit 1438 -->

#### 7\.2.1 Précision liée au carte {#721-board-connected-accuracy}

<!-- source: EN PDF p135; unit 1439 -->

1\. Après avoir configuré l'environnement de débogage connecté à la carte (voir Configuration de l'environnement du périphérique NPU pour la configuration de l'environnement), connectez la carte à l'ordinateur via USB, puis utilisez RKNN-Toolkit2 pour effectuer une inférence connectée à la carte (définissez le paramètre cible de rknn.init\_runtime(), tel que cible='rk3566'), et vérifiez si les résultats de l'inférence sont approximativement corrects (parce que le simulateur ne simule pas strictement le matériel NPU, les résultats peuvent ne pas être entièrement cohérents avec le simulateur).

<!-- source: EN PDF p135; unit 1440 -->

2\. Si les résultats de l'inférence dans les étapes ci-dessus sont significativement différents des résultats de l'inférence du simulateur, on peut d'abord déterminer qu'il y a un bug dans le temps d'exécution du tableau. Dans ce cas, les utilisateurs peuvent utiliser l'interface d'analyse de précision (voir l'analyse de précision du modèle) pour effectuer une analyse de précision liée au tableau (utiliser l'interface rknn.exactitude\_analyse() et définir le paramètre cible, comme cible='rk3566'). Une fois l'analyse de précision terminée, les résultats d'analyse de chaque couche seront produits.

<!-- source: EN PDF p135; unit 1441 -->

3\. Vérifiez la colonne single\_sim de runtime\_error dans les résultats d'analyse. Si sa distance cosine est faible ou qu'elle est élevée (en jaune ou en rouge), ce qui entraîne une différence croissante entre la colonne entière de l'entrainement\_error et la colonne entière du simulateur\_error, il est possible que l'entrainement ait une perte de précision ou des anomalies lors de la mise en œuvre de cette couche. Dans ce cas, les résultats d'analyse et les modèles reproduits peuvent être remis à l'équipe de l'unité NPU Rockchip pour réparation.

<!-- source: EN PDF p135; unit 1442 -->

#### 7\.2.2 Précision du temps de fonctionnement {#722-runtime-accuracy}

<!-- source: EN PDF p135; unit 1443 -->

S'il n'y a pas de problème avec la précision liée au tableau, mais qu'il y a encore un problème avec la précision, le problème peut être dans le code C/C++ lui-même que l'utilisateur utilise l'API RKNN C pour la programmation. Dans ce cas, l'utilisateur doit vérifier soigneusement si la configuration de l'interface de l'API RKNN ès C est configurée. Correct, et si les processus de prétraitement et de posttraitement du modèle sont corrects (ils doivent être entièrement compatibles avec les processus du côté simulateur). Les utilisateurs peuvent le voir en suivant ces étapes :

<!-- source: EN PDF p135; unit 1444 -->

1\. Vérifier la configuration et les données d'entrée

<!-- source: EN PDF p135; unit 1445 -->

Vérifiez si l'entrée de l'API C est configurée correctement. Par exemple, RKNN-Toolkit2 a configuré la moyenne et la variance lors de la conversion du modèle RKNN, donc il n'est pas nécessaire d'effectuer une normalisation dans le code C/C++. Pour l'entrée tridimensionnelle, l'ordre des canaux est compatible avec les canaux d'entrée définis pendant la formation du modèle; pour les formes d'entrée 4 dimensions, fmt=NHWC; pour l'entrée non-4 dimensionnelle, fmt=UNDEFINED. Si les utilisateurs utilisent l'API générale, la taille du tampon d'entrée est égale au nombre d'éléments tenseurs d'entrée \* le nombre d'octets de chaque élément. Si les utilisateurs utilisent l'API à copie zéro, veuillez consulter le chapitre « Utilisation de zéro-copie RKNN Runtime Zero-Copy » pour la taille de la mémoire et le format de données d'entrée créés par l'interface rknn\_create\_mem.

<!-- source: EN PDF p136; unit 1446 -->

Après avoir confirmé que la configuration est correcte, les utilisateurs doivent vérifier les données de la couche d'entrée. les utilisateurs peuvent définir RKNN\_LOG\_LEVEL=5 avant de lancer l'application. Les résultats couche par couche pendant l'inférence seront enregistrés dans des fichiers au format numpy dans le répertoire /data/promps (Android system) ou /userdata/promps (Linux system). Vérifiez si le fichier numpy contenant le champ InputOperator répond aux attentes. Si les utilisateurs utilisent l'API générale, c'est le résultat de la normalisation des entrées; si les utilisateurs utilisent l'API à copie zéro, c'est les données avant la normalisation.

<!-- source: EN PDF p136; unit 1447 -->

2\. Vérifier la configuration et les données de sortie

<!-- source: EN PDF p136; unit 1448 -->

Après s'être assuré que l'entrée est correcte, vérifiez si la sortie du code est configurée correctement. Par exemple, si les utilisateurs utilisent l'API générale, lorsque vous définissez want\_float=1, la sortie est un résultat de type float32. Lors de la configuration want\_float=0, la sortie est un type de données quantifiées ou de type FP16 (type de données non quantifiées). Si les utilisateurs utilisent l'API à copie zéro, veuillez consulter le chapitre « Utilisation RKNN Runtime Zero-Copy » pour la taille de la mémoire et le format de données d'entrée créé par l'interface rknn\_create\_mem().

<!-- source: EN PDF p136; unit 1449 -->

Vérifiez les données de la couche de sortie. De même, après la création des fichiers numpy couche par couche ci-dessus, ouvrez le fichier numpy contenant le champ OutputOperator pour vérifier si les données sont correctes. Si les résultats d'entrée sont confirmés correctement mais que la sortie est toujours erronée, il peut y avoir un problème avec le traitement spécifique de type entrée/sortie dans l'exécution. Dans ce cas, les résultats d'analyse et le modèle reproduit peuvent être remis à l'équipe du NPU Rockchip pour réparation.

<!-- source: EN PDF p136; unit 1450 -->

## 8 Optimisation des performances {#8-performance-optimization}

<!-- source: EN PDF p136; unit 1451 -->

### 8\.1 Processus d'analyse de l'optimisation du rendement du modèle {#81-process-of-model-performance-optimization-analysis}

<!-- source: EN PDF p136; unit 1452 -->

#### 8\.1.1 Vérification de l'environnement de fonctionnement {#811-checking-the-runtime-environment}

<!-- source: EN PDF p136; unit 1453 -->

Au début de toute analyse et optimisation des performances, il est important d'établir une base de référence pour l'environnement d'essai. Seulement lorsque les bases de référence sont les mêmes, les données de performance mesurées deviennent significatives. Par exemple, tester la performance d'inférence d'un même modèle sous différentes fréquences peut entraîner des fluctuations significatives et ne peut être représenté par le temps moyen d'une seule série.

<!-- source: EN PDF p136; unit 1454 -->

Il y a plusieurs aspects à considérer lors de la requête et de la configuration de l'environnement de test:

<!-- source: EN PDF p136; unit 1455 -->

Interroger et régler les fréquences CPU, DDR et NPU

<!-- source: EN PDF p136; unit 1456 -->

Les fréquences fixes ont un impact direct sur la vitesse d'exécution, où les fréquences plus élevées donnent généralement de meilleures performances. Cependant, la relation entre les changements de fréquence et l'amélioration du rendement n'est pas linéaire. L'augmentation de la fréquence entraîne également une augmentation de la consommation d'énergie.

<!-- source: EN PDF p136; unit 1457 -->

Vous pouvez vous référer à la commande pour définir les fréquences fixes: https://github.com/airockchip/rknn\_model\_zoo/ blob/main/scaling\_frequency.sh

<!-- source: EN PDF p136; unit 1458 -->

Vous pouvez aussi utiliser la commande suivante pour définir le mode de performance :

<!-- source: EN PDF p136; unit 1459 -->

```text
echo performance | tee $(find /sys/ -name *governor) /dev/null || true
```

<!-- source: EN PDF p136; unit 1460 -->

Vérification de la version du pilote du noyau NPU

<!-- source: EN PDF p136; unit 1461 -->

Les options d'optimisation des performances pour certaines fonctionnalités ou opérateurs peuvent être spécifiques à la version pilote du noyau. Les versions pilotes du noyau plus récents peuvent intégrer les dernières implémentations d'optimisation sous-jacentes. Par conséquent, veuillez vérifier si vous utilisez une version pilote du noyau relativement récente. Il est recommandé de mettre à jour vers la version 0.8.8 ou ultérieure. Cette étape n'est pas obligatoire.

<!-- source: EN PDF p136; unit 1462 -->

Vous pouvez vérifier la version du pilote du noyau en utilisant les commandes suivantes:

<!-- source: EN PDF p137; unit 1463 -->

```text
cat /sys/kernel/debug/rknpu/version # for RK3566/RK3568/RK3588/RK3562/RK3576
cat /proc/rknpu/version # for RV1106/RV1106B/RV1103/RV1103B/RV1126B
```

<!-- source: EN PDF p137; unit 1464 -->

Remarque : RK2118 ne supporte pas encore la vérification du numéro de version NPU. Vérification de la charge NPU

<!-- source: EN PDF p137; unit 1465 -->

La charge NPU représente le pourcentage de temps pendant lequel le NPU exécute des tâches dans un délai donné. La charge reflète le niveau d'activité du NPU. Si la charge demandée est faible, elle indique que le NPU attend des soumissions de tâches pour une durée plus longue. Dans de tels cas, il est nécessaire d'étudier des facteurs tels que le temps d'entrée/sortie de données, les optimisations de prétraitement et de posttraitement dans l'application, etc. Alternativement, l'utilisation de multi-threading dans l'application peut aider à augmenter la charge NPU.

<!-- source: EN PDF p137; unit 1466 -->

Il est important de noter que la charge NPU ne représente pas directement l'utilisation réelle de MAC. L'utilisation de MAC reflète l'efficacité de l'exécution des tâches dans l'unité matérielle NPU.

<!-- source: EN PDF p137; unit 1467 -->

La commande pour interroger la charge NPU est la suivante :

<!-- source: EN PDF p137; unit 1468 -->

```text
cat /sys/kernel/debug/rknpu/load
# or
cat /proc/debug/rknpu/load
```

<!-- source: EN PDF p137; unit 1469 -->

Remarque : RK2118 ne supporte pas encore la vérification de la charge NPU.

<!-- source: EN PDF p137; unit 1470 -->

#### 8\.1.2 Analyse du temps de déploiement {#812-deployment-time-analysis}

<!-- source: EN PDF p137; unit 1471 -->

Le processus de déploiement complet peut être divisé en trois aspects en termes de consommation de temps : temps d'application utilisateur, temps de copie des données entrées-sorties et temps d'inférence du modèle. L'analyse de la répartition du temps de chaque étape peut aider à identifier les priorités d'optimisation. La consommation de temps de ces étapes peut être mesurée par l'horodatage dans l'application.

<!-- source: EN PDF p137; unit 1472 -->

Temps de demande de l'utilisateur :

<!-- source: EN PDF p137; unit 1473 -->

Le temps d'application de l'utilisateur se réfère principalement au temps non-NPU pendant le processus d'inférence. Généralement, il comprend le pré-traitement, le post-traitement et le temps d'exécution du code logique. Les utilisateurs ont le contrôle total sur cette partie. Si le temps d'application est significativement élevé en proportion du temps global, outre l'optimisation et la simplification du code, l'utilisateur peut essayer d'accélérer certaines opérations à l'aide de matériel dédié.

<!-- source: EN PDF p137; unit 1474 -->

Par exemple, les opérations de multiplication matricielle et d'ajout peuvent être accélérées en utilisant l'API Matmul pour invoquer le calcul assisté par NPU. De même, les opérations de mise à l'échelle d'images peuvent être accélérées en invoquant les interfaces de RGA.

<!-- source: EN PDF p137; unit 1475 -->

Temps de copie entrée-sortie:

<!-- source: EN PDF p137; unit 1476 -->

Lorsque vous utilisez l'API générale, il y a un temps de copie entre la mémoire entrée/sortie et la mémoire NPU. Cette fois-ci, vous pouvez imprimer l'API générale. Le temps de copie dépend de la performance du DDR et du CPU. Lorsque les données d'entrée-sortie sont petites, le temps de copie est faible. Cependant, lorsque les données sont grandes, il est temps ne peut pas être ignoré. Il est donc recommandé d'utiliser des API à copie zéro.

<!-- source: EN PDF p137; unit 1477 -->

Lorsque vous utilisez des API à copie zéro, la mémoire entrée-sortie est directement accessible par le NPU. Pour une utilisation détaillée des interfaces à copie zéro, veuillez consulter l'interface RKNN Runtime Zero-Copy.

<!-- source: EN PDF p137; unit 1478 -->

Temps d'inférence:

<!-- source: EN PDF p137; unit 1479 -->

Le temps que consomme le NPU pour l'inférence est influencé par des facteurs tels que la taille du modèle et la version de l'optimisation du compilateur. Le temps de raisonnement de l'impression LOG de RKNN est différent à différents niveaux RKNN\_LOG\_LEVEL parce que l'impression LOG prend un certain temps.

<!-- source: EN PDF p137; unit 1480 -->

En général, lorsque vous regardez le temps nécessaire pour l'inférence d'une image unique, le niveau LOG est fixé à 1, et la moyenne est prise après avoir exécuté plusieurs fois.

<!-- source: EN PDF p138; unit 1481 -->

### 8\.2 Analyse du rendement {#82-performance-analysis}

<!-- source: EN PDF p138; unit 1482 -->

#### 8\.2.1 Obtenir des renseignements sur le profil {#821-obtain-profile-information}

<!-- source: EN PDF p138; unit 1483 -->

Lorsque vous devez connaître la consommation de temps de la méthode d'inférence par calque, vous pouvez saisir la commande suivante pour imprimer des informations détaillées avant de lancer le programme :

<!-- source: EN PDF p138; unit 1484 -->

```text
export RKNN_LOG_LEVEL=4
./run_rknn_test ./test.rknn ./input.jpg
```

<!-- source: EN PDF p138; unit 1485 -->

Si elle est sur la plate-forme Android, vous pouvez obtenir des journaux détaillés par l'intermédiaire de la commande logcat après avoir exécuté.

<!-- source: EN PDF p138; unit 1486 -->

Si vous utilisez RKNN-Toolkit2, vous pouvez utiliser la méthode suivante pour obtenir la consommation de temps de chaque couche.

<!-- source: EN PDF p138; unit 1487 -->

```text
rknn.init_runtime(target=platform, perf_debug=True)
rknn.eval_perf()
```

<!-- source: EN PDF p138; unit 1488 -->

Vous pouvez obtenir le rapport d'analyse de rendement suivant :

<!-- source: EN PDF p138; unit 1489 -->

![Figure 8-1 Rapport d'analyse des résultats](/docs/rockchip-rknn-sdk-user-guide/assets/en-p138-figure-01.webp)

| Optype | Numéro d'appel | CPUTime(us) | GPUTime(us) | NPUTime(us) | Temps total(us) | Taux de temps(%) |
| --- | --- | --- | --- | --- | --- | --- |
| ConvLeakyRelu | 7 | 0 | 0 | 4584 | 4584 | 53\.77% |
| MaxPool | 6 | 0 | 0 | 2273 | 2273 | 26\.66% |
| Conv. | 2 | 0 | 0 | 846 | 846 | 9\.92% |
| Conv.Ajouter | 1 | 0 | 0 | 511 | 511 | 5\.99% |
| Séparer | 1 | 0 | 0 | 152 | 152 | 1\.78% |
| Fuite | 1 | 0 | 0 | 68 | 68 | 0\.80% |
| Opérateur de sortie | 1 | 62 | 0 | 0 | 62 | 0\.73% |
| Opérateur d'entrée | 1 | 29 | 0 | 0 | 29 | 0\.34% |

<!-- source: EN PDF p138; unit 1490 -->

Figure 8-1 Rapport d'analyse des résultats

<!-- source: EN PDF p138; unit 1491 -->

![Figure 8-2 Rapport d'analyse des résultats](/docs/rockchip-rknn-sdk-user-guide/assets/en-p138-figure-02.webp)

| ID | Optype | Type de données | Objectif | Forme d'entrée | Forme de sortie | DRDCycles | NPUCycles | MaxCycles | Heure(s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | Opérateur d'entrée | UINT8 | CPU | \ | (1,3,480,640) | 0 | 0 | 0 | 9 |
| 1 | ConvExSwish | INT8 | NPU | (1,3,480,640),(32,3,3,3),(32) | (1,32,240,320) | 794117 | 1382400 | 1382400 | 2805 |
| 2 | ConvExSwish | INT8 | NPU | (1,32,240,320),(64,32,3,3),(64) | (1,64,120,160) | 665207 | 691200 | 691200 | 1605 |
| 3 | ConvExSwish | INT8 | NPU | (1,64,120,160),(32,64,1,1),(32) | (1,32,120,160) | 332036 | 153600 | 332036 | 832 |
| 4 | ConvExSwish | INT8 | NPU | (1,64,120,160),(32,64,1,1),(32) | (1,32,120,160) | 332036 | 153600 | 332036 | 788 |
| 5 | ConvExSwish | INT8 | NPU | (1,32,120,160),(32,32,1,1),(32) | (1,32,120,160) | 248988 | 153600 | 248988 | 722 |
| 6 | ConvExSwish | INT8 | NPU | (1,32,120,160),(32,32,3,3),(32) | (1,32,120,160) | 250087 | 345600 | 345600 | 768 |
| 7 | Ajouter | INT8 | NPU | (1,32,120,160),(1,32,120,160) | (1,32,120,160) | 329574 | 0 | 329574 | 298 |
| 8 | Concat | INT8 | NPU | (1,32,120,160),(1,32,120,160) | (1,64,120,160) | 494407 | 0 | 494407 | 453 |
| 9 | ConvExSwish | INT8 | NPU | (1,64,120,160),(64,64,1,1),(64) | (1,64,120,160) | 497258 | 307200 | 497258 | 1427 |
| 10 | ConvExSwish | INT8 | NPU | (1,64,120,160),(128,64,3,3),(128) | (1,128,60,80) | 401859 | 691200 | 691200 | 962 |
| 11 | ConvExSwish | INT8 | NPU | (1,128,60,80),(64,128,1,1),(64) | (1,64,60,80) | 167682 | 76800 | 167682 | 405 |

<!-- source: EN PDF p138; unit 1492 -->

Figure 8-2 Rapport d'analyse des résultats

<!-- source: EN PDF p138; unit 1493 -->

Vous pouvez rapidement localiser les informations souhaitées en fonction du profil de performance global et du profil de performance couche par couche. Sur la base des données, nous pouvons formuler des stratégies d'optimisation ultérieures avec différents focus. Après avoir obtenu le profil, vous pouvez effectuer l'analyse suivante : analyser la couche de consommation de temps par couche pour découvrir les opérateurs à forte durée; analyser l'impact des opérateurs non-NPU; analyser le goulot de performance des opérateurs NPU. Ceci est discuté en détail ci-dessous.

<!-- source: EN PDF p138; unit 1494 -->

#### 8\.2.2 Analyser la couche longue par couche {#822-analyzing-the-time-consuming-layer-by-layer}

<!-- source: EN PDF p138; unit 1495 -->

Comme le montre la figure ci-dessous, vous pouvez trouver les opérateurs avec une consommation de temps élevée de la colonne Times et optimiser les opérateurs avec une consommation de temps élevée d'abord. Vous pouvez également regarder la colonne Type d'op pour savoir si les opérateurs très longs appartiennent à la même OpType, de sorte qu'ils peuvent être optimisés uniformément.

<!-- source: EN PDF p139; unit 1496 -->

![Figure 8-3 Analyse des performances des opérateurs qui prennent du temps](/docs/rockchip-rknn-sdk-user-guide/assets/en-p139-figure-01.webp)

| ID | Optype | Type de données | Objectif | Forme d'entrée | Forme de sortie | DRDCycles | NPUCycles | MaxCycles | Heure(s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 117 | Sigmoïde | INT8 | NPU | (1,83,60,80) | (1,83,60,80) | 186625 | 0 | 186625 | 541 |
| 118 | ConvRelu | INT8 | NPU | (1,128,60,80),(128,128,3,3),(128) | (1,128,60,80) | 327096 | 1382400 | 1382400 | 1595 |
| 119 | ConvRelu | INT8 | NPU | (1,128,60,80),(128,128,3,3),(128) | (1,128,60,80) | 327096 | 1382400 | 1382400 | 1596 |
| 120 | Conv. | INT8 | NPU | (1,128,60,80),(4,128,1,1),(4) | (1,4,60,80) | 103405 | 19200 | 103405 | 150 |
| 121 | Conv. | INT8 | NPU | (1,128,60,80),(1,128,1,1),(1) | (1,1,60,80) | 103345 | 19200 | 103345 | 150 |
| 122 | Sigmoïde | INT8 | NPU | (1,1,60,80) | (1,1,60,80) | 32181 | 0 | 32181 | 142 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 144 | Mousse | INT8 | NPU | (1,83,60,80),(1,1,60,80) | (1,83,60,80) | 319655 | 0 | 319655 | 414 |
| 145 | RéduireMax | INT8 | CPU | (1,83,60,80) | (1,1,60,80) | 0 | 0 | 0 | 7441 |
| 146 | ArgMax | INT8 | CPU | (1,83,60,80) | (1,1,60,80) | 0 | 0 | 0 | 7389 |
| 147 | Remodeler | INT64 | CPU | (1,1,60,80),(3) | (1,60,80) | 0 | 0 | 0 | 69 |
| 148 | Opérateur de sortie | INT64 | CPU | (1,60,80) | \ | 0 | 0 | 0 | 13 |

<!-- source: EN PDF p139; unit 1497 -->

Figure 8-3 Analyse des performances des opérateurs qui prennent du temps

<!-- source: EN PDF p139; unit 1498 -->

Un opérateur qui prend du temps n'est pas nécessairement un opérateur inefficace. Si son utilisation Mac est élevée, vous devriez envisager de réduire la taille de l'opérateur pour réduire la consommation de temps. Mais lorsque l'utilisation est faible, se concentrer est nécessaire.

<!-- source: EN PDF p139; unit 1499 -->

#### 8\.2.3 Analyser l'impact des opérateurs de processeurs {#823-analyze-the-impact-of-cpu-operators}

<!-- source: EN PDF p139; unit 1500 -->

Comme le montre la figure ci-dessous, vous pouvez voir que certains opérateurs qui prennent du temps fonctionnent sur le processeur. La conversion de ces opérateurs CPU en NPU peut grandement améliorer l'impact des opérations à forte durée. La plupart des problèmes d'optimisation des performances des utilisateurs seront résolus après la conversion des opérateurs CPU en NPU. Par conséquent, nous devrions accorder une attention particulière à la situation de longue durée des opérateurs CPU.

<!-- source: EN PDF p139; unit 1501 -->

![Figure 8-4 Analyse des performances de l'opérateur du processeur](/docs/rockchip-rknn-sdk-user-guide/assets/en-p139-figure-02.webp)

| Optype | Numéro d'appel | CPUTime(us) | GPUTime(us) | NPUTime(us) | Temps total(us) | Taux de temps(%) |
| --- | --- | --- | --- | --- | --- | --- |
| ConvRelu | 125 | 0 | 0 | 54613 | 54613 | 42\.09% |
| ConvExSwish | 35 | 0 | 0 | 20047 | 20047 | 15\.45% |
| RéduireMax | 7 | 16104 | 0 | 0 | 16104 | 12\.41% |
| ArgMax | 7 | 14833 | 0 | 0 | 14833 | 11\.43% |
| Concat | 36 | 0 | 0 | 10464 | 10464 | 8\.06% |
| Conv. | 25 | 0 | 0 | 3685 | 3685 | 2\.84% |
| exSoftmax13 | 1 | 0 | 0 | 1916 | 1916 | 1\.48% |
| Redimensionner | 11 | 0 | 0 | 1893 | 1893 | 1\.46% |
| Sigmoïde | 12 | 0 | 0 | 1595 | 1595 | 1\.23% |
| Remodeler | 14 | 388 | 0 | 699 | 1087 | 0\.84% |
| Mousse | 7 | 0 | 0 | 1065 | 1065 | 0\.82% |
| Ajouter | 7 | 0 | 0 | 1046 | 1046 | 0\.81% |
| MaxPool | 9 | 0 | 0 | 784 | 784 | 0\.60% |
| Opérateur de sortie | 32 | 569 | 0 | 0 | 569 | 0\.44% |
| ConvSigmoïde | 1 | 0 | 0 | 40 | 40 | 0\.03% |
| Opérateur d'entrée | 1 | 9 | 0 | 0 | 9 | 0\.01% |

<!-- source: EN PDF p139; unit 1502 -->

Figure 8-4 Analyse des performances de l'opérateur du processeur

<!-- source: EN PDF p139; unit 1503 -->

D'une manière générale, les raisons pour lesquelles les opérateurs fonctionnent sur des non-PPU sont les suivantes:

<!-- source: EN PDF p139; unit 1504 -->

La taille de l'opérateur dépasse la limite (voir la limite de taille de l'opérateur dans le document OpList)

<!-- source: EN PDF p139; unit 1505 -->

L'opérateur ne supporte pas encore l'opération sur NPU (vérifiez si OpList supporte cet opérateur, vous pouvez soumettre un problème sur le projet Github)

<!-- source: EN PDF p139; unit 1506 -->

Les limitations matérielles du NPU ne peuvent pas le supporter (l'algorithme peut-il être équivalent à d'autres implémentations prises en charge par d'autres NPU)

<!-- source: EN PDF p140; unit 1507 -->

#### 8\.2.4 Analyse des goulets d'étranglement de performance des opérateurs de centrales nucléaires {#824-analysis-of-npu-operator-performance-bottlenecks}

<!-- source: EN PDF p140; unit 1508 -->

Lors de l'analyse du problème de longue durée de l'opérateur NPU, vous pouvez juger si le goulot théorique de l'opérateur est un goulot de bande passante ou un goulot de puissance de calcul basé sur les trois colonnes de cycles DDR/NPU/cycles totaux. Cycles DDR se réfère au nombre de cycles requis par l'opérateur pour lire et écrire. Il a été converti en nombre de cycles requis à la fréquence NPU, de sorte qu'il peut être directement comparé avec le cycle NPU.

<!-- source: EN PDF p140; unit 1509 -->

Comme indiqué ci-dessous :

<!-- source: EN PDF p140; unit 1510 -->

![Figure 8-5 Analyse des performances de l'opérateur du PPU](/docs/rockchip-rknn-sdk-user-guide/assets/en-p140-figure-01.webp)

| ID | Optype | Type de données | Objectif | Forme d'entrée | Forme de sortie | Cycles de DDR | Cycles NPU | Total des cycles | Heure(s) | MacUsage(% [clippé] | Numéro de la tâche | Taille du regcmd | RW [clippé] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | EntréeOpérat [éclippée] | UINT8 | CPU | \ | (1,3,300,300) | 0 | 0 | 0 | 12 | \ | 0 | 0 | [Glissé] |
| 1 | Conv. | UINT8 | NPU | (1,3,300,300) | (1,3,300,300) | 261543 | 1582 | 261543 | 585 | 0\.3 | 0 | 0 | 1 [clip] |
| 2 | Séparer | INT8 | CPU | (1,3,300,300) | (1 300 300 300),(1 [éclaboussures] | 0 | 0 | 0 | 6677 | \ | 0 | 0 | [Glissé] |
| 3 | Conv. | INT8 | NPU | (1,1,300,300) | (1,8,150,150) | 275553 | 17226 | 275553 | 1556 | 1\.23 | 0 | 0 | 1 [clip] |
| 4 | Conv. | INT8 | NPU | (1,1,300,300) | (1,8,150,150) | 275553 | 17226 | 275553 | 1505 | 1\.27 | 0 | 0 | 1 [clip] |
| 5 | Conv. | INT8 | NPU | (1,1,300,300) | (1,8,150,150) | 275553 | 17226 | 275553 | 1573 | 1\.22 | 0 | 0 | 1 [clip] |
| 6 | Concat | INT8 | CPU | (1,8 150 150) [éclusé] | (1,24,150,150) | 0 | 0 | 0 | 4684 | \ | 0 | 0 | 1 [clip] |
| 7 | Conv. | INT8 | NPU | (1,24,150,150) | (1,64,150,150) | 329723 | 67500 | 329723 | 684 | 10\.96 | 0 | 0 | 2 [clips] |
| 8 | Couper | INT8 | NPU | (1,64,150,150) | (1,64,150,150) | 438387 | 0 | 438387 | 729 | \ | 0 | 0 | 2 [clips] |
| 9 | MaxPool | INT8 | NPU | (1,64,150,150) | (1,64,75,75) | 275490 | 0 | 275490 | 725 | \ | 0 | 0 | 1 [clip] |
| 10 | Conv. | INT8 | NPU | (1,64,75,75) | (1,64,75,75) | 110676 | 45000 | 110676 | 281 | 17\.79 | 0 | 0 | [Glissé] |
| 11 | Couper | INT8 | NPU | (1,64,75,75) | (1,64,75,75) | 109676 | 0 | 109676 | 275 | \ | 0 | 0 | [Glissé] |
| 12 | Conv. | INT8 | NPU | (1,64,75,75) | (1,192,75,75) | 253595 | 1215000 | 1215000 | 1456 | 92\.72 | 0 | 0 | 1 [clip] |
| 13 | Couper | INT8 | NPU | (1,192,75,75) | (1,192,75,75) | 328817 | 0 | 328817 | 599 | \ | 0 | 0 | 2 [clips] |
| 14 | MaxPool | INT8 | NPU | (1,192,75,75) | (1,192,38,38) | 206599 | 0 | 206599 | 535 | \ | 0 | 0 | 1 [clip] |
| 15 | MoyennePiscine [éclaboussée] | INT8 | CPU | (1,192,38,38) | (1,192,38,38) | 0 | 0 | 0 | 16159 | \ | 0 | 0 | [Glissé] |
| 16 | Conv. | INT8 | NPU | (1,192,38,38) | (1,32,38,38) | 50564 | 17328 | 50564 | 192 | 10\.03 | 0 | 0 | [Glissé] |
| 17 | Couper | INT8 | NPU | (1,32,38,38) | (1,32,38,38) | 14169 | 0 | 14169 | 121 | \ | 0 | 0 | [Glissé] |
| 18 | Conv. | INT8 | NPU | (1,192,38,38) | (1,64,38,38) | 58609 | 34656 | 58609 | 139 | 19\.95 | 0 | 0 | [Glissé] |
| 19 | Couper | INT8 | NPU | (1,64,38,38) | (1,64,38,38) | 28233 | 0 | 28233 | 132 | \ | 0 | 0 | [Glissé] |
| 20 | Conv. | INT8 | NPU | (1,64,38,38) | (1,96,38,38) | 43855 | 155952 | 155952 | 304 | 57 | 0 | 0 | [Glissé] |
| 21 | Couper | INT8 | NPU | (1,96,38,38) | (1,96,38,38) | 42297 | 0 | 42297 | 152 | \ | 0 | 0 | [Glissé] |
| 22 | Conv. | INT8 | NPU | (1,96,38,38) | (1,96,38,38) | 55095 | 233928 | 233928 | 399 | 65\.14 | 0 | 0 | [Glissé] |
| 23 | Couper | INT8 | NPU | (1,96,38,38) | (1,96,38,38) | 42297 | 0 | 42297 | 153 | \ | 0 | 0 | [Glissé] |
| 24 | Conv. | INT8 | NPU | (1,192,38,38) | (1,64,38,38) | 58609 | 34656 | 58609 | 144 | 26\.74 | 0 | 0 | [Glissé] |

<!-- source: EN PDF p140; unit 1511 -->

Figure 8-5 Analyse des performances de l'opérateur du PPU

<!-- source: EN PDF p140; unit 1512 -->

Pour la troisième couche, les cycles de DDR sont beaucoup plus grands que les cycles NPU, cela signifie que le nombre de cycles consommés par cette couche pour lire et écrire des données est beaucoup plus grand que le nombre de cycles nécessaires pour fonctionner, donc le goulot d'étranglement Conv vient de bande passante.

<!-- source: EN PDF p140; unit 1513 -->

Pour la douzième couche, les cycles de DDR sont beaucoup plus petits que les cycles NPU, cela signifie que le nombre de cycles requis pour lire et écrire les données dans cette couche est beaucoup moins que le nombre de cycles nécessaires pour fonctionner, donc le goulot d'étranglement Conv vient du calcul.

<!-- source: EN PDF p140; unit 1514 -->

Actuellement, la colonne Cycles NPU affiche uniquement les Cycles requis par Conv, et d'autres types d'opérateurs seront ajoutés plus tard.

<!-- source: EN PDF p140; unit 1515 -->

### 8\.3 Accélération quantitative {#83-quantitative-acceleration}

<!-- source: EN PDF p140; unit 1516 -->

La quantification peut réduire considérablement le montant de calcul du modèle et économiser la consommation de bande passante. Par contre, la puissance de calcul INT8 du NPU est beaucoup plus grande que celle du FP16, de sorte que la quantification peut améliorer considérablement la vitesse de fonctionnement du modèle. Nous recommandons d'utiliser le déploiement de modèles quantitatifs. Pour plus de détails sur la façon d'utiliser la quantification du modèle, voir Introduction à la quantification.

<!-- source: EN PDF p140; unit 1517 -->

### 8\.4 Optimisation des graphiques {#84-graph-optimization}

<!-- source: EN PDF p140; unit 1518 -->

L'optimisation graphique du modèle est la façon la plus facile de coordonner et d'optimiser le modèle dans une perspective globale. Après avoir analysé les opérateurs ou les sous-graphes qui prennent une forte proportion de temps, nous pouvons transformer le graphique de plusieurs façons différentes pour atteindre l'optimisation. L'optimisation des graphiques vise principalement à sauver les opérateurs redondants, à convertir les OP non NPU en NPU et à transformer les opérateurs à haute efficacité orientés vers le matériel. Ces objectifs peuvent parfois être contradictoires. Par exemple, pour convertir l'OP non NPU en NPU, il peut être nécessaire de recourir à quelques opérateurs supplémentaires. Cela peut sembler violer l'objectif de sauver les opérateurs redondants, mais l'amélioration globale de la performance de l'inférence est bénéfique.

<!-- source: EN PDF p141; unit 1519 -->

Dans la chaîne d'outils RKNN-Toolkit2, la pile logicielle effectue déjà une optimisation graphique dans une certaine mesure pendant le processus de conversion du modèle. Cependant, ce processus n'est pas omnipotent et parfait. Certains scénarios qui n'ont pas été examinés auront encore des opérations redondantes. Les utilisateurs peuvent effectuer une optimisation graphique préventive basée sur certaines des idées introduites dans cette section. Ce qui suit n'est qu'une introduction à chaque méthode d'optimisation. Il n'est pas obligatoire et doit être utilisé de manière flexible dans les scénarios réels.

<!-- source: EN PDF p141; unit 1520 -->

#### 8\.4.1 Convertir OP non NPU en OP NPU {#841-convert-non-npu-op-to-npu-op}

<!-- source: EN PDF p141; unit 1521 -->

Pour les opérations non NPU, vous pouvez effectuer des transformations de graphiques équivalentes et les remplacer par des opérateurs qui peuvent être supportés par NPU pour atteindre l'optimisation NPU.

<!-- source: EN PDF p141; unit 1522 -->

Par exemple, dans la figure ci-dessous, le modèle shufflenetv2\_0.5 est pris comme exemple et l'opération de shuffle de canal est changée en remplacement approximatif de convolution. La valeur de poids est 0/1, ce qui peut produire l'effet d'un réarrangement des données. Si les opérations de transposition et de remodelage ne peuvent pas être mises en œuvre sur le NPU, ces opérateurs peuvent être intégrés dans l'opérateur Conv pour obtenir un réarrangement des données.

<!-- source: EN PDF p141; unit 1523 -->

![Figure 8-6 Réarrangement de la convolution](/docs/rockchip-rknn-sdk-user-guide/assets/en-p141-figure-01.webp)

<!-- source: EN PDF p141; unit 1524 -->

Figure 8-6 Réarrangement de la convolution

<!-- source: EN PDF p141; unit 1525 -->

#### 8\.4.2 Utiliser le matériel Fuse pour concevoir l'optimisation du réseau ou du graphique {#842-use-hardware-fuse-feature-to-design-network-or-graph-optimization}

<!-- source: EN PDF p141; unit 1526 -->

Le NPU supporte la fusion de certains opérateurs, et le processus de fonctionnement de certains opérateurs peut être adapté de manière appropriée pour s'adapter aux règles de fusion du NPU.

<!-- source: EN PDF p141; unit 1527 -->

Bien que la pile logicielle RKNN ait un certain degré d'optimisation graphique, elle ne peut pas couvrir entièrement toutes les situations. Dans certains cas particuliers, il y a des structures graphiques qui peuvent être fusionnées théoriquement, mais ne peuvent pas être fusionnées dans l'optimisation graphique finale. Les utilisateurs peuvent ajuster manuellement l'algorithme pour résoudre le problème.

<!-- source: EN PDF p141; unit 1528 -->

Par exemple, dans la figure ci-dessous, sans modifier la justesse du calcul, en ajustant l'ordre des opérateurs Transpose et Clip, les opérations de fusion Conv et Clip sont effectuées, améliorant ainsi les performances.

<!-- source: EN PDF p142; unit 1529 -->

![Figure 8-7 Optimisation/fusion du graphique de l'opérateur](/docs/rockchip-rknn-sdk-user-guide/assets/en-p142-figure-01.webp)

<!-- source: EN PDF p142; unit 1530 -->

Figure 8-7 Optimisation/fusion du graphique de l'opérateur

<!-- source: EN PDF p142; unit 1531 -->

Les règles de fusion matérielle sont les suivantes:

<!-- source: EN PDF p142; unit 1532 -->

| Règles de fusion soutenues | Règles de fusion soutenues par des plans futurs |
| --- | --- |
| Conv+Relu | Activation+Add(Mul) |
| Conv+PRelu(LeakyRelu) | Ajouter(Mul)+Activation |
| Conv+Clip | Conv+Mul |
| Conv+Sigmoïde(Tanh/Elu/Silu...) | Conv+Activation+Mul |
| Conv+Ajouter | Conv.+Activation+Palcissement |
| Conv+Activation+Ajouter | Conv+Activation+Add(Mul)+Palcissement |

<!-- source: EN PDF p142; unit 1533 -->

#### 8\.4.3 Transformation des sous-graphes {#843-subgraph-transformation}

<!-- source: EN PDF p142; unit 1534 -->

Lors de l'analyse d'un certain sous-graphe, parfois l'algorithme ne considère pas l'impact de performance d'un déploiement spécifique pour être intuitif, et il est facile de produire une structure graphique complexe et redondante. Le sous-graphe dans un certain domaine peut être optimisé par équivalence algorithmique. Réduire les étapes de calcul de l'opérateur.

<!-- source: EN PDF p142; unit 1535 -->

Par exemple, la figure ci-dessous montre la transformation du graphique Yolov5-nano équivalent, qui intègre plusieurs numéros Slice complexes dans Conv pour former un nouveau Conv, ce qui simplifie grandement la structure du graphique.

<!-- source: EN PDF p142; unit 1536 -->

Source de la solution: https://github.com/ultralytics/yolov5/issues/4825

<!-- source: EN PDF p143; unit 1537 -->

![Figure 8-8 Transformation du graphique équivalent opérateur](/docs/rockchip-rknn-sdk-user-guide/assets/en-p143-figure-01.webp)

<!-- source: EN PDF p143; unit 1538 -->

Figure 8-8 Transformation du graphique équivalent opérateur

<!-- source: EN PDF p143; unit 1539 -->

#### 8\.4.4 "Combiner des termes similaires" et "Extraction de facteurs communs" {#844-combining-similar-terms-and-extracting-common-factors}

<!-- source: EN PDF p143; unit 1540 -->

Lorsque certains opérateurs sont exploités plusieurs fois en succession, ils peuvent simplement être fusionnés avec le même opérateur, comme Reformage, Transpose, Slice, certains Add/Mul/Sub/Div, etc.

<!-- source: EN PDF p143; unit 1541 -->

Par exemple, dans la figure ci-dessous, des opérateurs similaires peuvent être fusionnés en ajustant simplement l'ordre des chiffres.

<!-- source: EN PDF p143; unit 1542 -->

![Figure 8-9 Fusion de termes similaires par l'opérateur](/docs/rockchip-rknn-sdk-user-guide/assets/en-p143-figure-02.webp)

<!-- source: EN PDF p143; unit 1543 -->

Figure 8-9 Fusion de termes similaires par l'opérateur

<!-- source: EN PDF p143; unit 1544 -->

Certaines structures graphiques ont des parties communes où des opérations du même type peuvent être réordonnées pour les extraire en une seule opération.

<!-- source: EN PDF p143; unit 1545 -->

Par exemple, dans la figure ci-dessous, l'opérateur de remodelage peut être extrait séparément en ajustant l'ordre de l'opérateur pour effectuer une seule opération.

<!-- source: EN PDF p144; unit 1546 -->

![Figure 8-10 Fusion de l'opérateur de répétabilité](/docs/rockchip-rknn-sdk-user-guide/assets/en-p144-figure-01.webp)

<!-- source: EN PDF p144; unit 1547 -->

Figure 8-10 Fusion de l'opérateur de répétabilité

<!-- source: EN PDF p144; unit 1548 -->

### 8\.5 Optimisation du niveau de l'opérateur {#85-operator-level-optimization}

<!-- source: EN PDF p144; unit 1549 -->

L'optimisation du modèle au niveau de l'opérateur est une optimisation relativement ciblée, et la conception de transformation spécifique de certains opérateurs spécifiques peut encore améliorer les performances. L'optimisation des opérateurs est plus au sujet de la conception de taille d'opérateur ciblée et fonctionne avec les spécifications de taille les plus efficaces pour la mise en œuvre du matériel. Par exemple, certains opérateurs sont de taille et d'échelle semblables, et le temps de fonctionnement des opérations alignées et non alignées peut être très différent. La raison de la différence est que le matériel nécessitera des opérations redondantes supplémentaires pour assurer l'exactitude de certains opérateurs de taille non alignée. Par conséquent, la conception de taille de l'opérateur peut également avoir un impact important sur les performances du modèle. Les utilisateurs peuvent optimiser l'opérateur en fonction des idées suivantes:

<!-- source: EN PDF p144; unit 1550 -->

#### 8\.5.1 Conception de la taille du OP compatible avec le DDR (non obligatoire) {#851-ddr-friendly-op-size-design-not-mandatory}

<!-- source: EN PDF p144; unit 1551 -->

Sous certaines tailles d'alignement, en plus de l'efficacité supérieure du calcul NPU, il est également plus convivial pour la lecture et l'écriture de DDR. Dans les mêmes conditions de bande passante, la lecture et l'écriture plus conviviales amélioreront l'efficacité de la bande passante du DDR, ce qui permettra d'obtenir de meilleures performances. Voici quelques règles de taille qui sont plus conviviales pour la lecture et l'écriture de DDR. Ces règles ne sont pas obligatoires.

<!-- source: EN PDF p144; unit 1552 -->

Exigences relatives à l'alignement des voies

<!-- source: EN PDF p144; unit 1553 -->

Les prescriptions en matière d ' harmonisation sont indiquées dans le tableau ci-après.

<!-- source: EN PDF p144; unit 1554 -->

Tableau 8-1 RK3566/RK3568

<!-- source: EN PDF p144; unit 1555 -->

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 16 | 32 | 8 |
| Int16 | 16 | 8 | 16 | 4 |
| Flotte 16 | 16 | 8 | 16 | 4 |
| BFloat16 | 16 | 8 | 16 | 4 |

<!-- source: EN PDF p145; unit 1556 -->

Tableau 8-2 RK3588/RK3576/RV1126B

<!-- source: EN PDF p145; unit 1557 -->

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 32 | 64 | 16 |
| Int16 | 32 | 16 | 32 | 8 |
| Flotte 16 | 32 | 16 | 32 | 8 |
| BFloat16 | 32 | 16 | 32 | 8 |
| TFloat32 | 16 | 16 | 16 | 4 |

<!-- source: EN PDF p145; unit 1558 -->

Tableau 8-3 RV1106/RV1103

<!-- source: EN PDF p145; unit 1559 -->

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 16 | 32 | 16 |
| Int16 | 16 | 16 | 16 | 8 |

<!-- source: EN PDF p145; unit 1560 -->

Tableau 8-4 RK3562

<!-- source: EN PDF p145; unit 1561 -->

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 16 | 32 | 16 |
| Int16 | 32 | 8 | 16 | 8 |
| Flotte 16 | 32 | 8 | 16 | 8 |
| BFloat16 | 32 | 8 | 16 | 8 |
| TFloat32 | 16 | 8 | 8 | 4 |

<!-- source: EN PDF p145; unit 1562 -->

4 aligné lorsque la hauteur \* Largeur &gt; 1

<!-- source: EN PDF p145; unit 1563 -->

Les opérateurs de même taille ont plus de largeur et plus de hauteur, les rendant plus sympathiques pour la lecture et l'écriture de DDR. Comme indiqué ci-dessous : L'efficacité de convolution de l'image droite est plus élevée que celle de l'image gauche.

<!-- source: EN PDF p146; unit 1564 -->

![Figure 8-11 Convolution de la comparaison de la même taille](/docs/rockchip-rknn-sdk-user-guide/assets/en-p146-figure-01.webp)

<!-- source: EN PDF p146; unit 1565 -->

Figure 8-11 Convolution de la comparaison de la même taille

<!-- source: EN PDF p146; unit 1566 -->

#### 8\.5.2 Conception de l'opérateur à haute utilisation {#852-design-of-high-utilization-operator}

<!-- source: EN PDF p146; unit 1567 -->

Afin d'améliorer l'utilisation globale de la puissance de calcul dans la conception des modèles, il est généralement nécessaire d'éviter les opérateurs inefficaces et de sélectionner des modèles de taille d'opérateur qui sont faciles à obtenir une utilisation plus élevée. Dans les chapitres suivants, nous allons énumérer certains opérateurs inefficaces qui peuvent être évités autant que possible et discuter de la relation entre la taille de convolution et l'utilisation.

<!-- source: EN PDF p146; unit 1568 -->

Éviter les opérateurs inefficaces

<!-- source: EN PDF p146; unit 1569 -->

Essayez de réduire les trois types d'opérateurs suivants dans le modèle

<!-- source: EN PDF p146; unit 1570 -->

Tableau 8-5 Trois types d'opérateurs inefficaces

<!-- source: EN PDF p146; unit 1571 -->

| Transfert de données | Transformation de la taille | Fonction d'activation non-relu |
| --- | --- | --- |
| Transpose | Redimensionner | Sigmoïde |
| Remodeler | Tuile | Tanh |
| Séparer | Mise en commun | Plus doux |
| Concat | Pad | Swish dur |

<!-- source: EN PDF p146; unit 1572 -->

Relation entre la taille de la convolution et l'utilisation

<!-- source: EN PDF p146; unit 1573 -->

Comme la puissance et la bande passante du calcul influeront sur la performance de la convolution, l'utilisation de la MAC est souvent utilisée pour illustrer l'étendue de la puissance du calcul matériel lors de l'évaluation des performances.

<!-- source: EN PDF p146; unit 1574 -->

La relation entre la taille et l'utilisation de la convolution est discutée ici comme une aide de référence de performance pour les utilisateurs à concevoir des modèles. Voici une référence brute fondée sur des données empiriques :

<!-- source: EN PDF p146; unit 1575 -->

Notes sur les noms suivants: KH (hauteur du noyau), KW (largeur du noyau), KC (canal du noyau), type\_octets (largeur du poids du bits divisé par 8), Ksize (KW ou KH), Kstride (l'étrier dans la direction KW ou KH)

<!-- source: EN PDF p146; unit 1576 -->

Lorsque le canal d'entrée et de sortie convolutionnelle Tensor satisfait aux exigences d'alignement (voir l'alignement des données du tableau en 8.4.1), le taux d'utilisation est plus élevé.

<!-- source: EN PDF p146; unit 1577 -->

Lorsque le canal de l'entrée Tensor est &lt; 256, le taux d'utilisation est relativement élevé. Lorsque le canal est &gt; 512, le taux d'utilisation diminuera progressivement à mesure que le canal augmentera.

<!-- source: EN PDF p147; unit 1578 -->

En termes de poids, le taux d'utilisation est relativement élevé lorsque KH\* KW \* KC \* type\_octets &lt; 6K Bytes. L'utilisation va diminuer significativement quand elle dépasse une certaine taille.

<!-- source: EN PDF p147; unit 1579 -->

Plus le rapport Ksize/Kstride est élevé, plus le taux d'utilisation est élevé. Par exemple (Ksize=3, Kstride=1 est mieux que Ksize=2, Kstride=1)

<!-- source: EN PDF p147; unit 1580 -->

Le taux d'utilisation diminue lorsque la hauteur \* Largeur de la sortie Tensor &lt; 16.

<!-- source: EN PDF p147; unit 1581 -->

Plus la chaîne de la sortie Tensor est grande, plus le taux d'utilisation est élevé.

<!-- source: EN PDF p147; unit 1582 -->

La discussion ci-dessus ne porte que sur les facteurs qui influent sur l'utilisation en raison de la taille indépendante. L'utilisation réelle de la MAC, illustrée par la convolution dans le modèle de déploiement réel, est le résultat d'une combinaison de nombreux facteurs.

<!-- source: EN PDF p147; unit 1583 -->

#### 8\.5.3 Fusion sous-graphique {#853-subgraph-fusion}

<!-- source: EN PDF p147; unit 1584 -->

La pile logicielle RKNN correspondra à certaines relations graphiques en opérateurs personnalisés, comme le montre la figure ci-dessous. S'ils ne sont pas fusionnés en opérateurs correspondants, vous pouvez vérifier s'il n'y a pas de correspondance en raison de différentes relations de connexion.

<!-- source: EN PDF p147; unit 1585 -->

![Figure 8-12 Fusion du sous-graphe Glu](/docs/rockchip-rknn-sdk-user-guide/assets/en-p147-figure-01.webp)

<!-- source: EN PDF p147; unit 1586 -->

Figure 8-12 Fusion du sous-graphe Glu

<!-- source: EN PDF p148; unit 1587 -->

![Figure 8-13 Fusion des sous-graphes du tableau de bord](/docs/rockchip-rknn-sdk-user-guide/assets/en-p148-figure-01.webp)

<!-- source: EN PDF p148; unit 1588 -->

Figure 8-13 Fusion des sous-graphes du tableau de bord

<!-- source: EN PDF p148; unit 1589 -->

Les règles de fusion des sous-graphes supportées sont les suivantes:

<!-- source: EN PDF p148; unit 1590 -->

Séparer + Sigmoïde + Mul -&gt; GLU

<!-- source: EN PDF p148; unit 1591 -->

RéduireMean + Sub + Pow + RéduireMean + Ajouter + Pétrole + Div (+ Mul + Ajouter) -&gt; LayerNorm

<!-- source: EN PDF p148; unit 1592 -->

## 9 Optimisation de l'utilisation de la mémoire {#9-memory-usage-optimization}

<!-- source: EN PDF p148; unit 1593 -->

### 9\.1 Introduction aux méthodes de composition et d'analyse de la mémoire {#91-introduction-to-memory-composition-and-analysis-methods}

<!-- source: EN PDF p148; unit 1594 -->

#### 9\.1.1 Composition de la mémoire pendant l'exécution du modèle RKNN {#911-memory-composition-during-rknn-model-runtime}

<!-- source: EN PDF p148; unit 1595 -->

La mémoire d'exécution du modèle RKNN se compose principalement de quatre parties : poids et tenseurs internes, configurations de registre, tenseurs d'entrée et tenseurs de sortie. La mémoire d'exécution est généralement créée pendant rknn\_init.

<!-- source: EN PDF p148; unit 1596 -->

#### 9\.1.2 Méthode d'analyse de la mémoire du modèle {#912-model-memory-analysis-method}

<!-- source: EN PDF p148; unit 1597 -->

Après l'appel de l'interface rknn\_init(), lorsque l'utilisateur doit voir la mémoire attribuée par le modèle ou doit attribuer des poids au modèle à l'extérieur, appelez l'interface rknn\_query et passez dans RKNN\_QUERY\_MEM\_SIZE pour interroger les poids et la mémoire interne du modèle (hors entrée et sortie) , l'occupation de toutes les mémoires DMA et SRAM utilisées pour l'inférence du modèle (0 si SRAM n'est pas activé ou n'a pas cette fonction).

<!-- source: EN PDF p148; unit 1598 -->

Le code d'échantillonnage est le suivant:

<!-- source: EN PDF p148; unit 1599 -->

```text
 rknn_context ctx = 0;
 // Load RKNN Model
 int ret = rknn_init(&ctx, model_path, 0, NULL, NULL);
 if (ret < 0) {
  printf("rknn_init fail! ret=%d\n", ret);
  return -1;
 }

 // Get weight and internal mem size
 rknn_mem_size mem_size;
 ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
 if (ret != RKNN_SUCC) {
  printf("rknn_query fail! ret=%d\n", ret);
  return -1;
 }
 printf("total weight size: %d, total internal size: %d\n", mem_size.total_weight_size, mem_size.total_internal_size);
```

<!-- source: EN PDF p149; unit 1601 -->

### 9\.2 Comment utiliser la mémoire attribuée de l'extérieur {#92-how-to-use-externally-allocated-memory}

<!-- source: EN PDF p149; unit 1602 -->

#### 9\.2.1 Attribuer la mémoire d'entrée et de sortie à l'extérieur {#921-externally-allocate-input-and-output-memory}

<!-- source: EN PDF p149; unit 1603 -->

Selon ce qui est mentionné dans le processus de copie zéro de l'API C, si l'utilisateur utilise l'API à copie zéro, il peut attribuer la mémoire de manière externe à l'entrée et à la sortie du tenseur, puis la configurer pour l'utilisation par le NPU. Pour le processus spécifique, veuillez consulter le diagramme de flux dans le processus de copie zéro de l'API C. Notez que pour utiliser l'allocation de mémoire externe, vous ne pouvez utiliser l'API à copie zéro. Cette méthode est principalement applicable aux scénarios où les utilisateurs doivent attribuer manuellement la mémoire au NPU au lieu de laisser le NPU allouer la mémoire à travers l'interface rknn\_create\_mem().

<!-- source: EN PDF p149; unit 1604 -->

La mémoire externe peut être enregistrée en utilisant l'adresse physique et fd, et est principalement créée par les deux interfaces suivantes:

<!-- source: EN PDF p149; unit 1605 -->

rknn\_create\_mem\_from\_phys() : créez la structure rknn\_tensor\_mem à travers l'adresse physique.

<!-- source: EN PDF p149; unit 1606 -->

rknn\_create\_mem\_from\_fd() : créez la structure rknn\_tensor\_mem à travers la fd.

<!-- source: EN PDF p149; unit 1607 -->

Voici un exemple de création de mémoire en utilisant mpi mmz. Cet exemple utilise l'interface rknn\_create\_mem\_from\_phys() pour obtenir l'adresse physique de la mémoire externe et créer une structure rknn tensor mem avec des informations de mémoire physique.

<!-- source: EN PDF p149; unit 1608 -->

```text
......

// Create input tensor memory
rknn_tensor_mem* input_mems[1];
// default input type is int8 (normalize and quantize need compute in outside)
// if set uint8, will fuse normalize and quantize to npu
input_attrs[0].type = input_type;
// default fmt is NHWC, npu only support NHWC in zero copy mode
input_attrs[0].fmt = input_layout;

input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, input_attrs[0].size_with_stride);

......

// Create output tensor memory
rknn_tensor_mem* output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
  output_mems[i] = rknn_create_mem_from_phys(ctx, output_physs[i], output_virts[i], output_attrs[i].size);
}

// Set input tensor memory
ret = rknn_set_io_mem(ctx, input_mems[0], &input_attrs[0]);
if (ret < 0) {
  printf("rknn_set_io_mem fail! ret=%d\n", ret);
  return -1;
}

// Set output tensor memory
for (uint32_t i = 0; i < io_num.n_output; ++i) {
  // set output memory and attribute
  ret = rknn_set_io_mem(ctx, output_mems[i], &output_attrs[i]);
  if (ret < 0) {
    printf("rknn_set_io_mem fail! ret=%d\n", ret);
    return -1;
  }
}
```

<!-- source: EN PDF p150; unit 1610 -->

En plus de référencer l'adresse physique de la mémoire externe, la mémoire externe peut également être utilisée par fd. Le code d'échantillonnage est le suivant:

<!-- source: EN PDF p150; unit 1611 -->

```text
int mb_flags = RK_MMZ_ALLOC_TYPE_CMA | RK_MMZ_ALLOC_UNCACHEABLE;

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, mem_size.total_weight_size, mb_flags);
if (ret < 0) {
  printf("RK_MPI_MMZ_Alloc failed, ret: %d\n", ret);
  return ret;
}
void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
if (weight_virt == NULL) {
  printf("RK_MPI_MMZ_Handle2VirAddr failed!\n");
  return -1;
}
int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
if (weight_fd < 0) {
  printf("RK_MPI_MMZ_Handle2Fd failed!\n");
  return -1;
}
weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);
```

<!-- source: EN PDF p150; unit 1612 -->

#### 9\.2.2 Mémoire de modèle attribuée à l'extérieur {#922-externally-allocated-model-memory}

<!-- source: EN PDF p150; unit 1613 -->

Dans Introduction aux méthodes de composition et d'analyse de la mémoire, on a mentionné que l'occupation de la mémoire du modèle est divisée en deux parties, une partie est la mémoire interne et l'autre partie est la mémoire de poids. Si l'application doit utiliser la mémoire du modèle attribuée de l'extérieur, elle peut définir le poids du modèle et la mémoire utilisée par l'intérieur à travers l'interface rknn\_set\_weight\_mem(), rknn\_set\_internal\_mem(). Le code d'échantillonnage est le suivant:

<!-- source: EN PDF p150; unit 1614 -->

```text
// Load RKNN Model
ret = rknn_init(&ctx, model_virt, model_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
TIME_END(rknn_init);
if (ret < 0) {
  printf("rknn_init fail! ret=%d\n", ret);
  return -1;
}

//query and inset input / output tensor
......

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, SIZE_ALIGN_128(mem_size.total_weight_size), mb_flags);
void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);

weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);

ret = rknn_set_weight_mem(ctx, weight_mem);
if (ret < 0) {
  printf("rknn_set_weight_mem fail! ret=%d\n", ret);
  return -1;
}
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);

// Allocate internal memory in outside
MB_BLK internal_mb;
rknn_tensor_mem* internal_mem;
ret = RK_MPI_MMZ_Alloc(&internal_mb, SIZE_ALIGN_128(mem_size.total_internal_size), mb_flags);
void* internal_virt = RK_MPI_MMZ_Handle2VirAddr(internal_mb);
int internal_fd = RK_MPI_MMZ_Handle2Fd(internal_mb);

internal_mem = rknn_create_mem_from_fd(ctx, internal_fd, internal_virt, mem_size.total_internal_size, 0);
ret = rknn_set_internal_mem(ctx, internal_mem);
if (ret < 0) {
  printf("rknn_set_internal_mem fail! ret=%d\n", ret);
  return -1;
}
printf("internal mb info: virt = %p, fd = %d, size: %d\n", internal_virt, internal_fd, mem_size.total_internal_size);
```

<!-- source: EN PDF p151; unit 1616 -->

### 9\.3 Réutilisation de la mémoire interne {#93-internal-memory-reuse}

<!-- source: EN PDF p151; unit 1617 -->

L'API RKNN fournit un mécanisme pour la gestion externe de la mémoire NPU. Par le paramètre RKNN\_FLAG\_MEM\_ALLOC\_OUTSIDE, les utilisateurs peuvent spécifier que la mémoire de la fonctionnalité au milieu du modèle est attribuée de manière externe. Les scénarios d'application typiques de cette fonction sont les suivants:

<!-- source: EN PDF p151; unit 1618 -->

Pendant le déploiement, toute la mémoire NPU est attribuée par l'utilisateur, ce qui facilite l'arrangement global de la mémoire système entière.

<!-- source: EN PDF p151; unit 1619 -->

Il est utilisé dans plusieurs scénarios de fonctionnement série de modèles, et la mémoire de caractéristiques intermédiaires est réutilisée dans différents contextes, en particulier pour les appareils tels que RV1103/RV1106 où la mémoire est extrêmement serrée.

<!-- source: EN PDF p151; unit 1620 -->

Par exemple, il y a deux modèles dans la figure ci-dessous. L'occupation de la tension interne du modèle 1 est plus grande que le modèle 2. Si les modèles 1 et 2 sont exécutés successivement, l'application ne peut attribuer une mémoire qu'à l'adresse 0x00000000~0x000c4000 pour les modèles 1 et 2. Après l'inférence du modèle 1, cette mémoire peut être utilisée par le modèle 2 pour lire et écrire des données de tension interne, sauvant ainsi la mémoire.

<!-- source: EN PDF p152; unit 1621 -->

![Figure 9-1 Exemple de deux modèles de tension interne partageant le même espace d'adresse mémoire](/docs/rockchip-rknn-sdk-user-guide/assets/en-p152-figure-01.webp)

<!-- source: EN PDF p152; unit 1622 -->

Figure 9-1 Exemple de deux modèles de tension interne partageant le même espace d'adresse mémoire

<!-- source: EN PDF p152; unit 1623 -->

Supposons que le chemin du modèle 1 est "model\_path\_a" et le chemin du modèle 2 est "model\_path\_b". Le code de l'échantillon est le suivant:

<!-- source: EN PDF p152; unit 1624 -->

```text
rknn_init(&ctx_a, model_path_a, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_a, RKNN_QUERY_MEM_SIZE, &mem_size_a, sizeof(mem_size_a));

rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_b, RKNN_QUERY_MEM_SIZE, &mem_size_b, sizeof(mem_size_b));

// Get the largest internal size of the two models
max_internal_size = MAX(mem_size_a.total_internal_size, mem_size_b.total_internal_size);
internal_mem_max = rknn_create_mem(ctx_a, max_internal_size);
// Set a model internal memory
internal_mem_a = rknn_create_mem_from_fd(ctx_a, internal_mem_max->fd,
internal_mem_max->virt_addr, mem_size_a.total_internal_size, 0);
rknn_set_internal_mem(ctx_a, internal_mem_a);
// Set b model internal memory
internal_mem_b = rknn_create_mem_from_fd(ctx_b, internal_mem_max->fd,
internal_mem_max->virt_addr, mem_size_b.total_internal_size, 0);
rknn_set_internal_mem(ctx_b, internal_mem_b);
```

<!-- source: EN PDF p153; unit 1625 -->

### 9\.4 Réutilisation multifils RKNN Contexte {#94-multi-threaded-reuse-rknn-context}

<!-- source: EN PDF p153; unit 1626 -->

Dans un scénario multi-threaded, un modèle peut être exécuté par plusieurs threads en même temps. Si chaque thread initialise un contexte séparément, la consommation de mémoire sera très importante. Par conséquent, l'application peut envisager de partager un contexte pour éviter une allocation de mémoire répétée du contexte RKNN et réduire l'utilisation de la mémoire d'exécution.

<!-- source: EN PDF p153; unit 1627 -->

L'API RKNN fournit une interface pour réutiliser les contextes. L'interface est définie comme suit:

<!-- source: EN PDF p153; unit 1628 -->

```text
int rknn_dup_context(rknn_context* context_in,rknn_context* context_out)
```

<!-- source: EN PDF p153; unit 1629 -->

Le contexte\_in est le contexte initialisé, et le contexte\_out est le contexte qui réutilise le contexte\_in.

<!-- source: EN PDF p153; unit 1630 -->

Comme le montre la figure ci-dessous, la structure des deux contextes est la même, de sorte que les contextes peuvent être réutilisés.

<!-- source: EN PDF p153; unit 1631 -->

![Figure 9-2 Exemple de deux contextes identiques de réutilisation des modèles](/docs/rockchip-rknn-sdk-user-guide/assets/en-p153-figure-01.webp)

<!-- source: EN PDF p153; unit 1632 -->

Figure 9-2 Exemple de deux contextes identiques de réutilisation des modèles

<!-- source: EN PDF p153; unit 1633 -->

### 9\.5 Les modèles à résolution multiple partagent les mêmes poids {#95-multiple-resolution-models-share-the-same-weights}

<!-- source: EN PDF p153; unit 1634 -->

Lorsque plusieurs modèles avec différentes résolutions ont le même poids, ils peuvent partager le même poids pour réduire l'utilisation de la mémoire. Lorsque la version de RKNPU SDK est égale ou inférieure à 1.5.0, cette fonction peut réaliser un changement dynamique entre différents modèles de résolution avec une petite empreinte mémoire. Après la version 1.5.0, cette fonction est remplacée par la fonction de forme dynamique.

<!-- source: EN PDF p153; unit 1635 -->

Comme le montre la figure ci-dessous, les poids des modèles A et B sont exactement les mêmes.

<!-- source: EN PDF p154; unit 1636 -->

![Figure 9-3 Exemple de deux modèles avec des résolutions différentes partageant des poids](/docs/rockchip-rknn-sdk-user-guide/assets/en-p154-figure-01.webp)

<!-- source: EN PDF p154; unit 1637 -->

Figure 9-3 Exemple de deux modèles avec des résolutions différentes partageant des poids

<!-- source: EN PDF p154; unit 1638 -->

L'application peut suivre les étapes suivantes pour obtenir des modèles multi-résolutions partageant les mêmes poids :

<!-- source: EN PDF p154; unit 1639 -->

1\. Lors de la conversion du modèle RKNN, l'un des modèles est défini comme le modèle maître, l'interface rknn.config définit le paramètre remove\_weight=False, et l'autre modèle est défini comme le modèle esclave, et le paramètre remove\_weight=True est défini. Le modèle maître RKNN contient des poids, et le modèle esclave RKNN ne contient pas de poids de classe convolutionnel.

<!-- source: EN PDF p154; unit 1640 -->

2\. Lors du déploiement, initialisez d'abord le modèle maître RKNN, puis initialisez le modèle esclave RKNN. Lors de l'initialisation du modèle d'esclave, utilisez le drapeau RKNN\_FLAG\_SHARE\_WEIGHT\_MEM et ajoutez le paramètre rknn\_init\_extend. Cette valeur de paramètre est le contexte du modèle maître. Supposons que le chemin principal du modèle est "model\_A" et que le chemin du modèle esclave est "model\_B". Le code de l'échantillon est le suivant:

<!-- source: EN PDF p154; unit 1641 -->

```text
rknn_context context_A;
rknn_context context_B;
ret = rknn_init(&context_A,model_A,0,0,NULL);
...
rknn_init_extend extend;
extend.ctx = context_A;
ret = rknn_init(&context_B,model_B,0,RKNN_FLAG_SHARE_WEIGHT_MEM,&extend);
```

<!-- source: EN PDF p155; unit 1642 -->

## 10 Coups de feu perturbateurs {#10-trouble-shooting}

<!-- source: EN PDF p155; unit 1643 -->

### 10\.1 Problème d'environnement SDK NPU {#101-npu-sdk-environment-problem}

<!-- source: EN PDF p155; unit 1644 -->

Compatibilité de la version

<!-- source: EN PDF p155; unit 1645 -->

pilote noyau NPU &amp; Durée d'exécution

<!-- source: EN PDF p155; unit 1646 -->

Il est recommandé de mettre à niveau le pilote du noyau NPU vers la version 0.9.2 ou ultérieure. Lors de la rencontre de problèmes, essayez de résoudre le problème en mettant à jour la dernière version du pilote du noyau NPU.

<!-- source: EN PDF p155; unit 1647 -->

Modèle RKNN(déterminé par RKNN-Toolkit2) &amp; Durée d'exécution:

<!-- source: EN PDF p155; unit 1648 -->

Tableau 10-1 Correspondance entre le modèle RKNN et la version Runtime

<!-- source: EN PDF p155; unit 1649 -->

| Version modèle RKNN | Version d'exécution |
| --- | --- |
| 1\.2.0 | &gt;=1.2.0 et &lt;=1.5.0 |
| 1\.3.0 | &gt;=1,3 et &lt;=1,0 |
| 1\.4.0 | &gt;=1,4.0 et &lt;=1,0.5.0 |
| 1\.5.0 | 1\.5.0 |
| 1\.5.2 | &gt;=1.5.2 |
| 1\.6.0 | &gt;=1.5.2 |
| 2\.0.0 | &gt;=2.0.0 |
| 2\.1.0 | &gt;=2.1.0 |

<!-- source: EN PDF p155; unit 1650 -->

Comment mettre à jour le pilote du noyau NPU

<!-- source: EN PDF p155; unit 1651 -->

Il est recommandé de mettre à niveau le firmware complet pour mettre à niveau le pilote NPU. Le firmware correspondant doit être fourni par le fabricant de la carte.

<!-- source: EN PDF p155; unit 1652 -->

Utilisation de NPU dans Docker

<!-- source: EN PDF p155; unit 1653 -->

Carte des ressources NPU vers le chemin spécifique lors du démarrage du conteneur Docker. Les commandes de référence sont les suivantes:

<!-- source: EN PDF p155; unit 1654 -->

```text
docker run -t -i --privileged -v /dev/dri/renderD129:/dev/dri/renderD129 -v /proc/device-tree/compatible:/proc/device-tree/compatible -v /usr/lib/librknnrt.so:/usr/lib/librknnrt.so ai_application:v1.0.0 /bin/bash
```

<!-- source: EN PDF p155; unit 1655 -->

Explication du paramètre:

<!-- source: EN PDF p155; unit 1656 -->

/dev/dri/renderD129 est le nœud de périphérique NPU de RK3588. L'exécution repose sur ce noeud pour activer NPU.

<!-- source: EN PDF p155; unit 1657 -->

/proc/device-tree/compatible enregistre le modèle SOC. Des composants tels que RKNN-Toolkit Lite2 se basent sur ce fichier pour obtenir les informations actuelles de SOC.

<!-- source: EN PDF p155; unit 1658 -->

/usr/lib/librknnrt.so est le fichier Runtime. L'API C Lite2 et RKNPU2 C de RKNN-Toolkit se base sur ce fichier pour utiliser les ressources NPU.

<!-- source: EN PDF p155; unit 1659 -->

ai\_application:v1.0.0 signifie &lt;Docker nom d'image&gt;:&lt;version&gt;.

<!-- source: EN PDF p156; unit 1660 -->

### 10\.2 RKNN-Toolkit2 problème d'installation {#102-rknn-toolkit2-installation-issue}

<!-- source: EN PDF p156; unit 1661 -->

Des dépendances trop strictes empêchent l'installation de RKNN-Toolkit2

<!-- source: EN PDF p156; unit 1662 -->

Toutes les bibliothèques dépendantes ont été installées, mais les versions et les exigences de certaines bibliothèques ne correspondent pas, vous pouvez essayer d'ajouter le paramètre --no-deps après la commande d'installation pour annuler la vérification d'environnement lors de l'installation du paquet Python :

<!-- source: EN PDF p156; unit 1663 -->

```text
pip install rknn-toolkit2*.whl --no-deps
```

<!-- source: EN PDF p156; unit 1664 -->

Dépendance de PyTorch

<!-- source: EN PDF p156; unit 1665 -->

Les versions PyTorch recommandées sont les versions 1.6.0, 1.9.0, 1.10 ou 1.13.1.

<!-- source: EN PDF p156; unit 1666 -->

La fonction de chargement du modèle PyTorch dépend de la lib PyTorch. Les modèles de PyTorch sont divisés en modèles à point flottant et en modèles quantifiés (y compris les modèles quantisés QAT et PTQ).

<!-- source: EN PDF p156; unit 1667 -->

Pour les modèles exportés par PyTorch 1.6.0, il est recommandé de déclasser la version PyTorch sur laquelle dépend RKNN-Toolkit2 pour éviter les pannes de chargement du modèle.

<!-- source: EN PDF p156; unit 1668 -->

Pour les modèles quantifiés (QAT, PTQ), nous recommandons d'utiliser PyTorch 1.10~1.13.1 pour exporter le modèle et mettre à jour la version PyTorch dont dépend RKNN-Toolkit2 à 1.10~1.13.1.

<!-- source: EN PDF p156; unit 1669 -->

En résumé, la version PyTorch utilisée pour l'exportation des modèles est recommandée pour être aussi cohérente que possible avec la version PyTorch sur laquelle dépend RKNN-Toolkit2.

<!-- source: EN PDF p156; unit 1670 -->

TénessorFlow dépendance

<!-- source: EN PDF p156; unit 1671 -->

Les versions recommandées de TensorFlow sont la version 2.6.2, 2.8.0.

<!-- source: EN PDF p156; unit 1672 -->

La fonction de chargement du modèle TensorFlow de RKNN-Toolkit2 repose sur la lib TensorFlow. En raison de la compatibilité générale entre les versions TensorFlow, d'autres versions peuvent causer des erreurs de chargement du modèle RKNN-Toolkit2. Par conséquent, la version Tensorflow utilisée pour exporter les modèles est recommandée pour être aussi cohérente que possible avec la version Tensorflow dont dépend RKNN-Toolkit2.

<!-- source: EN PDF p156; unit 1673 -->

Les problèmes causés par la version TensorFlow sont généralement reflétés dans l'étape rknn.load\_tensorflow() et le message d'erreur pointera vers le chemin de lib TensorFlow dépendant.

<!-- source: EN PDF p156; unit 1674 -->

Règles de nommage du paquet d'installation RKNN-Toolkit2

<!-- source: EN PDF p156; unit 1675 -->

En prenant la version de sortie 1.5.2 comme exemple, les règles de nommage des roues RKNN-Toolkit2 sont les suivantes:

<!-- source: EN PDF p156; unit 1676 -->

```text
rknn_toolkit2-1.5.2+b642f30c-cp38-cp38-linux_x86_64.whl
```

<!-- source: EN PDF p156; unit 1677 -->

rknn\_toolkit2: nom de l'outil.

<!-- source: EN PDF p156; unit 1678 -->

1\.5.2: version.

<!-- source: EN PDF p156; unit 1679 -->

b642f30c: commit id.

<!-- source: EN PDF p156; unit 1680 -->

cp&lt;xx&gt;-cp&lt;xx&gt; : version Python applicable, par exemple cp38-cp38 signifie que la version Python applicable est 3.8.

<!-- source: EN PDF p156; unit 1681 -->

linux\_x86\_64: Type de système et architecture CPU.

<!-- source: EN PDF p156; unit 1682 -->

Soit un type de système mal adapté, soit une architecture CPU, soit une version Python causera la défaillance de l'installation RKNN-Toolkit2.

<!-- source: EN PDF p156; unit 1683 -->

RKNN-Toolkit2 ARM version Linux disponible?

<!-- source: EN PDF p157; unit 1684 -->

Pas de version Linux ARM. Si vous devez utiliser l'interface Python pour inférence sur ARM Linux, vous pouvez installer RKNN-Toolkit-lite2, qui supporte l'inférence en cours d'exécution avec Python sur ARM Linux. bfloat16 panne d'installation lib

<!-- source: EN PDF p157; unit 1685 -->

Une erreur s'est produite lors de l'installation de bfloat16 lib comme suit :

<!-- source: EN PDF p157; unit 1686 -->

![Figure 10-1 bfloat16 carnet de défaillance d'installation de bibliothèque dépendant](/docs/rockchip-rknn-sdk-user-guide/assets/en-p157-figure-01.webp)

La capture d'écran originale est coupée; seul le texte visible est transcrit. Les parties manquantes ne sont pas reconstruites.

```text
bfloat16.cc:2013:57: note: expected a type, got ‘bfloat16’
bfloat16.cc:2013:57: error: type/value mismatch at argument 2 in templa
e, class Functor> struct greenwaves::{anonymous}::UnaryUFunc’
bfloat16.cc:2013:57: note: expected a type, got ‘bfloat16’
bfloat16.cc:2015:67: error: ‘>>’ should be ‘> >’ within a nested templa
RegisterUFunc<BinaryUFunc<bfloat16, bfloat16, ufuncs::NextAfter>>(
                                                               ^
bfloat16.cc:2015:58: error: type/value mismatch at argument 1 in templa
e, class Functor> struct greenwaves::{anonymous}::BinaryUFunc’
RegisterUFunc<BinaryUFunc<bfloat16, bfloat16, ufuncs::NextAfter>>(
```

<!-- source: EN PDF p157; unit 1687 -->

Figure 10-1 bfloat16 carnet de défaillance d'installation de bibliothèque dépendant

<!-- source: EN PDF p157; unit 1688 -->

Changer la source pip en source Alibaba, ou mettre à jour RKNN-Toolkit2 à 1.5.0 et versions ultérieures (1.5.0 et versions ultérieures ont supprimé la dépendance à la bibliothèque bfloat16)

<!-- source: EN PDF p157; unit 1689 -->

### 10\.3 Description des paramètres de conversion du modèle {#103-model-conversion-parameters-description}

<!-- source: EN PDF p157; unit 1690 -->

Ce chapitre traite principalement des instructions d'utilisation des paramètres couramment utilisés au stade de la conversion du modèle.

<!-- source: EN PDF p157; unit 1691 -->

Paramètres déterminés par le modèle

<!-- source: EN PDF p157; unit 1692 -->

Lors de la conversion du modèle, les interfaces rknn.config() et rknn.build() affecteront les résultats de conversion du modèle. rknn.load\_onnx, rknn.load\_tensorflow() spécifie les nœuds d'entrée et de sortie, ce qui affectera les résultats de conversion du modèle. La taille des entrées spécifiée par rknn.load\_pytorch() et rknn.load\_tensorflow() affectera les résultats de conversion du modèle.

<!-- source: EN PDF p157; unit 1693 -->

Se référant aux étapes de base suivantes pour la conversion du modèle:

<!-- source: EN PDF p157; unit 1694 -->

1\. Préparer des données quantitatives et fournir le fichier dataset.txt.

<!-- source: EN PDF p157; unit 1695 -->

2\. Déterminez la plate-forme NPU, comme RK3566, RV1106, etc., et remplissez le paramètre cible\_platform dans l'interface rknn.config().

<!-- source: EN PDF p157; unit 1696 -->

3\. Lorsque l'entrée est une image à 3 canaux et que les données quantifiées sont en format image (comme jpg, png), vous devez confirmer si l'entrée du modèle est RGB ou BGR pour déterminer la valeur du paramètre quant\_img\_RGB2BGR dans l'interface rknn.config().

<!-- source: EN PDF p157; unit 1697 -->

4\. Confirmer les paramètres de normalisation lors de l'entraînement du modèle pour déterminer les valeurs des paramètres moyens\_values et std\_values dans l'interface rknn.config.

<!-- source: EN PDF p157; unit 1698 -->

5\. Confirmez la taille d'entrée du modèle et remplissez les paramètres correspondants de l'interface de chargement, comme le paramètre input\_size\_list dans l'interface rknn.load\_pytorch().

<!-- source: EN PDF p157; unit 1699 -->

6\. Confirmer que le modèle nécessite des bits quantifiés pour déterminer la valeur du paramètre quantized\_dtype dans l'interface rknn.config(). Cette étape peut être ignorée si le modèle n'a pas besoin d'être quantifié ou de charger un modèle déjà quantisé.

<!-- source: EN PDF p157; unit 1700 -->

7\. Confirmer l'algorithme de quantification utilisé dans la quantification du modèle pour déterminer la valeur du paramètre quantized\_algorithm dans l'interface rknn.config(). Cette étape peut être ignorée si le modèle n'a pas besoin d'être quantifié ou de charger un modèle déjà quantisé.

<!-- source: EN PDF p158; unit 1701 -->

8\. Confirmez si le modèle a besoin de quantification pour déterminer la valeur du paramètre do\_quantization dans l'interface rknn.build(). Lors de la quantification, le paramètre dataset dans l'interface rknn.build() est nécessaire pour spécifier les données de quantification. Compatibilité entre les plates-formes des modèles RKNN

<!-- source: EN PDF p158; unit 1702 -->

Pour les paramètres de la plate-forme définis par cible\_platform dans rknn.config(), la relation de compatibilité est la suivante:

<!-- source: EN PDF p158; unit 1703 -->

Le modèle RKNN de RK3566 peut être utilisé sur RK3568.

<!-- source: EN PDF p158; unit 1704 -->

Le modèle RKNN de RK3588 peut être utilisé sur RK3588s.

<!-- source: EN PDF p158; unit 1705 -->

Le modèle RKNN de RV1106 peut être utilisé sur RV1103.

<!-- source: EN PDF p158; unit 1706 -->

Format et exigences des données de quantification

<!-- source: EN PDF p158; unit 1707 -->

Il y a deux formats pour les données de quantification. L'un est l'image (jpg, png), RKNN-Toolkit2 appellera l'interface OpenCV à lire; l'autre est le format npy, RKNN-Toolkit2 appellera le numpy à lire.

<!-- source: EN PDF p158; unit 1708 -->

Pour les modèles avec une entrée d'image non RGB/BGR, il est recommandé d'utiliser le format npy de numpy pour fournir des données de quantification.

<!-- source: EN PDF p158; unit 1709 -->

Format de remplissage du fichier dataset.txt pour le modèle multi-entrées

<!-- source: EN PDF p158; unit 1710 -->

La quantification du modèle nécessite que le fichier dataset.txt spécifie le chemin des données de quantification. La règle est qu'une ligne sert d'ensemble d'entrées. Lorsque le modèle a plusieurs entrées, plusieurs entrées sont écrites sur la même ligne et séparées par des espaces.

<!-- source: EN PDF p158; unit 1711 -->

Par exemple, un modèle à entrée unique avec deux ensembles de données de quantification :

<!-- source: EN PDF p158; unit 1712 -->

```text
sampleA.npy
sampleB.npy
```

<!-- source: EN PDF p158; unit 1713 -->

Par exemple, un modèle à trois entrées avec deux séries de données de quantification :

<!-- source: EN PDF p158; unit 1714 -->

```text
sampleA_in0.npy sampleA_in1.npy sampleA_in2.npy
sampleB_in0.npy sampleB_in1.npy sampleB_in2.npy
```

<!-- source: EN PDF p158; unit 1715 -->

Confirmer le paramètre quant\_img\_RGB2BGR de rknn.config()

<!-- source: EN PDF p158; unit 1716 -->

Lorsque vous utilisez des images (jpg, png) comme données de quantification, le paramètre quant\_img\_RGB2BGR doit être pris en compte.

<!-- source: EN PDF p158; unit 1717 -->

Lorsque le modèle utilise des images RGB pour l'entraînement, définissez le paramètre quant\_img\_RGB2BGR comme étant Faux ou ignorez le réglage. Ensuite, utilisez les images RGB comme entrée pour l'interface d'inférence Python API et RKNPU2 CAPI.

<!-- source: EN PDF p158; unit 1718 -->

Lorsque le modèle utilise des images BGR pour la formation, définissez le paramètre quant\_img\_RGB2BGR comme True. Ensuite, utilisez les images BGR comme entrée pour l'API Python et l'interface d'inférence RKNPU2 CAPI. (quant\_img\_RGB2BGR n'affectera que les images de lecture à l'étape de la quantification).

<!-- source: EN PDF p158; unit 1719 -->

Si les données de quantification sont enregistrées sous forme npy, il est recommandé de ne pas utiliser le paramètre quant\_img\_RGB2BGR pour éviter toute confusion.

<!-- source: EN PDF p158; unit 1720 -->

Ordre de calcul de la moyenne, std et quant\_img\_RGB2BGR dans rknn.config()

<!-- source: EN PDF p158; unit 1721 -->

Le paramètre quant\_img\_RGB2BGR n'affecte que la lecture des images à l'étape de quantification. Il n'affecte plus les autres étapes.

<!-- source: EN PDF p158; unit 1722 -->

Par conséquent, pour l'interface d'inférence de l'API Python RKNN-Toolkit2 et de l'API C RKNPU2, les données d'entrée ont d'abord effectué la soustraction moyenne, suivie de la division std, puis ont été transmises au modèle RKNN.

<!-- source: EN PDF p159; unit 1723 -->

Définir les valeurs moyennes\_valoursandstd\_values dans l'inférence rknn.config() pour le modèle avec entrée non-3-canal ou multi-input.

<!-- source: EN PDF p159; unit 1724 -->

Les formats de configuration des valeurs moyennes et std\_ sont cohérents. Prenez les valeurs moyennes comme exemple.

<!-- source: EN PDF p159; unit 1725 -->

En supposant que l'entrée ait des canaux N, la valeur de moyennes\_valeurs est [[canal\_1, canal\_2, canal\_3, canal\_4, ..., canal\_n]].

<!-- source: EN PDF p159; unit 1726 -->

Lorsqu'il y a plusieurs entrées, la valeur de moyennes\_valeurs est [[canal\_1, canal\_2, canal\_3, canal\_4, ..., canal\_n], [canal\_1, canal\_2, canal\_3, canal\_4, ..., canal\_n]].

<!-- source: EN PDF p159; unit 1727 -->

Algorithme de quantification et sélection du nombre d'images quantifiées

<!-- source: EN PDF p159; unit 1728 -->

L'algorithme de quantification de RKNN-Toolkit2 (quantized\_algorithm of rknn.config()) fournit trois algorithmes pour la correction des paramètres de quantification, à savoir normal, mmse et kl\_diversence. La normale est utilisée par défaut.

<!-- source: EN PDF p159; unit 1729 -->

La normale est un algorithme de quantification de base.

<!-- source: EN PDF p159; unit 1730 -->

Le mmse va itérer les résultats de calcul de la couche intermédiaire et clipser les valeurs de poids dans une certaine plage pour obtenir une précision d'inférence plus élevée. L'utilisation de mmse peut ne pas certainement améliorer la précision de quantification, mais par rapport à la méthode normale, la quantisation occupera plus de mémoire et de temps.

<!-- source: EN PDF p159; unit 1731 -->

La diversification de kl\_ prendra plus de temps que la normale, mais beaucoup moins de temps que mmse. Dans certains scénarios (lorsque la distribution des fonctionnalités est inégale), de meilleurs résultats d'amélioration peuvent être obtenus.

<!-- source: EN PDF p159; unit 1732 -->

Il est recommandé d'utiliser la première normale. Si la précision de quantification n'est pas bonne, essayez d'utiliser mmse ou kl\_diversence.

<!-- source: EN PDF p159; unit 1733 -->

Pour les données normales ou kl\_diversence, 20-200 sont recommandés. Pour mmse, 20-50 sont recommandés.

<!-- source: EN PDF p159; unit 1734 -->

Différence entre les entrées et les sorties pendant l'inférence, par rapport aux modèles quantifiés et non quantifiés

<!-- source: EN PDF p159; unit 1735 -->

Lorsque vous appelez l'API générale RKNPU2 C (appelant l'API C sans utiliser pass\_through ou zéro\_copy), le type de données d'entrée (comme les données uint8 et les données flottantes) n'a rien à voir avec la quantification ou non du modèle. Les données de sortie peuvent être traitées automatiquement en format flot32, ou en conservant le format tel que défini par le modèle. Il y aura quelques différences lors de l'utilisation de l'interface d'inférence Python. La relation spécifique est la suivante :

<!-- source: EN PDF p159; unit 1736 -->

Tableau 10-2 Différences entre l'interface d'inférence Python et l'interface générale de l'API C

<!-- source: EN PDF p159; unit 1737 -->

| Après la quantification du modèle | Interface d'inférence de Python(rknn.inference()) | Interface d'inférence de l'API C(rknn.run()) (Non pass\_through="zero\_copy) |
| --- | --- | --- |
| Restrictions concernant le type d'entrée | Pas de restrictions. L'entrée de rknn.inference() est une liste de tableaux numpy avec un attribut de type de données. L'entrée sera automatiquement convertie en type de données requis par le modèle RKNN. | Pas de restrictions. Le paramètre rknn\_tensor\_type de rknn\_intrants peut spécifier RKNN\_TENSOR\_FLOAT32, RKNN\_TENSOR\_FLOAT16, RKNN\_TENSOR\_INT8, RKNN\_TENSOR\_UIN8, RKNN\_TENSOR\_INT16 selon l'entrée réelle. Après avoir spécifié, l'entrée sera automatiquement convertie en type de données requis par le modèle RKNN. |
| Le type de données de sortie a-t-il changé? | Pas changé. Que ce soit quantifié ou non, l'interface rknn.inference() de Python retourne toujours la sortie de type flotteur. Aucun autre type de données ne peut être spécifié. | Change. Pour l'API C RKNPU2, les sorties rknn attr peuvent être configurées want\_float=1 pour obtenir une sortie flottante. Après la quantification, want\_float=0 peut être configuré pour obtenir une sortie avec le type de données comme modèle défini. Par exemple, si quantifié en i8, les sorties de données int8. |
| Le format d'entrée a-t-il changé (NCHW, NHWC)? | Pas changé. Que le modèle soit quantifié ou non, le paramètre data\_format de l'interface rknn.inference() peut être configuré à nchw ou nhwc au besoin. | Change. Que le modèle soit quantifié ou non, le paramètre rknn\_tensor\_format de la structure des entrées rknn peut être réglé à NCHW ou NHWC au besoin. |

<!-- source: EN PDF p160; unit 1739 -->

Existe-t-il un mode précompilé en ligne

<!-- source: EN PDF p160; unit 1740 -->

RKNN-Toolkit2 ne prend en charge que l'exportation de modèles précompilés hors ligne et ne supporte pas l'exportation de modèles précompilés en ligne (qui est supporté par RKNN-Toolkit1), il n'y a donc pas de sélection de mode entre la précompilation hors ligne et la précompilation en ligne.

<!-- source: EN PDF p160; unit 1741 -->

Le modèle RKNN converti à partir de RKNN-Toolkit peut-il être utilisé sur la plate-forme RK3566

<!-- source: EN PDF p160; unit 1742 -->

Ça ne peut pas.

<!-- source: EN PDF p160; unit 1743 -->

Le modèle RKNN converti de la gamme d'outils RKNN est adapté aux plates-formes RK1806 / RK1808 / RK3399Pro / RV1109 / RV1126; la plate-forme RK3566 nécessite le modèle RKNN converti de la gamme d'outils RKNN2. Le modèle RKNN converti de la gamme d'outils RKNN2 est adapté aux plates-formes telles que RK2118/ RV1103B/ RV1103 / RV1106B / RV1106 / RV1126B / RK3562 / RK3566 / RK3568 / RK3576/ RK3588.

<!-- source: EN PDF p160; unit 1744 -->

Pour des instructions sur l'utilisation de la trousse d'outils RKNN, veuillez consulter le projet suivant:https://github.com/airockc hip/rknn-toolkit

<!-- source: EN PDF p160; unit 1745 -->

Pour obtenir des instructions sur l'utilisation de la trousse d'outils RKNN2, veuillez consulter le projet suivant:https://github.com/airock chip/rknn-toolkit2

<!-- source: EN PDF p160; unit 1746 -->

### 10\.4 Cadre d'apprentissage approfondi FAQ {#104-deep-learning-framework-faqs}

<!-- source: EN PDF p160; unit 1747 -->

#### 10\.4.1 Cadres d'apprentissage approfondi et versions correspondantes pris en charge par RKNN-Toolkit2 {#1041-deep-learning-frameworks-and-corresponding-versions-supported-by-rknn-toolkit2}

<!-- source: EN PDF p160; unit 1749 -->

Veuillez vous reporter au chapitre 3.1.

<!-- source: EN PDF p160; unit 1750 -->

#### 10\.4.2 Liste de soutien des PO pour chaque cadre {#1042-op-support-list-for-each-framework}

<!-- source: EN PDF p160; unit 1751 -->

RKNN-Toolkit2 a différents niveaux de support pour différents cadres. Pour plus d'informations, veuillez consulter le document RKNNToolkit2\_OP\_Support dans le lien suivant:

<!-- source: EN PDF p160; unit 1752 -->

https://github.com/airockchip/rknn-toolkit2/blob/master/doc/

<!-- source: EN PDF p161; unit 1753 -->

#### 10\.4.3 FAQ sur la conversion du modèle ONNX {#1043-faqs-about-onnx-model-conversion}

<!-- source: EN PDF p161; unit 1754 -->

"Message d'analyse d'erreur" apparaît lors du chargement du modèle

<!-- source: EN PDF p161; unit 1755 -->

Par exemple, la conversion du modèle examples/onnx/resnet50v2 échoue et l'invite est la suivante:

<!-- source: EN PDF p161; unit 1756 -->

```text
E load_onnx: Catch exception when loading onnx model: /rknn_resnet_demo/resnet50v2.onnx!

E lod_onnx: Traceback (most recent call last):

E load_onnx: File "rknn/api/rknn_base.py", line 1094, in rknn.api.rknn_base.RKNNBase.load_onnx

E load_onnx: File "/usr/local/lib/python3.6/dist-packages/onnx/__init__.py", line 115, in load_model

……

E load_onnx: google.protobuf.message.DecoderError: Error parsing message
```

<!-- source: EN PDF p161; unit 1757 -->

La raison peut être que le modèle resnet50v2.onnx est endommagé (si le modèle entier n'est pas téléchargé). Re- télécharger le modèle et s'assurer que sa valeur MD5 est correcte, comme:

<!-- source: EN PDF p161; unit 1758 -->

```text
22ed6e6a8fb9192f0980acca0c941414 resnet50v2.onnx
```

<!-- source: EN PDF p161; unit 1759 -->

La forme dynamique des entrées est-elle supportée?

<!-- source: EN PDF p161; unit 1760 -->

Par exemple, la dimension d'entrée de ONNX est [-1, 3, -1, -1], ce qui signifie que les dimensions du lot, de la hauteur et de la largeur ne sont pas fixées. RKNN-Toolkit2 avant la version 1.5.2 ne supporte pas la forme dynamique de l'entrée.

<!-- source: EN PDF p161; unit 1761 -->

Les versions 1.5.2 et suivantes prennent en charge les formes dynamiques d'entrée à travers le paramètre dynamic\_input de rknn.config(), voir le chapitre 5.4 pour plus de détails.

<!-- source: EN PDF p161; unit 1762 -->

Une erreur survient lors de la personnalisation du noeud de sortie

<!-- source: EN PDF p161; unit 1763 -->

Par exemple, en appelant rknn.load\_onnx() avec le paramètre de réglage des sorties et l'erreur se produit comme suit.

<!-- source: EN PDF p161; unit 1764 -->

```text
E load_onnx: the '378' in outputs=['378', '439', '500'] is invalied!
```

<!-- source: EN PDF p161; unit 1765 -->

Le log invite à ce que le noeud de sortie 378 soit invalide. Cela signifie que le paramètre de sortie doit être réglé sur le nom correct du noeud de sortie.

<!-- source: EN PDF p161; unit 1766 -->

#### 10\.4.4 FAQ sur la conversion du modèle Pytorch {#1044-faqs-about-pytorch-model-conversion}

<!-- source: EN PDF p161; unit 1767 -->

Une erreur se produit lors du chargement d'un modèle Pytorch : torch.\_C n'a pas l'attribut \_jit\_pass\_inline

<!-- source: EN PDF p161; unit 1768 -->

Le journal des erreurs est le suivant:

<!-- source: EN PDF p161; unit 1769 -->

```text
'torch._C' has no attribute '_jit_pass_inline'
```

<!-- source: EN PDF p161; unit 1770 -->

Veuillez mettre à niveau PyTorch vers la version 1.6.0 ou ultérieure.

<!-- source: EN PDF p161; unit 1771 -->

Format d'enregistrement des modèles Pytorch

<!-- source: EN PDF p161; unit 1772 -->

Actuellement, seuls les modèles exportés par torch.jit.trace() sont pris en charge. L'interface torch.save() ne sauve que le dictionnaire de paramètres de poids, qui manque d'informations sur la structure du réseau et ne peut normalement être importée et convertie en modèle RKNN.

<!-- source: EN PDF p161; unit 1773 -->

PytorchStreamReader a échoué pendant la conversion

<!-- source: EN PDF p162; unit 1774 -->

Le journal des erreurs est le suivant:

<!-- source: EN PDF p162; unit 1775 -->

```text
E Catch exception when loading pytorch model: ./mobilenet0.25_Final.pth!

E Traceback (most recent call last):

……

E cpp_module = torch._C.import_ir_module(cu, f, map_location, extra_files)

E RuntimeError: [enforce fail at inline container.cc:137]. PytorchStreamReader failed reading zip archive: faild
finding central directory frame #0 ……
```

<!-- source: EN PDF p162; unit 1776 -->

La raison en est que le modèle PyTorch ne possède pas d'information sur la structure du réseau.

<!-- source: EN PDF p162; unit 1777 -->

Habituellement, le fichier .pth ne contient que des poids mais pas des informations de structure de réseau. Pour exporter un modèle avec la structure réseau, initialisez la structure réseau correspondante et utilisez net.load\_state\_dict() pour charger le fichier .pth Weight. Ensuite, utilisez l'interface torch.jit.trace() pour solidifier la structure et le poids du réseau. Enfin, utilisez torch.jit.save() pour enregistrer le modèle tracé au format .pt, qui peut être utilisé pour l'interface rknn.load\_pytorch() pour le convertir en modèle RKNN. KeyError rencontré pendant la conversion

<!-- source: EN PDF p162; unit 1778 -->

Le journal des erreurs est le suivant:

<!-- source: EN PDF p162; unit 1779 -->

```text
E Traceback (most recent call last):

……

E KeyError: 'aten::softmax'
```

<!-- source: EN PDF p162; unit 1780 -->

Lorsqu'un message d'erreur sous la forme de KeyError: ‘aten::xxx=" apparaît, cela signifie que la version actuelle de l'opérateur ne la supporte pas. RKNN-Toolkit2 corrigera ces bogues à chaque mise à jour. Veuillez utiliser la dernière version de RKNN-Toolkit2 pour le résoudre.

<!-- source: EN PDF p162; unit 1781 -->

"Erreur syntaxique en entrée! Erreur LexToken(xxx)" rencontrée lors de la conversion

<!-- source: EN PDF p162; unit 1782 -->

Le journal des erreurs est le suivant:

<!-- source: EN PDF p162; unit 1783 -->

```text
WARNING: Token 'COMMENT' defined, but not used

WARNING: There is 1 unused token

!!!!! Illegal character '"'

Syntax error in input! LexToken(NAMED_IDENTIFIER, 'fc', 1, 27)

!!!!! Illegal character '"'
```

<!-- source: EN PDF p162; unit 1784 -->

Cette erreur est due à de nombreuses raisons. Dépannage dans l'ordre suivant :

<!-- source: EN PDF p162; unit 1785 -->

1)Le torch.nn.module n'est pas hérité pour créer le réseau. Veuillez hériter du type de classe torch.nn.module pour créer le réseau, puis utiliser torch.jit.trace() pour générer le fichier pt.

<!-- source: EN PDF p162; unit 1786 -->

2)Pour mettre à jour la version RKNN-Toolkit2 1.4.0 ou ultérieure, torch recommande les versions 1.6.0, 1.9.0, 1.10.0 ou 1.13.1.

<!-- source: EN PDF p163; unit 1787 -->

#### 10\.4.5 FAQ sur la conversion du modèle de flux de tension {#1045-faqs-about-tensorflow-model-conversion}

<!-- source: EN PDF p163; unit 1788 -->

Erreur de modèle Tensorflow1.x

<!-- source: EN PDF p163; unit 1789 -->

Chargement du modèle tensorflow1.x avec l'interface rknn.load\_tensorflow(), un message d'erreur apparaît :

<!-- source: EN PDF p163; unit 1790 -->

```text
E load_tensorflow: Catch exception when loading tensorflow model: ./yolov3_mobilenetv2.pb!

E load_tensorflow: Traceback (most recent call last):

……

E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects to be colocated with unknown node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'

E load_tensorflow: During handling of the above exception, another exception occurred:

E load_tensorflow: Traceback (most recent call last):

E load_tensorflow: File "rknn/api/rknn_base.py", line 990, in rknn.api.rknn_base.RKNNBase.load_tensorflow

……

E load_tensorflow: return func(*args, **kwargs)

E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
431, in import_graph_def

E load_tensorflow: raise ValueError(str(e))

E load_tensorflow: ValueError: Node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects
to be colocated with unknown node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'
```

<!-- source: EN PDF p163; unit 1791 -->

Suggestion :

<!-- source: EN PDF p163; unit 1792 -->

Si TensorFlow 1.x est actuellement installé, veuillez mettre à jour TensorFlow 2.x.

<!-- source: EN PDF p163; unit 1793 -->

Mettre à jour RKNN-Toolkit2/RKNPU2 vers la dernière version.

<!-- source: EN PDF p163; unit 1794 -->

Erreur de transformationGraph

<!-- source: EN PDF p163; unit 1795 -->

Le journal des erreurs est le suivant:

<!-- source: EN PDF p163; unit 1796 -->

```text
Traceback (most recent call last):

File "test.py", line 80, in <module>

input_size_list=[[1, 368, 368, 3]])

File "/usr/local/lib/python3.6/site-packages/rknn/api/rknn.py", line 68, in load_tensorflow

input_size_list=input_size_list, outputs=outputs)

File "rknn/api/rknn_base.py", line 940, in rknn.api.rknn_base.RKNNBase.load_tensorflow
File "/usr/local/lib/python3.6/dist-packages/tensorflow/tools/graph_transforms/__init__", line 51, in
TransformGraph.transforms_string, status)

File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/errors_impl.py". ;ome 548, in __exit__

C_api.TF_GetCode(self.status.status)

Tensorflow.python.framework.error_impl.InvalidArgumentError: Beta input to batch norm has bad shape: [24]
```

<!-- source: EN PDF p164; unit 1798 -->

Motif:

<!-- source: EN PDF p164; unit 1799 -->

1)RKNN-Toolkit2 appelle la fonction native de TransformGraph de TensorFlow pour l'optimisation du modèle, mais elle échoue.

<!-- source: EN PDF p164; unit 1800 -->

2)Une des raisons probables est que la version TensorFlow utilisée pour exporter le modèle n'est plus compatible avec la version actuellement installée.

<!-- source: EN PDF p164; unit 1801 -->

Suggestion :

<!-- source: EN PDF p164; unit 1802 -->

Utilisez la version 1.14.0 de TensorFlow pour exporter le modèle ou trouvez le même type de modèle dans d'autres cadres d'apprentissage profond.

<!-- source: EN PDF p164; unit 1803 -->

Lors du chargement du modèle pb avec la commande comme suit:

<!-- source: EN PDF p164; unit 1804 -->

```text
  rknn.load_tensorflow(tf_pb='./model.pb',

  inputs=["X","Y"],

  outputs=['generator/xs'],

  input_size_list=1, INPUT_SIZE, INPUT_SIZE, 3)
```

<!-- source: EN PDF p164; unit 1805 -->

L'erreur se produit :

<!-- source: EN PDF p164; unit 1806 -->

```text
  E load_tensorflow: Catch exception when loading tensorflow model: ./model.pb!

  E load_tensorflow: Traceback (most recent call last):

  E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
427, in import_graph_def

  E load_tensorflow: graph._c_graph, serialized, options) # pylint: disable=protected-access

  E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Shape must be rank 4 but is
rank 0 for 'generator/conv2d_3/Conv2D' (op: 'Conv2D') with input shapes: [], [7,7,3,32].
```

<!-- source: EN PDF p164; unit 1807 -->

La raison peut être que le modèle est un modèle multi-entrées et que l'entr\_size\_list de rknn.load\_tensorflow() n'est pas rempli conformément aux spécifications. Veuillez vous référer à l'utilisation suivante dans les exemples/fonctions/multi\_input\_test:

<!-- source: EN PDF p165; unit 1808 -->

```text
  rknn.load_tensorflow(tf_pb='./conv_128.pb',

  inputs=['input1', 'input2', 'input3', 'input4'],

  outputs=['output'],

  input_size_list=[[1, 128, 128, 3], [1, 128, 128, 3],

  [1, 128, 128, 3], [1, 128, 128, 1]])
```

<!-- source: EN PDF p165; unit 1809 -->

Dépannage lors du chargement des erreurs du modèle

<!-- source: EN PDF p165; unit 1810 -->

D'abord, confirmez si le cadre d'apprentissage profond original peut charger le modèle et l'invoquer correctement.

<!-- source: EN PDF p165; unit 1811 -->

Deuxièmement, veuillez mettre à jour RKNN-Toolkit2 vers la dernière version. Si le modèle a des couches (ou des OP) que RKNN- Toolkit2 ne supporte pas, le journal de débogage devrait l'inviter. Si nécessaire, appelez RKNN(verbose=True) pour activer plus de journaux de conversion.

<!-- source: EN PDF p165; unit 1812 -->

Si elle ne peut toujours pas être résolue, veuillez fournir la version RKNN-Toolkit2 et le journal d'erreur détaillé à l'équipe de développement du NPU Rockchip.

<!-- source: EN PDF p165; unit 1813 -->

### 10\.5 Questions relatives à la quantification du modèle {#105-model-quantification-issues}

<!-- source: EN PDF p165; unit 1814 -->

Effet de quantification sur la taille du modèle

<!-- source: EN PDF p165; unit 1815 -->

Il y a deux situations. Lorsque le modèle importé est un modèle quantisé, do\_quantization=False de l'interface rknn.build() utilisera les paramètres de quantification dans le modèle. Lorsque le modèle importé est un modèle à point flottant, do\_quantization=False n'effectuera pas d'opérations de quantification, mais convertira les poids de flotteur32 en flotteur16, sans perte de précision. Les deux cas réduisent la taille du modèle, ce qui réduit l'espace disponible pour le modèle entier.

<!-- source: EN PDF p165; unit 1816 -->

Lors de la quantification du modèle, l'image doit-elle être conforme à la taille de l'entrée du modèle?

<!-- source: EN PDF p165; unit 1817 -->

Inutile.

<!-- source: EN PDF p165; unit 1818 -->

RKNN-Toolkit2 redimensionnera automatiquement ces images. Cependant, l'opération de redimensionnement peut également modifier les informations d'image et avoir un certain impact sur la précision de quantification, il est donc préférable d'utiliser des images correspondant à la taille d'entrée.

<!-- source: EN PDF p165; unit 1819 -->

Si les données de correction sont en format non image, comme le format npy, elles doivent être compatibles avec la forme saisie par le modèle.

<!-- source: EN PDF p165; unit 1820 -->

Indique si les données de correction de quantification doivent être modifiées en fonction du paramètre rknn\_batch\_size

<!-- source: EN PDF p165; unit 1821 -->

Inutile.

<!-- source: EN PDF p165; unit 1822 -->

Le paramètre rknn\_batch\_size de rknn.build() ne modifiera que la dimension de lot du modèle RKNN finalement exporté (de 1 à rknn\_batch\_size), et n'affectera pas le processus de quantification. Par conséquent, les données de correction de quantification doivent être préparées comme un modèle non-batch.

<!-- source: EN PDF p165; unit 1823 -->

Pendant que le modèle de quantification, le programme de conversion est bloqué ou tué après une période de temps

<!-- source: EN PDF p165; unit 1824 -->

Pendant le processus de quantification du modèle, RKNN-Toolkit2 attribuera la mémoire système partitionnée, ce qui peut provoquer la mort ou le blocage du programme.

<!-- source: EN PDF p165; unit 1825 -->

Solution : Augmenter la mémoire de l'ordinateur ou augmenter la mémoire virtuelle ( partition d'épilation).

<!-- source: EN PDF p166; unit 1826 -->

### 10\.6 Problèmes de conversion des modèles {#106-model-conversion-issues}

<!-- source: EN PDF p166; unit 1827 -->

Bogues de conversion courantes

<!-- source: EN PDF p166; unit 1828 -->

Si vous rencontrez une erreur de conversion similaire à celle qui suit, elle est probablement due à un bug dans la version actuelle. Vous pouvez essayer de mettre à jour RKNN-Toolkit2 à la dernière version.

<!-- source: EN PDF p166; unit 1829 -->

erreur similaire à l'infer\_shapes

<!-- source: EN PDF p166; unit 1830 -->

```text
  (op_type:Mul, name:Where_2466_mul): Inferred elem type differs from existing elem type: (FLOAT) vs
(INT64)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1555, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 5409, in rknn.api.graph_optimizer.GraphOptimizer.run

  E build: File "rknn/api/graph_optimizer.py", line 5123, in
rknn.api.graph_optimizer.GraphOptimizer._fuse_ops

  E build: File "rknn/api/ir_graph.py", line 180, in rknn.api.ir_graph.IRGraph.rebuild

  E build: File "rknn/api/ir_graph.py", line 140, in rknn.api.ir_graph.IRGraph._clean_model

  E build: File "rknn/api/ir_graph.py", line 56, in rknn.api.ir_graph.IRGraph.infer_shapes

  E build: File "/home/anaconda3/envs/rk2/lib/python3.6/site-packages/onnx/shape_inference.py", line 35, in
infer_shapes

  E build: inferred_model_str = C.infer_shapes(model_str, check_type)

  E build: RuntimeError: Inferred elem type differs from existing elem type: (FLOAT) vs (INT64)
```

<!-- source: EN PDF p166; unit 1831 -->

ou:

<!-- source: EN PDF p166; unit 1832 -->

```text
  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1643, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 6256, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops

  E build: File "rknn/api/ir_graph.py", line 285, in rknn.api.ir_graph.IRGraph.rebuild

  E build: File "rknn/api/ir_graph.py", line 149, in rknn.api.ir_graph.IRGraph._clean_model

  E build: File "rknn/api/ir_graph.py", line 62, in rknn.api.ir_graph.IRGraph.infer_shapes

  E build: File "/usr/local/lib/python3.6/dist-packages/onnx/shape_inference.py", line 35, in infer_shapes

  E build: inferred_model_str = C.infer_shapes(model_str, check_type)
  E build: RuntimeError: Inferred shape and existing shape differ in rank: (0) vs (3)
```

<!-- source: EN PDF p167; unit 1834 -->

ou:

<!-- source: EN PDF p167; unit 1835 -->

```text
  (op_type:ReduceMax, name:ReduceMax_18): Interred shape and existing shape differ in rank: (3) vs (0)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  ……

  E build: RuntimeError: Interred shape and existing shape differ in rank: (3) vs (0)
```

<!-- source: EN PDF p167; unit 1836 -->

\_p\_fuse\_two\_mul erreur similaire

<!-- source: EN PDF p167; unit 1837 -->

```text
  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1643, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 6197, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops

  E build: File "rknn/api/graph_optimizer.py", line 204, in rknn.api.graph_optimizer._p_fuse_two_mul

  E build: ValueError: non-broadcastable output operand with shape () doesn't match the broadcast shape
(3,2)
```

<!-- source: EN PDF p167; unit 1838 -->

Erreur similaire de "défaut de segmentation"

<!-- source: EN PDF p167; unit 1839 -->

Comme l'erreur de conversion du modèle picodet :

<!-- source: EN PDF p167; unit 1840 -->

```text
 I _fold_constant remove nodes = ['Shape_0', 'Gather_4', 'Shape_1', 'Gather_6', 'Unsqueeze_0',
'Concat_8', 'Cast_3']

Segmentation fault (Core dumped)
```

<!-- source: EN PDF p167; unit 1841 -->

\_p\_fuse\_mul\_into\_conv erreur similaire

<!-- source: EN PDF p167; unit 1842 -->

```text
E build: Catch exception when building RKNN model:

……
E build: ValueError: non broadcastable output operand whith shape (1,258,1,256) doesn`t match the
broadcast shape (80256,258,1,256)
```

<!-- source: EN PDF p167; unit 1843 -->

Comment juger si le PO est soutenu dans RKNN

<!-- source: EN PDF p167; unit 1844 -->

Convertir le modèle directement. Si ce n'est pas pris en charge, il y aura des invites pertinentes.

<!-- source: EN PDF p167; unit 1845 -->

Vous pouvez également consulter les deux documents de support de l'opérateur suivants:

<!-- source: EN PDF p167; unit 1846 -->

Le document doc/RKNNToolKit2\_OP\_Support-x.x.x.md du paquet de lancement RKNN-Toolkit2, qui est une liste de support approximative pour chaque cadre.

<!-- source: EN PDF p168; unit 1847 -->

Le document doc/RKNN\_Compiler\_Support\_Operator\_List\_vx.x.x.pdf du paquet de lancement RKNPU2 contient des spécifications détaillées pour l'opérateur RKNN. Il invite à ce que l'extension n'est pas supportée

<!-- source: EN PDF p168; unit 1848 -->

Suggérez:

<!-- source: EN PDF p168; unit 1849 -->

1\. La nouvelle version prend déjà en charge «Expand , vous pouvez essayer de mettre à jour RKNN-Toolkit2 / RKNPU2 à la dernière version.

<!-- source: EN PDF p168; unit 1850 -->

2\. Modifier le modèle et utiliser «Repeat» au lieu de «Expand».

<!-- source: EN PDF p168; unit 1851 -->

Conseils "Rencontrer des dims non pris en charge dans le reducesum"

<!-- source: EN PDF p168; unit 1852 -->

La conversion du modèle apparaît comme suit :

<!-- source: EN PDF p168; unit 1853 -->

```text
D RKNN: [14:54:19.434] >>>>>> start: N4rknn17RKNNInitCastConstE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn17RKNNInitCastConstE

D RKNN: [14:54:19.434] >>>>>> start: N4rknn20RKNNMultiSurfacePassE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn20RKNNMultiSurfacePassE

D RKNN: [14:54:19.434] >>>>>> start: N4rknn14RKNNTilingPassE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn14RKNNTilingPassE

D RKNN: [14:54:19.434] >>>>>> start: N4rknn23RKNNProfileAnalysisPassE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn23RKNNProfileAnalysisPassE

D RKNN: [14:54:19.434] >>>>>> start: OpEmit

E RKNN: [14:54:19.438] Meet unsupported dims in reducesum, dims: 6

Aborted (core dumped)
```

<!-- source: EN PDF p168; unit 1854 -->

Actuellement, RKNN ne supporte pas le OP en 6 dimensions. Dans la plupart des cas, il ne supporte que 4 dimensions. D'autres dimensions auront quelques limites.

<!-- source: EN PDF p168; unit 1855 -->

Erreur de conversion par NonMaxSuppression

<!-- source: EN PDF p168; unit 1856 -->

Les opérations post-traitement comme NonMaxSuppression, RKNN ne sont pas actuellement supportées.

<!-- source: EN PDF p168; unit 1857 -->

La partie du graphique post-traitement peut être supprimée, comme :

<!-- source: EN PDF p168; unit 1858 -->

```text
rknn.load_onnx(model='picodet_xxx.onnx', outputs=['concat_4.tmp_0', 'tmp_16'])
```

<!-- source: EN PDF p168; unit 1859 -->

Les sous-graphiques enlevés sont traités séparément du côté du processeur.

<!-- source: EN PDF p168; unit 1860 -->

Erreur similaire "invalide dilatation forme"

<!-- source: EN PDF p168; unit 1861 -->

Par exemple, l'erreur suivante se produit lorsque rvm\_mobilenetv3\_fp32.onnx est convertie :

<!-- source: EN PDF p168; unit 1862 -->

```text
[E:onnxruntime:, sequential_executor.cc:333 Execute] Non-zero status code returned while running Expand node.
Name:'Expand_294' Status Message: invalid expand shape

E build: Catch exception when building RKNN model!
E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1638, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/graph_optimizer.py", line 5529, in rknn.api.graph_optimizer.GraphOptimizer.fold_constant

E build: File "rknn/api/session.py", line 69, in rknn.api.session.Session.run

E build: File "/home/cx/work/tools/Anaconda3/envs/rknn/lib/python3.8/site-packages/onnxruntime/capi/onnxruntime_inference_collection.py", line 124, in run

E build: return self._sess.run(output_names, input_feed, run_options)

E build: onnxruntime.capi.onnxruntime_pybind11_state.InvalidArgument: [ONNXRuntimeError] : 2 :
INVALID_ARGUMENT : Non-zero status code returned while running Expand node. Name:'Expand_294' Status
Message: invalid expand shape
```

<!-- source: EN PDF p169; unit 1864 -->

Comme la valeur d'entrée de la fonction downsample\_ratio va modifier la taille de la fonction interne du modèle, ce type de graphique est essentiellement un graphique dynamique. Il est recommandé de modifier la logique de la fonction downsample\_ratio et de ne pas utiliser la valeur d'entrée pour contrôler la forme de la fonction interne. Si vous avez besoin d'utiliser la fonction de graphique dynamique, vous pouvez utiliser la fonction dynamiante\_shape pour simuler le graphique dynamique après la mise à jour de RKNN-Toolkit2 à 1.5.2 (vous devez également modifier la logique de la fonction downsample\_ratio du modèle et ne pas utiliser la valeur d'entrée pour contrôler la forme de la fonction interne. Actuellement, la fonction dynamiante\_shape ne prend en charge que le cas où la forme d'entrée est variable).

<!-- source: EN PDF p169; unit 1865 -->

erreur moyenne\_valeurssimilaire dans rknn.config()

<!-- source: EN PDF p169; unit 1866 -->

Régler la moyenne/la valeur de la valeur de la valeur de référence à:

<!-- source: EN PDF p169; unit 1867 -->

```text
rknn.config(mean_values=[128, 128, 128], std_values=[128, 128, 128])
```

<!-- source: EN PDF p169; unit 1868 -->

Une erreur est signalée :

<!-- source: EN PDF p169; unit 1869 -->

```text
--> Loading model

transpose_input for input_1: shape must be rank 4, ignored

E load_tflite: The len of mean_values ([128, 128, 128]) for input 0 is wrong, expect 32!
```

<!-- source: EN PDF p169; unit 1870 -->

La raison en est que l'entrée du modèle peut ne pas être des données d'image à 3 canaux (par exemple, la forme d'entrée est 1x32, et non des données d'image). Pour l'instant :

<!-- source: EN PDF p169; unit 1871 -->

Nécessité de définir les valeurs moyennes\_values /std\_values en fonction du nombre de canaux d'entrée.

<!-- source: EN PDF p169; unit 1872 -->

Si le modèle n'a pas besoin de spécifier la moyenne/std, rknn.config ne peut pas définir les valeurs moyennes\_/ std\_values (moyenne/std est généralement valide uniquement pour l'entrée d'image)

<!-- source: EN PDF p169; unit 1873 -->

Une erreur est signalée lorsque le modèle a plus de 4 dimensions (5 ou 6 dimensions)

<!-- source: EN PDF p169; unit 1874 -->

Lorsqu'il y a plus de 4-dimensions Op dans le modèle (comme 5-dimensionnel ou 6-dimensionnel), l'erreur suivante sera signalée:

<!-- source: EN PDF p170; unit 1875 -->

```text
E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1580, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/rknn_base.py", line 341, in rknn.api.rknn_base.RKNNBase._generate_rknn

E build: File "rknn/api/rknn_base.py", line 307, in rknn.api.rknn_base.RKNNBase._biild_rknn

E build: IndexError: vector::_M_range_check: __n (which is 4) >= this->size() (which is 4)
```

<!-- source: EN PDF p170; unit 1876 -->

RKNN ne supporte pas actuellement les OP avec des dimensions supérieures à 4, et ces nœuds peuvent être supprimés manuellement. RKNN prend-il en charge la convolution dynamique

<!-- source: EN PDF p170; unit 1877 -->

Actuellement, la plate-forme RK3588/RK3576/RV1126B supporte la convolution dynamique avec un paramètre de groupe de 1. D'autres plateformes ne sont pas encore prises en charge.

<!-- source: EN PDF p170; unit 1878 -->

Erreur "Ne supporte pas le type de données d'entrée 'float16'"

<!-- source: EN PDF p170; unit 1879 -->

Le poids du modèle entraîné par Pytorch est de type float16, et l'erreur suivante se produit lors de la conversion en RKNN:

<!-- source: EN PDF p170; unit 1880 -->

```text
--> Building model

E build: Not support input data type 'float16'

W build: ==================== WARN(3) =================

E rknn-toolkit2 version: 1.3.0-11912b58

E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1638, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/graph_optimizer.py", line 5524, in rknn.api.graph_optimizer.GraphOptimzer.fold_constant

E build: File "rknn/api/load_checker.py", line 63, in rknn.api.load_checker.create_random_data

E build: File "rknn/api/rknn_log.py", line 113, in rknn.api.rknn_log.RKNNLog.e

E build: ValueError: Not support input data type 'float16'!
```

<!-- source: EN PDF p170; unit 1881 -->

Actuellement, RKNN-Toolkit2 ne supporte pas le modèle Pytorch du type float16, et doit être changé pour float32.

<!-- source: EN PDF p170; unit 1882 -->

Erreur liée au graphique dynamique

<!-- source: EN PDF p170; unit 1883 -->

Lors de la conversion d'un modèle, si une erreur similaire à ce qui suit se produit:

<!-- source: EN PDF p170; unit 1884 -->

```text
E build: ValueError: The Op of 'NonZero' is not support! it will cause the graph to be a dynamic graph!
```

<!-- source: EN PDF p171; unit 1885 -->

Cela signifie que le PO fera du modèle un graphique dynamique, et le modèle doit être modifié manuellement, remplacé par d'autres OP ou supprimé. RKNN problème de taille du modèle

<!-- source: EN PDF p171; unit 1886 -->

Une fois la conversion du modèle terminée, le modèle RKNN converti peut être plus grand que le modèle original, qui peut même être lié à la forme d'entrée du modèle. Ce phénomène est normal, car le modèle RKNN contient non seulement des poids et des informations de structure graphique, mais il y a aussi beaucoup d'informations de configuration de registre NPU, et afin d'améliorer l'efficacité d'exécution, OP démontage et autres opérations peuvent être effectuées, ce qui fera que le modèle RKNN deviendra plus grand.

<!-- source: EN PDF p171; unit 1887 -->

### 10\.7 Description de l'inférence avec simulateur ou dispositif {#107-description-of-inference-with-simulator-or-device}

<!-- source: EN PDF p171; unit 1888 -->

Explication de la terminologie

<!-- source: EN PDF p171; unit 1889 -->

Inférence de simulation : RKNN-Toolkit2 fournit une fonction de simulateur sur la plate-forme Linux x86\_64, qui peut effectuer l'inférence du modèle et obtenir des résultats d'inférence sans tableau de développement. (Le résultat de sortie de cette fonction peut ne pas être cohérent avec la fin du tableau. Il est plus recommandé d'inférence avec le tableau connecté ou à bord).

<!-- source: EN PDF p171; unit 1890 -->

Inférence avec le tableau connecté : Lorsque le tableau est connecté au PC, utilisez l'API Python RKNN-Toolkit2 pour déduire le modèle et obtenir les résultats de l'inférence.

<!-- source: EN PDF p171; unit 1891 -->

Inférence embarquée : en utilisant l'interface API C de RKNPU2 pour obtenir des résultats d'inférence.

<!-- source: EN PDF p171; unit 1892 -->

Les résultats de l'inférence du simulateur ne sont pas conformes à ceux du tableau.

<!-- source: EN PDF p171; unit 1893 -->

Lorsque cela se produit, cela peut signifier que les résultats côté carte sont incorrects.

<!-- source: EN PDF p171; unit 1894 -->

En raison des différences matérielles et de pilote, le simulateur n'est pas garanti d'obtenir les mêmes résultats exacts que le tableau. Mais si la différence est trop grande, il est susceptible d'être causé par un bug dans le pilote de bord, et le problème peut être renvoyé à l'équipe NPU de RK pour analyse et débogage.

<!-- source: EN PDF p171; unit 1895 -->

Comment fonctionne l'inférence avec la carte

<!-- source: EN PDF p171; unit 1896 -->

Lors de l'utilisation de l'inférence avec le tableau connecté, RKNN-Toolkit2 communiquera avec le serveur rknn\_server côté carte. Pendant la communication, l'entrée du modèle et du modèle sera transmise du côté PC au côté carte, puis l'API C RKNPU2 sera appelée pour effectuer l'inférence du modèle. Une fois l'inférence côté carte terminée, les résultats seront envoyés au PC.

<!-- source: EN PDF p171; unit 1897 -->

Différences entre les résultats de l'inférence avec les conseils d'administration et l'inférence à bord

<!-- source: EN PDF p171; unit 1898 -->

L'inférence avec le tableau est mise en œuvre sur la base de l'API C RKNPU2. Théoriquement, les résultats seront cohérents avec les résultats de l'inférence de l'API C RKNPU2. Lorsqu'il y a une grande différence entre les deux, veuillez confirmer s'il y a une différence dans le prétraitement d'entrée, le type de données et l'arrangement de données (NCHW, NHWC).

<!-- source: EN PDF p171; unit 1899 -->

Il convient de souligner que si la différence est très faible, c'est un phénomène normal. Des différences peuvent survenir dans l'utilisation de différentes bibliothèques pour lire des images, convertir des types de données, etc.

<!-- source: EN PDF p171; unit 1900 -->

Inférence à bord est plus rapide que l'inférence avec le tableau

<!-- source: EN PDF p171; unit 1901 -->

Comme l'inférence avec le tableau implique des processus de copie et de transmission de données supplémentaires, la performance n'est pas aussi bonne que l'inférence de bord avec l'API C RKNPU2. Par conséquent, la performance réelle de l'inférence de NPU est soumise à l'inférence de bord avec l'API C RKNPU2.

<!-- source: EN PDF p171; unit 1902 -->

Obtenir le journal avec plus de détails

<!-- source: EN PDF p171; unit 1903 -->

Lorsque l'inférence est liée à la carte, l'initialisation et l'inférence du modèle sont principalement effectuées sur la carte de développement, et l'information du journal est principalement générée à l'extrémité de la carte.

<!-- source: EN PDF p172; unit 1904 -->

Pour obtenir des informations spécifiques de débogage côté carte, vous pouvez entrer le système d'exploitation de la carte de développement par le port série. Ensuite, exécutez les deux commandes suivantes pour définir les variables d'environnement pour obtenir des journaux. Gardez la fenêtre de port série non fermée, puis effectuez une inférence avec le tableau connecté. À ce moment, le message d'erreur sur le côté du tableau sera affiché sur la fenêtre de port série:

<!-- source: EN PDF p172; unit 1905 -->

```text
export RKNN_LOG_LEVEL=5

restart_rknn.sh
```

<!-- source: EN PDF p172; unit 1906 -->

Explication de la disposition des données pour l'inférence par lots

<!-- source: EN PDF p172; unit 1907 -->

La mise en page des données d'entrée pour rknn.inference pendant l'inférence peut être configurée comme NCHW ou NHWC, spécifiée par 1data\_format='NCHW' ou data\_format='NHWC'. La valeur par défaut est NHWC.

<!-- source: EN PDF p172; unit 1908 -->

Dans rknn-toolkit2, les modèles ONNX avec entrées 4D sont généralement au format NCHW par défaut lors de la conversion. Cependant, lorsque l'on effectue une inférence en utilisant RKNN, la mise en page d'entrée par défaut est NHWC, et la trousse convertit en interne les données de NCHW en NHWC. Si data\_format='NCHW' est explicitement défini pendant l'inférence, cette conversion par défaut est ignorée et les données d'entrée sont utilisées comme-est au format NCHW.Pour des exemples spécifiques, reportez-vous à la discussion dans ce numéro GitHub. https://github.com/airockchip/rknn-toolkit2/issues/22 0”.

<!-- source: EN PDF p172; unit 1909 -->

### 10\.8 Question commune concernant l'évaluation du modèle {#108-common-issue-about-model-evaluation}

<!-- source: EN PDF p172; unit 1910 -->

Quantifier la précision n'est pas aussi bon que prévu

<!-- source: EN PDF p172; unit 1911 -->

Voir le chapitre 7 du présent document.

<!-- source: EN PDF p172; unit 1912 -->

Quels cadres de modèle quantifié sont actuellement pris en charge

<!-- source: EN PDF p172; unit 1913 -->

RKNN-Toolkit2 1.4 et plus tard prend en charge les modèles quantifiés de TensorFlow, TensorFlow Lite et PyTorch.

<!-- source: EN PDF p172; unit 1914 -->

Impossible de se connecter à l'appareil pendant l'inférence avec le tableau

<!-- source: EN PDF p172; unit 1915 -->

L'erreur suivante se produit pendant rknn.exactitude\_analyse:

<!-- source: EN PDF p172; unit 1916 -->

```text
  E accuracy_analysis: Connect to Device Failure (-1)

  E accuracy_analysis: Catch exception when init runtime!

  E accuracy_analysis: Traceback (most recent call last):

  E accuracy_analysis: File "rknn/api/rknn_base.py", line 2001, in rknn.api.rknn_base.RKNNBase.init_runtime

  E accuracy_analysis: File "rknn/api/rknn_runtime.py", line 194, in
rknn.api.rknn_runtime.RKNNRuntime.__init__

  E accuracy_analysis: File "rknn/api/rknn_platform.py", line 331, in rknn.api.rknn_platform.start_ntp_or_adb
```

<!-- source: EN PDF p172; unit 1917 -->

Ou l'erreur suivante se produit lorsque rknn.inference:

<!-- source: EN PDF p172; unit 1918 -->

```text
  I target set by user is: rk3568

  I Starting ntp or adb, target is RK3568

  I Device [0c6a9900ef4871e1] not found in ntb device list.

  I Start adb…
  I Connect to Device success!

  I NPUTransfer: Starting NPU Transfer Client, Transfer version 2.1.0 (b5861e7@2020-11-23T11:50:36)

  D NPUTransfer: Transfer spec = local:transfer_proxy

  D NPUTransfer: ERROR: socket read fd = 3, n = -1: Connection reset by peer

  D NPUTransfer: Transfer client closed fd = 3

  E RKNNAPI: rknn_init, server connect fail! ret = -9(ERROR_PIPE)!

  E init_runtime: Catch exception when init_runtime!

  E init_runtime: Traceback (most recent call last):

  E init_runtime: File "rknn/api/rknn_base.py", line 2001, in rknn.api.rknn_base.RKNNBase.init_runtime

  E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

  E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_DEVICE_UNAVAILABLE
```

<!-- source: EN PDF p173; unit 1920 -->

La raison peut être que le service rknn\_server n'est pas activé à la fin du tableau. Veuillez exécuter le service rknn\_server à la fin du tableau conformément aux instructions pertinentes du chapitre 2.2. Le rknn\_init retourne RKNN\_ERROR\_MODEL\_INVALID

<!-- source: EN PDF p173; unit 1921 -->

Le journal des erreurs est le suivant:

<!-- source: EN PDF p173; unit 1922 -->

```text
E RKNNAPI: rknn_init, msg_load_ack fail, ack = 1(ACK_FAIL), expect 0(ACK_SUCC)!

D NPUTransfer: Transfer client closed, fd = 4

E init_runtime: Catch exception when init runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 2011, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_MODEL_INVALID
```

<!-- source: EN PDF p173; unit 1923 -->

Cette erreur se produit généralement dans les situations suivantes:

<!-- source: EN PDF p173; unit 1924 -->

Lors de la génération du modèle rknn, différentes versions de RKNN-Toolkit2 et les pilotes ont des relations correspondantes. Il est recommandé de mettre à niveau RKNN-Toolkit2 / RKNPU2 et le firmware de la carte à la dernière version.

<!-- source: EN PDF p173; unit 1925 -->

cible\_platform n'est pas correctement défini. Par exemple, lorsque cible\_platform dans l'interface rknn.config() n'est pas configuré, le modèle RKNN généré ne peut fonctionner que sur RK3566/RK3568. Si vous voulez exécuter sur d'autres plateformes (comme RK3588/RK3588S/RV1103/RV1106/RK3562), vous devez définir la cible\_platform correspondante lors de l'appel à l'interface rknn.config().

<!-- source: EN PDF p174; unit 1926 -->

Si cette erreur se produit lors d'une inférence dans un conteneur Docker, c'est peut-être parce que le processus npu\_transfer\_proxy sur l'hôte n'a pas quitté, causant des anomalies de communication. Vous pouvez d'abord quitter le conteneur Docker, tuer le processus npu\_transfer\_proxy sur l'hôte, puis entrer le conteneur pour exécuter le script d'inférence.

<!-- source: EN PDF p174; unit 1927 -->

Le modèle RKNN peut poser un problème. Dans ce cas, vous pouvez utiliser le port série pour vous connecter au tableau de développement, exécuter redémarrer\_rknn.sh après avoir défini la variable d'environnement RKNN\_LOG\_LEVEL=5, puis lancer le programme et enregistrer le journal détaillé et le renvoyer à l'équipe NPU Rockchip. Le rknn\_init retourne RKNN\_ERR\_DEVICE\_UNDISPONIBLE

<!-- source: EN PDF p174; unit 1928 -->

Le journal des erreurs est le suivant:

<!-- source: EN PDF p174; unit 1929 -->

```text
E RKNNAPI: rknn_init, msg_ioctl_ack fail, data_len = 104985, except 102961!

D NPUTransfer: Transfer client closed, fd = 3

E init_runtime: Catch exception when init_runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 1961, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 360, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_DEVICE_UNAVAILABLE
```

<!-- source: EN PDF p174; unit 1930 -->

Veuillez vérifier comme suit:

<!-- source: EN PDF p174; unit 1931 -->

Assurez-vous que la RKNN-Toolkit2 / RKNPU2 et le firmware des appareils ont été mis à niveau vers la dernière version. Veuillez consulter le chapitre 2.2 pour la méthode de requête de chaque version de composant.

<!-- source: EN PDF p174; unit 1932 -->

De plus, assurez-vous que la commande adb devices ou rknn.list\_devices() peut obtenir le périphérique, et que la cible et l'appareil\_id de rknn.init\_runtime() sont corrects.

<!-- source: EN PDF p174; unit 1933 -->

Erreur "Invalid RKNN model version 6" dans Runtime

<!-- source: EN PDF p174; unit 1934 -->

```text
  Loading model …

  E RKNN: [09:13:25.728] 6, 1

  E RKNN: [09:13:25.728] Invalid RKNN model version 6

  E RKNN: [06:28:39.049] rknn_init, load model failed!

  Exception: RKNN init failed. error code: RKNN_ERR_FAIL
```

<!-- source: EN PDF p174; unit 1935 -->

Motif:

<!-- source: EN PDF p174; unit 1936 -->

La version Runtime n'est pas compatible avec les modèles RKNN.

<!-- source: EN PDF p174; unit 1937 -->

Suggestion :

<!-- source: EN PDF p174; unit 1938 -->

RKNN-Toolkit2 et Runtime doivent être mis à jour dans la même version.

<!-- source: EN PDF p174; unit 1939 -->

Erreur "format RKNN non valide" dans Runtime

<!-- source: EN PDF p174; unit 1940 -->

L'erreur suivante se produit sur le Runtime:

<!-- source: EN PDF p175; unit 1941 -->

```text
Loading model …

E RKNN: [06:28:39.048] parseRKNN from buffer: Invalid RKNN format!

E RKNN: [06:28:39.049] rknn_init, load model failed!

rknn_init error ret=-1
```

<!-- source: EN PDF p175; unit 1942 -->

Motif:

<!-- source: EN PDF p175; unit 1943 -->

1)Il se peut que la cible\_platform lors de la conversion du modèle soit mal définie ou non (si elle n'est pas définie, la valeur par défaut est rk3566).

<!-- source: EN PDF p175; unit 1944 -->

2)La version Runtime n'est pas compatible avec RKNN-Toolkit2.

<!-- source: EN PDF p175; unit 1945 -->

Suggérez:

<!-- source: EN PDF p175; unit 1946 -->

1)Fixez la bonne cible\_platform.

<!-- source: EN PDF p175; unit 1947 -->

2)RKNN-Toolkit2 et Runtime doivent être mis à jour dans la même version. rknn.inference est plus lent que rknn.eval\_perf

<!-- source: EN PDF p175; unit 1948 -->

Comme rknn.inference utilise PC &amp; adb pour l'inférence avec la connexion à la carte, il y a des frais fixes de transmission de données, ce qui est incompatible avec la vitesse théorique de rknn.eval\_perf.

<!-- source: EN PDF p175; unit 1949 -->

Pour un taux de trame plus réaliste, il est recommandé d'utiliser l'API RKNPU2 C directement sur la carte pour les tests.

<!-- source: EN PDF p175; unit 1950 -->

Plusieurs lots supportés par rknn.inference()

<!-- source: EN PDF p175; unit 1951 -->

La RKNN-Toolkit2 doit être mise à niveau vers la version 1.4.0 ou ultérieure. Vous devez également spécifier le nombre d'images d'entrée lors de la construction du modèle RKNN. Pour une utilisation détaillée, reportez-vous à la description de l'interface rknn.build dans le document de référence de l'API RKNN-Toolkit2.

<!-- source: EN PDF p175; unit 1952 -->

De plus, lorsque rknn\_batch\_size est supérieur à 1 (par exemple égal 4), le code d'inférence en python:

<!-- source: EN PDF p175; unit 1953 -->

```text
outputs = rknn.inference(inputs=[img])
```

<!-- source: EN PDF p175; unit 1954 -->

modifier pour:

<!-- source: EN PDF p175; unit 1955 -->

```text
img = np.expand_dims(img, 0)

img = np.concatenate((img, img, img, img), axis=0)

outputs = rknn.inference(inputs=[img])
```

<!-- source: EN PDF p175; unit 1956 -->

Pour un exemple complet, veuillez vous référer à: exemples/fonctions/multi\_batch/

<!-- source: EN PDF p175; unit 1957 -->

Exécuter avec des modèles multi RKNN

<!-- source: EN PDF p175; unit 1958 -->

Lors de l'exécution de deux ou plusieurs modèles, vous devez créer plusieurs objets RKNN. Un objet RKNN correspond à un modèle, qui est similaire à un contexte. Chaque modèle initialise le modèle dans son propre contexte, fait des inférences et obtient des résultats d'inférence sans interférer entre eux. Ces modèles sont déduits en série sur le NPU.

<!-- source: EN PDF p175; unit 1959 -->

L'inférence du modèle prend très longtemps, et les résultats obtenus sont erronés

<!-- source: EN PDF p175; unit 1960 -->

Si l'inférence prend plus de 20s et que le résultat est erroné, il s'agit généralement d'un bug 'NPU Hang' dans le NPU. Si vous rencontrez ce problème, vous pouvez essayer de mettre à jour le RKNN-Toolkit2 / RKNPU2 vers la dernière version.

<!-- source: EN PDF p175; unit 1961 -->

Inférence résultat de la carte est mal lorsque l'entrée est 3 dimensions

<!-- source: EN PDF p176; unit 1962 -->

Lorsque l'entrée du modèle est tridimensionnelle, si le résultat d'inférence du Simulator est correct, mais que le résultat d'inférence de la carte connectée est erroné. La raison peut être que l'entrée du support tridimensionnel du NPU actuel n'est pas parfaite, et le support tridimensionnel sera amélioré plus tard.

<!-- source: EN PDF p176; unit 1963 -->

Suggérez:

<!-- source: EN PDF p176; unit 1964 -->

Changer l'entrée du modèle en 4D.

<!-- source: EN PDF p176; unit 1965 -->

Essayez de mettre à jour le RKNN-Toolkit2 / RKNPU2 vers la dernière version. L'inférence du conseil est erronée et incohérente à chaque fois

<!-- source: EN PDF p176; unit 1966 -->

Les résultats du Simulator sont corrects et les résultats sont cohérents à chaque fois. mais les résultats sont erronés et incohérents à chaque fois que l'inférence avec le tableau est connecté. Ce type de problème peut être causé par un bug dans le pilote du noyau NPU sur le tableau. Dans ce cas, le pilote du noyau NPU sur le tableau doit être mis à jour, et la dernière RKNN-Toolkit2 / RKNPU2 doit être mise à jour ensemble.

<!-- source: EN PDF p176; unit 1967 -->

Quand il y a beaucoup de OP Redimensionner dans le modèle, la précision diminue

<!-- source: EN PDF p176; unit 1968 -->

Quand il y a beaucoup de Redimensionnement OP dans le modèle ONNX, la précision diminue après conversion en RKNN. Les raisons possibles sont les suivantes:

<!-- source: EN PDF p176; unit 1969 -->

1\. La diminution de la précision est due au fait que le NPU ne supporte pas actuellement le redimensionnement du niveau matériel (qui sera pris en charge à l'avenir), et que le RKNN-Toolki2 convertira Reszie en ConvTranspose, ce qui entraînera une petite perte de précision.

<!-- source: EN PDF p176; unit 1970 -->

2\. Si le modèle a plusieurs Redimensions en série, il peut accumuler trop d'erreurs et faire baisser la précision plus.

<!-- source: EN PDF p176; unit 1971 -->

Suggérez:

<!-- source: EN PDF p176; unit 1972 -->

1\. À l'heure actuelle, essayez d'éviter l'utilisation de Redimensionner (comme changer Redimensionner pour ConvTransposer puis re- formation)

<!-- source: EN PDF p176; unit 1973 -->

2\. L'optimisation des paramètres\_level=2 peut être ajoutée à rknn.config. Pour l'instant, la Redimensionner Op utilisera le processeur, et la précision ne tombera pas, mais elle provoquera une dégradation des performances.

<!-- source: EN PDF p176; unit 1974 -->

Les résultats d'inférence sont tous «nan» lorsque do\_quantization = Faux

<!-- source: EN PDF p176; unit 1975 -->

Lorsque la valeur do\_quantization dans l'interface rknn.build est réglée à True, les résultats de l'inférence ne sont pas anormaux, mais lorsqu'elle est réglée à False, les résultats de l'inférence deviennent «nan». La raison peut être que lorsque la valeur do\_quantization=False, le type d'opération du modèle RKNN est fp16, mais la plage de sortie de la couche intermédiaire (comme la convolution) du modèle peut dépasser la plage de fp16 (65536), comme -51597~75642.

<!-- source: EN PDF p176; unit 1976 -->

Suggérez:

<!-- source: EN PDF p176; unit 1977 -->

Lors de la formation, il est nécessaire de s'assurer que la sortie de la couche intermédiaire ne dépasse pas la plage de fp16 (ce problème est généralement résolu par l'ajout d'une couche BN).

<!-- source: EN PDF p176; unit 1978 -->

Les résultats du modèle QAT et du modèle RKNN sont incohérents

<!-- source: EN PDF p176; unit 1979 -->

Utilisez QAT pour former un modèle de classification sous le cadre Pytroch et le convertir en modèle RKNN. Utilisez Pytorch et RKNN pour déduire le modèle respectivement, et trouvez que les résultats étaient différents. La raison peut être que l'inférence de Pytorch n'a pas réglé le moteur='qnnpack', parce que l'inférence de RKNN est plus proche de qnnpack.

<!-- source: EN PDF p176; unit 1980 -->

Comment obtenir l'utilisation de la mémoire lorsque le modèle est en cours d'exécution

<!-- source: EN PDF p176; unit 1981 -->

Vous pouvez utiliser l'interface rknn.eval\_memory, et il y a un total dans le journal de sortie, qui est la taille totale occupée.

<!-- source: EN PDF p176; unit 1982 -->

La différence lorsque le perf\_debug est vrai ou faux

<!-- source: EN PDF p177; unit 1983 -->

Lorsque perf\_debug=True, afin de recueillir les informations de chaque calque, un code de débogage sera ajouté et certains mécanismes parallèles peuvent être désactivés, de sorte que la durée est plus longue que lorsque perf\_debug=False.

<!-- source: EN PDF p177; unit 1984 -->

La principale raison de perf\_debug=True est de voir s'il y a plus de couches de temps dans le modèle, et de concevoir un schéma d'optimisation basé sur cela. Après le redémarrage du docker, l'inférence a été bloquée dans l'environnement d'initialisation

<!-- source: EN PDF p177; unit 1985 -->

C'est parce que npu\_transfer\_proxy est dans un état de sortie anormale lorsque Docker redémarre, de sorte que le serveur rknn\_server sur le tableau ne peut pas détecter que la connexion hôte a été déconnectée. Pour l'instant, il est nécessaire de redémarrer le tableau et de réinitialiser l'état de connexion de rknn\_server.

<!-- source: EN PDF p177; unit 1986 -->

### 10\.9 C Utilisation de l'API FAQ {#109-c-api-usage-faq}

<!-- source: EN PDF p177; unit 1987 -->

rknn\_outputs\_release() va-t-il libérer le tableau rknn\_output ?

<!-- source: EN PDF p177; unit 1988 -->

rknn\_outputs\_release() est appelé en conjonction avec rknn\_outputs\_get(). Il ne libère que le tampon dans le tableau rknn\_output. Une situation similaire existe avec rknn\_destroy\_mem().

<!-- source: EN PDF p177; unit 1989 -->

Comment rknn\_create\_mem crée-t-il la mémoire avec une taille appropriée ?

<!-- source: EN PDF p177; unit 1990 -->

Pour l'entrée, le principe général est : si c'est un modèle RKNN quantisé, rknn\_create\_mem() utilise la taille\_with\_stride de rknn\_tensor\_attr pour attribuer la mémoire ; si c'est un modèle non quantifié, rknn\_create\_mem() utilise le n\_bytes\_type \* n\_elems pour attribuer la mémoire.

<!-- source: EN PDF p177; unit 1991 -->

Pour la sortie, rknn\_create\_mem() utilise le n\_bytes\_type \* n\_elems pour attribuer la mémoire.

<!-- source: EN PDF p177; unit 1992 -->

Comment remplir les données d'entrée?

<!-- source: EN PDF p177; unit 1993 -->

Si vous utilisez l'API générale, pour l'entrée 4 dimensions, fmt est NHWC, c'est-à-dire que l'ordre de remplissage des données est [bateau, hauteur, largeur, canal]. Pour l'entrée non-4D, fmt est UNDEFINED, ce qui signifie que les données sont remplies selon la forme originale du modèle.

<!-- source: EN PDF p177; unit 1994 -->

Si vous utilisez l'API à copie zéro, pour l'entrée 4D, fmt peut être NHWC/NC1HWC2. Pour savoir comment remplir les données lorsque fmt=NC1HWC2, veuillez consulter le chapitre "RKNN Runtime Zero Copy". Pour l'entrée non-4D, fmt est UNDEFINED, ce qui signifie que les données sont remplies selon la forme originale du modèle.

<!-- source: EN PDF p177; unit 1995 -->

Comment utiliser pass\_through ?

<!-- source: EN PDF p177; unit 1996 -->

Le format de données d'entrée est obtenu par la commande RKNN\_NATIVE\_INPUT\_ATTR de rknn\_query(). Si c'est une forme 4 dimensions : Pour les valeurs de canal 1, 3 et 4, la mise en page nécessite l'utilisation de NHWC, et d'autres valeurs de canal nécessitent l'utilisation de NC1HWC2; s'il s'agit d'une forme non-dimensionnelle, il est recommandé de spécifier la mise en page comme UNDEFINED.

<!-- source: EN PDF p177; unit 1997 -->

De plus, en mode pass\_through, les modèles quantifiés spécifient généralement le dtype de la Tensor d'entrée comme INT8, et les modèles non quantifiés spécifient habituellement le dtype de la Tensor d'entrée comme FLOAT16.

<!-- source: EN PDF p177; unit 1998 -->

Comment faire face à l'erreur "défaut de soumettre"?

<!-- source: EN PDF p177; unit 1999 -->

Si l'erreur se produit dans la première couche de convolution et que l'interface à copie zéro est utilisée, la cause possible est une allocation de mémoire insuffisante pour le tenseur d'entrée. Dans ce cas, size\_with\_stride dans l'attribut tensor doit être utilisé pour attribuer la mémoire.

<!-- source: EN PDF p177; unit 2000 -->

Si l'erreur se produit dans la couche NPU centrale, la raison possible est que la configuration du modèle est incorrecte. Pour le moment, vous pouvez trouver le dernier lien SDK dans le journal des erreurs. Il est recommandé de mettre à jour la dernière chaîne d'outils ou d'assigner ce calque au CPU lors de la conversion du modèle RKNN.

<!-- source: EN PDF p177; unit 2001 -->

Comment traiter l'erreur "Meet unsupport xxx operator"?

<!-- source: EN PDF p178; unit 2002 -->

Lorsqu'une erreur similaire se produit lors de l'exécution de la démo sur le panneau, c'est généralement parce que l'exécution (librknnrt.so) de la fin du tableau ne supporte pas cet opérateur. Il est recommandé que les utilisateurs mettent à jour la chaîne d'outils RKNN en première version, puis convertissent le modèle à nouveau, et re-réexécutent la démo sur le tableau.

<!-- source: EN PDF p178; unit 2003 -->

Si la même erreur se produit encore dans la dernière chaîne d'outils, l'utilisateur doit ajouter l'implémentation de l'opérateur par lui-même. Vous pouvez consulter le chapitre 5.5 pour personnaliser l'implémentation de l'opérateur, ou le signaler à l'équipe RKNN par Redmine. Indique si le modèle de forme dynamique supporte l'utilisation de la mémoire attribuée à l'extérieur dans le processus de copie zéro

<!-- source: EN PDF p178; unit 2004 -->

Les versions avant 1.6.0 ne le supportent pas. Les versions ultérieures commencent à prendre en charge en utilisant le drapeau RKNN\_FLAG\_MEM\_ALLOC\_OUTSIDE pour initialiser le contexte.

<!-- source: EN PDF p178; unit 2005 -->

Accès aux performances pour l'OP personnalisé sur l'exécution

<!-- source: EN PDF p178; unit 2006 -->

Ceci peut être réalisé en réglant RKNN\_LOG\_LEVEL=4 ou plus, puis en exécutant la démo c api testing, qui va imprimer les performances de chaque calque, y compris l'op personnalisé.

<!-- source: EN PDF p178; unit 2007 -->

Note : Le temps de performance pour l'op personnalisé implique des choses à faire pendant la fonction de calcul de rappel. Par exemple, les ops GPU personnalisés comprendraient le coût de temps pour la fonction clImportMemoryARM, la conversion pour la mise en page des données et le type de données (entrées et sorties) et le temps de fonctionnement final du noyau GPU OpenCL.

<!-- source: EN PDF p178; unit 2008 -->

## 11 Référence {#11-reference}

<!-- source: EN PDF p178; unit 2009 -->

RKNN: https://github.com/airockchip/rknn-toolkit2

<!-- source: EN PDF p178; unit 2010 -->

RKNN\_Model\_Zoo: https://github.com/airockchip/rknn\_model\_zoo

<!-- source: EN PDF p178; unit 2011 -->

RGA: https://github.com/airockchip/librga

{% endraw %}
