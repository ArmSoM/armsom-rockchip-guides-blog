---
title: 'Comprendre le RK3576 : du CPU à huit cœurs aux produits d’IA embarquée ArmSoM'
description: Découvrez les spécifications du RK3576, la documentation des produits ArmSoM et les conditions d’intégration, avec des illustrations et des ressources complémentaires.
excerpt: Découvrez les spécifications du RK3576, la documentation des produits ArmSoM et les conditions d’intégration, avec des illustrations et des ressources complémentaires.
translation_key: rk3576-chip-guide
slug: rk3576-chip-guide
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
image: /assets/rk3576/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Le RK3576 réunit le traitement d’image, l’inférence, l’affichage et la connectivité dans un équipement embarqué. Son intérêt ne se limite pas au nombre de cœurs CPU : associez chaque étape de votre application à l’accélérateur adapté, puis choisissez une carte ou un module ArmSoM doté des interfaces nécessaires.

![Schéma de bloc RK3576, feuille de données V1.0 page 22](/assets/rk3576/block-diagram.webp)

## Rôles CPU, GPU et NPU {#cpu-gpu-and-npu-roles}

| Bloc | V1.0 spécification | Rôle d'application |
|---|---|---|
| CPU | 4× Cortex-A72 + 4× Cortex-A53; 1MB / 512KB L2 | Système d'exploitation, protocoles, logique opérationnelle et pré-/post-traitement |
| GPU | Mali-G52 MC3 | Rendu de l’interface utilisateur et traitements graphiques pris en charge par le pilote |
| NPU | Deux cœurs pouvant fonctionner ensemble ou indépendamment ; 6 TOPS INT8, avec un astérisque dans la source | Réseaux neuronaux convertis avec opérateurs soutenus |
| Mémoire | Deux canaux de 16 bits ; LPDDR4/4X-4266, LPDDR5-4800 ; espace d’adressage maximal de 16GB | Modèles, tampons de cadre et données d'application |
| Imagerie/vidéo | 16MP Codecs ISP, RGA et vidéo | Capture, redimensionnement et compression |

Il s’agit des capacités de la puce : chaque carte ne donne pas nécessairement accès à toutes les interfaces. À la page 41 de la version V1.0, les fréquences maximales du CPU, du GPU et du NPU sont encore indiquées TBD, c’est-à-dire à déterminer. Vérifiez les fréquences de fonctionnement dans la configuration du produit et de l’image système utilisés. La version V1.0 et la fiche officielle plus récente Brief V1.2 précisent que l’astérisque des 6 TOPS correspond à la **sparsité**. Ce chiffre n’est pas une fréquence d’images du modèle et ne se compare pas directement à des TOPS calculés selon d’autres conditions.

## Un pipeline pratique de vision de bord {#a-practical-edge-vision-pipeline}

Pour l'inspection des postes de travail, une caméra capture l'objet, le ISP configuré traite l'image, RGA peut gérer les opérations de redimensionnement et de couleur, le NPU exécute un modèle converti, et le CPU applique les règles de décision, stocke les événements et rend compte des résultats. Un affichage fournit l'état et la revue des images.

Maintenir cette chaîne locale peut réduire la transmission de la vidéo brute. Les résultats dépendent des pilotes de caméras, de l'éclairage, des données de formation, de la couverture de l'opérateur et des transferts de mémoire. Mesurer la latence de bout en bout, les fausses détections et la température soutenue, pas seulement un appel à inférence NPU.

## Lire les limites vidéo par format {#read-video-limits-by-format}

La liste de V1.0 énumère le décodage jusqu'à 8K30 ou 4K120, tandis que les entrées détaillées définissent des limites spécifiques au codec. H.264 ne peut hériter du maximum d'un autre codec. Le nouveau Brief V1.2 officiel énumère principalement les modes 4K par codec; ce guide ne combine pas les révisions en une spécification maximale inconditionnelle.

Décodage, affichage et flux simultanés sont des questions distinctes. Tester les fichiers correspondant à la résolution prévue, le taux d'image, le débit binaire, la profondeur du bit et le codec, et vérifier que l'application utilise vraiment l'accélération matérielle. Une étiquette de version HDMI ne garantit pas chaque mode d'affichage.

## D'un prototype Sige5 à un produit CM5 {#from-a-sige5-prototype-to-a-cm5-product}

![Module de calcul ArmSoM CM5](/assets/rk3576/cm5.webp)

Sige5 est un SBC pour connecter les périphériques directement et valider les algorithmes, le réseautage et l'interaction. CM5 est un module de calcul pour un support conçu autour d'un boîtier, connecteurs et périphériques spécialisés. Le partage de RK3576 permet une certaine expérience d'application pour reporter, mais les arbres de dispositifs, le multiplexage des broches, la puissance et le refroidissement ont encore besoin d'être revus.

Pour un terminal intelligent, HMI ou passerelle, listez les périphériques essentiels avant de sélectionner le matériel. PCIe, SATA et les fonctions USB partageant un PHY combiné ne sont pas des ports indépendants qui peuvent nécessairement fonctionner ensemble.

## Ordre de validation suggéré {#suggested-validation-order}

1. Gel de la révision du tableau, image OS, noyau et NPU runtime.
2. Valider la caméra, le réseau, le stockage et l'affichage indépendamment.
3. Convertir le modèle et mesurer la précision et les performances de bout en bout à l'aide de données réelles.
4. Ajoutez la récupération, la rotation du journal, la gestion de la perte de puissance et la stratégie de mise à jour.
5. Effectuer des essais de charge et de température durables à l'intérieur de l'enceinte finale.

Il s'agit d'une interprétation technique et d'un cheminement de développement proposé, et non d'un rapport sur les repères d'application ArmSoM complétés.

## Série et liens de produits {#series-and-product-links}

- [ArmSoM CM5 comme alternative Raspberry Pi CM4/CM5: sélection et migration](/fr/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Que peut faire Sige5? Six applications de calcul de bord RK3576](/fr/articles/sige5-rk3576-applications/)
- [RK3576 Fiche technique V1.0: téléchargement, paquet, guide électrique et thermique](/fr/articles/rk3576-datasheet-v10/)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)

## Références {#references}

- [Rockchip RK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)
- [RK3576 Mémoire V1.2 (2025-08-28)](https://www.rock-chips.com/uploads/pdf/2024.3.18/191/RK3576%20Brief%20Datasheet%20V1.2-20250828.pdf)
- [ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)
- [Raspberry Pi CM5](https://www.raspberrypi.com/products/compute-module-5/)
