---
title: 'OV9281 à 120 images/s : que représente la valeur de 156 mW ?'
description: Distinguer le débit de capture, la charge utile CSI-2 et la consommation du capteur sur une carte Rockchip.
excerpt: Distinguer le débit de capture, la charge utile CSI-2 et la consommation du capteur sur une carte Rockchip.
translation_key: ov9281-frame-rate-power-conditions
slug: ov9281-frame-rate-power-conditions
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- OV9281
- CSI-2
- RAW10
image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp
social_image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions-share.webp
social_image_alt: Charge utile RAW10 du capteur OV9281 à pleine résolution sur deux voies CSI-2
---

La fiche publique donne une cadence maximale à pleine résolution et une puissance en fonctionnement. Elle ne détaille pas la puissance de chaque combinaison d’interface, de profondeur, d’exposition et de température.

## Calculer le débit à recevoir

À 1280×800, en RAW10 et à 120 images/s, les pixels utiles représentent 1,2288 Gbit/s, soit 614,4 Mbit/s par voie sur deux voies CSI-2 avant les surdébits du protocole. En DVP parallèle, repartir de la largeur du bus, de l’horloge pixel et des intervalles de suppression.

```text
1280 × 800 × 120 × 10 = 1,228,800,000 bit/s
1,228,800,000 ÷ 2 = 614,400,000 bit/s
1,000 ms ÷ 120 ≈ 8.33 ms
```

![Charge utile RAW10 du capteur OV9281 à pleine résolution sur deux voies CSI-2](/assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp)

## Mesurer à la capture

Fixer le mode, la profondeur, l’exposition et l’horloge d’entrée. À 120 images/s, la période vaut environ 8,33 ms. Consigner les numéros de séquence et les horodatages pendant une acquisition prolongée. Le moniteur de prévisualisation peut sauter des images.

Ainsi, 1 200 images en dix secondes donnent une moyenne de 120 images/s. Si un intervalle de 16,7 ms est suivi d’un intervalle très court, conserver les horodatages et examiner la file de capture.

## Préciser où mesurer la puissance

OMNIVISION indique 156 mW en activité et 150 µA en veille. Mesurer tension et courant sur chaque alimentation du capteur, puis additionner les puissances. Une mesure en entrée de carte englobe aussi les régulateurs et les autres composants. Consigner l’interface, le mode et la température.

## Références techniques et lectures complémentaires

- [OMNIVISION · OV9281](https://www.ovt.com/products/ov9281/)
- [OV9281 Product Brief v1.4 (PDF)](https://www.ovt.com/wp-content/uploads/2024/05/OV9281-PB-v1.4-WEB.pdf)
- [Pilote Rockchip VI : ISP, VICAP, capteurs et débogage de caméra](/fr/articles/074-rockchip-vi-driver/)
