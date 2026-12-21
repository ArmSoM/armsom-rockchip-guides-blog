---
title: Welcher UEFI-Eintrag hat den RK3588 gestartet? BootCurrent bis zur Partition verfolgen
description: Startvariable, GPT-Partitionskennung und Pfad des EFI-Laders unter Linux zuordnen.
excerpt: Startvariable, GPT-Partitionskennung und Pfad des EFI-Laders unter Linux zuordnen.
translation_key: rk3588-uefi-bootcurrent-entry
slug: rk3588-uefi-bootcurrent-entry
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- RK3588
- UEFI
- GPT
image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp
social_image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry-share.webp
social_image_alt: Vom gewählten BootCurrent-Eintrag zur GPT-Kennung der EFI-Partition
---

Sind eMMC und NVMe angeschlossen, verrät ein erfolgreicher Start den gewählten Eintrag kaum. Zuerst die Firmwarevariablen lesen, danach die Partition zuordnen. Das eingehängte Wurzeldateisystem separat erfassen.

## Den gewählten Eintrag lesen

Existiert /sys/firmware/efi, liefert efibootmgr -v die Variablen. BootCurrent nennt die aktuelle Auswahl, BootOrder die normale Reihenfolge. BootNext gilt einmalig und kann nach dem Start schon gelöscht sein.

```bash
test -d /sys/firmware/efi && efibootmgr -v
lsblk -o NAME,PARTUUID,FSTYPE,MOUNTPOINTS
```

![Vom gewählten BootCurrent-Eintrag zur GPT-Kennung der EFI-Partition](/assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp)

## Die Partition bestimmen

Bei BootCurrent 0004 und BootOrder 0001,0004 den Eintrag Boot0004 ansehen. Für HD(...,GPT,...)/File(...) die GPT-Kennung mit PARTUUID aus lsblk vergleichen. Den Loaderpfad notieren. Die Dateisystem-UUID ist eine andere Kennung.

Datenträger aus demselben Komplettimage können identische PARTUUIDs tragen. Zur Unterscheidung Controllerpfad, Steckplatz und Seriennummer vergleichen und die doppelte Kennung dokumentieren.

## Den Befund eingrenzen

Uhrzeit, Eintrag, Partition und Loaderpfad sichern. Herstellerspezifische Pfade lassen sich eventuell keiner Partition zuordnen. Die Partition mit dem EFI-Lader belegt weder den Speicherort früher Firmwarestufen noch das spätere Wurzeldateisystem.

## Technische Quellen und weiterführende Lektüre

- [efibootmgr · UEFI Boot Manager](https://github.com/rhboot/efibootmgr)
- [Rockchip UEFI: Entwicklerhandbuch](/de/articles/207-rockchip-uefi/)
