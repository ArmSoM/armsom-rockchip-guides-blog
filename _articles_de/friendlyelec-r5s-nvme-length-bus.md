---
title: 'Eine M.2-SSD für NanoPi R5S auswählen: Protokoll, Baulänge und Einbauhöhe'
description: M.2 ist Teil der Formfaktorspezifikation, und Sie können nicht allein anhand des Steckplatzfotos beurteilen, ob eine Festplatte verwendbar ist.
excerpt: M.2 ist Teil der Formfaktorspezifikation, und Sie können nicht allein anhand des Steckplatzfotos beurteilen, ob eine Festplatte verwendbar ist. Wenn Sie dem NanoPi R5S Speicher hinzufügen, überprüfen Sie zunächst die entsprechende überarbeitete Version des Steckplatzprotokolls, die unterstützte Größe und die feste Position des Boards und überprüfen Sie dann die Materialinformationen der Festplatte. Der Wechsel zu ArmSoM erfordert ebenfalls eine Überprüfung.
translation_key: friendlyelec-r5s-nvme-length-bus
slug: friendlyelec-r5s-nvme-length-bus
lang: de
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Wenn Sie dem NanoPi R5S Speicher hinzufügen, überprüfen Sie zunächst die entsprechende überarbeitete Version des Steckplatzprotokolls, die unterstützte Größe und die feste Position des Boards und überprüfen Sie dann die Materialinformationen der Festplatte. Der Wechsel zu ArmSoM erfordert ebenfalls eine Überprüfung.

## Geben Sie M.2 und NVMe separat ein

In der Kompatibilitätstabelle werden jeweils die Schlüsselposition, das Busprotokoll, die Plattenlänge, das Schraubenloch, die einseitige oder doppelseitige Seite und der Wärmeableitungsspielraum aufgeführt. M.2 SATA und PCIe NVMe haben unterschiedliche Controller, obwohl sie ähnlich aussehen. Auch die platinenseitige PCIe-Fähigkeit schränkt die Verhandlungsergebnisse ein und die sequentielle Geschwindigkeit auf der Festplattenverpackung kann nur als Referenz dienen.

## Überprüfen Sie zuerst die Identität und installieren Sie dann das Unternehmen

Beginnen Sie mit dem vorhandenen verfügbaren System, lesen Sie die PCIe- und Blockgeräteliste und bestätigen Sie das Festplattenmodell und den Verbindungsstatus. Wenn die neue Festplatte kein Dateisystem hat, wird sie nicht automatisch zu einem freigegebenen Verzeichnis. Bestätigen Sie zunächst die Identität der zu betreibenden Testfestplatte und führen Sie eine unabhängige Sicherung der ursprünglichen Geschäftsdaten durch.

## Herunterfahren und Einschalten erneut testen

Führen Sie typische Lese- und Schreiblasten im endgültigen Gehäuse aus und zeichnen Sie Temperaturen und Anomalien auf. Fahren Sie normal herunter und schalten Sie es aus. Überprüfen Sie dann, ob die Festplatte stabil erkannt wird. Wenn ein Warmstart sichtbar und ein Kaltstart gelegentlich unsichtbar ist, sollten die Stromversorgung und das Timing weiter überprüft werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R5S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R5S)
- [Linux-Kernel-PCI-Geräteschnittstelle](https://docs.kernel.org/PCI/sysfs-pci.html)

## Verwandte Fragen

- [NVMe und SATA auf RK3588 gleichzeitig nutzen: Was zeigt der Schaltplan?](/de/articles/rk3588-combo-phy-concurrency/)
- [Radxa ROCK 5B von NVMe starten: die Rolle des SPI-Bootloaders](/de/articles/radxa-rock5b-spi-nvme-boot-chain/)
