---
title: Pourquoi quatre disques SATA sur RK3568 ne quadruplent pas le débit
description: Derrière un multiplicateur de ports, quatre disques peuvent partager une seule liaison SATA. Vérifiez le câblage avant de régler la commutation par FIS, ou FBS.
excerpt: Derrière un multiplicateur de ports, quatre disques peuvent partager une seule liaison SATA. Vérifiez le câblage avant de régler la commutation par FIS, ou FBS.
translation_key: rk3568-sata-multiplier-fbs-throughput
slug: rk3568-sata-multiplier-fbs-throughput
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige3
tags:
- RK3568
- SATA
- FBS
image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image_alt: Additionnez les lectures simultanées sur le même intervalle. Les pics individuels servent de repère.
---

## Identifier le contrôleur

Suivez le schéma du contrôleur aux disques via le multiplicateur. Vérifiez le transport et le débit négocié. Un pont USB ou un contrôleur PCIe distinct change le diagnostic. Le port M.2 de la Sige3 ne prend pas en charge les SSD SATA.

## Mesurer sur le même intervalle

Lisez des fichiers de même taille séparément, puis simultanément. Gardez la taille des blocs, la lecture directe et la durée constantes. Relevez débit, latence et réinitialisations de chaque disque. Avec 200 Mo/s seul et 125 Mo/s par disque en parallèle, le total simultané atteint 500 Mo/s.

```bash
lsblk -d -o NAME,TRAN,MODEL
dmesg | grep -Ei 'ahci|pmp|fbs|sata link|reset'
```

![Additionnez les lectures simultanées sur le même intervalle. Les pics individuels servent de repère.](/assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp)

*Additionnez les lectures simultanées sur le même intervalle. Les pics individuels servent de repère.*

## Décider du test suivant

Si les débits sont équilibrés et le total plafonne, examinez la liaison partagée et FBS. Pour RK356X, vérifiez pilote et arbre de périphériques sous 4.19 et 5.10, ainsi que U-Boot sous 6.1. Déplacez un disque lent pour voir si le défaut le suit.

Les mêmes 500 Mo/s peuvent cacher un défaut. Avec 200, 150, 140 et 10 Mo/s, examinez d’abord la quatrième voie.

**FBS crée-t-il quatre liaisons ?**

FBS améliore l’ordonnancement des commandes. La liaison reste partagée. En cas de coupures, vérifiez alimentation, câbles et signal de réinitialisation du multiplicateur.

## Documentation et articles associés

- Rockchip · Linux SATA V2.4.0 · RK-KF-YF-148 · p. 3–5, 9–10
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Documentation matérielle](https://docs.armsom.org/armsom-sige3)
- [Guide de développement complet de la SATA Linux Rockchip : DTS, U-Boot, Limites de taux et FBS](/fr/articles/104-rockchip-sata/)
- [Linux · libATA](https://docs.kernel.org/driver-api/libata.html)
