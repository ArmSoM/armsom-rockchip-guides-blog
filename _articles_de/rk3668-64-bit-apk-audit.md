---
title: "Android-APK für den 64-Bit-RK3668 vorbereiten: Native Bibliotheken aufspüren"
description: "JNI-Bibliotheken, ABI-spezifische APKs und mitgelieferte Programme vor dem Umstieg auf die in REL02 beschriebene RK3668-Plattform prüfen."
excerpt: "JNI-Bibliotheken, ABI-spezifische APKs und mitgelieferte Programme vor dem Umstieg auf die in REL02 beschriebene RK3668-Plattform prüfen."
translation_key: "rk3668-64-bit-apk-audit"
slug: "rk3668-64-bit-apk-audit"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "android"
products: []
tags: ["RK3668", "Android", "APK", "arm64-v8a"]
image: "/assets/rk3668-rel02/en/page-4.webp"
social_image: "/assets/rk3668-rel02/en/page-4.webp"
social_image_alt: "CPU-Architektur und Anwendungsunterstützung laut RK3668 REL02"
---

Verwendet Ihre Android-App ein proprietäres Kamera-SDK, fragen Sie früh nach einem Build für `arm64-v8a`. Rockchip beschreibt den RK3668 in Application REL02 als reine 64-Bit-Plattform. Das Neukompilieren einer Java- oder Kotlin-Oberfläche ändert weder eine eingebettete 32-Bit-Bibliothek noch ein mitgeliefertes Hilfsprogramm. [Rockchip RK3668 Application REL02](https://blog.armsom.org/downloads/rk3668/RK3668-SoC-Application-REL02-20261009.pdf)


![CPU-Architektur und Anwendungsunterstützung laut RK3668 REL02](/assets/rk3668-rel02/en/page-4.webp)

## Das tatsächlich ausgelieferte Paket untersuchen

Listen Sie auf einem Entwicklungsrechner mit `unzip` die nativen Bibliotheken im Release-APK auf.

```bash
unzip -Z1 app-release.apk | grep -E '^lib/[^/]+/[^/]+\.so$' | sort
```

Vergleichen Sie `lib/armeabi-v7a/` und `lib/arm64-v8a/` für jede Bibliothek. Liefert Ihr JNI-Wrapper beide Varianten, das Kamera-SDK aber nur die erste, erfassen Sie diese Abhängigkeit separat. Bei leerer Liste prüfen Sie das Lieferformat. Ein App Bundle kann ABI-spezifische Split-APKs neben dem Basispaket installieren. Berücksichtigen Sie auch aus Assets entpackte Programme und im Systemimage enthaltene Binärdateien. [Android-Leitfaden zur 64-Bit-Migration](https://developer.android.com/google/play/requirements/64-bit)

## ELF-Dateien und Abhängigkeiten prüfen

Führen Sie im entpackten Paket `readelf -h lib/arm64-v8a/libcamera.so` mit dem tatsächlichen Bibliotheksnamen aus. Prüfen Sie die Angaben `ELF64` und `AArch64`. Mit `readelf -d` finden Sie die unter `NEEDED` aufgeführten Bibliotheken. Erfassen Sie private und vom System bereitgestellte Abhängigkeiten getrennt, da Verpackung und Sichtbarkeit unterschiedlich sind. Auch ein gültiger 64-Bit-Wrapper benötigt jede von ihm geladene Bibliothek.

## Die Funktion testen, die das SDK tatsächlich lädt

Dokumentieren Sie je Funktion Bibliothek, Lieferantenversion, ABI und konkrete Abnahmehandlung. Öffnen Sie beim Barcodeleser die Kamera und lesen Sie ein bekanntes Etikett. Der Startbildschirm lädt das Scanner-SDK womöglich gar nicht. Eine reine 64-Bit-Android-Umgebung deckt Paketfehler bereits vorab auf. HAL, Kamera und Beschleuniger prüfen Sie später auf dem passenden RK3668-BSP und der Zielhardware. Erfassen Sie bei jedem Ergebnis Gerät und Build. [RK3668-Plattformleitfaden von ArmSoM](/de/articles/rk3668-application-guide-rel02/)
