---
title: Tester ensemble sur Sige7S les périphériques USB d’un projet Orange Pi 5B
description: Les deux cartes utilisent le RK3588S, mais la connexion USB à l'extérieur du boîtier est déterminée par leurs conceptions respectives au niveau de la carte.
excerpt: Les deux cartes utilisent le RK3588S, mais la connexion USB à l'extérieur du boîtier est déterminée par leurs conceptions respectives au niveau de la carte. Le scanner, l'appareil photo et le disque USB peuvent chacun être utilisés indépendamment, et il n'est pas prévu que les trois fonctionnent en même temps. Avant de remplacer la carte, vous devez dessiner les ports réels et la topologie de la liaison montante.
translation_key: orange-pi-5b-to-sige7s-usb-layout
slug: orange-pi-5b-to-sige7s-usb-layout
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

Le scanner, l'appareil photo et le disque USB peuvent chacun être utilisés indépendamment, et il n'est pas prévu que les trois fonctionnent en même temps. Avant de remplacer la carte, vous devez dessiner les ports réels et la topologie de la liaison montante.

## Regrouper les périphériques par métier

Notez d'abord les exigences d'alimentation électrique, de bande passante maximale et de délai de chaque périphérique. Utilisez lsusb -t sur les deux cartes pour enregistrer à quel contrôleur ou hub l'appareil est connecté et quel est le taux de négociation. La couleur de la coque et la forme du connecteur ne remplacent pas les résultats de l’énumération.

## Le moment où les opérations de fabrication se chevauchent

Gardez la caméra collectée, écrivez le fichier de test sur le disque USB et lisez le scanner en continu en même temps. Enregistrez les chutes d’images de la caméra, saisissez des faux négatifs, des réinitialisations USB et la vérification des fichiers. Si les tests individuels réussissent, mais que le test simultané est anormal, changez de port ou utilisez un périphérique alimenté indépendamment à des fins de comparaison.

## Cartographie d'allocation des ports de livraison

Dessinez une image de la combinaison de passage et calibrez l'emplacement physique, par exemple "la caméra est proche du côté proche du port réseau". Après avoir changé le hub ou la rallonge avant du châssis, revérifiez. Vous ne pouvez pas simplement utiliser le nom de la carte pour continuer la disposition des ports de la version précédente.

## Lister la topologie USB puis insérer les périphériques métiers

~~~sh
lsusb -t
journalctl -k -b
~~~

## Documentation de la carte et références

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7s) · [Sige7S · Fiche produit](https://www.armsom.org/sige7s)
- [Configuration officielle au niveau de la carte Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Documentation USB du noyau Linux](https://docs.kernel.org/driver-api/usb/index.html)
- [Configuration officielle au niveau de la carte Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Questions connexes

- [Raspberry Pi 5 qui redémarre avec un disque USB : alimentation ou boîtier ?](/fr/articles/pi5-usb-ssd-power-transients/)
- [Le Wi-Fi de l’Orange Pi 5B décroche dans un boîtier métallique : tester la position de l’antenne](/fr/articles/orange-pi-5b-wifi-cabinet-antenna/)
