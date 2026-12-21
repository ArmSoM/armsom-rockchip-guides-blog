---
title: Rockchip UART unter Last. Fehlen Bytes oder kommt der Rest später?
description: Liest ein Forge1-Gateway nur einen halben Rahmen, den nächsten Block mit sichern. Die Länge eines einzelnen Lesevorgangs sagt wenig über Verluste aus.
excerpt: Liest ein Forge1-Gateway nur einen halben Rahmen, den nächsten Block mit sichern. Die Länge eines einzelnen Lesevorgangs sagt wenig über Verluste aus.
translation_key: rockchip-uart-rx-burst-loss
slug: rockchip-uart-rx-burst-loss
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Forge1
tags:
- UART
- 8N1
- FIFO
image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image_alt: Zwei kurze Lesevorgänge liefern gemeinsam die vollständige Folge.
---

## Testrahmen nummerieren

Über einen freien Datenport Rahmen mit laufender Nummer, Länge und Prüfsumme senden. Sendeprotokoll, RX-Signal und Rohdaten vor dem Parser vergleichen. Unvollständige Enden aufbewahren und Rahmen anhand der Protokolllänge zusammensetzen. Andere Leser am Port ausschließen.

## Datenmenge während einer Pause berechnen

Bei 8N1 benötigt jedes Byte zehn Bit. Pausiert der Lesethread beim Protokollieren 20 ms, treffen bei 1,5 MBaud rund 3000 Bytes ein. Diese verteilen sich auf Hardware- und Softwarepuffer. Die FIFO-Tiefe lässt sich daraus allein nicht ableiten. Beide Blöcke im Beispiel enthalten zusammen alle fünf Nummern.

```text
8N1         1 + 8 + 1 = 10 bit
115200      11520 B/s × 0.020 s = 230.4 B
1500000    150000 B/s × 0.020 s = 3000 B

TX          40  41  42  43  44
RX          40  41  42  43  44
read #1     40  41
read #2             42  43  44
```

![Zwei kurze Lesevorgänge liefern gemeinsam die vollständige Folge.](/assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp)

*Zwei kurze Lesevorgänge liefern gemeinsam die vollständige Folge.*

## Die erste Lücke suchen

Fehlt der Rahmen schon an RX, Sender und Leitung prüfen. Fehlt er erst im Rohprotokoll, Überlaufzähler vor und nach dem Lauf vergleichen und weitere Leser suchen. Vollständige Rohdaten mit wechselnden Blockgrenzen erneut durch den Parser schicken.

Falls verfügbar, `/proc/tty/driver/serial` vor und nach dem Lauf sichern. Die Änderungen bei rx, oe und fe am selben Port vergleichen. Fehlende Felder belegen keine Fehlerfreiheit. Signal und Rohdaten aufbewahren.

**Beweist eine niedrigere Baudrate einen zu kleinen Puffer?**

Auch die Signalreserve ändert sich. Zur ursprünglichen Rate zurückkehren, Schreibzugriffe auslagern und Lücken sowie längste Lesepausen vergleichen.

## Quellen und weiterführende Artikel

- Rockchip · UART FAQ V1.0.0 · RK-PC-YF-164 · S. 10–13
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Hardwaredokumentation](https://docs.armsom.org/armsom-forge1)
- [Rockchip UART FAQ: Baudrate, Pins, Interrupts, DMA und Boot-Diagnose](/de/articles/156-rockchip-uart-faq/)
- [Linux · termios(3)](https://man7.org/linux/man-pages/man3/termios.3.html)
