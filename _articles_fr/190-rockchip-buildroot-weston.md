---
title: Configuration d'affichage et d'entrée de Rockchip Buildroot Weston
description: Configuration d'affichage et d'entrée de Rockchip Buildroot Weston — V1.4.5
excerpt: Configuration d'affichage et d'entrée de Rockchip Buildroot Weston
translation_key: 190-rockchip-buildroot-weston
slug: 190-rockchip-buildroot-weston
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

# Configuration d'affichage et d'entrée de Rockchip Buildroot Weston

Référence de la plateforme ArmSoM basée sur les sources de Rockchip fournies en chinois et anglais. Correspondez individuellement au tableau, SoC, SDK/BSP, noyau et périphériques ; cela ne réclame pas de support pour chaque tableau ArmSoM. Les exemples de sources et les mesures ne sont pas des tests ArmSoM. Aucune commande ni aucun test matériel n'ont été exécutés.

S'applique à Weston personnalisé dans Rockchip Buildroot SDK; ces variables d'extension ne sont pas garanties en amont de Weston.

Les deux originaux V1.4.5; toutes les configurations par §2.16 sont conservées. Pas de chiffres techniques autonomes. Seul le format PDF enveloppant les commandes, matrices et commentaires est réparé; les valeurs des paramètres sont inchangées. Les exportations répétées de la même variable démontrent des alternatives, et non un script non qualifié pour exécuter le gros. Les fonctions contenant des ellipses sont des exemples incomplets.

Différence CN/EN: §2.16 utilise `>> /tmp/.weston_drm.conf` (annexe) en chinois et `> /tmp/.weston_drm.conf` (écraser) en anglais. Chacun est conservé; RU/DE suivre l'anglais. Vérifiez l'analyseur de configuration dynamique du SDK.

## 1. Présentation {#1-introduction}

### 1.1 Aperçu {#11-overview}

Weston est la référence officielle de mise en œuvre du protocole d'affichage libre Wayland, et Weston drm back-end est utilisé dans Rockchip Buildroot SDK par défaut. Le dernier code Weston personnalisé peut être obtenu auprès de GitHub: https://github.com/JeffyCN/weston

### 1.2 Méthodes de configuration {#12-configuration-methods}

Il existe plusieurs façons de configurer Rockchip Buildroot SDK Weston : a. Options de ligne de commande C'est-à-dire les options de la commande lors du démarrage de Weston, comme weston --tty=2. Il est situé dans /etc/init.d/S49weston, correspondant à l'emplacement du code SDK: buildroot/package/weston/S49weston. b. Fichier de configuration weston.ini Il est situé dans /etc/xdg/weston/weston.ini et /etc/xdg/weston/weston.ini.d/, correspondant à l'emplacement du code SDK : buildroot/board/rockchip/common/base/etc/xdg/weston/weston.ini. Veuillez vous référer à : https://fossies.org/linux/weston/man/weston.ini.man. c. Variables d'environnement spéciales Généralement, ces variables d'environnement sont définies dans /etc/profile.d/weston.sh, correspondant à l'emplacement du code SDK : buildroot/package/weston/weston.sh. d. Fichier de configuration dynamique Pour le back-end de drm, Buildroot SDK Weston fournit une certaine prise en charge de la configuration dynamique, le chemin par défaut est /tmp/.weston_drm.conf, qui peut être spécifié par la variable d'environnement WESTON_DRM_CONFIG. e. règles udev Une partie des configurations des périphériques d'entrée dans Weston doit être définie par les règles udev .

## 2. Configuration {#2-configuration}

### 2.1 Identifier les écrans {#21-identify-screens}

Le Weston utilise le nom de la sortie (tête) pour identifier les écrans. Les noms peuvent être trouvés dans le journal de démarrage de Weston:

```text
# weston&
[02:11:29.746] DRM: head 'DSI-1' found ...
```

### 2.2 Configuration du curseur {#22-cursor-configuration}

Weston prend en charge le réglage du thème et de la taille du curseur dans la section shell du fichier de configuration weston.ini, par exemple :

```text
    # /etc/xdg/weston/weston.ini

    [shell]
    cursor-theme=whiteglass # Buildroot SDK supports comix/obsidian/xcursor/xcursor-transparent cursor theme packages.
    cursor-size=24
```

### 2.3 Configuration de la barre d'état {#23-status-bar-configuration}

Weston prend en charge le réglage de la couleur d'arrière-plan, de la position et de l'échelle de la barre d'état dans la section shell du fichier de configuration weston.ini, et le réglage du programme de démarrage rapide dans la section lanceur, par exemple:

```text
# /etc/xdg/weston/weston.ini

[shell]
panel-color=0x90ff0000
# the color format is ARGB8888

panel-position=bottom
# top|bottom|left|right|none,none is disable

panel-scale=4
# scale up by 4

[launcher]
icon=/usr/share/icons/gnome/24x24/apps/utilities-terminal.png
# icon path

path=/usr/bin/gnome-terminal
# quick start command
```

### 2.4 Configuration de l'arrière-plan {#24-background-configuration}

Weston prend en charge le réglage du motif et de la couleur de fond dans la section shell du fichier de configuration weston.ini, et le réglage du programme de démarrage rapide dans la section de lancement de bureau, comme

```text
# /etc/xdg/weston/weston.ini

[shell]
background-image=/usr/share/backgrounds/gnome/Aqua.jpg
# Background pattern (wallpaper) absolute path

background-type=tile
# scale|scale-crop|tile

background-color=0xff002244
# The color format is ARGB8888, effective when no background pattern is set

[desktop-launcher]
icon=/usr/share/icons/hicolor/256x256/apps/chromium.png
# icon path

path=/usr/bin/chromium www.baidu.com
# quick start command

displayname=chromium
# display name
```

### 2.5 Temps d'arrêt et configuration de l'écran de verrouillage {#25-idle-time-and-lock-screen-configuration}

Le temps d'arrêt inactif de Weston peut être configuré dans les options de commande ou dans la section centrale de weston.ini, comme :

```text
# /etc/init.d/S49weston
start_weston()
{
  /usr/bin/weston --idle-time=0&  # 0 means idle mode is disabled, in seconds
}
```

Ou

```text
# /etc/xdg/weston/weston.ini

[core]
idle-time=10
```

L'écran de verrouillage de Weston peut être configuré dans la section shell de weston.ini, comme :

```text
# /etc/xdg/weston/weston.ini

[shell]
locking=false
# lock screen is disabled

lockscreen-icon=/usr/share/icons/gnome/256x256/actions/lock.png
# unlock button icon

lockscreen=/usr/share/backgrounds/gnome/Garden.jpg
# background of lock screen
```

### 2.6 Configuration du format de couleur {#26-color-format-configuration}

Le format d'affichage par défaut de Weston dans le SDK Buildroot est ARGB8888. Pour certaines plateformes à faible performance, vous pouvez configurer RGB565 dans la section centrale de la weston.ini, comme:

```text
# /etc/xdg/weston/weston.ini

[core]
gbm-format=rgb565
# xrgb8888|argb8888|rgb565|xrgb2101010
```

Vous pouvez également configurer le format d'affichage de chaque écran individuellement dans la section de sortie de weston.ini, comme :

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

gbm-format=rgb565
# xrgb8888|argb8888|rgb565|xrgb2101010
```

### 2.7 Configuration de l'orientation de l'affichage {#27-display-orientation-configuration}

L'orientation de l'affichage des écrans peut être configurée dans la section de sortie de weston.ini, comme

```text
    # /etc/xdg/weston/weston.ini

    [output]
    name=LVDS-1

    transform=rotate-90
    # normal|rotate-90|rotate-180|rotate-270|flipped|flipped-90|flipped-180|flipped-270
```

Si vous voulez configurer l'orientation dynamiquement, le fichier de configuration dynamique peut être utilisé, comme:

```text
    echo "output:all:rotate90" > /tmp/.weston_drm.conf # All screens rotate 90 degrees
    echo "output:eDP-1:rotate180" > /tmp/.weston_drm.conf # eDP-1 rotates 180 degrees
```

### 2.8 Configuration de la résolution et de l'échelle {#28-resolution-and-scale-configuration}

La résolution et l'échelle de Weston peuvent être configurées dans la section de sortie de weston.ini, comme :

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=1280x800
# should be an effective resolution supported by the screen

scale=2
# value must be an integer, support application level scaling
```

Si vous souhaitez passer à une résolution spécifique (sans modifier la résolution physique), vous pouvez la configurer pour tous les écrans via la variable d'environnement WESTON_DRM_VIRTUAL_SIZE, comme :

```text
# /etc/profile.d/weston.sh
export WESTON_DRM_VIRTUAL_SIZE=1024x768
```

Si vous voulez configurer la résolution et l'échelle dynamique, le fichier de configuration dynamique peut être utilisé, par exemple:

```text
    echo "output:HDMI-A-1:mode=800x600" > /tmp/.weston_drm.conf # change the resolution of HDMI-A-1 to 800x600
    echo "output:eDP-1:rect=<10,20,410,620>" > /tmp/.weston_drm.conf # eDP-1 display to the position of (10,20), the size is scaled to 400x600
    echo "output:HDMI-A-1:size=1920x1080" > /tmp/.weston_drm.conf # HDMI-A-1 scale to 1080p, the physical resolution is unchanged.
```

Lorsque le matériel VOP ne supporte pas l'échelle, ce genre d'échelle nécessite l'accélération RGA 2D de Rockchip.

### 2.9 Geler l'écran {#29-freeze-the-screen}

Lorsque Weston est démarré, il y aura un écran noir qui bascule entre le logo de démarrage et l'affichage de l'interface utilisateur temporairement. Si vous voulez empêcher cet écran noir, vous pouvez bloquer temporairement le contenu de l'écran Weston par les moyens suivants : Ajouter --warm-up aux options de commande de Weston

```text
# /etc/init.d/S49weston
start_weston()
{
  /usr/bin/weston --warm-up&
}
```

Ou

```text
    # /etc/init.d/S49weston
    start_weston()
    {
      export WESTON_FREEZE_DISPLAY=/tmp/.weston_freeze # Set a special configuration file path
      touch /tmp/.weston_freeze # Freeze the display
      /usr/bin/weston&
      sleep 1 && rm /tmp/.weston_freeze& # unfreeze after 1 second
    }
```

Ou

```text
    # /etc/init.d/S49weston
    start_weston()
    {
      echo "output:all:freeze" > /tmp/.weston_drm.conf # Freeze the display
      /usr/bin/weston&
      ...
      sleep 1 && \
      echo "output:all:unfreeze" > /tmp/.weston_drm.conf& # unfreeze  after 1 second
    }
```

### 2.10 Configuration de l'état de l'écran {#210-screen-status-configuration}

Le cadre de la DRM supporte l'état de la force de réglage des écrans :

```text
echo on > /sys/class/drm/card0-HDMI-A-1/status # Force HDMI-A-1 connected
#on|off|detect, detect means hot-plug
```

Pour une configuration d'état d'écran plus spécifique, le fichier de configuration dynamique peut être utilisé, par exemple:

```text
    echo "output:DSI-1:off" > /tmp/.weston_drm.conf # Turn off screen
    echo "output:HDMI-A-1:freeze" > /tmp/.weston_drm.conf # Freeze screen
    echo "output:eDP-1:on" > /tmp/.weston_drm.conf # Turn on screen
    echo "output:HDMI-A-1:state=on" > /tmp/.weston_drm.conf #Force connected(should set screen mode on in weston.ini)
    echo "output:DSI-1:state=off" > /tmp/.weston_drm.conf #Force disconnected
    echo "output:DSI-1:state=detect" > /tmp/.weston_drm.conf #Use hot-plug
    echo "compositor:state:off" > /tmp/.weston_drm.conf # Turn off display
    echo "compositor:state:freeze" > /tmp/.weston_drm.conf # Freeze display
    echo "compositor:state:sleep" > /tmp/.weston_drm.conf # Turn off display and touch to wake
    echo "compositor:state:on" > /tmp/.weston_drm.conf # Turn on display
```

### 2.11 Configuration multi-écrans {#211-multi-screen-configuration}

Le buildroot SDK Weston prend en charge les écrans miroirs, les écrans étendus, la configuration de la position de l'écran et les fonctions de prise chaude. Pour l'affichage miroir, il essaie d'utiliser l'accélération RGA 2D de Rockchip lorsque le matériel VOP ne supporte pas l'échelle ou la rotation. Ces configurations peuvent être définies par des variables d'environnement, par exemple:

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

Il prend également en charge l'annulation de l'écran spécifié individuellement dans la section de sortie de weston.ini:

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=off
# off|current|preferred|<WIDTHxHEIGHT@RATE>
```

Le fichier de configuration dynamique peut être utilisé, par exemple :

```text
    echo "output:HDMI-A-1:pos=100,200" > /tmp/.weston_drm.conf # Set HDMI's position
    echo "output:HDMI-A-1:prefer" > /tmp/.weston_drm.conf # Show apps on HDMI by default
    echo "output:HDMI-A-1:primary" > /tmp/.weston_drm.conf # Specify HDMI as primary
    echo "output:HDMI-A-1:pin" > /tmp/.weston_drm.conf # Try to pin later views to the screen
```

### 2.12 Configuration des dispositifs d'entrée {#212-configuration-of-input-devices}

Le service Weston nécessite au moins un appareil d'entrée par défaut. S'il n'y a pas de périphérique d'entrée, les paramètres spéciaux dans la section centrale de weston.ini sont nécessaires :

```text
# /etc/xdg/weston/weston.ini

[core]
require-input=false
```

S'il y a plusieurs écrans dans Weston, vous pouvez lier les périphériques d'entrée aux écrans via les règles de l'udev env WL_OUTPUT, comme :

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{WL_OUTPUT}="HDMI-A-1"
```

Ou WL_SEAT env, comme:

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{WL_SEAT}="seat1"
```

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

seat=seat1
```

Ou utilisez le fichier de configuration dynamique, par exemple:

```text
echo "output:HDMI-A-1:input=*" > /tmp/.weston_drm.conf # Match all devices
echo "output:HDMI-A-1:input=" > /tmp/.weston_drm.conf # Disallow all devices
echo "output:HDMI-A-1:input=event6" > /tmp/.weston_drm.conf
echo "output:HDMI-A-1:input=goodix*" > /tmp/.weston_drm.conf
echo "output:HDMI-A-1:input=goodix-ts" > /tmp/.weston_drm.conf
```

L'identifiant du fournisseur, l'identifiant du produit et le nom de l'appareil peuvent être obtenus par l'outil evtest:

```text
# evtest /dev/input/event8 | head -3
Input driver version is 1.0.1
Input device ID: bus 0x18 vendor 0xdead product 0xbeef version 0x28bb
Input device name: "goodix-ts"
```

### 2.13 Étalonnage des dispositifs d ' entrée {#213-calibration-of-input-devices}

Si vous avez besoin de calibrer l'écran tactile, vous pouvez utiliser l'environnement WESTON_TOUCH_CALIBRATION, comme:

```text
    # /etc/profile.d/weston.sh
    export WESTON_TOUCH_CALIBRATION="1.013788 0.0 -0.061495 0.0 1.332709 -0.276154"
```

Ou bien défini dans les règles udev, comme:

```text
    # /lib/udev/rules.d/99-goodix-ts.rules
    ATTRS{name}=="goodix-ts", ENV{LIBINPUT_CALIBRATION_MATRIX}="1.013788 0.0 -0.061495 0.0 1.332709 -0.276154"
```

Ou utilisez le fichier de configuration dynamique, par exemple:

```text
    echo "calibration:event9:-1 0 1 0 -1 1" > /tmp/.weston_drm.conf
    echo "calibration:goodix-ts:1 0 0 0 -1 1" > /tmp/.weston_drm.conf
    echo "calibration:event9:restore" > /tmp/.weston_drm.conf # Restore the previous setting
    echo "calibration:goodix-ts:clear" > /tmp/.weston_drm.conf # Clear all settings
```

Les paramètres d'étalonnage peuvent être obtenus par l'outil d'étalonnage Weston : weston-calibrator. Après avoir lancé cet outil, un certain nombre de points aléatoires seront générés, puis cliquez-les en séquence pour afficher les paramètres d'étalonnage, tels que: Valeurs finales d'étalonnage: 1.013788 0.0 -0.061495 0.0 1.332709 -0.27615

Ou vous pouvez utiliser le nouvel étalon tactile de Weston : weston-touch-calibreur, qui nécessite :

```text
# /etc/xdg/weston/weston.ini

[libinput]
touchscreen_calibrator=true
calibration_helper=/bin/weston-calibration-helper.sh
```

### 2.14 Configuration sur la plateforme sans GPU {#214-configuration-on-the-platform-without-gpu}

Le Weston dans le SDK utilise GPU pour rendre l'accélération par défaut. Pour les plateformes sans GPU ou GPU n'est pas assez puissant, Rockchip RGA 2D accélération peut également être utilisé à la place. La configuration détaillée nécessite d'activer BR2_PACKAGE_LINUX_RGA et BR2_PACKAGE_WESTON_DEFAULT_PIXMAN dans le SDK Buildroot.

### 2.15 Modificateur AFBC ARM {#215-arm-afbc-modifier}

Pour les puces qui prennent en charge AFBC, le Weston dans le support SDK utilisant le format compressé ARM AFBC basé sur GPU pour l'affichage.

```text
# /etc/profile.d/weston.sh
# export WESTON_DISABLE_ATOMIC=1
export WESTON_ALLOW_GBM_MODIFIERS=1
```

### 2.16 Résolution de l'assurance-chômage inférieure {#216-lower-ui-resolution}

Lorsque vous avez des problèmes de rendement ou de résolution de problèmes de DDR, il est possible de réduire la résolution de l'assurance-chômage :

```text
echo "output:HDMI-A-1:down-scale=0.5" > /tmp/.weston_drm.conf
```

## Liens de référence des sources {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[https://github.com/JeffyCN/weston](https://github.com/JeffyCN/weston)

[https://fossies.org/linux/weston/man/weston.ini.man](https://fossies.org/linux/weston/man/weston.ini.man)

{% endraw %}
