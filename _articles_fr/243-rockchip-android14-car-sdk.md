---
title: 'Rockchip Android14 automobiliste SDK: pilotes, affichages et configuration'
description: 'Rockchip Android14 automobiliste SDK: pilotes, affichages et configuration'
excerpt: 'Rockchip Android14 automobiliste SDK: pilotes, affichages et configuration'
translation_key: 243-rockchip-android14-car-sdk
slug: 243-rockchip-android14-car-sdk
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

# Rockchip Android14 automobiliste SDK: pilotes, affichages et configuration

Ce guide décrit le Rockchip RK3588M/RK3576M Android14 automobiliste SDK, en se concentrant sur les pilotes supplémentaires, les fonctions et les problèmes communs. Les procédures communes de dépôt, de construction, de firmware, de programmation et de partition suivent Rockchip_Developer_Guide_Android14_SDK_CN.pdf. Source : Chinese V1.0, RK-YH-YF-725,20 pages; aucune source anglaise appariée. La table de produit source indique Kernel6.10 pour les deux puces, mais les commandes utilisent noyau-6.1; les deux sont conservés comme une incohérence source. Les exemples matériels sont les EVB Rockchip, pas vérifié ArmSoM support de carte ou des tests. Les commandes sont des exemples documentaires et n'ont pas été exécutées contre du matériel.

## 1.1 Téléchargement de la source {#11-source-download}

Initialiser une commande de développeur, ou ajouter --mirror pour un miroir serveur :

```sh
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/vehicle-manifests.git -m Android14_vehicle.xml
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/vehicle-manifests.git -m Android14_vehicle.xml --mirror
```

Certains dépôts automobiles utilisent des branches séparées et un XML manifeste séparé, mais la plupart des codes correspondent à l'utilisation de la tablette SDK. repo, l'hébergement du dépôt, la gestion du code et l'ajout de cibles de déjeuner sont identiques. La source indique que l'ancienne adresse a été temporairement conservée pour les clients existants et serait progressivement remplacée par la nouvelle adresse; il s'agit d'un énoncé historique, et non d'une vérification de disponibilité actuelle.

## 1.2 Bâtiment {#12-building}

Construction complète de l'AAOS pour RK3588M; pour le développement du noyau seulement, rebâtir boot.img pour gagner du temps:

```sh
source build/envsetup.sh && lunch rk3588m_u-userdebug && ./build.sh -AUCKuo

cd kernel-6.1/
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
msk ARCH=arm64 rockchip_defconfig rk3588_vehicle.config android-14.config && msk ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3588m_u/boot.img rk3588-vehicle-evb-v22.img
```

Les commandes RK3576M correspondantes sont :

```sh
source build/envsetup.sh && lunch rk3576m_u-userdebug && ./build.sh -AUCKuo

cd kernel-6.1/
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
msk ARCH=arm64 rockchip_defconfig rk3576.config rk3576_vehicle.config android-14.config && msk ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3576m_u/boot.img rk3576-vehicle-evb-v10.img -j32
```

## 2.1 Architecture matérielle {#21-hardware-architecture}

Les EVB automobiles utilisent un tableau de base plus des cartes-filles pour l'extensibilité. Les versions sources sont RK3588M EVB V22 et RK3576M EVB V10. RK3588M prend en charge six cartes d'affichage SERDES, une carte AHD, deux cartes SERDES, une carte PCIe ou SDIO Wi-Fi, une carte audio RK3308, une carte PCIe modem/Ethernet et Ethernet/GNSS/FM. Chaque module peut être alimenté séparément. Les révisions futures de la BVE pourraient modifier ces capacités.

![Schéma de bloc de RK3588M pour véhicules automobiles EVB](/docs/rockchip-android14-car-sdk/images/hardware-rk3588m.webp)

Schéma de bloc de RK3588M pour l'automobile EVB - Figure source originale; page 5 (CN) en format PDF.

Le paragraphe suivant est également marqué RK3588M dans la source, mais accompagne le diagramme RK3576M : trois cartes d'affichage SERDES, trois cartes-caméra SERDES, une carte Wi-Fi PCIe, une carte audio RK2118, une carte MCU, une carte modem PCIe/Ethernet, Ethernet/GNSS/FM embarquée et contrôle de l'alimentation individuelle du module. L'écart d'étiquette est préservé plutôt que de l'attribuer silencieusement à une autre puce.

![Schéma de bloc de RK3576M pour véhicules automobiles EVB](/docs/rockchip-android14-car-sdk/images/hardware-rk3576m.webp)

Schéma de bloc de RK3576M pour l'automobile EVB - Figure source originale; page 5 (CN) en format PDF.

## 2.2.1 Autres pilotes d ' affichage {#221-additional-display-drivers}

La carte de base/carte fille est ouverte aux extensions périphériques. La plupart des modules sont pris en charge; les pilotes nouveaux ou non testés sont reportés aux versions ultérieures. Display SERDES a été repensé sous les pilotes/mfd/display-serdes/ dans le noyau et U-Boot, dans le but d'accueillir toutes les solutions SERDES. Les solutions MAXIM, ROHM et Rockchip ont été débrouillées; d'autres améliorations sont toujours en cours.

```text
drivers/mfd/display-serdes/maxim/
  maxim-max96745.c
  maxim-max96752.c
  maxim-max96755.c
  maxim-max96772.c
  maxim-max96789.c

drivers/mfd/display-serdes/rohm/
  rohm-bu18rl82.c
  rohm-bu18tl82.c

drivers/mfd/rkx110_x120/
  rkx110.c
  rkx120.c
```

MAXIM DSI: max96755/max96789 + max96772/max96752. eDP/DP: max96745/max96749 + max96752 (max96749 est nommé en prose, pas les fichiers de pilotes listés). RK3588M implémente deux entrées/deux sorties max96789+max96752 et une entrée/deux sorties max96745+max96752, réduisant le coût de SERDES. ROHM: RK3588/RK3576 DSI alimente directement le bu18tl82; DP/eDP passe par LT7911 vers le LVDS, puis le bu18tl82. Les références DTSI mises à jour suivantes fournissent des configurations MAXIM un à un, MAXIM divisés deux à deux/un à deux, et ROHM un à un respectivement.

```text
/* 以下dtsi支持了MAXIM方案的一进一出的基础方案*/
arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-mfd-display-maxim.dtsi
arch/arm64/boot/dts/rockchip/rk3576-vehicle-serdes-mfd-display-maxim.dtsi
/* 以下dtsi支持了MAXIM方案的二进二出和一进二出的一拖二方案*/
arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-mfd-display-maxim-split.dtsi
/* 以下dtsi支持了ROHM方案的一进一出的基础方案*/
arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-mfd-display-rohm.dtsi
arch/arm64/boot/dts/rockchip/rk3576-vehicle-serdes-mfd-display-rohm.dtsi
```

Autre source de référence: Rockchip_Developer_Guide_Android_Car_MultiDisplay_CN.pdf.

## 2.2.2 Modules de caméra {#222-camera-modules}

RK3588M prend en charge les cartes-filles AHD NVP6188 et SERDES MAXIM/THINE; RK3576M prend en charge uniquement SERDES. NVP6188 AHD, THINE thcv244/thcv241 et MAXIM max96714/max96712/max96722 supportent chacun quatre1080P@30 entrées. Le pilote THINE est lié à un module de caméra particulier; le changement du module nécessite une séquence d'initialisation mise à jour de THINE.

```text
kernel/drivers/media/i2c/nvp6188.c
kernel/drivers/media/i2c/thcv244.c
kernel/drivers/media/i2c/max96714.c
kernel/drivers/media/i2c/max96712.c
kernel/drivers/media/i2c/max96722.c
```

```text
/*dts for vehicle quick reverse function*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-image-reverse.dtsi
/*dts for camera des max96712*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-maxim-max96712.dtsi
/*dts for camera des max96722*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-maxim-max96722.dtsi
/*dts for ahd camera switch nvp6188*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-mipi-nvp6188.dtsi
/*dts for camera des thcv244*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-thine_thcv244.dtsi
```

## 2.2.3 Modules réseau {#223-network-modules}

Les options de Wi-Fi/BT sont PCIe CYW89459 et SDIO CYW88373; les deux utilisent UART Bluetooth et cartes-filles. De RK3588M EVB V20, la base prend en charge les Realtek 100 Mbits RTL9010A PHY et N303 GNSS sur un port série standard. RM310 PCIe4G est pris en charge, mais le code Android incompatible n'est pas soumis par défaut dans le SDK; un patch séparé peut être fourni.

```text
kernel/drivers/net/wireless/rockchip_wlan/infineon/
kernel/drivers/net/wireless/rockchip_wlan/cywdhd/
kernel/drivers/net/phy/realtek.c
hardware/techtotop/gnss
hardware/techtotop/gps
```

## 2.2.4 Modules audio {#224-audio-modules}

Les cartes-filles audio RK3308/RK2118 fournissent huit haut-parleurs et quatre microphones. La puce audio exécute un système RTOS indépendant et a besoin de flashing firmware; flashing piloté par l'hôte était prévu. Les bases supportées comprennent la lecture, l'enregistrement, le réveil vocal, l'appel Bluetooth et l'audio séparé par écran, par exemple quatre écrans/quatre flux audio. L'hôte utilise actuellement simple-card.c; un futur pilote audio SPI était prévu pour le firmware, la poignée de main et la configuration du registre. Audio HAL commute les itinéraires de la carte son.

```text
kernel/sound/soc/generic/simple-card.c
android/hardware/rockchip/audio/alsa_hal
```

## 2.3.1 Appui à l ' AAOS {#231-aaos-support}

Les exemples de nouvelles fonctions utilisent RK3588M et s'appliquent de façon analogue à RK3576M. La tablette SDK utilise AOSP; la voiture SDK utilise AAOS avec Android14 interface utilisateur et multi-utilisateurs, séparant les permissions de pilote/passager. Plusieurs écrans, panneaux tactiles, rétroéclairage, zones audio et un cluster sont pris en charge; les correctifs encore nécessaires ont été fournis par l'intermédiaire de REDMINE. Le pilote et les passagers peuvent fonctionner de manière indépendante. Les API supérieures suivent les normes de Google; référence source: https://source.android.com/docs/devices/automotive. API de voiture comprend CarSensorManager à /platform/packages/services/Car/car-lib. CarService est des paquets/services/Car/, APKs paquets/apps/Car/, et l'interface véhicule-propriété OEM est matériel/interfaces/automobile/véhicule/. EVS sert à inverser et AVM.

![HAL Véhicule et Android Architecture automobile](/docs/rockchip-android14-car-sdk/images/aaos.webp)

Véhicule HAL et Android Architecture automobile - Figure source originale; page 9 (CN) PDF.

## 2.3.2 Affichages indépendants et rétroéclairage {#232-independent-displays-and-backlights}

RK3588M U-Boot prend en charge DP/eDP SPLIT, permettant six écrans indépendants et LOGO1–LOGO6. Plus de logos ralentissent le démarrage, donc seulement deux logos DSI sont activés par défaut ; activez d'autres logos dans DTS. RK3576M par défaut est trois affichages/trois logos. AAOS associe un utilisateur à un écran; le noyau DTS, HWC et XML ont été adaptés pour une sortie indépendante. RK3588 par défaut sur au plus six écrans ; adaptez le XML suivant pour le produit. Les identifiants d'affichage et les chemins rétroéclairage par défaut à l'EVB et doivent également être adaptés.

```text
device/rockchip/rk3588/rk3588m_u/displays/HwComposerEnv-multidisplay.xml
device/rockchip/rk3588/rk3588m_u/displays/display_settings.xml
```

```xml
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<display-settings>
<config identifier="1" />
<display
name="port:0"
backlightPath="/sys/class/backlight/backlight/brightness" />
<display
name="port:1"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/edp2lvds_backlight0/brightness" />
<display
name="port:2"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dsi2lvds_backlight1/brightness" />
<display
name="port:3"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dp2lvds_backlight0/brightness" />
<display
name="port:4"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/edp2lvds_backligh1/brightness" />
<display
name="port:5"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dp2lvds_backlight1/brightness" />
</display-settings>
```

La source épele un noeud edp2lvds_backligh1, sans la dernière t en rétroéclairage; conservé tel qu'écrit et à vérifier par rapport au DTS réel.

## 2.3.3 Panneaux tactiles multiples {#233-multiple-touch-panels}

input-port-associations.xml lie un écran physicalPort à son nom de périphérique tactile. L'exemple EVB prend en charge six écrans/six panneaux tactiles; utiliser les mappages de produits réels.

```xml
device/rockchip/rk3588/rk3588m_u/displays/input-port-associations.xml
<ports>
<port display="0" input="himax-2-0048/input0" /> #DSI0 720P
<port display="1" input="ili210x-5-0041/input0" /> #EDP0 1080P
<port display="2" input="himax-6-0048/input0" /> #DSI1 720P
<port display="3" input="himax-4-0048/input0" /> #DP0 720P
<port display="241" input="ili210x-7-0041/input0" /> #EDP1 1080P
<port display="243" input="himax-8-0048/input0" /> #DP1 720P
</ports>
```

## 2.3.4 Zones audio multiples {#234-multiple-audio-zones}

La version configure quatre zones audio : seuls les occupants avec des zones configurées peuvent lire de manière indépendante l'audio/vidéo. Ajouter des zones pour plus d'occupants; spécifier les dispositifs de sortie et chaque cartographie zone-occupant. Se référer à Rockchip_Developer_Guide_Android14_Car_Audio_CN.pdf.

```text
device/rockchip/rk3588/rk3588m_u/audio/car_audio_configuration.xml
device/rockchip/rk3588/rk3588m_u/audio/audio_policy_configuration.xml
```

## 2.3.5 SVE {#235-evs}

EVS (Enhanced View System) est le cadre Android Automotive pour la vue inverse et surround. La source avertit que Google EVS n'implémente pas toutes les fonctionnalités documentées: Camera Group et Logical Multi-camera sont non pris en charge dans ce instantané source.

![Architecture EVS](/docs/rockchip-android14-car-sdk/images/evs.webp)

Architecture EVS - Figure source originale; PDF page 11 (CN).

```text
hardware/interfaces/automotive/evs #HIDL接口
├── 1.0
├── 1.1
├── common
└── OWNERS
packages/services/Car/cpp/evs/ #EVS实现
├── Android.bp
├── apps #Native C++ 示例应用，支持环视，快速倒车
├── manager #EVS服务，AAOS官方源码
├── OWNERS
├── sampleDriver #EVS HAL具体实现，已经适配 RK3588 VICAP 接口
└── support_library #可用于算法实现，目前不使用
packages/services/Car/tests/CarEvsCameraPreviewApp #默认Java层EVS示例APK
packages/services/Car/tests/SampleRearViewCamera/ #示例倒车APK
device/rockchip/rk3588/rk3588m_u/overlay/packages/services/Car/service/res/values/config.xml
```

Les interfaces HIDL sont sous Automobile/V. Dans l'implémentation C++, les applications contiennent des échantillons natifs surround-view/reversing, manager est le service AAOS en amont, sampleDriver est l'EVS HAL adapté à RK3588 VICAP, et support_library est un point d'extension d'algorithme inutilisé. CarEvsCameraPreviewApp est l'échantillon Java EVS par défaut ; SampleRearViewCamera est un exemple de renversement. config.xml est la superposition du produit. Référence: Rockchip_Developer_Guide_Automotive_Camera.pdf.

## 2.3.6 Vue sur l'entourage de la VMA {#236-avm-surround-view}

RK3588M prend en charge quatre ou huit caméras AVM, quatre caméras par défaut. Le code principal se trouve dans les répertoires Camera360 et de périphériques communs/produits. Les APK plus anciens permettent un réglage caméra-ID via avm_settings.xml. BOARD_CAMERA360_SUPPORT permet/désactive AVM. Référence: Rockchip_Developer_Guide_Around_View_Monitor_CN.pdf.

```text
packages/apps/Camera360/
device/rockchip/common/
device/rockchip/rk3588/
packages/apps/Camera360/AppData_rk/avm_settings.xml
```

```xml
<?xml version="1.0"?>
<rk_avm_algo>
<camera>
<camera_number>4</camera_number>
<car_model>/data/AppData_rk/Content/models/ferrari.dae</car_model>
<calib_result>/data/AppData_rk/output</calib_result>
<file_content>/data/AppData_rk/Content</file_content>
<camera1>
<dev_id>0</dev_id>
</camera1>
<camera2>
<dev_id>1</dev_id>
</camera2>
<camera3>
<dev_id>2</dev_id>
</camera3>
<camera4>
<dev_id>3</dev_id>
</camera4>
</camera>
</rk_avm_algo>
```

```make
BOARD_CAMERA360_SUPPORT := true
```

## 2.3.7 Inversion rapide du noyau {#237-kernel-early-reversing}

RK3588M entre et quitte le noyau en marche arrière avant que Android ne démarre par défaut; les produits réels le déclenchent selon le scénario. Activez les options suivantes et sélectionnez le video_port/plan dans DTS. Seules les caméras YUV sont prises en charge, et non RAW, par rapport à DVP ou MIPI. Le noyau inverse intercepte le flux de sorte qu'EVS HAL ne peut pas l'obtenir : ces implémentations sont mutuellement exclusives dans cette version. Le mode Kernel démarre plus rapidement, EVS est plus flexible ; la coexistence était planifiée, pas livrée ici. Référence: Rockchip_Android_Fast_Reverse_Image_System_Developer_Guide_CN.pdf.

```text
kernel/drivers/video/rockchip/vehicle/
kernel/drivers/phy/rockchip/
kernel/drivers/gpu/drm/rockchip/
```

```text
CONFIG_ROCKCHIP_DRM_DIRECT_SHOW=y
CONFIG_VIDEO_REVERSE_IMAGE=y
```

```dts
vehicle,crtc_name = "video_port3";
vehicle,plane_name = "Esmart3-win0";
```

## 3.1 Configuration des DTS {#31-dts-configuration}

Sélectionnez une carte DTS correspondant au matériel. RK3588M V10 utilise un PICI; V20/V21/V22 en utilise deux. Par défaut: V10 a six écrans ROHM, NVP6188 quatre caméras, PCIe Wi-Fi, RK3308 audio, inversement du noyau; V20 change de Wi-Fi vers SDIO; V21/V22 utilisent quatre écrans ROHM avec touche, MAX96712 quatre caméras, PCIe Wi-Fi, RK3308 audio, inversement EVS. RK3576M V10 utilise trois écrans MAXIM avec touche, MAX96712 quatre caméras, PCIe Wi-Fi, RK2118 audio, EVS inverse.

```text
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v10.dts
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v20.dts
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v21.dts
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v22.dts
kernel/arch/arm64/boot/dts/rockchip/rk3576-vehicle-evb-v10.dts
```

Les cartes-filles peuvent être remplacées. Pour changer l'affichage RK3576M SERDES de MAXIM à ROHM, changez la liste ci-dessous. Configurer d'autres modules de la même façon selon le matériel.

```diff
--- a/arch/arm64/boot/dts/rockchip/rk3576-vehicle-evb-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3576-vehicle-evb-v10.dts
@@ -8,7 +8,7 @@
#include "rk3576-vehicle-evb.dtsi"
#include "rk3576-vehicle-evb-v10-nca9539-io-expander.dtsi"
-#include "rk3576-vehicle-serdes-mfd-display-maxim.dtsi"
+#include "rk3576-vehicle-serdes-mfd-display-rohm.dtsi"
#include "rk3576-vehicle-evb-maxim-max96712-dphy0.dtsi"
#include "rk3576-android.dtsi"
```

## 3.2 Configuration de l'affichage indépendant {#32-independent-display-configuration}

Les produits peuvent différer de l'EVB dans le compte d'écran et les interfaces. Le patch réduit de six affichages à quatre. Mode:0=Aucune glace,1=Écrans de points de coupe,2=Présentation utilise des écrans indépendants. ConnectorCnt est le nombre de connecteurs enregistrés en interne. La présentation ne nécessite que le type/typeId; d'autres paramètres sont inutiles. La source appelle cette sélection des connecteurs pour l'affichage à écran partagé. Le nom de l'élément littéral DsiplayMode est conservé. D'autres références sont écrites dans la source "DrmHwc2多屏拼接异显功能说明.pd".

```diff
--- a/rk3588m_u/HwComposerEnv-multidisplay.xml
+++ b/rk3588m_u/HwComposerEnv-multidisplay.xml
@@ -31,8 +31,7 @@
| 3840 | 1920 | - FbWidth = 5760
- ConnectorCnt = 4
-->
- <DsiplayMode Mode="2" FbWidth="0" FbHeight="0" ConnectorCnt="2">
- <Connector>
+ <DsiplayMode Mode="2" FbWidth="0" FbHeight="0" ConnectorCnt="0">
<!--
Example 1 - Slicing-6x1 1920x1080:
Type-TypeId can be obtained through the following process:
@@ -74,28 +73,5 @@
Type-TypeId = DSI-1
Type-TypeId = DSI-2
-->
- <Type>DP</Type>
- <TypeId>1</TypeId>
- <SrcX>0</SrcX> <!-- Framebuffer x 0ffset -->
- <SrcY>0</SrcY> <!-- Framebuffer y 0ffset -->
- <SrcW>0</SrcW> <!-- Framebuffer Width -->
- <SrcH>0</SrcH> <!-- Framebuffer Height-->
- <DstX>0</DstX> <!-- unuse , reserved -->
- <DstY>0</DstY> <!-- unuse , reserved -->
- <DstW>0</DstW> <!-- unuse , reserved -->
- <DstH>0</DstH> <!-- unuse , reserved -->
- </Connector>
- <Connector>
- <Type>eDP</Type>
- <TypeId>1</TypeId>
- <SrcX>0</SrcX> <!-- Framebuffer x 0ffset -->
- <SrcY>0</SrcY> <!-- Framebuffer y 0ffset -->
- <SrcW>0</SrcW> <!-- Framebuffer Width -->
- <SrcH>0</SrcH> <!-- Framebuffer Height-->
- <DstX>0</DstX> <!-- unuse , reserved-->
- <DstY>0</DstY> <!-- unuse , reserved-->
- <DstW>0</DstW> <!-- unuse , reserved-->
- <DstH>0</DstH> <!-- unuse , reserved-->
- </Connector>
</DsiplayMode>
</HwComposerEnv>
```

## 3.3 Configuration du tableau Android {#33-android-board-configuration}

BoardConfig.mk doit correspondre aux modules EVB. Les scripts copient différents fichiers selon PRODUCT_KERNEL_DTS; les produits peuvent suivre la même approche. L'exemple source sélectionne les fichiers V21 HWC et EVS/MAX96712-TXD, sinon les fichiers HWC et V20/NVP6188-AHD par défaut. Pour construire V21, remplacer le fragment DTS et SDIO Wi-Fi par le fragment PCIe comme indiqué. L'exemple conserve android-11.config même si ce guide est pour Android14 ; vérifiez-le contre la branche source prévue.

```make
ifeq ($(strip $(PRODUCT_KERNEL_DTS)), rk3588-vehicle-evb-v21)
PRODUCT_COPY_FILES += $(LOCAL_PATH)/HwComposerEnv-four-multidisplay.xml:vendor/etc/HwComposerEnv-multidisplay.xml
PRODUCT_PROPERTY_OVERRIDES += persist.vendor.rockchip.evs.cam=MAX96712-TXD
PRODUCT_COPY_FILES += $(LOCAL_PATH)/evs/evs_configuration_v21.xml:$(TARGET_COPY_OUT_VENDOR)/etc/automotive/evs/evs_configuration_override.xml
else
PRODUCT_COPY_FILES += $(LOCAL_PATH)/HwComposerEnv-multidisplay.xml:vendor/etc/HwComposerEnv-multidisplay.xml
PRODUCT_PROPERTY_OVERRIDES += persist.vendor.rockchip.evs.cam=NVP6188-AHD
PRODUCT_COPY_FILES += $(LOCAL_PATH)/evs/evs_configuration_v20.xml:$(TARGET_COPY_OUT_VENDOR)/etc/automotive/evs/evs_configuration_override.xml
endif
```

```diff
diff --git a/rk3588m_u/BoardConfig.mk b/rk3588m_u/BoardConfig.mk
index 5978929..d7e278a 100755
--- a/rk3588m_u/BoardConfig.mk
+++ b/rk3588m_u/BoardConfig.mk
@@ -39,8 +39,8 @@ ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
endif
PRODUCT_UBOOT_CONFIG := rk3588-ab
-PRODUCT_KERNEL_DTS := rk3588-vehicle-evb-v20
-PRODUCT_KERNEL_CONFIG := rockchip_defconfig android-11.config sdio_wifi_cywdhd.config
+PRODUCT_KERNEL_DTS := rk3588-vehicle-evb-v21
+PRODUCT_KERNEL_CONFIG := rockchip_defconfig android-11.config pcie_wifi_infineon.config
PRODUCT_KERNEL_CONFIG += rk3588_vehicle.config
```

## 3.4 Configuration multiutilisateur {#34-multiuser-configuration}

Le produit Car-service superlay configure l'activation multiutilisateur, le nombre maximum d'occupants et les fixations d'affichage à occupant. display_settings.xml configure chaque nom d'écran et rétroéclairage. Inclure chaque affichage secondaire : son nom, p.ex.port:4, doit utiliser le même ID que displayPort dans config_occupant_display_mapping, sinon aucun affichage n'est trouvé. Les deux valeurs doivent provenir de l'adresse affichée par le système d'affichage dumpsys, p.ex. address{port=3}, et non des identifiants arbitraires. backlightPath doit correspondre à DTS; la source donne /sys/class/backlight/dp2lvds_backlight0/brightness comme exemple DSI. Accorder la propriété de tous les nœuds de rétroéclairage dans init.car.rc.

```text
device/rockchip/rk3588/rk3588m_u/overlay/packages/services/Car/service/res/values/config.xml
device/rockchip/common/display_settings.xml
device/rockchip/rk3588/rk3588m_u/init.car.rc
```

```text
on boot
# backlight
chown system system /sys/class/backlight/backlight/brightness
chown system system /sys/class/backlight/dp2lvds_backlight0/brightness
chown system system /sys/class/backlight/dp2lvds_backlight1/brightness
chown system system /sys/class/backlight/dsi2lvds_backlight1/brightness
chown system system /sys/class/backlight/edp2lvds_backlight0/brightness
chown system system /sys/class/backlight/edp2lvds_backlight1/brightness
```

Chaque répertoire sdcard user="s" est /mnt/pass_through/{userId}/émuled/{userId}.

## 3.5 Débogage multiutilisateur {#35-multiuser-debugging}

Inspecter les utilisateurs et le service de voiture; injecter un événement VHAL pour simuler l'entrée du véhicule.

```sh
pm list users
dumpsys car_service
dumpsys car_service inject-vhal-event {Vhal_prop_ID} {Vhal_prop_value}
```

## 3.6 Système de fichiers de données {#36-data-filesystem}

Évaluer soigneusement ext4 versus f2fs; le SDK par défaut est f2fs pour les données. La source relie https://blog.csdn.net/weixin_43245753/article/details/124427177 et fournit cet exemple ext4. Ces changements affectent le comportement de formatage, chiffrement et contrôle; sauvegardez les données et validez le produit avant de clignoter. Mettre à jour recovery.fstab aussi, ou récupération.fstab_AB pour le firmware A/B. Les étiquettes source diff mélangent rk3588_s et rk3588m_u; conservées comme exemples historiques, et non comme une revendication de la cible correcte pour un autre produit.

```diff
device/rockchip/common$ git diff
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 6e78b00..a658332 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -20,6 +20,6 @@ ${_block_prefix}system_ext /system_ext ext4 ro,barrier=1 ${_flags},first_stage_
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
+#/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
-#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
+/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
```

```diff
device/rockchip/rk3588$ git diff
diff --git a/rk3588_s/recovery.fstab b/rk3588m_u/recovery.fstab
index 7532217..cf789ac 100755
--- a/rk3588_s/recovery.fstab
+++ b/rk3588_s/recovery.fstab
@@ -7,7 +7,7 @@
/dev/block/by-name/odm /odm ext4 defaults defaults
/dev/block/by-name/cache /cache ext4 defaults defaults
/dev/block/by-name/metadata /metadata ext4 defaults defaults
-/dev/block/by-name/userdata /data f2fs defaults defaults
+/dev/block/by-name/userdata /data ext4 defaults defaults
/dev/block/by-name/cust /cust ext4 defaults defaults
/dev/block/by-name/custom /custom ext4 defaults defaults
/dev/block/by-name/radical_update /radical_update ext4 defaults
```

## 3.7 Suppression du mode multi-utilisateurs {#37-removing-multiuser-mode}

Étape1: dans device/rockchip/common/car/packages_car.mk, désactiver le mode utilisateur système sans tête.

```diff
diff --git a/car/packages_car.mk b/car/packages_car.mk
index 458afa9..a580f50 100644
--- a/car/packages_car.mk
+++ b/car/packages_car.mk
@@ -79,7 +79,7 @@ PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
# Enable headless system user mode
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
- ro.fw.mu.headless_system_user?=true
+ ro.fw.mu.headless_system_user?=false
# Enable user pre-creation
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
```

Étape2: désactiver enablePassengerSupport et enableProfileUserAssignmentForMultiDisplay dans la superposition de service de voiture ci-dessous. Après les étapes1–2, plusieurs écrans s'affichent toujours indépendamment, mais partagent un utilisateur. Différents écrans peuvent ouvrir différentes applications, et non des instances distinctes d'une même application. Pour les écrans miroirs, appliquez plutôt les étapes3–4.

```text
device/rockchip/common/car/overlay/packages/services/Car/service/res/values/config.xml
```

```diff
diff --git a/car/overlay/packages/services/Car/service/res/values/config.xml b/car/overlay/packages/services/Car/service/res/values/config.xml
index b33e8664..e0ee6213 100644
--- a/car/overlay/packages/services/Car/service/res/values/config.xml
+++ b/car/overlay/packages/services/Car/service/res/values/config.xml
@@ -101,11 +101,11 @@
<!-- Configuration to enable passenger support.
If this is set to true and there is a passenger display, a user can
login to the passenger
display and use it as a normal Android user. -->
- <bool name="enablePassengerSupport">true</bool>
+ <bool name="enablePassengerSupport">false</bool>
<!-- Enable profile user assignment per each CarOccupantZone for per
display android user
assignments. This feature is still experimental. -->
- <bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">true</bool>
+ <bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">false</bool>
<!-- A name of a camera device that provides the rearview through EVS
service -->
<string name="config_evsRearviewCameraId" translatable="false">0</string>
```

Étape3: les écrans secondaires ont normalement SecondaryBottomSystemBar. Désactiver config_enableBottomSystemBar dans la superposition de systèmeUI passager.

```text
device/rockchip/common/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
```

```diff
diff --git a/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml b/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
index dd7d86b9..a1932cf7 100644
--- a/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
+++ b/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
@@ -18,6 +18,5 @@
<bool name="config_enableTopSystemBar">false</bool>
<bool name="config_enableLeftSystemBar">false</bool>
<bool name="config_enableRightSystemBar">false</bool>
- <bool name="config_enableBottomSystemBar">true</bool>
+ <bool name="config_enableBottomSystemBar">false</bool>
</resources>
```

Étape4: supprimer Secondary Home pour changer l'écran secondaire indépendant par défaut à la sortie miroir. Supprimer MultiDisplaySecondaryHomeTestLauncher de packages_car.mk comme dans le patch source.

```diff
diff --git a/car/packages_car.mk b/car/packages_car.mk
index 6c820a44..e77e75ce 100644
--- a/car/packages_car.mk
+++ b/car/packages_car.mk
@@ -164,7 +164,7 @@ PRODUCT_PACKAGES += \
libcarservicehelperjni \
com.android.car.procfsinspector \
com.android.permission \
- MultiDisplaySecondaryHomeTestLauncher \
+ # MultiDisplaySecondaryHomeTestLauncher \
# RROs
PRODUCT_PACKAGES += \
```

{% endraw %}
