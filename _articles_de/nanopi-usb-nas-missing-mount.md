---
title: Warum ein NanoPi-NAS bei fehlendem USB-Laufwerk das Systemlaufwerk füllen kann
description: Der gemeinsam genutzte Dienst schreibt einen Verzeichnispfad.
excerpt: Der gemeinsam genutzte Dienst schreibt einen Verzeichnispfad. Wenn die USB-Festplatte, die ursprünglich in diesem Pfad hing, getrennt wird, schlägt die Anwendung möglicherweise fehl oder sie wird beim Neustart auf die Systemfestplatte in ein normales Verzeichnis mit demselben Namen geschrieben. Bei einem kleinen NanoPi- oder ArmSoM-NAS reicht es nicht aus, zu überprüfen, ob das Verzeichnis vorhanden ist.
translation_key: nanopi-usb-nas-missing-mount
slug: nanopi-usb-nas-missing-mount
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

Wenn die USB-Festplatte, die ursprünglich in diesem Pfad hing, getrennt wird, schlägt die Anwendung möglicherweise fehl oder sie wird beim Neustart auf die Systemfestplatte in ein normales Verzeichnis mit demselben Namen geschrieben. Bei einem kleinen NanoPi- oder ArmSoM-NAS reicht es nicht aus, zu überprüfen, ob das Verzeichnis vorhanden ist.

## Überprüfen Sie das tatsächliche Montageobjekt

Verwenden Sie findmnt -T, um zu überprüfen, zu welchem ​​Mount das freigegebene Verzeichnis derzeit gehört, und notieren Sie die Identifikation des Quellgeräts und des Dateisystems. Überprüfen Sie das erwartete Datenvolumen vor dem offiziellen Start des Dienstes. Wenn sie nicht übereinstimmen, wird der Schreibvorgang unterbrochen und ein Alarm ausgegeben. Das leere Verzeichnis mit demselben Namen auf der Systemfestplatte ist das Objekt, das am leichtesten mit der Datenfestplatte verwechselt wird.

## Üben Sie einen Bootvorgang ohne Festplatte

Fahren Sie in einer Backup-Testumgebung normal herunter, entfernen Sie die Datenfestplatte und starten Sie dann das System neu. Überprüfen Sie, ob der gemeinsam genutzte Dienst Schreibvorgänge wie geplant ablehnt und ob der Systemspeicherplatz stabil ist. Dieser Vorgang lässt sich einfacher und sicher reproduzieren, als die Festplatte, auf die geschrieben wird, direkt zu entfernen.

## Beeilen Sie sich nicht mit der Zusammenführung nach der Genesung

Wenn das zugrunde liegende Verzeichnis versehentlich geschriebene Daten enthält, sollten der Inhalt des Verzeichnisses und der Inhalt der Datenfestplatte im Hinblick auf die Sicherung separat überprüft und dann gemäß den Geschäftsregeln wiederhergestellt werden. Überprüfen Sie die fehlenden Festplattenschutz-, Alarm- und Wiederherstellungsschritte gemeinsam, um zu vermeiden, dass die zugrunde liegenden Dateien nach der Bereitstellung und Wiederherstellung abgedeckt werden und für lange Zeit Speicherplatz belegen.

## Überprüfen Sie, zu welchem Dateisystem das freigegebene Verzeichnis tatsächlich gehört

~~~sh
findmnt -T /srv/share -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h /srv/share
~~~

Ersetzen Sie /srv/share durch das tatsächliche freigegebene Verzeichnis.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [systemd-Einheitsabhängigkeit und Startsequenz](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Samba-Konfigurationshandbuch](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)

## Verwandte Fragen

- [Die Wiederherstellung eines Orange-Pi-eMMC-Backups testen](/de/articles/orange-pi-emmc-backup-restorability/)
- [USV-Überbrückungszeit für das saubere Herunterfahren eines NanoPi-Servers bemessen](/de/articles/nanopi-ups-safe-shutdown-budget/)
