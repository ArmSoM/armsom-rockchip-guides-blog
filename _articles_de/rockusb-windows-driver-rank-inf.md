---
title: Warum nutzt Windows nach dem Update des Rockchip Driver Assistant den alten Treiber?
description: Prüfen Sie die INF-Datei der angeschlossenen Platine. Windows vergleicht zuerst den Rang und bei Gleichstand Datum und Version.
excerpt: Prüfen Sie die INF-Datei der angeschlossenen Platine. Windows vergleicht zuerst den Rang und bei Gleichstand Datum und Version.
translation_key: rockusb-windows-driver-rank-inf
slug: rockusb-windows-driver-rank-inf
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- PnPUtil
image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image_alt: Im Beispiel gewinnt das ältere Paket mit dem kleineren Rangwert.
---

## Eine Geräteinstanz auswählen

Lassen Sie das Board im gleichen Downloadmodus. Kopieren Sie im Geräte-Manager unter „Details“ den Geräteinstanzpfad. Fügen Sie ihn auf Nachfrage in ein Terminal mit Administratorrechten ein. Ab Windows 10 Version 2004 liefert der erste Aufruf die Drittanbieterpakete, der zweite die Treffer für diese Instanz.

```powershell
pnputil /enum-drivers
$id = Read-Host 'Device instance path'
pnputil /enum-devices /instanceid "$id" /drivers
```

## Zwei OEM-Namen richtig lesen

Angenommen, `oem14.inf` und `oem37.inf` liegen im Treiberspeicher. Das zweite Paket ist neuer, das erste hat den kleineren Rangwert und gewinnt. Die Grafik vereinfacht die Zahlen. Im Prüfbericht sollten die vollständigen Hexadezimalwerte stehen.

![Im Beispiel gewinnt das ältere Paket mit dem kleineren Rangwert.](/assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp)

*Im Beispiel gewinnt das ältere Paket mit dem kleineren Rangwert.*

## Die aktive Version dokumentieren

Erfassen Sie Anbieter, Datum und Version auf der Registerkarte „Treiber“ sowie den INF-Namen unter „Details“ gemeinsam mit dem Instanzpfad. Fehlt das neue Paket unter den Kandidaten, prüfen Sie Hardware-IDs, Systemarchitektur und Downloadmodus.

Prüfen Sie nacheinander den Eintrag im Treiberspeicher, die Übereinstimmung mit der Instanz und den Rang. Beim ersten Schritt hilft das Installationsprotokoll, beim zweiten die Hardware-ID. Testen Sie danach die Erkennung in RKDevTool.

**Ist `oem14.inf` auf zwei PCs dasselbe Paket?**

Windows vergibt die Nummer lokal. Vergleichen Sie zwischen Prüfplätzen den ursprünglichen INF-Namen, Anbieter, Datum und Version. Bewahren Sie die Werte eines funktionierenden Prüfplatzes als Referenz auf.

## Quellen und weiterführende Artikel

- [Rockchip Driver Assistant ist installiert. Warum erkennt RKDevTool das Board nicht?](/de/articles/rockusb-windows-setupapi-log/)
- [DriverAssitant 5.13: Rockusb- und ADB-Treiber unter Windows](/de/articles/rockchip-tool-driver-assistant/)
- [Microsoft · Driver selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-the-driver-selection-process)
- [Microsoft · PnPUtil](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
