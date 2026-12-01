---
title: 'Partitions de puces de roche: Paramètre complet, GPT, CMDLINE et Flash-Address Guide'
description: 'Partitions de puces de roche: Paramètre complet, GPT, CMDLINE et Flash-Address Guide — V1.5.1'
excerpt: 'Partitions de puces de roche: Paramètre complet, GPT, CMDLINE et Flash-Address Guide'
translation_key: 146-rockchip-partition
slug: 146-rockchip-partition
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- GPT
- CMDLINE
- paramètre
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Partitions de puces de roche: Paramètre complet, GPT, CMDLINE et Flash-Address Guide

Les sources chinoises et anglaises sont V1.5.1. Toutes les prose techniques et les tables sont conservées. Référence de la plate-forme ArmSoM : vérifier le SoC exact, SDK/BSP, U-Boot, noyau, stockage et table de partition existante ; ceci n'est pas universellement applicable à chaque tableau. RK3326 est l'exemple source. Aucune commande clignotante/partition ou test matériel n'a été effectuée. Aucune source ne contient de chiffres techniques autonomes.

> Différences de source conservées : prévisualiser ATAG est 0x00200800 mais la section 2.6 indique 0x60000800 ; la section 2.7 dit MACHINE:3226 alors que la table prévisualisation/plateforme indique 3326. L'orthographe source updata.img est conservée plutôt que changée silencieusement en update.img. Le programmation ou le repartitionnement peut effacer les données; vérifier et sauvegarder d'abord.

Préface technique : Rockchip Android utilise des paramètres pour configurer la version firmware, les partitions de stockage et d'autres paramètres du système. Ce fichier critique ne doit être modifié qu'avec une compréhension de chaque réglage; la configuration invalide peut empêcher un fonctionnement correct. Le fichier ne doit pas dépasser 64KB.

[ArmSoM Docs](https://docs.armsom.org/) · [Outils de puces](https://github.com/rockchip-linux/rkdeveloptool)

## 1. Aperçu du fichier de paramètres {#1-parameter-file-preview}

Le fichier de paramètres définit principalement la table de partition. Il prend en charge les partitions GPT et CMDLINE. Son contenu varie selon le projet et la plateforme. Ce guide utilise des exemples RK3326. RK3326 Définition de paramètre GPT:

```text
FIRMWARE_VER:9.0
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00002000@0x0000a000(dtb),0x00002000@0x0000c000(dtbo),0x00000800@0x0000e000(vbmeta),0x00010000@0x0000e800(boot),0x00030000@0x0001e800(recovery),0x00028000@0x0004e800(backup),0x00002000@0x00076800(security),0x00070000@0x00078800(cache),0x002d0000@0x000e8800(system),0x00008000@0x003b8800(metadata),0x00070000@0x003c0800(vendor),0x00020000@0x00430800(oem),0x00000400@0x00450800(frp),-@0x00450c00(userdata:grow)
uuid:system=af01642c-9b84-11e8-9b2a-234eb5e198a0
```

RK3326 définition de paramètre CMDLINE:

```text
FIRMWARE_VER:9.0
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
CMDLINE:console=ttyFIQ0 androidboot.console=ttyFIQ0 initrd=0x62000000,0x00800000 mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00002000@0x0000a000(dtb),0x00002000@0x0000c000(dtbo),0x00000800@0x0000e000(vbmeta),0x00010000@0x0000e800(boot),0x00030000@0x0001e800(recovery),0x00028000@0x0004e800(backup),0x00002000@0x00076800(security),0x00070000@0x00078800(cache),0x002d0000@0x000e8800(system),0x00008000@0x003b8800(metadata),0x00070000@0x003c0800(vendor),0x00020000@0x00430800(oem),0x00000400@0x00450800(frp),-@0x00450c00(userdata)
```

Principales différences de fichiers de paramètres pour les partitions GPT par rapport aux partitions héritées : définir TYPE : GPT.

Ajouter grandir à la dernière partition, par exemple userdata:grow. Spécifiez le système ou rootfs UUID, par exemple uuid:system=af01642c-9b84-11e8-9b2a-234eb5e198a0. Le fichier de paramètres lui-même n'est pas écrit à NVM (EMMC, NAND, etc.); seules les définitions de partitions mtdparts et UUID sont utilisées. D'autres informations existent pour la compatibilité entre l'outil et la mise à niveau.

## 2. Contenu du fichier {#2-file-contents}

### 2.1 FIRMWARE_VER:9.0 {#21-firmware_ver90}

| Article | FIRMWARE_VER |
| --- | --- |
| Tapez | Décimal, format X.X |
| Valeur | 0 - 255 |
| Descriptif | Utilisé lors de l'emballage updata.img; l'outil de mise à niveau identifie la version du firmware à partir de cette valeur. |

### 2.2 MACHINE_MODEL:RK3326 {#22-machine_modelrk3326}

| Article | MACHINE_MODEL |
| --- | --- |
| Tapez | Chaîne |
| Longueur | 255 (maximum) |
| Descriptif | Modèle de machine, utilisé pour emballer updata.img. Peut différer par projet et est affiché par l'outil de mise à niveau. Lors des mises à jour de récupération, il peut vérifier si le firmware correspond à la machine. |

### 2.3 MACHINE_ID:007 {#23-machine_id007}

| Article | MACHINE_ID |
| --- | --- |
| Tapez | Chaîne |
| Longueur | 255 (maximum) |
| Descriptif | ID de développement de produit, une combinaison de lettres et de chiffres utilisés dans les emballages updata.img. Différents projets utilisent différents identifiants pour identifier le modèle. Les mises à jour de récupération peuvent l'utiliser pour vérifier la compatibilité du firmware. |

### 2.4 FABRICANT:rk3326 {#24-manufacturerrk3326}

| Article | MANUFACTURER |
| --- | --- |
| Tapez | Chaîne |
| Longueur | 255 (maximum) |
| Descriptif | Informations du fabricant pour l'emballage updata.img; modifiable et affiché par l'outil de mise à niveau. |

### 2.5 MAGIC:0x5041524B {#25-magic0x5041524b}

| Article | MAGIC |
| --- | --- |
| Tapez | Hexadécimal |
| Valeur | 0x5041524B (fixé) |
| Descriptif | Signature MAGIC; ne modifiez pas. Certains AP plus récents utilisent DTS et n'utilisent pas ce champ, mais le conservent inchangé pour la compatibilité. |

### 2.6 ATAG:0x60000800 {#26-atag0x60000800}

| Article | ATAG |
| --- | --- |
| Tapez | Hexadécimal |
| Valeur | Adresse de DDR 32 bits |
| Descriptif | Adresse de stockage DDR pour ATAG. Certains AP plus récents utilisent DTS et n'utilisent pas ce champ; ne le supprimez pas ou ne le modifiez pas, pour compatibilité. |

### 2.7 MACHINE:3226 {#27-machine3226}

| Article | MACHINE |
| --- | --- |
| Tapez | Chaîne |
| Longueur | 255 (maximum) |
| Descriptif | Utilisé pour l'identification du noyau; ne le modifiez pas car il doit correspondre au noyau. |

Valeurs pour plusieurs plateformes :

| Puce | MACHINE |
| --- | --- |
| RK29xx | 2929 |
| RK292X | 2928 |
| RK3066 | 3066 |
| RK3126C | 3126c |
| RK3326 | 3326 |
| RK3399 | 3399 |
| RK3308 | 3308 |

### 2.8 CHECK_MASK:0x80 {#28-check_mask0x80}

| Article | CHECK_MASK |
| --- | --- |
| Tapez | Hexadécimal |
| Valeur | 0x80 (fixé) |
| Descriptif | Réservé; ne modifiez pas. |

### 2.9 TYPE:GPT {#29-typegpt}

identificateur de table de partition GPT. L'outil clignotant crée une table GPT à partir des partitions de CMDLINE. Le fichier de paramètres n'est pas écrit dans le stockage NVM (NAND, EMMC, etc.).

### 2.10 LIGNE D'IMPÔT : {#210-cmdline}

console=ttyFIQ0 androidboot.console=ttyFIQ0 définit la console série. Dans initrd=0x62000,0x00800000, la première valeur est l'adresse de charge RAMDISK en DDR et la seconde sa taille; la source indique que la taille RAMDISK est actuellement illimitée. androidboot.xxx définitions sont utilisées au démarrage Android et peuvent être définies dans le noyau DTS sur certaines plateformes. Habituellement, conservez les valeurs par défaut du SDK publié sans modifier ces définitions.

```text
mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(trust),0x00002000@0x00006000(misc),0x00008000@0x00008000(resource),0x00010000@0x00010000(kernel),0x00010000@0x00020000(boot),0x00020000@0x00030000(recovery),0x00038000@0x00050000(backup),0x00002000@0x00088000(security),0x00100000@0x0008a000(cache),0x00400000@0x0018a000(system),0x00008000@0x0058a000(metadata),0x00080000@0x00592000(vendor),0x00080000@0x00612000(oem),0x00000400@0x00692000(frp),-@0x00692400(userdata)
```

Notes de définition de la partition:

1. Pour la compatibilité, tous les AP utilisent actuellement rk29xxnand comme identifiant.

2. Pour une partition comme 0x00002000@0x00008000(boot), la valeur avant @ est la taille, la valeur après @ est la position de départ, et le nom est entre parenthèses. Toutes les valeurs utilisent des secteurs de 512Bytes. Cette partition de démarrage commence au secteur 0x8000 et occupe des secteurs 0x2000 (4MB).

3. Pour les performances, chaque démarrage de partition doit être aligné sur 32KB (64 secteurs), et sa taille doit être un multiple de 32KB.

4. La mise à niveau d'une image à format clairsemé efface les données. Pour une meilleure compatibilité, alignez la partition correspondante sur 4MB et faites de sa taille un multiple de 4MB.

5. Avec GPT, les adresses de paramètres sont des adresses logiques de blocs (LBA). Par exemple, uboot à 0x4000 est écrit à l'adresse logique 0x4000 dans EMMC et NAND.

| Nom | Adresse du paramètre | Adresse logique de l'EMMC | Adresse logique NAND | Taille |
| --- | --- | --- | --- | --- |
| GPT | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| Réservé | -- | 0x2000 | 0x2000 | 4MB |
| UBOOT | 0x4000 | 0x4000 | 0x4000 | 4MB |
| TRUST | 0x6000 | 0x6000 | 0x6000 | 4MB |

Spécifiez grandir pour la partition finale; l'outil lui attribue tout l'espace restant.

6. Avec les partitions de cmdline héritées sur EMMC, 0–4MB est réservé pour charger, donc ajoutez 4MB à toutes les adresses de partition de paramètres. Par exemple, uboot défini à 0x2000 est en fait écrit à EMMC à 0x4000, comme avec GPT. Sur NAND, toutes les adresses sont des adresses logiques réelles pour la compatibilité avec les anciens produits: uboot défini à 0x2000 est écrit à NAND adresse logique 0x2000, contrairement à GPT.

| Nom | Adresse du paramètre | Adresse logique de l'EMMC | Adresse logique NAND | Taille |
| --- | --- | --- | --- | --- |
| Réservé | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| paramètre | -- | 0x2000 | 0x0 | 4MB |
| UBOOT | 0x2000 | 0x4000 | 0x2000 | 4MB |
| TRUST | 0x4000 | 0x6000 | 0x4000 | 4MB |

Note : sur les systèmes NAND FLASH, une image de chargeur peut être écrite à 0x40, dans la même région 4MB que le paramètre. Les données valides sont stockées dans des offsets séparés et ne se chevauchent pas.

## 3. Règles de définition des cloisonnements {#3-partition-definition-rules}

1. Mettez chaque partition écrite par bootrom, pré-loader, uboot ou confiance avant la récupération.

2. Toute partition ajoutée par le client écrite par pré-chargeur, uboot ou confiance doit également précéder la récupération.

3. Rockchip firmware de début d'étape accède actuellement misc, vbmeta et la sécurité; tous doivent être avant la récupération.

{% endraw %}
