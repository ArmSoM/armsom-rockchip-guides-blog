---
title: "Linux vom RK3588 auf den RK3668 umstellen – die ersten Tests"
description: "Prüfen Sie die Binärdateien Ihrer Anwendung auf der vorhandenen Platine. Zeichnen Sie den Kamerabetrieb auf und sichern Sie Vergleichswerte für die ersten RK3668-Muster."
excerpt: "Prüfen Sie die Binärdateien Ihrer Anwendung auf der vorhandenen Platine. Zeichnen Sie den Kamerabetrieb auf und sichern Sie Vergleichswerte für die ersten RK3668-Muster."
translation_key: "rk3668-application-guide-rel02"
slug: "rk3668-application-guide-rel02"
lang: "de"
date: "2026-11-06"
last_modified_at: "2026-12-24"
author: "ArmSoM"
category: "ai"
products: ["Sige7"]
tags: ["RK3588","RK3668","Linux","AArch64","MIPI CSI"]
image: "/assets/rk3668-linux/stages-de.svg"
social_image: "/assets/rk3668-linux/stages-de.png"
social_image_alt: "Drei Kameratests"
---

Die Vorschau liefert 30 Bilder pro Sekunde. Sobald die Aufnahme startet, fehlen Bilder. Wer gleichzeitig Platine, Kernel und Encoder wechselt, kann die Ursache nur schwer eingrenzen. Halten Sie deshalb zuerst einen reproduzierbaren Ablauf auf dem RK3588 fest.

Als Beispiel dient ein ArmSoM Sige7 mit Linux. Die Spalte für den RK3668 bleibt bis zum Test auf einem Muster leer. Für das Sige8 liegen noch keine Messwerte vor.

## 1. Programm und Bibliotheken prüfen

Öffnen Sie auf einem Linux-Rechner mit GNU Binutils das Verzeichnis Ihrer Auslieferung. Ersetzen Sie die Beispielpfade durch Ihr Programm und die Kamerabibliothek. Die Befehle lesen die Dateien, ohne sie auszuführen.

```bash
export LC_ALL=C
readelf -h ./bin/vision | grep -E "Class:|Machine:"
readelf -h ./lib/libcamera_vendor.so | grep -E "Class:|Machine:"
readelf -d ./bin/vision | grep NEEDED
```

Bei einer nativen 64-Bit-Arm-Datei müssen **ELF64** und **AArch64** zusammen erscheinen. Ein ELF32-Kameramodul lässt sich nicht in einen ELF64-Prozess laden. Fordern Sie eine arm64-Version an oder kompilieren Sie das Modul neu. Prüfen Sie auch Bibliotheken aus NEEDED und dynamisch geladene Plugins.

Passende Header sind der erste Schritt. Notieren Sie Image, Kernel, C-Bibliothek, NPU-Laufzeit und Treiberversionen.

## 2. Jeweils eine Last zuschalten

Beispiel mit demselben Sensor bei 1920 × 1080 und 30 fps. Nach fünf Minuten Aufwärmzeit läuft jeder Fall dreimal je zehn Minuten. Szene, Modell, Eingabegröße, Kühlung und Stromversorgung bleiben gleich. Für die Aufnahme denselben SSD-Speicher und dieselben Codec-Einstellungen verwenden.

![Drei Kameratests](/assets/rk3668-linux/stages-de.svg)

| Lauf | Aktive Stufen | Messwerte |
|:--|:--|:--|
| A | Aufnahme | Lücken in der Bildfolge und Bildrate |
| B | A + Inferenz | Warteschlange, Inferenzzeit und p95-Latenz |
| C | B + Video speichern | Schreibpausen, Bildverluste und Höchsttemperatur |

Verwenden Sie für Bildeingang und fertiges Ergebnis dieselbe monotone Uhr. Ordnen Sie beide Zeiten über die Bild-ID zu. Bei 95 % der abgeschlossenen Bilder liegt die Latenz höchstens beim p95-Wert. Zählen Sie Ausfälle separat, damit das Verwerfen langsamer Bilder den Wert nicht beschönigt.

## 3. Den ersten auffälligen Lauf untersuchen

Fehlen schon in A Bilder, prüfen Sie Sensormodus, Treiber und Puffer. Werden B und C langsamer, messen Sie Skalierung, Farbumwandlung und Inferenz getrennt. Stockt nur C, vergleichen Sie die Encoder-Warteschlange mit den Schreibzeitpunkten. Wiederholen Sie B ohne Aufnahme, bevor Sie die SSD austauschen.

## 4. Auf dem neuen Board nachmessen

Testen Sie das RK3668-Muster erst mit einer Kamera, dann mit der zweiten. Vergleichen Sie das konvertierte Modell anhand derselben Bilder mit dem Original. Legen Sie die Grenzwerte für Genauigkeit, Latenz und Bildverluste vorab fest. Vermerken Sie Änderungen an Kamera oder Treiber neben dem Ergebnis.

**[Messprotokoll für RK3588 und RK3668 herunterladen (CSV)](/assets/rk3668-linux/rk3588-rk3668-de.csv)**

## Boards und Referenzen

- [RK3668-Daten und Musterzeitplan](https://www.armsom.org/de/post/rk3668-application-guide-44-tops-npu-all-9-slides-and-pdf-download)
- [ArmSoM Sige8 mit RK3668 und geplante Schnittstellen ansehen](https://www.armsom.org/de/armsom-sige8)
- [Dokumentation zum ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [GNU Binutils · readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)
