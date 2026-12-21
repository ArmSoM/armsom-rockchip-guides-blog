---
title: Von Raspberry Pi Imager zum passenden Rockchip-Systemabbild
description: Das Kartenschreibprogramm zeigt einen Erfolg, der nur beweist, dass die angegebenen Bytes auf das Medium geschrieben wurden.
excerpt: Das Kartenschreibprogramm zeigt einen Erfolg, der nur beweist, dass die angegebenen Bytes auf das Medium geschrieben wurden. Beim Umstieg von Raspberry Pi auf Sige5 muss zunächst überprüft werden, für welches Board die Datei bestimmt ist, welches Boot-Medium vorbereitet ist und welche Schreibmethode in den Versionshinweisen angegeben ist. Durch diese Prüfung kann vermieden werden, dass der Startfehler mit einer beschädigten SD-Karte verwechselt wird.
translation_key: pi-imager-to-rockchip-image-identification
slug: pi-imager-to-rockchip-image-identification
lang: de
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Beim Umstieg von Raspberry Pi auf Sige5 muss zunächst überprüft werden, für welches Board die Datei bestimmt ist, welches Boot-Medium vorbereitet ist und welche Schreibmethode in den Versionshinweisen angegeben ist. Durch diese Prüfung kann vermieden werden, dass der Startfehler mit einer beschädigten SD-Karte verwechselt wird.

## Unterscheiden Sie zwei Arten von Liefergegenständen

Das Disk-Image für die gesamte Karte weist normalerweise das beschriebene Partitionslayout auf, und das Upgrade-Paket des Herstellers erfordert möglicherweise spezielle Tools zum Parsen. Die gleiche Erweiterung reicht nicht aus, um die beiden zu unterscheiden. Öffnen Sie die Versionshinweise, um den Dateinamen, das Platinenmodell und das Medium zu überprüfen. Notieren Sie sich den Prüfwert der Quelldatei, bevor Sie die Datei dekomprimieren oder schreiben.

## Hinterlassen Sie eine Referenz für den ersten Start

Behalten Sie die ursprüngliche Raspberry Pi-Karte und verwenden Sie leere Karten, um ein Zielplatinensystem zu erstellen. Schließen Sie beim ersten Einschalten nur die erforderlichen Peripheriegeräte an und zeichnen Sie die erste gültige Meldung auf, die auf dem seriellen Anschluss oder dem Bildschirm erscheint. Wenn bereits ein Kernel-Protokoll vorhanden ist, sollte der nächste Schritt darin bestehen, das Root-Dateisystem und die Dienste zu überprüfen, anstatt das Image von Grund auf neu zu schreiben.

## Archivieren Sie eine Wiederherstellungskarte

Schreiben Sie nach Erfolg die Bildquelle, den Prüfwert, das Startmedium und die Board-Version, die zusammen angemeldet werden können. Anwendungskonfigurationen werden selektiv aus Altsystemen migriert. Wenn die nächste Charge von Geräten unterschiedliche Speicherkapazitäten verwendet, können sie auf diese Weise immer noch anhand einer bekannten bootfähigen Basislinie überprüft werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Installationsanleitung für das Raspberry Pi-System](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [ArmSoM × Armbian: vom passenden Image zum ersten Linux-Projekt](https://blog.armsom.org/de/articles/armsom-armbian-getting-started/)
- [Offizielle Quelldatei des Raspberry Pi-Installationsdokuments](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/getting-started/install.adoc)

## Verwandte Fragen

- [Rockchip bleibt beim Bootlogo stehen: die betroffene Startphase im seriellen Log finden](/de/articles/rockchip-bootchain-stage-evidence/)
- [Die Wiederherstellung eines Orange-Pi-eMMC-Backups testen](/de/articles/orange-pi-emmc-backup-restorability/)
