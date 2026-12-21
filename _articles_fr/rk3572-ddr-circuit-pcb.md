---
title: 'Conception de DDR RK3572: circuits LPDDR4X et LPDDR5 et contraintes de PCB'
description: Coordonnez RK3572 DRAM, ZQ, puissance et modèles, puis vérifiez LPDDR4X/LPDDR5 Clin d'œil et intégrité de la puissance.
excerpt: Coordonnez RK3572 DRAM, ZQ, puissance et modèles, puis vérifiez LPDDR4X/LPDDR5 Clin d'œil et intégrité de la puissance.
translation_key: rk3572-ddr-circuit-pcb
slug: rk3572-ddr-circuit-pcb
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
image: /assets/rk3572-hardware-20261119/guide-en-2-11.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

La conception de RK3572 DDR nécessite un choix coordonné de l'organisation DRAM, du câblage, du modèle PCB et de DDRBIN. -LPDDR5, 8 GB , seul est insuffisant : les rangs, le paquetage, la cartographie par octets, les fournitures et les paramètres d'entraînement affectent le démarrage fiable. Commencez par un modèle de fournisseur assorti, puis vérifiez le moment et l'intégrité de la puissance pour la pile réelle.

## 1. Largeur, capacité et topologie des bus {#1-bus-width-capacity-and-topology}

| Article | Besoins |
|---|---|
| Contrôleur | 32 bits; 1 canal; ≤4 rangs; ≤16 GB |
| LPDDR4 / LPDDR4X | ≤4266 MT/s |
| LPDDR5 / LPDDR5X | ≤5500 MT/s |
| LPDDR4 / LPDDR4X, V1.1 | R17 est non soutenu avec deux rangs |

Les limites ne valident pas toutes les combinaisons de capacités, de paquets et de grades. -64 bits DRAM , dans un dessin de référence, décrit l'organisation du paquet mémoire et le schéma de connexion ; il ne fait pas le contrôleur RK3572 64 bits. La référence à deux dispositifs nécessite des capacités égales. Correspond au modèle et au RADBIN.

[![Raccordement point à point avec DRAM 32 bits](/assets/rk3572-hardware-20261119/guide-en-2-11.webp)](/assets/rk3572-hardware-20261119/guide-en-2-11.webp)

* Connexion point à point avec DRAM 32 bits*

[![Topologie alternative de l'emballage DRAM](/assets/rk3572-hardware-20261119/guide-en-2-12.webp)](/assets/rk3572-hardware-20261119/guide-en-2-12.webp)

* Topologie alternative de l'emballage DRAM*

## 2. Quels signaux peuvent être échangés {#2-which-signals-may-be-swapped}

| Article | Besoins |
|---|---|
| Voies d'octets | Uniquement les octets 0.001 et 2.003; aucun swap de groupe |
| DQ | Peut échanger au sein d'un octet; enregistrer la cartographie |
| DM / CLK / CS / WCK / DQS | Ne pas appliquer des swaps de style DQ arbitraires |
| CA_A0–CA_A5 | Swappable dans le groupe; CA_A6 est exclu |
| 4 rangs | Continuer à faire une cartographie cohérente entre les rangs |

## 3. Fournitures et ZQ: distinguer SoC de DRAM {#3-supplies-and-zq-distinguish-soc-from-dram}

| Noeud | LPDDR4 | LPDDR4X | LPDDR5 / 5X |
|---|---|---|---|
| DRAM VDD1 | 1.8 V | 1.8 V | 1.8 V |
| DRAM VDD2 / VDD2H | 1.1 V | 1.1 V | 1.05 V |
| DRAM VDD2L | — | — | 0.9 / 1.05 V |
| DRAM VDDQ | 1.1 V | 0.6 V | 0.5 V |
| VDDQ PHY / CKVDDQ | 0.75 V | 0.6 V | 0.5 V |
| PHY VDDQH | 1.1 V | 1.1 V | 1.05 V |

Le tableau reprend les exemples de fourniture du guide; la fiche de données DRAM sélectionnée demeure en vigueur pour cet appareil. SoC ZQ utilise 120 ↓, 1% à DDRPHY_VDDQ_S0. DRAM ZQ utilise 240 ↓, 1%: à VDD2 pour LPDDR4 et VDDQ pour LPDDR4X/LPDDR5. LPDDR4 ODT_CA se connecte à VDD2. Vérifiez à la fois la résistance et le filet de destination; les deux circuits ZQ ne sont pas identiques.

[![Pin RK3572 DDR ZQ](/assets/rk3572-hardware-20261119/guide-en-2-9.webp)](/assets/rk3572-hardware-20261119/guide-en-2-9.webp)

*RK3572 DDR pin ZQ*

[![Références DRAM ZQ et ODT](/assets/rk3572-hardware-20261119/guide-en-2-10.webp)](/assets/rk3572-hardware-20261119/guide-en-2-10.webp)

*Références DRAM ZQ et ODT*

## 4. LPDDR5 CK, WCK et RDQS {#4-lpddr5-ck-wck-and-rdqs}

LPDDR5 sépare l'horloge de commande CK de l'horloge de données WCK, qui peut fonctionner à deux ou quatre fois CK; lit également utiliser RDQS. Les groupes de routage, les correspondances de retard et la formation doivent suivre cette architecture plutôt que d'hériter de toutes les règles LPDDR4. DDRPHY_VDDQH est toujours nécessaire pour l'état de rétention de faible puissance; vérifier l'auto-réfrigération et reprendre avant de retirer d'autres fournitures.

## 5. Impédance des PCB et correspondance des délais {#5-pcb-impedance-and-delay-matching}

| Article | Besoins |
|---|---|
| DQ / DM / CA | 40–45 - ±10 %; préférence 40 - |
| CLK / DQS / WCK | Différence de 90 ± 10 % |
| DQ/DM - -QQS/WCK | ≤45 ps / ≤90 mil |
| CA/contrôle -KLK | ≤45 ps / ≤90 mil |
| Poignée intra-paire | ≤1 ps / ≤5 mil |
| LPDDR5: DQS/WCK -- | ≤130 ps / ≤550 mil |
| LPDDR4: DQS - - CLK | ≤ 90 ps / ≤ 410 mil |

Le guide énumère les contraintes ps et mil; elles n'établissent pas de facteur de conversion universel. Le retard dépend de la mise en place, du diélectrique et des vias. Vérifiez d'abord la durée du vol, y compris les vias. L'espacement ordinaire est d'au moins 2W; les horloges ou strobes par rapport aux autres traces devraient de préférence utiliser au moins 3W, avec 2W comme minimum. L'espacement de la sérépentine S est d'au moins 3W; les moyennes serrées ne remplacent pas l'analyse de la chronologie.

[![Contraintes d'espacement de la sérépentine](/assets/rk3572-hardware-20261119/guide-en-3-113.webp)](/assets/rk3572-hardware-20261119/guide-en-3-113.webp)

* Contraintes d'espacement de la serpentine*

## 6. Plans de référence, retour vias et intégrité de la puissance {#6-reference-planes-return-vias-and-power-integrity}

[![Retourner vias près des transitions de calque](/assets/rk3572-hardware-20261119/guide-en-3-109.webp)](/assets/rk3572-hardware-20261119/guide-en-3-109.webp)

*Retour vias près des transitions de calque*

[![Accord de signalisation et de retour](/assets/rk3572-hardware-20261119/guide-en-3-110.webp)](/assets/rk3572-hardware-20261119/guide-en-3-110.webp)

* Accord de signature et de retour*

Lors des transitions de couches, le guide limite la distance centre-centre à un retour proche par l'intermédiaire de 25 mil. Fournir des voies de retour adjacentes, des références continues au sol et au moins 12 millions de traces aux bords du plan de référence. Vérifiez au moins 0,8 vias sol par broche de sol DRAM. Horloge garde au sol par espacement n'est pas plus de 400 mil. L'élimination des produits non utilisés par les tampons doit respecter les contraintes de fabrication et de fiabilité.

| Chemin de fer | 100 kHz–30 MHz | 30–100 MHz |
|---|---|---|
| LPDDR4X VDD2 / VDDQ; LPDDR5 VDDQ / VDD2H | ≤0.03 Ω | ≤0.04 Ω |
| LPDDR5 VDD2L | ≤0.075 Ω | ≤0.08 Ω |

Évaluer ces cibles de RPN avec un ensemble, un découplage et une simulation des PCB. Le signal dense via ne doit pas couper les plans de puissance. Gardez les voies de retour du condensateur à courte distance; le guide demande au moins deux vias de puissance/de sol pertinents pour 0603/0805 condensateurs. Les essais de première embarquement doivent couvrir les démarrages à froid, les réinitialisations répétées, la détection de capacité, la contrainte mémoire, la variation de température et la suspension/resume. Une botte réussie n'est pas une qualification de DDR.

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
