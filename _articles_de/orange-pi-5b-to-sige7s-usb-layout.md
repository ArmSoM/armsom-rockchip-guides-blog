---
title: USB-Geräte vom Orange Pi 5B am Sige7S gemeinsam testen
description: Beide Platinen verwenden RK3588S, aber die USB-Verbindung außerhalb des Gehäuses wird durch das jeweilige Design auf Platinenebene bestimmt.
excerpt: Beide Platinen verwenden RK3588S, aber die USB-Verbindung außerhalb des Gehäuses wird durch das jeweilige Design auf Platinenebene bestimmt. Der Scanner, die Kamera und die USB-Festplatte können jeweils unabhängig voneinander verwendet werden und es ist nicht zu erwarten, dass alle drei gleichzeitig funktionieren. Bevor Sie die Platine austauschen, sollten Sie die tatsächlichen Ports und die Uplink-Topologie zeichnen.
translation_key: orange-pi-5b-to-sige7s-usb-layout
slug: orange-pi-5b-to-sige7s-usb-layout
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

Der Scanner, die Kamera und die USB-Festplatte können jeweils unabhängig voneinander verwendet werden und es ist nicht zu erwarten, dass alle drei gleichzeitig funktionieren. Bevor Sie die Platine austauschen, sollten Sie die tatsächlichen Ports und die Uplink-Topologie zeichnen.

## Gruppieren Sie Peripheriegeräte nach Unternehmen

Beachten Sie zunächst die Stromversorgung, die Spitzenbandbreite und die Verzögerungsanforderungen jedes Peripheriegeräts. Verwenden Sie lsusb -t auf den beiden Platinen, um aufzuzeichnen, mit welchem ​​Controller oder Hub das Gerät verbunden ist und wie hoch die Aushandlungsrate ist. Gehäusefarbe und Steckerform sind kein Ersatz für Aufzählungsergebnisse.

## Der Moment, in dem sich Fertigungsvorgänge überschneiden

Lassen Sie die Kamera sammeln, schreiben Sie die Testdatei auf die USB-Festplatte und lesen Sie gleichzeitig kontinuierlich den Scanner. Zeichnen Sie Bildausfälle der Kamera auf, geben Sie falsche Negative ein, setzen Sie USB zurück und überprüfen Sie Dateien. Wenn die einzelnen Tests erfolgreich sind, der gleichzeitige Test jedoch abnormal ist, ändern Sie den Port oder verwenden Sie zum Vergleich ein unabhängig mit Strom versorgtes Peripheriegerät.

## Zuordnungskarte für Zustellports

Zeichnen Sie ein Bild der vorbeifahrenden Kombination und kalibrieren Sie den physischen Standort, z. B. „Die Kamera befindet sich in der Nähe des Netzwerkanschlusses“. Überprüfen Sie nach dem Austausch des Hubs oder des vorderen Verlängerungskabels des Gehäuses erneut. Sie können nicht einfach den Board-Namen verwenden, um die Portanordnung der vorherigen Version fortzusetzen.

## Listen Sie die USB-Topologie auf und fügen Sie dann die Geschäftsperipheriegeräte ein

~~~sh
lsusb -t
journalctl -k -b
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7s) · [Sige7S · Produktseite](https://www.armsom.org/sige7s)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Linux-Kernel-USB-Dokumentation](https://docs.kernel.org/driver-api/usb/index.html)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Verwandte Fragen

- [Raspberry Pi 5 startet mit USB-Laufwerk neu: Netzteil oder Gehäuse?](/de/articles/pi5-usb-ssd-power-transients/)
- [WLAN-Abbrüche beim Orange Pi 5B im Metallgehäuse: Antennenposition testen](/de/articles/orange-pi-5b-wifi-cabinet-antenna/)
