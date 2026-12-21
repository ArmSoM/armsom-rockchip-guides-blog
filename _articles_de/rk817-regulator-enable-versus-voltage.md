---
title: Der RK817 meldet 1,8 V, am Verbraucher liegen 0 V. Wo messen?
description: Sollwert, Freigabe und tatsächliche Versorgung eines Peripheriebausteins getrennt prüfen.
excerpt: Sollwert, Freigabe und tatsächliche Versorgung eines Peripheriebausteins getrennt prüfen.
translation_key: rk817-regulator-enable-versus-voltage
slug: rk817-regulator-enable-versus-voltage
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: power
products: []
tags:
- RK817
- PMIC
- regulator
image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image_alt: Sollwert, Reglerausgang und Verbraucherspannung sind getrennte Beobachtungen
---

## Dieselbe Schiene identifizieren

Vom Verbraucher aus Netzname, Lastschalter und RK817-Ausgang im Schaltplan verfolgen. Den supply-Verweis im Gerätebaum der passenden Boardrevision prüfen. Da sich regulator.N ändern kann, Namen und Verschaltung verwenden.

## Sollwert und Freigabe lesen

regulator_get_voltage kann auch beim abgeschalteten Ausgang den konfigurierten Wert liefern. Falls verfügbar Status oder regulator_summary aus debugfs mit Zeitpunkt, Nutzungszähler und Betriebszustand sichern. Bei gemeinsamer Nutzung kann die Schiene nach der Freigabe durch einen Treiber eingeschaltet bleiben.

```bash
for rail in /sys/class/regulator/regulator.*; do
  [ -r "$rail/name" ] || continue
  printf '%s: ' "$rail"
  cat "$rail/name"
done
# debugfs
cat /sys/kernel/debug/regulator/regulator_summary
```

![Sollwert, Reglerausgang und Verbraucherspannung sind getrennte Beobachtungen](/assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp)

## An beiden Enden messen

Unter identischen Betriebsbedingungen Ausgang und Versorgungspin messen. Liegen Sollwert und Ausgang bei 1,8 V, der Eingang am Verbraucher aber bei 0 V, Lastschalter, Brücke und Verbindung prüfen. Einen kurzen Einbruch beim Start mit dem Oszilloskop erfassen.

Für Suspend und Resume getrennt Sollwert, Einschaltanforderung, Ausgangs- und Lastspannung erfassen. Tritt der Fehler nur beim Aufwachen auf, die Kurven am selben Trigger ausrichten, um die zuerst ausfallende Stufe zu erkennen.

## Quellen und weiterführende Lektüre

- [Linux · Regulator Consumer Driver Interface](https://docs.kernel.org/power/regulator/consumer.html)
- [Linux · Regulator API](https://docs.kernel.org/driver-api/regulator.html)
- [Vollständiger Rockchip-RK817-PMIC-Leitfaden: Pins, Stromsequenz, DTS und Debugging](/de/articles/123-rockchip-rk817-pmic/)
