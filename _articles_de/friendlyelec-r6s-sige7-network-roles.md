---
title: 'NanoPi R6S oder ArmSoM Sige7 als Gateway: Wann lohnt ein dritter Ethernet-Port?'
description: FriendlyELEC NanoPi R6S bietet zwei 2,5-GbE-Netzwerkanschlüsse und einen Gigabit-Netzwerkanschluss.
excerpt: FriendlyELEC NanoPi R6S bietet zwei 2,5-GbE-Netzwerkanschlüsse und einen Gigabit-Netzwerkanschluss. Das duale 2,5-GbE-Gerät von Sige7 kann sich ein anderes Layout leisten. Weisen Sie bei der Auswahl eines Modells zunächst Rollen nach WAN, Business-LAN und Wartungsnetzwerk zu und ermitteln Sie dann, ob der dritte physische Port wertvoll ist.
translation_key: friendlyelec-r6s-sige7-network-roles
slug: friendlyelec-r6s-sige7-network-roles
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

Das duale 2,5-GbE-Gerät von Sige7 kann sich ein anderes Layout leisten. Weisen Sie bei der Auswahl eines Modells zunächst Rollen nach WAN, Business-LAN und Wartungsnetzwerk zu und ermitteln Sie dann, ob der dritte physische Port wertvoll ist.

## Zeichnen Sie die Topologie aus dem Wartungsszenario

Wenn es notwendig ist, ein Wartungsnotebook anzuschließen, ohne das Unternehmensnetzwerk zu beeinträchtigen, kann der unabhängige Management-Port die Verkabelungsänderungen vor Ort reduzieren. Wenn sich im Schrank ein verwaltbarer Switch befindet, können Sie auch darüber nachdenken, Management und Business in verschiedene VLANs aufzuteilen. Allerdings muss die Konfiguration auf beiden Enden des Switches und des Gateways konsistent sein und die lokale Wiederherstellungsmethode muss beibehalten werden.

## Zwei Geräte führen jeweils dasselbe Geschäft aus

Lassen Sie das Terminal Protokolle hochladen und lokalen Speicher verarbeiten, während es Geschäftsverkehr weiterleitet, und zeichnen Sie die tatsächliche Verhandlungsrate, Fehler und Verzögerungen jedes Ports auf. Die Nennwerte der Leitungsgeschwindigkeit lassen keinen Rückschluss auf den tatsächlichen Durchsatz durch Firewalls, Warteschlangen oder gemeinsam genutzten Speicher zu.

## Die Bestellung wird an die Systemgrenze geschrieben

Listen Sie die Anordnung von Platinen, Schaltern, Kabeln, Verwaltungsanschlüssen und Wartungsmaßnahmen auf, wenn das Netzwerk getrennt ist. Wenn das größte Problem am entfernten Standort der Zugriff nach dem Eintreffen des Personals ist, lässt sich der Wert des dritten physischen Ports durch die Reduzierung der Arbeitsschritte erklären.

## Vergleich zweier Kandidaten nach Projektressourcen

| Projekt | FriendlyELEC NanoPi R6S | ArmSoM Sige7 |
| --- | --- | --- |
| Kabelanschluss | Zwei 2,5 GbE plus ein Gigabit | Zwei 2,5 GbE |
| Unabhängige Managementpfade | Ein dritter physischer Port kann geplant werden | Möglichkeit zur Evaluierung von Switch-VLAN oder lokaler Konsole |
| Wichtige Punkte für die Akzeptanz | Drei-Port-Rolle und Gehäusebeschriftung | Dual-Port-Last und Verwaltungswiederherstellung |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R6S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Anwenderprojekt ArmSoMNAS: ein modularer mobiler NAS mit Sige7](https://blog.armsom.org/de/articles/armsomnas-sige7-portable-nas/)

## Verwandte Fragen

- [NanoPi R6C oder R6S als kompaktes NAS: Speicheranschluss und Netzwerkports abwägen](/de/articles/friendlyelec-r6c-r6s-storage-trade/)
- [Welche NanoPi-Schnittstelle ist LAN1? Physische Ports per Link-Ereignis zuordnen](/de/articles/nanopi-lan-port-physical-map/)
