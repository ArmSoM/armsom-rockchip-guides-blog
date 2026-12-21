---
title: 'RK3528 / RK3528A conception matérielle: neuf sujets d''ingénierie'
description: 'RK3528 / RK3528A conception matérielle: neuf sujets d''ingénierie. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A conception matérielle: neuf sujets d''ingénierie. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-hardware-design-series
slug: rk3528-rk3528a-hardware-design-series
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- conception matérielle
image: /assets/rk3528-hardware-series/rk3528-p18.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528 / RK3528A conception matérielle: neuf sujets d'ingénierie

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

Lisez les deux guides V1.0 par tâches techniques, de la botte, de l'alimentation et du DDR aux interfaces, PCB, conception thermique et production.

## Lecture par étape de conception {#read-by-design-stage}

1. [RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART](/fr/articles/rk3528-rk3528a-boot-clock-debug/)
2. [RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge](/fr/articles/rk3528-rk3528a-power-sequencing/)
3. [RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB](/fr/articles/rk3528-rk3528a-ddr-circuit-routing/)
4. [RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO](/fr/articles/rk3528-rk3528a-storage-sdio-design/)
5. [RK3528 / RK3528A USB et PCIe: examen partagé de PHY et de canaux](/fr/articles/rk3528-rk3528a-usb-pcie-design/)
6. [RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique](/fr/articles/rk3528-rk3528a-display-audio-design/)
7. [RK3528 / RK3528A réseau et contrôle: RGMII, PHY, UART, I2C et PWM](/fr/articles/rk3528-rk3528a-ethernet-control-interfaces/)
8. [RK3528 / RK3528A Examen des PCB : empilement, fanout, chemins de retour et protection](/fr/articles/rk3528-rk3528a-pcb-stackup-signal-integrity/)
9. [RK3528 / RK3528A conception et production thermique: refroidissement, réécoulement et contrôle de l'humidité](/fr/articles/rk3528-rk3528a-thermal-assembly-storage/)

## Comment les deux sources sont utilisées {#how-the-two-sources-are-used}

RK3528 et RK3528A ont chacun un guide V1.0 de 164 pages. Cette série combine des sujets d'ingénierie étroitement alignés en un seul chemin de lecture tout en conservant des images sources spécifiques à la puce. Les chapitres similaires n'établissent pas de paquets, pins ou firmware identiques; vérifiez la partie sélectionnée PinOut, TRM et SDK.

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)
