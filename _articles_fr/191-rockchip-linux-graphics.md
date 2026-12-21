---
title: Architecture graphique Linux Rockchip et multi-affichage
description: Architecture graphique de Rockchip Linux et multi-affichage — V1.2.0
excerpt: Architecture graphique Linux Rockchip et multi-affichage
translation_key: 191-rockchip-linux-graphics
slug: 191-rockchip-linux-graphics
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- ArmSoM
- Rockchip
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Architecture graphique Linux Rockchip et multi-affichage

Référence de la plateforme ArmSoM basée sur les sources de Rockchip fournies en chinois et anglais. Correspondez individuellement au tableau, SoC, SDK/BSP, noyau et périphériques ; cela ne réclame pas de support pour chaque tableau ArmSoM. Les exemples de sources et les mesures ne sont pas des tests ArmSoM. Aucune commande ni aucun test matériel n'ont été exécutés.

Utiliser la matrice originale Buildroot/Debian/Yocto comme référence historique; vérifier le GPU, le paquet pilote et les API réels contre le BSP.

V1.2.0; matrice de préface technique et corps entier laissé en place. ZH utilise ses 2 chiffres chinois; EN/RU/DE utilise les 2 chiffres anglais. -No OPENGL , décrit la pile de pilote source, pas toutes les puces, Mesa ou BSP ultérieure. La source simplifie la relation entre drmModeSetCrtc/SetPlane/PageFlip; conserve son explication mais vérifie les définitions réelles de l'API par rapport à la version libdrm sélectionnée.

| Puce | Construire la racine | Debian | Yocto |
| --- | --- | --- | --- |
| RK180X | Y | N | N |
| RK3036 | Y | N | N |
| RK312X/PX3SE | Y | N | N |
| RK322X | Y | N | N |
| RK3288 | Y | Y | Y |
| RK3308 | Y | N | N |
| RK3326/PX30 | Y | Y | Y |
| RK3358 | Y | N | N |
| RK3399/RK3399Pro | Y | Y | Y |
| RK356X | Y | Y | Y |
| RK3588 | Y | Y | Y |

## 1. Rockchip Linux Graphics Introduction {#1-rockchip-linux-graphics-introduction}

### 1.1 Aperçu {#11-overview}

Le module de traitement graphique Rockchip Linux, basé sur les technologies DRM et DMA-BUF, fournit un environnement de traitement graphique efficace conforme aux normes ARM Linux. Son principal avantage réside dans son architecture universelle, qui simplifie le processus de développement de la personnalisation et permet une utilisation étendue des composants existants, ce qui en fait la plateforme d'adaptation préférée pour de nombreux projets open-source du côté ARM. Néanmoins, en raison de la complexité de la technologie et de l'architecture, la compréhension et l'application de cette plateforme peuvent nécessiter un processus d'apprentissage. Les développeurs peuvent obtenir des informations et des conseils approfondis en consultant les documents docs/cn/Common/DISPLAY/ , docs/cn/Linux/Graphics/ documents et le wiki Rockchip, qui sont des ressources vitales pour la maîtrise des technologies de base de la plateforme.

### 1.2 Introduction des modules matériels pour puces {#12-chipset-hardware-modules-introduction}

#### 1.2.1 VOP (transformateur de sortie vidéo) {#121-vop-video-output-processor}

VOP (Video Output Processor) est une interface d'affichage qui transmet les images des tampons de cadre mémoire aux périphériques d'affichage et est utilisée par l'unité d'affichage pour présenter des images (comme la saisie NV12, les tampons RGB, à afficher à l'écran). Les caractéristiques fondamentales de VOP varient selon les plateformes, comme la résolution maximale prise en charge par chaque interface d'affichage, la compatibilité des formats AFBC (Arm Frame Buffer Compression), etc. Pour plus de détails, consultez docs/cn/Common/DISPLAY/Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf .

#### 1.2.2 Groupe du traitement des images {#122-gpu-graphics-process-unit}

Le GPU est une plateforme d'accélération graphique basée sur des standards ouverts. Il prend en charge les graphiques 2D, 3D et l'informatique générale sur GPU (GPGPPU). Le GPU de Rockchip Linux fournit des API pour OpenGles, EGL et OpenCl, mais ne supporte pas OPENGL. Les types de support sont les suivants : Fondamentalement, les GPUs de Rockchip Linux fournissent des API pour OpenGLES, EGL et OpenCl, mais ne supportent pas OPENGL. Les types pris en charge sont les suivants (les types pris en charge par chaque plateforme de puces sont différents, veuillez vous référer au manuel de puces correspondant pour plus de détails): OpenGL ES 3.0 OpenGL ES 2.0 OpenGL ES 1.1 OpenCL 1.2 OpenCL 1.1

OpenCL 1.0

#### 1.2.3 RGA (accélération graphique de la grille) {#123-rga-raster-graphic-acceleration}

Le Rockchip RGA est une unité d'accélération graphique en deux dimensions autonome. Il accélère les opérations graphiques 2D, telles que le dessin de pixel/ligne, l'échelle d'image, la rotation, les opérations de bitmap, la composition d'image, etc. Les formats d'image pris en charge par différentes plateformes de puces sont différents. Pour plus de détails, veuillez consulter le manuel correspondant. Le code est situé dans le répertoire "SDK/external/linux-rga". Pour plus d'informations, veuillez consulter docs/en/Common/RGA/Rockchip_Developer_Guide_RGA_EN.pdf .

### 1.3 Introduction du module logiciel d'image {#13-image-software-module-introduction}

L'accent est mis sur la compréhension des relations entre libdrm, Wayland et X11 (compositeurs), ainsi que Mesa, libmali et GTK (applications). Pour plus d'informations, reportez-vous à la Linux_Graphics_Stack.

#### 1.3.1 LIBDRM {#131-libdrm}

LIBDRM est un intergiciel multi-pilotes qui permet aux applications d'espace utilisateur (par exemple, comme les pilotes Mesa et 2D) de communiquer avec le noyau via DRI. Veuillez consulter le diagramme de structure de la MRD suivant :

![Chiffre technique d'origine anglaise](/docs/rockchip-linux-graphics/assets/en-p005-figure-01.webp)

LIBDRM est une bibliothèque sous DRM pour la communication entre le pilote et la couche utilisateur. Dans le passé, l'application peut utiliser directement open (fb) pour communiquer avec les pilotes graphiques, mais elle n'est plus adaptée à l'évolution matérielle actuelle. Les raisons sont les suivantes : Que faire s'il y a plusieurs couches? Et s'il y a plusieurs écrans ? Comment gérer le problème vsync, et comment synchroniser sans déchirer? Comment utiliser dmabuf pour obtenir la mémoire à zéro-copie? LIBDRM est utilisé pour faciliter la gestion de ces problèmes dans la couche utilisateur et le lecteur, et fournir des API pour les moteurs d'affichage tels que X11 et Wayland. Si le programme est relativement simple, comme une machine publicitaire qui joue une vidéo en boucle, vous pouvez appeler directement LIBDRM, mais il n'est pas recommandé d'utiliser directement l'API LIBDRM. Les raisons sont les suivantes : tout d'abord, LIBDRM est une API relativement nouvelle, et les utilisateurs se limitent au développement de pilotes DRM et au développement de Wayland/Xserver. De plus, l'évolution de la LIBDRM est relativement rapide. Par exemple, les API sont divisées en atomiques et héritages, de nombreux effets dépendent de la mise en œuvre des fabricants. Rockchip a modifié certains effets de performance de l'API de base pour aider les projets de produits, de sorte que la même API peut effectuer complètement différent sur différentes plateformes. Il n'est pas conseillé d'utiliser X11 et Wayland, mais d'utiliser ce que nous avons emballé. Par exemple, si le lecteur publicitaire joue la vidéo en boucle, il est préférable d'utiliser GStreamer et ensuite choisir kmssink à afficher au lieu d'appeler directement l'API LIBDRM. Il y a trois concepts de crtc, plan et connecteur dans DRM, qui peuvent être compris comme suit: connecteur est l'écran, tel qu'un HDMI avec un numéro de connecteur, et un DSI avec un numéro de connecteur. crtc signifie vop, et un écran correspond généralement à un crtc. L'avion est en couche. Par exemple, la couche vidéo est sur plan2, l'interface utilisateur est sur plan1, et la vidéo est sur le dessus de l'interface utilisateur. Il y a deux groupes d'API dans DRM, legs et atomiques. De l'héritage de nom, vous saurez que c'est une API tôt, et la plupart de nos programmes utilisent maintenant l'API legs. Il existe plusieurs interfaces fonctionnelles clés à noter, drmModeSetCrtc comprend drmModeSetPlane et drmModePageFlip. drmModeSetCrtc est généralement utilisé pour définir la couche et la résolution de l'interface utilisateur. drmModeSetPlane est utilisé pour définir l'affichage de différents calques, comme la vidéo. Les paramètres sont : le tampon fd à afficher, le calque à utiliser, la taille à afficher et la taille du tampon. Il zoome le tampon et l'affiche à l'écran. Sur la plateforme Rockchip, cette API est async. Après deux appels continus, le précédent sera écrasé, à ce moment-là drmWaitVBlank peut être nécessaire. Pourquoi drmModeSetPlane est-il appelé par autant de parties ? Parce que nous voulons afficher plusieurs calques sur l'API. En supposant qu'il y ait actuellement des calques 1 et 2, le calque 1 appelle drmModeSetPlane une fois, le calque 2 appelle également drmModeSetPlane une fois, et ensuite ils attendent tous une unité de temps vsync. Si le taux de rafraîchissement de l'écran est de 60hz, alors le nombre maximum de cadres est seulement 30fps ? Pour résoudre ce problème, les ingénieurs en amont ont développé l'API atomique.

L'essence de l'API atomique peut être connue comme un commit qui inclut les informations mises à jour de toutes les couches. De cette façon, il n'est pas nécessaire d'appeler drmModeSetPlane deux fois, mais un drmModeAtomicCommit pour suivre tous les paramètres.

```text
mainline source code:
git clone https://gitlab.freedesktop.org/mesa/drm.git
```

Pour plus de détails, veuillez consulter les informations suivantes : Wiki Rockchip Site officiel wiki_Libdrm Télécopie :

#### 1.3.2 LIBMALI {#132-libmali}

Comme mentionné précédemment, GPU fournit des API opengles, egl et opencl, donc veuillez ajouter LIBMALI aux rootfs pour les utiliser. Le binaire par défaut est sur SDK/external/libmali . Règles de désignation : version matérielle de version de logiciel-modèle GPU (peut-être, r1p0 est utilisé pour distinguer les options de construction RK3288 et RK3288w). Faites attention aux options de construction suivantes : Sans suffixe. C'est x11-gbm. Notez que GBM est le mécanisme de mémoire utilisé pour configurer DRM. N'utilisez pas fbdev sauf le noyau 3.10. GBM est utilisé pour des programmes comme QT EGLFS, et ne compte pas sur X11, Wayland. Wayland ou Wayland-gbm sont utilisés par Wayland.

#### 1.3.3 ZÉROCOPIE {#133-zero-copy}

L'affichage des données dmabuf avec le Mali, par exemple à partir de caméras ou de vidéos, peut être optimisé en utilisant le mécanisme de ZERO-COPY de dmabuf. Sinon, les textures de chargement nécessiteraient une copie CPU. X11/Wayland possède des configurations ZERO-COPY, et vous pouvez rechercher les informations connexes de Wayland dmabuf.

#### 1.3.4 X11 {#134-x11}

Cependant, comme pour les plates-formes de bureau générales, X11 a un problème avec les performances GPU. Le code source est situé dans le répertoire "SDK/external/xserver". Pour plus de détails sur X11, vous pouvez consulter les liens suivants :

```text
https://en.wikipedia.org/wiki/X.Org_Server
https://www.comptechdoc.org/os/linux/howlinuxworks/linux_hlxwindows.html
https://dri.freedesktop.org/wiki/DDX/
https://www.freedesktop.org/wiki/Software/Glamor/
https://en.wikipedia.org/wiki/X.Org_Server
```

#### 1.3.5 Pays de la voie {#135-wayland}

Il est recommandé d'utiliser le Yocto/Buildraot SDK pour le développement de Wayland. En termes d'efficacité, Wayland est un peu mieux que X11, principalement en raison de problèmes de compatibilité. Si vous n'avez pas besoin d'un bureau mais que vous avez besoin de plusieurs fenêtres, vous pourriez envisager d'utiliser Wayland. Matériaux de référence:

```text
https://en.wikipedia.org/wiki/Wayland
```

#### 1.3.6 Aucune {#136-none}

En plus de X11 et Wayland, il y a aussi 'Aucun' qui est plus commun dans les systèmes embarqués. Par exemple, LVGL et SDL fonctionnent de cette façon.

#### 1.3.7 Choisir une architecture d'affichage {#137-choosing-a-display-architecture}

Programme EGL + X11 X11 Wayland Aucun Pour les besoins de fonctionnalité multi-fenêtre, choisissez : X11 Wayland Pour les besoins de fonctionnalité de bureau, choisissez : X11 Pour la lecture de vidéo 4K + plein écran : X11 Wayland Pour la lecture de vidéo 4K + multi-fenêtre : X11 Wayland

### 1.4 Introduction aux fonctions d'affichage multi-écrans {#14-introduction-to-multi-screen-display-features}

Rockchip Linux sur les plateformes Debian/Buildraot permet toute combinaison de DP/HDMI/MIPI/eDP/LVDS et d'autres interfaces d'affichage, prenant en charge des fonctionnalités d'affichage identiques ou différentes à plusieurs écrans. Lorsque l'écran fonctionne en mode d'affichage indépendant à deux écrans, une interface d'affichage agit comme écran primaire et l'autre comme écran secondaire. Voici une introduction aux fonctions d'affichage indépendantes du double écran.

#### 1.4.1 Présentation de la fonctionnalité d'affichage à double écran Debian {#141-debian-dual-screen-display-feature-introduction}

Dans Debian, vous pouvez utiliser xrandr pour configurer des fonctions d'affichage identiques ou différentes à deux écrans. "xrandr" est un outil de configuration RandR (Resize and Rotate) officiel pour le système de fenêtres Wikipedia:X. Il peut définir la taille, l'orientation et le miroir de l'écran. Pour les situations multi-monitor, consultez la page Multihead.

##### 1.4.1.1 Affichage du nom de l'appareil et du dispositif {#1411-display-device-and-device-name}

La ligne de commande et le réglage de l'interface du mode d'affichage à double écran sont pris en charge. Interface de menu : Faites un clic droit avec la souris, puis sélectionnez Application-&gt;Settings-&gt;Affichage :

![Chiffre technique d'origine anglaise](/assets/localized/figures/en/64517e96edb54d2d58ed.webp)

Commande & #160;:

```text
su linaro -c "DISPLAY=:0 xrandr"
```

Produit :

```text
root@linaro-alip:/# su linaro -c "DISPLAY=:0 xrandr"
Screen 0: minimum 320 x 200, current 3000 x 1920, maximum 16384 x 16384
HDMI-1 connected 1920x1080+0+0 (normal left inverted right x axis y axis) 0mm x
0mm
   1920x1080     60.00*+  60.00
   1600x900      60.00
   1280x1024     60.02
   1280x720      60.00    60.00
   720x480       59.94    59.94
HDMI-2 disconnected (normal left inverted right x axis y axis)
DSI-1 connected 1080x1920+1920+0 (normal left inverted right x axis y axis) 0mm x
0mm
   1080x1920     59.90*+
DP-1 disconnected (normal left inverted right x axis y axis)
DP-2 disconnected (normal left inverted right x axis y axis)
```

Vous verrez qu'il y a deux dispositifs d'affichage dans le système actuel, les noms de périphériques sont HDMI- 1 et DSI-1.

##### 1.4.1.2 Configuration du mode d'affichage à double écran {#1412-dual-screen-display-mode-setting}

Les deux écrans doubles avec le même écran et double écran avec différents modes d'affichage sont pris en charge. Dans le mode d'affichage différent, quatre modes sont pris en charge : Sur la droite, Au-dessus, Sur la gauche et Au-dessous. Interface de menu : Dans les paramètres d'affichage, glisser la position de l'écran avec la souris vous permet de changer le mode d'affichage double écran. Commande & #160;:

```text
su linaro -c "DISPLAY=:0 xrandr --output HDMI-1 --above DSI-1"
```

Le paramètre --aprés peut être réglé à droite, à gauche, en dessous, comme pour changer le mode d'affichage double écran. Par défaut/comme le mode est double écran avec le même affichage.

#### 1.4.2 Fonction d'affichage double écran Introduction {#142-dual-screen-display-function-introduction}

Weston dans Buildroot SDK prend en charge de nombreuses fonctions telles que multi-écran avec le même écran et différent et la connexion à chaud. Différents écrans d'affichage sont distingués selon le nom de drm (obtenu par le journal de démarrage de Weston ou /sys/class/drm/card0-), et les configurations connexes sont définies par des variables d'environnement, telles que:

```text
    # /etc/profile.d/weston.sh
    export WESTON_DRM_PRIMARY=HDMI-A-1 # Specify HDMI-A-1 as primary monitor
    export WESTON_DRM_SINGLE_HEAD=1 # Force using single monitor
    export WESTON_DRM_MIRROR=1 # In mirror mode (multi-screen with the same display), without setting this environment variable will be with different display
    export WESTON_DRM_KEEP_RATIO=1 # In mirror mode, scaling maintains the aspect ratio, without setting this variable will be full screen by force
    export WESTON_DRM_HEAD_MODE=primary # Only enable primary monitor
    export WESTON_DRM_HEAD_MODE=internal # Only enable internal monitors
    export WESTON_DRM_HEAD_MODE=external # Only enable external monitors
    export WESTON_DRM_HEAD_MODE=external-dual # Enable all monitors, and prefer the external ones
    export WESTON_DRM_HEAD_FALLBACK=1 # Fallback to any available monitor when none matched
    export WESTON_DRM_MASTER=1 # Allow disabling unused monitors

    export WESTON_OUTPUT_FLOW=horizontal # Laying outputs horizontally by default
    export WESTON_OUTPUT_FLOW=vertical # Laying outputs vertically by default
    export WESTON_OUTPUT_FLOW=same-as # Laying outputs at (0,0) by default
```

Il est nécessaire de dépendre de l'accélération RGA lors du zoom sur le contenu de l'affichage en mode miroir. En même temps, il est également pris en charge pour désactiver seuls des écrans spécifiques dans la section de sortie de weston.ini:

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=off
# off|current|preferred|<WIDTHxHEIGHT@RATE>
```

Pour plus d'informations, veuillez consulter docs/en/Linux/Graphics/Rockchip_Developer_Guide_Buildroot_Weston_EN.pdf .

### 1.5 Réglage de l'écran {#15-screen-display-adjustment}

Sur la plateforme Linux, les paramètres d'écran tels que la teinte, la saturation, le contraste et la luminosité peuvent être ajustés en utilisant modetest. Utilisez modetest et l'option modetest -w pour définir les propriétés en utilisant -w &lt;obj_id&gt;:&lt;prop_name&gt;:. Par exemple, pour régler la teinte de l'écran eDP : modetest -M rockchip peut obtenir l'id des connecteurs de l'écran eDP est 92.

```text
Connectors:
id      encoder status          name            size (mm)       modes   encoders
92      91      connected       eDP-1           129x171         1       91
  modes:
        name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot)
  1536x2048 60 1536 1548 1564 1612 2048 2056 2060 2068 200000 flags: nhsync,
nvsync; type: preferred
...
```

Réglez la valeur de teinte de l'écran eDP à 60, la valeur de teinte par défaut est 50, la plage réglable est 0~100.

```text
modetest -M rockchip -w 92:hue:60
```

De même, la teinte, la saturation, le contraste et la luminosité d'autres écrans comme LVDS/HDMI/MIPI peuvent également être réglés. De plus, sur X11, les propriétés gamma peuvent être ajustées par xrandr. Tout d'abord, vérifiez si le tableau - -etc/X11/xorg.conf.d/20-modesetting.conf-Z contient la configuration :

```text
Option      "UseGammaLUT"    "true"
```

Si elle n'est pas incluse, mettre à jour le paquet deb xserver pour obtenir une prise en charge. Modifier la commande (préciser l'écran, modifier le poids gamma des composants RGB):

```text
xrandr --output HDMI-1 --gamma 1:1:0.9
```

## Liens de référence des sources {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[http://opensource.rock-chips.com/wiki_Graphics](http://opensource.rock-chips.com/wiki_Graphics)

[https://upload.wikimedia.org/wikipedia/commons/c/c2/Linux_Graphics_Stack_2013.svg](https://upload.wikimedia.org/wikipedia/commons/c/c2/Linux_Graphics_Stack_2013.svg)

[http://opensource.rock-chips.com/wiki_Libdrm](http://opensource.rock-chips.com/wiki_Libdrm)

[https://dri.freedesktop.org/docs/drm/gpu/drm-kms.html](https://dri.freedesktop.org/docs/drm/gpu/drm-kms.html)

[https://gitlab.freedesktop.org/mesa/drm/-/blob/main/tests/modetest/modetest.c](https://gitlab.freedesktop.org/mesa/drm/-/blob/main/tests/modetest/modetest.c)

[https://github.com/rockchip-linux/gstreamer-rockchip-extra/blob/master/gst/kms/gstkmssink.c](https://github.com/rockchip-linux/gstreamer-rockchip-extra/blob/master/gst/kms/gstkmssink.c)

[https://github.com/dvdhrm/docs/blob/master/drm-howto/modeset-atomic.c](https://github.com/dvdhrm/docs/blob/master/drm-howto/modeset-atomic.c)

[https://wiki.archlinux.org/index.php/Multihead](https://wiki.archlinux.org/index.php/Multihead)

{% endraw %}
