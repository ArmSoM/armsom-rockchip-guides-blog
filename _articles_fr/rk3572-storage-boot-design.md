---
title: 'Stockage et démarrage RK3572: câblage et alimentation eMMC, UFS et FSPI'
description: 'RK3572 eMMC, UFS et FSPI : limites de démarrage, alimentations, domaines de tension, câblage et contrôles PCB.'
excerpt: 'RK3572 eMMC, UFS et FSPI : limites de démarrage, alimentations, domaines de tension, câblage et contrôles PCB.'
translation_key: rk3572-storage-boot-design
slug: rk3572-storage-boot-design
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
image: /assets/rk3572-hardware-20261119/guide-en-2-22.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

La sélection de eMMC, UFS ou SPI Flash pour RK3572 nécessite de vérifier l'accès à BootROM, la capacité de contrôleur, la tension d'entrée/sortie, le multiplexage des broches et les contraintes de PCB ensemble. En particulier, distinguez la révision du périphérique UFS de la vitesse de l'hôte : un appareil plus récent ne met pas à niveau le contrôleur RK3572 UFS 2.0.

## 1. Choisir un chemin de stockage {#1-choosing-a-storage-path}

| Article | Exigences de conception |
|---|---|
| eMMC | eMMC 5.1; HS400 Strobe amélioré / HS400 / HS200 / DDR50; 1/4/8-bit |
| UFS | UFS 2.0 hôte, 2 voies, 5,8 Gbit/s/lane; les appareils compatibles restent limités à l'hôte |
| FSPI0 | Actions Pins eMMC; VCCIO0 est 1.8 V |
| FSPI1 | M0 utilise VCCIO1; M1 utilise VCCIO4; configurer l'ensemble du domaine de manière cohérente |

Le support SDK du système de fichiers n'établit pas le support direct de BootROM. Un disque système PCIe SSD nécessite toujours un chargeur de démarrage à partir d'un support de démarrage pris en charge. La sélection de démarrage ADC et l'implémentation de bootloader déterminent le chemin. Préserver la programmation USB DRD0 plutôt que de dépendre entièrement d'un stockage sain pour l'entretien.

## 2. eMMC: CMD, D0, CLK et STRB {#2-emmc-cmd-d0-clk-and-strb}

[![Connexion de référence eMMC](/assets/rk3572-hardware-20261119/guide-en-2-18.webp)](/assets/rk3572-hardware-20261119/guide-en-2-18.webp)

* connexion de référence eMMC*

| Article | Exigences de conception |
|---|---|
| CMD | Tirage externe de 10 k |
| D0 | Réserver une traction de 10 k. ; vérifier la référence pour les tractions internes sur d'autres lignes de données |
| CLK | Série 0 Φ à SoC; réserve 10 pF au sol près de eMMC |
| STRB | 0 ↓ près de eMMC; réservez une traction de 47 k |
| RST_n | La référence par défaut n'est pas connectée avec la réinitialisation CMD; les besoins de réinitialisation matérielle sont vérifiés, 0 ↓ et 100 nF |

eMMC et FSPI0 partagent le domaine de tension. Un flash compatible 3.3 V ne justifie pas de changer VCCIO0 en 3.3 V. La capacité, la disponibilité HS400 et la disponibilité améliorée de strobe dépendent également de l'appareil et du BSP. Le démarrage réussi en mode lent ne valide pas le mode à grande vitesse cible.

## 3. Compatibilité et fournitures UFS {#3-ufs-compatibility-and-supplies}

Le guide énumère les options de connexion pour les périphériques UFS 2.0/2.1/2.2/3.0/3.1, et non UFS 4.0. VCCIO7 pour RTTN et REFCLK est 1.2 V. Les fournitures PHY à 0.85 V et 1.8 V, SoC VCCIO7 et l'appareil VCC/VCCQ/VCCQ2 sont des filets distincts qui nécessitent des vérifications individuelles.

| Dispositif UFS | VCC | VCCQ | VCCQ2 |
|---|---|---|---|
| 2.0 | 3.3 V | 1.2 V | 1.8 V |
| 2.1 / 2.2 | 3.3 V | — | 1.8 V |
| 3.0 / 3.1 | 2.5 / 3.3 V | 1.2 V | — |

[![Domaines d'entrée/sortie et d'offre de l'UFS](/assets/rk3572-hardware-20261119/guide-en-2-20.webp)](/assets/rk3572-hardware-20261119/guide-en-2-20.webp)

*Frais d'entrée et de sortie et domaines d'approvisionnement*

[![Connexion de référence UFS](/assets/rk3572-hardware-20261119/guide-en-2-22.webp)](/assets/rk3572-hardware-20261119/guide-en-2-22.webp)

*Fixation de référence de l'UFS*

Connexion TX/RX directement. REFCLK utilise une résistance à la pression de la face 0 ↓ et un condensateur de shunt côté périphérique réservé; RHTN se connecte directement à un condensateur 1 nF réservé. La référence démarre UFS 0.85 V, puis 1.8 V, puis VCCIO7. Appliquer le dispositif VCCQ2/VCCQ selon les besoins, avec VCC non précédent VCCIO7. Les exigences relatives à la fiche technique de l'appareil et au calendrier JEDEC s'appliquent également. Pour les UFS inutilisés, suivez le guide pour les fournitures PHY dédiées et les nœuds logiciels; un appareil non alimenté n'est pas un test de liaison significatif.

## 4. FSPI: ne pas omettre les pull-ups sélection de puces {#4-fspi-do-not-omit-chip-select-pull-ups}

[![Référence 4 bits FSPI0](/assets/rk3572-hardware-20261119/guide-en-2-24.webp)](/assets/rk3572-hardware-20261119/guide-en-2-24.webp)

*Référence quatre bits FSPI0*

[![Référence 4 bits FSPI1](/assets/rk3572-hardware-20261119/guide-en-2-25.webp)](/assets/rk3572-hardware-20261119/guide-en-2-25.webp)

*Référence quatre bits FSPI1*

FSPI1 M0 et M1 sont des itinéraires de broches alternées pour un contrôleur, et non deux contrôleurs. FSPI0 sélection de puce a une traction interne; FSPI1 puce sélection par défaut à haute impédance et a besoin d'une traction externe 2,2 k. , près de Flash, y compris l'examen du multiplexage CS1/RST. Lorsque vous utilisez une interface à quatre bits en mode monobit, il faut 10 k. Placez la résistance CLK 0 ↓ au SoC; pour les huit bits DQS, placez son 0 Φ près de Flash.

## 5. PCB et validation {#5-pcb-and-validation}

| Article | eMMC | UFS |
|---|---|---|
| Impédance | 50 Ω ±10% | 100 γ différentiel ±10% |
| Pivot | CLK/données <20 ps/120 mil | Dans la paire <1 ps / 6 mil; entre les paires <16 ps / 100 mil |
| Longueur | <3,5 en | <4 en |
| Voies de signalisation | ≤2 | ≤2 |
| Distance de retour par la route | ≤ 30 mil | ≤ 25 mil |

Conserver les paires UFS à l'écart d'au moins 4W et 5W à partir d'autres signaux; REFCLK de garde au sol avec espacement ne dépassant pas 400 mil. L'espacement ordinaire eMMC est au moins 2W, de préférence 3W 24 heures sur 24. Enregistrer l'identité du périphérique, le mode négocié, les erreurs de lecture/écriture, les résultats de récupération de charge soutenue et de perte de puissance. Le débit nécessite une capacité, un firmware et des conditions de test; le taux d'interface n'est pas la vitesse de transfert de fichiers.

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
