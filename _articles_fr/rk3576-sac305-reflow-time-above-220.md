---
title: Refusion du RK3576 à 245 °C. Pourquoi deux profils donnent des résultats différents
description: Pour monter le RK3576 avec une pâte SAC305, examinez la température mesurée sur la carte. Deux joints peuvent atteindre le même pic et passer des durées différentes au-dessus de 220 °C.
excerpt: Pour monter le RK3576 avec une pâte SAC305, examinez la température mesurée sur la carte. Deux joints peuvent atteindre le même pic et passer des durées différentes au-dessus de 220 °C.
translation_key: rk3576-sac305-reflow-time-above-220
slug: rk3576-sac305-reflow-time-above-220
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- SAC305
- SMT
image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image_alt: Le schéma distingue palier, durée au-dessus de 220 °C et pic.
---

## Repérer les thermocouples

Choisissez une zone proche d’un plan de cuivre et une zone qui chauffe vite. Notez position, épaisseur, charge et vitesse du convoyeur. Les repères sont une montée de 1 à 2 °C/s et 60 à 90 secondes à 150–180 °C. Mesurez sur la carte.

## Soustraire les instants de passage

Dans cet exemple, A dépasse 220 °C à 176 secondes et repasse le seuil à 243 secondes. Les 67 secondes obtenues respectent la plage de 60 à 80 secondes. B reste à 54 secondes. Les deux atteignent 245 °C, mais B reste à examiner.

```text
A    243 s − 176 s = 67 s    ✓  60–80 s
B    246 s − 192 s = 54 s    <  60 s
```

![Le schéma distingue palier, durée au-dessus de 220 °C et pic.](/assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp)

*Le schéma distingue palier, durée au-dessus de 220 °C et pic.*

## Consigner la durée du pic séparément

La fiche indique 245 ± 5 °C et 15 à 30 secondes au pic. Le refroidissement conseillé atteint au plus 2 °C/s. Convenez d’une définition du pic avec l’atelier, vérifiez les limites des composants et de la pâte puis reprenez les mesures.

Tournez une carte témoin équivalente de 180° à vitesse et points de mesure identiques. Si le point froid suit le cuivre, étudiez la masse thermique locale. S’il reste du même côté du four, vérifiez rails, ventilation et charge.

**Ce profil convient-il aux connecteurs de la carte porteuse CM5 ?**

Il concerne la puce RK3576. Vérifiez le plan et les limites du connecteur. Pour CM001, consultez impérativement les deux fichiers ci-dessous et privilégiez l’azote pour limiter l’oxydation du connecteur BTB inférieur à 100 contacts.

- CM001 贴片工艺说明.docx
- CM001-1V2_PCBA加工工艺说明-V1.0.docx

## Documentation et articles associés

- RK3576 Reflow 工艺参考 · p. 1
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [Mise en service du matériel RK3576 : système minimal et première mise sous tension](/fr/articles/rk3576-hardware-bringup/)
