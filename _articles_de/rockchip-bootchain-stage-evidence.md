---
title: 'Rockchip bleibt beim Bootlogo stehen: die betroffene Startphase im seriellen Log finden'
description: Das gleiche statische Boot-Image kann mehrere Boot-Stufen abdecken.
excerpt: Das gleiche statische Boot-Image kann mehrere Boot-Stufen abdecken. Wenn das Rockchip-Board nach dem Bildwechsel auf dem Logo-Bildschirm stoppt, speichern Sie zunächst die vollständige Aufzeichnung der seriellen Schnittstelle vom Einschaltvorgang an und markieren Sie die letzten identifizierbaren Informationen. Dies ist effektiver als das Ändern des Bootloaders, wenn Sie ein statisches Foto sehen.
translation_key: rockchip-bootchain-stage-evidence
slug: rockchip-bootchain-stage-evidence
lang: de
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Wenn das Rockchip-Board nach dem Bildwechsel auf dem Logo-Bildschirm stoppt, speichern Sie zunächst die vollständige Aufzeichnung der seriellen Schnittstelle vom Einschaltvorgang an und markieren Sie die letzten identifizierbaren Informationen. Dies ist effektiver als das Ändern des Bootloaders, wenn Sie ein statisches Foto sehen.

## Identifizieren Sie drei Knotenpunkte

Das früheste Laden und die Speicherinitialisierung, die U-Boot-Lese-Startkonfiguration und das Kernel-Mounting des Root-Dateisystems erfordern jeweils unterschiedliche Beweise. Wenn Sie den Kernel-Erkennungsspeicher bereits sehen können, überprüfen Sie zunächst die Identifizierung der Root-Partition und den Treiber. Auch wenn überhaupt keine Ausgabe erfolgt, sollten Sie zunächst den Pegel, die Baudrate und die Verkabelung bestätigen.

## Nur eine Startbedingung ändern

Bewahren Sie die verfügbaren Originalmedien auf und verwenden Sie dann dasselbe Netzteil und dieselbe serielle Anschlussleitung, um das vollständige, vom Hersteller freigegebene Image für den genauen Platinentyp zu testen. Notieren Sie die Revisionsnummer der Platine, das Startmedium und den Image-Verifizierungswert. Auch wenn die Dateinamen der Ladekomponenten auf verschiedenen Plattformen ähnlich sind, muss entsprechend der Release-Kombination auf sie zugegriffen werden.

## Was ist dem Fragebogen beizufügen?

Im Anhang finden Sie das vollständige Kaltstartprotokoll, den letzten erfolgreichen Meilenstein, die fehlgeschlagene Konfiguration und die Steuerungskonfiguration. Wenn nur die letzte Zeile abgefangen wird, können früher aufgetretene Uhr-, Speicher- oder Gerätebaumalarme übersehen werden, was es für Betreuer schwierig macht, sie zu reproduzieren.

## Board-Dokumentation und Quellen

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-cm5) · [CM5 · Produktseite](https://www.armsom.org/cm5)
- [Rockchip-Boot-Firmware und -Tools](https://github.com/rockchip-linux/rkbin)
- [ArmSoM × Armbian: vom passenden Image zum ersten Linux-Projekt](https://blog.armsom.org/de/articles/armsom-armbian-getting-started/)

## Verwandte Fragen

- [Orange Pi findet rootfs nach dem SD-Kartenwechsel nicht: das Bootprotokoll auswerten](/de/articles/orange-pi-sd-boot-rootfs-panic/)
- [Radxa ROCK 5B von NVMe starten: die Rolle des SPI-Bootloaders](/de/articles/radxa-rock5b-spi-nvme-boot-chain/)
