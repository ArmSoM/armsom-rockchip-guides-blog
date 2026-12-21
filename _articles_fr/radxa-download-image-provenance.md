---
title: Assurer la traçabilité des images Radxa et ArmSoM par source, empreinte et révision
description: La scène indique "l'image Debian utilisée la dernière fois", qui manque généralement de suffisamment d'informations pour être reproduite.
excerpt: La scène indique "l'image Debian utilisée la dernière fois", qui manque généralement de suffisamment d'informations pour être reproduite. Que vous utilisiez le téléchargement officiel de Radxa ou l'image de version ArmSoM, le fichier, la source, le type de carte et les modifications ultérieures doivent être enregistrés. Les noms de fichiers et les dates ne conviennent que pour la recherche assistée.
translation_key: radxa-download-image-provenance
slug: radxa-download-image-provenance
lang: fr
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Que vous utilisiez le téléchargement officiel de Radxa ou l'image de version ArmSoM, le fichier, la source, le type de carte et les modifications ultérieures doivent être enregistrés. Les noms de fichiers et les dates ne conviennent que pour la recherche assistée.

## Conserver deux niveaux de résumés

Enregistrez d'abord la page de téléchargement, la version publiée et les informations de vérification fournies par le fabricant, puis enregistrez le SHA-256 du fichier d'archive réel. Le package compressé et l’image décompressée sont deux objets. Il faut indiquer lequel est compté. Les résumés auto-calculés peuvent identifier les changements ultérieurs, et la crédibilité de la source dépend toujours de preuves telles que le canal de publication.

## Écrivez la différence sous forme d'enregistrement incrémentiel

L'image originale, le package d'installation de l'application, la superposition au niveau de la carte et les paramètres de champ sont numérotés séparément. Si le personnel de production d'essai ajuste manuellement la stratégie de ventilateur dans le système, notez le contenu du changement et l'acceptation correspondante. Une seule copie modifiée de l'ensemble du fichier existe, ce qui rend difficile d'expliquer pourquoi la version suivante se comporte différemment.

## Pratiquer une réparation

Donnez uniquement aux collègues de maintenance le numéro d'équipement et ce tableau de versions, laissez-les trouver le système d'origine et la configuration requise, restaurez-le sur la carte de rechange et effectuez l'auto-test commercial. Pouvoir reconstituer un terminal à partir d'enregistrements est plus convaincant qu'un formulaire « entièrement rempli ».

## Générer un résumé local pour l'image en main

~~~sh
sha256sum ./board-image.img
~~~

Remplacez board-image.img par le nom de fichier réel et indiquez s'il s'agit d'un package compressé ou d'une image décompressée.

## Documentation de la carte et références

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-cm5) · [CM5 · Fiche produit](https://www.armsom.org/cm5)
- [Page de téléchargement officielle de Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/download)
- [Concevoir une carte porteuse ArmSoM CM5 : du prototype Raspberry Pi au produit](https://blog.armsom.org/fr/articles/019-cm5-carrier-production/)

## Questions connexes

- [Vérifier qu’une sauvegarde eMMC d’Orange Pi est réellement restaurable](/fr/articles/orange-pi-emmc-backup-restorability/)
- [Déployer un projet Raspberry Pi sur plusieurs ArmSoM en gardant une identité par appareil](/fr/articles/pi-golden-image-device-identity/)
