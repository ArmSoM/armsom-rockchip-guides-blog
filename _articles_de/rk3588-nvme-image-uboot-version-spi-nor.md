---
title: RK3588 startet das neue NVMe-System mit der alten U-Boot-Version
description: Nach einem Linux-Update auf dem Sige7 kann die erste Konsolenmeldung unverändert bleiben. Prüfen Sie die Herkunft von Bootloader, Kernel und Root-Dateisystem getrennt.
excerpt: Nach einem Linux-Update auf dem Sige7 kann die erste Konsolenmeldung unverändert bleiben. Prüfen Sie die Herkunft von Bootloader, Kernel und Root-Dateisystem getrennt.
translation_key: rk3588-nvme-image-uboot-version-spi-nor
slug: rk3588-nvme-image-uboot-version-spi-nor
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NVMe
- SPI NOR
- U-Boot
image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image_alt: Die Konsole zeigt den Bootloader, die Mount-Tabelle das aktive Root-Dateisystem.
---

## Konsole ab dem Einschalten aufzeichnen

Beim RK3588 mit SPI NOR als Startmedium und NVMe als Systemlaufwerk liest die BootROM die erste Stufe aus dem NOR. Erst U-Boot richtet PCIe ein und sucht die SSD. Prüfen Sie diesen Aufbau am eigenen Sige7. Notieren Sie SPL- und U-Boot-Version, Starteintrag und Ladeort des Kernels.

## Root-Dateisystem zuordnen

Die Befehle lesen nur den Zustand aus. Vergleichen Sie die Quelle des Root-Dateisystems und die Partitions-UUID mit den Startparametern. Verfolgen Sie bei Overlay- oder Mapper-Geräten die darunterliegenden Laufwerke. Die Kernelversion allein verrät das Startmedium des Bootloaders nicht.

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,TYPE,PARTUUID,UUID,MOUNTPOINT
cat /proc/cmdline
cat /proc/mtd
```

![Die Konsole zeigt den Bootloader, die Mount-Tabelle das aktive Root-Dateisystem.](/assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp)

*Die Konsole zeigt den Bootloader, die Mount-Tabelle das aktive Root-Dateisystem.*

## Lieferumfang prüfen

War nur das Root-Dateisystem Bestandteil des Updates, dürfen beide Versionsmeldungen gleich bleiben. Stockt bereits die NVMe-Erkennung, prüfen Sie die PCIe-Unterstützung und den eingebetteten Gerätebaum von U-Boot. Erneutes Schreiben des Linux-Images hilft hier selten.

Lädt das System den Kernel von eMMC und verweist die Root-PARTUUID auf NVMe, bleibt ein neuer Kernel auf der SSD wirkungslos. Dokumentieren Sie beide Orte im Updateplan.

**Schließt ein fehlendes `/proc/mtd` NOR aus?**

Nein. Prüfen Sie Schaltplan, MTD-Konfiguration und SPI-NOR-Meldungen. Sichern Sie vor einem Bootloader-Update den Wiederherstellungszugang und ein passendes Backup.

## Quellen und weiterführende Artikel

- Rockchip · Dual Storage V1.4.0 · RK-KF-YF-461 · S. 3, 5, 10–11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [Vollständiger Rockchip-Zweispeicherleitfaden: NOR + EMMC/NVMe, PCIe EP, Pakete und OTA](/de/articles/102-rockchip-dual-storage/)
- [Linux · findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html)
