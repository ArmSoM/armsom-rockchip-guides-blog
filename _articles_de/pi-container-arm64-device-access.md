---
title: 'Docker-Image vom Raspberry Pi auf Sige7: drei Kompatibilitätsprüfungen'
description: Ein Webdienst kann auf zwei ARM64-Boards gestartet werden, dies bedeutet jedoch nicht, dass auch die Kameraerfassung im selben Bild funktionieren kann.
excerpt: Ein Webdienst kann auf zwei ARM64-Boards gestartet werden, dies bedeutet jedoch nicht, dass auch die Kameraerfassung im selben Bild funktionieren kann. Überprüfen Sie bei der Überprüfung der Raspberry Pi-Container-Migration die Image-Architektur, das Host-Gerät und das Geschäftsdatenvolumen separat, um das Problem eindeutig einzugrenzen.
translation_key: pi-container-arm64-device-access
slug: pi-container-arm64-device-access
lang: de
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Überprüfen Sie bei der Überprüfung der Raspberry Pi-Container-Migration die Image-Architektur, das Host-Gerät und das Geschäftsdatenvolumen separat, um das Problem eindeutig einzugrenzen.

## Bestimmen Sie, welches Bild gezogen wird

Verwenden Sie docker buildx imagetools inspect, um die im Image-Tag enthaltene Plattform anzuzeigen und dann die tatsächlich auf dem Board ausgeführte Image-Architektur zu überprüfen. Tags können auf mehrere Einträge verweisen und zu unterschiedlichen Zeiten aktualisiert werden. Bereitstellungsaufzeichnungen sollten eine Zusammenfassung der Details sowie der Hostsystemversion enthalten.

## Ordnen Sie nur Geräte zu, die die Anwendung wirklich benötigt

Überprüfen Sie zunächst die Kamera oder den Beschleuniger anhand eines Minimalbeispiels auf dem Host und überprüfen Sie dann die vom Container benötigten Geräteknoten, gemeinsam genutzten Bibliotheken und Benutzergruppen. Beginnen Sie damit, wenn Ihre Anwendung nur einen Videoknoten benötigt. Nachdem Sie die Berechtigungen einzeln hinzugefügt haben, können Sie zwischen fehlender Ausrüstung, fehlenden Treiberschnittstellen und fehlenden Benutzerraumbibliotheken unterscheiden.

## Geschäftsergebnisse zur Akzeptanz nutzen

Lassen Sie den Dienst eine feste Eingabe verarbeiten, vergleichen Sie die Ausgabe mit der alten Bereitstellung und überprüfen Sie, ob die persistenten Daten nach der Neuerstellung des Containers noch vorhanden sind. Die Möglichkeit, HTTP 200 zurückzugeben, zeigt lediglich an, dass der Prozess lauscht, und kann die Überprüfung der Hardwarepfade und der Datenspeicherung nicht ersetzen.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Beschreibung des Docker-Multiplattform-Images](https://docs.docker.com/build/building/multi-platform/)
- [Raspberry Pi OS-Softwaredokumentation](https://www.raspberrypi.com/documentation/computers/os.html)

## Verwandte Fragen

- [Welche Python-Abhängigkeiten müssen beim Wechsel von Raspberry Pi zu ArmSoM neu installiert werden?](/de/articles/pi-python-venv-native-extensions/)
- [Ein angepasstes orangepi-build-Image portieren: Anwendung und Board-Anpassungen trennen](/de/articles/orange-pi-build-board-file-diff/)
