---
title: Passer d’un SSD USB au NVMe accélère-t-il les compilations sur Raspberry Pi ?
description: Il n'existe pas de bande passante de lecture séquentielle permettant de déterminer la rapidité d'une compilation incrémentielle.
excerpt: Il n'existe pas de bande passante de lecture séquentielle permettant de déterminer la rapidité d'une compilation incrémentielle. Les répertoires de projets contiennent souvent un grand nombre de fichiers courts, d'opérations de métadonnées et d'étapes de liaison. Lorsque vous comparez le stockage d'extension du Raspberry Pi 5 à la configuration NVMe de Sige7, priorisez les tâches que l'équipe de test attend réellement quotidiennement.
translation_key: pi-usb-nvme-small-file-workload
slug: pi-usb-nvme-small-file-workload
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Les répertoires de projets contiennent souvent un grand nombre de fichiers courts, d'opérations de métadonnées et d'étapes de liaison. Lorsque vous comparez le stockage d'extension du Raspberry Pi 5 à la configuration NVMe de Sige7, priorisez les tâches que l'équipe de test attend réellement quotidiennement.

## Préparer un répertoire de travail répétable

Corrigez le même code source, la même chaîne d'outils et le même parallélisme, et placez les fichiers sources et créez des produits sur des disques spécifiques. Chronométrez séparément la première build complète et la build incrémentielle après la modification d'un fichier, tout en enregistrant la mémoire disponible. Lors de la comparaison entre les cartes, les différences de processeur sont également prises en compte dans le score global.

## Distinguer cache et média

La deuxième build consécutive sera affectée par le cache de pages et le cache de build. Utilisez un ensemble distinct d'exemples de démarrage à froid pour représenter la première tâche après le démarrage, et un ensemble d'échantillons à chaud pour représenter les modifications quotidiennes. Si cela ne prend que quelques secondes la deuxième fois, vérifiez si le même lot de fichiers a bien été recompilé.

## Changer le résultat en temps de développement

Par exemple, une seule construction complète et quarante constructions incrémentielles sont effectuées chaque jour, et l'attente cumulée pour les deux éléments doit être calculée en fonction de leurs fréquences respectives. L'enregistrement des températures ainsi que les tentatives échouées peuvent expliquer si un stockage plus coûteux résout le problème spécifique d'un développeur.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Spécifications du produit Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7](https://blog.armsom.org/fr/articles/armsomnas-sige7-portable-nas/)

## Questions connexes

- [NAS Orange Pi lent dans les albums photo : que mesurer avant de passer au Sige7 ?](/fr/articles/orange-pi-smb-fast-big-slow-small/)
- [Base de données lente sur Radxa ROCK 5 : distinguer le ralentissement du SSD de celui du SoC](/fr/articles/radxa-rock5-nvme-thermal-placement/)
