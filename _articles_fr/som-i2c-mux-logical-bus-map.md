---
title: Sur quel bus I²C se trouve le capteur ? Suivre le multiplexeur dans sysfs
description: Retrouver la branche physique d’une carte porteuse à partir des liens channel et mux_device.
excerpt: Retrouver la branche physique d’une carte porteuse à partir des liens channel et mux_device.
translation_key: som-i2c-mux-logical-bus-map
slug: som-i2c-mux-logical-bus-map
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- sysfs
- SoM
image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp
social_image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map-share.webp
social_image_alt: Adaptateur parent, multiplexeur à 0x71 et adaptateur logique de la voie 1
---

Deux capteurs peuvent partager une adresse sur des voies isolées. Linux expose chaque branche comme un adaptateur logique. Son numéro peut changer avec l’image système alors que le câblage reste identique.

## Partir du contrôleur parent

Dans l’exemple, 7-0071 désigne le périphérique à l’adresse 0x71 sur l’adaptateur 7. Si channel-1 pointe vers i2c-73, le noyau a affecté l’adaptateur 73 à la voie 1. Relever les valeurs de sa propre carte.

```bash
cd /sys/bus/i2c/devices
readlink -f 7-0071/channel-1
readlink -f i2c-73/mux_device
ls -d 73-0048
```

![Adaptateur parent, multiplexeur à 0x71 et adaptateur logique de la voie 1](/assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp)

## Vérifier le chemin inverse

Le lien mux_device de l’adaptateur enfant doit revenir au même multiplexeur. Chercher ensuite les clients déclarés tels que 73-0048. L’absence d’un répertoire peut aussi provenir d’une description matérielle incomplète.

On peut noter « connecteur Jx → multiplexeur 0x71, voie 1 → client 0x48 ». Si l’image suivante attribue i2c-82 au lieu de i2c-73, le trajet physique reste exploitable. Remplacer Jx par le repère du schéma.

## Consigner le câblage

Noter révision de carte, contrôleur, adresse du multiplexeur, voie, connecteur et adresse du capteur. Deux clients à 0x48 entrent toujours en conflit sur un même segment électrique. Lire la topologie avant tout balayage ou changement manuel d’une voie pilotée par le noyau.

## Références techniques et lectures complémentaires

- [Linux kernel · I²C Sysfs](https://docs.kernel.org/i2c/i2c-sysfs.html)
- [Rockchip I2C : débit du contrôleur, synchronisation, débogage DTS et NACK/Timeout](/fr/articles/071-rockchip-i2c/)
