---
title: Kopfhörer funktionieren, doch Linux nimmt weiter über das Bordmikrofon auf
description: Wiedergabe und Aufnahme können getrennt umschalten. Prüfen Sie mit einem funktionierenden Headset erst die Buchse, dann die Eingänge und schließlich den Aufnahmestrom.
excerpt: Wiedergabe und Aufnahme können getrennt umschalten. Prüfen Sie mit einem funktionierenden Headset erst die Buchse, dann die Eingänge und schließlich den Aufnahmestrom.
translation_key: pulseaudio-headset-mic-source-routing
slug: pulseaudio-headset-mic-source-routing
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Sige7
tags:
- PulseAudio
- ALSA
- ES8388
image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image_alt: Von der Buchsenerkennung über die Eingangsliste zum Aufnahmestrom der Anwendung.
---

## Vor und nach dem Einstecken vergleichen

Prüfen Sie Mikrofonkontakt und Steckerbelegung. Suchen Sie den analogen Codec in der Kartenliste und ersetzen Sie 0 durch seine Kartennummer. Lesen Sie die Werte zweimal aus. Beim ES8388 heißen die getrennten Meldungen Headphone Jack und Headset Mic Jack. Andere Treiber verwenden andere Namen.

## Laufende Aufnahme finden

Lassen Sie die Aufnahme laufen. Prüfen Sie den Servernamen mit `pactl info`. Ordnen Sie die zweite Spalte der Kurzliste `source-outputs` einer ID aus sources zu. Die Endung `.monitor` deutet auf einen Mitschnitt der Wiedergabe hin.

```bash
cat /proc/asound/cards
amixer -c 0 contents | grep -i -A 3 jack
pactl info
pactl list short sources
pactl list short source-outputs
pactl list sources
```

![Von der Buchsenerkennung über die Eingangsliste zum Aufnahmestrom der Anwendung.](/assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp)

*Von der Buchsenerkennung über die Eingangsliste zum Aufnahmestrom der Anwendung.*

## Die erste fehlende Änderung suchen

Reagiert nur der Kopfhörer, prüfen Sie Kontaktbelegung und Treiber. Ändern sich beide Werte ohne passenden Eingangsport, prüfen Sie Kartenprofil und UCM-Routen. Bei PipeWire zählt auch die Richtlinie des Sitzungsmanagers.

Auf Platinen wie dem Sige7 können Mikrofone derselben Karte eine Quelle teilen. Prüfen Sie auch bei gleicher ID den Eintrag Active Port in pactl list sources.

**Warum hilft der neue Standardeingang nicht?**

Ein offener Stream kann an die alte Quelle gebunden bleiben. Starten Sie die Aufnahme neu, prüfen Sie Quellen-ID und aktiven Port und sprechen Sie nacheinander in beide Mikrofone. Hören Sie die Aufnahme ab.

## Quellen und weiterführende Artikel

- Rockchip · PulseAudio V1.0.0 · RK-KF-YF-930 · S. 3–4, 7, 11–12
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [Rockchip PulseAudio: UCM/UCM2 und JACK-Erkennung](/de/articles/181-rockchip-pulseaudio/)
- [PulseAudio · pactl](https://manpages.debian.org/trixie/pulseaudio-utils/pactl.1.en.html)
