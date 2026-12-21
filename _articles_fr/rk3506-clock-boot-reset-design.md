---
title: 'Système minimum RK3506 : horloges, réinitialisation et récupération'
description: 'Système minimum RK3506 : horloges, réinitialisation et récupération. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-clock-boot-reset-design
slug: rk3506-clock-boot-reset-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/21a76a0012720e82dfd6.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Système minimum RK3506 : horloges, réinitialisation et récupération

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

**RK3506 Conception du matériel Guide_V1.0_20240904_CN.pdf** · §2.1.1–2.1.5; §2.3.2; §3.3.1

## 24MHz et l'horloge de sommeil {#24mhz-and-the-sleep-clock}

Gardez la résistance 22-. dans OSC_XOUT et ne changez pas arbitrairement la résistance 1M-. Les condensateurs de charge illustrés 18pF appartiennent au cristal de référence, pas à tous les cristaux : calculez-les à partir de CL et de parasites. Conserver la tolérance à la température ambiante dans les limites de ±20ppm; il est recommandé de condensateurs C0G/NP0 et de cristaux à quatre broches. Placez le cristal près du même côté, gardez les voies non reliées hors de sa projection et de la région XIN/XOUT, maintenez le sol adjacent continu et cuquez le garde tous les 200 à 300mil.

## Correspondance avec l'architecture de puissance {#match-reset-to-the-power-architecture}

Le NPOR est actif faible. Placez son filtre 10nF à la broche plutôt que de filtrer uniquement au bouton distant. Un chien de garde externe à courant ouvert se connecte au NPOR dans un design d'alimentation discrète; le système RK801-1 implique également TSADC_CTRL comme indiqué dans le circuit de référence. TSADC_CTRL est fixé à RM_IO21 et ne peut pas être déplacé. Correspond à la tension du domaine IO. Avant d'arrêter 24MHz, vérifiez que la source de sillage ne dépend pas de celle-ci. 32.768kHz externe nécessite ±30ppm, 45–55% de travail et d'amplitude de 0,7×VDD à VDD.

## Garder la récupération accessible {#keep-recovery-accessible}

SARADC_IN0 est réservé à la sélection des démarrages, et non à une entrée générale; la configuration LEVEL1 mise à la terre entre dans Maskrom. Gardez l'entrée de récupération SARADC_IN1 tirée vers 1.8V à 10k-. Les broches ADC usagées ont besoin de 1nF près de la SoC; le chemin du bouton passe la protection ESD avant 100. USB OTG0 est le port de téléchargement implémenté dans ce guide. Bien que SPI2APB apparaît dans la table de démarrage, le texte indique que son logiciel n'a pas encore été développé : ne remplacez pas le chemin de récupération USB avec lui. Enregistrez les rails, 24MHz, NPOR, sortie série et dénombrement PC pendant le transfert.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Système minimum RK3506 : horloges, réinitialisation et récupération · PDF 20](/assets/localized/figures/en/21a76a0012720e82dfd6.webp)](/assets/localized/figures/en/21a76a0012720e82dfd6.webp)

PDF 20

[![Système minimum RK3506 : horloges, réinitialisation et récupération · PDF 24](/assets/localized/figures/en/933351f5e3da0a514cee.webp)](/assets/localized/figures/en/933351f5e3da0a514cee.webp)

PDF 24

[![Système minimum RK3506 : horloges, réinitialisation et récupération · PDF 25](/assets/localized/figures/en/a57d4c1073e93e4e0d93.webp)](/assets/localized/figures/en/a57d4c1073e93e4e0d93.webp)

PDF 25

[![Système minimum RK3506 : horloges, réinitialisation et récupération · PDF 54](/assets/localized/figures/en/c6fdc238d23dfa8e2a8a.webp)](/assets/localized/figures/en/c6fdc238d23dfa8e2a8a.webp)

PDF 54

[![Système minimum RK3506 : horloges, réinitialisation et récupération · PDF 100](/assets/localized/figures/en/a247c7b91490f3ecc044.webp)](/assets/localized/figures/en/a247c7b91490f3ecc044.webp)

PDF 100

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3506-hardware-design-series/)
- [Domaines de puissance RK3506: limites G2, B/J et porteuse](/fr/articles/rk3506-power-domains-design/)
- [RK3506 DDR, eMMC et FSPI: circuits et routage](/fr/articles/rk3506-ddr-storage-hardware-design/)
- [Display RK3506, USB et RM_IO allouement](/fr/articles/rk3506-display-usb-io-design/)
- [RK3506 conception audio: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/)
- [Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes](/fr/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 examen thermique, ESD et de production](/fr/articles/rk3506-thermal-esd-production-design/)
