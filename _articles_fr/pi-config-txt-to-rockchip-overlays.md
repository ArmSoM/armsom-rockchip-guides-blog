---
title: Porter les overlays du config.txt du Raspberry Pi vers Linux sur Rockchip
description: Dans le projet original, l'ajout d'une ligne à config.txt peut utiliser le port série.
excerpt: Dans le projet original, l'ajout d'une ligne à config.txt peut utiliser le port série. Après le passage à Rockchip, ce qui mérite le plus d'être économisé est l'intention matérielle exprimée par cette ligne de configuration. Déterminez d’abord à quel groupe de broches le périphérique est connecté, quels contrôleurs et paramètres électriques sont requis, puis vérifiez l’entrée de l’arborescence du dispositif de chargement d’image cible.
translation_key: pi-config-txt-to-rockchip-overlays
slug: pi-config-txt-to-rockchip-overlays
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Après le passage à Rockchip, ce qui mérite le plus d'être économisé est l'intention matérielle exprimée par cette ligne de configuration. Déterminez d’abord à quel groupe de broches le périphérique est connecté, quels contrôleurs et paramètres électriques sont requis, puis vérifiez l’entrée de l’arborescence du dispositif de chargement d’image cible.

## Démontez une configuration de port série pour voir

Notez les broches physiques utilisées du côté du Raspberry Pi, le débit en bauds et si RTS/CTS est requis. Consultez la table des broches Sige5 pour trouver l'UART cible et vérifiez si le même ensemble de broches est occupé par la console de débogage ou d'autres périphériques. Les noms de superposition du Raspberry Pi n'ont de sens que dans les arborescences correspondantes du micrologiciel et des périphériques de base.

## Vérifier les résultats d'exécution

Enregistrez la configuration de démarrage avant modification, et vérifiez le port série et le journal de démarrage reconnus par le noyau après le redémarrage. Une fois le nœud de l'appareil affiché, utilisez un adaptateur de port série USB avec correspondance de niveau pour envoyer un court morceau de texte connu afin de vérifier les sens d'envoi et de réception. La sortie du journal à elle seule ne prouve pas que les deux sens sont normaux.

## Limiter les différences à la configuration au niveau de la carte

L'application lit le nom du périphérique du port série à partir du fichier de configuration, permettant aux deux cartes de partager l'analyse des messages et la logique métier. Un tableau correspondant des ports, des broches et des superpositions est conservé à la livraison. Il vous suffit de vérifier ce calque après avoir modifié l'image.

## Vérifiez le type de carte de l'arborescence des périphériques après le redémarrage

~~~sh
tr -d '\0' < /proc/device-tree/model
printf '\n'
cat /proc/cmdline
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Configuration matérielle et système du Raspberry Pi](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Superpositions d'arbres de périphériques pour GPIO I2C et SPI sur RK3576 et RK3588](https://blog.armsom.org/fr/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Référence config.txt pour Raspberry Pi](https://www.raspberrypi.com/documentation/computers/config_txt.html)

## Questions connexes

- [Reproduire sur ArmSoM les réglages matériels activés dans Radxa rsetup](/fr/articles/radxa-rsetup-overlay-equivalent/)
- [Pourquoi SPI et UART peuvent entrer en conflit sur le connecteur 40 broches Radxa](/fr/articles/radxa-header-pinmux-spi-uart-conflict/)
