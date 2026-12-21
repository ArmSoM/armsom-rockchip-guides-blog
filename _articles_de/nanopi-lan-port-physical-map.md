---
title: Welche NanoPi-Schnittstelle ist LAN1? Physische Ports per Link-Ereignis zuordnen
description: Der Siebdruck des FriendlyELEC-Gehäuses, der Name der Linux-Schnittstelle und die geschäftliche WAN/LAN-Rolle sind drei verschiedene Sätze von Kennungen.
excerpt: Der Siebdruck des FriendlyELEC-Gehäuses, der Name der Linux-Schnittstelle und die geschäftliche WAN/LAN-Rolle sind drei verschiedene Sätze von Kennungen. Insbesondere bei Firmware- oder Platinenwechseln kann es erfahrungsgemäß bei der Verwendung von eth0 als WAN dazu kommen, dass der Verwaltungsdienst in das falsche Netzwerk gelangt. Stellen Sie zunächst die entsprechende Beziehung auf dem vom Produktionsnetzwerk getrennten Prototyp her.
translation_key: nanopi-lan-port-physical-map
slug: nanopi-lan-port-physical-map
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

Insbesondere bei Firmware- oder Platinenwechseln kann es erfahrungsgemäß bei der Verwendung von eth0 als WAN dazu kommen, dass der Verwaltungsdienst in das falsche Netzwerk gelangt. Stellen Sie zunächst die entsprechende Beziehung auf dem vom Produktionsnetzwerk getrennten Prototyp her.

## Schließen Sie jeweils nur einen Draht an

Greifen Sie auf die lokale Konsole zu, führen Sie ip monitor link aus und fügen Sie dann die Testleitungen nacheinander in die physischen Ports ein, um zu beobachten, welche Trägerstatusänderungen die Schnittstelle hat. Lesen Sie MAC synchron mit der ausgehandelten Rate. Wenn Switching-Chips oder DSA verwendet werden, notieren Sie die Beziehung zwischen dem Benutzerport und der Bridge, um zu vermeiden, dass die Bridge als physischer Socket behandelt wird.

## Entscheiden Sie sich für die Rolle

Markieren Sie die sichtbaren Positionen wie „nach Stromanschluss“ und „nach USB“ in der Abbildung sowie den aktuellen Namen der Firmware-Schnittstelle. Ordnen Sie je nach Projekt ein externes Netzwerk, ein internes Netzwerk und ein Wartungsnetzwerk zu und verwenden Sie eine Testmaschine, um die Adresserfassung, das Routing und den Verwaltungszugriffsumfang zu überprüfen.

## Nach dem Firmware-Upgrade einmal wiederholen

Speichern Sie Platinennummer, Gehäuseversion, Firmware-Version und Anschlussfotos. Wenn sich die Benennung nach dem Upgrade ändert, aktualisieren Sie die Konfiguration entsprechend den tatsächlichen Link-Messergebnissen. Dieses Portdiagramm kann auch direkt als Leitfaden für den Austausch der Verkabelung und die Wartung von Gateways ohne Displays verwendet werden.

## Beobachten Sie die Plug-In-Korrespondenzbeziehung in der lokalen Konsole

~~~sh
ip -br link
ip monitor link
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R6S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [iproute2-Linkverwaltungshandbuch](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-link.8.in)

## Verwandte Fragen

- [NanoPi R6S oder ArmSoM Sige7 als Gateway: Wann lohnt ein dritter Ethernet-Port?](/de/articles/friendlyelec-r6s-sige7-network-roles/)
- [Tagged, Untagged und PVID zwischen FriendlyWrt und einem Switch konfigurieren](/de/articles/friendlywrt-vlan-tagged-untagged-port/)
