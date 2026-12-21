---
title: Bei SPI-NAND steigt corrected_bits. Muss der Flash getauscht werden?
description: Drei Zähler derselben MTD-Partition helfen bei der Linux-Prüfung eines Bausteins der W25N-Familie.
excerpt: Drei Zähler derselben MTD-Partition helfen bei der Linux-Prüfung eines Bausteins der W25N-Familie.
translation_key: spi-nand-mtd-ecc-counter-deltas
slug: spi-nand-mtd-ecc-counter-deltas
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SPI NAND
- ECC
- MTD
image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image_alt: Im MTD-Messfenster steigt nur die Zahl korrigierter Bits, und zwar um sechs.
---

## Den Geltungsbereich bestimmen

Den Partitionsnamen in /proc/mtd mit name und type von mtdX abgleichen. Ein benachbarter Eintrag kann eine andere Partition oder einen anderen Chip betreffen. corrected_bits zählt korrigierte Bits, ecc_failures unkorrigierbare ECC-Ereignisse und bad_blocks fehlerhafte Blöcke.

## Ein Lesefenster vergleichen

Innerhalb desselben Systemstarts Partition, gelesenen Bereich, Datenmenge und beide Zeitpunkte festhalten. Steigt corrected_bits von 17 auf 23, während ecc_failures null und bad_blocks zwei bleibt, wurden im Intervall sechs Bits korrigiert. Die zwei fehlerhaften Blöcke waren schon vor dem Lesevorgang erfasst.

![Im MTD-Messfenster steigt nur die Zahl korrigierter Bits, und zwar um sechs.](/assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp)

*Im MTD-Messfenster steigt nur die Zahl korrigierter Bits, und zwar um sechs.*

```bash
cat /proc/mtd
m=/sys/class/mtd/mtd0
for key in name type corrected_bits ecc_failures bad_blocks; do
  if [ -r "$m/$key" ]; then
    printf '%s: ' "$key"
    cat "$m/$key"
  fi
done
```

## Wann genauer prüfen?

Steigt der Fehlerzähler zusammen mit Lesefehlern der Anwendung, Adressen, Kernelprotokoll und Controllerkonfiguration sichern. Die ECC-Anforderungen des konkreten Bausteins abgleichen. Hintergrundzugriffe beeinflussen die Differenz. Aus der Summe korrigierter Bits allein lässt sich keine Restlebensdauer ableiten. Das Beispiel liest ausschließlich Statistikdateien.

Sechs korrigierte Bits können sich über mehrere Seiten, ECC-Schritte oder Lesezugriffe verteilen. Für den Abstand zur Korrekturgrenze eines einzelnen Schritts sind detailliertere Controllerdaten nötig.

**Bei zwei NAND-Bausteinen wurden je sechs weitere Bits korrigiert. Welcher ist gesünder?**

Die gelesene Datenmenge gehört zum Messwert. Hat Board A 16 MiB gelesen und B 128 MiB, liegen unterschiedliche Lasten vor. Lesebereich, Wiederholungen und ECC-Konfiguration angleichen. Dann die Zuwächse der korrigierten Bits und der unkorrigierbaren Fehler getrennt vergleichen.

## Quellen und weiterführende Lektüre

- [Linux · MTD sysfs ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-mtd)
- [Rockchip-Flash-Freigabeliste: SPI NOR, SPI NAND und SLC](/de/articles/028-rockchip-flash-avl/)
