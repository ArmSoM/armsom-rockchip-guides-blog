---
title: 'Radxa ZERO 3 alimentée mais sans données USB : vérifier le câble et les rôles'
description: Si aucun nouveau périphérique n'apparaît sur l'ordinateur, il n'est pas nécessaire de soupçonner au préalable que la carte est endommagée.
excerpt: Si aucun nouveau périphérique n'apparaît sur l'ordinateur, il n'est pas nécessaire de soupçonner au préalable que la carte est endommagée. Le mode périphérique USB nécessite une combinaison du port de carte, du câble de données, du rôle de contrôleur et des fonctionnalités du périphérique configurés. Les différentes utilisations de l'interface de ZERO 3 doivent être vérifiées selon le schéma spécifique de la carte.
translation_key: radxa-zero3-usb-gadget-or-host
slug: radxa-zero3-usb-gadget-or-host
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Le mode périphérique USB nécessite une combinaison du port de carte, du câble de données, du rôle de contrôleur et des fonctionnalités du périphérique configurés. Les différentes utilisations de l'interface de ZERO 3 doivent être vérifiées selon le schéma spécifique de la carte.

## Commencer par la connexion physique

Utilisez des câbles de transmission de données et des ports d'ordinateur connus pour identifier le mode de périphérique spécifié ou l'interface OTG sur la carte. Le voyant d'alimentation allumé prouve seulement que le courant est arrivé. S'il est connecté à un port hôte fixe et que les deux extrémités sont utilisées comme hôtes, l'ordinateur n'énumérera naturellement pas de périphérique USB.

## Confirmez ce que le système exporte

Vérifiez si la fonction de gadget requise est activée sur le système actuel, comme un port série ou un périphérique réseau. Le simple chargement du pilote du contrôleur de périphérique ne génère pas nécessairement automatiquement des fonctions pouvant être reconnues par l'ordinateur. Vérifiez sur l'image de test conformément à la documentation au niveau de la carte et confirmez le type réel à l'aide de la liste des périphériques de l'ordinateur.

## Clarifier les résultats d'acceptation des deux extrémités

Si la cible est un réseau USB, vérifiez les interfaces réseau et les adresses aux deux extrémités respectivement, puis envoyez une demande de service. Entendre l'invite du plug-in de l'ordinateur ne signifie pas que le service de données est terminé. Incluez le modèle de ligne, la photo du port, le mode carte et le système hôte sur le bon de livraison.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Interface matérielle de la série Radxa ZERO 3](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Documentation USB du noyau Linux](https://docs.kernel.org/driver-api/usb/index.html)

## Questions connexes

- [Tester ensemble sur Sige7S les périphériques USB d’un projet Orange Pi 5B](/fr/articles/orange-pi-5b-to-sige7s-usb-layout/)
- [Écran USB-C sans signal sur Radxa : vérifier séparément vidéo, alimentation et tactile](/fr/articles/radxa-usbc-monitor-no-signal/)
