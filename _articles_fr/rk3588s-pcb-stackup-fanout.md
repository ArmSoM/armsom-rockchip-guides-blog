---
title: 'Compilation et élimination de RK3588S : HDI versus trou de trou'
description: 'Compilation et fanout RK3588S : HDI versus trou de travers. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Compilation et fanout RK3588S : HDI versus trou de travers. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-pcb-stackup-fanout
slug: rk3588s-pcb-stackup-fanout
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
image: /assets/localized/figures/en/074630295292d5e11b94.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Compilation et élimination de RK3588S : HDI versus trou de trou

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §3.1-3.2

## Les deux références utilisent un HDI de deuxième ordre {#both-references-use-second-order-hdi}

Le guide RK3588S présente un HDI de 10 couches et 8 couches de seconde commande, et non l'exemple de trou de 8 couches RK3588. L'épaisseur de référence est 1.6mm; gardez les signaux adjacents au sol et la pile symétrique. Page 147 appelle incorrectement le bas de la pile à huit couches L9. Vérifiez le diagramme et la pile de manufacturier au lieu de copier cette étiquette.

## Échapper séparément à l'acheminement de la carte porteuse {#separate-bga-escape-from-carrier-routing}

Les deux rangées de boules extérieures peuvent s'échapper sur la couche supérieure; minimiser les transitions pour des interfaces rapides. La largeur réelle, les microvias, les vias enterrés et les antipads dépendent de la fabrication et des calculs d'impédance. Un porte-avions CM7S relie les connecteurs de module plutôt que de dupliquer l'échappement de RK3588S BGA. Examiner le module combiné, connecteur et canal porte-conduit.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Empilements de référence | HDI de 10 couches / 8 couches second ordre |
| Exemple d'épaisseur de la carte | 1.6mm |
| Portée de la longueur du routage | PCB + vias + emballage |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![empilement et ventilateur RK3588S : HDI versus trou de travers · 3-1](/assets/localized/figures/en/074630295292d5e11b94.webp)](/assets/localized/figures/en/074630295292d5e11b94.webp)

Original chinois · PDF 147 · 3-1

[![Empilement et ventilateur RK3588S : HDI versus trou de travers · 3-3](/assets/rk3588s-hardware-series/rk3588s-cn-p148.webp)](/assets/rk3588s-hardware-series/rk3588s-cn-p148.webp)

Original chinois · PDF 148 · 3-3

[![empilement et ventilateur RK3588S : HDI versus trou de travers · 3-5](/assets/localized/figures/en/44a0956bdd4eb8b7772a.webp)](/assets/localized/figures/en/44a0956bdd4eb8b7772a.webp)

Original chinois · PDF 149 · 3-5

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S UART, SPI, CAN, I2C et PWM attribution](/fr/articles/rk3588s-serial-control-hardware/)
- [RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s](/fr/articles/rk3588s-high-speed-pcb-review/)
