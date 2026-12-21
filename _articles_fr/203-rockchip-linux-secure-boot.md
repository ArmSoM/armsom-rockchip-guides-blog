---
title: Rockchip Linux Secure Boot Developer Guide
description: Guide de développement de démarrage sécurisé de Rockchip Linux — V4.1.1 / V4.0.0
excerpt: Rockchip Linux Secure Boot Developer Guide
translation_key: 203-rockchip-linux-secure-boot
slug: 203-rockchip-linux-secure-boot
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- Bouton sécurisé
- AVB
- FIT
- TEE
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux Secure Boot Developer Guide

D'après RK-KF-YF-379 Chinese V4.1.1 (2025-04-16, 44 pages), comparé à l'anglais V4.0.0 (2024-01-11, 40 pages). Le texte technique en anglais complet est suivi des ajouts chinois plus récents, y compris leur code et leurs tableaux. Couvre tous les chapitres, figures techniques et code; la matière première, le matériel juridique/de contact et l'historique de révision sont exclus. Référence de la plateforme ArmSoM uniquement : aucune validation matérielle n'a été effectuée. Vérifiez la carte, SDK, moyen, chaîne de démarrage et version TEE. La programmation OTP/eFuse est irréversible et peut verrouiller un appareil de façon permanente. N'utilisez jamais des exemples de secrets ou de mots de passe dans la production. Les commandes sont des enregistrements sources, non exécutés ou certifiés sûrs à coller.

| Plateforme (Chinese V4.1.1) | Signature | Moyenne | Configuration de niveau TEE | Notes spéciales |
| --- | --- | --- | --- | --- |
| RK3308 / RK3328 / RK3326 / PX30 / RK3358 | AVB | OTP | Non | Non |
| RK3399 | AVB | EFUSE | Non | Non |
| RK3566 / RK3568 | FIT | OTP | Non | Non |
| RK3588 / RK3576 / RK3562 | FIT | OTP | Oui | Non |
| RV1126 | FIT | OTP | Non | Oui |
| RV1106 / RV1103 / RK3506 | FIT | OTP | Oui | Oui |
| RV1126B | FIT | OTP | Oui | Non |

## 1. Introduction de démarrage sécurisé {#1-secure-boot-introduction}

Secure Boot est un ensemble de processus de vérification conçus pour assurer l'intégrité et la légitimité du firmware fonctionnant sur un appareil. Son objectif principal est d'agir comme mesure de protection contre l'injection malveillante de logiciels par des tiers non autorisés. En activant Secure Boot, si la partition protégée est altérée, le périphérique générera une erreur ou même arrêtera son fonctionnement. Secure Boot protège principalement la partition pré-démarrage du système. Pour les partitions système et utilisateur, ce document fournit des schémas de chiffrement et de vérification de partition.

|  | Système-Vérité | Chiffrement système |
| --- | --- | --- |
| Sur disque | Effacer le texte | Chiffre |
| Clé système | Clé publique Cleartext dans Boot.img (formule source; voir clarification root-hash) | Clé chiffrée dans le RPMB [1] |
| Anti-copie | Non | Oui |
| Anti-tamper | Oui; des changements non autorisés causent des erreurs d'E/S | Oui dans la source; les modifications produisent un déchiffrement incorrect, et non une garantie d'intégrité authentifiée |

Avant de procéder, consultez la version produit pour connaître la classification des plateformes de puces. Différentes plateformes ont des ressources de puces différentes et adoptent différentes stratégies de sécurité. Lire les sections pertinentes selon la classification. Ce document est basé sur le SDK général et vise à aider les clients à construire une solution de sécurité du firmware à partir de zéro. De plus, il fournit des scripts pour aider les clients à gérer et rationaliser le processus de construction d'un firmware sécurisé.

### 1.1 Processus de démarrage sécurisé Linux {#11-linux-secure-boot-process}

![Guide du développeur de démarrage sécurisé de Linux Rockchip — fr 6](/docs/rockchip-linux-secure-boot/assets/en-p006-figure-01.webp)

Le diagramme ci-dessus illustre le processus de vérification de Bootrom du chargeur, et le processus de vérification pour d'autres firmware est similaire. En résumé, un paquet de firmware signé est composé de firmware (Code OBM) + Signature numérique + Clé publique. La signature numérique et la clé publique sont ajoutées par l'outil de signature. En termes de stockage, le firmware signé est placé sur eMMC ou Flash, tandis que le Hash à clé publique est stocké dans OTP (eFuse) de la puce. Pendant le démarrage, la clé publique du firmware est vérifiée en utilisant le hachage en OTP, puis la signature numérique est vérifiée en utilisant la clé publique. Ce processus assure la liaison de la puce avec le code signé. Pour plus de détails, veuillez consulter la rubrique « Rockchip-Secure-Boot-Application-Note-V1.9.pdf ».

![Guide de développement de démarrage sécurisé de Rockchip Linux — fr 7](/docs/rockchip-linux-secure-boot/assets/en-p007-figure-01.webp)

Note : Le firmware Trust est au même niveau que le firmware Uboot, tous deux vérifiés par SPL ou Loader, suivant le même processus de vérification qu'Uboot. Sur les nouvelles plateformes de puces, le firmware Trust a été intégré au firmware Uboot. Selon les règles ci-dessus, chaque firmware utilise le même ensemble de clés pour la signature, Il n'exige que l'écriture d'un Hash à clé publique à OTP/eFuse. Ensuite, chaque firmware vérifie le firmware suivant en cascade à l'aide de la Hash à clé publique, formant une chaîne de confiance pour s'assurer que le firmware dans la chaîne est à la fois intact et légitime. Le code principal pour Secure Boot est fourni par U-boot, assurant la sécurité du firmware derrière U-boot. La vérification ou le chiffrement du système est géré par Ramdisk (se reporter à la section Sécurité du système).

### 1.2 Stockage sécurisé {#12-secure-storage}

Pour renforcer la sécurité de la chaîne de confiance, la racine de confiance de la chaîne doit être stockée dans un module matériel et établir un état de liaison solide avec le matériel. En plus du stockage root de confiance, la plate-forme Linux fournit plusieurs zones de stockage de sécurité pour les clients de stocker des informations personnalisées:

| Zone de stockage | Descriptif |
| --- | --- |
| OTP / eFuse | À l'intérieur du SoC; programmation irréversible de fusible. Miniloader/SPL peut programmer OTP; eFuse nécessite des outils PC. Historique de la liste anglaise : eFuse RK3399/RK3288; OTP RK3308/RK3326/PX30/RK3328. La capacité varie, généralement seulement une ou deux clés. |
| RPMB | partition physique eMMC, invisible comme un système de fichiers; l'accès SoC/TEE authentifié seulement, chiffré, ne peut pas être monté. |
| Partition de sûreté | La partition flash logique remplaçant le RPMB absent; chiffré et accessible par TEE, ne peut pas être montée. Une effacement forcée est possible. Anglais V4.0.0 dit que TEE échoue et Secure Boot ne peut pas démarrer; chinois V4.1.1 dit plutôt que TEE réinitialise et que les anciens contenus sont perdus. |

Remarque : Puisque OTP (eFuse) est principalement utilisé en interne par Rockchip, les informations de sécurité des clients devraient prioriser d'autres domaines tels que RPMB/Sécurité. Si des exigences particulières sont requises, veuillez demander les informations correspondantes par le canal commercial.

## 2. Secure Boot {#2-secure-boot}

Dans le système Linux, il y a deux schémas Secure Boot : le schéma FIT et le schéma AVB. Les effets des deux régimes sont les mêmes, mais ils ne peuvent pas être utilisés de manière interchangeable. Veuillez consulter la section Version du produit pour savoir quel schéma adopter pour chaque puce en particulier.

### 2.1 FIT {#21-fit}

FIT (Flattened Image Tree) est une solution de démarrage prise en charge par U-Boot pour un nouveau type de firmware, il prend en charge l'emballage et la vérification de plusieurs images. FIT utilise un fichier source d'image pour décrire l'information image et génère finalement un blob d'image (Flattened Image Tree Blob) à l'aide de l'outil mkimage. Le fichier suit les règles de syntaxe de DTS (Device Tree Source), offrant une grande flexibilité et une compatibilité directe avec la bibliothèque libfdt et les outils connexes. Il est également livré avec un nouvel ensemble de méthodes de vérification de sécurité. Pour plus d'informations sur le FIT, voir le chapitre 12 du Rockchip_Developer_Guide_UBoot_Nextdev .

#### 2.1.1 Génération de clés {#211-keys-generation}

Exécutez les trois commandes suivantes dans le projet U-Boot pour générer une paire de clés RSA pour la signature. En règle générale, ce processus ne doit être effectué qu'une seule fois. Par la suite, utilisez cette paire de clés pour signer et vérifier le firmware. Veuillez les manipuler et les stocker en toute sécurité.

```text
# 1. The directory where the key is placed: keys
mkdir -p keys

# 2. Use Rockchip's "rk_sign_tool" tool to generate RSA2048 private keys,
privateKey.pem and publicKey.pem, rename and store them as keys/dev.key and
keys/dev.pubkey respectively. The command is:
../rkbin/tools/rk_sign_tool kk --bits 2048 --out .
ln -s privateKey.pem keys/dev.key
ln -s publicKey.pem keys/dev.pubkey

# 3.Use -x509 and the private key to generate a self-signed certificate:
keys/dev.crt (the effect is essentially the same as the public key)
openssl req -batch -new -x509 -key keys/dev.key -out keys/dev.crt
```

Si le message d'erreur est qu'il n'y a pas de fichier .rnd dans le répertoire utilisateur: Impossible de charger /home4/cjh//.rnd dans RNG 140522933268928:error:2406F079:random number generator:RAND_load_file:N'ouvrez pas le fichier:../crypto/rand/randfile.c:88:Filename=/home4/cjh//.rnd Veuillez créer manuellement d'abord: touch ~/.rnd Use Les clés/ pour voir les résultats:

```text
dev.crt dev.key dev.pubkey
```

Note: Les noms ci-dessus des "clés", "dev.key", "dev.crt" et "dev.pubkey" sont fixés et ne doivent pas être modifiés. Comme ces noms ont été définis statiquement dans son fichier, l'emballage échouera s'ils sont modifiés.

#### 2.1.2 Configuration {#212-configuration}

Ouvre la configuration suivante du fichier defconfig d'U-Boot :

```text
# Required
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y

# Optional
CONFIG_FIT_ROLLBACK_PROTECT=y       # boot.img Rollback protect
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y   # uboot.img Rollback protect
```

Il est recommandé de sélectionner les configurations par "make menuconfig" puis de mettre à jour le fichier defconfig original avec "make savedefconfig". De cette façon, vous pouvez éviter les dépendances incorrectes causées par l'imposition de la configuration defconfig, ce qui entraîne à son tour une défaillance de compilation.

#### 2.1.3 Compilation des boots en U et signature du micrologiciel {#213-u-boot-compilation-and-firmware-signing}

Lors de la compilation U-Boot, boot.img, recovery.img, loader.bin et uboot.img sont signés simultanément. Par conséquent, avant la compilation, il est nécessaire de déterminer les emplacements de boot.img et recovery.img à signer. (1) Commandes de base (non-remorque) :

```text
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img
```

Résultat de compilation:

```text
#......
# After compilation is completed, generate signed uboot.img, boot.img and
recovery.img.
start to sign rv1126_spl_loader_v1.00.100.bin
# ......
sign loader ok.
# ......
Image(signed, version=0):  uboot.img (FIT with uboot, trust...) is ready
Image(signed, version=0):  recovery.img (FIT with kernel, fdt, resource...) is
ready
Image(signed, version=0):  boot.img (FIT with kernel, fdt, resource...) is ready
Image(signed):  rv1126_spl_loader_v1.05.106.bin (with spl, ddr, usbplug) is ready
pack uboot.img okay! Input: /home4/cjh/rkbin/RKTRUST/RV1126TOS.ini

Platform RV1126 is build OK, with new .config(make rv1126-secure_defconfig)
```

(2) Commande étendue 1: Si l'anti-rollback est activé, le paramètre de runback doit être ajouté à (1) ci-dessus. Par exemple:

```text
// Specify the minimum version numbers of uboot.img, boot.img and recovery.img as
10, 12 and 12 respectively.
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --
rollback-index-uboot 10 --rollback-index-boot 12 --rollback-index-recovery 12
```

Résultat de compilation:

```text
...

// After the compilation is completed, the signed uboot.img, boot.img and
recovery.img are generated, and include the anti-rollback version number.
start to sign rv1126_spl_loader_v1.00.100.bin
......
sign loader ok.
......
Image(signed, version=0, rollback-index=10):  uboot.img (FIT with uboot, trust)
is ready
Image(signed, version=0, rollback-index=12):  recovery.img (FIT with kernel, fdt,
resource...) is ready
Image(signed, version=0, rollback-index=12):  boot.img (FIT with kernel, fdt,
resource...) is ready
Image(signed):  rv1126_spl_loader_v1.00.100.bin (with spl, ddr, usbplug) is ready
```

(3) Commande étendue 2: Si vous voulez graver le hash de la clé publique en OTP/eFUSE, vous devez ajouter le paramètre --burn-key- hash à la (1) ou (2) ci-dessus. Par exemple:

```text
# Specify the minimum version numbers of uboot.img, boot.img and recovery.img as
10, 12 and 12 respectively.
# Require burning the public key hash into OTP/eFUSE in the SPL stage.
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --
rollback-index-uboot 10 --rollback-index-boot 12 --rollback-index-recovery 12 --
burn-key-hash
```

Après avoir activé le retour en arrière, le numéro de version mis à jour ne doit pas être inférieur à la version précédente (peut être identique), sinon le système n'autorisera pas le résultat de compilation du démarrage:

```text
#......
# Enable burn-key-hash
### spl/u-boot-spl.dtb: burn-key-hash=1

# After compilation is completed, generate signed uboot.img, boot.img and
recovery.img, and include the anti-rollback version number.
start to sign rv1126_spl_loader_v1.00.100.bin
# ......
sign loader ok.
# ......
Image(signed, version=0, rollback-index=10):  uboot.img (FIT with uboot, trust)
is ready
Image(signed, version=0, rollback-index=12):  recovery.img (FIT with kernel, fdt,
resource...) is ready
Image(signed, version=0, rollback-index=12):  boot.img (FIT with kernel, fdt,
resource...) is ready
Image(signed):  rv1126_spl_loader_v1.00.100.bin (with spl, ddr, usbplug) is ready
```

Lorsque vous activez sur l'appareil, vous devriez voir l'impression SPL : « RSA : Écrire le hachage de la clé avec succès. » Remarque : Si le hachage de la clé publique est brûlé, cela n'affectera que si Maskrom vérifie le chargeur et une fois brûlé, il ne peut pas être révoqué. Le processus de vérification pour le chargeur, U-Boot et les étapes subséquentes demeure cohérent. Par conséquent, pendant la phase de débogage, il est conseillé de ne pas utiliser "burn-key-hash". (4) Commande étendue 3: FIT Firmware Signing Extended Command 3 Pour la commodité de mettre à jour le démarrage et la récupération, U-Boot prend également en charge la signature du démarrage ou du firmware de récupération séparément. Il nécessite une compilation complète du firmware U-Boot avec signature au moins une fois avant.

```text
./make.sh rv1126 --spl-new
# Before compilation, ensure that U-Boot has been compiled at least once with
signing enabled.

./scripts/fit.sh --boot_img boot.img            # Sign boot.img separately
./scripts/fit.sh --recovery_img recovery.img    # Sign recovery.img separately
```

Veuillez vous assurer que U-boot contient les scripts: fit.sh: repack boot / recovery individually patch (Modifier-Id: Ib9c0396625971469e13e8092d233e2aea5714486) (5) Notes: --boot_img : Facultatif. Spécifie la boot.img à signer. --recovery_img : Facultatif. Spécifie la recovery.img à signer. --rollback-index-uboot , --rollback-index-boot , --rollback-index-recovery : Facultatif. Spécifie les numéros de version anti-rollback. --spl-new : Si ce paramètre n'est pas inclus dans la commande compilation, il utilisera le fichier spl de rkbin pour générer le chargeur par défaut. Sinon, il utilisera le fichier spl compilé pour le moment pour emballer le chargeur.

Comme le u-boot-spl.dtb doit contenir la clé publique RSA (fournie par les utilisateurs), le SDK publié par Rockchip ne soumettra pas les fichiers spl qui prennent en charge le démarrage sécurisé du dépôt rkbin. Par conséquent, les utilisateurs doivent spécifier le paramètre --spl-new lors de la compilation. Cependant, les utilisateurs peuvent aussi soumettre leur propre version spl au projet rkbin, et après cela, ils n'ont pas besoin de spécifier ce paramètre lors de la compilation du firmware. Ils peuvent utiliser cette version stable du fichier spl à chaque fois. Après la compilation, trois fichiers firmware seront générés : chargeur, uboot.img, boot.img. Tant que la clé RSA reste inchangée, elle est autorisée à mettre à jour individuellement l'un de ces fichiers firmware.

#### 2.1.4 Activer le journal {#214-enable-log}

La configuration du firmware est normale. Gravez la clé Hash dans le OTP selon "Key Hash". Vous verrez le journal suivant.

```text
...
Trying to boot from MMC1
//SPL completes signature verification
sha256,rsa2048:dev+
// Anti-rollback detection: The current uboot.img firmware version number is 10,
and the minimum version number of this device is 9
rollback index: 10 >= 9, OK
// SPL completes hash verification of each sub-mirror
### Checking optee ... sha256+ OK
### Checking uboot ... sha256+ OK
### Checking fdt ... sha256+ OK

Jumping to U-Boot via OP-TEE
I/TC:
E/TC:0 0 plat_rockchip_pmu_init:2003 0
E/TC:0 0 plat_rockchip_pmu_init:2006 cpu off
E/TC:0 0 plat_rockchip_pmusram_prepare:1945 pmu sram prepare 0x14b10000 0x8400880
0x1c
E/TC:0 0 plat_rockchip_pmu_init:2020 pmu sram prepare
E/TC:0 0 plat_rockchip_pmu_init:2056 remap
I/TC: OP-TEE version: 3.6.0-233-g35ecf936 #1 Tue Mar 31 08:46:13 UTC 2020 arm
I/TC: Next entry point address: 0x00400000
I/TC: Initialized
......
### Loading kernel from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   // Uboot completes signature verification
   Verifying Hash Integrity ... sha256,rsa2048:dev+ OK
   // Anti-rollback detection: The current boot.img firmware version number is
22, and the minimum version number of this device is 21
   Verifying Rollback-index ... 22 >= 21, OK
   Trying 'kernel' kernel subimage
......
   Verifying Hash Integrity ... sha256+ OK  // hash verification of kernel is
completed
### Loading ramdisk from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   Trying 'ramdisk' ramdisk subimage
......
```

```text
   Verifying Hash Integrity ... sha256+ OK  // hash verification of ramdisk is
completed
   Loading ramdisk from 0x3dd3d4c0 to 0x0a200000
### Loading fdt from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   Trying 'fdt' fdt subimage
......
   Verifying Hash Integrity ... sha256+ OK // hash verification of Fdt is
completed
   Loading fdt from 0x3d812ec0 to 0x08300000
   Booting using the fdt blob at 0x8300000
   Loading Kernel Image from 0x3d8234c0 to 0x02008000 ... OK
   Using Device Tree in place at 08300000, end 0831359d
Adding bank: 0x00000000 - 0x08400000 (size: 0x08400000)
Adding bank: 0x0848a000 - 0x40000000 (size: 0x37b76000)
Total: 236.327 ms

Starting kernel ...
```

Le remplacement de tout firmware non signé entraînera l'incapacité du système à démarrer correctement.

### 2.2 AVB {#22-avb}

AVB (Android Verified Boot) est principalement utilisé dans le système Android et établit une chaîne de confiance complète autour du firmware U-Boot, à partir d'une racine de confiance protégée par le matériel et s'étendant jusqu'au chargeur de démarrage et les partitions avant et après U-Boot (comme les partitions de démarrage ou de récupération). Sur les systèmes Linux, en raison de l'absence de composants du système Android, AVB est recadré pour effectuer la vérification uniquement pour les partitions de démarrage et de récupération. La vérification de Loader à U-Boot est gérée par la solution propriétaire de RK.

#### 2.2.1 Génération des clés {#221-keys-generation}

La vérification de Loader à U-Boot est complétée par la solution propriétaire de RK, qui nécessite de générer un ensemble de paires de clés RSA, la même sa la solution FIT, s'il vous plaît se référer à la génération de clés FIT. En outre, AVB comprend les quatre clés suivantes: Product RootKey (PRK): La clé racine d'AVB, vérifiée par la clé de base Secure Boot dans les appareils eFuse. Dans les périphériques OTP, il est directement lu à partir des informations PRK-Hash pré-stockées dans OTP. Clé intermédiaire du produit (PIK): Une clé intermédiaire avec des rôles intermédiaires. Clé de signature du produit (PSK): Utilisé pour signer le firmware. Clé de déverrouillage du produit (PUK): Utilisé pour déverrouiller l'appareil.

![Guide de développement de démarrage sécurisé de Linux Rockchip — fr 15](/docs/rockchip-linux-secure-boot/assets/en-p015-figure-01.webp)

AVB dérive une série de fichiers basés sur ces quatre touches, comme montré dans l'image ci-dessus. Pour plus de détails, consultez la documentation open source de Google AVB :https://android.googlesource.com/platform/ext ernal/avb/+/master/README.md. Par rapport à l'AVB original, sur Linux, nous nous sommes surtout concentrés sur l'extraction de la fonctionnalité de vérification du firmware de base d'AVB. Pour l'adapter à la plateforme Rockchip sur les appareils eFuse, nous avons en outre généré permanent_attributes_cer.bin . Cela nous permet d'économiser de l'espace dans eFuse en vérifiant directement les informations permanent_attributes.bin en utilisant la clé publique du chargeur, sans avoir à les stocker dans eFuse. Un ensemble de certificats et de clés de test est déjà disponible sous tools/linux/Linux_SecurityAVB/avb_keys . Vous pouvez les utiliser pendant la phase de débogage pour plus de commodité. Cependant, pour le produit final, veuillez les remplacer par vos propres clés privées. Vous pouvez les générer en suivant les étapes ci-dessous.

```text
cd tools/linux/Linux_SecurityAVB/
touch avb_keys/temp.bin

# Input 16 bytes product id, like "0123456789ABCDE"
# Or use random id,
# head -c 16 /dev/urandom | od -An -t x | tr -d ' \n' > avb_keys/product_id.bin
echo -n $PRODUCT_ID > avb_keys/product_id.bin

# Generate test keys.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_prk.pem
```

```text
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_psk.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_pik.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_puk.pem

# Generate certificate.bin and metadata.
python scripts/avbtool make_atx_certificate --output=avb_keys/pik_certificate.bin
--subject=avb_keys/temp.bin --subject_key=avb_keys/testkey_pik.pem --
subject_is_intermediate_authority --subject_key_version 42 --
authority_key=avb_keys/testkey_prk.pem
python scripts/avbtool make_atx_certificate --output=avb_keys/psk_certificate.bin
--subject=avb_keys/product_id.bin --subject_key=avb_keys/testkey_psk.pem --
subject_key_version 42 --authority_key=avb_keys/testkey_pik.pem
python scripts/avbtool make_atx_certificate --output=avb_keys/puk_certificate.bin
--subject=avb_keys/product_id.bin --subject_key=avb_keys/testkey_puk.pem --
usage=com.google.android.things.vboot.unlock --subject_key_version 42 --
authority_key=avb_keys/testkey_pik.pem
python scripts/avbtool make_atx_metadata --output=avb_keys/metadata.bin --
intermediate_key_certificate=avb_keys/pik_certificate.bin --
product_key_certificate=avb_keys/psk_certificate.bin

# Generate permanent_attributes.bin
python scripts/avbtool make_atx_permanent_attributes --
output=avb_keys/permanent_attributes.bin --product_id=avb_keys/product_id.bin --
root_authority_key=avb_keys/testkey_prk.pem

# If eFuse device used, generate permanent_attributes.bin.
openssl dgst -sha256 -out avb_keys/permanent_attributes_cer.bin -sign dev.key
avb_keys/permanent_attributes.bin
```

Par conséquent, les clés de solution AVB comprennent les deux parties suivantes, situées dans deux répertoires:

```text
PC:~/SDK$ tree u-boot/keys/
.
├── dev.key
└── dev.pubkey

PC:~/SDK$ tree tools/linux/Linux_SecurityAVB/avb_keys
.
├── metadata.bin
├── permanent_attributes.bin
├── pik_certificate.bin
├── product_id.bin
├── psk_certificate.bin
├── puk_certificate.bin
├── testkey_pik.pem
├── testkey_prk.pem
├── testkey_psk.pem
└── testkey_puk.pem
# testkey_*.pem is the key of AVB, and the other bin files are key certificates
derived from the AVB key according to specific uses.
```

#### 2.2.2 Configuration {#222-configuration}

2.2.2.1 Confiance

Entrez rkbin/RKTRUST, prenez RK3308 comme exemple, trouvez RK3308TRUST.ini et changez :

```text
[BL32_OPTION]
SEC=0
```

Pour :

```text
[BL32_OPTION]
SEC=1
```

BL32_OPTION est activé par défaut dans la fiducie au format TOS, comme RK3288TOS.ini

2.2.2.2 Bouton en U

U-boot nécessite les fonctionnalités suivantes:

```text
# OPTEE support
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y           #RK312x/RK322x/RK3288/RK3228H/RK3368/RK3399 and V2
are mutually exclusive
CONFIG_OPTEE_V2=y           #RK3308/RK3326 and V1 are mutually exclusive

# CRYPTO support
CONFIG_DM_CRYPTO=y          # IT is required for eFuse device
CONFIG_ROCKCHIP_CRYPTO_V1=y # For eFuse devices,For example, RK3399/RK3288,
select according to chip
CONFIG_ROCKCHIP_CRYPTO_V2=y # eFuse device, For example, RK1808, select according
to chip
# AVB support
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE=y
CONFIG_ANDROID_AVB=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y # For a non-eMMC device, to enable
it, a security partition must exist.
CONFIG_ROCKCHIP_PRELOADER_PUB_KEY=y          # Only available for eFuse devices
CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK=y

#fastboot support
CONFIG_FASTBOOT=y
CONFIG_FASTBOOT_BUF_ADDR=0x2000000           # Can be modified if necessary
CONFIG_FASTBOOT_BUF_SIZE=0x08000000          # Can be modified if necessary
CONFIG_FASTBOOT_FLASH=y
CONFIG_FASTBOOT_FLASH_MMC_DEV=0
```

Sur certaines plateformes, fastboot n'est pas activé par défaut dans la configuration U-boot. Lors d'un démarrage normal, vous pouvez afficher l'état de la mémoire actuelle en maintenant Ctrl-M . Pour configurer manuellement CONFIG_FASTBOOT_BUF_* , assurez-vous que l'adresse et la taille de départ ne soient pas en conflit avec la configuration actuelle de la mémoire. Utilisez ./make.sh xxxx pour générer uboot.img , trust.img , et loader.bin .

2.2.2.3 Paramètres

La vbmeta est un élément obligatoire dans la table de partition, et la partition de sécurité peut être ajoutée en option selon le matériel : La partition de vbmeta stocke les informations de signature pour les partitions cibles et a une taille de 1M. La partition de sécurité est généralement utilisée comme alternative à RPMB. Si le périphérique n'a pas RPMB sur les périphériques non eMMC, cette partition doit être ajoutée avec une taille de 4M. Si CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION est activé, l'utilisation de la partition de sécurité est imposée. Par conséquent, une répartition type de tableau de partition peut être la suivante:

```text
# AVB parameter:
0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(
misc),0x00010000@0x0000a000(boot),0x00010000@0x0001a000(recovery),0x00010000@0x0
002a000(backup),0x00020000@0x0003a000(oem),0x00300000@0x0005a000(system),0x00000
800@0x0035a000(vbmeta),0x00002000@0x0035a800(security),-
@0x0035c800(userdata:grow)
uuid:system=614e0000-0000-4b53-8000-1d28000054a9
```

Lors du téléchargement, le nom de la partition sur l'outil de téléchargement doit être modifié simultanément. Après modification, parameter.txt doit être rechargé.

#### 2.2.3 Signature du micrologiciel {#223-firmware-signature}

Le rk_sign_tool est utilisé pour signer Loader, Uboot et Trust

```text
export RK_SIGN_TOOL=${SDK_DIR}/rkbin/tools/rk_sign_tool
export KEYS=${SDK_DIR}/u-boot/keys    # Keys generates chapters. The key is
stored under uboot/keys by default,.
${RK_SIGN_TOOL} cc --chip $CHIP
${RK_SIGN_TOOL} lk --key $KEYS/dev.key --pubkey $KEYS/dev.pubkey

${RK_SIGN_TOOL} sl --loader < path to loader.bin >
${RK_SIGN_TOOL} si --img < path to trust.img or uboot.img >
```

La signature par défaut ne brûle pas le Hash de la clé publique OTP, ce qui facilite le débogage. Pour graver OTP Public Key Hash, vous devez ajouter sign_flag=0x20 dans ${SDK_DIR}/rkbin/tools/setting.ini L'avabtool est utilisé pour signer le démarrage et la récupération:

```text
# Sign boot.img
IMAG=boot.img # path to boot.img
SIZE=`ls ${IMAGE} -l | awk '{printf $5}'`
SIZE=$[(SIZE / 4096 + 18) * 4096] # Align 4K
python scripts/avbtool add_hash_footer --image ${IMAGE} --partition_size ${SIZE}
--partition_name boot --key avb_keys/testkey_psk.pem --algorithm SHA512_RSA4096
# Generate the boot.img with signed information

python scripts/avbtool make_vbmeta_image --public_key_metadata
avb_keys/metadata.bin --include_descriptors_from_image ${IMAGE} --algorithm
SHA256_RSA4096 --rollback_index 0 --key avb_keys/testkey_psk.pem  --output
out/vbmeta.img
# Generated the out/vbmeta.img corresponding to boot.img

# Sign recovery.img
IMAG=recovery.img # path to recovery.img
SIZE=$(get_from_parameter) # Get the size of the recovery partition from
parameter. Partition size must be 4K aligned.
python scripts/avbtool add_hash_footer --image ${IMAGE} --partition_size ${SIZE}
--partition_name boot --key avb_keys/testkey_psk.pem --algorithm SHA512_RSA4096 -
-public_key_metadata avb_keys/metadata.bin
# Generate recovery.img with signed information. Recovery does not need to be
bound to vbmeta and comes with metadata information.
```

#### 2.2.4 Processus de gravure des clés AVB {#224-avb-keys-burning-process}

Le firmware AVB permet au périphérique de fonctionner dans les deux états de Lock et Delock : Verrouillage : Le périphérique subit une vérification stricte du firmware, et si la vérification du firmware échoue, le processus de démarrage sera arrêté. Ce mode est adapté à la production. Déverrouillage : L'appareil fonctionne en mode de vérification du firmware flexible, où il émet un avertissement d'erreur lors de la défaillance de vérification du firmware, mais ne s'arrête pas au processus de démarrage. Ce mode est adapté aux fins de débogage. Ces deux états de verrouillage d'AVB peuvent être modifiés en mode "fastboot". Par conséquent, après avoir gravé le firmware AVB, l'appareil doit être redémarré, entré en mode fastboot, et combiné avec des commandes PC fastboot pour graver les clés AVB dans l'appareil et le verrouiller pour obtenir une protection de sécurité. Selon la version U-boot, certaines versions peuvent entrer directement en mode fastboot lorsque AVB est démarré, tandis que d'autres peuvent démarrer directement dans le système. Si l'appareil démarre directement dans le système, vous pouvez utiliser la commande de démarrage rapide pour forcer l'appareil en mode démarrage rapide. En mode fastboot, utilisez les commandes suivantes pour graver les touches AVB et verrouiller le périphérique.

```text
cd ${SDK_DIR}/tools/linux/Linux_SecurityAVB

# download permanent_attributes.bin
./scripts/fastboot stage avb_keys/permanent_attributes.bin
./scripts/fastboot oem fuse at-perm-attr

# If eFuse device:
./scripts/fastboot stage avb_keys/permanent_attributes_cer.bin
./scripts/fastboot oem fuse at-rsa-perm-attr

# Lock device
./scripts/fastboot oem at-lock-vboot
```

Une fois le verrou réussi, puis redémarré, vous pouvez voir le journal suivant :

```text
ANDROID: reboot reason: "(none)"
read_is_device_unlocked() ops returned that device is LOCKED
```

Si vous devez déverrouiller l'appareil, utilisez la commande suivante :

```text
./scripts/fastboot oem at-get-vboot-unlock-challenge
./scripts/fastboot get_staged raw_unlock_challenge.bin
python ./scripts/avb-challenge-verify.py raw_unlock_challenge.bin
avb_keys/product_id.bin # Generate unlock_challenge.bin
python ./scripts/avbtool make_atx_unlock_credential --
output=unlock_credential.bin --
intermediate_key_certificate=avb_keys/pik_certificate.bin --
unlock_key_certificate=avb_keys/puk_certificate.bin --
challenge=unlock_challenge.bin --unlock_key=$KEYS/testkey_puk.pem
./scripts/fastboot stage unlock_credential.bin
./scripts/cmd_fastboot oem at-unlock-vboot
```

#### 2.2.5 Activer le journal {#225-enable-log}

Après avoir complètement brûlé le firmware AVB et verrouillé l'appareil, vous pouvez voir la sortie suivante:

```text
DDR Version V1.31 20210118
...
Boot1 Release Time: Mar 29 2021 14:15:15, version: 1.27
...
StorageInit ok = 10694
SecureMode = 1                            # OTP / eFuse have been burned
Secure read PBA: 0x4
# Head flags=0x20b3                       # | Only when burning the signature
loader with Sign_flag = 0x20 for the first time
# SecureCheckHeader 0, 0, 0               # | The OTP burning Log will be
printed, and then power on the computer again, but there will be no such Log.
# SecureWriteOTP                          # |
# enable secure flag!                     # |
# otp write key success! !!               # |
atags_set_pub_key: ret:(0)                # public key verification is valid
```

```text
SecureInit ret = 0, SecureMode = 1        # Start by SecureMode
...
U-Boot 2017.09-gfae486e407-210107 #zain (Aug 18 2021 - 17:34:57 +0800)
...
Hit key to stop autoboot('CTRL+C'):  0
ANDROID: reboot reason: "(none)"
Vboot=1, AVB images, AVB erify
read_is_device_unlocked() ops returned that device is LOCKED # The device is in
Lock state
Fdt Ramdisk skip relocation
Booting IMAGE kernel at 0x00680000 with fdt at 0x1f00000...  # Kernel loads
normally and no errors are reported.
...
```

#### 2.2.6 Scénario rapide {#226-quick-script}

Pour simplifier les étapes d'exploitation de l'AVB ci-dessus, des scripts de gestion sont fournis dans tools/linux/Linux_SecurityAVB/ , et avb_user_avb_user_tool.sh fournit les fonctions de raccourci suivantes:

```text
# Generate AVB Keys
./avb_user_tool.sh -n <Product ID> #The size of Product ID is 16 bytes.

# Sign boot and recovery, final image in `out`.
./avb_user_tool.sh -s -b < /path/to/boot.img > -r < /path/to/recovery.img > #
Remove -r option if no recovery.img
# Loader / Uboot / Trust still use `rk_sign_tool`.

# Lock and Unlock device
# Save root password for fastboot operation.
./avb_user_tool.sh --su_pswd < /user/password >
# Mark eFuse tool, and generate permanent_attributes_cer.bin. OTP device skip
this step.
./avb_user_tool.sh -f < /path/to/privatekey.pem >
# download AVB Keys
./avb_user_tool.sh -d
# Lock device
./avb_user_tool.sh -l # reboot device after finishing lock.

# Unlock device
./avb_user_tool.sh -u # reboot device after finishing unlock.
```

#### 2.2.7 Modification simplifiée de la fonctionnalité de l'AVB {#227-simplified-modification-of-avb-functionality}

L'utilisation conventionnelle d'AVB nécessite un téléchargement de clé AVB séparé en dehors du processus de téléchargement normal du firmware, ce qui complique le processus de flashing et augmente les coûts de production. C'est parce que le téléchargement normal de la clé AVB utilise la clé publique d'AVB, qui est utilisée uniquement à des fins de vérification. Par conséquent, tant que la clé publique n'est pas altérée, elle peut être conservée dans le firmware. Sur la base de ce principe, cette section fournit une solution pour emballer la clé publique AVB dans le code U-boot. U-boot sera vérifié par le chargeur comme d'habitude, en veillant à ce que

la clé publique est légitime et valide. Par rapport à la solution AVB standard, l'étape de téléchargement de la clé AVB via fastboot peut être omise. Cette solution diffère du processus AVB standard et est considérée comme une modification non standard. Par conséquent, le code doit être appliqué manuellement et ne peut pas être fusionné dans la ligne principale.

```text
diff --git a/common/android_bootloader.c b/common/android_bootloader.c
index 5525fe620e8..7d59257633f 100644
--- a/common/android_bootloader.c
+++ b/common/android_bootloader.c
@@ -801,6 +801,7 @@ static AvbSlotVerifyResult android_slot_verify(char
*boot_partname,
        if (ops->read_is_device_unlocked(ops, (bool *)&unlocked) !=
AVB_IO_RESULT_OK)
                printf("Error determining whether device is unlocked.\n");

+       unlocked = 0; /* Lock State Fixed */
        printf("read_is_device_unlocked() ops returned that device is %s\n",
               (unlocked & LOCK_MASK)? "UNLOCKED" : "LOCKED");

diff --git a/lib/avb/libavb_user/avb_ops_user.c
b/lib/avb/libavb_user/avb_ops_user.c
index 18c0c1fb237..bb96a4bade2 100644
--- a/lib/avb/libavb_user/avb_ops_user.c
+++ b/lib/avb/libavb_user/avb_ops_user.c
@@ -42,6 +42,7 @@
 #include <android_avb/avb_vbmeta_image.h>
 #include <android_avb/avb_atx_validate.h>
 #include <boot_rkimg.h>
+#include <android_avb/avb_root_pub.h>

 static void byte_to_block(int64_t *offset,
                          size_t *num_bytes,
@@ -192,21 +193,17 @@ validate_vbmeta_public_key(AvbOps *ops,
                           size_t public_key_metadata_length,
                           bool *out_is_trusted)
 {
-/* remain AVB_VBMETA_PUBLIC_KEY_VALIDATE to compatible legacy code */
-#if defined(CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE) || \
-    defined(AVB_VBMETA_PUBLIC_KEY_VALIDATE)
-       if (out_is_trusted) {
-               avb_atx_validate_vbmeta_public_key(ops,
-                                                  public_key_data,
-                                                  public_key_length,
-                                                  public_key_metadata,
-                                                  public_key_metadata_length,
-                                                  out_is_trusted);
+       if (!public_key_length || !out_is_trusted || !public_key_data) {
+               printf("%s: Invalid parameters\n", __func__);
+               return AVB_IO_RESULT_ERROR_IO;
        }
-#else
-       if (out_is_trusted)
+
```

```text
+       *out_is_trusted = false;
+       if (public_key_length != avb_root_pub_bin_len)
+               return AVB_IO_RESULT_ERROR_IO;
+       if (memcmp(public_key_data, avb_root_pub_bin, public_key_length) == 0)
                *out_is_trusted = true;
-#endif
+
        return AVB_IO_RESULT_OK;
 }

@@ -558,21 +555,17 @@ AvbIOResult validate_public_key_for_partition(AvbOps *ops,
                                              bool *out_is_trusted,
                                              uint32_t
*out_rollback_index_location)
 {
-/* remain AVB_VBMETA_PUBLIC_KEY_VALIDATE to compatible legacy code */
-#if defined(CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE) || \
-    defined(AVB_VBMETA_PUBLIC_KEY_VALIDATE)
-       if (out_is_trusted) {
-               avb_atx_validate_vbmeta_public_key(ops,
-                                                  public_key_data,
-                                                  public_key_length,
-                                                  public_key_metadata,
-                                                  public_key_metadata_length,
-                                                  out_is_trusted);
+       if (!public_key_length || !out_is_trusted || !public_key_data) {
+               printf("%s: Invalid parameters\n", __func__);
+               return AVB_IO_RESULT_ERROR_IO;
        }
-#else
-       if (out_is_trusted)
+
+       *out_is_trusted = false;
+       if (public_key_length != avb_root_pub_bin_len)
+               return AVB_IO_RESULT_ERROR_IO;
+       if (memcmp(public_key_data, avb_root_pub_bin, public_key_length) == 0)
                *out_is_trusted = true;
-#endif
+
        *out_rollback_index_location = 0;
        return AVB_IO_RESULT_OK;
 }
```

Générer un fichier à clé publique et le mettre dans U-boot, en attendant la compilation.

```text
./scripts/avbtool extract_public_key --key avb_keys/testkey_psk.pem --output
avb_root_pub.bin

echo "#ifndef __AVB_ROOT_PUB_H_" > avb_root_pub.h
echo "#define __AVB_ROOT_PUB_H_" >> avb_root_pub.h
echo "" >> avb_root_pub.h
xxd -i avb_root_pub.bin >> avb_root_pub.h
echo "" >> avb_root_pub.h
echo "#endif /* __AVB_ROOT_PUB_H_ */" >> avb_root_pub.h

cp avb_root_pub.h $UBoot/include/android_avb/.
```

Après la configuration de démarrage en U AVB, et compiler le démarrage en U signé.

## 3. Sécurité du système {#3-system-security}

![Guide de développement de démarrage sécurisé de Linux Rockchip — fr 24](/docs/rockchip-linux-secure-boot/assets/en-p024-figure-01.webp)

Le diagramme ci-dessus illustre à peu près comment boot.img vérifie ou déchiffre le système :

1. Boot.img doit être protégé sous Secure Boot pour assurer la sécurité de base de ce mécanisme.

2. Ramdisk utilise le jeu d'outils Luksmeta, appelle la fonctionnalité Device-Mapper du noyau pour virtualiser le système de sécurité comme un nœud système vroot, puis passe au système final en utilisant la commande switch_root.

3. Les lectures et les écritures au système de fichiers racine par le système final ou les utilisateurs sont reflétés dans la partition Security-System via Device-Mapper.

4. Une fois que le contenu de la partition système est détecté, le système retourne les erreurs d'OI et les parties altérées ne fonctionnent pas correctement.

### 3.1 Présentation des SM {#31-dm-introduction}

Les partitions système sont généralement beaucoup plus grandes en volume. Calculer un hachage pour toute la partition pendant le démarrage consommerait beaucoup de temps. Par conséquent, la vérification de la partition système doit être effectuée dans le noyau en permettant la fonctionnalité Device-Mapper, qui peut réduire considérablement le temps de démarrage. Combiner la technologie Device-Mapper avec Crypt peut atteindre une vérification rapide ou le chiffrement/décryptage de gros firmware. Prenons la vérification rapide comme exemple à présenter. Le mécanisme Device-Mapper-Verity divise le firmware de vérification en morceaux 4K, calcule un hachage pour chaque morceau de données 4K, itère à travers plusieurs couches, et génère un Hash-Map et Root-Hash correspondants.

![Guide de développement de démarrage sécurisé de Linux Rockchip — fr 25](/docs/rockchip-linux-secure-boot/assets/en-p025-figure-01.webp)

Root-Hash vérifie d'abord la Hash-Map pour en assurer la précision, puis une partition virtuelle est créée par Device-Mapper-Verity et montée. Lors de l'utilisation de la partition, Kernel effectue la vérification du hachage séparément pour la partition 4K où l'entrée/sortie d'accès se produit et la compare avec la Hash-Map. Lorsqu'une erreur est détectée lors de la vérification, elle renvoie une erreur d'E/S, similaire aux symptômes de corruption du système de fichiers. De même, le chiffrement et le déchiffrement doivent changer l'algorithme Hash en un algorithme de chiffrement symétrique. Les avantages de Device-Mapper incluent une vérification rapide, et plus le firmware est grand, plus l'effet est visible. Les inconvénients sont que la vitesse de lecture de stockage peut être légèrement affectée. Pour plus de détails, vous pouvez consulter la documentation du noyau sous Documentation/dispositif- mapper/ ou https://source.android.google.cn/security/verifiedboot/dm-verity.

#### 3.1.1 Configuration {#311-configuration}

La fonctionnalité Device-Mapper nécessite le noyau pour activer la configuration suivante:

```text
CONFIG_BLK_DEV_DM=y
CONFIG_DM_CRYPT=y
CONFIG_BLK_DEV_CRYPTOLOOP=y
CONFIG_DM_VERITY=y
```

À ce stade, le boot.img généré par la compilation Kernel n'a pas la capacité de vérifier ou de déchiffrer activement le système. Comme le montre le diagramme de la sécurité du système, il est nécessaire de regrouper le Ramdisk et le noyau pour avoir la capacité de vérification active ou de décryptage, comme introduction dans la section Configuration de Ramdisk.

### 3.2 Traitement du système {#32-system-processing}

Choisissez l'une des opérations suivantes au besoin.

#### 3.2.1 Vérification du système {#321-system-verity}

La vérification du système est effectuée par l'outil tiers veritysetup. veritysetup est un outil en ligne de commande utilisé dans les systèmes Linux pour configurer et gérer dm-verity (Device-Mapper- Verity). dm-verity est un module dans le noyau, basé sur Device-Mapper, et est utilisé pour fournir une protection d'intégrité des données au niveau des blocs. Il est généralement utilisé pour empêcher des modifications non autorisées au système de fichiers ou de fichiers système. veritysetup génère Hash-Map et Root-Hash basé sur l'image du système cible. La carte Hash- peut être directement annexée à la fin de l'image système à l'aide d'un outil, tandis que la carte Root-Hash est emballée dans le disque Ram de boot.img . Pendant le démarrage, Ramdisk est responsable de l'utilisation de la racine-Hash pour virtualiser l'image cible en tant que périphérique de bloc vroot via dm-verity. Après le montage, il passe au système cible en utilisant la commande switch_root. Sur un PC, le traitement se fait sur l'image système en se fixant à la Hash-Map à la fin de l'image système et en sauvant la Root-Hash

```text
target_image=$(realpath $path_to_system_img)             #Enter the system image,
and the verification information is directly attached to the input image.

sectors=$(ls -l "$target_image" | awk '{printf $5}')     # Get image size
hash_offset=$[(sectors / 1024 / 1024 + 2) * 1024 * 1024] # The system is aligned
at 1M, calculates the offset of Hash-Map placement, and the 2M space behind the
system image
result=$(veritysetup --hash-offset=$hash_offset format "$target_image"
"$target_image")
# Save data for subsequent operations
echo "root_hash=$(echo ${result##*:})" > security.info
echo "hash_offset=$hash_offset" >> security.info
```

Le Root-Hash est stocké dans security.info et sera utilisé dans la configuration initiale du script de Ramdisk. Note : Les images créées par cette méthode contiennent un segment supplémentaire de données Hash-Map par rapport à l'image originale. Ils peuvent encore être traités comme des systèmes réguliers et peuvent être montés directement et utilisés sans passer par le traitement de veritysetup.

#### 3.2.2 Chiffrement du système {#322-system-encryption}

Le chiffrement système est réalisé par l'outil tiers dmsetup. dmsetup est un outil en ligne de commande utilisé dans les systèmes Linux pour gérer les périphériques de Mapper de périphérique. Il permet aux utilisateurs de créer et de gérer des périphériques de blocs virtuels, qui peuvent effectuer diverses opérations telles que fusion, fractionnement, remappage et cryptage. Sur un PC, dmsetup est utilisé pour créer un conteneur de chiffrement en utilisant Device Mapper, où le système à chiffrer est placé à l'intérieur du conteneur pour compléter le processus de chiffrement.

```text
target_image=$(realpath $path_to_system_img)    # Enter system image
security_system=${path_to_output_system}        # Output encryption system
key=$(cat ${path_to_key_file})                  # To read the encryption key, the
key length must match the following algorithm
cipher=${cipher_name}                           # Symmetric encryption algorithm
name, such as aes-cbc-plain

sectors=$(ls -l "$target_image" | awk '{printf $5}')
sectors=$[(sectors + (21 * 1024 * 1024) - 1) / 512] # remain 20M for partition
info / unit: 512 bytes

#Create an encrypted container
loopdevice=$(losetup -f)
mappername=encfs-$(shuf -i 1-10000000000000000000 -n 1)
dd if=/dev/null of="$security_system" seek=$sectors bs=512
sudo losetup $loopdevice "$security_system"
sudo dmsetup create $mappername --table "0 $sectors crypt $cipher $key 0
$loopdevice 0 1 allow_discards"

#Put the system into an encrypted container
sudo dd if="$target_image" of=/dev/mapper/$mappername conv=fsync

sync && sudo dmsetup remove $mappername
sudo losetup -d $loopdevice

# Save data for subsequent operations
echo "cipher=$cipher" > security.info
echo "key=$key" >> security.info
```

Le système crypté est crypté et ne peut pas être décodé directement pour utilisation. Comme pour la vérification du système, le Ramdisk est impliqué dans l'utilisation du système chiffré. Il fournit l'algorithme de chiffrement et la clé de Ramdisk, la partition système est virtualisée dans le noeud /dev/mapper/vroot en utilisant l'outil dmsetup puis monté pour utilisation. Pour la configuration de Ramdisk, reportez-vous à la section Configuration initiale de Ramdisk. Contrairement à System-Verity, les clés de chiffrement pour System-Encryption ne peuvent pas être directement stockées dans le firmware Ramdisk.

3.2.2.1 Stockage des clés

Contrairement à System-Verity, les clés de chiffrement pour System-Encryption ne peuvent pas être directement stockées dans le firmware Ramdisk. Le SDK stocke la clé dans misc.img par défaut, le Ramdisk lit les clés de misc.img , puis les transfère au stockage sécurisé (RPMB ou la partition Security), en supprimant simultanément misc.img . Sur un PC, vous pouvez emballer les clés dans misc.img par la commande suivante:

```text
# The key is stored at an offset of 10K in the misc image by default.
MISC=misc.img                                             # Original misc file
key="af16857cf77982040e6dbeee739d00619847b0e16a25c8a9589b4ce93aced6b1"
dd if="$MISC" of=security-misc.img bs=1k count=10
echo -en "\x40\x00" >> security-misc.img                  # Declare that the key
length bit is 64 bytes (0x40)
echo -n "$key" >> security-misc.img                       # write key
skip=$[10 * 1024 + 64 + 2]
dd if="$MISC" of=security-misc.img seek=$skip skip=$skip bs=1
# Generate security-misc.img of the key
```

Dans le Ramdisk, le processus de manipulation des clés est représenté dans le diagramme:

![Guide du développeur de démarrage sécurisé de Linux Rockchip — fr 28](/docs/rockchip-linux-secure-boot/assets/en-p028-figure-01.webp)

Dans le diagramme, les opérations de lecture et d'écriture des clés RPMB sont toutes effectuées par le logiciel KeyBox. De plus, certaines restrictions relatives au temps d'exécution ont été mises en place pour empêcher l'extraction de KeyBox du Ramdisk pour une utilisation non autorisée. Par exemple, il doit fonctionner dans un programme avec PID=1 et doit être exécuté dans le Ramdisk. Pour plus de détails sur KeyBox, vous pouvez consulter la section KeyBox.

### 3.3 Configuration du disque de Ram {#33-ramdisk-configuration}

Dans le SDK Linux, le Ramdisk est un petit système généré par Buildroot, emballé avec le noyau dans le boot.img. Dans la solution de sécurité du système, le Ramdisk est principalement responsable du déchiffrement ou de la vérification du système. Après avoir terminé le déchiffrement ou la vérification du système, il utilise switch_root pour passer au système cible et ensuite se détruire. Différentes configurations sont requises selon le but de l'utilisation.

#### 3.3.1 Configuration initiale du script Ramdisk {#331-ramdisk-initial-script-configuration}

Dans le Ramdisk, toutes les tâches sont effectuées dans le script /init (buildroot/output/rockchip_${chip}_ramboot/target/init). Le script init déchiffre ou vérifie le système en fonction du type d'emballage du système et génère uniformément le périphérique vroot. Le processus général est indiqué dans le diagramme ci-dessous, qui comprend les systèmes A/B, la vérification du système et le chiffrement du système.

![Guide de développement de démarrage sécurisé de Linux Rockchip — fr 29](/docs/rockchip-linux-secure-boot/assets/en-p029-figure-01.webp)

[1] Dans le système chiffré, l'espace du système sera élargi en fonction de la taille réelle de la partition du système.

Le script init est modifié et généré par buildroot/board/rockchip/common/security- ramdisk-overlay/init.in . Avant de fonctionner, veuillez générer le security.info correspondant selon les exigences de System-Verity ou System-Encryption. Les opérations suivantes seront utilisées:

```text
cp buildroot/board/rockchip/common/security-ramdisk-overlay/init.in \
   buildroot/board/rockchip/common/security-ramdisk-overlay/init
init_file=buildroot/board/rockchip/common/security-ramdisk-overlay/init
optee_storage=RPMB #Depending on the actual hardware conditions, optee_storage is
filled with RPMB or SECURITY (security partition)
source security.info

# Choose between system-Encryption or System-Verity:
# - System-Verity
sed -i "s/ENC_EN=/ENC_EN=false/" $init_file
sed -i "s/OFFSET=/OFFSET=$hash_offset/" $init_file
sed -i "s/HASH=/HASH=$root_hash/" $init_file
sed -i "s/# exec busybox switch_root/exec busybox switch_root/" "$init_file"

# - System-Encryption
sed -i "s/ENC_EN=/ENC_EN=true/" $init_file
sed -i "s/CIPHER=/CIPHER=$cipher/" $init_file
sed -i "s/SECURITY_STORAGE=RPMB/SECURITY_STORAGE=$optee_storage/" $init_file
sed -i "s/# exec busybox switch_root/exec busybox switch_root/" "$init_file"
```

#### 3.3.2 Configuration de compilation de Ramdisk {#332-ramdisk-compilation-configuration}

La configuration par défaut de Ramdisk est généralement rockchip_&lt;chip_name&gt;_ramboot_defconfig . La configuration est définie pour la vérification du système (System-Verity). Si le client a des exigences de chiffrement système (encryptage système), ajoutez la configuration supplémentaire suivante:

```text
BR2_PACKAGE_TEE_USER_APP=y # Refer to the KeyBox chapter configuration. Some SDKs
can be included "tee_aarch64_v2.config" directly.
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)"

BR2_PACKAGE_RECOVERY=y
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y # The encryption key is stored in misc,
and the Recovery option is to add the misc parsing program.
```

La configuration par défaut comprendra BR2_ROOTFS_OVERLAY+="board/rockchip/common/security-ramdisk-overlay/" , qui mettra le script init de la configuration initiale de Ramdisk dans Ramdisk . BR2_PACKAGE_TEE_USER_APP signifie configuration liée, veuillez vous référer au chapitre KeyBox, veuillez configurer avec souplesse en fonction des besoins réels. L'essence de Ramdisk est aussi un système de couche intermédiaire complet, donc sa compilation est la même que la compilation Buildroot régulière:

```text
cd buildroot
./build/envsetup.sh rockchip_${chip}_ramboot_defconfig   # chip: Fill in
according to actual situation
make # Firmware is generated in
output/rockchip_${chip}_ramboot/images/rootfs.cpio.gz
```

Les clients peuvent également préparer leur propre Ramdisk et le personnaliser selon les exigences suivantes:

1. Le Ramdisk doit inclure le jeu d'outils Luksmeta, assurant au moins que la veritysetup est disponible pour la vérification du système et que dmsetup est disponible pour le cryptage du système.

2. Dans le cas d'un cryptage système, les programmes TEE doivent être portés pour gérer les opérations de lecture/écriture des clés de chiffrement. Les programmes UpdateEngine doivent également être portés pour lire les clés de misc, ou cette partie peut être séparée en un programme indépendant, ou les clés peuvent être transmises d'une autre source.

3. Le script de démarrage init du Ramdisk doit être modifié en fonction de la configuration initiale du script de Ramdisk pour répondre aux exigences de montage du nouveau système.

#### 3.3.3 Emballage pour le disque de rame {#333-ramdisk-packaging}

Le système Ramdisk généré doit être emballé avec le firmware Kernel dans boot.img . La méthode d'emballage varie selon la solution d'utilisation:

```text
# Package it with kernel into boot.img, choose one of FIT / AVB solutions
cd ${RK_SDK_DIR} # SDK root directory
# FIT solution
./device/rockchip/common/scripts/mk-fitimage.sh boot.img \
    device/rockchip/${chip}/boot4recovery.its \
    kernel/arch/arm64/boot/Image \
    kernel/arch/arm64/boot/dts/rockchip/${RK_KERNEL_DTB} \
    kernel/resource.img \
    buildroot/output/rockchip_${chip}_ramboot/images/rootfs.cpio.gz

#AVB solution
./kernel/scripts/mkbootimg \
    --kernel kernel/arch/arm64/boot/Image \
    --ramdisk buildroot/output/rockchip_${chip}_ramboot/images/rootfs.cpio.gz \
    --second kernel/arch/arm64/boot/dts/rockchip/${RK_KERNEL_DTB} \
    -o boot.img
```

Signez le boot.img généré ci-dessus, veuillez vous référer à la commande 3 ou à la signature du micrologiciel AVB

## 4. Boîte à clés {#4-keybox}

Lors de l'utilisation de la partition ou du cryptage système, un emplacement pour stocker les clés est nécessaire. En général, les clés sont stockées dans RPMB ou la partition Security via OPTEE. Comme ce code est conçu pour interagir directement avec la clé privée du fabricant, il est généralement prévu que les fabricants conçoivent cette partie eux-mêmes. Cependant, étant donné que certains clients ne connaissent pas bien OPTEE, le SDK comprend un code d'exemple appelé KeyBox, qui est utilisé dans System-Encryption à des fins de démonstration. (Il est recommandé que les clients refactorent le code.) Le code relatif à OPTEE peut être trouvé dans &lt;SDK&gt;/external/security/ et comprend deux dépôts: bin et rk_tee_user . bin contient des parties précompilées de code et d'en-têtes non publics, formant la bibliothèque fondamentale pour OPTEE. rk_tee_user est un projet de compilation de CA/TA propre aux clients, et il comprend quelques projets de démonstration. Pour plus d'informations sur l'utilisation de l'OPTEE, veuillez consulter le document Rockchip_Developer_Guide_TEE_SDK_CN.pdf qui fournit des instructions détaillées. Ici, nous allons nous concentrer sur la façon de compiler le programme KeyBox.

### 4.1 Compilation indépendante {#41-independent-compilation}

Le code KeyBox est situé dans &lt;SDK&gt;/buildroot/package/rockchip/tee-user-app

```text
# tree buildroot/package/rockchip/tee-user-app/
buildroot/package/rockchip/tee-user-app/
├── Config.in
├── extra_app
│   ├── host
│   │   ├── main.c
│   │   └── Makefile
│   └── ta
│       ├── include
│       │   ├── ta_keybox.h
│       │   └── user_ta_header_defines.h
│       ├── keybox.c
│       ├── Makefile
│       └── sub.mk
└── tee-user-app.mk
```

Lors de la compilation, vous devez placer host et ta sous extra_app respectivement dans rk_tee_user, par exemple:

```text
# tree rk_tee_user/v2/host/extra_app/ rk_tee_user/v2/ta/extra_app/
rk_tee_user/v2/host/extra_app/
├── main.c
└── Makefile
rk_tee_user/v2/ta/extra_app/
├── include
│   ├── ta_keybox.h
│   └── user_ta_header_defines.h
├── keybox.c
├── Makefile
└── sub.mk
```

La compilation de rk_tee_user génère en même temps des programmes CA ( keybox_app ) et TA. Ces deux programmes fonctionnent dans des environnements différents. CA fonctionne dans l'espace utilisateur du système, et la chaîne de compilation est compatible avec la chaîne de compilation du système. TA fonctionne dans l'environnement TrustZone, et la chaîne de compilation doit être compatible avec BL32 (TEE). Sans déclaration spéciale, la chaîne de compilation 32 bits est par défaut. Par conséquent, la compilation de rk_tee_user peut nécessiter deux configurations de chaîne de compilation différentes. Prenons comme exemple le système 64 bits et le système 32 bits pour le TA:

```text
cd rk_tee_user/v2 # v1 is the same, but the compilation directory is different.
./build.sh 6432
ARM32_TOOLCHAIN=${ARM32_CROSS_COMPILER_PATH} \
AARCH64_TOOLCHAIN=${AARCH64_CROSS_COMPILER_PATH} \
./build.sh 6432                     # Compile 64-bit CA, 32-bit TA
# Generate program:
# out/ta/extra_app/8c6cf810-685d-4654-ae71-8031beee467e.ta
# out/extra_app/keybox_app
```

### 4.2 Compilation tee_user_app {#42-tee_user_app-compilation}

Le programme KeyBox est dans Buildroot et compilé à l'aide du paquet tee_user_app. En prenant comme exemple un système 64 bits avec compilation TA 32 bits, configurez le contenu suivant pour réaliser la compilation.

```text
BR2_PACKAGE_TEE_USER_APP=y
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)"
```

Le programme KeyBox généré et l'AT sont automatiquement intégrés dans le système.

### 4.3 Activer l'OPTEE dans le noyau {#43-enable-optee-in-kernel}

KeyBox est développé sur la base de la fonction OPTEE. Lorsqu'il est utilisé, le support OPTEE est ajouté au noyau.

```text
CONFIG_TEE=y
CONFIG_OPTEE=y
```

En même temps, configurer le nœud optee en dts

```text
optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
        status = "okay";
}
```

### 4.4 Recommandations concernant la modification de la boîte à clés {#44-keybox-modification-recommendations}

La section KeyBox énumère une opération commune pour le stockage de clés, et c'est une solution open-source pour tous les clients. Pour améliorer la sécurité du stockage des clés, les clients sont invités à apporter des modifications au programme KeyBox et à examiner les suggestions suivantes : L'environnement d'utilisation de KeyBox doit être dans un environnement sécurisé et devrait être utilisé avec les solutions de sécurité FIT ou AVB. Les fichiers TA peuvent être signés conformément au chapitre 5, TA Signing , dans le document Rockchip_Developer_Guide_TEE_SDK_CN.pdf. Après la signature, des tiers ne pourront pas exécuter des TA personnalisées sur l'appareil du client. Limiter strictement l'environnement d'utilisation de l'AC pour empêcher que la clé ne soit lue dans d'autres environnements non sécurisés après que l'AC ait été copiée. Dans le code par défaut, KeyBox peut effectuer des opérations d'écriture de clés en toutes circonstances, mais ne peut lire que les clés dans le Ramdisk et dans un programme avec PID=1. Modifier l'interaction CA-TA. Dans le code par défaut, des vérifications aléatoires simples sont effectuées dans l'interaction CA-TA. S'il y a une erreur dans l'interaction CA-TA, les clés aléatoires sont directement sorties.

## 5. Sécurisation de la gravure des informations {#5-secure-information-burning}

### 5.1 Hash de clés {#51-key-hash}

Différentes puces utilisent différents médias pour un stockage sécurisé. Confirmez le support de stockage utilisé par la puce en fonction de la version Produit et suivez les étapes requises.

#### 5.1.1 Bureau du Procureur {#511-otp}

Si la puce utilise OTP pour activer la fonctionnalité Secure Boot, assurez-vous que les broches OTP de la puce sont alimentées pendant la phase Loader. Télécharger le firmware en utilisant AndroidTool (Windows) / upgrade_tool (Linux). Lors du premier redémarrage, le Loader sera responsable de l'écriture de la clé Hash dans OTP, activant Secure Boot. Lors du prochain redémarrage, le firmware sera en mode protection.

![Guide de développement de démarrage sécurisé de Linux Rockchip — fr 35](/docs/rockchip-linux-secure-boot/assets/en-p035-figure-01.webp)

#### 5.1.2 eFuse {#512-efuse}

Si la puce utilise eFuse pour activer la fonctionnalité Secure Boot, assurez-vous que VCC_IO a de la puissance dans l'état MaskRom (état matériel par défaut), et VCC_EFUSE nécessite le circuit de contrôle d'alimentation suivant.

![Guide de développement de démarrage sécurisé de Linux Rockchip — fr 35](/docs/rockchip-linux-secure-boot/assets/en-p035-figure-02.webp)

Utilisez les outils/fenêtres/eFusetool_vXX.zip pour mettre la carte dans l'état MaskRom. Cliquez sur « Firmware », sélectionnez update.img ou Miniloader.bin signé, cliquez sur « Démarrer » pour commencer à graver eFuse.

![Guide de développement de démarrage sécurisé de Linux Rockchip — fr 36](/docs/rockchip-linux-secure-boot/assets/en-p036-figure-01.webp)

Après avoir réussi à graver eFuse, allumez et redémarrez le tableau, entrez en mode MaskRom et téléchargez un autre firmware signé sur le tableau.

### 5.2 Informations sur la sécurité personnalisée {#52-custom-security-information}

Pour les informations de sécurité personnalisées, il est recommandé d'utiliser le stockage OPTEE. Veuillez consulter le document Rockchip_Developer_Guide_TEE_SDK_CN.pdf pour plus de détails.

## 6. Démo de sécurité {#6-security-demo}

Les sections précédentes ont décrit comment construire une solution de sécurité du firmware à partir de zéro. Pour simplifier le processus de configuration, le SDK fournit plusieurs scripts de gestion qui sont intégrés dans le script de compilation commun build.sh . Avec quelques configurations simples, vous pouvez obtenir le chiffrement ou la vérification du système. Note: La présente section ne fournit pas d'explications détaillées des principes et des opérations. Si vous devez comprendre les détails de vos opérations, veuillez consulter les sections ci-dessus. En ce qui concerne les scripts simplifiés, ils sont développés sur la base d'un SDK commun. Cependant, comme le SDK est mis à jour de façon itérative, et que certaines versions du SDK peuvent entrer en conflit avec le SDK commun, il ne peut être garanti que les scripts simplifiés fonctionneront correctement pour chaque version du SDK. Si vous rencontrez des erreurs avec les scripts simplifiés, veuillez vous référer aux sections précédentes et essayez de déboger.

En raison de la sensibilité de la sécurité du firmware, et parce que cette solution est open-source pour tous les clients, il est recommandé que les clients, tout en mettant rapidement en place un système, analysent soigneusement ses principes, modifient et optimisent la solution pour créer un firmware sécurisé qui répond à leurs propres normes.

### 6.1 Configuration SDK {#61-sdk-configuration}

Dans le répertoire racine SDK, vous pouvez utiliser make menuconfig pour la configuration de compilation SDK. Les configurations liées à la sécurité sont centralisées sous RK_SECURITY :

![Guide de développement de démarrage sécurisé de Rockchip Linux — fr 37](/docs/rockchip-linux-secure-boot/assets/en-p037-figure-01.webp)

La configuration détaillée est la suivante:

```text
RK_SECURITY                             # Security function is enabled

RK_SECUREBOOT_FIT                       # Basic security function mode, choose
one of FIT / AVB
RK_SECUREBOOT_AVB

RK_SECURITY_OPTEE_STORAGE_RPMB          # OPTEE Secure Storage Medium，choose one
between the two
RK_SECURITY_OPTEE_STORAGE_SECURITY      # Choose RPMB for eMMC storage and
SECURITY for flash storage.

RK_SECURITY_CHECK_SYSTEM_BASE           # Just check loader + uboot + boot
RK_SECURITY_CHECK_SYSTEM_VERITY         # Add rootfs verification to the base
RK_SECURITY_CHECK_SYSTEM_ENCRYPTION     # Add rootfs encryption to the base

RK_SECURITY_INITRD_BASE_CFG             # When there is rootfs verification or
encryption, ramboot needs to be configured
RK_SECURITY_INITRD_TYPE
RK_SECURITY_FIT_ITS

RK_SECURITY_BURN_KEY                    # Enable public key hash burning function
```

Faites attention à RK_SECURITY_BURN_KEY. Pour des raisons de commodité lors du débogage, il est fermé par défaut. Quand il est fermé, le Key Hash ne sera pas écrit à OTP, le loader.bin est considéré comme sécurisé par défaut, ne nécessite pas de vérification et peut être remplacé. Mais à partir du chargeur, une vérification stricte sera appliquée au démarrage de u-, suivant un processus similaire à celui de la gravure OTP. Lors de la production des produits de production officiels, veuillez ouvrir cette option et brûler le Key Hash. Après avoir configuré les options mentionnées ci-dessus, vous pouvez utiliser ./build.sh ou faire pour construire. Pendant ce processus, il peut y avoir des erreurs, qui peuvent être résolues en fonction des messages d'erreur et des instructions. Vous pouvez également continuer à apporter des modifications selon la documentation. La vérification des erreurs lors de la compilation ne vérifie que les configurations critiques, et

Les configurations par défaut peuvent varier entre les SDK. Il ne peut garantir que le firmware résultant aura des fonctionnalités de sécurité pleinement fonctionnelles, donc la vérification finale est essentielle. S'il y a des problèmes, vérifiez d'abord quelle partie de la vérification du firmware est problématique, puis consultez la documentation pour des étapes de débogage spécifiques.

### 6.2 Configuration détaillée {#62-detailed-configuration}

#### 6.2.1 Génération de clés {#621-key-generation}

Génération de clés

```text
./build.sh createkeys
```

Si le cryptage système est utilisé, stocker le mot de passe utilisateur avec les permissions racine dans U-Boot

```text
echo "Password for sudo" > u-boot/keys/root_passwd
```

Lors de la construction d'un système de chiffrement, la fonction loopback du système sera utilisée. Cela exige que les utilisateurs aient des permissions d'exploitation racine sur l'ordinateur de compilation, ce qui signifie que cette méthode ne peut pas être compilée dans un environnement serveur (sauf si l'utilisateur a des permissions racine).

#### 6.2.2 Modification de la boîte à sous-munitions {#622-u-boot-modification}

Selon la "méthode de vérification du noyau" de la version produit, la configuration U-Boot est divisée en: La solution FIT doit être ajoutée:

```text
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y
```

La solution AVB doit être ajoutée Il y a quelques modifications à U-Boot pour AVB, veuillez vous référer à AVB U-boot Configuration pour plus de détails.

#### 6.2.3 Modification du noyau {#623-kernel-modification}

Kernel doit ajouter la configuration OPTEE et Device Mapper:

```text
CONFIG_BLK_DEV_DM=y
CONFIG_DM_CRYPT=y
CONFIG_BLK_DEV_CRYPTOLOOP=y
CONFIG_DM_VERITY=y

CONFIG_TEE=y                 # It is required in encryption system
CONFIG_OPTEE=y               # It is required in encryption system
```

Les fichiers DTS doivent ajouter des nœuds OPTEE :

```text
optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
        status = "okay";
}
```

#### 6.2.4 Modification des racines de construction {#624-buildroot-modification}

La configuration du système Buildroot doit être ajoutée:

```text
BR2_ROOTFS_OVERLAY+="board/rockchip/common/security-system-overlay"
```

#### 6.2.5 Modification du disque de ramification {#625-ramdisk-modification}

La configuration de Ramdisk est configurée selon la vérification du système par défaut. Si vous devez le changer en chiffrement système, vous devez ajouter la configuration suivante

```text
BR2_PACKAGE_TEE_USER_APP=y                   # Refer to the KeyBox chapter
configuration. Some SDKs can directly include "tee_aarch64_v2.config"
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)"

BR2_PACKAGE_RECOVERY=y
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y     # The encryption key is stored in
misc, and the Recovery option is to add the misc parser
```

### 6.3 Méthode de vérification {#63-verification-method}

La solution de sécurité décrite dans le document protège plusieurs niveaux : chargeur, confiance, U-Boot, démarrage et système. Suivant la méthode du document, construisez un firmware sécurisé, téléchargez les clés correctement et démarrez le système normalement. S'il y a des problèmes de démarrage anormaux, veuillez les dépanner d'abord.

Ensuite, préparez un firmware non sécurisé ou un firmware qui a fait remplacer ses clés. Le remplacement de toute image du second firmware par les partitions protégées du système sécurisé ne permettra pas au système de démarrer. Pendant le processus de remplacement, si vous constatez que la protection a été compromise dans une certaine partition, consultez le diagramme du processus de sécurité de partition pour déterminer quelle partie de la vérification a échoué. Ensuite, examinez les sections spécifiques de la documentation pour vérifier la configuration.

### 6.4 Méthode de débogage {#64-debugging-method}

Si le processus d'initialisation ne peut pas être correctement transféré au système, vous pouvez activer le débogage et utiliser la fonction DEBUG pour ajouter des impressions privées. Suivez les instructions de la configuration initiale de Ramdisk pour déterminer son statut d'exécution.

```text
diff --git a/board/rockchip/common/security-ramdisk-overlay/init.in
b/board/rockchip/common/security-ramdisk-overlay/init.in
index 756d0b5375..c3267e28b1 100755
--- a/board/rockchip/common/security-ramdisk-overlay/init.in
+++ b/board/rockchip/common/security-ramdisk-overlay/init.in
@@ -16,7 +16,7 @@ BLOCK_TYPE_SUPPORTED="
 mmcblk
 flash"

-MSG_OUTPUT=/dev/null
+MSG_OUTPUT=/dev/kmsg
 DEBUG() {
        echo $1 > $MSG_OUTPUT
 }
```

## 7. Références {#7-references}

Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf Rockchip-Secure-Boot-Application-Note-V1.9.pdf Rockchip-Secure-Boot2.0.pdf Rockchip_Developer_Guide_TEE_SDK_CN.pdf SDK/kernel/ Documentation/mapper de dispositifs/ https://android.googlesource.com/platform/external/avb/+/master/README.md https://source.android.google.cn/security/verifiedboot/dm-verity

## Chinese V4.1.1 ajouts et configuration de remplacement {#chinese-v411-additions-and-replacement-configuration}

### 1.4 Types de clés (chinois V4.1.1) {#14-key-types-chinese-v411}

Le tableau suivant indique les clés, le stockage, l'objet et l'étape de fourniture de la puce et du cas d'utilisation.

| Clé | Stockage [1] | Objectif | Fournitures |
| --- | --- | --- | --- |
| Sécurité de la clé publique de démarrage Hash | OTP ou EFUSE | Vérifie le Bootrom par U-Boot; le FIT vérifie également le Boot/Recovery. | Fourniture de firmware SPL (eFuse: voir la restriction PC-tool). |
| AVB permanent_attributes.bin | OTP ou RPMB [2] | AVB seulement [3]. OTP préféré; sinon RPMB. Vérifie les données de démarrage rapide vbmeta et AVB; vbmeta vérifie les démarrages/recovery. | Bouton, démarrage rapide |
| AVB permanent_attributes_cer.bin | EFUSE (étiquette source) | AVB seulement [3]; sauter sur les SoC OTP. Vérifier permanent_attributes.bin stocké dans RPMB. | Bouton, démarrage rapide |
| Clé de chiffrement du système [4] | Règlement (CE) no 704/2008 du Parlement européen et du Conseil du 21 décembre 2008 relatif à la protection des données à caractère personnel (JO L 347 du 30.12.2008, p. 1). | Décrypte le système. Démo déplace la clé de texte clair de misc à RPMB sur le premier démarrage et écrase misc. | Ramdisk, Boîte à clés |

[1] Les zones de stockage sont décrites dans Secure Storage [2] RPMB est spécifique à eMMC; utilisez Security comme alternative sur les appareils non-eMMC. [3] Consultez la table de plate-forme.

[4] Voir le chiffrement système. La démo place d'abord la clé de texte clair dans misc, puis la transfère pour sécuriser le stockage sur le premier démarrage et écrase le texte clair.

Chinois V4.1.1, page 9 :

```text
# 1. 放key的⽬录：keys
mkdir -p keys

# 2. 使⽤RK的"rk_sign_tool"⼯具⽣成RSA2048的私钥privateKey.pem和publicKey.pem，分别更名存放为：
keys/dev.key和keys/dev.pubkey。命令为：
../rkbin/tools/rk_sign_tool kk --bits 2048 --out $(pwd)/keys/
ln -s privateKey.pem keys/dev.key
ln -s publicKey.pem keys/dev.pubkey

# 3. 使⽤-x509和私钥⽣成⼀个⾃签名证书：keys/dev.crt （效果本质等同于公钥）
openssl req -batch -new -x509 -key keys/dev.key -out keys/dev.crt
```

#### 2.1.2 Configuration FIT rkbin (nouveau placement chinois) {#212-fit-rkbin-configuration-new-chinese-placement}

Dans rkbin/RKTRUST, trouvez RK3308TRUST.ini pour l'exemple source RK3308 et modifiez le réglage suivant. C'est l'exemple source, pas une revendication que RK3308 utilise FIT dans la table de plate-forme.

V4.1.1 chinois, page 10 de la source:

```text
[BL32_OPTION]
SEC=0
```

Remplacer par :

V4.1.1 chinois, page 10 de la source:

```text
[BL32_OPTION]
SEC=1
```

La confiance au format TOS, telle que RK3288TOS.ini, permet BL32_OPTION par défaut. La section 2.2.2.1 de l'AVB chinois renvoie à cette configuration partagée.

V4.1.1 chinois, page 10 de la source:

```text
# 必选。
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y           #RK312x/RK322x/RK3288/RK3228H/RK3368/RK3399 与V2互斥
CONFIG_OPTEE_V2=y           #RK3308/RK3326/RV1126B 与V1互斥
CONFIG_SPL_ROCKCHIP_SECURE_OTP=y
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y

# 可选。
CONFIG_FIT_ROLLBACK_PROTECT=y       # boot.img防回滚
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y   # uboot.img防回滚
CONFIG_SPL_ROVOKE_PUB_KEY=y         # 密钥撤销

# RV1126B新增keylad模块，需要开启keylad相关配置。
CONFIG_SPL_KEYLAD=y
CONFIG_SPL_KEYLAD_SUPPORT=y
CONFIG_ROCKCHIP_CIPHER=y
CONFIG_SPL_ROCKCHIP_CIPHER=y
```

#### 2.1.5 Révocation de la clé (RV1126B seulement) {#215-key-revocation-rv1126b-only}

Seul RV1126B supporte la procédure de révocation décrite ici. (1) Mettez la première clé originale dans u-boot/ori_keys et la nouvelle clé dans u-boot/keys; générer comme dans la génération de clé FIT. (2) Activez l'option U-Boot suivante.

V4.1.1 chinois, page 13 :

```text
CONFIG_SPL_ROVOKE_PUB_KEY=y
```

(3) Construisez et clignotez en utilisant la procédure de signature U-Boot : la nouvelle clé est écrite et activée. (4) Pour une opération ultérieure désactiver la macro :

V4.1.1 chinois, page 13 :

```text
CONFIG_SPL_ROVOKE_PUB_KEY=n
```

ori_keys n'est plus nécessaire; build normalement. (5) U-Boot actuel prend en charge une révocation par défaut. Les révocations multiples nécessitent la procédure pertinente dans Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf. Ce remplacement spécifique à la plateforme n'efface pas ou ne retourne pas la programmation OTP/eFuse.

#### 2.2.8 Précautions d'AVB avec la partition de sécurité {#228-avb-precautions-with-the-security-partition}

Si le stockage de sécurité est sélectionné, la source chinoise nécessite la modification simplifiée de l'AVB qui force à verrouiller le code U-Boot vérifié. L'état de verrouillage AVB stocké en sécurité peut être perdu lorsque la partition logique est effacée, ce qui entraîne par défaut un verrouillage initialisation et perte de protection. RPMB nécessite un accès authentifié et n'a pas le même comportement d'effacement accidentel décrit ici. Ne pas se fier à l'ancienne affirmation anglaise que l'effacement de sécurité arrête nécessairement Secure Boot.

|  | Système-Vérité | Chiffrement système |
| --- | --- | --- |
| Sur disque | Effacer le texte | Chiffre |
| Clé système | Clé publique Cleartext dans Boot.img (formule source; voir clarification root-hash) | Clé chiffrée dans le RPMB [1] |
| Anti-copie | Non | Oui |
| Anti-tamper | Oui; des changements non autorisés causent des erreurs d'E/S | Oui dans la source; les modifications produisent un déchiffrement incorrect, et non une garantie d'intégrité authentifiée |
| Prise en charge du système de fichiers | Tous les systèmes de fichiers, montage en lecture seule | Pas d'UBIFS; montage lecture/écriture [2] |

[1] La démo stocke initialement une clé de texte clair dans misc, la transfère dans RPMB sur le premier démarrage et écrase la clé de misc. [2] UBIFS n'expose pas un périphérique bloc en écriture, donc ce schéma de chiffrement en écriture ne peut pas lui être appliqué. Pour le chiffrement en lecture seule, convertissez-le en UBI_SQUASHFS d'abord; il est en lecture seule et généralement plus petit que UBIFS. La source le malsaine également UBI_SQUAHSFS ; conservez la distinction lors de la vérification des outils.

Chinese V4.1.1, page 31 de la source:

```text
BR2_PACKAGE_TEE_USER_APP=y # 参考KeyBox章节配置，部分SDK可以直接 include "tee_aarch64_v2.config"
或 "tee_arm_v2.config"
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432" # 32位处理器件，填写"3232"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)" #
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432" 需要补充32位编译链

BR2_PACKAGE_RECOVERY=y
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y # 加密Key是存放在misc中的，Recovery 选项是为了添加misc解析
程序
```

### 4.1 partition de sécurité (Chinese V4.1.1) {#41-security-partition-chinese-v411}

Les périphériques non-eMMC ont besoin d'une partition de sécurité pour le stockage sécurisé OPTEE comme alternative RPMB. Préférez RPMB lorsque disponible : la sécurité est une partition logique et peut être accidentellement effacée. Les contenus sont chiffrés et ne peuvent pas être déchiffrés en lisant directement la partition. La taille minimale est de 1M, moitié (512K) réservée à la sauvegarde. Ce minimum diffère de l'allocation typique de 4M dans les exemples AVB.

#### 4.3.1 Défauts de construction de tee_user_app {#431-tee_user_app-build-failures}

Si Buildroot échoue lors de la construction de tee_user_app, diagnostiquez les erreurs courantes ci-dessous, puis nettoyez et rebâtissez ce paquet.

Chinese V4.1.1, page 34 :

```text
cd buildroot/output/${system_name}
make tee_user_app-dirclean # 或者 rm build/tee_user_app* -rf

make tee_user_app # 或者重新编译整个buildroot⼯程
```

Erreurs courantes & #160;:

1. Aucun module nommé Crypto.Signature indique une dépendance cryptographique Python manquante sur l'hôte de construction. Les commandes historiques de la source suivent; ne pas appliquer la suppression du paquet global automatiquement.

Chinese V4.1.1, page 34 :

```text
pip uninstall Crypto
pip uninstall pycrypto
pip install pycrypto
```

2. ModuleNotFoundError: Aucun module nommé 'Cryptodome': la commande d'installation source est pip3 install [--user] pycryptodomex, où [--user] indique un argument optionnel, et non des crochets littéraux. Les SDK plus anciens ne s'arrêtaient pas sur les erreurs de construction de tee_user_app, ce qui pourrait cacher une défaillance. Vérifiez le patch rk_tee_user suivant; sans cela, compilez tee_user_app indépendamment et vérifiez le succès.

V4.1.1 chinois, page 35 :

```text
commit 2dcba4774da20ee5f4aebfe6c797eb3ee555468d
Author: Zain Wang <wzz@rock-chips.com>
Date:   Sat May 11 11:47:38 2024 +0800

 v1/v2: add errexit for build.sh

 Easier to be called by other scripts.

 Signed-off-by: Zain Wang <wzz@rock-chips.com>
 Change-Id: I7f8ff92d800ffec580c6f4fbba19c5f5c948ba23
```

### 4.5 Niveau de sécurité des TEE {#45-tee-security-level}

Certaines plates-formes exposent des niveaux d'EE faibles/forts pour le débogage et par défaut au niveau le plus bas; voir la table de plate-forme. Les plateformes non configurables par défaut au schéma fort. Les dispositifs de production doivent utiliser le système fort. Suivez Rockchip_Developer_Guide_TEE_SDK_CN.pdf pour la procédure spécifique à la plateforme.

### 4.7 Utilisation du SDK {#47-tee-sdk-usage}

Informations supplémentaires concernant les TEE: Rockchip_Developer_Guide_TEE_SDK_CN.pdf.

Chinois V4.1.1, page 39 :

```text
./build.sh security-createkeys
```

Chinois V4.1.1, page 39 :

```text
CONFIG_BLK_DEV_DM=y
CONFIG_DM_CRYPT=y
CONFIG_DM_VERITY=y
CONFIG_BLK_DEV_LOOP=y
CONFIG_CRYPTO_USER=y
CONFIG_CRYPTO_USER_API_HASH=y
CONFIG_BLK_DEV_CRYPTOLOOP=y        # 低于 Kernel 6.1 的需要选上

CONFIG_TEE=y                                           # 加密系统必须选
CONFIG_OPTEE=y                                     # 加密系统必须选
```

Si Buildroot inclut le patch suivant, la modification de système de sécurité-overlay peut être ignorée.

Chinese V4.1.1, page 40 :

```text
commit adf939df39823efa3e017463bc707a42e891e308
Author: Zain Wang <wzz@rock-chips.com>
Date:   Thu Nov 28 14:31:21 2024 +0800

board: security: Remove S00mount_sys.sh in security-system

Using "mount --move" in ramboot to mount devtempfs,
Other base serives can be mounted by system.

Signed-off-by: Zain Wang <wzz@rock-chips.com>
Change-Id: I3f29965ebcdfb02f311689c26e2d5d9718377e
```

Lorsque le chiffrement du système est utilisé, remplissez le durcissement de niveau de sécurité TEE décrit ci-dessus.

### 6.5 Systèmes tiers {#65-third-party-systems}

Les scripts précédents cible Buildroot. Pour les systèmes non-constructeurs, traiter l'image de tiers avant d'emballer update.img. Vérifiez si les scripts SDK supportent ceci:

Chinese V4.1.1, page 41 :

```text
# ./build.sh --help | grep security

security-createkeys                     create keys for security
security-misc                           build misc with system encryption key
security-ramboot[:system_image]         build security ramboot
security-system[:system_image]          build security system
clean-security                          cleanup security
```

Le suffixe [:system_image] sur le système de sécurité indique le support d'image tiers.

D'abord, complètez une compilation complète de la démonstration de sécurité en utilisant la configuration de sécurité SDK. Le traitement suit cette configuration mais remplace la cible Buildroot par l'image tierce. Exemple d'image Debian : &lt;SDK&gt;/debian/linaro-rootfs.img.

Chinen V4.1.1, page 42 :

```text
cd <SDK>
./build.sh security-system:debian/linaro-rootfs.img
# 在⽬标系统同级⽬录下，⽣成处理好的安全固件`debian/security_system.img`和安全信息⽂件
`debian/security.info`

./build.sh security-ramboot:debian/linaro-rootfs.img
# ⽣成附带安全信息的`ramboot`，打包并签名成`output/firmware/boot.img`

cd output/firmware
ln -rsf ../../debian/security_system.img/security_system.img rootfs.img
./build.sh updateimg
# 重新链接rootfs.img，并打包成update.img
```

Si ces options de script sont absentes, traiter manuellement le système et ramboot selon le traitement système et la configuration Ramdisk.

## 7. Sécurité de la partition utilisateur {#7-user-partition-security}

### 7.1 Chiffrement de partition utilisateur {#71-user-partition-encryption}

Chiffrer l'image de partition utilisateur sur le PC :

Chinen V4.1.1, page 42 :

```text
./device/rockchip/common/scripts/mk-security.sh system system-encryption
path_to_userdate_img
# path_to_userdate_img统计⽬录下，⽣成安全固件security_system.img和安全信息security.info

cat $(dirname "path_to_userdate_img")/security.info
touch="2024-12-27 15:46"
sectors=8972288
cipher=aes-cbc-plain
key=af16857cf77982040e6dbeee739d00619847b0e16a25c8a9589b4ce93aced6b1
```

Flash security_system.img vers la partition cible, par exemple les données utilisateur. Sur l'appareil, monter des données utilisateur chiffrées en utilisant les valeurs de security.info:

Chinen V4.1.1, page 42 :

```text
dmsetup create userdata --table "0 ${sectors} crypt ${cipher} ${key} 0 /dev/block/by-
name/userdata 0 1 allow_discards"
# ⽣成 /dev/mapper/userdata 节点

mount /dev/mapper/userdata userdata
# 挂载加密分区到userdata节点
```

Conservez la clé de chiffrement séparément, pas directement dans le système de fichiers où elle peut être extraite. Le stockage OPEE est recommandé; voir KeyBox ou le guide TEE.

### 7.2 Vérification de la partition par l ' utilisateur {#72-user-partition-verification}

Préparer les données de vérification pour l'image utilisateur-partition sur le PC:

Chinois V4.1.1, page 43 :

```text
./device/rockchip/common/scripts/mk-security.sh system system-verity path_to_userdate_img
# path_to_userdate_img统计⽬录下，⽣成安全固件security_system.img和安全信息security.info

cat $(dirname "path_to_userdate_img")/security.info
touch="2024-12-27 15:46"
hash_offset=4595908608
root_hash=23ea81cdc7f0b903257bcfd38c734064226a8b5d4e59493218418ec0c2fcd743
```

Flash security_system.img, par exemple dans les données utilisateur. Utilisez security.info pour monter la partition vérifiée. L'erreur de mappage vroot/userdata de la source est discutée ci-dessous.

Chinois V4.1.1, page 43 :

```text
veritysetup --hash-offset=${hash_offset} create vroot /dev/block/by-name/userdata
/dev/block/by-name/userdata ${root_hash}
# ⽣成 /dev/mapper/userdata 节点

mount /dev/mapper/userdata userdata
# 挂载加密分区到userdata节点
```

## 8. Gestion spécifique au SDK {#8-sdk-specific-handling}

### 8.1 SDK RK3506 {#81-rk3506-sdk}

RK3506 par défaut cible petite RAM/stockage et ne réserve pas de mémoire d'exécution TEE. Pour le chiffrement système, KeyBox ou OPTEE, activez TEE manuellement. Dans SDK make menuconfig, ajoutez le paramètre firmware TRUST :

Chinois V4.1.1, page 43 :

```text
RK_UBOOT_TRUST_INI="RK3506TOS_TA.ini"
```

Réserve la mémoire d'exécution TEE dans le noyau DTS:

Chinese V4.1.1, page 44 de la source:

```text
+&reserved_memory {
+       ta_tee:ta-tee@3c00000 {
+               reg = <0x03c00000 0x00400000>;
+               no-map;
+       };
+};
```

Sans ces étapes, l'invocation TA peut signaler une défaillance de TEEC_Opensession avec le code 0xffff0008 origine 0x3. La même erreur ne prouve pas que la mémoire manquante/le logiciel de confirmation est la seule cause.

### 8.2 SDK de la CIB série RV {#82-rv-series-ipc-sdk}

La disposition du répertoire SDK de la CIB de RV diffère de celle du SDK général, de sorte que la démonstration de sécurité de ce document ne peut pas être utilisée directement. Les principes et la compilation indépendante restent des références. Pour les scripts de compilation de SDK IPC, suivez le document Quick Start correspondant.

## 9. Références actualisées {#9-updated-references}

Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf; Rockchip-Secure-Boot-Application-Note-V1.9.pdf; Rockchip-Secure-Boot2.0.pdf; SDK/kernel/Documentation/device-mapper/; https://android.googlesource.com/platform/external/avb/+/master/README.md; https://source.android.google.cn/security/verifiedboot/dm-verity.

### 9.1 Autres documents de sécurité {#91-other-security-documents}

Recherche &lt;SDK&gt;/docs: OPEE — Rockchip_Developer_Guide_TEE_SDK_CN.pdf; champs OTP clients — Rockchip_Developer_Guide_OTP_CN.pdf; anti-copie en carton — Rockchip_Developer_Guide_Anti_Copy_Board_CN.pdf; crypto/HWRNG — Rockchip_Developer_Guide_Crypto_HWRNG_CN.pdf.

## Vérifications de rapprochement et d'exécution des versions {#version-reconciliation-and-execution-checks}

- Le chinois a neuf chapitres; l'anglais en a sept. Le matériel plus récent comprend la table de clés, l'échelle/revocation de clés RV1126B, le risque de partition de sécurité AVB, les niveaux d'EE/défauts de construction, les systèmes tiers, les partitions utilisateur et la CIB RK3506/RV. Tous les ajouts sont présentés ci-dessous. Historique de stockage en anglais RK3288; ce n'est pas une revendication de support dans la table de plate-forme plus récente. Le chinois remplace le libellé large de RK356X par des modèles spécifiques.
- L'ancienne comparaison a quatre critères; chinois ajoute le support du système de fichiers. Sa clé publique --Cleartext pour System-Verity se réfère en contexte à un hachage racine et des métadonnées de vérification de confiance, pas une clé de décryptage secrète. L'exemple aes-cbc-plain n'a pas de balise d'authentification. La revendication anti-tamper source décrit le déchiffrement corrompu, et non une intégrité cryptographique ou une garantie de démêlage actif; utilisez un mécanisme de vérification/authentification approprié.
- Chinen met à jour la sortie RSA à $(pwd)/keys/ et la génération de clés à ./build.sh security-createkeys (anglais : répertoire courant et createkeys). Il ajoute tee_arm_v2.config et des exigences strictes en matière de TEE. CONFIG_BLK_DEV_CRYPTOLOOP est marqué pour les noyaux inférieurs à 6.1. Correspondez au SDK et ne combinez pas les choix OPEE V1/V2 mutuellement exclusifs.
- La sécurité est un stockage logique effaçable, non équivalent à RPMB. Anglais dit effacement forcé empêche la normale Secure Boot; chinois dit que TEE réinitialise, perd du contenu, et avertit AVB état verrou peut réinitialiser. Suivez la nouvelle exigence de forcer Lock dans U-Boot vérifié lors de l'utilisation de Sécurité, plutôt que de supposer que la partition ne peut pas être effacée.
- La table de clés marque le stockage de permanent_attributes_cer.bin EFUSE tout en décrivant la fourniture de Fastboot et la vérification RPMB. Ce shorthand n'est pas un fichier brut eFuse. De même, son étiquette de provisionnement SPL ne remplace pas la restriction eFuse uniquement pour PC. Vérifier la mise en page/l'outil SoC.
- avb_user_avb_user_tool.sh est un nom source dupliqué; les commandes utilisent avb_user_tool.sh. L'extraction de table en chinois page-21 est restaurée comme un bloc de code AVB. Code conserve les commentaires originaux et l'emballage PDF; inspecter les commandes fractionnées avant utilisation. Exemple clé privée / mots de passe / hashes ne sont pas des secrets de production.
- Ln -rsf répète security_system.img/security_system.img; ./build.sh après cd output/firmware est également sensible au chemin. Vérifiez les chemins réels. User-partition verity crée vroot mais plus tard les commentaires/montage utilisent les données utilisateur : unifiez le nom de mapper réel avant de lancer. Le code original et l'orthographe path_to_userdate_img sont conservés pour vérification.
- pip/pycrypto dépannage enregistre un environnement historique, pas une dépendance actuelle ou des conseils de sécurité; ne changez pas aveuglément le système Python. RK3506 La mémoire TRUST/réservée ne s'applique qu'à sa configuration; l'erreur TEEC_Opensession a d'autres causes possibles. RV IPC ne peut pas exécuter directement cette démonstration de sécurité : suivez son démarrage rapide. Les droits d'auteur/licences, les identifiants de commit et les commentaires originaux demeurent. Les chiffres techniques anglais sont utilisés pour l'anglais/russe/allemand; les diagrammes ne valident pas la conception électrique d'un tableau.

Vérifiez également le code de signature AVB : il assigne IMAG mais lit IMAGE. L'exemple de récupération utilise toujours le boot --partition_name, et get_from_parameter est un placeholder d'implémentation. Préservé à l'instant, mais vérifier par rapport à la disposition réelle AVB/partition avant l'exécution. Le diagramme historique indique les opérations de chiffrement/décryptage RSA2048; ce schéma n'est pas une spécification du schéma de signature ou du rembourrage réel.

{% endraw %}
