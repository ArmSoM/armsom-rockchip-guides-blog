---
title: UART empfängt, aber TX bleibt still. RTS, CTS und Flusssteuerung prüfen
description: Die Anwendung auf dem Sige3 stellt Daten in die Warteschlange. TX bleibt inaktiv. Erteilt die Gegenstelle eine Sendefreigabe?
excerpt: Die Anwendung auf dem Sige3 stellt Daten in die Warteschlange. TX bleibt inaktiv. Erteilt die Gegenstelle eine Sendefreigabe?
translation_key: rockchip-uart-tx-rts-cts-stall
slug: rockchip-uart-tx-rts-cts-stall
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- UART
- RTS
- CTS
image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image_alt: Gekreuzte Handshake-Leitungen geben die jeweilige Senderichtung frei.
---

## Leitungen verfolgen

Lokales TX mit RX der Gegenstelle verbinden, lokales CTS mit deren RTS. Rückrichtung, gemeinsame Masse und Logikpegel prüfen. Ein Modul mit nur zwei Datenleitungen liefert kein CTS. Beide Seiten nach Protokoll einstellen. Handshake-Pins niemals direkt mit der Versorgung verbinden.

## Pinbelegung und Software prüfen

Der Gerätebaum legt die RTS- und CTS-Pins fest. Die Anwendung aktiviert `CRTSCTS` über termios. Für `/dev/ttyS4` einen freien Datenport ohne Konsole einsetzen. Nach dem Programmstart `stty` lesen. Ein Minus vor `crtscts` kennzeichnet deaktivierte Flusssteuerung.

```bash
dev=/dev/ttyS4
stty -F "$dev" -a
cat /proc/cmdline
cat /proc/tty/driver/serial
```

![Gekreuzte Handshake-Leitungen geben die jeweilige Senderichtung frei.](/assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp)

*Gekreuzte Handshake-Leitungen geben die jeweilige Senderichtung frei.*

## Nach der Freigabe messen

Die Gegenstelle soll den Empfang pausieren und fortsetzen. CTS und TX aufzeichnen. Im Beispiel bedeutet Low eine Freigabe. Ein laufendes Byte kann noch enden. Bleibt TX danach still, Warteschlange, Pin-Gruppe und Richtung des Pegelwandlers prüfen.

Beim Öffnen können Steuerleitungen umschalten. Löst eine davon einen Reset aus, die Parameter in der laufenden Anwendung prüfen und den Port nicht erneut öffnen.

**Warum ändert sich die Einstellung beim Neustart?**

Die Anwendung kann termios beim Öffnen überschreiben. Werte nach der Konfiguration zurücklesen. Die Beispiele für Linux 4.4 und 4.19 mit dem eigenen BSP abgleichen.

## Quellen und weiterführende Artikel

- Rockchip · UART Developer Guide V1.3.0 · RK-KF-YF-088 · S. 4, 7, 12–13
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Hardwaredokumentation](https://docs.armsom.org/armsom-sige3)
- [Rockchip Linux UART: serielle Ports, Konsole, DMA und Flusssteuerung](/de/articles/155-rockchip-linux-uart/)
- [Linux · CRTSCTS](https://man7.org/linux/man-pages/man3/termios.3.html)
