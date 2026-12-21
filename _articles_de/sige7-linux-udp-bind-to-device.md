---
title: Wie sendet der Sige7 UDP nur über einen bestimmten Ethernet-Port?
description: SSH bleibt im Verwaltungsnetz. Mit SO_BINDTODEVICE legen Sie den Ausgang für einen UDP-Socket unter Linux fest und prüfen beide Ports sowie den Empfang am Ziel.
excerpt: SSH bleibt im Verwaltungsnetz. Mit SO_BINDTODEVICE legen Sie den Ausgang für einen UDP-Socket unter Linux fest und prüfen beide Ports sowie den Empfang am Ziel.
translation_key: sige7-linux-udp-bind-to-device
slug: sige7-linux-udp-bind-to-device
lang: de
date: '2026-12-21'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Ethernet
- Linux
- UDP
- SO_BINDTODEVICE
image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image_alt: SSH läuft auf dem Sige7 über eth0. Der an eth1 gebundene UDP-Socket sendet von 192.0.2.10 an Port 5005 auf 192.0.2.20.
---

Setzen Sie am UDP-Socket unter Linux **`SO_BINDTODEVICE`** und binden Sie den Socket anschließend an die lokale IPv4-Adresse der Datenschnittstelle. Schlägt einer der Schritte fehl, brechen Sie den Versand ab. So bleibt der Sender auf den gewünschten Port beschränkt. Die Standardroute im Verwaltungsnetz und die SSH-Verbindung bleiben erhalten.

## Schnittstellen den Buchsen zuordnen

Der [ArmSoM Sige7](https://www.armsom.org/sige7) mit RK3588 hat zwei 2,5-GbE-Ports. Ein Kabel führt ins Verwaltungsnetz, das andere direkt zum Messrechner. Angenommen, SSH funktioniert und der Sender gibt eine Bytezahl aus, doch am Rechner kommt nichts an. Prüfen Sie getrennt, welche Route Linux wählt, an welchem Port das Paket sichtbar ist und was der empfangende Prozess liest.

![SSH läuft auf dem Sige7 über eth0. Der an eth1 gebundene UDP-Socket sendet von 192.0.2.10 an Port 5005 auf 192.0.2.20.](/assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp)

*Beispiel für ein getrenntes Testnetz. Prüfen Sie die Zuordnung auf Ihrer Platine. Die Position der Buchse allein verrät den Schnittstellennamen nicht.*

Sie benötigen Linux, iproute2, tcpdump und Python ab 3.8 mit Unterstützung für die Socket-Option. Im Beispiel läuft die Verwaltung über `eth0`. Auf `eth1` ist bereits `192.0.2.10/24` eingerichtet, auf dem Rechner `192.0.2.20/24`. Passen Sie Namen und Adressen an Ihren Aufbau an. Prüfen Sie zunächst Linkstatus und Adressen auf dem Board. Lassen Sie bei Fernzugriff das Verwaltungskabel gesteckt.

```bash
ip -br link
ip -br -4 addr
ip route get 192.0.2.20
ip route get 192.0.2.20 from 192.0.2.10 oif eth1
```

Die erste Abfrage zeigt die übliche Route zum Ziel. Die zweite prüft, ob mit vorgegebener Quelladresse und Ausgabeschnittstelle eine Route existiert. Erwarten Sie `dev eth1`. Scheitert die Suche, prüfen Sie Adresse, Präfixlänge und Routingregeln. Die Bindung legt keine Route an. Auch wenn beide Abfragen heute dasselbe Ergebnis liefern, verhindert die Bindung, dass eine spätere Routenänderung die Pakete unbemerkt ins Verwaltungsnetz lenkt.

## Empfänger starten und beide Ports beobachten

Führen Sie diesen Code auf dem Messrechner aus. Er wartet bis zu 30 Sekunden auf ein einzelnes Datagramm. Öffnen Sie vorher die Terminals auf dem Board und starten Sie den Empfänger nach einer Zeitüberschreitung erneut.

```bash
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as rx:
    rx.bind(("192.0.2.20", 5005))
    rx.settimeout(30)
    data, peer = rx.recvfrom(2048)
    print(peer, data)
PY
```

Starten Sie auf dem Sige7 je einen Befehl pro Terminal. Die Filter beschränken den Mitschnitt auf UDP-Pakete für die angegebene Zieladresse und den Zielport. Beenden Sie beide Mitschnitte nach dem Test mit `Ctrl+C`.

```bash
sudo tcpdump -nni eth0 'udp and dst host 192.0.2.20 and dst port 5005'
sudo tcpdump -nni eth1 'udp and dst host 192.0.2.20 and dst port 5005'
```

## Bei einem Bindungsfehler abbrechen

Speichern Sie das Skript auf dem Board als `send.py`. Die Geräteoption erwartet den Schnittstellennamen mit abschließendem Nullbyte. Der separate Aufruf von `bind()` wählt die lokale Adresse. Port 0 überlässt dem Kernel die Wahl eines temporären Quellports. Die Quelladresse allein legt den Ausgang nicht fest.

```python
import socket
import sys

if len(sys.argv) != 2:
    sys.exit("Usage: python3 send.py INTERFACE")

iface = sys.argv[1]
if not (1 <= len(iface) <= 15) or "\0" in iface:
    sys.exit("Invalid interface name")
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as tx:
    tx.setsockopt(socket.SOL_SOCKET, socket.SO_BINDTODEVICE,
                  iface.encode("ascii") + b"\0")
    tx.bind(("192.0.2.10", 0))
    sent = tx.sendto(b"sige7:001", ("192.0.2.20", 5005))
    print(iface, tx.getsockname(), sent)
```

Starten Sie `python3 send.py eth1`. Vergleichen Sie den lokalen Port des Senders mit dem Quellport, den der Empfänger meldet. Die Nutzdaten `sige7:001` sind neun Byte lang. Der Rückgabewert 9 bestätigt die Annahme durch den lokalen Netzwerkstack. Prüfen Sie am Ziel, ob dieselben Daten von `192.0.2.10` eingetroffen sind.

## Ergebnisse auswerten

| Beobachtung | Nächster Schritt |
| --- | --- |
| Paket nur am Datenport, Nutzdaten und Quellport stimmen beim Empfänger überein | Die Übertragung in dieser Richtung funktioniert. Prüfen Sie bei Bedarf den Rückweg separat. |
| `ENODEV` oder `EADDRNOTAVAIL` | Sind Schnittstelle und lokale Adresse im Netzwerk-Namensraum der Anwendung vorhanden? |
| `EPERM` oder `EACCES` | Prüfen Sie den fehlgeschlagenen Aufruf und die Rechte des Dienstes. Senden Sie nach dem Fehler nicht über die Standardroute weiter. |
| Paket am Datenport sichtbar, Zeitüberschreitung am Ziel | Schneiden Sie auch am Messrechner mit. Prüfen Sie Kabel, VLAN, Firewall und die lokale Adresse des Empfängers. |

Prüfen Sie zum Schluss den Fehlerfall. Stellen Sie sicher, dass keine Schnittstelle namens `noif999` existiert. Lassen Sie beide Mitschnitte laufen und starten Sie `python3 send.py noif999`. Das Skript muss vor dem Versand abbrechen. Auf keinem Port darf das Testpaket erscheinen. So erkennen Sie Programme, die einen Bindungsfehler lediglich protokollieren und trotzdem senden.

Bei einer Anwendung im Container gehören Routenabfrage und Sender in denselben Netzwerk-Namensraum. Ein dortiges `eth1` kann eine virtuelle Schnittstelle sein. Prüfen Sie daher zusätzlich den physischen Port auf dem Host.

## Quellen und weiterführende Hinweise

- Rockchip Ethernet FAQ · 20240108 · S. 2, Abschnitt 1 · SO_BINDTODEVICE
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Hardwaredokumentation zum Sige7](https://docs.armsom.org/armsom-sige7)
- [Mit iperf3 beide Übertragungsrichtungen prüfen](/de/articles/rockchip-gmac-iperf3-tx-rx-signal-quality/)
- Linux · [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) · [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) · [send(2)](https://man7.org/linux/man-pages/man2/send.2.html)
- [Python 3 · socket](https://docs.python.org/3/library/socket.html)
