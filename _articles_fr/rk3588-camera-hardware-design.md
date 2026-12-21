---
title: 'Caméras RK3588 : planification CSI, D/C PHY et CIF'
description: 'Caméras RK3588 : CSI, D/C PHY et CIF. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Caméras RK3588 : CSI, D/C PHY et CIF. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-camera-hardware-design
slug: rk3588-camera-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p118.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Caméras RK3588 : planification CSI, D/C PHY et CIF

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.7.1-2.3.7.3; §3.4.12; §3.4.24

## Allocate par capteur et PHY {#allocate-by-sensor-and-phy}

Le guide préfère le MIPI DPHY CSI RX dédié. Chacune des deux interfaces prend en charge quatre voies ou deux groupes à deux voies avec les horloges correctes. Les PHY Combo D/C ont des restrictions de mode supplémentaires; les broches de rechange ne permettent pas de combinaisons arbitraires. Vérifiez le format du capteur, son débit, sa puissance, sa réinitialisation, MCLK et I2C avant de choisir les connecteurs.

## Niveaux CIF et validation du système {#cif-levels-and-system-validation}

CIF couvre VCCIO5/VCCIO6; les deux fournitures doivent être en accord avec le capteur IO, y compris les pull-ups I2C. Le câblage MIPI n'établit pas de support de capteur BSP : les pilotes, l'arborescence des périphériques et la configuration des FSI sont toujours nécessaires. Commencez par un seul flux, puis validez le mode multi-stream cible, fonctionnement soutenu, cadres tombés, stabilité de l'horloge et température.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Taux de source DPHY RX dédié | 2.5Gbps/lane |
| Impédance de la cible DPHY | 100-10%; recul 95-10% |
| Paire DPHY / inadéquation des données de l'horloge | <6mil/ <12mil |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Caméras RK3588 : CSI, D/C PHY et CIF planification · 2-110](/assets/rk3588-hardware-series/rk3588-en-p118.webp)](/assets/rk3588-hardware-series/rk3588-en-p118.webp)

Original anglais · PDF 118 · 2-110

[![Caméras RK3588 : CSI, D/C PHY et CIF planification · 2-117](/assets/rk3588-hardware-series/rk3588-en-p124.webp)](/assets/rk3588-hardware-series/rk3588-en-p124.webp)

Original anglais · PDF 124 · 2-117

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 PCIe: voies, horloges de référence et fournitures](/fr/articles/rk3588-pcie-hardware-design/)
- [RK3588 HDMI RX: capture des niveaux d'entrée, CEC et DDC](/fr/articles/rk3588-hdmi-rx-hardware-design/)
