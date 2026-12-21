---
title: 'Tableau de microphones RK3308 : analogique, I2S, PDM et loopback'
description: 'Les réseaux de microphone RK3308 : analogique, I2S, PDM et loopback. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3308-audio-array-hardware-design
slug: rk3308-audio-array-hardware-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- P2pro
tags:
- RK3308
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/2d04bfe2230db6369bd5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Tableau de microphones RK3308 : analogique, I2S, PDM et loopback

Basé sur le guide de conception de matériel RK3308 V1.0 (2018-09-14), avec la note de compatibilité 2023 V1.1 utilisée pour identifier les limites des variantes. P2 Pro utilise RK3308B-S; la référence historique ne remplace pas sa conception de carte. Cet article n'est pas une traduction page par page. Les valeurs de source ne sont pas des mesures ArmSoM. Vérifiez les interfaces réelles, SDK/BSP, noyau et firmware pour la révision du tableau.

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.3

## Alignez les canaux analogiques avec l'algorithme {#align-analog-channels-with-the-algorithm}

Le RK3308 original fournit huit canaux ADC et deux canaux DAC. L'exemple de six microphones/deux haut-parleurs utilise MIC3–MIC8 pour la capture et MIC1–MIC2 pour le loopback. Chacun des deux sorties de MICBIAS fournit 3mA; la référence divise six microphones uniformément, mais le courant réel du microphone est toujours important. Line Out alimente un amplificateur externe et ne doit pas être traité comme une sortie de puissance de haut-parleur. HP Out PHONE_DET est 1.8V quand élevé. Vérifiez les schémas P2 Pro pour les canaux et connecteurs exposés.

## Ne pas doubler les ressources I2S et PDM {#do-not-double-count-i2s-and-pdm-resources}

I2S0_2CH, I2S0_8CH et I2S1_8CH sont trois interfaces indépendantes avec support maître/esclave, jusqu'à 192kHz et 16–32bit dans la source. I2S1_8CH M0/M1 sont des alternatives de mux, pas deux interfaces. PDM a un contrôleur et un seul de M0/M1/M2 peut être sélectionné. Chaque SDI peut transporter deux microphones ; vérifiez la polarité L/R du microphone. Pour la capture vocale continue en veille, le guide recommande PDM_8CH_CLK_S_M2 au lieu de CLK_M_M2, qui s'arrête pendant le sommeil. Une horloge continue ne prouve pas que le SDK implémente un algorithme de sillage complet.

## Choisissez loopback pour la sortie de l'amplificateur {#choose-loopback-for-the-amplifier-output}

Un amplificateur numérique peut former une boucle de sortie/retour I2S. Le loopback analogique nécessite une atténuation, un filtrage et un blocage DC. Utiliser le schéma de diviseur source lorsque la sortie de classe D est filtrée par LC, ou sa référence RC de deuxième ordre sans LC. La source nécessite une tension continue à A/B inférieure à 500mV : ne jamais connecter la puissance de sortie d'un haut-parleur directement à un ADC. Le condensateur de couplage RC de deuxième ordre plus SoC forme environ un passe-bande 22Hz–22kHz; vérifier les valeurs de l'amplificateur réel. Protégez les ouvertures de microphone avec ESD local. Enregistrez d'abord chaque canal, en vérifiant l'ordre physique, la polarité et le niveau, puis testez la concordance de lecture, l'annulation de l'écho et le sommeil/éveil.

## Microphone source et allocation de boucle {#source-microphone-and-loopback-allocation}

| Demande | Entrée du microphone | Loopback |
| --- | --- | --- |
| 6 MIC + 2 Président | MIC3–MIC8 | MIC1–MIC2 |
| 6 MIC + 1 Président | MIC3–MIC8 | MIC1 |
| 5 MIC + 2 Président | MIC4–MIC8 | MIC1–MIC2 |
| 5 MIC + 1 Président | MIC4–MIC8 | MIC3 |
| 4 MIC + 2 Président | MIC5–MIC8 | MIC3–MIC4 |
| 4 MIC + 1 Président | MIC5–MIC8 | MIC3 |
| 3 MIC + 1 Président | MIC6–MIC8 | MIC5 |
| 2 MIC + 1 Président | MIC7–MIC8 | MIC5 |

Source: tableau 2-10, PDF33. Préservez les différentes affectations loopback plutôt que de normaliser tout en MIC1/2. Il s'agit d'une référence en silicium, et non de la preuve que P2 Pro expose ou valide chaque combinaison.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Tableau de microphones RK3308 : analogique, I2S, PDM et loopback · PDF 33](/assets/localized/figures/en/2d04bfe2230db6369bd5.webp)](/assets/localized/figures/en/2d04bfe2230db6369bd5.webp)

PDF 33

[![Les réseaux de microphones RK3308 : analogiques, I2S, PDM et loopback · PDF 34](/assets/localized/figures/en/56220819769743100bfb.webp)](/assets/localized/figures/en/56220819769743100bfb.webp)

PDF 34

[![Tableau de microphones RK3308 : analogique, I2S, PDM et loopback · PDF 39](/assets/localized/figures/en/854f1f4f509cbfc355b7.webp)](/assets/localized/figures/en/854f1f4f509cbfc355b7.webp)

PDF 39

[![Les réseaux de microphone RK3308 : analogique, I2S, PDM et loopback · PDF 40](/assets/localized/figures/en/e060588d491b7ebf9b92.webp)](/assets/localized/figures/en/e060588d491b7ebf9b92.webp)

PDF 40

[![Les réseaux de microphone RK3308 : analogique, I2S, PDM et loopback · PDF 41](/assets/localized/figures/en/3632dc592f524faeaf56.webp)](/assets/localized/figures/en/3632dc592f524faeaf56.webp)

PDF 41

[![Les réseaux de microphone RK3308 : analogique, I2S, PDM et loopback · PDF 42](/assets/localized/figures/en/52c0765a78d905888a7b.webp)](/assets/localized/figures/en/52c0765a78d905888a7b.webp)

PDF 42

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro) · [P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3308-hardware-design-series/)
- [Support et stockage RK3308: horloges, FLASH_SEL et récupération](/fr/articles/rk3308-clock-boot-storage-design/)
- [RK3308 puissance et DDR: rails, variantes de secours et S](/fr/articles/rk3308-power-ddr-hardware-design/)
- [RK3308 périphériques: USB, RMII, affichage et débogage](/fr/articles/rk3308-usb-network-peripheral-design/)
- [RK3308 examen thermique, ESD et de production](/fr/articles/rk3308-thermal-esd-production-design/)
