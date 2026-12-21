---
title: Éviter les doublons après la reprise des envois d’un tableau de mesures série sur Orange Pi
description: Lorsqu'un collecteur Orange Pi est déplacé vers ArmSoM Forge1, le protocole du port série est souvent plus facile à conserver.
excerpt: Lorsqu'un collecteur Orange Pi est déplacé vers ArmSoM Forge1, le protocole du port série est souvent plus facile à conserver. La difficulté est de savoir comment restaurer la courbe historique après la déconnexion du réseau. Déterminez d'abord l'identifiant unique de chaque enregistrement d'échantillonnage, puis concevez la file d'attente locale et la confirmation côté serveur pour éviter les points en double ou les segments manquants.
translation_key: orange-pi-serial-dashboard-offline-cache
slug: orange-pi-serial-dashboard-offline-cache
lang: fr
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- Orange Pi
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

La difficulté est de savoir comment restaurer la courbe historique après la déconnexion du réseau. Déterminez d'abord l'identifiant unique de chaque enregistrement d'échantillonnage, puis concevez la file d'attente locale et la confirmation côté serveur pour éviter les points en double ou les segments manquants.

## Rendre l'identité de l'échantillon indépendante du temps passé au mur

Enregistrez le numéro de l'équipement, le numéro de séquence d'échantillonnage et l'heure de collecte. Si l'heure n'a pas été calibrée lors de la première mise sous tension de l'appareil, l'horodatage peut sauter. S'appuyer simplement sur "le même temps signifie la duplication" fera perdre des données valides. Il doit également être clair comment le numéro de série est conservé lors des redémarrages et peut être distingué en combinant l'ID de session.

## Simuler les moments les plus répétables

Le serveur a écrit un lot d'enregistrements, mais ne renvoie délibérément pas la confirmation au collecteur. Le collecteur réessayera le même lot après la récupération. Le serveur doit identifier les doublons sur la base d'identifiants uniques, et la file d'attente locale doit recycler les enregistrements correspondants uniquement après avoir reçu une confirmation claire.

## Calculer la limite de stockage

La capacité est estimée sur la base de la taille réelle du disque, de la fréquence d'échantillonnage et du temps de déconnexion le plus long de chaque enregistrement, et la surcharge d'index est réservée. Lors de l'acceptation, comparez le nombre d'enregistrements à l'extrémité d'envoi et sur le serveur, et vérifiez de manière aléatoire le premier et le dernier numéro de série avant et après la déconnexion du réseau, afin qu'il y ait des preuves de la continuité de la courbe.

## Documentation de la carte et références

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-forge1) · [Forge1 · Fiche produit](https://www.armsom.org/product-page/forge1)
- [Entrepôt de construction du système officiel Orange Pi](https://github.com/orangepi-xunlong/orangepi-build)
- [Sémantique des transactions SQLite](https://www.sqlite.org/lang_transaction.html)

## Questions connexes

- [Estimer le volume quotidien de journaux écrits sur l’eMMC d’un terminal Rockchip](/fr/articles/rockchip-emmc-log-write-budget/)
- [Tester le DHCP d’une passerelle FriendlyELEC sans perturber le réseau du bureau](/fr/articles/friendlywrt-dhcp-second-router-isolated-test/)
