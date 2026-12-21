---
title: Calculer la mémoire des tampons de deux caméras sur Rockchip RK3576
description: Chacune des deux caméras produit une image 1080p, ce qui ne signifie pas que seules deux images sont nécessaires en mémoire.
excerpt: Chacune des deux caméras produit une image 1080p, ce qui ne signifie pas que seules deux images sont nécessaires en mémoire. L'acquisition, le prétraitement, l'affichage et le codage du pilote peuvent chacun avoir leurs propres files d'attente de tampon. Lors de la sélection de la mémoire pour le dispositif de vision Edge Sige5, indiquez d'abord le nombre réel d'images détenues par chaque étage.
translation_key: rk3576-camera-memory-budget
slug: rk3576-camera-memory-budget
lang: fr
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

L'acquisition, le prétraitement, l'affichage et le codage du pilote peuvent chacun avoir leurs propres files d'attente de tampon. Lors de la sélection de la mémoire pour le dispositif de vision Edge Sige5, indiquez d'abord le nombre réel d'images détenues par chaque étage.

## Calculez d'abord une limite inférieure vérifiable

Sans alignement, une trame NV12 8 bits de 1920 x 1080 occupe 3 110 400 octets. Si les deux canaux d'acquisition conservent chacun quatre trames, ce lien occupe à lui seul environ 23,7 MiB. Les poids des modèles, les espaces de travail d'exécution, les bureaux et les noyaux ne sont pas encore pris en compte.

## Retraiter l'alignement et dupliquer les copies

Obtenez le nombre réel d'octets par ligne, la hauteur effective et la taille de chaque plan à partir du pilote ou du framework. S'il est prétraité pour convertir en RGB888, calculez un ensemble de trois octets par tampon de pixel. Lorsque plusieurs modules partagent le même tampon DMA, celui-ci est compté comme alloué une seule fois, tout en gardant une trace de qui le détient.

## Utiliser la correction à long terme

Observez la valeur maximale de la mémoire lorsque deux canaux sont démarrés en même temps, déconnectés et reconnectés et que la résolution est commutée. Si la mémoire augmente progressivement avec le nombre de reconnexions, la priorité est donnée à la vérification des anciennes files d'attente et à la libération du tampon. Le simple fait d'étendre la mémoire prolongera le délai jusqu'à l'échec.

## Budget tampon 1080p sans alignement

| objet | Calcul | Occuper |
| --- | --- | --- |
| Feuille simple NV12 | 1920 × 1080 × 1.5 | Environ 2,97 Mio |
| Quatre NV12 dans chacune des deux voies | 8 × 2.97 MiB | Environ 23,7 Mo |
| Un RGB888 supplémentaire | 1920 × 1080 × 3 | Environ 5,93 Mio |

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)
- [Interface et contraintes de la bibliothèque Rockchip](https://github.com/airockchip/librga)

## Questions connexes

- [Quand un pipeline zéro copie sur Rockchip peut-il restituer un DMA-BUF ?](/fr/articles/rockchip-dmabuf-buffer-lifetime/)
- [Continuer à enregistrer sur Rockchip quand l’envoi des captures ralentit](/fr/articles/rockchip-snapshot-vs-recording-queue/)
