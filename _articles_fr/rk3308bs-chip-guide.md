---
title: 'Comprendre le RK3308B-S : voix, audio et appareils embarqués connectés'
description: Explorez le CPU, le codec, la détection vocale VAD et la connectivité du RK3308B-S avec P2 Pro, en distinguant les indications de fréquence et d’affichage selon les sources.
excerpt: Explorez le CPU, le codec, la détection vocale VAD et la connectivité du RK3308B-S avec P2 Pro, en distinguant les indications de fréquence et d’affichage selon les sources.
translation_key: rk3308bs-chip-guide
slug: rk3308bs-chip-guide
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
image: /assets/rk3308bs/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Illustration originale — RK3308B-S](/assets/rk3308bs/block-diagram.webp)

RK3308B-S se concentre sur la capture audio, la lecture et la connectivité intégrée. Quatre cœurs Cortex-A35, un codec audio et des interfaces audio numériques en font un candidat pour les terminaux vocaux, les nœuds audio réseau et les passerelles d'équipement. ArmSoM P2 Pro fournit des interfaces de carte et des ressources de développement Linux pour passer de la capacité de puce à un prototype d'application.

## Architecture et positionnement {#architecture-and-positioning}

| Bloc | Capacité V1.0 de RK3308B-S | Rôle d'application |
|---|---|---|
| CPU | Quatre Cortex-A35, Armv8-A, NEON | Applications, protocoles et traitement audio |
| Cache | 32KB L1 instruction, 32KB L1 données, 256KB L2 | La performance dépend également de la charge de travail |
| Mémoire | DDR2/DDR3/DDR3L/LPDDR2 16 bits, jusqu'à l'espace d'adresse 512MB | Logiciel embarqué avec utilisation de mémoire contrôlée |
| Codec | Jusqu'à huit canaux ADC micro, DAC stéréo | Capture, casque et sortie de ligne |
| Audio numérique | I2S/PCM/TDM, PDM, SPDIF, y compris les liens internes | Vérifier les connexions réelles de la carte externe |
| VAD | Détection de l'activité vocale et stockage associé | Contribution à l'événement pour les étapes ultérieures de reconnaissance |
| Réseau/USB | 10/100M MAC, USB2.0 | PHY, module sans fil et pilotes complètent la connexion |

Ne transférez pas RK3506J ou RK3588 CPU, NPU, vidéo ou extension se réclame de cette puce. Un processeur 64 bits ne fait pas l'espace utilisateur de chaque image 64 bits. La connectivité sans fil P2 Pro provient d'un module embarqué séparé, non intégré au matériel radio SoC.

## Pourquoi examiner l'audio avant la vitesse de l'horloge {#why-examine-audio-before-clock-speed}

Le travail multi-microphone commence par la synchronisation, l'ordre des canaux, les horloges, le gain et le bruit. Le manuel B-S décrit jusqu'à huit entrées de microphone analogique et microphones numériques PDM; ce ne sont pas automatiquement des ressources additives, plug-and-play. Les composants, le multiplexage des broches, les pilotes et la bande passante déterminent les configurations utilisables.

VAD détecte l'activité, pas le sens d'une commande. Les mots de réveil, la reconnaissance de la parole, l'annulation d'écho, la formation de faisceaux et la synthèse de la parole nécessitent des algorithmes et une intégration logicielle. Sans tests, ne promettez pas la distance de reconnaissance, la précision ou la puissance de secours complète.

## Trois voies de développement {#three-development-paths}

**Terminal de voix:** capture → prétraitement → décision d'activité/éveil → gestion des commandes → retour d'information parlé. Commencez par un canal, puis étendez le tableau et testez avec le réel boîtier et le bruit de fond.

**Node audio réseau:** recevoir → tampon/décode → sortie audio. Explorez les terminaux de notification, les lecteurs de bureau ou les prototypes de diffusion. Valider les codescs, les jitters, le volume et les circuits amplificateurs séparément.

**Porte d'entrée IoT légère :** sensor/serial input → validation et buffering → téléchargement. Limiter les services et la croissance des logs. Fast Ethernet ne fait pas de ce routeur ni de la plate-forme de stockage à grande vitesse Gigabit.

## Fréquence et écarts d'affichage {#frequency-and-display-discrepancies}

Le tableau électrique B-S V1.0 fourni à la page 67 énumère la fréquence maximale A35 **1.1GHz**. La documentation P2 Pro contient à la fois **1.2GHz et 1.3GHz**. Ne pas adopter silencieusement la figure la plus élevée; vérifier la révision du silicium, le BSP et les conditions d'exploitation.

La page générique RK3308 de Rockchip indique RGB/MCU jusqu'à 720P, tandis que ce manuel B-S indique 1080p. Conserver cette distinction de source. Un contrôleur d'affichage de puces n'est pas un connecteur vidéo HDMI sur P2 Pro; confirmer que les signaux requis sont effectivement exposés.

## Démarrer avec P2 Pro {#start-with-p2-pro}

Utilisez une image correspondant à la révision matérielle pour vérifier l'audio, le réseau et le stockage, puis gelez les versions logicielles. Vérifiez la configuration optionnelle eMMC et PoE en fonction de la configuration achetée. Les articles d'accompagnement couvrent l'audio, les passerelles et le manuel. Tous les scénarios sont des propositions de développement, pas des déploiements de clients ou des résultats mesurés.

## Articles connexes et ressources officielles {#related-articles-and-official-resources}

- [ArmSoM P2 Pro: capture de microphone, interaction vocale et audio réseau](/fr/articles/p2pro-voice-audio-applications/)
- [ArmSoM P2 Pro: acquisition IoT et développement de passerelle légère](/fr/articles/p2pro-iot-lightweight-gateway/)
- [RK3308B-S Fiche technique V1.0: téléchargement, architecture audio et guide électrique](/fr/articles/rk3308bs-datasheet-v10/)
- [Rockchip Audio](/fr/articles/023-rockchip-audio/)
- [Rockchip RK3308](https://www.rock-chips.com/a/cn/product/RK33xilie/2018/0614/908.html)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — BSP](https://github.com/ArmSoM/armsom-p2pro-bsp)
