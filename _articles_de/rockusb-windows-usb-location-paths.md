---
title: 'Zwei Rockchip-Boards mit gleichem Windows-Gerätenamen: Welcher USB-Port gehört zu welchem Board?'
description: Eine einmal mit nur einem Board erstellte Portzuordnung hilft beim Anschluss des zweiten RockUSB-Geräts.
excerpt: Eine einmal mit nur einem Board erstellte Portzuordnung hilft beim Anschluss des zweiten RockUSB-Geräts.
translation_key: rockusb-windows-usb-location-paths
slug: rockusb-windows-usb-location-paths
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- USB
image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image_alt: Zwei Prüfplätze am selben Host mit beispielhaften Pfadenden USB(1) und USB(2).
---

## Eine Buchse zuordnen

Zwei Boards im gleichen Downloadmodus können denselben Treiber und Gerätenamen haben. Zunächst nur Station A anschließen. Im Geräte-Manager unter Eigenschaften und Details den Geräteinstanzpfad sowie die Standortpfade erfassen. Der Instanzpfad kennzeichnet die aktuelle Geräteinstanz. Die Standortpfade beschreiben ihre Position im Gerätebaum des Hosts.

## Die Zuordnung prüfen

Ohne laufenden Schreibvorgang dasselbe Board von A nach B umstecken und beide Eigenschaften erneut lesen. USB(1) und USB(2) zeigen in der Grafik nur beispielhafte Pfadenden. Im Protokoll die vollständigen Pfade speichern. Anschließend das zweite Board an A stecken und beide Geräte den Buchsen zuordnen.

![Zwei Prüfplätze am selben Host mit beispielhaften Pfadenden USB(1) und USB(2).](/assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp)

*Zwei Prüfplätze am selben Host mit beispielhaften Pfadenden USB(1) und USB(2).*

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB*' } |
    Select-Object FriendlyName, InstanceId
$id = Read-Host 'InstanceId'
(Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_LocationPaths').Data
```

## Den Prüfplatz dokumentieren

Host, Hub, Buchse, aktuelle Instanz und Platinenkennzeichnung zusammen erfassen. Nach einem Dockwechsel die Zuordnung wiederholen. Auch ein Moduswechsel kann eine neue Geräteinstanz erzeugen. Zeigt das Werkzeug nur Zielnummern, deren Bedeutung zuerst mit einem einzelnen Board prüfen.

Eine zweite Person kann A anhand der Tabelle bestimmen und im Ruhezustand abziehen. Verschwindet ein anderer Eintrag als erwartet, prüfen, ob zuvor eine andere Funktion desselben USB-Geräts ausgewählt wurde.

**Was muss beim Tausch zweier Boards mitwandern?**

Alle Übertragungen anhalten und die mit A und B beschrifteten Boards tauschen. Bleibt der vollständige Gerätepfad an der Buchse, während das Etikett mitwandert, lässt sich der Prüfplatz anhand des Pfads auswählen. Die Seriennummer vom Board ablesen. Nach einem Hubtausch die Zuordnung erneut prüfen.

## Quellen und weiterführende Lektüre

- [Microsoft · DEVPKEY_Device_LocationPaths](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-locationpaths)
- [Microsoft · Get-PnpDeviceProperty](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdeviceproperty?view=windowsserver2025-ps)
- [Rockchip Driver Assistant ist installiert. Warum erkennt RKDevTool das Board nicht?](/de/articles/rockusb-windows-setupapi-log/)
