---
title: Un NanoPi multiport reçoit la demande d’administration mais répond par la mauvaise interface
description: Lorsque plusieurs WAN ou plusieurs sous-réseaux de gestion coexistent, des requêtes peuvent arriver, mais il n'y a aucune garantie que les réponses seront renvoyées par le même chemin.
excerpt: Lorsque plusieurs WAN ou plusieurs sous-réseaux de gestion coexistent, des requêtes peuvent arriver, mais il n'y a aucune garantie que les réponses seront renvoyées par le même chemin. Si vous rencontrez « le service local est normal mais le segment de réseau spécifique ne peut pas être connecté » sur la passerelle FriendlyELEC ou ArmSoM, vous pouvez restaurer le chemin réel à partir de l'adresse source, de la table de routage et des règles de politique.
translation_key: nanopi-policy-route-management-return
slug: nanopi-policy-route-management-return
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

Si vous rencontrez « le service local est normal mais le segment de réseau spécifique ne peut pas être connecté » sur la passerelle FriendlyELEC ou ArmSoM, vous pouvez restaurer le chemin réel à partir de l'adresse source, de la table de routage et des règles de politique.

## Laisser le noyau donner les résultats du routage

Déterminez d'abord l'adresse du client, l'adresse d'écoute du service de gestion et l'interface entrante. Vérifiez ip rule dans l'espace de noms réseau correspondant et utilisez ip route get pour interroger l'adresse de destination et l'adresse source réelles. Si la politique repose également sur des balises, les requêtes ordinaires peuvent ne pas reproduire toutes les conditions et les règles doivent être comparées aux enregistrements de trafic réels.

## Revue avec un client test

Demander le même service à partir de deux segments de réseau dans son propre réseau isolé et enregistrer l'interface d'arrivée, la sortie sélectionnée et l'adresse source de retour. Vérifiez si le même segment de réseau est réutilisé pour deux ports, si la priorité de la stratégie est remplacée ou si l'amont n'accepte que des adresses sources spécifiques.

## Conserver d'abord le canal de gestion

Conservez la console locale et la configuration de routage d'origine avant d'apporter des modifications, puis développez-la après une vérification à petite échelle. Lors de l'acceptation, la commutation d'exportation par défaut et la question de savoir si le segment de réseau de maintenance peut toujours accéder aux services de gestion sont testées pour éviter que la passerelle « puisse toujours transmettre mais ne puisse pas être maintenue ».

## Vérifiez le chemin de retour sur votre propre réseau expérimental

~~~sh
ip rule show
ip route show table all
ip route get 192.0.2.50 from 192.0.2.1
~~~

L'exemple d'adresse appartient au segment du réseau documentaire et doit être remplacé par l'adresse réelle de gestion de la machine et l'adresse du client autorisé à tester.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel de requête de routage iproute2](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-route.8.in)
- [OpenWrt Multi-WAN et routage de politique](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [Progiciel OpenWrt mwan3](https://github.com/openwrt/packages/tree/master/net/mwan3)

## Questions connexes

- [Basculement double WAN sur NanoPi : que tester après avoir débranché le câble ?](/fr/articles/nanopi-dual-wan-upstream-health/)
- [Quelle interface NanoPi correspond à LAN1 ? Identifier les ports par les événements de lien](/fr/articles/nanopi-lan-port-physical-map/)
