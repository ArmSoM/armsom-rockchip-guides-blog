---
title: 'Matériel d''affichage RK3576: MIPI, RGB, rétroéclairage et puissance tactile'
description: 'Matériel d''affichage RK3576 : MIPI, RGB, rétroéclairage et puissance tactile. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Matériel d''affichage RK3576 : MIPI, RGB, rétroéclairage et puissance tactile. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-display-panel-hardware
slug: rk3576-display-panel-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p116.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel d'affichage RK3576: MIPI, RGB, rétroéclairage et puissance tactile

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.1.2, §2.3.1.4–6; PCB MIPI/RGB

## Sélectionner un panneau par interface, et non pas seule résolution {#select-a-panel-by-interface-not-resolution-alone}

MIPI TX offre quatre voies DPHY jusqu'à 2.5Gbps/lane ou trois trios CPHY jusqu'à 1,7 Gsps; le guide énumère 2560×1600@60 capacité. Le mode DCPHY TX/RX partagé doit être le même. RGB/BT1120 utilise VCCIO5 au format compatible avec le panneau 1.8/3.3V. Les cartes RGB666/RGB565 utilisent des bits de données supérieurs; ne supposez pas que le câblage commence à D0.

## Commencez par le panneau et le rétroéclairage éteint {#start-with-panel-and-backlight-off}

Utilisez l'alimentation de panneau contrôlable, désactivée par défaut. Backlight EN/PWM devrait par défaut être faible avec des tirages externes pour éviter les flashs. Inducteurs de stimulation de vitesse, diodes et condensateurs pour les conditions de fonctionnement et de charge ouverte; utilisez une résistance FB à 1 % de réglage du courant. Touch I2C utilise des pull-ups de 2,2k-ш vers VCC3V3_TP, de préférence sur un bus dédié. Les autobus partagés nécessitent des vérifications d'adresse, de séquençage et de puissance.

## Gardez les contraintes DPHY et CPHY distinctes {#keep-dphy-and-cphy-constraints-distinct}

Route DPHY en paires et CPHY en trios, pas paires différentielles ordinaires. Inclure les FPC, les connecteurs, l'EDD et les points d'essai dans le canal; garder les talons d'essai courts. Valider la botte froide, le contrôle de luminosité, le sommeil/éveil, les interruptions de toucher et l'utilisation prolongée de l'affichage. L'initialisation du panneau suit le panneau réel, et non seulement le modèle de la SoC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| DPHY Zdiff | 100 Μ ± 10 % préféré |
| Données DPHY intra-paire / CLK | <6mil/ <12mil |
| CPHY Zsimple | 50Ω ±10% |
| CPHY intra-trio / inter-trio | <6mil/ <100mil |
| Longueur DPHY/CPHY | <6pouce / <5pouce |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel d'affichage RK3576 : MIPI, RGB, rétroéclairage et puissance tactile · 2-118](/assets/rk3576-hardware-series-2/rk3576-en-p116.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p116.webp)

Original anglais · PDF 116 · 2-118

[![Matériel d'affichage RK3576 : MIPI, RGB, rétroéclairage et puissance tactile · 2-127](/assets/rk3576-hardware-series-2/rk3576-en-p123.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p123.webp)

Original anglais · PDF 123 · 2-127

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 matériel de la caméra : regroupement CSI, modes DCPHY et séquençage d'alimentation](/fr/articles/rk3576-camera-hardware-design/)
- [RK3576 Matériel HDMI : FRL/TMDS, niveaux DDC et protection](/fr/articles/rk3576-hdmi-hardware-design/)
