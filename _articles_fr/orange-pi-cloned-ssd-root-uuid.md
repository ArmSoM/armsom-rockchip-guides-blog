---
title: Après clonage de la SD vers le SSD, sur quel disque fonctionne vraiment l’Orange Pi ?
description: Le simple fait de brancher un nouveau disque et de pouvoir le démarrer ne signifie pas nécessairement que le système de fichiers racine provient du nouveau disque.
excerpt: Le simple fait de brancher un nouveau disque et de pouvoir le démarrer ne signifie pas nécessairement que le système de fichiers racine provient du nouveau disque. Le chargeur de démarrage, le noyau et le système de fichiers racine peuvent chacun provenir de supports différents, et un clone de disque complet peut copier le même ID de partition. Après avoir terminé la migration du stockage Orange Pi ou ArmSoM, vous devez confirmer couche par couche.
translation_key: orange-pi-cloned-ssd-root-uuid
slug: orange-pi-cloned-ssd-root-uuid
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

Le chargeur de démarrage, le noyau et le système de fichiers racine peuvent chacun provenir de supports différents, et un clone de disque complet peut copier le même ID de partition. Après avoir terminé la migration du stockage Orange Pi ou ArmSoM, vous devez confirmer couche par couche.

## Connaître l'objet en cours de montage

Utilisez findmnt / pour afficher la source de montage racine, puis utilisez lsblk -o NAME,MODEL,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS pour mapper sur le support physique. Si le lsblk du système actuel ne dispose pas d'un champ, vous pouvez supprimer le champ et vérifier à nouveau. Conservez les logos de la carte d'origine et du nouveau disque côte à côte.

## Identifier les situations « apparemment réussies »

Si deux systèmes de fichiers ont le même UUID, lorsque le système effectue une recherche par identification, il peut atteindre un support différent de celui prévu. Sauvegardez d'abord et découvrez quel identifiant est utilisé pour la configuration de démarrage, puis synchronisez et mettez à jour les configurations de démarrage et de montage pertinentes après ajustement. Évitez de modifier la seule carte d'origine disponible lors du dépannage à la mise sous tension.

## Enregistrer respectivement deux résultats

Sous la topologie de démarrage prise en charge par le périphérique, vérifiez l'emplacement du système de fichiers racine et le support de démarrage dont dépend le démarrage. Si la conception nécessite initialement un démarrage sur la carte et une exécution sur le SSD, les deux doivent être clairement indiqués sur l'ordre de maintenance pour éviter de retirer accidentellement la carte de démarrage sur site.

## Vérifiez la partition racine en cours d'exécution et l'identification du périphérique.

~~~sh
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,MODEL,SIZE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Code source manuel lsblk d'util-linux](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)
- [Entrepôt de construction du système officiel Orange Pi](https://github.com/orangepi-xunlong/orangepi-build)

## Questions connexes

- [Démarrer un Radxa ROCK 5B sur NVMe : le rôle du chargeur en mémoire SPI](/fr/articles/radxa-rock5b-spi-nvme-boot-chain/)
- [Orange Pi ne trouve plus rootfs après un changement de carte SD : lire le journal de démarrage](/fr/articles/orange-pi-sd-boot-rootfs-panic/)
