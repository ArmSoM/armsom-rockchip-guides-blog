---
title: 'Compilation et élimination de RK3588 : HDI versus trou de trou'
description: 'Compilation et fanout RK3588 : HDI versus trou de travers. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Compilation et fanout RK3588 : HDI versus trou de travers. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-pcb-stackup-fanout
slug: rk3588-pcb-stackup-fanout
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
image: /assets/rk3588-hardware-series/rk3588-en-p184.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Compilation et élimination de RK3588 : HDI versus trou de trou

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §3.1; §3.2

## Le décompte des couches n'est pas la seule décision {#layer-count-is-not-the-only-decision}

Le guide illustre les HDI de premier ordre de dix couches, les HDI de deuxième ordre de dix couches et les PTH de huit couches. L'embouteillage doit satisfaire une impédance unique/différenciale, les chemins de retour, le cuivre, la fabrication et le coût plutôt que de simplement correspondre au nombre de couches. Préserver le sol à côté des signaux, contrôler l'accouplement de la couche de signal adjacente et conserver la symétrie. Recalculer la géométrie avec le manufacturier après des changements de matériau ou d'épaisseur.

## Relative à la fabrication {#relate-fanout-to-fabrication}

Les deux rangées de boules extérieures illustrent 4mil traces d'évasion, pas une largeur d'impédance universelle pour l'ensemble du canal. Vérifiez vias, antipads, connexions d'alimentation et modèle DDR. Les porteurs AIM7/LM7 utilisent des connecteurs de module ou des tampons LGA plutôt que de reproduire l'échappement SoC BGA; dérivent leur processus à partir de documents d'assemblage et de connexion de module.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Empilements de référence | IDH de 10 couches; PTH de 8 couches |
| Exemple d'épaisseur de la carte | 1.6mm |
| Échappement local de la ligne extérieure | 4mil |
| Portée de la longueur du routage | PCB + vias + emballage |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![empilement et ventilateur RK3588 : HDI versus trou de travers · 3-1](/assets/rk3588-hardware-series/rk3588-en-p184.webp)](/assets/rk3588-hardware-series/rk3588-en-p184.webp)

Original anglais · PDF 184 · 3-1

[![empilement et ventilateur RK3588 : HDI versus trou de travers · 3-5](/assets/rk3588-hardware-series/rk3588-en-p186.webp)](/assets/rk3588-hardware-series/rk3588-en-p186.webp)

Original anglais · PDF 186 · 3-5

[![Empilement et ventilateur RK3588 : HDI versus trou de travers · 3-9](/assets/rk3588-hardware-series/rk3588-en-p188.webp)](/assets/rk3588-hardware-series/rk3588-en-p188.webp)

Original anglais · PDF 188 · 3-9

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 UART, SPI, CAN, I2C et PWM attribution](/fr/articles/rk3588-serial-control-hardware/)
- [RK3588 PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s](/fr/articles/rk3588-high-speed-pcb-review/)
