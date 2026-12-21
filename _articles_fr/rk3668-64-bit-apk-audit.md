---
title: "Préparer une APK Android pour le RK3668 exclusivement 64 bits : inventorier le code natif"
description: "Examiner les bibliothèques JNI, les APK propres à chaque ABI et les exécutables embarqués avant de migrer vers le RK3668 décrit par Rockchip dans REL02."
excerpt: "Examiner les bibliothèques JNI, les APK propres à chaque ABI et les exécutables embarqués avant de migrer vers le RK3668 décrit par Rockchip dans REL02."
translation_key: "rk3668-64-bit-apk-audit"
slug: "rk3668-64-bit-apk-audit"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "android"
products: []
tags: ["RK3668", "Android", "APK", "arm64-v8a"]
image: "/assets/rk3668-rel02/en/page-4.webp"
social_image: "/assets/rk3668-rel02/en/page-4.webp"
social_image_alt: "Architecture CPU et prise en charge des applications selon RK3668 REL02"
---

Si votre application Android utilise un SDK caméra propriétaire, demandez rapidement sa version `arm64-v8a`. La présentation RK3668 Application REL02 de Rockchip décrit une plateforme exclusivement 64 bits. Recompiler un écran Java ou Kotlin ne convertit ni une bibliothèque native 32 bits ni un exécutable auxiliaire livré avec l’application. [Rockchip RK3668 Application REL02](https://blog.armsom.org/downloads/rk3668/RK3668-SoC-Application-REL02-20261009.pdf)


![Architecture CPU et prise en charge des applications selon RK3668 REL02](/assets/rk3668-rel02/en/page-4.webp)

## Examiner le paquet réellement distribué

Sur une machine de développement disposant de `unzip`, listez les bibliothèques natives de l’APK de production.

```bash
unzip -Z1 app-release.apk | grep -E '^lib/[^/]+/[^/]+\.so$' | sort
```

Comparez `lib/armeabi-v7a/` et `lib/arm64-v8a/` bibliothèque par bibliothèque. Si votre couche JNI existe dans les deux variantes mais que le fournisseur de la caméra ne livre que la première, suivez sa bibliothèque séparément. Une liste vide invite à examiner le mode de distribution. Un App Bundle peut fournir des APK spécifiques à l’ABI en plus du paquet de base. Inventoriez aussi les exécutables extraits des ressources et ceux intégrés dans l’image système. [Guide Android de migration vers le 64 bits](https://developer.android.com/google/play/requirements/64-bit)

## Contrôler les objets ELF et leurs dépendances

Dans le paquet extrait, exécutez `readelf -h lib/arm64-v8a/libcamera.so` avec le nom réel de la bibliothèque. Vérifiez la présence de `ELF64` et `AArch64`. Utilisez `readelf -d` pour relever les bibliothèques partagées marquées `NEEDED`. Distinguez les dépendances privées des bibliothèques de plateforme, dont la distribution et la visibilité diffèrent. Une couche JNI 64 bits valide ne pourra pas charger une dépendance absente.

## Tester la fonction qui déclenche le chargement du SDK

Pour chaque fonction, notez la bibliothèque, la version du fournisseur, l’ABI disponible et l’essai de réception. Pour un lecteur de codes-barres, ouvrez la caméra et décodez une étiquette connue. L’écran d’accueil peut s’afficher sans charger le SDK du scanner. Un environnement Android exclusivement 64 bits permet déjà de repérer les erreurs de paquet. Revalidez la HAL, la caméra et l’accélération sur le BSP et le matériel RK3668 correspondants dès qu’ils sont disponibles. Associez chaque résultat à l’appareil et à la version utilisés. [Guide ArmSoM de la plateforme RK3668](/fr/articles/rk3668-application-guide-rel02/)
