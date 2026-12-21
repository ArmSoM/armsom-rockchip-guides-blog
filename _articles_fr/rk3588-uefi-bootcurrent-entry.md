---
title: Quelle entrée UEFI a démarré le RK3588 ? Relier BootCurrent à la partition EFI
description: Identifier l’entrée choisie, la partition GPT et le chemin du chargeur depuis Linux.
excerpt: Identifier l’entrée choisie, la partition GPT et le chemin du chargeur depuis Linux.
translation_key: rk3588-uefi-bootcurrent-entry
slug: rk3588-uefi-bootcurrent-entry
lang: fr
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
social_image_alt: De l’entrée BootCurrent à la partition EFI via son identifiant GPT
---

Avec un eMMC et un NVMe installés, un démarrage réussi ne révèle pas à lui seul l’entrée utilisée. Lire les variables du micrologiciel puis rechercher la partition. Le système de fichiers racine est une observation distincte.

## Lire le choix de ce démarrage

Vérifier la présence de /sys/firmware/efi puis lancer efibootmgr -v. BootCurrent désigne l’entrée choisie, BootOrder l’ordre habituel. BootNext demande un choix ponctuel et peut déjà avoir été effacé.

```bash
test -d /sys/firmware/efi && efibootmgr -v
lsblk -o NAME,PARTUUID,FSTYPE,MOUNTPOINTS
```

![De l’entrée BootCurrent à la partition EFI via son identifiant GPT](/assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp)

## Retrouver la partition

Si BootCurrent vaut 0004 et BootOrder vaut 0001,0004, examiner Boot0004. Dans un chemin HD(...,GPT,...)/File(...), comparer l’identifiant GPT au PARTUUID de lsblk. Relever le nom du chargeur. L’UUID du système de fichiers identifie autre chose.

Deux disques clonés depuis la même image peuvent avoir des PARTUUID identiques. Comparer le chemin du contrôleur, l’emplacement physique et le numéro de série, puis signaler le doublon.

## Consigner les limites du constat

Garder l’heure, le numéro d’entrée, la partition et le chemin EFI. Un chemin propre au fabricant peut être impossible à associer à un disque. Cette vérification seule ne situe ni les premiers étages du micrologiciel ni la racine finalement montée.

## Références techniques et lectures complémentaires

- [efibootmgr · UEFI Boot Manager](https://github.com/rhboot/efibootmgr)
- [Guide du développeur de Rockchip UEFI](/fr/articles/207-rockchip-uefi/)
