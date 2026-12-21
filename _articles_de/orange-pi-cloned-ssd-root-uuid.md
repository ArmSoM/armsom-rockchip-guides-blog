---
title: 'Orange Pi von SD auf SSD geklont: Von welchem Laufwerk läuft Linux?'
description: Das bloße Anschließen einer neuen Festplatte und die Möglichkeit, sie zu booten, bedeutet nicht unbedingt, dass das Root-Dateisystem von der neuen Festplatte stammt.
excerpt: Das bloße Anschließen einer neuen Festplatte und die Möglichkeit, sie zu booten, bedeutet nicht unbedingt, dass das Root-Dateisystem von der neuen Festplatte stammt. Der Bootloader, der Kernel und das Root-Dateisystem können jeweils von unterschiedlichen Medien stammen, und ein vollständiger Festplattenklon kopiert möglicherweise dieselbe Partitions-ID. Nach Abschluss der Orange Pi- oder ArmSoM-Speichermigration müssen Sie Schicht für Schicht bestätigen.
translation_key: orange-pi-cloned-ssd-root-uuid
slug: orange-pi-cloned-ssd-root-uuid
lang: de
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Der Bootloader, der Kernel und das Root-Dateisystem können jeweils von unterschiedlichen Medien stammen, und ein vollständiger Festplattenklon kopiert möglicherweise dieselbe Partitions-ID. Nach Abschluss der Orange Pi- oder ArmSoM-Speichermigration müssen Sie Schicht für Schicht bestätigen.

## Finden Sie heraus, welches Objekt gemountet wird

Verwenden Sie findmnt /, um die Root-Mount-Quelle anzuzeigen, und verwenden Sie dann lsblk -o NAME,MODEL,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS, um die physischen Medien zuzuordnen. Wenn im lsblk des aktuellen Systems ein Feld fehlt, können Sie das Feld entfernen und erneut überprüfen. Halten Sie die Logos der Originalkarte und der neuen Festplatte nebeneinander.

## Identifizieren „scheinbar erfolgreicher“ Situationen

Wenn zwei Dateisysteme denselben UUID haben, kann das System bei der Suche nach Identifikation auf ein anderes Medium als erwartet stoßen. Sichern Sie zunächst, welche Kennung für die Boot-Konfiguration verwendet wird, und synchronisieren und aktualisieren Sie dann nach der Anpassung die entsprechenden Start- und Mount-Konfigurationen. Vermeiden Sie es, während der Fehlerbehebung beim Einschalten Änderungen an der einzigen verfügbaren Originalkarte vorzunehmen.

## Notieren Sie jeweils zwei Ergebnisse

Überprüfen Sie unter der vom Gerät unterstützten Starttopologie den Speicherort des Root-Dateisystems und des Startmediums, von dem der Start abhängt. Wenn das Design ursprünglich das Booten auf der Karte und das Laufen auf der SSD erfordert, sollte beides deutlich auf dem Wartungsauftrag gekennzeichnet werden, um ein versehentliches Herausziehen der Bootkarte vor Ort zu vermeiden.

## Überprüfen Sie die laufende Root-Partition und die Geräteidentifikation

~~~sh
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,MODEL,SIZE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [lsblk manueller Quellcode von Util-Linux](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)
- [Offizielles Orange Pi-System-Build-Warehouse](https://github.com/orangepi-xunlong/orangepi-build)

## Verwandte Fragen

- [Radxa ROCK 5B von NVMe starten: die Rolle des SPI-Bootloaders](/de/articles/radxa-rock5b-spi-nvme-boot-chain/)
- [Orange Pi findet rootfs nach dem SD-Kartenwechsel nicht: das Bootprotokoll auswerten](/de/articles/orange-pi-sd-boot-rootfs-panic/)
