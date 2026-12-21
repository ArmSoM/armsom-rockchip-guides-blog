---
title: "Réseau de microphones sur ArmSoM P2 Pro : quel micro alimente chaque canal ALSA ?"
description: "Identifier le périphérique et son format matériel, puis associer chaque microphone au canal correspondant dans un enregistrement WAV multipiste."
excerpt: "Identifier le périphérique et son format matériel, puis associer chaque microphone au canal correspondant dans un enregistrement WAV multipiste."
translation_key: "p2pro-alsa-input-channel-map"
slug: "p2pro-alsa-input-channel-map"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["P2pro"]
tags: ["P2 Pro", "RK3308B-S", "ALSA", "audio"]
image: "/assets/rk3308bs/p2pro-layout.webp"
social_image: "/assets/rk3308bs/p2pro-layout.webp"
social_image_alt: "Implantation et connecteurs de l’ArmSoM P2 Pro"
---

Avant la formation de faisceaux ou l’estimation de direction, identifiez le micro relié à chaque canal WAV. Tous les vumètres peuvent bouger même si les canaux sont permutés. Sur le P2 Pro, joignez au résultat la révision de la carte, le brochage et le faisceau utilisé. Le connecteur audio fournit des entrées micro ; la géométrie du réseau dépend du montage. [Interfaces audio du P2 Pro](https://docs.armsom.org/armsom-p2pro)


![Implantation et connecteurs de l’ArmSoM P2 Pro](/assets/rk3308bs/p2pro-layout.webp)

## Interroger les capacités de l’entrée

Lancez `arecord -l` et repérez l’interface de capture embarquée parmi les périphériques USB éventuels. Remplacez `hw:0,0` par les bons numéros de carte et de périphérique. La seconde commande affiche les contraintes matérielles, même si le format demandé par défaut est ensuite refusé.

```bash
arecord -l
arecord -D hw:0,0 --dump-hw-params -d 1 -t raw /dev/null
```

Relevez le nombre de canaux, la fréquence d’échantillonnage et le format. Si la capture quatre canaux en 48 kHz sur 16 bits signés est acceptée, essayez `arecord -D hw:0,0 -c 4 -r 48000 -f S16_LE -d 10 take.wav`. Si le périphérique exige davantage de canaux à l’ouverture, enregistrez dans ce mode et sélectionnez les entrées câblées lors de l’analyse. Conservez les prises brutes. [Code et manuel d’arecord (ALSA)](https://github.com/alsa-project/alsa-utils/tree/master/aplay)

## Solliciter un micro à la fois

Repérez les positions A à D. Gardez le gain et le niveau sonore constants. Enregistrez une plage calme, puis approchez la même source successivement de chaque micro pendant des intervalles notés. Séparez les canaux dans un éditeur multipiste et comparez leur élévation par rapport à leur propre bruit de fond. Le son se propageant dans la pièce, les micros voisins réagiront aussi.

| Observation | Interprétation ou vérification |
| --- | --- |
| Pendant la plage A, le canal WAV 3 est systématiquement le plus fort | Noter A → 3, inverser l’ordre de stimulation de A et B et répéter. |
| Un seul canal varie pendant toute la prise | Vérifier le périphérique de capture, le routage du mélangeur et le câblage. |
| Deux formes d’onde sont presque identiques échantillon par échantillon | Vérifier la duplication mono, le remixage par un greffon et la sélection des canaux dans l’application. |
| Une entrée sature ou reste au niveau du bruit de fond | Vérifier son gain, le raccordement du micro et son alimentation. |

Enregistrez la correspondance validée avec la configuration de la carte son. Si l’algorithme dépend de la phase ou de la polarité, effectuez une mesure distincte avec une source commune et une référence adaptée. [Projets vocaux sur P2 Pro](/fr/articles/p2pro-voice-audio-applications/)
