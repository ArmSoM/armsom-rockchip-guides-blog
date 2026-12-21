---
title: Wie lange hält eine eMMC? EXT_CSD-Lebensdauer und PRE_EOL_INFO lesen
description: Zwei Verschleißbereiche und den Reserveblockstatus gemeinsam dokumentieren.
excerpt: Zwei Verschleißbereiche und den Reserveblockstatus gemeinsam dokumentieren.
translation_key: emmc-ext-csd-life-estimate-bands
slug: emmc-ext-csd-life-estimate-bands
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- eMMC
- EXT_CSD
- PRE_EOL_INFO
image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image_alt: Getrennte Lebensdauerbereiche für Typ A und B neben dem Reserveblockstatus
---

## Den richtigen Speicher bestimmen

Zuerst lsblk lesen, danach Typ und CID in sysfs prüfen. EXT_CSD am gesamten MMC-Gerät auslesen. Auch eine microSD kann mmcblk0 heißen. Das Beispiel liest vorhandene Felder ohne Konfigurationsänderung.

## Bereiche statt genauer Prozentwerte lesen

Unterstützte Geräte melden Schätzwerte für Typ A und B. 0x01 entspricht 0–10 % geschätzter verbrauchter Lebensdauer, 0x02 entspricht 10–20 %. Null bedeutet undefiniert. Die Zuordnung der Speichertypen im Datenblatt prüfen. Summe oder Mittelwert ergeben keine Restlebensdauer.

```bash
lsblk -o NAME,TYPE,SIZE,MODEL
cat /sys/block/mmcblk0/device/type
cat /sys/block/mmcblk0/device/cid
sudo mmc extcsd read /dev/mmcblk0 | grep -Ei 'life.*time|pre.?eol'
```

![Getrennte Lebensdauerbereiche für Typ A und B neben dem Reserveblockstatus](/assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp)

## Den Befund dokumentieren

Bei A=0x02, B=0x01 und PRE_EOL_INFO=0x01 beide Bereiche und den normalen Reserveblockstatus notieren. Die Stufen normal, Warnung und dringend betreffen den Blockvorrat. Messungen derselben CID zusammen mit Lastprofil, E/A-Fehlern und Sicherungen verfolgen. Ein Bereichswechsel liefert keinen Austauschtermin.

Melden zwei Messungen im Monatsabstand beide A=0x02, liegen sie im selben Intervall. Darin kann der Verschleiß zugenommen haben. Datum, CID, A, B, PRE_EOL und Arbeitslast gemeinsam festhalten, um spätere Sprünge einordnen zu können.

## Quellen und weiterführende Lektüre

- [Linux mmc-utils · EXT_CSD](https://kernel.googlesource.com/pub/scm/utils/mmc/mmc-utils/+/c6692d5f9bf1ab6fbf5694a0b61477621cc4d016/mmc_cmds.c)
- [Tägliche eMMC-Schreiblast durch Protokolle auf Rockchip-Terminals abschätzen](/de/articles/rockchip-emmc-log-write-budget/)
