---
title: Le NanoPi R4S a-t-il assez de mémoire pour le routage et la supervision ?
description: Le transfert de paquets de données, l'enregistrement de l'historique du trafic et l'exécution de pages Web de surveillance exercent différentes pressions sur la mémoire et le stockage.
excerpt: Le transfert de paquets de données, l'enregistrement de l'historique du trafic et l'exécution de pages Web de surveillance exercent différentes pressions sur la mémoire et le stockage. Lors de l'évaluation des services hybrides sur NanoPi R4S ou ArmSoM, notez d'abord la configuration de mémoire spécifique de l'appareil, la période de conservation des journaux et la taille de la connexion, puis discutez du « combien de plug-ins peuvent être installés ».
translation_key: friendlyelec-r4s-service-memory-sizing
slug: friendlyelec-r4s-service-memory-sizing
lang: fr
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Lors de l'évaluation des services hybrides sur NanoPi R4S ou ArmSoM, notez d'abord la configuration de mémoire spécifique de l'appareil, la période de conservation des journaux et la taille de la connexion, puis discutez du « combien de plug-ins peuvent être installés ».

## Saisir l'état de trois instants

Enregistrez le MemAvailable, la mémoire de processus et les journaux du noyau respectivement après la mise sous tension, le pic d'activité et le fonctionnement à long terme. Linux utilisera la mémoire libre pour la mise en cache. Le simple fait de regarder la faible valeur gratuite ne peut pas déterminer si elle est insuffisante. Faites attention à savoir si la mémoire peut être récupérée une fois la charge terminée et s'il existe une pression de récupération.

## Que les plug-ins soient ajoutés un à un

Vérifiez d'abord la ligne de base de routage pure, puis activez la collecte d'indicateurs et enfin activez les pages de requêtes et de graphiques historiques. Utilisez le même trafic professionnel pour comparer le chargement des pages de gestion, les délais de transfert et les pics de mémoire. Si seules les requêtes d’historique à long terme sont bloquées, ajustez d’abord la stratégie d’échantillonnage et de rétention.

## Décider quand supprimer le service

Une fois que la mémoire de la passerelle est saturée, cela affectera l'ensemble du site. Si la fluctuation de la charge d'observabilité est bien supérieure à la charge de transfert, le stockage à long terme peut être déplacé vers un appareil séparé, de sorte que la passerelle ne conserve qu'une mise en mémoire tampon à court terme et que les deux parties de capacité soient calculées séparément lors de l'achat.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Manuel FriendlyELEC NanoPi R4S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R4S)
- [Indicateur de pression du noyau Linux PSI](https://docs.kernel.org/accounting/psi.html)

## Questions connexes

- [Compilations de plus en plus lentes sur Rockchip : température, mémoire ou stockage ?](/fr/articles/rockchip-build-slowdown-thermal-io/)
- [Pourquoi SQM peut stabiliser les appels sur FriendlyWrt malgré un débit maximal plus faible](/fr/articles/friendlywrt-sqm-loaded-latency/)
