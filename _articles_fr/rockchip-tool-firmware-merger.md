---
title: 'Firmware_Merger: images plates RK, GPT plates et GPT compactes'
description: Firmware_Merger crée une image de setting.ini. Il est utile lorsque le flux de fabrication nécessite une disposition définie de stockage entier.
excerpt: Firmware_Merger crée une image de setting.ini. Il est utile lorsque le flux de fabrication nécessite une disposition définie de stockage entier.
translation_key: rockchip-tool-firmware-merger
slug: rockchip-tool-firmware-merger
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Firmware_Merger
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Firmware_Merger](/assets/rockchip-tools/flows/firmware-merger-en.svg)

Firmware_Merger crée une image de `setting.ini`. Il est utile lorsque le flux de fabrication nécessite une disposition définie de stockage entier. Les trois formats du manuel groupé doivent être distingués avant de choisir un outil d'écriture.

## Choisissez le format de sortie {#choose-the-output-format}

| `Gpt_Enable` | Signification de la source | Voie d'écriture |
|---|---|---|
| Valeur vide | Micrologiciel plat RK, minichargeur RK | Tracé de l'image brute |
| `0` | TPG plat, U-Boot SPL | Tracé de l'image brute |
| `1` | Compact GPT | Outil de production requis |

La cartographie vide/0/1 est reproduite exactement. Une image compacte ne doit pas être traitée comme une image plate pour une écriture brute `wl`. `Backup_Partition_Enable=1` demande un en-tête de sauvegarde; la valeur vide est la valeur par défaut documentée, y compris lorsque la taille du flash est inconnue.

## Décrire la disposition {#describe-the-layout}

IDBlock doit être la première partition. L'exemple source est :

```text
Name=IDBlock
Type=0x2
PartOffset=0x40
PartSize=0x400
Flag=
File=Image/FlashData.bin,Image/FlashBoot.bin
```

Le manuel indique que sa partition doit être inférieure à 2M. Ne pas réinterpréter les offsets hexadécimaux comme des octets sans vérifier le format de l'outil. Pour les partitions suivantes, `Flag` vide écrit un fichier et remplit sa partition; `0x2` remplit sans fichier; `0x1` saute; `0x4` permet à la dernière partition de croître dans l'espace restant. `Type_Guid` fait référence à une clé dans `[PARTITION_TYPE_GUID]`.

## Construire et valider {#build-and-validate}

Copier la configuration correspondante, résoudre tous les chemins d'image, vérifier la mise en page en fonction de la capacité de stockage et exécuter la commande d'emballage de README:

```text
./firmware_merger -P setting.ini ./
```

Cela crée un fichier; le programmation est une étape séparée. Comparer la taille attendue et produite, enregistrer le hachage et inspecter la cartographie de partition avec les outils SDK appropriés. Avant de tester le matériel, confirmez que l'auteur choisi supporte le format généré.

## Erreurs courantes {#common-mistakes}

Un chemin d'image manquant, une partition en chevauchement ou un compact confus avec une sortie plate ne seront pas corrigés en essayant un autre câble USB. Conservez la configuration et ses images d'entrée en tant qu'unité de sortie unique. L'exemple groupé est une référence de format, pas une mise en page de stockage ArmSoM validée.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/firmware-merger)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / instantané du répertoire | `firmware-merger-linux-directory-snapshot.zip` | `798ce66df5ee1f22cd96f811bf9140e5e9f4f0f3977a4ef37acd54554d6992ea` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Firmware_Merger/Readme.txt; user_manual.txt; exemples de réglage

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [afptool et rkImageMaker: comprendre et paqueter Rockchip update.img](/fr/articles/rockchip-tool-firmware-pack-tools/)
- [programmer_image_tool: convertir update.img pour les programmeurs eMMC, SPI NOR et NAND](/fr/articles/rockchip-tool-programmer-image-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
