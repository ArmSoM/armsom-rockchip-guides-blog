---
title: Détecter la privation de ressources entre deux flux RKNN sur RK3588
description: Lorsque deux caméras partagent un NPU Rockchip, le seul examen du FPS total masquera la situation dans laquelle une caméra ne peut pas être programmée pendant une longue période.
excerpt: Lorsque deux caméras partagent un NPU Rockchip, le seul examen du FPS total masquera la situation dans laquelle une caméra ne peut pas être programmée pendant une longue période. Base de référence avec deux vidéos fixes et la même fréquence d'images cible avant de considérer le contexte de concurrence ou l'allocation de base. La valeur des paramètres de base dépend de la bibliothèque d'exécution actuelle et de la plage de prise en charge de la puce.
translation_key: rockchip-rk3588-npu-two-stream-fairness
slug: rockchip-rk3588-npu-two-stream-fairness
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

Base de référence avec deux vidéos fixes et la même fréquence d'images cible avant de considérer le contexte de concurrence ou l'allocation de base. La valeur des paramètres de base dépend de la bibliothèque d'exécution actuelle et de la plage de prise en charge de la puce.

## Comptabilité séparée

Enregistrez le nombre d'entrées, le nombre de trames entrant réellement dans l'inférence, le nombre d'achèvements, la file d'attente et le délai de bout en bout pour chaque chemin. Si le canal A atteint continuellement 25 FPS et que le canal B n'atteint que 5 FPS, le total de 30 FPS peut toujours atteindre l'objectif d'origine du tableau de bord, mais il ne peut pas répondre aux contraintes commerciales de 15 FPS pour chaque canal.

## Exclure l'écart d'entrée

Échangez les sources d'entrée des deux vidéos et laissez chaque chaîne fonctionner une fois. Si vous suivez toujours la vidéo, vous devez d'abord regarder la résolution, le décodage et le nombre de cibles. Si la lenteur suit toujours le numéro de canal, alors regardez la répartition des tâches, la granularité du verrouillage et la méthode d'agrégation des résultats.

## Que l'acceptation protège chaque route

Enregistrez les pires performances d'un canal lorsque deux canaux sont démarrés en même temps, un canal est déconnecté et reconnecté, et un canal rencontre soudainement une image complexe. Après avoir convenu du taux d'achèvement minimum et de la limite supérieure de délai pour chaque canal, le débit total est utilisé pour comparer différentes solutions de planification.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Questions connexes

- [Pourquoi un NPU Rockchip peut afficher 30 images/s avec du retard](/fr/articles/rockchip-npu-fps-latency-queue/)
- [Deux images de caméras Orange Pi correspondent-elles au même instant ?](/fr/articles/orange-pi-two-camera-time-pairing/)
