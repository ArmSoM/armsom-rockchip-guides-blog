---
title: 'Radxa ZERO 3E oder 3W für einen Datenlogger: Kabel oder WLAN?'
description: Radxa ZERO 3E und ZERO 3W platzieren die Verbindungsmethoden an verschiedenen Stellen.
excerpt: Radxa ZERO 3E und ZERO 3W platzieren die Verbindungsmethoden an verschiedenen Stellen. Wenn Sie eine kleine Platine zur Befestigung im Schrank auswählen oder die Herstellung eines ArmSoM-Industrieterminals vorbereiten, zeichnen Sie zunächst die Kabel und Wartungskanäle, die vor Ort verlegt werden dürfen, und überlegen Sie dann, wie klein die Platine ist.
translation_key: radxa-zero-3e-3w-field-network
slug: radxa-zero-3e-3w-field-network
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Wenn Sie eine kleine Platine zur Befestigung im Schrank auswählen oder die Herstellung eines ArmSoM-Industrieterminals vorbereiten, zeichnen Sie zunächst die Kabel und Wartungskanäle, die vor Ort verlegt werden dürfen, und überlegen Sie dann, wie klein die Platine ist.

## Beseitigen Sie Fehler vor Ort im Netzwerk

Metallbarrieren im Schrank, der Austausch von Zugangspunkten und ein einziger externer Netzwerkausgang wirken sich auf die drahtlose Bereitstellung aus. Bei kabelgebundenen Bereitstellungen müssen der Switch-Standort, die Ports und die Kabellängen berücksichtigt werden. Wenn der Installationsort für längere Zeit feststeht, können die Verkabelungskosten sofort abgeschätzt werden. Bei häufigen Standortwechseln sind Neuanbindung und zusätzliche Übertragung die Hauptkosten.

## Entwerfen Sie eine Netzwerktrennung

Lassen Sie das Gerät entsprechend der tatsächlichen Frequenz sammeln, trennen Sie die Uplink-Verbindung und stellen Sie sie zehn Minuten später wieder her. Überprüfen Sie die Wiederherstellungszeit des ersten Pakets, das Cache-Wachstum und die historische Datensequenz. Erfassen Sie separat, ob die lokale Erfassung unterbrochen ist und ob Segmente in der Cloud fehlen. Durch einfaches Ausführen von Ping werden keine doppelten Datensätze und keine Wiederverbindung der Anwendung erkannt.

## Produktgrenzen klären

Wenn die Anforderungen auch einen Feldbus im Schaltschrank umfassen, sollten die elektrische Schnittstelle, die Isolierung und die Klemmenblöcke separat bewertet werden. Das Schreiben des Netzwerks, der Sammelschnittstelle und der Wartungsmethode in drei Spalten kann erklären, warum dasselbe kleine Terminal unterschiedliche Platinentypen verwendet.

## Board-Dokumentation und Quellen

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-forge1) · [Forge1 · Produktseite](https://www.armsom.org/product-page/forge1)
- [Hardware-Schnittstelle der Radxa ZERO 3-Serie](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Dokumentation zur Linux Wireless iw-Nutzung](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Verwandte Fragen

- [WLAN-Unterbrechungen beim Roaming eines mobilen Radxa-ZERO-3W-Datenloggers messen](/de/articles/radxa-zero3w-wifi-roam-loss-window/)
- [NanoPi-Gateway oder ArmSoM-Einplatinenrechner für die Messdatenerfassung?](/de/articles/nanopi-router-or-sbc-acceptance/)
