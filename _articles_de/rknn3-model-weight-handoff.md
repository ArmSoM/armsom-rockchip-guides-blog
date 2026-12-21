---
title: "RKNN3 auf dem RK3572 bereitstellen: .rknn und .weight gehören zusammen"
description: "Am YOLOv6-Beispiel Übertragungsfehler, inkompatible Laufzeitumgebungen und Abweichungen in der Vorverarbeitung unterscheiden."
excerpt: "Am YOLOv6-Beispiel Übertragungsfehler, inkompatible Laufzeitumgebungen und Abweichungen in der Vorverarbeitung unterscheiden."
translation_key: "rknn3-model-weight-handoff"
slug: "rknn3-model-weight-handoff"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "ai"
products: []
tags: ["RKNN3", "RK3572", "YOLOv6", "Bereitstellung"]
image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image_alt: "RKNN3-Modell, Gewichte und Referenzbild im gemeinsamen Prüfsummenverzeichnis"
---

Die YOLOv6-Demo läuft am Arbeitsplatz. Ein Kollege kopiert die Datei `.rknn` auf einen zweiten RK3572, doch die Anwendung scheitert vor dem ersten Bild. Rockchips RKNN3-Beispiel braucht auch die Datei `.weight` aus derselben Konvertierung. Identische Dateinamen aus zwei Builds können ein unpassendes Paar verbergen. [YOLOv6-Beispiel von Rockchip](https://github.com/airockchip/rknn3-model-zoo/blob/main/examples/yolov6/README.md)

![RKNN3-Modell, Gewichte und Referenzbild im gemeinsamen Prüfsummenverzeichnis](/assets/guides-20261208/rknn3-model-manifest.webp)

## Prüfsummen im funktionierenden Referenzverzeichnis erzeugen

Führen Sie den ersten Befehl in dem Modellverzeichnis aus, das die Referenzausgabe geliefert hat. Geben Sie die Prüfsummendatei mit. Auf dem Zielgerät führen Sie den zweiten Befehl im entsprechenden relativen Verzeichnis aus.

```bash
sha256sum yolov6n.rknn yolov6n.weight bus.jpg > SHA256SUMS
# Auf dem Zielgerät ausführen
sha256sum -c SHA256SUMS
```

Dokumentieren Sie Konvertierungsziel, Toolkit- und Runtime-Version, Ausgangsmodell, Eingangsgröße, Kanalreihenfolge, Normalisierung und Version des Kalibrierdatensatzes. Die Prüfsumme bestätigt die übertragenen Bytes. Ob die Anwendung sie auf dem Ziel korrekt verarbeitet, zeigt erst eine Referenzeingabe.

## Die erste fehlerhafte Stufe eingrenzen

| Symptom | Zuerst prüfen |
| --- | --- |
| Modell lässt sich nicht öffnen | Arbeitsverzeichnis, Pfade, Größen, Leserechte und zugehörige Gewichte |
| Dateien öffnen, Initialisierung scheitert | Ziel der Konvertierung, unterstützte Kombination aus Runtime und Treiber sowie Anwendungsbuild |
| Inferenz läuft, Begrenzungsrahmen sind verschoben | Skalierung, Randauffüllung, RGB/BGR, Schwellenwerte, Klassenliste und Stand der Nachverarbeitung |
| Fehler erst nach dem ersten Bild | Betroffene Eingabe, Zuständigkeit für Puffer, Synchronisierung und Freigabereihenfolge |

## Ein Referenzbild mitliefern

Speichern Sie ein weitergebbares Bild mit Prüfsumme, erwarteter Klasse, ungefähren Rahmenkoordinaten und zulässiger numerischer Abweichung. Verarbeiten Sie es zuerst mit der unveränderten Demo und dann mit der eigenen Anwendung. Verschieben sich die Rahmen nur dort, protokollieren Sie Skalierung und Randauffüllung vor einem neuen Quantisierungslauf. Führen Sie Modell, Gewichte und Testdaten auch beim eigenen Netzwerk unter derselben Release-Kennung. [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit) · [ArmSoM-Einstieg in die NPU-Entwicklung](/de/articles/rockchip-npu-rknn2-rknn3-getting-started/)
