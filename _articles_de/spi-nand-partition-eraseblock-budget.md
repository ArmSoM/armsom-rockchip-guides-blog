---
title: Passt ein 15,5-MiB-Image in eine SPI-NAND-Partition mit 16 MiB?
description: Mit 128 KiB pro Löschblock und fünf Reserveblöcken bleiben im Rockchip-Beispiel 15,375 MiB. Für das Image fehlt ein Block.
excerpt: Mit 128 KiB pro Löschblock und fünf Reserveblöcken bleiben im Rockchip-Beispiel 15,375 MiB. Für das Image fehlt ein Block.
translation_key: spi-nand-partition-eraseblock-budget
slug: spi-nand-partition-eraseblock-budget
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM1
tags:
- SPI NAND
- MTD
- UBI
image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image_alt: Von 128 Blöcken bleiben 123 übrig. Das Image braucht 124.
---

## Löschgröße auslesen

Suchen Sie bei rohem SLC NAND oder SPI NAND mit MTD die Partition in `/proc/mtd`. Ersetzen Sie `mtd0` durch die passende Kennung. Das sysfs-Attribut `erasesize` zählt Bytes. Diese Rechnung gilt für das beschriebene NAND-Layout und lässt sich nicht direkt auf eMMC oder SPI NOR übertragen.

## In ganzen Blöcken rechnen

Der Leitfaden empfiehlt zunächst drei bis vier Reserveblöcke je Partition. Über 10 MB gelten vier plus ein Prozent der Blockzahl als Richtwert. Wir übernehmen fünf Reserveblöcke für 128 Blöcke aus dem Beispiel. Das Image belegt 124 Blöcke, zusammen also 129 vor dem Dateisystemaufwand.

```bash
cat /proc/mtd
cat /sys/class/mtd/mtd0/erasesize
```

![Von 128 Blöcken bleiben 123 übrig. Das Image braucht 124.](/assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp)

*Von 128 Blöcken bleiben 123 übrig. Das Image braucht 124.*

## Chipende prüfen

Die letzten vier physischen Blöcke des gesamten Chips enthalten die globale Tabelle defekter Blöcke. Die letzte Nutzerpartition endet davor. Richten Sie Partitionsanfänge an Löschblöcken aus und planen Sie Wachstum ein. Bei UBI zählen die nutzbaren logischen Blöcke.

Prüfen Sie bei einem CM1-Projekt zuerst, ob rohes NAND verwendet wird. Bei 256 statt 128 KiB bleiben nur 64 Blöcke in der Partition. Berechnen Sie die Reserve neu.

**Genügt ein erfolgreich beschriebenes Muster?**

Prüfen Sie unterschiedliche Verteilungen defekter Blöcke sowie die größten Update- und Wiederherstellungsimages vor der Serienfreigabe.

## Quellen und weiterführende Artikel

- Rockchip · Linux Flash Open Source Solution V3.22.0 · RK-KF-YF-314 · S. 17
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 Hardwaredokumentation](https://docs.armsom.org/armsom-cm1)
- [Bei SPI-NAND steigt corrected_bits. Muss der Flash getauscht werden?](/de/articles/spi-nand-mtd-ecc-counter-deltas/)
- [Linux · UBI](https://docs.kernel.org/filesystems/ubifs.html)
