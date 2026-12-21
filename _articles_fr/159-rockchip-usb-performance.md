---
title: 'Performances USB Rockchip: Hôte, Gadget et Transfert Boutonnières'
description: 'Performances USB Rockchip: Hôte, Gadget et Boutonnières de transfert — V1.1.1'
excerpt: 'Performances USB Rockchip: Hôte, Gadget et Transfert Boutonnières'
translation_key: 159-rockchip-usb-performance
slug: 159-rockchip-usb-performance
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

# Performances USB Rockchip: Hôte, Gadget et Transfert Boutonnières

Référence de la plateforme ArmSoM: Chinese RK-KF-YF-100 V1.1.1 couvre les séries 30, 31, 32, 33 et PX, Sofia et RV1108 avec Linux 3.10/4.4. Cela n'établit pas de soutien pour chaque carte ArmSoM. Vérifier la carte, SoC, BSP, câblage, contrôleur et noyau. Tous les chiffres de performance sont des exemples sources, pas des mesures ArmSoM; aucune validation matérielle n'a été effectuée. Aucun PDF en anglais n'existe dans la paire fournie; les quatre langues utilisent quatre chiffres du PDF en chinois.

Mises en garde : noms USB historiques, -400MBps?- Webcam 648×480 / UYV et bande passante KB/MB sans suffixe par seconde sont conservés, non affirmés comme normes actuelles. Source rm of=..., ehco et blkparse options de long-dash / un espace dans son chemin sont discutables et conservés pour la traçabilité; vérifier la syntaxe de l'outil réel avant utilisation. Le disque brut écrit, cache gouttes, modifications Gadget, CPU hors tension et les pare-feu désactivant affectent le système; ce sont des procédures de laboratoire source seulement, n'ont pas été exécutées, et nécessitent une configuration de test isolée. Le protocole HID=2 par rapport au commentaire du clavier reste également non résolu.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Taux de transfert USB théorique {#1-theoretical-usb-transfer-rates}

### 1.1 Flux de communication USB {#11-usb-communication-flow}

La figure 1-1 montre un modèle de communication USB en couches : la connexion hôte/appareil est constituée de connexions à plusieurs couches. La couche bus-interface fournit la connexion physique et envoie/reçoit des données. La couche de l'appareil est visible par le logiciel du système USB, qui l'utilise pour les opérations générales de l'appareil. La couche d'application peut fournir des fonctions supplémentaires à l'hôte par le biais de logiciels clients coopérants. La communication entre les appareils et les couches d'application est logique; la couche d'interface bus effectue sa communication physique correspondante.

![Chiffre source — PDF p4](/docs/rockchip-usb-performance/assets/cn-p004-figure-01.webp)

Graphique 1-1. Flux de communication USB

### 1.2 Taux de couche physique {#12-physical-layer-rate}

Le taux de couche physique est le taux sur le bus USB physique. La source historique énumère cinq taux standard : USB1.0, USB1.1, USB2.0, USB3.0 (USB3.1 Gen1) et USB3.1 Gen2. Le tableau 1-1 donne leurs taux maximaux.

| Version USB | Taux maximal | Désignation de la vitesse |
| --- | --- | --- |
| USB 1.0 | 1.5Mbps | Basse vitesse (faible vitesse) |
| USB 1.1 | 12Mbps | Vitesse maximale (vitesse totale) |
| USB 2.0 | 480Mbps | Haute vitesse (haute vitesse) |
| USB 3.0 (USB 3.1 Gen1) | 5Gbps | SuperSpeed(SuperSpeed) |
| USB 3.1 Gen2 | 10Gbps | Pas encore défini dans la source (Super-Speed+) |

### 1.3 Taux de la couche protocolaire {#13-protocol-layer-rate}

Les types de périphériques USB utilisent différents protocoles de classe: les disques utilisent la classe de stockage de masse USB sous-classe Transport en vrac, les caméras utilisent la classe vidéo USB et HID utilise la classe des périphériques d'interface humaine USB. Consultez USB-IF pour plus de spécifications. Les protocoles définissent différents formats de paquets ; certains nécessitent des paquets de commande et de poignée de main. Ils utilisent également différents types de transfert: les disques utilisent Bulk, les caméras Isochronous, HID Interrupt.

USB prend en charge quatre types:

- Contrôle : dénombrement sur connexion et autres opérations spécifiques à l'appareil.
- Interruption : petits transferts fiables avec des exigences de latence strictes, comme les claviers et les gamepads.
- Bulk: transferts fiables avec latence détendue, tels que les disques et les adaptateurs Ethernet.
- Isochrone: transfert en temps réel avec des exigences de fiabilité plus faibles, comme les caméras et l'audio.

Leur comportement en bus physique diffère moins de leurs mécanismes, de leur programmation, de leurs limites de bande passante et de leurs longueurs maximales de paquets. Le tableau 1-2 compare les quatre types de données.

[Lien source](http://www.usb.org/developers/docs/devclass_docs/)

| Type de transfert | USB 2.0 | USB 3.0 |
| --- | --- | --- |
| Contrôle | Max Packet: 64Bytes Burst:Non supportée Contrôle de débit OUT seulement(PING) | Max Packet: 512Bytes Burst:1 Contrôle de débit pris en charge(ERDY) |
| Interruption | Max Packet: 0  ☐ 1024 ×3 Bytes Max Transfer Speed:23.44MBps Burst:Non supporté Pas de contrôle de débit | Max Packet: 0 -0 1024 ×3 Bytes Max Transfer Speed:23.44MBps Burst:1 ~ 3 Prise en charge du contrôle de débit (ERDY) |
| En vrac | Max Packet: 512Bytes Max Transfer Speed:53.25MBps Burst:Non supporté contrôle de débit OUT seulement(PING) | Max Packet: 1024 Bytes Vitesse de transfert max: 400MBps? Burst:1 -16 Prise en charge du contrôle de débit (ERDY) |
| Isochrone | Max Packet: 0  ☐ 1024 ×3 Bytes Max Transfer Speed:23.44MBps Burst:Non supporté Pas de contrôle de débit | Max Packet: 0  ↓ 1024 ×16 × 3Bytes Vitesse de transfert maximale:375.04MBps Burst:1 ~ 16 Prise en charge du contrôle de débit(PING -> PING_RESPONSE) |

Le tableau 1-2 montre que les taux théoriques maximaux diffèrent selon le type de transfert. Les limites de type transfert et l'interaction entre les protocoles de classe de périphérique rendent le débit pratique beaucoup plus faible que le taux de bus physique.

### 1.4 Principaux facteurs de débit {#14-main-throughput-factors}

Le débit USB dépend principalement des facteurs suivants:

1. Qualité du signal. Évaluer le diagramme des yeux USB. Les mauvais signaux provoquent la perte de paquets et les réquisitions dans le bus physique, réduisant ainsi le débit.

2. Contrôleur AHB CLK et DMA Longueur de la rupture. Des CLK AHB plus élevés et des rafales DMA plus grandes peuvent améliorer l'efficacité du transfert DMA.

3. La fréquence du processeur affecte l'exécution de code et le memcpy. Une fréquence plus élevée peut améliorer l'efficacité du lecteur USB et de l'application et ainsi le débit.

4. URB (USB Request Block) est la taille du tampon de données demandée par transfert de contrôleur. Pour les exemples de sources classés comme MSC, comme le disque USB et le MTP USB, l'augmentation du tampon peut réduire les interruptions de transfert si les effets de stockage-bloc-taille sur les performances eMMC/NAND sont ignorés. La source donne un maximum de transferts uniques de 512KB pour DWC2 et 16MB - 1 octets pour DWC3.

5. Exécution de la lecture/écriture du stockage. Les appareils MSC tels que les disques dépendent à la fois du stockage hôte et du support disque USB.

6. Format du système de fichiers.

Les formats courants sont VFAT, EXT4 et NTFS. Dans la pile source, la couche de bloc noyau fusionne les petits blocs VFAT/EXT4 en 120K avant d'écrire, tandis que NTFS écrit depuis l'espace utilisateur sans cette fusion de bloc-couche. Avec les petites requêtes d'applications telles que 4KB, la vitesse de copie NTFS peut donc être significativement inférieure à VFAT/EXT4. Voir la section 2.1 pour l'analyse.

## 2. Analyse des performances de l'hôte USB {#2-usb-host-performance-analysis}

### 2.1 Débit du disque USB {#21-usb-disk-throughput}

Méthode d'essai. Supposons que l'insertion dans USB Host donne la partition suivante:

```text
/dev/block/sda1
```

Chemin de montage :

```text
/mnt/media_rw/0E64-5F76/
```

Hôte le chemin de fichier eMMC : /sdcard/. Les méthodes ci-dessous supposent ces chemins.

Utilisez un fichier d'essai suffisamment grand. Pour un EVB 3399 avec 4G DDR, la source recommande 2G; elle signale des taux inexacts avec 1024MB. Son explication est que proc/sys/vm/dirty_background_ratio est généralement de 5%, nécessitant 4G × 5% = 204.8MB pages sales avant la réécriture asynchrone. Ajouter conv=fsync à dd écrit des données mises en cache sur le disque.

Deux méthodes suivent. Méthode 1: manuellement ou avec cp copie d'un grand fichier comme un film, mesurez le temps écoulé et calculez le taux. Étape 1 crée le fichier de test avec dd pour l'étape 2.

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

Étape 2. - C'est l'opération de cp.

```text
echo 3 > /proc/sys/vm/drop_caches
time cp /mnt/media_rw/0E64-5F76/test /sdcard/.
```

Ceci teste la vitesse de lecture du disque. Inverser les chemins pour tester l'écriture. La méthode 2 utilise dd. Pour lire sur disque, l'étape 1 crée un fichier de test pour les copies suivantes.

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

Étape 2. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec blocs 4K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=4K count=256K
```

Étape 3. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec des blocs 64K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=64K count=16K
```

Étape 4. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec des blocs 128K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=128K count=8K
```

Étape 5. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec des blocs de 512K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=512K count=2K
```

Test d'écriture de disque USB : Étape 1. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec blocs 4K.

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=4K count=256K
```

Étape 2.

```text
rm of=/mnt/media_rw/0E64-5F76/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec des blocs 64K.

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

Étape 3.

```text
rm of=/mnt/media_rw/0E64-5F76/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec des blocs 128K.

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=128K count=8K
```

Étape 4.

```text
rm of=/mnt/media_rw/0E64-5F76/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec des blocs 512K.

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=512K count=2K
```

La méthode 1 mesure le débit réel de la copie des fichiers, mais combine le stockage hôte, le système de fichiers et les effets du contrôleur USB, de sorte qu'elle n'isole pas les performances du contrôleur. La méthode 2 supprime les effets de stockage/système de fichiers d'hôte pour mesurer le transfert de contrôleur à disque, mais le système de fichiers de périphérique USB affecte toujours la copie. L'accès aux nœuds de partition sd* sous /dev/ le contourne mais peut détruire les données existantes du disque : utilisez une extrême prudence. conv=fsync écrit des données mises en cache sur le disque ; des fichiers suffisamment volumineux réduisent également les effets de cache. La source recommande les deux méthodes : essayez la méthode 1, puis la méthode 2 si le débit est inférieur aux attentes pour localiser un goulot d'étranglement du contrôleur.

Résultats de la source originale avec dd: USB2.0 Hôte typiquement 25–35MBps; USB3.0 Hôte sans UAS typiquement 60–100MBps; disques UAS jusqu'à environ 350MBps. Les disques varient considérablement, et certains lisent 3 à 5 fois plus vite qu'ils n'écrivent. Testez plusieurs modèles et comparez les mêmes disques avec la même méthode sur Ubuntu PC.

RK3399/RK3328 USB3 prend en charge UASP (USB Attaché SCSI PROTOCOL), potentiellement améliorer grandement les performances. Le noyau CONFIG_USB_UAS (activé par défaut dans le noyau source3.10/4.4) et le support UAS disque sont requis. Les journaux de dénombrement indiquent si la SAMU est utilisée.

```text
[80373.513866] usb 4-1: new SuperSpeed USB device number 2 using xhci_hcd
[80373.534854] usb 4-1: New USB device found, idVendor=174c, idProduct=55aa
[80373.534871] usb 4-1: New USB device strings: Mfr=2, Product=3, SerialNumber=1
[80373.534873] usb 4-1: Product: CHIPFANCIER
[80373.534874] usb 4-1: Manufacturer: WINTOGO
[80373.534876] usb 4-1: SerialNumber: 000001485761816
[80373.537036] scsi host6: uas （说明将以UAS协议进⾏通信）
[80373.537648] scsi 6:0:0:0: Direct-Access    WINTOGO  CHIPFANCIER      0    PQ: 0 ANSI: 6
```

Exemple d'analyse et d'optimisation des résultats : RK3399 EVB lecture/écriture d'un disque USB3. D'autres scénarios peuvent utiliser la même méthode d'analyse.

Configuration de test source: RK3399 EVB, 2G DDR + 16G eMMC; SanDisk Type-C USB3.0 NTFS formaté 32G. Scénario : copie d'un grand fichier du disque USB3 vers eMMC en utilisant cp/dd. Carte USB /mnt/media_rw/0E64-5F76/, eMMC carte /sdcard/. Avec 4G DDR, la source recommande un fichier 2GB pour réduire les effets de cache; conv=fsync force les données mises en cache sur le disque et les fichiers volumineux réduisent également l'influence du cache. L'étape 1 crée un fichier de test 1GB avec dd pour la copie ultérieure.

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

Étape 2 teste la copie du disque USB3 vers eMMC. Avec un fichier de test 1GB, la source signale `0m48.42s real 0m00.29s user 0m18.17s system` ou `1024M/48 = 21MBps`, en dessous de son taux prévu de USB3.

Étape 3 copie directement de /dev/block/sda1 à /sdcard/test, contournant le système de fichiers disque USB. La source rapporte environ 20MBps et conclut que la copie lente n'est pas causée par le système de fichiers 3399 lui-même.

Étape 4 teste le disque USB et eMMC séparément avec dd. Commencez par la lecture du disque USB3; effacez les caches avant chaque commande.

```text
time cp /mnt/media_rw/0E64-5F76/test /sdcard/.
time cp /dev/block/sda1 /sdcard/test
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec blocs 4K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=4K count=256K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 14.183164 seconds, 72.2MB/s`. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec des blocs 64K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=64K count=16K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 12.546069 seconds, 81.6MB/s`. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec des blocs 128K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=128K count=8K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 12.601817 seconds, 81.3MB/s`. Effacer le cache avant chaque commande dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse de lecture des essais avec des blocs de 512K.

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=512K count=2K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 12.402147 seconds, 82.6MB/s`. Prochain test 3399 eMMC écriture; effacer les caches avant chaque dd.

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec blocs 4K.

```text
busybox dd if=/dev/zero of=/sdcard/test bs=4K count=256K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 39.525297 seconds, 25.9MB/s`

```text
rm of=/sdcard/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec des blocs 64K.

```text
busybox dd if=/dev/zero of=/sdcard/test bs=64K count=16K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 37.505206 seconds, 27.3MB/s`

```text
rm of=/sdcard/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec des blocs 128K.

```text
busybox dd if=/dev/zero of=/sdcard/test bs=128K count=8K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 37.461603 seconds, 27.3MB/s`

```text
rm of=/sdcard/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

Vitesse d'écriture de test avec des blocs 512K.

```text
busybox dd if=/dev/zero of=/sdcard/test bs=512K count=2K
```

Résultat de la source: `1073741824 bytes (1.0GB) copied, 37.086531 seconds, 27.6MB/s`. Les lectures de disque USB3 sont bonnes et similaires pour les petits blocs/grands blocs, tandis que toutes les écritures eMMC sont lentes. La source identifie le milieu eMMC comme le goulot d'étranglement. Ici, les écritures 4K/64K/128K/512K sont toutes lentes, mais il est dit que de nombreuses pièces Rockchip eMMC – et les disques USB3 – peuvent être lentes seulement à 4K. Si seulement 4K écrit sont lents, étudier plus loin la taille de ce bloc. L'étape 5 examine le comportement de cp et de la couche de bloc en utilisant la strace et la blktrace.

Trace cp avec la strace:

```text
strace cp /mnt/media_rw/0E64-5F76/test /sdcard/.
```

La source trouve que cp sur RK3399 lit/écrit des blocs 4KB. Utilisez blktrace pour inspecter la fusion de la couche de blocs. Paramètres importants liés aux copies :

```text
max_hw_sectors_kb
```

```text
max_sectors_kb
```

max_hw_sectors_kb et max_sectors_kb contrôlent la taille de bloc fusionnée écrite au stockage : généralement 120KB pour les disques USB et 512KB pour eMMC dans la source. Voies eMMC :

```text
/sys/block/mmcblk1/queue/max_hw_sectors_kb
/sys/block/mmcblk1/queue/max_sectors_kb
```

Disque USB & #160;:

```text
/sys/block/sda/queue/max_hw_sectors_kb
/sys/block/sda/queue/max_sectors_kb
```

Le disque USB max_hw_sectors_kb est défini dans ce code:

```text
drivers/usb/storage/scsiglue.c
/*limit the total size of a transfer to 120 KB */
.max_sectors =  240, （单位为block512 bytes）
```

Les calques supérieurs peuvent configurer ce paramètre ; par exemple chemin pour RK3399 Type-C1 :

```text
/sys/devices/platform/usb@fe900000/fe900000.dwc3/xhci-hcd.9.auto/usb4/4-1/4-1:1.0/host0/target0:0:0/0:0:0:0/max_sectors
```

Inspecter le programmeur d'entrées/sorties :

```text
rk3399:/data# cat /sys/block/mmcblk1/queue/scheduler
```

`noop [cfq]` sélectionne cfq, ce qui implique que la fusion de petits blocs doit se produire. Android inclut blktrace, mais il peut être désactivé. Modifier son fichier mk, construire l'outil et adb le pousser à /system/bin. Dans Android.mk, modifier la première ligne BUILD_BLKTRACE:= false à:

```text
BUILD_BLKTRACE:= true
```

Activer CONFIG_BLK_DEV_IO_TRACE dans le noyau pour utiliser blktrace:

```text
Kernel hacking  --->
    [*]Tracers  --->
        [*]  Support for tracing block IO actions
```

Exemple de procédure de capture blktrace:

1. Créer un répertoire pour les données capturées.

```text
mkdir /dev/blktrace
```

2. Démarrer la capture de blktrace.

```text
blktrace -d /dev/block/mmcxxx -o /dev/blktrace/blktrace &
```

/dev/block/mmcxxx est le dispositif de blocage en cours d'analyse, comme mmcblk1 sur 3399.

3. Exécuter la commande copie & #160;:

```text
busybox dd if=/dev/zero of=/data/test bs=4K count=256K
```

4. Arrête Blktrace. Après la copie, terminer son thread ; les données sont enregistrées sous /dev/blktrace. Utilisez -w pour arrêter après un nombre de secondes spécifié. Parse données capturées :

```text
blkparse –i /dev/blktrace/ blktrace.blktrace.0 –o /dev/blktrace/blkparse.txt
```

Les statistiques sources montrent que cfq fusionne des blocs 4k en 1024 secteurs, soit 512K, avant que eMMC ne rédige (figure 2-1).

![Chiffre source — PDF p14](/docs/rockchip-usb-performance/assets/cn-p014-figure-01.webp)

Figure 2-1. données de blktrace. La source conclut que la fusion de 3399 couches de blocs fonctionne correctement. Voir l'analyse des E/S liée à blktrace pour plus de détails.

La source répète --step5-- pour l'analyse du système de fichiers. VFAT/EXT4 fusionne des petits blocs dans le noyau ; son implémentation NTFS utilise FUSE, l'espace utilisateur écrit et la copie supplémentaire. Avec de petites requêtes telles que 4KB et CPU, NTFS peut être plus lent. RK3399 Android cp demande seulement 4KB, donc les disques NTFS USB3 fonctionnent souvent mal dans cette configuration.

Les facteurs d'optimisation sont la lecture/écriture du disque USB, le stockage hôte, la performance hôte-contrôleur, le format de système de fichiers, la taille de la demande d'application et la fréquence CPU. D'abord, localisez le goulot d'étranglement en utilisant ces méthodes, puis optimisez.

[Lien source](http://bean-li.github.io/blktrace-to-report/)

### 2.2 Débit Ethernet USB {#22-usb-ethernet-throughput}

Outil de test : iperf, un outil de performance réseau pour la qualité de bande passante TCP/UDP. Il mesure la bande passante maximale TCP, offre de nombreux paramètres et fonctionnalités UDP, et signale la bande passante, la variation de retard et la perte de paquets. Site officiel: https://iperf.fr/ ; téléchargements pour Windows, Android, Ubuntu et macOS: https://iperf.fr/iperf-download.php . Sur Ubuntu installez-le avec :

[Lien source](https://iperf.fr/iperf-download.php)

```text
sudo apt install iperf
```

Android peut installer iperf.apk. Instructions: https://iperf.fr/iperf-doc.php et http://man.linuxde.net/iperf . UDP est couramment utilisé pour mesurer les limites de bande passante, le jitter et la perte de paquets. Commencez par le taux de liaison théorique, p.ex. -b 100M pour un lien client/serveur 100Mbps. Ensuite, retestez en utilisant la bande passante mesurée; le jitter/loss devrait s'améliorer. La répétition donne une bande passante pratique stable.

Exemple de configuration UDP : serveur PC Ubuntu ; RK3399 USB2/USB3 Hôte connecté à UGREEN USB3 Ethernet, puis câble Ethernet sur le PC. Configurez l'adresse IPv4 du PC, le masque sous-net et la passerelle comme figure 2-2.

[Lien source](https://iperf.fr/iperf-doc.php)

![Chiffre source — PDF p16](/assets/localized/figures/en/895c5456d07ea3d60bc7.webp)

Graphique 2-2. Configuration IP PC Ubuntu. Valeurs de capture d'écran : méthode IPv4 **Manuel**, adresse `192.168.1.1`, masque sous-net `255.255.255.0`, passerelle `192.168.1.1`. Ce sont les paramètres de test source, pas les paramètres réseau universels. Puis lancez :

```text
wlf@wlf-ubuntu:~$ iperf -u -s
------------------------------------------------------------
Server listening on UDP port 5001
Receiving 1470 byte datagrams
UDP buffer size:  208 KByte (default)
------------------------------------------------------------
```

3399 client : d'abord, inspectez les informations de l'adaptateur Ethernet USB.

```text
eth1      Link encap:Ethernet  HWaddr 60:38:E0:E3:20:96
          inet6 addr: fe80::6238:e0ff:fee3:2096/64 Scope: Link
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 TX bytes:168
```

Configurez ensuite l'adresse IP :

```text
ifconfig eth1 192.168.1.2 up
```

Démarrer le test de bande passante :

```text
iperf -u -c 192.168.1.1 -b 1000M -t 60
```

-b est la bande passante UDP en bits/sec. La source recommande -b 100M pour les adaptateurs USB2.0 et -b 1000M pour USB3.0. Résultat Ethernet original UGREEN USB3.0:

```text
------------------------------------------------------------
Client connecting to 192.168.1.2, UDP port 5001
Sending 1470 byte datagrams
UDP buffer size:  208 KByte (default)
------------------------------------------------------------
[  3] local 192.168.1.2 port 40116 connected with 192.168.1.1 port 5001
[ ID] Interval       Transfer     Bandwidth
[  3]  0.0-60.0 sec  5.61 GBytes   803 Mbits/sec
[  3] Sent 4096616 datagrams
```

La même méthode donne environ 95Mbits/sec pour CISCO USB2.0 Ethernet. Taux de référence des sources dans les deux directions : USB2.0 Hôte 95–100Mbits/sec; USB3.0 Hôte 750–800Mbits/sec. Si un produit est court, inspecter les erreurs avec ifconfig et tcpdump; des erreurs excessives justifient des tests de diagramme oculaire USB pour vérifier la qualité du signal.

### 2.3 Débit de la caméra USB {#23-usb-camera-throughput}

Utilisez l'aperçu APK intégré de la caméra et exécutez logcat sur série pour inspecter le taux d'images en temps réel déclaré:

```text
CameraHal: debugShowFPS(622): Camera 1312 Frames, 30.000 FPS
```

Débogage du pilote UVC : activez la sortie de trace UVC.

```text
echo 0xffff > /sys/module/uvcvideo/parameters/trace
echo 8 > /proc/sysrq-trigger
```

Désactiver la trace UVC:

```text
ehco 0 > /sys/module/uvcvideo/parameters/trace
```

Inspecter les statistiques de décodage UVC. Le tableau 2-1 indique les taux maximums de cadre de la caméra USB de la source.

```text
cat /d/usb/uvcvideo/*/stats
```

|  | Format YUYV | Format MJPEG | Format H264 |
| --- | --- | --- | --- |
| USB 2.0 | 640×480 @30fps | 1280×720 @30fps | 1920×1080 @30fps |
| USB 3.0 | 640×480 @60fps | 1280×720 @60fps | 1920×1080 @60fps |

Ces taux supposent une caméra par contrôleur USB. Avec deux caméras ou plus, mesurez le résultat réel. La plupart des caméras utilisent des transferts isochrones. La source de la bande passante isochrone théorique USB2.0 est

23.44MBps, contre 375.04MBps pour USB3.0. Le taux maximal d'images dépend principalement de la capacité de sortie de la caméra et de la performance isochrone du pilote hôte. Vérifier a) sur un PC. Pour (b), considérez une priorité USB QOS plus élevée, une réponse d'interruption plus rapide, un contrôleur plus élevé AHB CLK et des éclatements DMA plus longs.

## 3. Analyse des performances du périphérique USB {#3-usb-device-performance-analysis}

### 3.1 Débit MTP USB {#31-usb-mtp-throughput}

Connectez la cible à un PC en mode MTP et copiez manuellement un fichier important, par exemple un film sur 1GB. Temps et calcul du taux moyen. Gardez le dispositif au ralenti sur son bureau et évitez de suspendre. Après la connexion, attendez que la numérisation media-library finisse (montrer logcat) avant de copier.

Test de la source: RK3399 BOX SDK Android N + noyau4.4. Lire signifie RK3399 → PC; écrire signifie PC → RK3399. 16K, 64K et 1M sont des longueurs tampons MTP Tx/Rx. Les carottes, grandes et petites, étaient fixées à leur fréquence maximale. Tableau 3-1: Taux de PMT SDK SDK RK3399 BOX.

|  | Lire 16K | Écrire 16K | Lire 64K | Écrire 64K | Lire 1M | Écrire 1M |
| --- | --- | --- | --- | --- | --- | --- |
| USB 2.0 | 24,7 MBps | 22,8 MBps | 22,8 MBps | 21,5 MBps | 24,7 MBps | 25.6 MBps |
| USB 3.0 | 65,6 MBps | 109,0 MBps | 71,3 Mops | 107,5 Mops | 87.3 MBps | 110,0 MBps |

Test de la source : prototype RK3126C, Android O + noyau4.4. Tableau 3-2: Taux de PMT.

|  | Lire 16K | Écrire 16K | Lire 64K | Écrire 64K |
| --- | --- | --- | --- | --- |
| USB 2.0 | 14,85 MBps | 7,1 Mops | 15,15 Mops | 7,8 Mops |

Analyse et optimisation des résultats :

MTP utilise le transfert en vrac. La source estime le volume de USB2.0 à environ 39MBps (10 transactions de 512 Bytes par 125μs) et de USB3.0 à 400MBps, mais le PMT pratique est beaucoup plus lent. La fréquence de CPU élevée fixe améliore la copie par rapport à l'échelle de fréquence. Les mauvaises performances de stockage limitent également sévèrement le PSG; voir la section 2.1. Le noyau4.4 expose le temps passé dans chaque vfs_read/vfs_write pendant MTP par l'intermédiaire de cette interface d'état :

```text
cat /sys/kernel/debug/usb_mtp/status
```

Réinitialiser les statistiques:

```text
echo 0 > /sys/kernel/debug/usb_mtp/status
```

Rhausser le contrôleur USB2 AHB CLK à 150MHz et maximiser DMA Burst peut améliorer l'efficacité et le débit de DMA. DWC2 supporte au maximum 512KB par transfert; DWC3 supporte 16MB - 1B. Les tampons MTP Tx/Rx plus grands réduisent les interruptions (source par défaut 64KB). La source recommande 64KB pour USB2 et 1MB pour USB3. Paramètres du module Kernel4.4:

- `/sys/module/usb_f_mtp/parameters/mtp_tx_req_len`: Longueur du tampon Tx, octets.
- `/sys/module/usb_f_mtp/parameters/mtp_tx_reqs`: nombre de tampons Tx.
- `/sys/module/usb_f_mtp/parameters/mtp_rx_req_len`: Longueur du tampon Rx, octets.

### 3.2 Débit USB MSC {#32-usb-msc-throughput}

Exemple: Linux4.4 RK3399 EVB USB3.0 MSC. Configurez le stockage de masse en tant que module.

```text
<*>   USB Gadget Support  --->
      <M>   USB Gadget Drivers
      <M>     Mass Storage Gadget
```

Appliquer ce patch noyau & #160;:

```text
index f3c7f15..5418d06 100644
--- a/arch/arm64/boot/dts/rockchip/rk3399.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399.dtsi
@@ -404,7 +404,7 @@
                        compatible = "snps,dwc3";
                        reg = <0x0 0xfe800000 0x0 0x100000>;
                        interrupts = <GIC_SPI 105 IRQ_TYPE_LEVEL_HIGH 0>;
-                       dr_mode = "otg";
+                       dr_mode = "peripheral";
                        phys = <&u2phy0_otg>, <&tcphy0_usb3>;
                        phy-names = "usb2-phy", "usb3-phy";
                        phy_type = "utmi_wide";
```

Construisez le noyau, puis les modules de stockage de masse:

```text
make ARCH=arm64 modules SUBDIRS=drivers/usb/gadget
```

Modules générés:

```text
libcomposite.ko
```

```text
usb_f_mass_storage.ko
```

```text
g_mass_storage.ko
```

Après le démarrage, utilisez dd pour créer lun0.img sous les données, puis chargez les modules.

```text
insmod libcomposite.ko
insmod usb_f_mass_storage.ko
insmod g_mass_storage.ko  file=/data/lun0.img removable=1
```

Connectez Ubuntu PC, format lun0 et accédez au stockage de masse depuis le PC. Utilisez la boucle suivante pour tester le taux de lecture :

```text
while true;
do time dd iflag=direct,nonblock if=/media/wlf/4625f014-95f3-419c-96c9-a38f91186eb2/test0 of=/dev/null bs=1024k count=400;
done
```

Mesurer le débit avec un analyseur d'agilent USB3.0 (figure 3-1).

![Chiffre source — PDF p22](/docs/rockchip-usb-performance/assets/cn-p022-figure-01.webp)

Graphique 3-1. Mesure du débit de USB3 agile. Résultats de la source : Écaillage RK3399, lecture de 250MBps; petites carottes désactivées et grosses carottes fixées à 1,8, 300MBps lus.

```text
3399 关闭⼩核
echo 0 > /sys/devices/system/cpu/cpu0/online
echo 0 > /sys/devices/system/cpu/cpu1/online
echo 0 > /sys/devices/system/cpu/cpu2/online
echo 0 > /sys/devices/system/cpu/cpu3/online

3399 定频⼤核
echo userspace > /sys/devices/system/cpu/cpu4/cpufreq/scaling_governor
echo 1800000 >  /sys/devices/system/cpu/cpu4/cpufreq/scaling_setspeed
```

La source conclut que la fréquence CPU affecte fortement le débit USB MSC : une fréquence plus élevée donne une vitesse de lecture plus élevée.

### 3.3 Sortie de la webcam Gadget USB {#33-usb-gadget-webcam-throughput}

Outils: AMCAP sur Windows; guvcview sur Ubuntu (installation avec sudo apt install guvcview). Les deux affichent des statistiques en temps réel.

Gadget Webcam nécessite à la fois un pilote de gadget UVC noyau et une application de manipulation UVC. Dans la génération source SDK, Kernel3.10/4.4 prend en charge les pilotes gadget mais seul RV1108 dispose d'un support de gadget UVC côté application; d'autres plateformes peuvent adapter RV1108 ou l'application de test de pilote uvc GitHub USB liée. Kernel3.10 UVC Gadget prend en charge les transferts isochrones et en vrac. Par défaut, 1KB est isochrone par micro-cadre de 125μs. Quatre configurations offrent des limites différentes de bande passante/taux d'images.

Configuration 1 (par défaut): isochrone 1KB par 125μs, bande passante maximale 8000KB, c'est-à-dire 7.8MB tel qu'écrit dans la source. Tableau 3-3: Taux maximums de cadre RV1108, configuration 1.

[Lien source](https://github.com/lintwins/uvc-gadget)

|  | Format YUYV | Format MJPG | Format H264 |
| --- | --- | --- | --- |
| USB 2.0 | 648×480 @12fps | 1920×1080 @30fps | 1920×1080 @30fps |

Configuration Gadget UVC 2: Isochronous 2KB par micro-cadre de 125μs. Appliquer le patch suivant. Une bande passante accrue peut provoquer un scintillement d'image; si cela se produit, envisager de soulever la priorité USB QOS, USB AHB CLK (aclk_peri et hclk_peri) au-dessus de 150MHz, et d'autres améliorations de l'efficacité DMA.

```text
diff --git a/drivers/usb/gadget/f_uvc.c b/drivers/usb/gadget/f_uvc.c
index 382536d..17eac12 100644
--- a/drivers/usb/gadget/f_uvc.c
+++ b/drivers/usb/gadget/f_uvc.c
@@ -37,7 +37,7 @@ static unsigned int streaming_interval = 1;
 module_param(streaming_interval, uint, S_IRUGO|S_IWUSR);
 MODULE_PARM_DESC(streaming_interval, "1 - 16");

-static unsigned int streaming_maxpacket = 1024;
+static unsigned int streaming_maxpacket = 2048;
```

Bande passante maximale: 16000KB, c.-à-d. 15.62MB dans la notation source. Tableau 3-4: Taux maximums de cadre RV1108, configuration 2.

|  | Format YUYV | Format MJPG | Format H264 |
| --- | --- | --- | --- |
| USB 2.0 | 648×480 @24fps | 1920×1080 @30fps | 1920×1080 @30fps |

Configuration Gadget UVC 3:

3KB isochrone par micro-cadre de 125μs. Appliquer le patch suivant. Une bande passante accrue peut provoquer un scintillement d'image; si cela se produit, envisager de soulever la priorité USB QOS, USB AHB CLK (aclk_peri et hclk_peri) au-dessus de 150MHz, et d'autres améliorations de l'efficacité DMA.

```text
diff --git a/drivers/usb/gadget/f_uvc.c b/drivers/usb/gadget/f_uvc.c
index 382536d..17eac12 100644
--- a/drivers/usb/gadget/f_uvc.c
+++ b/drivers/usb/gadget/f_uvc.c
@@ -37,7 +37,7 @@ static unsigned int streaming_interval = 1;
 module_param(streaming_interval, uint, S_IRUGO|S_IWUSR);
 MODULE_PARM_DESC(streaming_interval, "1 - 16");

-static unsigned int streaming_maxpacket = 1024;
+static unsigned int streaming_maxpacket = 3072;
```

Bande passante maximale: 24000KB, c.-à-d. 23.43MB dans la notation source. Tableau 3-5: Taux maximums RV1108, configuration 3.

|  | Format UYV | Format MJPG | Format H264 |
| --- | --- | --- | --- |
| USB 2.0 | 648×480 @30fps | 1920×1080 @30fps | 1920×1080 @30fps |

Configuration Gadget UVC 4: Transfert en vrac. Appliquer le patch suivant. Le mode en vrac ne supporte pas le changement de résolution, donc la source conseille contre lui lorsque plusieurs résolutions sont nécessaires.

```text
diff --git a/drivers/usb/gadget/f_uvc.c b/drivers/usb/gadget/f_uvc.c
index d146ce7..9eb7aad 100644
--- a/drivers/usb/gadget/f_uvc.c
+++ b/drivers/usb/gadget/f_uvc.c
@@ -45,7 +45,7 @@ static unsigned int streaming_maxburst;
 module_param(streaming_maxburst, uint, S_IRUGO|S_IWUSR);
 MODULE_PARM_DESC(streaming_maxburst, "0 - 15 (ss only)");

-static bool bulk_streaming_ep;
+static bool bulk_streaming_ep = true;
 module_param(bulk_streaming_ep, bool, S_IRUGO | S_IWUSR);
```

Bande passante maximale : 35MB dans la notation source. Tableau 3-6: Taux maximums de cadre RV1108, configuration 4.

|  | Format UYV | Format MJPG | Format H264 |
| --- | --- | --- | --- |
| USB 2.0 | 648×480 > 30fps | 1920×1080 > 30fps | 1920×1080 > 30fps |

### 3.4 Débit de la Rndis USB {#34-usb-rndis-throughput}

Rndis est TCP/IP sur USB : l'exécution de TCP/IP sur le périphérique le fait apparaître comme un adaptateur réseau. Essai avec iperf (section 2.2). Configuration du noyau pour Linux3.10 Android Gadget USB Rndis:

```text
Device Drivers  --->
   [*] USB support  --->
       <*>   USB Gadget Support  --->
           <*>   USB Gadget Drivers (Android Composite Gadget)  --->
                 Android Composite Gadget
```

Les nœuds sous /sys/class/android_usb/android0/f_rndis configurent l'adaptateur. Configuration Linux3.10 Ethernet Gadget USB Rndis :

```text
Device Drivers  --->
   [*] USB support  --->
       <*>   USB Gadget Support  --->
           <*>   USB Gadget Drivers (Ethernet Gadget (with CDC Ethernet support)) --->
                 Ethernet Gadget (with CDC Ethernet support)
```

Configuration de Linux4.4 Configfs USB Rndis :

```text
Device Drivers  --->
   [*] USB support  --->
       <*>   USB Gadget Support  --->
           <*>   USB Gadget Drivers (USB functions configurable through configfs) --->
                  [*]       RNDIS
```

Exemple: Linux3.10 Gadget Android USB Rndis journal de dénombrement:

```text
shell@android:/ # setprop sys.usb.config rndis
[ 2445.809337] rndis_function_bind_config MAC: 36:C8:78:69:C5:D3
[ 2445.809532] android_usb gadget: using random self ethernet address
[ 2445.809666] android_usb gadget: using random host ethernet address
[ 2445.812255] rndis0: MAC 0a:d4:f2:e3:c5:c7
[ 2445.812330] rndis0: HOST MAC ea:88:5c:93:9d:b5   如连接window，则对应windows以太网卡MAC
[ 2446.208233] DWC_OTG: ********soft connect!!!*****************************************
[ 2446.541253] android_usb gadget: high speed config #1: android
[ 2446.542681] android_work: sent uevent USB_STATE=CONFIGURED
```

Définir l'adresse IP et démarrer rndis:

```text
ifconfig rndis0 192.168.1.2 up
```

La source exige que 192.168.1.2 et le PC soient dans le même sous-réseau et décrit celui-ci comme étant 192.168.XX.XX; les masques sous-réseaux doivent également correspondre. Voir la section 2.2 pour la configuration/essai. La source suggère de désactiver Windows Firewall si ping échoue; conserver ceci comme un conseil historique isolé-test, pas une recommandation générale de sécurité.

Résultats originaux à grande vitesse (Super-Speed n'a pas été testé): Linux3.10 Gadget Android, télécharger 20Mbps/télécharger 40Mbps; Linux3.10 Gadget Ethernet, 100Mbps de deux façons; Linux4.4 Configfs, 100Mbps de deux façons. La source identifie Linux3.10 Android Gadget faible débit dans les deux directions comme un problème connu nécessitant l'optimisation.

### 3.5 Débit HID USB Gadget {#35-usb-gadget-hid-throughput}

Outils: Windows HidTest.exe, PortHelper1.7.exe ou API HID; Ubuntu hid_gadget_test de Linux3.10 Documentation/usb/gadget_hid.txt ou API HID. Source RK3188 Gadget HID test, case 1: report_length 512 octets, intervalle 1ms, fichier 10768KB, haute vitesse. PC → 3188: 249KBps; 3188 → PC: 125KBps.

[Lien source](http://www.signal11.us/oss/hidapi/)

Cas 2: report_length 512 octets, intervalle 125us, fichier 10768KB, haute vitesse. PC → 3188: 872KBps; 3188 → PC: 2659KBps. Le débit dépend principalement de l'intervalle HID report_length et de l'intervalle d'interruption-transfert. Le pilote source drivers/usb/gadget/hid.c ne fournit pas de descripteur HID; les développeurs doivent en implémenter un suivant Documentation/usb/gadget_hid.txt. Exemple de descripteur pour report_length 512octets :

```text
index 79afa82..a05ad79 100644
--- a/drivers/usb/gadget/hid.c
+++ b/drivers/usb/gadget/hid.c
@@ -271,10 +272,93 @@ MODULE_DESCRIPTION(DRIVER_DESC);
 MODULE_AUTHOR("Fabien Chouteau, Peter Korsgaard");
 MODULE_LICENSE("GPL");

+static struct hidg_func_descriptor rk_hidg_desc = {
+   .subclass       = 0, /* No subclass */
+   .protocol       = 2, /* Keyboard */
+   .report_length      = 512,
+   .report_desc_length = 38,
+   .report_desc        = {
+       0x06, 0x00, 0xFF,    /*USAGE_PAGE (Vendor Defined Page 1)*/
+       0x09, 0x01,     /*USAGE (Vendor Usage 1)*/
+       0xA1, 0x01,         /*COLLECTION (Application)*/
+       0x09, 0x02,     /*  USAGE (Vendor Usage 2)*/
+       0x09, 0x03,     /*USAGE (Vendor Usage 3)*/
+       0x15, 0x00,         /*LOGICAL_MINIMUM (0)*/
+       0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)*/
+       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x96, 0x00, 0x01, /* REPORT_COUNT (256) */
+       0x81, 0x02,         /*INPUT (Data,Var,Abs)  */
+       0x09, 0x04,     /*USAGE (Vendor Usage 4)*/
+       0x15, 0x00,         /*LOGICAL_MINIMUM (0)   */
+       0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)   */
+       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x96, 0x00, 0x01,   /*REPORT_COUNT (256)*/
+       0x91, 0x02,         /*OUTPUT (Data,Var,Abs) */
+       0xC0            /*END_COLLECTION*/
+   }
+};
```

Pour report_length 1024octets, changez-le comme suit:

```text
@@ -275,7 +275,7 @@ MODULE_LICENSE("GPL");
 static struct hidg_func_descriptor rk_hidg_desc = {
    .subclass       = 0, /* No subclass */
    .protocol       = 2, /* Keyboard */
-   .report_length      = 512,
+   .report_length      = 1024,
    .report_desc_length = 38,
    .report_desc        = {
        0x06, 0x00, 0xFF,    /*USAGE_PAGE (Vendor Defined Page 1)*/
@@ -285,13 +285,13 @@ static struct hidg_func_descriptor rk_hidg_desc = {
        0x09, 0x03,     /*USAGE (Vendor Usage 3)*/
        0x15, 0x00,         /*LOGICAL_MINIMUM (0)*/
        0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)*/
-       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x75, 0x20,         /*REPORT_SIZE (32)*/
        0x96, 0x00, 0x01, /* REPORT_COUNT (256) */
        0x81, 0x02,         /*INPUT (Data,Var,Abs)  */
        0x09, 0x04,     /*USAGE (Vendor Usage 4)*/
        0x15, 0x00,         /*LOGICAL_MINIMUM (0)   */
        0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)   */
-       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x75, 0x20,         /*REPORT_SIZE (32)*/
        0x96, 0x00, 0x01,   /*REPORT_COUNT (256)*/
        0x91, 0x02,         /*OUTPUT (Data,Var,Abs) */
        0xC0            /*END_COLLECTION*/
```

Régler l'intervalle d'interruption-transfert HID par bInterval dans hidg_hs_in_ep_desc et hidg_hs_out_ep_desc dans drivers/usb/gadget/f_hid.c. La source par défaut est 4 (1ms); le minimum est 1 (125us).

{% endraw %}
