---
title: Wie herum gehört das Radxa-DSI-Kabel? Die Kontakte an beiden Enden prüfen
description: FPC-Kabel, die auch mit DSI gekennzeichnet sind, können sich im Rastermaß, der Anzahl der Pins, der Kontaktfläche und der Anordnung der Stromversorgung unterscheiden.
excerpt: FPC-Kabel, die auch mit DSI gekennzeichnet sind, können sich im Rastermaß, der Anzahl der Pins, der Kontaktfläche und der Anordnung der Stromversorgung unterscheiden. Die Trägerplatinen der ROCK 5-Serie und ArmSoM verfügen jeweils über Schnittstellendefinitionen. Bevor Sie einen Ersatzbildschirm kaufen, ermitteln Sie zunächst anhand der Kontaktrichtungen an beiden Enden des Steckers und des Kabels, wie Pin 1 das Panel erreicht.
translation_key: radxa-display-fpc-cable-orientation
slug: radxa-display-fpc-cable-orientation
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Die Trägerplatinen der ROCK 5-Serie und ArmSoM verfügen jeweils über Schnittstellendefinitionen. Bevor Sie einen Ersatzbildschirm kaufen, ermitteln Sie zunächst anhand der Kontaktrichtungen an beiden Enden des Steckers und des Kabels, wie Pin 1 das Panel erreicht.

## Verfolgen Sie eine Linie von beiden Enden der Zeichnung

Markieren Sie Pin 1, die Seite des Kontakts und die Einsteckrichtung im Diagramm des Motherboard- und Bildschirmanschlusses. Verfolgen Sie jeweils ein Erdungskabel, ein Stromkabel und ein Paar Datenkabel, um die tatsächliche entsprechende Beziehung zu bestätigen, nachdem die Kabel gefaltet wurden. Allein bei der Beurteilung, ob das blaue Verstärkungsstück oben oder unten ist, kann man leicht einen Fehler machen.

## Stromversorgung und Steuerung prüfen

Listen Sie die Panel-Logikspannung, die Stromversorgung der Hintergrundbeleuchtung sowie die Aktivierungs- und Reset-Pins neben dem Datenkanal auf. Selbst wenn Hochgeschwindigkeitspaare übereinstimmen, können Leistungsdefinitionskonflikte die Hardware beschädigen. Überprüfen Sie den Schaltkreis bei ausgeschaltetem Gerät und prüfen Sie anhand der entsprechenden Handbücher, ob diese korrekt sind, bevor Sie mit dem Software-Debugging beginnen.

## Erstellen Sie ein Übergabediagramm

Fotografieren Sie die Richtung beider Enden nach der Montage und notieren Sie sich das Kabelmodell, die Länge und die Nummer des Schirmmaterials. In den Wartungsanweisungen ist „Ansicht von der Steckerseite“ angegeben, wodurch das häufigste perspektivische Missverständnis beim Austausch von Kabeln beseitigt werden kann.

## Board-Dokumentation und Quellen

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-cm5) · [CM5 · Produktseite](https://www.armsom.org/cm5)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Mehrere Displays mit DRM/KMS auf Rockchip RK3588 und RK3576 in Betrieb nehmen](https://blog.armsom.org/de/articles/007-drm-kms-multi-display/)

## Verwandte Fragen

- [DSI-Display am Raspberry-Pi-CM4-Träger mit ArmSoM CM5 weiterverwenden](/de/articles/pi-cm4-carrier-dsi-audit/)
- [Ein CSI-Kameramodul für Orange Pi und ArmSoM spezifizieren](/de/articles/orange-pi-csi-sensor-purchase-list/)
