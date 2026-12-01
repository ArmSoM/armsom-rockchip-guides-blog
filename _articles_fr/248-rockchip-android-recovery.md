---
title: Rockchip Android Récupération Guide du développeur
description: Rockchip Android Recovery Developer Guide — OTA, update.img, rkLoader, RKUpdateService, V1.2.0
excerpt: Rockchip Android Récupération Guide du développeur
translation_key: 248-rockchip-android-recovery
slug: 248-rockchip-android-recovery
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- Rockchip
- ArmSoM
- Android
- Récupération
- OTA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android Récupération Guide du développeur

Référence de la plateforme ArmSoM. Source RK-YH-YF-209 V1.2.0 cible Rockchip Android >= 12, principalement des systèmes non-AB. Sa table de produits liste RK3326/RK3399/RK356x/RK3588 et les noyaux 4.19/5.10; le corps ajoute également Android 14 commandes delta-package. Aucune balise BSP commune n'est spécifiée, donc le support de chaque tableau ArmSoM n'est pas implicite. Vérifier la cible BSP Android, partitions, bootloader, touches de signature et configuration du noyau avant l'adaptation. Aucune validation matérielle n'a été effectuée. Flashing, réinitialisation en usine et mise à jour-média création peut effacer les données: sauvegarder et confirmer la cible. Aucun de ces ordres n'a été exécuté ici.

| Chips listés dans la source | Versions en noyau listées dans la source |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588 | 4.19, 5.10 |

## 1. Aperçu général {#1-overview}

Ce guide décrit Rockchip Récupération pour Rockchip Android >= 12. Le mode récupération peut modifier les données internes du périphérique ou le système: installer un nouveau système Android, sauvegarder ou mettre à jour le système existant, ou restaurer les paramètres d'usine. Ce guide couvre principalement les systèmes non-AB. Pour les systèmes AB, voir Rockchip_Developer_Guide_Android_AB_System_Upgrading_CN.

## 2. Construction de paquets en OTA {#2-building-ota-packages}

La fonctionnalité AB est désactivée par défaut sur la plateforme Android Rockchip source. L'activer nécessite une configuration dans Android, U-BOOT et le noyau DTS; voir Rockchip_Developer_Guide_Android_AB_System_Upgrading_CN. Les points suivants concernent principalement les systèmes non-AB.

### 2.1 Introduction en OTA {#21-ota-introduction}

OTA (Over The Air) est le mécanisme standard Android de mise à jour du logiciel. Il prend en charge les mises à jour complètes (paquets complets) et les mises à jour progressives (paquets deleta), appliquées localement ou sur le réseau.

### 2.2 Création d'un paquet complet {#22-creating-a-full-package}

OTA (Over The Air) est le mécanisme standard Android de mise à jour du logiciel. Il prend en charge les mises à jour complètes (paquets complets) et les mises à jour progressives (paquets deleta), appliquées localement ou sur le réseau. Construisez les commandes & #160;: 

```text
非AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage.sh ota
AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage_ab.sh ota
```

Sinon:

```text
非AB时：
build.sh –AUCKuop
AB时：
build.sh -ABUCKuop
```

Le paquet complet rkxxxx-ota-fra.root.zip est généré sous out/target/product/rkxxxx/. Renommer le fichier update.zip et le copier sur une carte T ou un flash interne pour la mise à jour. Chaque plate-forme Android peut également utiliser build.sh ; inclure l'option -o, comme dans l'exemple source build.sh –AUCKuop.

Le firmware de publication doit utiliser ./mkimage.sh ota pour le démarrage du paquet et le noyau ensemble; le noyau n'a pas besoin d'être clignoté séparément. Le firmware de production emballé séparément affecte les mises à jour ultérieures du delta, sauf si une mise à jour du delta n'est pas nécessaire. Lorsque vous faites un emballage update.img avec ./build.sh, utilisez ./build.sh -ou, pas seulement ./build.sh -u.

### 2.3 Création d'un paquet delta {#23-creating-a-delta-package}

Un paquet delta OTA ne contient que des différences et est donc plus petit. Il est principalement utilisé pour l'OTA en ligne, mais prend également en charge les mises à jour locales de cartes T. Il faut un processus de construction manuel spécial:

(1) Relevez le firmware v1 et créez son paquet complet en utilisant:

```text
非AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage.sh ota
AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage_ab.sh ota
```

Sinon:

```text
非AB时：
build.sh –AUCKuop
AB时：
build.sh -ABUCKuop
```

(2) Sauvegarder out/cible/product/rkxxxx/obj/PACKAGING/target_files_intermediates/rkxxx-target_files-fra.xxx.zip sous la forme de rkxxxx-target_files-v1.zip, le paquet de fichiers cibles de base pour v1. Flasher le périphérique avec le micrologiciel généré sous rockdev à l'étape 1 ; c'est essentiel.

(3) Modifier le code du noyau ou Android, libérer v2 et créer son paquet complet en utilisant:

```text
make installclean && make -j16 && make otapackage -j16
```

Sinon:

```text
非AB时：
build.sh –AUCKuop
AB时：
build.sh -ABUCKuop
```

(4) Enregistrer out/cible/product/rkxxxx/obj/PACKAGING/target_files_intermediates/rkxxx-target_files-fra.xxx.zip sous la forme de rkxxxx-target_files-v2.zip, le paquet de base pour v2.

(5) Générer le paquet delta v1-à-v2, par exemple:

```text
./build/tools/releasetools/ota_from_target_files -v -i ./rockdev/v1/rk3588_t-target_files-eng.jdy.zip --block -p ./out/host/linux-x86  ./rockdev/v2/rk3588_t-target_files-eng.jdy.zip  ./rockdev/v1v2.zip
```

Android 13 nécessite python3:

```text
python3 ./build/tools/releasetools/ota_from_target_files -v -i ./rockdev/v1/rk3588_t-target_files-eng.jdy.zip --block -p ./out/host/linux-x86 ./rockdev/v2/rk3588_t-target_files-eng.jdy.zip  ./rockdev/v1v2.zip
```

Pour Android >= 14:

```text
out/host/linux-x86/bin/ota_from_target_files -v -i ./rockdev/V1/rk3588_u-target_files-eng.jdy.zip  --block -p ./out/host/linux-x86 ./rockdev/V2/rk3588_u-target_files-eng.jdy.zip  ./rockdev/v1v2.zip
```

Syntaxe de commande Delta-package :

- ota_from_target_files: générateur de paquets.
- -v -i: le fichier cible précédent utilisé pour la comparaison.
- --block: mise à jour en OTA par blocs.
- -p: environnement de construction d'hôte.
- -K: Clé d'emballage. Android 13 par défaut pour l'appareil/puce/commun/sécurité/testkey; d'autres plateformes Android par défaut pour construire/make/cible/produit/sécurité/testkey.
- Prochain argument positionnel : le fichier cible plus récent.
- Dernier argument positionnel : le paquet delta OTA sortie.

### 2.4 Notes importantes {#24-important-notes}

Le paquet de mise à jour complet et le paquet de fichiers cibles sont différents. Les paquets Delta comparent les paquets de fichiers cibles de deux versions. Par conséquent, chaque version du firmware doit conserver son paquet de fichiers cibles sous obj, son paquet de mise à jour complet et toutes les images générées par ./mkimage.sh ota.

## 3. Mise à jour de rkLoader {#3-updating-rkloader}

Normalement, OTA ne nécessite pas de mise à jour rkloader. Si nécessaire, placez le chargeur pour mettre à jour (le minichargeur utilisé par l'outil clignotant) comme RKLoader.bin en $(TARGET_DEVICE_DIR)/ota/loader. Les emballages en OTA le comprendront. Pour déterminer $(TARGET_DEVICE_DIR), exécutez la source build/envsetup.sh et lunch XXX dans la racine SDK, puis get_build_var TARGET_DEVICE_DIR.

## 4. Mise à jour de update.img directement dans la récupération {#4-updating-updateimg-directly-in-recovery}

Normalement, update.img est clignoté par un outil. Pour l'installer dans la récupération, appelez l'interface de récupération de Rockchip do_rk_mode_update au point approprié dans votre logique d'application. Pour un update.img sur le stockage USB, veillez d'abord à ce que le périphérique USB soit monté, soit vous-même, soit par:

```text
prksdboot->ensure_usb_mounted();
```

Exemple d'utilisation de do_rk_mode_update, en supposant que update.img est sur le stockage USB:

```text
+ auto ui = device->GetUI();
+ InstallResult result = INSTALL_SUCCESS;

+ prksdboot->sdboot_set_bSDBoot(false);
+ prksdboot->sdboot_set_bUsbBoot(true);
+ /*FileName是相对于U盘根目录的路径，比如update.img位于U盘根目录abc子目录下，则设置
FileName为“/abc/update.img”即可*/
+ result = (InstallResult)do_rk_mode_update(FileName, prksdboot, ui);
```

## 5. Configuration {#5-configuration}

### 5.1 Redirection des registres {#51-log-redirection}

1. Les journaux peuvent être écrits à trois destinations : le port série, la carte SD et /cache/recovery/.

2. Configurer amorçable/récupérer/Android.bp:

- -DMogToSerial: sortie vers le port série.
- -DMogToCache: écrire sous /cache/recovery/.
- -DMogToSDCard: écrire recovery.log sur la carte SD.

### 5.2 Rotation de l'écran {#52-screen-rotation}

1. La récupération supporte des rotations de 0°, 90°, 180° et 270°.

2. Modifier device/rockchip/XXXX/BoardConfig.mk. Choisissez une mission :

- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_NONE — aucune rotation.
- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_LEFT — 270°.
- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_RIGHT — 90°.
- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_DOWN — 180°.

### 5.3 Préservation des fichiers {#53-preserving-files}

La source indique que les fichiers enregistrés sous /cache/recovery/Recovery_* ne sont pas supprimés par formatage.

### 5.4 Mise à jour à partir des supports USB/SD NTFS {#54-updating-from-ntfs-usbsd-media}

La source indique que le NTFS n'est pas supporté par défaut en raison de problèmes de propriété intellectuelle et donne pour instruction aux utilisateurs d'obtenir l'autorisation pertinente avant de l'utiliser. Le noyau par défaut ne peut pas monter le stockage USB NTFS, donc la récupération ne peut pas l'utiliser. Pour ajouter le support, activez la configuration du noyau correspondante.

## 6. Procédure de mise à jour {#6-update-procedure}

Rockchip fournit RKUpdateService comme client de mise à jour par défaut pour la validation de la plateforme. Suivez les étapes ci-dessous. Pour les systèmes AB, suivez plutôt Rockchip_Developer_Guide_Android_AB_System_Upgrading_CN.

1. Construisez un paquet OTA comme dans la section 2 et renommez-le update.zip.

2. Copier mise à jour.zip vers la racine du stockage USB/SD ou vers /data/media/0/.

3. Le paquet est détecté automatiquement et une boîte de dialogue de mise à jour s'affiche. Si ce n'est pas détecté, reconnectez le câble USB ou redémarrez.

4. Le périphérique redémarre dans la récupération et installe automatiquement le paquet OTA. Après l'achèvement, il redémarre dans l'écran d'accueil Android.

## 7. Mettre à jour les médias {#7-update-media}

### 7.1 Carte de mise à jour SD {#71-sd-update-card}

Utilisez SDDiskTool pour créer une carte de mise à jour à partir du micrologiciel de production update.img. Sélectionnez la fonction firmware-upgrade, sélectionnez la update.img correspondante, cliquez sur Démarrer la création et attendre. Insérez la carte finie dans le slot et le cycle de puissance du dispositif correspondant. Pour les systèmes AB, définissez UPGRADE_PROGRAM_PARTITION=boot_b dans la configuration SDDiskTool avant la création, puis rouvrez SDDiskTool.

### 7.2 Lecteur de mise à jour USB {#72-usb-update-drive}

Pour utiliser les supports de mise à jour USB, activez d'abord CONFIG_ROCKCHIP_USB_BOOT dans U-Boot, rebâtissez U-Boot et flash qui a configuré U-Boot sur l'appareil. Puis créez le lecteur de mise à jour en utilisant le update.img entièrement construit. Exemple de configuration U-Boot pour rk3588:

```text
diff --git a/configs/rk3588_defconfig b/configs/rk3588_defconfig
index 67a8c357f0..be47518735 100644
--- a/configs/rk3588_defconfig
+++ b/configs/rk3588_defconfig
@@ -234,3 +234,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_ROCKCHIP_USB_BOOT=y
```

Utilisez SDDiskTool pour transformer la production update.img en un lecteur de mise à jour USB. Sélectionnez la mise à jour du firmware, choisissez la update.img correspondante, cliquez sur Démarrer la création et attendre. Insérez le disque fini dans le port matériel et le cycle de puissance correspondants. Pour les systèmes AB, définissez UPGRADE_PROGRAM_PARTITION=boot_b dans la configuration SDDiskTool avant la création et rouvrez SDDiskTool.

## Contrôles de source et de rédaction {#source-and-editorial-checks}

Seul le Rockchip_Developer_Guide_Android_Recovery_CN.pdf chinois de 9 pages a été fourni. Le corps est pages 4-8; page 9 est vide. L'anglais, le russe et l'allemand sont des traductions complètes, et non des éditions sources distinctes. Il n'y a pas de chiffres techniques à extraire. Toutes les valeurs de puces et de noyaux de la table de produits sont conservées dans la déclaration d'applicabilité.

- La commande source `build.sh –AUCKuop` contient U+2013, et non un tiret ASCII. Il est conservé littéralement ; le collage peut échouer dans une coquille. Vérifiez les options de script réelles plutôt que de changer silencieusement la commande source.
- Les enveloppes PDF visuelles dans de longues commandes OTA sont jointes en une seule ligne, préservant les traits d'union littéraux dans `rk3588_t-target_files` et `rk3588_u-target_files`, `v1/v2` minuscule et `V1/V2` majuscule.
- L'exemple do_rk_mode_update conserve les préfixes diff `+` et le commentaire du code chinois. Ce commentaire définit FileName par rapport à la racine USB, par exemple `/abc/update.img`. Il s'agit d'un fragment de patch, pas d'un fichier source exécutable complet.
- La source regroupe `-v -i` sans explications séparées. Les chemins par défaut de testkey sont des exemples de développement, et non des recommandations de production-clé.
- La revendication sur la préservation de `/cache/recovery/Recovery_*` décrit l'implémentation de récupération source, pas tous les formats ou opérations d'effacement. Gardez une sauvegarde externe.
- Les instructions d'autorisation et de soutien par défaut NTFS sont des instructions sources historiques, et non une évaluation juridique actuelle. Vérifiez le PSF réel et l'autorisation applicable.
- La date de couverture/classification, les sections juridiques/contacts, le public et le tableau de révision sont supprimés; la version technique, l'applicabilité et les sept chapitres restent. L'introduction répétée en OTA est présente dans la source et conservée.


Références officielles: [Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/) · [AOSP OTA](https://source.android.com/docs/core/ota/tools) · [AOSP A/B](https://source.android.com/docs/core/ota/ab).

{% endraw %}
