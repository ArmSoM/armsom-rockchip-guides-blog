---
title: 'Radxa ROCK 5B von NVMe starten: die Rolle des SPI-Bootloaders'
description: In der von Radxa offiziell beschriebenen unabhängigen NVMe-Boot-Lösung ROCK 5B speichert SPI NOR das Boot-Programm und SSD speichert das System.
excerpt: In der von Radxa offiziell beschriebenen unabhängigen NVMe-Boot-Lösung ROCK 5B speichert SPI NOR das Boot-Programm und SSD speichert das System. Ein gutes Image für die SSD zu schreiben ist nur ein Teil der Geschichte. Bei der Beurteilung „Booten von NVMe nicht möglich“ sollten Sie zunächst herausfinden, wo die Boot-Kette stoppt.
translation_key: radxa-rock5b-spi-nvme-boot-chain
slug: radxa-rock5b-spi-nvme-boot-chain
lang: de
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Ein gutes Image für die SSD zu schreiben ist nur ein Teil der Geschichte. Bei der Beurteilung „Booten von NVMe nicht möglich“ sollten Sie zunächst herausfinden, wo die Boot-Kette stoppt.

## Lassen Sie die serielle Schnittstelle zwei Fragen beantworten

Kaltstart, um zu sehen, ob ein früher Start angezeigt wird und ob NVMe-Geräte erkannt werden können. Wenn Sie die SSD nach dem Einstieg in Linux mithilfe einer SD-Karte sehen können, bedeutet dies, dass diese Betriebsumgebung darauf zugreifen kann. Dies beweist nicht, dass der Bootloader in SPI auch von dieser Festplatte booten kann.

## Markieren Sie, woher jeder Absatz kommt

Notieren Sie die Boot-Programmversion, die Kernel-Quelle, den Speicherort der Root-Partition und das genaue Festplattenmodell. Lässt sich die Karte booten, lässt sich die Karte aber nicht entfernen, prüfen Sie zunächst, ob das Bootprogramm von der Karte ausgeliehen ist oder die Root-Partition auch von der Karte stammt. Vor dem Ersetzen des Startprogramms sollten die Anweisungen des Herstellers und die verfügbaren Wiederherstellungsmedien aufbewahrt werden.

## Wie man diese Erfahrung überträgt

Das gleiche Boot-Chain-Diagramm kann auch auf anderen RK3588-Boards gezeichnet werden, allerdings sollten die SPI-Konfiguration, Tools und Images vom entsprechenden Hersteller übernommen werden. Welche Lösung Sige7 verwendet, muss anhand der Startanleitung des eigenen Board-Typs überprüft werden.

## Karteneinschub und Kartenentnahme werden getrennt erfasst

| Teststatus | Die nützlichsten Fakten |
| --- | --- |
| Kaltstart der Karte | Wer stellt den Boot bereit und woher kommt die Root-Partition? |
| Installieren Sie nur NVMe-Kaltstart | Kann der frühe Start die Festplatte finden? |
| Linux läuft | Welche NVMe kann das aktuelle System auflisten? |
| Wiederherstellung nach Stromausfall | Ob weiterhin mit der vorgegebenen Kombination begonnen werden soll |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Offizielle FAQ zu Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Rockchip-Boot-Firmware und -Tools](https://github.com/rockchip-linux/rkbin)

## Verwandte Fragen

- [Orange Pi von SD auf SSD geklont: Von welchem Laufwerk läuft Linux?](/de/articles/orange-pi-cloned-ssd-root-uuid/)
- [Radxa ROCK 5B startet nicht von SD: Maskrom und Loader unterscheiden](/de/articles/radxa-maskrom-loader-enumeration/)
