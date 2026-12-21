---
title: NanoPi mit mehreren Ports antwortet auf Verwaltungsanfragen über die falsche Schnittstelle
description: Wenn mehrere WANs oder mehrere Verwaltungssubnetze nebeneinander existieren, können Anfragen eingehen, es gibt jedoch keine Garantie dafür, dass Antworten auf demselben Pfad zurückgegeben werden.
excerpt: Wenn mehrere WANs oder mehrere Verwaltungssubnetze nebeneinander existieren, können Anfragen eingehen, es gibt jedoch keine Garantie dafür, dass Antworten auf demselben Pfad zurückgegeben werden. Wenn auf dem FriendlyELEC- oder ArmSoM-Gateway die Meldung „Der lokale Dienst ist normal, aber das spezifische Netzwerksegment kann nicht verbunden werden“ auftritt, können Sie den tatsächlichen Pfad aus der Quelladresse, der Routing-Tabelle und den Richtlinienregeln wiederherstellen.
translation_key: nanopi-policy-route-management-return
slug: nanopi-policy-route-management-return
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

Wenn auf dem FriendlyELEC- oder ArmSoM-Gateway die Meldung „Der lokale Dienst ist normal, aber das spezifische Netzwerksegment kann nicht verbunden werden“ auftritt, können Sie den tatsächlichen Pfad aus der Quelladresse, der Routing-Tabelle und den Richtlinienregeln wiederherstellen.

## Lassen Sie den Kernel die Routing-Ergebnisse liefern

Bestimmen Sie zunächst die Client-Adresse, die Abhöradresse des Verwaltungsdienstes und die eingehende Schnittstelle. Überprüfen Sie ip rule im entsprechenden Netzwerk-Namespace und fragen Sie mit ip route get die tatsächliche Zieladresse und Quelladresse ab. Wenn die Richtlinie auch auf Tags basiert, reproduzieren normale Abfragen möglicherweise nicht alle Bedingungen und die Regeln sollten mit echten Verkehrsaufzeichnungen verglichen werden.

## Überprüfung mit einem Testkunden

Fordern Sie denselben Dienst von zwei Netzwerksegmenten in Ihrem eigenen isolierten Netzwerk an und zeichnen Sie die Ankunftsschnittstelle, die ausgewählte Ausgangs- und Rückkehrquelladresse auf. Überprüfen Sie, ob dasselbe Netzwerksegment für zwei Ports wiederverwendet wird, ob Richtlinienprioritäten außer Kraft gesetzt werden oder ob der Upstream nur bestimmte Quelladressen akzeptiert.

## Behalten Sie zunächst den Verwaltungskanal bei

Behalten Sie die lokale Konsole und die ursprüngliche Routing-Konfiguration bei, bevor Sie Änderungen vornehmen, und erweitern Sie sie dann nach einer kleinen Überprüfung. Bei der Abnahme werden sowohl die standardmäßige Exportumschaltung als auch die Frage, ob das Wartungsnetzwerksegment immer auf Verwaltungsdienste zugreifen kann, getestet, um zu vermeiden, dass das Gateway „noch weiterleiten kann, aber nicht gewartet werden kann“.

## Überprüfen Sie den Rückweg in Ihrem eigenen experimentellen Netzwerk

~~~sh
ip rule show
ip route show table all
ip route get 192.0.2.50 from 192.0.2.1
~~~

Die Beispieladresse gehört zum Dokumentennetzwerksegment und sollte durch die tatsächliche Verwaltungsadresse des Geräts und die Client-Adresse ersetzt werden, die zum Testen berechtigt ist.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [iproute2-Routing-Abfragehandbuch](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-route.8.in)
- [OpenWrt Multi-WAN und Richtlinienrouting](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [OpenWrt mwan3-Softwarepaket](https://github.com/openwrt/packages/tree/master/net/mwan3)

## Verwandte Fragen

- [Dual-WAN-Failover auf NanoPi: Was nach dem Kabelziehtest noch zu prüfen ist](/de/articles/nanopi-dual-wan-upstream-health/)
- [Welche NanoPi-Schnittstelle ist LAN1? Physische Ports per Link-Ereignis zuordnen](/de/articles/nanopi-lan-port-physical-map/)
