---
title: 'Rockchip SD Carte Boot: Mise à jour, démarrage, réparation et guide BCB'
description: Création complète de cartes V1.3.1, mises en page GPT/non-GPT, drapeaux IDB/BCB et flux préchargeurs/SPL/U-Boot.
translation_key: 087-rockchip-sd-card-boot
slug: 087-rockchip-sd-card-boot
lang: fr
date: '2026-10-21'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- SD
- U-Boot
- BCB
keywords: ArmSoM Rockchip SD démarrage GPT BCB RK3588
excerpt: Création complète de cartes V1.3.1, mises en page GPT/non-GPT, drapeaux IDB/BCB et flux préchargeurs/SPL/U-Boot.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip SD Carte Boot: Mise à jour, démarrage, réparation et guide BCB

Il s'agit d'une référence de plate-forme pour l'adaptation ArmSoM, entièrement basée sur la seule Rockchip_Developer_Guide_SD_Boot_CN.pdf chinoise fournie (RK-KF-YF-171, V1.3.1, 17 pages). Non PDF anglais a été fourni; anglais, russe et allemand sont des traductions complètes de chinois. Toutes les éditions utilisent des chiffres originaux chinois, et les parts allemandes exactement les URLs d'image en anglais. Le champ source de version du produit est vide et ne spécifie pas de SDK/BSP ou version du noyau. Section 4 seulement listes SoC support pour IDB/BCB, pas vérifié support sur chaque ArmSoM. Vérifiez le tableau SoC, SD câblage/puissance, priorité de démarrage, SDK/BSP, préchargeur/SPL/U-Boot, récupération et SDDiskTool versions. Aucune validation matérielle n'a été effectuée; toutes les procédures et exemples proviennent de la source, pas les tests ArmSoM.

Création et mise à niveau de la carte écraser la carte SD ou le stockage de périphérique sélectionné. Sauvegarder les données et vérifier la cible d'abord. Aucune création, mise en forme ou mise à jour de carte n'a été exécutée. Les captures d'écran montrant v1.53 ne sont pas des preuves de l'exigence v1.67 pour que le BCB soit satisfait.

[Notes de rédaction](/docs/rockchip-sd-card-boot/EDITORIAL-NOTES.md) · [ArmSoM Docs](https://docs.armsom.org/) · [Rockchip U-Boot](https://github.com/rockchip-linux/u-boot)

## Aperçu {#overview}

Cet article décrit Rockchip SD-card utilise: la construction de micrologiciels, la création de cartes pour différentes fonctions, la mise en page du micrologiciel sur la carte et la séquence de démarrage. Il aide les ingénieurs à étudier les problèmes rencontrés lors de l'utilisation des cartes SD.

## 1. Types de cartes {#1-card-types}

Rockchip distingue les cartes SD ordinaires, les cartes de mise à niveau SD, les cartes de démarrage SD et les cartes de réparation SD. L'outil de création de disques Rockchip écrit `update.img` sur une carte SD pour créer le type de carte requis.

<!-- Source CN PDF p.4: types -->

| Type de carte | Fonction |
| --- | --- |
| Carte SD ordinaire | Dispositif de stockage ordinaire |
| Carte de mise à niveau SD | Récupération de bottes à partir de SD; récupération met à jour le stockage de périphérique avec le firmware à partir de SD |
| Carte de démarrage SD | Bottes de périphérique directement à partir du SD |
| Carte de réparation SD | Copie le micrologiciel du SD au stockage de périphérique en commençant par le pré-chargeur |

## 2. Construction de micrologiciels {#2-building-firmware}

`update.img` est le paquet Rockchip pour un ensemble complet de firmware. Il contient à la fois le firmware et des données supplémentaires telles que les contrôles d'intégrité, ce qui rend pratique de mettre à jour l'ensemble du firmware.

Rockchip fournit un outil dédié à la création de `update.img`. Dans le Rockchip SDK, ouvrez `RKTools/linux/Linux_Pack_Firmware/rockdev/`, comme indiqué ci-dessous.

![Répertoire d'emballages firmware — Original chinois, PDF p. 4](/assets/localized/figures/en/d19dee7a517df074199d.webp)

* Répertoire d'emballage de logiciels — original chinois, PDF p. 4*

```text
backupimage/
Image/
AFPTool.exe
baseparamer.img
mkupdate.bat
package-file
recover-script
RKImageMaker.exe
update.img
update-script
```

Modifier `package-file` pour emballer le `update.img` requis. Son contenu suit; le code couvrant les pages PDF 4–5 a été joint.

```text
# NAME Relative path
#
#HWDEF HWDEF
package-file package-file
bootloader Image/MiniLoaderAll.bin
parameter Image/parameter.txt
uboot Image/uboot.img
trust Image/trust.img
misc Image/misc.img
resource Image/resource.img
kernel Image/kernel.img
boot Image/boot.img
#recovery Image/recovery.img
#system Image/system.img
#vendor Image/vendor.img
#oem Image/oem.img
# baseparamer Image/baseparamer.img
# 要写入backup分区的文件就是自身(update.img)
# SELF 是关键字,表示升级文件(update.img)自身
# 在生成升级文件时,不加入SELF文件的内容,但在头部信息中有记录
# 在解包升级文件时,不解包SELF文件的内容。
# RESERVED不打包backup
backup backupimage/backup.img
update-script update-script
recover-script recover-script
```

Les commentaires de code expliquent que SELF désigne le fichier de mise à niveau `update.img` lui-même pour la sauvegarde. Son contenu n'est pas inclus lors de la génération du fichier de mise à jour, bien que l'en-tête l'enregistre ; SELF n'est pas extrait lors du décompatage. RESERVÉ ne fait pas de sauvegarde du paquet.

Pour ajouter un fichier, indiquez son nom et son chemin de firmware. Préfixez une entrée firmware avec `#` pour l'exclure. Exécutez `mkupdate.bat` pour générer `update.img`.

## 3. Utilisation de l'outil {#3-using-the-tool}

### 3.1 Cartes SD ordinaires {#31-ordinary-sd-cards}

Une carte SD ordinaire est utilisée comme sur un PC. Elle sert de stockage ordinaire dans U-Boot et le noyau, sans aucune préparation par l'outil.

### 3.2 Cartes de mise à niveau SD {#32-sd-upgrade-cards}

Un outil RK crée une carte de mise à jour SD pour mettre à jour le système dans le stockage local, comme eMMC ou Flash NAND, sans PC ou réseau. Le code de démarrage est écrit dans la zone réservée de la carte et le firmware est copié sur sa partition visible. Lorsque le contrôleur démarre à partir de la carte, le code de démarrage et de mise à niveau écrit le firmware au stockage principal local. Les cartes de mise à niveau prennent également en charge les tests PCBA et copient les fichiers démo, permettant des mises à jour indépendantes du PC et améliorant l'efficacité de production. La procédure de création suit.

![Boîte de dialogue de création de cartes de mise à niveau — original chinois, PDF p. 6](/docs/rockchip-sd-card-boot/assets/cn-p06.webp)

* Boîte de dialogue de création de cartes de qualité supérieure — original chinois, PDF p. 6*

1. Sélectionnez le disque amovible.
2. Sélectionnez le mode de fonction : Mise à niveau du micrologiciel.
3. Sélectionnez le firmware à installer.
4. Cliquez sur Démarrer la création.

Reportez-vous à la capture d'écran pour la configuration.

Utilisez la capture d'écran comme référence de configuration. Si une carte de mise à niveau existe déjà et que seuls ses firmware et ses fichiers de démonstration doivent être mis à jour, suivez les étapes suivantes :

1. Copiez le firmware dans la racine de carte SD et renommez-le `sdupdate.img`.
2. Copiez les fichiers démo dans le répertoire `Demo` sous la racine de la carte.

#### Carte de mise à niveau — non-GPT {#upgrade-card--non-gpt}

<!-- Source CN PDF p.7: upgrade-non-gpt -->

| Décalage | Segment de données |
| --- | --- |
| secteur 0 | MBR |
| secteur 64-4M | IDBLOCK(flag de démarrage = 0) |
| 4M-8M | Paramètre |
| 12M-16M | uboot |
| 16M-20M | confiance |
| ...... | misc(BCB contient la récupération\n--rk_fwupdate\n) |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| Espace restant | Magasins de Fat32 update.img |

#### Carte de mise à niveau — GPT {#upgrade-card--gpt}

<!-- Source CN PDF p.7: upgrade-gpt -->

| Décalage | Segment de données |
| --- | --- |
| secteur 0 | MBR |
| Secteur 1-34 | Tableau de partition GPT |
| secteur 64-4M | IDBLOCK(flag de démarrage = 0) |
| 4M-8M | Paramètre |
| ...... | uboot |
| ...... | confiance |
| ...... | Autres |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| Espace restant | Magasins de Fat32 update.img |

### 3.3 Cartes de démarrage SD {#33-sd-boot-cards}

Un outil RK crée une carte de démarrage SD pour que l'appareil démarre directement à partir de la carte. Cela rend le micrologiciel nouvellement compilé facile à mettre à jour sans flashing de stockage de périphérique; la carte peut également servir de stockage principal. Ses principales utilisations sont le démarrage SD et les tests PCBA. Les tests PCBA sont simplement une fonction de récupération et sont disponibles avec des cartes de mise à niveau et de démarrage. La procédure de création suit.

![Boîte de dialogue de création de cartes de démarrage — original chinois, PDF p. 8](/docs/rockchip-sd-card-boot/assets/cn-p08.webp)

* Boîte de dialogue de création de cartes à bottes — original chinois, PDF p. 8*

1. Sélectionnez le disque amovible.
2. Sélectionnez le mode de fonction : démarrage SD.
3. Sélectionnez le firmware à installer.
4. Cliquez sur Démarrer la création.

Reportez-vous à la capture d'écran pour la configuration.

#### Carte de démarrage — non GPT {#boot-card--non-gpt}

<!-- Source CN PDF p.8: boot-non-gpt -->

| Décalage | Segment de données |
| --- | --- |
| secteur 0 | MBR |
| secteur 64-4M | IDBLOCK(flag de démarrage = 1) |
| 4M-8M | Paramètre |
| 8M-12M | uboot |
| 12M-16M | confiance |
| ...... | Autres |
| ...... | Ressources |
| ...... | démarrage |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | utilisateur |

#### Carte de démarrage — GPT {#boot-card--gpt}

<!-- Source CN PDF p.9: boot-gpt -->

| Décalage | Segment de données |
| --- | --- |
| secteur 0 | MBR |
| Secteur 1-34 | Tableau de partition GPT |
| secteur 64-4M | IDBLOCK(flag de démarrage = 1) |
| ...... | uboot |
| ...... | Boot |
| ...... | confiance |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | fournisseur |
| ...... | oem |
| ...... | utilisateur |
| 33 derniers secteurs | Sauvegarde GPT |

### 3.4 Cartes de réparation SD {#34-sd-repair-cards}

Une carte de réparation fonctionne de la même façon qu'une carte de mise à niveau, mais la mise à jour du firmware se fait dans le code de mise à jour SD du pré-chargeur (minichargeur). L'outil écrit d'abord le code de démarrage dans la zone réservée, puis copie le firmware à la partition visible. Lorsque le contrôleur démarre à partir de SD, le code de mise à jour met à jour le stockage principal local. Cela répare principalement les appareils avec un firmware endommagé. La procédure de création suit.

![Boîte de dialogue de création de cartes de réparation — original chinois, PDF p. 10](/docs/rockchip-sd-card-boot/assets/cn-p10.webp)

* boîte de dialogue de création de cartes-répair — original chinois, PDF p. 10*

1. Sélectionnez le disque amovible.
2. Sélectionnez le mode de fonction : démarrage et réparation SD.
3. Sélectionnez le firmware à installer.
4. Cliquez sur Démarrer la création.

Reportez-vous à la capture d'écran pour la configuration.

#### Carte de réparation — non-GPT {#repair-card--non-gpt}

<!-- Source CN PDF p.11: repair-non-gpt -->

| Décalage | Segment de données |
| --- | --- |
| secteur 0 | MBR |
| secteur 64-4M | IDBLOCK (flag de démarrage = 2) |
| 4M-8M | Paramètre |
| 8M-12M | uboot |
| 12M-16M | confiance |
| ...... | Autres |
| ...... | Ressources |
| ...... | démarrage |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | utilisateur |

#### Carte de réparation — GPT {#repair-card--gpt}

<!-- Source CN PDF p.11: repair-gpt -->

| Décalage | Segment de données |
| --- | --- |
| secteur 0 | MBR |
| Secteur 1-34 | Tableau de partition GPT |
| secteur 64-4M | IDBLOCK (flag de démarrage = 2) |
| ...... | uboot |
| ...... | Boot |
| ...... | confiance |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | fournisseur |
| ...... | oem |
| ...... | utilisateur |
| 33 derniers secteurs | Sauvegarde GPT |

## 4. Drapeaux de carte {#4-card-flags}

Les cartes SD portent des drapeaux pour leurs fonctions. Un nombre de magie de départ de `0xFCDC8C3B` dans le secteur 64 identifie une carte spéciale dont le firmware est lu pour démarrer l'appareil; sinon, il est traité comme une carte ordinaire. Le drapeau de type carte est stocké au secteur 64 + 616octets, avec trois valeurs:

<!-- Source CN PDF p.12: flags -->

| Drapeau | Type de carte |
| --- | --- |
| 0 | Carte de mise à niveau ou PCBA-test |
| 1 | Carte de démarrage |
| 2 | Carte de réparation |

L'écriture d'un drapeau de bloc idb présente ces inconvénients :

- C'est un design spécifique à la RK, incompatible.
- Il crée un problème de sécurité : écrire le drapeau pendant la création de la carte brise l'intégrité du bloc idb.
- Les blocs idb plus récents ne réservent pas d'espace pour ce drapeau. La réserver serait encore cause des problèmes ci-dessus.

Pour résoudre ces problèmes, RK réutilise Android BCB et met `recovery\n--rk_fwupdate\n` dans son champ de récupération comme le drapeau pour entrer la mise à niveau SD. La prise en charge des deux mécanismes est listée ci-dessous.

<!-- Source CN PDF p.12: platforms -->

| Plateforme | drapeau de bloc idd | Android BCB |
| --- | --- | --- |
| rk3588 |  | ✓ |
| rk3568/rk3566 |  | ✓ |
| rv1126/rv1109 | ✓ | ✓ |
| rk3399 | ✓ | ✓ |
| rk3368 | ✓ | ✓ |
| rk3328 | ✓ | ✓ |
| rk3326 | ✓ | ✓ |
| rk3308 | ✓ | ✓ |
| rk3288 | ✓ | ✓ |
| rk3229 | ✓ | ✓ |
| rk3128 | ✓ | ✓ |
| rk3126 | ✓ | ✓ |

La méthode de block flag idb sera progressivement éliminée à mesure que les plateformes et les outils seront mis à jour. **SDDiskTool v1.67 ou plus tard est nécessaire pour la méthode BCB Android.**

## 5. Analyse des flux de démarrage {#5-boot-flow-analysis}

Le démarrage SD se compose de la phase pré-chargeur/SPL et de la phase U-Boot. Le pré-chargeur et U-Boot détectent la carte SD et le drapeau Startup dans son bloc IDB, puis exécutent la fonction correspondante. SPL donne plutôt SD la priorité de boot-device la plus élevée: si le firmware amorçable existe sur la carte, il est chargé et commencé en premier.

### 5.1 Débit de démarrage du préchargeur {#51-pre-loader-boot-flow}

![Flux de préchargeur original — original chinois, PDF p. 13](/assets/localized/figures/en/a8e55ee227fc3d36dad6.webp)

*Flux original de préchargeur — original chinois, PDF p. 13*

Explication modifiable du diagramme: maskrom → pre-loader → trouver des périphériques de stockage. Si aucune carte SD n'existe ou si la magie secteur-64 n'est pas `0xFCDC8C3B`, suivez le démarrage normal. Sinon, branche sur le drapeau à -secteur 64 + 616octets. ): 0 sélectionne la carte de mise à niveau/essai PCBA, 1 sélectionne la carte de démarrage; lisez le firmware à partir du SD et démarrez UBOOT. Value 2 sélectionne une carte de réparation et met à jour le firmware dans le chargeur.

### 5.2 Débit de démarrage SPL {#52-spl-boot-flow}

![Flux SPL extrait du diagramme vectoriel original — original chinois, PDF p. 14](/assets/localized/figures/en/66cb5fc743393af77de5.webp)

* Flux SPL extrait du diagramme vectoriel original — original chinois, PDF p. 14*

Démarrer → SPL → trouver des périphériques de stockage. Si aucune carte SD n'existe, recherchez d'autres périphériques de stockage. Si SD existe mais manque de firmware amorçable, cherchez aussi ailleurs. Si le firmware amorçable existe, démarrez la prochaine étape → Fin.

### 5.3 Débit de démarrage U-Boot {#53-u-boot-boot-flow}

![Flux U-Boot, première partie — original chinois, PDF p. 16](/assets/localized/figures/en/35afd9142cf27bd3e13a.webp)

*Couloir U-Boot, première partie — original chinois, PDF p. 16*

![Flux U-Boot, suite sur la page suivante PDF — Original chinois, PDF p. 17](/assets/localized/figures/en/04aba36daf1f84840448.webp)

*Couloir en U, suite sur la page suivante PDF — original chinois, PDF p. 17*

Noyaux et branches du diagramme:

1. Démarrer → Uboot → trouver des périphériques de stockage. Sans SD, vérifiez d'autres périphériques de stockage.
2. Avec SD, vérifiez si la magie de départ dans le secteur 64 est `0xFCDC8C3B`. Si oui, vérifiez si le drapeau 616octets est 0; sinon, vérifiez d'autres périphériques de stockage.
3. Si la magie n'est pas `0xFCDC8C3B`, testez pour `0x534e4b52` ou `0x534e5252`; si aucune des deux ne correspond, vérifiez d'autres périphériques de stockage.
4. Pour l'ancienne magie avec le drapeau 0, ou soit une nouvelle magie, définissez le périphérique courant au SD.
5. Ajouter `sdfwupdate` à cmdline → obtenir le mode de démarrage de récupération de misc → vérifier si la récupération BCB est `recovery\n--rk_fwupdate\n`. Si non, vérifiez d'autres périphériques de stockage.
6. Si elle correspond, le diagramme de suite ajoute à nouveau `sdfwupdate` à cmdline, puis charge la récupération et entre en mode de récupération → Fin. Le nœud dupliqué est conservé de la source; vérifier le comportement réel contre la branche U-Boot en cours d'utilisation.

### 5.4 récupération et PCBA {#54-recovery-and-pcba}

Pour plus de détails, la source se réfère à `Rockchip Recovery 用户操作指南 V1.03.pdf` (Guide de l'utilisateur de récupération de puces de roche). Ce document n'a pas été fourni pour cet article.

## 6. Notes importantes {#6-important-notes}

1. Pour le format non GPT, U-Boot nécessite `CONFIG_RKPARM_PARTITION`.
2. Lors de la création d'une carte de mise à jour SD, `update.img` doit contenir `MiniloaderAll.bin`, `parameter.txt`, `uboot.img`, `trust.img`, `misc.img`, `resource.img` et `recovery.img`; sinon, le flash ne permet pas d'écrire le MBR. L'orthographe `MiniloaderAll.bin` diffère dans le cas où `MiniLoaderAll.bin` dans la section 2. Les deux orthographes sources sont conservées; vérifiez le nom du fichier réel.

{% endraw %}
