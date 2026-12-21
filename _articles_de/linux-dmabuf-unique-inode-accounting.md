---
title: Wie groß sind die exportierten DMA-BUFs? Unter Linux eindeutige Inodes zählen
description: Die logische Größe gemeinsam genutzter Kamera- und Anzeigepuffer ermitteln.
excerpt: Die logische Größe gemeinsam genutzter Kamera- und Anzeigepuffer ermitteln.
translation_key: linux-dmabuf-unique-inode-accounting
slug: linux-dmabuf-unique-inode-accounting
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Linux
- DMA-BUF
- inode
image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp
social_image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting-share.webp
social_image_alt: Zwei Referenzen auf 4 MiB plus ein Objekt mit 2 MiB ergeben eindeutig 6 MiB
---

Kamera und Anzeige können auf dasselbe Objekt verweisen. Werden Größen pro Dateideskriptor addiert, wächst die Summe künstlich. Beobachtungszeitpunkt festlegen und jedes sichtbare Objekt einmal zählen.

## Die Kernelsicht prüfen

Mit CONFIG_DMABUF_SYSFS_STATS kann unter /sys/kernel/dmabuf/buffers ein Verzeichnis je Inode erscheinen. Größe und exporter_name auslesen. Bei fehlendem Zugriff Kernelkonfiguration und Rechte prüfen; ein fehlendes Verzeichnis liefert keinen Messwert.

```bash
root=/sys/kernel/dmabuf/buffers
for obj in "$root"/*; do
  [ -r "$obj/size" ] || continue
  bytes=$(cat "$obj/size") || continue
  exporter=$(cat "$obj/exporter_name") || continue
  printf '%s\t%s\t%s\n' "${obj##*/}" "$bytes" "$exporter"
done
```

![Zwei Referenzen auf 4 MiB plus ein Objekt mit 2 MiB ergeben eindeutig 6 MiB](/assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp)

## Drei Referenzen nachrechnen

Zwei Prozesse halten Inode 410 mit 4 MiB, ein weiterer Puffer mit Inode 411 ist 2 MiB groß. Nach Referenzen wären das 10 MiB, nach eindeutigen Objekten 6 MiB. Inodenummern nur innerhalb der jeweiligen Stichprobe zuordnen.

Der Exporteur gruppiert Objekte nach Herkunft und identifiziert nicht alle Nutzer. Exportiert eine Kamera acht Objekte und importiert die Anzeige drei davon, dürfen die beiden Ansichten unterschiedliche Anzahlen zeigen.

## Betriebsphasen vergleichen

Vor, während und nach der Aufnahme je Exporteur summieren. Puffer können beim Lesen verschwinden, die Erfassung ist daher keine atomare Momentaufnahme. Die logische Gesamtsumme ist von residentem Speicher, privatem Prozessspeicher und freiem CMA-Speicher zu unterscheiden.

## Technische Quellen und weiterführende Lektüre

- [Linux kernel · DMA-BUF statistics](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux kernel · procfs](https://docs.kernel.org/filesystems/proc.html)
- [Rockchip Linux DMA-BUF: Speicherlecks, IOVA und Spitzenbelegung untersuchen](/de/articles/084-rockchip-linux-dmabuf/)
