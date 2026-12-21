---
title: 'NanoPC-T6 oder ArmSoM Sige7 als Konferenzterminal: Audio- und Videowege prüfen'
description: Konferenzterminals müssen häufig Computerbilder sammeln, sie auf dem Monitor ausgeben und den Mikrofonton mit den Bildern abgleichen.
excerpt: Konferenzterminals müssen häufig Computerbilder sammeln, sie auf dem Monitor ausgeben und den Mikrofonton mit den Bildern abgleichen. Teilen Sie bei der Evaluierung von NanoPC-T6 und Sige7 Eingang, Anzeige, Audio und Netzwerk in vier Pfade auf und überprüfen Sie dann die Anschlüsse und die Systemunterstützung gemäß den jeweiligen Board-Handbüchern.
translation_key: friendlyelec-nanopc-t6-meeting-terminal
slug: friendlyelec-nanopc-t6-meeting-terminal
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Teilen Sie bei der Evaluierung von NanoPC-T6 und Sige7 Eingang, Anzeige, Audio und Netzwerk in vier Pfade auf und überprüfen Sie dann die Anschlüsse und die Systemunterstützung gemäß den jeweiligen Board-Handbüchern.

## Zeichnen Sie zunächst einen Schaltplan mit klaren Anweisungen

Display-Ausgabe und Video-Eingabe können im Erscheinungsbild ähnlich sein, und der verwendete TX, RX und Treiber müssen markiert werden. USB-Kameras sind außerdem mit der Aufnahmeauflösung, dem USB-Bus-Standort und der Mikrofonquelle gekennzeichnet. Wenn Video von HDMI und Audio von USB kommt, werden zwei Taktdomänen gebildet.

## Überprüfen Sie die Synchronisierung mit Clap oder Slate

Schlagen Sie auf das klangerzeugende Objekt auf dem Bildschirm und vergleichen Sie den Spitzenwert der Wellenform und das Bildschirmkontaktmoment. Notieren Sie zunächst die Öffnungsabweichungen und wiederholen Sie diese am Ende längerer Sitzungen. Feste Abweichungen können durch Puffern bewältigt werden, zunehmende Abweichungen ähneln eher einer Taktabweichung.

## Legen Sie Standards für die endgültige Konfiguration fest

Tragen Sie die Zeit vom Zugriff auf den Computer bis zum ersten Bildschirm, die Audio- und Videoabweichung, das Trennen und erneute Anschließen sowie die Netzwerkwiederherstellung in dasselbe Akzeptanzformular ein. Nur wenn auf beiden Platinen die gleichen Konferenzaktionen ausgeführt werden, kann basierend auf dem Steckerlayout und dem Software-Stack eine geeignetere Lösung ausgewählt werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPC-T6 Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPC-T6)
- [Rockchip HDMI IN mit CameraHAL3: RK628D-Bridge, Konfiguration und Fehlersuche](https://blog.armsom.org/de/articles/069-rockchip-hdmi-in-camerahal3/)

## Verwandte Fragen

- [Eine Videoquelle am HDMI-Eingang des Orange Pi 5 Plus anschließen](/de/articles/orange-pi-5-plus-hdmi-rx-capture/)
- [Kanalreihenfolge eines Mikrofonarrays beim Wechsel von Raspberry Pi zu ArmSoM prüfen](/de/articles/pi-usb-audio-alsa-channel-map/)
