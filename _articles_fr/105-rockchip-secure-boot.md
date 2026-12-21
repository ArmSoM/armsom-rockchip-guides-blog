---
title: 'Guide d''application complet de démarrage sécurisé Rockchip: signature, eFuse, OTP et vérification'
description: 'Guide d''application complet pour les démarrages sécurisés de puces de roche : signature, eFuse, OTP et vérification — RK-SM-YF-024 V2.2.0'
translation_key: 105-rockchip-secure-boot
slug: 105-rockchip-secure-boot
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Secure Boot
- eFuse
- OTP
excerpt: 'Guide d''application complet pour les démarrages sécurisés de puces de roche : signature, eFuse, OTP et vérification — RK-SM-YF-024 V2.2.0'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide d'application complet de démarrage sécurisé Rockchip: signature, eFuse, OTP et vérification

Transcrire et traduire en anglais RK-SM-YF-024 V2.2.0 en conservant la préface technique des pages 2 à 3 et tout le contenu technique des pages 8 à 43. Seul un PDF anglais est disponible; toutes les langues utilisent des chiffres anglais-source, dont certaines interfaces d'outils sont chinoises. Les puces prises en charge suivent la source, pas une extension aux SoCs plus récents ou à tous les tableaux ArmSoM. Vérifier SDK/BSP, Chargeur/U-Boot, ROM, format de clé, tension de programmation et puissance de la carte. Aucune validation matérielle, signature, programmation ou opération de fusible n'a été effectuée.

> La programmation eFuse/OTP est irréversible; des clés ou une tension incorrectes peuvent empêcher le démarrage ou les mises à jour. Il s'agit de procédures de référence pour les fournisseurs, et non d'une recette prête à être utilisée. Les émissions de source sont conservées et enregistrées : §2.5 rsaHash[128] versus RSA2048; RK3336 dans §7.5 versus RK3326 dans §7.6; références croisées obsolètes de section; terminologie de chiffrement/décryptage RSA. Aucune valeur n'est devinée.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip U-Boot](https://github.com/rockchip-linux/u-boot)

## 1. Préface {#1-preface}

Termes (définitions des sources):

| Durée | Définition |
| --- | --- |
| Secteur | La taille du secteur est de 512 octets |
| eFuse | IP mémoire programmable unique dans SoC |
| Chiffrement RSA | Utiliser la clé publique pour le chiffrement |
| Déchiffrement RSA | Utiliser la clé privée pour le décryptage |
| OTP | IP mémoire programmable unique dans SoC |
| MaskRom | BootROM, mémoire de lecture de démarrage en SoC |
| chargeur | Chargeur de démarrage/premier chargeur, généralement RKMiniloader ou SPL(uboot) |
| CODE OBM | Code généralement compilé ou fiable par OEM/OMB |

Ce document décrit l'implémentation de Rockchip secure boot. Il vérifie la validité du firmware pour empêcher les mises à jour et le démarrage invalides du firmware. Les périphériques avec eFuse programmés activent le firmware sécurisé et ne peuvent pas démarrer le firmware non signé; la mise à niveau du firmware non signé ou du firmware signé par une clé non assortie échoue.

Remarque : le firmware valide signé peut toujours démarrer sur des cartes de circuits ou du matériel copiés avec la même plate-forme CPU. Le démarrage sécurisé vérifie la validité du logiciel, pas le matériel.

La source couvre RK3126, RK3128, RK3228, RK3229, RK3288, RK3368, RK3399, RK3228H, RK3328, RK3326, RK3308 et PX30. Caractéristiques: démarrage sécurisé ROM, SHA256, RSA2048 et la vérification du hachage eFuse/OTP de la clé publique.

Exigences de l'outil source : Outil Efuse V1.35 ou ultérieur; SecureBootTool 1.79 ou ultérieur; RKBatchTool 1.8 ou ultérieur (déprécié, utiliser FactoryTool); FactoryTool 1.39 ou ultérieur. Ce sont des exigences historiques du présent document; §7.6 nécessite séparément SecureBootTool V1.9 ou ultérieur.

## 2. Architecture {#2-architecture}

### 2.1 Processus de démarrage sécurisé {#21-secure-boot-process}

![Figure source anglaise, page 8](/docs/rockchip-secure-boot/assets/en-p008-figure-01.webp)

Figure 1-1 Processus de démarrage sécurisé

### 2.2 Séquence de démarrage sécurisée {#22-secure-boot-sequence}

![Figure source anglaise, page 9](/docs/rockchip-secure-boot/assets/en-p009-figure-01.webp)

Figure 1-2 Séquence de démarrage sécurisée

### 2.3 Bouton de MasqueRom au premier chargeur (RKminiLoader/U-Boot) {#23-maskrom-boot-to-the-first-loader-rkminiloaderu-boot}

![Figure source anglaise, page 9](/docs/rockchip-secure-boot/assets/en-p009-figure-02.webp)

Figure 1-3-1 MasqueRom à la séquence de chargeur Première mise en page de chargeur dans la partition utilisateur de flash Tableau 1-1 Première mise en page des données de chargeur

| Gamme | Descriptif |
| --- | --- |
| Secteur 0-63 | 64 secteur inversé |
| premier chargeur(8128 secteur)(5 exemplaires) | partition de chargeur de démarrage |
| 0-2047 | en-tête du chargeur |
| 2048-4095 | clé publique et signature numérique |
| 4096 - | binaire brut |
| ... |  |
| partition de la chargeuse de démarrage copie(4) |  |
| 0-2047 | en-tête du chargeur |
| 2048-4095 | clé publique et signature numérique |
| 4096 - | binaire brut |

Structure de la mise en page des clés publiques et des signatures numériques aux adresses 2048 à 4095:

```c
typedef struct tagBOOT_HEADER
{
    uint32 tag;
    uint32 version;
    uint32 flags;
    uint32 size;
    uint32 reserved1[3];
    uint16 HashBits;
    uint16 RSABits;        /* length in bits of modulus */
    uint32 RSA_N[64];      /* RSA public key*/
    uint32 RSA_E[64];
    uint32 RSA_C[64];
    uint32 HashData[(8+1)*2];
    uint32 signature[64];
}BOOT_HEADER, *PBOOT_HEADER;
```

Clé publique: uint32 RSA_N[64], RSA_E[64], RSA_C[64] ; Signature numérique: uint32 signature[64] Étape1: Obtenez la clé publique de la première partition chargeuse. Étape2: Calculez le hachage(SHA256) de la clé publique et comparez-le avec le hachage stocké en OTP.Si mathed, chargez le premier chargeur avec succès, sinon le démarrage a échoué. Étape3: Calculez le hachage(SHA256) de binaire brut et comparez-le avec le chiffrement RSA2048(ont été obtenus à l'étape1) de la signature numérique. Si la réponse est donnée, charger le premier chargeur avec succès, sinon le démarrage a échoué.

### 2.4 Première démarrage de chargeur vers u-boot (Foot Loader secondaire, option) {#24-first-loader-boot-to-u-bootsecondary-boot-loader-option}

![Figure de source anglaise, page 11](/docs/rockchip-secure-boot/assets/en-p011-figure-01.webp)

Figure 1-4-1 Démarrage vers le flux -uboot

![Figure de source anglaise, page 11](/docs/rockchip-secure-boot/assets/en-p011-figure-02.webp)

La zone U-Boot est 4MB, avec 4 copies. Gammes de sources et contenu:

| Décision | Gamme | Descriptif |
| --- | --- | --- |
| U-Boot | 0-2047 | en-tête, signature numérique |
| U-Boot | 2048- | binaire brut |
| ... | ... | ... |
| Copie U-Boot(3) | 0-2047 | en-tête, signature numérique |
| Copie U-Boot(3) | 2048- | binaire brut |

Tableau 1-4 Mise en page u-boot en flash Structure de l'en-tête avec mise en page numérique à l'adresse 0 à 2047:

```c
typedef struct tag_second_loader_hdr
{
    unsigned char magic[LOADER_MAGIC_SIZE];
    unsigned int version;
    unsigned int reserved0;
    unsigned int loader_load_addr;         /* load to DDR address */
    unsigned int loader_load_size;         /* size in bytes */
    unsigned int crc32;                    /* crc32 */
    unsigned int hash_len;                 /* 20 or 32 , 0 is no hash */
    unsigned char hash[LOADER_HASH_SIZE];  /* sha256 */
    unsigned int js_hash;                  /* js hsah */
    unsigned char reserved[1024-32-32-4];
    unsigned int signTag;                  /* 0x4E474953, "NGIS" */
    unsigned int signlen;                  /* 256 */
    unsigned char rsaHash[256];            /* digital signature */
    unsigned char reserved2[2048-1024-256-8];
}second_loader_hdr;
```

Signature numérique: non signée char rsaHash[256]; l Étape 1: Obtenir la clé publique de la première partition du chargeur l Étape 2: Calculer le hachage (sha256) de la clé publique et la comparer avec le hachage en OTP, si elle est appariée aller à l'étape suivante, sinon le démarrage a échoué. l Étape 3: Calculer le hachage (SHA256) de binaire brut et le comparer avec le chiffrement RSA2048 (ont été obtenus à l'étape 1) de la signature numérique, si elle est appariée, charger avec succès et livrer la clé publique à U-Boot, sinon le démarrage a échoué.

### 2.5 U-Boot Boot pour démarrer l'image avec le noyau Linux {#25-u-boot-boot-to-boot-image-with-linux-kernel}

![Figure de source anglaise, page 12](/docs/rockchip-secure-boot/assets/en-p012-figure-01.webp)

Figure 1-5 Séquence U-Boot pour démarrer Tableau 1-2 Mise en page des données de démarrage

| boot.img | Descriptif |
| --- | --- |
| 0-2047 | en-tête |
| 2048-4095 | signature numérique |
| 4096- | noyau, disque deram, dtb... |
| ... |  |

La structure de la disposition 0-2047(en-tête):

```c
#define BOOT_MAGIC_SIZE 8
#define BOOT_NAME_SIZE 16
#define BOOT_ARGS_SIZE 512
typedef struct tag_boot_img_hdr
{
    unsigned char magic[BOOT_MAGIC_SIZE]; /* "ANDROID!" */
    unsigned int kernel_size;             /* size in bytes */
    unsigned int kernel_addr;             /* physical load addr */
    unsigned int ramdisk_size;            /* size in bytes */
    unsigned int ramdisk_addr;            /* physical load addr */
    unsigned int second_size;             /* size in bytes */
    unsigned int second_addr;             /* physical load addr */
    unsigned int tags_addr;               /* physical addr for kernel tags */
    unsigned int page_size;               /* flash page size we assume */
    unsigned int unused[2];               /* future expansion: should be 0 */
    unsigned char name[BOOT_NAME_SIZE];   /* asciiz product name */
    unsigned char cmdline[BOOT_ARGS_SIZE];
    unsigned int id[8];                   /* timestamp / checksum / sha1 / etc */
    unsigned char reserved[0x400-0x260];
    unsigned int signTag;                 /* 0x4E474953 */
    unsigned int signlen;                 /* 128 */
    unsigned char rsaHash[128];
}boot_img_hdr;
```

Signature numérique : char rsaHash[128] non signé; l Étape 1: U-Boot obtenir la clé publique obtenue du premier chargeur. l Étape 2: Calculer le hachage (sha256) de la clé publique et le comparer avec le hachage en OTP, si le hachage est assorti, sinon le démarrage a échoué. l Étape 3: Hash(SHA256) de binaire brut et le comparer avec le chiffrement RSA2048 (en utilisant la clé publique obtenir à l'étape 1) de la signature numérique, si le boot est assorti, au noyau Linux, sinon le démarrage a échoué.

### 2.6 U-Boot Boot à la récupération {#26-u-boot-boot-to-recovery}

La même chose que le démarrage à l'image de démarrage, détail se référer au chapitre 1.4.

## 3. Mise en page eFuse {#3-efuse-layout}

RK3368, RK3288, RK3229 et RK3228 ont utilisé 1024 bits eFuse pour la mise en page sécurisée des données : Tableau 2-1 eFuse

| Adresses de mots 32 bits | Descriptif |
| --- | --- |
| 0x00 | Sécurité flagBits [7:0] sécurité activer les bits de drapeau [31:8] réservés |
| 0x01-0x3 | Réservé |
| 0x04-0x07 | Réservé |
| 0x8-0xF | Hash à clé publique RSA |
| 0x10-0x17 | Réservé |
| 0x18 | Réservé |
| 0x19-0x1A | Réservé |
| 0x1B-0x1D | Réservé |
| 0x1E | Réservé |
| 0x1F | eFuse écrire les bits de verrouillage |

RK3228H et RK3328 ont utilisé 7680 bits OTP pour le démarrage sécurisé, la disposition des données: Tableau 2-2 OTP data layout

| Adresses de mots 32 bits | Descriptif |
| --- | --- |
| 0-63 | Clé publique (N) |
| 64-127 | Clé publique (E) |
| 128 | Sécurité flagBits [7:0] 0xff: sécurité activez flagBits [15:8] Taille RSA_E (mot uint)Bits [31:16] Réservé |
| 129 | Compteur de révocation du Firmware fiable (ID #0) |
| 130-131 | Compteur de révocation du Firmware non fiable (ID no 1) |
| 132-239 | Réservé |

RK3326 Télécopie : PX30 et RK3308 ont utilisé 4096 bits OTP pour un démarrage sécurisé, disposition des données : Tableau 2-3 Mise en page des données OTP2

| Adresses de mots 32 bits | Descriptif |
| --- | --- |
| 0 | Activer le drapeau de démarrage sécurisé |
| 1-3 | Réservé |
| 4-11 | Hash à clé publique RSA (utilisant SHA256) |
| 12-19 | Clé racine du périphérique |
| 20-23 | Clé de chiffrement FW |
| 24-25 | Compteur de révocation du Firmware fiable (ID #0) |
| 26-31 | Compteur de révocation du Firmware non fiable (ID no 1) |
| 32-97 | Réservé aux OEM |

## 4. Flux global d'exploitation {#4-overall-operation-flow}

Activer le flux de démarrage sécurisé & #160;:

1. Paquet update.img

2. Logiciel de signalisation (update.img)

3. Programme EFUSE ou OTP

4. Mise à jour du micrologiciel(update.img)

5. Vérifier que le démarrage est sécurisé

![Figure de source anglaise, page 18](/docs/rockchip-secure-boot/assets/en-p018-figure-01.webp)

Figure 3-1 Processus de fonctionnement du démarrage sécurisé

## 5. Marquez Update.img {#5-make-updateimg}

### 5.1 Générer des images {#51-generate-images}

Après avoir construit Android, utilisez le script suivant pour générer des images: ./mkimage.sh ota

![Figure de source anglaise, page 21](/docs/rockchip-secure-boot/assets/en-p021-figure-01.webp)

```text
./mkimage.sh ota
TARGET_PRODUCT=rk3288
TARGET_HARDWARE=rk30board
system filesystem is ext4
make ota images...
create boot.img with kernel... done.
create recovery.img with kernel... done.
create misc.img... done.
create system.img... done.
```

Figure 4-1 Script pour générer des images

### 5.2 Packet Update.img {#52-packet-updateimg}

Consultez RKTools/windows/AndroidTool/rockdev/package-file. Ce fichier contrôle quels fichiers seront emballés. Prenez RK3288, par exemple. Changez le chemin de chargement des bootloader, les lignes ressources de commentaires et noyau, définissez la sauvegarde à RESERVED.

![Figure de source anglaise, page 21](/docs/rockchip-secure-boot/assets/en-p021-figure-02.webp)

```text
# NAME      Relative path
#
#HWDEF      HWDEF
package-file    package-file
bootloader  Image/RK3288UbootLoader.bin
parameter   rk3288-3.10-uboot.parameter.txt
#uboot      Image/uboot.img
misc        Image/misc.img
#resource   Image/resource.img
#kernel     Image/kernel.img
boot        Image/boot.img
recovery    Image/recovery.img
system      Image/system.img
# 要写入backup分区的文件就是自身（update.img）
# SELF 是关键字，表示升级文件（update.img）自身
# 在生成升级文件时，不加入SELF文件的内容，但在头部信息中有记录
# 在解包升级文件时，不解包SELF文件的内容
# RESERVED不打包backup
backup      RESERVED
update-script   update-script
recover-script  recover-script
```

Figure 4-2 Fichier de paquets pour contrôler l'emballage Copier les dossiers RKTools/windows vers le système Windows, puis exécutez AndroidTool/rockdev/mkupdate.bat pour générer le update.img.

![Figure de source anglaise, page 22](/docs/rockchip-secure-boot/assets/en-p022-figure-01.webp)

Figure 4-3 Imagerie Script-to-generate

## 6. Flux de signe du micrologiciel {#6-firmware-sign-flow}

Cette instruction est pour les outils Windows, tandis que Linux a ses propres.

### 6.1 Clé RSA de génération {#61-generating-rsa-key}

![Figure de source anglaise, page 24](/docs/rockchip-secure-boot/assets/en-p024-figure-01.webp)

Figure 5-1 SecureBootTool génère la clé RSA

### 6.2 Enregistrer la clé RSA {#62-save-rsa-key}

Cette clé sera utilisée pour le firmware signé et pour OTA, veuillez sauvegarder un stockage sécurisé. NOTE: La paire de clés est TRÈS importante! Assurez-vous de la sauvegarder en toute sécurité. Une fois que vous l'avez perdu ou que vous l'avez fui, votre produit sera exposé à un risque élevé, aussi l'ancien appareil ne pourra plus être mis à jour.

![Figure source anglaise, page 25](/docs/rockchip-secure-boot/assets/en-p025-figure-01.webp)

Figure 5-2 SecureBootTool enregistre la clé RSA

### 6.3 Chargement de la clé RSA {#63-loading-rsa-key}

![Figure source anglaise, page 25](/docs/rockchip-secure-boot/assets/en-p025-figure-02.webp)

Figure 5-3 SecureBootTool charge la clé RSA

### 6.4 Configuration {#64-configuration}

![Figure de source anglaise, page 26](/docs/rockchip-secure-boot/assets/en-p026-figure-01.webp)

Choisissez la plateforme SOC

![Figure de source anglaise, page 26](/docs/rockchip-secure-boot/assets/en-p026-figure-02.webp)

L'option «efuse» signifie utiliser eFuse pour stocker le hachage de la clé publique RSA et permettra de sécuriser le démarrage ROM(recommandé). L'option «soft» est pour certaines applications spéciales, ne permettra pas de sécuriser le démarrage ROM, utilisé RSA1024 et SHA160.

![Figure de source anglaise, page 26](/docs/rockchip-secure-boot/assets/en-p026-figure-03.webp)

Chaque modèle de produit ne générera RSA KEY qu'une seule fois, s'il vous plaît sauvegarde au cas où vous ne pouvez pas mettre à niveau le firmware ou OTA à nouveau.

![Figure de source anglaise, page 26](/docs/rockchip-secure-boot/assets/en-p026-figure-04.webp)

Chargement de la clé RSA de sauvegarde (support ‘.pem=" format de fichier généré par openssl)

![Figure de source anglaise, page 26](/docs/rockchip-secure-boot/assets/en-p026-figure-05.webp)

firmware de signe

### 6.5 Firmware des signes {#65-sign-firmware}

Assurez-vous que les «boot.img» et «recovery.img» sont inclus dans l'image du noyau. Se référer à la commande pack :

![Figure de source anglaise, page 26](/docs/rockchip-secure-boot/assets/en-p026-figure-06.webp)

```text
./mkimage.sh ota
TARGET_PRODUCT=rk3288
TARGET_HARDWARE=rk30board
system filesystem is ext4
make ota images...
create boot.img with kernel... done.
create recovery.img with kernel... done.
create misc.img... done.
create system.img... done.
```

Figure 5-4 Commande de pack Images Ouvrir l'image du firmware :

![Figure de source anglaise, page 27](/docs/rockchip-secure-boot/assets/en-p027-figure-01.webp)

Figure 5-5 SecureBootTool sélectionne le micrologiciel firmware signé :

![Figure de source anglaise, page 27](/docs/rockchip-secure-boot/assets/en-p027-figure-02.webp)

Figure 5-6 Logiciel de démarrage sécurisé signé firmware

## 7. Programmation eFuse {#7-programming-efuse}

### 7.1 Conditions matérielles {#71-hardware-conditions}

Pour la série AP Rockchip, il existe deux façons de programmer des données sécurisées par l'utilisateur. L'un est "eFuse programming", l'autre est "OTP programming" (seulement quelques chips support). Voici l'introduction.

#### 7.1.1 Programmation eFuse {#711-efuse-programming}

RK3126, RK3128, RK3228, RK3229, RK3288, RK3368 et RK3399 supportent la programmation eFuse, comme il est généralement exigé : A. Si les produits n'ont pas besoin de programmation de données eFuse, nous vous conseillons de connecter directement eFuse Power Pin à GND. Éviter les changements de données eFuse causés par une mauvaise exploitation. (RK3126/RK3126C eFuse Power Pin est réutilisé avec la fonction SARDC, de sorte qu'il ne soit pas mis à la terre.) B. Si les produits ont besoin de programmation eFuse, puis connecter une résistance à la traction à GND sur eFuse Power Pin, pour s'assurer que la broche de puissance eFuse ne fluctue pas en état normal de travail. aussi pour éviter les changements de données eFuse causés par une mauvaise exploitation. Cette valeur de résistance à la traction, veuillez vous référer aux schémas de référence de chaque plateforme puce, généralement il est à une plage de 47-010K. C. Il existe deux types d'alimentation pour la programmation eFuse : a) Mode d'alimentation embarqué Avantage : La carte de test PCBA n'est pas nécessaire, vous pouvez programmer les données eFuse d'abord, puis mettre à niveau le firmware. Lorsque le système fonctionne en état normal, le firmware doit s'assurer que la puissance eFuse n'est pas allumée, garder 0V pour éviter toute erreur de fonctionnement. Disadvantange: Le circuit d'alimentation doit être placé sur la carte. Le coût du matériel est augmenté, et vous devez vous assurer que le firmware n'est pas une mauvaise opération à tout moment. Appliquer à: Ce mode d'alimentation s'applique aux clients qui ne veulent pas ajouter de processus d'essai PCBA. Par exemple certains produits BOX, leurs interfaces et assemblage sont à la fois simples, pas besoin de panneau de prise pour utiliser sur le test PCBA. b) Alimentation par PCBA testboard(recommandé) Avantage: Seuls les points d'essai nécessaires. Il n'y a pas de circuit d'alimentation à bord pour que les utilisateurs ne puissent pas se frayer à travers le logiciel aussi. Inconvénient: Augmenter le processus d'essai PCBA, le coût d'essai est plus élevé. l Appliquer à: Produits comme les tablettes, leur montage est compliqué. Si PCBA est anormale, il est plus compliqué de retravailler et de remplacer, donc ces types de produits ont généralement PCBA test process, Programmation eFuse sur ce processus est raisonnable. D. Introduction au circuit électronique : Chaque plate-forme de puces est différente de la tension d'alimentation de eFuse (comme 1.5/1.8/2.5V), le numéro de broche d'alimentation et les exigences de courant sont également différentes.

Nous recommandons que la capacité d'alimentation soit 50mA au-dessus, pour une valeur de tension détaillée et de résistance à la traction, vous pouvez vous référer au schéma. Les conseils résumés sont ci-dessous : Tableau 6-1 Paramètres matériels

| Numéro de pièce de puce | eFusePower | Mode de programmation | VQPS Besoin actuel | Valeur de résistance à la traction | Numéro de la broche eFusePower | Remarque |
| --- | --- | --- | --- | --- | --- | --- |
| RK3126/RK3126C | 2.5V | Puissance par panneau d'essai PCBA | >50mA | Aucun | PIN68 | Réutilisé avec ADC |
| RK3128 | 2.5V | à bord ou à moteur extérieur | >50mA | <=10K | R10 |  |
| RK3168/RK3188 | 1.5V | à bord ou à moteur extérieur | >50mA | <=510R | Y10 |  |
| RK3228/RK3229 | 1.6V | à bord ou à moteur extérieur | >50mA | <=100R | R10 |  |
| RK3288 | 1.5V | à bord ou à moteur extérieur | >50mA | <=510R | P19 |  |
| RK3368 | 1.5V | à bord ou à moteur extérieur | >50mA | <=47R | Y10 |  |
| RK3399 | 1.8V | à bord ou à moteur extérieur | >50mA | <=1K | AD23 |  |

Le mode d'alimentation recommandé est indiqué dans le schéma ci-dessous. a) Partie A : eFuse Circuit d'alimentation, veuillez choisir le numéro de pièce LDO approprié selon les exigences de tension ci-dessus, ce circuit de partie peut être placé sur la carte d'essai PCBA et peut également être placé sur la carte d'essai PCBA. b) Partie B : eFuse Pigne d'alimentation avec résistance à la traction R4(47R-10K), maintenir la tension basse pour éviter toute mauvaise utilisation. Attention : a) RK3126C eFuse est réutilisé avec la fonction ADC, de sorte qu'il ne peut pas connecter la résistance à la traction. b) RK3228/RK3229 eFuse alimentation est suggérée pour être ajustée à 1.55-1.6V, pour être plus stable. c) Si l'appareil utilise le mode d'alimentation embarquée, assurez-vous que eFuse_PWREN, qui est dans le diagramme suivant, soit distribué un GPIO indépendant pour contrôler le LDO. Il doit s'assurer qu'il n'y a pas de sortie d'alimentation sur VCC_eFuse PIN en condition normale de travail.

![Figure de source anglaise, page 31](/docs/rockchip-secure-boot/assets/en-p031-figure-01.webp)

Figure 6-1 Circuit eFuse

#### 7.1.2 Programmation du BTP {#712-otp-programming}

Mode de programmation OTP de support RK3328 et RK3228H, ce mode n'est pas nécessaire circuit d'alimentation externe, OTP_VCC18(PIN16) est toujours alimenté par VCC_18. vous devez seulement exécuter la séquence de temps spéciale pour la programmation OTP, pas besoin de modifications supplémentaires matériel.

![Figure de source anglaise, page 31](/docs/rockchip-secure-boot/assets/en-p031-figure-02.webp)

Figure 6-2 Circuit OTP

### 7.2 UI d'outil {#72-tool-ui}

![Figure de source anglaise, page 31](/docs/rockchip-secure-boot/assets/en-p031-figure-03.webp)

Figure 6-3 U.I. d'outil eFuse

### 7.3 Chargez le Firmware signé {#73-load-the-signed-firmware}

![Figure de source anglaise, page 32](/docs/rockchip-secure-boot/assets/en-p032-figure-01.webp)

Figure 6-4 Logiciels de chargement signés

### 7.4 Cliquez sur 'run' Bouton pour démarrer {#74-click-run-button-to-start}

![Figure de source anglaise, page 32](/docs/rockchip-secure-boot/assets/en-p032-figure-02.webp)

Figure 6-5 Programmation de la puce

### 7.5 Programmation eFuse {#75-programming-efuse}

Connectez l'appareil au PC par câble USB; l'outil programmera automatiquement le hachage de la clé publique RSA à eFuse. Programmation eFuse a besoin d'une alimentation externe, les informations détaillées se référeront à la DATASHEET de SOC. Notice:RK3228H,RK3328,RK3336,RK3308 et PX30 n'ont pas besoin de l'étape 6.2 à 6.4. La programmation sera faite en mettant à niveau le firmware qui a été signé.

### 7.6 Programmation OTP {#76-programming-otp}

RK3228H, RK3328, RK3326, RK3308 et PX30 supportent la programmation OTP. Le programme de hachage à clé publique doit être mis en place par le Bureau du Procureur. Programmation Les performances du BTP sont :

1. Tout d'abord, suivez les étapes ci-dessus pour graver le firmware signé. Si la machine peut démarrer normalement, le processus de signature est correct. Ensuite, OTP peut être programmé.

2. L'outil de signature utilise la version de SecureBootTool V1.9 ou plus. Ouvrez le fichier config.ini dans le répertoire des outils. Trouvez "sign_flag,set"sign_flag=0x20"(bit 5 set 1) qui activez l'écriture OTP dans RKMiniLoader. Sauvegardez le fichier config.ini. Réouvrez SecureBootTool.exe pour signer le firmware ou RKMiniLoader.

![Figure source anglaise, page 33](/docs/rockchip-secure-boot/assets/en-p033-figure-01.webp)

Figure 6-6-1 Outil de coffre sécurisé

![Figure de source anglaise, page 34](/docs/rockchip-secure-boot/assets/en-p034-figure-01.webp)

```text
[System]
support_chip=3308|3326|3399|3228h|3229|3368|3228|3288|3128|3036
new_crypto=3308|3326
#using software to check signature,using sha160 ,belong to "soft_sign"
soft_sign=3128|3036
hard_sign_big_hash=3228h|3368|3228|3288
hard_sign_little_hash=3399
hard_sign_pss=3308|3326|3229

sign_flag=0x20
sign_soft_version=
sign_nonce=
```

Certains commentaires sont coupés au bord droit de la capture d'écran source. Toutes les touches et valeurs de configuration visibles sont transcrites ci-dessus; les terminaisons de commentaires clippés ne sont pas devinées.

Figure 6-6-2 config.ini

3. Utilisez le firmware résigné ou le gravure RKMiniLoader. Après le gravure, redémarrez la machine. Le RKMiniLoader sera responsable de générer le hash de la clé publique et de l'écrire à OTP pendant le démarrage et d'activer le démarrage sécurisé.

![Figure de source anglaise, page 35](/docs/rockchip-secure-boot/assets/en-p035-figure-01.webp)

Figure 6-6-3 Débit du programme de PAO

4. Si le succès du programme OTP, l'impression de port série ►otp écrire la clé succès!!! ►. Si le programme OTP échoue, l'impression de port série"erreur d'écriture ►".

## 8. Mise à niveau du micrologiciel {#8-firmware-upgrade}

### 8.1 Mise à jour du logiciel {#81-firmware-upgrade}

Ouvrez le firmware signé et connectez l'appareil qui a programmé eFuse au PC par câble USB:

![Figure de source anglaise, page 37](/docs/rockchip-secure-boot/assets/en-p037-figure-01.webp)

Figure 7-1 Outil de mise à jour 1 Sélectionnez l'option «Mise à niveau» et cliquez sur le bouton «Run» pour démarrer la mise à jour du firmware et attendre qu'elle soit terminée:

![Figure de source anglaise, page 38](/docs/rockchip-secure-boot/assets/en-p038-figure-01.webp)

Figure 7-2 Outil de mise à niveau 2

## 9. Vérification {#9-verification}

### 9.1 Vérifier la sécurité de l'affichage {#91-check-secure-flag}

Utiliser des outils de port série (p. ex. SecureCRT) pour obtenir le journal de démarrage du système. Ces mots montrent que le démarrage de sécurité est activé : Mode de démarrage sécurisé : 0x1 ou SecureMode = 0x1

![Figure source anglaise, page 40](/docs/rockchip-secure-boot/assets/en-p040-figure-01.webp)

Figure 8-1 Log de démarrage du système

### 9.2 Essai de démarrage sécurisé {#92-secure-boot-test}

Le périphérique qui a programmé eFuse permettra de démarrer en toute sécurité, et ne pourrait pas démarrer à partir du firmware non signé. Donc essayez de mettre à niveau le firmware non signé ou la clé non assortie signée firmware échouera; et mise à niveau apparié firmware signé démarrera le succès. SOC RK3128 et RK3126 échoueront à -attendez pour charger -

![Figure de source anglaise, page 41](/docs/rockchip-secure-boot/assets/en-p041-figure-01.webp)

Figure 8-2 Défaut de mise à niveau 1 Autre SOC échouera à -Télécharger le démarrage -

![Figure de source anglaise, page 41](/docs/rockchip-secure-boot/assets/en-p041-figure-02.webp)

Figure 8-3 Défaut de mise à niveau 2

## 10. Sécuriser le déboguement {#10-secure-debug}

### 10.1 Présentation {#101-introduction}

La fonction de débogage sécurisé ne prend en charge que la vérification sécurisée des démarrages pour mettre à niveau le noyau non signé afin d'accélérer le débogage. Il y a un identifiant CPU unique 128 bits pour chaque SOC. Les outils signés lisent l'ID CPU et utilisent la clé privée RSA pour décrypter et obtiennent un certificat, puis le périphérique utilise la clé publique RSA pour le vérifier. Une fois le certificat vérifié, le périphérique désactivera la vérification sécurisée des démarrages dans uboot.

### 10.2 Processus de débogage sécurisé {#102-secure-debug-process}

![Flux de débogage sécurisé (original anglais)](/docs/rockchip-secure-boot/assets/en-p043-secure-debug.webp)

{% endraw %}
