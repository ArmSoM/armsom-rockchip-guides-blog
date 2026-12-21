---
title: 'BT.656 : vérifier l’ordre des trames V4L2 quand le mouvement recule'
description: Distinguer la parité des lignes, l’instant de capture et le rangement des trames en mémoire.
excerpt: Distinguer la parité des lignes, l’instant de capture et le rangement des trames en mémoire.
translation_key: bt656-interlaced-field-order-capture
slug: bt656-interlaced-field-order-capture
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- BT.656
- V4L2
- interlaced
image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp
social_image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture-share.webp
social_image_alt: Positions d’un repère mobile dans l’ordre chronologique et après inversion de chaque paire
---

Une mire fixe peut sembler correcte dans les deux ordres. Un repère mobile à vitesse constante révèle un appariement temporel inversé.

## Identifier le contenu du tampon

Lire le format actif et le champ field. Avec ALTERNATE, chaque tampon contient une trame : relever son indicateur à la sortie de la file. INTERLACED entrelace généralement les lignes des deux trames dans un tampon. Les variantes TB et BT précisent l’ordre temporel.

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --get-fmt-video
```

![Positions d’un repère mobile dans l’ordre chronologique et après inversion de chaque paire](/assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp)

## Suivre un mouvement régulier

À norme d’entrée fixe, déplacer un repère vers la droite. Conserver numéros de séquence et horodatages, séparer les trames selon le format et noter chaque position horizontale. Si elle avance puis recule périodiquement, comparer les deux reconstructions possibles.

Pour six trames, prenons les positions 0, 1, 2, 3, 4, 5. En inversant chaque paire, on obtient 1, 0, 3, 2, 5, 4 : c’est la courbe B de la figure. Ces coordonnées relatives sont illustratives.

## Écarter les autres causes

Trame supérieure et inférieure désignent des groupes de lignes. Leur ancienneté dépend de la norme et du type déclaré. Un effet de peigne peut simplement venir de deux instants superposés. Vérifier pertes de trames, doublons et désentrelacement du lecteur.

## Références techniques et lectures complémentaires

- [Linux V4L2 · Field Order](https://docs.kernel.org/userspace-api/media/v4l/field-order.html)
- [Rockchip BT.656 / BT.1120 TX : synchronisation, mappage des broches et configuration de l'affichage Linux](/fr/articles/039-rockchip-bt656-bt1120/)
