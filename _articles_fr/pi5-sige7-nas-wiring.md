---
title: Préparer un NAS à deux disques sur Raspberry Pi 5 ou ArmSoM Sige7
description: Pour connecter simultanément le disque système, le disque de données et le réseau filaire, la liste d'achat doit inclure les cartes d'adaptation, les cordons d'alimentation et les fixations.
excerpt: Pour connecter simultanément le disque système, le disque de données et le réseau filaire, la liste d'achat doit inclure les cartes d'adaptation, les cordons d'alimentation et les fixations. Le chemin d'extension PCIe du Raspberry Pi 5 est différent de l'interface M.2 de la carte Sige7, et les exigences d'espace du châssis, de câblage et de maintenance pour les deux configurations changeront également.
translation_key: pi5-sige7-nas-wiring
slug: pi5-sige7-nas-wiring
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

Le chemin d'extension PCIe du Raspberry Pi 5 est différent de l'interface M.2 de la carte Sige7, et les exigences d'espace du châssis, de câblage et de maintenance pour les deux configurations changeront également.

## Faire l'inventaire selon trois chemins

Dessinez les chemins depuis le support de démarrage vers le processeur, le disque de données vers l'hôte et le port réseau vers le commutateur. Encerclez le pont USB, la carte adaptateur PCIe et le port de liaison montante partagé sur le diagramme. Lorsque deux disques passent par le même hub USB, même si chacun peut exécuter le test mono-disque, il est nécessaire de rattraper le test des doubles disques fonctionnant en même temps.

## Un compte de bande passante facilement ignoré

En prenant comme exemple le réseau Gigabit, 1 Gbit/s divisé par 8 fait 125 Mo/s. La transmission réelle des fichiers entraîne également une surcharge de protocole. Si vous ne disposez que d'un seul client Gigabit, envisagez l'accès au réseau et aux petits fichiers avant de décider de payer plus pour un disque plus rapide. La réplication double client ou disque à disque local est une autre expérience.

## Laisser de l'espace pour changer de disque

Déterminez si le rack de disques peut être démonté individuellement, si le volume de données d'origine peut être identifié après une panne de courant et comment restaurer la configuration après que le disque système soit endommagé. Le cas Sige7 d'ArmSoMNAS convient à l'observation de la configuration globale de la machine, et le débit final doit être mesuré à l'aide de ses propres disques, alimentations et réseaux.

## Le NAS à double disque sera facturé séparément lors de l'achat.

| Pièces | Solution Raspberry Pi 5 | Solution ArmSoM Sige7 |
| --- | --- | --- |
| Système et démarrage | Définir le support de démarrage et inclure le coût | Confirmez le support de démarrage pris en charge par l'image sélectionnée |
| Le premier NVMe | Comprend une carte adaptateur PCIe et un câble | Vérifiez la longueur du disque et les fixations du M.2 intégré |
| Le deuxième disque | Vérifier le boîtier de pont et l'alimentation électrique | Vérifiez les ports et l'alimentation réellement disponibles |
| Châssis | Vérifiez la hauteur nette du HAT et du disque dur | Vérifier le jeu entre l'arrière du disque et la plaque inférieure |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Spécifications du produit Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7](https://blog.armsom.org/fr/articles/armsomnas-sige7-portable-nas/)

## Questions connexes

- [NanoPi R6C ou R6S pour un petit NAS : arbitrer entre stockage et ports Ethernet](/fr/articles/friendlyelec-r6c-r6s-storage-trade/)
- [NAS Orange Pi lent dans les albums photo : que mesurer avant de passer au Sige7 ?](/fr/articles/orange-pi-smb-fast-big-slow-small/)
