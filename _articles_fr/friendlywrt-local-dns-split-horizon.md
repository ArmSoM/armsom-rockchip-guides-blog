---
title: 'FriendlyWrt résout le nom du NAS local vers son adresse publique : vérifier le DNS'
description: Lorsque le bureau accède au NAS, on espère que les clients internes obtiendront l'adresse intranet, tandis que les clients étrangers continueront à utiliser l'entrée publique.
excerpt: Lorsque le bureau accède au NAS, on espère que les clients internes obtiendront l'adresse intranet, tandis que les clients étrangers continueront à utiliser l'entrée publique. Lors du dépannage d'une passerelle NanoPi ou ArmSoM, confirmez d'abord à qui le client envoie la requête, puis vérifiez les enregistrements fournis par ce résolveur. La mise en cache du navigateur ou le DNS crypté peuvent modifier le chemin réel.
translation_key: friendlywrt-local-dns-split-horizon
slug: friendlywrt-local-dns-split-horizon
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

Lors du dépannage d'une passerelle NanoPi ou ArmSoM, confirmez d'abord à qui le client envoie la requête, puis vérifiez les enregistrements fournis par ce résolveur. La mise en cache du navigateur ou le DNS crypté peuvent modifier le chemin réel.

## Demandez respectivement à deux analyseurs

En utilisant le même nom de domaine complet, le client de test interroge explicitement le DNS du réseau interne et le résolveur externe attendu, en enregistrant A, AAAA et TTL. Si A a pointé vers le réseau interne mais que le navigateur devient toujours externe, vérifiez AAAA, les paramètres DNS et le cache du navigateur. Les chemins de routage ne sont discutés qu’une fois l’adresse sélectionnée.

## Vérifiez le certificat et le nom du service

Même si le service s'exécute sur une adresse intranet, le client vérifie toujours TLS en fonction du nom de domaine auquel il accède. Conservez les noms d'hôte unifiés et configurez les certificats appropriés pour éviter de masquer les problèmes de déploiement en désactivant la vérification. Si vous utilisez un domaine privé, enregistrez la configuration de la confiance interne et la portée de publication.

## Laisser un test chacun pour un test à distance et un test sur site

Accédez au même service à partir du réseau interne et des connexions contrôlées externes respectivement, et enregistrez les résultats de l'analyse, l'adresse de destination de la connexion et la réponse du service. Si le DNS est correct mais que la connexion échoue, vérifiez le pare-feu, l'adresse d'écoute et l'état du service de stockage.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Configuration OpenWrt DHCP et DNS](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [Manuel de configuration Samba](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [Configuration DHCP par défaut d'OpenWrt](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## Questions connexes

- [Tester le DHCP d’une passerelle FriendlyELEC sans perturber le réseau du bureau](/fr/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [Un NanoPi multiport reçoit la demande d’administration mais répond par la mauvaise interface](/fr/articles/nanopi-policy-route-management-return/)
