---
title: SMB ou NFS pour partager des sources Windows et Linux sur un NAS FriendlyELEC ?
description: Le partage de photos, la fourniture d'un micrologiciel et la compilation du code source directement dans des répertoires réseau ont des exigences différentes en matière d'autorisations et de sémantique de fichiers.
excerpt: Le partage de photos, la fourniture d'un micrologiciel et la compilation du code source directement dans des répertoires réseau ont des exigences différentes en matière d'autorisations et de sémantique de fichiers. Choisissez SMB ou NFS pour les NAS NanoPi ou ArmSoM, précisez d'abord qui crée le fichier, qui exécute le programme, s'il s'appuie sur des liens symboliques et des majuscules.
translation_key: nanopi-smb-nfs-linux-build-share
slug: nanopi-smb-nfs-linux-build-share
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

Choisissez SMB ou NFS pour les NAS NanoPi ou ArmSoM, précisez d'abord qui crée le fichier, qui exécute le programme, s'il s'appuie sur des liens symboliques et des majuscules.

## Test avec un petit répertoire fourni avec le projet

Préparez des fichiers ordinaires, des scripts exécutables, des liens symboliques, des chemins plus longs et des noms chinois et anglais, et effectuez les actions de création, de lecture et de renommage attendues du côté Windows et Linux. Propriétaire de l’enregistrement, autorisations, horodatage et représentation du nom de fichier. Deux ordinateurs peuvent voir le répertoire, ce qui prouve seulement que l'entrée commune est accessible.

## Changer une variable à la fois

Client fixe, stockage et réseau, comparez d'abord les protocoles, puis comparez les paramètres de montage. Les versions de code source sont affectées par les allers-retours des métadonnées, tandis que la distribution du micrologiciel met davantage l'accent sur les lectures continues. En chronométrant séparément la construction complète et la copie de la balle, cette dernière ne peut pas prédire la première.

## Définir des règles pour les conflits d'écriture

Si le même répertoire est ouvert via deux protocoles en même temps, vérifiez le mappage des autorisations, le verrouillage des fichiers et la cohérence de la sauvegarde. Pour les scénarios axés sur la version du micrologiciel, la génération peut être réalisée localement et seuls les produits sont placés dans le répertoire partagé afin de réduire les coûts de maintenance provoqués par la sémantique des fichiers multiplateformes.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel de configuration Samba](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [Documentation de gestion NFS du noyau Linux](https://docs.kernel.org/admin-guide/nfs/index.html)

## Questions connexes

- [NAS Orange Pi lent dans les albums photo : que mesurer avant de passer au Sige7 ?](/fr/articles/orange-pi-smb-fast-big-slow-small/)
- [Pourquoi un NAS NanoPi peut remplir son disque système si le disque USB manque](/fr/articles/nanopi-usb-nas-missing-mount/)
