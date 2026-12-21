---
title: 'NanoPi R6C ou R6S pour un petit NAS : arbitrer entre stockage et ports Ethernet'
description: Les NanoPi R6C et R6S sont souvent répertoriés comme candidats aux passerelles Edge.
excerpt: Les NanoPi R6C et R6S sont souvent répertoriés comme candidats aux passerelles Edge. Le R6C est équipé d'un M.2 NVMe intégré, d'un port réseau 2,5 GbE et d'un port réseau Gigabit, et le R6S fournit deux ports réseau 2,5 GbE et un port réseau Gigabit. Ce n'est qu'en expliquant l'emplacement où les données sont enregistrées et s'il est responsable à la fois du routage et du remplacement du disque que nous pouvons expliquer pourquoi nous avons choisi l'un d'entre eux ou sommes passés à ArmSoM Sige7.
translation_key: friendlyelec-r6c-r6s-storage-trade
slug: friendlyelec-r6c-r6s-storage-trade
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Le R6C est équipé d'un M.2 NVMe intégré, d'un port réseau 2,5 GbE et d'un port réseau Gigabit, et le R6S fournit deux ports réseau 2,5 GbE et un port réseau Gigabit. Ce n'est qu'en expliquant l'emplacement où les données sont enregistrées et s'il est responsable à la fois du routage et du remplacement du disque que nous pouvons expliquer pourquoi nous avons choisi l'un d'entre eux ou sommes passés à ArmSoM Sige7.

## Comparer à partir du chemin de données complet

Comparez les deux manuels officiels et dessinez le client, le commutateur, le port réseau de la carte, l'interface de stockage et le disque dur. Le R6C peut être envisagé autour de la solution M.2 NVMe embarquée, tandis que les multiples ports réseau du R6S conviennent à l'étude de la division du travail dans les zones réseau. Lors de la connexion d'un disque externe, incluez le boîtier de pont et l'alimentation.

## Concevoir deux tâches qui interfèrent l'une avec l'autre

Demandez à un client de sauvegarder des fichiers volumineux pendant qu'un autre parcourt les photos et enregistre les réponses du catalogue. Si l'appareil sert également de routeur, observez si le délai de transfert et les tâches du disque se détériorent simultanément. La réplication de fichiers uniques ne peut pas gérer ce type de charge mixte.

## Ne manquez pas les frais de réparation

Vérifiez si la carte mère doit être retirée pour retirer le disque, si les données peuvent toujours être lues si le disque système est endommagé et les étapes pour restaurer le partage du disque de secours. Tenez compte des exercices de châssis, de refroidissement et de récupération dans votre budget, puis comparez-les à la configuration réelle de Sige7.

## Compromis matériels entre R6C et R6S

| entrée | NanoPi R6C | NanoPi R6S |
| --- | --- | --- |
| Ethernet officiellement répertorié | Un port 2,5 GbE et un port Gigabit Ethernet | Deux ports 2,5 GbE et un port Gigabit Ethernet |
| Vérifiez d'abord lors de la conception | M.2 NVMe intégré et espace disque fixe | Troisième segment de réseau requis et accès au disque de données |
| Acceptation partagée | Remplacement de disque et partage de récupération | Réseau et stockage transportent simultanément des services |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel FriendlyELEC NanoPi R6C](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6C)
- [Manuel FriendlyELEC NanoPi R6S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)

## Questions connexes

- [Préparer un NAS à deux disques sur Raspberry Pi 5 ou ArmSoM Sige7](/fr/articles/pi5-sige7-nas-wiring/)
- [Choisir un SSD M.2 pour le NanoPi R5S : protocole, longueur et espace disponible](/fr/articles/friendlyelec-r5s-nvme-length-bus/)
