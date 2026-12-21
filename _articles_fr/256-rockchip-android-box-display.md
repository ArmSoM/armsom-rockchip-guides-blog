---
title: Configuration du cadre d'affichage de Rockchip Android BOX
description: Configurer les modes d'affichage DRM et la partition Baseparameter, y compris les paramètres de tampons framebuffer, la mise en page de sauvegarde et les diagnostics.
excerpt: Configurer les modes d'affichage DRM et la partition Baseparameter, y compris les paramètres de tampons framebuffer, la mise en page de sauvegarde et les diagnostics.
translation_key: 256-rockchip-android-box-display
slug: 256-rockchip-android-box-display
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}


Source:RK-SM-YF-504 V1.0.1,Chine. Cela couvre la résolution utilisateur, l'échelle, les paramètres de couleur et BCSH, la résolution de tampons frame et la configuration d'affichage primaire/secondaire pour le SDK BOX documenté. Portée du produit:RK3328/RK3368/RK3229,Linux4.4/Linux4.19,Android8.1+. Aucune validation ou confirmation ArmSoM pour chaque SDK ultérieur n'est implicite; aucune commande source exécutée. Les six chiffres sont des originaux du CN, aucune source EN n'a été fournie.

## 1 Paramètres d'affichage {#1-display-settings}

### 1.1 Flux des paramètres d'affichage {#11-display-settings-flow}

La plate-forme documentée Android8.1+ RK utilise DRM (Direct Rendering Manager). Interfaces supérieures configurent les paramètres DRM; HWC les applique finalement par libdrm. Le diagramme montre TVSetting → rkdisplay → HWC → libdrm → noyau.

![Affichage du flux des paramètres](/docs/rockchip-android-box-display/images/display-flow.webp)

Affichage des paramètres de flux - Figure source originale; PDF page 5 (CN).

### 1.2 Filtre de résolution {#12-resolution-filtering}

La liste initiale peut contenir de nombreux modes indésirables. HWC filtre les modes d'affichage HDMI/DP à chaud avec device/rockchip/common/resolution_white.xml avant de les passer vers le haut. Chaque bloc `<resolution>` spécifie un mode autorisé. Les éléments de calendrier se réfèrent au diagramme original ci-dessous.

| Champ | Signification |
| --- | --- |
| horloge | Horloge |
| affichage HD | Éléments de calendrier référencés par la figure source2 |
| hsync_start | Éléments de calendrier référencés par la figure source2 |
| hsync_end | Éléments de calendrier référencés par la figure source2 |
| htotal | Éléments de calendrier référencés par la figure source2 |
| hinclinaison | Éléments de calendrier référencés par la figure source2 |
| affichage virtuel | Éléments de calendrier référencés par la figure source2 |
| vsync_start | Éléments de calendrier référencés par la figure source2 |
| vsync_end | Éléments de calendrier référencés par la figure source2 |
| vtotal | Éléments de calendrier référencés par la figure source2 |
| vscan | Éléments de calendrier référencés par la figure source2 |
| vactualiser | Afficher la fréquence d'images |
| drapeaux | Synchroniser/entrelacer les bits ci-dessous |
| victime | Norme HDMI CIV;0 si elle n'est pas définie |

```c
DRM_MODE_FLAG_PHSYNC (1<<0)
DRM_MODE_FLAG_NHSYNC (1<<1)
DRM_MODE_FLAG_PVSYNC (1<<2)
DRM_MODE_FLAG_NVSYNC (1<<3)
DRM_MODE_FLAG_INTERLACE (1<<4)
```

![Définition du calendrier de résolution](/docs/rockchip-android-box-display/images/mode-timing.webp)

Définition du moment de la résolution - Figure source originale; PDF page 6 (CN).

## 2 partition de base {#2-baseparameter-partition}

### 2.1 Image du paramètre de base {#21-baseparameter-image}

Les paramètres d'affichage sont stockés dans la partition de base1MB,initialisée par un flash baseparameter.img. La valeur par défaut du SDK est device/rockchip/common/baseparameter/baseparameter_fb1080.img. Générer un remplacement en utilisant saveBaseParameter et définir TARGET_BASE_PARAMETER_IMAGE dans BoardConfig.mk, par exemple:

```make
TARGET_BASE_PARAMETER_IMAGE := device/rockchip/rk3328/baseparameter.img
```

### 2.2 saveBaseParameter {#22-savebaseparameter}

Cet outil inspecte, stocke et exporte la partition. Source:device/rockchip/common/baseparameter/saveBaseParameter. eng/userdebug builds l'inclut par défaut; lancez-le sur le périphérique. -h imprime aide,-p imprime les données de partition,-t `<path>` exporte une image qui peut être tirée vers l'hôte et clignotée. L'aide originale énumère ces options supplémentaires:

| Option | Signification / exemple |
| --- | --- |
| -d | Affichage0 ou1 |
| -f | 1920x1080@60 |
| -D | HDMI-A,TV |
| -c | RGB, YCbCr444-10bit |
| -u | 2 résolution automatique;1 résolution fixe |
| -o | Plus de 100 100 100 100 100 100 |
| -b | BCSH50,50,50,50 |
| -R | 1 réinitialiser les paramètres de l'utilisateur seulement;2 réinitialiser la partition, y compris la sauvegarde |

![Aide saveBaseParameter](/docs/rockchip-android-box-display/images/tool-help.webp)

Aide saveBaseParameter - Figure source originale; page 7 (CN) en format PDF.

![Exemple de données de cloisonnement](/docs/rockchip-android-box-display/images/partition-dump.webp)

Exemple de données de partition - Figure source originale; PDF page 8 (CN).

La zone de base reçoit les paramètres de l'utilisateur. Factory réinitialise efface cette zone et copie la zone de sauvegarde. Les deux zones contiennent des données d'affichage primaires et auxiliaires:résolution,colore,fbinfo (résolution du tampon d'image),dispositif,bcsh (Brightness,Contrast,Saturation,Hue),overscan (gauche,haut,droit,ordre du bas) et fonction (flags spéciaux). Notez que l'ordre de la CLI est différent de l'ordre des membres de la structure ci-dessous.

### 2.3 Structures des données de cloisonnement {#23-partition-data-structures}

#### 2.3.1 Mise en page de la partition {#231-partition-layout}

```c
struct disp_info{
struct drm_display_mode resolution;
struct overscan scan;
enum output_format format;
enum output_depth depthc;
unsigned int feature;
struct hwc_inital_info hwc_info;
struct bcsh_info bcsh;
unsigned int reserve[128];
struct lut_data mlutdata;
};
```

```c
struct disp_info main;
struct disp_info aux;
```

main occupe la première plage d'adresses 8Ko;aux commence à offset8Ko. sizeof(disp_info) n'est pas 8Ko, donc lire/écrire les enregistrements séparément et rechercher8Ko avant l'accès auxiliaire. Le diagramme indique les étiquettes drm_display_mode52B,overscan12B,format4B,profondeur4B,caractère4B,hwc_inital_info140B,bcsh8B,réserve512B,lut_data6KB+4. Ce sont des étiquettes de diagramme source, pas un ABI vérifié: le lut_data montré a une taille de 16 bits et trois tableaux de 16 bits entrée1024, donc confirmer l'alignement/la mise en place par rapport aux en-têtes SDK réels.

![Mise en page principale/aux de la partition](/docs/rockchip-android-box-display/images/partition-layout.webp)

Mise en page principale/aux - Figure source originale; page 9 (CN) en format PDF.

#### 2.3.2 Champs disp_info {#232-disp_info-fields}

drm_display_mode stocke le timing de résolution;clock est dans kHz. overscan stocke les limites de mise à l'échelle et les valeurs de bord.

```c
struct drm_display_mode {
/* Proposed mode values */
int clock; /* in kHz */
int hdisplay;
int hsync_start;
int hsync_end;
int htotal;
int vdisplay;
int vsync_start;
int vsync_end;
int vtotal;
int vrefresh;
int vscan;
unsigned int flags;
int picture_aspect_ratio;
};
```

```c
struct overscan {
unsigned int maxvalue;
unsigned short leftscale;
unsigned short rightscale;
unsigned short topscale;
unsigned short bottomscale;
};
```

output_format sélectionne le format de couleur. Chaîne de propriété Auto sélectionne output_ycbcr_high_subsampling. La préférence élevée est YCbCr444 > YCbCr422 > YCbCr420 > RGB; la préférence faible inverse cet ordre. output_depth sélectionne la profondeur des bits; Auto sélectionne Automatique.

```c
enum output_format {
output_rgb=0,
output_ycbcr444=1,
output_ycbcr422=2,
output_ycbcr420=3,
output_ycbcr_high_subsampling=4, // (YCbCr444 > YCbCr422 > YCbCr420 > RGB)
output_ycbcr_low_subsampling=5 , // (RGB > YCbCr420 > YCbCr422 > YCbCr444)
invalid_output=6,
};
```

```c
enum output_depth{
Automatic=0,
depth_24bit=8,
depth_30bit=10,
};
```

fonction contrôle la résolution automatique/couleur, HDCP1.x et le filtrage de la liste blanche de résolution. hwc_inital_info configure framebuffer width/hight,fps and attached primary/auxiliary devices. example de périphérique:HDMI-A,TV;fps peut limiter le taux d'image.

```c
#define RESOLUTION_AUTO (1<<0)
#define COLOR_AUTO (1<<1)
#define HDCP1X_EN (1<<2)
#define RESOLUTION_WHITE_EN (1<<3)
```

```c
struct hwc_inital_info{
char device[128];
unsigned int framebuffer_width;
unsigned int framebuffer_height;
float fps;
};
```

bcsh_info valeurs variance0–100,all dfault50. reserve[128] est réservé pour une utilisation future. lut_data stocke les tables de recherche RGB;size est le nombre de valeurs dans chaque table,maximum1024.

```c
struct bcsh_info {
unsigned short brightness;
unsigned short contrast;
unsigned short saturation;
unsigned short hue;
};
```

```c
unsigned int reserve[128];
```

```c
struct lut_data{
uint16_t size;
uint16_t lred[1024];
uint16_t lgreen[1024];
uint16_t lblue[1024];
};
```

#### 2.3.3 Zone de secours {#233-backup-area}

La seconde moitié commence à 512KB et conserve les paramètres initiaux pour la remise en service de l'usine. Le diagramme place main_backup et AUX_backup dans la première 16Ko de cette moitié, avec la même séparation8Ko.

![Mise en page de sauvegarde](/docs/rockchip-android-box-display/images/backup-layout.webp)

Mise en page de sauvegarde - Figure source originale; page 11 (CN) en format PDF.

### 2.4 Information sur les débogueurs {#24-debug-information}

| Propriété en lecture seule | Signification |
| --- | --- |
| fournisseur.hwc.device.main | Interface de sortie primaire actuelle |
| fournisseur.hwc.device.aux | Interface de sortie auxiliaire actuelle |

Utilisation <code>logcat &#124; grep BP</code> pour vérifier si HWC lit correctement le paramètre de base au démarrage.

```sh
logcat | grep BP
```

### 2.5 FAQ:1280×720 tampon d'armature {#25-faq1280720-framebuffer}

Procédure source:a)get root;b)reset partition;c)write settings;d)print et confirmation;e)exporter l'image et la tirer vers l'hôte. Avertissement :-R2 réinitialise la partition, y compris la sauvegarde ;récupérer les données existantes avant d'appliquer cet exemple. Les commandes suivantes sont documentaires, pas exécutées ici.

```sh
su
saveBaseParameter -R 2
saveBaseParameter -d 0 -f 1280x720@60 -D "HDMI-A,TV" -c Auto -u 2 -o "100,100,100,100" -b "50,50,50,50"
saveBaseParameter -p
saveBaseParameter -t /sdcard/baseparameter.img
adb pull /sdcard/baseparameter.img
```

f)Flasher le baseparameter.img généré, redémarrer et inspecter <code>logcat &#124; grep BP</code> pour confirmer les valeurs HWC. g)Placer l'image dans le SDK, par exemple device/rockchip/rk3328/baseparameter.img, appliquer le changement BoardConfig suivant et reconstruire. La source a enveloppé l'affectation ajoutée sur deux lignes imprimées; elle est jointe ci-dessous comme une attribution.

```diff
diff --git a/rk3328_box/BoardConfig.mk b/rk3328_box/BoardConfig.mk
index 3831ce8..f151fe7 100755
--- a/rk3328_box/BoardConfig.mk
+++ b/rk3328_box/BoardConfig.mk
@@ -16,6 +16,8 @@
TARGET_BOARD_PLATFORM_PRODUCT := box
+TARGET_BASE_PARAMETER_IMAGE := device/rockchip/rk3328/baseparameter.img
+
# Use the non-open-source parts, if they're present
-include vendor/rockchip/rk3328/BoardConfigVendor.mk
-include device/rockchip/common/BoardConfig.mk
```

{% endraw %}
