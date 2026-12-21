---
title: 'Android affiche rockchip rk30sdk : comment identifier le SoC de la carte ?'
description: Recouper le nom du produit, les propriétés Android, le device tree chargé et la révision de carte.
excerpt: Recouper le nom du produit, les propriétés Android, le device tree chargé et la révision de carte.
translation_key: rk30sdk-android-model-soc-identity
slug: rk30sdk-android-model-soc-identity
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- rk30sdk
- Device Tree
image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image_alt: 'Trois sources à recouper : nom du produit, arbre chargé et nomenclature de la carte'
---

## Conserver les identifiants bruts

Le modèle affiché peut provenir de la configuration de compilation. Si rk30sdk apparaît, relever modèle, plateforme, empreinte du build et marquage du circuit. Les versions récentes peuvent renseigner ro.soc.model. Une valeur vide sur une ancienne image ne permet pas d’identifier le SoC.

## Lire le device tree actif

À la racine, compatible contient des chaînes séparées par un octet nul, généralement de la carte précise vers des familles plus générales. L’exemple les affiche ligne par ligne lorsque la lecture est autorisée. Cet arbre décrit le matériel attendu par le firmware ; un portage peut charger le mauvais arbre.

```bash
adb shell getprop ro.product.model
adb shell getprop ro.board.platform
adb shell getprop ro.soc.model
adb shell getprop ro.build.fingerprint
adb exec-out cat /sys/firmware/devicetree/base/compatible | tr '\000' '\n'
```

![Trois sources à recouper : nom du produit, arbre chargé et nomenclature de la carte](/assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp)

## Retrouver les documents matériels

Utiliser référence d’assemblage, révision PCB et nomenclature pour trouver le schéma correspondant. Comparer avec l’arbre et la propriété SoC. Consigner à part l’étiquette du produit, la plateforme déclarée et le composant confirmé. Résoudre les divergences avant de choisir le manuel.

Si deux cartes affichent rk30sdk mais portent des révisions de PCB différentes, ouvrez deux fiches. Les propriétés Android et l’arbre de périphériques peuvent provenir du même paquet logiciel. Recoupez avec la référence effectivement montée sur chaque carte.

## Sources et lectures complémentaires

- [Android · Build.MODEL / SOC_MODEL](https://developer.android.com/reference/android/os/Build)
- [Linux · Devicetree usage model](https://docs.kernel.org/devicetree/usage-model.html)
- [Rockchip Android Récupération Guide du développeur](/fr/articles/248-rockchip-android-recovery/)
