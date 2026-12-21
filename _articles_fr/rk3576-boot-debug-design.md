---
title: 'RK3576 conception de botte et de débogue: straps, Maskrom, UART et JTAG'
description: Un chemin de récupération fiable fait partie de la conception de la production. Définir les résistances de démarrage, debug UART et USB accès de téléchargement dans le schéma plutôt que d'ajouter des fils après une panne de démarrage.
excerpt: Un chemin de récupération fiable fait partie de la conception de la production. Définir les résistances de démarrage, debug UART et USB accès de téléchargement dans le schéma plutôt que d'ajouter des fils après une panne de démarrage.
translation_key: rk3576-boot-debug-design
slug: rk3576-boot-debug-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p28.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576 conception de botte et de débogue: straps, Maskrom, UART et JTAG

Un chemin de récupération fiable fait partie de la conception de la production. Définir les résistances de démarrage, debug UART et USB accès de téléchargement dans le schéma plutôt que d'ajouter des fils après une panne de démarrage.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.3–2.1.6

## Sélection de démarrage et deux modes de récupération {#boot-selection-and-two-recovery-modes}

SARADC_IN0_BOOT (Pin A25) sélectionne l'ordre de démarrage; la figure source liste Config1–11. Par défaut eMMC utilise Config10/11 et UFS utilise Config7/8. Config1 a pour base cette entrée pour Maskrom sans raccourcir eMMC horloge/données. La mise à la terre SARADC_IN1 invoque la récupération, un mécanisme différent. Réserve la fonction BOOT plutôt que de la réutiliser pour une détection analogique non liée. Utilisez la figure originale pour des combinaisons complètes de résistance.

## PCIe SSD boot n'est pas natif BootROM boot {#pcie-ssd-boot-is-not-native-bootrom-boot}

Le guide ne supporte pas le démarrage Native PCIe BootROM. Code dans SPI Flash sur FSPI doit d'abord initialiser PCIe puis charger le système SSD. Plan SPI Flash, récupération et entretien d'image ensemble; une prise NVMe seule n'est pas un design de démarrage complet.

## Pins de débogage et accès à la production {#debug-pins-and-production-access}

Tenez stable SDMMC0_DETN (Pin 1U21) avant l'alimentation : haute valeur par défaut pour JTAG, faible pour SDMMC0; le guide comprend 1nF. IOMUX le contrôle après le démarrage. La SWD bifilaire utilise TCK/TMS; les actions M0 SDMMC0 dans VCCIO1 et M1 UART0_M0 dans PMUIO1. UART0 par défaut est de 1500000bps. Conserver les résistances de la série 100-S, la protection ESD et les points d'essai accessibles. Les images peuvent changer le taux de baud; n'utilisez pas directement un adaptateur UART 5V.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Maskrom | SARADC_IN0_BOOT = GND | Config1; distinct de la récupération |
| Domaine de tension UART | PMUIO1 | Correspondance avec l'offre réelle |
| Points d'essai | ≥0.7mm / 2.54mm | Diamètre du bloc d'essai / hauteur de l'en-tête optionnelle |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 2-6](/assets/rk3576-hardware-series/rk3576-en-p28.webp)](/assets/rk3576-hardware-series/rk3576-en-p28.webp)

Original anglais · PDF 28 · 2-6

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
