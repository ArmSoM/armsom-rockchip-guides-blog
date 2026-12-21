---
title: 'ArmSoM P2 Pro: capture de microphone, interaction vocale et audio réseau'
description: Planifiez les terminaux vocaux, la lecture en réseau et la capture multicanaux avec P2 Pro tout en séparant VAD, algorithmes et interfaces de carte.
excerpt: Planifiez les terminaux vocaux, la lecture en réseau et la capture multicanaux avec P2 Pro tout en séparant VAD, algorithmes et interfaces de carte.
translation_key: p2pro-voice-audio-applications
slug: p2pro-voice-audio-applications
lang: fr
date: '2026-11-02'
author: ArmSoM
category: production
products:
- P2pro
tags:
- RK3308B-S
- RK3308
- P2pro
- Audio
- IdO
- ArmSoM
image: /assets/rk3308bs/p2pro-layout.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Illustration originale — ArmSoM P2 Pro](/assets/rk3308bs/p2pro-layout.webp)

Une carte de développement vocal est utile lorsque les microphones, la sortie, le réseau et les logiciels Linux peuvent être intégrés. ArmSoM P2 Pro, basé sur RK3308B-S, s'adapte aux prototypes de voix, aux nœuds audio réseau et aux expériences de capture multicanaux. Établir une chaîne de signal stable avant d'ajouter des algorithmes complexes.

## Comprendre les interfaces exposées {#understand-the-exposed-interfaces}

La documentation P2 Pro énumère huit entrées MIC, PDM/I2S, deux sorties en ligne et SPDIF sur l'en-tête 40 broches, plus une prise audio. Les interfaces MIC ne signifient pas qu'un tableau complet de microphone est installé. Sélectionnez les microphones, la géométrie, les câbles et la configuration de capture séparément.

Cet en-tête audio 40 broches ne doit pas être supposé compatible avec Raspberry Pi. Vérifiez les schémas, la tension, les entrées MICBIAS et différentielles. La sortie de ligne n'est pas une sortie de puissance de haut-parleur.

## Terminal de commande vocale {#voice-command-terminal}

Capture séparée, prétraitement, détection d'événements, reconnaissance, actions et rétroaction. VAD fournit des informations d'activité; choisissez séparément le mot-symbole et le logiciel de reconnaissance. Évaluer la reconnaissance locale à vocabulaire limité ou un service à distance explicitement sélectionné. Les besoins locaux en traitement CPU, mémoire et tests d'exactitude; le traitement à distance ajoute des considérations de réseau, de latence et de traitement des données.

Testez le silence, la musique de fond, plusieurs haut-parleurs, la lecture propre de l'appareil et la perte de connectivité. Enregistrer les faux déclencheurs, les ratés et la latence de bout en bout plutôt qu'un réveil réussi. Aucune plage de reconnaissance ou licence d'algorithme groupé n'est promise ici.

## Lecture et notifications réseau {#network-playback-and-notifications}

Réception séparée, tamponnage, décodage et lecture. Tester les sous-courses, la récupération des flux et les changements de volume. Lorsque vous utilisez un amplificateur, vérifiez les niveaux de ligne et la mise à la terre; les spécifications du casque/ligne ne sont pas une puissance de sortie de haut-parleur fini.

Les notifications d'espace public, les lecteurs de bureau et les retours d'informations sur l'équipement parlé sont des prototypes possibles. La lecture synchronisée sur les appareils nécessite en outre une synchronisation du temps, une manipulation de la dérive et un tamponage; le Wi-Fi seul ne le garantit pas.

## Capture multicanaux {#multichannel-capture}

Valider la polarité, le gain et le format d'échantillon avec un microphone, vérifier la cartographie des canaux individuellement, puis capturer ensemble. Le manuel distingue les IO audio externes des connexions internes de codec. Les comptages de contrôleur ne sont pas des comptages externes indépendants; vérifier les combinaisons de taux d'échantillonnage/canal pour l'interface sélectionnée.

Ces commandes de dénombrement en lecture seule nécessitent des outils ALSA et ne enregistrent pas l'audio. Découvrez les numéros d'appareil à partir de leur sortie plutôt que de les coder :

```sh
cat /proc/asound/cards
arecord -l
aplay -l
```

## Vers une exploitation stable {#towards-stable-operation}

Correction de la révision de carte, image, noyau, configuration de carte son, microphones et alimentation. Vérifiez les interruptions de capture, les échantillons déposés, la dérive de l'horloge, le couplage de lecture et la température. Les longs enregistrements nécessitent une capacité et une planification de l'endurance éclair. Les valeurs d'horloges publiées ne peuvent pas établir la performance de l'algorithme. Continuez avec le BSP officiel et le guide audio du site; les commandes documentées ne sont pas des tests matériels effectués pour cette série.

## Articles connexes et ressources officielles {#related-articles-and-official-resources}

- [RK3308B-S expliqué: appareils embarqués de communication vocale, audio et connecté](/fr/articles/rk3308bs-chip-guide/)
- [ArmSoM P2 Pro: acquisition IoT et développement de passerelle légère](/fr/articles/p2pro-iot-lightweight-gateway/)
- [RK3308B-S Fiche technique V1.0: téléchargement, architecture audio et guide électrique](/fr/articles/rk3308bs-datasheet-v10/)
- [Rockchip Audio](/fr/articles/023-rockchip-audio/)
- [Rockchip RK3308](https://www.rock-chips.com/a/cn/product/RK33xilie/2018/0614/908.html)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — BSP](https://github.com/ArmSoM/armsom-p2pro-bsp)

## Tests et acceptation de la mise en réseau des téléphones portables {#microphone-array-testing-and-acceptance}

- [Essais de la matrice de microphone ArmSoM : haut-parleurs, cohérence d'enregistrement et fonctions vocales](/fr/articles/rockchip-microphone-array-test/)
