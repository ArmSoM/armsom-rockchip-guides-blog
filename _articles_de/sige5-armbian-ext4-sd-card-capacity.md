---
title: Größere microSD im Sige5, aber Armbian zeigt weiterhin nur 8 GiB
description: Vergleichen Sie Karte, Root-Partition und ext4 der Reihe nach. Der erste deutliche Größensprung zeigt, wo Sie weiterprüfen sollten.
excerpt: Vergleichen Sie Karte, Root-Partition und ext4 der Reihe nach. Der erste deutliche Größensprung zeigt, wo Sie weiterprüfen sollten.
translation_key: sige5-armbian-ext4-sd-card-capacity
slug: sige5-armbian-ext4-sd-card-capacity
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige5
tags:
- Sige5
- Armbian
- ext4
image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image_alt: Der größte Unterschied liegt im Beispiel zwischen Karte und Partition. Die Werte sind gerundet.
---

## Zuerst das richtige Laufwerk ermitteln

Prüfen Sie auf dem Sige5 mit `findmnt` die Quelle des Wurzelverzeichnisses. Steht dort NVMe, beziehen sich die Werte von df auf ein anderes Laufwerk. Das Beispiel setzt ext4 direkt auf einer Partition voraus. LVM oder Verschlüsselung als weitere Ebenen aufnehmen.

## Drei Größen vergleichen

Bei 59,5 GiB Kartenkapazität, 8 GiB Partition und 7,8 GiB Dateisystem liegt der Großteil außerhalb der Partition. Prüfen Sie, ob direkt dahinter Platz frei ist. Bei 58 GiB Partition und weiterhin 7,8 GiB ext4 ist dagegen die Erweiterung des Dateisystems zu prüfen.

Vergleichen Sie dieselben Einheiten. Nominell 64 GB entsprechen ungefähr 59,6 GiB. Damit lässt sich eine 8-GiB-Partition nicht erklären. Vergleichen Sie SIZE in `lsblk` mit der Gesamtgröße in df, jeweils in Bytes.

![Der größte Unterschied liegt im Beispiel zwischen Karte und Partition. Die Werte sind gerundet.](/assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp)

*Der größte Unterschied liegt im Beispiel zwischen Karte und Partition. Die Werte sind gerundet.*

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -b -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
df -B1 -T /
```

## Vor dem Ändern Grenzen sichern

Daten sichern und Startsektor, Endsektor sowie Mount-Quelle notieren. `resize2fs` ändert nur das Dateisystem. Eine Erweiterung bis zum Kartenende könnte eine Recovery-Partition überschreiben. Das vorgesehene Verfahren des Images nutzen und erneut messen.

**Warum ist Avail viel kleiner als Size?**

Prüfen Sie Used und die reservierten Blöcke. Für die Erweiterung zählen die Gesamtgrößen. Anwendungsdaten und Protokolle verändern den freien Platz.

## Quellen und weiterführende Artikel

- [ArmSoM Sige5 · Produktseite](https://www.armsom.org/sige5) · [Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [Wo liegt das laufende Armbian-System auf dem ArmSoM Sige5?](/de/articles/sige5-identify-root-filesystem/)
- [Linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
- [e2fsprogs · resize2fs](https://manpages.debian.org/trixie/e2fsprogs/resize2fs.8.en.html)
