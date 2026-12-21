---
title: 'WLAN-Abbrüche beim Orange Pi 5B im Metallgehäuse: Antennenposition testen'
description: Das Metallgehäuse verändert die Umgebung um die Antenne herum.
excerpt: Das Metallgehäuse verändert die Umgebung um die Antenne herum. Das Signal ist am Arbeitsplatz sehr gut und kann die Akzeptanz der gesamten Maschine nicht ersetzen. Wenn Sie ein Gehäuse für Orange Pi 5B oder ArmSoM mit drahtloser Erweiterung entwerfen, bestätigen Sie zunächst die Antennenverbindungsmethode des jeweiligen drahtlosen Moduls und berücksichtigen Sie dann die Antennenposition als Teil des Gesamtdesigns.
translation_key: orange-pi-5b-wifi-cabinet-antenna
slug: orange-pi-5b-wifi-cabinet-antenna
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Das Signal ist am Arbeitsplatz sehr gut und kann die Akzeptanz der gesamten Maschine nicht ersetzen. Wenn Sie ein Gehäuse für Orange Pi 5B oder ArmSoM mit drahtloser Erweiterung entwerfen, bestätigen Sie zunächst die Antennenverbindungsmethode des jeweiligen drahtlosen Moduls und berücksichtigen Sie dann die Antennenposition als Teil des Gesamtdesigns.

## Führen Sie zwei Sätze vergleichbarer Tests durch

Legen Sie den Zugangspunkt, das Frequenzband, den Kanal, die Entfernung und die Platinenposition fest und zeichnen Sie die Signal-, Wiederholungs- und kontinuierliche Übertragungsleistung im Öffnungs- bzw. Schließzustand der Abdeckung auf. Vermeiden Sie, dass Clients während des Tests automatisch zu einem anderen Zugangspunkt wechseln. Wenn man sich nur die Anzahl der Wi-Fi-Symbole ansieht, kann man leicht viele Neuübertragungen übersehen.

## Verwenden Sie Positionsänderungen, um die Vermutung zu überprüfen

Vergleichen Sie die von den Herstellern zugelassenen Antenneninstallationspositionen, die Leistung abseits von Hochgeschwindigkeitskabeln und externe Antennenlösungen. Schalten Sie die Stromversorgung aus, bevor Sie an HF-Anschlüssen arbeiten, und halten Sie die angegebene Anzahl von Antennen und Impedanz ein. Kabel, die sich beim Schließen der Abdeckung verfangen, können ebenfalls zu zeitweiligen Ausfällen führen.

## Montage reproduzierbar machen

Notieren Sie die Befestigungsposition der Antenne, die Kabelrichtung und die Fotos der Abdeckung in der Montageanleitung. Führen Sie reale Dienste kontinuierlich am Standort mit der schwächsten erwarteten Nutzung aus und zeichnen Sie die Trennung, die Wiederverbindungszeit und die Menge der nicht hochgeladenen Daten auf.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Dokumentation zur Linux Wireless iw-Nutzung](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Verwandte Fragen

- [WLAN-Unterbrechungen beim Roaming eines mobilen Radxa-ZERO-3W-Datenloggers messen](/de/articles/radxa-zero3w-wifi-roam-loss-window/)
- [Radxa ZERO 3E oder 3W für einen Datenlogger: Kabel oder WLAN?](/de/articles/radxa-zero-3e-3w-field-network/)
