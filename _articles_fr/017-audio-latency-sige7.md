---
title: 'Latence audio sur ArmSoM Sige7 : mesurez ALSA, pas les chiffres marketing'
description: Un flux de travail pratique ALSA pour les appareils audio RK3588, avec des limites claires lors de la migration de Raspberry Pi ou Jetson Nano.
translation_key: 017-audio-latency-sige7
slug: audio-latency-sige7
date: 2026-10-14
author: Rédaction ArmSoM
category: media
products:
- Sige7
tags:
- RK3588
- Sige7
- ALSA
- audio
- latence
keywords: Sige7 audio ALSA, RK3588 latence, ArmSoM audio
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Latence audio sur ArmSoM Sige7 : mesurez ALSA, pas les chiffres marketing

![Gazoduc de latence audio](/assets/017-audio-latency.svg)

Sige7 propose des chemins audio HDMI et au niveau de la carte, mais la latence de bout en bout est définie par les horloges du codec, la taille de la période ALSA, la configuration du mélangeur, la charge du planificateur et le tampon de l'application. Un nom de périphérique Raspberry Pi ALSA ou une recette Jetson PulseAudio ne constitue pas une preuve portable.

## Capturer une ligne de base {#capture-a-baseline}

```bash
aplay -l
arecord -l
arecord -D hw:0,0 -f S16_LE -r 48000 -c 2 -d 10 capture.wav
```

Enregistrez les xruns, la conversion de la fréquence d'échantillonnage et les horodatages pendant l'exécution des charges de travail du processeur, de l'affichage et du réseau. Pour un son interactif, testez le trajet complet du haut-parleur/microphone avec un bouclage électrique ou un luminaire acoustique calibré.

## Choisir la plateforme {#choosing-the-platform}

Les ressources de RK3588 CPU/GPU/NPU s'adaptent aux appareils riches en médias, mais la migration de logiciels de Jetson nécessite toujours une nouvelle couche d'intégration audio et AI. Choisissez CM5 ou Sige5 lorsque l'enveloppe d'entrée/sortie et d'alimentation RK3576 est suffisante et qu'un support plus petit est plus précieux que le débit multimédia maximal.

## Références {#references}

- [Documentation Sige7](https://docs.armsom.org/armsom-sige7)
- [Documentation de la gamme Sige](https://docs.armsom.org/sige-family-started)

## Vérifications avant publication {#pre-publication-check}

- [ ] Indiquez la fréquence d'échantillonnage, la taille de la période, le codec et la version de l'image.
- [ ] Incluez les mesures xrun et de bout en bout.
- [ ] Séparez les capacités de la carte de la latence des applications.
