---
title: Un HAT 40 broches pour Raspberry Pi tient-il sur ArmSoM ? Quatre mesures à prendre
description: Si vous disposez déjà d'un HAT relais, audio ou petit écran, et que vous souhaitez le déplacer vers un nouvel ordinateur monocarte, vous devez d'abord séparer les problèmes mécaniques et électriques.
excerpt: Si vous disposez déjà d'un HAT relais, audio ou petit écran, et que vous souhaitez le déplacer vers un nouvel ordinateur monocarte, vous devez d'abord séparer les problèmes mécaniques et électriques. Le connecteur à 40 broches semble similaire, ce qui signifie simplement qu'il vaut la peine d'être vérifié. En comparant les dessins du Raspberry Pi et de la carte cible, la vérification réelle peut commencer par une vue de dessus imprimée à l'échelle.
translation_key: pi-hat-standoff-pin-clearance
slug: pi-hat-standoff-pin-clearance
lang: fr
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Le connecteur à 40 broches semble similaire, ce qui signifie simplement qu'il vaut la peine d'être vérifié. En comparant les dessins du Raspberry Pi et de la carte cible, la vérification réelle peut commencer par une vue de dessus imprimée à l'échelle.

## Mesurer l'espace après l'installation

Marquez la première broche du connecteur à broches, le trou de fixation, la coque du port USB ou réseau la plus haute et l'emplacement des joints de soudure au bas de la carte d'extension. Mesurez le jeu après avoir installé la colonne d'isolation. S'il y a un bouclier métallique ou un radiateur entre les planches, faites attention à ce que les extrémités de soudure soient pressées lors du serrage.

## Utilisez le nom du signal pour vérifier la broche

Vérification des éléments 5 V, 3,3 V, masse, I²C, SPI et interruptions. Pour les HAT dotés d'alimentations indépendantes, une confirmation particulière doit être effectuée sur la conception lorsque deux alimentations sont connectées en même temps. Vérifiez ensuite si le périphérique activé par la superposition Raspberry Pi d'origine dispose d'un pilote dans l'image cible.

## Rédiger une conclusion qui peut être achetée

L'enregistrement "peut être installé directement", "doit étendre l'en-tête de broche ou transférer", "doit modifier la carte" et les raisons correspondantes. Une fois la machine qualifiée, des tests de mise sous tension et opérationnels peuvent être effectués, ce qui permet d'économiser du temps et du temps consacré à la transplantation de logiciels pour un HAT qui ne peut pas être installé à l'origine.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Matériel Raspberry Pi et documentation GPIO](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Superpositions d'arbres de périphériques pour GPIO I2C et SPI sur RK3576 et RK3588](https://blog.armsom.org/fr/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Fichier source officiel du document GPIO du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## Questions connexes

- [Dans quel sens brancher la nappe DSI Radxa ? Vérifier les contacts aux deux extrémités](/fr/articles/radxa-display-fpc-cable-orientation/)
- [Pourquoi un dissipateur compatible Orange Pi peut toucher le SSD une fois le boîtier fermé](/fr/articles/orange-pi-heatsink-case-clearance/)
