---
title: 'Rockchip Crypto et HWRNG : pilotes, API librkcrypto et performances'
description: 'Référence complète de Rockchip Crypto V1/V2/V3/V4/CE et HWRNG : configuration du noyau, DTS, structures et API librkcrypto, tests de performances des sources et limitations.'
translation_key: 036-rockchip-crypto-hwrng
slug: 036-rockchip-crypto-hwrng
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- Cryptomonnaie
- HWRNG
- bibliothèquecrypto
- RK3588
- RK3576
keywords: ArmSoM Crypto HWRNG librkcrypto RK3588 RK3576
excerpt: 'Référence complète de Rockchip Crypto V1/V2/V3/V4/CE et HWRNG : configuration du noyau, DTS, structures et API librkcrypto, tests de performances des sources et limitations.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Crypto et HWRNG : pilotes, API librkcrypto et performances

Il s'agit d'une référence de plateforme dérivée de la documentation Rockchip V1.4.2, pas d'un rapport de validation du matériel ArmSoM ou d'une promesse de support sur chaque carte. La source couvre les SoCs, y compris RK3588 et RK3576. Vérifier la configuration du noyau, la disponibilité de l'outil TEE/OTP et la sélection de l'algorithme. La source liste les dépendances du noyau 4.19/5.10/6.1; ces combinaisons ne sont pas interchangeables. L'adaptation spécifique à la Commission n'est toujours pas vérifiée.

L'article chinois suit le PDF chinois de 49 pages ; cet article en anglais suit le PDF anglais de 52 pages et le russe traduit le texte anglais. Les deux sources sont V1.4.2, mais les différences locales sont identifiées en ligne et dans les [notes éditoriales](/docs/rockchip-crypto-hwrng/EDITORIAL-NOTES.md). Tous les chapitres techniques, exemples, paramètres et figures sont conservés. La date de couverture, la classification, les questions juridiques/de contact, le public visé et l'historique des révisions sont omis. Les commentaires du code original sont conservés.

**Risque opérationnel :** Les verrous d'écriture et de lecture OTP peuvent être irréversibles et affecter d'autres régions OTP. Les exemples d'API sont uniquement des documents sources ; aucun test de programmation, de verrouillage ou de chiffrement n’a été effectué. Vérifiez d’abord les guides exacts SoC TRM, OTP/TEE et la mise en œuvre du SDK. Tous les chiffres de performances sont des exemples de sources Rockchip, et non des mesures ArmSoM. Ressources officielles de la plateforme : [Documentation ArmSoM](https://docs.armsom.org/), [Rockchip Linux](https://github.com/rockchip-linux).

Portée technique retenue de la préface source : pilote Rockchip Crypto et HWRNG (TRNG) et développement d'applications de couche supérieure. Ce qui suit est le tableau des versions du produit source, et non une garantie de compatibilité de la carte ArmSoM.

| Nom du chipset | Version du noyau |
|---|---|
| Toutes les puces Rockchip avec IP crypto | Linux 4.19 |
| Toutes les puces Rockchip avec IP crypto | Linux 5.10 |
| Toutes les puces Rockchip avec IP crypto | Linux6.1 |

<!-- Source EN PDF p.7, block 0 -->

## 1. Aperçu général {#1-overview}

<!-- Source EN PDF p.7, block 1 -->

CRYPTO : Il existe actuellement cinq versions de CRYPTO IP sur la plateforme RK, dont CRYPTO V1/V2/V3/V4/CE. La V1 est une IP antérieure, qui prend en charge moins d'algorithmes et de fonctions. Par conséquent, le cœur IP de CRYPTO V2 a été repensé et une série de renforcements fonctionnels et de mises à jour ont été effectués sur la base de V2. V2/V3/V4 était entièrement compatible avec la fonction de génération de base, V3 a ajouté un support de commutation multithread sur la base de V2, V4 a réalisé la réutilisation du cœur IP CRYPTO sur la base de V3 et a réduit la zone de la puce IP.

<!-- Source EN PDF p.7, block 2 -->

RKCE est sur le noyau informatique d'origine, repensez le mode registre et appel, le pilote est complètement incompatible avec V2/V3/V4, réécrivez le nouveau pilote.

<!-- Source EN PDF p.7, block 3 -->

TRNG: La plupart des modules matériels aléatoires de la plateforme de puce existaient auparavant dans l'IP matériel CRYPTO (y compris CRYPTO V1 et certains CRYPTO V2). À partir de RK356x, HWRNG (TRNG) est un module matériel distinct.

<!-- Source EN PDF p.7, block 4 -->

### 1.1 crypto-monnaie v1 {#11-crypto-v1}

<!-- Source EN PDF p.7, block 5 -->

| Algorithme | Descriptif |
|---|---|
| DES/TDES | Prise en charge DES/3DES (mode chaîne ECB et CBC) |
| AES | Prise en charge du mode clé AES 128/192/256 bits, mode chaîne ECB/CBC/CTR/XTS |
| HASH | Support SHA1/SHA256/MD5 (avec rembourrage matériel) Fonction HASH |
| RSA | Support PKA 512/1024/2048 bit Exp Modulateur (RK3126, RK3128, RK3288 et RK3368 ne sont pas pris en charge) |
| TRNG | Prise en charge du générateur de nombres aléatoires vrais (TRNG) 256 bits |


> Différence de source : le §1.1 chinois répertorie en outre TDES EEE/EDE, et le §1.2 limite TDES à EDE. Ces restrictions ne sont pas entièrement indiquées dans le tableau anglais ; vérifiez l’adresse IP et le SDK exacts.



<!-- Source EN PDF p.8, block 9 -->

### 1.2 crypto-monnaie v2 {#12-crypto-v2}

<!-- Source EN PDF p.8, block 11 -->

| Algorithme | Descriptif |
|---|---|
| DES/TDES | Prise en charge du mode bce/CBC/OFB/CFB. |
| AES | Prise en charge du mode ECB/CBC/OFB/CFB/CTR/CTS/XTS/CCM/GCM/CBC-MAC/CMAC. |
| SM4 | Soutien BCE/CBC/OFB/CFB/CTR/CTS/XTS/CCM/GCM/CBC-MAC/MCAC mode. (SM4 est facultatif) |
| HASH | Support MD5/SHA1/SHA224/SHA256/SHA384/SHA512/SM3/SHA512-224/SHA512-256 avec rembourrage matériel. (SM3 est optionnel) |
| HMAC | Support HMAC de SHA-1, SHA-256, SHA-512, MD5, SM3 avec rembourrage matériel. (SM3 est optionnel) |
| RSA/ECC | Supporter jusqu'à 4096 bits PKA opérations mathématiques pour RSA/ECC/SM2. |
| TRNG | Prise en charge du générateur de nombres aléatoires vrais (TRNG) 256 bits |


> Différence de source : le §1.1 chinois répertorie en outre TDES EEE/EDE, et le §1.2 limite TDES à EDE. Ces restrictions ne sont pas entièrement indiquées dans le tableau anglais ; vérifiez l’adresse IP et le SDK exacts.



<!-- Source EN PDF p.8, block 15 -->

### 1.3 crypto-monnaie v3 {#13-crypto-v3}

<!-- Source EN PDF p.8, block 16 -->

Sur la base de l'algorithme Crypto V2, Crypto V3 ajoute une prise en charge multithreading. La plate-forme Cyrpto V3 a été capable d'identifier automatiquement les algorithmes supportés depuis RV1106, donc compatible utilise "rockchip, crypto-v3" comme identifiant.

<!-- Source EN PDF p.8, block 17 -->

### 1.4 crypto-monnaie v4 {#14-crypto-v4}

<!-- Source EN PDF p.8, block 18 -->

Sur la base de l'algorithme crypto v3, une certaine optimisation est effectuée. Dans l'utilisation des pilotes IP et du crypto v3, il peut être compatible avec le code de réutilisation normal. Ce compatible utilise uniformément "rockchip,crypto-v4" comme identifiant.

<!-- Source EN PDF p.8, block 19 -->

### 1,5 crypto ce {#15-crypto-ce}

<!-- Source EN PDF p.8, block 20 -->

RKCE est sur le noyau informatique d'origine, repensez le mode registre et appel, le pilote est complètement incompatible avec V2/V3/V4, réécrivez le nouveau pilote. Ce compatible utilise uniformément "rockchip, crypto-ce" comme identifiant.

<!-- Source EN PDF p.8, block 21 -->

### 1.6 La version crypto IP des puces {#16-the-crypto-ip-version-of-chips}

<!-- Source EN PDF p.8, block 22 -->

La version crypto IP des puces est présentée ci-dessous :

<!-- Source EN PDF p.8, block 23 -->

Les plateformes qui utilisent la crypto V1 sont :

<!-- Source EN PDF p.8, block 24 -->

RK3399, RK3288, RK3368, RK3328/RK3228H, RK322x, RK3128, RK1108, RK3126

<!-- Source EN PDF p.9, block 25 -->

Les plateformes qui utilisent la crypto V2 sont :

<!-- Source EN PDF p.9, block 26 -->

RK3326/PX30, RK3308, RK1808, RV1126/RV1109, RK2206, RK356x, RK3588

<!-- Source EN PDF p.9, block 27 -->

Les plateformes qui utilisent la crypto V3 sont :

<!-- Source EN PDF p.9, block 28 -->

RV1106, RV1103

<!-- Source EN PDF p.9, block 29 -->

Les plateformes qui utilisent la crypto V4 sont :

<!-- Source EN PDF p.9, block 30 -->

RK3528, RK3562, RK3503, RK3506, RK3576, RV1103B, RV1106B

<!-- Source EN PDF p.9, block 31 -->

Les plateformes qui utilisent la crypto CE sont :

<!-- Source EN PDF p.9, block 32 -->

RV1126B

<!-- Source EN PDF p.9, block 33 -->

## 2. Développement des pilotes {#2-driver-development}

<!-- Source EN PDF p.9, block 34 -->

### 2.1 Description du code du pilote {#21-driver-code-description}

<!-- Source EN PDF p.9, block 35 -->

#### 2.1.1 {#211-hwrng}

<!-- Source EN PDF p.9, block 36 -->

Crypto V1 / V2, TRNGV1, RKRNG quatre plateformes sont centralisées dans le même fichier c parce que le pilote HWRNG est relativement simple.

<!-- Source EN PDF p.9, block 37 -->

Le pilote ne distingue pas le modèle de puce spécifique, uniquement en fonction des quatre partitions compatibles « rockchip, cryptov1-rng » et « rockchip, cryptov2-rng », « rockchip, trngv1 », « rockchip, rkrng ». Actuellement, « rockchip, trngv1 » et « rockchip, rkrng » sont un module HWRNG distinct, et les deux autres HWRNG sont intégrés au module Crypto.

<!-- Source EN PDF p.9, block 38 -->

Code source du pilote : drivers/char/hw_random/rockchip-rng.c

<!-- Source EN PDF p.9, block 39 -->

#### 2.1.2 cryptographie {#212-crypto}

<!-- Source EN PDF p.9, block 40 -->

L'algorithme actuel d'implémentation du pilote est le suivant :

<!-- Source EN PDF p.9, block 41 -->

crypto-monnaie v1 :

<!-- Source EN PDF p.9, block 42 -->

AES : BCE/CBC

<!-- Source EN PDF p.9, block 43 -->

DES/TDES : BCE/CBC

<!-- Source EN PDF p.9, block 44 -->

HASH: SHA1/SHA256/MD5

<!-- Source EN PDF p.9, block 45 -->

crypto v2/v3/v4 : (Certains chipsets peuvent ne pas prendre en charge tous les algorithmes)

<!-- Source EN PDF p.9, block 46 -->

AES : BCE/CBC/OFB/CFB/CTR/GCM

<!-- Source EN PDF p.9, block 47 -->

DES/TDES : BCE/CBC/CFB/OFB

<!-- Source EN PDF p.9, block 48 -->

SM4: BCE/CBC/OBF/CFB/OBF/CTR/GCM

<!-- Source EN PDF p.9, block 49 -->

HASH: SHA1/SHA256/SHA384/SHA512/MD5/SM3

<!-- Source EN PDF p.10, block 50 -->

HMAC: HMAC_SHA1/HMAC_SHA256/HMAC_SHA512/HMAC_MD5/HMAC_SM3

<!-- Source EN PDF p.10, block 51 -->

RSA : prend en charge une longueur de clé jusqu'à 4 096 bits.

<!-- Source EN PDF p.10, block 52 -->

Version complète du matériel crypto v2/v3/v4 (le pilote de mode pour les lignes supprimées suivantes n'a pas encore été implémenté) :

<!-- Source EN PDF p.10, block 53 -->

AES(128/192/256) : BCE/CBC/OFB/CFB/CTR/~~XTS/CTS/CCM~~/GCM/~~CBC-MAC/CMAC~~

<!-- Source EN PDF p.10, block 54 -->

SM4: BCE/CBC/OB/CFB/CTR/~~XTS/CTS/CCM~~~/GCM/~CBC-MAC/CCMA~~

<!-- Source EN PDF p.10, block 55 -->

DES/TDES : BCE/CBC/OFB/CFB

<!-- Source EN PDF p.10, block 56 -->

HASH: MD5/SHA-1/SHA256/SHA512/SM3/SHA224/SHA384/~~SHA512_224/SHA512_384~~

<!-- Source EN PDF p.10, block 57 -->

HMAC: SHA-1/SHA-256/SHA-512/MD5/SM3

<!-- Source EN PDF p.10, block 58 -->

RSA : prend en charge une longueur de clé jusqu'à 4 096 bits.

<!-- Source EN PDF p.10, block 59 -->

crypto v2/v3/v4 Tableau des différences matérielles

<!-- Source EN PDF p.10, block 60 -->

| Puce | AES | DES/TDES | SM3/SM4 | HASH | HMAC | RSA/ECC | multi-fils |
|---|---|---|---|---|---|---|---|
| RK3326/PX30/RK3308 | ✓ | ✓ | × | ✓ | ✓ | RSA | × |
| RK1808 | AES-128 | × | × | SHA-1SHA-224/SHA-256/MD5 | ✓ | RSA | × |
| RV1126/RV1109 | AES-128/AES-256 | ✓ | ✓ | ✓ | ✓ | RSA | × |
| RK2206 | ✓ | ✓ | × | ✓ | ✓ | RSA | × |
| RK3568/RK3588 | ✓ | ✓ | ✓ | ✓ | ✓ | RSA | × |
| RV1106/RV1103 | ✓ | ✓ | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RK3562 | ✓ | ✓ | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RK3528 | ✓ | ✓ | ✓ | ✓ | ✓ | RSA | ✓ |
| RK3503/RK3506 | ✓ | × | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RK3576 | ✓ | ✓ | ✓ | ✓ | ✓ | RSA/ECC/SM2 | ✓ |
| RV1103B/RV1106B | ✓ | ✓ | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RV1126B | ✓ | × | ✓ | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA/ECC/SM2 | ✓ |

<!-- Source EN PDF p.10, block 61 -->

Remarque :

<!-- Source EN PDF p.10, block 62 -->

1\. RK1808 : AES prend en charge seulement 128bit. Pour les pilotes du noyau, AES n'est pas pris en charge.

<!-- Source EN PDF p.10, block 63 -->

2\. RV1126/RV1109: AES-192 n'est pas pris en charge, de sorte que la partie AES-192 ne peut être implémentée que par l'algorithme mou, mais l'algorithme mou ne peut pas supporter tous les modes de l'algorithme dur. Il est donc recommandé de ne pas modifier la liste des algorithmes configurés dans le code.

<!-- Source EN PDF p.10, block 64 -->

Le fichier du pilote est affiché comme ci-dessous :

<!-- Source EN PDF p.10, block 65 -->

```text
drivers/crypto/rockchip/rkcrypto // crypto v1/v2/v3/v4 driver
|-- procfs.c // proc statistics info (clock rate, algo list, etc.)
|-- procfs.h // proc head file
|-- rk_crypto_bignum.c // crypto PKA bignum api
|-- rk_crypto_bignum.h // crypto PKA bignum file
|-- rk_crypto_core.c // linux crypto Driver framework and public interface
|-- rk_crypto_core.h // linux crypto common head file
|-- rk_crypto_ecc.c // crypto v4 ecc/sm2 operation implement
|-- rk_crypto_ecc.h // crypto v4 ecc/sm2 register definition
|-- rk_crypto_ahash_utils.c // ahash common api
|-- rk_crypto_ahash_utils.h // ahash common head file
|-- rk_crypto_skcipher_utils.c // skcipher common api
|-- rk_crypto_skcipher_utils.h // skcipher common head file
|-- rk_crypto_utils.c // crypto common api
|-- rk_crypto_utils.h // crypto common head file
|-- rk_crypto_v1.c // crypto v1 hardware related interface implementation
|-- rk_crypto_v1.h // crypto v1 structure and interface declaration
|-- rk_crypto_v1_skcipher.c // crypto v1 block cipher algorithm implement
|-- rk_crypto_v1_ahash.c // crypto v1 hash algorithm implement
|-- rk_crypto_v1_reg.h // crypto v1 hardware register definition
|-- rk_crypto_v2.c // crypto v2 hardware related interface implementation
|-- rk_crypto_v2.h // crypto v2 structure and interface declaration
|-- rk_crypto_v2_skcipher.c // crypto v2 block cipher algorithm implement
|-- rk_crypto_v2_ahash.c // crypto v2 hash algorithm implement
|-- rk_crypto_v2_akcipher.c // crypto v2 RSA/EC algorithm implement
|-- rk_crypto_v2_pka.c // crypto v2 pka operation implement
|-- rk_crypto_v2_reg.h // crypto v2 hardware register definition
|-- rk_crypto_v3.c // crypto v3/v4 Hardware related interface implementation
|-- rk_crypto_v3.h // crypto v3/v4 Structure and interface declaration
|-- rk_crypto_v3_skcipher.c // crypto v3/v4 block cipher algorithm implement
|-- rk_crypto_v3_ahash.c // crypto v3/v4 hash algorithm implement
|-- rk_crypto_v3_reg.h // crypto v3/v4 hardware register definition
|-- rk_ecdsasignature.asn1 // ecdsa signature asn1 struct definition
`-- rk_sm2signature.asn1 // sm2 signature ans1 struct definition
```

<!-- Source EN PDF p.11, block 67 -->

```text
drivers/crypto/rockchip/rkce // crypto ce driver
|-- rkce_akcipher.c // rkce RSA/EC algorithm implement
|-- rkce_akcipher.h // rkce RSA/EC algorithm define
|-- rkce_bignum.c // rkce PKA bignum api
|-- rkce_bignum.h // rkce PKA bignum file
|-- rkce_buf.c // rkce CMA buffer api
|-- rkce_buf.h // rkce CMA buffer file
|-- rkce_core.c // linux crypto Driver framework and public interface
|-- rkce_core.h // linux crypto common head file
|-- rkce_debug.c // rkce debug api
|-- rkce_debug.h // rkce debug file
|-- rkce_dev.c // rkce crypto algorithm registration
|-- rkce_dev.h // rkce crypto head file
|-- rkce_ecc.c // rkce ecc/sm2 operation
|-- rkce_ecc.h // rkce v4 ecc/sm2 register definition
|-- rkce_ecdsasignature.asn1 // ecdsa signature asn1 struct
|-- rkce_error.h // rkce error code define
|-- rkce_hash.c // rkce hash algorithm implement
|-- rkce_hash.h // rkce hash algorithm define
|-- rkce_monitor.c // monitor thread to prevent computation from stalling
|-- rkce_monitor.h // monitor thread head file
|-- rkce_pka.c // rkce pka operation implement
|-- rkce_pka.h // rkce pka operation define
|-- rkce_reg.h // rkce hardware register
|-- rkce_skcipher.c // rkce block cipher algorithm
|-- rkce_skcipher.h // rkce block cipher define
`-- rkce_sm2signature.asn1 // sm2 signature ans1 struct
```

<!-- Source EN PDF p.12, block 69 -->

### 2.2 Activer la gestion {#22-enable-hwrng}

<!-- Source EN PDF p.12, block 70 -->

#### 2.2.1 Configuration du menu {#221-menuconfig}

<!-- Source EN PDF p.12, block 71 -->

Le pilote HWRNG est compilé dans le noyau par défaut et le fichier dts détermine s'il doit être activé.

<!-- Source EN PDF p.12, block 72 -->

La configuration est illustrée dans la figure suivante (les marques rouges indiquent le chemin de configuration et les options qui doivent être configurées).

<!-- Source EN PDF p.12, block 73 -->

![Chiffre technique source — PDF 12](/docs/rockchip-crypto-hwrng/assets/en-p12-figure1.webp)

<!-- Source EN PDF p.12, block 74 -->

Ou ajoutez la déclaration suivante au fichier de configuration (configuré par défaut dans rockchip_defconfig) :

<!-- Source EN PDF p.12, block 75 -->

```text
CONFIG_HW_RANDOM=y
CONFIG_HW_RANDOM_ROCKCHIP=y
```

<!-- Source EN PDF p.12, block 76 -->

#### 2.2.2 Activer le nœud rng dans dts {#222-enable-rng-node-in-dts}

<!-- Source EN PDF p.12, block 77 -->

À l'heure actuelle, la plupart des fichiers dtsi de puces ont été configurés avec des nœuds HWRNG, et il vous suffit d'activer le module rng dans les dts au niveau de la carte, comme indiqué ci-dessous :

<!-- Source EN PDF p.12, block 78 -->

```text
&rng {
    status = "okay";
}
```

<!-- Source EN PDF p.12, block 79 -->

#### 2.2.3 Ajout d'un nœud rng pour la nouvelle puce {#223-added-rng-node-for-new-chip}

<!-- Source EN PDF p.12, block 80 -->

La plupart des plates-formes de puces ont été configurées avec des nœuds RNG. Si le dtsi de la puce n'a pas été configuré avec les nœuds rng, vous pouvez effectuer les opérations suivantes pour les configurer.

<!-- Source EN PDF p.12, block 81 -->

Attention :

<!-- Source EN PDF p.13, block 82 -->

1\. L'adresse de base RNG doit être modifiée en fonction du TRM de la puce. L'adresse de base RNG est l'adresse de base CRYPTO.

<!-- Source EN PDF p.13, block 83 -->

2\. Les macros d'horloges peuvent différer de la plate-forme à la plate-forme. S'il y a une erreur sur dts, vous pouvez aller dans le répertoire include/dt-bindings/clock et exécuter grep -rn CRYPTO pour trouver le nom de macros d'horloge correspondant, comme indiqué ci-dessous:

<!-- Source EN PDF p.13, block 84 -->

```text
troy@inno:~/kernel/include/dt-bindings/clock$ grep -rn CRYPTO
rk3328-cru.h:57:#define SCLK_CRYPTO 59
rk3328-cru.h:206:#define HCLK_CRYPTO_MST 336
rk3328-cru.h:207:#define HCLK_CRYPTO_SLV 337
rk3328-cru.h:284:#define SRST_CRYPTO 68
```

<!-- Source EN PDF p.13, block 85 -->

crypto-monnaie v1 :

<!-- Source EN PDF p.13, block 86 -->

```text
rng: rng@ff060000 {
    compatible = "rockchip,cryptov1-rng";
    reg = <0x0 0xff060000 0x0 0x4000>;
    clocks = <&cru SCLK_CRYPTO>, <&cru HCLK_CRYPTO_SLV>;
    clock-names = "clk_crypto", "hclk_crypto";
    assigned-clocks = <&cru SCLK_CRYPTO>, <&cru HCLK_CRYPTO_SLV>;
    assigned-clock-rates = <150000000>, <100000000>;
    status = "disabled";
};
```

<!-- Source EN PDF p.13, block 87 -->

crypto-monnaie v2 :

<!-- Source EN PDF p.13, block 88 -->

Le TRNG réel n'a pas besoin de compter sur toutes les horloges, mais seulement sur hclk_crypto

<!-- Source EN PDF p.13, block 89 -->

```text
rng: rng@ff500400 {
    compatible = "rockchip,cryptov2-rng";
    reg = <0xff500400 0x80>; # Need to add 0x400 if rng is inside crypto
    clocks = <&cru HCLK_CRYPTO>;
    clock-names = "hclk_crypto";
    power-domains = <&power RV1126_PD_CRYPTO>;
    resets = <&cru SRST_CRYPTO_CORE>;
    reset-names = "reset";
    status = "disabled";
};
```

<!-- Source EN PDF p.13, block 90 -->

version v1 :

<!-- Source EN PDF p.13, block 91 -->

Actuellement, RK3588 et RV1106 utilisent le module de nombre aléatoire de TRNG V1, qui est complètement différent du module TRNG divisé dans Crypto V2 dans la conception et améliore le caractère aléatoire.

<!-- Source EN PDF p.14, block 92 -->

```text
rng: rng@fe378000 {
    compatible = "rockchip,trngv1";
    reg = <0x0 0xfe378000 0x0 0x200>;
    interrupts = <GIC_SPI 400 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&scmi_clk SCMI_HCLK_SECURE_NS>;
    clock-names = "hclk_trng";
    resets = <&scmi_reset SRST_H_TRNG_NS>;
    reset-names = "reset";
    status = "disabled";
};
```

<!-- Source EN PDF p.14, block 93 -->

#### 2.2.4 Vérifiez que HWRNG est activé {#224-verify-that-hwrng-is-enabled}

<!-- Source EN PDF p.14, block 94 -->

1\. Exécutez `cat /sys/devices/virtual/misc/hw_random/rng_current`. Une valeur de `rockchip` identifie le pilote matériel sélectionné.

<!-- Source EN PDF p.14, block 95 -->

2\. Linux : exécuter `cat /dev/hwrng | od -x | head -n 1` obtiendra une ligne de nombres aléatoires, et chaque fois que vous l'exécuterez, le contenu du nombre aléatoire est différent.

<!-- Source EN PDF p.14, block 96 -->

3\. Android : exécutez `cat /dev/hw_random | od -x | head -n 1` pour obtenir une ligne de nombres aléatoires, et chaque fois que vous l'exécutez, le contenu du nombre aléatoire est différent.

<!-- Source EN PDF p.14, block 97 -->

### 2.3 Activer le chiffrement matériel {#23-enable-hardware-crypto}

<!-- Source EN PDF p.14, block 98 -->

Le code du pilote actuel crypto v1 prend en charge rk3328, crypto v2 prend en charge px30 / rv1126 / rk3568 / rk3588, crypto v3 prend en charge rv1106. Pour les plates-formes ci-dessus, activez simplement la configuration et le nœud dts pour activer le chiffrement matériel.

<!-- Source EN PDF p.14, block 99 -->

Les fonctionnalités prises en charge seront reflétées dans les informations du registre depuis RV1106, et Crypto V3 peut automatiquement s'adapter à la nouvelle puce.

<!-- Source EN PDF p.14, block 100 -->

#### 2.3.1 Configuration du menu {#231-menuconfig}

<!-- Source EN PDF p.14, block 101 -->

Après la configuration du menuconfig, le pilote de chiffrement Rockchip sera compilé dans le noyau. Il adaptera automatiquement la version crypto IP en fonction de l’ID compatible avec la plate-forme de puce.

<!-- Source EN PDF p.14, block 102 -->

Vous pouvez voir les éléments de configuration connexes de crypto matériel seulement après s'être assuré que CONFIG_CRYPTO_HW est activé.

<!-- Source EN PDF p.15, block 103 -->

![Chiffre technique source — PDF 15](/docs/rockchip-crypto-hwrng/assets/en-p15-figure1.webp)

<!-- Source EN PDF p.15, block 104 -->

Ou ajoutez la requête suivante au fichier de configuration. CONFIG_CRYPTO_DEV_ROCKCHIP_V3 n'est qu'un exemple. Vous devez la modifier en fonction de la configuration réelle de la puce. Il est recommandé d'utiliser menuconfig, qui sélectionnera automatiquement la plate-forme.

<!-- Source EN PDF p.15, block 105 -->

```text
CONFIG_CRYPTO_HW=y
CONFIG_CRYPTO_DEV_ROCKCHIP=y
CONFIG_CRYPTO_DEV_ROCKCHIP_V3=y
CONFIG_CRYPTO_DEV_ROCKCHIP_DEV=y
```

<!-- Source EN PDF p.15, block 106 -->

#### 2.3.2 Activer les dts du nœud de chiffrement {#232-enable-crypto-node-dts}

<!-- Source EN PDF p.15, block 107 -->

Après avoir confirmé que le nœud crypto dts est correctement configuré, activez simplement le module crypto dans le fichier dts au niveau de la carte, comme indiqué dans ce qui suit :

<!-- Source EN PDF p.15, block 108 -->

```text
&crypto {
    status = "okay";
};
```

<!-- Source EN PDF p.15, block 109 -->

#### 2.3.3 Ajout d'un nœud crypto pour la nouvelle puce {#233-added-crypto-node-for-new-chip}

<!-- Source EN PDF p.15, block 110 -->

S'il n'y a pas de nœud cryptographique dans le fichier chip dtsi, suivez ces étapes pour ajouter la prise en charge.

<!-- Source EN PDF p.15, block 111 -->

1\. Déterminez la version de la puce crypto IP V1 / V2 /V3. Version V3 de RV1106, compatible a été déterminé comme "rockchip, crypto-v3", l'algorithme et la fonctionnalité sont adaptés par le logiciel.

<!-- Source EN PDF p.15, block 112 -->

2\. drivers/crypto/rockchip/rk_crypto_core.c ajouter algs_name, soc_data, informations compatibles.

<!-- Source EN PDF p.15, block 113 -->

```text
/* Add the algorithm information supported by the chip. Px30 belongs to crypto V2. For
the supported algorithms, see crypto_V2_algs */
/* Attention: Crypto_v2_algs is full algorithms supported by crypto V2. */
/* Some chips are trimmed on Crypto V2. For example, RK1808 does not support SHA512
algorithm, so it is necessary to compare TRM to confirm the algorithm supported */
static char *px30_algs_name[] = {
    "ecb(aes)", "cbc(aes)", "xts(aes)",
    "ecb(des)", "cbc(des)",
    "ecb(des3_ede)", "cbc(des3_ede)",
    "sha1", "sha256", "sha512", "md5",
};
/* bind px30_algs_name to px30_soc_data */
static const struct rk_crypto_soc_data px30_soc_data =
    RK_CRYPTO_V2_SOC_DATA_INIT(px30_algs_name, false);
/* bind px30_soc_data to id_table */
static const struct of_device_id crypto_of_id_table[] = {
    /* crypto v2 in belows */
    {
        .compatible = "rockchip,px30-crypto",
        .data = (void *)&px30_soc_data,
    },
    {
        .compatible = "rockchip,rv1126-crypto",
        .data = (void *)&rv1126_soc_data,
    },
    /* crypto v1 in belows */
    {
        .compatible = "rockchip,rk3288-crypto",
        .data = (void *)&rk3288_soc_data,
    },
    { /* sentinel */ }
};
```

<!-- Source EN PDF p.16, block 115 -->

3\. Ajouter un noeud crypto pour une nouvelle puce

<!-- Source EN PDF p.16, block 116 -->

Attention :

<!-- Source EN PDF p.16, block 117 -->

1\. Déterminer l'adresse de base de CRYPTO en fonction de la puce TRM

<!-- Source EN PDF p.16, block 118 -->

2\. Les macros d'horloges peuvent différer de la plate-forme à la plate-forme. S'il y a une erreur sur dts, vous pouvez aller à inclure/dt-liants/clock et grep -rn CRYPTO pour trouver le nom de macros d'horloge correspondant, comme indiqué ci-dessous:

<!-- Source EN PDF p.16, block 119 -->

```text
troy@inno:~/kernel/include/dt-bindings/clock$ grep -rn CRYPTO
rk3328-cru.h:57:#define SCLK_CRYPTO 59
rk3328-cru.h:206:#define HCLK_CRYPTO_MST 336
rk3328-cru.h:207:#define HCLK_CRYPTO_SLV 337
rk3328-cru.h:284:#define SRST_CRYPTO 68
```

<!-- Source EN PDF p.16, block 120 -->

crypto-monnaie v1 :

<!-- Source EN PDF p.17, block 121 -->

```text
crypto: cypto-controller@ff8a0000 { /* crypto base address */
    compatible = "rockchip,rk3288-crypto"; /* platform "rk3399-crypto" */
    reg = <0x0 0xff8a0000 0x0 0x4000>; /* crypto base address */
    interrupts = <GIC_SPI 48 IRQ_TYPE_LEVEL_HIGH>; /* crypto interrupts number */
    clocks = <&cru ACLK_CRYPTO>, <&cru HCLK_CRYPTO>,
             <&cru SCLK_CRYPTO>, <&cru ACLK_DMAC1>;
    clock-names = "aclk", "hclk", "sclk", "apb_pclk";
    resets = <&cru SRST_CRYPTO>;
    reset-names = "crypto-rst";
    status = "disabled";
};
```

<!-- Source EN PDF p.17, block 122 -->

crypto-monnaie v2 :

<!-- Source EN PDF p.17, block 123 -->

Pour la plupart des puces crypto V2, l'adresse de registre de HWRNG se trouve au milieu de la crypto. Par conséquent, vous devez diviser l’espace d’adressage cryptographique en deux parties lors de la configuration de l’adresse d’enregistrement. La première partie est le registre utilisé par le CIPHER et la deuxième partie est le registre utilisé par RSA.

<!-- Source EN PDF p.17, block 124 -->

```text
---------------------- reg map ----------------------
| cipher/hash | rng | pka |
-----------------------------------------------------
```

<!-- Source EN PDF p.17, block 125 -->

```text
crypto: crypto@ff500000 { /* crypto base address */
    compatible = "rockchip,rv1126-crypto"; /* modify platform */
    reg = <0xff500000 0x400>, <0xff500480 0x3B80>; /* crypto base address */
    interrupts = <GIC_SPI 3 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru CLK_CRYPTO_CORE>, <&cru CLK_CRYPTO_PKA>,
    <&cru ACLK_CRYPTO>, <&cru HCLK_CRYPTO>;
    clock-names = "aclk", "hclk", "sclk", "apb_pclk";
    power-domains = <&power RV1126_PD_CRYPTO>;
    resets = <&cru SRST_CRYPTO_CORE>;
    reset-names = "crypto-rst";
    status = "disabled";
};
```

<!-- Source EN PDF p.17, block 126 -->

4\. activer le nœud cryptographique

<!-- Source EN PDF p.17, block 127 -->

```text
&crypto {
    status = "okay";
};
```

<!-- Source EN PDF p.17, block 128 -->

#### 2.3.4 Vérifiez que le chiffrement matériel est activé {#234-verify-that-hardware-crypto-is-enabled}

<!-- Source EN PDF p.17, block 130 -->

Exécutez `cat /proc/crypto | grep rk` pour voir les algorithmes crypto matériels Rockchip enregistrés. L'exemple suivant utilise RV1126.

<!-- Source EN PDF p.17, block 133 -->

```text
driver : pkcs1pad(rsa-rk,sha256)
driver : rsa-rk
driver : hmac-sm3-rk
driver : hmac-md5-rk
driver : hmac-sha512-rk
driver : hmac-sha256-rk
driver : hmac-sha1-rk
driver : sm3-rk
driver : md5-rk
driver : sha512-rk
driver : sha256-rk
driver : sha1-rk
driver : ofb-des3_ede-rk
driver : cfb-des3_ede-rk
driver : cbc-des3_ede-rk
driver : ecb-des3_ede-rk
driver : ofb-des-rk
driver : cfb-des-rk
driver : cbc-des-rk
driver : ecb-des-rk
driver : xts-aes-rk
driver : ctr-aes-rk
driver : cfb-aes-rk
driver : cbc-aes-rk
driver : ecb-aes-rk
driver : xts-sm4-rk
driver : ctr-sm4-rk
driver : ofb-sm4-rk
driver : cfb-sm4-rk
driver : cbc-sm4-rk
driver : ecb-sm4-rk
```

<!-- Source EN PDF p.18, block 135 -->

Vous pouvez afficher les informations sur le pilote de chiffrement Rockchip en exécutant la commande cat /proc/rkcrypto. (Assurez-vous de mettre à jour le dernier code. L'ancien code ne prend pas en charge cette fonction.) Y compris la version cryptographique, la fréquence d'horloge, les algorithmes actuellement disponibles et certaines statistiques sur le fonctionnement actuel du pilote, continueront à s'améliorer et à se compléter à l'avenir. ("CRYPTO V3.0.0.0 multi" indique que la plate-forme actuelle prend en charge le multithreading CRYPTO).

<!-- Source EN PDF p.18, block 136 -->

Remarque : la plateforme RKCE ne génère pas /proc/rkcrypto.

<!-- Source EN PDF p.18, block 137 -->

```text
Rockchip Crypto Version: CRYPTO V2.0.0.0
use_soft_aes192 : false
clock info:
        aclk 350000000
        hclk 150000000
        sclk 350000000
        pka 350000000
Valid algorithms:
        CIPHER:
                ecb(sm4)
                cbc(sm4)
                cfb(sm4)
                ofb(sm4)
                ctr(sm4)
                ecb(aes)
                cbc(aes)
                cfb(aes)
                ofb(aes)
                ctr(aes)
                ecb(des)
                cbc(des)
                cfb(des)
                ofb(des)
                ecb(des3_ede)
                cbc(des3_ede)
                cfb(des3_ede)
                ofb(des3_ede)
        AEAD:
                gcm(sm4)
                gcm(aes)
        HASH:
                sha1
                sha224
                sha256
                sha384
                sha512
                md5
                sm3
        HMAC:
                hmac(sha1)
                hmac(sha256)
                hmac(sha512)
                hmac(md5)
                hmac(sm3)
        ASYM:
                rsa
Statistic info:
        busy_cnt : 1
        equeue_cnt : 28764
        dequeue_cnt : 28765
        done_cnt : 310710
        complete_cnt : 28765
        fake_cnt : 0
        irq_cnt : 310710
        timeout_cnt : 0
        error_cnt : 0
        last_error : 0
Crypto queue usage [0/50], ever_max = 1, status: idle
```

<!-- Source EN PDF p.20, block 139 -->

## 3. Développement de l'espace utilisateur {#3-user-space-development}

<!-- Source EN PDF p.20, block 140 -->

### 3.1 L'espace utilisateur invoque hwrng {#31-user-space-invoke-hwrng}

<!-- Source EN PDF p.20, block 141 -->

Il existe deux manières pour l'espace utilisateur d'obtenir des nombres aléatoires générés par hwrng :

<!-- Source EN PDF p.20, block 142 -->

lire le nœud du pilote du noyau

<!-- Source EN PDF p.20, block 143 -->

invoquer l'API librkcrypto

<!-- Source EN PDF p.20, block 144 -->

Attention :

<!-- Source EN PDF p.20, block 145 -->

1\. Une fois le pilote matériel hwrng enregistré avec succès, l'entropie peut être ajoutée au pilote aléatoire du noyau. Les nombres aléatoires générés par hwrng sont entrés dans le pool d'entropie du pilote aléatoire. Le pilote aléatoire du noyau est CSPRNG (Cryptography Secure Pseudo Random Number Generator), qui répond aux normes de sécurité de la cryptographie. Pour des nombres aléatoires de haute qualité, vous pouvez lire les nœuds /dev/random ou /dev/urandom pour les nombres aléatoires.

<!-- Source EN PDF p.20, block 146 -->

#### 3.1.1 Lire le noeud du pilote du noyau {#311-read-kernel-driver-node}

<!-- Source EN PDF p.20, block 147 -->

Si le noyau a activé le module rng, des nombres aléatoires peuvent être obtenus en lisant des nœuds dans l'espace utilisateur. Linux lit le nœud /dev/hwrng, Android lit le noeud /dev/hw_random. Le code de référence est le suivant:

<!-- Source EN PDF p.20, block 148 -->

```text
#ifdef ANDROID
#define HWRNG_NODE "/dev/hw_random"
#else
#define HWRNG_NODE "/dev/hwrng"
#endif
RK_RES rk_get_random(uint8_t *data, uint32_t len)
{
        RK_RES res = RK_CRYPTO_SUCCESS;
        int hwrng_fd = -1;
        int read_len = 0;
        hwrng_fd = open(HWRNG_NODE, O_RDONLY, 0);
        if (hwrng_fd < 0) {
                E_TRACE("open %s error!", HWRNG_NODE);
                return RK_CRYPTO_ERR_GENERIC;
        }
        read_len = read(hwrng_fd, data, len);
        if (read_len != len) {
                E_TRACE("read %s error!", HWRNG_NODE);
                res = RK_CRYPTO_ERR_GENERIC;
        }
        close(hwrng_fd);
        return res;
}
```

<!-- Source EN PDF p.21, block 150 -->

#### 3.1.2 Invoquer l'API librkcrypto {#312-invoke-librkcrypto-api}

<!-- Source EN PDF p.21, block 151 -->

Voir la description de l'API : rk_get_random.

<!-- Source EN PDF p.21, block 152 -->

### 3.2 L'espace utilisateur invoque le chiffrement matériel {#32-user-space-invoke-hardware-crypto}

<!-- Source EN PDF p.21, block 153 -->

L'espace utilisateur appelle l'interface librkcrypto pour faire fonctionner le module de chiffrement matériel. Cette section fournit des instructions pour librkcrypto.

<!-- Source EN PDF p.21, block 154 -->

Avant utilisation, vérifiez que le chiffrement matériel est activé dans le noyau ; voir §2.3 et §2.3.4 pour la configuration et la vérification.

<!-- Source EN PDF p.21, block 155 -->

#### 3.2.1 Champ d'application {#321-scope-of-application}

<!-- Source EN PDF p.21, block 156 -->

| API | RK3588 | RK356x | RV1109/1126 | d'autres |
|---|---|---|---|---|
| rk_crypto_mem_alloc/libre | ✓ | ✓ | ✓ |  |
| rk_crypto_init/deinit | ✓ | ✓ | ✓ |  |
| rk_get_random | ✓ | ✓ | ✓ |  |
| rk_hash_init/mise à jour/update_virt/finale/rk_hash_virt | ✓ | ✓ | ✓ |  |
| rk_cipher_init/crypt/crypt_virt/final | ✓ | ✓ | ✓ |  |
| rk_ae_init/set_aad/set_aad_virt/crypt/crypt_virt/final | ✓ | ✓ | ✓ |  |
| rk_rsa_pub_encrypt/priv_decrypt/priv_encrypt/pub_decrypt | ✓ | ✓ | ✓ |  |
| rk_rsa_sign/vérifier | ✓ | ✓ | ✓ |  |
| rk_ec_verify | × | × | × | RK3576 |
| rk_write_oem_otp_key | ✓ | ✓ | ✓ |  |
| rk_oem_otp_key_is_written | ✓ | ✓ | ✓ |  |
| rk_set_oem_hr_otp_read_lock | ✓ | × | × |  |
| rk_oem_otp_key_cipher | ✓ | ✓ | ✓ |  |
| rk_oem_otp_key_cipher_virt | ✓ | ✓ | ✓ |  |

<!-- Source EN PDF p.22, block 157 -->

#### 3.2.2 Dépendances des versions {#322-version-dependencies}

<!-- Source EN PDF p.22, block 158 -->

##### 3.2.2.1 V1.3.0 {#3221-v130}

<!-- Source EN PDF p.22, block 159 -->

Les fonctions de bibliothèque Librkcrypto V1.3.0 dépendent des points de commit suivants du noyau. Actuellement, seules les puces plus récentes prennent en charge la fonctionnalité ECC/SM2 (comme RK3576), principalement sur le noyau 6.1.

<!-- Source EN PDF p.22, block 160 -->

1\. noyau 6.1

<!-- Source EN PDF p.22, block 161 -->

```text
commit 3b667c194bcbb60c1087afc54094d585d965f493
Author: Lin Jinhan <troy.lin@rock-chips.com>
Date: Thu Oct 10 17:32:29 2024 +0800
    crypto: rockchip: cryptodev: add ec verify support
    Signed-off-by: Lin Jinhan <troy.lin@rock-chips.com>
    Change-Id: If5372d28643b16c16c86448292887a011c3d9900
```

<!-- Source EN PDF p.22, block 162 -->

##### 3.2.2.2 V1.2.0 {#3222-v120}

<!-- Source EN PDF p.22, block 163 -->

Les fonctions de la bibliothèque Librkcrypto V1.2.0 dépendent des points de validation suivants du noyau. Si le pilote de chiffrement du noyau n'est pas mis à jour vers les points de validation suivants, certaines fonctions peuvent ne pas être disponibles.

<!-- Source EN PDF p.22, block 164 -->

1\. noyau 4.19

<!-- Source EN PDF p.22, block 165 -->

```text
commit c255a0aa097afbf7f28e3c0770c5ab778e5616b2
Author: Lin Jinhan <troy.lin@rock-chips.com>
Date: Tue Sep 13 17:20:46 2022 +0800
    crypto: rockchip: rk3326/px30 add aes gcm support
    Signed-off-by: Lin Jinhan <troy.lin@rock-chips.com>
    Change-Id: I75949554d4f573c63092841eef76765a69cc6b24
```

<!-- Source EN PDF p.22, block 166 -->

2\. noyau 5.10

<!-- Source EN PDF p.22, block 167 -->

```text
commit 47e85085826daf6401265b803ac9ac7116ae6bb4
Author: Lin Jinhan <troy.lin@rock-chips.com>
Date: Tue Sep 13 17:20:46 2022 +0800
    crypto: rockchip: rk3326/px30 add aes gcm support
    Signed-off-by: Lin Jinhan <troy.lin@rock-chips.com>
    Change-Id: I75949554d4f573c63092841eef76765a69cc6b24
```

<!-- Source EN PDF p.23, block 168 -->

#### 3.2.3 Attention {#323-attention}

<!-- Source EN PDF p.23, block 169 -->

La longueur des données d'entrée de l'algorithme symétrique doit être cohérente avec la longueur des données de l'algorithme et du mode sélectionnés. Par exemple, ECB et CBC nécessitent un alignement de blocs, tandis que CTS et CTR ne nécessitent pas d'alignement de longueur de données. Il n'y a pas de remplissage dans l'API.

<!-- Source EN PDF p.23, block 170 -->

Si la quantité de données calculées est assez importante, l'interface algorithme qui transmet les données par dma_fd est recommandée pour améliorer l'efficacité. Comme crypto supporte uniquement les adresses physiques contiguës jusqu'à 4G, le tampon attribué par dma fd doit être physiquement contigu jusqu'à 4G (CMA). Il peut être alloué en utilisant l'interface rk_crypto_mem fournie par librkcrypto, ou attribué par vous-même en utilisant une interface d'allocation de mémoire telle que DRM pour obtenir dma fd.

<!-- Source EN PDF p.23, block 171 -->

Configuration CMA : Crypto ne prend en charge que l'accès aux adresses CMA jusqu'à 4G. Si l'appareil utilise plus de 4 Go de mémoire, vous devez modifier la configuration CMA dans dts. Sinon, rk_crypto_mem peut être alloué avec succès, mais la mémoire allouée ne peut pas être utilisée. Ce qui suit prend la plate-forme rk3588-android.dtsi comme exemple. Dans la commande précédente, 0x10000000 indique l'adresse de début du CMA (256MB, ne modifiez pas la valeur), et 0x00800000 indique la taille du CMA. Vous pouvez modifier la valeur selon vos besoins. Pour plus de détails sur le CMA, consultez la documentation `Rockchip_Developer_Guide_Linux_CMA_CN`.

<!-- Source EN PDF p.23, block 172 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
@@ -70,7 +70,8 @@
                cma {
                          compatible = "shared-dma-pool";
                          reusable;
  - size = <0x0 (8 * 0x100000)>;
  + //size = <0x0 (8 * 0x100000)>;
  + reg = <0x0 0x10000000 0x0 0x00800000>;
                          linux,cma-default;
                  };
```

<!-- Source EN PDF p.23, block 173 -->

Avant d'utiliser l'interface suivante, assurez-vous que la fonction TEE est disponible. Voir `Rockchip_Developer_Guide_TEE_SDK_CN` pour plus de détails.

<!-- Source EN PDF p.23, block 174 -->

rk_write_oem_otp_key

<!-- Source EN PDF p.23, block 175 -->

rk_oem_otp_key_is_written

<!-- Source EN PDF p.23, block 176 -->

rk_set_oem_hr_otp_read_lock

<!-- Source EN PDF p.23, block 177 -->

rk_oem_otp_key_cipher

<!-- Source EN PDF p.23, block 178 -->

rk_oem_otp_key_cipher_virt

<!-- Source EN PDF p.23, block 179 -->

rk_set_oem_hr_otp_read_lock: Si key_id est réglé sur RK_OEM_OTP_KEY0/1/2, les attributs d'autres zones OTP seront affectés après que le réglage aura été réussi. Par exemple, certaines régions OTP deviennent inscriptibles, consultez le document `Rockchip_Developer_Guide_OTP_CN`. Par conséquent, RK_OEM_OTP_KEY3 est recommandé.

<!-- Source EN PDF p.23, block 180 -->

rk_oem_otp_key_cipher_virt : La valeur maximale de len prise en charge est affectée par la mémoire partagée de la TEE, qui peut être plus petite que prévu si la mémoire partagée de la TEE est occupée avant que cette interface ne soit utilisée.

<!-- Source EN PDF p.24, block 181 -->

#### 3.2.4 Structure des données {#324-data-structure}

<!-- Source EN PDF p.24, block 182 -->

##### 3.2.4.1 rk_crypto_mem {#3241-rk_crypto_mem}

<!-- Source EN PDF p.24, block 183 -->

```text
typedef struct {
    void *vaddr;
    int dma_fd;
    size_t size;
} rk_crypto_mem;
```

<!-- Source EN PDF p.24, block 184 -->

- vaddr - adresse virtuelle de la mémoire

<!-- Source EN PDF p.24, block 185 -->

- dma_fd - dma_fd de mémoire

<!-- Source EN PDF p.24, block 186 -->

- taille - taille de la mémoire

<!-- Source EN PDF p.24, block 187 -->

##### 3.2.4.2 rk_cipher_config {#3242-rk_cipher_config}

<!-- Source EN PDF p.24, block 188 -->

```text
typedef struct {
        uint32_t algo;
        uint32_t mode;
        uint32_t operation;
        uint8_t key[64];
        uint32_t key_len;
        uint8_t iv[16];
        void *reserved;
} rk_cipher_config;
```

<!-- Source EN PDF p.24, block 189 -->

- algo - type d'algorithmes, voir RK_CRYPTO_ALGO. La plage de valeurs réelle est soumise à la description de l'API. La même chose ci-dessous.

<!-- Source EN PDF p.24, block 190 -->

- mode - mode algorithmes, voir RK_CIPIHER_MODE. Soutien du mode BCE/CBC/CTR/CFB/OFB/.

<!-- Source EN PDF p.24, block 191 -->

- opération - chiffrer ou décrypter, voir RK_CRYPTO_OPERATION.

<!-- Source EN PDF p.24, block 192 -->

- clé - clé en texte brut. Invalide lorsque la clé OTP est utilisée.

<!-- Source EN PDF p.24, block 193 -->

- key_len - longueur de la clé (unité: octet)

<!-- Source EN PDF p.24, block 194 -->

- iv - le vecteur initial n'est pas valide en mode BCE. Dans d'autres modes, l'exécution de rk_cipher_crypt/crypt_virt mettra automatiquement à jour iv pour plusieurs calculs de segmentation

<!-- Source EN PDF p.24, block 195 -->

- réservé - pour une utilisation future

<!-- Source EN PDF p.25, block 196 -->

##### 3.2.4.3 rk_ae_config {#3243-rk_ae_config}

<!-- Source EN PDF p.25, block 197 -->

```text
typedef struct {
        uint32_t algo;
        uint32_t mode;
        uint32_t operation;
        uint8_t key[32];
        uint32_t key_len;
        uint8_t iv[16];
        uint32_t iv_len;
        uint32_t tag_len;
        uint32_t aad_len;
        uint32_t payload_len;
        void *reserved;
} rk_ae_config;
```

<!-- Source EN PDF p.25, block 198 -->

- algo - type d'algorithmes, voir RK_CRYPTO_ALGO. Support AES/SM4.

<!-- Source EN PDF p.25, block 199 -->

- mode - mode algorithmes, voir RK_CIPIHER_MODE. Support GCM/CCM.

<!-- Source EN PDF p.25, block 200 -->

- opération - chiffrer ou décrypter, voir RK_CRYPTO_OPERATION.

<!-- Source EN PDF p.25, block 201 -->

- clé - clé en texte brut. Invalide lorsque la clé OTP est utilisée.

<!-- Source EN PDF p.25, block 202 -->

- key_len - longueur de la clé (unité: octet)

<!-- Source EN PDF p.25, block 203 -->

- iv - vecteur initial

<!-- Source EN PDF p.25, block 204 -->

- iv_len - longueur initiale du vecteur (unité: octet)

<!-- Source EN PDF p.25, block 205 -->

- tag_len - longueur de l'étiquette (unité: octet)

<!-- Source EN PDF p.25, block 206 -->

- aad_len - longueur aad (unité: octet)

<!-- Source EN PDF p.25, block 207 -->

- payload_len - longueur de charge utile (unité: octet)

<!-- Source EN PDF p.25, block 208 -->

- réservé - pour une utilisation future

<!-- Source EN PDF p.25, block 209 -->

##### 3.2.4.4 rk_hash_config {#3244-rk_hash_config}

<!-- Source EN PDF p.25, block 210 -->

```text
typedef struct {
        uint32_t algo;
        uint8_t *key;
        uint32_t key_len;
} rk_hash_config;
```

<!-- Source EN PDF p.25, block 211 -->

- algo - type d'algorithmes, voir RK_CRYPTO_ALGO. Support HASH/HMAC.

<!-- Source EN PDF p.25, block 212 -->

- key - clé pour hash-mac, valable uniquement lorsque l'algorithme est HMAC

<!-- Source EN PDF p.25, block 213 -->

- key_len - longueur de la clé (unité: octet)

<!-- Source EN PDF p.26, block 214 -->

##### 3.2.4.5 rk_rsa_pub_key {#3245-rk_rsa_pub_key}

<!-- Source EN PDF p.26, block 215 -->

```text
typedef struct {
    const uint8_t *n;
    const uint8_t *e;
    uint16_t n_len;
    uint16_t e_len;
} rk_rsa_pub_key;
```

<!-- Source EN PDF p.26, block 216 -->

- n - module, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.26, block 217 -->

- e - exposant, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.26, block 218 -->

- n_len - longueur du module

<!-- Source EN PDF p.26, block 219 -->

- e_len - longueur de l'exposant

<!-- Source EN PDF p.26, block 220 -->

##### 3.2.4.6 rk_rsa_pub_key_pack {#3246-rk_rsa_pub_key_pack}

<!-- Source EN PDF p.26, block 221 -->

```text
typedef struct {
    enum RK_RSA_KEY_TYPE key_type;
    rk_rsa_pub_key key;
} rk_rsa_pub_key_pack;
```

<!-- Source EN PDF p.26, block 222 -->

- key_type - type de clé, Voir RK_RSA_KEY_TYPE . Support de la clé en texte clair et de la clé chiffrée de chiffrement OTP_KEY, librkcrypto passera la clé au pilote crypto et la déchiffrera avec la clé otp correspondante avant utilisation.

<!-- Source EN PDF p.26, block 223 -->

- clé - clé publique, voir rk_rsa_pub_key .

<!-- Source EN PDF p.26, block 224 -->

##### 3.2.4.7 rk_rsa_priv_key {#3247-rk_rsa_priv_key}

<!-- Source EN PDF p.26, block 225 -->

```text
typedef struct {
    const uint8_t *n;
    const uint8_t *e;
    const uint8_t *d;
    const uint8_t *p;
    const uint8_t *q;
    const uint8_t *dp;
    const uint8_t *dq;
    const uint8_t *qp;
    uint16_t n_len;
    uint16_t e_len;
    uint16_t d_len;
    uint16_t p_len;
    uint16_t q_len;
    uint16_t dp_len;
    uint16_t dq_len;
    uint16_t qp_len;
} rk_rsa_priv_key;
```

<!-- Source EN PDF p.27, block 227 -->

- n - module, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.27, block 228 -->

- e - exposant, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.27, block 229 -->

- d - clé privée, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.27, block 230 -->

- p - facultatif

<!-- Source EN PDF p.27, block 231 -->

- q - facultatif

<!-- Source EN PDF p.27, block 232 -->

- dp - facultatif

<!-- Source EN PDF p.27, block 233 -->

- dq - facultatif

<!-- Source EN PDF p.27, block 234 -->

- qp - facultatif

<!-- Source EN PDF p.27, block 235 -->

- len - les informations de longueur de chaque élément ne seront pas décrites ici

<!-- Source EN PDF p.27, block 236 -->

##### 3.2.4.8 rk_rsa_priv_key_pack {#3248-rk_rsa_priv_key_pack}

<!-- Source EN PDF p.27, block 237 -->

```text
typedef struct {
    enum RK_RSA_KEY_TYPE key_type;
    rk_rsa_priv_key key;
} rk_rsa_priv_key_pack;
```

<!-- Source EN PDF p.27, block 238 -->

- key_type - type de clé, Voir RK_RSA_KEY_TYPE . Supporter la clé en texte simple et la clé en chiffrement chiffré OTP_KEY, librkcrypto passera la clé, avec la clé otp correspondante décryptée avant utilisation.

<!-- Source EN PDF p.27, block 239 -->

- clé - clé privée, voir rk_rsa_priv_key .

<!-- Source EN PDF p.27, block 240 -->

##### 3.2.4.9 rk_ec_pub_key {#3249-rk_ec_pub_key}

<!-- Source EN PDF p.27, block 241 -->

```text
typedef struct {
    uint32_t curve;
    const uint8_t *x;
    const uint8_t *y;
    uint16_t x_len;
    uint16_t y_len;
} rk_ec_pub_key;
```

<!-- Source EN PDF p.27, block 242 -->

- courbe -courbe select, Voir RK_EC_CURVE,.Such as RK_EC_CURVE_SM2/P192/P224/P256...

<!-- Source EN PDF p.27, block 243 -->

- x - La coordonnée x de la clé publique, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.27, block 244 -->

- y - La coordonnée y de la clé publique, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.27, block 245 -->

- x_len - La longueur des données x

<!-- Source EN PDF p.27, block 246 -->

- y_len - La longueur des données y

<!-- Source EN PDF p.28, block 247 -->

##### 3.2.4.10 rk_ec_pub_key_pack {#32410-rk_ec_pub_key_pack}

<!-- Source EN PDF p.28, block 248 -->

```text
typedef struct {
    enum RK_EC_KEY_TYPE key_type;
    rk_ec_pub_key key;
} rk_ec_pub_key_pack;
```

<!-- Source EN PDF p.28, block 249 -->

- key_type - type de clé, Voir RK_EC_KEY_TYPE . Supporter la clé en texte simple et la clé en chiffrement chiffré OTP_KEY, librkcrypto passera la clé, avec la clé otp correspondante décryptée avant utilisation.

<!-- Source EN PDF p.28, block 250 -->

- clé - clé publique, voir rk_ec_pub_key .

<!-- Source EN PDF p.28, block 251 -->

##### 3.2.4.11 rk_ec_priv_key {#32411-rk_ec_priv_key}

<!-- Source EN PDF p.28, block 252 -->

```text
typedef struct {
    uint32_t curve;
    const uint8_t *x;
    const uint8_t *y;
    const uint8_t *d;
    uint16_t x_len;
    uint16_t y_len;
    uint16_t d_len;
} rk_ec_priv_key;
```

<!-- Source EN PDF p.28, block 253 -->

- courbe -courbe select, Voir RK_EC_CURVE,.Such as RK_EC_CURVE_SM2/P192/P224/P256...

<!-- Source EN PDF p.28, block 254 -->

- x - La coordonnée x de la clé publique, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.28, block 255 -->

- y - La coordonnée y de la clé publique, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.28, block 256 -->

- d - La valeur d de la clé privée, identique à OpenSSL, mode big-endian

<!-- Source EN PDF p.28, block 257 -->

- x_len - La longueur des données x

<!-- Source EN PDF p.28, block 258 -->

- y_len - La longueur des données y

<!-- Source EN PDF p.28, block 259 -->

- d_len - La longueur des données d

<!-- Source EN PDF p.28, block 260 -->

##### 3.2.4.12 rk_ec_priv_key_pack {#32412-rk_ec_priv_key_pack}

<!-- Source EN PDF p.28, block 261 -->

```text
typedef struct {
    enum RK_EC_KEY_TYPE key_type;
    rk_ec_priv_key key;
} rk_ec_priv_key_pack;
```

<!-- Source EN PDF p.28, block 262 -->

- key_type - type de clé, Voir RK_EC_KEY_TYPE . Supporter la clé en texte simple et la clé en chiffrement chiffré OTP_KEY, librkcrypto passera la clé, avec la clé otp correspondante décryptée avant utilisation.

<!-- Source EN PDF p.28, block 263 -->

- clé - clé privée, voir rk_ec_priv_key .

<!-- Source EN PDF p.29, block 264 -->

#### 3.2.5 Constante {#325-constant}

<!-- Source EN PDF p.29, block 265 -->

##### 3.2.5.1 RK_CRYPTO_ALGO {#3251-rk_crypto_algo}

<!-- Source EN PDF p.29, block 266 -->

```text
/* crypto algorithm */
enum RK_CRYPTO_ALGO {
        RK_ALGO_CIPHER_TOP = 0x00,
        RK_ALGO_AES,
        RK_ALGO_DES,
        RK_ALGO_TDES,
        RK_ALGO_SM4,
        RK_ALGO_CIPHER_BUTT,
        RK_ALGO_HASH_TOP = 0x10,
        RK_ALGO_MD5,
        RK_ALGO_SHA1,
        RK_ALGO_SHA256,
        RK_ALGO_SHA224,
        RK_ALGO_SHA512,
        RK_ALGO_SHA384,
        RK_ALGO_SHA512_224,
        RK_ALGO_SHA512_256,
        RK_ALGO_SM3,
        RK_ALGO_HASH_BUTT,
        RK_ALGO_HMAC_TOP = 0x20,
        RK_ALGO_HMAC_MD5,
        RK_ALGO_HMAC_SHA1,
        RK_ALGO_HMAC_SHA256,
        RK_ALGO_HMAC_SHA512,
        RK_ALGO_HMAC_SM3,
        RK_ALGO_CMAC_AES,
        RK_ALGO_CBCMAC_AES,
        RK_ALGO_CMAC_SM4,
        RK_ALGO_CBCMAC_SM4,
        RK_ALGO_HMAC_BUTT,
};
```

<!-- Source EN PDF p.30, block 267 -->

##### 3.2.5.2 RK_CIPIHER_MODE {#3252-rk_cipiher_mode}

<!-- Source EN PDF p.30, block 268 -->

```text
/* crypto mode */
enum RK_CIPIHER_MODE {
        RK_CIPHER_MODE_ECB = 0x00,
        RK_CIPHER_MODE_CBC,
        RK_CIPHER_MODE_CTS,
        RK_CIPHER_MODE_CTR,
        RK_CIPHER_MODE_CFB,
        RK_CIPHER_MODE_OFB,
        RK_CIPHER_MODE_XTS,
        RK_CIPHER_MODE_CCM,
        RK_CIPHER_MODE_GCM,
        RK_CIPHER_MODE_BUTT
};
```

<!-- Source EN PDF p.30, block 269 -->

##### 3.2.5.3 RK_OEM_HR_OTP_KEYID {#3253-rk_oem_hr_otp_keyid}

<!-- Source EN PDF p.30, block 270 -->

```text
enum RK_OEM_OTP_KEYID {
        RK_OEM_OTP_KEY0 = 0,
        RK_OEM_OTP_KEY1,
        RK_OEM_OTP_KEY2,
        RK_OEM_OTP_KEY3,
        RK_OEM_OTP_KEY_FW = 10, //key id of fw_encryption_key
        RK_OEM_OTP_KEYMAX
};
```

<!-- Source EN PDF p.30, block 271 -->

##### 3.2.5.4 RK_CRYPTO_OPERATION {#3254-rk_crypto_operation}

<!-- Source EN PDF p.30, block 272 -->

```text
/* Algorithm operation */
#define RK_OP_CIPHER_ENC 1
#define RK_OP_CIPHER_DEC 0
```

<!-- Source EN PDF p.30, block 273 -->

##### 3.2.5.5 RK_RSA_KEY_TYPE {#3255-rk_rsa_key_type}

<!-- Source EN PDF p.30, block 274 -->

```text
enum RK_RSA_KEY_TYPE {
    RK_RSA_KEY_TYPE_PLAIN = 0,
    RK_RSA_KEY_TYPE_KEY0_ENC = RK_OEM_OTP_KEY0 +1,
    RK_RSA_KEY_TYPE_KEY1_ENC,
    RK_RSA_KEY_TYPE_KEY2_ENC,
    RK_RSA_KEY_TYPE_KEY3_ENC,
    RK_RSA_KEY_TYPE_MAX,
};
```

<!-- Source EN PDF p.31, block 275 -->

##### 3.2.5.6 RK_RSA_CRYPT_PADDING {#3256-rk_rsa_crypt_padding}

<!-- Source EN PDF p.31, block 276 -->

```text
enum RK_RSA_CRYPT_PADDING {
    RK_RSA_CRYPT_PADDING_NONE = 0x00, /* without padding */
    RK_RSA_CRYPT_PADDING_BLOCK_TYPE_0, /* PKCS#1 block type 0 padding*/
    RK_RSA_CRYPT_PADDING_BLOCK_TYPE_1, /* PKCS#1 block type 1padding*/
    RK_RSA_CRYPT_PADDING_BLOCK_TYPE_2, /* PKCS#1 block type 2 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA1, /* PKCS#1 RSAES-OAEP-SHA1 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA224, /* PKCS#1 RSAES-OAEP-SHA224 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA256, /* PKCS#1 RSAES-OAEP-SHA256 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA384, /* PKCS#1 RSAES-OAEP-SHA384 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA512, /* PKCS#1 RSAES-OAEP-SHA512 padding*/
    RK_RSA_CRYPT_PADDING_PKCS1_V1_5, /* PKCS#1 RSAES-PKCS1_V1_5 padding*/
};
```

<!-- Source EN PDF p.31, block 277 -->

##### 3.2.5.7 RK_RSA_SIGN_PADDING {#3257-rk_rsa_sign_padding}

<!-- Source EN PDF p.31, block 278 -->

```text
enum RK_RSA_SIGN_PADDING {
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA1 = 0x100,/* PKCS#1 RSASSA_PKCS1_V15_SHA1 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA224, /* PKCS#1 RSASSA_PKCS1_V15_SHA224 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA256, /* PKCS#1 RSASSA_PKCS1_V15_SHA256 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA384, /* PKCS#1 RSASSA_PKCS1_V15_SHA384 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA512, /* PKCS#1 RSASSA_PKCS1_V15_SHA512 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA1, /* PKCS#1 RSASSA_PKCS1_PSS_SHA1 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA224, /* PKCS#1 RSASSA_PKCS1_PSS_SHA224 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA256, /* PKCS#1 RSASSA_PKCS1_PSS_SHA256 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA384, /* PKCS#1 RSASSA_PKCS1_PSS_SHA1 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA512, /* PKCS#1 RSASSA_PKCS1_PSS_SHA256 signature*/
};
```

<!-- Source EN PDF p.31, block 279 -->

##### 3.2.5.8 RK_EC_KEY_TYPE {#3258-rk_ec_key_type}

<!-- Source EN PDF p.31, block 280 -->

```text
enum RK_EC_KEY_TYPE {
    RK_EC_KEY_TYPE_PLAIN = 0,
    RK_EC_KEY_TYPE_KEY0_ENC = RK_OEM_OTP_KEY0 +1,
    RK_EC_KEY_TYPE_KEY1_ENC,
    RK_EC_KEY_TYPE_KEY2_ENC,
    RK_EC_KEY_TYPE_KEY3_ENC,
    RK_EC_KEY_TYPE_MAX,
};
```

<!-- Source EN PDF p.32, block 281 -->

##### 3.2.5.9 RK_EC_CURVE {#3259-rk_ec_curve}

<!-- Source EN PDF p.32, block 282 -->

```text
enum RK_EC_CURVE {
    RK_EC_CURVE_SM2 = 0,
    RK_EC_CURVE_P192,
    RK_EC_CURVE_P224,
    RK_EC_CURVE_P256,
    RK_EC_CURVE_P384,
    RK_EC_CURVE_P521,
};
```

<!-- Source EN PDF p.32, block 283 -->

##### 3.2.5.10 Autres constantes {#32510-other-constants}

<!-- Source EN PDF p.32, block 284 -->

```text
/* Algorithm block length */
#define DES_BLOCK_SIZE 8
#define AES_BLOCK_SIZE 16
#define SM4_BLOCK_SIZE 16
#define SHA1_HASH_SIZE 20
#define SHA224_HASH_SIZE 28
#define SHA256_HASH_SIZE 32
#define SHA384_HASH_SIZE 48
#define SHA512_HASH_SIZE 64
#define MD5_HASH_SIZE 16
#define SM3_HASH_SIZE 32
#define AES_AE_DATA_BLOCK 128
#define MAX_HASH_BLOCK_SIZE 128
#define MAX_TDES_KEY_SIZE 24
#define MAX_AES_KEY_SIZE 32
#define MAX_AE_TAG_SIZE 16
#define RSA_BITS_1024 1024
#define RSA_BITS_2048 2048
#define RSA_BITS_3072 3072
#define RSA_BITS_4096 4096
#define MAX_RSA_KEY_BITS RSA_BITS_4096
#define RK_CRYPTO_MAX_DATA_LEN (1 * 1024 * 1024)
```

<!-- Source EN PDF p.32, block 285 -->

#### 3.2.6 API {#326-api}

<!-- Source EN PDF p.32, block 286 -->

##### 3.2.6.1 Types de données {#3261-data-type}

<!-- Source EN PDF p.32, block 287 -->

```text
typedef uint32_t RK_RES;
typedef uint32_t rk_handle;
```

<!-- Source EN PDF p.33, block 288 -->

##### 3.2.6.2 Codes de retour {#3262-return-codes}

<!-- Source EN PDF p.33, block 289 -->

```text
/* API return codes */
#define RK_CRYPTO_SUCCESS 0x00000000
#define RK_CRYPTO_ERR_GENERIC 0xF0000000
#define RK_CRYPTO_ERR_PARAMETER 0xF0000001
#define RK_CRYPTO_ERR_STATE 0xF0000002
#define RK_CRYPTO_ERR_NOT_SUPPORTED 0xF0000003
#define RK_CRYPTO_ERR_OUT_OF_MEMORY 0xF0000004
#define RK_CRYPTO_ERR_ACCESS_DENIED 0xF0000005
#define RK_CRYPTO_ERR_BUSY 0xF0000006
#define RK_CRYPTO_ERR_TIMEOUT 0xF0000007
#define RK_CRYPTO_ERR_UNINITED 0xF0000008
#define RK_CRYPTO_ERR_KEY 0xF0000009
#define RK_CRYPTO_ERR_VERIFY 0xF000000A
#define RK_CRYPTO_ERR_PADDING 0xF000000B
#define RK_CRYPTO_ERR_PADDING_OVERFLOW 0xF000000C
#define RK_CRYPTO_ERR_MAC_INVALID 0xF000000D
```

<!-- Source EN PDF p.33, block 290 -->

##### 3.2.6.3 rk_crypto_mem_alloc {#3263-rk_crypto_mem_alloc}

<!-- Source EN PDF p.33, block 291 -->

```text
rk_crypto_mem *rk_crypto_mem_alloc(size_t size);
```

<!-- Source EN PDF p.33, block 292 -->

fonction

<!-- Source EN PDF p.33, block 293 -->

Pour demander un bloc de mémoire, rk_crypto_mem est retourné, qui contient l'adresse virtuelle de la mémoire et dma_fd.

<!-- Source EN PDF p.33, block 294 -->

paramètres

<!-- Source EN PDF p.33, block 295 -->

- [in] size - taille de la mémoire à allouer

<!-- Source EN PDF p.33, block 296 -->

- [out] mémoire - informations d'adresse mémoire, voir rk_crypto_mem .

<!-- Source EN PDF p.33, block 297 -->

Attention

<!-- Source EN PDF p.33, block 298 -->

1\. La taille maximale de la mémoire dépend de la taille et de l'utilisation du tampon CMA du noyau.

<!-- Source EN PDF p.33, block 299 -->

##### 3.2.6.4 rk_crypto_mem_free {#3264-rk_crypto_mem_free}

<!-- Source EN PDF p.33, block 300 -->

```text
void rk_crypto_mem_free(rk_crypto_mem *memory);
```

<!-- Source EN PDF p.33, block 301 -->

fonction

<!-- Source EN PDF p.33, block 302 -->

Libérez la mémoire attribuée par rk_crypto_mem_alloc.

<!-- Source EN PDF p.33, block 303 -->

paramètres

<!-- Source EN PDF p.33, block 304 -->

- [in] memory - info d'adresse mémoire, voir rk_crypto_mem .

<!-- Source EN PDF p.34, block 305 -->

##### 3.2.6.5 rk_crypto_init {#3265-rk_crypto_init}

<!-- Source EN PDF p.34, block 306 -->

```text
RK_RES rk_crypto_init(void);
```

<!-- Source EN PDF p.34, block 307 -->

fonction

<!-- Source EN PDF p.34, block 308 -->

initialisation cryptographique, telle que les nœuds de périphériques ouverts, etc.

<!-- Source EN PDF p.34, block 309 -->

paramètres

<!-- Source EN PDF p.34, block 310 -->

Aucun

<!-- Source EN PDF p.34, block 311 -->

##### 3.2.6.6 rk_crypto_deinit {#3266-rk_crypto_deinit}

<!-- Source EN PDF p.34, block 312 -->

```text
void rk_crypto_deinit(void);
```

<!-- Source EN PDF p.34, block 313 -->

fonction

<!-- Source EN PDF p.34, block 314 -->

Libérez les ressources de chiffrement, telles que la fermeture des nœuds de périphérique.

<!-- Source EN PDF p.34, block 315 -->

paramètres

<!-- Source EN PDF p.34, block 316 -->

Aucun

<!-- Source EN PDF p.34, block 317 -->

##### 3.2.6.7 rk_hash_init {#3267-rk_hash_init}

<!-- Source EN PDF p.34, block 318 -->

```text
RK_RES rk_hash_init(rk_hash_config *config, rk_handle *handle);
```

<!-- Source EN PDF p.34, block 319 -->

fonction

<!-- Source EN PDF p.34, block 320 -->

Initialise l'algorithme de hachage, prend en charge MD5/SHA1/SHA224/SHA256/SHA384/SHA512/SM3.

<!-- Source EN PDF p.34, block 321 -->

paramètres

<!-- Source EN PDF p.34, block 322 -->

- [in] config - configuration de hachage/hmac

<!-- Source EN PDF p.34, block 323 -->

- Poignée [out] - poignée de hachage/hmac

<!-- Source EN PDF p.34, block 324 -->

Attention

<!-- Source EN PDF p.34, block 325 -->

1\. Après que rk_hash_init ait réussi, rk_hash_final doit être appelé à détruire des ressources, que rk_hash_update() ou rk_hash_update_virt aient été exécutés avec succès ou non.

<!-- Source EN PDF p.34, block 326 -->

2\. Si rk_hash_init retourne RK_CRYPTO_ERR_BUSY, la plate-forme ne supporte pas le multithreading et une seule poignée peut fonctionner à la fois. Vous devez attendre que la poignée précédente soit libérée avant de postuler pour une nouvelle poignée.

<!-- Source EN PDF p.35, block 327 -->

##### 3.2.6.8 rk_hash_update {#3268-rk_hash_update}

<!-- Source EN PDF p.35, block 328 -->

```text
RK_RES rk_hash_update(rk_handle handle, int data_fd, uint32_t data_len);
```

<!-- Source EN PDF p.35, block 329 -->

fonction

<!-- Source EN PDF p.35, block 330 -->

Recevoir dma_fd de données en entrée, calculer la valeur hash/hmac et prendre en charge plusieurs calculs de paquets.

<!-- Source EN PDF p.35, block 331 -->

paramètres

<!-- Source EN PDF p.35, block 332 -->

- [in] handle - handle de hachage/hmac

<!-- Source EN PDF p.35, block 333 -->

- [in] data_fd - poignée de données à calculer

<!-- Source EN PDF p.35, block 334 -->

- [in] data_len - longueur des données (unité: octet)

<!-- Source EN PDF p.35, block 335 -->

Attention

<!-- Source EN PDF p.35, block 336 -->

1\. poignée doit être initialisée avec rk_hash_init().

<!-- Source EN PDF p.35, block 337 -->

2\. Il peut être appelé plusieurs fois pour alimenter les données à calculer.

<!-- Source EN PDF p.35, block 338 -->

3\. La longueur des données data_len doit être de 64 octets alignés si les données ne constituent pas le dernier groupe de données.

<!-- Source EN PDF p.35, block 339 -->

##### 3.2.6.9 rk_hash_update_virt {#3269-rk_hash_update_virt}

<!-- Source EN PDF p.35, block 340 -->

```text
RK_RES rk_hash_update_virt(rk_handle handle, uint8_t *data, uint32_t data_len);
```

<!-- Source EN PDF p.35, block 341 -->

fonction

<!-- Source EN PDF p.35, block 342 -->

Recevez les données d'adresse virtuelle en entrée et calcule la valeur de hachage. Prend en charge plusieurs calculs de paquets.

<!-- Source EN PDF p.35, block 343 -->

paramètres

<!-- Source EN PDF p.35, block 344 -->

- [in] handle - handle de hachage/hmac

<!-- Source EN PDF p.35, block 345 -->

- [in] data - données à calculer

<!-- Source EN PDF p.35, block 346 -->

- [in] data_len - longueur des données (unité: octet)

<!-- Source EN PDF p.35, block 347 -->

Attention

<!-- Source EN PDF p.35, block 348 -->

1\. poignée doit être initialisée avec rk_hash_init().

<!-- Source EN PDF p.35, block 349 -->

2\. Il peut être appelé plusieurs fois pour alimenter les données à calculer.

<!-- Source EN PDF p.35, block 350 -->

3\. La longueur des données data_len doit être de 64 octets alignés si les données ne constituent pas le dernier groupe de données.

<!-- Source EN PDF p.35, block 351 -->

##### 3.2.6.10 rk_hash_final {#32610-rk_hash_final}

<!-- Source EN PDF p.35, block 352 -->

```text
RK_RES rk_hash_final(rk_handle handle, uint8_t *hash);
```

<!-- Source EN PDF p.35, block 353 -->

fonction

<!-- Source EN PDF p.35, block 354 -->

Une fois toutes les données calculées, l'interface est appelée pour obtenir la valeur finale de hachage/hmac et libérer le handle. Si vous devez interrompre le calcul, vous devez également appeler cette interface pour terminer le calcul du hachage.

<!-- Source EN PDF p.36, block 355 -->

paramètres

<!-- Source EN PDF p.36, block 356 -->

- [in] handle-hash/hmac handle

<!-- Source EN PDF p.36, block 357 -->

- [out] hash - sortie de hash/hmac

<!-- Source EN PDF p.36, block 358 -->

Attention

<!-- Source EN PDF p.36, block 359 -->

1\. poignée doit être initialisée avec rk_hash_init().

<!-- Source EN PDF p.36, block 360 -->

2\. La taille du tampon de sortie hash/hmac doit être supérieure ou égale à la longueur du hachage.

<!-- Source EN PDF p.36, block 361 -->

##### 3.2.6.11 rk_hash_virt {#32611-rk_hash_virt}

<!-- Source EN PDF p.36, block 362 -->

```text
RK_RES rk_hash_virt(uint32_t algo, const uint8_t *input, uint32_t in_len,
             uint8_t *hash, uint32_t *hash_len);
```

<!-- Source EN PDF p.36, block 363 -->

fonction

<!-- Source EN PDF p.36, block 364 -->

Reçoit les données d'adresse virtuelle en entrée et calcule la valeur de hachage en une seule fois

<!-- Source EN PDF p.36, block 365 -->

paramètres

<!-- Source EN PDF p.36, block 366 -->

- [in] algo-hash algo, comme RK_ALGO_MD5/SHA1/SHA256...

<!-- Source EN PDF p.36, block 367 -->

- [in] input- adresse virtuelle du hachage à calculer

<!-- Source EN PDF p.36, block 368 -->

- [in] in_len- la longueur de l'entrée (unité: octet)

<!-- Source EN PDF p.36, block 369 -->

- [out] hash - sortie du hachage

<!-- Source EN PDF p.36, block 370 -->

- [in/out] hash_len - l'entrée indique la taille du tampon de hachage, et la sortie indique la longueur réelle du hachage

<!-- Source EN PDF p.36, block 371 -->

##### 3.2.6.12 rk_cipher_init {#32612-rk_cipher_init}

<!-- Source EN PDF p.36, block 372 -->

```text
RK_RES rk_cipher_init(rk_cipher_config *config, rk_handle *handle);
```

<!-- Source EN PDF p.36, block 373 -->

fonction

<!-- Source EN PDF p.36, block 374 -->

Initialiser les algorithmes de chiffrement symétrique. Supporter le type d'algorithmes TDES/AES/SM4. Supporter le mode BCE/CBC/CTR/CFB/OFB.

<!-- Source EN PDF p.36, block 375 -->

paramètres

<!-- Source EN PDF p.36, block 376 -->

- [in] config - algorithme, motif, clé, iv, etc. Voir rk_cipher_config

<!-- Source EN PDF p.36, block 377 -->

- [out] handle - handle du chiffre

<!-- Source EN PDF p.36, block 378 -->

Attention

<!-- Source EN PDF p.36, block 379 -->

1\. Après init réussit, rk_cipher_final() doit être appelé pour détruire les ressources connexes, que rk_cipher_crypt/crypt_virt() ait été exécuté avec succès.

<!-- Source EN PDF p.37, block 380 -->

##### 3.2.6.13 rk_cipher_crypt {#32613-rk_cipher_crypt}

<!-- Source EN PDF p.37, block 381 -->

```text
RK_RES rk_cipher_crypt(rk_handle handle, int in_fd, int out_fd, uint32_t len);
```

<!-- Source EN PDF p.37, block 382 -->

fonction

<!-- Source EN PDF p.37, block 383 -->

Recevoir dma_fd de données pour effectuer le chiffrement et le décryptage en utilisant un algorithme de chiffrement symétrique.

<!-- Source EN PDF p.37, block 384 -->

paramètres

<!-- Source EN PDF p.37, block 385 -->

- [in] handle - handle du chiffre

<!-- Source EN PDF p.37, block 386 -->

- [in] in_fd - dma_fd de données d'entrée

<!-- Source EN PDF p.37, block 387 -->

- [out] out_fd - dma_fd de données de sortie

<!-- Source EN PDF p.37, block 388 -->

- [in] len - longueur des données d'entrée (Unité : octet)

<!-- Source EN PDF p.37, block 389 -->

Attention

<!-- Source EN PDF p.37, block 390 -->

1\. poignée doit être initialisée avec rk_cipher_init().

<!-- Source EN PDF p.37, block 391 -->

2\. in_fd et out_fd peuvent être les mêmes dma_fd.

<!-- Source EN PDF p.37, block 392 -->

3\. Après le calcul, iv dans rk_cipher_config sera mis à jour. Répétez plusieurs fois, peut réaliser l'appel segmenté.

<!-- Source EN PDF p.37, block 393 -->

##### 3.2.6.14 rk_cipher_crypt_virt {#32614-rk_cipher_crypt_virt}

<!-- Source EN PDF p.37, block 394 -->

```text
RK_RES rk_cipher_crypt_virt(rk_handle handle, const uint8_t *in, uint8_t *out, uint32_t
len);
```

<!-- Source EN PDF p.37, block 395 -->

fonction

<!-- Source EN PDF p.37, block 396 -->

Recevez l'adresse virtuelle des données pour effectuer le cryptage et le déchiffrement à l'aide d'un algorithme de chiffrement symétrique.

<!-- Source EN PDF p.37, block 397 -->

paramètres

<!-- Source EN PDF p.37, block 398 -->

- [in] handle - handle du chiffre

<!-- Source EN PDF p.37, block 399 -->

- [in] in - tampon de données d'entrée

<!-- Source EN PDF p.37, block 400 -->

- [out] out - tampon de données de sortie

<!-- Source EN PDF p.37, block 401 -->

- [in] len - longueur des données d'entrée (Unité : octet)

<!-- Source EN PDF p.37, block 402 -->

Attention

<!-- Source EN PDF p.37, block 403 -->

1\. poignée doit être initialisée avec rk_cipher_init().

<!-- Source EN PDF p.37, block 404 -->

2\. l'entrée et la sortie peuvent être le même tampon.

<!-- Source EN PDF p.37, block 405 -->

3\. Après le calcul, iv dans rk_cipher_config sera mis à jour. Répétez plusieurs fois, peut réaliser l'appel segmenté.

<!-- Source EN PDF p.38, block 406 -->

##### 3.2.6.15 rk_cipher_final {#32615-rk_cipher_final}

<!-- Source EN PDF p.38, block 407 -->

```text
RK_RES rk_cipher_final(rk_handle handle);
```

<!-- Source EN PDF p.38, block 408 -->

fonction

<!-- Source EN PDF p.38, block 409 -->

Terminez le processus de calcul et relâchez la poignée.

<!-- Source EN PDF p.38, block 410 -->

paramètres

<!-- Source EN PDF p.38, block 411 -->

- [in] handle - poignée de chiffrement qui doit être initialisée avec rk_cipher_init().

<!-- Source EN PDF p.38, block 412 -->

##### 3.2.6.16 rk_get_random {#32616-rk_get_random}

<!-- Source EN PDF p.38, block 413 -->

```text
RK_RES rk_get_random(uint8_t *data, uint32_t len)
```

<!-- Source EN PDF p.38, block 414 -->

fonction

<!-- Source EN PDF p.38, block 415 -->

Obtient un nombre aléatoire de la longueur spécifiée à partir de HWRNG.

<!-- Source EN PDF p.38, block 416 -->

paramètres

<!-- Source EN PDF p.38, block 417 -->

- [out] données - données aléatoires

<!-- Source EN PDF p.38, block 418 -->

- [in] len - la longueur du nombre aléatoire à obtenir (Unité : octet)

<!-- Source EN PDF p.38, block 419 -->

##### 3.2.6.17 rk_write_oem_otp_key {#32617-rk_write_oem_otp_key}

<!-- Source EN PDF p.38, block 420 -->

```text
RK_RES rk_write_oem_otp_key(enum RK_OEM_OTP_KEYID key_id, uint8_t *key,
                            uint32_t key_len);
```

<!-- Source EN PDF p.38, block 421 -->

fonction

<!-- Source EN PDF p.38, block 422 -->

Écrit la clé en texte brut dans la région OTP OEM spécifiée.

<!-- Source EN PDF p.38, block 423 -->

Pour plus de détails sur les fonctionnalités OEM OTP, voir `Rockchip_Developer_Guide_OTP_CN`.

<!-- Source EN PDF p.38, block 424 -->

paramètres

<!-- Source EN PDF p.38, block 425 -->

- [in] key_id - l'index de la région clé à écrire

<!-- Source EN PDF p.38, block 426 -->

- Clé [in] - texte brut de la clé

<!-- Source EN PDF p.38, block 427 -->

- [in] key_len - longueur de la clé en texte clair (unité: octet)

<!-- Source EN PDF p.38, block 428 -->

Attention

<!-- Source EN PDF p.38, block 429 -->

1\. Key_id prend en charge par défaut quatre clés RK_OEM_OTP_KEY0 - 3 . Pour RV1126 / RV1109, key_id RK_OEM_OTP_KEY_FW est pris en charge. RK_OEM_OTP_KEY_FW est la clé utilisée par BootROM pour décrypter le chargeur.rk_oem_otp_key_cipher_virt prend en charge le chiffrement et le décryptage des données de service à l'aide de cette clé.

<!-- Source EN PDF p.38, block 430 -->

2\. Pour RK_OEM_OTP_KEY_FW, key_len supporte 16 octets. Pour les autres touches, key_len supporte 16, 24 et 32 octets.

<!-- Source EN PDF p.39, block 431 -->

##### 3.2.6.18 rk_oem_otp_key_is_written {#32618-rk_oem_otp_key_is_written}

<!-- Source EN PDF p.39, block 432 -->

```text
RK_RES rk_oem_otp_key_is_written(enum RK_OEM_OTP_KEYID key_id, uint8_t *is_written);
```

<!-- Source EN PDF p.39, block 433 -->

fonction

<!-- Source EN PDF p.39, block 434 -->

Vérifiez si la clé a été écrite dans la zone OTP OEM spécifiée. Pour plus de détails sur les fonctionnalités OEM OTP, voir `Rockchip_Developer_Guide_OTP_CN`.

<!-- Source EN PDF p.39, block 435 -->

paramètres

<!-- Source EN PDF p.39, block 436 -->

- [in] key_id - l'index de la région clé à écrire

<!-- Source EN PDF p.39, block 437 -->

- [out] is_written - vérifier si la clé secrète a été écrite. 1 indique que la clé secrète a été écrite. 0 indique que la clé secrète n'a pas été écrite.

<!-- Source EN PDF p.39, block 438 -->

valeur de retour

<!-- Source EN PDF p.39, block 439 -->

Les valeurs is_written sont significatives seulement lorsque la valeur de retour est #define RK_CRYPTO_SUCCESS 0x00000000.

<!-- Source EN PDF p.39, block 441 -->

Sur RK3588, le pilote vérifie également si key_id est verrouillé. Un key_id verrouillé retourne `#define RK_CRYPTO_ERR_ACCESS_DENIED 0xF0000005`.

<!-- Source EN PDF p.39, block 444 -->

Attention

<!-- Source EN PDF p.39, block 445 -->

1\. key_id prend en charge par défaut quatre touches RK_OEM_OTP_KEY0 - 3 . Pour RV1126/RV1109, la clé dont key_id est RK_OEM_OTP_KEY_FW est prise en charge.

<!-- Source EN PDF p.39, block 446 -->

##### 3.2.6.19 rk_set_oem_hr_otp_read_lock {#32619-rk_set_oem_hr_otp_read_lock}

<!-- Source EN PDF p.39, block 447 -->

```text
RK_RES rk_set_oem_hr_otp_read_lock(enum RK_OEM_OTP_KEYID key_id);
```

<!-- Source EN PDF p.39, block 448 -->

fonction

<!-- Source EN PDF p.39, block 449 -->

Définir le drapeau de verrouillage de lecture pour la zone OEM OTP spécifiée. Après que le drapeau de verrouillage de lecture est défini avec succès, la zone OTP est interdite d'écrire des données, et les données existantes dans la zone OTP sont illisibles par le logiciel CPU. Vous pouvez utiliser la clé via l'interface rk_oem_otp_key_cipher_virt. Pour plus de détails sur les fonctionnalités OEM OTP, voir `Rockchip_Developer_Guide_OTP_CN`.

<!-- Source EN PDF p.39, block 450 -->

paramètres

<!-- Source EN PDF p.39, block 451 -->

- [in] key_id - Le key_id à définir prend en charge RK_OEM_OTP_KEY0 - 3

<!-- Source EN PDF p.39, block 452 -->

##### 3.2.6.20 rk_oem_otp_key_cipher {#32620-rk_oem_otp_key_cipher}

<!-- Source EN PDF p.39, block 453 -->

```text
RK_RES rk_oem_otp_key_cipher(enum RK_OEM_OTP_KEYID key_id, rk_cipher_config *config,
                             int32_t in_fd, int32_t out_fd, uint32_t len);
```

<!-- Source EN PDF p.39, block 454 -->

fonction

<!-- Source EN PDF p.39, block 455 -->

Sélectionnez la clé dans la zone OEM OTP et effectuez un calcul de chiffrement unique en mode dma_fd.

<!-- Source EN PDF p.40, block 456 -->

paramètres

<!-- Source EN PDF p.40, block 457 -->

- [in] key_id - l'index de la clé d'otp à utiliser

<!-- Source EN PDF p.40, block 458 -->

- [in] config - algorithme, modèle, clé, iv, etc.

<!-- Source EN PDF p.40, block 459 -->

- [in] in_fd - dma_fd d'entrée qui peut être la même que la sortie

<!-- Source EN PDF p.40, block 460 -->

- [out] out_fd - dma_fd de sortie

<!-- Source EN PDF p.40, block 461 -->

- [in] len - longueur des données d'entrée (Unité : octet)

<!-- Source EN PDF p.40, block 462 -->

Attention

<!-- Source EN PDF p.40, block 463 -->

1\. Key_id prend en charge RK_OEM_OTP_KEY0 - 3 par défaut. Pour RV1126 / RV1109, RK_OEM_OTP_KEY_FW est pris en charge.

<!-- Source EN PDF p.40, block 464 -->

2\. Supporter les algorithmes AES/SM4 type et le mode BCE/CBC/CTS/CTR/CFB/OFB.

<!-- Source EN PDF p.40, block 465 -->

3\. La longueur de la clé peut être 16, 24 ou 32 octets. Sur la plate-forme RV1109/RV1126, la longueur de la clé peut être 16 ou 32 octets. Lorsque la key_id est RK_OEM_OTP_KEY_FW , la longueur de la clé peut être 16 octets.

<!-- Source EN PDF p.40, block 466 -->

4\. in_fd et out_fd peuvent être les mêmes.

<!-- Source EN PDF p.40, block 467 -->

##### 3.2.6.21 rk_oem_otp_key_cipher_virt {#32621-rk_oem_otp_key_cipher_virt}

<!-- Source EN PDF p.40, block 468 -->

```text
RK_RES rk_oem_otp_key_cipher_virt(enum RK_OEM_OTP_KEYID key_id, rk_cipher_config *config,
                                  uint8_t *src, uint8_t *dst, uint32_t len);
```

<!-- Source EN PDF p.40, block 469 -->

fonction

<!-- Source EN PDF p.40, block 470 -->

Sélectionnez la clé dans la zone OEM OTP et effectuez un calcul de chiffrement unique en mode adresse virtuelle.

<!-- Source EN PDF p.40, block 471 -->

paramètres

<!-- Source EN PDF p.40, block 472 -->

- [in] key_id - l'index de la clé d'otp à utiliser

<!-- Source EN PDF p.40, block 473 -->

- [in] config - algorithme, modèle, clé, iv, etc.

<!-- Source EN PDF p.40, block 474 -->

- [in] src - tampon de données d'entrée

<!-- Source EN PDF p.40, block 475 -->

- [out] dst - tampon de données de sortie

<!-- Source EN PDF p.40, block 476 -->

- [in] len - longueur des données d'entrée (Unité : octet)

<!-- Source EN PDF p.40, block 477 -->

Attention

<!-- Source EN PDF p.40, block 478 -->

1\. Key_id prend en charge RK_OEM_OTP_KEY0 - 3 par défaut. Pour RV1126 / RV1109, RK_OEM_OTP_KEY_FW est pris en charge.

<!-- Source EN PDF p.40, block 479 -->

2\. Supporter les algorithmes AES/SM4 type et le mode BCE/CBC/CTS/CTR/CFB/OFB.

<!-- Source EN PDF p.40, block 480 -->

3\. La longueur de la clé peut être 16, 24 ou 32 octets. Sur la plate-forme RV1109/RV1126, la longueur de la clé peut être 16 ou 32 octets. Lorsque la key_id est RK_OEM_OTP_KEY_FW , la longueur de la clé peut être 16 octets.

<!-- Source EN PDF p.40, block 481 -->

4\. in_fd et out_fd peuvent être les mêmes.

<!-- Source EN PDF p.40, block 482 -->

5\. La longueur maximale par défaut des tampons d'entrée et de sortie est 1MB. Pour RV1126/RV1109, len est 500KB.

<!-- Source EN PDF p.41, block 483 -->

##### 3.2.6.22 rk_ae_init {#32622-rk_ae_init}

<!-- Source EN PDF p.41, block 484 -->

fonction


> La source ne fournit pas ici de prototype rk_ae_init ; aucune déclaration n'a été inventée.



<!-- Source EN PDF p.41, block 485 -->

L'initialisation des algorithmes AEAD. AES/SM4 est prise en charge. Actuellement, seul GCM est pris en charge.

<!-- Source EN PDF p.41, block 486 -->

paramètres

<!-- Source EN PDF p.41, block 487 -->

- [in] config - algorithme, mode, clé, iv, longueur aad, longueur tag, etc. Voir rk_ae_config .

<!-- Source EN PDF p.41, block 488 -->

- Poignée [out] - poignée de AEAD

<!-- Source EN PDF p.41, block 489 -->

Attention

<!-- Source EN PDF p.41, block 490 -->

Après init réussit, vous devez appeler rk_ae_final() pour détruire les ressources, que l'exécution ultérieure réussisse ou non.

<!-- Source EN PDF p.41, block 491 -->

##### 3.2.6.23 rk_ae_set_aad {#32623-rk_ae_set_aad}

<!-- Source EN PDF p.41, block 492 -->

```text
RK_RES rk_ae_set_aad(rk_handle handle, int aad_fd);
```

<!-- Source EN PDF p.41, block 493 -->

fonction

<!-- Source EN PDF p.41, block 494 -->

Réception de dma_fd de données et définit les paramètres aad.

<!-- Source EN PDF p.41, block 495 -->

paramètres

<!-- Source EN PDF p.41, block 496 -->

- [in] handle - handle du chiffre

<!-- Source EN PDF p.41, block 497 -->

- [in] aad_fd - dma_fd de données aad

<!-- Source EN PDF p.41, block 498 -->

Attention

<!-- Source EN PDF p.41, block 499 -->

1\. poignée doit être initialisée avec rk_ae_init().

<!-- Source EN PDF p.41, block 500 -->

2\. Actuellement, rk_ae_set_aad ne peut être appelé qu'une seule fois après rk_ae_init. Plusieurs mises à jour de données AAD ne sont pas prises en charge. Plusieurs mises à jour font que le contenu d'AAD est écrasé.

<!-- Source EN PDF p.41, block 501 -->

##### 3.2.6.24 rk_ae_set_aad_virt {#32624-rk_ae_set_aad_virt}

<!-- Source EN PDF p.41, block 502 -->

```text
RK_RES rk_ae_set_aad_virt(rk_handle handle, uint8_t *aad_virt);
```

<!-- Source EN PDF p.41, block 503 -->

fonction

<!-- Source EN PDF p.41, block 504 -->

Réception d'une adresse virtuelle pour définir les données AAD.

<!-- Source EN PDF p.41, block 505 -->

paramètres

<!-- Source EN PDF p.41, block 506 -->

- [in] handle - handle du chiffre

<!-- Source EN PDF p.41, block 507 -->

- [in] in - tampon de données publicitaires

<!-- Source EN PDF p.41, block 508 -->

Attention

<!-- Source EN PDF p.41, block 509 -->

1\. poignée doit être initialisée avec rk_ae_init().

<!-- Source EN PDF p.42, block 510 -->

2\. Actuellement, rk_ae_set_aad_virt ne peut être appelé qu'une seule fois après rk_ae_init. Plusieurs mises à jour de données AAD ne sont pas prises en charge. Plusieurs mises à jour font que le contenu d'AAD est écrasé.

<!-- Source EN PDF p.42, block 511 -->

##### 3.2.6.25 rk_ae_crypt {#32625-rk_ae_crypt}

<!-- Source EN PDF p.42, block 512 -->

```text
RK_RES rk_ae_crypt(rk_handle handle, int in_fd, int out_fd, uint32_t len, uint8_t *tag);
```

<!-- Source EN PDF p.42, block 513 -->

fonction

<!-- Source EN PDF p.42, block 514 -->

L'algorithme AEAD est utilisé pour effectuer le chiffrement et le déchiffrement et le calcul/vérification des balises pour la réception de données dma_fd.

<!-- Source EN PDF p.42, block 515 -->

paramètres

<!-- Source EN PDF p.42, block 516 -->

- [in] handle - poignée d'ae

<!-- Source EN PDF p.42, block 517 -->

- [in] in_fd - dma_fd de données d'entrée

<!-- Source EN PDF p.42, block 518 -->

- [out] out_fd - dma_fd de données de sortie

<!-- Source EN PDF p.42, block 519 -->

- [in] len - longueur des données d'entrée (Unité : octet)

<!-- Source EN PDF p.42, block 520 -->

- Balise [in/out] - entrée pour le cryptage, sortie pour le déchiffrement


> Conflit de source : la source chinoise spécifie la sortie de balise pour le cryptage et l'entrée pour le déchiffrement ; la source anglaise dit l'inverse ci-dessus. Le conflit est préservé explicitement et non corrigé en silence. Vérifiez l’implémentation du SDK correspondante.



<!-- Source EN PDF p.42, block 521 -->

Attention

<!-- Source EN PDF p.42, block 522 -->

1\. poignée doit être initialisée avec rk_ae_init().

<!-- Source EN PDF p.42, block 523 -->

2\. in_fd et out_fd peuvent être les mêmes dma_fd.

<!-- Source EN PDF p.42, block 524 -->

3\. Plusieurs segments d'appel ne sont pas pris en charge.

<!-- Source EN PDF p.42, block 525 -->

##### 3.2.6.26 rk_ae_crypt_virt {#32626-rk_ae_crypt_virt}

<!-- Source EN PDF p.42, block 526 -->

```text
RK_RES rk_ae_crypt_virt(rk_handle handle, const uint8_t *in, uint8_t *out, uint32_t len,
uint8_t *tag);
```

<!-- Source EN PDF p.42, block 527 -->

fonction

<!-- Source EN PDF p.42, block 528 -->

L'algorithme AEAD est utilisé pour crypter et déchiffrer les données d'adresse virtuelle.

<!-- Source EN PDF p.42, block 529 -->

paramètres

<!-- Source EN PDF p.42, block 530 -->

- [in] handle - poignée d'ae

<!-- Source EN PDF p.42, block 531 -->

- [in] in - tampon d'entrée

<!-- Source EN PDF p.42, block 532 -->

- [out] out - tampon de sortie

<!-- Source EN PDF p.42, block 533 -->

- [in] len - longueur des données d'entrée (Unité : octet)

<!-- Source EN PDF p.42, block 534 -->

- Balise [in/out] - entrée pour le cryptage, sortie pour le déchiffrement


> Conflit de source : la source chinoise spécifie la sortie de balise pour le cryptage et l'entrée pour le déchiffrement ; la source anglaise dit l'inverse ci-dessus. Le conflit est préservé explicitement et non corrigé en silence. Vérifiez l’implémentation du SDK correspondante.



<!-- Source EN PDF p.42, block 535 -->

Attention

<!-- Source EN PDF p.42, block 536 -->

1\. poignée doit être initialisée avec rk_ae_init().

<!-- Source EN PDF p.42, block 537 -->

2\. l'entrée et la sortie peuvent être le même tampon.

<!-- Source EN PDF p.43, block 538 -->

3\. Plusieurs segments d'appel ne sont pas pris en charge.

<!-- Source EN PDF p.43, block 539 -->

##### 3.2.6.27 rk_ae_final {#32627-rk_ae_final}

<!-- Source EN PDF p.43, block 540 -->

```text
RK_RES rk_ae_final(rk_handle handle);
```

<!-- Source EN PDF p.43, block 541 -->

fonction

<!-- Source EN PDF p.43, block 542 -->

Terminez le processus de calcul et relâchez la poignée.

<!-- Source EN PDF p.43, block 543 -->

paramètres

<!-- Source EN PDF p.43, block 544 -->

- [dans] la poignée - la poignée d'AE qui doit être initialisée avec rk_ae_init().

<!-- Source EN PDF p.43, block 545 -->

##### 3.2.6.28 rk_rsa_pub_encrypt {#32628-rk_rsa_pub_encrypt}

<!-- Source EN PDF p.43, block 546 -->

```text
RK_RES rk_rsa_pub_encrypt(const rk_rsa_pub_key_pack *pub, enum RK_RSA_CRYPT_PADDING padding,
const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.43, block 547 -->

fonction

<!-- Source EN PDF p.43, block 548 -->

La clé publique est utilisée pour chiffrer les données et le remplissage du chiffrement est pris en charge.

<!-- Source EN PDF p.43, block 549 -->

paramètres

<!-- Source EN PDF p.43, block 550 -->

- [in] pub - rsa information à la clé publique. Voir rk_rsa_pub_key_pack .

<!-- Source EN PDF p.43, block 551 -->

- [in] rembourrage - type de rembourrage encrypté. Voir RK_RSA_CRYPT_PADDING .

<!-- Source EN PDF p.43, block 552 -->

- [in] in - données d'entrée

<!-- Source EN PDF p.43, block 553 -->

- [in] in_len - longueur des données d'entrée (Unit: octet). Si les données d'entrée sont trop longues, le code d'erreur RK_CRYPTO_ERR_PADDING_OVERFLOW est retourné.

<!-- Source EN PDF p.43, block 554 -->

- [out] out - texte chiffré par la clé publique

<!-- Source EN PDF p.43, block 555 -->

- [out] out_len - longueur du chiffre

<!-- Source EN PDF p.43, block 556 -->

Attention

<!-- Source EN PDF p.43, block 557 -->

1\. La clé publique doit être définie correctement pour spécifier si la clé est en texte brut ou en texte chiffré par OTP KEY. Cette étape affectera l’analyse des clés.

<!-- Source EN PDF p.43, block 558 -->

2\. Le chiffrement et le décryptage sur place ne sont pas recommandés.

<!-- Source EN PDF p.43, block 559 -->

##### 3.2.6.29 rk_rsa_priv_decrypt {#32629-rk_rsa_priv_decrypt}

<!-- Source EN PDF p.43, block 560 -->

```text
RK_RES rk_rsa_priv_decrypt(const rk_rsa_priv_key_pack *priv, enum RK_RSA_CRYPT_PADDING
padding, const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.43, block 561 -->

fonction

<!-- Source EN PDF p.43, block 562 -->

La clé privée est utilisée pour déchiffrer les données et l'analyse du remplissage est prise en charge.

<!-- Source EN PDF p.44, block 563 -->

paramètres

<!-- Source EN PDF p.44, block 564 -->

- [in] priv - rsa renseignements clés privés. Voir rk_rsa_priv_key_pack

<!-- Source EN PDF p.44, block 565 -->

- [en] rembourrage - le type de rembourrage doit être le même que le rembourrage de chiffrement. Voir RK_RSA_CRYPT_PADDING

<!-- Source EN PDF p.44, block 566 -->

- [in] in - données d'entrée

<!-- Source EN PDF p.44, block 567 -->

- [in] in_len - longueur des données d'entrée (unité: octet)

<!-- Source EN PDF p.44, block 568 -->

- [out] out - texte brut déchiffré par clé privée

<!-- Source EN PDF p.44, block 569 -->

- [out] out_len - longueur du texte clair

<!-- Source EN PDF p.44, block 570 -->

Attention

<!-- Source EN PDF p.44, block 571 -->

1\. La clé privée doit être définie correctement pour spécifier si la clé est en texte brut ou en texte chiffré par OTP KEY. Cette étape affectera l’analyse des clés.

<!-- Source EN PDF p.44, block 572 -->

2\. Le chiffrement et le décryptage sur place ne sont pas recommandés.

<!-- Source EN PDF p.44, block 573 -->

##### 3.2.6.30 rk_rsa_priv_encrypt {#32630-rk_rsa_priv_encrypt}

<!-- Source EN PDF p.44, block 574 -->

```text
RK_RES rk_rsa_priv_encrypt(const rk_rsa_priv_key_pack *priv, enum RK_RSA_CRYPT_PADDING
padding, const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.44, block 575 -->

fonction

<!-- Source EN PDF p.44, block 576 -->

La clé privée est utilisée pour chiffrer les données et le remplissage du chiffrement est pris en charge.

<!-- Source EN PDF p.44, block 577 -->

paramètres

<!-- Source EN PDF p.44, block 578 -->

- [in] priv - rsa renseignements clés privés. Voir rk_rsa_priv_key_pack

<!-- Source EN PDF p.44, block 579 -->

- [en] rembourrage - chiffrer le type de rembourrage. Voir RK_RSA_CRYPT_PADDING

<!-- Source EN PDF p.44, block 580 -->

- [in] in - données d'entrée

<!-- Source EN PDF p.44, block 581 -->

- [in] in_len - longueur des données d'entrée (Unit: octet). Si les données d'entrée sont trop longues, le code d'erreur RK_CRYPTO_ERR_PADDING_OVERFLOW est retourné.

<!-- Source EN PDF p.44, block 582 -->

- [out] out - texte chiffré par la clé privée

<!-- Source EN PDF p.44, block 583 -->

- [out] out_len - longueur du chiffre

<!-- Source EN PDF p.44, block 584 -->

Attention

<!-- Source EN PDF p.44, block 585 -->

1\. La clé privée doit être définie correctement pour spécifier si la clé est en texte brut ou en texte chiffré par OTP KEY. Cette étape affectera l’analyse des clés.

<!-- Source EN PDF p.44, block 586 -->

2\. Le chiffrement et le décryptage sur place ne sont pas recommandés.

<!-- Source EN PDF p.44, block 587 -->

##### 3.2.6.31 rk_rsa_pub_decrypt {#32631-rk_rsa_pub_decrypt}

<!-- Source EN PDF p.44, block 588 -->

```text
RK_RES rk_rsa_pub_decrypt(const rk_rsa_pub_key_pack *pub, enum RK_RSA_CRYPT_PADDING padding,
const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.45, block 589 -->

fonction

<!-- Source EN PDF p.45, block 590 -->

La clé publique est utilisée pour déchiffrer les données et l'analyse du remplissage est prise en charge.

<!-- Source EN PDF p.45, block 591 -->

paramètres

<!-- Source EN PDF p.45, block 592 -->

- [in] pub - rsa information à la clé publique. Voir rk_rsa_pub_key_pack .

<!-- Source EN PDF p.45, block 593 -->

- [in] rembourrage - le type de rembourrage doit être le même que le rembourrage de chiffrement. voir RK_RSA_CRYPT_PADDING

<!-- Source EN PDF p.45, block 594 -->

- [in] in - données d'entrée

<!-- Source EN PDF p.45, block 595 -->

- [in] in_len - longueur des données d'entrée (unité: octet)

<!-- Source EN PDF p.45, block 596 -->

- [out] out - texte brut déchiffré par clé publique

<!-- Source EN PDF p.45, block 597 -->

- [out] out_len - longueur du texte clair

<!-- Source EN PDF p.45, block 598 -->

Attention

<!-- Source EN PDF p.45, block 599 -->

1\. La clé publique doit être définie correctement pour spécifier si la clé est en texte brut ou en texte chiffré par OTP KEY. Cette étape affectera l’analyse des clés.

<!-- Source EN PDF p.45, block 600 -->

2\. Le chiffrement et le décryptage sur place ne sont pas recommandés.

<!-- Source EN PDF p.45, block 601 -->

##### 3.2.6.32 rk_rsa_sign {#32632-rk_rsa_sign}

<!-- Source EN PDF p.45, block 602 -->

```text
RK_RES rk_rsa_sign(const rk_rsa_priv_key_pack *priv, enum RK_RSA_SIGN_PADDING padding, const
uint8_t *in, uint32_t in_len, const uint8_t *hash, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.45, block 603 -->

fonction

<!-- Source EN PDF p.45, block 604 -->

Utilisez la paire de clés privées pour calculer le hachage des données d'entrée ou utilisez la valeur de hachage externe pour la signature.

<!-- Source EN PDF p.45, block 605 -->

paramètres

<!-- Source EN PDF p.45, block 606 -->

- [in] priv - rsa renseignements clés privés. Voir rk_rsa_priv_key_pack

<!-- Source EN PDF p.45, block 607 -->

- [en] rembourrage - type de rembourrage signature. Voir RK_RSA_SIGN_PADDING

<!-- Source EN PDF p.45, block 608 -->

- [in] in - les données d'entrée calculeront d'abord le hachage et seront signées par une clé privée (facultatif)

<!-- Source EN PDF p.45, block 609 -->

- [in] in_len - longueur des données d'entrée (unité: octet)

<!-- Source EN PDF p.45, block 610 -->

- [in] hash - valeur de hachage (facultatif), la longueur de hachage est déterminée en fonction de l'algorithme de remplissage et la valeur de hachage peut être signée directement à l'aide de la clé privée

<!-- Source EN PDF p.45, block 611 -->

- [out] out - données de signature signées à l'aide de la clé privée

<!-- Source EN PDF p.45, block 612 -->

- [out] out_len - longueur des données de signature

<!-- Source EN PDF p.45, block 613 -->

Attention

<!-- Source EN PDF p.45, block 614 -->

1\. La clé privée doit être définie correctement pour spécifier si la clé est en texte brut ou en texte chiffré par OTP KEY. Cette étape affectera l’analyse des clés.

<!-- Source EN PDF p.45, block 615 -->

2\. Dans != NULL && hash == NULL, l'interface calcule la valeur de hachage des données d'entrée (l'algorithme de hachage est déterminé par le format de remplissage), puis exécute la signature de remplissage sur la valeur de hachage.

<!-- Source EN PDF p.46, block 616 -->

3\. L'interface remplit directement la valeur de hachage entrante si hash != NULL.

<!-- Source EN PDF p.46, block 617 -->

##### 3.2.6.33 rk_rsa_verify {#32633-rk_rsa_verify}

<!-- Source EN PDF p.46, block 618 -->

```text
RK_RES rk_rsa_verify(const rk_rsa_pub_key_pack *pub, enum RK_RSA_SIGN_PADDING padding, const
uint8_t *in, uint32_t in_len, const uint8_t *hash, uint8_t *sign, uint32_t sign_len);
```

<!-- Source EN PDF p.46, block 619 -->

fonction

<!-- Source EN PDF p.46, block 620 -->

Vérifiez la signature à l'aide de la clé publique.

<!-- Source EN PDF p.46, block 621 -->

paramètres

<!-- Source EN PDF p.46, block 622 -->

- [in] pub - rsa information à la clé publique. Voir rk_rsa_pub_key_pack .

<!-- Source EN PDF p.46, block 623 -->

- [dans] rembourrage - le type de rembourrage doit être le même que le rembourrage de signature. Voir RK_RSA_SIGN_PADDING

<!-- Source EN PDF p.46, block 624 -->

- [in] in - les données d'entrée calculeront d'abord le hachage et seront signées par une clé privée (facultatif)

<!-- Source EN PDF p.46, block 625 -->

- [in] in_len - longueur des données d'entrée (unité: octet)

<!-- Source EN PDF p.46, block 626 -->

- [in] hash - valeur de hachage (facultatif)

<!-- Source EN PDF p.46, block 627 -->

- [in] signe - données de signature

<!-- Source EN PDF p.46, block 628 -->

- [in] sign_len - longueur des données de signature (unité: octet)

<!-- Source EN PDF p.46, block 629 -->

Attention

<!-- Source EN PDF p.46, block 630 -->

1\. La clé publique doit être définie correctement pour spécifier si la clé est en texte brut ou en texte chiffré par OTP KEY. Cette étape affectera l’analyse des clés.

<!-- Source EN PDF p.46, block 631 -->

2\. Lorsque in != NULL && hash == NULL, l'interface calcule la valeur de hachage de in (l'algorithme de hachage est déterminé par le format de remplissage), puis exécute le remplissage pour vérifier la valeur de hachage.

<!-- Source EN PDF p.46, block 632 -->

3\. L'interface remplit directement la valeur de hachage entrante si hash != NULL.

<!-- Source EN PDF p.46, block 633 -->

##### 3.2.6.34 rk_ec_verify {#32634-rk_ec_verify}

<!-- Source EN PDF p.46, block 634 -->

```text
RK_RES rk_ec_verify(const rk_ec_pub_key_pack *pub, int hash_algo,
            const uint8_t *in, uint32_t in_len, const uint8_t *hash,
            uint8_t *sign, uint32_t sign_len);
```

<!-- Source EN PDF p.46, block 635 -->

fonction

<!-- Source EN PDF p.46, block 636 -->

Vérifiez la signature ecc/sm2 à l'aide de la clé publique.

<!-- Source EN PDF p.46, block 637 -->

paramètres

<!-- Source EN PDF p.46, block 638 -->

- [in] pub - la clé publique de ecc/sm2. Voir rk_ec_pub_key_pack

<!-- Source EN PDF p.46, block 639 -->

- [in] hash_algo - Le format de l'algorithme de hachage de la signature doit être conforme au format de signature

<!-- Source EN PDF p.46, block 640 -->

- [in] in - les données d'entrée calculeront d'abord le hachage et seront signées par une clé privée (facultatif)

<!-- Source EN PDF p.46, block 641 -->

- [in] in_len - longueur des données d'entrée (unité: octet)

<!-- Source EN PDF p.46, block 642 -->

- [in] hash - valeur de hachage (facultatif)

<!-- Source EN PDF p.47, block 643 -->

- [in] signe - données de signature

<!-- Source EN PDF p.47, block 644 -->

- [in] sign_len - longueur des données de signature (unité: octet)

<!-- Source EN PDF p.47, block 645 -->

Attention

<!-- Source EN PDF p.47, block 646 -->

1\. La clé publique doit être définie correctement pour spécifier si la clé est en texte brut ou en texte chiffré par OTP KEY. Cette étape affectera l’analyse des clés.

<!-- Source EN PDF p.47, block 647 -->

2\. Quand dans != NULL && hash == NULL, l'interface calcule la valeur de hachage de in (l'algorithme de hachage est déterminé par le hash_algo) et exécute ensuite le rembourrage vérifier la valeur de hachage.

<!-- Source EN PDF p.47, block 648 -->

3\. L'interface remplit directement la valeur de hachage entrante si hash != NULL.

<!-- Source EN PDF p.47, block 649 -->

#### 3.2.7 journal de débogage {#327-debug-log}

<!-- Source EN PDF p.47, block 650 -->

Les journaux de librkcrypto sont actuellement divisés dans les niveaux suivants.

<!-- Source EN PDF p.47, block 651 -->

```text
enum RKCRYPTO_TRACE_LEVEL {
    TRACE_TOP = 0,
    TRACE_ERROR = 1,
    TRACE_INFO = 2,
    TRACE_DEBUG = 3,
    TRACE_VERBOSE = 4,
    TRACE_BUTT,
};
```

<!-- Source EN PDF p.47, block 652 -->

Le niveau de log par défaut est TRACE_INFO. Vous pouvez modifier le niveau de log en définissant la variable d'environnement (qui doit être définie avant que la bibliothèque librkcrypto ne soit chargée). Il peut également être défini par l'interface rkcrypto_set_trace_level avant rk_crypto_init.

<!-- Source EN PDF p.47, block 653 -->

Android :

<!-- Source EN PDF p.47, block 654 -->

```text
setprop vendor.rkcrypto.trace.level 1/2/3/4
```

<!-- Source EN PDF p.47, block 655 -->

Linux :

<!-- Source EN PDF p.47, block 656 -->

```text
export rkcrypto_trace_level=1/2/3/4
```

<!-- Source EN PDF p.47, block 657 -->

## 4. Performances de cryptographie matérielle {#4-hardware-crypto-performance}

<!-- Source EN PDF p.47, block 658 -->

Voici une liste des performances typiques de puce sous uboot comme référence, les performances spécifiques du code source librkcrypto dans le répertoire "perf_reports". Les performances du répertoire "perf_reports" sont mesurées par la couche d'application appelant le pilote crypto du noyau à la fréquence fixe CPU/DDR la plus élevée. En raison de l'appel système, les performances sont légèrement inférieures à celles du test uboot.

<!-- Source EN PDF p.48, block 659 -->

### 4.1 Facteurs affectant les performances {#41-factors-that-affect-performance}

<!-- Source EN PDF p.48, block 660 -->

1\. Le fait que l'adresse physique correspondant aux données utilisateur soit consécutive et que l'adresse de départ soit alignée sur 64 octets affecte l'efficacité du calcul. Étant donné que CRYPTO IP n'a pas de MMU intégrée, il ne peut traiter les données qu'en mémoire continue et l'adresse de départ doit être alignée. Dans le cas de l'utilisation d'une adresse virtuelle virt, si les données ne répondent pas à l'alignement et à la continuité de l'adresse, une demande de calcul d'application peut être divisée en plusieurs calculs matériels dans le pilote, et les données utilisateur seront copiées dans la mémoire physique continue de 32 Ko à l'intérieur du pilote pour le calcul, et les performances seront affectées.

<!-- Source EN PDF p.48, block 661 -->

2\. Taille de bloc d’un seul calcul. Plus la taille du bloc est grande, plus les performances réelles sont proches des performances théoriques. En plus du temps consommé par le calcul matériel réel, le pilote CRYPTO a également des surcharges supplémentaires telles que les appels du noyau, les files d'attente de tâches, les vidages de cache, etc., et le temps de surcharge supplémentaire est relativement constant. Dans le cas de petites partitions, la proportion temporelle de la surcharge supplémentaire augmente, ce qui entraîne une forte baisse des performances réelles.

<!-- Source EN PDF p.48, block 662 -->

Compte tenu de l'impact de la taille des blocs sur les performances de calcul, le test librkcrypto de RK3588 est pris en exemple. Les résultats des essais sont les suivants:

<!-- Source EN PDF p.48, block 663 -->

![Chiffre technique source — PDF 48](/docs/rockchip-crypto-hwrng/assets/en-p48-figure1.webp)

| Bloc (octet) | (kB/s) | dma_fd (kB/s) |
|---|---|---|
| 16 | 444 | 654 |
| 64 | 1627 | 2563 |
| 256 | 6606 | 6553 |
| 512 | 14747 | 11737 |
| 1024 | 33792 | 26624 |
| 8192 | 134144 | 181248 |
| 16384 | 204800 | 235520 |
| 65536 | 329728 | 439296 |
| 262144 | 390144 | 536576 |
| 524288 | 399360 | 580608 |
| 1048576 | 384000 | 607232 |

<!-- Source EN PDF p.48, block 664 -->

Comme le montre la figure ci-dessus, la taille de bloc de 1 Mo est préférée et la mémoire continue de dma fd est utilisée pour le calcul, ce qui permet d'obtenir de meilleures performances. Pour de petites quantités de données telles que 64 Ko ou moins, le CRYPTO matériel n'est pas recommandé et les algorithmes logiciels sont préférés (certaines puces prennent en charge les jeux d'instructions NEON/CE, qui accélèrent le cryptage et le déchiffrement).

<!-- Source EN PDF p.49, block 665 -->

### 4.2 performances de chiffrement matériel sous uboot {#42-hardware-crypto-performance-under-uboot}

<!-- Source EN PDF p.49, block 666 -->

#### 4.2.1 performances de la crypto v1 {#421-crypto-v1-performance}

<!-- Source EN PDF p.49, block 667 -->

Environnement d'essai (uboot RK3399):

<!-- Source EN PDF p.49, block 668 -->

taux d'horloge : CRYPTO_CORE = 200M, la fréquence la plus élevée varie légèrement d'une puce à l'autre.

<!-- Source EN PDF p.49, block 669 -->

Performances de chiffrement/hachage :

<!-- Source EN PDF p.49, block 670 -->

| ALGO | Réel (MB/s) | Théorique (MBps) |
|---|---|---|
| DES | - | <=94 |
| TDES | - | <=31 |
| AES-128 | - | <=290 |
| AES-192 | - | <=246 |
| AES-256 | - | <213 |
| MD5 | 125 | <196 |
| SHA1 | 125 | <158 |
| SHA256 | 125 | - |

<!-- Source EN PDF p.49, block 671 -->

Performances RSA :

<!-- Source EN PDF p.49, block 672 -->

| Longueur de la clé RSA (nbits) | pub enc/priv dec (ms) |
|---|---|
| 2048 | 8 / 632 |

<!-- Source EN PDF p.49, block 673 -->

#### 4.2.2 performances des crypto-monnaies v2/v3/v4 {#422-crypto-v2--v3-v4-performance}

<!-- Source EN PDF p.49, block 674 -->

Le cœur de calcul de ces versions de CRYPTO IP n'a pas beaucoup changé, et la différence de performances ne se reflète que dans la fréquence de travail de CRYPTO IP, la fréquence de CRYPTO V3/V4 peut atteindre 350 M et ses performances théoriques peuvent être simplement converties sur la base de V2.

<!-- Source EN PDF p.49, block 675 -->

Environnement d'essai (uboot RV1126 V2) :

<!-- Source EN PDF p.49, block 676 -->

Taux d'horloge: CRYPTO_CORE = 200M, CRYPTO_PKA = 300M, DDR = 786M

<!-- Source EN PDF p.49, block 677 -->

Hash/HMAC : un total de 128 millions de données sont testés et 4 millions de données sont calculées à chaque fois.

<!-- Source EN PDF p.49, block 678 -->

DES/3DES/AES/SM4 : Un total de 128M données sont testées, 4M données en texte clair et 4M aad sont calculées à chaque fois.

<!-- Source EN PDF p.50, block 679 -->

![Chiffre technique source — PDF 50](/docs/rockchip-crypto-hwrng/assets/en-p50-figure1.webp)

| Algorithme | Mode | Source réelle (MB/s) | Théorique (MBps) |
|---|---|---|---|
| HASH/HMAC | MD5 | 183 | 196 |
| HASH/HMAC | SHA1 | 148 | 158 |
| HASH/HMAC | SHA256/224 | 183 | 196 |
| HASH/HMAC | SHA512/384/512_224/512_256 | 288 | 316 |
| HASH/HMAC | SM3 | 183 | - |
| DES | ECB | 289 | 352 |
| DES | CBC/CFB/OFB | 79 | 88 |
| 3DES | ECB | 107 | 116 |
| 3DES | CBC/CFB/OFB | 27 | 29 |
| AES (128 \| 192 \| 256) | ECB/CTR/XTS | 447 \| 442 \| 436 | 1066 \| 914 \| 800 |
| AES (128 \| 192 \| 256) | CBC/CFB/OFB/CTS | 234 \| 204 \| 180 | 266 \| 228 \| 200 |
| AES (128 \| 192 \| 256) | CMAC/CBC_MAC | 245 \| 212 \| 186 | 266 \| 228 \| 200 |
| AES (128 \| 192 \| 256) | CCM (données + annonce) | 180 \| 162 \| 146 | - |
| AES (128 \| 192 \| 256) | GCM(données+aad) | 196 \| 184 \| 174 | - |
| SM4 | ECB/CTR/XTS | 320 | - |
| SM4 | CBC/CFB/OFB/CTS | 87 | - |
| SM4 | CMAC/CBC_MAC | 89 | - |
| SM4 | CCM (données + annonce) | 156 | - |
| SM4 | GCM(données+aad) | 114 | - |

<!-- Source EN PDF p.50, block 680 -->

Test RSA : générez des clés rsa, notamment n, e et d, et effectuez des tests de chiffrement à clé publique et de déchiffrement à clé privée.

<!-- Source EN PDF p.50, block 681 -->

Chiffrement par clé publique : texte chiffré = d ^e % n

<!-- Source EN PDF p.50, block 682 -->

Déchiffrement de la clé privée : texte en clair = d^d % n

<!-- Source EN PDF p.50, block 683 -->

![Chiffre technique source — PDF 50](/docs/rockchip-crypto-hwrng/assets/en-p50-figure2.webp)

| RSA | Fonctionnement | Temps source (ms) |
|---|---|---|
| RSA-1024 | ENC | < 1 |
| RSA-1024 | DEC | 12 |
| RSA-2048 | ENC | 1 |
| RSA-2048 | DEC | 93 |
| RSA-3072 | ENC | 1 |
| RSA-3072 | DEC | 304 |
| RSA-4096 | ENC | 2 |
| RSA-4096 | DEC | 710 |

<!-- Source EN PDF p.51, block 684 -->

## 5. FAQ {#5-faq}

<!-- Source EN PDF p.51, block 685 -->

### 5.1 Qu'est-ce qui est série et parallèle dans les performances théoriques de l'algorithme dans le document, et peut-il être sélectionné par l'utilisateur ? {#51-what-is-serial-and-parallel-in-the-theoretical-performance-of-the-algorithm-in-the-document-and-can-it-be-selected-by-the-user}

<!-- Source EN PDF p.51, block 686 -->

Réponse : Le chiffrement et le décryptage de l'OFB, CCM, GCM, CBC_MAC, CMAC, BYPASS et le chiffrement de la BFC, CBC et CTS sont réglés en mode série. Le chiffrement et le décryptage de la BCE, CTR, XTS et le décryptage de la BFC, CBC et CTS sont en mode parallèle.

<!-- Source EN PDF p.51, block 687 -->

Il existe quatre unités centrales de calcul dans le matériel CYPTO, qui effectuent automatiquement le cryptage et le déchiffrement en série ou en parallèle selon le mode algorithme. Les utilisateurs ne peuvent pas intervenir dans ce processus et n'ont pas besoin d'effectuer d'opérations supplémentaires. Tant que les utilisateurs choisissent le mode parallèle, celui-ci sera naturellement plus efficace. Du point de vue de la sécurité et de l'utilisation, le mode CTR est préféré, afin que le cryptage et le déchiffrement fonctionnent en mode parallèle.

<!-- Source EN PDF p.51, block 688 -->

### 5.2 Pourquoi la performance de "perf_reports" est-elle très différente de la valeur théorique ? {#52-why-is-the-performance-in-perf_reports-much-different-from-the-theoretical-value}

<!-- Source EN PDF p.51, block 689 -->

Réponse : La valeur théorique est déduite de la fréquence de fonctionnement du CRYPTO IP et du cycle de l'unité informatique matérielle, ignorant complètement les autres frais généraux du fonctionnement réel. En pratique, en plus de la surcharge temporelle du calcul CRYPTO IP lui-même, il y aura la surcharge temporelle supplémentaire suivante.

<!-- Source EN PDF p.51, block 690 -->

1\. Les appels système du noyau prennent du temps, et il faut du temps pour rester bloqué dans le noyau à partir de l'appel système et revenir du noyau après l'exécution.

<!-- Source EN PDF p.51, block 691 -->

2\. Le transfert de données nécessite du temps, s'il s'agit d'une mémoire physiquement non continue, le pilote doit également organiser et copier les données, ce qui est affecté par la fréquence du processeur.

<!-- Source EN PDF p.51, block 692 -->

3\. Étant donné que le matériel CRYPTO lui-même est déplacé et calculé à l'aide de DMA, plus le bloc de données est grand, plus les performances seront proches de la valeur théorique, mais limitées par le système lui-même, les données ne peuvent pas être infinies. La taille du bloc prise par la démo est de 1 Mo.

<!-- Source EN PDF p.51, block 693 -->

4\. Temps passé à actualiser le cache dans le pilote du noyau pour garantir la cohérence du cache.

<!-- Source EN PDF p.51, block 694 -->

5\. La surcharge d'appel du pilote du noyau, telle que la conversion des requêtes informatiques reçues de l'utilisateur du parallèle vers la série afin d'effectuer des calculs matériels (le parallélisme série ici est destiné aux requêtes informatiques, et l'algorithme parallèle et série n'est pas un concept), et la surcharge de planification des tâches.

<!-- Source EN PDF p.51, block 695 -->

### 5.3 Pourquoi les valeurs théoriques du parallèle et de la série sont-elles différentes d'un facteur 4, alors que les valeurs réelles ne sont pas si différentes ? {#53-why-are-the-theoretical-values-of-parallel-and-serial-different-by-a-factor-of-4-but-the-actual-values-are-not-so-different}

<!-- Source EN PDF p.51, block 696 -->

Réponse : Le coût en temps indiqué à la question 5.2 est fondamentalement le même pour l’algorithme série et l’algorithme parallèle. En supposant que le calcul de la trame consomme 10ms fixe et que le calcul matériel nécessite 90ms en mode série, le mode série peut jouer 90 % des performances. Il faut 20ms pour calculer en mode parallèle, et le mode parallèle ne peut effectuer que 66 % du temps.

<!-- Source EN PDF p.52, block 697 -->

En résumé, ce n'est que lorsque la surcharge supplémentaire du framework est infinitésimale et proche de 0 que les performances réelles du mode série et du mode parallèle atteindront 1:4 comme performances théoriques.

<!-- Source EN PDF p.52, block 698 -->

## 6. Références {#6-references}

<!-- Source EN PDF p.52, block 699 -->

## 7. Annexe {#7-appendix}

<!-- Source EN PDF p.52, block 700 -->

### 7.1 Mandat Professionnel {#71-professional-term}



> Les chapitres sources 6 et 7 et §7.1 contiennent uniquement des titres ; la page PDF finale n'a pas de corps de texte ultérieur. Cela enregistre explicitement les sections source vides.


{% endraw %}
