---
title: Que peut faire Sige5 ? Six applications de calcul de bord RK3576
description: Que peut faire Sige5 ? Six applications de calcul de bord RK3576. Spécifications, documentation des produits et conditions d'intégration, avec illustrations et lectures ultérieures.
excerpt: Que peut faire Sige5 ? Six applications de calcul de bord RK3576. Spécifications, documentation des produits et conditions d'intégration, avec illustrations et lectures ultérieures.
translation_key: sige5-rk3576-applications
slug: sige5-rk3576-applications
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
image: /assets/rk3576/sige5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Sige5 paquets RK3576 comme un SBC qui peut se connecter directement aux périphériques. Ces six concepts de développement décrivent le flux de données prévu, l'intégration requise et les mesures nécessaires avant de transformer un prototype en produit.

![ArmSoM Sige5 ordinateur mono-board](/assets/rk3576/sige5.webp)

## 1. Inspection de la vision et assistance au poste de travail {#1-vision-inspection-and-workstation-assistance}

Connectez une caméra et un éclairage appropriés, capturez des pièces, lancez un modèle de classification ou de défaut converti, puis affichez les résultats et conservez des échantillons anormaux. Stabiliser l'optique, la position et l'éclairage avant de régler le modèle. Mesurer les défauts manqués, les faux positifs, la latence de capture à résultat et la stabilité à long terme. Cette proposition n'implique pas la certification des inspections industrielles.

## 2. Une passerelle pour les équipements à deux ports {#2-a-dual-port-equipment-gateway}

Les ports Ethernet Gigabit double documentés peuvent connecter un réseau d'équipement et un réseau en amont. Le logiciel gère la collecte, la traduction de protocole et le tamponnage local; la séparation du réseau nécessite toujours une configuration correcte. Reconnection de test, livraison en retard, endurance de stockage et contrôle d'accès. Deux ports Gigabit ne garantissent pas le routage, le chiffrement ou le débit VPN.

## 3. Signalisation numérique et terminaux interactifs {#3-digital-signage-and-interactive-terminals}

Combinez la lecture, l'interaction tactile et le contenu mis en cache pour les expositions, les terminaux de visiteurs ou les affichages d'information. Valider d'abord EDID, les modes d'affichage, les pilotes tactiles et les fichiers multimédias, puis ajouter des mises à jour de contenu et le démarrage automatique de l'application. Le décodage du matériel dépend à la fois du système d'exploitation et du lecteur; les chiffres de pic de puce ne sont pas à eux seuls un test d'acceptation des médias.

## 4. Analyse des événements vidéo locaux {#4-local-video-event-analysis}

Recevez les flux de caméras, enferez sur les images sélectionnées et conservez les clips qui nécessitent un examen. CPU, décodage, prétraitement, NPU et stockage affectent tous la capacité de flux. Commencez par un flux représentatif et augmentez la charge tout en suivant les cadres laissés tomber, latence globale et la température. Aucun nombre de caméras fixes ou fiabilité du système de sécurité validé n'est revendiqué ici.

## 5. Robot informatique de haut niveau {#5-robot-high-level-computing}

Utilisez Sige5 pour la perception, la planification des tâches, l'affichage de la carte ou la communication avec un contrôleur de mouvement. Les contrôleurs dédiés appropriés doivent gérer les boucles de moteur et la protection de sécurité, tandis que Linux gère des tâches de niveau supérieur. Valider la puissance de la batterie, les charges transitoires, la synchronisation des caméras et le jeu de communication sur le vrai robot.

## 6. Apprentissage Linux et validation des applications {#6-linux-learning-and-application-validation}

Une seule carte peut démontrer les services, conteneurs, vision et le processus de conversion RKNN au déploiement. Gardez une image OS récupérable, enregistrez les versions et créez des contrôles de démarrage et de santé. Après les travaux de l'expérience, ajouter la mise à jour de production et les procédures de retour.

## Liste de contrôle du prototype à la production {#prototype-to-product-checklist}

| Direction | Mesurer d'abord | Raison de passer à CM5 |
|---|---|---|
| Vision | Précision, latence de bout en bout, support de caméra | Caméra personnalisée et disposition de l'enceinte |
| Passerelle | Reconnection, tamponnage, débit soutenu | Ports et puissance personnalisés |
| Signataire | Playback, touch, récupération | Boîtier compact et connecteurs dédiés |
| Robotique | Attaque, puissance, température | Intégration mécanique et électrique |

La documentation Sige5 identifie uniquement le port Type-C marqué PD Seulement comme entrée de puissance. Choisissez la puissance, les périphériques et le refroidissement pour la révision matérielle exacte. Il s'agit de propositions d'évaluation; les systèmes complets n'ont pas tous été validés en matériel pour cet article.

## Série et liens de produits {#series-and-product-links}

- [RK3576 expliqué: de huit cœurs CPU aux produits AI ArmSoM bord](/fr/articles/rk3576-chip-guide/)
- [ArmSoM CM5 comme alternative Raspberry Pi CM4/CM5: sélection et migration](/fr/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [RK3576 Fiche technique V1.0: téléchargement, paquet, guide électrique et thermique](/fr/articles/rk3576-datasheet-v10/)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)

## Références {#references}

- [Rockchip RK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)
- [RK3576 Mémoire V1.2 (2025-08-28)](https://www.rock-chips.com/uploads/pdf/2024.3.18/191/RK3576%20Brief%20Datasheet%20V1.2-20250828.pdf)
- [ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)
- [Raspberry Pi CM5](https://www.raspberrypi.com/products/compute-module-5/)
