---
title: Rockchip Android und hidl-gen. Welche Datei fehlt beim Build?
description: Endet das Protokoll mit „hidl-gen compilation failed check above errors“, lässt sich der gesuchte Pfad aus den Optionen -r und dem vollständigen Schnittstellennamen ableiten.
excerpt: Endet das Protokoll mit „hidl-gen compilation failed check above errors“, lässt sich der gesuchte Pfad aus den Optionen -r und dem vollständigen Schnittstellennamen ableiten.
translation_key: android-hidl-gen-package-root-build-error
slug: android-hidl-gen-package-root-build-error
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- HIDL
- Rockchip
image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image_alt: Aus Paketstamm und Version ergibt sich der Pfad zu ICapture.hal.
---

## Den betroffenen Auftrag eingrenzen

In Rockchip-Zweigen mit HIDL vermischen sich die Meldungen paralleler Aufträge. Suchen Sie die Ausgabedatei hinter FAILED und die erste Fehlermeldung des zugehörigen `hidl-gen`-Aufrufs. Notieren Sie Paket, Version, Zeilennummer und alle Zuordnungen für -r.

## Einen Namen auflösen

Im Beispiel gehört zu `vendor.demo.camera@1.0::ICapture` die Option `-r vendor.demo:vendor/demo/interfaces`. Ersetzen Sie `vendor.demo` durch das Verzeichnis rechts und hängen Sie camera, 1.0 und `ICapture.hal` an. Prüfen Sie die Deklarationen vom Quellverzeichnis aus mit Ihrem tatsächlichen Paketpfad.

![Aus Paketstamm und Version ergibt sich der Pfad zu ICapture.hal.](/assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp)

*Aus Paketstamm und Version ergibt sich der Pfad zu ICapture.hal.*

```bash
grep -nE -C 3 'hidl-gen|ERROR:|FAILED:' build.log
grep -nE '^[[:space:]]*(package|import)[[:space:]]' \
  vendor/demo/interfaces/camera/1.0/ICapture.hal
```

## Pfad und Hash getrennt prüfen

Existiert die Datei, prüfen Sie Großschreibung und package-Deklaration. Bei einem fehlerhaften import zählt der Paketstamm der Abhängigkeit. Weicht der Hash einer eingefrorenen Schnittstelle ab, vergleichen Sie deren Datei und `current.txt` mit dem freigegebenen Zweig.

Enthält der Quellbaum camera/1.1, die Meldung nennt aber camera/1.0, suchen Sie den Import von 1.0 und prüfen Sie das Produktmanifest. Ein umbenannter Ordner 1.1 stellt den alten Schnittstellenvertrag nicht wieder her.

**Darf ich den Hash in `current.txt` ergänzen?**

Prüfen Sie die Kompatibilität. Inkompatible Änderungen einer veröffentlichten Schnittstelle verlangen eine neue Version. Ein zusätzlicher Hash kann vermischte Zweige verdecken.

## Quellen und weiterführende Artikel

- [Rockchip Android GMS: Konfiguration, Zertifizierungstests und Fehlerbehebung](/de/articles/265-rockchip-android-gms-configuration/)
- [AOSP · Interfaces and packages](https://source.android.com/docs/core/architecture/hidl/interfaces)
- [AOSP · Interface hashing](https://source.android.com/docs/core/architecture/hidl/hashing)
