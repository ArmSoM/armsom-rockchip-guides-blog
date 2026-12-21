---
title: Welcher Port sendet? Rockchip GMAC mit iperf3 prüfen
description: Prüfen Sie bei Sige5 oder Sige7 mit zwei Ports zuerst den Datenweg. Lassen Sie das Board als iperf3-Client laufen und ändern Sie zwischen zwei Messungen nur die Richtung.
excerpt: Prüfen Sie bei Sige5 oder Sige7 mit zwei Ports zuerst den Datenweg. Lassen Sie das Board als iperf3-Client laufen und ändern Sie zwischen zwei Messungen nur die Richtung.
translation_key: rockchip-gmac-iperf3-tx-rx-signal-quality
slug: rockchip-gmac-iperf3-tx-rx-signal-quality
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
- Sige7
tags:
- GMAC
- iperf3
- RGMII
image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image_alt: Die Pfeile zeigen die Nutzdatenrichtung. Die Signalqualität wird separat geprüft.
---

## Vom Kabel zum Controller

Schließen Sie jeweils einen Testport an. Halten Sie Gegenstelle, Kabel und Switch-Pfad konstant. Prüfen Sie Route, Gerätenamen, ausgehandelte Rate und Treiber. Ersetzen Sie Beispieladresse und `eth0`. Unterscheiden Sie im Schaltplan GMAC mit externem RGMII-PHY von einem separaten Netzwerkcontroller. Die Messpunkte unterscheiden sich.

```bash
ip route get 192.0.2.10
ethtool -i eth0
ethtool eth0
ip -s link show dev eth0
```

## Wer sendet?

Starten Sie den Server am PC. Normal sendet das Board die Nutzdaten, mit `-R` empfängt es sie. Erfassen Sie beidseitig die Differenzen der Paket-, Fehler- und Verlustzähler pro Lauf. TCP-Bestätigungen laufen zurück, daher ändern sich beide Bytezähler.

**PC**

```bash
iperf3 -s
```

**ArmSoM**

```bash
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30 -R
ip -s link show dev eth0
```

![Die Pfeile zeigen die Nutzdatenrichtung. Die Signalqualität wird separat geprüft.](/assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp)

*Die Pfeile zeigen die Nutzdatenrichtung. Die Signalqualität wird separat geprüft.*

## Die nächste Messung planen

Ist nur das Senden langsam, testen Sie ein geprüftes Kabel und kontrollieren Sie CPU, Warteschlangen und Empfangszähler am PC. Bei RGMII laufen TXC/TXD zum PHY und RXC/RXD zurück. Reproduzieren Sie den Befund vor der elektrischen Prüfung.

Laufen beide Tests über eth1, sagen null Verluste auf `eth0` wenig über den Testport aus. Prüfen Sie in der Route dev für das Gerät und src für die lokale Adresse.

**Belegt guter Durchsatz die Signalqualität?**

Der Wert gilt für diese Last. Für die elektrische Prüfung brauchen Sie passende Geschwindigkeit, PHY-Testmodus, Prüfvorrichtung und Messprotokoll.

## Quellen und weiterführende Artikel

- Rockchip Developer Guide GMAC Ethernet SQ Test V1.0.0 · RK-KF-YF-130 · S. 4–5, 9–12
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [Rockchip Linux GMAC: vollständiger Leitfaden zu PHY, MAC-Adresse, PTP und TX/RX-Debugging](/de/articles/063-rockchip-linux-gmac/)
- [ESnet · iperf3](https://software.es.net/iperf/invoking.html)
