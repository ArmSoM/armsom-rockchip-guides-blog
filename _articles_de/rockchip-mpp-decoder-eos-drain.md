---
title: Wenn beim Dekodieren mit Rockchip MPP die letzten Frames fehlen
description: Wenn das Ende der Datei gelesen wurde, wartet der Decoder möglicherweise noch auf Frames, die auf Sortierung oder Ausgabe warten.
excerpt: 'Wenn das Ende der Datei gelesen wurde, wartet der Decoder möglicherweise noch auf Frames, die auf Sortierung oder Ausgabe warten. Wenn das Offline-Frame-Extraktionsprojekt unmittelbar nach der Übermittlung des letzten Eingabepakets beendet wird, ist das Ende des Kurzfilms besonders anfällig für fehlende Frames. Zeichnen Sie zunächst zwei verschiedene Ereignisse auf: Eingabeende und Ausgabeende.'
translation_key: rockchip-mpp-decoder-eos-drain
slug: rockchip-mpp-decoder-eos-drain
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Wenn das Offline-Frame-Extraktionsprojekt unmittelbar nach der Übermittlung des letzten Eingabepakets beendet wird, ist das Ende des Kurzfilms besonders anfällig für fehlende Frames. Zeichnen Sie zunächst zwei verschiedene Ereignisse auf: Eingabeende und Ausgabeende.

## Eingabe und Ausgabe getrennt zählen

Sehen Sie sich das Decodierungsbeispiel der MPP-Version an, die zum Übertragen von EOS gemäß der Schnittstellenvereinbarung verwendet wird, und fahren Sie dann mit dem Erhalten der Ausgabe fort, bis das Endflag der Ausgabeseite erhalten wird oder ein Fehler behoben wird. Ein komprimiertes Paket entspricht nicht unbedingt einem Anzeigerahmen, daher müssen die Objekte und die Reihenfolge vereinheitlicht werden, bevor die Anzahl verglichen wird.

## Verwenden Sie lesbare Bildnummern, um Beispiele zu erstellen

Bereiten Sie ein kurzes Video mit einer Sequenznummer in jedem Bild vor und verwenden Sie Referenzsoftware, um eine Sequenznummernliste zu dekodieren und zu erstellen. Überprüfen Sie jeweils den ersten Frame, die letzten drei Frames und die gesamte Anzeigereihenfolge der Platine. Wenn immer die letzten Frames verloren gehen, überprüfen Sie die Entleerungslogik. Wenn es nicht in der Mitte ausgerichtet ist, überprüfen Sie weiterhin die Paketzustellung und die Formatänderungsverarbeitung.

## Beendigungsgrund aufzeichnen

Zählen Sie normale Enden, Lese-Timeouts, Formatänderungen und Fehler separat. Führen Sie es einmal für lange Filme und kurze Filme mit nur einem oder zwei Bildern aus. Wenn Sie nach dem Online-Gehen die Meldung „0 generierte Miniaturansichten“ sehen, können Sie auf diese Weise feststellen, ob es sich um eine leere Eingabe handelt oder ob der Dekodierungsvorgang vorzeitig abgebrochen wurde.

## Beispiel für eine minimale Regression des EOS-Problems

| -Eingabe | Das Ergebnis des Vergleichs |
| --- | --- |
| Einzelbildvideo | Einmal ausgeben und normal beenden |
| Kurzfilm mit Display-Neuanordnung | Die letzten paar Bildnummern sind vollständig |
| Zwei Dateiabschnitte werden kontinuierlich verarbeitet | Nachdem der erste Abschnitt geleert ist, kann der zweite Abschnitt normal starten |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Rockchip MPP- und Codec-Beispiele](https://github.com/rockchip-linux/mpp)
- [Rockchip MPP: Medienplattform, Codec-APIs, Speicher und Fehlersuche](https://blog.armsom.org/de/articles/089-rockchip-mpp/)

## Verwandte Fragen

- [Rockchip bleibt beim Bootlogo stehen: die betroffene Startphase im seriellen Log finden](/de/articles/rockchip-bootchain-stage-evidence/)
- [Ein 4K-Video läuft auf Orange Pi, das andere ruckelt: Bitstreams vergleichen](/de/articles/orange-pi-4k-codec-profile-limit/)
