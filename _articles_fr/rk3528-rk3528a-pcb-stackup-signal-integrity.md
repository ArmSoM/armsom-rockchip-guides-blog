---
title: 'RK3528 / RK3528A Examen des PCB : empilement, fanout, chemins de retour et protection'
description: 'RK3528 / RK3528A Cypbolisation : empilement, fanout, chemins de retour et protection. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A Cypbolisation : empilement, fanout, chemins de retour et protection. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-pcb-stackup-signal-integrity
slug: rk3528-rk3528a-pcb-stackup-signal-integrity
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
image: /assets/localized/figures/en/568370375255c495ad75.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528 / RK3528A Examen des PCB : empilement, fanout, chemins de retour et protection

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§3.1-3.3.2; §5; PDF 88-126, 156-158**

## D'accord avec le fabricant pour la mise en place {#agree-the-stackup-with-the-fabricator-first}

Le texte source utilise explicitement la PTH à quatre couches, avec TOP–GND–POWER–BOTTOM, 1.6mm épaisseur et 1oz cuivre comme référence. Les légendes des figures 3-1 et 3-2 indiquent néanmoins six couches. Préservez cette contradiction source; les légendes n'établissent pas de conception à six couches. Si les matériaux ou la couche changent, demandez au manufacturier de recalculer l'impédance à un seul bout et différentielle. Placer le sol à côté du SoC, les signaux à côté du sol lorsque possible, la puissance à côté du sol, et maintenir la symétrie structurelle et cuivre.

## Fanout doit préserver le chemin de retour {#fanout-must-preserve-the-return-path}

L'exemple des trois anneaux BGA utilise des traces d'échappement et des trous dans le motif de la balle extérieure. Il s'agit d'un modèle spécifique à un paquet, à un pad et à un processus, et non d'une largeur de trace universelle. Les scissions de plan, les changements de couche et les vias modifient les courants de retour à grande vitesse. Pour la puissance, consultez la chute en courant continu, la capacité actuelle et les boucles de découplage avant la largeur locale. Pour les paires différentielles, fixer un sol de référence continu avant de régler la longueur et l'espacement. Les connecteurs, filtres et tampons ESD font partie du canal d'impédance.

## L'EDD et l'IME ne sont pas un élément final ajouté {#esd-and-emi-are-not-a-final-added-component}

Placez une protection à proximité des connecteurs pour que la décharge réponde au TVS avant le SoC. Raccourcir les boucles au sol et fournir des vias adéquats. Gardez les filets de remise à zéro, d'horloge et d'interruption au moins 5mm du bord du tableau. Les résistances de la série horloge sont à la source; le guide limite la distance SoC-à-résisteur à <400mil. Le retrait du plan d'alimentation est suggéré comme 20H, où H est la séparation de la puissance au sol. Le texte ESD générique donne une résistance de 2.2 à 10 Φ board-to-board, tandis que les chapitres d'interface donnent 22 à 100 ); n'appliquent pas une valeur globale. Sélectionnez par la forme d'onde, la surtension et les tests d'erreur. Les boucliers et les puits de chaleur doivent également être contrôlés au niveau du système.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| Texte de référence empilé | PTH 4 couches; 1.6mm; 1oz |
| Exemple de ventilateur d'anneau extérieur | 4mil |
| Distance de bord du réseau sensible | ≥5mm |
| Distance de la source de l'horloge à la distance du résistor | < 400mil |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A Revue PCB : empilage, fanout, chemins de retour et protection · PDF 88](/assets/localized/figures/en/568370375255c495ad75.webp)](/assets/localized/figures/en/568370375255c495ad75.webp)

RK3528 · CN · PDF 88

[![RK3528 · RK3528 / RK3528A Examen des PCB : empilement, fanout, chemins de retour et protection · PDF 89](/assets/localized/figures/en/20a6fa5aa0c34d20fe39.webp)](/assets/localized/figures/en/20a6fa5aa0c34d20fe39.webp)

RK3528 · CN · PDF 89

[![RK3528A · RK3528 / RK3528A Revue PCB : empilage, fanout, chemins de retour et protection · PDF 88](/assets/localized/figures/en/8aa5397895ff874853b8.webp)](/assets/localized/figures/en/8aa5397895ff874853b8.webp)

RK3528A · CN · PDF 88

[![RK3528A · RK3528 / RK3528A Examen des PCB : empilement, fanout, chemins de retour et protection · PDF 89](/assets/localized/figures/en/ec98317b8dbba4f16126.webp)](/assets/localized/figures/en/ec98317b8dbba4f16126.webp)

RK3528A · CN · PDF 89

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A réseau et contrôle: RGMII, PHY, UART, I2C et PWM](/fr/articles/rk3528-rk3528a-ethernet-control-interfaces/)
- [RK3528 / RK3528A conception et production thermique: refroidissement, réécoulement et contrôle de l'humidité](/fr/articles/rk3528-rk3528a-thermal-assembly-storage/)
