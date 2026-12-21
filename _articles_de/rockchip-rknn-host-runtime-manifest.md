---
title: RKNN-Modelle mit passender Rockchip-Laufzeit und passendem Systemabbild ausliefern
description: Die Modelldatei trägt die Bezeichnung „neueste Version“ und kann kaum zur Fehlerlokalisierung vor Ort verwendet werden.
excerpt: Die Modelldatei trägt die Bezeichnung „neueste Version“ und kann kaum zur Fehlerlokalisierung vor Ort verwendet werden. Eine zuverlässige RKNN-Bereitstellung muss beantworten können, auf welchen SoC das Modell konvertiert wurde, mit welchem ​​Toolset es generiert wurde und auf welchem ​​Zielbild es verifiziert wurde. Die Bereitstellung dieser Fakten zusammen mit dem Modell ist effizienter als die Speicherung eines separaten Transformationsskripts.
translation_key: rockchip-rknn-host-runtime-manifest
slug: rockchip-rknn-host-runtime-manifest
lang: de
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Eine zuverlässige RKNN-Bereitstellung muss beantworten können, auf welchen SoC das Modell konvertiert wurde, mit welchem ​​Toolset es generiert wurde und auf welchem ​​Zielbild es verifiziert wurde. Die Bereitstellung dieser Fakten zusammen mit dem Modell ist effizienter als die Speicherung eines separaten Transformationsskripts.

## Hinterlassen Sie für jedes Produkt eine Identität

Notieren Sie die Prüfwerte, die Version des Konvertierungstools, die Zielplattform, die Eingabegröße, die Quantisierungskonfiguration und die Beispieleingabe des Originalmodells und der RKNN-Datei. Das Board-Ende zeichnet dann die tatsächlich geladene Laufzeit, Treiberinformationen, System-Image und Anwendungsversion auf. Die auf dem Entwicklungscomputer installierten Bibliotheken entsprechen nicht denen, die vom Zielprozess geladen werden.

## Platzieren Sie ein erkennbares Akzeptanzbild

Wählen Sie ein Bild aus, dessen Position, Kategorie und Menge leicht manuell überprüft werden können, und speichern Sie die Toleranz zwischen den Ergebnissen der Eingabevorverarbeitung und der erwarteten Ausgabe. Führen Sie nach der Bereitstellung zuerst das offizielle Referenzprogramm und dann das Geschäftsprogramm aus. Wenn Ersteres gelingt und Letzteres scheitert, kann der Umfang auf die Eingabeverarbeitung, Verknüpfung oder Nachbearbeitung eingegrenzt werden.

## So führen Sie einen Rollback durch, wenn ein Problem auftritt

Behalten Sie die zuletzt übergebene Modell-, Programm- und Betriebsumgebungsbeschreibung in Gruppen bei. Wenn nach dem Ersetzen des Modells eine Anomalie auftritt, verwenden Sie zunächst das ursprüngliche Akzeptanzdiagramm zur erneuten Überprüfung und führen Sie dann ein Rollback für eine einzelne Variable durch. Diese Aufzeichnung kann den beiden Teams auch dabei helfen, zu bestätigen, ob es sich bei dem „gleichen Modell“ tatsächlich um dasselbe Dokument handelt.

## Was beim Einsatz und bei der Übergabe hintereinander gespart werden muss

| Objekt | Fragen, die beantwortet werden müssen |
| --- | --- |
| Modell | Was ist der Ziel-SoC und die Dateizusammenfassung? |
| Konvertierung | Welche Version des Tools hat welchen Eingabesatz verarbeitet? |
| Brettende | Welche Bibliothek wird tatsächlich von der Anwendung geladen? |
| Akzeptanz | Welcher Leistung und Toleranz entspricht die feste Eingabe? |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Verwandte Fragen

- [RKNN-Modell vom RK3588 auf RK3576 übertragen: Konvertierung und Prüfung](/de/articles/rockchip-npu-model-cross-target/)
- [Systemabbilder für Radxa und ArmSoM nach Quelle, Prüfsumme und Board-Revision verwalten](/de/articles/radxa-download-image-provenance/)
