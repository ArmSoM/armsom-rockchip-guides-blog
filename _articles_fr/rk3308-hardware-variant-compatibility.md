---
title: 'Variantes matérielles RK3308 : vérifier la compatibilité des projets audio P2 Pro'
description: Utilisez la comparaison V1.1 pour examiner les fournitures de version GF et SMIC S, la force d'entraînement, la sélection PMIC et les composants USB.
excerpt: Utilisez la comparaison V1.1 pour examiner les fournitures de version GF et SMIC S, la force d'entraînement, la sélection PMIC et les composants USB.
translation_key: rk3308-hardware-variant-compatibility
slug: rk3308-hardware-variant-compatibility
lang: fr
date: '2026-11-09'
last_modified_at: '2026-12-01'
author: Rédaction ArmSoM
category: production
products:
- P2pro
tags:
- Rockchip
- ArmSoM
- conception matérielle
image: /assets/hardware-design-series/rk3308-hardware-variant-compatibility-en.svg
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Variantes matérielles RK3308 : vérifier la compatibilité des projets audio P2 Pro

![Guide de lecture](/assets/hardware-design-series/rk3308-hardware-variant-compatibility-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Chip de poche:** `RK3308系列芯片硬件电路兼容设计与差异化说明_V1.1_20230728_CN.pdf` · V1.1 · §1–7

## La compatibilité des broches ne fige pas le circuit {#pin-compatibility-does-not-freeze-the-circuit}

La source regroupe RK3308B/H en tant que GF et RK3308B-S/H-S en tant que variantes SMIC. Les positions de boule compatibles nécessitent toujours des modifications de circuit et de logiciel associées. P2 Pro utilise RK3308B-S; c'est un fond pour l'évaluation de la conception, et non une instruction pour modifier un P2 Pro fini.

## Quatre différences importantes {#four-important-differences}

| Zone | État des sources | Mesures à prendre |
| --- | --- | --- |
| Barres typiques | §1 montre 1.0V versus 0.9V pour les rails, y compris VDD_LOG et VDD_CORE | Tables de correspondance topologie, BOM et fréquence-tension |
| IO lecteur | GF a 4 réglages; SMIC a 7 | Les étiquettes égales mA n'impliquent pas un lecteur de conversion égal; mesurez les formes d'onde chargées |
| PMIC | RK816B-3 pour GF; RK816B-6 pour les modèles de référence S | Vérifiez le suffixe, la tension par défaut et le séquençage ensemble |
| USB_EXTR | GF C15 utilise 133R 1%; SMIC C15 est NC | La référence R1400 est inhabitée, son designateur n'est pas universel |

Les tensions typiques ne sont pas des limites de fonctionnement complètes. La section 4 décrit séparément les valeurs par défaut et les modifications de composants. Correspond au schéma, BOM peuplé et logiciel.

## Configuration de puissance et d'entraînement correspondant à l'IO {#match-io-power-and-drive-configuration}

Déterminer le rail réellement connecté avant de définir le domaine logiciel. Les positions de résistance facultatives ne signifient pas que chaque branche est peuplée. Un lecteur faible peut causer des bords lents et des erreurs de niveau; un lecteur excessif peut causer des dépassements et des sonneries. Testez à nouveau la charge réelle après avoir changé de périphériques, de traces ou de silicium.

## Les rails fusionnés ont des limites de fréquence spécifiques {#merged-rails-have-specific-frequency-limits}

Pour la VDD_CORE/VDD_LOG donnée fusionnée alimentation discrète, §6 liste GF à 1.1V et 912MHz, et SMIC à 1.0V et 816MHz. Ces limites appartiennent à cette topologie, pas toutes les RK3308 ou P2 Pro. Ne les confondez pas avec des modèles de rails séparés ou avec la fréquence annoncée par un conseil.

## Valider le produit audio {#validate-the-audio-product}

Utilisez P2 Pro pour établir des logiciels de capture, de lecture, de stockage et de réseautage. Après avoir changé de matériel, tester le bruit audio, les transferts simultanés, la stabilité USB, le démarrage à froid et suspendre la récupération. Préserver les marques de puces, BOM, firmware et formes d'onde pour diagnostiquer les défaillances dépendantes de la révision.

## Illustration source {#source-illustration}

[![Graphique des sources — rk3308](/assets/hardware-design-series/rk3308-en.webp)](/assets/hardware-design-series/rk3308-en.webp)

Illustration conservée dans la langue du document anglais d’origine. Elle représente une conception de référence, pas le schéma d’une carte ArmSoM.

`RK3308 Series Chips Hardware Circuit Compatibility Design and Differentiation Explanation_V1.1_20230728_EN.pdf` · PDF p. 11.

## Produits et ressources de développement {#products-and-development-resources}

- **P2 Pro** — [Page produit](https://www.armsom.org/product-page/p2pro) · [Documentation](https://docs.armsom.org/armsom-p2pro)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)

## Continuer la lecture {#continue-reading}

- [Série de conception matérielle RK3308](/fr/articles/rk3308-hardware-design-series/)
