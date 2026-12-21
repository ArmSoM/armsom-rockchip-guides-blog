---
title: Déployer un projet Raspberry Pi sur plusieurs ArmSoM en gardant une identité par appareil
description: Lors de la copie d'un prototype vers dix terminaux, l'erreur la plus cachée est que les dix terminaux peuvent être démarrés, mais ils sont affichés comme le même terminal dans la liste des équipements ou dans le système de télémaintenance.
excerpt: Lors de la copie d'un prototype vers dix terminaux, l'erreur la plus cachée est que les dix terminaux peuvent être démarrés, mais ils sont affichés comme le même terminal dans la liste des équipements ou dans le système de télémaintenance. Lors de la création d'une image de livraison pour un Raspberry Pi ou ArmSoM, commencez par distinguer les configurations partagées par le système d'exploitation et l'identité unique de chaque appareil.
translation_key: pi-golden-image-device-identity
slug: pi-golden-image-device-identity
lang: fr
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Lors de la création d'une image de livraison pour un Raspberry Pi ou ArmSoM, commencez par distinguer les configurations partagées par le système d'exploitation et l'identité unique de chaque appareil.

## Lister trois identifiants indépendants

Le système machine-id, la clé d'hôte SSH et le numéro de périphérique professionnel ont chacun leurs propres objectifs. Une maquette fonctionnelle peut les avoir générés. Traitez la première sémantique de démarrage de machine-id conformément au processus de production de l'image de version et confirmez que les clés SSH et les informations d'identification professionnelles comportent des étapes de génération ou d'émission indépendantes.

## Utiliser deux disques maîtres d'inspection physique

Écrivez la même image, démarrez-la simultanément sur le réseau de test isolé et lisez respectivement l'identification du système, l'empreinte digitale de la clé publique de l'hôte et les résultats de l'enregistrement de l'entreprise. Deux enregistrements distincts doivent apparaître sur le serveur. Après avoir redémarré l'un d'entre eux, il doit conserver son identité et ne doit pas devenir le troisième.

## Définir des règles à l'avance lors de la maintenance

Lorsque le disque système est remplacé, seule la carte de support est remplacée, ou la machine entière est remplacée, le numéro d'actif peut être traité différemment. En définissant quelles identités sont reconstruites et lesquelles sont restaurées à partir d'une configuration contrôlée, vous pouvez éviter que les remplacements après-vente déclenchent des enregistrements en double ou reprennent par erreur des équipements plus anciens.

## Documentation de la carte et références

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-cm5) · [CM5 · Fiche produit](https://www.armsom.org/cm5)
- [machine-id de systemd et initialisation miroir](https://www.freedesktop.org/software/systemd/man/latest/machine-id.html)
- [Documentation d'accès à distance Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [Instructions de configuration SSH officielles du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## Questions connexes

- [Assurer la traçabilité des images Radxa et ArmSoM par source, empreinte et révision](/fr/articles/radxa-download-image-provenance/)
- [Restaurer une passerelle FriendlyWrt sur une unité de secours : que doit contenir la sauvegarde ?](/fr/articles/nanopi-friendlywrt-restore-cold-spare/)
