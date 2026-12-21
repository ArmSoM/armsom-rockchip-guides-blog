---
title: Dérive audio sur ArmSoM P2 Pro. Quel écart entre deux enregistrements en une minute ?
description: Deux pistes commencent avec 50 ms de décalage et divergent encore de 3 ms en une minute. Mesurer l’intervalle entre deux sons communs élimine le décalage initial.
excerpt: Deux pistes commencent avec 50 ms de décalage et divergent encore de 3 ms en une minute. Mesurer l’intervalle entre deux sons communs élimine le décalage initial.
translation_key: p2-pro-audio-clock-drift-two-markers
slug: p2-pro-audio-clock-drift-two-markers
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- P2 Pro
- RK3308
- ALSA
image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image_alt: Une fois les premiers repères alignés, B compte 144 trames supplémentaires au second repère.
---

## Enregistrer deux sons brefs

A désigne l’entrée du P2 Pro et B un enregistreur USB indépendant. Réglez les deux à 48 kHz. Sans bouger la source ni les micros, jouez deux sons à environ une minute d’intervalle. Repérez leur début de la même manière sur chaque piste. Une trame stéréo regroupe les deux canaux.

## Calculer chaque intervalle

Dans l’exemple, les repères de A sont aux trames 4 800 et 2 884 800, ceux de B aux trames 7 200 et 2 887 344. L’écart initial vaut 2 400 trames. Sur l’intervalle, B compte 144 trames de plus, soit 3 ms à 48 kHz ou +50 ppm par rapport à A.

![Une fois les premiers repères alignés, B compte 144 trames supplémentaires au second repère.](/assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp)

*Une fois les premiers repères alignés, B compte 144 trames supplémentaires au second repère.*

```python
rate = 48_000
a = 2_884_800 - 4_800
b = 2_887_344 - 7_200
delta = b - a
print(delta)                    # 144
print(delta * 1_000 / rate)     # 3.0 ms
print(delta * 1_000_000 / a)    # 50.0 ppm
```

## Ajouter un repère intermédiaire

Après alignement initial, un écart proche de 72 trames à 30 secondes est compatible avec une dérive régulière. En cas de saut, cherchez les événements `xrun` d’ALSA, les pertes de trames et les reconnexions. Aligner le début corrige uniquement le décalage fixe.

Si l’écart reste à +50 ppm, 30 ms s’ajoutent au décalage initial en dix minutes. Reprenez la mesure sur dix minutes pour vérifier si le court extrait permet de prévoir la dérive réelle.

**L’oscillateur USB est-il trop rapide ?**

La mesure donne un écart relatif. PipeWire peut déjà rééchantillonner le signal. Vérifiez le trajet, les conversions et la référence de temps avant de conclure.

## Documentation et articles associés

- [ArmSoM P2 Pro · Page produit](https://www.armsom.org/p2pro) · [Documentation matérielle](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM P2 Pro: capture de microphone, interaction vocale et audio réseau](/fr/articles/p2pro-voice-audio-applications/)
- [ALSA · PCM](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)
- [PipeWire · Clock and resampling](https://docs.pipewire.org/page_man_pipewire-props_7.html)
