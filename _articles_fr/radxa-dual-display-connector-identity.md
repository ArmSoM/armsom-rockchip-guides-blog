---
title: Conserver le rôle de chaque écran Radxa après un redémarrage
description: Même si l'écran client et l'écran d'exploitation du terminal de billetterie sont du même modèle, les rôles commerciaux ne peuvent pas être échangés.
excerpt: Même si l'écran client et l'écran d'exploitation du terminal de billetterie sont du même modèle, les rôles commerciaux ne peuvent pas être échangés. Lors de la création d'une signalisation à double écran avec ROCK 5B ou Sige7, vous devez d'abord décider si le rôle est déterminé par le port physique ou suit un certain moniteur, puis laisser l'application utiliser la même règle.
translation_key: radxa-dual-display-connector-identity
slug: radxa-dual-display-connector-identity
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors de la création d'une signalisation à double écran avec ROCK 5B ou Sige7, vous devez d'abord décider si le rôle est déterminé par le port physique ou suit un certain moniteur, puis laisser l'application utiliser la même règle.

## Collecter d'abord des informations pouvant être utilisées pour l'identification

Lisez le nom du connecteur, l'état de connexion et l'EDID disponible divulgués par le système, et enregistrez le câblage physique. Les écrans du même modèle peuvent ne pas avoir de numéros de série distinctifs et le numéro de serveur affiché peut également changer lors du branchement à chaud. Testez les hypothèses qui « sont vraies à chaque fois que vous allumez l’ordinateur » une par une.

## Tester respectivement trois types de séquences

Allumez deux écrans en même temps, ouvrez d'abord l'écran A, ouvrez d'abord l'écran B et vérifiez l'interface de connexion, la fenêtre d'application et la liaison du périphérique tactile. Si nécessaire, affichez les noms de personnages importants sur l’écran de test. Si les fenêtres sont correctes mais que les commandes tactiles sont inversées, le mappage d'entrée doit être géré séparément.

## Laisser une action de confirmation sur place

L'autotest à la mise sous tension affiche « l'écran client » et « l'écran de fonctionnement », qui sont vérifiés par l'installateur en fonction de leur emplacement physique. Si un écran manque, l'application attend, se dégrade ou alerte selon des politiques prédéfinies pour éviter d'afficher l'interface d'exploitation interne aux clients.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [DRM KMS Multi Display Faire monter sur Rockchip RK3588 et RK3576](https://blog.armsom.org/fr/articles/007-drm-kms-multi-display/)

## Questions connexes

- [Affichage Orange Pi flou après un changement de téléviseur : vérifier l’EDID et le mode de sortie](/fr/articles/orange-pi-signage-edid-fallback/)
- [Écran noir au démarrage d’un kiosque Chromium porté du Raspberry Pi au Sige5](/fr/articles/pi-kiosk-wayland-startup/)
