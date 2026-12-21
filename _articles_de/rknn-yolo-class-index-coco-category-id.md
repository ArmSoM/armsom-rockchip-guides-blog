---
title: RKNN zeichnet die richtige Box. Warum stimmt die Klasse bei der COCO-Auswertung nicht?
description: Eine Erkennung vom Modellindex über die angezeigte Beschriftung bis zur exportierten Kategorie verfolgen.
excerpt: Eine Erkennung vom Modellindex über die angezeigte Beschriftung bis zur exportierten Kategorie verfolgen.
translation_key: rknn-yolo-class-index-coco-category-id
slug: rknn-yolo-class-index-coco-category-id
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- YOLOv8
- COCO
image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image_alt: Modellindex 11 steht für stop sign mit COCO-ID 13; die 12 ist übersprungen.
---

## Drei Werte für eine Box

Für ein festes Bild auf dem ArmSoM-Board den nullbasierten Klassenindex, die nachgeschlagene Beschriftung und die category_id aus der exportierten JSON-Datei protokollieren. Selbst bei identischen Koordinaten und Konfidenzen sucht die Auswertung mit einer falschen ID nach Objekten der falschen Kategorie.

## Eine Lücke in der Nummerierung testen

Im COCO-Beispiel für YOLOv8 aus dem Rockchip Model Zoo steht Index 0 für person und die Datensatz-ID 1. Aussagekräftiger ist Index 11. Er steht für stop sign mit ID 13. Wer pauschal eins addiert, schreibt 12. Ein Test allein mit person findet den Fehler nicht.

![Modellindex 11 steht für stop sign mit COCO-ID 13; die 12 ist übersprungen.](/assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp)

*Modellindex 11 steht für stop sign mit COCO-ID 13; die 12 ist übersprungen.*

```python
category_by_index = {0: 1, 10: 11, 11: 13}
for index in (0, 10, 11):
    print(index, category_by_index[index])
assert category_by_index[11] == 13
```

## Die Zuordnung mitliefern

Klassenreihenfolge aus dem Training und Kategorien des Zieldatensatzes gemeinsam mit dem Modell versionieren. Zwei Nachbarklassen und eine Klasse hinter einer Lücke im erzeugten JSON prüfen. Stimmt schon die Anzeige nicht, die Labelreihenfolge prüfen. Scheitert nur die Auswertung, zuerst den Exporter kontrollieren.

Ein eigener Datensatz kann drei Klassen mit den IDs 2, 7 und 19 haben. Diese in Trainingsreihenfolge explizit zuordnen. Liegt ein Index außerhalb der Klassenzahl, vor der Auswertung die Versionen von Modell und Tabelle prüfen.

**Im Bild steht „stop sign“. Warum trotzdem die JSON-Datei prüfen?**

Für ein Bild mit einem einzelnen Stoppschild den Index, die eingeblendete Klasse und die exportierte ID derselben Box erfassen. Steht dort bei der üblichen COCO-Reihenfolge mit 80 Klassen „11, stop sign, 11“, die Exportzuordnung korrigieren. Der letzte Wert muss 13 lauten. Mit demselben Bild erneut testen.

## Quellen und weiterführende Lektüre

- [Rockchip Model Zoo · YOLOv8](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/python/yolov8.py)
- [Warum eine RKNN-Erkennung an der INT8-Schwelle verschwindet](/de/articles/rknn-int8-score-threshold-boundary/)
