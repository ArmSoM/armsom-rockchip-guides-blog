---
title: 'Rockchip RMSL Linux: Flux de profondeur, API, décodage et affichage'
description: 'Rockchip RMSL Linux: Flux de profondeur, API, Décodage et Affichage · V1.0.1'
excerpt: 'Rockchip RMSL Linux: Flux de profondeur, API, décodage et affichage'
translation_key: 184-rockchip-linux-rmsl
slug: 184-rockchip-linux-rmsl
lang: fr
date: '2026-10-24'
category: camera
tags:
- ArmSoM
- Rockchip
- RMSL
- Appareil photo
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}



Référence de la plateforme : le fournisseur V1.0.1 (RK-KF-YF-355) décrit les interfaces d'utilisation et de développement de RMSL dans le SDK Linux. Cette caméra 3D à lumière structurée intègre un projecteur de 30 K, une caméra RGB 5 mégapixels, une caméra IR 1 mégapixel et un éclairage IR, pour le paiement, le contrôle d'accès, la reconnaissance gestuelle/corps et la modélisation 3D haute précision. Les cartes ArmSoM, les noyaux et les BSP spécifiques ne sont pas vérifiés; vérifiez la puissance USB, les dépendances et les nœuds de périphérique. La performance est des données d'exemple de fournisseur, pas des mesures ArmSoM; aucune commande n'a été exécutée. ZH utilise des chiffres chinois; EN/RU/DE utilise des chiffres anglais.



[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)



<!-- en PDF p.4; unit 0 -->

## 1. Introduction à l'interface du module RMSL {#1-introduction-to-rmsl-module-interface}

<!-- en PDF p.4; unit 1 -->

### 1.1 Aperçu {#11-overview}

<!-- en PDF p.4; unit 2 -->

Le module RMSL Rockchip est un périphérique USB, il y a trois sorties en même temps : Profondeur, RGB et IR. Profondeur sortie Données YUYV, RGB et IR sortie Données MJPG.

<!-- en PDF p.4; unit 3 -->

| Vidéo | Max. - Je suis désolé. Résolution | Formater | Fréquence d'images | Descriptif |
| --- | --- | --- | --- | --- |
| Profondeur | 640x480 | YUYV | 15fps | Image de disparité de sortie, qui peut être convertie en image de profondeur ou image de nuage point selon l'algorithme |
| RGB | 1920x1080 | MJPG | 30fps | Sortie image RGB, qui peut être décodé au format NV12 |
| IR | 640x480 | MJPG | 15fps | Image infrarouge de sortie, qui peut être décodé au format NV12 |

<!-- en PDF p.4; unit 4 -->

### 1.2 Module RMSL {#12-rmsl-module}

<!-- en PDF p.4; unit 5 -->

Le numéro de modèle de RK RMSL peut être obtenu à partir du numéro SN. Les modèles de lumière structurés RK actuellement pris en charge sont les suivants:

<!-- en PDF p.4; unit 6 -->

| Modèle | Correspondant SN No. | Interface |
| --- | --- | --- |
| RMSL201-1301 | Les données sont disponibles sur le site internet de l'Agence. | USB |

<!-- en PDF p.4; unit 7 -->

### 1.3 Configurations dans Buildroot {#13-configurations-in-buildroot}

<!-- en PDF p.4; unit 8 -->

Dans le SDK Linux Buildroot, les interfaces de développement et les démos de référence sont situées dans le répertoire app/demo/rmsl. La version de sortie par défaut de SDK ne construira pas le programme. Vous devez activer la configuration de buildroot BR2_PACKAGE_APP_DEMO_RMSL pour activer le bâtiment. Les paquets d'applications suivants sur lesquels ce programme dépend devraient également être activés : BR2_PACKAGE_CAMERA_ENGINE_RKISP, utilisé pour obtenir le flux de données V4L2 BR2_PACKAGE_MPP, utilisé pour décoder MJPG BR2_PACKAGE_LINUX_RGA, utilisé pour traiter les données YUV pour afficher BR2_PACKAGE_LIBDRM, utilisé pour afficher à l'écran (facultatif) Note : S'il n'y a pas de commutateur macro ou de code démo rmsl, Veuillez mettre à jour le dernier SDK ou l'obtenir du dépôt github.

<!-- en PDF p.5; unit 9 -->

externe/camera_engine_rkisp/ doit être mis à jour pour 86dc5bf1 applications: rkisp_api: ajouter les supports de caméra USB . Si le SDK n'est pas mis à jour à la dernière version, il peut être obtenu par l'intermédiaire du dépôt github.

<!-- en PDF p.5; unit 10 -->

### 1.4 Construire et exécuter {#14-build-and-run}

<!-- en PDF p.5; unit 11 -->

Entrez le répertoire SDK, créez les modules avec la commande suivante:

<!-- en PDF p.5; unit 12 -->

```text
# make app_demo
```

<!-- en PDF p.5; unit 13 -->

Veuillez consulter la commande suivante lorsque vous avez besoin de reconstruire :

<!-- en PDF p.5; unit 14 -->

```text
# make app_demo-dirclean
# make app_demo
```

<!-- en PDF p.5; unit 15 -->

Après la finalisation du bâtiment, deux binaires exécutables rmsl_linux_demo et rmsl_tool seront générés.

<!-- en PDF p.5; unit 16 -->

```text
# ls -1 /usr/bin/rmsl*
/usr/bin/rmsl_linux_demo
/usr/bin/rmsl_tool
```

<!-- en PDF p.5; unit 17 -->

En raison du grand nombre de dépendances, il est recommandé de faire une construction propre après la section 1.3. En reliant le module RMSL, le rmsl_tool peut afficher les informations de l'appareil. Obtenez des informations sur le noeud de l'appareil

<!-- en PDF p.5; unit 18 -->

```text
# rmsl_tool --list_devices
Device /dev/video6 info:
      usb interface: UVC DEPTH
        driver name: uvcvideo
          card type: RV1108
           bus_info: usb-ff340000.usb-1
Device /dev/video8 info:
      usb interface: UVC RGB
        driver name: uvcvideo
          card type: RV1108
           bus_info: usb-ff340000.usb-1
Device /dev/video10 info:
      usb interface: UVC IR
        driver name: uvcvideo
          card type: RV1108
           bus_info: usb-ff340000.usb-1
```

<!-- en PDF p.5; unit 19 -->

Note: Il y a trois nœuds de périphérique vidéo /dev/video6, /dev/video8, /dev/video10, ce sont respectivement des périphériques DEPTH, RGB, IR. Il affiche également d'autres informations telles que le nœud USB, les informations sur le pilote Rechercher le numéro SN et la version logicielle de la RMSL:

<!-- en PDF p.6; unit 20 -->

```text
# rmsl_tool --get_sn --get_version --device /dev/video6
SN: R2011301200801448
Version: 2.2.0
```

<!-- en PDF p.6; unit 21 -->

L'appareil doit être initialisé avant d'obtenir le flux de données:

<!-- en PDF p.6; unit 22 -->

```text
# rmsl_tool --init --device /dev/video6
```

<!-- en PDF p.6; unit 23 -->

Le dispositif doit être désinitialisé après avoir mis fin au flux de données:

<!-- en PDF p.6; unit 24 -->

```text
# rmsl_tool --deinit --device /dev/video6
```

<!-- en PDF p.6; unit 25 -->

Après avoir terminé le flux de données, vous pouvez également réinitialiser le périphérique

<!-- en PDF p.6; unit 26 -->

```text
# rmsl_tool --reset --device /dev/video6
```

<!-- en PDF p.6; unit 27 -->

Une fois la LMR initialisée, certains outils open source tels que v4l2-ctl et vlc sont en mesure d'obtenir le flux de données, mais vous devez prêter attention au format et à la taille du flux de données. Un autre outil rmsl_linux_demo fourni dans la démo rmsl est utilisé pour démontrer l'utilisation complète, y compris init: get data stream, decode, deinit, display et autres fonctions. Comme le rmsl_linux_demo a correctement initialisé le RMSL, il n'est pas nécessaire d'utiliser le rmsl_tool pour effectuer l'initialisation en premier. L'aide d'utilisation de rmsl_linux_demo:

<!-- en PDF p.6; unit 28 -->

```text
# rmsl_linux_demo --help
Usage of rmsl_linux_demo:
To display and/or save decode frames to files:
 --screen-width,   screen width,  required if need display
 --screen-height,  screen height, required if need display
 --no-display,     disable display, by default it's enabled
 --save-ir-to,     path to save IR    decoded frames in NV12
 --save-depth-to,  path to save DEPTH decoded frames with bpp = 16
 --save-rgb-to,    path to save RGB   decoded frames in NV12
```

<!-- en PDF p.6; unit 29 -->

Comme indiqué ci-dessus, rmsl_linux_demo fournit la fonction d'obtenir le flux de données, de l'enregistrer comme un fichier, et de l'afficher sur l'écran. La fonction d'affichage est activée par défaut, si vous n'avez pas besoin d'affichage, utilisez le paramètre --no-display pour désactiver. Affiche l'image à l'écran :

<!-- en PDF p.6; unit 30 -->

```text
# rmsl_linux_demo --screen-width 1536 --screen-height 2048

UVC DEPTH: /dev/video5: draw in (0, 480)[640 x 480]
UVC RGB: /dev/video7: draw in (320, 0)[640 x 480]
UVC IR: /dev/video9: draw in (640, 480)[640 x 480]
```

<!-- en PDF p.7; unit 31 -->

![LMR · en PDF p.7](/docs/rockchip-linux-rmsl/assets/en-p007-figure-01.webp)

<!-- en PDF p.7; unit 32 -->

Les images ci-dessus montrent trois images sur l'écran RK3288 (1536x2048), de haut en bas et de gauche à droite, elles sont respectivement RGB, DEPTH, IR. La taille est la 640x480, dans laquelle l'image de profondeur affiche directement l'image de disparité au format RGB565. Ne pas afficher l'image, mais enregistrer le cadre après décodage

<!-- en PDF p.7; unit 33 -->

```text
# rmsl_linux_demo --no-display \
                  --save-ir-to    /tmp/ir.bin  \
                  --save-rgb-to   /tmp/rgb.bin \
                  --save-depth-to /tmp/depth.bin
```

<!-- en PDF p.7; unit 34 -->

Dans l'exemple ci-dessus, la fonction d'affichage est désactivée et les trois données de cadre sont enregistrées dans des fichiers. ir.bin, sauvegardez les données de cadre 640x480 NV12 rgb.bin, sauvegardez les données de cadre 640x480 NV12 depth.bin, sauvez les données de profondeur 640x480, 2 octets par pixel Dans les trois exemples ci-dessus, la taille du flux de données est de 640 * 480 par défaut, mais l'appareil RGB peut supporter la sortie 1080p. YUVPlayer (environnement de fenêtres) ou mplayer (environnement de Linux) peut être utilisé pour afficher les fichiers capturés lorsqu'ils sont sur un PC. et veuillez consulter les commandes suivantes pour l'utilisation de mplayer.

<!-- en PDF p.7; unit 35 -->

```text
# mplayer /tmp/ir.bin -loop 0 -demuxer rawvideo -fps 15 \
    -rawvideo w=640:h=480:size=$((640*480*3/2)):format=nv12

# mplayer /tmp/rgb.bin -loop 0 -demuxer rawvideo -fps 15 \
    -rawvideo w=640:h=480:size=$((640*480*3/2)):format=nv12

# mplayer /tmp/depth.bin -loop 0 -demuxer rawvideo -fps 15 \
    -rawvideo w=640:h=480:size=$((640*480*2)):format=rgb16
```

<!-- en PDF p.8; unit 36 -->

## 2. Introduction du code de démonstration {#2-demo-code-introduction}

<!-- en PDF p.8; unit 37 -->

Le code source est situé dans le répertoire app/demo/rmsl/, qui contient les paramètres RMSL, l'interface de requête, l'obtention du flux de données et le décodage et les fonctions d'affichage.

<!-- en PDF p.8; unit 38 -->

```text
# tree app/demo/rmsl/
app/demo/rmsl/
├── CMakeLists.txt
├── main.c              # main of rmsl_linux_demo
├── rkdrm_display.c     # use DRM to display directly on Overlay Plane of
Rockchip devices
├── rkdrm_display.h
├── rmsl_api.h          # RMSL API Definition
├── rmsl_ctrl.c         # Implementation of rmsl control, query and other
routines
├── rmsl_depth.c        # Implementation of depth image conversion
├── rmsl_tool.c         # The rmsl_tool source code
├── vpu_decode.c        # vpu jpeg hardware decoding interface
└── vpu_decode.h
```

<!-- en PDF p.8; unit 39 -->

### 2.1 Interface de contrôle RMSL {#21-rmsl-control-interface}

<!-- en PDF p.8; unit 40 -->

Obtenez la version :

<!-- en PDF p.8; unit 41 -->

```text
int rmsl_get_version(int fd, char *ver, int size);
```

<!-- en PDF p.8; unit 42 -->

Explication de chaque paramètre : fd, le descripteur du fichier du noeud /dev/video ver, la taille du numéro de version retourné, la taille du tableau ver, ne doit pas être inférieure à RMSL_DATA_SIZE_QUERY Retourner 0 en cas de succès, ou la valeur d'erreur en cas d'erreur. Obtenez le numéro SN :

<!-- en PDF p.8; unit 43 -->

```text
int rmsl_get_sn(int fd, char *sn, int size);
```

<!-- en PDF p.8; unit 44 -->

Explication de chaque paramètre : fd, le descripteur du fichier du noeud /dev/video sn, la taille du numéro SN retourné, la taille du tableau sn, ne doit pas être inférieure à RMSL_DATA_SIZE_QUERY Retourner 0 en cas de succès, ou la valeur d'erreur en cas d'erreur. Initialiser/désinitialiser l'appareil:

<!-- en PDF p.8; unit 45 -->

```text
int rmsl_init_device(int fd);
int rmsl_deinit_device(int fd);
```

<!-- en PDF p.8; unit 46 -->

Initialiser ou désinitialiser l'appareil de façon à ce que le nœud vidéo produise des données.

<!-- en PDF p.9; unit 47 -->

Explication de chaque paramètre : fd, le descripteur du fichier du noeud /dev/video Retourner 0 sur la réussite, ou valeur d'erreur si une erreur s'est produite. Réinitialisez l'appareil

<!-- en PDF p.9; unit 48 -->

```text
int rmsl_reset_device(int fd);
```

<!-- en PDF p.9; unit 49 -->

Explication de chaque paramètre : fd, le descripteur du fichier du noeud /dev/video Retourner 0 sur la réussite, ou valeur d'erreur si une erreur s'est produite. Entrez le mode suspension & #160;:

<!-- en PDF p.9; unit 50 -->

```text
int rmsl_suspend_device(int fd);
```

<!-- en PDF p.9; unit 51 -->

Explication de chaque paramètre : fd, le descripteur du fichier du noeud /dev/video Retourner 0 sur la réussite, ou valeur d'erreur si une erreur s'est produite. Obtenez le chemin de fichier des périphériques vidéo:

<!-- en PDF p.9; unit 52 -->

```text
int rmsl_get_devices(char *dev_depth, char *dev_ir, char *dev_rgb, int silent);
```

<!-- en PDF p.9; unit 53 -->

Obtenez le chemin de fichier de trois périphériques vidéo, tels que /dev/video6, /dev/video8, etc. Explication de chaque paramètre : dev_depth, retourne le chemin du périphérique Profondeur dev_ir, retourne le chemin du périphérique IR dev_rgb, retourne le chemin du périphérique RGB silencieux, 1 signifie pas de sortie de journal; 0 affichera quelques journaux Retourner 0 sur succès, ou valeur d'erreur si une erreur s'est produite. Convertir les données de cadre de profondeur en image nuage et image de profondeur point:

<!-- en PDF p.9; unit 54 -->

```text
int rmsl_get_point_cloud_depth(const uint16_t *pIn, struct rmsl_pc *pc_out,
                               uint16_t *depth_out, int width, int height);
```

<!-- en PDF p.9; unit 55 -->

Convertir en image nuage point et image de profondeur selon l'image de disparité. Explication de chaque paramètre : pIn, données de cadre d'image de disparité depuis le périphérique Profondeur, et le BPP est 16 pc_out, image de sortie du nuage point. Si NULL, l'image nuage point n'est pas calculée depth_out, image de profondeur de sortie. Si NULL, l'image de profondeur n'est pas calculée largeur, la largeur de la hauteur de l'image, la hauteur de l'image Valeurs de retour: 0 signifie un calcul réussi

<!-- en PDF p.10; unit 56 -->

Une erreur négative signifie qu'une erreur positive 0 signifie que les données de trame originales du module sont déjà une image de profondeur et qu'aucun calcul n'est nécessaire. (Pas de cas de ce genre actuellement)

<!-- en PDF p.10; unit 57 -->

### 2.2 Obtenir le flux de données {#22-get-data-stream}

<!-- en PDF p.10; unit 58 -->

Le rkisp_api.so est utilisé pour obtenir le flux de données dans le rmsl_linux_demo. Par rapport au module de caméra USB commun, une opération d'initialisation supplémentaire est nécessaire. Pour plus de détails sur l'interface rkisp_api.so, veuillez consulter "Rockchip_Developer_Guide_Linux_Camera_EN.pdf".

<!-- en PDF p.10; unit 59 -->

### 2.3 Décodage {#23-decoding}

<!-- en PDF p.10; unit 60 -->

La bibliothèque MPP Rockchip est utilisée pour décoder MJPG dans cette démo. Ce qui enverra le flux de données obtenu de rkisp_api à MPP pour le décodage. Comme le tampon décodé peut être redimensionné/copié par RGA, puis affiché à l'écran, cette démo attribue le tampon de RGA comme tampon décodé. Code source pour le décodage:

<!-- en PDF p.10; unit 61 -->

```text
ret = vpu_decode_jpeg_init(&ctx->decoder, ctx->width, ctx->height);
while (has new frame)
    vpu_decode_jpeg_doing(&ctx->decoder, ctx->cur_frame->buf,
            ctx->cur_frame->size, ctx->rga_bo_fd, ctx->rga_bo.ptr);
vpu_decode_jpeg_done(&ctx->decoder);
```

<!-- en PDF p.10; unit 62 -->

Note : décodeur, est la poignée de décodage vpu rga_bo_fd, est la poignée de tampon RGA rga_bo.ptr, est l'adresse virtuelle du tampon RGA

<!-- en PDF p.10; unit 63 -->

### 2.4 Affichage {#24-display}

<!-- en PDF p.10; unit 64 -->

Afin de traiter le flux de données le plus efficacement possible et de prendre en compte les caractéristiques des différentes puces Rockchip, l'affichage de rmsl_linux_demo utilise directement l'interface libdrm, et les trois images sont copiées dans le décalage spécifique du tampon cible via RGA, et finalement envoyées au plan de recouvrement de Rockchip VOP. Le processus principal est présenté ci-dessous.

<!-- en PDF p.11; unit 65 -->

Caméra RGB MJPG cadre IR caméra MJPG cadre

![LMR · en PDF p.11](/docs/rockchip-linux-rmsl/assets/en-p011-vector-01.webp)

<!-- en PDF p.11; unit 66 -->

Décoder MPP

<!-- en PDF p.11; unit 67 -->

Cadre de caméra de profondeur RGB NV12 cadre Frarouge NV12 cadre

<!-- en PDF p.11; unit 68 -->

Calcul de l'algorithme Calcul de l'algorithme Copie RGA Transcode RGA vers rgb565 et copie RGA transcode vers rgb565 et copie

<!-- en PDF p.11; unit 69 -->

Image de profondeur Pointer image nuage Affiche le tampon après fusion de trois images

<!-- en PDF p.11; unit 70 -->

Affichage du niveau de recouvrement VOP

<!-- en PDF p.11; unit 71 -->

Il y a deux hypothèses ici : Supposons qu'une seule couche de superposition soit disponible. Utilisez donc RGA pour copier des images sur différents décalages du tampon cible. Par exemple, il n'y a qu'un seul calque de superposition dans px30/rk3326 Affichez l'image de disparité comme RGB565 qui est juste pour la démonstration, le BPP de Profondeur se trouve être 16 comme RGB565 est. Le contour du cadre Profondeur est assez clair si l'affichage est au format RGB565. Bien qu'il y ait une étape supplémentaire de transcodage et de copie RGA, l'accélération matérielle RGA le rend efficace. La démo peut être affichée à 15fps sur les plateformes px30, rk3288 et rk3399. Comme IR et la caméra de profondeur ne sont que 15fps, le taux maximum d'image est seulement 15fps. Les méthodes suivantes peuvent être considérées pour optimiser les performances : Si plusieurs couches de recouvrement sont disponibles, le format NV12 peut être affiché directement dans un plan séparé. Un total de trois couches superposées sont nécessaires, deux pour l'affichage de cadre RGB et infrarouge NV12, et l'autre pour l'affichage d'image en profondeur. De cette façon, les étapes de transcodage et/ou de copie RGA peuvent être ignorées. La caméra RGB peut également atteindre un taux d'image de 30fps. Le multithreading peut améliorer la concordance, surtout lorsqu'il faut traiter des images de points nuageux, qui impliquent des opérations de points flottants.

<!-- en PDF p.11; unit 72 -->

#### 2.4.1 Intégration avec l'application QT {#241-integration-with-qt-application}

<!-- en PDF p.11; unit 73 -->

Si vous avez besoin d'applications QT pour dessiner des composants d'interface utilisateur tels que des menus et des boutons, une zone vidéo peut être réservée sur l'interface utilisateur principale pour le plan de superposition vidéo. Il faut noter que le calque de superposition (vidéo) est toujours au-dessus de l'interface utilisateur, donc s'il y a une boîte de dialogue pop-up, menu, etc. qui se chevauche avec la zone vidéo, nous pouvons cacher temporairement l'avion de superposition vidéo. Ce qui précède est juste pour fournir une sorte d'idée, s'il vous plaît faire votre propre conception au besoin.

<!-- en PDF p.11; unit 74 -->

## 3. FAQ {#3-faqs}

<!-- en PDF p.12; unit 75 -->

### 3.1 Déconnecté du périphérique après l'ouverture de la caméra {#31-device-disconnected-after-opening-camera}

<!-- en PDF p.12; unit 76 -->

La raison en est que l'alimentation est insuffisante. Veuillez vous connecter au moyeu USB d'une alimentation externe.

## Différences de sources {#source-differences}

La source anglaise dit - Un positif 0- ; le chinois dit plus de 0 signifie que la source est déjà une image de profondeur et aucun calcul n'est nécessaire (actuellement pas de tel cas). Cette divergence est conservée; vérifier le contrat de retour de la bibliothèque. Le code source alternatif ci-dessous est constitué d'exemples indépendants, et non d'un script combiné.

**CN PDF p.8 · 37**

```text
# tree app/demo/rmsl/
app/demo/rmsl/
├── CMakeLists.txt
├── main.c              # rmsl_linux_demo的主程序
├── rkdrm_display.c     # ⽤于overlay直接显⽰
├── rkdrm_display.h
├── rmsl_api.h          # rmsl 主要接⼝定义
├── rmsl_ctrl.c         # rmsl 控制、查询等⽅法的实现
├── rmsl_depth.c        # 深度图转换的实现
├── rmsl_tool.c         # rmsl_tool的主程序
├── vpu_decode.c        # vpu jpeg硬件解码接⼝
└── vpu_decode.h
```

{% endraw %}
