---
title: 'Dual-WAN-Failover auf NanoPi: Was nach dem Kabelziehtest noch zu prüfen ist'
description: Durch das Abziehen des Netzwerkkabels vom Haupt-WAN kann nur überprüft werden, ob die lokale Verbindung ausgefallen ist.
excerpt: Durch das Abziehen des Netzwerkkabels vom Haupt-WAN kann nur überprüft werden, ob die lokale Verbindung ausgefallen ist. Vor Ort kommt es häufiger vor, dass sowohl das optische Modem als auch der Netzwerkport eingeschaltet sind, der Upstream-Geschäftsdienst jedoch nicht erreichbar ist. Überprüfen Sie bei der Annahme des NanoPi-Multi-WAN-Gateways den Verbindungsfehler, den Upstream-Fehler und den Status nach der Wiederherstellung der Hauptleitung.
translation_key: nanopi-dual-wan-upstream-health
slug: nanopi-dual-wan-upstream-health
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

Vor Ort kommt es häufiger vor, dass sowohl das optische Modem als auch der Netzwerkport eingeschaltet sind, der Upstream-Geschäftsdienst jedoch nicht erreichbar ist. Überprüfen Sie bei der Annahme des NanoPi-Multi-WAN-Gateways den Verbindungsfehler, den Upstream-Fehler und den Status nach der Wiederherstellung der Hauptleitung.

## Definieren Sie die Bedeutung von „externes Netzwerk ist normal“

Wählen Sie je nach Unternehmen mehrere geeignete Gesundheitsprüfungsziele aus, kontrollieren Sie die Erkennungshäufigkeit und die Anzahl der Ausfälle und vermeiden Sie einzelne Schwankungen im öffentlichen Dienst. Unterscheiden Sie zwischen Leitungserreichbarkeit, DNS-Verfügbarkeit und Anwendungsdienstverfügbarkeit. Wenn die beiden Leitungen die gleiche übergeordnete Ausrüstung haben, sollte auch die gemeinsame Fehlerstelle markiert werden.

## Testen Sie zwei Arten von Gesprächen

Stellen Sie eine dauerhafte Verbindung in der Testumgebung her und initiieren Sie regelmäßig neue kurze Anfragen. Nach der Umstellung des öffentlichen Netzausgangs kann es aufgrund von Adressänderungen zu einem Neuaufbau der alten Verbindung kommen. Der Zeitpunkt der Wiederaufnahme neuer Anfragen und der Zeitpunkt der Wiederaufnahme alter Aufgaben sollten getrennt erfasst werden. Stellen Sie sicher, dass die Anwendung nicht abgeschlossene Vorgänge sicher wiederholen kann.

## Wiederholte Messung des Jitters hin und her

Beobachten Sie nach der Wiederherstellung der Hauptleitung, ob diese sofort wieder zurückgeschaltet wird und ob es zu häufigen Hin- und Rückfahrten im Grenzstaat kommt. Dokumentieren Sie die tatsächlichen Rollen beider WANs, Zustandsschwellenwerte, Umschaltfenster und Aufgaben, die eine manuelle Verarbeitung erfordern, damit klare Erwartungen für die „automatische Umschaltung“ vor Ort bestehen.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [OpenWrt Multi-WAN und Richtlinienrouting](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [FriendlyELEC NanoPi R6S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [OpenWrt mwan3-Softwarepaket](https://github.com/openwrt/packages/tree/master/net/mwan3)

## Verwandte Fragen

- [NanoPi mit mehreren Ports antwortet auf Verwaltungsanfragen über die falsche Schnittstelle](/de/articles/nanopi-policy-route-management-return/)
- [Warum SQM unter FriendlyWrt Gespräche trotz geringerem Spitzendurchsatz stabilisieren kann](/de/articles/friendlywrt-sqm-loaded-latency/)
