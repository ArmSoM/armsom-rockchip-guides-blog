---
title: "Migrer de RK3588 à RK3668 sous Linux – les premiers essais"
description: "Vérifiez les binaires livrés, mesurez la charge de la caméra sur la carte actuelle et conservez une référence pour les premiers essais sur RK3668."
excerpt: "Vérifiez les binaires livrés, mesurez la charge de la caméra sur la carte actuelle et conservez une référence pour les premiers essais sur RK3668."
translation_key: "rk3668-application-guide-rel02"
slug: "rk3668-application-guide-rel02"
lang: "fr"
date: "2026-11-06"
last_modified_at: "2026-12-24"
author: "ArmSoM"
category: "ai"
products: ["Sige7"]
tags: ["RK3588","RK3668","Linux","AArch64","MIPI CSI"]
image: "/assets/rk3668-linux/stages-fr.svg"
social_image: "/assets/rk3668-linux/stages-fr.png"
social_image_alt: "Trois essais caméra"
---

La prévisualisation tient 30 images par seconde, puis des images se perdent dès le début de l’enregistrement. Si vous changez à la fois la carte, le noyau et l’encodeur, comment isoler la cause ? Fixez d’abord un scénario reproductible sur RK3588.

L’exemple utilise une ArmSoM Sige7 sous Linux. Laissez la colonne RK3668 vide jusqu’à ce que vous puissiez répéter le test sur un échantillon. Aucune mesure de la Sige8 n’est disponible ici.

## 1. Vérifier le programme et ses bibliothèques partagées

Sur une machine Linux équipée de GNU Binutils, ouvrez le répertoire de livraison. Remplacez les chemins par ceux du programme et de la bibliothèque de la caméra. Les commandes lisent les fichiers sans les exécuter.

```bash
export LC_ALL=C
readelf -h ./bin/vision | grep -E "Class:|Machine:"
readelf -h ./lib/libcamera_vendor.so | grep -E "Class:|Machine:"
readelf -d ./bin/vision | grep NEEDED
```

Pour un binaire Arm 64 bits, cherchez à la fois **ELF64** et **AArch64**. Un processus ELF64 ne peut pas charger un module caméra ELF32. Demandez une version arm64 ou recompilez le module. Vérifiez aussi les dépendances NEEDED et les modules chargés à l’exécution.

Les en-têtes ne sont qu’un premier contrôle. Notez les versions de l’image système, du noyau, de la bibliothèque C, du moteur NPU et des pilotes.

## 2. Ajouter une charge à la fois

Exemple avec le même capteur en 1920 × 1080 à 30 i/s. Après cinq minutes de chauffe, répétez chaque essai trois fois pendant dix minutes. Gardez la scène, le modèle, la taille d’entrée, le refroidissement et l’alimentation identiques. Utilisez le même SSD et les mêmes réglages du codec.

![Trois essais caméra](/assets/rk3668-linux/stages-fr.svg)

| Essai | Étapes actives | À relever |
|:--|:--|:--|
| A | Capture | Numéros de trames manquants et cadence |
| B | A + Inférence | Longueur de file, temps d’inférence et latence p95 |
| C | B + Enregistrement | Pauses d’écriture, pertes et température maximale |

Horodatez l’arrivée de chaque image et son résultat avec la même horloge monotone. Associez-les par identifiant. Pour 95 % des images traitées, la latence est inférieure ou égale au p95. Comptez séparément les images perdues pour que leur exclusion ne masque pas les lenteurs.

## 3. Repérer le premier écart

Si A perd des images, vérifiez le mode du capteur, le pilote et les tampons. Si B et C ralentissent, chronométrez séparément le redimensionnement, la conversion des couleurs et l’inférence. Si seul C bloque, comparez la file de l’encodeur aux horodatages des écritures. Coupez l’enregistrement et répétez B avant d’incriminer le SSD.

## 4. Répéter sur la nouvelle carte

Sur le premier échantillon RK3668, testez une caméra avant d’en ajouter une deuxième. Comparez le modèle converti aux sorties du modèle initial sur les mêmes images. Fixez les seuils de précision, de latence et de pertes avant les essais. Signalez tout changement de caméra ou de pilote.

**[Télécharger la fiche de test RK3588 et RK3668 (CSV)](/assets/rk3668-linux/rk3588-rk3668-fr.csv)**

## Cartes et références

- [Caractéristiques et calendrier du RK3668](https://www.armsom.org/fr/post/rk3668-application-guide-44-tops-npu-all-9-slides-and-pdf-download)
- [Découvrir la carte ArmSoM Sige8 sur RK3668 et ses interfaces prévues](https://www.armsom.org/fr/armsom-sige8)
- [Documentation matérielle et logicielle de la Sige7](https://docs.armsom.org/armsom-sige7)
- [GNU Binutils · readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)
