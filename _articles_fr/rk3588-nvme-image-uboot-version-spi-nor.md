---
title: RK3588 démarre sur le nouveau NVMe mais affiche encore l’ancien U-Boot
description: Sur une Sige7, Linux peut changer sans modifier la première ligne de la console. Identifiez séparément le chargeur, le noyau et la racine du système.
excerpt: Sur une Sige7, Linux peut changer sans modifier la première ligne de la console. Identifiez séparément le chargeur, le noyau et la racine du système.
translation_key: rk3588-nvme-image-uboot-version-spi-nor
slug: rk3588-nvme-image-uboot-version-spi-nor
lang: fr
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
social_image_alt: La console identifie le chargeur et la table de montage localise la racine active.
---

## Enregistrer la console dès la mise sous tension

Dans le montage RK3588 avec amorçage sur SPI NOR et système sur NVMe, la BootROM lit le premier étage en NOR. U-Boot initialise ensuite PCIe et recherche le SSD. Vérifiez ce montage sur votre Sige7. Relevez les versions de SPL et U-Boot, l’entrée choisie et la provenance du noyau.

## Retrouver la partition racine

Les commandes suivantes lisent uniquement l’état courant. Rapprochez la source de la racine et l’UUID de partition des paramètres de démarrage. Pour un montage overlay ou un volume mappé, remontez au périphérique sous-jacent. La version du noyau seule ne localise pas le chargeur.

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,TYPE,PARTUUID,UUID,MOUNTPOINT
cat /proc/cmdline
cat /proc/mtd
```

![La console identifie le chargeur et la table de montage localise la racine active.](/assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp)

*La console identifie le chargeur et la table de montage localise la racine active.*

## Comparer avec le contenu de la mise à jour

Si seule la racine devait changer, les deux messages peuvent rester identiques. Si la détection NVMe échoue dès U-Boot, examinez sa prise en charge de PCIe et son arbre de périphériques intégré avant de réécrire Linux.

Si le noyau vient de l’eMMC et que le PARTUUID de la racine pointe vers le NVMe, changer le noyau sur le SSD sera sans effet. Consignez les deux emplacements.

**L’absence de `/proc/mtd` exclut-elle la NOR ?**

Non. Consultez le schéma, la configuration MTD et les traces SPI NOR. Vérifiez les moyens de récupération et la sauvegarde de la carte avant de modifier le chargeur.

## Documentation et articles associés

- Rockchip · Dual Storage V1.4.0 · RK-KF-YF-461 · p. 3, 5, 10–11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [Guide complet de stockage double de la puce de roche: NOR + EMMC/NVMe, PCIe EP, Emballage et OTA](/fr/articles/102-rockchip-dual-storage/)
- [Linux · findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html)
