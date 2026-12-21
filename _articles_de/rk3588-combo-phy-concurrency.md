---
title: 'NVMe und SATA auf RK3588 gleichzeitig nutzen: Was zeigt der Schaltplan?'
description: Wenn im Kaufformular die drei Funktionen PCIe, SATA und USB aufgeführt sind, sollten Sie weiter fragen, wo sie mit der Platine verbunden sind.
excerpt: Wenn im Kaufformular die drei Funktionen PCIe, SATA und USB aufgeführt sind, sollten Sie weiter fragen, wo sie mit der Platine verbunden sind. Die physikalischen Hochgeschwindigkeitskanäle des Rockchip SoC können wiederverwendet werden, und die Leiterbahnen, Jumper und der Gerätebaum auf der Platine bestimmen gemeinsam, was am Ende aktiviert werden kann. Das Chipblockdiagramm kann nur die erste Ebene beantworten.
translation_key: rk3588-combo-phy-concurrency
slug: rk3588-combo-phy-concurrency
lang: de
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Die physikalischen Hochgeschwindigkeitskanäle des Rockchip SoC können wiederverwendet werden, und die Leiterbahnen, Jumper und der Gerätebaum auf der Platine bestimmen gemeinsam, was am Ende aktiviert werden kann. Das Chipblockdiagramm kann nur die erste Ebene beantworten.

## Überprüfen Sie den Anschluss wieder am physischen Kanal

Markieren Sie die Anschlussnummer, den Namen des schematischen Netzwerks, den Controller, die PHY-Nummer und die Gating-Methode, beginnend mit dem Zielspeicher-Port. Machen Sie dasselbe mit der zweiten Schnittstelle. Wenn die beiden Elemente zur gleichen Gruppe von Hochgeschwindigkeitssignalen gehören, prüfen Sie, ob sie über Schalter ausgewählt werden und ob die Auswahl während der Produktion oder des Betriebs abgeschlossen wird.

## Überprüfen Sie mit zwei unabhängigen Beweisstücken

Überprüfen Sie die PCIe-Enumeration und die Topologie des Speichergeräts auf dem bekannten Image und lesen und schreiben Sie dann Dateien mit einer einzelnen Schnittstelle und zwei gleichzeitig arbeitenden Schnittstellen. Die Aufzählung auf zwei Controller beweist nicht, dass beide Festplatten stabil übertragen können. Bei der Annahme werden die Aushandlungsrate und Informationen zur Kernel-Neuschulung gespeichert.

## So schreiben Sie die vollständigen Maschinenspezifikationen

Stellen Sie der Außenwelt eine verifizierte Anschlusskombination zur Verfügung, z. B. „Diese Konfiguration verwendet M.2 als Systemfestplatte und die Datenfestplatte wird über die USB-Box angeschlossen.“ Behalten Sie den Überblick über Platinenrevisionen und Bilder, um zu verhindern, dass Kunden die Anzahl der auswählbaren Kanäle zur Gesamtzahl der gleichzeitig verfügbaren Schnittstellen addieren.

## Beispiel für einen gleichzeitigen Schnittstellendatensatz

| Die zu überprüfende Kombination | Überprüfen Sie zuerst die Zeichnungen | Überprüfen Sie den Betriebsstatus erneut |
| --- | --- | --- |
| NVMe und die zweite Festplatte | Ob dieselbe PHY wiederverwendet wird | Ist es stabil, zwei Festplatten gleichzeitig zu lesen und zu beschreiben? |
| USB-Kamera und USB-Festplatte | Ob der Uplink geteilt werden soll | Ob der Frame beim Kopieren von Dateien während der Videoaufnahme gelöscht wird |
| Netzwerkanschluss und Speicher | Verkabelung und Stromversorgung | Ob während der kontinuierlichen Übertragung die Verbindung wiederhergestellt werden soll |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [RK3576 oder RK3588: ArmSoM-Boards für Edge-Linux auswählen](https://blog.armsom.org/de/articles/002-rk3576-vs-rk3588-edge-linux/)
- [Anwenderprojekt ArmSoMNAS: ein modularer mobiler NAS mit Sige7](https://blog.armsom.org/de/articles/armsomnas-sige7-portable-nas/)

## Verwandte Fragen

- [Ein NAS mit zwei Laufwerken auf Raspberry Pi 5 oder ArmSoM Sige7 planen](/de/articles/pi5-sige7-nas-wiring/)
- [Eine M.2-SSD für NanoPi R5S auswählen: Protokoll, Baulänge und Einbauhöhe](/de/articles/friendlyelec-r5s-nvme-length-bus/)
