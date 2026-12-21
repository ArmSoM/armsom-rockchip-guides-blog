---
title: Pourquoi le son Bluetooth d’un Orange Pi change à l’activation du microphone
description: Lorsqu'une paire de casques Bluetooth est utilisée pour la lecture de musique et la voix bidirectionnelle, le système peut sélectionner différents profils audio.
excerpt: Lorsqu'une paire de casques Bluetooth est utilisée pour la lecture de musique et la voix bidirectionnelle, le système peut sélectionner différents profils audio. Pour constater un changement dans la qualité sonore, vérifiez d'abord le mode sélectionné avant et après l'activation du microphone, puis étudiez les services d'encodage et audio côté Orange Pi ou ArmSoM. La simple augmentation du taux d'échantillonnage ne modifie pas nécessairement la liaison sans fil.
translation_key: orange-pi-bluetooth-audio-profile-switch
slug: orange-pi-bluetooth-audio-profile-switch
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Pour constater un changement dans la qualité sonore, vérifiez d'abord le mode sélectionné avant et après l'activation du microphone, puis étudiez les services d'encodage et audio côté Orange Pi ou ArmSoM. La simple augmentation du taux d'échantillonnage ne modifie pas nécessairement la liaison sans fil.

## Laisser les changements se produire à un moment contrôlable

Commencez par lire uniquement de la musique locale, notez le périphérique de sortie et le profil sélectionné, puis démarrez le programme qui nécessite un microphone. Observez s'il passe de la lecture unidirectionnelle de haute qualité au mode d'appel. Si le changement de qualité sonore est synchronisé avec le commutateur, continuez à vérifier les configurations prises en charge par le casque et la pile audio locale.

## Exclure les deux autres chemins

Utilisez un périphérique audio filaire ou USB pour effectuer le même test d'enregistrement et de lecture afin de vérifier si l'application réduit d'elle-même la fréquence d'échantillonnage. Si seule l'extrémité sans fil émet des sons intermittents, vérifiez les interférences de fréquence radio, la distance et la mise en mémoire tampon de lecture. Le rétrécissement persistant de la bande et le bégaiement intermittent doivent être enregistrés séparément.

## Livré conformément à l'usage prévu

Le terminal de musique de fond peut utiliser un chemin de lecture fixe. Les terminaux qui nécessitent une voix bidirectionnelle doivent vérifier la clarté de la voix, l'écho et le retard en mode d'appel réel. Veuillez noter clairement les modèles et modes de casque pris en charge pour faciliter la reproduction après-vente.

## Vérifiez l'état de la connexion du casque sur le système sur lequel PipeWire est installé.

~~~sh
wpctl status
bluetoothctl show
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Configuration officielle au niveau de la carte Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Pile de protocole Bluetooth officielle BlueZ](https://github.com/bluez/bluez)

## Questions connexes

- [Vérifier l’ordre des canaux d’un réseau de microphones porté du Raspberry Pi vers ArmSoM](/fr/articles/pi-usb-audio-alsa-channel-map/)
- [Orange Pi émet du son en HDMI mais pas au casque : suivre le routage audio sous Linux](/fr/articles/orange-pi-hdmi-analog-audio-routing/)
