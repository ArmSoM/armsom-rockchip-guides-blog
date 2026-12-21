---
title: "RK3568 mit Gigabit-RGMII und Paketverlust: An welchem Port steigen die CRC-Fehler?"
description: "Fehlerzuwachs an beiden Linkpartnern vergleichen und die Übertragungsrichtung prüfen, bevor Sie MAC- oder PHY-Timing auf dem RK3568 ändern."
excerpt: "Fehlerzuwachs an beiden Linkpartnern vergleichen und die Übertragungsrichtung prüfen, bevor Sie MAC- oder PHY-Timing auf dem RK3568 ändern."
translation_key: "rgmii-gigabit-crc-counters"
slug: "rgmii-gigabit-crc-counters"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: []
tags: ["RK3568", "RGMII", "Ethernet", "PHY"]
image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image_alt: "TXC/TXD-Zeitverlauf im RGMII-Leitfaden von Rockchip"
---

Ein Ethernet-Port des RK3568 meldet 1000 Mbit/s Vollduplex, während große Übertragungen stocken. Die ausgehandelte Rate zeigt, dass sich PHY und Gegenstelle auf einen Modus geeinigt haben. Für die Qualität unter Last zählt, wie viele Fehler beide Empfänger während derselben Übertragung zusätzlich erfassen.

## Zählerstände für dasselbe Zeitfenster vergleichen

Nutzen Sie eine feste Gegenstelle im Testnetz. Ermitteln Sie das Interface mit `ip -br link` und ersetzen Sie unten `eth0`. Speichern Sie die Ausgaben vor und nach einer bekannten Dateiübertragung oder Ihrem Durchsatztest. Erfassen Sie Richtung, Dauer, ausgehandelte Rate und die Portzähler der Gegenstelle.

```bash
ethtool eth0
ip -s link show dev eth0
ethtool -S eth0 | grep -Ei 'crc|fcs|align|drop|miss|fifo'
```

Welche Zähler vorhanden sind und wie sie heißen, hängt vom Treiber ab. Fehlt `rx_crc_errors`, wird dieser Wert unter dem Namen nicht bereitgestellt. Sichern Sie die vollständige Ausgabe und prüfen Sie die Treiberdefinition. Ein Neustart oder Treiberreset kann Zähler zurücksetzen und die Differenz unbrauchbar machen. [Linux-Netzwerkstatistiken](https://docs.kernel.org/networking/statistics.html)

## Über die Fehlerrichtung den nächsten Test wählen

| Was nimmt zu? | Nächster Versuch |
| --- | --- |
| RX-CRC-Fehler am Board | Ein kurzes geprüftes Kabel und einen anderen Gegenport testen. Übertragungsrichtung beibehalten. |
| RX-FCS-Fehler an der Gegenstelle, wenn das Board sendet | Zähler des Gegenports sichern und ein zweites Board an demselben Port vergleichen. |
| Software-Drops oder überlaufende Queues bei stabilen CRC-Zählern | CPU-Last, Warteschlangen, Puffergrößen und Verkehrslast prüfen. |
| Fehler nur bei Gigabit oder nach Erwärmung | Bei unveränderter Versorgung und Verkabelung wiederholen, dann Timing und Signalqualität prüfen. |

## Wer fügt die RGMII-Verzögerung ein?

![TXC/TXD-Zeitverlauf im RGMII-Leitfaden von Rockchip](/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp)

Zeichnen Sie die Taktpfade zwischen MAC, PHY und Leiterplatte für beide Richtungen nach. Prüfen Sie PHY-Straps und Register, den Linux-Eintrag `phy-mode` und die Verzögerungseinstellungen des Rockchip-MAC. `rgmii-id`, `rgmii-rxid` und `rgmii-txid` sehen unterschiedliche Verzögerungen auf PHY-Seite vor. Kontrollieren Sie die Umsetzung im installierten Treiber. Sichern Sie die ursprünglichen Werte, ermitteln Sie das Timingfenster nach Boardanleitung und wiederholen Sie den Test bei identischer Last und Temperatur. [PHY-Dokumentation des Linux-Kernels](https://docs.kernel.org/networking/phy.html) · [Rockchip-Beispiel zum RGMII-Timingfenster](/de/articles/066-rockchip-rgmii-delayline/)
