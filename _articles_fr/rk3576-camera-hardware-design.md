---
title: 'Matériel de caméra RK3576 : regroupement CSI, modes DCPHY et séquençage de puissance'
description: 'Matériel de caméra RK3576 : regroupement CSI, modes DCPHY et séquençage de puissance. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Matériel de caméra RK3576 : regroupement CSI, modes DCPHY et séquençage de puissance. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-camera-hardware-design
slug: rk3576-camera-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p102.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel de caméra RK3576 : regroupement CSI, modes DCPHY et séquençage de puissance

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.7; Caméra PCB

## Commencez par le regroupement physique {#start-with-physical-grouping}

Deux groupes DPHY CSI supportent quatre voies ou 2+2 scission à une distance allant jusqu'à 2.5Gbps/lane. CSI0 utilise DCPHY : quatre voies DPHY jusqu'à 4.5Gbps/lane ou trois trios CPHY jusqu'à 5.7Gbps/trio ; CSI0 ne se divise pas en 2+2. DCPHY TX/RX doit utiliser le DPHY ou les deux CPHY. Ce sont des ressources SoC; vérifiez séparément l'exposition au connecteur CM5/Sige5.

## Ne pas copier aveuglément trois tensions d'alimentation {#do-not-blindly-copy-three-supply-voltages}

Le capteur DVDD peut être 1.2/1.5/1.8V. La séquence de référence 1.8→1.2→2.8V n'est pas universelle. Correspondez les pull-ups PWDN, RESET et I2C à DOVDD; conservez le découplage de 100nF et du connecteur. Mettez des capteurs avec la même adresse I2C sur des bus séparés. Gardez le condensateur DCPHY MIPI_DCPHY_VREG 1μF. Vérifier la DAV en fonction des taux par rapport aux spécifications actuelles; l'égalité au seuil de la source n'est pas définie.

## Conflit de source et validation {#source-conflict-and-validation}

CIF est assigné à VCCIO4 dans sa section mais VCCIO6 dans les notes de caméra: CN PDF pages 98/100 et EN 105/107 répéter ce conflit. On ne traite pas non plus ici comme une instruction de câblage confirmée; vérifiez les schémas PinOut, mux et courant. Des paires de connecteurs séparés avec des broches au sol et isolent le MCLK. Le travail à faible intensité nécessite également une évaluation du bruit en DVDD. Testez les caméras simultanées, les erreurs de cadre, les changements d'exposition et la température.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Groupes CSI DPHY | 4 voies / 2+2 |
| CSI0 DCPHY | Numéro 2+2 |
| VREG | 1μF |
| RESET | 100nF |
| Conflit de source CIF | VCCIO4 / VCCIO6 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel de caméra RK3576 : regroupement CSI, modes DCPHY et séquençage de puissance · 2-98](/assets/rk3576-hardware-series-2/rk3576-en-p102.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p102.webp)

Original anglais · PDF 102 · 2-98

[![Matériel de caméra RK3576 : regroupement CSI, modes DCPHY et séquençage de puissance · 2-101](/assets/rk3576-hardware-series-2/rk3576-en-p104.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p104.webp)

Original anglais · PDF 104 · 2-101

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Matériel SATA : partage PHY, couplage et alimentation du lecteur](/fr/articles/rk3576-sata-hardware-design/)
- [RK3576 Matériel d'affichage : MIPI, RVB, rétroéclairage et puissance tactile](/fr/articles/rk3576-display-panel-hardware/)
