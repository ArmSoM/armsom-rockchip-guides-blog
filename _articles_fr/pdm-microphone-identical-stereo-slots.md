---
title: Deux voies PDM identiques. Le second micro fonctionne-t-il ?
description: Un fichier WAV stéréo issu du module audio externe du P2 Pro confirme la présence de deux canaux. Pour vérifier les deux micros, déplacez la source et observez la ligne de données.
excerpt: Un fichier WAV stéréo issu du module audio externe du P2 Pro confirme la présence de deux canaux. Pour vérifier les deux micros, déplacez la source et observez la ligne de données.
translation_key: pdm-microphone-identical-stereo-slots
slug: pdm-microphone-identical-stereo-slots
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- PDM
- P2 Pro
- SDI
image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image_alt: Les micros pilotent DATA à tour de rôle. Z indique une haute impédance.
---

## Écarter une copie logicielle

Enregistrez deux canaux bruts sans mixage, duplication mono ni traitement. Approchez une enceinte de A puis de B. Vérifiez si la voie dominante change. Comparez aussi les paires d’échantillons sur les passages actifs. Un silence identique apporte peu d’information.

Cet exemple lit cinq secondes de `stereo.wav` en PCM stéréo 16 bits et compte les paires égales hors doubles zéros. Si le dénominateur est nul, refaites la prise.

```python
import wave
from struct import iter_unpack

with wave.open("stereo.wav", "rb") as w:
    if (w.getnchannels(), w.getsampwidth()) != (2, 2):
        raise ValueError("16-bit PCM stereo WAV required")
    data = w.readframes(w.getframerate() * 5)
pairs = list(iter_unpack("<hh", data))
active = [(a, b) for a, b in pairs if a or b]
print("L == R", sum(a == b for a, b in active), "/", len(active))
```

## Un créneau vide peut contenir un signal

Sur une ligne DATA commune, les micros utilisent des sélections L/R opposées et pilotent chacun leur créneau. Si un micro manque ou présente une mauvaise soudure, la ligne à haute impédance peut garder son niveau précédent. Le récepteur relit alors le même bit.

![Les micros pilotent DATA à tour de rôle. Z indique une haute impédance.](/assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp)

*Les micros pilotent DATA à tour de rôle. Z indique une haute impédance.*

## Retrouver le composant concerné

Vérifiez les fronts et fenêtres de données dans la fiche du micro. Comparez CLK, DATA, sélection et soudures avec une carte fonctionnelle. Le guide évoque une charge de décharge de 2,2 kΩ pour le contrôle en usine. Vérifiez le courant admissible et la marge temporelle avant essai sur prototype.

Si les deux positions donnent 120000 / 120000, enregistrez en amont de l’application. Des voies brutes distinctes orientent vers le routage logiciel. Si tout coïncide encore, vérifiez le pilotage de DATA par le second micro. Quelques égalités ne prouvent pas une mauvaise soudure.

**Les voies sont différentes mais inversées ?**

Associez chaque position à son indice de capture. `LR_CH_EX` agit sur tous les chemins SDI, même si une seule paire est inversée.

## Documentation et articles associés

- Rockchip PDM 接口硬件应用指南 V1.1 · p. 5–6 · Document en révision. Vérifiez la dernière édition et les fiches des composants avant validation.
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Documentation matérielle](https://docs.armsom.org/armsom-p2pro)
- [Tableau de microphones RK3308 : analogique, I2S, PDM et loopback](/fr/articles/rk3308-audio-array-hardware-design/)
