---
title: Wann braucht ein Kameraprojekt mit Raspberry Pi Zero 2 W eine NPU?
description: Die Türkamera macht alle zehn Sekunden ein Foto, und die Beurteilung, ob in zehn Bildern pro Sekunde jemand zu sehen ist, sind zwei verschiedene Projekte.
excerpt: Die Türkamera macht alle zehn Sekunden ein Foto, und die Beurteilung, ob in zehn Bildern pro Sekunde jemand zu sehen ist, sind zwei verschiedene Projekte. Wenn Sie überlegen, ob Sie ein Programm auf einem Raspberry Pi Zero 2 W auf einen ArmSoM mit einer NPU migrieren möchten, notieren Sie zunächst, wie spät ein Ereignis erkannt werden muss und wie kurz eine Aktion verpasst werden darf.
translation_key: pi-zero-camera-event-budget
slug: pi-zero-camera-event-budget
lang: de
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Wenn Sie überlegen, ob Sie ein Programm auf einem Raspberry Pi Zero 2 W auf einen ArmSoM mit einer NPU migrieren möchten, notieren Sie zunächst, wie spät ein Ereignis erkannt werden muss und wie kurz eine Aktion verpasst werden darf.

## Messen Sie zunächst die Zeit vom Ereignis bis zur Benachrichtigung

Zeitstempel derselben Uhr bei Erfassung, Skalierung, Inferenz und Nachrichtenversand aufzeichnen. Behalten Sie drei Videos tagsüber, bei schlechten Lichtverhältnissen und bei vorübergehender Netzwerkunterbrechung. Wenn die Inferenz nur einen kleinen Teil der Gesamtlatenz ausmacht und Netzwerkwiederholungen oder Frame-Warteschlangen priorisiert werden, ist die Verbesserung durch den Wechsel zu einer NPU begrenzt.

## Proberechnung mit dem gleichen Video

Unter der Annahme, dass die Kamera 25 Bilder/Sekunde ausgibt und die Anwendung nur jedes fünfte Bild analysiert, liegen die beiden Beobachtungen etwa 200 Millisekunden auseinander. Selbst wenn die Schlussfolgerung sofort erfolgt, können Aktionen, die nur 100 Millisekunden dauern, übersehen werden. Durch Erhöhen der Abtastfrequenz und Verkürzen der Verarbeitungszeit werden jeweils unterschiedliche Probleme gelöst.

## Entscheiden Sie, ob eine Transplantation durchgeführt werden soll

Verwenden Sie dieselbe Eingabegröße und Frame-Take-Strategie für die Sige5-Kandidatenlösung und zeichnen Sie dann die Anzahl der verpassten Erkennungen und das hohe Quantil der Ereignisverzögerung auf. Kameratreiber, Modellumbau und Stromversorgung sind ebenfalls in den Migrationskosten enthalten, und die Beschaffungsbeurteilung kann der tatsächlichen Türszene entsprechen.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Raspberry Pi-Kamerasoftware und Anschlussanweisungen](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Raspberry Pi Zero 2 W Produktspezifikationen](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)

## Verwandte Fragen

- [Warum eine Rockchip-NPU trotz 30 FPS veraltete Bilder zeigt](/de/articles/rockchip-npu-fps-latency-queue/)
- [Eine Bildverarbeitungsanwendung vom Orange Pi Zero 3 auf RKNN übertragen: Was lässt sich übernehmen?](/de/articles/orange-pi-zero3-h618-rknn-decision/)
