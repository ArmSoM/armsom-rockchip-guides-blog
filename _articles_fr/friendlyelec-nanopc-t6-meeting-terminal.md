---
title: 'NanoPC-T6 ou ArmSoM Sige7 pour la visioconférence : valider les trajets audio et vidéo'
description: Les terminaux de conférence doivent souvent collecter des images informatiques, les transmettre au moniteur et aligner le son du microphone avec les images.
excerpt: Les terminaux de conférence doivent souvent collecter des images informatiques, les transmettre au moniteur et aligner le son du microphone avec les images. Lors de l'évaluation du NanoPC-T6 et du Sige7, divisez l'entrée, l'affichage, l'audio et le réseau en quatre chemins, puis vérifiez les connecteurs et la prise en charge du système conformément aux manuels de la carte respective.
translation_key: friendlyelec-nanopc-t6-meeting-terminal
slug: friendlyelec-nanopc-t6-meeting-terminal
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors de l'évaluation du NanoPC-T6 et du Sige7, divisez l'entrée, l'affichage, l'audio et le réseau en quatre chemins, puis vérifiez les connecteurs et la prise en charge du système conformément aux manuels de la carte respective.

## Dessinez d'abord un schéma de câblage avec des instructions claires

La sortie d'affichage et l'entrée vidéo peuvent avoir une apparence similaire, et le TX, le RX et le pilote utilisés doivent être marqués. Les caméras USB sont également marquées avec la résolution de capture, l'emplacement du bus USB et la source du microphone. Si la vidéo provient de HDMI et l'audio de USB, deux domaines d'horloge seront formés.

## Vérifier la synchronisation avec clap ou slate

Frappez l'objet produisant du son dans l'écran et comparez la valeur maximale de la forme d'onde et le moment de contact avec l'écran. Enregistrez d’abord les écarts d’ouverture et répétez à la fin des sessions plus longues. L'inclinaison fixe peut être gérée par mise en mémoire tampon, l'augmentation de l'inclinaison s'apparente davantage à une dérive d'horloge.

## Définir des normes pour la configuration finale

Écrivez le temps écoulé depuis l'accès à l'ordinateur jusqu'au premier écran, la déviation audio et vidéo, le débranchement et la reconnexion et la récupération du réseau dans le même formulaire d'acceptation. Ce n'est que lorsque les deux cartes exécutent le même ensemble d'actions de conférence qu'une solution plus appropriée peut être sélectionnée en fonction de la disposition des connecteurs et de la pile logicielle.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel FriendlyELEC NanoPC-T6](https://wiki.friendlyelec.com/wiki/index.php/NanoPC-T6)
- [Rockchip HDMI IN avec CameraHAL3: Cordage, configuration et débogage RK628D](https://blog.armsom.org/fr/articles/069-rockchip-hdmi-in-camerahal3/)

## Questions connexes

- [Brancher une source vidéo sur l’entrée HDMI de l’Orange Pi 5 Plus](/fr/articles/orange-pi-5-plus-hdmi-rx-capture/)
- [Vérifier l’ordre des canaux d’un réseau de microphones porté du Raspberry Pi vers ArmSoM](/fr/articles/pi-usb-audio-alsa-channel-map/)
