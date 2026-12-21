---
title: 'Kein Bild am Radxa-USB-C-Monitor: Video, Strom und Touch einzeln prüfen'
description: Ein USB-C-Kabel kann mehrere Funktionen gleichzeitig erfüllen oder nur einige davon unterstützen.
excerpt: Ein USB-C-Kabel kann mehrere Funktionen gleichzeitig erfüllen oder nur einige davon unterstützen. Bei der Auswahl eines tragbaren Bildschirms für die ROCK-Serie oder ArmSoM müssen Sie prüfen, ob der Anschluss auf der Platine Videos ausgeben kann, ob der Bildschirm den entsprechenden Modus akzeptieren kann und wie beide Seiten mit Strom versorgt werden. Allein aus dem Aussehen der Fuge kann man keine Rückschlüsse ziehen.
translation_key: radxa-usbc-monitor-no-signal
slug: radxa-usbc-monitor-no-signal
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Bei der Auswahl eines tragbaren Bildschirms für die ROCK-Serie oder ArmSoM müssen Sie prüfen, ob der Anschluss auf der Platine Videos ausgeben kann, ob der Bildschirm den entsprechenden Modus akzeptieren kann und wie beide Seiten mit Strom versorgt werden. Allein aus dem Aussehen der Fuge kann man keine Rückschlüsse ziehen.

## Erstellen Sie zunächst eine Richtungstabelle

Geben Sie die Videoquelle und das Empfangsende, das Netzteilende und das Stromempfangsende, den USB-Host und die Peripheriegeräte Stück für Stück ein. Wenn der Bildschirm HDMI als Backup-Eingang unterstützt, können Sie die Anzeigefunktion separat überprüfen, bevor Sie USB-C-Video ausprobieren. Bildschirme mit Touch erfordern außerdem einen verfügbaren Datenrückweg.

## Führen Sie Kontrollexperimente mit bekannten Kabeln durch

Überprüfen Sie, ob das Kabel Funktionen und Zielauflösungen explizit unterstützt. Die Hintergrundbeleuchtung des Bildschirms bedeutet nur, dass Strom vorhanden ist. Das Vorhandensein eines USB-Touch-Ereignisses ist kein Beweis dafür, dass der Videokanal eingerichtet wurde. Notieren Sie, ob das Platinenterminal den Anzeigeanschluss erkennt, die Modusliste abruft und das Testmuster erfolgreich anzeigt.

## Liefern Sie das komplette Paket

Tragen Sie den verwendeten Platinenanschluss, das Bildschirmmodell, das Kabel, die externe Stromversorgung und den Überprüfungszeitpunkt in die Produktkonfigurationstabelle ein. Testen Sie erneut, nachdem Sie die Belastung des USB-Hubs am Monitor erhöht haben, um zu vermeiden, dass sich die Stromversorgungsbedingungen des gesamten Geräts durch den Kauf eines Ersatzzubehörs ändern.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [USB-Typ-C-Schnittstelle des Linux-Kernels](https://docs.kernel.org/driver-api/usb/typec.html)

## Verwandte Fragen

- [Touchterminal mit Raspberry Pi: DSI oder HDMI mit USB-Touch?](/de/articles/pi-dsi-hdmi-field-panel-choice/)
- [Unscharfe Schrift nach TV-Wechsel am Orange Pi: EDID und Ausgabemodus prüfen](/de/articles/orange-pi-signage-edid-fallback/)
