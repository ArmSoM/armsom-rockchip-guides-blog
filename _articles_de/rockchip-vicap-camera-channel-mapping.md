---
title: Vertauschte Kamerabilder nach dem Neustart. VICAP-Kanäle richtig zuordnen
description: Wenn Front- und Rückansicht wechseln, die Objektive markieren. Eine Zuordnungstabelle zeigt, an welcher Stelle das Bild den Platz wechselt.
excerpt: Wenn Front- und Rückansicht wechseln, die Objektive markieren. Eine Zuordnungstabelle zeigt, an welcher Stelle das Bild den Platz wechselt.
translation_key: rockchip-vicap-camera-channel-mapping
slug: rockchip-vicap-camera-channel-mapping
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- VICAP
- V4L2
- Camera
image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image_alt: Ein markiertes Objektiv bleibt auch bei neuer Knotennummer erkennbar.
---

## Ein sichtbares Merkmal verwenden

Karten A bis D vor die Kameras stellen und jeweils ein Objektiv abdecken. Anschluss, Ausgangspad der Brücke, virtuellen Kanal, VICAP-Entität, Videoknoten und Fenster notieren. Rockchip beschreibt eine Mehrkanalbrücke. Bei einzelnen Sensoren am AIM7-Träger zählt der tatsächliche Aufbau.

## Aktiven Verbindungen folgen

Auf einem Testsystem mit Berechtigung und v4l-utils alle Mediengraphen anzeigen. Vom Sensor oder der Brücke bis zur Erfassungseinheit gehen. Den gefundenen Knoten für `/dev/video3` einsetzen. Format und Größe prüfen und die Karte im Vorschaubild identifizieren. Die Erkennungsreihenfolge beeinflusst die Nummerierung.

```bash
v4l2-ctl --list-devices
for graph in /dev/media*; do
    [ -e "$graph" ] && media-ctl -d "$graph" -p
done
v4l2-ctl -d /dev/video3 --all
v4l2-ctl -d /dev/video3 --list-formats-ext
```

![Ein markiertes Objektiv bleibt auch bei neuer Knotennummer erkennbar.](/assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp)

*Ein markiertes Objektiv bleibt auch bei neuer Knotennummer erkennbar.*

## Zwei Kaltstarts vergleichen

Bleibt die Kanalzuordnung stabil, den variablen Knoten anhand der Topologie beim Start ermitteln. Stimmen die Rohbilder und nur die Android-Fenster wechseln, die Zuordnung der Kamera-IDs prüfen. Beide Tabellen mit der Trägerrevision sichern.

Beispiel für Tür A über VC0 und CIF 0. Beim ersten Start liefert `/dev/video3` das Bild, beim zweiten `/dev/video7`. Zeigen beide Aufnahmen A, hat sich die Gerätebezeichnung geändert.

**Was tun, wenn Bilder ganz fehlen?**

Quelle und Kabel unverändert lassen. Format, Bildrate und Takt prüfen. Bei Fehlern nur im Parallelbetrieb zusätzlich Bandbreite und Timing der Brücke prüfen.

## Quellen und weiterführende Artikel

- Rockchip · Multi Channel Camera V1.2.0 · RK-KF-YF-296 · S. 5, 16–19, 21–22
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Hardwaredokumentation](https://docs.armsom.org/armsom-aim7)
- [Vier Kameras an ArmSoM AIM7: Bildverarbeitungsprototyp mit RK3588](/de/articles/armsom-aim7-four-camera-preview/)
- [Linux · V4L2 device names](https://docs.kernel.org/userspace-api/media/v4l/open.html)
