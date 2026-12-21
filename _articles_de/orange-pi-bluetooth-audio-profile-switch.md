---
title: Warum sich der Bluetooth-Klang am Orange Pi beim Einschalten des Mikrofons ändert
description: Wenn ein Paar Bluetooth-Headsets für die Musikwiedergabe und Zwei-Wege-Sprache verwendet werden, wählt das System möglicherweise unterschiedliche Audioprofile aus.
excerpt: Wenn ein Paar Bluetooth-Headsets für die Musikwiedergabe und Zwei-Wege-Sprache verwendet werden, wählt das System möglicherweise unterschiedliche Audioprofile aus. Um eine Änderung der Klangqualität festzustellen, überprüfen Sie zunächst den ausgewählten Modus vor und nach der Aktivierung des Mikrofons und untersuchen Sie dann die Kodierungs- und Audiodienste auf der Orange Pi- oder ArmSoM-Seite. Eine einfache Erhöhung der Abtastrate ändert nicht unbedingt die drahtlose Verbindung.
translation_key: orange-pi-bluetooth-audio-profile-switch
slug: orange-pi-bluetooth-audio-profile-switch
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Um eine Änderung der Klangqualität festzustellen, überprüfen Sie zunächst den ausgewählten Modus vor und nach der Aktivierung des Mikrofons und untersuchen Sie dann die Kodierungs- und Audiodienste auf der Orange Pi- oder ArmSoM-Seite. Eine einfache Erhöhung der Abtastrate ändert nicht unbedingt die drahtlose Verbindung.

## Lassen Sie Änderungen zu einem kontrollierbaren Zeitpunkt erfolgen

Spielen Sie zunächst nur lokale Musik ab, notieren Sie sich das Ausgabegerät und das ausgewählte Profil und starten Sie dann das Programm, das ein Mikrofon erfordert. Beobachten Sie, ob von der hochwertigen Einwegwiedergabe in den Anrufmodus gewechselt wird. Wenn die Änderung der Klangqualität mit dem Switch synchronisiert ist, überprüfen Sie weiterhin die vom Headset und dem lokalen Audio-Stack unterstützten Konfigurationen.

## Die anderen beiden Pfade ausschließen

Führen Sie den gleichen Aufnahme- und Wiedergabetest mit einem kabelgebundenen oder USB-Audiogerät durch, um zu prüfen, ob die Anwendung die Abtastrate selbstständig reduziert. Wenn nur auf der drahtlosen Seite zeitweise Knackgeräusche auftreten, überprüfen Sie die Funkfrequenzstörungen, die Entfernung und die Wiedergabepufferung. Anhaltende Bandverengung und intermittierendes Stottern sollten gesondert erfasst werden.

## Zweckgemäß geliefert

Das Hintergrundmusik-Endgerät kann einen festen Wiedergabepfad verwenden. Terminals, die Zwei-Wege-Sprache erfordern, sollten die Sprachverständlichkeit, das Echo und die Verzögerung im tatsächlichen Anrufmodus überprüfen. Bitte notieren Sie die unterstützten Kopfhörermodelle und -modi deutlich, um die Reproduktion nach dem Verkauf zu erleichtern.

## Überprüfen Sie den Headset-Verbindungsstatus auf dem System, auf dem PipeWire installiert ist

~~~sh
wpctl status
bluetoothctl show
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Offizieller Bluetooth-Protokollstapel von BlueZ](https://github.com/bluez/bluez)

## Verwandte Fragen

- [Kanalreihenfolge eines Mikrofonarrays beim Wechsel von Raspberry Pi zu ArmSoM prüfen](/de/articles/pi-usb-audio-alsa-channel-map/)
- [Ton am Orange Pi über HDMI, aber nicht am Kopfhörer: Linux-Audiorouting prüfen](/de/articles/orange-pi-hdmi-analog-audio-routing/)
