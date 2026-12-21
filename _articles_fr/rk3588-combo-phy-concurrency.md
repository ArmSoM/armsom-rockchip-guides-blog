---
title: Peut-on utiliser NVMe et SATA simultanément sur une carte RK3588 ?
description: Lorsque le formulaire d'achat répertorie les trois capacités PCIe, SATA et USB, vous devez en outre demander où elles sont connectées à la carte.
excerpt: Lorsque le formulaire d'achat répertorie les trois capacités PCIe, SATA et USB, vous devez en outre demander où elles sont connectées à la carte. Les canaux physiques à grande vitesse du SoC Rockchip peuvent être réutilisés, et les traces, les cavaliers et l'arborescence des périphériques sur la carte déterminent conjointement ce qui peut être activé au final. Le schéma fonctionnel de la puce ne peut répondre qu'au premier niveau.
translation_key: rk3588-combo-phy-concurrency
slug: rk3588-combo-phy-concurrency
lang: fr
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Les canaux physiques à grande vitesse du SoC Rockchip peuvent être réutilisés, et les traces, les cavaliers et l'arborescence des périphériques sur la carte déterminent conjointement ce qui peut être activé au final. Le schéma fonctionnel de la puce ne peut répondre qu'au premier niveau.

## Vérifiez le connecteur vers le canal physique

Marquez le numéro de connecteur, le nom schématique du réseau, le contrôleur, le numéro PHY et la méthode de déclenchement à partir du port de stockage cible. Faites la même chose avec la deuxième interface. Si les deux éléments tombent sur le même groupe de signaux à grande vitesse, vérifiez s'ils sont sélectionnés via des commutateurs et si la sélection est terminée pendant la production ou l'exploitation.

## Vérifier avec deux éléments de preuve indépendants

Vérifiez l'énumération PCIe et la topologie du périphérique de stockage sur l'image connue, puis lisez et écrivez des fichiers avec une seule interface et deux interfaces fonctionnant simultanément. L'énumération de deux contrôleurs ne prouve pas que les deux disques peuvent transmettre de manière stable. Lors de l'acceptation, le taux de négociation et les informations de recyclage du noyau sont enregistrés.

## Comment rédiger les spécifications complètes de la machine

Fournissez une combinaison de connecteurs vérifiée au monde extérieur, telle que « Cette configuration utilise M.2 comme disque système et le disque de données est connecté à partir du boîtier USB. » Gardez une trace des révisions de la carte et des images utilisées pour empêcher les clients d'ajouter le nombre de canaux sélectionnables au nombre total d'interfaces disponibles en même temps.

## Exemple d'enregistrement d'interface simultanée

| La combinaison à vérifier | Vérifiez d'abord les dessins | Vérifiez à nouveau l'état de fonctionnement |
| --- | --- | --- |
| NVMe et le deuxième disque | Si le même PHY est réutilisé | Est-il stable de lire et d'écrire deux disques en même temps ? |
| Caméra USB et disque dur USB | S'il faut partager la liaison montante | Si l'image est supprimée lors de la copie de fichiers pendant l'enregistrement vidéo |
| Port réseau et stockage | Câblage et alimentation | S'il faut se reconnecter pendant une transmission continue |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [RK3576 ou RK3588 : choisir une carte ArmSoM pour Linux en périphérie](https://blog.armsom.org/fr/articles/002-rk3576-vs-rk3588-edge-linux/)
- [Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7](https://blog.armsom.org/fr/articles/armsomnas-sige7-portable-nas/)

## Questions connexes

- [Préparer un NAS à deux disques sur Raspberry Pi 5 ou ArmSoM Sige7](/fr/articles/pi5-sige7-nas-wiring/)
- [Choisir un SSD M.2 pour le NanoPi R5S : protocole, longueur et espace disponible](/fr/articles/friendlyelec-r5s-nvme-length-bus/)
