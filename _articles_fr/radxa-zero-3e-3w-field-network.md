---
title: 'Radxa ZERO 3E ou 3W pour un enregistreur de données : Ethernet ou Wi-Fi ?'
description: Radxa ZERO 3E et ZERO 3W placent les méthodes de connexion à des endroits différents.
excerpt: Radxa ZERO 3E et ZERO 3W placent les méthodes de connexion à des endroits différents. Lorsque vous choisissez une petite carte à fixer dans l'armoire ou que vous préparez la fabrication d'un terminal industriel ArmSoM, dessinez d'abord les câbles et les canaux de maintenance qui peuvent être posés sur site, puis tenez compte de la taille de la carte.
translation_key: radxa-zero-3e-3w-field-network
slug: radxa-zero-3e-3w-field-network
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Lorsque vous choisissez une petite carte à fixer dans l'armoire ou que vous préparez la fabrication d'un terminal industriel ArmSoM, dessinez d'abord les câbles et les canaux de maintenance qui peuvent être posés sur site, puis tenez compte de la taille de la carte.

## Inverser le réseau à partir des défauts sur site

Les barrières métalliques dans l'armoire, le remplacement des points d'accès et une seule prise réseau externe affecteront le déploiement sans fil. Pour les déploiements filaires, l'emplacement du commutateur, les ports et la longueur des câbles doivent être pris en compte. Si le lieu d'installation est fixé depuis longtemps, le coût du câblage peut être évalué immédiatement. Si l'équipement est fréquemment déplacé, la reconnexion et le transport supplémentaire constituent les principaux coûts.

## Concevoir une déconnexion réseau

Laissez le dispositif collecter en fonction de la fréquence réelle, déconnectez la connexion de liaison montante et restaurez-la dix minutes plus tard, vérifiez le temps de récupération du premier paquet, la croissance du cache et la séquence de données historiques. Enregistrez séparément si la collecte locale est interrompue et s'il manque des segments dans le cloud. Le simple fait de faire un ping ne détectera pas les enregistrements en double ni la reconnexion de l'application.

## Clarifier les limites des produits

Si les exigences incluent également un bus de terrain en armoire, l'interface électrique, l'isolation et les borniers doivent être évalués séparément. L'écriture du réseau, de l'interface de collecte et de la méthode de maintenance en trois colonnes peut expliquer pourquoi le même petit terminal utilise différents types de cartes.

## Documentation de la carte et références

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-forge1) · [Forge1 · Fiche produit](https://www.armsom.org/product-page/forge1)
- [Interface matérielle de la série Radxa ZERO 3](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Documentation d'utilisation de Linux Wireless iw](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Questions connexes

- [Mesurer les coupures lors de l’itinérance Wi-Fi d’un enregistreur Radxa ZERO 3W](/fr/articles/radxa-zero3w-wifi-roam-loss-window/)
- [Passerelle NanoPi ou carte ArmSoM ? Choisir le matériel d’un enregistreur de terrain](/fr/articles/nanopi-router-or-sbc-acceptance/)
