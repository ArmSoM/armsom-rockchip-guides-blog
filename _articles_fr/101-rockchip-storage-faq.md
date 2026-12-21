---
title: 'FAQ complète de stockage de puces de roche: programmation, UBIFS, EMMC, NAND, SPI NOR et démarrage rapide'
description: 'FAQ complète de stockage de puces de roche: Programmation, UBIFS, EMMC, NAND, SPI NOR et démarrage rapide — RK-PC-YF-133 V2.2.0; MTD, FTL, CONT_READ, AUTO_MERGE.'
translation_key: 101-rockchip-storage-faq
slug: 101-rockchip-storage-faq
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- Stockage
- UBIFS
- EMMC
- SPI-NAND
- SPI NOR
excerpt: 'FAQ complète de stockage de puces de roche: Programmation, UBIFS, EMMC, NAND, SPI NOR et démarrage rapide — RK-PC-YF-133 V2.2.0; MTD, FTL, CONT_READ, AUTO_MERGE.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# FAQ complète de stockage de puces de roche: programmation, UBIFS, EMMC, NAND, SPI NOR et démarrage rapide

Cet article conserve le corps technique complet du chinois RK-PC-YF-133 / V2.2.0 PDF (pages 6–55): les dix chapitres, questions et réponses, journaux, commandes, paramètres, tables, correctifs et figures. Aucun équivalent anglais n'a été fourni. Anglais, russe et allemand traduisent entièrement le chinois; les quatre utilisent des chiffres chinois originaux avec des légendes localisées, pas de prétendues images anglaises. La source liste -tous les produits sans version noyau, tandis que les exemples couvrent plusieurs SoCs, SDKs et branches noyau. Cela n'établit pas de support sur chaque ArmSoM. Utilisez-le comme référence plate-forme: vérifier le modèle SoC, flash/EMMC et puissance/I/O, SDK/BSP, Loader, U-Boot, noyau, MTD/rkflash/rknand cadre et partitions. Tous les tests fournisseurs/clients, les taux et les chiffres d'endurance sont des exemples sources; aucune validation matérielle ArmSoM n'a été effectuée.

> Sécurité : exemples : effacement de l'appareil, ubiformat, programmation, repartitionnement, raccourcissement de la broche matérielle et accélération du timing. Ils peuvent causer une perte irréversible de données/identité, défaillance de démarrage et risque matériel. Ne pas exécuter directement sur les appareils de production; sauvegarder d'abord et vérifier le schéma/BSP. Cette page ne exécute aucune commande. Les ambiguïtés de source, y compris §2.13 TEST02 .bifs . n'ont pas de contrôle d'intégrité, deux champs EXT CSD nommé TYPE_B, §4.5 fopen avec des drapeaux de style ouvert, et des rubriques/chemins incohérents, sont conservés et documentés plutôt que de deviner.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau Linux de Rockchip](https://github.com/rockchip-linux/kernel) · [NOTES EDITORIELS](/docs/rockchip-storage-faq/EDITORIAL-NOTES.md)

<!-- Chinese PDF p.6 -->

## 1. Questions de programmation du firmware {#1-firmware-programming-issues}

<!-- Chinese PDF p.6 -->

### 1.1 Rôle du chargeur pendant la programmation {#11-role-of-loader-during-programming}

<!-- Chinese PDF p.6 -->

![1.1 Rôle du chargeur pendant la programmation: chiffre original chinois, page 6](/docs/rockchip-storage-faq/assets/cn-p006-figure-01.webp)

*1.1 Rôle du chargeur pendant la programmation : figure originale chinoise, page 6*

<!-- Chinese PDF p.6 -->

### 1.2 Erreurs d'outil Flash {#12-flash-tool-errors}

<!-- Chinese PDF p.6 -->

Interface de l'outil & #160;:

<!-- Chinese PDF p.6 -->

![1.2 Erreurs d'outil Flash: chiffre original chinois, page 6](/docs/rockchip-storage-faq/assets/cn-p006-figure-02.webp)

*1.2 Erreurs d'outil Flash: chiffre original chinois, page 6*

<!-- Chinese PDF p.6 -->

Journal des outils & #160;:

<!-- Chinese PDF p.6 -->

```text
18:05:40 125    Layer<1-1-2-3-1>:下载Boot成功
18:05:40 127    Layer<1-1-2-3-1>:等待Maskrom开始
18:05:40 552    Layer<1-1-2-3-1>:等待Maskrom成功
18:05:40 557    Layer<1-1-2-3-1>:测试设备开始
18:05:40 572    Layer<1-1-2-3-1>:测试设备成功
18:05:40 583    Layer<1-1-2-3-1>:校验芯⽚开始
18:05:40 592    Layer<1-1-2-3-1>:校验芯⽚成功
18:05:40 600    Layer<1-1-2-3-1>:获取FlashInfo开始
18:05:40 606    <LAYER 1-12-3-1> INFO:FlashInfo: 00 00 00 00 00 04 04 00 28 00 00
18:05:40 615    <LAYER 1-12-3-1> INFO:GetFlashInfo-->Emmc storage.
18:05:40 626    Layer<1-1-2-3-1>:获取FlashInfo成功
18:05:40 640    Layer<1-1-2-3-1>:准备IDB开始
18:05:40 645    <LAYER 1-12-3-1> ERROR:PrepareIDB-->No Found 1st Flash CS
18:05:40 663    Error:Layer<1-1-2-3-1>:准备IDB失败
18:05:40 686    Layer<1-12-3-1>: RunProc is ending, ret=0
```

<!-- Chinese PDF p.7 -->

Sortie UART du périphérique :

<!-- Chinese PDF p.7 -->

```text
ddr.bin log:     DDR Version V1.30 20191125
ddr.bin log:     REG2C: 0x00000031, 0x00000031
ddr.bin log:     In
ddr.bin log:     451MHz
ddr.bin log:     DDR2
ddr.bin log:     Col=10 Bank=2 Row=13 Size=64MB
ddr.bin log:     msch:0
ddr.bin log:     OUT
usbplug log:     Boot1 Release Time: Dec  7 2020 11:25:17, version: 1.25
usbplug log:     chip_id:000000,0
usbplug log:     DPLL = 1300 MHz
usbplug log:     ...nandc_flash_init enter...
usbplug log:     No.1 FLASH ID:ff ff ff ff ff ff                          /* flash id 全 FF，未探测到 SLC Nand */
usbplug log:     DPLL = 1300 MHz
usbplug log:     sfc nor id: ff ff ff                                     /* flash id 全 FF，未探测到 SPI Nor */
usbplug log:     DPLL = 1300 MHz
usbplug log:     sfc_nand id: ff ff ff                                    /* flash id 全 FF，未探测到 SPI Nand */
usbplug log:     UsbBoot ...11943
usbplug log:     powerOn 664713
```

<!-- Chinese PDF p.7 -->

Analyse:

<!-- Chinese PDF p.7 -->

**1.** Si les registres ddr.bin sont anormaux, consultez un ingénieur de DDR.

<!-- Chinese PDF p.7 -->

**2.** Pour les modèles parallèles SLC NAND, SPI NAND ou SPI NOR, un ID flash tout-FF pendant la mise à niveau indique habituellement une tension de flash anormale VCC, I/O ou la soudure.

<!-- Chinese PDF p.7 -->

**3.** Si l'ID flash est correct mais -Le périphérique n'est pas encore supporté ! - apparaît, et RK SpiNor et SLC Nand SupportList liste les supports pour la plate-forme, le firmware est vieux et ne supporte pas ce périphérique. Mettez à jour le pilote de stockage d'abord : Redmine → Projet FAE → Documents → Liste de support flash → lien patch de stockage.

<!-- Chinese PDF p.7 -->

**4.** Si le téléchargement échoue toujours après la mise à jour, consultez les ingénieurs de stockage RK.

<!-- Chinese PDF p.7 -->

### 1.3 L'image SLC NAND ne démarre pas {#13-slc-nand-image-does-not-boot}

<!-- Chinese PDF p.8 -->

#### 1.3.1 fonction pin38 activée {#131-pin38-function-is-enabled}

<!-- Chinese PDF p.8 -->

Journal de programmation typique :

<!-- Chinese PDF p.8 -->

```text
prog read s error: = 7fc00 1fff0e0 ffffffff
prog read d error: = 7fc00 0 ffffffff
phyBlk = 0x1ff die = 0 block_in_die = 0x1ff 0x80000000
prog read s error: = 7f800 1fef0e0 ffffffff
prog read d error: = 7f800 0 ffffffff
phyBlk = 0x1fe die = 0 block_in_die = 0x1fe 0xc0000000
prog read s error: = 7f400 1fdf0e0 ffffffff
prog read d error: = 7f400 0 ffffffff
```

<!-- Chinese PDF p.8 -->

Vérifiez si la pin38 flash a une fonction et est maintenue au niveau qui la désactive:

- Verrouillage #: normalement actif bas avec une traction interne faible. Laissez-la déconnectée ou ajoutez une traction externe, selon la fiche technique.
- PT: normalement actif élevé avec une traction interne faible. Laissez-la déconnectée ou ajoutez une traction externe, selon la fiche technique.
- NC: aucune fonction; laisser sans connexion.

<!-- Chinese PDF p.8 -->

### 1.4 SPI NAND se décroît à la SPL {#14-spi-nand-boot-stalls-at-spl}

<!-- Chinese PDF p.8 -->

Le journal suivant indique que le SDK n'a pas de support logiciel pour le périphérique SPI NAND. Obtenez le correctif de stockage correspondant sous Redmine → projet FAE → Documents → Nand liste flash de support.

<!-- Chinese PDF p.8 -->

```text
DDR Version V1.04 20201030
DDR, 328MHz
BW=32 Col=10 Bk=8 CS0 Row=15 CS=1 Die BW=16 Size=1024MB
change to 328MHz
change to 528MHz
change to 784MHz
change to 924MHz(final freq)
out
U-Boot SPL board init
U-Boot SPL 2017.09.g2d25c32e07-201118 #huke (Feb 26 2021 - 13:51:03)
unknown raw ID phN    # 该 log 说明 spl 驱动未⽀持该颗粒，需重新编译 spl，且核对并更新 uboot, kernel 对
应补丁
unrecognized JEDEC id bytes: ff, 98, ed
Tring to boot from MMC1
Card did not respond to voltage select!
mmc_init: -95, time 9
spl: mmc init failed with error: -95
SPL: failed to boot from all boot devices
### ERROR ### Please RESET the board ###
# Reset the board to bootrom #
```

<!-- Chinese PDF p.8 -->

### 1.5 Entrée en mode maskrom {#15-entering-maskrom-mode}

<!-- Chinese PDF p.8 -->

**1.** Avec un bouton maskrom : maintenez la réinitialisation, appuyez sur maskrom, relâchez la réinitialisation (l'outil doit montrer maskrom), puis relâchez maskrom. L'ordre compte pour éviter un comportement anormal.

<!-- Chinese PDF p.8 -->

**2.** Sans bouton maskrom : la source remplace ce bouton en raccourcissant la ligne de données flash io0 au sol. Il s'agit d'une procédure source, et non d'une instruction de câblage indépendante de la carte ; vérifiez le schéma réel avant toute opération matérielle.

<!-- Chinese PDF p.9 -->

### 1.6 Construction et essais de la SPL séparément {#16-building-and-testing-spl-separately}

<!-- Chinese PDF p.9 -->

Changez la méthode de construction. Le SDK utilise un firmware SPL préconstruit à partir de rkbin/bin/xx/. Par conséquent, le chargeur généré par ./build.sh u-boot ne paquete pas nécessairement le SPL qui vient d'être compilé. Utilisez les commandes suivantes pour emballer votre propre SPL :

<!-- Chinese PDF p.9 -->

```text
cd uboot
./make.sh rv1126
./make.sh spl-s
```

<!-- Chinese PDF p.9 -->

Sortie sous uboot: rv1126_spl_loader_vxxx.xxx.bin et uboot.img. Utilisez ce loader.bin et uboot.img.

Vérifiez la mise à jour SPL en utilisant son journal, par exemple : -U-Boot SPL 2017.09-gf899931b5f-201209 #ldq (déc. 10 2020 - 15:34:13) . Vérifiez qu'il identifie votre version compilée.

Pour remplacer la SDK SPL, copiez la uboot/spl/u-boot-spl.bin compilée sur ./rkbin/bin/xx/xxxx_spl_xxxx.bin.

<!-- Chinese PDF p.9 -->

### 1.7 Obtention d'images flash et d'informations de débogage {#17-obtaining-flash-images-and-debug-information}

<!-- Chinese PDF p.9 -->

#### 1.7.1 Image d'exportation {#171-export-image}

<!-- Chinese PDF p.9 -->

Outil Android: export firmware en mode maskrom:

<!-- Chinese PDF p.9 -->

![1.7.1 Image d'exportation: figure originale chinoise, page 9](/docs/rockchip-storage-faq/assets/cn-p009-figure-01.webp)

*1.7.1 Image d'exportation: figure originale chinoise, page 9*

<!-- Chinese PDF p.9 -->

Exporter en mode Loader : aucun téléchargement de Loader n'est nécessaire ; saisissez l'adresse directement dans l'outil pour exporter l'image.

Outil de mise à jour Linux & Android_Console_Tool: export en mode maskrom:

<!-- Chinese PDF p.10 -->

```text
db MiniloadAll.bin
rl 0x0 0x10000 Exportimage.bin
```

<!-- Chinese PDF p.10 -->

Exportation en mode chargeur:

<!-- Chinese PDF p.10 -->

```text
rl 0x0 0x10000 Exportimage.bin
```

<!-- Chinese PDF p.10 -->

Note: Les adresses sectorielles utilisent 512B par secteur.

Trousse d'outils :

<!-- Chinese PDF p.10 -->

![1.7.1 Image d'exportation: figure originale chinoise, page 10](/assets/localized/figures/en/3007267b7d3b037cd7ae.webp)

*1.7.1 Image d'exportation: figure originale chinoise, page 10*

<!-- Chinese PDF p.10 -->

#### 1.7.2 Tous les {#172-dump-all}

<!-- Chinese PDF p.10 -->

Un chargeur spécial se terminant par dump_all.bin exporte des informations flash spécifiques à RK FTL.

<!-- Chinese PDF p.11 -->

![1.7.2 Tout pour mémoire: chiffre original chinois, page 11](/docs/rockchip-storage-faq/assets/cn-p011-figure-01.webp)

*1.7.2 Tout pour mémoire: chiffre original chinois, page 11*

<!-- Chinese PDF p.11 -->

#### 1.7.3 Essai de résistance au choc éclair {#173-flash-stress-test}

<!-- Chinese PDF p.11 -->

Un chargeur spécial se terminant par stress_test.bin effectue un test de contrainte flash de base en lecture/écriture/effacement.

<!-- Chinese PDF p.11 -->

![1.7.3 Test de stress éclair: figure originale chinoise, page 11](/docs/rockchip-storage-faq/assets/cn-p011-figure-02.webp)

*1.7.3 Essai de stress éclair : figure originale chinoise, page 11*

<!-- Chinese PDF p.11 -->

#### 1.7.4 Effacer tout {#174-flash-erase-all}

<!-- Chinese PDF p.11 -->

Un chargeur spécial se terminant par erase_all.bin efface toutes les données flash.

<!-- Chinese PDF p.12 -->

![1.7.4 Effacement des éclairs : figure originale chinoise, page 12](/docs/rockchip-storage-faq/assets/cn-p012-figure-01.webp)

*1.7.4 Effacement du flash : figure originale chinoise, page 12*

<!-- Chinese PDF p.12 -->

## 2. Problèmes de système de fichiers {#2-filesystem-issues}

<!-- Chinese PDF p.12 -->

### 2.1 partition UBIFS pas complètement effacé avant la mise à niveau {#21-ubifs-partition-not-fully-erased-before-upgrade}

<!-- Chinese PDF p.12 -->

Avant de mettre à jour une image en utilisant UBIFS, effacer la partition cible entière ou utiliser de préférence ubiupdatevol pour la mettre à jour. Erreurs typiques & #160;:

<!-- Chinese PDF p.12 -->

```text
...
[    4.452318] ubi0: attaching mtd5
[    4.685258] ubi0 error: ubi_attach: bad image sequence number 1251817256 in PEB 543, expected
1051610977
[    4.685317] Erase counter header dump:
[    4.685334]  magic          0x55424923
[    4.685348]  version        1
[    4.685361]  ec             1
[    4.685374]  vid_hdr_offset 2048
[    4.685386]  data_offset    4096
[    4.685400]  image_seq      1251817256
[    4.685413]  hdr_crc        0x88225c8a
[    4.685426] erase counter header hexdump:
[    4.685753] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd5, error -22
[    4.685814] UBI error: cannot attach mtd5
...
[    4.695772] ALSA device list:
[    4.695796]   #7: Loopback 1
[    4.696063] VFS: Cannot open root device "ubi0:rootfs" or unknown-block(0,0): error -19
[    4.696091] Please append a correct "root=" boot option; here are the available partitions:
...
```

<!-- Chinese PDF p.12 -->

Versions d'outils recommandées :

<!-- Chinese PDF p.13 -->

Windows rkdevtool v2.79 ou plus; Linux_Upgrade_Tool_v1.59 ou plus tard.

<!-- Chinese PDF p.13 -->

### 2.2 L'image UBIFS ne correspond pas à la géométrie du flash {#22-ubifs-image-does-not-match-flash-geometry}

<!-- Chinese PDF p.13 -->

Vérifiez que les options mkfs liées au flash telles que -e et -m correspondent au périphérique réel. Sinon, le système de démarrage ne peut pas localiser les informations UBI. Erreurs typiques — cas 1:

<!-- Chinese PDF p.13 -->

```text
...
[    1.319729] ubi0: attaching mtd3
[    1.549286] ubi0: scanning is finished
[    1.549326] ubi0 error: ubi_read_volume_table: the layout volume was not found
[    1.549464] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd3, error -22
[    1.549499] UBI error: cannot attach mtd3
...
[    1.563848]   #7: Loopback 1
[    1.564173] UBIFS error (pid: 1): cannot open "ubi0:rootfs", error -19VFS: Cannot open root device
"ubi0:rootfs" or unknown-block(0,0): error -19
...
```

<!-- Chinese PDF p.13 -->

Cas 2: taille réelle de la page 4KB; taille de la page d'image 2KB.

<!-- Chinese PDF p.13 -->

```text
[    0.517603] ubi0 error: validate_ec_hdr: bad VID header offset 2048, expected 4096
[    0.517618] ubi0 error: validate_ec_hdr: bad EC header
[    0.517626] Erase counter header dump:
[    0.517634]  magic          0x55424923
[    0.517639]  version        1
[    0.517645]  ec             0
[    0.517650]  vid_hdr_offset 2048
[    0.517657]  data_offset    4096
[    0.517664]  image_seq      2053699779
[    0.517672]  hdr_crc        0x2416c7f2
[    0.517679] erase counter header hexdump:
[    0.517701] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.19.111 #2
```

<!-- Chinese PDF p.13 -->

Cas 3: taille réelle de la page 2KB; taille de la page d'image 4KB.

<!-- Chinese PDF p.13 -->

```text
[    1.678775] ubi0: attaching mtd6
[    1.679040] ubi0 error: validate_ec_hdr: bad VID header offset 4096, expected 2048
[    1.679054] ubi0 error: validate_ec_hdr: bad EC header
[    1.679068] Erase counter header dump:
[    1.679079]  magic          0x55424923
[    1.679090]  version        1
[    1.679101]  ec             0
[    1.679110]  vid_hdr_offset 4096
[    1.679120]  data_offset    8192
[    1.679131]  image_seq      362848614
[    1.679141]  hdr_crc        0x9438b345
[    1.679157] erase counter header hexdump:
[    1.679195] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.19.172 #8
[    1.679207] Hardware name: Rockchip RK3566 For 360 X200 (DT)
[    1.679220] Call trace:
[    1.679238]  dump_backtrace+0x0/0x178
```

<!-- Chinese PDF p.14 -->

### 2.3 L'image UBIFS dépasse la taille de la partition {#23-ubifs-image-exceeds-partition-size}

<!-- Chinese PDF p.14 -->

Réduire l'image ou agrandir la partition. Erreurs typiques & #160;:

<!-- Chinese PDF p.14 -->

```text
[    2.121208] ubi0 error: vtbl_check: too large reserved_pebs 824, good PEBs 767
[    2.121295] ubi0 error: vtbl_check: volume table check failed: record 0, error 9
[    2.121338] Volume table record 0 dump:
[    2.121375]  reserved_pebs   824
[    2.121412]  alignment       1
[    2.121449]  data_pad        0
[    2.121529]  vol_type        1
[    2.121568]  upd_marker      0
[    2.121605]  name_len        6
[    2.121642]  name            rootfs
[    2.121680]  crc             0x9ab0c6a3
[    2.122162] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd3, error -22
[    2.122278] UBI error: cannot attach mtd3
```

<!-- Chinese PDF p.14 -->

### 2.4 UBIFS firmware queue est corrompu {#24-ubifs-firmware-tail-is-corrupted}

<!-- Chinese PDF p.14 -->

Cette question doit faire l'objet d'une enquête plus approfondie. Erreurs typiques & #160;:

<!-- Chinese PDF p.14 -->

```text
[    1.867789] ALSA device list:
[    1.867830]   #7: Loopback 1
[    1.916907] UBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
[    1.917010] UBIFS (ubi0:0): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048
bytes
[    1.917061] UBIFS (ubi0:0): FS size: 103231488 bytes (98 MiB, 813 LEBs), journal size 9023488 bytes (8
MiB, 72 LEBs)
[    1.917106] UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
[    1.917155] UBIFS (ubi0:0): media format: w4/r0 (latest is w5/r0), UUID 1C1DDBB4-77E6-4AA9-855F-
ED8F10EB5916, small LPT model
```

<!-- Chinese PDF p.14 -->

### 2.5 La réservation de journal UBIFS est trop grande {#25-ubifs-journal-reservation-is-too-large}

<!-- Chinese PDF p.14 -->

UBIFS est un système de fichiers de journalisation. Un journal trop grand dans une petite cloison peut empêcher le montage. Envisager de modifier ce paramètre :

<!-- Chinese PDF p.14 -->

```text
-j, --jrn-size=SIZE       journal size
```

<!-- Chinese PDF p.14 -->

Messages d'erreur typiques & #160;:

<!-- Chinese PDF p.14 -->

```text
[root@RV1126_RV1109:/]# mount -t ubifs /dev/ubi2_0 /record/
[   65.788339] UBIFS error (ubi2:0 pid 890): ubifs_read_superblock: mount: mounting /dev/ubi2_0 on
/record/ failed: Invalid argument
too large journal size (8388608 bytes), only 3555328 bytes available in the main area
[   65.78[root@RV1126_RV1109:/]# 8394] UBIFS error (ubi2:0 pid 890): ubifs_read_superblock: bad
superblock, error 1
[   65.788413]  magic          0x6101831
[   65.788434]  crc            0x663d9574
[   65.788455]  node_type      6 (superblock node)
[   65.788475]  group_type     0 (no node group)
[   65.788493]  sqnum          1
[   65.788512]  len            4096
[   65.788531]  key_hash       0 (R5)
[   65.788620]  key_fmt        0 (simple)
[   65.788639]  flags          0x4
[   65.788660]  big_lpt        0
[   65.788684]  space_fixup    1
[   65.788706]  min_io_size    2048
[   65.788728]  leb_size       126976
[   65.788755]  leb_cnt        39
[   65.788773]  max_leb_cnt    2048
[   65.788786]  max_bud_bytes  8388608
[   65.788799]  log_lebs       5
[   65.788812]  lpt_lebs       2
[   65.788826]  orph_lebs      1
[   65.788838]  jhead_cnt      1
[   65.788851]  fanout         8
[   65.788864]  lsave_cnt      256
[   65.788877]  default_compr  1
[   65.788890]  rp_size        0
[   65.788905]  rp_uid         0
[   65.788918]  rp_gid         0
[   65.788931]  fmt_version    4
[   65.788945]  time_gran      1000000000
[   65.788961]  UUID           DBC08BA0-15FE-49BD-BC47-8A9200F1D625
```

<!-- Chinese PDF p.15 -->

### 2.6 SquashFS sur UBI bloc manque de support ZLIB {#26-squashfs-on-ubi-block-lacks-zlib-support}

<!-- Chinese PDF p.15 -->

Activer CONFIG_SQUASHFS_ZLIB. Erreurs typiques & #160;:

<!-- Chinese PDF p.15 -->

```text
[    4.564088] rockchip-mipi-dphy-rx: No link between dphy and sensor
[    4.564102] rkisp0: update sensor failed
[    4.564181] ALSA device list:
[    4.564191]   #0: rockchip,rk809-codec
[    4.564200]   #7: Loopback 1
[    4.566057] squashfs: SQUASHFS error: Filesystem uses "zlib" compression. This is not supported
[    4.566158] List of all partitions:
[    4.566179] fd00           31792 ubiblock0_0
[    4.566181]  (driver?)
[    4.566196] No filesystem could mount root, tried:
[    4.566197]  squashfs
[    4.566206]
[    4.566225] Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(253,0)
[    4.570008] CPU: 3 PID: 1 Comm: swapper/0 Not tainted 4.19.149 #3
[    4.570547] Hardware name: Generic DT based system
[    4.570993] [<b010f47c>] (unwind_backtrace) from [<b010b9a8>] (show_stack+0x10/0x14)
[    4.571677] [<b010b9a8>] (show_stack) from [<b0827b68>] (dump_stack+0x90/0xa4)
[    4.572317] [<b0827b68>] (dump_stack) from [<b01264fc>] (panic+0x114/0x2a0)
[    4.572962] [<b01264fc>] (panic) from [<b0c013a8>] (mount_block_root+0x2a4/0x2f4)
[    4.573629] [<b0c013a8>] (mount_block_root) from [<b0c015d0>] (prepare_namespace+0x150/0x1
```

<!-- Chinese PDF p.16 -->

### 2.7 L'image UBIFS ne peut pas être montée sur une partition vide sous-dimensionnée {#27-ubifs-image-cannot-mount-on-an-undersized-empty-partition}

<!-- Chinese PDF p.16 -->

partition UBIFS minimale:

<!-- Chinese PDF p.16 -->

```text
Minimum block num = 4（固定预留） + B + 17  /* B - 为坏块替换预留的 f1ash blocks,与 ubiattach - b 参数相
关 */
```

<!-- Chinese PDF p.16 -->

Déterminez la valeur à partir du log ubiattach, par exemple:

<!-- Chinese PDF p.16 -->

```text
ubi4: available PEBs: 7, total reserved PEBs: 24, PEBs reserved for bad PEB handling: 20   /* B = 20 */
```

<!-- Chinese PDF p.16 -->

Si disponible PEBs + total réservé PEBs pour la partition est inférieur à minimum de bloc num, rapport de montage:

<!-- Chinese PDF p.16 -->

```text
mount: mounting /dev/ubi4_0 on userdata failed: Invalid argument
```

<!-- Chinese PDF p.16 -->

### 2.8 LZO ou ZLIB pour UBIFS {#28-lzo-or-zlib-for-ubifs}

<!-- Chinese PDF p.16 -->

RK SDK utilise la compression LZO par défaut. Dans un exemple source, 103M compresse à 80M; ZLIB a un rapport similaire. Utilisez SquashFS si un rapport de compression plus élevé est requis.

<!-- Chinese PDF p.16 -->

### 2.9 L'image UBIFS étendue dépasse la taille de la partition {#29-expanded-ubifs-image-exceeds-partition-size}

<!-- Chinese PDF p.16 -->

Les images UBIFS utilisent normalement autoresize. La taille de l'image dans la configuration utilisée par la commande suivante peut faire dépasser la partition :

<!-- Chinese PDF p.16 -->

```text
ubinize -o ubi.img -m 2048 -p 128kiB -O 2048 ubinize.cfg

//ubinize.cfg
[ubifs]
  mode=ubi
  image=ubifs.img
  vol_id=0
  vol_size=192MB                // ⽆需指定⼤⼩，使⽤ autoresize 特性
  vol_type=dynamic
  vol_name=rootfs
  vol_flags=autoresize
```

<!-- Chinese PDF p.16 -->

Messages d'erreur typiques & #160;:

<!-- Chinese PDF p.16 -->

```text
[    2.345243] ubi0: attaching mtd2
[    2.415631] ubi0: scanning is finished
[    2.419742] ubi0 error: vtbl_check: too large reserved_pebs 1586, good PEBs 699
[    2.419785] ubi0 error: vtbl_check: volume table check failed: record 0, error 9
[    2.419792] Volume table record 0 dump:
[    2.419798]  reserved_pebs   1586
[    2.419803]  alignment       1
[    2.419808]  data_pad        0
[    2.419813]  vol_type        1
[    2.419818]  upd_marker      0
[    2.419823]  name_len        6
[    2.419829]  name            rootfs
[    2.419835]  crc             0x23e79a61
[    2.420000] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd2, error -22
[    2.420024] UBI error: cannot attach mtd2
```

<!-- Chinese PDF p.17 -->

UBIFS ne monte pas après avoir mis à niveau un GPT modifié en mode Loader. Dans le schéma de démarrage RK SDK MTD, une mise à niveau en mode Loader avec GPT modifié écrit le firmware cible en utilisant l'ancien mappage de mauvais blocs établi lorsque U-Boot a commencé. Les mises à niveau en mode chargeur ne prennent donc en charge que les mises en page GPT inchangées. Sinon, passez en mode maskrom. Les journaux typiques après une mise à niveau incorrecte — cas 1:

<!-- Chinese PDF p.17 -->

```text
[    0.659432] ubi0: attaching mtd3
[    1.264467] ubi0: scanning is finished
[    1.271151] ubi0 warning: ubi_read_volume_table: static volume 0 misses 1 LEBs - corrupted
[    1.302342] ubi0: volume 0 ("rootfs") re-sized from 613 to 636 LEBs
[    1.303492] ubi0: attached mtd3 (name "rootfs", size 85 MiB)
[    1.303526] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
[    1.303533] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
[    1.303540] ubi0: VID header offset: 2048 (aligned 2048), data offset: 4096
[    1.303547] ubi0: good PEBs: 677, bad PEBs: 3, corrupted PEBs: 0
[    1.303559] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
[    1.303568] ubi0: max/mean erase counter: 1/0, WL threshold: 4096, image sequence number:
980761742
[    1.303578] ubi0: available PEBs: 0, total reserved PEBs: 677, PEBs reserved for bad PEB handling: 37
[    1.303599] ubi0: background thread "ubi_bgt0d" started, PID 80
```

<!-- Chinese PDF p.17 -->

Décision 2:

<!-- Chinese PDF p.17 -->

```text
[11:34:08:931][    0.661124] ubi0: attaching mtd6
[11:34:08:931][    0.662524] ubi0 error: ubi_attach: bad image sequence number 67638577 in PEB 1,
expected 980761742
[11:34:08:931][    0.662571] Erase counter header dump:
[11:34:08:931][    0.662578]  magic          0x55424923
[11:34:08:931][    0.662584]  version        1
[11:34:08:931][    0.662590]  ec             0
[11:34:08:931][    0.662595]  vid_hdr_offset 2048
[11:34:08:931][    0.662601]  data_offset    4096
[11:34:08:931][    0.662606]  image_seq      67638577
[11:34:08:947][    0.662611]  hdr_crc        0x3a381cee
[11:34:08:947][    0.662616] erase counter header hexdump:
[11:34:08:949][    0.662645] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd6, error -22
[11:34:08:949][    0.662675] UBI error: cannot attach mtd6
[11:34:08:949][    0.662691] UBI: block: can't open volume on ubi0_-1, err=-19
```

<!-- Chinese PDF p.18 -->

### 2.10 Soutien UBIFS à SPI NOR {#210-ubifs-support-on-spi-nor}

<!-- Chinese PDF p.18 -->

Important : SPI NOR est recommandé d'utiliser JFFS2 comme système de fichiers en écriture. Configuration du noyau:

<!-- Chinese PDF p.18 -->

```text
CONFIG_MTD_SPI_NOR_USE_4K_SECTORS = n
```

<!-- Chinese PDF p.18 -->

Créer l'image & #160;:

<!-- Chinese PDF p.18 -->

```text
mkfs.ubifs -r data/ -m 1 -e 65408 -c 62 userdata.ubifs
ubinize -o ubi.img -m 1 -p 64KiB -O 64 ubinize_userdata.cfg

(cid:0)(cid:0)(cid:0)(cid:0)(cid:0)(cid:0)(cid:0)  ubifs cat ubinize_userdata.cfg
[userdata-volume]
mode=ubi
image=userdata.ubifs
vol_id=0
vol_size=2MiB
vol_type=dynamic
vol_name=userdata
vol_flags=autoresize
```

<!-- Chinese PDF p.18 -->

Explication : Les effacements 4KB ne peuvent pas être pris en charge car c->leb_size < UBIFS_MIN_LEB_SZ. UBIFS_MIN_LEB_SZ est 15KB, alors que leb_size dépend des propriétés MTD.

<!-- Chinese PDF p.18 -->

### 2.11 Récupération basée sur le formatage pour les données utilisateur UBIFS endommagées {#211-formatting-based-recovery-for-damaged-ubifs-userdata}

<!-- Chinese PDF p.18 -->

Schéma de récupération des données utilisateur de faible niveau:

- Gardez des fichiers souvent écrits dans une partition.
- Ne pas stocker les fichiers non récupérables dans cette partition.
- Si le montage échoue, formater la partition et régénérer les données essentielles afin que l'appareil puisse continuer à fonctionner.

Commandes de formatage de référence :

<!-- Chinese PDF p.18 -->

```text
ubidetach -m 7
ubiformat -y /dev/mtd7
ubiattach /dev/ubi_ctrl -m 7 -d 7
ubimkvol /dev/ubi7 -N userdata -m
mount -t ubifs /dev/ubi7_0 /userdata
```

<!-- Chinese PDF p.19 -->

### 2.12 Défaut d'UBIFS en raison d'une erreur de vol_name {#212-ubifs-failure-due-to-incorrect-vol_name}

<!-- Chinese PDF p.19 -->

Journal anormal :

<!-- Chinese PDF p.19 -->

```text
[    6.278922] VFS: Cannot open root device "ubi0:rootfs" or unknown-block(0,0): error -19
[    6.278943] Please append a correct "root=" boot option; here are the available partitions:
```

<!-- Chinese PDF p.19 -->

Explication : vol_name de la partition rootfs n'a pas été défini comme rootfs.

<!-- Chinese PDF p.19 -->

### 2.13 Long temps de démarrage pour SquashFS sur UBI {#213-long-boot-time-for-squashfs-on-ubi}

<!-- Chinese PDF p.19 -->

Pour les produits SPI NAND qui priorisent la fiabilité du système de fichiers au cours du démarrage, la source recommande un volume statique lors de la création de l'image UBI pour SquashFS, donc le démarrage vérifie l'intégrité du système de fichiers. Le SDK RK décrit dans la source permet cette option par défaut. Si vous le modifiez, maintenez vous-même la vérification de l'intégrité des données.

Problème : les tests de sources client et local ont révélé que SquashFS sur les images SPI NAND UBI prend environ une seconde par 10MB pour charger ; une partition 50MB UBI peut prendre cinq secondes. Ce sont des tests source, pas des mesures ArmSoM.

Analyse : les images UBI peuvent utiliser des volumes statiques ou dynamiques. Un volume statique est en lecture seule et son montage de démarrage vérifie la CRC de l'image entière; il est adapté pour une vérification supplémentaire des images sans système de fichiers, comme le noyau/initramdisk. Un volume dynamique supporte la lecture et l'écriture.

La documentation UBIFS demande pourquoi un volume dynamique est plus rapide à accéder qu'un volume statique de même taille. Les volumes UBI statiques étaient initialement destinés aux blobs de données tels que les fichiers de configuration. Ils protègent les données stockées avec CRC-32 et connaissent sa longueur réelle. Par exemple, un volume statique 254KiB /dev/ubi0_1 fait de deux LIB 127KiB et contenant un fichier 200KiB renvoie exactement 200KiB lorsque l'ensemble du périphérique est lu. Un volume dynamique renvoie 254KiB. Les volumes statiques simplifient ainsi le stockage des blobs. Ils sont plus lents parce que UBI doit vérifier le volume de contrôle CRC-32. L'utilisation de volumes statiques avec UBIFS en lecture seule n'est pas recommandée: UBIFS protège déjà ses informations stockées avec CRC-32, donc un autre contrôle statique du volume ralentit le montage.

La source recommande donc de ne pas procéder à une vérification supplémentaire du volume statique de la CDE pour UBIFS, qui a déjà sa propre protection de la CDE. Par le même raisonnement :

<!-- Chinese PDF p.20 -->

Comme SquashFS ne vérifie pas l'intégrité de l'image entière au démarrage, la source recommande un volume statique pour son image UBI.

Essais à la source:

TEST01 — temps de démarrage: RV1106 avec SPI NAND et une image UBI en volume dynamique contenant SquashFS démarré normalement. Startup n'a pas ajouté de données-écriture en tête (lecture seule), et la suppression redondante CRC vérifie restauré le temps de chargement normal.

TEST02 — SquashFS compression/décompression sans contrôle d'intégrité statique: créez une image UBI SquashFS avec un volume dynamique, localisez un fichier cible et modifiez certains octets, programmez l'image, puis lisez-la après le démarrage. Les données du fichier ont été endommagées. La source conclut que -ubifs n'a pas de contrôle d'intégrité ; ce nom est en conflit avec le contexte de test SquashFS et est conservé comme ambiguïté source, non entériné.

TEST03 — ajout de vérification statique: créer une image UBI SquashFS avec volume statique, modifier les octets dans un fichier cible, le programmer, puis le lire après le démarrage. UBI scanne l'image au démarrage et imprime les erreurs suivantes :

<!-- Chinese PDF p.20 -->

```text
[    6.358100] ubi0 warning: ubi_eba_read_leb: CRC error: calculated 0xae6dc941, must be 0xf62e2df5
[    6.358212] ubi0 warning: ubi_open_volume: volume 0 on UBI device 0 is corrupted
```

<!-- Chinese PDF p.20 -->

Appendice: changements de statique à dynamique:

<!-- Chinese PDF p.20 -->

```text
[rootfs-volume]
mode=ubi
image=rootfs.squashfs
vol_id=0
vol_size=60MiB
vol_type=static
vol_name=rootfs
vol_alignment=1
vol_flags=autoresize
```

<!-- Chinese PDF p.20 -->

Remplacer par :

<!-- Chinese PDF p.21 -->

```text
[rootfs-volume]
mode=ubi
image=rootfs.squashfs
vol_id=0
vol_size=60MiB
vol_type=dynamic
vol_name=rootfs
vol_alignment=1
vol_flags=autoresize
```

<!-- Chinese PDF p.21 -->

### 2.14 Les pages UBIFS 4KB consomment plus de pages en hauteur que les pages 2KB dans des partitions de taille égale {#214-ubifs-4kb-pages-consume-more-overhead-than-2kb-pages-in-equal-sized-partitions}

<!-- Chinese PDF p.21 -->

Ceci est attendu : UBIFS réserve un nombre fixe de blocs flash pour ses algorithmes. Ainsi, pour une capacité de partition égale, les appareils avec des pages 4KB consomment plus d'espace aérien.

<!-- Chinese PDF p.21 -->

### 2.15 UBIFS df signale peu d'espace {#215-ubifs-df-reports-little-space}

<!-- Chinese PDF p.21 -->

Voir la section communauté UBIFS - - Pourquoi df signale-t-il trop peu d'espace libre ? - UBIFS doit rendre compte des frais généraux, de la compression et des algorithmes ; il ne peut pas prédire avec précision la capacité de stockage des données et les estimations prudentes.

<!-- Chinese PDF p.21 -->

### 2.16 JFFS2 monte lentement {#216-jffs2-mounts-slowly}

<!-- Chinese PDF p.21 -->

JFFS2 effectue la collecte des ordures pendant le démarrage. Ceci est un comportement inhérent ; même ls peut être lent et les performances se dégradent avec l'utilisation.

<!-- Chinese PDF p.21 -->

### 2.17 partition JFFS2 non effacée {#217-jffs2-partition-not-erased}

<!-- Chinese PDF p.21 -->

Mettre à jour l'outil de mise à jour. Les versions plus récentes reconnaissent les images JFFS2 et effacent la partition avant de mettre à jour :

<!-- Chinese PDF p.21 -->

```text
mount -t jffs2 /dev/block/by-name/userdata /userdata
[    2.232850] jffs2: Empty flash at 0x002c1204 ends at 0x002c2000
[    2.232931] jffs2: CLEANMARKER node found at 0x002c2000, not first node in block (0x002c0000)
[    2.233065] jffs2: Empty flash at 0x002c200c ends at 0x002c3000
[    2.233075] jffs2: CLEANMARKER node found at 0x002c3000, not first node in block (0x002c0000)
[    2.233428] jffs2: Empty flash at 0x002c300c ends at 0x002c4000
```

<!-- Chinese PDF p.21 -->

### 2.18 JFFS2 conflits avec SPI NOR 4K efface {#218-jffs2-conflicts-with-spi-nor-4k-erases}

<!-- Chinese PDF p.21 -->

JFFS2 nécessite au moins un alignement d'effacement 8KB, alors que le cadre du noyau SPI NOR supporte l'alignement 4KB ou 64KB. Par conséquent, pour utiliser JFFS2, n'activez pas l'alignement d'effacement CONFIG_MTD_SPI_NOR_USE_4K_SECTORS; utilisez 64KB.

<!-- Chinese PDF p.22 -->

### 2.19 YAFFS n'est pas recommandé {#219-yaffs-is-not-recommended}

<!-- Chinese PDF p.22 -->

La source décourage fortement YAFFS, déclarant que la communauté open-source ne la maintient plus et recommande de passer à UBIFS. Telle est la recommandation de la source, et non une nouvelle demande de maintenance-statut vérifiée.

<!-- Chinese PDF p.22 -->

### 2.20 La solution RK ne supporte pas YAFFS2 {#220-rk-solution-does-not-support-yaffs2}

<!-- Chinese PDF p.22 -->

Motifs

- Le soutien de RK SPI NAND à UBIFS est relativement complet; UBIFS est recommandé.
- YAFFS2 effectue des opérations OOB et écrit des pages plusieurs fois; tests sources courants trouvés incompatibilité.

Pour le support YAFFS développé par le client, la source liste les pilotes de contrôleur pour le développement indépendant:

- Kernel 4.19 et précédents: drivers/rfkash/ (orthographe de la source; vérifier avant utilisation).
- Amandes 5.10: drivers/spi/spi-rockchip-sfc.c.

<!-- Chinese PDF p.22 -->

### 2.21 EXT ne peut pas être utilisé avec cette solution NAND {#221-ext-cannot-be-used-with-this-nand-solution}

<!-- Chinese PDF p.22 -->

EXT n'a pas de FTL adapté pour Raw NAND et manque de nivellement d'usure, de rafraîchissement des données, gestion de mauvais blocs et autres algorithmes essentiels pour les appareils NAND.

<!-- Chinese PDF p.22 -->

### 2.22 Support EXT2 sur SPI NOR {#222-ext2-support-on-spi-nor}

<!-- Chinese PDF p.22 -->

Avertissement : pas de nivellement d'usure ; utilisez prudemment. L'alignement d'effacement est 4KB.

<!-- Chinese PDF p.22 -->

Activez CONFIG_MTD_SPI_NOR_USE_4K_SECTORS. SPI NOR prend en charge ext2 en montant la partition à travers le périphérique mtdblock. Évitez les écritures fréquentes du système de fichiers. La source donne une endurance typique SPI NOR P/E (erase/write) de 100K cycles; évaluez la durée de vie réelle du produit indépendamment.

<!-- Chinese PDF p.22 -->

### 2.23 EXT2 manque de déchets, réduisant les performances de lecture/écriture ultérieures {#223-ext2-lacks-discard-reducing-later-readwrite-performance}

<!-- Chinese PDF p.22 -->

La source déclare que ext2 manque de support de rejet, y compris les versions Linux qu'elle a considérées. Si tout l'espace flash a été utilisé, supprimer les fichiers ne change que les inodes et ne notifie pas le stockage sous-jacent pour libérer l'espace. L'espace occupé sous-jacent ne peut donc pas être récupéré de cette manière.

Recommandations : réutiliser les fichiers, éviter la création fréquente et éviter les gros fichiers en remplissant continuellement tout l'espace. Si inévitable, envisager de formater périodiquement le disque : mkfs.ext2 invoque la déportation pour libérer l'espace. Migrer aussi vers ext4 et monter avec la déportation. Ce sont des instructions de version source ; vérifier le comportement des outils du système de fichiers, du pilote et du noyau avant de s'adapter.

<!-- Chinese PDF p.23 -->

### 2.24 Méthodes de compression SquashFS et efficacité {#224-squashfs-compression-methods-and-efficiency}

<!-- Chinese PDF p.23 -->

Le tableau suivant n'est qu'une référence préliminaire; l'efficacité de compression dépend du type de données et d'autres facteurs:

<!-- Chinese PDF p.23 -->

| Méthode | Taux | Compression MB/s | Décompression MB/s |
| --- | --- | --- | --- |
| gzip | 2.92 | 15 | 128 |
| Lzo | 2.64 | 9.5 | 217 |
| L'article 4 est modifié comme suit: | 2.12 | 94 | 218 |
| xz | 3.43 | 5.5 | 35 |
| xx 256 KB | 3.53 | 5.4 | 40 |
| 1 | 2.71 | 96 | 210 |
| Voir le paragraphe 5 de l'annexe I. | 2.93 | 69 | 198 |
| 10 | 3.01 | 41 | 225 |
| 15 heures | 3.13 | 11.4 | 224 |
| ZSTD 16 256 KB | 3.24 | 8.1 | 210 |

<!-- Chinese PDF p.23 -->

Source des données : squashfs : ajouter le support zstd.

<!-- Chinese PDF p.23 -->

## 3. Questions relatives à l'EMMC {#3-emmc-issues}

<!-- Chinese PDF p.23 -->

### 3.1 Erreurs de communication EMMC intermittentes dans le noyau {#31-intermittent-emmc-communication-errors-in-the-kernel}

<!-- Chinese PDF p.23 -->

Plusieurs causes sont possibles. Les cas rencontrés dans la source sont les suivants :

Capacité externe VDDI trop petite. Le contrôleur EMMC nécessite une tension de fonctionnement d'environ 1.2V, généralement dérivée de VCCQ par l'intermédiaire d'un LDO. Le condensateur sur VDDI filtre cette alimentation 1.2V. La plupart des paquets EMMC relient déjà un petit condensateur interne au VDDI, mais différents fabricants et modèles ont différents contrôleurs et valeurs du condensateur interne, de sorte que les exigences de capacité VDDI externes diffèrent. Exigences types en matière de sources:

<!-- Chinese PDF p.23 -->

| Mode d'exploitation | Capacité VDDI |
| --- | --- |
| HS400 | 1 - 2.2uF (certains dispositifs 2-4,7uF) |
| Modes non HS400 | 0,1uF - 2,2uF |

<!-- Chinese PDF p.23 -->

Un condensateur VDDI externe sous-dimensionné ou défaillant peut expliquer pourquoi le périphérique A fonctionne mais le remplacer par le périphérique B produit des erreurs de communication intermittentes.

<!-- Chinese PDF p.24 -->

Valeurs de capacité VDDI suggérées (utiliser la limite supérieure ou la proche):

<!-- Chinese PDF p.24 -->

| Plateforme | Mode d'exploitation | Capacité VDDI |
| --- | --- | --- |
| RK3399 | HS400 | 2.2uF |
| Autres plateformes | HS200,DDR50, DTS 50 | 1uF |

<!-- Chinese PDF p.24 -->

Condensateur VCCQ manquant ou sous-dimensionné côté hôte. EMMC 5.1 lit et écrit très rapidement; les capacités supérieures écrivent généralement plus vite. Le courant transitoire VCC et VCCQ peut dépasser 400mA (environ 200mA pour la plupart des appareils). Sans capacité VCCQ suffisante côté hôte, VCCQ peut s'effondrer au démarrage ou pendant l'utilisation, causant des erreurs de lecture EMMC.

Dispositifs ESD sur les lignes EMMC DATA. Les cartes SD ont besoin de dispositifs ESD, mais EMMC est soudé sur la carte et non branché à chaud, de sorte que la source dit que les dispositifs ESD supplémentaires sont inutiles. Une capacité excessive en ESD peut fausser gravement les signaux et causer des erreurs HS400/HS200.

EMMC CLK/CMD trop proche des signaux à grande vitesse tels que HDMI. L'interférence peut causer des erreurs de communication.

Les longueurs de trace EMMC inégales et la résistance aux grandes séries sur CMD/CLK. HS200 et HS400 utilisent tous deux une horloge 200MHz. Ces conditions rétrécissent la fenêtre de lecture valide, ce qui rend les erreurs plus probables en tant que variation de tension et de température.

<!-- Chinese PDF p.24 -->

### 3.2 Impossible de vérification ou manque d'EMMC pendant la mise à niveau {#32-emmc-missing-or-verification-fails-during-upgrade}

<!-- Chinese PDF p.24 -->

Plusieurs causes sont possibles. Sélection incorrecte du VCCQ : VCCQ prend en charge 1.8V et 3.3V, et l'entrée/sortie de l'hôte doit être configurée en conséquence. Une sélection d'E/S est généralement liée à la VCC ou au sol; consultez le schéma.

<!-- Chinese PDF p.24 -->

| Tension VCCQ | Mode I/O de l'hôte | Résultat |
| --- | --- | --- |
| 1.8V | 1.8V | Normal |
| 1.8V | 3.3V | Ne fonctionne pas |
| 3.3V | 1.8V | Peut fonctionner à faible vitesse; erreurs à grande vitesse |
| 3.3V | 3.3V | Normal |

<!-- Chinese PDF p.24 -->

Capacité VDDI insuffisante : voir la discussion VDDI précédente (la référence croisée source indique -1.1.

Soudage EMMC ou dommages causés par un dispositif : certaines boules DNU/NC doivent rester réservées et peuvent être reliées à l'intérieur au sol ou au VCCQ. Les connecter à d'autres E/S dans le PCB peut raccourcir les données ou la puissance sur certains modèles. Une mauvaise soudure manuelle peut empêcher la détection. La température excessive de réécoulement ou l'humidité dans le composant peut l'endommager et empêcher la détection de l'hôte.

<!-- Chinese PDF p.25 -->

### 3.3 Dommages EMMC ou perte de micrologiciel après utilisation {#33-emmc-damage-or-firmware-loss-after-use}

<!-- Chinese PDF p.25 -->

Principaux cas de sources:

Les défauts des dispositifs EMMC se répartissent généralement en deux catégories:

<!-- Chinese PDF p.25 -->

**1.** Un appareil individuel développe la corruption de données après utilisation, par exemple en raison de blocs défectueux; reprogrammation firmware hôte peut la réparer. Si EMMC interne firmware échoue, le périphérique doit être remplacé. La source signale une probabilité de défaillance généralement inférieure à un sur mille, pas un taux ArmSoM-mesuré.

<!-- Chinese PDF p.25 -->

**2.** Les défauts du micrologiciel EMMC peuvent causer une perte de données généralisée ou une défaillance du micrologiciel, avec un taux de défaillance beaucoup plus élevé. Cela exige que la FFU mette à jour le firmware EMMC ou la réinitialisation de l'appareil.

L'endurance épuisée par un système excessif écrit : une mauvaise conception ou configuration d'application/Android peut générer des écritures aléatoires excessives de petits logs. L'amplification d'écriture EMMC peut être grande : un log write 1KB peut nécessiter une écriture de page 16KB, plus des mises à jour du système de fichiers, totalisant trois writes ou 48KB dans l'exemple source.

EMMC 5.1 EXT CSD expose les informations d'endurance : DEVICE_LIFE_TIME_EST_TYP_B [269], PRE_EOL_INFO [267] et DEVICE_LIFE_TIME_EST_TYP_B [268]. Le nom TYPE_B en double est l'orthographe source, non corrigé silencieusement. Lire la DCT EXT comme suit:

<!-- Chinese PDF p.25 -->

**1.** Lisez-le en utilisant mmc-utils; consultez l'aide de l'utilitaire.

<!-- Chinese PDF p.25 -->

**2.** Dans une console Linux, catez le nœud EMMC ext_csd. Sa position varie selon le système; localisez-le avec la recherche ext_csd comme décrit dans la source.

<!-- Chinese PDF p.25 -->

```text
cat /sys/kernel/debug/mmc0/mmc0:0001/ext_csd
```

<!-- Chinese PDF p.25 -->

**3.** En mode maskrom upgrade, téléchargez un chargeur de débogage dont le nom de fichier contient dump_ext_csd. Le port série imprime les informations EXT CSD.

Outil de mise à jour Linux & Android_Console_Tool:

<!-- Chinese PDF p.25 -->

```text
db xxxloaderxxx.bin
```

<!-- Chinese PDF p.25 -->

Outil Android :

<!-- Chinese PDF p.25 -->

![3.3 Perte de dommages ou de firmware EMMC après utilisation: chiffre original chinois, page 25](/docs/rockchip-storage-faq/assets/cn-p025-figure-01.webp)

*3.3 Perte de dommages ou de firmware EMMC après utilisation: chiffre original chinois, page 25*

<!-- Chinese PDF p.25 -->

EXT CSD informations d'endurance:

<!-- Chinese PDF p.26 -->

DEVICE_LIFE_TIME_EST_TYP_B [269] et DEVICE_LIFE_TIME_EST_TYP_B [268] enregistrent l'endurance du programme/du système EMMC; voir le tableau. Les deux identifiants conservent l'orthographe source.

<!-- Chinese PDF p.26 -->

| Valeur | Descriptif |
| --- | --- |
| 0x00 | Non défini |
| 0x01 | 0% - 10% durée de vie du dispositif utilisé |
| 0x02 | 10% -20% durée de vie de l'appareil utilisé |
| 0x03 | 20% -30% durée de vie de l'appareil utilisé |
| 0x04 | 30% - 40% durée de vie du dispositif utilisé |
| 0x05 | 40 % - 50 % de la durée de vie de l'appareil utilisé |
| 0x06 | 50% - 60% durée de vie du dispositif utilisé |
| 0x07 | 60% - 70% durée de vie de l'appareil utilisé |
| 0x08 | 70 % - 80 % durée de vie du dispositif utilisé |
| 0x09 | 80% - 90% durée de vie de l'appareil utilisé |
| 0x0A | 90% - 100% durée de vie de l'appareil utilisé |
| 0x0B | Dépasse la durée de vie maximale estimée du dispositif |
| Autres | Réservé |

<!-- Chinese PDF p.26 -->

PRE_EOL_INFO [267] indique si les blocs réservés EMMC sont épuisés; voir le tableau:

<!-- Chinese PDF p.26 -->

| Valeur | Informations préalables à l'EOL. | Descriptif |
| --- | --- | --- |
| 0x00 | Non défini |   |
| 0x01 | Normal | Normal |
| 0x02 | Avertissement | Consommé 80% du bloc réservé |
| 0x03 | Urgent |   |
| 0x04 ~ 0xFF | Réservé |   |

<!-- Chinese PDF p.26 -->

Perte de puissance pendant l'OTA: la source dit Android sort après 7.1 mettre à jour directement les blocs de partition du système plutôt que les fichiers. Une perte de puissance inattendue pendant l'OTA peut donc corrompre la partition du système.

<!-- Chinese PDF p.26 -->

### 3.4 EMMC reste en maskrom après mise à niveau {#34-emmc-remains-in-maskrom-after-upgrading}

<!-- Chinese PDF p.26 -->

Mauvaise soudure EMMC ou problèmes de PCB : bottes BOOTROM en mode 8 bits. Si une ligne EMMC D1–D7 n'est pas correctement connectée, le mode 8 bits ne peut pas fonctionner. Mauvaise soudure :

<!-- Chinese PDF p.27 -->

Si seulement les échantillons individuels échouent, la mauvaise soudure est la cause habituelle.

Problème de PCB : si tous les échantillons échouent, soupçonnez le PCB, par exemple des traces de données acheminées par des balles RFU ou DNU.

<!-- Chinese PDF p.27 -->

![3.4 L'EMMC reste en maskrom après mise à jour: chiffre original chinois, page 27](/docs/rockchip-storage-faq/assets/cn-p027-figure-01.webp)

*3.4 L'EMMC reste en maskrom après mise à jour: figure originale chinoise, page 27*

<!-- Chinese PDF p.27 -->

Uboot/trust manquant ou déplacé : si l'image est absente ou programmée au mauvais décalage, Miniloader ne peut pas démarrer U-Boot et retourne en mode maskrom. Serial logs affiche Miniloader démarrage puis redémarrage.

<!-- Chinese PDF p.27 -->

## 4. Problèmes éclairs {#4-flash-issues}

<!-- Chinese PDF p.27 -->

### 4.1 Taux de lecture/écriture Flash {#41-flash-readwrite-rates}

<!-- Chinese PDF p.27 -->

Essai général (proche de l'optimum): utiliser dd pour tester au moins 10MB de l'espace.

<!-- Chinese PDF p.28 -->

| Type de périphérique | Environnement d'essai | Lecture séquentielle | Écrire séquentiel |
| --- | --- | --- | --- |
| SLC Nand | Linux | 16MB/s(IO 30MHz) | 4MB/s(IO 30MHz) |
| SPI Nand | Linux | 10.8MB/s (IO 80MHz) | 4.0 MB/s (IO 48MHz) |
| IPV non plus | Linux | 24.0MB/s(IO 80MHz) | 100~200 KB/s(IO 48MHz) |
| IPV non plus | RTT | 35MB/s (IO 80MHz) | 100~200KB/s(IO 80MHz) |

<!-- Chinese PDF p.28 -->

| Type de périphérique | Environnement d'essai | Lire au hasard 4K | Écrire au hasard 4K |
| --- | --- | --- | --- |
| IPV non plus | RKOS | 13MB/s (IO 80MHz) | 100~200 KB/s(IO 48MHz) |

<!-- Chinese PDF p.28 -->

Essai spécial de vitesse d'écriture 1 (saturation proche), environnement source:

- RK3308_V10_EVB.
- Amandes 4.4, 64 bits.
- partition utilisateur : 352MB.
- Capacité Flash: 512MB.

Cas d'essai:

<!-- Chinese PDF p.28 -->

```text
Sub Main
    while (1)
        crt.Screen.Send "rm /userdata/test && sync"
        crt.Screen.Send chr (13)
        crt.Sleep 2000
        crt.Screen.Send "time dd if=/dev/zero of=/userdata/test bs=1M count=350 && sync"
        crt.Screen.Send chr (13)
        crt.Screen.waitForString "real"
        crt.Sleep 2000
    wend
End Sub
```

<!-- Chinese PDF p.28 -->

Conclusion de la source : une demi-heure de test a donné un taux d'écriture entièrement chargé de 2.0 MB/s. Ce n'est pas une mesure ArmSoM.

<!-- Chinese PDF p.28 -->

### 4.2 Protection contre l'écriture éclair {#42-flash-write-protection}

<!-- Chinese PDF p.28 -->

Protection pour l'écriture Flash :

- La protection des logiciels est généralement supportée par les appareils, mais les implémentations varient.
- Certains appareils supportent la broche wp# matérielle. RK ne peut pas contrôler cette broche directement; si nécessaire, utilisez le contrôle GPIO.

Le système de stockage RK décrit dans la source n'ajoute aucune manipulation de la protection par écrit : le stockage utilise une interface de lecture/écriture unifiée, une transaction complète de lecture/écriture ne devrait pas théoriquement être déclenchée par un signal anormal, et les systèmes de protection varient considérablement d'un appareil à l'autre.

<!-- Chinese PDF p.29 -->

### 4.3 La sélection de puces logicielles est incompatible avec le flash à deux vitesses {#43-software-chip-selection-is-incompatible-with-two-die-flash}

<!-- Chinese PDF p.29 -->

Le cadre logiciel actuel ne supporte pas un dispositif empilé contenant deux dispositifs flash du même type lorsque la sélection de puces est mise en œuvre dans le logiciel.

<!-- Chinese PDF p.29 -->

### 4.4 Logs typiques du noyau après initialisation de stockage échouée {#44-typical-kernel-logs-after-failed-storage-initialization}

<!-- Chinese PDF p.29 -->

Si l'initialisation du stockage échoue, les partitions MTD correspondantes ne sont pas créées. Le système continue néanmoins jusqu'à ce qu'il essaie de monter un système de fichiers racine non-ramdisk, puis s'arrête avec des messages tels que -en attente pour root......-.

<!-- Chinese PDF p.29 -->

### 4.5 S'assurer que les écritures aux nœuds du périphérique de stockage atteignent les médias {#45-ensuring-writes-to-storage-device-nodes-reach-media}

<!-- Chinese PDF p.29 -->

La source suggère d'ajouter O_SYNC ou O_DIRECT à fopen, ou d'appeler fsync après avoir écrit. Pour les mises à jour dd image, il recommande iflag=nocache et oflag=direct. Les noms de source fopen bien que ces drapeaux appartiennent normalement à ouvrir; l'incohérence est conservée pour vérification, et non pas réécrite silencieusement.

<!-- Chinese PDF p.29 -->

### 4.6 Remplacer les dispositifs flash {#46-replacing-flash-devices}

<!-- Chinese PDF p.29 -->

T/A et S/A dans la liste de support : RK SPI-flash controller IP est compatible entre les plateformes. T/A désigne un échantillon validé sur la plate-forme de validation de stockage; S/A indique une plate-forme compatible. La source permet aux produits d'utiliser flash avec T/A ou S/A support.

Nouveaux matériaux NAND : RK valide la fonctionnalité de base et la stabilité des échantillons soumis sur la plateforme d'essai. Les produits actuels devraient subir des tests flash supplémentaires, y compris la cohérence du signal avant/après le remplacement de l'appareil et la conformité aux spécifications de l'appareil, ainsi que la robustesse inattendue-perte. Voir Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.pdf.

<!-- Chinese PDF p.29 -->

### 4.7 Diagnostiquer les échecs de téléchargement/programmation du firmware TFTP {#47-diagnosing-tftp-firmware-downloadprogramming-failures}

<!-- Chinese PDF p.29 -->

Diagnostic initial: calcul et comparaison de md5sum à chaque étape:

**1.** Après la création de l'image de mise à jour.
**2.** Après le téléchargement par TFTP; un décalage suggère des problèmes de réseau ou DRAM.
**3.** Lire en ligne après la programmation flash et calculer md5sum; un décalage suggère un dysfonctionnement flash. Réduire la vitesse du flash ou passer à des transferts monolignes pour étudier.
**4.** Entrez maskrom, lisez l'image et calculez md5sum; comparez avec le résultat de lecture en ligne.

Si le flash est initialement suspecté:

<!-- Chinese PDF p.30 -->

Si la réduction de vitesse ou l'utilisation d'une seule ligne aide, mesurez la qualité du signal et la stabilité de l'alimentation flash, puis ajustez le matériel et vérifiez si les paramètres par défaut fonctionnent. Si cela n'aide pas, consultez l'ingénieur logiciel de stockage RK.

<!-- Chinese PDF p.30 -->

### 4.8 Interfaces U-Boot MTD versus mtd_block {#48-u-boot-mtd-versus-mtd_block-interfaces}

<!-- Chinese PDF p.30 -->

![4.8 Interfaces U-Boot MTD contre mtd_block: chiffre original chinois, page 30](/assets/localized/figures/en/e198efb8bae5d31e1463.webp)

*4.8 Interfaces U-Boot MTD contre mtd_block : figure originale chinoise, page 30*

<!-- Chinese PDF p.30 -->

Mauvaise correspondance entre le programme et la granularité : NOR et NAND ont différentes unités minimales d'effacement et de programme. L'écriture de 256B dans un secteur NOR 4K nécessite l'effacement de 4K, de sorte que les autres octets (4KB - 256B) doivent être sauvegardés au préalable et restaurés.

Interfaces MTD versus blocs:

- La DMT exige que la couche supérieure gère les opérations de programme/effacement.
- Les interfaces de bloc permettent d'absorber un secteur de lecture/écriture logique minimum; l'accès à un secteur n'affecte pas les autres, car l'inadéquation granularité est gérée en interne.
- Linux mtdblock expose 512B secteurs logiques et maintient la relation program/erase donc écrire un secteur 512B gère l'inadéquation.

RK SDK U-Boot implémente la logique correspondante basée sur Linux.

<!-- Chinese PDF p.30 -->

### 4.9 Défaillances de la contrainte à basse température {#49-flash-stress-failures-at-low-temperature}

<!-- Chinese PDF p.30 -->

Première mesure si les niveaux de traction/d'aspiration du sel Flash VCCIO sont anormaux à basse température.

<!-- Chinese PDF p.30 -->

### 4.10 Le contact accidentel entre le masque et le bouton perturbe les transferts {#410-accidental-maskrom-button-contact-disrupts-transfers}

<!-- Chinese PDF p.30 -->

Placez le bouton maskrom où il n'est pas facilement touché, donc l'opération accidentelle ne perturbe pas les transferts de données.

<!-- Chinese PDF p.30 -->

## 5. Problèmes de contrôleurs Flash {#5-flash-controller-issues}

<!-- Chinese PDF p.30 -->

### 5.1 Le cycle de fonctionnement de l'horloge de l'IPSF n'est pas de 50 % {#51-fspi-clock-duty-cycle-is-not-50}

<!-- Chinese PDF p.30 -->

L'horloge de sortie est divisée d'une PLL particulière dans l'arborescence des horloges. La division odiste ne peut pas produire un cycle de 50 %, ce qui rend le timing marginal au taux maximal périphérique. Même la division produit un cycle de service de 50 %.

<!-- Chinese PDF p.31 -->

### 5.2 Le FSPI n'est pas un SPI à usage général; seule la mémoire SPI est prise en charge {#52-fspi-is-not-general-purpose-spi-only-spi-memory-is-supported}

<!-- Chinese PDF p.31 -->

FSPI (anciennement SFC) prend en charge uniquement le timing de la mémoire SPI: cmd + addr (facultatif) + mannequin (facultatif) + données (facultatif). En particulier, il ne supporte pas la saisie de départ immédiatement après l'affirmation CS. Vérifiez soigneusement le timing. Pour les périphériques externes comme un FPGA, évaluer si le protocole répond à ces exigences. Référence du pilote de noyau: spi-rockchip-sfc.c.

<!-- Chinese PDF p.31 -->

### 5.3 La configuration/la durée de la retenue de l ' IPSF n ' est pas mesurée {#53-fspi-setuphold-timing-is-not-measured}

<!-- Chinese PDF p.31 -->

FSPI lit en U-Boot et le noyau utilisent par défaut des transferts en quatre lignes. Si le taux configuré est identique, les exigences de configuration/de retenue de lecture de l'hôte sont théoriquement identiques.

Rappel des faits:

<!-- Chinese PDF p.31 -->

**1.** Bases de lecture de l'échantillon de l'IPSF. FSPI utilise le mode SPI 0: CPOL horloge ralenti bas, l'échantillonnage de l'ACSP sur le premier bord. L'échantillonnage de lecture est ensuite déplacé d'un demi-cycle, vers le bord de chute.

<!-- Chinese PDF p.31 -->

![5.3 La configuration/la durée de la retenue de l'IPSF n'est pas mesurée: chiffre original chinois, page 31](/docs/rockchip-storage-faq/assets/cn-p031-figure-01.webp)

*5.3 La configuration/la durée de la retenue de l'IPF n'est pas mesurée : chiffre original chinois, page 31*

<!-- Chinese PDF p.31 -->

**2.** Exigences de la DLL (ligne de retard). Le délai combiné d'entrée/sortie de contraintes de temps FSPI et le délai de sortie de la plupart des appareils laisse un temps de configuration/d'attente marginal, donc une ligne de retard est ajoutée pour trouver la meilleure marge d'échantillonnage.

<!-- Chinese PDF p.31 -->

**3.** Caractéristiques DLL. RK FSPI prend en charge une ligne de délai de lecture-échantillonnage. Son retard est ajouté à l'intérieur de la puce et ne peut pas être mesuré à l'entrée/sortie. DLL est affectée par PVT et le processus de fabrication; le retard n'est ni constant ni un retard de verrouillage de phase. Il est superposé sur l'échantillonnage de coulisse décrit ci-dessus. Ainsi, le délai DLL exact ne peut pas être calculé et n'est pas visible dans le signal externe.

<!-- Chinese PDF p.31 -->

**4.** Politique du logiciel DLL. Activez DLL lorsque le taux d'entrée/sortie dépasse 50MHz. Chaque étape du logiciel l'accorde en comparant les ID flash.

Résumé: La configuration/la position de lecture de l'installation/la position de l'installation du serveur RK FSPI n'est pas mesurée car la plupart des horloges d'entrée/sortie du serveur FSPI dépassent 50MHz et utilisent la DLL, dont le moment d'échantillonnage interne réel n'est pas mesurable externement comme expliqué ci-dessus. En dessous de 50MHz, le système d'échantillonnage FSPI de base présente une marge substantielle.

<!-- Chinese PDF p.32 -->

### 5.4 Deux puces FSPI peuvent-elles sélectionner des périphériques différents? {#54-can-two-fspi-chip-selects-connect-different-devices}

<!-- Chinese PDF p.32 -->

Si la puce fournit une extension d'E/S FSPI CS1N, l'IP supporte théoriquement deux sélections de puces. Seul le périphérique CS0N est bootdev. Les deux appareils partagent de nombreux E/S, de sorte que l'interférence peut affecter les taux d'exploitation. Effectuez une évaluation complète du matériel/logiciel.

<!-- Chinese PDF p.32 -->

## 6. Questions relatives à la NAND {#6-nand-issues}

<!-- Chinese PDF p.32 -->

### 6.1 Modification de PX30 NAND en rkflash {#61-changing-px30-nand-to-rkflash}

<!-- Chinese PDF p.32 -->

Voir le chapitre Stockage de Rockchip_Developer_Guide_UBoot_Nextdev_CN pour rk_nand/rk_flash. rk_nand sert principalement des NAND MLC/TLC de haute capacité; rk_flash sert des NAND SLC. Les SDK PX30 fournissent généralement des firmwares NAND de haute capacité, de sorte que le passage à NAND SLC nécessite des modifications de pilote.

<!-- Chinese PDF p.32 -->

**1.** Dans rkbin, utilisez le firmware Loader emballé avec RKBOOT/PX30MINIALL_SLC.ini.

<!-- Chinese PDF p.32 -->

**2.** En U-Boot, suivez le chapitre Stockage de Rockchip_Developer_Guide_UBoot_Nextdev_CN et remplacez le pilote RKNAND par RKFLASH.

<!-- Chinese PDF p.32 -->

**3.** De même dans le noyau, changer RK_NAND en RK_FLASH et activer nandc0 dans DTS.

Problème possible — Q1: U-Boot ne peut pas démarrer normalement. A1: le pilote de stockage ou DTS ne peuvent pas être configurés correctement. Utilisez les commandes suivantes pour vérifier :

<!-- Chinese PDF p.32 -->

```text
=> dm tree
...
# 正常设备应有以下类似打印
rksfc [ + ] rksfc |-- sfc@ff4c0000 **
blk [ + ] rkflash_blk | |-- sfc@ff4c0000.spinand.blk
blk [ ] rkflash_blk | `-- sfc@ff4c0000.spinor.blk
```

<!-- Chinese PDF p.32 -->

### 6.2 Règles pour les lectures/écritures NAND personnalisées en U-Boot {#62-rules-for-custom-nand-readswrites-in-u-boot}

<!-- Chinese PDF p.32 -->

Pour les opérations d'effacement/écriture peu fréquentes, appeler directement MTD peut être acceptable. Certains clients, cependant, log souvent des données dans U-Boot à une partition brute sans système de fichiers et ne veulent pas utiliser la partition fournisseur. Pour réduire l'usure NAND à partir de l'effacement/écriture en place, ajouter une partition dédiée et implémenter lit/écritures comme la partition fournisseur. Référence: arch/arm/mach-rockchip/vendor.c, interfaces mtd_vendor_storage_init et mtd_vendor_write.

Mise en œuvre de la répartition entre fournisseurs :

<!-- Chinese PDF p.33 -->

L'initialisation détecte vnvm et enregistre l'interface du fournisseur si elle est présente. Deux copies sont écrites à chaque fois; les écritures sont alignées sur la page et commencent à la première page d'un bloc, tandis que l'effacement couvre l'ensemble du bloc.

<!-- Chinese PDF p.33 -->

### 6.3 Répartition des espaces par NAND SFTL {#63-nand-sftl-space-allocation}

<!-- Chinese PDF p.33 -->

| Capacité du périphérique | idblock | Données utilisateur | Données réservées | bloc de systèmes | Sur la tête |
| --- | --- | --- | --- | --- | --- |
| 128MB | 2MB | 107MB | 11MB | 8MB | 14.8% |
| 256MB | 2MB | 218MB | 24MB | 12MB | 14% |
| 512MB | 2MB | 464MB | 31MB | I5MB | 9% |

<!-- Chinese PDF p.33 -->

La région 11M est utilisée pour l'échange de données flash pour améliorer l'efficacité de lecture/écriture; le bloc sys est dédié à FTL.

<!-- Chinese PDF p.33 -->

### 6.4 Ne pas combiner des images NAND séparées en une seule opération de programmation {#64-do-not-combine-separate-nand-images-into-one-programming-operation}

<!-- Chinese PDF p.33 -->

Un programmeur doit finalement programmer les partitions séparément car la gestion des mauvais blocs d'exécution est partition-locale, et la préprogrammation doit correspondre. Certains programmeurs supportent un packaging all_in_one personnalisé ou open-source : des images séparées sont emballées ensemble, éventuellement avec des métadonnées de partition, puis le programmeur analyse les métadonnées spéciales, décompaquets et partitions de programmes individuellement. Obtenez une démo du fabricant du programmeur ou en développez une. RK a analysé un format tout-en-un; voir le document de programmeur SPI NAND 20210804_flash_programmer.

<!-- Chinese PDF p.33 -->

### 6.5 Gestion des mauvaises tables de blocs dans les NAND open-source {#65-bad-block-table-management-in-open-source-nand}

<!-- Chinese PDF p.33 -->

Exigences de la table des blocs défectueux : presque toutes les opérations NAND doivent savoir si un bloc flash est mauvais. Sans mise en cache, chaque requête relise le marqueur de mauvais blocs depuis une page flash, ce qui coûte du temps d'entrée/sortie. De nouveaux marqueurs de mauvais blocs ne sont pas toujours écrits de façon fiable lorsqu'un bloc devient instable.

MTD cache le premier résultat dérivé d'E/O dans une table de blocs défectueux; les requêtes répétées utilisent ce cache. Redémarrer la reconstruction, de sorte que la table devrait également être sauvegardée dans le stockage non volatil. Référence de cache: drivers/mtd/nand/bbt.c.

SLC NAND BBT en flash: le cadre open-source SLC NAND intègre déjà la gestion persistante des mauvais blocs, la centralisation et la mise à jour des informations de mauvais blocs.

<!-- Chinese PDF p.34 -->

SPI NAND BBT en flash : le cadre open-source décrit dans la source ne fournit pas une gestion persistante des blocs défectueux de SPI NAND. RK fournit donc son propre support, activé par défaut. Code — U-Boot:

<!-- Chinese PDF p.34 -->

```text
drivers/mtd/nand/bbt.c
```

<!-- Chinese PDF p.34 -->

Noyau :

<!-- Chinese PDF p.34 -->

```text
drivers/rkflash/sfc_nand_mtd_bbt.c
```

<!-- Chinese PDF p.34 -->

Caractéristiques:

<!-- Chinese PDF p.34 -->

**1.** Intégre le mécanisme bbt.cache existant dans drivers/mtd/nand/bbt.c.

<!-- Chinese PDF p.34 -->

**2.** Réservez les quatre derniers blocs NAND comme stockage de mauvais bloc candidat; ajustez la partition finale en conséquence.

<!-- Chinese PDF p.34 -->

**3.** Générer la table en U-Boot sur la première puissance-on.

<!-- Chinese PDF p.34 -->

**4.** Rédigez deux copies à chaque fois.

<!-- Chinese PDF p.34 -->

**5.** La source dit que la gestion des blocs défectueux U-Boot ne comporte pas d'impasse parce qu'elle n'a pas de véritable mutex/multithreading dans ce contexte.

<!-- Chinese PDF p.34 -->

## 7. Questions parallèles concernant les NAND SLC {#7-parallel-slc-nand-issues}

<!-- Chinese PDF p.34 -->

### 7.1 Création d'images de la BID de SLC NAND PX30 {#71-creating-px30-slc-nand-idb-images}

<!-- Chinese PDF p.34 -->

Différentes images nécessitent différentes méthodes de création:

<!-- Chinese PDF p.34 -->

**1.** IDB: exportez une image avec OOB à travers le programmeur, en commençant par le bloc flash 0; la longueur est normalement deux blocs flash.

<!-- Chinese PDF p.34 -->

**2.** Autres images : utilisez programmer_image_tool avec -l pour modifier l'arrangement de la liste liée.

<!-- Chinese PDF p.34 -->

Les images du programmeur IDB PX30 sont créées séparément parce que les plates-formes plus anciennes ajoutent une page flash-info et une CEC spéciale à la région IDB SLC NAND. programmer_image_tool ne met pas en œuvre cette option; les nouvelles plates-formes n'ont pas de page flash-info.

<!-- Chinese PDF p.34 -->

### 7.2 L'analyse du fabricant rapporte plusieurs mauvais blocs consécutifs de NAND SLC {#72-manufacturer-analysis-reports-many-consecutive-bad-slc-nand-blocks}

<!-- Chinese PDF p.34 -->

Après avoir retiré un appareil SLC NAND et l'avoir vérifié avec un programmeur ou un autre outil, les clients ou les fabricants peuvent conclure que l'utilisation de RK a créé de nombreuses marques de mauvais blocs. La source dit que cette conclusion est incorrecte : RK FTL utilise une table de mauvais blocs, et l'octet de rechange 0 dans les blocs utilisés ne peut pas être interprété comme un marqueur de mauvais blocs ordinaire. L'inspection par un tiers d'un dispositif enlevé n'est donc pas concluante; analysez les cas de défaillances réelles au cas par cas.

<!-- Chinese PDF p.35 -->

### 7.3 Le programmeur SLC NAND ne supporte pas les images de master-device {#73-slc-nand-programmer-does-not-support-master-device-images}

<!-- Chinese PDF p.35 -->

Supposons que l'image - - contient uniquement des données :

<!-- Chinese PDF p.35 -->

**1.** SPI NAND s'appuie sur l'ECC côté appareil, de sorte que l'image programmée ne contient que des données et l'ECC est fourni par l'appareil.

<!-- Chinese PDF p.35 -->

**2.** SLC NAND s'appuie sur BCH généré par l'hôte pour la protection des CCE. Après le traitement d'une page par RK BCH, les données et OOB (métadonnées plus code BCH) sont stockées comme indiqué :

<!-- Chinese PDF p.35 -->

![7.3 Le programmeur SLC NAND ne supporte pas les images de master-device: figure originale chinoise, page 35](/docs/rockchip-storage-faq/assets/cn-p035-figure-01.webp)

*7.3 Le programmeur SLC NAND ne supporte pas les images de master-device: figure originale chinoise, page 35*

<!-- Chinese PDF p.35 -->

Re-relayer: la disposition normale des données + OOB devient interleaved data + OOB + data + OOB ... . L'emplacement initial du premier octet de bad-block-marker tombe maintenant à l'intérieur des données. Après programmation, SLC NAND ne peut pas être jugé par le fabricant par défaut règle de marqueur premier octet de bad-block. Le logiciel RK identifie un bad-block en confirmant d'abord la défaillance de BCH et en vérifiant ensuite le premier octet de OOB pour le marqueur de bad-block.

<!-- Chinese PDF p.35 -->

### 7.4 Les images du programmeur SLC NAND contiennent des données plus OOB {#74-slc-nand-programmer-images-contain-data-plus-oob}

<!-- Chinese PDF p.35 -->

OOB (metadata et BCH) est ajouté lors de la création d'images. Configurez l'image du programmeur comme des données avec OOB.

<!-- Chinese PDF p.36 -->

![7.4 Les images du programmeur SLC NAND contiennent des données plus OOB: chiffre original chinois, page 36](/assets/localized/figures/en/04fe51724e6183e4d7bc.webp)

*7.4 Les images du programmeur SLC NAND contiennent des données plus OOB: chiffre original chinois, page 36*

<!-- Chinese PDF p.36 -->

### 7.5 Les images SLC NAND SDK contiennent des données sans OOB {#75-slc-nand-sdk-images-contain-data-without-oob}

<!-- Chinese PDF p.36 -->

OOB (metadata et BCH) est ajouté par le contrôleur; l'image programmée par l'utilisateur contient uniquement des données.

<!-- Chinese PDF p.37 -->

![7.5 Les images SLC NAND SDK contiennent des données sans OOB: chiffre original chinois, page 37](/assets/localized/figures/en/371bfa6a27194ec1ba0f.webp)

*7.5 Les images SLC NAND SDK contiennent des données sans OOB: chiffre original chinois, page 37*

<!-- Chinese PDF p.37 -->

### 7.6 Mise en page du logiciel SLC NAND ECC {#76-slc-nand-software-ecc-layout}

<!-- Chinese PDF p.37 -->

RK SDK parallèle SLC NAND utilise le module BCH de contrôle hôte pour ECC, configuré comme 16bits/1KB. Présentation:

<!-- Chinese PDF p.37 -->

![7.6 Mise en page du logiciel SLC NAND ECC: figure originale chinoise, page 37](/docs/rockchip-storage-faq/assets/cn-p037-figure-02.webp)

*7.6 Mise en page du logiciel SLC NAND ECC: figure originale chinoise, page 37*

<!-- Chinese PDF p.37 -->

### 7.7 Optimisation du débit de NAND SLC rkflash du noyau {#77-optimizing-kernel-rkflash-slc-nand-throughput}

<!-- Chinese PDF p.37 -->

Échange de droits d'émission des processeurs:

<!-- Chinese PDF p.37 -->

**1.** Mettre à jour le patch de stockage en utilisant le lien source stockage-patch.

<!-- Chinese PDF p.37 -->

**2.** Dans drivers/rkflash/nandc.c, changez de 20 à 30 à 5-10 usleep_range. La source décrit l'ajustement de la granularité du sommeil pour optimiser le planning des fils CPU au prix d'une certaine vitesse de transfert. Inversement, l'augmentation de la durée du sommeil réduit la charge de CPU sous un débit élevé d'E/S. Ce sont des énoncés sources; accordez seulement après avoir mesuré la charge réelle.

<!-- Chinese PDF p.37 -->

### 7.8 Optimisation des taux de lecture SPL MTD SLC NAND {#78-optimizing-spl-mtd-slc-nand-read-rates}

<!-- Chinese PDF p.37 -->

Contexte : Les spécifications des appareils PP NAND varient, de sorte que NandC est configuré avec prudence pour la stabilité. Les produits nécessitant une vitesse plus élevée peuvent appliquer des optimisations appropriées.

<!-- Chinese PDF p.38 -->

Mise à jour/vérification des patchs : pour RV1126, ajoutez le patch U-Boot suivant, rebâtissez et mettez à jour SPL pour 30MHz I/O :

<!-- Chinese PDF p.38 -->

```text
diff --git a/arch/arm/mach-rockchip/rv1126/rv1126.c b/arch/arm/mach-rockchip/rv1126/rv1126.c
index 84df82ab138..e3ae330e413 100644
--- a/arch/arm/mach-rockchip/rv1126/rv1126.c
+++ b/arch/arm/mach-rockchip/rv1126/rv1126.c
@@ -77,6 +77,7 @@ DECLARE_GLOBAL_DATA_PTR;
 #define CRU_CLKSEL_CON50       0x1c8
 #define CRU_CLKSEL_CON51       0x1cc
 #define CRU_CLKSEL_CON54       0x1d8
+#define CRU_CLKSEL_CON59       0x1ec
 #define CRU_CLKSEL_CON61       0x1f4
 #define CRU_CLKSEL_CON63       0x1fc
 #define CRU_CLKSEL_CON65       0x204
@@ -749,6 +750,11 @@ int arch_cpu_init(void)
        udelay(1);
        writel(0x00100000, CRU_BASE + CRU_SOFTRST_CON10);

+#ifdef CONFIG_SPL_BUILD
+       writel(0x00ff004, CRU_BASE + CRU_CLKSEL_CON59);
+       printf("NandC gpll=768,div=(%d+1)\n", readl(CRU_BASE + CRU_CLKSEL_CON59) & 0xff);
+#endif
+
        return 0;
 }
 #endif
diff --git a/drivers/mtd/nand/raw/rockchip_nand_spl.c b/drivers/mtd/nand/raw/rockchip_nand_spl.c
index 6e39287ef39..d6ed7038914 100644
--- a/drivers/mtd/nand/raw/rockchip_nand_spl.c
+++ b/drivers/mtd/nand/raw/rockchip_nand_spl.c
@@ -92,7 +92,7 @@ static u32 nand_block_num;

 static void nandc_init(struct rk_nand *rknand)
 {
-       writel(0x1081, rknand->regs + NANDC_REG_V6_FMWAIT);
+       writel(0x1061, rknand->regs + NANDC_REG_V6_FMWAIT);
 }

 static void rockchip_nand_wait_dev_ready(void __iomem *regs)
```

<!-- Chinese PDF p.38 -->

Après avoir augmenté la vitesse de NandC SPL, vérifiez :

<!-- Chinese PDF p.38 -->

**1.** Qualité du signal par rapport aux spécifications de l'appareil.

<!-- Chinese PDF p.38 -->

**2.** Stress stability; des tests de redémarrage répétés peuvent être utilisés.

<!-- Chinese PDF p.38 -->

### 7.9 Trop de blocs défectueux à l'opération de rupture de la queue de la NAND SLC {#79-too-many-bad-blocks-at-slc-nand-tail-break-mtd-operation}

<!-- Chinese PDF p.38 -->

Pour le noyau 4.19, vérifier d'abord que ce patch est appliqué:

<!-- Chinese PDF p.39 -->

```text
commit e323080273b1e6ad2862158c2c634bf9f36671b2
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Tue Aug 29 15:56:56 2023 +0800

    mtd: rawnand: rockchip: Modify the judgment of the last page

    Incorrect judgment without affecting bad block judgment logic.

    Change-Id: I123be12cc50e52e6a24c4276a5ac68208239af42
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.39 -->

## 8. SPI NAND Questions fréquemment posées {#8-spi-nand-frequently-asked-questions}

<!-- Chinese PDF p.39 -->

### 8.1 Compatibilité SPI NAND avec le choix du plan {#81-spi-nand-plane-select-compatibility}

<!-- Chinese PDF p.39 -->

Problème : RV1126/RV1109 ont des problèmes de compatibilité avec certains appareils SPI NAND à deux plans. La BID doit être réduite pour les faire monter, de sorte que ces appareils ne sont pas recommandés ; la liste de support indique cela.

Solutions de compatibilité : RK fournit une configuration SPL réduite, configs/rv1126-spl-spi-nand_defconfig. Déménagements principaux:

<!-- Chinese PDF p.39 -->

**1.** Autre support de stockage : carte parallèle NAND, EMMC, SPI NOR et SD.

<!-- Chinese PDF p.39 -->

**2.** Appui au GPT.

<!-- Chinese PDF p.39 -->

**3.** partitions A/B. Si ces caractéristiques sont nécessaires, on peut utiliser ci-dessous d'autres définitions non utilisées de l'appareil du fabricant pour les remplacer:

<!-- Chinese PDF p.39 -->

```text
CONFIG_MTD_SPI_NAND=y
CONFIG_SPI_NAND_GIGADEVICE=y
CONFIG_SPI_NAND_MACRONIX=y
CONFIG_SPI_NAND_MICRON=y
CONFIG_SPI_NAND_TOSHIBA=y
CONFIG_SPI_NAND_WINBOND=y
CONFIG_SPI_NAND_DOSILICON=y
CONFIG_SPI_NAND_ESMT=y
CONFIG_SPI_NAND_XTX=y
CONFIG_SPI_NAND_HYF=y
CONFIG_SPI_NAND_FMSH=y
CONFIG_SPI_NAND_FORESEE=y
CONFIG_SPI_NAND_BIWIN=y
```

<!-- Chinese PDF p.39 -->

Vérifiez si la BID combinant spl.bin et ddr.bin convient. Exécutez les opérations suivantes dans le répertoire U-Boot , en remplaçant ddr.bin par le firmware cible :

<!-- Chinese PDF p.40 -->

```text
./tools/mkimage -n rv1126 -T rksd -d ./../rkbin/bin/rv11/rv1126_ddr_924MHz_v1.05.bin:./spl/u-boot-spl.bin rv1126_idb1.bin
```

<!-- Chinese PDF p.40 -->

Dispositifs connus dans la source pour avoir ce numéro:

<!-- Chinese PDF p.40 -->

| Marquage du dispositif | ID0 | ID1 |
| --- | --- | --- |
| MT29F2G01ABA, XT26G02E, F50L2G41XA | 2C | 24 |
| DS35Q2GA-IB | E5 | 72 |
| DS35M2GA-IB | E5 | 22 |
| FM25S02A | A1 | E5 |
| DS35Q2GB-IB | E5 | F2 |
| DS35Q4GM | E5 | F4 |

<!-- Chinese PDF p.40 -->

BOOTROM ne peut pas scanner les données dans les blocs impairs 1, 3, 5, ... de ces appareils. Un bloc est 128KB; si la BID dépasse 128KB, il franchit une limite de bloc et BOOTROM ne peut pas trouver toutes les données de la BID, donc le chargement échoue.

<!-- Chinese PDF p.40 -->

### 8.2 Sélection de la NAND SPI 1.8V {#82-selecting-18v-spi-nand}

<!-- Chinese PDF p.40 -->

Les appareils 1.8V sont généralement disponibles auprès des fabricants. La source signale le soutien de sept fabricants; consultez la dernière liste de support flash plutôt que de considérer ce dernier comme un nombre courant. Avec la configuration du domaine et l'alimentation d'E/S correctement commutée, le pilote de stockage est compatible avec le fonctionnement 3.3V sans configuration particulière:

<!-- Chinese PDF p.41 -->

| Enregistrement des sources | Fabricant | Modèle | Capacité (bits) | Capacité (octets) | Tension | Interface |
| --- | --- | --- | --- | --- | --- | --- |
| 20230705 | XTX | XT26Q04DWSIGA | 4GB | 512MB | 1.7V- 1.95V | SPI-NAND |
| 20230705 | XTX | XT26Q01DWSIGA | 1GBits | 128MB | 1.7V- 1.95V | SPI-NAND |
| 20230705 | XTX | XT26Q02DWSIGA | 2GBits | 256MB | 1.7V- 1.95V | SPI-NAND |
| 20230705 | FORESEE | F35UQA002G-WWT | 2GBits | 256MB | 1.7V- 1.95V | SPI-NAND |
| 20230705 | FORESEE | F35UQA001G-WWT | 1GBits | 128MB | 1.7V- 1.95V | SPI-NAND |
| 20230317 | HYF | HYF1GQ4IDACAE | 1GBits | 128MB | 1.70V- 1.98V | SPI-NAND |
| 20230317 | HYF | HYF2GQ4IAACAE | 2GBits | 256MB | 1.70V- 1.98V | SPI-NAND |
| 20230217 | Dosilicium | DS35M12B-IB | 512MBit | 64MB | 1.7V- 1.95V | SPI-NAND |
| 20220901 | MXIC | MX35UF1GE4AD- Z4I | 1GBits | 128MB | 1.7V- 1.95V | SPI-NAND |
| 20220818 | MXIC | MX35UF4GE4AD- Z4I | 4GB | 512MB | 1.7V- 1.95V | SPI-NAND |
| 20220818 | MXIC | MX35UF2GE4AD- Z4I | 2GBits | 256MB | 1.7V- 1.95V | SPI-NAND |
| 20210918 | GigaAppareil | GD5F2GM7REYIGY | 2GBits | 256MB | 1.7V- 2.0V | SPI-NAND |
| 20210911 | Dosilicium | DS35M2GA-IBR | 2GBits | 256MB | 1.7V- 2.0V | SPI-NAND |
| 20210911 | Dosilicium | DS35M1GA-IBR | 1GBits | 128MB | 1.7V- 1.95V | SPI-NAND |
| 20210911 | Dosilicium | DS35M1GB-IB | 1GBits | 128MB | 1.7V- 1.95V | SPI-NAND |
| 20210911 | GigaAppareil | GD5F2GQ5REYIG | 2GBits | 256MB | 1.7V- 2.0V | SPI-NAND |
| 20210911 | GigaAppareil | GD5F1GQ5REYIG | 1GBits | 128MB | 1.7V- 2.0V | SPI-NAND |
| 200701 | Dosilicium | DS35M1GA-IBR | 1GBits | 128MB | 1.65V- 1.95V | SPI-NAND |
| 200831 | MXIC | MX35UF1GE4AC- Z4I | 1GBits | 128MB | 1.7V- 1.95V | SPI-NAND |
| 200831 | MXIC | MX35UF2GE4AC- Z4I | 2GBits | 256MB | 1.7V- 1.95V | SPI-NAND |

<!-- Chinese PDF p.42 -->

### 8.3 Numéro de perte de puissance HYF1GQ4UTXCAE {#83-hyf1gq4utxcae-power-loss-issue}

<!-- Chinese PDF p.42 -->

Le fabricant a fourni HYF1GQ4UTXCAE a échoué aux essais de perte de puissance. La source attribue ceci à des ajustements HWP_EN en amont manquants pour cette famille de périphériques:

<!-- Chinese PDF p.42 -->

```text
commit 72986913fc4ba3e0c1c276aa63e2040ff8290201
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Mon Aug 14 14:52:36 2023 +0800

    mtd: spinand: Enable HWP_EN for skyhigh devices

    HWP_EN must be enabled first before block unlock region is set.

    Change-Id: I6b107d97de48bb2644da865f353d2adace95224e
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.42 -->

### 8.4 Exploration du logiciel ECC pour SPI NAND {#84-exploring-software-ecc-for-spi-nand}

<!-- Chinese PDF p.42 -->

La source distingue la correction de la détection de validité: le logiciel ECC fournit peu de corrections supplémentaires ici mais peut aider à déterminer la validité des données; le système RK lui-même utilise le matériel intégré à l'appareil ECC.

SPI NAND a besoin d'ECC car NAND peut faire l'expérience de bit flips. Hardware ECC est généralement intégré dans l'appareil, ou parfois dans l'hôte (la source donne l'exemple de HiSilicon). RK ne supporte pas SPI NAND sans ECC hardware intégré par défaut parce que la fiabilité serait trop faible.

Si le matériel ECC existe déjà, le logiciel ECC ajoute peu de corrections: une défaillance du matériel-ECC représente normalement une corruption généralisée au-delà de la petite capacité de correction du logiciel. Il peut encore détecter des données invalides à partir de problèmes exceptionnels de transfert-chemin, comme une perte de puissance inattendue, que le matériel ECC peut ne pas déclarer. Un mécanisme de vérification des données semblable à UBIFS est donc utile.

Pour les partitions sans système de fichiers, comme misc, considérez ECC ou un autre mécanisme efficace de protection des données pour protéger les lectures/écritures SPI NAND dans des conditions extrêmes.

<!-- Chinese PDF p.42 -->

### 8.5 Protection pour SPI NAND BBT stockée en flash {#85-protection-for-spi-nand-bbt-stored-in-flash}

<!-- Chinese PDF p.42 -->

Contexte: RK SPI NAND SDK stocke des informations de mauvais bloc flash dans BBT; voir la section des exigences de mauvais bloc-table de cette FAQ. La validation antérieure a principalement utilisé le premier octet OOB et la magie à la fin des données BBT valides.

<!-- Chinese PDF p.43 -->

Les versions par lots — U-Boot:

<!-- Chinese PDF p.43 -->

```text
commit 78cac1dffdc0bd64e47294e41d2432b7760e7186
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Sun Jun 28 20:13:39 2020 +0800

    mtd: nand: Remove bbt option property if scan fail

    Change-Id: Ifb5b500b6ffee551aea5b6aecea629b3d0ea6207
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.43 -->

Noyau :

<!-- Chinese PDF p.43 -->

```text
commit fe246b156492ee509bb1d071c176d324542d3193
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Thu Dec 17 16:05:27 2020 +0800

    drivers: rkflash: Fixed bbt operation calculation error

    Fixes: 008340a82 ("drivers: rkflash: Change to use the api which the oob area available")
    Change-Id: I140aa76a2acb73271ba04b7060030dc06a2353e6
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.43 -->

Optimisation : un SPI NAND instable peut affecter de façon destructrice la BBT même si la logique BBT n'est pas la cause profonde. Ajouter une protection pour ces cas de limites. Cadre BBT:

<!-- Chinese PDF p.43 -->

![8.5 Protection pour SPI NAND BBT stocké en flash: figure originale chinoise, page 43](/docs/rockchip-storage-faq/assets/cn-p043-figure-01.webp)

*8.5 Protection pour SPI NAND BBT stockée en flash: figure originale chinoise, page 43*

<!-- Chinese PDF p.43 -->

Protection supplémentaire:

<!-- Chinese PDF p.44 -->

- Ajouter un hash pour valider les informations BBT.
- Lors de la numérisation complète de format_bbt, revérifiez les blocs suspects identifiés comme étant mauvais.
- Pendant update_bbt, relisez et vérifiez les données BBT écrites; effacez les informations redondantes si la vérification échoue.

Les tests d'injection par défaut en U-Boot/kernel simulent les défaillances de démarrage BBT-scan, les erreurs tout en balayant tous les blocs pendant le formatage BBT, et BBT-write, hasch, read-back et read-back-hash. SPL ne peut pas formater BBT et n'a aucune opération destructrice, de sorte que la source n'injecte pas de défauts là. Après les essais de stress, la BBT est demeurée normale, sans information erronée sur les mauvais blocs selon la source.

Patchs d'optimisation — U-Boot:

<!-- Chinese PDF p.44 -->

```text
commit 55ef8700b677919efa06f3bfe1dcab3a4554a92d
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Sun Sep 24 20:11:20 2023 +0800

    mtd: nand: bbt: Add mechanisms to protect bad block tables

    1.Add hash check
    2.Add anti-shake mechanism to avoid damaging the bad block tables
    3.Add anti-shake mechanism to optimize the reliability of bad block table

    Change-Id: I6ac9554ae0f642d6a89d21a8f79a2a87d607f993
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.44 -->

Noyau :

<!-- Chinese PDF p.44 -->

```text
commit cc1f433fb9ade372b06e9d62651ed8d719aaac94
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Sun Sep 24 20:24:00 2023 +0800

    drivers: rkflash: Add mechanisms to protect bad block tables

    1.Add hash check
    2.Add anti-shake mechanism to avoid damaging the bad block tables
    3.Add anti-shake mechanism to optimize the reliability of bad block table

    Change-Id: I888ceba54e5bbc55283850316e27560c484a9cf5
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.44 -->

### 8.6 Le programmeur SPI NAND prend en charge les maîtres mais pas une exportation pleine image {#86-spi-nand-programmer-supports-masters-but-not-a-full-image-export}

<!-- Chinese PDF p.44 -->

La source recommande de créer des images programmatrices avec RK programmer_image_tool plutôt que d'un périphérique maître. Son titre indique qu'un maître est pris en charge, mais le corps rejette l'exportation d'une image SPI NAND complète car Linux MTD/UBIFS gère les mauvais blocs par partition. Préservez ce titre/conflit corporel pour la vérification.

<!-- Chinese PDF p.45 -->

Exemple : partition A est 8MB et contient un bloc défectueux 128KB; partition B est également 8MB. Programmez une image 7MB A et une image 7MB B. Si une image combinée est 7MB_A + 1MB rembourrage + 7MB_B, sautez un bloc défectueux pendant la programmation place valide A données à l'adresse 0 et B données à 8MB + 128KB. Le logiciel définit toujours B à 8MB et commence à y charger, de sorte que l'image est mal alignée.

Méthode correcte : programmez A séparément à l'adresse 0 et B séparément à 8MB, en écrivant avec le comportement de saut-block de chaque partition de départ. Le logiciel lit chaque image de partition avec la même stratégie de saut-block de départ de sa partition. Programmation et lecture sont alors d'accord.

<!-- Chinese PDF p.45 -->

### 8.7 Les images SPI NAND SDK contiennent des données sans OOB {#87-spi-nand-sdk-images-contain-data-without-oob}

<!-- Chinese PDF p.45 -->

Raison: le contrôleur SPI-flash n'a pas d'ECC intégré et dépend donc de l'ECC côté appareil.

<!-- Chinese PDF p.45 -->

![8.7 Les images SPI NAND SDK contiennent des données sans OOB: figure originale chinoise, page 45](/assets/localized/figures/en/4c460ba5971c7f506519.webp)

*8.7 Les images SPI NAND SDK contiennent des données sans OOB: figure originale chinoise, page 45*

<!-- Chinese PDF p.46 -->

### 8.8 Optimisation du débit SPI rkflash du noyau {#88-optimizing-kernel-rkflash-spi-nand-throughput}

<!-- Chinese PDF p.46 -->

Les gros transferts d'E/S peuvent en effet produire une charge élevée de CPU. Sacrifier une vitesse flash peut améliorer la programmation du CPU.

<!-- Chinese PDF p.46 -->

```text
diff --git a/drivers/rkflash/sfc_nand.c b/drivers/rkflash/sfc_nand.c
index 0bc1c6b43fd7..ca190c115ad3 100644
--- a/drivers/rkflash/sfc_nand.c
+++ b/drivers/rkflash/sfc_nand.c
@@ -274,7 +274,7 @@ static int sfc_nand_wait_busy(u8 *data, int timeout)

        *data = 0;

-       for (i = 0; i < timeout; i++) {
+       for (i = 0; i < timeout; i+= 20) {
                ret = sfc_nand_read_feature(0xC0, &status);

                if (ret != SFC_OK)
@@ -285,7 +285,7 @@ static int sfc_nand_wait_busy(u8 *data, int timeout)
                if (!(status & (1 << 0)))
                        return SFC_OK;

-               sfc_delay(1);
+               usleep_range(20, 30);
        }

        return SFC_NAND_WAIT_TIME_OUT;
```

<!-- Chinese PDF p.46 -->

### 8.9 Amandes MTD SPI NAND et informations sur les mauvais blocs {#89-kernel-mtd-spi-nand-device-and-bad-block-information}

<!-- Chinese PDF p.46 -->

Informations sur les blocs défectueux:

<!-- Chinese PDF p.46 -->

```text
cat /sys/devices/virtual/mtd/mtd5/bad_blocks
```

<!-- Chinese PDF p.46 -->

Autres informations:

<!-- Chinese PDF p.46 -->

```text
# ls /sys/devices/virtual/mtd/mtd4/
bad_blocks         ecc_step_size      numeraseregions    subsystem/
bbt_blocks         ecc_strength       offset             type
bitflip_threshold  erasesize          oobsize            uevent
corrected_bits     flags              power/             writesize
dev                mtdblock4/         size
ecc_failures       name               subpagesize
```

<!-- Chinese PDF p.46 -->

### 8.10 Amandes MTD SPI NAND écrire échec {#810-kernel-mtd-spi-nand-write-failure}

<!-- Chinese PDF p.46 -->

Vérifiez si l'appareil est l'un de ces modèles listés par source :

- S35ML01G3, ANV1GCP0CLG, HYF1GQ4UTXCAE, YX25G1E.
- S35ML02G3, ANV2GCP0CLG, HYF2GQ4UTXCAE, YX25G2E.

Les deux lignes sources ont été jointes pendant l'extraction; les noms de modèles sont inchangés.

<!-- Chinese PDF p.47 -->

Ces appareils ont des problèmes de compatibilité avec la commande 84h. Un patch a été ajouté, et le fabricant a été invité à corriger sa documentation.

<!-- Chinese PDF p.47 -->

```text
commit 328145662f6d6154fbf4329a0d53f9c152673648
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Fri Jul 7 12:06:40 2023 +0800

    mtd: spinand: skyhigh: The vendor requires the devices to be patched

    1.Double OIP=0 after page 13H
    2.The nand flash does not support 84H and 34H command

    Change-Id: Ie805f42a36e1a864115988087bdc43592cc94ded
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.47 -->

### 8.11 Montage automatique de la racine pour MTD SPI NAND et EMMC {#811-automatic-root-mount-for-both-mtd-spi-nand-and-emmc}

<!-- Chinese PDF p.47 -->

Le SDK par défaut ne supporte pas cela. Pour prendre en charge à la fois EMMC et SPI NAND, détecter le type de stockage dans U-Boot et passer le paramètre racine correspondant par bootargs du noyau.

<!-- Chinese PDF p.47 -->

### 8.12 Mises à niveau de partition ENV avec des images SPI NAND IDB de 4K pages {#812-env-partition-upgrades-with-4k-page-spi-nand-idb-images}

<!-- Chinese PDF p.47 -->

Pour les appareils avec des pages 4KB, générer l'image de mise à niveau idblock avec cette commande spéciale:

<!-- Chinese PDF p.47 -->

```text
./tools/programmer_image_tool -i rv1106_download_v1.14.108.bin -b 128 -p 4 -2 -t spinand -o ./
```

<!-- Chinese PDF p.47 -->

Sortie : idblock.img. Le dernier SDK décrit par la source génère cette image par défaut.

<!-- Chinese PDF p.47 -->

### 8.13 SPI NAND démarrage rapide ne construit pas noyau BBT {#813-spi-nand-fast-boot-does-not-build-kernel-bbt}

<!-- Chinese PDF p.47 -->

SPI NAND page-read speed issue/optimization: un chemin SPL à démarrage rapide contourne U-Boot, et la création du noyau bad-block-table est incompatible ou absente. Voir le dispositif transdermique:

<!-- Chinese PDF p.47 -->

```text
commit c7270465b2a699211dfd8ad3c2f882f22247c40c
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Thu Dec 17 16:05:27 2020 +0800

    drivers: rkflash: Fixed bbt operation calculation error

    Fixes: 008340a82 ("drivers: rkflash: Change to use the api which the oob area available")
    Change-Id: I140aa76a2acb73271ba04b7060030dc06a2353e6
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.48 -->

### 8.14 La mise à niveau MTD personnalisée échoue pour une partition contenant des blocs défectueux {#814-custom-mtd-upgrade-fails-for-a-partition-containing-bad-blocks}

<!-- Chinese PDF p.48 -->

Cause : le décalage aléatoire écrit à l'intérieur d'une partition. Par exemple, écrire une image d'environ 2M en utilisant nandwrite en pièces 512K, augmentant le prochain décalage par 512K. La rencontre d'un mauvais bloc peut faire échouer la lecture de U-Boot MTD. Ecrire l'image en une seule opération, ou implémenter votre propre gestion de mauvais blocs.

Pourquoi : écrit pas exécuté comme une opération alignée sur le démarrage de la partition peut ne pas rendre compte des blocs dérobés. Si le bloc 8 est mauvais, écrire 7_8 écrit 7_9. Un autre écrit 9 écrit encore le bloc 9, causant une programmation répétée et une défaillance ECC lorsque ses données sont lues.

<!-- Chinese PDF p.48 -->

### 8.15 Support SPI NAND en lecture continue et adaptation à démarrage rapide {#815-continuous-read-spi-nand-support-and-fast-boot-adaptation}

<!-- Chinese PDF p.48 -->

#### 8.15.1 Présentation {#8151-introduction}

<!-- Chinese PDF p.48 -->

Winbond (orthographe -Winbound) fournit une charge spéciale SPI NAND rapide sur certains appareils. W25N01GV prend en charge le remplacement de blocs défectueux pour faire une zone configurée sans blocs défectueux, lecture continue au-delà des limites de page pendant que les horloges continuent, et 104MHz SDR horloge en lecture continue avec un débit SDR indiqué de 52MB/s.

Le système de démarrage rapide Winbond W25N01XX CONT_READ utilise cette fonctionnalité d'appareil pour accélérer le chargement ROM, accélérer le chargement SPL et charger asynchronement le firmware SPL sélectionné en arrière-plan en utilisant FSPI DMA. Ce sont des capacités et des taux de source, et non des résultats de test ArmSoM.

<!-- Chinese PDF p.48 -->

#### 8.15.2 Configuration {#8152-configuration}

<!-- Chinese PDF p.48 -->

Exemple RV1103B rkbin INI : RV1103BMINIALL_SPI_NAND_W25N01XX_TB.ini.

Configuration U-Boot:

<!-- Chinese PDF p.48 -->

```text
CONFIG_SPI_NAND_WINBOND_CONT_READ
```

<!-- Chinese PDF p.48 -->

## 9. Questions relatives à l'IPS NOR {#9-spi-nor-issues}

<!-- Chinese PDF p.49 -->

### 9.1 Sélection de 1.8V SPI NOR de 256Mbits ou plus {#91-selecting-18v-spi-nor-of-256mbits-or-more}

<!-- Chinese PDF p.49 -->

Dispositifs énumérés par les sources:

- MX25U25645GZ4I-00: 256Moits, 32MB.
- MX25U51245GZ4I00: 512Mbits, 64MB.
- GD25LQ256CW1G: 256 Moits, 32MB.
- W25Q256JWEQ: 256Moits, 32MB.
- XTX XT25W512BSFHGU: 512Mbit, 1,65–3.6V, non validé dans la source.
- Dosilicon DS25M4BA-1AIB1: 256Mb, non validé.
- Dosilicon DS25M4BA-1AIB4: 256Mb, non validé.

Consultez ces fabricants pour les pièces répondant aux exigences du produit. Pour les pièces RK n'a pas validé, soumettre des échantillons pour validation. Utilisez la dernière liste de support flash pour déterminer les appareils pris en charge; la liste ci-dessus n'est pas une qualification ArmSoM.

<!-- Chinese PDF p.49 -->

### 9.2 SPI NOR rkflash versus MTD open-source dans le noyau 4.4 et plus tôt {#92-rkflash-spi-nor-versus-open-source-mtd-in-kernel-44-and-earlier}

<!-- Chinese PDF p.49 -->

Les cadres de noyau open-source plus anciens supportent relativement peu de périphériques et utilisent une architecture MTD plus ancienne, donc RK ne les a pas adaptés. La solution rkflash implémente le support pour plus de périphériques SPI-flash.

<!-- Chinese PDF p.49 -->

### 9.3 Commandes SPI NOR MTD sf et interfaces U-Boot {#93-spi-nor-mtd-sf-commands-and-u-boot-interfaces}

<!-- Chinese PDF p.49 -->

RK SDK U-Boot utilise DM_SPI_FLASH. Les interfaces dans spi_flash.h incluent spi_find_bus_and_cs et spi_flash_probe_bus_cs pour l'initialisation, plus spi_flash_read et les fonctions de lecture/écriture connexes. Pour l'utilisation, voir cmd/sf.c et la commande U-Boot cmd_sf.

Patch exemple RV1106:

<!-- Chinese PDF p.49 -->

```text
diff --git a/arch/arm/dts/rv1106-u-boot.dtsi b/arch/arm/dts/rv1106-u-boot.dtsi
index b0632e9ce9..03bc933125 100644
--- a/arch/arm/dts/rv1106-u-boot.dtsi
+++ b/arch/arm/dts/rv1106-u-boot.dtsi
@@ -167,6 +167,7 @@
                spi-tx-bus-width = <1>;
                spi-rx-bus-width = <4>;
                spi-max-frequency = <80000000>;
+               status = "disabled";
        };

        spi_nor: flash@1 {
diff --git a/configs/rv1106_defconfig b/configs/rv1106_defconfig
index 9b20bcfb65..b1f3933a11 100644
--- a/configs/rv1106_defconfig
+++ b/configs/rv1106_defconfig
@@ -148,3 +148,4 @@ CONFIG_SPL_LZMA=y
 CONFIG_SPL_GZIP=y
 CONFIG_ERRNO_STR=y
 # CONFIG_EFI_LOADER is not set
+CONFIG_CMD_SF=y
```

<!-- Chinese PDF p.50 -->

Commandes :

<!-- Chinese PDF p.50 -->

```text
=> sf probe 2:0 10000000 3
SF: Detected sfc_nor with page size 256 Bytes, erase size 4 KiB, total 16 MiB

=> sf read 0x400000 0x200 0x200
device 0 offset 0x200, size 0x200
SF: 512 bytes @ 0x200 Read: OK
```

<!-- Chinese PDF p.50 -->

### 9.4 L'enregistrement des pièces mtdparts SPI NOR MTD est lent {#94-spi-nor-mtd-mtdparts-registration-is-slow}

<!-- Chinese PDF p.50 -->

Chaque partition MTD est un périphérique MTD. Activer mtdblock enregistre également les périphériques de blocage, augmentant le temps total d'enregistrement. Exemple de source pour add_mtd_device:

- device_register: 0.15ms.
- mtd_nvmem_add: 0.08ms.
- device_create: 0.12ms.
- mtdpstore_notify_add: 0.5ms.

<!-- Chinese PDF p.50 -->

### 9.5 SPI NOR MTD effacer/écrire est lent en U-Boot {#95-spi-nor-mtd-erasewrite-is-slow-in-u-boot}

<!-- Chinese PDF p.50 -->

Si JFFS2 n'est pas utilisé dans U-Boot, supprimer SPI_FLASH_USE_4K_SECTORS et utiliser des effacements alignés 64KB.

<!-- Chinese PDF p.50 -->

### 9.6 Performances SPI NOR monolignes par rapport aux performances SPI NOR à quatre lignes {#96-single-line-versus-four-line-spi-nor-performance}

<!-- Chinese PDF p.50 -->

Environnement d'essai: 80MHz horloge I/O.

<!-- Chinese PDF p.50 -->

|   |   |   |   |
| --- | --- | --- | --- |
| Utilisation d'E/S | io0~3 bidirectionnelle | io0~1 bidirectionnel | io0 reçu, io1 transmis |
| Système de fichiers lu | 35MB/s | 19MB/s | 11MB/s |
| Effacer/écrire le système de fichiers | 150KB/s | 150KB/s | 150KB/s |

<!-- Chinese PDF p.50 -->

-Le flash SPI ne signifie pas littéralement qu'un seul E/S physique est impliqué ; il décrit un transfert unidirectionnel.

<!-- Chinese PDF p.51 -->

### 9.7 Défauts de stress SPI NOR à des taux plus élevés {#97-spi-nor-stress-failures-at-higher-rates}

<!-- Chinese PDF p.51 -->

Exemple de dispositif coté à 104MHz : certaines caractéristiques se limitent à 83MHz, et les essais étaient instables à 80MHz.

Objectif : passer des tests de résistance à 80MHz I/O. Première mesure des signaux clés au niveau du noyau clk, d0, d1 et cs, de préférence simultanément, et contrôle des problèmes de qualité du signal. Si aucun n'apparaît:

- Essai A: réduire le dispositif suspect à 60MHz et exécuter des tests de contrainte de redémarrage automatique à haute/à basse température.
- Test B : choisissez un autre fabricant , également noté 100MHz appareil et exécutez des tests de redémarrage automatique comme un contrôle de la qualité du panneau.

Interprétation :

- A et B échouent : le matériel de la carte limite probablement la vitesse du SPI NOR; étudiez les signaux plus loin.
- Les deux passent, alors que par défaut 80MHz échoue : la source soupçonne une notation surestimée pour l'appareil d'origine.
- A échoue et B passe : réduisez A à 40MHz et continuez. Si 40MHz passe, la source soupçonne une cote fortement surestimée ou une mauvaise compatibilité.

Continuer selon les résultats. Si l'appareil fonctionne de manière acceptable et est sélectionné, évaluer si 60MHz répond aux exigences du produit. Ce sont des hypothèses diagnostiques de la source, pas vérifiées jugements de qualité du fabricant.

<!-- Chinese PDF p.51 -->

### 9,8 SPI NOR AUTO_MERGE {#98-spi-nor-auto_merge}

<!-- Chinese PDF p.51 -->

#### 9.8.1 Introduction {#981-introduction}

<!-- Chinese PDF p.51 -->

La source décrit les situations de marché où deux appareils SPI NOR 16MB coûtent sensiblement moins qu'un appareil 32MB. AUTO_MERGE combine deux appareils SPI NOR en un seul appareil logique plus grand pour simplifier le déploiement, le développement et la maintenance :

- L'arborescence des périphériques définit un périphérique NOR.
- Le cadre scanne un appareil AUTO_MERGE NOR avec deux sous-dispositifs.
- L'espace utilisateur voit un appareil NOR.

La comparaison des prix est un contexte historique source, et non une cotation courante.

<!-- Chinese PDF p.52 -->

#### 9.8.2 Restrictions {#982-restrictions}

<!-- Chinese PDF p.52 -->

Restrictions :

- AUTO_MERGE combine seulement deux dispositifs SPI NOR identiques et nécessite un routage/largage similaire des PCB.
- Un seul SPI NOR est pris en charge, mais la broche CS1N GPIO émet toujours des signaux lors de la détection.
- Les régions de chargement asynchrone de fond FSPI-DMA de la SPL ne doivent pas franchir la limite physique des dispositifs NOR; par exemple, le ramdisk à démarrage rapide utilise le préchargement dans le DTS.
- USB source ouverte peut être reconstruit, mais ne prend en charge que le téléchargement USB. Pour le téléchargement UART, utilisez les fichiers download_xxxcs1.bin et usbplug_xxxcs1.bin, qui sont emballés par l'intégrateur.

<!-- Chinese PDF p.52 -->

#### 9.8.3 Configuration {#983-configuration}

<!-- Chinese PDF p.52 -->

Exemple RV1103B rkbin INI : RKBOOT/RV1103BMINIALL_AUTO_MERGE.ini.

options de construction usbplug/SPL/U-Boot:

<!-- Chinese PDF p.52 -->

```text
CONFIG_SPI_FLASH_AUTO_MERGE=y
CONFIG_SPL_GPIO_SUPPORT=y
```

<!-- Chinese PDF p.52 -->

Options de DTS usbplug/SPL/U-Boot:

<!-- Chinese PDF p.52 -->

```text
diff --git a/arch/arm/dts/rv1103b-u-boot.dtsi b/arch/arm/dts/rv1103b-u-boot.dtsi
index a31355a..88ceb85 100644
--- a/arch/arm/dts/rv1103b-u-boot.dtsi
+++ b/arch/arm/dts/rv1103b-u-boot.dtsi
@@ -67,12 +67,12 @@
 };

 &gpio1 {
-   u-boot,dm-pre-reloc;
+   u-boot,dm-spl;
    status = "okay";
 };

 &gpio2 {
-   u-boot,dm-pre-reloc;
+   u-boot,dm-spl;
    status = "okay";
 };

@@ -92,6 +92,7 @@
 };

 &sfc {
+   sfc-cs-gpios= <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio2 RK_PA6 GPIO_ACTIVE_LOW>;
    u-boot,dm-spl;
    status = "okay";
    };
```

<!-- Chinese PDF p.52 -->

Option de construction du noyau:

<!-- Chinese PDF p.53 -->

```text
CONFIG_MTD_SPI_NOR_AUTO_MERGE=y
```

<!-- Chinese PDF p.53 -->

Référence du SRD en noyau:

<!-- Chinese PDF p.53 -->

```text
&fspi0 {
    sfc-cs-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&fspi_cs0n &fspi_cs1n>;
    status = "okay";

    flash@0 {
        compatible = "jedec,spi-nor";
        reg = <0>;
        spi-max-frequency = <75000000>;
        spi-rx-bus-width = <4>;
        spi-tx-bus-width = <1>;
    };
};

&pinctrl {
    fspi {
        fspi_cs0n: fspi-cs0n {
            rockchip,pins = <1 RK_PA5 RK_FUNC_GPIO &pcfg_pull_up>;
        };
        fspi_cs1n: fspi-cs1n {
            rockchip,pins = <1 RK_PA6 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};
```

<!-- Chinese PDF p.53 -->

#### 9.8.4 Configuration CSN1 {#984-csn1-configuration}

<!-- Chinese PDF p.53 -->

Utilisez la broche GPIO CSN1 recommandée par RK. Obtenez des dessins matériels de l'ingénieur responsable du matériel. exemple de DTS usbplug/SPL/U-Boot: changer RV1103B GPIO1A6 en GPIO1A7:

<!-- Chinese PDF p.53 -->

```text
diff --git a/arch/arm/dts/rv1103b-u-boot.dtsi b/arch/arm/dts/rv1103b-u-boot.dtsi
index d346eae20bf..86265f76304 100644
--- a/arch/arm/dts/rv1103b-u-boot.dtsi
+++ b/arch/arm/dts/rv1103b-u-boot.dtsi
@@ -92,7 +92,7 @@
 };

 &sfc {
-       sfc-cs-gpios= <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
+       sfc-cs-gpios= <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA7 GPIO_ACTIVE_LOW>;
        u-boot,dm-spl;
        status = "okay";

diff --git a/arch/arm/mach-rockchip/rv1103b/rv1103b.c b/arch/arm/mach-rockchip/rv1103b/rv1103b.c
index 7353528afdd..8e30240076e 100644
--- a/arch/arm/mach-rockchip/rv1103b/rv1103b.c
+++ b/arch/arm/mach-rockchip/rv1103b/rv1103b.c
@@ -252,9 +252,9 @@ int arch_cpu_init(void)
        writel(0x00000000, USBPHY_APB_BASE + USBPHY_FSLS_DIFF_RECEIVER);

 #ifdef CONFIG_SPI_FLASH_AUTO_MERGE
-       /* gpio1a5/gpio1a6 cs-gpio */
+       /* gpio1a5/gpio1a7 cs-gpio */
        writel(0x00F00000, GPIO1_IOC_BASE + GPIO1A_IOMUX_SEL_1_0);
-       writel(0x0F000000, GPIO1_IOC_BASE + GPIO1A_IOMUX_SEL_1_1);
+       writel(0xF0000000, GPIO1_IOC_BASE + GPIO1A_IOMUX_SEL_1_1);
 #endif
 #endif
```

<!-- Chinese PDF p.54 -->

Exemple de noyau : changer RV1103B GPIO1A6 en GPIO1A7 :

<!-- Chinese PDF p.54 -->

```text
diff --git a/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts b/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts
index ae3fa579b05f..00bf8008e107 100644
--- a/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts
+++ b/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts
@@ -14,7 +14,7 @@ / {
 };

 &fspi0 {
-       sfc-cs-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
+       sfc-cs-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA7 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&fspi_cs0n &fspi_cs1n>;
        status = "okay";
@@ -34,7 +34,7 @@ fspi_cs0n: fspi-cs0n {
                        rockchip,pins = <1 RK_PA5 RK_FUNC_GPIO &pcfg_pull_up>;
                };
                fspi_cs1n: fspi-cs1n {
-                       rockchip,pins = <1 RK_PA6 RK_FUNC_GPIO &pcfg_pull_up>;
+                       rockchip,pins = <1 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
 };
```

<!-- Chinese PDF p.54 -->

## 10. Questions relatives aux outils {#10-tool-issues}

<!-- Chinese PDF p.54 -->

### 10.1 Création d'une image GPT autonome avec upgrade_tool {#101-creating-a-standalone-gpt-image-with-upgrade_tool}

<!-- Chinese PDF p.54 -->

Utilisez l'outil de mise à jour Linux v1.67 ou une version ultérieure.

<!-- Chinese PDF p.54 -->

```text
./upgrade_tool gpt parameter.txt  gpt.img
```

<!-- Chinese PDF p.55 -->

### 10.2 Chargeur de déballage avec boot_merger {#102-unpacking-loader-with-boot_merger}

<!-- Chinese PDF p.55 -->

```text
./tools/boot_merger unpack -i rk356x_spl_loader_v1.01.102-528M-1115.bin -o .
```

<!-- Chinese PDF p.55 -->

### 10.3 LoaderToDDR dans l'outil de mise à niveau Android {#103-loadertoddr-in-the-android-upgrade-tool}

<!-- Chinese PDF p.55 -->

Le champ Loader de l'outil a deux configurations:

<!-- Chinese PDF p.55 -->

**1.** chargeur : démarre la mise à jour et extrait idb.img de l'image Loader pour programmation.

<!-- Chinese PDF p.55 -->

**2.** loaderToDDR : ne démarre que la mise à niveau.

<!-- Chinese PDF p.55 -->

### 10.4 Introduction à idb_bootconfig {#104-introduction-to-idb_bootconfig}

<!-- Chinese PDF p.55 -->

Le code ROM charge normalement le firmware SPI NOR en utilisant une ligne de données. L'ajout de bootconfig à l'en-tête de la BID peut accélérer le chargement en sélectionnant les transferts à quatre lignes. Le script idb_bootconfig insère cette configuration NOR d'accélération de démarrage dans la BID. Les paramètres varient selon le périphérique SPI NOR. Par conséquent, la source recommande de les ajouter avec idb_bootconfig plutôt que de remplir une image préconstruite avec des données fixes; sinon, chaque périphérique sélectionné nécessite ses propres paramètres de bootconfig.

{% endraw %}
