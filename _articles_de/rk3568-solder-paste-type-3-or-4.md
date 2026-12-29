---
title: Lotpaste für RK3568-Platinen wählen – Typ 3 oder Typ 4?
description: Bei 0,65 mm Ballabstand kommen zwei Korngrößen infrage. An zwei Schablonenöffnungen mit 200 und 185 µm Breite lässt sich entscheiden, wann sich ein Probedruck mit Typ 4 lohnt.
excerpt: Bei 0,65 mm Ballabstand kommen zwei Korngrößen infrage. An zwei Schablonenöffnungen mit 200 und 185 µm Breite lässt sich entscheiden, wann sich ein Probedruck mit Typ 4 lohnt.
translation_key: rk3568-solder-paste-type-3-or-4
slug: rk3568-solder-paste-type-3-or-4
lang: de
date: '2026-12-29'
author: ArmSoM Editorial
category: production
products:
- Sige3
tags:
- RK3568
- RK3568B2
- SMT
- SAC305
- BGA
- SPI
image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image_alt: Bei 200 µm Öffnungsbreite ragen fünf große Partikel von Typ 3 um 25 µm über den Rand hinaus. Bei Typ 4 bleiben 10 µm frei.
---

**Ist die schmalste rechteckige Öffnung 200 µm breit, empfiehlt sich für den ersten Probedruck Typ 4.** Gibt es auf derselben Schablone noch eine Öffnung mit 185 µm Breite, sollte der Schablonenhersteller diese Stelle vorab prüfen. Aus dem Ballabstand des RK3568 allein lassen sich beide Fälle kaum beurteilen.

Der [ArmSoM Sige3](https://www.armsom.org/sige3) verwendet laut [Hardwaredokumentation](https://docs.armsom.org/armsom-sige3) den RK3568B2. Das Beispiel behandelt die Vorserie einer kundenspezifischen Platine derselben Prozessorfamilie. Beide Maße sind frei gewählt. Sie geben weder die Fertigungsmaße noch Messwerte des Sige3 wieder. Wer fertig bestückte Platinen kauft, kann diesen Schritt überspringen.

## Welches Bauteil bestimmt die Korngröße?

SAC305 bezeichnet die Legierung, die Bezeichnungen Type 3 und Type 4 betreffen die Korngröße. Zwei Pasten mit der Aufschrift SAC305 können sich im Druck unterschiedlich verhalten. Zuerst die vollständige Bestellnummer mit der Gehäusezeichnung abgleichen und die [Ballbelegung des RK3568](/de/articles/rk3568-package-pin-reference/) prüfen. Die 0,65 mm bezeichnen den Abstand zweier benachbarter Ballmittelpunkte. Form und Breite der Öffnung sowie die lokale Foliendicke stehen in der Schablonenzeichnung.

Rockchip nennt für 0,80 und 0,65 mm Raster Typ 3 bis Typ 4, für 0,50 und 0,40 mm Typ 4. Ein Steckverbinder mit 0,40 mm Raster auf derselben Seite spricht daher für einen ersten Versuch mit Typ 4. Auch die kleinsten Öffnungen für Steckverbinder und passive Bauteile im selben Druckgang prüfen.

## Wie viel Platz bleibt bei 200 µm Breite?

Nach dem [Leitfaden von Indium](https://www.indium.com/wp-content/uploads/2025/03/Powder-Choice-and-Stencil-Design-Guidelines-APPNOTE-97742-A4-R4-1.pdf) (Formular 97742, R4, S. 1) sollten bei länglichen Rechtecken fünf Körner an der Obergrenze des Größenbereichs nebeneinander auf die kurze Seite passen. Die Reserve entspricht der Breite abzüglich des fünffachen oberen Korndurchmessers. Alle Maße in µm.

| Typ | Korn | 5 × max | Reserve |
|---|---:|---:|---:|
| Type 3 | 25–45 | 225 | −25 |
| Type 4 | 20–38 | 190 | +10 |

![Bei 200 µm Öffnungsbreite ragen fünf große Partikel von Typ 3 um 25 µm über den Rand hinaus. Bei Typ 4 bleiben 10 µm frei.](/assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp)

*Die gestrichelten blauen Linien markieren die Ränder der Öffnung. Die Kreise zeigen den oberen Wert des jeweiligen Korngrößenbereichs. In der Paste variieren Größe und Anordnung der Körner.*

Die Fertigungstoleranz kann die 10 µm Reserve aufbrauchen. Gibt der Hersteller für die fertige Öffnung eine Mindestbreite von 188 µm an, ergibt sich 188 − 190 = −2 µm. Daher neben dem Nennmaß von 200 µm das kleinste zulässige Fertigmaß und die Toleranz erfragen. Für runde und quadratische Öffnungen gibt Indium eigene Kriterien an. Sie bleiben bei dieser Rechnung außen vor.

## Rechteckige Öffnungen mit Python prüfen

Aus den Schablonendaten die länglichen Rechtecke einer Seite und eines Druckgangs auswählen. Die Maße in Mikrometer umrechnen und die kurze Seite zuerst in `rect.csv` eintragen. Aus 0,200 mm wird 200. Die beiden Positionskennzeichen sind fiktiv.

```text
ref,short_um,long_um
J1,200,450
U2,185,400
```

Die Datei `check_rect.py` verwendet die Standardbibliothek ab Python 3.9. Bei einer Null, einem Quadrat oder vertauschten Seiten stoppt das Skript mit dem Positionskennzeichen. Nach der Korrektur erneut starten.

```python
import csv
from decimal import Decimal

with open("rect.csv", encoding="utf-8-sig", newline="") as f:
    for row in csv.DictReader(f):
        a = Decimal(row["short_um"])
        b = Decimal(row["long_um"])
        if not (a.is_finite() and b.is_finite() and 0 < a < b):
            raise ValueError(row["ref"])
        for grade, d in [(3, 45), (4, 38)]:
            margin = a - 5 * d
            print(row["ref"], f"T{grade}", f"{margin:+f}", "um")
```

Den Befehl im Verzeichnis der beiden Dateien ausführen.

```bash
python3 check_rect.py
```

Die Werte mit Vorzeichen geben die Reserve in Mikrometern an. `um` steht für µm.

```text
J1 T3 -25 um
J1 T4 +10 um
U2 T3 -40 um
U2 T4 -5 um
```

Bei J1 bleiben mit Typ 4 noch 10 µm, bei U2 fehlen 5 µm. Wurde für U2 versehentlich die Breite der Kupferfläche übernommen? Auch die Einheit und eine mögliche lokale Ausdünnung der Schablone prüfen. Diese beeinflusst das Auslösen der Paste, die Breitenreserve bleibt bei −5 µm. Die bestätigten Maße mit beiden Lieferanten besprechen. Eine eigenmächtige Vergrößerung kann zu Lotbrücken führen.

## Wann darf das Team die um 09:00 entnommene Dose öffnen?

Das RK3568-Dokument nennt SAC305, einen Flussmittelanteil von 10 % bis 11,5 %, 2–10 °C Lagertemperatur und 3–4 Stunden zum Temperieren. Das technische Datenblatt (TDS) der Paste, die Charge und das Lagerprotokoll prüfen. Bei Entnahme um 09:00 Uhr die Temperatur zwischen 12:00 und 13:00 Uhr kontrollieren. Die Dose verschlossen auf Raumtemperatur kommen lassen. Ist sie noch kühl, länger warten und keine externe Wärme zuführen. Entnahme, Temperaturkontrolle, Öffnen und Auftrag protokollieren. Verarbeitungszeit nach dem Öffnen und Standzeit auf der Schablone getrennt verfolgen. Siehe auch die [Hinweise von Kester](https://www.kester.com/Portals/0/Documents/Knowledge%20Base/Kester-Solder-Paste-Handling-Guidelines-Solder-Paste-Americas-EN-24Jun21-RB.pdf?ver=2021-07-01-112336-357), S. 2.

## Welche Nachweise gehören zur Druckfreigabe?

1. **Positionen getrennt auswerten.** Schablonenrevision, Rakeleinstellung und Platinenunterstützung konstant halten. Mittels Lotpasteninspektion (SPI) Volumen, Fläche und Versatz an J1, U2 und einer Kontrollgruppe messen. Die laufende Serie mit dem ersten Druck nach einer Pause vergleichen. Für die Freigabe gelten die produktspezifischen Grenzwerte.
2. **Fehlerbild eingrenzen.** Bei dauerhaft zu wenig Paste nur an U2 zuerst auf verstopfte Öffnungen, Wandbeschaffenheit und Auslöseverhalten achten. Bei gleichgerichtetem Versatz an vielen Stellen Ausrichtung und Unterstützung prüfen. Das [Beispiel zur Pastenübertragung](/de/articles/rk3588-stencil-paste-transfer-spi/) mit den eigenen Abmessungen durchrechnen.
3. **Reflow separat prüfen.** Rockchip nennt für RK3568 und SAC305 eine Dauer von 60–90 Sekunden über 220 °C und eine Spitze von 245 ± 5 °C. Das auf der Platine gemessene Profil mit dem TDS und den Temperaturgrenzen der Bauteile abgleichen. Druckprotokoll und freigegebenes Profil in der [Seriencheckliste](/de/articles/rockchip-hardware-production-checklist/) ablegen.

Grundlage — Rockchip, *RK3568 Reflow*, öffentliches Merkblatt ohne Versions- und Datumsangabe, S. 1, §1 zur Lotpaste und §2 zum SMT-Reflow. Vor Produktionsbeginn die aktuellen Gehäuse- und Prozessunterlagen für die genaue RK3568B2-Variante prüfen.
