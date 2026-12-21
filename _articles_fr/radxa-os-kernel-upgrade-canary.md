---
title: Tester la caméra avant de déployer un nouveau noyau sur Radxa OS ou ArmSoM
description: Pouvoir se connecter en SSH après la mise à niveau ne signifie pas nécessairement que les périphériques dédiés peuvent toujours fonctionner.
excerpt: Pouvoir se connecter en SSH après la mise à niveau ne signifie pas nécessairement que les périphériques dédiés peuvent toujours fonctionner. Les terminaux équipés de caméras s'appuient sur des pilotes de noyau, des arborescences de périphériques, des micrologiciels et des outils de l'espace utilisateur. Lors de la mise à niveau des appareils ROCK 5B ou ArmSoM, exécutez d'abord une régression commerciale complète sur un prototype du même matériel.
translation_key: radxa-os-kernel-upgrade-canary
slug: radxa-os-kernel-upgrade-canary
lang: fr
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Les terminaux équipés de caméras s'appuient sur des pilotes de noyau, des arborescences de périphériques, des micrologiciels et des outils de l'espace utilisateur. Lors de la mise à niveau des appareils ROCK 5B ou ArmSoM, exécutez d'abord une régression commerciale complète sur un prototype du même matériel.

## Laissez une ligne de base avant la mise à niveau

Enregistrez la version du noyau, la configuration de démarrage, la topologie du support, le mode réel de la caméra et une image originale. Conservez les médias ou les images qui peuvent être restaurés dans la configuration d'origine et vérifiez leur lisibilité. Les numéros des nœuds de périphérique portant le même nom peuvent être modifiés après la mise à niveau, et le script de régression doit les rechercher par identité de périphérique.

## Vérifier les changements dans l'ordre

Vérifiez l'identification du capteur, la liaison multimédia, la capture d'une seule image, la collecte continue et la récupération après le redémarrage de l'application en séquence. Si les deux premières étapes réussissent mais que la trame unique échoue, le format de négociation est enregistré. Si la capture d'écran réussit mais que l'application est vide, vérifiez si l'application utilise toujours l'ancien numéro de nœud.

## Décider s'il faut étendre le déploiement

Laissez l'équipement pilote expérimenter le démarrage hors tension, l'acquisition à long terme et la reconnexion de la caméra, puis passez au lot suivant en fonction des enregistrements. La liste de mise à niveau indique également la version récupérable et les échantillons d'acceptation commerciale pour faciliter l'exécution répétée sur des cartes de différents fabricants.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel rsetup pour Radxa OS](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)

## Questions connexes

- [Suivre le trajet d’une image de caméra Raspberry Pi sur Sige7](/fr/articles/pi-camera-to-rk-media-graph/)
- [Restaurer une passerelle FriendlyWrt sur une unité de secours : que doit contenir la sauvegarde ?](/fr/articles/nanopi-friendlywrt-restore-cold-spare/)
