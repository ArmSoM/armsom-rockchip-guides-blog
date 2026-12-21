---
title: 'Ein FriendlyWrt-Gateway auf Ersatzhardware wiederherstellen: Was ins Backup gehört'
description: Ein konfigurationskomprimiertes Paket kann möglicherweise Routing-Regeln wiederherstellen, enthält jedoch möglicherweise nicht die ursprünglich installierten Plug-Ins, privaten Zertifikate oder gerätespezifischen Dateien.
excerpt: Ein konfigurationskomprimiertes Paket kann möglicherweise Routing-Regeln wiederherstellen, enthält jedoch möglicherweise nicht die ursprünglich installierten Plug-Ins, privaten Zertifikate oder gerätespezifischen Dateien. Bei der Vorbereitung einer NanoPi-Backup-Maschine sollten Sie definieren, welche Geschäftsfunktionen wiederhergestellt werden sollen, und dann überprüfen, ob die entsprechende Systemversion, das entsprechende Paket und die entsprechende Konfiguration verfügbar sind.
translation_key: nanopi-friendlywrt-restore-cold-spare
slug: nanopi-friendlywrt-restore-cold-spare
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Bei der Vorbereitung einer NanoPi-Backup-Maschine sollten Sie definieren, welche Geschäftsfunktionen wiederhergestellt werden sollen, und dann überprüfen, ob die entsprechende Systemversion, das entsprechende Paket und die entsprechende Konfiguration verfügbar sind.

## Inventar aus drei Arten von Materialien

Die erste Kategorie ist ein bootfähiges Abbild des exakten Formfaktors, die zweite Kategorie ist das Installationspaket und die Konfiguration und die dritte Kategorie ist die kontrollierte Speicherung von Anmeldeinformationen und Geräteidentität. Finden Sie heraus, welche Dateien tatsächlich im Backup-Tool enthalten sind und überprüfen Sie, ob die entsprechenden Pakete in der Wiederherstellungsumgebung verfügbar sind. Verschiedene Board-Typen oder Hauptversionen sollten separat überprüft werden.

## Üben Sie an Offline-Arbeitsplätzen

Verwenden Sie die Backup-Maschine und den Isolationsschalter, um die Wiederherstellung abzuschließen, und greifen Sie gemäß dem physischen Portdiagramm auf einen Test-Client zu. Überprüfen Sie nacheinander Adresserfassung, Auflösung, Routing und Geschäftsdienste. Es muss nicht nur das private Zertifikat vorhanden sein, sondern auch die Richtigkeit der Gültigkeitsdauer und der Gerätezeit bestätigt werden.

## Messung des wahren Wiederherstellungsfensters

Die Zeitplanung beginnt mit der Bereitstellung des leeren Standby-Computers und endet mit der Fertigstellung der ersten erfolgreichen Anfrage durch den Geschäftskunden. Notieren Sie die zeitaufwändigsten Schritte, die erforderliche Leitung und wer die Informationen bereitstellen muss. Wenn die Wiederherstellungszeit das zulässige Ausfallzeitfenster überschreitet, können Sie eine Spiegelung bereitstellen oder im Voraus einen verifizierten Standby-Computer vorbereiten.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [OpenWrt-Sicherung und -Wiederherstellung](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [FriendlyWrt-Erstellung und Veröffentlichung von FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt sysupgrade und Backup-Implementierung](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## Verwandte Fragen

- [FriendlyWrt-Konfiguration vom NanoPi auf ein neues Gateway übertragen](/de/articles/friendlywrt-cross-device-config-migration/)
- [Systemabbilder für Radxa und ArmSoM nach Quelle, Prüfsumme und Board-Revision verwalten](/de/articles/radxa-download-image-provenance/)
