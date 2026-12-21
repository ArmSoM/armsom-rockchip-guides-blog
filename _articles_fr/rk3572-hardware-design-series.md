---
title: 'Conception matérielle RK3572 : du choix de la référence à la validation de la première carte'
description: Choisissez les références RK3572 et organisez les contrôles du système minimal, de l’alimentation, de la DDR, du stockage et des interfaces pour évaluer un projet ArmSoM Zero5.
excerpt: Choisissez les références RK3572 et organisez les contrôles du système minimal, de l’alimentation, de la DDR, du stockage et des interfaces pour évaluer un projet ArmSoM Zero5.
translation_key: rk3572-hardware-design-series
slug: rk3572-hardware-design-series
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
image: /assets/rk3572-hardware-20261119/guide-en-1-2.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

Le paquet RK3572 contient des fiches techniques, un guide matériel, des manuels EVB, des modèles de DDR, des schémas de référence et des rapports de test. La retravailleuse est souvent le fruit de la combinaison de révisions et de dessins de référence destinés à des fins différentes. Cette série suit les décisions d'ingénierie et maintient chaque sujet d'interface lié à son contexte matériel.

[![Demande de référence EVB RK3572](/assets/rk3572-hardware-20261119/guide-en-1-2.webp)](/assets/rk3572-hardware-20261119/guide-en-1-2.webp)

* Demande de référence pour la norme EVB RK3572

[![Fonction RK3572 et diagramme d'interface](/assets/rk3572-hardware-20261119/guide-en-1-1.webp)](/assets/rk3572-hardware-20261119/guide-en-1-1.webp)

*Fonction RK3572 et diagramme d'interface*


## Choisissez d'abord le bon modèle de référence {#choose-the-correct-reference-design-first}

| Documenter | Objectif | Traitement dans ce lot |
|---|---|---|
| RK3572 Fiche technique V1.1 | Caractéristiques SoC, broches et limites électriques | Mettre à jour l'article existant |
| Guide de conception du matériel V1.1 CN/EN | Guide schématique et PCB | Chiffres chinois pour le chinois, chiffres anglais pour l'EN/RU/DE |
| RK3572_AIOT_REF_SCH_V13 | Base de référence pour une carte AIoT non-batterie | Vérifiez la référence principale et la correction de l'empreinte TMI3255S |
| RK809C-8 + RK805B-8 V14 | Référence pour les modèles alimentés par batterie | Vérifier la détection Adaptateur/Type-C et HUSB311 |
| EVB1 / EVB2 / EVB3 | Fonctionnement de l'interface et référence fonctionnelle | Pas le schéma de production actuel par défaut |
| NVR / E-ink DEMO | Démonstrations spécifiques à une application | Conserver les limites de mise à jour et de disponibilité dans les notes de sélection |

Les notes de sélection indiquent que EVB1 n'est plus mis à jour et ne devrait pas être utilisé directement comme base de production PCB/schematic. Les références NVR ont des limites de mise à jour et de conception en attente, et le E-ink DEMO n'est pas une solution complète de faible puissance. Sélectionnez d'abord l'architecture de puissance, puis le modèle DDR et le firmware correspondant, et finalement attribuer les interfaces multiplexées.

## Six points de contrôle, des exigences au premier conseil {#six-checkpoints-from-requirements-to-first-board}

1. Construisez un contrôleur d'enregistrement de la matrice de fonction, PHY, mux, domaine d'alimentation et connecteur pour chaque écran, appareil photo, USB, PCIe, SATA et GPIO.
2. Geler le système minimum avec accès de test pour la programmation de l'horloge principale, réinitialiser, démarrer ADC, UART0 et USB DRD0.
3. Gérer DRAM partie, capacité, grades, modèle PCB, ADC Config et DDRBIN en tant que configuration unique.
4. Examiner les tensions d'alimentation, le séquençage, les rails de rétention et les sources de sillage ensemble.
5. Avant fabrication, revoir impédance, correspondance de retard, plans de référence, retour vias, connecteurs et ESD.
6. Sur la première carte, établir l'accès à la puissance et au téléchargement, puis la mémoire, le stockage et les interfaces individuelles; tester les charges simultanées et le CV en dernier.

## Ce que le procès-verbal d'essai établit {#what-the-test-report-establishes}

Le rapport de test matériel aide à définir les cas de test et les conditions de l'instrument. Ses résultats appartiennent à l'EVB, au firmware et à l'environnement effectivement testés. Pour modifier la pile, DRAM, PMIC, connecteurs, câbles ou boîtier, les essais visés doivent être répétés. Le workflow ici est une orientation technique, pas une revendication que ArmSoM Zero5 a passé les tests de fournisseur.

## Portée de ce lot {#scope-of-this-batch}

Ce lot ajoute neuf sujets couvrant l'orientation, le système minimum, la puissance, DDR, DDRBIN, le stockage, USB, PCIe/SATA, les écrans et les caméras, et met à jour la fiche technique et les articles RK730 existants. Il ne prétend pas la traduction chapitre par chapitre de l'ensemble du guide audio, GMAC, I/O à basse vitesse, EMC, production et matériel de soudure; ceux-ci restent des sujets de suivi distincts.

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
