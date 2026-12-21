---
title: 'FriendlyWrt löst den lokalen NAS-Namen zur öffentlichen Adresse auf: DNS prüfen'
description: Wenn das Büro auf das NAS zugreift, besteht die Hoffnung, dass interne Clients die Intranetadresse erhalten, während ausländische Clients weiterhin den öffentlichen Eingang nutzen.
excerpt: Wenn das Büro auf das NAS zugreift, besteht die Hoffnung, dass interne Clients die Intranetadresse erhalten, während ausländische Clients weiterhin den öffentlichen Eingang nutzen. Bestätigen Sie bei der Fehlerbehebung bei einem NanoPi- oder ArmSoM-Gateway zunächst, an wen der Client die Abfrage sendet, und überprüfen Sie dann die von diesem Resolver bereitgestellten Datensätze. Browser-Caching oder verschlüsseltes DNS können den tatsächlichen Pfad ändern.
translation_key: friendlywrt-local-dns-split-horizon
slug: friendlywrt-local-dns-split-horizon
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

Bestätigen Sie bei der Fehlerbehebung bei einem NanoPi- oder ArmSoM-Gateway zunächst, an wen der Client die Abfrage sendet, und überprüfen Sie dann die von diesem Resolver bereitgestellten Datensätze. Browser-Caching oder verschlüsseltes DNS können den tatsächlichen Pfad ändern.

## Fragen Sie jeweils zwei Parser

Unter Verwendung desselben vollständigen Domänennamens fragt der Testclient explizit den internen Netzwerk-DNS und den erwarteten externen Resolver ab und zeichnet A, AAAA und TTL auf. Wenn A auf das interne Netzwerk verwiesen hat, der Browser aber weiterhin auf extern umschaltet, überprüfen Sie AAAA, die DNS-Einstellungen des Browsers und den Cache. Routing-Pfade werden erst nach Auswahl der Adresse besprochen.

## Zertifikat und Dienstnamen prüfen

Selbst wenn der Dienst auf einer Intranetadresse ausgeführt wird, überprüft der Client TLS immer noch basierend auf dem Domänennamen, auf den zugegriffen wird. Behalten Sie einheitliche Hostnamen bei und konfigurieren Sie geeignete Zertifikate, um zu vermeiden, dass Bereitstellungsprobleme durch Deaktivieren der Überprüfung maskiert werden. Wenn Sie eine private Domäne verwenden, notieren Sie die interne Vertrauenskonfiguration und den Veröffentlichungsbereich.

## Lassen Sie jeweils einen Test für Remote und vor Ort

Greifen Sie über das interne Netzwerk bzw. über extern gesteuerte Verbindungen auf denselben Dienst zu und zeichnen Sie die Analyseergebnisse, die Verbindungszieladresse und die Dienstantwort auf. Wenn der DNS korrekt ist, die Verbindung jedoch fehlschlägt, überprüfen Sie die Firewall, die Abhöradresse und den Status des Speicherdienstes.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [OpenWrt DHCP- und DNS-Konfiguration](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [Samba-Konfigurationshandbuch](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [OpenWrt-Standard-DHCP-Konfiguration](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## Verwandte Fragen

- [DHCP auf einem FriendlyELEC-Gateway getrennt vom Büronetz testen](/de/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [NanoPi mit mehreren Ports antwortet auf Verwaltungsanfragen über die falsche Schnittstelle](/de/articles/nanopi-policy-route-management-return/)
