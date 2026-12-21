---
title: 'Conception de puissance RK3572 : domaines, options RK806-5 et double-PMIC'
description: RK3572 domaines d'approvisionnement, rétention, composants RK806-5 et contrôles de détection de type C double-PMIC.
excerpt: RK3572 domaines d'approvisionnement, rétention, composants RK806-5 et contrôles de détection de type C double-PMIC.
translation_key: rk3572-power-domains-pmic
slug: rk3572-power-domains-pmic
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
image: /assets/rk3572-hardware-20261119/guide-en-2-54.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

La conception de la puissance RK3572 est plus que la connexion de rails de tension. Il doit tenir compte du séquençage de domaine, des charges dynamiques, de la rétention DDR, des chemins de réveil et de la rétroalimentation à travers les périphériques. L'option RK806-5 et RK809C-8 plus RK805B-8 ne peuvent pas être échangées simplement en comptant les sorties.

## 1. Sélectionnez l'architecture de référence {#1-select-the-reference-architecture}

Le paquet dirige les conceptions ordinaires non-batterie AIoT vers RK806-5/RK806S-5 et les projets de batteries vers la branche RK809C-8 plus RK805B-8. Les variantes correspondantes de -5 de RK806 et RK806S sont présentées comme des options compatibles, mais les recommandations d'entrée et la configuration OTP comptent toujours. RK806-2 n'est pas un substitut direct de RK806-5. Le nom de base RK806 n'identifie pas la séquence de puissance.

[![Connexion RK806 typique](/assets/rk3572-hardware-20261119/guide-en-2-50.webp)](/assets/rk3572-hardware-20261119/guide-en-2-50.webp)

*Connexion Typique RK806*

## 2. Arbre de puissance et séquences d'interface locale {#2-power-tree-and-local-interface-sequences}

[![Arbre de puissance RK3572](/assets/rk3572-hardware-20261119/guide-en-2-54.webp)](/assets/rk3572-hardware-20261119/guide-en-2-54.webp)

* Arbre de puissance RK3572*

| Bloc | Séquence locale |
|---|---|
| UFS | 0.85 V → 1.8 V |
| USB | 0.75 V → 1.8 V → 3.3 V |
| MIPI / HDMI / eDP | 0.75 V → 1.8 V |
| PCIe / SATA / Combo USB PHY | 0.85 V → 1.8 V |
| PHY DE DDR | DVDD → VDDQH → VDDQ / CKVDDQ |

Les séquences d'interfaces locales ne sont qu'une partie de l'arborescence complète de la puissance. La référence place d'abord les fournitures liées au noyau, suivie par 1.8 V, DDR VDD2/1.2 V, les fournitures 3.3 V et SD sélectionnées, DDR 0.9 V et 3.3 V, DDRPHY_VDDQ et enfin RESET_L version. Les suffixes S0/S3 décrivent les états de puissance de la conception de référence ; ils ne définissent pas en eux-mêmes le comportement de secours sur une autre carte.

## 3. Les sources de réveil déterminent la puissance de rétention {#3-wake-sources-determine-retention-power}

| Cas d'utilisation | Conditions de conservation à vérifier |
|---|---|
| État de référence de la puissance la plus faible | DDRPHY_VDDQH + PMU_LOGIC + PMUIO0/1 |
| HID USB | OSC + USB2 PHY |
| Sèche-cheveux USB 4G | OSC + PLL + LOGIC + USB |
| Voix / réveil de la GCAC | OSC + PLL + LOGIC |
| CEC | OSC + LOGIC |
| IR / PWM | OSC; sélectionnez un PMU-domaine PWM |
| Autres GPIO | COS + LOGIQUE + VCCIO correspondant |

Il s'agit d'éléments de rétention liés au réveil du guide, qui seront combinés avec les exigences du DDR, du PRIC et des périphériques. Configurer la rétention GPIO avant de désactiver LOGIC. Si un périphérique reste alimenté pendant que le SOC I/O est éteint, vérifiez l'alimentation en marche arrière et les retraits involontaires. Valider la suspension/reprise en utilisant le courant, les tensions de domaine, la source de sillage et reprendre les journaux ensemble.

## 4. RK806 commande, boutons et alimentation d'entrée {#4-rk806-control-buttons-and-input-supply}

| Vérifier | Exigences de conception |
|---|---|
| VCCA | Appliquer en premier ou avec d'autres entrées; ne pas laisser tomber les autres entrées |
| I2C | CS -> VCCA; SDA/SCL: 2.2 k-> PMUIO0 |
| RESETB | 100 nF; capacité totale ≤0,3 μF |
| PWRON | 45 k. Tirage interne; faible pour 20 ms démarre la puissance |
| VDC | Seuil élevé pour 0.8 V; recommander >1 V et pas plus que VCCA |

Séparer la spécification d'entrée RK806 de la recommandation du tableau de référence : la plage d'exploitation documentée est de 2,7–5.5 V, alors que la référence ordinaire RK806 recommande 4 V. Vérifier la capacité d'entrée de l'option RK806S spécifique aussi. L'arrêt à longue pression peut sélectionner 6/8/10/12 s. Le maintien de VDC à une hauteur permanente affecte l'arrêt du matériel, donc coordonnez-le avec les boutons et le démarrage automatique.

## 5. Inducteurs, condensateurs et charges dynamiques {#5-buck-inductors-capacitors-and-dynamic-loads}

| Boucle | Iout max | Cin / Cout | L | Émission | DCR |
|---|---|---|---|---|---|
| 1 | 6.5 A | 22 / 66 µF | 0.24 µH | ≥7.8 A | <15 mΩ |
| 2–4 | 5 A | 22 / 66 µF | 0.24 µH | ≥6.5 A | <20 mΩ |
| 5–10 | 3 A | 10 / 44 µF | 0.47 µH | ≥4 A | <40 mΩ |

Il s'agit de conditions de sélection de référence, et non d'estimations additives de la consommation de RK3572. Vérifiez la température de l'inducteur, le biais DC et la saturation transitoire, et évaluez la capacité céramique après la dégradation des DC-bias. La capacité de sortie de l'ODL est d'au moins 2,2 μF. L'entrée PLDO doit dépasser sa sortie d'au moins 0.2 V et être au moins 2 V. NLDO a également besoin de la tête de lit 0.2 V, avec une sortie en plus limitée par VCCA − 1.5 V.

## 6. Détection de type C dans le double-PCIC V1.4 {#6-type-c-detection-in-dual-pmic-v14}

La référence V1.4 double-CMIC du 2026-10-12 ajoute la détection HUSB311 pour un adaptateur et le partage de type C RK809C VDC (pin 61). HUSB311 est la valeur par défaut de la note de modification, avec les autres parties de détection GPIO non peuplées. La détection de tension GPIO n'est pas une implémentation complète de PD USB. Lorsque vous réutilisez un schéma plus ancien, examinez la détection CC, le VDC, l'insertion/l'élimination et l'arrêt ensemble.

## 7. Liste de contrôle avant la mise en service et en première ligne {#7-pre-layout-release-and-first-board-checklist}

Enregistrez le suffixe complet du CPP, le PAO, la source d'entrée, les tensions ferroviaires et les budgets courants. Vérifiez les états GPIO par défaut, le rétroalimentation périphérique, le séquençage RESET_L et DDR. Mesurer la botte froide, la réinitialisation à chaud, l'arrêt à longue pression et l'insertion/l'élimination de puissance. Les essais de charge doivent combiner CPU, NPU, DDR et périphériques; inspecter les minimums de tension et les ondulations sur une portée, et non pas seulement les lectures multimètres moyennes.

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
