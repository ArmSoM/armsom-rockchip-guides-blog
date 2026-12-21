---
title: Choisir un module sans fil M.2 E Key pour le Radxa ROCK 5A
description: Le connecteur peut être inséré, ce qui résout uniquement le problème de l'apparence et de la position des touches.
excerpt: Le connecteur peut être inséré, ce qui résout uniquement le problème de l'apparence et de la position des touches. Lorsque vous choisissez l'extension sans fil ROCK 5A, vous devez également vérifier les points de fixation du bus, du pilote de module, de l'antenne et du châssis réellement disposés dans l'emplacement. La même approche d'approvisionnement s'applique lors de la sélection des extensions pour ArmSoM, mais les capacités des emplacements doivent être vérifiées de manière indépendante.
translation_key: radxa-rock5a-m2-e-key-wifi
slug: radxa-rock5a-m2-e-key-wifi
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Lorsque vous choisissez l'extension sans fil ROCK 5A, vous devez également vérifier les points de fixation du bus, du pilote de module, de l'antenne et du châssis réellement disposés dans l'emplacement. La même approche d'approvisionnement s'applique lors de la sélection des extensions pour ArmSoM, mais les capacités des emplacements doivent être vérifiées de manière indépendante.

## Démonter le Wi-Fi et le Bluetooth

Les deux fonctions d'une carte combinée peuvent utiliser des bus différents. Comparez la description de l'interface de la carte mère et la fiche technique du module pour noter respectivement les connexions requises pour le Wi-Fi et le Bluetooth. Si le réseau sans fil est disponible mais que Bluetooth n'apparaît pas, vérifiez d'abord le bus et le firmware correspondant à Bluetooth au lieu d'attribuer le problème à l'intégralité de la carte endommagée.

## Utiliser les informations d'énumération pour inspecter les marchandises

Après la mise sous tension, vérifiez respectivement les listes de périphériques PCIe et USB et enregistrez l'identification du périphérique, le pilote lié et le nom du micrologiciel demandés par le noyau. S'il peut être énuméré mais ne peut pas se connecter à Internet, confirmez les paramètres de fréquence radio, la configuration de l'antenne et du réseau. Conservez séparément l’énumération des bus et les tests de réseau.

## Approvisionnement en fonction de l'environnement d'utilisation finale

Si un appareil nécessite un périphérique Bluetooth qui scanne un code-barres, il termine en fait le couplage et transmet une fois en continu tout en laissant le Wi-Fi fonctionner. Seule la combinaison de tests de débit sans fil ne permet pas de prouver que les deux fonctions peuvent être utilisées dans l'ensemble de la machine.

## Inventaire respectivement des sous-fonctions PCIe et USB

~~~sh
lspci -nnk
lsusb -t
rfkill list
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Interface clé PCIe E du Radxa ROCK 5A](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Documentation USB du noyau Linux](https://docs.kernel.org/driver-api/usb/index.html)

## Questions connexes

- [Carte réseau PCIe visible dans lspci sur Radxa, mais sans interface réseau](/fr/articles/radxa-pcie-enumerates-no-interface/)
- [Le Wi-Fi de l’Orange Pi 5B décroche dans un boîtier métallique : tester la position de l’antenne](/fr/articles/orange-pi-5b-wifi-cabinet-antenna/)
