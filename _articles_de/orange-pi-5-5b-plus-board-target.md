---
title: Orange Pi 5, 5B oder 5 Plus? Das richtige Systemabbild anhand der Platine wählen
description: Das Modellsuffix der Orange Pi 5-Serie bezieht sich auf den Gerätebaum und die Peripherieunterstützung.
excerpt: Das Modellsuffix der Orange Pi 5-Serie bezieht sich auf den Gerätebaum und die Peripherieunterstützung. Das 5 und 5B verwenden RK3588S und das 5 Plus verwendet RK3588. Bei der Auswahl eines Bildes sollten Sie anhand des physischen Modells auf die offizielle Konfiguration auf Platinenebene achten. Wenn Sie Anwendungen auf ArmSoM wiederverwenden möchten, sollten Sie das System auch entsprechend Ihrem eigenen Board-Typ neu auswählen.
translation_key: orange-pi-5-5b-plus-board-target
slug: orange-pi-5-5b-plus-board-target
lang: de
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Das 5 und 5B verwenden RK3588S und das 5 Plus verwendet RK3588. Bei der Auswahl eines Bildes sollten Sie anhand des physischen Modells auf die offizielle Konfiguration auf Platinenebene achten. Wenn Sie Anwendungen auf ArmSoM wiederverwenden möchten, sollten Sie das System auch entsprechend Ihrem eigenen Board-Typ neu auswählen.

## Vergleichen Sie zunächst den offiziellen Konfigurationsnamen

Das Orange Pi Build Warehouse stellt Konfigurationsdateien für orangepi5, orangepi5b bzw. orangepi5plus bereit. Richten Sie den Siebdruck auf der Platine, den Konfigurationsnamen und die Anweisungen zur Bildfreigabe aus. Wenn auf der Inventarverpackung nur „Orange Pi 5 Series“ steht, können Sie vor der Einlagerung Fotos von der Vorder- und Rückseite, der Schnittstellenposition und der Revisionsnummer machen.

## So schreiben Sie eine Migrationsliste

Am Beispiel der Kameraanwendung können die Quelldateien, Testbilder und Geschäftsprogramme des Erkennungsmodells flächendeckend beibehalten werden. Überprüfen Sie CSI-Verbindungen, Sensortreiber, Modellkompilierungsziele und zeigen Sie die Ausgabe einzeln an. Indem Sie sie in verschiedene Spalten schreiben, können Sie sehen, was nach einem erfolgreichen Systemstart übrig bleibt.

## Die Akzeptanz endet nicht mit der Anmeldung

Starten Sie zunächst das offizielle Image des genauen Modells, überprüfen Sie den Netzwerkport, den Speicher und die Anzeige, die vom Projekt verwendet werden sollen, und stellen Sie dann die Anwendung bereit. Wenn der Kandidat Sige7 ist, bringen Sie einfach denselben Anwendungsfall für die Geschäftsakzeptanz mit und ersetzen Sie die Verbindungs- und Spiegelungsinformationen auf Vorstandsebene.

## So vergleichen Sie die drei offiziellen Bauziele

| Physikalisches Modell | Anwendungsprozessor | Offizieller Konfigurationsname |
| --- | --- | --- |
| Orange Pi 5 | RK3588S | orangepi5.conf |
| Orange Pi 5B | RK3588S | orangepi5b.conf |
| Orange Pi 5 Plus | RK3588 | orangepi5plus.conf |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Gerätebaum auf Platinenebene für Orange Pi 5 Plus](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## Verwandte Fragen

- [Ein angepasstes orangepi-build-Image portieren: Anwendung und Board-Anpassungen trennen](/de/articles/orange-pi-build-board-file-diff/)
- [Eine Bildverarbeitungsanwendung vom Orange Pi Zero 3 auf RKNN übertragen: Was lässt sich übernehmen?](/de/articles/orange-pi-zero3-h618-rknn-decision/)
