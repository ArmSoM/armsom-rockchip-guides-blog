---
title: Warum ein passender Orange-Pi-Kühlkörper im Gehäuse an die SSD stoßen kann
description: Das Entwicklungsboard, der Kühler und die SSD verfügen jeweils über Maßzeichnungen.
excerpt: Das Entwicklungsboard, der Kühler und die SSD verfügen jeweils über Maßzeichnungen. Wenn Sie die drei im selben Gehäuse installieren, müssen Sie auch die Höhenstapelung, die Befestigungselemente und die Luftkanäle überprüfen. Wählen Sie beim Entwerfen eines Gehäuses für einen Orange Pi oder Sige7S die genaue Platinennummer und Komponentenversion aus und überprüfen Sie dann die höchsten Punkte anhand einer Schnittansicht.
translation_key: orange-pi-heatsink-case-clearance
slug: orange-pi-heatsink-case-clearance
lang: de
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

Wenn Sie die drei im selben Gehäuse installieren, müssen Sie auch die Höhenstapelung, die Befestigungselemente und die Luftkanäle überprüfen. Wählen Sie beim Entwerfen eines Gehäuses für einen Orange Pi oder Sige7S die genaue Platinennummer und Komponentenversion aus und überprüfen Sie dann die höchsten Punkte anhand einer Schnittansicht.

## Messen Sie die Höhe vom gleichen Bezugspunkt aus

Notieren Sie anhand der Oberseite der Leiterplatte die Dicke des Chips, des Wärmeleitpads nach der Komprimierung, die Höhe des Kühlkörpers, des M.2-Geräts und der festen Säule. Auch die Rückseitenkomponenten, Kabelbögen und Antennenanschlüsse der doppelseitigen SSD sollten im Bild enthalten sein. Stellen Sie sicher, dass nach dem Anziehen der Schrauben überall noch Spiel vorhanden ist.

## Überprüfen Sie den tatsächlichen Kontakt

Beobachten Sie nach dem Zusammenbau gemäß der Zubehöranleitung, ob der Kontaktzustand des Wärmeleitpads und der Platinenoberfläche ungewöhnlich verbogen ist. Allein starker Druck mit einem dickeren Wärmeleitpad kann die Platine belasten. Bei Gehäusen mit Lüftern sollte außerdem geprüft werden, ob Lufteinlass- und -auslasswege vorhanden sind. Nur weil sich der Ventilator drehen kann, heißt das nicht, dass die heiße Luft abgeführt werden kann.

## Erneuter Test als Endmontage

Schließen Sie die Abdeckung, stecken Sie die letzten Kabel ein und lassen Sie die tatsächliche Last laufen, bis sich die Temperatur stabilisiert, wobei Sie die Umgebungstemperatur und Frequenzänderungen aufzeichnen. Binden Sie übergebene Kühlkörper-, SSD- und Gehäusekombinationen an dieselbe Materialversion.

## Board-Dokumentation und Quellen

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7s) · [Sige7S · Produktseite](https://www.armsom.org/sige7s)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Linux-Kernel-Temperaturkontrollschnittstelle](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Verwandte Fragen

- [Passt ein 40-Pin-HAT für den Raspberry Pi auf ArmSoM? Vier Maße prüfen](/de/articles/pi-hat-standoff-pin-clearance/)
- [Langsame Datenbank auf Radxa ROCK 5: SSD-Drosselung von SoC-Drosselung unterscheiden](/de/articles/radxa-rock5-nvme-thermal-placement/)
