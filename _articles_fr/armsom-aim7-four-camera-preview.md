---
title: 'Aperçu quatre caméras sur ArmSoM AIM7 : un prototype de vision RK3588'
description: Connectez deux caméras IMX219 et deux caméras OV13850 avec AIM7 et AIM-IO. Regardez la démo et explorez la configuration, les figures de prévisualisation et la robotique ou les flux de travail de la vision automatique.
excerpt: Connectez deux caméras IMX219 et deux caméras OV13850 avec AIM7 et AIM-IO. Regardez la démo et explorez la configuration, les figures de prévisualisation et la robotique ou les flux de travail de la vision automatique.
translation_key: armsom-aim7-four-camera-preview
slug: armsom-aim7-four-camera-preview
lang: fr
date: '2026-11-12'
author: Rédaction ArmSoM
category: projects
products:
- AIM7
tags:
- ArmSoM
- AIM7
- RK3588
- MIPI-CSI
- IMX219
- OV13850
- Vision informatique
image: /assets/armsom-aim7-four-camera-preview/cover.jpg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Quatre caméras, quatre points de vue, un affichage. Dans cette démonstration, **ArmSoM AIM7 avec le support AIM-IO** réunit deux caméras IMX219 et deux caméras OV13850 pour une prévisualisation MIPI-CSI simultanée sur une plate-forme RK3588.

Pour la robotique, la vision de la machine et les prototypes avec plusieurs positions de caméra, c'est un point de départ pratique : connecter les vues, les inspecter ensemble et affiner la configuration avant d'ajouter des logiciels de capture, d'analyse et de contrôle.

![Couverture originale chinoise pour la démonstration de quatre caméras AIM7](/assets/armsom-aim7-four-camera-preview/cover.jpg)

## Regarder la démo : configuration à quatre fenêtres d'aperçu {#watch-the-demo-configuration-to-four-preview-windows}

<video controls playsinline preload="metadata" width="1920" height="1080" poster="/assets/armsom-aim7-four-camera-preview/cover.jpg" style="display:block;width:100%;height:auto;aspect-ratio:16/9;margin:1.5rem auto;background:#101820" aria-label="Four-camera preview on ArmSoM AIM7: an RK3588 vision prototype">
  <source src="/assets/armsom-aim7-four-camera-preview/demo.mp4" type="video/mp4">
  <a href="/assets/armsom-aim7-four-camera-preview/demo.mp4">Télécharger ou jouer la démonstration originale</a>
</video>

*Démonstration originale ArmSoM, environ 34 secondes, avec ses étiquettes chinoises originales à l'écran. Il montre la documentation, le démarrage du programme de prévisualisation et les quatre vues de la caméra en direct.*

Les deux fenêtres du haut montrent les caméras IMX219; les deux dernières montrent les caméras OV13850. Le déplacement d'un jouet devant les lentilles révèle des différences de position, d'échelle et d'occlusion entre les points de vue. Cela permet d'évaluer le placement et la couverture de la caméra, au-delà de la simple vérification qu'un capteur produit une image.

## Qu'est-ce qu'il y a dans cette installation de quatre caméras ? {#what-is-in-this-four-camera-setup}

| Composante | Configuration de démonstration | Rôle |
| --- | --- | --- |
| Plateforme de calcul | ArmSoM AIM7, puce à rock RK3588 | Pilotes de caméra, traitement d'image et application de prévisualisation |
| Panneau de transport | AIM-IO | Connexions caméra, écran et périphérique |
| Caméras de rang supérieur | 2 × Module caméra Raspberry Pi V2, IMX219 | Deux points de vue |
| Caméras de rang inférieur | 2 × Module caméra ArmSoM 1, OV13850 | Deux points de vue supplémentaires |
| Affichage | 1920 × 1080, quatre fenêtres de taille égale | Vue côte à côte avec des rapports d'aspect d'image préservés |
| Aperçu de la sortie | Sortie ISP à 640 × 480 par appareil photo | Aperçu multi-fenêtres dans cet exemple |

AIM7 combine quatre cœurs Cortex-A76 et quatre cœurs Cortex-A55 CPU avec un NPU évalué jusqu'à 6 TOPS (INT8). Les connexions sont exposées par le panneau de support. Cet article concerne la combinaison **AIM7 et AIM-IO**; la configuration du câblage et de l'image ne peut être supposée s'appliquer à chaque carte porteuse. [Spécifications du produit AIM7](https://www.armsom.org/aim7)

[![Configuration physique AIM7 et AIM-IO avec quatre fenêtres de prévisualisation de la caméra](/assets/armsom-aim7-four-camera-preview/demo-still.webp)](/assets/armsom-aim7-four-camera-preview/demo-still.webp)

*La configuration physique et quatre fenêtres de prévisualisation du matériau fourni, en conservant le câblage d'origine et le contenu de l'écran.*

## Que signifient les chiffres d'aperçu? {#what-do-the-preview-figures-mean}

La documentation officielle enregistre environ **15 FPS pour IMX219 et 25 FPS pour OV13850** dans cette configuration. Ces figures décrivent les modes d'image, les logiciels et les arrangements d'affichage démontrés. Ils ne sont pas une promesse d'enregistrement en pleine résolution sur les quatre caméras ni un indice de référence AI. [Instructions officielles de prévisualisation des quatre caméras](https://docs.armsom.org/zh/armsom-aim7#aim-io-四路摄像头同时预览)

La présentation de plusieurs images à la fois n'établit pas la synchronisation du cadre matériel entre les capteurs. La mesure des stérios, l'analyse des mouvements rapides, la couture et la fusion nécessitent une évaluation séparée des horodatages, de l'exposition, du déclenchement, de l'étalonnage et de la latence de bout en bout.

La vidéo montre la capture et l'aperçu. Il n'établit pas de performance de reconnaissance AI, de stabilité de longue durée ou de débit d'enregistrement multi-stream. Valider ces exigences à la résolution, au taux d'encadrement, aux conditions de refroidissement et à la charge d'algorithme prévue pour votre projet.

## Reproduisez le flux de travail : identifiez les périphériques, puis prévisualiser {#reproduce-the-workflow-identify-devices-then-preview}

1. Préparez AIM7, AIM-IO, les modules de caméra spécifiés, les câbles rubans correspondants, un écran et l'alimentation appropriée. Débranchez l'alimentation avant de fixer les rubans de la caméra.
2. Sélectionnez une image correspondante à l'aide de la documentation AIM7. Activer les quatre superpositions de la caméra dans `/boot/uEnv/uEnvarmsom-aim7-io.txt` en fonction du câblage documenté, redémarrer et vérifier la détection.
3. Confirmez que le nom du module IMX219 correspond à `imx219_rpi-camera-v2_default.json` et que le service 3A est en cours d'exécution.
4. Téléchargez le script à quatre fenêtres de la documentation officielle. Ouvrez son répertoire dans un **terminal dans le bureau graphique de la carte**. Cet exemple GTK nécessite une session graphique; un identifiant ATS en texte seulement ne fournit pas de fenêtres de bureau.

Les instructions officielles utilisent les commandes de démarrage suivantes. L'installation des dépendances nécessite l'accès à des dépôts de paquets appropriés :

```bash
sudo apt-get install -y python3-gi gir1.2-gtk-3.0 gir1.2-gstreamer-1.0 gir1.2-gst-plugins-base-1.0
sudo systemctl restart rkaiq_3A.service
python3 aim7-four-camera-preview.py
```

Appuyez sur `Ctrl+C` pour arrêter. L'exemple utilise `/dev/video53`, `/dev/video62`, `/dev/video44` et `/dev/video71`, mais les numéros de périphérique peuvent changer entre les images. Inspecter les appareils avec `v4l2-ctl --list-devices` et la topologie avec `media-ctl -p`, en sélectionnant le périphérique multimédia pertinent au besoin. Mettre à jour le script pour les nœuds de sortie du ISP. Les instructions officielles indiquent également que cet exemple de quatre caméras n'a pas été validé sur AIM5.

## Où quatre points de vue pourraient-ils prendre votre projet? {#where-could-four-viewpoints-take-your-project}

### Robotique et appareils mobiles : contrôlez d'abord la couverture {#robotics-and-mobile-devices-check-coverage-first}

Placez les caméras dans différentes directions et vérifiez si le châssis bloque leurs vues ou laisse des vides au fur et à mesure qu'une cible se déplace. L'aperçu aide à affiner les positions de montage avant de décider comment mettre en œuvre la reconnaissance, le suivi ou la fusion des capteurs.

### prototypes de vision machine: inspecter différentes surfaces {#machine-vision-prototypes-inspect-different-surfaces}

Viser les caméras à l'avant, côté ou zone de montage d'une pièce pour évaluer l'éclairage, la mise au point et le placement. Une application d'inspection des défauts nécessite toujours des échantillons représentatifs, des algorithmes validés et un déclenchement. La démonstration ne permet pas de mesurer la précision de détection ou le cycle de production.

### Éducation et développement : suivre le pipeline d'imagerie {#education-and-development-follow-the-imaging-pipeline}

L'utilisation de deux types de capteurs sur une plate-forme permet des expériences avec des arbres de dispositifs, des nœuds V4L2, le traitement ISP, 3A et GStreamer. Comparez l'opération monocaméra et multicamera, puis étendez l'application à l'enregistrement d'images ou à d'autres tâches.

### Edge AI: ajouter l'inférence après les travaux de capture {#edge-ai-add-inference-after-capture-works}

Une fois la capture stable, utilisez le [Guide de développement ArmSoM RKNN](https://docs.armsom.org/advanced-manual/rknn-sdk) pour déployer les modèles pris en charge. Commencez par vérifier la justesse et la latence sur un seul cours d'eau, puis ajoutez plus de cours d'eau et mesurez le pipeline complet. La cote 6 TOPS est une spécification matérielle; les résultats du modèle dépendent des opérateurs, de la quantification, de la taille des entrées et de la planification des ressources.

## Commencez à construire votre application de vision {#start-building-your-vision-application}

Utilisez cette démonstration pour vérifier la disposition de la caméra et le pipeline de logiciels, puis développez le flux de travail de capture et de traitement de votre application.

- [Explorer ArmSoM AIM7](https://www.armsom.org/aim7)
- [AIM7, AIM-IO et le tutoriel à quatre caméras](https://docs.armsom.org/zh/armsom-aim7#aim-io-四路摄像头同时预览)
- [Guide de déploiement du modèle RKNN](https://docs.armsom.org/advanced-manual/rknn-sdk)
- [Utilisation du terminal local dans les images du serveur ArmSoM](/fr/articles/armsom-server-hdmi-tty-console/)

Pour la sélection de la plateforme ou les demandes de renseignements sur le projet, contactez [sales@ArmSoM.org](mailto:sales@armsom.org) avec votre nombre de caméras, votre résolution cible, vos exigences de synchronisation et les algorithmes prévus pour que le système complet puisse être évalué.
