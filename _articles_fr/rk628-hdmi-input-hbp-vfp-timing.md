---
title: Défauts HDMI sur RK628F/H. Pourquoi deux sources 1080p diffèrent-elles ?
description: Les deux sources annoncent 1920×1080 mais une seule présente des défauts en bas à gauche. Sur RK628F/H, comparez le palier arrière horizontal HBP et le palier avant vertical VFP.
excerpt: Les deux sources annoncent 1920×1080 mais une seule présente des défauts en bas à gauche. Sur RK628F/H, comparez le palier arrière horizontal HBP et le palier avant vertical VFP.
translation_key: rk628-hdmi-input-hbp-vfp-timing
slug: rk628-hdmi-input-hbp-vfp-timing
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK628F
- RK628H
- HDMI IN
- EDID
image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image_alt: Pour une largeur active de 1920 pixels, les deux valeurs HBP sont 148 et 560 pixels.
---

## Identifier le récepteur

Suivez le connecteur sur le schéma. La limite du registre concerne le RK628F/H. Pour l’entrée HDMI native du RK3588 sur W3, consultez les spécifications de son récepteur. Relevez les temporisations réelles, l’horloge pixel et l’EDID de chaque source.

## Décomposer la suppression horizontale

En progressif, retirez du total horizontal la largeur active, le palier avant et la largeur de synchronisation. Dans l’exemple fictif B, 560 pixels dépassent la limite de 511 sur neuf bits. A satisfait ce critère avec 148. Vérifiez les autres paramètres séparément.

```text
HBP = Htotal − Hactive − HFP − Hsync
A   2200 − 1920 − 88 − 44 = 148
B   2600 − 1920 − 80 − 40 = 560
9 bit → 0 … 511

VFP = Vsync_start − Vactive
```

![Pour une largeur active de 1920 pixels, les deux valeurs HBP sont 148 et 560 pixels.](/assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp)

*Pour une largeur active de 1920 pixels, les deux valeurs HBP sont 148 et 560 pixels.*

## Compter les lignes du VFP

Selon Rockchip, avec un VFP d’une ligne ou moins, un décalage entre horloges peut perturber certaines images. Gardez la source et le câble. Sélectionnez un mode éprouvé, confirmez la synchronisation et comparez les images.

Avec 1080 lignes actives en progressif et un début de synchronisation verticale à 1081, le VFP vaut une ligne. Relevez VFP et HBP séparément pour distinguer marge réduite et dépassement de registre.

**Pourquoi le nouvel EDID ne change-t-il rien ?**

Un générateur peut imposer son propre mode. Conservez l’original, faites relire l’EDID et contrôlez les valeurs mesurées au récepteur.

## Documentation et articles associés

- Rockchip · RK628F/H HDMI-IN V1.1.2 · RK-KF-YF-E06 · p. 21–22, 27
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 Documentation matérielle](https://docs.armsom.org/armsom-w3)
- [Rockchip RK628 Pour-Tous: Affichage complet, HDMI IN, Audio et Guide de débogage](/fr/articles/053-rockchip-rk628-porting/)
- [Linux · V4L2 DV timings](https://docs.kernel.org/userspace-api/media/v4l/vidioc-g-dv-timings.html)
