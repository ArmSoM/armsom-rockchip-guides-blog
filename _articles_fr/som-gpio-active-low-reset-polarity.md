---
title: Le GPIO vaut un et le composant reste en reset. Pourquoi ?
description: Relier la valeur logique du descripteur Linux au point de mesure RESET_N sur la carte porteuse.
excerpt: Relier la valeur logique du descripteur Linux au point de mesure RESET_N sur la carte porteuse.
translation_key: som-gpio-active-low-reset-polarity
slug: som-gpio-active-low-reset-polarity
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- GPIO
- SoM
- RESET_N
image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image_alt: Niveaux physiques pour les deux états d’un reset actif à l’état bas
---

## Identifier la nature de la valeur

Dans l’API de descripteurs, un signifie que le signal est actif. Pour un reset actif à l’état bas, la demande du pilote produit un niveau bas sur la broche. Distinguer dans le relevé tension mesurée, lecture brute et lecture logique.

## Suivre le signal sur le schéma

Repérer la broche du SoC, les éventuels inverseurs ou adaptateurs de niveau, puis l’entrée reset du composant. Vérifier la polarité du device tree pour cette révision. Si les deux extrémités diffèrent, examiner l’étage intermédiaire. Une sortie à drain ouvert relâchée dépend aussi du rappel et de son alimentation.

```bash
gpioinfo --version
gpioinfo --help
gpioinfo
```

![Niveaux physiques pour les deux états d’un reset actif à l’état bas](/assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp)

## Observer un démarrage normal

Avec gpioinfo, identifier la ligne et son utilisateur. Mesurer l’activation et la libération sur le composant pendant un démarrage ordinaire. En cas de retard, vérifier rappel et séquence d’alimentation. Laisser au pilote le contrôle de la ligne pendant la mesure.

Prenons une ligne de reset à drain ouvert rappelée vers le rail de 1,8 V du périphérique. Après sa libération par le GPIO, elle peut rester proche de zéro tant que le rail ne monte pas. Capturez les deux signaux ensemble.

## Sources et lectures complémentaires

- [Linux · GPIO Descriptor Consumer Interface](https://docs.kernel.org/driver-api/gpio/consumer.html)
- [libgpiod · gpioinfo](https://libgpiod.readthedocs.io/en/v2.3.1/gpioinfo.html)
- [Guide du développeur Rockchip GPIO : noyau, U-Boot, débogage, suspension et interruptions](/fr/articles/068-rockchip-gpio/)
