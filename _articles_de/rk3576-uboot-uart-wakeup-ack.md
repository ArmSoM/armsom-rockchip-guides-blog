---
title: RK3576 antwortet nach dem Abschalten per UART, startet aber nicht
description: Klären Sie bei Sige5 und CM5 zunächst, wer die Daten empfängt. Die MCU kann eine Statusabfrage beantworten, während die Haupt-CPU weiter schläft.
excerpt: Klären Sie bei Sige5 und CM5 zunächst, wer die Daten empfängt. Die MCU kann eine Statusabfrage beantworten, während die Haupt-CPU weiter schläft.
translation_key: rk3576-uboot-uart-wakeup-ack
slug: rk3576-uboot-uart-wakeup-ack
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: linux
products:
- Sige5
- CM5
tags:
- RK3576
- U-Boot
- UART
image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image_alt: Empfang, Antwort und Start lassen sich einzeln prüfen.
---

## Den Wartezustand bestimmen

Zeichnen Sie einen Kaltstart auf. Trennen Sie vollständige Abschaltung, Warten in U-Boot und Linux-Suspend. Das RK3576-Beispiel für Linux 6.1 oder Android 14 setzt passende Änderungen an MCU-Firmware, BL31 und U-Boot voraus. Prüfen Sie BSP-Zweig und Patchstand.

## Versorgung des Empfängers prüfen

Verfolgen Sie die ausgewählten UART0- oder UART1-Pins bis zum Stecker. Bleibt die IO-Domäne im Wartezustand versorgt? Die Referenz hält PMUIO für GPIO0 aktiv. Prüfen Sie auch `SYS_SRAM` an `VDD_LOGIC_S0` und den 24-MHz-Takt zu `OSC_1V8`. Die laufende Konsole belegt nur den Normalbetrieb.

```bash
grep -nEi 'MCU Version|cmdsize|acksize|wakeup\?|mmc' boot-uart.log
```

```text
index:0   cmdsize:10   acksize:8    wakeup? no
index:1   cmdsize:8    acksize:10   wakeup? yes
```

![Empfang, Antwort und Start lassen sich einzeln prüfen.](/assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp)

*Empfang, Antwort und Start lassen sich einzeln prüfen.*

## Zwei Befehle vergleichen

Senden Sie am selben Port mit gleicher Baudrate eine definierte Statusabfrage und danach den Weckbefehl. Ordnen Sie `cmdsize`, `acksize` und `wakeup?` dem jeweiligen Index zu. Eine Antwort bei no zeigt die getrennten Einstellungen. Prüfen Sie beim Weckbefehl die Regel mit yes und das folgende Bootprotokoll.

Die zweite Regel erwartet acht Bytes. Ergänzt das Terminal acht ASCII-Zeichen um CR und LF, sendet es zehn Bytes. Prüfen Sie das Ende in Hexadezimaldarstellung. Die Tabelle beim Start belegt die Konfiguration. Prüfen Sie den tatsächlichen Empfang anhand der Antwort und weiterer Meldungen.

**Die Regel greift, aber eMMC hängt?**

Sichern Sie den ersten Lesefehler. Prüfen Sie die Versorgung des Speichers beim Aufwachen und `RKPM_SLP_FROM_UBOOT` für den gewählten Modus.

## Quellen und weiterführende Artikel

- Rockchip Developer Guide U-Boot Wakeup V1.0.3 · RK-KF-YF-E07 · S. 2–5, 10–11, 16–17
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [RK3576: System-Suspend, Leistungsmodi, DTS und Aufwecken](/de/articles/153-rockchip-rk3576-suspend/)
