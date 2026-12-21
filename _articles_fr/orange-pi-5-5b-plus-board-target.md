---
title: 'Orange Pi 5, 5B ou 5 Plus : choisir l’image système adaptée à la carte'
description: Le suffixe du modèle de la série Orange Pi 5 est lié à l'arborescence des périphériques et à la prise en charge des périphériques.
excerpt: Le suffixe du modèle de la série Orange Pi 5 est lié à l'arborescence des périphériques et à la prise en charge des périphériques. Les 5 et 5B utilisent le RK3588S et le 5 Plus utilise le RK3588. Lorsque vous choisissez une image, vous devez rechercher la configuration officielle au niveau de la carte à partir du modèle physique. Si vous souhaitez réutiliser des applications sur ArmSoM, vous devez également resélectionner le système en fonction de votre propre type de carte.
translation_key: orange-pi-5-5b-plus-board-target
slug: orange-pi-5-5b-plus-board-target
lang: fr
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Les 5 et 5B utilisent le RK3588S et le 5 Plus utilise le RK3588. Lorsque vous choisissez une image, vous devez rechercher la configuration officielle au niveau de la carte à partir du modèle physique. Si vous souhaitez réutiliser des applications sur ArmSoM, vous devez également resélectionner le système en fonction de votre propre type de carte.

## Comparez d'abord le nom de configuration officiel

L'entrepôt de build Orange Pi fournit des fichiers de configuration pour orangepi5, orangepi5b et orangepi5plus respectivement. Alignez la sérigraphie sur la carte, le nom de la configuration et les instructions de libération de l'image. Si l'emballage d'inventaire indique uniquement « Orange Pi 5 Series », vous pouvez prendre des photos du recto et du verso, de l'emplacement de l'interface et du numéro de révision avant de le stocker.

## Comment rédiger une liste de migration

En prenant l'application de caméra comme exemple, les fichiers sources, les images de test et les programmes commerciaux du modèle de reconnaissance peuvent être conservés à tous les niveaux. Vérifiez les connexions CSI, les pilotes de capteurs, les cibles de compilation de modèles et affichez la sortie individuellement. En les écrivant dans différentes colonnes, vous pouvez voir ce qui reste après le démarrage réussi du système.

## L'acceptation ne s'arrête pas à la connexion

Démarrez d'abord l'image officielle du modèle précis, vérifiez le port réseau, le stockage et l'affichage à utiliser par le projet, puis déployez l'application. Si le candidat est Sige7, apportez simplement le même cas d'utilisation d'acceptation commerciale et remplacez la connexion au niveau du tableau et les informations de mise en miroir.

## Comment comparer les trois objectifs officiels de construction

| Modèle physique | processeur d'application | Nom de configuration officiel |
| --- | --- | --- |
| Orange Pi 5 | RK3588S | orangepi5.conf |
| Orange Pi 5B | RK3588S | orangepi5b.conf |
| Orange Pi 5 Plus | RK3588 | orangepi5plus.conf |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Configuration officielle au niveau de la carte Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Configuration officielle au niveau de la carte Orange Pi 5B](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Configuration officielle au niveau de la carte Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Arborescence des périphériques au niveau de la carte pour Orange Pi 5 Plus](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## Questions connexes

- [Porter une image orangepi-build personnalisée : distinguer application et prise en charge matérielle](/fr/articles/orange-pi-build-board-file-diff/)
- [Porter une application de vision de l’Orange Pi Zero 3 vers RKNN : que réutiliser ?](/fr/articles/orange-pi-zero3-h618-rknn-decision/)
