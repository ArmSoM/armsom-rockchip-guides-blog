---
title: 'Boot et débogage RK3528 / RK3528A: horloges, réinitialisation, Maskrom et UART'
description: 'RK3528 / RK3528A boot and debug: horloges, réinitialisation, Maskrom et UART. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A boot and debug: horloges, réinitialisation, Maskrom et UART. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-boot-clock-debug
slug: rk3528-rk3528a-boot-clock-debug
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
image: /assets/localized/figures/en/e08c4db7ca03d1f4b835.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Boot et débogage RK3528 / RK3528A: horloges, réinitialisation, Maskrom et UART

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§2.1.1-2.1.5; §2.3.2; PDF 18-23, 54-55**

## Un oscillateur 24MHz a besoin de plus qu'un contrôle de démarrage {#a-24mhz-oscillator-needs-more-than-a-startup-check}

Gardez la résistance à courant limite 22 . sur XOUT24M et ne changez pas arbitrairement la résistance 1M. Entre XOUT24M et XIN24M. Crystal CL ne doit pas dépasser 12pF. Les condensateurs illustrés de 18pF appartiennent au cristal de référence; recalculer la charge pour le cristal sélectionné et les parasites des BPC. Les guides recommandent des condensateurs C0G/NP0 et un cristal à quatre faces avec les deux coussinets de terre bien reliés. Vérifiez le comportement de démarrage, la fréquence, l'amplitude et la température; la charge de la sonde peut modifier le résultat.

## Préserver la configuration de démarrage par la production {#preserve-boot-configuration-through-production}

NPOR est actif bas et son arrachement externe doit utiliser le PMUIO_VCC3V3 domaine. Les médias de démarrage incluent FSPI, eMMC et le CSMDM; USB2 Code de téléchargement OTG lorsque aucune image de démarrage valide n'est disponible. SARADC_IN0 est réservé pour la commande de démarrage et ne doit pas être réaffecté. Les LEVEL1 la configuration source le tire bas pour Maskrom; SARADC_IN1 sert la récupération et nécessite son 10k 1.8V - Oui. Préserver ces signaux, OTG et VBUSDET comme un chemin de récupération accessible après l'assemblage de l'enceinte.

## La détection SD sélectionne également la fonction debug {#sd-detection-also-selects-the-debug-function}

À la réinitialisation, SDMMC_DETN low sélectionne SDMMC et high sélectionne CPU JTAG, donc établir le niveau avant la mise en marche. Le logiciel peut prendre le contrôle d'IOMUX plus tard. Le port de débogage par défaut est UART0_RX_M0 / UART0_TX_M0 à 1500000bps; utilisez le même groupe M0 pour les deux signaux. Le guide recommande une résistance de la série 100- . et un en-tête 2.54mm, ou des points de test plus grands que 0.7mm si un en-tête est peu pratique. MCU JTAG n'est pas exposé pour l'utilisation du client dans ces révisions de guide.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| Limite de la CL cristalline | 12pF |
| Tolérance 24MHz | ±20ppm |
| Plage d'entrées SARADC | 0–1.8V; 10bit; 1MS/s |
| Déboguer UART | UART0_M0; 1500000bps |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART · PDF 18](/assets/localized/figures/en/e08c4db7ca03d1f4b835.webp)](/assets/localized/figures/en/e08c4db7ca03d1f4b835.webp)

RK3528 · CN · PDF 18

[![RK3528 · RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART · PDF 20](/assets/localized/figures/en/3d6a4abb8685dd006751.webp)](/assets/localized/figures/en/3d6a4abb8685dd006751.webp)

RK3528 · CN · PDF 20

[![RK3528 · RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART · PDF 19](/assets/localized/figures/en/cc0b81223ea3698544db.webp)](/assets/localized/figures/en/cc0b81223ea3698544db.webp)

RK3528 · CN · PDF 19

[![RK3528A · RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART · PDF 18](/assets/localized/figures/en/9e4c17f6536f255085d6.webp)](/assets/localized/figures/en/9e4c17f6536f255085d6.webp)

RK3528A · CN · PDF 18

[![RK3528A · RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART · PDF 20](/assets/localized/figures/en/955db56ab7d87f16e415.webp)](/assets/localized/figures/en/955db56ab7d87f16e415.webp)

RK3528A · CN · PDF 20

[![RK3528A · RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART · PDF 19](/assets/localized/figures/en/3ed939ce07fb691be03f.webp)](/assets/localized/figures/en/3ed939ce07fb691be03f.webp)

RK3528A · CN · PDF 19

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge](/fr/articles/rk3528-rk3528a-power-sequencing/)
