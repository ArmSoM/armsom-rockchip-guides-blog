---
title: 'Réseau et contrôle RK3528 / RK3528A: RGMII, PHY, UART, I2C et PWM'
description: 'Réseau et contrôle RK3528 / RK3528A: RGMII, PHY, UART, I2C et PWM. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'Réseau et contrôle RK3528 / RK3528A: RGMII, PHY, UART, I2C et PWM. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-ethernet-control-interfaces
slug: rk3528-rk3528a-ethernet-control-interfaces
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- conception matérielle
image: /assets/rk3528-hardware-series/rk3528-p76.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Réseau et contrôle RK3528 / RK3528A: RGMII, PHY, UART, I2C et PWM

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§2.3.8-2.3.13; PDF 75–87, 147–148**

## Les PHY intégrés Fast Ethernet et externes sont des chemins séparés {#integrated-fast-ethernet-and-external-phys-are-separate-paths}

Les guides énumèrent un CGAC, un EMAC et un FEPHY intégré. Le FEPHY se connecte à travers le MDI aux magnétiques et RJ45; REXT est 6,04k-.1%, près de la puce, avec les positions réservées de la série différentielle 0. GCAC prend en charge 10/100/1000Mbps RGMII ou 10/100Mbps RMII dans VCCIO3. Pour un PHY externe, vérifiez la tension d'IO, réinitialisez, straps et robinets centraux de transformateur plutôt que de copier un autre circuit de fournisseur. RJ45 tab-up/tab-down change la commande de la broche : Inspectez le symbole et l'empreinte ensemble.

## Configurer la direction et le délai de l'horloge en tant que paire {#configure-clock-direction-and-delay-as-a-pair}

La référence assigne le délai TXCLK-à-données au délai MAC et RXCLK-à-données au PHY; RK631 permet un délai RX 2ns dans l'exemple. En remplaçant le PHY, évitez d'insérer le même délai aux deux extrémités. RMII offre plusieurs arrangements d'entrée/sortie 50MHz ; ne confondez pas l'horloge de fonctionnement 25MHz de PHY avec la référence de bus 50MHz. MDIO nécessite une traction externe de 1,5 à 1,8k-.- pour l'alimentation en IO; ajouter 100nF à la remise à zéro de PHY. Les références RGMII PCB sont 50±10%, les données TX et RX sont appariées à leurs propres horloges dans une longueur <120mil, <6po.

## Allocate bus de contrôle par domaine IO et groupe mux {#allocate-control-buses-by-io-domain-and-mux-group}

Huit UART, huit I2C, deux SPI à usage général et jusqu'à huit PWM ne garantissent pas la disponibilité simultanée des broches. UART TX/RX doit utiliser un groupe Mx. La table UART7 liste M1/M2 dans une colonne mais M0/M1 dans la colonne du domaine tension; résoudre contre le PinOut avant l'implémentation, sans deviner. SPI0 appartient à VCCIO4 et SPI1 à VCCIO0. I2C supporte jusqu'à 400Kbit/s avec une traction externe de référence 2.2k-ш contrôlée contre la capacité de bus. PWM3/PWM7 accepte IR; la valeur par défaut du guide est 38kHz. Gardez les récepteurs éloignés des antennes et de la lumière LED directe et de leur tension de sortie.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| REXT PHY Intégré | 6.04kΩ ±1% |
| Déploiement de MDIO | 1.5–1.8kΩ |
| Référence du taux I2C | ≤400Kbit/s |
| Référence de sortie I2C | 2.2kΩ |

## Tables de commande et d'alimentation {#control-interface-mux-and-supply-tables}

Tableau 2-24, 2-25, 2-27, 2-29 et 2-31, pages PDF 82–86. Toutes les lignes d'interface sont conservées; l'astérisque marque le conflit source UART7. Les identifiants restent inchangés, y compris PMUIO0 pour HDMI_TX_I2C tel qu'imprimé.

### UART {#uart}

| Interface | Groupe Mux : domaine d'approvisionnement |
| --- | --- |
| UART0 | M0: VCCIO0; M1: VCCIO1 |
| UART1 | M0: VCCIO4; M1: VCCIO4 |
| UART2 | M0: VCCIO3; M1: VCCIO0 |
| UART3 | M0: VCCIO4; M1: VCCIO4 |
| UART4 | VCCIO2 |
| UART5 | M0: VCCIO0; M1: VCCIO1 |
| UART6 | M0: VCCIO3; M1: VCCIO3 |
| UART7 | M1/M2 ↔ M0: VCCIO3; M1: VCCIO0 * |

### URART RTSN / CTSN {#uart-rtsn--ctsn}

| Interface | Groupe Mux : domaine d'approvisionnement |
| --- | --- |
| UART0_RTSN / UART0_CTSN | -- |
| UART1_RTSN / UART1_CTSN | VCCIO4 |
| UART2_RTSN / UART2_CTSN | M0: VCCIO3; M1: VCCIO0 |
| UART3_RTSN / UART3_CTSN | VCCIO4 |
| UART4_RTSN / UART4_CTSN | VCCIO2 |
| UART5_RTSN / UART5_CTSN | M0: VCCIO0; M1: VCCIO1 |
| UART6_RTSN / UART6_CTSN | VCCIO3 |
| UART7_RTSN / UART7_CTSN | M0: VCCIO3; M1: VCCIO0 |

### SPI {#spi}

| Interface | Groupe Mux : domaine d'approvisionnement |
| --- | --- |
| SPI0 | VCCIO4 |
| SPI1 | VCCIO0 |

### I2C {#i2c}

| Interface | Groupe Mux : domaine d'approvisionnement |
| --- | --- |
| I2C0 | M0: VCCIO4; M1: VCCIO4 |
| I2C1 | M0: VCCIO4; M1: VCCIO4 |
| I2C2 | M1: VCCIO0 |
| I2C3 | M0: VCCIO0; M1: VCCIO3 |
| I2C4 | VCCIO2 |
| I2C5 | M0: VCCIO0; M1: VCCIO1 |
| I2C6 | M0: VCCIO3; M1: VCCIO1 |
| I2C7 | VCCIO2 |
| HDMI_TX_I2C | PMUIO0 |

### PWM {#pwm}

| Interface | Groupe Mux : domaine d'approvisionnement |
| --- | --- |
| PWM0 | M0: VCCIO4; M1: VCCIO0 |
| PWM1 | M0: VCCIO4; M1: VCCIO0 |
| PWM2 | M0: VCCIO4; M1: VCCIO0 |
| PWM3 | M0: VCCIO4; M1: VCCIO2 |
| PWM4 | M0: VCCIO4; M1: VCCIO0 |
| PWM5 | M0: VCCIO4; M1: VCCIO3 |
| PWM6 | M0: VCCIO4; M1: VCCIO0; M2: VCCIO3 |
| PWM7 | M0: VCCIO4; M1: VCCIO0 |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 76](/assets/rk3528-hardware-series/rk3528-p76.webp)](/assets/rk3528-hardware-series/rk3528-p76.webp)

RK3528 · CN · PDF 76

[![RK3528 · RK3528 / RK3528A mise en réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 79](/assets/localized/figures/en/10930c7f1953660f2c91.webp)](/assets/localized/figures/en/10930c7f1953660f2c91.webp)

RK3528 · CN · PDF 79

[![RK3528 · RK3528 / RK3528A réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 78](/assets/localized/figures/en/502a27838b6cd247b31a.webp)](/assets/localized/figures/en/502a27838b6cd247b31a.webp)

RK3528 · CN · PDF 78

[![RK3528 · RK3528 / RK3528A mise en réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 80](/assets/localized/figures/en/69a83b93a17d94154872.webp)](/assets/localized/figures/en/69a83b93a17d94154872.webp)

RK3528 · CN · PDF 80

[![RK3528A · RK3528 / RK3528A réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 76](/assets/localized/figures/en/dab7714bb304a78cf6a8.webp)](/assets/localized/figures/en/dab7714bb304a78cf6a8.webp)

RK3528A · CN · PDF 76

[![RK3528A · RK3528 / RK3528A mise en réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 79](/assets/localized/figures/en/cd8c51a535f0e61d56a8.webp)](/assets/localized/figures/en/cd8c51a535f0e61d56a8.webp)

RK3528A · CN · PDF 79

[![RK3528A · RK3528 / RK3528A réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 78](/assets/localized/figures/en/02eec563a527afea2ffd.webp)](/assets/localized/figures/en/02eec563a527afea2ffd.webp)

RK3528A · CN · PDF 78

[![RK3528A · RK3528 / RK3528A mise en réseau et contrôle: RGMII, PHY, UART, I2C et PWM · PDF 80](/assets/localized/figures/en/6e7b8a869639cf489824.webp)](/assets/localized/figures/en/6e7b8a869639cf489824.webp)

RK3528A · CN · PDF 80

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A affichage et audio: HDMI, CVBS, STI et la disposition analogique](/fr/articles/rk3528-rk3528a-display-audio-design/)
- [RK3528 / RK3528A Examen des PCB : empilement, fanout, chemins de retour et protection](/fr/articles/rk3528-rk3528a-pcb-stackup-signal-integrity/)
