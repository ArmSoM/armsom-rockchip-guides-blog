---
title: 'Ton ohne Bild auf Rockchip Android: die MediaCodec-Ausgabe verfolgen'
description: Normales Audio kann einige Eingabeprobleme ausschließen, es kann jedoch nicht beweisen, dass Videodekodierung, Farbkonvertierung und Oberflächenanzeigepfade normal sind.
excerpt: Normales Audio kann einige Eingabeprobleme ausschließen, es kann jedoch nicht beweisen, dass Videodekodierung, Farbkonvertierung und Oberflächenanzeigepfade normal sind. Wenn Sie Player auf Rockchip-Android-Geräte portieren, sollten Sie mit den tatsächlich von der Anwendung ausgewählten Codec-Komponenten und Ausgabezielen beginnen.
translation_key: rockchip-android-mediacodec-output-surface
slug: rockchip-android-mediacodec-output-surface
lang: de
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Wenn Sie Player auf Rockchip-Android-Geräte portieren, sollten Sie mit den tatsächlich von der Anwendung ausgewählten Codec-Komponenten und Ausgabezielen beginnen.

## Zeichnen Sie die grundlegenden Fakten einer Wiedergabe auf

Speichern Sie den Video-MIME-Typ, die Auflösung, das Profil, den tatsächlichen Codec-Namen und ob die Ausgabe an Surface erfolgt oder von der Anwendung aus dem Puffer gelesen wird. Wählen Sie einen kurzen Clip innerhalb der Möglichkeiten des Systems als Basis aus. Das MPP-Beispiel des gleichen Chips unter Linux ist abspielbar, kann aber nur als Anhaltspunkt für die Hardwarefähigkeiten dienen.

## Suchen Sie die Anzeige entlang des ersten Frames

Bestätigen Sie, ob die Änderung des Ausgabeformats empfangen wurde, ob der Ausgabepuffer erhalten wurde und ob beim Freigeben des Puffers ein Rendern erforderlich ist. Der Surface-Lebenszyklus kann sich ändern, wenn Sie den Bildschirm drehen, zum Hintergrund wechseln oder die Seite neu erstellen. Spielen Sie zuerst, ohne die Seiten zu wechseln, und wiederholen Sie dann den Wechselvorgang.

## Überprüfen Sie die Wiederherstellung, anstatt nur die Premiere anzusehen

Testpausenfortsetzung, vordere und hintere Wiederaufnahme, horizontale und vertikale Bildschirmumschaltung und zweite Wiedergabe. Ordnen Sie jede Oberflächenerstellung und -zerstörung dem ersten Frame-Datensatz zu. Auf diese Weise können wir zwei Arten von Problemen unterscheiden: Video wird nicht unterstützt und das Bild geht verloren, nachdem die Schnittstelle wiederhergestellt wurde.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Android MediaCodec API](https://developer.android.com/reference/android/media/MediaCodec)
- [Rockchip MPP- und Codec-Beispiele](https://github.com/rockchip-linux/mpp)

## Verwandte Fragen

- [Ein 4K-Video läuft auf Orange Pi, das andere ruckelt: Bitstreams vergleichen](/de/articles/orange-pi-4k-codec-profile-limit/)
- [NanoPC-T6 oder ArmSoM Sige7 als Konferenzterminal: Audio- und Videowege prüfen](/de/articles/friendlyelec-nanopc-t6-meeting-terminal/)
