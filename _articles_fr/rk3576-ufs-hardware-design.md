---
title: 'Matériel UFS RK3576 : compatibilité des appareils, séquençage et routage différentiel'
description: 'Matériel UFS RK3576 : compatibilité des appareils, séquençage et routage différentiel. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Matériel UFS RK3576 : compatibilité des appareils, séquençage et routage différentiel. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-ufs-hardware-design
slug: rk3576-ufs-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p42.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel UFS RK3576 : compatibilité des appareils, séquençage et routage différentiel

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.9; PCB UFS

## Une révision d'appareil n'est pas un mode de fonctionnement {#a-device-revision-is-not-an-operating-mode}

Le contrôleur RK3576 est UFS 2.0 avec deux voies jusqu'à 5.8Gbps chacune. Le guide énumère les dispositifs compatibles UFS 2.0/2.1/2.2/3.0/3.1 et exclut UFS 4.0. Un nouveau périphérique mémoire ne met pas l'hôte à niveau à des vitesses UFS 3.x. Le taux de la voie n'est pas le débit de transfert de fichiers.

## Revérifier les fournitures pour l'appareil sélectionné {#recheck-supplies-for-the-selected-device}

RHTN et REFCLK utilisent 1.2V; VCCIO7 est également 1.2V lorsque l'UFS est utilisé. VCCQ/VCCQ2/VCC sont 1.2/1.8/3.3V pour UFS 2.0, NC/1.8/3.3V pour 2.1/2.2 et 1.2/NC/2,5 ou 3.3V pour 3.0/3.1, sous réserve de la partie réelle. Les séquences guides AVDD0V85→AVDD1V8→VCCIO7→VCCQ2→VCCQ; le périphérique VCC suit VCCIO7. Ne pas connecter un rail absent en recopiant mécaniquement l'exemple.

## Lien différentiel et essais de récupération {#differential-link-and-recovery-tests}

Connectez directement TX/RX. Utilisez 0 - sur REFCLK au SoC et réservez un condensateur au périphérique; connectez directement RHTN avec la disposition pour 1nF. Préserver une référence continue au sol et inspecter les chemins de retour REFCLK, avec la distance de référence par la couture dans 25mil. Cycles de puissance d'essai, récupération de faible puissance et soutenu écrit. Étudier le séquençage avant de remplacer le pilote de stockage.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Zdiff | 100Ω ±10% |
| Insuffisance intra-paire | <6mil |
| Inter-paire d'inadéquation | < 100mil |
| Longueur du tracé | <4pouces |
| Aéroglisseur | ≥4W; autres ≥5W |
| Recommandé par comptage | ≤2 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel UFS RK3576 : compatibilité des appareils, séquençage et routage différentiel · 2-22](/assets/rk3576-hardware-series-2/rk3576-en-p42.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p42.webp)

Original anglais · PDF 42 · 2-22

[![Matériel UFS RK3576 : compatibilité des appareils, séquençage et routage différentiel · 2-23](/assets/rk3576-hardware-series-2/rk3576-en-p43.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p43.webp)

Original anglais · PDF 43 · 2-23

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [Matériel eMMC RK3576 : fournitures, pull-ups et routage HS400](/fr/articles/rk3576-emmc-hardware-design/)
- [RK3576 Matériel de démarrage FSPI : NOR/NAND, valeurs par défaut de tension et de sélection de puce](/fr/articles/rk3576-fspi-boot-hardware/)
