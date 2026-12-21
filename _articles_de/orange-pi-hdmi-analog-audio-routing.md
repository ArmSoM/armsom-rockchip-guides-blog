---
title: 'Ton am Orange Pi über HDMI, aber nicht am Kopfhörer: Linux-Audiorouting prüfen'
description: HDMI-Audio ist oft eine andere Soundkarte oder ein anderer Anschluss als der integrierte analoge Ausgang.
excerpt: HDMI-Audio ist oft eine andere Soundkarte oder ein anderer Anschluss als der integrierte analoge Ausgang. Nur weil der Player Ton erzeugen kann, heißt das nicht, dass der Ton an die Kopfhörerbuchse gesendet wird. Bei der Fehlerbehebung am Vor-Ort-Terminal von Orange Pi oder ArmSoM sollten Sie zunächst bestätigen, dass die Zielplatine über einen entsprechenden Analogausgang verfügt, und dann den Standard-Wiedergabepfad aufzeichnen.
translation_key: orange-pi-hdmi-analog-audio-routing
slug: orange-pi-hdmi-analog-audio-routing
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

Nur weil der Player Ton erzeugen kann, heißt das nicht, dass der Ton an die Kopfhörerbuchse gesendet wird. Bei der Fehlerbehebung am Vor-Ort-Terminal von Orange Pi oder ArmSoM sollten Sie zunächst bestätigen, dass die Zielplatine über einen entsprechenden Analogausgang verfügt, und dann den Standard-Wiedergabepfad aufzeichnen.

## Suchen Sie den Port, der tatsächlich von der Anwendung verwendet wird

Verwenden Sie aplay -l zur Inventarisierung des Hardware-PCM. Wenn das System PipeWire verwendet, überprüfen Sie das Standardgerät und die Flussrichtung der Anwendung in wpctl status. Der direkte Zugriff auf ALSA-Hardware und die Wiedergabe über den Desktop-Audiodienst können zu unterschiedlichen Ergebnissen führen. Stellen Sie daher sicher, dass Sie festlegen, welcher Weg zum Testen gewählt wird.

## Hardware und Strategien separat testen

Legen Sie die HDMI- und Analogausgänge separat mit einem bekannten Testton bei geringer Lautstärke fest und überprüfen Sie den Mix-Schalter, die Klinkenerkennung und die Lautstärke. Wenn der angegebene Port Ton hat, die Standardwiedergabe jedoch lautlos ist, sollte das Standardrouting oder die Anwendungskonfiguration angepasst werden. Wenn beide Hardwarepfade ausfallen, überprüfen Sie erneut den Treiber und das Image.

## Hot-Swap vor Auslieferung

Schließen Sie HDMI beim Booten an, ziehen Sie HDMI nach dem Ausführen ab, schließen Sie Kopfhörer an und ziehen Sie es erneut ab. Dokumentieren Sie die gewünschte Ausgabepriorität, insbesondere bei unbeaufsichtigten Werbebildschirmen, um eine plötzliche Stille der Lautsprecher zu vermeiden, wenn das Personal vor Ort den Monitor anschließt.

## Soundkarten- und Desktop-Audio-Routing anzeigen

~~~sh
aplay -l
wpctl status
~~~

wpctl eignet sich für Systeme, die PipeWire und WirePlumber verwenden.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [ALSA Project Befehlszeilen-Audio-Tool](https://github.com/alsa-project/alsa-utils)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Verwandte Fragen

- [Warum sich der Bluetooth-Klang am Orange Pi beim Einschalten des Mikrofons ändert](/de/articles/orange-pi-bluetooth-audio-profile-switch/)
- [NanoPC-T6 oder ArmSoM Sige7 als Konferenzterminal: Audio- und Videowege prüfen](/de/articles/friendlyelec-nanopc-t6-meeting-terminal/)
