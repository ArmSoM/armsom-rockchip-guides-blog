---
title: 'Synchronisation multi-caméra sur RK3576 : bande passante CSI avant AI'
description: Une méthode pratique d'acquisition de caméra pour ArmSoM Sige5 et CM5 qui sépare le câblage CSI, les horodatages V4L2 et le débit du modèle.
translation_key: 013-camera-sync-on-rk3576
slug: camera-sync-on-rk3576
date: 2026-10-14
author: Rédaction ArmSoM
category: camera
products:
- Sige5
- CM5
tags:
- RK3576
- CSI
- V4L2
- Sige5
- CM5
keywords: Caméra CSI RK3576, caméra ArmSoM Sige5, CM5 V4L2
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Synchronisation multi-caméra sur RK3576 : bande passante CSI avant AI

![Canalisation de synchronisation des caméras CSI](/assets/013-camera-sync.svg)

ArmSoM Sige5 liste deux entrées MIPI CSI à 4 voies; CM5 liste une entrée à 4 voies et une entrée à 2 voies. Ce sont des capacités d'interface, pas une promesse que deux capteurs arbitraires vont synchroniser ou qu'un pipeline d'IA maintiendra le plein taux de trame.

## Séquence d'apparition {#bring-up-sequence}

Commencez avec un capteur et le point de terminaison de l’arborescence des périphériques documentée. Confirmez la topologie du support, le format des pixels et les horodatages avant d'ajouter le deuxième capteur.

```bash
v4l2-ctl --list-devices
media-ctl -p
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=300 \
  --stream-to=/tmp/capture.raw --verbose
```

Mesurez les images perdues et les deltas d’horodatage. Si deux capteurs nécessitent une synchronisation matérielle, exposez les exigences de déclenchement et d'horloge sur le support ; L’alignement de l’horodatage logiciel n’est pas équivalent à un bord d’exposition partagé.

## Ce qui diffère du Raspberry Pi et du Jetson Nano {#what-differs-from-raspberry-pi-and-jetson-nano}

Les bibliothèques de caméras, les fichiers de réglage ISP et les éléments GStreamer sont spécifiques à la plate-forme. Une application Raspberry Pi libcamera ou Jetson Argus ne fonctionnera pas simplement sur RK3576. Planifiez la configuration de V4L2/media-controller, le support de Rockchip ISP et un test de synchronisation au niveau de l'application.

## Références {#references}

- [Spécification matérielle Sige5](https://docs.armsom.org/armsom-sige5)
- [Spécifications matérielles CM5](https://docs.armsom.org/armsom-cm5)
- [Ressources de la caméra ArmSoM](https://docs.armsom.org/)

## Vérifications avant publication {#pre-publication-check}

- [ ] Mode du capteur de document, nombre de voies, fréquence de liaison et format de pixel.
- [ ] Incluez l’horodatage et les preuves d’images perdues.
- [ ] Évitez de revendiquer un débit d’IA multi-caméras sans charge de travail mesurée.
