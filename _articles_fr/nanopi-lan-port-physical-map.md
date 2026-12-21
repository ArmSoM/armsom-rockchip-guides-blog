---
title: Quelle interface NanoPi correspond à LAN1 ? Identifier les ports par les événements de lien
description: La sérigraphie du châssis FriendlyELEC, le nom de l'interface Linux et le rôle WAN/LAN professionnel sont trois ensembles différents d'identifiants.
excerpt: La sérigraphie du châssis FriendlyELEC, le nom de l'interface Linux et le rôle WAN/LAN professionnel sont trois ensembles différents d'identifiants. Surtout lors d'un changement de firmware ou de changement de carte, selon l'expérience, l'utilisation du eth0 comme WAN peut placer le service de gestion sur le mauvais réseau. Établissez d'abord la relation correspondante sur le prototype séparé du réseau de production.
translation_key: nanopi-lan-port-physical-map
slug: nanopi-lan-port-physical-map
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

Surtout lors d'un changement de firmware ou de changement de carte, selon l'expérience, l'utilisation du eth0 comme WAN peut placer le service de gestion sur le mauvais réseau. Établissez d'abord la relation correspondante sur le prototype séparé du réseau de production.

## Ne connectez qu'un seul fil à la fois

Accédez à la console locale, exécutez ip monitor link, puis insérez les lignes de test dans les ports physiques une par une pour observer les changements d'état de l'opérateur de l'interface. Lisez MAC de manière synchrone avec un taux négocié. Si des puces de commutation ou DSA sont utilisées, enregistrez la relation entre le port utilisateur et le pont pour éviter de traiter le pont comme un socket physique.

## Décider du rôle

Marquez les positions visibles telles que « par port d'alimentation » et « par USB » sur la figure, ainsi que le nom de l'interface actuelle du micrologiciel. Allouez le réseau externe, le réseau interne et le réseau de maintenance en fonction du projet, et utilisez une machine de test pour vérifier la portée de l'acquisition d'adresses, du routage et de l'accès à la gestion.

## Répétez une fois après la mise à niveau du micrologiciel

Enregistrez le numéro de la carte, la version du châssis, la version du micrologiciel et les photos du port. Si le nom change après la mise à niveau, mettez à jour la configuration en fonction des résultats réels des mesures de liaison. Ce schéma de ports peut également être directement utilisé pour guider le remplacement du câblage et la maintenance des passerelles sans écran.

## Observer la relation de correspondance du plug-in dans la console locale

~~~sh
ip -br link
ip monitor link
~~~

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel FriendlyELEC NanoPi R6S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [manuel de gestion des liens iproute2](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-link.8.in)

## Questions connexes

- [NanoPi R6S ou ArmSoM Sige7 comme passerelle : que permet un troisième port Ethernet ?](/fr/articles/friendlyelec-r6s-sige7-network-roles/)
- [Configurer les ports tagués, non tagués et le PVID entre FriendlyWrt et un commutateur](/fr/articles/friendlywrt-vlan-tagged-untagged-port/)
