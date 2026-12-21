---
title: Reicht der Speicher des NanoPi R4S für Routing und Monitoring?
description: Das Weiterleiten von Datenpaketen, das Aufzeichnen des Verkehrsverlaufs und das Ausführen von Überwachungswebseiten stellen eine unterschiedliche Belastung für Speicher und Speicher dar.
excerpt: Das Weiterleiten von Datenpaketen, das Aufzeichnen des Verkehrsverlaufs und das Ausführen von Überwachungswebseiten stellen eine unterschiedliche Belastung für Speicher und Speicher dar. Beachten Sie bei der Bewertung von Hybriddiensten auf NanoPi R4S oder ArmSoM zunächst die spezifische Speicherkonfiguration, die Protokollaufbewahrungsdauer und die Verbindungsgröße des Geräts und besprechen Sie dann, „wie viele Plug-Ins installiert werden können“.
translation_key: friendlyelec-r4s-service-memory-sizing
slug: friendlyelec-r4s-service-memory-sizing
lang: de
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Beachten Sie bei der Bewertung von Hybriddiensten auf NanoPi R4S oder ArmSoM zunächst die spezifische Speicherkonfiguration, die Protokollaufbewahrungsdauer und die Verbindungsgröße des Geräts und besprechen Sie dann, „wie viele Plug-Ins installiert werden können“.

## Erfassen Sie den Zustand von drei Momenten

Zeichnen Sie MemAvailable-, Prozessspeicher- und Kernel-Protokolle nach dem Einschalten, der Geschäftsspitze und dem Langzeitbetrieb auf. Linux verwendet freien Speicher zum Caching. Ein bloßer Blick auf den niedrigen kostenlosen Wert kann nicht feststellen, ob dieser nicht ausreicht. Achten Sie darauf, ob der Speicher nach Beendigung der Belastung wiederhergestellt werden kann und ob ein Wiederherstellungsdruck besteht.

## Lassen Sie die Plug-Ins einzeln hinzufügen

Überprüfen Sie zunächst die reine Routing-Basislinie, aktivieren Sie dann die Indikatorsammlung und schließlich historische Abfrage- und Grafikseiten. Verwenden Sie denselben Geschäftsverkehr, um das Laden von Verwaltungsseiten, Weiterleitungsverzögerungen und Speicherspitzen zu vergleichen. Wenn nur Langzeitverlaufsabfragen hängen bleiben, passen Sie zunächst die Sampling- und Aufbewahrungsstrategie an.

## Entscheiden Sie, wann der Dienst eingestellt werden soll

Sobald der Speicher des Gateways knapp wird, wirkt sich dies auf die gesamte Site aus. Wenn die Observability-Lastschwankung viel größer ist als die Weiterleitungslast, kann der Langzeitspeicher auf ein separates Gerät verschoben werden, sodass das Gateway nur die Kurzzeitpufferung beibehält und die beiden Kapazitätsteile beim Kauf separat berechnet werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [FriendlyELEC NanoPi R4S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R4S)
- [Linux-Kernel-Druckanzeige PSI](https://docs.kernel.org/accounting/psi.html)

## Verwandte Fragen

- [Builds auf Rockchip werden langsamer: Temperatur, Speicher oder Datenträger?](/de/articles/rockchip-build-slowdown-thermal-io/)
- [Warum SQM unter FriendlyWrt Gespräche trotz geringerem Spitzendurchsatz stabilisieren kann](/de/articles/friendlywrt-sqm-loaded-latency/)
