---
title: "Quatre caméras en aperçu sur l’ArmSoM AIM7 : comment vérifier la synchronisation ?"
description: "Mesurer le décalage entre caméras avec un événement visible commun, les métadonnées V4L2 et une tolérance liée à la vitesse de l’objet."
excerpt: "Mesurer le décalage entre caméras avec un événement visible commun, les métadonnées V4L2 et une tolérance liée à la vitesse de l’objet."
translation_key: "aim7-camera-frame-timestamps"
slug: "aim7-camera-frame-timestamps"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["AIM7"]
tags: ["AIM7", "RK3588", "V4L2", "synchronisation des caméras"]
image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image_alt: "Aperçu des quatre caméras sur AIM7 et AIM-IO"
---

La démonstration ArmSoM sur AIM7 et AIM-IO affiche deux IMX219 et deux OV13850 simultanément. Pour surveiller quatre postes, voir chaque poste peut suffire. Pour mesurer une pièce en mouvement, les images doivent correspondre à des expositions assez proches dans le temps. Le critère de réception dépend de l’usage. [Documentation de l’AIM7](https://docs.armsom.org/armsom-aim7)


![Aperçu des quatre caméras sur AIM7 et AIM-IO](/assets/armsom-aim7-four-camera-preview/demo-still.webp)

## Placer un événement commun dans les quatre champs

Orientez les caméras vers la même lumière clignotante ou la même cible mobile. Fixez la résolution, la cadence demandée et les réglages d’exposition. Enregistrez les images individuelles et leurs métadonnées de capture. La mosaïque du bureau permet de vérifier le cadrage et le routage, mais le rafraîchissement de l’écran et les files applicatives ajoutent leurs propres délais.

Conservez pour chaque flux le numéro de séquence, l’horodatage V4L2, le type d’horloge et les indicateurs de source temporelle. Les pilotes peuvent dater les images à des étapes différentes. Ne soustrayez les valeurs qu’après avoir vérifié leur base commune. Sinon, appariez les images avec l’événement visible et exprimez l’incertitude en nombre d’images. [Documentation des tampons V4L2](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## Déduire la tolérance du mouvement

À 0,5 mètre par seconde, une pièce parcourt 10 millimètres en 20 millisecondes. Utilisez la vitesse maximale et l’erreur de position admissible de votre projet pour calculer un premier budget temporel. À 15 images/s, deux images successives sont séparées d’environ 67 millisecondes. Associer simplement les images les plus proches ne démontre pas une synchronisation à la milliseconde.

## Interpréter les écarts

Des sauts de séquence sur un seul flux orientent vers les tampons, le fil de capture ou le débit du stockage. Si le décalage dérive, vérifiez les horloges, le point d’horodatage et les périodes d’image. Si les temps concordent mais que les contours mobiles divergent, examinez l’exposition, l’obturateur déroulant et l’étalonnage. Un déclenchement matériel demande des signaux documentés sur les capteurs et la carte porteuse ainsi qu’un pilote compatible. Conservez le mode, le mouvement, la distribution des écarts et la limite acceptée. [Démonstration ArmSoM à quatre caméras](/fr/articles/armsom-aim7-four-camera-preview/)
