---
title: 'Orange Pi ne trouve plus rootfs après un changement de carte SD : lire le journal de démarrage'
description: Des informations sur le noyau sont apparues sur le port série, indiquant qu'une partie de la chaîne de démarrage a été effacée.
excerpt: Des informations sur le noyau sont apparues sur le port série, indiquant qu'une partie de la chaîne de démarrage a été effacée. Si le système de fichiers racine ne peut pas être monté, comparez d'abord l'objet spécifié par les paramètres de démarrage avec le stockage réellement reconnu par le noyau. Ce jugement s'applique également à des échecs similaires lors du déploiement de la même application sur ArmSoM.
translation_key: orange-pi-sd-boot-rootfs-panic
slug: orange-pi-sd-boot-rootfs-panic
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Si le système de fichiers racine ne peut pas être monté, comparez d'abord l'objet spécifié par les paramètres de démarrage avec le stockage réellement reconnu par le noyau. Ce jugement s'applique également à des échecs similaires lors du déploiement de la même application sur ArmSoM.

## Comparez deux noms

Copiez la valeur après root= à partir du journal, puis affichez la partition du support cible, le système de fichiers et l'identification à partir d'un système de récupération amorçable indépendant. Si vous utilisez PARTUUID, comparez-le avec l'ID de partition. Si vous utilisez UUID, comparez-le avec l'identifiant du système de fichiers. Les deux se ressemblent mais ont des utilisations différentes.

## Trouver à quelle couche appartient le défaut

Même le périphérique de carte n'apparaît pas. Vérifiez d'abord le type de carte, l'alimentation, le contrôleur et le support. Si vous avez vu la partition mais que l'ID ne correspond pas, vérifiez le processus de copie miroir ou de repartitionnement. Lorsque les partitions correspondent et que le montage échoue, le type de système de fichiers et les modules qui le prennent en charge sont à nouveau vérifiés.

## Conserver l'ancienne carte pour comparaison

Démarrez la carte originale et la nouvelle carte respectivement sur la même carte et la même alimentation, et sauvegardez les deux logs jusqu'au premier désaccord. Après réparation, effectuez au moins un démarrage à froid avec coupure totale de courant pour exclure tout cas d'emprunt temporaire d'anciens supports lors des tests.

## Afficher l'identification du support dans un système de récupération Linux amorçable

~~~sh
lsblk -o NAME,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Entrepôt de construction du système officiel Orange Pi](https://github.com/orangepi-xunlong/orangepi-build)
- [Code source manuel lsblk d'util-linux](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)

## Questions connexes

- [Après clonage de la SD vers le SSD, sur quel disque fonctionne vraiment l’Orange Pi ?](/fr/articles/orange-pi-cloned-ssd-root-uuid/)
- [Rockchip bloqué sur le logo : repérer l’étape en cause dans la trace série](/fr/articles/rockchip-bootchain-stage-evidence/)
