---
title: Mesurer l’ondulation du RK3588 en isolant les changements de tension
description: Sur un Sige7 ou une carte RK3588, la mesure crête à crête peut englober deux tensions. Identifiez le rail, le retour de sonde et la fenêtre temporelle.
excerpt: Sur un Sige7 ou une carte RK3588, la mesure crête à crête peut englober deux tensions. Identifiez le rail, le retour de sonde et la fenêtre temporelle.
translation_key: rk3588-ripple-dvfs-probe
slug: rk3588-ripple-dvfs-probe
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- Sige7
- CM7S
tags:
- RK3588
- DVFS
- VDD_LOGIC
image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image_alt: Deux fenêtres stables isolent l’ondulation du changement de tension.
---

## Raccourcir la masse

Repérez sur le schéma un condensateur de découplage près du circuit, le rail basse tension et la masse. Rockchip propose 200 MHz et au moins 1 Géchantillon/s. Mesurez aux bornes du condensateur avec un ressort de masse. Si les pics diminuent à charge et échelle constantes, examinez les parasites captés par la boucle.

## Mesurer chaque palier

Un passage de 0,80 à 0,90 V ajoute une marche de 100 mV. Relevez Vpp sur deux fenêtres stables de durée égale. Notez séparément le dépassement transitoire. Suivez la procédure du BSP pour stabiliser le bloc à son point maximal autorisé. Relevez fréquence et température.

```text
Vpp(A) = max(A) − min(A)
Vpp(B) = max(B) − min(B)
ΔV = 0.90 V − 0.80 V = 100 mV
```

![Deux fenêtres stables isolent l’ondulation du changement de tension.](/assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp)

*Deux fenêtres stables isolent l’ondulation du changement de tension.*

## Vérifier le nom du rail

Pour `VDD_LOGIC`, le guide indique ±5% sur RK3588 et ±3% sur RK3588S. Pour contrôler les deux limites, notez la référence continue, les extrêmes, l’atténuation et la bande passante.

Pour une cible fictive de 0,90 V à ±5 %, la plage vaut 0,855 à 0,945 V. Les intervalles 0,88–0,92 V et 0,91–0,95 V donnent tous deux 40 mV crête à crête. Le second dépasse la limite de 5 mV. Conservez donc la composante continue.

**La mesure sur la carte porteuse CM7S suffit-elle ?**

Elle caractérise l’entrée du module. Il faut un point de mesure interne pour le rail du cœur.

## Documentation et articles associés

- Rockchip 电源纹波测试指南 V1.10 · p. 11, 17–18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Documentation matérielle](https://docs.armsom.org/armsom-cm7s)
- [Lecture du rapport de test matériel RK3588 : puissance, DDR et validation d'interface](/fr/articles/rk3588-hardware-test-report/)
