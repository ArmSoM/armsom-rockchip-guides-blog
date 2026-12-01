---
title: 'Logs d''initialisation USB Linux Rockchip: noyau 3.10 et 4.4'
description: 'Logs d''initialisation USB Linux Rockchip: noyau 3.10 et 4.4 — V1.1.1'
excerpt: 'Logs d''initialisation USB Linux Rockchip: noyau 3.10 et 4.4'
translation_key: 158-rockchip-usb-initialization-log
slug: 158-rockchip-usb-initialization-log
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: peripherals
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Logs d'initialisation USB Linux Rockchip: noyau 3.10 et 4.4

Référence de plate-forme ArmSoM de source chinoise RK-KF-YF-099 V1.1.1, couvrant les SDK et puces Linux listés 3.10/4.4. La liste historique des contrôleurs ne doit pas être généralisée aux puces non inscrites plus récentes ou à chaque ArmSoM. Vérifier le tableau, le BSP, le câblage USB et le noyau; aucune validation matérielle n'a été effectuée. Tous les journaux sont des exemples sources, pas des mesures ArmSoM. Aucun PDF en anglais ni aucune fiche technique indépendante n'ont été fournis; les journaux complets restent copiables.

Mise en garde : les deux paragraphes DWC3 décrivent les numéros de bus USB3.0/USB2.0 Root HUB dans un ordre qui soulève un conflit avec les entrées de journaux idProduct=0002/0003 adjacentes. La prose et les journaux sont conservés; vérifier les descripteurs réels plutôt que d'échanger silencieusement les numéros. Des orthographes de registre source comme wc_otg_hcd_suspend et ndroid_work sont également conservées.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Aperçu du sous-système USB Linux {#1-linux-usb-subsystem-overview}

Linux fournit des cadres de pilotes USB et des pilotes génériques à partir de la perspective hôte et périphérique. Le côté hôte comprend le noyau USB, les pilotes de contrôleur hôte, le pilote hub et les pilotes de la classe de périphériques. Le côté périphérique comprend le cadre Gadget, les pilotes de contrôle de périphérique et les pilotes de fonction spécifiques à la classe.

## 2. Contrôleurs USB SOC Rockchip {#2-rockchip-soc-usb-controllers}

| Chip / contrôleur | EHCI et OHCI | DWC2 | DWC3 |
| --- | --- | --- | --- |
| RV1108 | Y | Y | N |
| RK312X | Y | Y | N |
| RK3288 | Y | Y | N |
| RK322X | Y | Y | N |
| RK322XH | Y | Y | Y |
| RK3328 | Y | Y | Y |
| RK3366 | Y | Y | Y |
| RK3368 | Y | Y | N |
| RK3399 | Y | N | Y |

## 3. Amandes 3.10 {#3-kernel-310}

### 3.1 Copeaux pris en charge {#31-supported-chips}

Ce chapitre décrit les logs d'initialisation du noyau Linux 3.10 pour les plates-formes avec un noyau 3.10 SDK, y compris RV1108, RK312X, RK3288, RK322X, RK322XH, RK3328 et RK3368.

### 3.2 Registres côté hôte {#32-host-side-logs}

#### 3.2.1 CORE USB {#321-usb-core}

```text
01 [    0.959817]  usbcore: registered new interface driver usbfs
02 [    0.959890]  usbcore: registered new interface driver hub
03 [    0.960070]  usbcore: registered new device driver usb
...
```

Ce sont les trois premiers messages de module USB lors du démarrage du noyau Linux 3.10. La ligne 01 enregistre le système de fichiers USB, correspondant à /sys/bus/usb/ après un démarrage réussi. La ligne 02 enregistre le pilote de hub USB. La ligne 03 enregistre le pilote de périphérique USB générique, usb_generic_driver. Normalement, un périphérique USB correspond d'abord à usb_generic_driver comme un périphérique; après le succès, des interfaces sont créées. Appeler device_add() pour une interface déclenche la correspondance entre cette interface et son pilote.

#### 3.2.2 pilotes de la classe des appareils {#322-device-class-drivers}

```text
01 [    1.234947]  usbcore: registered new interface driver catc
02 [    1.235015]  usbcore: registered new interface driver kaweth
03 [    1.235109]  usbcore: registered new interface driver pegasus
04 [    1.235180]  usbcore: registered new interface driver rtl8150
05 [    1.235246]  usbcore: registered new interface driver r8152
06 [    1.235379]  usbcore: registered new interface driver hso
07 [    1.235451]  usbcore: registered new interface driver asix
08 [    1.235515]  usbcore: registered new interface driver ax88179_178a
09 [    1.235586]  usbcore: registered new interface driver cdc_ether
10 [    1.235656]  usbcore: registered new interface driver cdc_eem
11 [    1.235727]  usbcore: registered new interface driver dm9601
12 [    1.235793]  usbcore: registered new interface driver dm9620
13 [    1.235867]  usbcore: registered new interface driver smsc75xx
14 [    1.235996]  usbcore: registered new interface driver smsc95xx
15 [    1.236065]  usbcore: registered new interface driver gl620a
16 [    1.236132]  usbcore: registered new interface driver net1080
17 [    1.236197]  usbcore: registered new interface driver plusb
18 [    1.236266]  usbcore: registered new interface driver rndis_host
...
```

Ce sont des pilotes de la classe périphérique côté hôte, à savoir les pilotes hôtes pour les appareils USB individuels. Configurez-les à travers menuconfig.

```text
Location:
 |     -> Device Drivers
 |        -> USB support
 |        *** USB Device Class drivers ***
 |        < > xxx
 |        < > xxx
```

#### 3.2.3 pilotes de contrôleurs d ' hôtes {#323-host-controller-drivers}

##### 3.2.3.1 EHCI {#3231-ehci}

```text
01 [    1.243691]  ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
02 [    1.243722]  ehci-platform: EHCI generic platform driver
03 [    1.244307]  ehci-platform ff5c0000.usb: EHCI Host Controller
04 [    1.244358]  ehci-platform ff5c0000.usb: new USB bus registered, assigned bus number 3
05 [    1.244875]  ehci-platform ff5c0000.usb: irq 48, io mem 0xff5c0000
06 [    1.252401]  ehci-platform ff5c0000.usb: USB 2.0 started, EHCI 1.00
07 [    1.252526]  usb usb3: New USB device found, idVendor=1d6b, idProduct=0002
08 [    1.252561]  usb usb3: New USB device strings: Mfr=3, Product=2, SerialNumber=1
09 [    1.252593]  usb usb3: Product: EHCI Host Controller
10 [    1.252623]  usb usb3: Manufacturer: Linux 3.10.104 ehci_hcd
11 [    1.252654]  usb usb3: SerialNumber: ff5c0000.usb
12 [    1.253238]  hub 3-0:1.0: USB hub found
13 [    1.253284]  hub 3-0:1.0: 1 port detected
...
```

Le journal d'initialisation complet de l'EHCI fournit les informations de base du contrôleur, y compris le numéro d'interruption, l'adresse virtuelle du périphérique et la version du contrôleur. Le contrôleur est énuméré comme un USB2.0 Root HUB (hub 3-0:1.0) attribué BUS numéro 3.

##### 3.2.3.2 OHCI {#3232-ohci}

```text
01 [    1.253939]  ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
02 [    1.253970]  ohci-platform: OHCI generic platform driver
03 [    1.254316]  ohci-platform ff5d0000.usb: Generic Platform OHCI controller
04 [    1.254366]  ohci-platform ff5d0000.usb: new USB bus registered, assigned bus number 4
05 [    1.254456]  ohci-platform ff5d0000.usb: irq 49, io mem 0xff5d0000
06 [    1.308870]  usb usb4: New USB device found, idVendor=1d6b, idProduct=0001
07 [    1.308909]  usb usb4: New USB device strings: Mfr=3, Product=2, SerialNumber=1
08 [    1.308942]  usb usb4: Product: Generic Platform OHCI controller
09 [    1.308973]  usb usb4: Manufacturer: Linux 3.10.104 ohci_hcd
10 [    1.309004]  usb usb4: SerialNumber: ff5d0000.usb
11 [    1.309601]  hub 4-0:1.0: USB hub found
12 [    1.309648]  hub 4-0:1.0: 1 port detected
...
```

Le journal d'initialisation complet de l'OHCI donne les informations de base du contrôleur, y compris le numéro d'interruption, l'adresse virtuelle du périphérique et la version du contrôleur. Le contrôleur est énuméré comme un USB1.1 Root HUB (hub 4-0:1.0) assigné BUS numéro 4.

##### 3.2.3.3 Hôte DWC2 {#3233-dwc2-host}

```text
01 [    1.313609]  usb20_otg ff580000.usb: DWC OTG Controller
02 [    1.313660]  usb20_otg ff580000.usb: new USB bus registered, assigned bus number 5
03 [    1.313719]  usb20_otg ff580000.usb: irq 55, io mem 0x00000000
04 [    1.313833]  usb usb5: New USB device found, idVendor=1d6b, idProduct=0002
05 [    1.313868]  usb usb5: New USB device strings: Mfr=3, Product=2, SerialNumber=1
06 [    1.313900]  usb usb5: Product: DWC OTG Controller
07 [    1.313931]  usb usb5: Manufacturer: Linux 3.10.104 dwc_otg_hcd
08 [    1.313962]  usb usb5: SerialNumber: ff580000.usb
09 [    1.314523]  hub 5-0:1.0: USB hub found
10 [    1.314568]  hub 5-0:1.0: 1 port detected
11 [    1.315013]  usb20_host: version 3.10a 21-DEC-2012
...
```

Le journal d'initialisation DWC2 HOST complet donne le numéro d'interruption, l'adresse virtuelle du périphérique et la version du contrôleur (version 3.10a 21-DEC-2012). Il est énuméré comme un HUB racine USB2.0 (hub 5-0:1.0), attribué BUS numéro 5.

##### 3.2.3.4 Hôte DWC3 {#3234-dwc3-host}

```text
01 [    1.240046]  xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
02 [    1.240104]  xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 1
03 [    1.241268]  xhci-hcd xhci-hcd.0.auto: irq 99, io mem 0xff600000
04 [    1.241409]  usb usb1: New USB device found, idVendor=1d6b, idProduct=0002
05 [    1.241443]  usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
06 [    1.241477]  usb usb1: Product: xHCI Host Controller
07 [    1.241508]  usb usb1: Manufacturer: Linux 3.10.104 xhci-hcd
08 [    1.241539]  usb usb1: SerialNumber: xhci-hcd.0.auto
09 [    1.242232]  hub 1-0:1.0: USB hub found
10 [    1.242282]  hub 1-0:1.0: 1 port detected
11 [    1.242570]  xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
12 [    1.242617]  xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 2
13 [    1.242734]  usb usb2: New USB device found, idVendor=1d6b, idProduct=0003
14 [    1.242771]  usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
15 [    1.242803]  usb usb2: Product: xHCI Host Controller
16 [    1.242834]  usb usb2: Manufacturer: Linux 3.10.104 xhci-hcd
17 [    1.242865]  usb usb2: SerialNumber: xhci-hcd.0.auto
18 [    1.243408]  hub 2-0:1.0: USB hub found
19 [    1.243451]  hub 2-0:1.0: 1 port detected
...
```

DWC3 Host intègre un contrôleur XHCI. Ce journal d'initialisation complet donne le numéro d'interruption, l'adresse physique du contrôleur. La source décrit séparément le dénombrement des racines de USB3.0 (hub 1-0:1.0) et de USB2.0 (hub 2-0:1.0), avec les numéros de bus qui leur sont attribués.

## 4. Registres côté périphérique {#4-device-side-logs}

Dans le contexte source, Rockchip puces utilisant le noyau 3.10 SDK intégrer seulement DWC2 IP, donc DWC2 est le seul contrôleur de périphérique. Le noyau utilise le pilote dwc_otg_310 dans drivers/usb/dwc_otg_310.

### 4.1 Périphérique DWC2 {#41-dwc2-peripheral}

```text
01 [    1.312160]  usb20_otg: version 3.10a 21-DEC-2012
02 [    1.312963]  Core Release: 3.10a
03 [    1.312992]  Setting default values for core params
04 [    1.313179]  Using Buffer DMA mode
05 [    1.313207]  Periodic Transfer Interrupt Enhancement - disabled
06 [    1.313233]  Multiprocessor Interrupt Enhancement - disabled
07 [    1.313262]  OTG VER PARAM: 0, OTG VER FLAG: 0
08 [    1.313288]  ^^^^^^^^^^^^^^^^^Device Mode
...
```

Le journal d'initialisation de l'appareil-contrôleur fournit également des informations sur le contrôleur. Lignes 01 à 02 montrent la version du logiciel 3.10a 21-DEC-2012 et la version IP 3.10a.

Il affiche également le mode d'exploitation du contrôleur actuel et certains paramètres.

### 4.2 Registres de dénombrement périphérique DWC2 {#42-dwc2-peripheral-enumeration-logs}

```text
01 [    9.208851]  [otg id chg] last id -1 current id 64
02 [    9.208971]  rk_battery_charger_detect_cb , battery_charger_detect 6
03 [    9.308586]  Using Buffer DMA mode
04 [    9.308692]  Periodic Transfer Interrupt Enhancement - disabled
05 [    9.308710]  Multiprocessor Interrupt Enhancement - disabled
06 [    9.308729]  OTG VER PARAM: 0, OTG VER FLAG: 0
07 [    9.308745]  ^^^^^^^^^^^^^^^^^Device Mode
08 [    9.308774]  dwc_otg_hcd_resume, usb device mode
09 [    9.409073]  wc_otg_hcd_suspend, usb device mode
10 [    9.799241]  ***************vbus detect*****************
11 [    9.801964]  rk_battery_charger_detect_cb , battery_charger_detect 1
12 [    9.924721]  Using Buffer DMA mode
13 [    9.924755]  Periodic Transfer Interrupt Enhancement - disabled
14 [    9.924772]  Multiprocessor Interrupt Enhancement - disabled
15 [    9.924790]  OTG VER PARAM: 0, OTG VER FLAG: 0
16 [    9.924807]  ^^^^^^^^^^^^^^^^^Device Mode
17 [    9.924873]  *******************soft connect!!!*******************
18 [   10.038883]  USB RESET
19 [   10.129663]  ndroid_work: sent uevent USB_STATE=CONNECTED
20 [   10.133049]  USB RESET
21 [   10.256977]  android_usb gadget: high-speed config #1: android
22 [   10.257999]  android_work: sent uevent USB_STATE=CONFIGURED
23 [   10.297006]  mtp_open
...
```

C'est le journal de dénombrement périphérique DWC2 complet. La ligne 01 détecte un changement d'ID USB indiquant l'insertion du câble. Lignes 03 à 07 réinitialisent le contrôleur. La ligne 10 détecte VBUS. Les lignes 18 à 22 indiquent un dénombrement réussi et avisent Android de la connexion Gadget par le biais d'un événement UEVENT.

## 5. Amandes {#5-kernel-44}

### 5.1 Copeaux pris en charge {#51-supported-chips}

Ce chapitre décrit les journaux d'initialisation du noyau Linux 4.4 pour les plates-formes avec un noyau 4.4 SDK, y compris RK312X, RK3288, RK322X, RK322XH, RK3328, RK3366, RK3368 et RK3399.

### 5.2 Registres côté hôte {#52-host-side-logs}

#### 5.2.1 pilotes USB CORE et de classe de périphériques {#521-usb-core-and-device-class-drivers}

Comme dans Linux Kernel 3.10, USB enregistre le système de fichiers USB, le pilote de hub USB et le pilote de périphérique USB générique, produisant les mêmes logs. Les pilotes de la classe des périphériques utilisent également la même méthode de logs et de configuration que le noyau 3.10.

#### 5.2.2 pilotes de contrôleur d'hôte {#522-host-controller-drivers}

##### 5.2.2.1 EHCI {#5221-ehci}

```text
01 [    0.869076] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
02 [    0.869099] ehci-pci: EHCI PCI platform driver
03 [    0.869191] ehci-platform: EHCI generic platform driver
04 [    0.873032] ehci-platform ff5c0000.usb: EHCI Host Controller
05 [    0.873078] ehci-platform ff5c0000.usb: new USB bus registered, assigned bus number 2
06 [    0.873322] ehci-platform ff5c0000.usb: irq 44, io mem 0xff5c0000
07 [    0.883191] ehci-platform ff5c0000.usb: USB 2.0 started, EHCI 1.00
08 [    0.883418] usb usb2: New USB device found, idVendor=1d6b, idProduct=0002
09 [    0.883438] usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
10 [    0.883454] usb usb2: Product: EHCI Host Controller
11 [    0.883469] usb usb2: Manufacturer: Linux 4.4.103 ehci_hcd
12 [    0.883484] usb usb2: SerialNumber: ff5c0000.usb
13 [    0.884226] hub 2-0:1.0: USB hub found
14 [    0.884291] hub 2-0:1.0: 1 port detected
...
```

Le journal d'initialisation complet de l'EHCI fournit les informations de base du contrôleur, y compris le numéro d'interruption, l'adresse virtuelle du périphérique et la version du pilote de contrôleur. Le contrôleur est énuméré comme un USB2.0 Root HUB (hub 2-0:1.0) assigné BUS numéro 2.

##### 5.2.2.2 OHCI {#5222-ohci}

```text
01 [    0.884853] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
02 [    0.884897] ohci-platform: OHCI generic platform driver
03 [    0.885315] ohci-platform ff5d0000.usb: Generic Platform OHCI controller
04 [    0.885352] ohci-platform ff5d0000.usb: new USB bus registered, assigned bus number 3
05 [    0.885551] ohci-platform ff5d0000.usb: irq 45, io mem 0xff5d0000
06 [    0.940734] usb usb3: New USB device found, idVendor=1d6b, idProduct=0001
07 [    0.940763] usb usb3: New USB device strings: Mfr=3, Product=2, SerialNumber=1
08 [    0.940783] usb usb3: Product: Generic Platform OHCI controller
09 [    0.940800] usb usb3: Manufacturer: Linux 4.4.103 ohci_hcd
10 [    0.940815] usb usb3: SerialNumber: ff5d0000.usb
11 [    0.941546] hub 3-0:1.0: USB hub found
12 [    0.941597] hub 3-0:1.0: 1 port detected
...
```

Le journal d'initialisation complet de l'OHCI fournit les informations de base du contrôleur, y compris le numéro d'interruption, l'adresse virtuelle du périphérique et la version du pilote de contrôleur. Le contrôleur est énuméré comme un USB1.1 Root HUB (hub 3-0:1.0) assigné BUS numéro 3.

##### 5.2.2.3 Hôte DWC2 {#5223-dwc2-host}

```text
01 [    0.579425] ff580000.usb supply vusb_d not found, using dummy regulator
02 [    0.579500] ff580000.usb supply vusb_a not found, using dummy regulator
03 [    0.866540] dwc2 ff580000.usb: EPs: 10, dedicated fifos, 972 entries in SPRAM
04 [    0.867120] dwc2 ff580000.usb: DWC OTG Controller
05 [    0.867163] dwc2 ff580000.usb: new USB bus registered, assigned bus number 1
06 [    0.867211] dwc2 ff580000.usb: irq 43, io mem 0x00000000
07 [    0.867428] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002
08 [    0.867449] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
09 [    0.867466] usb usb1: Product: DWC OTG Controller
10 [    0.867480] usb usb1: Manufacturer: Linux 4.4.103 dwc2_hsotg
11 [    0.867495] usb usb1: SerialNumber: ff580000.usb
12 [    0.868254] hub 1-0:1.0: USB hub found
13 [    0.868303] hub 1-0:1.0: 1 port detected
...
```

Ce journal d'initialisation complet DWC2 HOST, comme les autres journaux de contrôleur hôte, donne le numéro d'interruption, l'adresse virtuelle du périphérique et certaines informations de configuration du contrôleur.

Le contrôleur DWC2 HOST est énuméré comme un USB2.0 Root HUB (hub 1-0:1.0), attribué BUS numéro 1.

##### 5.2.2.4 Hôte DWC3 {#5224-dwc3-host}

```text
01 [    0.942624] xhci-hcd xhci-hcd.7.auto: xHCI Host Controller
02 [    0.942662] xhci-hcd xhci-hcd.7.auto: new USB bus registered, assigned bus number 4
03 [    0.943032] xhci-hcd xhci-hcd.7.auto: hcc params 0x0220fe64 hci version 0x110 quirks 0x00210010
04 [    0.943107] xhci-hcd xhci-hcd.7.auto: irq 185, io mem 0xff600000
05 [    0.943357] usb usb4: New USB device found, idVendor=1d6b, idProduct=0002
06 [    0.943378] usb usb4: New USB device strings: Mfr=3, Product=2, SerialNumber=1
07 [    0.943395] usb usb4: Product: xHCI Host Controller
08 [    0.943410] usb usb4: Manufacturer: Linux 4.4.103 xhci-hcd
09 [    0.943425] usb usb4: SerialNumber: xhci-hcd.7.auto
10 [    0.944176] hub 4-0:1.0: USB hub found
11 [    0.944226] hub 4-0:1.0: 1 port detected
12 [    0.944647] xhci-hcd xhci-hcd.7.auto: xHCI Host Controller
13 [    0.944676] xhci-hcd xhci-hcd.7.auto: new USB bus registered, assigned bus number 5
14 [    0.944779] usb usb5: We don't know the algorithms for LPM for this host, disabling LPM.
15 [    0.944943] usb usb5: New USB device found, idVendor=1d6b, idProduct=0003
16 [    0.944963] usb usb5: New USB device strings: Mfr=3, Product=2, SerialNumber=1
17 [    0.944979] usb usb5: Product: xHCI Host Controller
18 [    0.944994] usb usb5: Manufacturer: Linux 4.4.103 xhci-hcd
19 [    0.945009] usb usb5: SerialNumber: xhci-hcd.7.auto
20 [    0.945718] hub 5-0:1.0: USB hub found
21 [    0.945766] hub 5-0:1.0: 1 port detected
...
```

DWC3 Host intègre un contrôleur XHCI. Ce journal d'initialisation complet donne le numéro d'interruption, l'adresse virtuelle du périphérique et la version du contrôleur. La source décrit séparément le dénombrement des racines de USB3.0 (hub 4-0:1.0) et de USB2.0 (hub 5-0:1.0) avec les numéros de bus qui leur sont attribués.

## 6. Registres côté périphérique {#6-device-side-logs}

Dans le cadre de la plateforme source, les puces autres que RK3399 intègrent DWC2 OTG IP, tandis que RK3399 intègre DWC3 OTG avec USB3.0. Les registres côté appareil sont donc examinés séparément. Dans le noyau 4.4, le pilote DWC2 est sous les pilotes/usb/dwc2 et le pilote DWC3 sous les pilotes/usb/dwc3.

### 6.1 Périphérique DWC2/DWC3 {#61-dwc2dwc3-peripheral}

Sous le noyau 4.4, lorsque vous démarrez sans câble USB, DWC2 en mode OTG produit les mêmes logs que DWC2 Host. En mode périphérique, il ne produit pas de sortie de log spéciale. DWC3 se comporte de la même façon.

### 6.2 Registres de dénombrement périphérique DWC2 {#62-dwc2-peripheral-enumeration-logs}

```text
01 [   18.566773] read descriptors
02 [   18.566811] read descriptors
03 [   18.566820] read strings
04 [   18.631141] dwc2 ff580000.usb: bound driver configfs-gadget
05 [   18.767106] dwc2 ff580000.usb: new device is high-speed
06 [   18.796143] android_work: sent uevent USB_STATE=CONNECTED
07 [   18.807125] dwc2 ff580000.usb: new device is high-speed
08 [   18.835990] dwc2 ff580000.usb: new address 1
09 [   18.871528] configfs-gadget gadget: high-speed config #1: b
10 [   18.871732] android_work: sent uevent USB_STATE=CONFIGURED
...
```

C'est le journal de dénombrement périphérique DWC2 complet. Lignes 01–03: Android commence la configuration Gadget. Lignes 04 à 05 : renseignements sur le dénombrement des contrôleurs. Ligne 06: le dénombrement réussit et Gadget envoie Connecté à Android par Uevent. Ligne 10 : Gadget envoie des messages configurés par Uevent, indiquant une configuration réussie.

### 6.3 Registres de dénombrement périphérique DWC3 {#63-dwc3-peripheral-enumeration-logs}

```text
01 [   13.924130] fusb302 4-0022: CC connected in 1 as UFP
02 [   14.061902] phy phy-ff770000.syscon:usb2-phy@e450.5: charger = USB_SDP_CHARGER
03 [   15.633013] fusb302 4-0022: PD disabled
04 [   15.635514] cdn-dp-fb fec00000.dp-fb: lanes count does not change: 0
05 [   15.651643] rockchip-dwc3 usb@fe800000: USB peripheral connected
06 [   19.811878] read descriptors
07 [   19.811923] read strings
08 [   19.938589] android_work: sent uevent USB_STATE=CONNECTED
09 [   19.973662] configfs-gadget gadget: super-speed config #1: b
10 [   19.974071] android_work: sent uevent USB_STATE=CONFIGURED
...
```

C'est le journal de dénombrement périphérique DWC3 complet. Ligne 01: FUSB302 détecte l'insertion de câbles. Ligne 02 : la détection du chargeur commence ; la source l'appelle un chargeur standard car il est connecté à un PC. Lignes 06–07: Android commence la configuration Gadget. Ligne 08 : le dénombrement réussit et Gadget envoie Connecté à Android via Uevent.

Lignes 09-10: USB Config réussit et Gadget envoie la notification de succès configurée à Android via Uevent.

{% endraw %}
