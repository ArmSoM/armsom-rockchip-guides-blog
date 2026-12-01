---
title: 'ArmSoM CM1: un module RK3506J pour votre terminal industriel'
description: Un module de calcul consolide le processeur et le stockage de base afin qu'une équipe de produits puisse se concentrer sur les interfaces, l'enceinte et les applications.
excerpt: Un module de calcul consolide le processeur et le stockage de base afin qu'une équipe de produits puisse se concentrer sur les interfaces, l'enceinte et les applications.
translation_key: cm1-rk3506j-industrial-module
slug: cm1-rk3506j-industrial-module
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
image: /assets/rk3506/cm1.jpg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Illustration originale — ArmSoM CM1](/assets/rk3506/cm1.jpg)

Un module de calcul consolide le processeur et le stockage de base afin qu'une équipe de produits puisse se concentrer sur les interfaces, l'enceinte et les applications. ArmSoM CM1 est basé sur RK3506J et cible les terminaux industriels, les commandes d'affichage et les équipements connectés. Évaluer avec CM1-IO avant de concevoir un support dédié.

## Séparer le module du kit {#separate-the-module-from-the-kit}

| Article | Module CM1 | Kit avec CM1-IO |
|---|---|---|
| Processeur | RK3506J | Utilisations CM1 |
| Mémoire/stockage | Configurations 256/512MB DDR3L et 256/512MB NAND | Déterminé par le module monté |
| Dimensions | 70×42mm | carte porteuse: 100×70mm |
| Affichage | MIPI-DSI | Valider le panneau et le pilote sélectionnés |
| Réseau | Signalisations d'extension | Double Ethernet 10/100, Wi-Fi 5/BT 4.2 |
| USB | Puissance/programmation de type C | Deux ports USB2.0 |

Les connecteurs Ethernet, sans fil et deux ports USB Host appartiennent au kit de support, et non au module nu. La documentation énumère l'opération −40 à 85°C; le produit complet doit encore être validé avec son alimentation, son panneau, son stockage et son boîtier.

## Un panneau d'équipement dédié {#a-dedicated-equipment-panel}

Les machines d'emballage, les instruments environnementaux et les terminaux de mesure ont souvent besoin de connecteurs et de boîtiers personnalisés. Laissez CM1 exécuter l'interface utilisateur, les paramètres et les communications, avec le conditionnement de la signalisation sur le terrain et la protection sur la carte porteuse. Sélectionnez la taille du panneau, la puissance du rétroéclairage et l'interface tactile ensemble pendant la conception schématique.

## Un module de connectivité d'équipement {#an-equipment-connectivity-module}

Connectez un contrôleur existant par série ou CAN; utilisez Linux pour le traitement, le tamponnage et le téléchargement. Définir la propriété de l'état de l'équipement, le comportement de l'heure et la rétention hors ligne. Croissance du nombre de journaux et évite de faire dépendre les services de réseau des comportements d'arrêt d'urgence.

## Un noyau de calcul partagé pour tous les produits {#a-shared-compute-core-across-products}

Un module peut sous-tendre des panneaux muraux, des instruments de bureau et des passerelles DIN-rail. Les logiciels d'application peuvent être réutilisés, mais l'attribution des connecteurs, les arbres de dispositifs, les tests de refroidissement et de fabrication restent spécifiques au produit. La réutilisation provient de logiciels et de vérifications cohérents, et non de la conception électrique.

## De kit à prototype {#from-kit-to-prototype}

1. Correction de la configuration CM1, révision matérielle et image Buildroot.
2. Valider les protocoles d'affichage, de contact, de stockage, de réseautage et de terrain.
3. Enregistrez le multiplexage, la tension, les tractions, l'état de démarrage et la protection de chaque signal.
4. Vérifiez la récupération de perte de puissance, le retour à jour raté, les chiens de garde et les limites de log.
5. Température d'essai, stabilité et interfaces avec puissance finale, boîtier et câbles.

Ne pas déduire la compatibilité des comptes 40-PIN/44-PIN. La compatibilité partielle Raspberry Pi 40-pin sur une carte porteuse ne signifie pas que le module peut remplacer directement un autre module de calcul.

## Quand CM1 s'adapte {#when-cm1-fits}

Choisissez CM1 lorsque la conception mécanique et l'interface personnalisées doivent se construire sur la documentation ArmSoM, le matériel de référence et les ressources logicielles. Pour un prototype de carte complète immédiat, évaluer également Forge1. Il s'agit de recommandations de développement, non pas de certification ou de validation de production.

## Articles connexes et ressources officielles {#related-articles-and-official-resources}

- [RK3506J expliqué: équipements HMI industriels et connectés](/fr/articles/rk3506j-chip-guide/)
- [ArmSoM Forge1: développer des passerelles industrielles, HMI et acquisition de données](/fr/articles/forge1-industrial-hmi-gateway/)
- [RK3506B Fiche technique V1.0: téléchargement, architecture, broches et conception électrique](/fr/articles/rk3506b-datasheet-v10/)
- [Rockchip RK3506](https://www.rock-chips.com/a/cn/product/RK35xilie/2025/1208/2125.html)
- [ArmSoM CM1](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://docs.armsom.org/armsom-forge1)
- [ArmSoM](https://www.armsom.org/)
