---
title: DHCP auf einem FriendlyELEC-Gateway getrennt vom Büronetz testen
description: Ein vorkonfiguriertes Test-Gateway kann nach dem Booten aktiv Adressen vergeben.
excerpt: Ein vorkonfiguriertes Test-Gateway kann nach dem Booten aktiv Adressen vergeben. Um das DHCP von FriendlyWrt/OpenWrt für NanoPi oder ArmSoM zu überprüfen, verwenden Sie zunächst einen unabhängigen Switch oder einen direkt angeschlossenen Test-Laptop, um ein isoliertes Netzwerksegment aufzubauen, damit das Experiment das normale Gateway und die Druckgeräte im Büro nicht beeinträchtigt.
translation_key: friendlywrt-dhcp-second-router-isolated-test
slug: friendlywrt-dhcp-second-router-isolated-test
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Um das DHCP von FriendlyWrt/OpenWrt für NanoPi oder ArmSoM zu überprüfen, verwenden Sie zunächst einen unabhängigen Switch oder einen direkt angeschlossenen Test-Laptop, um ein isoliertes Netzwerksegment aufzubauen, damit das Experiment das normale Gateway und die Druckgeräte im Büro nicht beeinträchtigt.

## Mietverträge eines Kunden beobachten

Notieren Sie die vom Client erhaltene Adresse, Maske, Standard-Gateway, DNS und Lease-Zeitraum und überprüfen Sie die entsprechende Lease auf der Gateway-Seite. Die Möglichkeit, die Verwaltungsseite zu öffnen, bedeutet nur, dass sie lokal erreichbar ist, beweist jedoch nicht, dass der Standard-Exit oder die DNS-Konfiguration korrekt sind. Schließen Sie beim Testen von DHCP andere Internetverbindungen auf dem Client, um Pfadverwechslungen zu vermeiden.

## Bestätigen Sie die Uplink- und Downlink-Grenzen

Bevor Sie den Uplink mit dem angegebenen Port verbinden, überprüfen Sie den Bereich, zu dem die Schnittstelle gehört, und die DHCP-Dienstbindung. Wenn das Dual-Netzwerk-Port-Gerät verkehrt herum eingesteckt wird, erhält das Testende möglicherweise nicht die erwartete Adresse und im vorhandenen Netzwerk werden möglicherweise auch redundante Broadcasts angezeigt. Verwenden Sie zunächst das Diagramm des physischen Ports und eine einzelne Testleitung, um die Identität zu überprüfen.

## Führen Sie nach dem Wechsel eine Stichprobe des Mietvertrags durch

Wählen Sie im kontrollierten Online-Fenster ein normales Terminal aus, um die Adresse erneut zu erhalten, und überprüfen Sie den Aussteller und den erwarteten Dienst. Behalten Sie den ursprünglichen Konfigurations-Snapshot und die Rollback-Schritte bei und wissen Sie nur, welche Seite wiederhergestellt werden muss, wenn die Konfiguration geändert wird.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [OpenWrt DHCP- und DNS-Konfiguration](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [FriendlyWrt-Erstellung und Veröffentlichung von FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt-Standard-DHCP-Konfiguration](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## Verwandte Fragen

- [FriendlyWrt-Konfiguration vom NanoPi auf ein neues Gateway übertragen](/de/articles/friendlywrt-cross-device-config-migration/)
- [FriendlyWrt löst den lokalen NAS-Namen zur öffentlichen Adresse auf: DNS prüfen](/de/articles/friendlywrt-local-dns-split-horizon/)
