---
title: Mesurer les coupures lors de l’itinérance Wi-Fi d’un enregistreur Radxa ZERO 3W
description: L'utilisation du même nom de réseau pour deux points d'accès ne garantit pas que l'appareil mobile bascule sans aucun sens entre les deux pièces.
excerpt: L'utilisation du même nom de réseau pour deux points d'accès ne garantit pas que l'appareil mobile bascule sans aucun sens entre les deux pièces. Pour les collecteurs ZERO 3W ou ArmSoM équipés de modules sans fil, la couche application se préoccupe de la durée pendant laquelle les données ne sont pas disponibles et si elles seront à nouveau téléchargées après la récupération.
translation_key: radxa-zero3w-wifi-roam-loss-window
slug: radxa-zero3w-wifi-roam-loss-window
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Pour les collecteurs ZERO 3W ou ArmSoM équipés de modules sans fil, la couche application se préoccupe de la durée pendant laquelle les données ne sont pas disponibles et si elles seront à nouveau téléchargées après la récupération.

## Localisez d'abord l'endroit où la commutation se produit

Déplacez-vous le long d'un itinéraire fixe et enregistrez l'identification du point d'accès, le changement de signal, l'adresse d'acquisition et l'heure de reconnexion de l'application de la connexion client. Si la liaison sans fil a été restaurée et que le service attend encore longtemps, continuez à vérifier l'interruption des applications, le DNS et la récupération de session au lieu d'augmenter immédiatement la puissance du point d'accès.

## Concevoir des échantillons comparables

En utilisant la même posture du terminal, la même vitesse de marche, la même configuration de point d'accès et la même fréquence de données, marchez plusieurs fois dans chaque direction. Comparez les pannes les plus longues, les pannes typiques et les lacunes dans les données. Le simple fait de regarder le taux de réussite du ping fera la moyenne de la perte de paquets concentrée à court terme et ne peut pas représenter une véritable interruption de service.

## Changer le résultat en taille du cache

Par exemple, si 10 enregistrements sont collectés par seconde, une interruption de 15 secondes doit être couverte, et au moins 150 enregistrements doivent être réservés, plus une marge de nouvelle tentative et de nouvelle tentative. Ceci est un exemple de capacité. La configuration finale doit être déterminée en fonction de l'interruption de courant la plus longue et de la plage de tolérance mesurée sur site.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Interface matérielle de la série Radxa ZERO 3](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Documentation d'utilisation de Linux Wireless iw](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Questions connexes

- [Le Wi-Fi de l’Orange Pi 5B décroche dans un boîtier métallique : tester la position de l’antenne](/fr/articles/orange-pi-5b-wifi-cabinet-antenna/)
- [Radxa ZERO 3E ou 3W pour un enregistreur de données : Ethernet ou Wi-Fi ?](/fr/articles/radxa-zero-3e-3w-field-network/)
