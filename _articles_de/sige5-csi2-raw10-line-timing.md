---
title: 'CSI-2 am Sige5: Warum dauern die Zeilendaten 12 µs und ein Bild 33 ms?'
description: Am ArmSoM Sige5 mit RK3576 die Übertragungszeit von RAW10 berechnen und mit V4L2 und Oszilloskop zwischen Nutzdatenzeit, Zeilenperiode und Bildrate unterscheiden.
excerpt: Am ArmSoM Sige5 mit RK3576 die Übertragungszeit von RAW10 berechnen und mit V4L2 und Oszilloskop zwischen Nutzdatenzeit, Zeilenperiode und Bildrate unterscheiden.
translation_key: sige5-csi2-raw10-line-timing
slug: sige5-csi2-raw10-line-timing
lang: de
date: '2026-12-25'
author: ArmSoM Editorial
category: camera
products:
- Sige5
tags:
- RK3576
- Linux
- V4L2
- CSI-2
- D-PHY
- RAW10
image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image_alt: Zwei D-PHY-Datenleitungen übertragen die RAW10-Nutzdaten einer Zeile in 12 oder 30 Mikrosekunden. Die nächste Zeile beginnt nach 29,63 Mikrosekunden.
---

**Die 12 µs gelten für die aktiven Pixel einer Zeile. Die 33,33 ms liegen zwischen zwei Bildanfängen.** Wer die kurze Aktivität auf dem Oszilloskop mit 1080 multipliziert, lässt die Pausen zwischen den Übertragungen aus. Setzen Sie die Cursor zuerst auf entsprechende Punkte benachbarter Zeilen. Vergrößern Sie anschließend das Zeitfenster, um zwei aufeinanderfolgende Bildanfänge zu sehen.

Als Beispiel dient ein [ArmSoM Sige5](https://www.armsom.org/sige5) mit RK3576 und Linux-6.1-BSP. Die [Dokumentation des Boards](https://docs.armsom.org/armsom-sige5) nennt zwei MIPI-CSI-Eingänge mit je vier Datenleitungen. Hier nutzt die Kamera an einem Eingang zwei Leitungen. Wir rechnen mit linearem RAW10, einem virtuellen Kanal und einem langen Paket pro aktiver Zeile bei festem Zeilentakt. Prüfen Sie die tatsächlich verfügbaren Modi im Datenblatt des Moduls.

## Den Modus auf der Leitung bestimmen

Mit `v4l-utils` verfolgen Sie die aktiven Verbindungen vom Sensor über D-PHY und den CSI-2-Empfänger bis zum CIF-Aufnahmeknoten. Bei mehreren Kameras zuerst [VICAP-Kanäle und Buchsen zuordnen](/de/articles/rockchip-vicap-camera-channel-mapping/).

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

Ersetzen Sie die Beispielpfade durch das Sensor-Subdevice und den zugehörigen Videoknoten. Bleiben Sie für die spätere Aufnahme in derselben Shell.

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls-menus
v4l2-ctl -d "$C" --get-fmt-video
```

Lesen Sie die Bittiefe aus dem Busformat am Sensorausgang ab. Ein Puffer kann jeden Pixel in einem 16-Bit-Wort speichern oder bereits NV12 enthalten. Aus seinem Zeilenabstand lässt sich die Datenmenge auf der Leitung dann nicht ableiten. Gleichen Sie die aktiven Leitungen mit der [Verdrahtung](/de/articles/rk3576-camera-hardware-design/), den Endpunkten im Gerätebaum und dem Sensormodus ab.

Wenn V4L2 `link_frequency` als Ganzzahlmenü ausgibt, lesen Sie zum aktuellen Index den Menüwert in Hz ab. Fehlt das Feld, hilft die Modustabelle des Sensors. Nach der [D-PHY-Formel](https://docs.kernel.org/driver-api/media/tx-rx.html) ergeben 400 MHz pro Datenleitung 800 Mbit/s. Unterscheiden Sie dabei Referenztakt, Ausleserate des Sensors und Linkfrequenz.

## Passt die Übertragung in eine Zeile?

Für 1920 × 1080 bei 30 Bildern pro Sekunde nehmen wir einschließlich vertikaler Austastung 1125 Zeilen an. RAW10 fasst vier Pixel in fünf Byte zusammen. Eine Zeile enthält `1920 ÷ 4 × 5 = 2400` Byte. Bei insgesamt 1600 Mbit/s auf zwei Leitungen benötigen diese 19200 Bit genau 12 µs.

Die Bildperiode beträgt `1 ÷ 30` Sekunden. Teilt man sie durch 1125, erhält man rund 29,63 µs pro Zeile. Die Gesamtzeilenzahl stammt aus dem Sensormodus. Die Ausgabehöhe allein lässt Austastzeiten aus. Bei Bildausschnitten oder Pixel-Binning prüfen Sie Zeilenlänge, Austastung und Pixelrate anhand des [Zeitmodells für Kamerasensoren](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html).

![Zwei D-PHY-Datenleitungen übertragen die RAW10-Nutzdaten einer Zeile in 12 oder 30 Mikrosekunden. Die nächste Zeile beginnt nach 29,63 Mikrosekunden.](/assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp)

*Beide Beispiele haben dieselbe Zeilenperiode. Oben bleiben 17,63 µs übrig. Unten fehlen schon für die Nutzdaten 0,37 µs.*

Bei angenommenen 160 MHz liefert der Link insgesamt 640 Mbit/s. Das übersteigt den Mittelwert der aktiven Bilddaten von 622,08 Mbit/s. Trotzdem dauert die Übertragung 30 µs pro Zeile. Die nächste Zeile ist dann schon fällig. Der feste Takt erfordert allein für die Pixel `19200 × 1125 × 30 = 648` Mbit/s. Paketköpfe, Prüfsummen und Wechsel in den Hochgeschwindigkeitsmodus kosten weitere Zeit.

Führen Sie die Rechnung mit Python 3 aus. Ein negativer Wert für `margin` schließt die Kombination aus. Ein positiver Wert zeigt die verbleibende Zeit für Protokolldaten und Pausen.

```python
w, h, fps, vtotal = 1920, 1080, 30, 1125
lanes, bpp = 2, 10
assert w % 4 == 0 and vtotal >= h
line_bits = w * bpp
line_us = 1e6 / (fps * vtotal)
print("bytes/line", line_bits // 8)
print("payload Mb/s", line_bits * h * fps / 1e6)
print("line us", round(line_us, 3))
print("frame ms", round(1000 / fps, 3))

for link_mhz in (400, 160):
    total_mbps = 2 * link_mhz * lanes
    payload_us = line_bits / total_mbps
    print(f"{total_mbps} Mb/s  {payload_us:.2f} us  "
          f"margin {line_us - payload_us:+.3f} us")
```

## Drei Messungen am Oszilloskop

1. Beginnen Sie auf einer Datenleitung mit 5 µs pro Teilstrich. Suchen Sie einen einzelnen Hochgeschwindigkeitsabschnitt. Seine Hüllkurve umfasst meist auch den Protokollaufwand. Ein durchlaufender Takt allein zeigt keine Zeilengrenzen.
2. Messen Sie im aktiven Bildbereich vom Beginn des ersten bis zum Beginn des elften vergleichbaren Pakets. Dividieren Sie durch 10, um zehn Zeilenintervalle zu mitteln. Lassen Sie die vertikale Austastung aus.
3. Wechseln Sie auf 10 ms pro Teilstrich. Messen Sie den Abstand zweier Bildanfänge auf demselben virtuellen Kanal. Bei unklaren Grenzen hilft ein Protokolldecoder, die Bildstartpakete zu finden. Die Impulsbreite allein verrät den Datentyp nicht.

Sichern Sie bei eingerichteter Pipeline und freiem Videoknoten zuerst das bisherige Kernelprotokoll. Nehmen Sie dann 300 Bilder auf und vergleichen Sie die neuen Meldungen. Bei 30 Bildern pro Sekunde dauert das ungefähr 10 Sekunden zuzüglich Start- und Systemverzögerungen.

```bash
v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
  --stream-count=300 --stream-to=/dev/null
dmesg | grep -Ei 'rkcif|csi.?2|dphy|sot|ecc|crc' | tail -n 40
```

## Die nächste Prüfung auswählen

| Beobachtung | Zuerst prüfen |
| --- | --- |
| Langer Datenimpuls | Bittiefe und Leitungszahl |
| Längere Zeilenperiode | Zeilenlänge und Pixelrate |
| Zeilen stabil, Bildrate sinkt | Austastung und Belichtungsautomatik |
| Timing plausibel, Bildfehler | Empfänger und Signalqualität |

Bei neuen SoT-, ECC- oder CRC-Fehlern die tatsächliche Senderate mit der Empfangskonfiguration vergleichen und den Sitz des Flachbandkabels prüfen. Wählen Sie für einen langsameren Versuch einen vollständigen Sensormodus und stimmen Sie beide Seiten ab. Eine Änderung nur am Empfänger lässt die Senderate unverändert.

Halten Sie Modus, Leitungszahl, beide Perioden, Bildzahl und neue Fehler fest. Wiederholen Sie die Aufnahme. Die Intervalle sollen innerhalb der Modultoleranzen liegen und jeder Durchgang soll 300 Bilder ohne neue Linkfehler liefern. Verliert nur die Anwendung Bilder, prüfen Sie [Puffer und Speicherbedarf](/de/articles/rk3576-camera-memory-budget/).

## Geltungsbereich und Quellen

Rockchip, *MIPI CSI2 Waveform Analysis (FAE)*, v1.0 (2022-09-04), Entwurf, S. 1, 4–9 und 11–14. Die Zahlen sind Rechenbeispiele. Messungen am Board wurden nicht durchgeführt. Bei C-PHY, HDR mit mehreren Belichtungen, verschachtelten virtuellen Kanälen oder gepufferten Brücken muss das Modell der tatsächlichen Paketfolge folgen.
