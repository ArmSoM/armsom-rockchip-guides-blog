---
title: 'Raspberry Pi 5 qui redémarre avec un disque USB : alimentation ou boîtier ?'
description: Un périphérique stable sans charge peut tomber lorsque le disque dur mécanique démarre ou que le SSD commence à écrire en continu.
excerpt: Un périphérique stable sans charge peut tomber lorsque le disque dur mécanique démarre ou que le SSD commence à écrire en continu. Les exigences d'alimentation électrique du Raspberry Pi 5 et Sige7 doivent être vérifiées respectivement dans les manuels, et le même ensemble d'expériences de contrôle peut être utilisé pendant le débogage. Tout d’abord, faites la distinction entre le redémarrage de la machine, la réinitialisation du bus USB et l’erreur du système de fichiers.
translation_key: pi5-usb-ssd-power-transients
slug: pi5-usb-ssd-power-transients
lang: fr
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Les exigences d'alimentation électrique du Raspberry Pi 5 et Sige7 doivent être vérifiées respectivement dans les manuels, et le même ensemble d'expériences de contrôle peut être utilisé pendant le débogage. Tout d’abord, faites la distinction entre le redémarrage de la machine, la réinitialisation du bus USB et l’erreur du système de fichiers.

## Mettre le temps de panne sur la même ligne

Enregistrez l'heure de mise sous tension, l'heure d'apparition du disque dur et le temps du premier cycle d'écriture, et utilisez journalctl -k -b pour rechercher une déconnexion ou une réénumération. Si le système est réellement redémarré, vérifiez le journal de démarrage précédent pour confirmer si le journal est conservé. Rien que par la disparition des icônes du bureau, il est impossible de déterminer quel calque est interrompu.

## Ne modifier qu'une seule condition à la fois

Conservez le disque et le boîtier de pont d'origine, remplacez d'abord l'alimentation électrique ou le fil court qui répond aux exigences de la carte de carte, puis utilisez un boîtier de disque dur d'alimentation indépendant ordinaire pour des tests croisés. Les fichiers de test sont écrits dans un répertoire temporaire avec sauvegarde. Si seule une case de disque dur spécifique réapparaît, vérifiez la puce du pont, le câble et la vitesse réellement négociée.

## Comment réussir

Utilisez la charge de travail d'origine pour exécuter du démarrage à froid à la stabilisation à chaud et observez en permanence si des différences de réinitialisation et de vérification des données se produisent. Archivez l'alimentation électrique approuvée, la longueur du câble, le modèle de boîtier de disque dur et le modèle de disque afin que la combinaison puisse être reproduite lors du prochain achat.

## Distinguer d'abord trois types de preuves lors de la chute du disque

| Phénomène | Vérifiez d'abord | Expérience de contrôle |
| --- | --- | --- |
| Réinitialisation du temps de démarrage de la machine | Journal d'alimentation et de redémarrage | Conserver le boîtier pont et remplacer uniquement l'alimentation et les fils. |
| Réénumération du périphérique USB uniquement | Boitier bus et disque dur | Changer le port ou le mode d'alimentation |
| L'appareil est toujours en ligne mais ne parvient pas à lire et à écrire | Support et système de fichiers | Vérifier l'état des données et du disque après la sauvegarde |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Spécifications du produit Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Matériel Raspberry Pi et documentation GPIO](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Fichier source officiel du document d'alimentation du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/power-supplies.adoc)

## Questions connexes

- [Pourquoi un chargeur USB-C puissant peut ne pas suffire à un Orange Pi](/fr/articles/orange-pi-type-c-power-budget/)
- [Pourquoi un NAS NanoPi peut remplir son disque système si le disque USB manque](/fr/articles/nanopi-usb-nas-missing-mount/)
