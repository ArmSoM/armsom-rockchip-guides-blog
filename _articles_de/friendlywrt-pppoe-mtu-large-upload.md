---
title: 'PPPoE-Uploads auf NanoPi stocken trotz funktionierender Websites: MTU prüfen'
description: Einige Websites oder das Hochladen großer Dateien schlagen fehl, was manchmal auf Pfad-MTU, Fragmentierung oder das Versäumnis zurückzuführen ist, notwendige Kontrollmeldungen zurückzugeben, aber die Ursache kann nicht allein anhand der Symptome ermittelt werden.
excerpt: Einige Websites oder das Hochladen großer Dateien schlagen fehl, was manchmal auf Pfad-MTU, Fragmentierung oder das Versäumnis zurückzuführen ist, notwendige Kontrollmeldungen zurückzugeben, aber die Ursache kann nicht allein anhand der Symptome ermittelt werden. Vergleichen Sie zunächst die Ergebnisse kleiner Anfragen, großer Anfragen und derselben Datei, die von einem anderen Netzwerk über den von Ihnen verwalteten Link hochgeladen wurde.
translation_key: friendlywrt-pppoe-mtu-large-upload
slug: friendlywrt-pppoe-mtu-large-upload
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

Vergleichen Sie zunächst die Ergebnisse kleiner Anfragen, großer Anfragen und derselben Datei, die von einem anderen Netzwerk über den von Ihnen verwalteten Link hochgeladen wurde.

## Berechnen Sie, woher die gemeinsame 1492 kommt

In einer üblichen 1500-Byte-Ethernet-Nutzlast belegen der PPPoE-Header und die PPP-Protokollfelder zusammen oft 8 Bytes, sodass eine gemeinsame MTU von 1492 für IP verbleibt. Ob eine größere Last verwendet werden kann, hängt davon ab, ob die gesamte Verbindung diese tragen kann. Gehen Sie nicht davon aus, dass eine einzelne Zahl eine geeignete Lösung für eine beliebige Leitung darstellt.

## Von der Konfiguration zum Geschäft

Überprüfen Sie die tatsächliche MTU, den WAN-Verbindungsmodus und die Betreiberanforderungen der PPP-Schnittstelle. Verwenden Sie die für das aktuelle Protokoll geeignete Pfad-MTU-Diagnose auf Ihren eigenen Testendpunkten, um die Leistung von Daten unterschiedlicher Größe aufzuzeichnen. Wenn das Ziel nicht auf ICMP reagiert, beweist ein einzelner Testfehler nicht direkt, dass ein Problem mit der MTU vorliegt.

## Zwei-Wege-Retest nach Änderung

Speichern Sie den ursprünglichen Wert und ändern Sie jeweils nur ein Element. Testen Sie Upload, Download, IPv4 und tatsächlich aktiviertes IPv6 separat und überprüfen Sie dann andere Websites und Dienste. Wenn der Fehler nur einen Dienst betrifft, sollten andere Erklärungen wie Anwendungs-Timeout, Proxy- oder Servereinschränkungen vorbehalten bleiben.

## Die Länge zweier Elemente, die leicht verwechselt werden können

| Objekt | Typische Werte | Prämisse |
| --- | --- | --- |
| Gemeinsame Ethernet-IP-Nutzlast | 1500 Bytes | Links auf dem Weg werden gemäß dieser MTU konfiguriert |
| Gemeinsame IP-MTU von PPPoE | 1492 Bytes | Untere Belastungsobergrenze 1500 und Verwendung einer typischen Verpackung |

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [IETF PPPoE-Protokollbeschreibung RFC 2516](https://datatracker.ietf.org/doc/html/rfc2516)
- [OpenWrt WAN-Protokoll und Schnittstellenoptionen](https://openwrt.org/docs/guide-user/network/wan/wan_interface_protocols)
- [PPP-Protokollskript von OpenWrt](https://github.com/openwrt/openwrt/blob/main/package/network/services/ppp/files/ppp.sh)

## Verwandte Fragen

- [Warum SQM unter FriendlyWrt Gespräche trotz geringerem Spitzendurchsatz stabilisieren kann](/de/articles/friendlywrt-sqm-loaded-latency/)
- [Dual-WAN-Failover auf NanoPi: Was nach dem Kabelziehtest noch zu prüfen ist](/de/articles/nanopi-dual-wan-upstream-health/)
