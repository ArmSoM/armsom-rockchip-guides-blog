---
title: Où le NV12 devient-il du RGB dans une chaîne GStreamer sur Rockchip ?
description: Lire les caps négociées sur les pads avec une seule mire avant de modifier la chaîne matérielle.
excerpt: Lire les caps négociées sur les pads avec une seule mire avant de modifier la chaîne matérielle.
translation_key: gstreamer-rockchip-negotiated-caps
slug: gstreamer-rockchip-negotiated-caps
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- GStreamer
- NV12
- MPP
image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp
social_image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps-share.webp
social_image_alt: Format NV12 négocié en entrée du convertisseur et RGB en sortie
---

Un greffon annonce plusieurs formats possibles. Pour diagnostiquer une couleur incorrecte, il faut relever le format réellement choisi entre chaque paire de pads.

## Créer une acquisition témoin

La commande produit une mire sans caméra ni greffon Rockchip. Le premier filtre impose NV12, le second RGB. videoconvert transforme les pixels et l’élément identity donne un nom facile à retrouver dans le journal.

```bash
gst-inspect-1.0 videoconvert
gst-launch-1.0 -v videotestsrc num-buffers=1 \
  ! 'video/x-raw,format=NV12' ! identity name=probe \
  ! videoconvert ! 'video/x-raw,format=RGB' ! fakesink
```

![Format NV12 négocié en entrée du convertisseur et RGB en sortie](/assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp)

## Examiner les deux côtés du convertisseur

Repérer la sortie de probe ainsi que l’entrée et la sortie du convertisseur dans la trace détaillée. On attend NV12 en entrée et RGB en sortie. Retirer le convertisseur rend ces contraintes incompatibles. Un capsfilter limite les formats acceptés sans les convertir.

Repérer la dernière négociation réussie. Si probe annonce NV12 et que l’élément suivant rejette la liaison, conserver les caps des deux pads puis examiner les contraintes de format et de mémoire en aval.

## Reprendre la méthode sur MPP

Relever le décodeur installé, le format négocié, les dimensions, la cadence et le type de mémoire à chaque liaison. Même avec NV12 des deux côtés, les exigences de mémoire peuvent différer. Le format seul ne prouve pas l’absence de copie.

## Références techniques et lectures complémentaires

- [GStreamer · Capsfilter](https://gstreamer.freedesktop.org/documentation/coreelements/capsfilter.html)
- [GStreamer · Pads and capabilities](https://gstreamer.freedesktop.org/documentation/application-development/basics/pads.html)
- [Guide utilisateur de Rockchip Linux GStreamer](/fr/articles/195-rockchip-linux-gstreamer/)
