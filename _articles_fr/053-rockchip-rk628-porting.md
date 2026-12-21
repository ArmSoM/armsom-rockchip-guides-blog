---
title: 'Rockchip RK628 Pour-Tous: Affichage complet, HDMI IN, Audio et Guide de débogage'
description: RK628D/F/H complet Pour toute référence pour le portage du pilote, DTS, réglage du signal, entrée HDMI, audio, test et dépannage.
translation_key: 053-rockchip-rk628-porting
slug: 053-rockchip-rk628-porting
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- RK628
- Affichage
- HDMI
- I2C
- V4L2
keywords: ArmSoM Rockchip RK628 pour tous les affichages HDMI IN V4L2
excerpt: RK628D/F/H complet Pour toute référence pour le portage du pilote, DTS, réglage du signal, entrée HDMI, audio, test et dépannage.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK628 Pour-Tous: Affichage complet, HDMI IN, Audio et Guide de débogage

## Applicabilité d’ArmSoM {#armsom-applicability}

C'est une référence de plateforme Rockchip, pas un rapport de test matériel ArmSoM. RK628D/F/H sont des puces externes de pont; l'utilisation sur une carte ArmSoM particulière dépend des signaux exposés, de la puissance, I2C, GPIO, des interruptions, des horloges et de la cible SDK/BSP. La source couvre séparément les pilotes Misc, Media et U-Boot, y compris RK3399, RK356x, RK3588, RK3576 et RK3562 sous différentes branches du noyau. Cela n'établit pas de soutien dans chaque conseil. Vérifiez les conditions préalables de la plateforme et du noyau pour chaque scénario. Aucune validation matérielle n'a été effectuée.

Comme explicitement approuvé, le chinois V2.7 (122 pages) constitue la référence commune aux trois langues. L'anglais V2.3 (117 pages) fournit des preuves de comparaison et des chiffres originaux correspondants. Le contenu absent ou différent dans cette ancienne édition est entièrement traduit du chinois, y compris le portage des pilotes, l'ajustement du signal/SSC, l'échange de voies GVI et la configuration des médias. Le chinois utilise des chiffres chinois ; L'anglais et le russe utilisent des originaux anglais appariés, avec des pages sources dans les légendes. Les transcriptions de captures d'écran modifiables suivent les preuves chinoises les plus récentes.

> Incohérences de sécurité et de source : les écritures de registre, chmod 0666 et setenforce 0 sont des exemples de débogage de source, pas des recommandations de production. Les noms de nœuds incohérents, les descriptions des chemins de signal et les étendues de la plate-forme sont conservés et enregistrés plutôt que devinés. La numérotation originale commence au chapitre 2 car le chapitre de contenu est omis.

[Notes éditoriales](/docs/rockchip-rk628-porting/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/)

<!-- source: CN V2.7 p10; unit 0 -->

## 2. Préface {#2-preface}

<!-- source: CN V2.7 p10; unit 1 -->

Le RK628 dispose d'un chemin d'affichage et d'un chemin HDMI IN. Dans la version SDK, Display est basé sur DRM et HDMI IN sur V4L2. Différents frameworks ou versions de noyau nécessitent différents pilotes adaptés, et la version SDK s'applique uniquement aux plateformes Rockchip. Le pilote For-All a été introduit pour prendre en charge d'autres plates-formes et simplifier le portage. Il prend actuellement en charge RK628D et RK628F/H. Pour la gestion des versions de correctifs de pilotes, consultez les instructions relatives à la version du pilote RK628 du package de correctifs SDK.

<!-- source: CN V2.7 p10; unit 2 -->

Le pilote For-All possède également des chemins Display et HDMI IN. Le pilote Display est sous les sorties drivers/misc/rk628/, supportant l'entrée RGB / BT1120 / HDMI et RGB / BT1120 / LVDS / GVI / DSI / HDMI. Le pilote HDMI IN est sous les entrées drivers/media/i2c/rk628/, supportant l'entrée HDMI et la sortie CSI / BT1120. Ci-dessous, Misc et Media se réfèrent à ces deux pilotes indépendants ; chacun peut être compilé et exécuté séparément.

<!-- source: CN V2.7 p10; unit 3 -->

### 2.1 Diagramme de bloc RK628 {#21-rk628-block-diagram}

<!-- source: CN V2.7 p10; unit 4 -->

![Figure technique originale — EN V2.3, p9](/docs/rockchip-rk628-porting/assets/en-p9-X182.webp)

*Figure technique originale : EN V2.3, p9.*

<!-- source: CN V2.7 p11; unit 5 -->

### 2.2 Conception matérielle typique de RK628 {#22-typical-rk628-hardware-design}

<!-- source: CN V2.7 p11; unit 6 -->

![Figure technique originale — EN V2.3, p9](/assets/localized/figures/en/ad5c21dd5283554c4f93.webp)

*Figure technique originale : EN V2.3, p9.*

<!-- source: CN V2.7 p11; unit 7 -->

### 2.3 Spécifications principales de RK628 {#23-rk628-main-specifications}

<!-- source: CN V2.7 p11; unit 8 -->

#### 2.3.1 Spécifications principales de RK628D {#231-rk628d-main-specifications}

<!-- source: CN V2.7 p11; unit 9 -->

| Interface d'entrée vidéo | Résolution typique | Format typique |
| --- | --- | --- |
| Entrée HDMI | 4K@30 | YUV420(4K@60) / YUV422 / YUV444 / RGB888 |
| BT1120 IN | 1080P@60 | YUV422 8bit |
| Entrée RVB | 1080P@60 | RGB888 |
| Interface de sortie vidéo | Résolution typique | Format typique |
| GVI SORTI | 4K@60 | RGB888 |
| MIPI CSI | 4K@30 | YUV422 8bit |
| MIPI-DSI | 1080P@60 / 2.5K@60 | RGB888 |
| POUVOIRS | 720P@60 / 1080P@60 | RGB888 |
| BT1120 OUT | 1080P@60 | YUV422 8bit |
| SORTIE RVB | 1080P@60 | RGB888 |
| SORTIE HDMI | 1080P@60 | RGB888/YUV444 8bit |

<!-- source: CN V2.7 p12; unit 11 -->

#### 2.3.2 Spécifications principales de RK628F {#232-rk628f-main-specifications}

<!-- source: CN V2.7 p12; unit 12 -->

| Interface d'entrée vidéo | Résolution typique | Format typique |
| --- | --- | --- |
| Entrée HDMI | 4K@60 | RGB888 / YUV422 8bit / YUV422 10bit / YUV420 8bit (> 4k@30Hz) / YUV420 10bit (> 4k@30Hz) |
| BT1120 IN | 1080P@60 | YUV422 8bit |
| Entrée RVB | 1080P@60 | RGB888 |
| Interface de sortie vidéo | Résolution typique | Format typique |
| GVI SORTI | 4K@60 | RGB888 |
| MIPI CSI | Double MIPI, 4K à 60 | YUV422 8bit |
| MIPI-DSI | 1080P@60 / 2.5K@60 | RGB888 |
| POUVOIRS | 720P@60 / 1080P@60 | RGB888 |
| BT1120 OUT | 1080P@60 | YUV422 8bit |
| SORTIE RVB | 1080P@60 | RGB888 |
| SORTIE HDMI | 1080P@60 | RGB888 / YUV444 8bit |

<!-- source: CN V2.7 p12; unit 13 -->

#### 2.3.3 Spécifications principales de RK628H {#233-rk628h-main-specifications}

<!-- source: CN V2.7 p12; unit 14 -->

Par rapport à RK628F, RK628H n'a pas d'interface GVI.

<!-- source: CN V2.7 p13; unit 15 -->

| Interface d'entrée vidéo | Résolution typique | Format typique |
| --- | --- | --- |
| Entrée HDMI | 4K@60 | RGB888 / YUV422 8bit / YUV422 10bit / YUV420 8bit (> 4k@30Hz) / YUV420 10bit (> 4k@30Hz) |
| BT1120 IN | 1080P@60 | YUV422 8bit |
| Entrée RVB | 1080P@60 | RGB888 |
| Interface de sortie vidéo | Résolution typique | Format typique |
| MIPI CSI | Double MIPI, 4K à 60 | YUV422 8bit |
| MIPI-DSI | 1080P@60 / 2.5K@60 | RGB888 |
| POUVOIRS | 720P@60 / 1080P@60 | RGB888 |
| BT1120 OUT | 1080P@60 | YUV422 8bit |
| SORTIE RVB | 1080P@60 | RGB888 |
| SORTIE HDMI | 1080P@60 | RGB888 / YUV444 8bit |

<!-- source: CN V2.7 p14; unit 16 -->

### 2.4 Améliorations et optimisations en RK628F/H par rapport à RK628D {#24-improvements-and-optimizations-in-rk628fh-compared-with-rk628d}

<!-- source: CN V2.7 p14; unit 17 -->

| Bloc fonctionnel | RK628D | RK628F/H |
| --- | --- | --- |
| HDMIRX | Jusqu'à 4K@60 YUV420; TMDS CLK 297M | Jusqu'à 4K@60 RGB/YUV444; TMDS CLK 594M |
| HDMIRX | Les fréquences prises en charge sont limitées ; une résolution spécifique doit être évaluée et peut ne pas être prise en charge | Prend en charge n'importe quelle fréquence de 27 M à 594 M pour diverses résolutions d'entrée |
| HDMIRX | MODE DVI non pris en charge | MODE DVI pris en charge |
| HDMIRX | Impossible d'identifier les formats vidéo d'entrée yuv422/yuv420 | Le contrôleur identifie le format vidéo d'entrée |
| HDMIRX | RK628D rxphy ne peut pas verrouiller lorsque l'amplitude de la voie de la source clk est faible | Ce problème est absent |
| HDMIRX | HDMI RX a des problèmes de détection d'erreurs de bits | Ce problème est absent |
| MIPI CSI | Un seul canal, 4 voies | Double canal, 8 voies |
| MIPI CSI | Maximum 4k@30 yuv422 8bit | Maximum 4k@60 yuv422 8bit |
| GVI | Certains modèles de panneaux ne s'allument pas ou ne s'affichent pas correctement | La source ne signale aucune anomalie dans les tests de plusieurs modèles de panneaux disponibles sur le marché; voir Configuration du module de sortie → Sortie GVI → Liste de modèles testés RK628F GVI |
| GVI | Horloge source commune requise | Horloge source commune non requise |
| audio | Pas de micro audio ; lors de l'utilisation d'un codec, l'hôte doit fournir mlkk | Peut fournir du mlk |
| audio | La connexion à chaud HDMI peut provoquer un débordement FIFO I2S et une commutation de canal incorrecte | Corrige l'ordre incohérent des canaux après un débordement FIFO |
| csc | Certaines combinaisons d'entrée/sortie nécessitent une conversion de l'espace colorimétrique ou un suréchantillonnage/sous-échantillonnage du format d'image ; des écarts mineurs de couleur et de détail peuvent survenir | Ce problème est absent |
| émission HDMI | Horloge source commune requise | rgb2hdmi nécessite une source d'horloge commune ; hdmi2hdmi ne le fait pas |
| Plusieurs affichages | Sortie simultanée RVB/BT1120 et HDMI Tx à la même résolution. | Sortie simultanée RVB/BT1120, HDMI Tx et GVI/DSI/CSI/LVDS à la même résolution. |
| MCU | Pas de MCU intégré | Microcontrôleur intégré |

<!-- source: CN V2.7 p15; unit 18 -->

## 3. Instructions de portage du pilote {#3-driver-porting-instructions}

<!-- source: CN V2.7 p15; unit 19 -->

Le pilote For-All a des chemins Display et HDMI IN. Le pilote Display U-Boot est sous drivers/video/drm/rk628/ et le pilote noyau sous drivers/misc/rk628/. Il prend en charge RGB / BT1120 / HDMI entrée et RGB / BT1120 / LVDS / GVI / DSI / HDMI sortie. Le pilote HDMI IN est sous drivers/media/i2c/rk628/, prenant en charge l'entrée HDMI et la sortie CSI / DSI / BT1120 sortie.

<!-- source: CN V2.7 p15; unit 20 -->

Portez les pilotes suivants séparément si nécessaire :

<!-- source: CN V2.7 p15; unit 21 -->

### 3.1 Chemin d'affichage {#31-display-path}

<!-- source: CN V2.7 p15; unit 22 -->

#### 3.1.1 U-Boot (pilotes/vidéo/drm/rk628) {#311-u-boot-driversvideodrmrk628}

<!-- source: CN V2.7 p15; unit 23 -->

Sur les plateformes Rockchip U-Boot, des pilotes ont été développés pour les chemins d'affichage RK628F/H suivants pour prendre en charge un logo de démarrage rapide U-Boot.

<!-- source: CN V2.7 p15; unit 24 -->

| IC | Afficher l'itinéraire | Assistance |
| --- | --- | --- |
| RK628F/H | HDMI2(Dual)DSI | Pris en charge |
| RK628F/H | HDMI2(Dual)LVDS | Pris en charge |
| RK628F | HDMI2GVI | Pris en charge |
| RK628F/H | HDMI2BT1120/RGB | Pris en charge |
| RK628F/H | BT1120/RGB2(Dual)DSI | Pris en charge |
| RK628F/H | BT1120/RGB2(Dual)LVDS | Pris en charge |
| RK628F | BT1120/RGB2GVI | Pris en charge |

<!-- source: CN V2.7 p15; unit 25 -->

Note : le pilote U-Boot boot-logo ne prend pas en charge RK628D car son HDMIRX ne peut fonctionner à des fréquences arbitraires.

<!-- source: CN V2.7 p15; unit 26 -->

Lorsque vous ajoutez le pilote Misc RK628 pour la première fois, ou lorsqu'il n'existe pas de pilote RK628 sous drivers/video/drm, copiez directement la source du pilote Misc U-Boot RK628 dans les pilotes/vidéo/drm et modifiez les fichiers sources suivants:

<!-- source: CN V2.7 p15; unit 27 -->

```text
drivers/video/drm/rockchip_display.c
drivers/video/drm/Kconfig
drivers/video/drm/Makefile

configs/rk3568_defconfig //以rk3568平台为例
```

<!-- source: CN V2.7 p15; unit 28 -->

Reportez-vous au patch suivant :

<!-- source: CN V2.7 p15; unit 29 -->

```text
diff --git a/drivers/video/drm/rockchip_display.c b/drivers/video/drm/rockchip_display.c

index a1cb40a000e..041b8bdd84f 100644
--- a/drivers/video/drm/rockchip_display.c
+++ b/drivers/video/drm/rockchip_display.c
@@ -918,6 +918,23 @@ static int display_enable(struct display_state *state)
      if (state->enabled_at_spl == false)
           rockchip_connector_enable(state);

+#ifdef CONFIG_DRM_ROCKCHIP_RK628

+     /*
+     * trigger .probe helper of U_BOOT_DRIVER(rk628) in ./rk628/rk628.c
+     */
+     struct udevice * dev;
+     int phandle, ret;
+
+     phandle = ofnode_read_u32_default(state->node, "bridge", -1);
+     if (phandle < 0)
+          printf("%s failed to find bridge phandle\n",
ofnode_get_name(state->node));
+
+     ret = uclass_get_device_by_phandle_id(UCLASS_I2C_GENERIC, phandle, &dev);

+     if (ret && ret != -ENOENT)
+          printf("%s:%d failed to get rk628 device ret:%d\n", __func__,
__LINE__, ret);
+
+#endif
+
      if (crtc_state->soft_te)
           crtc_funcs->apply_soft_te(state);
diff --git a/drivers/video/drm/Kconfig b/drivers/video/drm/Kconfig
index ddc65818cba..c5073b9926b 100644
--- a/drivers/video/drm/Kconfig

+++ b/drivers/video/drm/Kconfig
@@ -191,6 +191,13 @@ config DRM_ROCKCHIP_RK618
       Choose this option to enable support for Rockchip RK618 display
       bridge chips driver. say Y to enable its driver.

+config DRM_ROCKCHIP_RK628
+     bool "Rockchip RK628 display bridge driver"
+     depends on DRM_ROCKCHIP
+     help
+      Choose this option to enable support for Rockchip RK628 display
+      bridge chips driver. say Y to enable its driver.
+
diff --git a/drivers/video/drm/Makefile b/drivers/video/drm/Makefile
index ea4219d9cf6..f11a8ff4885 100644

--- a/drivers/video/drm/Makefile
+++ b/drivers/video/drm/Makefile
@@ -36,6 +36,7 @@ obj-$(CONFIG_DRM_ROCKCHIP_RGB) += rockchip_rgb.o
 obj-$(CONFIG_DRM_ROCKCHIP_PANEL) += rockchip_panel.o
 obj-$(CONFIG_DRM_ROHM_BU18XL82) += rohm-bu18tl82.o rohm-bu18rl82.o
 obj-$(CONFIG_DRM_ROCKCHIP_RK618) += rk618.o rk618_lvds.o rk618_dsi.o
+obj-$(CONFIG_DRM_ROCKCHIP_RK628) += rk628/
 obj-$(CONFIG_DRM_ROCKCHIP_RK1000) += rk1000.o rk1000_tve.o
 obj-$(CONFIG_DRM_ROCKCHIP_SAMSUNG_MIPI_DCPHY) += samsung_mipi_dcphy.o
 obj-$(CONFIG_DRM_SII902X) += sii902x.o
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index acd1fb18169..94f1050eb4f 100644
--- a/configs/rk3568_defconfig

+++ b/configs/rk3568_defconfig
@@ -224,3 +224,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_DRM_ROCKCHIP_RK628=y
```

<!-- source: CN V2.7 p16; unit 30 -->

<!-- source: CN V2.7 p16; unit 31 -->

<!-- source: CN V2.7 p16; unit 32 -->

<!-- source: CN V2.7 p17; unit 33 -->

<!-- source: CN V2.7 p17; unit 34 -->

Enfin, pour activer le logo de démarrage U-Boot, ajoutez la configuration DTS suivante :

<!-- source: CN V2.7 p17; unit 35 -->

Pour l'entrée RVB :

<!-- source: CN V2.7 p17; unit 36 -->

```text
 &route_rgb {
      status = "okay";

+
+     bridge = <&i2c2_rk628>;
 };
```

<!-- source: CN V2.7 p17; unit 37 -->

Pour l'entrée HDMI :

<!-- source: CN V2.7 p17; unit 38 -->

```text
&route_hdmi {
      status = "okay";
+

+     bridge = <&i2c2_rk628>;
      force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
      force-output;
      force_timing{
```

<!-- source: CN V2.7 p17; unit 39 -->

Pour éviter le scintillement lors de la transition du logo U-Boot au logo du noyau, assurez-vous que le noyau contient le correctif avec les informations de validation suivantes :

<!-- source: CN V2.7 p17; unit 40 -->

```text
misc: rk628: add support uboot logo

Type: Function

Redmine ID: #496880 #491750
Associated modifications: NULL
Test: NULL

Change-Id: I311e2c9682f835b377ea9082e1d3a88688167172
Signed-off-by: Guochun Huang <hero.huang@rock-chips.com>
```

<!-- source: CN V2.7 p17; unit 41 -->

#### 3.1.2 Noyau (drivers/misc/rk628) {#312-kernel-driversmiscrk628}

<!-- source: CN V2.7 p17; unit 42 -->

Sur une plateforme de noyau Rockchip, lors de l'ajout de RK628 Misc pour la première fois ou lorsque drivers/misc n'a pas de pilote RK628, copiez directement la source du noyau Misc RK628 dans drivers/misc. Modifier drivers/misc/Kconfig, drivers/misc/Makefile et arch/arm64/configs/rockchip_defconfig pour ajouter la compilation RK628. Se référer à ce patch:

<!-- source: CN V2.7 p18; unit 43 -->

```text
diff --git a/drivers/misc/Kconfig b/drivers/misc/Kconfig
index 276c7c4fef15..8481b9613bc9 100644
--- a/drivers/misc/Kconfig

+++ b/drivers/misc/Kconfig
@@ -5,6 +5,8 @@

 menu "Misc devices"

+source "drivers/misc/rk628/Kconfig"
+
 config RK803
      tristate "RK803"
      default n
diff --git a/drivers/misc/Makefile b/drivers/misc/Makefile
index b296e760fd47..14642c54a2bc 100644

--- a/drivers/misc/Makefile
+++ b/drivers/misc/Makefile
@@ -3,6 +3,7 @@
 # Makefile for misc devices that really don't fit anywhere else.
 #

+obj-y                 += rk628/
 obj-$(CONFIG_RK803)   += rk803.o
 obj-y                 += rockchip/
 obj-$(CONFIG_LT7911D_FB_NOTIFIER) += lt7911d-fb-notifier.o
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index 28340b4bdfae..dbb7d9e55b62 100644

--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -294,6 +294,8 @@ CONFIG_BLK_DEV_LOOP_MIN_COUNT=16
 CONFIG_BLK_DEV_RAM=y
 CONFIG_BLK_DEV_RAM_SIZE=8192
 CONFIG_BLK_DEV_NVME=y
+CONFIG_RK628_MISC=y
+CONFIG_RK628_MISC_HDMITX=y
 CONFIG_LT7911D_FB_NOTIFIER=y
 CONFIG_SRAM=y
 CONFIG_UID_SYS_STATS=y
@@ -557,7 +559,6 @@ CONFIG_ROCKCHIP_THERMAL=y

 CONFIG_WATCHDOG=y
 CONFIG_DW_WATCHDOG=y
 CONFIG_MFD_RK618=y
-CONFIG_MFD_RK628=y
 CONFIG_MFD_RK630_I2C=y
 CONFIG_MFD_RK806_I2C=y
 CONFIG_MFD_RK806_SPI=y
@@ -640,7 +641,6 @@ CONFIG_ROCKCHIP_LVDS=y
 CONFIG_ROCKCHIP_RGB=y
 CONFIG_ROCKCHIP_DW_HDCP2=y
 CONFIG_DRM_ROCKCHIP_RK618=y
-CONFIG_DRM_ROCKCHIP_RK628=y
CONFIG_DRM_PANEL_SIMPLE=y
CONFIG_DRM_PANEL_MAXIM_MAX96752F=y
CONFIG_DRM_PANEL_MAXIM_MAX96772=y
```

<!-- source: CN V2.7 p18; unit 44 -->

<!-- source: CN V2.7 p18; unit 45 -->

<!-- source: CN V2.7 p19; unit 46 -->

<!-- source: CN V2.7 p19; unit 47 -->

Important : CONFIG_MFD_RK628 et CONFIG_DRM_ROCKCHIP_RK628 sélectionnez les anciens pilotes RK628 et doivent être retirés de rockchip_defconfig.

<!-- source: CN V2.7 p19; unit 48 -->

Les pilotes divers sont compilés par défaut ; DTS sélectionne le pilote qui s'exécute.

<!-- source: CN V2.7 p19; unit 49 -->

### 3.2 Chemin d'entrée HDMI (pilotes/média/i2c/rk628) {#32-hdmi-in-path-driversmediai2crk628}

<!-- source: CN V2.7 p19; unit 50 -->

Pour les noyaux avant le 5.10, utilisez le paquet de patch rk628_for-all. Pour le noyau 5.10, utilisez kernel_5.10_rk628_media_patch. Copiez le pilote Media RK628 dans les pilotes/media/i2c/rk628/ et modifiez les pilotes/media/i2c/Kconfig, les pilotes/media/i2c/Makefile et arch/arm64/configs/rockchip_defconfig pour compiler RK628. Voir le patch ci-dessous:

<!-- source: CN V2.7 p19; unit 51 -->

```text
diff --git a/drivers/media/i2c/Kconfig b/drivers/media/i2c/Kconfig
index f3273756c612..609bb5e3db07 100644
--- a/drivers/media/i2c/Kconfig

+++ b/drivers/media/i2c/Kconfig
@@ -414,6 +414,8 @@ config VIDEO_OTP_EEPROM
      help
       This driver supports OTP load from eeprom.

+source "drivers/media/i2c/rk628/Kconfig"
+
 config VIDEO_SAA7110
      tristate "Philips SAA7110 video decoder"
      depends on VIDEO_V4L2 && I2C
diff --git a/drivers/media/i2c/Makefile b/drivers/media/i2c/Makefile
index 26edd6f7590e..d6f4128b19a5 100644

--- a/drivers/media/i2c/Makefile
+++ b/drivers/media/i2c/Makefile
@@ -141,6 +141,7 @@ obj-$(CONFIG_VIDEO_ML86V7667) += ml86v7667.o
 obj-$(CONFIG_VIDEO_OV2659) += ov2659.o
 obj-$(CONFIG_VIDEO_TC358743) += tc358743.o
 obj-$(CONFIG_VIDEO_TC35874X) += tc35874x.o
+obj-$(CONFIG_VIDEO_RK628) += rk628/
 obj-$(CONFIG_VIDEO_AR0230) += ar0230.o
 obj-$(CONFIG_VIDEO_GC02M2) += gc02m2.o
 obj-$(CONFIG_VIDEO_GC08A3) += gc08a3.o
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index 95ad81b12a69..c66f67ecd0c2 100644

--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -567,6 +567,8 @@ CONFIG_VIDEO_ROCKCHIP_ISPP=y
 CONFIG_VIDEO_ROCKCHIP_HDMIRX=y
 CONFIG_VIDEO_LT6911UXC=y
 CONFIG_VIDEO_LT7911D=y
+CONFIG_VIDEO_RK628_CSI=y
+CONFIG_VIDEO_RK628_BT1120=y
 CONFIG_VIDEO_TC35874X=y
 CONFIG_VIDEO_GC0312=y
 CONFIG_VIDEO_GC2145=y
```

<!-- source: CN V2.7 p19; unit 52 -->

<!-- source: CN V2.7 p20; unit 53 -->

<!-- source: CN V2.7 p20; unit 54 -->

Les pilotes multimédias sont compilés par défaut ; DTS sélectionne le pilote qui s'exécute.

<!-- source: CN V2.7 p20; unit 55 -->

## 4. Communication I2C entre la SoC et RK628 {#4-i2c-communication-between-the-soc-and-rk628}

<!-- source: CN V2.7 p20; unit 56 -->

Le SoC communique avec RK628 sur I2C. L'adresse typique de la RK628 7 bits est 0x50. Lorsque plusieurs périphériques RK628 partagent un bus I2C, changez leurs adresses I2C en utilisant les GPIO RK628 comme suit:

<!-- source: CN V2.7 p20; unit 57 -->

![Figure technique originale — EN V2.3, p13](/docs/rockchip-rk628-porting/assets/en-p13-X201.webp)

*Figure technique originale : EN V2.3, p13.*

Texte dans la figure : l'adresse I2C comporte 7 bits. Les quatre supérieurs identifient l'appareil et sont définis sur 4'b1010 ; les trois inférieurs sont l'adresse de l'appareil. Les GPIO peuvent programmer l'adresse esclave pour différents scénarios. L'adresse typique est 7'b1010000.

| Bit d'adresse | Nom du tampon | Paramètre GPIO |
| --- | --- | --- |
| cfg_slvadr[2] | IO_GPIO0a1 | GPIO0A_OE[1]=1’b1 |
| cfg_slvadr[1] | IO_GPIO0a0 | GPIO0A_OE[0]=1’b1 |
| cfg_slvadr[0] | IO_GPIO3b3 | GPIO3B_OE[2]=1’b1 |

<!-- source: CN V2.7 p20; unit 58 -->

Par exemple, les adresses esclaves 0x50 et 0x51 :

<!-- source: CN V2.7 p20; unit 59 -->

![Figure technique originale — EN V2.3, p13](/docs/rockchip-rk628-porting/assets/en-p13-X202.webp)

*Figure technique originale : EN V2.3, p13.*

<!-- source: CN V2.7 p20; unit 60 -->

![Figure technique originale — EN V2.3, p13](/docs/rockchip-rk628-porting/assets/en-p13-X203.webp)

*Figure technique originale : EN V2.3, p13.*

| SÉLECTION I2C | ADDRESS I2C |
| --- | --- |
| 0 | 7'b1010000 (0x50) |
| 1 | 7'b1010001 (0x51) |

<!-- source: CN V2.7 p20; unit 61 -->

Gardez faible GPIO0a0 et GPIO0a1. Avec haute GPIO3b3, l'adresse de l'esclave est 0x51 (7'b1010001); avec basse GPIO3b3, il est 0x50 (7'b1010000).

<!-- source: CN V2.7 p21; unit 62 -->

## 5. Autres {#5-misc}

<!-- source: CN V2.7 p21; unit 63 -->

### 5.1 Introduction au pilote MISC {#51-misc-driver-introduction}

<!-- source: CN V2.7 p21; unit 64 -->

Le pilote Misc RK628 met en œuvre le chemin d'affichage RK628 pour la conversion de protocole d'affichage. Les entrées sont RGB, BT1120 ou HDMI; les sorties sont LVDS, GVI, DSI, RGB, BT1120 ou HDMI.

<!-- source: CN V2.7 p21; unit 65 -->

#### 5.1.1 Portage du pilote {#511-driver-porting}

<!-- source: CN V2.7 p21; unit 66 -->

Voir Instructions de portage du pilote → Chemin d'affichage.

<!-- source: CN V2.7 p21; unit 67 -->

#### 5.1.2 Structure du répertoire du pilote U-Boot {#512-u-boot-driver-directory-structure}

<!-- source: CN V2.7 p21; unit 68 -->

```text
drivers/video/drm/rk628/
├── Makefile

├── panel.c
├── panel.h
├── rk628.c
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_dsi.c
├── rk628_dsi.h
├── rk628_gvi.c
├── rk628_gvi.h
├── rk628.h

├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_hdmitx.h
├── rk628_lvds.c
├── rk628_lvds.h
├── rk628_post_process.c
├── rk628_post_process.h
├── rk628_rgb.c
└── rk628_rgb.h
```

<!-- source: CN V2.7 p21; unit 69 -->

#### 5.1.3 Structure du répertoire des pilotes du noyau {#513-kernel-driver-directory-structure}

<!-- source: CN V2.7 p21; unit 70 -->

```text
drivers/misc/rk628/
├── Kconfig
├── Makefile

├── panel.c
├── panel.h
├── rk628.c
├── rk628_combrxphy.c
├── rk628_combrxphy.h
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_config.c

├── rk628_config.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_csi.c
├── rk628_csi.h
├── rk628_dsi.c
├── rk628_dsi.h
├── rk628_efuse.c
├── rk628_efuse.h
├── rk628_gpio.h
├── rk628_grf.h
├── rk628_gvi.c

├── rk628_gvi.h
├── rk628.h
├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_hdmitx.c
├── rk628_hdmitx.h
├── rk628_lvds.c
├── rk628_lvds.h
├── rk628_pinctrl.c
├── rk628_pinctrl.h
├── rk628_post_process.c
├── rk628_post_process.h
├── rk628_rgb.c

├── rk628_rgb.h
```

<!-- source: CN V2.7 p22; unit 71 -->

<!-- source: CN V2.7 p22; unit 72 -->

#### 5.1.4 Présentation de la configuration DTS {#514-dts-configuration-overview}

<!-- source: CN V2.7 p22; unit 73 -->

Exemple : RVB → DSI.

<!-- source: CN V2.7 p22; unit 74 -->

```text
&i2c2 {
   clock-frequency = <400000>;

   status = "okay";

   i2c2_rk628: rk628@50 {
      compatible = "rockchip,rk628";
      reg = <0x50>;
      interrupt-parent = <&gpio0>;
      interrupts = <20 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio2 RK_PA2 GPIO_ACTIVE_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_reset>;
      status = "okay";
   };

};

&pinctrl {
   rk628 {
      rk628_reset: rk628-reset {
         rockchip,pins = <2 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
      };

   };
};

&i2c2_rk628 {
   /* soc_24M optional */
   pinctrl-names = "default";
   pinctrl-0 = <&rk628_reset &refclk_pins>;
   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clocks = <&pmucru CLK_WIFI>;
   clock-names = "soc_24M";


   panel-backlight = <&backlight>;
   panel-power-supply = <&vcc3v3_lcd0_n>;
   panel-enable-gpios = <&gpio2 RK_PC6 GPIO_ACTIVE_HIGH>;

   panel-reset-delay-ms = <10>;
   panel-enable-delay-ms = <10>;
   panel-prepare-delay-ms = <60>;
   panel-unprepare-delay-ms = <10>;
   panel-disable-delay-ms = <60>;
   panel-init-delay-ms = <60>;

   rk628-rgb-in;
   rk628-dsi-out {

      dsi,eotp;
      dsi,video-mode;
      dsi,format = "rgb888";
      dsi,lanes = <4>;
      status = "okay";

      rk628-panel {
         panel-init-sequence = [
            05 78 01 11
            05 78 01 29
         ];


         panel-exit-sequence = [
            05 00 01 28
            05 00 01 10
         ];
      };
   };

   display-timings {
      src-timing {
         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;

         hsync-len = <44>;
         hback-porch = <148>;
         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;
         hsync-active = <1>;

         vsync-active = <1>;
         de-active = <0>;
         pixelclk-active = <0>;
      };

      dst-timing {
         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;
         hsync-len = <44>;
         hback-porch = <148>;

         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;
         hsync-active = <1>;
         vsync-active = <1>;
         de-active = <0>;
         pixelclk-active = <0>;
      };
   };
};
```

<!-- source: CN V2.7 p23; unit 75 -->

<!-- source: CN V2.7 p24; unit 76 -->

<!-- source: CN V2.7 p24; unit 77 -->

### 5.2 Configuration du pilote principal {#52-core-driver-configuration}

<!-- source: CN V2.7 p24; unit 78 -->

#### 5.2.1 Configuration du nœud RK628 {#521-rk628-node-configuration}

<!-- source: CN V2.7 p24; unit 79 -->

Le SoC communique avec RK628 sur I2C. En prenant RK3568 comme exemple, ajoutez un noeud RK628 (i2c2_rk628: rk628@50) sous le nœud DTS I2C i2c2:

<!-- source: CN V2.7 p24; unit 80 -->

```text
&i2c2 {
   clock-frequency = <400000>;

   status = "okay";

   i2c2_rk628: rk628@50 {
      compatible = "rockchip,rk628";
      reg = <0x50>;
      enable-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio2 RK_PA2 GPIO_ACTIVE_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_reset>;
      status = "okay";
   };
};


&pinctrl {
   rk628 {
      rk628_reset: rk628-reset {
         rockchip,pins = <2 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
      };
   };
};
```

<!-- source: CN V2.7 p25; unit 81 -->

<!-- source: CN V2.7 p25; unit 82 -->

Propriétés du noeud RK628 :

<!-- source: CN V2.7 p25; unit 83 -->

| Propriété | Descriptif | Valeur des options |
| --- | --- | --- |
| compatible | compatible | Set RK628 Misc compatible avec "rockchip,rk628" |
| reg | Adresse d'esclave RK628 I2C | 0x50/0x51, selon le matériel |
| activer-gpios | RK628 active la référence GPIO | Configurer en fonction du matériel |
| réinitialiser-gpios | RK628 réinitialiser la référence GPIO | Configurer en fonction du matériel |
| noms pinctrl | Régler la broche de réinitialisation RK628 mux sur GPIO | Configurer en fonction du matériel |
| pinctrl-0 | Régler la broche de réinitialisation RK628 mux sur GPIO | Configurer en fonction du matériel |

<!-- source: CN V2.7 p25; unit 84 -->

#### 5.2.2 24 MHz horloge de travail {#522-24-mhz-working-clock}

<!-- source: CN V2.7 p25; unit 85 -->

L'horloge de travail RK628 24 MHz peut provenir d'un cristal externe 24M ou d'une broche de type SOC 24 MHz CLK. Lorsqu'on utilise un cristal externe, la configuration suivante peut être omise.

<!-- source: CN V2.7 p25; unit 86 -->

Notez que RK628D HDMI / GVI OUT chemins et le chemin RGB RK628F/H → HDMI chemin nécessitent la sortie de la SoC 24 MHz CLK comme l'horloge de travail RK628 afin que les horloges partagent une source. Un cristal externe 24M peut causer des problèmes d'affichage dans ces cas. RK628F/H améliore la manipulation d'horloges de source commune: le TMDS CLK détecté par HDMI RX est utilisé comme référence CRU PLL. Ainsi, les chemins HDMI IN ne nécessitent pas la SoC 24 MHz CLK comme référence.

<!-- source: CN V2.7 p25; unit 87 -->

Pour RK3568 (d'autres plateformes Rockchip sont couvertes par RK628 24M horloge cristal d'un autre SoC), plusieurs broches peuvent produire 24 MHz, y compris REF_CLKOUT (clk_wifi / gpio0_a0), CAM_CLKOUT1 (clk_cam1_out / gpio4_b0) et ETH_REFCLK_25M_M0 (clk_mac1_out / gpio3_b0). La première est utilisée ci-dessous.

<!-- source: CN V2.7 p25; unit 88 -->

1\. Référencer cette configuration dans le nœud DTS RK628:

<!-- source: CN V2.7 p25; unit 89 -->

```text
&i2c2_rk628 {
   /* soc_24M optional */
   pinctrl-names = "default";

   pinctrl-0 = <&rk628_reset &refclk_pins>;
   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clocks = <&pmucru CLK_WIFI>;
   clock-names = "soc_24M";
   ......
};
```

<!-- source: CN V2.7 p26; unit 90 -->

2\. La configuration suivante est déjà fournie dans rk3568-pinctrl.dtsi:

<!-- source: CN V2.7 p26; unit 91 -->

```text
&pinctrl {
   ......
   refclk {

      /omit-if-no-ref/
      refclk_pins: refclk-pins {
         rockchip,pins =
           /* refclk_ou */
           <0 RK_PA0 1 &pcfg_pull_none>;
      };
   };
   ......
};
```

<!-- source: CN V2.7 p26; unit 92 -->

24 MHz Propriétés CLK :

<!-- source: CN V2.7 p26; unit 93 -->

| Propriété | Descriptif | Valeur des options |
| --- | --- | --- |
| noms pinctrl | Définir le multiplexeur de broches de référence | Configurez selon le matériel. Cela remplace les propriétés RK628 ci-dessus, donc inclure également la référence rk628_reset |
| pinctrl-0 | Définir le multiplexeur de broches de référence | Configurez selon le matériel. Cela remplace les propriétés RK628 ci-dessus, donc inclure également la référence rk628_reset |
| horloges-assignées | Référence de l'horloge attribuée à RK628 | Configurer en fonction du matériel |
| taux d'horloge attribués | Taux d'horloge attribué à RK628 (Hz) | <24000000> |
| horloges | Liste des poignées d'horloge référencées | Configurer en fonction du matériel |
| noms d'horloge | Nom attribué à l'horloge | "soc_24M" |

<!-- source: CN V2.7 p26; unit 94 -->

#### 5.2.3 Sélection des modules d'entrée et de sortie {#523-selecting-input-and-output-modules}

<!-- source: CN V2.7 p26; unit 95 -->

Dans le nœud DTS RK628, configurer les propriétés de module d'entrée/sortie (boolean) ou de noeuds. Configurer les paramètres fonctionnels correspondants dans chaque nœud module:

<!-- source: CN V2.7 p26; unit 96 -->

```text
&i2c2_rk628 {
   ......

   rk628-rgb-in;
   rk628-dsi-out {
      ......
   };
   ......
};
```

<!-- source: CN V2.7 p26; unit 97 -->

Pour RGB → DSI, définissez la propriété "rk628-rgb-in;" pour sélectionner l'entrée RGB et le nœud "rk628-dsi-out" pour sélectionner la sortie DSI. Les modules d'entrée divers actuels sont RGB IN, BT1120 IN et HDMI IN; les modules de sortie sont LVDS, GVI, DSI et HDMI. Voir Configuration des modules d'entrée et configuration des modules de sortie pour plus de détails.

<!-- source: CN V2.7 p27; unit 98 -->

#### 5.2.4 Configuration du panneau {#524-panel-configuration}

<!-- source: CN V2.7 p27; unit 99 -->

Dans le nœud DTS RK628, configurer le rétroéclairage, l'alimentation, la réinitialisation de la broche, le timing de l'alimentation et le timing de l'affichage selon les spécifications du panneau. Cette configuration n'est pas requise pour un chemin HDMITX:

<!-- source: CN V2.7 p27; unit 100 -->

```text
&i2c2_rk628 {
   ......

   panel-backlight = <&backlight>;
   panel-power-supply = <&vcc3v3_lcd0_n>;
   panel-enable-gpios = <&gpio2 RK_PC6 GPIO_ACTIVE_HIGH>;

   panel-reset-delay-ms = <10>;
   panel-enable-delay-ms = <10>;
   panel-prepare-delay-ms = <60>;
   panel-unprepare-delay-ms = <10>;
   panel-disable-delay-ms = <60>;
   panel-init-delay-ms = <60>;
   ......
   display-timings {
      src-timing {

         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;
         hsync-len = <44>;
         hback-porch = <148>;
         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;
         hsync-active = <1>;
         vsync-active = <1>;
         de-active = <0>;

         pixelclk-active = <0>;
      };

      dst-timing {
         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;
         hsync-len = <44>;
         hback-porch = <148>;
         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;

         hsync-active = <1>;
         vsync-active = <1>;
         de-active = <0>;
         pixelclk-active = <0>;
      };
   };
   ......
};
```

<!-- source: CN V2.7 p28; unit 101 -->

Propriétés du panneau :

<!-- source: CN V2.7 p28; unit 102 -->

| Propriété | Descriptif | Valeur des options |
| --- | --- | --- |
| panneau-activer-gpios | Le panneau active la référence GPIO [facultatif] | Configurer en fonction du matériel |
| panneau-réinitialisation-gpios | Référence GPIO de réinitialisation du panneau [facultatif] | Configurer en fonction du matériel |
| panneau de rétroéclairage | Rétroéclairage du panneau [facultatif] | Configurer en fonction du matériel |
| panneau-reset-delay-ms | Synchronisation de mise sous tension du panneau | Voir les spécifications du panneau |
| délai d'activation du panneau-ms | Synchronisation de mise sous tension du panneau | Voir les spécifications du panneau |
| panneau-préparer-délai-ms | Synchronisation de mise sous tension du panneau | Voir les spécifications du panneau |
| panneau-unprepare-delay-ms | Synchronisation de mise sous tension du panneau | Voir les spécifications du panneau |
| panneau-désactivation-délai-ms | Synchronisation de mise sous tension du panneau | Voir les spécifications du panneau |
| panneau-init-delay-ms | Synchronisation de mise sous tension du panneau | Voir les spécifications du panneau |
| timing src | Noeud de synchronisation d'affichage SoC-to-RK628 | Échelle par rapport au timing dst séparément dans les directions horizontale et verticale |
| heure d'été | Nœud de synchronisation d'affichage du panneau | Voir les spécifications du panneau |
| fréquence d'horloge | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| hactif | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| actif | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| porche | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| porche arrière | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| hsync-len | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| v-porche | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| vback-porche | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| vsync-len | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| hsync-actif | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| vsync-actif | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| désactivé | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |
| pixelclk-actif | Synchronisation d'affichage | Voir les spécifications du panneau et la configuration réelle du détartreur |

<!-- source: CN V2.7 p28; unit 103 -->

Lorsque vous mettez à l'échelle différentes résolutions d'entrée et de sortie, placez le timing d'entrée dans le src-timing et le timing de sortie dans le dst-timing. L'affichage actif et les parties de nettoyage doivent utiliser le même rapport de calibrage :

<!-- source: CN V2.7 p29; unit 104 -->

```text
src: hactive / dst: hactive = src: hblanking / dst: hblanking
src: vactive / dst: vactive = src: vblanking / dst: vblanking
hblanking = hfront-porch + hback-porch + hsync-len

vblanking = vfront-porch + vback-porch + vsync-len
```

<!-- source: CN V2.7 p29; unit 105 -->

La fréquence d'images doit également rester inchangée avant et après la mise à l'échelle.

<!-- source: CN V2.7 p29; unit 106 -->

```text
src: clock-frequency / (htotal * vtotal) = dst: clock-frequency / (htotal *
vtotal)
htotal = hactive + hfront-porch + hback-porch + hsync-len

vtotal = vactive + vfront-porch + vback-porch + vsync-len
```

<!-- source: CN V2.7 p29; unit 107 -->

Si les résolutions d'entrée et de sortie sont identiques, utilisez le même timing cible dans src-timing et dst-timing.

<!-- source: CN V2.7 p29; unit 108 -->

Pour deux panneaux DSI de même résolution, ou deux panneaux LVDS de même résolution, multipliez la fréquence d'horloge, hactive, hfront-porch, hback-porch et hsync-len dans les timings src et dst par 2 par rapport à la configuration d'origine à panneau unique.

<!-- source: CN V2.7 p29; unit 109 -->

#### 5.2.5 Différentes combinaisons de chemin d'affichage {#525-different-display-path-combinations}

<!-- source: CN V2.7 p29; unit 110 -->

Reportez-vous aux exemples DTS suivants. Les détails de chaque chemin se trouvent dans les combinaisons actuellement prises en charge par DTS.

<!-- source: CN V2.7 p29; unit 111 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2bt1120-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-dual-ddr4-v10.dts

arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2gvi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-dual-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2gvi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2hdmi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p29; unit 112 -->

#### 5.2.6 Ajustement du signal de sortie {#526-output-signal-adjustment}

<!-- source: CN V2.7 p29; unit 113 -->

##### 5.2.6.1 Réglage du signal GVI / LVDS / MIPI TX {#5261-gvi--lvds--mipi-tx-signal-adjustment}

<!-- source: CN V2.7 p29; unit 114 -->

1\. La tension et la pré-emphase comb_tx contrôlent indépendamment 10 paires de voies (tx0 ~ tx9 dans la configuration du registre). Leur cartographie d'interface est :

<!-- source: CN V2.7 p30; unit 116 -->

| COMB_TX | GVI | LVDS / MIPI |
| --- | --- | --- |
| TX0 P/N | GVI_TX0 P/N | L/M0_TX0 P/N |
| TX1 P/N | GVI_TX1 P/N | L/M0_TX1 P/N |
| TX2 P/N | / | L/M0_TXCLK P/N |
| TX3 P/N | GVI_TX2 P/N | L/M0_TX2 P/N |
| TX4 P/N | GVI_TX3 P/N | L/M0_TX3 P/N |
| TX5 P/N | GVI_TX4 P/N | L/M1_TX0 P/N |
| TX6 P/N | GVI_TX5 P/N | L/M1_TX1 P/N |
| TX7 P/N | / | L/M1_TXCLK P/N |
| TX8 P/N | GVI_TX6 P/N | L/M1_TX2 P/N |
| TX9 P/N | GVI_TX7 P/N | L/M1_TX3 P/N |

<!-- source: CN V2.7 p30; unit 117 -->

2\. Testez les ajustements du signal en écrivant directement les registres. Ces paramètres ne survivent pas à un redémarrage ; pour une configuration permanente, modifiez le patch ci-dessous.

<!-- source: CN V2.7 p30; unit 118 -->

```text
# 1. 电压缩放 N=0(75%), 1/2(100%), 3(125%) (通常无需调节)
# echo 0x90004 $val > /d/rk628/2-0050/registers/combtxphy

# $val:
#   tx0[Bit1:0], tx1[Bit3:2], tx2[Bit5:4], tx3[Bit7:6], tx4[Bit9:8]
#   tx5[Bit17:16], tx6[Bit19:18], tx7[Bit21:20], tx8[Bit23:22], tx9[Bit25:24]
# 以 1(100%) 为例:
echo 0x90004 0x01550155 > /d/rk628/2-0050/registers/combtxphy

# 2. 电压调节 N=0~7
# echo 0x90008 $val > /d/rk628/2-0050/registers/combtxphy
# $val:
#   tx0[Bit2:0], tx1[Bit5:3], tx2[Bit8:6], tx3[Bit11:9], tx4[Bit14:12]
#   tx5[Bit18:16], tx6[Bit21:19], tx7[Bit24:22], tx8[Bit27:25], tx9[Bit30:28]
# 以 3 档为例:
echo 0x90008 0x36db36db > /d/rk628/2-0050/registers/combtxphy


# 3. 预加重调节 N=0~9
# echo 0x9000c $val > /d/rk628/2-0050/registers/combtxphy
# $val: tx0[Bit3:0], tx1[Bit7:4], tx2[Bit11:8], tx3[Bit15:12], tx4[Bit19:16]
# echo 0x90010 $val > /d/rk628/2-0050/registers/combtxphy
# $val: tx5[Bit3:0], tx6[Bit7:4], tx7[Bit11:8], tx8[Bit15:12], tx9[Bit19:16]
# 以 5 档为例:
echo 0x9000c 0x55555 > /d/rk628/2-0050/registers/combtxphy
echo 0x90010 0x55555 > /d/rk628/2-0050/registers/combtxphy
```

<!-- source: CN V2.7 p30; unit 119 -->

3\. Patch de réglage du signal de sortie, en utilisant GVI TX comme exemple. Reportez-vous aux paramètres ci-dessus.

<!-- source: CN V2.7 p30; unit 120 -->

```text
diff --git a/drivers/misc/rk628/rk628_combtxphy.c b/drivers/misc/rk628/rk628_combtxphy.c

index 3387d8bd73b9..70d7a5422a35 100644
--- a/drivers/misc/rk628/rk628_combtxphy.c
+++ b/drivers/misc/rk628/rk628_combtxphy.c
@@ -139,6 +139,14 @@ static void rk628_combtxphy_gvi_power_on(struct rk628
*rk628)
      usleep_range(100, 200);

      rk628_i2c_update_bits(rk628, COMBTXPHY_CON0,
                      SW_TX_IDLE_MASK, 0);
+
+     // amplitude scale
+     rk628_i2c_write(rk628, COMBTXPHY_CON1, 0x01550155);
+     // amplitude level
+     rk628_i2c_write(rk628, COMBTXPHY_CON2, 0x36db36db);
+     // emphasis level
+     rk628_i2c_write(rk628, COMBTXPHY_CON3, 0x00055555);
+     rk628_i2c_write(rk628, COMBTXPHY_CON4, 0x00055555);
 }


 void rk628_combtxphy_power_on(struct rk628 *rk628)
```

<!-- source: CN V2.7 p31; unit 121 -->

<!-- source: CN V2.7 p31; unit 122 -->

##### 5.2.6.2 Réglage du signal HDMI TX {#5262-hdmi-tx-signal-adjustment}

<!-- source: CN V2.7 p31; unit 123 -->

1\. Testez les ajustements du signal en écrivant directement les registres. Ces paramètres ne survivent pas à un redémarrage ; pour les paramètres permanents, modifiez le patch ci-dessous.

<!-- source: CN V2.7 p31; unit 124 -->

```text
# 1. 驱动强度调节
# echo 0x70388 $val > /d/rk628/2-0050/registers/hdmi

# $val: clk_driver_strength[Bit7:4], data_driver_strength[Bit3:0]
#      范围（强度从低到高）：0x0  ~ 0xF
# 以 0x8 为例:
echo 0x70388 0x88 > /d/rk628/2-0050/registers/hdmi

# 2. 预加重调节
# echo 0x7038c $val > /d/rk628/2-0050/registers/hdmi
# $val: pre_emphasis_strength[Bit6:4]
#      范围（强度从低到高）：0x0  ~ 0x7
#     clk_pre_driver_strength[Bit3:2], data_pre_driver_strength[Bit1:0]
#      范围（强度从低到高）：0x0  ~ 0x3
# 以 pre_emphasis_strength = 0x3, clk/data_pre_driver_strength = 0x3 为例:

echo 0x7038c 0x3f > /d/rk628/2-0050/registers/hdmi
```

<!-- source: CN V2.7 p31; unit 125 -->

2\. Patch de réglage du signal de sortie HDMI. Cet exemple divise (74,25M, 165M] en (74,25M, 148,5M] et (148,5M, 165M).

<!-- source: CN V2.7 p31; unit 127 -->

{ limite supérieure de bande de fréquence, préaccentuation, force d'entraînement } : reportez-vous aux paramètres ci-dessus.

<!-- source: CN V2.7 p32; unit 128 -->

```text
diff --git a/drivers/misc/rk628/rk628_hdmitx.c b/drivers/misc/rk628/rk628_hdmitx.c
index f28b78a6b525..2120cf504ebe 100644

--- a/drivers/misc/rk628/rk628_hdmitx.c
+++ b/drivers/misc/rk628/rk628_hdmitx.c
@@ -231,6 +231,7 @@ static void rk628_hdmi_sys_power(struct rk628_hdmi *hdmi,
bool enable)
 static struct rk628_hdmi_phy_config rk628_hdmi_phy_config[] = {
      /* pixelclk pre-emp vlev */
      { 74250000, 0x3f, 0x88 },
+     { 148500000, 0x3f, 0x88 },
      { 165000000, 0x3f, 0x88 },
      { ~0UL,  0x00, 0x00 }
 };
```

<!-- source: CN V2.7 p32; unit 129 -->

##### 5.2.6.3 SSC (spectre étalé) {#5263-ssc-spread-spectrum}

<!-- source: CN V2.7 p32; unit 130 -->

1\. Appliquez un spectre étalé global à CPLL pour produire une sortie à spectre étalé dans un scénario GVI TX.

<!-- source: CN V2.7 p32; unit 131 -->

```text
# echo 0xc000c $((val | 0xffff0000)) > /d/rk628/2-0050/registers/cru
# $val:
#   ssmod_spread[Bit12:8](Spread amplitude / 0.1%)

#   ssmod_divval[Bit7:4](Divider required to set the modulation frequency)
#   参数说明⻅下方描述
# 例 ssmod_spread = 3, ssmod_divval = 6 (推荐值):
echo 0xc000c 0xffff0360 > /d/rk628/2-0050/registers/cru
```

<!-- source: CN V2.7 p32; unit 132 -->

(1) ssmod_spread [Bit12:8] : profondeur de modulation. Généralement, elle ne doit pas dépasser 5 000 ppm. Les environnements réels étant complexes, les mesures sont prioritaires : la valeur mesurée ne doit pas dépasser 0,3 % ; le réglage recommandé est de 0,3 %. C'est-à-dire `spread = 3`.

<!-- source: CN V2.7 p32; unit 133 -->

(2) ssmod_divval [Bit7:4] : fréquence de modulation, indiquant la rapidité avec laquelle la fréquence change. La formule est la suivante:

`f_mod = f_CLKSSCG / (128 × divval)`; `f_CLKSSCG = f_PFD = f_REF / refdiv`.

<!-- source: CN V2.7 p32; unit 134 -->

Ici f_mod est la fréquence de modulation, qui devrait être 30–33 kHz; f_REF est l'horloge de référence (cristal); refdiv par défaut à 1. Le réglage recommandé est divval = 6, donnant f_mod = 31.25 kHz.

<!-- source: CN V2.7 p32; unit 135 -->

2\. Patch SSC, en utilisant GVI TX comme exemple. Reportez-vous aux paramètres ci-dessus.

<!-- source: CN V2.7 p32; unit 136 -->

```text
diff --git a/drivers/misc/rk628/rk628_combtxphy.c b/drivers/misc/rk628/rk628_combtxphy.c

index 3387d8bd73b9..70d7a5422a35 100644
--- a/drivers/misc/rk628/rk628_combtxphy.c
+++ b/drivers/misc/rk628/rk628_combtxphy.c
@@ -139,6 +139,9 @@ static void rk628_combtxphy_gvi_power_on(struct rk628 *rk628)
      usleep_range(100, 200);
      rk628_i2c_update_bits(rk628, COMBTXPHY_CON0,
                      SW_TX_IDLE_MASK, 0);
+
+     // ssmod
+     rk628_i2c_write(rk628, CRU_CPLL_CON3, 0xffff0360);
 }
void rk628_combtxphy_power_on(struct rk628 *rk628)
```

<!-- source: CN V2.7 p33; unit 137 -->

<!-- source: CN V2.7 p33; unit 138 -->

### 5.3 Configuration du module d'entrée {#53-input-module-configuration}

<!-- source: CN V2.7 p33; unit 139 -->

#### 5.3.1 Entrée RVB {#531-rgb-input}

<!-- source: CN V2.7 p33; unit 140 -->

##### 5.3.1.1 Configuration des entrées RVB {#5311-rgb-input-configuration}

<!-- source: CN V2.7 p33; unit 141 -->

1\. Ajouter la propriété booléenne "rk628-rgb-in;" au nœud DTS RK628:

<!-- source: CN V2.7 p33; unit 142 -->

```text
&i2c2_rk628 {
   ......

   rk628-rgb-in;
   ......
};
```

<!-- source: CN V2.7 p33; unit 143 -->

RGB IN / RGB OUT / BT1120 IN / BT1120 OUT partage des broches, de sorte que ces quatre fonctions ne peuvent coexister.

<!-- source: CN V2.7 p33; unit 144 -->

2\. Configurer la sortie RGB sur le SoC. Pour RK3568, la sortie RGB utilise DRM et RK628 est représentée comme un panneau virtuel :

<!-- source: CN V2.7 p33; unit 145 -->

```text
/ {
   panel@0 {
      compatible = "simple-panel";


      disp_timings3: display-timings {
         native-mode = <&rgb2dsi_timing>;
         rgb2dsi_timing: timing0 {
           clock-frequency = <148500000>;
           hactive = <1920>;
           vactive = <1080>;
           hfront-porch = <88>;
           hsync-len = <44>;
           hback-porch = <148>;
           vfront-porch = <4>;
           vsync-len = <5>;
           vback-porch = <36>;

           hsync-active = <1>;
           vsync-active = <1>;
           de-active = <0>;
           pixelclk-active = <0>;
         };
      };

      port {
         panel_in_rgb: endpoint {
           remote-endpoint = <&rgb_out_panel>;
         };
      };

   };
};
&route_rgb {
   status = "okay";


   /* for u-boot logo display */
   bridge = <&i2c2_rk628>;
};

&rgb_in_vp2 {
   status = "okay";
};

&rgb {
   status = "okay";


   ports {
      port@1 {
         reg = <1>;

         rgb_out_panel: endpoint {
           remote-endpoint = <&panel_in_rgb>;
         };
      };
   };c
};
```

<!-- source: CN V2.7 p34; unit 146 -->

<!-- source: CN V2.7 p34; unit 147 -->

Le timing dans "panel@0/display-timings/timing0" doit correspondre à "&i2c2_rk628/display-timings/src-timing".

<!-- source: CN V2.7 p34; unit 148 -->

#### 5.3.2 Entrée BT1120 {#532-bt1120-input}

<!-- source: CN V2.7 p34; unit 149 -->

##### 5.3.2.1 Configuration d'entrée BT1120 {#5321-bt1120-input-configuration}

<!-- source: CN V2.7 p34; unit 150 -->

Suivez la configuration d'entrée RGB, remplaçant la propriété booléenne "rk628-rgb-in;" par "rk628-bt1120-in;" dans le nœud DTS RK628:

<!-- source: CN V2.7 p34; unit 151 -->

```text
&i2c2_rk628 {
   ......

   rk628-bt1120-in;
   // bt1120-dual-edge;
   // bt1120-yc-swap;
   // bt1120-uv-swap;
   ......
};
```

<!-- source: CN V2.7 p34; unit 152 -->

Pour BT1120 à double bord, ajouter la propriété booléenne "bt1120-dual-edge;" au nœud RK628.

<!-- source: CN V2.7 p34; unit 153 -->

Les propriétés "bt1120-yc-swap" et "bt1120-uv-swap" changent la façon dont RK628 interprète l'ordre de signal BT1120 sur le câble. Essayez ces propriétés si la géométrie de l'image est correcte mais les couleurs sont erronées.

<!-- source: CN V2.7 p34; unit 154 -->

RGB IN / RGB OUT / BT1120 IN / BT1120 OUT partage des broches et ne peut donc pas coexister.

<!-- source: CN V2.7 p35; unit 155 -->

#### 5.3.3 Entrée HDMI {#533-hdmi-input}

<!-- source: CN V2.7 p35; unit 156 -->

##### 5.3.3.1 Configuration de l'entrée HDMI {#5331-hdmi-input-configuration}

<!-- source: CN V2.7 p35; unit 157 -->

L'entrée HDMI a deux types de connexion : directement connectée au SoC ou connectée via un câble HDMI.

<!-- source: CN V2.7 p35; unit 158 -->

##### 5.3.3.2 Connexion directe au SoC {#5332-direct-soc-connection}

<!-- source: CN V2.7 p35; unit 159 -->

Configurez le nœud DTS RK628 comme suit:

<!-- source: CN V2.7 p35; unit 160 -->

```text
&i2c2_rk628 {
   ......
   rk628-hdmi-in;

   // src-mode-4k-yuv420;
   ......
};
```

<!-- source: CN V2.7 p35; unit 161 -->

La connexion directe SoC nécessite que la source HDMI soit sortie par défaut. RK628 n'a donc pas besoin d'une broche IO pour détecter la hotplug source, et le changement de résolution n'est pas pris en charge. Le pilote effectue des sondages pour un signal d'entrée HDMI dans ce mode.

<!-- source: CN V2.7 p35; unit 162 -->

Si la source produit 4K YUV420 (force-bus-format = MEDIA_BUS_FMT_UYYVYY8_0_5X24 et force_timing spécifie 4K), ajoutez la propriété booléenne "src-mode-4k-yuv420" sous RK628, car HDMIRX ne peut pas déterminer à l'avance si la source produit YUV420.

<!-- source: CN V2.7 p35; unit 163 -->

Forcez la source SoC HDMI à une résolution spécifique :

<!-- source: CN V2.7 p35; unit 164 -->

Pour RK3568, configurer HDMI comme sortie forcée et spécifier le calendrier de la source et le format du bus:

<!-- source: CN V2.7 p35; unit 165 -->

```text
#include <dt-bindings/display/media-bus-format.h>

&hdmi {

   status = "okay";
   force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
   force-output;
   force_timing{
      clock-frequency = <594000000>;
      hactive = <3840>;
      vactive = <2160>;
      hback-porch = <296>;
      hfront-porch = <176>;
      vback-porch = <72>;
      vfront-porch = <8>;
      hsync-len = <88>;
      vsync-len = <10>;

      hsync-active = <1>;
      vsync-active = <1>;
      de-active = <0>;
      pixelclk-active = <0>;
   };
};

&hdmi_in_vp0 {
   status = "okay";
};


&hdmi_in_vp1 {
   status = "disabled";
};

&route_hdmi {
   status = "okay";

   /* for u-boot logo display */
   bridge = <&i2c2_rk628>;
   force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
   force-output;
   force_timing{

      clock-frequency = <594000000>;
      hactive = <3840>;
      vactive = <2160>;
      hback-porch = <296>;
      hfront-porch = <176>;
      vback-porch = <72>;
      vfront-porch = <8>;
      hsync-len = <88>;
      vsync-len = <10>;
      hsync-active = <1>;
      vsync-active = <1>;
      de-active = <0>;
      pixelclk-active = <0>;

   };
};
```

<!-- source: CN V2.7 p36; unit 166 -->

<!-- source: CN V2.7 p36; unit 167 -->

Activez "&route_hdmi" pour que le chemin HDMIRX puisse afficher le logo du démarrage du noyau. Son "force-output", "force-bus-format" et "force_timing" doit correspondre au nœud "hdmi".

<!-- source: CN V2.7 p36; unit 168 -->

Lors de la configuration du format force-bus, incluez <dt-bindings/display/media-bus-format.h> dans l'EDT. Cet en-tête définit les formats de données d'affichage.

<!-- source: CN V2.7 p36; unit 169 -->

Patch pour sortie HDMI forcée sur le SoC

<!-- source: CN V2.7 p36; unit 170 -->

Sur Rockchip SoCs, la sortie HDMI forcée à une résolution spécifiée nécessite le patch correspondant suivant. Comparer le correctif avec le code source pour déterminer si celui-ci a déjà été appliqué:

<!-- source: CN V2.7 p37; unit 171 -->

| Liste des correctifs | message de validation | Description du correctif |
| --- | --- | --- |
| 0190-drm-bridge-dw-hdmi-qp-Support-hdmi-force-output-kernel-5-10.patch | drm/bridge: dw-hdmi-qp: Support de la force hdmi | Appliquer si elle est absente du pilote HDMI TX 5.10 du noyau Rockchip |
| 0190-drm-bridge-synopsys-Support-hdmi-force-output-kernel-5-10.patch | drm/bridge: synopsys: Support hdmi force sortie | Appliquer si elle est absente du pilote HDMI TX 5.10 du noyau Rockchip |
| 0190-drm-bridge-synopsys-Support-hdmi-force-output-kernel-4-19.patch | drm/bridge: synopsys: Support hdmi force sortie | Appliquer si absent du noyau Rockchip 4.19 HDMI TX driver |
| 0190-drm-bridge-synopsys-Support-hdmi-force-output.patch | drm/bridge: synopsys: Support hdmi force sortie | Appliquer en cas d'absence du pilote HDMI TX 4.4 du noyau Rockchip |
| 0189-drm-bridge-synopsys-dw-hdmi-Support-force-logo-displ.patch | drm/bridge: synopsys: dw-hdmi: Affichage du logo de la force de soutien | Appliquer en cas d'absence du pilote HDMI TX 4.4 du noyau Rockchip |

<!-- source: CN V2.7 p37; unit 172 -->

##### 5.3.3.3 Connexion du câble HDMI {#5333-hdmi-cable-connection}

<!-- source: CN V2.7 p37; unit 173 -->

Configurez le nœud DTS RK628 comme suit:

<!-- source: CN V2.7 p37; unit 174 -->

```text
&i2c2_rk628 {
   ......
   interrupt-parent = <&gpio0>;

   interrupts = <20 IRQ_TYPE_LEVEL_HIGH>;
   plugin-det-gpios = <&gpio2 RK_PA4 GPIO_ACTIVE_LOW>;
   // hpd-output-inverted;
   rk628-hdmi-in;
   ......
};
```

<!-- source: CN V2.7 p37; unit 175 -->

Avec un câble HDMI, RK628 détecte la source hotplug via IO et doit supporter les modifications de résolution/format couleur. Configurer "plugin-det-gpios", "interrupt-parent" et "interrupts". Cette broche hotplug détecte la source HDMI de RK628, et non RK628 du côté HDMI; les deux extrémités doivent normalement détecter l'autre extrémité.

<!-- source: CN V2.7 p37; unit 176 -->

Le booléen "hpd-output-inverted" inverse la configuration d'IO de détection de hotplug ci-dessus. Activez-le si le circuit inverse le niveau de sortie HPD. GPIO_ACTIVE_LOW / GPIO_ACTIVE_HIGH peut également fournir une inversion logicielle.

<!-- source: CN V2.7 p37; unit 177 -->

Pour modifier la résolution HDMIRX en mode câble, modifiez src-timing dans la section Configuration du panneau sur la résolution requise.

<!-- source: CN V2.7 p38; unit 178 -->

##### 5.3.3.4 Configuration audio {#5334-audio-configuration}

<!-- source: CN V2.7 p38; unit 179 -->

Lorsque HDMI est l'entrée, RK628 sort l'audio par I2S en tant que maître. Configuration de la carte son DTS:

<!-- source: CN V2.7 p38; unit 180 -->

```text
rk628_dc: rk628-dc {
   compatible = "rockchip,dummy-codec";
   #sound-dai-cells = <0>;

};

&i2s0 {
   rockchip,capture-only;
   status = "okay";
};

/ {
   hdmiin-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";
      simple-audio-card,name = "rockchip,hdmiin";

      simple-audio-card,bitclock-master = <&dailink0_master>;
      simple-audio-card,frame-master = <&dailink0_master>;
      status = "okay";
      simple-audio-card,cpu {
         sound-dai = <&i2s0>;
      };
      dailink0_master: simple-audio-card,codec {
         sound-dai = <&rk628_dc>;
      };
   };
};
```

<!-- source: CN V2.7 p38; unit 181 -->

Avec le SoC I2S agissant comme esclave, son chauffeur attend quand aucune horloge n'est présente. Une attente excessive peut provoquer Android à s'écraser. Le patch suivant modifie le délai de traitement:

<!-- source: CN V2.7 p38; unit 182 -->

```text
diff --git a/sound/soc/rockchip/rockchip_i2s.c b/sound/soc/rockchip/rockchip_i2s.c

index 9bc29fdd13c5..230c350c6765
--- a/sound/soc/rockchip/rockchip_i2s.c
+++ b/sound/soc/rockchip/rockchip_i2s.c
@@ -468,6 +468,9 @@ static int rockchip_i2s_trigger(struct snd_pcm_substream
*substream,
           ret = -EINVAL;
           break;
      }
+     if(substream->stream == SNDRV_PCM_STREAM_CAPTURE) {
+          substream->wait_time = msecs_to_jiffies(100);
+     }

      return ret;

 }
diff --git a/sound/soc/rockchip/rockchip_i2s_tdm.c b/sound/soc/rockchip/rockchip_i2s_tdm.c
index b0c4ce01e2be..0602df42c309
--- a/sound/soc/rockchip/rockchip_i2s_tdm.c
+++ b/sound/soc/rockchip/rockchip_i2s_tdm.c
@@ -1776,6 +1776,9 @@ static int rockchip_i2s_tdm_trigger(struct

snd_pcm_substream *substream,
           ret = -EINVAL;
           break;
      }
+     if(substream->stream == SNDRV_PCM_STREAM_CAPTURE) {
+          substream->wait_time = msecs_to_jiffies(100);
+     }

      return ret;
 }
```

<!-- source: CN V2.7 p39; unit 183 -->

<!-- source: CN V2.7 p39; unit 184 -->

### 5.4 Configuration du module de sortie {#54-output-module-configuration}

<!-- source: CN V2.7 p39; unit 185 -->

#### 5.4.1 Sortie RVB {#541-rgb-output}

<!-- source: CN V2.7 p39; unit 186 -->

##### 5.4.1.1 Configuration de la sortie RVB {#5411-rgb-output-configuration}

<!-- source: CN V2.7 p39; unit 187 -->

Ajouter la propriété booléenne "rk628-rgb-out;" au nœud DTS RK628:

<!-- source: CN V2.7 p39; unit 188 -->

```text
&i2c2_rk628 {
   ......
   rk628-rgb-out;

   ......
};
```

<!-- source: CN V2.7 p39; unit 189 -->

RGB IN / RGB OUT / BT1120 IN / BT1120 OUT partage des pins, de sorte que ces fonctions ne peuvent coexister.

<!-- source: CN V2.7 p39; unit 190 -->

#### 5.4.2 Sortie BT1120 {#542-bt1120-output}

<!-- source: CN V2.7 p39; unit 191 -->

##### 5.4.2.1 Configuration de sortie BT1120 {#5421-bt1120-output-configuration}

<!-- source: CN V2.7 p39; unit 192 -->

Ajouter la propriété booléenne "rk628-bt1120-out;" au nœud DTS RK628:

<!-- source: CN V2.7 p39; unit 193 -->

```text
&i2c2_rk628 {
   ......
   rk628-bt1120-out;

   // bt1120-dual-edge;
   ......
};
```

<!-- source: CN V2.7 p39; unit 194 -->

Pour BT1120 à double bord, ajouter "bt1120-dual-edge;". RGB IN / RGB OUT / BT1120 IN / BT1120 OUT partage pins et ne peut coexister.

<!-- source: CN V2.7 p40; unit 195 -->

#### 5.4.3 Sortie DSI {#543-dsi-output}

<!-- source: CN V2.7 p40; unit 196 -->

##### 5.4.3.1 Configuration des sorties DSI {#5431-dsi-output-configuration}

<!-- source: CN V2.7 p40; unit 197 -->

Ajouter un nœud "rk628-dsi-out" sous le noeud DTS RK628:

<!-- source: CN V2.7 p40; unit 198 -->

```text
&i2c2_rk628 {
   ......
   rk628-dsi-out {

      // rockchip,lane-mbps = <1100>;
      // rockchip,dual-channel;
      dsi,eotp;
      dsi,video-mode;
      // dsi,clk-non-continuous;
      dsi,format = "rgb888";
      dsi,lanes = <4>;
      status = "okay";

      rk628-panel {
         panel-init-sequence = [
           ......

           05 78 01 11
           05 78 01 29
         ];

         panel-exit-sequence = [
           05 00 01 28
           05 00 01 10
         ];
      };
   };
   ......
};
```

<!-- source: CN V2.7 p40; unit 199 -->

Propriétés de "rk628-dsi-out":

<!-- source: CN V2.7 p41; unit 200 -->

| Propriété | Descriptif | Valeur des options |
| --- | --- | --- |
| rockchip, voie-mbps | Bande passante de données MIPI spécifiée [facultatif] |  |
| rockchip, double canal | MIPI simple/double [facultatif] | MIPI unique par défaut ; l'ajout de cette propriété sélectionne le double MIPI |
| dsi,eotp | PAQUET EOT [option] |  |
| dsi, mode vidéo | Mode vidéo / Mode commande [facultatif] | Mode commande par défaut ; l'ajout de cette propriété sélectionne le mode Vidéo |
| dsi,clk-non continu | Horloge continue/non continue [facultatif] | Horloge continue par défaut ; l'ajout de cette propriété sélectionne l'horloge non continue |
| dsi,formater | Format des données DSI | "rgb888" / "rgb666" / "rgb666 emballé" / "rgb565" |
| dsi, voies | Voies DSI | Pour un double MIPI, configurez le nombre de voies comme pour un seul MIPI |
| séquence d'initialisation du panneau | Séquence d'initialisation du panneau | Colonne 1: type de données; colonne 2: mdelays; colonne 3: payload_lenth de chaque commande; colonnes restantes: charge utile de commande |
| séquence de sortie du panneau | Séquence de sortie du panneau | Comme ci-dessus |

<!-- source: CN V2.7 p41; unit 201 -->

Types de données courants

<!-- source: CN V2.7 p41; unit 202 -->

| type de données | Descriptif | Taille du paquet |
| --- | --- | --- |
| 0x03 | Générique Short WRITE, aucun paramètre | court |
| 0x13 | Générique Short WRITE, 1 paramètres | court |
| 0x23 | Générique Short WRITE, 2 paramètres | court |
| 0x29 | Générique long WRITE, | longtemps |
| 0x05 | DCS Short WRITE, aucun paramètre | court |
| 0x15 | DCS Short WRITE, 1 paramètres | court |

<!-- source: CN V2.7 p41; unit 203 -->

##### 5.4.3.2 Ajustement du signal de sortie {#5432-output-signal-adjustment}

<!-- source: CN V2.7 p41; unit 204 -->

Voir Configuration du pilote principal → Réglage du signal de sortie → Réglage du signal GVI / LVDS / MIPI TX.

<!-- source: CN V2.7 p42; unit 205 -->

#### 5.4.4 Sortie LVDS {#544-lvds-output}

<!-- source: CN V2.7 p42; unit 206 -->

##### 5.4.4.1 Configuration de la sortie LVDS {#5441-lvds-output-configuration}

<!-- source: CN V2.7 p42; unit 207 -->

Ajouter un nœud "rk628-lvds-out" sous le noeud DTS RK628:

<!-- source: CN V2.7 p42; unit 208 -->

```text
&i2c2_rk628 {
   ......
   rk628-lvds {

      bus-format = <MEDIA_BUS_FMT_RGB888_1X7X4_SPWG>;
      link-type = "single_link";
      status = "okay";
   };
   ......
};
```

<!-- source: CN V2.7 p42; unit 209 -->

Propriétés de "rk628-lvds-out" :

<!-- source: CN V2.7 p42; unit 210 -->

| Propriété | Descriptif | Valeur des options |
| --- | --- | --- |
| format bus | Format des autobus | <MEDIA_BUS_FMT_RGB666_1X7X3_SPWG> / <MEDIA_BUS_FMT_RGB888_1X7X4_SPWG> / <MEDIA_BUS_FMT_RGB888_1X7X4_JEIDA> |
| type de lien | Type de lien | "single_link": canal unique "dual_link_odd_even_pixels": canal double; gauche/droite portent des pixels impairs/égals "dual_link_even_odd_pixels": canal double; gauche/droite portent des pixels pairs/ombés "dual_link_left_right_pixels": canal double; panneaux gauche/droit "dual_link_right_left_pixels": canal double; panneaux droit/gauche |

<!-- source: CN V2.7 p42; unit 211 -->

##### 5.4.4.2 Ajustement du signal de sortie {#5442-output-signal-adjustment}

<!-- source: CN V2.7 p42; unit 212 -->

Voir Configuration du pilote principal → Réglage du signal de sortie → Réglage du signal GVI / LVDS / MIPI TX.

<!-- source: CN V2.7 p42; unit 213 -->

#### 5.4.5 Sortie GVI {#545-gvi-output}

<!-- source: CN V2.7 p42; unit 214 -->

##### 5.4.5.1 Configuration des sorties GVI {#5451-gvi-output-configuration}

<!-- source: CN V2.7 p42; unit 215 -->

Ajouter un nœud "rk628-gvi-out" sous le noeud DTS RK628:

<!-- source: CN V2.7 p43; unit 216 -->

```text
&i2c2_rk628 {
   ......
   rk628-gvi-out {

      bus-format = "rgb888";
      gvi,lanes = <8>;
      // rockchip,division-mode;
      // rockchip, gvi-frm-rst;
      status = "okay";
   };
   ......
};
```

<!-- source: CN V2.7 p43; unit 217 -->

Propriétés de "rk628-gvi-out":

<!-- source: CN V2.7 p43; unit 218 -->

| Propriété | Descriptif | Valeur des options |
| --- | --- | --- |
| format bus | Format des autobus | "rgb666" / "rgb888" / "rgb101010" / "yuyv8" / "yuyv10" |
| gvi, voies | Voies GVI | 1、2、4、8 |
| puce de roche, mode division | une section/deux sections [option] | une section par défaut; ajouter la propriété sélectionne deux sections |
| pour les machines à écrire, les machines à écrire et les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à écrire, les machines à imprimer, les machines à écrire, les machines à écrire, les machines à imprimer, à imprimer, à imprimer, à imprimer, à écrire, etc. | activez gvi rst lorsque le cadre démarre [option] | désactivé par défaut ; ajouter les ensembles de propriétés activés |

<!-- source: CN V2.7 p43; unit 219 -->

##### 5.4.5.2 Inversion de l'ordre des voies {#5452-lane-order-swapping}

<!-- source: CN V2.7 p43; unit 220 -->

Si les pixels adjacents sont régulièrement échangés dans l'image, changez les registres suivants pour ajuster la cartographie entre les voies combtx et gvi_phy_datalane:

<!-- source: CN V2.7 p43; unit 221 -->

```text
# echo 0x80004 $val > /d/rk628/2-0050/registers/combtxphy
# $val(combtx_lane_n):

#   lane0[Bit2:0], lane1[Bit6:4], lane2[Bit10:8], lane3[Bit14:12]
#   lane4[Bit18:16], lane5[Bit22:20], lane6[Bit26:24], lane7[Bit30:28]
# 显示异常时可以优先考虑如下常用   val 值：
# 0x01234567 0x76543210 0x10325476 0x67452301 0x45670123 0x32107654 0x54761023
0x23016745
# 例：
echo 0x80004 0x01234567 > /d/rk628/2-0050/registers/combtxphy
```

<!-- source: CN V2.7 p43; unit 222 -->

La modification logicielle correspondante est :

<!-- source: CN V2.7 p44; unit 223 -->

```text
diff --git a/drivers/misc/rk628/rk628_gvi.c b/drivers/misc/rk628/rk628_gvi.c
index fb41c2143bb5..ef47e58ad377 100644
--- a/drivers/misc/rk628/rk628_gvi.c

+++ b/drivers/misc/rk628/rk628_gvi.c
@@ -150,6 +150,8 @@ static void rk628_gvi_pre_enable(struct rk628 *rk628, struct
rk628_gvi *gvi)

      rk628_i2c_update_bits(rk628, GVI_SYS_CTRL1, SYS_CTRL1_COLOR_DEPTH_MASK,
                      SYS_CTRL1_COLOR_DEPTH(gvi->color_depth));
+
+     rk628_i2c_write(rk628, GVI_SYS_CTRL3, 0x01234567);
 }

 static void rk628_gvi_enable_color_bar(struct rk628 *rk628,
```

<!-- source: CN V2.7 p44; unit 224 -->

##### 5.4.5.3 Ajustement du signal de sortie et étalement du spectre {#5453-output-signal-adjustment-and-spread-spectrum}

<!-- source: CN V2.7 p44; unit 225 -->

Voir Configuration du pilote principal → Réglage du signal de sortie → Réglage du signal GVI / LVDS / MIPI TX.

<!-- source: CN V2.7 p44; unit 226 -->

Pour SSC, voir Configuration du pilote principal → Ajustement du signal de sortie → SSC.

<!-- source: CN V2.7 p45; unit 227 -->

##### 5.4.5.4 Liste de modèles testés par RK628F GVI {#5454-rk628f-gvi-tested-model-list}

<!-- source: CN V2.7 p46; unit 229 -->

| TCON | Modèle | Fabricant de panneaux | Résolution |
| --- | --- | --- | --- |
| IN8205A | M280DGJ-L30 | Innolux | 3840*2160 |
| IN8205A | M315DJJ | Innolux |  |
| Initialement IN8908A; changé en IN8210 à la fin de 2021 | S500DJ2-KS5 | Innolux |  |
| Initialement IN8908A; changé en IN8210 à la fin de 2021 | V500DJ2-KS5 | Innolux |  |
| SW0894A | LC860EQY-FJA5 | Xunshi (source: 巡视) |  |
|  | LC550EGE | LGAffichage |  |
| Hi3231V530 | HV550QUB-N8D | BOE |  |
| SW0894A | MZ860004-07 | ACT |  |
| SW0894A | 86S13DCX |  |  |
| TLi2461MC | ACT-MZ750004-07 |  |  |
| LP71517 |  |  |  |
| SW08006A | 848.2 |  |  |
| TLi2380EP | ist-ITV-016 | FunTV |  |
| SW08008 |  |  |  |
| 10301 | L22650USWL1 | Lénov |  |
| 10302 | HV860QUB-E1D |  |  |
| CSQ12-B0S | SG8561D03-1 |  |  |
| CSTU01-A0H | H750D4-BA080AA |  |  |
| CSTU01-A0W | SL(LX)-23 |  |  |
| KV7636-VPP | ST7461D02-6 |  |  |
| KV7626 |  |  |  |
| AUO-12417 |  |  |  |
| AUO-12415 | ICB-VN65 | HiteVision |  |
| NT71120MFG-001 |  |  |  |
| EK76603E | V650DK-KS5 |  |  |
| iLITEK-2326 |  |  |  |
| IN8205A |  |  |  |
| MST6M60FV | TN2A1FV4LCZZ |  |  |
|  | HS-86AW-L09PA |  |  |
|  | HV650QUB-F70 |  |  |
|  | CEJZ650L07Q1 | CSOT |  |
|  | MT5461D01-1 | CSOT |  |
|  | BOEI650WQ1 |  |  |
|  | UV650QUB-N90 |  |  |
|  | LC650EQQ-SMA5 |  |  |

<!-- source: CN V2.7 p47; unit 239 -->

#### 5.4.6 Sortie HDMI {#546-hdmi-output}

<!-- source: CN V2.7 p47; unit 240 -->

Pour prendre en charge le changement de résolution, le Misc RK628 actuel est mis en œuvre comme un pont DRM :

<!-- source: CN V2.7 p47; unit 241 -->

![Figure technique originale — EN V2.3, p37](/docs/rockchip-rk628-porting/assets/en-p37-X290.webp)

*Figure technique originale : EN V2.3, p37.*

<!-- source: CN V2.7 p47; unit 242 -->

##### 5.4.6.1 Configuration de la sortie HDMI {#5461-hdmi-output-configuration}

<!-- source: CN V2.7 p47; unit 243 -->

Ajouter la propriété booléenne "rk628-hdmi-out" au nœud DTS RK628. Bind "&rgb" et RK628 en utilisant "point d'extrémité de distance":

<!-- source: CN V2.7 p47; unit 244 -->

```text
&i2c2_rk628 {
   pinctrl-names = "default";

   pinctrl-0 = <&rk628_reset &refclk_pins>;
   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clock-names = "soc_24M";
   clocks = <&pmucru CLK_WIFI>;

   rk628-rgb-in;
   rk628-hdmi-out;
   // mode-sync-pol = <0>;
   status = "okay";

   port {

      rgb_in_hdmi: endpoint {
         remote-endpoint = <&rgb_out_hdmi>;
      };
   };
};
&route_rgb {
   status = "disabled";

};

&rgb_in_vp2 {
   status = "okay";
};

&rgb {
   status = "okay";

   ports {
      port@1 {
         reg = <1>;


         rgb_out_hdmi: endpoint {
           remote-endpoint = <&rgb_in_hdmi>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p48; unit 245 -->

<!-- source: CN V2.7 p48; unit 246 -->

La résolution et la polarité HDMITX suivent les résolutions standard, donc aucun paramètre de panneau n'est configuré. Pour l'entrée RGB/BT1120, set mode-sync-pol en fonction des valeurs hsync-actives et vsync-actives réelles. Parce qu'il n'y a qu'une propriété, hsync-active et vsync-active doivent être égales. La polarité par défaut est 1 (positive). Essayez cette propriété si l'image est corrompue.

<!-- source: CN V2.7 p48; unit 247 -->

Le chemin HDMITX nécessite des horloges avec une source commune, sinon des erreurs d'affichage peuvent survenir. Voir Configuration du pilote Core → 24 MHz horloge de travail.

<!-- source: CN V2.7 p48; unit 248 -->

##### 5.4.6.2 Ajustement du signal de sortie {#5462-output-signal-adjustment}

<!-- source: CN V2.7 p48; unit 249 -->

Voir Configuration du pilote principal → Réglage du signal de sortie → Réglage du signal HDMI TX.

<!-- source: CN V2.7 p48; unit 250 -->

##### 5.4.6.3 Configuration audio {#5463-audio-configuration}

<!-- source: CN V2.7 p48; unit 251 -->

```text
&i2s0 {
   rockchip,playback-only;

   status = "oaky";
};

/ {
   rk628_sound: rk628-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";
      simple-audio-card,mclk-fs = <128>;
      simple-audio-card,name = "rockchip,hdmi-rk628";
      status = "oaky";
      simple-audio-card,cpu {
         sound-dai = <&i2s0>;
      };
      simple-audio-card,codec {
         sound-dai = <&i2c2_rk628>;
      };

   };
}
```

<!-- source: CN V2.7 p49; unit 252 -->

<!-- source: CN V2.7 p49; unit 253 -->

### 5.5 Combinaisons actuellement prises en charge par DTS {#55-combinations-currently-supported-by-dts}

<!-- source: CN V2.7 p49; unit 254 -->

#### 5.5.1 Conversion RVB → DSI {#551-rgb--dsi-conversion}

<!-- source: CN V2.7 p49; unit 255 -->

Référence DTS :

<!-- source: CN V2.7 p49; unit 256 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
```

<!-- source: CN V2.7 p49; unit 257 -->

Ces fichiers DTS prolongent rk3568-evb.dtsi avec la prise en charge de RK628 RGB-to-MIPI-DSI. Comparez le code avec la configuration du module d'entrée et la configuration du module de sortie pour comprendre les différences.

<!-- source: CN V2.7 p49; unit 258 -->

Pour la sortie SoC RVB avec une synchronisation spécifique, voir Configuration du module d'entrée → Entrée RVB.

<!-- source: CN V2.7 p49; unit 259 -->

#### 5.5.2 Conversion RVB → LVDS {#552-rgb--lvds-conversion}

<!-- source: CN V2.7 p49; unit 260 -->

Référence DTS :

<!-- source: CN V2.7 p49; unit 261 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p49; unit 262 -->

La source décrit ces fichiers DTS comme ajoutant la prise en charge du RK628 RVB vers MIPI-DSI à rk3568-evb.dtsi, bien que cette section concerne LVDS. rk3568-evb-rk628-rgb2lvds-ddr4-v10.dts produit un LVDS monocanal ; rk3568-evb-rk628-rgb2lvds-dual-ddr4-v10.dts produit un LVDS double canal. Comparez leur code avec les descriptions des modules d’entrée/sortie.

<!-- source: CN V2.7 p49; unit 263 -->

Pour la sortie SoC RVB avec une synchronisation spécifique, voir Configuration du module d'entrée → Entrée RVB.

<!-- source: CN V2.7 p49; unit 264 -->

#### 5.5.3 Conversion RVB → GVI {#553-rgb--gvi-conversion}

<!-- source: CN V2.7 p49; unit 265 -->

Référence DTS :

<!-- source: CN V2.7 p49; unit 266 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2gvi-ddr4-v10.dts
```

<!-- source: CN V2.7 p49; unit 267 -->

Ces fichiers DTS prolongent rk3568-evb.dtsi avec la conversion RK628 RGB-to-GVI. Comparez le code avec les descriptions de module d'entrée/sortie.

<!-- source: CN V2.7 p49; unit 268 -->

Pour la sortie SoC RVB avec une synchronisation spécifique, voir Configuration du module d'entrée → Entrée RVB.

<!-- source: CN V2.7 p50; unit 269 -->

#### 5.5.4 Conversion RVB → HDMI {#554-rgb--hdmi-conversion}

<!-- source: CN V2.7 p50; unit 270 -->

Référence DTS :

<!-- source: CN V2.7 p50; unit 271 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2hdmi-ddr4-v10.dts
```

<!-- source: CN V2.7 p50; unit 272 -->

Ces fichiers DTS prolongent rk3568-evb.dtsi avec la conversion RK628 RGB-to-HDMI. Comparez le code avec les descriptions de module d'entrée/sortie.

<!-- source: CN V2.7 p50; unit 273 -->

HDMITX détecte les résolutions prises en charge par le panneau et sélectionne une résolution cible, de sorte que la synchronisation de sortie SoC RVB n'est pas configurée dans DTS.

<!-- source: CN V2.7 p50; unit 274 -->

#### 5.5.5 Conversion HDMI → DSI {#555-hdmi--dsi-conversion}

<!-- source: CN V2.7 p50; unit 275 -->

Référence DTS :

<!-- source: CN V2.7 p50; unit 276 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts

arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p50; unit 277 -->

Ces fichiers DTS prolongent rk3568-evb.dtsi avec RK628 HDMI-to-DSI conversion en mode direct-SoC. rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts produit un seul MIPI DSI; rk3568-evb-rk628-hdmi2dsi-dual-ddr4-v10.dts produit deux MIPI DSI. Comparez le code avec les descriptions de module d'entrée/sortie.

<!-- source: CN V2.7 p50; unit 278 -->

Pour la sortie SoC avec une synchronisation spécifiée, la source indique RVB mais fait référence à Configuration du module d'entrée → Entrée HDMI ; vérifiez cette terminologie.

<!-- source: CN V2.7 p50; unit 279 -->

#### 5.5.6 Conversion HDMI → LVDS {#556-hdmi--lvds-conversion}

<!-- source: CN V2.7 p50; unit 280 -->

Référence DTS :

<!-- source: CN V2.7 p50; unit 281 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-ddr4-v10.dts

arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p50; unit 282 -->

Ces fichiers DTS prolongent rk3568-evb.dtsi avec la conversion HDMI-à-LVDS RK628 en mode SoC direct. rk3568-evb-rk628-hdmi2lvds-ddr4-v10.dts produit des LVDS à un seul canal; rk3568-evb-rk628-hdmi2lvds-dual-ddr4-v10.dts produit des LVDS à deux canaux. Comparez le code avec les descriptions de module d'entrée/sortie.

<!-- source: CN V2.7 p50; unit 283 -->

Pour la sortie SoC avec une synchronisation spécifiée, la source indique RVB mais fait référence à Configuration du module d'entrée → Entrée HDMI ; vérifiez cette terminologie.

<!-- source: CN V2.7 p50; unit 284 -->

#### 5.5.7 Conversion HDMI → GVI {#557-hdmi--gvi-conversion}

<!-- source: CN V2.7 p50; unit 285 -->

Référence DTS :

<!-- source: CN V2.7 p51; unit 286 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2gvi-ddr4-v10.dts
```

<!-- source: CN V2.7 p51; unit 287 -->

Ces fichiers DTS prolongent rk3568-evb.dtsi avec la conversion HDMI-à-GVI RK628 en mode SoC direct. Comparez le code avec les descriptions de module d'entrée/sortie.

<!-- source: CN V2.7 p51; unit 288 -->

Pour la sortie SoC avec une synchronisation spécifiée, la source indique RVB mais fait référence à Configuration du module d'entrée → Entrée HDMI ; vérifiez cette terminologie.

<!-- source: CN V2.7 p51; unit 289 -->

### 5.6 Commandes de débogage de base {#56-basic-debugging-commands}

<!-- source: CN V2.7 p51; unit 290 -->

#### 5.6.1 Nœuds d'enregistrement-débogage {#561-register-debug-nodes}

<!-- source: CN V2.7 p51; unit 291 -->

Sous /sys/kernel/debug/regmap :

<!-- source: CN V2.7 p51; unit 292 -->

```text
rk3568_t:/ # ls /sys/kernel/debug/regmap/
0-001c        2-0050-dsi1 2-0050-hdmirx 4-0050-gpio0
0-0020        2-0050-efuse 4-0050-adapter 4-0050-gpio1

0-0020-rk817-codec 2-0050-gpio0 4-0050-combrxphy 4-0050-gpio2
2-0050-adapter 2-0050-gpio1 4-0050-combtxphy 4-0050-gpio3
2-0050-combrxphy 2-0050-gpio2 4-0050-cru 4-0050-grf
2-0050-combtxphy 2-0050-gpio3 4-0050-csi 4-0050-gvi
2-0050-cru    2-0050-grf 4-0050-dsi0  4-0050-hdmi
2-0050-csi    2-0050-gvi 4-0050-dsi1  4-0050-hdmirx
2-0050-dsi0   2-0050-hdmi 4-0050-efuse ......
```

<!-- source: CN V2.7 p51; unit 293 -->

Ou sous /sys/kernel/debug/rk628/x-xxxx/registers :

<!-- source: CN V2.7 p51; unit 294 -->

```text
rk3568_t:/ # ls /sys/kernel/debug/rk628/2-0050/registers/
adapter combrxphy combtxphy cru csi dsi0 dsi1 efuse gpio0 gpio1 gpio2
gpio3 grf gvi hdmi hdmirx
```

<!-- source: CN V2.7 p51; unit 295 -->

Ici 2 est le numéro de bus I2C et 0050 est l'adresse d'esclave RK628.

<!-- source: CN V2.7 p51; unit 296 -->

1\. Lire les registres, en utilisant le GRF comme exemple:

<!-- source: CN V2.7 p51; unit 297 -->

Sous /sys/kernel/debug/regmap :

<!-- source: CN V2.7 p51; unit 298 -->

```text
rk3568_t:/ # cat /sys/kernel/debug/regmap/2-0050-grf/registers
000: 06000088
004: ffffffff

008: 00000000
00c: 00000000
010: 00000001
014: 00000000
018: 00050000
01c: 002c0898
020: 00c00840
......

rk3568_t:/ # cat /sys/kernel/debug/regmap/2-0050-grf/registers | grep 200:
200: 20230321
```

<!-- source: CN V2.7 p52; unit 299 -->

Ou sous /sys/kernel/debug/rk628/x-xxxx/registers :

<!-- source: CN V2.7 p52; unit 300 -->

```text
rk3568_t:/ # cat /sys/kernel/debug/rk628/2-0050/registers/grf
rk628_grf:


0x0000: 06000298 ffffffff 00000000 00000001
0x0010: 00000001 00000000 000404b6 002804ba
0x0020: 0046047e 000a079e 00140794 0046047e
0x0030: 00140794 00000004 00000000 00000000
0x0040: 04380004 80000000 00000000 00000000
0x0050: 80000000 00000000 10000000 00000000
0x0060: 000002ea 01f0ea00 00000000 01f00000
0x0070: 0000155c 00005602 00000000 00000000
0x0080: 00006000 00000000 00000000 00000000
......

rk3568_t:/ # cat /sys/kernel/debug/rk628/2-0050/registers/grf | grep 0200:

0x0200: 20230321 00000000 00000000 00000000
```

<!-- source: CN V2.7 p52; unit 301 -->

2\. Écrire des registres, en utilisant le GRF comme exemple:

<!-- source: CN V2.7 p52; unit 302 -->

Sous /sys/kernel/debug/regmap :

<!-- source: CN V2.7 p52; unit 303 -->

```text
rk3568_t:/ # echo 0x010 0x02000200 > /sys/kernel/debug/regmap/2-0050-
grf/registers
```

<!-- source: CN V2.7 p52; unit 304 -->

Ou sous /sys/kernel/debug/rk628/x-xxxx/registers :

<!-- source: CN V2.7 p52; unit 305 -->

```text
rk3568_t:/ # echo 0x010 0x02000200 > /sys/kernel/debug/rk628/2-0050/registers/grf
```

<!-- source: CN V2.7 p52; unit 306 -->

#### 5.6.2 Commandes d'autotest {#562-self-test-commands}

<!-- source: CN V2.7 p52; unit 307 -->

Si la sortie est anormale, utilisez la commande suivante pour déterminer si le problème se trouve sur l'entrée ou la sortie RK628. Ceci est disponible uniquement sur RK628F/H.

<!-- source: CN V2.7 p52; unit 308 -->

```text
# Enable horizontal color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/scaler_color_bar


# Enable vertical color bar
rk3568_t:/ # echo 2 > /sys/kernel/debug/rk628/2-0050/scaler_color_bar

# Disable color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/scaler_color_bar
```

<!-- source: CN V2.7 p52; unit 309 -->

Si la barre de couleur scalder s'affiche correctement, examinez la sortie hôte, RK628 entrée et RK628 configuration du processus. Sinon, vérifiez d'abord la sortie RK628, puis utilisez chaque barre de couleur interface ci-dessous pour tester son contrôleur, PHY et le chemin du panneau. Si ces barres de couleur module fonctionnent mais scalder ne s'affiche toujours pas, continuez à rechercher RK628 entrée.

<!-- source: CN V2.7 p52; unit 310 -->

Les commandes suivantes testent le contrôleur de sortie, son PHY et le chemin du panneau :

<!-- source: CN V2.7 p52; unit 311 -->

1\. Barre de couleurs HDMITX

<!-- source: CN V2.7 p53; unit 312 -->

```text
# Enable normal color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar


# Enable special color bar
rk3568_t:/ # echo 2 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar

# Enable black color bar
rk3568_t:/ # echo 3 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar

# Disable color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar
```

<!-- source: CN V2.7 p53; unit 313 -->

2\. Barre de couleurs DSI

<!-- source: CN V2.7 p53; unit 314 -->

```text
# Enable dsi color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/dsi_color_bar


# Disable dsi color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/dsi_color_bar
```

<!-- source: CN V2.7 p53; unit 315 -->

3\. Barre de couleur GVI

<!-- source: CN V2.7 p53; unit 316 -->

```text
# Enable color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/gvi_color_bar


# Disable color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/gvi_color_bar
```

<!-- source: CN V2.7 p53; unit 317 -->

#### 5.6.3 Débogage RGB IN (RK628F/H seulement) {#563-rgb-in-debugging-rk628fh-only}

<!-- source: CN V2.7 p53; unit 318 -->

Sur RK628F/H, la commande suivante rapporte la résolution effectivement reçue par RGB IN, aidant à déterminer si RGB RX fonctionne correctement :

<!-- source: CN V2.7 p53; unit 319 -->

```text
rk3568_t:/ # cat /sys/kernel/debug/rk628/2-0050/rgb_resolution
1080x1920 pclk:131967000
```

<!-- source: CN V2.7 p53; unit 320 -->

### 5.7 Problèmes d'affichage courants {#57-common-display-problems}

<!-- source: CN V2.7 p53; unit 321 -->

#### 5.7.1 Pas de nœud regmap {#571-no-regmap-node}

<!-- source: CN V2.7 p53; unit 322 -->

Vérifiez les erreurs RK628 dans les journaux comme les suivantes qui empêchent la sonde réussie:

<!-- source: CN V2.7 p53; unit 323 -->

```text
rk3568_t:/ # dmesg | grep rk628
[  0.294331] rk628 2-0050: the driver version is 0.1.0 of RK628-F/B/G

[  0.294426] rk628 2-0050: failed to request enable GPIO: -16
```

<!-- source: CN V2.7 p54; unit 324 -->

#### 5.7.2 Erreur de communication I2C {#572-i2c-communication-error}

<!-- source: CN V2.7 p54; unit 325 -->

Ces journaux indiquent que les erreurs RK628 I2C empêchent ses modules d'enregistrer. Vérifiez la séquence d'alimentation RK628, l'horloge de référence 24 MHz (voir Exigences communes) et la broche pertinente IOMUX.

<!-- source: CN V2.7 p54; unit 326 -->

```text
[  0.960609] rk628 1-0050: failed to access register: -6
```

<!-- source: CN V2.7 p54; unit 327 -->

#### 5.7.3 DSI/GVI a du contenu mais un affichage corrompu {#573-dsigvi-has-content-but-corrupted-display}

<!-- source: CN V2.7 p54; unit 328 -->

Essayez de changer les polarités de suppression dans le timing src DTS. Cela s’applique à la fois au DSI et au GVI.

<!-- source: CN V2.7 p54; unit 329 -->

Par exemple :

<!-- source: CN V2.7 p54; unit 330 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
@@ -347,8 +347,8 @@ src-timing {

                       vfront-porch = <15>;
                       hsync-len = <2>;
                       vsync-len = <2>;
-                      hsync-active = <0>;
-                      vsync-active = <0>;
+                      hsync-active = <1>;
+                      vsync-active = <1>;
                       de-active = <0>;
                       pixelclk-active = <0>;
```

<!-- source: CN V2.7 p54; unit 331 -->

#### 5.7.4 Pas d'affichage DSI après augmentation de la fréquence d'horloge {#574-no-dsi-display-after-increasing-clock-frequency}

<!-- source: CN V2.7 p54; unit 332 -->

L'augmentation du taux de rafraîchissement nécessite normalement une augmentation de la fréquence d'horloge, par exemple :

<!-- source: CN V2.7 p54; unit 333 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
@@ -338,7 +338,7 @@ rk628-panel {


           display-timings {
                 src-timing {
-                      clock-frequency = <132000000>;
+                      clock-frequency = <148500000>;
                       hactive = <1080>;
                       vactive = <1920>;
                       hback-porch = <30>;
@@ -354,7 +354,7 @@ src-timing {
                 };

                 dst-timing {

-                      clock-frequency = <132000000>;
+                      clock-frequency = <148500000>;
                       hactive = <1080>;
                       vactive = <1920>;
                       hback-porch = <30>;
```

<!-- source: CN V2.7 p55; unit 334 -->

Un CLK plus élevé peut provoquer un scintillement ou aucune image. Si cela se produit, essayez de régler le taux de voie comme suit:

<!-- source: CN V2.7 p55; unit 335 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
@@ -57,6 +57,7 @@ &i2c2_rk628 {


           rk628-rgb-in;
           rk628-dsi-out {
+                rockchip,lane-mbps = <1000>;
                 //rockchip,dual-channel;
                 dsi,eotp;
                 dsi,video-mode;
```

<!-- source: CN V2.7 p55; unit 336 -->

#### 5.7.5 Décalage d'affichage {#575-display-offset}

<!-- source: CN V2.7 p55; unit 337 -->

Par exemple, si l'entrée HDMI produit une image décalée en aval, ajustez la suppression du panneau en fonction de la direction du décalage dans le DTS : hfront-porch/hback-porch/hsync-len et vfront-porch/vback-porch/vsync-len dans src-timing/dst-timing. Assurez-vous que la fréquence d'horloge de sortie est égale à l'entrée HDMI, par exemple 148500000 des deux côtés.

<!-- source: CN V2.7 p55; unit 338 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts
@@ -314,7 +314,7 @@ src-timing {

                 hfront-porch = <60>;
                 vback-porch = <10>;
                 vfront-porch = <10>;
-                hsync-len = <20>;
+                hsync-len = <40>;
                 vsync-len = <10>;
                 hsync-active = <1>;
                 vsync-active = <1>;
```

<!-- source: CN V2.7 p55; unit 339 -->

#### 5.7.6 Fonctionnement des GPIO RK628 {#576-operating-rk628-gpios}

<!-- source: CN V2.7 p55; unit 340 -->

Appelez l'interface GPIO à l'emplacement requis, y compris rk628_pinctrl.h et rk628_gpio.h. L'interface couvre IOMUX, direction et niveau. Les réglages suivants I2S_D2_M0 au mode GPIO et le pilote haut :

<!-- source: CN V2.7 p55; unit 341 -->

```text
#include "rk628_pinctrl.h"
#include "rk628_gpio.h"


rk628_misc_gpio_direction_output(rk628, GPIO0_A6, 1);
```

<!-- source: CN V2.7 p55; unit 342 -->

Pour restaurer la fonction d'origine, appelez :

<!-- source: CN V2.7 p55; unit 343 -->

```text
rk628_misc_pinctrl_set_mux(rk628, GPIO0_A6, I2SM0D2);
```

<!-- source: CN V2.7 p56; unit 344 -->

## 6. Médias {#6-media}

<!-- source: CN V2.7 p56; unit 345 -->

### 6.1 Aperçu du pilote {#61-driver-overview}

<!-- source: CN V2.7 p56; unit 346 -->

![Figure technique originale — EN V2.3, p46](/docs/rockchip-rk628-porting/assets/en-p46-X330.webp)

*Figure technique originale : EN V2.3, p46.*

<!-- source: CN V2.7 p56; unit 347 -->

Media est le code de pilote pour le chemin RK628 HDMI IN. Il utilise RK628 comme appareil de type caméra pour implémenter les fonctions indiquées ci-dessus.

<!-- source: CN V2.7 p56; unit 348 -->

#### 6.1.1 Améliorations de RK628F/H sur RK628D {#611-rk628fh-improvements-over-rk628d}

<!-- source: CN V2.7 p56; unit 349 -->

Le pilote multimédia relie principalement HDMI2CSI, HDMI2DSI ou HDMI2BT1120 à un hôte SoC. Par rapport à RK628D, les principales améliorations de RK628F/H dans ce domaine sont :

<!-- source: CN V2.7 p56; unit 350 -->

```text
主要改进点
```

<!-- source: CN V2.7 p56; unit 351 -->

Module

<!-- source: CN V2.7 p56; unit 352 -->

Prend en charge l'entrée HDMI2.0 et RGB 4K60.

<!-- source: CN V2.7 p56; unit 353 -->

HDMIRX prend en charge des points de fréquence supplémentaires.

<!-- source: CN V2.7 p56; unit 354 -->

Prend en charge le mode DVI, avec un verrouillage plus rapide et plus stable.

<!-- source: CN V2.7 p56; unit 355 -->

```text
解决了不同图像格式输入，格式转换下采样引入的色偏问题
增加一路  MIPI-CSI，双 MIPI-CSI 支持 4K60 输出
```

<!-- source: CN V2.7 p56; unit 356 -->

MIPI-CSI

<!-- source: CN V2.7 p56; unit 357 -->

CSC ajoute une matrice pour une conversion plus flexible de l'espace colorimétrique de l'image.

<!-- source: CN V2.7 p56; unit 358 -->

#### 6.1.2 Structure du répertoire des pilotes {#612-driver-directory-structure}

<!-- source: CN V2.7 p56; unit 359 -->

Le code du pilote multimédia RK628 diffère selon la version du noyau. Avant le noyau 5.10, utilisez le package de correctifs rk628_for-all ; pour le noyau 5.10, utilisez kernel_5.10_rk628_media_patch.

<!-- source: CN V2.7 p56; unit 360 -->

Pour les noyaux antérieurs au noyau 5.10, la structure des répertoires est :

<!-- source: CN V2.7 p56; unit 361 -->

```text
drivers/media/i2c/rk628
├── Makefile

├── rk628_bt1120_v4l2.c
├── rk628.c
├── rk628_combrxphy.c
├── rk628_combrxphy.h
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_csi.c
├── rk628_csi.h
├── rk628_csi_v4l2.c
├── rk628_dsi.c

├── rk628_dsi.h
├── rk628_gpio.h
├── rk628_grf.h
├── rk628.h
├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_mipi_dphy.c
├── rk628_mipi_dphy.h
├── rk628_pinctrl.c
├── rk628_pinctrl.h
├── rk628_post_process.c
├── rk628_post_process.h

└── rk628_v4l2_controls.h
```

<!-- source: CN V2.7 p57; unit 362 -->

<!-- source: CN V2.7 p57; unit 363 -->

Pour le noyau 5.10, le répertoire du pilote est :

<!-- source: CN V2.7 p57; unit 364 -->

```text
drivers/media/i2c/rk628
├── Makefile

├── rk628_bt1120_v4l2.c
├── rk628.c
├── rk628_combrxphy.c
├── rk628_combrxphy.h
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_csi.c
├── rk628_csi.h
├── rk628_csi_v4l2.c
├── rk628_dsi.c
├── rk628_dsi.h

├── rk628.h
├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_mipi_dphy.c
├── rk628_mipi_dphy.h
├── rk628_post_process.c
└── rk628_post_process.h
```

<!-- source: CN V2.7 p57; unit 365 -->

Les principaux fichiers de pilotes et leurs cas d'utilisation prévus sont :

<!-- source: CN V2.7 p57; unit 366 -->

rk628_csi.c: HDMI2CSI pour CameraHal1 et des SoC tiers.

<!-- source: CN V2.7 p57; unit 367 -->

rk628_csi_v4l2.c: HDMI2CSI / HDMI2DSI pour les plateformes V4L2 telles que CameraHal3 et entrée TV.

<!-- source: CN V2.7 p57; unit 368 -->

rk628_bt1120_v4l2.c: HDMI2BT1120 pour les plateformes V4L2 telles que CameraHal3.

<!-- source: CN V2.7 p58; unit 369 -->

#### 6.1.3 Portage du pilote {#613-driver-porting}

<!-- source: CN V2.7 p58; unit 370 -->

Voir Portage du pilote → Chemin HDMI IN (drivers/media/i2c/rk628).

<!-- source: CN V2.7 p58; unit 371 -->

### 6.2 Cadre vidéo HDMI IN {#62-hdmi-in-video-framework}

<!-- source: CN V2.7 p58; unit 372 -->

Les modèles d'implémentation vidéo HDMI IN RK628 comme appareil photo MIPI SoC. La caméra ou le cadre TV reçoit la vidéo pour l'affichage dans un APK. Le plug à chaud HDMI IN et l'adaptation automatique de résolution sont ajoutés pour les cas d'utilisation HDMI.

<!-- source: CN V2.7 p58; unit 373 -->

Android9/10/11 utilise cameraHAL3. Voir Rockchip_Developer_Guide_HDMI_IN_Based_On_CameraHal3_CN.pdf sous RKDocs/common/camera/hdmi-in dans le SDK.

<!-- source: CN V2.7 p58; unit 374 -->

Android12/13 utilise cameraHAL3/TVinput. Voir le document suivant sous RKDocs/common/camera/hdmi-in dans le SDK:

<!-- source: CN V2.7 p58; unit 375 -->

Rockchip_Developer_Guide_Android12+_HDMI_IN_Bridge_CN

<!-- source: CN V2.7 p58; unit 376 -->

#### 6.2.1 Flux de travail HDMI IN APK {#621-hdmi-in-apk-workflow}

<!-- source: CN V2.7 p58; unit 377 -->

Le flux de travail général de l'APK est présenté ci-dessous :

<!-- source: CN V2.7 p59; unit 378 -->

![Figure technique originale — EN V2.3, p49](/docs/rockchip-rk628-porting/assets/en-p49-X343.webp)

*Figure technique originale : EN V2.3, p49.*

<!-- source: CN V2.7 p59; unit 379 -->

Pour le noyau-4.19 ou le noyau-4.4 (Android 9/10/11), rkCamera2 peut ouvrir l'aperçu directement.

<!-- source: CN V2.7 p59; unit 380 -->

Pour le noyau-5.10 (Android 12/13), distinguer les cadres de la caméra et de la télévision. Voir:

<!-- source: CN V2.7 p59; unit 381 -->

Rockchip_Developer_Guide_Android12+_HDMI_IN_Bridge_CN

<!-- source: CN V2.7 p60; unit 382 -->

#### 6.2.2 Architecture du pilote RK628 {#622-rk628-driver-architecture}

<!-- source: CN V2.7 p60; unit 383 -->

Trois zones de conduite nécessitent une attention particulière : initialisation, interruption de la prise en charge des plugs chauds et interruption de la prise en charge des changements de résolution. Les diagrammes de flux de référence sont les suivants:

<!-- source: CN V2.7 p60; unit 384 -->

![Figure technique originale — EN V2.3, p51](/docs/rockchip-rk628-porting/assets/en-p51-X351.webp)

*Figure technique originale : EN V2.3, p51.*

<!-- source: CN V2.7 p60; unit 385 -->

![Figure technique originale — EN V2.3, p50](/docs/rockchip-rk628-porting/assets/en-p50-X348.webp)

*Figure technique originale : EN V2.3, p50.*

<!-- source: CN V2.7 p61; unit 386 -->

![Figure technique originale — EN V2.3, p52](/docs/rockchip-rk628-porting/assets/en-p52-X354.webp)

*Figure technique originale : EN V2.3, p52.*

<!-- source: CN V2.7 p61; unit 387 -->

### 6.3 Configuration DTS {#63-dts-configuration}

<!-- source: CN V2.7 p61; unit 388 -->

#### 6.3.1 Configuration du nœud RK628 {#631-rk628-node-configuration}

<!-- source: CN V2.7 p61; unit 389 -->

```text
&i2c5 {
   status = "okay";


   rk628_csi: rk628_csi@50 {
      reg = <0x50>;
      compatible = "rockchip,rk628-csi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio2>;
      interrupts = <RK_PC4 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA0 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PC6 GPIO_ACTIVE_HIGH>;
      plugin-det-gpios = <&gpio1 RK_PA1 GPIO_ACTIVE_LOW>;

      continues-clk = <1>;

      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI";
      rockchip,camera-module-lens-name = "RK628-CSI";

      multi-dev-info {
         dev-idx-l = <0>;
         dev-idx-r = <1>;
         combine-idx = <0>;
         pixel-offset = <0>;

         dev-num = <2>;
      };

      port {
         hdmiin_out0: endpoint {
           remote-endpoint = <&hdmi_mipi0_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p62; unit 390 -->

<!-- source: CN V2.7 p62; unit 391 -->

reg: I2C address. L'adresse typique de 7 bits RK628 est 0x50. Avec plusieurs périphériques RK628, son GPIO peut modifier l'adresse; voir SoC–RK628 I2C Communication.

<!-- source: CN V2.7 p62; unit 392 -->

compatibles :

<!-- source: CN V2.7 p62; unit 393 -->

compatible = "rockchip,rk628-csi" sélectionne rk628_csi.c ; compatible = "rockchip,rk628-csi-v4l2" sélectionne rk628_csi_v4l2.c ; compatible = "rockchip,rk628-bt1120-v4l2" sélectionne rk628_bt1120_v4l2.c.

<!-- source: CN V2.7 p62; unit 394 -->

interruption-parent/interruption: Pin GPIO connecté à l'interruption RK628.

<!-- source: CN V2.7 p62; unit 395 -->

activ-gpios: RK628 Power-control GPIO; omettre si la puissance est toujours allumée.

<!-- source: CN V2.7 p62; unit 396 -->

réinitialisation des gpios : contrôle de réinitialisation de RK628 GPIO.

<!-- source: CN V2.7 p62; unit 397 -->

hpd-output-inverted : inverse la sortie HPD. Activez cette option si le circuit matériel inverse le niveau HPD.

<!-- source: CN V2.7 p62; unit 398 -->

![Figure technique originale — EN V2.3, p54](/docs/rockchip-rk628-porting/assets/en-p54-X361.webp)

*Figure technique originale : EN V2.3, p54.*

<!-- source: CN V2.7 p63; unit 399 -->

plugin-det-gpios : GPIO de détection d'insertion HDMI. Vérifiez si le circuit inverse le niveau et configurez correctement le niveau actif.

<!-- source: CN V2.7 p63; unit 400 -->

![Figure technique originale — EN V2.3, p54](/docs/rockchip-rk628-porting/assets/en-p54-X362.webp)

*Figure technique originale : EN V2.3, p54.*

<!-- source: CN V2.7 p63; unit 401 -->

power-gpios : GPIO contrôlant le domaine d'alimentation MIPI RX de l'hôte Rockchip ; omettre s'il est toujours alimenté.

<!-- source: CN V2.7 p63; unit 402 -->

hdcp-enable : activez HDCP.

<!-- source: CN V2.7 p63; unit 403 -->

continue-clk : sélectionnez l'horloge de sortie MIPI CSI continue ou non continue.

<!-- source: CN V2.7 p63; unit 404 -->

multi-dev-info: requis pour le double-MIPI 4K60 (RK628F/H seulement). La source liste les versions 5.10 et ultérieure de RK3588/RK3562/RK3576 et du noyau.

<!-- source: CN V2.7 p63; unit 405 -->

#### 6.3.2 Voies de réception des images {#632-image-reception-paths}

<!-- source: CN V2.7 p63; unit 406 -->

Développez RK628 comme un convertisseur de type caméra avec un pilote V4L2, tout comme pour un capteur de caméra. Configurez son chemin de données comme pour un capteur MIPI SoC. Trois combinaisons communes sont:

<!-- source: CN V2.7 p63; unit 407 -->

RK628 → HDMI2CSI → SoC

<!-- source: CN V2.7 p63; unit 408 -->

RK628 → HDMI2DSI → SoC

<!-- source: CN V2.7 p63; unit 409 -->

RK628 → HDMI2BT1120 → SoC

<!-- source: CN V2.7 p63; unit 410 -->

#### 6.3.3 Chemin HDMI2CSI {#633-hdmi2csi-path}

<!-- source: CN V2.7 p63; unit 411 -->

##### 6.3.3.1 RK628D {#6331-rk628d}

<!-- source: CN V2.7 p63; unit 412 -->

Exemple RK3288 + CSI_V4L2 : configuration de chemin rk628 + isp1.

<!-- source: CN V2.7 p63; unit 413 -->

```text
&rk628_csi {
   status = "okay";
   /*

   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";

   rockchip,camera-module-lens-name = "NC";

   port {
      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&mipi_phy_rx0 {
   status = "okay";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&hdmiin_out0>;

            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_rx_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&isp_mipi_in>;

         };
      };
   };
};

&rkisp1 {
   status = "okay";
   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp_mipi_in: endpoint@0 {
         reg = <0>;

         remote-endpoint = <&dphy_rx_out>;
      };
   };
};

&isp_mmu {

   status = "okay";
};
```

<!-- source: CN V2.7 p64; unit 414 -->

<!-- source: CN V2.7 p65; unit 415 -->

<!-- source: CN V2.7 p65; unit 416 -->

Exemple RK3568 + CSI_V4L2 : rk628 + configuration du chemin isp2 :

<!-- source: CN V2.7 p65; unit 417 -->

```text
&i2c2 {
   status = "okay";

   pinctrl-names = "default";
   pinctrl-0 = <&i2c2m1_xfer>;

   rk628_csi: rk628_csi@32 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;

      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
           remote-endpoint = <&mipi_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};


&csi2_dphy_hw {
   status = "okay";
};

&csi2_dphy0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;

         #size-cells = <0>;

         mipi_in: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&rk628_out>;
           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;

         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp0_in>;
         };
      };
   };
};

&rkisp {

   status = "okay";
};

&rkisp_mmu {
   status = "okay";
};

&rkisp_vir0 {
   status = "okay";

   port {
      #address-cells = <1>;
      #size-cells = <0>;


      isp0_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&csidphy0_out>;
      };
   };
};
```

<!-- source: CN V2.7 p66; unit 418 -->

<!-- source: CN V2.7 p66; unit 419 -->

Configuration du chemin RK3568 rk628 + vicap:

<!-- source: CN V2.7 p66; unit 420 -->

```text
&i2c2 {
   status = "okay";
   pinctrl-names = "default";

   pinctrl-0 = <&i2c2m1_xfer>;

   rk628_csi: rk628_csi@32 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;

      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";

      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
            remote-endpoint = <&mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };
   };
};

&csi2_dphy_hw {

   status = "okay";
};

&csi2_dphy0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi_in: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&rk628_out>;
            data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;


         csidphy0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&mipi_csi2_input>;
            data-lanes = <1 2 3 4>;
         };
      };
   };
};

&mipi_csi2 {
   status = "okay";

   ports {

      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;

         #size-cells = <0>;

         mipi_csi2_input: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&csidphy0_out>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;

         #size-cells = <0>;

         mipi_csi2_output: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&cif_mipi_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};

&rkcif {
   status = "okay";

};

&rkcif_mipi_lvds {
   status = "okay";

   port {
      cif_mipi_in: endpoint {
         remote-endpoint = <&mipi_csi2_output>;
         data-lanes = <1 2 3 4>;
      };
   };
};


&rkcif_mmu {
   status = "okay";
};
```

<!-- source: CN V2.7 p67; unit 421 -->

<!-- source: CN V2.7 p68; unit 422 -->

<!-- source: CN V2.7 p68; unit 423 -->

##### 6.3.3.2 RK628F/H {#6332-rk628fh}

<!-- source: CN V2.7 p68; unit 424 -->

La configuration de RK628F/H host-SoC DTS est essentiellement la même que RK628D; se référer à cet exemple.

<!-- source: CN V2.7 p68; unit 425 -->

RK628F/H prend en charge le double MIPI. Ce paragraphe indique que seuls les hôtes RK3588/RK3562 sont pris en charge. L'exemple RK3588 suivant relie RK628F/H CSI0/CSI1 à RK3588 CSI0/CSI1 par vicap.

<!-- source: CN V2.7 p68; unit 426 -->

```text
&csi2_dphy0 {
   status = "okay";
   ports {
      #address-cells = <1>;

      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         hdmi_mipi2_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&hdmiin_out1>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&mipi2_csi2_input>;
         };
      };
   };
};


&csi2_dphy0_hw {
   status = "okay";
};

&csi2_dphy1_hw {
   status = "okay";
};

&i2c3 {
   status = "okay";
   clock-frequency = <400000>;


   rk628_csi: rk628_csi@50 {
      reg = <0x50>;
      compatible = "rockchip,rk628-csi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio1>;
      interrupts = <RK_PB2 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA7 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio1 RK_PB1 GPIO_ACTIVE_HIGH>;
      plugin-det-gpios = <&gpio2 RK_PB6 GPIO_ACTIVE_LOW>;
      continues-clk = <1>;


      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI2";
      rockchip,camera-module-lens-name = "RK628-CSI";


      multi-dev-info {
         dev-idx-l = <2>;
         dev-idx-r = <4>;
         combine-idx = <2>;
         pixel-offset = <0>;
         dev-num = <2>;
      };

      port {
         hdmiin_out1: endpoint {
            remote-endpoint = <&hdmi_mipi2_in>;
            data-lanes = <1 2 3 4>;

         };
      };
   };
};

&mipi_dcphy0 {
   status = "okay";
};

&mipi_dcphy1 {
   status = "okay";
};


&mipi2_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi2_csi2_input: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&csidphy0_out>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi2_csi2_output: endpoint@0 {
            reg = <0>;

            remote-endpoint = <&cif_mipi_in2>;
         };
      };
   };
};


&rkcif {
   status = "okay";
};

&rkcif_mipi_lvds2 {
   status = "okay";

   port {
      cif_mipi_in2: endpoint {
         remote-endpoint = <&mipi2_csi2_output>;
      };
   };

};

&rkcif_mmu {
   status = "okay";
};
```

<!-- source: CN V2.7 p69; unit 427 -->

<!-- source: CN V2.7 p70; unit 428 -->

<!-- source: CN V2.7 p71; unit 429 -->

<!-- source: CN V2.7 p71; unit 430 -->

#### 6.3.4 Conversion HDMI2DSI {#634-hdmi2dsi-conversion}

<!-- source: CN V2.7 p71; unit 431 -->

##### 6.3.4.1 RK628D {#6341-rk628d}

<!-- source: CN V2.7 p71; unit 432 -->

Pour RK628D HDMI-to-MIPI-CSI, la conversion de l'espace de couleur ou l'échantillonnage en haut/en bas peut introduire de petites déviations de détails de couleur. HDMI-to-MIPI-DSI est une alternative : l'hôte reçoit directement RGB888 et l'application le convertit avec rgb2yuv. Remarque:

<!-- source: CN V2.7 p71; unit 433 -->

Résolution maximale : 1080P60.

<!-- source: CN V2.7 p71; unit 434 -->

APs listés comme support de la réception MIPI DSI: RK1109, RK1126, RK3566, RK3568, RK3588, RK3562 et RK3576 (orthographes des sources conservées).

<!-- source: CN V2.7 p71; unit 435 -->

Les AP antérieures telles que RK3288, RK3326, RK3368 et RK3399 ne prennent pas en charge la réception MIPI DSI.

<!-- source: CN V2.7 p71; unit 436 -->

CSI et DSI partagent un code compatible et se distinguent par la compatibilité DTS :

<!-- source: CN V2.7 p71; unit 437 -->

CSI : compatible = "rockchip,rk628-csi-v4l2" ;

<!-- source: CN V2.7 p71; unit 438 -->

DSI : compatible = "rockchip,rk628-dsi-v4l2" ;

<!-- source: CN V2.7 p71; unit 439 -->

Exemple RK3568 :

<!-- source: CN V2.7 p71; unit 440 -->

```text
&i2c2 {
   status = "okay";
   pinctrl-names = "default";

   pinctrl-0 = <&i2c2m1_xfer>;

   rk628_csi: rk628_csi@32 {
      compatible = "rockchip,rk628-dsi-v4l2";
      reg = <0x50>;

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;

      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
            remote-endpoint = <&hdmi2mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };
   };

};

&mipi_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi_csi2_input: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&csidphy_out>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi_csi2_output: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&cif_mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };
   };
};

&rkcif {
   status = "okay";
};


&rkcif_mipi_lvds {
   status = "okay";
   port {
      cif_mipi_in: endpoint {

         remote-endpoint = <&mipi_csi2_output>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&rkcif_mmu {
   status = "okay";
};

&csi2_dphy_hw {
   status = "okay";

};

&csi2_dphy0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         hdmi2mipi_in: endpoint@0 {
           reg = <1>;
           remote-endpoint = <&rk628_out>;
           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy_out: endpoint@0 {

           reg = <0>;
           remote-endpoint = <&mipi_csi2_input>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p72; unit 441 -->

<!-- source: CN V2.7 p73; unit 442 -->

<!-- source: CN V2.7 p73; unit 443 -->

Pour un hôte RK3568 avec un code plus ancien, CIF a besoin du commit suivant pour recevoir RGB888 :

<!-- source: CN V2.7 p73; unit 444 -->

Les pilotes RK3588 kernel-5.10 supportent RGB888 par défaut.

<!-- source: CN V2.7 p73; unit 445 -->

```text
From e925e385a41a857e8e50020b5df9a2d41b166d83 Mon Sep 17 00:00:00 2001
From: Zefa Chen <zefa.chen@rock-chips.com>
Date: Thu, 02 Sep 2021 15:07:13 +0800

Subject: [PATCH] media: rockchip: cif fix errors in rgb24 data format
Signed-off-by: Zefa Chen <zefa.chen@rock-chips.com>
Change-Id: I0766997860f06dc25e604c2ea8425049a987fdc5

---

diff --git a/drivers/media/platform/rockchip/cif/capture.c b/drivers/media/platform/rockchip/cif/capture.c
index 6c0aa7d..36bd2c9 100644
--- a/drivers/media/platform/rockchip/cif/capture.c
+++ b/drivers/media/platform/rockchip/cif/capture.c
@@ -1785,13 +1785,11 @@
     * needs aligned with :ALIGN(bits_per_pixel * width * 2, 8), to optimize
reading and
     * writing of ddr, aliged with 256
     */

-   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact) {
+   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact &&
+      fmt->csi_fmt_val != CSI_WRDDR_TYPE_RGB888) {
       channel->virtual_width = ALIGN(channel->width * fmt->raw_bpp / 8, 256);
    } else {
-      if (fmt->fmt_type == CIF_FMT_TYPE_RAW && fmt->csi_fmt_val !=
CSI_WRDDR_TYPE_RAW8)
-         channel->virtual_width = ALIGN(channel->width * 2, 8);
-      else
-         channel->virtual_width = ALIGN(channel->width * fmt->bpp[0] / 8, 8);
+      channel->virtual_width = ALIGN(channel->width * fmt->bpp[0] / 8, 8);
    }


    if (channel->fmt_val == CSI_WRDDR_TYPE_RGB888)
@@ -3240,7 +3238,8 @@

       if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact &&
          (dev->active_sensor->mbus.type == V4L2_MBUS_CSI2 ||
-         dev->active_sensor->mbus.type == V4L2_MBUS_CCP2)) {
+         dev->active_sensor->mbus.type == V4L2_MBUS_CCP2) &&
+         fmt->csi_fmt_val != CSI_WRDDR_TYPE_RGB888) {
          bpl = ALIGN(width * fmt->raw_bpp / 8, 256);
       } else {
          bpp = rkcif_align_bits_per_pixel(stream, fmt, i);
@@ -4659,13 +4658,11 @@

     * needs aligned with :ALIGN(bits_per_pixel * width * 2, 8), to optimize
reading and
     * writing of ddr, aliged with 256
     */
-   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact) {
+   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact &&
+      fmt->csi_fmt_val != CSI_WRDDR_TYPE_RGB888) {
       *crop_vwidth = ALIGN(raw_width * fmt->raw_bpp / 8, 256);
    } else {
-      if (fmt->fmt_type == CIF_FMT_TYPE_RAW)
-         *crop_vwidth = ALIGN(raw_width * 2, 8);
-      else
-         *crop_vwidth = ALIGN(raw_width * fmt->bpp[0] / 8, 8);

+      *crop_vwidth = ALIGN(raw_width * fmt->bpp[0] / 8, 8);
    }
if (channel->fmt_val == CSI_WRDDR_TYPE_RGB888)
```

<!-- source: CN V2.7 p74; unit 446 -->

<!-- source: CN V2.7 p75; unit 447 -->

<!-- source: CN V2.7 p75; unit 448 -->

rk628-dsi affiche le mode de commande par défaut; la réception CIF doit également utiliser le mode de commande. Modifier comme suit:

<!-- source: CN V2.7 p75; unit 449 -->

```text
diff --git a/drivers/media/platform/rockchip/cif/capture.c b/drivers/media/platform/rockchip/cif/capture.c

index 36bd2c99c707..fc4181daed2c 100644
--- a/drivers/media/platform/rockchip/cif/capture.c
+++ b/drivers/media/platform/rockchip/cif/capture.c
@@ -1753,7 +1753,7 @@ static int rkcif_csi_channel_init(struct rkcif_stream
*stream,

      channel->fmt_val = stream->cif_fmt_out->csi_fmt_val;

-     channel->cmd_mode_en = 0; /* default use DSI Video Mode */
+     channel->cmd_mode_en = 1; /* default use DSI Video Mode */

      if (stream->crop_enable) {
           channel->crop_en = 1;
```

<!-- source: CN V2.7 p75; unit 450 -->

Connexion au cadre de la caméra

<!-- source: CN V2.7 p75; unit 451 -->

Les hôtes RK356X peuvent utiliser uniquement le cadre de la caméra, qui ne peut pas envoyer RGB directement à l'affichage. Ajouter la bibliothèque rgb2yuv.

<!-- source: CN V2.7 p75; unit 452 -->

Ajouter la bibliothèque rgb2yuv suivante à CameraHal. Pour Android 11-R9 SDK code, appliquer directement rk356x_HAL3_support_rgb2yuv_patch.rar.

<!-- source: CN V2.7 p75; unit 453 -->

Pour R10 ou R11, effectuez d'abord la modification suivante sous hardware/rockchip/camera, puis appliquez le patch ci-dessus.

<!-- source: CN V2.7 p75; unit 454 -->

```text
diff --git a/psl/rkisp2/RKISP2GraphConfig.cpp b/psl/rkisp2/RKISP2GraphConfig.cpp
index 2a5fa5a..3d2409c 100755
--- a/psl/rkisp2/RKISP2GraphConfig.cpp

+++ b/psl/rkisp2/RKISP2GraphConfig.cpp
@@ -76,6 +76,7 @@ const string MEDIACTL_POSTVIEWNAME = "postview";

 const string MEDIACTL_STATNAME = "rkisp1-statistics";
 const string MEDIACTL_VIDEONAME_CIF = "stream_cif_dvp_id0";
+const string MEDIACTL_VIDEONAME_CIF_MIPI_ID0 = "stream_cif_mipi_id0";

 RKISP2GraphConfig::RKISP2GraphConfig() :
      mManager(nullptr),
@@ -2620,6 +2621,13 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
            addLinkParams("rkisp-isp-subdev", 2, "rkisp_mainpath", 0, 1,

MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
            addLinkParams("rkisp-isp-subdev", 2, "rkisp_selfpath", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
         }
+     } else if(mipName2.find("mipi") != std::string::npos) {
+        addLinkParams(mipName, mipSrcPad, mipName2, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 1, "stream_cif_mipi_id0", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 2, "stream_cif_mipi_id1", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 3, "stream_cif_mipi_id2", 0, 1,

MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 4, "stream_cif_mipi_id3", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        mSensorLinkedToCIF = true;
      } else {
         addLinkParams(mipName, mipSrcPad, csiName, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
         addLinkParams(csiName, csiSrcPad, IspName, ispSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
@@ -2628,6 +2636,12 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
         addLinkParams(csiName, 5, "rkisp_rawwr3", 0, 1,

MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
      }
   }
+  if(mSensorLinkedToCIF){
+     addImguVideoNode(IMGU_NODE_VIDEO, MEDIACTL_VIDEONAME_CIF_MIPI_ID0,
mediaCtlConfig);
+     addFormatParams(MEDIACTL_VIDEONAME_CIF_MIPI_ID0, mCurSensorFormat.width,
mCurSensorFormat.height,
+           0, V4L2_PIX_FMT_NV12, 0, 0, mediaCtlConfig);
+     return OK;
+  }
   // isp input pad format and selection config
   addFormatParams(IspName, ispInWidth, ispInHeight, ispSinkPad, ispInFormat,

0, 0, mediaCtlConfig);
   addSelectionParams(IspName, ispInWidth, ispInHeight, 0, 0,
V4L2_SEL_TGT_CROP, ispSinkPad, mediaCtlConfig);
```

<!-- source: CN V2.7 p76; unit 455 -->

<!-- source: CN V2.7 p76; unit 456 -->

Ce correctif s'applique uniquement à RK3568+ANDROID11.

<!-- source: CN V2.7 p76; unit 457 -->

Connexion au framework TV

<!-- source: CN V2.7 p76; unit 458 -->

Avec RK3588 ou RK3576, HDMI-to-DSI peut utiliser le cadre TV pour envoyer directement RGB888 à l'affichage, sans la bibliothèque rgb2yuv. Voir l'adaptation APK ci-dessous.

<!-- source: CN V2.7 p76; unit 459 -->

##### 6.3.4.2 RK628F/H {#6342-rk628fh}

<!-- source: CN V2.7 p76; unit 460 -->

RK628F/H résout les écarts de couleurs RK628D introduits par conversion/échantillonnage à bas format.

<!-- source: CN V2.7 p76; unit 461 -->

Pour les applications exigeantes de qualité image, RK628F/H peut produire RGB888 sur DSI. Les hôtes tels que RK3588 peuvent recevoir RGB888 et l'afficher directement par le biais du téléviseur sans conversion de couleur, en préservant la qualité d'image telle que décrite dans la source. RK628F/H dispose de deux interfaces MIPI-DSI et prend également en charge la connexion double-MIPI à RK3588.

<!-- source: CN V2.7 p76; unit 462 -->

Exemple de double-MIPI RK3588 + RK628F/H :

<!-- source: CN V2.7 p76; unit 463 -->

Seul le compatible doit être remplacé par la valeur DSI.

<!-- source: CN V2.7 p76; unit 464 -->

```text
......
&i2c3 {

   status = "okay";
   clock-frequency = <400000>;
   rk628_csi: rk628_csi@50 {
      reg = <0x50>;

      compatible = "rockchip,rk628-dsi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio1>;
      interrupts = <RK_PB2 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA7 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio1 RK_PB1 GPIO_ACTIVE_HIGH>;
      plugin-det-gpios = <&gpio2 RK_PB6 GPIO_ACTIVE_LOW>;

      rockchip,camera-module-index = <0>;

      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI2";
      rockchip,camera-module-lens-name = "RK628-CSI";

      multi-dev-info {
         dev-idx-l = <2>;
         dev-idx-r = <4>;
         combine-idx = <2>;
         pixel-offset = <0>;
         dev-num = <2>;
      };

      port {

         hdmiin_out1: endpoint {
           remote-endpoint = <&hdmi_mipi2_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};
......
```

<!-- source: CN V2.7 p77; unit 465 -->

<!-- source: CN V2.7 p77; unit 466 -->

#### 6.3.5 Conversion HDMI2BT1120 {#635-hdmi2bt1120-conversion}

<!-- source: CN V2.7 p77; unit 467 -->

La configuration du chemin HDMI2BT1120 est essentiellement la même pour RK628D et RK628F/H, donc elle n'est pas répétée.

<!-- source: CN V2.7 p77; unit 468 -->

Exemple RK3568 + BT1120_V4L2:

<!-- source: CN V2.7 p77; unit 469 -->

```text
&i2c4 {
   pinctrl-names = "default";
   pinctrl-0 = <&i2c4m1_xfer>;

   clock-frequency = <400000>;
   status = "okay";

   rk628_bt1120: rk628_bt1120@50 {
      compatible = "rockchip,rk628-bt1120-v4l2";
      reg = <0x50>;
      status = "disabled";
      pinctrl-names = "default";
      pinctrl-0 = <&cif_dvp_clk &cif_dvp_bus16 &cif_dvp_bus8>;
      interrupt-parent = <&gpio2>;
      interrupts = <15 IRQ_TYPE_LEVEL_HIGH>;

      enable-gpios = <&gpio2 RK_PC0 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio2 RK_PB0 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio1 RK_PA2 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-BT1120";
      rockchip,camera-module-lens-name = "NC";
      dual-edge = <1>;

      port {
         lt8619c_out: endpoint {
           remote-endpoint = <&cif_para_in>;

           bus-width = <16>;
           pclk-sample = <1>;
         };
      };
   };
};

&rkcif_dvp {
   status = "okay";

   port {
      /* Parallel bus endpoint */
      cif_para_in: endpoint {

         remote-endpoint = <&lt8619c_out>;
      };
   };
};

&rkcif {
   status = "okay";
};

&rkcif_mmu {
   status = "okay";
};
```

<!-- source: CN V2.7 p78; unit 470 -->

<!-- source: CN V2.7 p78; unit 471 -->

### 6.4 Activation du HDCP {#64-enabling-hdcp}

<!-- source: CN V2.7 p78; unit 472 -->

RK628 HDMIRX prend en charge HDCP1.4. HDCP est désactivé par défaut ; activez-le au besoin :

<!-- source: CN V2.7 p78; unit 473 -->

1\. Activer le HDCP dans le nœud DTS RK628.

<!-- source: CN V2.7 p78; unit 474 -->

```text
           reset-gpios = <&gpio7 RK_PB4 GPIO_ACTIVE_LOW>;
           plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;

           power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
+          hdcp-enable = <1>;
```

<!-- source: CN V2.7 p79; unit 475 -->

2\. Programmez la clé HDCP RX.

<!-- source: CN V2.7 p79; unit 476 -->

Les clés HDCP doivent être achetées auprès de l'association HDCP ; Rockchip ne les fournit pas. L'original indique que les clés distinguent TX et "RK Key" et que "RK Key" est requise. Cette orthographe est en conflit avec le titre RX et est retenue comme problème source, non corrigée silencieusement.

<!-- source: CN V2.7 p79; unit 477 -->

Après avoir reçu le fichier source de clé, utilisez KeyConverter pour diviser les clés et les convertir en fichiers de programmation .skf ; suivez les instructions de l'outil.

<!-- source: CN V2.7 p79; unit 478 -->

Programmez le fichier .skf avec RKDevInfoWriteTool, qui crypte la clé. Voir les instructions de l'outil.

<!-- source: CN V2.7 p79; unit 479 -->

### 6.5 Activation du scaler {#65-enabling-the-scaler}

<!-- source: CN V2.7 p79; unit 480 -->

Certains hôtes ne peuvent pas recevoir MIPI 4K bien que RK628 HDMI IN accepte les entrées 4K. Pour afficher CSI à 1080P quelle que soit la résolution d'entrée, ajoutez cette configuration DTS :

<!-- source: CN V2.7 p79; unit 481 -->

```text
           reset-gpios = <&gpio7 RK_PB4 GPIO_ACTIVE_LOW>;
           plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
           power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;

+          scaler-en = <1>;
```

<!-- source: CN V2.7 p79; unit 482 -->

### 6.6 CSI à deux voies {#66-two-lane-csi}

<!-- source: CN V2.7 p79; unit 483 -->

CSI est par défaut à 4 voies :

<!-- source: CN V2.7 p79; unit 484 -->

```text
csi->csi_lanes_in_use = USE_4_LANES;
```

<!-- source: CN V2.7 p79; unit 485 -->

Pour 2 voies, régler csi->csi_lanes_in_use à 2.

<!-- source: CN V2.7 p79; unit 486 -->

### 6.7 MIPI continu et non continu {#67-continuous-and-non-continuous-mipi}

<!-- source: CN V2.7 p79; unit 487 -->

Pour activer le mode MIPI continu, configurez DTS :

<!-- source: CN V2.7 p79; unit 488 -->

```text
continues-clk = <1>;
```

<!-- source: CN V2.7 p79; unit 489 -->

### 6.8 Configuration double-MIPI (RK628F/H seulement) {#68-dual-mipi-configuration-rk628fh-only}

<!-- source: CN V2.7 p79; unit 490 -->

Le débit MIPI DPHY limite RK628F/H à 4K30 sur une interface MIPI. RK628F/H possède deux interfaces MIPI-CSI. Avec des hôtes tels que RK3588/RK3562 qui ont plusieurs entrées CSI, divisez la vidéo 4K60 en moitiés gauche et droite, transmettez-les sur deux liaisons MIPI-CSI à 4 voies et combinez-les en 4K60 à l'hôte.

<!-- source: CN V2.7 p79; unit 491 -->

La source indique que les hôtes tels que RK3588 combinent les images directement dans le pilote VI sans latence ou charge supplémentaire. Il s'agit d'une revendication source, pas une mesure ArmSoM.

<!-- source: CN V2.7 p80; unit 492 -->

#### 6.8.1 Mode partagé double MIPI {#681-dual-mipi-split-mode}

<!-- source: CN V2.7 p80; unit 493 -->

RK628F/H peut diviser l'image HDMIRX en deux parties gauche/droite et envoyer chacune par une interface CSI:

<!-- source: CN V2.7 p80; unit 494 -->

![Figure technique originale — EN V2.3, p72](/docs/rockchip-rk628-porting/assets/en-p72-X413.webp)

*Figure technique originale : EN V2.3, p72.*

<!-- source: CN V2.7 p80; unit 495 -->

Cela permet aux hôtes avec plusieurs interfaces MIPI, comme RK3588, de recevoir 4K60 via le double MIPI. Le flux fonctionnel est montré ci-dessous.

<!-- source: CN V2.7 p80; unit 496 -->

![Figure technique originale — EN V2.3, p72](/docs/rockchip-rk628-porting/assets/en-p72-X414.webp)

*Figure technique originale : EN V2.3, p72.*

<!-- source: CN V2.7 p80; unit 497 -->

#### 6.8.2 Configuration double MIPI {#682-dual-mipi-configuration}

<!-- source: CN V2.7 p80; unit 498 -->

La configuration suivante est effectuée par RK628F/H dual MIPI avec RK3588 pour 4K60 HDMI-IN.

<!-- source: CN V2.7 p80; unit 499 -->

Pour le débogage à double MIPI avec les SoC Rockchip, voir Rockchip_RK3588_HDMI_To_CSI_Dual_Mipi_Developer_Guide sous RKDocs/common/camera/HAL3 dans le SDK.

<!-- source: CN V2.7 p80; unit 500 -->

##### 6.8.2.1 Configuration RK628F/H {#6821-rk628fh-configuration}

<!-- source: CN V2.7 p80; unit 501 -->

Le pilote RK628F/H prend en charge le double MIPI et se positionne par défaut sur deux interfaces CSI pour 4K60 HDMI-IN. Les champs DTS multi-dev-info sont :

<!-- source: CN V2.7 p80; unit 502 -->

dev-idx-l : index de l'interface MIPI pour la moitié gauche de l'image.

<!-- source: CN V2.7 p80; unit 503 -->

dev-idx-r : index de l'interface MIPI pour la moitié droite de l'image.

<!-- source: CN V2.7 p80; unit 504 -->

combine-idx : index dans lequel les deux moitiés de l'image sont combinées ; utilisez cet index pour le chemin DTS.

<!-- source: CN V2.7 p81; unit 505 -->

pixel-offset : décalage de pixels, par défaut 0.

<!-- source: CN V2.7 p81; unit 506 -->

dev-num : nombre de périphériques MIPI à combiner.

<!-- source: CN V2.7 p81; unit 507 -->

Exemple : RK628F/H CSI0/1 connecté à RK3588 CSI0/1 RX :

<!-- source: CN V2.7 p81; unit 508 -->

```text
&i2c3 {
   status = "okay";

   clock-frequency = <400000>;

   rk628_csi: rk628_csi@50 {
      reg = <0x50>;
      compatible = "rockchip,rk628-csi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio1>;
      interrupts = <RK_PB2 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA7 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio1 RK_PB1 GPIO_ACTIVE_HIGH>;

      plugin-det-gpios = <&gpio2 RK_PB6 GPIO_ACTIVE_LOW>;
      continues-clk = <1>;

      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI2";
      rockchip,camera-module-lens-name = "RK628-CSI";

      multi-dev-info {
         dev-idx-l = <2>;
         dev-idx-r = <4>;
         combine-idx = <2>;

         pixel-offset = <0>;
         dev-num = <2>;
      };

      port {
         hdmiin_out1: endpoint {
           remote-endpoint = <&hdmi_mipi2_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p81; unit 509 -->

##### 6.8.2.2 Exigences du pilote SoC hôte {#6822-host-soc-driver-requirements}

<!-- source: CN V2.7 p81; unit 510 -->

La source liste RK3588/RK3562/RK3576 comme hôtes Rockchip supportant le double MIPI, avec la génération du noyau-5.10 et le code ultérieur requis. Le code hôte doit être suffisamment récent; mettre à jour le SDK Android 12/13 comme recommandé par la source. Mise à jour seulement du noyau-

<!-- source: CN V2.7 p81; unit 511 -->

5.10 Le pilote RK628 peut causer une défaillance de compilation si le reste du SDK est trop vieux pour supporter le double MIPI. Mettez à jour le SDK ou contactez les ingénieurs Rockchip par Redmine.

<!-- source: CN V2.7 p82; unit 512 -->

### 6.9 Capacités de réception par puce {#69-reception-capabilities-by-chip}

<!-- source: CN V2.7 p82; unit 513 -->

La capacité maximale de réception diffère selon les performances de chaque plateforme ISP/VICAP. Voir le tableau :

<!-- source: CN V2.7 p82; unit 514 -->

| Plateforme SoC | Contrôleur de récepteur | Résolution maximale prise en charge |
| --- | --- | --- |
| RK3288/RK3326/RK3368 | FAI | 1920x1080P60 |
| RK3399 | FAI | 3840x2160P30 (overclocking du FAI requis) |
| RK3566/RK3568 | vicap/fai | 3840x2160P30 (maximum 1080P60 une fois connecté au ISP) |
| RK3588/RK3562/RK3576 | vicap | 3840x2160P60 (double MIPI) |

<!-- source: CN V2.7 p82; unit 515 -->

#### 6.9.1 Configuration de l'overclocking du ISP {#691-isp-overclock-configuration}

<!-- source: CN V2.7 p82; unit 516 -->

Configurez RK3399 PLL_NPLL à 650M:

<!-- source: CN V2.7 p82; unit 517 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi
@@ -148,7 +148,7 @@

                  <50000000>, <100000000>,
                  <75000000>, <75000000>,
                  <816000000>, <816000000>,
-                 <600000000>, <200000000>,
+                 <650000000>, <200000000>,
                  <800000000>, <150000000>,
                  <75000000>, <37500000>,
                  <300000000>, <100000000>,
```

<!-- source: CN V2.7 p82; unit 518 -->

Changer la fréquence maximale de RK3399 prise en charge par les ISP à 650M:

<!-- source: CN V2.7 p82; unit 519 -->

```text
--- a/drivers/media/platform/rockchip/isp1/dev.c
+++ b/drivers/media/platform/rockchip/isp1/dev.c
@@ -757,7 +757,7 @@ static const unsigned int rk3368_isp_clk_rate[] = {


 /* isp clock adjustment table (MHz) */
 static const unsigned int rk3399_isp_clk_rate[] = {
-     300, 400, 600
+     300, 400, 650
 };

 static struct isp_irqs_data rk1808_isp_irqs[] = {
```

<!-- source: CN V2.7 p82; unit 520 -->

Pour les erreurs de ISP intermittentes RK3288, une fréquence plus élevée de ISP peut également être essayée. Habituellement, seule la fréquence la plus élevée doit rester. Ce changement est réservé au diagnostic.

<!-- source: CN V2.7 p83; unit 521 -->

```text
--- a/drivers/media/platform/rockchip/isp1/dev.c
+++ b/drivers/media/platform/rockchip/isp1/dev.c
@@ -849,7 +849,7 @@ static const unsigned int rk1808_isp_clk_rate[] = {


 /* isp clock adjustment table (MHz) */
static const unsigned int rk3288_isp_clk_rate[] = {
-     150, 384, 500, 594
+     594
 };
```

<!-- source: CN V2.7 p83; unit 522 -->

Configurez la fréquence du ISP dans le pilote du convertisseur.

<!-- source: CN V2.7 p83; unit 523 -->

```text
#define RK628_CSI_PIXEL_RATE_HIGH 600000000
...


static int rk628_csi_set_fmt(struct v4l2_subdev *sd,
           struct v4l2_subdev_pad_config *cfg,
           struct v4l2_subdev_format *format)
{
...
      if ((mode->width == 3840) && (mode->height == 2160)) {
           v4l2_dbg(1, debug, sd,
                 "%s res wxh:%dx%d, link freq:%llu, pixrate:%u\n",
                 __func__, mode->width, mode->height,
                 link_freq_menu_items[1], RK628_CSI_PIXEL_RATE_HIGH);
           __v4l2_ctrl_s_ctrl(csi->link_freq, 1);
           __v4l2_ctrl_s_ctrl_int64(csi->pixel_rate,

                 RK628_CSI_PIXEL_RATE_HIGH);
      }
...
}
```

<!-- source: CN V2.7 p83; unit 524 -->

Le pilote ISP ajoute une marge de 25 % à la fréquence configurée, et il doit donc définir un RK628_CSI_PIXEL_RATE_HIGH approprié dans le pilote.

<!-- source: CN V2.7 p83; unit 525 -->

```text
drivers/media/platform/rockchip/isp1/dev.c

static int __isp_pipeline_s_isp_clk(struct rkisp1_pipeline *p)

{
...
      ctrl = v4l2_ctrl_find(sd->ctrl_handler, V4L2_CID_PIXEL_RATE);
      if (!ctrl) {
           v4l2_warn(sd, "No pixel rate control in subdev\n");
           return -EPIPE;
      }

      /* calculate data rate */
      data_rate = v4l2_ctrl_g_ctrl_int64(ctrl) *
              dev->isp_sdev.in_fmt.bus_width;
      data_rate >>= 3;
      do_div(data_rate, 1000 * 1000);


      /* increase 25% margin */
      data_rate += data_rate >> 2;
...
}
```

<!-- source: CN V2.7 p84; unit 526 -->

<!-- source: CN V2.7 p84; unit 527 -->

#### 6.9.2 Configuration du ISP pour utiliser la mémoire CMA {#692-configuring-isp-to-use-cma-memory}

<!-- source: CN V2.7 p84; unit 528 -->

Sur certaines plateformes, la charge du système peut causer une bande passante insuffisante lors de la réception HDMI IN, ce qui entraîne des images abandonnées ou des erreurs MIPI. Exemple de journal d'erreurs :

<!-- source: CN V2.7 p84; unit 529 -->

```text
[ 228.999567] rkisp1: MIPI mis error: 0x00800000
[ 228.999925] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 228.999976] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:

CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000081] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000187] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000294] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
```

<!-- source: CN V2.7 p84; unit 530 -->

Augmenter la fréquence de DDR. Si cela ne vous aide pas, réservez la mémoire CMA pour les ISP afin d'améliorer la situation :

<!-- source: CN V2.7 p84; unit 531 -->

Réserve 128MB de CMA en rockchip_defconfig.

<!-- source: CN V2.7 p84; unit 532 -->

```text
CONFIG_CMA=y
CONFIG_CMA_SIZE_MBYTES=128
```

<!-- source: CN V2.7 p84; unit 533 -->

Désactivez le ISP IOMMU dans DTS et utilisez la mémoire CMA.

<!-- source: CN V2.7 p84; unit 534 -->

```text
&isp_mmu {
      status = "disabled";

};
```

<!-- source: CN V2.7 p84; unit 535 -->

### 6.10 Configuration EDID {#610-edid-configuration}

<!-- source: CN V2.7 p84; unit 536 -->

RK628 prend en charge la configuration EDID. Le pilote source actuel annonce des résolutions communes, notamment:

<!-- source: CN V2.7 p84; unit 537 -->

3840x2160P60, 3840x2160P30, 1920x1080P60, 1920x1080P30, 1280x720P60, 720x576P50 et 720x480P60. Pour modifier les résolutions prises en charge, modifiez EDID directement dans le pilote :

<!-- source: CN V2.7 p84; unit 538 -->

```text
static u8 rk628f_edid_init_data[] = {
   0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
   0x24, 0xD0, 0x8F, 0x62, 0x01, 0x00, 0x00, 0x00,

   0x2D, 0x21, 0x01, 0x03, 0x80, 0x78, 0x44, 0x78,
   0x0A, 0xCF, 0x74, 0xA3, 0x57, 0x4C, 0xB0, 0x23,
   0x09, 0x48, 0x4C, 0x21, 0x08, 0x00, 0x61, 0x40,
   0x01, 0x01, 0x81, 0x00, 0x95, 0x00, 0xA9, 0xC0,
   0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x08, 0xE8,
   0x00, 0x30, 0xF2, 0x70, 0x5A, 0x80, 0xB0, 0x58,
   0x8A, 0x00, 0xC4, 0x8E, 0x21, 0x00, 0x00, 0x1E,
   0x02, 0x3A, 0x80, 0x18, 0x71, 0x38, 0x2D, 0x40,
   0x58, 0x2C, 0x45, 0x00, 0xB9, 0xA8, 0x42, 0x00,
   0x00, 0x1E, 0x00, 0x00, 0x00, 0xFC, 0x00, 0x49,
   0x46, 0x50, 0x20, 0x44, 0x69, 0x73, 0x70, 0x6C,

   0x61, 0x79, 0x0A, 0x20, 0x00, 0x00, 0x00, 0xFD,
   0x00, 0x3B, 0x46, 0x1F, 0x8C, 0x3C, 0x00, 0x0A,
   0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x01, 0xA8,

   0x02, 0x03, 0x39, 0xF2, 0x4D, 0x01, 0x03, 0x12,
   0x13, 0x84, 0x22, 0x1F, 0x90, 0x5D, 0x5E, 0x5F,
   0x60, 0x61, 0x23, 0x09, 0x07, 0x07, 0x83, 0x01,
   0x00, 0x00, 0x6D, 0x03, 0x0C, 0x00, 0x10, 0x00,
   0x00, 0x44, 0x20, 0x00, 0x60, 0x03, 0x02, 0x01,
   0x67, 0xD8, 0x5D, 0xC4, 0x01, 0x78, 0xC0, 0x00,
   0xE3, 0x05, 0x03, 0x01, 0xE4, 0x0F, 0x00, 0x18,
   0x00, 0x02, 0x3A, 0x80, 0x18, 0x71, 0x38, 0x2D,

   0x40, 0x58, 0x2C, 0x45, 0x00, 0xB9, 0xA8, 0x42,
   0x00, 0x00, 0x1E, 0x08, 0xE8, 0x00, 0x30, 0xF2,
   0x70, 0x5A, 0x80, 0xB0, 0x58, 0x8A, 0x00, 0xC4,
   0x8E, 0x21, 0x00, 0x00, 0x1E, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x93,
};
```

<!-- source: CN V2.7 p85; unit 539 -->

<!-- source: CN V2.7 p85; unit 540 -->

La source recommande cet éditeur EDID (lien source historique, pas un téléchargement actuel vérifié) : http://www.quantumdata.com/support/downloads/980/release_5_05/R_980mgr_5.05_Win32.msi

<!-- source: CN V2.7 p85; unit 541 -->

### 6.11 Configuration camera3_profiles.xml {#611-camera3_profilesxml-configuration}

<!-- source: CN V2.7 p85; unit 542 -->

L'aperçu de l'appareil photo nécessite une adaptation de camera3_profiles.xml pour enregistrer le périphérique de la caméra.

<!-- source: CN V2.7 p85; unit 543 -->

camera3_profiles.xml est situé sous le répertoire SDK pour la puce correspondante:

<!-- source: CN V2.7 p85; unit 544 -->

```text
hardware/rockchip/camera/etc/camera/camera3_profiles_rk3xxx.xml
```

<!-- source: CN V2.7 p85; unit 545 -->

Les points de configuration clés suivent. Pour plus de détails, reportez-vous à la configuration du capteur SoC.

<!-- source: CN V2.7 p85; unit 546 -->

name : doit correspondre au nom du pilote, casse comprise.

<!-- source: CN V2.7 p85; unit 547 -->

moduleId: doit correspondre à l'index dans le DTS du pilote.

<!-- source: CN V2.7 p85; unit 548 -->

![Figure technique originale — EN V2.3, p78](/docs/rockchip-rk628-porting/assets/en-p78-X436.webp)

*Figure technique originale : EN V2.3, p78.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
</Profiles>
<Profiles cameraId="0" name="rk628-csi" moduleId="m00">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
```

<!-- source: CN V2.7 p86; unit 549 -->

![Figure technique originale — EN V2.3, p78](/docs/rockchip-rk628-porting/assets/en-p78-X437.webp)

*Figure technique originale : EN V2.3, p78.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
&rk628_csi {
    status = "okay";
    /*
     * If the hpd output level is inverted on the circuit,
     * the following configuration needs to be enabled.
     */
    /* hpd-output-inverted; */
    plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
    power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
    rockchip,camera-module-index = <0>;
    rockchip,camera-module-facing = "back";
    rockchip,camera-module-name = "RK628-CSI";
    rockchip,camera-module-lens-name = "NC";
```

<!-- source: CN V2.7 p86; unit 550 -->

availableStreamConfigurations/scaler.availableMinFrameDurations/scaler.availableStallDurations: spécifiez correctement les résolutions prises en charge et les intervalles minimums d'images. Ajoutez les entrées correspondantes chaque fois que le pilote ajoute une résolution.

<!-- source: CN V2.7 p86; unit 551 -->

![Figure technique originale — EN V2.3, p79](/docs/rockchip-rk628-porting/assets/en-p79-X441.webp)

*Figure technique originale : EN V2.3, p79.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
<scaler.availableStreamConfigurations value="BLOB,3840x2160,OUTPUT,
    BLOB,1920x1080,OUTPUT,
    BLOB,1280x720,OUTPUT,
    BLOB,720x576,OUTPUT,
    BLOB,720x480,OUTPUT,
    YCbCr_420_888,3840x2160,OUTPUT,
    YCbCr_420_888,1920x1080,OUTPUT,
    YCbCr_420_888,1280x720,OUTPUT,
    YCbCr_420_888,720x576,OUTPUT,
    YCbCr_420_888,720x480,OUTPUT,
    IMPLEMENTATION_DEFINED,3840x2160,OUTPUT,
    IMPLEMENTATION_DEFINED,1920x1080,OUTPUT,
    IMPLEMENTATION_DEFINED,1280x720,OUTPUT,
    IMPLEMENTATION_DEFINED,720x576,OUTPUT,
    IMPLEMENTATION_DEFINED,720x480,OUTPUT" />
<scaler.availableMinFrameDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667,
    YCbCr_420_888,3840x2160,33333333,
    YCbCr_420_888,1920x1080,16666667,
    YCbCr_420_888,1280x720,16666667,
    YCbCr_420_888,720x576,20000000,
    YCbCr_420_888,720x480,16666667,
    IMPLEMENTATION_DEFINED,3840x2160,33333333,
    IMPLEMENTATION_DEFINED,1920x1080,16666667,
    IMPLEMENTATION_DEFINED,1280x720,16666667,
    IMPLEMENTATION_DEFINED,720x576,20000000,
    IMPLEMENTATION_DEFINED,720x480,16666667"/>
<scaler.availableStallDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667"/>
```

<!-- source: CN V2.7 p87; unit 552 -->

orientation du capteur : rotation de l'image ; prend en charge 0, 90, 180 et 270.

<!-- source: CN V2.7 p87; unit 553 -->

![Figure technique originale — EN V2.3, p79](/docs/rockchip-rk628-porting/assets/en-p79-X442.webp)

*Figure technique originale : EN V2.3, p79.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
<sensor.maxAnalogSensitivity value="2400"/>
<sensor.orientation value="0"/>
<sensor.profileHueSatMapDimensions value="0,0,0"/>
```

<!-- source: CN V2.7 p87; unit 554 -->

### 6.12 Adaptation HDMI IN APK {#612-hdmi-in-apk-adaptation}

<!-- source: CN V2.7 p87; unit 555 -->

#### 6.12.1 Android 10/09/11 {#6121-android-91011}

<!-- source: CN V2.7 p87; unit 556 -->

Android 9/10/11 utilise le noyau-4.4/kernel-4.19 et le paquet patch pour tous. Seul cameraHAL3 est disponible.

<!-- source: CN V2.7 p87; unit 557 -->

##### 6.12.1.1 Obtention et création de sources APK {#61211-obtaining-and-building-apk-sources}

<!-- source: CN V2.7 p87; unit 558 -->

Les sources APK sont fournies dans ce répertoire SDK :

<!-- source: CN V2.7 p87; unit 559 -->

```text
RKDocs/common/hdmi-in/apk/rkCamera2_based_on_CameraHal3_V1.3.tar.gz
```

<!-- source: CN V2.7 p87; unit 560 -->

Copiez et extrayez les sources dans :

<!-- source: CN V2.7 p87; unit 561 -->

```text
packages/apps/
```

<!-- source: CN V2.7 p87; unit 562 -->

Pour RK3288, modifier le dispositif/rockchip/rk3288/ comme suit pour construire rkCamera2:

<!-- source: CN V2.7 p87; unit 563 -->

```text
diff --git a/device.mk b/device.mk
index 6667b5c..96f08f1 100644

--- a/device.mk
+++ b/device.mk
@@ -17,7 +17,8 @@
 PRODUCT_PACKAGES += \
   memtrack.$(TARGET_BOARD_PLATFORM) \
   WallpaperPicker \
-  Launcher3
+  Launcher3 \
+  rkCamera2

 #$_rbox_$_modify_$_zhengyang: add displayd
 PRODUCT_PACKAGES += \
```

<!-- source: CN V2.7 p87; unit 564 -->

##### 6.12.1.2 Adaptation des sources APK {#61212-adapting-apk-sources}

<!-- source: CN V2.7 p87; unit 565 -->

L'APK accède au nœud de périphérique RK628 par ioctl pour obtenir le statut et la résolution de connexion. Le noeud peut différer entre les chemins isp1/isp2/vicap. Adaptez les sources APK au nœud réel; voir les exemples de débogage-commande pour le trouver.

<!-- source: CN V2.7 p87; unit 566 -->

```text
rkCamera2/jni/native.cpp
```

<!-- source: CN V2.7 p88; unit 567 -->

![Figure technique originale — EN V2.3, p81](/docs/rockchip-rk628-porting/assets/en-p81-X452.webp)

*Figure technique originale : EN V2.3, p81.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
static void openDevice(JNIEnv *env, jobject thiz)
{
    (void)*env;
    (void)thiz;

    char video_name[64];
    memset(video_name, 0, sizeof(video_name));
    strcat(video_name, "/dev/v4l-subdev2");

    camFd = open(video_name, O_RDWR);
    if (camFd < 0) {
        LOGE("open %s failed,erro=%s",video_name,strerror(errno));
    } else {
        LOGD("open %s success,fd=%d",video_name,camFd);
    }
}
```

<!-- source: CN V2.7 p88; unit 568 -->

Code pour obtenir l'état de la connexion et la résolution :

<!-- source: CN V2.7 p88; unit 569 -->

![Figure technique originale — EN V2.3, p81](/docs/rockchip-rk628-porting/assets/en-p81-X453.webp)

*Figure technique originale : EN V2.3, p81.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
static void getDeviceFormat(int *format)
{
    struct v4l2_control control;
    memset(&control, 0, sizeof(struct v4l2_control));
    control.id = V4L2_CID_DV_RX_POWER_PRESENT;
    int err = ioctl(camFd, VIDIOC_G_CTRL, &control);
    if (err < 0) {
        LOGV("Set POWER_PRESENT failed ,%d(%s)", errno, strerror(errno));
    }

    unsigned int noSignalAndSync = 0;
    ioctl(camFd, VIDIOC_G_INPUT, &noSignalAndSync);
    LOGV("noSignalAndSync ? %s",noSignalAndSync?"YES":"NO");

    struct v4l2_dv_timings dv_timings;
    memset(&dv_timings, 0 ,sizeof(struct v4l2_dv_timings));
    err = ioctl(camFd, VIDIOC_SUBDEV_QUERY_DV_TIMINGS, &dv_timings);
    if (err < 0) {
        LOGV("Set VIDIOC_SUBDEV_QUERY_DV_TIMINGS failed ,%d(%s)", errno, strerror(errno));
    }

    format[0] = dv_timings.bt.width;
    format[1] = dv_timings.bt.height;
    format[2] = control.value && !noSignalAndSync;
}
```

<!-- source: CN V2.7 p88; unit 570 -->

Comme l'APK accède à un nœud de périphérique, la source demande de vérifier si SELinux est désactivé, en utilisant getenforce. Traitez cela comme une instruction de débogage source, et non comme une recommandation de sécurité de production :

<!-- source: CN V2.7 p88; unit 571 -->

![Figure technique originale — EN V2.3, p81](/docs/rockchip-rk628-porting/assets/en-p81-X454.webp)

*Figure technique originale : EN V2.3, p81.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
rk3288:/ # getenforce
Enforcing
rk3288:/ # setenforce 0
rk3288:/ #
rk3288:/ # getenforce
Permissive
```

<!-- source: CN V2.7 p89; unit 572 -->

##### 6.12.1.3 Préparation au débogage de l'APK {#61213-preparing-for-apk-debugging}

<!-- source: CN V2.7 p89; unit 573 -->

D'abord le débogage complet du pilote (voir Débogage du pilote). Ensuite, vérifiez l'enregistrement de la caméra dans CameraHal avec la commande ci-dessous. Si l'enregistrement est incorrect, vérifiez camera3_profiles.xml comme décrit dans sa section de configuration.

<!-- source: CN V2.7 p89; unit 574 -->

![Figure technique originale — EN V2.3, p82](/docs/rockchip-rk628-porting/assets/en-p82-X457.webp)

*Figure technique originale : EN V2.3, p82.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
rk3288:/ #
rk3288:/ # dumpsys media.camera

== Service global info: ==

Number of camera devices: 1
Number of normal camera devices: 1
    Device 0 maps to "0"
Active Camera Clients:
[]
Allowed user IDs: 0

== Camera service events log (most recent at top): ==
  04-08 11:08:31 : USER_SWITCH previous allowed user IDs: <None>, current allowed user IDs: 0
  01-18 08:50:15 : ADD device 0, reason: (Device status changed from 0 to 1)
  01-18 08:50:15 : ADD device 0, reason: (Device added)
```

<!-- source: CN V2.7 p89; unit 575 -->

#### 6.12.2 Android 12+ {#6122-android-12}

<!-- source: CN V2.7 p89; unit 576 -->

Android 12/13 utilise le noyau-5.10 et son paquet correctif de pilote correspondant. Les applications utilisent soit caméra ou TV (également appelé TIF ci-dessous). Voir Rockchip_Android12+_HDMI_TO_MIPI_Developer_Guide pour le débogage.

<!-- source: CN V2.7 p89; unit 577 -->

Android14 utilise le noyau 6.1, avec le pilote inclus dans le SDK. La source recommande le framework TV.

<!-- source: CN V2.7 p89; unit 578 -->

##### 6.12.2.1 Sources APK {#61221-apk-sources}

<!-- source: CN V2.7 p89; unit 579 -->

paquets/apps/TV/partner_support/échantillons: service TV source-data, interagissant à travers le cadre avec HAL et l'APK prévisualiser. Il fonctionne comme un service de démarrage caché, de sorte que son icône APK est cachée sur le lanceur.

<!-- source: CN V2.7 p89; unit 580 -->

matériel/rockchip/tv_input: code TVHAL, échange de commandes avec le pilote pour les événements de flux sur/hors, hotplug et de changement de résolution.

<!-- source: CN V2.7 p89; unit 581 -->

matériel/rockchip/camera: cameraHAL code implementing camera streaming, toujours capture et fonctions connexes.

<!-- source: CN V2.7 p89; unit 582 -->

fournisseur/rockchip/hardware/interfaces/hdmi : utilisé par la caméra ; écoute les changements de résolution et le hotplug et communique avec le pilote et l'APK.

<!-- source: CN V2.7 p89; unit 583 -->

paquets/apps/rkCamera2: prévisualiser APK avec deux écrans. MainActivity par défaut prévisualise via TIF et interagit avec le service source TV via framework. RockchipCamera2 prévisualise via Camera, en utilisant l'API caméra standard pour ouvrir le cameraid du noeud MIPI. Son icône de lanceur est nommée HdmiIn. Les clients le remplacent généralement par leur propre prévisualisation APK.

<!-- source: CN V2.7 p89; unit 584 -->

HDMI IN est désactivé dans le SDK par défaut. Définir la propriété suivante pour l'activer et construire les modules pertinents, y compris les APK ci-dessus:

<!-- source: CN V2.7 p89; unit 585 -->

```text
vim device/rockchip/rk3588/BoardConfig.mk
BOARD_HDMI_IN_SUPPORT := true
```

<!-- source: CN V2.7 p89; unit 586 -->

Pour le framework de caméra, activez :

<!-- source: CN V2.7 p90; unit 587 -->

```text
vim device/rockchip/rk3588/BoardConfig.mk
CAMERA_SUPPORT_HDMI := true
```

<!-- source: CN V2.7 p90; unit 588 -->

Si seulement CAMERA_SUPPORT_HDMI est configuré, sans BOARD_HDMI_IN_SUPPORT, ajouter rkCamera2 à la compilation et définir persistent.sys.hdmiinmode à 2 pour prévisualiser avec rkCamera2 à travers la caméra. Pour plus de détails, voir:

<!-- source: CN V2.7 p90; unit 589 -->

Rockchip_Developer_Guide_HDMI_RX_CN

<!-- source: CN V2.7 p90; unit 590 -->

```text
PRODUCT_PACKAGES += \
   rkCamera2
```

<!-- source: CN V2.7 p90; unit 591 -->

##### 6.12.2.2 Aperçu de l'APK {#61222-apk-preview}

<!-- source: CN V2.7 p90; unit 592 -->

L'APK prévisualise soit le chemin RK3588 HDMI RX, soit le chemin HDMI-to-MIPI-CSI; sélectionnez le chemin approprié.

<!-- source: CN V2.7 p90; unit 593 -->

Pour l'aperçu TIF, sélectionnez le chemin MIPI-CSI2 :

<!-- source: CN V2.7 p90; unit 594 -->

```text
setprop vendor.tvinput.hdmiin.type 1
```

<!-- source: CN V2.7 p90; unit 595 -->

Pour l'aperçu de la caméra, ouvrez RockchipCamera2 et assurez-vous que CAMERA_SUPPORT_HDMI est activé.

<!-- source: CN V2.7 p90; unit 596 -->

```text
setprop persist.sys.hdmiinmode 2
```

<!-- source: CN V2.7 p90; unit 597 -->

##### 6.12.2.3 Aperçu TIF par rapport à la caméra {#61223-tif-versus-camera-preview}

<!-- source: CN V2.7 p90; unit 598 -->

|  | TIF | Appareil photo |
| --- | --- | --- |
| Avantages | Faible latence | L'application peut obtenir des données de prévisualisation pour le post-traitement |
| Inconvénients | Pas de rotation d'écran, d'écran partagé ou d'image dans l'image ; l'application ne peut pas obtenir les données du tampon de prévisualisation ; les commandes de capture d'écran screencap ne sont pas prises en charge | Latence plus élevée que TIF |

<!-- source: CN V2.7 p90; unit 599 -->

### 6.13 Méthodes courantes de débogage des pilotes {#613-common-driver-debugging-methods}

<!-- source: CN V2.7 p90; unit 600 -->

Déboguer le pilote comme pour un capteur SoC. Pour plus d'informations, voir le document Redmine:

<!-- source: CN V2.7 p90; unit 601 -->

https://redmine.rock-chips.com/documents/53

<!-- source: CN V2.7 p90; unit 602 -->

#### 6.13.1 Obtention des outils de débogage {#6131-obtaining-debugging-tools}

<!-- source: CN V2.7 p90; unit 603 -->

Les données doivent être fournies par les médias et par v412-ctl. Le SDK source les copie automatiquement dans le firmware pendant la construction; leur répertoire SDK est:

<!-- source: CN V2.7 p90; unit 604 -->

```text
hardware/rockchip/camera/etc/tools/
```

<!-- source: CN V2.7 p90; unit 605 -->

Pour les anciennes versions du SDK, obtenez-les auprès de Redmine :

<!-- source: CN V2.7 p91; unit 606 -->

https://redmine.rock-chips.com/documents/104

<!-- source: CN V2.7 p91; unit 607 -->

Utilisez adb push pour copier media-ctl et v4l2-ctl dans /vendor/bin/ sur l'appareil.

<!-- source: CN V2.7 p91; unit 608 -->

#### 6.13.2 Exemples de commandes de débogage {#6132-debugging-command-examples}

<!-- source: CN V2.7 p91; unit 609 -->

Cet exemple utilise RK3288 + RK628 recevant 1920x1080P. Adaptez-le au système réel. Entrez les commandes suivantes dans l'ordre; sauter une configuration antérieure peut empêcher le fonctionnement.

<!-- source: CN V2.7 p91; unit 610 -->

Inspecter la topologie des liens :

<!-- source: CN V2.7 p91; unit 611 -->

Exécutez la commande pour inspecter la topologie du nœud multimédia. Selon la plateforme et les connexions, le nœud peut être /dev/media0 ou /dev/media1.

<!-- source: CN V2.7 p91; unit 612 -->

```text
media-ctl -d /dev/media0 –p
```

<!-- source: CN V2.7 p91; unit 613 -->

Dans l'extrait RK628, le périphérique est /dev/v4l-subdev2 et la résolution HDMI IN détectée est 1920x1080.

<!-- source: CN V2.7 p91; unit 614 -->

```text
...
- entity 8: m00_b_rk628-csi rk628-csi (1 pad, 1 link)
         type V4L2 subdev subtype Sensor

         device node name /dev/v4l-subdev2
      pad0: Source
           [fmt:UYVY2X8/1920x1080]
           -> "rockchip-mipi-dphy-rx":0 [ENABLED]
...
```

<!-- source: CN V2.7 p91; unit 615 -->

Configurer les liens :

<!-- source: CN V2.7 p91; unit 616 -->

Les liens sont connectés par défaut après la réinitialisation/démarrage. L’ouverture et la fermeture de HDMI IN APK les déconnectent. Reconnectez-vous uniquement si la topologie ne dispose pas de [ENABLED].

<!-- source: CN V2.7 p91; unit 617 -->

```text
media-ctl -d /dev/media0 -l \
'"m00_b_rk628-csi rk628-csi":0->"rockchip-mipi-dphy-rx":0 [1]'

media-ctl -d /dev/media0 -l \
'"rockchip-mipi-dphy-rx":1->"rkisp1-isp-subdev":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-input-params":0->"rkisp1-isp-subdev":1 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_mainpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_selfpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":3->"rkisp1-statistics":0 [1]'
```

<!-- source: CN V2.7 p91; unit 618 -->

Configurer la résolution :

<!-- source: CN V2.7 p91; unit 619 -->

```text
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":0[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \

--set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/1920x1080]'
```

<!-- source: CN V2.7 p92; unit 620 -->

Capturez le flux d'images :

<!-- source: CN V2.7 p92; unit 621 -->

Inspectez les résultats de la configuration :

<!-- source: CN V2.7 p92; unit 622 -->

```text
media-ctl -d /dev/media0 –p
```

<!-- source: CN V2.7 p92; unit 623 -->

Capturez le flux d'images :

<!-- source: CN V2.7 p92; unit 624 -->

```text
v4l2-ctl --verbose -d /dev/video0 --set-fmt-
video=width=1920,height=1080,pixelformat='NV12' --stream-mmap=4
```

<!-- source: CN V2.7 p92; unit 625 -->

Capturez un fichier image YUV, récupérez-le avec adb pull et inspectez-le avec un outil tel que 7yuv :

<!-- source: CN V2.7 p92; unit 626 -->

```text
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat='NV12'
--stream-mmap=3 --stream-skip=4 --stream-to=/data/1920x1080p60_nv12.yuv --stream-
count=5 --stream-poll
```

<!-- source: CN V2.7 p92; unit 627 -->

Si les données d'image sont reçues normalement, les taux d'images sont imprimés. Exemple de journal source :

<!-- source: CN V2.7 p92; unit 628 -->

```text
VIDIOC_QUERYCAP: ok
VIDIOC_G_FMT: ok
VIDIOC_S_FMT: ok

Format Video Capture Multiplanar:
      Width/Height : 1920/1080
      Pixel Format : 'NV12'
      Field        : None
      Number of planes : 1
      Flags        :
      Colorspace   : Default
      Transfer Function : Default
      YCbCr Encoding : Default
      Quantization : Full Range
      Plane 0      :
        Bytes per Line : 1920
        Size Image : 3110400

VIDIOC_G_SELECTION: ok
VIDIOC_S_SELECTION: ok
VIDIOC_REQBUFS: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok

VIDIOC_STREAMON: ok
idx: 0 seq: 0 bytesused: 3110400 ts: 131.560377
idx: 1 seq: 1 bytesused: 3110400 ts: 131.577023 delta: 16.646 ms
idx: 2 seq: 2 bytesused: 3110400 ts: 131.593697 delta: 16.674 ms
idx: 3 seq: 3 bytesused: 3110400 ts: 131.610363 delta: 16.666 ms
idx: 0 seq: 4 bytesused: 3110400 ts: 131.627033 delta: 16.670 ms fps: 60.01
idx: 1 seq: 5 bytesused: 3110400 ts: 131.643721 delta: 16.688 ms fps: 59.99
idx: 2 seq: 6 bytesused: 3110400 ts: 131.660390 delta: 16.669 ms fps: 59.99
idx: 3 seq: 7 bytesused: 3110400 ts: 131.677058 delta: 16.668 ms fps: 59.99
```

<!-- source: CN V2.7 p93; unit 629 -->

<!-- source: CN V2.7 p93; unit 630 -->

#### 6.13.3 Activation des journaux {#6133-enabling-logs}

<!-- source: CN V2.7 p93; unit 631 -->

Activer les journaux RK628 avec la commande suivante, puis collecter le journal du noyau. La source épelera la commande demsg; vérifiera la commande dmesg réelle sur la cible.

<!-- source: CN V2.7 p93; unit 632 -->

```text
echo 1 > /sys/kernel/debug/rk628/x-0050/debug //x为挂载的i2c总线，50为对应的i2c地址
echo 2 > /sys/module/rk628_csi/parameters/debug
echo 2 > /sys/module/rk628_csi_v4l2/parameters/debug //内核为linux4.4或者4.19

dmesg -n 8
```

<!-- source: CN V2.7 p93; unit 633 -->

Pour capturer les journaux de mise sous tension/démarrage, modifiez le code directement et reconstruisez/reflasher les composants du noyau :

<!-- source: CN V2.7 p93; unit 634 -->

```text
diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index c763a9558169..bd7f3effb45a 100644
--- a/drivers/media/i2c/rk628_csi_v4l2.c

+++ b/drivers/media/i2c/rk628_csi_v4l2.c
@@ -34,7 +34,7 @@
 #include <video/videomode.h>
 #include "rk628_csi.h"

-static int debug;
+static int debug = 1;
 module_param(debug, int, 0644);
 MODULE_PARM_DESC(debug, "debug level (0-3)");

diff --git a/include/media/v4l2-common.h b/include/media/v4l2-common.h
index 1cc0c5ba16b3..e74f3a85f0b8 100644
--- a/include/media/v4l2-common.h

+++ b/include/media/v4l2-common.h
@@ -75,7 +75,7 @@
 #define v4l2_dbg(level, debug, dev, fmt, arg...)   \
      do {                                          \
           if (debug >= (level))                    \
-                v4l2_printk(KERN_DEBUG, dev, fmt , ## arg); \
+                v4l2_printk(KERN_INFO, dev, fmt , ## arg); \
      } while (0)
```

<!-- source: CN V2.7 p93; unit 635 -->

#### 6.13.4 Lectures et écritures du registre {#6134-register-reads-and-writes}

<!-- source: CN V2.7 p93; unit 636 -->

Les nœuds de débogage du registre RK628 suivent. Dans cet exemple, RK628 est sur I2C3 à l'adresse 0x50:

<!-- source: CN V2.7 p93; unit 637 -->

```text
console:/ # ls /sys/kernel/debug/rk628/3-0050/registers/
adapter combtxphy csi dsi0 gpio0 gpio2 grf hdmirxphy

combrxphy cru   csi1 dsi1 gpio1 gpio3 hdmirx
```

<!-- source: CN V2.7 p93; unit 638 -->

Les nœuds de registre prennent en charge les lectures et les écritures.

<!-- source: CN V2.7 p93; unit 639 -->

Lire les registres :

<!-- source: CN V2.7 p94; unit 640 -->

```text
console:/ # cat /sys/kernel/debug/rk628/3-0050/registers/cru
rk628_cru:


0xc0000: 00001031 00000441 00800000 00000007
0xc0010: 00007f00
0xc0020: 00001028 00000441 00f5c28f 00000007
0xc0030: 00007f00
0xc0040: 00005019 00000541 0099735e 00000007
0xc0050: 00007f00
0xc0060: 00000015
0xc0080: 00008989 00000003 00000007 00004b80
0xc0090: 03355460 000080d7 00008004 0000003b
0xc00a0: 00002c00 00000000 00000000 00000000
0xc00b0: 00285f58 00010008 00010008 00000103
0xc00c0: 00000300 00000703 0000000b 00000008

0xc00d0: 0001000a 00000b07
0xc0180: 00000000 00000000 00000000 00000000
0xc0190: 00000000 00000000
0xc0200: 00000000 00000000 00000000 00000000
0xc0210: 00000000
```

<!-- source: CN V2.7 p94; unit 641 -->

Écrire des registres :

<!-- source: CN V2.7 p94; unit 642 -->

```text
rk3288:/ # echo 0x000 0xffffffff > /sys/kernel/debug/rk628/3-0050/registers/grf
```

<!-- source: CN V2.7 p94; unit 643 -->

#### 6.13.5 Lecture de l'état HDMI-RX {#6135-reading-hdmi-rx-status}

<!-- source: CN V2.7 p94; unit 644 -->

Lisez les informations HDMI-RX, notamment la résolution, l'état de verrouillage, l'état de branchement/débranchement et le format de couleur, avec :

<!-- source: CN V2.7 p94; unit 645 -->

```text
console:/ # cat /sys/kernel/debug/rk628/3-0050/hdmirx/status
status: plugin

Clk-Ch:Lock Ch0:Lock   Ch1:Lock    Ch2:Lock
Color Format: RGB
Timing: 1920x1080p60 (2200x1125)   hfp:88 hs:45 hbp:147 vfp:4
vs:5 vbp:36
Pixel Clk: 148500000
Mode: HDMI
Color Depth: 8 bit
Color Range: Limited
Color Space: RGB
```

<!-- source: CN V2.7 p94; unit 646 -->

#### 6.13.6 Sortie de modèle {#6136-pattern-output}

<!-- source: CN V2.7 p94; unit 647 -->

RK628 prend en charge la sortie de la barre de couleur scalper. Commandes :

<!-- source: CN V2.7 p94; unit 648 -->

```text
echo 1 > /sys/kernel/debug/rk628/3-0050/scaler_color_bar

//pattern 模式选择

echo 2 > /sys/kernel/debug/rk628/3-0050/scaler_color_bar
```

<!-- source: CN V2.7 p95; unit 649 -->

### 6.14 Module audio {#614-audio-module}

<!-- source: CN V2.7 p95; unit 650 -->

L'audio peut être configuré comme sortie ou entrée selon que HDMIRX ou HDMITX est utilisé. Avec HDMIRX, l'audio HDMI reçu est décompté et sorti par I2S. Avec HDMITX, RK628D I2S reçoit une entrée audio, qui est empaquetée et transmise par HDMITX. Les deux configurations suivent :

<!-- source: CN V2.7 p95; unit 651 -->

#### 6.14.1 HDMIRX {#6141-hdmirx}

<!-- source: CN V2.7 p95; unit 652 -->

HDMIRX initialise normalement l'audio lorsque le pilote charge, ne nécessitant aucune configuration supplémentaire. Lorsque l'émetteur HDMI lit l'audio, RK628 le sort par I2S et doit être le maître. RK628 I2S peut se connecter directement à un DAC ou SoC compatible I2S. Format I2S :

<!-- source: CN V2.7 p95; unit 653 -->

![Figure technique originale — EN V2.3, p86](/docs/rockchip-rk628-porting/assets/en-p86-X477.webp)

*Figure technique originale : EN V2.3, p86.*

<!-- source: CN V2.7 p95; unit 654 -->

Lorsqu'il est connecté à un SoC, RK628 I2S n'a pas besoin d'une configuration supplémentaire; utilisez dummy_codec pour créer une carte son pour le système:

<!-- source: CN V2.7 p95; unit 655 -->

```text
rk628_dc: rk628-dc {
      compatible = "rockchip,dummy-codec";
      #sound-dai-cells = <0>;

};

hdmiin-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";
      simple-audio-card,name = "rockchip,hdmiin";
      simple-audio-card,bitclock-master = <&dailink0_master>;
      simple-audio-card,frame-master = <&dailink0_master>;
      status = "okay";
      simple-audio-card,cpu {
                 sound-dai = <&i2s0>;
      };

      dailink0_master: simple-audio-card,codec {
                 sound-dai = <&rk628_dc>;
      };
};
```

<!-- source: CN V2.7 p95; unit 656 -->

Avec un DAC, la configuration de la carte sonore ci-dessus est inutile ; le DAC produit directement une sortie analogique. La plupart des CAD nécessitent des CMA, que RK628 n'a pas réservé. La solution de rechange utilise GPIO1_A0 (H7) comme TEST_CLKO pour produire une horloge 128FS. La source signale la compatibilité avec de nombreux DAC et les tests avec CS4344 et ES7144; ce ne sont pas des tests ArmSoM. Pour activer MCLK sur GPIO1_A0, appelez l'interface d'initialisation suivante, en choisissant le pilote approprié pour le projet :

<!-- source: CN V2.7 p95; unit 657 -->

```text
--- a/drivers/media/i2c/rk628/rk628_hdmirx.h
+++ b/drivers/media/i2c/rk628/rk628_hdmirx.h
@@ -392,5 +392,5 @@ bool rk628_audio_ctsnints_enabled(HAUDINFO info);
 void rk628_csi_isr_ctsn(HAUDINFO info, u32 pdec_ints);

 void rk628_csi_isr_fifoints(HAUDINFO info, u32 fifo_ints);
 int rk628_is_avi_ready(struct rk628 *rk628, bool avi_rcv_rdy);
+void rk628_hdmirx_audio_set_mclk_output(HAUDINFO info);

--- a/drivers/media/i2c/rk628/rk628_csi.c
+++ b/drivers/media/i2c/rk628/rk628_csi.c
@@ -957,6 +957,9 @@ static void rk628_csi_initial_setup(struct rk628_csi *csi)
 {
      struct v4l2_subdev_edid def_edid;

+     //enable rk628 mclk
+     rk628_hdmirx_audio_set_mclk_output(csi->audio_info);


--- a/drivers/media/i2c/rk628/rk628_csi_v4l2.c
+++ b/drivers/media/i2c/rk628/rk628_csi_v4l2.c
@@ -1096,6 +1096,9 @@ static void rk628_csi_initial_setup(struct v4l2_subdev *sd)
      struct rk628_csi *csi = to_csi(sd);
      struct v4l2_subdev_edid def_edid;

+     //enable rk628 mclk
+     rk628_hdmirx_audio_set_mclk_output(csi->audio_info);
```

<!-- source: CN V2.7 p96; unit 658 -->

<!-- source: CN V2.7 p96; unit 659 -->

Pour RK3288 EVB, la source indique que RK3288 I2S se connecte à RT5651 I2S2 et RK628 I2S se connecte également à RT5651 I2S2. Changer les routes internes RT5651 sélectionne différents chemins d'enregistrement/de lecture. Configuration DTS:

<!-- source: CN V2.7 p96; unit 660 -->

```text
hdmiin-sound {
      compatible = "rockchip,rockchip-rt5651-rk628-sound";
      rockchip,cpu = <&i2s>;

      rockchip,codec = <&rt5651>;
      status = "okay";
};
```

<!-- source: CN V2.7 p96; unit 661 -->

Par défaut, I2S sort uniquement pendant l'aperçu. Pour une sortie continue, ajoutez i2s-enable-default dans DTS.

<!-- source: CN V2.7 p96; unit 662 -->

```text
&i2c4 {
      clock-frequency = <400000>;
      status = "okay";

      rk628_csi_v4l2: rk628_csi_v4l2@50 {
           reg = <0x50>;
           compatible = "rockchip,rk628-csi-v4l2";
           ....
           i2s-enable-default;
           ....
      };
};
```

<!-- source: CN V2.7 p97; unit 663 -->

#### 6.14.2 HDMITX {#6142-hdmitx}

<!-- source: CN V2.7 p97; unit 664 -->

HDMITX ne nécessite que la configuration de la carte son HDMI. Ici, RK628 I2S se connecte à SoC I2S0:

<!-- source: CN V2.7 p97; unit 665 -->

```text
hdmi_sound: hdmi-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";

      simple-audio-card,name = "hdmi-sound";
      status = "okay";
      simple-audio-card,cpu {
           sound-dai = <&i2s0>;
      };
      simple-audio-card,codec {
           sound-dai = <&rk628_hdmi>;
      };
};
```

<!-- source: CN V2.7 p97; unit 666 -->

#### 6.14.3 Dépannage audio {#6143-audio-troubleshooting}

<!-- source: CN V2.7 p97; unit 667 -->

##### 6.14.3.1 Pas de sortie I2S {#61431-no-i2s-output}

<!-- source: CN V2.7 p97; unit 668 -->

```text
echo 0x000 0x6000220 > /sys/kernel/debug/regmap/0-0050-grf/registers //i2s 的
IOMUX

echo 0x70 0xfffff55c > /sys/kernel/debug/regmap/0-0050-grf/registers
echo 0x70 0x155c155c > /sys/kernel/debug/regmap/0-0050-grf/registers // 设置输出
```

<!-- source: CN V2.7 p97; unit 669 -->

##### 6.14.3.2 Activer la sortie v4l2_dbg {#61432-enabling-v4l2_dbg-output}

<!-- source: CN V2.7 p97; unit 670 -->

```text
diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index 5e8e3710a82f..638ac2acc472 100644

--- a/drivers/media/i2c/rk628_csi.c
+++ b/drivers/media/i2c/rk628_csi.c
@@ -34,7 +34,7 @@
 #include <video/videomode.h>
 #include "rk628_csi.h"

-static int debug;
+static int debug = 3;
 module_param(debug, int, 0644);
 MODULE_PARM_DESC(debug, "debug level (0-3)");

diff --git a/include/media/v4l2-common.h b/include/media/v4l2-common.h
index cdc87ec61e54..f159118d4a6b 100644

--- a/include/media/v4l2-common.h
+++ b/include/media/v4l2-common.h
@@ -82,7 +82,7 @@
 #define v4l2_dbg(level, debug, dev, fmt, arg...)   \
      do {                                          \
           if (debug >= (level))                    \
-                v4l2_printk(KERN_DEBUG, dev, fmt , ## arg); \
+                v4l2_printk(KERN_INFO, dev, fmt , ## arg); \
      } while (0)


 /**
```

<!-- source: CN V2.7 p98; unit 671 -->

<!-- source: CN V2.7 p98; unit 672 -->

##### 6.14.3.3 Bruit dans les enregistrements d'application {#61433-noise-in-application-recordings}

<!-- source: CN V2.7 p98; unit 673 -->

Cela peut résulter d'une inadéquation entre la fréquence d'échantillonnage de l'émetteur HDMI et la fréquence d'échantillonnage de l'enregistrement HAL.

<!-- source: CN V2.7 p98; unit 674 -->

(1) Inspectez la fréquence d’échantillonnage HDMITX.

<!-- source: CN V2.7 p98; unit 675 -->

Activer la logarithme du noyau : echo 3 > /sys/module/rk628_csi/paramètres/debug

<!-- source: CN V2.7 p98; unit 676 -->

(2) Après avoir activé les journaux, déterminez la fréquence d'échantillonnage TX à partir de la sortie suivante.

<!-- source: CN V2.7 p98; unit 677 -->

```text
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000

m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfe, single offset:0, total offset:-2
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:-2, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:

HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:0, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:0, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:

HDMI_RX_AUD_FIFO_FILLSTS1:0xfa, single offset:-2, total offset:-6
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:2, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfa, single offset:-2, total offset:-6
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:

HDMI_RX_AUD_FIFO_ISTS:0x4
```

<!-- source: CN V2.7 p99; unit 678 -->

<!-- source: CN V2.7 p99; unit 679 -->

(3) Taux d'échantillonnage d'enregistrement HAL :

<!-- source: CN V2.7 p99; unit 680 -->

```text
getprop vendor.hdmiin.audiorate
```

<!-- source: CN V2.7 p99; unit 681 -->

##### 6.14.3.4 Configuration directe d'IOMUX {#61434-setting-iomux-directly}

<!-- source: CN V2.7 p99; unit 682 -->

```text
 static void rk628_hdmirx_initial_setup(struct rk628_hdmirx *hdmirx)
 {
      struct v4l2_subdev_edid def_edid;

@@ -783,6 +937,8 @@ static void rk628_hdmirx_initial_setup(struct rk628_hdmirx
*hdmirx)

      // ddc and hpd pinctrl
      regmap_write(hdmirx->grf, GRF_GPIO1AB_SEL_CON, 0x07000700);
+     //i2s pinctrl
+     regmap_write(hdmirx->grf, GRF_GPIO0AB_SEL_CON, 0x155c155c);

      rk628_hdmirx_controller_reset(hdmirx);
```

<!-- source: CN V2.7 p99; unit 683 -->

##### 6.14.3.5 Calcul tmdsclk incorrect {#61435-incorrect-tmdsclk-calculation}

<!-- source: CN V2.7 p99; unit 684 -->

1\. Alignez le masque de bits avec l'horloge.

<!-- source: CN V2.7 p99; unit 685 -->

```text
git sholsh@rk-intel-1:~/rk-sdk/android11-rk3399/kernel$ git show
007131063748ea69facbf4bbe7aaee71c34fd921

commit 007131063748ea69facbf4bbe7aaee71c34fd921
Author: Shunhua Lan <lsh@rock-chips.com>
Date: Fri Apr 23 18:43:59 2021 +0800

   media: i2c: rk628csi: fix mask for clkrate and fs audio align to 100

   Signed-off-by: Shunhua Lan <lsh@rock-chips.com>
   Change-Id: I15b290319463f1b41e6908e54caa99ef9c6db4f4

diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index 89c4a926a985..a970bc621e0e 100644
--- a/drivers/media/i2c/rk628_csi.c
+++ b/drivers/media/i2c/rk628_csi.c

@@ -1064,7 +1064,7 @@ static void rk628_csi_delayed_work_audio(struct work_struct
*work)

      /* fout=128*fs=ftmds*N/CTS */
      regmap_read(csi->hdmirx_regmap, HDMI_RX_HDMI_CKM_RESULT, &clkrate);
-     clkrate = clkrate & 0xfff;
+     clkrate = clkrate & 0xffff;
      /* tmdsclk = (clkrate/1000) * 49500000 */
      tmdsclk = clkrate * (49500000 / 1000);
      regmap_read(csi->hdmirx_regmap, HDMI_RX_PDEC_ACR_CTS, &cts_decoded);
@@ -1073,6 +1073,8 @@ static void rk628_csi_delayed_work_audio(struct work_struct

*work)
      if (cts_decoded != 0) {
           fs_audio = div_u64((tmdsclk * n_decoded), cts_decoded);
           fs_audio = div_u64(fs_audio, 128);
+          fs_audio = div_u64(fs_audio + 50, 100);
+          fs_audio *= 100;
      }
      v4l2_dbg(2, debug, sd,
           "%s: clkrate:%d tmdsclk:%llu, n_decoded:%d, cts_decoded:%d,
fs_audio:%llu\n",
```

<!-- source: CN V2.7 p100; unit 686 -->

<!-- source: CN V2.7 p100; unit 687 -->

Journal des échecs :

<!-- source: CN V2.7 p100; unit 688 -->

```text
[67.440094] m00_b_rk628-csi rk628-csi:rk628_csi_delayed_work_audio:clkrate:1904
tmdsclk:94248000,n_decoded:6144,cts_decoded:297000,fs_audio:15232
```

<!-- source: CN V2.7 p100; unit 689 -->

Pour l'affichage 4K dans cet exemple, le tmdsclk calculé doit être de 297 M.

<!-- source: CN V2.7 p100; unit 690 -->

tmdsclk = clkrate * (49500000/1000);

<!-- source: CN V2.7 p100; unit 691 -->

1904 ---> 0x770

<!-- source: CN V2.7 p100; unit 692 -->

6000 ---> 0x1770

<!-- source: CN V2.7 p100; unit 693 -->

tmdsclk 6*49500000 = 297000000

<!-- source: CN V2.7 p100; unit 694 -->

##### 6.14.3.6 Sortie d'horloge de test GPIO {#61436-gpio-test-clock-output}

<!-- source: CN V2.7 p100; unit 695 -->

Configuration rapide :

<!-- source: CN V2.7 p100; unit 696 -->

```text
grf: gpio0 相关 iomux 切换，配置为 IO 口:
echo 0x70 0x0fff0000 > registers


gpio0 配置为输出口, 1-0051-rk628-pinctrl:
echo 0xd0008 0x00EC00EC > registers

grf，选择在哪一级拉出信号:
HDMI_RX:
echo 0x300 0x11 > registers
ASYNC_IN:
echo 0x300 0x14 > registers
ASYNC_OUT:
echo 0x300 0x15 > registers
SCALER：
echo 0x300 0x16 > registers
```

<!-- source: CN V2.7 p101; unit 697 -->

##### 6.14.3.7 Manipulation spéciale IOMUX sur RK356X {#61437-special-iomux-handling-on-rk356x}

<!-- source: CN V2.7 p101; unit 698 -->

Chaque interface RK356X I2S peut multipler plusieurs groupes de broches, nécessitant une configuration supplémentaire de GRF_IOFUNC_SEL4:

<!-- source: CN V2.7 p101; unit 699 -->

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 14 | RW | 0x0 | i2s3_iomux_sel I2S3 IO mux selection 1'b0:M0 mux solution 1'b1:M1 mux solution |
| 12 | RW | 0x0 | i2s2_iomux_sel I2S2 IO mux selection 1'b0:M0 mux solution 1'b1:M1 mux solution |
| 11:10 | RW | 0x0 | i2s1_iomux_sel I2S1 IO mux selection 2'b00:M0 mux solution 2'b01:M1 mux solution 2'b10:M2 mux solution 2'b11: Réservé |

<!-- source: CN V2.7 p101; unit 700 -->

Le pilote pinctrl configure les bits GRF correspondants selon la mclk sélectionnée. Numéro de code:

<!-- source: CN V2.7 p101; unit 701 -->

```text
static struct rockchip_mux_route_data rk3568_mux_route_data[] = {
   ....
   RK_MUXROUTE_GRF(1, RK_PA2, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1 IO

mux M0 */
   RK_MUXROUTE_GRF(3, RK_PC6, 4, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1 IO
mux M1 */
   RK_MUXROUTE_GRF(2, RK_PD0, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1 IO
mux M2 */
   RK_MUXROUTE_GRF(2, RK_PC1, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2 IO
mux M0 */
   RK_MUXROUTE_GRF(4, RK_PB6, 5, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S2 IO
mux M1 */
   RK_MUXROUTE_GRF(3, RK_PA4, 4, 0x0310, WRITE_MASK_VAL(14, 14, 0)), /* I2S3 IO
mux M0 */
   RK_MUXROUTE_GRF(4, RK_PC4, 5, 0x0310, WRITE_MASK_VAL(14, 14, 1)), /* I2S3 IO
mux M1 */

   ....
}
```

<!-- source: CN V2.7 p101; unit 702 -->

Les applications telles que RK628 qui n'ont pas besoin de mclk le laissent déconfiguré, de sorte que ces bits ne sont pas configurés. Ajouter la manipulation manuellement. Puisque I2S utilise normalement sclk, ajoutez sclk ici. La source dit qu'un SDK RK356X ultérieur comprendra ce patch; vérifier le SDK réel.

<!-- source: CN V2.7 p101; unit 703 -->

```text
diff --git a/drivers/pinctrl/pinctrl-rockchip.c b/drivers/pinctrl/pinctrl-
rockchip.c

index 871c49ef0c2a..3d10e6c2ed27 100644
--- a/drivers/pinctrl/pinctrl-rockchip.c
+++ b/drivers/pinctrl/pinctrl-rockchip.c
@@ -1046,13 +1046,26 @@ static struct rockchip_mux_route_data
rk3568_mux_route_data[] = {
      RK_MUXROUTE_GRF(2, RK_PB0, 3, 0x0310, WRITE_MASK_VAL(9, 8, 0)), /* UART9
IO mux M0 */
      RK_MUXROUTE_GRF(4, RK_PC5, 4, 0x0310, WRITE_MASK_VAL(9, 8, 1)), /* UART9
IO mux M1 */
      RK_MUXROUTE_GRF(4, RK_PA4, 4, 0x0310, WRITE_MASK_VAL(9, 8, 2)), /* UART9

IO mux M2 */
+
      RK_MUXROUTE_GRF(1, RK_PA2, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1
IO mux M0 */
      RK_MUXROUTE_GRF(3, RK_PC6, 4, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1
IO mux M1 */
      RK_MUXROUTE_GRF(2, RK_PD0, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1
IO mux M2 */
+     RK_MUXROUTE_GRF(1, RK_PA3, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1
IO mux sclk tx M0 */
+     RK_MUXROUTE_GRF(1, RK_PA4, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1
IO mux sclk rx M0 */

+     RK_MUXROUTE_GRF(3, RK_PC7, 4, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1
IO mux sclk tx M1 */
+     RK_MUXROUTE_GRF(4, RK_PA6, 5, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1
IO mux sclk rx M1 */
+     RK_MUXROUTE_GRF(2, RK_PD1, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1
IO mux sclk tx M2 */
+     RK_MUXROUTE_GRF(3, RK_PC3, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1
IO mux sclk rx M2 */
      RK_MUXROUTE_GRF(2, RK_PC1, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2
IO mux M0 */
      RK_MUXROUTE_GRF(4, RK_PB6, 5, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S2
IO mux M1 */
+     RK_MUXROUTE_GRF(2, RK_PC2, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2

IO mux sclk tx M0 */
+     RK_MUXROUTE_GRF(2, RK_PB7, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2
IO mux sclk rx M0 */
+     RK_MUXROUTE_GRF(4, RK_PB7, 4, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S1
IO mux sclk tx M1 */
+     RK_MUXROUTE_GRF(4, RK_PC1, 5, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S1
IO mux sclk rx M1 */
      RK_MUXROUTE_GRF(3, RK_PA2, 4, 0x0310, WRITE_MASK_VAL(14, 14, 0)), /* I2S3
IO mux M0 */
      RK_MUXROUTE_GRF(4, RK_PC2, 5, 0x0310, WRITE_MASK_VAL(14, 14, 1)), /* I2S3
IO mux M1 */
+     RK_MUXROUTE_GRF(3, RK_PA3, 4, 0x0310, WRITE_MASK_VAL(14, 14, 0)), /* I2S3

IO mux sclk M0 */
+     RK_MUXROUTE_GRF(4, RK_PC3, 5, 0x0310, WRITE_MASK_VAL(14, 14, 1)), /* I2S3
IO mux sclk M1 */
      RK_MUXROUTE_GRF(1, RK_PA4, 3, 0x0314, WRITE_MASK_VAL(1, 0, 0)), /* PDM IO
mux M0 */
      RK_MUXROUTE_GRF(1, RK_PA6, 3, 0x0314, WRITE_MASK_VAL(1, 0, 0)), /* PDM IO
mux M0 */
      RK_MUXROUTE_GRF(3, RK_PD6, 5, 0x0314, WRITE_MASK_VAL(1, 0, 1)), /* PDM IO
mux M1 */
```

<!-- source: CN V2.7 p102; unit 704 -->

<!-- source: CN V2.7 p103; unit 705 -->

##### 6.14.3.8 Manipulation spéciale de la KLRC sur RK3399 {#61438-special-lrck-handling-on-rk3399}

<!-- source: CN V2.7 p103; unit 706 -->

Un réglage de direction incorrect peut empêcher toute réception des données après l'ouverture de la carte son. Le log typique suit; adaptez les chemins de nœuds au dispositif:

<!-- source: CN V2.7 p103; unit 707 -->

```text
console:/ # cat /proc/asound/cards
 0 [rockchiphdmi ]: rockchip_hdmi - rockchip,hdmi
                rockchip,hdmi

 1 [rockchiphdmiin ]: rockchip_hdmiin - rockchip,hdmiin
                rockchip,hdmiin

console:/ # cat /proc/asound/card1/pcm0c/sub0/status
state: RUNNING
owner_pid : 1415
trigger_time: 1632716135.151992694
tstamp   : 0.000000000
delay    : 0
avail    : 0
avail_max : 0
-----

hw_ptr   : 0
appl_ptr : 0
```

<!-- source: CN V2.7 p103; unit 708 -->

Le résultat normal devrait ressembler à :

<!-- source: CN V2.7 p103; unit 709 -->

```text
console:/ # cat /proc/asound/card1/pcm0c/sub0/status
state: RUNNING
owner_pid : 1421

trigger_time: 1632892868.412331044
tstamp   : 1632892881.181113577
delay    : 232
avail    : 232
avail_max : 264
-----
hw_ptr   : 543736
appl_ptr : 543504
```

<!-- source: CN V2.7 p103; unit 710 -->

RK628 est le maître et RK3399 l'esclave, donc la configuration dépend du câblage. Si LRCK_TX se connecte à RK628, configurer rockchip, clk-trcm comme suit:

<!-- source: CN V2.7 p103; unit 711 -->

```text
+&i2s0 {
+     rockchip,clk-trcm = <1>;

+     status = "okay";
+};

console:/ # io -4 0xff880008
ff880008: 18071f1f
```

<!-- source: CN V2.7 p103; unit 712 -->

Si LRCK_RX se connecte à RK628, configurer rockchip, clk-trcm comme suit:

<!-- source: CN V2.7 p104; unit 713 -->

```text
+&i2s0 {
+     rockchip,clk-trcm = <2>;
+     status = "okay";

+};
正常寄存器如下：
console:/ # io -4 0xff880008
ff880008: 28071f1f
```

<!-- source: CN V2.7 p104; unit 714 -->

Les bits I2S_CKR 29:28 sont définis comme suit:

<!-- source: CN V2.7 p104; unit 715 -->

```text
Tx and Rx Common Use
2'b00/2'b11:tx_lrck/rx_lrck are used as synchronous signal for TX
/RX respectively.

2'b01:only tx_lrck is used as synchronous signal for TX and RX.
2'b10:only rx_lrck is used as synchronous signal for TX and RX.
```

<!-- source: CN V2.7 p104; unit 716 -->

Mettre à jour le code RK628 en v15-210926 ou plus tard, puis se référer à la configuration audio de arch/arm64/boot/dts/rockchip/rk3399-evb-ind-lpddr4-rk628-hdmi2csi-v4l2-avb.dts.

<!-- source: CN V2.7 p104; unit 717 -->

##### 6.14.3.9 Mauvaise sélection de la carte son HDMI-IN {#61439-wrong-hdmi-in-sound-card-selection}

<!-- source: CN V2.7 p104; unit 718 -->

L'APK correspond aux cartes sons par nom lors de l'ouverture. Le code précoce peut correspondre au mauvais nom, empêchant la carte son HDMI-IN d'ouvrir. Exemple d'erreur :

<!-- source: CN V2.7 p104; unit 719 -->

```text
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: card0 id:rockchiphdmi
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: SPEAKER card, got
card=0,device=0

09-28 07:03:13.341 261 1386 D AudioHardwareTiny: HDMI card, got
card=0,device=0
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: SPDIF card, got
card=0,device=0
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: BT card, got card=0,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: card1 id:rockchiphdmiin
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: SPEAKER card, got
card=1,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: HDMI card, got
card=1,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: SPDIF card, got
card=1,device=0

09-28 07:03:13.342 261 1386 D AudioHardwareTiny: BT card, got card=1,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: No exist
proc/asound/card2/id, break and finish parsing
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dump out device info
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info SPEAKER card=1,
device:0
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info HDMI card=1,
device:0
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info SPDIF card=1,
device:0
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info BT card=1, device:0
```

<!-- source: CN V2.7 p104; unit 720 -->

Carte HDMI, obtenu card=1,device=0 ne correspond pas à l'appareil réel, donc la carte son ne peut pas s'ouvrir.

<!-- source: CN V2.7 p105; unit 721 -->

Appliquer le code suivant sur le patch ou mettre à jour le code RK628 à V15-210926 ou une version ultérieure.

<!-- source: CN V2.7 p105; unit 722 -->

```text
hardware/rockchip/audio
commit 1b51a62fc62e9d63850e4e5a39f1e3cff0aa9b88 (HEAD)
Author: Shunhua Lan <lsh@rock-chips.com>

Date: Tue Sep 28 17:25:44 2021 +0800

   [audio hal] use levenshtein distance for sound card matching

   Signed-off-by: Shunhua Lan <lsh@rock-chips.com>
   Change-Id: I16f1692715d710a0693ae74875b0272669a04ba2
```

<!-- source: CN V2.7 p105; unit 723 -->

#### 6.14.4 Documents audio supplémentaires {#6144-additional-audio-documents}

<!-- source: CN V2.7 p105; unit 724 -->

Pour RK628 connecté directement au SoC, voir RK628-DIRECT-TO-SOC.pdf.

<!-- source: CN V2.7 p105; unit 725 -->

Pour RK628 connecté au SoC via un codec audio, voir RK628-RT5640-AUDIO-CONFIG.pdf.

<!-- source: CN V2.7 p105; unit 726 -->

Pour les problèmes audio HDMI-IN APK, voir RK628-HDMIIN-APP-AUDIO.pdf.

<!-- source: CN V2.7 p105; unit 727 -->

Lorsqu'un autre document diffère ou entre en conflit avec ce guide source, ce guide a préséance.

<!-- source: CN V2.7 p105; unit 728 -->

### 6.15 Méthodes courantes de dépannage {#615-common-troubleshooting-methods}

<!-- source: CN V2.7 p105; unit 729 -->

#### 6.15.1 échecs de détection clk {#6151-clk-det-failures}

<!-- source: CN V2.7 p105; unit 730 -->

##### 6.15.1.1 RK628D {#61511-rk628d}

<!-- source: CN V2.7 p105; unit 731 -->

Si COMBRXPHY ne détecte aucun signal, la polarité de détection du plug-up HDMI ou la polarité HPD peuvent être erronées, empêchant la source de transmettre normalement. Vérifiez le plugin-det-gpios et hpd-output-inverted sous rk628_csi, et mesurez le HPD avec un multimètre.

<!-- source: CN V2.7 p105; unit 732 -->

Les échecs déclenchent jusqu'à 2 tentatives. Si une nouvelle tentative réussit, la source traite le signal comme d'habitude.

<!-- source: CN V2.7 p105; unit 733 -->

```text
rk628-csi-v4l2 1-0051: clk det over cnt:10, reg_0x6654:0x403f0000
rk628-csi-v4l2 1-0051: |d2_p| level detection anomaly
rk628-csi-v4l2 1-0051: clock detected failed, cfg resistance manual!

rk628-csi-v4l2 1-0051: err, clk not stable, reg_0x6630:0x87000d,
reg_0x6608:0x110100
m00_b_rk628-csi 1-0051: hdmi rxphy power on failed
```

<!-- source: CN V2.7 p105; unit 734 -->

Le log ci-dessus indique une détection anormale de tension data2_p, peut-être pas de signal ou une amplitude insuffisante.

<!-- source: CN V2.7 p105; unit 735 -->

```text
rk628-csi-v4l2 1-0051: clk det over cnt:10, reg_0x6654:0x403f0000
rk628-csi-v4l2 1-0051: Clock detection anomaly
rk628-csi-v4l2 1-0051: clock detected failed, cfg resistance manual!

rk628-csi-v4l2 1-0051: err, clk not stable, reg_0x6630:0x87000d,
reg_0x6608:0x110100
m00_b_rk628-csi 1-0051: hdmi rxphy power on failed
```

<!-- source: CN V2.7 p106; unit 736 -->

Le log ci-dessus indique une détection anormale de fréquence, éventuellement en dehors de la gamme RK628D. La source HDMIRX prend en charge ces fréquences:

<!-- source: CN V2.7 p106; unit 737 -->

```text
25175, 27000, 33750, 40000, 59400, 65000, 68250, 74250,
75000, 83500, 85500, 88750, 928125, 101000, 102250, 108000,
118800, 119000, 135000, 148500, 150000, 162000, 165000, 297000
```

<!-- source: CN V2.7 p106; unit 738 -->

#### 6.15.2 Vérification du fonctionnement normal du HDMI RX {#6152-verifying-normal-hdmi-rx-operation}

<!-- source: CN V2.7 p106; unit 739 -->

Après le verrouillage de COMBRXPHY, le contrôleur HDMI RX devrait analyser la synchronisation normalement. Les timings calculés peuvent comporter de petites erreurs, souvent une différence de 1. Se référer aux normes CEA pour les timings détaillés.

<!-- source: CN V2.7 p106; unit 740 -->

![Figure technique originale — EN V2.3, p100](/docs/rockchip-rk628-porting/assets/en-p100-X525.webp)

*Figure technique originale : EN V2.3, p100.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
m00_b_rk628-csi rk628-csi: cnt_num:1000, tmds_cnt:3000, hs_cnt:15, vs_cnt:3667, hofs:192
m00_b_rk628-csi rk628-csi: SCDC_REGS1:0xffff0f00, act:1920x1080, total:2200x1125, fps:60,
m00_b_rk628-csi rk628-csi: hfp:88, hs:45, hbp:147, vfp:4, vs:5, vbp:36, interlace:0
m00_b_rk628-csi rk628-csi: rk628_csi_s_dv_timings: 1920x1080p60.0 (2200x1125)
m00_b_rk628-csi rk628-csi: enable_stream: disable
```

<!-- source: CN V2.7 p106; unit 741 -->

#### 6.15.3 Échec de l'autorisation lors de l'ouverture du sous-développement {#6153-permission-failure-opening-subdev}

<!-- source: CN V2.7 p106; unit 742 -->

![Figure technique originale — EN V2.3, p100](/docs/rockchip-rk628-porting/assets/en-p100-X526.webp)

*Figure technique originale : EN V2.3, p100.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
D JNI     : JNI CAMERA CALL init
I HdmiInput-native: JNI OnLoad
I HdmiInput-native: Apk Version: V1.2
E HdmiInput-native: openDevice(91): open /dev/v4l-subdev2 failed,erro=Permission denied
D RockchipCamera2: remove fake pic button
D RockchipCamera2: recreateTextureview
D RockchipCamera2: textureView remove
D RockchipCamera2: onResume
```

<!-- source: CN V2.7 p106; unit 743 -->

Vérifiez si /dev/v4l-subdev* a le mode 666 comme l'exige l'exemple source. Interroger à partir du shell de l'appareil:

<!-- source: CN V2.7 p106; unit 744 -->

```text
rk3288:/ # cat /vendor/ueventd.rc | grep subdev
/dev/v4l-subdev*   0666 media   camera
```

<!-- source: CN V2.7 p106; unit 745 -->

Le SDK source inclut déjà ce commit. En cas d'absence, adapter la modification suivante sous dispositif/puce/commun/:

<!-- source: CN V2.7 p106; unit 746 -->

![Figure technique originale — EN V2.3, p100](/docs/rockchip-rk628-porting/assets/en-p100-X527.webp)

*Figure technique originale : EN V2.3, p100.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
wendingxian@ubuntu:~/rk3288_9.0_int/device/rockchip/common$ git show
commit 17112e1430b0f10a88b57c73ad19203e58f0eeff (HEAD -> mid_9.0, rk/rk/rk33/mid/9.0/develop)
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:26:48 2021 +0800

    ueventd.rockchip.rc: modify the /dev/v4l-subdev* permission to 666

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: Id4848209fd983f7e525761f19c7f0420b9fee747

diff --git a/ueventd.rockchip.rc b/ueventd.rockchip.rc
index 1914490b..52935d49 100755
--- a/ueventd.rockchip.rc
+++ b/ueventd.rockchip.rc
@@ -178,7 +178,7 @@
 /dev/ovr0                0664   system     system
 
 #for rk_isp1
-/dev/v4l-subdev*         0660   media      camera
+/dev/v4l-subdev*         0666   media      camera

 /dev/video0             0660   media      camera
 /dev/video1             0660   media      camera
```

<!-- source: CN V2.7 p107; unit 747 -->

#### 6.15.4 Signal non détecté {#6154-signal-not-detected}

<!-- source: CN V2.7 p107; unit 748 -->

Étape 1. Si la fiche/débranchement HDMI ne produit pas de journaux de consoles série RK628, la configuration GPIO det-pin est erronée.

<!-- source: CN V2.7 p107; unit 749 -->

Étape 2. Si le débranchement produit des logs mais ne le fait pas, la polarité du plugin-det-gpios est inversée. Avec un transistor inverseur, utilisez GPIO_ACTIVE_LOW. Pour vérifier les événements, changez de débogage statique int; en debug statique int = 3; dans rk628_csi_v4l2.c. Les logs corrects sont tx_5v_power_present: 1 lors de l'insertion et tx_5v_power_present: 0 lors de l'enlèvement.

<!-- source: CN V2.7 p107; unit 750 -->

Étape 3. Si un signal valide n'est jamais détecté après insertion, étudier ces cas:

<!-- source: CN V2.7 p107; unit 751 -->

Cas 1: HPD inversé. Le connecteur d'entrée HDMI doit recevoir un niveau HPD élevé pour la source à la sortie. Avec un onduleur, RK628 doit conduire bas pour produire haut au connecteur. Ajouter hpd-output-inverted; en DTS.

<!-- source: CN V2.7 p107; unit 752 -->

Cas 2 : PHY ne peut pas se verrouiller ; voir clk det dépannage.

<!-- source: CN V2.7 p107; unit 753 -->

Cas 3 : la résolution ne se verrouille pas ; HDMIRX peut détecter un débit binaire en dehors de la plage autorisée.

<!-- source: CN V2.7 p107; unit 754 -->

Case 4: verrous de résolution mais AVI ne devient pas prêt. avi_rcv_rdy devrait devenir 1 après le verrou de signal. Répété avi_rcv_rdy:0 malgré une résolution reconnue peut indiquer une broche d'interruption non configurée. Vérifiez d'abord la configuration d'interruption.

<!-- source: CN V2.7 p107; unit 755 -->

```text
rk628d 1-0050: rk628_is_avi_ready PDEC_AVI_PB:0x10000840, avi_rcv_rdy:0
rk628d 1-0050: SCDC_REGS1:0x80000f00, act:1920x1080, total:2200x1125, fps:60,

pixclk:148500000
```

<!-- source: CN V2.7 p107; unit 756 -->

La source rapporte des images fractionnées intermittentes lors de la capture sur RK3288 dans cette condition ; ce n'est pas un test ArmSoM.

<!-- source: CN V2.7 p107; unit 757 -->

#### 6.15.5 Affichage anormal {#6155-abnormal-display}

<!-- source: CN V2.7 p107; unit 758 -->

(1) Vérifiez si la source d'entrée utilise le mode DVI; RK628D ne prend pas en charge DVI. Inspecter ce journal:

<!-- source: CN V2.7 p107; unit 759 -->

```text
rk628-csi-v4l2 1-0051: DVI mode detected
```

<!-- source: CN V2.7 p107; unit 760 -->

(2) Vérifiez si la source utilise le chiffrement HDCP. Si oui, activez RK628 HDMIRX HDCP.

<!-- source: CN V2.7 p107; unit 761 -->

#### 6.15.6 Seule la moitié de l'image est affichée {#6156-only-half-the-image-is-displayed}

<!-- source: CN V2.7 p107; unit 762 -->

La cause probable est une source HDMI 4K60 connectée à un ancien hôte MIPI unique tel que RK3399, RK3568 ou RK3288. Le RK628F/H divise le 4K60 en moitiés gauche et droite, de sorte que l'hôte n'en reçoit que la moitié. Dans ce scénario, limitez l'EDID à 4K30 en utilisant l'EDID RK628D :

<!-- source: CN V2.7 p108; unit 763 -->

```text
diff --git a/drivers/media/i2c/rk628/rk628_csi_v4l2.c b/drivers/media/i2c/rk628/rk628_csi_v4l2.c
index 32182d4433605..36568f5a081e0 100644

--- a/drivers/media/i2c/rk628/rk628_csi_v4l2.c
+++ b/drivers/media/i2c/rk628/rk628_csi_v4l2.c
@@ -1347,7 +1347,7 @@ static void rk628_csi_initial_setup(struct v4l2_subdev *sd)
      def_edid.start_block = 0;
      def_edid.blocks = 2;
      if (csi->rk628->version >= RK628F_VERSION)
-          def_edid.edid = rk628f_edid_init_data;
+          def_edid.edid = edid_init_data;
      else
           def_edid.edid = edid_init_data;
      rk628_csi_s_edid(sd, &def_edid);
```

<!-- source: CN V2.7 p108; unit 764 -->

#### 6.15.7 Échecs de capture {#6157-capture-failures}

<!-- source: CN V2.7 p108; unit 765 -->

(1) Android 9.0 et versions ultérieures et Linux

<!-- source: CN V2.7 p108; unit 766 -->

Utilisez v4l2-ctl pour la capture sur Rockchip Android 9.0 et plus tard ou Linux. Premier run media-ctl -d /dev/mediaX -p. La numérotation des nœuds dépend de la plateforme. Désactiver le contrôleur CIF laisse souvent media0; RK3399 connecté à PHY1 peut utiliser media1. Comprendre la configuration de la caméra de la plate-forme. Si aucun noeud RK628 n'apparaît dans la topologie, inspecter DTS. Si les résolutions de topologie diffèrent de l'entrée, les régler de manière cohérente avec media-ctl.

<!-- source: CN V2.7 p108; unit 767 -->

Puis exécutez :

<!-- source: CN V2.7 p108; unit 768 -->

```text
v4l2-ctl -d /dev/video0 --set-fmt-
video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=3`
```

<!-- source: CN V2.7 p108; unit 769 -->

La sortie continue <<<<<<<<<< indique une capture normale, ce qui signifie généralement que le pilote fonctionne. Pour les erreurs persistantes ou intermittentes:

<!-- source: CN V2.7 p108; unit 770 -->

```text
rkisp1: MIPI mis error:
```

<!-- source: CN V2.7 p108; unit 771 -->

La cause peut être matérielle. Vérifiez les branches de trace HDMI et l'inadéquation d'impédance. Certaines cartes ajoutent des résistances série aux lignes HDMI, absentes du schéma de référence; la source utilise 0 ohms sauf si nécessaire. Les valeurs non nulles peuvent causer des erreurs intermittentes. Analysez le matériel et les signaux réels entre RK628 et l'hôte.

<!-- source: CN V2.7 p108; unit 772 -->

Un autre journal possible est :

<!-- source: CN V2.7 p108; unit 773 -->

```text
rkisp-vir0: MIPI error: overflow: 0x00000001
```

<!-- source: CN V2.7 p108; unit 774 -->

Ce journal peut se produire sur RK356X/RV11XX lorsque le ISP reçoit 4K. La source recommande un chemin RK628+VICAP ; voir la configuration VICAP dans ce guide.

<!-- source: CN V2.7 p108; unit 775 -->

SIZE_ERROR peut indiquer une résolution incorrecte, comme l'entrée 720p capturée comme 1080p. Vérifiez chaque résolution topologique et la résolution de capture v4l2-ctl. La source recommande de commencer les tests avec 1080p tout au long.

<!-- source: CN V2.7 p108; unit 776 -->

```text
rkisp1 ff910000.rkisp1: CIF_ISP_PIC_SIZE_ERROR
```

<!-- source: CN V2.7 p109; unit 777 -->

Le système interroge normalement /dev/v4l-subdev2 pour la résolution, mais media-ctl -p peut afficher /dev/v4l-subdev3 à la place :

<!-- source: CN V2.7 p109; unit 778 -->

```text
 - entity 70: m00_b_rk628-csi rk628-csi (1 pad, 1 link)
       type V4L2 subdev subtype Sensor
       device node name /dev/v4l-subdev3

pad0: Source
   [fmt:UYVY2X8/1280x720]
   -> "rockchip-csi2-dphy0":0 []
```

<!-- source: CN V2.7 p109; unit 779 -->

L'application ne peut alors pas détecter la résolution et peut imprimer CIF_ISP_PIC_SIZE_ERROR. Modifier jni/native.cpp de l'application Android comme suit:

<!-- source: CN V2.7 p109; unit 780 -->

```text
strcat(video_name, "/dev/v4l-subdev2");
```

<!-- source: CN V2.7 p109; unit 781 -->

Remplacer par :

<!-- source: CN V2.7 p109; unit 782 -->

```text
strcat(video_name, "/dev/v4l-subdev3");
```

<!-- source: CN V2.7 p109; unit 783 -->

(2) Aucune image en 4K

<!-- source: CN V2.7 p109; unit 784 -->

4K utilise des fréquences plus élevées, si mauvaise qualité de signal peut être responsable. RK3399 ISP a également besoin d'une horloge plus élevée; voir la méthode de configuration de upclocking ISP RK3399.

<!-- source: CN V2.7 p109; unit 785 -->

#### 6.15.8 L'APK ne parvient pas à s'ouvrir {#6158-apk-fails-to-open}

<!-- source: CN V2.7 p109; unit 786 -->

Le patch libéré inclut la source rkCamera2. Construisez-le dans l'arborescence système, par exemple en le plaçant à la racine et en exécutant mmm sur le répertoire APK. Les craches peuvent avoir ces causes:

<!-- source: CN V2.7 p109; unit 787 -->

(1) Bibliothèques de dépendances

<!-- source: CN V2.7 p109; unit 788 -->

L'installation uniquement de l'APK peut produire :

<!-- source: CN V2.7 p109; unit 789 -->

```text
AndroidRuntime: java.lang.UnsatisfiedLinkError: dlopen failed: library
"/system/lib64/libhdmiinput_jni.so" needed or dlopened by

"/apex/com.android.runtime/lib64/libnativeloader.so" is not accessible for
the namespace "classloader-namespace"
```

<!-- source: CN V2.7 p109; unit 790 -->

Créez-le et emballez-le dans le SDK afin que les bibliothèques de dépendances soient incluses dans l'image.

<!-- source: CN V2.7 p109; unit 791 -->

(2) Autorisations de fichiers

<!-- source: CN V2.7 p109; unit 792 -->

L'APK accède aux nœuds RK628 par l'intermédiaire de ioctl, par exemple :

<!-- source: CN V2.7 p109; unit 793 -->

```text
HdmiInput-navtive: openDevice(113): open /dev/v4l-subdev2
failed,erro=Permission denied
```

<!-- source: CN V2.7 p109; unit 794 -->

Vérifiez d’abord les autorisations des fichiers ; le correctif source définit le mode 666. Étant donné que l'APK accède aux nœuds du périphérique, la source demande également si SELinux est désactivé ; inspectez son état avec getenforce. Ceci décrit l'environnement de débogage des sources, et non une recommandation visant à affaiblir la sécurité de la production.

<!-- source: CN V2.7 p109; unit 795 -->

(3) Configuration de la couche supérieure

<!-- source: CN V2.7 p109; unit 796 -->

Configurez camera3_profiles.xml pour Android 9.0 et plus tard, ou cam_board.xml pour les versions précédentes. Inspecter le fichier dumpsys media.camera; les entrées manquantes peuvent indiquer une configuration absente:

<!-- source: CN V2.7 p110; unit 797 -->

```text
$ dumpsys media.camera

== Service global info: ==


Number of camera devices: 1
Number of normal camera devices: 1
```

<!-- source: CN V2.7 p110; unit 798 -->

(4) Crash de la bibliothèque de caméras

<!-- source: CN V2.7 p110; unit 799 -->

L'erreur suivante peut résulter d'un mauvais nom de caméra : getDataFromXmlFile retourne un nom qui ne correspond pas au pilote, causant un crash.

<!-- source: CN V2.7 p110; unit 800 -->

```text
09-29 04:43:30.673 405 405 W ServiceManagement: Waited one second for
android.hardware.camera.provider@2.4::ICameraProvider/legacy/0. Waiting

another...
09-29 04:43:31.673 405 405 W ServiceManagement: Waited one second for
android.hardware.camera.provider@2.4::ICameraProvider/legacy/0. Waiting
another...
...
09-29 04:43:31.904 1404 1404 F DEBUG : backtrace:
09-29 04:43:31.904 1404 1404 F DEBUG : #00 pc 0007214e
/vendor/lib/hw/camera.rk30board.so
(android::camera2::ChromeCameraProfiles::handleAndroidStaticMetadata(char const*,
char const**)+546)
09-29 04:43:31.904 1404 1404 F DEBUG : #01 pc 00007895 /system/lib/vndk-
28/libexpat.so (doContent+432)
09-29 04:43:31.905 1404 1404 F DEBUG : #02 pc 0000637b /system/lib/vndk-

28/libexpat.so (contentProcessor+40)
09-29 04:43:31.905 1404 1404 F DEBUG : #03 pc 00003825 /system/lib/vndk-
28/libexpat.so (XML_ParseBuffer+84)
09-29 04:43:31.905 1404 1404 F DEBUG : #04 pc 000711ad
/vendor/lib/hw/camera.rk30board.so
(android::camera2::CameraProfiles::getDataFromXmlFile()+148)
09-29 04:43:31.905 1404 1404 F DEBUG : #05 pc 00071e97
/vendor/lib/hw/camera.rk30board.so
(android::camera2::ChromeCameraProfiles::init()+86)
09-29 04:43:31.905 1404 1404 F DEBUG : #06 pc 000734c7
/vendor/lib/hw/camera.rk30board.so (android::camera2::PlatformData::init()+198)
09-29 04:43:31.905 1404 1404 F DEBUG : #07 pc 000cecb3

/vendor/lib/hw/camera.rk30board.so (initCameraHAL()+46)
...
```

<!-- source: CN V2.7 p110; unit 801 -->

Lorsque V4L2 est requis (Android 9.0 et plus tard), renommer le nom de }rk628-csi" pour }rk628-csi-v4l2" dans camera3_profiles_rk3399.xml, comme suit:

<!-- source: CN V2.7 p110; unit 802 -->

```text
hardware/rockchip/camera
--- a/etc/camera/camera3_profiles_rk3399.xml
+++ b/etc/camera/camera3_profiles_rk3399.xml

@@ -769,7 +769,7 @@

 <!-- ******************PSL specific section end
**************************************************************-->
   </Profiles>
-  <Profiles cameraId="0" name="rk628-csi" moduleId="m00">
+  <Profiles cameraId="0" name="rk628-csi-v4l2" moduleId="m00">
```

<!-- source: CN V2.7 p111; unit 803 -->

(5) Plantages de l'APK causés par les autorisations

<!-- source: CN V2.7 p111; unit 804 -->

Le journal de ce problème se présente généralement comme suit :

<!-- source: CN V2.7 p111; unit 805 -->

Lorsque V4L2 est requis (Android 9.0 et versions ultérieures), renommez rk628-csi en rk628-csi-v4l2.

<!-- source: CN V2.7 p111; unit 806 -->

```text
09-24 10:21:20.154 1552 1570 E AndroidRuntime: FATAL EXCEPTION: Thread-2
09-24 10:21:20.154 1552 1570 E AndroidRuntime: Process:

com.android.rockchip.camera2, PID: 1552
09-24 10:21:20.154 1552 1570 E AndroidRuntime: java.lang.IllegalStateException:
startRecording() called on an uninitialized AudioRecord.
09-24 10:21:20.154 1552 1570 E AndroidRuntime: at
android.media.AudioRecord.startRecording(AudioRecord.java:983)
09-24 10:21:20.154 1552 1570 E AndroidRuntime: at
com.android.rockchip.camera2.AudioStream$recordSound.run(AudioStream.java:199)
09-24 10:21:20.154 1552 1570 E AndroidRuntime: at
java.lang.Thread.run(Thread.java:764)
09-24 10:21:20.164 464 820 W ActivityManager: Force finishing activity
com.android.rockchip.camera2/.RockchipCamera2
09-24 10:21:20.183 1552 1552 D RockchipCamera2: onPause
```

<!-- source: CN V2.7 p111; unit 807 -->

Le correctif suivant peut être utilisé pour résoudre ce problème :

<!-- source: CN V2.7 p111; unit 808 -->

```text
packages/apps/rkCamera2
--- a/AndroidManifest.xml

+++ b/AndroidManifest.xml
@@ -4,7 +4,8 @@
   package="com.android.rockchip.camera2">

      <uses-permission android:name="android.permission.CAMERA" />
-     <uses-permission
android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
+     <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
/>
+     <uses-permission android:name="android.permission.RECORD_AUDIO" />
   <application
      android:allowBackup="true"
      android:icon="@mipmap/ic_launcher"

diff --git a/src/com/android/rockchip/camera2/RockchipCamera2.java b/src/com/android/rockchip/camera2/RockchipCamera2.java
index 9dc29b8..02ee104 100755
--- a/src/com/android/rockchip/camera2/RockchipCamera2.java
+++ b/src/com/android/rockchip/camera2/RockchipCamera2.java
@@ -100,9 +100,11 @@ public class RockchipCamera2 extends Activity {
      if (ActivityCompat.checkSelfPermission(this,
         Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED
         && ActivityCompat.checkSelfPermission(this,
-             Manifest.permission.WRITE_EXTERNAL_STORAGE) !=
PackageManager.PERMISSION_GRANTED) {
+             Manifest.permission.WRITE_EXTERNAL_STORAGE) !=

PackageManager.PERMISSION_GRANTED
+        && ActivityCompat.checkSelfPermission(this,
+             Manifest.permission.RECORD_AUDIO) !=
PackageManager.PERMISSION_GRANTED) {
         ActivityCompat.requestPermissions(RockchipCamera2.this,
-          new String[] { Manifest.permission.CAMERA,
Manifest.permission.WRITE_EXTERNAL_STORAGE },
+          new String[] { Manifest.permission.CAMERA,

Manifest.permission.WRITE_EXTERNAL_STORAGE, Manifest.permission.RECORD_AUDIO},
           REQUEST_CAMERA_PERMISSION);
         return;
      }
```

<!-- source: CN V2.7 p112; unit 809 -->

<!-- source: CN V2.7 p112; unit 810 -->

#### 6.15.9 DTS se connecte à rkcif, mais l'aperçu de l'APK échoue {#6159-dts-connects-to-rkcif-but-apk-preview-fails}

<!-- source: CN V2.7 p112; unit 811 -->

Sur RK356X avec Android 11 code release R10/R11, si DTS connecte RK628 à rkcif et le cadre capture fonctionne mais l'aperçu APK échoue, le code cameraHAL dans R10 et R11 peut ne pas supporter ce pipeline. R9 n'a pas ce problème selon la source. Diagnostiquez et résolvez-le comme suit:

<!-- source: CN V2.7 p112; unit 812 -->

(1) Activer le débogage cameraHAL :

<!-- source: CN V2.7 p112; unit 813 -->

```text
setprop persist.vendor.camera.hal.debug 5
```

<!-- source: CN V2.7 p112; unit 814 -->

(2) Capturer le logcat lorsque l'ouverture de l'APK échoue. Les entrées de journal pertinentes sont:

<!-- source: CN V2.7 p112; unit 815 -->

![Figure technique originale — EN V2.3, p107](/docs/rockchip-rk628-porting/assets/en-p107-X551.webp)

*Figure technique originale : EN V2.3, p107.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:rockchip-csi2-dphy0, srcPad:1, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:1, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:2, sinkName:rkisp_rawwr0, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:4, sinkName:rkisp_rawwr2, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:5, sinkName:rkisp_rawwr3, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addFormatParams, entityName:none, width:1920, height:1080, pad:0, format:0x2006:V4L2_MBUS_FMT_UYVY8_2X8, field:0
I RkCamera: <HAL> RKISP2GraphConfig: @addSelectionParams, width:1920, height:1080, left:0, top:0, target:0, pad:0, entityName:none
I RkCamera: <HAL> RKISP2GraphConfig: @addSelectionParams, width:1920, height:1080, left:0, top:0, target:0, pad:2, entityName:none
I RkCamera: <HAL> RKISP2GraphConfig: @addFormatParams, entityName:none, width:1920, height:1080, pad:2, format:0x2008:V4L2_MBUS_FMT_YUYV8_2X8, field:0
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:3, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:0, sinkName:none, sinkPad:1, enable:1, flags:1
D RkCamera: <HAL> RKISP2GraphConfig: @ isNeedPathCrop : stream ratios: 1.777778
D RkCamera: <HAL> RKISP2GraphConfig: @ isNeedPathCrop : mp_need_crop 1, sp_need_crop 0, sp_enabled 0
D RkCamera: <HAL> RKISP2GraphConfig: @ calc_crop : src_ratio:1.777778, dst_ratio:1.777778, src(1920x1080), dst(1920x1080)
I RkCamera: <HAL> RKISP2GraphConfig: @addSelectionVideoParams, width:1920, height:1080, left:0, top:0, target:0, type:1, flags:0 entityName:none
I RkCamera: <HAL> RKISP2GraphConfig: @addFormatParams, entityName:none, width:1920, height:1080, pad:0, format:0x3231564e:V4L2_PIX_FMT_NV12, field:0
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:2, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @getImguMediaCtlConfig : No need for selfPath
```

<!-- source: CN V2.7 p112; unit 816 -->

Si le journal ci-dessus apparaît, cameraHAL a configuré par défaut le pipeline correspondant à rkisp, tandis que DTS le configure à rkcif. La source épele cameraHAL comme ameraHAL ici.

<!-- source: CN V2.7 p112; unit 817 -->

(3) Résolution

<!-- source: CN V2.7 p112; unit 818 -->

Ajoutez les modifications suivantes dans hardware/rockchip/camera :

<!-- source: CN V2.7 p112; unit 819 -->

```text
diff --git a/psl/rkisp2/RKISP2GraphConfig.cpp b/psl/rkisp2/RKISP2GraphConfig.cpp
index 2a5fa5a..3d2409c 100755
--- a/psl/rkisp2/RKISP2GraphConfig.cpp

+++ b/psl/rkisp2/RKISP2GraphConfig.cpp
@@ -76,6 +76,7 @@ const string MEDIACTL_POSTVIEWNAME = "postview";

 const string MEDIACTL_STATNAME = "rkisp1-statistics";
 const string MEDIACTL_VIDEONAME_CIF = "stream_cif_dvp_id0";
+const string MEDIACTL_VIDEONAME_CIF_MIPI_ID0 = "stream_cif_mipi_id0";

 RKISP2GraphConfig::RKISP2GraphConfig() :
      mManager(nullptr),
@@ -2620,6 +2621,13 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
            addLinkParams("rkisp-isp-subdev", 2, "rkisp_mainpath", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);

            addLinkParams("rkisp-isp-subdev", 2, "rkisp_selfpath", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
         }
+     } else if(mipName2.find("mipi") != std::string::npos) {
+        addLinkParams(mipName, mipSrcPad, mipName2, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);

+        addLinkParams(mipName2, 1, "stream_cif_mipi_id0", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 2, "stream_cif_mipi_id1", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 3, "stream_cif_mipi_id2", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 4, "stream_cif_mipi_id3", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        mSensorLinkedToCIF = true;
      } else {
         addLinkParams(mipName, mipSrcPad, csiName, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);

         addLinkParams(csiName, csiSrcPad, IspName, ispSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
@@ -2628,6 +2636,12 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
         addLinkParams(csiName, 5, "rkisp_rawwr3", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
      }
   }
+  if(mSensorLinkedToCIF){
+     addImguVideoNode(IMGU_NODE_VIDEO, MEDIACTL_VIDEONAME_CIF_MIPI_ID0,
mediaCtlConfig);
+     addFormatParams(MEDIACTL_VIDEONAME_CIF_MIPI_ID0, mCurSensorFormat.width,
mCurSensorFormat.height,

+           0, V4L2_PIX_FMT_NV12, 0, 0, mediaCtlConfig);
+     return OK;
+  }
   // isp input pad format and selection config
   addFormatParams(IspName, ispInWidth, ispInHeight, ispSinkPad, ispInFormat,
0, 0, mediaCtlConfig);
   addSelectionParams(IspName, ispInWidth, ispInHeight, 0, 0,
V4L2_SEL_TGT_CROP, ispSinkPad, mediaCtlConfig);
```

<!-- source: CN V2.7 p113; unit 820 -->

<!-- source: CN V2.7 p113; unit 821 -->

#### 6.15.10 Fonctionnement des systèmes GPIO RK628 {#61510-operating-rk628-gpios}

<!-- source: CN V2.7 p113; unit 822 -->

Appelez directement l'interface GPIO au point où le contrôle GPIO est nécessaire. Cette interface inclut la sélection IOMUX, la direction GPIO et la configuration de niveau de sortie. Par exemple, les opérations suivantes configurent I2C_SDA_HDMI et I2C_SCL_HDMI comme GPIOs.

<!-- source: CN V2.7 p113; unit 823 -->

```text
rk628_gpio_direction_output(rk628, GPIO1_B1, GPIO_REG_HIGH);
rk628_gpio_direction_output(rk628, GPIO1_B2, GPIO_REG_HIGH)；
```

<!-- source: CN V2.7 p113; unit 824 -->

Pour restaurer la fonction d'origine, appelez l'interface suivante :

<!-- source: CN V2.7 p113; unit 825 -->

```text
rk628_pinctrl_set_mux(rk628, GPIO1_B1, DDCM0SDARX);
rk628_pinctrl_set_mux(rk628, GPIO1_B2, DDCM0SCLRX)；
```

<!-- source: CN V2.7 p114; unit 826 -->

#### 6.15.11 Échec de l'enregistrement de la carte son {#61511-sound-card-registration-failure}

<!-- source: CN V2.7 p114; unit 827 -->

Dans l'exemple suivant, la carte son hdmiin est introuvable après le démarrage du système :

<!-- source: CN V2.7 p114; unit 828 -->

```text
# cat /proc/asound/cards
 1 [rockchiphdmiin ]: rockchip_hdmiin - rockchip,hdmiin
                rockchip,hdmiin
```

<!-- source: CN V2.7 p114; unit 829 -->

Vérifiez d'abord si les appareils soc dai et codec dai dont dépend la carte son ont été chargés avec succès :

<!-- source: CN V2.7 p114; unit 830 -->

```text
rk3399:/ # cat /sys/kernel/debug/asoc/components
...
dummy-codec

ff8a0000.i2s
ff8a0000.i2s
ff880000.i2s
ff880000.i2s
...
rk3399:/ # cat /sys/kernel/debug/asoc/dais
...
ff8a0000.i2s
ff880000.i2s
dummy-codec
....
```

<!-- source: CN V2.7 p114; unit 831 -->

Si ces nœuds ne parviennent pas à se charger, vérifiez defconfig et DTS.

<!-- source: CN V2.7 p114; unit 832 -->

Si les deux soc dai et codec dai s'enregistrent avec succès mais que la carte son ne le fait pas, les ressources DMA peuvent être insuffisantes. La source rapporte cela particulièrement fréquemment sur RK3399. Sur les noyaux 4.19 et suivants, ajouter la propriété suivante au nœud i2s pour l'aborder :

<!-- source: CN V2.7 p114; unit 833 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399.dtsi

@@ -1788,6 +1788,7 @@
           clocks = <&cru SCLK_I2S2_8CH>, <&cru HCLK_I2S2_8CH>;
           resets = <&cru SRST_I2S2_8CH>, <&cru SRST_H_I2S2_8CH>;
           reset-names = "reset-m", "reset-h";
+          rockchip,capture-only;
           power-domains = <&power RK3399_PD_SDIOAUDIO>;
           status = "disabled";
```

<!-- source: CN V2.7 p114; unit 834 -->

## 7. Exigences communes {#7-common-requirements}

<!-- source: CN V2.7 p114; unit 835 -->

### 7.1 Configuration d'une horloge 24M RK628 fournie par une autre SoC {#71-configuring-an-rk628-24m-clock-supplied-by-another-soc}

<!-- source: CN V2.7 p114; unit 836 -->

Les exemples suivants décrivent la configuration de plusieurs SoC hôtes Rockchip. Toutes les horloges configurées dans ces exemples DTS sont supposées être activées dans le code. Si elles ne sont pas activées, l'horloge 24M sera désactivée après le démarrage, provoquant des échecs de communication I2C.

<!-- source: CN V2.7 p115; unit 837 -->

#### 7.1.1 Ajout d'une prise en charge 24M sur RK3399 {#711-adding-24m-support-on-rk3399}

<!-- source: CN V2.7 p115; unit 838 -->

(1) Faites référence à la configuration suivante dans le DTS rk628 :

<!-- source: CN V2.7 p115; unit 839 -->

```text
pinctrl-names = "default";
pinctrl-0 = <&rk628_rst>, <&clk_testout2>;
assigned-clocks = <&cru SCLK_TESTCLKOUT2>;

assigned-clock-rates = <24000000>;
clocks = <&cru SCLK_TESTCLKOUT2>;
clock-names = "soc_24M";
```

<!-- source: CN V2.7 p115; unit 840 -->

(2) Ajoutez la configuration PINCTRL pour les broches d'E/S en fonction des connexions matérielles réelles :

<!-- source: CN V2.7 p115; unit 841 -->

```text
&pinctrl {
      test {
           clk_testout2: clk_testout2 {

           rockchip,pins = <0 8 RK_FUNC_3 &pcfg_pull_none>;
      };
};
```

<!-- source: CN V2.7 p115; unit 842 -->

#### 7.1.2 Ajout d'une prise en charge 24M sur RK3288 {#712-adding-24m-support-on-rk3288}

<!-- source: CN V2.7 p115; unit 843 -->

(1) Faites référence à la configuration suivante dans le DTS rk628 :

<!-- source: CN V2.7 p115; unit 844 -->

```text
pinctrl-names = "default";
pinctrl-0 = <&test_clkout>;
assigned-clocks = <&cru SCLK_TESTOUT_SRC>;

assigned-clock-parents = <&xin24m>;
clocks = <&cru SCLK_TESTOUT>;
clock-names = "soc_24M";
```

<!-- source: CN V2.7 p115; unit 845 -->

(2) Ajoutez la configuration PINCTRL pour les broches d'E/S en fonction des connexions matérielles réelles :

<!-- source: CN V2.7 p115; unit 846 -->

```text
&pinctrl {
      test {
           test_clkout: test-clkout {

                 rockchip,pins = <0 17 RK_FUNC_1 &pcfg_pull_none>;
           };
      };
};
```

<!-- source: CN V2.7 p115; unit 847 -->

#### 7.1.3 Ajout de la prise en charge 24M sur RK356X {#713-adding-24m-support-on-rk356x}

<!-- source: CN V2.7 p115; unit 848 -->

RK356X a plusieurs broches capables de produire 24 MHz, y compris REF_CLKOUT (clk_wifi/gpio0_a0), CAM_CLKOUT1 (clk_cam1_out/gpio4_b0) et ETH_REFCLK_25M_M0 (clk_mac1_out/gpio3_b0). L'exemple suivant utilise clk_wifi.

<!-- source: CN V2.7 p115; unit 849 -->

(1) Faites référence à la configuration suivante dans le DTS rk628 :

<!-- source: CN V2.7 p115; unit 850 -->

```text

&i2c2_rk628 {
   pinctrl-names = "default";
   pinctrl-0 = <&rk628_reset &refclk_pins>;

   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clocks = <&pmucru CLK_WIFI>;
   clock-names = "soc_24M";
};

&pinctrl {
   rk628 {
      rk628_reset: rk628-reset {
         rockchip,pins = <2 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
      };
   };

};
```

<!-- source: CN V2.7 p116; unit 851 -->

<!-- source: CN V2.7 p116; unit 852 -->

(2) La configuration suivante est déjà fournie en rk3568-pinctrl.dtsi :

<!-- source: CN V2.7 p116; unit 853 -->

```text
&pinctrl {
   ......

   refclk {
      /omit-if-no-ref/
      refclk_pins: refclk-pins {
         rockchip,pins =
           /* refclk_ou */
           <0 RK_PA0 1 &pcfg_pull_none>;
      };
   };
   ......
};
```

<!-- source: CN V2.7 p116; unit 854 -->

Pour les puces Rockchip non répertoriées ici, reportez-vous à Rockchip_Develop_Guide_Gpio_Output_Clocks_CN.pdf pour la configuration d'horloge 24M.

<!-- source: CN V2.7 p116; unit 855 -->

### 7.2 Prise en charge du double RK628 {#72-dual-rk628-support}

<!-- source: CN V2.7 p116; unit 856 -->

#### 7.2.1 Support HDMI2CSI + HDMI2CSI {#721-hdmi2csi--hdmi2csi-support}

<!-- source: CN V2.7 p116; unit 857 -->

##### 7.2.1.1 Considérations importantes {#7211-important-considerations}

<!-- source: CN V2.7 p116; unit 858 -->

(1) Deux périphériques RK628 fonctionnent de la même manière qu'une configuration à double caméra. Pour que les deux périphériques RK628 fonctionnent simultanément, l'hôte doit prendre en charge deux contrôleurs ISP qui traitent deux entrées simultanément, comme sur RK3399.

<!-- source: CN V2.7 p116; unit 859 -->

<!-- source: CN V2.7 p116; unit 860 -->

(2) Dans la conception matérielle, connectez les deux périphériques RK628 à différents bus I2C, ou au même bus I2C avec différentes adresses I2C.

<!-- source: CN V2.7 p116; unit 861 -->

<!-- source: CN V2.7 p116; unit 862 -->

(3) La configuration DTS doit correspondre à la conception matérielle. La configuration DTS doit également refléter si un RK628 particulier est physiquement connecté à mipi_phy_rx0 ou mipi_phy_tx1rx1.

<!-- source: CN V2.7 p116; unit 863 -->

<!-- source: CN V2.7 p116; unit 864 -->

(4) Lorsque vous utilisez deux périphériques RK628 pour HDMI2CSI, leurs E/S de contrôle RESET et INT ne doivent pas être partagés; sinon, le fonctionnement sera anormal.

<!-- source: CN V2.7 p116; unit 865 -->

<!-- source: CN V2.7 p117; unit 866 -->

##### 7.2.1.2 Configuration DTS du noyau {#7212-kernel-dts-configuration}

<!-- source: CN V2.7 p117; unit 867 -->

L'exemple suivant configure deux périphériques RK628 sur RK3399.

<!-- source: CN V2.7 p117; unit 868 -->

(1) rk628 -> mipi_dphy_rx0 -> rkisp1_0 : le premier chemin a un indice 0 et fait face à l'arrière.

<!-- source: CN V2.7 p117; unit 869 -->

```text
&i2c1 {
   status = "okay";


   rk628_csi_v4l2: rk628_csi_v4l2@50 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;

      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
           remote-endpoint = <&hdmi2mipi_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };

};

&mipi_dphy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         hdmi2mipi_in: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&rk628_out>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;


         dphy_rx0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp0_mipi_in>;
         };
      };
   };
};

&rkisp1_0 {
   status = "okay";


   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp0_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_rx0_out>;
      };
   };
};
```

<!-- source: CN V2.7 p118; unit 870 -->

<!-- source: CN V2.7 p118; unit 871 -->

(2) rk628 -> mipi_dphy_tx1rx1 -> rkisp1_1 : le deuxième chemin a l'index 1 et est orienté vers l'avant.

<!-- source: CN V2.7 p118; unit 872 -->

```text
&i2c4 {
   status = "okay";


   rk628_csi_v4l2_1: rk628_csi_v4l2_1@50 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio3>;
      interrupts = <12 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq1>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD3 GPIO_ACTIVE_LOW>;

      plugin-det-gpios = <&gpio0 RK_PD7 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out1: endpoint {
           remote-endpoint = <&hdmi2mipi_in1>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};

&mipi_dphy_tx1rx1 {

   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         hdmi2mipi_in1: endpoint@1 {

           reg = <1>;
           remote-endpoint = <&rk628_out1>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_tx1rx1_out: endpoint@0 {
           reg = <0>;

           remote-endpoint = <&isp1_mipi_in>;
         };
      };
   };
};

&rkisp1_1 {
   status = "okay";

   port {
      #address-cells = <1>;
      #size-cells = <0>;


      isp1_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_tx1rx1_out>;
      };
   };
};
```

<!-- source: CN V2.7 p119; unit 873 -->

<!-- source: CN V2.7 p119; unit 874 -->

##### 7.2.1.3 Configuration Android {#7213-android-configuration}

<!-- source: CN V2.7 p119; unit 875 -->

(1) Notes sur la configuration camera3_profiles.xml:

<!-- source: CN V2.7 p119; unit 876 -->

moduleId doit correspondre à l'index dans DTS.

<!-- source: CN V2.7 p119; unit 877 -->

Première RK628:

<!-- source: CN V2.7 p120; unit 878 -->

![Figure technique originale — EN V2.3, p115](/docs/rockchip-rk628-porting/assets/en-p115-X581.webp)

*Figure technique originale : EN V2.3, p115.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
</Profiles>
<Profiles cameraId="0" name="rk628-csi" moduleId="m00">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
    </Supported_hardware>
```

<!-- source: CN V2.7 p120; unit 879 -->

Deuxième RK628:

<!-- source: CN V2.7 p120; unit 880 -->

![Figure technique originale — EN V2.3, p115](/docs/rockchip-rk628-porting/assets/en-p115-X582.webp)

*Figure technique originale : EN V2.3, p115.*

Transcription modifiable du texte de capture d'écran entièrement visible. Les caractères aux bords tronqués ne sont pas reconstruits ; les fragments ne sont pas nécessairement des exemples exécutables autonomes.

```text
</Profiles>
<Profiles cameraId="1" name="rk628-csi" moduleId="m01">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
    </Supported_hardware>
```

<!-- source: CN V2.7 p120; unit 881 -->

(2) Pour utiliser les deux périphériques RK628 simultanément, ajoutez le support cameraHAL en apportant les modifications suivantes dans SDK/hardware/rockchip/camera:

<!-- source: CN V2.7 p120; unit 882 -->

<!-- source: CN V2.7 p120; unit 883 -->

```text
diff --git a/common/platformdata/PlatformData.cpp b/common/platformdata/PlatformData.cpp

index 36d2ac9..d3fcb4b 100755
--- a/common/platformdata/PlatformData.cpp
+++ b/common/platformdata/PlatformData.cpp
@@ -1047,7 +1047,7 @@ CameraHWInfo::CameraHWInfo() :
   mProductName = "<not_set>";
   mManufacturerName = "<not set>";
   mCameraDeviceAPIVersion = CAMERA_DEVICE_API_VERSION_3_3;
-  mSupportDualVideo = false;
+  mSupportDualVideo = true;
   mSupportExtendedMakernote = false;
   mSupportFullColorRange = true;
   mSupportIPUAcceleration = false;
```

<!-- source: CN V2.7 p120; unit 884 -->

#### 7.2.2 Support HDMI2CSI + HDMI2DSI {#722-hdmi2csi--hdmi2dsi-support}

<!-- source: CN V2.7 p120; unit 885 -->

##### 7.2.2.1 Configuration DTS du noyau {#7221-kernel-dts-configuration}

<!-- source: CN V2.7 p120; unit 886 -->

Dans une combinaison HDMI2CSI + HDMI2DSI, un RK628 se connecte à l'hôte par le biais de la caméra, tandis que l'autre RK628 se connecte à l'écran. L'exemple suivant utilise RK3399.

<!-- source: CN V2.7 p120; unit 887 -->

(1) Configuration HDMI2CSI

<!-- source: CN V2.7 p120; unit 888 -->

Utilisez rk628 -> mipi_phy_rx0 -> rkisp1_0 ou rk628 -> mipi_dphy_tx1rx1 -> rkisp1_1. L'exemple se connecte à rkisp1_0.

<!-- source: CN V2.7 p120; unit 889 -->

```text
&i2c1 {
   status = "okay";


   rk628_csi_v4l2: rk628_csi_v4l2@50 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;

      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
            remote-endpoint = <&hdmi2mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };

   };
};

&mipi_dphy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;

         #size-cells = <0>;

         hdmi2mipi_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&rk628_out>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;

         #size-cells = <0>;

         dphy_rx0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&isp0_mipi_in>;
         };
      };
   };
};

&rkisp1_0 {
   status = "okay";


   port {
      #address-cells = <1>;
      #size-cells = <0>;
      isp0_mipi_in: endpoint@0 {
         reg = <0>;

         remote-endpoint = <&dphy_rx0_out>;
      };
   };
};
```

<!-- source: CN V2.7 p121; unit 890 -->

<!-- source: CN V2.7 p122; unit 891 -->

<!-- source: CN V2.7 p122; unit 892 -->

(2) Configuration HDMI2DSI

<!-- source: CN V2.7 p122; unit 893 -->

Se référer directement à la configuration de conversion HDMI2DSI dans la section 2.4.5.

<!-- source: CN V2.7 p122; unit 894 -->

##### 7.2.2.2 Configuration Android {#7222-android-configuration}

<!-- source: CN V2.7 p122; unit 895 -->

(1) HDMI2CSI : suivez la configuration pour un seul chemin RK628 HDMI2CSI et configurez correctement camera3_profiles.xml.

<!-- source: CN V2.7 p122; unit 896 -->

(2) HDMI2DSI: aucune configuration côté Android n'est requise.

{% endraw %}

