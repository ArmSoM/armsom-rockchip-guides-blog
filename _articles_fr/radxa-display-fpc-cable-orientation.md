---
title: Dans quel sens brancher la nappe DSI Radxa ? Vérifier les contacts aux deux extrémités
description: Les câbles FPC également marqués DSI peuvent différer en termes de pas, de nombre de broches, de surface de contact et de disposition d'alimentation électrique.
excerpt: Les câbles FPC également marqués DSI peuvent différer en termes de pas, de nombre de broches, de surface de contact et de disposition d'alimentation électrique. Les cartes porteuses de la série ROCK 5 et ArmSoM ont chacune des définitions d'interface. Avant d'acheter un écran de remplacement, déduisez d'abord comment la broche 1 atteint le panneau à partir des directions de contact aux deux extrémités du connecteur et du câble.
translation_key: radxa-display-fpc-cable-orientation
slug: radxa-display-fpc-cable-orientation
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Les cartes porteuses de la série ROCK 5 et ArmSoM ont chacune des définitions d'interface. Avant d'acheter un écran de remplacement, déduisez d'abord comment la broche 1 atteint le panneau à partir des directions de contact aux deux extrémités du connecteur et du câble.

## Tracer une ligne à partir des deux extrémités du dessin

Marquez la broche 1, le côté du contact et le sens d'insertion sur le schéma du connecteur de la carte mère et de l'écran. Tracez respectivement un fil de terre, un fil d'alimentation et une paire de fils de données pour confirmer la relation correspondante réelle une fois les câbles pliés. Il est facile de se tromper simplement en jugeant si la pièce de renfort bleue est vers le haut ou vers le bas.

## Vérifier l'alimentation et le contrôle

Répertoriez la tension logique du panneau, l'alimentation du rétroéclairage, les broches d'activation et de réinitialisation à côté du canal de données. Même si les paires haute vitesse correspondent, les conflits de définition de puissance peuvent endommager le matériel. Vérifiez le circuit lorsque l'alimentation est coupée et reportez-vous aux manuels respectifs pour confirmer qu'ils sont corrects avant d'entrer dans le débogage du logiciel.

## Créer un graphique de transfert

Photographiez la direction des deux extrémités après l'assemblage et notez le modèle du câble, la longueur et le numéro de matériau de l'écran. Les instructions de maintenance indiquent « vue du côté du connecteur », ce qui peut éliminer les malentendus de perspective les plus courants lors du remplacement des câbles.

## Documentation de la carte et références

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-cm5) · [CM5 · Fiche produit](https://www.armsom.org/cm5)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [DRM KMS Multi Display Faire monter sur Rockchip RK3588 et RK3576](https://blog.armsom.org/fr/articles/007-drm-kms-multi-display/)

## Questions connexes

- [Peut-on conserver l’écran DSI d’une carte porteuse Raspberry Pi CM4 avec un ArmSoM CM5 ?](/fr/articles/pi-cm4-carrier-dsi-audit/)
- [Rédiger le cahier des charges d’une caméra CSI commune à Orange Pi et ArmSoM](/fr/articles/orange-pi-csi-sensor-purchase-list/)
