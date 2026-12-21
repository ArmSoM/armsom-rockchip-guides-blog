---
title: 'Console série Radxa illisible : vérifier le débit, les niveaux et la console choisie'
description: Si vous pouvez voir des caractères continus, cela signifie que l'hôte a reçu certains signaux, mais il ne peut pas prouver que l'UART est correctement connecté.
excerpt: Si vous pouvez voir des caractères continus, cela signifie que l'hôte a reçu certains signaux, mais il ne peut pas prouver que l'UART est correctement connecté. Avant d'utiliser le port de débogage ROCK 5B ou ArmSoM, confirmez les broches, les niveaux logiques et la vitesse de transmission recommandée dans la documentation de la version correspondante. Les valeurs par défaut courantes du port série peuvent ne pas s'appliquer à la carte actuelle et à la phase de démarrage.
translation_key: radxa-debug-uart-garbled-text
slug: radxa-debug-uart-garbled-text
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Avant d'utiliser le port de débogage ROCK 5B ou ArmSoM, confirmez les broches, les niveaux logiques et la vitesse de transmission recommandée dans la documentation de la version correspondante. Les valeurs par défaut courantes du port série peuvent ne pas s'appliquer à la carte actuelle et à la phase de démarrage.

## Établir une connexion minimale

Utilisez un adaptateur USB vers TTL avec des niveaux logiques appropriés pour connecter le fil de terre et le chemin de réception. Observez d'abord la sortie de la carte et vérifiez les directions de TX et RX selon la documentation. Lorsque l'extrémité de la carte est alimentée indépendamment, les broches d'alimentation de l'adaptateur ne doivent pas être connectées en parallèle à volonté. Les niveaux RS-232 traditionnels ne peuvent pas être directement connectés au port de débogage TTL.

## Comparez l'étape où les caractères tronqués apparaissent

Démarrez l'enregistrement dès la mise sous tension. Si le démarrage anticipé est lisible mais que la phase Linux est tronquée ou silencieuse, vérifiez respectivement la configuration de la console du noyau et les paramètres actuels du terminal. Si l'ensemble du processus est tronqué, modifiez une ligne courte et comparez-la avec un adaptateur disponible connu pour confirmer que l'adaptateur prend en charge la vitesse cible.

## Etablir des dossiers de maintenance fiables

Enregistrez l'identification lisible, les paramètres des bornes, les photos de câblage et le numéro de révision de la carte qui apparaissent pour la première fois. Lorsqu'un véritable échec de démarrage se produit ultérieurement, le personnel de maintenance peut d'abord reproduire le lien de communication, puis déterminer le problème logiciel.

## Table de shunt du phénomène du port série

| Observer | Vérification suivante |
| --- | --- |
| Il n'y a aucun personnage dans tout le processus | Sens des broches, mise à la terre, niveau et alimentation |
| Caractères tronqués continus après la mise sous tension | Port, niveau et débit |
| Lisible tôt, silencieux plus tard | Console noyau et phase de reprise |
| Peut visualiser le journal mais ne peut pas l'envoyer. | Boucle d'émission hôte et réception d'extrémité de carte |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Description de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)

## Questions connexes

- [Rockchip bloqué sur le logo : repérer l’étape en cause dans la trace série](/fr/articles/rockchip-bootchain-stage-evidence/)
- [Radxa ROCK 5B ne démarre pas sur SD : distinguer les modes Maskrom et Loader](/fr/articles/radxa-maskrom-loader-enumeration/)
