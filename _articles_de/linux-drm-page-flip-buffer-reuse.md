---
title: 'DRM/KMS mit zwei Puffern: Wann darf der alte Framebuffer neu gezeichnet werden?'
description: Bei einem CRTC, einer Plane und zwei getrennten Speichern zeigt das Flip-Ereignis den Pufferwechsel an.
excerpt: Bei einem CRTC, einer Plane und zwei getrennten Speichern zeigt das Flip-Ereignis den Pufferwechsel an.
translation_key: linux-drm-page-flip-buffer-reuse
slug: linux-drm-page-flip-buffer-reuse
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- DRM
- KMS
- page flip
image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image_alt: Der Flip schaltet von A auf B. Erst nach dem passenden Ereignis wird A wieder frei.
---

## Beide Puffer benennen

A wird ausgelesen, B ist fertig gezeichnet. Einen normalen, zur Austastlücke synchronisierten Wechsel auf B mit DRM_MODE_PAGE_FLIP_EVENT einreihen. Eine erfolgreiche Rückkehr bestätigt die Annahme des Auftrags. Änderungen an A können noch sichtbar werden, Änderungen an B den kommenden Frame beschädigen.

## Auf den passenden Abschluss warten

Den Auftrag mit einer Framenummer kennzeichnen und das zugehörige Ereignis für denselben CRTC verarbeiten. Nun dient B als Bildquelle, A darf im Beispiel wieder beschrieben werden. Das setzt getrennten Speicher voraus. Weitere CRTCs, Planes oder Geräte können A unabhängig davon länger benötigen.

![Der Flip schaltet von A auf B. Erst nach dem passenden Ereignis wird A wieder frei.](/assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp)

*Der Flip schaltet von A auf B. Erst nach dem passenden Ereignis wird A wieder frei.*

```text
t0     scanout(A)     render(B) complete
t1     flip(B, event requested) -> accepted
t2     flip-complete(B, same CRTC)
t3     render(A)
```

## Sporadisches Tearing untersuchen

Auftragsnummer, Puffer-IDs, Rückgabewert, Eingang des Ereignisses und nächsten Schreibzugriff auf A protokollieren. Erfolgt der Zugriff vorher, zuerst die Übergabe korrigieren. Bei 60 Hz dauert eine Bildperiode rund 16,67 ms. Ein Prozess kann eine Periode verpassen, weshalb eine feste Wartezeit keinen Abschluss bestätigt.

Bei fehlgeschlagenem Auftrag A weiter als angezeigt markieren, den Fehler protokollieren und nur tatsächlich eingereihte Aufträge verfolgen. Ein trotzdem weitergeschalteter Index kann erst im nächsten Bild sichtbar werden.

**Zwei Flip-Anfragen tauchen verschachtelt im Log auf. Welche ist fertig?**

Beim Einreichen Anfragenummer, CRTC, alten und neuen Puffer protokollieren. Dieselbe Nummer im Callback erfassen. Enthält das Log bisher nur „flip done“, zuerst diese Zuordnung ergänzen, bevor der Renderer einen Puffer zurückerhält.

## Quellen und weiterführende Lektüre

- [Linux · KMS page flipping](https://docs.kernel.org/gpu/drm-kms.html)
- [Linux · DRM userspace API](https://docs.kernel.org/gpu/drm-uapi.html)
- [Mehrere Displays mit DRM/KMS auf Rockchip RK3588 und RK3576 in Betrieb nehmen](/de/articles/007-drm-kms-multi-display/)
