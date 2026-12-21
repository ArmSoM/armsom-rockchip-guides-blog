---
title: Eine Videoquelle am HDMI-Eingang des Orange Pi 5 Plus anschließen
description: Schließen Sie das Notebook an den HDMI-Ausgang der Entwicklungsplatine an und beide Enden senden, sodass das aufgenommene Bild natürlich nicht generiert wird.
excerpt: Schließen Sie das Notebook an den HDMI-Ausgang der Entwicklungsplatine an und beide Enden senden, sodass das aufgenommene Bild natürlich nicht generiert wird. Wenn Sie den Orange Pi 5 Plus für die Konferenzaufzeichnung verwenden, besteht der erste Schritt darin, den HDMI-Eingang anhand des Platinendiagramms zu identifizieren. Beim Wechsel zu einer anderen Rockchip-Platine müssen Sie außerdem prüfen, ob dieses Modell tatsächlich zum Empfänger führt.
translation_key: orange-pi-5-plus-hdmi-rx-capture
slug: orange-pi-5-plus-hdmi-rx-capture
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Wenn Sie den Orange Pi 5 Plus für die Konferenzaufzeichnung verwenden, besteht der erste Schritt darin, den HDMI-Eingang anhand des Platinendiagramms zu identifizieren. Beim Wechsel zu einer anderen Rockchip-Platine müssen Sie außerdem prüfen, ob dieses Modell tatsächlich zum Empfänger führt.

## Ausgehend von einer steuerbaren Signalquelle

Wählen Sie Ihre eigene Testquelle, die eine feste Zeitsequenz ausgeben kann, und verwenden Sie zunächst einen gewöhnlichen Monitor, um die Kabel und Signale zu überprüfen. Schließen Sie dann den RX-Port der Entwicklungsplatine an und prüfen Sie, ob das Zielbild das Erfassungsgerät und den vom Treiber gemeldeten Eingabezeitpunkt auflistet. Die Nummer des Sammelknotens kann sich je nach System ändern.

## Von der empfangenden Endsperre bis zum Anwendungs-Frame-Out

Überprüfen Sie zunächst den Sperreingang des Empfängers und wählen Sie dann das vom Treiber unterstützte Erfassungsformat aus, um eine kleine Anzahl von Frames zu speichern. Wenn Ihre Quelle 4K ausgibt und Ihre Anwendung 1080p erfordert, müssen Sie verstehen, wo die Skalierung erfolgt. Verwenden Sie für inhaltsgeschützte kommerzielle Signale konforme, autorisierte Wiedergabegeräte und verwenden Sie Ihre eigenen Testkarten für technische Tests.

## Was am Tatort aufgezeichnet werden soll

Behalten Sie das Quellgerät, den Ausgabemodus, die Zeilenlänge, die Treibererkennungsergebnisse und das Anwendungserfassungsformat bei. Wenn nach dem Austausch eines Laptops im Konferenzraum ein schwarzer Bildschirm erscheint, können Sie zwischen dem Quellenwechselmodus, dem Verlust der Empfängersperre und Änderungen der Anwendungskonfiguration unterscheiden.

## Die HDMI-Erfassung bestätigt zunächst drei Zustände

| Stufe | Beweise | Nächster Schritt |
| --- | --- | --- |
| Signalquellenausgang | Referenz-Anzeigetestdiagramm | Das empfangende Ende wählt den richtigen RX-Port aus |
| Empfängersperre | Eingabezeitpunkt für die Fahreridentifikation | Wählen Sie ein unterstütztes Sammlungsformat |
| Anwendungserfassungsrahmen | Das Testchart kann gespeichert werden | Skalierung oder Kodierung hinzufügen |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Rockchip HDMI IN mit CameraHAL3: RK628D-Bridge, Konfiguration und Fehlersuche](https://blog.armsom.org/de/articles/069-rockchip-hdmi-in-camerahal3/)
- [Gerätebaum auf Platinenebene für Orange Pi 5 Plus](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## Verwandte Fragen

- [NanoPC-T6 oder ArmSoM Sige7 als Konferenzterminal: Audio- und Videowege prüfen](/de/articles/friendlyelec-nanopc-t6-meeting-terminal/)
- [Ton ohne Bild auf Rockchip Android: die MediaCodec-Ausgabe verfolgen](/de/articles/rockchip-android-mediacodec-output-surface/)
