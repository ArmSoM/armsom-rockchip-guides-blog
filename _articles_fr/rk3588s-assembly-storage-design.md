---
title: 'Montage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson'
description: 'Montage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Montage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-assembly-storage-design
slug: rk3588s-assembly-storage-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- conception matérielle
- CM7s
- Sige7s
image: /assets/localized/figures/en/08ed03b27a5705dedf67.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Montage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §6–7

## Les limites de processus s'appliquent au paquet de puces {#process-limits-apply-to-the-chip-package}

Le profil de reflow couvre la puce RK3588S, pas la permission de reflower un module complet CM7S ou une carte Sige7S. Le stockage de référence de la soudure-colle est 2–10°C avec un réchauffement de 3 à 4 heures à température ambiante. L'ingénierie de production doit concilier alliage, flux, masse thermique de carte et limites de connecteur. Suivez les instructions de montage du produit pour les connexions de module.

## Trace l'exposition cumulative à l'humidité {#track-cumulative-moisture-exposure}

RK3588S est MSL3 avec une durée de vie de 168 heures à ≤30°C/60%RH. Enregistrez la carte d'humidité, l'heure d'ouverture et le stockage; le réétanchéité ne réinitialise pas automatiquement l'exposition. Le tableau 7-2 distingue la durée de vie du sol supérieure/inférieure à 72 heures et la température de cuisson, avec l'épaisseur du colis ≤1.4mm. La MSL1 row-.S 300°C est suspecte et n'est pas traitée ici comme une condition de production.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Durée de vie du sol MSL3 | 168h à ≤30°C /60%RH |
| Cuisson 125°C +10/-0°C (>72h / ≤72h dépassement) | 9h /7h |
| Cuisson 90°C +8/-0°C (>72h / ≤72h dépassement) | 33h /23h |
| Cuisson 40°C +5/-0°C (dépassement > 72h / ≤ 72h) | 13 jours /9 jours |
| Limite de la table de cuisson | Épaisseur ≤1.4mm |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Montage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson · 6-4](/assets/localized/figures/en/08ed03b27a5705dedf67.webp)](/assets/localized/figures/en/08ed03b27a5705dedf67.webp)

Original chinois · PDF 238 · 6-4

[![Montage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson · 7-2](/assets/localized/figures/en/4049e952506b2916141d.webp)](/assets/localized/figures/en/4049e952506b2916141d.webp)

Original chinois · PDF 240 · 7-2

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S ESD et EMI: protection de l'interface et chemins de retour](/fr/articles/rk3588s-esd-emi-hardware-design/)
