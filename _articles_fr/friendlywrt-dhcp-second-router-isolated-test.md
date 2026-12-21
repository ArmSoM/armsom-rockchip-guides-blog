---
title: Tester le DHCP d’une passerelle FriendlyELEC sans perturber le réseau du bureau
description: Une passerelle de test préconfigurée peut émettre activement des adresses après le démarrage.
excerpt: Une passerelle de test préconfigurée peut émettre activement des adresses après le démarrage. Pour vérifier le DHCP de FriendlyWrt/OpenWrt pour NanoPi ou ArmSoM, utilisez d'abord un commutateur indépendant ou un ordinateur portable de test directement connecté pour créer un segment de réseau isolé afin que l'expérience n'affecte pas la passerelle normale et l'équipement d'impression du bureau.
translation_key: friendlywrt-dhcp-second-router-isolated-test
slug: friendlywrt-dhcp-second-router-isolated-test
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

Pour vérifier le DHCP de FriendlyWrt/OpenWrt pour NanoPi ou ArmSoM, utilisez d'abord un commutateur indépendant ou un ordinateur portable de test directement connecté pour créer un segment de réseau isolé afin que l'expérience n'affecte pas la passerelle normale et l'équipement d'impression du bureau.

## Observer les baux d'un client

Enregistrez l'adresse, le masque, la passerelle par défaut, le DNS et la durée du bail obtenus par le client, et vérifiez le bail correspondant côté passerelle. Pouvoir ouvrir la page de gestion indique uniquement qu'elle est accessible localement, mais ne prouve pas que la sortie par défaut ou la configuration DNS est correcte. Lors du test DHCP, fermez les autres connexions Internet sur le client pour éviter toute confusion de chemin.

## Confirmer les limites des liaisons montantes et descendantes

Avant de connecter la liaison montante au port désigné, examinez la zone à laquelle appartient l'interface et la liaison du service DHCP. Si le périphérique à double port réseau est branché à l'envers, l'extrémité du test risque de ne pas obtenir l'adresse attendue et le réseau existant peut également voir des diffusions redondantes. Utilisez le diagramme du port physique et une seule ligne de test pour vérifier d’abord l’identité.

## Effectuer une vérification ponctuelle du bail après le changement

Dans la fenêtre contrôlée en ligne, sélectionnez un terminal ordinaire pour obtenir à nouveau l'adresse, et vérifiez l'émetteur et le service attendu. Conservez l'instantané de configuration d'origine et les étapes de restauration, et sachez uniquement quel côté doit être restauré lorsque la configuration est modifiée.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Configuration OpenWrt DHCP et DNS](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [Construction de FriendlyWrt et sortie de FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [Configuration DHCP par défaut d'OpenWrt](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## Questions connexes

- [Migrer les réglages FriendlyWrt d’un NanoPi vers une nouvelle passerelle](/fr/articles/friendlywrt-cross-device-config-migration/)
- [FriendlyWrt résout le nom du NAS local vers son adresse publique : vérifier le DNS](/fr/articles/friendlywrt-local-dns-split-horizon/)
