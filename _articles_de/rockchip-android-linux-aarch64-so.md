---
title: Warum sich eine ARM64-Linux-Bibliothek für Rockchip nicht einfach in ein Android-APK packen lässt
description: Der gleiche CPU-Befehlssatz ist nur eine Bedingung für die Binärkompatibilität.
excerpt: Der gleiche CPU-Befehlssatz ist nur eine Bedingung für die Binärkompatibilität. Die C-Bibliotheken, dynamischen Linker, NDK-API-Ebenen und APK-Paketierungsregeln von Android unterscheiden sich von Desktop-Linux-Distributionen. Wenn Sie eine Cross-End-Integration für RKNN oder andere native Bibliotheken durchführen, müssen Sie jeweils den offiziellen Ziel-Build auswählen.
translation_key: rockchip-android-linux-aarch64-so
slug: rockchip-android-linux-aarch64-so
lang: de
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Die C-Bibliotheken, dynamischen Linker, NDK-API-Ebenen und APK-Paketierungsregeln von Android unterscheiden sich von Desktop-Linux-Distributionen. Wenn Sie eine Cross-End-Integration für RKNN oder andere native Bibliotheken durchführen, müssen Sie jeweils den offiziellen Ziel-Build auswählen.

## Lesen Sie zuerst die Abhängigkeiten der Bibliothek

Verwenden Sie readelf -h und readelf -d auf der Entwicklungsmaschine, um den Maschinentyp und die erforderlichen gemeinsam genutzten Bibliotheken zu überprüfen. Wenn eine Bibliothek für glibc in den Android-Build eingemischt wird, führt eine Änderung des Dateinamens nicht zu einer Änderung der Abhängigkeit. Überprüfen Sie das ABI-Verzeichnis und die tatsächliche Anzahl der Prozessbits im APK und bestätigen Sie, dass die abhängigen Bibliotheken vollständig sind.

## Führen Sie ein kleineres Experiment als die vollständige Anwendung durch

Lassen Sie zunächst die minimale JNI-Methode die Zielbibliothek laden und die Version zurückgeben, und fügen Sie dann eine feste Eingabe hinzu, um eine Inferenz durchzuführen. Wenn die Bibliothek geladen werden kann, das Gerät jedoch nicht geöffnet werden kann, besteht der nächste Schritt darin, die vom Zielbild bereitgestellten Geräte und die zulässigen Aufrufpfade zu überprüfen. Es ist nicht erforderlich, den APK-Dateinamen wiederholt zu ändern.

## Zwei Sätze Lieferkataloge wurden korrigiert

Gruppieren Sie Linux- und Android-Headerdateien, Laufzeitbibliotheken, Beispiele und Lizenzinformationen nach Ziel. Durch die Aufzeichnung der erforderlichen Systemversion, der Anwendungs-ABI und des Ziel-Images kann der Integrator bestimmen, welcher Dateisatz aus dem Verzeichnis abgerufen werden soll.

## Überprüfen Sie die nativen Bibliotheken, die auf den Entwicklungscomputer übertragen werden müssen

~~~sh
readelf -h ./libexample.so
readelf -d ./libexample.so
~~~

Ersetzen Sie ./libexample.so durch die gemeinsam genutzte Bibliothek, die überprüft werden soll.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [ABI wird von Android NDK unterstützt](https://developer.android.com/ndk/guides/abis)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## Verwandte Fragen

- [Welche Python-Abhängigkeiten müssen beim Wechsel von Raspberry Pi zu ArmSoM neu installiert werden?](/de/articles/pi-python-venv-native-extensions/)
- [RKNN-Modelle mit passender Rockchip-Laufzeit und passendem Systemabbild ausliefern](/de/articles/rockchip-rknn-host-runtime-manifest/)
