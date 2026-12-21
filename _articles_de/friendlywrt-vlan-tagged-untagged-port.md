---
title: Tagged, Untagged und PVID zwischen FriendlyWrt und einem Switch konfigurieren
description: Wenn Sie ein NanoPi-Gastnetzwerk bereitstellen, fragen Sie zunächst, ob das über ein Kabel verbundene Gerät ein VLAN-Tag sendet.
excerpt: Wenn Sie ein NanoPi-Gastnetzwerk bereitstellen, fragen Sie zunächst, ob das über ein Kabel verbundene Gerät ein VLAN-Tag sendet. Gewöhnliche Terminals stellen normalerweise eine Verbindung zu einem Standardnetzwerk her. Eine einzelne Leitung zwischen einem Gateway und einem verwalteten Switch kann mehrere VLANs übertragen. Das tatsächliche Menü hängt von der Zielversion und Hardware von FriendlyWrt ab.
translation_key: friendlywrt-vlan-tagged-untagged-port
slug: friendlywrt-vlan-tagged-untagged-port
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

Gewöhnliche Terminals stellen normalerweise eine Verbindung zu einem Standardnetzwerk her. Eine einzelne Leitung zwischen einem Gateway und einem verwalteten Switch kann mehrere VLANs übertragen. Das tatsächliche Menü hängt von der Zielversion und Hardware von FriendlyWrt ab.

## Zeichnen Sie ein Beispiel mit zwei VLANs

Gehen Sie davon aus, dass das Büronetzwerk 10 und das Gastnetzwerk 20 verwendet. Der Port, der nur eine Verbindung zu normalen Gastcomputern herstellt, kann so gestaltet werden, dass der ausgehende Datenverkehr unbeschriftet ist und der unbeschriftete Datenverkehr am eingehenden Ende in 20 klassifiziert wird. Wenn die mit dem Switch der oberen Ebene verbundene Verbindung zustimmt, die Bezeichnungen 10 und 20 zu tragen, müssen beide Enden gemäß derselben Vereinbarung konfiguriert werden.

## Überprüfen Sie die zweite Schicht bzw. die dritte Schicht

Greifen Sie über den Testport auf den Client zu, beobachten Sie zunächst, ob das erwartete DHCP-Netzwerksegment erhalten wird, und überprüfen Sie dann das erreichbare Gateway und die zulässigen Dienste. Eine erfolgreiche Adresserfassung beweist nur, dass der Broadcast-Pfad teilweise frei ist, und die Zugriffsrichtlinie zwischen den beiden Netzwerken muss noch in der Firewall überprüft werden.

## Zugang zum Schutzmanagement

Versuchen Sie es zunächst, wenn ein Backup-Gerät oder eine unabhängige Konsole vorhanden ist, und behalten Sie einen Wartungspfad bei, von dem bekannt ist, dass er verfügbar ist. Notieren Sie sich die eingehende PVID, die ausgehende Bezeichnung und die Portkonfiguration der oberen Ebene jedes physischen Ports, um eine vollständige Neuerstellung zu erleichtern, wenn der Switch ersetzt wird.

## Beispiel für die Konfiguration von Uplink und Zugangsport

| Portrolle | Eingehend | Ausgehend |
| --- | --- | --- |
| Zugangsport zum Besucherterminal | Frames ohne Tags gehören zu VLAN 20 | Senden Sie ungetaggte Frames an das Terminal |
| Management-Switch-Uplink | Die Parteien einigten sich darauf, 10 und 20 zuzulassen | Beide Enden übertragen dasselbe getaggte VLAN |
| Wartungskanal | Durch unabhängiges Design | Zuerst überprüfen und dann andere Ports ändern |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [OpenWrt DSA- und VLAN-Konfiguration](https://openwrt.org/docs/guide-user/network/dsa/dsa-mini-tutorial)
- [FriendlyWrt-Erstellung und Veröffentlichung von FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [Beispiel für die DSA-Konfiguration des Linux-Kernels](https://docs.kernel.org/networking/dsa/configuration.html)

## Verwandte Fragen

- [DHCP auf einem FriendlyELEC-Gateway getrennt vom Büronetz testen](/de/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [NanoPi mit mehreren Ports antwortet auf Verwaltungsanfragen über die falsche Schnittstelle](/de/articles/nanopi-policy-route-management-return/)
