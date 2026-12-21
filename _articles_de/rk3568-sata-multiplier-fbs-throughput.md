---
title: Vier SATA-Laufwerke am RK3568 liefern weniger als den vierfachen Durchsatz
description: Hinter einem Port-Multiplier teilen sich vier Laufwerke möglicherweise eine SATA-Verbindung. Prüfen Sie zuerst die Verdrahtung und danach das FIS-basierte Umschalten, kurz FBS.
excerpt: Hinter einem Port-Multiplier teilen sich vier Laufwerke möglicherweise eine SATA-Verbindung. Prüfen Sie zuerst die Verdrahtung und danach das FIS-basierte Umschalten, kurz FBS.
translation_key: rk3568-sata-multiplier-fbs-throughput
slug: rk3568-sata-multiplier-fbs-throughput
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige3
tags:
- RK3568
- SATA
- FBS
image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image_alt: Addieren Sie parallele Leseraten im selben Zeitraum. Einzelspitzen dienen nur als Vergleich.
---

## Controller zuordnen

Verfolgen Sie im Schaltplan den Weg vom Controller über den Verteiler zu den Platten. Prüfen Sie Transport und ausgehandelte Geschwindigkeit. USB-Brücken und separate PCIe-Controller erfordern eine eigene Betrachtung. Der M.2-Steckplatz des Sige3 unterstützt keine SATA-SSDs.

## Im gleichen Zeitfenster messen

Lesen Sie gleich große Testdateien einzeln und dann parallel mit gleicher Blockgröße, direktem Zugriff und gleicher Dauer. Erfassen Sie Durchsatz, Latenz und Resets je Laufwerk. Liefert jede Platte einzeln 200 MB/s und parallel 125 MB/s, ergibt das zusammen 500 MB/s.

```bash
lsblk -d -o NAME,TRAN,MODEL
dmesg | grep -Ei 'ahci|pmp|fbs|sata link|reset'
```

![Addieren Sie parallele Leseraten im selben Zeitraum. Einzelspitzen dienen nur als Vergleich.](/assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp)

*Addieren Sie parallele Leseraten im selben Zeitraum. Einzelspitzen dienen nur als Vergleich.*

## Den nächsten Test wählen

Bei gleichmäßiger Verteilung und stabilem Grenzwert prüfen Sie die gemeinsame Verbindung und FBS. Für RK356X mit 4.19 und 5.10 nennt Rockchip Treiber und Gerätebaum, bei 6.1 auch U-Boot. Tauschen Sie bei einem Ausreißer die Steckplätze und beobachten Sie, ob der Fehler mitwandert.

Hinter denselben 500 MB/s kann ein Fehler stecken. Bei 200, 150, 140 und 10 MB/s prüfen Sie zuerst den vierten Pfad.

**Schafft FBS vier Verbindungen?**

FBS kann die Befehlsplanung verbessern. Die Verbindung bleibt geteilt. Prüfen Sie bei Resets zuerst Versorgung, Kabel und Reset-Signal des Verteilers.

## Quellen und weiterführende Artikel

- Rockchip · Linux SATA V2.4.0 · RK-KF-YF-148 · S. 3–5, 9–10
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Hardwaredokumentation](https://docs.armsom.org/armsom-sige3)
- [Vollständiger Rockchip-Linux-SATA-Leitfaden: DTS, U-Boot, Ratenbegrenzung und FBS](/de/articles/104-rockchip-sata/)
- [Linux · libATA](https://docs.kernel.org/driver-api/libata.html)
