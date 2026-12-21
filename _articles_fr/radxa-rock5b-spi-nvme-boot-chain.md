---
title: 'Démarrer un Radxa ROCK 5B sur NVMe : le rôle du chargeur en mémoire SPI'
description: Dans la solution de démarrage NVMe indépendante ROCK 5B officiellement décrite par Radxa, SPI NOR enregistre le programme de démarrage et SSD enregistre le système.
excerpt: Dans la solution de démarrage NVMe indépendante ROCK 5B officiellement décrite par Radxa, SPI NOR enregistre le programme de démarrage et SSD enregistre le système. Écrire une bonne image pour le SSD n’est qu’une partie de l’histoire. Lorsque vous jugez « impossible de démarrer à partir de NVMe », vous devez d'abord trouver où s'arrête la chaîne de démarrage.
translation_key: radxa-rock5b-spi-nvme-boot-chain
slug: radxa-rock5b-spi-nvme-boot-chain
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Écrire une bonne image pour le SSD n’est qu’une partie de l’histoire. Lorsque vous jugez « impossible de démarrer à partir de NVMe », vous devez d'abord trouver où s'arrête la chaîne de démarrage.

## Laissez le port série répondre à deux questions

Démarrage à froid pour voir si un démarrage anticipé apparaît et si les périphériques NVMe peuvent être découverts. Si vous pouvez voir le SSD après avoir entré Linux à l'aide d'une carte SD, cela signifie que cet environnement d'exploitation peut y accéder. Cela ne prouve pas que le chargeur de démarrage de SPI puisse également démarrer à partir de ce disque.

## Marquer la provenance de chaque paragraphe

Enregistrez la version du programme de démarrage, la source du noyau, l'emplacement de la partition racine et le modèle de disque exact. Si la carte peut être démarrée mais qu'elle ne peut pas être retirée, vérifiez d'abord si le programme de démarrage est emprunté à la carte ou si la partition racine provient également de la carte. Les instructions du fabricant et les supports de récupération disponibles doivent être conservés avant de remplacer le programme de démarrage.

## Comment transférer cette expérience

Le même schéma de chaîne de démarrage peut également être dessiné sur d'autres cartes RK3588, mais la configuration SPI, les outils et les images doivent provenir du fabricant correspondant. La solution utilisée par Sige7 doit être vérifiée conformément aux instructions de démarrage de son propre type de carte.

## L'insertion et le retrait de la carte sont enregistrés séparément

| État des tests | Les faits les plus utiles |
| --- | --- |
| Démarrage à froid de la carte | Qui assure le démarrage et d'où vient la partition racine |
| Installer uniquement le démarrage à froid NVMe | Le démarrage anticipé peut-il trouver le disque ? |
| Linux est en cours d'exécution | Quel NVMe le système actuel peut-il énumérer ? |
| Récupération après panne de courant | S'il faut toujours partir de la combinaison prédéterminée |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [FAQ officielle du Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Micrologiciel et outils de démarrage Rockchip](https://github.com/rockchip-linux/rkbin)

## Questions connexes

- [Après clonage de la SD vers le SSD, sur quel disque fonctionne vraiment l’Orange Pi ?](/fr/articles/orange-pi-cloned-ssd-root-uuid/)
- [Radxa ROCK 5B ne démarre pas sur SD : distinguer les modes Maskrom et Loader](/fr/articles/radxa-maskrom-loader-enumeration/)
