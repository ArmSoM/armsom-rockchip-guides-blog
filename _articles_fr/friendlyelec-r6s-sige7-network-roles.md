---
title: 'NanoPi R6S ou ArmSoM Sige7 comme passerelle : que permet un troisième port Ethernet ?'
description: FriendlyELEC NanoPi R6S fournit deux ports réseau 2,5GbE et un port réseau Gigabit.
excerpt: FriendlyELEC NanoPi R6S fournit deux ports réseau 2,5GbE et un port réseau Gigabit. Le double 2,5 GbE de Sige7 peut permettre une autre configuration. Lors de la sélection d'un modèle, attribuez d'abord des rôles en fonction du WAN, du LAN d'entreprise et du réseau de maintenance, puis déterminez si le troisième port physique est utile.
translation_key: friendlyelec-r6s-sige7-network-roles
slug: friendlyelec-r6s-sige7-network-roles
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

Le double 2,5 GbE de Sige7 peut permettre une autre configuration. Lors de la sélection d'un modèle, attribuez d'abord des rôles en fonction du WAN, du LAN d'entreprise et du réseau de maintenance, puis déterminez si le troisième port physique est utile.

## Dessiner la topologie à partir du scénario de maintenance

S'il est nécessaire de connecter un carnet de maintenance sans affecter le réseau d'entreprise, le port de gestion indépendant peut réduire les modifications de câblage sur site. S'il y a un commutateur gérable dans l'armoire, vous pouvez également envisager de diviser la gestion et l'activité en différents VLAN, mais la configuration aux deux extrémités du commutateur et de la passerelle doit être cohérente et la méthode de récupération locale doit être conservée.

## Deux appareils gèrent respectivement la même activité

Laissez le terminal télécharger les journaux et traiter le stockage local tout en transférant le trafic professionnel, et enregistrer le taux de négociation réel, les erreurs et les retards de chaque port. Les valeurs nominales de vitesse de ligne ne déduisent pas le débit réel via les pare-feu, les files d'attente ou le stockage partagé.

## Le bon de commande est écrit dans la limite du système

Répertoriez la disposition des cartes, des commutateurs, des câbles, des ports de gestion et des actions de maintenance lorsque le réseau est déconnecté. Si le problème le plus difficile sur le site distant est l'accès après l'arrivée du personnel, la valeur apportée par le troisième port physique peut s'expliquer par la réduction des étapes opératoires.

## Comparaison de deux candidats par ressources du projet

| Projet | FriendlyELEC NanoPi R6S | ArmSoM Sige7 |
| --- | --- | --- |
| port filaire | Deux 2,5 GbE plus un Gigabit | Deux 2,5 GbE |
| Parcours de gestion indépendants | Un troisième port physique peut être prévu | Possibilité d'évaluer le VLAN du commutateur ou la console locale |
| Points clés pour l'acceptation | Rôle à trois ports et étiquetage du châssis | Chargement et récupération de gestion sur double port |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel FriendlyELEC NanoPi R6S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7](https://blog.armsom.org/fr/articles/armsomnas-sige7-portable-nas/)

## Questions connexes

- [NanoPi R6C ou R6S pour un petit NAS : arbitrer entre stockage et ports Ethernet](/fr/articles/friendlyelec-r6c-r6s-storage-trade/)
- [Quelle interface NanoPi correspond à LAN1 ? Identifier les ports par les événements de lien](/fr/articles/nanopi-lan-port-physical-map/)
