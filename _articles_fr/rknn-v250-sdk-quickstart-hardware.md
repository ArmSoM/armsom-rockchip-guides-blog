---
title: 'RKNN2 V2.5.0 Quickstart 2: connexion matérielle et contrôles ADB'
description: 'RKNN2 V2.5.0 swickstart 2: connexion matérielle et contrôles ADB · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 Quickstart 2: connexion matérielle et contrôles ADB'
translation_key: rknn-v250-sdk-quickstart-hardware
slug: rknn-v250-sdk-quickstart-hardware
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- RK3588
- RK3576
- V2.5.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Portée: RKNN2 V2.5.0 référence de plate-forme couvrant RK3562, la série RK3566/3568/3576/3588 et RV1126B. Une carte ArmSoM avec la même SoC a encore besoin d'un BSP, pilote NPU et Runtime correspondant; ne copiez pas directement la puissance de Rockchip EVB, USB ou firmware hypothèses. Les exigences relatives à l'hôte et au pilote sont énumérées ci-dessous. Aucune validation matérielle ArmSoM n'a été effectuée.

Adapté des sources locales de la version V2.5.0 chinoise et anglaise, en conservant les numéros de section. Le chinois utilise des chiffres chinois; l'anglais, le russe et l'allemand utilisent des chiffres anglais-source. Les enveloppes PDF, les tableaux et l'indentation de code sont restaurés. Les sorties d'exemple ne sont pas des tests ArmSoM.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RKNN2 V2.5.0 démarrage rapide 1: flux de déploiement, plates-formes et dépôts SDK](/fr/articles/rknn-v250-sdk-quickstart-deployment-flow/)

**RKNN2 V2.5.0 démarrage rapide 2: connexion matérielle et contrôles ADB**

[RKNN2 V2.5.0 démarrage rapide 3: Toolkit, Android/Linux Runtime et compilateurs](/fr/articles/rknn-v250-sdk-quickstart-environment/)

[RKNN2 V2.5.0 démarrage rapide 4: conversion et déploiement de MobileNet](/fr/articles/rknn-v250-sdk-quickstart-mobilenet/)

[RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5](/fr/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 swickstart 6: Docker, problèmes de démarrage et références](/fr/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 2. Connexion matérielle et vérifications {#2-hardware-connection-and-checks}

Ce chapitre ne couvre que les contrôles de connexion matérielle et de visibilité des appareils requis pour la première exécution.

### 2.1 Liste de contrôle du matériel {#21-hardware-checklist}

Le matériel suivant est nécessaire pour exécuter les programmes exemples dans ce document:

| Matériel | Quantité | Descriptif |
| --- | --- | --- |
| Ordinateur | 1 | Ubuntu 18.04/20.04/22.04 |
| Conseil du développement | 1 | RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B |
| Câble de données | 1 | Le type dépend du conseil de développement, voir la section 2.2. |
| Adaptateur d'alimentation | 1 | La spécification dépend du conseil de développement, voir la section 2.2. |

Remarque : En raison de différents lots de production, le type et l'emplacement de l'interface de câble de données de la carte de développement peuvent changer. Habituellement, l'interface avec le mot OTG imprimé sur elle est l'interface de câble de données.

### 2.2 Introduction au Conseil de développement et outils de connexion {#22-introduction-to-the-development-board-and-connection-tools}

**1. Conseil du développement**

RK3562 carte de développement:

![Figure source anglaise · PDF 8](/assets/images/rknn-v250/sdkquick/en/p008-figure-01.webp)

* Chiffre source en anglais · PDF 8*

Figure 2-1 Tableau de développement RK3562

RK3566 carte de développement:

![Figure source anglaise · PDF 9](/assets/images/rknn-v250/sdkquick/en/p009-figure-01.webp)

* Chiffre source anglais · PDF 9*

Figure 2-2 Tableau de développement RK3566

RK3568 carte de développement:

![Figure source anglaise · PDF 9](/assets/images/rknn-v250/sdkquick/en/p009-figure-02.webp)

* Chiffre source anglais · PDF 9*

Figure 2-3 Tableau de développement RK3568

RK3588 carte de développement:

![Figure source anglaise · PDF 9](/assets/images/rknn-v250/sdkquick/en/p009-figure-03.webp)

* Chiffre source anglais · PDF 9*

Figure 2-4 Tableau de développement RK3588

RK3576 carte de développement:

![Figure source en anglais · PDF 10](/assets/images/rknn-v250/sdkquick/en/p010-figure-01.webp)

* Chiffre source en anglais · PDF 10*

Figure 2-5 Tableau de développement RK3576

RV1126B carte de développement:

![Figure source en anglais · PDF 10](/assets/images/rknn-v250/sdkquick/en/p010-figure-02.webp)

* Chiffre source en anglais · PDF 10*

Figure 2-6 Tableau de développement RV1126B

RV1126B carte de développement (vue latérale):

![Figure source en anglais · PDF 10](/assets/images/rknn-v250/sdkquick/en/p010-figure-03.webp)

* Chiffre source en anglais · PDF 10*

Figure 2-7 Tableau de développement RV1126B (vue latérale)

**2. Câble de données**

Câble de données USB-A (pour les cartes de développement RK3562/RK3568):

![Figure source anglaise · PDF 11](/assets/images/rknn-v250/sdkquick/en/p011-figure-01.webp)

* Chiffre source en anglais · PDF 11*

Figure 2-8 Câble de données USB-A (pour les cartes de développement RK3562/RK3568)

Câble de données micro USB (pour la carte de développement RK3566):

![Figure source anglaise · PDF 11](/assets/images/rknn-v250/sdkquick/en/p011-figure-02.webp)

* Chiffre source en anglais · PDF 11*

Figure 2-9 Câble de données Micro USB (pour carte de développement RK3566)

Câble de données USB-C (pour les cartes de développement RK3576/RK3588):

![Figure source anglaise · PDF 11](/assets/images/rknn-v250/sdkquick/en/p011-figure-03.webp)

* Chiffre source en anglais · PDF 11*

Figure 2-10 Câble de données USB-C (pour les cartes de développement RK3576/RK3588)

**3. Adaptateur de puissance**

Adaptateur d'alimentation avec sortie 12V-2A (pour les cartes de développement RK3562/RK3566/RK3568):

![Chiffre source en anglais · PDF 12](/assets/images/rknn-v250/sdkquick/en/p012-figure-01.webp)

* Chiffre source en anglais · PDF 12*

Figure 2-11 Adaptateur d'alimentation avec sortie 12V-2A (pour les cartes de développement RK3562/RK3566/RK3568)

Adaptateur d'alimentation avec sortie 12V-3A (pour les cartes de développement RK3576/RK3588):

![Chiffre source en anglais · PDF 12](/assets/images/rknn-v250/sdkquick/en/p012-figure-02.webp)

* Chiffre source en anglais · PDF 12*

Figure 2-12 Adaptateur d'alimentation avec sortie 12V-3A (pour les cartes de développement RK3576/RK3588)

### 2.3 Connecter le Conseil du développement {#23-connect-the-development-board}

Prendre RK3568 comme exemple pour illustrer comment connecter la carte de développement à l'ordinateur :

1. Préparer un ordinateur avec Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04 système d'exploitation.

2. Trouvez l'emplacement de l'interface d'alimentation dans l'image et connectez l'adaptateur d'alimentation de la carte de développement.

3. Utilisez le câble de données pour connecter la carte de développement et l'ordinateur. (Notez que, en raison de différents lots de production, le type et l'emplacement de l'interface de câble de données de la carte de développement peuvent changer. Habituellement, l'interface avec le mot OTG imprimé sur elle est l'interface de câble de données.)

4. Allumez l'interrupteur et attendez que le système de carte de développement démarre.

5. Vérifier si le tableau de développement est connecté à l'ordinateur

Dans la fenêtre du terminal (interface de ligne de commande) de votre ordinateur, exécutez la commande suivante :

```text
# If adb has not been installed, please install it first using 'sudo apt install adb'
adb devices
```

Les informations de sortie d'une connexion réussie sont les suivantes, où 13af7b28115662cd est l'ID du périphérique de RK3568 (valeur exemple; la valeur réelle dépend de votre machine). S'il n'y a pas de périphérique affiché, veuillez vous référer à 6.1 adb périphériques montre aucun périphérique pour le dépannage.

```text
List of devices attached
13af7b28115662cd device
```

### 2.4 Vérifier l'état de connexion de l'appareil {#24-check-device-connection-status}

Avant de poursuivre l'installation et la conversion du modèle, assurez-vous qu'au moins tous les contrôles suivants sont effectués :

| Vérifier l'élément | Commande | Critères de réussite |
| --- | --- | --- |
| Outil de la BAD disponible | Version adb | Les informations de la version adb sont affichées normalement |
| Dispositif de carte visible | Dispositifs adb | Le tableau de développement apparaît dans la liste des appareils avec l'état du périphérique |

Après toutes les vérifications ci-dessus, continuer avec la préparation de l'environnement côté hôte et côté carte.

{% endraw %}
