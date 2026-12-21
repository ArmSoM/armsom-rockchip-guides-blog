---
title: 'Conception de la remise à zéro de RK3576: NPOR, RK806S-5, chien de garde et arrêt thermique'
description: Le filet de réinitialisation relie le SoC, le PMIC, le chien de garde et la protection contre la température. Examiner la direction, le domaine de tension, la durée de basse pression et la capacité nette totale plutôt que simplement ajouter un bouton de remise à zéro.
excerpt: Le filet de réinitialisation relie le SoC, le PMIC, le chien de garde et la protection contre la température. Examiner la direction, le domaine de tension, la durée de basse pression et la capacité nette totale plutôt que simplement ajouter un bouton de remise à zéro.
translation_key: rk3576-reset-watchdog-design
slug: rk3576-reset-watchdog-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p26.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# Conception de la remise à zéro de RK3576: NPOR, RK806S-5, chien de garde et arrêt thermique

Le filet de réinitialisation relie le SoC, le PMIC, le chien de garde et la protection contre la température. Examiner la direction, le domaine de tension, la durée de basse pression et la capacité nette totale plutôt que simplement ajouter un bouton de remise à zéro.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.2; §2.2.3

## Calendrier NPOR {#npor-timing}

Le NPOR (Pin W28) est faible. La source spécifie au moins 100 cycles de 24MHz, tout en indiquant - au moins 4μs. Puisque 100/24MHz 4,167μs, conserver l'exigence de 100 cycles; 4μs est approximatif et une impulsion exacte de 4.000μs ne fournit pas 100 cycles. L'intervalle ≥1ms entre la stabilisation finale du rail et la libération de RESET_L est une exigence de démarrage distincte.

## RESETB change son rôle {#resetb-changes-its-role}

Au démarrage, RK806S-5 maintient RESETB bas, puis le libère après que les rails et le délai sont valides; une traction externe soulève le filet. Tirer le RESETB bas pendant l'opération ou le sommeil redémarre le PMIC et répète le séquençage. Tirez RESET_L jusqu'à PMUIO0_VCC1V8. La référence utilise 100nF sur le filet de remise, mais le PICM nécessite une capacité totale ≤0,3μF; ne pas accumuler de condensateurs sur chaque branche.

## Surveillance et protection thermique {#watchdog-and-thermal-protection}

TSADC1 a six canaux. À un seuil configuré, il peut signaler CRU à travers TSADC_SHUT interne et conduire TSADC_CTRL_M0 bas. Un chien de garde externe connecté à ce réseau doit avoir une sortie ouverte pour éviter toute dispute. Observer la remise à zéro, le redémarrage du rail et les registres UART ensemble; vérifier les seuils BSP, l'acheminement des chiens de garde et la politique de récupération. Aucun seuil de température universelle non vérifié n'est fourni.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Réinitialisation externe | NPOR / W28 | Faible actif; au moins 100×24MHz périodes |
| Barres de traction | PMUIO0_VCC1V8 | N'utilisez pas arbitrairement 3.3V |
| Capacité nette totale | ≤0.3μF | Inclure les branches SoC, PMIC et externe de réinitialisation |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 2-4](/assets/rk3576-hardware-series/rk3576-en-p26.webp)](/assets/rk3576-hardware-series/rk3576-en-p26.webp)

Original anglais · PDF 26 · 2-4

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
