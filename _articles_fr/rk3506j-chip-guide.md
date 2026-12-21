---
title: 'RK3506J expliqué: HMI industriel et équipements connectés'
description: RK3506J apporte des logiciels d'affichage, de communication et de contrôle d'équipement dans des terminaux intégrés compacts.
excerpt: RK3506J apporte des logiciels d'affichage, de communication et de contrôle d'équipement dans des terminaux intégrés compacts.
translation_key: rk3506j-chip-guide
slug: rk3506j-chip-guide
lang: fr
date: '2026-11-02'
author: ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506J
- RK3506B
- CM1
- Forge1
- Rockchip
- ArmSoM
image: /assets/rk3506/rk3506j.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Illustration originale — RK3506J](/assets/rk3506/rk3506j.webp)

RK3506J apporte des logiciels d'affichage, de communication et de contrôle d'équipement dans des terminaux intégrés compacts. ArmSoM CM1 offre une route de module pour les produits personnalisés, tandis que Forge1 fournit une carte de développement complète pour évaluer les écrans, protocoles et applications. Commencez par les flux de données et les exigences d'interface plutôt que la fréquence CPU seule.

## Comment les blocs divisent le travail {#how-the-blocks-divide-the-work}

| Bloc | Capacité documentée publiquement | Rôle de l'ingénierie |
|---|---|---|
| CPU | Trois carottes Cortex-A7; ArmSoM montre également Cortex-M0 | Applications Linux et gestion du système ; l'allocation de M0 dépend du support BSP |
| Graphiques | Moteur 2D et processeur d'affichage | Composition, échelle et rotation |
| Mémoire | RK3506B/J: 16 bits DDR2/DDR3/DDR3L | La capacité installée dépend de la carte |
| Réseautage | Deux interfaces RMII | Des PHY et des connexions externes sont nécessaires |
| Connectivité | USB2.0 OTG, UART, SPI, I2C, CAN, PWM | Affichages, capteurs et équipements |
| Expansion | DSMC, FLEXBUS et matrice IO | Vérifiez le multiplexage, le timing et les pilotes |

Trois cœurs Cortex-A7 plus Cortex-M0 ne sont pas quatre cœurs Linux équivalents. Le moteur graphique est une accélération 2D, pas un GPU 3D général. La page de produit officielle ne donne pas de débit NPU, donc cette plate-forme ne devrait pas être promue comme un grand modèle de langue.

## Cinq directions de produit {#five-product-directions}

### Touche industrielle HMI {#industrial-touch-hmi}

Combiner l'état, les réglages, les tendances et les alarmes sur un seul panneau. Valider la réponse tactile avec une interface utilisateur légère comme LVGL, puis connecter le protocole d'équipement réel. Résolution, taux de rafraîchissement, polices et images affectent la mémoire et la latence. Tester les animations sous la charge de travail réelle plutôt que de se fier à une démonstration statique.

### Passerelle du protocole d'équipement {#equipment-protocol-gateway}

Recueillir des données en série ou CAN et transmettre des enregistrements structurés par Ethernet. Acquisition, validation, buffering et reporting séparés; gérer les reconnects et les duplicatas. Dual Fast Ethernet est utile pour l'évaluation, mais n'établit pas de transit à plein taux, la certification de protocole ou les performances en temps réel difficile.

### Contrôles des appareils et des bâtiments {#appliance-and-building-controls}

Gérer la température, l'éclairage, les ventilateurs et l'interaction locale. Gardez les contrôles essentiels disponibles hors ligne et comptez pour l'endurance NAND et la récupération de la perte de puissance. Les relais, les entrées analogiques et les tensions de champ nécessitent des circuits externes plutôt que des câbles GPIO directs.

### Terminal de données de production {#production-data-terminal}

Consigner les nombres de sorties, les états d'exploitation et les alarmes pour l'affichage local et le téléchargement périodique. Définir le taux d'échantillonnage, les horodatages, le budget de conservation et de stockage hors ligne avant de choisir une base de données. Il s'agit d'une proposition de demande, et non d'un déploiement client ArmSoM terminé.

### Interaction vocale et audio {#voice-and-audio-interaction}

Rockchip liste les sons ADC, DSM, SAI et PDM. Les réseaux de micros, le traitement des échos, les algorithmes vocaux et les composants audio ont encore besoin d'être intégrés. Les interfaces disponibles n'établissent pas la reconnaissance de la parole en ligne.

## De l'évaluation Forge1 à l'intégration CM1 {#from-forge1-evaluation-to-cm1-integration}

Utilisez Forge1 pour valider les interfaces, l'interface utilisateur et les communications. Considérez CM1 et une carte porteuse personnalisé lorsque les dimensions, les connecteurs ou la puissance doivent changer. Partage RK3506J ne rend pas les images interchangeables : les arbres des appareils, la disposition du stockage, les affichages et les paramètres de puissance doivent encore être revus.

## Limites de l'horloge et des variantes {#clock-and-variant-boundaries}

Les fréquences des panneaux publiés diffèrent. Cette série ne promet aucune horloge maximale fixe pour CM1 ou Forge1 ; utilisez la table de fréquence de l'image livrée, le mode d'exploitation et les conditions de température. Le PDF qui accompagne le fichier est **RK3506B V1.0**, et non la spécification électrique pour RK3506J.

## Articles connexes et ressources officielles {#related-articles-and-official-resources}

- [ArmSoM CM1: un module RK3506J pour votre terminal industriel](/fr/articles/cm1-rk3506j-industrial-module/)
- [ArmSoM Forge1: développer des passerelles industrielles, HMI et acquisition de données](/fr/articles/forge1-industrial-hmi-gateway/)
- [RK3506B Fiche technique V1.0: téléchargement, architecture, broches et conception électrique](/fr/articles/rk3506b-datasheet-v10/)
- [Rockchip RK3506](https://www.rock-chips.com/a/cn/product/RK35xilie/2025/1208/2125.html)
- [ArmSoM CM1](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://docs.armsom.org/armsom-forge1)
- [ArmSoM](https://www.armsom.org/)
