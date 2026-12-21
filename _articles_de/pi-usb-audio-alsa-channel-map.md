---
title: Kanalreihenfolge eines Mikrofonarrays beim Wechsel von Raspberry Pi zu ArmSoM prüfen
description: Wenn das Audioprogramm erfolgreich eine WAV-Datei aufzeichnet, kann dies nur bedeuten, dass Daten eingegeben wurden.
excerpt: Wenn das Audioprogramm erfolgreich eine WAV-Datei aufzeichnet, kann dies nur bedeuten, dass Daten eingegeben wurden. Bei Konferenzterminals und der Lokalisierung von Schallquellen wirken sich Kanalreihenfolge, Abtastrate und Verstärkung auf nachfolgende Algorithmen aus. Beim Portieren eines Raspberry Pi-Projekts sollten Sie die ursprünglichen Mehrkanal-Samples beibehalten, bevor Sie die Rauschunterdrückung oder die automatische Verstärkung aktivieren.
translation_key: pi-usb-audio-alsa-channel-map
slug: pi-usb-audio-alsa-channel-map
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Bei Konferenzterminals und der Lokalisierung von Schallquellen wirken sich Kanalreihenfolge, Abtastrate und Verstärkung auf nachfolgende Algorithmen aus. Beim Portieren eines Raspberry Pi-Projekts sollten Sie die ursprünglichen Mehrkanal-Samples beibehalten, bevor Sie die Rauschunterdrückung oder die automatische Verstärkung aktivieren.

## Probenahmebedingungen korrigiert

Verwenden Sie arecord -l, um das Erfassungsgerät zu finden und kurze Samples entsprechend dem Format, der Anzahl der Kanäle und der Abtastrate aufzuzeichnen, die tatsächlich von der Soundkarte unterstützt werden. Bevorzugen Sie eindeutige Gerätenamen und erfassen Sie hardwareunterstützte Parameter. Die automatische Formatkonvertierung kann dazu führen, dass die scheinbare Konfiguration hardwareseitig vom tatsächlichen Format abweicht.

## Mikrofon-für-Mikrofon-Kalibrierung

Nummerieren Sie die Mikrofone entsprechend der Druckposition und lesen Sie die Nummern leise nacheinander im gleichen Abstand vor, lassen Sie dazwischen eine kurze Pause. Sehen Sie sich Mehrkanal-Wellenformen nebeneinander an und zeichnen Sie auf, welcher Kanal in jedem Zeitraum die größte Amplitude aufweist. Es ist normal, dass es im Array zu Übersprechen kommt. Der Schlüssel liegt darin, ob die Position der Hauptantwort konsistent ist.

## Überlassen Sie die Abbildung dem Algorithmus

Schreiben Sie den physischen Standort, den ALSA-Kanalindex, die Verstärkung und die Kartenversion in die Konfiguration. Wenn nach dem Wechseln von Platinen mit denselben Richtungsschätzungsalgorithmen Spiegelungsergebnisse angezeigt werden, verwenden Sie zunächst dieses Kalibrierungsaudio, um die Kanalzuordnung zu überprüfen, und trainieren Sie dann den Algorithmus neu oder passen Sie ihn an.

## Aufnahmehardware und verfügbare PCM-Namen auflisten

~~~sh
arecord -l
arecord -L
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [ALSA Project Befehlszeilen-Audio-Tool](https://github.com/alsa-project/alsa-utils)
- [Raspberry Pi Hardware- und Systemkonfiguration](https://www.raspberrypi.com/documentation/computers/configuration.html)

## Verwandte Fragen

- [Warum sich der Bluetooth-Klang am Orange Pi beim Einschalten des Mikrofons ändert](/de/articles/orange-pi-bluetooth-audio-profile-switch/)
- [NanoPC-T6 oder ArmSoM Sige7 als Konferenzterminal: Audio- und Videowege prüfen](/de/articles/friendlyelec-nanopc-t6-meeting-terminal/)
