---
title: Pourquoi les dernières images d’une courte vidéo manquent avec Rockchip MPP
description: Lorsque la fin du fichier a été lue, le décodeur peut encore avoir des trames en attente de tri ou de sortie.
excerpt: 'Lorsque la fin du fichier a été lue, le décodeur peut encore avoir des trames en attente de tri ou de sortie. Si le projet d''extraction d''images hors ligne se termine immédiatement après la soumission du dernier package d''entrée, la fin du court métrage sera particulièrement sujette aux images manquantes. Enregistrez d’abord deux événements différents : fin d’entrée et fin de sortie.'
translation_key: rockchip-mpp-decoder-eos-drain
slug: rockchip-mpp-decoder-eos-drain
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Si le projet d'extraction d'images hors ligne se termine immédiatement après la soumission du dernier package d'entrée, la fin du court métrage sera particulièrement sujette aux images manquantes. Enregistrez d’abord deux événements différents : fin d’entrée et fin de sortie.

## Compter l'entrée et la sortie séparément

Reportez-vous à l'exemple de décodage de la version MPP utilisée pour transférer EOS conformément à l'accord d'interface, puis continuez à obtenir la sortie jusqu'à ce que l'indicateur de fin côté sortie soit obtenu ou qu'une erreur soit claire. Un package compressé ne correspond pas nécessairement à un cadre d'affichage, les objets et l'ordre doivent donc être unifiés avant de comparer les décomptes.

## Utiliser des numéros de trame lisibles pour créer des échantillons

Préparez une courte vidéo avec un numéro de séquence dans chaque image et utilisez un logiciel de référence pour décoder et générer une liste de numéros de séquence. Vérifiez respectivement la première image, les trois dernières images et l'ordre d'affichage total du tableau. Si les dernières images sont toujours perdues, vérifiez la logique de drainage. S'il est mal aligné par rapport au milieu, continuez à vérifier la livraison du colis et le traitement du changement de format.

## Enregistrer le motif de sortie

Comptez séparément les fins normales, les délais de lecture, les changements de format et les erreurs. Exécutez-le une fois pour les longs métrages et les courts métrages avec seulement une ou deux images. De cette façon, lorsque vous voyez « 0 vignette générée » après la connexion, vous pouvez déterminer s'il s'agit d'une entrée vide ou si le processus de décodage a été terminé prématurément.

## Exemple de régression minimale du problème EOS

| entrée | Le résultat de la comparaison |
| --- | --- |
| Vidéo à image unique | Sortie une fois et sortie normalement |
| Court-métrage avec réaménagement de l'affichage | Les derniers numéros de trame sont complets |
| Deux fichiers sont traités en continu | Une fois la première section vidée, la deuxième section peut démarrer normalement. |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Exemples de MPP et de codecs Rockchip](https://github.com/rockchip-linux/mpp)
- [Référence de développement de MPP Rockchip: Cadre multimédia, API Codec, Mémoire et débogage](https://blog.armsom.org/fr/articles/089-rockchip-mpp/)

## Questions connexes

- [Rockchip bloqué sur le logo : repérer l’étape en cause dans la trace série](/fr/articles/rockchip-bootchain-stage-evidence/)
- [Une vidéo 4K est fluide sur Orange Pi, l’autre saccade : comparer les flux](/fr/articles/orange-pi-4k-codec-profile-limit/)
