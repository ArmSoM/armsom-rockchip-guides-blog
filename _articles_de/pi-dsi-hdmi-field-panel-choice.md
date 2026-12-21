---
title: 'Touchterminal mit Raspberry Pi: DSI oder HDMI mit USB-Touch?'
description: Ein Selbstbedienungsterminal mit häufigem Panelwechsel und ein eingebettetes Produkt mit festem Bildschirmmaterial über viele Jahre hinweg stellen unterschiedliche Schnittstellenanforderungen.
excerpt: Ein Selbstbedienungsterminal mit häufigem Panelwechsel und ein eingebettetes Produkt mit festem Bildschirmmaterial über viele Jahre hinweg stellen unterschiedliche Schnittstellenanforderungen. Beim Entwerfen einer Raspberry Pi- oder ArmSoM CM5-Trägerplatine müssen Sie zusätzlich zum Stückpreis des Panels auch die Treiberanpassung, den Touch-Backhaul, den Platz im Kabelbaum und die Zeit für den Austausch vor Ort berechnen.
translation_key: pi-dsi-hdmi-field-panel-choice
slug: pi-dsi-hdmi-field-panel-choice
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Beim Entwerfen einer Raspberry Pi- oder ArmSoM CM5-Trägerplatine müssen Sie zusätzlich zum Stückpreis des Panels auch die Treiberanpassung, den Touch-Backhaul, den Platz im Kabelbaum und die Zeit für den Austausch vor Ort berechnen.

## Erkundigen Sie sich zunächst, wie Sie den Bildschirm ersetzen können, wenn er kaputt ist

HDMI-Display plus USB-Touch trennt Bild und Touch normalerweise in zwei klare Verbindungen. Beim Austausch müssen noch Timing, Stromversorgung und Touch-Protokoll des Bildschirms bestätigt werden. DSI kann die Nutzung externer Anschlüsse reduzieren, aber Bedienfeldbefehle, Kanäle und Anschlussbelegungen müssen überprüft werden. Zeichnen Sie beide Pläne in das Gehäusequerschnittsdiagramm ein.

## Simulieren Sie eine Änderung der Installationsrichtung

Wählen Sie dasselbe Testbild mit vier Ecknummern aus und überprüfen Sie den Bildschirm bzw. die Touch-Rotation. Wenn der Bildschirm vertikal gedreht wird und der Touchscreen immer noch horizontal angezeigt wird, kann ein Antippen der oberen rechten Ecke mit dem Finger die andere Ecke auslösen. Die Datensatzrotation wird durch die Konfiguration des Desktops, der Anwendung oder des Eingabegeräts gehandhabt.

## Treffen Sie Entscheidungen auf der Grundlage der Gesamtkosten

Wenn Probeproduktionen in kleinen Chargen durchgeführt werden und Panels häufig ausgetauscht werden, sollten Debugging-Stunden in den Vergleich einbezogen werden. Bei Projekten mit festen Chargen und kompaktem Raum müssen Kabelbiegung, Lebensdauer der Hintergrundbeleuchtung und Materialvorbereitung in die Bewertung einbezogen werden. Schließlich bleibt die Kombination aus Bildschirmmodell und Trägerplatinenversion, die den Test bestanden hat, erhalten.

## Board-Dokumentation und Quellen

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-cm5) · [CM5 · Produktseite](https://www.armsom.org/cm5)
- [Dokumentation des Raspberry Pi-Rechnermoduls und der Trägerplatine](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [Mehrere Displays mit DRM/KMS auf Rockchip RK3588 und RK3576 in Betrieb nehmen](https://blog.armsom.org/de/articles/007-drm-kms-multi-display/)
- [Offizielle Beschreibung der CM-Anzeigeschnittstelle des Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## Verwandte Fragen

- [DSI-Display am Raspberry-Pi-CM4-Träger mit ArmSoM CM5 weiterverwenden](/de/articles/pi-cm4-carrier-dsi-audit/)
- [Bildschirmen an Radxa nach dem Neustart feste Rollen zuordnen](/de/articles/radxa-dual-display-connector-identity/)
