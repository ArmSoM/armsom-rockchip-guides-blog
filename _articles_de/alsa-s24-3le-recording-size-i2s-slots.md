---
title: Warum unterscheiden sich zwei zehnsekündige 24-Bit-PCM-Aufnahmen um 960.000 Byte?
description: Auf einem RK3308-Audioboard Sample-Auflösung, ALSA-Speicherbreite und I²S-Slots getrennt betrachten.
excerpt: Auf einem RK3308-Audioboard Sample-Auflösung, ALSA-Speicherbreite und I²S-Slots getrennt betrachten.
translation_key: alsa-s24-3le-recording-size-i2s-slots
slug: alsa-s24-3le-recording-size-i2s-slots
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308
- ALSA
- I2S
image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image_alt: Die Speicherbreite bestimmt bei zehn Sekunden Stereo-PCM mit 48 kHz die Dateigröße.
---

## Zuerst das Dateiformat festlegen

Bei Stereo mit 48 kHz und exakt zehn Sekunden enthält eine verschachtelte PCM-Datei ohne Header 480.000 Samples je Kanal. ALSA S24_3LE packt ein Sample in drei Byte. S24_LE speichert 24 gültige Bits in einem Vier-Byte-Container. Die Audioauflösung kann in beiden Fällen gleich sein.

## Bytezahl und Takt berechnen

Gepackt entstehen 2.880.000 Byte, im Vier-Byte-Format 3.840.000 Byte. Bei zwei physischen 32-Bit-Slots pro Frame entspricht LRCLK mit 48 kHz einem BCLK von 3,072 MHz. Eine andere Packung der Datei belegt für sich keine Änderung am Taktpin.

![Die Speicherbreite bestimmt bei zehn Sekunden Stereo-PCM mit 48 kHz die Dateigröße.](/assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp)

*Die Speicherbreite bestimmt bei zehn Sekunden Stereo-PCM mit 48 kHz die Dateigröße.*

```text
48000 × 2 × 10 = 960000 samples
S24_3LE     960000 × 3 B = 2880000 B
S24_LE      960000 × 4 B = 3840000 B
BCLK        48000 × 2 slots × 32 bits = 3072000 Hz
```

## Eine P2-Pro-Aufnahme prüfen

Verwendetes PCM-Gerät, ausgehandeltes Format, Kanalzahl und Rate festhalten. ALSA-Plug-ins können zwischen Anwendung und Hardware konvertieren. Rohdaten vergleichen oder bei WAV den Container berücksichtigen. Stimmt auch die Dauer nicht, Framezahl und Überläufe prüfen, bevor der Leser einen Drei- oder Vier-Byte-Schritt verwendet.

Während der Aufnahme die passende Datei `/proc/asound/card*/pcm*c/sub*/hw_params` mit der Anforderung der Anwendung vergleichen. Zuerst aktive Karte und Substream bestimmen. Ein geschlossener Stream liefert die ausgehandelten Parameter nicht.

**Wie prüft eine einsekündige Aufnahme das Skript?**

Bei 48 kHz genau 48.000 Stereoframes als Roh-PCM speichern. Drei Byte pro Kanalwert ergeben 288.000 Byte, ein Vier-Byte-Container ergibt 384.000 Byte. Bei WAV die Größe des data-Blocks auslesen.

## Quellen und weiterführende Lektüre

- [ALSA · PCM formats](https://www.alsa-project.org/alsa-doc/alsa-lib/group___p_c_m.html)
- [ASoC · Digital audio interfaces](https://docs.kernel.org/sound/soc/dai.html)
- [ArmSoM · P2 Pro](https://docs.armsom.org/armsom-p2pro)
- [Linux · ALSA proc files](https://docs.kernel.org/sound/designs/procfile.html)
- [RK730-Takte und Audiopfade: PLL, I2S, Sidetone und I2C](/de/articles/rk730-clocks-audio-i2c/)
