---
title: 'Format de fichier paramètre Rockchip 1.4: Champs, GPT et partitions héritées'
description: 'Format de fichier paramètre Rockchip 1.4: Champs, GPT et partitions héritées'
excerpt: 'Format de fichier paramètre Rockchip 1.4: Champs, GPT et partitions héritées'
translation_key: 238-rockchip-parameter-file-format
slug: 238-rockchip-parameter-file-format
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- paramètre
- GPT
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Format de fichier paramètre Rockchip 1.4: Champs, GPT et partitions héritées

Référence de la plateforme ArmSoM, basée sur la seule source chinoise Rockchip Parameter File Format 1.4 (2018.1, 5 pages). Aucune source en anglais n'a été fournie; l'anglais, le russe et l'allemand sont des traductions de chinois, et les quatre langues utilisent ses deux chiffres techniques. Aucune validation matérielle n'a été effectuée, et la compatibilité avec les cartes SoCs ou ArmSoM non listées n'est pas revendiquée. Vérifiez la configuration réelle du SDK, de la chaîne de démarrage, du stockage et de la partition de la carte. Flashing ou repartitionnement peut détruire les données : sauvegarder d'abord.

Différences internes de sources : la section 3.6 donne ATAG `0x60000800`, tandis que les deux captures d'écran montrent `0x00200800`. La section 3.7 est dirigée vers MACHINE `3226`, tandis que les captures d'écran et la liste d'identificateurs RK3326 sont `3326`. Les deux sont conservés explicitement, sans prétendre que l'un ou l'autre a été validé. `updata.img` conserve l'orthographe source; vérifiez le nom du paquet SDK réel. La notation MB/KB est conservée; la partition arithmétique utilise 512 Bytes/secteur. Les adresses de capture d'écran GPT diffèrent de l'exemple hérité plus tard et ne doivent pas être mélangées. Capture d'écran `androidboot.selinux=permissive` est un exemple historique, et non des conseils de sécurité de production.

## 1. Aperçu général {#1-overview}

Rockchip plates-formes Android utilisent le fichier de paramètres pour configurer les paramètres du système tels que la version firmware et les partitions de stockage. Cette configuration critique ne devrait être modifiée qu'après avoir compris chaque champ; les paramètres invalides peuvent empêcher le système de fonctionner. Le fichier ne doit pas dépasser 64KB.

La source énumère entre autres RK3066, RK3168, RK3188, RK3288, RK312X, RK3036, RK3399, RK3368, RK322X, RK3328 et RK3326.

## 2. Exemples de fichiers paramètres {#2-parameter-file-examples}

Les figures originales montrent le cloisonnement GPT et le legs cmdline. Les fichiers diffèrent entre les projets et les plateformes ; ce guide explique les champs en utilisant la définition de référence RK3326. Le code de capture d'écran est également transcrit ci-dessous, en joignant le texte enveloppé CMDLINE dans des lignes logiques.

![Figure 1: partitionnement du TPG](/docs/rockchip-parameter-file-format/assets/cn-p002-figure-01.webp)

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER:rk3326
MAGIC:0x5041524B
ATAG:0x00200800
MACHINE:3326
CHECK_MASK:0x80
TYPE:GPT
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00008000@0x0000a000(resource),0x00010000@0x00012000(kernel),0x00010000@0x00022000(boot),0x00020000@0x00032000(recovery),0x00038000@0x00052000(backup),0x00002000@0x0008a000(security),0x00100000@0x0008c000(cache),0x00400000@0x0018c000(system),0x00008000@0x0058c000(metadata),0x00080000@0x00594000(vendor),0x00080000@0x00614000(oem),0x00000400@0x00694000(frp),-@0x00694400(userdata:grow)
```

![Figure 2: partitionnement de la ligne de cmd](/docs/rockchip-parameter-file-format/assets/cn-p002-figure-02.webp)

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER:rk3326
MAGIC:0x5041524B
ATAG:0x00200800
MACHINE:3326
CHECK_MASK:0x80
CMDLINE:console=ttyFIQ0 androidboot.baseband=N/A androidboot.selinux=permissive androidboot.veritymode=/dev/block/rknand_metadata androidboot.hardware=rk30board androidboot.console=ttyFIQ0 init=/init initrd=0x62000000,0x00800000 mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(trust),0x00002000@0x00006000(misc),0x00008000@0x00008000(resource),0x00010000@0x00010000(kernel),0x00010000@0x00020000(boot),0x00020000@0x00030000(recovery),0x00038000@0x00050000(backup),0x00002000@0x00088000(security),0x00100000@0x0008a000(cache),0x00400000@0x0018a000(system),0x00008000@0x0058a000(metadata),0x00080000@0x00592000(vendor),0x00080000@0x00612000(oem),0x00000400@0x00692000(frp),-@0x00692400(userdata)
```

## 3. Descriptions des zones {#3-field-descriptions}

### 3.1. `FIRMWARE_VER:8.1` {#31-firmware_ver81}

Version firmware, utilisée pour l'emballage de l'image appelée `updata.img` dans la source; l'outil de mise à jour l'utilise pour identifier la version firmware.

### 3.2. `MACHINE_MODEL:RK3326` {#32-machine_modelrk3326}

Modèle de machine utilisé pour l'emballage `updata.img`. Les projets peuvent le personnaliser pour l'affichage dans l'outil de mise à niveau. Les mises à jour de récupération peuvent l'utiliser pour vérifier la compatibilité du firmware.

### 3.3. `MACHINE_ID:007` {#33-machine_id007}

ID de développement de produit, qui peut combiner lettres et chiffres, utilisé lors de l'emballage `updata.img`. Différents projets utilisent différents ID pour identifier les modèles; les mises à jour de récupération peuvent également l'utiliser pour vérifier la compatibilité du firmware.

### 3.4. `MANUFACTURER: rk3326` {#34-manufacturer-rk3326}

Informations du fabricant utilisées lors de l'emballage `updata.img`; personnalisable pour l'affichage dans l'outil de mise à niveau.

### 3.5. `MAGIC: 0x5041524B` {#35-magic-0x5041524b}

Valeur MAGIC : ne pas la modifier. Certains AP plus récents utilisent DTS et n'utilisent plus ce champ, mais il ne doit pas être supprimé ou modifié pour la compatibilité.

### 3.6. `ATAG: 0x60000800` {#36-atag-0x60000800}

Ne modifiez pas ATAG. Certains AP plus récents utilisent DTS et ne l'utilisent plus, mais ils doivent rester inchangés pour la compatibilité.

### 3.7. `MACHINE: 3226` {#37-machine-3226}

Utilisé pour l'identification du noyau; il doit correspondre au noyau et ne doit pas être modifié arbitrairement. Les codes d'identification de la source suivent.

```text
RK29xx: MACHINE:2929
RK292x: MACHINE:2928
RK3066: MACHINE:3066
RK3326: MACHINE:3326
```

### 3.8. `CHECK_MASK: 0x80` {#38-check_mask-0x80}

Champ réservé; ne modifiez pas.

### 3.9. `TYPE: GPT` {#39-type-gpt}

Spécifie que les définitions de partitions CMDLINE sont utilisées pour créer GPT. La source indique que dans ce mode, le fichier de paramètres lui-même n'est pas clignoté dans les appareils NVM tels que NAND ou EMMC.

### 3.10. CMDLINE {#310-cmdline}

`console=ttyFIQ0 androidboot.console=ttyFIQ0` définit la console série.

Pour `initrd=0x62000000,0x00800000`, la première valeur est l'adresse de charge SDRAM de boot.img et la seconde est la taille du disque. La source indique que la taille du disque de rameau était libre à ce moment-là.

`androidboot.xxx` est utilisé pendant le démarrage d'Android ; certaines plateformes le définissent dans le noyau DTS. Normalement, conservez les valeurs par défaut de SDK.

#### Définitions de la partition MTD {#mtd-partition-definitions}

```text
mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(trust),0x00002000@0x00006000(misc),0x00008000@0x00008000(resource),0x00010000@0x00010000(kernel),0x00010000@0x00020000(boot),0x00020000@0x00030000(recovery),0x00038000@0x00050000(backup),0x00002000@0x00088000(security),0x00100000@0x0008a000(cache),0x00400000@0x0018a000(system),0x00008000@0x0058a000(metadata),0x00080000@0x00592000(vendor),0x00080000@0x00612000(oem),0x00000400@0x00692000(frp),-@0x00692400(userdata)
```

1. Pour la compatibilité, les AP RK décrites par la source utilisent l'identificateur `rk29xxnand`.

2. Dans `0x00002000@0x00008000(boot)`, la valeur avant `@` est la taille de partition, la valeur après le début et les parenthèses contiennent le nom. Les valeurs sont des secteurs; 1 secteur = 512 Bytes. Ce démarrage commence à 0x8000 secteurs et s'étend à 0x2000 secteurs, appelé 4MB dans la source (4 MiB en unités binaires).

3. Pour les performances, les démarrages de partition doivent s'aligner sur 32KB (64 secteurs), et les tailles doivent être multiples de 32KB.

4. La mise à jour des images à format clairsemé efface les données. Pour une meilleure compatibilité, alignez les partitions correspondantes sur 4MB et utilisez des tailles multiples de 4MB.

5. En mode GPT, les adresses de paramètres sont des adresses de blocs logiques (LBA). Si uboot est défini à 0x4000, il est clignoté à l'adresse logique 0x4000 sur EMMC et NAND. La partition finale doit spécifier grandir de sorte que l'outil lui attribue tout l'espace restant.

| Nom | Adresse du paramètre | Adresse logique de l'EMMC | Adresse logique NAND | Taille |
| --- | --- | --- | --- | --- |
| GPT | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| Réservé | -- | 0x2000 | 0x2000 | 4MB |
| UBOOT | 0x4000 | 0x4000 | 0x4000 | 4MB |
| TRUST | 0x6000 | 0x6000 | 0x6000 | 4MB |

6. Le mode Legacy cmdline réserve le premier 0–4MB d'EMMC pour chargeur, donc ajouter 4MB (0x2000 secteurs) aux adresses de paramètres. Une définition uboot à 0x2000 est écrite à l'adresse EMMC 0x4000, correspondant à l'exemple GPT. Pour la compatibilité avec les produits plus anciens, NAND utilise l'adresse définie directement : 0x2000 est écrit à 0x2000, contrairement à l'exemple GPT.

| Nom | Adresse du paramètre | Adresse logique de l'EMMC | Adresse logique NAND | Taille |
| --- | --- | --- | --- | --- |
| Réservé | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| paramètre | -- | 0x2000 | 0x0 | 4MB |
| UBOOT | 0x2000 | 0x4000 | 0x2000 | 4MB |
| TRUST | 0x4000 | 0x6000 | 0x4000 | 4MB |

Les appareils NAND FLASH peuvent écrire un chargeur à 0x40 dans la même région 4MB que le paramètre. La source indique que les données valides occupent des postes distincts sans chevauchement. Cela ne rend pas les mises en page personnalisées arbitraires sûres.

## 4. Problèmes et solutions communs {#4-common-problems-and-solutions}

La page 5 ne contient que cette rubrique, sans questions ni réponses. Le contenu manquant n'est pas inventé.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/)

{% endraw %}
