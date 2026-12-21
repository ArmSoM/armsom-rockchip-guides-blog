---
title: 'Radxa-Lüfter dreht, Board bleibt heiß: PWM und Drehzahlrückmeldung prüfen'
description: Wenn der Lüfter mit Strom versorgt wird und sich dreht, bedeutet dies nur, dass der Motor Strom erhält.
excerpt: Wenn der Lüfter mit Strom versorgt wird und sich dreht, bedeutet dies nur, dass der Motor Strom erhält. Die Geschwindigkeitsregelung hängt auch vom Lüftertyp, der Schnittstellendefinition, der Antriebsstrategie und der Luftstromrichtung ab. Beim Kauf eines ROCK 5B- oder Sige7-Lüfters sollten Sie die Spannung, die Reihenfolge der Buchsenkontakte und prüfen, ob der Lüfter die Geschwindigkeitsmessung oder Geschwindigkeitsanpassung basierend auf dem genauen Platinentyp unterstützt.
translation_key: radxa-fan-pwm-tach-verification
slug: radxa-fan-pwm-tach-verification
lang: de
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Die Geschwindigkeitsregelung hängt auch vom Lüftertyp, der Schnittstellendefinition, der Antriebsstrategie und der Luftstromrichtung ab. Beim Kauf eines ROCK 5B- oder Sige7-Lüfters sollten Sie die Spannung, die Reihenfolge der Buchsenkontakte und prüfen, ob der Lüfter die Geschwindigkeitsmessung oder Geschwindigkeitsanpassung basierend auf dem genauen Platinentyp unterstützt.

## Teilen Sie Kontrolle und Feedback in zwei Spalten auf

Bestätigen Sie, welche Steuersignale die Platine ausgeben kann, welche Eingaben der Lüfter akzeptieren kann und ob eine Geschwindigkeitsrückmeldung erfolgt. Zwei-, Drei- und Vierleiter-Lüfter haben unterschiedliche mögliche Funktionen und können nicht allein anhand der Farbe der Drähte beurteilt werden. Wenn keine Geschwindigkeitsrückmeldung vorliegt, verwenden Sie andere Methoden, um die Geschwindigkeits- oder Temperaturreaktion zu beobachten.

## Überprüfen Sie die beiden Intervalle der Temperaturkontrollkurve

Achten Sie auf das Verhalten des Lüfters bei niedriger Drehzahl beim Kaltstart und lassen Sie dann eine feste Last laufen, um zu beobachten, ob sich die Drehzahl nach dem Aufheizen ändert. Wenn die Drehzahl steigt, die Temperatur aber immer noch hoch ist, überprüfen Sie den Kühlerkontakt sowie die Lufteinlass- und -auslasswege. Wenn sich der Stellwert ändert, die Drehzahl jedoch unverändert bleibt, überprüfen Sie die Pins, Lüfterspezifikationen und den Antrieb.

## Ermöglicht die Erkennung von Blockierungen

Überprüfen Sie in kontrollierten Tests, wie das System Lüfterausfälle meldet und achten Sie darauf, ob die Prozessorfrequenzbegrenzung und Alarme wie vorgesehen auftreten. Das vollständige Maschinentestformular sollte die Umgebungstemperatur, den Gehäusestatus, die Belastung und entsprechende Kontroll- und Rückmeldungsnachweise enthalten.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Linux-Kernel-Temperaturkontrollschnittstelle](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Verwandte Fragen

- [Builds auf Rockchip werden langsamer: Temperatur, Speicher oder Datenträger?](/de/articles/rockchip-build-slowdown-thermal-io/)
- [Ein lüfterloses FriendlyELEC-Gateway im Schaltschrank thermisch prüfen](/de/articles/nanopi-fanless-cabinet-derating/)
