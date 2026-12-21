---
title: Pourquoi une bibliothèque ARM64 pour Rockchip Linux ne suffit pas dans un APK Android
description: Le même jeu d'instructions CPU n'est qu'une condition de compatibilité binaire.
excerpt: Le même jeu d'instructions CPU n'est qu'une condition de compatibilité binaire. Les bibliothèques C d'Android, les éditeurs de liens dynamiques, les niveaux d'API NDK et les règles d'empaquetage APK diffèrent de ceux des distributions Linux de bureau. Lors de l'intégration croisée pour RKNN ou d'autres bibliothèques natives, vous devez choisir respectivement la version cible officielle.
translation_key: rockchip-android-linux-aarch64-so
slug: rockchip-android-linux-aarch64-so
lang: fr
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Les bibliothèques C d'Android, les éditeurs de liens dynamiques, les niveaux d'API NDK et les règles d'empaquetage APK diffèrent de ceux des distributions Linux de bureau. Lors de l'intégration croisée pour RKNN ou d'autres bibliothèques natives, vous devez choisir respectivement la version cible officielle.

## Lisez d'abord les dépendances de la bibliothèque

Utilisez readelf -h et readelf -d sur la machine de développement pour vérifier le type de machine et les bibliothèques partagées requises. Si une bibliothèque pour la glibc est mélangée à la version Android, la modification du nom du fichier ne modifiera pas la dépendance. Vérifiez le répertoire ABI et le nombre réel de bits de processus dans l'APK, et confirmez que les bibliothèques dépendantes sont complètes.

## Faites une expérience plus petite que l'application complète

Laissez d'abord la méthode JNI minimale charger la bibliothèque cible et renvoyer la version, puis ajoutez une entrée fixe pour effectuer une inférence. Lorsque la bibliothèque peut être chargée mais que le périphérique ne peut pas être ouvert, l'étape suivante consiste à vérifier les périphériques exposés par l'image cible et les chemins d'appel autorisés. Il n'est pas nécessaire de modifier à plusieurs reprises le nom du fichier APK.

## Correction de deux ensembles de catalogues de livraison

Regroupez les fichiers d'en-tête Linux et Android, les bibliothèques d'exécution, les exemples et les informations de licence par cible. L'enregistrement de la version requise du système, de l'ABI de l'application et de l'image cible permet à l'intégrateur de déterminer quel ensemble de fichiers doit être obtenu à partir du répertoire.

## Vérifiez les bibliothèques natives qui doivent être transplantées sur la machine de développement

~~~sh
readelf -h ./libexample.so
readelf -d ./libexample.so
~~~

Remplacez ./libexample.so par la bibliothèque partagée à vérifier.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [ABI pris en charge par Android NDK](https://developer.android.com/ndk/guides/abis)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## Questions connexes

- [Quelles dépendances Python réinstaller en passant du Raspberry Pi à ArmSoM ?](/fr/articles/pi-python-venv-native-extensions/)
- [Livrer un modèle RKNN avec le bon runtime Rockchip et la bonne image système](/fr/articles/rockchip-rknn-host-runtime-manifest/)
