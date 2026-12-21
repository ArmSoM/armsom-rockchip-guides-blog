---
title: Android meldet rockchip rk30sdk. Welcher SoC sitzt tatsächlich auf der Platine?
description: Produktbezeichnung, Android-Eigenschaften, geladenen Gerätebaum und Platinenrevision abgleichen.
excerpt: Produktbezeichnung, Android-Eigenschaften, geladenen Gerätebaum und Platinenrevision abgleichen.
translation_key: rk30sdk-android-model-soc-identity
slug: rk30sdk-android-model-soc-identity
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- rk30sdk
- Device Tree
image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image_alt: Produktname, geladener Gerätebaum und Stückliste als unterschiedliche Identitätsnachweise
---

## Die Angaben unverändert erfassen

Die Modellanzeige kann aus der Produktkonfiguration stammen. Bei rk30sdk Modell, Boardplattform, Build-Fingerprint und Platinenaufdruck notieren. Neuere Systeme können ro.soc.model bereitstellen. Ein leeres Feld auf einem älteren Image identifiziert den Chip nicht.

## Den laufenden Gerätebaum lesen

Die compatible-Eigenschaft an der Wurzel enthält nullterminierte Zeichenketten, meist vom konkreten Board bis zur allgemeineren Plattform. Das Beispiel gibt sie bei vorhandenen Leserechten zeilenweise aus. Der Baum beschreibt die Annahme der Firmware; ein portiertes Image kann einen unpassenden Baum laden.

```bash
adb shell getprop ro.product.model
adb shell getprop ro.board.platform
adb shell getprop ro.soc.model
adb shell getprop ro.build.fingerprint
adb exec-out cat /sys/firmware/devicetree/base/compatible | tr '\000' '\n'
```

![Produktname, geladener Gerätebaum und Stückliste als unterschiedliche Identitätsnachweise](/assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp)

## Mit Hardwareunterlagen abgleichen

Baugruppenkennung, PCB-Revision und Stückliste zum zugehörigen Schaltplan verfolgen. Mit Gerätebaum und SoC-Eigenschaft abgleichen. Produktname, gemeldete Plattform und bestätigte Bestückung getrennt festhalten. Widersprüche vor der Wahl eines Handbuchs klären.

Melden zwei Platinen rk30sdk, tragen aber unterschiedliche PCB-Revisionen, für jede einen eigenen Datensatz anlegen. Systemeigenschaften und Gerätebaum können aus demselben Firmwarepaket stammen. Deshalb den bestückten Baustein jeweils separat abgleichen.

## Quellen und weiterführende Lektüre

- [Android · Build.MODEL / SOC_MODEL](https://developer.android.com/reference/android/os/Build)
- [Linux · Devicetree usage model](https://docs.kernel.org/devicetree/usage-model.html)
- [Rockchip Android Recovery: Entwicklerhandbuch](/de/articles/248-rockchip-android-recovery/)
