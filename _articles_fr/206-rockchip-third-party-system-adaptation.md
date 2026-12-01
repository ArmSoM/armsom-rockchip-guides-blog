---
title: Guide d'adaptation du système de puces à roche
description: Guide d'adaptation du système de puces à roche — V1.0.2
excerpt: Guide d'adaptation du système de puces à roche
translation_key: 206-rockchip-third-party-system-adaptation
slug: 206-rockchip-third-party-system-adaptation
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- Debian
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide d'adaptation du système de puces à roche

Référence de la plateforme ArmSomM, RK-KF-YF-917 V1.0.2, chinois/anglais 9/10 pages. Portée de la source : RK3568/Linux 4.19 et RK3588/Linux 5.10, principalement des bibliothèques et services d'espace utilisateur de type Debian. Cela ne garantit pas l'installation sur chaque carte ArmSoM. Vérifier le SoC, SDK/BSP, noyau, architecture, package ABI, GPU, appareil photo et module sans fil. Les commandes sont des exemples sources, non exécutées sur le matériel ArmSoM.

Les deux sources sont V1.0.2; les huit chapitres, les deux tableaux et chaque exemple sont conservés. Il n'y a pas de chiffres techniques. §4.1 dit opengl tandis que le tableau et §4.6 disent opengles; cette contradiction est préservée, non présentée comme une matrice de support actuelle. La commande §5.5 uri/file/quotes/display wel est un exemple de source incomplet. En §6.2 Anglais a `/tmp /0.yuv` avec un espace, contre chinois `/tmp/0.yuv`. Les orthographes sources sont conservées et marquées; vérifier la syntaxe et les nœuds réels avant utilisation.

## 1. Adaptation matérielle requise sur la plateforme RK {#1-hardware-adaptation-required-on-rk-platform}

GPU: Graphics Processing Unit, il est également connu comme le noyau d'affichage, processeur de vision, principalement utilisé pour accélérer les transformations géométriques et le traitement de la lumière, la cartographie cubique et le mélange de vertex, la compression de texture et la cartographie de bosse, le moteur de rendu quad-pixel à double texture 256 bits, etc. Actuellement, le matériel GPU de la plate-forme RK a été intégré dans le SOC. RGA: accélérateur graphique 2D, utilisé pour accélérer la rotation, le recadrage, l'échelle et d'autres opérations de graphiques 2D. Actuellement, le matériel RGA de la plate-forme RK a été intégré dans le SOC. VPU: Unité de traitement vidéo, utilisée pour accélérer le codec vidéo, prend en charge plusieurs formats. Actuellement, le matériel VPU de la plate-forme RK a été intégré dans le SOC. FSI : La fonction clé de FSI est de faire le post-traitement sur la sortie du signal à partir du capteur d'image frontal. Actuellement, le matériel ISP de la plate-forme RK a été intégré dans le SOC. NPU: L'unité de traitement de réseau neuronal embarquée adopte l'architecture «data-driving parallel computing», et elle est particulièrement bonne pour le traitement de données multimédia massives telles que la vidéo et les images. Le processeur NPU est spécialement conçu pour l'intelligence artificielle de l'Internet des objets, qui est utilisé pour accélérer le fonctionnement du réseau neuronal et résoudre le problème de faible efficacité des puces traditionnelles dans le fonctionnement du réseau neuronal. Actuellement, le matériel NPU de la plate-forme RK a été intégré dans le SOC. Wi-Fi/BT: Un module de communication à courte distance adapté au tableau de développement.

## 2. Adaptation des logiciels sur la plate-forme RK {#2-software-adaptation-on-rk-platform}

| Voie de code source | Descriptif |
| --- | --- |
| SDK/externe/libmali | Interfaces de fonction de mode utilisateur pour le matériel gpu qui est actuellement fourni par la plate-forme RK, principalement opengles interface générale, les cadres d'affichage mainstream debian-like incluent xserver et wayland, l'interface logicielle utilisée par les APP qui s'adaptent au système devrait apporter les modifications correspondantes. |
| SDK/externe/xserveur | Actuellement, la plate-forme RK dispose d'un patch pour l'accélération matérielle xserver. Si votre cadre d'affichage utilise xserver, veuillez vous référer à l'adaptation des correctifs de ce dépôt. |
| SDK/externe/linux-rga | Interface de fonction en mode utilisateur pour le matériel RGA actuellement fourni par la plate-forme RK. |
| SDK/externe/mpp | Interface de fonction en mode utilisateur pour VPU matériel actuellement fourni par la plate-forme RK. |
| SDK/externe/rknpu2 | Interface de fonction en mode utilisateur pour le matériel NPU actuellement fourni par la plate-forme RK. |
| SDK/externe/camera_engine_rkaiq | Interface de fonction de mode utilisateur pour le matériel Mode utilisateur ISP actuellement fourni par la plate-forme RK. |
| SDK/externe/curseur-drm | Interface de fonction en mode utilisateur pour couche matérielle de souris actuellement fournie par la plate-forme RK. |

## 3. Notes spéciales d'adaptation au développement de logiciels {#3-special-notes-of-software-development-adaptation}

Lors de l'adaptation des logiciels, les systèmes de type debian peuvent avoir de nombreuses dépendances de version. Si l'installation des paquets suivants échoue, vous devez réarranger le code source à votre appareil cible pour la compilation. Commande Compiler & #160;:

```text
cd 'Source code directory'
sudo apt build-dep .
sudo DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d  -us
```

## 4. Adaptation des services d'affichage {#4-display-services-adaptation}

### 4.1 Aperçu général {#41-overview}

Le service d'affichage sur un système de type debian se compose des parties suivantes : Application d'affichage + cadre d'affichage graphique + interface d'affichage graphique + matériel d'affichage graphique de traitement Actuellement, les applications d'affichage général comprennent x11, gnome, kde, xfce4, sdl2 et ainsi de suite. Le cadre d'affichage graphique comprend principalement wayland, xserver et gbm. Pour le rockchip, actuellement, seuls les opengl sont supportés par des interfaces d'affichage graphiques. Naturellement, l'affichage graphique du traitement matériel est GPU. Les listes suivantes énumèrent la combinaison de plusieurs cadres d'affichage : (Attention à l'heure d'écriture de ce document, Pour plus de détails, veuillez consulter leurs sites Web officiels)

| Afficher l'application | Cadre d'affichage graphique pris en charge | Interfaces d'affichage graphiques prises en charge |
| --- | --- | --- |
| x11 | xserveur | à ouverture/gbm |
| gnome | xserveur/route | à ouverture/gbm |
| KDE | xserveur/route | à ouverture/gbm |
| xxce4 | xserveur | à ouverture/gbm |
| SD12 | xserveur/route | à ouverture/gbm |

Selon le tableau ci-dessus, lors de l'adaptation d'un système debian, il est important de connaître l'avant-plan (c'est-à-dire ce qu'est l'application d'affichage), puis de savoir si le cadre graphique utilise xserver ou wayland pour effectuer les adaptations appropriées.

### 4.2 Adaptation des GPU {#42-gpu-adaptation}

Tout d'abord, vérifiez le cadre d'affichage utilisé dans votre système, xserver ou wayland (actuellement, seuls ces deux cadres sont pris en charge) et installez SDK/debian/packages/"ARCH"/libmali/libmali-***.deb Par exemple, si le système utilise x11 sur la plate-forme rk3588, et que le modèle GPU utilisé sur la plate-forme rk3588 est valhall-g610-g6p0, vous devez alors installer:

```text
SDK/debian/packages/arm64/libmali/libmali-valhall-g610-g6p0-x11_1.9-1_arm64.deb
```

### 4.3 Adaptation de l'AGR {#43-rga-adaptation}

Paquet d'installation:

```text
SDK/debian/packages/'ARCH'/rga/*.deb
```

### 4.4 adaptation du curseur de drm {#44-drm-cursor-adaptation}

Paquet d'installation:

```text
SDK/debian/packages/arm64/libdrm-cursor/*.deb
```

### 4.5 xserveur Adaptation {#45-xserver-adaptation}

Comme il y a de nombreuses versions de xserver, vous devez d'abord vérifier la version de xserver utilisée dans votre système, puis le portage sur votre version de xserver en fonction de notre patch de code source, puis reconstruire. Patch généré:

```text
cd 'source directory'

git format-patch e4f4521ca
```

Voici le paquet d'installation compilé de la version 1.20.11:

```text
SDK/debian/packages/'ARCH'/xserver/xserver-common_1.20.11-1_all.deb

SDK/debian/packages/'ARCH'/xserver/xserver-xorg-core_1.20.11-1_'ARCH'.deb

SDK/debian/packages/'ARCH'/xserver/xserver-xorg-legacy_1.20.11-1_'ARCH'.deb
```

xserver a également besoin d'un script de démarrage pour effectuer certaines opérations d'initialisation. Si c'est un système de type Debian, vous pouvez essayer de copier le script de démarrage dans le système. Sinon, veuillez vous référer au script pour le configurer vous-même :

```text
SDK/debian/overlay/etc/X11
```

### 4.6 Comment vérifier si l'adaptation est réussie {#46-how-to-verify-if-the-adaptation-is-successful}

L'accélération du service d'affichage utilise l'interface standard de opengles. Si votre système utilise opengl, veuillez le porter à opengles. Si l'adaptation est réussie, lors du rendu de l'écran ou du chargement de la fenêtre, vérifiez le noeud gpu lié à la plate-forme, il y aura des changements dans l'utilisation de gpu, comme la plate-forme RK3588:

```text
cat /sys/devices/platform/fb000000.gpu/utilisation
```

Note : Les nœuds gpu de différentes plates-formes sont différents.

## 5. Adaptation du service Codec {#5-codec-service-adaptation}

### 5.1 Aperçu général {#51-overview}

Le service codec se compose des parties suivantes : Logiciel de cadre multimédia de couche supérieure + couche moyenne mpp + codec matériel Les cadres de codec supérieur couramment utilisés dans la communauté open source comprennent gstreamer, etc. gstreamer est utilisé comme exemple pour démontrer dans les suivants. La bibliothèque mpp de couche moyenne sert de couche intermédiaire de logiciels tiers communs (comme gstreamer) et de codecs matériels.

### 5.2 mpp Adaptation {#52-mpp-adaptation}

Paquet d'installation:

```text
SDK/debian/packages/'ARCH'/mpp/*.deb
```

Remarque : Pour les paramètres de permission de certains nœuds, veuillez vous référer à

```text
SDK/debian/overlay/etc/udev/rules.d/99-rockchip-permissions.rules
```

Pour vérifier si mpp est configuré avec succès :

```text
# mpi_enc_test -w 1920 -h 1080 -t 7 -o /tmp/test.h264
# mpi_dec_test -w 1920 -h 1080 -t 7 -i /tmp/test.h264
```

### 5.3 Adaptation des logiciels multimédias {#53-multimedia-software-adaptation}

Il existe de nombreux cadres multimédias pour les clients. Il est recommandé que le lecteur des clients puisse appeler directement l'interface de mpp pour adapter le codec vidéo. Veuillez consulter le document d'interface de mpp "Rockchip_Developer_Guide_MPP_CN.pdf" pour plus de détails.

### 5.4 Adaptation des GStreamer {#54-gstreamer-adaptation}

Un paquet précompilé pour gst-base est actuellement adapté par la plate-forme RK.:

```text
SDK/debian/packages/'ARCH'/gst-plugins-base1.0/*.deb
SDK/debian/packages/'ARCH'/gst-plugins-bad1.0/*.deb
SDK/debian/packages/'ARCH'/gst-plugins-good1.0/*.deb
```

La plateforme RK prend également en charge le cadre multimédia général de GStreamer. Vous devez installer les composants officiels GStreamer à l'avance (vous pouvez également installer le paquet précompilé gst-base mentionné ci-dessus, si votre version système est compatible), puis installer le plugin gst-rockchip:

```text
SDK/debian/packages/'ARCH'/gst-rkmpp/*.deb
```

### 5.5 Comment vérifier si l'adaptation est réussie {#55-how-to-verify-if-the-adaptation-is-successful}

```text
sudo GST_DEBUG=2 gst-launch-1.0 playbin uri=file 'absolute video path' video-sink=“show sink” audio-sink=fakesink
```

S'il y a des conseils pour mpp appelés, cela signifie que le décodage matériel est adapté avec succès.

## 6. Adaptation du service de caméra {#6-camera-service-adaptation}

### 6.1 Adaptation camera_engine_rkaiq {#61-camera_engine_rkaiq-adaptation}

Paquet d'installation:

```text
SDK/debian/packages/'ARCH'/rkaiq/camera_engine_rkaiq_'ARCH'.deb
```

### 6.2 Comment vérifier si l'adaptation est réussie {#62-how-to-verify-if-the-adaptation-is-successful}

Vérifiez si la capture d'images est réussie par la commande v4l2 et vérifiez si l'image capturée est correcte : (Note : Les nœuds, formats, résolutions, etc. de différentes caméras sur différentes plateformes peuvent être différents, veuillez modifier la commande en fonction de la situation réelle)

```text
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-skip=3 --stream-to=/tmp /0.yuv --stream-count=1 --stream-poll
```

## 7. Adaptation du service des PPU {#7-npu-service-adaptation}

### 7.1 Adaptation rknn_runtime {#71-rknn_runtime-adaptation}

La rknn_runtime est principalement une bibliothèque en mode utilisateur, il suffit de la copier dans votre système de fichiers.

```text
SDK/external/rknpu2/Linux/librknn_api/'ARCH'/librknn_api.so

SDK/external/rknpu2/Linux/librknn_api/'ARCH'/librknnrt.so
```

### 7.2 Adaptation rknn_server {#72-rknn_server-adaptation}

rknn_server est principalement un service utilisé pour la communication à bord lorsque l'outil rknntool2 est utilisé sur le PC. Si le modèle est formé sur le PC, converti en rknn et importé sur le tableau, dans ce cas, le service n'est pas requis.

```text
SDK/external/rknpu2/Linux/rknn_server/'ARCH'/usr/bin/*
```

### 7.3 rknn Démo {#73-rknn-demo}

Veuillez vous référer à :

```text
SDK/external/rknpu2/examples
```

## 8. Adaptation du service Wi-Fi/BT {#8-wi-fibt-service-adaptation}

Veuillez consulter la section « Rockchip_Developer_Guide_Linux_WIFI_BT_CN.pdf » pour plus de détails. Il y a des paquets précompilés dans le SDK :

```text
SDK\debian\packages\'ARCH'\rkwifibt\*.deb
```

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
