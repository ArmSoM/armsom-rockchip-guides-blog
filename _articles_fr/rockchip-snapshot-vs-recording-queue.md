---
title: Continuer à enregistrer sur Rockchip quand l’envoi des captures ralentit
description: Après avoir capturé une image, le fichier est écrit et téléchargé de manière synchrone dans le rappel de la caméra.
excerpt: Après avoir capturé une image, le fichier est écrit et téléchargé de manière synchrone dans le rappel de la caméra. Lorsque le réseau ralentit, tout le lien de collecte sera arrêté. L'enregistrement doit être continu et le téléchargement peut être retardé. Différentes stratégies de mise en mémoire tampon et de défaillance doivent être adoptées pour les deux. Lors de la conception, notez d’abord combien de temps chaque type de données peut attendre.
translation_key: rockchip-snapshot-vs-recording-queue
slug: rockchip-snapshot-vs-recording-queue
lang: fr
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Lorsque le réseau ralentit, tout le lien de collecte sera arrêté. L'enregistrement doit être continu et le téléchargement peut être retardé. Différentes stratégies de mise en mémoire tampon et de défaillance doivent être adoptées pour les deux. Lors de la conception, notez d’abord combien de temps chaque type de données peut attendre.

## Calculer le coût du retard

En supposant que chaque capture fait en moyenne 300 Ko et que deux captures sont capturées par seconde, environ 360 Mo de données seront accumulés si le réseau est déconnecté pendant dix minutes, et la surcharge d'annuaire et de nouvelle tentative n'a pas encore été calculée. La question de savoir si le cache doit être placé en mémoire ou sur le disque, et quelle catégorie doit être supprimée lorsqu'il est plein, doit être décidée avant la mise en ligne.

## Cycle de vie du tampon séparé

Les images transmises au codeur par le fil d'enregistrement peuvent toujours être référencées avant que le traitement ne soit terminé. Si la branche de capture occupe le même tampon de pool pendant une longue période, elle bloquera à l'envers la collecte. Vous pouvez copier des instantanés basse fréquence à des emplacements spécifiques ou introduire un pool de mémoire tampon indépendant plafonné et comparer la surcharge réelle.

## Retester le processus de récupération

Mettez en pause la réception du téléchargement dans l'environnement de test et observez si l'horodatage d'enregistrement est continu et si le disque a atteint la limite supérieure définie. Une fois le réseau restauré, limitez le taux de retransmission et vérifiez le nombre de vidéos et de captures d'écran. Ce n'est qu'en étant capable de continuer l'enregistrement en temps réel une fois le réseau rétabli que l'ensemble du processus de panne peut être considéré comme résolu.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Exemples de MPP et de codecs Rockchip](https://github.com/rockchip-linux/mpp)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)

## Questions connexes

- [Quand un pipeline zéro copie sur Rockchip peut-il restituer un DMA-BUF ?](/fr/articles/rockchip-dmabuf-buffer-lifetime/)
- [Éviter les doublons après la reprise des envois d’un tableau de mesures série sur Orange Pi](/fr/articles/orange-pi-serial-dashboard-offline-cache/)
