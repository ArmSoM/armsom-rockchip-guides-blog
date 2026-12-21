---
title: 'Interfaces de contrôle RK3576 : UART, I2C/I3C, SPI, CAN et PWM'
description: 'Interfaces de contrôle RK3576 : UART, I2C/I3C, SPI, CAN et PWM. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Interfaces de contrôle RK3576 : UART, I2C/I3C, SPI, CAN et PWM. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-industrial-control-interfaces
slug: rk3576-industrial-control-interfaces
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p160.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Interfaces de contrôle RK3576 : UART, I2C/I3C, SPI, CAN et PWM

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.13–2.3.18

## Vérifiez les couches mux et physiques avant de compter les ports {#check-mux-and-physical-layers-before-counting-ports}

Le guide énumère 12 UART, cinq contrôleurs SPI généraux, deux CAN FD et deux contrôleurs I3C. UART0_M0 est le port de débogage par défaut; UART0 n'a pas de contrôle de débit, et d'autres RTS/CTS disponibles dépendent de mux. UART n'est pas une interface électrique RS232/RS485, et CAN TX/RX n'est pas CAN_H/CAN_L. Utiliser des émetteurs-récepteurs externes appropriés et des niveaux de tension.

## I3C et I2C utilisent différents dispositifs de traction {#i3c-and-i2c-use-different-pull-up-arrangements}

L'I3C mixte utilise SCL, SDA et SDA_PU, avec SDA tiré à SDA_PU plutôt que de manière aveugle sur un rail fixe. L'opération I2C seulement utilise des pull-ups ordinaires à deux fils. La valeur de référence 2.2k- Φ I2C nécessite toujours des contrôles de temps d'ascension contre la capacité des bus. I2C1 sert le CMI et ne devrait pas être réaffecté occasionnellement. L'horloge SPI, les données et les sélections doivent utiliser un groupe mux cohérent.

## Les sorties de contrôle doivent fonctionner à travers le démarrage et le sommeil {#control-outputs-must-work-through-boot-and-sleep}

CAN TX utilise une traction externe de référence de 4,7k. Il y a 16 canaux PWM, mais le sillage infrarouge avec activation LOGIC est limité à PWM0_CH0/1. Vérifiez les sorties par défaut, la puissance arrière dans les périphériques non alimentés et la récupération de sillage. La validation industrielle comprend les câbles de champ, la terminaison et la protection des émetteurs-récepteurs; le fonctionnement du contrôleur à lui seul n'est pas la validation de l'immunité du système.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| UART / SPI | 12 / 5 |
| I3C | 2; 12,5 Mbit/s |
| Référence I2C | 400kbit/s; 2,2k |
| PEUVENT ÊTRE ROULÉS DE TX | 4.7kΩ |
| PWM | 2 + 6 + 8 canaux |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Interfaces de contrôle RK3576 : UART, I2C/I3C, SPI, CAN et PWM · 2-155](/assets/rk3576-hardware-series-2/rk3576-en-p160.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p160.webp)

Original anglais · PDF 160 · 2-155

[![Interfaces de contrôle RK3576 : UART, I2C/I3C, SPI, CAN et PWM · 2-156](/assets/rk3576-hardware-series-2/rk3576-en-p168.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p168.webp)

Original anglais · PDF 168 · 2-156

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 GPIO et SARADC : domaines de tension, back-power et détection de clé](/fr/articles/rk3576-gpio-saradc-hardware/)
- [RK3576 FlexBus et DSMC : FPGA, PSRAM et routage parallèle](/fr/articles/rk3576-flexbus-dsmc-hardware/)
