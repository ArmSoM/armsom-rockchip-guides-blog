---
title: Deux images de caméras Orange Pi correspondent-elles au même instant ?
description: Même si les deux caméras fournissent 30 images par seconde, rien ne garantit que leurs centièmes images aient été exposées au même instant.
excerpt: Même si les deux caméras fournissent 30 images par seconde, rien ne garantit que leurs centièmes images aient été exposées au même instant. Pour le comptage, la mesure de distance ou la détection à deux points de vue, une erreur d’appariement peut peser davantage que la durée d’inférence. Déterminez s’il suffit de voir le même objet sous deux angles ou si les expositions doivent être simultanées.
translation_key: orange-pi-two-camera-time-pairing
slug: orange-pi-two-camera-time-pairing
lang: fr
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Pour le comptage, la mesure de distance ou la détection à deux points de vue, une erreur d’appariement peut peser davantage que la durée d’inférence. Déterminez s’il suffit de voir le même objet sous deux angles ou si les expositions doivent être simultanées.

## Que représente l'horodatage de confirmation ?

Retirez l'horodatage de chaque trame du pilote ou de l'application et enregistrez la source d'horodatage et le domaine d'horloge. Le temps nécessaire à l'application pour recevoir le tampon s'ajoute aux délais de transmission et de planification. Vous ne pouvez pas comparer directement les horloges locales de deux appareils indépendants qui ne sont pas synchronisés.

## Faire un test visible

Laissez deux caméras capturer simultanément des flashs contrôlés ou des motifs avec des bords mobiles évidents, marquant l'image où l'événement se produit pour la première fois. Comptez les erreurs d'appariement de plusieurs événements et observez si elles dérivent au fil du temps. Si le couplage basé sur l'ordre d'arrivée est instable, vous pouvez essayer de trouver l'image la plus proche en utilisant l'horodatage de la même horloge et rejeter le couplage hors fenêtre.

## Déterminer la solution matérielle en fonction de l'erreur

Un comptage à faible vitesse peut donner des tolérances d'appairage logiciel. Si la mesure de mouvement à grande vitesse ne parvient toujours pas à respecter le budget d'erreur, vous devez vérifier si le capteur, la carte de support et le pilote prennent en charge la synchronisation matérielle. Écrivez la distribution mesurée et le nombre de paires rejetées dans l'acceptation.

## La quantité de synchronisation qui doit être enregistrée séparément

| Données | sens |
| --- | --- |
| Horodatage de collecte et domaine d'horloge | Les valeurs temporelles peuvent-elles être soustraites ? |
| Différence de temps d'appairage bidirectionnel | Quelle est la différence entre une paire d'images ? |
| Nombre de refus au-delà de la fenêtre | Combien de fois le logiciel a abandonné l'appairage |
| L'erreur change avec le temps d'exécution | S'il y a une dérive continue |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)
- [Documentation du tampon du noyau Linux V4L2](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## Questions connexes

- [Pourquoi un NPU Rockchip peut afficher 30 images/s avec du retard](/fr/articles/rockchip-npu-fps-latency-queue/)
- [Suivre le trajet d’une image de caméra Raspberry Pi sur Sige7](/fr/articles/pi-camera-to-rk-media-graph/)
