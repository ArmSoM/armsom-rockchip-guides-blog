---
title: "YMUS9B2TE3A2C1 et YMUS9B4TF2D1C1 sur RK3576 : quelles alimentations pour ces deux UFS ?"
description: "Ces composants YMTC offrent tous deux 256 Go. La liste Rockchip indique deux versions d’UFS et deux combinaisons de tensions différentes."
excerpt: "Ces composants YMTC offrent tous deux 256 Go. La liste Rockchip indique deux versions d’UFS et deux combinaisons de tensions différentes."
translation_key: "rk3576-ymtc-ufs-power-rails"
slug: "rk3576-ymtc-ufs-power-rails"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "storage"
products: []
tags: ["RK3576", "UFS", "YMTC", "AVL"]
image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image_alt: "VCC, VCCQ et VCCQ2 des deux composants UFS YMTC"
---

La désignation « UFS YMTC 256 Go » ne suffit pas pour valider un remplacement. La liste UFS Approved Vendor List V1.04 de Rockchip contient **YMUS9B2TE3A2C1** et **YMUS9B4TF2D1C1** dans le tableau du RK3576. Comparez les colonnes d’alimentation avant de modifier la nomenclature.

| Champ de la liste | YMUS9B2TE3A2C1 | YMUS9B4TF2D1C1 |
| --- | --- | --- |
| Capacité et organisation | 256 Go, 512 Gbit TLC × 4 | 256 Go, 512 Gbit TLC × 4 |
| Version UFS | 2.2 | 3.1 |
| VCC | 3,3 V | 2,5 V |
| VCCQ / VCCQ2 | — / 1,8 V | 1,2 V / — |
| Température indiquée / statut RK3576 | −25 à 85 °C / T/A | −25 à 85 °C / T/A |

Le tiret conserve une case de tension vide dans la source. Consultez la fiche complète du composant pour le rôle des billes et le raccordement des alimentations. T/A correspond à l’évaluation de Rockchip sur sa plateforme. Le routage et les tensions de votre propre carte restent à vérifier. [Tableau UFS et légende des statuts](/fr/articles/030-rockchip-ufs-avl/)

![VCC, VCCQ et VCCQ2 des deux composants UFS YMTC](/assets/guides-20261208/ymtc-ufs-rails.webp)

## Passer de la nomenclature au schéma

Procurez-vous la référence de commande complète, le plan de boîtier et la révision de la fiche de chaque composant. Suivez chaque alimentation UFS jusqu’au régulateur. Vérifiez la plage de tension, le séquencement et les billes raccordées. Comparez le pas du boîtier, l’affectation des signaux et le routage des paires différentielles. Si le remplacement nécessite un nouveau circuit imprimé ou une autre alimentation, identifiez cette révision en fabrication et en maintenance.

## Qualifier un échantillon avec le logiciel prévu

Relevez le micrologiciel de démarrage, le noyau, la capacité détectée et les paramètres de liaison disponibles. Comparez démarrage à froid et redémarrage à chaud. Testez lecture, écriture et reprise avec des données jetables et conservez le premier journal d’erreur. Pour l’ArmSoM CM5 standard, vérifiez la configuration eMMC documentée avant d’envisager une mise à niveau du module à partir de la liste UFS du SoC. [Documentation de l’ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
