---
title: 'Radxa: PCIe-Netzwerkkarte in lspci sichtbar, aber ohne Netzwerkschnittstelle'
description: Der PCIe-Bus kann die Geräteidentifikation lesen, was nur beweist, dass die Verbindung die teilweise Aufzählung abgeschlossen hat.
excerpt: Der PCIe-Bus kann die Geräteidentifikation lesen, was nur beweist, dass die Verbindung die teilweise Aufzählung abgeschlossen hat. Damit Linux eine Netzwerkschnittstelle generieren kann, muss auch der Treiber, der das Gerät unterstützt, erfolgreich gebunden und initialisiert werden. Wenn die ROCK- oder ArmSoM-Erweiterungsnetzwerkkarte nicht angezeigt wird, bewahren Sie zunächst zwei Nachweissätze für das Gerät und den Treiber auf.
translation_key: radxa-pcie-enumerates-no-interface
slug: radxa-pcie-enumerates-no-interface
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Damit Linux eine Netzwerkschnittstelle generieren kann, muss auch der Treiber, der das Gerät unterstützt, erfolgreich gebunden und initialisiert werden. Wenn die ROCK- oder ArmSoM-Erweiterungsnetzwerkkarte nicht angezeigt wird, bewahren Sie zunächst zwei Nachweissätze für das Gerät und den Treiber auf.

## Bindungsbeziehung prüfen

Verwenden Sie lspci -nnk, um Geräte- und Hersteller-IDs, Kandidaten-Kernelmodule und tatsächlich verwendete Treiber aufzuzeichnen. Anschließend prüfen Sie mit ip -br link, ob Schnittstellen mit unterschiedlichen Namen generiert werden. Wenn der Treiber fehlt, führen Sie die Fehlerbehebung anhand der aktuellen Image-Kernel-Konfiguration und Modulversion durch. Wenn es gebunden wurde, überprüfen Sie das Initialisierungsprotokoll und die Firmware-Anfrage.

## Nur die Schnittstelle ausschließen, die entfernt wird

Auf Geräten, auf denen Container oder virtuelle Netzwerke ausgeführt werden, wurden Schnittstellen möglicherweise anderen Netzwerk-Namespaces zugewiesen. Identifizieren Sie zunächst die neue Netzwerkkarte auf dem sauberen System und stellen Sie dann die Geschäftskonfiguration wieder her. Unterscheiden Sie außerdem zwischen „keine Schnittstelle“ und „Schnittstelle vorhanden, aber kein Netzwerkkabel eingesteckt“.

## Bestätigen Sie Geschwindigkeit und Langzeitstabilität

Schließen Sie bekanntermaßen funktionierende Kabel und Switches an und lesen Sie die ausgehandelte Rate, die Fehleranzahl und die langfristigen Übertragungsergebnisse aus. Notieren Sie den Kartentyp, die Chip-ID der Netzwerkkarte, die Treiber- und Kernelversion bei Lieferung, damit eine Grundlage für den späteren Austausch von Netzwerkkarten mit demselben Namen im Einzelhandel besteht.

## Überprüfen Sie die PCIe-Netzwerkkarte und den Treiber

~~~sh
lspci -nnk
ip -br link
journalctl -k -b
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [PCIe E Key-Schnittstelle des Radxa ROCK 5A](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux-Kernel-PCI-Geräteschnittstelle](https://docs.kernel.org/PCI/sysfs-pci.html)

## Verwandte Fragen

- [Ein M.2-E-Key-Funkmodul für Radxa ROCK 5A auswählen](/de/articles/radxa-rock5a-m2-e-key-wifi/)
- [Eine M.2-SSD für NanoPi R5S auswählen: Protokoll, Baulänge und Einbauhöhe](/de/articles/friendlyelec-r5s-nvme-length-bus/)
