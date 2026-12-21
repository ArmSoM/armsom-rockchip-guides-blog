---
title: 'Matériel audio RK3576: SAI, PDM, ASRC et la disposition du microphone'
description: 'Matériel audio RK3576: SAI, PDM, ASRC et la disposition du microphone. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Matériel audio RK3576: SAI, PDM, ASRC et la disposition du microphone. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-audio-hardware-design
slug: rk3576-audio-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p126.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel audio RK3576: SAI, PDM, ASRC et la disposition du microphone

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.9; PCB audio

## Décompte des ressources internes et externes séparément {#count-internal-and-external-resources-separately}

Le SoC possède dix blocs SAI mais seulement cinq interfaces externes, plus deux groupes PDM, deux groupes SPDIF TX/RX externes et DSM. D'autres ressources audio servent des interfaces vidéo. SAI4 externe n'est pas disponible lorsque DSM est utilisé. Pour PCM/I2S/TDM, définir le maître/esclave, la direction de l'horloge, les fentes et la largeur avant de choisir la vitesse d'échantillonnage réalisable.

## Bande passante budgétaire et horloges asynchrones {#budget-bandwidth-and-asynchronous-clocks}

Le taux d'échantillonnage par voie de la voie suit le taux d'OI/(slots×largeur). TDM16 à 32bit/48kHz besoins 24.576MHz SCLK; TDM32 besoins 49.152MHz. La limite est 50MHz pour le maître TX/RX et l'esclave RX, mais 25MHz pour l'esclave TX, soumis à l'intégrité du signal. Quatre blocs ASRC gèrent la conversion de débit d'échantillon ou d'horloge asynchrone; ils ne sont pas des ports IO supplémentaires.

## Routage, amplificateurs et validation {#routing-amplifiers-and-validation}

Utilisez des résistances d'horloge de référence 22-.Six-en-tête près de la source et des chaînes de bruyère pour plusieurs appareils; deux horloges PDM en phase peuvent réduire les branches longues. Routez les microphones analogiques pseudo-différentiellement loin du DDR, LCD, des inducteurs et RF. Mettez une protection casque/microphone près des connecteurs. Aligner le codec, l'amplificateur activer et la détection de jack avec le logiciel. Testez la lecture, l'enregistrement, le retour en boucle, le changement de pops et l'interférence. DSM est un chemin à bas coût, pas un DAC de haute performance.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| SAI externe | 5 |
| PDM | 2 groupes |
| TDM16: 32bit ×48kHz | 24.576MHz |
| Slave TX SCLK | ≤25MHz |
| ASRC | 8–384kHz |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel audio RK3576 : SAI, PDM, ASRC et la disposition du microphone · 2-129.](/assets/rk3576-hardware-series-2/rk3576-en-p126.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p126.webp)

Original anglais · PDF 126 · 2-129

[![Matériel audio RK3576 : SAI, PDM, ASRC et microphone · 2-133](/assets/rk3576-hardware-series-2/rk3576-en-p143.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p143.webp)

Original anglais · PDF 143 · 2-137

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [Conception RK3576 DP/eDP : allocation PHY, écarts AUX et couplage](/fr/articles/rk3576-dp-edp-hardware-design/)
- [RK3576 Matériel Ethernet : délai RGMII, horloges PHY et protection](/fr/articles/rk3576-gmac-hardware-design/)
