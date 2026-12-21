---
title: 'Unscharfe Schrift nach TV-Wechsel am Orange Pi: EDID und Ausgabemodus prüfen'
description: Die gleichen Webseiten sind auf einem Computermonitor scharf, aber verschwommen, wenn sie an einen Fernseher angeschlossen sind.
excerpt: Die gleichen Webseiten sind auf einem Computermonitor scharf, aber verschwommen, wenn sie an einen Fernseher angeschlossen sind. Dies kann auf Änderungen im Ausgabemodus, TV-Zoom oder Browserverhältnis zurückzuführen sein. Vergleichen Sie zunächst den von Orange Pi gelesenen Modus mit dem tatsächlich vom Bildschirm verwendeten Timing und ändern Sie dann die Schriftgröße der Webseite. Dieser Test kann bei der Bereitstellung im ArmSoM-Dashboard verwendet werden.
translation_key: orange-pi-signage-edid-fallback
slug: orange-pi-signage-edid-fallback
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

Dies kann auf Änderungen im Ausgabemodus, TV-Zoom oder Browserverhältnis zurückzuführen sein. Vergleichen Sie zunächst den von Orange Pi gelesenen Modus mit dem tatsächlich vom Bildschirm verwendeten Timing und ändern Sie dann die Schriftgröße der Webseite. Dieser Test kann bei der Bereitstellung im ArmSoM-Dashboard verwendet werden.

## Speichern Sie einen Referenzbildschirm

Bereiten Sie ein dünnes Linienraster, einen Einzelpixelrahmen und Text in echter Schriftgröße vor und zeigen Sie diese jeweils auf zwei Bildschirmen an. Zeigen Sie den Status des DRM-Anschlusses, die auswählbaren Modi und den aktuellen Desktop-Ausgabemodus an. Nur weil der Anschluss als 1080p aufgeführt ist, heißt das nicht, dass der Desktop derzeit 1080p ausgibt.

## Finden Sie heraus, wer die Skalierung durchgeführt hat

Wenn einer der vier Ränder des Bildschirms abgeschnitten ist, überprüfen Sie den Overscan- oder Bildmodus des Fernsehgeräts. Wenn der Rahmen intakt ist, der Text jedoch verschwommen ist, vergleichen Sie den Desktop-Zoom, den Browser-Zoom und die native Panel-Auflösung. Führen Sie beim Durchlaufen des Zwischenadapters einen weiteren direkten Verbindungsvergleich durch.

## Stromausfallsequenz in die Abnahme einbeziehen

Öffnen Sie zuerst den Bildschirm und dann die Platine, öffnen Sie zuerst die Platine und dann jeweils einmal den Bildschirm und zeichnen Sie den neu ausgehandelten Modus auf. Wenn das Einkaufszentrum nach einem einheitlichen Stromausfall wiederhergestellt wird, sind die beiden Geräte nicht gleichzeitig betriebsbereit. Das Testen dieser Sequenz ist näher am Tatort als das wiederholte Aktualisieren der Webseite.

## DRM-Schnittstelle und Modusliste anzeigen

~~~sh
ls /sys/class/drm/
cat /sys/class/drm/card*-*/status
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Mehrere Displays mit DRM/KMS auf Rockchip RK3588 und RK3576 in Betrieb nehmen](https://blog.armsom.org/de/articles/007-drm-kms-multi-display/)

## Verwandte Fragen

- [Schwarzer Bildschirm beim Start eines Raspberry-Pi-Chromium-Kiosks auf Sige5](/de/articles/pi-kiosk-wayland-startup/)
- [Bildschirmen an Radxa nach dem Neustart feste Rollen zuordnen](/de/articles/radxa-dual-display-connector-identity/)
