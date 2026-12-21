---
title: 'BT.656: Bei Bewegung springt das Bild zurück. Die Feldreihenfolge mit V4L2 prüfen'
description: Zeilenlage, Aufnahmezeit und Speicheranordnung eines Halbbilds auseinanderhalten.
excerpt: Zeilenlage, Aufnahmezeit und Speicheranordnung eines Halbbilds auseinanderhalten.
translation_key: bt656-interlaced-field-order-capture
slug: bt656-interlaced-field-order-capture
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- BT.656
- V4L2
- interlaced
image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp
social_image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture-share.webp
social_image_alt: Positionen einer bewegten Markierung bei richtiger und vertauschter zeitlicher Paarung
---

Ein ruhendes Testbild kann bei beiden Feldreihenfolgen korrekt wirken. Eine gleichförmige Bewegung macht eine falsche zeitliche Zuordnung sichtbar.

## Den Pufferinhalt bestimmen

Aktives Format und field-Wert lesen. Bei ALTERNATE enthält jeder Puffer ein Halbbild; das Feldkennzeichen beim Abholen prüfen. INTERLACED verschachtelt üblicherweise beide Zeilengruppen in einem Puffer. TB- und BT-Varianten geben die zeitliche Reihenfolge ausdrücklich an.

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --get-fmt-video
```

![Positionen einer bewegten Markierung bei richtiger und vertauschter zeitlicher Paarung](/assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp)

## Mit einer Bewegung prüfen

Bei festem Eingangssignal eine Markierung gleichmäßig nach rechts bewegen. Sequenznummern und Zeitstempel speichern, Halbbilder trennen und je Halbbild die horizontale Position notieren. Wechselt sie regelmäßig vor und zurück, beide möglichen Reihenfolgen vergleichen.

Liegen die Positionen für sechs Felder bei 0, 1, 2, 3, 4, 5, ergeben vertauschte Paare 1, 0, 3, 2, 5, 4. Dies ist Kurve B in der Abbildung; die Zahlen sind illustrative relative Koordinaten.

## Andere Ursachen ausschließen

Oberes und unteres Feld bezeichnen die Zeilenlage. Welches älter ist, hängt von Norm und Feldtyp ab. Kammstrukturen entstehen auch beim Verweben zweier Aufnahmezeitpunkte. Fehlende Halbbilder, doppelte Bilder und Deinterlacing im Player prüfen.

## Technische Quellen und weiterführende Lektüre

- [Linux V4L2 · Field Order](https://docs.kernel.org/userspace-api/media/v4l/field-order.html)
- [Rockchip BT.656 / BT.1120 TX: Timing, Pinzuordnung und Linux-Anzeigekonfiguration](/de/articles/039-rockchip-bt656-bt1120/)
