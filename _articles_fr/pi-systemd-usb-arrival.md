---
title: Que faire si le périphérique USB apparaît après le démarrage du service d’acquisition ?
description: Si le démarrage automatique échoue au démarrage et que le redémarrage manuel du service réussit, il est souvent utile de vérifier d'abord l'heure d'énumération des périphériques.
excerpt: Si le démarrage automatique échoue au démarrage et que le redémarrage manuel du service réussit, il est souvent utile de vérifier d'abord l'heure d'énumération des périphériques. Laissez une chronologie de démarrage sur chacun des Raspberry Pi et Sige5 pour voir si le système a créé le périphérique correspondant lorsque le service de collecte ouvre le port série ou la caméra.
translation_key: pi-systemd-usb-arrival
slug: pi-systemd-usb-arrival
lang: fr
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Laissez une chronologie de démarrage sur chacun des Raspberry Pi et Sige5 pour voir si le système a créé le périphérique correspondant lorsque le service de collecte ouvre le port série ou la caméra.

## Utiliser la même horloge pour séquencer les événements

Affichez journalctl -b -o short-monotonic et organisez ensemble l'identification du pilote, l'apparence du périphérique, l'initialisation de l'application et les tentatives infructueuses. Si le service se termine avant que l'appareil ne démarre, l'ajout d'un délai fixe permanent masquera l'échec lors du prochain démarrage lent.

## Lier une identité de périphérique stable

Le port série USB peut d'abord vérifier s'il existe une marque stable dans /dev/serial/by-id. Vérifiez si l'identifiant est vraiment unique lors de la connexion de deux appareils identiques. Utilisez des événements de préparation de l'appareil ou une logique de réouverture avec un délai d'attente basé sur les besoins de l'application pour éviter de traiter ttyUSB0 comme un rôle métier fixe.

## Brancher et débrancher une fois puis livrer

Après le démarrage, débranchez l'appareil et rebranchez-le pour vérifier si le programme de collecte peut reconnaître la déconnexion, rouvrez-le et continuez l'écriture des données. Le journal de test doit également indiquer la durée de l'interruption et le nombre d'échantillons perdus. Ces deux éléments sont plus proches des exigences d'utilisation du système de collecte que « le processus est toujours activé ».

## Visualiser la séquence des noyaux et des services lors de ce démarrage

~~~sh
journalctl -b -k -o short-monotonic
journalctl -b -u your-collector.service -o short-monotonic
~~~

Remplacez your-collector.service par le nom réel du service.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Dépendance de l'unité systemd et séquence de démarrage](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Documentation du logiciel du système d'exploitation Raspberry Pi](https://www.raspberrypi.com/documentation/computers/os.html)

## Questions connexes

- [Carte réseau PCIe visible dans lspci sur Radxa, mais sans interface réseau](/fr/articles/radxa-pcie-enumerates-no-interface/)
- [Pourquoi un NAS NanoPi peut remplir son disque système si le disque USB manque](/fr/articles/nanopi-usb-nas-missing-mount/)
