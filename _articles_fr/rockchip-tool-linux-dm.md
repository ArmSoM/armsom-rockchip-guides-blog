---
title: 'Linux SecurityDM : inspecter l''emballage dm-vérity et crypted-roofs'
description: Linux SecurityDM 1.01 contient un pipeline historique mkdm.sh, une configuration, un outil d'image de démarrage et une archive de disques ram. Ses modes comprennent dmv, fde, fde-s et ramdisk.
excerpt: Linux SecurityDM 1.01 contient un pipeline historique mkdm.sh, une configuration, un outil d'image de démarrage et une archive de disques ram. Ses modes comprennent dmv, fde, fde-s et ramdisk.
translation_key: rockchip-tool-linux-dm
slug: rockchip-tool-linux-dm
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Linux SecurityDM
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Linux SecurityDM](/assets/rockchip-tools/flows/linux-dm-en.svg)

Linux SecurityDM 1.01 contient un pipeline historique `mkdm.sh`, une configuration, un outil d'image de démarrage et une archive de disques ram. Ses modes incluent `dmv`, `fde`, `fde-s` et `ramdisk`. Ces fonctions servent à différentes tâches d'intégrité/encryptage et de préparation d'images.

## Inspecter avant l'exécution {#inspect-before-execution}

Lisez le script, le contenu du disque et l'aide avant de fournir des images réelles :

```text
./mkdm.sh --help
```

Le script prend en charge `-d` pour la partition racine, `-s` pour une image système en lecture seule, noyau `-k`, ressource `-r`, configuration `-c` et mode `-m`. Les options longues incluent les chemins d'entrée/sortie, le type de système de fichiers et la taille de l'image. Sélectionnez des valeurs dans le BSP correspondant; un chemin de partition copié à partir d'un autre produit peut cibler le mauvais périphérique.

## Construire un flux de travail d'image isolé {#build-an-isolated-image-workflow}

Conservez des copies du système de fichiers, du noyau et de l'image de la ressource d'origine. Déterminer si le système de fichiers racine est en lecture seule et si une vérification d'intégrité ou un chiffrement est nécessaire. Le chemin `dmv` du script s'attend à un système de fichiers en lecture seule; les chemins d'image chiffrés ne doivent pas être considérés comme compatibles avec l'entrée du système de fichiers compressé.

L'implémentation peut utiliser des montages privilégiés, des périphériques en boucle et `dmsetup`. Exécuter les étapes de construction examinées uniquement sur un hôte de construction contrôlé; ne traitez pas cela comme un visionneur passif de documents. Le script peut imprimer les paramètres clés, de sorte que les valeurs de test et les journaux expurgés sont essentiels avant l'intégration de la production.

## Valider la dépendance de démarrage {#validate-the-boot-dependency}

La configuration du noyau, la logique de ramdisk/init, les paramètres de mappage et le système de fichiers généré doivent être d'accord. Testez d'abord le démarrage normal, la manipulation corrompue des données, la récupération et les mises à jour avec le matériel non-production. Une image de démarrage générée n'est pas la preuve que le stockage ou le chiffrement sécurisé a été activé sur une carte. Préserver les entrées complètes de la construction et les haches pour la reproductibilité.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/linux-dm)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / 1.01 | `Linux_SecurityDM_v1_01.tar.gz` | `2db8bc9618a326f624e5bc519f95ac00ec33df6db47ba82ab446367fa4de5912` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Linux_SecurityDM_v1_01.tar.gz: mkdm.sh, configuration et archive de disques ramsques imbriqués

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Linux SecurityAVB: touches, images de démarrage signées et limites de la version](/fr/articles/rockchip-tool-linux-avb/)
- [Guide de développement de démarrage sécurisé Linux Rockchip](/fr/articles/203-rockchip-linux-secure-boot/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
