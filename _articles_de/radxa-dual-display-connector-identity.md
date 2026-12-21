---
title: Bildschirmen an Radxa nach dem Neustart feste Rollen zuordnen
description: Selbst wenn der Kundenbildschirm und der Bedienbildschirm des Ticketterminals vom gleichen Modell sind, können die Geschäftsrollen nicht ausgetauscht werden.
excerpt: Selbst wenn der Kundenbildschirm und der Bedienbildschirm des Ticketterminals vom gleichen Modell sind, können die Geschäftsrollen nicht ausgetauscht werden. Wenn Sie mit ROCK 5B oder Sige7 eine Dual-Screen-Beschilderung erstellen, sollten Sie zunächst entscheiden, ob die Rolle durch den physischen Port bestimmt wird oder einem bestimmten Monitor folgt, und dann die Anwendung dieselbe Regel verwenden lassen.
translation_key: radxa-dual-display-connector-identity
slug: radxa-dual-display-connector-identity
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Wenn Sie mit ROCK 5B oder Sige7 eine Dual-Screen-Beschilderung erstellen, sollten Sie zunächst entscheiden, ob die Rolle durch den physischen Port bestimmt wird oder einem bestimmten Monitor folgt, und dann die Anwendung dieselbe Regel verwenden lassen.

## Sammeln Sie zunächst Informationen, die zur Identifizierung verwendet werden können

Lesen Sie den Steckernamen, den Verbindungsstatus und die verfügbare EDID, die vom System offengelegt werden, und zeichnen Sie die physische Verkabelung auf. Bildschirme desselben Modells haben möglicherweise keine unterscheidbaren Seriennummern und die angezeigte Servernummer kann sich auch beim Hot-Plugging ändern. Testen Sie nacheinander die Annahmen, die „jedes Mal zutreffen, wenn Sie den Computer einschalten“.

## Testen Sie jeweils drei Arten von Sequenzen

Schalten Sie zwei Bildschirme gleichzeitig ein, öffnen Sie zuerst Bildschirm A, öffnen Sie zuerst Bildschirm B und überprüfen Sie die Anmeldeschnittstelle, das Anwendungsfenster und die Touch-Gerätebindung. Zeigen Sie bei Bedarf prominente Charakternamen auf dem Testbildschirm an. Wenn die Fenster korrekt sind, aber die Touch-Bedienelemente vertauscht sind, muss die Eingabezuordnung separat behandelt werden.

## Hinterlassen Sie eine Bestätigungsaktion vor Ort

Der Einschalt-Selbsttest zeigt „Kundenbildschirm“ und „Betriebsbildschirm“ an, die vom Installateur entsprechend ihrem physischen Standort überprüft werden. Wenn ein Bildschirm fehlt, wartet die Anwendung gemäß vordefinierten Richtlinien, schaltet sie ab oder warnt, um zu vermeiden, dass den Kunden die interne Betriebsschnittstelle angezeigt wird.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Mehrere Displays mit DRM/KMS auf Rockchip RK3588 und RK3576 in Betrieb nehmen](https://blog.armsom.org/de/articles/007-drm-kms-multi-display/)

## Verwandte Fragen

- [Unscharfe Schrift nach TV-Wechsel am Orange Pi: EDID und Ausgabemodus prüfen](/de/articles/orange-pi-signage-edid-fallback/)
- [Schwarzer Bildschirm beim Start eines Raspberry-Pi-Chromium-Kiosks auf Sige5](/de/articles/pi-kiosk-wayland-startup/)
