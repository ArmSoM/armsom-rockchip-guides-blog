---
title: Vérifier une image Armbian avant de flasher une carte ArmSoM
description: Contrôler le fichier compressé et la signature de son éditeur avant de lancer l’écriture.
excerpt: Contrôler le fichier compressé et la signature de son éditeur avant de lancer l’écriture.
translation_key: armbian-image-sha-signature-before-flashing
slug: armbian-image-sha-signature-before-flashing
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Armbian
- SHA-256
- OpenPGP
image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image_alt: Vérification du même fichier compressé par son empreinte et sa signature détachée
---

## Identifier le bon fichier

Sur la page Armbian, choisir le modèle de carte, la branche du noyau et la version. Réunir les trois fichiers .img.xz, .sha et .asc de cette publication. Si le manifeste désigne le fichier compressé, calculer son empreinte avant décompression. Le fichier décompressé aura une autre empreinte.

## Lire les deux résultats

Remplacer le nom dans l’exemple Linux. L’utilitaire vérifie le fichier désigné dans le manifeste. GnuPG contrôle sa signature à l’aide d’une clé publique. Comparer l’empreinte complète de cette clé aux instructions officielles d’Armbian. Une somme fournie par un miroir inconnu ne suffit pas à identifier son éditeur.

```bash
image='Armbian_EXAMPLE.img.xz'
sha256sum -c "$image.sha"
gpg --verify "$image.asc" "$image"
```

![Vérification du même fichier compressé par son empreinte et sa signature détachée](/assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp)

## Traiter une différence

Si le fichier est introuvable, vérifier son nom, son répertoire et sa version. Si le nom correspond mais que la somme diffère, télécharger de nouveau la publication. Archiver nom, empreinte, clé et date. La vérification après écriture porte ensuite sur le support physique.

Si l’empreinte concorde mais que GnuPG affiche `No public key`, l’identité de l’éditeur reste à vérifier. Récupérez la clé par le canal documenté, contrôlez son empreinte et relancez la vérification sur le même fichier compressé.

## Sources et lectures complémentaires

- [Armbian · Choosing an image](https://docs.armbian.com/getting-started/choosing-an-image/)
- [GnuPG · Verifying signatures](https://gnupg.org/documentation/manuals/gnupg24/gpg.1.html)
- [ArmSoM × Armbian : du choix de l’image à votre premier projet Linux](/fr/articles/armsom-armbian-getting-started/)
