---
title: Caméras sur ArmSoM AIM7. Quel nœud /dev/video fournit les images ?
description: Un capteur peut créer plusieurs nœuds V4L2 dans la chaîne de traitement du RK3588. Identifiez les données de chaque nœud avant de l’associer à un objectif.
excerpt: Un capteur peut créer plusieurs nœuds V4L2 dans la chaîne de traitement du RK3588. Identifiez les données de chaque nœud avant de l’associer à un objectif.
translation_key: aim7-v4l2-image-vs-metadata-nodes
slug: aim7-v4l2-image-vs-metadata-nodes
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- AIM7
- RK3588
- V4L2
image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image_alt: Dans cet exemple, les nœuds fournissent des données distinctes. Leur numéro peut changer.
---

## Suivre une liaison active

Avec `v4l-utils` sur l’AIM7, listez les nœuds par périphérique. Remplacez `/dev/media0` par le périphérique média de la caméra. Suivez les liens actifs du capteur au récepteur, puis à l’ISP et aux sorties. Consultez les deux graphes si le trajet les traverse.

## Lire les capacités du nœud

Si Capabilities de `VIDIOC_QUERYCAP` inclut le drapeau Device Capabilities, consultez Device Caps. Video Capture et Video Capture Multiplanar peuvent fournir des images. Un nœud limité à Metadata Capture fournit par exemple des statistiques. Video Output reçoit les données de l’application.

![Dans cet exemple, les nœuds fournissent des données distinctes. Leur numéro peut changer.](/assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp)

*Dans cet exemple, les nœuds fournissent des données distinctes. Leur numéro peut changer.*

## Identifier le connecteur

Remplacez `video2` par un candidat. Cherchez un format de pixels comme NV12, ouvrez les flux avec un lecteur compatible et déplacez une carte numérotée devant un seul objectif. Notez le capteur, l’entité, le nœud et le format du flux qui réagit.

```bash
v4l2-ctl --list-devices
media-ctl -d /dev/media0 -p
v4l2-ctl -d /dev/video2 -D
v4l2-ctl -d /dev/video2 --list-formats-ext
```

Si plusieurs nœuds proposent NV12, comparez les résolutions et les images. Un ISP peut produire une vue pleine taille et une vue réduite. Les compter comme deux caméras fausse les estimations de débit et de cadence.

**Le numéro change au redémarrage ?**

Retrouvez l’entité et ses liens. Si deux flux montrent la même carte, vérifiez les sorties principale et secondaire d’un même capteur.

## Documentation et articles associés

- [ArmSoM AIM7 · Page produit](https://www.armsom.org/aim7) · [Documentation matérielle](https://docs.armsom.org/armsom-aim7)
- [Aperçu quatre caméras sur ArmSoM AIM7 : un prototype de vision RK3588](/fr/articles/armsom-aim7-four-camera-preview/)
- [V4L2 · VIDIOC_QUERYCAP](https://docs.kernel.org/userspace-api/media/v4l/vidioc-querycap.html)
- [V4L2 · Metadata](https://docs.kernel.org/userspace-api/media/v4l/dev-meta.html)
