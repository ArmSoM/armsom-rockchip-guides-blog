---
title: Quand une caméra sur Raspberry Pi Zero 2 W a-t-elle besoin d’un NPU ?
description: La caméra de porte prend une photo toutes les dix secondes, et juger s'il y a quelqu'un dans dix images chaque seconde sont deux projets différents.
excerpt: La caméra de porte prend une photo toutes les dix secondes, et juger s'il y a quelqu'un dans dix images chaque seconde sont deux projets différents. Lorsque vous évaluez s'il convient de migrer un programme sur un Raspberry Pi Zero 2 W vers un ArmSoM avec un NPU, notez d'abord le délai après lequel un événement doit être vu et la durée pendant laquelle une action peut être manquée.
translation_key: pi-zero-camera-event-budget
slug: pi-zero-camera-event-budget
lang: fr
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Lorsque vous évaluez s'il convient de migrer un programme sur un Raspberry Pi Zero 2 W vers un ArmSoM avec un NPU, notez d'abord le délai après lequel un événement doit être vu et la durée pendant laquelle une action peut être manquée.

## Mesurez d'abord le temps écoulé entre l'événement et la notification.

Enregistrez les horodatages de la même horloge lors de l'acquisition, de la mise à l'échelle, de l'inférence et de l'envoi de messages. Conservez trois vidéos pendant la journée, en cas de faible luminosité et d'interruption temporaire du réseau. Si l’inférence ne représente qu’une petite partie de la latence totale et que les tentatives réseau ou la mise en file d’attente des trames sont prioritaires, l’amélioration apportée par le passage à un NPU sera limitée.

## Calcul d'essai utilisant la même vidéo

En supposant que la caméra produit 25 images/seconde et que l'application analyse uniquement une image sur cinq, les deux observations sont espacées d'environ 200 millisecondes. Même si l'inférence est effectuée instantanément, les actions qui se produisent pendant seulement 100 millisecondes peuvent être manquées. L'augmentation de la fréquence d'échantillonnage et le raccourcissement du temps de traitement résolvent respectivement différents problèmes.

## Décider s'il faut transplanter

Utilisez la même taille d'entrée et la même stratégie de prise de vue sur la solution candidate Sige5, puis enregistrez le nombre de détections manquées et le quantile élevé de retard d'événement. Le pilote de caméra, la conversion de modèle et l'alimentation électrique sont également inclus dans le coût de migration, et le jugement d'achat peut correspondre à la scène réelle de la porte.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Logiciel de caméra Raspberry Pi et instructions de connexion](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Spécifications du produit Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)

## Questions connexes

- [Pourquoi un NPU Rockchip peut afficher 30 images/s avec du retard](/fr/articles/rockchip-npu-fps-latency-queue/)
- [Porter une application de vision de l’Orange Pi Zero 3 vers RKNN : que réutiliser ?](/fr/articles/orange-pi-zero3-h618-rknn-decision/)
