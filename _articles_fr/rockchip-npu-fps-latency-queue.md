---
title: Pourquoi un NPU Rockchip peut afficher 30 images/s avec du retard
description: Le débit décrit le nombre de trames traitées par seconde et la latence de bout en bout décrit l'ancienneté d'une trame.
excerpt: Le débit décrit le nombre de trames traitées par seconde et la latence de bout en bout décrit l'ancienneté d'une trame. Le programme visuel Rockchip, qui produit en continu 30 FPS, est tout à fait possible d'afficher la scène il y a des centaines de millisecondes. Les alarmes ou les éléments d'interaction homme-machine doivent être comptés depuis le moment de leur collecte jusqu'au moment où les résultats sont affichés ou le message est envoyé.
translation_key: rockchip-npu-fps-latency-queue
slug: rockchip-npu-fps-latency-queue
lang: fr
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Le programme visuel Rockchip, qui produit en continu 30 FPS, est tout à fait possible d'afficher la scène il y a des centaines de millisecondes. Les alarmes ou les éléments d'interaction homme-machine doivent être comptés depuis le moment de leur collecte jusqu'au moment où les résultats sont affichés ou le message est envoyé.

## Horodatage de la même trame

Collecte d'enregistrements, mise en file d'attente, début d'inférence, fin d'inférence et heure de sortie. Utilisez la même horloge monotone et transmettez le numéro de trame. Lorsque la caméra possède sa propre horloge, le domaine d'horloge doit être spécifié, sinon les horodatages des deux appareils ne peuvent pas être directement soustraits.

## Estimation du retard en utilisant la profondeur de la file d'attente
champ

En prenant comme exemple une entrée uniforme de 30 images par seconde, un retard de 9 images correspond à un intervalle de temps d'entrée d'environ 300 millisecondes. Si l'exécution du modèle ne prend que plus de dix millisecondes mais que le résultat est encore un demi-battement plus lent, vérifiez d'abord la longueur de la file d'attente et la stratégie de perte de trame de décodage, d'affichage ou de transmission réseau.

## Choisir selon la définition de la tâche

L'aperçu en temps réel peut prendre en premier la dernière image. Les tâches qui nécessitent un stockage image par image doivent concevoir la capacité, l'emplacement du disque et la contre-pression. Ce n'est qu'en enregistrant le pourcentage élevé de retard, le nombre d'images traitées et le nombre d'images rejetées que nous pouvons juger si une « image plus rapide » sacrifie l'intégrité requise par l'entreprise.

## Le délai séparable des quatre horodatages

| période | Description |
| --- | --- |
| Collectez pour rejoindre l'équipe | Livraison du pilote et prétraitement |
| Rejoignez l'équipe pour démarrer l'inférence | Planification de l'attente ou du retard |
| Raisonner du début à la fin | Fonctionnement du modèle |
| Terminé pour sortir | Post-traitement et affichage ou transmission |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)

## Questions connexes

- [Détecter la privation de ressources entre deux flux RKNN sur RK3588](/fr/articles/rockchip-rk3588-npu-two-stream-fairness/)
- [Continuer à enregistrer sur Rockchip quand l’envoi des captures ralentit](/fr/articles/rockchip-snapshot-vs-recording-queue/)
