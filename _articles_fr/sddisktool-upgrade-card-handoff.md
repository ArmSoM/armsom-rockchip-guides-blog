---
title: "SDDiskTool a terminé. Comment vérifier que la carte Rockchip a bien été mise à jour ?"
description: "Valider une microSD de mise à jour en relevant les versions avant et après, le stockage cible et le premier démarrage à froid sans la carte."
excerpt: "Valider une microSD de mise à jour en relevant les versions avant et après, le stockage cible et le premier démarrage à froid sans la carte."
translation_key: "sddisktool-upgrade-card-handoff"
slug: "sddisktool-upgrade-card-handoff"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["SDDiskTool", "Rockchip", "micrologiciel", "essais en usine"]
image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image_alt: "Préparation de la microSD et contrôle de version après retrait"
---

Le message de réussite de SDDiskTool confirme l’écriture côté PC. À la livraison, la question est de savoir quelle version tourne après retrait de la microSD et remise sous tension de la carte Rockchip. Définissez cet essai avant l’expédition, surtout si l’insertion de la microSD risque d’écraser le stockage embarqué.

![Préparation de la microSD et contrôle de version après retrait](/assets/guides-20261208/sd-upgrade-en.webp)

## Étiqueter les cartes selon leur fonction

| Mode de l’outil | Utilisation prévue | Éléments à conserver |
| --- | --- | --- |
| SD Boot | Démarrer un système compatible depuis la microSD | Identifiant de l’image et comportement attendu après retrait |
| Upgrade Firmware | Appliquer la mise à jour au stockage cible | Ancienne et nouvelle versions, signal de fin et résultat sans microSD |
| PCBA Test | Lancer l’environnement de test en usine | Version du banc, essais effectués et résultats |

Consultez le guide de la carte et du BSP pour vérifier le mode pris en charge. Conservez la version de l’outil, le nom complet de l’image et l’empreinte fournie. Si tous les fichiers s’appellent `update.img`, comparez l’empreinte publiée à celle donnée sous Windows par `Get-FileHash -Algorithm SHA256 .\update.img`. [Répertoire SDDiskTool d’ArmSoM](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/sd-disk-tool) · [Modes de SDDiskTool](/fr/articles/rockchip-tool-sd-disk-tool/)

## Choisir un identifiant différent dans les deux versions

Utilisez une carte de test dont le contenu peut être effacé. Notez sa révision, la version installée, les données à préserver et la procédure de récupération. Sous Android, `adb shell getprop ro.build.fingerprint` convient si les versions ont des empreintes distinctes. Sous Linux, si `/etc/os-release` est identique, relevez l’identifiant de livraison du produit ou la version d’un paquet connu. Le logo de démarrage peut rester inchangé.

## Consigner trois étapes

1. Avant l’insertion, relever l’ancienne version, brancher la console série et sauvegarder les données de test à conserver.
2. Pendant la mise à jour, noter le support écrit et le signal de fin prévu par le manuel. Maintenir l’alimentation jusqu’à la fin de l’écriture.
3. Arrêter la carte selon la procédure, retirer la microSD, démarrer à froid et relire la version. Essayer une fonction propre à la nouvelle version et vérifier les réglages à conserver.

Si la nouvelle version apparaît uniquement avec la microSD, comparez le mode choisi au journal de démarrage et au support réellement écrit. Si le premier démarrage sans carte échoue, conservez ce premier journal avant de recréer la microSD : il peut révéler un problème de partitionnement ou d’ordre de démarrage.
