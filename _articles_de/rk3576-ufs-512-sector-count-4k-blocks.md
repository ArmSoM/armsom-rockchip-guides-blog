---
title: Achtfache UFS-Kapazität auf RK3576? Sektoren am Beispiel YMUS9B2TE3A2C1
description: Lesen Sie auf einer eigenen Platine zuerst mit blockdev --getsize64 die Bytezahl der logischen Einheit aus. Wer --getsz mit 4096 multipliziert, kann um Faktor acht danebenliegen.
excerpt: Lesen Sie auf einer eigenen Platine zuerst mit blockdev --getsize64 die Bytezahl der logischen Einheit aus. Wer --getsz mit 4096 multipliziert, kann um Faktor acht danebenliegen.
translation_key: rk3576-ufs-512-sector-count-4k-blocks
slug: rk3576-ufs-512-sector-count-4k-blocks
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products: []
tags:
- RK3576
- UFS
- YMUS9B2TE3A2C1
image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image_alt: Beide Zählweisen ergeben dieselbe Bytezahl.
---

## Bauteil und Gerät zuordnen

Rockchip führt dieses Bauteil mit 256 GB. Prüfen Sie die Bestückungsliste und bestimmen Sie die Benutzer-LUN anhand von Bootprotokoll und SCSI-Adresse. Der tatsächliche Speicher eines Serienboards ergibt sich aus dessen eigener Bestückung.

## Zwei Zählweisen unterscheiden

Liefert `--getsz` den Wert 500.000.000 und `--getss` den Wert 4096, zählt der erste Wert Einheiten zu 512 Byte. Der zweite nennt die logische Sektorgröße. Das ergibt 256.000.000.000 Byte, rund 238,42 GiB oder 62.500.000 logische Blöcke zu 4 KiB.

![Beide Zählweisen ergeben dieselbe Bytezahl.](/assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp)

*Beide Zählweisen ergeben dieselbe Bytezahl.*

## Bytezahl ins Prüfprotokoll übernehmen

Geben Sie den Pfad der gesamten geprüften LUN ein. Vergleichen Sie `--getsz` × 512 mit `--getsize64`. Halten Sie Partition, Dateisystem und freien Platz getrennt fest.

```bash
lsblk -b -o NAME,TYPE,HCTL,SIZE,LOG-SEC,MODEL
read -r -p 'LUN path: ' dev
sudo blockdev --getsz "$dev"
sudo blockdev --getss "$dev"
sudo blockdev --getsize64 "$dev"
```

Ergänzen Sie die Abnahme um eine Gegenprobe. Teilen Sie die Bytezahl durch die logische Sektorgröße. Multiplizieren Sie diese Blockanzahl zurück. Bei einem Fehler um genau Faktor acht prüfen Sie zuerst die Einheiten der Tabellenformel.

**Muss ein 256-GB-Bauteil genau diesen Wert liefern?**

Die Grafik nutzt runde Beispielzahlen. Benutzerbereich, weitere LUNs und Reserven hängen von der Konfiguration der Charge ab.

## Quellen und weiterführende Artikel

- [YMUS9B2TE3A2C1 und YMUS9B4TF2D1C1 am RK3576: Welche Versorgung braucht jeder UFS-Baustein?](/de/articles/rk3576-ymtc-ufs-power-rails/)
- [Rockchip UFS-Freigabeliste: Bausteinauswahl für RK3576](/de/articles/030-rockchip-ufs-avl/)
- [util-linux · blockdev](https://manpages.debian.org/trixie/util-linux/blockdev.8.en.html)
- [util-linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
