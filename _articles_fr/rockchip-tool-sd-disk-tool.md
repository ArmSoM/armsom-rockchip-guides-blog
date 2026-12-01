---
title: 'SDDiskTool 1.78: distinguer le démarrage, la mise à jour et les médias PCBA'
description: SDDiskTool crée des supports amovibles Rockchip pour différentes finalités. Son interface offre la mise à niveau du Firmware, PCBA Test et SD Boot.
excerpt: SDDiskTool crée des supports amovibles Rockchip pour différentes finalités. Son interface offre la mise à niveau du Firmware, PCBA Test et SD Boot.
translation_key: rockchip-tool-sd-disk-tool
slug: rockchip-tool-sd-disk-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil SDDisk
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil SDDisk](/assets/rockchip-tools/flows/sd-disk-tool-en.svg)

SDDiskTool crée des supports amovibles Rockchip pour différentes finalités. Son interface offre la mise à niveau du Firmware, PCBA Test et SD Boot. Ces derniers ne sont pas équivalents à l'écriture d'une image de disque de distribution Linux arbitraire.

## Sélectionnez le résultat escompté {#select-the-intended-result}

SD Boot prépare les médias utilisés pour démarrer une image prise en charge. Les supports de mise à niveau peuvent exécuter un chemin de mise à jour du firmware qui écrit le stockage du tableau. Les médias PCBA appartiennent à un flux de travail de test. Vérifier ce que le chargeur d'amorçage de la cible fera avant d'insérer une carte préparée; créer la carte et mettre à jour la carte sont des étapes distinctes.

## Séquence de préparation {#preparation-sequence}

1. Utilisez une carte amovible dont le contenu peut être effacé. Identifiez-le par capacité et identité de l'appareil, et pas seulement par lettre d'entraînement.
2. Dans l'outil, sélectionnez le disque amovible, le mode de fonction et le firmware correspondant dans cet ordre, comme le décrivent les étiquettes d'interface.
3. Fournir tous les fichiers SDK requis. Le paquet signale des erreurs explicites pour `SDBoot.bin` manquant et `sd_boot_config.config` manquant.
4. Revoir la cible avant Créer ; la confirmation source indique que les données sur le disque sélectionné seront perdues.
5. Après le succès, éjectez en toute sécurité et suivez la priorité de démarrage documentée du conseil et la séquence de démarrage.

## Dépannage et restauration {#troubleshooting-and-restore}

Aucun disque amovible, incapacité de verrouiller/démonter le volume, manque de micrologiciel et défaillances de formatage sont des étapes distinctes. Fermer les applications en maintenant le volume et confirmer l'appareil sélectionné avant de réessayer. La restauration est également destructrice pour la carte; elle ne permet pas de récupérer les données antérieures du conseil.

## Version et acceptation {#version-and-acceptance}

Les notes 1.78 corrigent une erreur d'accès à l'adresse lors de l'écriture de sauvegarde GPT. Les notes antérieures adresse croissance partitions et la gestion de firmware grand. Ne pas déduire la compatibilité universelle de ces corrections. Vérifier le résultat de démarrage/mise à jour prévu et préserver une méthode de récupération connue-bonne. Une carte créée avec succès ne prouve pas que le firmware fourni correspond à une carte ArmSoM particulière.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/sd-disk-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Fenêtres / 1.78 | `SDDiskTool_v1.78.zip` | `4b4a8349c102b2b791ce2ae6f179c94aa81962e788df7232b603e9bb76549d08` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- SDDiskTool_v1.78.zip: English.ini et revision.txt; guide de démarrage de carte SD Rockchip

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Boot de carte SD Rockchip: Mise à jour, démarrage, réparation et guide BCB](/fr/articles/087-rockchip-sd-card-boot/)
- [RKDevTool télécharger et workflow: Chargeur, partitions et update.img](/fr/articles/rockchip-tool-rkdevtool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
