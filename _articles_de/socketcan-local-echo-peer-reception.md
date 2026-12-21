---
title: SocketCAN zeigt meinen gesendeten CAN-FD-Frame. Wie belege ich den Empfang beim Gegenüber?
description: Auf einem Prüfstand mit zwei Knoten Sendeauftrag, lokales Echo und Lesevorgang der Gegenstelle über Sequenznummern verbinden.
excerpt: Auf einem Prüfstand mit zwei Knoten Sendeauftrag, lokales Echo und Lesevorgang der Gegenstelle über Sequenznummern verbinden.
translation_key: socketcan-local-echo-peer-reception
slug: socketcan-local-echo-peer-reception
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- SocketCAN
- CAN FD
- Linux
image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image_alt: Lokal erscheinen drei Frames. Im Protokoll der Gegenanwendung fehlt Nummer 42.
---

## Zwei Sockets auf einem Host

Ein CAN_RAW-Socket sendet, ein zweiter hört auf derselben Schnittstelle zu. Da lokaler Loopback normalerweise aktiv ist, kann der zweite die ausgehenden Frames sehen. Der Empfang der eigenen Nachrichten am Sende-Socket ist eine gesonderte, standardmäßig deaktivierte Option. Host, Interface und Socket-Rolle im Log kennzeichnen.

## BRS und ACK einordnen

BRS fordert bei CAN FD den Bitratenwechsel in der Datenphase an. Das lokal protokollierte Flag belegt keinen Empfang bei einem bestimmten Peer. Ein ACK zeigt im regulären Busbetrieb die Bestätigung durch einen Knoten. Es sagt nichts über den Lesezugriff einer Anwendung. Virtueller CAN und interner Loopback prüfen keine physische Verbindung zweier Boards.

![Lokal erscheinen drei Frames. Im Protokoll der Gegenanwendung fehlt Nummer 42.](/assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp)

*Lokal erscheinen drei Frames. Im Protokoll der Gegenanwendung fehlt Nummer 42.*

```bash
ip -details -statistics link show can0
candump can0
```

## Sequenzen abgleichen

Auf einem isolierten Prüfstand eine vereinbarte Test-ID verwenden. Sieht der Sender 41, 42 und 43, die Gegenanwendung aber nur 41 und 43, Empfangsfilter, Warteschlange und Vollständigkeit der Aufzeichnung prüfen. Schnittstellenzustände sichern. Bei unsynchronisierten Uhren zuerst die Sequenznummern vergleichen.

Auf der Gegenstelle candump und Anwendungsprotokoll getrennt sichern. Sieht candump die 42, die Anwendung aber nicht, zuerst deren Socketfilter und Lesetakt prüfen. Die Lücke ist auf den Empfangshost eingegrenzt.

**Der Empfänger meldet eine fehlende Nummer 42. Welche Logs zuerst prüfen?**

Den candump-Mitschnitt auf dem Empfangsboard anhand der Sequenznummern desselben Laufs mit dem Anwendungslog abgleichen. Fehlt 42 in beiden, den fehlenden Empfangsnachweis festhalten und Filter sowie Zeitfenster prüfen. Fehlt sie nur in der Anwendung, bei Empfangswarteschlange und Leseschleife beginnen.

## Quellen und weiterführende Lektüre

- [Linux · SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can · can-utils](https://github.com/linux-can/can-utils)
- [CSS Electronics · CAN frame and ACK](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)
- [Rockchip CAN FD: DTS, SocketCAN, BRS und TDC](/de/articles/032-rockchip-can-fd/)
