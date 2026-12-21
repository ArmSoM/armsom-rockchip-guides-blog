---
title: Caméras inversées après redémarrage. Relier chaque voie VICAP à son connecteur
description: Lorsque les vues avant et arrière s’inversent, marquez les objectifs. Suivez chaque image jusqu’à sa fenêtre pour localiser le changement.
excerpt: Lorsque les vues avant et arrière s’inversent, marquez les objectifs. Suivez chaque image jusqu’à sa fenêtre pour localiser le changement.
translation_key: rockchip-vicap-camera-channel-mapping
slug: rockchip-vicap-camera-channel-mapping
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- VICAP
- V4L2
- Camera
image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image_alt: Un repère physique permet de reconnaître le flux malgré un changement de numéro.
---

## Placer un repère visible

Placez des cartes A à D devant les caméras et masquez un objectif à la fois. Notez connecteur, sortie du pont, canal virtuel VC, entité VICAP, nœud vidéo et fenêtre. Rockchip décrit un pont multivoie. Pour des capteurs indépendants sur une carte porteuse AIM7, relevez le graphe réel.

## Suivre les liens actifs

Sur une image de test autorisée équipée de v4l-utils, listez les graphes. Partez du capteur ou du pont jusqu’à la capture. Remplacez `/dev/video3` par le nœud identifié. Vérifiez format et dimensions puis retrouvez la lettre en prévisualisation. L’ordre de détection influence la numérotation.

```bash
v4l2-ctl --list-devices
for graph in /dev/media*; do
    [ -e "$graph" ] && media-ctl -d "$graph" -p
done
v4l2-ctl -d /dev/video3 --all
v4l2-ctl -d /dev/video3 --list-formats-ext
```

![Un repère physique permet de reconnaître le flux malgré un changement de numéro.](/assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp)

*Un repère physique permet de reconnaître le flux malgré un changement de numéro.*

## Comparer deux démarrages à froid

Si seul le numéro varie, retrouvez le nœud au démarrage à partir de la topologie vérifiée. Si les captures sont correctes mais les fenêtres Android inversées, contrôlez l’affectation des identifiants caméra. Conservez les relevés avec la révision matérielle.

Par exemple, la porte A passe par VC0 et CIF 0. Elle apparaît sur `/dev/video3` puis sur `/dev/video7` au démarrage suivant. Si les deux captures montrent A, le nom du périphérique a changé.

**Une voie ne fournit aucune image ?**

Gardez le même signal et le même câble. Vérifiez format, cadence et horloges. Si le défaut apparaît en simultané, examinez aussi la bande passante et la synchronisation du pont.

## Documentation et articles associés

- Rockchip · Multi Channel Camera V1.2.0 · RK-KF-YF-296 · p. 5, 16–19, 21–22
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Documentation matérielle](https://docs.armsom.org/armsom-aim7)
- [Aperçu quatre caméras sur ArmSoM AIM7 : un prototype de vision RK3588](/fr/articles/armsom-aim7-four-camera-preview/)
- [Linux · V4L2 device names](https://docs.kernel.org/userspace-api/media/v4l/open.html)
