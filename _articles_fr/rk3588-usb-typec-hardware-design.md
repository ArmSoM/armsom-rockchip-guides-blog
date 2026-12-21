---
title: 'RK3588 USB et Type-C: contrôleurs, PHYs et récupération'
description: 'RK3588 USB et Type-C: contrôleurs, PHYs et récupération. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 USB et Type-C: contrôleurs, PHYs et récupération. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-usb-typec-hardware-design
slug: rk3588-usb-typec-hardware-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p93.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 USB et Type-C: contrôleurs, PHYs et récupération

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.4; §3.4.10-3.4.11

## Contrôleurs distincts à partir des ports {#distinguish-controllers-from-ports}

Le SoC possède deux contrôleurs USB3 OTG, un USB3 HOST et deux contrôleurs USB2 HOST. Le USB3 HOST autonome n'a pas de USB2 intégré et a besoin d'un compagnon USB2 HOST pour un port complet. Préservez le chemin de téléchargement OTG0 USB2. Conception Type-C USB3/DP répartition, orientation et contrôle externe ensemble.

## Valider les rôles de puissance et le canal complet {#validate-power-roles-and-the-full-channel}

USB3 HOST2 partage des ressources avec SATA/PCIe; ne comptez pas les trois comme disponibles simultanément. Vérifiez les rôles source/puce VBUS, protection contre les pannes, connecteurs et câbles. Valider la récupération USB2, puis le dénombrement USB3, le transfert soutenu, la prise à chaud et les deux orientations Type-C. Les budgets de longueur de la carte porteuse comprennent le module et les connecteurs.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| différentiel USB2 | 90- Μ ± 10 %; paire intra-UE < 20mil |
| différentiel USB3 | 90- α ± 10 %; paire intra < 6mil |
| Longueur USB3 / vias | <6po; recommandé ≤2 |
| Capacité ESD USB3 | ≤0,2 pF |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 USB et Type-C: contrôleurs, PHYs et récupération · 2-74](/assets/rk3588-hardware-series/rk3588-en-p93.webp)](/assets/rk3588-hardware-series/rk3588-en-p93.webp)

Original anglais · PDF 93 · 2-74

[![RK3588 USB et Type-C: contrôleurs, PHYs et récupération · 2-82](/assets/rk3588-hardware-series/rk3588-en-p96.webp)](/assets/rk3588-hardware-series/rk3588-en-p96.webp)

Original anglais · PDF 96 · 2-82

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 SDMMC et SDIO Wi-Fi: commutation de tension et protection](/fr/articles/rk3588-sdmmc-sdio-wifi-design/)
- [RK3588 SATA: trois contrôleurs et PHYs partagés](/fr/articles/rk3588-sata-hardware-design/)
