---
title: Zeigen zwei Orange-Pi-Kamerabilder denselben Moment? Synchronität messen
description: Auch wenn beide Kameras 30 Bilder pro Sekunde liefern, ist eine gleichzeitige Belichtung des jeweils 100.
excerpt: Auch wenn beide Kameras 30 Bilder pro Sekunde liefern, ist eine gleichzeitige Belichtung des jeweils 100. Bildes nicht garantiert. Beim Zählen, bei der Entfernungsmessung oder bei der Erkennung aus zwei Blickwinkeln kann eine falsche Bildpaarung stärker ins Gewicht fallen als die Inferenzzeit. Klären Sie, ob zwei Ansichten desselben Objekts genügen oder ob beide Kameras gleichzeitig belichten müssen.
translation_key: orange-pi-two-camera-time-pairing
slug: orange-pi-two-camera-time-pairing
lang: de
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Bildes nicht garantiert. Beim Zählen, bei der Entfernungsmessung oder bei der Erkennung aus zwei Blickwinkeln kann eine falsche Bildpaarung stärker ins Gewicht fallen als die Inferenzzeit. Klären Sie, ob zwei Ansichten desselben Objekts genügen oder ob beide Kameras gleichzeitig belichten müssen.

## Was stellt der Bestätigungszeitstempel dar?

Nehmen Sie den Zeitstempel jedes Frames vom Treiber oder der Anwendung und zeichnen Sie die Zeitstempelquelle und die Taktdomäne auf. Die Zeit, die die Anwendung benötigt, um den Puffer zu empfangen, erhöht die Übertragungs- und Planungsverzögerungen. Sie können die lokalen Uhren auf zwei unabhängigen Geräten, die nicht synchronisiert sind, nicht direkt vergleichen.

## Führen Sie einen sichtbaren Test durch

Lassen Sie zwei Kameras gleichzeitig kontrollierte Blitze oder Muster mit offensichtlichen beweglichen Kanten erfassen und markieren Sie so das Bild, in dem das Ereignis zuerst auftritt. Zählen Sie die Paarungsfehler mehrerer Ereignisse und beobachten Sie, ob sie im Laufe der Zeit abweichen. Wenn das Pairing basierend auf der Ankunftsreihenfolge instabil ist, können Sie versuchen, den nächstgelegenen Frame mithilfe des Zeitstempels derselben Uhr zu finden und das Pairing außerhalb des Fensters abzulehnen.

## Bestimmen Sie die Hardwarelösung entsprechend dem Fehler

Eine Zählung mit niedriger Geschwindigkeit kann zu Software-Paarungstoleranzen führen. Wenn die Hochgeschwindigkeits-Bewegungsmessung das Fehlerbudget immer noch nicht einhalten kann, sollten Sie prüfen, ob Sensor, Trägerplatine und Treiber die Hardware-Synchronisation unterstützen. Tragen Sie die gemessene Verteilung und die Anzahl der abgelehnten Paare in die Annahme ein.

## Der Umfang der Synchronisierung, der separat aufgezeichnet werden soll

| Daten | Bedeutung |
| --- | --- |
| Sammlungszeitstempel und Uhrendomäne | Können Zeitwerte subtrahiert werden? |
| Zwei-Wege-Pairing-Zeitunterschied | Wie groß ist der Unterschied zwischen einem Bildpaar? |
| Anzahl der Ablehnungen außerhalb des Fensters | Wie oft hat die Software die Kopplung abgebrochen? |
| Fehler ändert sich mit der Laufzeit | Ob es eine kontinuierliche Drift gibt |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)
- [Linux Kernel V4L2-Pufferdokumentation](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## Verwandte Fragen

- [Warum eine Rockchip-NPU trotz 30 FPS veraltete Bilder zeigt](/de/articles/rockchip-npu-fps-latency-queue/)
- [Eine Raspberry-Pi-Kamera entlang der Sige7-Medienpipeline prüfen](/de/articles/pi-camera-to-rk-media-graph/)
