---
title: 'afptool et rkImageMaker: comprendre et paqueter Rockchip update.img'
description: 'Le répertoire d''emballage rockdev combine deux tâches : afptool charge les fichiers listés par fichier de paquets, puis rkImageMaker combine cette charge utile avec un chargeur et des informations de puce.'
excerpt: 'Le répertoire d''emballage rockdev combine deux tâches : afptool charge les fichiers listés par fichier de paquets, puis rkImageMaker combine cette charge utile avec un chargeur et des informations de puce.'
translation_key: rockchip-tool-firmware-pack-tools
slug: rockchip-tool-firmware-pack-tools
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- afptool, rkImageMaker et rockdev
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![afptool, rkImageMaker et rockdev](/assets/rockchip-tools/flows/firmware-pack-tools-en.svg)

Le répertoire d'emballage rockdev combine deux tâches : `afptool` emballe les fichiers listés par `package-file`, puis `rkImageMaker` combine cette charge utile avec un chargeur et des informations de puce. Un conteneur de firmware emballé est différent d'une image disque brut.

## Préparer un arbre d'entrée cohérent {#prepare-a-coherent-input-tree}

Placez les images de partition et le chargeur assorti dans `Image/`. Supply `Image/parameter` ou `Image/parameter.txt`, et de revoir le haut niveau `package-file`. Chaque nom de fichier référencé doit exister, et sa partition prévue doit être en accord avec le paramètre. Conserver tous les composants de la même structure de carte.

## Suivez le script de la plateforme {#follow-the-platform-script}

Le script RK3588 inclus effectue ces deux étapes :

```text
./afptool -pack ./ Image/update.img
./rkImageMaker -RK3588 Image/MiniLoaderAll.bin Image/update.img update.img -os_type:androidos
```

C'est l'exemple original de RK3588, y compris `-os_type:androidos` ; ce n'est pas une recette Linux universelle. `Image/update.img` est la charge utile intermédiaire, tandis que `update.img` est le conteneur final. Exécutez à partir du répertoire rockdev attendu du script. Sélectionnez le script du SDK pour d'autres configurations SoC et OS.

## Inspecter avant distribution {#inspect-before-distribution}

Le README décrit `unpack.sh`, dont les fichiers extraits sont placés dans `output`. Utilisez un répertoire de travail séparé pour qu'une extraction plus ancienne ne puisse pas être confondue avec la nouvelle image. Comparer l'inventaire de fichiers décomptés, le chargeur, les noms de partition et les longueurs d'image avec les entrées de sortie; enregistrer la SHA-256 finale.

## Défauts d'emballage courants {#common-packaging-failures}

Les paramètres manquants et le fichier paquet sont explicitement vérifiés par le script RK3588. Un chemin ou une image inexistante plus grand que sa partition doit être corrigé au stade de l'entrée. Un drapeau de puces incorrect ne peut se faire que lorsque le programmation est clignotant, ce qui explique pourquoi l'inspection de l'identificateur de cible est importante avant la libération.

Le snapshot du répertoire Linux, macOS rockdev 2.1 et le paquet Windows RKImageMaker daté sont conservés séparément. Ils n'ont pas besoin de dévoiler les mêmes drapeaux. La construction `update.img` prouve la production de conteneurs uniquement : validez le comportement de démarrage, de stockage, de récupération et de mise à jour sur la carte prévue avant de l'utiliser en production.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/firmware-pack-tools)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / instantané du répertoire | `rockdev-linux-directory-snapshot.zip` | `06049f3eb612de5d1a3866bffe4b1d8d7dabaef4fd38b07decd79380f5af5a36` |
| macOS / 2.1 | `rockdev_v2.1_mac.zip` | `af29d720edba7a0f082f984d57adf5a09b81a8df6deebf7f158aeedabd4018e7` |
| Fenêtres / 20230109 | `RKImageMaker_20230109.zip` | `887863bb2563ba0ab9c77b846a26f47fe7774f95152d66253c4de910419591cd` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Linux_Pack_Firmware/rockdev/readme.txt; rk3588-mkupdate.sh; unpack.sh
- rockdev_v2.1_mac.zip; RKImageMaker_20230109.zip

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Firmware_Merger: images plates RK, GPT plates et GPT compactes](/fr/articles/rockchip-tool-firmware-merger/)
- [upgrade_tool téléchargement: ligne de commande Rockchip firmware workflow](/fr/articles/rockchip-tool-upgrade-tool/)
- [Product Firmware Flashing de production de puces de roche: USB, SD, programmeurs et dépannage](/fr/articles/147-rockchip-firmware-production/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
