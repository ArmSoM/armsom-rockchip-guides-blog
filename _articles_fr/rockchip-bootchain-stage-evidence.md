---
title: 'Rockchip bloqué sur le logo : repérer l’étape en cause dans la trace série'
description: La même image de démarrage statique peut couvrir plusieurs étapes de démarrage.
excerpt: La même image de démarrage statique peut couvrir plusieurs étapes de démarrage. Lorsque la carte Rockchip s'arrête sur l'écran du logo après avoir modifié l'image, enregistrez d'abord l'enregistrement complet du port série dès la mise sous tension et marquez les dernières informations identifiables. C'est plus efficace que de changer le chargeur de démarrage lorsque vous voyez une photo statique.
translation_key: rockchip-bootchain-stage-evidence
slug: rockchip-bootchain-stage-evidence
lang: fr
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Lorsque la carte Rockchip s'arrête sur l'écran du logo après avoir modifié l'image, enregistrez d'abord l'enregistrement complet du port série dès la mise sous tension et marquez les dernières informations identifiables. C'est plus efficace que de changer le chargeur de démarrage lorsque vous voyez une photo statique.

## Identifier trois jonctions

Le premier chargement et initialisation de la mémoire, la configuration de démarrage de la lecture U-Boot et le système de fichiers racine de montage du noyau nécessitent chacun des preuves différentes. Si vous pouvez déjà voir le stockage de détection du noyau, vérifiez d'abord l'identification de la partition racine et le pilote. Même s'il n'y a aucune sortie, vous devez d'abord confirmer le niveau, la vitesse de transmission et le câblage.

## Ne modifier qu'une seule condition de départ

Conservez le support d'origine disponible, puis utilisez la même alimentation électrique et la même ligne de port série pour tester l'image complète publiée par le fabricant pour le type de carte précis. Enregistrez le numéro de révision de la carte, le support de démarrage et la valeur de vérification de l'image. Même si les noms de fichiers des composants de chargement sur différentes plates-formes sont similaires, il faut y accéder en fonction de la combinaison de versions.

## Ce qu'il faut joindre à la feuille de questions

Vous trouverez ci-joint le journal complet des démarrages à froid, le jalon final réussi, la configuration ayant échoué et la configuration de contrôle. Si seule la dernière ligne est interceptée, les alarmes d'horloge, de stockage ou d'arborescence des périphériques qui se sont produites plus tôt peuvent être manquées, ce qui rend difficile leur reproduction par les responsables.

## Documentation de la carte et références

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-cm5) · [CM5 · Fiche produit](https://www.armsom.org/cm5)
- [Micrologiciel et outils de démarrage Rockchip](https://github.com/rockchip-linux/rkbin)
- [ArmSoM × Armbian : du choix de l’image à votre premier projet Linux](https://blog.armsom.org/fr/articles/armsom-armbian-getting-started/)

## Questions connexes

- [Orange Pi ne trouve plus rootfs après un changement de carte SD : lire le journal de démarrage](/fr/articles/orange-pi-sd-boot-rootfs-panic/)
- [Démarrer un Radxa ROCK 5B sur NVMe : le rôle du chargeur en mémoire SPI](/fr/articles/radxa-rock5b-spi-nvme-boot-chain/)
