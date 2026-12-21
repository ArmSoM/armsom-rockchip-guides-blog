---
title: USB-Audio erkannt, aber stumm. UAC IN und OUT richtig zuordnen
description: Warum aktiviert die Wiedergabe auf einem Sige5 mit Linux am USB-Gerät einen Aufnahmepfad? Die Richtung gilt aus Sicht des Hosts.
excerpt: Warum aktiviert die Wiedergabe auf einem Sige5 mit Linux am USB-Gerät einen Aufnahmepfad? Die Richtung gilt aus Sicht des Hosts.
translation_key: linux-uac-gadget-stream-direction-silence
slug: linux-uac-gadget-stream-direction-silence
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige5
tags:
- USB Audio
- UAC
- ALSA
image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image_alt: UAC bezieht sich auf den Host. Bei Wiedergabe empfängt das USB-Gerät Daten.
---

## Den Audiodaten folgen

Bei Wiedergabe sendet der Host über OUT. Das Gerät liest die Daten und leitet sie zum lokalen Ausgang. Bei Aufnahme empfängt der Host über IN die Mikrofondaten des Geräts. Im Rockchip-Beispiel für RV1126/RV1109 mit Linux 4.19 heißt der erste Pfad `UAC_STREAM_RECORD`. Andere BSPs können andere Begriffe verwenden.

## Richtungen einzeln testen

Wiedergabe- und Aufnahmegeräte am Host getrennt auflisten. Karten- und Gerätenummer jeweils anpassen. Eine Stereodatei mit 48 kHz leise abspielen, dann fünf Sekunden unter neuem Namen aufnehmen. Das Beispiel setzt Stereoaufnahme voraus. Format und Kanalzahl am Gerät prüfen.

```bash
aplay -l
arecord -l
aplay -D hw:1,0 probe-48k-stereo.wav
arecord -D hw:1,0 -f S16_LE -r 48000 -c 2 -d 5 -t wav uac-test.wav
```

![UAC bezieht sich auf den Host. Bei Wiedergabe empfängt das USB-Gerät Daten.](/assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp)

*UAC bezieht sich auf den Host. Bei Wiedergabe empfängt das USB-Gerät Daten.*

## Ereignisse und Daten abgleichen

`STREAM_DIRECTION` und `STREAM_STATE` mit Abtastrate, Kanälen und Wortbreite vergleichen. Bei stummem OUT auf Werte ungleich null am USB-Leser achten und den Lautsprecherpfad prüfen. Bei stummem IN das lokale Mikrofonsignal vor USB kontrollieren.

Fünf Sekunden Stereo bei 48 kHz und 16 Bit ergeben 960 000 Byte PCM zuzüglich WAV-Kopf. Auch eine Datei passender Länge kann nur Nullen enthalten. Pegel prüfen und Aufnahme anhören.

**Garantiert die Erkennung beide Richtungen?**

Ein reines Mikrofon bietet möglicherweise keinen Wiedergabeendpunkt. Beide Listen prüfen.

## Quellen und weiterführende Artikel

- Rockchip · Linux UAC App V1.1.0 · RK-KF-YF-527 · S. 4–9, 17, 20–21
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [Rockchip USB Gadget UAC: Audiokonfiguration, Tests und Gerätedeskriptoren](/de/articles/163-rockchip-usb-gadget-uac/)
- [ALSA · aplay / arecord](https://manpages.debian.org/bookworm/alsa-utils/aplay.1.en.html)
