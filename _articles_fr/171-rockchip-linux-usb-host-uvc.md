---
title: 'Dépannage d''hôte USB Linux Rockchip : outils, pilotes, bande passante et latence'
description: 'Dépannage d''hôte USB Linux Rockchip : outils, pilotes, bande passante et latence — V1.0.0'
excerpt: 'Dépannage d''hôte USB Linux Rockchip : outils, pilotes, bande passante et latence'
translation_key: 171-rockchip-linux-usb-host-uvc
slug: 171-rockchip-linux-usb-host-uvc
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- UVC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Contenu technique complet de la Chine RK-PC-YF-493 V1.0.0. Son tableau de visionnement énumère toutes les puces Rockchip sauf les MCU et Linux4.19 ou plus tard, mais les méthodes de débogage spécifiques utilisent principalement Linux5.10. Ce n'est pas un support universel du noyau ou ArmSoM. Vérifier la configuration de la carte, SoC, SDK/BSP, contrôleur hôte, V4L2/libusb et caméra. Aucune commande matérielle ni aucun test ArmSoM n'ont été effectués. Il n'existe pas de PDF anglais correspondant; l'anglais/russe/allemand sont des traductions complètes utilisant les cinq chiffres de source chinoise.

> Problèmes de source et risques : H256 est conservé comme un nom de codec possible typo. L'attribution périodique à 95 % ou plus s'écarte de la contrainte USB2.0 80% indiquée dans la source, peut casser des dispositifs non périodiques sur le même bus et ne s'applique pas à xHCI; il ne s'agit pas d'une correction générale non validée. Haute fréquence fixe CPU/DDR et IDLE/autosuspend désactivée augmentent la puissance et la chaleur. Bind/unbind interrompt les services USB actifs. Sauvegarder d'abord et vérifier SDK, chemin de récupération et les cotes des composants.

> La source uvc-data.py accède à la ligne[0]/ligne[1] en supposant le format de l'analyseur, sans valider les lignes vides/courtes ou la syntaxe hexadécimale. L'économie de l'état et de l'image finale en ligne nécessite une vérification des données réelles. L'algorithme original est conservé; aucune extraction n'a été exécutée ou validée.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Débit de communication UVC {#1-uvc-communication-flow}

La figure 1 montre la communication UVC Linux. Le côté gauche identifie les modules USB Device UVC et les chemins du noyau ; le côté droit montre leurs homologues USB Host. Ce guide diagnostique les pilotes UVC côté hôte, principalement sur Rockchip Linux-5.10; les méthodes ne s'appliquent pas nécessairement à chaque noyau et ne diagnostiquent pas les applications UVC. Les applications hôtes peuvent communiquer via V4L2 avec le pilote UVC ou via libusb avec le pilote Devio USB générique. Rockchip prend en charge les deux; l'application détermine qui est utilisé.

![Figure technique de l'original chinois](/docs/rockchip-linux-usb-host-uvc/assets/cn-p004-figure-01.webp)

Graphique 1. Flux de communication UVC Linux

## 2. Outils de débogage courants UVC {#2-common-uvc-debugging-tools}

### 2.1 Analyseur de protocole USB {#21-usb-protocol-analyzer}

Un analyseur de protocole USB capte le trafic de bus en temps réel pour l'analyse des paquets et des protocoles. La figure 2 montre une connexion USB 2.0 typique : insérez l'analyseur entre l'appareil et l'hôte et installez le logiciel d'analyse correspondant sur le PC. C'est la façon la plus directe et efficace de déterminer si la faute est du côté de l'appareil ou de l'hôte.

![Figure technique de l'original chinois](/docs/rockchip-linux-usb-host-uvc/assets/cn-p005-figure-01.webp)

Graphique 2. Connexion de l'analyseur USB. Un analyseur aide à étudier ces problèmes courants de UVC:

1. Impossible d'ouvrir l'aperçu UVC.

2. Latence d'aperçu UVC.

3. Aperçu UVC congelé.

4. Statistiques sur les taux de trame et décodage des données d'image.

5. Défaillance du chargement du pilote UVC. Un analyseur ne convient pas à ces problèmes:

1. Qualité du signal USB.

2. Débranchement inattendu des UVC.

3. Erreurs de contrôleur USB EMI pendant la communication UVC. Utilisez un oscilloscope à large bande pour mesurer les diagrammes d'oeil USB, les signaux de poignée de main à grande vitesse et l'effondrement de la tension VBUS lors de l'analyse des problèmes de signal, des déconnexions inattendues et de l'IMI.

### 2.2 Outils de capture et d'analyse USB {#22-usbmon-capture-and-analysis-tools}

usbmon (USB monitor) est l'outil de saisie de paquets du noyau Linux. Il capture les échanges entre les pilotes de cœur USB et de classe comme UVC, et entre les pilotes de coeur USB et de contrôleur hôte. Analysez les paquets usbmon en utilisant l'analyseur de vusb ou Wireshark pour comprendre le traitement UVC du noyau et localiser les problèmes UVC/contrôleur-pilote. Le pilote est sous le pilote/usb/mon/. Activez-le comme suit :

1. Activez CONFIG_USB_MON dans le noyau.

2. Monter les débogueurs: monter -t debugfs none_debugs /sys/kernel/debug. Un message chargé signifie que les débogueurs sont déjà montés. La plupart des versions de Rockchip SDK permettent usbmon par défaut; vérifiez avec ls /sys/kernel/debug/usb/usbmon/. Télécharger l'analyseur vusb depuis l'installation de https://vusb-analyzer.sourceforge.net/download.html. Ubuntu: sudo apt-get installez l'analyseur vusb. L'exemple suivant utilise un périphérique UVC sur RK3588 EVB1 USB2 HOST0.

1. Vérifiez les numéros de bus USB visibles par usbmon. Nombres 1/2/3 etc. identifier les bus de plate-forme; chaque périphérique USB appartient à un bus. Le numéro 0 capture tous les bus. Suffixes s/t/u sélectionnez le format enregistré; u est normalement utilisé.

```text
console:/sys/kernel/debug/usb/usbmon # ls
0s  1s  1u  2t  3s  3u  4t  5s  5u  6t
0u  1t  2s  2u  3t  4s  4u  5t  6s  6u
```

2. Trouvez le bus de l'appareil à surveiller en utilisant lsusb, en distinguant les appareils par l'ID du fournisseur et l'ID du produit.

```text
console:/sys/kernel/debug/usb/usbmon # lsusb
Bus 005 Device 001: ID 1d6b:0002
Bus 003 Device 001: ID 1d6b:0001
Bus 002 Device 005: ID 046d:0823
Bus 001 Device 001: ID 1d6b:0002
Bus 006 Device 001: ID 1d6b:0003
Bus 004 Device 001: ID 1d6b:0001
Bus 002 Device 001: ID 1d6b:0002
```

Bus 002 signifie bus 2. ID 046d:0823 identifie l'appareil surveillé par l'ID du fournisseur/produit, de sorte que l'appareil utilise le bus 2.

3. Capturer le trafic avec usbmon: chat /sys/kernel/debug/usb/usbmon/2u &gt; /data/usbmon.mon

4. Analyser les paquets : vusb-analyseur usbmon.mon

### 2.3 v4l2-ctl {#23-v4l2-ctl}

v4l2-ctl contrôle les périphériques vidéo Linux V4L2 (/dev/video*), y compris la requête des formats pris en charge et la capture d'images avec une résolution et un format spécifiés. Le pilote Linux UVC utilise V4L2. Si l'on soupçonne l'application UVC, utiliser l'appareil avec v4l2-ctl pour exclure l'influence de l'application.

1. v4l2-ctl --list-devices liste tous les appareils, y compris tous les appareils vidéo enregistrés par V4L2.

Exemple :

```text
console:/ # v4l2-ctl --list-devices
UVC Camera (046d:0823) (usb-fc800000.usb-1):
        /dev/video21
        /dev/video22
```

Une caméra USB correspond à deux périphériques : capture d'images/vidéos et capture de métadonnées.

2. v4l2-ctl --list-formats-ext --device path/to/video_device liste les formats d'aperçu supportés pour l'appareil spécifié. Exemple :

```text
console:/ # v4l2-ctl --list-formats-ext --device /dev/video21
ioctl: VIDIOC_ENUM_FMT
        Index       : 0
        Type        : Video Capture
        Pixel Format: 'YUYV'
        Name        : YUYV 4:2:2
                Size: Discrete 640x480
                        Interval: Discrete 0.033s (30.000 fps)
                        Interval: Discrete 0.042s (24.000 fps)
                        Interval: Discrete 0.050s (20.000 fps)
                        Interval: Discrete 0.067s (15.000 fps)
                        Interval: Discrete 0.100s (10.000 fps)
                        Interval: Discrete 0.133s (7.500 fps)
                        Interval: Discrete 0.200s (5.000 fps)
         ......
```

3. v4l2-ctl --all --device path/to/video_device obtient toutes les informations sur le périphérique spécifié. Exemple :

```text
console:/ # v4l2-ctl --all --device /dev/video21
Driver Info:
        Driver name      : uvcvideo
        Card type        : UVC Camera (046d:0823)
        Bus info         : usb-fc800000.usb-1
        Driver version   : 5.10.198
        Capabilities     : 0x84a00001
                Video Capture
                Metadata Capture
                Streaming
                Extended Pix Format
                Device Capabilities
        Device Caps      : 0x04200001
                Video Capture
                Streaming
                Extended Pix Format
        ......
```

4. v4l2-ctl --device path/to/video_device --set-fmt-video=width=width,height=height,pixelformat=MJPG --stream-mmap --stream-to=path/to/output.jpg --stream-count=1 capture une image avec la résolution et le format choisis. Exemple : capturez une image 1920x1080 MJPG de video21 et enregistrez-la sous /sdcard/DCIM/.

```text
v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap --stream-to=/sdcard/DCIM/output_1920.jpg --stream-count=1
```

5. v4l2-ctl --device path/to/video_device --set-fmt-video=width=width,height=height,pixelformat=format --stream-mmap --stream-to=path/to/output --stream-count=number_of_frames_to_capture capture un flux à la résolution spécifiée. Exemple 1: capturez 100 images de 1920x1080 MJPG de video21 et enregistrez-les sous /sdcard/DCIM/.

```text
v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap --stream-to=/sdcard/DCIM/output.mjpg --stream-count=100
```

Exemple 2: capture en continu un flux MJPG 1920x1080 de la vidéo21.

```text
v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap
```

## 3. Interfaces de débogage UVC en noyau {#3-kernel-uvc-debugging-interfaces}

### 3.1 Interface de débogage du pilote UVC {#31-uvc-driver-debugging-interface}

Le pilote UVC est sous les pilotes/médias/usb/uvc. Son interface système-module permet dynamiquement des informations de trace, désactivées par défaut: /sys/module/uvcvideo/parameters/trace. Activez-le avec echo 0xffff &gt; /sys/module/uvcvideo/parameters/trace. Les messages utilisent KERN_DEBUG et peuvent être consultés avec dmesg. Pour les afficher sur le terminal série, changez de niveau printk : echo 8 &gt; /proc/sys/kernel/printk.

Désactiver dynamiquement la trace : echo 0 &gt; /sys/module/uvcvideo/paramètres/trace. L'exemple suivant montre une trace lors de l'ouverture de l'aperçu d'un périphérique UVC sur RK3588 USB2 HOST0:

```text
[   60.780597][  T477] uvcvideo: uvc_v4l2_open
[   60.843298][  T477] uvcvideo: Resuming interface 2
[   60.843318][  T477] uvcvideo: Resuming interface 3
[   60.852317][  T477] uvcvideo: uvc_v4l2_release
[   60.855127][  T477] uvcvideo: uvc_v4l2_open
[   60.877415][  T477] uvcvideo: Trying format 0x47504a4d (MJPG): 2592x1944.
[   60.877525][  T477] uvcvideo: Using default frame interval 100000.0 us (10.0
fps).
[   60.910575][  T477] uvcvideo: Device requested 3060 B/frame bandwidth.
[   60.910622][  T477] uvcvideo: Selecting alternate setting 11 (3060 B/frame
bandwidth).
[   60.913504][  T477] uvcvideo: Allocated 5 URB buffers of 32x3060 bytes each.
[   60.913836][  T477] uvcvideo: uvc_v4l2_poll
[   62.010310][    C0] uvcvideo: Frame complete (EOF found).
[   62.010438][    C0] uvcvideo: frame 1 stats: 1111/763/1876 packets,
1/1111/1876 pts (early initial), 1875/1876 scr, last pts/stc/sof
223854994/228661160/514
```

### 3.2 Interface de débogage V4L2 {#32-v4l2-debugging-interface}

Le pilote Linux UVC utilise V4L2 pour la file d'attente buf et la file d'attente buf entre le noyau et l'application. V4L2 implémente des tracepoints de traçage du noyau [1] pour les files d'attente buf, dequeue buf et buf. Activer les paramètres de Trace du noyau :

```text
Kernel hacking  --->
    [*] Tracers  --->
        [*]   Trace process context switches and events
        [*]   Enable uprobes-based dynamic events
        [*]   Trace gpio events：
```

V4L2 prend en charge ces traces :

```text
/sys/kernel/debug/tracing/events/vb2# ls
enable  filter  vb2_buf_done  vb2_buf_queue  vb2_dqbuf  vb2_qbuf
/sys/kernel/debug/tracing/events/v4l2]# ls
enable  v4l2_dqbuf  vb2_v4l2_buf_done   vb2_v4l2_dqbuf
filter  v4l2_qbuf   vb2_v4l2_buf_queue  vb2_v4l2_qbuf
```

Pour une utilisation détaillée, voir /sys/kernel/debug/tracing/README.

### 3.3 Réinitialisation dynamique du contrôleur USB {#33-dynamic-usb-controller-reinitialization}

/sys/bus/platform/drivers/[usb_controller_name]/bind, non lin. Remplacer [usb_controller_name] par le nom du contrôleur USB spécifique à la puce. Lorsque le transfert UVC échoue et ne peut pas se récupérer automatiquement, réinitialisez manuellement le contrôleur pour vérifier s'il est responsable. Exemple : RK3588 EVB1.

```text
/* USB2 HOST0/1 OHCI 控制器驱动 */
console:/sys/bus/platform/drivers/ohci-platform # ls
bind  fc840000.usb  fc8c0000.usb  uevent  unbind

/* USB2 HOST0/1 EHCI 控制器驱动 */
console:/sys/bus/platform/drivers/ehci-platform # ls
bind  fc800000.usb  fc880000.usb  uevent  unbind

/* USB3 OTG1_HOST 控制器驱动 */
console:/sys/bus/platform/drivers/xhci-hcd # ls
bind  uevent  unbind  xhci-hcd.8.auto

/* USB3 OTG0/1 控制器驱动 */
console:/sys/bus/platform/drivers/dwc3 # ls
bind  fc000000.usb  fc400000.usb  uevent  unbind

执⾏如下命令，可以重新初始化 USB2 HOST0 接⼝对应的 OHCI/EHCI 控制器
echo fc840000.usb > /sys/bus/platform/drivers/ohci-platform/unbind
echo fc800000.usb > /sys/bus/platform/drivers/ehci-platform/unbind
echo fc800000.usb > /sys/bus/platform/drivers/ehci-platform/bind
echo fc840000.usb > /sys/bus/platform/drivers/ohci-platform/bind
```

## 4. Méthodes de débogage UVC {#4-uvc-debugging-methods}

### 4.1 affinité du processeur d'interruption USB {#41-usb-interrupt-cpu-affinity}

Objectif: analyser et résoudre les taux d'aperçu corrompus ou d'images UVC instables sous une charge élevée causée par la manipulation lente des interruptions USB. Linux fournit /proc/irq/[irq_num]/smp_affinity_list pour l'affinité CPU/interruption; il contient une liste de CPU décimale. La numérotation du CPU commence à 0, comme CPU0 et CPU1. Exemple : lier l'interruption RK3588 EVB1 USB OTG0 à CPU1.

```text
console:/ # cat /proc/interrupts | grep dwc
153:         77          0          0          0          0          0          0
         0     GICv3 252 Level     dwc3
console:/ # echo 1 > /proc/irq/153/smp_affinity_list
```

### 4.2 Désactivation de l'UVC autosuperpendance {#42-disabling-uvc-autosuspend}

Objet: étudier les problèmes de compatibilité autosuspend de certains périphériques UVC sur Rockchip. Les commandes suivantes désactivent dynamiquement l'autosuperpend USB pour le diagnostic initial.

```text
for i in $(find /sys -name control | grep usb);
do echo on > $i;
echo "echo on > $i";
done;
```

Si la désactivation d'autosuspend résout le problème pour un périphérique particulier, cela indique l'incompatibilité autosuspend sur Rockchip. Modifier le pilote USB pour ajouter ce périphérique à la liste noire autosuspend. Linux-5.10 exemple pour VID,PID=0x05a3,0x9230:

```text
diff --git a/drivers/usb/core/quirks.c b/drivers/usb/core/quirks.c
index 76ac5d6555ae..d799e93b9a0d 100644
--- a/drivers/usb/core/quirks.c
+++ b/drivers/usb/core/quirks.c
@@ -322,6 +322,9 @@ static const struct usb_device_id usb_quirk_list[] = {
        /* Alcor Micro Corp. Hub */
        { USB_DEVICE(0x058f, 0x9254), .driver_info = USB_QUIRK_RESET_RESUME },

+       /* HD Camera Manufacturer */
+       { USB_DEVICE(0x05a3, 0x9230), .driver_info = USB_QUIRK_AUTO_SUSPEND },
```

Le tableau 1 énumère les périphériques UVC présentant des problèmes de compatibilité autosupend connus. Tableau 1. Caméra USB automatique suspendre la liste noire.

| Numéro de fournisseur (VID) | Identification du produit (IDP) | Fabricant |
| --- | --- | --- |
| 0x05a3 | 0x9230 | Microdia |
| 0x05a3 | 0x9320 | Microdia |
| 0x0c45 | 0x6321 | Sonix |
| 0x0c45 | 0x636a | Sonix |
| 0x0c45 | 0x636b | Sonix |
| 0x0c45 | 0x64ab | Sonix |
| 0x0c45 | 0x64ac | Sonix |
| 0x0e8d | 0x7668 | inconnu |
| 0x2bc5 | 0x051f | MediaTek |
| 0x1e10 | 0x4000 | Recherche Point Grey |
| 0x15aa | 0x1555 | Électronique de la voie d'engrenage |

### 4.3 Désactivation de l'IDLE CPU {#43-disabling-cpu-idle}

Objet: étudier les taux d'aperçu corrompus ou d'images instables causés par de longues latences de sortie CPU IDLE retardant les interruptions USB. Exemple RK3588 EVB1 :

```text
cpunum=$(cat /proc/cpuinfo | grep processor | wc -l)
for i in `seq 0 $(($cpunum-1))`
do
echo 1 > /sys/devices/system/cpu/cpu$i/cpuidle/state0/disable
echo 1 > /sys/devices/system/cpu/cpu$i/cpuidle/state1/disable
done
```

Les nœuds état* varient par plate-forme; RK3399, par exemple, supporte l'état0/1/2.

### 4.4 Fréquence fixe de CPU élevée {#44-fixed-high-cpu-frequency}

Objectif: analyser et résoudre les taux de trame UVC instables sous une charge élevée. Réglez le régulateur de CPU à la performance, ce qui maintient le CPU à sa plus haute fréquence pour une performance maximale.

```text
cpunum=$(cat /proc/cpuinfo | grep processor | wc -l)
for i in `seq 0 $(($cpunum-1))`
do
echo performance > /sys/devices/system/cpu/cpu$i/cpufreq/scaling_governor
done
```

### 4.5 Fréquence de DDR élevée fixe {#45-fixed-high-ddr-frequency}

Objet: étudier les défaillances de prévisualisation-démarrage, les taux d'aperçu corrompus ou les taux d'images instables causés par l'échelle de fréquence DDR. La plupart des plateformes Rockchip écaillent DDR pour économiser de l'énergie. Deux scénarios peuvent être affectés : une fréquence de DDR basse au démarrage de l'aperçu peut causer une défaillance intermittente du démarrage ; pendant l'aperçu, il peut causer une instabilité du taux d'image ou des images compressées corrompues. Deux méthodes fixent la fréquence de DDR la plus élevée. La méthode 1 est principalement utilisée pour le débogage et le décrochage au maximum, indépendamment de l'activité UVC. Méthode 2 convient à la production: le DDR reste au maximum seulement pendant que les UVC sont actifs, sinon la fréquence reste dépendante de la charge. Méthode 1: configuration en ligne de commande, en utilisant RK3588 comme exemple.

```text
console:/ # cd /sys/class/devfreq/dmc
console:/sys/class/devfreq/dmc # cat max_freq
2112000000
console:/sys/class/devfreq/dmc # echo userspace > governor
console:/sys/class/devfreq/dmc # echo 2112000000 > userspace/set_freq
```

Méthode 2: modifier le pilote UVC pour sélectionner la fréquence de DDR élevée [recommandé]. Linux-4.19 change & #160;:

```text
From 970e4749125d685dc03ea32e3ae77e6f0ab7cff7 Mon Sep 17 00:00:00 2001
From: "william.wu" <william.wu@rock-chips.com>
Date: Sat, 11 Nov 2023 15:41:10 +0800
Subject: [PATCH] media: uvcvideo: set system status to performance when stream
 on

For rockchip platforms, set performance frequency for the
memory controller when uvc stream on, and clear it after
uvc stream off. It can improve uvc streaming stability.

Signed-off-by: william.wu <william.wu@rock-chips.com>
Change-Id: I1dc0cf10c552bba2c3a0f8a1bb37d90f546eb4a3
---
 drivers/media/usb/uvc/uvc_video.c | 6 ++++++
 1 file changed, 6 insertions(+)

diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index ef3832b03709..d2158c94ae47 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -25,6 +25,8 @@
 #include <media/v4l2-common.h>
 #include "uvcvideo.h"
+#include <dt-bindings/soc/rockchip-system-status.h>
+#include <soc/rockchip/rockchip-system-status.h>

 /* ------------------------------------------------------------------------
  * UVC Controls
@@ -2149,6 +2151,7 @@ int uvc_video_enable(struct uvc_streaming *stream, int
enable)
        }

        uvc_video_clock_cleanup(stream);
+       rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
        return 0;
    }

@@ -2161,6 +2164,8 @@ int uvc_video_enable(struct uvc_streaming *stream, int
enable)
    if (ret < 0)
        goto error_commit;

+   rockchip_set_system_status(SYS_STATUS_PERFORMANCE);
+
    ret = uvc_init_video(stream, GFP_KERNEL);
    if (ret < 0)
        goto error_video;
@@ -2168,6 +2173,7 @@ int uvc_video_enable(struct uvc_streaming *stream, int
enable)
    return 0;

 error_video:
+   rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
    usb_set_interface(stream->dev->udev, stream->intfnum, 0);
 error_commit:
    uvc_video_clock_cleanup(stream);
--
2.34.1
```

Linux-5.10 change & #160;:

```text
From ab0546fdd01a8a8df0f15d0c648fa73aba76d173 Mon Sep 17 00:00:00 2001
From: William Wu <william.wu@rock-chips.com>
Date: Wed, 8 Nov 2023 09:49:48 +0800
Subject: [PATCH] media: uvcvideo: set system status to performance when stream
 on

For rockchip platforms, set performance frequency for the
memory controller when uvc stream on, and clear it after
uvc stream off. It can improve uvc streaming stability.

Signed-off-by: William Wu <william.wu@rock-chips.com>
Change-Id: I1dc0cf10c552bba2c3a0f8a1bb37d90f546eb4a3
---
 drivers/media/usb/uvc/uvc_video.c | 6 ++++++
 1 file changed, 6 insertions(+)
diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index 03dfe96bceba..79ffe93b19ae 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -20,6 +20,8 @@
 #include <media/v4l2-common.h>

 #include "uvcvideo.h"
+#include <dt-bindings/soc/rockchip-system-status.h>
+#include <soc/rockchip/rockchip-system-status.h>

 /* ------------------------------------------------------------------------
  * UVC Controls
@@ -2139,6 +2141,8 @@ int uvc_video_start_streaming(struct uvc_streaming *stream)
    if (ret < 0)
        goto error_commit;

+   rockchip_set_system_status(SYS_STATUS_PERFORMANCE);
+
    ret = uvc_video_start_transfer(stream, GFP_KERNEL);
    if (ret < 0)
        goto error_video;
@@ -2146,6 +2150,7 @@ int uvc_video_start_streaming(struct uvc_streaming *stream)
    return 0;

 error_video:
+   rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
    usb_set_interface(stream->dev->udev, stream->intfnum, 0);
 error_commit:
    uvc_video_clock_cleanup(stream);
@@ -2176,4 +2181,5 @@ void uvc_video_stop_streaming(struct uvc_streaming *stream)
    }

    uvc_video_clock_cleanup(stream);
+   rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
 }
--
2.34.1
```

### 4.6 Décodage des cadres UVC {#46-decoding-uvc-frames}

Objectif: analyser la corruption d'image dans l'aperçu ou l'enregistrement UVC pour distinguer le périphérique des problèmes d'hôte. Exemple : décoder les cadres MJPG d'un appareil photo UVC Logitech (idVendor=046d, idProduct=0823) supportant un transfert isochrone à bande haute. Capturer et décoder comme suit:

1. Utilisez un analyseur Ellisys USB2.0 pour capturer le trafic de bus USB lors de l'aperçu MJPG.

2. Exporter et enregistrer le texte comme indiqué dans la figure 3: Fichier -&gt; Exporter -&gt; Données sur les transactions -&gt; Texte.

3. Ouvrez le fichier Txt UVC dans un éditeur et localisez les informations en-tête selon le format de l'en-tête de charge utile dans la spécification UVC [2]. Dans la figure 4, la longueur de l'en-tête est 0x0C et les informations de l'en-tête sont 0x8C.

4. Passez les informations d'en-tête au script Python uvc-data.py pour analyser le fichier txt; le script enregistre automatiquement les images UVC sous forme de fichiers .jpg.

![Figure technique de l'original chinois](/docs/rockchip-linux-usb-host-uvc/assets/cn-p016-figure-01.webp)

Graphique 3. Données de l ' analyseur UVC

![Figure technique de l'original chinois](/docs/rockchip-linux-usb-host-uvc/assets/cn-p016-figure-02.webp)

Graphique 4. Données de texte UVC. script de décodage de cadre de Python uvc-data.py:

```text
# -*- coding: utf-8 -*-
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('--file', '-f', type=str, required=True, default='',
help='The txt format file of uvc data')
parser.add_argument('--header_len', '-l', type=str, required=True, default='',
help='Length of uvc header in bytes')
parser.add_argument('--header_info','-i', type=str, required=True, default='',
help='Information of uvc header')
parser.add_argument('--count', '-n', type=int, default=10, help='The count of images to saved')
args = parser.parse_args()

def get_photo(cnt = 0):
    src = open(args.file, 'r')
    uvc_header_len = int(args.header_len, 16)
    uvc_header_info = int(args.header_info, 16)
    uvc_header_even_frame = uvc_header_info & 0xFC
    uvc_header_even_frame_eof = uvc_header_even_frame | 0x02
    uvc_header_odd_frame = (uvc_header_info & 0xFC) | 0x01
    uvc_header_odd_frame_eof = (uvc_header_odd_frame | 0x02)
    pic = []
    num = 0
    eof = 0
    uvc_first_frame = 0
    uvc_payload_offset = 0

    print('UVC Header Length:        ', hex(uvc_header_len), 'Bytes')
    print('UVC Header EVEN Frame:    ', hex(uvc_header_even_frame))
    print('UVC Header EVEN Frame EOF:', hex(uvc_header_even_frame_eof))
    print('UVC Header ODD Frame:     ', hex(uvc_header_odd_frame))
    print('UVC Header ODD Frame EOF: ', hex(uvc_header_odd_frame_eof))

    for line in src:
        line = line.split(' ')
        data0 = int(line[0], 16)
        data1 = int(line[1], 16)

        if ((data0 == uvc_header_len) and
            ((data1 == uvc_header_even_frame) or (data1 ==
uvc_header_odd_frame))):
            uvc_payload_offset = uvc_header_len
            uvc_first_frame = 1
        elif ((data0 == uvc_header_len) and
            ((data1 == uvc_header_even_frame_eof) or
            (data1 == uvc_header_odd_frame_eof) or
            (data1 == ((uvc_header_even_frame_eof & 0x0F) | 0x10)) or
            (data1 == ((uvc_header_odd_frame_eof & 0x0F) | 0x10)))):
            uvc_payload_offset = uvc_header_len
            uvc_first_frame = 0
            eof = 1
        else:
            uvc_payload_offset = 0
            uvc_first_frame = 0
            eof = 0

        if (eof == 1 and uvc_first_frame == 1):
            path = 'photo_' + str(num) + '.jpg'
            print(path + ' Saved ' + str(len(pic)) + 'Bytes')
            dst = open(path, 'wb+')
            dst.write(bytes.fromhex(''.join(pic)))
            dst.close()
            num += 1
            pic = []
            eof = 0
            if (cnt != 0 and cnt == num):
                break
        if (len(line) > uvc_payload_offset):
            for i in range(uvc_payload_offset, len(line)):
                pic.append(line[i])

    src.close()

get_photo(args.count)
```

Exemple d'utilisation :

```text
# 查看 uvc-data.py 使⽤⽅法
# -f: 待解析的 uvc 数据⽂本⽂件，必要参数；
# -l: 待解析的  帧头⻓度，必要参数；
# -i: 待解析的 uvc 帧头信息，必要参数；
# -n：待解析和保存的 uvc 帧图像数量；
python uvc-data.py -h
usage: uvc-data.py [-h] --file FILE --header_len HEADER_LEN --header_info
HEADER_INFO [--count COUNT]

options:
  -h, --help            show this help message and exit
  --file FILE, -f FILE  The txt format file of uvc data
  --header_len HEADER_LEN, -l HEADER_LEN
                        Length of uvc header in bytes
  --header_info HEADER_INFO, -i HEADER_INFO
                        Information of uvc header
  --count COUNT, -n COUNT
                        The count of images to saved
# 解析 uvcdata.txt，uvc 帧头⻓度为 0x0c，uvc 帧头信息为 0x8c，保存 5 张图象
python uvc-data.py -f uvcdata.txt -l 0c -i 8c -n 5
UVC Header Length:         0xc Bytes
UVC Header EVEN Frame:     0x8c
UVC Header EVEN Frame EOF: 0x8e
UVC Header ODD Frame:      0x8d
UVC Header ODD Frame EOF:  0x8f
photo_0.jpg Saved 516573Bytes
photo_1.jpg Saved 827193Bytes
photo_2.jpg Saved 827585Bytes
photo_3.jpg Saved 3120193Bytes
photo_4.jpg Saved 188340Bytes
```

### 4.7 Optimisation du pilote UVC {#47-optimizing-the-uvc-driver}

1. Augmenter le nombre de URB UVC. Objectif: tolérer une plus grande latence d'interruption de contrôleur USB-réponse. Impact: URBs données de cadre tampon et augmenter la latence d'aperçu. Exemple Linux-4.19 :

```text
diff --git a/drivers/media/usb/uvc/uvcvideo.h b/drivers/media/usb/uvc/uvcvideo.h
index 96632cc58d77..3761946af110 100644
--- a/drivers/media/usb/uvc/uvcvideo.h
+++ b/drivers/media/usb/uvc/uvcvideo.h
@@ -173,7 +173,7 @@
 #define DRIVER_VERSION         "1.1.1"

 /* Number of isochronous URBs. */
-#define UVC_URBS               5
+#define UVC_URBS               32
 /* Maximum number of packets per URB. */
 #define UVC_MAX_PACKETS                32
 /* Maximum status buffer size in bytes of interrupt URB. */
```

2. Changer l'allocation de tampon UVC DMA de usb_alloc_coherent par défaut en kmalloc pour améliorer l'efficacité de lecture et d'analyse des logiciels. Impact: le pilote USB doit assurer la cohérence du cache DMA-buffer. Les pilotes USB Rockchip supportent déjà cette option par défaut; aucun changement de logiciel supplémentaire n'est nécessaire.

```text
diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index d2158c94ae47..fff3c710bc97 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -1604,7 +1604,7 @@ static void uvc_free_urb_buffers(struct uvc_streaming
*stream)
                struct uvc_urb *uvc_urb = &stream->uvc_urb[i];

                if (uvc_urb->buffer) {
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                        usb_free_coherent(stream->dev->udev, stream->urb_size,
                                        uvc_urb->buffer, uvc_urb->dma);
 #else
@@ -1651,7 +1651,7 @@ static int uvc_alloc_urb_buffers(struct uvc_streaming
*stream,
                        struct uvc_urb *uvc_urb = &stream->uvc_urb[i];

                        stream->urb_size = psize * npackets;
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                        uvc_urb->buffer = usb_alloc_coherent(
                                stream->dev->udev, stream->urb_size,
                                gfp_flags | __GFP_NOWARN, &uvc_urb->dma);
@@ -1768,7 +1768,7 @@ static int uvc_init_video_isoc(struct uvc_streaming
*stream,
                urb->context = uvc_urb;
                urb->pipe = usb_rcvisocpipe(stream->dev->udev,
                                ep->desc.bEndpointAddress);
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                urb->transfer_flags = URB_ISO_ASAP | URB_NO_TRANSFER_DMA_MAP;
                urb->transfer_dma = uvc_urb->dma;
 #else
@@ -1834,7 +1834,7 @@ static int uvc_init_video_bulk(struct uvc_streaming
*stream,

                usb_fill_bulk_urb(urb, stream->dev->udev, pipe, uvc_urb->buffer,
                                  size, uvc_video_complete, uvc_urb);
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                urb->transfer_flags = URB_NO_TRANSFER_DMA_MAP;
                urb->transfer_dma = uvc_urb->dma;
 #endif
```

## 5. Problèmes courants de CUV {#5-common-uvc-problems}

### 5.1 Prévisualiser la défaillance du démarrage {#51-preview-startup-failure}

Les échecs de pré-démarrage se répartissent généralement en cinq cas. Cas 1: Défaillance de la poignée de main haute vitesse USB. La plupart des appareils UVC fonctionnent uniquement à grande vitesse ou à super-vitesse. Si les problèmes de signal réduisent la connexion à pleine vitesse, l'aperçu ne peut pas fonctionner normalement. Inspectez le dénombrement USB sur le port série; un message à grande vitesse comme ce qui suit indique une défaillance de poignée de main.

```text
usb 3: new full-speed USB device number 3 using ohci-platform
usb 3: not running at top speed; connect to a high speed hub
```

Réparation : examiner les signaux de poignées de main à grande vitesse avec un oscilloscope pour déterminer la cause, puis combiner l'optimisation matérielle et le réglage du logiciel PHY-registrer. Cas 2 : Erreur de négociation de bande passante de contrôle/de contrôle de sondes UVC. Avant l'aperçu, l'hôte et l'appareil négocient en quatre étapes, comme le montre la figure 5 :

1. L'hôte envoie ses paramètres souhaités au périphérique (PROBE).

2. Le périphérique ajuste ces paramètres à ses capacités et les renvoie (PROBE).

3. Si Host accepte les paramètres, il les soumet (COMMIT).

4. Configuration des périphériques format, résolution, bande passante et autres paramètres selon le COMMIT Host.

![Figure technique de l'original chinois](/docs/rockchip-linux-usb-host-uvc/assets/cn-p021-figure-01.webp)

Graphique 5. Négociation des paramètres UVC. Réparation : capturez l'ensemble du dénombrement et de l'échange prévisualiser-démarrer à l'aide d'un analyseur ou d'un usbmon et vérifiez les négociations. Si le problème est confirmé par Probe/Commit, modifiez la logique de pilote ou d'application correspondante.

Cas 3 : fonctionnement anormal de l'hôte. USB 2.0 exige que l'hôte lance toutes les transactions; le périphérique ne peut pas envoyer les données spontanément. Si Host omet de diffuser en continu SetInterface ou n'envoie aucun paquet IN au point d'arrivée de Streaming, le périphérique ne peut pas transférer d'images. Réparation: capturez des transactions USB complètes avec un analyseur. Sans un, surveiller le comportement de l'hôte en utilisant la section usbmon.

Cas 4 : incompatibilité autosuffisante. Rockchip UVC Host permet d'enregistrer automatiquement la puissance par défaut, mais certains périphériques sont incompatibles et l'aperçu échoue. Voir la section sur l'autosuperpendance invalidante des UVC.

Cas 5 : L'échelle de DDR perturbe la capture. La fréquence de DDR basse augmente la latence du bus de contrôleur USB; dépasser la tolérance du transfert isochrone UVC peut empêcher le démarrage de l'aperçu. Voir la section sur la fréquence de DDR élevée.

### 5.2 Taux d'aperçu non stable {#52-unstable-preview-frame-rate}

Le taux de trame dépend du temps d'interruption-réponse USB, de la latence d'accès au bus USB, du temps de mesure du cadre UVC et d'autres facteurs. L'instabilité est plus prononcée sous une charge élevée. Réparation : utilisez les sections sur l'affinité d'interruption USB, désactivation CPU IDLE, haute fréquence CPU fixe et haute fréquence DDR fixe pour améliorer la réponse d'interruption, la latence du bus et les performances CPU.

### 5.3 Images de prévisualisation corrompues {#53-corrupted-preview-images}

La plupart des périphériques UVC utilisent le transfert USB isochrone : opportun mais peu fiable, sans retransmission de données perdues ou corrompues. Un analyseur accélère le diagnostic. Les formats incluent YUV non compressé et MJPG/H264/H256 compressé (orthographe source); les causes de corruption diffèrent. Cas 1: aperçu non compressé corrompu. Le pilote vérifie la taille complète du cadre et rejette un cadre dont la taille reçue diffère de la taille théorique, évitant ainsi la corruption des erreurs de bus physique ou des cadres perdus. Par conséquent, les problèmes de qualité du signal et le traitement isochrone retardé par le pilote contrôleur peuvent être initialement exclus. Étapes d'analyse :

1. Capturer continuellement le trafic non compressé-prévisualiser tout en regardant l'image. Sur la corruption, arrêtez rapidement l'analyseur, enregistrez les données et extraitz les images avec le script Python décrit dans la section de décodage du cadre.

2. Si les données capturées et les images décodées sont correctes, le problème est sur Host. Sinon, les données de source envoyées par le périphérique sont déjà anormales; enquêtez sur le périphérique.

3. Sur Host, prioriser la cohérence du cache avec le contrôleur USB DMA-buffer.

4. Utilisez v4l2-ctl capture pour vérifier l'implication de l'application. Cas 2: aperçu compressé corrompu. Cela est plus probable parce que la taille de l'image comprimée varie, de sorte que le pilote ne peut pas valider la taille réelle reçue. Étapes d'analyse :

1. Capturer en continu le trafic de pré-visualisation compressée tout en observant l'image. Lorsque la corruption survient, arrêtez rapidement la capture, enregistrez les données et utilisez le script Python de décodage pour extraire des images.

2. Si l'analyseur affiche des erreurs de transmission évidentes telles que des erreurs CRC ou des paquets incomplets, prioriser la qualité du signal USB.

3. Si les images décodées à partir de données de l'analyseur sont également corrompues, les données du bus physique sont déjà anormales. Localiser les transactions connexes. Si Host n'a envoyé aucun paquet IN sur plusieurs micro-images consécutives, un traitement isochrone retardateur de contrôle de Host peut être impliqué. Si le comportement de transfert d'hôte est normal, les données de source du périphérique peuvent être défectueuses; enquêtez plus loin sur le périphérique.

4. Si les images décodées par l'analyseur sont correctes, étudier la cohérence du cache DMA-contrôleur USB hôte, la priorité de bus USB/CPU (QOS), le traitement d'application UVC et d'autres facteurs.

5. Utilisez v4l2-ctl capture pour tester l'implication de l'application. Recours :

1. Problèmes de qualité du signal : mesurez le diagramme d'oeil USB HS et optimisez les paramètres matériels et de PHY du pilote selon le rapport [4].

2. Traitement isochrone de contrôleur retardé : utilisez l'affinité d'interruption, l'IDLE du processeur, les sections fixes de fréquence du processeur et les sections fixes de fréquence DDR pour améliorer la réponse d'interruption USB, la latence du bus et les performances du processeur.

3. Augmenter la priorité de bus USB/CPU (QOS).

### 5.4 Bande passante insuffisante avec plusieurs flux UVC {#54-insufficient-bandwidth-with-multiple-uvc-streams}

Une bande passante insuffisante se produit habituellement lorsque deux caméras UVC USB2.0 ou plus partagent un port Host à travers un hub : l'aperçu échoue et le noyau signale :

1. Journal d'erreur de l'hôte USB3.0

```text
usb 5-1.4: Not enough bandwidth for new device state.
usb 5-1.4: Not enough bandwidth for altsetting 11
VIDIOC_STREAMON: failed: No space left on device
```

2. Journal d'erreur de l'hôte USB2.0

```text
uvcvideo: Failed to submit URB 0 (-28).
VIDIOC_STREAMON: failed: No space left on device
```

Étude de cas : RK3588 USB2.0 L'hôte est élargi par un hub, avec Logitech HD C93 et UVC Camera (046d:0823) sur les ports en aval. Reproduction:

```text
# step1. 查看 UVC video 节点信息
console:/ # v4l2-ctl --list-devices
罗技⾼清⽹络摄像机 C93 (usb-fc880000.usb-1.1):
        /dev/video21
        /dev/video22

UVC Camera (046d:0823) (usb-fc880000.usb-1.4):
        /dev/video23
        /dev/video24

# step2. 两路 UVC 同时以分辨率 1920*1080 图像格式 MJPG ⽅式取流
console:/ # v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap &
console:/ # v4l2-ctl --device /dev/video23 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap &
# step3. video21 取流成功，但 video23 取流失败，串⼝提⽰log
console:/ # uvcvideo: Failed to submit URB 0 (-28).
console:/ # VIDIOC_STREAMON: failed: No space left on device
```

Analyse:

```text
# 查看 UVC 设备的端点信息
console:/ # cat /sys/kernel/debug/usb/devices
# 对应 罗技⾼清⽹络摄像机 C93 设备
T:  Bus=02 Lev=02 Prnt=02 Port=00 Cnt=01 Dev#=  3 Spd=480  MxCh= 0
D:  Ver= 2.00 Cls=ef(misc ) Sub=02 Prot=01 MxPS=64 #Cfgs=  1
P:  Vendor=046d ProdID=0891 Rev= 0.19
S:  Product=罗技⾼清⽹络摄像机 C930c
S:  SerialNumber=83FBB5EE
......
I:* If#= 1 Alt= 0 #EPs= 0 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
I:  If#= 1 Alt= 1 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS= 192 Ivl=125us
I:  If#= 1 Alt= 2 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
......
I:  If#= 1 Alt=10 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=2688 Ivl=125us
I:  If#= 1 Alt=11 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=3072 Ivl=125us

# 对应 UVC Camera (046d:0823) 设备
T:  Bus=02 Lev=02 Prnt=02 Port=03 Cnt=02 Dev#=  4 Spd=480  MxCh= 0
D:  Ver= 2.00 Cls=ef(misc ) Sub=02 Prot=01 MxPS=64 #Cfgs=  1
P:  Vendor=046d ProdID=0823 Rev= 0.10
S:  SerialNumber=7F65EA20
......
I:* If#= 3 Alt= 0 #EPs= 0 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
I:  If#= 3 Alt= 1 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS= 192 Ivl=125us
......
E:  Ad=81(I) Atr=05(Isoc) MxPS=1984 Ivl=125us
I:  If#= 3 Alt=10 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=3060 Ivl=125us
I:  If#= 3 Alt=11 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=3060 Ivl=125us
```

Les informations d'extrémité montrent que les deux caméras Logitech supportent la bande passante dynamique. La taille minimale de Maxpacket est de 192 octets pour les deux; la taille maximale est de 3072 et 3060 octets. Ici la taille du paquet Max est la charge utile maximale de l'appareil photo dans une micro-frame USB. La bande passante dynamique la modifie selon la résolution et le format. Activer la trace UVC comme décrit dans la section de débogage du pilote pour déterminer la bande passante sélectionnée au démarrage de l'aperçu.

```text
# 查看 UVC 设备占⽤的 USB 总线带宽信息
console:/ # echo 0xffff > /sys/module/uvcvideo/parameters/trace
console:/ # echo 8 > /proc/sys/kernel/printk
console:/ # v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap

# 罗技⾼清⽹络摄像机 C93 设备的 trace 关键信息如下：
uvcvideo: Selecting alternate setting 11 (3072 B/frame bandwidth).

# 同样的操作⽅法，UVC Camera (046d:0823) 设备的 trace 关键信息如下：
uvcvideo: Selecting alternate setting 11 (3060 B/frame bandwidth).
```

La trace montre que 1920*1080 MJPG nécessite 3072 B/frame pour Logitech HD C93 et 3060 B/frame pour caméra 046d:0823. Le cadre ici signifie une micro-cadre USB de 125 microsecondes. USB2.0 [5], section 5.6.4 Contraintes d'accès au bus de transfert isochrone, permet aux paramètres à haute vitesse d'affecter au plus 80 % d'une micro-image à des transferts périodiques. Ainsi, la limite est 125 us * 80% = 100us; le reste est réservé aux appareils non périodiques. La section 5.11.3 Calcul des délais de transaction pour les autobus indique ce qui suit :

```text
High-speed (Input)
Isochronous Transfer (No Handshake)
= (38 * 8 * 2.083) + (2.083 * Floor(3.167 + BitStuffTime(Data_bc))) +
Host_Delay
```

Le pilote USB Linux respecte strictement les exigences de l'USB 2.0. Sa mise en œuvre est la suivante :

```text
include/linux/usb/hcd.h
/*
 * Ceiling [nano/micro]seconds (typical) for that many bytes at high speed
 * ISO is a bit less, no ACK ... from USB 2.0 spec, 5.11.3 (and needed
 * to preallocate bandwidth)
 */
#define USB2_HOST_DELAY 5       /* nsec, guess */
#define HS_NSECS(bytes) (((55 * 8 * 2083) \
        + (2083UL * (3 + BitTime(bytes))))/1000 \
        + USB2_HOST_DELAY)
#define HS_NSECS_ISO(bytes) (((38 * 8 * 2083) \
        + (2083UL * (3 + BitTime(bytes))))/1000 \
        + USB2_HOST_DELAY)
#define HS_USECS(bytes)         NS_TO_US(HS_NSECS(bytes))
#define HS_USECS_ISO(bytes)     NS_TO_US(HS_NSECS_ISO(bytes))

drivers/usb/core/hcd.c
long usb_calc_bus_time (int speed, int is_input, int isoc, int bytecount)
{
        unsigned long   tmp;
        ......
        case USB_SPEED_HIGH:    /* ISOC or INTR */
                /* FIXME adjust for input vs output */
                if (isoc)
                        tmp = HS_NSECS_ISO (bytecount);
                else
                        tmp = HS_NSECS (bytecount);
        ......
}
```

En utilisant ce calcul, différentes tailles de paquets ISOC Max nécessitent ces heures de bus:

| Taille maximale du paquet (octets/uframe) | temps de bus(nous) |
| --- | --- |
| 256 | 5 |
| 640 | 13 |
| 1024 | 20 |
| 1920 | 37 |
| 3072 | 60 |

Deux appareils UVC en continu à bande passante élevée, comme 3072octets/uframe chacun, dépassent le maximum de USB2.0 de 100us et sont donc épuisés. Méthode 1: optimiser la politique d'attribution de la bande passante UVC [préféré]. Objectif: réduire une demande de bande passante maximale d'un appareil particulier. Impact : le taux de trame YUV non comprimé peut diminuer. Exemple Linux-5.10:

```text
diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index f6373d678d25..ee798b778255 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -1845,6 +1845,7 @@ static int uvc_video_start_transfer(struct uvc_streaming *stream,
        struct usb_interface *intf = stream->intf;
        struct usb_host_endpoint *ep;
        struct uvc_urb *uvc_urb;
+       struct usb_device *udev = interface_to_usbdev(intf);
        unsigned int i;
        int ret;

@@ -1866,6 +1867,13 @@ static int uvc_video_start_transfer(struct uvc_streaming *stream,
                /* Isochronous endpoint, select the alternate setting. */
                bandwidth = stream->ctrl.dwMaxPayloadTransferSize;

+               if ((le16_to_cpu(udev->descriptor.idVendor) == 0x2bdf) &&
+                   (le16_to_cpu(udev->descriptor.idProduct) == 0x0293) &&
+                   (bandwidth > 1600)){
+                       printk("UVC_DBG: limit bandwidth from %u to 1600B\n", bandwidth);
+                       bandwidth = 1600;
+               }
+
                if (bandwidth == 0) {
                        uvc_trace(UVC_TRACE_VIDEO, "Device requested null "
                                "bandwidth, defaulting to lowest.\n");
```

Méthode 2: porter la réservation de transfert périodique USB à 95 % ou plus pour augmenter la bande passante disponible. Impact: les dispositifs non périodiques sur le même bus, comme le stockage USB, peuvent ne plus fonctionner normalement. Restriction: sans objet pour USB3.0 Hôte xHCI. Exemple de pilote EHCI d'hôte USB2.0 :

```text
diff --git a/drivers/usb/host/ehci-hcd.c b/drivers/usb/host/ehci-hcd.c
index 8aff19ff8e8f..bed879a4ab5b 100644
--- a/drivers/usb/host/ehci-hcd.c
+++ b/drivers/usb/host/ehci-hcd.c
@@ -475,7 +475,7 @@ static int ehci_init(struct usb_hcd *hcd)
         * by default set standard 80% (== 100 usec/uframe) max periodic
         * bandwidth as required by USB 2.0
         */
-       ehci->uframe_periodic_max = 100;
+       ehci->uframe_periodic_max = 125;

        /*
         * hw default: 1K periodic list heads, one per frame.
```

Exemple USB2.0 Hôte DWC2 :

```text
diff --git a/drivers/usb/dwc2/hcd_queue.c b/drivers/usb/dwc2/hcd_queue.c
index b2e0721a3eb8..e8b394bd9aae 100644
--- a/drivers/usb/dwc2/hcd_queue.c
+++ b/drivers/usb/dwc2/hcd_queue.c
@@ -119,7 +119,7 @@ static int dwc2_check_periodic_bandwidth(struct
dwc2_hsotg *hsotg,
                 * High speed mode
                 * Max periodic usecs is 80% x 125 usec = 100 usec
                 */
-               max_claimed_usecs = 100 - qh->host_us;
+               max_claimed_usecs = 125 - qh->host_us;
        } else {
                /*
                 * Full speed mode
```

### 5.5 Latences d'aperçu {#55-preview-latency}

Le chemin d'image UVC est long, et la latence de chaque module affecte le délai total d'aperçu. Capturez d'abord le flux de démarrage entier pour localiser le goulot d'étranglement sur Device ou Host; pour Host, décomposez la latence des modules individuels. Étude de cas : Le tamponnage de l'hôte retarde un module de lumière structurée au MJPEG 1080P. APK libuvc reçoit des images du noyau et utilise la memcopie dans sa propre file d'attente, asynchrone au noyau , 10 URBs recevant des images cycliquement. Lent Host 1080P logiciel décodage et l'affichage signifie que le noyau et libuvc ont reçu et en attente 6-7 images avant que le premier est affiché. Ces cadres tamponnés causent le retard. Réparation : améliorer l'efficacité du logiciel de décodage d'Host et éviter le buffering d'image accumulé.

### 5.6 Problèmes d'IMI UVC {#56-uvc-emi-problems}

EMI est généralement lié au matériel de périphérique USB et peut perturber UVC, empêcher l'aperçu ou le gel. Linux Host rapporte généralement: usb usb1-port1: désactivé par hub (EMI?), réactivation... La détection fonctionne en vérifiant le port à plusieurs reprises activé dans le contrôleur Host, comme EHCI. Si un port devient soudainement désactivé alors que le registre de connexion signale encore un appareil, le pilote soupçonne EMI et l'enregistre. Ce message est une importante piste diagnostique, et non la preuve que l'IME a causé la faute. Recours :

1. Mesurez le diagramme des yeux USB avec un oscilloscope et fournissez le rapport aux ingénieurs du matériel et du lecteur USB. Utilisez-le pour ajuster les registres de circuits et de PHY pour améliorer la qualité du signal et le comportement EMI.

2. Mesurer les signaux DP/DM à une seule extrémité et différentiels. Un bruit excessif dégrade la qualité et peut déclencher l'IME. Trois options matérielles : (1) ajouter une étouffe en mode commun en série avec DP/DM; (2) améliorer le terrain partagé entre l'appareil et l'hôte; (3) utiliser un récipient USB hôte avec des zones de contact DP/DM plus grandes.

## 6. Références {#6-references}

1. kernel/Documentation/trace/trace.rst

2. Classe vidéo USB v1.1

3. Rockchip_Developer_Guide_USB_CN

4. Rockchip_Introduction_USB_SQ_Tool_CN

5. Spécifications USB 2.0

{% endraw %}
