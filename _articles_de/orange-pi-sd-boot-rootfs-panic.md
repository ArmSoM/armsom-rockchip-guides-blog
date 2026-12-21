---
title: 'Orange Pi findet rootfs nach dem SD-Kartenwechsel nicht: das Bootprotokoll auswerten'
description: An der seriellen Schnittstelle sind Kernel-Informationen erschienen, die darauf hinweisen, dass ein Teil der Boot-Kette gelöscht wurde.
excerpt: An der seriellen Schnittstelle sind Kernel-Informationen erschienen, die darauf hinweisen, dass ein Teil der Boot-Kette gelöscht wurde. Wenn das Root-Dateisystem nicht gemountet werden kann, vergleichen Sie zunächst das durch die Startparameter angegebene Objekt mit dem vom Kernel tatsächlich erkannten Speicher. Dieses Urteil gilt auch für ähnliche Fehler bei der Bereitstellung derselben Anwendung auf ArmSoM.
translation_key: orange-pi-sd-boot-rootfs-panic
slug: orange-pi-sd-boot-rootfs-panic
lang: de
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Wenn das Root-Dateisystem nicht gemountet werden kann, vergleichen Sie zunächst das durch die Startparameter angegebene Objekt mit dem vom Kernel tatsächlich erkannten Speicher. Dieses Urteil gilt auch für ähnliche Fehler bei der Bereitstellung derselben Anwendung auf ArmSoM.

## Vergleichen Sie zwei Namen

Kopieren Sie den Wert nach root= aus dem Protokoll und sehen Sie sich dann die Zielmedienpartition, das Dateisystem und die Identifikation von einem unabhängigen bootfähigen Wiederherstellungssystem an. Wenn Sie PARTUUID verwenden, vergleichen Sie es mit der Partitions-ID. Wenn Sie UUID verwenden, vergleichen Sie es mit der Dateisystem-ID. Die beiden sehen ähnlich aus, haben aber unterschiedliche Verwendungszwecke.

## Finden Sie heraus, zu welcher Schicht der Fehler gehört

Auch das Kartengerät wird nicht angezeigt. Überprüfen Sie zunächst den Platinentyp, die Stromversorgung, den Controller und die Medien. Wenn Sie die Partition gesehen haben, die ID jedoch nicht übereinstimmt, überprüfen Sie den Vorgang des Spiegelns oder der Neupartitionierung. Wenn die Partitionen übereinstimmen und der Mount fehlschlägt, werden der Dateisystemtyp und die Module, die ihn unterstützen, erneut überprüft.

## Bewahren Sie die alte Karte zum Vergleich auf

Starten Sie die Originalkarte und die neue Karte jeweils auf derselben Platine und derselben Stromversorgung und speichern Sie die beiden Protokolle bis zur ersten Meinungsverschiedenheit. Führen Sie nach der Reparatur mindestens einen Kaltstart mit vollständigem Stromausfall durch, um eine vorübergehende Ausleihe alter Medien während des Tests auszuschließen.

## Sehen Sie sich die Medienidentifikation in einem bootfähigen Linux-Wiederherstellungssystem an

~~~sh
lsblk -o NAME,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Offizielles Orange Pi-System-Build-Warehouse](https://github.com/orangepi-xunlong/orangepi-build)
- [lsblk manueller Quellcode von Util-Linux](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)

## Verwandte Fragen

- [Orange Pi von SD auf SSD geklont: Von welchem Laufwerk läuft Linux?](/de/articles/orange-pi-cloned-ssd-root-uuid/)
- [Rockchip bleibt beim Bootlogo stehen: die betroffene Startphase im seriellen Log finden](/de/articles/rockchip-bootchain-stage-evidence/)
