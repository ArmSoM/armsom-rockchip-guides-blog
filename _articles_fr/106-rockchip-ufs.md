---
title: 'Guide complet de l''UFS Rockchip RK3576 : DTS, LUN, stockage des fournisseurs et débogage'
description: 'Guide complet de Rockchip RK3576 UFS: DTS, LUNs, Fournisseur de stockage et de débogage — RK-KF-YF-C15 V1.5.0, noyau 6.1.'
translation_key: 106-rockchip-ufs
slug: 106-rockchip-ufs
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- UFS
- U-Boot
- LUN
- Stockage des fournisseurs
excerpt: 'Guide complet de Rockchip RK3576 UFS: DTS, LUNs, Fournisseur de stockage et de débogage — RK-KF-YF-C15 V1.5.0, noyau 6.1.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet de l'UFS Rockchip RK3576 : DTS, LUN, stockage des fournisseurs et débogage

Cet article conserve le contenu technique complet de RK-KF-YF-C15 V1.5.0: pages 4 à 15 en chinois et la partie inférieure de la page 4 en anglais à la page 17. La portée de la source est RK3576 , noyau 6.1. Vérifier le routage réel de l'UFS ArmSoM, les fournitures PHY et l'horloge de référence, SDK/BSP, U-Boot et la liste des appareils pris en charge. Il s'agit d'une référence de plate-forme sans validation matérielle ArmSoM. Le code suit la source chinoise dans les quatre langues; le chinois utilise son chiffre original, tandis que le EN/RU/DE utilise l'équivalent PDF anglais. Les journaux de performance sont des exemples de fournisseurs utilisant 512GB UFS 3.1, pas les mesures ArmSoM.

> FIO écrit sur `/dev/block/sda` écrase les données du périphérique ; ne les exécutez pas sur un disque contenant des données à conserver. Les modifications de configuration, de programmation et de détection de puissance de LUN nécessitent également une validation spécifique à la cible. Source `status = <okay>;` est conservé comme un problème de syntaxe DTS. Les valeurs de table HS-GEAR4 n'établissent pas le support de RK3576 G4 : le tableau des ressources ne énumère que les valeurs G1–G3. Les marqueurs de note (2)/(3) ne contiennent aucun texte d'accompagnement dans la source; leur signification n'est pas déduite.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerne Linux Rockchip](https://github.com/rockchip-linux/kernel)

## 1. Ressources pour puces {#1-chip-resources}

RK3576

| Ressources | Versions UFS compatibles | Taux de PHY | Fourniture de PHY | Remarques |
| --- | --- | --- | --- | --- |
| UFS | 2.1, 2.2, 3.0 et 3.1 | HS G1-G3 et PWM G1-G3 | 0,85v et 1,8v |  |

Précautions:

1. Ne pas initialiser UFS lorsque le PHY est hors tension : le système va s'accrocher.

2. Si UFS n'est pas utilisé, réglez son nœud DTS pour « désactivé » afin d'éviter le ralentissement de la démarrage.

## 2. Configuration DTS {#2-dts-configuration}

RK3576

| Ressources | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- |
| UFS | rk3576.dtsi | ufs: ufs@2a2d0000 | -- |

1. `compatible = "rockchip,rk3576-ufs";` Configuration par défaut requise; pilote: `drivers/ufs/host/ufs-rockchip.c`.

2. `assigned-clock-parents = <&cru CLK_REF_MPHY_26M>` Requis : sélectionne par défaut l'horloge de référence 26MHz PPLL. Avec un oscillateur externe indépendant 26MHz, utilisez `assigned-clock-parents = <&clk_gpio_mphy_i>;` et spécifiez en outre l'horloge d'entrée et la fréquence d'entrée en DTS:

```text
clk_gpio_mphy_i: clk_gpio_mphy_i{
            compatible = "fixed-clock";
            #clock-cells = <0>;
            clock-frequency = <26000000>;
            clock-output-names = "clk_gpio_mphy_i";
};
```

3. `status = <okay>;` Requis : permet l'UFS. Définit « désactivé » si le projet n'utilise pas l'UFS, pour éviter d'affecter la vitesse de démarrage.

4. `pinctrl-0 = <&ufs_refclk>;` Requis : configure UFS_REFCLK comme une entrée/sortie fonctionnelle, en sortie de l'horloge de référence sur le périphérique UFS.

5. `reset-gpios = <&gpio4 RK_PD0 GPIO_ACTIVE_HIGH>;`

Requis : configurer UFS_RSTN comme GPIO pour que le pilote contrôle la réinitialisation du périphérique.

6. `vcc-supply = <&vcc_ufs_s0>;` Optionnel: alimentation principale de l'appareil UFS.

7. `vccq-supply = <&vcc1v2_ufs_vccq_s0>;` Optionnel: fourniture de VCCQ UFS.

8. `vccq2-supply = <&vcc1v8_ufs_vccq2_s0>;` Optionnel: UFS VCCQ2 alimentation.

9. `freq-table-hz = <50000000 250000000>, <0 0>, <0 0>, <0 0>;` Optionnel: définit les gammes d'horloges UFS DVFS. Chaque élément de tableau définit les horloges minimales et maximales, dans l'ordre des horloges référencées par le noeud UFS en dtsi. Sans E/S, les horloges tombent au minimum et atteignent le maximum avant la transmission. Pour une horloge qui n'a pas besoin d'ajustement dynamique, fixez à la fois le minimum et le maximum à 0.

## 3. configuration de menuconfig {#3-menuconfig-configuration}

Activer les options suivantes.

```text
CONFIG_SCSI_UFSHCD=y
CONFIG_SCSI_UFS_BSG=y
CONFIG_SCSI_UFS_HWMON=y
CONFIG_SCSI_UFSHCD_PLATFORM=y
CONFIG_SCSI_UFS_ROCKCHIP=y
```

## 4. U-Boot soutien à l'UFS {#4-u-boot-support-for-ufs}

Le SDK source prend en charge UFS par défaut; le compiler directement pour obtenir le support UFS.

### 4.1 Changements au SRD {#41-dts-changes}

Configuration du nœud correspondant au noyau. Activez-le dans rk3576-u-boot.dtsi pour U-Boot.

```text
&ufs {
    u-boot,dm-spl;
    status = "okay";
};
```

### 4.2 configuration de configuration de configuration {#42-config-configuration}

UFS nécessite une prise en charge du protocole SCSI; configurer SCSI en conséquence.

```text
CONFIG_SPL_UFS_SUPPORT=y
CONFIG_CMD_UFS=y
CONFIG_UFS=y
CONFIG_ROCKCHIP_UFS=y
CONFIG_SCSI=y
CONFIG_DM_SCSI=y
```

### 4.3 Détection de puissance UFS MPHY {#43-ufs-mphy-power-detection}

L'accès aux registres UFS MPHY sans puissance accroche le système. usbplug et uboot vérifient la puissance MPHY avant l'initialisation UFS. Cette détection est incompatible avec certains anciens périphériques UFS, de sorte que uboot fournit une option pour le désactiver, comme indiqué dans le patch ci-dessous.

```text
diff --git a/configs/rk3576-usbplug.config b/configs/rk3576-usbplug.config
index 822967e7cf5..26cfa5956fe 100644
--- a/configs/rk3576-usbplug.config
+++ b/configs/rk3576-usbplug.config
@@ -101,3 +101,4 @@ CONFIG_SCSI=y
 CONFIG_CMD_UFS=y
 CONFIG_ROCKCHIP_UFS=y
 CONFIG_CMD_SCSI=y
+CONFIG_ROCKCHIP_UFS_DISABLED_LINKUP_TEST=y
diff --git a/configs/rk3576_defconfig b/configs/rk3576_defconfig
index 3ec1fdefe00..15d0451ddc9 100644
--- a/configs/rk3576_defconfig
+++ b/configs/rk3576_defconfig
@@ -223,3 +223,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_ROCKCHIP_UFS_DISABLED_LINKUP_TEST=y
```

Reconstruisez usbplug et uboot après le changement :

```text
#echo 编译usbplug
./make.sh rk3576-usbplug
#echo 拷⻉usbplug.bin到rkbin替换对应⽂件，下⾯⽂件名只是参考
cp usbplug.bin ../rkbin/bin/rk35/rk3576_usbplug_v1.02.bin
#重新编译uboot和loader
./make.sh rk3576
```

## 5. personnalisation UFS LUN {#5-ufs-lun-customization}

Configurez les LUN avant d'utiliser UFS. Le SDK par défaut configure quatre LUN, comme suit.

| Numéro d'identification | Nom | Taille | Mode FLASH | Soutien à la BOOT | Objectif |
| --- | --- | --- | --- | --- | --- |
| 0 | utilisateur(sda) | Capacité totale − 48MB | XLC | Non | firmware système et données utilisateur |
| 1 | démarrage0 (sdb) | 4MB | SLC | Oui | stockage de chargeur |
| 2 | démarrage1 (sdc) | 4MB | SLC | Oui | Chargeur de sauvegarde |
| 3 | données(sdd) | 8MB | SLC | Non | Utilisation définie par l'utilisateur |

Si la valeur par défaut est inappropriée, changez la configuration de LUN dans la fonction uboot ufs_lu_configuration. Reconstruisez ensuite usbplug comme suit.

```text
#echo 编译usbplug
./make.sh rk3576-usbplug
#echo 拷⻉usbplug.bin到rkbin替换对应⽂件，下⾯⽂件名只是参考
cp usbplug.bin ../rkbin/bin/rk35/rk3576_usbplug_v1.02.bin
#重新编译uboot和loader
./make.sh rk3576
```

## 6. Aide au stockage des fournisseurs {#6-vendor-storage-support}

### 6.1 Bouton {#61-uboot}

Uboot prend en charge le stockage des fournisseurs par défaut sans restrictions.

### 6.2 Amandes {#62-kernel}

Le pilote UFS du noyau ne supporte pas le stockage des fournisseurs, mais certains pilotes ont besoin de lire pendant la phase du noyau. Définissez un nœud "ram-vendor-stockage" et une mémoire réservée dans DTS; uboot passe les données qu'il lit pour que le pilote du noyau puisse consommer.

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi b/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi
index 4e6574156dc0..b4ec015c2638 100644
--- a/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi
@@ -55,6 +55,17 @@ ramoops: ramoops@40110000 {
                        ftrace-size = <0x00000>;
                        record-size = <0x14000>;
                };
+
+               vendor_storage_rm: vendor-storage-rm@00000000 {
+                       compatible = "rockchip,vendor-storage-rm";
+                       reg = <0x0 0x0 0x0 0x0>;
+               };
+       };
+
+       vendor_storage: vendor-storage {
+               compatible = "rockchip,ram-vendor-storage";
+               memory-region = <&vendor_storage_rm>;
+               status = "okay";
        };
 };
```

Pour les lectures/écritures de stockage de fournisseurs de niveau application, voir Android hardware/rockchip/libvendor_storage/vendor_storage_test.c. Kernel écrit nécessite un proxy de couche d'application, qui est lourd. L'interface d'écriture du noyau écrit seulement la mémoire et ne persiste pas les données à UFS.

## 7. Performances de l'interface UFS {#7-ufs-interface-performance}

La source utilise FIO directement sur sda, sans système de fichiers supplémentaire ou cryptage/décryptage en hauteur, avec un appareil 512GB UFS 3.1. Les résultats ci-dessous sont des exemples de fournisseurs, et non des mesures ArmSoM.

### 7.1 Écrire séquentiel {#71-sequential-write}

Commande d'essai & #160;:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=write  -bs=1024k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=seq_100write_1024k
```

Résultat de l'essai à la source:

```text
seq_100write_1024k: (g=0): rw=write, bs=(R) 1024KiB-1024KiB, (W) 1024KiB-1024KiB,
(T) 1024KiB-1024KiB, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
Jobs: 7 (f=1): [W(1),f(3),_(1),f(3)][100.0%][r=0KiB/s,w=966MiB/s][r=0,w=965 IOPS]
[eta 00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2389: Wed Jun 26 16:34:04
2024
  write: IOPS=946, BW=947MiB/s (993MB/s)(8192MiB/8652msec)
    clat (msec): min=3, max=32, avg= 8.25, stdev= 2.53
     lat (msec): min=3, max=32, avg= 8.42, stdev= 2.53
    clat percentiles (usec):
     |  1.00th=[ 7072],  5.00th=[ 7136], 10.00th=[ 7200], 20.00th=[ 7264],
     | 30.00th=[ 7264], 40.00th=[ 7264], 50.00th=[ 7264], 60.00th=[ 7328],
     | 70.00th=[ 7392], 80.00th=[ 9536], 90.00th=[ 9920], 95.00th=[14400],
     | 99.00th=[14912], 99.50th=[25728], 99.90th=[29824], 99.95th=[32384],
     | 99.99th=[32384]
   bw (  KiB/s): min=89495, max=126959, per=0.01%, avg=121531.16, stdev=7781.67
    lat (msec) : 4=0.02%, 10=90.32%, 20=9.12%, 50=0.54%
  cpu          : usr=2.04%, sys=5.14%, ctx=16467, majf=0, minf=0
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=0,8192,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
  WRITE: bw=947MiB/s (993MB/s), 947MiB/s-947MiB/s (993MB/s-993MB/s), io=8192MiB
(8590MB), run=8652-8652msec

Disk stats (read/write):
  sda: ios=0/16382, merge=0/0, ticks=0/126485, in_queue=126485, util=98.29%
```

### 7.2 Lire comme suit: {#72-sequential-read}

Commande d'essai & #160;:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=read  -bs=1024k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=seq_100read_1024k
```

Résultat de l'essai à la source:

```text
seq_100read_1024k: (g=0): rw=read, bs=(R) 1024KiB-1024KiB, (W) 1024KiB-1024KiB,
(T) 1024KiB-1024KiB, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
Jobs: 8 (f=8): [R(8)][100.0%][r=1020MiB/s,w=0KiB/s][r=1020,w=0 IOPS][eta 00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2368: Wed Jun 26 16:31:59
2024
   read: IOPS=1001, BW=1002MiB/s (1050MB/s)(8192MiB/8177msec)
    clat (msec): min=5, max=32, avg= 7.96, stdev= 1.69
     lat (msec): min=5, max=33, avg= 7.96, stdev= 1.69
    clat percentiles (usec):
     |  1.00th=[ 7584],  5.00th=[ 7712], 10.00th=[ 7712], 20.00th=[ 7776],
     | 30.00th=[ 7840], 40.00th=[ 7840], 50.00th=[ 7840], 60.00th=[ 7840],
     | 70.00th=[ 7840], 80.00th=[ 7904], 90.00th=[ 7968], 95.00th=[ 7968],
     | 99.00th=[ 8160], 99.50th=[20096], 99.90th=[33024], 99.95th=[33024],
     | 99.99th=[33024]
   bw (  KiB/s): min=96256, max=132395, per=0.01%, avg=128637.07, stdev=8204.70
    lat (msec) : 10=99.44%, 20=0.06%, 50=0.50%
  cpu          : usr=0.38%, sys=3.85%, ctx=24282, majf=0, minf=2048
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=8192,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
   READ: bw=1002MiB/s (1050MB/s), 1002MiB/s-1002MiB/s (1050MB/s-1050MB/s),
io=8192MiB (8590MB), run=8177-8177msec

Disk stats (read/write):
  sda: ios=16384/0, merge=0/0, ticks=119146/0, in_queue=119145, util=98.96%
```

### 7.3 Écrire au hasard {#73-random-write}

Commande d'essai & #160;:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=randwrite  -bs=4k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=rand_100write_4k
```

Résultat de l'essai à la source:

```text
rand_100write_4k: (g=0): rw=randwrite, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T)
4096B-4096B, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
Jobs: 7 (f=7): [_(1),w(7)][100.0%][r=0KiB/s,w=270MiB/s][r=0,w=69.0k IOPS][eta
00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2402: Wed Jun 26 16:35:55
2024
  write: IOPS=55.2k, BW=215MiB/s (226MB/s)(8192MiB/38022msec)
    clat (usec): min=35, max=18933, avg=137.53, stdev=421.10
     lat (usec): min=36, max=18935, avg=138.68, stdev=421.21
    clat percentiles (usec):
     |  1.00th=[   49],  5.00th=[   56], 10.00th=[   61], 20.00th=[   68],
     | 30.00th=[   75], 40.00th=[   82], 50.00th=[   88], 60.00th=[   96],
     | 70.00th=[  108], 80.00th=[  127], 90.00th=[  183], 95.00th=[  278],
     | 99.00th=[  532], 99.50th=[  796], 99.90th=[ 6688], 99.95th=[ 6944],
     | 99.99th=[11584]
   bw (  KiB/s): min=22220, max=39863, per=0.01%, avg=27702.29, stdev=2097.44
    lat (usec) : 50=1.25%, 100=62.00%, 250=30.71%, 500=4.86%, 750=0.66%
    lat (usec) : 1000=0.07%
    lat (msec) : 2=0.03%, 4=0.01%, 10=0.40%, 20=0.02%
  cpu          : usr=3.73%, sys=13.05%, ctx=3190681, majf=0, minf=0
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=0,2097152,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
  WRITE: bw=215MiB/s (226MB/s), 215MiB/s-215MiB/s (226MB/s-226MB/s), io=8192MiB
(8590MB), run=38022-38022msec

Disk stats (read/write):
  sda: ios=0/2096660, merge=0/13, ticks=0/180540, in_queue=180540, util=99.93%
```

### 7.4 Lire au hasard {#74-random-read}

Commande d'essai & #160;:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=randread  -bs=4k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=rand_100read_4k
```

Résultat de l'essai à la source:

```text
rand_100read_4k: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T)
4096B-4096B, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
[ 1393.016346][  T542] healthd: battery l=50 v=3300 t=2.6 h=2 st=3 c=-1600 fc=100
chg=au
Jobs: 8 (f=8): [r(8)][100.0%][r=223MiB/s,w=0KiB/s][r=56.0k,w=0 IOPS][eta 00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2412: Wed Jun 26 16:37:30
2024
   read: IOPS=57.5k, BW=224MiB/s (235MB/s)(8192MiB/36499msec)
    clat (usec): min=60, max=2949, avg=133.28, stdev=34.67
     lat (usec): min=61, max=2949, avg=133.69, stdev=34.78
    clat percentiles (usec):
     |  1.00th=[   95],  5.00th=[   99], 10.00th=[  103], 20.00th=[  108],
     | 30.00th=[  113], 40.00th=[  118], 50.00th=[  124], 60.00th=[  131],
     | 70.00th=[  141], 80.00th=[  153], 90.00th=[  173], 95.00th=[  197],
     | 99.00th=[  262], 99.50th=[  294], 99.90th=[  374], 99.95th=[  418],
     | 99.99th=[  580]
   bw (  KiB/s): min=27040, max=29907, per=0.01%, avg=28834.42, stdev=390.23
    lat (usec) : 100=5.06%, 250=93.56%, 500=1.36%, 750=0.02%, 1000=0.01%
    lat (msec) : 2=0.01%, 4=0.01%
  cpu          : usr=3.61%, sys=13.20%, ctx=3825319, majf=0, minf=8
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=2097152,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
   READ: bw=224MiB/s (235MB/s), 224MiB/s-224MiB/s (235MB/s-235MB/s), io=8192MiB
(8590MB), run=36499-36499msec

Disk stats (read/write):
  sda: ios=2088272/0, merge=16/0, ticks=222685/0, in_queue=222685, util=99.91%
```

## 8. Informations et opérations sur les appareils UFS {#8-ufs-device-information-and-operations}

Sur les plateformes Linux-kernel, utilisez ufs-utils pour requêter et utiliser les périphériques UFS. Les commandes communes suivent.

1. Santé des appareils de requête.

```text
ufs-utils  desc -t 9 -p /dev/bsg/ufs-bsg0  #Linux平台
ufs-utils  desc -t 9 -p /dev/ufs-bsg0      #Android平台
Device Health Descriptor: [Byte offset 0x0]: bLength = 0x25
Device Health Descriptor: [Byte offset 0x1]: bDescriptorType = 0x9
Device Health Descriptor: [Byte offset 0x2]: bPreEOLInfo = 0x1
Device Health Descriptor: [Byte offset 0x3]: bDeviceLifeTimeEstA = 0x1
Device Health Descriptor: [Byte offset 0x4]: bDeviceLifeTimeEstB = 0x1

bPreEOLInfo：
Pre End of Life Information
00h: Not defined
01h: Normal
02h: Warning. Consumed 80% of reserved blocks.
03h: Critical. Consumed 90% of reserved blocks.
Others: Reserved

bDeviceLifeTimeEstA
bDeviceLifeTimeEstB：
provides an indication of the device life time  based on the amount of performed
program/erase cycles
00h: Information not available
01h: 0% - 10% device life time used
02h: 10% - 20% device life time used
03h: 20% - 30% device life time used
04h: 30% - 40% device life time used
05h: 40% - 50% device life time used
06h: 50% - 60% device life time used
07h: 60% - 70% device life time used
08h: 70% - 80% device life time used
09h: 80% - 90% device life time used
0Ah: 90% - 100% device life time used
0Bh: Exceeded its maximum estimated device life time
Others: Reserved
```

2. Interrogez la version actuelle du protocole, la vitesse et le nombre de voies.

```text
#查询当前双⽅运⾏的协议版本：
ufs-utils  desc -t 9 -p /dev/bsg/ufs-bsg0  #Linux平台
ufs-utils  desc -t 9 -p /dev/ufs-bsg0      #Android平台

#查询链接状态
ufs-utils uic -t 1 -a -p /dev/bsg/ufs-bsg0 #Linux平台
ufs-utils uic -t 1 -a -p /dev/ufs-bsg0     #Android平台

1. 速度(HS Gear接⼝速度请查看附录)：
Gear: 1：Gear1  2:Gear2  3:Gear3  4:Gear4
HSSeries: 1: rate A  2: rate B
[0x1568]PA_TxGear                : local = 0x00000001, peer = 0x00000001
[0x1583]PA_RxGear                : local = 0x00000001, peer = 0x00000001
[0x156a]PA_HSSeries              : local = 0x00000002, peer = 0x00000002

2. Lane数量：
双⽅可以提供的物理层lane数量
[0x1520]PA_AvailTxDataLanes      : local = 0x00000002, peer = 0x00000002
[0x1540]PA_AvailRxDataLanes      : local = 0x00000002, peer = 0x00000002
双⽅实际物理层链接上的lane数量
[0x1561]PA_ConnectedTxDataLanes  : local = 0x00000002, peer = 0x00000002
[0x1581]PA_ConnectedRxDataLanes  : local = 0x00000002, peer = 0x00000002
双⽅实际通信使⽤到的lane数量
[0x1560]PA_ActiveTxDataLanes     : local = 0x00000001, peer = 0x00000001
[0x1580]PA_ActiveRxDataLanes     : local = 0x00000001, peer = 0x00000001

如果双⽅物理层链接上lane数量⼩于双⽅可以提供的物理层lane数量，则说明信号不佳导致有lane训练失
败，或者实际硬件只接了⼀个lane。
如果双⽅实际通信使⽤的lane数量⼩于双⽅实际物理层链接上的lane数量，说明配置信息被修改过，可以是
ufs驱动修改pwr_info或者通过ufs-utils修改。
```

Dans ces requêtes, Gear 1/2/3/4 signifie Gear1/Gear2/Gear3/Gear4, et HSSeries 1/2 signifie le taux A/rate B. PA_AvailTxDataLanes/PA_AvailRxDataLanes sont des voies physiquement disponibles; PA_ConnectedTxDataLanes/PA_ConnectedRxDataLanes sont des voies connectées; PA_ActiveTxDataLanes/PA_ActiveRxDataLanes sont des voies utilisées pour la communication réelle. Moins de voies connectées que les voies disponibles indiquent une formation défaillante à partir de signaux ou de matériel défectueux avec une seule voie filée. Moins de voies actives que les voies connectées indiquent une configuration modifiée, via le pilote UFS pwr_info ou ufs-utils.

## 9. Questions communes {#9-common-issues}

### 9.1 Boot échoue après la mise à jour du firmware: erreur GPT {#91-boot-fails-after-firmware-upgrade-gpt-error}

UFS utilise des blocs 4K, donc GPT doit être généré avec une taille de bloc 4K. Mettre à jour les outils pour les versions suivantes ou plus tard.

```text
RKDevTool_v3.28_for_window

FactoryTool_v1.88

upgrade_tool_v2.30_for_linux
```

### 9.2 Le démarrage échoue après mise à niveau sans sortie série {#92-boot-fails-after-upgrade-without-serial-output}

Erreur "BOOT MODE CONFIG" : utilisez la table schématique de ce nom pour sélectionner le démarrage UFS. Un périphérique UFS non pris en charge est une autre cause possible ; essayez un nouveau périphérique d'un autre modèle.

### 9.3 Statistiques d'erreurs lors des tests de vieillissement du noyau {#93-error-statistics-during-kernel-aging-tests}

```text
bash-5.2# cat /sys/kernel/debug/ufshcd/2a2d0000.ufs/stats
PHY Adapter Layer errors (except LINERESET): 0  #UECPA类型
Data Link Layer errors: 0                       #UECDL类型
Network Layer errors: 0                         #UECN类型
Transport Layer errors: 0                       #UECT类型
Generic DME errors: 0                           #UECDME类型
Auto-hibernate errors: 0                        #UHES和UHXS类型
IS Fatal errors (CEFES, SBFES, HCFES, DFES): 0
DME Link Startup errors: 0                      #DME link startup错误
PM Resume errors: 0                             #唤醒失败
PM Suspend errors : 0                           #待机失败
Logical Unit Resets: 1                          #复位设备次数，开机、休眠唤醒、出错处理
均会增加
Host Resets: 0                                  #复位控制器重新初始化次数，出错会增加
SCSI command aborts: 0                          #SCSI命令通信出错次数
```

### 9.4 Le noyau ne peut pas monter les partitions après le démarrage {#94-kernel-cannot-mount-partitions-after-boot}

```text
[    3.220417]  sda: sda1 sda2 sda3 sda4 sda5 sda6 sda7 sda8 sda9
[    3.221108] sd 0:0:0:0: [sda] Attached SCSI disk
[    3.467971] EXT4-fs (sda7): bad block size 1024
[    3.468341] EXT4-fs (sda7): bad block size 1024
[    3.468528] EXT4-fs (sda7): bad block size 1024
[    3.468733] FAT-fs (sda7): utf8 is not a recommended IO charset for FAT
filesystems, filesystem will be case sensitive!
[    3.468903] ISOFS: unsupported/invalid hardware sector size 4096
[    3.470737] EXT4-fs (sda7): bad block size 1024
[    3.471013] EXT4-fs (sda7): bad block size 1024
[    3.471260] EXT4-fs (sda7): bad block size 1024
[    3.471494] FAT-fs (sda7): utf8 is not a recommended IO charset for FAT
filesystems, filesystem will be case sensitive!
[    3.471659] ISOFS: unsupported/invalid hardware sector size 4096
[    3.472991] List of all partitions:
[    3.473009] 0100            4096 ram0
[    3.473014]  (driver?)
[    3.473035] 0800       124936192 sda
[    3.473039]  driver: sd
[    3.473050]   0801            8192 sda1 17b18c43-1d24-4484-8883-d0c618e42411
[    3.473054]
[    3.473065]   0802            8192 sda2 97c64638-8824-46d3-d83e-582a6a48d4fb
[    3.473070]
[    3.473080]   0803            4096 sda3 e6edc612-f94f-44b7-b9f1-1561474fafbb
[    3.473084]
[    3.473095]   0804           65536 sda4 d04a9010-9d09-4d47-96ba-3fa854d3c5c5
[    3.473099]
[    3.473110]   0805          131072 sda5 f2d9eb7f-2700-4ba8-9422-0e502db7c35c
[    3.473114]
[    3.473124]   0806           32768 sda6 1382357d-a655-48e7-f1da-99e05054ea34
[    3.473129]
[    3.473139]   0807        14680064 sda7 614e0000-0000-4b53-8000-1d28000054a9
[    3.473143]
[    3.473153]   0808          131072 sda8 d5f63744-ff57-4447-c9ee-b98e63e9b69b
[    3.473158]
[    3.473168]   0809       109871084 sda9 ec8c0d6e-d426-462e-bfc0-366c6e064804
[    3.473172]
[    3.473185] 0810            4096 sdb
[    3.473189]  driver: sd
[    3.473201] 0820            4096 sdc
[    3.473205]  driver: sd
[    3.473217] 0830            8192 sdd
```

L'outil image a spécifié une taille incorrecte de bloc système de fichiers. Dans le log ci-dessus, ext4 a été fait avec des blocs 1KB, tandis que UFS nécessite une prise en charge pour les blocs 4KB.

### 9.5 U-Boot ne détecte pas l'UFS {#95-u-boot-fails-to-detect-ufs}

Dans le démarrage à double stockage, comme eMMC+UFS avec UFS non primaire, la détection a échoué, ce qui fait qu'U-Boot désactive UFS dans le DTB. Le noyau n'affiche pas non plus de sortie d'initialisation UFS-controller. Ceci indique généralement un problème matériel UFS : d'abord confirmer que l'appareil est sur le fournisseur AVL et a été fourni en mode maskrom mise à jour; puis vérifier la puissance et les composants environnants par rapport au schéma de référence.

```text
Timedout waiting for UIC response
Host controller enable failed
ufshcd_pltfrm_init() failed -5
FDT: UFS was not detected, disabling UFS.
```

## 10. Annexe {#10-appendix}

### 10.1 Obtention d'utilitaires {#101-obtaining-ufs-utils}

Après avoir obtenu l'accès à Redmine, téléchargez ufs-utils depuis [le lien source](https://redmine.rock-chips.com/documents/108). L'accès et la disponibilité n'ont pas été vérifiés ici.

### 10.2 Renseignements sur les rapports du SH {#102-hs-gear-information}

![Équipement HS: Anglais PDF original](/docs/rockchip-ufs/assets/en-p017-figure-01.webp)

*HS Équipement: Anglais PDF original*

| HS-GEAR | Série A (f_ref 19.2/26/38.4 MHz) | Série B (f_ref 19.2/38.4 MHz) | Série B (f_ref 26 MHz) | Série A (à partir de MIPI-M-PHY, f_ref 19.2/26/38.4 MHz) | Série B (3) (à partir de MIPI-M-PHY, f_ref 19.2/26/38.4 MHz) | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| HS-GEAR1 | 1248 (2) | 1459.2 | 1456.0 | 1248 | 1457.6 | Mbit/s |
| HS-GEAR2 | 2496 | 2918.4 | 2912.0 | 2496 | 2915.2 | Mbit/s |
| HS-GEAR3 | 4992 | 5836.8 | 5824.0 | 4992 | 5830.4 | Mbit/s |
| HS-GEAR4 | 9984 | 11673.6 | 11648.0 | 9984 | 11660.8 | Mbit/s |

{% endraw %}
