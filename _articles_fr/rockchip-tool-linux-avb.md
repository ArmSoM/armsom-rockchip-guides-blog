---
title: 'Linux SecurityAVB: clés, images de démarrage signées et limites de version'
description: Le paquet Linux AVB fourni documente un ancien arrangement de démarrage vérifié utilisant des certificats et des attributs permanents.
excerpt: Le paquet Linux AVB fourni documente un ancien arrangement de démarrage vérifié utilisant des certificats et des attributs permanents.
translation_key: rockchip-tool-linux-avb
slug: rockchip-tool-linux-avb
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Linux SecurityAVB
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Linux SecurityAVB](/assets/rockchip-tools/flows/linux-avb-en.svg)

## Manuel technique complet Linux AVB V2.2.5 {#complete-linux-avb-v225-technical-manual}

AVB étend une racine de confiance protégée par le matériel via U-Boot aux partitions suivantes telles que le démarrage et la récupération, en vérifiant le code non fiable ou corrompu. Les exigences suivantes sont maintenues pour la plateforme et la mise en page du manuel V2.2.5 2020, sans mélanger les hypothèses SDK les plus récentes.

| Puce | Stockage de sécurité | Noyau | U-Boot | RKBin |
|---|---|---|---|---|
| RK3308 | OTP | ALL | d3a731e | e00dab6 |
| RK3326 | OTP | 4.4 | d3a731e | 20af526 |
| PX30 | OTP | 4.4 | d3a731e | 20af526 |
| RK3328 | OTP | 4.4 | d3a731e | 158ccc6 |
| RK3399 | eFuse | 4.4 | d3a731e | 158ccc6 |
| RK3288 | eFuse | 4.4 | d3a731e | c021945 |
| RK1808 | eFuse | 4.4 | d3a731e | 890556f |

### 1. Préalables {#1-prerequisites}

Les périphériques déverrouillés vérifient toujours boot.img et signalent des erreurs, mais continuent à démarrer; les périphériques verrouillés s'arrêtent sur les images non valides. Ce manuel ne supporte pas les images du noyau compressé. Les puces eFuse-baseded chips required Base SecureBoot.

### 2. Confiance et U-Boot {#2-trust-and-u-boot}

Assurez-vous que trust.img permet une prise en charge sécurisée. Pour `rkbin/RKTRUST/RK3308TRUST.ini`, sélectionné par U-Boot make.sh, changer BL32 SEC de 0 à 1. Les formats TOS tels que RK3288TOS.ini permettent une prise en charge sécurisée par défaut.

```diff
diff --git a/RKTRUST/RK3308TRUST.ini b/RKTRUST/RK3308TRUST.ini
index 0b2839d..51ec627 100644
--- a/RKTRUST/RK3308TRUST.ini
+++ b/RKTRUST/RK3308TRUST.ini
@@ -8,7 +8,7 @@ SEC=1
 PATH=bin/rk33/rk3308_bl31_v2.21.elf
 ADDR=0x00010000
 [BL32_OPTION]
-SEC=0
+SEC=1
 PATH=bin/rk33/rk3308_bl32_v1.12.bin
 ADDR=0x00200000
 [BL33_OPTION]
```

La liste de configuration source n'est pas un jeu permettant de ne pas le faire. OPEE V1 s'applique à rk3288/rk3328/rk3399 et V2 à rk3308/rk3326/px30/rk1808; ils sont mutuellement exclusifs. CRYPTO_V1 s'applique aux puces eFuse telles que rk3399/rk3288 et V2 à rk1808. `CONFIG_ANDROID_AB` est optionnel. Activer le stockage de partitions de sécurité lorsque RPMB est absent. L'adresse et la taille de Fastboot sont des exemples réglables.

```text
# OPTEE support
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y
CONFIG_OPTEE_V2=y
# CRYPTO support
CONFIG_DM_CRYPTO=y
CONFIG_ROCKCHIP_CRYPTO_V1=y
CONFIG_ROCKCHIP_CRYPTO_V2=y
# AVB support
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE=y
CONFIG_ANDROID_AVB=y
CONFIG_ANDROID_AB=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
CONFIG_ROCKCHIP_PRELOADER_PUB_KEY=y
CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK=y
# fastboot support
CONFIG_FASTBOOT=y
CONFIG_FASTBOOT_BUF_ADDR=0x2000000
CONFIG_FASTBOOT_BUF_SIZE=0x08000000
CONFIG_FASTBOOT_FLASH=y
CONFIG_FASTBOOT_FLASH_MMC_DEV=0
```

`CONFIG_ROCKCHIP_PRELOADER_PUB_KEY` et DM_CRYPTO s'appliquent à eFuse. Pour les anciens U-Boot sans ATH_UNLOCK, la source fournit le patch suivant contre commit `46a8a26905fc68e6683b93c97adae0dd9a4e37ba` pour assurer l'exécution de `rk_auth_unlock()`. Comparez cette tache historique avec l'arbre réel. Le deuxième patch supprime skip_initramfs lorsque A/B nécessite Ramdisk ; la source dit qu'il ne peut pas être fusionné dans son maître en raison d'un conflit Android.

```diff
diff --git a/drivers/usb/gadget/f_fastboot.c b/drivers/usb/gadget/f_fastboot.c
index 99d62a6..fec465e 100755
--- a/drivers/usb/gadget/f_fastboot.c
+++ b/drivers/usb/gadget/f_fastboot.c
@@ -1370,7 +1370,7 @@ static void cb_oem(struct usb_ep *ep, struct usb_request *req)
                         fastboot_tx_write_str("FAILThe vboot is disable!");
                 } else {
                         lock_state = 1;
-#ifdef CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK
+#if 1
                         if (rk_auth_unlock((void *)CONFIG_FASTBOOT_BUF_ADDR,
                                            &out_is_trusted)) {
                                 printf("rk_auth_unlock ops error!\n");

diff --git a/common/android_bootloader.c b/common/android_bootloader.c
index 230bf0e..e5c81e6 100644
--- a/common/android_bootloader.c
+++ b/common/android_bootloader.c
@@ -1061,9 +1061,6 @@ int android_bootloader_boot_flow(struct blk_desc *dev_desc,
                  * "skip_initramfs" to the cmdline to make it ignore the
                  * recovery initramfs in the boot partition.
                  */
-#ifdef CONFIG_ANDROID_AB
-               mode_cmdline = "skip_initramfs";
-#endif
                 break;
         case ANDROID_BOOT_MODE_RECOVERY:
                 /* In recovery mode we still boot the kernel from "boot" but
```

Exécutez `./make.sh xxx` pour générer uboot.img, trust.img et loader.bin; `xxx` représente la plate-forme cible.

### 3. Écarts entre les paramètres et les sources {#3-parameter-and-source-discrepancies}

Nécessite une partition vbmeta 1M et système. Renommer Buildroot rootfs vers le système, y compris son nom de partition uuid. Sans eMMC RPMB, la sécurité stocke des informations AVB cryptées ; la prose dit 4M. Les valeurs de source sont conservées : la sécurité `0x00002000` correspond à 4 MiB avec des secteurs de 512 octets, et vbmeta `0x00000800` à 1 MiB. L'adresse d'utilisateur A/B est écrite `0x0065f00`, visiblement incompatible avec la fin précédente; elle n'est pas corrigée silencieusement. Valider la mise en page réelle avant utilisation.

```text
# AVB parameter:
0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00010000@0x0000a000(boot),0x00010000@0x0001a000(recovery),0x00010000@0x0002a000(backup),0x00020000@0x0003a000(oem),0x00300000@0x0005a000(system),0x00000800@0x0035a000(vbmeta),0x00002000@0x0035a800(security),-@0x0035c800(userdata:grow)
uuid:system=614e0000-0000-4b53-8000-1d28000054a9

# AVB and A/B parameter:
0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00004000@0x00008000(misc),0x00010000@0x0000c000(boot_a),0x00010000@0x0001c000(boot_b),0x00010000@0x0002c000(backup),0x00020000@0x0003c000(oem),0x00300000@0x0005c000(system_a),0x00300000@0x0035c000(system_b),0x00000800@0x0065c000(vbmeta_a),0x00000800@0x0065c800(vbmeta_b),0x00002000@0x0065d000(security),-@0x0065f00(userdata:grow)
```

### 4. Quatre rôles clés de l'AVB {#4-four-avb-key-roles}

PRK (Product RootKey) est la racine: sur eFuse, les informations connexes sont vérifiées par la clé Base SecureBoot; OTP utilise le PRK-Hash pré-stocké. PIK est intermédiaire, PSK signe le firmware et PUK déverrouille les périphériques. L'original comprend les références de test; le paquet distribué omet les clés d'échantillon. Protéger les clés de production spécifiques au projet. `-n` supprime avb_keys avant de se régénérer; l'ID du produit est de 16 octets. Les crochets d'angle ci-dessous sont des supports de source, et non pas une entrée littérale de shell.

```text
./avb_user_tool.sh -n <Product ID>
./avb_user_tool.sh -f < /Path/to/PrivateKey.pem >
```

Seule la eFuse a besoin de la deuxième commande pour permanent_attributes_cer.bin, en utilisant la base SecureBoot PrivateKey.pem. Il crée `.setting` et sélectionne eFuse; lors du changement de type de périphérique, vérifiez explicitement `efuse`/`otp`. Préserver tous les fichiers générés ou déverrouiller et les mises à niveau ultérieures peuvent devenir impossibles.

### 5. Signer, paqueter et configurer les flashs {#5-sign-package-and-configure-flashing}

```text
./avb_user_tool.sh -s -b < /path/to/boot.img > -r < /path/to/recovery.img >
```

Omit `-r` sans récupération. Les images signées et vbmeta.img vont à `out`. Paquetez les résultats de l'uboot/trust/loader configurés par AVB, avb_keys et sortez les résultats à travers le flux de travail du firmware. Si Base SecureBoot est également utilisé, signez update.img avec `exclude_boot_sign = True`. Dans Windows RKDevTool ajouter vbmeta et optionnellement la sécurité, effacer les adresses et recharger le paramètre. U-Boot initialise la sécurité ; aucune image n'y est téléchargée. L'état initial est déverrouillé, donc le programmation réussi ne prouve pas le rejet des images invalides.

### 6. Verrouillage, déverrouillage et journal de vérification {#6-lock-unlock-and-verification-log}

Entrez fastboot en utilisant un bouton de démarrage rapide, `reboot fastboot` dans l'OS ou `fastboot usb 0` dans U-Boot. CONFIG_BOOTDELAY peut laisser du temps à Ctrl-C pour entrer dans la console U-Boot. La source offre une option stockée sudo-password; inspecter le stockage des titres de compétence avant utilisation. Programmez les informations racine avec `-d` avant `-l`/`-u`, puis redémarrez. Les valeurs mot de passe/chemin sont des placeholders.

```text
./avb_user_tool.sh --su_pswd < /user/password >
./avb_user_tool.sh -d
./avb_user_tool.sh -l
./avb_user_tool.sh -u

ANDROID: reboot reason: "(none)"
Could not find security partition
read_is_device_unlocked() ops returned that device is LOCKED
```

Les trois dernières lignes sont l'exemple source de Verity. Il dit toujours que la partition de sécurité n'a pas été trouvée; une seule ligne LOCKED ne prouve pas une vérification complète. Évaluer ensemble la configuration RPMB/sécurité et les tests de démarrage de signature invalide. Aucune de ces opérations n'a été effectuée ici.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/linux-avb)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / manuel 2.2.5 | `linux-security-avb-without-keys.zip` | `fc7eae22caeadd51d85723b65451c70e88475a2c9ba7e7f5394ca1314688d17d` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Rockchip_User_Manual_Linux_AVB_EN.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide de développement de démarrage sécurisé Linux Rockchip](/fr/articles/203-rockchip-linux-secure-boot/)
- [Rockchip U-Boot Nextdev Developer Guide: Boot, Drivers, FIT et Configuration de la Plateforme](/fr/articles/157-rockchip-uboot-nextdev/)
- [rk_sign_tool et sign_tool: préparer et vérifier le firmware Rockchip signé](/fr/articles/rockchip-tool-rk-sign-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
