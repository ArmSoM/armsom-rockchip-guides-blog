---
title: 'Conception de RK3576 PCIe: mode racine-complexe, PHYs partagés et puissance de sortie'
description: 'Conception de RK3576 PCIe : mode racine-complexe, PHYs partagés et puissance de sortie. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Conception de RK3576 PCIe : mode racine-complexe, PHYs partagés et puissance de sortie. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-pcie-hardware-design
slug: rk3576-pcie-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p98.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Conception de RK3576 PCIe: mode racine-complexe, PHYs partagés et puissance de sortie

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.6; PCB PCIe

## Allocate d'abord les ressources de l'interface {#allocate-interface-resources-first}

RK3576 fournit deux complexes racine PCIe 2.1 x1, sans mode de fin d'année. PCIe0 actions Combo PHY0 avec SATA0; PCIe1 actions Combo PHY1 avec SATA1 et USB3 OTG1. Sélectionnez la fonction produit avant d'attribuer des connecteurs, des horloges et l'arborescence de l'appareil. Les fonctions partagées ne peuvent pas être ajoutées ensemble comme des ports disponibles simultanément.

## Pins de commande et raccords {#control-pins-and-coupling}

Utiliser 100nF sur TX, connexions RX directes et câblage de référence REFCLK avec sa direction contrôlée. CLKREQN doit utiliser la fonction dédiée, et non un GPIO ordinaire. PERSTN, WAKEN et PRSNT peuvent utiliser des GPIO appropriés selon le guide. Les signaux standard de contrôle des fentes sont 3.3V; vérifiez le domaine SoC IO sélectionné. Appliquer la puissance de PHY inutilisée et le traitement de l'arbre de l'appareil seulement lorsque la PHY entière est inutilisée.

## Le dénombrement n'est que le premier contrôle {#enumeration-is-only-the-first-check}

Les paires de données utilisent 85 γ et les horloges de référence 100 Φ; ne pas appliquer une règle d'impédance aux deux. Vérifiez l'alimentation du point de départ, réinitialisez la sortie, l'horloge de référence et la récupération de faible puissance avant de maintenir le DMA. Enregistrer la largeur, la vitesse et les erreurs négociées. Un dénombrement unique réussi n'établit pas de stabilité à long terme du stockage ou du réseau.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Données Zdiff | 85Ω ±10% |
| REFCLK Zdiff | 100Ω ±10% |
| Données intra-paire | <6mil |
| REFCLK à la paire | < 12mil |
| Longueur du tracé | <6pouces |
| TX AC | 100nF ±20% |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Conception de RK3576 PCIe : mode racine-complexe, PHYs partagés et puissance de sortie · 2-87](/assets/rk3576-hardware-series-2/rk3576-en-p98.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p98.webp)

Original anglais · PDF 98 · 2-87

[![Conception de RK3576 PCIe : mode racine-complexe, PHYs partagés et puissance de sortie · 2-90](/assets/rk3576-hardware-series-2/rk3576-en-p99.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p99.webp)

Original anglais · PDF 99 · 2-90

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Cartes SD et SDIO Wi-Fi : commutation de tension, alimentation et disposition RF](/fr/articles/rk3576-sdio-wifi-hardware/)
- [RK3576 Matériel SATA : partage PHY, couplage et alimentation du lecteur](/fr/articles/rk3576-sata-hardware-design/)
