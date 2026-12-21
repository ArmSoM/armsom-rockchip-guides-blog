---
title: SocketCAN affiche ma trame CAN FD. Comment confirmer sa réception par l’autre carte ?
description: Sur un banc à deux nœuds, reliez la soumission, l’écho local et la lecture distante par un numéro de séquence.
excerpt: Sur un banc à deux nœuds, reliez la soumission, l’écho local et la lecture distante par un numéro de séquence.
translation_key: socketcan-local-echo-peer-reception
slug: socketcan-local-echo-peer-reception
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- SocketCAN
- CAN FD
- Linux
image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image_alt: Trois trames sont visibles localement ; la séquence 42 manque dans le journal distant.
---

## Deux sockets sur le même hôte

Une socket CAN_RAW émet tandis qu’une seconde écoute la même interface. Le bouclage local est normalement actif : la seconde peut voir les trames sortantes. La réception de ses propres messages par la socket émettrice relève d’une autre option, désactivée par défaut. Indiquez hôte, interface et rôle dans chaque trace.

## Interpréter BRS et ACK

BRS demande le changement de débit pendant la phase de données CAN FD. Le drapeau dans la trace locale ne prouve pas la réception par un destinataire précis. En fonctionnement normal, un ACK atteste qu’un nœud a acquitté la trame, sans garantir sa lecture par l’application. Un CAN virtuel ou un bouclage interne ne valide pas deux cartes reliées physiquement.

![Trois trames sont visibles localement ; la séquence 42 manque dans le journal distant.](/assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp)

*Trois trames sont visibles localement ; la séquence 42 manque dans le journal distant.*

```bash
ip -details -statistics link show can0
candump can0
```

## Comparer les séquences

Utilisez un banc isolé et un identifiant de test convenu. Si le poste émetteur voit 41, 42 et 43 et que l’application distante ne consigne que 41 et 43, examinez les filtres, la file de réception et la capture distante. Conservez les états des interfaces. Avec des horloges non synchronisées, rapprochez d’abord les séquences.

Conservez séparément la trace candump et le journal applicatif du poste distant. Si candump y voit 42 mais pas l’application, vérifiez d’abord ses filtres de socket et sa cadence de lecture. L’écart est alors localisé sur l’hôte récepteur.

**Le récepteur signale que la trame 42 manque. Quelles traces comparer d’abord ?**

Rapprochez la capture candump de la carte réceptrice et le journal de son application avec les numéros de séquence du même essai. Si 42 manque des deux côtés, consignez cette absence d’observation et vérifiez les filtres et fenêtres de capture. Si seule l’application l’a manquée, commencez par sa file et sa boucle de lecture.

## Sources et lectures complémentaires

- [Linux · SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can · can-utils](https://github.com/linux-can/can-utils)
- [CSS Electronics · CAN frame and ACK](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)
- [Rockchip CAN FD : Guide DTS, SocketCAN, BRS et TDC](/fr/articles/032-rockchip-can-fd/)
