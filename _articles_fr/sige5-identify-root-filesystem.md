---
title: "Sur quel support Armbian fonctionne-t-il réellement sur l’ArmSoM Sige5 ?"
description: "Retrouver le système de fichiers racine sur microSD, eMMC ou NVMe et vérifier séparément si la carte démarre sans microSD."
excerpt: "Retrouver le système de fichiers racine sur microSD, eMMC ou NVMe et vérifier séparément si la carte démarre sans microSD."
translation_key: "sige5-identify-root-filesystem"
slug: "sige5-identify-root-filesystem"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: ["Sige5"]
tags: ["Armbian", "Sige5", "eMMC", "NVMe"]
image: "/assets/rk3576/sige5.webp"
social_image: "/assets/rk3576/sige5.webp"
social_image_alt: "Ordinateur monocarte ArmSoM Sige5"
---

Vous insérez une microSD fraîchement écrite dans le Sige5 et retrouvez vos anciennes applications au démarrage. Commencez par le périphérique monté sur `/`. La présence de la carte ou du SSD dans le gestionnaire de fichiers indique simplement que Linux le détecte.


![Ordinateur monocarte ArmSoM Sige5](/assets/rk3576/sige5.webp)

## Remonter de la racine au disque

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS,MODEL,UUID,PARTUUID
cat /proc/cmdline
```

Lisez la première sortie, puis retrouvez sa partition dans l’arborescence du deuxième outil. Si la racine est sur `/dev/nvme0n1p2`, elle se trouve sur ce disque NVMe. Pour `mmcblk0p2`, identifiez d’abord le périphérique nommé `mmcblk0` lors de ce démarrage. La numérotation dépend du noyau et de l’ordre de détection. En présence de LVM ou de chiffrement, suivez les correspondances jusqu’au support physique. Si vous lisez `overlay`, vérifiez si votre terminal se trouve dans un conteneur.

## Distinguer microSD et eMMC

```bash
for dev in /sys/block/mmcblk[0-9]*; do
  [ -r "$dev/device/type" ] || continue
  printf '%s  ' "${dev##*/}"
  cat "$dev/device/type"
done
```

Relevez `SD` ou `MMC`, puis comparez le nom, la capacité et l’équipement réel de la carte à la partition montée. Le clonage d’un disque entier peut dupliquer l’UUID du système de fichiers et le PARTUUID. Si la ligne de commande du noyau utilise cet identifiant, vérifiez quel périphérique a effectivement été monté.

## Vérifier le scénario qui vous intéresse

Pour savoir où une application écrit ses données, utilisez `findmnt -T /var/lib` avec son véritable répertoire. Pour qualifier le démarrage sans carte, gardez une carte de secours fonctionnelle, arrêtez proprement le système, retirez la microSD et démarrez à froid avec la même alimentation. Conservez le journal série et répétez les trois commandes. Une racine sur NVMe et un démarrage autonome demandent deux vérifications distinctes. [Guide matériel du Sige5](https://docs.armsom.org/armsom-sige5) · [Bien démarrer avec Armbian](https://docs.armbian.com/User-Guide_Getting-Started/)
