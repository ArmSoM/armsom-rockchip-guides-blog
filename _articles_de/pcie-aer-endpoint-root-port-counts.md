---
title: Darf man PCIe-AER-Zähler von Root-Port und Endgerät addieren?
description: An beiden Stellen zwei Messwerte aufnehmen und zuerst klären, was der jeweilige Zähler beobachtet.
excerpt: An beiden Stellen zwei Messwerte aufnehmen und zuerst klären, was der jeweilige Zähler beobachtet.
translation_key: pcie-aer-endpoint-root-port-counts
slug: pcie-aer-endpoint-root-port-counts
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- PCIe
- AER
- Linux
image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image_alt: Beide Zähler steigen um drei; dieselbe Meldung kann an beiden Stellen erfasst werden.
---

## Die Verbindung skizzieren

Mit lspci -t Endgerät und übergeordneten Root-Port identifizieren. Beide PCI-Adressen und weitere Geräte unterhalb des Ports erfassen. Liefert Linux AER-Statistiken, beobachtet aer_dev_correctable Fehler am Gerät, aer_rootport_total_err_cor dagegen am Root-Port empfangene Meldungen.

## Zwei Differenzen auswerten

Steigt Receiver Error am Endgerät von 2 auf 5 und der Zähler korrigierbarer Meldungen am Root-Port von 8 auf 11, betragen beide Differenzen drei. Eine Meldung aus dem nachgelagerten Zweig kann auch den Port erreichen. Daraus sechs unabhängige Fehler oder eine Paketverlustrate abzuleiten wäre unbegründet.

![Beide Zähler steigen um drei; dieselbe Meldung kann an beiden Stellen erfasst werden.](/assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp)

*Beide Zähler steigen um drei; dieselbe Meldung kann an beiden Stellen erfasst werden.*

```bash
lspci -t
ep=/sys/bus/pci/devices/0000:01:00.0
rp=/sys/bus/pci/devices/0000:00:01.0
cat "$ep/aer_dev_correctable"
cat "$rp/aer_rootport_total_err_cor"
```

## Den Ursprung eingrenzen

Gleich lange Ruhe- und Lastintervalle innerhalb eines Systemstarts erfassen. Namen, PCI-Adressen, Linkbreite, Geschwindigkeit und zeitgleiche Kernelmeldungen sichern. Steigt nur der Root-Port-Zähler, den gesamten nachgelagerten Zweig prüfen. Ein fehlender Statistikpfad bleibt ein unbekannter Messwert.

Die einzelnen Fehlernamen aufbewahren. Receiver Error am Endgerät und die Gesamtzahl aller korrigierbaren Portmeldungen erfassen unterschiedliche Ereignismengen. Ihre Differenz zählt keine verlorenen Meldungen.

**Wie grenzt man bei zwei Endpunkten am selben Root-Port ein Problem ein?**

Zuerst beide im Leerlauf messen. Dann nur A und anschließend nur B belasten. Zu Beginn und Ende jedes Fensters die Zähler des Root-Ports und beider Endpunkte erfassen. Tritt der Zuwachs wiederholt nur bei Last auf A auf, dessen Zweig und Protokolle untersuchen.

## Quellen und weiterführende Lektüre

- [Linux · PCIe AER](https://docs.kernel.org/PCI/pcieaer-howto.html)
- [Linux · AER counter ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-bus-pci-devices-aer_stats)
- [Rockchip-PCIe-Leistung: DMA, BAR, Interrupts, NVMe-Tests und Busoptimierung](/de/articles/111-rockchip-pcie-performance/)
