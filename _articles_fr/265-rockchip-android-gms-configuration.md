---
title: Configuration GMS Android Rockchip, tests de certification et dépannage
description: Configuration GMS Android Rockchip, tests de certification et dépannage
excerpt: Configuration GMS Android Rockchip, tests de certification et dépannage
translation_key: 265-rockchip-android-gms-configuration
slug: 265-rockchip-android-gms-configuration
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

Cet article utilise chinois RK-YH-YF-237 V3.0 (77 pages, par l'intermédiaire d'Android 14) comme base de référence commune. L'anglais RK-YH-YF-251 V1.3 (16 pages, par l'intermédiaire d'Android 11) est vérifié pour les différences historiques; le matériel anglais seulement est conservé séparément. Les règles et les calendriers décrivent ces versions sources, pas nécessairement la politique actuelle de Google, et n'impliquent pas la certification GMS/EDLA des produits ArmSoM. Vérifier le ArmSoM board, SoC, Android SDK/BSP, noyau et license éligibilité. Aucune commande, aucun équipement de clé ou aucun test de certification n'a été effectué. L'ancienne source anglaise n'a pas de chiffres techniques; la seule capture d'écran technique est explicitement fournie par le chinois. Voir [document officiel ArmSoM](https://docs.armsom.org/).

## 1 Terminologie {#1-terminology}

| Durée | Définition de la source |
| --- | --- |
| GMS (Service mobile Google) | Google services mobiles, y compris le cadre de service Google, Play Store, Chrome et d'autres applications. |
| MADA (Accord de distribution des demandes mobiles) | Les téléphones/tablettes répondent principalement à toutes les exigences de la CDD pour les types de tablettes et de portables; il faut un écran de 3,3 à 18 pouces et une batterie. |
| EDLA (Accord de licence d'instrument d'entreprise) | Comme MADA, des restrictions relaxantes d'affichage/batterie pour les appareils de 18 à 70 pouces ou sans batterie; la mémoire doit dépasser 2G et les produits ne doivent pas cibler directement les consommateurs. |
| 3PL | Les laboratoires tiers aident à la certification Google en fonction des exigences de la CDD, du GMS et des exigences régionales, par exemple. Foxconn, Harman, Wind River et Pegatron; communiquer directement ou par l'entremise de ventes. |
| Partenaire Google | Signer MADA/EDLA et devenir partenaire permet l'accès aux documents partenaires et aux applications de test 3PL. |
| EEA | Les dispositifs vendus dans l'UE nécessitent la certification GMS de l'EEE; configurer le type de code de l'EEE pour les circonstances et l'accord EMADA. |
| xTS | Exécutez le binaire correspondant pour entrer xTS-tradefed, puis lancez des commandes test/retry. |
| réessayer | Continuer à partir des résultats existants avec le même empreinte digitale. `l r` liste les résultats; la première colonne est id session. Utilisez `run retry --retry session_id`, sans extras comme `--retry-type`. |
| Essai unique | Les cas individuels pour le débogage; les résultats et les journaux vont à `results` et `logs`. |

[EEE](https://support.google.com/androidpartners_gms/answer/9071728?hl=en) · [CTS](https://source.android.com/compatibility/cts/run)

## 2 Exigences en matière de matériel {#2-hardware-requirements}

- Un véritable matériel RTC, pas virtuel, et `/sys/class/rtc/rtc0/` sont requis.
- Un microphone interne ou USB est nécessaire; un microphone USB seulement doit être configuré comme intégré. Vérifier l'enregistrement avant de procéder aux essais.
- BLE est nécessaire pour A proximité Partagez sur Android 11+.
- Tout port Type-C doit supporter les échecs OTG ou GTS Interactive; confirmer lors de la conception matérielle.
- Les modifications de caractéristiques nécessitent une recertification complète; ne changent pas de caractéristiques après la certification.

Les chemins de rapport/log des sources suivent. `ASSUMPTION_FAILURE` indique un boîtier dérobé traité comme Pass ; la source dit que Google compte seulement `FAILURE`.

```text
android-cts/logs/2023.05.04_14.13.15/inv_17873629097171453434/host_log_***.txt
android-cts/logs/2023.05.04_14.13.15/inv_17873629097171453434/device_logcat_test_PH0BEXGDPG_***.txt
```

## 3 Exigences relatives aux versions {#3-version-requirements}

### 3.1 Android 13 {#31-android-13}

Android 13+ nouveaux appareils nécessitent au moins `2Gb` DDR; les petits appareils, y compris Go, ne peuvent pas certifier. RKP est ajouté. La source mélange la notation de capacité Gb/GB/G; elle doit être conservée ici et doit être vérifiée en fonction des spécifications applicables.

### 3.2 Android 14 {#32-android-14}

Android 14+ avec `3Gb DDR` peut demander Go GMS. L'attestation d'ID du périphérique est ajoutée. Nouveau dispositif GMS/EDLA prend en charge seulement 64Bit; exemple:

```make
# device/rockchip/rk3588/rk3588s_u/BoardConfig.mk
DEVICE_IS_64BIT_ONLY := true
```

## 4 Avant l'essai {#4-before-testing}

L'utilisation des services mobiles Google nécessite la certification et l'admissibilité du GMS/EDLA. Avec MADA/EDLA, demandez au contact Google sur l'accès Partner/Compte, appliquez via Google ou 3PL, configurez et testez-vous tous les xTS. Sans admissibilité, contactez une entreprise qualifiée ODM MADA. La plupart des liens externes nécessitent un accès MADA/EDLA. L'exécution de ces commandes ne donne pas seule la certification.

La source limite le DDR de 2G ou moins à Android Go, tandis que Android 13+ interdit en dessous de 2G. Sélectionnez `lunch *go`, par exemple :

```sh
lunch rk3326_rgo-user
```

PX30 est la variante industrielle RK3326 avec des fonctions similaires, tandis que Google enregistre uniquement RK3326; la source s'applique donc comme RK3326. RK3568 appartient à RK356x et peut utiliser RK3566/RK3568; RK3562 est différent et ne doit pas s'appliquer comme RK356x. Exemple PX30 :
1. Correspondez à RK3326 dans l'application sous licence.
2. Pour PX30-2GB construire DDR avec `lunch rk3326_rgo-user`.
3. Avant une étape `./build.sh -UCA`, changez le fichier makefile:

```make
# device/rockchip/rk3326/BoardConfig.mk
PRODUCT_UBOOT_CONFIG := px30
```

EDLA utilise généralement des caméras USB plutôt que des caméras MIPI intégrées. 3PL ne prescrit pas de modèle, mais le CTS est strict; voir l'annexe A pour les capteurs certifiés antérieurement.

## 5 Demandes avant l'essai {#5-applications-before-testing}

Appliquer rapidement pour éviter les retards :
1. Sous-licence 3PL (Keymaster & Optee).
2. Boîte à clés 3PL (Clavier Attitude).
3. 3PL GTS `APE_API_KEY` (GTS).
4. Un compte Google du formulaire `android-partner-api@company.com` et RKP (RKP).

## 6 Fenêtres d ' homologation {#6-approval-windows}

Vérifiez le support de la plateforme dans [GMS Express/GO Ready Chipset](https://docs.google.com/spreadsheets/d/18cNgkWAlt6mYtZIgXS9yHflhMbE8pFB9CgYniqUsWR4/edit#gid=227777885) et les délais de première certification Android dans [GMS approbation windows](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=2#gms_approval_windows_by_release). Exemple historique: Android 12L AOSP publié 2022-03-07, GMS fermé 2023-02-28 et EDLA fermé 2023-12-31. Ce ne sont pas les dates limites actuelles de présentation des demandes.

## 7 Calendrier de certification {#7-certification-schedule}

Estimations de la source : le matériel ordinaire des tablettes est relativement simple; après un SDK stable et un appareil complet sans accidents évidents, la résolution des problèmes prend environ 3-4 semaines. Android 13+ utilise GKI. Les interfaces de pilote en dehors de la liste ABI par défaut doivent être soumises à Google; l'examen/merge prend généralement 3-4 jours, le seuil mensuel est le 15e, et `boot.img` signé arrive à la fin du mois. La soumission après le 15e peut nécessiter environ 40 jours pour une libération. Les tests peuvent utiliser temporairement [Google daily PAB boot.img](https://ci.android.com/builds/branches/aosp_kernel-common-android13-5.10/grid?legacy=1&selected-targets=kernel_aarch64). Android 13+ RKP est complexe et a besoin d'aide de Google; appliquer tôt.

L'EDLA possède un matériel/pilotes plus complexes; GKI peut ajouter 4 à 6 semaines. Testez les appareils complets, en utilisant le plus grand écran lorsque plusieurs tailles sont offertes. La source estime à environ cinq jours les essais parallèles sans collision. Les durées de la table sans unités explicites restent telles qu'elles sont imprimées:

| Essai | Dispositifs suggérés | Durée |
| --- | --- | --- |
| CTS | 3+ | 2-4 jours |
| CTS-ON-GSI | 2 | 2 |
| VTS | 1 | 1 |
| Vérificateur CTS | 1 | 1 |
| GTS | 1 | 2 |
| Vérificateur GTS | 1 | 1 |
| APTS | 1 | 1 |
| STS | 1 | 1 |

## 8 Obtenir des paquets Google {#8-obtain-google-packages}

Intégrer GMS, ligne principale et préconstruits. Les correctifs requis par la documentation principale doivent exister dans le SDK ou la compilation échoue. Dernière ligne principale: [Release Tracker](https://releasetracker.partner.android.com/); paquets/ patchs SDK: [Release notes](https://docs.partner.android.com/mainline/release/release-notes); GMS valid/download: [GMS download](https://docs.partner.android.com/gms/building/integrating/gms-download).

| Forfait | Répertoire |
| --- | --- |
| GMS | `vendor/partner_gms` |
| ligne principale | `vendor/partner_modules` |
| Préconçus | Remplacer l'ensemble du répertoire `prebuilts/module_sdk` par les fichiers correspondant à la ligne principale |

Demande de renseignements sur la version GMS :

```text
getprop | grep ro.com.google.gmsversion

/vendor/partner_gms/products/gms_package_version.mk: GMS_PACKAGE_VERSION_ID := 13_202310
/vendor/partner_gms/products/gms.mk: ro.com.google.gmsversion=$(GMS_PACKAGE_VERSION_ID)
```

Les clients sans MADA/EDLA ne peuvent pas télécharger directement et Rockchip ne peut pas fournir les paquets; les obtenir par 3PL. Il est conseillé aux clients qualifiés d'utiliser Express (§11), dont les paquets synchronisés répondent aux exigences de GMS Express Plus. Pour les téléchargements manuels, extraire GMS vers `vendor/partner_gms`. Android 11+ ligne principale a des instructions plutôt qu'une archive prête; utiliser repo par les [instructions de conduite](https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5), par exemple:

```sh
# 下载 manifest 文件
repo init -u https://partner-android.googlesource.com/platform/manifest -b r-aml-prebuilt-release
# 开始同步，同步前，请先检查 .repo/manifests/default.xml 中是否有内容
repo sync -c -j8
```

Les essais nécessitent normalement la dernière version approuvée. Trouvez sa balise git dans le résumé de la publication; l'exemple source est `mainline_m_2020_dec_preload_5`. Changez la révision par défaut du manifeste pour cette balise :

```diff
diff --git a/default.xml b/default.xml
index 7be1f37..01ccba9 100644
--- a/default.xml
+++ b/default.xml
@@ -4,7 +4,7 @@
   <remote  name="ohd"
            fetch=".."
            review="https://partner-android-review.googlesource.com/" />
-  <default revision="r-aml-prebuilt-release"
+  <default revision="refs/tags/mainline_m_2020_dec_preload_5"
            remote="ohd" />
   <!-- Google-signed Mainline prebuilt module projects !-->
```

Android 12+ préconstruits doit correspondre à la ligne principale ou compilation échoue. Exemple : les deux utilisent `T1003604/mainline_m_2022_feb_preload_5`.

![Exemple de construction-erreur pour les lignes principales/préconstruits mal appariés, PDF chinois p.9; pas de contre-cohérence en anglais.](/docs/rockchip-android-gms-configuration/images/cn-p009-1.webp)

Exemple de construction-erreur pour les lignes principales/préconstruits mal appariés, PDF chinois p.9; pas de contre-cohérence en anglais.

## 9 Obtenir des colis d ' essai {#9-obtain-test-packages}

La source nécessite généralement les derniers paquets de tests Google, mis à jour trimestriellement en février/mai/août/novembre; voir son [tableau de version](https://docs.qq.com/sheet/DVG5KcFNnU2ZFZG9j?tab=BB08J2&u=74e1e99829764a9b8a46607a5c6980cf). Les liens sont à l'annexe B; Rockchip security-patch FTP `GMS-Test-Suite/xTS` peut avoir des copies plus anciennes. Les modules MADA/EDLA suivent. PAB builds quotidiens fournissent des paquets Google/test pour vérifier si les échecs sont déjà corrigés.

| Module | Firmware | Remarques |
| --- | --- | --- |
| CTS | utilisateur | — |
| CTS-ON-GSI | utilisateur | Google signé system.img |
| GTS | utilisateur | — |
| STS | userdebug | Mise à jour du premier mercredi mensuel |
| VTS | utilisateur | system.img et firmware vendor_boot-debug.img signés par Google |
| Vérificateur CTS | utilisateur | — |
| Vérificateur GTS | utilisateur | Android 13 seulement |
| Interactive GTS | utilisateur | Android 13+; android-gts-11-R2 ou plus |
| Liste de contrôle | utilisateur | EDLA l'exige également |
| BTS | utilisateur | — |
| GOATS | userdebug | Allez sur Android 11 et plus tôt |
| APTS | userdebug | Allez sur Android 12 et plus tard |

## Configuration du firmware 10 GMS {#10-gms-firmware-configuration}

Les journaux, fragments de configuration, chemins et commandes ci-dessous sont des exemples sources, et non des résultats de cette tâche. Les commentaires de code chinois restent; les opérations sont expliquées dans chaque langue. Les fragments ne sont pas développés en scripts complets.

### 10.1 Vérification de configuration {#101-configuration-checker}

Android 12+ vérifie la configuration après le déjeuner; tous les articles doivent passer avant la certification. Définir `BOARD_WIDEVINE_OEMCRYPTO_LEVEL` pour le produit; vérifier les autorisations APK pour `PRODUCT_HAVE_RKAPPS`.

```text
source build/envsetup.sh
lunch rk3588s_t-user
source device/rockchip/common/scripts/check_gms_env.sh
```

Si les macros de démarrage u configurées échouent toujours, compilez d'abord le démarrage u. Pour l'exemple `.config` manquant, exécutez `./make.sh rk3588` dans `Android_SDK/u-boot`, puis revérifiez; corrigez d'autres pannes en dessous jusqu'à ce que tout passe.

```text
Android_SDK$ source device/rockchip/common/scripts/check_gms_env.sh
grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_ANDROID_AB=y" Check Failed! Expect "CONFIG_ANDROID_AB=y"
 "Android 11+ MUST enable A/B update."
grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_ANDROID_WRITE_KEYBOX=y" Check Failed! Expect "CONFIG_ANDROID_WRITE_KEYBOX=y"
 "Attestation key MUST be enabled."

grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_ANDROID_KEYMASTER_CA=y" Check Failed! Expect "CONFIG_ANDROID_KEYMASTER_CA=y"
 "Keymaster in uboot MUST be enabled."
grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_OPTEE_CLIENT=y" Check Failed! Expect "CONFIG_OPTEE_CLIENT=y"
 "Optee MUST be enabled."
解决方法:Android_SDK/u-boot$ ./make.sh rk3588
```

### 10.2 Compilation des noyaux {#102-kernel-compilation}

Utiliser Clang, `./build.sh -CK` ou VTS `KernelVersionTest#IsClang` échoue. fragment de source:

```text
vts_kernel_toolchain
KernelVersionTest#IsClang
相关逻辑:Android_SDK/build.sh
if [ "$BUILD_KERNEL_WITH_CLANG" = true ] ; then
if [ "$KERNEL_ARCH" = "arm64" ]; then
    ADDON_ARGS="CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1"
else
    ADDON_ARGS="CC=clang LD=ld.lld"
```

Go remplace `android-10.config` par `android-10-go.config`; Android 11 change de 10 à 11, Android 13 utilise `android-13.config`. Omettre en l'absence de `rkxxxx.config`. Vérifiez les paramètres ultérieurs dans `device/rockchip/rkxxxx/BoardConfig.mk`.

```text
make ARCH=arm64 rockchip_defconfig android-10-go.config rk3326.config
make ARCH=arm64 rockchip_defconfig android-11-go.config rk3326.config
```

### 10.3 EEE {#103-eea}

Configurer uniquement les dispositifs de l'EEE de l'UE; sinon laisser en blanc. Remplacer le type1 par le type réel de l'EEE.

```text
BUILD_WITH_EEA := true
BUILD_WITH_EEA_TYPE := type1 (根据自己的EEA类型配置)
```

### 10.4 Activer le GMS {#104-enable-gms}

Seuls les appareils radio/4G set MARKET_ALL true; sinon false. L'utilisateur RKAPPS false supprime les outils de stress, sinon le démarrage échoue.

```text
device/rockchip/rk3588/BoardConfig.mk
BUILD_WITH_GOOGLE_MARKET := true
# 含radio的设备(即带有4G通讯功能)请配置以下配置,其余设备保持false
BUILD_WITH_GOOGLE_MARKET_ALL := true
# 编译user固件时,请把下面的宏设成false,RK的压力测试工具将会移除,否则无法正常启动。
PRODUCT_HAVE_RKAPPS := false
```

Ajoutez ceci pour 2G Go (Android13+ exclut ci-dessous2Gb), interrogez le mk après source/lunch. `gms-mandatory` signifie `vendor/partner_gms/products/gms-mandatory.mk`; sans Express, la valeur par défaut est `gms.mk`.

```text
Android_SDK/device/rockchip/common$ git diff modules/gms.mk
   TMP_GMS_VAR := gms
   TMP_MAINLINE_VAR := mainline_modules
   ifeq ($(strip $(BUILD_WITH_GO_OPT)),true)
     # 2G A Go
- #TMP_GMS_VAR := $(TMP_GMS_VAR)_go_2gb
+ TMP_GMS_VAR := $(TMP_GMS_VAR)_go_2gb
```

```text
Android_SDK$ get_build_var TMP_GMS_VAR
gms-mandatory ##
vendor/partner_gms/products/gms-mandatory.mk
```

### 10.5 Caractéristiques du matériel {#105-hardware-features}

Confirmez avec les ingénieurs du matériel/du pilote et supprimez les fonctionnalités pour le matériel absent comme les gyroscopes/BLE. Android11+ A proximité Share nécessite BLE. Utilisez des macros si possible, sinon supprimer feature.xml de `frameworks/native/data/etc/`.

```text
BOARD_GRAVITY_SENSOR_SUPPORT := true
BOARD_COMPASS_SENSOR_SUPPORT := true
```

Exemple de suppression de l'EEL (ne remplace pas les exigences obligatoires de l'EEL):

```text
BOARD_BLUETOOTH_LE_SUPPORT := false
```

Caractéristiques de la caméra USB:

```text
android.hardware.camera.any
android.hardware.camera.external
```

Même sans GPS, ces données sont conservées pour l'emplacement du réseau:

```text
android.hardware.location
android.hardware.location.network
```

Si `pm list features | grep sensor` est vide, retirez le service de capteur. Le manifeste généré est `/vendor/etc/vintf/manifest.xml`.

```text
device/rockchip/common/device.mk:
-# Sensor HAL
-PRODUCT_PACKAGES += \
- android.hardware.sensors@1.0-service \
- android.hardware.sensors@1.0-impl \
- sensors.$(TARGET_BOARD_HARDWARE)
device/rockchip/common/manifests/manifest_level_33.xml:
- <hal format="hidl">
- <name>android.hardware.sensors</name>
- <transport>hwbinder</transport>
- <version>1.0</version>
- <interface>
- <name>ISensors</name>
- <instance>default</instance>
- </interface>
- </hal>
注:上述manifests配置文件生成目录/vendor/etc/vintf/manifest.xml
```

### 10.6 FRP {#106-frp}

Activer FRP; voir `RKDocs/android/Rockchip_Introduction_Android_Factory_Reset_Protection_CN&EN.pdf`.

```text
BUILD_WITH_GOOGLE_FRP := true
```

### 10.7 AVB et A/B {#107-avb-and-ab}

GMS a besoin d'AVB; voir `RKDocs/android/Rockchip_Introduction_Android_Verify_Boot_CN&EN.pdf`. SDK debug par défaut désactive AVB/unlock bootloader et peut afficher une certification non certifiée même après la certification. Avant la production appliquer le patch uboot à verrouiller pendant l'écriture de clé. Évitez pendant le débogage ou le firmware différent peut ne pas démarrer. Ne jamais verrouiller sans AVB.

```text
BOARD_AVB_ENABLE := true ## 若没有启用AVB则不能锁定机器,否则会导致机器无法开机

RKDocs/android/patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

Android11+ permet virtuel A/B, ajoutant le bloc include si manquant:

```text
BOARD_USES_AB_IMAGE := true
BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
# 下面这段在配置时如果没有,请一起添加
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
```

Android13 GKI a besoin de comprimés virtuel A/B:

```text
BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION := true
```

Si les partitions sont trop petites, définissez les tailles manuellement; superposition suit la `BoardConfig_AB.mk` include.

```text
Android_SDK/device/rockchip/rk3588$ git diff rk3588_s/BoardConfig.mk
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
+ # 以下这段overlay必须要放到`include device/rockchip/common/BoardConfig_AB.mk`之后
+BOARD_SUPER_PARTITION_SIZE := 4294967296
+BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := $(shell expr $(BOARD_SUPER_PARTITION_SIZE) - 4194304)
```

Activer aussi le démarrage de A/B dans RK3566/RK3568 u-boot :

```text
Android_SDK/u-boot$ git diff configs/rk3568_defconfig
+CONFIG_ANDROID_AB=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
```

Interrogez AVB/A-B et voyez l'exemple de panne de l'AVB désactivé :

```sh
pm list features | grep android.software.verified_boot
ls -l /dev/block/by-name/
```

```text
CtsSecurityTestCases
android.security.cts.VerifiedBootTest#testVerifiedBootSupport
测试报错:java.lang.AssertionError: Verified boot must be supported on the device
```

`fastboot oem at-lock-vboot` sans AVB empêche le démarrage. Récupération de la source: (1) RKDevTool.exe→Advanced→Erase all→reboot (données perdues); (2) boot UART CTRL+C pour cmdline, série `fastboot usb 0`, puis `fastboot oem at-unlock-vboot` par le port adb.

```text
报错信息:Hit key to stop autoboot('CTRL+C'): 0
        ANDROID: reboot reason: "(none)"
        Vboot=0, AVB images, AVB verify
        read_is_device_unlocked() ops returned that device is LOCKED
        avb_slot_verify.c:763: ERROR: vbmeta: Error verifying vbmeta image: OK_NOT_SIGNED
        AVB verify failed ## AVB校验失败
        Android boot failed, error -1.
```

### 10.8 SELinux {#108-selinux}

Pour les problèmes fonctionnels, voir `RKDocs/android/Rockchip_Developer_Guide_Android_SELinux(Sepolicy)_CN.pdf`. Avant la certification Android12+ analysez à plusieurs reprises userdebug comme l'outil README.md décrit. Ajouter des résultats aux fichiers `BOARD_SEPOLICY_DIRS`, par exemple. `device/rockchip/rk3399/sepolicy_vendor/genfs_contexts`.

```text
device/rockchip/common/BoardConfig.mk:
BOARD_SELINUX_ENFORCING ?= true

RKTools/linux/Android_Devices_SELinux_Tool

console:/ $ chmod +x ./data/local/rockchip_selinux_tools
console:/ $ ./data/local/rockchip_selinux_tools
Please USE the following cmd to confirm which files need to be update!
get_build_var BOARD_SEPOLICY_DIRS ## 工程source和lunch后执行该命令
Add the following result to file: [genfs_contexts]
----------------------------------------------------- ## 将下面扫描结果添加到genfs_contexts
genfscon sysfs /devices/platform/av1d-master/wakeup u:object_r:sysfs_wakeup:s0
genfscon sysfs /devices/platform/es8388-sound/extcon u:object_r:sysfs_extcon:s0

Android_SDK$ get_build_var BOARD_SEPOLICY_DIRS
device/rockchip/common/sepolicy/vendor device/rockchip/rk3399/sepolicy_vendor
....
```

Vérifier avec `cat /vendor/etc/selinux/vendor_sepolicy.cil`. Modifier `/device/rockchip`, jamais `/system/sepolicy`. Ne changez pas d'utilisateur adb-root `ro.debuggable`, ou adbd peut suspendre, bloquer les tests et perdre les journaux/rapports. Logs et cas nécessitant des scans :

```text
I init : starting service 'adbd'...
I init : Created socket '/dev/socket/adbd', mode 660, user 1000, group 1000
W adbd : type=1400 audit(0.0:27602): avc: denied { setcurrent } for scontext=u:r:adbd:s0 tcontext=u:r:adbd:s0 tclass=process permissive=0
F adbd : main.cpp:162] Could not set SELinux context
I init : Service 'adbd' (pid 10075) received signal 6
I init : Sending signal 9 to service 'adbd' (pid 10075) process group...
E init : process with updatable components 'adbd' exited 4 times in 4 minutes

netd_integration_test
NetdSELinuxTest#CheckProperMTULabels
SuspendSepolicyTests
SuspendSepolicyTests#SuspendSepolicyTests
CtsSecurityHostTestCases
android.security.cts.SELinuxHostTest#testNoBugreportDenials ## 需要打开宏
BOARD_SELINUX_ENFORCING ?= true
```

### 10.9 Empreinte digitale fixe (facultative) {#109-fixed-fingerprint-optional}

Correction de l'empreinte digitale avant de tester ainsi les changements de firmware permettent toujours de réessayer; choisissez la chaîne de chiffres.

```text
Android_SDK/device/rockchip/common$ git diff prebuild.mk
 -include $(TARGET_DEVICE_DIR)/prebuild.mk
+ROCKCHIP_BUILD_NUMBER := 202001 (写一串数字即可,自己定)
```

### 10.10 Niveau de sécurité {#1010-security-patch-level}

Obtenez des correctifs de Partner_Security_Bulletin ou de la sécurité Rockchip FTP; requête `getprop | grep ro.build.version.security_patch`. Guide: FTP `/GMS-Test-Suite/xTS/tools/Rockchip_Android_Security_Patch_Guide.pdf`. La validité de la source est généralement de trois mois; vérifiez la fenêtre d'approbation.

```text
GtsOsTestCases
com.google.android.os.gts.SecurityPatchTest#testSecurityPatchDate
报错信息:ro.build.version.security_patch should be "2023-03" or later. Found "2022-07-05"
```

| Android | Secteur de la sécurité |
| --- | --- |
| 12 / 12L | android12-sécurité-libération |
| 13 | android13-libération de sécurité |
| 14 | android14-libération de sécurité |

Appliquer les correctifs chronologiquement puis mettre à jour le niveau pour correspondre; changer seulement la date est insuffisant. Utilisez le jour-mois de l'année ou vide `--rollback_index` casse vbmeta.img. Les valeurs de source, l'erreur complète et la chaîne de construction suivent.

```text
build/make/core/version_defaults.mk
PLATFORM_SECURITY_PATCH := 2020-03-05

[ 99% 8801/8803] Target vbmeta image: out/target/product/rk3588_t/vbmeta.img
FAILED: out/target/product/rk3588_t/vbmeta.img
usage: avbtool make_vbmeta_image [-h] [--output OUTPUT]
                               [--padding_size NUMBER]
                               [--algorithm ALGORITHM] [--key KEY]
                               [--signing_helper APP]
                               [--signing_helper_with_files APP]
                               [--public_key_metadata KEY_METADATA]
                               [--rollback_index ROLLBACK_INDEX]
                               [--rollback_index_location ROLLBACK_INDEX_LOCATION]
                               [--append_to_release_string STR]
                               [--prop KEY:VALUE]
                               [--prop_from_file KEY:PATH]
                               [--kernel_cmdline CMDLINE]
                               [--setup_rootfs_from_kernel IMAGE]
                               [--include_descriptors_from_image IMAGE]
                               [--print_required_libavb_version]
                               [--chain_partition PART_NAME:ROLLBACK_SLOT:KEY_PATH]
                               [--flags FLAGS]
                               [--set_hashtree_disabled_flag]
avbtool make_vbmeta_image: error: argument --rollback_index: expected one argument

build/make/core/version_util.mk:
ifndef PLATFORM_SECURITY_PATCH_TIMESTAMP
  # Used to indicate the matching timestamp for the security patch string in PLATFORM_SECURITY_PATCH.
  PLATFORM_SECURITY_PATCH_TIMESTAMP := $(shell date -d 'TZ="GMT" $(PLATFORM_SECURITY_PATCH)' +%s)
endif
device/rockchip/common/modules/avb.mk:
BOARD_AVB_ROLLBACK_INDEX ?= $(PLATFORM_SECURITY_PATCH_TIMESTAMP)
build/make/core/Makefile:
ifdef BOARD_AVB_ROLLBACK_INDEX
  BOARD_AVB_MAKE_VBMETA_IMAGE_ARGS += --rollback_index $(BOARD_AVB_ROLLBACK_INDEX)
endif

define build-vbmetaimage-target
  $(call pretty,"Target vbmeta image: $(INSTALLED_VBMETAIMAGE_TARGET)")
  $(hide) mkdir -p $(AVB_CHAIN_KEY_DIR)
  $(call extract-avb-chain-public-keys, $(AVB_CHAIN_KEY_DIR))
  $(hide) $(AVBTOOL) make_vbmeta_image \
    $(INTERNAL_AVB_MAKE_VBMETA_IMAGE_ARGS) \
    $(PRIVATE_AVB_VBMETA_SIGNING_ARGS) \
    $(BOARD_AVB_MAKE_VBMETA_IMAGE_ARGS) \
    --output $@
  $(hide) rm -rf $(AVB_CHAIN_KEY_DIR)
endef
```

### 10.11 Vigne large {#1011-widevine}

La source énumère L1 pour RK3588/RK3399/RK356x; L3 suffit normalement pour les comprimés. Demandez à Rockchip pour le support/patches L1 actuel, pas la certification universelle de carte. Packeur de clés : FTP `GMS-Test-Suite/xTS/tools/rkpacker2`.

```text
BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3
```

### 10.12 Keymaster & Optee {#1012-keymaster--optee}

Sous-licence Trust OS: Optee V2 pour RK3326/RK3562/RK356x/RK3588, V1 pour les autres.

```text
PRODUCT_HAVE_OPTEE := true
```

### 10.13 Clé d'attestation / Boîte à clés Google {#1013-attestation-key--google-keybox}

Appliquer pour Google Keybox par 3PL avant de tester, emballer avec rkpacker et le programmer. Outils: `RKTools/linux/Linux_AttestationKeyboxPack_Tool.rar`, `RKTools/windows/KeyBoxWrite_v1.53.zip`, aussi FTP `GMS-Test-Suite/xTS/tools/KeyBoxWrite_v1.53.zip`. Voir `RKDocs/common/RKTools manuals/Rockchip_User_Guide_Keybox_Burning_EN.pdf`. Activer l'écriture uboot avant la construction; 3566/3568 ci-dessous, omettre la dernière macro sur RK3399.

```text
Android_SDK/u-boot$ git diff configs/rk3568_defconfig
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
+CONFIG_ANDROID_WRITE_KEYBOX=y
+CONFIG_ANDROID_KEYMASTER_CA=y
+CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y ## RK3399不配置该宏
```

Les clés de la sécurité eMMC survivent à la réfaction, et non à l'effacement Flash. Contrôle de production : uboot FTP patch `/GMS-Test-Suite/Exp+/Attestation key`, puis `ro.boot.deviceid`. Tester les clés s'étend Android/SoC, mais la production nécessite des boîtes à clés de projet. Programme dans bootloader, attendre environ 8s après l'achèvement avant de pouvoir. uboot au moins 2022-03, serial ret=0 signifie succès. Android14+ boot logcat: Keybox/Device ID oui fourni, non fourni.

```text
write_key key_file=PrivateKey.RSA ret=0 ## 0表示烧写完成
write_key key_file=PrivateKey.EC ret=0
或
write attestation key: RSA ret_rsa=0

Provision google keybox:no,ID attestation:no ## yes表示已烧,no表示未烧
```

Les nouvelles suites ont besoin d'attestations ou de rapports incomplets/déchargeables. Confirmer les matériaux d'application avec3PL: rapport d'un cas (source `GtsEdiHostTestCases`), modèle d'information sur l'appareil et txt avec un ID de l'appareil par ligne, un ID par appareil.

```text
W/ApkInstrumentationPreparer: Target preparation step
com.android.compatibility.common.deviceinfo.KeystoreAttestationDeviceInfo#testCollectDeviceInfo failed.
junit.framework.AssertionFailedError: KeystoreAttestationDeviceInfo collection
completed. expected:<COMPLETED> but was:<FAILED>
```

Les identifiants doivent être uniques, de 1 à 32 caractères, seulement `[a-z][A-Z][0-9][_][-][.]`, pas d'espace blanc. Utilisez unix ASCII, nom de fichier significatif avec les mêmes caractères, par exemple. `Make_Model_Date_Quantity.txt`; IDs seulement, aucun commentaire, en-tête ou autre contenu, un par ligne, aucun duplicata, lignes blanches ou espaces.

100000 boîtes à clés peuvent épuiser la mémoire. Séparer en4, compter `</Keybox>`, définir NombreOfKeyboxes; supprimer le contenu après `</Certificate></CertificateChain></Key></Keybox>` final, ajouter `</AndroidAttestation>`, reconditionner. Source100 et4 sont des nombres d'exemples, remplacés par des nombres réels.

```text
$ chmod +x rkpacker
$ ./rkpacker attest_keyboxes.output -o keybox.kdb
55488 Data File Type : KEYBOX
Output File : keybox.kdb
Data File Num : 1
Total Key Num : 100000
out of memory at line 1
```

```sh
gzip -cdk 2023-01-01_***.output.gz > attest_keyboxes.output
split -n 4 attest_keyboxes.output --additional-suffix=.xml
cat xaa.xml | grep -w "</Keybox>" | wc -l
rkpacker xaa.xml -o keybox.kdb
```

```xml
<?xml version="1.0"?>
<AndroidAttestation>
<NumberOfKeyboxes>4</NumberOfKeyboxes>
<Keybox DeviceID="BW10RS23090001"><Key algorithm="ecdsa"><PrivateKey format="pem">......
......
-----END CERTIFICATE-----
</Certificate></CertificateChain></Key></Keybox>
</AndroidAttestation>
```

Pour la copie libcrypto manquante FTP `/GMS-Test-Suite/xTS/tools/libcrypto.so.1.0.0` vers Ubuntu `/usr/lib/x86_64-linux-gnu/libcrypto.so.1.0.0`. Les cas ci-dessous ont besoin d'une clé et `fastboot oem at-lock-vboot`; source suggère effacer/reflash/relock pour une défaillance persistante, perdre des données/clés, donc utiliser les procédures autorisées.

```text
报错信息:error while loading shared libraries: libcrypto.so.1.0.0: cannot open
shared object file: No such file or directory

CtsAppSecurityHostTestCases
CtsDevicePolicyManagerTestCases
CtsKeystorePerformanceTestCases
CtsKeystoreTestCases
VtsAidlKeyMintTargetTest
```

### 10.14 Android13 RKP {#1014-android13-rkp}

Android13+ extrait les informations de l'appareil avant de tester, télécharge via `android-partner-api@company.com`. Voir `RKDocs/android/Rockchip_Android_Remote_key_Provisioning_Guide.pdf`; défaillances de chargement manquantes ci-dessous.

```text
GtsGmscoreHostTestCases
com.google.android.gts.security.AttestationRootHostTest#testEcAttestationChainRemProvLength
com.google.android.gts.security.AttestationRootHostTest#testRsaAttestationChainRemProvLength
或
GtsGmscoreHostTestCases
com.google.android.gts.security.AttestationRootHostTest#testEcAttestationChainRemProvLengthTee
com.google.android.gts.security.AttestationRootHostTest#testRsaAttestationChainRemProvLengthTee
```

Outil de périphérique `/vendor/bin/rockchip_rkp_factory_extraction_tool`. Écrire SN d'abord; SN inchangé n'a pas besoin de nouvelles RSE. Clé combinée/RSC: `RKTools/windows/KeyboxWriter-v1.55.7z`; séparé: FTP `GMS-Test-Suite/xTS/tools/KeyBoxWrite_v1.53.zip`. Délai de réponse au compte source au moins1 à 2semaines; appliquer tôt.

### 10.15 Android14 Attestation d'identification de périphérique {#1015-android14-device-id-attestation}

Android14+ programme également Device ID Attestation une fois, immuable; effacer avec RKDevTool.exe avant de réécrire. Voir `RKDocs/android/Rockchip_User_Guide_Android_Device_ID_Attestation_Flash_CN.pdf`; outil FTP `/GMS-Test-Suite/xTS/tools/RKDevInfoWriteTool-V1.2.1.7z`. SN doit précéder les deux attestations ou RKP échoue. Deux caractéristiques et des défaillances de données manquantes suivent.

```text
10:54:48:013 ReadRkp[15]: reading sn from device fail

pm list features | grep android.software.device_id_attestation
pm list features | grep android.hardware.device_unique_attestation

CtsKeystoreTestCases
android.keystore.cts.KeyAttestationTest#testRsaAttestation
android.keystore.cts.KeyAttestationTest#testEcAttestation
android.keystore.cts.DeviceOwnerKeyManagementTest#testAllVariationsOfDeviceIdAttestation
报错信息:java.lang.UnsupportedOperationException: Device does not support Device ID attestation.
```

### 10.16 IGC {#1016-gki}

GKI est requis depuis Android12 avec Linux5.4 ou plus tard ; la source couvre RK3588 Android12 et tous Android13. Voir `RKDocs/android/Rockchip_Developer_Guide_GKI_CN.pdf` et l'annexeB. Utilisez Google Release boot.img et la taille de partition de démarrage source64Mb; le code67108864 est conservé. Vérifiez vendor_boot.

```text
BOARD_BUILD_GKI := true

device/rockchip/common/build/rockchip/Partitions.mk:
  ifeq ($(BOARD_BUILD_GKI),true)
    BOARD_BOOTIMAGE_PARTITION_SIZE ?= 67108864
    BOARD_VENDOR_BOOTIMAGE_PARTITION_SIZE ?= 41943040
```

```text
ls -l /dev/block/by-name/vendor_boot*
```

```text
CtsHardwareTestCases
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testAllKeys
vts_fs_test
fs#ErofsSupported
VtsBootconfigTest
VtsBootconfigTest#ProcCmdlineAndroidbootTest
```

### 10.17 Versions en noyau {#1017-kernel-versions}

Android12: RK3326, RK356x, RK3399, RK3288 utilisation4.19, non5.10; RK3588 utilisations5.10, non4.19. Tous les Android13 utilisent le noyau-5.10. Vérifiez le répertoire avant de l'éditer.

### 10.18 Augmentation de la FS {#1018-incremental-fs}

Seulement Android12 a besoin de cette étape, requiringV2. kernel-4.19 évite de fusionner pour une compatibilité plus ancienne; les modules ont des répertoires utilisateur/utilisateurdebug. Les modifications du noyau peuvent invalider ko: rebâtir en utilisant base.txt et des patchs. Sans compatibilité pré-Android12, créez-le et omettez ko.

```text
vendor/rockchip/common/modular_kernel/4.19$ tree user*
user
`-- incrementalfs.ko
userdebug
`-- incrementalfs.ko
0 directories, 2 files

$ adb shell lsmod
Module Size Used by
bcmdhd 1150976 0
incrementalfs 77824 0

vendor/rockchip/common/modular_kernel/4.19/incrementalfs_patch

git log fs/incfs/

cat kernel-4.19/.config | grep CONFIG_INCREMENTAL_FS
# CONFIG_INCREMENTAL_FS is not set
```

Vérifiez `/sys/fs/incremental-fs/features/v2` ou `pm list features | grep incremental`; la fonctionnalité et la défaillance suivent.

```text
feature:android.software.incremental_delivery=2

GtsIncrementalInstallProxyHostTestCases
com.google.android.packageinstallerv2proxy.host.gts.ConcurrentInstallationHostTest#testConcurrentInstallWithOneFailure
报错信息:java.lang.AssertionError: expected:<SUCCESS> but was:<FAILURE>
关键打印:[incfs] Feature is not enabled
I InstallationHelper: Commit
I IncrementalService: createStorage: /data/app/vmdl1270450043.tmp | 5
W incfs : [incfs] Feature is not enabled
E IncrementalService: Vold::mountIncFs() failed: Status(-8,
EX_SERVICE_SPECIFIC): '-95: '
E InstallationHelper: Installation Failed. Error Code: 6, message:
INSTALL_FAILED_MEDIA_UNAVAILABLE: Couldn't create incremental storage at
/data/app/vmdl1270450043.tmp
```

### 10.19 Signature {#1019-signing}

Voir build/cible/produit/sécurité/README. Générer des fichiers multimédia/plateforme/partagé/testkey, chaque fichier pem,pk8,x509.pem:12. Laisser le mot de passe vide ou décrypter échoue. OTA_KEY_DIR dans device/rockchip/common/mkimage.sh est un appareil/puce/commun/sécurité. Remplacer build/cible/produit/sécurité pour Android11/12/14, device/rockchip/common/security pour Android13.

```text
build/target/product/security/README

  development/tools/make_key testkey '/C=CN/ST=Fujian/L=Fuzhou/O=Rockchip/OU=Rockchip/CN=Rockchip/emailAddress=gms@rock-chips.com'
  生成:testkey.pk8 testkey.x509.pem ## 文件在根目录下
  openssl pkcs8 -inform DER -nocrypt -in testkey.pk8 -out testkey.pem
  生成:testkey.pem

# Android 13替换到如下目录
device/rockchip/common/security/
# Android 14替换到如下目录
build/target/product/security/

Enter password for 'testkey' (blank for none; password will be visible):
 ## 不设密码直接回⻋Enter
报错信息:Error decrypting key
139:error:0D0680A8:asn1 encoding routines:asn1_check_tlen:wrong
tag:../crypto/asn1/tasn_dec.c:1149:
139:error:0D06C03A:asn1 encoding routines:asn1_d2i_ex_primitive:nested asn1
error:../crypto/asn1/tasn_dec.c:713:
139:error:0D08303A:asn1 encoding routines:asn1_template_noexp_d2i:nested asn1
error:../crypto/asn1/tasn_dec.c:646:Field=version, Type=PKCS8_PRIV_KEY_INFO
```

La vérification de la clé compromise BTS inclut framework-res; remplacer platform.pk8 et x509.pem. Les trois emplacements de certificat Bluetooth ci-dessous doivent correspondre.

```text
Blocked app /system/framework/framework-res.apk
报错信息:This build contains pre-installed "android" at
/system/framework/framework-res.apk which has been signed by a certificate that
is known to be compromised and should be replaced.

device/rockchip/common/security/bluetooth.x509.pem
packages/modules/Bluetooth/android/app/certs/com.android.bluetooth.x509.pem
vendor/partner_modules/build/certificates/bluetooth.x509.pem
```

### 10.20 Signature Apex {#1020-apex-signing}

Le GMS régulier nécessite également le remplacement. btservices est dans les paquets/modules/Bluetooth/apex. Pour i18n première source/lunch, puis commandes ci-dessous; faire propre après. AlgorithmSHA256_RSA4096. Si la défaillance persiste, rouvrir le terminal et vérifier /tmp/ApexSignatureVérificationTest*** cache.

```text
CtsAppSecurityHostTestCases
android.appsecurity.cts.ApexSignatureVerificationTest#testApexPubKeyIsNotWellKnownKey
报错信息:java.lang.AssertionError: must not use well known pubkey
        Expected: must not match well known key
         but: was
</tmp/ApexSignatureVerificationTest13030241211815479418/tests-apex_com.android.btservices874024/apex_pubkey>
GtsApexSignatureVerificationTest
android.appsecurity.cts.ApexSignatureVerificationTest#testApexPubKeyIsNotWellKnownKey
报错信息:1. com.rockchip.hardware.sensors must not use well known pubkey

          expected to be false
        7. com.android.rkpd must not use well known pubkey
          expected to be false
解决方法:根据报错信息替换apex_com.android.btservices签名(SDK目录
packages/modules/Bluetooth/apex)
GtsPackageSignatureTest
android.security.cts.PackageSignatureTest#testPackageSignatures
报错信息:These packages should not be signed with a well known key:
[com.android.bluetooth, com.android.btservices, com.android.i18n,
com.android.rkpd, com.android.runtime, com.android.uwb,
com.android.uwb.resources, com.android.virt, com.android.vndk.v34,
com.rockchip.hardware.sensors]

cd libcore/apex/
rm com.android.i18n.pem com.android.i18n.avbpubkey
openssl genrsa -out com.android.i18n.pem 4096 ## 注意换行
avbtool extract_public_key --key com.android.i18n.pem --output com.android.i18n.avbpubkey

报错信息:avbtool: Adding hashtree_footer failed: Key is wrong size for algorithm SHA256_RSA4096.
```

Chemins de signature: i18n Android13/12 paquets/modules/RuntimeI18n/apex, Android11 libcore/apex; runtime toujours bionic/apex; art non requis sur13/12, art/build/apex sur11. La table source a également une ligne btservices vide bien que prose indique trois modules.

### 10.21 Applications préinstallées {#1021-preinstalled-applications}

L'utilisateur construit vérifier les autorisations d'application. Sans macro Express, l'erreur ci-dessous apparaît : supprimer les vérifications seulement après avoir confirmé la conformité standard API/permission. Pendant le débogage, le changement de l'application de l'enregistrement. Si l'utilisateur n'a pas d'adb, utilisez boot-debug.img pour le démarrage (A/B boot_a/boot_b); GKI utilise vendor_boot-debug.img pour vendor_boot_a/vendor_boot_b.

```text
error: Please note that all your apps MUST be able to get permissions, Otherwise android cannot boot!

Android_SDK/device/rockchip/common$ git diff modules/gms.mk
   ifeq ($(strip $(TARGET_BUILD_VARIANT)), user)
     ifneq ($(strip $(BUILD_WITH_GOOGLE_GMS_EXPRESS)),true)
       $(warning ****************************************)
- $(error Please note that all your apps MUST be able to get permissions, Otherwise android cannot boot!)
       $(warning After confirming your apps, please remove the above error line!)
       $(warning ****************************************)

device/rockchip/common/modules/gms.mk:
# Enforce privapp-permissions whitelist only for user build.
PRODUCT_PROPERTY_OVERRIDES += \
    ro.control_privapp_permissions=enforce --> 改为
ro.control_privapp_permissions=log
```

Rechercher non dans privapp-permissions allowlist; ajouter la permission dans la partition APK. system_ext Exemple de fond d'écran suit. N'incluez pas RKDeviceTest,Lightning,StressTest,RKUpdateService.

```text
W PackageManager: Privileged permission
android.permission.READ_WALLPAPER_INTERNAL for package
com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in
privapp-permissions allowlist
W PackageManager: Privileged permission
android.permission.SET_WALLPAPER_COMPONENT for package
com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in
privapp-permissions allowlist
W PackageManager: Privileged permission
android.permission.CHANGE_OVERLAY_PACKAGES for package
com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in
privapp-permissions allowlist
W PackageManager: Privileged permission android.permission.WRITE_SECURE_SETTINGS
for package com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in privapp-permissions allowlist

Android_SDK/vendor/partner_gms$ git diff etc/permissions/privapp-permissions-google-system-ext.xml
+ <privapp-permissions package="com.google.android.apps.wallpaper">
+ <permission name="android.permission.READ_WALLPAPER_INTERNAL"/>
+ <permission name="android.permission.SET_WALLPAPER_COMPONENT"/>
+ <permission name="android.permission.CHANGE_OVERLAY_PACKAGES"/>
+ <permission name="android.permission.WRITE_SECURE_SETTINGS"/>
+ </privapp-permissions>
 </permissions>
```

### 10.22 Précontrôles {#1022-pre-checks}

Mode sécurisé : tenir le volume vers le bas pendant l'animation de démarrage ou le redémarrage à longue pression. Verrouillage: définissez un mot de passe, Paramètres→Sécurité et emplacement→Préférences de l'écran de verrouillage→Afficher l'option de verrouillage. Chiffrement: Paramètres→Sécurité→Plus de sécurité→Cryptage & identifiants→Cryptage de la tablette.

## 11 GMS Express {#11-gms-express}

GMS Express fournit des mises à jour mensuelles de sécurité. Le tableau préserve la source de soutien régulier/aller; les astérisques sont indéfinis, et non des preuves de disponibilité.

| Puce | Android12 Régulière / Aller | Android13 Régulière / Aller | Android14 Régulière/Allez |
| --- | --- | --- | --- |
| RK3288 | Y/N | */N | N/N |
| RK3326 | Y/Y | */Y | * |
| RK3399 | Y/N | */N | */N |
| RK3562 | N/N | Y/Y | Y/Y |
| RK3566 | Y/Y | Y/Y | Y/Y |
| RK3576 | N/N | N/N | */N |
| RK3588 | Y/N | Y/N | Y/N |

### 11.1 Application et entretien {#111-application-and-maintenance}

Les projets EDLA utilisent la configuration spéciale ci-dessous. Express comprend des correctifs de sécurité mensuels, des MGS et d'importants changements de base de l'AOSP; aviser les clients et les dispositifs de fin de mise à jour en OTA ou Rockchip cesse de recevoir le support correspondant. Express SDK diffère : appliquer par le biais de ventes Rockchip avec des preuves de qualification.

### 11.2 SDK et configuration {#112-sdk-and-configuration}

De code Android10 est partagé: switch manifeste sans télécharger tout à nouveau. Le cas du nom de fichier ci-dessous est conservé.

```text
repo init -m Android10_Express.xml
# Android 11请使用Android 11的xml
repo init -m Android11_Express.xml
# Android 12请使用Android 12的xml
repo init -m Android12_express.xml
# Android 13请使用Android 13的xml
repo init -m Android13_Express.xml
# Android 14请使用Android 14的xml
repo init -m Android14_Express.xml

repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_Qt/manifests.git -m Android10_Express.xml
# Android 11
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_R/manifests.git -m Android11_Express.xml
# Android 12
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_S/manifests.git -m Android12_express.xml
# Android 13
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_T/manifests.git -m Android13_Express.xml
# Android 14
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests.git -m Android14_Express.xml

BUILD_WITH_GOOGLE_GMS_EXPRESS := true
```

La macro supprime les applications RK; ajoutez vos applications. Fonctions de contrôle GMSEXPRESS_BUILD, base de référence ExpPlus. Vérifiez à nouveau les exigences de Google Exp+ après personnalisation avant de changer PLUS. Source mentionne des subventions possibles : consulter3PL; pas EDLA, pas une promesse.

```text
Android_SDK/vendor/rockchip/common$ git diff gms-express.xml
  <!-- These are configurations that should exist on GMS Express devices. -->
  <config>
- <feature name="com.google.android.feature.GMSEXPRESS_BUILD " />
+ <feature name="com.google.android.feature.GMSEXPRESS_PLUS_BUILD" />
  </config>
```

EDLA ne peut pas utiliser Express, mais la macro véritable permet des fonctionnalités de facteur de forme dans gms-express.xml. Les appareils sans batterie ont besoin de FTP GMS-Test-Suite/Exp+/batteryless.diff. Chaque nom ci-dessous a com.google.android.feature. préfixe: sans batterie other_form_factor,batteryless_device; batterie avec affichage de plus de 18in other_form_factor,large_display; sans batterie de plus de 18in tous les trois; affichage séparé sans batterie other_form_factor,batteryless_device,headless_device.

```text
Android_SDK/vendor/rockchip/common$ git diff gms-express.xml
  <!-- These are configurations that should exist on GMS Express devices. -->
  <config>
- <feature name="com.google.android.feature.GMSEXPRESS_BUILD " />
+ <feature name="com.google.android.feature.ENTERPRISE_DEVICE" />
+ <feature name="com.google.android.feature.batteryless_device"/>
  </config>
```

## 12 Configuration de l'hôte {#12-host-configuration}

### 12.1 Environnement hôte Ubuntu {#121-ubuntu-host-environment}

La source nécessite un hôte Ubuntu, pas Windows, avec Java, Python, adb, fastboot et aapt configurés. Le FTP de sécurité Rockchip et les détails d'accès imprimés dans la source suivent; ils ne sont pas des identifiants nouvellement vérifiés ou une garantie de disponibilité. Android 12+ correctifs et outils communs sont sous `GMS-Test-Suite/Exp+`.

| Adresse | Compte | Mot de passe |
| --- | --- | --- |
| ftp://ftp.rock-chips.com | xxj-invité | V3qTwMQ4YV |

La source recommande de décompresser `Android_O_cts_env.tar.gz` de FTP et d'ajouter ces variables à `~/.bashrc`, ou de les enregistrer sous la forme de `env` et d'exécuter `source env` avant de tester. Remplacer `Your_Name`. Puis mettre à jour adb, aapt et fastboot comme dans §12.2; versions en dessous de la cause minimale des problèmes de test.

```sh
export JAVA_HOME=/home/Your_Name/Software/jdk1.8.0_77 ## 注意替换Your_Name
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/platform-tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/build-tools/19.0.0:$PATH

$ aapt version
$ adb --version
$ fastboot --version
$ java --version
```

| Version Android | Minimum adb | Démarrage rapide minimal |
| --- | --- | --- |
| Android 10.0 | 29.0.6+ | 29.0.6+ |
| Android 11.0 | 30 | 30 |
| Android 12.0 | 31 | 31 |
| Android 12.1 (Android 12L) | 31 | 31 |
| Android 13 | 33 | 33 |

Si aapt n'est pas disponible, installez les bibliothèques de compatibilité C++; sinon, CtsDeqpTestCases peut échouer. Ensuite, installez le développement de Python, les outils Protocol Buffer et virtuel-environnement. Python 3 peut aussi avoir besoin du paquet final.

```sh
$ sudo apt-get install lib32stdc++6 lib32z1
$ sudo apt-get install python-dev
$ sudo apt-get install python-protobuf
$ sudo apt-get install protobuf-compiler
$ sudo apt-get install python-virtualenv
$ sudo apt-get install python-pip
$ sudo apt install virtualenv
```

### 12.2 Dépannage de l'environnement de l'hôte {#122-host-environment-troubleshooting}

**1. L'environnement virtuel ne peut pas être créé.** Si VTS ne peut pas le créer, la source suggère de pointer pip à pip2 et d'installer virtualenv avec pip. Ce sont des opérations environnementales historiques et n'ont pas été exécutées ici.

```sh
$ sudo apt autoremove python-virtualenv
$ sudo apt autoremove virtualenv
$ sudo ln -sf ~/.local/bin/pip2 /usr/bin/pip
$ pip install --user virtualenv
```

**2. Mettre à jour adb, aapt et fastboot.** Remplacer par des outils SDK ; voir `Rockchip_Android_*_development_guide_V*_CN.pdf`. Pour adb, localisez-le et arrêtez le serveur avant de remplacer les binaires correspondants. L'archive FTP est `GMS-Test-Suite/sdk_tools.tar.gz`. Un ancien fastboot peut signaler l'erreur suivante pour `fastboot reboot fastboot`.

```text
$ whereis adb
adb: /home/rockchip/Software/android-sdk-linux/platform-tools/adb
$ adb kill-server
fastboot: usage: unknown reboot target fastboot
```

**3. Les nouvelles suites de test nécessitent aapt2.** Deux erreurs sont indiquées ci-dessous. Localiser aapt, copier SDK `out/host/linux-x86/bin/aapt2` vers `/home/rockchip/Software/sdk_tools/aapt2` sur Ubuntu et exécuter `chmod 775 aapt2`. La source donne également l'extrait de construction ci-dessous, sans son contexte de fermeture complet.

```text
java.io.IOException: Cannot run program "aapt2": error=2, No such file or directory
E/AaptParser: aapt2 dump badging stderr: W/ziparchive(2284292): Unable to open 'badging': No such file or directory
$ which aapt
/home/rockchip/Software/sdk_tools/aapt

prebuilts/sdk/tools/Android.bp
cc_prebuilt_binary {
    name: "aapt2",
    host_supported: true,
    prefer: true,
    target: {
        linux: {
            srcs: ["linux/bin/aapt2"],
        },
        darwin: {
            srcs: ["darwin/bin/aapt2"],
        },
        windows: {
            srcs: ["windows/bin/aapt2.exe"],
        },
    },
```

**4. les périphériques adb ne rapportent aucune permission.** Obtenez le VID/PID avec lsusb, ajoutez les valeurs réelles à une règle udev, reconnectez le câble adb et redemandez. `1f3a:1001` ci-dessous est l'exemple source, pas une valeur universelle.

```text
$ adb devices
List of devices attached
CKP0KUIQQ1 no permissions(missing udev rules? user is in the plugdev group);
see http://developer.android.com/tools/device.html

$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 070: ID 1f3a:1001 Onda (unverified)
## 获取adb设备识别码1f3a:1001
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub

$ sudo vim /etc/udev/rules.d/android.rules
SUBSYSTEM=="usb",ATTRS{idVendor}=="1f3a",ATTRS{idProduct}=="1001",MODE="0666"
## 添加adb设备注意替换1f3a:1001

$ adb devices
List of devices attached
CKP0KUIQQ1 device
```

**5. fastboot devices ne rapporte aucune permission.** Exécuter lsusb en mode fastboot et ajouter son VID/PID; fastboot et adb mode utilisent différents IDs.

```text
$ fastboot devices
no permissions(missing udev rules? user is in the plugdev group); see [......]
Android Fastboot
```

**6. Erreur JNI dans CtsUsesNativeBibliothèqueTest.** Le remède source est une mise à jour JDK utilisant FTP `/GMS-Test-Suite/openjdk-11+28_linux-x64_bin.tar.gz`. Sortie d'erreur et de vérification :

```text
java.lang.RuntimeException: Error: A JNI error has occurred, please check your installation and try again
Exception in thread "main" java.lang.UnsupportedClassVersionError:
com/android/signapk/SignApk has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0

$ java --version
openjdk 11 2018-09-25
OpenJDK Runtime Environment 18.9 (build 11+28)
OpenJDK 64-Bit Server VM 18.9 (build 11+28, mixed mode)
$ whereis java
java: /usr/share/java /home/Rockchip/Software/jdk-11/bin/java
```

**7. Ubuntu épuisement du tas.** La source nécessite au moins 16 GB de RAM hôte et suggère de redémarrer avant de réessayer.

```text
E/CommandScheduler: Java heap space
java.lang.OutOfMemoryError: Java heap space
${JAVA_BINARY} $RDBG_FLAG -Xmx16g -XX:+HeapDumpOnOutOfMemoryError -cp ${JAR_PATH} -DCTS_ROOT=${CTS_ROOT}
```

### 12.3 Environnement d ' essai Docker {#123-docker-test-environment}

Comme alternative à la configuration Ubuntu ci-dessus, obtenir le conteneur Docker de FTP `GMS-Test-Suite/xTS/tools/Docker` pour exécuter des essais.

## 13 essais de certification GMS {#13-gms-certification-tests}

### 13.1 Préparation avant l ' essai {#131-preparation-before-testing}

1. Flashez le DUT comme décrit dans les notes de sortie Rockchip Android SDK.
2. Le premier démarrage avec GMS est plus lent; attendez, sélectionnez United States English dans Setup Wizard, sautez le Wi-Fi initialement, choisissez un fuseau horaire américain, ne vous connectez pas, et atteindre Home.
3. Connectez ensuite Wi-Fi et VPN sur l'appareil et l'hôte Ubuntu ; l'hôte doit se connecter directement, pas par SSR.
4. Ne vous connectez pas au GMS avant le CTS/GTS. L'exception de test unique de l'EEA Go `GtsRegulationComplianceTestCases` nécessite un compte de test de l'EEA et un moteur de recherche non Google tel que DuckDuckGo selon le document de l'EEA.
5. Définir les paramètres → Sécurité → Verrouillage à néant.
6. Avec un clavier physique, activez Langues et entrée → Claviériste physique → Afficher le clavier virtuel.
7. Appuyez sur Paramètres → À propos de tablette (téléphone) → Construisez le numéro à plusieurs reprises pour révéler les options du développeur.
8. Activer les options de développeur → Restez éveillé.
9. Conserver les paramètres → Emplacement activé.
10. Set Display → Sleep à son plus long intervalle et dim l'affichage pour les longs tests.
11. Activer l'affichage → luminosité adaptative (la source est Android 13 obligatoire).
12. Utilisez les ressources de version plus récente android-cts-media-version ; voir §14.
13. Exécutez `source copy_media.sh && source copy_image.sh` à partir du paquet média, ou placez-le sous `/tmp/android-cts-media/android-cts-media-1.4`; Android 11+ a besoin de média-1.5.
14. Avant VTS, vérifier l'étalonnage du capteur. L'étalonnage persiste, mais revérifie après une mise à niveau du firmware. Gardez un niveau de périphérique non calibré et stationnaire; flash vendor_boot-debug.img pour le firmware utilisateur, puis utilisez ces commandes.

```text
$ adb root
adbd is already running as root
$ adb shell
console:/ $ cat /sys/class/sensor_class/accel_calibration
read error ## 未校准
console:/ $ echo 1 > /sys/class/sensor_class/accel_calibration ## 机器水平静止放置
console:/ $
console:/ $ cat /sys/class/sensor_class/accel_calibration
accel calibration: 166, -309, -177 ## 校准成功
```

15. Placez les affichages de portrait physique verticalement et les affichages de paysage horizontalement.
16. Ne pas définir un verrouillage d'écran PIN avant ces tests (`Device must have screen lock disabled`).
17. Confirmer que le SN reste inchangé après le redémarrage; voir §15.4.
18. Répétez cette configuration avant chaque nouveau test.

Note: §13.10 exige séparément un NIP pour certains tests interactifs de vérification CTS; distingue le contexte de test.

### 13.2 Entrez les consoles d'essai {#132-enter-the-test-consoles}

```sh
Rockchip@Rockchip-pc:~/android-cts/tools$ ./cts-tradefed ## CTS测试终端
Rockchip@Rockchip-pc:~/android-vts/tools$ ./vts-tradefed ## VTS测试终端
Rockchip@Rockchip-pc:~/android-gts/tools$ ./gts-tradefed ## GTS测试终端
Rockchip@Rockchip-pc:~/android-sts/tools$ ./sts-tradefed ## STS测试终端
Rockchip@Rockchip-pc:~/android-apts-go/tools$ ./apts-tradefed ## APTS测试终端
```

### 13.3 Essais recalés sur tous les appareils {#133-sharded-testing-across-devices}

La plupart des tests supportent `--shard-count`. La source avertit que la perte de puissance ou une accroche sur un appareil perd tous ses rapports et déforme le nombre de modules. Il suggère des dispositifs de stabilisation, en exécutant un pendant dix minutes et en le déconnectant pour obtenir un rapport complet, puis en réessayant ce rapport sur plusieurs appareils.

```sh
run cts --shard-count 3 -s SN1 -s SN2 -s SN3 ## 3台机器同时跑CTS
```

### 13.4 Exclure un module ou un boîtier {#134-exclude-a-module-or-case}

```sh
run cts --exclude-filter "CtsViewTestCases"
run cts --exclude-filter "CtsViewTestCases android.view.cts.SurfaceViewSyncTests#testEmptySurfaceView"
```

### 13,5 Flash GSI {#135-flash-gsi}

Après avoir confirmé que l'appareil est déverrouillé, entrez fastbootd et flash GSI system.img plus le firmware-construit misc.img; récupération effectue ensuite une remise en service de l'usine. Étape 1: entrer le chargeur de démarrage et déverrouiller; les appareils avec une clé publique AVB nécessitent la documentation de déverrouillage correspondante. Étape 2: Réinitialisez et entrez le démarrage rapide. Étape 3: flash GSI; si l'espace est serré, supprimer le produit, ou les deux product_a/product_b pour A/B ou virtuel A/B. La procédure source ci-dessous n'a pas été exécutée.

```sh
adb reboot bootloader
fastboot oem at-unlock-vboot ## 对于烧写过avb公钥的客户，请参考对应的文档解锁。
fastboot reboot fastboot ## 此时将进入fastbootd
## (可选)对于分区空间紧张的设备，可以先执行本条命令删除product分区后再烧写GSI
fastboot delete-logical-partition product
## 对于使用A/B，虚拟A/B的设备，需要同时删除product_a/product_b
fastboot delete-logical-partition product_a
fastboot delete-logical-partition product_b
fastboot flash system system.img
## 烧misc.img恢复出厂设置(否则机器开机可能卡在加载界面)，misc是固件一起编译出来的
fastboot flash misc misc.img
## VTS测试：GKI固件烧写vendor_boot-debug.img到vendor_boot分区；非GKI固件烧写boot-debug.img到boot分区
fastboot flash vendor_boot vendor_boot-debug.img
## 烧写成功后，重启
fastboot reboot
```

1. DSU (Dynamic System Updates) est une autre option et est décrite comme activée par défaut. Il consomme une mémoire substantielle; la source décourage l'utilisation avec 2G DDR ou moins et se réfère à la documentation Android.
2. VTS a également besoin de boot-debug.img dans le démarrage, ou vendor_boot-debug.img dans vendor_boot pour GKI; garder le périphérique déverrouillé.
3. CTS-ON-GSI n'a pas besoin de ces images de débogage.
4. Utilisez des images officielles de Google GSI commençant par des images de démarrage GKI signées et de version.
5. Si GSI ne démarre pas, clignotez l'image de débogage appropriée et collectez logcat via adb/sérial.

| identificateur de la version source | Télécharger la description |
| --- | --- |
| Aosp-android11-gsi | Android 11 PAB GSI; recherche aosp_arm64-img |
| Aosp-android12-gsi | Android 12 PAB GSI; recherche aosp_arm64-img |
| Aosp-android13-gsi | Android 13 PAB GSI; recherche aosp_arm64-img |
| Aosp-android13-gsi | Android 14 PAB GSI; recherche aosp_arm64-img |

L'Android 14 ligne dit toujours aosp-android13-gsi dans la source ; l'incohérence est conservée plutôt que de deviner une version de téléchargement.

### 13.6 État de verrouillage pour VTS / CTS-ON-GSI {#136-lock-state-for-vts--cts-on-gsi}

- CTS/GTS: utiliser le firmware OEM complet, verrouiller avant de tester avec `fastboot oem at-lock-vboot`.
- CTS-on-GSI: déverrouillage, flash GSI, puis verrouiller pour les essais; la source exempte explicitement Android 13+ de reverrouillage après GSI.
- VTS: déverrouiller, déboot-debug flash et GSI, et rester déverrouillé.

CTS-on-GSI doit utiliser signed- GSI avec un niveau de patch de sécurité au moins aussi élevé que le SDK; sinon, le reblocage empêche le démarrage. Après GSI, Security Patch reflète GSI plutôt que le firmware original. Android 11/12 CTS et CTS-on-GSI doivent être verrouillés comme ci-dessus ou peuvent montrer ces échecs; Android 13+ CTS-ON-GSI ne nécessite pas de verrouillage.

```text
CtsKeystoreTestCases
android.keystore.cts.KeyAttestationTest#testEcAttestation
android.keystore.cts.KeyAttestationTest#testRsaAttestation
android.keystore.cts.KeyAttestationTest#testEcAttestation_DeviceLocked
android.keystore.cts.KeyAttestationTest#testRsaAttestation_DeviceLocked

console:/ $ getprop | grep ro.boot.verifiedbootstate
[ro.boot.verifiedbootstate]: [orange] ## 属性值orange表示机器未锁定
[ro.boot.verifiedbootstate]: [green] ## 属性值green表示机器已锁定
console:/ $ getprop | grep ro.boot.vbmeta.device_state
[ro.boot.vbmeta.device_state]: [unlocked] ## 属性值unlocked表示机器未锁定
[ro.boot.vbmeta.device_state]: [locked] ## 属性值locked表示机器已锁定
```

### 13,7 VTS {#137-vts}

En outre flash signé AOSP system-xxx-signed.img de Google, 3PL ou Rockchip FTP et boot-debug.img. Avec AVB activé, la sortie emballée est sous rockdev/Image-xxx; voir la variante de débogage GKI ci-dessus.

| Emballage d ' essai | Courez | Réessayer | Essai unique |
| --- | --- | --- | --- |
| android-vts-xxx-arm_64.zip | `run vts` | `run retry --retry 0` | `run vts -m module_name -t case_name` |

### 13,8 CTS-ON-GSI {#138-cts-on-gsi}

Flash signé GSI comme ci-dessus. La source distingue le tableau actuel du paquet utilisé pour Android 10 et plus tôt:

| Emballage d ' essai | Courez | Réessayer | Essai unique |
| --- | --- | --- | --- |
| etroïde-cts-xxx-arm_64.zip | `run cts-on-gsi` | `run retry --retry 0` | `run cts-on-gsi -m module_name -t case_name` |

Android 10 et plus:

| Emballage d ' essai | Courez | Réessayer | Essai unique |
| --- | --- | --- | --- |
| android-vts-xxx-arm_64.zip | `run cts-on-gsi` | `run retry --retry 0` | `run cts-on-gsi -m module_name -t case_name` |

### 13,9 CTS {#139-cts}

Utiliser le firmware complet de l'utilisateur configuré comme ci-dessus.

| Emballage d ' essai | Courez | Réessayer | Essai unique |
| --- | --- | --- | --- |
| etroïde-cts-_xxx-linux_x86-arm.zip | `run cts` | `run retry --retry 0` | `run cts -m module_name -t case_name` |

### 13.10 Vérification CTS {#1310-cts-verifier}

Utiliser le firmware complet de l'utilisateur configuré ci-dessus. Le paquet `android-cts-verifier-xx_xx-linux_x86-arm.zip` utilise l'exécution manuelle, la réessayer et les tests uniques. Appliquer les mesures suivantes dans l'ordre, en observant chaque condition de version:

1. Avant l'installation:

```sh
adb shell settings put global hidden_api_policy 1
```

2. Puis installer avec cette commande :

```sh
adb install -r -g CtsVerifier.apk
```

3. Android 10+:

```sh
adb shell appops set com.android.cts.verifier android:read_device_identifiers allow
```

4. Android 11+:

```sh
adb shell appops set com.android.cts.verifier MANAGE_EXTERNAL_STORAGE 0
```

5. Android 13+:

```sh
adb shell am compat enable ALLOW_TEST_API_ACCESS com.android.cts.verifier
```

6. Android 14+:

```sh
adb shell appops set com.android.cts.verifier TURN_SCREEN_ON 0
```

7. Réglez correctement l'heure du système.
8. Pour CTS-Verifier, définissez un code PIN dans Setup Wizard après programmation; sinon Notification Auditeur Test peut échouer parce qu'une entrée est manquante.
9. Rapports : `/storage/emulated/0/VerifierReports/`.

Les tests de panneau de contrôle nécessitent également un NIP au préalable.

### 13.11 STM {#1311-gts}

Utiliser le firmware utilisateur entièrement configuré. Connectez le Wi-Fi VPN dans l'assistant de configuration sans vous connecter à Google. Vérifier l'environnement hôte et la clé GTS avec `echo $APE_API_KEY`. Obtenez key.json de 3PL et définissez sa variable d'environnement. La source couvre les défaillances d'authentification des comptes de service et l'enregistrement des listes de permis par EDI.

```text
$ vi .bashrc
export APE_API_KEY=/path/to/key.json ## 注意替换/path/to
Test failed due to failed service account authentication, please ensure service account key is installed and try again.

run gts -m GtsEdiHostTestCases
This device isn't Play Protect certified
Test failed due to unrecognized service account for this product, please submit an initial GTS report for this product with full EDI (run gts -m GtsEdiHostTestCases) at https://partner.android.com/approvals/upload-report and try again.
```

Envoyez ce rapport de module (exemple de source `android-gts/results/2023.01.01_01.01.01.zip`) à 3PL pour le téléchargement sur Google et EDI licencielisting. Aucune soumission n'a été faite ici.

| Emballage d ' essai | Courez | Réessayer | Essai unique |
| --- | --- | --- | --- |
| android-gts-xx.zip | `run gts` | `run retry --retry 0` | `run gts -m module_name -t case_name` |

Un périphérique sans clé d'attestation peut le montrer après avoir connecté VPN Wi-Fi dans l'assistant :

```text
E/DynamiteLoaderV2Impl( 4625): gzh: Can't load code for GoogleCertificates.apk
E/GoogleCertificates( 4625): Failed to get Google certificates from remote
E/GoogleCertificates( 4625): amh: Remote load failed. No local fallback found.
D/AndroidRuntime( 4813): Shutting down VM
E/AndroidRuntime( 4813): FATAL EXCEPTION: main
E/AndroidRuntime( 4813): Process: com.google.android.apps.restore, PID: 4813
E/AndroidRuntime( 4813): java.lang.SecurityException: GoogleCertificatesRslt: module init: Remote load failed. No local fallback found. (go/gsrlt)
```

### 13.12 Vérification GTS {#1312-gts-verifier}

La source dit Android 14+ ne teste plus GTS-Verifier; voir [GTS-Verifier](https://docs.partner.android.com/gms/testing/gts/gts-verifier?hl=en).

### 13.13 Interactive des SGT {#1313-gts-interactive}

La source décrit cette exigence Android 13+ comme remplaçant les tests manuels de vérification GTS; suivez les instructions sur l'appareil.

| Emballage d ' essai | Courez | Réessayer | Essai unique |
| --- | --- | --- | --- |
| android-gts-xx.zip | `run gts-interactive` | `run retry --retry 0` | `run gts-interactive -m module_name -t case_name` |

### 13.14 STS {#1314-sts}

Utiliser le firmware userdebug entièrement configuré. Pour les échecs, voir le guide de sécurité SDK Android. La source donne `sts` comme mot de passe STS ZIP. Trouver les correctifs pertinents dans le [Bulletin de sécurité Android](https://source.android.com/docs/security/bulletin/asb-overview).

| Emballage d ' essai | Courez | Réessayer | Essai unique |
| --- | --- | --- | --- |
| android-sts-xx.zip | `sts-dynamic-full` | `run retry --retry 0` | `run sts -m module_name -t case_name` |

### 13.15 Essai de performance des GOATS {#1315-goats-performance-test}

Utiliser le firmware userdebug entièrement configuré. Compilez le noyau avec Clang et appliquez ce patch source. Son en-tête de licence de code est conservé.

```diff
diff --git a/drivers/video/rockchip/rga2/Kconfig b/drivers/video/rockchip/rga2/Kconfig
index efc1ef6..3458051 100644
--- a/drivers/video/rockchip/rga2/Kconfig
+++ b/drivers/video/rockchip/rga2/Kconfig
@@ -1,5 +1,5 @@
 # SPDX-License-Identifier: GPL-2.0
-menu "RGA2"
+menu "RGA2G"
 depends on ARCH_ROCKCHIP
 config ROCKCHIP_RGA2
```

### 13.16 APTS {#1316-apts}

Utilisez le firmware complet debug utilisateur. Android 12+ Go les appareils utilisent les nouveaux tests de performance APTS au lieu de GOATS. Fournir l'empreinte correspondante de l'utilisateur-firmware; réessayer est non pris en charge. L'empreinte digitale source se termine par `user/release`, conservé sans ajouter de texte.

| Forfait | Commande d'essai | Essai unique |
| --- | --- | --- |
| android-aptes-go.zip | `run test/approval-go --fingerprint-swap google/wembley/wembley:12/SP1A.210712.001/7539480:user/release` | `run test/approval-go --test-case app-start-cold-3p` |

### 13.17 BTS {#1317-bts}

La source enregistre les BTS Android (Suite de test de construction) comme requis pour les appareils certifiés de 2018-04-01; voir le [document de partenariat](https://support.google.com/androidpartners_gms/answer/9027630?hl=en). Ne pas télécharger le paqueté update.img, que Google ne peut pas analyser; consultez 3PL pour le processus. Mettez ces images dans un répertoire nommé d'après l'empreinte digitale, remplacez `:` et `/` par `~`, puis ZIP.

```text
rockchip~rk3326_qgo~rk3326_qgo~10~QD1A.190821.014.C2~201911~user~release-keys$ ls
boot-debug.img boot.img dtbo.img misc.img recovery.img super.img vbmeta.img
```

Le firmware Virtual-A/B GMS n'a pas de recovery.img. GKI a également besoin de vendor_boot.img et init_boot.img, remplaçant boot-debug.img par vendor_boot-debug.img.

La source signale les produits rejetés pour les PHA (applications nuisibles) détectés par BTS malgré l'exécution des tests GMS. Il suggère des vérifications Google Play préalables des applications préinstallées, coordonnées avec 3PL/TAM. Aucune application ou firmware n'a été téléchargée ici.

## 14 Essais locaux de conditionnement des médias {#14-local-media-package-tests}

### 14.1 Médias locaux du CTS {#141-cts-local-media}

Les médias locaux évitent les problèmes de réseau et les retards de démarrage vidéo. Obtenez-le en suivant les instructions de Google ou de FTP `GMS-Test-Suite/xTS/CTS_local_media_package`.

1. Télécharger les médias 1.5 et le package média en ligne.
2. Poussez les médias en ligne-test sur le périphérique sdcard.
3. Extraire le support 1.5 vers Ubuntu `/tmp/android-cts-media/android-cts-media-1.5`.
4. Utilisez la commande de test unique ci-dessous avec le chemin réel. Le chemin d'extraction de la source diffère de son chemin de commande; les deux sont conservés et doivent être rapprochés avant utilisation.

```sh
$ adb push CtsMediaTestCases /sdcard/
run cts -m CtsMediaTestCases \
--module-arg CtsMediaTestCases:config-url:https://storage.googleapis.com/cts_media/DynamicConfig_local.json \
--module-arg CtsMediaTestCases:local-media-path:/tmp/android-cts-media-1.5
```

### 14.2 Médias locaux du GTS {#142-gts-local-media}

Cela évite également les problèmes de réseau et les retards de démarrage vidéo. Obtenez-le via les instructions Google ou FTP `GMS-Test-Suite/xTS/GTS_local_media_package`.

1. Télécharger GtsExoPlayerTestCases, GtsYouTubeTestCases et GtsMediaTestCases.
2. Poussez les médias locaux sur sdcard.
3. Exécutez la commande complète ci-dessous.
4. Pour un seul test, remplacez le nom du module; l'exemple source est WvtsDeviceTestCases.

```sh
$ adb push gts test wvmedia /sdcard/
run gts \
--module-arg GtsExoPlayerTestCases:config-url:https://storage.googleapis.com/exoplayer-test-media-1/gen-4/dynamic-config-sdcard-1.0.json \
--module-arg "GtsYouTubeTestCases:skip-media-download:true" \
--module-arg "GtsYouTubeTestCases:instrumentation-arg:media-path:=/sdcard/test" \
--module-arg "GtsMediaTestCases:instrumentation-arg:media-path:=file:///sdcard/wvmedia"

run gts -m WvtsDeviceTestCases \
--module-arg WvtsDeviceTestCases:config-url:https://storage.googleapis.com/exoplayer-test-media-1/gen-4/dynamic-config-sdcard-1.0.json \
--module-arg "WvtsDeviceTestCases:instrumentation-arg:media-path:=file:///sdcard/wvmedia"
```

Défauts courants des tests de source avec les médias locaux:

```text
WvtsDeviceTestCases
com.google.android.wvts.WidevineH264PlaybackTests#testL3WithUHD60
com.google.android.wvts.WidevineH264PlaybackTests#testClearWithUHD60
com.google.android.wvts.WidevineVP9WebMPlaybackTests#testVP9WebMCencSuperFramesL3WithUHD30
com.google.android.wvts.WidevineVP9WebMPlaybackTests#testVP9WebMProfile210bitCencSuperFramesL3With1080P30
com.google.android.wvts.WidevineVP9WebMPlaybackTests#testVP9WebMCencSubSampleL3WithUHD60
```

Référence de source pour les §12–14 (Les pages partenaires peuvent exiger un compte autorisé):

- [Écran de choix de l'EEE](https://docs.partner.android.com/gms/policies/restricted/eea-builds?hl=en#choice-screen)
- [Android 11 GSI](https://ci.android.com/builds/branches/aosp-android11-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [Android 12 GSI](https://ci.android.com/builds/branches/aosp-android12-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [Android 13 GSI](https://ci.android.com/builds/branches/aosp-android13-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [Android 14 GSI](https://ci.android.com/builds/branches/aosp-android14-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [VTS / Treble](https://docs.partner.android.com/gms/testing/vts/treble-compliance?hl=en#sample-test-flor-without-dsu)
- [Configuration du vérificateur CTS](https://source.android.com/docs/compatibility/cts/verifier?authuser=2#setup)
- [Partenaire construit](https://partner.android.com/approvals/builds?a=1991659975&pli=1)
- [Configuration des médias locaux CTS](https://source.android.com/docs/compatibility/cts/run-locally#sd-setup)
- [CTS médias 1.5](https://dl.google.com/dl/android/cts/android-cts-media-1.5.zip)
- [CtsMediaTestCas](https://storage.googleapis.com/cts_media/CtsMediaTestCases.zip)
- [Essais des médias GTS](https://docs.partner.android.com/gms/testing/gts/running-gts?hl=en#run-media-tests)
- [GtsExoPlayerTestCas media](https://storage.googleapis.com/exoplayer-test-media-1/gen-4/exoplayer-gts-media.zip)
- [GtsYouTubeTestCas media](https://storage.googleapis.com/youtube-test-media/gts/GtsYouTubeTestCases-media-1.2.zip)
- [GtsMediaTestCas media](https://storage.googleapis.com/gts_media/wvmedia-gts-media.zip)

L'hyperlien source DSU est mal formé: `http://https//source.android.com/devices/tech/ota/dynamic-system-updates`. Il est conservé comme texte plutôt qu'un lien cliquable. L'étiquette de table GSI Android 14 dit android13, alors que les cibles PDF hyperlien android14; les deux sont explicitement distingués.

## 15 Personnalisation des produits {#15-product-customization}

### 15.1 Mettre à jour le paquet GMS {#151-update-the-gms-bundle}

La source décompacte le paquet, supprime les APKs correspondants, ajoute les APKs au contrôle de la version, puis inspecte les modifications locales pour comparaison manuelle et intégration. Son commentaire appelle la suppression de `*x86*apk` --Enlèvement des applications 32 bits ; ce modèle de nom de fichier ne doit pas être supposé pour sélectionner chaque application 32 bits. La commande et le commentaire originaux sont conservés pour vérification.

```sh
Android_SDK$ unzip -o gms-oem-U-14-202403.zip -d vendor/
Android_SDK/vendor/partner_gms$ find . -name "*x86*apk" | xargs rm -rf ## 删除32Bit应用
Android_SDK/vendor/partner_gms$ find . -name "*.apk" | xargs git add
Android_SDK/vendor/partner_gms$ git status ./ ## 查到本地修改差异，手动比对再合入
```

### 15.2 Configuration du système d ' inspection {#152-inspect-system-configuration}

L'outil FTP `/GMS-Test-Suite/xTS/tools/OverlayTools.apk` affiche les paramètres du système et de l'application; sélectionnez le type de données approprié.

```sh
am start -n cn.jcassistant.overlaytools/.MainActivity --es pkg android --es cfg config_automatic_brightness_available
```

### 15.3 Lire la version RKSDK {#153-read-the-rksdk-version}

Lire la propriété :

```sh
getprop | grep ro.rksdk.version
```

```text
device/rockchip/common/device.mk:
ro.rksdk.version=ANDROID$(PLATFORM_VERSION)_RKR5
```

### 15.4 Règles de nommage des numéros de série des appareils {#154-device-serial-number-naming-rules}

Entrez le mode bootloader pour programmer le SN. L'outil SDK est `RKTools/windows/RKDevInfoWriteTool-1.3.0.7z`. La source exige une lettre initiale, ASCII 7 bits, une limite de longueur de Rockchip de 6 à 14 octets et le motif `^[A-Za-z0-9]+$`, à l'exclusion des symboles tels que `.` et `_`. Le modèle lui-même permet également un chiffre de premier plan, et la longueur du tampon source est de 33; ces différences par rapport à la prose sont conservées. La taille du tampon ne doit pas être interprétée comme la longueur autorisée du SN.

```text
hardware/rockchip/drmservice/Android.mk:
# Verify sn with pattern "^[A-Za-z0-9]+$"
ifeq ($(BUILD_WITH_GOOGLE_MARKET), true)
LOCAL_CFLAGS += -DENABLE_SN_VERIFY
endif

hardware/rockchip/drmservice/drmservice.c:
#define SERIALNO_PATTERN "^[A-Za-z0-9]+$"
#define SERIALNO_BUF_LEN 33

CtsAppSecurityHostTestCases
android.appsecurity.cts.AccessSerialNumberTest#testGetSerialReturnsExpectedFormat
CtsUsbTests
com.android.cts.usb.TestUsbTest#testUsbSerialReadOnDeviceMatches
```

### 15.5 Changer le niveau de l'API système {#155-change-the-system-api-level}

Lisez le niveau actuel de l'API, puis utilisez les paramètres ci-dessous pour le modifier. La source indique que les plateformes de Rockchip Android 14+ ajoutent GRF et nécessitent `BOARD_SHIPPING_API_LEVEL`; sinon le test listé échoue.

```sh
getprop | grep first_api_level
```

```text
device/rockchip/rk3588/rk3588_t/rk3588_t.mk:
PRODUCT_SHIPPING_API_LEVEL := 34

build/make/core/main.mk:
ifdef PRODUCT_SHIPPING_API_LEVEL
ADDITIONAL_VENDOR_PROPERTIES += ro.product.first_api_level=$(PRODUCT_SHIPPING_API_LEVEL)
endif

device/rockchip/rk3588/BoardConfig.mk:
BOARD_SHIPPING_API_LEVEL := 34

build/make/core/main.mk:
ifdef BOARD_SHIPPING_API_LEVEL
ADDITIONAL_VENDOR_PROPERTIES += ro.board.first_api_level=$(BOARD_SHIPPING_API_LEVEL)
endif

GtsOsTestCases
com.google.android.os.gts.GoogleRequirementFreezeTest#testChipsetInfo
```

### 15.6 Système de correspondance dpi et aap {#156-match-system-dpi-and-aapt}

Un décalage entre `ro.sf.lcd_density` et `PRODUCT_AAPT_PREF_CONFIG` provoque la défaillance ci-dessous; ils doivent accepter et respecter la norme Google référencée par la source. Calculez le dpi idéal à partir de la taille de l'écran physique et de la résolution de `wm size`, puis consultez la cartographie standard dpi/aaap. Pour un calcul de 200 dpi, la source choisit le 213 dpi (tvdpi) qui doit également apparaître dans `PRODUCT_AAPT_CONFIG`.

```text
CtsThemeHostTestCases
android.theme.cts.ThemeHostTest#testThemes
FAILURE: junit.framework.AssertionFailedError: 36 failures in theme test

device/rockchip/rk3588/rk3588_t/rk3588_t.mk:
PRODUCT_PROPERTY_OVERRIDES += ro.sf.lcd_density=213
PRODUCT_AAPT_PREF_CONFIG := tvdpi

device/rockchip/common/device.mk:
PRODUCT_AAPT_CONFIG ?= normal large xlarge hdpi tvdpi xhdpi xxhdpi
```

### 15.7 Changement de base clientid {#157-change-clientidbase}

Définir `ro.com.google.clientidbase` selon vos propres identifiants MADA/EDLA; n'utilisez pas `android-rockchip` de Rockchip. Cette valeur ci-dessous n'est que l'exemple source. Le résultat de la compilation est `out/target/product/rk3588s_t/system/build.prop`.

```text
Android_SDK/vendor/rockchip/common$ git diff gms/gms.prop
+ro.com.google.clientidbase=android-rockchip

device/rockchip/common/modules/gms.mk:
ifeq ($(strip $(BUILD_WITH_GOOGLE_MARKET)), true)
......
$(warning Please set client id with your own MADA ID!)
TARGET_SYSTEM_PROP += vendor/rockchip/common/gms/gms.prop
```

### 15.8 Changer de produit.*** propriétés {#158-change-roproduct-properties}

```text
[ro.product.brand]: [rockchip]
[ro.product.device]: [rk3588_t]
[ro.product.manufacturer]: [rockchip]
[ro.product.model]: [rk3588_t]
[ro.product.name]: [rk3588_t]

build/make/core/product.mk:
_product_single_value_vars += \
    PRODUCT_SYSTEM_NAME \
    PRODUCT_SYSTEM_MODEL \
    PRODUCT_SYSTEM_DEVICE \
    PRODUCT_SYSTEM_BRAND \
    PRODUCT_SYSTEM_MANUFACTURER \

build/make/core/sysprop.mk:
$(if $(filter system,$(1)),\
    echo "ro.product.$(1).brand=$(PRODUCT_SYSTEM_BRAND)" >> $(2);\
    echo "ro.product.$(1).device=$(PRODUCT_SYSTEM_DEVICE)" >> $(2);\
    echo "ro.product.$(1).manufacturer=$(PRODUCT_SYSTEM_MANUFACTURER)" >> $(2);\
    echo "ro.product.$(1).model=$(PRODUCT_SYSTEM_MODEL)" >> $(2);\
    echo "ro.product.$(1).name=$(PRODUCT_SYSTEM_NAME)" >> $(2);\
,\
    echo "ro.product.$(1).brand=$(PRODUCT_BRAND)" >> $(2);\
    echo "ro.product.$(1).device=$(TARGET_DEVICE)" >> $(2);\
    echo "ro.product.$(1).manufacturer=$(PRODUCT_MANUFACTURER)" >> $(2);\
    echo "ro.product.$(1).model=$(PRODUCT_MODEL)" >> $(2);\
    echo "ro.product.$(1).name=$(TARGET_PRODUCT)" >> $(2);\ ## 工程lunch选项结果

build/make/core/product_config.mk:
TARGET_DEVICE := $(PRODUCT_DEVICE) ## 工程lunch选项结果
ifndef PRODUCT_SYSTEM_NAME
PRODUCT_SYSTEM_NAME := $(PRODUCT_NAME)
endif
ifndef PRODUCT_SYSTEM_DEVICE
PRODUCT_SYSTEM_DEVICE := $(PRODUCT_DEVICE)
endif
ifndef PRODUCT_SYSTEM_BRAND
PRODUCT_SYSTEM_BRAND := $(PRODUCT_BRAND)
endif
ifndef PRODUCT_SYSTEM_MODEL
PRODUCT_SYSTEM_MODEL := $(PRODUCT_MODEL)
endif
ifndef PRODUCT_SYSTEM_MANUFACTURER
PRODUCT_SYSTEM_MANUFACTURER := $(PRODUCT_MANUFACTURER)
endif

device/rockchip/rk3588/rk3588_t/rk3588_t.mk:
PRODUCT_NAME := rk3588_t
PRODUCT_DEVICE := rk3588_t
PRODUCT_BRAND := rockchip ## 修改PRODUCT_BRAND值
PRODUCT_MODEL := rk3588_t
PRODUCT_MANUFACTURER := rockchip

out/target/product/rk3588s_t/system/build.prop
out/target/product/rk3588s_t/vendor/build.prop
```

Les deux derniers chemins sont les sorties de construction. Ce sont des extraits de configuration source avec contexte omis et des continuations/observations originales, pas un Makefile complet autonome.

### 15.9 Changer l'empreinte digitale de la construction {#159-change-the-build-fingerprint}

```text
build/make/core/sysprop.mk:
ifeq (,$(strip $(BUILD_FINGERPRINT)))
ifdef ROCKCHIP_BUILD_NUMBER
BF_BUILD_NUMBER := $(ROCKCHIP_BUILD_NUMBER)
else
ifeq ($(strip $(HAS_BUILD_NUMBER)),false)
BF_BUILD_NUMBER := $(BUILD_USERNAME)$$($(DATE_FROM_FILE) +%m%d%H%M)
else
BF_BUILD_NUMBER := $(file <$(BUILD_NUMBER_FILE))
endif
endif
BUILD_FINGERPRINT := $(PRODUCT_BRAND)/$(TARGET_PRODUCT)/$(TARGET_DEVICE):$(PLATFORM_VERSION)/$(BUILD_ID)/$(BF_BUILD_NUMBER):$(TARGET_BUILD_VARIANT)/$(BUILD_VERSION_TAGS)
endif
```

Pour modifier les champs d'empreintes digitales, modifiez leurs macros aux emplacements ci-dessous. `TARGET_PRODUCT` et `TARGET_BUILD_VARIANT` proviennent de `lunch <product_name>-<build_variant>`.

```text
device/rockchip/rk3588/rk3588_t/rk3588_t.mk: PRODUCT_BRAND := rockchip
build/make/envsetup.sh: TARGET_PRODUCT=$product \
build/make/core/product_config.mk: TARGET_DEVICE := $(PRODUCT_DEVICE)
device/rockchip/rk3588/rk3588_t/rk3588_t.mk: PRODUCT_DEVICE := rk3588_t
build/make/core/version_util.mk: PLATFORM_VERSION := $(PLATFORM_VERSION_LAST_STABLE)
build/make/core/version_defaults.mk: PLATFORM_VERSION_LAST_STABLE := 13
build/make/core/build_id.mk: BUILD_ID=TQ3C.230805.001.B2
build/make/envsetup.sh: TARGET_BUILD_VARIANT=$variant \

```

La source nécessite une empreinte digitale unique pour un produit certifié GMS/EDLA, inchangée après la certification. Il spécifie ASCII 7 bits, pas d'espaces, et aucun pointage dans le premier champ `PRODUCT_BRAND` ; sinon Play Store ne reconnaît pas. Son exemple d'échec suit.

```text
CtsOsTestCases
android.os.cts.BuildVersionTest#testBuildFingerprint
Rockchip_Worship_Player/rk3399_t/rk3399_t:13/TQ2B.230505.005.A1/202303:user/release-keys
junit.framework.ComparisonFailure: expected:<Rockchip[ Worship ]Player> but was:<Rockchip[_Worship_]Player>
PRODUCT_BRAND := Rockchip_Worship_Player
```

### 15.10 Modifier le système de fichiers de données {#1510-change-the-data-filesystem}

La source dit que GMS/EDLA ne supporte pas ext4 et nécessite des f2fs chiffrés pour les données utilisateur. Pour Android 14 avec noyau-5.15 ou plus tard, il nécessite également f2fs pour /metadata et /data (userdata). Ces énoncés conservent la portée de la version source et ne donnent pas de règles de certification actuelles pour chaque version Android. Vérifiez avec :

```sh
$ adb shell cat vendor/etc/fstab.rk30board | grep userdata
```

```text
CtsSecurityHostTestCases
android.security.cts.MetadataEncryptionTest#testMetadataEncryptionIsEnabled
java.lang.AssertionError: Metadata encryption must be enabled
```

Résolution : les données utilisateur doivent porter des drapeaux de chiffrement ; la source indique que la configuration par défaut de f2fs est déjà cryptée. Les drapeaux suivent.

```text
fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,checkpoint=fs
```

- `fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized` : algorithmes de chiffrement et optimisation.
- `keydirectory=/metadata/vold/metadata_encryption`: répertoire de fichiers de clés.
- `checkpoint=fs`: UDC (User Data Checkpoint), supportant le retour des données-partition.

Si le démarrage échoue après avoir activé virtuel A/B, gardez les paramètres du système de fichiers utilisateurs cohérents. Registre des sources :

```text
DEBUG: Cmdline: /system/bin/credstore /data/misc/credstore
DEBUG: pid: 720, tid: 720, name: credstore >>> /system/bin/credstore <<<
DEBUG: uid: 1076
DEBUG: tagged_addr_ctrl: 0000000000000001 (PR_TAGGED_ADDR_ENABLE)
DEBUG: signal 6 (SIGABRT), code -1 (SI_QUEUE), fault addr --------
DEBUG: Abort message: 'Check failed: chdir(data_dir.c_str()) != -1 chdir: /data/misc/credstore: No such file or directory' 
```

La source exige que les trois emplacements conviennent (tous les f2fs ou tous les ext4). Sa mention ext4 concerne le diagnostic de démarrage et n'est pas la même revendication que l'exigence de certification ci-dessus; l'exemple de certification reste f2fs.

```text
device/rockchip/rk3588/device.mk:
BOARD_USERDATAIMAGE_FILE_SYSTEM_TYPE := f2fs

device/rockchip/rk3588/rk3588_t/recovery.fstab_AB:
/dev/block/by-name/userdata /data f2fs defaults defaults

device/rockchip/common/scripts/fstab_tools/fstab.in:
/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
```

### 15.11 Configurez la caméra USB comme avant ou arrière {#1511-configure-usb-camera-as-front-or-back}

Utilisez FRONT pour une caméra frontale et BACK pour une caméra arrière. Patch source:

```diff
Android_SDK/hardware/interfaces/camera$ git diff device/3.4/default/ExternalCameraDevice.cpp
- const uint8_t facing = ANDROID_LENS_FACING_EXTERNAL;
+ const uint8_t facing = ANDROID_LENS_FACING_FRONT; ## 后摄配置ANDROID_LENS_FACING_BACK
UPDATE(ANDROID_LENS_FACING, &facing, 1);
```

### 15.12 Configurez USB Mic comme un microphone interne {#1512-configure-usb-mic-as-an-internal-microphone}

L'appareil doit être muni d'un microphone interne ou USB. Si USB Mic est le seul microphone, la source l'exige pour être configuré comme interne. Cette section ne fournit aucune autre commande.

### 15.13 Patches pour dispositifs sans batterie {#1513-patches-for-batteryless-devices}

Les appareils EDLA n'ont souvent pas de batterie. La source nécessite `/GMS-Test-Suite/Exp+/batteryless.diff` et des références Support des appareils sans batterie. Après avoir appliqué le patch et compilé le noyau, remplacer le module pour le firmware GKI:

```sh
mv kernel-5.10/drivers/power/supply/test_power.ko mkcombinedroot/vendor_ramdisk/lib/modules/test_power.ko
```

```text
CtsStatsdAtomHostTestCases
android.cts.statsdatom.statsd.HostAtomTests#testFullBatteryCapacity
FAILURE: expected to be greater than: 0 but was: 0
```

Résolution de la source : faire `/sys/class/power_supply/***battery/charge_full` supérieur à 0, décrit comme étant le réglage `battery_present=0`. Ceci nécessite une réconciliation avec le patch ci-dessous, qui définit CHARGE_FULL à 0; les deux sont conservés.

```text
CtsStatsdAtomHostTestCases
android.cts.statsdatom.statsd.HostAtomTests#testRemainingBatteryCapacity
FAILURE: expected to be greater than: 0 but was: 0
```

Assurez-vous que `/sys/class/power_supply/test_battery/charge_counter` est supérieur à 0.

```text
VtsHalHealthV2_1TargetTest
PerInstance/HealthHidlTest#getHealthInfo_2_1/0_default
Expected: ((long)value.batteryFullChargeDesignCapacityUah) > (((long)100 * 1000)), actual: 100 vs 100000
batteryFullChargeDesignCapacityUah should be greater than 100 mAh, or 0 if unknown

Android_SDK/kernel-5.10/drivers/power/supply$ git diff test_power.c
-static int battery_status = POWER_SUPPLY_STATUS_DISCHARGING;
+static int battery_status = POWER_SUPPLY_STATUS_UNKNOWN;
 static int battery_health = POWER_SUPPLY_HEALTH_GOOD;
-static int battery_present = 1; /* true */
+static int battery_present = 0; /* true */
 case POWER_SUPPLY_PROP_CHARGE_FULL_DESIGN:
 case POWER_SUPPLY_PROP_CHARGE_FULL:
- val->intval = 100;
+ val->intval = 0;
```

La source énumère ensuite les échecs liés aux tests de santé AIDL ci-dessous sans patch supplémentaire distinct. Son dump objet hexadécimal est déjà incomplet; le texte visible est conservé.

```text
VtsHalHealthTargetTest
Health/HealthAidl#getChargeCounterUah/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:170: Failure
Value of: value
Expected: is >= 0
Actual: -1000

Health/HealthAidl#getHealthInfo/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:413: Failure
Value of: value
Expected: is valid health info
Actual: 200-byte object <01-01 00-00 A0-25 26-00 40-4B 4C-00 03-00 00-00 02-00 00-00 01-00 00-00

Health/BatteryTest#ConnectedAgainstStatusFromHal/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:592: Failure
Value of: SucceedOnce(gBatteryTestTimeout, testOnce)
Actual: false (BatteryStatus is DISCHARGING and power source is connected: ac=1, usb=1, wireless=0)
Expected: true
You may want to try again later when battery_status becomes stable.

Health/BatteryTest#ConnectedAgainstStatusInHealthInfo/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:604: Failure
Value of: SucceedOnce(gBatteryTestTimeout, testOnce)
Actual: false (BatteryStatus is DISCHARGING and power source is connected: ac=1, usb=1, wireless=0)
Expected: true
You may want to try again later when getHealthInfo becomes stable.
```

### 15.14 Mettre à jour les scripts de signature du firmware et de l'apex {#1514-update-firmware-and-apex-signing-scripts}

Rockchip fournit des scripts à `/GMS-Test-Suite/xTS/tools/gms_certificate_tools.zip`. Définissez PLATFORM_VERSION à la version Android actuelle ; la source dit d'appuyer sur Entrée lorsque demandé avec `Enter password for`. La procédure source est reproduite seulement; aucune clé n'est générée ou remplacée.

```text
Android_SDK/vendor$ unzip gms_certificate_tools.zip
Android_SDK/vendor$ cd gms_tools/
Android_SDK/vendor/gms_tools$ export PLATFORM_VERSION=14 ## 根据实际Android版本配置
Android_SDK/vendor/gms_tools$ ./apex_sig_gen.sh ## 提示输入密码"Enter password for"时直接Enter键
Android_SDK/vendor/gms_tools$ ./firmware_sig_gen.sh ## 提示输入密码"Enter password for"时直接Enter键

GtsApexSignatureVerificationTest
android.appsecurity.cts.ApexSignatureVerificationTest#testApexPubKeyIsNotWellKnownKey
GtsPackageSignatureTest
android.security.cts.PackageSignatureTest#testPackageSignatures
GtsPermissionTestCases
com.google.android.permission.gts.DefaultPermissionGrantPolicyTest#testDefaultGrantsWithRemoteExceptions
```

Liens référencés dans ce chapitre source (les documents de partenaires peuvent nécessiter un compte autorisé):

- §15.4: [Android 13 CDD](https://source.android.com/docs/compatibility/13/android-13-cdd#32_soft_api_compatibility)
- §15.5: [Prescriptions relatives aux Android/GRF](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=3#updates_in_android_requirements_release)
- §15.6: [calculateur DPI](https://ppi.ihei5.com/)
- §15.6: [Android 12 CDD dpi/aap](https://source.android.com/docs/compatibility/12/android-12-cdd#37_runtime_compatibility)
- §15.9: [empreinte digitale de la MGS](https://docs.partner.android.com/gms/building/integrating/gms-build#creating)
- §15.10: [Exigences de partition Android 14](https://docs.partner.android.com/gms/policies/vsr/vsr-14#device-partition-requirements)
- §15.13: [Supporter les dispositifs sans batterie](https://source.android.com/docs/core/power/batteryless)

## 16 Questions communes d'essai {#16-common-test-issues}

### Erreur de protobuf 16.1 {#161-protobuf-error}

Journal des erreurs & #160;:

```text
java.lang.NoSuchMethodError: 'com.google.protobuf.Parser
com.android.os.StatsLog$ConfigMetricsReportList.parser()'
at
android.media.mediaparser.cts.MediaParserHostSideTest.getAndClearReportList(MediaParserHostSideTest.java:294)
at
android.media.mediaparser.cts.MediaParserHostSideTest.setUp(MediaParserHostSideTest.java:79)
at junit.framework.TestCase.runBare(TestCase.java:140)
```

Solution : la configuration du terminal peut se propager au serveur sur SSH. Vérifiez cette variable d'environnement :

```text
env | grep LC_ALL
```

Si présent, désactivez-le et entrez à nouveau le paquet xTS, par exemple :

```text
unset LC_ALL
./cts-tradefed
```

### 16.2 De nombreux modules VTS ne fonctionnent pas {#162-many-vts-modules-do-not-run}

Journal des erreurs & #160;:

```text
xxx.config syntax error: unexpected 'newline'
```

Les permissions critiquables ou le formatage Windows peuvent changer les terminaisons de ligne. Tester directement sur Ubuntu, pas sur WSL ou une machine virtuelle. Extraire le paquet en utilisant unzip sur Ubuntu; ne pas le modifier, y compris les modifications de permission chmod 777.

### 16.3 Wizard Wi-Fi de configuration ne peut pas toujours être ignoré {#163-setup-wizard-wi-fi-cannot-always-be-skipped}

Cause de mauvaise performance; la source fournit ce patch:

```text
patch/frameworks/base/increase_waiting_time_for_setup_wizard.diff
```

### 16.4 Certification non affichée après l ' homologation {#164-certification-not-displayed-after-approval}

Vérifiez Play Store → Paramètres → À propos → Play Protégez la certification. Les causes typiques sont les clés programmées manquantes ou un périphérique déverrouillé. La valeur par défaut est déverrouillée pour le développement. Appliquer le patch avant la production afin d'écrire la clé d'attestation verrouille également l'appareil.

```text
RKDocs/android/patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

### 16.5 Lumière ambiante et luminosité adaptative {#165-ambient-light-and-adaptive-brightness}

Intégrez Turbo.apk et TurboOverlay.apk ensemble ou omettez les deux. Si omis, supprimer TURBO_PRELOAD avec le diff ci-dessous.

```text
CtsDisplayTestCases
android.display.cts.BrightnessTest#testGetDefaultCurve
CtsDisplayTestCases
android.display.cts.BrightnessTest#testSetAndGetPerDisplay
java.lang.AssertionError: Failed to fetch first slider event. Is the
ambient brightness sensor working?
GtsFeaturesTestCases
com.google.android.features.gts.GoogleFeaturesTest#testFeatureTurboPreload
Device Health Services was missing but the
"com.google.android.feature.TURBO_PRELOAD" feature was found.
expected to be false
Device Health Services was found but the
"com.google.android.feature.TURBO_PRELOAD" feature was not, please reach out to
your Google contact
Android_SDK/vendor/partner_gms$ git diff etc/sysconfig/Android.bp
-prebuilt_etc {
- name: "sysconfig_turbo",
- product_specific: true,
- sub_dir: "sysconfig",
- src: "turbo.xml",
- filename_from_src: true,
-}
```

Activer les paramètres → Affichage → Brillant adaptatif (obligatoire pour Android 13): `config_automatic_brightness_available`.

```text
dumpsys display | grep mAutoBrightnessAvailable
```

La première requête doit retourner true. La requête de cartographie-stratégie ci-dessous doit montrer PhysicalMappingStratégie.

```text
dumpsys display | grep MappingStrategy
PhysicalMappingStrategy
```

Si vide, assurez-vous que TurboOverlay.apk est installé. Exécutez `pm list package -f | grep turbo` pour vérifier Turbo.apk et TurboOverlay.apk.

```text
package:/product/priv-app/Turbo/Turbo.apk=com.google.android.apps.turbo
package:/product/overlay/TurboOverlay.apk=com.rockchip.android.overlay.turbo
pm list features | grep com.google.android.feature.TURBO_PRELOAD
```

Vérifiez si la fonctionnalité est présente. Les rayons `config_autoBrightnessLevels` et `config_autoBrightnessDisplayValuesNits` doivent avoir des longueurs égales; les inspecter avec OverlayTools.apk ou superposition ci-dessous.

Utilisez l'une ou l'autre méthode de requêtes en tableaux. Pour les six défaillances énumérées, tester en lumière ambiante vive, puis réessayer en lumière plus foncée.

```text
am start -n cn.jcassistant.overlaytools/.MainActivity --es pkg android --es cfg config_autoBrightnessLevels
am start -n cn.jcassistant.overlaytools/.MainActivity --es pkg android --es cfg config_autoBrightnessDisplayValuesNits

cmd overlay lookup android android:array/config_autoBrightnessLevels
cmd overlay lookup android android:array/config_autoBrightnessDisplayValuesNits
## 下面6个fail项需要:先调节环境光较亮测试,再调节环境光较暗retry测试
arm64-v8a CtsDisplayTestCases
android.display.cts.BrightnessTest#testNoColorSampleData
android.display.cts.BrightnessTest#testSliderEventsReflectCurves
armeabi-v7a CtsDisplayTestCases
android.display.cts.BrightnessTest#testSetAndGetPerDisplay
android.display.cts.BrightnessTest#testBrightnessSliderTracking
android.display.cts.BrightnessTest#testNoColorSampleData
android.display.cts.BrightnessTest#testSliderEventsReflectCurves
```

Sans capteur de lumière ambiante, supprimer `android.hardware.sensor.light` en configurant :

```text
BOARD_LIGHT_SENSOR_SUPPORT := false
```

Turbo.apk appartient à Google Device Health Services, une fonctionnalité optionnelle GMS Requirements.

### 16.6 Défaut de démontage {#166-remount-failure}

Un périphérique verrouillé produit ces erreurs. Débloquez-le avant de remonter.

```text
$ adb root
restarting adbd as root
$ adb remount
Skipping /system for remount
Skipping /vendor for remount
Skipping /product for remount
No partitions to remount
remount failed

$ adb remount
Device must be bootloader unlocked
```

### 16.7 Défauts de construction {#167-build-failures}

Configuration pour un périphérique non 4G :

```text
BUILD_WITH_GOOGLE_MARKET_ALL := false
```

La branche n'est pas la branche RK GMS Express et manque de gms-mandatory.mk:

La méthode source 1 maintient BUILD_WITH_GOOGLE_MARKET_ALL := true malgré l'échec de check_gms_env.sh. La méthode 2 copie gms.mk à gms-mandatory.mk et supprime l'inclusion comms-suite. Vérifiez la branche autorisée.

```text
device/rockchip/common/modules/gms.mk:100: error:
..."vendor/partner_gms/products/gms-mandatory.mk" does not exist.
Android_SDK/vendor/partner_gms/products$ cp gms.mk gms-mandatory.mk
Android_SDK/vendor/partner_gms/products$ git diff gms-mandatory.mk
-# GMS comms suite
-$(call inherit-product, $(ANDROID_PARTNER_GMS_HOME)/products/google_comms_suite.mk)
```

BOARD_SUPER_PARTITION_WARN_LIMIT : changez la taille de la super partition. La source spécifie un multiple de 4Mb; vérifiez cette unité par rapport à la configuration cotée plutôt que de la convertir silencieusement.

```text
RuntimeError: sum of sizes of ['system', 'system_dlkm', 'system_ext',
'vendor', 'vendor_dlkm', 'odm', 'odm_dlkm', 'product'] is greater than
BOARD_SUPER_PARTITION_SIZE:
977747968+15765504+207147008+251867136+8318976+897024+348160+2484719616 ==
3946811392 > 3932160000 == 3932160000
[ 99% 40908/40909] Target super fs image for debug:
out/target/product/rk3588s_s/super.img
Android_SDK/device/rockchip/common$ git diff BoardConfig_AB.mk
ifeq ($(PRODUCT_USE_DYNAMIC_PARTITIONS), true)
ifneq ($(PRODUCT_RETROFIT_DYNAMIC_PARTITIONS), true)
ifeq ($(BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE), true)
ifeq ($(BUILD_WITH_GO_OPT), true)
ifeq ($(strip $(TARGET_ARCH)), arm64) # arm64 go
BOARD_SUPER_PARTITION_SIZE := 2390753280
else # arm go
BOARD_SUPER_PARTITION_SIZE := 1971322880
endif
else # non-go
- BOARD_SUPER_PARTITION_SIZE := 3932160000
+ BOARD_SUPER_PARTITION_SIZE := 3963617280
endif
BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := $(shell expr $(BOARD_SUPER_PARTITION_SIZE) - 4194304)
```

Erreur de construction : erreur de concordance dans les balises `<uses-library>` entre le système de construction et le manifeste.

```text
vendor/partner_gms/apps_go/FilesGoogle/FilesGoogle_arm64.apk )"
error: mismatch in the <uses-library> tags between the build system and the
manifest:
- required libraries in build system: []
vs. in the manifest: []
- optional libraries in build system: [org.apache.http.legacy]
vs. in the manifest: [org.apache.http.legacy,
androidx.window.extensions, androidx.window.sidecar]
- tags in the manifest
(vendor/partner_gms/apps_go/FilesGoogle/FilesGoogle_arm64.apk):
uses-library-not-required:'org.apache.http.legacy'
uses-library-not-required:'androidx.window.extensions'
uses-library-not-required:'androidx.window.sidecar'
Android_SDK/vendor/partner_gms$ git diff apps_go/FilesGoogle/Android.mk
-LOCAL_OPTIONAL_USES_LIBRARIES := org.apache.http.legacy
+LOCAL_OPTIONAL_USES_LIBRARIES := org.apache.http.legacy androidx.window.extensions androidx.window.sidecar
Android_SDK/vendor/partner_gms$ git diff apps_go/FilesGoogle/Android.mk
-LOCAL_OPTIONAL_USES_LIBRARIES := org.apache.http.legacy
+LOCAL_ENFORCE_USES_LIBRARIES := false
```

Erreur de construction : manifest_level_32.xml.

first_api_level=31 signifie Android12,0; 32 signifie Android12.1. Copier manifest_level_31.xml vers manifest_level_32.xml.

```text
FAILED: ninja: 'device/rockchip/common/manifests/manifest_level_32.xml',
needed by
'out/target/product/rk3588_s/gen/ETC/vendor_manifest.xml_intermediates/manifest.xml', missing and no known rule to make it
Android_SDK/device/rockchip/common/manifests$ cp manifest_level_31.xml manifest_level_32.xml
```

Après l'intégration Mainline: La cible de symlink n'est pas exécutable.

```text
warning: Missing compilation artifacts. Dexpreopting is not working
for some system server jars
out/host/linux-x86/obj/EXECUTABLES/dexdump_intermediates/dexdump:
error: Target of symlink is not executable
out/host/linux-x86/obj/EXECUTABLES/hiddenapi_intermediates/hiddenapi:
error: Target of symlink is not executable
chmod a+x prebuilts/module_sdk/art/current/host-exports/x86_64/bin/*
chmod a+x prebuilts/module_sdk/art/go/current/host-exports/x86_64/bin/*
```

### 16.8 Défauts de réseau {#168-network-failures}

Ces tests nécessitent VPN/IPv6. L'hôte Ubuntu doit se connecter directement au VPN, pas par SSR.

DashDownloadTest#download ne peut pas utiliser un paquet multimédia local; il a besoin d'un téléchargement HTTP.

```text
## VPN
CtsNetTestCases
android.net.cts.MultinetworkApiTest#testResNApi
libcore.java.net.InetAddressTest#test_getByName_invalid
android.net.cts.MultinetworkApiTest#testNativeDatagramTransmission
NativeDnsAsyncTest#Async_NXDOMAIN
GtsExoPlayerTestCases
com.google.android.exoplayer.gts.DashDownloadTest#download ## 该项不能使用本地媒体包
java.lang.ClassCastException: sun.net.www.protocol.file.FileURLConnection cannot
be cast to java.net.HttpURLConnection
## IPv6
CtsNetTestCases
android.net.cts.DnsTest#testDnsWorks
CtsLibcoreTestCases
libcore.java.net.InetAddressTest#test_getByName_invalid[1]
libcore.java.net.SocketTest#testSocketTestAllAddresses
```

### 16,9 Défauts de la STC {#169-cts-failures}

ConfigurationContainerProto: version de test-package incompatible.

Vérifiez la version du paquet: Android12L (ro.build.version.sdk=32) a besoin de 12.1_r1, pas 12_r1.

```text
java.lang.NullPointerException: Attempt to read from field
'com.android.server.wm.nano.ConfigurationContainerProto
com.android.server.wm.nano.WindowContainerProto.configurationContainer' on a
null object reference
```

testGetMemoryClass: dalvik.vm.heapgrowthlimit ne répond pas aux exigences de mémoire VM à dpi=640.

Définissez dalvik.vm.heapgrowthlimit à 512m selon l'erreur; vérifiez `getprop | grep dalvik.vm.heap` sur la console série.

```text
CtsAppTestCases
android.app.cts.ActivityManagerMemoryClassTest#testGetMemoryClass
AssertionFailedError: Expected to have at least 512mb of memory for
screen density 640
Android_SDK/frameworks/native/build$ git diff tablet-10in-xhdpi-2048-dalvik-heap.mk
PRODUCT_VENDOR_PROPERTIES += \
dalvik.vm.heapstartsize?=16m \
- dalvik.vm.heapgrowthlimit?=192m \
+ dalvik.vm.heapgrowthlimit?=512m \
```

testSensorFeatures: le matériel, les logiciels et les déclarations de fonctionnalités accéléromètre ne sont pas d'accord.

Avec un accéléromètre ajouter android.hardware.sensor.acceleromètre; sans un jeu BOARD_GRAVITY_SENSOR_SUPPORT := false. Voici la logique de construction, l'extrait original de code incomplet et les sept commutateurs de capteur.

```text
CtsAppTestCases
android.app.cts.SystemFeaturesTest#testSensorFeatures
java.lang.AssertionError:
PackageManager#hasSystemFeature(android.hardware.sensor.accelerometer) returns
false but SensorManager#getSensorList(1) shows sensors [Accelerometer sensor]
expected:<false> but was:<true>
hardware/rockchip/sensor/st/Android.mk
ifeq ($(BOARD_GRAVITY_SENSOR_SUPPORT), true)
LOCAL_CFLAGS += -DGRAVITY_SENSOR_SUPPORT
endif
hardware/rockchip/sensor/st/sensors.c
static const struct sensor_t sSensorList[] = {
#ifdef GRAVITY_SENSOR_SUPPORT
{ .name = "Accelerometer sensor",
.vendor = "The Android Open Source Project",
.version = 1,
.handle = SENSORS_HANDLE_BASE+ID_A,
.type = SENSOR_TYPE_ACCELEROMETER,
BOARD_GRAVITY_SENSOR_SUPPORT := false
BOARD_COMPASS_SENSOR_SUPPORT := false
BOARD_GYROSCOPE_SENSOR_SUPPORT := false
BOARD_PROXIMITY_SENSOR_SUPPORT := false
BOARD_LIGHT_SENSOR_SUPPORT := false
BOARD_PRESSURE_SENSOR_SUPPORT := false
BOARD_TEMPERATURE_SENSOR_SUPPORT := false
```

testGenerateKeyWhenCredentialAndBiometricEnrolled: vérifier le verrouillage et le déverrouillage PIN normaux avant l'essai.

Ne pas désactiver l'écran de verrouillage : conserver `<bool name="def_lockscreen_disabled">false</bool>`.

```text
CtsBiometricsTestCases
android.server.biometrics.BiometricCryptoTests#testGenerateKeyWhenCredentialAndBiometricEnrolled
java.lang.IllegalStateException: Secure lock screen must be enabled to
create keys requiring user authentication
```

testManagedProfileSupported: 2G Go a besoin de la fonctionnalité, alors que Go avec 1.5G ou moins ne le fait pas.

```text
CtsContentTestCases
android.content.pm.cts.FeatureTest#testManagedProfileSupported
Device should support managed profiles, but
android.software.managed_users is not enabled
Android_SDK/device/rockchip/common$ git diff device.mk
ifneq ($(strip $(BUILD_WITH_GO_OPT)),true)
PRODUCT_COPY_FILES += \
frameworks/native/data/etc/tablet_core_hardware.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/tablet_core_hardware.xml
+else
+ PRODUCT_COPY_FILES += \
+
frameworks/native/data/etc/android.software.managed_users.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.managed_users.xml
```

CtsDeqpTestCas: Avorter: Le test ne peut pas être exécuté.

Configurez aapt/aaapt2 comme dans la configuration de l'hôte; vérifiez d'abord la version Mali avec `getprop | grep sys.gmali.version`.

```text
CtsDeqpTestCases
dEQP-EGL.info#version
Abort: Test cannot be executed
dEQP : Writing test log into /sdcard/TestLog.qpa
dEQP : ERROR: Unable to open test log output file
'/sdcard/TestLog.qpa'.
dEQP : Failed to create activity: Failed to open test log file
'/sdcard/TestLog.qpa'
getprop | grep sys.gmali.version
```

setDefaultSmsApplication_notSmsCapable_unchanged : configurer la superposition `config_defaultSms`.

```text
CtsDevicePolicyTestCases
android.devicepolicy.cts.DefaultSmsApplicationTest#setDefaultSmsApplication_notSmsCapable_unchanged[IncludeRunOnDeviceOwnerUser]
expected: com.android.messaging
but was : com.android.bedstead.testapp.SmsApp
Android_SDK/device/rockchip/common$ git diff overlay/frameworks/base/core/res/res/values/config.xml
<resources>
+ <!-- The name of the package that will hold the SMS role by default. -->
+ <!-- Set it empty here -->
+ <string name="config_defaultSms" translatable="false"></string>
```

testOpenGlEsDeqpLevel: mise à jour android.software.opengles.deqp.level selon l'échec.

```text
CtsGraphicsTestCases
android.graphics.cts.OpenGlEsDeqpLevelTest#testOpenGlEsDeqpLevel
Feature android.software.opengles.deqp.level must be present and have at
least version 132383489.
pm list features | grep android.software.opengles.deqp.level
Android_SDK/frameworks/native/data/etc$ cat android.software.opengles.deqp.level-2022-03-01.xml
<permissions>
<feature name="android.software.opengles.deqp.level" version="132514561" />
</permissions>
Android_SDK/device/rockchip/common$ git diff modules/gms.mk
ifneq ($(filter true yes, $(BUILD_WITH_GOOGLE_MARKET) $(PRODUCT_USE_PREBUILT_GTVS)),)
PRODUCT_COPY_FILES += \
- frameworks/native/data/etc/android.software.opengles.deqp.level-2021-03-01.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.opengles.deqp.level-2020-03-01.xml
+ frameworks/native/data/etc/android.software.opengles.deqp.level-2022-03-01.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.opengles.deqp.level-2022-03-01.xml
```

testAllKeys: activez GKI sur Android 13.

Activer GKI et les trois options gki_defconfig énumérées.

```text
CtsHardwareTestCases
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testAllKeys
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testVibrator
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testAllMotions
android.hardware.input.cts.tests.SonyDualSenseUsbTest#testAllKeys
android.hardware.input.cts.tests.SonyDualSenseUsbTest#testVibrator
android.hardware.input.cts.tests.SonyDualSenseUsbTest#testAllMotions
java.lang.RuntimeException: Did not receive device added notification in
time
kernel-5.10/arch/arm64/configs/gki_defconfig
CONFIG_HID_SONY=y
CONFIG_LEDS_CLASS=y
CONFIG_NEW_LEDS=y
```

CtsMediaDecoderTestCases: définissez la plage de taux-cadre déclarée pour inclure les mesures réelles, en utilisant les détails de défaillance.

Localiser c2.rk.avc.decoder à 320x240. La gamme de 125–140 exemples comprend 134.16 et 129.51. La sortie est /vendor/etc/media_codecs_performance.xml. Ces mesures de source ne sont pas des résultats ArmSoM.

```text
CtsMediaDecoderTestCases
android.media.decoder.cts.VideoDecoderPerfTest#testPerf[0(c2.rk.avc.decoder:qvga)]
java.lang.AssertionError: Expected achievable frame rates for
c2.rk.avc.decoder video/avc 320x240: [600.0, 650.0].
Measured frame rate: [134.16529367461462, 129.51021865979183].
Android_SDK/vendor/rockchip/common/vpu/etc$ git diff media_codecs_performance_rk3588.xml
<MediaCodec name="c2.rk.avc.decoder" type="video/avc" update="true">
- <Limit name="measured-frame-rate-320x240" range="600-650" />
+ <Limit name="measured-frame-rate-320x240" range="125-140" />
```

SingleLayer_DepthTest_DepthAffectsDrawAcrossContexts_D32_FLOAT: patch `/GMS-Test-Suite/Exp+/AHardwareBufferNativeTests`.

```text
CtsNativeHardwareTestCases
android.hardware.nativehardware.cts.AHardwareBufferNativeTests#SingleLayer_DepthTest_DepthAffectsDrawAcrossContexts_D32_FLOAT
android.hardware.nativehardware.cts.AHardwareBufferNativeTests#SingleLayer_DepthTest_DepthCanBeSampled_D32_FLOAT
android.hardware.nativehardware.cts.AHardwareBufferNativeTests#MultipleLayers_DepthTest_DepthCanBeSampled_D32_FLOAT
```

testSocketKeepaliveUnprivileged: patch `/GMS-Test-Suite/Exp+/DisableKeepAliveMainlineBuild`.

```text
CtsNetTestCases
android.net.cts.ConnectivityManagerTest#testSocketKeepaliveUnprivileged
android.net.cts.ConnectivityManagerTest#testCreateTcpKeepalive
android.net.cts.ConnectivityManagerTest#testSocketKeepaliveLimitWifi
CtsHostsideNetworkTests
com.android.cts.net.HostsideVpnTests#testAutomaticOnOffKeepaliveModeNoClose
device/rockchip/common/device.mk:
PRODUCT_PACKAGES += \
RockchipTetheringNoKeepAliveOverlay \
RockchipTetheringNoKeepAliveMainlineOverlay
```

testPruneUnusedStaticSharedLibraries_reboot_fullMode nécessite un matériel de travail RTC.

```text
CtsOsHostTestCases
android.os.cts.StaticSharedLibsHostTests#testPruneUnusedStaticSharedLibraries_reboot_fullMode
android.os.cts.StaticSharedLibsHostTests#testPruneUnusedStaticSharedLibraries_reboot_instantMode
java.lang.AssertionError: Library foo.bar.lib.recursive should be
uninstalled
```

Pour testProfiles/testRequestNotifications, placez un appareil BLE découvrable comme une montre à proximité.

```text
CtsOsTestCases
android.os.cts.CompanionDeviceManagerTest#testProfiles
android.os.cts.CompanionDeviceManagerTest#testRequestNotifications
FAILURE: java.lang.AssertionError: Test requires a discoverable
bluetooth device nearby
```

SELinuxNeverallowRulesTest: La certification GMS/EDLA ne doit pas modifier les autorisations sous /system/sepolicy; ne pas tester avec le firmware userdebug.

```text
CtsSecurityHostTestCases
android.security.cts.SELinuxNeverallowRulesTest#testNeverallowRules199
junit.framework.AssertionFailedError: The following errors were
encountered when validating the SELinuxneverallow rule:
libsepol.report_failure: neverallow violated by allow
hal_keymint_default serialno_prop:file { read getattr map open };
libsepol.check_assertions: 1 neverallow failures occurred
```

testNoRemovedCertificates : un correctif de sécurité Google a supprimé un certificat CA attendu par le test.

La source suggère de revenir au patch nommé TrustCor. Cette suggestion historique change de source de confiance et doit être revue en fonction des exigences actuelles en matière de sécurité; elle est conservée comme preuve de source.

```text
CtsSecurityTestCases
android.security.cts.CertificateTest#testNoRemovedCertificates
junit.framework.AssertionFailedError: Missing CA certificates expected:
<[]> but was:<[B8:BE:6D:CB:56:F1...]>
bulletin_2023_08_preview/.../0001-Drop-TrustCor-certificates.bulletin.patch
```

Défaillance de testSystemMemoryAtom.

Pour le noyau-4.19 désactiver les options dmabuf listées; sans objet pour Android13 ou plus tard.

```text
CtsStatsdAtomHostTestCases
android.cts.statsdatom.memory.SystemMemoryStatsTests#testSystemMemoryAtom
FAILURE: expected to be at least: 0 but was: -1
Android_SDK/kernel-4.19$ git diff arch/arm64/configs/rockchip_defconfig
-CONFIG_DMABUF_HEAPS=y
-CONFIG_DMABUF_HEAPS_SYSTEM=y
-CONFIG_DMABUF_HEAPS_CMA=y
```

testRestart/testMultipleActivations nécessite un RTC matériel (non virtuel) et `/sys/class/rtc/rtc0/`.

Ajouter les permissions SELinux pour les nœuds réels (ou inspecter avec Android_Devices_SELinux_Tool); assurer la date -u et hwclock -r d'accord.

```text
CtsStatsdHostTestCases
android.cts.statsd.metric.MetricActivationTests#testRestart
android.cts.statsd.metric.MetricActivationTests#testMultipleActivations
console:/ $ ls -laZ /sys/class/rtc/
total 0
drwxr-xr-x 2 root root u:object_r:sysfs_rtc:s0 0 2023-08-12 18:19 .
drwxr-xr-x 82 root root u:object_r:sysfs:s0 0 2023-08-12 18:19 ..
lrwxrwxrwx 1 root root u:object_r:sysfs:s0 0 2023-08-12 18:53 rtc0 ->
../../devices/platform/feaa0000.i2c/i2c-2/2-0051/rtc/rtc0
Android_SDK/device/rockchip/rk3588$ git diff sepolicy_vendor/genfs_contexts
genfscon sysfs /devices/platform/fe2e0000.mmc/mmc_host/mmc0 u:object_r:sysfs_mmc:s0
+genfscon sysfs /devices/platform/feaa0000.i2c/i2c-2/2-0051/rtc/rtc0 u:object_r:sysfs_rtc:s0
```

testRefreshRate échoue car le taux d'affichage des images est insuffisant.

```text
CtsViewTestCases
android.view.cts.DisplayRefreshRateTest#testRefreshRate
D DisplayRefreshRateTest: claimed 75.0 fps, achieved 65.0 fps
D DisplayRefreshRateTest: claimed 75.0 fps, achieved 60.63158 fps
D DisplayRefreshRateTest: claimed 75.0 fps, achieved 61.125 fps
E TestRunner: failed:
testRefreshRate(android.view.cts.DisplayRefreshRateTest)
```

AnrTests : ne supprimez pas la boîte de dialogue ANR du système ni ne modifiez le timing ANR.

```text
CtsWindowManagerDeviceTestCases
android.server.wm.AnrTests#slowUiThreadWithKeyEventTriggersAnr
android.server.wm.AnrTests#slowOnCreateWithKeyEventTriggersAnr
android.server.wm.AnrTests#slowOnTouchEventHandleTriggersAnr
android.server.wm.AnrTests#slowOnKeyEventHandleTriggersAnr
android.server.wm.AnrTests#embeddedWindowTriggersAnr
FAILURE: java.lang.AssertionError: Could not find anr dialog
```

testSystemUiVisibilityCallbackCausedByInsets: `/GMS-Test-Suite/Exp+/12.1_CtsWindowManagerDeviceTestCases`.

```text
CtsWindowManagerDeviceTestCases
android.server.wm.WindowInsetsControllerTests#testSystemUiVisibilityCallbackCausedByInsets
```

CtsWindowManagerDeviceTestCas : définissez les paramètres d'animation de la fenêtre à 1.0.

```text
CtsWindowManagerDeviceTestCases
android.server.wm.ActivityTransitionTests#testTaskTransitionOverride
android.server.wm.ActivityTransitionTests#testActivityTransitionDurationNoShortenAsExpected
android.server.wm.ActivityTransitionTests#testTaskTransitionOverrideDisabled
java.lang.AssertionError: Actual transition duration should be in the
range &lt;1900, 2900&gt; ms, actual=1012
Android_SDK/device/rockchip/rk3588$ git diff ./
--- a/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
+++ b/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
@@ -36,6 +36,6 @@
<integer name="def_wifi_sleep_policy">2</integer>
<!-- Decrease animation duration. -->
- <fraction name="def_window_animation_scale">50%</fraction>
- <fraction name="def_window_transition_scale">50%</fraction>
+ <fraction name="def_window_animation_scale">100%</fraction>
+ <fraction name="def_window_transition_scale">100%</fraction>
```

testMaxAspectRatioPreOActivity: le rapport d'aspect est inapproprié. Changer de portrait/paysage ou réduire navigation_bar_height.

Calculs originaux : 1,9047619 = 1920/(1080-72), 1,87 = 1920/(1080-53); valeurs approximatives et paramètres retenus.

```text
CtsWindowManagerSdk25TestCases
android.server.wm.AspectRatioSdk25Tests#testMaxAspectRatioPreOActivity
Expected: a value less than or equal to <1.87F>
but: <1.9047619F> was greater than <1.87F>
1.9047619 = 1920/(1080-72) 1.87 = 1920/(1080-53)
console:/ $ wm size
Physical size: 1920x1080
console:/ $ dumpsys SurfaceFlinger | grep NavigationBar
0xb400007eee0bd600: unknown | 1080 ( 0) x 72 | 1 | 1 |
0x40000000000b00 | NavigationBar0#0
Android_SDK/frameworks/base$ git diff core/res/res/values/dimens.xml
<!-- Height of the bottom navigation / system bar. -->
- <dimen name="navigation_bar_height">72dp</dimen>
+ <dimen name="navigation_bar_height">53dp</dimen>
```

BYOD Managed Provisioning — Prise en charge de la caméra profil croisé vidéo capture (avec chemin de sortie supplémentaire): null-pointer hang.

```text
Android_SDK/packages/apps/Camera2$ git diff src/com/android/camera/VideoModule.java
if (mIsVideoCaptureIntent) {
// if no file save is needed, we can show the post capture UI now
showCaptureResult();
- }
- if (mVideoFileDescriptor != null) {
+ }else if (mVideoFileDescriptor != null) {
saveVideo();
}
```

BYOD Managed Provisioning — Défaut de capture vidéo multi profilé de prise de vue de caméra (sans chemin de sortie supplémentaire).

Sans caméra, les trois cas de caméras à profil croisé ne doivent pas apparaître; la source supprime la caméra2.

```text
Android_SDK/packages/apps/Camera2$ git diff src/com/android/camera/VideoModule.java
if (shouldAddToMediaStoreNow && !fail) {
- if (mIsVideoCaptureIntent) {
+ if (mIsVideoCaptureIntent && mActivity.getIntent().getExtras() != null)
{
// if no file save is needed, we can show the post capture UI now
Camera support cross profile image capture
Camera support cross profile video capture (with extra output path)
Camera support cross profile video capture (without extra output path)
Android_SDK/build/make$ git diff target/product/handheld_product.mk
- Camera2 \
```

Test de service de périphérique de compagnon: placez un appareil BLE découvrable comme une montre à proximité.

Installez le nRF Connect APK sur le compagnon. Ouvrez ADVERTISER, appuyez sur +, choisissez n'importe quel nom d'affichage, ADD ENREGISTREMENT → Nom local complet, vérifiez Connectable, puis OK. Activer le commutateur et accepter la durée de la publicité avec OK. Exécuter un test de service sur le périphérique de compagnon sur la cible. Disparition peut prendre 2 minutes; les deux Device sont apparus et les dialogues de Device disparu sont nécessaires.

```text
com.android.cts.verifier.companion.CompanionDeviceServiceTestActivity
/GMS-Test-Suite/xTS/tools/nrfconnect_v4.24.3_itmop.com.apk
```

Essais de suspension de l'appareil : entrez dans le sommeil profond pendant 2 secondes et réveillez-vous avec succès; déconnectez la BAD pendant les essais.

```text
com.android.cts.verifier.sensors.DeviceSuspendTestActivity#testTimestampClockSource
SensorTest: [TestExecution] Delta between clock sources too small (0mS),
device must sleep more than 2 seconds
```

Notification Auditeur Testb: définissez un code PIN dans Setup Wizard, ou définissez un code PIN puis utilisez System → Options de réinitialisation → Réinitialiser les préférences de l'application.

Définir un NIP dans l'assistant de configuration après programmation, sinon Notification Auditeur Test peut ne pas trouver d'entrées.

Test d'accessoire USB : un téléphone Google est recommandé comme appareil compagnon.

Accessoires USB: sélections de compagnon Démarrage compagnon de test d'accessoire, cible USB Test d'accessoire; compagnon HOST sur OTG, cible DEVICE sur USB; accepter OK sur compagnon. Appareil USB: le compagnon sélectionne le compagnon de test du périphérique de démarrage, cible USB Device Test; le compagnon DEVICE sur USB, cible HOST sur OTG; accepter OK sur cible.

### 16.10 Défauts de la GTS {#1610-gts-failures}

GtsAssistantHostTestCases: supprimer les fonctionnalités de la caméra ne correspondant pas au matériel réel. Avant de tester, ouvrez la caméra, accordez la permission, prenez une photo et sortez.

caméra indique caméra arrière, caméra.any est nécessaire, caméra.externe est USB caméra, caméra.front est caméra avant.

```text
GtsAssistantHostTestCases
com.google.android.assistant.gts.AssistantTest#testAssistantTakePhotoWithVoiceInteraction
com.google.android.assistant.gts.AssistantTest#testAssistantOpenRearCameraWithoutVoiceInteraction
com.google.android.assistant.gts.AssistantTest#testAssistantTakePhotoWithoutVoiceInteraction
com.google.android.assistant.gts.AssistantTest#testAssistantOpenRearCameraWithVoiceInteraction
console:/ $ pm list features | grep camera
feature:android.hardware.camera ## 后摄Camera
feature:android.hardware.camera.any ## 必须
feature:android.hardware.camera.external ## Usb Camera
feature:android.hardware.camera.front ## 前摄Camera
```

soundDoseReached_showsWarning: manquant android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED.

Référence: https://android-review.googlesource.com/c/platform/frameworks/base/+/1261388 . Ajouter la permission manquante aux permissions de shell et Manifeste.

```text
GtsAudioTestCases
com.google.android.audio.gts.SoundDoseTest#soundDoseReached_showsWarning
com.google.android.audio.gts.SoundDoseTest#momentaryExposure_showsWarning
com.android.bedstead.nene.exceptions.NeneException: Can not get required
permission
Running On User: User{id=0, name=Owner}
Permission: android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED
Permission protection level: Permission not found
Permission state: -1
Instrumented Package: com.google.android.audio.gts
Requested Permissions:
[android.permission.QUERY_ALL_PACKAGES,
com.google.android.audio.gts.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION,
android.permission.REORDER_TASKS, android.permission.READ_EXTERNAL_STORAGE]
Can adopt shell permissions: true
Shell permissions:[android.permission.REQUEST_DELETE_PACKAGES,
android.permission.MANAGE_ROLLBACKS, ......
Android_SDK/frameworks/base$ git diff data/etc/privapp-permissions-platform.xml
<privapp-permissions package="com.android.shell">
+ <permission
name="android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED"/>
<!-- Needed for test only -->
<permission name="android.permission.MODIFY_DAY_NIGHT_MODE"/>
Android_SDK/frameworks/base$ git diff packages/Shell/AndroidManifest.xml
<!-- Permission required for testing system audio effect APIs. -->
<uses-permission
android:name="android.permission.MODIFY_DEFAULT_AUDIO_EFFECTS"/>
+ <uses-permission
android:name="android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED"/>
```

testTelephonyAudioAvailable: supprimer les composants de téléphonie pour les appareils non-appelants, non-4G.

AM dans le journal se réfère à Messages.apk; source supprime l'inclusion de Google comms-suite.

```text
GtsGmscoreHostTestCases
com.google.android.gts.audio.AudioHostTest#testTelephonyAudioAvailable
GtsNmgiarcTestCases
com.google.android.comms.MessagesTests#testMessagesVersionCheck
java.lang.RuntimeException: AM should be a privileged system app
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
-# GMS comms suite
-$(call inherit-product, $(ANDROID_PARTNER_GMS_HOME)/products/google_comms_suite.mk)
```

testDisablingDeviceProvisioningPackage: ne pas intégrer OobConfig.apk sur les versions Android au-dessus de 12, comme indiqué dans la source.

```text
GtsGmscoreHostTestCases
com.google.android.gts.provisioning.ProvisioningHostTest#testDisablingDeviceProvisioningPackage
android.content.pm.PackageManager$NameNotFoundException:
com.google.android.apps.work.oobconfig
```

testSerialNumberAttestation : programmez la touche d'attestation et verrouillez le périphérique (`fastboot oem at-lock-vboot`).

```text
GtsGmscoreHostTestCases
com.google.android.gts.security.DeviceIdAttestationHostTest#testSerialNumberAttestation
junit.framework.AssertionFailedError: The verified boot key must be non-
trivial, at least 32 bytes long.
```

testMbaPrivilegedPermission: AndroidManifest.xml ne doit pas déclarer `android:debuggable="true"`.

```text
GtsMbaPrivilegedPermissionTestCases
com.google.android.mbaprivilegedpermission.gts.GtsDebugCertificateTest#testMbaPrivilegedPermission
java.lang.RuntimeException: Violation of the Debug certificate policy
[com.rockchip.mirror] is debuggable.
```

testPolicy : modifier le nom du paquet d'applications en fonction de l'erreur.

Exemple de renom : com.google.android.apps.customization.pixe → com.rockchip.android.apps.customization.pixel. Le journal dit pixel, mais l'instruction omet son l final; vérifier cette divergence de source.

```text
GtsMbaPrivilegedPermissionTestCases
com.google.android.mbaprivilegedpermission.gts.GtsPackageNamespaceTest#testPolicy
java.lang.RuntimeException: Violation of the Package Namespace
[Package Name: com.google.android.apps.customization.pixel,
Certificates:
[3cc6c5f27c0b54f96507c2a5b31c404b3dbf065a2edb093eacd41147f2480f30]] contains
Google, but not owned by Google.
```

Défaillance de testNetworkStack.

La méthode 1 intègre CaptivePortalLoginFrameworkOverlayGo.apk pour définir config_defaultCaptivePortalLoginPackageName; la méthode 2 accorde POST_NOTIFICATIONS par défaut, en conservant le certificat source digest et fixe=false.

```text
GtsNetworkStackHostTestCases
com.google.android.gts.networkstack.NetworkStackHostTest#testNetworkStack

com.google.android.networkstack.gts.NetworkStackTest#testCaptivePortalAppInstalledAndHasPostNotificationsPermission:
java.lang.AssertionError: com.google.android.go.captiveportallogin does not have
android.permission.POST_NOTIFICATIONS permission. Check that its package name
was configured in config_defaultCaptivePortalLoginPackageName (typically via
overlay). expected:<0> but was:<-1>
Android_SDK/vendor/rockchip/common/gms/CaptivePortalLoginFrameworkOverlayGo$ cat res/values/config.xml
<string name="config_defaultCaptivePortalLoginPackageName"
translatable="false">com.google.android.go.captiveportallogin</string>
Android_SDK/vendor/partner_gms$ git diff etc/default-permissions/default-permissions-google.xml
+
+ <exception
+ package="com.google.android.go.captiveportallogin"
+ sha256-cert-digest="5F:A4:22:12:AD:40:3E:22:DD:6E:FE:75:F3:F3:11:84:05:1F:EF:74:4C:0B:05:BE:5C:73:ED:F6:0B:F6:2C:1E">
+ <!-- Notifications -->
+ <permission name="android.permission.POST_NOTIFICATIONS" fixed="false"/>
+ </exception>
</exceptions>
```

testDefaultGrantsWithRemoteExceptions : supprimez la permission d'application affectée indiquée par l'erreur.

```text
GtsPermissionTestCases
com.google.android.permission.gts.DefaultPermissionGrantPolicyTest#testDefaultGrantsWithRemoteExceptions
java.lang.AssertionError: packageName: com.google.android.contacts {
priv app: false
targetSDK: 33
uid: 10101
persistent: false
signature: 917F8719D4C2C892DBF26BBE2BDB179FFF0E0DDBEB8FF9F31A4DD98BB4A4D25D
on system image: true
has platform signature: false
message: cannot be granted by default to package {
permission: android.permission.POST_NOTIFICATIONS
}
}
```

testPreloadedAppsTargetSdkVersion: mettre à jour l'application -`android:targetSdkVersion` en fonction de la défaillance.

Si le changement effectif de targetSdkVersion échoue toujours, la source suggère de mettre à jour compileSdkVersion au dernier produit ro.product.first_api_level; minSdkVersion ≤ targetSdkVersion ≤ compileSdkVersion. Vérifier cette suggestion de source en fonction du SDK réel.

```text
GtsPermissionTestCases
com.google.android.permission.gts.PreloadAppsTargetSdkVersionTest#testPreloadedAppsTargetSdkVersion
All apps preloaded on DEVICEs launching with Android 11 MUST target API
level 29 or higher.
All apps preloaded on DEVICEs launching with Android 12 or 12L MUST
target API level 30 or higher.
All apps preloaded on DEVICEs launching with Android 13 MUST target API
level 31 or higher.
com.android.launcher3 must target 30 or higher, but targets 29
minSdkVersion(lowest possible) <= targetSdkVersion <=
compileSdkVersion(latest SDK)
Android_SDK/vendor/partner_gms$ git diff apps/SearchLauncher/AndroidManifest.xml
- <uses-sdk android:targetSdkVersion="29" android:minSdkVersion="28"/>
+ <uses-sdk android:targetSdkVersion="30" android:minSdkVersion="28"/>
```

testSystemAppsInstalled: les appareils non-4G ne doivent pas intégrer AndroidAutoStub.apk.

```text
GtsPlacementTestCases
com.google.android.placement.gts.InstalledAppsTest#testSystemAppsInstalled
java.lang.RuntimeException: Test failed for cases: [0]
Reasons include:
Message [0]: com.google.android.projection.gearhead should not be
installed on devices without Telephony
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
# GMS mandatory core packages
PRODUCT_PACKAGES := \
- AndroidAutoStub \
```

testWidgetPresence: ne supprimez pas le widget de recherche Google.

Variable pertinente: QSB_ON_FIRST_SCREEN dans /packages/apps/Launcher3/src_build_config/com/android/launcher3/BuildConfig.java.

```text
GtsSearchHostTestCases
com.google.android.search.gts.GoogleSearchWidgetTest#testWidgetPresence
FAILURE: java.lang.AssertionError: Launcher from package
com.android.launcher3 does not contain search widget provided by
com.google.android.googlequicksearchbox (Google App).
```

testZeroTouch_zeroTouchWrapperLaunched: dans Setup Wizard se connecter à VPN-WiFi sans vous connecter à Google. Veiller à ce qu'une clé d'attestation soit programmée.

```text
GtsSetupWizardHostTestCases
com.google.android.gts.setupwizard.SetupWizardZeroTouchTest#testZeroTouch_zeroTouchWrapperLaunched
FAILURE: junit.framework.AssertionFailedError: SetupWizard didn't launch
ZeroTouchWrapper.
On Android R+ or when com.google.android.apps.work.oobconfig is installed,
SetupWizard MUST launch ZeroTouchWrapper with intent action
com.google.android.setupwizard.ZERO_TOUCH_SETUP during normal SetupWizard flow
when WIFI/mobile data is connected.
```

testWidevineVersion: Patch FTP `/GMS-Test-Suite/Exp+/WvtsDeviceTestCases`.

```text
WvtsDeviceTestCases
com.google.android.wvts.WidevineBusinessLogicTests#testWidevineVersion
FAILURE: java.lang.AssertionError: Unknown build number with cdm version
16.1.0
```

### 16.11 Défauts de STS {#1611-sts-failures}

testPocBug_258188673: Patch FTP `/GMS-Test-Suite/Exp+/testPocBug_258188673`.

```text
StsHostTestCases
android.security.sts.Bug_258188673#testPocBug_258188673
java.lang.AssertionError: PoC exited with bad exit code.. Actual: 113
```

### 16.12 Défauts de STM {#1612-vts-failures}

ProcCmdlineAndroidbootTest: active GKI (BOARD_BUILD_GKI); arrête d'utiliser androidboot.*** dans la ligne de commande du noyau.

```text
VtsBootconfigTest
VtsBootconfigTest#ProcCmdlineAndroidbootTest
Expected equality of these values:
cmdline.find("androidboot")
Which is: 18
cmdline.npos
Which is: 18446744073709551615
"androidboot" parameters are not allowed in the kernel cmdline for
devices using kernel version 5.10 or greater with Android S and beyond. These
parameters are to be placed in bootconfig.
```

audioPolicyConfigurationValidation: corriger audio_policy_configuration.xml en fonction de l'erreur.

Définir BOARD_SUPPORT_MULTIAUDIO ?= false; désactiver la sortie de plusieurs cartes audio et omettre audio_policy_configuration_multiaudio.xml.

```text
VtsHalAudioV7_1TargetTest
CheckConfig#audioPolicyConfigurationValidation
1 error occurred during xml validation:
XML is not valid according to the xsd
While validating: xmlFilePath
Which is: /vendor/etc/audio_policy_configuration.xml
Against the schema: xsd
Which is: /data/local/tmp/audio_policy_configuration_V7_0.xsd
Libxml2 errors:
Error: Element 'devicePort', attribute 'type': 'AUDIO_DEVICE_OUT_HDMI_1'
is not a valid value of the union type 'extendableAudioDevice'.
BOARD_SUPPORT_MULTIAUDIO ?= false
```

KernelReleaseFormat: utilisez une version officielle de Google GKI boot.img.

```text
vts_generic_boot_image_test
GenericBootImageTest#KernelReleaseFormat
GenericBootImageTest#GenericRamdisk
Value of: KernelRelease::Parse(release, true ).has_value()
Actual: false
Expected: true
Kernel release '5.10.168-maybe-dirty' does not have generic kernel image
(GKI) release format. It must match this regex:
^(?P<w>\d+)[.](?P<x>\d+)[.](?P<y>\d+)-(?P<z>android\d+)-(?P<k>\d+).*$
Example: 5.4.42-android12-0-something
```

GkiComplianceV2/GkiComplianceV2_kernel: utilisez une version officielle de Google GKI boot.img.

```text
vts_gki_compliance_test
GkiComplianceTest#GkiComplianceV2
GkiComplianceTest#GkiComplianceV2_kernel
KernelVersionTest#AgainstPlatformRelease
The GKI image descriptor is not signed by an official key.
```

VtsHalSensorsV1_0TargetTest: calibrer le capteur (voir préparation préalable à l'essai).

```text
VtsHalSensorsV1_0TargetTest
PerInstance/SensorsHidlTest#AccelerometerStreamingOperationSlow/0_default
PerInstance/SensorsHidlTest#AccelerometerStreamingOperationNormal/0_default
Value of: checker.check(sensorEvents, &s)
Actual: false
Expected: true
Event @ 49513760914252 (8.6287, -0.603339, 1.13006) has norm 8.72328,
which is beyond range [8.80665, 10.8067]
echo 1 > /sys/class/sensor_class/accel_calibration
```

vts_kernel_net_tests: Patch FTP `/GMS-Test-Suite/Exp+/vts_kernel_net_tests`.

```text
vts_kernel_net_tests
vts_kernel_net_tests#vts_kernel_net_tests
testVtiRekey_IPv4_in_IPv4 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
testVtiRekey_IPv4_in_IPv6 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
testVtiRekey_IPv6_in_IPv4 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
testVtiRekey_IPv6_in_IPv6 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
```

Activer/vts_virtual_ab_test : activez virtuel A/B et compressé virtuel A/B ; assurez-vous de la propriété ci-dessous.

```text
ro.virtual_ab.userspace.snapshots.enabled=true
vts_libsnapshot_test
SnapshotUpdateTest#FullUpdateFlow
SnapshotUpdateTest#MergeCannotRemoveCow
vts_ota_config_test
VAB#Enabled
vts_virtual_ab_test
VirtualAbRequirementTest#EnabledOnLaunchT
build/make/target/product/virtual_ab_ota/compression.mk:
PRODUCT_VENDOR_PROPERTIES += ro.virtual_ab.userspace.snapshots.enabled=true
build/make/target/product/virtual_ab_ota/compression_with_xor.mk:
$(call inherit-product, $(SRC_TARGET_DIR)/product/virtual_ab_ota/compression.mk)
BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION := true
BOARD_BOOT_HEADER_VERSION := 4 ##
BOARD_BUILD_GKI := true
```

vts_treble_vintf_vendor_test : un hachage vide signifie que l'interface doit être gelée dans current.txt.

Dans hidl-gen remplacer name:path par la définition de hidl_package_root et l'interface avec l'élément échoué. Ajouter la sortie à current.txt adjacent, éventuellement /vendor/rockchip/hardware/interfaces/current.txt; ajouter les entrées manquantes en fonction des erreurs. Source épele également idl_package_root; vérifiez-le.

```text
vts_treble_vintf_vendor_test
DeviceManifest/SingleManifestTest#InterfacesAreReleased/0
rockchip.hardware.tv.input@1.0::ITvInput has an empty hash. This is
because it was compiled without being frozen in a corresponding current.txt
file.
hidl-gen -L hash -r rockchip.hardware:vendor/rockchip/hardware/interfaces -r android.hardware:hardware/interfaces -r android.hidl:system/libhidl/transport rockchip.hardware.tv.input@1.0::ITvInput
```

### 16.13 Défauts de vérification {#1613-checklist-failures}

M13 — Affichage d'écran par défaut et M14 — Placement du dossier des collections Google nécessitent GmsSampleIntegration.apk.

```text
vendor/partner_gms/apps/GmsSampleIntegration/res_dhs_full/xml/partner_default_layout.xml <folder title=......</folder>
```

Duo.apk et Meet.apk partagent `com.google.android.apps.tachyon` mais ont des icônes différentes. Intégrez seulement une, sinon deux icônes apparaissent.

```text
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
PRODUCT_PACKAGES += \
Chrome \
Drive \
Gmail2 \
- Duo \
+ Meet \
```

Le dossier Google doit contenir Google TV (anciennement Play Movies), fourni par Videos.apk.

```text
package:/product/app/Videos/Videos.apk=com.google.android.videos
Android_SDK/vendor/partner_gms$ git diff apps/GmsSampleIntegration/res_dhs_full/xml/partner_default_layout.xml
- <favorite packageName="com.google.android.videos"
className="com.google.android.youtube.videos.EntryPoint"/>
+ <favorite packageName="com.google.android.videos"
className="com.google.android.videos.GoogleTvEntryPoint"/>
<favorite packageName="com.google.android.apps.tachyon"
className="com.google.android.apps.tachyon.MainActivity"/>
```

- M30 — Restaurer l'expérience dans le serveur de configuration: `/GMS-Test-Suite/Exp+/M30_A13_USB Data`
- M33 — Confidentialité de l'emplacement: sauter si aucun GPS.
- M53 — Sécurité et paramètres d'urgence: `/GMS-Test-Suite/Exp+/M53_Emergency`
- M56 — Icônes de l'application monochrome: `/GMS-Test-Suite/Exp+/M56_A13_0828.zip`

```text
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
PRODUCT_PACKAGES += \
GmsSampleIntegration \
- SearchLauncherQuickStep
+ SearchLauncherQuickStep \
+ WallpaperGoogle
Android_SDK/vendor/partner_gms$ git diff etc/permissions/privapp-permissions-google-system-ext.xml
+ <privapp-permissions package="com.google.android.apps.wallpaper">
+ <permission name="android.permission.READ_WALLPAPER_INTERNAL"/>
+ <permission name="android.permission.SET_WALLPAPER_COMPONENT"/>
+ <permission name="android.permission.CHANGE_OVERLAY_PACKAGES"/>
+ <permission name="android.permission.WRITE_SECURE_SETTINGS"/>
+ <permission name="android.permission.MODIFY_DAY_NIGHT_MODE"/>
+ <permission name="android.permission.BIND_WALLPAPER"/>
+ </privapp-permissions>
```

M58 — Scanner de code: `/GMS-Test-Suite/Exp+/M58_Code scanner`.

```text
Android_SDK/frameworks/base$ git diff core/res/res/values/config.xml
<!-- Default component for QR code scanner -->
- <string name="config_defaultQrCodeComponent"></string>
+ <string
name="config_defaultQrCodeComponent">com.google.android.gms/.mlkit.barcode.ui.PlatformBarcodeScanningActivityProxy</string>
Android_SDK/frameworks/base$ git diff packages/SystemUI/res/values/config.xml
<!-- The default tiles to display in QuickSettings -->
<string name="quick_settings_tiles_default" translatable="false">
-
wifi,bt,dnd,flashlight,rotation,battery,cell,airplane,night,screenrecord
+
wifi,bt,dnd,flashlight,rotation,battery,cell,qr_code_scanner,airplane,night,screenrecord
</string>
```

M60 — Long pression sur le pouvoir de l'enseignement assistant: `/GMS-Test-Suite/Exp+/M60_Assistant Education`. Le Selector de recherche EAEE-V2 ne doit pas avoir d'icône et ne peut être désactivé (voir configuration EAEE).

```text
Android_SDK/packages/apps/Settings$ git diff src/com/android/settings/applications/ApplicationFeatureProviderImpl.java
keepEnabledPackages.add(euicc.packageName);
}
+
keepEnabledPackages.add("com.google.android.apps.setupwizard.searchselector");
keepEnabledPackages.addAll(getEnabledPackageAllowlist());
```

### 16.14 pannes du firmware userdebug {#1614-userdebug-firmware-failures}

Les cas suivants nécessitent un firmware utilisateur, et non un debug utilisateur.

```text
CtsDrmTestCases
android.drm.cts.DRMTest#testForwardLockAccess
FAILURE: java.lang.RuntimeException: setDataSource failed: status =
0x80000000
CtsOsHostTestCases
android.os.cts.BuildHostTests#testIsSecureUserBuild
FAILURE: org.junit.ComparisonFailure: Must be a user build expected:
<user[debug]> but was:<user[]>
CtsOsTestCases
android.os.cts.BuildVersionTest#testBuildFingerprint
FAILURE: junit.framework.ComparisonFailure: Variant expected:<user[]>
but was:<user[debug]>
CtsPermission2TestCases
android.permission2.cts.PrivappPermissionsTest#privappPermissionsMustBeEnforced
java.lang.AssertionError: ro.control_privapp_permissions is not set to
enforce expected:<enforce> but was:<null>
CtsPermissionPolicyTestCases
android.permissionpolicy.cts.PrivappPermissionsTest#privappPermissionsMustBeEnforced
java.lang.AssertionError: ro.control_privapp_permissions is not set to
enforce expected:<enforce> but was:<null>
```

## 17 Déboguement {#17-debugging}

Certains cas dépendent de la mise en page ou du DPI. Ajuster le DPI ou changer de portrait/paysage avant de tester.

wm density adjusts DPI; user_rotation accepte 0/1/2/3.

```text
wm density *** ## 调节机器dpi
settings get system user_rotation
settings put system user_rotation 1 ## user_rotation值为0/1/2/3
GtsPermissionControllerHostTestCases
android.permissioncontroller.gts.PermissionControllerHostTest#testDenyAppPermissionFragment
FAILURE: java.lang.AssertionError: Expected four atoms reported
```

CTS crée des modes personnels et de travail. Supprimer le profil de travail via Personal → Paramètres → Mot de passe et comptes → Travail → Supprimer le profil de travail.

## 18 Demande de renonciation {#18-waiver-application}

Si le produit ne peut pas satisfaire à une condition d'essai, considérez une exemption Google. Exécutez le cas défaillant seul et fournissez ses résultats et les journaux. Capturer un rapport de bug avec :

```text
adb bugreport
```

Fournir le rapport saisi, p. ex. `bugreport-rk3399_Android12-SQ3A.220705.003.A1-2023-05-10-04-58-08.zip`. Connectez-vous avec un compte `@***.corp-partner.google.com` et appliquez par l'intermédiaire de IssueTracker.

## 19 Annexe A {#19-appendix-a}

La source énumère ces modules comme des exemples connus certifiés GMS/EDLA, et non pas la certification ArmSoM:

| Module | Modèle |
|---|---|
| Appareil photo | AR0230 / Sony IMS 179 |
| WiFi | AP6275P(PCIE) / ap6275S(sdio) |

L'orthographe originale `IMS 179` est conservée; vérifier le modèle de capteur réel.

## 20 Annexe B {#20-appendix-b}

| Emballage d ' essai | Télécharger l'URL | MADA/EDLA requis |
|---|---|---|
| GMS | [https://docs.partner.android.com/gms/building/integrating/gms-download](https://docs.partner.android.com/gms/building/integrating/gms-download) | Y |
| Ligne principale | [https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5](https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5) | Y |
| CTS/CTSV | [https://source.android.com/docs/compatibility/cts/downloads](https://source.android.com/docs/compatibility/cts/downloads) | N |
| VTS/GSI | [https://docs.partner.android.com/gms/testing/vts](https://docs.partner.android.com/gms/testing/vts) | Y |
| STS | [https://drive.google.com/drive/folders/1xqPTtC6MWiQizfFVdG7Ho0f2oGsmH0e-](https://drive.google.com/drive/folders/1xqPTtC6MWiQizfFVdG7Ho0f2oGsmH0e-) | Y |
| GTS | [https://docs.partner.android.com/gms/testing/gts?hl=en](https://docs.partner.android.com/gms/testing/gts?hl=en) | Y |
| GTSV | [https://docs.partner.android.com/gms/testing/gts/gts-verifier?hl=en#download](https://docs.partner.android.com/gms/testing/gts/gts-verifier?hl=en#download) | Source vierge |
| GKI | [https://source.android.com/docs/core/architecture/kernel/gki-release-builds](https://source.android.com/docs/core/architecture/kernel/gki-release-builds) | N |
| APTS | [https://docs.partner.android.com/gms/testing/apts?hl=en](https://docs.partner.android.com/gms/testing/apts?hl=en) | Y |
| GOATS | [https://docs.partner.android.com/gms/testing/goats?hl=en](https://docs.partner.android.com/gms/testing/goats?hl=en) | Y |
| PAB | [https://ci.android.com/builds/branches/aosp-master/grid](https://ci.android.com/builds/branches/aosp-master/grid) | N |
| Liste de contrôle | [https://docs.partner.android.com/gms/policies/overview/manual-checklist?hl=en#](https://docs.partner.android.com/gms/policies/overview/manual-checklist?hl=en#) | Y |
| Patchs de sécurité | [https://drive.google.com/drive/u/0/folders/0B85mEDAGzAbsckRrZFhhV3YwTEk?resourcekey=0-6zNsbY0nWUmYsJO2TF-RZQ](https://drive.google.com/drive/u/0/folders/0B85mEDAGzAbsckRrZFhhV3YwTEk?resourcekey=0-6zNsbY0nWUmYsJO2TF-RZQ) | Source vierge |


| PAB | CTS/VTS |
|---|---|
| aosp-android11-tests-liberté | [Android11](https://ci.android.com/builds/branches/aosp-android11-tests-release/grid?legacy=1&selected-targets=test_suites_arm64) |
| aosp-android12-tests-liberté | [Android12](https://ci.android.com/builds/branches/aosp-android12L-tests-release/grid?legacy=1&selected-targets=test_suites_arm64) |
| aosp-android13-tests-liberté | [Android13](https://ci.android.com/builds/branches/aosp-android13-tests-release/grid?legacy=1&selected-targets=test_suites_arm64) |

L'appendice étiquette Android12 comme aosp-android12-tests-release, mais le PDF hyperlien cible aosp-android12L-tests-release. Les deux sont préservés et distingués. Les cellules MADA/EDLA pour GTSV et les correctifs de sécurité sont vides dans la source; aucune valeur n'est inventée. Les liens des partenaires peuvent nécessiter un accès au compte.

## 21 Anglais V1.3 additions et différences historiques {#21-english-v13-historical-additions-and-differences}

Les documents suivants appartiennent à la source anglaise 2021, ne remplacent pas le chinoisV3.0 et ne sont pas des exigences de certification actuelles. Le matériel partagé est intégré ci-dessus; des exemples de versions uniques et des conflits sont tracés ici.

Anglais pp2–3 requirement Go at2GB or least; PX30 utilise RK3326 sous licence/Android mais PX30 uboot/kernel. Page4 ancienne liste Widevine L1 est RK3288/RK3399; page5 Listes OpteeV2 RK3326/RK3566/RK3568, othersV1. Ne remplacez pas ces anciennes listes par le texte principal plus récent.

Les correctifs de sécurité en anglais pp7–9 sont généralement valables trois mois; l'ancien outil RKTools/windows/KeyBoxWrite_v1.51_0109.zip et Rockchip_User_Guide_KeyWrite_CN.pdf. Le matériel de boîte à clés spécifie un cas CTS, contrairement aux cas GtsEdiHostTest chinois. Android11 media1.5, vieux chemin /tmp/android-cts-media/android-cts-media-1.4. Ces versions restent spécifiques.

STS anglais utilise run sts-engbuild versus chinois sts-dynamic-full; VTS anglais retry est run vts --retry0. Vérifiez la suite réelle, ne mélangez pas. GOATS nécessite Clang et RGA2→RGA2G patch. Anglais p14 BTS depuis2018-04-01, ZIP au lieu de update.img et PHA/3PL/TAM guide sont conservés.

| Historique Android11 plate-forme | Allez-y | Express régulier |
| --- | --- | --- |
| RK3326 | Prêt | WIP |
| RK3566 | Prêt | Prêt |
| RK3368a | WIP | WIP |
| RK3288 | N/A | WIP |
| RK3399 | N/A | WIP |

Les états prêts/WIP/N/A sont des états historiques. Le code source suivant est conservé par la page anglaise pour préserver les anciennes valeurs SDK ; les chevauchements conservent la provenance. Les commentaires de code anglais sont inchangés.

Code source 2 en anglais :

```text
lunch rk3326_rgo-user
```

Code source 3 en anglais :

```text
device/rockchip/rk3326/BoardConfig.mk
PRODUCT_UBOOT_CONFIG := px30
```

```text
https://docs.partner.android.com/gms/building/integrating/gms-download
```

```text
https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5
```

```text
# Initialize with repo
repo init -u https://partner-android.googlesource.com/platform/manifest -b r-aml-prebuilt-release
# Starting synchronize, please check if `.repo/manifests/default.xml` exists.
repo sync -c -j8
```

Code source en français4 :

```text
diff --git a/default.xml b/default.xml
index 7be1f37..01ccba9 100644
--- a/default.xml
+++ b/default.xml
@@ -4,7 +4,7 @@
   <remote name="ohd"
            fetch=".."
            review="https://partner-android-review.googlesource.com/" />
- <default revision="r-aml-prebuilt-release"
+ <default revision="refs/tags/mainline_m_2020_dec_preload_5"
            remote="ohd" />
   <!-- Google-signed Mainline prebuilt module projects !-->
```

```text
BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3
```

```text
BUILD_WITH_EEA := true
BUILD_WITH_EEA_TYPE := type1 (Please config according to your EEA type)
```

Code source français5 :

```text
BUILD_WITH_GOOGLE_MARKET := true
# Only change the following macro when your product has radio
BUILD_WITH_GOOGLE_MARKET_ALL := true
# When creating the user build, please set this macro to false to delete the
Rockchip StressTest tool, otherwise the device may not start normally.
PRODUCT_HAVE_RKAPPS := false
```

```text
diff --git a/device.mk b/device.mk
index 63bb4ac..4340170 100644
--- a/device.mk
+++ b/device.mk
@@ -899,7 +899,7 @@ ifeq ($(strip $(BUILD_WITH_GOOGLE_MARKET)), true)
     OVERRIDE_TARGET_FLATTEN_APEX := true
     PRODUCT_PROPERTY_OVERRIDES += ro.apex.updatable=false
     # 2G A Go
- #TMP_GMS_VAR := $(TMP_GMS_VAR)_2gb
+ TMP_GMS_VAR := $(TMP_GMS_VAR)_2gb
   endif
   ifeq ($(strip $(BUILD_WITH_EEA)),true)
     BUILD_WITH_GOOGLE_MARKET_ALL := true
```

```text
PRODUCT_HAVE_OPTEE := true
```

```text
BOARD_GRAVITY_SENSOR_SUPPORT := true
BOARD_COMPASS_SENSOR_SUPPORT := true
```

```text
BOARD_BLUETOOTH_LE_SUPPORT := false
```

```text
BUILD_WITH_GOOGLE_FRP := true
```

Code source 6 en anglais :

```text
BOARD_AVB_ENABLE := true
```

```text
RKDocs/android/patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

```text
BOARD_USES_AB_IMAGE := true
BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
# Please add the following changes if it does not exist:
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
```

```text
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
+ # The following overlay must be placed after `include
device/rockchip/common/BoardConfig_AB.mk`
+BOARD_SUPER_PARTITION_SIZE := 3263168512
+BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := $(shell expr $(BOARD_SUPER_PARTITION_SIZE) - 4194304)
```

```text
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index b7d433a..a87e2e3 100644
--- a/configs/rk3568_defconfig
+++ b/configs/rk3568_defconfig
@@ -204,6 +204,7 @@ CONFIG_AVB_LIBAVB=y
 CONFIG_AVB_LIBAVB_AB=y
 CONFIG_AVB_LIBAVB_ATX=y
 CONFIG_AVB_LIBAVB_USER=y
+CONFIG_ANDROID_AB=y
 CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
```

Code source 7 en anglais :

```text
device/rockchip/common/BoardConfig.mk:
BOARD_SELINUX_ENFORCING ?= true
```

```text
diff --git a/prebuild.mk b/prebuild.mk
index 28391f6..7f38922 100644
--- a/prebuild.mk
+++ b/prebuild.mk
@@ -4,3 +4,4 @@ $(warning You can disable this by removing this and setting
BOARD_RECORD_COMMIT_
 $(shell test -d .repo && .repo/repo/repo manifest -r -o
$(OUT_DIR)/commit_id.xml)
 -include $(TARGET_DEVICE_DIR)/prebuild.mk
+ROCKCHIP_BUILD_NUMBER := 202001 (Some numbers)
```

```text
build/make:
core/version_defaults.mk
PLATFORM_SECURITY_PATCH := 2020-03-05
```

```text
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index 46440b6..22831d2 100644
```

Code source en français8 :

```text
--- a/configs/rk3568_defconfig
+++ b/configs/rk3568_defconfig
@@ -205,6 +205,10 @@ CONFIG_AVB_LIBAVB=y
 CONFIG_AVB_LIBAVB_AB=y
 CONFIG_AVB_LIBAVB_ATX=y
 CONFIG_AVB_LIBAVB_USER=y
 CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
+CONFIG_ANDROID_WRITE_KEYBOX=y
+CONFIG_ANDROID_KEYMASTER_CA=y
+CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
```

```text
1. A single testcase report from CTS.
2. Device information (Ask 3pl for a template).
3. A file ends with .txt and includes Device ID.
Google Requests to use Device ID to apply the key:
Device ID within the file should meet the following properties:
    1. Unique and cannot be duplicate of another Device IDs within the file
    2. Must be between 1-32 characters in length
    3. Only following characters allowed [a-z][A-Z][0-9][_][-][.]
    4. No whitespaces allowed
Device ID files have the following requirements:
    1. ASCII text file in unix format.
    2. File name should be created with the following characters [a-z][A-Z][0-
9][_][-][.] in a meaningful way (e.g. Make_Model_Date_Quantity.txt)
    3. Must only contain Device IDs. No comments, headers, or other
information
    4. One Device ID per line
    5. No duplicate Device IDs within file
    6. No blank lines
    7. No white spaces
```

Code source en français:

```text
In Ubuntu, you can add the following content to ~/.bashrc or edit the
following into a file such as env, then source env before testing:
export JAVA_HOME=/home/Your_Name/Software/jdk1.8.0_77
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/platform-tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/build-tools/19.0.0:$PATH
```

```text
sudo apt-get install lib32stdc++6 lib32z1
```

```text
$ sudo apt-get install python-dev
```

```text
$ sudo apt-get install python-protobuf
$ sudo apt-get install protobuf-compiler
```

```text
$ sudo apt-get install python-virtualenv
$ sudo apt-get install python-pip
```

```text
$ sudo apt install virtualenv
```

```text
sudo apt autoremove python-virtualenv
sudo apt autoremove virtualenv
sudo ln -sf ~/.local/bin/pip2 /usr/bin/pip
pip install --user virtualenv
```

Code source en français :

```text
Q: Replace your adb/fastboot
A: Take adb as an example, type in the terminal:
whereis adb
$ adb: /home/rockchip/Software/android-sdk-linux/platform-tools/adb
adb kill-server
After confirming the location of adb/fastboot, replace the adb/fastboot binary
```

```text
run cts --shard-count 3 -s SN1 -s SN2 -s SN3
```

```text
CtsKeystoreTestCases
android.keystore.cts.KeyAttestationTest#testEcAttestation
android.keystore.cts.KeyAttestationTest#testRsaAttestation
android.keystore.cts.KeyAttestationTest#testEcAttestation_DeviceLocked
android.keystore.cts.KeyAttestationTest#testRsaAttestation_DeviceLocked
```

Code source anglais :

```text
adb shell settings put global hidden_api_policy 1
```

```text
adb install -r -g CtsVerifier.apk
```

Code source en français:

```text
adb shell appops set com.android.cts.verifier android:read_device_identifiers allow
```

```text
adb shell appops set com.android.cts.verifier MANAGE_EXTERNAL_STORAGE 0
```

```text
$ vi .bashrc
export APE_API_KEY=/path/to/key.json
```

Code source français:

```text
diff --git a/drivers/video/rockchip/rga2/Kconfig b/drivers/video/rockchip/rga2/Kconfig
index efc1ef6..3458051 100644
--- a/drivers/video/rockchip/rga2/Kconfig
+++ b/drivers/video/rockchip/rga2/Kconfig
@@ -1,5 +1,5 @@
 # SPDX-License-Identifier: GPL-2.0
-menu "RGA2"
+menu "RGA2G"
        depends on ARCH_ROCKCHIP
 config ROCKCHIP_RGA2
```

```text
rockchip~rk3326_qgo~rk3326_qgo~10~QD1A.190821.014.C2~201911~user~release-keys$
ls
boot-debug.img boot.img dtbo.img misc.img recovery.img super.img
vbmeta.img
```

Code source en français :

```text
repo init -m Android10_Express.xml
# For Android 11
repo init -m Android11_Express.xml
```

```text
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_Qt/manifests.git -m Android10_Express.xml
# Android 11
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_R/manifests.git -m Android11_Express.xml
```

```text
BUILD_WITH_GOOGLE_GMS_EXPRESS := true
```

Code source en français:

```text
diff --git a/gms-express.xml b/gms-express.xml
index 78f4d99..de93557 100644
--- a/gms-express.xml
+++ b/gms-express.xml
@@ -16,5 +16,5 @@
  -->
  <!-- These are configurations that should exist on GMS Express devices. -->
  <config>
- <feature name="com.google.android.feature.GMSEXPRESS_BUILD " />
+ <feature name="com.google.android.feature.GMSEXPRESS_PLUS_BUILD" />
  </config>
```

```text
patch/frameworks/base/increase_waiting_time_for_setup_wizard.diff
```

```text
patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

## 22 Indice des liens techniques source {#22-source-technical-link-index}

Liens techniques conservés par la page PDF. Certains exigent l'accès au partenaire; aucune connexion ou opération n'a été tentée.

- [CN PDF p.4](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=2#nearby-share)

- [CN PDF p.5](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=3#10_android_go)

- [CN PDF p.5](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=3#64-bit-gms)

- [CN PDF p.11](https://docs.partner.android.com/gms/policies/regional/eea-builds)

- [CN PDF p.17](https://cs.android.com/android/platform/superproject/+/android12-security-release:)

- [CN PDF p.17](https://cs.android.com/android/platform/superproject/+/android13-security-release:)

- [CN PDF p.17](https://cs.android.com/android/platform/superproject/+/android14-security-release:)

- [CN PDF p.26](https://source.android.com/docs/core/ota/apex?authuser=2#vbmeta-signing)

- [CN PDF p.30](https://docs.google.com/document/d/1SK2LvrqvTQDEvK8WlB-EujCVvyEogiz4O83gtNkd_sU/edit)

- [CN PDF p.30](https://docs.partner.android.com/gms/policies/edla/edla-other-form)

- [CN PDF p.54](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=2&hl=zh-cn#app-standby-buckets)

- [CN PDF p.67](https://docs.partner.android.com/gms/building/enterprise/zero-touch/implementing?hl=en#remove-oobconfig)

- [CN PDF p.75](https://docs.partner.android.com/gms/policies/regional/eea-builds?hl=en#v2-build-reqs)

- [CN PDF p.76](https://issuetracker.google.com/)

- [EN PDF p.11](https://support.google.com/androidpartners_gms/answer/9380762?hl=en)

{% endraw %}
