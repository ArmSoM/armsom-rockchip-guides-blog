---
title: 'Les envois PPPoE se bloquent sur NanoPi alors que le Web fonctionne : tester la MTU'
description: Quelques sites ou téléchargements de fichiers volumineux échouent, parfois liés à la MTU du chemin, à la fragmentation ou à l'échec du renvoi des messages de contrôle nécessaires, mais la cause ne peut pas être déterminée sur la base des seuls symptômes.
excerpt: Quelques sites ou téléchargements de fichiers volumineux échouent, parfois liés à la MTU du chemin, à la fragmentation ou à l'échec du renvoi des messages de contrôle nécessaires, mais la cause ne peut pas être déterminée sur la base des seuls symptômes. Tout d’abord, comparez les résultats des petites requêtes, des requêtes volumineuses et du même fichier téléchargé depuis un autre réseau sur le lien que vous gérez.
translation_key: friendlywrt-pppoe-mtu-large-upload
slug: friendlywrt-pppoe-mtu-large-upload
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Tout d’abord, comparez les résultats des petites requêtes, des requêtes volumineuses et du même fichier téléchargé depuis un autre réseau sur le lien que vous gérez.

## Calculer d'où vient le commun 1492

Dans une charge utile Ethernet commune de 1 500 octets, les champs d'en-tête PPPoE et de protocole PPP combinés occupent souvent 8 octets, laissant un MTU commun de 1 492 pour IP. La possibilité d'utiliser une charge plus importante dépend de la capacité de l'ensemble du lien à la prendre en charge. Ne présumez pas qu’un seul numéro constitue une solution appropriée pour n’importe quelle ligne.

## De la configuration au business

Vérifiez le MTU réel, le mode de connexion WAN et les exigences de l'opérateur de l'interface PPP. Utilisez les diagnostics MTU de chemin appropriés au protocole actuel sur vos propres points de terminaison de test pour enregistrer les performances sur des données de différentes tailles. Lorsque la cible ne répond pas à ICMP, une seule défaillance de sonde ne prouve pas directement qu'il y a un problème avec la MTU.

## Retest bidirectionnel après modification

Enregistrez la valeur d'origine et ne modifiez qu'un seul élément à la fois. Testez le téléchargement, le téléchargement, IPv4 et IPv6 réellement activé séparément, puis examinez d'autres sites et services. Si la panne n'est liée qu'à un seul service, d'autres explications telles que le délai d'attente de l'application, les limitations du proxy ou du serveur doivent être réservées.

## La longueur de deux éléments qui se confondent facilement

| objet | Valeurs typiques | Prémisse |
| --- | --- | --- |
| Charge utile IP Ethernet commune | 1500 octets | Les liens en cours de route sont configurés en fonction de ce MTU |
| MTU IP commune de PPPoE | 1492 octets | Chargement par le bas, limite supérieure de 1 500 et utilisation d'un emballage typique |

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Description du protocole IETF PPPoE RFC 2516](https://datatracker.ietf.org/doc/html/rfc2516)
- [Protocole OpenWrt WAN et options d'interface](https://openwrt.org/docs/guide-user/network/wan/wan_interface_protocols)
- [Script du protocole PPP d'OpenWrt](https://github.com/openwrt/openwrt/blob/main/package/network/services/ppp/files/ppp.sh)

## Questions connexes

- [Pourquoi SQM peut stabiliser les appels sur FriendlyWrt malgré un débit maximal plus faible](/fr/articles/friendlywrt-sqm-loaded-latency/)
- [Basculement double WAN sur NanoPi : que tester après avoir débranché le câble ?](/fr/articles/nanopi-dual-wan-upstream-health/)
