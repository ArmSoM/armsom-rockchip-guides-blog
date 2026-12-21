---
title: Sige7-NAS. Warum belegt ein identisches Abbild 6 GiB mehr?
description: Zwei Abbilder auf einem ArmSoM Sige7 können beim Lesen dieselben Bytes liefern und unterschiedlich viel Speicher belegen. Vergleichen Sie Dateilänge und belegten Platz mit GNU du.
excerpt: Zwei Abbilder auf einem ArmSoM Sige7 können beim Lesen dieselben Bytes liefern und unterschiedlich viel Speicher belegen. Vergleichen Sie Dateilänge und belegten Platz mit GNU du.
translation_key: sige7-nas-sparse-image-copy-space
slug: sige7-nas-sparse-image-copy-space
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- Sige7
- NAS
- Linux
image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image_alt: Beide Abbilder sind 8 GiB lang. Die Kopie belegt 6 GiB mehr.
---

## Einen festen Stand wählen

Pausieren Sie Schreibzugriffe oder nutzen Sie einen konsistenten Snapshot. Das Beispiel vergleicht `disk.img` und `/mnt/backup/disk.img`. Netzwerkfreigaben können Blockzahlen umrechnen. Messen Sie möglichst auch direkt auf dem Dateisystem des NAS.

## 8 GiB und 2 GiB einordnen

Lücken einer dünn belegten Datei liefern beim Lesen Nullen und benötigen meist keine Datenblöcke. Ein 8 GiB langes Abbild belegt beispielsweise 2 GiB. Schreibt das Kopierprogramm jede Lücke als Nullen, kann das Ziel volle 8 GiB belegen. Die SHA-256-Prüfsumme bleibt dabei gleich.

![Beide Abbilder sind 8 GiB lang. Die Kopie belegt 6 GiB mehr.](/assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp)

*Beide Abbilder sind 8 GiB lang. Die Kopie belegt 6 GiB mehr.*

```bash
du -B1 --apparent-size -- disk.img /mnt/backup/disk.img
du -B1 -- disk.img /mnt/backup/disk.img
sha256sum -- disk.img /mnt/backup/disk.img
```

## Ein Abbild zur Probe kopieren

Unterstützt das Ziel Lücken, testen Sie GNU `cp --sparse=always` mit einem neuen Dateinamen. Prüfen Sie erneut beide Größen und Prüfsummen. Stellen Sie vor dem Umzug ein Abbild isoliert wieder her und prüfen Sie Partitionstabelle und wichtige Dateien.

Planen Sie für den ersten Versuch Platz für das komplette Abbild ein. Sind am Ziel nur 5 GiB frei, kann die Kopie eines 8-GiB-Abbilds trotz 2 GiB Belegung an der Quelle scheitern.

**Erklären Lücken die gesamte Differenz?**

Auch Kompression, gemeinsam genutzte Blöcke und Blockgrößen wirken sich aus. Ein einzelner du-Wert sagt nicht voraus, wie viel Platz das Löschen eines Snapshots freigibt.

## Quellen und weiterführende Artikel

- [ArmSoM Sige7 · Produktseite](https://www.armsom.org/sige7) · [Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [Anwenderprojekt ArmSoMNAS: ein modularer mobiler NAS mit Sige7](/de/articles/armsomnas-sige7-portable-nas/)
- [GNU coreutils · du](https://manpages.debian.org/trixie/coreutils/du.1.en.html)
- [GNU coreutils · cp](https://manpages.debian.org/trixie/coreutils/cp.1.en.html)
