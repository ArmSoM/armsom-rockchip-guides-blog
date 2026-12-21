---
title: "SDDiskTool meldet Erfolg. Läuft auf dem Rockchip-Board tatsächlich die neue Firmware?"
description: "Eine SD-Upgrade-Karte mit altem und neuem Build, Zielmedium und einem Kaltstart ohne Karte abnehmen."
excerpt: "Eine SD-Upgrade-Karte mit altem und neuem Build, Zielmedium und einem Kaltstart ohne Karte abnehmen."
translation_key: "sddisktool-upgrade-card-handoff"
slug: "sddisktool-upgrade-card-handoff"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["SDDiskTool", "Rockchip", "Firmware", "Werksprüfung"]
image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image_alt: "SD-Upgrade-Karte erstellen und Build ohne Karte prüfen"
---

Eine Erfolgsmeldung von SDDiskTool bestätigt den Schreibvorgang am PC. Für die Auslieferung zählt, welche Version auf dem Board läuft, nachdem die Karte entfernt und die Versorgung neu eingeschaltet wurde. Legen Sie diesen Test vor dem Versand fest, besonders wenn das Einstecken der Karte den internen Speicher überschreiben kann.

![SD-Upgrade-Karte erstellen und Build ohne Karte prüfen](/assets/guides-20261208/sd-upgrade-en.webp)

## Jede Karte mit ihrem Zweck kennzeichnen

| Werkzeugmodus | Erwartetes Verhalten | Zu dokumentieren |
| --- | --- | --- |
| SD Boot | Ein unterstütztes System von der Karte starten | Kennung des Kartenimages und erwartetes Verhalten ohne Karte |
| Upgrade Firmware | Produktspezifisches Update auf das Zielmedium schreiben | Alter und neuer Build, Abschlusssignal und Ergebnis ohne Karte |
| PCBA Test | Passende Werksprüfung starten | Prüfmittelversion, Prüfschritte und Ergebnisse |

Prüfen Sie im Board- und BSP-Handbuch, ob der Modus unterstützt wird. Bewahren Sie Werkzeugversion, vollständigen Dateinamen und veröffentlichte Prüfsumme auf. Heißt jedes Paket `update.img`, vergleichen Sie die Herstellerangabe unter Windows mit dem Ergebnis von `Get-FileHash -Algorithm SHA256 .\update.img`. [SDDiskTool bei ArmSoM](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/sd-disk-tool) · [Betriebsarten von SDDiskTool](/de/articles/rockchip-tool-sd-disk-tool/)

## Eine unterscheidbare Build-Kennung wählen

Verwenden Sie ein Testboard, dessen Inhalt überschrieben werden darf. Erfassen Sie Revision, vorhandenen Build, zu erhaltende Daten und Wiederherstellungsweg. Unter Android eignet sich `adb shell getprop ro.build.fingerprint`, wenn jede Ausgabe einen eigenen Fingerprint hat. Ist unter Linux `/etc/os-release` in beiden Images gleich, wählen Sie die Produkt-Release-ID oder die Version eines bekannten Pakets. Der Startbildschirm allein verrät wenig.

## Drei Zeitpunkte protokollieren

1. Vor dem Einstecken alte Kennung auslesen, serielle Konsole anschließen und zu erhaltende Testdaten sichern.
2. Während des Updates Zielmedium und Abschlusssignal laut Board-Handbuch festhalten. Bis zum Ende des Schreibens die Versorgung aufrechterhalten.
3. Nach Anleitung herunterfahren, Karte entfernen, kalt starten und die Kennung erneut lesen. Eine Funktion der neuen Version und die zu erhaltenden Einstellungen prüfen.

Erscheint die neue Version nur mit eingelegter Karte, vergleichen Sie Modus, Startprotokoll und tatsächlich beschriebenes Medium. Scheitert der erste Start ohne Karte, sichern Sie dessen Log. Ein sofortiger neuer Schreibversuch kann den besten Hinweis auf Partitionslayout oder Bootreihenfolge verdecken.
