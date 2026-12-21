---
title: 'Conception de l''horloge RK3576: cristal 24MHz, horloges en veille 32kHz et périphériques'
description: Les défauts de l'horloge peuvent causer des pannes de démarrage, USB ou réveil. Examiner les circuits oscillateurs, la précision, la tension de sortie et les sources qui restent en veille; la présence d'un cristal 24MHz seul est insuffisante.
excerpt: Les défauts de l'horloge peuvent causer des pannes de démarrage, USB ou réveil. Examiner les circuits oscillateurs, la précision, la tension de sortie et les sources qui restent en veille; la présence d'un cristal 24MHz seul est insuffisante.
translation_key: rk3576-clock-circuit-design
slug: rk3576-clock-circuit-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- conception matérielle
- CM5
- Sige5
image: /assets/rk3576-hardware-series/rk3576-en-p23.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# Conception de l'horloge RK3576: cristal 24MHz, horloges en veille 32kHz et périphériques

Les défauts de l'horloge peuvent causer des pannes de démarrage, USB ou réveil. Examiner les circuits oscillateurs, la précision, la tension de sortie et les sources qui restent en veille; la présence d'un cristal 24MHz seul est insuffisante.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.1

## Parties critiques autour du cristal passif {#critical-parts-around-the-passive-crystal}

La résistance 22-. avec XOUT_24M limite la surdrive ; ne changez pas arbitrairement la résistance 510k. La capacité de charge en cristal CL ne doit pas dépasser 12pF. Sélectionnez et vérifiez CL1/CL2 pour le cristal réel; 18pF est une valeur de conception de référence. Utilisez les condensateurs C0G/NP0 et un cristal à quatre faces avec les deux coussinets de terre correctement connectés. La capacité de sonde peut perturber l'oscillation.

## Entrée active et cycle d'essai {#active-input-and-duty-cycle}

La tension de référence à l'horloge active est de 1,35–1.8V, avec un cycle de fonctionnement de 50 % et une précision de 20ppm. Le guide observe 24MHz contourné à REF_CLK0_OUT (Pin V29) tout en ajustant R1100; il ne s'agit pas d'une commande de registre universelle. Une entrée 0.8V peut ne pas atteindre le cycle de 50 %, de sorte que l'oscillation seule ne démontre pas la conformité.

## Examiner les horloges de veille et de sortie ensemble {#review-standby-and-output-clocks-together}

Avant d'arrêter 24MHz, passez à PMU_PVTM ou 32.768kHz externe et vérifiez que les sources de sillage n'ont pas besoin de 24MHz. Le minimum de veille repose sur les interruptions PMUIO0/1. Désactivez la traction interne GPIO pour un RTC à drainage ouvert connecté à CLK32K_IN. CLK0/1_32K_OUT n'est pas garanti après les arrêts de 24MHz. Vérifiez le multiplexage des broches et la tension périphérique pour les sorties de caméra et d'horloge Ethernet.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Tolérance au cristal | ≤ 20 ppm | À température ambiante, par source |
| Horloge extérieure de secours | 32.768kHz ±30ppm; 45–55 % | Amplitude 0.7×VDD à la DMV; VDD=PMUIO0 |
| Produits de référence | REF_CLK0/1/2_OUT | 12/24/25/26/27/37.125/74.25/10/20/40/50/58.5/100MHz |
| Horloges-photo | CAM_CLK0/1/2_OUT | 24MHz par défaut; solutions de rechange 27/37.125/74.25MHz |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 2-1 / 2-2](/assets/rk3576-hardware-series/rk3576-en-p23.webp)](/assets/rk3576-hardware-series/rk3576-en-p23.webp)

Original anglais · PDF 23 · 2-1 / 2-2

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
