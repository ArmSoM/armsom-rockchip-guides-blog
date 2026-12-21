---
title: Le bruit monte entre les mots. Isoler l’effet de l’AGC dans Rockchip VQE
description: Sur un prototype vocal P2 Pro, le ventilateur devient audible pendant les pauses. Un seul enregistrement brut permet de comparer les réglages du gain automatique.
excerpt: Sur un prototype vocal P2 Pro, le ventilateur devient audible pendant les pauses. Un seul enregistrement brut permet de comparer les réglages du gain automatique.
translation_key: rockchip-vqe-agc-noise-speech-test
slug: rockchip-vqe-agc-noise-speech-test
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- VQE
- AGC
- Audio
image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image_alt: Trois fenêtres fixes séparent parole proche, bruit de pause et voix douce.
---

## Garder la même entrée

Fixez position du micro, vitesse du ventilateur et gain analogique. Enregistrez une voix proche de 0 à 2 s, une pause de 2 à 4 s et une voix douce de 4 à 6 s. Vérifiez l’absence d’écrêtage. Si le SDK inclut VQE, gardez les mêmes réglages de réduction de bruit et d’annulation d’écho.

## Modifier uniquement le plafond

Conservez raw.wav. Exportez agc-a.wav avec les réglages actuels puis réduisez `max_gain` de 3 dB pour l’essai agc-b.wav. Compensez les retards et désactivez la normalisation. Comparez les niveaux RMS et les crêtes de la pause puis de la voix douce.

```bash
for f in raw.wav agc-a.wav agc-b.wav; do
    printf '%s\n' "$f"
    ffmpeg -hide_banner -nostats -i "$f" \
      -af 'atrim=start=2:end=4,astats=reset=0' \
      -f null -
done
```

![Trois fenêtres fixes séparent parole proche, bruit de pause et voix douce.](/assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp)

*Trois fenêtres fixes séparent parole proche, bruit de pause et voix douce.*

## Écouter les syllabes faibles

Si elles disparaissent avec le bruit, rétablissez le plafond. Examinez séparément le seuil `fRth0` et la limite d’expansion `fRth1`. Pour un gonflement en fin de mot, gardez les seuils fixes et modifiez un seul temps à la fois.

Si le niveau RMS de la pause passe de −48 à −51 dBFS et la voix douce de −32 à −35 dBFS, l’écart reste de 16 dB. La seule baisse du bruit ne démontre pas une meilleure intelligibilité.

**`max_peak` empêche-t-il la saturation ?**

La limitation est progressive. Les transitoires peuvent dépasser le seuil. Vérifiez les sommets aplatis et gardez une marge.

## Documentation et articles associés

- Rockchip · Voice Quality Enhancement (VQE) V2.0.1 · RK-KF-SF-958 · p. 6, 31–33
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Documentation matérielle](https://docs.armsom.org/armsom-p2pro)
- [Rockchip VQE: modules, interfaces et paramètres complets](/fr/articles/178-rockchip-audio-vqe/)
- [FFmpeg · astats](https://ffmpeg.org/ffmpeg-filters.html#astats)
