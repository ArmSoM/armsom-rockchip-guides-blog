---
title: Systemabbilder für Radxa und ArmSoM nach Quelle, Prüfsumme und Board-Revision verwalten
description: In der Szene heißt es „das letzte Mal verwendete Debian-Image“, dem normalerweise nicht genügend Informationen zur Reproduktion fehlen.
excerpt: In der Szene heißt es „das letzte Mal verwendete Debian-Image“, dem normalerweise nicht genügend Informationen zur Reproduktion fehlen. Unabhängig davon, ob Sie den offiziellen Radxa-Download oder das ArmSoM-Release-Image verwenden, sollten Datei, Quelle, Board-Typ und nachfolgende Änderungen aufgezeichnet werden. Dateinamen und -daten sind nur für die unterstützte Suche geeignet.
translation_key: radxa-download-image-provenance
slug: radxa-download-image-provenance
lang: de
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Unabhängig davon, ob Sie den offiziellen Radxa-Download oder das ArmSoM-Release-Image verwenden, sollten Datei, Quelle, Board-Typ und nachfolgende Änderungen aufgezeichnet werden. Dateinamen und -daten sind nur für die unterstützte Suche geeignet.

## Behalten Sie zwei Ebenen von Abstracts bei

Speichern Sie zunächst die Download-Seite, die Release-Version und die vom Hersteller bereitgestellten Verifizierungsinformationen und zeichnen Sie dann den SHA-256 der tatsächlichen Archivdatei auf. Das komprimierte Paket und das dekomprimierte Bild sind zwei Objekte. Es muss angegeben werden, welches gezählt wird. Selbstberechnete Zusammenfassungen können spätere Änderungen erkennen, und die Glaubwürdigkeit der Quelle hängt weiterhin von Beweisen wie dem Veröffentlichungskanal ab.

## Schreiben Sie die Differenz als inkrementellen Datensatz

Das Originalbild, das Anwendungsinstallationspaket, das Board-Level-Overlay und die Feldparameter werden separat nummeriert. Wenn das Testproduktionspersonal die Lüfterstrategie im System manuell anpasst, notieren Sie den Änderungsinhalt und die entsprechende Akzeptanz. Es existiert nur eine geänderte Kopie der gesamten Datei, sodass es schwierig ist zu erklären, warum sich die nächste Version anders verhält.

## Üben Sie eine Reparatur

Geben Sie den Wartungskollegen nur die Gerätenummer und diese Versionstabelle, lassen Sie sie das ursprüngliche System und die erforderliche Konfiguration finden, es auf der Ersatzplatine wiederherstellen und den geschäftlichen Selbsttest durchführen. Die Rekonstruktion eines Terminals aus Aufzeichnungen ist überzeugender als ein „vollständig ausgefülltes“ Formular.

## Erzeugen Sie eine lokale Zusammenfassung für das vorliegende Bild

~~~sh
sha256sum ./board-image.img
~~~

Ersetzen Sie board-image.img durch den tatsächlichen Dateinamen und geben Sie an, ob es sich um ein komprimiertes Paket oder ein entpacktes Bild handelt.

## Board-Dokumentation und Quellen

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-cm5) · [CM5 · Produktseite](https://www.armsom.org/cm5)
- [Radxa ROCK 5B offizielle Download-Seite](https://docs.radxa.com/en/rock5/rock5b/download)
- [Carrier-Board-Design für ArmSoM CM5: Vom Raspberry-Pi-Prototyp zum Produkt](https://blog.armsom.org/de/articles/019-cm5-carrier-production/)

## Verwandte Fragen

- [Die Wiederherstellung eines Orange-Pi-eMMC-Backups testen](/de/articles/orange-pi-emmc-backup-restorability/)
- [Ein Raspberry-Pi-Projekt auf mehrere ArmSoM-Boards klonen und Gerätekennungen getrennt halten](/de/articles/pi-golden-image-device-identity/)
