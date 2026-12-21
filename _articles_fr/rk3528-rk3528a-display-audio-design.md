---
title: 'Affichage et audio RK3528 / RK3528A: HDMI, CVBS, STI et la disposition analogique'
description: 'Affichage et audio RK3528 / RK3528A: HDMI, CVBS, STI et la disposition analogique. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'Affichage et audio RK3528 / RK3528A: HDMI, CVBS, STI et la disposition analogique. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-display-audio-design
slug: rk3528-rk3528a-display-audio-design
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
image: /assets/localized/figures/en/ea744a874a77adaef97d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Affichage et audio RK3528 / RK3528A: HDMI, CVBS, STI et la disposition analogique

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§2.3.5-2.3.7; §3.3 HDMI/AODEC/audio; PDF 62–75, 143, 148–149**

## Lire la capacité HDMI avec son circuit {#read-hdmi-capability-together-with-its-circuit}

Le VOP a deux ports de sortie et les guides montrent les chemins HDMI et CVBS. HDMI2.0 TX atteint 4K@60Hz avec RGB/YCbCr444/YCbCr420 jusqu'à 10bits. HDMI_REXT nécessite 1k-. 1% pour se poser près de la SoC; ne pas la modifier arbitrairement. Les broches HPD et DDC sont décrites comme tolérantes à 5V, alors que CEC est 3.3V : cela ne rend pas toutes les broches associées compatibles à IO 5V. Placez 1k-. dans HPD au connecteur et réservez une traction de 100k-. Validez le comportement d'alimentation et le branchement à chaud de 5V.

## Options d ' ajustement des réserves pour la conformité {#reserve-adjustment-options-for-compliance}

La source indique que la portion analogique HDMI a été conçue pour HDMI2.1 mais décrit la fonction exposée comme HDMI2.0; ce n'est pas une preuve des fonctionnalités de HDMI2.1. Pour les bords rapides du TMDS, il suggère 1pF optionnel pour se poser sur les données P/N, 4.7. . en série et un étranglement à mode commun d'horloge, peuplé selon les résultats de l'oeil et de l'IME. Les références aux PCB sont 100±10%, inadéquation intra-paire <6mil, inter-pair <480mil, longueur <5in, capacité ESD ≤0,2pF et de préférence au plus deux vias. La STI est une entrée transport-stream; un CIF mal étiqueté de table n'établit pas d'interface caméra.

## Examiner séparément l'audio analogique et numérique {#review-analog-and-digital-audio-separately}

Les sorties analogiques ACODEC ont besoin d'un amplificateur pour conduire des haut-parleurs. L'enregistrement peut utiliser des microphones PDM, des CDA I2S/PDM externes ou un codec séparé. Les traces analogiques ACODEC/CVBS doivent dépasser 12mil, référencer une couche de sol continue et éviter le DDR, les inducteurs de commutation et RF. Placez CVBS 75-. près de la SoC et filtrez près du connecteur AV; gardez l'audio gauche et droit séparément. Les horloges audionumériques utilisent la topologie source 22-. et chaîne de maisy-chaîne pour plusieurs appareils; les deux horloges dans un groupe PDM peuvent réduire la branchement lorsque les broches le permettent. Tester les canaux individuellement, puis mesurer le bruit avec l'affichage et l'activité sans fil.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| HDMI_REXT | 1kΩ ±1% |
| Impédance différentielle HDMI | 100Ω ±10% |
| Longueur de l ' indicateur HDMI | <5in |
| Fin de la SCV | 75Ω |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 63](/assets/localized/figures/en/ea744a874a77adaef97d.webp)](/assets/localized/figures/en/ea744a874a77adaef97d.webp)

RK3528 · CN · PDF 63

[![RK3528 · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 74](/assets/localized/figures/en/642c89dec802a4bf63aa.webp)](/assets/localized/figures/en/642c89dec802a4bf63aa.webp)

RK3528 · CN · PDF 74

[![RK3528 · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 64](/assets/localized/figures/en/f14a3918ea7479803179.webp)](/assets/localized/figures/en/f14a3918ea7479803179.webp)

RK3528 · CN · PDF 64

[![RK3528 · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 66](/assets/localized/figures/en/3873584783ab0d401369.webp)](/assets/localized/figures/en/3873584783ab0d401369.webp)

RK3528 · CN · PDF 66

[![RK3528A · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 63](/assets/rk3528-hardware-series/rk3528a-p63.webp)](/assets/rk3528-hardware-series/rk3528a-p63.webp)

RK3528A · CN · PDF 63

[![RK3528A · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 74](/assets/localized/figures/en/3ca15da5ba147a83f1fa.webp)](/assets/localized/figures/en/3ca15da5ba147a83f1fa.webp)

RK3528A · CN · PDF 74

[![RK3528A · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 64](/assets/localized/figures/en/af2f8fb98a570a78a421.webp)](/assets/localized/figures/en/af2f8fb98a570a78a421.webp)

RK3528A · CN · PDF 64

[![RK3528A · RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique · PDF 66](/assets/localized/figures/en/dd25e13cad974628b09f.webp)](/assets/localized/figures/en/dd25e13cad974628b09f.webp)

RK3528A · CN · PDF 66

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A USB et PCIe: examen partagé de PHY et de canaux](/fr/articles/rk3528-rk3528a-usb-pcie-design/)
- [RK3528 / RK3528A réseau et contrôle: RGMII, PHY, UART, I2C et PWM](/fr/articles/rk3528-rk3528a-ethernet-control-interfaces/)
