---
title: 'Matériel HDMI RK3576: FRL/TMDS, niveaux DDC et protection'
description: 'Matériel HDMI RK3576: FRL/TMDS, niveaux DDC et protection. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Matériel HDMI RK3576: FRL/TMDS, niveaux DDC et protection. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-hdmi-hardware-design
slug: rk3576-hdmi-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p110.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel HDMI RK3576: FRL/TMDS, niveaux DDC et protection

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.8.1; PCB HDMI

## Modes PHY et de sortie partagés {#shared-phy-and-output-modes}

HDMI et eDP partagent un PHY, de sorte que le même PHY ne peut pas fournir les deux modes simultanément. HDMI 2.1 utilise FRL; la compatibilité avec les versions inférieures utilise TMDS. Placez la résistance à 8,2k-.% HDMI/EDP_TX_REXT pour se poser près de la SoC sans changement de valeur arbitraire. Utilisez le couplage de canaux 220nF, de préférence 0201, plutôt que de copier une autre puce HDMI directement.

## Porcelé TMDS et protection DDC {#tmds-bias-and-ddc-protection}

HDMI_TX_ON_H est faible pour FRL et élevé pour TMDS, contrôlant le réseau de biais MOS/590. Les récepteurs externes de type A et embarqués diffèrent : la simplification de RK628F embarquée n'est pas un modèle de connecteur externe. DDC implique 5V alors que SoC IO n'est pas tolérant 5V. Maintenir le déplacement de niveau et la protection contre les courants inverses; vérifier les domaines CEC/HPD et les fuites.

## Valider le canal complet {#validate-the-complete-channel}

La référence d'alimentation du connecteur est 4.8–5.3V avec 1μF au connecteur. La capacité ESD à grande vitesse est au maximum de 0,2pF; d'autres signaux sont utilisés au maximum 1pF dans le guide. Préserver les talons moulus et courts; suivre le traitement de référence sous 590. Testez la prise chaude, les câbles/affichages multiples, les changements de mode et de réveil plutôt que d'accepter un écran allumé.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Zdiff | 100Ω ±10% |
| Insuffisance intra-paire | <6mil |
| Inter-paire d'inadéquation | <480mil |
| Longueur du tracé | <4pouces |
| AC | 220nF ±20% |
| Aéroglisseur | ≥7W |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel HDMI RK3576: FRL/TMDS, niveaux DDC et protection · 2-107](/assets/rk3576-hardware-series-2/rk3576-en-p110.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p110.webp)

Original anglais · PDF 110 · 2-107

[![Matériel HDMI RK3576: FRL/TMDS, niveaux DDC et protection · 2-113](/assets/rk3576-hardware-series-2/rk3576-en-p113.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p113.webp)

Original anglais · PDF 113 · 2-113

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Matériel d'affichage : MIPI, RVB, rétroéclairage et puissance tactile](/fr/articles/rk3576-display-panel-hardware/)
- [Conception RK3576 DP/eDP : allocation PHY, écarts AUX et couplage](/fr/articles/rk3576-dp-edp-hardware-design/)
