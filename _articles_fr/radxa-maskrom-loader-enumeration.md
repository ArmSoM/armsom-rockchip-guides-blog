---
title: 'Radxa ROCK 5B ne démarre pas sur SD : distinguer les modes Maskrom et Loader'
description: Le mode de récupération est utilisé pour la communication entre l'hôte et la chaîne de démarrage.
excerpt: Le mode de récupération est utilisé pour la communication entre l'hôte et la chaîne de démarrage. Maskrom et Loader sont à des étapes différentes, et l'état dans l'outil hôte est plus critique que "le voyant de la carte est allumé". Lorsque vous utilisez votre propre ROCK 5B, enregistrez la situation actuelle et les données que vous souhaitez conserver avant de choisir le processus de récupération officiel.
translation_key: radxa-maskrom-loader-enumeration
slug: radxa-maskrom-loader-enumeration
lang: fr
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Maskrom et Loader sont à des étapes différentes, et l'état dans l'outil hôte est plus critique que "le voyant de la carte est allumé". Lorsque vous utilisez votre propre ROCK 5B, enregistrez la situation actuelle et les données que vous souhaitez conserver avant de choisir le processus de récupération officiel.

## Effectuez d'abord la reconnaissance en lecture seule

Conformément au manuel de la carte, confirmez le port de données, les lignes pouvant transmettre des données, la séquence d'alimentation et les boutons correspondants. Observez la liste des périphériques hôtes et l'état signalé par les outils officiels, et ne vous précipitez pas pour écrire du stockage. Si l'hôte ne voit pas du tout le périphérique, vérifiez d'abord le port, le câble, la séquence de connexion et le pilote hôte.

## Utiliser l'observation pour distinguer l'étape suivante

L'hôte a reconnu le chargeur, ce qui signifie généralement qu'il existe un chargeur communicable. Entrer dans Maskrom signifie être à un stade plus précoce et vous devez utiliser des composants de chargement qui correspondent à la puce et à la carte cibles. Les supports de récupération et les supports professionnels à conserver doivent être clairement distingués avant utilisation.

## Laisser une base de jugement au poste de travail

Enregistrez la sérigraphie sur la carte, les photos du port de données utilisé, la version de l'outil hôte et l'état d'identification. Conservez la même feuille d'enregistrement pour les autres appareils Rockchip et utilisez les instructions officielles de chaque carte pour les méthodes de saisie et les fichiers afin d'éviter de solidifier les opérations de débogage dans une séquence de touches universelle.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Instructions officielles de récupération de Maskrom Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/low-level-dev/install-os/rkdevtool_maskrom)
- [Micrologiciel et outils de démarrage Rockchip](https://github.com/rockchip-linux/rkbin)

## Questions connexes

- [Rockchip bloqué sur le logo : repérer l’étape en cause dans la trace série](/fr/articles/rockchip-bootchain-stage-evidence/)
- [Console série Radxa illisible : vérifier le débit, les niveaux et la console choisie](/fr/articles/radxa-debug-uart-garbled-text/)
