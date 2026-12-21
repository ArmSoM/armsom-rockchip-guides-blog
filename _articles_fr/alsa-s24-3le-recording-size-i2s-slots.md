---
title: Pourquoi deux enregistrements PCM 24 bits de dix secondes diffèrent-ils de 960 000 octets ?
description: Sur une carte audio RK3308, distinguez la précision, la largeur de stockage ALSA et les créneaux I²S.
excerpt: Sur une carte audio RK3308, distinguez la précision, la largeur de stockage ALSA et les créneaux I²S.
translation_key: alsa-s24-3le-recording-size-i2s-slots
slug: alsa-s24-3le-recording-size-i2s-slots
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308
- ALSA
- I2S
image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image_alt: La largeur de stockage détermine la taille de dix secondes de PCM stéréo à 48 kHz.
---

## Fixer le format du fichier

Prenons du PCM stéréo entrelacé sans en-tête, à 48 kHz pendant exactement dix secondes. Chaque canal contient 480 000 échantillons. S24_3LE les compacte sur trois octets ; S24_LE place 24 bits utiles dans un conteneur de quatre octets. La précision audio peut être identique.

## Calculer séparément octets et horloges

Le premier fichier occupe 2 880 000 octets et le second 3 840 000. Avec deux créneaux physiques de 32 bits par trame, un LRCLK de 48 kHz correspond à un BCLK de 3,072 MHz. Une différence de rangement côté application ne suffit pas pour déduire un changement sur la broche.

![La largeur de stockage détermine la taille de dix secondes de PCM stéréo à 48 kHz.](/assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp)

*La largeur de stockage détermine la taille de dix secondes de PCM stéréo à 48 kHz.*

```text
48000 × 2 × 10 = 960000 samples
S24_3LE     960000 × 3 B = 2880000 B
S24_LE      960000 × 4 B = 3840000 B
BCLK        48000 × 2 slots × 32 bits = 3072000 Hz
```

## Vérifier une capture P2 Pro

Consignez le périphérique PCM, le format négocié, le nombre de canaux et la fréquence. Un greffon ALSA peut convertir le format. Comparez les données brutes ou tenez compte du conteneur WAV. Si la durée diffère aussi, vérifiez les trames et les dépassements avant de choisir le pas de lecture.

Pendant la capture matérielle, comparez le fichier `/proc/asound/card*/pcm*c/sub*/hw_params` correspondant avec la demande de l’application. Identifiez d’abord la carte et le sous-flux actifs. Un flux fermé ne fournit pas ces réglages.

**Comment contrôler le script avec une seconde d’enregistrement ?**

Enregistrez exactement 48 000 trames stéréo à 48 kHz en PCM brut. À trois octets par échantillon et par canal, on obtient 288 000 octets. Avec un conteneur de quatre octets, on obtient 384 000 octets. Pour un WAV, comparez la taille du bloc data.

## Sources et lectures complémentaires

- [ALSA · PCM formats](https://www.alsa-project.org/alsa-doc/alsa-lib/group___p_c_m.html)
- [ASoC · Digital audio interfaces](https://docs.kernel.org/sound/soc/dai.html)
- [ArmSoM · P2 Pro](https://docs.armsom.org/armsom-p2pro)
- [Linux · ALSA proc files](https://docs.kernel.org/sound/designs/procfile.html)
- [Horloges et chemins audio RK730: PLL, I2S, sidetone et I2C](/fr/articles/rk730-clocks-audio-i2c/)
