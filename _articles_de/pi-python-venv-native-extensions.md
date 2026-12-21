---
title: Welche Python-Abhängigkeiten müssen beim Wechsel von Raspberry Pi zu ArmSoM neu installiert werden?
description: requirements.txt zeichnet das Paket und die Version auf, kann die Binärerweiterung auf dem alten Board jedoch nicht direkt in eine Datei umwandeln, die vom neuen System geladen werden kann.
excerpt: requirements.txt zeichnet das Paket und die Version auf, kann die Binärerweiterung auf dem alten Board jedoch nicht direkt in eine Datei umwandeln, die vom neuen System geladen werden kann. Zeichnen Sie zunächst die Python-Nebenversion, Systembits und Abhängigkeitsquellen auf dem Quellboard auf und erstellen Sie dann eine neue virtuelle Umgebung im Ziel-Image. Quellcode und Testeingaben können mit dem Projekt migriert werden.
translation_key: pi-python-venv-native-extensions
slug: pi-python-venv-native-extensions
lang: de
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Zeichnen Sie zunächst die Python-Nebenversion, Systembits und Abhängigkeitsquellen auf dem Quellboard auf und erstellen Sie dann eine neue virtuelle Umgebung im Ziel-Image. Quellcode und Testeingaben können mit dem Projekt migriert werden.

## Den Namen einer Raddatei verstehen

Beispielsweise stehen cp311 und cp310 jeweils unterschiedlichen CPython-Schnittstellen gegenüber, und aarch64 und x86_64 repräsentieren unterschiedliche Architekturen. Auch wenn die Prozessoren 64-Bit-fähig sind, wirkt sich der tatsächlich laufende Userspace dennoch auf die verfügbaren Pakete aus. Verwenden Sie python -m pip debug --verbose, um die von der Zielumgebung akzeptierten Tags anzuzeigen.

## Separate Installationsfehler und Betriebsfehler

Wenn das Installationsprogramm meldet, dass keine passende Version gefunden werden kann, prüfen Sie zunächst, ob das Paket das Rad für diese Kombination bereitstellt. Das Paket wurde installiert, aber beim Import fehlt die gemeinsam genutzte Bibliothek. Überprüfen Sie dann die Systemabhängigkeiten und den Ladepfad. Um eine Schnittstelle zu GPIO-, Kamera- oder NPU-Erweiterungen herzustellen, müssen Sie auch einen tatsächlichen Geräteaufruf auf der Zielplatine durchführen.

## Stellen Sie eine wiederherstellbare Umgebung bereit

Speichern Sie die Python-Version, die Abhängigkeitssperrdatei sowie Eingabebeispiele und erwartete Ausgabe. Bevor Sie den ARM-Host offline bereitstellen, können Sie die Wheel-Sammlung auf demselben System und derselben Architektur vorbereiten und sie dann in einer sauberen Umgebung testen, um eine vorübergehende Kompilierung großer Abhängigkeiten während der Produktion zu vermeiden.

## Separat auf der Quellplatine und der Zielplatine ausführen

~~~sh
uname -m
getconf LONG_BIT
python3 -VV
python3 -m pip debug --verbose
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Raspberry Pi OS-Softwaredokumentation](https://www.raspberrypi.com/documentation/computers/os.html)
- [Kompatibilitäts-Tag für die Python-Verpackungsplattform](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/)
- [Offizielle Python-Umgebungsbeschreibung für Raspberry Pi OS](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/using-python.adoc)

## Verwandte Fragen

- [Warum sich eine ARM64-Linux-Bibliothek für Rockchip nicht einfach in ein Android-APK packen lässt](/de/articles/rockchip-android-linux-aarch64-so/)
- [Docker-Image vom Raspberry Pi auf Sige7: drei Kompatibilitätsprüfungen](/de/articles/pi-container-arm64-device-access/)
