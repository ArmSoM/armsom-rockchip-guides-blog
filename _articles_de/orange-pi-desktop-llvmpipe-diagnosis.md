---
title: 'Orange Pi meldet llvmpipe: Wo läuft OpenGL tatsächlich?'
description: „Desktop aktiv“ und „Anwendung mit GPU“ sind zwei verschiedene Dinge.
excerpt: „Desktop aktiv“ und „Anwendung mit GPU“ sind zwei verschiedene Dinge. Der llvmpipe von Mesa ist ein Software-Rasterizer. Wenn die Zielanwendung ursprünglich eine GPU erfordert, müssen Sie zunächst bestätigen, zu welcher Sitzung und Grafik-API der Lese-Renderer gehört. Das SSH-Weiterleitungsfenster und der lokale Desktop nehmen möglicherweise unterschiedliche Pfade an.
translation_key: orange-pi-desktop-llvmpipe-diagnosis
slug: orange-pi-desktop-llvmpipe-diagnosis
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Der llvmpipe von Mesa ist ein Software-Rasterizer. Wenn die Zielanwendung ursprünglich eine GPU erfordert, müssen Sie zunächst bestätigen, zu welcher Sitzung und Grafik-API der Lese-Renderer gehört. Das SSH-Weiterleitungsfenster und der lokale Desktop nehmen möglicherweise unterschiedliche Pfade an.

## Wird in der realen Umgebung der Anwendung gesammelt

Dokumentieren Sie, ob die Anwendung OpenGL, OpenGL ES oder Vulkan verwendet und ob sie auf X11, Wayland oder Direct Display läuft. Überprüfen Sie den vom entsprechenden Tool in derselben Sitzung gemeldeten Anbieter und Renderer. Wenn glxinfo nur von einem Remote-Terminal ausgeführt wird, wird möglicherweise ein anderer Kontext als die Live-Anwendung erkannt.

## Überprüfen Sie den Kernel und den Benutzerbereich

Überprüfen Sie, ob der GPU-Treiber erfolgreich geladen wurde, ob der Anwendungsbenutzer den entsprechenden Rendering-Knoten verwenden kann, und überprüfen Sie die Grafikbibliothek, die das Bild unterstützt. Der Container muss auch prüfen, ob der Knoten und die Bibliothek übergeben werden. Überprüfen Sie dies zunächst anhand eines kleinen grafischen Beispiels der Release-Version und kehren Sie dann zum vollständigen Geschäftsrendering zurück.

## Akzeptanz mit echten Bildern

Wählen Sie den langsamsten Frame oder die langsamste Animation in der Anwendung aus und zeichnen Sie die Frame-Zeit und die CPU-Auslastung auf. Nach dem Wechsel des Rendering-Pfads müssen Sie noch die Farbe und Korrektheit vergleichen. Bei Orange Pi und Sige5 werden Platinentyp und Bild separat erfasst und die Ergebnisse der beiden Grafikstapelsätze können nicht zusammengefügt werden.

## Zeigen Sie den Renderer in einer tatsächlichen Desktop-Sitzung an

~~~sh
glxinfo -B
~~~

Dieser Befehl ist für den GLX-Kontext; Die native EGL von Wayland oder Vulkan sollte auf der Diagnose der entsprechenden API basieren.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Mesa llvmpipe-Treiberdokument](https://docs.mesa3d.org/drivers/llvmpipe.html)
- [Offizielles Orange Pi-System-Build-Warehouse](https://github.com/orangepi-xunlong/orangepi-build)

## Verwandte Fragen

- [Schwarzer Bildschirm beim Start eines Raspberry-Pi-Chromium-Kiosks auf Sige5](/de/articles/pi-kiosk-wayland-startup/)
- [Ein 4K-Video läuft auf Orange Pi, das andere ruckelt: Bitstreams vergleichen](/de/articles/orange-pi-4k-codec-profile-limit/)
