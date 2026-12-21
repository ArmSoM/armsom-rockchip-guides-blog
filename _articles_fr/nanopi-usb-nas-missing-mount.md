---
title: Pourquoi un NAS NanoPi peut remplir son disque système si le disque USB manque
description: Le service partagé écrit un chemin de répertoire.
excerpt: Le service partagé écrit un chemin de répertoire. Si le disque USB initialement suspendu à ce chemin est déconnecté, l'application peut échouer ou elle peut être écrite sur le disque système dans un répertoire normal portant le même nom lors du redémarrage. Pour un petit NAS NanoPi ou ArmSoM, vérifier que le répertoire existe ne suffit pas.
translation_key: nanopi-usb-nas-missing-mount
slug: nanopi-usb-nas-missing-mount
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Si le disque USB initialement suspendu à ce chemin est déconnecté, l'application peut échouer ou elle peut être écrite sur le disque système dans un répertoire normal portant le même nom lors du redémarrage. Pour un petit NAS NanoPi ou ArmSoM, vérifier que le répertoire existe ne suffit pas.

## Vérifier le véritable objet de montage

Utilisez findmnt -T pour vérifier à quel montage appartient actuellement le répertoire partagé et enregistrer l'identification du périphérique source et du système de fichiers. Vérifiez les volumes de données attendus avant le lancement officiel du service. S'ils ne correspondent pas, l'écriture est suspendue et une alarme est émise. Le répertoire vide portant le même nom sur le disque système est l'objet le plus facilement confondu avec le disque de données.

## Pratiquer un démarrage sans disque

Dans un environnement de test de sauvegarde, arrêtez normalement, retirez le disque de données, puis redémarrez le système. Vérifiez si le service partagé refuse les écritures comme prévu et si l'espace disque système est stable. Ce processus est plus facile à reproduire en toute sécurité que de supprimer directement le disque sur lequel on écrit.

## Ne vous précipitez pas pour fusionner après la récupération

Si le répertoire sous-jacent contient des données écrites par erreur, le contenu du répertoire et le contenu du disque de données doivent être vérifiés séparément dans le cadre de la sauvegarde, puis restaurés conformément aux règles commerciales. Vérifiez ensemble les étapes manquantes de protection du disque, d'alarme et de récupération pour éviter que les fichiers sous-jacents ne soient couverts et n'occupent de l'espace pendant une longue période après le montage et la récupération.

## Vérifier à quel système de fichiers appartient réellement le répertoire partagé

~~~sh
findmnt -T /srv/share -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h /srv/share
~~~

Remplacez /srv/share par le répertoire partagé réel.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Dépendance de l'unité systemd et séquence de démarrage](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Manuel de configuration Samba](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)

## Questions connexes

- [Vérifier qu’une sauvegarde eMMC d’Orange Pi est réellement restaurable](/fr/articles/orange-pi-emmc-backup-restorability/)
- [Dimensionner l’autonomie d’un onduleur pour arrêter proprement un serveur NanoPi](/fr/articles/nanopi-ups-safe-shutdown-budget/)
