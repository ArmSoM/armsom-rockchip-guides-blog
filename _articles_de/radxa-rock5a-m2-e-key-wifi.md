---
title: Ein M.2-E-Key-Funkmodul für Radxa ROCK 5A auswählen
description: Der Stecker kann eingesteckt werden, und nur das Aussehen und die Tastenpositionsprobleme werden gelöst.
excerpt: Der Stecker kann eingesteckt werden, und nur das Aussehen und die Tastenpositionsprobleme werden gelöst. Wenn Sie sich für die drahtlose Erweiterung ROCK 5A entscheiden, sollten Sie auch die tatsächlich im Steckplatz angeordneten Bus-, Modultreiber-, Antennen- und Chassis-Befestigungspunkte überprüfen. Bei der Auswahl von Erweiterungen für ArmSoM gilt der gleiche Beschaffungsansatz, die Steckplatzfähigkeiten müssen jedoch unabhängig überprüft werden.
translation_key: radxa-rock5a-m2-e-key-wifi
slug: radxa-rock5a-m2-e-key-wifi
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Wenn Sie sich für die drahtlose Erweiterung ROCK 5A entscheiden, sollten Sie auch die tatsächlich im Steckplatz angeordneten Bus-, Modultreiber-, Antennen- und Chassis-Befestigungspunkte überprüfen. Bei der Auswahl von Erweiterungen für ArmSoM gilt der gleiche Beschaffungsansatz, die Steckplatzfähigkeiten müssen jedoch unabhängig überprüft werden.

## Zerlegen Sie Wi-Fi und Bluetooth

Die beiden Funktionen einer Kombinationskarte können unterschiedliche Busse nutzen. Vergleichen Sie die Schnittstellenbeschreibung des Motherboards und das Moduldatenblatt, um die erforderlichen Verbindungen für Wi-Fi bzw. Bluetooth zu notieren. Wenn das drahtlose Netzwerk verfügbar ist, Bluetooth jedoch nicht angezeigt wird, überprüfen Sie zunächst den Bluetooth-Bus und die Firmware, anstatt das Problem auf die Beschädigung der gesamten Karte zurückzuführen.

## Verwenden Sie Aufzählungsinformationen, um Waren zu prüfen

Überprüfen Sie nach dem Einschalten die PCIe- bzw. USB-Gerätelisten und notieren Sie die vom Kernel angeforderte Geräteidentifikation, den gebundenen Treiber und den Firmware-Namen. Wenn die Aufzählung möglich ist, aber keine Verbindung zum Internet hergestellt werden kann, überprüfen Sie die Funkfrequenzeinstellungen sowie die Antennen- und Netzwerkkonfiguration. Führen Sie Busaufzählungs- und Netzwerktests getrennt durch.

## Beschaffung entsprechend der Endnutzungsumgebung

Wenn ein Gerät ein Bluetooth-Peripheriegerät benötigt, das einen Barcode scannt, schließt es tatsächlich die Kopplung ab und sendet einmal kontinuierlich, während Wi-Fi funktioniert. Nur durch die Kombination von WLAN-Durchsatztests kann nicht nachgewiesen werden, dass beide Funktionen in der gesamten Maschine genutzt werden können.

## PCIe- bzw. USB-Unterfunktionen inventarisieren

~~~sh
lspci -nnk
lsusb -t
rfkill list
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [PCIe E Key-Schnittstelle des Radxa ROCK 5A](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux-Kernel-USB-Dokumentation](https://docs.kernel.org/driver-api/usb/index.html)

## Verwandte Fragen

- [Radxa: PCIe-Netzwerkkarte in lspci sichtbar, aber ohne Netzwerkschnittstelle](/de/articles/radxa-pcie-enumerates-no-interface/)
- [WLAN-Abbrüche beim Orange Pi 5B im Metallgehäuse: Antennenposition testen](/de/articles/orange-pi-5b-wifi-cabinet-antenna/)
