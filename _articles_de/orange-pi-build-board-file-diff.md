---
title: 'Ein angepasstes orangepi-build-Image portieren: Anwendung und Board-Anpassungen trennen'
description: Viele massenproduzierte Bilder werden Stück für Stück auf der Entwicklungsplatine modifiziert.
excerpt: Viele massenproduzierte Bilder werden Stück für Stück auf der Entwicklungsplatine modifiziert. Wenn Sie den Wechsel von Orange Pi zu ArmSoM vorbereiten, müssen Sie zunächst herausfinden, wo die Änderungen vorgenommen wurden. Benutzer, Dienste, Geschäftspakete und Standardkonfigurationen können häufig wiederverwendet werden, während Bootketten, Gerätebäume und Kernel-Patches je nach Zielplatine separat verarbeitet werden müssen.
translation_key: orange-pi-build-board-file-diff
slug: orange-pi-build-board-file-diff
lang: de
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Wenn Sie den Wechsel von Orange Pi zu ArmSoM vorbereiten, müssen Sie zunächst herausfinden, wo die Änderungen vorgenommen wurden. Benutzer, Dienste, Geschäftspakete und Standardkonfigurationen können häufig wiederverwendet werden, während Bootketten, Gerätebäume und Kernel-Patches je nach Zielplatine separat verarbeitet werden müssen.

## Kämmen nach außen von der Konfiguration auf Platinenebene

Lesen Sie zunächst die Board-Level-Konfiguration dieses Modells im ursprünglichen Build-Warehouse und zeichnen Sie den gebundenen Kernel-Zweig und den Gerätebaum auf. Listen Sie dann die Softwarepakete, Servicedateien, Regeln und Geschäftsressourcen auf, die Sie hinzugefügt haben. Durch den Vergleich der Unterschiede zwischen der ursprünglichen Originalversion und der angepassten Version können Sie Änderungen finden, die bei der mündlichen Übergabe übersehen wurden.

## Neuinstallation mit einem sauberen System

Auf dem offiziellen Image des Zielboards werden nur Änderungen der Business-Schicht bereitgestellt. Wenn der Dienst gestartet werden kann, das Peripheriegerät jedoch nicht geöffnet werden kann, sollten Sie auf den Gerätepfad, die Berechtigungen oder die Kernel-Unterstützung zurückgreifen. Es ist einfacher zu erkennen, welche Modifikation wirklich Voraussetzung für die Anwendung ist, als direkt die komplette Systemplatte zu verpflanzen.

## Archivmaterialien, die rekonstruiert werden können

Speichern Sie die Upstream-Einreichungsnummer, die Softwarepaketversion, den Bildverifizierungswert und Ihre eigenen Installationsschritte. Lassen Sie eine weitere leere Karte aus diesen Materialien eine nutzbare Umgebung generieren und klassifizieren Sie dann die wirklich erforderlichen Änderungen auf Board-Ebene in ihre jeweiligen Produktzweige.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Offizielles Orange Pi-System-Build-Warehouse](https://github.com/orangepi-xunlong/orangepi-build)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Verwandte Fragen

- [Hardware-Einstellungen aus Radxa rsetup auf ArmSoM nachbilden](/de/articles/radxa-rsetup-overlay-equivalent/)
- [Systemabbilder für Radxa und ArmSoM nach Quelle, Prüfsumme und Board-Revision verwalten](/de/articles/radxa-download-image-provenance/)
