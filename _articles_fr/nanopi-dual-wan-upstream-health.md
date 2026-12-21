---
title: 'Basculement double WAN sur NanoPi : que tester après avoir débranché le câble ?'
description: Le débranchement du câble réseau du WAN principal ne peut que vérifier que la liaison locale est en panne.
excerpt: Le débranchement du câble réseau du WAN principal ne peut que vérifier que la liaison locale est en panne. Ce qui est plus courant sur les lieux, c'est que le modem optique et le port réseau sont activés, mais que le service commercial en amont n'est pas accessible. Lors de l'acceptation de la passerelle multi-WAN NanoPi, vérifiez l'échec de la liaison, l'échec en amont et l'état après la restauration de la ligne principale.
translation_key: nanopi-dual-wan-upstream-health
slug: nanopi-dual-wan-upstream-health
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

Ce qui est plus courant sur les lieux, c'est que le modem optique et le port réseau sont activés, mais que le service commercial en amont n'est pas accessible. Lors de l'acceptation de la passerelle multi-WAN NanoPi, vérifiez l'échec de la liaison, l'échec en amont et l'état après la restauration de la ligne principale.

## Définir la signification de « le réseau externe est normal »

Sélectionnez plusieurs cibles de contrôle de santé appropriées en fonction de l'entreprise, contrôlez la fréquence de détection et le nombre de pannes et évitez les fluctuations uniques du service public. Faites la distinction entre l'accessibilité de la ligne, la disponibilité du DNS et la disponibilité du service d'application. Si les deux lignes partagent le même équipement supérieur, le point de défaut commun doit également être marqué.

## Tester deux types de conversations

Établissez une connexion persistante dans l'environnement de test et lancez périodiquement de nouvelles requêtes courtes. Après avoir commuté la sortie du réseau public, l'ancienne connexion devra peut-être être reconstruite en raison de changements d'adresse. L'heure à laquelle les nouvelles demandes reprennent et l'heure à laquelle les anciennes tâches reprennent doivent être enregistrées séparément. Vérifiez que l'application peut réessayer en toute sécurité des opérations inachevées.

## Mesure répétée de la gigue en va-et-vient

Après avoir rétabli la ligne principale, observez si elle est rétablie immédiatement et s'il y aura des allers-retours fréquents dans l'État frontalier. Documentez les rôles réels des deux réseaux WAN, les seuils d'intégrité, les fenêtres de commutation et les tâches qui nécessitent un traitement manuel afin qu'il y ait des attentes claires en matière de « commutation automatique » sur site.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [OpenWrt Multi-WAN et routage de politique](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [Manuel FriendlyELEC NanoPi R6S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Progiciel OpenWrt mwan3](https://github.com/openwrt/packages/tree/master/net/mwan3)

## Questions connexes

- [Un NanoPi multiport reçoit la demande d’administration mais répond par la mauvaise interface](/fr/articles/nanopi-policy-route-management-return/)
- [Pourquoi SQM peut stabiliser les appels sur FriendlyWrt malgré un débit maximal plus faible](/fr/articles/friendlywrt-sqm-loaded-latency/)
