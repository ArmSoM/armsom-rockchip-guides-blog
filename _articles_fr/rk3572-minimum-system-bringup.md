---
title: 'Système minimum RK3572 : horloge 24 MHz, réinitialisation, démarrage et up UART'
description: Construisez une séquence RK3572 couvrant cristal, réinitialiser, démarrer ADC, Maskrom, UART0 et JTAG.
excerpt: Construisez une séquence RK3572 couvrant cristal, réinitialiser, démarrer ADC, Maskrom, UART0 et JTAG.
translation_key: rk3572-minimum-system-bringup
slug: rk3572-minimum-system-bringup
lang: fr
author: Rédaction ArmSoM
category: production
products: []
tags:
- RK3572
- conception matérielle
- ArmSoM
date: '2026-11-19'
last_modified_at: '2026-12-01'
image: /assets/rk3572-hardware-20261119/guide-en-2-1.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

Lorsqu'un premier tableau RK3572 ne produit pas de sortie UART, vérifiez la puissance, l'horloge principale, réinitialisez et démarrez la sélection avant de blâmer DDR ou l'image système. Préserver UART0, USB DRD0 et l'accès forcé à Maskrom ensemble, de sorte que le débogage reste possible avec le stockage de démarrage endommagé.

## 1. L'horloge 24 MHz et les condensateurs de charge {#1-the-24-mhz-clock-and-load-capacitors}

[![Circuit de référence de cristal 24 MHz](/assets/rk3572-hardware-20261119/guide-en-2-1.webp)](/assets/rk3572-hardware-20261119/guide-en-2-1.webp)

* Circuit de référence de cristal 24 MHz*

| Vérifier | Exigences de conception |
|---|---|
| Cristal | 24 MHz; CL ≤12 pF; ±20 ppm |
| XOUT | 22 Ω |
| Résistance à la rétroaction | 510 kΩ |
| Condensateurs de charge de référence | 18 pF; ajuster pour les cristaux CL et parasites, de préférence C0G/NP0 |

18 pF est une valeur de référence, pas un choix universel pour chaque cristal 24 MHz. Répartir les coussinets de terre d'un cristal à quatre faces et garder le cristal et les condensateurs près du SoC, loin des approvisionnements et des signaux rapides. Compte de la capacité de la sonde lors de la mesure; la défaillance de l'oscillateur induite par la sonde n'est pas une preuve d'un SoC défectueux.

## 2. 32.768 kHz, sorties horloges et veille {#2-32768-khz-clock-outputs-and-standby}

La spécification externe de l'horloge du CCF est 32.768 kHz, ±30 ppm et 45 % à 55 % du cycle de fonctionnement, avec un niveau élevé de 0,7 fois l'alimentation en PMUIO0 jusqu'à cette alimentation. Configurez CLK32K_IN IOMUX et vérifiez que le retrait interne est désactivé pour une source ouverte. Sélectionnez PMU_PVTM interne ou une horloge de veille à basse fréquence externe ainsi que la configuration de la puissance de rétention.

| Sortie | Fréquences énumérées dans le guide |
|---|---|
| REF_CLK0 / REF_CLK1 / REF_CLK2 | 10, 12, 20, 24, 25, 26, 27, 37.125, 40, 50, 58.5, 74.25, 100 MHz |
| ETH0_CLK25M / ETH1_CLK25M | 25 MHz |
| CAM_CLK0 / CAM_CLK1 / CAM_CLK2 | 24 MHz; 27 / 37.125 / 74.25 MHz |
| CLK0_32K_OUT / CLK1_32K_OUT | Selon l'oscillateur 24 MHz ; arrêter quand il est désactivé |

## 3. Réinitialiser la largeur de l'impulsion et le délai de réglage de puissance diffèrent {#3-reset-pulse-width-and-power-settling-delay-differ}

[![Circuit de réinitialisation RK3572](/assets/rk3572-hardware-20261119/guide-en-2-3.webp)](/assets/rk3572-hardware-20261119/guide-en-2-3.webp)

* Circuit de réinitialisation RK3572*

NPOR_u est sur P32 et est actif bas. Le guide spécifie au moins 100 cycles de l'horloge 24 MHz, décrite approximativement comme 4 µs. Cent cycles sont environ 4.17 µs; conception selon les exigences du cycle avec marge. Après le réglage final de l'approvisionnement, maintenez la réinitialisation pour au moins 1 ms; la plage de référence est 5–200 ms. Ce sont des exigences de temps différentes.

Tirez RESET_L jusqu'à PMUIO0_VCC1V8; le condensateur de débonflage de référence est 100 nF. Préférez une sortie externe de chien de garde ouverte pour éviter toute dispute avec le RESETB bidirectionnel de PMIC. La protection thermique peut agir par l'intermédiaire de TSADC, RST_OUT et de la chaîne de remise à zéro; ne pas réutiliser ce chemin comme un débogueur ordinaire GPIO.

[![Voies de remise en état et de protection thermique](/assets/rk3572-hardware-20261119/guide-en-2-4.webp)](/assets/rk3572-hardware-20261119/guide-en-2-4.webp)

*Pistes de remise en état et de protection thermique*

## 4. Sélection et accès de récupération de démarrage ADC {#4-boot-adc-selection-and-recovery-access}

SARADC_IN0_BOOT sélectionne l'ordre de démarrage; le tirer bas entre USB Maskrom. Le bouton de récupération sur SARADC_IN1 sert la récupération à la place. Utilisez des résistances à 1 % de diviseurs près de la SoC. La table de sélection de démarrage suivante ne doit pas être confondue avec la table DEDRBIN ADC Config.

| Config | Rup | Défaut | ADC | Ordre des démarrages |
|---|---|---|---|---|
| 1 | NC | 10 kΩ | 0 | USB (Maskrom) |
| 2 | 10 kΩ | 1.13 kΩ | 416 | FSPI0 → USB |
| 3 | 10 kΩ | 2.49 kΩ | 816 | FSPI1_M0 → EMMC → USB |
| 4 | 10 kΩ | 4.3 kΩ | 1231 | FSPI1_M1 → EMMC → USB |
| 5 | 10 kΩ | 6.8 kΩ | 1658 | FSPI0 → UFS → USB |
| 6 | 10 kΩ | 10 kΩ | 2048 | FSPI1_M0 → UFS → USB |
| 7 | 10 kΩ | 14.7 kΩ | 2437 | UFS → USB |
| 8 | 10 kΩ | 23.2 kΩ | 2862 | UFS → SDMMC0_m0 → USB |
| 9 | 10 kΩ | 40.2 kΩ | 3279 | EMMC → SDMMC0_m1 → USB |
| 10 | 10 kΩ | 88.7 kΩ | 3680 | EMMC → SDMMC0_m0 → USB |
| 11 | 10 kΩ | NC | 4095 | EMMC → USB |

[![Configurations de résistance ADC de démarrage](/assets/rk3572-hardware-20261119/guide-en-2-5.webp)](/assets/rk3572-hardware-20261119/guide-en-2-5.webp)

*Configurations de résistance ADC de la boîte de vitesses*

BootROM ne démarre pas directement à partir d'un SSD PCIe. Un disque système SSD nécessite un chargeur de démarrage depuis le stockage pris en charge comme SPI Flash, suivi par l'initialisation PCIe. Un système d'exploitation hébergé par SSD n'établit pas le support PCIe BootROM.

## 5. Contrôles UART, JTAG et de première ligne {#5-uart-jtag-and-first-board-checks}

Le port de débogage par défaut est UART0 M0 à 1500000 baud. JTAG M0 actions SDMMC0 pins. SDMMC0_DETN_M0 (T33) est échantillonné au démarrage, a une traction interne et un condensateur nF de référence 1 : haute sélectionne JTAG par défaut, faible sélectionne SD ; IOMUX prend le relais après. JTAG M1 actions UART0 M0: U33 est TX/TCK et V32 est RX/TMS. Réservez des résistances de la série 100 Φ et des positions TVS, utilisez une tête ou des tampons d'essai 2.54 mm d'au moins 0.7 mm de diamètre et faites correspondre la tension d'alimentation d'E/S.

Travaillez à travers des vérifications de court-circuit, séquençage de l'approvisionnement, 24 MHz, RESET_L libération, dénombrement de Maskrom, initialisation DDR, stockage de démarrage et logs de noyau dans cet ordre. Enregistrer les traces de champ, les journaux UART et les versions de micrologs à chaque étape. Changer une configuration à la fois pour distinguer les pannes de puissance, de formation de mémoire et de logiciel.

## Produits ArmSoM et prochaines étapes {#armsom-products-and-next-steps}

Pour un produit compact RK3572, commencez par le plan de facteur de forme zéro ArmSoM. Vous trouverez la liste des interfaces d'affichage, de stockage, de réseau et de puissance dont vous avez besoin. L'article de planification n'est pas une spécification de modèle publiée ou un schéma final. Utilisez le catalogue officiel des produits et Docs lors de la sélection d'une plateforme disponible et de la vérification de ses interfaces.

- [RK3572 / ArmSoM Zero product plan](/fr/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products) · [ArmSoM Docs](https://docs.armsom.org/)

## Chemin de lecture dans cette série {#reading-path-through-this-series}

- [RK3572 fiche technique V1.1: spécifications, interfaces et modifications de révision](/fr/articles/rk3572-datasheet-v10/)
- [RK3572 conception matérielle: de la sélection de référence à la validation de premier plan](/fr/articles/rk3572-hardware-design-series/)
- [Système minimum RK3572 : horloge 24 MHz, réinitialisation, démarrage et up UART](/fr/articles/rk3572-minimum-system-bringup/)
- [RK3572 : domaines, options RK806-5 et double-PMIC](/fr/articles/rk3572-power-domains-pmic/)
- [Conception de la DDR RK3572: circuits LPDDR4X et LPDDR5 et contraintes en matière de PCB](/fr/articles/rk3572-ddr-circuit-pcb/)
- [Configuration DDRBIN RK3572 : modèles, sélection ADC et profils multiples](/fr/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 stockage et démarrage: câblage et alimentation eMMC, UFS et FSPI](/fr/articles/rk3572-storage-boot-design/)
- [RK3572 USB et Type-C: programmation, rôles et détection de puissance](/fr/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIe et SATA: multiplexage, horloges et routage Combo PHY](/fr/articles/rk3572-high-speed-interface-design/)
- [RK3572 affiche et caméras: HDMI, eDP, MIPI et correspondance de tension](/fr/articles/rk3572-display-camera-design/)
