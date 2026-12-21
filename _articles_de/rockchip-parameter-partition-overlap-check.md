---
title: Rockchip-Partition vergrößern und 2 MiB Überlappung in parameter.txt erkennen
description: Ein CM5-Image benötigt 6 statt 4 MiB für boot. Vor dem Verpacken lässt sich berechnen, wo der zusätzliche Platz liegt.
excerpt: Ein CM5-Image benötigt 6 statt 4 MiB für boot. Vor dem Verpacken lässt sich berechnen, wo der zusätzliche Platz liegt.
translation_key: rockchip-parameter-partition-overlap-check
slug: rockchip-parameter-partition-overlap-check
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- GPT
- parameter.txt
- eMMC
image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image_alt: Ab 20 MiB belegt die erweiterte Partition 2 MiB der Folgepartition.
---

## Beide Seiten des @ lesen

Bei 0x2000@0x8000(boot) steht die Länge vor dem Start. In diesem Format umfasst ein Sektor 512 Byte. Die alte Partition beginnt bei 16 MiB und endet unmittelbar vor 20 MiB. Im Beispiel beginnt die nächste bei 0xA000 und reicht über die neue Grenze hinaus.

## Die obere Grenze ausschließen

Mit 0x3000 Sektoren liegt das exklusive Ende bei 0xB000. Der letzte belegte Sektor ist 0xAFFF. Von 0xA000 bis einschließlich 0xAFFF überlappen sich 4096 Sektoren. Die Rechnung prüft die Grenze ohne Schreibzugriff.

```python
size, start, next_start = 0x3000, 0x8000, 0xA000
end = start + size
overlap = max(0, end - next_start)
print(hex(end), overlap * 512 // (1024**2))
# 0xb000 2
```

![Ab 20 MiB belegt die erweiterte Partition 2 MiB der Folgepartition.](/assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp)

*Ab 20 MiB belegt die erweiterte Partition 2 MiB der Folgepartition.*

## Das fertige Image prüfen

Namen, Startwerte und Größen in der GPT vergleichen. Auf der Platine `lsblk -b -o NAME,START,SIZE,PARTLABEL` verwenden und die Einheiten je Spalte prüfen. Folgepartitionen, Ausrichtung, Kapazität und Updateverfahren berücksichtigen. Daten und Wiederherstellungsimage sichern.

Zur Grenzprüfung `next_start` in der Rechnung auf 0xB000 setzen. Die Überlappung muss null sein. Datenmigration und Platz am Datenträgerende getrennt prüfen.

**Jede Adresse mit 512 multiplizieren?**

Nur bei entsprechend definierten Sektoren. Ältere Layouts können zusätzliche Versätze enthalten. Andere Werkzeuge liefern Bytewerte. Die Beispieladressen eignen sich nicht zum Flashen.

## Quellen und weiterführende Artikel

- Rockchip · Partition Layout V1.5.1 · RK-SM-YF-015 · S. 7–8
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [Rockchip-Partitionen: vollständiger Leitfaden zu Parameter, GPT, CMDLINE und Flash-Adressen](/de/articles/146-rockchip-partition/)
- [Linux · lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html)
