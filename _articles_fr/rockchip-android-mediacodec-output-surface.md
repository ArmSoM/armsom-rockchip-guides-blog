---
title: 'Du son mais aucune image sur Rockchip Android : suivre la sortie MediaCodec'
description: Un son normal peut exclure certains problèmes d'entrée, mais il ne peut pas prouver que le décodage vidéo, la conversion des couleurs et les chemins d'affichage de la Surface sont normaux.
excerpt: Un son normal peut exclure certains problèmes d'entrée, mais il ne peut pas prouver que le décodage vidéo, la conversion des couleurs et les chemins d'affichage de la Surface sont normaux. Lors du portage de lecteurs sur des appareils Rockchip Android, vous devez commencer par les composants du codec et les cibles de sortie réellement sélectionnés par l'application.
translation_key: rockchip-android-mediacodec-output-surface
slug: rockchip-android-mediacodec-output-surface
lang: fr
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors du portage de lecteurs sur des appareils Rockchip Android, vous devez commencer par les composants du codec et les cibles de sortie réellement sélectionnés par l'application.

## Enregistrez les faits de base d'une lecture

Enregistrez le type MIME de la vidéo, la résolution, le profil, le nom réel du codec et si la sortie est sur Surface ou lue à partir du tampon par l'application. Sélectionnez un court clip parmi les capacités du système comme référence. L'exemple MPP de la même puce sous Linux peut être joué, mais il ne peut être utilisé que comme indice sur les capacités matérielles.

## Rechercher l'affichage le long de la première image

Confirmez si le changement de format de sortie est reçu, si le tampon de sortie est obtenu et si le rendu est requis lors de la libération du tampon. Le cycle de vie de Surface peut changer lorsque vous faites pivoter l’écran, passez en arrière-plan ou reconstruisez la page. Jouez sans changer de page au préalable, puis répétez l'action de changement.

## Vérifiez la récupération au lieu de simplement regarder la première

Poursuite de la pause de test, reprise avant et arrière, commutation d'écran horizontale et verticale et seconde lecture. Faites correspondre chaque création et destruction de surface au premier enregistrement d’image. De cette manière, on peut distinguer deux types de problèmes : la vidéo n'est pas supportée et l'image est perdue après la restauration de l'interface.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Android MediaCodec API](https://developer.android.com/reference/android/media/MediaCodec)
- [Exemples de MPP et de codecs Rockchip](https://github.com/rockchip-linux/mpp)

## Questions connexes

- [Une vidéo 4K est fluide sur Orange Pi, l’autre saccade : comparer les flux](/fr/articles/orange-pi-4k-codec-profile-limit/)
- [NanoPC-T6 ou ArmSoM Sige7 pour la visioconférence : valider les trajets audio et vidéo](/fr/articles/friendlyelec-nanopc-t6-meeting-terminal/)
