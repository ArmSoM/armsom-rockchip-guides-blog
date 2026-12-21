---
title: HDMI IN se fige sur ArmSoM W3 après quelques images. Suivre les tampons V4L2
description: Si l’aperçu se bloque au lancement de l’inférence, testez la capture seule avec la même source. Suivez ensuite les indices pris et rendus par l’application.
excerpt: Si l’aperçu se bloque au lancement de l’inférence, testez la capture seule avec la même source. Suivez ensuite les indices pris et rendus par l’application.
translation_key: rk3588-w3-hdmi-in-v4l2-buffer-starvation
slug: rk3588-w3-hdmi-in-v4l2-buffer-starvation
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK3588
- HDMI RX
- V4L2
image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image_alt: L’application détient les indices 0 à 3. Après lecture, chaque tampon doit retourner dans la file.
---

## Séparer signal instable et file saturée

La W3 utilise le récepteur HDMI RX natif du RK3588. Branchez une source stable sans protection, fermez les autres clients et identifiez le récepteur par son nom. Remplacez `videoX`. Relevez les paramètres du signal puis envoyez 120 images vers une sortie nulle sans affichage ni inférence.

## Comptabiliser chaque tampon

Notez le nombre réellement alloué. À chaque `DQBUF` réussi, consignez indice, séquence et temps monotone. Après le dernier lecteur, rendez cet indice par `QBUF` et vérifiez le résultat. Si l’application retient les quatre tampons disponibles, il ne reste aucune place libre.

```bash
v4l2-ctl --list-devices
dev=/dev/videoX
v4l2-ctl -d "$dev" -D
v4l2-ctl -d "$dev" --query-dv-timings
v4l2-ctl -d "$dev" --get-fmt-video
v4l2-ctl -d "$dev" --stream-mmap=4 --stream-poll \
  --stream-count=120 --stream-to=/dev/null
```

![L’application détient les indices 0 à 3. Après lecture, chaque tampon doit retourner dans la file.](/assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp)

*L’application détient les indices 0 à 3. Après lecture, chaque tampon doit retourner dans la file.*

## Isoler les traitements asynchrones

Copiez une image en mémoire privée et rendez l’original dès la fin de la copie. Si le blocage disparaît, cherchez les références conservées lors de l’inférence, des erreurs et des images abandonnées. Sans copie, attendez la fin des lectures pour éviter un écrasement prématuré.

À la lecture des paramètres d’entrée, ENOLINK indique un signal absent, ENOLCK une synchronisation impossible et ERANGE un mode non pris en charge.

**La capture seule se bloque aussi ?**

Comparez le signal avant et après, les événements de résolution et le dernier code d’erreur. Un seul `EAGAIN` en mode non bloquant ne prouve pas une perte de signal.

## Documentation et articles associés

- Rockchip · HDMI RX V1.1.7 · RK-KF-YF-321 · p. 12–13, 23
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 Documentation matérielle](https://docs.armsom.org/armsom-w3)
- [Guide de la puce de roche HDMI RX: Capture RK3588, TIF/Camera, HDCP et dépannage](/fr/articles/070-rockchip-hdmi-rx/)
- [V4L2 · QBUF / DQBUF](https://docs.kernel.org/userspace-api/media/v4l/vidioc-qbuf.html)
- [V4L2 · QUERY_DV_TIMINGS](https://docs.kernel.org/userspace-api/media/v4l/vidioc-query-dv-timings.html)
