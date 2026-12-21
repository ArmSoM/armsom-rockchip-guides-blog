---
title: Nach dem Rockchip-Android-Neustart das vorherige Kernel-Panic-Protokoll finden
description: pstore-Daten und das Protokoll des neuen Starts für die Fehleranalyse getrennt sichern.
excerpt: pstore-Daten und das Protokoll des neuen Starts für die Fehleranalyse getrennt sichern.
translation_key: android-rockchip-previous-boot-pstore
slug: android-rockchip-previous-boot-pstore
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- ramoops
- pstore
image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image_alt: Erhaltene Absturzaufzeichnung und Protokoll des neuen Kernels auf getrennten Zeitachsen
---

## Zuerst die Aufzeichnung sichern

Auf einem freigegebenen Debuggerät früh nach dem Neustart /sys/fs/pstore prüfen. Bei eingerichtetem ramoops können dmesg-ramoops-N und Konsolendaten vorliegen. Dateien samt Namen, Build-Kennung und Erfassungszeit kopieren. N bezeichnet einen Datensatzplatz und keine Startnummer.

## Zwei Startvorgänge unterscheiden

Das aktuelle dmesg beginnt üblicherweise beim Start des laufenden Kernels. Erste Auffälligkeit, Stacktrace und letzte Zeilen des erhaltenen Datensatzes mit Resetgrund und serieller Konsole vergleichen. Der zuletzt protokollierende Treiber muss nicht der Auslöser sein. Relative Zeitstempel pro Start auswerten.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.bootreason
adb shell ls -la /sys/fs/pstore
adb pull /sys/fs/pstore ./pstore-capture
```

![Erhaltene Absturzaufzeichnung und Protokoll des neuen Kernels auf getrennten Zeitachsen](/assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp)

## Ein leeres Verzeichnis bewerten

Kerneloptionen, reservierten Speicher, Archivierungsdienst und Leserechte prüfen. Ein harter Stromausfall kann den RAM-Inhalt löschen. Fehlende Daten dokumentieren und vorhandene externe Konsolenmitschnitte sichern.

Ist nur die Konsolenaufzeichnung erhalten, die letzte vollständige Meldung und die Abbruchstelle markieren. Auch Stromausfall oder Watchdog-Reset können eine abrupte Unterbrechung verursachen. Die protokollierte Reset-Ursache hilft bei der Einordnung.

## Quellen und weiterführende Lektüre

- [Linux · Ramoops oops/panic logger](https://docs.kernel.org/admin-guide/ramoops.html)
- [Rockchip Android-Logsystem: Ausnahmen, Kernel-Panic und Protokollverwaltung](/de/articles/258-rockchip-android-log-system/)
