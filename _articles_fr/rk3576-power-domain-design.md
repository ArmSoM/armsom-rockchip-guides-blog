---
title: 'rails et découplage RK3576: CPU, GPU, NPU et LOGIC'
description: Examiner la tension du rail, le courant transitoire, le positionnement du découplage et l'état de veille ensemble. Les valeurs suivantes proviennent de la conception de référence ou des exemples de fournisseurs; ce ne sont ni les spécifications d'entrée CM5 ni les mesures de puissance ArmSoM.
excerpt: Examiner la tension du rail, le courant transitoire, le positionnement du découplage et l'état de veille ensemble. Les valeurs suivantes proviennent de la conception de référence ou des exemples de fournisseurs; ce ne sont ni les spécifications d'entrée CM5 ni les mesures de puissance ArmSoM.
translation_key: rk3576-power-domain-design
slug: rk3576-power-domain-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p77.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# rails et découplage RK3576: CPU, GPU, NPU et LOGIC

Examiner la tension du rail, le courant transitoire, le positionnement du découplage et l'état de veille ensemble. Les valeurs suivantes proviennent de la conception de référence ou des exemples de fournisseurs; ce ne sont ni les spécifications d'entrée CM5 ni les mesures de puissance ArmSoM.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.2.1–2.2.4

## Ne pas désactiver les rails simplement à partir du nom de l'application {#do-not-disable-rails-merely-from-the-application-name}

La puissance NPU est nécessaire au démarrage initial même sans charge de travail AI ; le guide permet l'arrêt conditionnel GPU. Les supports de démarrage déterminent les rails d'IO requis : eMMC/FSPI0 utilise VCCIO0, SDMMC0/FSPI1_M0 utilise VCCIO1, FSPI1_M1 utilise VCCIO3, et UFS nécessite également VCCIO7, oscillateur et fournitures PHY. PMUIO0/1 sont obligatoires. D'autres rails ne peuvent être désactivés que si les exigences de séquençage, de sillage et de périphérique sont satisfaites.

## Les condensateurs doivent servir la charge {#capacitors-must-serve-the-load}

La capacité totale de gros cœur doit dépasser 130μF et la capacité de petit cœur 88μF. Le découplage principal du GPU dépasse 66μF, NPU 90μF et total LOGIC 88μF. Distinguer la capacité de sortie du PICM à partir du découplage quasi-SoC; ne pas placer la capacité entière à côté du régulateur. Évaluer les biais de DC qui se dégradent, les boucles, les transitoires et les sondages. LOGIC_MEM partage normalement LOGIC; une puissance séparée a également besoin de l'examen logiciel DVFS.

## Ne additionnez pas les pics de module en puissance de carte {#do-not-sum-module-peaks-into-board-power}

Le tableau 2-19 du fournisseur enregistre des charges de travail de modules extrêmes séparées à 25°C sur une carte nue sans dissipateur après 15 minutes de fonctionnement stable. Ses entrées ne représentent pas une charge de travail simultanée de tout le tableau. Ajouter des mesures de la charge de travail concurrente réelle, en distinguant le courant de pointe, le courant soutenu et la puissance d'entrée.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Gros processeur | BUCK1; >4A; >130μF | Tension de référence par défaut 0.85V |
| Petit processeur | BUCK3; >2A; >88μF | Découplage total |
| Graphiques | BUCK5; 3A; >66μF | Découplage principal près de SoC |
| NPU | BUCK2; >4A; >90μF | Ne pas omettre la puissance de démarrage lorsque l'IA n'est pas utilisée |
| Logique | BUCK7; >2A; >88μF | Maintenir la cohérence du partage LOGIC_MEM |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 2-53](/assets/rk3576-hardware-series/rk3576-en-p77.webp)](/assets/rk3576-hardware-series/rk3576-en-p77.webp)

Original anglais · PDF 77 · 2-53

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
