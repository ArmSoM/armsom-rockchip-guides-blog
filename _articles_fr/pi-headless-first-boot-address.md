---
title: Retrouver une carte ArmSoM sans écran après une migration depuis Raspberry Pi
description: Les appareils sans écran sont plus susceptibles de rester bloqués dans le message « Il est allumé, mais je ne sais pas s'il est connecté à Internet ».
excerpt: 'Les appareils sans écran sont plus susceptibles de rester bloqués dans le message « Il est allumé, mais je ne sais pas s''il est connecté à Internet ». Diviser le premier déploiement en quatre tâches : achèvement du démarrage, acquisition de l''adresse, surveillance du service et confirmation de l''identité peut éviter une réinstallation répétée du système sur site. Les utilisateurs par défaut et les méthodes d''activation SSH pour différentes images doivent être traités conformément aux notes de version.'
translation_key: pi-headless-first-boot-address
slug: pi-headless-first-boot-address
lang: fr
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Diviser le premier déploiement en quatre tâches : achèvement du démarrage, acquisition de l'adresse, surveillance du service et confirmation de l'identité peut éviter une réinstallation répétée du système sur site. Les utilisateurs par défaut et les méthodes d'activation SSH pour différentes images doivent être traités conformément aux notes de version.

## Effectuer le premier démarrage dans le réseau contrôlable

Connectez une seule nouvelle carte au réseau de test et enregistrez l'adresse et le MAC qui apparaissent dans le bail DHCP du routeur. S'il n'y a pas de bail, utilisez d'abord le port série pour observer le démarrage et vérifier la liaison du port réseau. La disponibilité du nom mDNS dépend également de la prise en charge ou non par le périphérique et le client des services associés.

## Confirmez le périphérique couplé avec l'empreinte digitale de l'hôte

Lisez l'empreinte digitale de la clé publique de l'hôte via le port série ou le terminal local pour la première fois, puis comparez-la avec l'invite SSH. Lorsque les appareils par lots utilisent la même image, assurez-vous que le système génère des clés d’hôte indépendantes par appareil. Dans le cas contraire, une fois la carte remplacée sur site, il sera difficile de distinguer les deux appareils dans les enregistrements de télémaintenance.

## Donnez au programme d'installation un chemin de récupération

Le bon de livraison indique comment visualiser le bail, la méthode de connexion au port série et le processus de configuration du compte pour la première fois. Arrêtez, remplacez le port du commutateur et réessayez, permettant à l'installateur d'effectuer la même acceptation indépendamment sans moniteur.

## Lire l'empreinte digitale de la clé publique de l'hôte SSH existante dans le terminal local

~~~sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Documentation d'accès à distance Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [ArmSoM × Armbian : du choix de l’image à votre premier projet Linux](https://blog.armsom.org/fr/articles/armsom-armbian-getting-started/)
- [Instructions de configuration SSH officielles du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## Questions connexes

- [Déployer un projet Raspberry Pi sur plusieurs ArmSoM en gardant une identité par appareil](/fr/articles/pi-golden-image-device-identity/)
- [Migrer les réglages FriendlyWrt d’un NanoPi vers une nouvelle passerelle](/fr/articles/friendlywrt-cross-device-config-migration/)
