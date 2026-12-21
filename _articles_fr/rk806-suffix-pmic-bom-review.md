---
title: Le suffixe du RK806 compte-t-il ? Relire une nomenclature RK3576 ou RK3588
description: Une commande libellée RK806 laisse des ambiguïtés. Regroupez référence complète du SoC, suffixe, quantité et régulateurs associés avant de valider une substitution.
excerpt: Une commande libellée RK806 laisse des ambiguïtés. Regroupez référence complète du SoC, suffixe, quantité et régulateurs associés avant de valider une substitution.
translation_key: rk806-suffix-pmic-bom-review
slug: rk806-suffix-pmic-bom-review
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- CM5
- Sige7
tags:
- RK806
- PMIC
- RK3576
- RK3588
image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image_alt: Chaque ligne décrit un exemple distinct à contrôler avant substitution.
---

## Relever la version et la référence

Le document porte la version V1.14 et la table V4.26. Une ligne RK3576/J/S indique RK806S-5, celle du RK3576M indique RK806M-5. Le RK3572 cite aussi le RK806S-5. Vérifiez séparément les composants périphériques.

## Lire toute la ligne

Une option RK3588 emploie deux RK806-2. Une autre ligne RK3588/J/S associe RK806-1 et régulateurs externes RK860. Réduire simplement la quantité à un fait perdre la trace des rails confiés aux régulateurs externes.

![Chaque ligne décrit un exemple distinct à contrôler avant substitution.](/assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp)

*Chaque ligne décrit un exemple distinct à contrôler avant substitution.*

## Justifier le remplacement

Pour chaque rail, notez sortie, tension, courant de crête, ordre de mise sous tension et nœud logiciel. Contrôlez boîtier, valeurs OTP et pilote de démarrage. Testez démarrage à froid et reprise, puis relevez tension et température en charge.

Si U12 et U13 partagent une ligne d’achat, listez les réseaux de chaque composant séparément. Suivez chaque réseau jusqu’à la broche de sortie du montage proposé. Toute ligne sans correspondance reste à justifier.

**Faut-il reproduire ce montage sur la carte porteuse CM5 ?**

Délimitez le module. Vérifiez son alimentation d’entrée et les charges périphériques. Les régulateurs internes dépendent de la révision du module.

## Documentation et articles associés

- Rockchip SOC & PMIC Matching Solution V1.14 · V4.26 · p. 2–3
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [RK3576 et RK806S-5: sélection des PMIC, broches de commande et rétroaction](/fr/articles/rk3576-rk806s5-pmic-design/)
