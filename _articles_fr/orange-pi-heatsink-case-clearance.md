---
title: Pourquoi un dissipateur compatible Orange Pi peut toucher le SSD une fois le boîtier fermé
description: La carte de développement, le radiateur et le SSD ont chacun des dessins dimensionnels.
excerpt: La carte de développement, le radiateur et le SSD ont chacun des dessins dimensionnels. Lors de l’installation des trois dans le même boîtier, vous devez également vérifier la hauteur d’empilage, les fixations et les conduits d’air. Lors de la conception d'un boîtier pour un Orange Pi ou un Sige7S, sélectionnez le numéro exact de la carte et la version du composant, puis vérifiez les points les plus élevés avec une vue en coupe.
translation_key: orange-pi-heatsink-case-clearance
slug: orange-pi-heatsink-case-clearance
lang: fr
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

Lors de l’installation des trois dans le même boîtier, vous devez également vérifier la hauteur d’empilage, les fixations et les conduits d’air. Lors de la conception d'un boîtier pour un Orange Pi ou un Sige7S, sélectionnez le numéro exact de la carte et la version du composant, puis vérifiez les points les plus élevés avec une vue en coupe.

## Mesurer la hauteur à partir de la même référence

En fonction de la surface supérieure du PCB, enregistrez l'épaisseur de la puce, le tampon thermique après compression, la hauteur du dissipateur thermique, le dispositif M.2 et la colonne fixe. Les composants arrière, les coudes de câbles et les connecteurs d'antenne du SSD double face doivent également être inclus dans l'image. Assurez-vous qu'il y a toujours un espace libre partout après avoir serré les vis.

## Vérifier le contact réel

Après l'assemblage conformément aux instructions des accessoires, observez si l'état de contact du tampon thermique et de la surface de la carte est anormalement plié. Le simple fait d'appuyer fort avec un tampon thermique plus épais peut stresser la planche. Les châssis équipés de ventilateurs doivent également vérifier s'il existe des voies d'entrée et d'évacuation d'air. Ce n’est pas parce que le ventilateur peut tourner que l’air chaud peut être évacué.

## Retester en assemblage final

Fermez le couvercle, branchez les derniers câbles et faites fonctionner la charge réelle jusqu'à ce que la température se stabilise, en enregistrant les changements de température ambiante et de fréquence. Liez les combinaisons de dissipateur thermique, SSD et châssis transmises à la même version matérielle.

## Documentation de la carte et références

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7s) · [Sige7S · Fiche produit](https://www.armsom.org/sige7s)
- [Configuration officielle au niveau de la carte Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Interface de contrôle de température du noyau Linux](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Questions connexes

- [Un HAT 40 broches pour Raspberry Pi tient-il sur ArmSoM ? Quatre mesures à prendre](/fr/articles/pi-hat-standoff-pin-clearance/)
- [Base de données lente sur Radxa ROCK 5 : distinguer le ralentissement du SSD de celui du SoC](/fr/articles/radxa-rock5-nvme-thermal-placement/)
