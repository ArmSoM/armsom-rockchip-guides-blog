---
title: 'Le bus I²C perd ses ACK à 400 kHz : calculer la plage de résistance de rappel'
description: Borner la résistance par la capacité du bus et le courant absorbable, puis mesurer le front au récepteur.
excerpt: Borner la résistance par la capacité du bus et le courant absorbable, puis mesurer le front au récepteur.
translation_key: i2c-rise-time-parallel-pullups
slug: i2c-rise-time-parallel-pullups
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- Fast-mode
- pull-up
image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image_alt: Plage admissible et association parallèle de deux résistances de 4,7 kΩ pour 200 pF
---

## Calculer les deux limites

Prenons 3,3 V, 200 pF et un temps de montée maximal de 300 ns entre 30 % et 70 % en mode rapide. Le modèle RC donne environ 1,77 kΩ au maximum. Si la sortie la plus faible garantit au plus 0,4 V à 3 mA, la borne basse vaut environ 0,97 kΩ. Remplacer ces hypothèses par les spécifications réelles.

## Compter aussi les cartes filles

Deux résistances de 4,7 kΩ sur la même alimentation donnent environ 2,35 kΩ en parallèle. Avec la capacité retenue, on prévoit 398 ns, au-delà de la limite. Une carte fille peut ajouter simultanément de la capacité et une résistance de rappel.

```text
Rmin = (3.3 V − 0.4 V) / 3 mA ≈ 0.97 kΩ
Rmax = 300 ns / (0.8473 × 200 pF) ≈ 1.77 kΩ
4.7 kΩ ∥ 4.7 kΩ = 2.35 kΩ
tr ≈ 0.8473 × 2350 Ω × 200 pF ≈ 398 ns
```

![Plage admissible et association parallèle de deux résistances de 4,7 kΩ pour 200 pF](/assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp)

## Mesurer au bout de la ligne

Mesurer séparément la montée de SDA et SCL entre 30 % et 70 % près du récepteur, puis VOL lorsque la sortie la plus faible tire au niveau bas. Consigner sonde, câblage et modules. Si la temporisation convient, vérifier adresse, alimentation et séquence des transactions.

Avec la même résistance équivalente de 2,35 kΩ et seulement 100 pF, on obtient 199 ns. Si deux câblages donnent environ 200 et 400 ns, cherchez d’abord la capacité ajoutée par le câble et le module.

## Sources et lectures complémentaires

- [Texas Instruments · I²C Bus Pullup Resistor Calculation](https://www.ti.com/lit/an/slva689a/slva689a.pdf)
- [Rockchip I2C : débit du contrôleur, synchronisation, débogage DTS et NACK/Timeout](/fr/articles/071-rockchip-i2c/)
