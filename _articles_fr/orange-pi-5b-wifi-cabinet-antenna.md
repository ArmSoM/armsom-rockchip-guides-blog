---
title: 'Le Wi-Fi de l’Orange Pi 5B décroche dans un boîtier métallique : tester la position de l’antenne'
description: Le boîtier métallique va modifier l'environnement autour de l'antenne.
excerpt: Le boîtier métallique va modifier l'environnement autour de l'antenne. Le signal est très bon lorsqu'il est placé au poste de travail et ne peut remplacer l'acceptation de l'ensemble de la machine. Lors de la conception d'un châssis pour Orange Pi 5B ou ArmSoM avec extension sans fil, confirmez d'abord la méthode de connexion de l'antenne du module sans fil spécifique, puis considérez la position de l'antenne dans le cadre de la conception globale.
translation_key: orange-pi-5b-wifi-cabinet-antenna
slug: orange-pi-5b-wifi-cabinet-antenna
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Le signal est très bon lorsqu'il est placé au poste de travail et ne peut remplacer l'acceptation de l'ensemble de la machine. Lors de la conception d'un châssis pour Orange Pi 5B ou ArmSoM avec extension sans fil, confirmez d'abord la méthode de connexion de l'antenne du module sans fil spécifique, puis considérez la position de l'antenne dans le cadre de la conception globale.

## Effectuer deux séries de tests comparables

Fixez le point d'accès, la bande de fréquences, le canal, la distance et l'attitude de la carte, et enregistrez les performances du signal, de la nouvelle tentative et de la transmission continue dans les états d'ouverture et de fermeture du couvercle, respectivement. Évitez que les clients ne basculent automatiquement vers un autre point d'accès pendant les tests. Le simple fait de regarder le nombre d’icônes Wi-Fi peut facilement manquer de nombreuses retransmissions.

## Utiliser les changements de position pour vérifier la conjecture

Comparez les positions d'installation d'antenne autorisées par les fabricants, les performances éloignées des câbles à grande vitesse et les solutions d'antenne externe. Coupez l'alimentation avant de travailler sur les connecteurs RF et maintenez le nombre d'antennes et l'impédance spécifiés. Les câbles qui se coincent lorsque le capot est fermé peuvent également provoquer des pannes intermittentes.

## Rendre l'assemblage reproductible

Notez la position de fixation de l'antenne, la direction du câble et les photos de couverture dans le manuel d'assemblage. Exécutez en continu des services réels à l’emplacement d’utilisation prévu le plus faible et enregistrez les déconnexions, les temps de reconnexion et la quantité de données non téléchargées.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Configuration officielle au niveau de la carte Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Documentation d'utilisation de Linux Wireless iw](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Questions connexes

- [Mesurer les coupures lors de l’itinérance Wi-Fi d’un enregistreur Radxa ZERO 3W](/fr/articles/radxa-zero3w-wifi-roam-loss-window/)
- [Radxa ZERO 3E ou 3W pour un enregistreur de données : Ethernet ou Wi-Fi ?](/fr/articles/radxa-zero-3e-3w-field-network/)
