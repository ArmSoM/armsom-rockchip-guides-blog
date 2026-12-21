---
title: Son étouffé après montage ? Examiner le conduit du microphone MEMS
description: Un micro externe relié au P2 Pro peut perdre des aigus une fois le boîtier fermé. Gardez les mêmes réglages pour isoler les effets du montage.
excerpt: Un micro externe relié au P2 Pro peut perdre des aigus une fois le boîtier fermé. Gardez les mêmes réglages pour isoler les effets du montage.
translation_key: mems-microphone-enclosure-port-gasket
slug: mems-microphone-enclosure-port-gasket
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- MEMS
- P2 Pro
- PCB
image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image_alt: Contrôler le centrage des trous et les surfaces de contact.
---

## Comparer trois enregistrements

Immobilisez la source et le micro. Conservez distance, angle et gain. Désactivez si possible gain automatique, réduction du bruit et formation de faisceau. Enregistrez un balayage carte nue, couvercle monté, puis joint recentré au même couple de serrage. Comparez les mêmes bandes de fréquences.

## Tracer une coupe

Suivez le trajet à travers la façade, le silicone et le circuit imprimé jusqu’à l’entrée inférieure. Un col étroit devant une cavité peut résonner. Un joint décalé peut obstruer l’entrée. Un via ouvert à l’intérieur du joint laisse passer les sons internes. Si les pics se déplacent au remontage, contrôlez les fuites et la compression.

![Contrôler le centrage des trous et les surfaces de contact.](/assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp)

*Contrôler le centrage des trous et les surfaces de contact.*

## Estimer le perçage

Pour un MEMS à entrée inférieure, le guide estime le diamètre D à partir du diamètre intérieur de la couronne de soudure S et du port acoustique M. Avec S = 1,10 mm et M = 0,35 mm, on obtient 0,80 mm. Vérifiez l’empreinte préconisée, les tolérances et les bavures avant fabrication.

```text
D = (S − M) × 0.6 + M
  = (1.10 − 0.35) × 0.6 + 0.35
  = 0.80 mm
```

Avec deux trous concentriques, le jeu radial vaut (0,80 − 0,35) ÷ 2 = 0,225 mm. Soustrayez le décalage combiné de pose et de perçage dans la direction la plus défavorable. Traitez séparément le déplacement du joint.

**Faut-il épaissir le joint si la pression aide ?**

La pression modifie les fuites et le volume. Examinez l’empreinte et répétez le montage avec un joint neuf identique.

## Documentation et articles associés

- Rockchip 麦克风结构设计建议 V1.0 · p. 5–8 · Document en révision. Vérifiez la dernière édition et les fiches des composants avant validation.
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Documentation matérielle](https://docs.armsom.org/armsom-p2pro)
- [Tests de microphone ArmSoM : haut-parleurs, cohérence d'enregistrement et fonctions vocales](/fr/articles/rockchip-microphone-array-test/)
