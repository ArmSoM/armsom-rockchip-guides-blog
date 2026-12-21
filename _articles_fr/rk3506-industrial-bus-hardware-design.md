---
title: 'Interfaces industrielles RK3506: RMII, FlexBus, DSMC et commandes'
description: 'Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-industrial-bus-hardware-design
slug: rk3506-industrial-bus-hardware-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/bdd931e32247192fbac6.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Interfaces industrielles RK3506: RMII, FlexBus, DSMC et commandes

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

**RK3506 Conception matérielle Guide_V1.0_20240904_CN.pdf** · §2.3.8–2.3.17; §3.3.5–3.3.3.7

## Deux MAC ne sont pas deux ports Ethernet finis {#two-macs-are-not-two-finished-ethernet-ports}

RK3506 intègre deux EMAC 10/100Mbps : RMII0 sur VCCIO3, RMII1 sur VCCIO4. PHY, magnétique, RJ45, la remise à zéro et la protection viennent encore de la conception du panneau. Définir un pilote pour la référence 50MHz : placer 22-- au SoC quand il conduit, au PHY quand le PHY conduit. Retirez MDIO à 1,5–1,8k. Un cristal 25MHz de PHY , et l'horloge 50MHz RMII sont des signaux différents. Lors du changement de PHY, examiner les robinets centraux du transformateur, les straps et l'ordre des broches de connecteur Tab-up/Tab-down.

## Vérifier la direction et l'emballage du bus parallèle {#check-parallel-bus-direction-and-packing}

Les données FlexBus0 sont bidirectionnelles mais leur horloge est sortie seulement; les données FlexBus1 sont entrées uniquement avec une horloge entrée/sortie. Les transferts utilisent l'emballage 2/4/8/16bit: les données 3bit utilisent le stockage 4bit, et 5/6/7bit utilise 8bit. Le fait de faire fonctionner moins de broches ne crée pas de mode arbitraire. Le maximum documenté est 100MHz; l'utilisation combinée de l'ADC/DAC est limitée à 28 broches de données. Le routage DSMC suit la topologie sélectionnée : un décalage de branche T d'un à deux <10mil, CLK P/N de préférence <5mil, CLK-to-CS/DQS et DATA-to-DQS de préférence <100mil, et des chemins complets <5in.

## Inclure la carte porteuse dans la validation {#include-the-carrier-in-validation}

Les références RMII sont 50-±10%, l'inadéquation horloge/données <100mil et la longueur <4in; FlexBus utilise 50-±10%, <100mil et <5in. Examiner séparément les appareils de muxing, les niveaux et les appareils externes pour UART, SPI, I2C, PWM, touch et CAN; Les signaux du contrôleur CAN ne peuvent pas se connecter directement au bus de terrain. Démarrer un porte-porte-porte CM1 à partir des fonctions exposées du module et évaluer Forge1 en utilisant ses interfaces réelles. Testez les bus séparément, puis affichez simultanément les mises à jour, le réseau et le trafic sur le terrain. Enregistrer les erreurs et la récupération plutôt que d'accepter une transaction réussie.

## Liste de contrôle de connexion maître-interface DSMC {#dsmc-master-interface-connection-checklist}

| Signal | Connexion et utilisation |
| --- | --- |
| DSMC_DQS1 | 16 bits seulement; recommandé 22 - au SoC |
| DSMC_D[15:8] | 16 bits seulement; empreinte directe, série de réserves-résisteur |
| DSMC_DQS0 | 8/16-bit; recommandé 22 Φ à SoC |
| DSMC_D[7:0] | Direct; empreinte de la série de réserves-résistant |
| DSMC_CLKN | Mode différentiel uniquement; 22 Φ à SoC, 10 pF à la masse au dispositif |
| DSMC_CLKP | Supporte le mode mono-end; 22 . à SoC, 10 pF à la masse au dispositif |
| DSMC_CSN0–3 | Jusqu'à quatre sélections de puces; direct, réservez 10pF à la masse au dispositif |
| DSMC_RDYN / DSMC_RESETN | Direct; utilisation selon les exigences du dispositif |
| DSMC_INT0/1 | Interruption matérielle; directe |
| DSMC_INT2/3 | Interruption du logiciel, plus lentement; directe |

Source: §2.3.8, tableau 2-35, PDF82–84. Le maître prend en charge x8/x16 DDR jusqu'à 150MHz horloge pour Xccela/Hyperbus PSRAM ou FPGA. L'esclave prend en charge x8 DDR jusqu'à 100MHz; connecter DQS0, D[7:0], CLKP, CSN0, RDYN et INT selon les exigences HOST. Ces valeurs de résistance/condensateur sont des recommandations de circuit de référence qui exigent une validation de l'appareil et du moment. L'horloge maximale n'est pas une fréquence de fonctionnement garantie pour chaque carte.

## Autobus à basse vitesse et frontières du multiplexage {#low-speed-buses-and-multiplexing-boundaries}

| Interface | Contraintes à la source |
| --- | --- |
| UART0–5 | UART0 utilise PMUIO pour le débogage; UART1–4 utiliser RM_IO; UART5 sélectionne M0/VCCIO4 ou M1/VCCIO1. UART3/4/5 fournit le multiplexage de contrôle du débit correspondant. Données TX/RX FIFO de 64 octets, 5–8 bits. |
| SPI0/1 | Maître/esclave, duplex plein/demi-duplex, 4/8/16 bits, RM_IO sur PMUIO/VCCIO1; 22 Φ à la source de l'horloge, données/sélection directe de puce. |
| SPI2APB | Slave-only, demi-duplex, 8/16-bit, VCCIO3, protocole propriétaire; pas un maître général SPI. |
| I2C0–2 | Master, adresse 7/10 bits, jusqu'à 1Mbit/s; RM_IO, recommandations 2.2k. Tableau 2-42 omits n=2; prose et tableau 2-43 liste 0/1/2. |
| CAN0/1 | Cadres CAN 2.0B standard/étendue via RM_IO; traction externe de 4.7k. , nécessaire sur CANn_TX, RX direct à l'émetteur. |

Source: PDF85-90. Vérifiez la tension du domaine PinMux, I/O et le logiciel DTS ensemble; une seule broche physique ne peut pas fournir toutes les fonctions alternées simultanément. Les tarifs UART indiqués incluent 115,2kbps, 460.8kbps, 921,6kbps, 1.5Mbps, 3Mbps et 4Mbps; sélectionnez selon l'horloge et l'appareil parente. Désactivez les fonctions PHY analogiques non alimentées dans DTS de sorte que le logiciel ne permet pas un bloc non alimenté.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes · PDF 76](/assets/localized/figures/en/bdd931e32247192fbac6.webp)](/assets/localized/figures/en/bdd931e32247192fbac6.webp)

PDF 76

[![Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes · PDF 79](/assets/localized/figures/en/beca1c7834ff107db949.webp)](/assets/localized/figures/en/beca1c7834ff107db949.webp)

PDF 79

[![Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes · PDF 83](/assets/localized/figures/en/3a8c0cb96885ca50ed42.webp)](/assets/localized/figures/en/3a8c0cb96885ca50ed42.webp)

PDF 83

[![Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes · PDF 124](/assets/localized/figures/en/4c5cffd2ec27092dba49.webp)](/assets/localized/figures/en/4c5cffd2ec27092dba49.webp)

PDF 124

[![Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes · PDF 125](/assets/localized/figures/en/f12abe87974153c17366.webp)](/assets/localized/figures/en/f12abe87974153c17366.webp)

PDF 125

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3506-hardware-design-series/)
- [Système minimal RK3506 : horloges, réinitialisation et récupération](/fr/articles/rk3506-clock-boot-reset-design/)
- [Domaines de puissance RK3506: limites G2, B/J et porteuse](/fr/articles/rk3506-power-domains-design/)
- [RK3506 DDR, eMMC et FSPI: circuits et routage](/fr/articles/rk3506-ddr-storage-hardware-design/)
- [Display RK3506, USB et RM_IO allouement](/fr/articles/rk3506-display-usb-io-design/)
- [RK3506 conception audio: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/)
- [RK3506 examen thermique, ESD et de production](/fr/articles/rk3506-thermal-esd-production-design/)
