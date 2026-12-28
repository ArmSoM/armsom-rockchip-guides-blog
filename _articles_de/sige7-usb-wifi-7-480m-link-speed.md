---
title: Warum zeigt lsusb für einen USB-Adapter mit Wi-Fi 7 am Sige7 nur 480M an?
description: So finden Sie das USB-Gerät zur WLAN-Schnittstelle am ArmSoM Sige7 und vergleichen die ausgehandelte USB-Geschwindigkeit mit Funkrate und TCP-Durchsatz.
excerpt: So finden Sie das USB-Gerät zur WLAN-Schnittstelle am ArmSoM Sige7 und vergleichen die ausgehandelte USB-Geschwindigkeit mit Funkrate und TCP-Durchsatz.
translation_key: sige7-usb-wifi-7-480m-link-speed
slug: sige7-usb-wifi-7-480m-link-speed
lang: de
date: '2026-12-28'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Linux
- Wi-Fi 7
- USB 3.0
- lsusb
- iperf3
image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image_alt: Der Beispielpfad führt von wlan1 über die USB-Schnittstelle 1-2:1.0 zum Gerät 1-2. Dort wird die Geschwindigkeit von 480M oder 5000M ausgelesen.
---

**Prüfen Sie zuerst, zu welcher Zeile `480M` gehört.** Steht der Wert beim externen WLAN-Adapter, läuft die Verbindung mit USB High-Speed und einer Bruttorate von 480 Mbit/s. Selbst bei einer Funkverbindung über Wi-Fi 7 kann ein TCP-Datenstrom in einer Richtung über diesen USB-Abschnitt keine 1 Gbit/s erreichen. Gehört die Zeile zu einem separaten Bluetooth-Gerät, bleibt die Geschwindigkeit des WLAN-Adapters offen.

Als Beispiel dient der [ArmSoM Sige7](https://www.armsom.org/sige7) mit RK3588 und Linux 6.1. Für den Adapter brauchen Sie passende Treiber und Firmware für den eingesetzten Kernel. Die Zahlen stammen aus den Spezifikationen und aus Umrechnungen. Wir haben das Skript mit simulierten Geräteverzeichnissen geprüft. Messwerte der beiden Module am Sige7 liegen uns hier nicht vor.

## Über welchen Bus ist das Modul angebunden?

Die [Dokumentation des Sige7](https://docs.armsom.org/armsom-sige7) nennt das eingebaute AP6275P mit Wi-Fi 6. Nach dem Einstecken eines USB-Adapters können zwei WLAN-Schnittstellen vorhanden sein. Allein an den Namen `wlan0` und `wlan1` erkennen Sie den externen Adapter nicht sicher.

Rockchip führt zwei Wi-Fi-7-Module mit unterschiedlichen Host-Schnittstellen auf. Prüfen Sie den Bus und den Umfang der Unterstützung, bevor Sie die Höchstwerte vergleichen.

| Modul | Bus | Status |
|---|---|---|
| AP6684P | PCIe | SS |
| MWH701S | USB 3.0 | DS |

Auf Seite 1 steht SYN4384 / AP6684P mit bis zu 1200 Mbit/s. SS bezeichnet die Unterstützung im SDK. Auf Seite 2 ist MT7925AUN / MWH701S mit bis zu 1785 Mbit/s aufgeführt. DS bedeutet Unterstützung laut Datenblatt. Beide Werte beziehen sich auf den Funkteil. Aus DS lässt sich kein funktionsfähiger Treiber in einem bestimmten Linux-Image ableiten. Die Einträge geben auch keinen Modultausch am Sige7 frei.

## Von der WLAN-Schnittstelle zum USB-Gerät

Sie benötigen `usbutils`, `iw`, `iproute2`, Python 3 und `iperf3`. Vergleichen Sie die Geräte vor und nach dem Einstecken. Nutzen Sie für eine laufende Fernwartung über WLAN zunächst eine serielle Konsole oder einen getrennten Verwaltungszugang.

```bash
uname -r
iw dev
ip -br link
lsusb
lsusb -t
```

In der [Baumansicht von lsusb](https://man7.org/linux/man-pages/man8/lsusb.8.html) steht `root_hub` für den Root-Hub. Auch wenn dort `5000M` steht, brauchen Sie noch die Zeile des Adapters. Erscheint ein neues USB-Gerät ohne zusätzliche WLAN-Schnittstelle, prüfen Sie Geräte-ID, Treiberbindung und Meldungen zum Laden der Firmware. Dabei hilft der [Linux-Leitfaden für WLAN und Bluetooth](/de/articles/208-rockchip-linux-wifi-bt/). Eine Messung über das eingebaute WLAN würde das falsche Gerät erfassen.

Speichern Sie den Code als `usb_link.py`. Er folgt dem Link `device` der Netzwerkschnittstelle aufwärts und hält am nächstgelegenen USB-Gerät an, bevor er den vorgeschalteten Hub erreicht. Die [USB-sysfs-Dokumentation für Linux 6.1](https://github.com/torvalds/linux/blob/v6.1/Documentation/ABI/stable/sysfs-bus-usb) gibt für `speed` die Einheit Mbit/s an.

```python
import sys
from pathlib import Path

if len(sys.argv) != 2 or "/" in sys.argv[1]:
    sys.exit("Usage: python3 usb_link.py wlan1")
link = Path("/sys/class/net") / sys.argv[1] / "device"
try:
    start = link.resolve(strict=True)
    for node in (start, *start.parents):
        if not (node / "idVendor").is_file():
            continue
        if "DEVTYPE=usb_device" not in (node / "uevent").read_text().splitlines():
            continue
        def get(key):
            return (node / key).read_text().strip()
        print("netdev", sys.argv[1], "path", start)
        print("USB", node.name, "bus", get("busnum"), "dev", get("devnum"))
        print("ID", get("idVendor") + ":" + get("idProduct"))
        print("speed", get("speed"), "Mbit/s")
        break
    else:
        sys.exit("No USB device found in this interface path")
except OSError as exc:
    sys.exit(str(exc))
```

Ersetzen Sie `wlan1` durch den tatsächlichen Namen. Vergleichen Sie Busnummer, Gerätenummer und Hersteller- und Produkt-ID mit `lsusb`. Nach erneutem Einstecken kann sich die Gerätenummer ändern.

```bash
nic=wlan1
python3 usb_link.py "$nic"
iw dev "$nic" link
ip -4 -br addr show dev "$nic"
```

![Der Beispielpfad führt von wlan1 über die USB-Schnittstelle 1-2:1.0 zum Gerät 1-2. Dort wird die Geschwindigkeit von 480M oder 5000M ausgelesen.](/assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp)

*Die Namen sind Beispiele. Lesen Sie den Wert am ersten USB-Gerät oberhalb der Netzwerkschnittstelle ab. Die beiden Raten stehen für mögliche Ergebnisse bei unterschiedlichen Verbindungen.*

Findet das Skript kein USB-Gerät, prüfen Sie, ob Sie die integrierte oder eine virtuelle Schnittstelle gewählt haben. Auch wenn `iw` keine Funkverbindung meldet, lässt sich die USB-Geschwindigkeit ablesen. Verbinden Sie sich vor dem Durchsatztest mit einem Access Point.

## Direktanschluss als Gegenprobe für 480M

Der Sige7 bietet als Host je einen USB-3.0- und USB-2.0-Port. Prüfen Sie die [USB-Anbindung des RK3588](/de/articles/169-rockchip-rk3588-usb/). Verwenden Sie für die ersten beiden Versuche denselben Adapter und identifizieren Sie ihn bei jedem Wechsel erneut.

1. Notieren Sie `speed` und alle Hubs im ursprünglichen Pfad. Bei `480M` ergibt sich vor Abzug des Protokollaufwands eine dezimale Bruttorate von `480 / 8 = 60 MB/s`.
2. Entfernen Sie Dock, Zwischenstecker und Verlängerung. Stecken Sie den Adapter direkt in den USB-3.0-Host-Port. Erscheint `5000M`, entspricht das brutto `625 MB/s`. Fügen Sie die Komponenten einzeln wieder ein, bis die Rate sinkt.
3. Bleibt es direkt bei `480M`, prüfen Sie den Port mit einem bekannten 5-Gbit/s-Gerät und den Adapter an einem anderen Host. Klären Sie, ob im fertigen Adapter die SuperSpeed-Leitungspaare angeschlossen sind und ob Treiber oder Betriebsmodus die Geschwindigkeit begrenzen.

## Welche Schnittstelle transportiert die Testdaten?

Laut [iw-Dokumentation](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html) gibt `tx bitrate` die zuletzt verwendete Funk-Senderate an. Signalstärke, Kanalbreite und Modulation können sie verändern. Starten Sie `iperf3 -s` auf einem per Kabel verbundenen Rechner im lokalen Netz. Ersetzen Sie die erste Beispieladresse durch die IPv4-Adresse des externen Adapters und die zweite durch die des Servers.

```bash
src=192.0.2.20
peer=192.0.2.10
ip -4 route get "$peer" from "$src"
# Check the route and interface before running the next lines.
iperf3 -c "$peer" -B "$src" -t 20
iperf3 -c "$peer" -B "$src" -t 20 -R
```

Führen Sie die Routenabfrage zuerst einzeln aus. Hinter `dev` muss die zuvor ermittelte WLAN-Schnittstelle stehen. Korrigieren Sie einen Weg über Ethernet, internes WLAN oder VPN vor der Messung. Wie in den [Optionen von iperf3](https://software.es.net/iperf/invoking.html) beschrieben, bindet `-B` die lokale Adresse. Standardmäßig sendet der Sige7 zum Server. Mit `-R` kehrt sich die Richtung um. Vergleichen Sie in beiden Läufen die Mittelwerte auf der Empfängerseite.

## Wo geht die Fehlersuche weiter?

**USB erreicht 5000M, aber TCP bleibt langsam.** Behalten Sie Standort und Access Point bei. Prüfen Sie Signal, Funkrate, Kabelverbindung zum Server und CPU-Last. Auch ein Gigabit-Port zwischen Access Point und Server begrenzt einen Test mit einem Ziel über 1 Gbit/s. Weitere Schritte bietet der [Leitfaden zur USB-Leistung](/de/articles/159-rockchip-usb-performance/).

**USB bleibt bei 480M, der Test liefert mehr als 480 Mbit/s.** Prüfen Sie Gerätenummer, Route und Einheiten erneut. Die TCP-Nutzdatenrate in einer Richtung kann die Bruttorate dieser USB-2.0-Verbindung nicht überschreiten.

Halten Sie Schnittstelle, Geräte-ID, USB-Rate, Access Point und beide TCP-Ergebnisse in einer Zeile fest. Nach einem Image-Update oder Hub-Wechsel sehen Sie dann, welcher Wert sich geändert hat.

Die Moduldaten stammen aus *Rockchip Wi-Fi BT Situation*, Ver2.2 (2026-07-09), S. 1–2. Auf Seite 1 stehen die Statuskürzel und das AP6684P, auf Seite 2 das MWH701S.
