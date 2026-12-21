---
title: 'RK3572 USB et Type-C: programmation, rôles et détection de puissance'
description: Concevoir et valider RK3572 USB DRD, Combo PHY, détection VBUS, puissance de type C et accès au service.
excerpt: Concevoir et valider RK3572 USB DRD, Combo PHY, détection VBUS, puissance de type C et accès au service.
translation_key: rk3572-usb-typec-power-design
slug: rk3572-usb-typec-power-design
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
image: /assets/rk3572-hardware-20261119/guide-en-2-68.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

La conception USB RK3572 doit coordonner les données et les rôles de puissance. Type-C est un format de connecteur, pas une preuve du mode DP Alt ou du support USB PD. Carter le contrôleur DRD, Combo PHY, VBUS, CC détection et chemin de programmation individuellement pour éviter un schéma qui semble complet mais ne peut pas énumérer ou flasher.

## 1. Relations entre les DRD et les PHY de USB3 et Combo {#1-usb3-drd-and-combo-phy-relationships}

RK3572 possède deux chemins DRD USB3. USB2 et SuperSpeed dans un chemin doivent utiliser le même rôle HOST/DEVICE, et non les mêmes rôles opposés. Combo PHY0 peut servir USB3 DRD0, PCIe0 M0 ou SATA0 M0; PHY1 peut servir USB3 DRD1, PCIe0 M1 ou SATA0 M1. Les différents noms d'interface ne permettent pas l'utilisation simultanée d'un PHY.

[![Multiplexage Combo PHY0](/assets/rk3572-hardware-20261119/guide-en-2-63.webp)](/assets/rk3572-hardware-20261119/guide-en-2-63.webp)

*Combo PHY0 multiplexage*

[![Connexion de référence USB3 DRD0](/assets/rk3572-hardware-20261119/guide-en-2-68.webp)](/assets/rk3572-hardware-20261119/guide-en-2-68.webp)

* connexion de référence USB3 DRD0*

[![Multiplexage Combo PHY1](/assets/rk3572-hardware-20261119/guide-en-2-69.webp)](/assets/rk3572-hardware-20261119/guide-en-2-69.webp)

*Combo PHY1 multiplexage*

[![Connexion de référence USB3 DRD1](/assets/rk3572-hardware-20261119/guide-en-2-74.webp)](/assets/rk3572-hardware-20261119/guide-en-2-74.webp)

* connexion de référence USB3 DRD1*

## 2. Préserver le chemin de programmation {#2-preserve-the-programming-path}

Même un produit principalement USB-host a besoin d'un accès au service à DRD0 DP/DM, VBUSDET et Maskrom forcé. Configurations de référence paire USB2 DRD0 avec un PHY haute vitesse assigné à PCIe/SATA, mais le diagramme mux sélectionné doit être suivi plutôt que de conserver une connexion SuperSpeed inactive. Conserver la numérotation DRD0/DRD1 cohérente entre l'arborescence schématique et l'arborescence des périphériques.

[![USB2 DRD0 et connexion de service](/assets/rk3572-hardware-20261119/guide-en-2-75.webp)](/assets/rk3572-hardware-20261119/guide-en-2-75.webp)

*USB2 DRD0 et connexion de service*

## 3. VBUSDET, ID et l'entrée 5 V {#3-vbusdet-id-and-the-5-v-input}

| Article | Exigences de conception |
|---|---|
| ID | Tirage interne d'environ 12 k-. à 1.8 V; protéger et match niveaux |
| VBUSDET | Tirage interne d'environ 40 k.; 3 V typique, recommander 2,7–3.3 V; seuil de détection >2.3 V |
| DP / DM | 2.2 Résistances série Φ |
| SuperSpeed TX / RX | TX: 100 nF, 0201; RX: 0 ↓ |

[![Référence du diviseur de détection VBUS](/assets/rk3572-hardware-20261119/guide-en-2-76.webp)](/assets/rk3572-hardware-20261119/guide-en-2-76.webp)

* Référence du diviseur de détection VBUS*

Ne pas appliquer directement 5 V VBUS sur VBUSDET. L'analyse du diviseur doit comprendre les tolérances et les retraits internes d'environ 40 k. Les circuits de référence de type C, Micro-USB et d'hôte fixe diffèrent; sélectionnez une topologie définie avant de vérifier la puissance et les transitions de rôles.

## 4. Limite du courant d'hôte et détection CC de type C {#4-host-current-limiting-and-type-c-cc-detection}

[![Référence de limite actuelle de l'hôte USB](/assets/rk3572-hardware-20261119/guide-en-2-80.webp)](/assets/rk3572-hardware-20261119/guide-en-2-80.webp)

*USB Hôte référence à la limite actuelle*

Route host 5 V via un commutateur de limite de courant et vérifier le contrôle GPIO par rapport au domaine 3.3 V de référence. Le guide donne 22 μF plus 100 nF de découplage. Une capacité plus grande dans un exemple de conduite portable nécessite encore une analyse par inrush, par limite actuelle et par tête d'approvisionnement; la capacité ne peut à elle seule fixer une fourniture de taille inférieure. Dual-PMIC V1.4 utilise HUSB311 pour CC et la manipulation partagée adaptateur/type-C VDC; une autre détection GPIO n'est pas une PD USB.

## 5. Choisir ensemble les contraintes ESD et PCB {#5-choose-esd-and-pcb-constraints-together}

[![Référence de protection du type C](/assets/rk3572-hardware-20261119/guide-en-2-81.webp)](/assets/rk3572-hardware-20261119/guide-en-2-81.webp)

* Référence de protection du type C*

| Article | USB 2.0 | USB 3.x |
|---|---|---|
| Impédance différentielle | 90 Ω ±10% | 90 Ω ±10% |
| Poignée intra-paire | <3 ps/ 20 mil | <1 ps/ 6 mil |
| Longueur | <6 en | <6 en |
| Voies de signalisation | Préférez ≤4, maximum 6 | ≤2 |
| Capacité de protection utilisée ici | ≤1 pF | ≤0.2 pF |

Le chapitre de circuit donne des limites ESD de ≤3 pF pour USB2 et ≤0,25 pF pour SuperSpeed, tandis que le chapitre PCB utilise des limites plus serrées ≤1 pF et ≤0,2 pF. Cet article utilise les valeurs plus serrées et enregistre la différence. Confirmer les paramètres S du dispositif de protection réel et la perte totale de canal. Vérifiez au moins la clairance 4W autour des paires SuperSpeed et des plans de référence continue.

## 6. Valider au-delà d'un dénombrement {#6-validate-beyond-one-enumeration}

Testez séparément USB2 et SuperSpeed, les deux orientations de connecteur, transitions hôte/dispositif, les dispositifs fixés au démarrage à froid, prise chaude, limite de courant court-circuit, reprise et programmation Maskrom. Enregistrez les câbles, périphériques, versions BSP et device-tree. Pour le fonctionnement USB2 seulement, vérifiez la sélection PHY, le chemin SuperSpeed et le changement d'orientation; pour aucun dénombrement, commencez par VBUSDET, CC/ID, DP/DM et la puissance.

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
