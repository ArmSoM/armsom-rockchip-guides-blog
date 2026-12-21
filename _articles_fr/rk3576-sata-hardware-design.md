---
title: 'RK3576 Matériel SATA: partage PHY, couplage et puissance d''entraînement'
description: 'RK3576 Matériel SATA: partage PHY, couplage et puissance d''entraînement. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'RK3576 Matériel SATA: partage PHY, couplage et puissance d''entraînement. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-sata-hardware-design
slug: rk3576-sata-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p96.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 Matériel SATA: partage PHY, couplage et puissance d'entraînement

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.5; PCB SATA

## Un contrôleur SATA n'est pas une connexion complète {#a-sata-controller-is-not-a-complete-drive-connection}

Deux contrôleurs SATA 3.1 supportent 1.5/3/6Gbps. Le guide énumère les supports port-multiplicateur pour un maximum de cinq appareils, sous réserve de validation de logiciels, d'appareils et de bande passante. SATA0 actions PHY0 avec PCIe0; SATA1 actions PHY1 avec PCIe1/USB3 OTG1. La puissance de l'entraînement, le courant de rotation et les connecteurs sont séparés de la signalisation SATA.

## Ne pas copier le câblage PCIe RX {#do-not-copy-pcie-rx-wiring}

La référence SATA utilise un couplage 10nF sur TX et RX, de préférence 0201. La capacité de protection eSATA est au maximum de 0,4pF. CPDET/MPSWIT/CPPOD sont des commandes partagées sélectionnables, et non deux ensembles indépendants pour les deux ports. Vérifiez la tension d'IO ACTLED et les circuits externes d'entraînement.

## Inclure les câbles et les conditions d'approvisionnement les plus défavorables {#include-cables-and-worst-case-supply-conditions}

Préférez 100 Φ parcours différentiel. Lorsque le cumul empêche cela, le guide donne un plancher conditionnel de 90±10%; évaluer l'ensemble du chemin câble/récepteur. Préserver le sol, limiter les vias et placer la protection près des connecteurs. Testez la botte froide, les disques concomitants, les écritures soutenues et la récupération tout en mesurant le droop d'approvisionnement spin-up.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Taux | 1.5 / 3 / 6Gbps |
| TX + RX AC | 10nF |
| Insuffisance intra-paire | <6mil |
| Longueur du tracé | <6pouces |
| Aéroglisseur | ≥4W |
| Recommandé par comptage | ≤2 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 Matériel SATA : partage PHY, couplage et puissance d'entraînement · 2-85](/assets/rk3576-hardware-series-2/rk3576-en-p96.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p96.webp)

Original anglais · PDF 96 · 2-85

[![RK3576 Matériel SATA : partage PHY, couplage et puissance d'entraînement · 2-86](/assets/rk3576-hardware-series-2/rk3576-en-p97.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p97.webp)

Original anglais · PDF 97 · 2-86

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Conception PCIe : mode complexe racine, PHY partagés et alimentation des points de terminaison](/fr/articles/rk3576-pcie-hardware-design/)
- [RK3576 matériel de la caméra : regroupement CSI, modes DCPHY et séquençage d'alimentation](/fr/articles/rk3576-camera-hardware-design/)
