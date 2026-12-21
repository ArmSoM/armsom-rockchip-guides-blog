---
title: Brancher une source vidéo sur l’entrée HDMI de l’Orange Pi 5 Plus
description: Connectez l'ordinateur portable à la sortie HDMI de la carte de développement, et les deux extrémités envoient, donc naturellement l'image capturée ne sera pas générée.
excerpt: Connectez l'ordinateur portable à la sortie HDMI de la carte de développement, et les deux extrémités envoient, donc naturellement l'image capturée ne sera pas générée. Lorsque vous utilisez Orange Pi 5 Plus pour la capture de conférence, la première étape consiste à identifier l'entrée HDMI à partir du schéma de la carte. Lorsque vous passez à une autre carte Rockchip, vous devez également vérifier si ce modèle mène réellement au récepteur.
translation_key: orange-pi-5-plus-hdmi-rx-capture
slug: orange-pi-5-plus-hdmi-rx-capture
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lorsque vous utilisez Orange Pi 5 Plus pour la capture de conférence, la première étape consiste à identifier l'entrée HDMI à partir du schéma de la carte. Lorsque vous passez à une autre carte Rockchip, vous devez également vérifier si ce modèle mène réellement au récepteur.

## Partir d'une source de signal contrôlable

Choisissez votre propre source de test capable de produire une séquence de synchronisation fixe et utilisez d'abord un moniteur ordinaire pour confirmer les câbles et les signaux. Connectez ensuite le port RX de la carte de développement et vérifiez si l'image cible énumère le dispositif d'acquisition et le timing d'entrée signalé par le pilote. Le numéro du nœud de collecte peut changer avec le système.

## Du verrouillage de l'extrémité de réception à la sortie du cadre d'application

Vérifiez d'abord l'entrée de verrouillage de l'extrémité de réception, puis sélectionnez le format d'acquisition pris en charge par le pilote pour enregistrer un petit nombre de trames. Lorsque votre source produit du 4K et que votre application nécessite du 1080p, vous devez comprendre où se produit la mise à l'échelle. Pour les signaux commerciaux dont le contenu est protégé, utilisez un équipement de lecture autorisé conforme et utilisez vos propres mires de test pour les tests techniques.

## Ce qui doit être enregistré sur les lieux

Conservez le périphérique source, le mode de sortie, la longueur de ligne, les résultats de détection du pilote et le format d'acquisition de l'application. Si un écran noir apparaît après le remplacement d'un ordinateur portable dans la salle de conférence, vous pouvez faire la distinction entre le mode de changement de source, la perte de verrouillage du récepteur et les modifications de configuration de l'application.

## L'acquisition HDMI confirme d'abord trois états

| étape | Preuve | Étape suivante |
| --- | --- | --- |
| Sortie de la source de signal | Mire de test d'affichage de référence | L'extrémité réceptrice sélectionne le bon port RX |
| Verrouillage du récepteur | Synchronisation d'entrée d'identification du pilote | Sélectionnez un format de collection pris en charge |
| Trame d'acquisition d'application | La mire de test peut être sauvegardée | Ajouter une mise à l'échelle ou un encodage |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Configuration officielle au niveau de la carte Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Rockchip HDMI IN avec CameraHAL3: Cordage, configuration et débogage RK628D](https://blog.armsom.org/fr/articles/069-rockchip-hdmi-in-camerahal3/)
- [Arborescence des périphériques au niveau de la carte pour Orange Pi 5 Plus](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## Questions connexes

- [NanoPC-T6 ou ArmSoM Sige7 pour la visioconférence : valider les trajets audio et vidéo](/fr/articles/friendlyelec-nanopc-t6-meeting-terminal/)
- [Du son mais aucune image sur Rockchip Android : suivre la sortie MediaCodec](/fr/articles/rockchip-android-mediacodec-output-surface/)
