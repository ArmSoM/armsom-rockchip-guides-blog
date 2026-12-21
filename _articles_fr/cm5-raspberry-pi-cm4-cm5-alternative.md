---
title: 'ArmSoM CM5 comme alternative aux Raspberry Pi CM4/CM5 : choix et migration'
description: Évaluez une migration vers ArmSoM CM5 à partir des spécifications, de la documentation produit et des conditions d’intégration, avec des illustrations et des ressources utiles.
excerpt: Évaluez une migration vers ArmSoM CM5 à partir des spécifications, de la documentation produit et des conditions d’intégration, avec des illustrations et des ressources utiles.
translation_key: cm5-raspberry-pi-cm4-cm5-alternative
slug: cm5-raspberry-pi-cm4-cm5-alternative
lang: fr
date: '2026-11-02'
author: ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- CM5
- Sige5
- Rockchip
- ArmSoM
image: /assets/rk3576/cm5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Pour les projets qui envisagent Raspberry Pi CM4 ou CM5, ArmSoM CM5 offre une autre route basée sur RK3576 : huit cœurs CPU et un NPU dans un module compact, connecté aux périphériques d'application à travers un support. Il vaut la peine d'évaluer l'inférence locale ou une architecture révisée du système, la migration étant évaluée pour le produit réel.

![Module de calcul ArmSoM CM5](/assets/rk3576/cm5.webp)

## Deux significations de l'alternative {#two-meanings-of-alternative}

Une alternative **plateforme** modifie le processeur, le logiciel et le plan périphérique. Un remplacement compatible avec la carte porteuse** nécessite également une compatibilité électrique, des broches, des interfaces et des logiciels. ArmSoM documente un chemin porte-avions Raspberry Pi CM4 et des différences dans les comptes HDMI/DSI. Cela ne garantit pas la compatibilité de tous les cartes porteuses tiers CM4, ni avec le Raspberry Pi CM5 IO Board.

| Projet en cours | Approche recommandée |
|---|---|
| Conseil d'OI de Raspberry Pi CM4 | Valider les périphériques réels avec l'image et la documentation ArmSoM correspondantes |
| Porte-avions tiers CM4 | Examiner le schéma, le pinout, la puissance et les interfaces individuellement |
| Raspberry Pi CM5 avec son carte porteuse | Traiter comme une migration de plate-forme, pas comme un swap basé sur le nom |
| Nouveau périphérique de bord-AI | Prototype avec CM5 et un support correspondant avant le matériel personnalisé |

## Pourquoi envisager ArmSoM CM5? {#why-consider-armsom-cm5}

RK3576 fournit un chemin NPU dédié pour les modèles de classification et de détection de vision convertis tandis que le CPU gère les protocoles et la logique d'application. La conversion et la précision RKNN sont nécessaires; la figure 6 TOPS INT8 utilise la sparsité et n'est pas un débit universel de modèle.

Un module permet également au carte porteuse de suivre les exigences du produit en matière de puissance, de connecteur et de mécanique. Les investissements actuels dans les secteurs de la mécanique et des cartes porteuses peuvent être partiellement réutilisables, mais il faut les établir plutôt que de supposer qu'il n'y a pas de changement matériel ou logiciel.

## Comparer les charges de travail, pas seulement les comptes de base {#compare-workloads-not-just-core-counts}

Raspberry Pi spécifie quatre carottes Cortex-A76 pour sa CM5; ArmSoM CM5 utilise quatre carottes A72 plus quatre A53. Huit contre quatre carottes sur différentes microarchitectures ne déterminent pas le gagnant. Mesurez la latence de réponse, le débit, l'utilisation de la mémoire et l'énergie sur votre logiciel, y compris les coûts de conduite, de maintenance et de migration.

Une image Raspberry Pi OS n'est pas une image RK3576. Python ou logique d'affaires containerizzato peuvent se transférer relativement facilement, tandis que la numérotation GPIO, le logiciel de caméra, la vidéo accélérée, les arbres de périphériques et les chemins de démarrage nécessitent un travail séparé. Un ensemble d'instructions partagé par bras ne rend pas les pilotes interchangeables.

## Une migration en cinq étapes {#a-five-step-migration}

1. **Dépendances d'inventaire :** caméras, écrans, USB, PCIe, sans fil et GPIO.
2. **Review hardware:** révision de module, connecteurs, picotout et séquençage de puissance. ArmSoM note que le premier numéro de CM5 v1.2 Pin 21 a été corrigé dans v1.3; vérifiez la révision physique.
3. **Établir un logiciel :** utiliser une image pour le module et le support; enregistrer le noyau et les pilotes.
4. **Déplacer l'application :** établir le fonctionnement de base, puis adapter l'accélération et l'accès périphérique.
5. **Validez le système :** démarrages à froid, perte de puissance, pannes de réseau, comportement thermique et charge soutenue.

## Quand commencer par Sige5 {#when-to-start-with-sige5}

Si la carte porteuse n'est pas indécis, Sige5 offre une façon directe de valider les fonctions. Lorsque les dimensions, les positions des connecteurs et les exigences de production sont connues, évaluez CM5 pour une intégration personnalisée. Il s'agit d'un chemin de sélection technique, et non d'une demande de prestations ou d'avantages en matière de coûts non testés.

## Série et liens de produits {#series-and-product-links}

- [RK3576 expliqué: de huit cœurs CPU aux produits AI ArmSoM bord](/fr/articles/rk3576-chip-guide/)
- [Que peut faire Sige5? Six applications de calcul de bord RK3576](/fr/articles/sige5-rk3576-applications/)
- [RK3576 Fiche technique V1.0: téléchargement, paquet, guide électrique et thermique](/fr/articles/rk3576-datasheet-v10/)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)

## Références {#references}

- [Rockchip RK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)
- [RK3576 Mémoire V1.2 (2025-08-28)](https://www.rock-chips.com/uploads/pdf/2024.3.18/191/RK3576%20Brief%20Datasheet%20V1.2-20250828.pdf)
- [ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)
- [Raspberry Pi CM5](https://www.raspberrypi.com/products/compute-module-5/)
