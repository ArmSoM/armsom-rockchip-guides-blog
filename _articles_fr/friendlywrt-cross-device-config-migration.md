---
title: Migrer les réglages FriendlyWrt d’un NanoPi vers une nouvelle passerelle
description: La restauration d'une ancienne sauvegarde FriendlyWrt sur une passerelle différente est facile à intégrer avec les anciens noms de port et paramètres de carte.
excerpt: La restauration d'une ancienne sauvegarde FriendlyWrt sur une passerelle différente est facile à intégrer avec les anciens noms de port et paramètres de carte. Avant la migration, conservez les points de récupération disponibles du périphérique d'origine, puis divisez la configuration en stratégies commerciales, liaisons d'interface et identités de périphérique, et transférez-les un par un vers le nouveau système.
translation_key: friendlywrt-cross-device-config-migration
slug: friendlywrt-cross-device-config-migration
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

Avant la migration, conservez les points de récupération disponibles du périphérique d'origine, puis divisez la configuration en stratégies commerciales, liaisons d'interface et identités de périphérique, et transférez-les un par un vers le nouveau système.

## Traduire les politiques en relations de réseau

Par exemple, « le réseau invité peut accéder à Internet mais ne peut pas accéder au réseau du bureau » est une intention qui peut être migrée. Le port physique auquel appartient un certain numéro eth doit être confirmé sur la nouvelle carte. Dessinez d'abord la zone réseau et la direction du flux, puis mappez les zones du pool d'adresses, du DNS et du pare-feu à la nouvelle interface.

## Exercice en réseau isolé

Connectez l'ordinateur de sauvegarde au nouveau périphérique séparément, configurez-le d'abord pour la gestion locale, puis vérifiez qu'un client LAN obtient l'adresse et accède aux services requis. Lorsque la configuration d'origine implique des clés privées VPN ou des informations d'identification administratives, restaurez à partir de sauvegardes contrôlées et restreignez l'accès sans les mélanger dans des fichiers de transfert publics.

## Points de commutation de réserve pouvant être retirés

Avant le basculement officiel, marquez le câble de passerelle d'origine et enregistrez le segment de réseau, l'adresse de location et l'entrée de service. Testez les accès autorisés et bloqués depuis chaque domaine d'activité après la migration et vérifiez que les administrateurs disposent toujours d'un accès de récupération sur site.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Construction de FriendlyWrt et sortie de FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [Sauvegarde et récupération OpenWrt](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [OpenWrt sysupgrade et implémentation de sauvegarde](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## Questions connexes

- [Tester le DHCP d’une passerelle FriendlyELEC sans perturber le réseau du bureau](/fr/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [Restaurer une passerelle FriendlyWrt sur une unité de secours : que doit contenir la sauvegarde ?](/fr/articles/nanopi-friendlywrt-restore-cold-spare/)
