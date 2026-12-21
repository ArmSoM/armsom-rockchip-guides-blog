---
title: Retrouver la panique du noyau après un redémarrage Android sur Rockchip
description: Conserver les traces pstore à part du journal du nouveau démarrage pour étudier un redémarrage intermittent.
excerpt: Conserver les traces pstore à part du journal du nouveau démarrage pour étudier un redémarrage intermittent.
translation_key: android-rockchip-previous-boot-pstore
slug: android-rockchip-previous-boot-pstore
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- ramoops
- pstore
image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image_alt: La trace conservée et le journal du noyau suivant appartiennent à deux démarrages distincts
---

## Prélever les données en premier

Sur un appareil de développement autorisé, examiner /sys/fs/pstore peu après le redémarrage. Avec ramoops configuré, des fichiers dmesg-ramoops-N et des traces de console peuvent subsister. Copier les fichiers lisibles avec leur nom, l’identifiant de build et la date. N désigne un emplacement d’enregistrement.

## Distinguer les deux démarrages

Le dmesg actuel débute généralement avec le noyau en cours. Relever la première anomalie, la pile et les dernières lignes de la trace conservée. Les rapprocher du motif de redémarrage et de la console série. Le dernier pilote ayant écrit un message peut être étranger à la panne. Comparer les temps relatifs à l’intérieur de chaque démarrage.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.bootreason
adb shell ls -la /sys/fs/pstore
adb pull /sys/fs/pstore ./pstore-capture
```

![La trace conservée et le journal du noyau suivant appartiennent à deux démarrages distincts](/assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp)

## Comprendre un répertoire vide

Vérifier options du noyau, mémoire réservée, collecte automatique et droits. Une coupure franche peut effacer la RAM. Documenter les traces manquantes et conserver toute capture externe. Le journal normal du démarrage suivant ne permet pas de conclure sur le précédent.

Si seule la console a laissé une trace, notez le dernier message complet et le point de coupure. Une perte d’alimentation ou une réinitialisation par le chien de garde peut aussi interrompre brutalement le journal. Recoupez avec la cause du redémarrage.

## Sources et lectures complémentaires

- [Linux · Ramoops oops/panic logger](https://docs.kernel.org/admin-guide/ramoops.html)
- [Rockchip Android Log System: Exceptions, Gestion de la panique et des journaux](/fr/articles/258-rockchip-android-log-system/)
