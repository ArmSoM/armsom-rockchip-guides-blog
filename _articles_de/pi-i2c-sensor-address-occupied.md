---
title: I²C-Sensor vom Raspberry Pi am Sige5 erkannt, aber ohne Temperaturwert
description: Es gibt eine Antwort auf dem Bus, der Treiber ist gebunden und die korrekte Temperatur kann abgelesen werden, das sind drei unabhängige Schlussfolgerungen.
excerpt: Es gibt eine Antwort auf dem Bus, der Treiber ist gebunden und die korrekte Temperatur kann abgelesen werden, das sind drei unabhängige Schlussfolgerungen. Bei der Migration einer Raspberry Pi-Sonde kann das Einbringen des genauen Sensormodells, der Adress-Jumper und des Treibernamens in die neue Platine die Zeit reduzieren, die für das Erraten von Fehlern nur anhand einer Hexadezimaladresse aufgewendet wird.
translation_key: pi-i2c-sensor-address-occupied
slug: pi-i2c-sensor-address-occupied
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Bei der Migration einer Raspberry Pi-Sonde kann das Einbringen des genauen Sensormodells, der Adress-Jumper und des Treibernamens in die neue Platine die Zeit reduzieren, die für das Erraten von Fehlern nur anhand einer Hexadezimaladresse aufgewendet wird.

## Identifizieren Sie zunächst, wer das Gerät verwendet

Verwenden Sie i2cdetect -l, um den vom System offengelegten Adapter zu überprüfen und die tatsächliche Verkabelung anhand des Platinenhandbuchs zu überprüfen. Die Adresse wurde möglicherweise vom Kernel-Treiber belegt. Überprüfen Sie in diesem Fall zunächst die vom Treiber bereitgestellte hwmon- oder IIO-Schnittstelle. Bei statusempfindlichen oder sensiblen Geräten sollten die im Datenblatt angegebenen Register gelesen werden, um ein zufälliges Scannen zu vermeiden.

## Von einer Lesung zur Einheit

Wenn beispielsweise in der oberen Schichtanwendung 25.000 als 25.000 °C angezeigt werden, liegt das Problem möglicherweise in der Umrechnung von Milligrad Celsius. Überprüfen Sie zunächst die Einheit des entsprechenden Attributs und speichern Sie dann den Originalwert, das Umrechnungsergebnis und die Referenztemperatur nebeneinander. Eine korrekte Adresse kann die Überprüfung der Geräteidentität und Reichweite nicht ersetzen.

## Stellen Sie fest, ob die Reparatur wirksam ist

Probenahme in zwei Zuständen: Umgebungstemperatur und Temperatur und Temperatur, Überprüfung der numerischen Änderungsrichtung und des Aktualisierungszyklus. Lesen Sie es nach einem Stromausfall erneut und starten Sie es neu, um sicherzustellen, dass die Gerätebaumdeklaration, die Adresseinstellungen und die Anwendungsberechtigungen alle mit dem System wiederhergestellt werden können.

## Adapter und registrierte Geräte anzeigen

~~~sh
i2cdetect -l
ls /sys/bus/i2c/devices/
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Raspberry Pi Hardware- und Systemkonfiguration](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Linux-Kernel-I²C-Benutzerraumschnittstelle](https://docs.kernel.org/i2c/dev-interface.html)

## Verwandte Fragen

- [Warum ein SPI-Display vom Raspberry Pi auf Rockchip trotz spidev dunkel bleibt](/de/articles/pi-spi-lcd-driver-binding/)
- [Hardware-Einstellungen aus Radxa rsetup auf ArmSoM nachbilden](/de/articles/radxa-rsetup-overlay-equivalent/)
