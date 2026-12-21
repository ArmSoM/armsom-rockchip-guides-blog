---
title: 'Sige7 et LM7: six chemins d''application RK3588 du prototype au produit'
description: 'Sige7 et LM7: six chemins d''application RK3588 du prototype au produit. Spécifications, conseils d''intégration et idées d''application illustrées.'
excerpt: 'Sige7 et LM7: six chemins d''application RK3588 du prototype au produit. Spécifications, conseils d''intégration et idées d''application illustrées.'
translation_key: sige7-lm7-rk3588-applications
slug: sige7-lm7-rk3588-applications
lang: fr
date: '2026-11-02'
author: ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- AIM7
- Sige7
- LM7
- Rockchip
- ArmSoM
image: /assets/rk3588/sige7.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Sige7 et LM7 partagent RK3588 mais prennent en charge différentes routes de développement. Sige7 est un SBC avec des ports prêts à fonctionner pour les applications. LM7 est un module LGA pour une base de données personnalisée. Ils ne sont pas simplement différents niveaux de performance.

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

## Choisissez d'abord le facteur de forme {#choose-the-form-factor-first}

| Besoin | Point de départ | Travaux principaux |
|---|---|---|
| Connectez le réseau, l'affichage et le SSD rapidement | Sige7 | Image, périphériques et validation d'application |
| Boîtier et connecteurs personnalisés | LM7 avec un kit de développement correspondant | Conception du bas de page, du montage et du système |
| Module amovible | AIM7 avec support correspondant | Validation du connecteur, du pinout et du support |

La documentation Sige7 énumère deux machines 2,5 GbE et un emplacement PCIe 3.0 x4 M.2, utiles pour évaluer les tâches réseau/stockage-lourd. LM7 est documenté comme un module LGA de 506 broches avec une empreinte 45×50mm pour des travaux de base personnalisés. Les spécifications d'interface ne sont pas des garanties de débit de bout en bout.

## 1. Centrale de données sur le stockage et l'équipement local {#1-local-storage-and-equipment-data-hub}

Connectez les périphériques SSD et réseau à Sige7 pour les services de fichiers, l'archivage ou la mise en cache. Testez le protocole de fichier réel, la taille des fichiers, la concordance client et les écrits soutenus : Ethernet taux de liaison n'est pas la vitesse de copie de fichier. Plusieurs lecteurs ont également besoin de contrôleur, de puissance et de refroidissement examen; un emplacement M.2 n'est pas une conception complète NAS.

## 2. Analyse des événements multicaméra {#2-multi-camera-event-analysis}

Capturer ou recevoir des vidéos, des images d'échantillons au taux requis par l'entreprise, un préprocessus et un indice, puis conserver les événements pour examen. Les caméras, le décodage, la mémoire, le NPU et le stockage déterminent conjointement la capacité du flux. Valider un flux avant d'ajouter de la concurrence, enregistrer les images et la température abandonnées plutôt que de promettre un nombre de caméras non testé.

## 3. Terminaux d'exposition et signalisation {#3-exhibition-terminals-and-signage}

Combinez la vidéo, l'interface utilisateur Web et la gestion de contenu locale. Valider l'écran, l'entrée tactile, les formats et le démarrage automatique avant d'ajouter des mises à jour et la récupération de perte de puissance. Le support d'entrée HDMI de puce ne signifie pas que la carte sélectionnée expose un connecteur de capture; vérifiez les entrées et les sorties séparément.

## 4. Aide à la vision industrielle {#4-industrial-vision-assistance}

Avec éclairage contrôlé et position de la caméra, évaluer la classification, le comptage ou les vérifications d'apparence. Afficher les résultats à un opérateur ou les envoyer à un système d'affaires. L'acceptation comprend de fausses alarmes, des erreurs, une latence totale et des échantillons difficiles. Il s'agit d'une orientation de développement, et non d'une demande de certification de sécurité ou d'inspection.

## 5. Robot informatique de haut niveau {#5-robot-high-level-computing}

Utilisez RK3588 pour la perception, les cartes et la planification des tâches, en plus d'un contrôleur de mouvement dédié. Les boucles de moteur et la protection de sécurité appartiennent à des systèmes de contrôle appropriés; la planification ordinaire de Linux n'est pas une garantie en temps réel. Vérifiez l'alimentation de la batterie, le jitter, la conception thermique et la synchronisation des caméras.

## 6. Terminaux commerciaux personnalisés {#6-custom-commercial-terminals}

![Module LGA ArmSoM LM7](/assets/rk3588/lm7.webp)

Une fois l'application fonctionnelle, LM7 peut prendre en charge un support conçu autour de l'enceinte, des ports spécialisés et des points d'essai de production. Planifier le séquençage de la puissance, l'acheminement, la fabrication, la soudure/retravail et la programmation. La documentation LM7 spécifie l'alimentation du module 4V±5%: ne pas transférer directement la configuration de puissance de la carte de Sige7 vers LM7.

## De prototype à production {#from-prototype-to-production}

Geler la révision matérielle, image, noyau, modèle et l'exécution. Définir l'entrée de récupération, les numéros de série, les journaux et les mises à jour. Qualifier l'enceinte finale dans les conditions ambiantes prévues et la charge réelle. Aucun coût, puissance ou avantage sur la durée de vie non mesuré n'est réclamé, et la plage de température de chaque produit a besoin de sa propre référence matérielle.

## Série et liens de produits {#series-and-product-links}

- [RK3588 expliqué: huit cœurs CPU, NPU 6 TOPS et expansion à grande vitesse](/fr/articles/rk3588-chip-guide/)
- [AIM7 en tant qu'alternative Jetson Nano/Orin: examen matériel et migration RKNN](/fr/articles/aim7-jetson-nano-orin-alternative/)
- [RK3588 Fiche technique V1.4: téléchargement, diagramme de blocs, paquet et guide électrique](/fr/articles/rk3588-datasheet-v14/)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7) · [Sige7](https://docs.armsom.org/armsom-sige7) · [LM7](https://docs.armsom.org/armsom-lm7)

## Références {#references}

- [Rockchip RK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://docs.armsom.org/armsom-lm7)
- [modules Jetson NVIDIA](https://developer.nvidia.com/embedded/jetson-modules)
- [Coffret d'outils RKNN2](https://github.com/airockchip/rknn-toolkit2)
