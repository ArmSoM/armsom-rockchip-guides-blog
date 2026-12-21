---
title: Rockchip RT-Thread USB Developer Guide
description: Guide de développement USB de Rockchip RT-Thread — V1.3.0
excerpt: Guide de développement USB de Rockchip RT-Thread — V1.3.0
translation_key: 138-rockchip-rtthread-usb
slug: 138-rockchip-rtthread-usb
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Filetage RT
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de plate-forme Rockchip pour le SDK RK RT-Thread, couvrant les puces listées dans la source, y compris RK2108/RK2118. Le support de la carte ArmSoM est non confirmé; aucune validation matérielle n'a été effectuée. Vérifiez SoC, SDK/BSP, version RT-Thread, type de contrôleur, IOMUX, domaines de câblage et tension avant l'adaptation. Les commandes et les résultats de test sont des exemples sources, et non des mesures ArmSoM; aucune opération matérielle ou flash n'a été exécutée. Seul un original chinois est disponible; les quatre langues utilisent des chiffres de source chinois.

RK-KF-YF-106 · V1.3.0

| SoC | Filetage RT |
| --- | --- |
| RK2108 / RK625 / RK1808 / RK3308 / RK3358 / RK3568 | 3.1.x+ |
| RK2118 / RK3506 | 4.1.x |

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.5 -->

## 1. Clé USB MCU {#1-rockchip-mcu-usb}

<!-- cn PDF p.5 -->

Prise en charge Haute vitesse avec pleine vitesse / faible vitesse compatibilité, contrôleur DMA, et de l'appareil ou OTG mode selon la feuille de données de puce. Tableau 1 liste les capacités USB MCU.

<!-- cn PDF p.5 -->

| Puce | Contrôleur | Mode | Taux | Transfert |
| --- | --- | --- | --- | --- |
| RK2108 | DWC2 | Appareil uniquement | HS/FS; pas de LS | DMA |
| RK2118 | DWC2 | OTG (dispositif/hôte) | Dispositif HS/FS; HS/FS/LS d'accueil | DMA |
| RK625 | DWC2 | OTG (dispositif/hôte) | Dispositif HS/FS; HS/FS/LS d'accueil | DMA |

<!-- cn PDF p.5 -->

Remarque :

<!-- cn PDF p.5 -->

1. Changer de périphérique / Host nécessite actuellement la sélection de menuconfig statique.

<!-- cn PDF p.5 -->

2. Par défaut, le périphérique est High-Speed; pour le bloquer à Full-Speed voir la section de configuration de vitesse.

<!-- cn PDF p.5 -->

3. Pour les puces AP telles que RK3308/RK3568, voir Rockchip_Developer_Guide_USB_CN.

<!-- cn PDF p.5 -->

## 2. Développement de logiciels {#2-software-development}

<!-- cn PDF p.5 -->

### 2.1 Chemins de sources USB {#21-usb-source-paths}

<!-- cn PDF p.5 -->

Le composant USB à rt-thread/composants/drivers/usb absorbe la pile USB2.0 et prend en charge l'hôte/dispositif. Ses interfaces de portage permettent au fournisseur BSP HCD (Host Controller Driver) et PCD (Peripheral Controller Driver) de se connecter directement au RT-Thread. Voies-cadres:

<!-- cn PDF p.5 -->

```text
components/drivers/usb/usbdevice/core  /* USB Device 核心代码，实现 Device 协议栈 */
components/drivers/usb/usbdevice/class /* USB Device 设备类驱动 */
components/drivers/usb/usbhost/core    /* USB Host 核心代码，实现 Host 协议栈 */
components/drivers/usb/usbhost/class   /* USB Host 设备类驱动 */
```

<!-- cn PDF p.5 -->

Chemins de couche d'adaptation USB, RT-Thread v3.1.x:

<!-- cn PDF p.6 -->

```text
bsp/rockchip/common/drivers/drv_usbd.c    /* RT-Thread 与 HAL USB Device DWC2 控制 器驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbh.c    /* RT-Thread 与 HAL USB Host DWC2 控制器 驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbhost.c /* RT-Thread 与 HAL USB Host EHCI&OHCI 控制器驱动之间的适配层 */
```

<!-- cn PDF p.6 -->

RT-Thread v4.1.x:

<!-- cn PDF p.6 -->

```text
bsp/rockchip/common/drivers/drv_usbd.c    /* RT-Thread 与 HAL USB Device DWC2 控制 器驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbotgh.c /* RT-Thread 与 HAL USB Host DWC2 控制器 驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbhost.c /* RT-Thread 与 HAL USB Host EHCI&OHCI 控制器驱动之间的适配层 */
```

<!-- cn PDF p.6 -->

Classes de périphériques USB supportées:

<!-- cn PDF p.6 -->

1. CDC-ACM (classe de périphérique de communication — modèle de contrôle abstrait), port série virtuel.

<!-- cn PDF p.6 -->

2. CDC-ECM (classe de périphérique de communication — modèle de commande réseau Ethernet), USB Ethernet.

<!-- cn PDF p.6 -->

3. HID (Dispositif d'interface humaine): clavier/Mouse/HID général/Mediakeyboard.

<!-- cn PDF p.6 -->

4. Stockage MS (Mass Storage).

<!-- cn PDF p.6 -->

5. RNDIS (Spécification d'interface du pilote réseau à distance).

<!-- cn PDF p.6 -->

6. WINUSB (Windows USB), Microsoft générique USB.

Classes d'hôte USB prises en charge :

<!-- cn PDF p.6 -->

1. Stockage MS (Mass Storage).

<!-- cn PDF p.6 -->

2. HUB: pilote de base supporté, fonctionnalité sous débogage.

<!-- cn PDF p.6 -->

3. HID: pilote de base supporté, fonctionnalité sous débogage.

<!-- cn PDF p.6 -->

### 2.2 Architecture USB {#22-usb-architecture}

<!-- cn PDF p.6 -->

Construit sur le modèle de périphérique d'E/S RT-Thread. Haut en bas: gestion des périphériques d'E/S, composant USB RTT, adaptateur RTT/HAL, pilote de contrôleur USB HAL.

<!-- cn PDF p.7 -->

![Chiffre de la source chinoise (p.7)](/assets/localized/figures/en/3c9f689349e71ed9bdfd.webp)

* Chiffre de la source chinoise (p.7)*

<!-- cn PDF p.7 -->

Graphique 1. Applications accédez aux pilotes de classe par le biais de la gestion d'E/S, puis échangez des données/contrôle avec le contrôleur. La gestion des E/S enveloppe les pilotes de classe avec des interfaces d'application standard. RTT USB implémente les piles d'hôte/dispositif et les pilotes de classe; les classes utilisent des interfaces USB Core, et la pile utilise des interfaces adaptateurs. L'adaptateur configure le matériel Rockchip, l'initialise par HAL et enroule HAL dans des fonctions compatibles RTT. HAL met en œuvre des lectures/écritures de bas niveau et peut servir différents RTOS. La source renvoie également à la vue d'ensemble du forum RT-Thread "USB组件之USB device框架简单概览".

<!-- cn PDF p.7 -->

### 2.3 Configuration USB {#23-usb-configuration}

<!-- cn PDF p.7 -->

#### 2.3.1 Configuration du périphérique USB {#231-usb-device-configuration}

<!-- cn PDF p.7 -->

Le périphérique peut exposer une interface ou plusieurs interfaces comme un périphérique composite. Activer la composition avec RT_USB_DEVICE_COMPOSITE.

<!-- cn PDF p.8 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Using custom class by register interface)  --->
```

<!-- cn PDF p.8 -->

Remarque :

<!-- cn PDF p.8 -->

1. La source identifie 0x2207 comme Rockchip , un VID USB-IF unique, non transférable à un autre fournisseur. Il est pour le développement/débogage; un produit qui cherche une certification USB-IF doit obtenir son propre identifiant de fournisseur autorisé par l'adhésion USB-IF.

<!-- cn PDF p.8 -->

2. L'ID du produit est 0x0007; l'adapter comme 0x00XX, en conservant le haut octet zéro pour éviter les conflits Maskrom/Loader PID.

<!-- cn PDF p.8 -->

3. Sélectionnez CDC/MSC/HID/WINUSB/UAC1 selon les besoins.

<!-- cn PDF p.8 -->

4. Activer un dispositif composite pour des combinaisons telles que MSC + CDC-ACM; inutile pour une seule fonction.

<!-- cn PDF p.8 -->

5. Le périphérique cible principalement les puces MCU RK2108/RK2118/RK625.

<!-- cn PDF p.8 -->

#### 2.3.2 Configuration de l'hôte USB {#232-usb-host-configuration}

<!-- cn PDF p.8 -->

Hôte prend actuellement en charge le stockage de masse; HUB/HID est en cours de développement. Configuration du stockage de masse:

<!-- cn PDF p.8 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [*] Using USB host
            [*]   Enable Udisk Drivers
            (/)     Udisk mount dir
            [ ]   Enable HID Drivers
            [ ] Using USB device
            (4096) usb thread stack size
```

<!-- cn PDF p.8 -->

Configuration de l'adaptateur d'hôte & #160;:

<!-- cn PDF p.8 -->

```text
RT-Thread rockchip common drivers  --->
    RT-Thread rockchip USB Host driver  --->
        [ ] DWC2 HCD Support
        [ ] EHCI HCD Support
        [ ] OHCI HCD Support
```

<!-- cn PDF p.8 -->

Remarque :

<!-- cn PDF p.8 -->

1. Host prend en charge MCU et AP. Sélectionnez DWC2 ou EHCI + OHCI selon le contrôleur réel.

<!-- cn PDF p.9 -->

2. Les limitations de l'adaptateur interdisent de permettre l'utilisation simultanée d'un hôte USB et d'un périphérique USB; ce faisant, cela cause un dysfonctionnement.

<!-- cn PDF p.9 -->

### 2.4 Créer/enregistrer un périphérique USB {#24-createregister-usb-device}

<!-- cn PDF p.9 -->

rt_device_register() enregistre le contrôleur dans la gestion RT-Thread I/O. Seuls les pilotes de classe tels que HID/MStorage y accèdent, et non pas les applications directement. Les classes peuvent enregistrer leurs propres appareils pour les applications; par exemple components/drivers/usb/usbdevice/class/hid.c crée caché avec rt_device_register. Le contrôleur Le périphérique est créé/enregistré dans bsp/rockchip/common/drivers/drv_usbd.c, l'adaptateur RTT/HAL; la figure 2 montre la séquence.

<!-- cn PDF p.9 -->

![Chiffre de la source chinoise (p.9)](/docs/rockchip-rtthread-usb/assets/cn-p009-figure-01.webp)

* Chiffre de la source chinoise (p.9)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
rt_device_register("usbd")
rt_usb_device_init()
  rt_usbd_core_init() -> USB message queue / USB device thread
  rt_usbd_device_new() -> udevice / cfg_list
  rt_device_find("usbd")
  rt_usbd_device_set_controller()
  rt_usbd_config_new()
  rt_usbd_function_create() -> Uclass from class_list (hid_class)
  rt_usbd_config_add_function()
  rt_usbd_device_set_descriptor()
  rt_usbd_device_add_config() -> udevice->cfg_list
rt_device_init()
usb_pcd_init()
```

<!-- cn PDF p.9 -->

Graphique 2. Utilisez list_device pour voir le périphérique USB enregistré:

<!-- cn PDF p.10 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
usbd     USB Slave Device     0
```

<!-- cn PDF p.10 -->

### 2.5 Créer/enregistrer un hôte USB {#25-createregister-usb-host}

<!-- cn PDF p.10 -->

L'hôte enregistre par l'intermédiaire de rt_device_register(). Un fil USBHub surveille les ports et énumère les appareils sur les changements. Une liste de pilotes de classe gère les pilotes. RT-adaptateurs de fil de fer support DWC2/EHCI/OHCI; chemins ci-dessus. La figure 3 utilise DWC2 comme exemple.

<!-- cn PDF p.10 -->

![Chiffre de source chinois (p.10)](/docs/rockchip-rtthread-usb/assets/cn-p010-figure-01.webp)

* Chiffre de la source chinoise (p.10)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
rt_device_register("usbh")
rt_usb_host_init()
  rt_usbh_hub_init()
  rt_usbh_class_driver_init()
  drv = rt_usbh_class_driver_storage()
  rt_usbh_class_driver_register()
rt_device_init()
usb_hcd_init()
```

<!-- cn PDF p.10 -->

Figure 3. EHCI/OHCI utilisent bsp/rockchip/common/drivers/drv_usbhost.c avec essentiellement la même séquence de création/enregistrement. list_device montre les périphériques hôtes:

<!-- cn PDF p.11 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
usbh     USB Host Bus         0
```

<!-- cn PDF p.11 -->

### 2.6 Exemples de périphériques USB {#26-usb-device-examples}

<!-- cn PDF p.11 -->

#### 2.6.1 Interfaces de gestion des appareils {#261-device-management-interfaces}

<!-- cn PDF p.11 -->

Les applications accèdent au matériel USB par le biais des API de gestion des périphériques RT-Thread E/O (tableau 2) :

<!-- cn PDF p.11 -->

| Fonction | Descriptif |
| --- | --- |
| rt_device_find() | Trouver un périphérique USB |
| rt_device_open() | Ouvrir le périphérique USB |
| rt_device_read() | Lire les données USB |
| rt_device_write() | Écrire les données USB |
| rt_device_control() | Contrôlez le périphérique USB |

<!-- cn PDF p.11 -->

#### 2.6.2 Exemple de DIH {#262-hid-example}

<!-- cn PDF p.11 -->

HID prend en charge le clavier, la souris, le HID général et le clavier média; choisissez si nécessaire. Le clavier HID USB RK2108 est l'exemple. Exécutez scons --menuconfig et sélectionnez HID.

<!-- cn PDF p.11 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                Device type (Enable to use device as HID device)  --->
            [*]   Use to HID device as Keyboard
            (1)     Number of Keyboard(max 3)
            [ ]   Use to HID device as Mouse
            [ ]   Use to HID device as General HID device
            [ ]   Use to HID device as media keyboard
```

<!-- cn PDF p.12 -->

list_device affiche le périphérique de caractères HID :

<!-- cn PDF p.12 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
hidd     Character Device     0
```

<!-- cn PDF p.12 -->

Séquence de création/enregistrement de l'IDH:

<!-- cn PDF p.12 -->

![Chiffre de source chinois (p.12)](/docs/rockchip-rtthread-usb/assets/cn-p012-figure-01.webp)

* Chiffre de la source chinoise (p.12)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
rt_usbd_class_register(hid_class)
rt_device_register("usbd")
rt_usb_device_init()
rt_usbd_function_create() -> rt_usbd_function_hid_create()
rt_usbd_function_new()
rt_usbd_interface_new()
rt_usbd_endpoint_new()
rt_device_register("hidg")
rt_usbd_config_add_function()
rt_usbd_device_set_descriptor()
rt_usbd_device_add_config()
rt_device_init()
usb_pcd_init()
```

<!-- cn PDF p.12 -->

Graphique 4. Séquence d'accès HID de l'application :

<!-- cn PDF p.13 -->

![Chiffre de la source chinoise (p.13)](/docs/rockchip-rtthread-usb/assets/cn-p013-figure-01.webp)

* Chiffre de la source chinoise (p.13)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
rt_device_find("hidd") -> rt_device_open()
function_enable -> rt_usbd_io_request()
rt_usbd_ep_read_prepare() -> usb_ep_read_prepare()
rt_usbd_ep_out_handler() -> rt_usbd_event_signal() -> usbd_thread
_data_notify() -> _ep_out_handler() -> hid_mq -> hid_thread -> HID_Report_Received()
rt_device_Read -> _hid_read()
rt_device_write -> _hid_write() -> rt_usbd_io_request()
rt_usbd_ep_write() -> usb_ep_write()
```

<!-- cn PDF p.13 -->

Graphique 5. Applications de référence: exemple de souris USB RT-Thread/IoT_Board; exemple de HID RT-Thread RK2108. Optimisation du transfert HID : les descripteurs de rapports et les paramètres FIFO de l'extrémité INT limitent le transfert par défaut à 64 octets, avec un mauvais débit. Régler la configuration du paramètre FIFO pour prendre en charge 1024 octets par transfert; exemple RK2108 ci-dessous.

<!-- cn PDF p.13 -->

```text
diff --git a/bsp/rockchip/rk2108/board/common/board_base.c b/bsp/rockchip/rk2108/board/common/board_base.c
index 79cc20854..a494d7528 100644
--- a/bsp/rockchip/rk2108/board/common/board_base.c
+++ b/bsp/rockchip/rk2108/board/common/board_base.c
@@ -484,8 +484,8 @@ RT_WEAK struct ep_id g_usb_ep_pool[] =
     { 0x2,  USB_EP_ATTR_BULK,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
     { 0x3,  USB_EP_ATTR_ISOC,       USB_DIR_IN,     1024, ID_UNASSIGNED },
     { 0x4,  USB_EP_ATTR_ISOC,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
-    { 0x5,  USB_EP_ATTR_INT,        USB_DIR_IN,     64,   ID_UNASSIGNED },
-    { 0x6,  USB_EP_ATTR_INT,        USB_DIR_OUT,    64,   ID_UNASSIGNED },
+    { 0x5,  USB_EP_ATTR_INT,        USB_DIR_IN,     1024,   ID_UNASSIGNED },
+    { 0x6,  USB_EP_ATTR_INT,        USB_DIR_OUT,    1024,   ID_UNASSIGNED },
     { 0xFF, USB_EP_ATTR_TYPE_MASK,  USB_DIR_MASK,   0,    ID_ASSIGNED   },
 };
 #endif
diff --git a/components/drivers/include/drivers/usb_common.h b/components/drivers/include/drivers/usb_common.h
index d16b42ea7..2370cdc88 100644
--- a/components/drivers/include/drivers/usb_common.h
+++ b/components/drivers/include/drivers/usb_common.h
@@ -508,7 +508,7 @@ typedef struct uhid_descriptor* uhid_desc_t;
 struct hid_report
 {
     rt_uint8_t report_id;
-    rt_uint8_t report[63];
+    ALIGN(32) rt_uint8_t report[1024];
     rt_uint8_t size;
 };
 typedef struct hid_report* hid_report_t;
diff --git a/components/drivers/usb/usbdevice/class/hid.c b/components/drivers/usb/usbdevice/class/hid.c
index f0e75178b..fdb12001e 100644
--- a/components/drivers/usb/usbdevice/class/hid.c
+++ b/components/drivers/usb/usbdevice/class/hid.c
@@ -194,14 +194,14 @@ const rt_uint8_t _report_desc[]=
     COLLECTION(1),      0x01,
     REPORT_ID(1),       HID_REPORT_ID_GENERAL,

-    REPORT_COUNT(1),    RT_USB_DEVICE_HID_GENERAL_IN_REPORT_LENGTH,
+    REPORT_COUNT(2),    0xff, 0x03,
     USAGE(1),           0x03,
     REPORT_SIZE(1),     0x08,
     LOGICAL_MINIMUM(1), 0x00,
     LOGICAL_MAXIMUM(1), 0xFF,
     INPUT(1),           0x02,

-    REPORT_COUNT(1),    RT_USB_DEVICE_HID_GENERAL_OUT_REPORT_LENGTH,
+    REPORT_COUNT(2),    0xff, 0x03,
     USAGE(1),           0x04,
     REPORT_SIZE(1),     0x08,
     LOGICAL_MINIMUM(1), 0x00,
@@ -347,7 +347,7 @@ const static struct uhid_comm_descriptor _hid_comm_desc =
         USB_DESC_TYPE_ENDPOINT,
         USB_DYNAMIC | USB_DIR_IN,
         USB_EP_ATTR_INT,
-        0x40,
+        1024,
         0x01,
     },

@@ -357,7 +357,7 @@ const static struct uhid_comm_descriptor _hid_comm_desc =
         USB_DESC_TYPE_ENDPOINT,
         USB_DYNAMIC | USB_DIR_OUT,
         USB_EP_ATTR_INT,
-        0x40,
+        1024,
         0x01,
     },
 };
@@ -607,7 +607,7 @@ static rt_size_t _hid_write(rt_device_t dev, rt_off_t pos, const void *buffer, r
         rt_memcpy((void *)report.report,(void *)buffer,size);
         report.size = size;
         hiddev->ep_in->request.buffer = (void *)&report;
-        hiddev->ep_in->request.size = (size+1) > 64 ? 64 : size+1;
+        hiddev->ep_in->request.size = (size+1) > MAX_REPORT_SIZE ? MAX_REPORT_SIZE : size+1;
         hiddev->ep_in->request.req_type = UIO_REQUEST_WRITE;
         rt_usbd_io_request(hiddev->func->device, hiddev->ep_in, &hiddev->ep_in->request);
         return size;
diff --git a/components/drivers/usb/usbdevice/class/hid.h b/components/drivers/usb/usbdevice/class/hid.h
index 4d0f314a1..ea9938220 100644
--- a/components/drivers/usb/usbdevice/class/hid.h
+++ b/components/drivers/usb/usbdevice/class/hid.h
@@ -34,8 +34,8 @@ extern "C" {
 #define USB_HID_REQ_SET_IDLE        0x0a
 #define USB_HID_REQ_SET_PROTOCOL    0x0b

-#define MAX_REPORT_SIZE             64
-#define HID_RX_BUFSIZE              64
+#define MAX_REPORT_SIZE             1024
+#define HID_RX_BUFSIZE              1024

 /* HID Report Types */
 #define HID_REPORT_INPUT            0x01
```

<!-- cn PDF p.15 -->

#### 2.6.3 Exemple de BAD {#263-adb-example}

<!-- cn PDF p.15 -->

RT-Thread fournit ADBD (Android Debug Bridge demon) pour le transfert de fichiers PC ou shell sur USB/TCPIP. USB ADB utilise WINUSB; ADBD accède /dev/winusb pour échanger des données de contrôleur. Documentation de paquet: https://packages.rt-thread.org/detail.html?package=adbd ; source: https://github.com/heyuanjie87/adbd .
Configurez USB avec la classe personnalisée car ADBD implémente sa classe WINUSB dans packages/adbd-latest/core/adbusb.c. Définissez l'ID de produit au 0x0006, correspondant à Rockchip AP ADB pour éviter l'installation manuelle du pilote PC.

<!-- cn PDF p.16 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            -*- Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0006) USB Product ID
            [ ]   Enable composite device
                  Device type (Using custom class by register interface)  --->
                      (X) Using custom class by register interface
```

<!-- cn PDF p.16 -->

Configurer les paquets en ligne de l'ADBD :

<!-- cn PDF p.16 -->

```text
[*] Enable RT-Thread online packages  --->
    RT-Thread online packages  --->
        tools packages  --->
            [*] ADBD: Android Debug Bridge daemon implementation in RT-Thread  --
->
                [ ]   Using TCPIP transfer
                [*]   Using USB transfer
                (1280) Set transfer thread stack size
                [*]   Enable Shell service
                [*]   Enable File service
                (2304)  Set file service thread stack size
                (2000)  Set file service receive timeout(ms)
                [ ]   Enable external MOD
                [ ]   Enable ADB service discover
                      Version (latest)  --->
```

<!-- cn PDF p.16 -->

Désactiver En utilisant le transfert TCPIP ; sinon, ADBD par défaut sur TCPIP et affecte USB ADB. Configurer le support POSIX requis :

<!-- cn PDF p.16 -->

```text
RT_USING_LEGACY [=y]
RT_USING_DFS [=y]
DFS_USING_POSIX [=y]
RT_USING_POSIX_FS [=y]
RT_USING_POSIX_DEVIO [=y]
RT_USING_POSIX_STDIO [=y]
RT_USING_POSIX_POLL [=y]
RT_USING_POSIX_SELECT [=y]
RT_USING_POSIX_SOCKET [=y]
```

<!-- cn PDF p.16 -->

Configurez le système de fichiers nécessaire à la push/pull ADB; voir la section MSC de table de montage automatique. Enregistrer et quitter la configuration, puis télécharger les paquets en ligne ADBD.

<!-- cn PDF p.17 -->

Exemple de SDK RK2118 :

<!-- cn PDF p.17 -->

```text
~/rt-thread/bsp/rockchip/rk2118$ source ~/.env/env.sh
~/rt-thread/bsp/rockchip/rk2118$ pkgs --update
[Use Gitee server - auto decision based on IP location]
Cloning into '/home/wlf/rt-thread/bsp/rockchip/rk2118/packages/adbd-latest'...
remote: Enumerating objects: 42, done.
remote: Counting objects: 100% (42/42), done.
remote: Compressing objects: 100% (39/39), done.
remote: Total 42 (delta 2), reused 37 (delta 2), pack-reused 0
Receiving objects: 100% (42/42), 10.13 MiB | 1.74 MiB/s, done.
Resolving deltas: 100% (2/2), done.
==============================>  ADBD latest is downloaded successfully.

/home/wlf/rt-thread/bsp/rockchip/rk2118/packages/adbd-latest
==============================>  adbd update done

Operation completed successfully.
```

<!-- cn PDF p.17 -->

Adapter les sources de paquets de la DDBD à Rockchip :

<!-- cn PDF p.17 -->

```text
diff --git a/core/adbusb.c b/core/adbusb.c
index 29455d0..034e9bb 100644
--- a/core/adbusb.c
+++ b/core/adbusb.c
@@ -232,7 +232,7 @@ static rt_err_t _ep_out_handler(ufunction_t func, rt_size_t size)
 static rt_err_t _ep_in_handler(ufunction_t func, rt_size_t size)
 {
     winusb_device_t wd = (winusb_device_t)func->user_data;
-    wd->wrcnt -= size;
+    wd->wrcnt -= wd->ep_in->request.size;
     rt_wqueue_wakeup(&(wd->wq), (void *)POLLOUT);

     return RT_EOK;
@@ -284,13 +284,12 @@ static rt_err_t _interface_handler(ufunction_t func, ureq_t setup)
     return RT_EOK;
 }

-#ifdef RT_USING_POSIX
 static int _ep_alloc_request(uep_t ep)
 {
     int size;

     size = EP_MAXPACKET(ep);
-    ep->buffer = rt_malloc(size);
+    ep->buffer = rt_malloc_align(RT_ALIGN(size, USB_DMA_ALIGN_SIZE),
USB_DMA_ALIGN_SIZE);
     if (!ep->buffer)
         return -1;

@@ -300,7 +299,6 @@ static int _ep_alloc_request(uep_t ep)

     return 0;
 }
-#endif

 static rt_err_t _function_enable(ufunction_t func)
 {
@@ -316,7 +314,7 @@ static rt_err_t _function_enable(ufunction_t func)
         return -1;
     if (_ep_alloc_request(wd->ep_in) != 0)
     {
-        rt_free(wd->ep_out->buffer);
+        rt_free_align(wd->ep_out->buffer);
         return -1;
     }
     _readreq(func, wd);
@@ -331,8 +329,8 @@ static rt_err_t _function_disable(ufunction_t func)
     RT_ASSERT(func != RT_NULL);
     wd = func->user_data;

-    rt_free(wd->ep_out->buffer);
-    rt_free(wd->ep_in->buffer);
+    rt_free_align(wd->ep_out->buffer);
+    rt_free_align(wd->ep_in->buffer);
     wd->ep_out->buffer = 0;
     wd->ep_in->buffer = 0;

diff --git a/services/shell_service.c b/services/shell_service.c
index 6252942..80e6cb0 100644
--- a/services/shell_service.c
+++ b/services/shell_service.c
@@ -344,6 +344,7 @@ static bool send_ready(struct shell_ext *ext, char *args)

 extern int libc_stdio_set_console(const char* device_name, int mode);
 extern int libc_stdio_get_console(void);
+extern int ioctl(int fildes, int cmd, ...);

 static int _shell_open(struct adb_service *ser, char *args)
 {
```

<!-- cn PDF p.18 -->

Utilisez list_device et monturez pour vérifier la création de winusb et le montage du système de fichiers.

<!-- cn PDF p.18 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
winusb   Miscellaneous Device 0
usbd     USB Slave Device     0
root     Block Device         1
snor     MTD Device           0
fspi0    Character Device     0
i2c0     I2C Bus              0
pin      Pin Device           0
uart0    Character Device     2

msh />mount
filesystem  device  mountpoint
----------  ------  ----------
devfs       (NULL)  /dev
elm         root    /
```

<!-- cn PDF p.19 -->

Les outils/pilotes ADB PC sont dans adbd-latest/tools. adb push/pull et adb shell sont pris en charge; entrée de l'écran adb commute la console de physique UART à USB.

<!-- cn PDF p.19 -->

#### 2.6.4 Exemple de MSC {#264-msc-example}

<!-- cn PDF p.19 -->

MSC (Mass Storage Class) fait apparaître le périphérique comme un lecteur USB amovible sur le PC pour copier des fichiers. Exemple RK2108 : exécutez scons --menuconfig et sélectionnez Mass Storage de périphérique.

<!-- cn PDF p.19 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as Mass Storage device)  --
->
            (root) msc class disk name
            (4096) msc buffer length
```

<!-- cn PDF p.19 -->

Remarque :

<!-- cn PDF p.19 -->

1. Définissez manuellement le nom du disque de classe msc à root.

<!-- cn PDF p.19 -->

2. Activer CONFIG_RT_USING_DFS_MNTTABLE.

<!-- cn PDF p.19 -->

3. La longueur du tampon msc plus grande améliore habituellement le débit du contrôleur; portée 512–65536. MSC dépend d'une table de montage automatique du système de fichiers; sans le dénombrement peut fonctionner mais lit/écrit échoue. Le SDK prend en charge les Littlefs et les FAT/EXFAT. Activer le système de fichiers requis dans menuconfig et créer le niveau de carte mnt.c pour la table de montage. Exemple de configuration :

<!-- cn PDF p.20 -->

```text
RT_USING_DFS [=y] #文件系统总开关 DFS_FILESYSTEMS_MAX [=2] #最大允许的挂载节点数目（即分区数目），因为devfs要占用一个，所以这 个值要>=（需要挂载的物理分区+1） DFS_FILESYSTEM_TYPES_MAX [=2] #最大允许的文件系统数目，支持elmfat和devfs，所以是2 DFS_FD_MAX [=16] #最大可同时操作的文件句柄
RT_USING_DFS_MNTTABLE [=y] #启用自动挂载表
RT_USING_DFS_ELMFAT [=y] #启用elmfat文件系统，兼容fat文件系统
RT_USING_DFS_DEVFS [=y] #启用设备文件系统，可以通过文件接口访问设备驱动
RT_DFS_ELM_MAX_SECTOR_SIZE [=4096] # 设置扇区大小为4096，以兼容底层spi flash的擦除块大 小
```

<!-- cn PDF p.20 -->

RK2108 Référence EVB: bsp/rockchip/rk2108/board/rk2108d_evb/mnt.c

<!-- cn PDF p.20 -->

```text
#ifdef RT_USING_DFS_MNTTABLE
#include <dfs_fs.h>

#define PARTITION_ROOT          "root"

/********************* Private Variable Definition ***************************/
/** @defgroup MNT_Private_Variable Private Variable
 *  @{
 */

/**
 * @brief  Config mount table of filesystem
 * @attention The mount_table must be terminated with NULL, and the partition's
name
 * must be the same as above.
 */
const struct dfs_mount_tbl mount_table[] =
{
    {PARTITION_ROOT, "/", "elm", 0, 0},
#if defined(RT_USING_LITTLEFS) && defined(RT_USING_SPINAND)
    {"spinand0", "/nand", "lfs", 0, 0},
#elif defined(RT_USING_SDIO0) && defined(RT_SDCARD_MOUNT_POINT)
    {"sd0", RT_SDCARD_MOUNT_POINT, "elm", 0, 0},
#endif
    {0}
};
#endif
```

<!-- cn PDF p.20 -->

Structure dfs_mount_tbl:

<!-- cn PDF p.20 -->

```text
/* mount table */
struct dfs_mount_tbl
{
    const char   *device_name;    /* 设备节点名 */
    const char   *path;           /* 挂载点目录 */
    const char   *filesystemtype; /* 文件系统名字(elm对应fat) */
    unsigned long rwflag;         /* rw(1为读写，0为只读，elm不支持这个标识，填0) */
    const void   *data;           /* 文件系统私有数据(elm不支持，填0) */
};
```

<!-- cn PDF p.20 -->

Fonctionnement du SMC:

<!-- cn PDF p.21 -->

Après le démarrage sans connexion PC, root est monté localement et le périphérique peut le lire/écrire. Sur la connexion USB, le pilote démonte root localement; le périphérique ne peut pas y accéder, tandis que le PC voit et accède au lecteur USB. Lors de la déconnexion, le pilote démonte root et le remonte localement.

<!-- cn PDF p.21 -->

#### 2.6.5 Exemple UAC1 {#265-uac1-example}

<!-- cn PDF p.21 -->

UAC (USB Audio Class) fait de l'appareil une carte son externe pour un PC/hôte. SDK prend en charge uniquement UAC V1.0, pas V2.0. RT-Thread v3.1.x configuration:

<!-- cn PDF p.21 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0019) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as UAC1 device)  --->
            (es8388p) uac1 playback card name
            (pdmc) uac1 capture card name
            [ ]   Enable to use pll compensation for clock synchronization
```

<!-- cn PDF p.21 -->

Configuration UAC1, RT-Thread v4.1.x:

<!-- cn PDF p.21 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0019) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as UAC1 device)  --->
            (es8388p) uac1 playback card name
            (pdmc) uac1 capture card name
            [ ]   Enable to poll ep first transfer status
```

<!-- cn PDF p.21 -->

UAC1 + configuration composite HID (RT-Thread v4.1.x). Remarques:

<!-- cn PDF p.21 -->

1. Désactiver la VAD lorsque UAC1 est activé : # CONFIG_RT_USING_VAD n'est pas configuré.

<!-- cn PDF p.21 -->

2. RT_USB_AUDIO_P_NAME doit correspondre au dispositif de lecture physique. Adapter au matériel audio; RK2108 référence utilise es8388p.

<!-- cn PDF p.22 -->

3. RT_USB_AUDIO_C_NAME doit correspondre au matériel d'enregistrement; RK2108 reference utilise pdmc.

<!-- cn PDF p.22 -->

4. RT_USB_AUDIO_PLL_COMPENSATION permet un réglage dynamique de l'horloge-appareil pour la lecture. USB Host SOF et le périphérique I2S ont différentes horloges, ce qui peut causer un dépassement/underrun tampon. La rémunération ajuste le taux de traitement au taux de données d'hôte, indépendamment de Windows/Linux/MAC OS, améliorant la compatibilité. Il nécessite un logiciel d'horloge spécifique à SoC et peut être limité par la conception d'horloge; actuellement principalement RK2108.

<!-- cn PDF p.22 -->

5. RT_USB_AUDIO_USING_EP_POLL remplace les interruptions par un sondage HAL pour détecter le démarrage du flux. Pour les composites UAC1 (par exemple UAC1 + HID), permettre par défaut d'éviter les éventuelles interruptions de fin de série en fonction du comportement de l'hôte. Le sondage ajoute latence: EP_STATUS_POLL_INTERVAL_MS par défaut à 5ms; accord pour les produits sensibles à la latence.

<!-- cn PDF p.22 -->

6. RT-Thread v3.1.x UAC1 manque de sondage par défaut; patch: https://redmine.rock-chips.com/attachments/1217535 . Le périphérique de lecture manquant permet le dénombrement mais pas de lecture; le périphérique d'enregistrement manquant cause une erreur. Avant d'activer UAC1 vérifier les périphériques sonores avec list_device. L'exemple RK2108 utilise ici es8311p pour la lecture et pdmc pour l'enregistrement (différent de es8388p ci-dessus dans la source).

<!-- cn PDF p.22 -->

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
es8311c Sound Device         0
es8311p Sound Device         1
audpwmp Sound Device         0
pdmc    Sound Device         0
adcc    Sound Device         0
usbd    USB Slave Device     0
root    Block Device         1
snor    MTD Device           0
pwm0    Miscellaneous Device 0
dmac0   Miscellaneous Device 0
i2c0    I2C Bus              0
pin     Miscellaneous Device 0
uart2   Character Device     0
uart0   Character Device     2
```

<!-- cn PDF p.22 -->

#### 2.6.6 Exemple de CUV {#266-uvc-example}

<!-- cn PDF p.22 -->

UVC (USB Video Class) fabrique un périphérique de capture vidéo USB. Rockchip RT-Thread implémente UVC 1.1, supporte MJPEG/YUYV et jusqu'à trois canaux composites UVC. Restrictions :

<!-- cn PDF p.22 -->

1. BULK seulement, pas de ISOC.

<!-- cn PDF p.22 -->

2. RK625 seulement.

<!-- cn PDF p.23 -->

Configuration UVC:

<!-- cn PDF p.23 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [*]   Enable composite device
            [*]     Enable to use device as UVC device
            [*]   Use to UVC device as RGB
            [ ]   Use to UVC device as DEPTH
            [ ]   Use to UVC device as IR
            (10240) uvc device max buffer length
```

<!-- cn PDF p.23 -->

Remarque :

<!-- cn PDF p.23 -->

1. Configurer RGB/DEPTH/IR selon le matériel. RK625 supporte RGB UVC; RK625 + RK1608 supporte trois canaux UVC.

<!-- cn PDF p.23 -->

2. uvc périphérique longueur de tampon max prend en charge 4K–16K. UVC est construit sur le cadre USB RT-Thread avec le fil, le pilote, la gestion tampon et la manipulation d'exception:

<!-- cn PDF p.23 -->

![Chiffre de la source chinoise (p.23)](/assets/localized/figures/en/8be9f0480af8629f726c.webp)

* Chiffre de la source chinoise (p.23)*

<!-- cn PDF p.23 -->

Figure 6. Architecture UVC.

<!-- cn PDF p.24 -->

Chaque canal UVC a ses propres demandes de traitement de fils VC/VS. Le pilote définit les descripteurs/résolutions, gère les états tampons, planifie les transferts vidéo et gère les exceptions. Le fil/le pilote communiquent avec RT-Thread OS Event; les pilotes UVC/USB via USB IO. Pour inspecter les journaux, connecter l'appareil, ouvrir la caméra dans le logiciel d'aperçu de l'hôte, et observer les journaux série après initialisation de la caméra:

<!-- cn PDF p.24 -->

```text
[...1...]
INF: uvc(1) set format fcc 1196444237 width 640 height 480
VIDEO_OPEN(1)
INF: uvc(1) open camera device...
Open camera id width height 1 640 480
[...2...]
INF: uvc(1) buffer(0) addr 0x2006787c
INF: uvc(1) buffer(1) addr 0x2006987c
INF: uvc(1) buffer(2) addr 0x2006b87c
INF: uvc(1) buffer(3) addr 0x2006d87c
INF: uvc(1) mjpeg header addr 0x20087c00
INF: uvc(1) buffer size 8064
[...]
[...3...]
VIDEO_CLOSE(1)
INF: uvc(1) close camera device...
Close camera id 1
close rgb success
[...]
[...4...]
uvc(1) buffer: (0-1) (1-1) (2-1) (3-2)
ERR: uvc(1) buffer overflow irq 0x000100f0
```

<!-- cn PDF p.24 -->

Log 1: caméra FCC, largeur/hauteur. Log 2: nombre de tampons, adresses et tailles; MJPEG imprime en outre les informations de tampons d'en-tête. Après les deux journaux, les données du capteur provoquent l'ordonnancement du tampon et le transfert de l'hôte. Log 3: host ferme Caméra. Log 4: AMCAP/GUVCView peut envoyer seulement EP Halt à la sortie, pas FermerCamera. EP Halt déclenche UVC Buffer Overflow; le gestionnaire ferme le canal tampon et arrête le transfert USB.

<!-- cn PDF p.24 -->

#### 2.6.7 Exemple de la WINUSB {#267-winusb-example}

<!-- cn PDF p.24 -->

WINUSB est un pilote USB générique Windows, fournissant des transferts en vrac sans installation séparée du pilote. Configuration & #160;:

<!-- cn PDF p.25 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as winusb device)  --->
            ({6860DC3C-C05F-4807-8807-1CA861CC1D66}) Guid for winusb
            (16384) winusb transfer length
```

<!-- cn PDF p.25 -->

list_device montre WINUSB:

<!-- cn PDF p.25 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
winusb   Miscellaneous Device 0
usbd     USB Slave Device     0
```

<!-- cn PDF p.25 -->

Démo de test PC Rockchip: https://redmine.rock-chips.com/attachments/1213728

<!-- cn PDF p.25 -->

#### 2.6.8 Exemple de CDC_VCOM {#268-cdc_vcom-example}

<!-- cn PDF p.25 -->

CDC_VCOM implémente un port série virtuel USB basé sur CDC-ACM pour l'envoi/réception de l'hôte. Configuration & #160;:

<!-- cn PDF p.25 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as CDC device)  --->
            (512) virtual com thread stack size
            (128) virtual com rx buffer size
            [ ]   Enable to use dma for vcom tx
            (32021919830108) serial number of virtual co
            (14)  serial number length of virtual com
            (1000) tx timeout(ticks) of virtual com
```

<!-- cn PDF p.25 -->

RT-Thread 3.1.x modifications de console du système USB:

<!-- cn PDF p.25 -->

```text
diff --git a/components/libc/compilers/newlib/libc.c b/components/libc/compilers/newlib/libc.c
index 2234c36f98..07ba2bafeb 100644
--- a/components/libc/compilers/newlib/libc.c
+++ b/components/libc/compilers/newlib/libc.c
@@ -23,6 +23,7 @@ int   _EXFUN(putenv,(char *__string));

 int libc_system_init(void)
 {
+    rt_console_set_device("vcom");
 #if defined(RT_USING_DFS) & defined(RT_USING_DFS_DEVFS) & defined(RT_USING_CONSOLE)
     rt_device_t dev_console;

@@ -47,4 +48,4 @@ int libc_system_init(void)

     return 0;
 }
-INIT_COMPONENT_EXPORT(libc_system_init);
+INIT_APP_EXPORT(libc_system_init);
```

<!-- cn PDF p.26 -->

RT-Thread 4.1.x Les modifications de console USB nécessitent une configuration POSIX:

<!-- cn PDF p.26 -->

```text
RT_USING_POSIX_FS [=y]
RT_USING_POSIX_DEVIO [=y]
RT_USING_POSIX_STDIO [=y]
diff --git a/components/libc/posix/io/stdio/libc.c b/components/libc/posix/io/stdio/libc.c
index cc891574f3..b12e24610b 100644
--- a/components/libc/posix/io/stdio/libc.c
+++ b/components/libc/posix/io/stdio/libc.c
@@ -20,6 +20,7 @@

 int libc_system_init(void)
 {
+    rt_console_set_device("vcom");
 #ifdef RT_USING_POSIX_STDIO
     rt_device_t dev_console;

@@ -31,7 +32,8 @@ int libc_system_init(void)
 #endif /* RT_USING_POSIX_STDIO */
     return 0;
 }
-INIT_COMPONENT_EXPORT(libc_system_init);
+INIT_APP_EXPORT(libc_system_init);
```

<!-- cn PDF p.26 -->

Compatibilité CDC_VCOM : le périphérique Rockchip reçoit des données série de l'hôte mais ne peut pas les renvoyer correctement. Correction :

<!-- cn PDF p.26 -->

```text
Subject: [PATCH] [COMPONENTS]: drivers: usb: cdc_vcom: Fix connected state
The current cdc vcom driver depends the setup wValue of
the request CDC_SET_CONTROL_LINE_STATE to set the connected
state. Refer to CDC Spec V1.2 Chapter 6.3.12 SetControlLineState,
the Bit0 of the wValue is used to indicates to DCE if DTE
(Data Terminal Equipment, for example, a Personal Computer)
is present or not. However, some DTE always set the Bit0 of
the wValue to 0, this cause cdc vcom failed to send message to
DTE. This patch ignores the Bit0 of wValue, and set the
connected state to true directly if it receives the request
CDC_SET_CONTROL_LINE_STATE.

diff --git a/components/drivers/usb/usbdevice/class/cdc_vcom.c b/components/drivers/usb/usbdevice/class/cdc_vcom.c
index df5e03f54c..e201742747 100644
--- a/components/drivers/usb/usbdevice/class/cdc_vcom.c
+++ b/components/drivers/usb/usbdevice/class/cdc_vcom.c
@@ -463,7 +463,7 @@ static rt_err_t _interface_handler(ufunction_t func, ureq_t setup)
         _cdc_get_line_coding(func->device, setup);
         break;
     case CDC_SET_CONTROL_LINE_STATE:
-        data->connected = (setup->wValue & 0x01) > 0?RT_TRUE:RT_FALSE;
+        data->connected = RT_TRUE;
         RT_DEBUG_LOG(RT_DEBUG_USB, ("vcom state:%d \n", data->connected));
         dcd_ep0_send_status(func->device->dcd);
         break;
```

<!-- cn PDF p.27 -->

#### 2.6.9 Configuration de la vitesse du périphérique {#269-device-speed-configuration}

<!-- cn PDF p.27 -->

Par défaut, le périphérique est à haute vitesse. Pour forcer la pleine vitesse, par exemple pour les produits UAC, configurez #define RT_USING_USBD_SPEED_FULL.

<!-- cn PDF p.27 -->

#### 2.6.10 Configuration du point d'extrémité FIFO {#2610-endpoint-fifo-configuration}

<!-- cn PDF p.27 -->

Les FIFO Endpoint sont des ressources matérielles de contrôleur : tous les paramètres Rx partagent un RxFIFO, chaque paramètre Tx a son propre TxFIFO. La configuration est dans l'adaptateur et le code de carte DWC2. RK2118 par défaut dans rt-thread/bsp/rockchip/rk2118/board/common/board_base.c définissent g_usb_ep_pool pour 2 paramètres BULK, 2 ISOC et 2 INT simultanément.

<!-- cn PDF p.28 -->

```text
#ifdef RT_USING_USB_DEVICE
RT_WEAK struct ep_id g_usb_ep_pool[] =
{
    { 0x0,  USB_EP_ATTR_CONTROL,    USB_DIR_INOUT,  64,   ID_ASSIGNED   },
    { 0x1,  USB_EP_ATTR_BULK,       USB_DIR_IN,     1024, ID_UNASSIGNED },
    { 0x2,  USB_EP_ATTR_BULK,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
    { 0x3,  USB_EP_ATTR_ISOC,       USB_DIR_IN,     1024, ID_UNASSIGNED },
    { 0x4,  USB_EP_ATTR_ISOC,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
    { 0x5,  USB_EP_ATTR_INT,        USB_DIR_IN,     64,   ID_UNASSIGNED },
    { 0x6,  USB_EP_ATTR_INT,        USB_DIR_OUT,    64,   ID_UNASSIGNED },
    { 0xFF, USB_EP_ATTR_TYPE_MASK,  USB_DIR_MASK,   0,    ID_ASSIGNED   },
};
#endif
```

<!-- cn PDF p.28 -->

Configuration HAL FIFO: rt-thread/bsp/rockchip/common/drivers/drv_usbd.c. Les ensembles HAL_PCDEx_SetRxFiFo RxFIFO, HAL_PCDEx_SetTxFiFo TxFIFO; les deux utilisent des unités de 4 octets.

<!-- cn PDF p.28 -->

```text
static void usb_pcd_lowlevel_hw_init(struct PCD_HANDLE *pcd)
{
    uint8_t i;

    /* Initialize Low Level Driver */
    HAL_PCD_Init(pcd);

#ifndef RT_USB_DEVICE_UVC
    HAL_PCDEx_SetRxFiFo(pcd, 0x118);
#else
    /*
     * Set smaller RxFiFo for 3 * UVC interfaces, then
     * it can assign enough TxFiFo size (1024 Bytes)
     * for each UVC streaming IN endpoint to get higher
     * performance.
     */
    HAL_PCDEx_SetRxFiFo(pcd, 0x8C);
#endif

    /* Set TxFIFOs according to the g_usb_ep_pool array */
    for (i = 0; i < pcd->cfg.epNum + 1; i++)
    {
        if (g_usb_ep_pool[i].addr == 0xFF)
            break;

        if (g_usb_ep_pool[i].dir == USB_DIR_IN || g_usb_ep_pool[i].dir ==
USB_DIR_INOUT)
            HAL_PCDEx_SetTxFiFo(pcd, g_usb_ep_pool[i].addr,
                                (g_usb_ep_pool[i].maxpacket >> 2));
    }

    HAL_PCD_Start(pcd);
}
```

<!-- cn PDF p.29 -->

#### 2.6.11 Détection VBUS {#2611-vbus-detection}

<!-- cn PDF p.29 -->

Trois méthodes:
- Détection GPIO: USB_VBUS_PIN; RK2118 evb référence rt-thread/bsp/rockchip/rk2118/board/evb/board.h.
- Détection de PMIC: RT_USING_USB_PMIC_VBUS; RK2108 recording_pen référence rt-thread/bsp/rockchip/rk2108/board/recording_pen_v10/board.h.
- Détection USB PHY: RT_USING_BVALID_IRQ; RK2118 iotest référence rt-thread/bsp/rockchip/rk2118/board/iotest/board.h.

<!-- cn PDF p.29 -->

### 2.7 Exemples d'hôte USB {#27-usb-host-examples}

<!-- cn PDF p.29 -->

#### 2.7.1 Exemple de MSC hôte {#271-host-msc-example}

<!-- cn PDF p.29 -->

Configuration des composants du MSC hôte:

<!-- cn PDF p.29 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
        [*] Using USB host
        [*]   Enable Udisk Drivers
        (/)     Udisk mount dir (NEW)
        [ ]   Enable HID Drivers (NEW)
        [ ] Using USB device
        (4096) usb thread stack size
```

<!-- cn PDF p.29 -->

Configurez l'adaptateur Host pour le contrôleur de puces réel et la version RT-Thread. RT-Thread v3.1.x:

<!-- cn PDF p.29 -->

```text
RT-Thread rockchip common drivers  --->
    RT-Thread rockchip USB Host driver  --->
        [ ] DWC2 HCD Support
        [ ] EHCI HCD Support
        [ ] OHCI HCD Support
```

<!-- cn PDF p.29 -->

Remarque :

<!-- cn PDF p.29 -->

1. DWC2 HCD Support sélectionne l'adaptateur DWC2.

<!-- cn PDF p.29 -->

2. EHCI HCD Support et OHCI HCD Support sélectionnez USB2 Host EHCI/OHCI adaptateurs.

<!-- cn PDF p.30 -->

De RT-Thread v4.1.x, la configuration de l'adaptateur hôte est passée des pilotes de plate-forme communs aux pilotes de puces pour prendre en charge plusieurs ports Host simultanés. Exemple RK3506 avec les deux OTG0/1 comme hôtes:

<!-- cn PDF p.30 -->

```text
RT-Thread rockchip RK3506 drivers  --->
    Enable USB HOST  --->
        [*] Enable USB OTG HOST
        [*]   Enable USB OTG0 HOST
        [*]   Enable USB OTG1 HOST
```

<!-- cn PDF p.30 -->

Configuration du système de fichiers requise par le SMC:

<!-- cn PDF p.30 -->

```text
RT-Thread Components  --->
    [*] DFS: device virtual file system  ----
        [*]   Enable elm-chan fatfs
            elm-chan's FatFs, Generic FAT Filesystem Module  --->
```

<!-- cn PDF p.30 -->

RT-Thread ne prend actuellement en charge que les lecteurs USB FAT-32. Configuration du cache requise :

<!-- cn PDF p.30 -->

```text
RT-Thread rockchip common drivers  --->
    [*] Enable cache
```

<!-- cn PDF p.30 -->

Séquençage d'enregistrement/d'énumération du SMC hôte :

<!-- cn PDF p.31 -->

![Chiffre de la source chinoise (p.31)](/docs/rockchip-rtthread-usb/assets/cn-p031-figure-01.webp)

* Chiffre de la source chinoise (p.31)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
rt_device_register("usbh")
rt_usb_host_init()
rt_usbh_hub_init()
rt_usbh_class_driver_init()
rt_usbh_class_driver_register()
rt_device_init()
usb_hcd_init()
rt_usbh_hub_port_change()
rt_usbh_alloc_instance()
rt_usbh_hub_get_port_status()
rt_usbh_attach_instance()
rt_usbh_class_driver_find()
rt_usbh_class_driver_enable()
```

<!-- cn PDF p.31 -->

Graphique 7. Application Scène d'accès du SMC :

<!-- cn PDF p.31 -->

![Chiffre de la source chinoise (p.31)](/docs/rockchip-rtthread-usb/assets/cn-p031-figure-02.webp)

* Chiffre de la source chinoise (p.31)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
open()
read() -> dfs_file_read() -> dfs_elm_read() -> f_read() -> disk_read()
  -> rt_device_read() -> rt_udisk_read() -> rt_usb_hcd_pipe_xfer() -> drv_pipe_xfer()
write() -> dfs_file_write() -> dfs_elm_write() -> f_write() -> disk_write()
  -> rt_device_write() -> rt_udisk_write() -> rt_usb_hcd_pipe_xfer() -> drv_pipe_xfer()
```

<!-- cn PDF p.31 -->

Figure 8. Accès à l'application des dispositifs du SMC.

<!-- cn PDF p.32 -->

#### 2.7.2 Contrôle VBUS de l'hôte {#272-host-vbus-control}

<!-- cn PDF p.32 -->

La sortie VBUS 5V peut être contrôlée par GPIO. Ajoutez la macro correspondante GPIOBANK_PIN dans l'en-tête du tableau.

<!-- cn PDF p.32 -->

1. USB2.0 OTG Host VBUS GPIO: RK3506 EVB1 définit VBUS dans bsp/rockchip/rk3506-32/board/evb1/board.h.

<!-- cn PDF p.32 -->

```text
#define USB_OTG_HOST0_VBUS_PIN        BANK_PIN(GPIO_BANK1, 20)
#define USB_OTG_HOST1_VBUS_PIN        BANK_PIN(GPIO_BANK1, 24)
```

<!-- cn PDF p.32 -->

2. USB2.0 Hôte VBUS GPIO: RK3568 EVB1 définit VBUS dans bsp/rockchip/rk3568-32/board/rk3568_evb1/board.h.

<!-- cn PDF p.32 -->

```text
#define USB_HOST_VBUS_PIN        BANK_PIN(GPIO_BANK0, 6)
```


## Liens techniques depuis la source {#technical-links-from-the-source}

- [Référence PDF 1](https://www.rt-thread.org/document/site/programming-manual/device/device/)
- [Référence PDF 2](https://www.rt-thread.org/qa/forum.php?mod=viewthread&tid=5651&highlight=usb)
- [Référence PDF 3](https://github.com/RT-Thread/IoT_Board/tree/master/examples/10_component_usb_mouse)
- [Référence PDF 4](https://redmine.rock-chips.com/attachments/1758822)
- [Référence PDF 5](https://packages.rt-thread.org/detail.html?package=adbd)
- [Référence PDF 6](https://github.com/heyuanjie87/adbd)
- [Référence PDF 7](https://redmine.rock-chips.com/attachments/1217535)
- [Référence PDF 8](https://redmine.rock-chips.com/attachments/1213728)

{% endraw %}
