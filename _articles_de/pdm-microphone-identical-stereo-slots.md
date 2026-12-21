---
title: Identische PDM-Kanäle. Arbeitet das zweite Mikrofon?
description: Eine Stereo-WAV-Datei vom externen Audiomodul am P2 Pro belegt zwei Aufnahmekanäle. Prüfen Sie die Mikrofone mit wechselnder Schallquelle und einem Blick auf die Datenleitung.
excerpt: Eine Stereo-WAV-Datei vom externen Audiomodul am P2 Pro belegt zwei Aufnahmekanäle. Prüfen Sie die Mikrofone mit wechselnder Schallquelle und einem Blick auf die Datenleitung.
translation_key: pdm-microphone-identical-stereo-slots
slug: pdm-microphone-identical-stereo-slots
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- PDM
- P2 Pro
- SDI
image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image_alt: Die Mikrofone treiben DATA abwechselnd. Z bedeutet hochohmig.
---

## Softwarekopien ausschließen

Nehmen Sie zwei Rohkanäle ohne Mischung, Monokopie und Signalverarbeitung auf. Stellen Sie einen Lautsprecher erst nahe A, dann nahe B. Wechselt der lautere Kanal mit dem Standort? Vergleichen Sie auch die Werte je Abtastpaar. Gleiche Werte bei Stille sagen wenig aus.

Das Beispiel zählt gleiche Paare in den ersten fünf Sekunden von `stereo.wav` mit 16-Bit-Stereo-PCM. Doppelte Nullen entfallen. Bei Nenner null erneut aufnehmen.

```python
import wave
from struct import iter_unpack

with wave.open("stereo.wav", "rb") as w:
    if (w.getnchannels(), w.getsampwidth()) != (2, 2):
        raise ValueError("16-bit PCM stereo WAV required")
    data = w.readframes(w.getframerate() * 5)
pairs = list(iter_unpack("<hh", data))
active = [(a, b) for a, b in pairs if a or b]
print("L == R", sum(a == b for a, b in active), "/", len(active))
```

## Daten im leeren Zeitfenster

Bei gemeinsamer DATA-Leitung nutzen beide Mikrofone entgegengesetzte L/R-Einstellungen und treiben die Leitung abwechselnd. Fehlt ein Mikrofon oder eine Lötverbindung, kann die hochohmige Leitung den letzten Pegel halten. Der Empfänger liest dasselbe Bit erneut.

![Die Mikrofone treiben DATA abwechselnd. Z bedeutet hochohmig.](/assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp)

*Die Mikrofone treiben DATA abwechselnd. Z bedeutet hochohmig.*

## Vom Zeitfenster zum Bauteil

Prüfen Sie Taktflanken und Datenfenster im Datenblatt. Vergleichen Sie CLK, DATA, Auswahlpins und Lötstellen mit einer guten Platine. Der Leitfaden nennt 2,2 kΩ als Entladelast für den Fertigungstest. Prüfen Sie Treiberstrom und Zeitreserve vor einem Versuch am Muster.

Ergeben beide Positionen 120000 / 120000, messen Sie vor der App. Verschiedene Rohkanäle lenken den Verdacht auf das App-Routing. Bei vollständiger Übereinstimmung prüfen Sie, ob das zweite Mikrofon DATA treibt. Einzelne gleiche Paare belegen keinen Lötfehler.

**Beide Kanäle sind unterschiedlich, aber vertauscht?**

Ordnen Sie die Positionen den Aufnahmeindizes zu. `LR_CH_EX` wirkt auf alle SDI-Pfade, auch wenn nur ein Paar betroffen ist.

## Quellen und weiterführende Artikel

- Rockchip PDM 接口硬件应用指南 V1.1 · S. 5–6 · In Überarbeitung. Prüfen Sie vor Freigabe Bauteildaten und aktuellen Stand.
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Hardwaredokumentation](https://docs.armsom.org/armsom-p2pro)
- [RK3308-Mikrofonarrays: Analog, I2S, PDM und Rückführung](/de/articles/rk3308-audio-array-hardware-design/)
