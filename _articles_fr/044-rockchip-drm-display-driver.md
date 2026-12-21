---
title: 'Pilote d''affichage Rockchip DRM : guide complet VOP, DCLK et multi-écran'
description: Référence complète de Rockchip DRM V5.9.0 couvrant les pilotes U-Boot et noyau, DTS, la gamme de couleurs, l'allocation VOP/DCLK, les affichages multiples, la synchronisation, la bande passante, le débogage et les FAQ.
translation_key: 044-rockchip-drm-display-driver
slug: 044-rockchip-drm-display-driver
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products:
- Sige7
- Sige3
- Sige5
- CM5
tags:
- DRM
- VOP
- DCLK
- RK3588
- RK3576
- Linux
keywords: ArmSoM Rockchip DRM VOP DCLK RK3588 RK3576 multi-écran
excerpt: Référence complète de Rockchip DRM V5.9.0 couvrant les pilotes U-Boot et noyau, DTS, la gamme de couleurs, l'allocation VOP/DCLK, les affichages multiples, la synchronisation, la bande passante, le débogage et les FAQ.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Pilote d'affichage Rockchip DRM : guide complet VOP, DCLK et multi-écran

## Applicabilité d’ArmSoM {#armsom-applicability}

Il s'agit d'une référence de plateforme de fournisseur, pas d'un rapport de test ArmSoM. La documentation officielle ArmSoM identifie Sige7 comme RK3588, Sige3 comme RK3568B2 et Sige5/CM5 comme RK3576. Les chapitres correspondants de SoC peuvent informer ces plateformes, mais vérifier les interfaces d'affichage réelles du tableau, la branche SDK/BSP, l'arborescence des périphériques et les patchs du noyau. La source couvre Linux 4.4, 4.19, 5.10 et 6.1 comme indiqué ci-dessous; la version du noyau ne permet pas à elle seule d'établir qu'un noyau principal contient ces caractéristiques de fournisseur. Les changements de matériel, d'enregistrement, d'horloge, de mémoire et de tension n'ont pas été validés.

Sources : les versions chinoise et anglaise *Rockchip DRM Display Driver Developer Guide* identifient toutes deux la version V5.9.0 ; le PDF chinois compte 81 pages et le PDF anglais 87. Le chinois suit l'original chinois ; L'anglais et le russe suivent l'original anglais. La numérotation des chapitres correspond, mais la disposition des tableaux, la terminologie et les exemples de formulation diffèrent ; voir les [notes éditoriales](/docs/rockchip-drm-display-driver/EDITORIAL-NOTES.md). Le chinois utilise les 55 figures originales du PDF chinois ; L'anglais et le russe utilisent les 55 figures originales en anglais-PDF, stockées sous forme de fichiers indépendants. Le matériel de couverture non technique, le public visé et l'historique des révisions sont omis ; les versions techniques et les 12 chapitres sont conservés. Vérifiez l'adaptation de la carte par rapport à la [documentation officielle ArmSoM](https://docs.armsom.org/).

> Note de lecture : les paramètres et journaux ci-dessous sont des exemples de sources, et non des mesures ArmSoM. Les incertitudes de source incluent la limite 600MHz, le libellé de division de fréquence PLL, le nombre d'allocations de couches et les noms de fichiers. Les informations techniques originales sont conservées et enregistrées individuellement dans les notes éditoriales. Les modifications de tension, d'horloge, d'IOMMU et de registre nécessitent une vérification par rapport au BSP cible et aux limites matérielles ; ne les appliquez pas directement sur un appareil de production.

## Versions de préface et de produit {#preface-and-product-versions}

Ce guide décrit les caractéristiques de base, le flux de travail et les problèmes courants des interfaces VOP et d'affichage du processeur Rockchip dans le cadre DRM. Son objectif est d'améliorer la compréhension du cadre de pilote d'affichage DRM et des interfaces matérielles et de permettre un diagnostic et une résolution plus rapides des problèmes courants.

| Puce | Version du noyau |
| --- | --- |
| RK3036 | Noyau Linux 4.4 ou version ultérieure |
| RK312X/PX3SE | Noyau Linux 4.4 ou version ultérieure |
| RK3288 | Noyau Linux 4.4 ou version ultérieure |
| RK322X/RK312XH | Noyau Linux 4.4 ou version ultérieure |
| RK3308 | Noyau Linux 4.4 ou version ultérieure |
| RK322XH/RK332X | Noyau Linux 4.4 ou version ultérieure |
| RK3326/PX30 | Noyau Linux 4.4 ou version ultérieure |
| RK3368/PX5 | Noyau Linux 4.4 ou version ultérieure |
| RK3399 | Noyau Linux 4.4 ou version ultérieure |
| RK1808 | Noyau Linux 4.4 ou version ultérieure |
| RV1109/RV1126 | Noyau Linux 4.19 ou version ultérieure |
| RK356X | Noyau Linux 4.19 ou version ultérieure |
| RK3588 | Noyau Linux 5.10 ou version ultérieure |
| RV1103/RV1106 | Noyau Linux 5.10 ou version ultérieure |
| RK3528 | Noyau Linux 4.19 ou version ultérieure |
| RK3562 | Noyau Linux 5.10 ou version ultérieure |
| RK3576 | Noyau Linux 6.1 ou version ultérieure |
| RK3506 | Noyau Linux 6.1 ou version ultérieure |
| RV1126B | Noyau Linux 6.1 ou version ultérieure |

## 1. Aperçu du sous-système d'affichage de la plate-forme Rockchip (DSS) {#1-overview-of-rockchip-platform-display-sub-system-dss}

Le sous-système d'affichage est un terme général pour les systèmes logiciels et matériels liés à l'affichage de la sortie sur la plateforme Rockchip. Il comprend VOP (LCDC dans les anciennes plateformes, telles que RK3188 et RK3066), et des modules de sortie de signal d'affichage tels que RGB, BT1120, BT656, I8080 (interface d'affichage MCU), LVDS, MIPI DSI, EDP, DP, HDMI, ainsi que leurs pilotes logiciels correspondants.

La structure matérielle de l'ensemble du système d'affichage est illustrée dans la figure suivante :

![Source: Figure 1. Aperçu du sous-système d'affichage de la plate-forme Rockchip (DSS); PDF p. 7](/docs/rockchip-drm-display-driver/assets/en-p7-X148.webp)

Architecture du sous-système d'affichage VOP 1.0

![Source: Figure 1. Aperçu du sous-système d'affichage de la plate-forme Rockchip (DSS); PDF p. 7](/docs/rockchip-drm-display-driver/assets/en-p7-X150.webp)

Architecture du sous-système d'affichage VOP 2.0

Comme le montre le schéma fonctionnel DSS ci-dessus, à la fin de tout le chemin d'affichage, il y a un module d'accélération graphique d'affichage composé de RGA, GPU et VPU. Il s'agit d'IP matérielles optimisées pour le traitement d'image, qui peuvent générer et traiter efficacement des images (par exemple, le GPU fournit des fonctions de rendu d'image via la fonction OpenGL, le RGA peut effectuer un traitement 2D tel que le zoom, la rotation et la composition de données d'image, et le VPU peut effectuer efficacement le décodage vidéo), réduisant ainsi la charge sur le processeur.

Les données traitées par ces modules d'accélération d'images sont stockées dans le DDR, puis lues par le VOP. Après un traitement tel que la superposition Alpha, la conversion de l'espace colorimétrique, la correction gamma et la conversion HDR selon les exigences de l'application, il est envoyé au module d'interface d'affichage correspondant (HDMI/DP/DSI/RGB/LVDS). Ces modules d'interface convertissent les données reçues en flux de données conformes à leurs protocoles respectifs et les envoient à l'affichage ou à l'écran, les présentant à l'utilisateur final.

Actuellement, il existe deux architectures VOP sur la plateforme Rockchip : VOP 1.0 et VOP 2.0. La principale différence entre eux réside dans la manière dont ils prennent en charge plusieurs affichages. VOP 1.0 utilise plusieurs VOP pour obtenir un affichage multi-écran. Autrement dit, dans le cas normal, un VOP ne peut produire qu'un seul timing d'affichage indépendant en même temps, conduisant un écran à afficher un contenu indépendant. Si un affichage sur deux écrans est requis, deux VOP sont nécessaires. Par conséquent, sur les plates-formes prenant en charge l'affichage sur deux écrans, telles que RK3288, RK3399 et PX30, il existe deux VOP indépendants.

VOP 2.0 adopte une architecture d'affichage unifiée, c'est-à-dire qu'il n'y a qu'un seul VOP sur l'ensemble du SOC, mais à l'arrière du VOP, il existe plusieurs interfaces de sortie de port vidéo indépendantes (en abrégé VP). Ces VP peuvent fonctionner indépendamment en même temps et produire des timings d'affichage indépendants. Par exemple, dans le schéma fonctionnel VOP 2.0 ci-dessus, avec trois VP, un affichage différent sur trois écrans peut être obtenu simultanément.

Si vous souhaitez savoir quelles puces adoptent l'architecture VOP 1.0 et quelles puces adoptent l'architecture VOP 2.0, veuillez vous référer au contenu du chapitre Fonctionnalité d'affichage plus tard.

## 2. Aperçu de la gestion des risques {#2-overview-of-drm}

DRM signifie Direct Rendering Manager, qui gère la sortie d'affichage, l'allocation de tampon et le buffering du cadre. La bibliothèque utilisateur correspondante est libdrm. La bibliothèque libdrm fournit une série d'encapsulations de contrôle amicales, permettant aux utilisateurs de contrôler facilement l'affichage et d'appliquer pour les tampons. Le noeud périphérique de DRM est "/dev/dri/cardX", où X est une valeur de 0-15, et /dev/dri/card0 est utilisé par défaut.

Depuis le noyau Linux 4.4, les pilotes d'affichage de la plateforme Rockchip sont tous passés au framework d'affichage DRM.

Il est à noter que dans un système, il peut y avoir plusieurs dispositifs DRM, et que les nœuds /dev/dri/cardX générés par ces dispositifs ne sont pas fixes. Ils sont liés à l'ordre de chargement des pilotes DRM.

Par exemple, sur les plates-formes Rockchip actuelles, le sous-système d'affichage et le pilote NPU utilisent le framework DRM. Par conséquent, dans la plupart des cas, nous verrons deux nœuds de périphériques sur le système : /dev/dri/card0 et /dev/dri/card1 . Cependant, il n'existe pas de correspondance fixe entre card0, card1 et le sous-système d'affichage et NPU. Généralement, le pilote chargé en premier sera enregistré sous le nom de card0.

Si une application doit ouvrir un dispositif d'affichage DRM, après ouverture /dev/dri/card0 ou /dev/dri/card1 , l'application doit faire d'autres jugements pour déterminer si le dispositif est un dispositif d'affichage. Sur la plateforme Rockchip, il existe actuellement deux méthodes :

1. Utilisez l'API drmIsKMS(int fd) fournie par libdrm pour vérifier l'appareil ouvert et déterminer si l'appareil supporte la fonction d'affichage. Les appareils NPU ne supportent pas la fonction d'affichage.

2. Utilisez le drmOpen("rockchip", NULL) fourni par libdrm pour forcer-ouvrir le pilote de drm de la puce.

### 2.1 Concepts de base {#21-basic-concepts}

Pour faciliter la gestion des différents modules matériels sur le chemin d'affichage, DRM définit les concepts suivants :

| Concept de base | Descriptif |
| --- | --- |
| CRTC | Contrôleur d'affichage. Sur la plateforme rockchip, c'est une abstraction du module interne VOP (LCDC dans certains documents) ou du port vidéo dans VOP2 |
| Avion | Couche. Sur la plateforme rockchip, c'est une abstraction de la couche gagnante dans le module interne VOP (LCDC) de SOC |
| Encodeur | Convertisseur de sortie, référence aux interfaces d'affichage telles que RGB, LVDS, DSI, eDP, DP, HDMI, CVBS, VGA |
| Connecteur | La partie interface pour l'interaction entre l'encodeur et le panneau |
| Pont | Dispositif de connexion, généralement utilisé pour enregistrer une puce de conversion connectée après l'encodeur, comme une puce de conversion DSI2HDMI |
| Panneau | Fait généralement référence à l'écran, une abstraction de divers dispositifs d'affichage LCD |
| GEM | Gestion et allocation de tampon sous DRM, similaire à ION, DMA BUFFER |

### 2.2 Chemin d'affichage {#22-display-path}

![Figure de la source : 2.2 Affichage du chemin; PDF p. 9](/docs/rockchip-drm-display-driver/assets/en-p9-X162.webp)

### 2.3 Processus d'interaction entre le pilote DRM et libdrm {#23-interaction-process-between-drm-driver-and-libdrm}

![Figure de la source : 2.3 Processus d'interaction entre le pilote DRM et libdrm; PDF p. 10](/docs/rockchip-drm-display-driver/assets/en-p10-X166.webp)

## 3. Pilotes logiciels {#3-software-drivers}

### 3.1 Pilote U-Boot {#31-u-boot-driver}

Le pilote d'affichage dans U-Boot fournit principalement deux fonctions : l'affichage du logo de démarrage et l'affichage de l'interface de chargement.

Sur la plateforme Rockchip, le logo de démarrage est généralement divisé en deux étapes : l'affichage du logo U-Boot et l'affichage du logo Kernel.

![Figure de la source: 3.1 Pilote U-Boot; PDF p. 10](/docs/rockchip-drm-display-driver/assets/en-p10-X167.webp)

Logo U-Boot par défaut

![Figure de la source: 3.1 Pilote U-Boot; PDF p. 11](/docs/rockchip-drm-display-driver/assets/en-p11-X173.webp)

Logo du noyau par défaut

Ces deux images LOGO sont placées par défaut dans le répertoire racine du noyau Linux (logo.bmp et logo_kernel.bmp). Lorsque le noyau Linux est compilé, elles seront emballées dans resource.img puis dans Boot.img.

Lorsque U-Boot démarre, il charge ces deux fichiers en mémoire. Le LOGO U-Boot est affiché pendant l'étape U-Boot et l'adresse du LOGO du noyau en mémoire est transmise par U-Boot au noyau Linux, qui est affichée pendant l'étape d'initialisation du pilote drm du noyau Linux.

#### 3.1.1 Répertoire des pilotes {#311-driver-directory}

```text
drivers/video/drm/
```

#### 3.1.2 Fichiers du pilote {#312-driver-files}

| Chauffeur | Fichier |
| --- | --- |
| Noyau | rockchip_display.c rockchip_crtc.c rockchip_connector.c rockchip_phy.c rockchip_panel.c rockchip_bridge.c |
| VOP | rockchip_vop.c rockchip_vop_reg.c rockchip_vop2.c rockchip_vop2_reg.c |
| RGB | rockchip_rgb.c inno_video_combo_phy.c |
| LVDS | rockchip_lvds.c inno_video_combo_phy.c |
| MIPI-DSI | drm_mipi_dsi.c dw_mipi_dsi2.c inno_mipi_phy.c inno_video_combo_phy.c samsung_mipi_dcphy.c |
| eDP | rockchip_analogix_dp.c rockchip_analogix_dp_reg.c |
| HDMI | dw_hdmi.c rockchip_dw_hdmi.c rockchip-inno-hdmi-phy.c inno_hdmi.c dw_hdmi_qp.c rockchip_dw_hdmi_qp.c phy-rockchip-samsung-hdptx-hdmi.c |
| TVE /CVBS | rockchip_drm_tve.c |
| DP | dw-dp.c drm_dp_helper.c phy-rockchip-usbdp.c |

Les fichiers de pilotes ci-dessus peuvent être légèrement ajustés dans différentes versions d'U-Boot, mais la plupart des fichiers de pilotes et des parties du framework restent fondamentalement inchangés. Vous pouvez ajuster en fonction de la situation réelle lors de la référence.

#### 3.1.3 Description de l'interface {#313-interface-description}

1\. Afficher le logo U-Boot

```text
void rockchip_show_logo(void)
```

2\. Affiche une image bmp spécifiée, qui est principalement utilisée pour afficher le logo de chargement actuellement

```text
void rockchip_show_bmp(const char *bmp)
```

3\. Passez certaines variables déterminées en U-Boot au noyau en modifiant le fichier dtb, y compris la taille, l'adresse, le format, la sortie

timing d'analyse et configuration de sur-analyse du logo du noyau, etc.

```text
void rockchip_display_fixup(void *blob)
```

#### 3.1.4 Description de l'application d'affichage du logo {#314-logo-display-application-description}

1\. Activer le logo U-Boot

Le logo est contrôlé par le nœud route_xxx de l'interface d'affichage correspondante dans les dts du noyau Linux (le module d'affichage U-Boot et le noyau Linux partagent le même dtb). Ici, xxx peut être dsi, edp, hdmi, lvds. Spécifiquement, veuillez rechercher le mot-clé de route dans les dts.

En prenant le MIPI DSI0 comme exemple, trouvez le nœud route_dsi0 dans le fichier dts correspondant de niveau de carte et définissez l'état à "OKY":

```text
&route_dsi0 {
     status = "okay";
     connect = <&vp3_out_dsi0>;
};
```

L'attribut connect fait référence à la description détaillée dans le chapitre Configuration DTS plus loin.

2\. Configurer le logo U-Boot pour afficher l'écran complet

Le logo est centré par défaut. Si un affichage plein écran est requis, modifiez le nœud de route de l'interface correspondante.

Par exemple, si vous avez besoin d'afficher la sortie du logo sur l'écran complet DSI0, modifiez l'attribut logo,mode de route_dis0 à -pleinscreen.

![Figure de la source : 3.1.4 Description de l'application de l'affichage du logo; PDF p. 13](/docs/rockchip-drm-display-driver/assets/en-p13-X187.webp)

3\. Exigences relatives à l'image du logo

Le logo U-Boot et le logo Linux Kernel ont la même résolution. Puisque la largeur virtuelle VOP est en unités de mots, la largeur de la résolution doit être alignée sur 4 pixels. Pour les écrans qui ne sont pas alignés sur 4 pixels et qui doivent être affichés en plein écran, l'image peut être alignée vers le bas à 4 pixels, et en même temps, configurer logo,mode = "plein écran"

Seules les images bmp 8 bits, 16 bits, 24 bits et 32 bits sont prises en charge ;

Le logo U-Boot et le logo Linux Kernel doivent être activés en même temps, c'est-à-dire que logo.bmp et logo_kernel.bmp doivent être fournis.

4\. Confirmation du journal de démarrage

Si la fonction de logo est activée et fonctionne bien, vous verrez un journal similaire au suivant pendant l'étape U-Boot :

```text
Rockchip UBOOT DRM driver version: v1.0.1
vp0 have layer nr:2[0 2 ], primary plane: 2
vp1 have layer nr:2[1 3 ], primary plane: 3
vp2 have layer nr:2[6 8 ], primary plane: 8
vp3 have layer nr:2[7 9 ], primary plane: 9
Using display timing dts
dsi@fde20000: detailed mode clock 132000 kHz, flags[a]
  H: 1080 1095 1099 1129
  V: 1920 1935 1937 1952
bus_format: 100e
VOP update mode to: 1080x1920p0, type: MIPI0 for VP3
VOP VP3 enable Esmart3[654x270->654x270@213x825] fmt[2] addr[0xedf04000]
final DSI-Link bandwidth: 880000 Kbps x 4
......
hdmi_select_link_config use tmds mode
mode:1920x1080 bus_format:0x100a
hdmi@fde80000: detailed mode clock 148500 kHz, flags[5]
  H: 1920 2008 2052 2200
  V: 1080 1084 1089 1125
bus_format: 100a
VOP update mode to: 1920x1080p0, type: HDMI0 for VP0
......
VOP VP0 enable Esmart0[654x270->654x270@633x405] fmt[2] addr[0xedf04000]
......
CLK: (uboot. arm: enter 1200000 KHz, init 1200000 KHz, kernel 0N/A)
```

On peut voir que le logo est affiché sur VP0 et VP3.

La résolution d'affichage de VP0 est 1920 x 1080, et l'interface d'affichage est HDMI.

La résolution d'affichage de VP3 est de 1080 x 1920, et l'interface d'affichage est MIPI DSI.

La taille du logo affiché est de 654 x 270.

5\. Comment faire pivoter le logo par un angle fixe

Si, pour des raisons de portrait ou d'écran de paysage, vous voulez que le logo soit tourné par un certain angle pour l'affichage, vous pouvez le faire tourner sur un PC, l'enregistrer comme une nouvelle image, puis remplacer logo.bmp et kernel_logo.bmp dans le projet du noyau;

6\. Affichage du logo en mode Split

Le mode fractionnement signifie qu'un crtc est connecté à deux connecteurs pour connecter deux écrans. Si vous voulez que les écrans gauche et droit affichent différents contenus et soient appliqués dans une image complète, vous pouvez épandre les images d'écran gauche et droite sur un PC, les enregistrer comme une image complète, puis remplacer logo.bmp et kernel_logo.bmp dans le projet du noyau;

7\. Comment afficher une seule image

Si vous voulez afficher une seule image pendant les étapes uboot et noyau, vous pouvez soit faire logo.bmp et kernel_logo.bmp utiliser la même image ou configurer les attributs "logo,uboot" et "logo,kernel" sous le nœud de route du fichier dts à la même image;

8\. Comment prendre en charge la fonction d'affichage du logo de résolution 4K

Le débrouillement de chaque plateforme ne peut pas supporter l'affichage normal des images de logo 4K. Le port série aura un journal similaire à celui qui suit:

```text
......
bmp[logo.bmp] size[23MB] is over the limitation MAX_IMAGE_BYTES[8MB]
failed to display uboot logo
CLK: (uboot. arm: enter 1008000 KHz, init 1008000 KHz, kernel 0N/A)
 bpll 816000 KHz
 lpll 816000 KHz
......
```

En prenant la plateforme RK3576 comme exemple, les modifications suivantes sont nécessaires :

```text
diff --git a/drivers/video/drm/rockchip_display.c b/drivers/video/drm/rockchip_display.c
index b1773ba6942..d1606db1ba5 100644
--- a/drivers/video/drm/rockchip_display.c
+++ b/drivers/video/drm/rockchip_display.c
@@ -52,7 +52,7 @@
#define RK_BLK_SIZE 512
#define BMP_PROCESSED_FLAG 8399
#define BYTES_PER_PIXEL sizeof(uint32_t)
-#define MAX_IMAGE_BYTES (8 * 1024 * 1024)
+#define MAX_IMAGE_BYTES (32 * 1024 * 1024)
DECLARE_GLOBAL_DATA_PTR;
static LIST_HEAD(rockchip_display_list);
diff --git a/include/configs/rk3576_common.h b/include/configs/rk3576_common.h
index 16abba314c5..b4a8ec3b898 100644
--- a/include/configs/rk3576_common.h
+++ b/include/configs/rk3576_common.h
@@ -22,7 +22,7 @@
#endif
#define CONFIG_SPL_LOAD_FIT_ADDRESS 0x42000000

-#define CONFIG_SYS_MALLOC_LEN (32 << 20)
+#define CONFIG_SYS_MALLOC_LEN (32 << 21)
#define CONFIG_SYS_CBSIZE 1024
#ifdef CONFIG_SUPPORT_USBPLUG
```

Et l'élément de configuration CONFIG_DRM_MEM_RESERVED_SIZE_MBYTES doit être modifié en 64 MB.

Les raisons des modifications ci-dessus sont les suivantes :

(1) Compte tenu de l'occupation de la mémoire et de la configuration de la table de partition par défaut, il n'est pas recommandé d'utiliser une image de logo BMP trop grande. Par conséquent, MAX_IMAGE_BYTES est limité à 8 MB. Pour les images de plus grande taille, les images BMP au format BI_RLE4/BI_RLE8 sont recommandées.

(2) La taille d'une image BMP commune 4K BI_RGB 24bpp est de 24 MB. La taille par défaut du tas de malloc de chaque plate-forme est généralement 32 MB, et les fonctions liées au décodage BMP peuvent ne pas être en mesure de s'appliquer pour la mémoire.

(3) Pour assurer une transition en douceur du logo U-Boot à l'affichage du logo Kernel, les deux images de logo ont généralement la même résolution et le même format. De cette façon, la taille de la zone mémoire réservée à la fonction d'affichage du logo (déterminée par CONFIG_DRM_MEM_RESERVED_SIZE_MBYTES, qui est 32 MB par défaut) ne suffit pas.

9\. Comment faire afficher différents écrans différents contenus

Vous pouvez vous référer à la méthode suivante pour modifier, regrouper de nouvelles images dans resource.img et modifier le fichier dts correspondant :

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -854,7 +854,7 @@ &display_subsystem {
     route {
         route_dp1: route-dp1 {
              status = "disabled";
-             logo,uboot = "logo.bmp";
+             logo,uboot = "logo_new.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
--- a/scripts/mkimg
+++ b/scripts/mkimg
+LOGO_NEW_PATH=${srctree}/logo_new.bmp
+[ -f ${LOGO_NEW_PATH} ] && LOGO_NEW=logo_new.bmp
+
LOGO_KERNEL_PATH=${srctree}/logo_kernel.bmp
[ -f ${LOGO_KERNEL_PATH} ] && LOGO_KERNEL=logo_kernel.bmp
@@ -233,6 +236,9 @@ if [ -x ${srctree}/scripts/bmpconvert ]; then
     if [ -f ${LOGO_PATH} ]; then
         ${srctree}/scripts/bmpconvert ${LOGO_PATH};
     fi
+    if [ -f ${LOGO_NEW_PATH} ]; then
+        ${srctree}/scripts/bmpconvert ${LOGO_NEW_PATH};
+    fi
@@ -242,12 +248,15 @@ if [ "${srctree}" != "${objtree}" ]; then
     if [ -f ${LOGO_PATH} ]; then
         cp -a ${LOGO_PATH} ${objtree}/;
     fi
+    if [ -f ${LOGO_NEW_PATH} ]; then
+        cp -a ${LOGO_NEW_PATH} ${objtree}/;
+    fi
fi
-scripts/resource_tool ${DTB_PATH} ${LOGO} ${LOGO_KERNEL} >/dev/null
-echo " Image: resource.img (with ${DTB} ${LOGO} ${LOGO_KERNEL}) is ready"
+scripts/resource_tool ${DTB_PATH} ${LOGO} ${LOGO_NEW} ${LOGO_KERNEL} >/dev/null
+echo " Image: resource.img (with ${DTB} ${LOGO} ${LOGO_NEW} ${LOGO_KERNEL}) is ready"
```

#### 3.1.5 Description de l'application de console vidéo {#315-video-console-application-description}

Cette fonction est utilisée pour afficher les journaux de démarrage U-Boot et l'interface de ligne de commande sur l'écran ou le moniteur. Dans le chapitre 《U-Boot Driver》, il est mentionné que la fonction d'affichage du logo est divisée en deux étapes : le logo U-Boot et le logo du noyau. Après avoir activé la fonction Console vidéo, l'affichage du logo U-Boot sera remplacé par l'affichage du texte de la console vidéo, tandis que le logo du noyau sera toujours affiché normalement.

Configuration DTS : reportez-vous à la description de la configuration DTS à l'étape 1 de 《Description de l'application d'affichage du logo》 pour activer la fonction d'affichage U-Boot.

Configuration defconfig :

Activer la configuration de la console vidéo :

```text
/* enable the video console */
CONFIG_ROCKCHIP_VIDCONSOLE=y
```

Configurez la résolution et BPP (Bits Per Pixel) de la console vidéo. Prenons 1920x1080 16bpp comme exemple:

```text
/* the resolution of the video console */
CONFIG_ROCKCHIP_VIDCONSOLE_WIDTH=1920
CONFIG_ROCKCHIP_VIDCONSOLE_HEIGHT=1080

/* the bits per pixel the of video console */
CONFIG_ROCKCHIP_VIDCONSOLE_BPP32 is not set
CONFIG_ROCKCHIP_VIDCONSOLE_BPP16=y
CONFIG_ROCKCHIP_VIDCONSOLE_BPP8 is not set
```

Si elle n'est pas spécifiée, la résolution horizontale par défaut est la valeur minimale des résolutions horizontales des écrans ou moniteurs correspondants dans chaque chemin d'affichage, et la résolution verticale est également la valeur minimale de leurs résolutions verticales. Ceci permet de garantir la minimisation de la taille du framebuffer par défaut.

En prenant RK3588 comme exemple, en supposant que la résolution de sortie de VP0 HDMI0 est 1920x1080 et que la résolution de sortie de VP3 DSI0 est 1080x1920, la résolution par défaut de la console vidéo est actuellement 1080x1080.

S'il n'est pas spécifié, le BPP est de 32 par défaut.

Configurez la taille du tampon de cadre de la console vidéo. La formule de calcul est la suivante:

`size = width × height × bpp / (8 × 1024 × 1024)`

En prenant comme exemple la configuration de 1920x1080 32bpp :

`size = 1920 × 1080 × 32 / (8 × 1024 × 1024) = 8 MB`

```text
/* the framebuffer size of video console */
CONFIG_ROCKCHIP_VIDCONSOLE_MEM_RESERVED_SIZE_MBYTES=8
```

Si elle n'est pas spécifiée, la taille par défaut du tampon est de 16M. Si la taille de tampon requise par la console vidéo (en prenant par exemple 3840x2160 32bpp) dépasse la valeur par défaut, un message d'erreur sera envoyé comme suit et il reviendra à l'écran du logo U-Boot :

```text
......
video console fb size [33177600 Bytes] is over reserved [16777216 Bytes], then back to show uboot logo
......
```

#### 3.1.6 Analyser le problème de scintillement de l'écran ou d'absence d'affichage lors de la transition du logo U-Boot au logo du noyau Linux {#316-analyze-the-screen-flickering-or-no-display-problem-during-the-transition-from-u-boot-logo-to-linux-kernel-logo}

1\. Vérifier si le pilote DRM est chargé normalement

Pendant le processus de chargement du pilote de la MRD, certaines ressources peuvent ne pas être prêtes, ce qui entraîne l'échec du pilote de la MRD à se lier. Il peut y avoir un journal semblable à ce qui suit :

```text
[1.792387] dw-mipi-dsi2 fde20000.dsi: [drm:dw_mipi_dsi2_bind] *ERROR* Failed to find panel or bridge: -517
```

Ce journal indique que le panneau ou le pont n'est pas prêt pour le moment. Le cadre normal du pilote tentera de se lier à nouveau après un certain temps. Cependant, si le journal suivant apparaît enfin, il indique que le pilote de drm a été chargé avec succès. Dans ce cas, nous n'avons pas besoin de trop nous soucier du log d'une ou deux défaillances de liaison au début:

```text
[2.566831] rockchip-drm display-subsystem: [drm] fb0: rockchipdrmfb frame buffer device
```

Si le journal de démarrage continue d'afficher le journal des échecs de liaison, vous devrez peut-être vérifier votre configuration dts. Dans les produits, les problèmes les plus courants sont que le port GPIO est d'abord enregistré par d'autres appareils, que la compatibilité du panneau n'est pas configurée correctement, ce qui entraîne l'échec de l'enregistrement du panneau, et que l'enregistrement du pilote de rétroéclairage échoue, etc.

Si les informations d'échec suivantes liées au logo apparaissent dans le journal du noyau Linux, elles doivent être soigneusement analysées en combinaison avec le code :

```text
rockchip-drm display-subsystem: failed to parse resources for logo display
rockchip-drm display-subsystem: connector[HDMI-A-1] can't found any modes
rockchip-drm display-subsystem: can't not find any logo display
rockchip-drm display-subsystem: failed to show loader logo
```

2\. Conversion de fréquence de DDR menant à un alignement d'écran ou à un désalignement d'affichage

(1) Essayez de fermer le nœud de conversion de fréquence DDR dans le fichier dts pour s'assurer qu'aucune conversion de fréquence DDR n'est effectuée au stade du noyau. La méthode de modification est la suivante:

```text
&dmc {
  status = "disabled";
};
```

(2) Essayez de fermer le réglage de la fréquence DCLK pendant la conversion de fréquence DDR. La méthode de modification est la suivante:

```text
&dmc {
  vop-dclk-mode = <1>;
};
```

3\. Cause des changements dans l'arborescence

Dans certaines plateformes, la configuration de l'arborescence clk en U-Boot et le noyau sont indépendants. Si les stratégies clk des deux pilotes sont incohérentes, le clk d'écran peut se produire lorsque le noyau Linux est réinitialisé. En prenant RK3399 comme exemple, il peut être confirmé comme suit:

(1) Ajouter le temps(1); à l'entrée de la fonction rk3399_clk_init()@kernel/drivers/clk/rockchip/clk-rk3399.c pour confirmer s'il y a un problème de screen-flicking;

(2) Ajouter le temps(1) à la fin de la fonction rk3399_clk_init()@kernel/drivers/clk/rockchip/clk-rk3399.c pour confirmer s'il y a un problème de screen-flicker;

(3) S'il n'y a pas de phénomène de scintillement d'écran à l'étape (1) mais qu'il y a un phénomène de scintillement d'écran à l'étape (2), il peut être fondamentalement confirmé que le problème de scintillement d'écran est causé par des changements dans l'arborescence clk. Vous pouvez contacter directement le responsable du cru de plateforme correspondant ou déposer une redmine et préciser qu'elle est transférée au responsable de pll.

4\. Cause de l'arrêt d'horloge

Il peut y avoir des problèmes dans le processus ou les bogues logiciels qui font que certaines horloges nécessaires ne sont pas activées lorsque le pilote est enregistré. Par conséquent, ces horloges sont automatiquement désactivées par le cadre après les sorties du noyau, ce qui entraîne des anomalies d'affichage. Vous pouvez essayer la modification suivante pour garder l'horloge allumée par défaut pour les tests :

Dans le fichier dts, trouvez le nœud choisi et ajoutez clk_ignore_unused à la fin des bootargs, par exemple : bootargs = "xxxx clk_ignore_unused";

![Figure source : 3.1.6 Analyser le problème de flicker ou de non-affichage de l'écran pendant la transition du logo U-Boot au logo Linux Kernel; PDF p. 18](/docs/rockchip-drm-display-driver/assets/en-p18-X212.webp)

5\. Différentes tailles de logo U-Boot et de photos de logo de noyau

La plateforme Rockchip exige que le logo U-Boot et les images du logo du noyau aient la même taille de résolution. Si le logo U- Boot s'affiche normalement mais qu'il y a un affichage anormal dans l'étape du noyau, vous pouvez confirmer si les résolutions de logo.bmp et logo_kernel.bmp dans le répertoire du noyau sont cohérentes;

![Figure source : 3.1.6 Analyser le problème de flicker ou de non-affichage de l'écran pendant la transition du logo U-Boot au logo Linux Kernel; PDF p. 18](/docs/rockchip-drm-display-driver/assets/en-p18-X213.webp)

6\. Quelques GPIO de puissance réinitialisés pendant l'initialisation du noyau

Il y a de nombreuses raisons possibles à ce problème. En général, pendant le processus de portage d'un nouveau projet, il est nécessaire de confirmer en temps opportun si la puissance GPIO liée à l'affichage est en conflit avec d'autres modules;

Si le DTS est confirmé être correct, vous pouvez rechercher des mots-clés dans le port série dans le code du noyau. Utilisez la méthode de recherche binaire pour définir un point d'arrêt à la position de chargement de chaque module et confirmer progressivement le point qui cause le problème de clignotement de l'écran;

7\. Problème de configuration des priorités VOP

Si la priorité VOP n'est pas configurée au maximum, il est possible que le bus soit préempté par d'autres IP pendant la phase de chargement du noyau, ce qui entraînerait un scintillement de l'écran. Ce problème est généralement résolu avant la sortie du SDK.

8\. Puissance et signaux liés aux essais

Si les méthodes ci-dessus ne détectent pas le problème de scintillement de l'écran, veuillez utiliser un oscilloscope pour capturer les formes d'onde de CLK, DATA, d'alimentation et autres signaux associés de l'U-Boot à l'étape du noyau et soumettre une redmine.

### 3.2 Pilote du noyau {#32-kernel-driver}

#### 3.2.1 Répertoire des pilotes {#321-driver-directory}

```text
drivers/gpu/drm/rockchip/
drivers/gpu/drm/bridge/analogix/
drivers/gpu/drm/bridge/synopsys/
drivers/phy/rockchip/
```

#### 3.2.2 Fichiers du pilote {#322-driver-files}

| Chauffeur | Fichier | Doc |
| --- | --- | --- |
| Noyau | rockchip_drm_drv.c rockchip_drm_fb.c rockchip_drm_fbdev.c rockchip_drm_gem.c rockchip_drm_logo.c rockchip_drm_direct_show.c panel-simple.c | rockchip-drm.txt ou rochip-drm.yaml |
| VOP | rockchip_drm_vop.c rockchip_vop_reg.c rockchip_drm_vop2.c rockchip_vop2_reg.c | rockchip-vop.txt ou rockchip-vop.yaml |
| RGB | rocckhip_rgb.c phy-rockchip-inno-video-combo-phy.c | rockchip-rgb.txt |
| LVDS | rockchip_lvds.c phy-rockchip-inno-video-combo-phy.c | rockchip-lvds.txt |
| MIPI-DSI | dw-mipi-dsi.c phy-rockchip-inno-dsidphy.c phy-rockchip-inno-video-combo-phy.c dw-mipi-dsi2-rockchip.c phy-rockchip-samsung-dcphy.c | dw_mipi_dsi_rockchip.txt phy-rockchip-inno-mipi-dphy.txt |
| eDP | analogix_dp_core.c analogix_dp-rockchip.c analogix_dp_reg.c phy-rockchip-dp.c | analogix_dp-rockchip.txt analogix_dp.txt rockchip-dp-phy.txt |
| DP | cdn-dp-core.c cdn-dp-reg.c dw-dp.c phy-rockchip-usbdp.c phy-rockchip-samsung-hdptx-hdmi.c | cdn-dp-rockchip.txt |
| HDMI | inno_hdmi.c dw-hdmi.c dw_hdmi-rockchip.c phy-rockchip-inno-hdmi-phy.c dw-hdmi-qp.c phy-rockchip-samsung-hdptx-hdmi.c | inno_hdmi-rockchip.txt dw_hdmi-rockchip.txt phy-rockchip-inno-hdmi-phy.txt |
| TVE/CVBS | rockchip_drm_tve.c | rockchip_drm_tve.txt |

Les fichiers de pilotes ci-dessus peuvent être légèrement ajustés dans différentes versions du noyau, mais la plupart des fichiers de pilotes et des parties du framework restent fondamentalement inchangés. Vous pouvez ajuster en fonction de la situation réelle lors de la référence.

#### 3.2.3 Processus de chargement du pilote {#323-driver-loading-process}

![Figure de la source : 3.2.3 Processus de chargement du pilote; PDF p. 20](/docs/rockchip-drm-display-driver/assets/en-p20-X221.webp)

Il convient de noter que le pilote DRM est une combinaison de pilotes pour une série de modules liés à l'affichage. Il comprend des modules dépendants sur le chemin d'affichage tels que le rétroéclairage, le panneau, le RVB, lvds, dsi, edp, lvds, hdmi, vop, etc. Ce n'est que lorsque ces modules mutuellement dépendants sont tous chargés que l'ensemble du système DRM peut démarrer avec succès.

En raison de ces relations complexes de dépendance, lors de l'initialisation du système drm, une certaine ressource peut ne pas être prête temporairement, ce qui entraîne un certain module ne pouvant pas être chargé sans problème. Pour résoudre ce problème, le pilote drm utilise le mécanisme de sonde différé dans le pilote Linux. Lorsqu'il est constaté qu'une ressource dépendante n'est pas prête, le pilote retourne - EPROBE_DEFER(-517) puis quitte. Le noyau Linux essaiera de charger ce pilote plus tard jusqu'à ce que la ressource dépendante soit prête et que le pilote soit chargé avec succès.

```text
[1.747190] rockchip-drm display-subsystem: bound fdd90000.vop (ops vop2_component_ops)
[1.747877] dwhdmi-rockchip fde80000.hdmi: registered ddc I2C bus driver
[1.748022] rockchip-drm display-subsystem: bound fde80000.hdmi (ops dw_hdmi_rockchip_ops)
[1.748676] dwhdmi-rockchip fdea0000.hdmi: registered ddc I2C bus driver
[1.748807] rockchip-drm display-subsystem: bound fdea0000.hdmi (ops dw_hdmi_rockchip_ops)
[1.748840] dw-mipi-dsi2 : [drm:dw_mipi_dsi2_bind] *ERROR* Failed to find panel or bridge: -517
[1.755174] panel-simple-dsi fde20000.dsi.0: failed to get power regulator: -517
[1.759296] brd: module loaded
[1.764374] loop: module loaded
[1.764528] zram: Added device: zram0
[1.764698] system_heap: orders[0] = 6
[2.248871] imx415 5-001a: supply dovdd not found, using dummy regulator
[2.416673] rockchip-drm display-subsystem: bound fdd90000.vop (ops vop2_component_ops)
[2.418711] dwhdmi-rockchip fde80000.hdmi: registered ddc I2C bus driver
[2.420336] rockchip-drm display-subsystem: bound fde80000.hdmi (ops dw_hdmi_rockchip_ops)
[2.421725] dwhdmi-rockchip fdea0000.hdmi: registered ddc I2C bus driver
[2.422291] rockchip-drm display-subsystem: bound fdea0000.hdmi (ops dw_hdmi_rockchip_ops)
[2.422318] dw-mipi-dsi2 : [drm:dw_mipi_dsi2_bind] *ERROR* Failed to find panel or bridge: -517
[2.433888] input: adc-keys as /devices/platform/adc-keys/input/input3
[2.466237] rockchip-drm display-subsystem: bound fdd90000.vop (ops vop2_component_ops)
[2.468705] dwhdmi-rockchip fde80000.hdmi: registered ddc I2C bus driver
[2.469751] rockchip-drm display-subsystem: bound fde80000.hnd fde20000.dsi (ops dw_mipi_dsi2_ops)
[2.472282] rockchip-drm display-subsystem: bound fde50000.dp (ops dw_dp_component_ops)
[2.472319] rockchip-drm display-subsystem: bound fde60000.dp (ops dw_dp_component_ops)
[2.531892] rockchip-drm display-subsystem: [drm] fb0: rockchipdrmfb frame buffer device
[2.532850] [drm] Initialized rockchip 3.0.0 20140818 for display-subsystem on minor 0
```

À partir du journal ci-dessus, on peut voir que dans les 6e et 18e lignes, le pilote mipi dsi retourne -EPROBE_DEFER et sort parce qu'il ne trouve pas le panneau ou le pont, une ressource dépendante. Jusqu'à la 23e ligne, le pilote dsi se lie avec succès après avoir obtenu la ressource dépendante, et enfin, nous voyons le journal standard indiquant que le pilote drm entier est chargé.

```text
[2.532850] [drm] Initialized rockchip 3.0.0 20140818 for display-subsystem on minor 0
```

#### 3.2.4 Configuration DTS {#324-dts-configuration}

##### 3.2.4.1 Configuration de base {#3241-basic-configuration}

Sur un SOC, il peut y avoir plusieurs modules VOP, HDMI, eDP, DP, MIPI et Panel. Selon la définition spécifique du produit, un produit peut seulement avoir besoin d'utiliser certains de ces modules pour former le chemin d'affichage. Les modules utilisés spécifiquement et la façon dont ces modules sont connectés sont configurés par dts.

Dans le dtsi de base de chaque SoC qui prend en charge la fonction drm, il y aura le nœud display_subsystem suivant:

```text
display_subsystem: display-subsystem {
    compatible = "rockchip,display-subsystem";
    memory-region = <&drm_logo>, <&drm_cubic_lut>;
    memory-region-names = "drm-logo", "drm-cubic-lut";
    ports = <&vop_out>;
    devfreq = <&dmc>;

    route {
         route_dsi0: route-dsi0 {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp0_out_dsi0>;
         };
         route_dsi1: route-dsi1 {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp0_out_dsi1>;
         };
         route_edp: route-edp {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp0_out_edp>;
         };
         route_hdmi: route-hdmi {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp1_out_hdmi>;
         };
         route_lvds: route-lvds {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp1_out_lvds>;
         };
         route_rgb: route-rgb {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp2_out_rgb>;
         };
    };
};
```

Ce nœud contrôle le chargement du pilote rockchip_drm_drv.c.

La région mémoire contrôle l'allocation et le transfert du tampon d'affichage du logo. Cet attribut sera modifié dynamiquement dans U-Boot lors du démarrage du système puis transmis au noyau.

Les nœuds route_xxx contrôlent si la fonction logo de démarrage de chaque interface est activée. Par défaut, elle est dans l'état désactivé.

En prenant le route_rgb comme exemple, les fonctions des attributs associés sont expliquées comme suit:

```text
route_rgb: route-rgb {
  status = "disabled";
     logo,uboot = "logo.bmp";
     logo,kernel = "logo_kernel.bmp";
     logo,mode = "center";
     charge_logo,mode = "center";
     connect = <&vp2_out_rgb>;
};
```

logo,uboot et logo,kernel décrivent les noms des images de logo dans les étapes U-Boot et Kernel, qui doivent correspondre aux ressources d'image réelles.

logo,mode et charege_logo,mode contrôle le mode d'affichage de l'image logo, avec deux modes: centre et plein écran.

connect décrit à quel port vidéo de l'architecture VOP (VOP2.0) ou à quel port vidéo de l'architecture VOP1.0 cette interface d'affichage est connectée. Elle est généralement configurée en fonction de la situation réelle d'utilisation.

La plupart des attributs du nœud display_subsystem ne doivent pas être modifiés. Généralement, seuls les nœuds de logo correspondants doivent être activés ou désactivés selon les exigences réelles du produit.

Le nœud vop :

```text
vop: vop@fe040000 {
  compatible = "rockchip,rk3568-vop";
  reg = <0x0 0xfe040000 0x0 0x3000>, <0x0 0xfe044000 0x0 0x1000>;
  reg-names = "regs", "gamma_lut";
  rockchip,grf = <&grf>;
  interrupts = <GIC_SPI 148 IRQ_TYPE_LEVEL_HIGH>;
  clocks = <&cru ACLK_VOP>, <&cru HCLK_VOP>, <&cru DCLK_VOP0>, <&cru DCLK_VOP1>, <&cru DCLK_VOP2>;
  clock-names = "aclk_vop", "hclk_vop", "dclk_vp0", "dclk_vp1", "dclk_vp2";
  iommus = <&vop_mmu>;
  power-domains = <&power RK3568_PD_VO>;
  status = "disabled";
  vop_out: ports {
     ......
     vp0: port@0 {
       ......
       vp0_out_dsi0: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dsi0_in_vp0>;
       };
       vp0_out_dsi1: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&dsi1_in_vp0>;
       };

       vp0_out_edp: endpoint@2 {
         reg = <2>;
         remote-endpoint = <&edp_in_vp0>;
       };
       vp0_out_hdmi: endpoint@3 {
         reg = <3>;
         remote-endpoint = <&hdmi_in_vp0>;
       };
     };
     vp1: port@1 {
       ......
       vp1_out_dsi0: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dsi0_in_vp1>;
       };

       vp1_out_dsi1: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&dsi1_in_vp1>;
       };

       vp1_out_edp: endpoint@2 {
         reg = <2>;
         remote-endpoint = <&edp_in_vp1>;
       };
       vp1_out_hdmi: endpoint@3 {
         reg = <3>;
         remote-endpoint = <&hdmi_in_vp1>;
       };

       vp1_out_lvds: endpoint@4 {
         reg = <4>;
         remote-endpoint = <&lvds_in_vp1>;
       };
     };
     vp2: port@2 {
       ......
       vp2_out_lvds: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&lvds_in_vp2>;
       };
       vp2_out_rgb: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&rgb_in_vp2>;
       };
     };
  };
};
```

Ce nœud décrit les ressources matérielles VOP et contrôle le chargement du pilote vop rockchip_drm_vop.c/rockchip_drm_vop2.c . Il décrit les relations de connexion de chemin d'affichage suivantes:

![Figure de la source: 3.2.4.1 Configuration de base; PDF p. 25](/docs/rockchip-drm-display-driver/assets/en-p25-X236.webp)

Le nœud de ports vop_out: décrit les canaux de sortie du VOP. vp0/1/2 correspondent aux trois chemins de sortie indépendants du Video Port0/1/2 sur le VOP.

Les nœuds de fin de course sous vp0/1/2 : port décrivent la relation de connexion entre le VP et l'interface d'affichage. En prenant comme exemple la description dts ci-dessus, le noeud vp0 a quatre nœuds : vp0_out_dsi0 , vp0_out_dsi1 , vp0_out_edp , et vp0_out_hdmi , ce qui indique que vp0 peut être connecté à quatre interfaces d'affichage : dsi0, dsi1, edp et hdmi.

Chaque point de départ forme un chemin de connexion avec l'interface d'affichage correspondante via l'attribut distant-endpoint. Par exemple, la connexion avec l'interface d'affichage hdmi:

```text
hdmi: hdmi@fe0a0000 {
  compatible = "rockchip,rk3568-dw-hdmi";
  ......
  status = "disabled";

  ports {
     ......
     port@0 {
       reg = <0>;
       ......
       hdmi_in_vp0: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&vp0_out_hdmi>;
         status = "disabled";
       };
       hdmi_in_vp1: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&vp1_out_hdmi>;
         status = "disabled";
       };
     };
  };
};
```

Combiné avec la description dts ci-dessus, nous savons que sur rk3568, HDMI peut être connecté à vp0 et vp1 de vop.

Il est à noter qu'une interface d'affichage ne peut être connectée qu'à un seul vp à la fois. Par conséquent, dans la configuration spécifique au niveau de la carte, les chemins utilisés doivent être activés dans le dts et les chemins inutilisés doivent être définis sur l'état désactivé.

Par exemple, dans un certain produit, si l'on souhaite connecter HDMI à vp0, les paramètres suivants doivent être effectués dans le dts :

```text
&hdmi {
     status = "okay";
};

&hdmi_in_vp0 {
     status = "okay";
};
&hdmi_in_vp1 {
     status = "disabled";
};

&route_hdmi {
     status = "okay";
     connect = <&vp0_out_hdmi>;
};
```

##### 3.2.4.2 Spécifier la stratégie d'attribution des couches {#3242-specify-layer-allocation-strategy}

VOP2 adopte une architecture d'affichage unifiée. Les ports vidéo indépendants partagent toutes les ressources de couches à l'intérieur du VOP, et ces couches doivent être utilisées exclusivement, c'est-à-dire un certain calque ne peut être occupé que par un seul port vidéo en même temps.

Afin d'utiliser pleinement et rationnellement toutes les ressources de couches, une stratégie d'allocation par défaut de couches est générée en U-Boot en fonction des types d'interface et des quantités configurées dans les dts de produits actuels. Si certains produits ne permettent pas l'affichage du logo U-Boot ou ont des exigences particulières pour l'utilisation des couches, ils peuvent se référer à la méthode d'écriture suivante pour spécifier la stratégie d'attribution des couches dans les dts en fonction de leurs besoins:

rockchip,plane-mask : Spécifiez l'ensemble de masques d'ID de couche alloué à ce VP. Les ID de couche sont définis dans dt- bindings/display/rockchip_vop.h .

rockchip,primary-plane : Spécifiez la couche principale. La couche principale du VP actuel doit être l'un des masques rockchip et plan. On choisit généralement la couche Smart ou Esmart.

Le principe de base de l'allocation des couches est de répartir uniformément toutes les couches (rk3568 a 6 couches et rk3588 a 8 couches) sur chaque VP utilisé. Les VP inutilisés ne sont généralement pas des couches allouées. Étant donné que différents types de couches (Cluster, Esmart, Smart) à l'intérieur du VOP ont des performances et des limites différentes, il est généralement recommandé d'attribuer uniformément les différents types de couches.

La référence d'allocation des couches est typique sur RK3568. La RK3568 VOP a un total de 6 couches (2 Cluster + 2 Esmart + 2 Smart). Cette configuration prend en charge trois écrans différents-affichage. Généralement, nous essayons d'attribuer plus de trois couches à la VP correspondant à l'écran avec les scénarios d'utilisation les plus importants (dans ce cas d'application, c'est VP1), et d'autres interfaces sont attribuées pas moins de deux couches.

```text
#include <dt-bindings/display/rockchip_vop.h> // Layer ID definition header file

&vp0 {
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER1 | 1 << ROCKCHIP_VOP2_SMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART1>;
};

&vp1 {
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER0 | 1 << ROCKCHIP_VOP2_ESMART0 | 1 <<
ROCKCHIP_VOP2_SMART0)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART0>;
};
&vp2 {
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_ESMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_ESMART1>;
};
```

Une fois la configuration effective, les informations d'analyse du masque de plan correspondant peuvent être consultées dans les journaux de démarrage de U-Boot et du noyau Linux au démarrage du système.

```text
Rockchip UBOOT DRM driver version: v1.0.1
VOP have 3 active VP
vp0 have layer nr:2[1 5 ], primary plane: 5
vp1 have layer nr:3[0 2 4 ], primary plane: 4
vp2 have layer nr:1[3 ], primary plane: 3
Using display timing dts
dsi@fe060000: detailed mode clock 132000 kHz, flags[8000000a]
  H: 1080 1095 1097 1127
  V: 1920 1935 1937 1952
bus_format: 100e
VOP update mode to: 1080x1920p0, type: MIPI0 for VP1
VOP VP1 enable Smart0[654x270->654x270@213x825] fmt[2] addr[0x7df04000]
final DSI-Link bandwidth: 876 Mbps x 4
disp info 0, type:11, id:0
xfer: num: 2, addr: 0x50
xfer: num: 2, addr: 0x50
```

```text
[2.314574] panel-simple-dsi fe060000.dsi.0: Specify missing connector_type
[2.315764] rockchip-vop2 : [drm:vop2_bind] vp0 assign plane mask: 0x22, primary plane phy id: 5
[2.315807] rockchip-vop2 : [drm:vop2_bind] vp1 assign plane mask: 0x15, primary plane phy id: 4
[2.315828] rockchip-vop2 : [drm:vop2_bind] vp2 assign plane mask: 0x8, primary plane phy id: 3
[2.316713] rockchip-drm display-subsystem: bound fe040000.vop (ops vop2_component_ops)
[2.317966] rockchip-drm display-subsystem: bound fe0c0000.edp (ops rockchip_dp_component_ops)
[2.318378] dwhdmi-rockchip : Detected HDMI TX controller v2.11a with HDCP (DWC HDMI 2.0 TX PHY)
[2.319625] dwhdmi-rockchip : registered DesignWare HDMI I2C bus driver
[2.321857] rockchip-drm display-subsystem: bound fe0a0000.hdmi (ops dw_hdmi_rockchip_ops)
[2.322069] rockchip-drm display-subsystem: bound fe060000.dsi (ops dw_mipi_dsi_rockchip_ops)
```

###### 3.2.4.2.1 Stratégie d'attribution des couches RK3566 {#32421-rk3566-layer-allocation-strategy}

Dans l'implémentation de RK3566 IC, il y a une différence entre le calque principal et le calque miroir, c'est-à-dire que le calque miroir Cluster1 ne peut récupérer que les données de l'adresse correspondant au calque principal Cluster0. De même, EMart1/Smart1 ne peut récupérer des données que depuis l'adresse correspondant à EMart0/Smart0. Par conséquent, nous devons nous assurer que la couche principale est utilisée en premier. Dans le pilote d'affichage U- Boot des produits normaux, l'attribut plan-masque sera réglé selon le type d'interface d'affichage. Si certains produits ne permettent pas l'affichage du logo U-Boot, ils peuvent être configurés dans les dts selon les règles suivantes :

1\. Pour l'affichage à écran unique, la configuration suivante peut être utilisée:

```text
#include <dt-bindings/display/rockchip_vop.h> // Layer ID definition header file

&vpx { // x depends on the used vp id, such as vp0
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER0 | 1 << ROCKCHIP_VOP2_ESMART0 | 1 <<
ROCKCHIP_VOP2_SMART0 | 1 << ROCKCHIP_VOP2_CLUSTER1 | 1 << ROCKCHIP_VOP2_ESMART1 | 1 << ROCKCHIP_VOP2_SMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART0>;
};
```

2\. Pour l'affichage à deux écrans [RK3566 actuellement seulement les produits Android prennent en charge l'affichage à deux écrans, et les taux de rafraîchissement des deux écrans sont requis pour être les mêmes], nous laissons l'appareil qui ne prend pas en charge le branchement à chaud (c'est-à-dire le chemin d'affichage qui est toujours connecté) utiliser le calque principal, et l'autre chemin utilise le calque miroir:

```text
#include <dt-bindings/display/rockchip_vop.h> // Layer ID definition header file

&vpx { // x depends on the used vp id, such as vp0
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER0 | 1 << ROCKCHIP_VOP2_ESMART0 | 1 <<
ROCKCHIP_VOP2_SMART0)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART0>;
}; // Single-screen or non-hot-plugging main display device in dual-screen display uses the main layer
&vpx { // x depends on the used vp id, such as vp1
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER1 | 1 << ROCKCHIP_VOP2_ESMART1 | 1 <<
ROCKCHIP_VOP2_SMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART1>;
};
```

##### 3.2.4.3 Définir un certain calque comme calque de la souris {#3243-set-a-certain-layer-as-the-mouse-layer}

Si une application utilise l'interface d'affichage Atomic, elle n'a pas besoin de distinguer les types de calques (primaire, superposition, curseur). Il suffit d'utiliser n'importe quelle couche disponible pour différents types d'affichages en fonction des formats pris en charge par les couches.

Cependant, dans le système Linux (non Android), certaines applications utilisent encore l'API héritée. Ces API se soucient des types de couches. Par exemple, le calque principal est utilisé pour afficher l'arrière-plan du bureau, le calque de superposition est utilisé pour lire des vidéos et le calque curseur est utilisé pour afficher la souris.

Le pilote Rockchip drm enregistre uniquement la couche principale et la couche de superposition par défaut et n'enregistre pas la couche de curseur. Si certains systèmes Linux spéciaux souhaitent utiliser la couche curseur, ils peuvent définir l'attribut curseur-win-id sous le nœud vp correspondant dans le dts pour allouer une couche curseur pour le crtc correspondant à ce VP.

```text
&vp0 {
  cursor-win-id = <ROCKCHIP_VOP2_CLUSTER0>;
};
```

Parce que les couches de cluster de RK3566/RK3568 ne prennent en charge que le format AFBC (ne supportent pas les formats RGB/YUV compressés non AFBC. Il est illégal d'envoyer des données d'affichage non AFBC au niveau Cluster dans n'importe quel scénario), si la couche de cluster est spécifiée comme la couche de souris dans le système Linux (buildroot, Debian, etc., systèmes non Android), elle doit être utilisée en conjonction avec la bibliothèque libdrm-cursor fournie par le SDK Linux. Cette bibliothèque peut effectuer la conversion de format de données correspondante selon les caractéristiques de couches spécifiques. Pour des détails spécifiques, veuillez consulter -Rockchip_Developer_Guide_Debian_CN.pdf.

###### 3.2.4.3.1 Relation de connexion entre les couches et les VP {#32431-connection-relationship-between-layers-and-vps}

Pour RK356X/RK3588/RK3562, chaque couche est connectée à n'importe quel VP, et il n'y a pas de configuration particulière. Pour RK3528 et RK3576, tous les calques ne peuvent être connectés à aucun VP. Par conséquent, lors de la configuration du calque du curseur d'un VP, un calque qui peut être connecté au VP actuel doit être sélectionné. Les relations de connexion entre les couches et les VP sur différentes plateformes sont les suivantes :

1\. RK3528

| VP | Calques |
| --- | --- |
| VP0 | Cluster0, Esmart0, Esmart1, Esmart2 |
| VP1 | Esmart2, Esmart3 |

2\. RK3576

| VP | Calques |
| --- | --- |
| VP0 | Cluster0, Cluster1, Esmart0, Esmart2 |
| VP1 | Cluster0, Cluster1, Esmart1, Esmart3 |
| VP2 | Esmart0, Esmart1, Esmart2, Esmart3 |

##### 3.2.4.4 Segmentation des couches esmart {#3244-esmart-layer-segmentation}

Dans RK3528 et RK3576, plusieurs couches intelligentes partagent le tampon de ligne, et il peut être segmenté selon la forme du produit pour supporter différents nombres de couches et performances:

###### 3.2.4.4.1 Segmentation des couches intelligentes RK3528 {#32441-rk3528-esmart-layer-segmentation}

Sur la plateforme RK3528, esmart0/1/2/3 partage le tampon de ligne. La configuration par défaut est : VOP3_ESMART_4K_2K_2K_MODE, c'est-à-dire que, en plus du calque fixe du cluster, esmart0[4k], esmart2[2k] et esmart3[2k] sont également enregistrés. Il peut également être modifié dans les dts selon les exigences du produit. Par exemple, pour le changer en deux couches supportées par 4k, la configuration suivante peut être utilisée :

```text
&vop {
  esmart_lb_mode = /bits/ 8 <1>;
};
```

Description de la configuration :

| esmart_lb_mode | Val | Nombre et performances des couches |
| --- | --- | --- |
| VOP3_ESMART_4K_4K_MODE | 1 | Enregistrez le cluster[4k], esmart0[4k], esmart2[4k] |
| VOP3_ESMART_4K_2K_2K_MODE | 2 | Enregistrez le cluster[4k], esmart0[4k], esmart2[2k], esmart3[2k] |
| VOP3_ESMART_2K_2K_2K_2K_MODE | 3 | Enregistrez le cluster[4k], esmart0[2k], esmart1[2k], esmart2[2k], esmart3[2k] |

###### 3.2.4.4.2 Segmentation des couches intelligentes RK3576 {#32442-rk3576-esmart-layer-segmentation}

Sur la plateforme RK3576, en plus des configurations fixes de Cluster0/1[4k] et esmart0/1[4k], esmart2[2k] et esmart3[2k] partagent également le design de tampon de ligne. La configuration par défaut est de deux couches de 2k. Pour le changer en un calque supporté par 4k, la configuration suivante peut être utilisée :

```text
&vop {
  esmart_lb_mode = /bits/ 8 <4>;
};
```

Description de la configuration :

| esmart_lb_mode | Val | Nombre et performances des couches |
| --- | --- | --- |
| VOP3_ESMART_4K_4K_4K_MODE | 4 | Enregistrez cluster0[4k], cluster1[4k], esmart0[4k], esmart1[4k], esmart2[4k] |
| VOP3_ESMART_4K_4K_2K_2K_MODE | 5 | Enregistrer cluster0[4k], cluster1[4k], esmart0[4k], esmart1[4k], esmart2[2k], esmart3[2k] |

##### 3.2.4.5 Interdire la migration des couches {#3245-prohibit-layer-migration}

RK3568 et RK3588 ne supportent pas la migration libre des couches entre les VP/CRTC pendant l'exécution. Par conséquent, sur la plupart des systèmes Linux (non Android), les couches doivent être configurées pour être exclusivement occupées par un CRTC fixe et ne pas pouvoir migrer dynamiquement entre les CRTCs. Il est donc nécessaire de s'assurer que l'attribut « inactive-win-move » est ajouté sous le nœud vop dans les dts.

```text
&vop {
     disable-win-move;
}
```

Après le démarrage du système, l'attribut crtcs possible de la couche peut être visualisé via modetest . La valeur d'attribut crtcs possible de chaque couche ne doit avoir qu'un seul bit défini, sinon elle ne répond pas aux attentes.

#### 3.2.5 Description de la configuration liée à la gamme de couleurs {#325-color-gamut-related-configuration-description}

Le cadre de pilote DRM du noyau Linux 6.1 a ajouté la définition standard de la gamme de couleurs. Le pilote DRM original a emprunté la définition de la gamme de couleurs de V4L2, qui n'est pas très formelle, et la définition de V4L2 n'est pas facile à comprendre. Par conséquent, dans le noyau Linux 6.1, la définition de la gamme de couleurs du plan de calque a été changée en la définition standard DRM. Voici la description de configuration de la gamme de couleurs de plusieurs versions du noyau de la plate-forme RK basée sur le cadre de pilote DRM:

##### 3.2.5.1 Description de la configuration de la gamme de couleurs du plan {#3251-plane-color-gamut-configuration-description}

1\. Version de noyau avant Linux 6.1

Utiliser l'attribut privé RK : COLOR_SPACE

| Valeur de configuration | Gamme de couleurs | Descriptif |
| --- | --- | --- |
| V4L2_COLORSPACE_SMPTE170M / V4L2_COLORSPACE_470_SYSTEM_M / V4L2_COLORSPACE_470_SYSTEM_BG | BT.601L | Définition V4L2 |
| V4L2_COLORSPACE_REC709 / V4L2_COLORSPACE_SMPTE240M / V4L2_COLORSPACE_DEFAULT | BT.709L | Définition V4L2 |
| V4L2_COLORSPACE_JPEG | BT.601F | Définition V4L2 |
| V4L2_COLORSPACE_BT2020 | BT.2020L | Définition V4L2 |
| V4L2_COLORSPACE_BT709F | BT.709F | Définition privée RK |
| V4L2_COLORSPACE_BT2020F | BT.2020F | Définition privée RK |

2\. Linux 6.1 et versions ultérieures du noyau

Utilisez deux attributs définis par le cadre DRM : COLOR_ENCODING et COLOR_RANGE

COLOR_ENCODING

| Valeur de configuration | Gamme de couleurs | Descriptif |
| --- | --- | --- |
| DRM_COLOR_YCBCR_BT601 | BT.601 | Définition du DRM |
| DRM_COLOR_YCBCR_BT709 | BT.709 | Définition du DRM |
| DRM_COLOR_YCBCR_BT2020 | BT.2020 | Définition du DRM |

COLOR_RANGE

| Valeur de configuration | gamme | Descriptif |
| --- | --- | --- |
| DRM_COLOR_YCBCR_FULL_RANGE | Plein | Définition du DRM |
| DRM_COLOR_YCBCR_LIMITED_RANGE | Limite | Définition du DRM |

##### 3.2.5.2 Description de la configuration de la gamme de couleurs du connecteur {#3252-connector-color-gamut-configuration-description}

1\. Version de noyau avant Linux 5.10

Gamut de couleur utilise l'attribut privé RK : hdmi_output_colorimetry

| Valeur d'attribut | Gamme de couleurs | Descriptif |
| --- | --- | --- |
| HDMI_COLORIMETRY_NONE | Par défaut | Définition privée RK |
| RK_HDMI_COLORIMETRY_BT2020 | BT.2020 | Définition privée RK |

gamme utilise la définition privée RK: hdmi_quant_range

| Valeur de configuration | gamme | Descriptif |
| --- | --- | --- |
| HDMI_QUANTIZATION_RANGE_DEFAULT | Par défaut | Définition privée RK |
| HDMI_QUANTIZATION_RANGE_LIMITED | Limite | Définition privée RK |
| HDMI_QUANTIZATION_RANGE_FULL | Plein | Définition privée RK |

2\. Version du noyau Linux 5.10

La gamme de couleurs utilise l'attribut standard défini par DRM : Colorspace

| Valeur de configuration | Gamme de couleurs | Descriptif |
| --- | --- | --- |
| Par défaut = 0 | Par défaut | Définition du DRM |
| DRM_MODE_COLORIMETRY_SMPTE_170M_YCC | SMPTE_170M_YCC | Définition du DRM |
| DRM_MODE_COLORIMETRY_BT709_YCC | BT709_YCC | Définition du DRM |
| DRM_MODE_COLORIMETRY_XVYCC_601 | XVYCC_601 | Définition du DRM |
| DRM_MODE_COLORIMETRY_XVYCC_709 | XVYCC_709 | Définition du DRM |
| DRM_MODE_COLORIMETRY_SYCC_601 | SYCC_601 | Définition du DRM |
| DRM_MODE_COLORIMETRY_OPYCC_601 | opYCC_601 | Définition du DRM |
| DRM_MODE_COLORIMETRY_OPRGB | opRGB | Définition du DRM |
| DRM_MODE_COLORIMETRY_BT2020_CYCC | BT2020_CYCC | Définition du DRM |
| DRM_MODE_COLORIMETRY_BT2020_RGB | BT2020_RGB | Définition du DRM |
| DRM_MODE_COLORIMETRY_BT2020_YCC | BT2020_YCC | Définition du DRM |
| DRM_MODE_COLORIMETRY_DCI_P3_RGB_D65 | P3_RGB_D65 | Définition du DRM |
| DRM_MODE_COLORIMETRY_DCI_P3_RGB_THEATER | P3_RGB_Theater | Définition du DRM |

Actuellement, le pilote HDMI DRM ne différencie que plusieurs gamuts de couleur de BT2020. Si l'application ne spécifie pas la gamut de couleur BT2020, le pilote spécifiera la gamut de couleur de la sortie HDMI selon différentes résolutions.

gamme utilise la définition privée RK: hdmi_quant_range

| Valeur de configuration | gamme | Descriptif |
| --- | --- | --- |
| HDMI_QUANTIZATION_RANGE_DEFAULT | Par défaut | Définition privée RK |
| HDMI_QUANTIZATION_RANGE_LIMITED | Limite | Définition privée RK |
| HDMI_QUANTIZATION_RANGE_FULL | Plein | Définition privée RK |

3\. Version du noyau Linux 6.1

La gamme de couleurs est la même que celle de la version du noyau Linux 5.10, en utilisant l'attribut standard défini par DRM : Colorspace ;

variate utilise l'attribut privé RK, et le nom de l'attribut est changé de "hdmi_quant_range" à "quant_range", principalement pour la réutilisation avec DP:

| Valeur de configuration | gamme | Descriptif |
| --- | --- | --- |
| HDMI_QUANTIZATION_RANGE_DEFAULT | Par défaut | Définition privée RK |
| HDMI_QUANTIZATION_RANGE_LIMITED | Limite | Définition privée RK |
| HDMI_QUANTIZATION_RANGE_FULL | Plein | Définition privée RK |

##### 3.2.5.3 Autres instructions {#3253-other-instructions}

1\. La configuration du DP est fondamentalement la même que celle du HDMI, et certaines fonctions peuvent encore manquer et seront améliorées à l'avenir;

2\. Différentes versions du noyau peuvent être évaluées en utilisant l'interface standard de Libdrm: drmGetVersion().

| Version du noyau | Numéro de version |
| --- | --- |
| Linux 4.4 | 1.0 |
| Linux 4.19 | 2.0 |
| Linux 5.10 | 3.0 |
| Linux6.1 | 4.0 |

3\. Actuellement, les attributs Plane définis par le cadre DRM ne prennent en compte que les données au format YUV, et la gamme de couleurs du format RGB n'est pas définie. Par conséquent, pour le format RGB, nous utilisons temporairement la définition de la gamme de couleurs de YUV, c'est-à-dire:

Pour les attributs de configuration ordinaires de l'interface utilisateur (SRGB + Full Range): COLOR_ENCODING = DRM_COLOR_YCBCR_BT709, COLOR_RANGE = DRM_COLOR_YCBCR_FULL_RANGE;

## 4. Fonction d'affichage {#4-display-feature}

### 4.1 Fonctionnalités VOP de base de chaque plateforme {#41-basic-vop-features-of-each-platform}

| SOC | Version VOP | 8K | 4K | MMU | i-MODE | A/IFBDC | MULTIAREA | BCSH | gamma | LUT 3D | POST-SCALE | X-miroir |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3066/PX2 | V1.0 | × | × | × | × | × | × | × | √ | × | × | × |
| RK3188/PX3 | V1.0 | × | × | × | × | × | × | × | √ | × | × | × |
| RK3126/RK3126C | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RK3128/PX3SE | V1.0 | × | × | √ | √ | × | × | √ | √ | × | × | × |
| RK3036 | V1.0 | × | × | √ | √ | × | × | √ | √ | × | × | × |
| RK322X/RK312XH | V1.0 | × | √ | √ | √ | × | × | √ | × | × | √ | × |
| RK322XH/RK332X | V1.0 | × | √ | √ | √ | × | × | √ | × | × | √ | × |
| SOFIA 3GR | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RV1108 | V1.0 | × | × | × | √ | × | × | √ | √ | × | × | × |
| RK3288 | V1.0 | × | √ | √ | × | × | √ | √ | √ | × | √ | × |
| RK3368/PX5 | V1.0 | × | √ | √ | × | √ | √ | √ | √ | × | √ | × |
| RK3399 | V1.0 | × | √ | √ | √ | √ | √ | √ | √ | × | √ | × |
| RK3326/PX30 | V1.0 | × | × | √ | √ | √ | √ | √ | √ | × | × | × |
| RK3308 | V1.0 | × | × | × | × | × | × | √ | √ | × | × | × |
| RK1808 | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RV1109/RV1126 | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RV1103/RV1106 | V1.0 | × | × | × | √ | × | × | √ | √ | × | × | × |
| RK356X | V2.0 | × | √ | √ | √ | √ | √ | √ | √ | √ | √ | √ |
| RK3588 | V2.0 | √ | √ | √ | √ | √ | √ | √ | √ | √ | × | √ |
| RK3528 | V3.0 | × | √ | √ | √ | √ | √ | √ | √ | √ | √ | √ |
| RK3562 | V3.0 | × | × | √ | √ | × | √ | √ | √ | √ | √ | √ |
| RK3576 | V3.0 | × | √ | √ | √ | √ | √ | √ | √ | √ | √ | √ |
| RK3506 | V1.0 | × | × | × | √ | × | × | √ | √ | × | × | × |
| RV1126B | V1.0 | × | × | √ | √ | × | × | √ | √ | × | × | × |

### 4.2 Résolution de sortie maximale et normes de protocole des interfaces d'affichage pour chaque plate-forme {#42-maximum-output-resolution-and-protocol-standards-of-display-interfaces-for-each-platform}

| Plateforme | Interface d'affichage | Résolution maximale de sortie | Norme du protocole |
| --- | --- | --- | --- |
| RK3036 | HDMI | 1920 x 1080 à 60 Hz | Prend en charge la norme de protocole HDMI 1.4a |
| RK3036 | CVBS | 720x480i à 60hz/720x576i à 50hz | Prend en charge la sortie standard NTSC/PAL |
| RK312X/PX3SE | RGB | 1280x800 à 60hz | Prise en charge de RGB666/sRGB888 |
| RK312X/PX3SE | LVDS | 1280x800 à 60hz | Prend en charge les formats de données VESA et JEIDA LVDS |
| RK312X/PX3SE | MIPI | 1920 x 1080 à 60 Hz | Prend en charge les normes de protocole DSI v1.0, DCS v1.0, DPHY v1.0 |
| RK312X/PX3SE | HDMI | 1920 x 1080 à 60 Hz | Prend en charge la norme de protocole HDMI 1.4a |
| RK312X/PX3SE | CVBS | 720x480i à 60hz/720x576i à 50hz | Prend en charge la sortie standard NTSC/PAL |
| RK322X/RK312XH | HDMI | 4096x2160 à 60hz | Prend en charge la norme de protocole HDMI 1.4a |
| RK322X/RK312XH | CVBS | 720x480i à 60hz/720x576i à 50hz | Prend en charge la sortie standard NTSC/PAL |
| RK3288 | RGB | 1920 x 1080 à 60 Hz | Prise en charge de GB888/RGB666/sRGB888 |
| RK3288 | LVDS | Unique-canal 1280x800@60hz Double-canal:1920x1080@60hz | Prend en charge les formats de données VESA et JEIDA LVDS |
| RK3288 | eDP | 2560x1600 à 60hz | Prend en charge les normes de protocole DP1.2a et eDP1.3 |
| RK3288 | MIPI | Unique-canal1920x1080@60hz Double-canal:2560x1600@60hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v1.1 |
| RK3288 | HDMI | VOP BIG: 3840x2160@60hz VOP LIT: 1920x1080@60hz | Prend en charge les normes de protocole HDMI 1.4a et 2.0 |
| RK3308 | RGB | 1280x800 à 60hz | Supporte RGB888/RGB666/sRGB888/MCU |
| RK1808 | RGB | 1280x800 à 60hz | Supporte RGB888/RGB666/sRGB888/MCU |
| RK1808 | MIPI | 1280X800@60hz | Prend en charge les normes de protocole DSI v1.0, DCS v1.0, DPHY v1.0 |
| RK322XH/RK332X | HDMI | 3840x2160 à 60hz | Prend en charge les normes de protocole HDMI 1.4a et 2.0 |
| RK322XH/RK332X | CVBS | 720x480i à 60hz/720x576i à 50hz | Prend en charge la sortie standard NTSC/PAL |
| RK3326/px30 | RGB | 1280x800 à 60hz | Supporte RGB888/RGB666/sRGB888/MCU |
| RK3326/px30 | LVDS | 1280x800 à 60hz | Prend en charge les formats de données VESA et JEIDA LVDS |
| RK3326/px30 | MIPI | 1920 x 1080 à 60 Hz | Prend en charge les normes de protocole DSI v1.0, DCS v1.0, DPHY v1.0 |
| RK3368/PX5 | RGB | 1280x800 à 60hz | Supporte RGB888/RGB666/sRGB888/MCU |
| RK3368/PX5 | LVDS | 1280x800 à 60hz | Prend en charge les formats de données VESA et JEIDA LVDS |
| RK3368/PX5 | MIPI | 1920 x 1080 à 60 Hz | Prend en charge les normes de protocole DSI v1.0, DCS v1.0, DPHY v1.0 |
| RK3368/PX5 | eDP | 2560x1600 à 60hz | Prend en charge les normes de protocole DP1.2a et eDP1.3 |
| RK3368/PX5 | HDMI | 4096x2160 à 60hz | Prend en charge les normes de protocole HDMI 1.4a et 2.0 |
| RK3399 | MIPI | Unique-canal:1280x800@60hz Dual-canal:2560x1600@60hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v1.1 |
| RK3399 | eDP | 2560x1600 à 60hz | Prend en charge les normes de protocole DP1.2a et eDP1.3 |
| RK3399 | HDMI | VOP BIG: 4096x2160@60hz VOP LIT: 2560x1600@60hz | Prend en charge les normes de protocole HDMI 1.4a et 2.0a |
| RK3399 | DP | VOP BIG: 3840x2160@60hz VOP LIT: 2560x1600@60hz | Supporte la norme de protocole DP 1.2 |
| RV1109/RV1126 | RGB | 1920 x 1080 à 60 Hz | Prise en charge de RGB888/RGB666/sRGB888/MCU/BT.1120 |
| RV1109/RV1126 | MIPI | 1920 x 1080 à 60 Hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v1.2 |
| RK356X | RGB | 1920 x 1080 à 60 Hz | Prise en charge de RGB888/RGB666/BT.656/BT.1120 |
| RK356X | MIPI | Unique-canal:1920x1080@60hz Dual-canal:2560x1600@60hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v1.1 |
| RK356X | eDP | 2560x1600 à 60hz | Prend en charge les normes de protocole DP 1.2a et eDP 1.3 |
| RK356X | HDMI | 4096x2160 à 60hz | Prend en charge les normes de protocole HDMI 1.4a et 2.0a |
| RK3588 | RGB | 1920 x 1080 à 60 Hz | Prend en charge BT.656/BT.1120 |
| RK3588 | MIPI | 3840x2160 à 60hz | Dual MIPI, prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v2.0, CPHY V1.1 |
| RK3588 | eDP0 | 3840x2160 à 60hz | Dual eDP, prend en charge les normes de protocole DP1.2a et eDP1.3 |
| RK3588 | HDMI | 7680x4320 à 60hz | Double HDMI, prend en charge la norme de protocole HDMI 2.1 |
| RK3588 | DP | 7680x4320 à 30hz | Dual DP, prend en charge la norme de protocole DP1.4 |
| RV1103/RV1106 | RGB | 1280x720@60hz | Prend en charge RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120 |
| RK3528 | HDMI | 4096x2160 à 60hz | Prend en charge la norme du protocole HDMI 2.0 |
| RK3528 | CVBS | 720x480i à 60hz/720x576i à 50hz | Prend en charge la sortie standard NTSC/PAL |
| RK3562 | RGB | 1920 x 1080 à 60 Hz | Prend en charge RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120 |
| RK3562 | MIPI | 2048x1080@60hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v1.2 |
| RK3562 | LVDS | 1280x800 à 60hz | Prend en charge les formats de données VESA et JEIDA LVDS |
| RK3576 | HDMI | 4096x2160 à 120hz | Prend en charge la norme du protocole HDMI 2.1 |
| RK3576 | DP | 4096x2160 à 120hz | Prise en charge de la norme de protocole DP1.4 |
| RK3576 | MIPI | 2560x1600 à 60hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.4, DPHY v2.0 |
| RK3576 | eDP | 4096x2160 à 60hz | Prend en charge les normes de protocole DP1.2 et eDP1.3 |
| RK3576 | RGB | 1920 x 1080 à 60 Hz | Prend en charge RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120 |
| RK3506 | RGB | 1280x720@60hz | Prend en charge RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120 |
| RK3506 | MIPI | 1280x720@60hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v1.2 |
| RV1126B | RGB | 1920 x 1080 à 60 Hz | Prend en charge RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120 |
| RV1126B | MIPI | 1920 x 1080 à 60 Hz | Prend en charge les normes de protocole DSI v1.1, DCS v1.1, DPHY v1.2 |

Remarque :

1. Sur RK3576/RK3588, les PHY de eDP et HDMI sont combo. C'est-à-dire que sur le même produit, si HDMI0 est utilisé, eDP0 ne peut pas être utilisé, et il en va de même pour HDMI1 et eDP1.

### 4.3 Affichage des chemins sur les plateformes VOP2 {#43-display-paths-on-vop2-platforms}

#### 4.3.1 Relation de connexion entre RK3528 VP et chaque interface d'affichage {#431-connection-relationship-between-rk3528-vp-and-each-display-interface}

![Figure source : 4.3.1 Relation de connexion entre RK3528 VP et chaque interface d'affichage; PDF p. 36](/docs/rockchip-drm-display-driver/assets/en-p36-X280.webp)

Parmi eux, la résolution 4K de VP0 est de 4096x2304, et la résolution 576i de VP1 est de 720x576. Pour plus de détails, veuillez consulter les chapitres Interface d'affichage et Processeur de sortie vidéo de -Rockchip RK3528.

#### 4.3.2 Relation de connexion entre RK3562 VP et chaque interface d'affichage {#432-connection-relationship-between-rk3562-vp-and-each-display-interface}

![Figure source : 4.3.2 Relation de connexion entre RK3562 VP et chaque interface d'affichage; PDF p. 37](/docs/rockchip-drm-display-driver/assets/en-p37-X285.webp)

Parmi eux, la résolution 2K de VP0 est de 2048x1080. Pour plus de détails, veuillez consulter les chapitres Interface d'affichage et Processeur de sortie vidéo de la fiche technique -Rockchip RK3562.

#### 4.3.3 Relation de connexion entre RK3568 VP et chaque interface d'affichage {#433-connection-relationship-between-rk3568-vp-and-each-display-interface}

![Figure source : 4.3.3 Relation de connexion entre RK3568 VP et chaque interface d'affichage; PDF p. 37](/docs/rockchip-drm-display-driver/assets/en-p37-X236.webp)

Pour plus de détails, veuillez consulter les chapitres Interface d'affichage et Processeur de sortie vidéo de la fiche technique RK3568 de -.

#### 4.3.4 Relation de connexion entre RK3576 VP et chaque interface d'affichage {#434-connection-relationship-between-rk3576-vp-and-each-display-interface}

![Figure source : 4.3.4 Relation de connexion entre RK3576 VP et chaque interface d'affichage; PDF p. 38](/docs/rockchip-drm-display-driver/assets/en-p38-X290.webp)

Il est à noter que la résolution 2K correspondant à VP1 dans la figure ci-dessus est 2560x1600. Pour plus de détails, veuillez vous référer aux chapitres Interface d'affichage et Processeur de sortie vidéo de la fiche technique -Rockchip RK3576.

#### 4.3.5 Relation de connexion entre RK3588 VP et chaque interface d'affichage {#435-connection-relationship-between-rk3588-vp-and-each-display-interface}

![Figure source : 4.3.5 Relation de connexion entre RK3588 VP et chaque interface d'affichage; PDF p. 38](/docs/rockchip-drm-display-driver/assets/en-p38-X291.webp)

Il est à noter que le HDMI et le DP de RK3588 prennent en charge la sortie 8K. Cependant, dans le mode de sortie 8K, une interface d'affichage doit occuper simultanément VP0 et VP1. Par conséquent, si la sortie d'affichage 8K est requise dans le produit, il faut s'efforcer de ne pas connecter d'autres interfaces d'affichage à VP1. Pour plus de détails, veuillez consulter les chapitres Interface d'affichage et Processeur de sortie vidéo de la fiche technique -Rockchip RK3588.

Veuillez vous référer à la fiche technique -Rockchip RK3588 Afficher l'interface et le processeur de sortie vidéo .

### 4.4 Spécifications d'affichage des puces étendues {#44-display-specifications-of-extended-chips}

#### 4.4.1 RK3566 {#441-rk3566}

Par rapport à RK3568, RK3566 ne prend en charge que le double écran même-affichage, et les exigences pour les écrans sont les suivantes:

Les taux de rafraîchissement des deux écrans doivent être les mêmes.

Les directions d'affichage des deux écrans doivent être les mêmes, c'est-à-dire que les deux sont en mode paysage ou portrait.

Pour l'utilisation de l'écran double écran RK3566, veuillez vous référer à la section Stratégie d'attribution des calques RK3566.

#### 4.4.2 RK3576s {#442-rk3576s}

Par rapport à RK3576, RK3576s ne conserve que le port vidéo0 et les interfaces d'affichage RGB/BT.1120/BT.656/MCU ne sont pas disponibles.

#### 4.4.3 RK3588s {#443-rk3588s}

Par rapport à RK3588, RK3588s n'a pas les interfaces d'affichage HDMI1, DP1 et eDP1.

### 4.5 Stratégies d'allocation d'horloge DCLK de la plate-forme VOP {#45-vop-platform-dclk-clock-allocation-strategies}

#### 4.5.1 Stratégie d'allocation de la RK3399 VOP DCLK {#451-rk3399-vop-dclk-allocation-strategy}

RK3399 possède deux VOP, à savoir VOPB[VOP0] et VOPL[VOP1]. Les LPL qui peuvent être utilisés par les deux VOP sont VPLL/CPLL. Parmi eux, VPLL est un PLL dédié à l'affichage. Plus précisément, pour le chemin HDMI, le DCLK du VOP doit être divisé de VPLL, qui doit être correctement spécifié dans le DTS. Si la configuration DTS est incorrecte, le pilote va changer le chemin HDMI en VPLL et effectuer un processus de commutation de résolution. Phénoménalement, c'est comme un processus d'arrêt et d'activation de l'écran. La configuration de référence du DTS est la suivante:

```text
&hdmi_in_vopl {
  status = "disabled";
};

&hdmi_in_vopb {
  status = "okay";
};
&route_hdmi {
  connect = <&vopb_out_hdmi>;
};

&vopb {
  status = "okay";
  assigned-clocks = <&cru DCLK_VOP0_DIV>;
  /* The dclk parent for VOP->HDMI must from VPLL */
  assigned-clock-parents = <&cru PLL_VPLL>;
};
&vopl {
  status = "okay";
  assigned-clocks = <&cru DCLK_VOP1_DIV>;
  assigned-clock-parents = <&cru PLL_CPLL>;
};
```

#### 4.5.2 Stratégie d'allocation de la RK3528 VOP DCLK {#452-rk3528-vop-dclk-allocation-strategy}

##### 4.5.2.1 Aperçu de la DCLK RK3528 {#4521-rk3528-dclk-overview}

RK3528 possède 2 ports vidéo. L'arbre de crasse du port vidéo est représenté dans la figure suivante:

![Figure de la source : 4.5.2.1 RK3528 DCLK Aperçu; PDF p. 40](/docs/rockchip-drm-display-driver/assets/en-p40-X305.webp)

Pour la dclk sur Video Port0, hdmi_phy_pll ou dclk_vp0_src peuvent être spécifiés comme horloge mère. Pour dclk_vp0_src, soit CPLL ou GPLL peuvent être spécifiés comme horloge mère.

Pour le dclk sur le port vidéo 1, CPLL ou GPLL peuvent être spécifiés comme horloge parent.

Les caractéristiques de hdmi_phy_pll sont les suivantes:

Prend en charge la division de fréquence arbitraire

CPLL et GPLL ont les caractéristiques suivantes :

Partagez la PLL avec d'autres modules IP

Ne prend pas en charge la division de fréquence arbitraire et la fréquence de sortie est un multiple entier de la fréquence PLL

Par défaut, HDMI utilise hdmi_phy_pll comme horloge mère de dclk, qui peut répondre à diverses exigences de fréquence. CVBS n'a que quelques résolutions de sortie fixes, et seulement quelques points de fréquence dclk fixes sont nécessaires. L'utilisation de CPLL ou GPLL comme horloge mère peut répondre aux exigences de fréquence de ces résolutions de sortie.

#### 4.5.3 Stratégie d'allocation de la RK3562 VOP DCLK {#453-rk3562-vop-dclk-allocation-strategy}

##### 4.5.3.1 Aperçu de la DCLK RK3562 {#4531-rk3562-dclk-overview}

RK3562 n'a qu'un seul port vidéo. L'arbre de crasse du port vidéo est représenté dans la figure suivante:

![Figure de la source : 4.5.3.1 RK3562 DCLK Aperçu; PDF p. 41](/docs/rockchip-drm-display-driver/assets/en-p41-X310.webp)

Le dclk peut spécifier l'une des VPLL, GPLL et APLL comme horloge parent. HPLL est actuellement alloué à l'audio pour un usage exclusif et ne peut pas être utilisé par VOP.

VPLL présente les caractéristiques suivantes :

Peut être attribué à VOP pour un usage exclusif

Prend en charge la sortie de n'importe quelle fréquence

VPLL est l'horloge parent par défaut de VP0

GPLL et APLL ont les caractéristiques suivantes :

Partagez la PLL avec d'autres modules IP

Ne prend pas en charge la division de fréquence arbitraire et la fréquence de sortie est un multiple entier de la fréquence PLL

Par défaut, l'utilisation de VPLL comme horloge mère de VP0 peut répondre à diverses exigences en matière de fréquence.

#### 4.5.4 Stratégie d'allocation de la RK3568 VOP DCLK {#454-rk3568-vop-dclk-allocation-strategy}

##### 4.5.4.1 Aperçu de RK3568 DCLK {#4541-rk3568-dclk-overview}

RK3568 possède 3 ports vidéo. L'arbre de chaque port vidéo est représenté dans la figure suivante :

![Figure de la source : 4.5.4.1 RK3568 DCLK Aperçu; PDF p. 41](/docs/rockchip-drm-display-driver/assets/en-p41-X311.webp)

Pour le dclk sur tous les ports vidéo, n'importe lequel des VPLL, GPLL, CPLL et HPLL peut être spécifié comme horloge parent.

VPLL et HPLL ont les caractéristiques suivantes :

Peut être attribué à VOP pour un usage exclusif

Prise en charge de la sortie de n'importe quelle fréquence

HPLL est alloué à VP0 par défaut dans le DTS, et VPLL est attribué à VP1 par défaut dans le DTS:

```text
assigned-clocks = <&cru DCLK_VOP0>, <&cru DCLK_VOP1>, <&cru DCLK_VOP2>;
assigned-clock-parents = <&pmucru PLL_HPLL>, <&cru PLL_VPLL>, <&cru PLL_GPLL>;
```

GPLL et CPLL ont les caractéristiques suivantes :

Partagez la PLL avec d'autres modules IP

Ne prend pas en charge la division de fréquence arbitraire et la fréquence de sortie est un multiple entier de la fréquence PLL

#### 4.5.5 Stratégie d'allocation de RK3576 VOP DCLK {#455-rk3576-vop-dclk-allocation-strategy}

##### 4.5.5.1 Aperçu de la DCLK RK3576 {#4551-rk3576-dclk-overview}

RK3576 possède 3 ports vidéo. L'arbre de chaque port vidéo est représenté dans la figure suivante :

![Figure de la source : 4.5.5.1 RK3576 DCLK Aperçu; PDF p. Les](/docs/rockchip-drm-display-driver/assets/en-p42-X318.webp)

Pour la dclk sur tous les ports vidéo, hdmi_phy_pll ou dclk_vpx_src0/1/2 peuvent être spécifiées comme son horloge mère. Pour dclk_vpx_src0/1/2, l'une des VPLL, CPLL, GPLL, BPLL et LPLL peut être spécifiée comme son horloge mère.

Parmi eux, VPLL, CPLL, GPLL, BPLL et LPLL sont les PLL du système CRU, et hdmi_phy_pll est le PLL sur le HDMI PHY.

VPLL présente les caractéristiques suivantes :

Cette PLL peut être allouée à VOP pour un usage exclusif.

Prend en charge la sortie de n’importe quelle fréquence.

Il est attribué à VP2 par défaut dans le DTS:

```text
&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
```

CPLL, GPLL, BPLL et LPLL ont les caractéristiques suivantes :

Partagez la PLL avec d'autres modules IP

Ne prend pas en charge la division de fréquence arbitraire et la fréquence de sortie est un multiple entier de la fréquence PLL

dclk_vp0/1/ est lié à GPLL par défaut

Parmi eux, BPLL et LPLL sont les moins utilisés. BPLL est utilisé par le CPU par défaut. Si VOP doit l'utiliser, la PLL du CPU doit être basculée sur PVTPLL. De plus, la division en fréquence de BPLL ne peut être qu'un multiple de 2, 3, 4, 6 ou 8.

Les relations de liaison des horloges parentes par défaut de chaque port vidéo sont les suivantes :

![Figure de la source : 4.5.5.1 RK3576 DCLK Aperçu; PDF p. 43](/docs/rockchip-drm-display-driver/assets/en-p43-X323.webp)

Les caractéristiques de hdmi_phy_pll sont les suivantes:

1. Prend en charge la division de fréquence arbitraire

2. Lorsque HDMI ne fonctionne pas, VOP utilise exclusivement le PLL. Lorsque HDMI fonctionne, il partage le PLL avec le HDMI PHY.

3. HDMI et EDP partagent le PHY. Lorsque EDP fonctionne, la PLL sur le PHY ne peut pas être utilisée par VOP.

Les deuxième et troisième caractéristiques de hdmi_phy_pll conduisent à certaines limitations d'utilisation. Par exemple:

1\. Lorsque HDMI fonctionne et que Video Port0 est lié à HDMI, les scénarios dans lesquels chaque port vidéo peut utiliser hdmi_phy_pll (similaire lorsqu'il est lié à Video Port1/2)

| HDMI-PHY-PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy_pll | DCLK &lt;= 600MHz, disponible ; DCLK &gt; 600MHz, indisponible | indisponible | indisponible |

2\. Lorsque EDP fonctionne et que Video Port0 est lié à EDP, les scénarios dans lesquels chaque Video Port peut utiliser hdmi_phy_pll (similaire à Video Port1/2)

| HDMI-PHY-PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy_pll | indisponible | indisponible | indisponible |

Puisque le CPLL, le GPLL, le BPLL et le LPLL ne peuvent pas obtenir une division arbitraire de fréquence lorsqu'ils sont utilisés comme source de dclk de Video Port. Lorsque la division de fréquence est nécessaire et que les restrictions d'utilisation sont respectées, le hdmi_phy_pll peut être utilisé comme horloge mère du port vidéo dclk. Actuellement, il existe trois stratégies d'utilisation pour le hdmi_phy_pll:

1. Stratégie d'allocation statique. C'est-à-dire que hdmi_phy_pll est lié au port vidéo, et le port vidéo utilise fixement hdmi_phy_pll comme source de dclk.

2. La stratégie d'allocation dynamique liée à l'interface HDMI. C'est-à-dire hdmi_phy_pll est liée à l'interface HDMI. hdmi_phy_pll ne peut être attribué qu'au port vidéo qui utilise l'interface HDMI, et ce port vidéo peut choisir dynamiquement s'il faut utiliser CRU PLL ou hdmi_phy_pll comme source dclk.

3. Stratégie d'allocation dynamique. hdmi_phy_pll est ouvert à tous les VP et interfaces disponibles. Cette stratégie d'allocation dynamique est la plus complexe, et l'application doit examiner si la mise en place d'interfaces et de ports vidéo entraînera des conflits dans l'utilisation de hdmi_phy_pll. Actuellement, elle n'est fournie que pour les produits NVR.

Pour le schéma d'allocation de la source dclk utilisé dans les produits généraux, les deux premiers peuvent répondre aux exigences.

##### 4.5.5.2 Stratégie d'allocation statique de la RK3576 VOP DCLK {#4552-rk3576-vop-dclk-static-allocation-strategy}

La stratégie d'allocation statique présente les limites suivantes :

1\. Dans le cas normal, un hdmi_phy_pll ne peut être assigné qu'à un seul port vidéo (y compris VP0, VP1, VP2).

2\. Lorsque l'interface HDMI fonctionne, le hdmi_phy_pll correspondant peut être attribué uniquement au port vidéo correspondant

à cette interface HDMI, ou ne pas être utilisé comme source dclk.

3\. Lorsque l'interface HDMI fonctionne et que la hdmi_phy_pll correspondante est affectée au port vidéo correspondant à cette interface HDMI, l'horloge pixel de la résolution de sortie ne peut pas dépasser 600MHz.

4\. Lorsque l'interface EDP (partager le phy avec l'interface HDMI) fonctionne, la hdmi_phy_pll correspondante ne peut pas être utilisée comme source dclk pour le port vidéo.

L'allocation statique signifie lier le parent dclk du port vidéo dans le dtsi. Une fois la relation de liaison configurée dans le dtsi, elle ne changera pas.

```text
&hdptxphy_hdmi {
  status = "okay";
};

&vp0 {
  assigned-clocks = <&cru DCLK_VP0>;
  assigned-clock-parents = <&hdptxphy_hdmi>;
};
```

Comme ci-dessus, l'horloge mère de dclk_vp0 est liée à hdmi_phy_pll.

L'efficacité de la configuration peut être confirmée via l'arborescence d'horloge, comme suit :

```text
rk3588_s:/ # cat /sys/kernel/debug/clk/clk_summary | grep "hdmiphy" -A 4
    clk_hdmiphy_pixel0 1   2    0     132000000 0   0  50000  ?
 27da0000.hdmi      link_clk

 display-subsystem  hdmi0_phy_pll

 hdmi@27da0000      no_connection_id
 deviceless         no_connection_id
      dclk_vp0        1    3    0     132000000 0   0  50000  Y
   27d00000.vop       dclk_vp0
```

Comme ci-dessus, la fixation de l'horloge mère prend effet, et le taux d'horloge actuel pour dclk_vp0 est 132MHz. Le taux d'horloge ici est le même que le taux d'horloge obtenu à partir de l'impression de journal.

Dans le log suivant, la dernière ligne définie dclk_vp0 à 132000000, obtenir 132000000 signifie définir 132MHz, et la sortie réelle est également 132MHz, qui est la même que celle obtenue de l'arborescence clk.

```text
[  5.598827][ T331] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1080x1920p60, type: 16(if:MIPI0, flag:0x0) for vp0 dclk: 132000000
[  5.599012][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx_ropll_cmn_config bus_width:0 rate:742500
[  5.599185][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx phy pll locked!
[  5.599237][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx_ropll_cmn_config bus_width:0 rate:1320000
[  5.599415][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx phy pll locked!
[  5.599423][ T331] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vp0 to 132000000, get 132000000
```

##### 4.5.5.3 Stratégie d'attribution dynamique de RK3576 VOP DCLK Bound to HDMI Interface {#4553-rk3576-vop-dclk-dynamic-allocation-strategy-bound-to-hdmi-interface}

Le hdmi_phy_pll ne peut être attribué qu'au port vidéo qui utilise l'interface HDMI. Ce port vidéo peut commuter dynamiquement la source dclk entre le CRU PLL et le hdmi_phy_pll selon le mode de travail de l'interface HDMI. La configuration correspondante est la suivante:

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
```

Pour la configuration mentionnée ci-dessus, si HDMI0 est lié à VP0, la source dclk correspondante sera commutée en fonction de l'horloge pixel de la résolution, comme indiqué dans le tableau suivant:

|  | horloge de pixels &gt; 600MHz | horloge de pixels &lt; 600MHz |
| --- | --- | --- |
| VP0--&gt;HDMI0 | CRU PLL | hdmi0 phy pll |

##### 4.5.5.4 Stratégie d'allocation dynamique de RK3576 VOP DCLK {#4554-rk3576-vop-dclk-dynamic-allocation-strategy}

Pour utiliser la stratégie de liaison dynamique, la configuration suivante est requise dans le dtsi :

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
&vop {
  rockchip,extend-phy-pll-shared-mode;
};
```

Il ressort de la configuration dts que, par rapport à la deuxième stratégie, le test d'allocation dynamique n'a qu'une propriété rockchip, extend-phy-pll-shared-mode supplémentaire configurée sous le nœud vop.

Étant donné que les sources PLL capables d'effectuer une division de fréquence arbitraire sont limitées et que l'utilisation de la PLL sur le HDMI PHY comporte certaines restrictions, la stratégie d'allocation dynamique est relativement complexe. Dans le même temps, la stratégie d'allocation dynamique comporte certaines restrictions sur les scénarios économiques.

Chaque fois qu'un port vidéo est activé, la liaison dynamique du port vidéo dclk sera effectuée selon la stratégie suivante :

1\. Le HDMI (y compris éventuellement le DP ou le MIPI suspendu sous le même port vidéo) est connecté à un port vidéo(0/1/2), ci-après dénommé VP_A, et la dclk est située sous 600MHz:

Lorsque hdmi_phy_pll est configuré et n'est pas utilisé par d'autres ports vidéo, VP_A utilise hdmi_phy0_pll;

Lorsque hdmi_phy_pll est configuré et utilisé par d'autres ports vidéo, une erreur est signalée;

2\. Lorsque seul DP est connecté à un port vidéo(0/1/2):

Lorsque le port vidéo est le port vidéo 2, utilisez l'horloge parent dclk configurée par défaut, c'est-à-dire VPLL ;

Lorsque hdmi_phy_pll n'est pas utilisé par d'autres ports vidéo, donner la priorité à l'utilisation de hdmi_phy_pll, sinon utiliser l'horloge parent dclk configurée par défaut;

Si le dclk requis est supérieur à 4k à 60 Hz, utilisez le pll par défaut.

Selon la stratégie de configuration dynamique, afin de tirer le meilleur parti de hdmi_phy0_pll, les suggestions suivantes sont données pour une utilisation réelle:

Le VP correspondant à HDMI doit essayer de ne pas régler l'horloge parent sur VPLL.

Pour certains scénarios d'application de RK3576, les suggestions de configuration suivantes pour les ports vidéo et les interfaces d'affichage sont données :

Lorsqu'il y a 1 interface HDMI et 1 sortie d'interface DP :

| Port vidéo | Configuration des interfaces 1 | Configuration des interfaces 2 |
| --- | --- | --- |
| Port vidéo0 | HDMI | Autre interface d'affichage |
| Port vidéo1 | Autre interface d'affichage | HDMI |
| Port vidéo2 | DP | DP |

Dans cette configuration, DP utilise VPLL sur VP2, et HDMI utilise hdmi_phy_pll sur VP0, de sorte que les deux interfaces peuvent obtenir des fréquences précises.

Si l'horloge mère de DP n'est pas VPLL, elle essaiera d'obtenir hdmi_phy_pll. Si hdmi_phy_pll a été occupé par HDMI à ce moment, l'invite suivante apparaîtra :

```text
[ 71.673928][ T397] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 2560x1440p60, type: 1lag:0x0) for vp1 dclk: 241500000
[ 71.674040][ T397] [drm] No free hdmi phy pll for DP, use default parent
[ 71.674088][ T397] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vp1 to 241500000, get 23760
```

Dans ce cas, DP utilisera l’horloge parent par défaut actuelle et ne pourra peut-être pas obtenir une fréquence d’horloge précise.

##### 4.5.5.5 Sélection des stratégies d'allocation de RK3576 VOP DCLK {#4555-selection-of-rk3576-vop-dclk-allocation-strategies}

Les trois stratégies ci-dessus sont principalement conçues pour répondre aux exigences de division de fréquence arbitraire pour les interfaces HDMI et DP. Dans la plupart des scénarios d'application, la stratégie d'allocation dynamique de l'interface HDMI peut répondre aux exigences. Ce qui suit répertorie les stratégies d’allocation DCLK pour certains scénarios.

(1) Sorties à trois ports, avec DP et HDMI requis pour répondre à une division de fréquence arbitraire

| Port vidéo | Interface |
| --- | --- |
| VP0 | HDMI |
| VP1 | DP |
| VP2 | DSI |

Utilisez la stratégie de commutation dynamique liée à l'interface HDMI. Lorsque l'horloge pixel de l'interface HDMI ne dépasse pas 600MHz, la source dclk de la VP0 correspondante sélectionne la pll phy hdmi pour répondre à une division de fréquence arbitraire. Lorsque l'horloge pixel est supérieure ou égale à 600MHz, utilisez la PLL CRU pour la division entière et filtrez certaines résolutions non prises en charge. La source dclk de VP1 correspondant à l'interface DP utilise VPLL pour satisfaire à la exigence de division de fréquence arbitraire.

La configuration DTS est la suivante :

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
&vp1 {
  assigned-clocks = <&cru DCLK_VP1_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
```

(2) Scénario de configuration double 4K, avec l'interface DP comme écran principal. Ce scénario prend en charge la sortie VP0 vers DP + HDMI, ou la sortie VP0 vers DP et VP1 vers HDMI. Et les horloges pixel des sorties VP0 et VP1 sont inférieures à 600MHz. Ces deux scénarios peuvent être changés, et les deux doivent supporter la division arbitraire de fréquence, c'est-à-dire :

| Port vidéo | Interface |
| --- | --- |
| VP0 | DP + HDMI |

ou

| Port vidéo | Interface |
| --- | --- |
| VP0 | DP |
| VP1 | HDMI |

Dans ce scénario, puisque l'interface HDMI peut changer de VP, utilisez la stratégie d'allocation statique. La source de dclk de VP0 est fixée pour utiliser VPLL, et la source de dclk de VP1 est fixée pour utiliser le phy pll hdm. La configuration du DTS est la suivante:

```text
&hdptxphy_hdmi {
  status = "okay";
};

&vp0 {
  assigned-clocks = <&cru DCLK_VP0_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
&vp1 {
  assigned-clocks = <&cru DCLK_VP1>;
  assigned-clock-parents = <&hdptxphy_hdmi>;
};
```

(3) Scénarios où les interfaces peuvent changer arbitrairement de VP et répondre aux exigences arbitraires de division de fréquence de différentes interfaces. Autrement dit, différentes interfaces peuvent changer entre différents VP pour une utilisation. Il s'agit d'un scénario d'utilisation relativement complexe (actuellement utilisé uniquement dans le scénario NVR). Par exemple, HDMI/DP/DSI peut tous passer à l'utilisation de VP0/1/2 dans ce scénario:

| Port vidéo | Interface |
| --- | --- |
| VP0, VP1, VP2 | HDMI |
| VP0, VP1, VP2 | DP |
| VP0, VP1, VP2 | DSI |

Utilisez la stratégie d'allocation dynamique suivante dans ce scénario. La configuration du DTS est la suivante:

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
&vop {
  rockchip,extend-phy-pll-shared-mode;
};

&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
```

Dans la configuration ci-dessus, supposons que dans un premier temps, DP utilise uniquement VP2 et HDMI utilise VP0. La relation de liaison entre la source de dclk et la source est la suivante:

| itinéraire | source DCLC |
| --- | --- |
| VP0-&gt;HDMI | hdmi phy pll |
| VP2-&gt;DP | VPLL |

Après cela, si le HDMI est débranché, le DP est connecté à VP1, et le DSI est connecté à VP2, alors le DP utilise le hdmi phy pll, et le DSI utilise VPLL:

| itinéraire | source DCLC |
| --- | --- |
| VP1-&gt;DP | hdmi phy pll |
| VP2-&gt;DSI | VPLL |

Dans la stratégie d'allocation dynamique de ce scénario, lorsque l'interface HDMI utilise VP, elle sélectionne le pll hdmi phy correspondant, et il est nécessaire de s'assurer que le pll hdmi phy n'est pas utilisé par d'autres interfaces. Lorsque les interfaces non HDMI utilisent VP, si la source VP correspondante n'est pas VPLL et que le pll phy hdmi n'est pas occupé par d'autres interfaces, le pll phy hdmi peut être utilisé comme source dclk. Lors de l'utilisation de la stratégie d'allocation dynamique, l'application doit s'assurer que le pll phy HDMI correspondant n'est pas occupé par d'autres interfaces avant d'activer l'interface HDMI.

#### 4.5.6 Stratégie d'allocation de la RK3588 VOP DCLK {#456-rk3588-vop-dclk-allocation-strategy}

##### 4.5.6.1 Aperçu de la DCLK RK3588 {#4561-rk3588-dclk-overview}

RK3588 possède 4 ports vidéo. L'arbre de chaque port vidéo est représenté dans la figure suivante :

![Figure de la source : 4.5.6.1 RK3588 DCLK Aperçu; PDF p. 48](/docs/rockchip-drm-display-driver/assets/en-p48-X338.webp)

Pour dclk_vp0/1/2, l'un des hdmi_phy0_pll, hdmi_phy1_pll, dclk_vpx_src0/1/2 peut être spécifié comme horloge mère. Pour dclk_vpx_src0/1/2, V0PLL, CPLL, GPLL, AuplL peut être spécifié comme horloge mère.

Pour dclk_vp3, V0PLL, CPLL, GPLL, Aupll peut être spécifié comme son horloge mère.

V0PLL, CPLL, GPLL, AUPLL sont les PLL du système CRU, et hdmi_phy0_pll et hdmi_phy1_pll sont les PLL sur le HDMI PHY.

Les caractéristiques de V0PLL sont les suivantes :

1. Cette PLL est généralement allouée à VOP pour un usage exclusif.

2. Prend en charge n’importe quelle fréquence.

3. Il est lié à dclk_vp2 par défaut dans les dts, et le code est le suivant:

```text
vp2: port@2 {
  assigned-clocks = <&cru DCLK_VOP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
}
```

Les caractéristiques des CPLL, GPLL, AUPLL sont les suivantes :

1. Partagez la PLL avec d'autres modules IP.

2. Ne prend pas en charge la division de fréquence arbitraire et la fréquence de sortie est un multiple entier de la fréquence PLL.

3. dclk_vp0/1/3 est lié à GPLL par défaut.

Les relations de liaison des horloges parentes par défaut de chaque port vidéo sont les suivantes :

![Figure de la source : 4.5.6.1 RK3588 DCLK Aperçu; PDF p. 49](/docs/rockchip-drm-display-driver/assets/en-p49-X343.webp)

Les caractéristiques de hdmi_phy0_pll et hdmi_phy1_pll sont les suivantes:

1. Prend en charge la division de fréquence arbitraire.

2. Lorsque HDMI ne fonctionne pas, VOP occupe exclusivement le PLL. Lorsque HDMI fonctionne, VOP partage la PLL avec le HDMI PHY.

3. HDMI et EDP partagent le PHY. Lorsque EDP fonctionne, la PLL sur le PHY ne peut pas être utilisée par VOP.

Les deuxième et troisième caractéristiques de hdmi_phy0_pll et hdmi_phy1_pll conduisent à certaines limitations d'utilisation. Par exemple:

1\. Lorsque HDMI0 fonctionne et que Video Port0 est lié à HDMI0, les scénarios dans lesquels chaque port vidéo peut utiliser hdmi_phy0_pll et hdmi_phy1_pll (similaires lorsqu'il est lié au port vidéo1/2)

| HDMI-PHY-PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | DCLK &lt;= 600MHz, disponible ; DCLK &gt; 600MHz, indisponible | indisponible | indisponible |
| hdmi_phy1_pll | disponible | disponible | disponible |

2\. Lorsque HDMI1 fonctionne et que Video Port0 est lié à HDMI1, les scénarios dans lesquels chaque port vidéo peut utiliser hdmi_phy0_pll et hdmi_phy1_pll (similaires lorsqu'il est lié au port vidéo1/2)

| HDMI-PHY-PLL | VP0 DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | disponible | disponible | disponible |
| hdmi_phy1_pll | DCLK &lt;= 600MHz, disponible DCLK &gt; 600MHz, indisponible | indisponible | indisponible |

3\. Lorsque HDMI0 et HDMI1 fonctionnent simultanément et que les deux sont liés au port vidéo0, les scénarios dans lesquels le port vidéo peut utiliser hdmi_phy0_pll et hdmi_phy1_pll (similaires lorsqu'ils sont liés au port vidéo1/2)

| HDMI-PHY-PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | DCLK &lt;= 600MHz, disponible ; DCLK &gt; 600MHz, indisponible | indisponible | indisponible |
| hdmi_phy1_pll | DCLK &lt;= 600MHz, disponible ; DCLK &gt; 600MHz, indisponible | indisponible | indisponible |

4\. Lorsque EDP0 fonctionne et que Video Port0 est lié à EDP0, les scénarios dans lesquels chaque port vidéo peut utiliser hdmi_phy0_pll et hdmi_phy1_pll (similaires lorsqu'il est lié au port vidéo1/2)

| HDMI-PHY-PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | indisponible | indisponible | indisponible |
| hdmi_phy1_pll | disponible | disponible | disponible |

5\. Lorsque EDP1 fonctionne et que Video Port0 est lié à EDP1, les scénarios dans lesquels chaque port vidéo peut utiliser hdmi_phy0_pll et hdmi_phy1_pll (similaires lorsqu'il est lié au port vidéo1/2)

| HDMI-PHY-PLL | VP0 DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | disponible | disponible | disponible |
| hdmi_phy1_pll | indisponible | indisponible | indisponible |

6\. Lorsque EDP0 et EDP1 fonctionnent simultanément et que les deux sont liés au port vidéo0, les scénarios dans lesquels le port vidéo peut utiliser hdmi_phy0_pll et hdmi_phy1_pll (similaires lorsqu'ils sont liés au port vidéo1/2)

| HDMI-PHY-PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | indisponible | indisponible | indisponible |
| hdmi_phy1_pll | indisponible | indisponible | indisponible |

Depuis CPLL, GPLL, AUPLL ne peut pas obtenir la division arbitraire de fréquence lorsqu'il est utilisé comme source de dclk du port vidéo. Lorsque la division de fréquence exacte est requise et que les restrictions d'utilisation sont respectées, hdmi_phy0_pll ou hdmi_phy1_pll peuvent être utilisés comme horloge mère du port vidéo dclk. Actuellement, il existe trois stratégies d'utilisation pour hdmi_phy_pll:

1. Stratégie d'allocation statique. C'est-à-dire que hdmi_phy_pll est lié au port vidéo, et le port vidéo utilise fixement hdmi_phy_pll comme source de dclk.

2. La stratégie d'allocation dynamique liée à l'interface HDMI. C'est-à-dire hdmi_phy_pll est liée à l'interface HDMI. La hdmi_phy_pll ne peut être attribuée qu'au port vidéo qui utilise l'interface HDMI, et ce port vidéo peut choisir dynamiquement s'il faut utiliser CRU PLL ou hdmi_phy_pll comme source dclk.

3. Stratégie d'allocation dynamique. La hdmi_phy_pll est ouverte à tous les VP et interfaces disponibles. Cette stratégie d'allocation dynamique est la plus complexe, et l'application doit examiner si l'activation des interfaces et des ports vidéo entraînera des conflits dans l'utilisation de hdmi_phy_pll. Actuellement, elle n'est fournie que pour les produits NVR.

Pour le schéma d'allocation de la source dclk utilisé dans les produits généraux, les deux premiers peuvent répondre aux exigences.

##### 4.5.6.2 Stratégie d'allocation statique de la RK3588 VOP DCLK {#4562-rk3588-vop-dclk-static-allocation-strategy}

La stratégie d'allocation statique présente les limites suivantes :

1. Dans le cas normal, un hdmi_phy_pll ne peut être assigné qu'à un seul port vidéo (y compris VP0, VP1, VP2).

2. Lorsque l'interface HDMI fonctionne, le hdmi_phy_pll correspondant ne peut être assigné qu'au port vidéo correspondant à cette interface HDMI, ou ne pas être utilisé comme source de dclk.

3. Lorsque l'interface HDMI fonctionne et que la hdmi_phy_pll correspondante est attribuée au port vidéo correspondant à cette interface HDMI, l'horloge pixel de la résolution de sortie ne peut pas dépasser 600MHz.

4. Lorsque l'interface EDP (partager le phy avec l'interface HDMI) fonctionne, la hdmi_phy_pll correspondante ne peut pas être utilisée comme source dclk pour le port vidéo.

L'allocation statique signifie lier le parent dclk du port vidéo dans le dtsi. Une fois la relation de liaison configurée dans le dtsi, elle ne changera pas.

La configuration de référence pour le noyau 5.10 est la suivante :

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&hdptxphy_hdmi_clk0 {
  status = "okay";
};

&hdptxphy_hdmi_clk1 {
  status = "okay";
};

&vp0 {
  assigned-clocks = <&cru DCLK_VOP0>;
  assigned-clock-parents = <&hdptxphy_hdmi_clk0>;
};
&vp1 {
  assigned-clocks = <&cru DCLK_VOP1>;
  assigned-clock-parents = <&hdptxphy_hdmi_clk1>;
};
```

La configuration de référence pour la version 6.1 et supérieure du noyau est la suivante :

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&vp0 {
  assigned-clocks = <&cru DCLK_VOP0>;
  assigned-clock-parents = <&hdptxphy_hdmi0>;
};

&vp1 {
  assigned-clocks = <&cru DCLK_VOP1>;
  assigned-clock-parents = <&hdptxphy_hdmi1>;
};
```

Comme ci-dessus, l'horloge mère de dclk_vp0 est liée à hdmi_phy0_pll, et l'horloge mère de dclk_vp1 est liée à hdmi_phy1_pll.

L'efficacité de la configuration peut être confirmée via l'arborescence d'horloge, comme suit :

```text
rk3588_s:/ # cat /sys/kernel/debug/clk/clk_summary | grep "hdmiphy" -A 1
    clk_hdmiphy_pixel1 0    1     0      0     0   0 50000
      dclk_vop1        0    3     0      0     0   0 50000
    clk_hdmiphy_pixel0 1    1     0 148500000  0   0 50000
      dclk_vop0        2    5     0 148500000  0   0 50000
```

Comme ci-dessus, la fixation de l'horloge mère prend effet, et le taux d'horloge actuel pour dclk_vp0 est 148.5MHz. Le taux d'horloge ici est le même que le taux d'horloge obtenu à partir de l'impression de journal.

Dans le journal suivant, la dernière ligne de dclk_vop0 à 148500000, obtenir 148500000 signifie le réglage 148.5MHz, et la sortie réelle est également 148.5MHz, qui est la même que celle obtenue de l'arbre clk.

```text
[ 270.974623][ T381] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1920x1080p60, type: 11(if:800) for vp0 dclk: 148500000
[ 270.974837][ T381] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out0 div: 0 dclk_core0 div: 2
[ 270.974891][ T381] rockchip-hdptx-phy-hdmi fed60000.hdmiphy: hdptx_ropll_cmn_config bus_width:16a8c8 rate:1485000
[ 270.975264][ T381] rockchip-hdptx-phy-hdmi fed60000.hdmiphy: hdptx phy pll locked!
[ 270.975304][ T381] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop0 to 148500000, get 148500000
```

##### 4.5.6.3 Stratégie d'allocation dynamique pour la liaison de RK3588 VOP DCLK et HDMI Interface {#4563-dynamic-allocation-strategy-for-binding-rk3588-vop-dclk-and-hdmi-interface}

Le hdmi_phy_pll ne peut être attribué qu'au port vidéo qui utilise l'interface HDMI. Ce port vidéo peut commuter dynamiquement la source dclk entre le CRU PLL et le hdmi phy pll en fonction du mode de travail de l'interface HDMI. La configuration correspondante du noyau 5.10 est la suivante:

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&hdptxphy_hdmi_clk0 {
  status = "okay";
};

&hdptxphy_hdmi_clk1 {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi_clk0>, <&hdptxphy_hdmi_clk1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
```

La configuration de référence pour la version 6.1 et supérieure du noyau est la suivante :

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
```

Pour la configuration ci-dessus, si HDMI0 est lié à VP0 et HDMI1 est lié à VP1, la source de dclk correspondante basculera selon l'horloge pixel de la résolution, comme indiqué dans le tableau suivant:

|  | horloge de pixels &gt; 600MHz | horloge de pixels &lt; 600MHz |
| --- | --- | --- |
| VP0--&gt;HDMI0 | CRU PLL | hdmi0 phy pll |
| VP1--&gt;HDMI1 | CRU PLL | hdmi1 phy pl |

##### 4.5.6.4 Stratégie d'allocation dynamique de la RK3588 VOP DCLK {#4564-rk3588-vop-dclk-dynamic-allocation-strategy}

La configuration correspondante du noyau 5.10 pour l'allocation dynamique est la suivante :

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&hdptxphy_hdmi_clk0 {
  status = "okay";
};

&hdptxphy_hdmi_clk1 {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi_clk0>, <&hdptxphy_hdmi_clk1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
&vop {
  rockchip,extend-phy-pll-shared-mode;
};
```

La configuration de référence pour la version 6.1 et supérieure du noyau est la suivante :

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};

&vop {
  rockchip,extend-phy-pll-shared-mode;
};
```

Il ressort de la configuration dts que, par rapport à la deuxième stratégie, le test d'allocation dynamique n'a qu'une propriété rockchip, extend-phy-pll-shared-mode supplémentaire configurée sous le nœud vop.

Étant donné que les sources PLL capables d'effectuer une division de fréquence arbitraire sont limitées et que l'utilisation de la PLL sur le HDMI PHY comporte certaines restrictions, la stratégie d'allocation dynamique est relativement complexe. Dans le même temps, la stratégie d'allocation dynamique comporte certaines restrictions sur les scénarios économiques.

Chaque fois qu'un port vidéo est activé, la liaison dynamique du port vidéo dclk sera effectuée selon la stratégie suivante :

1\. HDMI0 et HDMI1 (y compris éventuellement DP ou MIPI suspendus sous le même port vidéo) sont connectés au même port vidéo(0/1/2) et la dclk est en dessous de 600MHz:

1.1 Lorsque hdmi_phy0_pll et hdmi_phy1_pll ne sont pas utilisés par d'autres ports vidéo, utiliser hdmi_phy0_pll comme horloge mère de la dclk actuelle du port vidéo, et hdmi_phy0_pll et hdmi_phy1_pll ne peuvent pas être utilisés par d'autres ports vidéo;

1.2 Lorsque hdmi_phy0_pll ou hdmi_phy1_pll sont utilisés par d'autres ports vidéo, une erreur est signalée;

2\. HDMI0 (éventuellement y compris DP ou MIPI suspendu sous le même port vidéo) est connecté à un port vidéo(0/1/2), ci-après dénommé VP_A, et la dclk est au-dessous de 600MHz:

2.1 Lorsque hdmi_phy0_pll et hdmi_phy1_pll existent et que hdmi_phy0_pll n'est pas utilisé par d'autres ports vidéo, VP_A utilise hdmi_phy0_pll et hdmi_phy0_pll ne peut pas être utilisé par d'autres ports vidéo;

2.2 Lorsque hdmi_phy0_pll et hdmi_phy1_pll existent et que hdmi_phy0_pll est utilisé par un autre port vidéo (VP_B), et que hdmi_phy1_pll est inactif, VP_B devrait abandonner hdmi_phy0_pll et utiliser hdmi_phy1_pll, et VP_A utilise hdmi_phy0_pll;

2.3 Lorsque hdmi_phy0_pll et hdmi_phy1_pll existent et sont utilisés par d'autres ports vidéo, une erreur est signalée;

2.4 Lorsque seul hdmi_phy0_pll est configuré et n'est pas utilisé par d'autres ports vidéo, VP_A utilise hdmi_phy0_pll;

2.5 Lorsque seul hdmi_phy0_pll est configuré et utilisé par d'autres ports vidéo, une erreur est signalée;

3\. HDMI1 (éventuellement y compris DP ou MIPI suspendu sous le même port vidéo) est connecté à un port vidéo(0/1/2) et la dclk est en dessous de 600MHz, la stratégie est similaire à 2 et ne sera pas décrite en détail;

4\. Lorsque seul DP est connecté à un port vidéo(0/1/2):

4.1 Lorsque le port vidéo est le port vidéo 2, utilisez l'horloge parent dclk configurée par défaut ;

4.2 Lorsque hdmi_phy0_pll ou hdmi_phy1_pll n'est pas utilisé par d'autres ports vidéo, donner la priorité à l'utilisation de hdmi_phy0_pll ou hdmi phy1_pll, sinon utiliser l'horloge parent dclk configurée par défaut;

Si le dclk requis est supérieur à 4k à 60 Hz, utilisez le pll par défaut.

Selon la stratégie de configuration dynamique, afin de tirer le meilleur parti de hdmi_phy0_pll et hdmi_phy1_pll, les suggestions suivantes sont données pour une utilisation réelle:

1. HDMI0 et HDMI1 devraient essayer de ne pas être accrochés sur Video Port2.

2. HDMI0 et HDMI1 devraient essayer de ne pas être accrochés sur le même port vidéo.

Pour certains scénarios d'application, les suggestions de configuration suivantes pour les ports vidéo et les interfaces d'affichage sont proposées :

Lorsqu'il y a 2 interfaces HDMI et 1 sortie d'interface DP :

| Port vidéo | Configuration des interfaces 1 | Configuration des interfaces 2 |
| --- | --- | --- |
| Port vidéo0 | HDMI0 | HDMI1 |
| Port vidéo1 | HDMI1 | HDMI0 |
| Port vidéo2 | DP0/DP1 | DP0/DP1 |

Lorsqu'il y a 2 interfaces DP et 1 sortie d'interface HDMI :

| Port vidéo | Configuration des interfaces 1 | Configuration des interfaces 2 | Configuration de l'interface 3 | Configuration de l'interface 4 |
| --- | --- | --- | --- | --- |
| Port vidéo0 | HDMI0/1 | HDMI0/1 | DP0 | DP1 |
| Port vidéo1 | DP0 | DP1 | HDMI0/1 | HDMI0/1 |
| Port vidéo2 | DP1 | DP0 | DP1 | DP0 |

Pour davantage de scénarios d'application, des configurations raisonnables doivent être effectuées en se référant à la stratégie d'allocation dynamique.

La stratégie d'allocation dynamique peut entraîner l'occupation des deux LLP HDMI PHY. À ce moment, les informations sur l'occupation du HDMI PHY PLL seront imprimées dans le journal de bord:

```text
[ 220.692900][ T383] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1920x1080p60, type: 11(if:1000) for vp1 dclk: 148500000
[ 220.693048][ T383] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out1 div: 0 dclk_core1 div: 2
[ 220.693094][ T383] [drm:vop2_clk_set_parent_extend.isra.61] *ERROR* hdmi1 phy pll is used by vp0:vp2
```

Comme ci-dessus, cela signifie que hdmi_phy0_pll a été occupé par Video Port0, et hdmi_phy1_pll a été occupé par Video Port2.

Lorsqu'une seule HDMI PHY PLL est configurée, par exemple :

```text
&display_subsystem {
     clocks = <&hdptxphy_hdmi_clk0>;
     clock-names = "hdmi0_phy_pll";
};
```

Lorsque le journal suivant apparaît, il indique que hdmi_phy0_pll a été occupé par Video Port2.

```text
[ 35.059306][ T386] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1920x1080p60, type: 11(if:800) for vp0 dclk: 148500000
[ 35.059416][ T386] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out0 div: 0 dclk_core0 div: 2
[ 35.059447][ T386] [drm:vop2_clk_set_parent_extend.isra.61] *ERROR* hdmi0: phy pll is used by vp2
```

##### 4.5.6.5 Sélection de la stratégie d'allocation de RK3588 VOP DCLK {#4565-selection-of-rk3588-vop-dclk-allocation-strategy}

Les trois stratégies ci-dessus sont principalement conçues pour répondre à l'exigence selon laquelle les interfaces HDMI et DP peuvent être divisées à n'importe quelle fréquence. La stratégie d'allocation dynamique de l'interface HDMI peut répondre aux exigences de la plupart des scénarios d'application. Ce qui suit répertorie les stratégies d’allocation DCLK pour certains scénarios.

(1) Quatre ports vidéo sont sortis, et DP et HDMI sont nécessaires pour prendre en charge toute division de fréquence.

| Port vidéo | Interface |
| --- | --- |
| VP0 | HDMI0 |
| VP1 | HDMI1 |
| VP2 | DP0 |
| VP3 | DSI0 |

Utilisez la stratégie de commutation dynamique de l'interface HDMI. Lorsque l'horloge pixel de l'interface HDMI est inférieure ou égale à 600MHz, sélectionnez le hdmi phy pll comme source dclk, qui peut supporter n'importe quelle division de fréquence. Lorsque l'horloge pixel est supérieure ou égale à 600MHz, utilisez la CRU PLL pour la division de fréquence entière pour filtrer certaines résolutions non prises en charge. Pour la VP2 correspondant à l'interface DP0, utilisez VPLL pour répondre aux exigences de toute division de fréquence.

La configuration DTS pour la version 6.1 et supérieure du noyau est la suivante :

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

(2) Quatre ports vidéo sont sortis, et DP et HDMI sont nécessaires pour prendre en charge toute division de fréquence.

| Port vidéo | Interface |
| --- | --- |
| VP0 | HDMI0 |
| VP1 | DP0 |
| VP2 | DP1 |
| VP3 | DSI0 |

Utilisez la stratégie de commutation dynamique de l'interface HDMI. Lorsque l'horloge pixel de l'interface HDMI0 ne dépasse pas 600MHz, sélectionnez la hdmi phy pll comme source de fréquence dclk pour VP0, qui peut supporter n'importe quelle division de fréquence. Lorsque l'horloge pixel est supérieure ou égale à 600MHz, utilisez la CRU PLL pour la division de fréquence entière pour filtrer certaines résolutions non prises en charge. Pour l'interface DP0, utilisez la hdmi phy1 pll comme source de fréquence dclk pour VP1 et pour l'interface DP1, utilisez V0PLL comme source de fréquence dclk pour VP2, qui peut répondre aux exigences de toute division de fréquence.

La configuration DTS pour la version 6.1 et supérieure du noyau est la suivante :

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>;
  clock-names = "hdmi0_phy_pll";
};

&vp1 {
  assigned-clocks = <&cru DCLK_VP1>;
  assigned-clock-parents = <&hdptxphy_hdmi1>;
};
&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

(3) Scénarios où les interfaces peuvent changer arbitrairement les VP et satisfaire aux exigences de toute division de fréquence pour différentes interfaces. Autrement dit, différentes interfaces peuvent changer et utiliser différents VP. Il s'agit d'un scénario relativement complexe (actuellement utilisé uniquement dans le scénario NVR). Par exemple, HDMI/DP/DSI peut tous changer et utiliser VP0/1/2 dans ce scénario:

| Port vidéo | Interface |
| --- | --- |
| VP0, VP1, VP2 | HDMI0 |
| VP0, VP1, VP2 | HDMI1 |
| VP0, VP1, VP2 | DP0 |
| VP0, VP1, VP2 | DP1 |

Pour ce scénario, utilisez la stratégie d'allocation dynamique suivante. La configuration DTS pour la version 6.1 et supérieure du noyau est la suivante:

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};

&vop {
  rockchip,extend-phy-pll-shared-mode;
};

&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

Pour la configuration ci-dessus, supposons que HDMI0 utilise VP0, HDMI1 utilise VP1 et DP0 utilise VP1, comme suit:

| itinéraire | source DCLC |
| --- | --- |
| VP0-&gt;HDMI0 | hdmi phy0 pll |
| VP1-&gt;HDMI1 | hdmi phy1 pll |
| VP2-&gt;DP0 | V0PLL |

Après cela, si HDMI0 et HDMI1 sont débranchés, HDMI1 est ré--connecté à VP0 d'abord, puis DP1 est connecté à VP1. La répartition des sources de dclk est la suivante:

| itinéraire | source DCLC |
| --- | --- |
| VP0-&gt;HDMI1 | hdmi phy1 pll |
| VP1-&gt;DP1 | hdmi phy0 pll |
| VP2-&gt;DP0 | V0PLL |

Dans ce scénario de la stratégie d'allocation dynamique ci-dessus, lorsque l'interface HDMI utilise un VP, sélectionnez le pll hdmi phy correspondant et assurez-vous que le pll hdmi phy n'est pas utilisé par d'autres interfaces. Lorsqu'une interface non HDMI utilise un VP, si la source VP correspondante n'est pas V0PLL et que le pll hdmi phy n'est pas occupé par d'autres interfaces, le pll hdmi phy peut être utilisé comme source dclk. Lors de l'utilisation de la stratégie d'allocation dynamique, l'application doit s'assurer que le pll phy HDMI correspondant n'est pas occupé par d'autres interfaces avant d'activer l'interface HDMI.

## 5. Affichage multi-écran sous l'architecture VOP 2.0 {#5-multi-screen-display-under-vop-20-architecture}

Comme nous l'avons déjà introduit, pour les puces adoptant l'architecture VOP 1.0, si l'on veut que l'affichage soit différent à plusieurs écrans, plusieurs VOP sont généralement nécessaires. Par conséquent, pour les plateformes d'architecture VOP 1.0, seules les puces avec double VOP telles que RK3288, RK3399 et PX30 prennent en charge l'affichage différent à deux écrans.

Pour les puces dotées de l'architecture VOP 2.0, grâce à l'adoption d'une architecture d'affichage unifiée, les ressources IP peuvent être utilisées plus efficacement. Dans les conditions les plus élémentaires, le nombre de sorties d'affichage indépendantes pouvant être obtenues est égal au nombre de ports vidéo à l'intérieur du VOP. Selon le contenu du chapitre Chemins d'affichage de la plate-forme VOP2, la plate-forme RK3568 dispose de trois ports vidéo indépendants et la plate-forme RK3588 dispose de quatre ports vidéo indépendants. Par conséquent, dans les conditions les plus élémentaires, le RK3568 et le RK3588 peuvent respectivement réaliser des sorties d'affichage indépendantes à 3 et 4 voies.

### 5.1 Connecteur-miroir {#51-connector-mirror}

La technologie Connector-mirror de VOP2 permet à un seul port vidéo de piloter simultanément plusieurs interfaces d'affichage, de produire le même chronométrage et d'afficher le même contenu.

![Figure de la source : 5.1 Connecteur-miroir; PDF p. 58](/docs/rockchip-drm-display-driver/assets/en-p58-X366.webp)

Comme le montre la figure, sur RK3588, grâce à la technologie Connector-mirror, deux HDMI/eDPs sont connectés à VP0, deux DP sont connectés à VP1 et deux MIPI DSI sont connectés à VP2. VP3 peut produire 7 canaux simultanément par BT656 et BT1120, avec quatre groupes de sorties d'affichage indépendantes. Les horaires d'affichage de chaque groupe (deux interfaces d'affichage sur le même port vidéo) sont les mêmes, et le contenu affiché est également le même.

Dans ce mode d'application, la résolution maximale de chaque groupe de chemins d'affichage est limitée par la résolution maximale du port vidéo et de l'interface d'affichage correspondants.

Cette fonction d'affichage peut être activée par la configuration de dts. Dans les dts, il suffit de connecter deux interfaces d'affichage au même VP :

```text
&hdmi0 {
     status = "okay";
};

&hdmi1 {
     status = "okay";
};

&hdmi0_in_vp0 {
     status = "okay";
};
&hdmi1_in_vp0 {
     status = "okay";
};

&hdmi0_in_vp1 {
     status = "disabled";
};
&hdmi0_in_vp2 {
     status = "disabled";
};

&hdmi1_in_vp1 {
     status = "disabled";
};

&hdmi1_in_vp2 {
     status = "disabled";
};
```

Cette configuration relie HDMI0 et HDMI1 à VP0 et permet la fonction connecteur-miroir.

Actuellement, le SDK NVR prend en charge cette fonction et Android doit être mis à jour vers une version hwc ultérieure à 1.4.15 pour prendre en charge cette fonctionnalité.

### 5.2 Répartition du connecteur {#52-connector-split}

La fonction connector-split fournie par VOP2 est une technologie similaire au mode mipi bicanal. Elle permet de diviser horizontalement la sortie d'un port vidéo en deux chemins, conduisant simultanément deux interfaces d'affichage pour afficher le même réglage d'affichage mais un contenu indépendant.

![Figure de la source: 5.2 Branchement de connecteur; PDF p. 60](/docs/rockchip-drm-display-driver/assets/en-p60-X374.webp)

Comme le montre la figure ci-dessus, si le mode fractionné est activé sur VP0, la sortie de VP0 peut simultanément conduire deux interfaces d'affichage (HDMI0/1, eDP0/1, ou d'autres interfaces d'affichage qui peuvent être connectées à VP0). Le contenu affiché sur les deux interfaces d'affichage est le contenu de la sortie de VP0 divisée horizontalement en parties gauche et droite. Par exemple, si VP0 sort à une résolution de 3840x1080, chacune des deux interfaces d'affichage affiche 1920x1080.

Grâce à cette technologie, les sorties d'affichage indépendantes à 7 voies peuvent être développées sur RK3588.

Il convient de noter que pour les deux interfaces d'affichage participant à la sortie divisée sur chaque VP, les timings de sortie et les fréquences d'images doivent être les mêmes.

Grâce à la technologie de partage de connecteurs, plus de fonctions d'affichage différentes multiécrans peuvent être développées. Actuellement, seul RK3588/RK3576 supporte cette fonction. Le connecteur-split est divisé en deux modes selon le type d'interface:

1\. Mode Split pour la même interface d'affichage: rockchip, mode Split

(1) Un VP est connecté à 2 interfaces/écrans avec exactement le même timing; (2) Les deux écrans affichent respectivement les images de l'écran gauche et de la demi-écran droit; (3) La configuration DTS/EDID lit le timing d'un écran unique, et le pilote passe le timing horizontal multiplié par 2 au VOP en appelant l'interface: drm_mode_convert_to_split_mode() ; (4) Le logiciel enregistre 1 connecteur, et la couche d'application voit 1 périphérique d'affichage;

Dans ce mode, dans le fichier de configuration dts, les deux interfaces d'affichage participant au fractionnement sont connectées au même VP et l'attribut rockchip,split-mode de l'interface d'affichage de gauche est activé.

Par exemple, pour activer la fonction de fractionnement de hdmi0 et hdmi1 sur VP0 selon la configuration suivante:

```text
&hdmi0 {
     status = "okay";
};

&hdmi1 {
     status = "okay";
     rockchip,split-mode;
};
&hdmi0_in_vp0 {
     status = "okay";
};

&hdmi1_in_vp0 {
     status = "okay";
};
&hdmi0_in_vp1 {
     status = "disabled";
};

&hdmi0_in_vp2 {
     status = "disabled";
};
&hdmi1_in_vp1 {
     status = "disabled";
};

&hdmi1_in_vp2 {
     status = "disabled";
};
```

Dans l'implémentation du pilote, afin de faciliter l'adaptation des applications de couche supérieure et d'être aussi proche que possible de la technologie double canal MIPI, tout en protégeant les différences d'implémentation sous-jacentes, un seul encodeur et un seul connecteur sont enregistrés dans le système DRM pour les deux interfaces d'affichage sur chaque port vidéo qui effectuent la division. Par conséquent, dans l'espace utilisateur, un seul dispositif de connexion est visible pour chaque CRTC (port vidéo). Cette information peut être confirmée par la sortie de modetest.

Pour les applications Android qui s'attendent à ce que chaque écran corresponde à un périphérique d'affichage indépendant, le hwc Android sur la plateforme Rockchip a été optimisé en conséquence. Pour des détails spécifiques, veuillez vous référer au document 《DrmHwc2 Multi-screen Stitching and Different-display Function Description》.

2\. Mode Split pour différentes interfaces d'affichage: rockchip, double-connecteur-split

(1) Un VP est connecté à 2 interfaces avec des interfaces différentes mais exactement le même timing; (2) Les deux écrans affichent les images de gauche et de demi-écran droit respectivement; (3) La configuration DTS/EDID lit le timing d'un écran unique, et le pilote passe le timing horizontal multiplié par 2 au VOP en appelant l'interface: drm_mode_convert_to_split_mode() ; (4) Le logiciel enregistre 2 connecteurs, et la couche application voit 2 dispositifs d'affichage;

La principale différence avec rockchip, split-mode est l'utilisation de 2 interfaces d'affichage différentes. Étant donné que le framework DRM doit gérer les pilotes des 2 interfaces d'affichage séparément, 2 connecteurs sont enregistrés et la couche application voit 2 périphériques d'affichage. Dans ce mode, la fonction peut être activée en configurant l'attribut : rockchip, dual-connector-split sous le nœud d'interface correspondant, et en même temps, l'attribut : rockchip, left-display peut être utilisé pour marquer l'écran de gauche.

Par exemple, pour activer la fonction de fractionnement de HDMI0 et DP0 sur VP0 selon la configuration suivante, et HDMI0 affiche l'image à moitié écran gauche:

```text
&hdmi0 {
     status = "okay";
     rockchip,dual-connector-split;
     rockchip,left-display;
};

&dp0 {
     status = "okay";
     rockchip,dual-connector-split;
};
&hdmi0_in_vp0 {
     status = "okay";
};

&dp0_in_vp0 {
     status = "okay";
};
&hdmi0_in_vp1 {
     status = "disabled";
};

&hdmi0_in_vp2 {
     status = "disabled";
};

&dp0_in_vp1 {
     status = "disabled";
};
&dp0_in_vp2 {
     status = "disabled";
};
```

## 6. Matériel {#6-hardware-related}

### 6.1 Connexion matérielle de la sortie RVB/mode TTL {#61-hardware-connection-of-rgb-outputttl-mode}

#### 6.1.1 Méthode de connexion matérielle de l'interface RVB VOP 1.0 {#611-hardware-connection-method-of-vop-10-rgb-interface}

1\. Pour déterminer s'il s'agit d'un modèle VOP 1.0 ou VOP 2.0, vous pouvez demander à partir de la version VOP du chapitre 3.1;

2\. Pour la méthode de connexion matérielle de SOC prenant en charge la sortie RGB 24 bits

![Figure de la source : 6.1.1 Méthode de connexion matérielle de l'interface VOP 1.0 RGB; PDF p. 62](/docs/rockchip-drm-display-driver/assets/en-p62-X379.webp)

3\. Pour la méthode de connexion matérielle de SOC prenant en charge la sortie RGB 18 bits

![Figure de la source : 6.1.1 Méthode de connexion matérielle de l'interface VOP 1.0 RGB; PDF p. 63](/docs/rockchip-drm-display-driver/assets/en-p63-X385.webp)

4\. Pour l'interface MCU dans VOP 1.0, la méthode de connexion de la ligne DATA est la même que celle de la connexion parallèle RGB. Il convient de noter que les signaux 4 horloges de la connexion parallèle RGB sont multiplexés dans les signaux de commande de l'interface MCU. Voici la correspondance spécifique:

![Figure de la source : 6.1.1 Méthode de connexion matérielle de l'interface VOP 1.0 RGB; PDF p. 63](/docs/rockchip-drm-display-driver/assets/en-p63-X386.webp)

#### 6.1.2 Méthode de connexion matérielle de l'interface RVB dans VOP 2.0 et versions ultérieures {#612-hardware-connection-method-of-rgb-interface-in-vop-20-and-later-versions}

![Figure source : 6.1.2 Méthode de connexion matérielle de l'interface RGB dans les versions VOP 2.0 et suivantes; PDF p. 64](/docs/rockchip-drm-display-driver/assets/en-p64-X389.webp)

#### 6.1.3 Configuration logicielle correspondant à différents index de mode d'affichage {#613-software-configuration-corresponding-to-different-display-mode-index}

![Figure source : 6.1.3 Configuration du logiciel correspondant à l'index de mode d'affichage différent; PDF p. 64](/docs/rockchip-drm-display-driver/assets/en-p64-X390.webp)

#### 6.1.4 Méthode de connexion matérielle de BT.656 et BT.1120 {#614-hardware-connection-method-of-bt656-and-bt1120}

![Source: 6.1.4 Méthode de connexion matérielle des BT.656 et BT.1120; PDF p. 64](/docs/rockchip-drm-display-driver/assets/en-p64-X391.webp)

Selon les différents ordres de traitement de Y/U/V à la fin de réception, si la couleur de l'affichage est incorrecte, différentes bus_formats peuvent être ajustées dans le DTS pour adaptation. BT.656 et BT.1120 ont respectivement les quatre configurations suivantes:

BT.656 :

```text
#define MEDIA_BUS_FMT_UYVY8_2X8 0x2006
#define MEDIA_BUS_FMT_VYUY8_2X8 0x2007
#define MEDIA_BUS_FMT_YUYV8_2X8 0x2008
#define MEDIA_BUS_FMT_YVYU8_2X8 0x2009
```

BT.1120 :

```text
#define MEDIA_BUS_FMT_UYVY8_1X16 0x200f
#define MEDIA_BUS_FMT_VYUY8_1X16 0x2010
#define MEDIA_BUS_FMT_YUYV8_1X16 0x2011
#define MEDIA_BUS_FMT_YVYU8_1X16 0x2012
```

La définition de MEDIA_BUS_FMT peut être consultée à l'adresse suivante:

```text
./include/uapi/linux/media-bus-format.h
```

### 6.2 Mappage des données LVDS {#62-lvds-data-mapping}

![Figure de la source: 6.2 Cartographie des données du SDVL; PDF p. 65](/docs/rockchip-drm-display-driver/assets/en-p65-X397.webp)

## 7. Instructions de synchronisation des balayages {#7-scan-timing-instructions}

### 7.1 Diagramme temporel d'analyse commun {#71-common-scan-timing-diagram}

![Figure de la source : 7.1 Diagramme de chronométrage courant; PDF p. 66](/docs/rockchip-drm-display-driver/assets/en-p66-X403.webp)

### 7.2 Définition du timing d'analyse par DRM {#72-drms-definition-of-scan-timing}

![Figure de la source : 7.2 Définition du temps de balayage par le DRM; PDF p. 66](/docs/rockchip-drm-display-driver/assets/en-p66-X405.webp)

### 7.3 Relation correspondante et conversion de la configuration logicielle {#73-corresponding-relationship-and-conversion-of-software-configuration}

![Figure de la source : 7.3 Relation correspondante et conversion de la configuration du logiciel; PDF p. 67](/docs/rockchip-drm-display-driver/assets/en-p67-X409.webp)

![Figure de la source : 7.3 Relation correspondante et conversion de la configuration du logiciel; PDF p. 67](/docs/rockchip-drm-display-driver/assets/en-p67-X411.webp)

### 7.4 Affichage du timing actuellement configuré {#74-viewing-the-currently-configured-timing}

![Figure source : 7.4 Affichage du calendrier actuellement configuré; PDF p. 67](/docs/rockchip-drm-display-driver/assets/en-p67-X412.webp)

## 8. Méthode de calcul de la largeur de bande {#8-bandwidth-calculation-method}

### 8.1 Bande passante de l'image {#81-bandwidth-of-the-image}

En prenant comme exemple des données d'image au format ARGB 1080P :

![Figure de la source : 8.1 Bande passante de l'image; PDF p. 68](/docs/rockchip-drm-display-driver/assets/en-p68-X418.webp)

La taille mémoire occupée par un pixel au format ARGB : 4 Octets

La mémoire occupée par les données au format ARGB 1080P : 1920 x 1080 x 4 octets/pixel = 8 100 Ko

Si elle est actualisée à 60 ips, la bande passante occupée est : 8 100 x 60 ips = 474,6 Mo/s

Si le format de données est modifié en YUV420SP(NV12):

![Figure de la source : 8.1 Bande passante de l'image; PDF p. 68](/docs/rockchip-drm-display-driver/assets/en-p68-X419.webp)

Taille de mémoire occupée par un pixel au format NV12 : 1,5 octet

La mémoire occupée par les données de format 1080P NV12 : 1920 x 1080 x 1,5Byte/pixel = 3,037,5 Kbyte

Si elle est actualisée à 60 ips, la bande passante occupée est : 3 037,5 x 60 ips = 178 Mo/s

### 8.2 Bande passante de l'interface d'affichage {#82-bandwidth-of-the-display-interface}

![Figure de la source : 8.2 Bande passante de l'interface d'affichage; PDF p. 68](/docs/rockchip-drm-display-driver/assets/en-p68-X420.webp)

En prenant comme exemple le timing configuré dans la figure ci-dessus, le dclk requis pour un rafraîchissement de 60 images sous le timing actuel est : 131994240 hz, et le dts est en fait configuré à 132000000 hz après arrondi :

```text
htotal = hfp + hsync + hbp + hactive = 15 + 2 + 30 + 1080 = 1,127
vtotal = vfp + vsync + vbp + vactive = 15 + 2 + 15 + 1920 = 1,952
dclk = htotal x vtotal x fps = 1127 x 1952 x 60fps = 131,994,240
```

La fréquence transmise sur l'interface MIPI est :

```text
132M x 3(RGB) x 8(bpc) / 4(lane) / 0.9 = 880 Mbps
```

Parmi eux :

x3(RGB) : signifie que chaque pixel a 3 composants RVB ;

x8(bpc) : signifie que la profondeur de bits de chaque composant est de 8 bits ;

/4(voie) : consiste à calculer le volume de données par voie puisque le volume total de données est transmis sur 4 voies ;

/0.9 : consiste à considérer l'efficacité de transmission du timing mipi.

## 9. Méthodes courantes de débogage {#9-common-debugging-methods}

### 9.1 Vider l'état d'affichage actuel {#91-dump-the-current-display-state}

#### 9.1.1 Utilisation de la commande {#911-using-the-command}

```text
cat /sys/kernel/debug/dri/0/summary
```

![Figure de la source : 9.1.1 Utilisation de la commande; PDF p. 70](/docs/rockchip-drm-display-driver/assets/en-p70-X431.webp)

Il convient de noter que cette commande dépend de la fonction debugfs du noyau. Si le noyau n'active pas la fonction debugfs ou si le système ne monte pas le nœud debugfs, il est nécessaire de s'assurer que le noyau active l'option CONFIG_DEBUG_FS et le monte manuellement par la commande suivante:

```text
mount -t debugfs none /sys/kernel/debug
```

#### 9.1.2 Explication des paramètres {#912-parameter-explanation}

1\. Les deux cases rouges indiquent que les vops utilisés par les deux dispositifs d'affichage sont respectivement ff900000.vop et ff8f0000.vop;

2\. La partie verte représente l'information de connecteur. Les deux dispositifs d'affichage sont respectivement un écran eDP et un écran MIPI;

3\. La partie rose est le mode d'affichage, à partir duquel on peut connaître le timing spécifique, le DCLK et la fréquence de l'image. Dans la figure ci-dessus, les deux dispositifs sont un écran eDP avec une résolution de 1536x2048p60 et un écran MIPI avec une résolution de 1280x720p29 respectivement;

4\. La partie bleue correspond aux informations de la couche VOP. Le premier périphérique d'affichage active la couche win0, avec une taille de 1536x2048 et un format XRGB. Le deuxième périphérique d'affichage active la couche win0, avec une taille de 1280x720 et un format XRGB. src et dst représentent la taille et la position des données source et de l'affichage. Si les tailles de src et dst sont incohérentes, le VOP effectuera un traitement de mise à l'échelle, comme le montre la figure suivante :

![Figure de la source : 9.1.2 Explication du paramètre; PDF p. 71](/docs/rockchip-drm-display-driver/assets/en-p71-X437.webp)

5\. La partie orange contient des informations sur l'état de VOP HDR et CSC. SDR indique que les données envoyées par l'application sont au format SDR. S'il s'agit de données au format HDR, le mot-clé HDR sera vu.

6\. Les informations sommaires de la plateforme VOP2 sont essentiellement les mêmes que celles des plateformes précédentes, sauf que le VOP précédent est changé en Video Port, et les noms de calques sont changés du winx original au Cluster-winx ou à l'Esmart-winx :

![Figure de la source : 9.1.2 Explication du paramètre; PDF p. 71](/docs/rockchip-drm-display-driver/assets/en-p71-X438.webp)

7\. Chaque calque a un attribut de format en dessous. Il peut s'agir d'une valeur standard de quatrecc comme AB24 , XR24 , NV12 , etc., indiquant le format des données dans le tampon de trame affiché par ce calque. La signification spécifique peut être appelée [drm fourcc](https://elixir.bootlin.com/linux/latest/source/include/uapi/drm/drm_fourcc.h).

#### 9.1.3 Vider les informations de configuration actuelle de VOP {#913-dump-vops-current-configuration-information}

En raison de l'architecture complexe de VOP2 et du grand nombre de configurations liées aux registres, nous fournissons les deux méthodes suivantes pour vider les informations de configuration actuelles de VOP:

1\. Obtenez les informations de configuration en catifiant le nœud du périphérique DRM. Par exemple:

(1) Obtenir la configuration du registre des modules de travail dans VOP

```text
cat /sys/kernel/debug/dri/0/active_regs
```

(2) Obtenir la configuration du registre de tous les sous-modules de VOP

```text
cat /sys/kernel/debug/dri/0/regs
```

Les deux commandes ci-dessus peuvent vider les configurations de registre pertinentes de VOP. Couplé avec cat /sys/kernel/debug/dri/0/summary dans le chapitre précédent, les informations sur l'état d'affichage actuel de VOP peuvent être essentiellement vidées.

Il convient de noter que cette fonction est supportée par défaut dans les noyaux Linux-6.1 et suivants. Dans Linux-5.10 et Linux-

4.19, il doit être mis à jour vers une version relativement nouvelle pour être pris en charge. Si vous utilisez ces deux versions du noyau et qu'il n'est pas pratique de mettre à jour, vous pouvez utiliser la méthode 2 ci-dessous.

2\. Utiliser le script [vop2_dump](https://gitee.com/andyshrk/drm/blob/master/res/vop2_dump.sh).sh

Ce script peut plus facilement supprimer les informations d'état d'affichage relatives à vop. La plupart des SDKs sont livrés avec ce script par défaut. Sinon, il peut être obtenu par l'adresse suivante : [vop2_dump](https://gitee.com/andyshrk/drm/blob/master/res/vop2_dump.sh).

Il est à noter que ce script dépend également de debugfs et nécessite le noyau pour activer l'option CONFIG_DEVMEM pour faciliter la lecture du script de la configuration du registre en utilisant la commande io.

### 9.2 Vider le tampon actuellement affiché {#92-dump-the-currently-displayed-buffer}

Parfois, on constate que le contenu affiché à l’écran est anormal. Cette anomalie peut être due à des problèmes dans le lien depuis l'interface d'affichage VOP-&gt;-&gt; écran/moniteur, ou il se peut que les données d'affichage extraites par l'application ci-dessus soient anormales. À ce stade, nous pouvons vider les données du tampon affichées par la couche VOP, puis utiliser un logiciel tel que 7yuv pour vérifier si ces données sont normales. Si ces données sont elles-mêmes anormales, cela signifie que les données envoyées depuis l'espace utilisateur sont problématiques. Sinon, le chemin d'affichage de VOP à l'écran doit être vérifié.

#### 9.2.1 Instructions d'utilisation {#921-usage-instructions}

Premièrement, il est nécessaire de s'assurer que le noyau Linux make menuconfig permet l'option CONFIG_ROCKCHIP_DRM_DEBUG.

![Figure de la source : 9.2.1 Instructions d'utilisation; PDF p. 72](/docs/rockchip-drm-display-driver/assets/en-p72-X443.webp)

1\. Domptez un cadre du tampon actuellement affiché

```text
echo dump > /sys/kernel/debug/dri/0/**ff900000.vop**/vop_dump/dump
```

2\. Exécuter en continu n images du tampon affiché

```text
echo dumpn > /sys/kernel/debug/dri/0/**ff900000.vop**/vop_dump/dump
```

3\. Les fichiers sous-évalués sont enregistrés dans /data/vop_buf/ , et peuvent être consultés à l'aide du logiciel 7yuv.

4\. La partie bold [ff900000.vop] dans le chemin ci-dessus est différente sur différentes plates-formes. Le chemin spécifique peut correspondre au port VOP/Vidéo du chat /sys/kernel/debug/dri/0/sommary node. Par exemple, pour RK3588, le chemin deviendra: /sys/kernel/debug/dri/0/**video_port0**/dump

### 9.3 Utiliser le mode d'autotest VP pour afficher les barres de couleur {#93-use-the-vp-self-test-mode-to-display-color-bars}

Sur les plateformes utilisant l'architecture VOP2, chaque VP supporte l'affichage de barres de couleurs en mode auto-test. En prenant VP0 comme exemple, les commandes sont les suivantes :

```text
Enable horizontal color bar:
  echo 1 > /sys/kernel/debug/dri/0/video_port0/color_bar
Enable vertical color bar:
  echo 2 > /sys/kernel/debug/dri/0/video_port0/color_bar
Disable color bar:
  echo 0 > /sys/kernel/debug/dri/0/video_port0/color_bar
```

1\. Affiche l'effet lorsque color_bar est réglé à 1

![Figure de la source : 9.3 Utiliser le mode d'auto-essai VP pour afficher les barres de couleurs; PDF p. 73](/docs/rockchip-drm-display-driver/assets/en-p73-X451.webp)

2\. Affiche l'effet lorsque color_bar est réglé à 2

![Figure de la source : 9.3 Utiliser le mode d'auto-essai VP pour afficher les barres de couleurs; PDF p. 73](/docs/rockchip-drm-display-driver/assets/en-p73-X452.webp)

Pour les scénarios dans lesquels l'écran ne peut pas être affiché ou l'affichage est anormal dans les produits, le mode d'auto-test VP peut être utilisé pour le débogage selon le processus suivant :

1. Si le mode d'auto-essai VP peut afficher des barres de couleur normalement, il peut être exclu qu'il y ait des anomalies dans l'interface d'affichage et dans l'écran-fin. L'accent devrait être mis sur l'existence d'anomalies dans le VOP et l'espace utilisateur;

2. Si le mode d'autotest VP ne peut pas afficher normalement les barres de couleur, l'accent doit être mis sur les anomalies possibles dans VOP et les modules après VOP.

### 9.4 Ajuster le niveau du journal d'impression DRM pour capturer les journaux {#94-adjust-the-drm-print-log-level-to-capture-logs}

DRM définit les niveaux d'impression suivants en fonction de différentes interfaces. L'impression de l'interface à activer ou à désactiver peut être déterminée par le noeud de débogue DRM. Par exemple, si vous voulez afficher l'impression d'ATOMIC, vous pouvez saisir la commande :

```text
echo 0x10 > /sys/module/drm/parameters/debug
```

Si vous souhaitez voir toutes les informations de débogage, vous pouvez entrer la commande :

```text
echo 0xff > /sys/module/drm/parameters/debug
```

Parmi eux, le bit 5 de 0x20 correspond aux informations liées à vsync. Le contenu imprimé est très volumineux. Si cette information n'est pas concernée lors du débogage, ce bit n'est généralement pas activé.

Pour plus de niveaux d'impression, vous pouvez afficher la définition suivante :

```text
Enable debug output, where each bit enables a debug category.
Bit 0 (0x01) will enable CORE messages (drm core code)
Bit 1 (0x02) will enable DRIVER messages (drm controller code)
Bit 2 (0x04) will enable KMS messages (modesetting code)
Bit 3 (0x08) will enable PRIME messages (prime code)
Bit 4 (0x10) will enable ATOMIC messages (atomic code)
Bit 5 (0x20) will enable VBL messages (vblank code)
Bit 7 (0x80) will enable LEASE messages (leasing code)
Bit 8 (0x100) will enable DP messages (displayport code)
```

Il y a beaucoup d'impressions ici et, par défaut, elles ne sont pas imprimées sur le port série. Par conséquent, après avoir activé le commutateur de débogage correspondant, seule une partie des informations de débogage sera vue par défaut dans le terminal du port série. Pour obtenir les informations complètes du journal, la commande dmesg doit être utilisée pour la visualisation.

### 9.5 Afficher l'horloge d'affichage actuelle {#95-view-the-current-display-clock}

L'horloge est l'un des facteurs clés qui affectent le module d'affichage. Par conséquent, nous devons souvent obtenir l'horloge fournie par le système actuel. Il peut être obtenu par les commandes suivantes:

1\. Obtenir l'arbre entier de l'horloge

```text
cat /sys/kernel/debug/clk/clk_summary
```

2\. Si seulement se concentrer sur l'horloge VOP

```text
cat /sys/kernel/debug/clk/clk_summary | grep vop
```

Pour les interfaces d'affichage telles que HDMI/DP/VGA/CVBS, le DCLK correspondant à chaque résolution a des exigences standard strictes. Si l'horloge DCLK est incorrecte, des problèmes peuvent survenir tels qu'une incapacité à afficher ou des problèmes de compatibilité d'affichage. Pour les interfaces d'affichage telles que eDP/LVDS/MIPI/RGB, il existe généralement une certaine marge.

Lorsque le pilote VOP2 permet l'interface d'affichage correspondante, il y aura l'impression suivante, qui montre la fréquence d'horloge requise par l'interface d'affichage et la fréquence d'horloge obtenue du système. Une attention particulière doit être accordée lorsque les deux ne correspondent pas.

```text
rockchip-vop2: [vop2_crtc_atomic_enable] Update mode to 3840x2160p60, type: 10(if:200) for vp2 dclk: 533280000
fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out2 div: 2 dclk_core2 div: 2
fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop2 to 533280000, get 533279987
```

Ce journal montre qu'une interface DP (jugée par type) est activée sur VP2, affichant une résolution 4K. La dclk requise est 533280000 HZ, mais la valeur attribuée par système est 533279987 HZ. Étant donné que DP a des exigences très élevées pour la précision de dclk, dans ce cas, l'écran est le plus susceptible de ne pas s'allumer.

### 9.6 Forcer l'allumage/l'extinction du dispositif d'affichage {#96-force-turn-onoff-the-display-device}

En prenant LVDS comme exemple :

Désactivez LVDS : echo désactivé &gt; /sys/class/drm/card0-LVDS-1/status

Activez LVDS : echo sur &gt; /sys/class/drm/card0-LVDS-1/status

### 9.7 Afficher l'utilisation du tampon DRM {#97-view-the-usage-of-drm-buffer}

L'utilisation du tampon appliqué via DRM GEM peut être connue via la commande suivante :

```text
cat /sys/kernel/debug/dri/0/mm_dump
```

![Figure de la source : 9.7 Visualiser l'utilisation du tampon DRM; PDF p. 75](/docs/rockchip-drm-display-driver/assets/en-p75-X460.webp)

### 9.8 Afficher l'état du GPIO {#98-view-the-gpio-state}

Au cours de l'étape initiale de l'éclairage et de l'éclairage d'écran du projet, il est souvent nécessaire de contrôler la puissance de l'écran ou du rétroéclairage en contrôlant l'état du GPIO. Nous pouvons confirmer si l'état GPIO configuré par le logiciel est correct à travers la commande suivante:

```text
cat /sys/kernel/debug/gpio
```

![Figure de la source : 9.8 Voir l'état GPIO; PDF p. 75](/docs/rockchip-drm-display-driver/assets/en-p75-X461.webp)

### 9.9 Utilisation de modetest {#99-usage-of-modetest}

modetest est un outil en ligne de commande intégré dans libdrm pour tester le système drm. Il peut fournir les fonctions suivantes:

1\. Domptez l'état de base du système de drm

```text
[root@RK356X:/]# modetest -M rockchip
Encoders:
id   crtc type possible crtcs possible clones
151  0   Virtual 0x00000007 0x00000000
153  0   TMDS 0x00000002 0x00000000
155  71  TMDS 0x00000001 0x00000000
166  0   DPI  0x00000004 0x00000000
Connectors:
id   encoder status name     size (mm) modes encoders
154  0    disconnected eDP-1 0x0       0    153
 props:
     1 EDID:
          flags: immutable blob
          blobs:
          value:
     2 DPMS:
          flags: enum
          enums: On=0 Standby=1 Suspend=2 Off=3
          value: 0
156  155  connected HDMI-A-1 530x300   31   155
 modes:
     name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot)
 1920x1080 60 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: preferred, driver
 1920x1080 60 1920 2008 2052 2200 1080 1084 1089 1125 148352 flags: phsync, pvsync; type: driver
 1920x1080 50 1920 2448 2492 2640 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: driver
 1280x720 60 1280 1390 1430 1650 720 725 730 750 74250 flags: phsync, pvsync; type: driver
 720x576 50 720 732 796 864 576 581 586 625 27000 flags: nhsync, nvsync; type: driver
 720x480 60 720 736 798 858 480 489 495 525 27027 flags: nhsync, nvsync; type: driver
 props:
167  0    disconnected HDMI-A-2 0x0    0    166
 props:
CRTCs:
id   fb   pos  size
71   0    (0,0) (1920x1080)
  60 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: userdef
 props:
     72 PLANE_MASK:
          flags: immutable bitmask
          values: Cluster0=0x1 Cluster1=0x2 Esmart0=0x4 Esmart1=0x8 Smart0=0x10 Smart1=0x20 Cluster2=0x40 Cluster3=0x80 Esmart2=0x100 Esmart3=0x200
          value: 21
     26 GAMMA_LUT:
          flags: blob
          blobs:
          value:
     27 GAMMA_LUT_SIZE:
          flags: immutable range
          values: 0 4294967295
          value: 1024
87   0    (0,0) (0x0)
  0 0 0 0 0 0 0 0 0 0 flags: ; type:
 props:
     88 PLANE_MASK:
          flags: immutable bitmask
          values: Cluster0=0x1 Cluster1=0x2 Esmart0=0x4 Esmart1=0x8 Smart0=0x10 Smart1=0x20 Cluster2=0x40 Cluster3=0x80 Esmart2=0x100 Esmart3=0x200
          value: 34
     26 GAMMA_LUT:
          flags: blob
          blobs:
          value:
     27 GAMMA_LUT_SIZE:
          flags: immutable range
          values: 0 4294967295
          value: 1024
103  0    (0,0) (0x0)
  0 0 0 0 0 0 0 0 0 0 flags: ; type:
 props:
     104 PLANE_MASK:
          flags: immutable bitmask
          values: Cluster0=0x1 Cluster1=0x2 Esmart0=0x4 Esmart1=0x8 Smart0=0x10 Smart1=0x20 Cluster2=0x40 Cluster3=0x80 Esmart2=0x100 Esmart3=0x200
          value: 8
     26 GAMMA_LUT:
          flags: blob
          blobs:
          value:
     27 GAMMA_LUT_SIZE:
          flags: immutable range
          values: 0 4294967295
          value: 1024
Planes:
id   crtc fb   CRTC x,y x,y  gamma size possible crtcs
57   0    0    0,0      0,0  0         0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16
 props:
     8 type:
          flags: immutable enum
          enums: Overlay=0 Primary=1 Cursor=2
          value: 1
     60 alpha:
          flags: range
          values: 0 65535
          value: 65535
     61 pixel blend mode:
          flags: enum
          enums: None=2 Pre-multiplied=0 Coverage=1
          value: 0
     62 zpos:
          flags: range
          values: 0 7
          value: 0
     63 NAME:
          flags: immutable bitmask
          values: Smart0-win0=0x1
          value: 1
     70 colorkey:
          flags: range
          values: 0 2164260863
          value: 0
73   0    0    0,0      0,0  0         0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16
 props:
     8 type:
          flags: immutable enum
          enums: Overlay=0 Primary=1 Cursor=2
          value: 1
     76 alpha:
          flags: range
          values: 0 65535
          value: 65535
     77 pixel blend mode:
          flags: enum
          enums: None=2 Pre-multiplied=0 Coverage=1
          value: 0
     78 zpos:
          flags: range
          values: 0 7
          value: 1
     79 NAME:
          flags: immutable bitmask
          values: Smart1-win0=0x2
         value: 2
     86 colorkey:
         flags: range
         values: 0 2164260863
         value: 0
89   0   0    0,0       0,0  0        0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16 NV12 NV16 NV24 NA12 NA16 NA24 YVYU VYUY
 props:
     8 type:
         flags: immutable enum
         enums: Overlay=0 Primary=1 Cursor=2
         value: 1
     92 alpha:
         flags: range
         values: 0 65535
         value: 65535
     93 pixel blend mode:
         flags: enum
         enums: None=2 Pre-multiplied=0 Coverage=1
         value: 0
     94 zpos:
         flags: range
         values: 0 7
         value: 2
     95 NAME:
         flags: immutable bitmask
         values: Esmart1-win0=0x4
         value: 4
105  0   0    0,0       0,0  0        0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16 NV12 NV16 NV24 NA12 NA16 NA24 YVYU VYUY
 props:
     8 type:
         flags: immutable enum
         enums: Overlay=0 Primary=1 Cursor=2
         value: 0
     108 alpha:
         flags: range
         values: 0 65535
         value: 65535
     109 pixel blend mode:
         flags: enum
         enums: None=2 Pre-multiplied=0 Coverage=1
         value: 0
     110 zpos:
         flags: range
         values: 0 7
         value: 3
     111 NAME:
         flags: immutable bitmask
         values: Esmart0-win0=0x8
         value: 8
```

La première partie de la sortie des Encoders correspond à la seconde partie des Connecteurs. De la sortie Dump, on peut voir que : Le Connectore eDP-1 a un id de 154, son id correspondant est 153, et il est dans l'état `disconnected`, ce qui indique que le pilote sous-jacent n'a pas détecté la connexion de ce périphérique eDP. La valeur `possible crtcs` de l'Encoder 153 est 2, c'est-à-dire BIT(1), qui est un masque AND bit-wise, indiquant que ce eDP ne peut être connecté qu'à VP1.

Le connecteur HDMI-A-1 a un identifiant de 156, son identifiant d'encodeur correspondant est 155 et il est dans l'état `connected`, indiquant que le pilote sous-jacent a détecté qu'un périphérique d'affichage est connecté à cette interface HDMI. Les `modes` sont les résolutions prises en charge par le périphérique d'affichage correspondant signalées par le pilote. CRTC correspond au Port Vidéo en VOP 2.0 ou vop en VOP 1.0. Les plans correspondent aux couches. Les informations répertoriées incluent les VP entre lesquels la couche peut basculer (`possible crtcs`) et les formats pris en charge (`formats`). 2. Affichez des barres de couleurs de différentes couleurs sur l'interface d'affichage correspondante. Cette fonction peut être utilisée pour vérifier simplement le pilote Drm. 

```sh
modetest -M rockchip -s 156@71:1920x1080
```

Par la commande ci-dessus, des barres de couleur smpte similaires à celles qui suivent peuvent être affichées sur HDMI-A-1, où 156 est l'id de HDMI-A-1 et 71 est l'id de VP0.

![Figure de la source : 9.9 Utilisation du modetest; PDF p. 79](/docs/rockchip-drm-display-driver/assets/en-p79-X475.webp)

3\. Modifier temporairement les valeurs de certains attributs drm manuellement

Pour plus de méthodes d'utilisation, vous pouvez vous référer aux instructions d'utilisation suivantes :

![Figure de la source : 9.9 Utilisation du modetest; PDF p. 80](/docs/rockchip-drm-display-driver/assets/en-p80-X478.webp)

Il est à noter que modetest spécifie les ressources de Drm comme le plan, la crtc et le connecteur par id. Ces ids peuvent être interrogés par modetest ou par la commande suivante:

```text
cat /sys/kernel/debug/dri/0/state
```

### 9.10 Utilisation de xrandr {#910-usage-of-xrandr}

xrandr est un outil de configuration d'affichage sur le système graphique utilisant Xserver. Il peut être utilisé pour vider les informations d'affichage du système et également pour configurer la sortie d'affichage du système.

```text
root@linaro-alip:/# xrandr
Screen 0: minimum 320 x 200, current 1920 x 2048, maximum 8192 x 8192
eDP-1 connected primary 1536x2048+0+0 (normal left inverted right x axis y axis) 0mm x 0mm
  1536x2048 59.99*+
HDMI-1 connected 1920x1080+0+0 (normal left inverted right x axis y axis) 708mm x 398mm
  1920x1080 60.00*+ 50.00 59.94 30.00 24.00 29.97 23.98
  1920x1080i 60.00 50.00 59.94
  1280x1024 60.02
  1440x900 59.90
  1360x768 60.02
  1280x720 60.00 50.00 59.94
  1024x768 60.00
  800x600 60.32
  720x576 50.00
  720x576i 50.00
  720x480 60.00 59.94
  720x480i 60.00 59.94
  640x480 60.00 59.94
DP-1 disconnected (normal left inverted right x axis y axis)
```

Cet outil est un outil à usage général dans l'environnement Xserver. Pour une introduction détaillée, veuillez vous référer à [Xrandr](https://wiki.archlinux.org/title/Xrandr)

### 9.11 Pause et démarrage du processus d'affichage {#911-pause-and-start-the-display-process}

Parfois, pour faciliter le débogage, nous espérons que l'application s'arrêtera à une scène fixe. Nous pouvons utiliser les commandes suivantes pour suspendre et reprendre le processus d'affichage.

Pour le processus Android Surfaceflinger :

1\. Arrêter le processus

```text
kill -STOP `pgrep surfaceflinger`
```

2\. Reprendre le processus

```text
kill -CONT `pgrep surfaceflinger`
```

Pour le processus Linux Weston :

1\. Arrêter le processus

```text
Kill -STOP `pgrep weston`
```

2\. Reprendre le processus

```text
kill -CONT `pgrep weston`
```

Pour le processus Linux Xserver :

1\. Arrêter le processus

```text
Kill -STOP `pgrep Xorg`
```

2\. Reprendre le processus

```text
kill -CONT `pgrep Xorg`
```

Dans le processus de développement quotidien, lorsque nous espérons modifier temporairement certaines configurations de registre du VOP via la commande io pour afficher un certain effet d'affichage, nous devons accorder une attention particulière à l'utilisation de commandes similaires pour arrêter à l'avance le processus principal d'affichage correspondant dans l'espace utilisateur. Dans le cas contraire, la mise à jour du processus d'affichage écrasera à tout moment les modifications du registre local.

### 9.12 Obtenir les informations EDID {#912-obtain-edid-information}

En prenant HDMI comme exemple :

```text
cat /sys/class/drm/card0-HDMI-A-1/edid > /data/edid.bin
```

### 9.13 Afficher l'état HDMI {#913-view-hdmi-status}

```text
cat /sys/kernel/debug/dw-hdmi/status
```

![Figure de la source : 9.13 Voir le statut de l'IMHD; PDF p. 81](/docs/rockchip-drm-display-driver/assets/en-p81-X484.webp)

## 10. FAQ {#10-faq}

### 10.1 VOP POST_BUF_EMPTY {#101-vop-post_buf_empty}

Il peut y avoir un journal semblable à celui-ci :

![Source: 10.1 VOP POST_BUF_EMPTY; PDF p. 82](/docs/rockchip-drm-display-driver/assets/en-p82-X490.webp)

Les raisons possibles sont les suivantes :

1\. Bande passante insuffisante

Si la bande passante du système est insuffisante, le VOP ne peut pas obtenir les données en temps opportun, ce qui entraîne une erreur de vide post buf. Les efforts suivants peuvent être faits:

(1) Essayez de fixer le DDR à la fréquence la plus élevée ; (2) Allongez la période de suppression de l'écran pour augmenter le temps de récupération de données par ligne ;

2\. erreur iommu

Confirmez s'il y a une erreur de défaut de page iommu comme indiqué dans la figure suivante. Si oui, essayez de mettre à jour le dernier code pour tester d'abord. Si le problème existe toujours dans le dernier code, veuillez soumettre un système de remine et joindre le journal correspondant;

![Source: 10.1 VOP POST_BUF_EMPTY; PDF p. 82](/docs/rockchip-drm-display-driver/assets/en-p82-X492.webp)

3\. La tension logique est trop basse

Si la tension logique est trop basse, elle causera des anomalies VOP. Vous pouvez essayer de l'augmenter de 100mv pour tester;

4\. Exigences d'alignement AFBDC/IFBDC

Pour les plateformes telles que PX30/RK3326, RK3368, RK3399, RK356X et RK3588, si la résolution de l'écran n'est pas alignée sur 16 pixels, vous pouvez essayer d'éteindre la fonction afbdc/ifbdc. La méthode de modification se réfère au chapitre 1.3.1 du document -FAQ- DRM-HWC.

### 10.2 Réglage de l'effet d'affichage {#102-display-effect-adjustment}

Le module BCSH à l'intérieur du VOP prend en charge le réglage de la luminosité, du contraste, de la saturation et de la chrominance. Il peut être ajusté en configurant les attributs correspondants sous le connecteur via modetest. Pour le système Android, il existe une implémentation de configuration d'attributs basée sur le système Android. La valeur par défaut est 50 et N est incrémenté de 1 à chaque fois.

Avant Android 9.0, utilisez les commandes :

```text
setprop persist.sys.brightness.main val
setprop persist.sys.contrast.main val
setprop persist.sys.saturation.main val
setprop persist.sys.hue.main val
setprop sys.display.timeline N+1
```

Après Android 9.0, utilisez les commandes :

```text
setprop persist.vendor.brightness.main val
setprop persist.vendor.contrast.main val
setprop persist.vendor.saturation.main val
setprop persist.vendor.hue.main val
setprop vendor.display.timeline N+1
```

À partir d'Android 11, le SDK a intégré un ensemble complet d'outils et de documents de réglage des effets d'affichage. Vous pouvez consulter la description de document suivante dans le SDK Android:

RKDocs/common/display/Rockchip_Introduction_Display_Adjust_APK_CN.pdf

### 10.3 L'écran ne s'allume pas / Affichage anormal après le réveil en veille prolongée / Problème de non-affichage {#103-screen-fails-to-light-up--abnormal-display-after-hibernation-wake-up--no--display-problem}

Effectuer d'autres confirmations sur les aspects suivants :

1. Confirmez s'il y a un rétroéclairage ;

2. Confirmez si l'alimentation électrique et le contrôle de réinitialisation de l'écran sont normaux ;

3. Confirmez si les délais de mise sous tension et de mise hors tension répondent aux exigences des spécifications de l'écran ;

### 10.4 Comment activer la fonction d'affichage pour RK3308/RV1106/RV1103 {#104-how-to-enable-display-function-for-rk3308rv1106rv1103}

Grâce au concept de conception légère de RK3308/RV1106/RV1103, ils prennent en charge une mémoire relativement petite, de sorte que la fonction d'affichage n'est pas prise en charge par défaut. Si l'affichage doit être activé, les configurations suivantes sont requises:

1\. Modification U-Boot

RK3308 U-Boot Interface RGB/MCU affichage de la configuration de référence rk3308-display.config:

```text
make rk3308_defconfig rk3308-display.config &&./make.sh
```

RV1106/RV1103 U-Boot RGB/MCU interface affichage de référence configuration rv1106-display.config:

```text
make rv1106_defconfig rv1106-display.config &&./make.sh
```

2\. Modification du noyau

RK3308 VOP ne supporte pas IOMMU, donc l'allocation de mémoire doit être à partir du tampon de cma réservé. La CMA_SIZE par défaut est de 16M. Si l'allocation de mémoire échoue, vous pouvez vous référer à la méthode suivante pour modifier CMA_SIZE :

```text
@@ -784,7 +786,12 @@ CONFIG_ARCH_SUPPORTS_MEMORY_FAILURE=y
# CONFIG_MEMORY_FAILURE is not set
# CONFIG_TRANSPARENT_HUGEPAGE is not set
# CONFIG_CLEANCACHE is not set
-# CONFIG_CMA is not set
+CONFIG_CMA=y
+# CONFIG_CMA_INACTIVE is not set
+# CONFIG_CMA_DEBUG is not set
+# CONFIG_CMA_DEBUGFS is not set
+# CONFIG_CMA_SYSFS is not set
+CONFIG_CMA_AREAS=7
# CONFIG_ZPOOL is not set
# CONFIG_ZBUD is not set
# CONFIG_ZSMALLOC is not set
@@ -4917,6 +4925,18 @@ CONFIG_DMA_NONCOHERENT_MMAP=y
CONFIG_DMA_COHERENT_POOL=y
CONFIG_DMA_REMAP=y
CONFIG_DMA_DIRECT_REMAP=y
+CONFIG_DMA_CMA=y
+# CONFIG_DMA_PERNUMA_CMA is not set
+
+#
+# Default contiguous memory area size:
+#
+CONFIG_CMA_SIZE_MBYTES=32
+CONFIG_CMA_SIZE_SEL_MBYTES=y
+# CONFIG_CMA_SIZE_SEL_PERCENTAGE is not set
+# CONFIG_CMA_SIZE_SEL_MIN is not set
+# CONFIG_CMA_SIZE_SEL_MAX is not set
+CONFIG_CMA_ALIGNMENT=8
# CONFIG_DMA_API_DEBUG is not set
CONFIG_SGL_ALLOC=y
CONFIG_CPU_RMAP=y
```

Configuration de référence du noyau RK3308 RGB vers l'écran MIPI (piste de pont RK618) rk3308bs_mipi_display.config:

```text
make ARCH=arm64 rk3308_linux_defconfig rk3308bs_mipi_display.config
```

RV1106/RV1103 noyau interface RGB/MCU afficher la configuration de référence rv1106-evb.config:

```text
make ARCH=arm rv1106_defconfig rv1106-evb.config
```

### 10.5 Méthode pour désactiver iommu {#105-method-to-turn-off-iommu}

Après avoir désactivé le vop iommu, la mémoire appliquée via DRM sera allouée à partir de la mémoire CMA. La taille de mémoire CMA par défaut du système est de 16 Mo. Il doit être ajusté à la taille correspondante en fonction des exigences de la scène ; sinon, l'allocation de mémoire risque d'échouer.

![Figure de la source : 10.5 Méthode d'arrêt de l'iommu; PDF p. 84](/docs/rockchip-drm-display-driver/assets/en-p84-X502.webp)

### 10.6 Documents de référence d'application pour diverses interfaces {#106-application-reference-documents-for-various-interfaces}

| Module | Documenter |
| --- | --- |
| RGB/MCU | Rockchip_Developer_Guide_RGB_MCU_CN.pdf |
| BT656/BT1120 | Rockchip_Developer_Guide_BT656_TX_AND_BT1120_TX_CN.pdf |
| LVDS | Rockchip_Developer_Guide_LVDS_CN.pdf |
| MIPI-DSI | Rockchip_Developer_Guide_MIPI_DSI2_CN.pdf |
| eDP | Rockchip_Developer_Guide_eDP_CN.pdf |
| DP | Rockchip_Developer_Guide_DisplayPort_CN.pdf |
| HDMI | Rockchip_Developer_Guide_HDMI_CN.pdf |

### 10.7 Problème de calcul de la fréquence d'images de l'écran RVB/MCU {#107-rgbmcu-screen-frame-rate-calculation-problem}

Étant donné :

```text
htotal = hactive + hback-porch + hfront-porch + hsync-len
vtotal = vactive + vback-porch + vfront-porch + vsync-len
```

N est le nombre de cycles nécessaires pour envoyer un pixel :

| bus_format | Un pixel a besoin de N Cycle pour envoyer |
| --- | --- |
| MEDIA_BUS_FMT_RGB888_1X24 MEDIA_BUS_FMT_RGB666_1X18 MEDIA_BUS_FMT_RGB565_1X16 | 1 |
| MEDIA_BUS_FMT_RGB888_3X8 | 3 |
| MEDIA_BUS_FMT_RGB888_DUMMY_4X8 | 4 |

Sur la base des informations ci-dessus, la fréquence d'images peut être calculée comme suit :

| Type d'interface | Calcul de la fréquence d'images |
| --- | --- |
| RGB | fps = dclk / (htotal x vtotal x N) |
| MCU | fps = dclk / (htotal x vtotal x (mcu-pix-total + 1) x N) |

### 10.8 Comment écrire un pilote pour une puce de conversion tierce {#108-how-to-write-a-driver-for-a-third-party-conversion-chip}

Pour certaines puces de conversion tierces qui nécessitent des pilotes logiciels, nous devons utiliser l'interface de pont de cadre DRM pour enregistrer le connecteur au cadre. En prenant le RGB2HDMI SII902X comme exemple, rockchip_rgb.c agit actuellement comme encodeur et sii902x.c agit comme connecteur. Plus précisément, vous pouvez vous référer à l'implémentation du pilote SII902X:

```text
drivers/gpu/drm/bridge/sii902x.c
```

### 10.9 Combien de tranches RK3588 supporte-t-elle et quelle est la largeur maximale de la tranche supportée? {#109-how-many-slices-does-rk3588-dsc-support-and-what-is-the-maximum-supported-slice-width}

RK3588 a 2 DSC. HDMI0 et DSI0 utilisent DSC0 (DSC_8K), qui peut supporter le nombre de tranches: 1, 2, 4, 8. Les largeurs correspondantes de tranches sont xres / 1, xres / 2, xres / 4, xres / 8. La largeur maximale que DSC_8K peut supporter est 7680, donc la largeur maximale de slice_width est aussi 7680. HDMI1 et DSI1 utilisent DSC1 (DSC_4K), qui peut supporter le nombre de tranches: 1, 2. Les largeurs correspondantes de tranches sont xres / 1, xres / 2. La largeur maximale de DSC_4K peut supporter 4096, de sorte que le maximum de slice_width est également 4096.

### 10.10 Conditions requises pour l'aclk pour les résolutions supérieures à 4kP60 {#1010-requirements-for-aclk-for-resolutions-higher-than-4kp60}

Pour les plateformes comme RK3588 qui supportent des résolutions supérieures à 4KP60 (comme 4KP120, 8KP30, 8KP60, etc.), l'aclk 500M par défaut ne peut pas satisfaire aux exigences de ces résolutions. Par conséquent, la fréquence d'aclk doit être réglée à 800M dans le DTS. Sinon, des bandes horizontales peuvent apparaître sur l'écran en raison de performances VOP insuffisantes. La méthode de modification est la suivante:

```text
&vop {
  assigned-clocks = <&cru ACLK_VOP>;
  assigned-clock-rates = <800000000>;
};
```

### 10.11 Comment activer la fonction de miroir d'affichage par défaut {#1011-how-to-enable-the-display-mirror-function-by-default}

Dans certains projets, en raison de moules et d'orientations d'écran incohérents, il peut être souhaité de refléter le contenu d'affichage par défaut dans le logiciel.

L'affichage miroir par défaut de direction Y n'est pas pris en charge. L'affichage miroir par défaut de direction X n'est supporté que par les versions VOP V2.0 et ci-dessus (voir le chapitre --Caractéristiques de base de chaque plateforme pour plus de détails). La méthode de configuration est illustrée comme suit:

```text
&vp1 {
  xmirror-enable;
};
```

### 10.12 Problème des écrans à petite résolution sur RV1106/RV1103 Non allumé / Affichage anormal {#1012-problem-of-small-resolution-screens-on-rv1106rv1103-failing-to-light-up--abnormal-display}

Pour les plateformes RV1106 et RV1103, la source d'horloge de dclk_vop peut être GPLL ou CPLL. Leurs fréquences par défaut sont respectivement 1188000 KHz et 1000000 KHz. Le module CRU est conçu de telle sorte que le coefficient maximal de division de fréquence de dclk_vop pris en charge soit 32:

![Figure source : 10.12 Problème des écrans à petite résolution sur RV1106/RV1103 Non allumé /; PDF p. 86](/docs/rockchip-drm-display-driver/assets/en-p86-X513.webp)

Par conséquent, les fréquences minimales de dclk_vop sous les deux PLL sont de 37125 KHz et 31250 KHz par défaut. Si l'horloge pixel de la résolution prise en charge par l'écran est inférieure aux fréquences ci-dessus, elle peut entraîner des problèmes tels que l'absence d'éclairage ou l'affichage anormal. Si l'on doit prendre en charge un dispositif d'affichage avec une résolution plus petite (par exemple, une résolution de 720x480p60/720x576p60 avec une horloge pixel de 27000 KHz), il suffit de modifier la fréquence de la source d'horloge GPLL ou CPLL pour réduire la fréquence minimale supportée par dclk_vop:

```text
&vop {
  assigned-clocks = <&cru PLL_GPLL>;
  assigned-clock-rates = <594000000>;
};
```

Il convient de noter que :

Les écrans RVB/MCU peuvent généralement prendre en charge une certaine plage de fréquences d'horloge (correspondant à la fréquence d'horloge MIN/TYP/MAX).

Les données sont indiquées dans la fiche technique. Si la fréquence minimale de dclk_vop sous la GPLL/CPLL par défaut peut satisfaire aux exigences du taux d'horloge MAX, il est recommandé de ne pas modifier la fréquence de la source d'horloge GPLL/CPLL autant que possible. GPLL et CPLL sont généralement utilisés comme sources d'horloge pour plusieurs modules. Il est nécessaire de confirmer si la modification de la fréquence de la source d'horloge affectera d'autres modules en plus de VOP selon le scénario d'application spécifique.

## 11. Comment trouver plus efficacement les problèmes {#11-how-to-more-efficiently-locate-problems}

Dans le développement quotidien, si un bug ou un problème est détecté, l'analyse scientifique et la communication peuvent aider à résoudre et à faire converger le problème plus rapidement. Pour les problèmes liés à l'affichage, nous recommandons aux développeurs d'effectuer les confirmations suivantes après avoir détecté le problème.

1. Vérifiez le journal du noyau ou le journal de la couche application pour voir s'il y a des invites anormales évidentes.

2. Si une invite de journal anormale est trouvée dans le noyau, recherchez le pilote du noyau en fonction du journal et trouvez le code approprié pour voir quelle logique de jugement est utilisée pour générer ces journaux anormaux.

3. Confirmez si le problème est probabiliste ou reproductible.

4. Pour les appareils tels que HDMI et DP prenant en charge plusieurs résolutions, vérifiez si l'anomalie se produit uniquement à une résolution spécifique ou à toutes les résolutions, et confirmez si le problème se produit uniquement sur un écran spécifique ou sur tous les écrans.

5. S'il s'agit d'un problème lié à la compatibilité HDMI ou DP, dans le cadre du contrôle des variables, recherchez un appareil tiers à des fins de comparaison pour voir comment l'appareil tiers se comporte dans les mêmes conditions.

6. Si l'anomalie se produit dans le scénario de lecture vidéo, vérifiez si le problème se produit uniquement avec des vidéos ou des applications spécifiques, ou avec n'importe quelle vidéo ou application.

7. Si aucune direction ne peut être trouvée, confirmez si cette anomalie a toujours existé ou ne s'est produite qu'après la mise à jour d'un code ou d'une version spécifique. Si c'est le cas, utilisez la méthode de recherche binaire et la méthode des variables de contrôle pour savoir quelle version ou quel module a été mis à jour avant que l'anomalie ne se produise.

## 12. Le Conseil de sécurité Documents de référence {#12-reference-documents}

1. Rockchip_drm_integration_helper-zh.pdf

2. Rockchip_DRM_Panel_Porting_Guide.pdf

3. Rockchip_Developer_Guide_HDMI_CN.pdf

4. RK3588_MIPI_DSI2_Developer_Guide_CN.pdf

5. Rockchip_BT656_TX_AND_BT1120_TX_Developer_Guide_CN.pdf

6. Chip de roche RK3568 Datasheet.pdf

7. Développement Rockchip rk fb guide.pdf

8. Wikipedia pour Direct_Rendering_Manager

9. Guide du développeur Linux DRM

{% endraw %}
