---
title: 'Compilations de plus en plus lentes sur Rockchip : température, mémoire ou stockage ?'
description: La première compilation est rapide, mais elle ralentit au bout d'une demi-heure, ce qui n'est pas suffisant pour déterminer directement que le radiateur est trop petit.
excerpt: La première compilation est rapide, mais elle ralentit au bout d'une demi-heure, ce qui n'est pas suffisant pour déterminer directement que le radiateur est trop petit. La pression de la mémoire, l'échange et les files d'attente de stockage peuvent également étendre la même tâche. Les mesures doivent être enregistrées au fil du temps, permettant de mapper les changements de vitesse à la température, à la fréquence ou au temps d'attente.
translation_key: rockchip-build-slowdown-thermal-io
slug: rockchip-build-slowdown-thermal-io
lang: fr
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

La pression de la mémoire, l'échange et les files d'attente de stockage peuvent également étendre la même tâche. Les mesures doivent être enregistrées au fil du temps, permettant de mapper les changements de vitesse à la température, à la fréquence ou au temps d'attente.

## Répéter l'exécution dans la même zone de travail

Correction de la version du code, de la chaîne d'outils, de la concurrence et des cibles de build, en distinguant les builds complets et incrémentiels. Collectez le type et la température de la zone thermique, la fréquence du processeur, la mémoire disponible et les attentes d'E/S le long d'une chronologie. Suivez la tendance avec vmstat 1 et surveillez les échanges.

## Changer une variable en fonction du phénomène

Si l'augmentation de la température et la baisse de fréquence se produisent simultanément, le conduit d'air peut être amélioré puis remis en service. Si la fréquence est stable et que l'échange est évident, réduisez d'abord la concurrence. Si le processeur est souvent inactif et que la file d'attente du disque est trop longue, vérifiez le stockage. Changer un seul élément peut expliquer d’où vient la différence.

## Publier séparément le sprint et la course de fond

Signalez respectivement le premier cycle de démarrage à froid et plusieurs cycles après stabilisation thermique, en indiquant la température ambiante, le châssis, l'alimentation électrique et le nombre de tâches parallèles. Pour les nœuds de compilation qui s'exécutent tout au long de la journée, l'approvisionnement se préoccupe davantage du nombre de builds terminés par heure en régime permanent.

## Afficher les types de processeur, d'attente et de zone chaude pendant le chargement

~~~sh
vmstat 1 5
cat /sys/class/thermal/thermal_zone*/type
cat /sys/class/thermal/thermal_zone*/temp
~~~

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Interface de contrôle de température du noyau Linux](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)
- [Champ de statistiques d'E/S du noyau Linux](https://docs.kernel.org/admin-guide/iostats.html)

## Questions connexes

- [Base de données lente sur Radxa ROCK 5 : distinguer le ralentissement du SSD de celui du SoC](/fr/articles/radxa-rock5-nvme-thermal-placement/)
- [Tester la tenue thermique d’une passerelle FriendlyELEC sans ventilateur en armoire](/fr/articles/nanopi-fanless-cabinet-derating/)
