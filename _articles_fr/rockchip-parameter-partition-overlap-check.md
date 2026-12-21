---
title: Agrandir une partition Rockchip et détecter un chevauchement de 2 Mio dans parameter.txt
description: Sur une image CM5, boot doit passer de 4 à 6 Mio. Calculez où se logent ces deux mébioctets avant de produire l’image.
excerpt: Sur une image CM5, boot doit passer de 4 à 6 Mio. Calculez où se logent ces deux mébioctets avant de produire l’image.
translation_key: rockchip-parameter-partition-overlap-check
slug: rockchip-parameter-partition-overlap-check
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- GPT
- parameter.txt
- eMMC
image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image_alt: À partir de 20 Mio, l’extension empiète de 2 Mio sur la partition suivante.
---

## Lire les deux côtés du signe @

Dans 0x2000@0x8000(boot), la longueur précède le début. Chaque secteur vaut ici 512 octets. La partition commence à 16 Mio et finit juste avant 20 Mio. Supposons que la suivante commence à 0xA000 et dépasse la nouvelle limite.

## Exclure la borne supérieure

Avec une longueur de 0x3000 secteurs, la borne exclusive passe à 0xB000. Le dernier secteur occupé est 0xAFFF. Le recouvrement de 0xA000 à 0xAFFF inclus vaut 4 096 secteurs. Ce calcul vérifie une limite sans écrire sur le support.

```python
size, start, next_start = 0x3000, 0x8000, 0xA000
end = start + size
overlap = max(0, end - next_start)
print(hex(end), overlap * 512 // (1024**2))
# 0xb000 2
```

![À partir de 20 Mio, l’extension empiète de 2 Mio sur la partition suivante.](/assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp)

*À partir de 20 Mio, l’extension empiète de 2 Mio sur la partition suivante.*

## Contrôler l’image finale

Comparez noms, débuts et tailles dans la GPT. Sur la carte, consultez `lsblk -b -o NAME,START,SIZE,PARTLABEL` et vérifiez les unités de chaque colonne. Examinez décalages, alignement, capacité et procédure de mise à jour. Conservez une sauvegarde et une image de secours.

Pour tester la limite, fixez `next_start` à 0xB000 dans le calcul. Le chevauchement doit être nul. Vérifiez encore la migration des données et l’espace en fin de disque.

**Faut-il multiplier toutes les adresses par 512 ?**

Uniquement les champs définis ainsi. Certains anciens formats ajoutent un décalage et certains outils affichent des octets. Ne programmez pas ces adresses d’exemple.

## Documentation et articles associés

- Rockchip · Partition Layout V1.5.1 · RK-SM-YF-015 · p. 7–8
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [Partitions de puces de roche: Paramètre complet, GPT, CMDLINE et Flash-Address Guide](/fr/articles/146-rockchip-partition/)
- [Linux · lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html)
