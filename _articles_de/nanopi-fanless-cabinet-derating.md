---
title: Ein lüfterloses FriendlyELEC-Gateway im Schaltschrank thermisch prüfen
description: Die Tatsache, dass die Metallhülle Wärme ableiten kann, bedeutet nicht, dass noch genügend Temperaturunterschied vorhanden ist, um die Wärme im geschlossenen Schaltschrank abzuführen.
excerpt: Die Tatsache, dass die Metallhülle Wärme ableiten kann, bedeutet nicht, dass noch genügend Temperaturunterschied vorhanden ist, um die Wärme im geschlossenen Schaltschrank abzuführen. Wenn Sie sich für NanoPi- oder ArmSoM-Industrieterminals entscheiden, sollten Sie zunächst die Temperatur im Schrankinneren, die angrenzenden Wärmequellen, die Installationsrichtung und die Dauerbetriebszeit verstehen und dann einen Langzeitbelastungstest durchführen.
translation_key: nanopi-fanless-cabinet-derating
slug: nanopi-fanless-cabinet-derating
lang: de
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Forge1
tags:
- FriendlyELEC
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Wenn Sie sich für NanoPi- oder ArmSoM-Industrieterminals entscheiden, sollten Sie zunächst die Temperatur im Schrankinneren, die angrenzenden Wärmequellen, die Installationsrichtung und die Dauerbetriebszeit verstehen und dann einen Langzeitbelastungstest durchführen.

## Der Test sollte in der Nähe der tatsächlichen Wärmequelle stattfinden

Schützen Sie die Auswirkungen der Wärme, die von in der Nähe befindlichen Netzteilen und anderen Geräten erzeugt wird, mit Abschlussgehäusen, Montagehalterungen und Kabeln. Erfassen Sie die Schrankumgebung, den SoC und die erforderliche Lagertemperatur separat. Die Chip-Verbindungstemperatur, die Gehäuseoberflächentemperatur und die nominale Umgebungstemperatur des Produkts sind unterschiedliche Größen und können nicht direkt ersetzt werden.

## Führen Sie die Geschäftslast auf ein stabiles Niveau

Führen Sie eine Kombination aus echter Weiterleitung, Protokollierung, Verschlüsselung oder nativen Anwendungen aus und beobachten Sie Änderungen in der Häufigkeit, Fehleranzahl und Softwarereaktion im Laufe der Zeit. Kurzfristig hohe Werte und eine langfristig stabile Verarbeitungsfähigkeit sollten getrennt erfasst werden. Sollte sich die Umgebung weiterhin erwärmen, sollte der Test verlängert oder die Wärmeableitung neu geordnet werden.

## Entscheiden Sie anhand der Beobachtung, wo geändert werden soll

Wenn die Gesamttemperatur im Schrank zu hoch ist, sollte der Verbesserung der Schrankbelüftung oder dem Standort der Wärmequelle Vorrang eingeräumt werden. Wenn das Gehäuse kühl und das SoC heiß ist, überprüfen Sie die Thermokontakte erneut. Bei der Bekanntgabe der Abnahmebedingungen werden die tatsächlich gemessenen Konfigurations- und Arbeitsbedingungen aufgeführt. Der gesamte industrielle Temperaturbereich kann nicht auf der Grundlage einer einzigen Prüfung garantiert werden.

## Board-Dokumentation und Quellen

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-forge1) · [Forge1 · Produktseite](https://www.armsom.org/product-page/forge1)
- [FriendlyELEC NanoPi R6S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Linux-Kernel-Temperaturkontrollschnittstelle](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Verwandte Fragen

- [Builds auf Rockchip werden langsamer: Temperatur, Speicher oder Datenträger?](/de/articles/rockchip-build-slowdown-thermal-io/)
- [Radxa-Lüfter dreht, Board bleibt heiß: PWM und Drehzahlrückmeldung prüfen](/de/articles/radxa-fan-pwm-tach-verification/)
