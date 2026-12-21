---
title: Quelles dépendances Python réinstaller en passant du Raspberry Pi à ArmSoM ?
description: requirements.txt enregistre le package et la version, mais ne peut pas transformer directement l'extension binaire de l'ancienne carte en un fichier pouvant être chargé par le nouveau système.
excerpt: requirements.txt enregistre le package et la version, mais ne peut pas transformer directement l'extension binaire de l'ancienne carte en un fichier pouvant être chargé par le nouveau système. Enregistrez d'abord la version mineure de Python, les bits système et les sources de dépendance sur la carte source, puis créez un nouvel environnement virtuel dans l'image cible. Le code source et les entrées de test peuvent être migrés avec le projet.
translation_key: pi-python-venv-native-extensions
slug: pi-python-venv-native-extensions
lang: fr
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Enregistrez d'abord la version mineure de Python, les bits système et les sources de dépendance sur la carte source, puis créez un nouvel environnement virtuel dans l'image cible. Le code source et les entrées de test peuvent être migrés avec le projet.

## Comprendre le nom d'un fichier de roue

Par exemple, cp311 et cp310 font respectivement face à des interfaces CPython différentes, et aarch64 et x86_64 représentent des architectures différentes. Même si les processeurs sont compatibles 64 bits, l'espace utilisateur réel en cours d'exécution affectera toujours les packages disponibles. Utilisez python -m pip debug --verbose pour afficher les balises acceptées par l'environnement cible.

## Séparer les échecs d'installation et les échecs de fonctionnement

Lorsque le programme d'installation indique qu'une version correspondante est introuvable, vérifiez d'abord si le package fournit la roue pour cette combinaison. Le package a été installé mais la bibliothèque partagée est manquante lors de l'importation, puis vérifiez les dépendances du système et le chemin de chargement. Pour vous connecter aux extensions GPIO, caméra ou NPU, vous devez également effectuer un véritable appel de périphérique sur la carte cible.

## Offrir un environnement reconstructible

Enregistrez la version Python, le fichier de verrouillage des dépendances, les échantillons d'entrée et la sortie attendue. Avant de déployer l'hôte ARM hors ligne, vous pouvez préparer la collection de roues sur le même système et la même architecture, puis la tester et l'installer dans un environnement propre pour éviter la compilation temporaire de dépendances volumineuses pendant la production.

## Exécuter séparément sur la carte source et la carte cible

~~~sh
uname -m
getconf LONG_BIT
python3 -VV
python3 -m pip debug --verbose
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Documentation du logiciel du système d'exploitation Raspberry Pi](https://www.raspberrypi.com/documentation/computers/os.html)
- [Balise de compatibilité de la plateforme de packaging Python](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/)
- [Description officielle de l'environnement Python du système d'exploitation Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/using-python.adoc)

## Questions connexes

- [Pourquoi une bibliothèque ARM64 pour Rockchip Linux ne suffit pas dans un APK Android](/fr/articles/rockchip-android-linux-aarch64-so/)
- [Porter une image Docker du Raspberry Pi sur Sige7 : trois vérifications](/fr/articles/pi-container-arm64-device-access/)
