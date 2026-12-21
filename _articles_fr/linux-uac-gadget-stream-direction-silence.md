---
title: Périphérique audio USB reconnu mais muet. Suivre les flux UAC IN et OUT
description: Pourquoi la lecture sur un hôte Linux Sige5 déclenche-t-elle une capture côté périphérique ? Les directions USB se lisent depuis l’hôte.
excerpt: Pourquoi la lecture sur un hôte Linux Sige5 déclenche-t-elle une capture côté périphérique ? Les directions USB se lisent depuis l’hôte.
translation_key: linux-uac-gadget-stream-direction-silence
slug: linux-uac-gadget-stream-direction-silence
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige5
tags:
- USB Audio
- UAC
- ALSA
image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image_alt: Les directions UAC dépendent de l’hôte. En lecture, le périphérique reçoit les données.
---

## Suivre les échantillons

En lecture, l’hôte envoie les données par OUT. Le périphérique les lit et alimente sa sortie locale. En enregistrement, l’hôte reçoit par IN le signal du micro distant. L’exemple Rockchip pour RV1126/RV1109 sous Linux 4.19 nomme le premier trajet `UAC_STREAM_RECORD`. Les noms varient selon le BSP.

## Tester chaque sens séparément

Listez séparément les périphériques de lecture et de capture. Adaptez les numéros de carte et de périphérique. Lisez à faible volume un fichier stéréo 48 kHz, puis enregistrez cinq secondes sous un nouveau nom. Cet exemple suppose une capture stéréo. Vérifiez les formats acceptés.

```bash
aplay -l
arecord -l
aplay -D hw:1,0 probe-48k-stereo.wav
arecord -D hw:1,0 -f S16_LE -r 48000 -c 2 -d 5 -t wav uac-test.wav
```

![Les directions UAC dépendent de l’hôte. En lecture, le périphérique reçoit les données.](/assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp)

*Les directions UAC dépendent de l’hôte. En lecture, le périphérique reçoit les données.*

## Vérifier événements et données

Comparez `STREAM_DIRECTION` et `STREAM_STATE` à la fréquence, au nombre de canaux et à la résolution. Si OUT reste muet, recherchez des échantillons non nuls à la lecture USB et vérifiez le trajet du haut-parleur. Pour IN, écoutez le micro avant USB.

Cinq secondes à 48 kHz en stéréo 16 bits donnent 960 000 octets PCM plus l’en-tête WAV. Un fichier de taille correcte peut contenir uniquement des zéros. Vérifiez le niveau et écoutez.

**La détection garantit-elle les deux sens ?**

Un microphone seul peut n’offrir aucune sortie de lecture. Comparez les deux listes.

## Documentation et articles associés

- Rockchip · Linux UAC App V1.1.0 · RK-KF-YF-527 · p. 4–9, 17, 20–21
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [Rockchip USB Gadget UAC: Configuration audio, tests et descripteurs de périphérique](/fr/articles/163-rockchip-usb-gadget-uac/)
- [ALSA · aplay / arecord](https://manpages.debian.org/bookworm/alsa-utils/aplay.1.en.html)
