---
title: 'RK3576 puissance PCB et PDN: RK806S-5, retour d''information et boucles à courant élevé'
description: 'RK3576 puissance PCB et PDN: RK806S-5, retour d''information et boucles à courant élevé. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'RK3576 puissance PCB et PDN: RK806S-5, retour d''information et boucles à courant élevé. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-power-pcb-pdn-design
slug: rk3576-power-pcb-pdn-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p195.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 puissance PCB et PDN: RK806S-5, retour d'information et boucles à courant élevé

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §3.5.2

## Commencez par les entrées et les boucles au sol {#start-with-input-and-ground-loops}

Placez RK806S-5 si haut courant BUCK chemins vers le SoC restent directs. Les condensateurs d'entrée appartiennent à proximité de la puce avec des vias adéquats sur les deux terminaux; l'ajout de vias côté positif seul ne crée pas une boucle à faible impossibilité. La référence ePad nécessite au moins 7×7 de 0503 ou 8×8 de 0402 vias, et RESETB 10nF près du PICI. Confirmer la construction réelle de trous et la capacité actuelle avec la fabrication.

## Ne mélangez pas les topologies de rétroaction {#do-not-mix-feedback-topologies}

La rétroaction à distance locale, conventionnelle à distance et basée sur l'induction des BPC exige un placement et une compensation différents du condensateur. Ce dernier déplace le condensateur principal vers la charge; il n'autorise pas la suppression des condensateurs convertisseur sans remodelage. CPU_BIG conserve la rétroaction à distance conventionnelle avec DCR recommandé en dessous de 13m; CPU_LIT en dessous de 20m. Examiner chaque rail en fonction de son propre modèle, pas une topologie NPU copiée à chaque BUCK.

## Valider le PDN sous charge transitoire {#validate-pdn-under-transient-load}

Les cibles d'impédance de référence CPU_BIG sont 0,025/0,035/0,111-di par bande de fréquences en dessous, et non par les mesures ArmSoM. Inspectez les goulots de cuivre, par gouttes, les chemins de retour du condensateur et les étapes de charge. Mesurer près de la méthode de sonde de charge et d'enregistrement, de la bande passante et de la charge de travail; la tension en état d'équilibre au CMI est insuffisante.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| CPU_BIG DCR | <13mΩ |
| CPU_LIT DCR | <20mΩ |
| CPU_BIG 100kHz–1MHz | ≤0.025Ω |
| CPU_BIG 1–30MHz | ≤0.035Ω |
| CPU_BIG 30–100MHz | ≤0.11Ω |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 puissance PCB et PDN: RK806S-5, retour d'information et boucles à haut courant · 3-48](/assets/rk3576-hardware-series-2/rk3576-en-p195.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p195.webp)

Original anglais · PDF 195 · 3-48

[![RK3576 puissance PCB et PDN: RK806S-5, retour d'information et boucles à haut courant · 3-59](/assets/localized/figures/en/c79a9b07f345124b063d.webp)](/assets/localized/figures/en/c79a9b07f345124b063d.webp)

Original anglais · PDF 202 · 3-59

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 interfaces haut débit : impédance, chemins de retour, stubs et revue des canaux](/fr/articles/rk3576-high-speed-interface-design/)
- [RK3576 conception thermique : résistance thermique, conduction PCB et charges soutenues](/fr/articles/rk3576-thermal-hardware-design/)
