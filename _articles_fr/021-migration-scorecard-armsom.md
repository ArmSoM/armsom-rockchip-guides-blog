---
title: 'Grille d’évaluation d’une migration vers ArmSoM : Sige5, Sige7, CM5 et Forge1'
description: 'Une grille fondée sur les contraintes pour remplacer un Raspberry Pi ou un Jetson Nano : interfaces, performances, portage logiciel et coût thermique.'
translation_key: 021-migration-scorecard-armsom
slug: migration-scorecard-armsom
date: 2026-10-14
author: Rédaction ArmSoM
category: migration
products:
- Sige5
- Sige7
- CM5
- Forge1
tags:
- migration
- Sige5
- Sige7
- CM5
- Forge1
- Jetson Nano
- Framboise Pi
keywords: Alternative ArmSoM Raspberry Pi, alternative Jetson Nano, sélection de la carte
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Grille d’évaluation d’une migration vers ArmSoM : Sige5, Sige7, CM5 et Forge1

![Carte de pointage de la migration ArmSoM](/assets/021-migration-cost.svg)

Le meilleur remplacement est la carte qui minimise le risque technique total. Commencez par les interfaces et les logiciels, puis utilisez les chiffres CPU/GPU/NPU comme contraintes, et non comme promesse de performances applicatives.

## Profils des quatre candidats {#four-candidate-profiles}

- **Sige5 / RK3576:** complet SBC, double Gigabit Ethernet, 6 TOPS INT8 NPU, support de classe 4K, entrée 5–23 V.
- **Sige7 / RK3588:** plus haut CPU / salle de tête de média, jusqu'à la mémoire 32 GB, capacités de codec de 8K, validation thermique plus exigeante.
- **CM5 / RK3576:** 55 × Module 40 mm pour une carte porteuse personnalisé; la conception de la carte porteuse devient le principal risque.
- **Forge1 / RK3506J:** contrôle industriel et HMI, 512 MB DDR3L, double Ethernet 100 Mb, RS485/CAN, -40 °C à 85 °C.

Utilisez cette feuille de travail avant de commander des unités de production :

```text
interface fit = connectors + voltage + timing + driver evidence
software delta = BSP + device tree + AI runtime + update/recovery
field cost = thermal + EMC + test fixtures + service plan
```

Les accessoires Raspberry Pi peuvent réduire le travail mécanique, mais les hypothèses de numérotation BCM et de libcamera nécessitent toujours un port. Les applications Jetson CUDA/TensorRT nécessitent une migration délibérée de Rockchip/RKNN et une revalidation de précision/latence.

## Références {#references}

- [Sige5](https://docs.armsom.org/armsom-sige5)
- [Sige7](https://docs.armsom.org/armsom-sige7)
- [CM5](https://docs.armsom.org/armsom-cm5)
- [Forge1](https://docs.armsom.org/zh/armsom-forge1)

## Vérifications avant publication {#pre-publication-check}

- [ ] Remplissez la carte de pointage avec des preuves mesurées de l'interface et de la charge de travail.
- [ ] Tarifez la migration des logiciels et la récupération sur le terrain, pas seulement le coût de la nomenclature.
- [ ] Conservez « compatible », « portable » et « drop-in » comme allégations distinctes.
