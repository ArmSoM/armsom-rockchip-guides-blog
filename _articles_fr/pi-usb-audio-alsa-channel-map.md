---
title: Vérifier l’ordre des canaux d’un réseau de microphones porté du Raspberry Pi vers ArmSoM
description: Si le programme audio enregistre avec succès un WAV, cela peut seulement signifier que des données ont été entrées.
excerpt: Si le programme audio enregistre avec succès un WAV, cela peut seulement signifier que des données ont été entrées. Pour les terminaux de conférence et la localisation des sources sonores, l'ordre des canaux, la fréquence d'échantillonnage et le gain affecteront les algorithmes ultérieurs. Lors du portage d'un projet Raspberry Pi, vous devez conserver les échantillons multicanaux d'origine avant d'activer la réduction du bruit ou le gain automatique.
translation_key: pi-usb-audio-alsa-channel-map
slug: pi-usb-audio-alsa-channel-map
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Pour les terminaux de conférence et la localisation des sources sonores, l'ordre des canaux, la fréquence d'échantillonnage et le gain affecteront les algorithmes ultérieurs. Lors du portage d'un projet Raspberry Pi, vous devez conserver les échantillons multicanaux d'origine avant d'activer la réduction du bruit ou le gain automatique.

## Conditions d'échantillonnage fixes

Utilisez arecord -l pour rechercher le dispositif d'acquisition et enregistrer de courts échantillons en fonction du format, du nombre de canaux et de la fréquence d'échantillonnage réellement pris en charge par la carte son. Préférez les noms de périphériques clairs et enregistrez les paramètres pris en charge par le matériel. La conversion automatique du format peut entraîner une différence entre la configuration apparente et le format réel du côté matériel.

## Calibrage microphone par microphone

Numérotez les microphones en fonction de la position d'impression et lisez doucement les numéros en séquence à la même distance, en laissant une courte pause entre les deux. Visualisez les formes d'onde multicanaux côte à côte et enregistrez quel canal a la plus grande amplitude dans chaque période. Il est normal que la matrice présente une diaphonie. La clé réside dans la cohérence de la position de la réponse principale.

## Laisser le mappage à l'algorithme

Écrivez l'emplacement physique, l'index du canal ALSA, le gain et la version de la carte dans la configuration. Lorsque les résultats de mise en miroir apparaissent après avoir changé de carte avec le même ensemble d'algorithmes d'estimation de direction, utilisez d'abord cet audio d'étalonnage pour vérifier le mappage des canaux, puis recyclez ou ajustez l'algorithme.

## Liste du matériel d'enregistrement et des noms PCM disponibles

~~~sh
arecord -l
arecord -L
~~~

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Outil audio de ligne de commande du projet ALSA](https://github.com/alsa-project/alsa-utils)
- [Configuration matérielle et système du Raspberry Pi](https://www.raspberrypi.com/documentation/computers/configuration.html)

## Questions connexes

- [Pourquoi le son Bluetooth d’un Orange Pi change à l’activation du microphone](/fr/articles/orange-pi-bluetooth-audio-profile-switch/)
- [NanoPC-T6 ou ArmSoM Sige7 pour la visioconférence : valider les trajets audio et vidéo](/fr/articles/friendlyelec-nanopc-t6-meeting-terminal/)
