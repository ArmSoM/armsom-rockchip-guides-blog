---
title: 'Radxa ROCK 5B startet nicht von SD: Maskrom und Loader unterscheiden'
description: Der Wiederherstellungsmodus wird für die Host- und Boot-Chain-Kommunikation verwendet.
excerpt: Der Wiederherstellungsmodus wird für die Host- und Boot-Chain-Kommunikation verwendet. Maskrom und Loader befinden sich in unterschiedlichen Stadien und der Status im Host-Tool ist eher wertend als „Die Platinenleuchte leuchtet“. Notieren Sie beim Umgang mit Ihrem eigenen ROCK 5B die aktuelle Situation und die Daten, die Sie behalten möchten, bevor Sie sich für den offiziellen Wiederherstellungsprozess entscheiden.
translation_key: radxa-maskrom-loader-enumeration
slug: radxa-maskrom-loader-enumeration
lang: de
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Maskrom und Loader befinden sich in unterschiedlichen Stadien und der Status im Host-Tool ist eher wertend als „Die Platinenleuchte leuchtet“. Notieren Sie beim Umgang mit Ihrem eigenen ROCK 5B die aktuelle Situation und die Daten, die Sie behalten möchten, bevor Sie sich für den offiziellen Wiederherstellungsprozess entscheiden.

## Führen Sie zunächst eine schreibgeschützte Erkennung durch

Bestätigen Sie gemäß dem Platinenhandbuch den Datenanschluss, die Leitungen, die Daten übertragen können, die Reihenfolge der Stromversorgung und die entsprechenden Tasten. Beobachten Sie die Host-Geräteliste und den von offiziellen Tools gemeldeten Status und beeilen Sie sich nicht, Speicher zu schreiben. Wenn der Host das Gerät überhaupt nicht erkennt, überprüfen Sie zunächst Port, Kabel, Verbindungsreihenfolge und Host-Treiber.

## Verwenden Sie die Beobachtung, um den nächsten Schritt zu unterscheiden

Der Host hat den Loader erkannt, was im Allgemeinen bedeutet, dass ein kommunizierbarer Loader vorhanden ist. Wenn Sie Maskrom betreten, befinden Sie sich in einem früheren Stadium und Sie müssen Ladekomponenten verwenden, die zum Zielchip und zur Zielplatine passen. Wiederherstellungsmedien und aufzubewahrende Geschäftsmedien sollten vor dem Betrieb klar unterschieden werden.

## Lassen Sie eine Beurteilungsgrundlage am Arbeitsplatz

Notieren Sie den Siebdruck auf der Platine, Fotos des verwendeten Datenanschlusses, die Host-Tool-Version und den Identifikationsstatus. Führen Sie das gleiche Protokollblatt für andere Rockchip-Geräte und verwenden Sie die offiziellen Anweisungen jedes Boards für Eingabemethoden und Dateien, um zu vermeiden, dass Debugging-Vorgänge in einer universellen Tastenfolge verfestigt werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Radxa ROCK 5B Offizielle Maskrom-Wiederherstellungsanweisungen](https://docs.radxa.com/en/rock5/rock5b/low-level-dev/install-os/rkdevtool_maskrom)
- [Rockchip-Boot-Firmware und -Tools](https://github.com/rockchip-linux/rkbin)

## Verwandte Fragen

- [Rockchip bleibt beim Bootlogo stehen: die betroffene Startphase im seriellen Log finden](/de/articles/rockchip-bootchain-stage-evidence/)
- [Unlesbare serielle Ausgabe auf Radxa: Baudrate, Pegel und Konsole prüfen](/de/articles/radxa-debug-uart-garbled-text/)
