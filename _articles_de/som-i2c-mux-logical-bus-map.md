---
title: An welchem I²C-Bus hängt der Sensor? Einen Multiplexer in sysfs verfolgen
description: Die physische Abzweigung auf dem SoM-Träger über channel und mux_device bestimmen.
excerpt: Die physische Abzweigung auf dem SoM-Träger über channel und mux_device bestimmen.
translation_key: som-i2c-mux-logical-bus-map
slug: som-i2c-mux-logical-bus-map
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- sysfs
- SoM
image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp
social_image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map-share.webp
social_image_alt: Elternadapter, Multiplexer bei 0x71 und logischer Adapter hinter Kanal 1
---

Zwei Sensoren können auf getrennten Mux-Kanälen dieselbe Adresse verwenden. Linux zeigt die Zweige als logische Adapter. Nach einem Imagewechsel können sich deren Nummern ändern.

## Mit dem Elternbus beginnen

7-0071 bezeichnet im Beispiel Adresse 0x71 an Adapter 7. Zeigt der Link channel-1 auf i2c-73, hat dieser Kernel Kanal 1 den Adapter 73 zugewiesen. Die tatsächlichen Nummern vom eigenen System übernehmen.

```bash
cd /sys/bus/i2c/devices
readlink -f 7-0071/channel-1
readlink -f i2c-73/mux_device
ls -d 73-0048
```

![Elternadapter, Multiplexer bei 0x71 und logischer Adapter hinter Kanal 1](/assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp)

## Den Rückweg prüfen

mux_device am Kindadapter sollte auf denselben Multiplexer zeigen. Anschließend nach registrierten Geräten wie 73-0048 suchen. Fehlt das Verzeichnis, kann auch die Beschreibung des Geräts fehlen.

Eine dauerhafte Angabe lautet etwa „Stecker Jx → Mux 0x71, Kanal 1 → Gerät 0x48“. Selbst bei einer neuen Nummer i2c-82 bleibt der Pfad auffindbar. Für Jx das Schaltplankennzeichen einsetzen.

## Die Verdrahtung festhalten

Platinenrevision, Controller, Mux-Adresse, Kanal, Steckverbinder und Sensoradresse dokumentieren. Auf demselben elektrischen Segment kollidieren zwei Geräte mit Adresse 0x48 weiterhin. Bei aktivem Treiber zuerst die Topologie lesen und manuelles Umschalten vermeiden.

## Technische Quellen und weiterführende Lektüre

- [Linux kernel · I²C Sysfs](https://docs.kernel.org/i2c/i2c-sysfs.html)
- [Rockchip I2C: Controller-Ablauf, Timing, DTS und NACK-/Timeout-Fehlersuche](/de/articles/071-rockchip-i2c/)
