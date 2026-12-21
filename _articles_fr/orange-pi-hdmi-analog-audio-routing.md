---
title: 'Orange Pi émet du son en HDMI mais pas au casque : suivre le routage audio sous Linux'
description: L'audio HDMI est souvent une carte son ou un port différent de la sortie analogique intégrée.
excerpt: L'audio HDMI est souvent une carte son ou un port différent de la sortie analogique intégrée. Ce n’est pas parce que le lecteur peut produire du son que le son est envoyé à la prise casque. Lors du dépannage du terminal sur site d'Orange Pi ou d'ArmSoM, vous devez d'abord confirmer que la carte cible dispose d'une sortie analogique correspondante, puis enregistrer le chemin de lecture par défaut.
translation_key: orange-pi-hdmi-analog-audio-routing
slug: orange-pi-hdmi-analog-audio-routing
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

Ce n’est pas parce que le lecteur peut produire du son que le son est envoyé à la prise casque. Lors du dépannage du terminal sur site d'Orange Pi ou d'ArmSoM, vous devez d'abord confirmer que la carte cible dispose d'une sortie analogique correspondante, puis enregistrer le chemin de lecture par défaut.

## Localiser le port réellement utilisé par l'application

Utilisez aplay -l pour inventorier le matériel PCM. Si le système utilise PipeWire, vérifiez le périphérique par défaut et le sens du flux de l'application dans wpctl status. L'accès direct au matériel ALSA et la lecture via le service audio de bureau peuvent produire des résultats différents, alors assurez-vous de déterminer le chemin emprunté pour les tests.

## Tester le matériel et les stratégies séparément

Spécifiez les sorties HDMI et analogiques séparément à l'aide d'une tonalité de test connue à faible volume et vérifiez le commutateur de mixage, la détection de prise et le volume. Si le port spécifié a du son mais que la lecture par défaut est silencieuse, le routage par défaut ou la configuration de l'application doit être ajusté. Lorsque les deux chemins matériels échouent, revenez au pilote et à l’image.

## Remplacement à chaud avant livraison

Branchez le HDMI lors du démarrage, débranchez le HDMI après l'exécution, branchez les écouteurs et débranchez à nouveau. Documentez la priorité de sortie souhaitée, en particulier pour les écrans publicitaires sans surveillance, afin d'éviter un silence soudain sur les haut-parleurs lorsque le personnel sur site branche le moniteur.

## Afficher le routage audio de la carte son et du bureau

~~~sh
aplay -l
wpctl status
~~~

wpctl convient aux systèmes utilisant PipeWire et WirePlumber.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Outil audio de ligne de commande du projet ALSA](https://github.com/alsa-project/alsa-utils)
- [Configuration officielle au niveau de la carte Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Questions connexes

- [Pourquoi le son Bluetooth d’un Orange Pi change à l’activation du microphone](/fr/articles/orange-pi-bluetooth-audio-profile-switch/)
- [NanoPC-T6 ou ArmSoM Sige7 pour la visioconférence : valider les trajets audio et vidéo](/fr/articles/friendlyelec-nanopc-t6-meeting-terminal/)
