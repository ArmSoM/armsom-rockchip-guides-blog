---
title: Welche librknnrt.so lädt Linux nach einem Update der RKNN Runtime?
description: Auf dem ArmSoM Sige7 können Anwendung und System je eine RKNN Runtime enthalten. Führen Sie eine Inferenz aus und prüfen Sie die Datei im Speicher des zuständigen Prozesses.
excerpt: Auf dem ArmSoM Sige7 können Anwendung und System je eine RKNN Runtime enthalten. Führen Sie eine Inferenz aus und prüfen Sie die Datei im Speicher des zuständigen Prozesses.
translation_key: rknn-runtime-loaded-librknnrt-linux
slug: rknn-runtime-loaded-librknnrt-linux
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: ai
products:
- Sige7
tags:
- RKNN
- librknnrt.so
- RK3588
image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image_alt: Zwei Segmente gehören zur selben Datei. Die neue Datei auf dem Datenträger hat einen anderen Inode.
---

## Den richtigen Prozess auswählen

Ein Starter kann das Modell von einem Kindprozess laden lassen. Geben Sie dessen PID ein, sofern Sie ihn untersuchen dürfen. Verwenden Sie im Container dieselben PID- und Mount-Namensräume. Halten Sie die Startzeit fest, damit ein Neustart auffällt.

## Abhängigkeiten und Speicherbereiche vergleichen

In maps stehen Rechte, Gerät, Inode und Pfad. Gruppieren Sie nach Gerät und Inode, da Code und Daten oft getrennt abgebildet sind. `readelf` zeigt Abhängigkeiten und Suchpfade des Hauptprogramms. Ein Plugin kann die Bibliothek per `dlopen` ohne `NEEDED`-Eintrag im Hauptprogramm laden.

![Zwei Segmente gehören zur selben Datei. Die neue Datei auf dem Datenträger hat einen anderen Inode.](/assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp)

*Zwei Segmente gehören zur selben Datei. Die neue Datei auf dem Datenträger hat einen anderen Inode.*

```bash
read -r -p 'PID: ' pid
grep -F 'librknnrt.so' "/proc/$pid/maps"
readelf -d "/proc/$pid/exe" | grep -E 'NEEDED|RPATH|RUNPATH'
read -r -p 'Library path: ' lib
stat -Lc '%Hd %Ld %i' -- "$lib" |
  while read -r major minor inode; do
    printf 'dev=%02x:%02x inode=%s\n' "$major" "$minor" "$inode"
  done
```

Geben Sie bei der zweiten Abfrage den absoluten Pfad aus maps ohne den Zusatz `(deleted)` ein. Die Befehlsfolge mit GNU stat gibt die Gerätenummer hexadezimal aus. Fehlt die Datei am alten Pfad, halten Sie das fest.

## Eine alte Zuordnung erkennen

Nach einem Dateiaustausch kann die alte Zuordnung bestehen bleiben. Sichern Sie Zeilen mit `(deleted)` und vergleichen Sie Gerät und Inode mit der aktuellen Datei am selben Pfad. Wiederholen Sie die Inferenz nach einem geplanten Neustart und erfassen Sie Zuordnungen und Laufzeitversion erneut.

**Belegt derselbe Pfad dieselbe Version?**

Pfade lassen sich wiederverwenden. Vergleichen Sie die Prüfsumme mit der Freigabe und die gemeldete RKNN-API-Version. Erfassen Sie die Treiberversion separat.

## Quellen und weiterführende Artikel

- [ArmSoM Sige7 · Produktseite](https://www.armsom.org/sige7) · [Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [RKNN Runtime C API V2.5.0 — Plattformen, Header und Linken](/de/articles/rknn-v250-runtime-api-overview-linking/)
- [Linux · proc_pid_maps](https://manpages.debian.org/trixie/manpages/proc_pid_maps.5.en.html)
- [glibc · ld.so](https://manpages.debian.org/trixie/manpages/ld.so.8.en.html)
- [GNU coreutils · stat](https://manpages.debian.org/trixie/coreutils/stat.1.en.html)
