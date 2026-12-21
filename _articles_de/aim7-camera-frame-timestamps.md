---
title: "Vier Kamerabilder auf dem ArmSoM AIM7: Wie synchron sind die Aufnahmen?"
description: "Zeitversatz auf AIM7 und AIM-IO mit einem gemeinsamen sichtbaren Ereignis, V4L2-Metadaten und einer aus der Bewegung abgeleiteten Toleranz prüfen."
excerpt: "Zeitversatz auf AIM7 und AIM-IO mit einem gemeinsamen sichtbaren Ereignis, V4L2-Metadaten und einer aus der Bewegung abgeleiteten Toleranz prüfen."
translation_key: "aim7-camera-frame-timestamps"
slug: "aim7-camera-frame-timestamps"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["AIM7"]
tags: ["AIM7", "RK3588", "V4L2", "Kamerasynchronisation"]
image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image_alt: "Vierkameravorschau auf AIM7 und AIM-IO"
---

In der ArmSoM-Demo zeigen AIM7 und AIM-IO zwei IMX219 und zwei OV13850 gleichzeitig an. Für die Sichtkontrolle von vier Arbeitsplätzen können die vier Ansichten ausreichen. Für die Vermessung eines bewegten Teils müssen die Belichtungen hinreichend nah beieinanderliegen. Die Abnahme richtet sich nach der Anwendung. [AIM7-Dokumentation](https://docs.armsom.org/armsom-aim7)


![Vierkameravorschau auf AIM7 und AIM-IO](/assets/armsom-aim7-four-camera-preview/demo-still.webp)

## Ein gemeinsames Ereignis in allen Sichtfeldern aufnehmen

Richten Sie alle Kameras auf dasselbe Blinklicht oder bewegte Ziel. Halten Sie Auflösung, angeforderte Bildrate und Belichtungseinstellungen fest. Speichern Sie die Einzelbilder mit ihren Erfassungsmetadaten. Eine Bildschirmkachel hilft beim Prüfen von Zuordnung und Ausrichtung. Für Zeitmessungen bringt sie zusätzliche Verzögerungen durch Anzeige und Warteschlangen mit.

Erfassen Sie je Stream Sequenznummer, V4L2-Zeitstempel, Uhrentyp und Flags zur Zeitstempelquelle. Treiber können an unterschiedlichen Punkten eines Frames stempeln. Bilden Sie Differenzen erst bei vergleichbarer Zeitbasis. Andernfalls ordnen Sie Bilder anhand des sichtbaren Ereignisses zu und geben die Unsicherheit in Bildern an. [V4L2-Pufferdokumentation](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## Aus der Bewegung eine Toleranz ableiten

Bei 0,5 Metern pro Sekunde bewegt sich ein Teil in 20 Millisekunden um 10 Millimeter. Mit Ihrer maximalen Geschwindigkeit und dem zulässigen Positionsfehler lässt sich ein Zeitbudget ansetzen. Bei 15 fps liegen Aufnahmen ungefähr 67 Millisekunden auseinander. Allein durch Zuordnung der zeitlich nächsten Bilder ist Millisekundensynchronität nicht nachgewiesen.

## Das Fehlermuster auswerten

Bei Sprüngen der Sequenznummer eines Streams prüfen Sie Puffer, Aufnahmethread und Speicherdurchsatz. Wächst der Versatz stetig, untersuchen Sie Uhren, Zeitpunkt der Zeitstempelvergabe und Bildperioden. Stimmen Zeitstempel überein, bewegte Kanten aber nicht, prüfen Sie Belichtung, Rolling Shutter und Kalibrierung. Für Hardwaresynchronisation müssen Triggerleitungen an Sensor und Trägerplatine sowie Treiberunterstützung dokumentiert sein. Protokollieren Sie Modus, Bewegung, Verteilung der Zeitdifferenzen und Grenzwert. [ArmSoM-Vierkamerademo](/de/articles/armsom-aim7-four-camera-preview/)
