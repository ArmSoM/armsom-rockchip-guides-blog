---
title: 'RK3576 GPIO et SARADC : domaines de tension, puissance de secours et détection des clés'
description: 'RK3576 GPIO et SARADC : domaines de tension, puissance de secours et détection de clés. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'RK3576 GPIO et SARADC : domaines de tension, puissance de secours et détection de clés. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-gpio-saradc-hardware
slug: rk3576-gpio-saradc-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p86.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 GPIO et SARADC : domaines de tension, puissance de secours et détection des clés

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.11; §2.3.2

## La tension GPIO appartient à l'ensemble du domaine {#gpio-voltage-belongs-to-the-entire-domain}

PMUIO0 et VCCIO0 sont fixés à 1.8V. VCCIO7 utilise 1.2V pour l'UFS et autrement 1.8V par le guide. Prise en charge de PMUIO1 et VCCIO1-6 1.8/3.3V. Changer une fonction de pins ne donne pas d'autres pins dans le même domaine une tension différente. Les suffixes _u/_d/_z indiquent une traction, une traction et une impédance élevée; vérifiez aussi l'état de l'amorçage et des états de sommeil.

## Empêcher les moteurs de secours en état d'arrêt et de secours {#prevent-back-power-in-off-and-standby-states}

Le guide prend en charge la rétention avec l'alimentation du noyau éteint et l'IO toujours alimenté, mais pas les entrées de sécurité en cas d'échec lorsque le noyau et l'IO sont éteints. Un périphérique alimenté ne doit pas conduire un niveau élevé dans un domaine non alimenté. Examiner la propriété de retrait, permettre l'ordre et l'isolement ensemble. Vérifiez la force de l'entraînement par broche plutôt que d'assumer une capacité de courant pour chaque GPIO.

## Clés SARADC et rôles de démarrage {#saradc-keys-and-boot-roles}

SARADC fournit 12bits, jusqu'à 1MS/s et huit entrées 0–1.8V. IN0 sert la configuration de démarrage; la récupération IN1 nécessite une traction de 10k-s, 1% même sans bouton. L'espacement recommandé des clés dépasse 300 comptages ou 132mV, avec un filtrage 1nF à proximité. La protection de référence est le connecteur→ESD→100- Ne jamais connecter un signal 3.3V directement à l'ADC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| SARADC | 12bit; 0–1.8V |
| Remplissage IN1 | 10kΩ ±1% |
| Séparation des postes clefs | >300 chiffres / >132mV |
| Condensateur de filtre | 1nF |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 GPIO et SARADC : domaines de tension, puissance arrière et détection des clés · 2-61](/assets/rk3576-hardware-series-2/rk3576-en-p86.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p86.webp)

Original anglais · PDF 86 · 2-61

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Matériel Ethernet : délai RGMII, horloges PHY et protection](/fr/articles/rk3576-gmac-hardware-design/)
- [RK3576 interfaces de contrôle : UART, I2C/I3C, SPI, CAN et PWM](/fr/articles/rk3576-industrial-control-interfaces/)
