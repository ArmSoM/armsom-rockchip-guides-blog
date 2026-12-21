---
title: Reproduire sur ArmSoM les réglages matériels activés dans Radxa rsetup
description: rsetup fournit l'entrée de configuration pour Radxa OS.
excerpt: rsetup fournit l'entrée de configuration pour Radxa OS. Une feuille de transfert indiquant « vérifiez le troisième élément » est difficile à utiliser après un changement de système ou de carte. Les contrôleurs, broches, périphériques et pilotes réellement activés par les options doivent être enregistrés et mappés aux méthodes de configuration prises en charge par la carte cible.
translation_key: radxa-rsetup-overlay-equivalent
slug: radxa-rsetup-overlay-equivalent
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Une feuille de transfert indiquant « vérifiez le troisième élément » est difficile à utiliser après un changement de système ou de carte. Les contrôleurs, broches, périphériques et pilotes réellement activés par les options doivent être enregistrés et mappés aux méthodes de configuration prises en charge par la carte cible.

## Enregistrez d'abord l'état avant et après le changement

Notez la version du système d'exploitation, le type de carte, les superpositions activées et les périphériques qui apparaissent après le redémarrage. En prenant le périphérique SPI comme exemple, le bus, la sélection de puce, l'alimentation, les niveaux logiques et les interruptions sont enregistrés. Séparez les fonctions réelles de la copie du menu afin que l'objectif de la configuration puisse toujours être compris après la mise à niveau du menu.

## Reproduire une action commerciale sur la carte cible

Interrogez la configuration de multiplexage des broches et de démarrage du miroir correspondant au Sige5 et activez uniquement les périphériques requis. Prouvez d'abord la liaison du pilote et la présence du nœud de périphérique, puis testez une fonction explicite du périphérique d'origine, telle que la lecture d'un registre de modèle en lecture seule. Être capable de voir le nœud ne signifie pas que le périphérique a répondu.

## Vérifier qu'il fait toujours effet après une coupure de courant

Arrêtez-vous normalement, démarrez après une panne de courant et revérifiez l'équipement et les opérations commerciales. Enregistrez la configuration actuelle et la méthode d’annulation. De cette façon, il vous suffira de retester les fonctions réelles à l'avenir, et il n'est pas nécessaire que toutes les plates-formes fournissent le même menu de configuration.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Manuel rsetup pour Radxa OS](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [Superpositions d'arbres de périphériques pour GPIO I2C et SPI sur RK3576 et RK3588](https://blog.armsom.org/fr/articles/004-device-tree-overlays-gpio-i2c-spi/)

## Questions connexes

- [Porter les overlays du config.txt du Raspberry Pi vers Linux sur Rockchip](/fr/articles/pi-config-txt-to-rockchip-overlays/)
- [Pourquoi SPI et UART peuvent entrer en conflit sur le connecteur 40 broches Radxa](/fr/articles/radxa-header-pinmux-spi-uart-conflict/)
