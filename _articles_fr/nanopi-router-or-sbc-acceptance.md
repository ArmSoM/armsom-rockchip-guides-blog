---
title: Passerelle NanoPi ou carte ArmSoM ? Choisir le matériel d’un enregistreur de terrain
description: L'usine a besoin d'un « petit ordinateur avec un réseau », qui peut servir à transmettre deux segments de réseau, ou à connecter des instruments de terrain, à mettre en cache des données et à les télécharger.
excerpt: L'usine a besoin d'un « petit ordinateur avec un réseau », qui peut servir à transmettre deux segments de réseau, ou à connecter des instruments de terrain, à mettre en cache des données et à les télécharger. Le premier se concentre sur le nombre de liens et le transfert, tandis que le second vérifie également les bus physiques, le câblage, l'arrêt et la récupération en toute sécurité. Commencez par rédiger les tâches de livraison en actions démontrables.
translation_key: nanopi-router-or-sbc-acceptance
slug: nanopi-router-or-sbc-acceptance
lang: fr
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- FriendlyELEC
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Le premier se concentre sur le nombre de liens et le transfert, tandis que le second vérifie également les bus physiques, le câblage, l'arrêt et la récupération en toute sécurité. Commencez par rédiger les tâches de livraison en actions démontrables.

## Utiliser des données réelles pour parcourir la sélection

Supposons que le compteur doit être interrogé via RS-485. Répertoriez les émetteurs-récepteurs, les terminaisons, les distances de câblage et les protocoles logiciels, puis voyez si la carte candidate fournit directement les interfaces requises ou nécessite un adaptateur externe. NanoPi, qui est bon pour le transfert de réseau, et Forge1, qui est destiné au contrôle sur site, peuvent être comparés à la même liste de tâches.

## Définir les conditions de réussite pour trois défauts

Lors de la déconnexion du compteur, réessayez et signalez l'adresse à un débit limité. Continuez la mise en cache locale lorsque le réseau est déconnecté. A la reprise, remettez la transmission dans l'ordre et évitez les duplications. Fixez des limites de temps et de perte de données réalistes et acceptables pour les trois scénarios et testez-les un par un au lieu de simplement faire une démonstration de données normale.

## Laissez l'acheteur voir le coût de l'ensemble de la machine

Répertorier les cartes, les alimentations, les châssis, les terminaux, les modules d'extension, les heures d'assemblage et de maintenance. Si le projet nécessite un isolement ou une évaluation environnementale spécifique, identifiez quelle partie et quelles preuves y répondent. Enfin, effectuez une sélection de modèle en fonction des tâches transmises et du coût, et le nom du modèle aura une signification spécifique.

## Mettre en œuvre un problème d'approvisionnement comme preuve

| Problèmes d'approvisionnement | Documents d'acceptation |
| --- | --- |
| Le portage est-il suffisant ? | Schéma électrique complet pour l'amont, la gestion et l'instrumentation |
| Les enregistrements seront-ils perdus si vous vous déconnectez ? | Rapprochement de la durée de la déconnexion et du numéro de séquence après la transmission supplémentaire |
| Peut-il être réparé sur place ? | Durée et liste de récupération des machines en veille |
| S'il convient à une installation dans une armoire | Câblage, exigences électriques et enregistrements de tests thermiques |

## Documentation de la carte et références

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-forge1) · [Forge1 · Fiche produit](https://www.armsom.org/product-page/forge1)
- [Manuel FriendlyELEC NanoPi R6S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [ArmSoM Forge1 vs Raspberry Pi et Jetson Nano : choisissez d'abord les interfaces industrielles](https://blog.armsom.org/fr/articles/020-forge1-industrial-boundary/)

## Questions connexes

- [NanoPi R6S ou ArmSoM Sige7 comme passerelle : que permet un troisième port Ethernet ?](/fr/articles/friendlyelec-r6s-sige7-network-roles/)
- [Éviter les doublons après la reprise des envois d’un tableau de mesures série sur Orange Pi](/fr/articles/orange-pi-serial-dashboard-offline-cache/)
