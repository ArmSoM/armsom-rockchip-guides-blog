---
title: 'Montage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson'
description: 'Montage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Montage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-assembly-storage-design
slug: rk3588-assembly-storage-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p301.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Montage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §6–7

## Les valeurs du processus appartiennent au paquet {#process-values-belong-to-the-package}

Le profil de reflow du guide concerne la puce RK3588, pas l'autorisation universelle de reflower un module ArmSoM assemblé. Sa référence de pâte est le stockage à 2–10°C et 3–4 heures de récupération de température ambiante avec des enregistrements. Confirmer les limites de masse thermique et de composants en alliage, flux et carte avec la fabrication. L'assemblage LM7 LGA nécessite le profil de niveau du module.

## Trace l'exposition cumulative à l'humidité {#track-cumulative-moisture-exposure}

RK3588 est MSL3 avec une durée de vie de 168 heures à ≤30°C/60%RH. Enregistrez la carte d'humidité, l'heure d'ouverture et le stockage; le réétanchéité ne réinitialise pas automatiquement l'exposition. Le tableau 7-2 distingue la durée de vie du sol supérieure/inférieure à 72 heures et la température de cuisson, avec l'épaisseur du colis ≤1.4mm. La MSL1 row-.S 300°C est suspecte et n'est pas traitée ici comme une condition de production.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Durée de vie du sol MSL3 | 168h à ≤30°C /60%RH |
| Cuisson 125°C +10/-0°C (>72h / ≤72h dépassement) | 9h /7h |
| Cuisson 90°C +8/-0°C (>72h / ≤72h dépassement) | 33h /23h |
| Cuisson 40°C +5/-0°C (dépassement > 72h / ≤ 72h) | 13 jours /9 jours |
| Limite de la table de cuisson | Épaisseur ≤1.4mm |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Montage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson · 6-4](/assets/rk3588-hardware-series/rk3588-en-p301.webp)](/assets/rk3588-hardware-series/rk3588-en-p301.webp)

Original anglais · PDF 301 · 6-4

[![Montage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson · 7-2](/assets/rk3588-hardware-series/rk3588-en-p303.webp)](/assets/rk3588-hardware-series/rk3588-en-p303.webp)

Original anglais · PDF 303 · 7-2

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 ESD et EMI: protection de l'interface et chemins de retour](/fr/articles/rk3588-esd-emi-hardware-design/)
