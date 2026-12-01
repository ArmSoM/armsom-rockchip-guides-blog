---
title: 'BoardProofTool 1.01: téléchargement, traitement des identifiants CPU et liste de contrôle d''intégration'
description: BoardProofTool est fourni sous forme de paquet Windows avec ProofDll.dll, RKUpgrade_DLL.dll et Qt dépendances. Sa note de révision corrige explicitement la suppression du dernier octet CPU ID.
excerpt: BoardProofTool est fourni sous forme de paquet Windows avec ProofDll.dll, RKUpgrade_DLL.dll et Qt dépendances. Sa note de révision corrige explicitement la suppression du dernier octet CPU ID.
translation_key: rockchip-tool-board-proof
slug: rockchip-tool-board-proof
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil de gestion
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil de gestion](/assets/rockchip-tools/flows/board-proof-en.svg)

BoardProofTool est fourni sous forme de paquet Windows avec des dépendances `ProofDll.dll`, `RKUpgrade_DLL.dll` et Qt. Sa note de révision corrige explicitement la suppression du dernier octet CPU ID. Ce détail est important lors de l'utilisation de l'identité de l'appareil, mais les fichiers fournis ne contiennent pas de PDF complet définissant l'algorithme de protection ou le protocole de fourniture.

## Conserver le colis intact {#keep-the-package-intact}

Extraire tous les fichiers, y compris `platforms/qwindows.dll`; copier seulement l'exécutable peut causer une erreur de connexion Qt plate-forme. `config.json` spécifie `DLL=ProofDll.dll` et permet la logarithme. Son `APP_VERSION` reste `v1.0` alors que l'archive/révision est 1.01; gardez les deux faits plutôt que de réécrire silencieusement la configuration en amont.

## Établir une référence d'identité {#establish-an-identity-reference}

Avant toute intégration orientée vers l'écriture, obtenir l'identificateur de l'appareil en utilisant la procédure de lecture documentée de la carte SDK. Consigner la longueur et la représentation de l'octet complet, y compris les zéros de tête et le octet final. Comparez-le avec le résultat de l'outil sur un échantillon désigné. Un ID CPU tronqué peut invalider un enregistrement par ailleurs plausible; un ID n'est pas automatiquement un numéro de série ou une clé secrète.

## Définir le contrat d'intégration manquant {#define-the-missing-integration-contract}

Pour le déploiement réel, obtenir les instructions BSP correspondantes pour les entrées, le format de sortie, les SoCs pris en charge, le mode de communication cible et le sens du succès. Décidez si l'opération ne dérive qu'un fichier hôte ou modifie l'état du périphérique. Ces points ne sont pas établis par le nom du fichier ou la note de révision en deux lignes, donc ce guide n'invente pas un workflow de course.

## Compte rendu d'acceptation {#acceptance-record}

Gardez le paquet hash, version DLL, révision du tableau, SDK, comparaison complète d'identificateur et la sortie attendue. Entreposez les journaux en privé s'ils contiennent des identifiants d'appareil. Cet article fournit les faits vérifiés du paquet et les étapes de préparation; la procédure d'écriture spécifique au conseil reste à fournir et à valider.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/board-proof)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Windows / 1.01 | `BoardProofTool_v1.01_20240823_02.zip` | `72c732d7c91ba7742c4c36d2a549171f9289d820c3d50aad468e38cdd7806029` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- BoardProofTool_v1.01_20240823_02.zip: config.json, revision.log et inventaire exécutable/dependency

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [RKDevInfoWriteTool: commande du numéro de série et de la fourniture MAC](/fr/articles/rockchip-tool-devinfo-write/)
- [EfuseTool 1.42 : préparer une station de ravitaillement sécurisée de démarrage traçable](/fr/articles/rockchip-tool-efuse-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
