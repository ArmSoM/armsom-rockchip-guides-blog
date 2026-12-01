---
title: 'boot_merger: préparer un chargeur Rockchip sans mélanger les composants DDR et boot'
description: 'boot_merger charge les composants de démarrage précoce dans un chargeur. Il appartient avant le firmware clignotant dans le flux de travail: générer un Loader ne se fait pas écrire une carte.'
excerpt: 'boot_merger charge les composants de démarrage précoce dans un chargeur. Il appartient avant le firmware clignotant dans le flux de travail: générer un Loader ne se fait pas écrire une carte.'
translation_key: rockchip-tool-boot-merger
slug: rockchip-tool-boot-merger
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- boot_merger
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![boot_merger](/assets/rockchip-tools/flows/boot-merger-en.svg)

`boot_merger` charge les composants de démarrage précoce dans un chargeur. Il appartient avant le firmware clignotant dans le flux de travail: générer un Loader ne se fait pas écrire une carte. Les paquets fournis contiennent les notes exécutables et de révision, pas un manuel d'utilisation autonome complet.

## Les entrées proviennent d'une seule carte SDK {#inputs-come-from-one-board-sdk}

Un chargeur peut combiner l'initialisation DDR, un composant de téléchargement USB et le code d'amorçage. La configuration RK3588 de Rockchip dans le dépôt officiel `rkbin` illustre les `[CODE471_OPTION]`, `[CODE472_OPTION]`, `[LOADER_OPTION]` et `[OUTPUT]`; `FlashData` et `FlashBoot` pointent vers différents composants. Préservez la configuration fournie avec le SDK de la carte plutôt que de rassembler des fichiers uniquement parce que leurs noms contiennent le même SoC.

## Une procédure d'emballage contrôlée {#a-controlled-packaging-procedure}

1. Identifier la révision du tableau, le type de mémoire et la capacité, SoC et le stockage prévu. Sauvegardez le Loader de travail avant de changer quoi que ce soit.
2. Copiez la configuration complète du chargeur SDK et les binaires référencés dans un répertoire de construction isolé. Résoudre les chemins relatifs du répertoire de travail prévu.
3. Sélectionnez le paquet hôte et l'invocation documentée SDK. Les notes Linux de la collection atteignent 1.35; macOS est étiqueté 1.3 et Windows 1.32. Ils ne sont pas un ensemble de libération synchronisé.
4. Confirmer le chemin de sortie, la taille du fichier, le hash et l'état de retour. Conserver la configuration d'entrée et chaque version binaire d'entrée en même temps que le résultat.
5. Valider sur un conseil de développement récupérable en utilisant sa procédure documentée. Distinguer un téléchargement RAM de l'écriture IDBlock au stockage.

## Pourquoi les détails de la version comptent-ils? {#why-version-details-matter}

Les notes Linux décrivent les modifications d'alignement IDBlock, les interleaving 2K et les options liées à CRC. Ces effets sur le format de démarrage, pas seulement le nom du fichier. Ne portez pas un drapeau de format dans un autre BSP sans confirmer les exigences correspondantes de démarrage ROM/Loader.

## Triage de défaillance {#failure-triage}

Les fichiers manquants indiquent des problèmes de chemin/configuration; un fichier généré qui échoue l'initialisation DDR appelle à la vérification des entrées spécifiques à la mémoire. Une sortie réussie d'emballage ne prouve pas que le chargeur peut initialiser la cible. Gardez le Loader connu et un itinéraire de récupération. Cet article fournit un workflow de préparation et de validation; il n'invente pas les drapeaux de commande absents du manuel fourni.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/boot-merger)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Notes de version Linux / 1.35 | `boot_merger-linux-directory-snapshot.zip` | `185fb0b12c95317f70a683919f36486153e7219a60c30bd3c9ef0a5019783bbb` |
| macOS / 1.3 | `boot_merger_v1.3_mac.zip` | `c9427f5e6448c610dae2e450ad1e245d03c39fd36756bbb02b78f20a0228f64f` |
| Windows / 1.32 | `boot_merger_v1.32.zip` | `00e12d8683c73c62df0d10102d284407721ab90310d10da23e8e090cdac124f9` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- boot_merger Linux revison.log à 1.35; macOS 1.3 et Windows 1.32 notes de paquets
- [https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3588MINIALL.ini](https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3588MINIALL.ini)

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [rk_ddrbin_tool: inspecter et modifier les paramètres d'initialisation DDR](/fr/articles/rockchip-tool-ddrbin-tool/)
- [RKDevTool télécharger et workflow: Chargeur, partitions et update.img](/fr/articles/rockchip-tool-rkdevtool/)
- [afptool et rkImageMaker: comprendre et paqueter Rockchip update.img](/fr/articles/rockchip-tool-firmware-pack-tools/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
