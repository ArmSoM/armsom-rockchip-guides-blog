---
title: Échec de hidl-gen sous Android sur Rockchip. Quel fichier manque ?
description: Si le journal se termine par « hidl-gen compilation failed check above errors », retrouvez la commande en échec. Ses options -r et le nom complet de l’interface donnent le chemin attendu.
excerpt: Si le journal se termine par « hidl-gen compilation failed check above errors », retrouvez la commande en échec. Ses options -r et le nom complet de l’interface donnent le chemin attendu.
translation_key: android-hidl-gen-package-root-build-error
slug: android-hidl-gen-package-root-build-error
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- HIDL
- Rockchip
image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image_alt: La racine et la version du paquet permettent de retrouver ICapture.hal.
---

## Isoler la tâche en échec

Sur une branche Android Rockchip qui utilise HIDL, les tâches parallèles entremêlent leurs messages. Repérez la sortie signalée par FAILED et le premier diagnostic de cet appel à `hidl-gen`. Notez le paquet, la version, la ligne et chaque option -r.

## Retrouver le chemin

Prenons un exemple fictif, `vendor.demo.camera@1.0::ICapture` avec `-r vendor.demo:vendor/demo/interfaces`. Remplacez `vendor.demo` par le dossier de droite et ajoutez camera, 1.0 et `ICapture.hal`. Depuis la racine des sources, vérifiez les déclarations avec le chemin réel.

![La racine et la version du paquet permettent de retrouver ICapture.hal.](/assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp)

*La racine et la version du paquet permettent de retrouver ICapture.hal.*

```bash
grep -nE -C 3 'hidl-gen|ERROR:|FAILED:' build.log
grep -nE '^[[:space:]]*(package|import)[[:space:]]' \
  vendor/demo/interfaces/camera/1.0/ICapture.hal
```

## Distinguer recherche et contrôle d’empreinte

Si le fichier existe, vérifiez la casse et la déclaration package. Pour une erreur sur un import, reprenez le calcul avec la racine du paquet importé. Si l’empreinte d’une interface figée a changé, comparez le fichier et `current.txt` avec la branche publiée.

Si les sources contiennent camera/1.1 mais que le message vise camera/1.0, cherchez qui importe encore la version 1.0 et vérifiez le manifeste du produit. Renommer le dossier 1.1 ne restaure pas le contrat de l’ancienne interface.

**Puis-je ajouter l’empreinte dans `current.txt` ?**

Vérifiez la compatibilité. Une modification incompatible d’une interface publiée exige une nouvelle version. Ajouter une empreinte peut masquer un mélange de branches.

## Documentation et articles associés

- [Configuration GMS Android Rockchip, tests de certification et dépannage](/fr/articles/265-rockchip-android-gms-configuration/)
- [AOSP · Interfaces and packages](https://source.android.com/docs/core/architecture/hidl/interfaces)
- [AOSP · Interface hashing](https://source.android.com/docs/core/architecture/hidl/hashing)
