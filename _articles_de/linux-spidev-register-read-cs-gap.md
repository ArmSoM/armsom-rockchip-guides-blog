---
title: Linux SPI liest 0xFF statt der Chip-ID. Wann steigt CS an?
description: Ein Sensor am Sige7 empfängt den richtigen Befehl, liefert aber nur Einsen. Eine feste Kennung hilft, den Ablauf und den Abtastzeitpunkt getrennt zu prüfen.
excerpt: Ein Sensor am Sige7 empfängt den richtigen Befehl, liefert aber nur Einsen. Eine feste Kennung hilft, den Ablauf und den Abtastzeitpunkt getrennt zu prüfen.
translation_key: linux-spidev-register-read-cs-gap
slug: linux-spidev-register-read-cs-gap
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
- CM5
tags:
- SPI
- spidev
- CS
image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image_alt: CS bleibt beim Übergang zwischen Befehl und Antwort aktiv.
---

## Den Sollverlauf skizzieren

Im Beispiel bleibt CS aktiv niedrig. Auf ein Befehlsbyte folgt ohne Leertakte ein Antwortbyte. CS, SCLK, MOSI und MISO aufzeichnen und auf die fallende CS-Flanke triggern. Alle 16 Takte gehören in eine einzige Low-Phase. Opcode, Betriebsart und Wartezyklen stehen im Sensordatenblatt.

## Zwei Transfers zusammenfassen

Linux spidev gibt CS zwischen `write()` und `read()` frei. Manche Sensoren verwerfen dann den Befehl. Die Funktion setzt einen offenen Deskriptor mit passendem Takt, Modus und acht Bit Wortbreite voraus. `SPI_IOC_MESSAGE(2)` bündelt beide Transfers, `cs_change` bleibt null.

```c
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <sys/ioctl.h>

int read_id(int fd, uint8_t cmd, uint8_t *id)
{
    struct spi_ioc_transfer x[2] = {0};
    x[0].tx_buf = (uintptr_t)&cmd;
    x[0].len = 1;
    x[1].rx_buf = (uintptr_t)id;
    x[1].len = 1;
    int n = ioctl(fd, SPI_IOC_MESSAGE(2), x);
    return n == 2 ? 0 : -1;
}
```

![CS bleibt beim Übergang zwischen Befehl und Antwort aktiv.](/assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp)

*CS bleibt beim Übergang zwischen Befehl und Antwort aktiv.*

## Takte acht und neun vergleichen

Bei gleicher Frequenz erneut messen. Verschwindet der kurze High-Pegel und stimmt die ID, die Aufzeichnung als Referenz sichern. Bleibt MISO hoch, Versorgung, Chipauswahl und Lesebit prüfen. Hilft nur ein langsamerer Takt, den Abstand zwischen stabilen Daten und Abtastflanke messen.

Für acht zusätzliche Leertakte einen Transfer mit dem vorgeschriebenen Füllbyte einfügen und `SPI_IOC_MESSAGE(3)` verwenden. Unter aktivem CS ergeben sich 24 Takte. Die Rückgabe auf drei Bytes prüfen.

**Bestätigt der Rückgabewert zwei die ID?**

Er zählt die übertragenen Bytes. Die festen Kennungsbits mit dem Datenblatt vergleichen und variable Revisionsbits ausmaskieren.

## Quellen und weiterführende Artikel

- Rockchip · Linux SPI V3.8.0 · RK-KF-YF-020 · S. 6, 9–10, 18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [Rockchip Linux SPI: Master/Slave, Treiber und Leistung](/de/articles/144-rockchip-linux-spi/)
- [Linux · SPI userspace API](https://docs.kernel.org/spi/spidev.html)
