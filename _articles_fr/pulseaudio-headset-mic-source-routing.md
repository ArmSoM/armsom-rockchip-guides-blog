---
title: Le casque fonctionne mais Linux enregistre toujours le micro intégré
description: La lecture et la capture peuvent basculer séparément. Avec un casque-micro fiable, vérifiez la prise, les entrées disponibles puis le flux de l’application.
excerpt: La lecture et la capture peuvent basculer séparément. Avec un casque-micro fiable, vérifiez la prise, les entrées disponibles puis le flux de l’application.
translation_key: pulseaudio-headset-mic-source-routing
slug: pulseaudio-headset-mic-source-routing
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Sige7
tags:
- PulseAudio
- ALSA
- ES8388
image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image_alt: Suivez la détection de la prise jusqu’au flux de l’application en passant par les entrées.
---

## Comparer avant et après branchement

Vérifiez le contact micro et le brochage. Repérez le codec analogique dans la liste des cartes et remplacez 0 par son numéro. Relevez les valeurs avant et après insertion. Dans l’exemple ES8388, Headphone Jack et Headset Mic Jack sont distincts. Les noms dépendent du pilote.

## Repérer le flux actif

Laissez tourner l’enregistrement. Identifiez le serveur avec `pactl info`. Rapprochez la deuxième colonne de la liste courte `source-outputs` des identifiants de sources. Le suffixe `.monitor` indique généralement une capture du son lu.

```bash
cat /proc/asound/cards
amixer -c 0 contents | grep -i -A 3 jack
pactl info
pactl list short sources
pactl list short source-outputs
pactl list sources
```

![Suivez la détection de la prise jusqu’au flux de l’application en passant par les entrées.](/assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp)

*Suivez la détection de la prise jusqu’au flux de l’application en passant par les entrées.*

## Trouver où la commutation échoue

Si seul le casque réagit, vérifiez le câblage et la détection du pilote. Si les deux états changent mais que le port manque, examinez le profil de carte et les routes UCM. Sous PipeWire, contrôlez aussi la politique du gestionnaire de session.

Sur une carte comme la Sige7, deux micros peuvent partager une source. Même si son identifiant reste stable, consultez Active Port dans pactl list sources.

**Pourquoi changer l’entrée par défaut ne suffit-il pas ?**

Un flux ouvert peut conserver son ancienne source. Relancez la capture, vérifiez l’identifiant et le port actif, puis parlez près de chaque micro à tour de rôle et écoutez le résultat.

## Documentation et articles associés

- Rockchip · PulseAudio V1.0.0 · RK-KF-YF-930 · p. 3–4, 7, 11–12
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [Rockchip PulseAudio: détection UCM/UCM2 et JACK](/fr/articles/181-rockchip-pulseaudio/)
- [PulseAudio · pactl](https://manpages.debian.org/trixie/pulseaudio-utils/pactl.1.en.html)
