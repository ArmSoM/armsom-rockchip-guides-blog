---
title: Pourquoi SQM peut stabiliser les appels sur FriendlyWrt malgré un débit maximal plus faible
description: Lorsque la file d'attente de téléchargement est pleine, un débit élevé et soutenu peut également entraîner une attente trop longue des paquets vocaux.
excerpt: Lorsque la file d'attente de téléchargement est pleine, un débit élevé et soutenu peut également entraîner une attente trop longue des paquets vocaux. L'un des objectifs de SQM est de contrôler les délais d'attente sous charge. Pour évaluer s'il vaut la peine d'activer la passerelle NanoPi, vous devez mesurer les délais à vide et à pleine charge, et si l'ensemble du processeur peut toujours gérer le travail de mise en forme.
translation_key: friendlywrt-sqm-loaded-latency
slug: friendlywrt-sqm-loaded-latency
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

L'un des objectifs de SQM est de contrôler les délais d'attente sous charge. Pour évaluer s'il vaut la peine d'activer la passerelle NanoPi, vous devez mesurer les délais à vide et à pleine charge, et si l'ensemble du processeur peut toujours gérer le travail de mise en forme.

## Chemin de mesure fixe

Sélectionnez un point final de test contrôlable, enregistrez le délai aller-retour lorsqu'il n'y a pas de transmission en arrière-plan, puis créez respectivement des charges de téléchargement et de téléchargement. Répétez avec les mêmes points de terminaison et les mêmes taux pour comparer la distribution de la latence, la gigue et l'expérience vocale. Il est difficile d’exclure une congestion à distance en ne regardant qu’une seule fois le classement des tests de vitesse externes.

## Définir le point de départ à partir du taux mesuré

Définissez le taux de mise en forme en fonction du document SQM et du type de ligne utilisé, faites attention à la surcharge du protocole et ajustez progressivement. Si le goulot d'étranglement de téléchargement est situé du côté de l'opérateur, l'emplacement et le débit de mise en forme affecteront si la file d'attente peut être déplacée vers un emplacement contrôlable localement. De nouveaux goulots d'étranglement peuvent également se former lorsque le processeur devient saturé.

## Déterminer la configuration en fonction des besoins des utilisateurs

Les projets de vidéoconférence peuvent être disposés à sacrifier une petite quantité de bande passante maximale pour une faible latence. Les sauvegardes nocturnes mettent davantage l'accent sur le temps d'exécution. Les données de base et les paramètres de file d'attente spécifiques des deux états sont conservés, et le matériel NanoPi ou ArmSoM peut être remplacé ultérieurement pour être retesté de manière équitable.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Gestion intelligente des files d'attente OpenWrt](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)
- [Manuel FriendlyELEC NanoPi R6S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Projet officiel SQM Scripts](https://github.com/tohojo/sqm-scripts)

## Questions connexes

- [Basculement double WAN sur NanoPi : que tester après avoir débranché le câble ?](/fr/articles/nanopi-dual-wan-upstream-health/)
- [Le NanoPi R4S a-t-il assez de mémoire pour le routage et la supervision ?](/fr/articles/friendlyelec-r4s-service-memory-sizing/)
