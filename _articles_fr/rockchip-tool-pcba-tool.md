---
title: 'RKPCBAOutil 1.2.1: configurer les tests fonctionnels et les contrôles d''opérateur du tableau Linux'
description: RKPCBATool combine une application hôte Windows avec des programmes de test sur la cible Linux.
excerpt: RKPCBATool combine une application hôte Windows avec des programmes de test sur la cible Linux.
translation_key: rockchip-tool-pcba-tool
slug: rockchip-tool-pcba-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil RKPCBA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil RKPCBA](/assets/rockchip-tools/flows/pcba-tool-en.svg)

## Le manuel PCBA est disponible en quatre langues {#the-pcba-manual-is-available-as-four-language-articles}

Le paquet contient les manuels RK-KF-YF-301 V1.2.0 en chinois et en anglais de 37 pages et 43 pages, qui correspondent aux sources principales de notre Linux PCBA Developer Guide. Nous réutiliserons son article technique modifiable au lieu de dupliquer les 80 mêmes pages sources. Les liens ci-dessous ouvrent le texte de l'article, pas les téléchargements PDF.

Le guide complet couvre les chemins d'installation/ADB, les éléments de test JSON, les jugements automatiques/manuels, les paramètres de redémarrage, le développement secondaire et l'emballage, l'architecture logicielle, les neuf tables de protocole, le code côté périphérique et les bases de recovery, les tests PCBA équipés d'affichage et l'installation, ADB avant, Windows 10 et le dépannage des fichiers.

[Lire le guide complet du développeur Linux PCBA](/fr/articles/197-rockchip-linux-pcba/)

- 1. Outil d'essai PCBA
- 2. Guide de conception de logiciels PCCA
- 3. Cadre de référence pour les essais de PCBA
- 4. Essai PCBA avec écran
- 5. Annexe

### Version séparée du paquet et du manuel {#separate-package-and-manual-versions}

Le paquet V1.2.1, le manuel V1.2.0 et le tableau de produits V1.7 sont des identifiants de version différents. Le chinois a enlevé l'ancienne section caméra-bouton pendant que l'anglais la conserve; le guide complet l'étiquette historique et sépare le nouveau test automatique de la caméra. RK3358, protocole TPYE/TYPE, CMD/RES et différents chemins de code restent des écarts de source traçables, non des hypothèses corrigées silencieusement.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/pcba-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Hôte Windows + cible Linux / 1.2.1 | `RKPCBATool_v1.2.1_20251226.zip` | `ec3747fa2360e8e1793920882d7ec51a4aa1087a4cfab5d3c218f677999440bc` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Rockchip_Developer_Guide_Linux_PCBA_CN.pdf
- Rockchip_Developer_Guide_Linux_PCBA_EN.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide de développement de test PCCA Linux Rockchip](/fr/articles/197-rockchip-linux-pcba/)
- [Guide de développement de l'outil de test PCBA de Rockchip](/fr/articles/252-rockchip-pcba-test-tool/)
- [RKDevInfoWriteTool: commande du numéro de série et de la fourniture MAC](/fr/articles/rockchip-tool-devinfo-write/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
