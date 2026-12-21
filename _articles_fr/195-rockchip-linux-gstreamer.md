---
title: Guide utilisateur de Rockchip Linux GStreamer
description: Guide utilisateur de Rockchip Linux GStreamer — V1.2.1
excerpt: Guide utilisateur de Rockchip Linux GStreamer
translation_key: 195-rockchip-linux-gstreamer
slug: 195-rockchip-linux-gstreamer
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- Sige1
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- GStreamer
- MPP
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide utilisateur de Rockchip Linux GStreamer

D'après Rockchip RK-YH-YF-921, chinois et anglais V1.2.1 (2024-01-16), conserver les chapitres techniques 1 à 12. Le chinois est le point de référence; les ajouts et les écarts en anglais sont identifiés ci-dessous. Cette référence de plate-forme ArmSoM nécessite de vérifier les SoC, la carte, SDK/BSP, le noyau et les périphériques. Aucune commande ni aucun test matériel n'ont été exécutés. Les blocs de code préservent les commandes sources, les commentaires et la sortie gst-inspection ; leurs plages et leurs valeurs par défaut décrivent la version source.

| Système | Version GStreamer |
| --- | --- |
| Construire la racine | 1.22.x |
| Debian 10 (Buster) | 1.14.4 |
| Debian 11 (Bullseye) | 1.18.5 |
| Yocto | 1.20.x |

## 1. Introduction à Gstreamer {#1-introduction-to-gstreamer}

GStreamer est un cadre multimédia open source. Actuellement, le multimédia de tous les SDK Linux (sauf IPC) utilise principalement GStreamer pour connecter des applications et des composants de codec. Grâce aux fonctionnalités puissantes du plug-in GStreamer, le plug-in GStreamer écrit est adapté au matériel Rockchip, de sorte que l'application peut utiliser le codec matériel pour l'accélération.

### 1.1 Système d'adaptation du codec vidéo GStreamer {#11-gstreamer-video-codec-adaptation-scheme}

Comme le montre la figure ci-dessous, prenez la lecture vidéo comme exemple pour illustrer le processus de base de l'encodage, du décodage et de l'affichage vidéo sur la plateforme Rockchip :

![Guide utilisateur de Rockchip Linux GStreamer](/docs/rockchip-linux-gstreamer/assets/en-p005-figure-01.webp)

Le fichier vidéo (comme mp4) est d'abord décapité en vidéo (comme h264, encodage h265) et en flux audio par demuxer, et le flux vidéo est décodé par décodeur vidéo (comme mppvideodec et mppjpegdec); le flux audio est décodé par décodeur audio, et enfin les données vidéo décodées sont envoyées pour afficher par le plug-in d'affichage (comme xvimagesink, waylandsink, etc.), et les données audio décodées sont envoyées à la carte son pour lire le son via le plug-in de lecture audio (alsasink, etc.). La plateforme Rockchip implémente l'accélération matérielle pour le codage vidéo et le décodage à travers le plug-in rockchipmpp, y compris les plug-ins de décodage: mppvideodec et mppjpegdec; les plug-ins de codage: mpph264enc, mppvp8enc, mppjpegenc, etc. GStreamer appellera le plug-in rockchipmpp en premier dans la scène de décodage vidéo. Le processus général est le suivant : des plug-ins tels que mppvideodec appellent l'API fournie par MPP, et MPP est le middleware de codec vidéo de la plateforme Rockchip et appellera le pilote vpu (vpu_service). La fonction hardware codec peut également être testée directement via la démo de test fournie par MPP (comme mpi_dec_test\mpi_enc_test...). Les données vidéo décodées sont envoyées à l'appareil d'affichage par des modules d'affichage (comme xvimagesink, waylandsink, etc.) pour l'affichage. Différents plug-ins d'affichage appellent différentes API d'architecture d'affichage pour se connecter avec différentes architectures d'affichage. Par exemple, xvimagessink appellera l'API de X11 pour se connecter à l'architecture d'affichage X11, et waylandsink appelle l'API de Wayland se connecte à l'architecture d'affichage Wayland, etc.

Afficher les références spécifiques à la documentation SDK Rockchip_Developer_Guide_Linux_Graphics_EN.pdf Code source MPP se référer à &lt;SDK&gt;/external/mpp/,MPP se référer à la documentation liée à &lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_Developer_Guide_MPP_EN.pdf test démo se référer à: &lt;SDK&gt;/external/mpp/test

## 2. Code source et construction {#2-source-code-and-build}

### 2.1 Chemin du code source {#21-path-of-the-source-code}

Buildroot : Le code source de Gstreamer et les plug-ins associés peuvent être téléchargés depuis le réseau, puis appliquer les correctifs fournis par RK. Pour plus de détails, veuillez consulter &lt;SDK&gt;/buildroot/package/gstreamer1/ . Debian : Rechercher dans le répertoire Debian pour télécharger le code source dans Debian et appliquer les correctifs fournis par Rockchip, version 1.14.4 pour debian10 et version 1.18.5 pour debian11. Gstreamer-rockchip: Le code source du plugin MPP et rkximagessink est dans le répertoire: &lt;SDK&gt;/external/gstreamer-rockchip , Buildroot et Debian partagent le même dépôt.

### 2.2 Construction {#22-build}

Buildroot : Activez les macros associées (qui sont activées par défaut) et créez-les directement dans le répertoire racine SDK. Toutes les macros sont emballées dans &lt;SDK&gt;/buildroot/configs/rockchip/*_gst.config , les inclure dans la configuration de la cible. Il a pris en charge pour sélectionner des versions de construction, telles que BR2_PACKAGE_GSTREAMER1_18 et BR2_PACKAGE_GSTREAMER1_20 .

```text
BR2_PACKAGE_MPP=y
BR2_PACKAGE_MPP_ALLOCATOR_DRM=y
BR2_PACKAGE_GSTREAMER1_ROCKCHIP=y
BR2_PACKAGE_LINUX_RGA=y
BR2_PACKAGE_CA_CERTIFICATES=y
BR2_PACKAGE_LIBSOUP_SSL=y
BR2_PACKAGE_GSTREAMER1=y
BR2_PACKAGE_GST1_PLUGINS_BASE=y
BR2_PACKAGE_GST1_PLUGINS_BASE_PLUGIN_ALSA=y
BR2_PACKAGE_GST1_PLUGINS_BASE_PLUGIN_VIDEOCONVERT=y
BR2_PACKAGE_GST1_PLUGINS_BASE_PLUGIN_VIDEOTESTSRC=y
BR2_PACKAGE_GST1_PLUGINS_GOOD=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_AUDIOPARSERS=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_AUTODETECT=y
```

```text
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_DEINTERLACE=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_FLV=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_GDKPIXBUF=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_MATROSKA=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_MPG123=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_SOUPHTTPSRC=y
BR2_PACKAGE_GST1_PLUGINS_BAD=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_DVBSUBOVERLAY=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_DVDSPU=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_JPEGFORMAT=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_KMS=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_MPEGDEMUX=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_MPEG2ENC=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_VIDEOPARSERS=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_ADPCMDEC=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_ADPCMENC=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_FAAD=y
BR2_PACKAGE_GST1_PLUGINS_UGLY=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_ASFDEMUX=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_DVDLPCMDEC=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_DVDSUB=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_MPEG2DEC=y
...
```

La liste complète des plugins se trouve dans menuconfig-&gt;Paquets cibles-&gt;Applications audio et vidéo-&gt;gstreamer 1.x. Debian : Le code source doit être placé sur le tableau et s'assurer que le répertoire debian existe dans le répertoire racine du code source. Entrez le répertoire racine source et exécutez :

```text
# 1 Update software sources
apt update
# 2 Install dependent libraries
apt build-dep .
# 3 Optional: start building the deb installation package
dpkg-buildpackage -b -d -uc -us
# After the building is completed, the deb installation package will be generated
in the upper directory, which can be installed by using dpkg -i xxx.deb.
# 3 Optional: build and install
meson build && ninja -C build install
```

Il est généralement recommandé d'utiliser la première façon de construire le paquet d'installation de déb, qui peut garantir que les options telles que compilation et installation sont unifiées. Remarque : Certaines options de compilation dépendent des définitions macro dans les fichiers d'en-tête tels que video- format.h , vous devez donc installer le paquet libgstreamer-plugins-base1.0-dev d'abord pour assurer les en-têtes tels que video-format.h au plus tard et s'assurer que certaines fonctionnalités sont activées. Si certains plugins manquent, vérifiez le script de compilation et log, installez toutes les dépendances du plugin cible, et assurez-vous que le plugin cible est inclus dans debian/*.install, puis rebâtissez.

## 3. Commandes couramment utilisées {#3-commonly-used-commands}

gst-launch-1.0 Lanceur Gstreamer pour la construction rapide de pipelines, exemples sont les suivants:

```text
# Generate a video by videotestsrc, and display it through xvimagesink
gst-launch-1.0 videotestsrc ! xvimagesink
```

gst-play-1.0 Lecteur Gstreamer, utilisé pour jouer divers supports de streaming, exemples sont les suivants:

```text
  # Play test.mp4 and display it through xvimagesink
  gst-play-1.0 test.mp4 --videosink=xvimagesink
  # Commonly used command options
--flags          # bit0: video, bit1: audio, bit2: subtitle, such as --flags=1
means only video is played
  --videosink    # specify videosink
  --audiosink    # specify audiosink
  --use-playbin3 # use playbin3, otherwise use playbin2
```

gst-inspect-1.0 Un finder pour lister tous les plugins ou informations détaillées d'un plugin, par exemple:

```text
# Without any parameters, list all plugins
gst-inspect-1.0
# List all information about the xvimagesink plugin
gst-inspect-1.0 xvimagesink
```

gst-discoverer-1.0 Une commande de découvreur, analyse le format du flux de l'uri et vérifie s'il manque des plugins, les exemples sont les suivants:

```text
# analyze local file
gst-discoverer-1.0 test.mp4
# analyze rtsp streaming
gst-discoverer-1.0 rtsp://127.0.0.1:8554/
```

Activer la fonction journal

```text
  #Set environment variables
  export GST_DEBUG=2
  #Or specified before the command, and invalid after the end of the command
  GST_DEBUG=2 gst-play-1.0 ...

  #Specify different log levels for different modules, support wildcards,
fpsdisplaysink is specified as DEBUG (5), xvimage* is specified as FIXME (3),
others are specified as WARNING (2)
  GST_DEBUG=2,fpsdisplaysink:5,xvimage*:3
```

Les niveaux log sont divisés en ERROR(1), ATTENTION(2), FIXME(3), INFO(4), DEBUG(5), LOG(6), TRACE(7) et ainsi de suite.

## 4. Greffons {#4-plugins}

Ce chapitre présente principalement les plugins développés par Rockchip ou couramment utilisés. Plus d'instructions de plugin se référer à la documentation en ligne officielle. Les plugins de Gstreamer se divisent en trois grandes catégories : Source, transmetteur et Sink. Les plugins sources ne génèrent que des données, mais ne reçoivent pas de données, comme les fichiersrc pour la lecture de fichiers, les tests vidéo pour la production d'images spécifiées, etc. Le transmetteur reçoit les données, effectue un certain traitement sur les données, puis les envoie en aval, comme certains démuer, codecs, fileter, etc. Les plugins Sink ne reçoivent que des données, mais ne génèrent pas de données, comme filesink pour enregistrer des fichiers, waylandsink pour rendre des images, etc. Les plugins sont classés en gst-plugins-base, gst-plugins-bad, gst-plugins-good, gst-plugins- laid, etc. Certains plug-ins, propriétés de plug-in et exemples typiques de pipeline sont décrits ci-dessous. La liste complète des plugins et des descriptions de plugins peut être consultée directement par la commande gst-inspect-1.0.

### 4.1 puce à roche de gstreamer {#41-gstreamer-rockchip}

Le chemin de code source est &lt;SDK&gt;/external/gstreamer-rockchip .

#### 4.1.1 kmssrc {#411-kmssrc}

Obtenez les données d'image de l'objet spécifié. Le chemin de code source est &lt;SDK&gt;/external/gstreamer-rockchip/gst/kmssrc - Exemple de pipelines

```text
# Get and render image
gst-launch-1.0 kmssrc ! waylandsink
# Get and render image with specified framerate
gst-launch-1.0 kmssrc sync-fb=0 ! 'video/x-raw,framerate=10/1' ! fpsdisplaysink
video-sink=fakesink
# Get and encode image
gst-launch-1.0 kmssrc sync-fb=0 ! mpph264enc ! h264parse ! filesink
location=/tmp/out.h264
```

Propriétés connecteur-id

Obtenez les données d'image à partir du connecteur spécifié, vérifiez l'id par modetest -c.

```text
connector-id        : DRM connector ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

crtc-id Obtenez les données d'image de crtc spécifié, vérifiez l'id par modetest -p.

```text
crtc-id             : DRM crtc ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

encoder-id Obtenez les données d'image de l'encodeur spécifié, vérifiez l'id par modetest -e.

```text
encoder-id          : DRM encoder ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

fb-id Obtenez les données d'image de fb spécifié, vérifiez l'id par modetest -p.

```text
fb-id               : DRM FB ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

plan-id Obtenez les données d'image du plan spécifié, vérifiez l'id par modetest -p.

```text
plane-id            : DRM plane ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

dma-féature

```text
dma-feature         : Enable GST DMA feature
                      flags: readable, writable
                      Boolean. Default: false
```

limite de la calibre

```text
framerate-limit     : Limited framerate
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 120
```

NUM-buffers

```text
num-buffers         : Number of buffers to output before sending EOS (-1 =
unlimited)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

synchron-fb

```text
sync-fb             : Sync with FB flip
                      flags: readable, writable
                      Boolean. Default: true
```

synchron-vblank

```text
sync-vblank         : Sync with vblank
                      flags: readable, writable
                      Boolean. Default: true
```

#### 4.1.2 mppvideodec {#412-mppvideodec}

Appelez les API MPP pour décoder. Support H263, H264, H265, AV1, VP8, VP9, MPEG. Différentes plateformes ont des capacités différentes de décodage, voir la fiche technique pour plus de détails. Le chemin de code source est &lt;SDK&gt;/externe/gstreamer-rockchip/gst/rockchipmpp/ - Exemple de pipelines

```text
# mppvideodec has the highest rank, it will be automatically selected.
gst-play-1.0 test.mp4
# or create the pipeline menually
gst-launch-1.0 filesrc location=test.mp4 ! parsebin ! mppvideodec ! waylandsink
```

Propriétés bras-afbc Essayez d'utiliser ARM AFBC pour obtenir de meilleures performances, mais ne pas travailler pour tous les puits.

```text
arm-afbc            : Prefer ARM AFBC compressed format
                      flags: readable, writable
                      Boolean. Default: false
```

ix) Les produits de la pêche sont des produits de la pêche, des pêches et des pêches.

```text
crop-rectangle      : The crop rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

dma-féature

```text
dma-feature         : Enable GST DMA feature
                      flags: readable, writable
                      Boolean. Default: false
```

mode rapide

```text
fast-mode           : Enable MPP fast decode mode
                      flags: readable, writable
                      Boolean. Default: true
```

ignore-erreur

```text
ignore-error        : Ignore MPP decode errors
                      flags: readable, writable
                      Boolean. Default: true
```

format Convertir par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
format              : Prefered output format
                      flags: readable, writable
                      Enum "GstMppVideoDecFormat" Default: 0, "auto"
                         (0): auto             - Auto
                         (23): NV12             - NV12
                         (24): NV21             - NV21
                         (2): I420             - I420
                         (3): YV12             - YV12
                         (51): NV16             - NV16
                         (60): NV61             - NV61
                         (30): BGR16            - BGR565
                         (15): RGB              - RGB
                         (16): BGR              - BGR
                         (11): RGBA             - RGBA8888
                         (12): BGRA             - BGRA8888
                         (7): RGBx             - RGBX8888
                         (8): BGRx             - BGRX8888
```

largeur Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

hauteur Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

rotation Rotation par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppDecRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.3 mppjpegdec {#413-mppjpegdec}

Appelez les API MPP pour décoder jpeg. Différentes plateformes ont des capacités différentes de décodage, voir la fiche technique pour plus de détails. Le chemin de code source est &lt;SDK&gt;/externe/gstreamer-rockchip/gst/rockchipmpp/ - Exemple de pipelines

```text
gst-launch-1.0 filesrc location=nv12.jpg ! parsebin ! mppjpegdec ! filesink
location=nv12.yuv
```

Propriétés crop-rectangle

```text
crop-rectangle      : The crop rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

dma-féature

```text
dma-feature         : Enable GST DMA feature
                      flags: readable, writable
                      Boolean. Default: false
```

mode rapide

```text
fast-mode           : Enable MPP fast decode mode
                      flags: readable, writable
                      Boolean. Default: true
```

ignore-erreur

```text
ignore-error        : Ignore MPP decode errors
                      flags: readable, writable
                      Boolean. Default: true
```

format Convertir par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
format              : Prefered output format
                      flags: readable, writable
                      Enum "GstMppVideoDecFormat" Default: 0, "auto"
                         (0): auto             - Auto
                         (23): NV12             - NV12
                         (24): NV21             - NV21
                         (2): I420             - I420
                         (3): YV12             - YV12
                         (51): NV16             - NV16
                         (60): NV61             - NV61
                         (30): BGR16            - BGR565
                         (15): RGB              - RGB
                         (16): BGR              - BGR
                         (11): RGBA             - RGBA8888
                         (12): BGRA             - BGRA8888
                         (7): RGBx             - RGBX8888
                         (8): BGRx             - BGRX8888
```

largeur Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

hauteur Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

rotation Rotation par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppDecRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.4 mpph264enc/mpph265enc/mppvp8enc {#414-mpph264encmpph265encmppvp8enc}

Appelez les API MPP pour encoder. Support H264, H265, VP8. Différentes plateformes ont des capacités différentes de décodage, voir la fiche technique pour plus de détails. Le chemin de code source est &lt;SDK&gt;/externe/gstreamer-rockchip/gst/rockchipmpp/ - Exemple de pipelines

```text
# Encode 10s long 640x320@NV12 raw to H264 and package to MP4 file.
gst-launch-1.0 videotestsrc num-buffers=600 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mpph264enc ! h264parse !
qtmux ! filesink location=h264.mp4
# Encode 10s long 640x320@NV12 raw to H265 and package to MP4 file.
gst-launch-1.0 videotestsrc num-buffers=600 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mpph265enc ! h265parse !
qtmux ! filesink location=h265.mp4
# Encode 10s long 640x320@NV12 raw to VP8 and package to MP4 file.
gst-launch-1.0 videotestsrc num-buffers=600 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mppvp8enc ! qtmux !
filesink location=vp8.mp4
```

Propriétés bras-afbc

```text
arm-afbc            : Input is ARM AFBC compressed format
                      flags: readable, writable
                      Boolean. Default: false
```

bps

```text
bps                 : Target BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

bps-max

```text
bps-max             : Max BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

bps-min

```text
bps-min             : Min BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

gop

```text
gop                 : Group of pictures starting with I frame (-1 = FPS, 1 = all
I frames)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

qp-init

```text
qp-init             : Initial QP (lower value means higher quality)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 26
```

qp-max

```text
qp-max              : Max QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

qp-max-i

```text
qp-max-i            : Max Intra QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

qp-min

```text
qp-min              : Min QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

qp-min-i

```text
qp-min-i            : Min Intra QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

rc-mode

```text
rc-mode             : RC mode
                      flags: readable, writable
                      Enum "GstMppEncRcMode" Default: 1, "cbr"
                         (0): vbr              - Variable bitrate
                         (1): cbr              - Constant bitrate
                         (2): fixqp            - Fixed QP
```

largeur

Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

hauteur Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

rotation Rotation par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppEncRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.5 mppjpegenc {#415-mppjpegenc}

Appelez les API MPP pour encoder jpeg. Différentes plateformes ont des capacités différentes de décodage, voir la fiche technique pour plus de détails. Le chemin de code source est &lt;SDK&gt;/externe/gstreamer-rockchip/gst/rockchipmpp/ - Exemple de pipelines

```text
# Encode 640x320@NV12 raw to jpeg file.
gst-launch-1.0 videotestsrc num-buffers=1 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mppjpegenc ! filesink
location=nv12.jpg
```

Propriétés bras-afbc

```text
arm-afbc            : Input is ARM AFBC compressed format
                      flags: readable, writable
                      Boolean. Default: false
```

bps

```text
bps                 : Target BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

bps-max

```text
bps-max             : Max BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

bps-min

```text
bps-min             : Min BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

Facteur q

```text
q-factor            : Quality Factor
                      flags: readable, writable
                      Unsigned Integer. Range: 1 - 99 Default: 80
```

qf-max

```text
qf-max              : Max Quality Factor
                      flags: readable, writable
                      Unsigned Integer. Range: 1 - 99 Default: 99
```

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```text
qf-min              : Min Quality Factor
                      flags: readable, writable
                      Unsigned Integer. Range: 1 - 99 Default: 1
```

rc-mode

```text
rc-mode             : RC mode
                      flags: readable, writable
                      Enum "GstMppEncRcMode" Default: 1, "cbr"
                         (0): vbr              - Variable bitrate
                         (1): cbr              - Constant bitrate
                         (2): fixqp            - Fixed QP
```

largeur Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

hauteur Échelle par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

rotation Rotation par RGA. Activer BR2_PREFER_ROCKCHIP_RGA dans menuconfig et désactiver GST_MPP_NO_RGA dans les variables d'environnement.

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppEncRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.6 rkximagesink {#416-rkximagesink}

Appelez les API X pour dessiner une fenêtre et rendre l'image par les API DRM. Utilisé pour le rendu à zéro, occuper une couche matérielle de VOP. Le chemin de code source est &lt;SDK&gt;/externe/gstreamer-rockchip/gst/rkximage/ - Exemple de pipelines

```text
gst-launch-1.0 videotestsrc ! rkximagesink
```

Propriétés connecteur-id Renvoyez les données d'image à connecteur spécifié, vérifiez l'id par modetest -c.

```text
connector-id        : DRM connector id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

plan-id Rendre les données d'image dans le plan spécifié, vérifier l'id par modetest -p.

```text
plane-id            : DRM plane id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

synchronisation

```text
sync                : Sync on the clock
                      flags: readable, writable
                      Boolean. Default: true
```

### 4.2 Éléments essentiels {#42-core-elements}

#### 4.2.1 faux puits {#421-fakesink}

Trou noir pour les données. Exemple de pipelines

```text
gst-launch-1.0 filesrc location=/tmp/test ! fakesink
gst-play-1.0 /oem/SampleVideo_1280x720_5mb.mp4 --audiosink=fakesink
```

#### 4.2.2 fichiersrc {#422-filesrc}

Lire à partir d'un point arbitraire dans un fichier Exemple de pipelines

```text
gst-launch-1.0 filesrc location=/tmp/test ! filesink location=/tmp/test2
gst-launch-1.0 filesrc location=nv12_640x320.yuv blocksize=307200 ! video/x-
raw,format=NV12,width=640,height=320 ! mpph264enc ! filesink location=out.h264
```

Propriétés bloquent

```text
blocksize           : Size in bytes to read per buffer (-1 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 4294967295 Default: 4096
```

lieu

```text
location            : Location of the file to read
                      flags: readable, writable, changeable only in NULL or READY
state
                      String. Default: null
```

NUM-buffers

```text
num-buffers         : Number of buffers to output before sending EOS (-1 =
unlimited)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

#### 4.2.3 fichierink {#423-filesink}

Écrire le flux vers un fichier. Exemple de pipelines

```text
gst-launch-1.0 filesrc location=/tmp/test ! filesink location=/tmp/test2
```

Propriétés bloquent

```text
blocksize           : Size in bytes to pull per buffer (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 4294967295 Default: 4096
```

lieu

```text
location            : Location of the file to write
                      flags: readable, writable
                      String. Default: null
```

### 4.3 base de grst1-plugins {#43-gst1-plugins-base}

#### 4.3.1 Applicateurs {#431-appsrc}

Permet à l'application d'alimenter les tampons vers un pipeline, les exemples de codage se réfèrent à gst-plugins-base-&lt;version&gt;/tests/examples/app/ .

#### 4.3.2 Appsink {#432-appsink}

Permet à l'application d'accéder au tampon brut, les exemples de codage se réfèrent à gst-plugins-base-&lt;version&gt;/tests/examples/app/ .

#### 4.3.3 décodeurbin/décodebin3 {#433-decodebindecodebin3}

Autobrancher et décoder sur les supports bruts. Exemple de pipelines

```text
gst-launch-1.0 filesrc location=/oem/SampleVideo_1280x720_5mb.mp4 ! decodebin !
waylandsink
gst-launch-1.0 filesrc location=/oem/SampleVideo_1280x720_5mb.mp4 ! decodebin
name=d d. ! waylandsink d. ! pulsesink
```

#### 4.3.4 ampoule/ampoule3 {#434-playbinplaybin3}

Autobrancher et jouer des médias d'un uri. Exemple de pipelines

```text
gst-launch-1.0 playbin uri=file:///oem/SampleVideo_1280x720_5mb.mp4
# select sinks menually, enable video and audio
gst-launch-1.0 playbin uri=file:///oem/SampleVideo_1280x720_5mb.mp4
videosink=waylandsink audiosink=pulsesink flags=3
```

Propriétés audio-puce

```text
audio-sink          : the audio output element to use (NULL = default sink)
                      flags: readable, writable
                      Object of type &quot;GstElement&quot;
```

drapeaux

```text
flags               : Flags to control behaviour
                      flags: readable, writable
                      Flags "GstPlayFlags" Default: 0x00000617, "soft-
colorbalance+deinterlace+soft-volume+text+audio+video"
                         (0x00000001): video            - Render the video stream
                         (0x00000002): audio            - Render the audio stream
                         (0x00000004): text             - Render subtitles
                         (0x00000008): vis              - Render visualisation
when no video is present
                         (0x00000010): soft-volume      - Use software volume
                         (0x00000020): native-audio     - Only use native audio
formats
                         (0x00000040): native-video     - Only use native video
formats
                         (0x00000080): download         - Attempt progressive
download buffering
                         (0x00000100): buffering        - Buffer demuxed/parsed
data
                         (0x00000200): deinterlace      - Deinterlace video if
necessary
                         (0x00000400): soft-colorbalance - Use software color
balance
                         (0x00000800): force-filters    - Force audio/video
filter(s) to be applied
                         (0x00001000): force-sw-decoders - Force only software-
based decoders (no effect for playbin3)
```

vidéo-puce

```text
video-sink          : the video output element to use (NULL = default sink)
                      flags: readable, writable
                      Object of type "GstElement"
```

#### 4.3.5 codebin/uridecodebin3 {#435-uridecodebinuridecodebin3}

Autobranchez et décodez un URI sur un support brut. Exemple de pipelines

```text
gst-launch-1.0 uridecodebin uri=file:///oem/SampleVideo_1280x720_5mb.mp4 !
waylandsink
gst-launch-1.0 uridecodebin uri=file:///oem/SampleVideo_1280x720_5mb.mp4 name=d
d. ! waylandsink d. ! pulsesink
```

Propriétés uri

```text
uri                 : URI to decode
                      flags: readable, writable
                      String. Default: null
```

#### 4.3.6 Convertisseur vidéo {#436-videoconvert}

Convertit la vidéo d'un espace de couleur à un autre. Soutien RGA 2D accel. Différentes plateformes RGA ont différentes capacités, voir la fiche technique pour plus de détails. Enbale BR2_PREFER_ROCKCHIP_RGA dans menuconfig, et exportez GST_VIDEO_CONVERT_USE_RGA=1. Exemple de pipelines

```text
# uncomment these two variables in /etc/profile.d/gst.sh, or export manually
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
gst-launch-1.0 videotestsrc ! video/x-raw,format=NV12 ! videoconvert ! video/x-
raw,format=BGRA ! waylandsink
```

#### 4.3.7 Échelle vidéo {#437-videoscale}

Redimensionne la vidéo. Soutien RGA 2D accel. Différentes plateformes RGA ont différentes capacités, voir la fiche technique pour plus de détails. Enbale BR2_PREFER_ROCKCHIP_RGA dans menuconfig, et exportez GST_VIDEO_CONVERT_USE_RGA=1. Exemple de pipelines

```text
# uncomment these two variables in /etc/profile.d/gst.sh, or export manually
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
gst-launch-1.0 videotestsrc ! video/x-raw,width=640,height=320 ! videoscale !
video/x-raw,width=1280,height=720 ! waylandsink
```

#### 4.3.8 Tests vidéorc {#438-videotestsrc}

Crée un flux vidéo de test. Exemple de pipelines

```text
  # create a default stream
  gst-launch-1.0 videotestsrc ! xvimagesink
  # create a 1920x1080@NV12 stream
  gst-launch-1.0 videotestsrc ! "video/x-raw,width=1920,height=1080,format=
(string)NV12" ! xvimagesink
```

#### 4.3.9 Pinceau de xvimages {#439-xvimagesink}

Un vidéoink basé sur Xv. Exemple de pipelines

```text
gst-launch-1.0 videotestsrc ! xvimagesink
```

### 4,4 gst1-plugins-bonne {#44-gst1-plugins-good}

#### 4.4.1 v4l2src {#441-v4l2src}

Lit les images depuis un périphérique Video4Linux2. Exemple de pipelines

```text
gst-launch-1.0 v4l2src ! video/x-raw,width=1920,height=1080,format=NV12 !
waylandsink
```

Propriétés du périphérique

```text
device              : Device location
                      flags: readable, writable
                      String. Default: "/dev/video-camera0"
```

des types utilisés pour les essais de résistance à la traction

```text
min-buffers         : Override the driver's min buffers (0 means auto)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 64 Default: 0
```

NUM-buffers

```text
num-buffers         : Number of buffers to output before sending EOS (-1 =
unlimited)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

#### 4.4.2 rtspsrc {#442-rtspsrc}

Recevez les données via le réseau via RTSP (RFC 2326). Exemple de pipelines

```text
gst-launch-1.0 rtspsrc location=rtsp://192.168.1.105:8554/ ! rtph264depay !
h264parse ! mppvideodec ! waylandsink
```

Emplacement des propriétés

```text
location            : Location of the RTSP url to read
                      flags: readable, writable
                      String. Default: null
```

#### 4.4.3 Vidéoclips {#443-videoflip}

Flips et tourne la vidéo. Soutien RGA 2D accel. Différentes plateformes RGA ont différentes capacités, voir la fiche technique pour plus de détails. Enbale BR2_PREFER_ROCKCHIP_RGA dans menuconfig, et exportez GST_VIDEO_FLIP_USE_RGA=1. Exemple de pipelines

```text
# uncomment these two variables in /etc/profile.d/gst.sh, or export manually
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
gst-launch-1.0 videotestsrc ! videoflip video-direction=90r ! waylandsink
```

Propriétés vidéo-direction

```text
video-direction     : Video direction: rotation and flipping
                      flags: readable, writable, controllable, changeable in
NULL, READY, PAUSED or PLAYING state
                      Enum "GstVideoOrientationMethod" Default: 0, "identity"
                         (0): identity         - GST_VIDEO_ORIENTATION_IDENTITY
                         (1): 90r              - GST_VIDEO_ORIENTATION_90R
                         (2): 180              - GST_VIDEO_ORIENTATION_180
                         (3): 90l              - GST_VIDEO_ORIENTATION_90L
                         (4): horiz            - GST_VIDEO_ORIENTATION_HORIZ
                         (5): vert             - GST_VIDEO_ORIENTATION_VERT
                         (6): ul-lr            - GST_VIDEO_ORIENTATION_UL_LR
                         (7): ur-ll            - GST_VIDEO_ORIENTATION_UR_LL
                         (8): auto             - GST_VIDEO_ORIENTATION_AUTO
                         (9): custom           - GST_VIDEO_ORIENTATION_CUSTOM
```

### 4,5 gst1-plugins-mauvais {#45-gst1-plugins-bad}

#### 4.5.1 kmssink {#451-kmssink}

La vidéo coule en utilisant l'API de réglage du mode noyau Linux. Exemple de pipelines

```text
gst-launch-1.0 videotestsrc ! kmssink
```

Propriétés connecteur-id

```text
connector-id        : DRM connector id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

plein écran

```text
fullscreen          : Force showing fullscreen
                      flags: readable, writable
                      Boolean. Default: false
```

Adaptable à l'heure

```text
hdr-enable          : Enable HDR
                      flags: readable, writable
                      Boolean. Default: true
```

plan-id

```text
plane-id            : DRM plane id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

rendu-rectangle

```text
render-rectangle    : The render rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

synchronisation

```text
sync                : Sync on the clock
                      flags: readable, writable
                      Boolean. Default: true
```

mode synchronisation

```text
sync-mode           : Prefered frame syncing mode
                      flags: readable, writable
                      Enum "GstKMSSyncMode" Default: 0, "auto"
                         (0): auto             - Sync with page flip or vblank
event
                         (1): flip             - Sync with page flip event
                         (2): vblank           - Sync with vblank event
                         (3): none             - Ignore syncing
```

#### 4.5.2 Le puits de puits de drainage {#452-waylandsink}

Sortie à la surface de la route. Exemple de pipelines

```text
gst-launch-1.0 videotestsrc ! waylandsink
```

Propriétés en plein écran

```text
fullscreen          : Whether the surface should be made fullscreen
                      flags: readable, writable
                      Boolean. Default: false
```

couche

```text
layer               : Wayland window layer
                      flags: readable, writable
                      Enum "GstWlWindowLayer" Default: 1, "normal"
                         (0): top              - Top
                         (1): normal           - Normal
                         (2): bottom           - Bottom
```

rendu-rectangle

```text
render-rectangle    : The render rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

méthode de rotation

```text
rotate-method       : rotate method
                      flags: readable, writable
                      Enum "GstVideoOrientationMethod" Default: 0, "identity"
                         (0): identity         - GST_VIDEO_ORIENTATION_IDENTITY
                         (1): 90r              - GST_VIDEO_ORIENTATION_90R
                         (2): 180              - GST_VIDEO_ORIENTATION_180
                         (3): 90l              - GST_VIDEO_ORIENTATION_90L
                         (4): horiz            - GST_VIDEO_ORIENTATION_HORIZ
                         (5): vert             - GST_VIDEO_ORIENTATION_VERT
                         (6): ul-lr            - GST_VIDEO_ORIENTATION_UL_LR
                         (7): ur-ll            - GST_VIDEO_ORIENTATION_UR_LL
                         (8): auto             - GST_VIDEO_ORIENTATION_AUTO
                         (9): custom           - GST_VIDEO_ORIENTATION_CUSTOM
```

synchronisation

```text
sync                : Sync on the clock
                      flags: readable, writable
                      Boolean. Default: true
```

#### 4.5.3 écume de visualisation fps {#453-fpsdisplaysink}

Affiche le taux de trame et le taux de chute du vidéoink sous forme de superposition ou de texte sur stdout. Exemple de pipelines

```text
  # debug level TRACE(7) for avg-rate per second, debug level DEBUG(5) for
min/max rate.
  GST_DEBUG=fpsdisplaysink:7 gst-play-1.0 --flags=3 --videosink="fpsdisplaysink
video-sink=xvimagesink signal-fps-measurements=true text-overlay=false
sync=false"
```

Propriétés des mesures de signal-fps

```text
signal-fps-measurements: If the fps-measurements signal should be emitted.
                      flags: readable, writable
                      Boolean. Default: false
```

synchronisation

```text
sync                : Sync on the clock (if the internally used sink doesn't have
this property it will be ignored
                      flags: readable, writable
                      Boolean. Default: true
```

text-overlay

```text
text-overlay        : Whether to use text-overlay
                      flags: readable, writable
                      Boolean. Default: true
```

vidéo-puce

```text
video-sink          : Video sink to use (Must only be called on NULL state)
                      flags: readable, writable
                      Object of type "GstElement"
```

## 5. Plugins MPP Rockchip {#5-rockchip-mpp-plugins}

Les plugins de décodage/encode sont basés sur MPP, la classe de base du plugin de décodage est la classe GstVideoDecoder, la classe de base du plugin encode est la classe GstVideoEncoder. Le chemin du code source est &lt;SDK&gt;/external/gstreamer-rockchip/gst/rockchipmpp . Les formats en support du décodeur sont JPEG, MPEG, VP8, VP9, H264, H265 1 . Les formats en support pour l'encodeur sont JPEG, H264, H265, VP8.

### 5.1 gstmppdec {#51-gstmppdec}

Le chemin du code source est gstreamer-rockchip/gst/rockchipmpp, inclure mppvideodec, mppjpegdec, ce qui suit prendra mppvideodec comme exemple de description.

```text
gstreamer-rockchip/gst/rockchipmpp/
├── gstmppdec.c
├── gstmppdec.h
├── gstmppjpegdec.c
├── gstmppjpegdec.h
├── gstmppvideodec.c
├── gstmppvideodec.h
……
```

#### 5.1.1 Description des principales fonctions {#511-description-of-major-functions}

gst_mpp_dec_start: Créez MPP et Allocator. , gst_mpp_dec_set_format: Init le MPP, le type de codec de configuration et le format, configurer les propriétés telles que le mode rapide, Ignorer l'erreur.

gst_mpp_dec_handle_frame: Obtenez le paquet mpp de MPP par get_mpp_packet, envoyez-le à MPP par send_mpp_packet après avoir rempli toutes les données. gst_mpp_dec_loop: Obtenez le cadre décodé par poll_mpp_frame, et poussez vers le plugin suivant. gst_mpp_dec_rga_convert: Si les clients doivent faire une certaine opération comme convertir le format, tourner, échelle, crop, pousser au plugin suivant après toutes les opérations sont terminées par RGA 2 .

#### 5.1.2 Description des principales propriétés {#512-description-of-major-properties}

rotation : Angle de rotation, 0°, 90°, 180°, 270° sont avaliables. largeur : zéro pour aucune échelle. hauteur : zéro pour aucune échelle. crop-rectangle : Spécifié la plage de cultures par &lt;x, y, w, h&gt;, ce qui signifie commencer par le &lt;x, y&gt;, recadrage d'une image w*h vers le plugin suivant. Il convient de noter que l'échelle a une priorité plus élevée que le cultural, de sorte que les paramètres de culturalisation doivent être calculés en fonction de la largeur et de la hauteur de l'échelle, comme le montre la figure de la logique de transformation lorsqu'on spécifie rectangle-crop=«&lt;1920,2920,180&gt;' width=3840 height=1080 :

![Guide utilisateur de Rockchip Linux GStreamer](/docs/rockchip-linux-gstreamer/assets/en-p030-figure-01.webp)

bras-afbc: ARM Frame Buffer Compresse, désactivé par défaut, certaines plateformes telles que RK3399 ne supportent pas AFBC. Activez-le l'occupation de bande passante DDR peut être réduite, et l'efficacité de décodage de certaines puces sera grandement améliorée. format: Format de sortie. Si ce n'est pas 0-"auto", le format sera converti. mode rapide: Activer le mode rapide MPP. Par exemple, sur la plateforme RK3588, une partie du processus de décodage peut être parallèle pour améliorer l'efficacité du décodage. Enbaled par défaut. ignore-error: Ignorez l'erreur du décodeur MPP, forcez la sortie du cadre décodé. Activé par défaut.

### 5.2 gstmppenc {#52-gstmppenc}

Le chemin du code source est gstreamer-rockchip/gst/rockchipmpp, comprennent mpph264enc, mppvp8enc, mppjpegenc, etc. Ce qui suit prendra mpph264enc comme exemple pour la description.

```text
gstreamer-rockchip/gst/rockchipmpp/
├── gstmppenc.c
├── gstmppenc.h
├── gstmppjpegenc.c
├── gstmppjpegenc.h
├── gstmpph264enc.c
├── gstmpph264enc.h
……
```

#### 5.2.1 Description des principales fonctions {#521-description-of-major-functions}

gst_mpp_enc_start : Créer MPP, type de codec d'installation et format gst_mpp_enc_apply_properties : Configurer les propriétés telles que gop, bps. gst_mpp_enc_handle_frame : Obtenez le tampon du dernier plugin et stockez-le. gst_mpp_rga_convert : Si une opération telle que la rotation, échelle est dans le besoin, le complétera via RGA 3 avant de stocker le tampon. gst_mpp_enc_loop : Obtenez le cadre le plus ancien en file d'attente, envoyez-le à MPP par encode_put_frame , et récupérer le paquet par encode_get_packet , puis pousser le paquet au plugin suivant.

#### 5.2.2 Description des principales propriétés {#522-description-of-major-properties}

largeur: zéro pour aucune échelle. hauteur: zéro pour aucune échelle. rc-mode: mode de contrôle de débit bit, support VBR, CBR et Fixed QP. bps: Target bit rate, ignoré dans le mode Fixed QP. bps-max: Max bit rate, ignoré dans le mode Fixed QP. bps-min: Min bit rate, ignoré dans le mode Fixed QP. gop: Group Of Picture, l'intervalle de deux images I. 0 indique qu'il n'y a qu'un seul cadre, d'autres cadres sont des cadres P, 1 signifie que tous les cadres I, 2 signifie que la séquence est I P I P I P... . Gop est égal à framerate par défaut. niveau: Indique le paramètre level_idc dans le profil SPS: Indique le paramètre profile_idc dans la rotation SPS. rotation: Angle de rotation, 0°, 90°, 180°, 270° sont avaliables.

## 6. Variables d'environnement {#6-environment-variables}

Les variables d'environnement communes sont triées en /etc/profile.d/gst.sh. Pour des instructions détaillées, vous pouvez directement afficher les commentaires dans le script.

```text
# Convert to NV12(using RGA) when output format is NV12_10.
export GST_MPP_DEC_DISABLE_NV12_10=1
# Convert to NV12(using RGA) when output format is NV16_10.
export GST_MPP_DEC_DISABLE_NV16_10=1
# Convert to NV12(using RGA) when output format is not NV12.
export GST_MPP_VIDEODEC_DEFAULT_FORMAT=NV12
# Try to use ARM AFBC to get better performance, but not work for all sinks.
export GST_MPP_VIDEODEC_DEFAULT_ARM_AFBC=1
# Preferred formats for V4L2
export GST_V4L2_PREFERRED_FOURCC=NV12:YU12:NV16:YUY2
# Preferred formats for videoconvert
export GST_VIDEO_CONVERT_PREFERRED_FORMAT=NV12:NV16:I420:YUY2
# Max resolution for v4l2src
export GST_V4L2SRC_MAX_RESOLUTION=3840x2160
# Min buffers for V4L2 plugins
export GST_V4L2_MIN_BUFS=64
# Try RGA 2D accel in videoconvert, videoscale and videoflip.
# NOTE: Might not success, and might behave different from the official plugin.
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
...
```

## 7. Exemples de commandes {#7-command-examples}

### 7.1 Lecture vidéo {#71-video-playback}

```text
gst-play-1.0 --flags=3 --videosink="fpsdisplaysink video-sink=xvimagesink signal-
fps-measurements=true text-overlay=false sync=false" --audiosink="alsasink
device=hw:0,0" test.mp4
```

### 7.2 Lecture vidéo multiple {#72-multiple-video-playback}

```text
# Use the render-rectangle of waylandsink for different rendering positions
gst-launch-1.0 filesrc location=/usr/local/test.mp4 ! parsebin ! mppvideodec !
waylandsink render-rectangle='<0,0,400,400>' &
gst-launch-1.0 filesrc location=/usr/local/test.mp4 ! parsebin ! mppvideodec !
waylandsink render-rectangle='<0,500,400,400>' &
gst-launch-1.0 filesrc location=/usr/local/test.mp4 ! parsebin ! mppvideodec !
waylandsink render-rectangle='<0,1000,400,400>' &
```

### 7.3 Encoder et prévisualiser {#73-encode-and-preview}

Utilisez le plugin tee, copiez les données de capture de caméra, la première façon d'envoyer à mpph264enc pour l'encodage, puis enregistrez dans le fichier par filesink, la seconde manière d'envoyer à autovideosink pour le rendu d'affichage. Il faut noter que ajouter le plugin de file d'attente après le plugin tee, qui peut tamponner les données, éviter le blocage du flux.

```text
gst-launch-1.0 v4l2src ! 'video/x-raw,format=NV12' ! tee name=tv ! queue !
mpph264enc ! 'video/x-h264' ! h264parse ! 'video/x-h264' ! filesink
location=/data/out.h264 tv. ! queue ! autovideosink
```

### 7.4 Découper le flux {#74-split-stream}

Certains plugins tels que qtdemux, ne généreront pas seulement un pad source, tels que les pads audio, les pads vidéo, les pads sous-titres. Vous pouvez appeler le plugin, puis obtenir le flux cible. Comme exemple suivant, nommé qtdemux à qt, alors qt.audio_0 est le premier flux audio, qt.video_0 est le premier flux vidéo, enregistrant ces deux flux dans des fichiers différents. Et le plugin de file d'attente est également nécessaire. Les différents plugins ont un style de nom différent pour leurs pads, vous pouvez le vérifier via la commande gst-inspect, ou utiliser directement comme qt. ! file d'attente ! mppvideodec dans votre pipeline, le cadre gstreamer négociera les capsules avec le prochain plugin.

```text
gst-launch-1.0 filesrc location=test.mp4 ! qtdemux name=qt qt.audio_0 ! queue !
filesink location=audio.bin qt.video_0 ! queue ! filesink location=video.bin
```

## 8. AFBC {#8-afbc}

AFBC est synonyme de compression du tampon ARM Frame, qui est un format de compression utilisé pour économiser la bande passante. Actuellement, les formats d'encodage de l'AFBC pris en charge par le plugin mppvideodec sont: H264, H265, VP9, et les formats de couleur pris en charge sont NV12, NV12 10bit, NV16. La voie à suivre pour ouvrir est la suivante :

```text
# Enable global AFBC，applicable to situations where mppvideodec cannot be
directly operated using some command like gst-play-1.0
export GST_MPP_VIDEODEC_DEFAULT_ARM_AFBC=1
# Enable afbc for current pipeline
gst-launch-1.0 filesrc location=/test.mp4 ! parsebin ! mppvideodec arm-afbc=true
! waylandsink
```

Le support waylandsink et xvimagesink rendu format AFBC, ou en utilisant kmssink/rkximagessink plan de cluster spécifié pour l'affichage, cette méthode nécessite un plan exclusif. Les exemples sont les suivants :

```text
# GST_DEBUG=*mpp*:4 enable the log of mpp plugin, you can use the log to check if
the AFBC is enabled successfully, if "AFBC" is not printed, it may be
unsuccessfully opened or the format does not in support
GST_DEBUG=*mpp*:4 gst-play-1.0 --flags=3 --videosink=waylandsink test.mp4
GST_DEBUG=*mpp*:4 gst-play-1.0 --flags=3 --videosink="kmssink plane-id=101"
...
0:00:00.256819945 29143   0x7f70008700 INFO                  mppdec
gstmppdec.c:465:gst_mpp_dec_apply_info_change:<mppvideodec0> applying NV12(AFBC)
1920x1080 (1920x1104)
...
```

### 8.1 AFBC sauvegarde les données décodées {#81-afbc-dump-the-decoded-data}

Si vous voulez vérifier si les données décodées du matériel sont correctes dans GStreamer, vous pouvez les supprimer (habituellement NV12 et autres images de format) de la manière suivante :

1. Activer la fonction de journal MPP

```text
export mpp_debug=0x400
```

Ensuite, il y aura des données décodées du dump propre de MPP dans le répertoire /data. C'est la fonction de débogage du dump qui vient avec MPP. La décharge n'est pas prise en charge lorsque AFBC est activé; lorsque AFBC n'est pas activé, les données sous-évaluées sont généralement au format NV12, qui peut être visionné en utilisant le lecteur brut (ou d'autres lecteurs de données brutes).

2. Utilisez le fichier de fichier de GStreamer dump pour les données décodées. Cette méthode supporte le dump, que l'AFBC soit activé ou non. L'utilisation est la suivante:

```text
gst-launch-1.0 uridecodebin uri=file://xxx ! filesink location=xxx.yuv
```

Les données AFBC décodées sont dans le fichier xxx.yuv. Comme AFBC est activé, l'image du sous-ensemble doit être décompressée avant de pouvoir être visionnée en utilisant le lecteur brut (ou d'autres lecteurs de données bruts). La commande de décompression (le logiciel de décompression afbcDec doit être obtenu auprès de la personne responsable concernée):

```text
./afbcDec filename w h format afbcmode
#eg: ./afbcDec 178_Surfa_id-26_1088x1824_z-0.bin 1088 1824 0 1
# 0=RGBA,1=NV12,2=RGB888, afbcmode 0=afbc, 1=afbc|YTR
```

La sortie de format d'image par afbcDec est ARGB. Si vous voulez vérifier si chaque image de la vidéo est correcte, vous devez également diviser le fichier rejeté par filesink en images : car le logiciel de décompression ci-dessus ne peut transférer qu'une seule image de données, mais toutes les images de la vidéo sous-évaluée sont dans le même fichier. Un exemple de division des cadres est le suivant:

```text
# GST_DEBUG view the size of each frame
GST_DEBUG=filesink:6 gst-launch-1.0 uridecodebin uri=file://xxx ! filesink
location=xxx.yuv

0:00:01.224149631 14266   0x7f7c00ab00 DEBUG  filesink
gstfilesink.c:769:gst_file_sink_flush_buffer:<filesink0> Flushing out buffer of
size 1390080
# Use the split command to split frames
split -b 1390080 -a 5 -d  xxx.yuv dump_frame
```

## 9. Sous-titre {#9-subtitle}

Lorsque les sous-titres sont activés, il y aura des lags. Habituellement, la synthèse de sous-titres nécessite l'interception de certaines images de la vidéo et leur conversion en RGB, puis synthétise les sous-titres et les convertit ensuite au format source avant de les envoyer pour affichage. Autrement dit, le décodage nécessite aussi un temps de synthèse des sous-titres, ce qui entraîne une baisse du taux global d'encadrement. Utilisez la commande gst-play-1.0 pour tester et les sous-titres peuvent être désactivés avec --flags=3 . Les sous-titres devraient être mis en œuvre indépendamment de la couche vidéo en utilisant des cadres tels que QT.

## 10. Affectation des calques {#10-layers-assignment}

Lors de l'utilisation de rkximagessink ou kmssink, il est nécessaire d'avoir une couche matérielle exclusive, et le plug-in trouvera automatiquement la couche à jouer, mais la couche trouvée automatiquement peut ne pas répondre aux exigences, vous devez donc spécifier manuellement la couche, la manière est la suivante:

```text
gst-play-1.0 --flags=3 test.mp4 --videosink="kmssink plane-id=117"
```

Le 117 est l'ID de la couche cible, qui peut être confirmé par le noeud /sys/kernel/debug/dri/0/state. Vous pouvez utiliser la commande suivante pour lister tous les calques :

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/state | grep "plane\["
plane[57]: Smart1-win0
plane[71]: Cluster1-win0
plane[87]: Smart0-win0
plane[101]: Cluster0-win0
plane[117]: Esmart1-win0
plane[131]: Esmart0-win0
# You can also use cat /sys/kernel/debug/dri/0/state directly to list complete
information
```

Le plan[xx] est le plan-id. Habituellement, différents calques prennent en charge différents formats. Par exemple, Cluster supporte AFBC, mais Emart ne supporte pas AFBC. Veuillez consulter la fiche technique ou la MLT pour plus de détails. Si le nœud n'existe pas, vous pouvez le lister avec modetest -p.

## 11. Analyse du pipeline de Gstreamer {#11-analyzing-gstreamer-pipeline}

Gstreamer fournit un moyen de décharger l'état du pipeline pour les fichiers point pour analyse. Les commandes sont les suivantes :

```text
# Execute thess cmds in DUT
# Enable dump dot files
$ export GST_DEBUG_DUMP_DOT_DIR=/tmp
# Run your tests
$ gst-play-1.0 test.mp4
# Check if the dot files are dumped successfully
$ ls -alF /tmp/*.dot
-rw-rw-r-- 1 root root 49141 1  16 10:35 /tmp/0.00.00.385340438-gst-play.async-
done.dot
# Execute thess cmds in PC
$ adb pull /tmp/0.00.00.385340438-gst-play.async-done.dot .
$ dot 0.00.00.385340438-gst-play.async-done.dot -Tpng > out.png
```

Le fichier out.png montrera l'état général du pipeline de gstreamer. Il peut y avoir plusieurs fichiers point pour pipeline à différents moments dans le répertoire de points, qui peuvent être convertis un par un pour l'analyse. Le point de commande est situé dans le paquet graphiviz, le lien de téléchargement est https://www.graphviz.or g/download/.

## 12. Le Conseil de sécurité FAQ {#12-faq}

### 12.1 Il n'y a pas de retard lors de la lecture de 4K 30FPS, mais il y a un retard lors de la lecture de 4K 60FPS {#121-there-is-no-lagging-when-playing-4k-30fps-but-there-is-lagging-when-playing-4k-60fps}

En raison de la charge du système, de la bande passante DDR et d'autres problèmes, 4K 60FPS peut ne pas être atteint. Vous pouvez essayer d'activer AFBC, consultez le chapitre AFBC. De plus, la fonction de synchronisation des sous-titres et de l'évier peut être désactivée, comme gst-play-1.0 test.mp4 --flags=3 -- videosink=Waylandsink sync=false" , lorsque le taux d'image ne peut pas atteindre 60FPS, l'activation de la synchronisation causera que les chronomètres d'image vidéo ne s'alignent pas avec les horloges entraînant une chute évidente du cadre.

### 12.2 Il y a relativement peu de temps pour jouer certaines sources, et l'utilisation du CPU est très élevée {#122-there-is-relatively-lagging-when-playing-some-sources-and-the-cpu-usage-is-very-high}

Actuellement, le décodage dur prend en charge H264, H265, VP8, VP9, MPEG. Vous pouvez activer DEBUG par echo 0x100 &gt; /sys/module/rk_vcodec/parameters/mpp_dev_debug pour voir si le port série ou dmesg a décodé l'impression. Sinon, il peut s'agir d'un format non supporté par le code dur.

### 12.3 Certaines sources ne peuvent pas être jouées, LOG est en retard et le progrès n'est pas imprimé ou le progrès est toujours 0 {#123-some-sources-cannot-be-played-log-is-lagging-and-the-progress-is-not-printed-or-the-progress-is-always-0}

Vous pouvez essayer d'utiliser playbin3, comme gst-play-1.0 --flags=3 --use-playbin3 test.mp4 .

### 12.4 Flickering lors de la lecture de la vidéo 4K après AFBC est allumé {#124-flickering-when-playing-4k-video-after-afbc-is-turned-on}

Assurez-vous d'abord d'activer le mode de performance, `echo performance | tee $(find /sys/ -name *governor)` . Ensuite, confirmez s'il y a une mise à l'échelle évidente dans la direction verticale, comme l'utilisation de l'écran vertical pour lire la vidéo horizontale, dans ce cas, la performance AFBC n'est pas aussi bonne que la performance non-AFBC.

### 12.5 Jouer avec des images mais pas de son {#125-play-with-pictures-but-no-sound}

Vous pouvez spécifier manuellement l'audiosink, comme gst-play-1.0 --flags=3 test.mp4 -- audiosink="alsasink device=hw:0,0" . Il est recommandé de s'assurer qu'il peut fonctionner en utilisant des outils de test de base tels que aplay, puis utiliser gstreamer pour tester.

### 12.6 Lors de l'exécution de la commande de décompression afbcDec, une erreur est signalée : la bibliothèque libgraphic_lsf.so manque {#126-when-running-the-decompression-command-afbcdec-an-error-is-reported-the-library-libgraphic_lsfso-is-missing}

Trouvez la personne responsable pour obtenir libgraphic_lsf.so, et poussez la bibliothèque libgraphic_lsf.so manquante vers le répertoire /usr/lib/.

### 12.7 cadre v4l2src décroché {#127-v4l2src-frame-droped}

1. Activer le mode de performance, `echo performance | tee $(find /sys/ -name *governor)`

2. Utilisez v4l2-ctl pour la mesure fps, la commande est v4l2-ctl -d /dev/video0 --set-fmt- video=width=1920,hight=1080,pixelformat=NV12 --stream-mmap=3 --stream-skip=1 -- stream-poll , le noeud /dev/video0 et le format doivent être modifiés au besoin.

3. Si le résultat de la mesure de v4l2-ctl fps est comme prévu, mais le résultat du plug-in v4l2src n'est pas, vous pouvez essayer la propétété min-buffers de v4l2src, gst-launch-1.0 v4l2src min- buffers=64 ! video/x-raw,width=1920,hight=1080,format=NV12 ! waylandsink .

4. Essayez d'utiliser le plug-in de la file d'attente :

```text
# min-threshold-time in ns, it is 5s here
gst-launch-1.0 v4l2src ! queue max-size-buffers=0 max-size-time=0 max-size-
bytes=0 min-threshold-time=5000000000 ! autovideosink
```

5. Essayez de spécifier le ts-offset pour videoink :

```text
# ts-offset in ns, it is 0.5s here
gst-launch-1.0 v4l2src ! queue max-size-bytes=1000000000 max-size-buffers=0 max-
size-time=0 ! autovideosink ts-offset=500000000
```

6. Forcer l'activation de la copie tampon v4l2src :

```text
gst1-plugins-good $ git diff
diff --git a/sys/v4l2/gstv4l2object.c b/sys/v4l2/gstv4l2object.c
index 2fb9091b..efa94561 100644
@@ -4792,6 +4794,7 @@ gst_v4l2_object_decide_allocation (GstV4l2Object * obj,
GstQuery * query)
  /* We can't share our own pool, if it exceed V4L2 capacity */
  if (min + obj->min_buffers + 1 > VIDEO_MAX_FRAME)
    can_share_own_pool = FALSE;
+  can_share_own_pool = FALSE;

  /* select a pool */
  switch (obj->mode) {
```

### 12.8 Les négociations sur les v4l2src ont échoué {#128-v4l2src-negotiation-failed}

v4l2-ctl -d /dev/video0 --list-formats-ext liste tous les formats et la résolution, le noeud /dev/video0 doit être modifié au besoin. Si la caméra prend en charge la sortie YUV(comme NV12, NV16),RGB(comme BGRA, BGRx), vous pouvez utiliser videosink, vidéoencoder pour gérer la sortie de l'appareil photo. Si la sortie JPEG prend en charge la caméra, vous devriez utiliser mppjpegdec pour décoder la sortie de l'appareil photo en premier. Si la sortie de l'appareil ne correspond pas au format supporté par le plug-in ultérieur, vous pouvez ajouter le plug-in vidéoconverti entre les deux plug-ins pour la conversion du format.

### 12.9 v4l2src avec HDMIIN {#129-v4l2src-with-hdmiin}

Le plug-in v4l2src est habituellement utilisé pour lire les données de flux HDMIIN (ou HDMIRX). L'utilisation est la même que celle de la caméra. Vous pouvez trouver le nœud hdmirx par grep '' /sys/class/video4linux/*/name .

### 12.10 v4l2src ne peut pas attraper le cadre au-dessus de 4K {#1210-v4l2src-cannot-catch-frame-over-4k}

Il a été limité dans le script, éditer /etc/profile.d/gst.sh, modifier l'export GST_V4L2SRC_MAX_RESOLUTION=3840x2160 . Le fichier original dans buildroot est &lt;SDK&gt;/buildroot/package/gstreamer1/gstremaer1/gst.sh , en debian est &lt;SDK&gt;/debian/overlay/etc/profile.d/gst.sh .

1. Seuls les formats supportés par le plug-in sont listés ici. Veuillez vérifier la fiche technique pertinente si la puce spécifique la supporte.

2. Actuellement, certaines plateformes telles que RK3588, la fonction RGA est anormale, il n'est donc pas recommandé de l'utiliser.

3. Actuellement, certaines plateformes telles que RK3588, la fonction RGA est anormale, il n'est donc pas recommandé de l'utiliser.

## Rapprochement des sources et ajouts de base chinois {#source-reconciliation-and-chinese-baseline-additions}

- Configuration buildroot différente : Chinese spécifie `<SDK>/buildroot/configs/rockchip/multimedia/gst/`; Anglais spécifie `<SDK>/buildroot/configs/rockchip/*_gst.config` et ajoute `BR2_PACKAGE_GSTREAMER1_18` / `BR2_PACKAGE_GSTREAMER1_20`. Vérifiez l'arbre SDK réel. Selon le chinois, les correctifs Debian peuvent être obtenus auprès des développeurs par l'intermédiaire de canaux tels que Redmine.
- Chinois distingue Source, Filtre et Peau. Le noyau fournit des classes de base et des définitions d'éléments avec presque aucun traitement multimédia; plugins effectuer ce traitement. La source note que le nouvel arbre GitLab combine les bibliothèques de base et de plugin comme sous-projets.
- Le chapitre 5 chinois énumère également AV1, que le chapitre 4 anglais énumère aussi, mais le chapitre 5 anglais omet. Le support réel de la puce nécessite sa fiche technique. Chinese spécifie `gop=-1` par défaut : dérivez GOP du taux d'image, donnant une image I par seconde. La rotation du décoder est par défaut de 0°, largeur/hauteur à 0, et le format de sortie à 0/auto.
- L'encodeur `arm-afbc` doit être activé lorsque l'entrée en amont est compressée par AFBC. `bps`, `bps-max`, `bps-min` sont le débit résultant et ses limites; `qp-init` et JPEG `q-factor` affectent la qualité et le débit. La largeur/hauteur de l'encodeur décrit les dimensions d'entrée; un défaut de concordance invoque une échelle RGA et la rotation affecte le tampon d'entrée. Largeur/hauteur/format de décoder spécifiez les dimensions/format de sortie. AFBC réduit la bande passante et peut être consommé par des modules capables comme VOP.
- `kmssrc dma-feature` produit des tampons DMA, alors que la description de propriété du décodeur chinois indique des tampons DMA d'entrée. `framerate-limit` plafonne le taux; `num-buffers` émet des EOS après le nombre demandé. `sync-fb` suit les flips FB et `sync-vblank` suit vblank. Le décodeur `crop-rectangle` sélectionne la culture; `fast-mode` améliore les plateformes/formats pris en charge; `ignore-error` ignore les erreurs rapportées par MPP.
- Pour une entrée YUV brute à un encodeur, `filesrc blocksize` doit correspondre à la taille du cadre : la 4096 par défaut est généralement plus petite qu'un cadre et peut causer une erreur d'encodeur. `location` accepte un chemin absolu ou relatif; `num-buffers` limite le nombre de trames. `filesink blocksize` est la taille du bloc/image et `location` est le chemin de sauvegarde. `fakesink` rejette toutes les données et peut être utilisé pour désactiver l'audio.
- `appsrc` importe des données externes, par exemple après qu'une application déchiffre un flux chiffré privé. `appsink` exporte des données, par exemple des cadres décodés pour le traitement d'algorithmes. Il s'agit principalement d'interfaces de codage plutôt que d'éléments de ligne de commande autonomes utiles. Ils peuvent être jumelés : extraire avec appsink, traiter, puis réinsérer avec appsrc. Des exemples sont dans `gst-plugins-base-<version>/tests/examples/app/`.
- `decodebin` sélectionne les décodeurs et crée des chemins séparés pour l'audio, la vidéo et les sous-titres lorsque présents. `playbin` intègre la décodeur et choisit automatiquement les éviers appropriés. `uridecodebin` intègre la décodeur et sélectionne une source de l'URI. Listes chinoises `file://`, `rtps://`, `http://`; `rtps://` est conservé comme orthographe source, à vérifier par rapport à l'URI RTSP prévu.
- `audio-sink` sélectionne par exemple l'alsasink ou le pulvérisateur; `video-sink` sélectionne par exemple waylandsink ou kmssink; `flags` contrôle quels supports sont rendus. `videotestsrc` génère différents formats et résolutions. Chinois décrit xvimagessink et waylandsink comme une sortie composée de GPU; kmssink nécessite un plan matériel exclusif. Certaines plateformes n'ont pas de RGA : consultez la fiche technique avant d'activer l'accélération.
- `v4l2src device` sélectionne le nœud, `min-buffers` définit le tampon minimal du pilote et `num-buffers` limite les cadres de sortie. `rtspsrc location` est l'URL du flux. `video-direction` définit l'orientation. Sink `connector-id`, `plane-id`, `render-rectangle`, `fullscreen`, `hdr-enable`, `sync-mode`, `layer`, `rotate-method` et `sync` select connecteur, plan, région de sortie, plein écran, HDR, mode synchronisation de cadre, couche de cumul, rotation et synchronisation d'horloge respectivement. `signal-fps-measurements` permet le signal de mesure; `text-overlay` superpose le taux; `fpsdisplaysink video-sink` choisit le récepteur réel et lui transmet les images.
- Les avertissements RGA décrivent la version source fournie, et non la validation actuelle de tous les SDK. Le chemin `gstremaer1/gst.sh` conserve l'orthographe source. Chinese utilise `mppvidedec` une fois où l'anglais utilise `mppvideodec`; vérifier les identifiants par rapport au SDK. Les enroulements de ligne PDF dans les blocs de commande ne sont pas des limites d'exécution du shell.

{% endraw %}
