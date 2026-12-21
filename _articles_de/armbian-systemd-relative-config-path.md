---
title: Armbian auf dem CM5. Warum findet systemd beim Booten die Konfiguration nicht?
description: Liest die Anwendung auf dem ArmSoM CM5 in der Shell ihre Kameradaten, meldet aber als Systemdienst ENOENT, prüfen Sie das Arbeitsverzeichnis.
excerpt: Liest die Anwendung auf dem ArmSoM CM5 in der Shell ihre Kameradaten, meldet aber als Systemdienst ENOENT, prüfen Sie das Arbeitsverzeichnis.
translation_key: armbian-systemd-relative-config-path
slug: armbian-systemd-relative-config-path
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: linux
products:
- CM5
tags:
- Armbian
- systemd
- CM5
image: /assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp
social_image: /assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp
social_image_alt: Je nach Arbeitsverzeichnis ergibt derselbe relative Dateiname zwei verschiedene Pfade.
---

## Den manuellen Start nachstellen

Wechseln Sie vor dem Start nach `/opt/vision`, wird `config/cam.ini` als `/opt/vision/config/cam.ini` geöffnet. Ein absoluter Programmpfad in der Unit bestimmt nur, wo systemd die ausführbare Datei findet.

## Die wirksame Unit lesen

Ersetzen Sie `vision.service` durch den eigenen Dienst. Lesen Sie Unit und Drop-ins. Bei unverändertem Wurzelverzeichnis startet ein Systemdienst standardmäßig in / und sucht dann `/config/cam.ini`. Der letzte Befehl prüft das Verzeichnis des laufenden Hauptprozesses.

![Je nach Arbeitsverzeichnis ergibt derselbe relative Dateiname zwei verschiedene Pfade.](/assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp)

*Je nach Arbeitsverzeichnis ergibt derselbe relative Dateiname zwei verschiedene Pfade.*

```bash
systemctl cat vision.service
systemctl show vision.service -p User -p WorkingDirectory -p ExecStart
journalctl -b -u vision.service -n 20 --no-pager
pid=$(systemctl show -p MainPID --value vision.service)
if [ "$pid" -gt 0 ]; then
    readlink "/proc/$pid/cwd"
fi
```

Nach dem Beenden steht MainPID meist auf null und die letzte Prüfung entfällt. Sichern Sie den genauen Dateinamen aus dem Startprotokoll. Wechselt das Programm das Verzeichnis selbst, zeigt cwd nur den Stand zum Prüfzeitpunkt.

## Eine Bedingung ändern und kalt starten

Übergeben Sie möglichst den vollständigen Konfigurationspfad. Bei vielen relativen Dateien hilft `WorkingDirectory=/opt/vision` unter `[Service]`. Laden Sie die Units neu, starten Sie den Dienst auf dem Testboard und prüfen Sie anschließend den Kaltstart.

```ini
[Service]
WorkingDirectory=/opt/vision
```

**Was tun, wenn der Pfad stimmt?**

Prüfen Sie die Zugriffsrechte auf alle übergeordneten Verzeichnisse und den Zeitpunkt des Mounts. Bei `EACCES` die Rechte des Dienstkontos prüfen.

## Quellen und weiterführende Artikel

- [ArmSoM CM5 · Produktseite](https://www.armsom.org/cm5) · [Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [Wenn das USB-Gerät erst nach dem Start des Erfassungsdienstes erscheint](/de/articles/pi-systemd-usb-arrival/)
- [systemd · WorkingDirectory](https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html)
- [Linux · proc_pid_cwd](https://manpages.debian.org/trixie/manpages/proc_pid_cwd.5.en.html)
