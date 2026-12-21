---
title: Quelle durée de vie reste-t-il à une eMMC ? Lire EXT_CSD et PRE_EOL_INFO
description: Consigner les deux plages d’usure et l’état des blocs de réserve sans les convertir en jours restants.
excerpt: Consigner les deux plages d’usure et l’état des blocs de réserve sans les convertir en jours restants.
translation_key: emmc-ext-csd-life-estimate-bands
slug: emmc-ext-csd-life-estimate-bands
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- eMMC
- EXT_CSD
- PRE_EOL_INFO
image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image_alt: Deux plages d’usure distinctes accompagnées de l’état des blocs de réserve de l’eMMC
---

## Identifier le composant

Repérer le disque avec lsblk puis vérifier type et CID dans sysfs. Lire EXT_CSD sur le périphérique MMC entier. Une carte microSD peut également porter le nom mmcblk0. L’exemple lit les champs existants sans modifier la configuration.

## Lire les plages d’estimation

Les composants compatibles rapportent des estimations A et B. 0x01 représente 0–10 % de durée de vie consommée, 0x02 représente 10–20 % et zéro signifie indéfini. Consulter la documentation de la référence pour connaître les mémoires concernées. Ni la somme ni la moyenne des champs ne donne la durée restante.

```bash
lsblk -o NAME,TYPE,SIZE,MODEL
cat /sys/block/mmcblk0/device/type
cat /sys/block/mmcblk0/device/cid
sudo mmc extcsd read /dev/mmcblk0 | grep -Ei 'life.*time|pre.?eol'
```

![Deux plages d’usure distinctes accompagnées de l’état des blocs de réserve de l’eMMC](/assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp)

## Rédiger le relevé

Pour A=0x02, B=0x01 et PRE_EOL_INFO=0x01, noter les deux plages et un état normal de la réserve. Les niveaux normal, avertissement et urgent décrivent les blocs de réserve. Suivre le même CID avec la charge, les erreurs et les sauvegardes. Un changement de plage ne fixe pas une date de remplacement.

Si deux relevés espacés d’un mois donnent A=0x02, les mesures restent dans la même tranche. L’usure a pu progresser à l’intérieur. Conservez dates, CID, A, B, PRE_EOL et charge de travail pour interpréter le prochain changement de tranche.

## Sources et lectures complémentaires

- [Linux mmc-utils · EXT_CSD](https://kernel.googlesource.com/pub/scm/utils/mmc/mmc-utils/+/c6692d5f9bf1ab6fbf5694a0b61477621cc4d016/mmc_cmds.c)
- [Estimer le volume quotidien de journaux écrits sur l’eMMC d’un terminal Rockchip](/fr/articles/rockchip-emmc-log-write-budget/)
