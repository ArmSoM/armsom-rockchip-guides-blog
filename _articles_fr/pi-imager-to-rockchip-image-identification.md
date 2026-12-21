---
title: Passer de Raspberry Pi Imager à une carte Rockchip et choisir la bonne image
description: Le programme d'écriture de carte affiche un succès, ce qui prouve uniquement que les octets spécifiés ont été écrits sur le support.
excerpt: Le programme d'écriture de carte affiche un succès, ce qui prouve uniquement que les octets spécifiés ont été écrits sur le support. Lors du passage de Raspberry Pi à Sige5, la première chose à confirmer est à quelle carte le fichier est destiné, quel support de démarrage est préparé et quelle méthode d'écriture est spécifiée dans les notes de version. Cette vérification peut éviter de confondre l'échec de démarrage avec une carte SD endommagée.
translation_key: pi-imager-to-rockchip-image-identification
slug: pi-imager-to-rockchip-image-identification
lang: fr
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Lors du passage de Raspberry Pi à Sige5, la première chose à confirmer est à quelle carte le fichier est destiné, quel support de démarrage est préparé et quelle méthode d'écriture est spécifiée dans les notes de version. Cette vérification peut éviter de confondre l'échec de démarrage avec une carte SD endommagée.

## Distinguer deux types de livrables

L'image disque de la carte entière présente généralement la disposition des partitions décrite, et le package de mise à niveau du fabricant peut nécessiter des outils spéciaux pour l'analyser. La même extension ne suffit pas à distinguer les deux. Ouvrez les notes de version pour vérifier le nom du fichier, le modèle de carte et le support. Notez la valeur de vérification du fichier source avant de décompresser ou d'écrire.

## Laisser une référence pour le premier démarrage

Conservez la carte Raspberry Pi d'origine et utilisez des cartes vides pour créer un système de carte cible. Lors de la première mise sous tension, connectez uniquement les périphériques nécessaires et enregistrez le premier message valide qui apparaît sur le port série ou l'écran. S'il existe déjà un journal du noyau, l'étape suivante devrait consister à vérifier le système de fichiers racine et les services au lieu de réécrire l'image à partir de zéro.

## Archiver une carte de récupération

Après succès, écrivez la source de l'image, la valeur de vérification, le support de démarrage et la version de la carte qui peuvent être connectés ensemble. Les configurations d'applications sont migrées de manière sélective à partir des systèmes existants. De cette manière, lorsque le prochain lot de périphériques utilisera des capacités de stockage différentes, ils pourront toujours être vérifiés à partir d'une base de référence de démarrage connue.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Guide d'installation du système Raspberry Pi](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [ArmSoM × Armbian : du choix de l’image à votre premier projet Linux](https://blog.armsom.org/fr/articles/armsom-armbian-getting-started/)
- [Fichier source du document d'installation officiel du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/getting-started/install.adoc)

## Questions connexes

- [Rockchip bloqué sur le logo : repérer l’étape en cause dans la trace série](/fr/articles/rockchip-bootchain-stage-evidence/)
- [Vérifier qu’une sauvegarde eMMC d’Orange Pi est réellement restaurable](/fr/articles/orange-pi-emmc-backup-restorability/)
