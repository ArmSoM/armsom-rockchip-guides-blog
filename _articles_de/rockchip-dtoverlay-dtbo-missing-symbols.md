---
title: Rockchip-DTBO lässt sich nicht anwenden. Welches Label fehlt?
description: Kopieren Sie bei der dtoverlay-Migration auf ein Sige5 den tatsächlich geladenen DTB und das DTBO in ein Arbeitsverzeichnis. Prüfen Sie dort die Verweise vor dem Zusammenführen.
excerpt: Kopieren Sie bei der dtoverlay-Migration auf ein Sige5 den tatsächlich geladenen DTB und das DTBO in ein Arbeitsverzeichnis. Prüfen Sie dort die Verweise vor dem Zusammenführen.
translation_key: rockchip-dtoverlay-dtbo-missing-symbols
slug: rockchip-dtoverlay-dtbo-missing-symbols
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
tags:
- dtoverlay
- DTBO
- Rockchip
image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image_alt: Die Basis oder ein früheres Overlay muss i2c3 bereitstellen.
---

## Anforderungen des Overlays lesen

Verweist das Gerät auf `&i2c3`, steht der externe Verweis meist unter `/__fixups__`. Lassen Sie die Eigenschaftsnamen mit `fdtget` ausgeben. Bei `target-path` ohne externe Verweise darf dieser Knoten fehlen.

## Exporte der Basis prüfen

Suchen Sie unter `/__symbols__` nach `i2c3`. Ist nur `i2c2` vorhanden, zuerst Schaltplan, Pins und Platinenrevision abgleichen. Bei Label-Verweisen zusätzlich prüfen, ob `dtc -@` die Symbole der Basis erzeugt hat.

![Die Basis oder ein früheres Overlay muss i2c3 bereitstellen.](/assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp)

*Die Basis oder ein früheres Overlay muss i2c3 bereitstellen.*

## Ladereihenfolge mit Kopien nachstellen

Auf dem Rechner mit dtc die Dateinamen anpassen. Mehrere Overlays in Bootreihenfolge an `fdtoverlay` übergeben. Ein früheres Overlay kann ein später benötigtes Label liefern. Anschließend Knotenpfad, status und Pinbelegung im Ergebnis prüfen.

```bash
fdtget -p add.dtbo /__fixups__
fdtget -p base.dtb /__symbols__
fdtget -t s base.dtb /__symbols__ i2c3
out=$(mktemp -d) &&
  fdtoverlay -i base.dtb -o "$out/merged.dtb" add.dtbo &&
  dtc -I dtb -O dts "$out/merged.dtb" > "$out/merged.dts" &&
  printf '%s\n' "$out/merged.dts"
```

Funktioniert das zweite Overlay nur nach dem ersten, nutzen Sie das erste Zwischenergebnis als Basis und lesen Sie dessen Symbole. Aus der Differenz beider Listen ergeben sich die vom ersten Overlay bereitgestellten Labels.

**Das Zusammenführen klappt, das Gerät fehlt weiter?**

Vergleichen Sie den laufenden Baum mit der Kopie. Bei gleichen Knoten sind Treiberzuordnung und Probe-Meldungen die nächsten Prüfstellen.

## Quellen und weiterführende Artikel

- [ArmSoM Sige5 · Produktseite](https://www.armsom.org/sige5) · [Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [Overlays aus der config.txt des Raspberry Pi auf Rockchip Linux übertragen](/de/articles/pi-config-txt-to-rockchip-overlays/)
- [Linux · Overlay notes](https://docs.kernel.org/devicetree/overlay-notes.html)
- [Linux · Dynamic resolver](https://docs.kernel.org/devicetree/dynamic-resolution-notes.html)
- [dtc · fdtoverlay](https://github.com/dgibson/dtc/blob/main/fdtoverlay.c)
