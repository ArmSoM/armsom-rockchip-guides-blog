---
title: Le RK3576 répond sur UART après l’arrêt. Pourquoi reste-t-il en veille ?
description: Sur un projet Sige5 ou CM5, identifiez le récepteur. Le micrologiciel du MCU peut répondre à une demande d’état pendant que le processeur principal reste en veille.
excerpt: Sur un projet Sige5 ou CM5, identifiez le récepteur. Le micrologiciel du MCU peut répondre à une demande d’état pendant que le processeur principal reste en veille.
translation_key: rk3576-uboot-uart-wakeup-ack
slug: rk3576-uboot-uart-wakeup-ack
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: linux
products:
- Sige5
- CM5
tags:
- RK3576
- U-Boot
- UART
image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image_alt: Examinez séparément réception, réponse et réveil.
---

## Identifier le mode d’attente

Enregistrez un démarrage à froid. Distinguez une coupure complète, une attente dans U-Boot et une suspension Linux. L’exemple RK3576 pour Linux 6.1 ou Android 14 requiert des adaptations coordonnées du MCU, de BL31 et d’U-Boot. Vérifiez la branche du BSP et ses correctifs.

## Suivre l’alimentation du récepteur

Suivez les broches choisies pour UART0 ou UART1 jusqu’au connecteur. Vérifiez leur alimentation en veille. La référence maintient PMUIO pour GPIO0. Vérifiez aussi `SYS_SRAM` sur `VDD_LOGIC_S0` et l’horloge de 24 MHz associée à `OSC_1V8`. Une console fonctionnelle ne valide que le régime normal.

```bash
grep -nEi 'MCU Version|cmdsize|acksize|wakeup\?|mmc' boot-uart.log
```

```text
index:0   cmdsize:10   acksize:8    wakeup? no
index:1   cmdsize:8    acksize:10   wakeup? yes
```

![Examinez séparément réception, réponse et réveil.](/assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp)

*Examinez séparément réception, réponse et réveil.*

## Comparer deux commandes

Sur le même port au même débit, envoyez une requête d’état définie puis une trame de réveil. Rapprochez `cmdsize`, `acksize` et `wakeup?` de chaque index. Une réponse avec no confirme que les deux actions se règlent séparément. Cherchez yes pour le réveil puis le journal de démarrage.

La deuxième règle attend huit octets. Un terminal ajoutant CR et LF à huit caractères ASCII en émet dix. Examinez la fin en hexadécimal. La liste au démarrage confirme la configuration. Vérifiez la réception avec la réponse et les messages suivants.

**La règle correspond mais l’eMMC bloque ?**

Conservez la première erreur de lecture. Contrôlez l’alimentation du stockage à la reprise et `RKPM_SLP_FROM_UBOOT` pour le mode choisi.

## Documentation et articles associés

- Rockchip Developer Guide U-Boot Wakeup V1.0.3 · RK-KF-YF-E07 · p. 2–5, 10–11, 16–17
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [Suspendre du système RK3576 : Modes d'alimentation, DTS et réveil](/fr/articles/153-rockchip-rk3576-suspend/)
