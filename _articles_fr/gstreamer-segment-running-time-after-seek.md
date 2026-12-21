---
title: 'GStreamer après un déplacement : comment un PTS de 12 secondes correspond-il à 3 secondes d’exécution ?'
description: Convertissez le PTS à l’aide du GstSegment associé au tampon avant de conclure à un retard de lecture.
excerpt: Convertissez le PTS à l’aide du GstSegment associé au tampon avant de conclure à un retard de lecture.
translation_key: gstreamer-segment-running-time-after-seek
slug: gstreamer-segment-running-time-after-seek
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- GStreamer
- PTS
- GstSegment
image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image_alt: Sur les deux axes, la même trame se trouve 240 ms après le début du segment.
---

## Identifier les origines

Sur un même pad de sortie du décodeur ou d’entrée du récepteur, relevez l’événement SEGMENT et les PTS suivants. Le PTS date la présentation. L’horloge du pipeline moins base_time donne le temps d’exécution côté horloge. La position affichée dans le lecteur a encore une autre origine.

## Calcul sur un segment en lecture avant

Prenons le format TIME, rate=1, offset=0, start=12,000 s et base=3,000 s. Un tampon de PTS 12,240 s se trouve à 0,240 s du début du segment. Son temps d’exécution vaut donc 3,240 s. Le PTS peut conserver sa position sur la chronologie du média après un déplacement.

![Sur les deux axes, la même trame se trouve 240 ms après le début du segment.](/assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp)

*Sur les deux axes, la même trame se trouve 240 ms après le début du segment.*

```c
GstClockTime pts = GST_BUFFER_PTS (buffer);
if (GST_CLOCK_TIME_IS_VALID (pts)) {
    GstClockTime rt = gst_segment_to_running_time (segment, GST_FORMAT_TIME, pts);
    if (GST_CLOCK_TIME_IS_VALID (rt))
        g_print ("running time: %" GST_TIME_FORMAT "\n", GST_TIME_ARGS (rt));
}
```

## Appliquer la conversion dans le lecteur

Appelez gst_segment_to_running_time avec le segment courant et contrôlez le résultat. Signalez à part les PTS absents, les positions hors segment et les mesures séparées par un autre déplacement. Pour examiner des saccades, comparez les temps convertis à l’horloge en tenant compte de la latence du récepteur.

Les trois secondes viennent de la base de ce segment précis. Un autre déplacement, notamment avec vidange, peut réinitialiser le temps d’exécution. Relisez le nouveau segment à chaque déplacement.

**Peut-on comparer deux PTS de dix secondes de part et d’autre d’un saut ?**

Numérotez les deux événements SEGMENT et associez chaque tampon au segment en vigueur à son arrivée. Convertissez chaque horodatage en temps de fonctionnement dans son propre segment. Les deux PTS seuls ne permettent pas de mesurer la durée d’une pause.

## Sources et lectures complémentaires

- [GStreamer · Synchronisation](https://gstreamer.freedesktop.org/documentation/additional/design/synchronisation.html)
- [GStreamer · GstSegment](https://gstreamer.freedesktop.org/documentation/gstreamer/gstsegment.html)
- [Où le NV12 devient-il du RGB dans une chaîne GStreamer sur Rockchip ?](/fr/articles/gstreamer-rockchip-negotiated-caps/)
