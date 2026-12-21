---
title: "Mikrofonarray am ArmSoM P2 Pro: Welcher ALSA-Kanal gehört zu welchem Mikrofon?"
description: "Das Hardwareformat der Aufnahme ermitteln und jedes Mikrofon durch ein einzelnes Testsignal seinem Kanal in der WAV-Datei zuordnen."
excerpt: "Das Hardwareformat der Aufnahme ermitteln und jedes Mikrofon durch ein einzelnes Testsignal seinem Kanal in der WAV-Datei zuordnen."
translation_key: "p2pro-alsa-input-channel-map"
slug: "p2pro-alsa-input-channel-map"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["P2pro"]
tags: ["P2 Pro", "RK3308B-S", "ALSA", "Audio"]
image: "/assets/rk3308bs/p2pro-layout.webp"
social_image: "/assets/rk3308bs/p2pro-layout.webp"
social_image_alt: "Platinenlayout und Anschlüsse des ArmSoM P2 Pro"
---

Vor Beamforming oder Richtungsschätzung sollten Sie wissen, welches Mikrofon jeden Kanal der WAV-Datei speist. Alle Pegelanzeigen können ausschlagen, obwohl die Reihenfolge falsch ist. Erfassen Sie beim P2 Pro die Boardrevision, Steckerbelegung und den Kabelbaum. Die Audio-Stiftleiste führt Mikrofoneingänge heraus; das tatsächliche Array hängt von der Beschaltung ab. [Audioanschlüsse des P2 Pro](https://docs.armsom.org/armsom-p2pro)


![Platinenlayout und Anschlüsse des ArmSoM P2 Pro](/assets/rk3308bs/p2pro-layout.webp)

## Unterstützte Aufnahmeparameter ermitteln

Führen Sie `arecord -l` aus und unterscheiden Sie das Aufnahmegerät auf dem Board von angeschlossenen USB-Geräten. Ersetzen Sie das Beispiel `hw:0,0` durch Ihre Karten- und Gerätenummer. Der zweite Befehl zeigt die Hardwareparameter an. Das anschließend angeforderte Standardformat kann dabei abgelehnt werden.

```bash
arecord -l
arecord -D hw:0,0 --dump-hw-params -d 1 -t raw /dev/null
```

Notieren Sie Kanalzahl, Abtastrate und Format. Unterstützt das Gerät vier Kanäle mit 48 kHz und vorzeichenbehafteten 16-Bit-Abtastwerten, testen Sie `arecord -D hw:0,0 -c 4 -r 48000 -f S16_LE -d 10 take.wav`. Lässt es sich nur mit höherer Kanalzahl öffnen, nehmen Sie in diesem Modus auf. Wählen Sie die beschalteten Kanäle bei der Auswertung und bewahren Sie die Rohaufnahme auf. [ALSA arecord – Quellcode und Handbuch](https://github.com/alsa-project/alsa-utils/tree/master/aplay)

## Jedes Mikrofon einzeln anregen

Kennzeichnen Sie die Positionen A bis D. Halten Sie Verstärkung und Schallpegel konstant. Nehmen Sie zuerst eine ruhige Passage auf, führen Sie dann dieselbe Schallquelle nacheinander dicht an A bis D und notieren Sie die Zeitabschnitte. Trennen Sie die Kanäle im Mehrspureditor und vergleichen Sie den Anstieg gegenüber dem jeweiligen Grundrauschen. Übersprechen im Raum ist zu erwarten.

| Beobachtung | Auswertung oder nächste Prüfung |
| --- | --- |
| Im Abschnitt A ist WAV-Kanal 3 wiederholt am stärksten | A → 3 eintragen und mit vertauschter Anregungsreihenfolge A/B wiederholen. |
| Während des gesamten Versuchs ändert sich nur ein Kanal | Aufnahmegerät, Mixer-Routing und Verdrahtung prüfen. |
| Zwei Wellenformen sind fast Sample für Sample gleich | Mono-Vervielfachung, Kanalumsetzung durch Plugins und Kanalauswahl der Anwendung prüfen. |
| Ein Eingang übersteuert oder bleibt im Grundrauschen | Verstärkung, Mikrofonanschluss und Versorgung dieses Eingangs prüfen. |

Speichern Sie die bestätigte Zuordnung mit der Soundkartenkonfiguration. Für Algorithmen, die auf Phase oder Polarität angewiesen sind, ist eine separate Messung mit gemeinsamer Schallquelle und geeigneter Referenz erforderlich. [Sprachprojekte mit dem P2 Pro](/de/articles/p2pro-voice-audio-applications/)
