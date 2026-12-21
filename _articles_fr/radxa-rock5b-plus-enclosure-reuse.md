---
title: Un même boîtier pour les Radxa ROCK 5B et 5B+ ? Vérifier la position des connecteurs
description: Le nom de la carte ne diffère que par un signe plus, mais l'ouverture du châssis peut déterminer si la conception entière peut être réutilisée.
excerpt: Le nom de la carte ne diffère que par un signe plus, mais l'ouverture du châssis peut déterminer si la conception entière peut être réutilisée. Lors de l'examen de ROCK 5B, 5B+ ou de la conversion du même cas industriel en terminal ArmSoM, déterminez d'abord la révision du PCB, obtenez le schéma mécanique et la disposition de l'interface correspondants, puis décidez d'utiliser ou non le moule.
translation_key: radxa-rock5b-plus-enclosure-reuse
slug: radxa-rock5b-plus-enclosure-reuse
lang: fr
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors de l'examen de ROCK 5B, 5B+ ou de la conversion du même cas industriel en terminal ArmSoM, déterminez d'abord la révision du PCB, obtenez le schéma mécanique et la disposition de l'interface correspondants, puis décidez d'utiliser ou non le moule.

## Déterminer les coordonnées de la position du trou

En prenant le centre d'un trou de montage transparent comme origine, mesurez le centre du port réseau, de l'USB, du port d'affichage et du bord du PCB. Les angles de vue de différents dessins peuvent être des images miroir les uns des autres. Lors de la comparaison des dessins, la première broche et la surface du composant sont marquées en même temps. L'alignement des trous dépend de la possibilité d'insérer complètement le bouchon.

## Vérifiez le volume après avoir installé les accessoires

Incorporez des rayons de courbure pour les disques SSD, les dissipateurs de chaleur, les ventilateurs, les queues d'antenne et les câbles d'alimentation et HDMI. Lorsque le câble doit être replié depuis le côté du boîtier, tracez le chemin réel. Le processus d'assemblage est tout aussi important et il faut vérifier si la dernière vis peut être serrée.

## Rendre un jugement susceptible de révision

Utilisez un gabarit de trous à proportion égale ou la première version du boîtier pour tester l'installation et enregistrer les résultats du branchement, du débranchement, du verrouillage et du démontage de chaque interface. Seule une partie du support peut être réutilisée si les trous de fixation sont cohérents. La réutilisation de la coque entière dépend toujours de toutes les interfaces externes et des conditions de dissipation thermique.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Description de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)

## Questions connexes

- [Un HAT 40 broches pour Raspberry Pi tient-il sur ArmSoM ? Quatre mesures à prendre](/fr/articles/pi-hat-standoff-pin-clearance/)
- [Pourquoi un dissipateur compatible Orange Pi peut toucher le SSD une fois le boîtier fermé](/fr/articles/orange-pi-heatsink-case-clearance/)
