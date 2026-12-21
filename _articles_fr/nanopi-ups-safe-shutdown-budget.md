---
title: Dimensionner l’autonomie d’un onduleur pour arrêter proprement un serveur NanoPi
description: Lorsqu'on équipe un NAS NanoPi ou ArmSoM d'un UPS, l'objectif n'est pas seulement de maintenir le voyant d'alimentation allumé lors d'une panne de courant.
excerpt: Lorsqu'on équipe un NAS NanoPi ou ArmSoM d'un UPS, l'objectif n'est pas seulement de maintenir le voyant d'alimentation allumé lors d'une panne de courant. Laissez le système détecter une panne de courant, mettre fin aux nouvelles écritures, finaliser la base de données et le système de fichiers et s'arrêter avant que la batterie ne s'épuise. Il existe également une perte de conversion et un vieillissement entre la plaque signalétique de la batterie et la charge réelle de la machine.
translation_key: nanopi-ups-safe-shutdown-budget
slug: nanopi-ups-safe-shutdown-budget
lang: fr
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Laissez le système détecter une panne de courant, mettre fin aux nouvelles écritures, finaliser la base de données et le système de fichiers et s'arrêter avant que la batterie ne s'épuise. Il existe également une perte de conversion et un vieillissement entre la plaque signalétique de la batterie et la charge réelle de la machine.

## Déterminer le budget à l'aide du calendrier des événements

Mesurez respectivement le temps nécessaire à la détection d'une panne de courant, à l'attente de la confirmation, au service de notification, au nettoyage du disque et à l'arrêt. Supposons qu’il faut 45 secondes pour fermer l’entreprise et 30 secondes supplémentaires pour arrêter le système. Ces 75 secondes ne sont que le point de départ, auxquelles il faut ajouter la détection et la marge. Durée de vie de la batterie mesurée en utilisant la charge maximale attendue.

## Vérifier que le signal de commande est disponible

Confirmez la méthode de connexion entre l'onduleur et les services de la carte et du système. Par exemple, les appareils compatibles peuvent utiliser Network UPS Tools. Le simple fait de voir le niveau de charge de la batterie ne signifie pas que le système a reçu un événement de batterie faible. Utilisez le disque de test de sauvegarde et les scénarios de test pour vérifier la logique d'arrêt.

## Le deuxième démarrage après le rétablissement du courant est également important.

Après un arrêt complet, rétablissez l'alimentation secteur et observez si l'appareil démarrera automatiquement comme prévu et si le volume de stockage, le réseau et les services partagés seront restaurés. Enregistrez le modèle de batterie et la date du test, et retestez une fois la batterie vieillie pour éviter d'utiliser la marge d'arrêt de la nouvelle période du produit.

## Quatre moments d'acceptation d'UPS

| temps | Preuve de vérification |
| --- | --- |
| Alimentation secteur débranchée | Le service de surveillance reçoit un événement |
| Commencer à terminer | L'entreprise cesse de recevoir de nouvelles écritures |
| Commencer à arrêter | La demande a terminé la soumission des données |
| Alimentation secteur rétablie | Système et services partagés restaurés comme prévu |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel d'utilisation des outils réseau UPS](https://networkupstools.org/docs/user-manual.chunked/index.html)
- [Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7](https://blog.armsom.org/fr/articles/armsomnas-sige7-portable-nas/)

## Questions connexes

- [Restaurer une passerelle FriendlyWrt sur une unité de secours : que doit contenir la sauvegarde ?](/fr/articles/nanopi-friendlywrt-restore-cold-spare/)
- [Pourquoi un NAS NanoPi peut remplir son disque système si le disque USB manque](/fr/articles/nanopi-usb-nas-missing-mount/)
