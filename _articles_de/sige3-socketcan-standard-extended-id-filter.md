---
title: Sige3 und SocketCAN – warum zeigt candump beim Filter 123 auch erweiterte Frames an?
description: Vier klassische CAN-Frames zeigen, wie drei SocketCAN-Masken wirken. Prüfen Sie das Protokoll auf verlorene Formatangaben, bevor Sie den RK3568-Sender untersuchen.
excerpt: Vier klassische CAN-Frames zeigen, wie drei SocketCAN-Masken wirken. Prüfen Sie das Protokoll auf verlorene Formatangaben, bevor Sie den RK3568-Sender untersuchen.
translation_key: sige3-socketcan-standard-extended-id-filter
slug: sige3-socketcan-standard-extended-id-filter
lang: de
date: '2026-12-26'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- SocketCAN
- can-utils
- CAN
image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image_alt: Alle vier Frames stimmen in den unteren 11 Bits überein. Die beiden genauen Filter lassen jeweils nur einen Datenframe durch.
---

`candump can0,123:7FF` zeigt auch `00000923#C3` an, weil `7FF` nur die unteren 11 Bits der ID vergleicht. Für Standard-Datenframes mit der ID `0x123` verwenden Sie `123:C00007FF`. Für erweiterte Datenframes mit demselben Zahlenwert verwenden Sie `00000123:DFFFFFFF`. Zeichnen Sie beide Formate getrennt auf, bevor Sie eine Änderung bei der Übertragung vermuten.

Das Beispiel verwendet das [ArmSoM Sige3](https://www.armsom.org/sige3) (RK3568B2) mit Linux 6.1, SocketCAN, `vcan`, iproute2 und can-utils. Alle vier Frames gehören zu Classical CAN. Der virtuelle Versuch läuft lokal ohne Transceiver oder aktivierten physischen CAN-Anschluss.

## 1. Wie ein Statusbyte in die Temperaturkurve gerät

Ein Gateway ordnet den Standardframe `123#A1` der Temperatur und den erweiterten Frame `00000123#B2` dem Gerätestatus zu. Gruppiert ein CSV-Export nur nach dem dezimalen ID-Wert, landen beide Nachrichten im Kanal 291. Ein Statuswechsel sieht dann wie ein Temperatursprung aus, obwohl die Frames auf dem Bus korrekt waren. Speichern Sie Schnittstelle, numerische ID, Format, RTR-Flag und Nutzdaten getrennt.

Ein positiver SocketCAN-Filter prüft `(received_can_id & mask) == (filter_id & mask)`. Der dritte Frame zeigt einen weiteren Fall. Aus `0x923 = 0x800 + 0x123` folgt `0x923 & 0x7FF = 0x123`. Damit passiert sogar eine andere numerische ID den Filter. Die Auswahl bestimmt, was das Empfangsprogramm erhält. Der Frame selbst bleibt unverändert.

![Alle vier Frames stimmen in den unteren 11 Bits überein. Die beiden genauen Filter lassen jeweils nur einen Datenframe durch.](/assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp)

*Jede Spalte steht für einen Filter. Links steht die Eingabe, unten die Filter-ID. A1 und B2 haben denselben numerischen ID-Wert, aber unterschiedliche Formate.*

## 2. Vier Terminals für den Vergleich

Beginnen Sie in Terminal 4. Der Name `vcan26` muss frei sein. Fahren Sie erst fort, wenn die Erstellung gelungen ist und die Ausgabe den Typ `vcan` und das Flag `UP` zeigt. Ist der Typ unbekannt, prüfen Sie `CONFIG_CAN_VCAN` und `CONFIG_CAN_RAW`. Bei modularer Konfiguration helfen `sudo modprobe vcan` und `sudo modprobe can_raw`. Verwenden Sie für diesen Test keinen Bus einer laufenden Anlage.

```bash
uname -r
sudo ip link add dev vcan26 type vcan &&
  sudo ip link set dev vcan26 up &&
  ip -details link show dev vcan26
```

**Führen Sie in den Terminals 1, 2 und 3 jeweils eine der folgenden Zeilen aus.** Lassen Sie alle drei Mitschnitte laufen. Die Option `-L` gibt das Protokoll mit führenden Nullen im Terminal aus. In einem einzigen Terminal würde der erste Befehl im Vordergrund auf Nachrichten warten und die übrigen Befehle blockieren.

```bash
candump -L vcan26,123:7FF
candump -L vcan26,123:C00007FF
candump -L vcan26,00000123:DFFFFFFF
```

Senden Sie in Terminal 4 einmal die folgende Sequenz. Jeder Datenframe trägt ein eigenes Kennbyte. Der Remote-Frame `R1` fordert ein Byte an und enthält selbst kein Datenbyte.

```bash
cansend vcan26 '123#A1'
cansend vcan26 '00000123#B2'
cansend vcan26 '00000923#C3'
cansend vcan26 '123#R1'
```

## 3. Weshalb die erwarteten Zählerstände 4, 1 und 1 lauten

| Eingabe | Empfangende Terminals |
|---|---|
| `123#A1` | 1, 2 |
| `00000123#B2` | 1, 3 |
| `00000923#C3` | 1 |
| `123#R1` | 1 |

Die Tabelle zeigt berechnete Treffer. `CAN_EFF_FLAG` (`0x80000000`) unterscheidet das erweiterte 29-Bit-Format vom 11-Bit-Standardformat. `CAN_RTR_FLAG` (`0x40000000`) unterscheidet Remote- von Datenframes. Zusammen ergeben beide Bits `0xC0000000`. Verknüpfen Sie diesen Wert bitweise per ODER mit `0x7FF` oder `0x1FFFFFFF`, um die beiden genauen Masken zu erhalten. Die Maske bestimmt die verglichenen Stellen, die Filter-ID die erwarteten Werte. Bei can-utils stehen drei Hexadezimalstellen für das Standardformat und acht für das erweiterte Format. Führende Nullen sind daher relevant.

Lässt der Standard-Datenfilter den Remote-Frame durch, prüfen Sie das RTR-Bit der Maske. Taucht C3 beim erweiterten Filter auf, prüfen Sie, ob alle 29 Bits berücksichtigt werden. Sieht das erste Terminal weniger als vier Frames, starten Sie alle drei Empfänger im selben Netzwerk-Namensraum und senden Sie eine neue Sequenz. Beenden Sie die Mitschnitte mit Strg+C. Löschen Sie mit `sudo ip link del dev vcan26` nur das eigens angelegte Gerät.

## 4. Wann lohnt sich die Prüfung des RK3568-Senders?

Die virtuelle Schnittstelle umgeht den CAN-Controller der Platine. Tritt der Effekt nur am realen Aufbau auf, gleichen Sie Controller, Pinbelegung und Transceiver mit der [Sige3-Dokumentation](https://docs.armsom.org/armsom-sige3) und Ihrem Schaltplan ab. Ein USB-CAN-Adapter besitzt einen eigenen Controller. Der Name des Host-SoC allein sagt nichts über dessen Betroffenheit aus.

Vergleichen Sie an einem isolierten Prüfstand drei Aufzeichnungen derselben Übertragung. Protokollieren Sie vor der Übergabe durch die Sendeanwendung die rohe `can_id` und eine eindeutige Sequenznummer. Erfassen Sie auf einem unabhängigen Empfänger mit `candump -L can0` alle IDs. Suchen Sie die Sequenz anschließend im Anwendungsexport. Ersetzen Sie `can0` auf jedem Rechner durch die geprüfte Schnittstelle. Das lokale Echo des Senders belegt keinen Empfang am anderen Ende.

```bash
ip -details -statistics link show dev can0
ethtool -i can0
ethtool -S can0
```

Vergleichen Sie die Ausgaben am Sender vor und nach dem Versuch. Der Upstream-Treiber `rockchip_canfd` kann den Zähler `tx_extended_as_standard_errors` bereitstellen. Ein Anstieg von 7 auf 9 ohne Rücksetzung bedeutet zwei weitere Erkennungen des Treibers. Wie viele Frames der Anwendung tatsächlich fehlen, bleibt offen. Falls das BSP diesen Wert nicht liefert, vermerken Sie ihn als nicht verfügbar.

Zeigt der Rohmitschnitt am Empfänger das erweiterte Format, der Export aber nur `123`, korrigieren Sie zuerst den Export. Wurde ein erweiterter Frame angefordert und dieselbe Sequenz unabhängig im Standardformat empfangen, prüfen Sie Chiprevision, aktiven Treiber und Gültigkeit von Erratum 6. Bewahren Sie beide Rohmitschnitte auf und prüfen Sie mögliche Formatänderungen durch ein Gateway. Ein weit gefasster Filter allein belegt keinen Hardwarefehler.

## 5. Quellen und weitere Prüfungen

- Rockchip, *RK3568 CAN Errata Notice*, IC-EN-001, V2.0 (2023-08-26), S. 1–2, 4 und 11, Abschnitt 6. Auf dem Deckblatt steht Ver1.0. Version und Datum folgen der Änderungshistorie auf Seite 2. Siehe auch die [öffentliche Linux-Diskussion](https://lists.infradead.org/pipermail/linux-rockchip/2024-September/050807.html) und die [Treiberstatistik](https://github.com/torvalds/linux/blob/master/drivers/net/can/rockchip/rockchip_canfd-ethtool.c).
- [SocketCAN-Filter](https://docs.kernel.org/networking/can.html) und [can-utils](https://github.com/linux-can/can-utils).
- [Rockchip CAN einrichten](/de/articles/031-rockchip-can/) · [Lokales Echo und Gegenstelle](/de/articles/socketcan-local-echo-peer-reception/) · [Steuerschnittstellen des RK3568](/de/articles/rk3568-audio-control-interfaces-hardware/)
