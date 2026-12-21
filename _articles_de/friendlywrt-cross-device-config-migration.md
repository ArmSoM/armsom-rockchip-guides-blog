---
title: FriendlyWrt-Konfiguration vom NanoPi auf ein neues Gateway übertragen
description: Das Wiederherstellen eines alten FriendlyWrt-Backups auf einem anderen Gateway ist einfach und mit den alten Portnamen und Board-Parametern möglich.
excerpt: Das Wiederherstellen eines alten FriendlyWrt-Backups auf einem anderen Gateway ist einfach und mit den alten Portnamen und Board-Parametern möglich. Behalten Sie vor der Migration die verfügbaren Wiederherstellungspunkte des ursprünglichen Geräts bei, teilen Sie dann die Konfiguration in Geschäftsrichtlinien, Schnittstellenbindungen und Geräteidentitäten auf und übertragen Sie diese nacheinander auf das neue System.
translation_key: friendlywrt-cross-device-config-migration
slug: friendlywrt-cross-device-config-migration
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

Behalten Sie vor der Migration die verfügbaren Wiederherstellungspunkte des ursprünglichen Geräts bei, teilen Sie dann die Konfiguration in Geschäftsrichtlinien, Schnittstellenbindungen und Geräteidentitäten auf und übertragen Sie diese nacheinander auf das neue System.

## Übersetzen Sie Richtlinien in Netzwerkbeziehungen

Beispielsweise ist „das Gastnetzwerk kann auf das Internet zugreifen, aber nicht auf das Büronetzwerk zugreifen“ eine Absicht, die migriert werden kann. Zu welchem ​​physischen Port eine bestimmte Eth-Nummer gehört, muss auf dem neuen Board bestätigt werden. Zeichnen Sie zunächst den Netzwerkbereich und die Flussrichtung und ordnen Sie dann den Adresspool, den DNS- und den Firewall-Bereich der neuen Schnittstelle zu.

## Übung im isolierten Netzwerk

Verbinden Sie den Backup-Computer separat mit dem neuen Gerät, konfigurieren Sie ihn zunächst für die lokale Verwaltung und überprüfen Sie dann, ob ein LAN-Client die Adresse erhält und auf die erforderlichen Dienste zugreift. Wenn die ursprüngliche Konfiguration private VPN-Schlüssel oder administrative Anmeldeinformationen umfasst, stellen Sie sie aus kontrollierten Sicherungen wieder her und beschränken Sie den Zugriff, ohne sie in öffentliche Übergabedateien zu mischen.

## Reserveschaltpunkte, die zurückgezogen werden können

Markieren Sie vor der offiziellen Umstellung das ursprüngliche Gateway-Kabel und notieren Sie das Netzwerksegment, die Adressmiete und den Diensteingang. Testen Sie den zugelassenen und blockierten Zugriff aus jedem Geschäftsbereich nach der Migration und stellen Sie sicher, dass Administratoren weiterhin Zugriff auf die Wiederherstellung vor Ort haben.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [FriendlyWrt-Erstellung und Veröffentlichung von FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt-Sicherung und -Wiederherstellung](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [OpenWrt sysupgrade und Backup-Implementierung](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## Verwandte Fragen

- [DHCP auf einem FriendlyELEC-Gateway getrennt vom Büronetz testen](/de/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [Ein FriendlyWrt-Gateway auf Ersatzhardware wiederherstellen: Was ins Backup gehört](/de/articles/nanopi-friendlywrt-restore-cold-spare/)
