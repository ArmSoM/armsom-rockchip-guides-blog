---
title: Quelle instance HAL explique une incompatibilité VINTF lors du portage Android ?
description: Suivre la première exigence manquante depuis la matrice du framework jusqu’au manifeste assemblé.
excerpt: Suivre la première exigence manquante depuis la matrice du framework jusqu’au manifeste assemblé.
translation_key: android-vintf-hal-instance-diagnosis
slug: android-vintf-hal-instance-diagnosis
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- VINTF
- HAL
image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image_alt: Exigence d’instance dans la matrice du framework face à la déclaration du manifeste
---

## Relever l’identité complète

Conserver les identifiants de build de system, vendor et ODM avec la première erreur. Relever paquet, version, interface et instance. Deux noms contenant camera ou audio peuvent désigner des services différents. La version du schéma VINTF est distincte de celle du HAL.

## Comparer l’exigence et la déclaration

La matrice du framework indique ce que le système attend du matériel. Le manifeste du dispositif agrège les déclarations vendor, ODM et les fragments applicables. Comparer les fichiers finaux du SKU et du niveau FCM ciblés. Si default est explicitement exigée, une unique instance external ne répond pas à cette exigence.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.boot.product.hardware.sku
adb shell ls /vendor/etc/vintf
adb shell ls /odm/etc/vintf
adb shell ls /system/etc/vintf
```

![Exigence d’instance dans la matrice du framework face à la déclaration du manifeste](/assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp)

## Vérifier ensuite le service

Confirmer que les images system et vendor forment une paire prise en charge, puis lancer la vérification VINTF de la branche. Une déclaration conforme peut désigner un service qui ne démarre pas. Contrôler son inclusion, ses journaux et le nom demandé par le client.

Joignez l’entrée exigée par la matrice, la ligne correspondante du manifeste assemblé et le nom du service observé à l’exécution. On peut alors choisir entre corriger la déclaration, examiner le démarrage du service ou modifier la requête du client.

## Sources et lectures complémentaires

- [AOSP · VINTF](https://source.android.com/docs/core/architecture/vintf)
- [AOSP · Manifests](https://source.android.com/docs/core/architecture/vintf/objects)
- [AOSP · Matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules)
- [Choisir un SDK Android Rockchip: SDKs complets, SSI et GRF expliqué](/fr/articles/rockchip-android-sdk-ssi-grf-selection/)
