---
title: Faire correspondre les numéros GPIO BCM du Raspberry Pi aux broches ArmSoM
description: « Bouton connecté au GPIO17 » peut faire référence au numéro BCM dans le projet Raspberry Pi, mais peut être vu comme la broche 17 de l'en-tête de broche sur le schéma de câblage.
excerpt: « Bouton connecté au GPIO17 » peut faire référence au numéro BCM dans le projet Raspberry Pi, mais peut être vu comme la broche 17 de l'en-tête de broche sur le schéma de câblage. Lors de la transplantation sur plusieurs cartes, écrivez d'abord le câblage d'origine sous forme de broches physiques et de noms de signaux, puis vérifiez le contrôleur et le décalage de ligne de la nouvelle carte. Sinon, même si le logiciel peut fonctionner, il peut fonctionner sur une autre ligne.
translation_key: pi-bcm-to-gpiochip-line
slug: pi-bcm-to-gpiochip-line
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors de la transplantation sur plusieurs cartes, écrivez d'abord le câblage d'origine sous forme de broches physiques et de noms de signaux, puis vérifiez le contrôleur et le décalage de ligne de la nouvelle carte. Sinon, même si le logiciel peut fonctionner, il peut fonctionner sur une autre ligne.

## Utiliser le signal d'entrée pour effectuer la première vérification

Sélectionnez une broche d'entrée commune dont le document confirme qu'elle est disponible, et vérifiez la tension logique, le fil de terre, ainsi que les pull-up et pull-down. Utilisez d'abord gpioinfo pour afficher l'étiquette du contrôleur, les informations sur l'occupant et la rangée, puis lisez l'état du bouton en fonction de la version de libgpiod installée sur le système. N'utilisez jamais de sorties exploratoires pour trouver des broches.

## Utiliser deux lectures pour identifier le niveau efficace

Enregistrez les niveaux lorsque le bouton est relâché et enfoncé respectivement. En supposant que relâché soit 1 et appuyé soit 0, l'activité basse doit être marquée dans la configuration de l'application. Si les deux temps sont 1, vérifiez d'abord le circuit, le multiplexage des broches et la résistance, puis ajustez le déclenchement sur front du programme.

## Permettre au personnel de maintenance de reproduire

Placez l'orientation de la fiche, les broches physiques, les étiquettes du contrôleur GPIO, les décalages de rangée et les niveaux valides dans la table de câblage. Après la mise à niveau du noyau, reconfirmez la séquence d'énumération conformément à l'étiquette pour éviter d'écrire le numéro de série gpiochip dans le programme.

## Vérifiez la version de l'outil GPIO et l'occupation des broches

~~~sh
gpiodetect
gpioinfo --version
gpioinfo --help
~~~

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Matériel Raspberry Pi et documentation GPIO](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Superpositions d'arbres de périphériques pour GPIO I2C et SPI sur RK3576 et RK3588](https://blog.armsom.org/fr/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Fichier source officiel du document GPIO du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## Questions connexes

- [Un HAT 40 broches pour Raspberry Pi tient-il sur ArmSoM ? Quatre mesures à prendre](/fr/articles/pi-hat-standoff-pin-clearance/)
- [Pourquoi SPI et UART peuvent entrer en conflit sur le connecteur 40 broches Radxa](/fr/articles/radxa-header-pinmux-spi-uart-conflict/)
