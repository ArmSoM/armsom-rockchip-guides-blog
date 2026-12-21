---
title: Welcher HAL-Instanz fehlt beim Android-BSP-Port die passende VINTF-Deklaration?
description: Die erste unerfüllte Anforderung von der Framework-Matrix bis zum fertigen Gerätemanifest verfolgen.
excerpt: Die erste unerfüllte Anforderung von der Framework-Matrix bis zum fertigen Gerätemanifest verfolgen.
translation_key: android-vintf-hal-instance-diagnosis
slug: android-vintf-hal-instance-diagnosis
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- VINTF
- HAL
image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image_alt: Instanzanforderung der Framework-Matrix und Deklaration im Gerätemanifest
---

## Den vollständigen Namen sichern

Buildkennungen von system, vendor und ODM mit der ersten Fehlermeldung erfassen. Paket, Version, Schnittstelle und Instanz notieren. Zwei Einträge mit camera oder audio können verschiedene Dienste meinen. Die VINTF-Schemaversion ist eine eigene Angabe.

## Anforderung und Angebot vergleichen

Die Framework-Kompatibilitätsmatrix beschreibt Anforderungen an das Gerät. Das Gerätemanifest führt die zutreffenden Vendor-, ODM- und Fragmentdeklarationen zusammen. Endprodukte für die tatsächliche SKU und das Ziel-FCM-Level vergleichen. Wird ausdrücklich default gefordert, genügt eine einzelne Instanz external derselben Schnittstelle nicht.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.boot.product.hardware.sku
adb shell ls /vendor/etc/vintf
adb shell ls /odm/etc/vintf
adb shell ls /system/etc/vintf
```

![Instanzanforderung der Framework-Matrix und Deklaration im Gerätemanifest](/assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp)

## Anschließend den Dienst prüfen

Die unterstützte Kombination von System- und Vendor-Image bestätigen und den VINTF-Test des Zweigs ausführen. Auch ein korrekt deklarierter Dienst kann beim Start scheitern. Paketinhalt, Startprotokoll und vom Client angeforderten Instanznamen prüfen.

Für die Übergabe den Eintrag der Matrix, die passende Stelle im zusammengeführten Manifest und den zur Laufzeit sichtbaren Dienstnamen festhalten. Daraus ergibt sich, ob die Produktdeklaration, der Dienststart oder die Anfrage des Clients zu prüfen ist.

## Quellen und weiterführende Lektüre

- [AOSP · VINTF](https://source.android.com/docs/core/architecture/vintf)
- [AOSP · Manifests](https://source.android.com/docs/core/architecture/vintf/objects)
- [AOSP · Matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules)
- [Rockchip Android SDK auswählen: vollständiges SDK, SSI und GRF](/de/articles/rockchip-android-sdk-ssi-grf-selection/)
