---
title: 'Téléchargement de upgrade_tool: flux de travail du firmware Rockchip en ligne de commande'
description: upgrade_tool expose les opérations de Rockusb pour les procédures de poste de travail répétables. Cette collection fournit Linux 2.44, macOS 2.13 et Windows 2.46 séparément.
excerpt: upgrade_tool expose les opérations de Rockusb pour les procédures de poste de travail répétables. Cette collection fournit Linux 2.44, macOS 2.13 et Windows 2.46 séparément.
translation_key: rockchip-tool-upgrade-tool
slug: rockchip-tool-upgrade-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- upgrade_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![upgrade_tool](/assets/rockchip-tools/flows/upgrade-tool-en.svg)

## Manuel de ligne de commande : versions et portée {#command-line-manual-versions-and-scope}

Le workflow complet ci-dessous combine le manuel chinois V1.0 et le fichier V1.1. Ce dernier indique encore 1.0 sur sa couverture, mais ajoute SPI NAND effacement; la différence est conservée explicitement. La source énumère les RK3308, RK3326, RK3399, RK3328, RK3228H, RK3229, RK3368, RK3228, RK3288, RK3128, RK3126, RK3188, RK3036, RK1808, PX30, RV1109, RV1126, RK3566 et RK3568. Ce n'est pas une liste de validation matérielle ArmSoM.

### 1. Liste des dispositifs de mise à jour {#1-list-upgrade-devices}

```text
upgrade_tool ld
```

Les appareils à mise à jour sont collectivement appelés Rockusb et peuvent être en mode Loader ou Maskrom. Identifier la cible avant d'exploiter plusieurs cartes; EmplacementID n'est pas un numéro de série permanent.

### 2. Télécharger Boot dans RAM {#2-download-boot-into-ram}

```text
upgrade_tool db rkxxloader.bin
```

Dans Maskrom, téléchargez Boot avant la communication ultérieure. Ceci n'écrit pas le stockage de périphérique. En cas de défaillance, vérifiez DDR/SoC ou USB selon le cas et redémarrez le périphérique avant de réessayer. Le nom de fichier est un exemple source; utilisez le chargeur associé à la carte.

### 3. Programmez le chargeur {#3-program-the-loader}

```text
upgrade_tool ul rkxxloader.bin
upgrade_tool ul rkxxloader.bin -noreset
upgrade_tool ul rkxxloader.bin SPINOR
```

Les trois formulaires redémarrent après programmation, suppriment ce redémarrage ou sélectionnez SPINOR sur un appareil avec plusieurs types de stockage. Maskrom et Loader sont pris en charge ; l'opération télécharge Boot, génère IDBlock et écrit stockage. Vérifiez également le support flash et le soudage. Pour les défauts de communication intermittents, inspectez USB; pour les défauts répétables, examinez l'appareil.

### 4. Images de partition de programme {#4-program-partition-images}

```text
upgrade_tool di -p parameter.txt
upgrade_tool di -k kernel.img
upgrade_tool di -u uboot.img -b boot.img
upgrade_tool di -vendor vendor.img
upgrade_tool di -boot_a boot.img -boot_b boot.img
```

Écrivez d'abord la table de partition, puis une ou plusieurs images. Utilisez le nom complet de la partition lorsqu'il n'y a pas d'abréviation, y compris les partitions A/B. Toutes les abréviations sources suivent. Diagnostiquer séparément les fichiers manquants/busy, les images surdimensionnées et les défaillances USB; forcer une adresse n'est pas une solution pour un mauvais ajustement de la taille de partition.

| Option | Partition |
|---|---|
| `-b` | `boot` |
| `-k` | `kernel` |
| `-r` | `recovery` |
| `-s` | `system` |
| `-u` | `uboot` |
| `-m` | `misc` |
| `-t` | `trust` |

### 5. Changer de chargeur pour Maskrom {#5-switch-loader-to-maskrom}

```text
upgrade_tool rd 3
```

### 6. Mise à niveau du firmware complet {#6-upgrade-complete-firmware}

```text
upgrade_tool uf update.img
upgrade_tool uf update.img -noreset
```

Mise à jour dans Maskrom ou Loader sans premier téléchargement Boot; le deuxième formulaire supprime le redémarrage final. Les sept cas de défaillances sources sont : un fichier manquant/occupé; un identifiant de micrologiciel invalide (vérifier l'emballage); une défaillance digest (vérifier la modification); une défaillance de lecture (mise à jour de l'emballeur et régénération); une image plus grande que sa partition; un drapeau de puce erroné (lire les informations sur les puces et réemballer); et une défaillance de communication (USB pour les erreurs intermittentes, côté périphérique pour les erreurs répétables).

### 7. Lire et écrire par adresse {#7-read-and-write-by-address}

```text
upgrade_tool wl 0x12000 oem.img
upgrade_tool rl 0x12000 0x2000 out.img
```

La première écrit le fichier à LBA `0x12000`; la seconde lit les secteurs `0x2000` commençant à `0x12000` dans `out.img`. Ce sont des exemples sources, pas des adresses à réutiliser avec une autre disposition de partition.

### 8. Effacement et différence V1.1 {#8-erasure-and-the-v11-difference}

```text
upgrade_tool ef rkxxloader.bin
upgrade_tool el 0 0x2000
```

`ef` efface toutes les données dans Maskrom sans téléchargement de Boot préalable ; la source liste eMMC et NAND. L'exemple `el` efface les secteurs `0x2000` du secteur 0. V1.0 ne liste que eMMC, tandis que V1.1 liste `emmc|spinand|spinor`. V1.1 donne en outre cette séquence complète d'effacement SPI NAND : saisissez Maskrom, puis exécutez les deux lignes suivantes dans l'ordre. `-1` est la valeur originale; confirmez l'implémentation correspondante avant utilisation.

```text
upgrade_tool db rkxxloader.bin
upgrade_tool el 0 -1
```

### 9. Lire les informations sur le périphérique {#9-read-device-information}

```text
upgrade_tool rfi
upgrade_tool rci
upgrade_tool pl
```

Lisez les informations de stockage, l'ID de puce et la table de partition respectivement.

### 10. Sélectionner le stockage {#10-select-storage}

```text
upgrade_tool ssd
```

Exécutez après avoir téléchargé avec succès Boot in Maskrom. `*` marque le stockage courant; saisissez le No affiché avant le stockage souhaité.

### 11. Sélectionner un périphérique {#11-select-a-device}

```text
upgrade_tool -s 100 ul rkxxloader.bin
```

Utilisez `ld` pour obtenir le point d'accès cible et sélectionnez-le avec `-s`; `100` est un exemple. Cette sélection de périphériques `-s` a une portée différente de l'abréviation système-partition dans `di -s`.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/upgrade-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / 2.44 | `upgrade_tool_v2.44_for_linux.zip` | `b779239cb1dc6cadd823520439e4163cf223145d048e6b5f9eaf1735b407cff8` |
| macOS / 2.13 | `upgrade_tool_v2.13_for_mac.zip` | `d49db00e892b72a1760b9766b5e4ab998e75a17a37cb3acc8bf13b981b0ffc34` |
| Fenêtres / 2.46 | `upgrade_tool_v2.46.zip` | `de1dc7ce00ed5cfdaa0432f1c7e3efaf096e5dbb7e0ad851345739f6342c06dc` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- 命令行开发工具使用文档.pdf
- 命令行开发工具使用文档v1.1.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [RKDevTool télécharger et workflow: Chargeur, partitions et update.img](/fr/articles/rockchip-tool-rkdevtool/)
- [Guide d'application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs](/fr/articles/099-rockchip-storage-application/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
