---
title: Rédiger le cahier des charges d’une caméra CSI commune à Orange Pi et ArmSoM
description: Un fournisseur disant « MIPI est pris en charge » ne suffit pas pour ouvrir un bon de commande.
excerpt: Un fournisseur disant « MIPI est pris en charge » ne suffit pas pour ouvrir un bon de commande. La disponibilité des modules de caméra couvre les capteurs, les objectifs, les câbles, les interfaces de carte et les pilotes. Si vous souhaitez qu'un module couvre Orange Pi et ArmSoM, vous devez répertorier des combinaisons indépendantes pour chaque plate-forme et définir des résultats observables pour l'expédition des échantillons.
translation_key: orange-pi-csi-sensor-purchase-list
slug: orange-pi-csi-sensor-purchase-list
lang: fr
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

La disponibilité des modules de caméra couvre les capteurs, les objectifs, les câbles, les interfaces de carte et les pilotes. Si vous souhaitez qu'un module couvre Orange Pi et ArmSoM, vous devez répertorier des combinaisons indépendantes pour chaque plate-forme et définir des résultats observables pour l'expédition des échantillons.

## Demander au fournisseur de fournir un numéro de matériau vérifiable

Demandez les numéros de matériau des capteurs et des modules, les schémas des broches des connecteurs, les côtés identiques ou différents des câbles, les configurations d'horloge et de canal requises. Si l’imagerie nécessite une mise au point automatique ou une commutation infrarouge, confirmez l’actionneur et le pilote correspondants. Deux modules dotés du même capteur peuvent utiliser des alimentations et des objectifs différents.

## Diviser « peut être utilisé » en actions spécifiques

Il est nécessaire d'identifier le dispositif sur la version du système sélectionnée, de produire de manière stable la résolution et la fréquence d'images spécifiées, et de conserver une image originale en intérieur et en faible luminosité. Pour le cas d’utilisation de la numérisation de documents, concentrez-vous sur la netteté des bords. Pour les cibles mobiles, faites attention au temps d'exposition et au frottis.

## Combinaison de verrouillage après passage du prototype

Enregistrez l'exemple d'étiquette, la version du pilote, la distance focale de l'objectif et le modèle de câble. Utilisez le même tableau d’étalonnage pour une inspection aléatoire avant la livraison par lots. Si le fournisseur change l'objectif ou le connecteur d'extrémité de la carte, les éléments correspondants doivent être revérifiés.

## Quels champs doivent être inclus dans la commande d'échantillon ?

| Projet | Contenu à renseigner |
| --- | --- |
| Optique | Numéros de matériaux des modules et des lentilles et exigences en matière de champ de vision |
| Électrique | Schéma des broches et sens des contacts aux deux extrémités |
| Logiciel | Numéro de carte, image et pilote |
| Acceptation | Résolution, environnement d'exposition et exemples d'images |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Configuration officielle au niveau de la carte Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)

## Questions connexes

- [Suivre le trajet d’une image de caméra Raspberry Pi sur Sige7](/fr/articles/pi-camera-to-rk-media-graph/)
- [Dans quel sens brancher la nappe DSI Radxa ? Vérifier les contacts aux deux extrémités](/fr/articles/radxa-display-fpc-cable-orientation/)
