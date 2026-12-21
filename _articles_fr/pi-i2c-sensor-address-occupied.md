---
title: 'Sonde I²C du Raspberry Pi sur Sige5 : adresse visible, température absente'
description: Il y a une réponse dans le bus, le conducteur a été lié et la température correcte peut être lue, ce qui constitue trois conclusions indépendantes.
excerpt: Il y a une réponse dans le bus, le conducteur a été lié et la température correcte peut être lue, ce qui constitue trois conclusions indépendantes. Lors de la migration d'une sonde Raspberry Pi, le fait d'apporter le modèle exact du capteur, les cavaliers d'adresse et le nom du pilote sur la nouvelle carte peut réduire le temps passé à deviner les défauts sur la base d'une simple adresse hexadécimale.
translation_key: pi-i2c-sensor-address-occupied
slug: pi-i2c-sensor-address-occupied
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

Lors de la migration d'une sonde Raspberry Pi, le fait d'apporter le modèle exact du capteur, les cavaliers d'adresse et le nom du pilote sur la nouvelle carte peut réduire le temps passé à deviner les défauts sur la base d'une simple adresse hexadécimale.

## Identifiez d'abord qui utilise l'appareil

Utilisez i2cdetect -l pour vérifier l'adaptateur divulgué par le système et vérifiez le câblage réel avec le manuel de la carte. L'adresse a peut-être été occupée par le pilote du noyau. Dans ce cas, vérifiez d'abord l'interface hwmon ou IIO fournie par le pilote. Pour les appareils sensibles à l'état ou sensibles, les registres spécifiés dans la fiche technique doivent être lus pour éviter une analyse aléatoire.

## D'une lecture à l'unité

Par exemple, si l'application de la couche supérieure affiche 25 000 comme 25 000°C, le problème peut résider dans la conversion des millidegrés Celsius. Vérifiez d'abord l'unité de l'attribut correspondant, puis enregistrez côte à côte la valeur d'origine, le résultat de la conversion et la température de référence. Une adresse correcte ne peut pas remplacer l’identité de l’appareil et la vérification de la portée.

## Déterminer si la réparation est efficace

Échantillonnage dans deux états de température ambiante et de température et de température, vérification du sens de changement numérique et du cycle de mise à jour. Relisez-le après une panne de courant et un redémarrage pour vous assurer que la déclaration de l'arborescence des périphériques, les paramètres d'adresse et les autorisations des applications peuvent tous être restaurés avec le système.

## Afficher les adaptateurs et les appareils enregistrés

~~~sh
i2cdetect -l
ls /sys/bus/i2c/devices/
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Configuration matérielle et système du Raspberry Pi](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Interface d'espace utilisateur I²C du noyau Linux](https://docs.kernel.org/i2c/dev-interface.html)

## Questions connexes

- [Écran SPI du Raspberry Pi sur Rockchip : pourquoi spidev ne suffit pas](/fr/articles/pi-spi-lcd-driver-binding/)
- [Reproduire sur ArmSoM les réglages matériels activés dans Radxa rsetup](/fr/articles/radxa-rsetup-overlay-equivalent/)
