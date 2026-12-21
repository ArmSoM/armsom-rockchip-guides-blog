---
title: Pourquoi SPI et UART peuvent entrer en conflit sur le connecteur 40 broches Radxa
description: Le multiplexage des broches permet au même plot de remplir plusieurs fonctions.
excerpt: Le multiplexage des broches permet au même plot de remplir plusieurs fonctions. La documentation répertoriant SPI, UART et PWM ne signifie pas que chaque ensemble de fonctions fonctionnera simultanément sur le même ensemble de broches physiques. Lors de l'évaluation de l'embase à broches ROCK 5B ou du remplacement de la carte de support par un ArmSoM, effectuez une allocation de ressources pour l'ensemble du projet.
translation_key: radxa-header-pinmux-spi-uart-conflict
slug: radxa-header-pinmux-spi-uart-conflict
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

La documentation répertoriant SPI, UART et PWM ne signifie pas que chaque ensemble de fonctions fonctionnera simultanément sur le même ensemble de broches physiques. Lors de l'évaluation de l'embase à broches ROCK 5B ou du remplacement de la carte de support par un ArmSoM, effectuez une allocation de ressources pour l'ensemble du projet.

## Réaliser une table d'occupation des broches

Remplissez une broche physique par ligne, en répertoriant l'utilisation actuelle, les fonctions alternatives et les périphériques réellement connectés. En plus des lignes de données, la sélection de puce, le contrôle de flux matériel, la réinitialisation, l'interruption et le débogage des ports série doivent également être inclus. Les broches de données des deux périphériques sont différentes et peuvent également être en concurrence pour la même sélection de puce ou la même interruption.

## Lancer la vérification par combinaison

Activez SPI seul, activez UART seul, puis activez-les en même temps et enregistrez le journal de démarrage. Si la combinaison échoue, vérifiez les liaisons du pilote entre pinctrl et les deux bus pour confirmer s'il y a un écrasement de la configuration, une occupation des broches ou des conflits électriques entre les périphériques. Ne testez pas avec deux lignes de sortie en même temps.

## Évaluer les réaffectations réalisables

Donnez la priorité à un autre ensemble de broches qui sont clairement mentionnées dans le manuel, et envisagez ensuite de modifier la sélection de la puce ou d'utiliser un contrôleur d'extension indépendant. Chaque plan nécessite un recalcul des broches, des tensions, des pilotes et des emplacements des fiches du châssis avant de décider s'il convient de modifier la carte de support.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Vérification du connecteur 40 broches pour Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/pin-40-test)
- [Superpositions d'arbres de périphériques pour GPIO I2C et SPI sur RK3576 et RK3588](https://blog.armsom.org/fr/articles/004-device-tree-overlays-gpio-i2c-spi/)

## Questions connexes

- [Faire correspondre les numéros GPIO BCM du Raspberry Pi aux broches ArmSoM](/fr/articles/pi-bcm-to-gpiochip-line/)
- [Reproduire sur ArmSoM les réglages matériels activés dans Radxa rsetup](/fr/articles/radxa-rsetup-overlay-equivalent/)
