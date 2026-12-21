---
title: 'NAS Orange Pi lent dans les albums photo : que mesurer avant de passer au Sige7 ?'
description: La copie d'un film implique une transmission continue, et l'ouverture de milliers de photos implique également une traversée de répertoires, des vignettes, des requêtes d'autorisation et une mise en cache client.
excerpt: La copie d'un film implique une transmission continue, et l'ouverture de milliers de photos implique également une traversée de répertoires, des vignettes, des requêtes d'autorisation et une mise en cache client. Si le NAS Orange Pi est lent uniquement lors de la navigation dans les photos, recherchez d'abord où se passe l'attente, puis décidez de mettre à niveau le réseau, le disque ou de remplacer la carte mère.
translation_key: orange-pi-smb-fast-big-slow-small
slug: orange-pi-smb-fast-big-slow-small
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Si le NAS Orange Pi est lent uniquement lors de la navigation dans les photos, recherchez d'abord où se passe l'attente, puis décidez de mettre à niveau le réseau, le disque ou de remplacer la carte mère.

## Préparer trois entrées

Testez un seul gros fichier, une collection de petits fichiers de même capacité totale dans le même répertoire partagé, et parcourez uniquement le répertoire sans ouvrir le fichier. Enregistrez l’heure d’achèvement et le type de client. Essayez de désactiver ou d'activer les miniatures une fois pour observer l'impact de la génération d'aperçus sur votre expérience.

## Isoler le serveur et le client

Lisez le même répertoire localement sur le serveur, comparez le temps d'énumération des fichiers, puis modifiez un client auquel accéder. Si la machine locale est également lente, vous devez faire attention au disque, aux métadonnées et aux tâches simultanées. S'il n'est lent que sur un certain client, vérifiez l'index, l'analyse antivirus et le cache de prévisualisation.

## Faire la même acceptation que l'action de l'utilisateur

Enregistrez le temps nécessaire pour ouvrir la page d'accueil de l'album, passer à l'écran suivant et copier l'ensemble des photos, et vérifiez également si la sauvegarde en arrière-plan occupe le disque. Prendre ce temps pour retester la configuration candidate Sige7 peut mieux expliquer l'expérience que comparer la valeur maximale du port réseau unique des deux cartes.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel de configuration Samba](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7](https://blog.armsom.org/fr/articles/armsomnas-sige7-portable-nas/)

## Questions connexes

- [SMB ou NFS pour partager des sources Windows et Linux sur un NAS FriendlyELEC ?](/fr/articles/nanopi-smb-nfs-linux-build-share/)
- [Préparer un NAS à deux disques sur Raspberry Pi 5 ou ArmSoM Sige7](/fr/articles/pi5-sige7-nas-wiring/)
