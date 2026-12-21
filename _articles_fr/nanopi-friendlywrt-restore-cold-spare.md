---
title: 'Restaurer une passerelle FriendlyWrt sur une unité de secours : que doit contenir la sauvegarde ?'
description: Un package de configuration compressé peut être capable de restaurer les règles de routage, mais il peut ne pas contenir les plug-ins, les certificats privés ou les fichiers spécifiques au périphérique initialement installés.
excerpt: Un package de configuration compressé peut être capable de restaurer les règles de routage, mais il peut ne pas contenir les plug-ins, les certificats privés ou les fichiers spécifiques au périphérique initialement installés. Lors de la préparation d'une machine de sauvegarde NanoPi, vous devez définir quelles fonctionnalités commerciales seront restaurées, puis vérifier que la version, le package et la configuration du système correspondants sont disponibles.
translation_key: nanopi-friendlywrt-restore-cold-spare
slug: nanopi-friendlywrt-restore-cold-spare
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Lors de la préparation d'une machine de sauvegarde NanoPi, vous devez définir quelles fonctionnalités commerciales seront restaurées, puis vérifier que la version, le package et la configuration du système correspondants sont disponibles.

## Inventaire à partir de trois types de matériaux

La première catégorie est une image amorçable du facteur de forme exact, la deuxième catégorie est le package d'installation et la configuration, et la troisième catégorie est le stockage contrôlé des informations d'identification et de l'identité du périphérique. Découvrez quels fichiers sont réellement inclus dans l'outil de sauvegarde et vérifiez que les packages correspondants sont disponibles dans l'environnement de récupération. Différents types de cartes ou versions majeures doivent être vérifiés séparément.

## Pratique sur des postes de travail hors ligne

Utilisez la machine de sauvegarde et le commutateur d'isolation pour terminer la récupération et accédez à un client de test conformément au schéma du port physique. Vérifiez l’acquisition d’adresses, la résolution, le routage et les services commerciaux en séquence. Non seulement le certificat privé doit exister, mais la période de validité et l'heure de l'appareil doivent également être confirmées pour être correctes.

## Mesurer la véritable fenêtre de récupération

Le délai commence à partir de l'obtention de la machine de secours vierge jusqu'à ce que le client professionnel termine la première demande réussie. Enregistrez les étapes les plus chronophages, le fil requis et qui doit fournir les informations. Lorsque le temps de récupération dépasse la fenêtre de temps d'arrêt autorisée, vous pouvez provisionner la mise en miroir ou préparer une machine de secours vérifiée à l'avance.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Sauvegarde et récupération OpenWrt](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [Construction de FriendlyWrt et sortie de FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt sysupgrade et implémentation de sauvegarde](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## Questions connexes

- [Migrer les réglages FriendlyWrt d’un NanoPi vers une nouvelle passerelle](/fr/articles/friendlywrt-cross-device-config-migration/)
- [Assurer la traçabilité des images Radxa et ArmSoM par source, empreinte et révision](/fr/articles/radxa-download-image-provenance/)
