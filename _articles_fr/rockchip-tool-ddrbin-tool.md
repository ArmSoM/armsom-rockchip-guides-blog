---
title: 'rk_ddrbin_tool : Inspecter et modifier les paramètres d''initialisation DDR'
description: Le binaire DDR contrôle l'initialisation de la mémoire avant le démarrage de Linux. rk_ddrbin_tool modifie les paramètres pris en charge dans un binaire de DDR pris en charge.
excerpt: Le binaire DDR contrôle l'initialisation de la mémoire avant le démarrage de Linux. rk_ddrbin_tool modifie les paramètres pris en charge dans un binaire de DDR pris en charge.
translation_key: rockchip-tool-ddrbin-tool
slug: rockchip-tool-ddrbin-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- rk_ddrbin_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![rk_ddrbin_tool](/assets/rockchip-tools/flows/ddrbin-tool-en.svg)

Le binaire DDR contrôle l'initialisation de la mémoire avant le démarrage de Linux. `rk_ddrbin_tool` modifie les paramètres pris en charge dans un binaire de DDR pris en charge. Il ne remplace pas l'analyse de routage de la carte ni la réparation d'un chargeur arbitraire incompatible.

## Vérifiez deux versions, pas une {#check-two-versions-not-one}

La version de l'outil et la version binaire DDR sont séparées. Le guide fourni contient une matrice de support de plateforme/version; une entrée de matrice non prise en charge n'est pas rendue compatible par le renommage du fichier. Conserver le binaire original et un hachage avant de l'éditer.

## Lire, modifier, comparer {#read-modify-compare}

Le guide texte groupé donne ces exemples historiques de PX30 Python:

```text
./ddrbin_tool.py px30 ddrbin_param.txt px30_ddr_333MHz_v1.13.bin
./ddrbin_tool.py px30 -g gen_param.txt px30_ddr_333MHz_v1.15.bin
```

La première applique `ddrbin_param.txt`; la seconde exporte des valeurs avec `-g`. Ce sont des exemples textuels du guide, et non une affirmation selon laquelle chaque GUI emballé contient `ddrbin_tool.py` ou que les valeurs PX30 correspondent à une autre SoC. Utilisez l'interface réelle envoyée dans le paquet choisi. Les valeurs de paramètres vierges conservent les valeurs par défaut selon le guide texte.

Sélectionnez la puce exacte et la version binaire supportée, exportez les paramètres courants où supportés, puis modifiez un paramètre documenté dans une copie. Comparez la sortie, la taille du fichier et la configuration avant d'intégrer le résultat dans le chargeur de la carte. Conservez la version de l'outil, les hashes d'origine/sortie et le fichier de paramètres ensemble.

## Tester la chaîne de démarrage résultante {#test-the-resulting-boot-chain}

Valider l'initialisation de la mémoire, le démarrage froid/chauffeur et le plan de test de DDR sur la population correcte de la carte. Un fichier modifié accepté par l'éditeur ne prouve ni marge de timing ni stabilité. Si le tableau s'arrête avant la console série, récupérer avec le Loader de travail connu et examiner le réglage modifié plutôt que de changer à plusieurs reprises des paramètres indépendants.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/ddrbin-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / 1.01 | `rk_ddrbin_tool_V1.01.7z` | `db87698a90f620dcea6ab166af7d330dfb6f36e9b2cc9ec02dd000bf474b2212` |
| Fenêtres / 1.07.2 | `rk_ddrBin_tool_V1.07.2.zip` | `618bd996e570cb2f94b2c714e53776c3edc6bad3211e6c377be3cfd45bc48bc1` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Paquets rk_ddrbin_tool 1.01 / 1.07.2; ddrbin_tool_user_guide.txt; matrice de paramètres/version

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide du développeur Rockchip DDR : Fréquence, Capacité, Validation, Diagrammes oculaires et ECC](/fr/articles/037-rockchip-ddr/)
- [boot_merger: préparer un chargeur Rockchip sans mélanger les composants DDR et boot](/fr/articles/rockchip-tool-boot-merger/)
- [DDR_UserTool 1.41 : sélectionnez les configurations d'essai DDR pour une carte](/fr/articles/rockchip-tool-ddr-user-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
