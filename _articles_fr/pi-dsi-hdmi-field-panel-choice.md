---
title: 'Terminal tactile Raspberry Pi : écran DSI ou HDMI avec tactile USB ?'
description: Un terminal libre-service avec des changements de panneau fréquents et un produit intégré avec un matériau d'écran fixe depuis de nombreuses années ont des exigences d'interface différentes.
excerpt: Un terminal libre-service avec des changements de panneau fréquents et un produit intégré avec un matériau d'écran fixe depuis de nombreuses années ont des exigences d'interface différentes. Lors de la conception d'une carte support Raspberry Pi ou ArmSoM CM5, en plus du prix unitaire du panneau, vous devez également calculer l'adaptation du pilote, le raccordement tactile, l'espace du faisceau de câbles et le temps de remplacement sur site.
translation_key: pi-dsi-hdmi-field-panel-choice
slug: pi-dsi-hdmi-field-panel-choice
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Lors de la conception d'une carte support Raspberry Pi ou ArmSoM CM5, en plus du prix unitaire du panneau, vous devez également calculer l'adaptation du pilote, le raccordement tactile, l'espace du faisceau de câbles et le temps de remplacement sur site.

## Demandez d'abord comment remplacer l'écran s'il est cassé.

L'affichage HDMI et le toucher USB séparent généralement l'image et le toucher en deux liens clairs. Lors du remplacement, la synchronisation, l'alimentation électrique et le protocole tactile de l'écran doivent encore être confirmés. DSI peut réduire l'utilisation des connecteurs externes, mais les commandes du panneau, les canaux et le brochage des connecteurs doivent être vérifiés. Dessinez les deux ensembles de plans dans le diagramme en coupe transversale du boîtier.

## Simuler un changement de sens d'installation

Sélectionnez la même image de test avec quatre numéros de coin et vérifiez respectivement la rotation de l'écran et du toucher. Si l'écran est tourné verticalement et que l'écran tactile est toujours signalé horizontalement, appuyer sur le coin supérieur droit avec votre doigt peut déclencher l'autre coin. La rotation des enregistrements est gérée par la configuration du bureau, de l'application ou du périphérique d'entrée.

## Prendre des décisions basées sur le coût total

Lorsque la production d'essai est réalisée en petits lots et que les panneaux sont fréquemment remplacés, les heures de débogage doivent être incluses dans la comparaison. Pour les projets avec des lots fixes et un espace compact, la flexion des câbles, la durée de vie du rétroéclairage et la préparation des matériaux doivent être incluses dans l'évaluation. Enfin, la combinaison du modèle d'écran et de la version de la carte support qui a réussi le test est conservée.

## Documentation de la carte et références

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-cm5) · [CM5 · Fiche produit](https://www.armsom.org/cm5)
- [Documentation du module informatique Raspberry Pi et de la carte support](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [DRM KMS Multi Display Faire monter sur Rockchip RK3588 et RK3576](https://blog.armsom.org/fr/articles/007-drm-kms-multi-display/)
- [Description officielle de l'interface d'affichage CM du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## Questions connexes

- [Peut-on conserver l’écran DSI d’une carte porteuse Raspberry Pi CM4 avec un ArmSoM CM5 ?](/fr/articles/pi-cm4-carrier-dsi-audit/)
- [Conserver le rôle de chaque écran Radxa après un redémarrage](/fr/articles/radxa-dual-display-connector-identity/)
