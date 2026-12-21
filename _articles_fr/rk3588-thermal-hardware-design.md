---
title: 'Conception thermique RK3588: résistance de référence et validation du système'
description: 'Conception thermique RK3588 : résistance de référence et validation du système. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Conception thermique RK3588 : résistance de référence et validation du système. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-thermal-hardware-design
slug: rk3588-thermal-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p293.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Conception thermique RK3588: résistance de référence et validation du système

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §4

## La simulation n'est pas une hausse de température du module {#simulation-is-not-module-temperature-rise}

Le tableau 4-1 provient d'un emballage spécifié et du modèle JEDEC fini-élément PCB: 101×114mm, 1.6mm, dix couches, pas de dissipateur de chaleur. Ne l'appliquez pas directement à AIM7, un porte-porte LM7 ou un boîtier Sige7. ΦJA, γJB et φJC utilisent différents points de référence et ne sont pas des entrées de dissipateur de chaleur interchangeables.

## Valider les chemins thermiques et la protection {#validate-thermal-paths-and-protection}

Vérifiez l'interface, le réceptacle, l'enceinte et les voies ambiantes, la pression de montage et l'isolation électrique. L'espacement 20–50mm RK3588/RK806 est une référence de tableau, et non une instruction pour modifier les internes du module. Tester la charge de travail, la fréquence, la température et la latence d'application avec la politique thermique BSP réelle; la protection invalidante ne démontre pas la performance.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Source: αJA / αJB / αJC | 8.7 / 3.5 / 0.12 °C/W; simulation |
| Source PCB | 101×114mm; 1.6mm; 10 couches |
| Espacement des références PMIC–SoC | RK3588–RK806: 20–50mm |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 conception thermique: résistance de référence et validation du système · 4-1](/assets/rk3588-hardware-series/rk3588-en-p293.webp)](/assets/rk3588-hardware-series/rk3588-en-p293.webp)

Original anglais · PDF 293 · 4-1

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 puissance PCB et PDN: cuivre, retourne et découplage](/fr/articles/rk3588-power-pcb-pdn-design/)
- [RK3588 ESD et EMI: protection de l'interface et chemins de retour](/fr/articles/rk3588-esd-emi-hardware-design/)
