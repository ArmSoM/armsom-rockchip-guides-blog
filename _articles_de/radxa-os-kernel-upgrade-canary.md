---
title: Kameraunterstützung vor dem Kernel-Update auf Radxa OS oder ArmSoM testen
description: Die Möglichkeit, sich nach dem Upgrade bei SSH anmelden zu können, bedeutet nicht unbedingt, dass die dedizierten Peripheriegeräte weiterhin funktionieren können.
excerpt: Die Möglichkeit, sich nach dem Upgrade bei SSH anmelden zu können, bedeutet nicht unbedingt, dass die dedizierten Peripheriegeräte weiterhin funktionieren können. Terminals mit Kameras sind auf Kernel-Treiber, Gerätebäume, Firmware und User-Space-Tools angewiesen. Führen Sie beim Upgrade von ROCK 5B- oder ArmSoM-Geräten zunächst eine vollständige Geschäftsregression auf einem Prototyp derselben Hardware durch.
translation_key: radxa-os-kernel-upgrade-canary
slug: radxa-os-kernel-upgrade-canary
lang: de
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Terminals mit Kameras sind auf Kernel-Treiber, Gerätebäume, Firmware und User-Space-Tools angewiesen. Führen Sie beim Upgrade von ROCK 5B- oder ArmSoM-Geräten zunächst eine vollständige Geschäftsregression auf einem Prototyp derselben Hardware durch.

## Lassen Sie vor dem Upgrade eine Baseline

Notieren Sie die Kernel-Version, die Startkonfiguration, die Medientopologie, den tatsächlichen Kameramodus und ein Originalbild. Bewahren Sie Medien oder Bilder auf, deren Originalkonfiguration wiederhergestellt werden kann, und überprüfen Sie deren Lesbarkeit. Die Nummern von Geräteknoten mit demselben Namen können nach dem Upgrade geändert werden, und das Regressionsskript sollte sie anhand der Geräteidentität suchen.

## Änderungen in der Reihenfolge überprüfen

Überprüfen Sie die Sensoridentifikation, die Medienverbindung, die Einzelbilderfassung, die kontinuierliche Erfassung und die Wiederherstellung nach dem Neustart der Anwendung nacheinander. Wenn die ersten beiden Schritte erfolgreich sind, der einzelne Frame jedoch fehlschlägt, wird das Aushandlungsformat gespeichert. Wenn der Screenshot erfolgreich ist, die Anwendung aber leer ist, prüfen Sie, ob die Anwendung noch die alte Knotennummer verwendet.

## Entscheiden Sie, ob die Bereitstellung erweitert werden soll

Lassen Sie die Pilotausrüstung einen Ausschaltvorgang, eine Langzeitaufnahme und eine erneute Verbindung mit der Kamera erleben und erweitern Sie sie dann basierend auf den Aufzeichnungen auf die nächste Charge. Die Upgrade-Liste zeigt auch die wiederherstellbare Version und Business-Acceptance-Muster an, um die wiederholte Ausführung auf Boards verschiedener Hersteller zu erleichtern.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [rsetup Handbuch für Radxa OS](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)

## Verwandte Fragen

- [Eine Raspberry-Pi-Kamera entlang der Sige7-Medienpipeline prüfen](/de/articles/pi-camera-to-rk-media-graph/)
- [Ein FriendlyWrt-Gateway auf Ersatzhardware wiederherstellen: Was ins Backup gehört](/de/articles/nanopi-friendlywrt-restore-cold-spare/)
