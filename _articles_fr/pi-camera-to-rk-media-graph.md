---
title: Suivre le trajet d’une image de caméra Raspberry Pi sur Sige7
description: Le câble de caméra est l'accessoire le plus facilement acheté par erreur dans le cadre d'une transplantation multiplateforme.
excerpt: Le câble de caméra est l'accessoire le plus facilement acheté par erreur dans le cadre d'une transplantation multiplateforme. Confirmez d'abord le modèle du capteur, les broches du câble, la direction, le canal et la tension, puis étudiez comment remplacer la commande de la caméra du Raspberry Pi. Les interfaces avec le même nombre de broches peuvent connecter l'alimentation et les signaux à différents emplacements.
translation_key: pi-camera-to-rk-media-graph
slug: pi-camera-to-rk-media-graph
lang: fr
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Confirmez d'abord le modèle du capteur, les broches du câble, la direction, le canal et la tension, puis étudiez comment remplacer la commande de la caméra du Raspberry Pi. Les interfaces avec le même nombre de broches peuvent connecter l'alimentation et les signaux à différents emplacements.

## Vérifiez les trois liens dans l'ordre

La première section est la surface de contrôle, vérifiant si le pilote du capteur peut identifier le périphérique. La deuxième section est la surface de transmission. Utilisez media-ctl -p pour afficher la connexion entre le capteur, le récepteur CSI et les entités suivantes. Le troisième segment est une sortie d'image confirmant que le nœud ouvert par l'application appartient au chemin attendu et prend en charge le format sélectionné.

## Utiliser une image enregistrée pour réduire la plage

Capturez d'abord une image à basse résolution ou dans le mode publié du capteur, et enregistrez la taille réelle, le format de pixel et le nombre d'octets. Si vous obtenez des données brutes Bayer, les visionneuses d'images ordinaires ne donneront pas directement la bonne couleur. Si le pilote ne peut pas recevoir de trames paires, il vérifiera d'abord la configuration de l'horloge et de la liaison.

## Réactiver l'exposition automatique

Prenez des photos statiques avec un éclairage fixe, confirmez la luminosité, la couleur et le sens de retournement, puis reconnectez-vous au contrôle d'exposition dans le projet d'origine. Répertorier la reconnaissance du capteur, la sortie d'image stable et la qualité de l'image comme trois jalons peut identifier les zones qui doivent être retestées après le remplacement du BSP.

## Enregistrer la topologie du support avant la collecte

~~~sh
v4l2-ctl --list-devices
media-ctl -p
~~~

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Logiciel de caméra Raspberry Pi et instructions de connexion](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)

## Questions connexes

- [Rédiger le cahier des charges d’une caméra CSI commune à Orange Pi et ArmSoM](/fr/articles/orange-pi-csi-sensor-purchase-list/)
- [Deux images de caméras Orange Pi correspondent-elles au même instant ?](/fr/articles/orange-pi-two-camera-time-pairing/)
