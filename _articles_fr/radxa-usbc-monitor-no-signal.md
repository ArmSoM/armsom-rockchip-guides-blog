---
title: 'Écran USB-C sans signal sur Radxa : vérifier séparément vidéo, alimentation et tactile'
description: Un câble USB-C peut transporter plusieurs fonctions en même temps, ou il peut n'en prendre en charge que quelques-unes.
excerpt: Un câble USB-C peut transporter plusieurs fonctions en même temps, ou il peut n'en prendre en charge que quelques-unes. Lors du choix d'un écran portable pour la série ROCK ou ArmSoM, vous devez confirmer si le port de la carte peut produire de la vidéo, si l'écran peut accepter le mode correspondant et comment les deux côtés sont alimentés. Vous ne pouvez pas tirer des conclusions basées uniquement sur l’apparence de l’articulation.
translation_key: radxa-usbc-monitor-no-signal
slug: radxa-usbc-monitor-no-signal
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

Lors du choix d'un écran portable pour la série ROCK ou ArmSoM, vous devez confirmer si le port de la carte peut produire de la vidéo, si l'écran peut accepter le mode correspondant et comment les deux côtés sont alimentés. Vous ne pouvez pas tirer des conclusions basées uniquement sur l’apparence de l’articulation.

## Créez d'abord une table de direction

Remplissez la source vidéo et l'extrémité de réception, l'extrémité d'alimentation et l'extrémité de réception d'énergie, l'hôte USB et les périphériques élément par élément. Si l'écran prend en charge HDMI comme entrée de secours, vous pouvez vérifier la fonction d'affichage séparément avant d'essayer la vidéo USB-C. Les écrans tactiles nécessitent également un chemin de retour de données disponible.

## Faire des expériences de contrôle avec des câbles connus

Vérifiez que le câble prend explicitement en charge les fonctionnalités et les résolutions cibles. Le rétroéclairage de l’écran signifie uniquement qu’il y a du courant. La présence d'un événement tactile USB ne prouve pas que le canal vidéo a été établi. Enregistrez si le terminal de la carte reconnaît le connecteur d'affichage, obtient la liste des modes et affiche avec succès le motif de test.

## Livrer le package complet

Placez le port de la carte utilisé, le modèle d'écran, le câble, l'alimentation externe et le calendrier de vérification dans le tableau de configuration du produit. Testez à nouveau après avoir augmenté la charge du hub USB sur le moniteur pour éviter de modifier les conditions d'alimentation de l'ensemble de la machine en achetant un accessoire de remplacement.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Interface USB Type-C du noyau Linux](https://docs.kernel.org/driver-api/usb/typec.html)

## Questions connexes

- [Terminal tactile Raspberry Pi : écran DSI ou HDMI avec tactile USB ?](/fr/articles/pi-dsi-hdmi-field-panel-choice/)
- [Affichage Orange Pi flou après un changement de téléviseur : vérifier l’EDID et le mode de sortie](/fr/articles/orange-pi-signage-edid-fallback/)
