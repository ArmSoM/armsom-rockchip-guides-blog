---
title: Configuration Wi-Fi Android Rockchip et dépannage SDIO
description: Configuration Wi-Fi Android Rockchip et dépannage SDIO
excerpt: Configuration Wi-Fi Android Rockchip et dépannage SDIO
translation_key: 274-rockchip-wifi-configuration
slug: 274-rockchip-wifi-configuration
lang: fr
date: '2026-10-30'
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

Basé sur le RK-SM-YF-211 V1.6 bilingue, couvrant la compatibilité Wi-Fi, la construction/chargement de modules et le diagnostic SDIO. La source couvre Android 8/9/10/11 et Linux 4.4 ou plus tard, pas tous les BSP actuels. Pour ArmSoM, vérifiez le module sans fil, SoC, BSP, pins et noyau. Il s'agit d'une référence de plateforme sans validation matérielle. Tous les chiffres proviennent de la même source bilingue; il n'existe pas de jeu d'anglais distinct.

## 1 Objet {#1-purpose}

Un firmware construit avec le cadre de compatibilité prend en charge plusieurs modules correspondants. La source dit qu'aucune autre configuration Android/kernel est nécessaire, sous réserve de son SDK, la liste des appareils et des hypothèses matérielles.

### 1.1 Amandes {#11-kernel}

AP6xxx et Realtek doivent être des modules, non intégrés dans kernel.img. Pour l'opération intégrée, voir la section 6 (la source indique incorrectement 7). Déconfiguration :

```kconfig
CONFIG_WL_ROCKCHIP=y
CONFIG_WIFI_BUILD_MODULE=y
# CONFIG_WIFI_LOAD_DRIVER_WHEN_KERNEL_BOOTUP is not set
CONFIG_AP6XXX=m
CONFIG_RTL_WIRELESS_SOLUTION=y
CONFIG_RTL8188EU=m
CONFIG_RTL8188FU=m
CONFIG_RTL8189ES=m
CONFIG_RTL8189FS=m
CONFIG_RTL8723BS=m
CONFIG_RTL8723BU=m
CONFIG_RTL8723CS=m
CONFIG_RTL8723DS=m
```

```text
Device Drivers --->
    [*] Network device support --->
        [*] Wireless LAN --->
            [*] Rockchip Wireless LAN support --->
```

![Figure technique 1, source PDF page 6 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p06-1.webp)

Figure technique 1, source PDF page 6 (original bilingue)

Le type de puce DTS de carte est optionnel; le chargement ne dépend pas de wifi_chip_type. Pour les conceptions non-références, vérifiez ces broches; depuis Linux 4.4 la puissance est configurée via SDIO reset-gpios.

```dts
sdio_pwrseq: sdio-pwrseq {
    compatible = "mmc-pwrseq-simple";
    clocks = <&rk818 1>;
    clock-names = "ext_clock";
    pinctrl-names = "default";
    pinctrl-0 = <&wifi_enable_h>;
    /*
     * On the module itself this is one of these (depending
     * on the actual card populated):
     * - SDIO_RESET_L_WL_REG_ON
     * - PDN (power down when low)
     */
    reset-gpios = <&gpio3 4 GPIO_ACTIVE_LOW>; //wifi power
};
wireless-wlan {
    compatible = "wlan-platdata";
    wifi_chip_type ="ap6255"; //或者配置为 or configured as wifi_chip_type = "";
    WIFI,host_wake_irq = <&gpio0 GPIO_D4 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

La commande de puissance de référence est active-haute; vérifier la broche réelle et la polarité. Pour tous les modules pris en charge, confirmer les goupilles d'alimentation et les niveaux SDIO au préalable; voir la section 4.

### 1.2 Android {#12-android}

Kernel construit générer des fichiers .ko; Android les copie dans /vendor/lib/modules/ dans vendor.img. Fichier vendor/rockchip/common/wifi/wifi.mk :

```make
WIFI_KO_FILES := $(shell find $(TOPDIR)kernel/drivers/net/wireless/rockchip_wlan -name "*.ko" -type f)
BOARD_VENDOR_KERNEL_MODULES += \
    $(foreach file, $(WIFI_KO_FILES), $(file))
```

![Figure technique 1, source PDF page 7 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p07-2.webp)

Figure technique 1, source PDF page 7 (original bilingue)

## 2 Principe de compatibilité {#2-compatibility-principle}

### 2.1 Identification {#21-identification}

1. Puissance sur et scanner SDIO au démarrage.
2. Au Wi-Fi commencer à lire uevent sous sys/bus/sdio, sys/bus/usb et source sys/bus/pic (PCIe); pic semble mal orthographié, vérifier le chemin PCI réel.
3. Charger .ko par VID/PID.
4. Sélectionnez les arguments wpa_supplicant par type. Répertoires de base :

```text
android/frameworks/opt/net/wifi
kernel/net/rfkill/rfkill-wlan.c
hardware/broadcom
external/wpa_supplicant_8
```

## 3 Nouveaux modules {#3-new-modules}

Le SDK contient déjà le cadre; modifiez ces points.

### 3.1 Portation {#31-porting}

Les pilotes sont dans noyau/drivers/net/wireless/rockchip_wlan. Ajouter Kconfig/Makefile sous noyau/drivers/net/wireless; certains pilotes ont besoin de changer leurs propres fichiers. Pour Realtek voir son guide de portage. Les constructions de noyau doivent produire correctement .ko; reconstruire après les modifications de configuration du réseau pour éviter les erreurs de pile.

### 3.2 Cartographie de compatibilité {#32-compatibility-mapping}

Ajouter des noms et VID/PID à supported_wifi_devices[] dans frameworks/opt/net/wifi/libwifi_hal/rk_wifi_ctrl.cpp; lire les IDs d'uevent. AP6255 est 02d0:09bf en prose mais 02d0:a9bf dans la capture d'écran et l'exemple ultérieur; vérifier le dénombrement réel.

```cpp
typedef struct _wifi_devices
{
    char wifi_name[64];
    char wifi_vid_pid[64];
} wifi_device;

static wifi_device supported_wifi_devices[] = {
    {"RTL8188EU", "0bda:8179"},
    {"RTL8188EU", "0bda:0179"},
    {"RTL8723BU", "0bda:b720"},
    {"RTL8723BS", "024c:b723"},
    {"RTL8822BS", "024c:b822"},
    {"RTL8723CS", "024c:b703"},
    {"RTL8723DS", "024c:d723"},
    {"RTL8188FU", "0bda:f179"},
    {"RTL8822BU", "0bda:b82c"},
    {"RTL8189ES", "024c:8179"},
    {"RTL8189FS", "024c:f179"},
    {"RTL8192DU", "0bda:8194"},
    {"RTL8812AU", "0bda:8812"},
    {"SSV6051", "3030:3030"},
    {"ESP8089", "6666:1111"},
    {"AP6354", "02d0:4354"},
    {"AP6330", "02d0:4330"},
    {"AP6356S", "02d0:4356"},
    {"AP6335", "02d0:4335"},
    {"AP6255", "02d0:a9bf"},
    {"RTL8822BE", "10ec:b822"},
};
```

![Figure technique 1, source PDF page 9 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p09-3.webp)

Figure technique 1, source PDF page 9 (original bilingue)

wifi_ko_file_name module_list[] dans wifi_hal_common.cpp stocke des chemins et des arguments, nommés XXXX_DRIVER_MODULE_PATH. Sans arguments, utilisez UNKKOWN_DRIVER_MODULE_ARG (orthographe source); autrement, suivez les instructions du pilote. Les noms doivent correspondre à supported_wifi_devices[], également mal orthographié supported_wifi_devies[] dans la source.

```cpp
#define RTL8188EU_DRIVER_MODULE_PATH "/vendor/lib/modules/8188eu.ko"
#define RTL8723BU_DRIVER_MODULE_PATH "/vendor/lib/modules/8723bu.ko"
#define RTL8723BS_DRIVER_MODULE_PATH "/vendor/lib/modules/8723bs.ko"
#define RTL8723BS_VQ0_DRIVER_MODULE_PATH "/vendor/lib/modules/8723bs-vq0.ko"
#define RTL8723CS_DRIVER_MODULE_PATH "/vendor/lib/modules/8723cs.ko"
#define RTL8723DS_DRIVER_MODULE_PATH "/vendor/lib/modules/8723ds.ko"
#define RTL8188FU_DRIVER_MODULE_PATH "/vendor/lib/modules/8188fu.ko"
#define RTL8822BU_DRIVER_MODULE_PATH "/vendor/lib/modules/8822bu.ko"
#define RTL8822BS_DRIVER_MODULE_PATH "/vendor/lib/modules/8822bs.ko"
#define RTL8189ES_DRIVER_MODULE_PATH "/vendor/lib/modules/8189es.ko"
#define RTL8189FS_DRIVER_MODULE_PATH "/vendor/lib/modules/8189fs.ko"
#define RTL8192DU_DRIVER_MODULE_PATH "/vendor/lib/modules/8192du.ko"
#define RTL8812AU_DRIVER_MODULE_PATH "/vendor/lib/modules/8812au.ko"
#define RTL8822BE_DRIVER_MODULE_PATH "/vendor/lib/modules/8822be.ko"
#define SSV6051_DRIVER_MODULE_PATH "/vendor/lib/modules/ssv6051.ko"
#define ESP8089_DRIVER_MODULE_PATH "/vendor/lib/modules/esp8089.ko"
#define BCM_DRIVER_MODULE_PATH "/vendor/lib/modules/bcmdhd.ko"
#define DRIVER_MODULE_PATH_UNKNOW ""

#define RTL8188EU_DRIVER_MODULE_NAME "8188eu"
#define RTL8723BU_DRIVER_MODULE_NAME "8723bu"
#define RTL8723BS_DRIVER_MODULE_NAME "8723bs"
#define RTL8723BS_VQ0_DRIVER_MODULE_NAME "8723bs-vq0"
#define RTL8723CS_DRIVER_MODULE_NAME "8723cs"
#define RTL8723DS_DRIVER_MODULE_NAME "8723ds"
#define RTL8188FU_DRIVER_MODULE_NAME "8188fu"
#define RTL8822BU_DRIVER_MODULE_NAME "8822bu"
#define RTL8822BS_DRIVER_MODULE_NAME "8822bs"
#define RTL8189ES_DRIVER_MODULE_NAME "8189es"
#define RTL8189FS_DRIVER_MODULE_NAME "8189fs"
#define RTL8192DU_DRIVER_MODULE_NAME "8192du"
#define RTL8812AU_DRIVER_MODULE_NAME "8812au"
#define RTL8822BE_DRIVER_MODULE_NAME "8822be"
#define SSV6051_DRIVER_MODULE_NAME "ssv6051"
#define ESP8089_DRIVER_MODULE_NAME "esp8089"
#define BCM_DRIVER_MODULE_NAME "bcmdhd"
#define DRIVER_MODULE_NAME_UNKNOW ""
```

![Figure technique 1, source PDF page 10 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p10-4.webp)

Figure technique 1, source PDF page 10 (original bilingue)

![Figure technique 2, source PDF page 10 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p10-5.webp)

Figure technique 2, source PDF page 10 (original bilingue)

```cpp
wifi_ko_file_name module_list[] =
{
    {"RTL8723BU", RTL8723BU_DRIVER_MODULE_NAME, RTL8723BU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8188EU", RTL8188EU_DRIVER_MODULE_NAME, RTL8188EU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8192DU", RTL8192DU_DRIVER_MODULE_NAME, RTL8192DU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8822BU", RTL8822BU_DRIVER_MODULE_NAME, RTL8822BU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8822BS", RTL8822BS_DRIVER_MODULE_NAME, RTL8822BS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8188FU", RTL8188FU_DRIVER_MODULE_NAME, RTL8188FU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8189ES", RTL8189ES_DRIVER_MODULE_NAME, RTL8189ES_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8723BS", RTL8723BS_DRIVER_MODULE_NAME, RTL8723BS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8723CS", RTL8723CS_DRIVER_MODULE_NAME, RTL8723CS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8723DS", RTL8723DS_DRIVER_MODULE_NAME, RTL8723DS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8812AU", RTL8812AU_DRIVER_MODULE_NAME, RTL8812AU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8189FS", RTL8189FS_DRIVER_MODULE_NAME, RTL8189FS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8822BE", RTL8822BE_DRIVER_MODULE_NAME, RTL8822BE_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"SSV6051", SSV6051_DRIVER_MODULE_NAME, SSV6051_DRIVER_MODULE_PATH, SSV6051_DRIVER_MODULE_ARG},
    {"ESP8089", ESP8089_DRIVER_MODULE_NAME, ESP8089_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6335", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6330", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6354", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6356S", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6255", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"APXXX", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"UNKNOW", DRIVER_MODULE_NAME_UNKNOW, DRIVER_MODULE_PATH_UNKNOW, UNKKOWN_DRIVER_MODULE_ARG},
};
```

![Figure technique 1, source PDF page 11 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p11-6.webp)

Figure technique 1, source PDF page 11 (original bilingue)

### 3.3 arguments wpa_supplicant {#33-wpa_supplicant-arguments}

init.connectivity.rc lit /vendor/etc/wifi/wpa_config.txt:

```text
service wpa_supplicant /vendor/bin/hw/wpa_supplicant \
    /vendor/etc/wifi/wpa_config.txt
    # we will start as root and wpa_supplicant will switch to user wifi
    # after setting up the capabilities required for WEXT
    # user wifi
    # group wifi inet keystore
    interface android.hardware.wifi.supplicant@1.0::ISupplicant default
    interface android.hardware.wifi.supplicant@1.1::ISupplicant default
    interface android.hardware.wifi.supplicant@1.2::ISupplicant default
    class main
    socket wpa_wlan0 dgram 660 wifi wifi
    disabled
    oneshot
```

Le chemin source deivice/rockchip/common/wpa_config.txt semble être un périphérique mal orthographique. wpa_supplicant/main.c sélectionne par puce; APxxx utilise BROADCOM_MODULE_NAME pour trouver [broadcom].

```c
int main(int argc, char *argv[])
{
    int ret = -1;
    char module_type[20]={0};
    wpa_printf(MSG_INFO,"argc = %d\n",argc);
    if(argc == 2) {
        if (wifi_type[0] == 0) {
            check_wifi_chip_type_string(wifi_type);
        }
        wpa_printf(MSG_INFO,"Current wifi chip is %s\n",wifi_type);
        if (0 == strncmp(wifi_type, "RTL", 3)) {
            wpa_printf(MSG_INFO,"Start rtl wpa_supplicant\n");
            ret = read_wpa_param_config(REALTEK_MODULE_NAME,argv[1]);
        } else if (0 == strncmp(wifi_type, "AP", 2)) {
            wpa_printf(MSG_INFO,"Start bcm wpa_supplicant\n");
            ret = read_wpa_param_config(BROADCOM_MODULE_NAME,argv[1]);
        } else if (0 == strncmp(wifi_type, "SSV", 3)) {
            wpa_printf(MSG_INFO,"Start ssv wpa_supplicant\n");
            ret = read_wpa_param_config(SSV_MODULE_NAME,argv[1]);
        } else if (0 == strncmp(wifi_type, "ESP", 3)) {
            wpa_printf(MSG_INFO,"Start esp wpa_supplicant\n");
            ret = read_wpa_param_config(ESP_MODULE_NAME,argv[1]);
        } else {
            wpa_printf(MSG_INFO,"Start wpa_supplicant\n");
            sprintf(module_type,"[%s]",wifi_type);
            ret = read_wpa_param_config(module_type,argv[1]);
        }
    } else {
        wpa_printf(MSG_INFO,"Start wpa_supplicant\n");
        ret = main_loop(argc, argv);
    }
    return ret;
}
#define BROADCOM_MODULE_NAME "[broadcom]"
```

```text
[broadcom]
/vendor/bin/hw/wpa_supplicant
-O/data/vendor/wifi/wpa/sockets
-puse_p2p_group_interface=1
-g@android:wpa_wlan0
```

![Figure technique 1, source PDF page 12 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p12-7.webp)

Figure technique 1, source PDF page 12 (original bilingue)

![Figure technique 2, source PDF page 12 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p12-8.webp)

Figure technique 2, source PDF page 12 (original bilingue)

![Figure technique 3, source PDF page 12 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p12-9.webp)

Figure technique 3, source PDF page 12 (original bilingue)

[broadcom], [realtek], [ssv] et [esp] des paramètres existent; ajouter d'autres modules dans ce format.

## 4 Compatibilité matériel/logiciel {#4-hardwaresoftware-compatibility}

Un firmware SDK source prend en charge SDIO2.0/3.0, avec des horloges jusqu'à 50M/150M. Voir Rockchip-Developer-Guide-linux4.4-SDMMC-SDIO-eMMC.pdf et Rockchip-Developer-Guide-linux4.4-PCIe.pdf.

## 5 Bâtiment .ko {#5-building-ko}

.ko doit correspondre à la configuration de réseau kernel.img. Si le débogage le modifie, exécutez mkimage.sh, régénérez vendor.img et clignez les deux.

## 6 Chargement du pilote {#6-driver-loading}

Sans compatibilité automatique, le pilote peut être intégré. Exemple AP6255 (le prénom manque de CONFIG_ dans la source; vérifiez Kconfig):

```kconfig
WIFI_BUILD_MODULE = n
CONFIG_AP6XXX = y
```

![Figure technique 1, source PDF page 14 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p14-10.webp)

Figure technique 1, source PDF page 14 (original bilingue)

## 7 Wi-Fi ne peut pas démarrer {#7-wi-fi-cannot-start}

Tout d'abord, confirmez que USB/SDIO existe après le démarrage. Registres normaux & #160;:

```text
mmc2: new ultra high speed SDR104 SDIO card at address 0001
usb 2-1: new high-speed USB device number 2 using ehci-platform
usb 2-1: New USB device found, idVendor=0bda, idProduct=b82c
usb 2-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
usb 2-1: Product: 802.11ac NIC
```

En cas d'absence, vérifiez la puissance, le dénombrement, le matériel et les broches DTS. Il faut de la puissance pour lire les ID. Inspecter l'événement sous sys/bus/sdio/dispositifs ou sys/bus/usb/dispositifs. Exemple AP6255 :

```text
cat /sys/bus/sdio/devices/mmc1\:0001\:3/uevent
SDIO_CLASS=02
SDIO_ID=02D0:A9BF
MODALIAS=sdio:c02v02D0dA9BF
```

![Figure technique 1, source PDF page 15 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p15-11.webp)

Figure technique 1, source PDF page 15 (original bilingue)

![Figure technique 2, source PDF page 15 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p15-12.webp)

Figure technique 2, source PDF page 15 (original bilingue)

Après identification vérifier le chargement; la figure ne montre pas prêt à être prête. La cartographie source est conservée; RTL8188EU→8188fu.ko apparaît mal. Vérifiez android/frameworks/opt/net/wifi/libwifi_hal/wifi_hal_common.cpp.

| Module | .ko |
|---|---|
| AP6xxx(SDIO) | bcmdhd.ko |
| RTL8723BU(USB) | 8723bu.ko |
| RTL8188EU(USB) | 8188eu.ko |
| RTL8188EU(USB) | 8188fu.ko |
| RTL8723BS(SDIO) | 8723bs.ko |
| RTL8723CS(SDIO) | 8723cs.ko |
| RTL8723DS(SDIO) | 8723ds.ko |
| RTL8189ES(SDIO) | 8189es.ko |
| RTL8189FS(SDIO) | 8189fs.ko |

Pour les erreurs d'appariement/faible revisite1.1/1.2. L'ancienne capture d'écran utilise /vendor/lib/modules/wifi versus /vendor/lib/modules/ en prose; vérifiez l'emballage SDK réel. Les changements de réseau sans rebâtir ko peuvent provoquer une panique du noyau ; voir5.

![Figure technique 1, source PDF page 16 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p16-13.webp)

Figure technique 1, source PDF page 16 (original bilingue)

## 8 Diagnostic de l'IODS {#8-sdio-diagnosis}

### 8.1 Matériel {#81-hardware}

Focus sur les boîtes vertes :

![Figure technique 2, source PDF page 16 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p16-14.webp)

Figure technique 2, source PDF page 16 (original bilingue)

![Figure technique 1, source PDF page 17 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p17-15.webp)

Figure technique 1, source PDF page 17 (original bilingue)

![Figure technique 2, source PDF page 17 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p17-16.webp)

Figure technique 2, source PDF page 17 (original bilingue)

- Les données WIFI_D0~3 et les lignes de commande WIFI_CMD sont normalement élevées à la tension VCCIO_WL.
- WIFI_CLK est normalement faible, aussi au niveau VCCIO_WL.
- VBAT_WL reste élevé; la formulation source -Il faut imprimer3.3V - est peu claire. Retain3.3V et vérifiez les spécifications du module.
- VCCIO_WL fournit des données/CMD/CLK à 3.3V/1.8V; la source nécessite1.8V forSDIO3.0.
- WIFI_REG_ON est3.3V en fonctionnement, 0V désactivé.
- Les oscillateurs 32K et 26M/37.4M doivent produire des formes d'onde.

Vérifiez d'abord la tension et les oscillateurs. Toujours sur VBAT_WL/VCCIO_WL peut s'enregistrer lorsqu'il est partagé, ce qui provoque des défauts; VCC_IO alimente plusieurs périphériques dans le diagramme.

![Figure technique 1, source PDF page 18 (original bilingue)](/assets/localized/figures/en/a2fd6de6a324e9f9f686.webp)

Figure technique 1, source PDF page 18 (original bilingue)

### 8.2 Logiciels et formes d'onde {#82-software-and-waveforms}

Les formats de commande/réponse comprennent le démarrage, la transmission, le contenu, le CRC et les bits finaux. Les réponses longues et tous les diagrammes de la largeur du bus sont conservés.

![Figure technique 2, source PDF page 18 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p18-18.webp)

Figure technique 2, source PDF page 18 (original bilingue)

![Figure technique 3, source PDF page 18 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p18-19.webp)

Figure technique 3, source PDF page 18 (original bilingue)

![Figure technique 1, source PDF page 19 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p19-20.webp)

Figure technique 1, source PDF page 19 (original bilingue)

![Figure technique 2, source PDF page 19 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p19-21.webp)

Figure technique 2, source PDF page 19 (original bilingue)

La source résume48 horloges/48 bits de l'hôte et de la carte; la longueur réelle dépend de la commande, pas de toutes les réponses. Au-dessus de l'identification, sous les lectures/écritures multiblocs.

![Figure technique 1, source PDF page 20 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p20-22.webp)

Figure technique 1, source PDF page 20 (original bilingue)

![Figure technique 2, source PDF page 20 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p20-23.webp)

Figure technique 2, source PDF page 20 (original bilingue)

Exemple : vert SDMMC_CLK, jaune SDMMC_CMD, haut au ralenti. La source identifie haut/bas démarrage comme commande hôte et deux bas comme réponse de carte; interpréter avec bit timing. Les paquets affichés sont généralement 48 bits/heures; confirmer la réponse de la carte. DTS SDIO doit être d'accord avec aucun conflit pin-mux.

![Figure technique 1, source PDF page 21 (original bilingue)](/docs/rockchip-wifi-configuration/images/pdf-p21-24.webp)

Figure technique 1, source PDF page 21 (original bilingue)

### 8.3 Erreurs typiques {#83-typical-errors}

1. Tension : vérifier WIFI_DATA et VCCIO_WL.

```text
[ 100.086615] slot->flags = 3
[ 100.086628] CPU: 0 PID: 113 Comm: kworker/u8:3 Tainted: P W O 3.10.0 #250
[ 100.086644] Workqueue: kmmcd mmc_rescan
[ 100.086663] [<c0013e04>] (unwind_backtrace+0x0/0xe0) from [<c0011720>]
(show_stack+0x10/0x14)
[ 100.086677] [<c0011720>] (show_stack+0x10/0x14) from [<c050d3b4>]
(dw_mci_set_ios+0x9c/0x21c)
[ 100.086689] [<c050d3b4>] (dw_mci_set_ios+0x9c/0x21c) from [<c04fabd4>]
(mmc_power_up+0x60/0xa0)
[ 100.086700] [<c04fabd4>] (mmc_power_up+0x60/0xa0) from [<c04faeac>]
(mmc_rescan_try_freq+0x14/0xd0)
[ 100.086710] [<c04faeac>] (mmc_rescan_try_freq+0x14/0xd0) from [<c04fb7b4>]
(mmc_rescan+0x204/0x298)
[ 100.086722] [<c04fb7b4>] (mmc_rescan+0x204/0x298) from [<c00471f0>]
(process_one_work+0x29c/0x458)
[ 100.086734] [<c00471f0>] (process_one_work+0x29c/0x458) from [<c0047540>]
(worker_thread+0x194/0x2d4)
[ 100.086745] [<c0047540>] (worker_thread+0x194/0x2d4) from [<c004ca28>] (kthread+0xa0/0xac)
[ 100.086759] [<c004ca28>] (kthread+0xa0/0xac) from [<c000da98>] (ret_from_fork+0x14/0x3c)
[ 100.086767] 1400..dw_mci_set_ios: wait for unbusy timeout....... STATUS = 0x206 [mmc2]
[ 102.546615] 1009..mci_send_cmd: wait for unbusy timeout.......[mmc2]

[ 102.595819] mmc_host mmc1: Timeout sending command (cmd 0x202000 arg 0x0 status
0x80202000)
```

2. Défaut Wi-Fi : vérifiez VBAT_WL, WIFI_REG_ON et oscillateurs ; ou les traces longues dégradent les signaux : réduisez la fréquence/réviser le matériel.

```text
dwmmc_rockchip 10218000.rksdmmc: req failed (CMD52): error = 110, timeout = 8000ms
[mmc2] - Timeout recovery procedure start --
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 800000Hz for init[mmc2]
mmc_host mmc2: Bus speed (slot 0) = 37500000Hz (slot req 400000Hz, actual 398936HZ div = 47)
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 800000Hz for init[mmc2]
[mmc2] -- Timeout recovery procedure finished --
```

3. De longues traces/faibles formes d'onde : réduire la fréquence ou réviser le matériel.

```text
[ 200.731403] [mmc2] Data transmission error !!!! MINTSTS: [0x00000080]
[ 200.731426] [mmc2] host was already tuning, Don't need to retry tune again ignore 0.
```

4. Anormal WIFI_REG_ON.

```text
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 800000Hz for init[mmc2]
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 400000Hz for init[mmc2]
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 600000Hz for init[mmc2]
```

## Référence {#reference}

[Document ArmSoM](https://docs.armsom.org/), RK-SM-YF-211 V1.6, pages PDF5–22.

{% endraw %}
