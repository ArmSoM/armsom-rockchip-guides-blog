---
title: 'RV1103/RV1106 RKNN démarrage rapide 2: connexions matérielles et contrôles des appareils'
description: 'RV1103/RV1106 RKNN Quickstart 2: connexions matérielles et contrôles des appareils · RKNN2 V2.5.0'
excerpt: 'RV1103/RV1106 RKNN démarrage rapide 2: connexions matérielles et contrôles des appareils'
translation_key: rknn-v250-rv1106-hardware
slug: rknn-v250-rv1106-hardware
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- RV1103
- RV1106
- Mini Durée
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence plate-forme pour le démarrage rapide RKNN2 V2.5.0 RV1103/RV1103B/RV1106/RV1106B, en utilisant le pilote SDK, le pilote RKNPU2 et le librknnmrt.so correspondant. Aucune carte ArmSoM correspondante n'a été confirmée. Les sorties de log et d'inférence source Linux 5.10.160 sont des exemples, et non des tests matériels ArmSoM. Vérifiez la puissance, les connexions et les pilotes contre le BSP de la carte réelle.

Source: PDFs locaux en chinois et anglais V2.5.0. Le chinois utilise le texte et les chiffres chinois; l'anglais, le russe et l'allemand utilisent la source anglaise. Tous les chapitres techniques, commandes et tableaux sont conservés; les enveloppements de ligne PDF et l'indentation répertoire-arbre sont restaurés. Un pilote plus âgé dans un journal d'échantillons n'est pas la version recommandée; voir la recommandation de source ci-dessous. Vérifiez les téléchargements non appuyés et les installations de pip en fonction du SDK réel.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RV1103/RV1106 RKNN démarrage rapide 1: flux de déploiement, plates-formes et dépôts](/fr/articles/rknn-v250-rv1106-deployment-flow/)

**RV1103/RV1106 RKNN démarrage rapide 2: connexions matérielles et contrôles des appareils**

[RV1103/RV1106 RKNN démarrage rapide 3: environnement hôte et mini-temps de fonctionnement](/fr/articles/rknn-v250-rv1106-host-runtime/)

[RV1103/RV1106 RKNN démarrage rapide 4: conversion YOLOV5, déploiement Python et C](/fr/articles/rknn-v250-rv1106-yolov5/)

[RV1103/RV1106 RKNN Quickstart 5: Docker, numéros et références de première sortie](/fr/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 2. Connexion matérielle et vérification {#2-hardware-connection-and-check}

Ce chapitre ne couvre que les contrôles de connexion matérielle et de visibilité des appareils requis pour la première exécution. Après avoir confirmé que le tableau de développement peut être reconnu par l'ordinateur par l'intermédiaire de la BAD, continuer avec l'installation d'environnement et la conversion de modèle.

### 2.1 Liste de contrôle du matériel {#21-hardware-checklist}

Le matériel suivant est nécessaire pour exécuter les exemples dans ce guide:

| Matériel | Quantité |
| --- | --- |
| Ordinateur Ubuntu | 1 |
| Tableau de développement RV1103/RV1103B/RV1106/RV1106B | 1 |
| Câble de données micro USB | 1 |
| Adaptateur d'alimentation 12V-2A | 1 |

### 2.2 Introduction au conseil de développement et aux outils de connexion {#22-introduction-to-development-board-and-connection-tools}

Conseil de développement RV1103

![Figure source en anglais · PDF 10](/assets/images/rknn-v250/rv1106/en/p010-figure-01.webp)

* Chiffre source en anglais · PDF 10*

Figure 2-1 Tableau de développement RV1103

Conseil de développement RV1103B

![Figure source en anglais · PDF 10](/assets/images/rknn-v250/rv1106/en/p010-figure-02.webp)

* Chiffre source en anglais · PDF 10*

Figure 2-2 Tableau de développement RV1103B

Conseil de développement RV1106

![Figure source anglaise · PDF 11](/assets/images/rknn-v250/rv1106/en/p011-figure-01.webp)

* Chiffre source en anglais · PDF 11*

Figure 2-3 Tableau de développement RV1106

Câble de données micro USB

![Figure source anglaise · PDF 11](/assets/images/rknn-v250/rv1106/en/p011-figure-02.webp)

* Chiffre source en anglais · PDF 11*

Figure 2-4 Câble de données micro USB

Adaptateur de puissance

![Chiffre source en anglais · PDF 12](/assets/images/rknn-v250/rv1106/en/p012-figure-01.webp)

* Chiffre source en anglais · PDF 12*

Figure 2-5 Adaptateur d'alimentation avec sortie 12V-2A

### 2.3 Connecter le Conseil du développement {#23-connect-the-development-board}

Les étapes suivantes utilisent RV1106 comme exemple pour illustrer comment connecter la carte de développement à l'ordinateur :

1. Préparer un ordinateur en cours d'exécution Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04.

2. Localiser le connecteur d'alimentation sur la carte de développement et connecter l'adaptateur d'alimentation.

3. Utilisez un câble de données pour connecter la carte de développement à l'ordinateur. En raison des différences entre les lots de production, le type et l'emplacement du connecteur de câble de données peuvent varier. Généralement, le connecteur OTG sur la carte est le connecteur de câble de données.

4. Allumez le commutateur d'alimentation et attendez que le système de carte de développement démarre.

![Figure source anglaise · PDF 13](/assets/images/rknn-v250/rv1106/en/p013-figure-01.webp)

* Chiffre source en anglais · PDF 13*

Figure 2-6 Tableau de développement RV1106

### 2.4 Vérifier l'état de la connexion de l'appareil {#24-check-the-device-connection-status}

Exécutez les commandes suivantes dans le terminal informatique :

```text
# Install adb if it is not already installed
sudo apt install adb

# Query ADB devices
adb devices
```

Lorsque la connexion est réussie, la sortie est similaire à ce qui suit. 421ca310c9b9242b est l'ID du périphérique RV1106 dans cet exemple; l'ID du périphérique dépend de votre carte.

```text
List of devices attached
421ca310c9b9242b device
```

Avant de poursuivre l'installation et la conversion du modèle, confirmer au moins les vérifications suivantes:

| Vérifier l'élément | Commande | Résultat prévu |
| --- | --- | --- |
| La BAD est disponible | Version adb | Les informations de la version ADB sont affichées correctement |
| Le conseil de développement est visible | Dispositifs adb | Le tableau apparaît dans la liste avec le dispositif d'état |

Si aucun appareil n'est affiché par les appareils adb, se reporter à 6.1 Dispositif ne peut pas être reconnu.

{% endraw %}
