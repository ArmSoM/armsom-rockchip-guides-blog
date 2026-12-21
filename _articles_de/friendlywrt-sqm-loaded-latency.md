---
title: Warum SQM unter FriendlyWrt Gespräche trotz geringerem Spitzendurchsatz stabilisieren kann
description: Wenn die Upload-Warteschlange voll ist, kann ein anhaltend hoher Durchsatz auch dazu führen, dass Sprachpakete zu lange warten.
excerpt: Wenn die Upload-Warteschlange voll ist, kann ein anhaltend hoher Durchsatz auch dazu führen, dass Sprachpakete zu lange warten. Eines der Ziele von SQM ist die Kontrolle von Warteschlangenverzögerungen unter Last. Um zu beurteilen, ob es sich lohnt, das NanoPi-Gateway zu aktivieren, müssen Sie sowohl Leerlauf- als auch Volllastverzögerungen messen und prüfen, ob die gesamte CPU noch Shaping-Arbeit bewältigen kann.
translation_key: friendlywrt-sqm-loaded-latency
slug: friendlywrt-sqm-loaded-latency
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Eines der Ziele von SQM ist die Kontrolle von Warteschlangenverzögerungen unter Last. Um zu beurteilen, ob es sich lohnt, das NanoPi-Gateway zu aktivieren, müssen Sie sowohl Leerlauf- als auch Volllastverzögerungen messen und prüfen, ob die gesamte CPU noch Shaping-Arbeit bewältigen kann.

## Fester Messpfad

Wählen Sie einen steuerbaren Testendpunkt aus, zeichnen Sie die Umlaufverzögerung auf, wenn keine Hintergrundübertragung erfolgt, und erstellen Sie dann Upload- bzw. Download-Lasten. Wiederholen Sie den Vorgang mit denselben Endpunkten und Raten, um die Latenzverteilung, den Jitter und das Spracherlebnis zu vergleichen. Es ist schwierig, einen Fernstau auszuschließen, indem man sich nur einmal das externe Geschwindigkeitstest-Ranking ansieht.

## Legen Sie einen Startpunkt anhand der gemessenen Rate fest

Stellen Sie die Formungsrate entsprechend dem verwendeten SQM-Dokument und Leitungstyp ein, achten Sie auf den Protokoll-Overhead und passen Sie sie schrittweise an. Wenn der Upload-Engpass auf der Betreiberseite liegt, wirken sich der Shaping-Standort und die Shaping-Rate darauf aus, ob die Warteschlange an einen lokal steuerbaren Standort verschoben werden kann. Auch bei Überlastung der CPU kann es zu neuen Engpässen kommen.

## Bestimmen Sie die Konfiguration anhand der Benutzeranforderungen

Videokonferenzprojekte sind möglicherweise bereit, eine kleine Menge Spitzenbandbreite für eine niedrige Latenz zu opfern. Bei nächtlichen Backups wird mehr Wert auf die Fertigstellungszeit gelegt. Die Basisdaten und spezifischen Warteschlangeneinstellungen der beiden Zustände bleiben erhalten, und die NanoPi- oder ArmSoM-Hardware kann später ausgetauscht werden, um dennoch fair erneut getestet zu werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Intelligentes Warteschlangenmanagement von OpenWrt](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)
- [FriendlyELEC NanoPi R6S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Offizielles Projekt von SQM Scripts](https://github.com/tohojo/sqm-scripts)

## Verwandte Fragen

- [Dual-WAN-Failover auf NanoPi: Was nach dem Kabelziehtest noch zu prüfen ist](/de/articles/nanopi-dual-wan-upstream-health/)
- [Reicht der Speicher des NanoPi R4S für Routing und Monitoring?](/de/articles/friendlyelec-r4s-service-memory-sizing/)
