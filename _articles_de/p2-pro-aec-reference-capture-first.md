---
title: P2 Pro und AEC – warum bleibt das Referenzsignal stumm, wenn die Aufnahme zuerst startet?
description: Mit zwei ALSA-Durchläufen und zwei unterschiedlich langen Prüftönen lassen sich Takt, Wiedergabepegel und Kanalzuordnung vor der AEC-Abstimmung prüfen.
excerpt: Mit zwei ALSA-Durchläufen und zwei unterschiedlich langen Prüftönen lassen sich Takt, Wiedergabepegel und Kanalzuordnung vor der AEC-Abstimmung prüfen.
translation_key: p2-pro-aec-reference-capture-first
slug: p2-pro-aec-reference-capture-first
lang: de
date: '2026-12-23'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308B-S
- Linux
- ALSA
- AEC
- Audio
image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image_alt: Aufnahme und Wiedergabe dauern je acht Sekunden. Die Referenztöne beginnen in A bei etwa 5 und 7 Sekunden, in B bei 1 und 3 Sekunden.
---

Ein Sprachterminal nimmt direkt nach dem Einschalten auf. Einige Sekunden später spielt es eine Ansage ab. Das Mikrofon erfasst die Ansage und die Gegenstelle hört ein Echo. Beginnt die Wiedergabe zuerst, verschwindet das Problem. **Prüfen Sie das Mikrofonsignal und die Wiedergabereferenz getrennt am Eingang der akustischen Echokompensation (AEC).** Fehlt die Referenz nur bei zuerst gestarteter Aufnahme, vergleichen Sie vor der Filterabstimmung die aktiven Abtastraten, Taktquellen und Wiedergabepegel.

Als Beispiel dient der [ArmSoM P2 Pro](https://www.armsom.org/p2pro) mit RK3308B-S. Die [Hardwaredokumentation](https://docs.armsom.org/armsom-p2pro) nennt MIC, PDM/I²S und Line-Ausgänge an der 40-poligen Stiftleiste. Der Test setzt voraus, dass ein analoger Abgriff oder eine digitale Kopie der Wiedergabe auf einem Aufnahmekanal anliegt. Mikrofon und Lautsprecher allein liefern keine separate Referenz. Der Rockchip-Leitfaden behandelt Linux 4.19, 5.10 und 6.1. Benötigt werden ALSA im Vollduplexbetrieb, lesbare PCM-Statusdateien, Bash, alsa-utils, diff und Python 3.

## 1. Den Referenzkanal bestimmen

Verfolgen Sie Mikrofon und Abgriff im Schaltplan und in der Treiberkonfiguration. Wenn die Wiedergabe ruht und Sie ins Mikrofon sprechen, sollte die digitale Referenz stumm bleiben. Während der Wiedergabe gelangen die Prüftöne auch über die Luft zum Mikrofon. Ähnliche Kurven allein reichen zur Zuordnung nicht aus.

```bash
uname -r
cat /proc/asound/cards
arecord -l
aplay -l
```

Das Beispiel nutzt 48 kHz, S16_LE, zwei Wiedergabe- und vier Aufnahmekanäle. Passen Sie die Werte an die Hardware an. Bei mehreren DAIs ergibt `capture,channel-mapping = <2 2>` insgesamt vier Aufnahmekanäle. Welcher davon die Referenz führt, bleibt offen. Prüfen Sie bei `Channels count non available` zunächst die Zuordnung und die Kanalgrenzen des Treibers.

## 2. Die Startreihenfolge mit derselben Datei umkehren

Erzeugen Sie in einem leeren Verzeichnis acht Sekunden Stereo-PCM. Der 1-kHz-Ton beginnt bei 3 s und dauert eine Sekunde. Bei 5 s folgt eine halbe Sekunde Ton. Der Spitzenwert 2048 entspricht etwa −24 dBFS. Prüfen Sie bei geringer Lautstärke, ob die Ausgabe sauber und unverzerrt ist. Lassen Sie Lautstärke und Signalweg dann unverändert.

```bash
python3 - <<'PY'
import math, struct
fs = 48000
with open("probe.raw", "wb") as f:
    for n in range(8 * fs):
        t = n / fs
        on = 3 <= t < 4 or 5 <= t < 5.5
        phi = 2 * math.pi * 1000 * t
        v = round(2048 * math.sin(phi)) if on else 0
        f.write(struct.pack("<hh", v, v))
PY
```

![Aufnahme und Wiedergabe dauern je acht Sekunden. Die Referenztöne beginnen in A bei etwa 5 und 7 Sekunden, in B bei 1 und 3 Sekunden.](/assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp)

*Die obere Achse beginnt mit dem ersten Stream jedes Durchlaufs. Die Zeiten in den grünen Balken zählen ab Aufnahmebeginn. Die hellgrünen Felder zeigen die Sollpositionen ohne Gerätelatenz.*

Speichern Sie den nächsten Block als `ab.sh`. Setzen Sie `C,D` auf Karten- und Gerätenummer der Aufnahme und `P,Q` auf die Werte der Wiedergabe. `N` ist die Zahl der Aufnahmekanäle. Starten Sie `bash ab.sh`. Die Geräte unter `hw:` müssen die Parameter direkt unterstützen und frei sein. Halten Sie vor dem Beenden der betroffenen Anwendung deren aktive Parameter zum Vergleich fest.

```bash
set -eu
C=0 D=0
P=0 Q=0
N=4
record() {
  arecord -D "hw:$C,$D" -t raw -f S16_LE -r 48000 \
    -c "$N" -d 8 "$1.raw"
}
play() {
  aplay -D "hw:$P,$Q" -t raw -f S16_LE -r 48000 \
    -c 2 probe.raw
}
run() {
  if [ "$1" = A ]; then
    record A & a=$!
    sleep 2
    play & b=$!
  else
    play & a=$!
    sleep 2
    record B & b=$!
  fi
  sleep 3.4
  for p in /proc/asound/card"$C"/pcm"$D"c/sub* \
           /proc/asound/card"$P"/pcm"$Q"p/sub*; do
    echo "$p"
    cat "$p/status" "$p/hw_params"
  done > "$1.pcm"
  amixer -c "$P" contents > "$1.mix"
  wait "$a"
  wait "$b"
}
run A
sleep 2
run B
cat A.pcm B.pcm
diff -u A.mix B.mix || test "$?" -eq 1
```

Jeder Durchlauf speichert Rohdaten, PCM-Parameter und den Zustand des Wiedergabemischers. Suchen Sie in `A.pcm` und `B.pcm` die gleichzeitig aktiven Streams für Aufnahme (`c`) und Wiedergabe (`p`) mit Status `RUNNING`. Vergleichen Sie `rate`, `format` und `channels`. Steht dort nur `closed`, tritt ein xrun auf oder scheitert ein Befehl, beheben Sie das Problem und wiederholen Sie den Test.

## 3. Den langen und den kurzen Ton finden

Die Streams überlappen sich etwa sechs Sekunden. Bei A startet die Aufnahme zwei Sekunden früher. Die Töne beginnen in der Datei also ungefähr bei 2 + 3 = 5 s und 7 s. Bei B startet die Wiedergabe zwei Sekunden früher. Hier liegen die Einsätze bei etwa 1 s und 3 s. Start- und Pufferzeiten verschieben diese Werte etwas. Wer beide Dateien nur bei 1 s vergleicht, hält die erwartete Stille in A leicht für einen Fehler.

Das Skript gibt je Kanal alle 0,25 s den größten Absolutwert aus. Ersetzen Sie `4` in der ersten Zeile durch den Wert von `N`. Vier Kanäle ergeben 48 000 × 8 × 4 × 2 = 3 072 000 Byte. Die Länge belegt nur die Datenmenge.

```bash
python3 - 4 <<'PY'
from array import array
from pathlib import Path
import sys
nc, step = int(sys.argv[1]), 12000
for name in ("A.raw", "B.raw"):
    x = array("h")
    x.frombytes(Path(name).read_bytes())
    if sys.byteorder != "little":
        x.byteswap()
    if len(x) != 8 * 48000 * nc:
        raise SystemExit("Check size: " + name)
    for ch in range(nc):
        s = x[ch::nc]
        peaks = []
        for k in range(0, len(s), step):
            chunk = s[k:k+step]
            peaks.append(max(map(abs, chunk)))
        print(name, "ch", ch + 1, *peaks)
PY
```

Nach der Kanalnummer folgen jeweils 32 Werte. Zählt man ab eins, steigen die Werte einer idealen digitalen Referenz in A in den Fenstern 21–24 und 29–30, in B in 5–8 und 13–14. Achten Sie bei analogem Abgriff auf die beiden unterschiedlich langen Abschnitte über dem Rauschen. Ein Wert über null reicht als Nachweis nicht aus.

## 4. Die nächste Messung wählen

| Befund | Prüfung |
|---|---|
| Nur in A fehlt die Referenz, das Mikrofon funktioniert | Bei gemeinsamem I²S-Takt prüfen, ob der zweite Stream die Rate umschaltet. Dieselbe Rate am Gerät verwenden und bei Bedarf vorher umrechnen. Gleiche Zahlen belegen noch keine gemeinsame Taktquelle. |
| Der Pegel wechselt | Schalter und Verstärkung in den beiden `.mix`-Dateien vergleichen. Der analoge Abgriff erhält eventuell zu wenig Pegel. Mit gleicher Verstärkung ohne Clipping wiederholen. |
| In beiden Fällen fehlt die Referenz | Kanalfolge, analogen Abgriff oder Schalter für den digitalen Rückweg prüfen. Erreichen die Töne den gewählten Ausgang? |
| Beide Töne da, Echo bleibt | Direkt am AEC-Eingang der Anwendung erneut aufzeichnen. Mischung, Resampling, Versatz der Referenz und langfristige Drift prüfen. |

**Zur Abnahme des Signalwegs** empfehlen wir drei Durchläufe je Reihenfolge. Beide Töne müssen jedes Mal im Referenzkanal erkennbar sein. Das Mikrofon muss unabhängig funktionieren und es darf keine Pufferüber- oder -unterläufe geben. Prüfen Sie anschließend mit echter Sprache, wie gut die AEC bei einzelnem und gleichzeitigem Sprechen arbeitet.

## 5. Quellen und ergänzende Tests

- Rockchip, *Rockchip\_Developer\_Guide\_AEC\_Audio\_CN*, V1.0.0 (2026-05-06), S. 1, 3–4, 7, 12, 27–28, insbesondere Abschnitte 4.2–4.4.
- [ALSA-Statusdateien unter Linux](https://docs.kernel.org/sound/designs/procfile.html) · [Optionen für arecord und aplay](https://manpages.debian.org/bookworm/alsa-utils/arecord.1.en.html)
- [Mikrofonkanäle am P2 Pro](/de/articles/p2pro-alsa-input-channel-map/) · [Drift mit zwei Markierungen messen](/de/articles/p2-pro-audio-clock-drift-two-markers/) · [Pegelabgleich und VQE](/de/articles/rockchip-audio-algorithm-effect-tuning/)
