---
title: 'Guide d''affichage de la puce de roche RT-Thread: VOP, Panneaux, Rénovation partielle et Clé de couleur'
description: 'Guide d''affichage de la puce de roche RT-Thread: VOP, Panneaux, Rénovation partielle et Clé de couleur — V1.4.0'
excerpt: 'Guide d''affichage de la puce de roche RT-Thread: VOP, Panneaux, Rénovation partielle et Clé de couleur'
translation_key: 132-rockchip-rtthread-display
slug: 132-rockchip-rtthread-display
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- ArmSoM
- Rockchip
- Filetage RT
- VOP
- MIPI
- LCD
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide d'affichage de la puce de roche RT-Thread: VOP, Panneaux, Rénovation partielle et Clé de couleur

Contenu technique complet de la Chine RK-KF-YF-105 V1.4.0. Les versions des plates-formes sources sont énumérées ci-dessous. Ceci est un guide de pilote RT-Thread, pas la configuration Linux DRM. Avant d'utiliser ArmSoM, vérifiez le SoC exact, RT-Thread BSP/HAL, VOP, interface, modèle de panneau, chronométrage et alimentation. Aucune combinaison spécifique de panneaux n'a été confirmée : référence de la plateforme, pas support universel de panneaux. Il n'existe pas de PDF anglais; les quatre langues utilisent les 16 figures techniques de source chinoise, avec des captures d'écran de table/code également transcrites comme contenu modifiable. Les exemples de sources n'ont pas été testés.

| SoC | Filetage RT |
| --- | --- |
| RK2108 | cts-v3.1.x |
| RK3308 | cts-v4.1.x |
| RV1109/RV1126 | cts-v3.1.x |
| RV1103/RV1106 | cts-v4.1.x |
| RK2118 | cts-v4.1.x |
| RK3506 | cts-v4.1.x |

> Les numéros de source retenus : la table de fichiers VOP écrit `dsp/rockchip-common/...`, tandis que d'autres chemins utilisent bsp. L'ordre de multiplication des images color-matrix et certaines valeurs de points fixes (0.0691 à 0x05, 0.0880 à 0x08) ne correspondent pas à la multiplication indiquée par 0x80 ; les valeurs ne sont pas modifiées. La section 6.4 appelle hsync/vsync -porch - pendant que le diagramme dit -pulse; les unités d'horloge MIPI restent Mbps. Les structures de la section 4 ne énumèrent pas tous les champs utilisés dans la section 7. Les tableaux d'initialisation des images sont des extraits ; aucune fin manquante ou des commandes sont inventées. L'orthographe originale YUVY422 est conservée. Vérifier contre les spécifications HAL, les registres et les panneaux avant d'utiliser les valeurs d'initialisation.

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. Aperçu général {#1-overview}

Le pilote d'affichage Rockchip RT-Thread enregistre un pilote LCD avec l'OS en utilisant le modèle de pilote de périphérique IP RT-Thread et prend en charge les applications GUI telles que LittlevGL. Pour exploiter le matériel d'affichage, des interfaces étendues ajoutent la composition multicouche, le réglage color-effet, la post-calcalisation et le support MIPI de commutateur.

### 1.1 Concepts de base {#11-basic-concepts}

CRTC : abstraction de l'écran-contrôleur du module SoC VOP (également appelé LCDC dans certains documents).

Plan : abstraction d'une couche de gain à l'intérieur du VOP/LCDC.

Encodeur/connecteur : abstraction logicielle de sorties d'affichage telles que RGB, LVDS, DSI, eDP et HDMI.

Panneau: abstraction des appareils LCD, HDMI et autres dispositifs d'affichage.

### 1.2 Affichage du pipeline {#12-display-pipeline}

RK2108

![pipeline d'affichage RK2108](/docs/rockchip-rtthread-display/assets/cn-p004-figure-01.webp)

*Compagnie d'affichage RK2108*

Pour les autres plateformes, voir la description de la ligne d'affichage dans Rockchip_Developer_Guide_DRM_Display_Driver_CN.

## 2. Architecture logicielle {#2-software-architecture}

![Architecture du logiciel d'affichage](/docs/rockchip-rtthread-display/assets/cn-p005-figure-01.webp)

*Afficher l'architecture logicielle*

### 2.1 Fichiers de la couche pilote {#21-driver-layer-files}

| Chauffeur | Fichier | Descriptif |
| --- | --- | --- |
| Noyau | bsp/rockchip-common/drivers/drv_display.c | Cadre d'affichage RT-Thread : enregistre le pilote d'affichage, charge les modules d'affichage, connecte les applications et les pilotes et gère tous les modules d'affichage. |
| VOP | bsp/rockchip-common/drivers/drv_vop.c dsp/rockchip-common/drivers/drv_vop.h | pilote de module d'affichage VOP |
| DSI | bsp/rockchip-common/drivers/drv_dsi.c bsp/rockchip-common/drivers/drv_dsi.h | DSI/DPHY pilote de module d'affichage |
| PANEL | bsp/rockchip-common/drivers/drv_panel.c bsp/rockchip-common/drivers/drv_panel_cfg.h | Le pilote de panneau abstraction des commandes d'initialisation, le timing, la gestion de la puissance et d'autres opérations de panneau. |

### 2.2 Fichiers de la couche HAL {#22-hal-layer-files}

| Chauffeur | Fichier | Descriptif |
| --- | --- | --- |
| Noyau | bsp/rockchip-common/hal/lib/hal/inc/hal_display.h | Définition de base de la structure des données d'affichage |
| VOP | bsp/rockchip-common/hal/lib/hal/src/hal_vop.c bsp/rockchip-common/hal/lib/hal/inc/hal_vop.h | Fonctions matérielles VOP |
| DSI | bsp/rockchip-common/hal/lib/hal/src/hal_dsi.c bsp/rockchip-common/hal/lib/hal/inc/hal_dsi.h | Fonctions matérielles DSI/DPHY |

## 3. Interfaces communes {#3-common-interfaces}

Les applications interfaces réseau RT interagissent avec les pilotes par des opérations de contrôle, similaires à celles de l'IOCTL Linux. Les contrôles étendus comprennent:

| Paramètre | Descriptif |
| --- | --- |
| RK_DISPLAY_CTRL_ENABLE | Activer le périphérique d'affichage |
| RK_DISPLAY_CTRL_DISABLE | Désactiver le dispositif d'affichage |
| RK_DISPLAY_CTRL_SET_PLANE | Définir le calque spécifié |
| RK_DISPLAY_CTRL_SET_SCALE | Régler la post-échelle |
| RK_DISPLAY_CTRL_LOAD_LUT | Configurer la table de recherche bpp |
| RK_DISPLAY_CTRL_SET_COLOR_MATRIX | Définir la matrice de conversion des couleurs |
| RK_DISPLAY_CTRL_SET_GAMMA_COE | Définir les coefficients gamma |
| RK_DISPLAY_CTRL_SET_BCSH | Définir les coefficients BCSH pour la luminosité, le contraste, la saturation et la teinte |
| RK_DISPLAY_CTRL_SET_POST_CLIP | Définir le coefficient du clip |
| RK_DISPLAY_CTRL_MIPI_SWITCH | Changer le chemin de commutation MIPI |

| Paramètre | Descriptif |
| --- | --- |
| RK_DISPLAY_CTRL_COMMIT | Mettre à jour la configuration de l'affichage |

## 4. Principales structures de données {#4-key-data-structures}

### 4.1 Structure display_state {#41-struct-display_state}

La structure centrale de l'écran-pilote comprend les appareils RTT et graphic_info et les abstractions matérielles Rockchip.

| Paramètre | Descriptif |
| --- | --- |
| struct rt_device_graphic_info graphic_info | Structure d'information des dispositifs d'affichage RTT |
| struct rt_device lcd | Structure du dispositif LCD |
| uint32_t *rtt_framebuffer | Adresse du tampon de cadre RTT |
| struct crtc_state crtc_state | Contrôleur d'affichage VOP Rockchip |
| struct connector_state conn_state | Module de conversion d'affichage MIPI DSI pour puces de roche |
| struct panel_state panel_state | Commandes d'initialisation du panneau, puissance et informations connexes |
| struct mode DISPLAY_MODE_INFO | Calendrier de numérisation et autres informations du panneau |

### 4.2 structure crtc_state {#42-struct-crtc_state}

Décrit le module VOP du processeur Rockchip, avec les champs principaux suivants:

| Paramètre | Descriptif |
| --- | --- |
| struct VOP_REG *hw_base | Adresse de base du registre VOP |
| struct rockchip_crtc_funcs *funcs | Points de fonction mettant en œuvre les opérations VOP de base |
| struct CRTC_WIN_STATE win_state | Structure de la couche WIN |
| struct VOP_POST_SCALE_INFO post_scale | Informations postérieures à l'échelle |
| ,uint8_t irqno | Numéro d'interruption VOP |
| uint8_t power_state | État de puissance |

### 4.3 Structure CRTC_WIN_STATE {#43-struct-crtc_win_state}

Décrit une couche WIN du module Rockchip VOP :

| Paramètre | Descriptif |
| --- | --- |
| Bool winEn | Activer le calque : 0 désactive, 1 sur |
| uint8_t winId | Sélection des calques : 0,1,2 win0,1win1,win2 |
| uint8_t zpos | Ordre de la couche Z : 0,1,2 de bas en haut |
| Format uint8_t | Format; valeurs disponibles en rt-thread/include/rtdef.h |
| uint32_t yrgbAddr | Adresse RGBX ou adresse Y du composant YUV |
| uint32_t cbcrAddr | Adresse des composants UV YUV |
| uint16_t xVir | Largeur virtuelle; alignement 4octets requis |
| uint16_t srcX | Position d'affichage du calque X sur le panneau |
| uint16_t srcY | Position d'affichage du calque Y sur le panneau |
| uint16_t srcW | Largeur de l'affichage des calques |
| uint16_t srcH | Hauteur de l'affichage des calques |
| uint8_t hwFormat | Configuration du matériel converti; aucune configuration d'application nécessaire |
| uint16_t hwCrtcX | Configuration du matériel converti; aucune configuration d'application nécessaire |
| uint16_t hwCrtcY | Configuration du matériel converti; aucune configuration d'application nécessaire |
| uint16_t xLoopOffset | Configuration de la boucle X |
| uint16_t yLoopOffset | Configuration de la boucle Y |
| Bool alphaEn | Activer Alpha |
| uint8_t alphaMode | Alpha global: VOP_ALPHA_MODE_USER_DEFINED; alpha par pixel: VOP_ALPHA_MODE_PER_PIXEL |
| uint8_t alphaPreMul | Alpha prémultiplié: OUI VOP_PREMULT_ALPHA; NON VOP_NON_PREMULT_ALPHA |
| uint8_t alphaSatMode | Modifier alpha: 1 signifie alpha = alpha + alpha[7]; 0 inchangé. Recommandé 0. |
| uint8_t globalAlphaValue | Valeur alpha globale: 0~0xff |
| uint32_t *lut | Table de recherche bpp; voir display_test.c ou fournir une table personnalisée |

### 4.4 struct VOP_POST_SCALE_INFO {#44-struct-vop_post_scale_info}

Décrit la post-scalidation dans le module VOP Rockchip :

| Paramètre | Descriptif |
| --- | --- |
| uint16_t srcW | Résolution de la source X |
| uint16_t srcH | Résolution de la source Y |
| uint16_t dstX | Position d'affichage X à l'échelle |
| uint16_t dstY | Position de l'affichage Y à l'échelle |
| uint16_t dstW | Largeur de l'affichage à l'échelle |
| uint16_t dstH | Hauteur de l'affichage à l'échelle |
| Bool postScaleEn | Activer l'échelle matérielle; le pilote décide, l'application n'a pas besoin de le définir |
| eVOP_PostSclMode postSclHmode | Facteur d'échelle matérielle calculé par le pilote; aucun réglage d'application |
| eVOP_PostSclMode postSclVmode | Facteur d'échelle matérielle calculé par le pilote; aucun réglage d'application |

### 4.5 struct VOP_BCSH_INFO {#45-struct-vop_bcsh_info}

Décrit l'étape de la VOP post-BCSH :

| Paramètre | Descriptif |
| --- | --- |
| luminosité uint8_t | Luminosité: 0 ~ 100, par défaut 50 |
| contraste uint8_t | Contraste: 0~100, par défaut 50 |
| uint8_t satCon | Saturation: 0 ~ 100, par défaut 50 |
| uint8_t teinte | Hue: 0 ~ 100, par défaut 50 |

### 4.6 structure VOP_COLOR_MATRIX_INFO {#46-struct-vop_color_matrix_info}

Décrit le stade de la couleur-matrice de VOP:

| Paramètre | Descriptif |
| --- | --- |
| Bool colorMatrixEn | Activer le commutateur |
| uint8_t *colorMatrixCoe | Coefficients de matrice de conversion |
| uint8_t *colorMatrixOffset | Compensations de matrices de conversion |

![Matrice de conversion de couleur originale](/docs/rockchip-rtthread-display/assets/cn-p010-figure-01.webp)

*Matrice de conversion des couleurs originales*

```text
[csc_out0]   [csc_in0]   [coe00 coe01 coe02]   [offset0]
[csc_out1] = [csc_in1] X [coe10 coe11 coe12] + [offset1]
[csc_out2]   [csc_in2]   [coe20 coe21 coe22]   [offset2]
```

Exemple: bt709tobt2020 matrice de conversion:

```text
{0.6274, 0.3293, 0.0433},
{0.0691, 0.9195, 0.0114},
{0.0164, 0.0880, 0.8956}
```

Après conversion en point fixe avec 0x80 (bit7 est le bit de signe):

```text
coe00 = 0.6274 * 0x80  = 0x50
coe01 = 0.3293 * 0x80  = 0x2a
coe02 = 0.0433 * 0x80  = 0x05
```

De même, la source donne:

```text
colorMatrixCoe[3][3] = {
    {0x50, 0x2a, 0x05},
    {0x05, 0x75, 0x02},
    {0x02, 0x08, 0x72}
};
```

### 4.7 struct VOP_POST_CLIP_INFO {#47-struct-vop_post_clip_info}

Décrit l'étape de la VOP après le glissement :

| Paramètre | Descriptif |
| --- | --- |
| Bool postClipEn | Activer le commutateur |
| uint8_t postYThres | Valeur à cliper |

## 5. Prescriptions d'alignement {#5-alignment-requirements}

### 5.1 Harmonisation des données {#51-data-alignment}

RK2108

![alignement des données RK2108](/docs/rockchip-rtthread-display/assets/cn-p011-figure-01.webp)

*Alignement des données RK2108*

| Formater | crtc W (alignement du pixel) | crtc H (alignement de ligne) | xLoopOffset (pixels) | yLoopOffset (lignes) | xVir (octets) | act_xoff (pixels) | act_yoff (lignes) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RGB ARGB8888 | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| RGB RGB888 | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| RGB RGB565 | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| RGB RGB444 | 1 | 1 | 2 | 1 | 4 | 2 | 1 |
| YUV YUV420 4 bits | 4 | 2 | 4 | 2 | 4 | 4 | 2 |
| YUV YUV420 8bit | 2 | 2 | 2 | 2 | 4 | 2 | 2 |
| YUV YUV422 4 bits | 4 | 1 | 4 | 1 | 4 | 4 | 1 |
| YUV YUV422 8bit | 2 | 1 | 2 | 1 | 4 | 2 | 1 |
| YUV YUV444 4 bits | 4 | 1 | 4 | 1 | 4 | 4 | 1 |
| YUV YUV444 8bit | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| YUV YUVY422 4 bits | 2 | 1 | 2 | 1 | 4 | 2 | 1 |
| YUV YUVY422 8bit | 2 | 1 | 2 | 1 | 4 | 2 | 1 |
| 8BPP | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| 4BPP | 1 | 1 | 2 | 1 | 4 | 2 | 1 |
| 2BPP | 1 | 1 | 4 | 1 | 4 | 4 | 1 |
| 1BPP | 1 | 1 | 8 | 1 | 4 | 8 | 1 |

### 5.2 Alignement du panneau {#52-panel-alignment}

Certains panneaux imposent des exigences d'alignement. Pour S6E3HC2 à 1440x3120, la tranche DSC est de 720x65 : la position de la partie fraîche doit correspondre à 720x65 et la taille de la région d'affichage à 720x195. Au 720x1560, la tranche est 360x52: la position doit s'aligner sur 360x52 et la taille de la région sur 360x390.

## 6. Configuration du panneau {#6-panel-configuration}

### 6.1 Sélectionnez un panneau pris en charge {#61-select-a-supported-panel}

Sélectionnez la configuration du panneau dans ce menu :

```text
cd bsp/rockchip-pisces
    scons --menuconfig
        RT-Thread rockchip common drivers  --->
            Panel Type (R17 SS mipi panel, resolution is 1080x2340)  --->
```

### 6.2 Ajouter un nouveau panneau {#62-add-a-new-panel}

1. Entrez le répertoire de configuration : `cd bsp/rockchip-common/drivers/panel_cfg`.

2. Copiez un fichier .h existant vers new_panel.h et modifiez ses paramètres en utilisant la section 6.4 et les spécifications du panneau.

3. Retour avec `cd ../` vers bsp/rockchip-common/drivers/.

4. Ouvrez Kconfig, trouvez --Panel Type et définissez RT_USING_PANEL_NEW_PANEL après les entrées de config RT_USING_PANEL existantes.

![Exemple de nouveau panneau Kconfig](/docs/rockchip-rtthread-display/assets/cn-p012-figure-01.webp)

*Kconfig nouvel exemple de panneau*

```text
--- a/bsp/rockchip-common/drivers/Kconfig
+++ b/bsp/rockchip-common/drivers/Kconfig
@@ -58,6 +58,9 @@ choice

     config RT_USING_PANEL_S6E3HC2_X4
        bool "S6E3HC2_X4 mipi panel, resolution is 720x1560"
+
+    config RT_USING_PANEL_NEW_PANEL
+       bool "It's a new panel demo, resolution is wxh"
 endchoice
```

### 6.3 Calendrier typique de l'analyse {#63-typical-scan-timing}

![Afficher le calendrier de l'analyse](/docs/rockchip-rtthread-display/assets/cn-p012-figure-02.webp)

*Afficher le calendrier de l'analyse*

### 6.4 Paramètres de configuration du panneau {#64-panel-configuration-parameters}

| Paramètre | Descriptif |
| --- | --- |
| RT_HW_LCD_XRES | Résolution horizontale; hactive dans la section 6.3 |
| RT_HW_LCD_YRES | Résolution verticale; active dans la section 6.3 |
| RT_HW_LCD_PIXEL_CLOCK | Pixel horloge, khz |
| RT_HW_LCD_LANE_MBPS | MiPI DPHY CLK Horloge de la voie, Mbps |
| RT_HW_LCD_LEFT_MARGIN | Blanchiment gauche; hback-porch dans la section 6.3 |
| RT_HW_LCD_RIGHT_MARGIN | Blanchiment droit; hfront-porch dans la section 6.3 |
| RT_HW_LCD_UPPER_MARGIN | Blanchiment supérieur; pochoir vback dans la section 6.3 |
| RT_HW_LCD_LOWER_MARGIN | Blanchiment inférieur; pochoir vfront dans la section 6.3 |
| RT_HW_LCD_HSYNC_LEN | Durée de synchronisation horizontale; source l'appelle hsync-porch dans la section 6.3 |
| RT_HW_LCD_VSYNC_LEN | Durée de synchronisation verticale; source l'appelle vsync-porch dans la section 6.3 |
| RT_HW_LCD_CONN_TYPE | Type de panneau, par exemple RK_DISPLAY_CONNECTOR_DSI |
| RT_HW_LCD_BUS_FORMAT | Format de bus de panneau, par exemple MEDIA_BUS_FMT_RGB888_1X24 |
| RT_HW_LCD_VMODE_FLAG | Polarité, support DSC et drapeaux associés |
| RT_HW_LCD_INIT_CMD_TYPE | Type de commande; CMD_TYPE_DEFAULT par défaut vers MIPI CMD |
| RT_HW_LCD_DISPLAY_MODE | Sélectionnez le mode CMD ou vidéo |
| RT_HW_LCD_AREA_DISPLAY | Soutien partiel |
| RT_HW_LCD_XACT_ALIGN | Alignement de la largeur de la région d'affichage en pixels |
| RT_HW_LCD_YACT_ALIGN | Alignement de la hauteur de la région d'affichage en pixels |

| Paramètre | Descriptif |
| --- | --- |
| RT_HW_LCD_XPOS_ALIGN | Alignement de la position X en pixels |
| RT_HW_LCD_YPOS_ALIGN | Alignement de la position Y en pixels |
| RT_HW_LCD_PREPARE_DELAY_MS | Temps jusqu'à ce que le panneau soit prêt à recevoir les données d'image, ms |
| RT_HW_LCD_UNPREPARE_DELAY_MS | Temps jusqu'à ce que le panneau soit complètement éteint, ms |
| RT_HW_LCD_ENABLE_DELAY_MS | Temps de l'affichage d'image prêt à la normale, ms |
| RT_HW_LCD_DISABLE_DELAY_MS | Temps de quitter l'état normal d'affichage de l'image, ms |
| RT_HW_LCD_INIT_DELAY_MS | Temps de réinitialisation jusqu'à l'envoi des commandes d'initialisation, ms |
| RT_HW_LCD_RESET_DELAY_MS | Temps nécessaire pour une remise à zéro complète du panneau, ms |
| struct rockchip_cmd cmd_on[] | Commandes d'initialisation du panneau |
| struct rockchip_cmd cmd_off[] | Commandes de déinitialisation du panneau |
| struct rockchip_cmd cmd_aod_on[] | Commandes pour entrer dans l'AO |
| struct rockchip_cmd cmd_aod_off[] | Commandes de sortie AOD |

### 6.5 Commandes d'initialisation du panneau {#65-panel-initialization-commands}

1. Exemple de DSI de MIPI :

![Extrait de capture d'écran de la commande Initialisation](/docs/rockchip-rtthread-display/assets/cn-p014-figure-01.webp)

*Extrait de capture d'écran de la commande d'initialisation*

```text
struct rockchip_cmd cmd_on[] =
{
    /* sleep out */
    {0x05, 0x05, 0x01, {0x11}},
    /* FD Setting */
    {0x29, 0x00, 0x03, {0xf0, 0x5a, 0x5a}},
    {0x23, 0x00, 0x02, {0xb0, 0x01}},
    {0x23, 0x00, 0x02, {0xcd, 0x01}},
    {0x29, 0x14, 0x03, {0xf0, 0xa5, 0xa5}},
    /* 4. Common Setting */
    /* 4.1 TE(Vync) ON/OFF */
    {0x29, 0x00, 0x03, {0x9f, 0xa5, 0xa5}},
    {0x15, 0x00, 0x02, {0x35, 0x00}},
    {0x29, 0x00, 0x03, {0x9f, 0x5a, 0x5a}},
```

Les trois premiers octets hexadécimaux sont le type de données, le délai et la longueur de charge utile. À partir du quatrième octet, la charge utile réelle contient les octets de longueur de charge utile.

2. Décodage de la première commande :

![Première commande d'initialisation](/docs/rockchip-rtthread-display/assets/cn-p014-figure-02.webp)

*Première commande d'initialisation*

```text
/* sleep out */
{0x05, 0x05, 0x01, {0x11}},
```

Type de données: 0x05 (écriture courte du DCS)

Délai : 0x05 (5 ms)

Charge utile Durée : 0x01 (1 octet)

Charge utile : 0x11

3. Décodage de la seconde commande :

![Deuxième commande d'initialisation](/docs/rockchip-rtthread-display/assets/cn-p015-figure-01.webp)

* Deuxième commande d'initialisation*

```text
/* FD Setting */
{0x29, 0x00, 0x03, {0xf0, 0x5a, 0x5a}},
```

Type de données: 0x29 (Générique à long terme)

Délai : 0x00 (0 ms)

Charge utile Durée : 0x03 (3 octets)

Charge utile: 0xf0 0x5a 0x5a

4. Définitions des types de données

![Types de paquets fournis par un processeur](/docs/rockchip-rtthread-display/assets/cn-p015-figure-02.webp)

*Types de paquets fournis par un processeur*

| Type de données (hex) | Type de données (binaire) | Descriptif | Taille du paquet |
| --- | --- | --- | --- |
| 0x01 | 00 0001 | V Synchroniser le démarrage | Court |
| 0x11 | 01 0001 | V Synchronisation | Court |
| 0x21 | 10 0001 | H Synchroniser le démarrage | Court |
| 0x31 | 11 0001 | Fin de sync H | Court |
| 0x08 | 00 1000 | Fin de paquet de transmission (EoTp) | Court |
| 0x02 | 00 0010 | Commande de désactivation du mode couleur (CM) | Court |
| 0x12 | 01 0010 | Mode couleur (CM) sur commande | Court |
| 0x22 | 10 0010 | Arrêter la commande périphérique | Court |
| 0x32 | 11 0010 | Activer la commande périphérique | Court |
| 0x03 | 00 0011 | Générique Short WRITE, aucun paramètre | Court |
| 0x13 | 01 0011 | Générique Short WRITE, 1 paramètre | Court |
| 0x23 | 10 0011 | Générique Short WRITE, 2 paramètres | Court |
| 0x04 | 00 0100 | READ générique, aucun paramètre | Court |
| 0x14 | 01 0100 | READ générique, 1 paramètre | Court |
| 0x24 | 10 0100 | READ générique, 2 paramètres | Court |
| 0x05 | 00 0101 | DCS Short WRITE, aucun paramètre | Court |
| 0x15 | 01 0101 | DCS Short WRITE, 1 paramètre | Court |
| 0x06 | 00 0110 | DCS READ, aucun paramètre | Court |
| 0x37 | 11 0111 | Définir la taille maximale du paquet de retour | Court |
| 0x09 | 00 1001 | Paquet nul, aucune donnée | Longue |
| 0x19 | 01 1001 | Paquet masqué, aucune donnée | Longue |
| 0x29 | 10 1001 | Écriture longue générique | Longue |
| 0x39 | 11 1001 | Paquet de commande DCS Write/write_LUT | Longue |
| 0x0C | 00 1100 | Flux de pixels faiblement compacté, YCbCr 20 bits, format 4:2:2 | Longue |
| 0x1C | 01 1100 | Pixel en paquet, 24 bits YCbCr, 4:2:2 Format | Longue |
| 0x2C | 10 1100 | Pixel emballé, 16 bits YCbCr, 4:2:2 Format | Longue |
| 0x0D | 00 1101 | Pixel emballé, RGB 30 bits, 10-10-10 Format | Longue |
| 0x1D | 01 1101 | Fleuve de pixel emballée, RGB 36 bits, 12-12-12 Format | Longue |

![Types de paquets continués](/docs/rockchip-rtthread-display/assets/cn-p016-figure-01.webp)

* Types d'emballages poursuivis*

| Type de données (hex) | Type de données (binaire) | Descriptif | Taille du paquet |
| --- | --- | --- | --- |
| 0x3D | 11 1101 | Fleuve de pixel emballée, 12 bits YCbCr, 4:2:0 Format | Longue |
| 0x0E | 00 1110 | Pixel emballé, 16 bits RGB, 5-6-5 Format | Longue |
| 0x1E | 01 1110 | Volet Pixel emballé, RGB 18 bits, 6-6-6 Format | Longue |
| 0x2E | 10 1110 | Pixel à emballer, RGB 18 bits, 6-6-6 Format | Longue |
| 0x3E | 11 1110 | Pixel emballé, 24 bits RGB, 8-8-8 Format | Longue |
| 0xX0 / 0xXF / non spécifié | XX 0000 / XX 1111 | NE PAS UTILISER. Tous les codes non spécifiés sont réservés. |  |

5. DCS Rédiger

![DCS Écrire les types](/docs/rockchip-rtthread-display/assets/cn-p016-figure-02.webp)

*DSC Écrire les types*

| Type de données (hex) | Type de données (binaire) | Descriptif | Taille du paquet |
| --- | --- | --- | --- |
| 0x05 | 00 0101 | DCS Short WRITE, aucun paramètre | Court |
| 0x15 | 01 0101 | DCS Short WRITE, 1 paramètre | Court |
| 0x39 | 11 1001 | Paquet de commande DCS Write/write_LUT | Longue |

Un paquet DCS contient un octet de commande DCS et des octets de paramètre n. Pour n < 2, utilisez un paquet court : n=0 n'envoie que la commande avec Data Type 0x05; n=1 envoie un paramètre avec Data Type 0x15. Pour n >=2, utilisez un paquet long contenant la commande et n paramètres, Data Type 0x39.

6. Écrire générique

![Types génériques d'écriture](/docs/rockchip-rtthread-display/assets/cn-p016-figure-03.webp)

*Types d'écriture génériques*

| Type de données (hex) | Type de données (binaire) | Descriptif | Taille du paquet |
| --- | --- | --- | --- |
| 0x03 | 00 0011 | Générique Short WRITE, aucun paramètre | Court |
| 0x13 | 01 0011 | Générique Short WRITE, 1 paramètre | Court |
| 0x23 | 10 0011 | Générique Short WRITE, 2 paramètres | Court |
| 0x29 | 10 1001 | Écriture longue générique | Longue |

Un Packet générique contient des octets de paramètre n. Pour n < 3, utilisez un Packet court: n=0 n'a pas de paramètres, Data Type 0x03; n=1 a un paramètre, 0x13; n=2 a deux paramètres, 0x23. Pour n >=3, utilisez un Packet long avec des paramètres n, Data Type 0x29.

7. Le délai spécifie l'attente en ms après l'envoi du paquet courant et avant la commande suivante.

8. Longueur de charge utile est la longueur de charge utile du paquet.

9. Charge utile est les données réelles du paquet, de longueur Longueur de charge utile.

10. Exemple

![Paramètres et commandes de réglage](/docs/rockchip-rtthread-display/assets/cn-p017-figure-01.webp)

*Paramètres et commandes de réglage*

| Commande | R/W | Valeurs | Descriptif |
| --- | --- | --- | --- |
| 0xF0 | W | { 0x5A, 0x5A } | Accès à la clé de niveau2 |
| 0xB0 | W | { 0x07 } |  |
| 0xB7 | W | 0xXX }; /* 0xFF : 255Frames; ~; 0x01 : 1Frame */ | Réglage de la vitesse de dilution |
| 0xF0 | W | { 0xA5, 0xA5} | Accès à la clé de niveau2 désactivé |
| 0x53 | W | { 0x28 } | WRCTRLD |
| 0x51 | W | { 0xXX, 0xXX }; /* La luminosité peut contrôler */ | WRDISBV |

```text
/* 5.1 Dimming Setting */
{0x29, 0x00, 0x03, {0xf0, 0x5a, 0x5a}},
{0x23, 0x00, 0x02, {0xb0, 0x07}},
{0x23, 0x00, 0x02, {0xb7, 0x01}},
{0x29, 0x00, 0x03, {0xf0, 0xa5, 0xa5}},
{0x15, 0x00, 0x02, {0x53, 0x28}},
{0x39, 0x00, 0x03, {0x51, 0x03, 0xff}},
```

## 7. Outil display_test {#7-display_test-tool}

display_test s'applique uniquement à RK2108. D'autres plateformes doivent utiliser le modetest décrit ci-dessous pour tester les fonctions d'affichage.

### 7.1 Cas d ' essai soutenus {#71-supported-test-cases}

Commande & #160;:

```text
display_test cmd
dsc; winloop; winmove; winalpha; scale; coe;  bcsh; gamma; clip; mipi_switch;
ebook; color_bar
```

| Paramètre | Descriptif |
| --- | --- |
| trolloop | Boucle de couche d'essai |
| winmove | Mouvement de la couche d'essai |
| Dsc | Essai de rafraîchissement partiel avec alignement DSC 2k-panel |
| wonalpha | Couche d'essai alpha |
| Échelle | Essai post-écaillage |
| Coe | Test de conversion de couleur; démo utilise 709to2020 |
| BCSH | Brillante, contraste, saturation et teinte d'essai à travers BCSH |
| gamma | Changer l'effet d'affichage à travers une courbe gamma |
| clip | Clip d'essai |
| mipi_switch | Interrupteur MIPI d'essai |
| ebook | Démo de livre électronique affichant une image 1bpp |
| color_bar | Démo affichage des barres de couleurs en boucle |

### 7.2 Démonstration {#72-demo-walkthrough}

1. Trouvez le périphérique LCD.

```text
g_display_dev = rt_device_find("lcd");
RT_ASSERT(g_display_dev != RT_NULL);
```

2. Ouvrez le périphérique LCD.

```text
ret = rt_device_open(g_display_dev, RT_DEVICE_FLAG_RDWR);
RT_ASSERT(ret == RT_EOK);
```

3. Activez le périphérique LCD.

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_ENABLE, NULL);
RT_ASSERT(ret == RT_EOK);
```

4. Obtenir des renseignements sur le panel.

```text
ret = rt_device_control(g_display_dev, RTGRAPHIC_CTRL_GET_INFO, (void *)graphic_info);
RT_ASSERT(ret == RT_EOK);
```

5. Initialiser win_config et post_scale. Initialiser win_config comme suit:

```text
static void display_win_init(struct CRTC_WIN_STATE *win_config)
{
    win_config->winEn = true;
    win_config->winId = 0;
    win_config->zpos  = 0;
    win_config->format   = SRC_DATA_FMT;
    win_config->yrgbAddr = (uint32_t)rtt_framebuffer_test;
    win_config->cbcrAddr = (uint32_t)rtt_framebuffer_uv;
    win_config->yrgbLength = 0;
    win_config->cbcrLength = 0;
    win_config->xVir = SRC_DATA_W;
    win_config->srcX = 0;
    win_config->srcY = 0;
    win_config->srcW = SRC_DATA_W;
    win_config->srcH = SRC_DATA_H;
    win_config->crtcX = 0;
    win_config->crtcY = 0;
    win_config->crtcW = SRC_DATA_W;
    win_config->crtcH = SRC_DATA_H;
    win_config->xLoopOffset = 0;
    win_config->yLoopOffset = 0;
}
```

Initialiser post_scale pour l'affichage en plein écran sans mise à l'échelle :

```text
static void display_post_init(struct CRTC_WIN_STATE *win_config,
                              struct VOP_POST_SCALE_INFO *post_scale,
                              struct rt_device_graphic_info *graphic_info)
{
    post_scale->srcW = graphic_info->width;
    post_scale->srcH = graphic_info->height;
    post_scale->dstX = 0;
    post_scale->dstY = 0;
    post_scale->dstW = graphic_info->width;
    post_scale->dstH = graphic_info->height;
}
```

Initialiser post_scale pour un rafraîchissement partiel avec une échelle horizontale et verticale 2x :

```text
static void display_post_init(struct CRTC_WIN_STATE *win_config,
                              struct VOP_POST_SCALE_INFO *post_scale,
                              struct rt_device_graphic_info *graphic_info)
{
    post_scale->srcW = graphic_info->width / 2;
    post_scale->srcH = win_config->srcH;
    post_scale->dstX = 0;
    post_scale->dstY = 0;
    post_scale->dstW = graphic_info->width;
    post_scale->dstH = win_config->srcH * 2;
}
```

6. Chargez la palette LUT pour les images bpp; sautez cette étape pour d'autres formats.

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_LOAD_LUT, &lut_state);
RT_ASSERT(ret == RT_EOK);
```

7. Configurez post_scale avec les dimensions de données avant l'échelle et affichez les dimensions après.

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_SCALE, post_scale);
RT_ASSERT(ret == RT_EOK);
```

8. Configurez l'information de la couche win_config.

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_PLANE, win_config);
RT_ASSERT(ret == RT_EOK);
```

9. Commettez l'affichage.

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_COMMIT, NULL);
RT_ASSERT(ret == RT_EOK);
```

Affichez un cadre en utilisant les étapes 1 à 9. Pour plusieurs cadres, modifiez win_config et post_scale, puis répétez les étapes 7, 8 et 9.

### 7.3 Coordonnées de rafraîchissement partiel {#73-partial-refresh-coordinates}

1. Démo pour les panneaux supportant un rafraîchissement partiel en X et Y.

![Coordonnées XY de rafraîchissement partiel](/docs/rockchip-rtthread-display/assets/cn-p021-figure-01.webp)

*XY coordonnées de rafraîchissement partiel*

La région rouge est win0 à (X0,Y0), taille (W0,H0). Configurer & #160;:

```text
win_config->winId = 0;
win_config->winEn = 1;
……
win_config->srcX = X0;
win_config->srcY = Y0;
win_config->srcW = W0;
win_config->srcH = H0;
```

La région verte est win1 à (X1,Y1), taille (W1,H1). Configurer & #160;:

```text
win_config->winId = 1;
win_config->winEn = 1;
……
win_config->srcX = X1;
win_config->srcY = Y1;
win_config->srcW = W1;
win_config->srcH = H1;
```

Configuration après l'échelle:

```text
post_scale->srcW = W1;
post_scale->srcH = H2;
post_scale->dstX = X1;
post_scale->dstY = Y0;
post_scale->dstW = W1;
post_scale->dstH = H2;
```

Dans le code d'affichage réel, configurer d'abord la post-scalidation :

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_SCALE, post_scale);
RT_ASSERT(ret == RT_EOK);
```

Configurez ensuite WIN0 et WIN1 :

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_PLANE, win_config);
RT_ASSERT(ret == RT_EOK);
```

Enfin, validez l'affichage :

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_COMMIT, NULL);
RT_ASSERT(ret == RT_EOK);
```

2. Démo pour un rafraîchissement partiel Y, sans prise en charge X.

![Coordonnées de rappel partielles uniquement en Y](/docs/rockchip-rtthread-display/assets/cn-p023-figure-01.webp)

* Coordonnées de mise à jour partielle uniquement en Y*

La région rouge est win0 à (X0,Y0), taille (W0,H0). Configurer & #160;:

```text
win_config->winId = 0;
win_config->winEn = 1;
……
win_config->srcX = X0;
win_config->srcY = Y0;
win_config->srcW = W0;
win_config->srcH = H0;
```

La région verte est win1 à (X1,Y1), taille (W1,H1). Configurer & #160;:

```text
win_config->winId = 1;
win_config->winEn = 1;
……
win_config->srcX = X1;
win_config->srcY = Y1;
win_config->srcW = W1;
win_config->srcH = H1;
```

Configuration après l'échelle:

```text
post_scale->srcW = Xres;
post_scale->srcH = H2;
post_scale->dstX = 0;
post_scale->dstY = Y0;
post_scale->dstW = Xres;
post_scale->dstH = H2;
```

Sans le rafraîchissement partiel X, contrairement au cas 1, la largeur de la source post-échelle et dstW sont la largeur réelle du panneau Xres, et dstX est 0. Autres étapes correspondent à la case 1. Configurer d'abord après l'échelle :

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_SCALE, post_scale);
RT_ASSERT(ret == RT_EOK);
```

Configurez ensuite WIN0 et WIN1 :

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_PLANE, win_config);
RT_ASSERT(ret == RT_EOK);
```

Enfin, validez l'affichage :

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_COMMIT, NULL);
RT_ASSERT(ret == RT_EOK);
```

## 8. outil de test modetest {#8-modetest-tool}

### 8.1 Cas d ' essai soutenus {#81-supported-test-cases}

```text
modetest [-afgp]

        -p <plane_id>:<w>x<h>:<crtc_w>x<crtc_h>[+<x>+<y>][#<zpos>][@<format>]  set plane
        -f <pattern>    specify fill pattern
        -a      test alpha
        -g      test gamma
```

Exemple de commande & #160;:

```text
modetest -p 0:720x1280:720x1280@AR24 -a -g
```

## 9. Clé couleur {#9-color-key}

VOP peut rendre une couleur sélectionnée entièrement transparente dans un calque, exposant le calque ou l'arrière-plan suivant. Le pilote utilise win_config.colorKey: les bits [23,0] contiennent les composants clés RGB, et bit24 permet/désactive la fonction. Les exemples RGB888 et RGB565 ci-dessous utilisent R_VAL, G_VAL et B_VAL pour rendre les valeurs des composants transparents.

```text
#define COLOR_KEY_EN    BIT(24)
```

### 9.1 Configuration de la clé couleur RGB888 {#91-rgb888-color-key-configuration}

1. Rendre le rouge entièrement transparent:

```text
win_config->colorKey = 0xFF0000 | COLOR_KEY_EN;
```

2. Rendre le vert entièrement transparent:

```text
win_config->colorKey = 0x00FF00 | COLOR_KEY_EN;
```

3. Rendre le bleu entièrement transparent:

```text
win_config->colorKey = 0x0000FF | COLOR_KEY_EN;
```

C'est-à-dire :

```text
win_config->colorKey = (R_VAL << 16) | (G_VAL << 8) | (B_VAL) | COLOR_KEY_EN;
```

### 9.2 Configuration de la clé couleur RGB565 {#92-rgb565-color-key-configuration}

1. Rendre le rouge entièrement transparent:

```text
win_config->colorKey = 0xF80000 | COLOR_KEY_EN;
```

2. Rendre le vert entièrement transparent:

```text
win_config->colorKey = 0x00FC00 | COLOR_KEY_EN;
```

3. Rendre le bleu entièrement transparent:

```text
win_config->colorKey = 0x0000F8 | COLOR_KEY_EN;
```

C'est-à-dire :

```text
R_VAL_CONFIG = R_VAL << 3;  //R[4,0] -> R[7,0]

G_VAL_CONFIG = G_VAL << 2;  //G[5,0] -> G[7,0]

B_VAL_CONFIG = B_VAL << 3;  //B[4,0] -> B[7,0]

win_config->colorKey = (R_VAL_CONFIG  << 16) | (G_VAL_CONFIG << 8) | B_VAL_CONFIG | COLOR_KEY_EN;
```

### 9.3 Désactiver la touche couleur {#93-disable-color-key}

```text
win_config->colorKey = 0;
```

## 10. Mise à jour du LUT {#10-updating-the-lut}

L'utilisation d'un calque LUT nécessite lut_en. Une fois activé, le LUT est protégé et ses registres ne peuvent être lus ou écrits. La modification de lut_en prend effet sur une bordure d'image. Pour mettre à jour le LUT lors du changement de scénarios, suivez les étapes suivantes :

1. Désactiver le LUT. (1) Définir un format de calque non bpp, à l'exclusion de :

```text
RTGRAPHIC_PIXEL_FORMAT_GRAY1
RTGRAPHIC_PIXEL_FORMAT_GRAY4,
RTGRAPHIC_PIXEL_FORMAT_GRAY16,
RTGRAPHIC_PIXEL_FORMAT_GRAY256,
RTGRAPHIC_PIXEL_FORMAT_RGB332,
```

(2) Désactiver tous les calques et rafraîchir une image 32x32 où aucun contenu n'est affiché. 32x32 n'est pas obligatoire : le but est un cadre inefficace qui applique lut_en désactivé sans affecter le contenu actuel de l'écran.

2. Mettez à jour le tableau LUT et appelez RK_DISPLAY_CTRL_LOAD_LUT.

3. Configurer un nouveau cadre : définir le format de gain au format bpp correspondant et rafraîchir un cadre. Le nouveau LUT prend alors effet.

## 11. Références {#11-references}

1. Guide de développement du pilote d'affichage DRM Rockchip

2. Rockchip_DRM_Panel_Porting_Guide.pdf

{% endraw %}
