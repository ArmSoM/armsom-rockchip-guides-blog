---
title: GPIO meldet Eins und das Gerät bleibt im Reset. Passt das zusammen?
description: Den logischen Linux-Wert dem Messpunkt RESET_N auf der Trägerplatine zuordnen.
excerpt: Den logischen Linux-Wert dem Messpunkt RESET_N auf der Trägerplatine zuordnen.
translation_key: som-gpio-active-low-reset-polarity
slug: som-gpio-active-low-reset-polarity
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- GPIO
- SoM
- RESET_N
image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image_alt: Pegel bei aktivem und freigegebenem Low-aktivem Reset
---

## Die Herkunft des Werts klären

Bei der Deskriptor-API bedeutet Eins, dass das Signal aktiv ist. Bei aktiv niedrigem Reset zieht die Anforderung des Treibers den GPIO auf Low. Spannung am Oszilloskop, Rohpegel und logischer Wert beschreiben unterschiedliche Ebenen.

## Dem Netz über die Platine folgen

SoC-Pad, Inverter oder Pegelwandler und Resetanschluss markieren. Die Polarität im Gerätebaum der konkreten Revision prüfen. Bei unterschiedlichen Pegeln an beiden Enden die Zwischenschaltung untersuchen. Eine freigegebene Open-Drain-Leitung braucht ihre Pull-up-Versorgung.

```bash
gpioinfo --version
gpioinfo --help
gpioinfo
```

![Pegel bei aktivem und freigegebenem Low-aktivem Reset](/assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp)

## Einen normalen Start beobachten

Mit gpioinfo Leitung und Verbraucher ermitteln. Beim Start Aktivierung und Freigabe am Baustein messen. Bei später Freigabe Pull-up und Einschaltfolge prüfen. Die belegte Leitung während der Messung ihrem Treiber überlassen.

Bei einem Open-Drain-Reset kann der Pull-up an der 1,8-V-Versorgung des Peripheriebausteins liegen. Gibt der GPIO die Leitung vor dem Hochlaufen dieser Versorgung frei, kann der Messpunkt noch nahe null Volt liegen. Beide Signale gleichzeitig erfassen.

## Quellen und weiterführende Lektüre

- [Linux · GPIO Descriptor Consumer Interface](https://docs.kernel.org/driver-api/gpio/consumer.html)
- [libgpiod · gpioinfo](https://libgpiod.readthedocs.io/en/v2.3.1/gpioinfo.html)
- [Rockchip GPIO: Entwickleranleitung für Kernel, U-Boot, Fehlersuche, Suspend und Interrupts](/de/articles/068-rockchip-gpio/)
