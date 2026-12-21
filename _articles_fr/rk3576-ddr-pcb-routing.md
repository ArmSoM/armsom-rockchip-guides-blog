---
title: 'Routement des PCB de DDR RK3576 DDR : impédance, longueur, chemins de retour et PDN'
description: 'Commencez par un modèle de PCB validé et le firmware correspondant DDR. L''appariement de longueur n''est qu''une exigence : les plans de référence, via les chemins de retour, l''impédance, le crosstalk et l''impédance de puissance déterminent conjointement la marge. Le paragraphe 3.5.3 suivant est ajouté:'
excerpt: 'Commencez par un modèle de PCB validé et le firmware correspondant DDR. L''appariement de longueur n''est qu''une exigence : les plans de référence, via les chemins de retour, l''impédance, le crosstalk et l''impédance de puissance déterminent conjointement la marge. Le paragraphe 3.5.3 suivant est ajouté:'
translation_key: rk3576-ddr-pcb-routing
slug: rk3576-ddr-pcb-routing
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
image: /assets/rk3576-hardware-series/rk3576-en-p228.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# Routement des PCB de DDR RK3576 DDR : impédance, longueur, chemins de retour et PDN

Commencez par un modèle de PCB validé et le firmware correspondant DDR. L'appariement de longueur n'est qu'une exigence : les plans de référence, via les chemins de retour, l'impédance, le crosstalk et l'impédance de puissance déterminent conjointement la marge. Le paragraphe 3.5.3 suivant est ajouté:

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §3.5.3; tableaux 3-18 / 3-19

## Établir d'abord des chemins de retour continus {#establish-continuous-return-paths-first}

Ne pas supprimer le modèle GND vias sous SoC ou DRAM. Dans un rayon de 25mil d'un centre de transmission, fournir au moins un GND via la connexion des deux plans de référence. Signal intercalé et sol par des voies plutôt que par des regroupements. Conserver au moins un plan continu GND et tracer au moins 12mil de son bord. La longueur extra serpentine ne répare pas un chemin de retour divisé.

## Considérer la longueur, l'espacement et les voies ensemble {#consider-length-spacing-and-vias-together}

W signifie la largeur réelle de la trace, et non une valeur fixe de mil. L'espacement interne de la sérépentine doit être S≥3W; conserver des traces d'au moins 8mil par l'intermédiaire de tampons. Inclure par propagation un retard dans l'appariement et maintenir l'inadéquation intrapaire différentielle ≤5mil. Dispositifs de protection au sol DQS/CLK/WCLK à intervalles ≤ 400mil. Accepter l'enlèvement de la plaque non fonctionnelle avec la fabrication.

## Objectifs du PDN et acceptation {#pdn-targets-and-acceptance}

Pour LPDDR4X VDD2/VDDQ et LPDDR5 VDD2H, les limites d'impédance pour 100kHz–1MHz, 1–30MHz et 30–100MHz sont de 0,03/0,03/0,04-. LPDDR5 VDD2L utilise 0,07/0,07/0,08-. Conserver le découplage de référence et vérifier les modèles de condensateur réels. L'introduction chinoise imprime -4266bps-- tandis que l'anglais dit -4266Mbps; cette différence d'unité est enregistrée, pas convertie en un taux de produit garanti. Valider avec la simulation, le firmware DDR réel, les démarrages à froid et la stabilité de charge.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| DQ/DM à composition unique | LPDDR5:40Ω±10%; LPDDR4/4X:45Ω±10% | Calculer la largeur pour le cumul réel |
| CA/contrôle | 50Ω±10% | Couples différentiels 90±10% |
| Désaccord de l'octet | ≤ 90mil | DQ/DM par rapport à DQS/WCLK |
| Inadéquation de l'adresse/du contrôle | ≤ 90mil | Par rapport aux CLK |
| Déplacer vers l'horloge | DQS/WCLK -- CLK ≤230mil | Inclure par retard |
| Espacement des traces | ≥2W; DQ-DQS/WCLK, CLK: ≥3W préféré | Groupes critiques: 2W minimum, 3W préféré |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de guide de conception · 3-112 / 3-113](/assets/rk3576-hardware-series/rk3576-en-p228.webp)](/assets/rk3576-hardware-series/rk3576-en-p228.webp)

Original anglais · PDF 228 · 3-112 / 3-113

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
