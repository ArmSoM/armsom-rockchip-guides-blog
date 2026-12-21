---
title: Configurer les ports tagués, non tagués et le PVID entre FriendlyWrt et un commutateur
description: Lors du déploiement d'un réseau invité NanoPi, demandez d'abord si l'appareil connecté à un fil enverra une balise VLAN.
excerpt: Lors du déploiement d'un réseau invité NanoPi, demandez d'abord si l'appareil connecté à un fil enverra une balise VLAN. Les terminaux ordinaires se connectent généralement à un réseau par défaut. Un seul fil entre une passerelle et un commutateur géré peut transporter plusieurs VLAN. Le menu réel dépend de la version et du matériel cibles de FriendlyWrt.
translation_key: friendlywrt-vlan-tagged-untagged-port
slug: friendlywrt-vlan-tagged-untagged-port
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

Les terminaux ordinaires se connectent généralement à un réseau par défaut. Un seul fil entre une passerelle et un commutateur géré peut transporter plusieurs VLAN. Le menu réel dépend de la version et du matériel cibles de FriendlyWrt.

## Dessinez un exemple utilisant deux VLAN

Supposons que le réseau du bureau en utilise 10 et que le réseau invité en utilise 20. Le port qui se connecte uniquement aux ordinateurs invités ordinaires peut être conçu de telle sorte que l'extrémité sortante ne soit pas étiquetée et que le trafic non étiqueté de l'extrémité entrante soit classé en 20. Si la liaison se connectant au commutateur de niveau supérieur accepte de porter les étiquettes 10 et 20, les deux extrémités doivent être configurées selon le même accord.

## Vérifier respectivement la deuxième couche et la troisième couche

Accédez au client à partir du port de test, observez d'abord si le segment de réseau DHCP attendu est obtenu, puis vérifiez la passerelle accessible et les services autorisés. Une acquisition d'adresse réussie prouve seulement que le chemin de diffusion est partiellement dégagé et que la politique d'accès entre les deux réseaux doit encore être vérifiée sur le pare-feu.

## Gestion de la protection entrée

Essayez d'abord lorsqu'il existe un périphérique de sauvegarde ou une console indépendante, et conservez un chemin de maintenance connu pour être disponible. Notez le PVID entrant, l'étiquette sortante et la configuration du port de niveau supérieur de chaque port physique pour faciliter une reconstruction complète si le commutateur est remplacé.

## Exemple de configuration de liaison montante et de port d'accès

| Rôle du port | Entrant | Sortant |
| --- | --- | --- |
| Port d'accès au terminal visiteur | Les trames non balisées appartiennent au VLAN 20 | Envoyer des trames non balisées au terminal |
| Liaison montante du commutateur de gestion | Les parties ont convenu d'autoriser 10 et 20 | Les deux extrémités transmettent le même VLAN balisé |
| Canal de maintenance | Par conception indépendante | Vérifiez d'abord puis modifiez les autres ports |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Configuration OpenWrt DSA et VLAN](https://openwrt.org/docs/guide-user/network/dsa/dsa-mini-tutorial)
- [Construction de FriendlyWrt et sortie de FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [Exemple de configuration DSA du noyau Linux](https://docs.kernel.org/networking/dsa/configuration.html)

## Questions connexes

- [Tester le DHCP d’une passerelle FriendlyELEC sans perturber le réseau du bureau](/fr/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [Un NanoPi multiport reçoit la demande d’administration mais répond par la mauvaise interface](/fr/articles/nanopi-policy-route-management-return/)
