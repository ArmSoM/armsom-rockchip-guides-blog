---
title: 'GPIO Timing sur ArmSoM RK3576: La similitude 40-Pin n''est pas compatible en temps réel'
description: Valider la broche mux, la tension et la latence avant de remplacer un contrôleur Raspberry Pi par Sige5 ou CM5.
translation_key: 018-gpio-latency-rk3576
slug: gpio-latency-rk3576
date: 2026-10-14
author: Rédaction ArmSoM
category: interfaces
products:
- Sige5
- CM5
tags:
- GPIO
- RK3576
- Sige5
- CM5
- Linux en temps réel
keywords: Compatibilité ArmSoM GPIO, RK3576 40 broches, migration Raspberry Pi
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# GPIO Timing sur ArmSoM RK3576: La similitude 40-Pin n'est pas compatible en temps réel

![Validation du calendrier GPIO](/assets/018-gpio-realtime.svg)

Sige5 documente un en-tête de 40 broches compatible Raspberry Pi et CM5 expose des classes de signaux similaires à travers son support. -Compatible , il faut toujours vérifier la tension, les fonctions alternatives, les états des résistances de tirage, interrompre le routage et le timing.

## Valider un signal {#validate-one-signal}

```bash
gpioinfo
gpiomon --num-events=1000 gpiochip0 4
```

Utilisez un oscilloscope ou un analyseur logique pour la latence et le jitter. Une boucle GPIO n'est pas une garantie en temps réel ; utilisez des pilotes de noyau, PREEMPT_RT ou un périphérique dédié lorsque les délais sont importants.

## Frontière de migration {#migration-boundary}

Les superpositions Raspberry Pi et les numéros GPIO BCM ne correspondent pas directement aux noms Rockchip. Les outils Jetson GPIO sont également spécifiques à la plate-forme. Portez la conception électrique et l'arborescence des dispositifs, puis réexécutez les tests CEM et de synchronisation avec le support final et le faisceau de câbles.

## Références {#references}

- [Matériel Sige5](https://docs.armsom.org/armsom-sige5)
- [CM5 matériel](https://docs.armsom.org/armsom-cm5)
- [Documentation Linux GPIO](https://docs.kernel.org/driver-api/gpio/index.html)

## Vérifications avant publication {#pre-publication-check}

- [ ] Publiez des preuves de tension et de multiplexage de broches.
- [ ] Signalez la distribution de la gigue, pas un seul chiffre optimal.
- [ ] Identifiez où une minuterie matérielle ou un MCU est requis.
