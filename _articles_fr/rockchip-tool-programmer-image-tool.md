---
title: 'programmer_image_tool: convertir update.img pour les programmeurs eMMC, SPI NOR et NAND'
description: programmer_image_tool transforme un firmware emballé en données pour un programmeur de fabrication. Il prépare les fichiers sur l'hôte; il ne clignote pas directement la carte connectée.
excerpt: programmer_image_tool transforme un firmware emballé en données pour un programmeur de fabrication. Il prépare les fichiers sur l'hôte; il ne clignote pas directement la carte connectée.
translation_key: rockchip-tool-programmer-image-tool
slug: rockchip-tool-programmer-image-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- programmer_image_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![programmer_image_tool](/assets/rockchip-tools/flows/programmer-image-tool-en.svg)

## programmer_image_tool : tous les exemples des deux manuels {#programmer_image_tool-all-examples-from-both-manuals}

Les deux fichiers `user_manual.pdf` accompagnent Linux 1.26 et Windows 1.28 et contiennent les mêmes quatre commandes. La section de description d'utilisation de Linux a une référence d'image locale cassée; le manuel Windows a une capture d'écran d'aide, reproduite ci-dessous en même temps que chaque exemple textuel. Les sorties sont des images programmatrices; la génération ne clignote pas une carte.

### 1. eMMC {#1-emmc}

```text
./programmer_image_tool -i update.img -t emmc
```

Génére `out_image.bin` dans le répertoire des programmes.

### 2. SPI NOR {#2-spi-nor}

```text
./programmer_image_tool -i update.img -t spinor
```

génère également `out_image.bin` dans le répertoire du programme, mais pour SPI NOR; il n'est pas interchangeable avec la sortie eMMC.

### 3. SPI NAND: bloc 256 KB, page 4 KB {#3-spi-nand-256-kb-block-4-kb-page}

```text
./programmer_image_tool -i update.img -b 256 -p 4 -t spinand -o out
```

Génére des images de partitions dans `out`. La source épeler le placeholder `partiiton_name.img`; elle désigne un nom de partition, et non une faute d'orthographe obligatoire.

### 4. NAND SLC: bloc 256 KB, page 4 KB, 256 B OOB {#4-slc-nand-256-kb-block-4-kb-page-256-b-oob}

```text
./programmer_image_tool -i update.img -b 256 -p 4 -s 256 -t slc -2 -o rockdev
```

Génére des images de partition dans `rockdev`. Le titre source indique également `2k_page`, tandis que la commande utilise `-p 4` et `-2`. Les deux sont conservés; la capture d'écran d'aide ci-dessous confirme `-2` comme données 2k par page, pas un changement à la taille physique de la page. Vérifiez la fiche technique NAND et l'aide de l'outil.

## Options complètes à partir de la capture d'écran d'aide {#complete-options-from-the-help-screenshot}

La capture d'écran source de Windows confirme que `-2` signifie 2k données dans une page, ne pas changer `-p 4` en une page physique 2 KB. Une transcription copiable suit. SYNOPSIS énumère moins d'options que les OPTIONS; cette différence de source est conservée.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/454e7646c90d/p01-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/454e7646c90d/p01-f01.webp" alt="Aide de la commande programmer_image_tool" width="894" height="422" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 1: Aide de la commande programmer_image_tool</strong></figcaption>
</figure>

```text
NAME
    programmer_image_tool - creating image for programming on flash
SYNOPSIS
    programmer_image_tool [-iotbpsvh]
DESCRIPTION
    This tool aims to convert firmware into image for programming
    From now on,it can support slc nand(rk)|spi nand|nor|emmc.
OPTIONS:
    -i    input file
    -o    output directory
    -t    storage type,range in[SLC|SPINAND|SPINOR|EMMC]
    -f    input format,range in[UPDATE|PARAMETER|IMAGE]
    -b    block size,unit KB
    -p    page size,unit KB
    -s    oob size,unit B
    -2    2k data in one page
    -1    single idblock
    -d    set idblock start sector
    -l    using page linked list
    -v    show version
```

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/47ce51e919d3/p01-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/47ce51e919d3/p01-f01.webp" alt="Options de format d'entrée et idblock" width="1026" height="526" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 2: Options de format d'entrée et de bloc idblock</strong></figcaption>
</figure>

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/programmer-image-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / 1.26 | `programmer_image_tool_v1.26_linux.tar.gz` | `ea38df34e97cd697aa53d09af06fa1ff2b0847fe2c9699c49d1890509cc5c0d0` |
| Fenêtres / 1.28 | `programmer_image_tool_v1.28.zip` | `696d07d8232a637ef59b724d0c0522e500fc9f26571c2633d96271ffce48e56f` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- user_manual.pdf
- user_manual.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Firmware_Merger: images plates RK, GPT plates et GPT compactes](/fr/articles/rockchip-tool-firmware-merger/)
- [afptool et rkImageMaker: comprendre et paqueter Rockchip update.img](/fr/articles/rockchip-tool-firmware-pack-tools/)
- [Guide d'application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs](/fr/articles/099-rockchip-storage-application/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
