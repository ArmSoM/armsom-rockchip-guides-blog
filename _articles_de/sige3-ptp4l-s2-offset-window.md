---
title: Warum kann der Versatz trotz s2 in ptp4l über 6 µs liegen? Ein Prüfablauf für Sige3
description: Zwei Protokolle von RK3568 und PC zeigen, wie Sie auf dem ArmSoM Sige3 Zeitstempel prüfen und anhand von P95, Spitzenwert und Grenzüberschreitungen die Aufnahme freigeben.
excerpt: Zwei Protokolle von RK3568 und PC zeigen, wie Sie auf dem ArmSoM Sige3 Zeitstempel prüfen und anhand von P95, Spitzenwert und Grenzüberschreitungen die Aufnahme freigeben.
translation_key: sige3-ptp4l-s2-offset-window
slug: sige3-ptp4l-s2-offset-window
lang: de
date: '2026-12-27'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- PTP
- linuxptp
- Ethernet
- ptp4l
image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image_alt: Von den ersten 20 Werten überschreiten beim RK3568 sechs und beim PC vier die Grenze von 500 ns. Im jeweils zweiten Fenster bleiben alle darunter.
---

**Geben Sie die Kamera erst nach mehreren Messwerten innerhalb der Toleranz frei.** Im Beispielprotokoll von Rockchip meldet der RK3568 als Client beim ersten `s2` einen Versatz von 350 ns. Beim dritten Wert sind es bereits 6221 ns, also 6,221 µs. Der Regler ist eingerastet, doch der geschätzte Versatz ändert sich noch. Bei einer Grenze von 500 ns käme die Freigabe mit dem ersten `s2` zu früh.

Wir zeigen den Ablauf für den [ArmSoM Sige3](https://www.armsom.org/sige3) mit RK3568B2 und Linux 6.1. Die Zahlen stammen aus einer neuen Auswertung der Referenzprotokolle. Für den Sige3 selbst liegt hier keine Genauigkeitsmessung vor. Die 500 ns dienen als Rechenbeispiel. Leiten Sie den Grenzwert aus der zulässigen Zeitabweichung Ihrer Anwendung ab.

## Welche Uhr liefert den Zeitstempel?

Zwei Stationen sollen die Durchfahrt eines Werkstücks auf einem Förderband erfassen. Bei Hardware-Zeitstempeln regelt `ptp4l` die PTP-Hardwareuhr (PHC) des Client-Ports. Ruft die Anwendung `clock_gettime(CLOCK_REALTIME, ...)` auf, prüfen Sie [Richtung und Zeitskalen von phc2sys](https://www.linuxptp.org/documentation/phc2sys/) und messen Sie den Abstand der Systemuhr zur PHC separat. Bei einer Kamera mit eigener Uhr ist auch die Herkunft der Zeitstempel für Auslösung und Belichtung wichtig.

Ordnen Sie den Anschluss anhand der [Board-Dokumentation](https://docs.armsom.org/armsom-sige3) dem richtigen Interface zu. Ersetzen Sie `eth0` durch dessen Namen und halten Sie die Versionen von Kernel und linuxptp fest.

```bash
uname -r
ptp4l -v
ip -br link
nic=eth0
ethtool -T "$nic"
```

Achten Sie auf Hardware-Zeitstempel beim Senden und Empfangen, Unterstützung für rohe Hardware-Zeitstempel und einen nichtnegativen Index bei `PTP Hardware Clock`. Fehlt eine Voraussetzung, prüfen Sie [Ethernet-Treiber](/de/articles/063-rockchip-linux-gmac/) und [Beschaltung](/de/articles/rk3568-ethernet-rgmii-qsgmii-hardware/). Wiederholen Sie die Prüfung für jeden Port. Werten Sie Software-Zeitstempel getrennt aus.

## Zwei getrennte Läufe auf der Clientseite aufzeichnen

In Lauf A gibt der PC die Zeit vor, der RK3568 folgt. Tauschen Sie für B die Rollen und protokollieren Sie auf dem PC. PTP-Domäne, Transport und Verfahren zur Laufzeitmessung müssen übereinstimmen. Richten Sie mit der [GMAC-PTP-Anleitung](/de/articles/062-rockchip-gmac-ptp1588/) eine stabile Quelle ein. Prüfen Sie, dass nur ein Client läuft und die Kennung des gewählten Masters im Fenster gleich bleibt.

Nutzen Sie nach Möglichkeit die Einzelwerte des laufenden Dienstes. Der folgende Befehl setzt ein isoliertes Testnetz mit UDPv4/E2E und Domäne 0 voraus. Kein anderer Prozess darf dieselbe PHC regeln. Beim Start kann die Uhr springen. Arbeiten Sie in einem neuen Verzeichnis und beenden Sie die Aufzeichnung mit Strg+C, sobald genügend Werte vorliegen. Wählen Sie für B den Port des neuen Clients und ändern Sie den Dateinamen in `client-B.log`.

```bash
sudo ptp4l -i "$nic" -H -s -m -q 2>&1 | tee client-A.log
```

Laut [ptp4l-Handbuch](https://www.linuxptp.org/documentation/ptp4l/) wählt `-H` Hardware-Zeitstempel und `-s` den reinen Clientbetrieb. `-m -q` schreibt auf die Konsole und schaltet Syslog ab. Hinter `master offset` steht der vorzeichenbehaftete Versatz in Nanosekunden. `path delay` schätzt die Laufzeit des Pfads. Die monotonen Zeitangaben in Klammern eignen sich nur für Abstände auf demselben Rechner. Jeder Rechner hat seinen eigenen Zeitursprung.

## Wie ein Mittelwert von 81 ns sechs Überschreitungen verdeckt

Die [Reglerzustände](https://github.com/richardcochran/linuxptp/blob/master/servo.h) und der [Protokollcode](https://github.com/richardcochran/linuxptp/blob/master/clock.c) von linuxptp unterscheiden `s0` ohne Einrastung, `s1` für einen Zeitsprung und `s2` für den eingerasteten Regler. Bei konfigurierter Stabilitätsprüfung kann `s3` folgen. Nehmen Sie ab dem ersten Einrasten 40 aufeinanderfolgende Werte und bilden Sie die Fenster 1–20 und 21–40. Bei 1 Hz liegen zwischen dem ersten und letzten von 20 Werten rund 19 Sekunden.

![Von den ersten 20 Werten überschreiten beim RK3568 sechs und beim PC vier die Grenze von 500 ns. Im jeweils zweiten Fenster bleiben alle darunter.](/assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp)

*Jeder Block steht für den Betrag eines Zeitversatzes. Orange mit weißem Strich markiert eine Überschreitung. Die Spalten zeigen zwei aufeinanderfolgende Fenster pro Lauf.*

Für A1 ergibt sich mit Vorzeichen `1621 / 20 = 81,05 ns`. Positive und negative Werte heben sich teilweise auf. Sortieren Sie deshalb die Beträge jedes Fensters aufsteigend. Für P95 nach der Nearest-Rank-Methode zählt der Wert an Position `ceil(0,95 × 20) = 19`, für das Maximum der an Position 20. Beide Angaben stehen in ns. Die letzte Spalte zählt Werte strikt über 500 ns.

| ID | P95 | Max | >500 |
|---|---:|---:|---:|
| A1 | 1875 | 6221 | 6/20 |
| A2 | 142 | 150 | 0/20 |
| B1 | 1422 | 1832 | 4/20 |
| B2 | 280 | 326 | 0/20 |

Muss jeder Wert die Grenze einhalten, bestehen nur A2 und B2. Der größte Ausschlag bleibt bei P95 außen vor. Diese zwei Fenster rechtfertigen keine pauschale Wartezeit von 20 Sekunden nach dem Start.

## Eigene Fenster mit Python auswerten

Speichern Sie den Code als `windows.py`. Pro Datei werden die Einzelwerte eines Ports aus einem Lauf mit etwa 1 Hz im Format `ptp4l[Sekunden.Bruchteil]: master offset … s2 …` erwartet. Aus `rms`-Zusammenfassungen lässt sich das Perzentil nicht rekonstruieren. Zeichnen Sie gegebenenfalls erneut auf. Das Skript akzeptiert durchgehend `s2` und `s3`, bricht bei verlorenem Gleichlauf oder Abständen außerhalb von 0,5–1,5 Sekunden ab und endet nach 40 Werten. Prüfen Sie Quellenwechsel und Neustarts von Hand.

```python
import re
import sys

row = re.compile(
    r'ptp4l\[(\d+\.\d+)\]:\s+master offset\s+'
    r'([+-]?\d+)\s+s(\d+)\b'
)
values = []
last = None
for line in sys.stdin:
    if 'master offset' not in line:
        continue
    match = row.search(line)
    if not match:
        sys.exit('Unexpected offset format')
    stamp, offset, state = match.groups()
    if state not in ('2', '3'):
        if values:
            sys.exit('Lock lost or unknown state')
        if state in ('0', '1'):
            continue
        sys.exit('Unknown state')
    t = float(stamp)
    if last is not None and not 0.5 <= t - last <= 1.5:
        sys.exit('Check sample interval')
    last = t
    values.append(abs(int(offset)))
    if len(values) == 40:
        break

if len(values) != 40:
    sys.exit('Need 40 locked samples')
print('window p95_ns max_ns over_500')
for i in (0, 20):
    x = sorted(values[i:i + 20])
    print(i // 20 + 1, x[18], x[19], sum(v > 500 for v in x))
```

```bash
python3 windows.py < client-A.log
python3 windows.py < client-B.log
```

Die Spalten zeigen Fensternummer, P95, Maximum und Zahl der Überschreitungen. Prüfen Sie bei anderen Synchronisationsperioden die tatsächliche Ausgaberate, bevor Sie die Intervallprüfung anpassen. Fügen Sie getrennte Läufe nicht zusammen.

## Aufnahme im Betrieb freigeben

Legen Sie Beobachtungsdauer und zulässige Ausnahmen vorab fest. Nach unserer Beispielregel beginnt die Aufnahme nach 20 aufeinanderfolgenden Werten innerhalb der Toleranz. Bei Verlust der Synchronisation, Quellenwechsel, Messlücke oder Überschreitung beginnt die Zählung von vorn. Im Betrieb muss ein gleitendes Fenster laufend geprüft werden. Das Skript wertet einmalig zwei Fenster aus.

Weichen die Ereignisse trotz unauffälliger Protokolle voneinander ab, prüfen Sie die Anwendungsuhr und eine mögliche Asymmetrie der Hin- und Rücklaufzeiten. Legen Sie denselben externen Impuls an geeignete Erfassungseingänge beider Geräte, berücksichtigen Sie die Kabelverzögerung und vergleichen Sie die Zeitstempel unter realer Netzlast. So prüfen Sie auch die Signalerfassung.

Datengrundlage ist Rockchip, *ptp1588测试.pdf*, S. 1–4, Abschnitte 1.1–1.2. Eine Versionsnummer fehlt. Die Clientwerte stammen von den Seiten 2 und 4.
