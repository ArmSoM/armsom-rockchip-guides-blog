---
title: Schwarzer Bildschirm beim Start eines Raspberry-Pi-Chromium-Kiosks auf Sige5
description: Der Browser kann durch einen Doppelklick auf den Desktop gestartet werden, allerdings ist der Bildschirm schwarz, wenn die Startaufgabe hinzugefügt wird.
excerpt: Der Browser kann durch einen Doppelklick auf den Desktop gestartet werden, allerdings ist der Bildschirm schwarz, wenn die Startaufgabe hinzugefügt wird. Der häufigste Grund ist, dass beim Programmstart keine Grafiksitzung verfügbar ist. Stellen Sie beim Transplantieren des Raspberry Pi-Informationsbildschirms zunächst fest, ob das Zielbild Wayland oder X11 verwendet, und bestimmen Sie dann, wer für die Anmeldung, das Öffnen des Browsers und das Wiederherstellen der Seite verantwortlich ist.
translation_key: pi-kiosk-wayland-startup
slug: pi-kiosk-wayland-startup
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Der häufigste Grund ist, dass beim Programmstart keine Grafiksitzung verfügbar ist. Stellen Sie beim Transplantieren des Raspberry Pi-Informationsbildschirms zunächst fest, ob das Zielbild Wayland oder X11 verwendet, und bestimmen Sie dann, wer für die Anmeldung, das Öffnen des Browsers und das Wiederherstellen der Seite verantwortlich ist.

## Zeigen Sie zunächst eine lokale Seite an

Bereiten Sie eine Seite mit lokalem HTML mit dem Site-Namen und der aktuellen Uhrzeit vor und starten Sie den Browser in der Ziel-Desktop-Sitzung. Wenn es angezeigt werden kann, beweist es, dass der Browser und der Anzeigepfad verfügbar sind. Wenn es nach dem Zurückwechseln zur Remote-Seite fehlschlägt, sollten Sie den DNS, die Zertifikatszeit oder die Netzwerkvorbereitungszeit überprüfen.

## Vermeiden Sie es, sich auf feste Verzögerungen zu verlassen

Wenn das Boot-Skript auf „zehn Sekunden warten“ eingestellt ist, kann es sein, dass der Speicher nicht ausgetauscht oder die Verbindung zum Netzwerk getrennt wird. Starten Sie den Browser, nachdem die Sitzung bereit ist, und bereiten Sie eine lokale Eingabeaufforderung vor, falls die Seite nicht geladen werden kann. Die Anwendung wird als dedizierter normaler Benutzer ausgeführt und speichert ein separates Browser-Konfigurationsverzeichnis, das bereinigt werden kann.

## Annahme eines Ausfalls vor Ort als Akzeptanzszenario

Trennen Sie das Netzwerk beim Booten, stellen Sie dann das Netzwerk wieder her und beobachten Sie, ob es automatisch zum Dashboard zurückkehrt. Trennen Sie den Monitor vom Computer und schließen Sie ihn erneut an, um die Fensterposition und den Vollbildstatus zu überprüfen. Das Einschalten, das Trennen vom Netzwerk und das Wechseln des Bildschirms werden separat weitergegeben, um drei häufige Vor-Ort-Situationen in Geschäften abzudecken.

## Sitzungsinformationen auf dem lokalen Grafikterminal anzeigen

~~~sh
printf '%s\n' "$XDG_SESSION_TYPE" "$WAYLAND_DISPLAY" "$DISPLAY"
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Raspberry Pi Hardware- und Systemkonfiguration](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Mehrere Displays mit DRM/KMS auf Rockchip RK3588 und RK3576 in Betrieb nehmen](https://blog.armsom.org/de/articles/007-drm-kms-multi-display/)

## Verwandte Fragen

- [Unscharfe Schrift nach TV-Wechsel am Orange Pi: EDID und Ausgabemodus prüfen](/de/articles/orange-pi-signage-edid-fallback/)
- [Bildschirmen an Radxa nach dem Neustart feste Rollen zuordnen](/de/articles/radxa-dual-display-connector-identity/)
