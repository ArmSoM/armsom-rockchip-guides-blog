---
title: 'RK3528 / RK3528A USB et PCIe: examen partagé de PHY et de canal'
description: 'RK3528 / RK3528A USB et PCIe: examen partagé de PHY et de canal. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A USB et PCIe: examen partagé de PHY et de canal. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-usb-pcie-design
slug: rk3528-rk3528a-usb-pcie-design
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
image: /assets/localized/figures/en/705dedf565baedc15edb.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528 / RK3528A USB et PCIe: examen partagé de PHY et de canal

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§2.3.4; PDF 55–61, 141–145**

## Choisissez la combinaison avant de dessiner les connecteurs {#choose-the-combination-before-drawing-connectors}

Deux PHY USB2 et un PCIe2.0/USB3 Combo PHY n'impliquent pas que tous les ports fonctionnent simultanément. Les guides listent USB2 HOST1 + USB2 OTG0 + PCIe2.0, ou USB2 HOST1 + USB3 OTG0. PCIe fonctionne comme CR. USB2 OTG0 est le chemin de téléchargement du firmware : conservez D+/D- et VBUSDET pour la production et le débogage même si le produit n'a pas de port USB utilisateur. Le firmware, l'arborescence des appareils et l'attribution schématique devraient partager une matrice de ressources.

## Pouvoir de révision, résiliation et protection ensemble {#review-power-termination-and-protection-together}

USB HOST 5V doit utiliser un interrupteur limité au courant avec au moins 22μF et 100nF filtrage. Pour les lecteurs portables, la source recommande plus de 100μF, suivi par des contrôles d'inrush et de capacité de commutation réels. Les données USB2 utilisent 2.2.; USB3 TX utilise 100nF, de préférence 0201, et les réserves RX 0. Lorsqu'il est utilisé, l'identifiant OTG nécessite une protection 100- et ESD. Le chapitre du circuit donne une capacité ESD USB3 ≤0,3pF alors que le tableau PCB donne ≤0,2pF. Gardez les deux références visibles, examinez le budget plus serré et validez la partie sélectionnée.

## Transformer les valeurs des PCB en contraintes explicites {#turn-pcb-values-into-explicit-constraints}

Les données PCIe utilisent des différences de 90.0 ± 10 %, des erreurs intra-pair <6mil, une longueur <6in; REFCLK utilise 100.0 ± 10 % et des erreurs <12mil, avec de préférence deux voies au plus. USB3 utilise 90-±10%, un mauvais ajustement <6mil, une longueur HOST <6in et un périphérique/OTG <5in, de préférence au plus deux vias. USB2 utilise 90-±10%, un mauvais ajustement <20mil et une longueur <6in; de préférence au plus quatre vias et jamais plus de six. L'entrée de correspondance entre les paires de PCIe est <6in sans explication de moment significative; ne le traitez pas comme un budget précis. Terrain de garde à la hauteur ≤ 300mil et préserver le terrain de référence continu.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| Impédance des données USB3 / PCIe | 90Ω ±10% |
| Impédance PCIe REFCLK | 100Ω ±10% |
| USB3 ESD: deux limites de source | ≤0,3pF / ≤0,2pF |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A USB et PCIe: examen partagé des PHY et des canaux · PDF 56](/assets/localized/figures/en/705dedf565baedc15edb.webp)](/assets/localized/figures/en/705dedf565baedc15edb.webp)

RK3528 · CN · PDF 56

[![RK3528 · RK3528 / RK3528A USB et PCIe: examen partagé des PHY et des canaux · PDF 60](/assets/localized/figures/en/3eccde420c5e5a12613c.webp)](/assets/localized/figures/en/3eccde420c5e5a12613c.webp)

RK3528 · CN · PDF 60

[![RK3528 · RK3528 / RK3528A USB et PCIe: examen partagé des PHY et des canaux · PDF 58](/assets/localized/figures/en/10806f723504e3bf6ea6.webp)](/assets/localized/figures/en/10806f723504e3bf6ea6.webp)

RK3528 · CN · PDF 58

[![RK3528A · RK3528 / RK3528A USB et PCIe: examen partagé des PHY et des canaux · PDF 56](/assets/localized/figures/en/697d73f83dc5d69536f6.webp)](/assets/localized/figures/en/697d73f83dc5d69536f6.webp)

RK3528A · CN · PDF 56

[![RK3528A · RK3528 / RK3528A USB et PCIe: examen partagé des PHY et des canaux · PDF 60](/assets/localized/figures/en/1f3e78347b2a74881ea8.webp)](/assets/localized/figures/en/1f3e78347b2a74881ea8.webp)

RK3528A · CN · PDF 60

[![RK3528A · RK3528 / RK3528A USB et PCIe: examen partagé des PHY et des canaux · PDF 58](/assets/localized/figures/en/35fa0d9a3552acdd8fe6.webp)](/assets/localized/figures/en/35fa0d9a3552acdd8fe6.webp)

RK3528A · CN · PDF 58

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO](/fr/articles/rk3528-rk3528a-storage-sdio-design/)
- [RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique](/fr/articles/rk3528-rk3528a-display-audio-design/)
