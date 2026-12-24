---
title: Reagiert die Sige7-Kamera auf die Belichtung? RAW-Test am RK3588
description: Drei RAW-Aufnahmen über RKCIF auf dem ArmSoM Sige7 zeigen, wie der Sensor auf die Belichtung reagiert. Der Median der Grünwerte hilft bei der Fehlersuche vor dem ISP.
excerpt: Drei RAW-Aufnahmen über RKCIF auf dem ArmSoM Sige7 zeigen, wie der Sensor auf die Belichtung reagiert. Der Median der Grünwerte hilft bei der Fehlersuche vor dem ISP.
translation_key: sige7-rk3588-raw-exposure-test
slug: sige7-rk3588-raw-exposure-test
lang: de
date: '2026-12-24'
author: ArmSoM Editorial
category: camera
products:
- Sige7
tags:
- RK3588
- Linux
- V4L2
- Bayer
- RKCIF
image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image_alt: Bei fester Verstärkung ergeben die Belichtungswerte 100, 200 und 100 im Beispiel die Grünmediane 224, 384 und 226
---

Sie ändern `exposure` von 100 auf 200. Der Treiber meldet 200 zurück, doch die Graukarte in der Vorschau bleibt gleich hell. **Halten Sie die Verstärkung konstant und nehmen Sie über RKCIF drei RAW-Bilder auf. Belichten Sie kurz, lang und wieder kurz.** Wird die zweite Aufnahme heller und liegt die dritte wieder nahe der ersten, reagiert der Sensor. Dann lohnt sich ein Blick auf Belichtungsautomatik und Tonwertkurve der Vorschau.

Als Beispiel dient das [ArmSoM Sige7](https://www.armsom.org/sige7) mit RK3588 und Rockchip-BSP für Linux 5.10. Prüfen Sie Anschluss und Systemabbild in der [Sige7-Dokumentation](https://docs.armsom.org/armsom-sige7). Sie brauchen eine Kamera im linearen Bayer-Modus, manuelle Belichtung und eine separate RAW-Ausgabe über CIF. Die Pixelauswertung gilt weder für USB-Webcams noch für YUV-Module oder HDR mit mehreren Belichtungen.

## Sensor und Aufnahmegerät zuordnen

Listen Sie mit `v4l-utils` alle Mediengeräte auf. Folgen Sie den aktiven Verbindungen vom Sensor über D-PHY und CSI-2 bis zum passenden `stream_cif_mipi_id*`. Die Belichtung stellen Sie am Sensor-Subdevice ein. Die Daten lesen Sie am CIF-Videoknoten aus. NV12 aus `rkisp_mainpath` hat den ISP bereits durchlaufen.

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

Ersetzen Sie die Beispielpfade `S` und `C` und bleiben Sie in derselben Bash-Sitzung. Fehlt der Sensor, [prüfen Sie zuerst den Mediengraphen](/de/articles/pi-camera-to-rk-media-graph/).

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls
v4l2-ctl -d "$C" --list-formats-ext
v4l2-ctl -d "$C" --get-fmt-video
```

Notieren Sie Grenzen und Schrittweite von `exposure`, die Werte für `analogue_gain` und `vertical_blanking` sowie FourCC, Bildgröße und Bytes per Line. Prüfen Sie, ob alle drei Regler vorhanden sind und die Kamera im gewünschten Modus Bilder liefert. Ein Wert von 100 bedeutet je nach Treiber etwas anderes als 100 Mikrosekunden. Prüfen Sie den Bereich nach Änderungen am Modus oder an der Austastlücke erneut.

## Zur ersten Belichtung zurückkehren

Richten Sie die Kamera bei konstantem, flimmerfreiem Licht auf eine feststehende matte Graukarte. Die Bildmitte muss gleichmäßig ausgeleuchtet sein. Pausieren Sie auf dem Prüfstand die Vorschau und alle AIQ- oder Automatikprozesse, die Regler schreiben. Halten Sie Blende, analoge und digitale Verstärkung sowie Bildperiodendauer konstant. Mehrere Aufnahmen mit A zeigen die normale Streuung.

![Bei fester Verstärkung ergeben die Belichtungswerte 100, 200 und 100 im Beispiel die Grünmediane 224, 384 und 226](/assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp)

*Die Rückkehr zum Ausgangswert zeigt, ob die Helligkeit der Einstellung folgt. Die Grafik verwendet Rechenbeispiele.*

Wählen Sie zwei zulässige Werte ohne Sättigung. Das Beispiel setzt voraus, dass 100 und 200 passen. Nach jedem Start überspringt es 8 Bilder. Erhöhen Sie die Zahl bei längerer Verzögerung. Starten Sie in einem neuen beschreibbaren Verzeichnis. Die Subshell legt `raw-aba` an und versucht beim Beenden, die vorherige Belichtung wiederherzustellen.

```bash
(
  set -eu
  A=100
  B=200
  get_exp() {
    v4l2-ctl -d "$S" --get-ctrl=exposure | awk '$1=="exposure:" {print $2}'
  }
  old=$(get_exp)
  case "$old" in ''|*[!0-9]*) exit 1 ;; esac
  mkdir raw-aba
  cd raw-aba
  trap 'v4l2-ctl -d "$S" --set-ctrl="exposure=$old"' EXIT
  shot() {
    v4l2-ctl -d "$S" --set-ctrl="exposure=$2"
    test "$(get_exp)" = "$2"
    v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
      --stream-skip=8 --stream-count=1 --stream-to="$1.raw"
    test -s "$1.raw"
    v4l2-ctl -d "$S" --get-ctrl=exposure,analogue_gain,vertical_blanking
    test "$(get_exp)" = "$2"
  }
  shot A1 "$A"
  shot B "$B"
  shot A2 "$A"
)
```

Vergleichen Sie nach jeder Aufnahme alle drei Werte. Verwerfen Sie die Serie, falls Verstärkung oder Austastlücke schwanken oder der Rücklesewert abweicht. Der Treiber kann einen gespeicherten Wert liefern und beim Start die Register neu laden. Lesen Sie im Zweifel während eines längeren Streams erneut aus und prüfen Sie die Reihenfolge der Registerzugriffe. Kontrollieren Sie vor dem Neustart der Dienste die ursprüngliche Belichtung.

## Grünwerte ohne Füllbytes auswerten

Bei [standardkonformem BG10](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb10.html) enthalten die unteren 10 Bit eines 16-Bit-Worts in Little-Endian-Reihenfolge den Messwert. Gepacktes RAW10, linksbündige Daten, Dateiköpfe und andere Bayer-Muster verlangen eine angepasste Auswertung. Bei 1920 Pixeln Breite enthält jede Zeile 3840 Nutzbytes. Bei einer Schrittweite von 4096 bleiben 256 Füllbytes. Für 1080 Zeilen sind es `4096 × 1080 = 4423680` Byte.

Führen Sie Python 3 im übergeordneten Verzeichnis von `raw-aba` aus. Setzen Sie Breite, Höhe und Zeilenschritt in Byte ein. Der Code erfasst beide Grünpositionen im mittleren Feld von 128 × 128 Pixeln. Er gibt den Bildnamen, den Median der 8192 Grünwerte und die Anzahl der Werte bei 1023 aus. Länge und obere Bits decken nur einen Teil möglicher Formatfehler auf.

```python
from pathlib import Path
from statistics import median
from struct import unpack_from

w, h, stride = 1920, 1080, 4096
if stride < 2*w or min(w, h) < 128 or stride % 2:
    raise ValueError("Check BG10 geometry")
x0, y0 = (w//2 - 64) & ~1, (h//2 - 64) & ~1
for name in ("A1", "B", "A2"):
    data = Path("raw-aba", name + ".raw").read_bytes()
    if len(data) != stride*h:
        raise ValueError("Check frame length and stride")
    green = []
    for dy in range(128):
        row = unpack_from("<128H", data, (y0+dy)*stride + 2*x0)
        if max(row) > 1023:
            raise ValueError("Check packing or bit alignment")
        green.extend(row[1-(dy % 2)::2])
    print(name, median(green), green.count(1023))
```

Bei einem angenommenen Schwarzpegel von 64 werden aus den Medianen 224, 384 und 226 die Werte 160, 320 und 162. Das Verhältnis B zu A1 beträgt 2. A2 liegt um 2 Stufen über A1. Eine Verdopplung ist nur bei bekanntem Schwarzpegel, proportionaler Integrationszeit und linearem Sensorverhalten zu erwarten. Die synthetischen Zahlen dienen zur Rechnung und geben keine Toleranz vor.

## Den nächsten Prüfschritt wählen

| Beobachtung | Nächster Schritt |
| --- | --- |
| B steigt, A2 liegt wieder im Bereich von A | Bleibt NV12 gleich hell, Übernahme durch AIQ und ISP-Tonwertkurve prüfen. |
| RAW ändert sich kaum | Dunkle Schatten, Sättigung und falschen Knoten ausschließen. Einheit und Startregister prüfen. |
| A2 bleibt außerhalb des Bereichs | Flimmern, automatische Verstärkung und Verzögerung prüfen. Mehr Bilder überspringen. |
| Falsche Länge oder Werte über 1023 | Auswertung stoppen. Zeilenschritt, Packung und Bitlage prüfen. |

Wiederholen Sie die Serie. Die Änderung bei B sollte deutlich über der Streuung bei A liegen und A2 wieder in diesen Bereich fallen. Weiterführende Anleitungen behandeln die [Sensorsteuerung im Treiber](/de/articles/182-rockchip-camera-driver/) und die [Belichtungsautomatik des ISP](/de/articles/077-rockchip-isp30-3a/).

## Geltungsbereich und Quellen

Rockchip, *Rockchip Quick Start For Camera*, V1.0.0 (2024-04-07), S. 1, 8–10, 11–12, 14 und 17–19. Der Leitfaden behandelt mehrere Rockchip-Plattformen ab Linux 4.19. Die [Linux-Dokumentation für Kamerasensoren](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html) erklärt den Einfluss der Austastlücke auf die Bildperiode. Der Test prüft die Reaktion des Sensors und ersetzt keine vollständige Kalibrierung.
