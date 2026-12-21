---
title: 'RK3572 PCIe et SATA: multiplexage, horloges et routage Combo PHY'
description: Résoudre le nombre de contrôleurs/PHY RK3572 et examiner les uxing PCIe/SATA, les horloges de référence, les bandes latérales et les contraintes PCB.
excerpt: Résoudre le nombre de contrôleurs/PHY RK3572 et examiner les uxing PCIe/SATA, les horloges de référence, les bandes latérales et les contraintes PCB.
translation_key: rk3572-high-speed-interface-design
slug: rk3572-high-speed-interface-design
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
image: /assets/rk3572-hardware-20261119/guide-en-2-84.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

Pour les SSD RK3572, les lecteurs SATA et les périphériques rapides, commencez par la carte contrôleur-à-PHY plutôt que le nombre de connecteurs. Trois PHY Combo ne signifient pas trois PCIe indépendants plus trois contrôleurs SATA indépendants. Les routes M0/M1 d'un contrôleur ne sont pas deux ports utilisables simultanément.

## 1. Résoudre les comptes d'interface et le multiplexage d'abord {#1-resolve-interface-counts-and-multiplexing-first}

| PHY | Fonctions sélectionnables |
|---|---|
| Combo PHY0 | PCIe0_M0 / SATA0_M0 / USB3_DRD0 |
| Combo PHY1 | PCIe0_M1 / SATA0_M1 / USB3_DRD1 |
| Combo PHY2 | PCIe1 / SATA1 |

[![PCIe map contrôleur-à-PHY](/assets/rk3572-hardware-20261119/guide-en-2-84.webp)](/assets/rk3572-hardware-20261119/guide-en-2-84.webp)

* Carte du contrôleur PCIe à PHY

Le Guide matériel V1.1 décrit explicitement deux contrôleurs PCIe 2.1 x1, RC seulement sans mode EP, et deux contrôleurs SATA. La fiche technique V1.1 énumère deux interfaces PCIe/SATA/USB Combo et une interface PCIe/SATA Combo : trois chemins PHY multiplexés. Les comptages des contrôleurs et les dénombrements des PHY décrivent différentes ressources. Ne pas ajouter d'autres voies de mux et revendiquer trois ports PCIe ou SATA indépendants; les interfaces exposées dépendent toujours de la conception du panneau.

[![Combinaison de référence de USB2 et PCIe0](/assets/rk3572-hardware-20261119/guide-en-2-66.webp)](/assets/rk3572-hardware-20261119/guide-en-2-66.webp)

*Combinaison de référence de USB2 et PCIe0*

[![Combinaison de référence de USB2 et SATA0](/assets/rk3572-hardware-20261119/guide-en-2-67.webp)](/assets/rk3572-hardware-20261119/guide-en-2-67.webp)

*Combinaison de référence de USB2 et SATA0*

## 2. Horloges de référence PCIe et signaux à bande latérale {#2-pcie-reference-clocks-and-sideband-signals}

PCIE0/1_REFCLKP/N peut être en entrée ou en sortie, par défaut pour une sortie externe EP. Identifier la source d'horloge 100 MHz; ne pas configurer les deux extrémités comme sorties. TX utilise des condensateurs de série 100 nF, de préférence 0201; RX et REFCLK se connectent directement comme spécifié. L'inversion de polarité TXP/TXN est prise en charge par protocole, pas la permission d'échanger d'autres horloges, voies ou commandes.

[![Horloge de référence comme sortie](/assets/rk3572-hardware-20261119/guide-en-2-87.webp)](/assets/rk3572-hardware-20261119/guide-en-2-87.webp)

* Horloge de référence en sortie*

[![Horloge de référence en entrée](/assets/rk3572-hardware-20261119/guide-en-2-88.webp)](/assets/rk3572-hardware-20261119/guide-en-2-88.webp)

* Horloge de référence en entrée*

| Article | Besoins |
|---|---|
| CLKREQN | Utiliser la broche fonctionnelle, pas un GPIO ordinaire |
| PERSTN / WAKEN / PRSNT | Des GPIO assortis de tension peuvent être utilisés; vérifier la direction et l'état par défaut |
| CLKREQN M0 / M1 / M2 / M3 | VCCIO4 / VCCIO3 / VCCIO2 / VCCIO6 |
| Niveau de contrôle standard du lot | 3.3 V |

## 3. Câblage SATA, prise chaude et multiplicateurs de port {#3-sata-wiring-hot-plug-and-port-multipliers}

[![Contrôleurs SATA et PHY Combo](/assets/rk3572-hardware-20261119/guide-en-2-82.webp)](/assets/rk3572-hardware-20261119/guide-en-2-82.webp)

*Contrôleurs SATA et Combo PHYs*

SATA prend en charge 1,5/3/6 Gbit/s et eSATA. Le guide permet jusqu'à cinq appareils par port à travers un multiplicateur de port. Ils partagent la bande passante en amont et n'ajoutent pas de contrôleurs. Les deux SATA TX et RX utilisent 10 condensateurs de couplage AC nF, de préférence 0201; ne copiez pas la valeur PCIe TX de 100 nF. Placez une protection eSATA près du connecteur avec une capacité parasitaire ne dépassant pas 0,4 pF.

SATA0_ACTLED et SATA1_ACTLED indiquent une activité, avec des positions de taille en VCCIO4/VCCIO6. Le CPDET, le MPSWIT et la DPPPC sont des ressources de contrôle partagées attribuées à un contrôleur par des registres. Deux connecteurs de connexion à chaud ne doivent pas revendiquer la même ressource de façon indépendante. Les commutateurs de puissance, le séquençage des connecteurs et le support de la prise à chaud du système d'exploitation doivent également s'aligner.

## 4. Impédance, longueur et protection des PCB {#4-pcb-impedance-length-and-protection}

| Article | PCIe | SATA |
|---|---|---|
| Impédance différentielle | 85 γ ±10 %; REFCLK 100 Φ ±10 % | 100 Ω ±10% |
| Poignée intra-paire | <1 ps/ 6 mil | <1 ps/ 6 mil |
| Longueur | <6 en | <6 en |
| Voies de signalisation | ≤2 | ≤2 |
| accouplement à courant alternatif | TX 100 nF ±20% | TX/RX 10 nF ±20% |
| Espacement des paires | ≥4W | ≥4W |

Vérifiez séparément l'écart entre les aiguilles de PCIe et la limite inférieure à 12 mil. Préférez 5W des paires de données aux autres signaux, avec 4W minimum. SATA préfère 100 ↓; toute cible inférieure autorisée par le guide nécessite un examen des cumuls et des simulations. La tolérance n'est pas une raison d'ignorer l'impédance. Fournir des chemins de retour lors des transitions et éviter les scissions de plan de référence.

## 5. Interfaces et évocations non utilisées {#5-unused-interfaces-and-bring-up}

La procédure PCIe non utilisée couvre les données/heures flottantes, le traitement de l'approvisionnement et les nœuds DTS inactivés. Vérifier d'abord si USB ou SATA utilise toujours le PHY partagé; désactiver PCIe ne permet pas de mettre à la terre une fourniture nécessaire à une autre fonction active. Lors de l'apport, établir la puissance, REFCLK, PERSTN et PHY sélection, puis inspecter la vitesse de liaison, la largeur, les erreurs et les E/S durables. Reprise d'essai et cycle de puissance périphérique séparément.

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
