---
title: SMB oder NFS für gemeinsame Quelltexte auf einem FriendlyELEC-NAS?
description: Für das Teilen von Fotos, das Bereitstellen von Firmware und das Kompilieren von Quellcode direkt in Netzwerkverzeichnissen gelten unterschiedliche Anforderungen an Berechtigungen und Dateisemantik.
excerpt: Für das Teilen von Fotos, das Bereitstellen von Firmware und das Kompilieren von Quellcode direkt in Netzwerkverzeichnissen gelten unterschiedliche Anforderungen an Berechtigungen und Dateisemantik. Wählen Sie SMB oder NFS für NanoPi oder ArmSoM NAS. Geben Sie zunächst an, wer die Datei erstellt, wer das Programm ausführt und ob es auf symbolischen Links und Großschreibung basiert.
translation_key: nanopi-smb-nfs-linux-build-share
slug: nanopi-smb-nfs-linux-build-share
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

Wählen Sie SMB oder NFS für NanoPi oder ArmSoM NAS. Geben Sie zunächst an, wer die Datei erstellt, wer das Programm ausführt und ob es auf symbolischen Links und Großschreibung basiert.

## Testen Sie mit einem kleinen Verzeichnis, das mit dem Projekt geliefert wird

Bereiten Sie gewöhnliche Dateien, ausführbare Skripte, symbolische Links, längere Pfade sowie chinesische und englische Namen vor und führen Sie die erwarteten Erstellungs-, Lese- und Umbenennungsaktionen sowohl auf Windows- als auch auf Linux-Seite durch. Datensatzeigentümer, Berechtigungen, Zeitstempel und Darstellung des Dateinamens. Zwei Computer können das Verzeichnis sehen, was nur beweist, dass der gemeinsame Zugang erreichbar ist.

## Ändern Sie jeweils eine Variable

Fester Client, Speicher und Netzwerk, vergleichen Sie zuerst die Protokolle und dann die Montageparameter. Quellcode-Builds sind von Metadaten-Roundtrips betroffen, während die Firmware-Verteilung mehr Wert auf kontinuierliche Lesevorgänge legt. Durch die getrennte zeitliche Planung des vollständigen Builds und der Ballenkopie kann Letzterer Ersteren nicht vorhersagen.

## Legen Sie Regeln für Schreibkonflikte fest

Wenn dasselbe Verzeichnis gleichzeitig über zwei Protokolle geöffnet wird, überprüfen Sie die Berechtigungszuordnung, die Dateisperre und die Sicherungskonsistenz. Bei Szenarien, bei denen der Schwerpunkt auf der Firmware-Veröffentlichung liegt, kann der Build lokal abgeschlossen werden und nur die Produkte im freigegebenen Verzeichnis abgelegt werden, um die durch die plattformübergreifende Dateisemantik verursachten Wartungskosten zu reduzieren.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Samba-Konfigurationshandbuch](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [Linux-Kernel-NFS-Verwaltungsdokumentation](https://docs.kernel.org/admin-guide/nfs/index.html)

## Verwandte Fragen

- [Orange-Pi-NAS öffnet Fotos langsam: Was vor dem Wechsel auf Sige7 zu messen ist](/de/articles/orange-pi-smb-fast-big-slow-small/)
- [Warum ein NanoPi-NAS bei fehlendem USB-Laufwerk das Systemlaufwerk füllen kann](/de/articles/nanopi-usb-nas-missing-mount/)
