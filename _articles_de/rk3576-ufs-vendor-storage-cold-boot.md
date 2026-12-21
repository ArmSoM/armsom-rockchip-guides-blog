---
title: RK3576 mit UFS verliert Vendor-Storage-Werte nach dem Ausschalten
description: Bei einer kundenspezifischen RK3576-Platine mit UFS kann der Kernel einen neuen Wert aus dem RAM zurücklesen. Prüfen Sie dasselbe Feld nach einem Kaltstart.
excerpt: Bei einer kundenspezifischen RK3576-Platine mit UFS kann der Kernel einen neuen Wert aus dem RAM zurücklesen. Prüfen Sie dasselbe Feld nach einem Kaltstart.
translation_key: rk3576-ufs-vendor-storage-cold-boot
slug: rk3576-ufs-vendor-storage-cold-boot
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM5
- Sige5
tags:
- RK3576
- UFS
- Vendor Storage
image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image_alt: B ist in der Sitzung sichtbar. Der erste Lesezugriff nach dem Kaltstart ergibt wieder A.
---

## Datenweg bestimmen

Im Rockchip-Beispiel für Linux 6.1 mit `ram-vendor-storage` kopiert U-Boot die UFS-Einträge in reservierten Speicher. Dort lesen die Treiber sie aus. Prüfen Sie Gerätebaum und Treiberversion. Bei CM5 und Sige5 ist die konkrete Speicherbestückung separat zu klären.

## Test mit zwei Markierungen

Verwenden Sie ein freies Projektfeld auf einer Testplatine. Sichern Sie den Wert A. Schreiben Sie B über den zu prüfenden Pfad und protokollieren Sie Rückgabecode und Lesewert. Fahren Sie das System herunter, trennen Sie die Versorgung und lesen Sie beim Neustart vor der App-Synchronisierung erneut. Unten steht ein Beispiel.

```text
Boot 1   UFS → RAM     read = A
         RAM ← B       read = B
Boot 2   UFS → RAM     read = A
```

![B ist in der Sitzung sichtbar. Der erste Lesezugriff nach dem Kaltstart ergibt wieder A.](/assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp)

*B ist in der Sitzung sichtbar. Der erste Lesezugriff nach dem Kaltstart ergibt wieder A.*

## Wenn wieder A erscheint

Die dokumentierte Kernelschnittstelle ändert nur den RAM. Prüfen Sie den Schreibdienst des BSP im Userspace. Wiederholen Sie den Versuch darüber und schließen Sie ein Zurücksetzen durch Startskripte aus. Stellen Sie den ursprünglichen Wert wieder her.

Auch der umgekehrte Verlauf hilft. Erscheint beim Kaltstart zuerst B und nach dem App-Start A, prüfen Sie zuerst die Synchronisierung der Anwendung.

**Direkt auf sdd schreiben?**

Laufwerksbuchstaben sind keine feste Zuordnung. Das Beispiel hat vier konfigurierbare logische Einheiten. Seriennummern, Adressen und Schlüssel bleiben unangetastet.

## Quellen und weiterführende Artikel

- Rockchip · UFS V1.3.0 · RK-KF-YF-C15 · S. 5–6
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [Vollständiger Rockchip-RK3576-UFS-Leitfaden: DTS, LUNs, Vendor Storage und Debugging](/de/articles/106-rockchip-ufs/)
