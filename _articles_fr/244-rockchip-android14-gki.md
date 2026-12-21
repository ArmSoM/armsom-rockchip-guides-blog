---
title: 'Rockchip Android14 GKI: modules, construit et dépannage'
description: 'Rockchip Android14 GKI: modules, construit et dépannage'
excerpt: 'Rockchip Android14 GKI: modules, construit et dépannage'
translation_key: 244-rockchip-android14-gki
slug: 244-rockchip-android14-gki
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

# Rockchip Android14 GKI: modules, construit et dépannage

Portée de la source: Rockchip Android14 GKI, chinois RK-KF-YF-775 et anglais RK-KF-YF-778, les deux V1.1.1 , 21 pages chacune. La numérotation chinoise et l'ensemble du corps technique chinois sont la principale ligne. Les différences en anglais sont indiquées ci-dessous. Il s'agit de procédures SDK historiques et d'énoncés de certification, pas d'une vérification de politique actuelle ou d'un support ArmSoM vérifié. Les commandes sont des exemples documentaires, non des tests matériels exécutés; sauvegarde des données avant de clignoter ou de modifier les partitions.

## 1.1 Ce que signifie l'ICG {#11-what-gki-means}

GKI (Generic Kernel Image) s'attaque à la fragmentation du noyau à travers un noyau commun avec des pilotes SoC/board déplacés dans des modules chargeables. Une interface de module du noyau stable permet des mises à jour indépendantes des modules et du noyau. Les interfaces peuvent être étendues en amont. Les fournisseurs doivent utiliser les interfaces définies; de nouvelles interfaces de base doivent être soumises à Google, un processus potentiellement long qui nécessite une planification préalable. La source décrit GKI obligatoire comme une difficulté pour Android14 GMS/EDLA certification.

![Architecture GKI](/docs/rockchip-android14-gki/images/architecture-en.webp)

Architecture de l'ICG - Figure source originale; PDF page 5 (EN).

## 1.2 Produits nécessitant une ICG {#12-products-requiring-gki}

La source nécessite GKI pour les produits à la recherche de la certification GMS et EDLA avec Android14, Android13 ou Android12 sur RK3588/RK3588S. Les produits qui ne sont pas soumis à ces certifications ne sont pas obligés d'utiliser GKI.

## 1.3 IGC par rapport aux autres IGC {#13-gki-versus-non-gki}

| Article | GKI | Autres qu'en faveur des personnes handicapées |
| --- | --- | --- |
| boot.img | Google le publie périodiquement ; son code ne peut pas être modifié localement. | Construit à partir de sources RK; librement modifiable. |
| Modules de conduite | KO chargement; les interfaces appelées doivent être exportées par Google boot.img. | Intégré dans le démarrage; les sources RK permettent la modification/de nouvelles interfaces. |
| Sources de noyau | Les sources RK compilent le pilote KO uniquement. | Les sources RK construisent le noyau complet et les pilotes, avec des modules .o intégrés. |

U-Boot doit prendre en charge l'en-tête V4 (source orthographe head4). GKI ajoute des partitions vendor_boot, init_boot et des partitions de ressources et permet A/B. La table de code du noyau en anglais répète sa table de module durman; la comparaison du code du noyau en chinois est conservée ci-dessus.

## 2 État d'adaptation {#2-adaptation-status}

Le noyau source est 6.1; chaque puce est indiquée adaptée. C'est un énoncé SDK au niveau des puces, pas une qualification de conseil.

| Puce | État |
| --- | --- |
| RK3562 | Adapté |
| RK3568 | Adapté |
| RK3566 | Adapté |
| RK3588 | Adapté |
| RK3588S | Adapté |
| RK3326 | Adapté |
| PX30 | Adapté |
| RK3399 | Adapté |
| RK3576 | Adapté |

## 3 Téléchargement et construction du noyau en amont {#3-upstream-kernel-download-and-build}

Google publie boot.img à intervalles relativement longs. Téléchargez son noyau en amont pour construire un boot.img pour la validation/débogage. L'accès aux serveurs Google est nécessaire; l'image résultante est out/boot.img.

```sh
repo init -u https://android.googlesource.com/kernel/manifest -b common-android14-6.1
tools/bazel run //common:kernel_aarch64_dist -- --dist_dir=out
```

## 4 répertoires SDK {#4-sdk-directories}

| Objectif | Chemin |
| --- | --- |
| Fichiers KO du noyau | Mkcombinedroot/vendor_ramdisk/lib/modules/ |
| Google boot.img | mkcombinedroot/prebuilts/boot-6.1.img |
| Protection de l'AOSP KO | amande/préconçue/6.1/arm64/ |
| Kernel-6.1 KO commande de démarrage | mkcombinedroot/res/vendor_ramdisk_modules.load |
| Android init KO commande | mkcombinedroot/res/vendor_modules.load |

## 5 Construire l'environnement {#5-build-environment}

Utilisez Ubuntu20.04 ou plus récent et pahole1.25 selon chinois §5 et anglais §9. L'anglais §5 dit plutôt pahole1.25 ou plus récent ; cette différence n'est pas résolue silencieusement. L'anglais §9 répète ces exigences et change les numéros de chapitre suivants par un.

## 6.1 Activer l'ICG {#61-enable-gki}

Définissez BOARD_BUILD_GKI dans le répertoire de produits de périphériques Android; RK3562_UGO l'autorise déjà. Pour la compilation autonome U-Boot active A/B dans sa configuration ; une compilation complète build.sh ajoute automatiquement la macro A/B. Le patch source mélange rk3568/rk3588 noms de fichiers, comprend une commande Android13 et sorts faux comme fasle; ces sources sont conservées littéralement, pas des instructions pour sélectionner une cible non liée.

```diff
~/a2_Android14_sdk/device/rockchip/rk3562$ git diff
diff --git a/rk3562_u/BoardConfig.mk b/rk3562_u/BoardConfig.mk
old mode 100644
new mode 100755
index 50da541..06da5f3
--- a/rk3562_u/BoardConfig.mk
+++ b/rk3562_u/BoardConfig.mk
@@ -15,10 +15,21 @@
#
include device/rockchip/rk3562/BoardConfig.mk
BUILD_WITH_GO_OPT := false
-BOARD_BUILD_GKI := fasle
+BOARD_BUILD_GKI := true
```

```diff
~/a2_Android13_sdk/u-boot$ git diff
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index fbd9820acc..e23e438792 100644
--- a/configs/rk3588_defconfig
+++ b/configs/rk3588_defconfig
@@ -207,6 +207,7 @@ CONFIG_RSA_N_SIZE=0x200
CONFIG_RSA_E_SIZE=0x10
CONFIG_RSA_C_SIZE=0x20
CONFIG_SHA512=y
CONFIG_LZ4=y
CONFIG_LZMA=y
CONFIG_SPL_GZIP=y
@@ -220,3 +221,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V2=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_ANDROID_AB=y
```

## 6.2 Construire des images {#62-build-images}

La compilation complète est la même que celle des non-GKI. La compilation locale du noyau produit des modules resource.img et KO emballés dans vendor_boot.img; le noyau réel est Google , mkcombinedroot/prebuilts/boot-6.1.img. Flashez le résultat update.img. Pendant le débogage, vendor_boot.img peut être construit indépendamment.

```sh
source build/envsetup.sh
lunch rk3562_ugo-userdebug
./build.sh -ACUKup
# output: rockdev/Image-rk3562_ugo/update.img
make installclean;make vendorbootimage -j12
# output: out/target/product/rk3562_ugo/vendor_boot.img
```

## 6.3 Clic {#63-flashing}

Clignotez rockdev/Image-rk3562_ugo/update.img avec l'outil de développement Rockchip, ou flashez des images séparées. Pour des images séparées, cliquez avec le bouton droit sur la zone vide → importer la configuration → importer TXT → parameter.txt. Sélectionnez chaque image correspondante; A et B utilisent la même image. La prose nomme rockdev/Image-rk3588_t/ mais ses noms d'arborescence rk3562_ugo; sélectionnez votre produit réel, pas un exemple mixte.

![Clignotement d'image complète](/docs/rockchip-android14-gki/images/flash-complete-en.webp)

Image complète clignotant - Figure source originale; PDF page 9 (EN).

![Configuration de partition d'importation](/docs/rockchip-android14-gki/images/flash-import-en.webp)

Configuration de partition d'importation - Figure source originale; PDF page 10 (EN).

![Clignotes d'image séparées](/docs/rockchip-android14-gki/images/flash-parts-en.webp)

Image séparée clignotant - Figure source originale; PDF page 10 (EN).

```text
rockdev/Image-rk3562_ugo
├── baseparameter.img
├── boot.img
├── dtbo.img
├── init_boot.img
├── MiniLoaderAll.bin
├── misc.img
├── parameter.txt
├── resource.img
├── super.img
├── uboot.img
├── update.img
├── vbmeta.img
└── vendor_boot.img
```

## 7.1 Ajout et construction de modules pilotes {#71-adding-and-building-driver-modules}

1. Placez le nouveau pilote dans le répertoire approprié du noyau-6.1. Pour l'écran tactile gt1x, utilisez les pilotes/entrée/écran tactile/ et ajoutez normalement son Makefile et Kconfig. 2. Créer arch/arm64/configs/xxx_gki.config et ajouter CONFIG_TOUCHSCREEN_GT1X=m; m construit un KO. 3. Ajouter son nom de fichier à la liste appropriée de .load.

| .charger le fichier | Partition | Fichier de marque | Phase de chargement |
| --- | --- | --- | --- |
| Chargez vendor_ramdisk_modules. | vendor_boot | vendor_ramdisk_gki.mk | d'une puissance n'excédant pas 5 kW |
| Chargez vendor_modules. | fournisseur | vendor_gki.mk | Démarrage Android |
| Chargez recovery_modules. | recouvrement | recovery_gki.mk | Récupération |

Pour les pilotes sans exigences de chargement précoce, tels que les écrans tactiles / capteurs, préfèrent Android-étape de chargement. Entrez mkcombinedroot et ajoutez xxx_tp.ko à res/vendor_modules.load comme ci-dessous, puis créez et flashez super.img. Ces fichiers KO sont placés dans vendor_dlkm/lib/modules/; pendant le débogage, poussez le KO compilé là et redémarrez pour le charger automatiquement. Ne modifiez jamais l'ordre existant de mkcombinedroot/res/vendor_ramdisk_modules.load: cela peut empêcher le démarrage. Évitez d'y ajouter inutilement des modules; plus de modules de ramdisk ralentissent le démarrage. vendor_modules.load a moins d'impact.

```sh
cd mkcombinedroot
```

```diff
diff --git a/res/vendor_modules.load b/res/vendor_modules.load
index e69de29..a53449f 100644
--- a/res/vendor_modules.load
+++ b/res/vendor_modules.load
@@ -0,0 +1,4 @@
pcie-dw-rockchip.ko
cfg80211.ko
+xxx_tp.ko
```

4. Préférez ./build.sh -K pour les modifications du noyau : il copie automatiquement KO vers mkcombinedroot/vendor_ramdisk/lib/modules, à partir de laquelle une compilation complète packs vendor_boot.img ou super.img. Une compilation autonome dans le noyau ne les copie pas ; entrez mkcombinedroot et exécutez vous-même ./copy_modules.sh. 5. Depuis la racine du projet, emballez vendor_boot.img en utilisant la commande suivante et clignotez sa sortie. La division fournisseur KO nécessite plutôt une construction/un flash super.img complet. 6. - C'est pour vérifier. Le fournisseur KO peut être poussé et monté manuellement pour les essais après le démarrage. Si DTS change, clignotez également kernel-6.1/resource.img. La source chinoise répète l'étape numéro5 pour vérification; elle est en anglais6.

```sh
make installclean;make vendorbootimage -j12
# output: out/target/product/rk3562_ugo/vendor_boot.img
```

| Mode démarrage | Stockage | Affichage | Clavier | Batterie | PMIC | TP | Capteurs | NFC/Wi-Fi/BT | Appareil photo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Récupération | Y | Y | Y | Y | Y | N | N | N | N |
| Chargeur | Y | Y | Y | Y | Y | N | N | N | N |
| Android | Y | Y | Y | Y | Y | Y | Y | Y | Y |

Matrice de l'étape de chargement de l'AOSP : Y signifie chargé; N signifie non chargé.

## 8.1 Registres U-Boot {#81-u-boot-logs}

| Contenu | En-tête version |
| --- | --- |
| vendor_ramdisk (disque-v) | V3+ |
| bootconfig | V4+ |

```text
## Booting Android Image at 0x003ff000 ...
Kernel: 0x00400000 - 0x03088ffc (45604 KiB)
v-ramdisk: 0x0a200000 - 0x0a6944c8 (4690 KiB)
ramdisk: 0x0a6944c8 - 0x0a7e54df (1349 KiB)
bootconfig: 0x0a7e54df - 0x0a7e559c (1 KiB)
bootparams: 0x0a7e559c - 0x0a7e759c
```

## 8.2 Les journaux Android et bootconfig {#82-android-logs-and-bootconfig}

La source appelle son exemple GKI version 5.10.117-android13-9-00037-gbc08447eb7bd, mais le journal dit android12; les deux sont des échantillons historiques, pas la version de construction Android14/6.1. En-tête V4 ne doit pas transporter androidboot.xxx dans la ligne de commande du noyau; ceux-ci appartiennent à bootconfig, inspecté avec cat /proc/bootconfig.

```text
[ 0.000000][ T0] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[ 0.000000][ T0] Linux version 5.10.117-android12-9-00037-gbc08447eb7bd
(build-user@build-host) (Android (7284624, based on r416183b) clang version
12.0.5 (https://android.googlesource.com/toolchain/llvm-project
c935d99d7cf2016289302412d708641d52d2f7ee), LLD 12.0.5
(/buildbot/src/android/llvm-toolchain/out/llvm-project/lld c935d99d7cf2016289302412d708641d52d2f7ee)) #1 SMP PREEMPT
Thu Aug 25 15:24:20 UTC 2022
```

```text
[ 0.000000][ T0] Kernel command line: stack_depot_disable=on
kasan.stacktrace=off kvm-arm.mode=protected cgroup_disable=pressure
cgroup.memory=nokmem storagemedia=emmc console=ttyFIQ0 firmware_class.path=/vendor/etc/firmware
init=/init rootwait ro loop.max_part=7 bootconfig buildvariant=userdebug earlycon=uart8250,mmio32,0xfeb50000 irqchip.gicv3_pseudo_nmi=0
```

## 8.3 Chargement réussi KO {#83-successful-ko-loading}

```text
[ 1.034730][ T1] Run /init as init process
[ 1.036190][ T1] init: init first stage started!
[ 1.040534][ T1] init: Loading module /lib/modules/io-domain.ko with args
''
[ 1.042038][ T1] init: Loaded kernel module /lib/modules/io-domain.ko
```

## 8.4 Erreurs de chargement KO {#84-ko-loading-errors}

```text
[ 0.805736][ T1] cryptodev: Unknown symbol crypto_ahash_final (err -2)
[ 0.806383][ T1] cryptodev: Unknown symbol sg_nents (err -2)
[ 0.806972][ T1] cryptodev: Unknown symbol crypto_alloc_akcipher (err -2)
[ 0.819768][ T1] Kernel panic - not syncing: Attempted to kill init!
exitcode=0x00007f00
```

Les erreurs de symboles inconnus montrent que boot.img n'exporte pas crypto_ahash_final, sg_nents et crypto_alloc_akcipher. Utilisez une autre interface exportée (cerneau de recherche-6.1/android), ou si l'interface est essentielle soumettre une extension comme dans §10. Anglais §8.4 seulement dit que cela ne se produit normalement pas et se réfère à l'explication de -Noun – ABI, une section absente de ce PDF. La résolution chinoise et le cas d'erreur de format Exec suivant sont conservés ici; l'anglais omet ce dernier.

```text
[ 1.825070][ T1] init: Failed to insmod '/lib/modules/gc05a2.ko' with args
'': Exec format error
[ 1.825094][ T1] init: LoadWithAliases was unable to load gc05a2
[ 1.826118][ T1] init: Failed to load kernel modules
[ 1.827032][ T1] init: InitFatalReboot: signal 6
[ 1.836535][ T1] init: #00 pc 000000000031fe7c /init
(unwindstack::AndroidLocalUnwinder::InternalUnwind(std::__1::optional<int>,
unwindstack::AndroidUnwinderData&)+92) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836603][ T1] init: #01 pc 000000000031444c /init
(android::init::InitFatalReboot(int)+204) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836638][ T1] init: #02 pc 0000000000314b00 /init
(android::init::InstallRebootSignalHandlers()::$_0::__invoke(int)+32) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836658][ T1] init: #03 pc 0000000000000860 [vdso]
[ 1.836685][ T1] init: #04 pc 00000000004ddfb0 /init (abort+176)
(BuildId: aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836719][ T1] init: #05 pc 0000000000319dac /init
(android::init::InitAborter(char const*)+44) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836760][ T1] init: #06 pc 000000000049eed0 /init
(android::base::SetAborter(std::__1::function<void (char
const*)>&&)::$_0::__invoke(char const*)+80) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836793][ T1] init: #07 pc 000000000049e664 /init
(android::base::LogMessage::~LogMessage()+356) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836824][ T1] init: #08 pc 000000000030adc8 /init
(android::init::FirstStageMain(int, char**)+8696) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836870][ T1] init: #09 pc 00000000004dbd9c /init
(__real_libc_init(void*, void (*)(), int (*)(int, char**, char**),
structors_array_t const*, bionic_tcb*)+716) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836887][ T1] init: Reboot ending, jumping to kernel
```

Erreur de format Exec charger gc05a2.ko indique une erreur de construction-environnement, généralement la mauvaise version de pahole. Vérifiez le phole --version pour v1.25. La source propose de télécharger/construire le trou comme ci-dessous; si des nains sont installés, leur suppression affecte l'environnement hôte. Le clone -=latest-= n'est pas épinglé, alors vérifiez la version résultante par rapport à l'exigence énoncée1.25. Si le bâtiment échoue, la source chinoise fournit https://pan.baidu.com/s/1JP1F0EjzSn25ZVUsbO89Zg (code zy6z), pour remplacer /usr/local/bin/pahole. Il s'agit d'un téléchargement historique non vérifié, pas d'une recommandation binaire testée.

```sh
pahole --version
git clone https://git.kernel.org/pub/scm/devel/pahole/pahole.git
sudo apt-get install cmake
sudo apt-get install libdw-dev
sudo apt-get --purge remove dwarves
# Run the following in the cloned pahole directory
mkdir build
cd build/
cmake -D__LIB=lib -DBUILD_SHARED_LIBS=OFF ..
sudo make install
pahole --version
```

## 8.5 erreur d'analyse de bootcmdline {#85-bootcmdline-parsing-error}

```text
Failed to parse bootconfig: Value is redefined at 416.
```

L'appareil ne peut pas démarrer ou entrer dans la récupération parce que les champs cmdline sont dupliqués. Tenez Ctrl+P sur la console série pendant U-Boot pour imprimer toutes les informations cmdline. Localiser le champ duplicata, rechercher ses définitions dans l'appareil et le noyau DTS, et supprimer la définition duplicata.

## 8.6 Mali KO échec {#86-mali-ko-failure}

Un GPU KO mal assorti peut laisser l'affichage à -Rockchip kernel et planter surfaceflinger dans logcat. Préserver l'échantillon diagnostique ci-dessous; sa ligne lr/sp est déjà tronquée/corrupturée dans les deux PDF sources et n'est pas reconstruite. Recompilez le GPU KO et copiez-le dans le répertoire correspondant de fournisseurs/rockchip/common/gpu. Ajouter la configuration GPU spécifique à la puce à PRODUCT_KERNEL_CONFIG dans le répertoire produit de l'appareil.

```text
04-27 22:45:27.653 366 366 F DEBUG : *** *** *** *** *** *** *** *** ***
*** *** *** *** *** *** ***
04-27 22:45:27.653 366 366 F DEBUG : Build fingerprint:
'rockchip/rk3562_t/rk3562_t:13/TQ2A.230305.008.F1/eng.wlq.20230427.101925:userdebug/release-keys'
04-27 22:45:27.653 366 366 F DEBUG : Revision: '0'
04-27 22:45:27.653 366 366 F DEBUG : ABI: 'arm64'
04-27 22:45:27.653 366 366 F DEBUG : Timestamp: 2023-04-27
22:45:27.509738048+0000
04-27 22:45:27.653 366 366 F DEBUG : Process uptime: 2s
04-27 22:45:27.653 366 366 F DEBUG : Cmdline: /system/bin/surfaceflinger
04-27 22:45:27.653 366 366 F DEBUG : pid: 335, tid: 360, name:
surfaceflinger >>> /system/bin/surfaceflinger <<<
04-27 22:45:27.653 366 366 F DEBUG : uid: 1000
04-27 22:45:27.653 366 366 F DEBUG : tagged_addr_ctrl: 0000000000000001
(PR_TAGGED_ADDR_ENABLE)
04-27 22:45:27.653 366 366 F DEBUG : signal 6 (SIGABRT), code -1
(SI_QUEUE), fault addr --------
04-27 22:45:27.653 366 366 F DEBUG : Abort message: 'no suitable EGLConfig
found, giving up'
04-27 22:45:27.653 366 366 F DEBUG : x0 0000000000000000 x1
0000000000000168 x2 0000000000000006 x3 000000710899d340
04-27 22:45:27.654 366 366 F DEBUG : x4 7568661f2b636d74 x5
7568661f2b636d74 x6 7568661f2b636d74 x7 7f7f7f7f7f7f7f7f
04-27 22:45:27.654 366 366 F DEBUG : x8 00000000000000f0 x9
000000739bcbda00 x10 0000000000000001 x11 000000739bcff6a0
04-27 22:45:27.654 366 366 F DEBUG : x12 000000710899d310 x13
0000000000000027 x14 000000710899d4e0 x15 00000000197b1a4f
04-27 22:45:27.654 366 366 F DEBUG : x16 000000739bd6dd58 x17
000000739bd48770 x18 0000007108812000 x19 00000000000000ac
04-27 22:45:27.654 366 366 F DEBUG : x20 00000000000000b2 x21
000000000000014f x22 0000000000000168 x23 00000000ffffffff
04-27 22:45:27.654 366 366 F DEBUG : x24 b4000071bbca60b0 x25
000000710899dcb0 x26 000000710899dff8 x27 00000000000fe000
04-27 22:45:27.654 366 366 F DEBUG : x28 000000710899daf0 x29
000000710899d3c0
04-27 22:45:27.654 366 366 F DEBUG : lr 000000739bcef3f4 sp
00000071089ndroid.runtime/lib64/bionic/libc.so (__pthread_start(void*)+208)
(BuildId: e2429c64ab29f2d0ffc5a8f42c0c1b80)
04-27 22:45:27.655 366 366 F DEBUG : #09 pc 0000000000054c50
/apex/com.android.runtime/lib64/bionic/libc.so (__start_thread+64) (BuildId:
e2429c64ab29f2d0ffc5a8f42c0c1b80)
```

| Puce | PRODUCT_KERNEL_CONFIG |
| --- | --- |
| RK3588 | gki_defconfig rockchip_gki.config |
| RK356X/RK3562 | gki_defconfig rockchip_gki.config rk356x.config |
| RK3326/RK3326-S; PX30/PX30-S | gki_defconfig rockchip_gki.config rk3326.config |
| RK3399 | rk3399.config rockchip_gki.config gki_defconfig.config |

Pour RK3399, modifier rk3399.config comme suit, exécutez ./build.sh -CK, puis copiez le Mali KO résultant au fournisseur comme ci-dessus.

```diff
wlq@sys2_206:~/a0_Android13_gki/mkcombinedroot$ git diff configs/
diff --git a/configs/rk3399.config b/configs/rk3399.config
old mode 100644
new mode 100755
index 0d66674..a003ba5
--- a/configs/rk3399.config
+++ b/configs/rk3399.config
@@ -1,4 +1,11 @@
-CONFIG_MALI_MIDGARD=y
+CONFIG_MALI_MIDGARD=m
+CONFIG_MALI_PLATFORM_THIRDPARTY_NAME="rk"
+CONFIG_MALI_PLATFORM_THIRDPARTY=y
+CONFIG_MALI_DEBUG=y
+CONFIG_MALI_DEVFREQ=y
+CONFIG_MALI_DT=y
+CONFIG_MALI_EXPERT=y
+CONFIG_MALI_SHARED_INTERRUPTS=y
```

## 8.7 Défaillance de la construction du noyau {#87-kernel-build-failure}

```text
BTF .btf.vmlinux.bin.o
Segmentation fault (core dumped)
LD .tmp_vmlinux.kallsyms1
KSYMS .tmp_vmlinux.kallsyms1.S
AS .tmp_vmlinux.kallsyms1.S
LD .tmp_vmlinux.kallsyms2
KSYMS .tmp_vmlinux.kallsyms2.S
AS .tmp_vmlinux.kallsyms2.S
LD vmlinux
BTFIDS vmlinux
FAILED: load BTF from vmlinux: Unknown error -22Makefile:1293: recipe for target
'vmlinux' failed
make[1]: *** [vmlinux] Error 255
arch/arm64/Makefile:214: recipe for target 'rk3588-evb1-lp4-v10.img' failed
make: *** [rk3588-evb1-lp4-v10.img] Error 2
failed to build some targets (21 seconds)
```

Pour la faille / erreur de segmentation BTF -22 ci-dessus, la source répète la procédure d'installation du pahole en §8.4: clone, installer cmake/libdw-dev, supprimer les nains existants, créer build/, configurer la compilation statique avec -DBUILD_SHARED_LIBS=OFF, faire faire installer, puis vérifier la version. Chine répète le téléchargement/code préconstruit de §8.4 si le bâtiment échoue; l'anglais omet ce retour en arrière et répète plutôt Ubuntu20.04+/pahole1.25 dans son §9.

## 9.1 Plus de journaux de chargement de modules {#91-more-module-loading-logs}

Relax init limite de taux de loging pour révéler des erreurs KO autrement cachées. La source implémente cela en ajoutant printk.devkmsg=on dans device/rockchip/common/BoardConfig.mk.

```diff
xxx@sys2_206:~/a0_Android13_gki/device/rockchip/common$ vim BoardConfig.mk
xxx@sys2_206:~/a0_Android13_gki/device/rockchip/common$ git diff
diff --git a/BoardConfig.mk b/BoardConfig.mk
index 0d1c886..1761ed0 100755
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -392,3 +392,5 @@ ifeq ($(strip $(BOARD_BASEPARAMETER_SUPPORT)), true)
endif
BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M
endif
+
+BOARD_KERNEL_CMDLINE += printk.devkmsg=on
```

## 9.2 Emballage d'un débogueur boot.img {#92-pack-a-debug-bootimg}

Construisez le noyau normalement pour produire arch/arm64/boot/Image, puis emballez-le avec l'en-tête4:

```sh
mkbootimg --kernel arch/arm64/boot/Image --header_version 4 --output ../mkcombinedroot/prebuilts/boot-6.1.img
```

## 9.3 Interfaces du noyau publiées {#93-published-kernel-interfaces}

Les définitions standard d'interface sont dans le répertoire en amont commun/android:

```text
:~/a5_google_kenrel/common$ tree a
android/ arch/
wlq@sys2_206:~/a5_google_kenrel/common$ tree android/
android/
├── abi_gki_aarch64
├── abi_gki_aarch64_core
├── abi_gki_aarch64_db845c
├── abi_gki_aarch64_exynos
├── abi_gki_aarch64_fips140
├── abi_gki_aarch64_galaxy
├── abi_gki_aarch64_generic
├── abi_gki_aarch64_hikey960
├── abi_gki_aarch64_rockchip
├── abi_gki_aarch64_type_visibility
├── abi_gki_aarch64_virtual_device
├── abi_gki_aarch64.xml
├── abi_gki_modules_exports
├── abi_gki_modules_protected
├── gki_aarch64_fips140_modules
├── gki_aarch64_modules
└── gki_system_dlkm_modules
```

## 10 Soumettre les interfaces en amont {#10-submit-interfaces-upstream}

Générer un patch pour la nouvelle interface, le soumettre par l'intermédiaire de Rockchip Redmine pour examen, puis Rockchip le soumet à Google collectivement. Exemple d'ajouts requis par r8168.ko :

```diff
diff --git a/android/abi_gki_aarch64_rockchip b/android/abi_gki_aarch64_rockchip
index 85bd8bc134cf..3344cf064e06 100644
--- a/android/abi_gki_aarch64_rockchip
+++ b/android/abi_gki_aarch64_rockchip
@@ -2144,6 +2144,15 @@
mmc_pwrseq_register
mmc_pwrseq_unregister
+# required by r8168.ko
+ pci_set_mwi
+ pci_clear_mwi
+ proc_get_parent_data
+ skb_checksum_help
+ __skb_gso_segment
+ remove_proc_subtree
+ pci_choose_state
+
# required by reboot-mode.ko
devres_release
kernel_kobj
```

## 11 Mettre à jour le démarrage et les modules protégés de l'AOSP {#11-update-aosp-boot-and-protected-modules}

L'AOSP libère périodiquement boot.img et KO protégé. Ouvrez https://source.android.com/docs/core/architecture/kernel/gki-android14-6_1-release-builds, sélectionnez la version prévue pour Android14-6.1 et téléchargez boot-6.1.img; copiez-la à mkcombinedroot/prebuilts/boot-6.1.img. À partir d'Android14, téléchargez les modules protégés avec lui: ils doivent correspondre à boot.img pour charger correctement. Suivez le lien du noyau pour system_dlkm_staging_archive.tar.gz; extraire et copier KO de aplaton/lib/modules/ dans le noyau/préconstruits/6.1/arm64/. Ne pas mettre à jour le noyau/préconstruits/6.1.arm64/modules.load : le remplacer peut empêcher le chargement des modules. Vérifiez-le après extraction/copie parce qu'il peut être écrasé.

![Téléchargement de la version de démarrage de l'AOSP](/docs/rockchip-android14-gki/images/aosp-boot-en.webp)

Téléchargement de la version de démarrage de l'AOSP - Figure source originale; page PDF 19 (EN).

![Correspondance des modules protégés](/docs/rockchip-android14-gki/images/aosp-modules-en.webp)

Correspondance des modules protégés - Figure source originale; page PDF 19 (EN).

## 12.1 Standalone vendor_boot: compiler KO {#121-standalone-vendor_boot-compile-ko}

Le flux en cinq étapes est compiler KO → copie KO → obtenir une base correspondante vendor_boot.img → reconditionner avec mkgki4.sh → flash et vérifier. Pour Android14/kernel6.1, entrez le répertoire du noyau, exportez le clang et construisez :

```sh
cd kernel-6.1
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1 ARCH=arm64 gki_defconfig rockchip_gki.config && make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1 ARCH=arm64 rk3562-rk817-tablet-v10.img -j32
```

## 12.2 Copie dépouillée KO {#122-copy-stripped-ko}

```sh
llvm-objcopy --strip-debug drivers/xxx.ko ../mkcombinedroot/vendor_ramdisk/lib/modules/xxx.ko
```

## 12.3 Copier l'image de base {#123-copy-the-base-image}

Copier une base vendor_boot.img dans mkcombinedroot, tout comme boot.img utilise boot_sample.img. Il doit correspondre au vendor_boot.img actuellement dans le périphérique cible; l'obtenir du firmware GKI correspondant.

## 12.4 Réemballage {#124-repack}

DTS est le nom de la carte DTS et doit utiliser un nom de charge défini sous res/board/. La source passe d'un exemple de construction RK3562 à RK3568 ici; choisissez la carte correspondante plutôt que de la mélanger. La sortie est mkcombinedroot/new_vendor_boot.img.

```sh
cd ../mkcombinedroot/
./mkgki4.sh DTS=rk3568-evb1-ddr4-v10
```

## 12.5 Flash et vérifier {#125-flash-and-verify}

Flash new_vendor_boot.img et démarrage à vérifier. Le firmware GKI est généralement A/B, donc mettre à jour à la fois vendor_boot_a et vendor_boot_b. Si des redémarrages anormaux répétés ont déjà forcé le démarrage rapide, la source nécessite également un clignotant misc.img pour effacer ses drapeaux. Il s'agit d'opérations de changement d'état, d'utilisation d'images correspondantes et de sauvegarde des données. Les exemples Ubuntu ci-dessous contiennent littéralement new_vendor_boot.img/vendor_boot.img, qui est en conflit avec le chemin généré par un seul fichier ci-dessus; conservé comme défaut source, pas comme chemin prêt à courir. Vérifier le fichier réel avant utilisation. Le fournisseur KO peut être poussé/manuellement monté après le démarrage; les modifications DTS nécessitent également kernel-6.1/resource.img.

```sh
sudo ./upgrade_tool di -vendor_boot_a mkcombinedroot/new_vendor_boot.img/vendor_boot.img
sudo ./upgrade_tool di -vendor_boot_b mkcombinedroot/new_vendor_boot.img/vendor_boot.img;
sudo ./upgrade_tool rd
```

{% endraw %}
