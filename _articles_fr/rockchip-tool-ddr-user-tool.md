---
title: 'DDR_UserTool 1.41 : sélectionnez les configurations de test DDR pour une carte'
description: DDR_UserTool fait partie du flux de travail de mise à jour et de test de DDR. Son archive fournie contient un arbre de configuration de TestFile spécifique à la plate-forme.
excerpt: DDR_UserTool fait partie du flux de travail de mise à jour et de test de DDR. Son archive fournie contient un arbre de configuration de TestFile spécifique à la plate-forme.
translation_key: rockchip-tool-ddr-user-tool
slug: rockchip-tool-ddr-user-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- DDR_UserTool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![DDR_UserTool](/assets/rockchip-tools/flows/ddr-user-tool-en.svg)

DDR_UserTool fait partie du flux de travail de mise à jour et de test de DDR. Son archive fournie contient un arbre de configuration `TestFile` spécifique à la plate-forme. Il ne doit pas être confondu avec la sonde de bande passante ou avec le programme qui modifie les binaires d'initialisation DDR.

## Commencez par la topologie de la mémoire {#start-from-the-memory-topology}

Enregistrez le SoC exact, la génération DDR, l'organisation de puces, le nombre d'appareils, la largeur du bus, la mise en page de classement/de sélection de puce et la révision de carte. L'archive comprend des noms de configuration qui encodent les combinaisons de ces détails. La capacité de mémoire totale est insuffisante : deux configurations peuvent exposer la même capacité par un câblage différent.

## Préparer un essai contrôlé {#prepare-one-controlled-test}

1. Gardez le binaire SDK DDR original et le chargeur de travail.
2. Sélectionnez une configuration pour la plate-forme supportée et la population de mémoire réelle. Confirmez-le en utilisant le schéma et le guide SDK DDR plutôt que de choisir le nom de fichier le plus proche.
3. Copiez cette configuration dans une zone de travail du projet, en conservant une référence intacte. Documenter chaque paramètre modifié et sa raison.
4. Suivez la procédure de chargement du SDK sur une carte de développement avec un itinéraire de récupération. L'arborescence des archives ne permet pas à elle seule d'établir une commande de lancement universelle pour chaque SoC.
5. Enregistrer la sélection, la fréquence, les conditions de température, la durée et la sortie d'erreur; répéter dans les conditions de fonctionnement requises du produit.

## Interpréter les résultats avec la bonne portée {#interpret-results-with-the-right-scope}

Un contrôle de soudure/filage, un test de contrainte de fréquence et une mesure de bande passante répondent à différentes questions. Un passage dans une configuration sélectionnée ne certifie pas chaque fréquence de DDR ou chaque lot de carte. Si l'initialisation échoue avant le début d'un test, retourner à la topologie, au chargeur et au séquençage de puissance au lieu de changer plusieurs paramètres ensemble.

## Limite de documentation {#documentation-boundary}

Aucun PDF complet autonome n'a été trouvé dans ce paquet. Cet article explique la sélection de configuration et la saisie des preuves; le guide complet de DDR qui y est lié fournit la méthodologie d'essai plus large. Elle ne prétend pas que toutes les configurations de 1.41 s'appliquent aux produits ArmSoM actuels.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/ddr-user-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Fenêtres / 1.41 | `DDR_UserTool_v1.41.7z` | `f53d06ad782e9fa85f5f098572fc20bd82945886936b1df5faf6ebf6ea892416` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- DDR_UserTool_v1.41.7z: arbre de configuration de TestFile par plate-forme; guide de DDR Rockchip existant

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide du développeur Rockchip DDR : Fréquence, Capacité, Validation, Diagrammes oculaires et ECC](/fr/articles/037-rockchip-ddr/)
- [Outil de bande passante DDR : mesurez le trafic de mémoire et interprètez les compteurs Rockchip](/fr/articles/rockchip-tool-ddr-bandwidth/)
- [rk_ddrbin_tool: inspecter et modifier les paramètres d'initialisation DDR](/fr/articles/rockchip-tool-ddrbin-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
