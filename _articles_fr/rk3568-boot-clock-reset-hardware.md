---
title: 'Système minimum RK3568 : horloges, réinitialisation, démarrage et débogage'
description: 'Système minimum RK3568 : horloges, réinitialisation, démarrage et débogage — Circuits basés sur la source, contraintes d''interface, limites PCB et validation.'
translation_key: rk3568-boot-clock-reset-hardware
slug: rk3568-boot-clock-reset-hardware
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- conception matérielle
- PCB
image: /assets/localized/figures/en/cc5eb92bd99dc2865836.webp
excerpt: 'Système minimum RK3568 : horloges, réinitialisation, démarrage et débogage — Circuits basés sur la source, contraintes d''interface, limites PCB et validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Système minimum RK3568 : horloges, réinitialisation, démarrage et débogage

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.1.1–2.1.6; §2.3.2; §3.2.1 · PDF 20-25, 72, 141-142**

## Commencez par un système récupérable {#start-with-a-recoverable-system}

Consultez l'horloge 24MHz, réinitialisez, rails, stockage de démarrage, télécharger USB et debug UART comme une chaîne. L'ordre de démarrage source est le NOR série (FSPI), NAND série (FSPI), NAND, eMMC, puis SDMMC0. Lorsque aucun ne contient de code de démarrage valide, téléchargement utilise USB3_OTG0_DP/DM; préserver VBUSDET aussi. Même un produit sans port USB orienté vers l'utilisateur a besoin d'un chemin de fabrication et de récupération.

## Ne pas copier le cristal en s'envoyant aveuglément {#do-not-copy-crystal-loading-blindly}

La résistance XOUT24M série est 22. pour la limitation du courant, avec 1M. Entre XOUT24M et XIN24M. Le 18pF illustré appartient au cristal de référence: sélectionnez des condensateurs à partir de CL et de parasites réels, de préférence C0G/NP0. Une horloge 1.8V active entre dans XIN24M avec XOUT24M ouvert. Placer le cristal près de la SoC du même côté, maintenir le sol adjacent continu et garder d'autres traces hors de sa projection; l'intervalle sol-via référence est de 200 à 300mil.

## Stabiliser la remise en marche et les straps avant le démarrage {#stabilize-reset-and-straps-before-boot}

NPOR est AH27, faible actif, avec 100nF près de la broche. Correspondez à la mise à niveau de la réinitialisation à PMUIO1 et utilisez un superviseur à écoulement ouvert. La source indique que 100 cycles à 24MHz, au moins 4µs; 100/24MHz est environ 4.17µs. Satisfaire aux exigences du cycle sans arrondir. FLASH_VOL_SEL doit être 1 pour VCCIO2=1.8V et 0 pour 3.3V. SDMMC0_DET=0 sélectionne SDMMC0; 1 sélectionne ARM JTAG.

## Gardez les limites de débogage et de réserve explicites {#keep-debug-and-standby-boundaries-explicit}

Conserver les résistances 100 . et TVS sur UART2_RX_M0/TX_M0 - Oui. Page 25 imprime le taux de baud comme « 1500000M » ; ceci est enregistré comme un problème source, pas un réglage en série utilisable. Vérifiez la configuration réelle du chargeur/U-Boot. Avant de désactiver 24MHz , vérifier que les sources de réveil n'en ont pas besoin. Préserver SARADC_VIN0 10k- 1.8V - Oui. L'entrée de la clé de récupération dans Loader dépend du firmware correspondant présent et ne doit pas être confondu avec Maskrom.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| 24MHz | ±20ppm; 1.8V; ESR ≤40. |
| 32.768kHz | ±30ppm; 50 %; 0,65×VDD ... VDD+0.3V (PMUIO2) |
| NPOR | 100 × (1/24MHz) -4.17µs; 100nF |
| FLASH_VOL_SEL | 1 → 1.8V; 0 → 3.3V |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![Système minimum RK3568: horloges, réinitialisation, démarrage et débogage — Guide matériel chinois, PDF 20](/assets/localized/figures/en/cc5eb92bd99dc2865836.webp)](/assets/localized/figures/en/cc5eb92bd99dc2865836.webp)

Guide du matériel chinois · PDF 20

[![Système minimum RK3568: horloges, réinitialisation, démarrage et débogage — Guide matériel chinois, PDF 22](/assets/localized/figures/en/1d9ae64a8bf7c739ed8c.webp)](/assets/localized/figures/en/1d9ae64a8bf7c739ed8c.webp)

Guide du matériel chinois · PDF 22

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [RK3568 domaines de puissance et d'IO: RK809-5, rails discrets et veille](/fr/articles/rk3568-power-io-domain-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
