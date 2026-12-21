---
title: 'Porter une image orangepi-build personnalisée : distinguer application et prise en charge matérielle'
description: De nombreuses images produites en série sont modifiées élément par élément sur la carte de développement.
excerpt: De nombreuses images produites en série sont modifiées élément par élément sur la carte de développement. Lorsque vous vous préparez à passer d'Orange Pi à ArmSoM, recherchez d'abord où les modifications ont eu lieu. Les utilisateurs, les services, les packages métiers et les configurations par défaut peuvent souvent être réutilisés, tandis que les chaînes de démarrage, les arborescences de périphériques et les correctifs du noyau doivent être traités séparément en fonction de la carte cible.
translation_key: orange-pi-build-board-file-diff
slug: orange-pi-build-board-file-diff
lang: fr
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Lorsque vous vous préparez à passer d'Orange Pi à ArmSoM, recherchez d'abord où les modifications ont eu lieu. Les utilisateurs, les services, les packages métiers et les configurations par défaut peuvent souvent être réutilisés, tandis que les chaînes de démarrage, les arborescences de périphériques et les correctifs du noyau doivent être traités séparément en fonction de la carte cible.

## Peignage vers l'extérieur à partir de la configuration au niveau de la carte

Lisez d'abord la configuration au niveau de la carte de ce modèle dans l'entrepôt de construction d'origine et enregistrez la branche du noyau liée et l'arborescence des périphériques. Répertoriez ensuite les progiciels, les fichiers de service, les règles et les ressources métier que vous avez ajoutés. En comparant les différences entre la version originale en amont et la version personnalisée, vous pouvez trouver les modifications qui ont été manquées lors du transfert verbal.

## Réinstaller avec un système propre

Seules les modifications de la couche métier sont déployées sur l'image officielle de la carte cible. Si le service peut être démarré mais que le périphérique ne peut pas être ouvert, vous devez revenir au chemin du périphérique, aux autorisations ou à la prise en charge du noyau. Il est plus facile de voir quelle modification est réellement une condition préalable à l'application que de transplanter directement le disque système complet.

## Documents d'archives reconstituables

Enregistrez le numéro de soumission en amont, la version du progiciel, la valeur de vérification de l'image et vos propres étapes d'installation. Laissez une autre carte vide générer un environnement utilisable à partir de ces matériaux, puis classez les modifications au niveau de la carte qui sont réellement nécessaires dans leurs branches de produits respectives.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Entrepôt de construction du système officiel Orange Pi](https://github.com/orangepi-xunlong/orangepi-build)
- [Configuration officielle au niveau de la carte Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Questions connexes

- [Reproduire sur ArmSoM les réglages matériels activés dans Radxa rsetup](/fr/articles/radxa-rsetup-overlay-equivalent/)
- [Assurer la traçabilité des images Radxa et ArmSoM par source, empreinte et révision](/fr/articles/radxa-download-image-provenance/)
