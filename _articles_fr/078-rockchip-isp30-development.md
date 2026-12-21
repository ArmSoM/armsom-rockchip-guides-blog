---
title: 'Développement de Rockchip ISP30: API complète RK3588 RkAiq et guide de débogage'
description: Référence complète ISP30 V1.2.5 couvrant le contrôle système RkAiq, AE/AWB/AF, modules de traitement d'images, réglage, débogage et formats RK-RAW.
translation_key: 078-rockchip-isp30-development
slug: 078-rockchip-isp30-development
lang: fr
date: '2026-10-19'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- ISP30
- RK3588
- RkAiq
- AE
- AWB
- AF
keywords: ArmSoM Rockchip RK3588 ISP30 API RkAiq
excerpt: Référence complète ISP30 V1.2.5 couvrant le contrôle système RkAiq, AE/AWB/AF, modules de traitement d'images, réglage, débogage et formats RK-RAW.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Développement de Rockchip ISP30: API complète RK3588 RkAiq et guide de débogage

Cette référence de plate-forme conserve le corps technique complet de la source 436 pages en anglais V1.2.5 (PDF pp.16-436), y compris les formats RK-RAW et les chapitres d'erreur et d'abréviation. Aucun PDF chinois correspondant n'a été fourni. Le chinois et le russe sont des traductions complètes de cette version en anglais; les 42 chiffres techniques originaux proviennent du PDF anglais, y compris les étiquettes chinoises déjà présentes. Dix tableaux de mise en page/format RAW basés sur l'image sont également transcrits comme des tableaux modifiables. Aucune image de toute la page ne remplace le corps.

La source spécifie RK3588 / Linux 5.10, avec BuildRoot et Android marqués Y et Debian et Yocto marqués N. Ce sont des enregistrements sources historiques, pas une promesse de support dans chaque BSP. Pour ArmSoM boards, vérifier la génération exacte SoC, ISP, sensor/VCM, noyau, bibliothèque AIQ, fichier IQ et branche SDK/BSP d'abord. ArmSoM Sige7 est un tableau RK3588 , mais les API et exemples de cet article n'ont pas été validés sur son matériel. Toutes les mesures et exemples appartiennent à la source ; aucune commande matérielle ou opération caméra/moteur n'a été exécutée.

**Questions d'origine :** les titres d'API répétés, les générations et types de ISP mixtes, les unités contradictoires, les par défaut, les niveaux de log et les descriptions de champ RAW sont conservés et énumérés dans les notes rédactionnelles. Les valeurs et les identifiants ne sont pas corrigés silencieusement. Les commentaires du code demeurent dans leur langue originale. Commandes et API peuvent modifier l'état de la caméra ou du moteur; adapter et revoir avant utilisation.

[NOTES EDITORIELS](/docs/rockchip-isp30-development/EDITORIAL-NOTES.md) · [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [Documentation de la caméra ArmSoM](https://docs.armsom.org/sige-family-started) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.16; unit 0 -->

## 1. Aperçu général {#1---general-overview}

<!-- Source EN PDF p.16; unit 1 -->

### 1.1 Diagramme de structure {#11---structure-diagram}

<!-- Source EN PDF p.16; unit 2 -->

![Figure technique originale — PDF p.16](/assets/localized/figures/en/6d8627df1431a044139e.webp)

<!-- Source EN PDF p.16; unit 3 -->

RK3588 VI en tant que terme général pour les modules d'entrée vidéo, contient:

<!-- Source EN PDF p.16; unit 4 -->

Partie d'interface et acquisition de données: C/DPHY, DVP, CSI, VICAP

<!-- Source EN PDF p.16; unit 5 -->

Partie de traitement d'image: ISP-0,ISP-1,FEC-0,FEC-1

<!-- Source EN PDF p.16; unit 6 -->

Le FSI RK3588 appartient à la version RK ISP v3.0, et les documents suivants sont identifiés comme ISP30.

<!-- Source EN PDF p.16; unit 7 -->

### 1.2 mode de fonctionnement {#12---mode-of-operation}

<!-- Source EN PDF p.16; unit 8 -->

Système unique de communication par satellite (SIG) (capteur d'image CMOS):

<!-- Source EN PDF p.16; unit 9 -->

Mode passant/en ligne RAW : Les flèches bleues du diagramme de bloc indiquent le flux de données 1.0 chemin

<!-- Source EN PDF p.16; unit 10 -->

Mode de lecture/de non-ligne brute: les flèches orange du diagramme de bloc indiquent le trafic 1.1, 1.2 chemins

<!-- Source EN PDF p.16; unit 11 -->

Mode 2-en-1 du FSI pour un seul CIS:

<!-- Source EN PDF p.16; unit 12 -->

Le mode 2-en-1 prend en charge ISP-0/ISP-1 pour traiter séparément les parties gauche et droite d'une seule image CIS pour supporter la grande résolution CIS.

<!-- Source EN PDF p.16; unit 13 -->

Multi-CIS :

<!-- Source EN PDF p.17; unit 14 -->

Un seul ISP adopte le mode Raw readback/offline, qui peut prendre en charge les entrées multi-CIS dans le multiplexage de division du temps.

<!-- Source EN PDF p.17; unit 15 -->

### 1.3 Aperçu des performances et des contraintes {#13---overview-of-performance-and-constraints}

<!-- Source EN PDF p.17; unit 16 -->

Résolutions et résultats soutenus :

<!-- Source EN PDF p.17; unit 17 -->

| Mode de travail | Débit | Résolution maximale | Résolution minimale appuyée |
|---|---|---|---|
| SAI unique | 16Méga@30fps | 4672x3504 | 208x128 |
| Double FSI 2-en-1 CIS unique | 32Méga@30fps | 8064x6048 | \ |

<!-- Source EN PDF p.17; unit 18 -->

Prise en charge de la saisie des données Raw12.

<!-- Source EN PDF p.17; unit 19 -->

ISP30 prend en charge le traitement des données Raw12. L'entrée de données Raw14 rejette les bits faibles pour le traitement Raw12. L'entrée de données d'image avec une largeur de bits inférieure à 12 bits complète le traitement de faible bits à Raw12.

<!-- Source EN PDF p.17; unit 20 -->

Soutien pour Bayer couleur CIS, Mono CIS.

<!-- Source EN PDF p.17; unit 21 -->

Prise en charge HDR 3-en-1 multi-cadres. Les types de SID HDR suivants sont pris en charge:

<!-- Source EN PDF p.17; unit 22 -->

| HDR multiexposition | Appui à la plate-forme RK | CIS | Appliquer |
|---|---|---|---|
| Séquentiel / Base de trame HDR | ISP20: RV1109/RV1126 etc. ISP21: RK356X etc. ISP30: RK3588 ISP32: RV1106 | OV4689 | IPC/CVR |
| Démarrage / DOL HDR | ISP20: RV1109/RV1126 etc. ISP21: RK356X etc. ISP30: RK3588 ISP32: RV1106 | OS04A10 IMX464 AR0239 | IPC/CVR |
| DCG HDR | ISP20: RV1109/RV1126 etc. ISP21: RK356X etc. ISP30: RK3588 ISP32: RV1106 | OS04A10 IMX585 | IPC/CVR |
| PME HDR | N | IMX378 | Consommateurs |
| BME HDR | N | IMX258 | Consommateurs |
| QBC HDR | N | OV50C40 IMX586 | Consommateurs |
| Débordement latéral HDR | N | AR0821 | IPC |
| pixel de division | N | OV10640 | CVR |

<!-- Source EN PDF p.17; unit 23 -->

Latence la plus faible pour la sortie de données ISP30 à l'étape de notification DDR en mode Raw pass-through/online : environ 15 heures de transmission d'images.

<!-- Source EN PDF p.18; unit 24 -->

En mode multiplexage temps-division FSI, un seul FSI supporte jusqu'à quatre entrées source de données.

<!-- Source EN PDF p.18; unit 25 -->

En mode RAW passant/en ligne, le cadre minimal d'image est effacé par 136 lignes et la ligne minimale d'image est effacée par 16 pixels

<!-- Source EN PDF p.18; unit 26 -->

Le module CSM ne supporte pas la conversion de la plage de fréquences YUV, voir la description de l'API du module IMGPROC/CSM pour plus de détails

<!-- Source EN PDF p.18; unit 27 -->

## 2. Aperçu général {#2---overview}

<!-- Source EN PDF p.18; unit 28 -->

ISP30 comprend une série de modules d'algorithmes de traitement d'images, notamment: correction du courant sombre, correction du pixel mort, 3A, HDR, correction de l'ombre de lentille, correction de distorsion de lentille, 3DLUT, dénigrement (y compris le domaine RAW, réduction du bruit multi-cadres, dénigrement des couleurs, etc.), affûtage, etc.

<!-- Source EN PDF p.18; unit 29 -->

ISP30 inclut l'implémentation d'algorithmes matériels et la partie de contrôle logique logiciel, RkAiq est l'implémentation de la partie de contrôle logique logiciel.

<!-- Source EN PDF p.18; unit 30 -->

Les principales fonctions du module logiciel RkAiq sont : obtenir des statistiques d'image du pilote ISP, combiner les paramètres de l'IQ Tuning, utiliser une série d'algorithmes pour calculer les nouveaux paramètres ISP, Sensor et autres paramètres matériels, et itérer en permanence le processus pour finalement obtenir le meilleur effet image.

<!-- Source EN PDF p.18; unit 31 -->

### 2.1 Description des caractéristiques {#21---feature-description}

<!-- Source EN PDF p.18; unit 32 -->

![Figure technique originale — PDF p.18](/docs/rockchip-isp30-development/assets/en-p018-X701.webp)

<!-- Source EN PDF p.18; unit 33 -->

Figure 1-1 Schéma de bloc système ISP21

<!-- Source EN PDF p.18; unit 34 -->

Le diagramme global du logiciel et du matériel de ISP30 est illustré à la figure 1-1. Le capteur envoie un flux de données au PSI HW, qui, en bout de ligne, sort de l'image après une série d'ALGORITHMS DE TRAITEMENT DE L'IMAGE. RkAiq obtient en permanence des données statistiques de ISP HW et génère de nouveaux paramètres à travers des algorithmes tels que 3A pour se réalimenter dans chaque module matériel. L'outil de réglage peut déboguer les paramètres en ligne en temps réel, et après débogage, un nouveau fichier de paramètres IQ peut être enregistré et généré.

<!-- Source EN PDF p.19; unit 35 -->

### 2.2 Architecture RkAiq {#22---rkaiq-architecture}

<!-- Source EN PDF p.19; unit 36 -->

![Figure technique originale — PDF p.19](/docs/rockchip-isp30-development/assets/en-p019-X706.webp)

<!-- Source EN PDF p.19; unit 37 -->

Figure 1-2 Diagramme d'architecture générale de RkAiq

<!-- Source EN PDF p.19; unit 38 -->

1\. L'idée de conception logicielle ISP30 RkAiq est présentée à la figure 1-2. Elle est principalement divisée en quatre parties:

<!-- Source EN PDF p.19; unit 39 -->

1\. La bibliothèque dynamique de RkAiq. La bibliothèque contient la partie logique principale, qui est responsable d'obtenir des statistiques du pilote et de les transmettre aux bibliothèques d'algorithmes individuelles.

<!-- Source EN PDF p.19; unit 40 -->

2\. Algo libs Intégré , La bibliothèque d'algorithmes statiques fournie par Rk est enregistrée par défaut avec la bibliothèque dynamique de RkAiq.

<!-- Source EN PDF p.19; unit 41 -->

3\. client 3A libs ─ Les clients peuvent implémenter leur propre bibliothèque d'algorithmes 3A ou d'autres bibliothèques d'algorithmes selon la définition de l'interface de la bibliothèque d'algorithmes. Après avoir enregistré une bibliothèque d'algorithmes personnalisée avec la bibliothèque dynamique de la Lib RkAiq, vous pouvez choisir d'exécuter la bibliothèque personnalisée ou la bibliothèque Rk selon l'interface fournie.

<!-- Source EN PDF p.19; unit 42 -->

4\. Fichier IQ -IQ tuning result files stocker les paramètres liés à l'algorithme et certains paramètres statiques du système tels que CIS.

<!-- Source EN PDF p.20; unit 43 -->

### 2.3 Architecture logicielle {#23---software-architecture}

<!-- Source EN PDF p.20; unit 44 -->

![Figure technique originale — PDF p.20](/docs/rockchip-isp30-development/assets/en-p020-X710.webp)

<!-- Source EN PDF p.20; unit 45 -->

Figure 1-3 Diagramme de bloc de l'architecture logicielle

<!-- Source EN PDF p.20; unit 46 -->

Le diagramme de bloc logiciel ISP30 est illustré à la figure 1-3. Il est divisé en trois couches :

<!-- Source EN PDF p.20; unit 47 -->

1\. couche du noyau , ce calque contient tous les pilotes matériels pour le système de la caméra, principalement les pilotes ISP, les pilotes de capteurs, les pilotes VCM, les pilotes de lampe de poche, les pilotes IrCutter, etc. Les pilotes sont basés sur V4L2 et le cadre Media.

<!-- Source EN PDF p.20; unit 48 -->

2\. framework layer - - , ce calque est la couche d'intégration de la lib RkAiq, qui a deux méthodes d'intégration:

<!-- Source EN PDF p.20; unit 49 -->

Mode IspServer De cette façon, la lib Rkaiq fonctionne sur le processus autonome d'IspServer, avec lequel le client communique via dbus. En outre, cette méthode peut fournir des images avec effet de débogage ISP pour les applications tierces existantes telles que v4L-CTL sans modifier le code source.

<!-- Source EN PDF p.20; unit 50 -->

L'intégration directe RkAiq lib peut être intégrée directement dans les applications.

<!-- Source EN PDF p.20; unit 51 -->

3\. couche utilisateur. couche d'application utilisateur.

<!-- Source EN PDF p.21; unit 52 -->

### 2.4 Processus logiciels {#24---software-processes}

<!-- Source EN PDF p.22; unit 53 -->

![Figure technique originale — PDF p.22](/docs/rockchip-isp30-development/assets/en-p022-X717.webp)

<!-- Source EN PDF p.23; unit 54 -->

Figure 1-4 Diagramme de flux

<!-- Source EN PDF p.23; unit 55 -->

Le processus d'appel d'interface RkAiq est illustré à la figure 1-4. La partie pointillée de la case dans la figure est facultative, et la partie police bleue est la configuration que l'application doit utiliser avec le processus RkAiq.

<!-- Source EN PDF p.23; unit 56 -->

Configurer le pipeline multimédia , configurer le pipeline ISP30, comme la résolution de sortie du capteur, etc., le pilote a une configuration par défaut. rk_aiq_uapi2_sysctl_init= Initialiser RkAiq, y compris les paramètres de réglage IQ et l'initialisation de différentes bibliothèques d'algorithmes. autres Params Aiq ou algo uapis= Optionnellement, vous pouvez configurer les paramètres requis à travers l'interface API fournie par chaque algorithme, et enregistrer des bibliothèques d'algorithmes tiers. rk_aiq_uapi2_sysctl_prepare= Préparation des paramètres d'initialisation de chaque bibliothèque d'algorithmes et de chaque module matériel, et les régler au pilote.

<!-- Source EN PDF p.23; unit 57 -->

Capture vidéo start. . Ce processus est activé pour le trafic ISP de l'application, et le processus doit être appelé après rk_aiq_uapi2_sysctl_prepare.

<!-- Source EN PDF p.23; unit 58 -->

rk_aiq_uapi2_sysctl_start .Démarrer le flux interne RkAiq, après que l'appel d'interface ait été réussi, le capteur commence à produire des données, le ISP commence à traiter des données et sort l'image traitée.

<!-- Source EN PDF p.23; unit 59 -->

Rkaiq fonctionne -RkAiq obtient en permanence des statistiques du pilote ISP, appelle des algorithmes tels que 3A pour calculer de nouveaux paramètres et applique de nouveaux paramètres au pilote. PC Online Tuning Tool -Le PC peut ajuster les paramètres en ligne via l'outil Tuning Tool. video capture stop -Avant d'arrêter le processus RkAiq, vous devez arrêter la section de flux de données. rk_aiq_uapi2_sysctl_stop-Stop le processus de fonctionnement RkAiq. Vous pouvez ajuster les paramètres et le redémarrer ou le démarrer directement.

<!-- Source EN PDF p.23; unit 60 -->

rk_aiq_uapi2_sysctl_deinit , désinitialisez RkAiq.

<!-- Source EN PDF p.23; unit 61 -->

### 2.5 Description de l'API {#25---api-description}

<!-- Source EN PDF p.23; unit 62 -->

Les API fournies par RKAiq sont divisées en deux niveaux : les API de niveau fonctionnel et les API de niveau module.

<!-- Source EN PDF p.23; unit 63 -->

API de niveau fonctionnel : Basé sur l'emballage API de niveau module, principalement pour les applications de produit basé sur une conception fonctionnelle simple du module.

<!-- Source EN PDF p.23; unit 64 -->

API de niveau module : Paramètres et requêtes détaillés pour ce module, sans différenciation des fonctions de l'API.

<!-- Source EN PDF p.23; unit 65 -->

Les API de niveau module fournies par RKAiq supportent les modes synchrones et asynchrones, et les API de niveau fonctionnel sont encapsulées par défaut dans le mode synchrone des API de niveau module.

<!-- Source EN PDF p.23; unit 66 -->

Mode Sync : Ce mode est une API de blocage, l'AIQ met à jour fondamentalement les paramètres avec des images vidéo comme granularité, et en mode synchrone, le temps que le thread appelant l'API peut être bloqué &lt;= temps du cycle d'images vidéo.

<!-- Source EN PDF p.23; unit 67 -->

Mode asynchrone (ASync) : Ce mode est une API non-bloquante, le framework AIQ stockera les paramètres de configuration de l'API dans le tampon de paramètres internes et définira le dernier paramètre de configuration de l'ISP sur le matériel à l'époque.

<!-- Source EN PDF p.23; unit 68 -->

Instructions pour l'utilisation du mode asynchrone synchrone des API de niveau module

<!-- Source EN PDF p.23; unit 69 -->

La deuxième structure de paramètres de l'API au niveau du module est généralement une collection de paramètres de réglage, appelée structure de propriété. Les membres internes de la structure rk_aiq_uapi_sync_t peuvent configurer le mode d'appel de l'API actuelle, en se référant aux types de données suivants pour plus de détails :

<!-- Source EN PDF p.24; unit 70 -->

#### 2.5.1  rk_aiq_uapi_sync_t {#251--rk_aiq_uapi_sync_t}

<!-- Source EN PDF p.24; unit 71 -->

-Description du module mode synchronisation

<!-- Source EN PDF p.24; unit 72 -->

Définition

<!-- Source EN PDF p.24; unit 73 -->

```text
 typedef struct rk_aiq_uapi_sync_s {
     rk_aiq_uapi_mode_sync_e     sync_mode;
     bool                        done;
 } rk_aiq_uapi_sync_t;
```

<!-- Source EN PDF p.24; unit 74 -->

Membre

<!-- Source EN PDF p.24; unit 75 -->

| Nom du membre | Descriptif |
|---|---|
| sync_mode | @setAttrib: Drapeau pour le mode de mise à jour des paramètres; RK_AIQ_UAPI_MODE_DEFAULT: Le mode par défaut est synchrone. RK_AIQ_UAPI_MODE_SYNC: Mode synchrone. RK_AIQ_UAPI_MODE_ASYNC: Mode asynchrone. @getAttrib: RK_AIQ_UAPI_MODE_DEFAULT: Obtenez la dernière propriété définie par défaut (sync_mode == RK_AIQ_UAPI_MODE_ASYNC), peut ne pas prendre effet encore RK_AIQ_UAPI_MODE_SYNC: Obtenez les propriétés actuellement utilisées. RK_AIQ_UAPI_MODE_ASYNC : Même que RK_AIQ_UAPI_MODE_DEFAULT. |
| Fait | @done (parsm out): Drapeau pour l'état de mise à jour des paramètres, true pour la mise à jour des paramètres, false pour le paramètre non mis à jour. |

<!-- Source EN PDF p.24; unit 76 -->

Le code de référence de l'API AIQ est divisé en modules, et des exemples d'API sont fournis séparément, ce qui est recommandé aux clients de se référer directement à

<!-- Source EN PDF p.24; unit 77 -->

rkisp_demo/demo/échantillon

<!-- Source EN PDF p.25; unit 78 -->

| Nom du fichier | Module |
|---|---|
| sample_3dlut_module.cpp | 3DLUT |
| sample_ccm_module.cpp | CCM |
| sample_csm_module.cpp | CSM |
| sample_ablc_module.cpp | BLC |
| sample_abayer2dnr_module.cpp | BayerNR 2D |
| sample_abayertnr_module.cpp | BayerNR 3D |
| sample_aynr_module.cpp | YNR |
| sample_acnr_module.cpp | CNR |
| sample_asharp_module.cpp | Écarlate |
| sample_amerge_module.cpp | Fusion (HDR) |
| sample_adrc_module.cpp | DRC |
| sample_adehaze_module.cpp | Dehaze &amp; Améliorer |
| sample_agamma_module.cpp | Gamma |
| sample_awb_module.cpp | AWB |
| sample_ae_module.cpp | AE |
| sample_af_module.cpp | AF |

<!-- Source EN PDF p.25; unit 79 -->

## 3. Contrôle du système {#3---system-control}

<!-- Source EN PDF p.25; unit 80 -->

### 3.1 Aperçu général {#31---feature-overview}

<!-- Source EN PDF p.25; unit 81 -->

La section de contrôle du système contient la configuration des attributs publics AIQ, l'initialisation de l'AIQ, l'exécution de l'AIQ, la sortie de l'AIQ, le réglage des modules AIQ et d'autres fonctions.

<!-- Source EN PDF p.25; unit 82 -->

### 3.2 Référence API {#32---api-reference}

<!-- Source EN PDF p.25; unit 83 -->

#### 3.2.1  rk_aiq_uapi2_sysctl_preInit {#321--rk_aiq_uapi2_sysctl_preinit}

<!-- Source EN PDF p.25; unit 84 -->

Description Avant d'initialiser l'AIQ, préréglez certains paramètres, comme le fichier IQ utilisé.

<!-- Source EN PDF p.25; unit 85 -->

-Grammar

<!-- Source EN PDF p.26; unit 86 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_preInit (const char* sns_ent_name,
                          rk_aiq_working_mode_t mode,
                          const char* force_iq_file);
```

<!-- Source EN PDF p.26; unit 87 -->

-Paramètres

<!-- Source EN PDF p.26; unit 88 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sns_ent_name | nom de l'entité du capteur | Entrée |
| mode | Mode de fonctionnement du FSI | Entrée |
| force_iq_file | Fichier iq obligatoire | Entrée |

<!-- Source EN PDF p.26; unit 89 -->

Valeur de retour

<!-- Source EN PDF p.26; unit 90 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.26; unit 91 -->

[Exigences]

<!-- Source EN PDF p.26; unit 92 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.26; unit 93 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.26; unit 94 -->

Remarque

<!-- Source EN PDF p.26; unit 95 -->

Doit précéder l'appel rk_aiq_uapi2_sysctl_init

<!-- Source EN PDF p.26; unit 96 -->

Le mode paramètre est utilisé uniquement pour sélectionner les fichiers IQ, et ne configure pas le mode d'exploitation ISP, qui doit être configuré dans rk_aiq_uapi2_sysctl_prepare. Si le paramètre force_iq_file n'est pas vide, le paramètre mode est invalide

<!-- Source EN PDF p.26; unit 97 -->

Paramètre force_iq_file est le chemin complet

<!-- Source EN PDF p.26; unit 98 -->

Cette fonction n'est pas requise et est utilisée uniquement pour modifier certains paramètres par défaut avant rk_aiq_uapi2_sysctl_init

<!-- Source EN PDF p.26; unit 99 -->

#### 3.2.2  rk_aiq_uapi2_sysctl_preInit_scene {#322--rk_aiq_uapi2_sysctl_preinit_scene}

<!-- Source EN PDF p.26; unit 100 -->

-Description - Avant d'initialiser l'AIQ, sélectionnez les paramètres de scénario IQ.

<!-- Source EN PDF p.26; unit 101 -->

-Grammar

<!-- Source EN PDF p.26; unit 102 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_preInit_scene (const char* sns_ent_name,
                          const char *main_scene,
                         const char *sub_scene);
```

<!-- Source EN PDF p.26; unit 103 -->

-Paramètres

<!-- Source EN PDF p.27; unit 104 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sns_ent_name | nom de l'entité du capteur | Entrée |
| main_scene | Pour la scène principale, les valeurs sont définies dans le fichier IQ | Entrée |
| sub_scene | Pour les sous-scénarios, les valeurs sont définies dans le fichier IQ | Entrée |

<!-- Source EN PDF p.27; unit 105 -->

Valeur de retour

<!-- Source EN PDF p.27; unit 106 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.27; unit 107 -->

[Exigences]

<!-- Source EN PDF p.27; unit 108 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.27; unit 109 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.27; unit 110 -->

Remarque

<!-- Source EN PDF p.27; unit 111 -->

Doit précéder l'appel rk_aiq_uapi2_sysctl_init

<!-- Source EN PDF p.27; unit 112 -->

main_scene doit être sélectionné en fonction du tableau de scène principal dans le fichier IQ, la valeur par défaut est généralement "normale"

<!-- Source EN PDF p.27; unit 113 -->

sub_scene doit être sélectionné en fonction du tableau sous-scène dans la scène principale du fichier IQ, la valeur par défaut est généralement « jour »

<!-- Source EN PDF p.27; unit 114 -->

Puisque la scène sélectionnée par défaut est normale, si vous voulez exécuter hdr-day ou d'autres modes personnalisés, vous devez appeler cette fonction pour spécifier, sinon le paramètre IQ peut être incorrect

<!-- Source EN PDF p.27; unit 115 -->

#### 3.2.3  rk_aiq_uapi2_sysctl_switch_scene {#323--rk_aiq_uapi2_sysctl_switch_scene}

<!-- Source EN PDF p.27; unit 116 -->

-Description - Après initialisation de l'AIQ, changez les paramètres du scénario IQ.

<!-- Source EN PDF p.27; unit 117 -->

-Grammar

<!-- Source EN PDF p.27; unit 118 -->

```text
 int
 rk_aiq_uapi2_sysctl_switch_scene (const rk_aiq_sys_ctx_t* sys_ctx,
                          const char *main_scene,
                         const char *sub_scene);
```

<!-- Source EN PDF p.27; unit 119 -->

-Paramètres

<!-- Source EN PDF p.27; unit 120 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| main_scene | Pour la scène principale, les valeurs sont définies dans le fichier IQ | Entrée |
| sub_scene | Pour les sous-scénarios, les valeurs sont définies dans le fichier IQ | Entrée |

<!-- Source EN PDF p.28; unit 121 -->

Valeur de retour

<!-- Source EN PDF p.28; unit 122 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.28; unit 123 -->

[Exigences]

<!-- Source EN PDF p.28; unit 124 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.28; unit 125 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.28; unit 126 -->

Remarque

<!-- Source EN PDF p.28; unit 127 -->

Appelé après rk_aiq_uapi2_sysctl_init

<!-- Source EN PDF p.28; unit 128 -->

main_scene doit être sélectionné en fonction du tableau des scènes principales dans le fichier IQ

<!-- Source EN PDF p.28; unit 129 -->

sub_scene doit être sélectionné en fonction du tableau des sous-coulisses de la scène principale dans le fichier IQ

<!-- Source EN PDF p.28; unit 130 -->

Cette interface implique un changement dynamique de QI, qui n'est actuellement pas testé et peut entraîner des résultats inattendus, donc utiliser avec prudence

<!-- Source EN PDF p.28; unit 131 -->

#### 3.2.4  rk_aiq_uapi2_sysctl_init {#324--rk_aiq_uapi2_sysctl_init}

<!-- Source EN PDF p.28; unit 132 -->

-Description - Initialiser le contexte de QAI.

<!-- Source EN PDF p.28; unit 133 -->

-Grammar

<!-- Source EN PDF p.28; unit 134 -->

```text
 rk_aiq_sys_ctx_t*
 rk_aiq_uapi2_sysctl_init (const char* sns_ent_name,
                          const char* iq_file_dir,
                          rk_aiq_error_cb err_cb,
                          rk_aiq_metas_cb metas_cb);
```

<!-- Source EN PDF p.28; unit 135 -->

-Paramètres

<!-- Source EN PDF p.28; unit 136 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sns_ent_name | nom de l'entité du capteur | Entrée |
| iq_file_dir | Chemin du fichier de paramètres d'étalonnage | Entrée |
| err_cb | Fonction de rappel d'erreur, qui peut être NULL | Entrée |
| metas_cb | La fonction de callback des données méta, qui peut être NULL | Entrée |

<!-- Source EN PDF p.28; unit 137 -->

Valeur de retour

<!-- Source EN PDF p.28; unit 138 -->

| Valeur de retour | Descriptif |
|---|---|
| rk_aiq_sys_ctx_t* | Pointeur de contexte AIQ |

<!-- Source EN PDF p.29; unit 139 -->

[Exigences]

<!-- Source EN PDF p.29; unit 140 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.29; unit 141 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.29; unit 142 -->

Remarque

<!-- Source EN PDF p.29; unit 143 -->

Doit précéder les autres appels de fonction.

<!-- Source EN PDF p.29; unit 144 -->

#### 3.2.5  rk_aiq_uapi2_sysctl_deinit {#325--rk_aiq_uapi2_sysctl_deinit}

<!-- Source EN PDF p.29; unit 145 -->

Description Déinitialisez le contexte de QAI.

<!-- Source EN PDF p.29; unit 146 -->

-Grammar

<!-- Source EN PDF p.29; unit 147 -->

```text
 void
 rk_aiq_uapi2_sysctl_deinit( rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.29; unit 148 -->

-Paramètres

<!-- Source EN PDF p.29; unit 149 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.29; unit 150 -->

Valeur de retour

<!-- Source EN PDF p.29; unit 151 -->

| Valeur de retour | Descriptif |
|---|---|
| Aucun | Aucun |

<!-- Source EN PDF p.29; unit 152 -->

[Exigences]

<!-- Source EN PDF p.29; unit 153 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.29; unit 154 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.29; unit 155 -->

Remarque

<!-- Source EN PDF p.29; unit 156 -->

Ne devrait pas être appelé lorsque l'AIQ est dans l'état de départ.

<!-- Source EN PDF p.29; unit 157 -->

#### 3.2.6  rk_aiq_uapi2_sysctl_prepare {#326--rk_aiq_uapi2_sysctl_prepare}

<!-- Source EN PDF p.29; unit 158 -->

Description Préparation de l'environnement d'exploitation du QAI.

<!-- Source EN PDF p.29; unit 159 -->

-Grammar

<!-- Source EN PDF p.29; unit 160 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_prepare(const rk_aiq_sys_ctx_t* ctx,
                            uint32_t  width,
                            uint32_t  height,
                            rk_aiq_working_mode_t mode);
```

<!-- Source EN PDF p.30; unit 161 -->

-Paramètres

<!-- Source EN PDF p.30; unit 162 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| largeur | La largeur de résolution de la sortie du capteur, qui est utilisée uniquement pour la vérification | Entrée |
| hauteur | La hauteur de résolution de la sortie du capteur, qui est utilisée uniquement pour la vérification | Entrée |
| mode | Mode d'exploitation du pipeline (NORMAL/HDR) | Entrée |

<!-- Source EN PDF p.30; unit 163 -->

Valeur de retour

<!-- Source EN PDF p.30; unit 164 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.30; unit 165 -->

[Exigences]

<!-- Source EN PDF p.30; unit 166 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.30; unit 167 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.30; unit 168 -->

Remarque

<!-- Source EN PDF p.30; unit 169 -->

Doit être appelé avant la fonction rk_aiq_uapi2_sysctl_start.

<!-- Source EN PDF p.30; unit 170 -->

Si vous devez appeler cette fonction après la rk_aiq_uapi2_sysctl_start, appelez d'abord la fonction rk_aiq_uapi2_sysctl_stop et ensuite appelez rk_aiq_uapi2_sysctl_prepare pour reformuler l'environnement en cours d'exécution.

<!-- Source EN PDF p.30; unit 171 -->

#### 3.2.7  rk_aiq_uapi2_sysctl_start {#327--rk_aiq_uapi2_sysctl_start}

<!-- Source EN PDF p.30; unit 172 -->

-Description - Démarrer le système de contrôle AIQ. Après le démarrage de l'AIQ, il obtiendra en continu des statistiques 3A du pilote ISP, exécutera l'algorithme 3A et appliquera les nouveaux paramètres calculés.

<!-- Source EN PDF p.30; unit 173 -->

-Grammar

<!-- Source EN PDF p.30; unit 174 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_start(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.30; unit 175 -->

-Paramètres

<!-- Source EN PDF p.30; unit 176 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.30; unit 177 -->

Valeur de retour

<!-- Source EN PDF p.31; unit 178 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.31; unit 179 -->

[Exigences]

<!-- Source EN PDF p.31; unit 180 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.31; unit 181 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.31; unit 182 -->

Remarque

<!-- Source EN PDF p.31; unit 183 -->

Doit être appelé après la fonction rk_aiq_uapi2_sysctl_prepare.

<!-- Source EN PDF p.31; unit 184 -->

#### 3.2.8  rk_aiq_uapi2_sysctl_stop {#328--rk_aiq_uapi2_sysctl_stop}

<!-- Source EN PDF p.31; unit 185 -->

-Description -Arrête le système de contrôle AIQ.

<!-- Source EN PDF p.31; unit 186 -->

-Grammar

<!-- Source EN PDF p.31; unit 187 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_stop(const rk_aiq_sys_ctx_t* ctx, bool keep_ext_hw_st);
```

<!-- Source EN PDF p.31; unit 188 -->

-Paramètres

<!-- Source EN PDF p.31; unit 189 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| keep_ext_hw_st | Après arrêt, si l'état du dispositif externe tel que (ircut/cpsl) reste inchangé | Entrée |

<!-- Source EN PDF p.31; unit 190 -->

Valeur de retour

<!-- Source EN PDF p.31; unit 191 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.31; unit 192 -->

[Exigences]

<!-- Source EN PDF p.31; unit 193 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.31; unit 194 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.32; unit 195 -->

#### 3.2.9  rk_aiq_uapi2_sysctl_getStaticMetas {#329--rk_aiq_uapi2_sysctl_getstaticmetas}

<!-- Source EN PDF p.32; unit 196 -->

Description du capteur de requête correspond à des informations statiques telles que la résolution, le format des données, etc.

<!-- Source EN PDF p.32; unit 197 -->

-Grammar

<!-- Source EN PDF p.32; unit 198 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_getStaticMetas(const char* sns_ent_name,
 rk_aiq_static_info_t* static_info);
```

<!-- Source EN PDF p.32; unit 199 -->

-Paramètres

<!-- Source EN PDF p.32; unit 200 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sns_ent_name | nom de l'entité du capteur | Entrée |
| static_info | Informations statiques pointeur de structure | Sortie |

<!-- Source EN PDF p.32; unit 201 -->

Valeur de retour

<!-- Source EN PDF p.32; unit 202 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.32; unit 203 -->

[Exigences]

<!-- Source EN PDF p.32; unit 204 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.32; unit 205 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.32; unit 206 -->

#### 3.2.10  rk_aiq_uapi2_sysctl_enumStaticMetas {#3210--rk_aiq_uapi2_sysctl_enumstaticmetas}

<!-- Source EN PDF p.32; unit 207 -->

Description Énumère les informations statiques obtenues par le QAI.

<!-- Source EN PDF p.32; unit 208 -->

-Grammar

<!-- Source EN PDF p.32; unit 209 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_enumStaticMetas(int index, rk_aiq_static_info_t*
 static_info);
```

<!-- Source EN PDF p.32; unit 210 -->

-Paramètres

<!-- Source EN PDF p.32; unit 211 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| indice | Numéro d'index, à partir de 0 | Entrée |
| static_info | Informations statiques pointeur de structure | Sortie |

<!-- Source EN PDF p.32; unit 212 -->

Valeur de retour

<!-- Source EN PDF p.33; unit 213 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.33; unit 214 -->

[Exigences]

<!-- Source EN PDF p.33; unit 215 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.33; unit 216 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.33; unit 217 -->

#### 3.2.11  rk_aiq_uapi2_sysctl_enableAxlib {#3211--rk_aiq_uapi2_sysctl_enableaxlib}

<!-- Source EN PDF p.33; unit 218 -->

- Description -Déterminez l'état d'exécution de la bibliothèque d'algorithmes personnalisée.

<!-- Source EN PDF p.33; unit 219 -->

-Grammar

<!-- Source EN PDF p.33; unit 220 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_enableAxlib(const rk_aiq_sys_ctx_t* ctx,
                                const int algo_type,
                                const int lib_id,
                                bool enable);
```

<!-- Source EN PDF p.33; unit 221 -->

-Paramètres

<!-- Source EN PDF p.33; unit 222 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| algo_type | Le type de module d'algorithme à utiliser | Entrée |
| lib_id | Identification de la bibliothèque Algorithme | Entrée |
| activer | Paramètres d' état | Entrée |

<!-- Source EN PDF p.33; unit 223 -->

Valeur de retour

<!-- Source EN PDF p.33; unit 224 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.33; unit 225 -->

[Exigences]

<!-- Source EN PDF p.33; unit 226 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.33; unit 227 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.33; unit 228 -->

Remarque

<!-- Source EN PDF p.33; unit 229 -->

Si la lib_id est équivalente à la bibliothèque d'algorithmes en cours d'exécution, cette fonction peut être appelée dans n'importe quel état sauf non initialisée.

<!-- Source EN PDF p.34; unit 230 -->

Dans d'autres cas, elle est appelée uniquement dans l'état préparé, et la bibliothèque d'algorithmes identifiée par le algo_type sera remplacée par la nouvelle bibliothèque d'algorithmes identifiée par lib_id.

<!-- Source EN PDF p.34; unit 231 -->

#### 3.2.12  rk_aiq_uapi2_sysctl_getAxlibStatus {#3212--rk_aiq_uapi2_sysctl_getaxlibstatus}

<!-- Source EN PDF p.34; unit 232 -->

Description Obtenir l'état de la bibliothèque d'algorithmes.

<!-- Source EN PDF p.34; unit 233 -->

-Grammar

<!-- Source EN PDF p.34; unit 234 -->

```text
 bool
 rk_aiq_uapi2_sysctl_getAxlibStatus(const rk_aiq_sys_ctx_t* ctx,
                                   const int algo_type,
                                   const int lib_id);
```

<!-- Source EN PDF p.34; unit 235 -->

-Paramètres

<!-- Source EN PDF p.34; unit 236 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| algo_type | Le type de module d'algorithme à utiliser | Entrée |
| lib_id | Identification de la bibliothèque Algorithme | Entrée |

<!-- Source EN PDF p.34; unit 237 -->

Valeur de retour

<!-- Source EN PDF p.34; unit 238 -->

| Valeur de retour | Descriptif |
|---|---|
| faux | État d'arrêt |
| vrai | Activer l'état |

<!-- Source EN PDF p.34; unit 239 -->

[Exigences]

<!-- Source EN PDF p.34; unit 240 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.34; unit 241 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.34; unit 242 -->

#### 3.2.13  rk_aiq_uapi2_sysctl_getEnabledAxlibCtx {#3213--rk_aiq_uapi2_sysctl_getenabledaxlibctx}

<!-- Source EN PDF p.34; unit 243 -->

-Description Obtenir la structure contextuelle de la bibliothèque d'algorithmes activables.

<!-- Source EN PDF p.34; unit 244 -->

-Grammar

<!-- Source EN PDF p.34; unit 245 -->

```text
 const RkAiqAlgoContext*
 rk_aiq_uapi2_sysctl_getEnabledAxlibCtx(const rk_aiq_sys_ctx_t* ctx, const int
 algo_type);
```

<!-- Source EN PDF p.34; unit 246 -->

-Paramètres

<!-- Source EN PDF p.35; unit 247 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| algo_type | Le type de module d'algorithme à utiliser | Entrée |

<!-- Source EN PDF p.35; unit 248 -->

Valeur de retour

<!-- Source EN PDF p.35; unit 249 -->

| Valeur de retour | Descriptif |
|---|---|
| NULL | Échec |
| Non-NUL | Réussir |

<!-- Source EN PDF p.35; unit 250 -->

[Exigences]

<!-- Source EN PDF p.35; unit 251 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.35; unit 252 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.35; unit 253 -->

Remarque

<!-- Source EN PDF p.35; unit 254 -->

La structure de contexte de l'algorithme retourné sera utilisée par la fonction privée interne. Pour les bibliothèques d'algorithmes définies par l'utilisateur, la fonction doit être appelée après le rk_aiq_uapi2_sysctl_enableAxlib, sinon NULL sera renvoyée.

<!-- Source EN PDF p.35; unit 255 -->

#### 3.2.14  rk_aiq_uapi2_sysctl_setCpsLtCfg {#3214--rk_aiq_uapi2_sysctl_setcpsltcfg}

<!-- Source EN PDF p.35; unit 256 -->

- Description -Déterminez les informations de contrôle de la lumière de remplissage.

<!-- Source EN PDF p.35; unit 257 -->

-Grammar

<!-- Source EN PDF p.35; unit 258 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_setCpsLtCfg(const rk_aiq_sys_ctx_t* ctx,
                        rk_aiq_cpsl_cfg_t* cfg);
```

<!-- Source EN PDF p.35; unit 259 -->

-Paramètres

<!-- Source EN PDF p.35; unit 260 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| cfg | Pointeur de structure de la configuration de la lumière de remplissage | Entrée |

<!-- Source EN PDF p.35; unit 261 -->

Valeur de retour

<!-- Source EN PDF p.35; unit 262 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.35; unit 263 -->

[Exigences]

<!-- Source EN PDF p.36; unit 264 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.36; unit 265 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.36; unit 266 -->

#### 3.2.15  rk_aiq_uapi2_sysctl_getCpsLtInfo {#3215--rk_aiq_uapi2_sysctl_getcpsltinfo}

<!-- Source EN PDF p.36; unit 267 -->

Description Obtenir des informations de contrôle de la lumière de remplissage.

<!-- Source EN PDF p.36; unit 268 -->

-Grammar

<!-- Source EN PDF p.36; unit 269 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_getCpsLtInfo(const rk_aiq_sys_ctx_t* ctx,
                        rk_aiq_cpsl_info_t* info);
```

<!-- Source EN PDF p.36; unit 270 -->

-Paramètres

<!-- Source EN PDF p.36; unit 271 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Informations | Pointeur de structure de la configuration de la lumière de remplissage | Sortie |

<!-- Source EN PDF p.36; unit 272 -->

Valeur de retour

<!-- Source EN PDF p.36; unit 273 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.36; unit 274 -->

[Exigences]

<!-- Source EN PDF p.36; unit 275 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.36; unit 276 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.36; unit 277 -->

#### 3.2.16  rk_aiq_uapi2_sysctl_queryCpsLtCap {#3216--rk_aiq_uapi2_sysctl_querycpsltcap}

<!-- Source EN PDF p.36; unit 278 -->

-Description -Vérifie les capacités de support des feux de remplissage.

<!-- Source EN PDF p.36; unit 279 -->

-Grammar

<!-- Source EN PDF p.36; unit 280 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_queryCpsLtCap(const rk_aiq_sys_ctx_t* ctx,
                        rk_aiq_cpsl_cap_t* cap);
```

<!-- Source EN PDF p.36; unit 281 -->

-Paramètres

<!-- Source EN PDF p.37; unit 282 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Casquette | La lumière de remplissage supporte la possibilité de demander le pointeur de structure | Sortie |

<!-- Source EN PDF p.37; unit 283 -->

Valeur de retour

<!-- Source EN PDF p.37; unit 284 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.37; unit 285 -->

[Exigences]

<!-- Source EN PDF p.37; unit 286 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.37; unit 287 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.37; unit 288 -->

#### 3.2.17  rk_aiq_uapi2_sysctl_getBindedSnsEntNmByVd {#3217--rk_aiq_uapi2_sysctl_getbindedsnsentnmbyvd}

<!-- Source EN PDF p.37; unit 289 -->

-Description - Interroger le nom de l'entité du capteur correspondant au nœud vidéo.

<!-- Source EN PDF p.37; unit 290 -->

-Grammar

<!-- Source EN PDF p.37; unit 291 -->

```text
 const char* rk_aiq_uapi2_sysctl_getBindedSnsEntNmByVd(const char* vd);
```

<!-- Source EN PDF p.37; unit 292 -->

-Paramètres

<!-- Source EN PDF p.37; unit 293 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Vd | Chemin vidéo, tel que /dev/video20 | Entrée |

<!-- Source EN PDF p.37; unit 294 -->

Valeur de retour

<!-- Source EN PDF p.37; unit 295 -->

| Valeur de retour | Descriptif |
|---|---|
| nom de l'entité du capteur | Pointeur de cordes |

<!-- Source EN PDF p.37; unit 296 -->

Remarque

<!-- Source EN PDF p.37; unit 297 -->

Le paramètre doit être le chemin de nœud à l'échelle ISPP.

<!-- Source EN PDF p.37; unit 298 -->

[Exigences]

<!-- Source EN PDF p.37; unit 299 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.37; unit 300 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.38; unit 301 -->

#### 3.2.18  rk_aiq_uapi2_sysctl_updateIq {#3218--rk_aiq_uapi2_sysctl_updateiq}

<!-- Source EN PDF p.38; unit 302 -->

-Description - Mise à jour dynamique du fichier de paramètres IQ actuellement utilisé sans arrêter le flux de données.

<!-- Source EN PDF p.38; unit 303 -->

-Grammar

<!-- Source EN PDF p.38; unit 304 -->

```text
 XCamReturn rk_aiq_uapi2_sysctl_updateIq(const rk_aiq_sys_ctx_t* sys_ctx, char*
 iqfile);
```

<!-- Source EN PDF p.38; unit 305 -->

-Paramètres

<!-- Source EN PDF p.38; unit 306 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| iqfile | Nouveau fichier IQ | Entrée |

<!-- Source EN PDF p.38; unit 307 -->

Valeur de retour

<!-- Source EN PDF p.38; unit 308 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.38; unit 309 -->

Remarque

<!-- Source EN PDF p.38; unit 310 -->

iqfile doit être un chemin complet.

<!-- Source EN PDF p.38; unit 311 -->

La mise à jour des paramètres IQ ne signifie pas que le mode d'exploitation peut être commuté, comme la commutation HDR et normale, ne peut pas être mise à jour l'implémentation de fichiers IQ; Cependant, la commutation de certaines fonctions peut être réalisée par différentes configurations de paramètres IQ, comme la commutation de jour et de nuit Le changement est réalisé entièrement par la configuration IQ.

<!-- Source EN PDF p.38; unit 312 -->

Lors du changement de QI, les paramètres de configuration en QI vont surcharger les paramètres de l'API utilisateur. Par exemple, le module AWB peut être configuré manuellement et automatiquement en mode QI, puis après avoir exécuté cette fonction, quel que soit le mode dans lequel se trouve le BAI actuel, il sera éventuellement écrasé par la configuration par défaut dans le nouveau QI.

<!-- Source EN PDF p.38; unit 313 -->

[Exigences]

<!-- Source EN PDF p.38; unit 314 -->

En-tête : rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.38; unit 315 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.38; unit 316 -->

#### 3.2.19  rk_aiq_uapi2_sysctl_getCrop {#3219--rk_aiq_uapi2_sysctl_getcrop}

<!-- Source EN PDF p.38; unit 317 -->

-Description Obtenir le paramètre de culture.

<!-- Source EN PDF p.38; unit 318 -->

-Grammar

<!-- Source EN PDF p.39; unit 319 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_getCrop(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_rect_t
 *rect);
```

<!-- Source EN PDF p.39; unit 320 -->

-Paramètres

<!-- Source EN PDF p.39; unit 321 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| rect | pointeur de structure des paramètres de culture | Sortie |

<!-- Source EN PDF p.39; unit 322 -->

Valeur de retour

<!-- Source EN PDF p.39; unit 323 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.39; unit 324 -->

### 3.3 Type de données {#33---data-type}

<!-- Source EN PDF p.39; unit 325 -->

#### 3.3.1  rk_aiq_working_mode_t {#331--rk_aiq_working_mode_t}

<!-- Source EN PDF p.39; unit 326 -->

-Description du mode de fonctionnement du pipeline AIQ

<!-- Source EN PDF p.39; unit 327 -->

Définition

<!-- Source EN PDF p.39; unit 328 -->

```text
 typedef enum {
     RK_AIQ_WORKING_MODE_NORMAL,
     RK_AIQ_WORKING_MODE_ISP_HDR2    = 0x10,
     RK_AIQ_WORKING_MODE_ISP_HDR3    = 0x20,
 } rk_aiq_working_mode_t;
```

<!-- Source EN PDF p.39; unit 329 -->

Membre

<!-- Source EN PDF p.39; unit 330 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_WORKING_MODE_NORMAL | Mode normal |
| RK_AIQ_WORKING_MODE_ISP_HDR2 | Mode HDR à deux images |
| RK_AIQ_WORKING_MODE_ISP_HDR3 | Mode HDR à trois images |

<!-- Source EN PDF p.39; unit 331 -->

Précautions

<!-- Source EN PDF p.39; unit 332 -->

Vous devez d'abord interroger le mode pris en charge par le capteur et l'AIQ, si le mode défini n'est pas pris en charge, le réglage est invalide.

<!-- Source EN PDF p.40; unit 333 -->

#### 3.3.2  rk_aiq_static_info_t {#332--rk_aiq_static_info_t}

<!-- Source EN PDF p.40; unit 334 -->

-Description - Information statique AIQ

<!-- Source EN PDF p.40; unit 335 -->

Définition

<!-- Source EN PDF p.40; unit 336 -->

```text
 typedef struct {
     rk_aiq_sensor_info_t    sensor_info;
     rk_aiq_lens_info_t      lens_info;
     bool has_lens_vcm;
     bool has_fl;
     bool fl_strth_adj_sup;
     bool has_irc;
     bool fl_ir_strth_adj_sup;
 } rk_aiq_static_info_t;
```

<!-- Source EN PDF p.40; unit 337 -->

Membre

<!-- Source EN PDF p.40; unit 338 -->

| Nom du membre | Descriptif |
|---|---|
| sensor_info | Description du nom du capteur, résolutions prises en charge, etc. |
| lens_info | Informations sur les lentilles |
| has_lens_vcm | Avec ou sans VCM |
| has_fl | Avec flash |
| fl_strth_adj_sup | Avec flash réglable |
| Bool has_irc | Avec IR-CUT |
| Bool fl_ir_strth_adj_sup |  |

<!-- Source EN PDF p.40; unit 339 -->

#### 3.3.3  rk_aiq_sensor_info_t {#333--rk_aiq_sensor_info_t}

<!-- Source EN PDF p.40; unit 340 -->

-Description - Information du capteur

<!-- Source EN PDF p.40; unit 341 -->

Définition

<!-- Source EN PDF p.40; unit 342 -->

```text
 typedef struct {
     char sensor_name[32];
     rk_frame_fmt_t  support_fmt[SUPPORT_FMT_MAX];
     int32_t num;
     /* binded pp stream media index */
     int8_t binded_strm_media_idx;
 } rk_aiq_sensor_info_t;
```

<!-- Source EN PDF p.40; unit 343 -->

Membre

<!-- Source EN PDF p.41; unit 344 -->

| Nom du membre | Descriptif |
|---|---|
| sensor_name | Nom du capteur |
| support_fmt | Formats pris en charge |
| NUM | Nombre de formats supportés |
| has_fl | Avec flash |
| binded_strm_media_idx | Le numéro de noeud du support sur lequel le capteur est monté |

<!-- Source EN PDF p.41; unit 345 -->

#### 3.3.4  rk_aiq_module_id_t {#334--rk_aiq_module_id_t}

<!-- Source EN PDF p.41; unit 346 -->

-Description du module ID de QAI

<!-- Source EN PDF p.41; unit 347 -->

Définition

<!-- Source EN PDF p.41; unit 348 -->

```text
 typedef enum {
     RK_MODULE_INVAL = 0,
     RK_MODULE_DPCC,
     RK_MODULE_BLS,
     RK_MODULE_LSC,
     RK_MODULE_AWB_GAIN,
     RK_MODULE_CTK,
     RK_MODULE_GOC,
     RK_MODULE_SHARP,
     RK_MODULE_AE,
     RK_MODULE_AWB,
     RK_MODULE_NR,
     RK_MODULE_GIC,
     RK_MODULE_3DLUT,
     RK_MODULE_LDCH,
     RK_MODULE_TNR,
     RK_MODULE_FEC,
     RK_MODULE_MAX
 }rk_aiq_module_id_t;
```

<!-- Source EN PDF p.41; unit 349 -->

Membre

<!-- Source EN PDF p.42; unit 350 -->

| Nom du membre | Descriptif |
|---|---|
| RK_MODULE_DPCC | Détection et correction des pixels morts |
| RK_MODULE_BLS | Niveau noir |
| RK_MODULE_LSC | Correction de l'ombre de lentille |
| RK_MODULE_AWB_GAIN | Gains d'équilibre blanc |
| RK_MODULE_CTK | Correction de couleur |
| RK_MODULE_GOC | Gamma |
| RK_MODULE_SHARP | Épurer |
| RK_MODULE_AE | Exposition |
| RK_MODULE_AWB | Solde blanc |
| RK_MODULE_NR | Déçois |
| RK_MODULE_GIC | Équilibre vert |
| RK_MODULE_3DLUT | 3DLUT |
| RK_MODULE_LDCH | LDCH |
| RK_MODULE_TNR | Dénuement 3D |
| RK_MODULE_FEC | Correction des yeux de poisson |

<!-- Source EN PDF p.42; unit 351 -->

#### 3.3.5  rk_aiq_cpsl_cfg_t {#335--rk_aiq_cpsl_cfg_t}

<!-- Source EN PDF p.42; unit 352 -->

Description Description Description Le voyant de remplissage définit la structure d'information

<!-- Source EN PDF p.42; unit 353 -->

Définition

<!-- Source EN PDF p.42; unit 354 -->

```text
 typedef struct rk_aiq_cpsl_cfg_s {
     RKAiqOPMode_t mode;
     rk_aiq_cpsls_t lght_src;
     bool gray_on; /*!< force to gray if light on */
     union {
         struct {
             float sensitivity; /*!< Range [0-100] */
             uint32_t sw_interval; /*!< switch interval time, unit  seconds */
         } a; /*< auto mode */
         struct {
             uint8_t on; /*!< disable 0, enable 1 */
             float strength_led; /*!< Range [0-100] */
             float strength_ir; /*!< Range [0-100] */
         } m; /*!< manual mode */
     } u;
 } rk_aiq_cpsl_cfg_t;
```

<!-- Source EN PDF p.43; unit 355 -->

Membre

<!-- Source EN PDF p.43; unit 356 -->

| Nom du membre | Descriptif |
|---|---|
| mode | Mode de travail |
| lght_src | Type de source lumineuse |
| gray_on | Indique s'il faut couper l'image en noir et blanc après avoir changé en mode nuit |
| sensibilité | Sensibilité de commutation en mode automatique, plage [0,100] |
| sw_interval | Intervalle de commutation en mode automatique, en secondes |
| sur | Indique s'il faut passer en mode nuit en mode manuel |
| strength_led | Intensité de la lumière à DEL en mode manuel, portée [0,100] |
| strength_ir | Intensité de la lampe infrarouge en mode manuel, portée [0,100] |

<!-- Source EN PDF p.43; unit 357 -->

#### 3.3.6  rk_aiq_cpsl_info_t {#336--rk_aiq_cpsl_info_t}

<!-- Source EN PDF p.43; unit 358 -->

-Description - La lumière de remplissage interroge la structure d'information

<!-- Source EN PDF p.43; unit 359 -->

Définition

<!-- Source EN PDF p.43; unit 360 -->

```text
 typedef struct rk_aiq_cpsl_info_s {
     int32_t mode;
     uint8_t on;
     bool gray;
     float strength_led;
     float strength_ir;
     float sensitivity;
     uint32_t sw_interval;
     int32_t lght_src;
 } rk_aiq_cpsl_info_t;
```

<!-- Source EN PDF p.43; unit 361 -->

Membre

<!-- Source EN PDF p.44; unit 362 -->

| Nom du membre | Descriptif |
|---|---|
| mode | Mode de travail |
| lght_src | Type de source lumineuse |
| gris | Indique s'il faut couper l'image en noir et blanc après avoir changé en mode nuit |
| sensibilité | Sensibilité de commutation en mode automatique, plage [0,100] |
| sw_interval | Intervalle de commutation en mode automatique, en secondes |
| sur | Indique s'il faut passer en mode nuit en mode manuel |
| strength_led | Intensité de la lumière à DEL en mode manuel, portée [0,100] |
| strength_ir | Intensité de la lampe infrarouge en mode manuel, portée [0,100] |

<!-- Source EN PDF p.44; unit 363 -->

#### 3.3.7  rk_aiq_cpsl_cap_t {#337--rk_aiq_cpsl_cap_t}

<!-- Source EN PDF p.44; unit 364 -->

Description Description Description La lumière de remplissage soutient la structure de capacité

<!-- Source EN PDF p.44; unit 365 -->

Définition

<!-- Source EN PDF p.44; unit 366 -->

```text
 typedef struct rk_aiq_cpsl_cap_s {
     int32_t supported_modes[RK_AIQ_OP_MODE_MAX];
     uint8_t modes_num;
     int32_t supported_lght_src[RK_AIQ_CPSLS_MAX];
     uint8_t lght_src_num;
     rk_aiq_range_t strength_led;
     rk_aiq_range_t sensitivity;
     rk_aiq_range_t strength_ir;
 } rk_aiq_cpsl_cap_t;
```

<!-- Source EN PDF p.44; unit 367 -->

Membre

<!-- Source EN PDF p.44; unit 368 -->

| Nom du membre | Descriptif |
|---|---|
| supported_modes | Modes de travail soutenus |
| modes_num | Nombre de modes pris en charge |
| gris | Indique s'il faut couper l'image en noir et blanc après avoir changé en mode nuit |
| supported_lght_src | Sources lumineuses prises en charge |
| lght_src_num | Nombre de sources lumineuses prises en charge |
| strength_led | Plage d ' intensité des DEL |
| sensibilité | Plage de sensibilité |
| strength_ir | Plage d'intensité des lampes infrarouges |

<!-- Source EN PDF p.45; unit 369 -->

#### 3.3.8  rk_aiq_rect_t {#338--rk_aiq_rect_t}

<!-- Source EN PDF p.45; unit 370 -->

-Description -Définition de la structure des paramètres de culture

<!-- Source EN PDF p.45; unit 371 -->

Définition

<!-- Source EN PDF p.45; unit 372 -->

```text
 typedef struct rk_aiq_rect_s {
     int left;
     int top;
     int width;
     int height;
 } rk_aiq_rect_t;
```

<!-- Source EN PDF p.45; unit 373 -->

Membre

<!-- Source EN PDF p.45; unit 374 -->

| Nom du membre | Descriptif |
|---|---|
| à gauche | décalage horizontal de la production |
| haut | décalage vertical de sortie |
| largeur | taille de sortie horizontale |
| hauteur | taille de sortie verticale |

<!-- Source EN PDF p.46; unit 375 -->

## 4. Traitement des cadres hors ligne {#4---offline-frame-processing}

<!-- Source EN PDF p.46; unit 376 -->

### 4.1 Aperçu général {#41---overview}

<!-- Source EN PDF p.46; unit 377 -->

RKAIQ fournit la fonction de traitement de cadre RAW hors ligne, c'est-à-dire que les fichiers RAW personnalisés RK sont analysés par RKAIQ et envoyés à ISP pour traitement, et la sortie comme des images qui peuvent afficher des effets normaux.

<!-- Source EN PDF p.46; unit 378 -->

Remarque : La fonction de traitement hors ligne n'a pas été testée.

<!-- Source EN PDF p.46; unit 379 -->

### 4.2 Diagramme de bloc fonctionnel {#42---functional-block-diagram}

<!-- Source EN PDF p.46; unit 380 -->

![Figure technique originale — PDF p.46](/docs/rockchip-isp30-development/assets/en-p046-X802.webp)

<!-- Source EN PDF p.46; unit 381 -->

Schéma de bloc du traitement hors ligne des images

<!-- Source EN PDF p.46; unit 382 -->

### 4.3 Description de la caractéristique {#43---description-of-the-feature}

<!-- Source EN PDF p.46; unit 383 -->

Prise en charge de l'entrée de fichier RK-RAW. Avec l'interface d'entrée de fichier, le processus d'appel est bloqué jusqu'à ce que le traitement de fichier soit terminé et que la sortie soit réussie.

<!-- Source EN PDF p.46; unit 384 -->

Prise en charge de l'entrée tampon RK-RAW, mode de traitement asynchrone. En utilisant l'interface d'entrée tampon, le processus d'appel ne bloquera pas, et la fonction callback (s'il y a une fonction callback enregistrée) sera appelée après le traitement du tampon.

<!-- Source EN PDF p.47; unit 385 -->

Prise en charge de l'entrée tampon RK-RAW, mode de traitement synchrone. Avec l'interface d'entrée tampon, le processus d'appel sera bloqué jusqu'à ce que le traitement tampon soit terminé et que la sortie soit réussie.

<!-- Source EN PDF p.47; unit 386 -->

### 4.4 Description du format RK-RAW {#44---rk-raw-format-description}

<!-- Source EN PDF p.47; unit 387 -->

Voir la documentation du format de fichier RK RAW

<!-- Source EN PDF p.47; unit 388 -->

### 4.5 Formats RAW pris en charge {#45---supported-raw-formats}

<!-- Source EN PDF p.47; unit 389 -->

Supporter brut8/raw10/raw12, support BGGR/GBRG/GRBG/RGGB quatre formats de baier.

<!-- Source EN PDF p.47; unit 390 -->

### 4.6 Référence de l'API {#46---api-reference}

<!-- Source EN PDF p.47; unit 391 -->

### 4.7 Structures des données {#47---data-structures}

<!-- Source EN PDF p.47; unit 392 -->

### 4.8 Considérations {#48---considerations}

<!-- Source EN PDF p.47; unit 393 -->

En utilisant la fonction RK Raw de traitement des données, lors de la création d'un contexte AIQ, le paramètre sns_ent_name de l'interface rk_aiq_uapi2_sysctl_init doit être "FakeCamera".

<!-- Source EN PDF p.47; unit 394 -->

Le traitement des données brutes repose sur les fichiers d'effet XML IQ, et la résolution du fichier XML doit être générée à la même résolution que les données RK Raw frame entrantes. Le fichier d'effet doit être nommé FakeCamera.xml et placé dans le chemin de chargement du fichier XML.

<!-- Source EN PDF p.47; unit 395 -->

### 4.9 Exemple de référence {#49---reference-example}

<!-- Source EN PDF p.47; unit 396 -->

Pour plus d'informations sur l'utilisation de l'API de traitement des images hors ligne, voir rkisp_demo, et le chemin est YOUR_SDK_DIR/external/camera_engine_rkaiq/rkisp_demo.

<!-- Source EN PDF p.48; unit 397 -->

## 5. Groupe caméra {#5---camera-group}

<!-- Source EN PDF p.48; unit 398 -->

### 5.1 Aperçu général {#51---overview}

<!-- Source EN PDF p.48; unit 399 -->

Par exemple, dans les scénarios d'application comme la vue surround, plusieurs caméras doivent être regroupées pour une gestion unifiée, et les paramètres tels que l'exposition doivent être définis de manière unifiée. Vous pouvez créer un groupe pour classer plusieurs caméras dans le même groupe. L'API Camera Group est implémentée sur la base de l'API AIQ d'une caméra unique, sauf indication contraire, l'API qui s'applique à un seul AIQ s'applique également à un groupe Camera, et l'implémentation interne de l'AIQ distribuera les demandes à un groupe Camera ou à un seul Caméra selon le type de Contexte passé.

<!-- Source EN PDF p.48; unit 400 -->

#### 5.1.1  rk_aiq_uapi2_camgroup_create {#511--rk_aiq_uapi2_camgroup_create}

<!-- Source EN PDF p.48; unit 401 -->

-Description - Lorsque vous créez un groupe de caméra, vous créerez un ctx AIQ séparé pour chaque caméra, puis le remettre au groupe Ctx pour gérer

<!-- Source EN PDF p.48; unit 402 -->

-Grammar

<!-- Source EN PDF p.48; unit 403 -->

```text
 rk_aiq_camgroup_ctx_t*
 rk_aiq_uapi2_camgroup_create (rk_aiq_camgroup_instance_cfg_t* cfg);
```

<!-- Source EN PDF p.48; unit 404 -->

Paramètre

<!-- Source EN PDF p.48; unit 405 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| cfg | Configurer les paramètres | Entrée |

<!-- Source EN PDF p.48; unit 406 -->

Valeur de retour

<!-- Source EN PDF p.48; unit 407 -->

| Valeur de retour | Descriptif |
|---|---|
| rk_aiq_camgroup_ctx_t* | Durée d'exécution du groupe |
| NULL | échec |

<!-- Source EN PDF p.48; unit 408 -->

-Démandé

<!-- Source EN PDF p.48; unit 409 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h

<!-- Source EN PDF p.48; unit 410 -->

Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.48; unit 411 -->

Remarque

<!-- Source EN PDF p.48; unit 412 -->

Différent de rk_aiq_uapi2_sysctl_init, rk_aiq_uapi2_sysctl_init crée un environnement d'exécution AIQ avec une caméra unique. Utilisez rk_aiq_uapi2_sysctl_init pour créer une entité de capteur qui fonctionne et n'utilise plus rk_aiq_uapi2_camgroup_create pour créer un écoulement de groupe et vice versa.

<!-- Source EN PDF p.49; unit 413 -->

Puisque la scène IQ par défaut est normale, si vous devez utiliser HDR ou d'autres modes, vous devez utiliser rk_aiq_uapi2_sysctl_preInit_scene pour la définir à l'avance.

<!-- Source EN PDF p.49; unit 414 -->

#### 5.1.2  rk_aiq_uapi2_camgroup_prepare {#512--rk_aiq_uapi2_camgroup_prepare}

<!-- Source EN PDF p.49; unit 415 -->

-Description - Selon le mode de pipeline sélectionné, les paramètres d'initialisation sont générés et des pipelines sont créés. Le rk_aiq_uapi2_sysctl_prepare correspondant au ctx AIQ de chaque caméra sera appelé.

<!-- Source EN PDF p.49; unit 416 -->

-Grammar

<!-- Source EN PDF p.49; unit 417 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_prepare (rk_aiq_camgroup_ctx_t* camgroup_ctx,
 rk_aiq_working_mode_t mode);
```

<!-- Source EN PDF p.49; unit 418 -->

Paramètre

<!-- Source EN PDF p.49; unit 419 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| camgroup_ctx | Durée d'exécution du groupe | Entrée |
| mode | Mode de fonctionnement du pipeline | Entrée |

<!-- Source EN PDF p.49; unit 420 -->

Valeur de retour

<!-- Source EN PDF p.49; unit 421 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Voir les codes d'erreur |

<!-- Source EN PDF p.49; unit 422 -->

-Démandé

<!-- Source EN PDF p.49; unit 423 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.49; unit 424 -->

#### 5.1.3  rk_aiq_uapi2_camgroup_start {#513--rk_aiq_uapi2_camgroup_start}

<!-- Source EN PDF p.49; unit 425 -->

-Description - Exécutez le groupe Caméra. Le rk_aiq_uapi2_sysctl_start correspondant au ctx AIQ de chaque Caméra sera appelé.

<!-- Source EN PDF p.49; unit 426 -->

-Grammar

<!-- Source EN PDF p.49; unit 427 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_start (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.49; unit 428 -->

Paramètre

<!-- Source EN PDF p.50; unit 429 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| camgroup_ctx | Durée d'exécution du groupe | entrée |

<!-- Source EN PDF p.50; unit 430 -->

Valeur de retour

<!-- Source EN PDF p.50; unit 431 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le code d'erreur |

<!-- Source EN PDF p.50; unit 432 -->

-Démandé

<!-- Source EN PDF p.50; unit 433 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.50; unit 434 -->

#### 5.1.4  rk_aiq_uapi2_camgroup_stop {#514--rk_aiq_uapi2_camgroup_stop}

<!-- Source EN PDF p.50; unit 435 -->

-Description -Arrête le groupe Caméra. Le rk_aiq_uapi2_sysctl_stop correspondant au ctx AIQ de chaque Caméra sera appelé.

<!-- Source EN PDF p.50; unit 436 -->

-Grammar

<!-- Source EN PDF p.50; unit 437 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_stop (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.50; unit 438 -->

Paramètre

<!-- Source EN PDF p.50; unit 439 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| camgroup_ctx | Durée d'exécution du groupe | entrée |

<!-- Source EN PDF p.50; unit 440 -->

Valeur de retour

<!-- Source EN PDF p.50; unit 441 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le code d'erreur |

<!-- Source EN PDF p.50; unit 442 -->

-Démandé

<!-- Source EN PDF p.50; unit 443 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.51; unit 444 -->

#### 5.1.5  rk_aiq_uapi2_camgroup_destroy {#515--rk_aiq_uapi2_camgroup_destroy}

<!-- Source EN PDF p.51; unit 445 -->

Description Description Détruisez le groupe Caméra. Le rk_aiq_uapi2_sysctl_deinit correspondant au ctx AIQ de chaque Caméra sera appelé.

<!-- Source EN PDF p.51; unit 446 -->

-Grammar

<!-- Source EN PDF p.51; unit 447 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_destroy (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.51; unit 448 -->

Paramètre

<!-- Source EN PDF p.51; unit 449 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| camgroup_ctx | Durée d'exécution du groupe | Entrée |

<!-- Source EN PDF p.51; unit 450 -->

Valeur de retour

<!-- Source EN PDF p.51; unit 451 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le code d'erreur |

<!-- Source EN PDF p.51; unit 452 -->

-Démandé

<!-- Source EN PDF p.51; unit 453 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.51; unit 454 -->

#### 5.1.6  rk_aiq_uapi2_camgroup_getOverlapMap {#516--rk_aiq_uapi2_camgroup_getoverlapmap}

<!-- Source EN PDF p.51; unit 455 -->

Description Description Obtenir les informations sur la zone de chevauchement de chaque caméra dans le contexte CameraGroup.

<!-- Source EN PDF p.51; unit 456 -->

-Grammar

<!-- Source EN PDF p.51; unit 457 -->

```text
 struct RK_PS_SrcOverlapMap*
 rk_aiq_uapi2_camgroup_getOverlapMap (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.51; unit 458 -->

Paramètre

<!-- Source EN PDF p.51; unit 459 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| camgroup_ctx | Durée d'exécution du groupe | Entrée |

<!-- Source EN PDF p.51; unit 460 -->

Valeur de retour

<!-- Source EN PDF p.52; unit 461 -->

| Valeur de retour | Descriptif |
|---|---|
| struct RK_PS_SrcOverlapMap* | Pointeurs de structure d'information sur les régions de chevauchement |
| NULL | échec |

<!-- Source EN PDF p.52; unit 462 -->

-Démandé

<!-- Source EN PDF p.52; unit 463 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.52; unit 464 -->

#### 5.1.7  rk_aiq_uapi2_camgroup_getOverlapMap {#517--rk_aiq_uapi2_camgroup_getoverlapmap}

<!-- Source EN PDF p.52; unit 465 -->

Description Description .Dans le scénario de vue surround, vous pouvez obtenir les informations de zone de chevauchement de chaque caméra à partir du fichier.

<!-- Source EN PDF p.52; unit 466 -->

-Grammar

<!-- Source EN PDF p.52; unit 467 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_getOverlapMap_from_file (const char* map_file,
                                                             struct
 RK_PS_SrcOverlapMap** overlapMap);
```

<!-- Source EN PDF p.52; unit 468 -->

Paramètre

<!-- Source EN PDF p.52; unit 469 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| map_file | Un fichier qui stocke des informations qui se chevauchent | Entrée |
| overlapMap | Stocke les informations qui se chevauchent acquises | Entrée, sortie |

<!-- Source EN PDF p.52; unit 470 -->

Valeur de retour

<!-- Source EN PDF p.52; unit 471 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le code d'erreur |

<!-- Source EN PDF p.52; unit 472 -->

-Démandé

<!-- Source EN PDF p.52; unit 473 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.52; unit 474 -->

#### 5.1.8  rk_aiq_uapi2_camgroup_getAiqCtxBySnsNm {#518--rk_aiq_uapi2_camgroup_getaiqctxbysnsnm}

<!-- Source EN PDF p.52; unit 475 -->

Description Obtenir le contexte AIQ d'une seule caméra en utilisant le nom de l'entité Sensor dans le groupe.

<!-- Source EN PDF p.52; unit 476 -->

-Grammar

<!-- Source EN PDF p.53; unit 477 -->

```text
 rk_aiq_sys_ctx_t*
 rk_aiq_uapi2_camgroup_getAiqCtxBySnsNm (rk_aiq_camgroup_ctx_t* camgroup_ctx,
 const char* sns_entity_name);
```

<!-- Source EN PDF p.53; unit 478 -->

Paramètre

<!-- Source EN PDF p.53; unit 479 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| camgroup_ctx | Durée d'exécution du groupe | Entrée |
| sns_entity_name | Le nom de l'entité du capteur dans le groupe | Entrée |

<!-- Source EN PDF p.53; unit 480 -->

Valeur de retour

<!-- Source EN PDF p.53; unit 481 -->

| Valeur de retour | Descriptif |
|---|---|
| rk_aiq_sys_ctx_t* | L'environnement d'exécution AIQ obtenu |
| NULL | échec |

<!-- Source EN PDF p.53; unit 482 -->

-Démandé

<!-- Source EN PDF p.53; unit 483 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.53; unit 484 -->

#### 5.1.9  rk_aiq_uapi2_camgroup_getCamInfos {#519--rk_aiq_uapi2_camgroup_getcaminfos}

<!-- Source EN PDF p.53; unit 485 -->

-Description Obtenir des informations sur les caméras dans le groupe, comme le nom de l'entité du capteur.

<!-- Source EN PDF p.53; unit 486 -->

-Grammar

<!-- Source EN PDF p.53; unit 487 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_getCamInfos (rk_aiq_camgroup_ctx_t* camgroup_ctx,
                    rk_aiq_camgroup_camInfos_t* camInfos);
```

<!-- Source EN PDF p.53; unit 488 -->

Paramètre

<!-- Source EN PDF p.53; unit 489 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| camgroup_ctx | Durée d'exécution du groupe | Entrée |
| camInfos | Obtenir des informations sur les caméras du groupe | Sortie |

<!-- Source EN PDF p.53; unit 490 -->

Valeur de retour

<!-- Source EN PDF p.53; unit 491 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le code d'erreur |

<!-- Source EN PDF p.54; unit 492 -->

-Démandé

<!-- Source EN PDF p.54; unit 493 -->

Fichiers en-tête :rk_aiq_user_api2_camgroup.h Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.54; unit 494 -->

#### 5.1.10  rk_aiq_uapi2_camgroup_bind {#5110--rk_aiq_uapi2_camgroup_bind}

<!-- Source EN PDF p.54; unit 495 -->

-Description - Interface réservée, non implémentée.

<!-- Source EN PDF p.54; unit 496 -->

#### 5.1.11  rk_aiq_uapi2_camgroup_unbind {#5111--rk_aiq_uapi2_camgroup_unbind}

<!-- Source EN PDF p.54; unit 497 -->

-Description - Interface réservée, non implémentée.

<!-- Source EN PDF p.54; unit 498 -->

### 5.2 Structure des données {#52---data-structure}

<!-- Source EN PDF p.54; unit 499 -->

#### 5.2.1  rk_aiq_camgroup_instance_cfg_t {#521--rk_aiq_camgroup_instance_cfg_t}

<!-- Source EN PDF p.54; unit 500 -->

Paramètres de configuration du Carmelaghrup

<!-- Source EN PDF p.54; unit 501 -->

Définition

<!-- Source EN PDF p.54; unit 502 -->

```text
   typedef struct rk_aiq_camgroup_instance_cfg_s {
       const char* sns_ent_nm_array[RK_AIQ_CAM_GROUP_MAX_CAMS];
       int sns_num;
       const char* config_file_dir;
        /* followings are relative path to config_file_dir */
        const char* single_iq_file;
        const char* group_iq_file;
        const char* overlap_map_file;
    } rk_aiq_camgroup_instance_cfg_t;
```

<!-- Source EN PDF p.54; unit 503 -->

Membre

<!-- Source EN PDF p.55; unit 504 -->

| Nom du membre | Descriptif |
|---|---|
| sns_ent_nm_array | Il doit être ajouté au tableau d'entités Sensor géré par le groupe |
| sns_num | Nombre d'entités de capteurs à ajouter au groupe |
| config_file_dir | Spécifiez le chemin de fichier IQ |
| single_iq_file | Spécifiez le nom du fichier IQ, qui peut être NULL, et NULL est automatiquement sélectionné par AIQ |
| group_iq_file | Le fichier de configuration IQ spécifié du groupe Camera n'est pas actuellement utilisé |
| overlap_map_file | Spécifier le fichier d'information du chevauchement de la caméra, qui peut être NULL |

<!-- Source EN PDF p.55; unit 505 -->

#### 5.2.2  rk_aiq_camgroup_camInfos_t {#522--rk_aiq_camgroup_caminfos_t}

<!-- Source EN PDF p.55; unit 506 -->

Informations sur chaque caméra dans le groupe Caméra

<!-- Source EN PDF p.55; unit 507 -->

Définition

<!-- Source EN PDF p.55; unit 508 -->

```text
    typedef struct rk_aiq_camgroup_camInfos_s {
        int valid_sns_num;
        const char* sns_ent_nm[RK_AIQ_CAM_GROUP_MAX_CAMS];
        int sns_camPhyId[RK_AIQ_CAM_GROUP_MAX_CAMS];
   } rk_aiq_camgroup_camInfos_t;
```

<!-- Source EN PDF p.55; unit 509 -->

Membre

<!-- Source EN PDF p.55; unit 510 -->

| Nom du membre | Descriptif |
|---|---|
| valid_sns_num | Nombre d'entités de capteurs contenues dans le groupe |
| sns_ent_nm | Un tableau de noms d'entités Sensor contenus dans le groupe |
| sns_camPhyId | Un tableau d'identifications physiques correspondant aux entités du capteur contenues dans le groupe |

<!-- Source EN PDF p.55; unit 511 -->

#### 5.2.3 Structure RK_PS_SrcOverlapMap {#523--struct-rk_ps_srcoverlapmap}

<!-- Source EN PDF p.55; unit 512 -->

-Illustrate -Définition de la zone de chevauchement de l'appareil photo

<!-- Source EN PDF p.55; unit 513 -->

Définition

<!-- Source EN PDF p.55; unit 514 -->

```text
        struct RK_PS_SrcOverlapMap
      {
            char versionInfo[64];
            RK_PS_SrcOverlapPosition srcOverlapPositon[8];
            unsigned char overlapMap[15 * 15 * 8];
        };
```

<!-- Source EN PDF p.56; unit 515 -->

Membre

<!-- Source EN PDF p.56; unit 516 -->

| Nom du membre | Descriptif |
|---|---|
| versionInfo | Informations sur la version |
| srcOverlapPositon | La direction de rotation de chaque caméra peut être 0, 90, 180 et 270 degrés |
| overlapMap | Les informations se chevauchent pour chaque bloc statistique de 8 caméras : les données statistiques de chaque caméra sont de 15*15 colonnes, un total de 8 caméras (numérotées 0 ~7) et si il y a effectivement moins de 8 caméras, la position correspondante est remplie de 0. Enregistrer par rangée, après avoir enregistré la première rangée des 8 caméras, puis enregistrer la deuxième rangée. Et ainsi de suite. La plage de valeurs est 0~255, la valeur est 0 si elle est complètement non-overlaping, et la valeur est 255 si elle se chevauche complètement, et le chevauchement partiel est interpolé selon la proportion caméra0 rang0; caméra1 rang0; caméra2 rang0; caméra3 rang0; caméra4 rang0; caméra5 rang0; caméra6 rang0; caméra7 rang0; caméra0 rang1; caméra1 rang1; caméra2 rang1; caméra3 rang1; caméra3 rang1; caméra4 rang1; caméra5 rang1; caméra6 rang1; caméra7 rang1; ... caméra0 rang14; caméra1 rang14; caméra2 rang14; caméra3 rang14; caméra4 rang14; caméra5 rang14; caméra6 rang14; caméra7 rang14; caméra6 rang14; caméra7 rang14; |

<!-- Source EN PDF p.57; unit 517 -->

## 6. AE {#6---ae}

<!-- Source EN PDF p.57; unit 518 -->

### 6.1 Aperçu général {#61---overview}

<!-- Source EN PDF p.57; unit 519 -->

Le module AE permet d'obtenir l'exposition de l'image actuelle selon le système de mesure automatique, puis de configurer automatiquement l'ouverture de la lentille, le volet du capteur et de gagner à obtenir la meilleure qualité d'image.

<!-- Source EN PDF p.57; unit 520 -->

### 6.2 Concepts importants {#62---important-concepts}

<!-- Source EN PDF p.57; unit 521 -->

Temps d'exposition: Le temps où le capteur accumule la charge est le temps entre le pixel du capteur exposé et la charge est lu.

<!-- Source EN PDF p.57; unit 522 -->

Gain d'exposition : Le facteur d'amplification total de la charge de sortie du capteur, généralement gain numérique et gain analogique, gain analogique introduit un peu moins de bruit, donc gain analogique est généralement préféré.

<!-- Source EN PDF p.57; unit 523 -->

Ouverture : L'ouverture est un mécanisme dans l'objectif qui peut changer la taille de l'ouverture claire.

<!-- Source EN PDF p.57; unit 524 -->

Anti-flèche : Le film d'image causé par l'inadéquation entre la fréquence de puissance de la lampe et la vitesse de trame du capteur est généralement obtenu en limitant le temps d'exposition et en modifiant la vitesse de trame du capteur.

<!-- Source EN PDF p.57; unit 525 -->

### 6.3 Description de la caractéristique {#63---description-of-the-feature}

<!-- Source EN PDF p.57; unit 526 -->

Le module AE est constitué de statistiques AE et de l'algorithme de la stratégie de contrôle AE.

<!-- Source EN PDF p.57; unit 527 -->

### 6.4 Référence API au niveau des caractéristiques {#64---feature-level-api-reference}

<!-- Source EN PDF p.57; unit 528 -->

#### 6.4.1  rk_aiq_uapi2_setAeLock {#641--rk_aiq_uapi2_setaelock}

<!-- Source EN PDF p.57; unit 529 -->

Description

<!-- Source EN PDF p.57; unit 530 -->

Définir la fonction de verrouillage d'exposition AE.

<!-- Source EN PDF p.57; unit 531 -->

-Grammar

<!-- Source EN PDF p.57; unit 532 -->

```text
 XCamReturn rk_aiq_uapi2_setAeLock（const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.57; unit 533 -->

-Paramètres

<!-- Source EN PDF p.57; unit 534 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| sur | Verrouillage Activer | Entrée |

<!-- Source EN PDF p.58; unit 535 -->

Valeur de retour

<!-- Source EN PDF p.58; unit 536 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 |  |

<!-- Source EN PDF p.58; unit 537 -->

#### 6.4.2  rk_aiq_uapi2_setExpMode {#642--rk_aiq_uapi2_setexpmode}

<!-- Source EN PDF p.58; unit 538 -->

-Description -Déterminez le mode d'exposition, le réglage de la prise en charge de l'exposition automatique et l'exposition manuelle.

<!-- Source EN PDF p.58; unit 539 -->

-Grammar

<!-- Source EN PDF p.58; unit 540 -->

```text
 XCamReturn rk_aiq_uapi2_setExpMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.58; unit 541 -->

-Paramètres

<!-- Source EN PDF p.58; unit 542 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode d'exposition | Entrée |

<!-- Source EN PDF p.58; unit 543 -->

Valeur de retour

<!-- Source EN PDF p.58; unit 544 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.58; unit 545 -->

Remarque

<!-- Source EN PDF p.58; unit 546 -->

Le gain et le temps d'exposition lorsque le mode exposition est coupé en mode manuel utilisent les valeurs initiales définies dans le fichier effet image. Si vous devez définir la valeur d'exposition lors du changement de mode manuel, vous pouvez utiliser l'interface rk_aiq_uapi2_setManualExp.

<!-- Source EN PDF p.58; unit 547 -->

[Exigences]

<!-- Source EN PDF p.58; unit 548 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.58; unit 549 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.58; unit 550 -->

#### 6.4.3  rk_aiq_uapi2_getExpMode {#643--rk_aiq_uapi2_getexpmode}

<!-- Source EN PDF p.58; unit 551 -->

Description Obtenir le mode d'exposition.

<!-- Source EN PDF p.58; unit 552 -->

-Grammar

<!-- Source EN PDF p.59; unit 553 -->

```text
 XCamReturn rk_aiq_uapi2_getExpMode(const rk_aiq_sys_ctx_t* ctx, opMode_t *mode);
```

<!-- Source EN PDF p.59; unit 554 -->

-Paramètres

<!-- Source EN PDF p.59; unit 555 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode d'exposition | Sortie |

<!-- Source EN PDF p.59; unit 556 -->

Valeur de retour

<!-- Source EN PDF p.59; unit 557 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.59; unit 558 -->

[Exigences]

<!-- Source EN PDF p.59; unit 559 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.59; unit 560 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.59; unit 561 -->

#### 6.4.4  rk_aiq_uapi2_setManualExp {#644--rk_aiq_uapi2_setmanualexp}

<!-- Source EN PDF p.59; unit 562 -->

-Description -Utilisez le mode d'exposition manuel et définissez le gain et le temps d'exposition.

<!-- Source EN PDF p.59; unit 563 -->

-Grammar

<!-- Source EN PDF p.59; unit 564 -->

```text
 XCamReturn rk_aiq_uapi2_setManualExp(const rk_aiq_sys_ctx_t* ctx, float gain,
 float time);
```

<!-- Source EN PDF p.59; unit 565 -->

-Paramètres

<!-- Source EN PDF p.59; unit 566 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| gain | Gain d'exposition | Entrée |
| heure | Temps d'exposition | Entrée |

<!-- Source EN PDF p.59; unit 567 -->

Valeur de retour

<!-- Source EN PDF p.59; unit 568 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.59; unit 569 -->

[Exigences]

<!-- Source EN PDF p.60; unit 570 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.60; unit 571 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.60; unit 572 -->

#### 6.4.5  rk_aiq_uapi2_setExpGainRange {#645--rk_aiq_uapi2_setexpgainrange}

<!-- Source EN PDF p.60; unit 573 -->

- Description -*-* Définissez la plage de gains.

<!-- Source EN PDF p.60; unit 574 -->

-Grammar

<!-- Source EN PDF p.60; unit 575 -->

```text
 XCamReturn rk_aiq_uapi2_setExpGainRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *gain);
```

<!-- Source EN PDF p.60; unit 576 -->

-Paramètres

<!-- Source EN PDF p.60; unit 577 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| gain | Plage de gain d'exposition | Entrée |

<!-- Source EN PDF p.60; unit 578 -->

Valeur de retour

<!-- Source EN PDF p.60; unit 579 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.60; unit 580 -->

[Exigences]

<!-- Source EN PDF p.60; unit 581 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.60; unit 582 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.60; unit 583 -->

#### 6.4.6  rk_aiq_uapi2_getExpGainRange {#646--rk_aiq_uapi2_getexpgainrange}

<!-- Source EN PDF p.60; unit 584 -->

-Description Obtenir la plage de gains.

<!-- Source EN PDF p.60; unit 585 -->

-Grammar

<!-- Source EN PDF p.60; unit 586 -->

```text
 XCamReturn rk_aiq_uapi2_getExpGainRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *gain);
```

<!-- Source EN PDF p.60; unit 587 -->

-Paramètres

<!-- Source EN PDF p.61; unit 588 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| gain | Plage de gain d'exposition | Sortie |

<!-- Source EN PDF p.61; unit 589 -->

Valeur de retour

<!-- Source EN PDF p.61; unit 590 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.61; unit 591 -->

[Exigences]

<!-- Source EN PDF p.61; unit 592 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.61; unit 593 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.61; unit 594 -->

#### 6.4.7  rk_aiq_uapi2_setExpTimeRange {#647--rk_aiq_uapi2_setexptimerange}

<!-- Source EN PDF p.61; unit 595 -->

-Désignation -Déterminez la plage de temps d'exposition.

<!-- Source EN PDF p.61; unit 596 -->

-Grammar

<!-- Source EN PDF p.61; unit 597 -->

```text
 XCamReturn rk_aiq_uapi2_setExpTimeRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *time);
```

<!-- Source EN PDF p.61; unit 598 -->

-Paramètres

<!-- Source EN PDF p.61; unit 599 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| heure | Durée d'exposition | Entrée |

<!-- Source EN PDF p.61; unit 600 -->

Valeur de retour

<!-- Source EN PDF p.61; unit 601 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.61; unit 602 -->

[Exigences]

<!-- Source EN PDF p.61; unit 603 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.61; unit 604 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.62; unit 605 -->

#### 6.4.8  rk_aiq_uapi2_getExpTimeRange {#648--rk_aiq_uapi2_getexptimerange}

<!-- Source EN PDF p.62; unit 606 -->

Description Obtenir la plage de temps d'exposition.

<!-- Source EN PDF p.62; unit 607 -->

-Grammar

<!-- Source EN PDF p.62; unit 608 -->

```text
 XCamReturn rk_aiq_uapi2_getExpTimeRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *time);
```

<!-- Source EN PDF p.62; unit 609 -->

-Paramètres

<!-- Source EN PDF p.62; unit 610 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| heure | Durée d'exposition | Sortie |

<!-- Source EN PDF p.62; unit 611 -->

Valeur de retour

<!-- Source EN PDF p.62; unit 612 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.62; unit 613 -->

[Exigences]

<!-- Source EN PDF p.62; unit 614 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.62; unit 615 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.62; unit 616 -->

#### 6.4.9  rk_aiq_uapi2_setBLCMode {#649--rk_aiq_uapi2_setblcmode}

<!-- Source EN PDF p.62; unit 617 -->

Description du produit Interrupteur de compensation du rétroéclairage, local.

<!-- Source EN PDF p.62; unit 618 -->

-Grammar

<!-- Source EN PDF p.62; unit 619 -->

```text
 XCamReturn rk_aiq_uapi2_setBLCMode(const rk_aiq_sys_ctx_t* ctx, bool on,
 aeMeasAreaType_t areaType);
```

<!-- Source EN PDF p.62; unit 620 -->

-Paramètres

<!-- Source EN PDF p.62; unit 621 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Commutateur | Entrée |
| areaType | Sélection de la zone de rémunération | Entrée |

<!-- Source EN PDF p.62; unit 622 -->

Valeur de retour

<!-- Source EN PDF p.63; unit 623 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.63; unit 624 -->

Remarque

<!-- Source EN PDF p.63; unit 625 -->

L'interface n'est disponible qu'en mode linéaire.

<!-- Source EN PDF p.63; unit 626 -->

[Exigences]

<!-- Source EN PDF p.63; unit 627 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.63; unit 628 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.63; unit 629 -->

#### 6.4.10  rk_aiq_uapi2_setBLCStrength {#6410--rk_aiq_uapi2_setblcstrength}

<!-- Source EN PDF p.63; unit 630 -->

- Description -Déterminez les zones sombres pour augmenter l'intensité.

<!-- Source EN PDF p.63; unit 631 -->

-Grammar

<!-- Source EN PDF p.63; unit 632 -->

```text
 XCamReturn rk_aiq_uapi2_setBLCStrength(const rk_aiq_sys_ctx_t* ctx, int
 strength);
```

<!-- Source EN PDF p.63; unit 633 -->

-Paramètres

<!-- Source EN PDF p.63; unit 634 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Résistance | Intensité de la poussée, plage [1100] | Entrée |

<!-- Source EN PDF p.63; unit 635 -->

Valeur de retour

<!-- Source EN PDF p.63; unit 636 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.63; unit 637 -->

Remarque

<!-- Source EN PDF p.63; unit 638 -->

L'interface n'est disponible qu'en mode linéaire.

<!-- Source EN PDF p.63; unit 639 -->

[Exigences]

<!-- Source EN PDF p.63; unit 640 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.63; unit 641 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.64; unit 642 -->

#### 6.4.11  rk_aiq_uapi2_setHLCMode {#6411--rk_aiq_uapi2_sethlcmode}

<!-- Source EN PDF p.64; unit 643 -->

Description Exclusivité lumineuse lumineuse.

<!-- Source EN PDF p.64; unit 644 -->

-Grammar

<!-- Source EN PDF p.64; unit 645 -->

```text
 XCamReturn rk_aiq_uapi2_setHLCMode(const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.64; unit 646 -->

-Paramètres

<!-- Source EN PDF p.64; unit 647 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Commutateur | Entrée |

<!-- Source EN PDF p.64; unit 648 -->

Valeur de retour

<!-- Source EN PDF p.64; unit 649 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.64; unit 650 -->

Remarque

<!-- Source EN PDF p.64; unit 651 -->

L'interface n'est disponible qu'en mode linéaire.

<!-- Source EN PDF p.64; unit 652 -->

[Exigences]

<!-- Source EN PDF p.64; unit 653 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.64; unit 654 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.64; unit 655 -->

#### 6.4.12  rk_aiq_uapi2_setHLCStrength {#6412--rk_aiq_uapi2_sethlcstrength}

<!-- Source EN PDF p.64; unit 656 -->

- Description - Réglez l'intensité de la suppression intense de la lumière.

<!-- Source EN PDF p.64; unit 657 -->

-Grammar

<!-- Source EN PDF p.64; unit 658 -->

```text
 XCamReturn rk_aiq_uapi2_setHLCStrength(const rk_aiq_sys_ctx_t* ctx, int
 strength);
```

<!-- Source EN PDF p.64; unit 659 -->

-Paramètres

<!-- Source EN PDF p.64; unit 660 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Résistance | Intensité d'inhibition, plage [1100] | Entrée |

<!-- Source EN PDF p.65; unit 661 -->

Valeur de retour

<!-- Source EN PDF p.65; unit 662 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.65; unit 663 -->

Remarque

<!-- Source EN PDF p.65; unit 664 -->

L'interface n'est disponible qu'en mode linéaire.

<!-- Source EN PDF p.65; unit 665 -->

[Exigences]

<!-- Source EN PDF p.65; unit 666 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.65; unit 667 -->

Fichier de bibliothèque : librkaiq.sov

<!-- Source EN PDF p.65; unit 668 -->

#### 6.4.13  rk_aiq_uapi2_setAntiFlickerEn {#6413--rk_aiq_uapi2_setantiflickeren}

<!-- Source EN PDF p.65; unit 669 -->

- Description - Réglez le commutateur de fréquence de clignotement anti-puissance.

<!-- Source EN PDF p.65; unit 670 -->

-Grammar

<!-- Source EN PDF p.65; unit 671 -->

```text
 XCamReturn rk_aiq_uapi2_setAntiFlickerEn(const rk_aiq_sys_ctx_t* ctx, bool on)；
```

<!-- Source EN PDF p.65; unit 672 -->

-Paramètres

<!-- Source EN PDF p.65; unit 673 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| sur | Paramètres de l'interrupteur de fonction | Entrée |

<!-- Source EN PDF p.65; unit 674 -->

Valeur de retour

<!-- Source EN PDF p.65; unit 675 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.65; unit 676 -->

[Exigences]

<!-- Source EN PDF p.65; unit 677 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.65; unit 678 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.66; unit 679 -->

#### 6.4.14  rk_aiq_uapi2_getAntiFlickerEn {#6414--rk_aiq_uapi2_getantiflickeren}

<!-- Source EN PDF p.66; unit 680 -->

- Description - Réglez le commutateur de fréquence de clignotement anti-puissance.

<!-- Source EN PDF p.66; unit 681 -->

-Grammar

<!-- Source EN PDF p.66; unit 682 -->

```text
 XCamReturn rk_aiq_uapi2_getAntiFlickerEn(const rk_aiq_sys_ctx_t* ctx, bool* on)；
```

<!-- Source EN PDF p.66; unit 683 -->

-Paramètres

<!-- Source EN PDF p.66; unit 684 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| sur | Paramètres de l'interrupteur de fonction | Entrée |

<!-- Source EN PDF p.66; unit 685 -->

Valeur de retour

<!-- Source EN PDF p.66; unit 686 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.66; unit 687 -->

[Exigences]

<!-- Source EN PDF p.66; unit 688 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.66; unit 689 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.66; unit 690 -->

#### 6.4.15  rk_aiq_uapi2_setAntiFlickerMode {#6415--rk_aiq_uapi2_setantiflickermode}

<!-- Source EN PDF p.66; unit 691 -->

-Description -Définissez le mode anti-flash.

<!-- Source EN PDF p.66; unit 692 -->

-Grammar

<!-- Source EN PDF p.66; unit 693 -->

```text
 XCamReturn rk_aiq_uapi2_setAntiFlickerMode(const rk_aiq_sys_ctx_t* ctx,
 antiFlickerMode_t mode);
```

<!-- Source EN PDF p.66; unit 694 -->

-Paramètres

<!-- Source EN PDF p.66; unit 695 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode anti-flash | Entrée |

<!-- Source EN PDF p.66; unit 696 -->

Valeur de retour

<!-- Source EN PDF p.67; unit 697 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.67; unit 698 -->

[Exigences]

<!-- Source EN PDF p.67; unit 699 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.67; unit 700 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.67; unit 701 -->

#### 6.4.16  rk_aiq_uapi2_getAntiFlickerMode {#6416--rk_aiq_uapi2_getantiflickermode}

<!-- Source EN PDF p.67; unit 702 -->

-Description Obtenir le mode anti-flash.

<!-- Source EN PDF p.67; unit 703 -->

-Grammar

<!-- Source EN PDF p.67; unit 704 -->

```text
 XCamReturn rk_aiq_uapi2_getAntiFlickerMode(const rk_aiq_sys_ctx_t* ctx,
 antiFlickerMode_t *mode);
```

<!-- Source EN PDF p.67; unit 705 -->

-Paramètres

<!-- Source EN PDF p.67; unit 706 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode anti-flash | Sortie |

<!-- Source EN PDF p.67; unit 707 -->

Valeur de retour

<!-- Source EN PDF p.67; unit 708 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.67; unit 709 -->

[Exigences]

<!-- Source EN PDF p.67; unit 710 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.67; unit 711 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.67; unit 712 -->

#### 6.4.17  rk_aiq_uapi2_setExpPwrLineFreqMode {#6417--rk_aiq_uapi2_setexppwrlinefreqmode}

<!-- Source EN PDF p.67; unit 713 -->

- Description - Réglez la fréquence anti-flash.

<!-- Source EN PDF p.67; unit 714 -->

-Grammar

<!-- Source EN PDF p.67; unit 715 -->

```text
 XCamReturn rk_aiq_uapi2_setExpPwrLineFreqMode(const rk_aiq_sys_ctx_t* ctx,
 expPwrLineFreq_t freq);
```

<!-- Source EN PDF p.68; unit 716 -->

-Paramètres

<!-- Source EN PDF p.68; unit 717 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| fréq | Fréquence anti-éclair | Entrée |

<!-- Source EN PDF p.68; unit 718 -->

Valeur de retour

<!-- Source EN PDF p.68; unit 719 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.68; unit 720 -->

[Exigences]

<!-- Source EN PDF p.68; unit 721 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.68; unit 722 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.68; unit 723 -->

#### 6.4.18  rk_aiq_uapi2_getExpPwrLineFreqMode {#6418--rk_aiq_uapi2_getexppwrlinefreqmode}

<!-- Source EN PDF p.68; unit 724 -->

-Description -*\* Obtenez la fréquence anti-éclair.

<!-- Source EN PDF p.68; unit 725 -->

-Grammar

<!-- Source EN PDF p.68; unit 726 -->

```text
 XCamReturn rk_aiq_uapi2_getExpPwrLineFreqMode(const rk_aiq_sys_ctx_t* ctx,
 expPwrLineFreq_t *freq);
```

<!-- Source EN PDF p.68; unit 727 -->

-Paramètres

<!-- Source EN PDF p.68; unit 728 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| fréq | Fréquence anti-éclair | Sortie |

<!-- Source EN PDF p.68; unit 729 -->

Valeur de retour

<!-- Source EN PDF p.68; unit 730 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.68; unit 731 -->

[Exigences]

<!-- Source EN PDF p.68; unit 732 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.68; unit 733 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.69; unit 734 -->

### 6.5 Types de données API au niveau fonctionnel {#65---functional-level-api-data-types}

<!-- Source EN PDF p.69; unit 735 -->

#### 6.5.1  opMode_t {#651--opmode_t}

<!-- Source EN PDF p.69; unit 736 -->

-Description -Définit le mode manuel automatique.

<!-- Source EN PDF p.69; unit 737 -->

Définition

<!-- Source EN PDF p.69; unit 738 -->

```text
 typedef enum opMode_e {
     OP_AUTO = 0,
     OP_MANUALl = 1,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.69; unit 739 -->

Membre

<!-- Source EN PDF p.69; unit 740 -->

| Nom du membre | Descriptif |
|---|---|
| OP_AUTO | Mode automatique |
| OP_MANUALl | Mode manuel |
| OP_INVAL | Valeur non valable |

<!-- Source EN PDF p.69; unit 741 -->

#### 6.5.2  paRange_t {#652--parange_t}

<!-- Source EN PDF p.69; unit 742 -->

-Description -Définit les plages de paramètres.

<!-- Source EN PDF p.69; unit 743 -->

Définition

<!-- Source EN PDF p.69; unit 744 -->

```text
 typedef struct paRange_s {
     float max;
     float min;
 } paRange_t;
```

<!-- Source EN PDF p.69; unit 745 -->

Membre

<!-- Source EN PDF p.69; unit 746 -->

| Nom du membre | Descriptif |
|---|---|
| max | Valeur limite supérieure |
| min | Limite inférieure |

<!-- Source EN PDF p.70; unit 747 -->

#### 6.5.3  aeMeasAreaType_t {#653--aemeasareatype_t}

<!-- Source EN PDF p.70; unit 748 -->

Description Définition du type de zone de mesure AE.

<!-- Source EN PDF p.70; unit 749 -->

Définition

<!-- Source EN PDF p.70; unit 750 -->

```text
 typedef enum aeMeasAreaType_e {
     AE_MEAS_AREA_AUTO = 0,
     AE_MEAS_AREA_UP,
     AE_MEAS_AREA_BOTTOM,
     AE_MEAS_AREA_LEFT,
     AE_MEAS_AREA_RIGHT,
     AE_MEAS_AREA_CENTER,
 } aeMeasAreaType_t;
```

<!-- Source EN PDF p.70; unit 751 -->

Membre

<!-- Source EN PDF p.70; unit 752 -->

| Nom du membre | Descriptif |
|---|---|
| AE_MEAS_AREA_AUTO | Automatique |
| AE_MEAS_AREA_UP | Zone supérieure |
| AE_MEAS_AREA_BOTTOM | Zone inférieure |
| AE_MEAS_AREA_LEFT | Zone gauche |
| AE_MEAS_AREA_RIGHT | Zone droite |
| AE_MEAS_AREA_CENTER | Région centrale |

<!-- Source EN PDF p.70; unit 753 -->

#### 6.5.4  expPwrLineFreq_t {#654--exppwrlinefreq_t}

<!-- Source EN PDF p.70; unit 754 -->

Description Définition de la fréquence anti-éclair.

<!-- Source EN PDF p.70; unit 755 -->

Définition

<!-- Source EN PDF p.70; unit 756 -->

```text
 typedef enum expPwrLineFreq_e {
        EXP_PWR_LINE_FREQ_DIS   = 0,
        EXP_PWR_LINE_FREQ_50HZ  = 1,
        EXP_PWR_LINE_FREQ_60HZ  = 2,
 } expPwrLineFreq_t;
```

<!-- Source EN PDF p.70; unit 757 -->

Membre

<!-- Source EN PDF p.71; unit 758 -->

| Nom du membre | Descriptif |
|---|---|
| EXP_PWR_LINE_FREQ_DIS |  |
| EXP_PWR_LINE_FREQ_50HZ | 50 Hz |
| EXP_PWR_LINE_FREQ_60HZ | 60 Hz |

<!-- Source EN PDF p.71; unit 759 -->

#### 6.5.5  antiFlickerMode_t {#655--antiflickermode_t}

<!-- Source EN PDF p.71; unit 760 -->

Description Définition du mode anti-flash.

<!-- Source EN PDF p.71; unit 761 -->

Définition

<!-- Source EN PDF p.71; unit 762 -->

```text
 typedef enum antiFlickerMode_e {
     ANTIFLICKER_NORMAL_MODE = 0,
     ANTIFLICKER_AUTO_MODE = 1,
 } antiFlickerMode_t;
```

<!-- Source EN PDF p.71; unit 763 -->

Membre

<!-- Source EN PDF p.71; unit 764 -->

| Nom du membre | Descriptif |
|---|---|
| ANTIFLICKER_NORMAL_MODE | Mode normal |
| ANTIFLICKER_AUTO_MODE | Sélection automatique du mode |

<!-- Source EN PDF p.71; unit 765 -->

### 6.6 Référence API au niveau du module {#66---module-level-api-reference}

<!-- Source EN PDF p.71; unit 766 -->

#### 6.6.1  rk_aiq_user_api2_ae_setExpSwAttr {#661--rk_aiq_user_api2_ae_setexpswattr}

<!-- Source EN PDF p.71; unit 767 -->

-Description -Déterminez les propriétés du logiciel d'exposition AE.

<!-- Source EN PDF p.71; unit 768 -->

-Grammar

<!-- Source EN PDF p.71; unit 769 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setExpSwAttr(const rk_aiq_sys_ctx_t* ctx,
                                 const Uapi_ExpSwAttrV2_t expSwAttr);
```

<!-- Source EN PDF p.71; unit 770 -->

-Paramètres

<!-- Source EN PDF p.71; unit 771 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| expSwAttr | AE Paramètre de contrôle de fonction commun Structure | Entrée |

<!-- Source EN PDF p.71; unit 772 -->

Valeur de retour

<!-- Source EN PDF p.72; unit 773 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.72; unit 774 -->

[Exigences]

<!-- Source EN PDF p.72; unit 775 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.72; unit 776 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.72; unit 777 -->

-Exemple

<!-- Source EN PDF p.72; unit 778 -->

Définir les propriétés d'exposition manuelle

<!-- Source EN PDF p.72; unit 779 -->

Les composants d'exposition comprennent le temps d'exposition du capteur, le gain d'exposition du capteur et le gain numérique de l'ISP. Après avoir défini le mode d'exposition manuelle, vous devez aussi définir l'état manuel (ManualGainEn, ManualTimeEn, ManualIspDgainEn) et ses valeurs manuelles correspondantes pour chaque composant d'exposition. En mode d'exposition manuelle, tous les composants d'exposition doivent être manuels, et la valeur de chaque composant d'exposition est limitée par le capteur et l'objectif. Si la valeur de l'élément d'exposition définie dépasse la limite du capteur, l'algorithme le corrigera automatiquement.

<!-- Source EN PDF p.72; unit 780 -->

```text
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_MANUAL;
 //LinearAE
 expSwAttr.stManual.LinearAE.ManualGainEn = true;
 expSwAttr.stManual.LinearAE.ManualTimeEn = true;
 expSwAttr.stManual.LinearAE.GainValue = 1.0f; /*gain = 1x*/
 expSwAttr.stManual.LinearAE.TimeValue = 0.02f; /*time = 1/50s*/
 //HdrAE (should set all frames)
 expSwAttr.stManual.HdrAE.ManualGainEn = true;
 expSwAttr.stManual.HdrAE.ManualTimeEn = true;
 expSwAttr.stManual.HdrAE.GainValue[0] = 1.0f; /*sframe gain = 1x*/
 expSwAttr.stManual.HdrAE.TimeValue[0] = 0.002f; /*sframe time = 1/500s*/
 expSwAttr.stManual.HdrAE.GainValue[1] = 2.0f; /*mframe gain = 2x*/
 expSwAttr.stManual.HdrAE.TimeValue[1] = 0.01f; /*mframe time = 1/100s*/
 expSwAttr.stManual.HdrAE.GainValue[2] = 4.0f; /*lframe gain = 4x*/
 expSwAttr.stManual.HdrAE.TimeValue[2] = 0.02f; /*lframe time = 1/50s*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.72; unit 781 -->

Définir les propriétés d'exposition automatique

<!-- Source EN PDF p.72; unit 782 -->

L'exposition automatique peut définir la plage de la composante d'exposition, et si la plage de la composante d'exposition définie dépasse la limite du capteur, l'algorithme la corrigera automatiquement.

<!-- Source EN PDF p.72; unit 783 -->

Note: La définition des paramètres de la plage des composants d'exposition est différente de celle de l'obtention de la plage des composants d'exposition.

<!-- Source EN PDF p.72; unit 784 -->

```text
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_AUTO;
 //set time range in struct "stAdvanced"
 expSwAttr.stAdvanced.SetAeRangeEn = true;/*must enable*/
 //LinAE
 expSwAttr.stAdvanced.SetLinAeRange.stExpTimeRange.Max = 0.04f; /*time_max =
 0.04*/
 expSwAttr.stAdvanced.SetLinAeRange.stExpTimeRange.Min = 0.001f; /*time_min =
 0.001*/
 //HdrAE
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[0].Max = 0.002f; /*sframe
 time_max = 0.02*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[0].Min = 0.001f; /*sframe
 time_min = 0.01*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[1].Max = 0.003f; /*mframe
 time_max = 0.03*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[1].Min = 0.002f; /*mframe
 time_min = 0.02*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[2].Max = 0.04f; /*lframe
 time_max = 0.03*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[2].Min = 0.03f; /*lframe
 time_min = 0.02*/
 //get time range in struct "stAuto"
 printf("linear time range=[%f,%f]\n",
     expSwAttr.stAuto.LinAeRange.stExpTimeRange.Min,
 expSwAttr.stAuto.LinAeRange.stExpTimeRange.Max);
 printf("hdr stime range=[%f,%f], mtime range=[%f,%f], ltime range=[%f,%f]\n",
     expSwAttr.stAuto.HdrAeRange.stExpTimeRange[0].Min,
 expSwAttr.stAuto.HdrAeRange.stExpTimeRange[0].Max,
     expSwAttr.stAuto.HdrAeRange.stExpTimeRange[1].Min,
 expSwAttr.stAuto.HdrAeRange.stExpTimeRange[1].Max,
     expSwAttr.stAuto.HdrAeRange.stExpTimeRange[2].Min,
 expSwAttr.stAuto.HdrAeRange.stExpTimeRange[2].Max);
 //set gain range in struct "stAdvanced"
 expSwAttr.stAdvanced.SetAeRangeEn = true;/*must enable*/
 //LinAE
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Max = 32.0f; /*gain_max = 32x*/
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Min = 1.0f; /*gain_min = 1x*/
 //HdrAE
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Max = 32.0f; /*sframe gain_max
 = 2x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Min = 1.0f; /*sframe gain_min =
 1x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[1].Max = 64.0f; /*mframe gain_max
 = 64x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[1].Min = 1.0f; /*mframe gian_min =
 1x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[2].Max = 64.0f; /*lframe gain_max
 = 64x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[2].Min = 1.0f; /*lframe gain_min =
 1x*/
 //get gain range in struct "stAuto"
 printf("linear gain range=[%f,%f]\n",
     expSwAttr.stAuto.LinAeRange.stGainRange.Min,
 expSwAttr.stAuto.LinAeRange.stGainRange.Max);
 printf("hdr sgain range=[%f,%f], mgain range=[%f,%f], lgain range=[%f,%f]\n",
     expSwAttr.stAuto.HdrAeRange.stGainRange[0].Min,
 expSwAttr.stAuto.HdrAeRange.stGainRange[0].Max,
     expSwAttr.stAuto.HdrAeRange.stGainRange[1].Min,
 expSwAttr.stAuto.HdrAeRange.stGainRange[1].Max,
     expSwAttr.stAuto.HdrAeRange.stGainRange[2].Min,
 expSwAttr.stAuto.HdrAeRange.stGainRange[2].Max);
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.74; unit 785 -->

Définir les propriétés d'exposition semi-manuelles

<!-- Source EN PDF p.74; unit 786 -->

L'exposition semi-manuelle est qu'au moins un des composants d'exposition (temps d'exposition au capteur, gain d'exposition du capteur, gain numérique du FSI) est manuel et que les autres composants d'exposition sont automatiques, sinon ils sortiront avec une erreur. Par exemple, pour réaliser la fonction d'exposition semi-automatique du gain d'exposition manuel, le temps d'exposition et le gain numérique du FSI automatique, il existe deux façons de le mettre en œuvre : dans le mode d'exposition manuelle, définir l'option manuelle du temps d'exposition et le gain numérique du FSI à faux, définir l'option manuelle du gain d'exposition à vrai, et définir la valeur manuelle correspondante; Méthode 2 : Dans le mode d'exposition automatique, les valeurs maximales et minimales du gain d'exposition sont fixées à la valeur qui doit être fixée.

<!-- Source EN PDF p.74; unit 787 -->

-Note : En mode exposition HDR, le comportement manuel de toutes les images est synchrone (c'est-à-dire que les composants d'exposition correspondants de chaque image sont cohérents manuellement), et en même temps, il faut s'assurer que l'exposition maximale des images longues est supérieure à l'exposition maximale des images courtes, et que l'exposition minimale des images longues est supérieure à l'exposition minimale des images courtes. Méthode 2 : En mode exposition HDR, le comportement manuel de chaque image est autorisé à être incohérent (comme le gain manuel de la image courte, le gain de la trame longue peut être automatique) et en même temps, vous devez vous assurer que l'exposition maximale des images longues est supérieure à l'exposition maximale des images courtes, et que l'exposition minimale des images longues est supérieure à l'exposition minimale des images courtes.

<!-- Source EN PDF p.74; unit 788 -->

```text
 //Method One
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_MANUAL;
 //LinearAE
 expSwAttr.stManual.LinearAE.ManualGainEn = true;
 expSwAttr.stManual.LinearAE.ManualTimeEn = false;
 expSwAttr.stManual.LinearAE.ManualIspDgainEn = false;
 expSwAttr.stManual.LinearAE.GainValue = 2.0f; /*gain = 2x*/
 //HdrAE (need to set all frames)
 expSwAttr.stManual.HdrAE.ManualGainEn = true;
 expSwAttr.stManual.HdrAE.ManualTimeEn = false;
 expSwAttr.stManual.HdrAE.ManualIspDgainEn = false;
 expSwAttr.stManual.HdrAE.GainValue[0] = 1.0f; /*sframe gain = 1x*/
 expSwAttr.stManual.HdrAE.GainValue[1] = 2.0f; /*mframe gain = 2x*/
 expSwAttr.stManual.HdrAE.GainValue[2] = 4.0f; /*lframe gain = 4x*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
 //Method Two
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_AUTO;
 //set gain range
 expSwAttr.stAdvanced.SetAeRangeEn = true;/*Must be enabled*/
 //LinAE
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Max = 2.0f; /*gain_max = 2x*/
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Min = 2.0f;  /*gain_min = 2x*/
 //HdrAE (allow to set only one frame)
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Max = 2.0f; /*sframe gain_max =
 2x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Min = 2.0f;  /*sframe gain_min
 = 2x*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 789 -->

Régler une réduction fixe ou automatique du cadre

<!-- Source EN PDF p.75; unit 790 -->

En mode taux d'image fixe, le taux d'image autorisé ne doit pas dépasser le taux maximum défini par le pilote, s'il dépasse ce taux, il y aura un rappel de log et le réglage du taux d'image sera désactivé.

<!-- Source EN PDF p.75; unit 791 -->

```text
 //set fixed framemode
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.stAuto.stFrmRate.isFpsFix = true;
 expSwAttr.stAuto.stFrmRate.FpsValue = 25; /*fps = 25*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
 //set auto framemode
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.stAuto.stFrmRate.isFpsFix = false;
 /*Generally, the automatic frame reduction mode is configured by tuning personnel
 in advance with the minimum frame rate and the gain value corresponding to the
 switching frame rate*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 792 -->

Régler la vitesse de réglage de l'exposition et le taux de retard

<!-- Source EN PDF p.75; unit 793 -->

```text
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 //set ae speed
 expSwAttr.stAuto.stAeSpeed.DampOver = 0.8f;
 expSwAttr.stAuto.stAeSpeed.DampDark2Bright = 0.8f;
 expSwAttr.stAuto.stAeSpeed.DampUnder = 0.8f;
 expSwAttr.stAuto.stAeSpeed.DampBright2Dark = 0.8f;
 //set ae delay
 expSwAttr.stAuto.BlackDelayFrame = 2;
 expSwAttr.stAuto.WhiteDelayFrame = 4;
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 794 -->

Mettre en place un anti-flash

<!-- Source EN PDF p.75; unit 795 -->

```text
 Uapi_ExpSwAttr_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 //set antifilicker mode
 expSwAttr.stAuto.stAntiFlicker.enable = true;
 expSwAttr.stAuto.stAntiFlicker.Frequency = AECV2_FLICKER_FREQUENCY_50HZ;
 expSwAttr.stAuto.stAntiFlicker.Mode = AECV2_ANTIFLICKER_AUTO_MODE;
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 796 -->

Régler le poids de l'AE

<!-- Source EN PDF p.76; unit 797 -->

Réglez le poids 15X15 et l'algorithme compresse le poids en fonction des spécifications de bloc réelles du matériel. Actuellement, il y a deux façons de régler le poids : la voie 1 : modifier directement le poids en JSON ; la méthode 2 : modifier le poids par étalement, et si vous éliminez l'activation, vous pouvez restaurer le poids en JSON (cette méthode est recommandée).

<!-- Source EN PDF p.76; unit 798 -->

Pour les applications de visage, l'utilisation recommandée de expSwAttr.stAdvanced.enable = true, utiliser le poids dans la structure expSwAttr.stAdvanced lorsque le visage apparaît, et expSwAttr.stAdvanced.enable = faux lorsque le visage disparaît, utiliser le poids original.

<!-- Source EN PDF p.76; unit 799 -->

```text
 Uapi_ExpSwAttr_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 uint8_t GridWeights[225]={
 0,  0, 1,  2,  2,  3,  4,  5,  4, 3,  2,  2,  1,  0,  0,
 0,  1, 2,  3,  3,  4,  5,  6,  5, 4,  3,  3,  2,  1,  0,
 1,  2, 3,  5,  5,  6,  7,  8,  7, 6,  5,  5,  3,  2,  1,
 2,  3, 5,  7,  7,  8,  9, 10,  9, 8,  7,  7,  5,  3,  2,
 2,  3, 5,  7,  8,  9, 10, 11, 10, 9,  8,  7,  5,  3,  2,
 2,  4, 6,  8,  9, 10, 11, 12, 11,10,  9,  8,  6,  4,  2,
 2,  4, 6,  9, 10, 11, 12, 13, 12,11, 10,  9,  6,  4,  2,
 3,  5 ,7, 10, 11, 12, 13, 14, 13,12, 11, 10,  7,  5,  3,
 2,  4, 6,  9, 10, 11, 12, 13, 12,11, 10,  9,  6,  4,  2,
 2,  4, 6,  8,  9, 10, 11, 12, 11,10,  9,  8,  6,  4,  2,
 2,  3, 5,  7,  8,  9, 10, 11, 10, 9,  8,  7,  5,  3,  2,
 2,  3, 5,  7,  7,  8,  9, 10,  9, 8,  7,  7,  5,  3,  2,
 1,  2, 4,  6,  6,  7,  8,  9,  8, 7,  6,  6,  4,  2,  1,
 0,  1, 3,  5,  5,  6,  7,  8,  7, 6,  5,  5,  3,  1,  0,
 0,  1, 3,  5,  5,  6,  7,  8,  7, 6,  5,  5,  3,  1,  0
 };
 //method one：
 memcpy(expSwAttr.GridWeights.uCoeff, GridWeights,
 sizeof(expSwAttr.GridWeights.uCoeff));
 //method two:
 expSwAttr.stAdvanced.enable = true; //important! true means preferring to use these parameters
 memcpy(expSwAttr.stAdvanced.GridWeights, GridWeights,
 sizeof(expSwAttr.stAdvanced.GridWeights));
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.76; unit 800 -->

#### 6.6.2  rk_aiq_user_api2_ae_getExpSwAttr {#662--rk_aiq_user_api2_ae_getexpswattr}

<!-- Source EN PDF p.76; unit 801 -->

Description Obtenir les propriétés du logiciel d'exposition AE.

<!-- Source EN PDF p.76; unit 802 -->

-Grammar

<!-- Source EN PDF p.76; unit 803 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getExpSwAttr(const rk_aiq_sys_ctx_t* ctx,
                         Uapi_ExpSwAttrV2_t* pExpSwAttr);
```

<!-- Source EN PDF p.77; unit 804 -->

-Paramètres

<!-- Source EN PDF p.77; unit 805 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| pExpSwAttr | AE Propriétés du logiciel d'exposition Pointeur de structure | Sortie |

<!-- Source EN PDF p.77; unit 806 -->

Valeur de retour

<!-- Source EN PDF p.77; unit 807 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.77; unit 808 -->

[Exigences]

<!-- Source EN PDF p.77; unit 809 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.77; unit 810 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.77; unit 811 -->

#### 6.6.3  rk_aiq_user_api2_ae_setLinAeRouteAttr {#663--rk_aiq_user_api2_ae_setlinaerouteattr}

<!-- Source EN PDF p.77; unit 812 -->

- Description -Définissez la stratégie d'attribution de l'exposition à la scène pour l'AE en mode linéaire.

<!-- Source EN PDF p.77; unit 813 -->

-Grammar

<!-- Source EN PDF p.77; unit 814 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setLinAeRouteAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_LinAeRouteAttr_t linAeRouteAttr);
```

<!-- Source EN PDF p.77; unit 815 -->

-Paramètres

<!-- Source EN PDF p.77; unit 816 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| linAeRouteAttr | Structure de la stratégie d'attribution de l'exposition aux EA | Entrée |

<!-- Source EN PDF p.77; unit 817 -->

Valeur de retour

<!-- Source EN PDF p.77; unit 818 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.77; unit 819 -->

[Exigences]

<!-- Source EN PDF p.77; unit 820 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.77; unit 821 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.78; unit 822 -->

-Exemple

<!-- Source EN PDF p.78; unit 823 -->

```text
 Uapi_LinAeRouteAttr_t LinAeRouteAttr;
 memset(&LinAeRouteAttr,0x00,sizeof(Uapi_LinAeRouteAttr_t));
 rk_aiq_user_api2_ae_getLinAeRouteAttr(sys_ctx,&LinAeRouteAttr);
 int len = 8;
 float TimeDot[8]={0,0.01,0.01,0.02,0.02,0.03,0.03,0.04};
 float GainDot[8]={1,1,4,4,8,8,16,32};
 float IspGainDot[8]={1,1,1,1,1,1,1,1};
 int PirisDot[8]={512,512,512,512,512,512,512,512};
 LinAeRouteAttr.TimeDot_len = len;
 LinAeRouteAttr.GainDot_len = len;
 LinAeRouteAttr.IspDGainDot_len = len;
 LinAeRouteAttr.PIrisDot_len = len;
 LinAeRouteAttr.GainDot = GainDot;
 LinAeRouteAttr.IspDGainDot = IspGainDot;
 LinAeRouteAttr.TimeDot = TimeDot;
 LinAeRouteAttr.PIrisDot = PirisDot;
 rk_aiq_user_api2_ae_setLinAeRouteAttr(sys_ctx,LinAeRouteAttr);
```

<!-- Source EN PDF p.78; unit 824 -->

#### 6.6.4  rk_aiq_user_api2_ae_getLinAeRouteAttr {#664--rk_aiq_user_api2_ae_getlinaerouteattr}

<!-- Source EN PDF p.78; unit 825 -->

Description Obtenir la stratégie d'attribution de l'exposition de la scène pour l'AE en mode linéaire.

<!-- Source EN PDF p.78; unit 826 -->

-Grammar

<!-- Source EN PDF p.78; unit 827 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getLinAeRouteAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_LinAeRouteAttr_t* pLinAeRouteAttr);
```

<!-- Source EN PDF p.78; unit 828 -->

-Paramètres

<!-- Source EN PDF p.78; unit 829 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| pLinAeRouteAttr | Pointeur de la structure de la stratégie d'attribution de l'exposition à l'AE | Sortie |

<!-- Source EN PDF p.78; unit 830 -->

Valeur de retour

<!-- Source EN PDF p.78; unit 831 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.78; unit 832 -->

[Exigences]

<!-- Source EN PDF p.79; unit 833 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.79; unit 834 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.79; unit 835 -->

#### 6.6.5  rk_aiq_user_api2_ae_setHdrAeRouteAttr {#665--rk_aiq_user_api2_ae_sethdraerouteattr}

<!-- Source EN PDF p.79; unit 836 -->

- Description -Définissez la stratégie d'attribution de l'exposition à la scène pour l'AE en mode HDR.

<!-- Source EN PDF p.79; unit 837 -->

-Grammar

<!-- Source EN PDF p.79; unit 838 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setHdrAeRouteAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_HdrAeRouteAttr_t hdrAeRouteAttr);
```

<!-- Source EN PDF p.79; unit 839 -->

-Paramètres

<!-- Source EN PDF p.79; unit 840 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| hdrAeRouteAttr | Structure de la stratégie d'attribution de l'exposition aux EA | Entrée |

<!-- Source EN PDF p.79; unit 841 -->

Valeur de retour

<!-- Source EN PDF p.79; unit 842 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.79; unit 843 -->

[Exigences]

<!-- Source EN PDF p.79; unit 844 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.79; unit 845 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.79; unit 846 -->

-Exemple

<!-- Source EN PDF p.79; unit 847 -->

```text
 Uapi_HdrAeRouteAttr_t stHdrRoute;
 memset(&stHdrRoute,0x00,sizeof(Uapi_HdrAeRouteAttr_t));
 ret = rk_aiq_user_api2_ae_getHdrAeRouteAttr(ctx,&stHdrRoute);
 int len = 6;
 float HdrTimeDot[3][6] = {0.0, 0.01, 0.01, 0.01, 0.01, 0.01,
                           0.0, 0.02, 0.02, 0.02, 0.02, 0.02,
                           0.0, 0.03, 0.03, 0.03, 0.03, 0.03};
 float HdrGainDot[3][6] = {1, 1, 4, 6, 8, 12,
                           1, 1, 4, 6, 8, 12,
                           1, 1, 4, 6, 8, 12};
 float HdrIspDGainDot[3][6] = {1, 1, 1, 1, 1, 1,
                               1, 1, 1, 1, 1, 1,
                               1, 1, 1, 1, 1, 1};
 int   HdrPIrisGainDot[6] = {1, 1, 1, 1, 1, 1};
 stHdrRoute.Frm0TimeDot_len = len;
 stHdrRoute.Frm0GainDot_len = len;
 stHdrRoute.Frm0IspDGainDot_len = len;
 stHdrRoute.Frm1TimeDot_len = len;
 stHdrRoute.Frm1GainDot_len = len;
 stHdrRoute.Frm1IspDGainDot_len = len;
 stHdrRoute.Frm2TimeDot_len = len;
 stHdrRoute.Frm2GainDot_len = len;
 stHdrRoute.Frm2IspDGainDot_len = len;
 stHdrRoute.PIrisDot_len = len;
 stHdrRoute.Frm0TimeDot = HdrTimeDot[0];
 stHdrRoute.Frm0GainDot = HdrGainDot[0];
 stHdrRoute.Frm0IspDGainDot = HdrIspDGainDot[0];
 stHdrRoute.Frm1TimeDot = HdrTimeDot[1];
 stHdrRoute.Frm1GainDot = HdrGainDot[1];
 stHdrRoute.Frm1IspDGainDot = HdrIspDGainDot[1];
 stHdrRoute.Frm2TimeDot = HdrTimeDot[2];
 stHdrRoute.Frm2GainDot = HdrGainDot[2];
 stHdrRoute.Frm2IspDGainDot = HdrIspDGainDot[2];
 stHdrRoute.PIrisDot = HdrPIrisGainDot;
 ret = rk_aiq_user_api2_ae_setHdrAeRouteAttr(ctx,stHdrRoute);
```

<!-- Source EN PDF p.80; unit 848 -->

#### 6.6.6  rk_aiq_user_api2_ae_getHdrAeRouteAttr {#666--rk_aiq_user_api2_ae_gethdraerouteattr}

<!-- Source EN PDF p.80; unit 849 -->

Description Obtenir la stratégie de distribution d'exposition de scène pour l'AE en mode HDR.

<!-- Source EN PDF p.80; unit 850 -->

-Grammar

<!-- Source EN PDF p.80; unit 851 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getHdrAeRouteAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_HdrAeRouteAttr_t* pHdrAeRouteAttr);
```

<!-- Source EN PDF p.80; unit 852 -->

-Paramètres

<!-- Source EN PDF p.80; unit 853 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| pHdrAeRouteAttr | Pointeur de la structure de la stratégie d'attribution de l'exposition à l'AE | Sortie |

<!-- Source EN PDF p.80; unit 854 -->

Valeur de retour

<!-- Source EN PDF p.80; unit 855 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.80; unit 856 -->

[Exigences]

<!-- Source EN PDF p.81; unit 857 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.81; unit 858 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.81; unit 859 -->

#### 6.6.7  rk_aiq_user_api2_ae_setLinExpAttr {#667--rk_aiq_user_api2_ae_setlinexpattr}

<!-- Source EN PDF p.81; unit 860 -->

- Description -Déterminez les paramètres d'exposition en mode linéaire AE.

<!-- Source EN PDF p.81; unit 861 -->

-Grammar

<!-- Source EN PDF p.81; unit 862 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setLinExpAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_LinExpAttrV2_t linExpAttr);
```

<!-- Source EN PDF p.81; unit 863 -->

-Paramètres

<!-- Source EN PDF p.81; unit 864 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| linExpAttr | Structure des paramètres d'exposition à l'AE | Entrée |

<!-- Source EN PDF p.81; unit 865 -->

Valeur de retour

<!-- Source EN PDF p.81; unit 866 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.81; unit 867 -->

[Exigences]

<!-- Source EN PDF p.81; unit 868 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.81; unit 869 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.81; unit 870 -->

-Exemple

<!-- Source EN PDF p.81; unit 871 -->

Régler les paramètres d'exposition en mode linéaire AE, y compris mais non limité à : régler l'intensité de luminosité Evbias, régler la fonction de compensation du rétroéclairage BackLightCtrl, définir la fonction de suppression de la lumière OverExpCtrl, etc. Il est important de noter que la compensation du rétroéclairage et la forte suppression de la lumière ne peuvent pas être activées en même temps.

<!-- Source EN PDF p.81; unit 872 -->

```text
 Uapi_LinExpAttrV2_t linExpAttr;
 memset(&linExpAttr,0,sizeof(Uapi_LinExpAttrV2_t));
 ret = rk_aiq_user_api2_ae_getLinExpAttr(ctx, &linExpAttr);
 //set Evbias
 printf("Evbias=%f\n", linExpAttr.Evbias);
 linExpAttr.Evbias = 100.0f;
 //set BackLightCtrl
 linExpAttr.BackLightCtrl.Enable = true;
 linExpAttr.BackLightCtrl.StrBias = 200.0f;
 //set OverExpCtrl
 linExpAttr.OverExpCtrl.Enable = true;
 linExpAttr.OverExpCtrl.StrBias = 100.0f;
 ret = rk_aiq_user_api2_ae_setLinExpAttr(ctx, linExpAttr);
```

<!-- Source EN PDF p.82; unit 873 -->

#### 6.6.8  rk_aiq_user_api2_ae_getLinExpAttr {#668--rk_aiq_user_api2_ae_getlinexpattr}

<!-- Source EN PDF p.82; unit 874 -->

Description Obtenir les paramètres d'exposition en mode linéaire AE.

<!-- Source EN PDF p.82; unit 875 -->

-Grammar

<!-- Source EN PDF p.82; unit 876 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getLinExpAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_LinExpAttrV2_t* pLinExpAttr);
```

<!-- Source EN PDF p.82; unit 877 -->

-Paramètres

<!-- Source EN PDF p.82; unit 878 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| pLinExpAttr | Pointeur de structure des paramètres d'exposition AE | Sortie |

<!-- Source EN PDF p.82; unit 879 -->

Valeur de retour

<!-- Source EN PDF p.82; unit 880 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.82; unit 881 -->

[Exigences]

<!-- Source EN PDF p.82; unit 882 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.82; unit 883 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.82; unit 884 -->

#### 6.6.9  rk_aiq_user_api2_ae_setHdrExpAttr {#669--rk_aiq_user_api2_ae_sethdrexpattr}

<!-- Source EN PDF p.82; unit 885 -->

- Description - Réglez les paramètres d'exposition en mode AE HDR.

<!-- Source EN PDF p.82; unit 886 -->

-Grammar

<!-- Source EN PDF p.82; unit 887 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setHdrExpAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_HdrExpAttrV2_t hdrExpAttr);
```

<!-- Source EN PDF p.82; unit 888 -->

-Paramètres

<!-- Source EN PDF p.83; unit 889 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| hdrExpAttr | Structure des paramètres d'exposition à l'AE | Entrée |

<!-- Source EN PDF p.83; unit 890 -->

Valeur de retour

<!-- Source EN PDF p.83; unit 891 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.83; unit 892 -->

[Exigences]

<!-- Source EN PDF p.83; unit 893 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.83; unit 894 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.83; unit 895 -->

-Exemple

<!-- Source EN PDF p.83; unit 896 -->

Régler les paramètres d'exposition en mode AE HDR, y compris mais non limité à : régler le rapport d'exposition à la main ou automatique, régler l'intensité de luminosité Evbias.

<!-- Source EN PDF p.83; unit 897 -->

```text
 Uapi_HdrExpAttrV2_t HdrExpAttr;
 memset(&HdrExpAttr,0,sizeof(Uapi_HdrExpAttrV2_t));
 ret = rk_aiq_user_api2_ae_getHdrExpAttr(ctx, &HdrExpAttr);
 //set hdr mframe params
 int len = 8;
 float explevel[8] = {0, 0.096, 0.192, 0.384, 0.96, 1.344, 1.92, 3};
 float setpoint[8] = {50, 45, 40, 35, 30, 25, 20, 15};
 HdrExpAttr.HdrAEAttr.MframeCtrl.MExpLevel_len = len;
 HdrExpAttr.HdrAEAttr.MframeCtrl.MSetPoint_len = len;
 HdrExpAttr.HdrAEAttr.MframeCtrl.MExpLevel = explevel;
 HdrExpAttr.HdrAEAttr.MframeCtrl.MSetPoint = setpoint;
 //set ExpRatioType (AUTO/FIX)
 HdrExpAttr.ExpRatioCtrl.ExpRatioType = AECV2_HDR_RATIOTYPE_MODE_AUTO;
 //set Evbias
 HdrExpAttr.Evbias = -100.0f;
 ret = rk_aiq_user_api2_ae_setHdrExpAttr(ctx, HdrExpAttr);
```

<!-- Source EN PDF p.83; unit 898 -->

#### 6.6.10  rk_aiq_user_api2_ae_getHdrExpAttr {#6610--rk_aiq_user_api2_ae_gethdrexpattr}

<!-- Source EN PDF p.83; unit 899 -->

-Description Obtenir les paramètres d'exposition en mode AE HDR.

<!-- Source EN PDF p.83; unit 900 -->

-Grammar

<!-- Source EN PDF p.84; unit 901 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getHdrExpAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_HdrExpAttrV2_t* pHdrExpAttr);
```

<!-- Source EN PDF p.84; unit 902 -->

-Paramètres

<!-- Source EN PDF p.84; unit 903 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| pHdrExpAttr | Pointeur de structure des paramètres d'exposition AE | Sortie |

<!-- Source EN PDF p.84; unit 904 -->

Valeur de retour

<!-- Source EN PDF p.84; unit 905 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.84; unit 906 -->

[Exigences]

<!-- Source EN PDF p.84; unit 907 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.84; unit 908 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.84; unit 909 -->

#### 6.6.11  rk_aiq_user_api2_ae_setIrisAttr {#6611--rk_aiq_user_api2_ae_setirisattr}

<!-- Source EN PDF p.84; unit 910 -->

- Description -Déterminez les paramètres de contrôle d'ouverture AE.

<!-- Source EN PDF p.84; unit 911 -->

-Grammar

<!-- Source EN PDF p.84; unit 912 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setIrisAttr(const rk_aiq_sys_ctx_t * sys_ctx, const
 Uapi_IrisAttrV2_t irisAttr);
```

<!-- Source EN PDF p.84; unit 913 -->

-Paramètres

<!-- Source EN PDF p.84; unit 914 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| irisAttr | Structure des paramètres de contrôle d'ouverture | Entrée |

<!-- Source EN PDF p.84; unit 915 -->

Valeur de retour

<!-- Source EN PDF p.84; unit 916 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.85; unit 917 -->

[Exigences]

<!-- Source EN PDF p.85; unit 918 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.85; unit 919 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.85; unit 920 -->

-Exemple

<!-- Source EN PDF p.85; unit 921 -->

```text
 Uapi_IrisAttrV2_t irisAttr;
 ret = rk_aiq_user_api2_ae_getIrisAttr(ctx, &irisAttr);
 irisAttr.enable = true; /*run AIris*/
 //set P-iris attributes
 irisAttr.IrisType = IRIS_P_TYPE;
 irisAttr.PIrisAttr.TotalStep = 81;
 irisAttr.PIrisAttr.EffcStep = 44;
 irisAttr.PIrisAttr.ZeroIsMax = true;
 uint16_t StepTable[1024] = {512, 511, 506, 499, 491, 483, 474, 465, 456,
                             446, 437, 427, 417, 408, 398, 388, 378, 368,
                             359, 349, 339, 329, 319, 309, 300, 290, 280,
                             271, 261, 252, 242, 233, 224, 214, 205, 196,
                             187, 178, 170, 161, 153, 144, 136, 128, 120,
                             112, 105, 98, 90, 83, 77, 70, 64, 58,
                             52, 46, 41, 36, 31, 27, 23, 19, 16,
                             13, 10, 8, 6, 4, 3, 1, 1, 0,
                             0, 0, 0, 0, 0, 0, 0, 0, 0};
 memcpy(irisAttr.PIrisAttr.StepTable,StepTable,sizeof(irisAttr.PIrisAttr.StepTable
 ));
 ret = rk_aiq_user_api2_ae_setIrisAttr(ctx, irisAttr);
 //set DC-iris attributes
 irisAttr.IrisType = IRIS_DC_TYPE;
 irisAttr.DCIrisAttr.Kp= 0.5f;
 irisAttr.DCIrisAttr.Ki= 0.2f;
 irisAttr.DCIrisAttr.Kd = 0.3f;
 irisAttr.DCIrisAttr.OpenPwmDuty = 40;
 irisAttr.DCIrisAttr.ClosePwmDuty = 22;
 irisAttr.DCIrisAttr.MinPwmDuty = 0;
 irisAttr.DCIrisAttr.MaxPwmDuty = 100;
 ret = rk_aiq_user_api2_ae_setIrisAttr(ctx, irisAttr);
 //set manual iris with auto ae
 irisAttr.IrisOpType = RK_AIQ_OP_MODE_MANUAL;
 if(irisAttr.IrisType == IRIS_P_TYPE);
     irisAttr.ManualAttr.PIrisGainValue = 512; /*p-iris F#=1.4*/
 if(irisAttr.IrisType == IRIS_DC_TYPE);
     irisAttr.ManualAttr.DCIrisHoldValue = 20; /*dc-iris PwmDuty=20*/
 ret = rk_aiq_user_api2_ae_setIrisAttr(ctx, irisAttr);
```

<!-- Source EN PDF p.85; unit 922 -->

#### 6.6.12  rk_aiq_user_api2_ae_getIrisAttr {#6612--rk_aiq_user_api2_ae_getirisattr}

<!-- Source EN PDF p.85; unit 923 -->

Description Obtenir les paramètres de contrôle d'ouverture AE.

<!-- Source EN PDF p.85; unit 924 -->

-Grammar

<!-- Source EN PDF p.86; unit 925 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getIrisAttr(const rk_aiq_sys_ctx_t * sys_ctx, const
 Uapi_IrisAttrV2_t* irisAttr);
```

<!-- Source EN PDF p.86; unit 926 -->

-Paramètres

<!-- Source EN PDF p.86; unit 927 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| irisAttr | Structure des paramètres de contrôle d'ouverture | Sortie |

<!-- Source EN PDF p.86; unit 928 -->

Valeur de retour

<!-- Source EN PDF p.86; unit 929 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.86; unit 930 -->

[Exigences]

<!-- Source EN PDF p.86; unit 931 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.86; unit 932 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.86; unit 933 -->

#### 6.6.13  rk_aiq_user_api2_ae_setExpWinAttr {#6613--rk_aiq_user_api2_ae_setexpwinattr}

<!-- Source EN PDF p.86; unit 934 -->

-Description -Définir les propriétés de la fenêtre Statistiques AE.

<!-- Source EN PDF p.86; unit 935 -->

-Grammar

<!-- Source EN PDF p.86; unit 936 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setExpWinAttr(const rk_aiq_sys_ctx_t* sys_ctx, const
 Uapi_ExpWin_t ExpWin);
```

<!-- Source EN PDF p.86; unit 937 -->

-Paramètres

<!-- Source EN PDF p.86; unit 938 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| ExpWin | Paramètres des propriétés de la fenêtre | Entrée |

<!-- Source EN PDF p.86; unit 939 -->

Valeur de retour

<!-- Source EN PDF p.86; unit 940 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.87; unit 941 -->

[Exigences]

<!-- Source EN PDF p.87; unit 942 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.87; unit 943 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.87; unit 944 -->

-Exemple

<!-- Source EN PDF p.87; unit 945 -->

Modifier les coordonnées statistiques de l'AE en fonction de la position du visage pour réaliser des statistiques de luminosité pour la zone du visage.

<!-- Source EN PDF p.87; unit 946 -->

Remarque : Lors de la détermination des coordonnées statistiques, assurez-vous que ExpWin.h_offs+ExpWin.h_size&lt;=pic_width et ExpWin.v_offs+ExpWin.v_size&lt;=pic_height.

<!-- Source EN PDF p.87; unit 947 -->

```text
 Uapi_ExpWin_t ExpWin;
 //Suppose the sensor resolution is 2688X1520, the lateral offset of the face from the upper left corner of the screen is 100 pixel, the vertical offset is 100 pixel, and the face size is a square with a side length of 100 pixel
 ExpWin.h_offs=100;
 ExpWin.v_offs=100;
 ExpWin.h_size=100;
 ExpWin.v_size=100;
 rk_aiq_user_api2_ae_setExpWinAttr(ctx, ExpWin);
```

<!-- Source EN PDF p.87; unit 948 -->

#### 6.6.14  rk_aiq_user_api2_ae_getExpWinAttr {#6614--rk_aiq_user_api2_ae_getexpwinattr}

<!-- Source EN PDF p.87; unit 949 -->

Description Obtenir les propriétés de la fenêtre Statistiques AE.

<!-- Source EN PDF p.87; unit 950 -->

-Grammar

<!-- Source EN PDF p.87; unit 951 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getExpWinAttr(const rk_aiq_sys_ctx_t* sys_ctx,const
 Uapi_ExpWin_t* ExpWin);
```

<!-- Source EN PDF p.87; unit 952 -->

-Paramètres

<!-- Source EN PDF p.87; unit 953 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| ExpWin | Paramètres des propriétés de la fenêtre | Sortie |

<!-- Source EN PDF p.87; unit 954 -->

Valeur de retour

<!-- Source EN PDF p.87; unit 955 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.87; unit 956 -->

[Exigences]

<!-- Source EN PDF p.87; unit 957 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.88; unit 958 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.88; unit 959 -->

#### 6.6.15  rk_aiq_user_api2_ae_queryExpResInfo {#6615--rk_aiq_user_api2_ae_queryexpresinfo}

<!-- Source EN PDF p.88; unit 960 -->

-Description Obtenir des informations sur l'état interne de l'AE.

<!-- Source EN PDF p.88; unit 961 -->

-Grammar

<!-- Source EN PDF p.88; unit 962 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_queryExpResInfo(const rk_aiq_sys_ctx_t* ctx,
 Uapi_ExpQueryInfo_t* pExpResInfo);
```

<!-- Source EN PDF p.88; unit 963 -->

-Paramètres

<!-- Source EN PDF p.88; unit 964 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| pExpResInfo | AE Pointeur de la structure interne d'information de l'État | Sortie |

<!-- Source EN PDF p.88; unit 965 -->

Valeur de retour

<!-- Source EN PDF p.88; unit 966 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.88; unit 967 -->

[Exigences]

<!-- Source EN PDF p.88; unit 968 -->

En-têtes : rk_aiq_user_api2_ae.h, rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.88; unit 969 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.88; unit 970 -->

### 6.7 Types de données API au niveau du module {#67---module-level-api-data-types}

<!-- Source EN PDF p.88; unit 971 -->

#### 6.7.1  Uapi_ExpSwAttr_t {#671--uapi_expswattr_t}

<!-- Source EN PDF p.88; unit 972 -->

Description

<!-- Source EN PDF p.88; unit 973 -->

Structure des paramètres de contrôle de la fonction commune AE.

<!-- Source EN PDF p.88; unit 974 -->

Définition

<!-- Source EN PDF p.89; unit 975 -->

```text
 typedef struct Uapi_ExpSwAttrV2_s {
     rk_aiq_uapi_sync_t                 sync;
     uint8_t                            Enable;
     CalibDb_CamRawStatsModeV2_t        RawStatsMode;
     CalibDb_CamHistStatsModeV2_t       HistStatsMode;
     CalibDb_CamYRangeModeV2_t          YRangeMode;
     uint8_t                            AecRunInterval;
     RKAiqOPMode_t                      AecOpType;
     Cam15x15UCharMatrix_t              GridWeights;
     Uapi_AeAttrV2_t                    stAuto;
     Uapi_MeAttrV2_t                    stManual;
     Uapi_ExpSwAttr_AdvancedV2_t        stAdvanced;
 } Uapi_ExpSwAttrV2_t;
```

<!-- Source EN PDF p.89; unit 976 -->

Membre

<!-- Source EN PDF p.89; unit 977 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| Activer | Activer le commutateur AEC. 1. Activer l'algorithme Aec; 0, désactiver l'algorithme Aec, et l'exposition reste à la valeur avant qu'il ne s'éteigne |
| Mode des statistiques brutes | Mode de statistiques de luminance du module AEC. Il y a quatre modes : CAM_RAWSTATSV2_MODE_Y/R/G/B, et le mode par défaut est Y. |
| HistStatsMode | Mode statistique du module AEC. Il y a cinq modes : CAM_HISTV2_MODE_Y/R/G/B, et le mode par défaut est Y. |
| YRangeMode | Le mode de gamme Y du module Aec. Les deux modes sont CAM_YRANGEV2_MODE_FULL/LIMITED, et le mode par défaut est FULL. |
| AecRunIntervalle | L'algorithme AE fonctionne à une plage de valeurs de [0,255], et la valeur par défaut est 0. Si la valeur est 0, exécutez AE chaque image; Si la valeur est 1, exécutez AE chaque image; Et ainsi de suite. |
| Type d'AecOp | Modes d'exposition, divisés en mode d'exposition automatique (RK_AIQ_OP_MODE_AUTO) / mode d'exposition manuel (RK_AIQ_OP_MODE_MANUAL). La valeur par défaut est le mode AUTO. Le mode d'exposition manuelle doit être utilisé en conjonction avec stManual pour définir la valeur d'exposition manuelle |
| Poids de la grille | Poids de la fenêtre (histogramme), contenant 15*15 éléments de tableau, plage de valeurs [0,32] |
| stAuto | Structure des paramètres d'exposition automatique |
| stManual | Structure des paramètres d'exposition manuelle |
| stAdvanced | Structures de paramètres |

<!-- Source EN PDF p.89; unit 978 -->

Type de données connexe

<!-- Source EN PDF p.89; unit 979 -->

rk_aiq_uapi_sync_t

<!-- Source EN PDF p.89; unit 980 -->

Uapi_ExpSwAttr_AdvancedV2_t

<!-- Source EN PDF p.89; unit 981 -->

Uapi_AeAttrV2_t

<!-- Source EN PDF p.90; unit 982 -->

Uapi_MeAttrV2_t

<!-- Source EN PDF p.90; unit 983 -->

6.7.1.1  Uapi_ExpSwAttr_AdvancedV2_t

<!-- Source EN PDF p.90; unit 984 -->

Description

<!-- Source EN PDF p.90; unit 985 -->

Les structures de paramètres sont préférées.

<!-- Source EN PDF p.90; unit 986 -->

Définition

<!-- Source EN PDF p.90; unit 987 -->

```text
 typedef struct Aec_uapi_advanced_attr_s {
     bool                          enable;
     uint8_t                       GridWeights[15 * 15];
     bool                          SetAeRangeEn;
     Aec_LinAeRange_t              SetLinAeRange;
     Aec_HdrAeRange_t              SetHdrAeRange;
 } Aec_uapi_advanced_attr_t;
 typedef Aec_uapi_advanced_attr_t Uapi_ExpSwAttr_AdvancedV2_t;
```

<!-- Source EN PDF p.90; unit 988 -->

Membre

<!-- Source EN PDF p.90; unit 989 -->

| Nom du membre | Descriptif |
|---|---|
| activer | set 1 pour donner la préférence aux paramètres de la structure |
| Poids de la grille | Poids AE, taille 15X15. |
| EnsembleAeRangeEn | Définir 1 pour définir la plage de composants d'exposition automatique; Définir 0, ne pas définir la plage de composants d'exposition automatique, sous réserve du fichier debug |
| SetLinAeRange | La valeur du paramètre de plage de la composante d'exposition automatique de l'exposition linéaire (pas la plage effective finale) |
| JeuHdrAeRange | La composante d'exposition automatique de la valeur du paramètre de la plage d'exposition HDR (pas la plage effective finale) |

<!-- Source EN PDF p.90; unit 990 -->

Précautions

<!-- Source EN PDF p.90; unit 991 -->

Uapi_ExpSwAttrV2_t Un ensemble de poids AE est défini dans la structure, et le nombre de poids est 15X15. L'algorithme élargit les poids en fonction du nombre réel de poids configurés par le matériel. Si vous avez besoin d'exposer un visage similaire, vous pouvez utiliser un ensemble de poids AE défini dans le Uapi_ExpSwAttr_AdvancedV2_t, et le nombre de poids est 15X15. L'algorithme compresse les poids en fonction du nombre réel de poids configurés par le matériel. Si vous voulez utiliser un ensemble de poids AE défini dans le Uapi_ExpSwAttr_Advanced_t, activer doit être activé et réglé à 1.

<!-- Source EN PDF p.90; unit 992 -->

Lors du réglage de la plage de paramètres AE à travers l'API, vous devez définir SetAeRangeEn à 1, sinon la plage de paramètres d'exposition automatique dans le fichier debug est utilisée par défaut. Le réglage de la plage de paramètres d'exposition est divisé en deux ensembles : SetLinAeRange et SetHdrAeRange selon différents modes d'exposition. Parmi eux, SetHdrAeRange prend en charge le réglage de la plage de paramètres d'exposition automatique pour chaque cadre. De plus, la plage de temps d'exposition et de gain effectif finals doit être interrogée dans la structure stAuto, où seule la plage définie, et non la plage effective finale.

<!-- Source EN PDF p.91; unit 993 -->

6.7.1.1.1 Aec_AeRange_t

<!-- Source EN PDF p.91; unit 994 -->

-Description -Définit la plage de paramètres AE.

<!-- Source EN PDF p.91; unit 995 -->

Définition

<!-- Source EN PDF p.91; unit 996 -->

```text
 typedef struct Aec_AeRange_s {
     float                   Min;
     float                   Max;
 } Aec_AeRange_t;
```

<!-- Source EN PDF p.91; unit 997 -->

Membre

<!-- Source EN PDF p.91; unit 998 -->

| Nom du membre | Descriptif |
|---|---|
| Min. | Limite inférieure |
| Max. | Valeur limite supérieure |

<!-- Source EN PDF p.91; unit 999 -->

6.7.1.1.2 Aec_LinAeRange_t

<!-- Source EN PDF p.91; unit 1000 -->

-Description -Définissez la plage de paramètres pour le mode linéaire AE.

<!-- Source EN PDF p.91; unit 1001 -->

Définition

<!-- Source EN PDF p.91; unit 1002 -->

```text
 typedef struct Aec_LinAeRange_s {
     Aec_AeRange_t      stExpTimeRange;
     Aec_AeRange_t      stGainRange;
     Aec_AeRange_t      stIspDGainRange;
     Aec_AeRange_t      stPIrisRange;
 } Aec_LinAeRange_t;
```

<!-- Source EN PDF p.91; unit 1003 -->

Membre

<!-- Source EN PDF p.91; unit 1004 -->

| Nom du membre | Descriptif |
|---|---|
| stExpTimeRange | Plage de temps d'exposition, fixer les valeurs maximales et minimales en millisecondes |
| stGainRange | Le capteur simule la plage de gain, en fixant les valeurs maximales et minimales |
| stIspDGainRange | Gamme de gain numérique ISP, valeurs maximales et minimales |
| stPIrisRange | Gamme de gain équivalente à l'ouverture, seul le contrôle de la taille de l'ouverture P-Iris est pris en charge |

<!-- Source EN PDF p.91; unit 1005 -->

Précautions

<!-- Source EN PDF p.91; unit 1006 -->

Lorsque la valeur maximale/minimum de chaque composante d'exposition est la valeur par défaut de 0, la plage de composantes d'exposition définie ne prend pas effet et la valeur maximale/minimum réelle de chaque composante d'exposition est déterminée par les valeurs minimales et maximales du nœud de décomposition de la voie d'exposition AecRoute.

<!-- Source EN PDF p.92; unit 1007 -->

Lorsque la valeur maximale/minimum de chaque composant d'exposition n'est pas 0, la plage de composantes d'exposition déterminée prend effet, lorsque la plage de composantes d'exposition déterminée ne dépasse pas la limite du capteur ou du FSI, la valeur maximale/minimum réelle de chaque composant d'exposition est assujettie à la plage de composantes d'exposition déterminée, et la voie de décomposition de l'exposition d'AecRoute est corrigée, et la valeur maximale/minimum du nœud est modifiée pour la valeur maximale/minimum définie du composant d'exposition; Si la limite du capteur ou du FSI est dépassée, la valeur maximale/minimum réelle de chaque composant d'exposition est assujettie aux valeurs maximales et minimales du noeud de décomposition de l'exposition d'AecRoute

<!-- Source EN PDF p.92; unit 1008 -->

6.7.1.1.3 Aec_HdrAeRange_t

<!-- Source EN PDF p.92; unit 1009 -->

-Description -Définit la plage de paramètres pour le mode AE HDR.

<!-- Source EN PDF p.92; unit 1010 -->

Définition

<!-- Source EN PDF p.92; unit 1011 -->

```text
 typedef struct Aec_HdrAeRange_s {
     Aec_AeRange_t      stExpTimeRange[3];
     Aec_AeRange_t      stGainRange[3];
     Aec_AeRange_t      stIspDGainRange[3];
     Aec_AeRange_t      stPIrisRange;
 } Aec_HdrAeRange_t;
```

<!-- Source EN PDF p.92; unit 1012 -->

Membre

<!-- Source EN PDF p.92; unit 1013 -->

| Nom du membre | Descriptif |
|---|---|
| stExpTimeRange | La plage de temps d'exposition, fixe les valeurs maximales et minimales en secondes, le tableau 0/1/2 sont des cadres courts, des cadres moyens, des cadres longs, respectivement. |
| stGainRange | Capteur de gain analogique, fixez les valeurs maximales et minimales, tableau 0/1/2 sont des cadres courts, des cadres moyens, des cadres longs. |
| stIspDGainRange | Gamme de gain numérique ISP, définissez les valeurs maximales et minimales, tableau 0/1/2 sont des cadres courts, des cadres moyens, des cadres longs. |
| stPIrisRange | Plage de gain équivalente à l'ouverture, fixer les valeurs maximales et minimales |

<!-- Source EN PDF p.92; unit 1014 -->

Précautions

<!-- Source EN PDF p.92; unit 1015 -->

stExpTimeRange, stGainRange, stIspDGainRange sont prédéfinis comme des tableaux avec 3 membres. Dans le mode HDR à 2 images, seuls les membres 0 et 1 sont valides, indiquant les plages de composants d'exposition correspondant respectivement aux cadres courts et aux cadres longs. Dans le mode HDR à 3 images, 0-2 est valide, indiquant la plage de composants d'exposition correspondant respectivement aux cadres courts, moyens et longs.

<!-- Source EN PDF p.92; unit 1016 -->

Lorsque la valeur maximale/minimum de chaque composant d'exposition est la valeur par défaut de 0, la plage de composantes d'exposition définie ne prend pas effet et la valeur maximale/minimum réelle de chaque composant d'exposition est déterminée par les valeurs minimales et maximales du nœud de la voie de décomposition de l'exposition corrigée par l'algorithme.

<!-- Source EN PDF p.92; unit 1017 -->

Lorsque la valeur maximale / minimale de chaque composant d'exposition n'est pas 0, la plage de composantes d'exposition définie prend effet, lorsque la plage de composantes d'exposition déterminée ne dépasse pas la limite du capteur ou du FSI, la valeur maximale / minimale réelle de chaque composant d'exposition est assujettie à la plage de composantes d'exposition définie, et la voie de décomposition de l'exposition est corrigée, et la valeur maximale / minimale du nœud est modifiée pour la valeur maximale / minimale définie du composant d'exposition; Si la limite du capteur ou du FSI est

<!-- Source EN PDF p.93; unit 1018 -->

La valeur maximale/minimum réelle de chaque composante d'exposition est soumise aux valeurs maximales et minimales du nœud de la voie de décomposition de l'exposition. La plate-forme 1106 ne supporte pas la fonction isp dgain pour le moment, donc stIspDGainRange est temporairement invalide

<!-- Source EN PDF p.93; unit 1019 -->

6.7.1.2  Uapi_AeAttrV2_t

<!-- Source EN PDF p.93; unit 1020 -->

Description Définition des propriétés d'exposition automatique AE.

<!-- Source EN PDF p.93; unit 1021 -->

Définition

<!-- Source EN PDF p.93; unit 1022 -->

```text
 typedef struct Uapi_AeAttrV2_s {
     Uapi_AeSpeedV2_t           stAeSpeed;
     DelayFrmNum
     uint8_t                    BlackDelayFrame;
     uint8_t                    WhiteDelayFrame;
     Auto/Fixed fps
     Uapi_AeFpsAttrV2_t         stFrmRate;
     Uapi_AntiFlickerV2_t       stAntiFlicker;
     auto range
     Aec_LinAeRange_t           LinAeRange;//result LinAerange
     Aec_HdrAeRange_t           HdrAeRange;//result HdrAerange
 } Uapi_AeAttrV2_t;
```

<!-- Source EN PDF p.93; unit 1023 -->

Membre

<!-- Source EN PDF p.93; unit 1024 -->

| Nom du membre | Descriptif |
|---|---|
| stAeSpeed | Vitesse de réglage automatique de l'exposition |
| BlackDelayFrame | Propriété de retard d'exposition automatique, lorsque la luminosité de l'image inférieure à la valeur cible dépasse le cadre BlackDelayFrame, Ae commence à ajuster |
| Cadre de relais blanc | Propriété de retard d'exposition automatique, lorsque la luminosité de l'image dépasse la valeur cible du cadre WhiteDelayFrame, Ae commence à ajuster |
| stFrmRate | Structure du mode de taux d'exposition automatique, mode de taux d'exposition fixe ou mode de réduction du cadre automatique |
| stAntiFlicker | Paramètres de la fréquence de clignotement anti-puissance |
| LinaeRange | Structure de la plage d'exposition linéaire en mode linéaire (intervalle d'exposition linéaire efficace final) |
| Les données sont disponibles sur le site web de l'Agence. | Structure de la gamme d'expositions HDR en mode HDR (intervalle d'exposition effective finale) |

<!-- Source EN PDF p.93; unit 1025 -->

Précautions

<!-- Source EN PDF p.93; unit 1026 -->

LinAeRange/HdrAeRange est la gamme de paramètres réellement utilisée après correction de vérification à l'intérieur de l'algorithme. Lorsque la plage de paramètres AE définie par l'API dépasse la plage de paramètres limitée par le capteur, la plage de paramètres limitée par le capteur sera utilisée. La plage de paramètres limitée par le capteur se trouve dans le paramètre AE module sensorinfo dans la documentation Rockchip_Tuning_Guide_ISP30_CN.pdf.

<!-- Source EN PDF p.94; unit 1027 -->

Pour définir la plage de composants d'exposition automatique, l'API appelle le paramètre dans le Uapi_ExpSwAttr_AdvancedV2_t ci-dessus et définit SetAeRangeEn à 1, sinon la plage de paramètres d'exposition automatique dans le fichier debug est utilisée par défaut.

<!-- Source EN PDF p.94; unit 1028 -->

6.7.1.2.1 Uapi_AeSpeedV2_t

<!-- Source EN PDF p.94; unit 1029 -->

Description Définition des propriétés de vitesse conditionnelle AE.

<!-- Source EN PDF p.94; unit 1030 -->

Définition

<!-- Source EN PDF p.94; unit 1031 -->

```text
 typedef struct CalibDb_AeSpeedV2_s {
     float                   DampOver;
     float                   DampUnder;
     float                   DampDark2Bright;
     float                   DampBright2Dark;
 } CalibDb_AeSpeedV2_t;
 typedef CalibDb_AeSpeedV2_t Uapi_AeSpeedV2_t;
```

<!-- Source EN PDF p.94; unit 1032 -->

Membre

<!-- Source EN PDF p.94; unit 1033 -->

| Nom du membre | Descriptif |
|---|---|
| Dampover | La luminosité ambiante est stable et la vitesse de réglage de l'exposition correspondante lorsque la luminosité de l'image est supérieure à la valeur cible, la plage de valeurs [0,1]. |
| Dampsous | La luminosité ambiante est stable, et la vitesse de réglage de l'exposition correspondante lorsque la luminosité de l'image est inférieure à la valeur cible, la plage de valeurs [0,1]. |
| DampDark2Bright | Changement soudain de la luminosité ambiante, vitesse d'ajustement de l'exposition correspondante de l'obscurité à la lumière, plage de valeurs [0,1]. |
| DampBright2Dark | Changement soudain de la luminosité ambiante, vitesse d'ajustement de l'exposition correspondante de la lumière à l'obscurité, plage de valeurs [0,1]. |

<!-- Source EN PDF p.94; unit 1034 -->

6.7.1.2.2 Uapi_AeFpsAttrV2_t

<!-- Source EN PDF p.94; unit 1035 -->

Description Définition des propriétés du taux de frame AE.

<!-- Source EN PDF p.94; unit 1036 -->

Définition

<!-- Source EN PDF p.94; unit 1037 -->

```text
 typedef struct CalibDb_AeFrmRateAttrV2_s {
     bool             isFpsFix;
     uint8_t          FpsValue;
 } CalibDb_AeFrmRateAttrV2_t;
 typedef CalibDb_AeFrmRateAttrV2_t Uapi_AeFpsAttrV2_t;
```

<!-- Source EN PDF p.94; unit 1038 -->

Membre

<!-- Source EN PDF p.95; unit 1039 -->

| Nom du membre | Descriptif |
|---|---|
| isFpsFix | Le mode de taux d'image fixe d'exposition automatique est activé, la valeur par défaut est FALSE, c'est-à-dire le mode de réduction automatique de l'image est utilisé; Une valeur de TRUE indique un mode de taux d'image fixe. |
| Valeur Fps | Il est valable uniquement lorsque le taux d'image est fixe et lorsque la valeur par défaut est 0, le taux d'image par défaut du pilote est utilisé fixe; Si la valeur n'est pas 0, la valeur de taux d'image définie est utilisée. |

<!-- Source EN PDF p.95; unit 1040 -->

6.7.1.2.3 Uapi_AntiFlickerV2_t

<!-- Source EN PDF p.95; unit 1041 -->

Description Définition des propriétés anti-flash.

<!-- Source EN PDF p.95; unit 1042 -->

Définition

<!-- Source EN PDF p.95; unit 1043 -->

```text
 typedef struct CalibDb_AntiFlickerAttrV2_s {
     bool                           enable;
     CalibDb_FlickerFreq_t          Frequency;
     CalibDb_AntiFlickerMode_t      Mode;
 } CalibDb_AntiFlickerAttrV2_t;
 typedef CalibDb_AntiFlickerAttrV2_t Uapi_AntiFlickerV2_t;
```

<!-- Source EN PDF p.95; unit 1044 -->

Membre

<!-- Source EN PDF p.95; unit 1045 -->

| Nom du membre | Descriptif |
|---|---|
| activer | Fonction anti-flash de fréquence d'alimentation activée état, 0: désactiver la fonction anti-flash; 1: Activer la fonction anti-flash |
| Fréquence | Attribut de fréquence anti-flash, comprenant un total de 3 vitesses de trame, à savoir : AECV2_FLICKER_FREQUENCY_OFF (efficace lorsque le bit d'activation anti-flash permet 0), AECV2_FLICKER_FREQUENCY_50HZ, AECV2_FLICKER_FREQUENCY_60HZ, la valeur par défaut est AECV2_FLICKER_FREQUENCY_50HZ (fréquence de puissance 50 Hz). |
| Mode | Mode anti-flash, y compris deux modes anti-flash: AECV2_ANTIFLICKER_NORMAL_MODE (mode anti-flash normal), AECV2_ANTIFLICKER_AUTO_MODE (mode anti-flash automatique) |

<!-- Source EN PDF p.95; unit 1046 -->

Précautions

<!-- Source EN PDF p.95; unit 1047 -->

Pour désactiver la fonction anti-flash, vous devez définir l'activation bit à 0 et l'algorithme configure automatiquement Fréquence=AECV2_FLICKER_FREQUENCY_OFF; Si le bit d'activation anti-flash est réglé à 1, la fréquence anti-flash est configurée en AECV2_FLICKER_FREQUENCY_OFF, la valeur de fréquence sera invalide et la valeur par défaut sera utilisée pour AECV2_FLICKER_FREQUENCY_50HZ.

<!-- Source EN PDF p.95; unit 1048 -->

AECV2_ANTIFLICKER_NORMAL_MODE mode normal anti-flash, le temps d'exposition peut être ajusté en fonction de la luminosité, et le temps d'exposition minimal est fixé à 1/120 sec (60Hz) ou 1/100 sec (50Hz), sans limitation du temps d'exposition minimum.

<!-- Source EN PDF p.95; unit 1049 -->

Environnement éclairé : Le temps d'exposition peut être adapté à la fréquence de la source lumineuse, ce qui empêche l'image de s'allumer.

<!-- Source EN PDF p.96; unit 1050 -->

Environnement haute luminosité : Plus la luminosité est élevée, plus le temps d'exposition requis est court. Le temps d'exposition minimal du mode anti-flash normal ne peut pas correspondre à la fréquence de la source lumineuse, ce qui entraîne une surexposition. AECV2_ANTIFLICKER_AUTO_MODE est un mode anti-flash automatique, le temps d'exposition peut être ajusté en fonction de la luminosité, et le temps d'exposition minimum peut atteindre le temps d'exposition minimum du capteur. La différence par rapport au mode anti-flash normal se reflète principalement dans l'environnement haute luminosité.

<!-- Source EN PDF p.96; unit 1051 -->

6.7.1.3  Uapi_MeAttrV2_t

<!-- Source EN PDF p.96; unit 1052 -->

Description

<!-- Source EN PDF p.96; unit 1053 -->

Le paramètre d'exposition manuel, selon le mode d'exposition, est divisé en deux ensembles de paramètres : LinearAE et HdrAE.

<!-- Source EN PDF p.96; unit 1054 -->

Définition

<!-- Source EN PDF p.96; unit 1055 -->

```text
 typedef struct Uapi_MeAttrV2_s {
     Uapi_LinMeAttrV2_t     stLinMe;
     Uapi_HdrMeAttrV2_t     stHdrMe;
 } Uapi_MeAttrV2_t;
```

<!-- Source EN PDF p.96; unit 1056 -->

Type de données

<!-- Source EN PDF p.96; unit 1057 -->

Uapi_LinMeAttrV2_t

<!-- Source EN PDF p.96; unit 1058 -->

Uapi_HdrMeAttrV2_t

<!-- Source EN PDF p.96; unit 1059 -->

6.7.1.3.1 Uapi_LinMeAttrV2_t

<!-- Source EN PDF p.96; unit 1060 -->

Description

<!-- Source EN PDF p.96; unit 1061 -->

Paramètres manuels de contrôle de l'exposition pour LinearAE.

<!-- Source EN PDF p.96; unit 1062 -->

Définition

<!-- Source EN PDF p.96; unit 1063 -->

```text
 typedef struct Uapi_LinMeAttrV2_s {
     bool                 ManualTimeEn;
     bool                 ManualGainEn;
     bool                 ManualIspDgainEn;
     float                TimeValue;
     float                GainValue;
     float                IspDGainValue;
 } Uapi_LinMeAttrV2_t;
```

<!-- Source EN PDF p.96; unit 1064 -->

Membre

<!-- Source EN PDF p.97; unit 1065 -->

| Nom du membre | Descriptif |
|---|---|
| Temps de travail | Temps d'exposition manuel activé, valeur par défaut est 1 |
| ManuelGainEn | Capteur manuel activé, valeur par défaut est 1 |
| ManuelIspDgainEn | Manuel ISP gain numérique activé, valeur par défaut est 1 |
| Valeur | Valeurs manuelles du temps d'exposition en s, valeurs de paramètre limitées par capteur |
| Valeur du gain | Valeur de gain manuelle du capteur, valeur de paramètre limitée par le capteur |
| Valeur de l'ISPDGain | Valeur de gain numérique manuelle ISP, valeurs de paramètre limitées par ISP |

<!-- Source EN PDF p.97; unit 1066 -->

Précautions

<!-- Source EN PDF p.97; unit 1067 -->

Ce paramètre module n'est valide que lorsque AeOptype = MANUEL. ManualTimeEn, ManualGainEn, ManualIspDgainEn sont tous les 1, ce qui est le mode manuel; Tant que l'un des trois ci-dessus n'est pas activé, il est semi-automatique; Si les quatre ci-dessus sont 0, il est équivalent au mode automatique, et le système signalera un rappel d'erreur.

<!-- Source EN PDF p.97; unit 1068 -->

En mode manuel/semi-manuel, le temps d'exposition et le gain d'exposition sont limités par le temps d'exposition maximal/minimum et le gain en mode automatique. Une fois la limite d'exposition automatique dépassée, la valeur maximale/minimum en mode automatique est utilisée à la place.

<!-- Source EN PDF p.97; unit 1069 -->

RK356X ne supporte pas le gain numérique ISP, de sorte que ManualIspDgainEn et IspDGainValue sont invalides.

<!-- Source EN PDF p.97; unit 1070 -->

6.7.1.3.2 Uapi_HdrMeAttrV2_t

<!-- Source EN PDF p.97; unit 1071 -->

Description

<!-- Source EN PDF p.97; unit 1072 -->

Paramètres manuels de contrôle de l'exposition pour HdrAE.

<!-- Source EN PDF p.97; unit 1073 -->

Définition

<!-- Source EN PDF p.97; unit 1074 -->

```text
 typedef struct Uapi_HdrMeAttrV2_s {
     bool                    ManualTimeEn;
     bool                    ManualGainEn;
     bool                    ManualIspDgainEn;
     Cam3x1FloatMatrix_t     TimeValue;
     Cam3x1FloatMatrix_t     GainValue;
     Cam3x1FloatMatrix_t     IspDGainValue;
 } Uapi_HdrMeAttrV2_t;
```

<!-- Source EN PDF p.97; unit 1075 -->

Membre

<!-- Source EN PDF p.97; unit 1076 -->

Les variables ont la même signification que Uapi_LinMeAttrV2_t.

<!-- Source EN PDF p.97; unit 1077 -->

Précautions

<!-- Source EN PDF p.97; unit 1078 -->

TimeValue/GainValue/IspDGainValue sont des tableaux avec 3 membres. En mode frame HDR 2, les membres frame [0-1] sont valides, représentant respectivement des cadres courts et longs; En mode frame HDR 3, les membres frame [0-2] sont valides, correspondant respectivement aux cadres courts, moyens et longs.

<!-- Source EN PDF p.97; unit 1079 -->

En mode manuel/semi-manuel, le temps d'exposition et le gain d'exposition sont limités par le temps d'exposition maximal/minimum et le gain en mode automatique. Une fois la limite d'exposition automatique dépassée, la valeur maximale/minimum en mode automatique est utilisée à la place.

<!-- Source EN PDF p.97; unit 1080 -->

RK356X ne supporte pas actuellement le gain numérique ISP, de sorte que ManualIspDgainEn, IspDGainValue sont invalides.

<!-- Source EN PDF p.98; unit 1081 -->

#### 6.7.2  Uapi_LinAeRouteAttr_t {#672--uapi_linaerouteattr_t}

<!-- Source EN PDF p.98; unit 1082 -->

Description Définition des propriétés du chemin de décomposition linéaire de l'exposition AE.

<!-- Source EN PDF p.98; unit 1083 -->

Définition

<!-- Source EN PDF p.98; unit 1084 -->

```text
 typedef struct CalibDb_LinAeRoute_AttrV2_s {
     float* TimeDot;
     int TimeDot_len;
     float* GainDot;
     int GainDot_len;
     float* IspDGainDot;
     int IspDGainDot_len;
     int* PIrisDot;
     int PIrisDot_len;
 } CalibDb_LinAeRoute_AttrV2_t;
 typedef struct Uapi_LinAeRouteAttr_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_LinAeRoute_AttrV2_t   Params;
 } Uapi_LinAeRouteAttr_t;
```

<!-- Source EN PDF p.98; unit 1085 -->

Membre

<!-- Source EN PDF p.98; unit 1086 -->

| Nom du membre | Descriptif |
|---|---|
| HeureDot | Le nœud d'exposition du capteur en s |
| GainDot | L'exposition du capteur gagne un nœud, |
| IspgainDot | Noeud de gain numérique du FSI |
| PIrisGainDot | Noeud de gain équivalent d'ouverture |

<!-- Source EN PDF p.98; unit 1087 -->

Précautions

<!-- Source EN PDF p.98; unit 1088 -->

Il n'y a pas de limite au nombre de nœuds de courbe de décomposition d'exposition, mais il est recommandé de ne pas avoir moins de 6.

<!-- Source EN PDF p.98; unit 1089 -->

L'exposition d'un noeud est le produit de chaque composant, comme le temps d'exposition, le gain de capteur, le gain numérique du FSI et le gain équivalent d'ouverture. L'exposition du nœud doit être en augmentation monotonique, c'est-à-dire que l'exposition de ce dernier noeud doit être supérieure à l'exposition du nœud précédent. Le premier noeud a le moins d'exposition et le second le plus grand.

<!-- Source EN PDF p.98; unit 1090 -->

Le composant de temps d'exposition dans le nœud est en secondes, la valeur minimale est permise à 0 et le code de temps d'exposition réel est corrigé en interne selon la limite du capteur.

<!-- Source EN PDF p.98; unit 1091 -->

Le composant d'ouverture prend en charge uniquement P-Iris, DC-Iris n'est pas pris en charge. Le composant de gain équivalent P-iris est valide seulement lorsque la fonction Airis auto iris est activée, sinon l'ouverture par défaut est fixée à la taille de la valeur initiale. Le calcul du gain équivalent de P-iris est détaillé dans le module AecIrisCtrl.

<!-- Source EN PDF p.98; unit 1092 -->

Le nœud de décomposition de la voie d'exposition définie n'est pas la voie de décomposition finale de l'exposition. La valeur maximale/petite réelle de chaque composant d'exposition final du système est déterminée par la combinaison du nœud de décomposition de l'exposition et de la valeur maximale/petite de la composante d'exposition configurée manuellement. d'abord, la première correction de la valeur maximale/petite du nœud de la voie de décomposition de l'exposition,

<!-- Source EN PDF p.99; unit 1093 -->

et lorsque la valeur maximale/petite valeur du nœud ne dépasse pas la limite du SENSOR ou du FSI, la valeur maximale/petite valeur du noeud demeure inchangée; Lorsque la valeur maximale/petite valeur du nœud dépasse la limite du capteur ou du FSI, le nœud maximum/petite valeur est soumis à la limite du capteur ou du FSI. Lorsque la valeur maximale/minimum du composant d'exposition configuré manuellement est de 0, la voie de décomposition effective de l'exposition finale est soumise à la voie de décomposition de la première correction; Lorsque la valeur maximale/petite valeur du composant d'exposition configuré manuellement n'est pas de 0, et que la valeur maximale/petite valeur définie ne dépasse pas la limite du SENSOR ou du FSI, la voie de décomposition de l'exposition est corrigée pour la deuxième fois, et la valeur maximale/petite valeur du noeud est assujettie à la plage de correction manuelle; Si la valeur maximale/petite valeur du composant d'exposition est fixée au-delà de la limite du capteur ou du FSI, la valeur maximale/petite valeur du composant d'exposition du composant d'exposition du parcours de décomposition est assujettie au résultat de la première correction. Si l'exposition des noeuds adjacents augmente, une seule composante d'exposition devrait augmenter et les autres devraient être fixes. La composante ajoutée détermine la stratégie d'attribution pour ce segment de la route. Par exemple, si la composante gain augmente et que les autres composantes sont fixes, la stratégie de distribution de ce segment de la route est d'abord gagnée.

<!-- Source EN PDF p.99; unit 1094 -->

RK356X ne supporte pas actuellement le gain numérique ISP, donc IspgainDot est invalide.

<!-- Source EN PDF p.99; unit 1095 -->

#### 6.7.3  Uapi_HdrAeRouteAttr_t {#673--uapi_hdraerouteattr_t}

<!-- Source EN PDF p.99; unit 1096 -->

Description Définition des propriétés du chemin de décomposition de l'exposition à l'AE HDR.

<!-- Source EN PDF p.99; unit 1097 -->

Définition

<!-- Source EN PDF p.99; unit 1098 -->

```text
 typedef struct CalibDb_HdrAeRoute_AttrV2_s {
     float* Frm0TimeDot;
     int Frm0TimeDot_len;
     float* Frm0GainDot;
     int Frm0GainDot_len;
     float* Frm0IspDGainDot;
     int Frm0IspDGainDot_len;
     float* Frm1TimeDot;
     int Frm1TimeDot_len;
     float* Frm1GainDot;
     int Frm1GainDot_len;
     float* Frm1IspDGainDot;
     int Frm1IspDGainDot_len;
     float* Frm2TimeDot;
     int Frm2TimeDot_len;
     float* Frm2GainDot;
     int Frm2GainDot_len;
     float* Frm2IspDGainDot;
     int Frm2IspDGainDot_len;
     int* PIrisDot;
     int PIrisDot_len;
 } CalibDb_HdrAeRoute_AttV2r_t;
 typedef struct Uapi_HdrAeRouteAttr_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_HdrAeRoute_AttrV2_t   Params;
 } Uapi_HdrAeRouteAttr_t;
```

<!-- Source EN PDF p.100; unit 1099 -->

Membres

<!-- Source EN PDF p.100; unit 1100 -->

| Nom du membre | Descriptif |
|---|---|
| Frm0/1/2TimeDot | Le nœud du temps d'exposition, en quelques secondes. En mode HDR 2 frame, seul Frm0/1TimeDot est valide; en mode HDR 3, Frm0/1/2TimeDot est valide. FRM0~3 est le numéro de séquence du cadre de courte à longue exposition |
| Frm0/1/2Dot de Gain | Le capteur gagne un nœud. En mode Hdr 2 frame, seul Frm0/1GainDot est valide; En mode HDR 3, Frm0/1/2GainDot est valide. La valeur de gain ici est la valeur réelle en unités de 1x. FRM0~3 est le numéro de séquence du cadre de courte à longue exposition |
| Frm0/1/2IspDGainDot | Le nœud de gain numérique des FSI. En mode Hdr 2, seul Frm0/1IspDGainDot est valide; En mode HDR 3, Frm0/1/2IspDGainDot est valide. La valeur de gain ici est la valeur réelle en unités de 1x. FRM0~3 est le numéro de séquence du cadre de courte à longue exposition |
| PirisDot | L'ouverture est équivalente au nœud de gain, où la valeur de gain est la valeur réelle en unités de 1x. |

<!-- Source EN PDF p.100; unit 1101 -->

Précautions

<!-- Source EN PDF p.100; unit 1102 -->

Le nombre de nœuds de courbe de décomposition d'exposition n'est pas limité, Il est recommandé de fixer au moins 6 noeuds pour obtenir une décomposition d'exposition lisse.

<!-- Source EN PDF p.100; unit 1103 -->

Il convient de noter que dans le mode HDR 2 frame, seulement Frm0/1TimeDot, Frm0/1GainDot, Frm0/1IspDGainDot doit être réglé, correspondant aux cadres courts et longs, respectivement; dans le mode HDR 3 frame, Frm0/1/2TimeDot, Frm0/1/2GainDot, Frm0/1/2IspDGainDot doit être défini, correspondant aux cadres courts, moyens et longs respectivement. Lors du réglage du temps d'exposition du capteur pour chaque cadre en mode HDR, vous devez répartir raisonnablement le temps d'exposition et la somme du temps d'exposition de chaque cadre \*\* ne peut pas dépasser le temps d'exposition maximal autorisé par le taux d'exposition\*\*!

<!-- Source EN PDF p.100; unit 1104 -->

L'exposition d'un noeud est le produit de chaque composant, comme le temps d'exposition, le gain de capteur, le gain numérique du FSI et le gain équivalent d'ouverture. L'exposition du nœud doit être en augmentation monotonique, c'est-à-dire que l'exposition de ce dernier noeud doit être supérieure à l'exposition du nœud précédent. Le premier noeud a le moins d'exposition et le second le plus grand.

<!-- Source EN PDF p.100; unit 1105 -->

Le composant de temps d'exposition dans le nœud est en secondes, la valeur minimale est permise à 0 et le code de temps d'exposition réel est corrigé en interne selon la limite du capteur.

<!-- Source EN PDF p.100; unit 1106 -->

Le composant d'ouverture prend en charge uniquement P-Iris, DC-Iris n'est pas pris en charge. Le composant de gain équivalent P-iris est valide seulement lorsque la fonction Airis auto iris est activée, sinon l'ouverture par défaut est fixée à la taille de la valeur initiale. Le calcul du gain équivalent de P-iris est détaillé dans le module AecIrisCtrl.

<!-- Source EN PDF p.100; unit 1107 -->

Le nœud de décomposition de la voie d'exposition définie n'est pas la voie de décomposition finale de l'exposition. La valeur maximale/petite réelle de chaque composant d'exposition final du système est déterminée par la combinaison du nœud de décomposition de l'exposition et de la valeur maximale/petite de la composante d'exposition configurée manuellement. Premièrement, la première correction de la valeur maximale/petite du nœud de la voie de décomposition de l'exposition, et lorsque la valeur maximale/petite du noeud ne dépasse pas la limite du SENSOR ou du FSI, la valeur maximale/petite du nœud demeure inchangée; Lorsque la valeur maximale/petite du noeud dépasse la limite du capteur ou du FSI, la valeur maximale/petite du noeud est assujettie à la limite du capteur ou du FSI. Lorsque la valeur maximale/minimum du composant d'exposition configuré manuellement est 0, la voie de décomposition effective de l'exposition finale est soumise à la voie de décomposition de la première correction; Lorsque la valeur maximale/petite du composant d'exposition configuré manuellement n'est pas 0 et que la valeur maximale/petite ne dépasse pas la limite du SENSOR ou du FSI, la voie de décomposition de l'exposition est corrigée pour la

<!-- Source EN PDF p.101; unit 1108 -->

Si la valeur maximale/petite de la composante d'exposition est fixée au-delà de la limite du capteur ou du FSI, la valeur maximale/petite de la composante d'exposition de la voie de décomposition de l'exposition sera soumise au résultat de la première correction. Si l'exposition des nœuds adjacents augmente, un seul composant d'exposition devrait augmenter et les autres fixes. La composante ajoutée détermine la stratégie d'attribution pour ce segment de la voie. Par exemple, si la composante de gain augmente et que les autres composants sont fixés, alors la stratégie de distribution de ce segment de la voie est acquise en premier.

<!-- Source EN PDF p.101; unit 1109 -->

356X ne supporte pas actuellement le gain numérique ISP, donc Frm0/1/2ispDGainDot sont invalides.

<!-- Source EN PDF p.101; unit 1110 -->

#### 6.7.4  Uapi_LinExpAttrV2_t {#674--uapi_linexpattrv2_t}

<!-- Source EN PDF p.101; unit 1111 -->

Description

<!-- Source EN PDF p.101; unit 1112 -->

Définir les paramètres d'ajustement linéaire de l'exposition AE.

<!-- Source EN PDF p.101; unit 1113 -->

Définition

<!-- Source EN PDF p.101; unit 1114 -->

```text
 typedef struct CalibDb_LinearAE_AttrV2_s {
     uint8_t RawStatsEn;
     float ToleranceIn;
     float ToleranceOut;
     float Evbias;
     CalibDb_AeStrategyModeV2_t      StrategyMode;
     CalibDb_LinExpInitExpV2_t       InitExp;
     CalibDb_LinAeRoute_AttrV2_t     Route;
     CalibDb_AecDynamicSetpointV2_t  DySetpoint;
     CalibDb_AecBacklightV2_t        BackLightCtrl;
     CalibDb_AecOverExpCtrlV2_t OverExpCtrl;
 } CalibDb_LinearAE_AttrV2_t;
 typedef struct Uapi_LinExpAttrV2_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_LinearAE_AttrV2_t     Params;
 } Uapi_LinExpAttrV2_t;
```

<!-- Source EN PDF p.101; unit 1115 -->

Membre

<!-- Source EN PDF p.102; unit 1116 -->

| Nom du membre | Descriptif |
|---|---|
| Statistiques brutes | L'exposition linéaire est activée en utilisant la fonction de luminance statistique du domaine Raw |
| EvBias | Pour ajuster l'exposition automatique, l'écart en pourcentage du montant de l'exposition est de % La plage de valeurs de référence est [-200, +200] |
| Tolérance en/hors | La tolérance de la luminosité de l'image lors du réglage de l'exposition automatique. L'unité est % et la plage de valeurs est [0,100] |
| StratégieMode | Mode de stratégie d'exposition automatique, priorité de mise en évidence ou priorité de faible luminosité [inactive temporairement] |
| DySetpoint | L'attribut de la valeur de luminosité de la cible dynamique du réglage automatique de l'exposition, qui change dynamiquement avec la quantité d'exposition |
| BackLightCtrl | Paramètres de la fonction de compensation du rétroéclairage |
| SurExpCtrl | Paramètres de la fonction suppression de la lumière lumineuse lumineuse |

<!-- Source EN PDF p.102; unit 1117 -->

Précautions

<!-- Source EN PDF p.102; unit 1118 -->

EvBias pour le réglage fin (SetPoint/IRSetPoint) des valeurs de luminance cible (fixées/dynamiques) dans des scénarios spéciaux. La vraie luminosité effective de la cible est (SetPoint)\*[1+abs(EvBias)/100]^[EvBias/abs(EvBias)]. Si EvBias=100 est défini, la luminosité de la cible est deux fois plus élevée que le paramètre par défaut. Lorsque EvBias=-100, la luminosité de la cible est de 1/2 du paramètre par défaut.

<!-- Source EN PDF p.102; unit 1119 -->

La tolérance de la luminosité de l'écran AE est la tolérance, et lorsque l'AE converge, la valeur de luminosité B doit être comprise dans la plage de [Luminosité réelle effective de la cible X(1-Tolérance/100), véritable Luminance effective de la cible X(1+Tolérance/100)]. Le réglage ToleranceIn/Out est grand, ce qui affectera la vitesse de réponse de l'AE d'une part, et la valeur EvBias de l'autre. Lorsque la valeur d'intervalle de l'ajustement EvBias est inférieure à ToleranceIn/Out, il peut entraîner le réglage de la luminosité de ne pas prendre effet.

<!-- Source EN PDF p.102; unit 1120 -->

StrategyMode est actuellement invalide.

<!-- Source EN PDF p.102; unit 1121 -->

Type de données

<!-- Source EN PDF p.102; unit 1122 -->

CalibDb_AecDynamicSetpointV2_t

<!-- Source EN PDF p.102; unit 1123 -->

CalibDb_AecBacklightV2_t

<!-- Source EN PDF p.102; unit 1124 -->

CalibDb_AecOverExpCtrlV2_t

<!-- Source EN PDF p.102; unit 1125 -->

6.7.4.1  CalibDb_AecDynamicSetpointV2_t

<!-- Source EN PDF p.102; unit 1126 -->

Description Définition des valeurs de cible dynamique AE.

<!-- Source EN PDF p.102; unit 1127 -->

Définition

<!-- Source EN PDF p.102; unit 1128 -->

```text
 typedef struct CalibDb_AecDynamicSetpointV2_s {
     float* ExpLevel;
     int ExpLevel_len;
     float* DySetpoint;
     int DySetpoint_len;
 } CalibDb_AecDynamicSetpointV2_t;
```

<!-- Source EN PDF p.103; unit 1129 -->

Membre

<!-- Source EN PDF p.103; unit 1130 -->

| Nom du membre | Descriptif |
|---|---|
| Déplacement | Attribut d'exposition dynamique, valeur du noeud est la valeur d'exposition courante, le nombre de nœuds n'est pas limité, il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse. |
| DySetpoint | L'attribut de valeur de luminosité de la cible dynamique, la valeur de nœud change dynamiquement avec la quantité d'exposition, plus la valeur de noeud d'exposition est grande, plus la valeur de nœud de luminosité de la cible est petite et correspond au noeud d'exposition unique. Le nombre de nœuds n'est pas limité, il doit être cohérent avec le nombre de nœuds ExpLevel, il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse. |

<!-- Source EN PDF p.103; unit 1131 -->

#### 6.7.5  Uapi_HdrExpAttrV2_t {#675--uapi_hdrexpattrv2_t}

<!-- Source EN PDF p.103; unit 1132 -->

Description Définition des paramètres de débogue d'exposition à AE HDR.

<!-- Source EN PDF p.103; unit 1133 -->

Définition

<!-- Source EN PDF p.103; unit 1134 -->

```text
 typedef struct CalibDb_HdrAE_AttrV2_s {
     float ToleranceIn;
     float ToleranceOut;
     float Evbias;
     CalibDb_AeStrategyModeV2_t StrategyMode;
     float LumaDistTh; //used for area-growing
     CalibDb_HdrExpInitExpV2_t InitExp;
     CalibDb_HdrAeRoute_AttrV2_t Route;
     CalibDb_ExpRatioCtrlV2_t ExpRatioCtrl;
     CalibDb_LongFrmCtrlV2_t LongFrmMode;
     CalibDb_LfrmCtrlV2_t LframeCtrl;
     CalibDb_MfrmCtrlV2_t MframeCtrl;
     CalibDb_SfrmCtrlV2_t SframeCtrl;
 } CalibDb_HdrAE_AttrV2_t;
 typedef struct Uapi_HdrExpAttrV2_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_HdrAE_AttrV2_t        Params;
 } Uapi_HdrExpAttrV2_t;
```

<!-- Source EN PDF p.103; unit 1135 -->

Membre

<!-- Source EN PDF p.104; unit 1136 -->

| Nom du membre | Descriptif |
|---|---|
| Tolérance en/hors | La tolérance de la luminosité de l'image lors du réglage de l'exposition automatique. L'unité est % et la plage de valeurs est [0,100] |
| LongfrmMode | Paramètre en mode frame long |
| StratégieMode | Mode de stratégie d'exposition automatique, priorité de mise en évidence ou priorité de faible luminosité (AECV2_STRATEGY_MODE_LOWLIGHT_PRIOR/AECV2_STRATEGY_MODE_HIGHLIGHT_PRIOR) |
| Evbias | Pour ajuster l'exposition automatique, l'écart en pourcentage du montant de l'exposition est de % La plage de valeurs de référence est [-200, +200] |
| ExpRatioCtrl | Module de contrôle du rapport d'exposition HdrAE, valable uniquement en mode HDR |
| LframeCtrl | Paramètres de contrôle de cadre long |
| MframeCtrl | Paramètre de contrôle de cadre moyen, valable uniquement en mode HDR 3 |
| SframeCtrl | Paramètres de contrôle de cadre court |

<!-- Source EN PDF p.104; unit 1137 -->

Type de données

<!-- Source EN PDF p.104; unit 1138 -->

CalibDb_LFrameCtrlV2_t

<!-- Source EN PDF p.104; unit 1139 -->

CalibDb_MFrameCtrlV2_t

<!-- Source EN PDF p.104; unit 1140 -->

CalibDb_SFrameCtrlV2_t

<!-- Source EN PDF p.104; unit 1141 -->

#### 6.7.6  Uapi_IrisAttrV2_t {#676--uapi_irisattrv2_t}

<!-- Source EN PDF p.104; unit 1142 -->

Description

<!-- Source EN PDF p.104; unit 1143 -->

Paramètres de contrôle d'ouverture.

<!-- Source EN PDF p.104; unit 1144 -->

Définition

<!-- Source EN PDF p.104; unit 1145 -->

```text
 typedef struct CalibDb_AecIrisCtrlV2_s {
     uint8_t Enable;
     CalibDb_IrisTypeV2_t IrisType;
     RKAiqOPMode_t IrisOpType;
     CalibDb_MIris_AttrV2_t ManualAttr;
     CalibDb_PIris_AttrV2_t PIrisAttr;
     CalibDb_DCIris_AttrV2_t DCIrisAttr;
 } CalibDb_AecIrisCtrlV2_t;
 typedef struct Uapi_IrisAttrV2_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_AecIrisCtrlV2_t       Params;
 } Uapi_IrisAttrV2_t;
```

<!-- Source EN PDF p.104; unit 1146 -->

Membre

<!-- Source EN PDF p.105; unit 1147 -->

| Nom du membre | Descriptif |
|---|---|
| Activer | Fonction de contrôle automatique de l'iris activée |
| Type d'iris | Type d'ouverture, P (c.-à-d. Ouverture de l'iris P) ou DC (c'est-à-dire Ouverture DC-iris) |
| Type d'option | Mode de commande d'ouverture: divisé en mode automatique (RK_AIQ_OP_MODE_AUTO) / mode manuel (RK_AIQ_OP_MODE_MANUAL) |
| ManuelAttr | Paramètres d'ouverture manuelle |
| PIrisAttr | Paramètre de l'attribut P-ouverture |
| DCIrisAttr | Paramètres des propriétés d'ouverture DC |

<!-- Source EN PDF p.105; unit 1148 -->

6.7.6.1  CalibDb_MIris_AttrV2_t

<!-- Source EN PDF p.105; unit 1149 -->

Description

<!-- Source EN PDF p.105; unit 1150 -->

Paramètres d'ouverture manuelle.

<!-- Source EN PDF p.105; unit 1151 -->

Définition

<!-- Source EN PDF p.105; unit 1152 -->

```text
 typedef struct CalibDb_MIris_AttrV2_s {
     int PIrisGainValue;
     int DCIrisHoldValue;
 } CalibDb_MIris_AttrV2_t;
```

<!-- Source EN PDF p.105; unit 1153 -->

Membre

<!-- Source EN PDF p.105; unit 1154 -->

| Nom du membre | Descriptif |
|---|---|
| PIrisGainValue | Valeur de gain équivalente à l'ouverture P manuelle, valeur de paramètre limitée par le dispositif d'ouverture P, la plage de valeurs est [1 1024] |
| DCIrisHoldValue | Valeur de la valeur de la valeur de l'ouverture DC, valeur du paramètre est liée à un périphérique d'ouverture DC, la plage de valeurs est [0,100] |

<!-- Source EN PDF p.105; unit 1155 -->

Précautions

<!-- Source EN PDF p.105; unit 1156 -->

IrisOpType = RK_AIQ_OP_MODE_MANUAL, ouverture manuelle activée. Lorsque le type d'ouverture est P- ouverture, seul PirisGainValue est valide; Lorsque le type d'ouverture est DC ouverture, seul DCIrisHoldValue est valide.

<!-- Source EN PDF p.105; unit 1157 -->

DCIrisHoldValue, réglez directement la valeur du cycle de travail PWM du moteur en mode manuel, la plage de valeurs [0,100]. Si la valeur HoldValue est définie en mode manuel (c'est-à-dire la valeur dans la gamme de ClosePwmDuty à OpenPwmDuty en AecIrisCtrl), l'ouverture DC reste à la taille courante; Si la valeur est supérieure à OpenPwmDuty, l'ouverture est activée et plus la valeur est grande, plus la vitesse d'ouverture est grande; Si la valeur est inférieure à ClosePwmDuty, l'ouverture est désactivée et plus la valeur est petite, plus la vitesse de fermeture est grande.

<!-- Source EN PDF p.106; unit 1158 -->

6.7.6.2  CalibDb_PIris_AttrV2_t

<!-- Source EN PDF p.106; unit 1159 -->

Description

<!-- Source EN PDF p.106; unit 1160 -->

Paramètre d'attribut d'ouverture P.

<!-- Source EN PDF p.106; unit 1161 -->

Définition

<!-- Source EN PDF p.106; unit 1162 -->

```text
 #define AEC_PIRIS_STAP_TABLE_MAX (1024)
 typedef struct CalibDb_PIris_AttrV2_s {
     uint16_t              TotalStep;
     uint16_t              EffcStep;
     bool                  ZeroIsMax;
     uint16_t              StepTable[AEC_PIRIS_STAP_TABLE_MAX];
 } CalibDb_PIris_AttrV2_t;
```

<!-- Source EN PDF p.106; unit 1163 -->

Membre

<!-- Source EN PDF p.106; unit 1164 -->

| Nom du membre | Descriptif |
|---|---|
| TotalÉtape | Le nombre total d'étapes du moteur P-iris stepper, la taille spécifique est liée à la lentille P-iris. |
| Étape d'effc | Nombre d'étapes disponibles pour le moteur à pas P-iris, la taille spécifique est liée à la lentille P-iris |
| ZéroIsMax | Si le moteur pas à pas P-iris correspond à la position d'ouverture maximale, la valeur spécifique est liée à la lentille P-iris. Cette valeur est 0, ce qui signifie que lorsque la position du moteur de pas est step0, l'ouverture est tournée au minimum; La valeur est 1, ce qui signifie que lorsque la position du moteur de pas stepper est step0, l'ouverture est tournée au maximum. |
| Tableau des étapes | Tableau de correspondance de la position du moteur à pas P-iris à l'équivalent gain de l'ouverture, la valeur spécifique est liée à la lentille P-iris |

<!-- Source EN PDF p.106; unit 1165 -->

6.7.6.3  CalibDb_DCIris_AttrV2_t

<!-- Source EN PDF p.106; unit 1166 -->

Description

<!-- Source EN PDF p.106; unit 1167 -->

Propriété d'ouverture DC.

<!-- Source EN PDF p.106; unit 1168 -->

Définition

<!-- Source EN PDF p.106; unit 1169 -->

```text
 typedef struct CalibDb_DCIris_AttrV2_s {
     float       Kp;
     float       Ki;
     float       Kd;
     int         MinPwmDuty;
     int         MaxPwmDuty;
     int         OpenPwmDuty;
     int         ClosePwmDuty;
 } CalibDb_DCIris_AttrV2_t;
```

<!-- Source EN PDF p.107; unit 1170 -->

Membre

<!-- Source EN PDF p.107; unit 1171 -->

| Nom du membre | Descriptif |
|---|---|
| Kp | Un facteur d'échelle qui limite la vitesse de commutation de l'ouverture changeant radicalement le cercle temporel, plus la valeur est grande, plus l'ouverture lumineuse change lentement le cercle temporel s'ouvre et se ferme. Si cette valeur est trop élevée, le freinage du processus de réglage sera en avance, ce qui entraînera un temps de réglage trop long; Si cette valeur est trop faible, le freinage sera en retard pendant le processus de réglage, ce qui entraînera une augmentation du dépassement. Le réglage raisonnable de cette valeur est lié aux caractéristiques de la lentille et du circuit DC-iris. La valeur recommandée est de 0,5. La plage de valeurs est [0,1]. |
| Ki | Le coefficient d'intégration qui ajuste la vitesse de commutation de l'ouverture, plus l'ouverture est grande, plus la vitesse à laquelle l'ouverture s'ouvre et se ferme est grande. Cette valeur est trop grande, et il est facile de dépasser et de provoquer une oscillation; Si cette valeur est trop petite, les oscillations ont tendance à se produire lorsque la vitesse de réglage de l'ouverture est plus lente et que la luminosité ambiante change fortement. La valeur recommandée est de 0,2. La plage de valeurs est [0,1]. |
| Kd | Un coefficient différentiel qui ajuste la vitesse de commutation de l'ouverture, plus la valeur est grande, plus la vitesse à laquelle l'ouverture s'ouvre et se ferme est grande. La valeur recommandée est 0,3. La plage de valeurs est [0,1]. |
| MinPwmDuty | Cycle d'essai minimal de la MFP, la taille spécifique est liée aux caractéristiques de la lentille et du circuit DC-iris, en %. Plus la valeur est petite, plus l'ouverture supportée se ferme rapidement, mais a tendance à provoquer une oscillation de l'ouverture. La plage de valeurs est [0,100], et la valeur par défaut est 0. |
| MaxPwmDuty | Le cycle de travail maximal du MFP, la taille spécifique est liée aux caractéristiques de la lentille et du circuit DC-iris, en %. Une valeur plus élevée ouvre l'ouverture supportée plus rapidement, et une valeur trop petite peut faire sortir la commande d'ouverture avant que l'ouverture maximale soit atteinte. La plage de valeurs est [0,100], et la valeur par défaut est 100. |
| OpenPwmDuty | Seuil du cycle de travail PWM lorsque l'ouverture est ouverte, ouverture lorsque le cycle de travail PWM d'ouverture est supérieur à OpenPwmDuty (non inclus). La taille spécifique est liée à la lentille DC-iris et est en %. |
| FermerPwmDuty | Seuil du cycle de service de la MFP lorsque l'ouverture est désactivée, ouverture désactivée lorsque le cycle de service de la MFP est inférieur (non inclus) ClosePwmDuty. La taille spécifique est liée à la lentille DC- iris et est en %. |

<!-- Source EN PDF p.107; unit 1172 -->

Précautions

<!-- Source EN PDF p.107; unit 1173 -->

Lorsque la fonction auto iris est désactivée, pour l'ouverture DC-iris, elle sera activée au maximum par défaut; Pour l'ouverture P-iris, la position du moteur de pas correspondant à l'ouverture maximale est activée par défaut. Si vous souhaitez modifier la position d'ouverture ci-dessus, vous pouvez modifier InitPIrisGainValue et InitDCIrisDutyValue dans le module AecInitValue.

<!-- Source EN PDF p.107; unit 1174 -->

Le débit de contrôle de base de l'algorithme automatique d'iris Airis est le suivant:

<!-- Source EN PDF p.107; unit 1175 -->

Pour les objectifs DC-iris, Airis contrôle la taille de l'ouverture de la lentille DC-iris en fonction de l'écart de la luminosité du courant par rapport à la luminosité cible. Lorsque l'exposition atteint la valeur minimale et que la luminosité actuelle dépasse la plage de tolérance de luminosité cible, le contrôle AE sera éliminé, et le temps d'exposition et le gain d'exposition seront fixés et entrer dans la plage de contrôle AIRIS. Si la luminosité de l'écran est stable et que le PWM est de service

<!-- Source EN PDF p.108; unit 1176 -->

de DC-iris est plus grand que OpenPwmDuty, l'ouverture du courant est considérée comme ayant atteint le maximum, et le contrôle d'ouverture Airis est retiré, et le contrôle est remis à AE.

<!-- Source EN PDF p.108; unit 1177 -->

Pour les lentilles P-iris, le contrôle d'ouverture est effectué via le module AecRoute. La taille d'ouverture de la lentille P-iris est convertie en gain équivalent et participe au calcul de décomposition de l'exposition.

<!-- Source EN PDF p.108; unit 1178 -->

La position du moteur de l'escalier P-iris et le tableau de correspondance de gain d'ouverture équivalent StepTable est généralement faite selon la correspondance entre la position du moteur de l'escalier et l'ouverture fournie par les fabricants de lentilles. Le contrôle de P-iris est contrôlé par le module AecRoute d'AE, qui convertit la taille de l'ouverture en gain équivalent, de sorte que le contrôle de P-iris doit avoir une bonne linéarité. Le gain équivalent va de [1 1024], avec un gain équivalent de 1024 pour F1.0, un gain équivalent de 512 pour F1.4, et ainsi de suite, un gain équivalent de 1 pour F32.0. Lors de la fabrication d'une table, il est nécessaire de convertir l'ouverture d'ouverture correspondant à la position du moteur de l'escalier à l'équivalent gain, de la remplir dans la Table de marche et de la fixer à incrément selon la position du moteur de l'escalier (c'est-à-dire l'étape0, l'étape1...). stepN.

<!-- Source EN PDF p.108; unit 1179 -->

TotalStep représente le nombre total d'étapes du moteur à pas P-iris, et la taille spécifique est liée à la lentille P-iris. EffcStep indique le nombre d'étapes disponibles pour les moteurs à pas P-iris, qui est généralement inférieur à TotalStep. Puisque la position près de l'extrémité fermée de l'ouverture a une grande erreur dans la valeur correspondant au gain équivalent, et que les oscillations sont susceptibles de se produire lors du réglage de l'iris, la position de l'étape près de l'extrémité fermée de l'ouverture n'est généralement pas utilisée.

<!-- Source EN PDF p.108; unit 1180 -->

Le tableau 4-1 est un tableau correspondant à la position du moteur à pas P-iris par rapport à l'ouverture d'ouverture et au gain équivalent, et il est donné par exemple dans ce tableau pour illustrer comment régler la table à pas. La correspondance entre l'étape de la position du moteur et la zone d'ouverture dans les colonnes 1-2 et 4-5 du tableau 4-1 est fournie par un fabricant de lentilles. La lentille P-iris a un réglage moteur pas à pas de 81 marches, avec la plus grande ouverture à pas 0 et une ouverture maximale nominale de 1,4. Un certain nombre d'ouvertures de 1,4 correspond à un gain équivalent de 512, donc le gain équivalent à l'étape 0 est de 512. Le gain équivalent correspondant aux autres zones d'ouverture, en prenant ici l'étape 3 comme exemple, est calculé comme suit : la zone d'ouverture de l'étape 3 est de 195.869 et le gain équivalent correspondant = 512\* (195.869/201.062)=499(arrondi). Par analogie, les valeurs de gain équivalentes correspondant aux positions d'autres moteurs pas à pas peuvent également être calculées à partir de cela. On peut voir dans le tableau 1-1 que lorsque la position du moteur de la passeuse est proche de l'extrémité fermée, la zone d'ouverture correspondante est très petite et que la différence par rapport à la plus grande zone d'ouverture peut être de milliers de fois, et que l'erreur de gain équivalente correspondante est importante, il est donc recommandé de ne pas utiliser la position du moteur de la passeuse près de l'extrémité fermée de l'ouverture, de manière à ne pas provoquer d'oscillation d'exposition en raison d'erreurs. Le gain équivalent correspondant à chaque position du moteur de la table est incrémenté en fonction de la position du moteur de la table (c.-à-d., étape0, étape1...). stepN) est rempli dans la table des étapes.

<!-- Source EN PDF p.108; unit 1181 -->

Les valeurs de DC-iris OpenPwmDuty et ClosePwmDuty doivent être mesurées et sont liées aux objectifs DC-iris. Pour certains objectifs, lorsque le cycle de travail PWM est supérieur à OpenPwmDuty, l'ouverture effectue une opération ouverte; Lorsque le cycle de travail PWM est inférieur à OpenPwmDuty, l'ouverture effectue une opération fermée; Lorsque le cycle de travail PWM est supérieur ou égal à ClosePwmDuty et inférieur ou égal à OpenPwmDuty, l'ouverture est stable à la position actuelle, et les valeurs dans cet intervalle sont HoldValue. En outre, il y a des lentilles, et il n'y a qu'un seuil de l'interrupteur d'ouverture, c'est-à-dire que lorsque le cycle de travail du PWM est supérieur à ce seuil, l'ouverture effectue une opération ouverte; Lorsque le cycle de travail du PWM est inférieur à ce seuil, l'ouverture effectue une opération hors tension; Lorsque le cycle de travail du PWM est égal à ce seuil, l'ouverture se stabilise à la position actuelle, qui est HoldValue. Dans ce cas, vous pouvez faire ClosePwmDuty = OpenPwmDuty = HoldValue.

<!-- Source EN PDF p.108; unit 1182 -->

Le paramètre mode manuel de l'ouverture est compatible avec le mode d'exposition manuel. Lorsque vous devez utiliser la fonction manuelle iris, définissez le mode AecOpType en mode manuel et activez le paramètre ManualIrisEn dans le module AecManualCtrl. Lorsque IrisType est P-iris, seul PirisGainValue est valide; Quand IrisType est P-iris, seul DCIrisValue est valide.

<!-- Source EN PDF p.109; unit 1183 -->

Tableau 4-1 Position du moteur à pas P-iris et ouverture d'ouverture et tableau de correspondance des gains équivalents

<!-- Source EN PDF p.110; unit 1184 -->

| Étape | Zone d'ouverture (mm2) | Gain équivalent | Étape | Zone d'ouverture (mm2) | Gain équivalent |
|---|---|---|---|---|---|
| 0 | 201.062 | 512 | 41 | 56.653 | 144 |
| 1 | 200.759 | 511 | 42 | 53.438 | 136 |
| 2 | 198.583 | 506 | 43 | 50.282 | 128 |
| 3 | 195.869 | 499 | 44 | 47.188 | 120 |
| 4 | 192.879 | 491 | 45 | 44.159 | 112 |
| 5 | 189.677 | 483 | 46 | 41.197 | 105 |
| 6 | 186.293 | 474 | 47 | 38.307 | 98 |
| 7 | 182.744 | 465 | 48 | 35.49 | 90 |
| 8 | 179.035 | 456 | 49 | 32.751 | 83 |
| 9 | 175.271 | 446 | 50 | 30.093 | 77 |
| 10 | 171.484 | 437 | 51 | 27.519 | 70 |
| 11 | 167.681 | 427 | 52 | 25.034 | 64 |
| 12 | 163.865 | 417 | 53 | 22.642 | 58 |
| 13 | 160.036 | 408 | 54 | 20.347 | 52 |
| 14 | 156.198 | 398 | 55 | 18.154 | 46 |
| 15 | 152.351 | 388 | 56 | 16.068 | 41 |
| 16 | 148.499 | 378 | 57 | 14.096 | 36 |
| 17 | 144.642 | 368 | 58 | 12.245 | 31 |
| 18 | 140.783 | 359 | 59 | 10.522 | 27 |
| 19 | 136.925 | 349 | 60 | 8.935 | 23 |
| 20 | 133.069 | 339 | 61 | 7.484 | 19 |
| 21 | 129.217 | 329 | 62 | 6.169 | 16 |
| 22 | 125.371 | 319 | 63 | 4.987 | 13 |
| 23 | 121.535 | 309 | 64 | 3.936 | 10 |
| 24 | 117.709 | 300 | 65 | 3.014 | 8 |
| 25 | 113.897 | 290 | 66 | 2.22 | 6 |
| 26 | 110.1 | 280 | 67 | 1.55 | 4 |
| 27 | 106.321 | 271 | 68 | 1.003 | 3 |
| 28 | 102.562 | 261 | 69 | 0.577 | 1 |

<!-- Source EN PDF p.111; unit 1185 -->

| Étape | Zone d'ouverture (mm2) | Gain équivalent | Étape | Zone d'ouverture (mm2) | Gain équivalent |
|---|---|---|---|---|---|
| 29 | 98.826 | 252 | 70 | 0.268 | 1 |
| 30 | 95.115 | 242 | 71 | 0.075 | 0 |
| 31 | 91.431 | 233 | 72 | fermer | 0 |
| 32 | 87.777 | 224 | 73 | fermer | 0 |
| 33 | 84.156 | 214 | 74 | fermer | 0 |
| 34 | 80.569 | 205 | 75 | fermer | 0 |
| 35 | 77.02 | 196 | 76 | fermer | 0 |
| 36 | 73.51 | 187 | 77 | fermer | 0 |
| 37 | 70.043 | 178 | 78 | fermer | 0 |
| 38 | 66.621 | 170 | 79 | fermer | 0 |
| 39 | 63.247 | 161 | 80 | fermer | 0 |
| 40 | 59.923 | 153 |  |  |  |

<!-- Source EN PDF p.111; unit 1186 -->

#### 6.7.7  Uapi_ExpWin_t {#677--uapi_expwin_t}

<!-- Source EN PDF p.111; unit 1187 -->

Description Définition des paramètres de la fenêtre de propriétés des statistiques AE.

<!-- Source EN PDF p.111; unit 1188 -->

Définition

<!-- Source EN PDF p.111; unit 1189 -->

```text
 typedef struct window {
     uint16_t h_offs;
     uint16_t v_offs;
     uint16_t h_size;
     uint16_t v_size;
 } window_t;
 typedef struct Uapi_ExpWin_s {
   rk_aiq_uapi_sync_t            sync;
   window                        Params;
 } Uapi_ExpWin_t;
```

<!-- Source EN PDF p.111; unit 1190 -->

Membre

<!-- Source EN PDF p.112; unit 1191 -->

| Nom du membre | Descriptif |
|---|---|
| h_offs | La valeur de décalage horizontal du coin supérieur gauche de la fenêtre par rapport à l'origine de la coordonnée, où l'origine de la coordonnée se réfère au coin supérieur gauche de la zone photosensible du capteur |
| v_offs | La valeur de décalage vertical du coin supérieur gauche de la fenêtre par rapport à l'origine des coordonnées, où l'origine des coordonnées se réfère au coin supérieur gauche de la zone sensible du capteur |
| h_size | Dimensions horizontales de la fenêtre |
| v_size | Dimension verticale de la fenêtre |

<!-- Source EN PDF p.112; unit 1192 -->

#### 6.7.8  Uapi_ExpQueryInfo_t {#678--uapi_expqueryinfo_t}

<!-- Source EN PDF p.112; unit 1193 -->

-Description -Définit les requêtes de paramètres d'exposition AE.

<!-- Source EN PDF p.112; unit 1194 -->

Définition

<!-- Source EN PDF p.112; unit 1195 -->

```text
 typedef struct Uapi_ExpQueryInfo_s {
     bool              IsConverged;
     bool              IsExpMax;
     float             LumaDeviation;
     float             HdrLumaDeviation[3];
     float             MeanLuma;
     float             HdrMeanLuma[3];
     float             GlobalEnvLux;
     float             BlockEnvLux[ISP2_RAWAE_WINNUM_MAX];
     RKAiqAecExpInfo_t CurExpInfo;
     unsigned short    Piris;
     float             LinePeriodsPerField;
     float             PixelPeriodsPerLine;
     float             PixelClockFreqMHZ;
 } Uapi_ExpQueryInfo_t;
```

<!-- Source EN PDF p.112; unit 1196 -->

Membre

<!-- Source EN PDF p.113; unit 1197 -->

| Nom du membre | Descriptif |
|---|---|
| Est-ce que c'est convergé? | Indique si l'exposition automatique converge |
| EstExpMax | Indique si l'exposition aux FSI est maximale |
| Déviation par le luma | En mode linéaire, la différence entre la valeur cible de l'AEC et la luminosité réelle de l'image, une valeur positive indique que la luminosité réelle est supérieure à la luminosité cible, une valeur négative indique que la luminosité réelle est inférieure à la luminosité cible, et une valeur 0 indique que la luminosité réelle de la valeur cible se situe dans la plage de tolérance de la valeur cible |
| Déviation de HdrLuma | En mode HDR, la différence entre la luminosité cible de chaque cadre et la luminosité réelle de chaque cadre est positive, ce qui indique que la luminosité réelle est supérieure à la luminosité cible, une valeur négative indique que la luminosité réelle est inférieure à la luminosité cible, et une valeur 0 indique que la luminosité réelle est dans la plage de tolérance de la valeur cible. En mode 2 images, seuls 0 et 1 sont valables pour les cadres courts et longs, respectivement, et en mode 3 images, 0-2 sont valables pour les cadres courts, moyens et longs, respectivement. |
| Luma moyen | En mode linéaire, la luminosité moyenne de l'image actuelle |
| HdrMeanLuma | En mode HDR, la luminosité moyenne du cadre courant dans chaque cadre. Dans le mode 2-frame, seuls les membres 0 et 1 du tableau sont valides, indiquant respectivement des cadres courts et longs, et en mode 3-frame, tous les membres du tableau sont valides, représentant respectivement des cadres courts, moyens et longs, |
| CurExpInfo | Les paramètres d'exposition actuels, y compris le temps d'exposition du capteur et la valeur de gain d'exposition du capteur. Selon le mode d'exposition, il est divisé en deux ensembles de paramètres d'exposition : LinearExp et HdrExp[3]. |
| Piris | Ouverture |
| Périodes de ligne par domaine | capteur VTS |
| PixelPériodesPerLine | capteur HTS |
| PixelClockFrekMHZ | Fréquence des pixel de l'horloge du capteur (en mégahertz) |

<!-- Source EN PDF p.114; unit 1198 -->

### 6.8 Emplacement du problème et méthode de débogage {#68---common-problem-location-and-debug-method}

<!-- Source EN PDF p.114; unit 1199 -->

Si des problèmes tels que le clignotement de luminosité d'écran, le dépassement ou la luminosité ne répondant pas aux attentes se produisent, il est recommandé de saisir l'AE LOG de la scène problématique pour l'analyse, qui peut aider à localiser rapidement le problème et améliorer l'efficacité du travail.

<!-- Source EN PDF p.114; unit 1200 -->

#### 6.8.1 Fonction d ' essai synchrone des statistiques de l ' exposition {#681--exposure-statistics-synchronous-test-function}

<!-- Source EN PDF p.114; unit 1201 -->

Avant de calibrer le module ISP, le pilote ou le personnel d'accord doit remplir le paramètre SensorInfo dans le XML de débogage IQ. Ce module comporte le réglage des paramètres d'exposition, tels que les réglages incorrects peuvent causer des erreurs d'exposition, des flétrissements et d'autres phénomènes. Il est recommandé qu'après avoir configuré le paramètre sensorinfo, active la fonction SyncTest pour l'auto-test. SensorInfo paramètre signification description se référer à Rockchip_Tuning_Guide_ISP30.

<!-- Source EN PDF p.114; unit 1202 -->

La fonction SyncTest peut vérifier si le temps d'exposition et le gain d'exposition du capteur, ainsi que le nombre de trames efficaces de commutation de DCG sont corrects en fixant cycliquement des groupes N de différentes valeurs d'exposition, et peut également être utilisé pour tester la linéarité de l'exposition, afin de confirmer si la formule de conversion de valeur du registre et les paramètres connexes du temps d'exposition et du gain d'exposition sont corrects.

<!-- Source EN PDF p.114; unit 1203 -->

Les paramètres de la fonction SyncTest sont décrits comme suit:

<!-- Source EN PDF p.114; unit 1204 -->

Description

<!-- Source EN PDF p.114; unit 1205 -->

La fonction d'essai synchrone de l'exposition et les statistiques permettent de déterminer le réglage cyclique des groupes N de différentes valeurs d'exposition en fonction du nombre de cadres à un intervalle donné, qui est utilisé pour déboguer et vérifier si le nombre effectif de cadres de composants d'exposition (temps d'exposition, gain d'exposition) et les paramètres d'exposition du capteur sont corrects.

<!-- Source EN PDF p.114; unit 1206 -->

Membre

<!-- Source EN PDF p.114; unit 1207 -->

| Nom du membre | Descriptif |
|---|---|
| Activer | Permet de tester simultanément l'exposition et les statistiques |
| Moyenne | Nombre de cadres entre les changements d'exposition |
| AlterExp | Paramètres de commutation d'exposition |

<!-- Source EN PDF p.114; unit 1208 -->

AlterExp

<!-- Source EN PDF p.114; unit 1209 -->

Selon les différents modes, il est divisé en deux ensembles de paramètres : LinearAE et HdrAE.

<!-- Source EN PDF p.115; unit 1210 -->

| Nom du membre | Descriptif |
|---|---|
| Valeur | Valeur de temps d'exposition |
| Valeur du gain | Valeur du gain d'exposition |
| Valeur de l'ISPDgain | Valeur de gain numérique des FSI |
| DcgMode | Valeur du mode DCG |
| PIrisGainValue | Gain équivalent P-iris |

<!-- Source EN PDF p.115; unit 1211 -->

Si les paramètres sont correctement définis, l'exemple suivant est utilisé pour LOG (seule l'information clé dans LOG est interceptée). Le cadre rouge montre la position de commutation d'exposition, la luminosité visible n'a pas changé et correspond à la valeur d'exposition, il n'y a pas de retard ou de linéarité avancée, à ce moment-là, on peut juger fondamentalement que le paramètre sensorinfo est correctement défini.

<!-- Source EN PDF p.115; unit 1212 -->

![Figure technique originale — PDF p.115](/docs/rockchip-isp30-development/assets/en-p115-X1039.webp)

<!-- Source EN PDF p.115; unit 1213 -->

#### 6.8.2 Le flickering survient lorsque l'exposition change {#682--flickering-occurs-when-exposure-changes}

<!-- Source EN PDF p.115; unit 1214 -->

Il y a plusieurs raisons pour lesquelles le scintillement peut survenir lorsque l'exposition change :

<!-- Source EN PDF p.115; unit 1215 -->

(1) Le numéro de cadre des moments de gain et d'efficacité temporelle dans le module CISExpUpdate est erroné. Voici des exemples de LOGS courants (seules les lignes LOG par cadre sont interceptées) :

<!-- Source EN PDF p.115; unit 1216 -->

![Figure technique originale — PDF p.115](/docs/rockchip-isp30-development/assets/en-p115-X1040.webp)

<!-- Source EN PDF p.115; unit 1217 -->

Le cadre rouge est marqué par la position d'erreur de luminosité, et on peut voir que, lorsque l'exposition augmente ou diminue, la luminosité correspondante est opposée à la tendance de changement d'exposition. On peut observer que le changement soudain de luminance survient dans la deuxième période après que le temps d'exposition et l'exposition augmentent. La tendance à la variation de la luminosité est conforme à la tendance à la durée d'exposition, de sorte qu'on peut juger que le nombre effectif de gains et de temps est erroné et que la modification du temps d'exposition et du gain d'exposition ne prend pas effet en même temps, ce qui entraîne un décalage entre la luminosité et l'exposition. Vous pouvez résoudre ce problème en modifiant le nombre d'images dans le gain et le temps. Les problèmes ci-dessus peuvent être reproduits en utilisant syncTest d'AE

<!-- Source EN PDF p.116; unit 1218 -->

fonction, en définissant deux séries d'expositions (différentes expositions et temps d'exposition), et en les faisant basculer pour voir si le LOG peut savoir si elle est reproduite.

<!-- Source EN PDF p.116; unit 1219 -->

(2) L'oscillation de luminosité en allers et retours causée par les erreurs de conduite ne peut pas converger, se produit souvent dans les scènes de surlignement, exemples LOG communs sont comme suit (intercepter seulement la ligne LOG clé de chaque cadre)

<!-- Source EN PDF p.116; unit 1220 -->

![Figure technique originale — PDF p.116](/docs/rockchip-isp30-development/assets/en-p116-X1044.webp)

<!-- Source EN PDF p.116; unit 1221 -->

Comme le montre la figure, on peut observer que l'exposition oscille entre 59ms et 44ms, et en regardant la moyenne de luminosité correspondante de 59ms et 44ms, on constatera que le rapport de luminosité et le rapport d'exposition des deux a un écart important, et qu'il y a un problème de linéarité. La première étape exige la détection du lecteur du capteur, où la valeur du registre d'exposition est imprimée pour voir si la valeur du registre est conforme à l'exposition dans le journal. Le problème ci-dessus peut être reproduit en utilisant la fonction syncTest d'AE, en définissant plusieurs ensembles d'expositions (y compris celle en question), ce qui les fait basculer pour voir si la variation de luminosité correspondant à chaque cadre d'exposition dans LOG est linéaire.

<!-- Source EN PDF p.116; unit 1222 -->

![Figure technique originale — PDF p.116](/docs/rockchip-isp30-development/assets/en-p116-X1045.webp)

<!-- Source EN PDF p.116; unit 1223 -->

(3) Flickering causé par les modules suivants de l'AE, exemples LOG communs sont comme suit (intercepter uniquement les lignes LOG clés de chaque cadre):

<!-- Source EN PDF p.116; unit 1224 -->

![Figure technique originale — PDF p.116](/docs/rockchip-isp30-development/assets/en-p116-X1046.webp)

<!-- Source EN PDF p.117; unit 1225 -->

De LOG, on peut voir que pendant le déclin de SMEanLuma et MMeanLuma à gauche, la luminosité de la sortie du module TmoMeanluma a changé, et quand cela se produit, il est nécessaire de déboguer le module TMO.

<!-- Source EN PDF p.118; unit 1226 -->

## 7. AWB {#7---awb}

<!-- Source EN PDF p.118; unit 1227 -->

### 7.1 Aperçu général {#71---overview}

<!-- Source EN PDF p.118; unit 1228 -->

La fonction du module AWB est de compenser uniformément l'écart de couleur causé par l'environnement de température de couleur et l'écart du gain de canal de couleur inhérent à l'équipement de tir en modifiant le gain du canal de couleur de l'équipement de tir, de sorte que l'image obtenue peut refléter correctement la vraie couleur de l'objet.

<!-- Source EN PDF p.118; unit 1229 -->

### 7.2 Concepts importants {#72---important-concepts}

<!-- Source EN PDF p.118; unit 1230 -->

Température de couleur: La température de couleur est définie par le corps noir absolu, et lorsque le rayonnement de la source lumineuse est exactement le même que le rayonnement du corps noir absolu dans la zone visible, la température du corps noir est appelée température de couleur de la source lumineuse.

<!-- Source EN PDF p.118; unit 1231 -->

Balance blanche : Sous des sources lumineuses avec différentes températures de couleur, la réponse du blanc dans le capteur sera bleuâtre ou rougeâtre. L'algorithme de balance blanche ajuste l'intensité des trois canaux de couleur R, G et B pour faire apparaître le blanc de façon réaliste.

<!-- Source EN PDF p.118; unit 1232 -->

### 7.3 Description de la caractéristique {#73---description-of-the-feature}

<!-- Source EN PDF p.118; unit 1233 -->

Le module AWB se compose de deux parties: les statistiques d'information WB et l'algorithme de contrôle des politiques AWB.

<!-- Source EN PDF p.118; unit 1234 -->

### 7.4 Référence API au niveau des caractéristiques {#74---feature-level-api-reference}

<!-- Source EN PDF p.118; unit 1235 -->

#### 7.4.1  rk_aiq_uapi2_setWBMode {#741--rk_aiq_uapi2_setwbmode}

<!-- Source EN PDF p.118; unit 1236 -->

- Description -Déterminez le mode de fonctionnement de la balance blanche.

<!-- Source EN PDF p.118; unit 1237 -->

-Grammar

<!-- Source EN PDF p.118; unit 1238 -->

```text
 XCamReturn rk_aiq_uapi2_setWBMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.118; unit 1239 -->

-Paramètres

<!-- Source EN PDF p.118; unit 1240 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode d'exploitation de la balance blanche | Entrée |

<!-- Source EN PDF p.118; unit 1241 -->

Valeur de retour

<!-- Source EN PDF p.119; unit 1242 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.119; unit 1243 -->

Remarque

<!-- Source EN PDF p.119; unit 1244 -->

Si vous êtes configuré en mode manuel, la valeur de gain de balance blanche est contrôlée par le paramètre actuel de solde blanc manuel. Si vous devez changer de mode manuel tout en définissant une valeur de gain spécifique, vous pouvez utiliser l'interface rk_aiq_uapi2_setMWBGain.

<!-- Source EN PDF p.119; unit 1245 -->

[Exigences]

<!-- Source EN PDF p.119; unit 1246 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.119; unit 1247 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.119; unit 1248 -->

-Exemple

<!-- Source EN PDF p.119; unit 1249 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.119; unit 1250 -->

#### 7.4.2  rk_aiq_uapi2_getWBMode {#742--rk_aiq_uapi2_getwbmode}

<!-- Source EN PDF p.119; unit 1251 -->

Description Obtenir le mode de fonctionnement de la balance blanche.

<!-- Source EN PDF p.119; unit 1252 -->

-Grammar

<!-- Source EN PDF p.119; unit 1253 -->

```text
 XCamReturn rk_aiq_uapi2_getWBMode(const rk_aiq_sys_ctx_t* ctx, opMode_t *mode);
```

<!-- Source EN PDF p.119; unit 1254 -->

-Paramètres

<!-- Source EN PDF p.119; unit 1255 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode d'exploitation de la balance blanche | Sortie |

<!-- Source EN PDF p.119; unit 1256 -->

Valeur de retour

<!-- Source EN PDF p.119; unit 1257 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.119; unit 1258 -->

[Exigences]

<!-- Source EN PDF p.119; unit 1259 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.119; unit 1260 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.119; unit 1261 -->

-Exemple

<!-- Source EN PDF p.119; unit 1262 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.120; unit 1263 -->

#### 7.4.3  rk_aiq_uapi2_lockAWB {#743--rk_aiq_uapi2_lockawb}

<!-- Source EN PDF p.120; unit 1264 -->

-Description - Verrouille les paramètres de balance blanche actuels.

<!-- Source EN PDF p.120; unit 1265 -->

-Grammar

<!-- Source EN PDF p.120; unit 1266 -->

```text
 XCamReturn rk_aiq_uapi2_lockAWB(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.120; unit 1267 -->

-Paramètres

<!-- Source EN PDF p.120; unit 1268 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.120; unit 1269 -->

Valeur de retour

<!-- Source EN PDF p.120; unit 1270 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.120; unit 1271 -->

[Exigences]

<!-- Source EN PDF p.120; unit 1272 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.120; unit 1273 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.120; unit 1274 -->

-Exemple

<!-- Source EN PDF p.120; unit 1275 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.120; unit 1276 -->

#### 7.4.4  rk_aiq_uapi2_unlockAWB {#744--rk_aiq_uapi2_unlockawb}

<!-- Source EN PDF p.120; unit 1277 -->

Description Déverrouiller les paramètres de balance blanche verrouillés.

<!-- Source EN PDF p.120; unit 1278 -->

-Grammar

<!-- Source EN PDF p.120; unit 1279 -->

```text
 XCamReturn rk_aiq_uapi2_unlockAWB(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.120; unit 1280 -->

-Paramètres

<!-- Source EN PDF p.120; unit 1281 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.120; unit 1282 -->

Valeur de retour

<!-- Source EN PDF p.121; unit 1283 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.121; unit 1284 -->

[Exigences]

<!-- Source EN PDF p.121; unit 1285 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.121; unit 1286 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.121; unit 1287 -->

-Exemple

<!-- Source EN PDF p.121; unit 1288 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.121; unit 1289 -->

#### 7.4.5  rk_aiq_uapi2_setMWBScene {#745--rk_aiq_uapi2_setmwbscene}

<!-- Source EN PDF p.121; unit 1290 -->

- Description -Déterminez la scène de balance blanche.

<!-- Source EN PDF p.121; unit 1291 -->

-Grammar

<!-- Source EN PDF p.121; unit 1292 -->

```text
 XCamReturn rk_aiq_uapi2_setMWBScene(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_wb_scene_t scene);
```

<!-- Source EN PDF p.121; unit 1293 -->

-Paramètres

<!-- Source EN PDF p.121; unit 1294 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| scène | Scène d'équilibre blanc | Entrée |

<!-- Source EN PDF p.121; unit 1295 -->

Valeur de retour

<!-- Source EN PDF p.121; unit 1296 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.121; unit 1297 -->

[Exigences]

<!-- Source EN PDF p.121; unit 1298 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.121; unit 1299 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.121; unit 1300 -->

-Exemple

<!-- Source EN PDF p.121; unit 1301 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.122; unit 1302 -->

#### 7.4.6  rk_aiq_uapi2_getMWBScene {#746--rk_aiq_uapi2_getmwbscene}

<!-- Source EN PDF p.122; unit 1303 -->

Description Obtenir la scène de l'équilibre blanc.

<!-- Source EN PDF p.122; unit 1304 -->

-Grammar

<!-- Source EN PDF p.122; unit 1305 -->

```text
 XCamReturn rk_aiq_uapi2_getMWBScene(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_wb_scene_t *scene);
```

<!-- Source EN PDF p.122; unit 1306 -->

-Paramètres

<!-- Source EN PDF p.122; unit 1307 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| scène | Scène d'équilibre blanc | Sortie |

<!-- Source EN PDF p.122; unit 1308 -->

Valeur de retour

<!-- Source EN PDF p.122; unit 1309 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.122; unit 1310 -->

[Exigences]

<!-- Source EN PDF p.122; unit 1311 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.122; unit 1312 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.122; unit 1313 -->

-Exemple

<!-- Source EN PDF p.122; unit 1314 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.122; unit 1315 -->

#### 7.4.7  rk_aiq_uapi2_setMWBGain {#747--rk_aiq_uapi2_setmwbgain}

<!-- Source EN PDF p.122; unit 1316 -->

- Description -Déterminez le facteur de gain manuel de solde blanc.

<!-- Source EN PDF p.122; unit 1317 -->

-Grammar

<!-- Source EN PDF p.122; unit 1318 -->

```text
 XCamReturn rk_aiq_uapi2_setMWBGain(const rk_aiq_sys_ctx_t* ctx, rk_aiq_wb_gain_t
 *gain);
```

<!-- Source EN PDF p.122; unit 1319 -->

-Paramètres

<!-- Source EN PDF p.122; unit 1320 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| gain | Facteur de gain de solde blanc | Entrée |

<!-- Source EN PDF p.123; unit 1321 -->

Valeur de retour

<!-- Source EN PDF p.123; unit 1322 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.123; unit 1323 -->

[Exigences]

<!-- Source EN PDF p.123; unit 1324 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.123; unit 1325 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.123; unit 1326 -->

-Exemple

<!-- Source EN PDF p.123; unit 1327 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.123; unit 1328 -->

#### 7.4.8  rk_aiq_uapi2_getWBGain {#748--rk_aiq_uapi2_getwbgain}

<!-- Source EN PDF p.123; unit 1329 -->

Description Obtenir le facteur de gain d'équilibre blanc. Cette fonction est utilisée pour la balance manuelle et automatique blanche

<!-- Source EN PDF p.123; unit 1330 -->

-Grammar

<!-- Source EN PDF p.123; unit 1331 -->

```text
 XCamReturn rk_aiq_uapi2_getWBGain(const rk_aiq_sys_ctx_t* ctx, rk_aiq_wb_gain_t
 *gain);
```

<!-- Source EN PDF p.123; unit 1332 -->

-Paramètres

<!-- Source EN PDF p.123; unit 1333 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| gain | Facteur de gain de solde blanc | Sortie |

<!-- Source EN PDF p.123; unit 1334 -->

Valeur de retour

<!-- Source EN PDF p.123; unit 1335 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.123; unit 1336 -->

[Exigences]

<!-- Source EN PDF p.123; unit 1337 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.123; unit 1338 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.123; unit 1339 -->

-Exemple

<!-- Source EN PDF p.123; unit 1340 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.124; unit 1341 -->

#### 7.4.9  rk_aiq_uapi2_setMWBCT {#749--rk_aiq_uapi2_setmwbct}

<!-- Source EN PDF p.124; unit 1342 -->

- Description -Déterminez le paramètre manuel de température de la couleur de l'équilibre blanc.

<!-- Source EN PDF p.124; unit 1343 -->

-Grammar

<!-- Source EN PDF p.124; unit 1344 -->

```text
 XCamReturn rk_aiq_uapi2_setMWBCT(const rk_aiq_sys_ctx_t* ctx, unsigned int ct);
```

<!-- Source EN PDF p.124; unit 1345 -->

-Paramètres

<!-- Source EN PDF p.124; unit 1346 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| Ct | Paramètres de température de couleur de balance blanche | Entrée |

<!-- Source EN PDF p.124; unit 1347 -->

Valeur de retour

<!-- Source EN PDF p.124; unit 1348 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.124; unit 1349 -->

[Exigences]

<!-- Source EN PDF p.124; unit 1350 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.124; unit 1351 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.124; unit 1352 -->

-Exemple

<!-- Source EN PDF p.124; unit 1353 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.124; unit 1354 -->

#### 7.4.10  rk_aiq_uapi2_getWBCT {#7410--rk_aiq_uapi2_getwbct}

<!-- Source EN PDF p.124; unit 1355 -->

Description Obtenir la température de couleur de l'équilibre blanc. Cette fonction est utilisée à la fois automatiquement et manuellement

<!-- Source EN PDF p.124; unit 1356 -->

-Grammar

<!-- Source EN PDF p.124; unit 1357 -->

```text
 XCamReturn rk_aiq_uapi2_getWBCT(const rk_aiq_sys_ctx_t* ctx, unsigned int *ct);
```

<!-- Source EN PDF p.124; unit 1358 -->

-Paramètres

<!-- Source EN PDF p.124; unit 1359 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| Ct | Température de couleur de la balance blanche | Sortie |

<!-- Source EN PDF p.124; unit 1360 -->

Valeur de retour

<!-- Source EN PDF p.125; unit 1361 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.125; unit 1362 -->

[Exigences]

<!-- Source EN PDF p.125; unit 1363 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.125; unit 1364 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.125; unit 1365 -->

-Exemple

<!-- Source EN PDF p.125; unit 1366 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.125; unit 1367 -->

#### 7.4.11  rk_aiq_uapi2_setAwbGainOffsetAttrib {#7411--rk_aiq_uapi2_setawbgainoffsetattrib}

<!-- Source EN PDF p.125; unit 1368 -->

- Description -Définit le décalage du gain de solde blanc automatique.

<!-- Source EN PDF p.125; unit 1369 -->

-Grammar

<!-- Source EN PDF p.125; unit 1370 -->

```text
 XCamReturn rk_aiq_uapi2_setAwbGainOffsetAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wb_awb_wbGainOffset_t attr);
```

<!-- Source EN PDF p.125; unit 1371 -->

-Paramètres

<!-- Source EN PDF p.125; unit 1372 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | paramètre offset wbgain | Entrée |

<!-- Source EN PDF p.125; unit 1373 -->

Valeur de retour

<!-- Source EN PDF p.125; unit 1374 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.125; unit 1375 -->

[Exigences]

<!-- Source EN PDF p.125; unit 1376 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.125; unit 1377 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.125; unit 1378 -->

-Exemple

<!-- Source EN PDF p.125; unit 1379 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.126; unit 1380 -->

#### 7.4.12  rk_aiq_uapi2_getAwbGainOffsetAttrib {#7412--rk_aiq_uapi2_getawbgainoffsetattrib}

<!-- Source EN PDF p.126; unit 1381 -->

-Description Obtenir le décalage du gain de solde blanc automatique

<!-- Source EN PDF p.126; unit 1382 -->

-Grammar

<!-- Source EN PDF p.126; unit 1383 -->

```text
 XCamReturn rk_aiq_uapi2_getAwbGainOffsetAttrib(const rk_aiq_sys_ctx_t* ctx,
 CalibDbV2_Awb_gain_offset_cfg_t *attr);
```

<!-- Source EN PDF p.126; unit 1384 -->

-Paramètres

<!-- Source EN PDF p.126; unit 1385 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | paramètre offset wbgain | Sortie |

<!-- Source EN PDF p.126; unit 1386 -->

Valeur de retour

<!-- Source EN PDF p.126; unit 1387 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.126; unit 1388 -->

[Exigences]

<!-- Source EN PDF p.126; unit 1389 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.126; unit 1390 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.126; unit 1391 -->

-Exemple

<!-- Source EN PDF p.126; unit 1392 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.126; unit 1393 -->

#### 7.4.13  rk_aiq_uapi2_setAwbGainAdjustAttrib {#7413--rk_aiq_uapi2_setawbgainadjustattrib}

<!-- Source EN PDF p.126; unit 1394 -->

-Description - Réglage des paramètres de réglage de la tonalité en mode automatique de balance blanche.

<!-- Source EN PDF p.126; unit 1395 -->

-Grammar

<!-- Source EN PDF p.126; unit 1396 -->

```text
 XCamReturn rk_aiq_uapi2_setAwbGainAdjustAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t attr);
```

<!-- Source EN PDF p.126; unit 1397 -->

-Paramètres

<!-- Source EN PDF p.126; unit 1398 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de réglage du tonalité de balance blanche | Entrée |

<!-- Source EN PDF p.127; unit 1399 -->

Valeur de retour

<!-- Source EN PDF p.127; unit 1400 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.127; unit 1401 -->

[Exigences]

<!-- Source EN PDF p.127; unit 1402 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.127; unit 1403 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.127; unit 1404 -->

-Exemple

<!-- Source EN PDF p.127; unit 1405 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.127; unit 1406 -->

#### 7.4.14  rk_aiq_uapi2_getAwbGainAdjustAttrib {#7414--rk_aiq_uapi2_getawbgainadjustattrib}

<!-- Source EN PDF p.127; unit 1407 -->

Description Obtenir les paramètres de réglage de la tonalité en mode automatique de balance blanche.

<!-- Source EN PDF p.127; unit 1408 -->

-Grammar

<!-- Source EN PDF p.127; unit 1409 -->

```text
 XCamReturn rk_aiq_uapi2_getAwbGainAdjustAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t *attr);
```

<!-- Source EN PDF p.127; unit 1410 -->

-Paramètres

<!-- Source EN PDF p.127; unit 1411 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de réglage du tonalité de balance blanche | Sortie |

<!-- Source EN PDF p.127; unit 1412 -->

Valeur de retour

<!-- Source EN PDF p.127; unit 1413 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.127; unit 1414 -->

[Exigences]

<!-- Source EN PDF p.127; unit 1415 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.127; unit 1416 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.127; unit 1417 -->

-Exemple

<!-- Source EN PDF p.127; unit 1418 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.128; unit 1419 -->

#### 7.4.15  rk_aiq_uapi2_setAwbV30AllAttrib {#7415--rk_aiq_uapi2_setawbv30allattrib}

<!-- Source EN PDF p.128; unit 1420 -->

-Description -Déterminez tous les paramètres pris en charge par l'API White Balance.

<!-- Source EN PDF p.128; unit 1421 -->

-Grammar

<!-- Source EN PDF p.128; unit 1422 -->

```text
 XCamReturn rk_aiq_uapi2_setAwbV30AllAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wbV30_attrib_t attr);
```

<!-- Source EN PDF p.128; unit 1423 -->

Paramètre

<!-- Source EN PDF p.128; unit 1424 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | entrée |
| et de | Tous les paramètres pris en charge par l'API White Balance. | entrée |

<!-- Source EN PDF p.128; unit 1425 -->

Valeur de retour

<!-- Source EN PDF p.128; unit 1426 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le tableau de code d'erreur pour plus de détails |

<!-- Source EN PDF p.128; unit 1427 -->

-Démandé

<!-- Source EN PDF p.128; unit 1428 -->

Fichiers en-tête :rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.128; unit 1429 -->

Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.128; unit 1430 -->

-Exemple

<!-- Source EN PDF p.128; unit 1431 -->

Voir sample_awb_module.cpp

<!-- Source EN PDF p.128; unit 1432 -->

#### 7.4.16  rk_aiq_uapi2_getAwbV30AllAttrib {#7416--rk_aiq_uapi2_getawbv30allattrib}

<!-- Source EN PDF p.128; unit 1433 -->

-Description Obtenir tous les paramètres pris en charge par l'API White Balance.

<!-- Source EN PDF p.128; unit 1434 -->

-Grammar

<!-- Source EN PDF p.128; unit 1435 -->

```text
 XCamReturn rk_aiq_uapi2_getAwbV30AllAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wbV30_attrib_t *attr);
```

<!-- Source EN PDF p.128; unit 1436 -->

Paramètre

<!-- Source EN PDF p.128; unit 1437 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | entrée |
| et de | paramètre offset wbgain | sortie |

<!-- Source EN PDF p.129; unit 1438 -->

Valeur de retour

<!-- Source EN PDF p.129; unit 1439 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le tableau de code d'erreur pour plus de détails |

<!-- Source EN PDF p.129; unit 1440 -->

-Démandé

<!-- Source EN PDF p.129; unit 1441 -->

Fichiers en-tête :rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.129; unit 1442 -->

Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.129; unit 1443 -->

-Exemple

<!-- Source EN PDF p.129; unit 1444 -->

Voir sample_awb_module.cpp

<!-- Source EN PDF p.129; unit 1445 -->

### 7.5 Types de données API au niveau fonctionnel {#75---functional-level-api-data-types}

<!-- Source EN PDF p.129; unit 1446 -->

#### 7.5.1  rk_aiq_wb_op_mode_t {#751--rk_aiq_wb_op_mode_t}

<!-- Source EN PDF p.129; unit 1447 -->

-Description -Définit le mode de fonctionnement de la balance blanche

<!-- Source EN PDF p.129; unit 1448 -->

Définition

<!-- Source EN PDF p.129; unit 1449 -->

```text
 typedef enum rk_aiq_wb_op_mode_s {
     RK_AIQ_WB_MODE_INVALID        = 0,
     RK_AIQ_WB_MODE_MANUAL         = 1,
     RK_AIQ_WB_MODE_AUTO           = 2,
     RK_AIQ_WB_MODE_MAX
 } rk_aiq_wb_op_mode_t;
```

<!-- Source EN PDF p.129; unit 1450 -->

Membre

<!-- Source EN PDF p.129; unit 1451 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_WB_MODE_MANUAL | Mode manuel de balance blanche |
| RK_AIQ_WB_MODE_AUTO | Mode automatique de balance blanche |

<!-- Source EN PDF p.129; unit 1452 -->

#### 7.5.2  rk_aiq_wb_mwb_mode_t {#752--rk_aiq_wb_mwb_mode_t}

<!-- Source EN PDF p.129; unit 1453 -->

-Description -Définit le type manuel de mode de balance blanche

<!-- Source EN PDF p.129; unit 1454 -->

Définition

<!-- Source EN PDF p.130; unit 1455 -->

```text
 typedef enum rk_aiq_wb_mwb_mode_e {
     RK_AIQ_MWB_MODE_INVAILD              = 0,
     RK_AIQ_MWB_MODE_CCT                  = 1,
     RK_AIQ_MWB_MODE_WBGAIN               = 2,
     RK_AIQ_MWB_MODE_SCENE                = 3,
 } rk_aiq_wb_mwb_mode_t;
```

<!-- Source EN PDF p.130; unit 1456 -->

Membre

<!-- Source EN PDF p.130; unit 1457 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_MWB_MODE_CCT | Température de couleur |
| RK_AIQ_MWB_MODE_WBGAIN | Facteur de gain |
| RK_AIQ_MWB_MODE_SCENE | Scénario |

<!-- Source EN PDF p.130; unit 1458 -->

#### 7.5.3  rk_aiq_wb_gain_t {#753--rk_aiq_wb_gain_t}

<!-- Source EN PDF p.130; unit 1459 -->

-Description -Définition des paramètres de gain de balance blanche

<!-- Source EN PDF p.130; unit 1460 -->

Définition

<!-- Source EN PDF p.130; unit 1461 -->

```text
 typedef struct rk_aiq_wb_gain_s {
     float rgain;
     float grgain;
     float gbgain;
     float bgain;
 } rk_aiq_wb_gain_t;
```

<!-- Source EN PDF p.130; unit 1462 -->

Membre

<!-- Source EN PDF p.130; unit 1463 -->

| Nom du membre | Descriptif |
|---|---|
| Régagne | R gain de canal |
| Gorge | Gains sur canal G |
| gbgain | Gain de canal GB |
| - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - | Gains sur canal B |

<!-- Source EN PDF p.130; unit 1464 -->

#### 7.5.4  rk_aiq_wb_scene_t {#754--rk_aiq_wb_scene_t}

<!-- Source EN PDF p.130; unit 1465 -->

-Description -Définition des paramètres de gain de balance blanche

<!-- Source EN PDF p.130; unit 1466 -->

Définition

<!-- Source EN PDF p.131; unit 1467 -->

```text
 typedef enum rk_aiq_wb_scene_e {
     RK_AIQ_WBCT_INCANDESCENT = 0,
     RK_AIQ_WBCT_FLUORESCENT,
     RK_AIQ_WBCT_WARM_FLUORESCENT,
     RK_AIQ_WBCT_DAYLIGHT,
     RK_AIQ_WBCT_CLOUDY_DAYLIGHT,
     RK_AIQ_WBCT_TWILIGHT,
     RK_AIQ_WBCT_SHADE
 } rk_aiq_wb_scene_t;
```

<!-- Source EN PDF p.131; unit 1468 -->

Membre

<!-- Source EN PDF p.131; unit 1469 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_WBCT_INCANDESCENT | Lampe incandescente |
| RK_AIQ_WBCT_FLUORESCENT | Feux fluorescents |
| RK_AIQ_WBCT_WARM_FLUORESCENT | Lampe fluorescente chaude |
| RK_AIQ_WBCT_DAYLIGHT | Lumière du jour |
| RK_AIQ_WBCT_CLOUDY_DAYLIGHT | Nuageux |
| RK_AIQ_WBCT_TWILIGHT | Twilight |
| RK_AIQ_WBCT_SHADE | Ombre |

<!-- Source EN PDF p.131; unit 1470 -->

#### 7.5.5  rk_aiq_wb_cct_t {#755--rk_aiq_wb_cct_t}

<!-- Source EN PDF p.131; unit 1471 -->

-Description -Définition des paramètres de gain de balance blanche

<!-- Source EN PDF p.131; unit 1472 -->

Définition

<!-- Source EN PDF p.131; unit 1473 -->

```text
 typedef struct rk_aiq_wb_cct_s {
     float CCT;
     float CCRI;
 } rk_aiq_wb_cct_t;
```

<!-- Source EN PDF p.131; unit 1474 -->

Membre

<!-- Source EN PDF p.131; unit 1475 -->

| Nom du membre | Descriptif |
|---|---|
| CCT | Température de couleur corrélée |
| CCRI | Indice de rendu des couleurs de corrélation |

<!-- Source EN PDF p.132; unit 1476 -->

#### 7.5.6  rk_aiq_wb_mwb_attrib_t {#756--rk_aiq_wb_mwb_attrib_t}

<!-- Source EN PDF p.132; unit 1477 -->

-Description -Définition manuelle des propriétés de balance blanche

<!-- Source EN PDF p.132; unit 1478 -->

Définition

<!-- Source EN PDF p.132; unit 1479 -->

```text
 typedef struct rk_aiq_wb_mwb_attrib_s {
     rk_aiq_wb_mwb_mode_t mode;
     union MWBPara_u {
         rk_aiq_wb_gain_t gain;
         rk_aiq_wb_scene_t scene;
         rk_aiq_wb_cct_t cct;
     } para;
 } rk_aiq_wb_mwb_attrib_t;
```

<!-- Source EN PDF p.132; unit 1480 -->

Membre

<!-- Source EN PDF p.132; unit 1481 -->

| Nom du membre | Descriptif |
|---|---|
| mode | Sélection du mode |

<!-- Source EN PDF p.132; unit 1482 -->

#### 7.5.7  rk_aiq_uapiV2_wb_awb_wbGainOffset_t {#757--rk_aiq_uapiv2_wb_awb_wbgainoffset_t}

<!-- Source EN PDF p.132; unit 1483 -->

-Description -Définition du solde blanc automatique gain offset

<!-- Source EN PDF p.132; unit 1484 -->

Définition

<!-- Source EN PDF p.132; unit 1485 -->

```text
 typedef struct rk_aiq_uapiV2_wb_awb_wbGainOffset_s{
   rk_aiq_uapi_sync_t sync;
   CalibDbV2_Awb_gain_offset_cfg_t gainOffset;
 }rk_aiq_uapiV2_wb_awb_wbGainOffset_t;
```

<!-- Source EN PDF p.132; unit 1486 -->

Membre

<!-- Source EN PDF p.132; unit 1487 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Voir la définition de rk_aiq_uapi_sync_t dans la section Description de l'aperçu/de l'API |
| gainOffset | Voir la description CalibDbV2_Awb_gain_offset_cfg_t Plus tard |

<!-- Source EN PDF p.132; unit 1488 -->

#### 7.5.8  CalibDbV2_Awb_gain_offset_cfg_t {#758--calibdbv2_awb_gain_offset_cfg_t}

<!-- Source EN PDF p.132; unit 1489 -->

-Description -Définition du solde blanc automatique gain offset

<!-- Source EN PDF p.132; unit 1490 -->

Définition

<!-- Source EN PDF p.133; unit 1491 -->

```text
 typedef struct CalibDbV2_Awb_gain_offset_cfg_s{
   bool enable;
   float offset[4];
 }CalibDbV2_Awb_gain_offset_cfg_t;
```

<!-- Source EN PDF p.133; unit 1492 -->

Membre

<!-- Source EN PDF p.133; unit 1493 -->

| Nom du membre | Descriptif |
|---|---|
| activer | Le commutateur d'activation prend une valeur de 0 ou 1, ce qui signifie qu'aucune activation et aucune activation |
| décaissé | wbgain et offset sont ajoutés, et la plage de décalage correspondant au canal R GR GB B est déterminée par l'ajout de wbgain et offset, et la plage après l'ajout de wbgain et offset est dans la plage de [0,8] (ISP21) |

<!-- Source EN PDF p.133; unit 1494 -->

#### 7.5.9  rk_aiq_uapiV2_wb_awb_wbGainAdjust_t {#759--rk_aiq_uapiv2_wb_awb_wbgainadjust_t}

<!-- Source EN PDF p.133; unit 1495 -->

-Description -Définition automatique des paramètres de réglage de la balance tonale blanche

<!-- Source EN PDF p.133; unit 1496 -->

Définition

<!-- Source EN PDF p.133; unit 1497 -->

```text
 typedef struct rk_aiq_uapiV2_wb_awb_wbGainAdjustLut_s {
   float lumaValue;
   int ct_grid_num;
   int cri_grid_num;
   float ct_in_range[2];//min,max, equal distance sapmle
   float cri_in_range[2];//min,max
   float *ct_lut_out;//size is ct_grid_num*cri_grid_num
   float *cri_lut_out;
 } rk_aiq_uapiV2_wb_awb_wbGainAdjustLut_t;
 typedef struct rk_aiq_uapiV2_wb_awb_wbGainAdjust_s {
   rk_aiq_uapi_sync_t sync;
   bool enable;
   rk_aiq_uapiV2_wb_awb_wbGainAdjustLut_t *lutAll;
   int lutAll_len;
 } rk_aiq_uapiV2_wb_awb_wbGainAdjust_t;
```

<!-- Source EN PDF p.133; unit 1498 -->

Membre

<!-- Source EN PDF p.134; unit 1499 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Voir la définition de rk_aiq_uapi_sync_t dans la section Description de l'aperçu/de l'API |
| activer | La valeur de réglage de ton est 0 ou 1, ce qui signifie qu'elle n'est pas activée et activée |
| lutAll | Différentes luminosité ambiantes peuvent être configurées avec différentes tables de température de couleur de sortie |
| lutAll_len | Indiquer le nombre de tableaux de température |
| lutAll.ct_grid_num | Le nombre de points de prélèvement pour l'entrée de température de couleur dans la table de température de couleur est illimité |
| lutAll.ct_in_range | La plage de température de couleur entrée dans le tableau de température de couleur n'est pas limitée |
| lutAll.cri_grid_num | Le nombre de points d'échantillonnage pour l'indice de rendu des couleurs de la table de température de couleur d'entrée n'est pas limité |
| lutAll.cri_in_range | La plage de l'indice de rendu des couleurs de la table de température de couleur d'entrée n'est pas limitée |
| lutAll.ct_out | Comme le montre le diagramme d'interface d'outil, la valeur ct de chaque point est de gauche à droite (couture du froid au chaud), c'est-à-dire que la plage de valeurs de CT de petite à grande est de 0-255000 |
| lutAll.cri_out | Comme le montre le diagramme de l'interface d'outil, le cri de chaque point est de bas en haut (couleur du violet au vert), c'est-à-dire le CRI du nombre négatif au nombre positif ** La plage des valeurs n'est pas limitée |

<!-- Source EN PDF p.134; unit 1500 -->

Pour plus d'instructions, reportez-vous au chapitre de réglage de couleur WBGain dans la documentation Rockchip_Color_Optimization_Guide

<!-- Source EN PDF p.134; unit 1501 -->

#### 7.5.10  rk_aiq_uapiV2_wbV30_awb_attrib_t {#7510--rk_aiq_uapiv2_wbv30_awb_attrib_t}

<!-- Source EN PDF p.134; unit 1502 -->

-Description -Définition automatique des paramètres de l'API de balance blanche

<!-- Source EN PDF p.134; unit 1503 -->

Définition

<!-- Source EN PDF p.134; unit 1504 -->

```text
 typedef struct rk_aiq_uapiV2_wbV30_awb_attrib_s {
     rk_aiq_uapiV2_wb_awb_wbGainAdjust_t wbGainAdjust;
     CalibDbV2_Awb_gain_offset_cfg_t wbGainOffset;
 } rk_aiq_uapiV2_wbV30_awb_attrib_t;
```

<!-- Source EN PDF p.134; unit 1505 -->

Membre

<!-- Source EN PDF p.135; unit 1506 -->

| Nom du membre | Descriptif |
|---|---|
| wbGainAdjust | Se référer à la CalibDbV2_Awb_gain_offset_cfg_t |
| wbGainOffset | Se référer à la rk_aiq_uapiV2_wb_awb_wbGainAdjust_t |
| multiWindow | Se référer à la rk_aiq_uapiV2_wbV32_awb_mulWindow_t |

<!-- Source EN PDF p.135; unit 1507 -->

#### 7.5.11  rk_aiq_uapiV2_wbV32_attrib_t {#7511--rk_aiq_uapiv2_wbv32_attrib_t}

<!-- Source EN PDF p.135; unit 1508 -->

-Description -Définit tous les paramètres pris en charge par l'API White Balance.

<!-- Source EN PDF p.135; unit 1509 -->

Définition

<!-- Source EN PDF p.135; unit 1510 -->

```text
 typedef struct rk_aiq_uapiV2_wbV30_attrib_s {
     rk_aiq_uapi_sync_t sync;
     bool byPass;
     rk_aiq_wb_op_mode_t mode;
     rk_aiq_wb_mwb_attrib_t stManual;
     rk_aiq_uapiV2_wbV30_awb_attrib_t stAuto;
 } rk_aiq_uapiV2_wbV30_attrib_t;
```

<!-- Source EN PDF p.135; unit 1511 -->

Membre

<!-- Source EN PDF p.135; unit 1512 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la description de rk_aiq_uapi_sync_t, voir la section **Aperçu/Description de l'API |
| contour | La valeur 0 ou 1 0 signifie que la correction de la balance blanche est effectuée, et le gain de la balance blanche utilisée est contrôlé par le contrôle des paramètres à la fin du tableau , 1 signifie qu'aucune correction de la balance blanche n'est effectuée |
| mode | Pour les paramètres de contrôle du mode de balance blanche automatique ou manuelle, reportez-vous à rk_aiq_wb_op_mode_t |
| stManual | Pour les paramètres de balance blanche manuelle, voir rk_aiq_wb_mwb_attrib_t |
| stAuto | Pour les paramètres de balance blanche automatique, reportez-vous à rk_aiq_uapiV2_wbV21_awb_attrib_t |

<!-- Source EN PDF p.135; unit 1513 -->

### 7.6 Référence API au niveau du module {#76---module-level-api-reference}

<!-- Source EN PDF p.135; unit 1514 -->

#### 7.6.1  rk_aiq_user_api2_awbV30_SetAllAttrib {#761--rk_aiq_user_api2_awbv30_setallattrib}

<!-- Source EN PDF p.135; unit 1515 -->

-Description -Déterminez tous les paramètres pris en charge par l'API White Balance.

<!-- Source EN PDF p.135; unit 1516 -->

-Grammar

<!-- Source EN PDF p.136; unit 1517 -->

```text
 XCamReturn
 rk_aiq_user_api2_awbV30_SetAllAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wbV30_attrib_t attr);
```

<!-- Source EN PDF p.136; unit 1518 -->

-Paramètres

<!-- Source EN PDF p.136; unit 1519 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Tous les paramètres pris en charge par l'API White Balance | Sortie |

<!-- Source EN PDF p.136; unit 1520 -->

Valeur de retour

<!-- Source EN PDF p.136; unit 1521 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.136; unit 1522 -->

[Exigences]

<!-- Source EN PDF p.136; unit 1523 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.136; unit 1524 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.136; unit 1525 -->

-Exemple

<!-- Source EN PDF p.136; unit 1526 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.136; unit 1527 -->

#### 7.6.2  rk_aiq_user_api2_awbV30_GetAllAttrib {#762--rk_aiq_user_api2_awbv30_getallattrib}

<!-- Source EN PDF p.136; unit 1528 -->

-Description Obtenir tous les paramètres pris en charge par l'API White Balance.

<!-- Source EN PDF p.136; unit 1529 -->

-Grammar

<!-- Source EN PDF p.136; unit 1530 -->

```text
 XCamReturn
 rk_aiq_user_api2_awbV30_GetAllAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wbV30_attrib_t *attr);
```

<!-- Source EN PDF p.136; unit 1531 -->

-Paramètres

<!-- Source EN PDF p.136; unit 1532 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Tous les paramètres pris en charge par l'API White Balance | Sortie |

<!-- Source EN PDF p.136; unit 1533 -->

Valeur de retour

<!-- Source EN PDF p.137; unit 1534 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.137; unit 1535 -->

[Exigences]

<!-- Source EN PDF p.137; unit 1536 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.137; unit 1537 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.137; unit 1538 -->

-Exemple

<!-- Source EN PDF p.137; unit 1539 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.137; unit 1540 -->

#### 7.6.3  rk_aiq_user_api2_awb_GetCCT {#763--rk_aiq_user_api2_awb_getcct}

<!-- Source EN PDF p.137; unit 1541 -->

Description Obtenir la température de couleur de l'équilibre blanc. Cette fonction est utilisée à la fois automatiquement et manuellement

<!-- Source EN PDF p.137; unit 1542 -->

-Grammar

<!-- Source EN PDF p.137; unit 1543 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetCCT(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_wb_cct_t
 *cct);
```

<!-- Source EN PDF p.137; unit 1544 -->

-Paramètres

<!-- Source EN PDF p.137; unit 1545 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| cct | Paramètres de température de couleur pour équilibre blanc | Sortie |

<!-- Source EN PDF p.137; unit 1546 -->

Valeur de retour

<!-- Source EN PDF p.137; unit 1547 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.137; unit 1548 -->

[Exigences]

<!-- Source EN PDF p.137; unit 1549 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.137; unit 1550 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.137; unit 1551 -->

-Exemple

<!-- Source EN PDF p.137; unit 1552 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.138; unit 1553 -->

#### 7.6.4  rk_aiq_user_api2_awb_QueryWBInfo {#764--rk_aiq_user_api2_awb_querywbinfo}

<!-- Source EN PDF p.138; unit 1554 -->

Description Obtenir le facteur de gain d'équilibre blanc, température de couleur.

<!-- Source EN PDF p.138; unit 1555 -->

-Grammar

<!-- Source EN PDF p.138; unit 1556 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_QueryWBInfo(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_wb_querry_info_t *wb_querry_info);
```

<!-- Source EN PDF p.138; unit 1557 -->

-Paramètres

<!-- Source EN PDF p.138; unit 1558 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| wb_querry_info | Paramètres d'état dépendant de la couleur | Sortie |

<!-- Source EN PDF p.138; unit 1559 -->

Valeur de retour

<!-- Source EN PDF p.138; unit 1560 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.138; unit 1561 -->

[Exigences]

<!-- Source EN PDF p.138; unit 1562 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.138; unit 1563 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.138; unit 1564 -->

-Exemple

<!-- Source EN PDF p.138; unit 1565 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.138; unit 1566 -->

#### 7.6.5  rk_aiq_user_api2_awb_Lock {#765--rk_aiq_user_api2_awb_lock}

<!-- Source EN PDF p.138; unit 1567 -->

-Description - Verrouille les paramètres de balance blanche actuels.

<!-- Source EN PDF p.138; unit 1568 -->

-Grammar

<!-- Source EN PDF p.138; unit 1569 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_Lock(const rk_aiq_sys_ctx_t* sys_ctx);
```

<!-- Source EN PDF p.138; unit 1570 -->

-Paramètres

<!-- Source EN PDF p.138; unit 1571 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.139; unit 1572 -->

Valeur de retour

<!-- Source EN PDF p.139; unit 1573 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.139; unit 1574 -->

[Exigences]

<!-- Source EN PDF p.139; unit 1575 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.139; unit 1576 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.139; unit 1577 -->

-Exemple

<!-- Source EN PDF p.139; unit 1578 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.139; unit 1579 -->

#### 7.6.6  rk_aiq_user_api2_awb_Unlock {#766--rk_aiq_user_api2_awb_unlock}

<!-- Source EN PDF p.139; unit 1580 -->

Description Déverrouiller les paramètres de balance blanche verrouillés.

<!-- Source EN PDF p.139; unit 1581 -->

-Grammar

<!-- Source EN PDF p.139; unit 1582 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_Lock(const rk_aiq_sys_ctx_t* sys_ctx);
```

<!-- Source EN PDF p.139; unit 1583 -->

-Paramètres

<!-- Source EN PDF p.139; unit 1584 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.139; unit 1585 -->

Valeur de retour

<!-- Source EN PDF p.139; unit 1586 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.139; unit 1587 -->

[Exigences]

<!-- Source EN PDF p.139; unit 1588 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.139; unit 1589 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.139; unit 1590 -->

-Exemple

<!-- Source EN PDF p.139; unit 1591 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.140; unit 1592 -->

#### 7.6.7  rk_aiq_user_api2_awb_SetWpModeAttrib {#767--rk_aiq_user_api2_awb_setwpmodeattrib}

<!-- Source EN PDF p.140; unit 1593 -->

- Description -Déterminez le mode de fonctionnement de la balance blanche.

<!-- Source EN PDF p.140; unit 1594 -->

-Grammar

<!-- Source EN PDF p.140; unit 1595 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetWpModeAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_opMode_t attr);
```

<!-- Source EN PDF p.140; unit 1596 -->

-Paramètres

<!-- Source EN PDF p.140; unit 1597 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Mode d'exploitation de la balance blanche | Sortie |

<!-- Source EN PDF p.140; unit 1598 -->

Valeur de retour

<!-- Source EN PDF p.140; unit 1599 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.140; unit 1600 -->

[Exigences]

<!-- Source EN PDF p.140; unit 1601 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.140; unit 1602 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.140; unit 1603 -->

-Exemple

<!-- Source EN PDF p.140; unit 1604 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.140; unit 1605 -->

#### 7.6.8  rk_aiq_user_api2_awb_GetWpModeAttrib {#768--rk_aiq_user_api2_awb_getwpmodeattrib}

<!-- Source EN PDF p.140; unit 1606 -->

Description Obtenir le mode de fonctionnement de la balance blanche.

<!-- Source EN PDF p.140; unit 1607 -->

-Grammar

<!-- Source EN PDF p.140; unit 1608 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetWpModeAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_opMode_t *attr);
```

<!-- Source EN PDF p.140; unit 1609 -->

-Paramètres

<!-- Source EN PDF p.141; unit 1610 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Mode d'exploitation de la balance blanche | Sortie |

<!-- Source EN PDF p.141; unit 1611 -->

Valeur de retour

<!-- Source EN PDF p.141; unit 1612 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.141; unit 1613 -->

[Exigences]

<!-- Source EN PDF p.141; unit 1614 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.141; unit 1615 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.141; unit 1616 -->

-Exemple

<!-- Source EN PDF p.141; unit 1617 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.141; unit 1618 -->

#### 7.6.9  rk_aiq_user_api2_awb_SetMwbAttrib {#769--rk_aiq_user_api2_awb_setmwbattrib}

<!-- Source EN PDF p.141; unit 1619 -->

-Description -Déterminez les paramètres manuels de balance blanche.

<!-- Source EN PDF p.141; unit 1620 -->

-Grammar

<!-- Source EN PDF p.141; unit 1621 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetMwbAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_wb_mwb_attrib_t attr);
```

<!-- Source EN PDF p.141; unit 1622 -->

-Paramètres

<!-- Source EN PDF p.141; unit 1623 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres manuels de balance blanche | Entrée |

<!-- Source EN PDF p.141; unit 1624 -->

Valeur de retour

<!-- Source EN PDF p.141; unit 1625 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.141; unit 1626 -->

[Exigences]

<!-- Source EN PDF p.141; unit 1627 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.142; unit 1628 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.142; unit 1629 -->

-Exemple

<!-- Source EN PDF p.142; unit 1630 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.142; unit 1631 -->

#### 7.6.10  rk_aiq_user_api2_awb_GetMwbAttrib {#7610--rk_aiq_user_api2_awb_getmwbattrib}

<!-- Source EN PDF p.142; unit 1632 -->

-Description -Déterminez les paramètres manuels de balance blanche.

<!-- Source EN PDF p.142; unit 1633 -->

-Grammar

<!-- Source EN PDF p.142; unit 1634 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetMwbAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_wb_mwb_attrib_t attr);
```

<!-- Source EN PDF p.142; unit 1635 -->

-Paramètres

<!-- Source EN PDF p.142; unit 1636 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres manuels de balance blanche | Entrée |

<!-- Source EN PDF p.142; unit 1637 -->

Valeur de retour

<!-- Source EN PDF p.142; unit 1638 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.142; unit 1639 -->

[Exigences]

<!-- Source EN PDF p.142; unit 1640 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.142; unit 1641 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.142; unit 1642 -->

-Exemple

<!-- Source EN PDF p.142; unit 1643 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.142; unit 1644 -->

#### 7.6.11  rk_aiq_user_api2_awb_SetWbGainAdjustAttrib {#7611--rk_aiq_user_api2_awb_setwbgainadjustattrib}

<!-- Source EN PDF p.142; unit 1645 -->

-Description - Réglage des paramètres de réglage de la tonalité en mode automatique de balance blanche.

<!-- Source EN PDF p.142; unit 1646 -->

-Grammar

<!-- Source EN PDF p.142; unit 1647 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetWbGainAdjustAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t attr);
```

<!-- Source EN PDF p.143; unit 1648 -->

-Paramètres

<!-- Source EN PDF p.143; unit 1649 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de réglage des tons | Entrée |

<!-- Source EN PDF p.143; unit 1650 -->

Valeur de retour

<!-- Source EN PDF p.143; unit 1651 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.143; unit 1652 -->

[Exigences]

<!-- Source EN PDF p.143; unit 1653 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.143; unit 1654 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.143; unit 1655 -->

-Exemple

<!-- Source EN PDF p.143; unit 1656 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.143; unit 1657 -->

#### 7.6.12  rk_aiq_user_api2_awb_GetWbGainAdjustAttrib {#7612--rk_aiq_user_api2_awb_getwbgainadjustattrib}

<!-- Source EN PDF p.143; unit 1658 -->

Description Obtenir les paramètres de réglage de la tonalité en mode automatique de balance blanche.

<!-- Source EN PDF p.143; unit 1659 -->

-Grammar

<!-- Source EN PDF p.143; unit 1660 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetWbGainAdjustAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t *attr);
```

<!-- Source EN PDF p.143; unit 1661 -->

-Paramètres

<!-- Source EN PDF p.143; unit 1662 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de réglage des tons | Entrée |

<!-- Source EN PDF p.143; unit 1663 -->

Valeur de retour

<!-- Source EN PDF p.143; unit 1664 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.143; unit 1665 -->

[Exigences]

<!-- Source EN PDF p.144; unit 1666 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.144; unit 1667 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.144; unit 1668 -->

-Exemple

<!-- Source EN PDF p.144; unit 1669 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.144; unit 1670 -->

#### 7.6.13  rk_aiq_user_api2_awb_SetWbGainOffsetAttrib {#7613--rk_aiq_user_api2_awb_setwbgainoffsetattrib}

<!-- Source EN PDF p.144; unit 1671 -->

-Description -Définit le décalage du gain de solde blanc automatique

<!-- Source EN PDF p.144; unit 1672 -->

-Grammar

<!-- Source EN PDF p.144; unit 1673 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetWbGainOffsetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainOffset_t attr);
```

<!-- Source EN PDF p.144; unit 1674 -->

-Paramètres

<!-- Source EN PDF p.144; unit 1675 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de réglage des tons | Entrée |

<!-- Source EN PDF p.144; unit 1676 -->

Valeur de retour

<!-- Source EN PDF p.144; unit 1677 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.144; unit 1678 -->

[Exigences]

<!-- Source EN PDF p.144; unit 1679 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.144; unit 1680 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.144; unit 1681 -->

-Exemple

<!-- Source EN PDF p.144; unit 1682 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.144; unit 1683 -->

#### 7.6.14  rk_aiq_user_api2_awb_GetWbGainOffsetAttrib {#7614--rk_aiq_user_api2_awb_getwbgainoffsetattrib}

<!-- Source EN PDF p.144; unit 1684 -->

-Description Obtenir le décalage du gain de solde blanc automatique

<!-- Source EN PDF p.144; unit 1685 -->

-Grammar

<!-- Source EN PDF p.145; unit 1686 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetWbGainOffsetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainOffset_t *attr);
```

<!-- Source EN PDF p.145; unit 1687 -->

-Paramètres

<!-- Source EN PDF p.145; unit 1688 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de réglage des tons | Entrée |

<!-- Source EN PDF p.145; unit 1689 -->

Valeur de retour

<!-- Source EN PDF p.145; unit 1690 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.145; unit 1691 -->

[Exigences]

<!-- Source EN PDF p.145; unit 1692 -->

En-têtes : rk_aiq_user_api2_awb.h, rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.145; unit 1693 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.145; unit 1694 -->

-Exemple

<!-- Source EN PDF p.145; unit 1695 -->

Référence sample_awb_module.cpp

<!-- Source EN PDF p.145; unit 1696 -->

### 7.7 Types de données API au niveau du module {#77---module-level-api-data-types}

<!-- Source EN PDF p.145; unit 1697 -->

#### 7.7.1  rk_aiq_wb_querry_info_t {#771--rk_aiq_wb_querry_info_t}

<!-- Source EN PDF p.145; unit 1698 -->

-Description -Définition de l'information de la requête de balance blanche

<!-- Source EN PDF p.145; unit 1699 -->

Définition

<!-- Source EN PDF p.145; unit 1700 -->

```text
 typedef struct rk_aiq_wb_querry_info_s {
     rk_aiq_wb_gain_t gain;
     rk_aiq_wb_cct_t cctGloabl;
     bool awbConverged;
     uint32_t LVValue;
 } rk_aiq_wb_querry_info_t;
```

<!-- Source EN PDF p.145; unit 1701 -->

Membre

<!-- Source EN PDF p.146; unit 1702 -->

| Nom du membre | Descriptif |
|---|---|
| gain | Gain |
| cctGloabl | Paramètre de température de couleur global |
| Valeur | Brillance ambiante liée |

<!-- Source EN PDF p.146; unit 1703 -->

#### 7.7.2  rk_aiq_wb_op_mode_t {#772--rk_aiq_wb_op_mode_t}

<!-- Source EN PDF p.146; unit 1704 -->

-Description -Définit le mode de fonctionnement de la balance blanche

<!-- Source EN PDF p.146; unit 1705 -->

Définition

<!-- Source EN PDF p.146; unit 1706 -->

```text
 typedef struct rk_aiq_uapiV2_wb_opMode_s {
   rk_aiq_uapi_sync_t sync;
   rk_aiq_wb_op_mode_t mode;
 } rk_aiq_uapiV2_wb_opMode_t;
```

<!-- Source EN PDF p.146; unit 1707 -->

Membre

<!-- Source EN PDF p.146; unit 1708 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la description de rk_aiq_uapi_sync_t, voir la section **Aperçu/Description de l'API |
| mode | Voir la description de rk_aiq_wb_op_mode_t |

<!-- Source EN PDF p.146; unit 1709 -->

#### 7.7.3  rk_aiq_wb_mwb_attrib_t {#773--rk_aiq_wb_mwb_attrib_t}

<!-- Source EN PDF p.146; unit 1710 -->

-Description -Définition manuelle des propriétés de balance blanche

<!-- Source EN PDF p.146; unit 1711 -->

Définition

<!-- Source EN PDF p.146; unit 1712 -->

```text
 typedef struct rk_aiq_wb_mwb_attrib_s {
      rk_aiq_uapi_sync_t sync;
     rk_aiq_wb_mwb_mode_t mode;
     union MWBPara_u {
         rk_aiq_wb_gain_t gain;
         rk_aiq_wb_scene_t scene;
         rk_aiq_wb_cct_t cct;
     } para;
 } rk_aiq_wb_mwb_attrib_t;
```

<!-- Source EN PDF p.146; unit 1713 -->

Membre

<!-- Source EN PDF p.147; unit 1714 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| mode | Sélection du mode |
| par. | Configuration du paramètre pour le mode |

<!-- Source EN PDF p.147; unit 1715 -->

## 8. AF {#8---af}

<!-- Source EN PDF p.147; unit 1716 -->

### 8.1 Aperçu général {#81---overview}

<!-- Source EN PDF p.147; unit 1717 -->

La fonction du module AF se réfère au processus de réglage de l'objectif de la caméra de façon à ce que l'image du sujet soit claire.

<!-- Source EN PDF p.147; unit 1718 -->

### 8.2 Description de la caractéristique {#82---description-of-the-feature}

<!-- Source EN PDF p.147; unit 1719 -->

Le module AF se compose de deux parties : les statistiques d'information AF et l'algorithme de contrôle AF. La figure ci-dessous montre le diagramme de bloc du module de statistiques d'information AF

<!-- Source EN PDF p.147; unit 1720 -->

![Figure technique originale — PDF p.147](/docs/rockchip-isp30-development/assets/en-p147-X1161.webp)

<!-- Source EN PDF p.147; unit 1721 -->

Parmi eux, ch0/ch1/ch2 correspond au cadre S/M/L en mode HDR, et le débayeur est le cadre composite en mode HDR.

<!-- Source EN PDF p.147; unit 1722 -->

La sortie de windowA contient principalement 15\*15 V1/V2/H1/H2 informations FV, informations de luminosité et le nombre de points forts.

<!-- Source EN PDF p.147; unit 1723 -->

La sortie de windowB contient principalement des informations FV, des informations de luminosité et un compte de mise en évidence.

<!-- Source EN PDF p.148; unit 1724 -->

### 8.3 Développement d'algorithmes userAF {#83---development-of-useraf-algorithms}

<!-- Source EN PDF p.148; unit 1725 -->

![Figure technique originale — PDF p.148](/docs/rockchip-isp30-development/assets/en-p148-X1167.webp)

<!-- Source EN PDF p.148; unit 1726 -->

Emplacement du code de référence: sdk: externe/camera_engine_rkaiq/rkisp_demo/demo/af_algo_demo

<!-- Source EN PDF p.148; unit 1727 -->

### 8.4 Référence API au niveau des caractéristiques {#84---feature-level-api-reference}

<!-- Source EN PDF p.148; unit 1728 -->

#### 8.4.1  rk_aiq_uapi2_setFocusMode {#841--rk_aiq_uapi2_setfocusmode}

<!-- Source EN PDF p.148; unit 1729 -->

Description :Configurer le mode de mise au point.

<!-- Source EN PDF p.148; unit 1730 -->

-Grammar

<!-- Source EN PDF p.148; unit 1731 -->

```text
 XCamReturn rk_aiq_uapi2_setFocusMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.148; unit 1732 -->

-Paramètres

<!-- Source EN PDF p.148; unit 1733 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode de mise au point | Entrée |

<!-- Source EN PDF p.148; unit 1734 -->

Valeur de retour

<!-- Source EN PDF p.148; unit 1735 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.148; unit 1736 -->

[Exigences]

<!-- Source EN PDF p.148; unit 1737 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.148; unit 1738 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.149; unit 1739 -->

#### 8.4.2  rk_aiq_uapi2_getFocusMode {#842--rk_aiq_uapi2_getfocusmode}

<!-- Source EN PDF p.149; unit 1740 -->

Description: Obtient le mode de mise au point actuel.

<!-- Source EN PDF p.149; unit 1741 -->

-Grammar

<!-- Source EN PDF p.149; unit 1742 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusMode(const rk_aiq_sys_ctx_t* ctx, opMode_t
 *mode);
```

<!-- Source EN PDF p.149; unit 1743 -->

-Paramètres

<!-- Source EN PDF p.149; unit 1744 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode de mise au point | Sortie |

<!-- Source EN PDF p.149; unit 1745 -->

Valeur de retour

<!-- Source EN PDF p.149; unit 1746 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.149; unit 1747 -->

[Exigences]

<!-- Source EN PDF p.149; unit 1748 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.149; unit 1749 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.149; unit 1750 -->

#### 8.4.3  rk_aiq_uapi2_setFocusWin {#843--rk_aiq_uapi2_setfocuswin}

<!-- Source EN PDF p.149; unit 1751 -->

-Désignation -Définissez la fenêtre autofocus.

<!-- Source EN PDF p.149; unit 1752 -->

-Grammar

<!-- Source EN PDF p.149; unit 1753 -->

```text
 XCamReturn rk_aiq_uapi2_setFocusWin(const rk_aiq_sys_ctx_t* ctx, paRect_t *rect);
```

<!-- Source EN PDF p.149; unit 1754 -->

-Paramètres

<!-- Source EN PDF p.149; unit 1755 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| rect | Fenêtre de mise au point, la plage de valeurs est déterminée par la taille d'entrée du capteur | Entrée |

<!-- Source EN PDF p.149; unit 1756 -->

Valeur de retour

<!-- Source EN PDF p.150; unit 1757 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.150; unit 1758 -->

[Exigences]

<!-- Source EN PDF p.150; unit 1759 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.150; unit 1760 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.150; unit 1761 -->

#### 8.4.4  rk_aiq_uapi2_getFocusWin {#844--rk_aiq_uapi2_getfocuswin}

<!-- Source EN PDF p.150; unit 1762 -->

-Désignation -Définissez la fenêtre autofocus.

<!-- Source EN PDF p.150; unit 1763 -->

-Grammar

<!-- Source EN PDF p.150; unit 1764 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusWin(const rk_aiq_sys_ctx_t* ctx, paRect_t *rect);
```

<!-- Source EN PDF p.150; unit 1765 -->

-Paramètres

<!-- Source EN PDF p.150; unit 1766 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| rect | Fenêtre de mise au point | Sortie |

<!-- Source EN PDF p.150; unit 1767 -->

Valeur de retour

<!-- Source EN PDF p.150; unit 1768 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.150; unit 1769 -->

[Exigences]

<!-- Source EN PDF p.150; unit 1770 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.150; unit 1771 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.150; unit 1772 -->

#### 8.4.5  rk_aiq_uapi2_lockFocus {#845--rk_aiq_uapi2_lockfocus}

<!-- Source EN PDF p.150; unit 1773 -->

Description :Lock autofocus, focus pause action.

<!-- Source EN PDF p.150; unit 1774 -->

-Grammar

<!-- Source EN PDF p.150; unit 1775 -->

```text
 XCamReturn rk_aiq_uapi2_lockFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.150; unit 1776 -->

-Paramètres

<!-- Source EN PDF p.151; unit 1777 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.151; unit 1778 -->

Valeur de retour

<!-- Source EN PDF p.151; unit 1779 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.151; unit 1780 -->

[Exigences]

<!-- Source EN PDF p.151; unit 1781 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.151; unit 1782 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.151; unit 1783 -->

#### 8.4.6  rk_aiq_uapi2_unlockFocus {#846--rk_aiq_uapi2_unlockfocus}

<!-- Source EN PDF p.151; unit 1784 -->

-Description - Déverrouiller autofocus, focus continue l'action.

<!-- Source EN PDF p.151; unit 1785 -->

-Grammar

<!-- Source EN PDF p.151; unit 1786 -->

```text
 XCamReturn rk_aiq_uapi2_unlockFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.151; unit 1787 -->

-Paramètres

<!-- Source EN PDF p.151; unit 1788 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.151; unit 1789 -->

Valeur de retour

<!-- Source EN PDF p.151; unit 1790 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.151; unit 1791 -->

[Exigences]

<!-- Source EN PDF p.151; unit 1792 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.151; unit 1793 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.151; unit 1794 -->

#### 8.4.7  rk_aiq_uapi2_oneshotFocus {#847--rk_aiq_uapi2_oneshotfocus}

<!-- Source EN PDF p.151; unit 1795 -->

Description Déclencher un seul focus, une fois le focus terminé, le focus ne se poursuivra pas.

<!-- Source EN PDF p.151; unit 1796 -->

-Grammar

<!-- Source EN PDF p.152; unit 1797 -->

```text
 XCamReturn rk_aiq_uapi2_oneshotFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.152; unit 1798 -->

-Paramètres

<!-- Source EN PDF p.152; unit 1799 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.152; unit 1800 -->

Valeur de retour

<!-- Source EN PDF p.152; unit 1801 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.152; unit 1802 -->

[Exigences]

<!-- Source EN PDF p.152; unit 1803 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.152; unit 1804 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.152; unit 1805 -->

#### 8.4.8  rk_aiq_uapi2_manualTrigerFocus {#848--rk_aiq_uapi2_manualtrigerfocus}

<!-- Source EN PDF p.152; unit 1806 -->

-Description - Une fois le focus terminé, continuez à surveiller si l'image est floue, si l'image est floue, effectuez de nouveau le focus.

<!-- Source EN PDF p.152; unit 1807 -->

-Grammar

<!-- Source EN PDF p.152; unit 1808 -->

```text
 XCamReturn rk_aiq_uapi2_manualTrigerFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.152; unit 1809 -->

-Paramètres

<!-- Source EN PDF p.152; unit 1810 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.152; unit 1811 -->

Valeur de retour

<!-- Source EN PDF p.152; unit 1812 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.152; unit 1813 -->

[Exigences]

<!-- Source EN PDF p.152; unit 1814 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.152; unit 1815 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.153; unit 1816 -->

#### 8.4.9  rk_aiq_uapi2_trackingFocus {#849--rk_aiq_uapi2_trackingfocus}

<!-- Source EN PDF p.153; unit 1817 -->

-Description Continuer à surveiller si l'image est floue, si l'image est floue, effectuer de nouveau la mise au point, généralement utiliser après rk_aiq_uapi2_oneshotFocus.

<!-- Source EN PDF p.153; unit 1818 -->

-Grammar

<!-- Source EN PDF p.153; unit 1819 -->

```text
 XCamReturn rk_aiq_uapi2_trackingFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.153; unit 1820 -->

-Paramètres

<!-- Source EN PDF p.153; unit 1821 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.153; unit 1822 -->

Valeur de retour

<!-- Source EN PDF p.153; unit 1823 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.153; unit 1824 -->

[Exigences]

<!-- Source EN PDF p.153; unit 1825 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.153; unit 1826 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.153; unit 1827 -->

#### 8.4.10  rk_aiq_uapi2_getSearchResult {#8410--rk_aiq_uapi2_getsearchresult}

<!-- Source EN PDF p.153; unit 1828 -->

-Description Obtenir le résultat de focalisation.

<!-- Source EN PDF p.153; unit 1829 -->

-Grammar

<!-- Source EN PDF p.153; unit 1830 -->

```text
 XCamReturn rk_aiq_uapi2_getSearchResult(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_af_result_t* result);
```

<!-- Source EN PDF p.153; unit 1831 -->

-Paramètres

<!-- Source EN PDF p.153; unit 1832 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| résultat | Pour les résultats de focalisation, voir la description de la structure rk_aiq_af_result_t | Sortie |

<!-- Source EN PDF p.153; unit 1833 -->

Valeur de retour

<!-- Source EN PDF p.154; unit 1834 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.154; unit 1835 -->

[Exigences]

<!-- Source EN PDF p.154; unit 1836 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.154; unit 1837 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.154; unit 1838 -->

#### 8.4.11  rk_aiq_uapi2_getZoomRange {#8411--rk_aiq_uapi2_getzoomrange}

<!-- Source EN PDF p.154; unit 1839 -->

-Description Obtenir la valeur de la plage de zoom, qui est utilisée pour limiter les paramètres de code de zoom rk_aiq_uapi_setOpZoomPosition entrée.

<!-- Source EN PDF p.154; unit 1840 -->

-Grammar

<!-- Source EN PDF p.154; unit 1841 -->

```text
 XCamReturn rk_aiq_uapi2_getZoomRange(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_af_zoomrange* range);
```

<!-- Source EN PDF p.154; unit 1842 -->

-Paramètres

<!-- Source EN PDF p.154; unit 1843 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| gamme | Zoomer la plage mobile, se référer à la structure rk_aiq_af_zoomrange | Sortie |

<!-- Source EN PDF p.154; unit 1844 -->

Valeur de retour

<!-- Source EN PDF p.154; unit 1845 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.154; unit 1846 -->

[Exigences]

<!-- Source EN PDF p.154; unit 1847 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.154; unit 1848 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.154; unit 1849 -->

#### 8.4.12  rk_aiq_uapi2_setOpZoomPosition {#8412--rk_aiq_uapi2_setopzoomposition}

<!-- Source EN PDF p.154; unit 1850 -->

- Description -Déterminez la position du zoom, modifiez la position du zoom.

<!-- Source EN PDF p.154; unit 1851 -->

-Grammar

<!-- Source EN PDF p.154; unit 1852 -->

```text
 XCamReturn rk_aiq_uapi2_setOpZoomPosition(const rk_aiq_sys_ctx_t* ctx, int pos);
```

<!-- Source EN PDF p.154; unit 1853 -->

-Paramètres

<!-- Source EN PDF p.155; unit 1854 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pos | zoom, la plage de valeurs est déterminée par rk_aiq_uapi2_getZoomRange | Entrée |

<!-- Source EN PDF p.155; unit 1855 -->

Valeur de retour

<!-- Source EN PDF p.155; unit 1856 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.155; unit 1857 -->

[Exigences]

<!-- Source EN PDF p.155; unit 1858 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.155; unit 1859 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.155; unit 1860 -->

#### 8.4.13  rk_aiq_uapi2_getOpZoomPosition {#8413--rk_aiq_uapi2_getopzoomposition}

<!-- Source EN PDF p.155; unit 1861 -->

Description Obtenir l'emplacement du zoom.

<!-- Source EN PDF p.155; unit 1862 -->

-Grammar

<!-- Source EN PDF p.155; unit 1863 -->

```text
 XCamReturn rk_aiq_uapi2_getOpZoomPosition(const rk_aiq_sys_ctx_t* ctx, int *pos);
```

<!-- Source EN PDF p.155; unit 1864 -->

-Paramètres

<!-- Source EN PDF p.155; unit 1865 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pos | zoom | Sortie |

<!-- Source EN PDF p.155; unit 1866 -->

Valeur de retour

<!-- Source EN PDF p.155; unit 1867 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.155; unit 1868 -->

[Exigences]

<!-- Source EN PDF p.155; unit 1869 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.155; unit 1870 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.156; unit 1871 -->

#### 8.4.14  rk_aiq_uapi2_endOpZoomChange {#8414--rk_aiq_uapi2_endopzoomchange}

<!-- Source EN PDF p.156; unit 1872 -->

-Description - Terminer le réglage de la position du périphérique zoom, appeler après le rk_aiq_uapi_setOpZoomPosition, et effectuer l'action de focus après avoir été appelé.

<!-- Source EN PDF p.156; unit 1873 -->

-Grammar

<!-- Source EN PDF p.156; unit 1874 -->

```text
 XCamReturn rk_aiq_uapi2_endOpZoomChange(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.156; unit 1875 -->

-Paramètres

<!-- Source EN PDF p.156; unit 1876 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.156; unit 1877 -->

Valeur de retour

<!-- Source EN PDF p.156; unit 1878 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.156; unit 1879 -->

[Exigences]

<!-- Source EN PDF p.156; unit 1880 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.156; unit 1881 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.156; unit 1882 -->

#### 8.4.15  rk_aiq_uapi2_getFocusRange {#8415--rk_aiq_uapi2_getfocusrange}

<!-- Source EN PDF p.156; unit 1883 -->

-Description Obtenir la valeur de la plage de mise au point, qui est utilisée pour limiter l'entrée du paramètre de code de mise au point rk_aiq_uapi_setFocusPosition.

<!-- Source EN PDF p.156; unit 1884 -->

-Grammar

<!-- Source EN PDF p.156; unit 1885 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusRange(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_af_focusrange* range);
```

<!-- Source EN PDF p.156; unit 1886 -->

-Paramètres

<!-- Source EN PDF p.156; unit 1887 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| gamme | Portée mobile focale, se référer à la structure rk_aiq_af_focusrange | Sortie |

<!-- Source EN PDF p.156; unit 1888 -->

Valeur de retour

<!-- Source EN PDF p.157; unit 1889 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.157; unit 1890 -->

[Exigences]

<!-- Source EN PDF p.157; unit 1891 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.157; unit 1892 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.157; unit 1893 -->

#### 8.4.16  rk_aiq_uapi2_setFocusPosition {#8416--rk_aiq_uapi2_setfocusposition}

<!-- Source EN PDF p.157; unit 1894 -->

- Description - Réglez la position de mise au point en mode de mise au point manuelle.

<!-- Source EN PDF p.157; unit 1895 -->

-Grammar

<!-- Source EN PDF p.157; unit 1896 -->

```text
 XCamReturn rk_aiq_uapi2_setFocusPosition(const rk_aiq_sys_ctx_t* ctx, unsigned
 short code);
```

<!-- Source EN PDF p.157; unit 1897 -->

-Paramètres

<!-- Source EN PDF p.157; unit 1898 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| coder | Valeur du code de focus, la plage de valeurs est déterminée par rk_aiq_uapi2_getFocusRange | Entrée |

<!-- Source EN PDF p.157; unit 1899 -->

Valeur de retour

<!-- Source EN PDF p.157; unit 1900 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.157; unit 1901 -->

[Exigences]

<!-- Source EN PDF p.157; unit 1902 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.157; unit 1903 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.157; unit 1904 -->

#### 8.4.17  rk_aiq_uapi2_getFocusPosition {#8417--rk_aiq_uapi2_getfocusposition}

<!-- Source EN PDF p.157; unit 1905 -->

Description Obtenir la position de focalisation actuelle.

<!-- Source EN PDF p.157; unit 1906 -->

-Grammar

<!-- Source EN PDF p.157; unit 1907 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusPosition(const rk_aiq_sys_ctx_t* ctx, unsigned
 short *code);
```

<!-- Source EN PDF p.158; unit 1908 -->

-Paramètres

<!-- Source EN PDF p.158; unit 1909 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| coder | Valeur du code de focalisation | Sortie |

<!-- Source EN PDF p.158; unit 1910 -->

Valeur de retour

<!-- Source EN PDF p.158; unit 1911 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.158; unit 1912 -->

[Exigences]

<!-- Source EN PDF p.158; unit 1913 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.158; unit 1914 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.158; unit 1915 -->

#### 8.4.18  rk_aiq_uapi2_startZoomCalib {#8418--rk_aiq_uapi2_startzoomcalib}

<!-- Source EN PDF p.158; unit 1916 -->

Description Effectuer la correction du module de moteur électrique.

<!-- Source EN PDF p.158; unit 1917 -->

-Grammar

<!-- Source EN PDF p.158; unit 1918 -->

```text
 XCamReturn rk_aiq_uapi2_startZoomCalib(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.158; unit 1919 -->

-Paramètres

<!-- Source EN PDF p.158; unit 1920 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.158; unit 1921 -->

Valeur de retour

<!-- Source EN PDF p.158; unit 1922 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.158; unit 1923 -->

[Exigences]

<!-- Source EN PDF p.158; unit 1924 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.158; unit 1925 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.159; unit 1926 -->

#### 8.4.19  rk_aiq_uapi2_resetZoom {#8419--rk_aiq_uapi2_resetzoom}

<!-- Source EN PDF p.159; unit 1927 -->

Description Réinitialisez un module de moteur électrique.

<!-- Source EN PDF p.159; unit 1928 -->

-Grammar

<!-- Source EN PDF p.159; unit 1929 -->

```text
 XCamReturn rk_aiq_uapi2_resetZoom(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.159; unit 1930 -->

-Paramètres

<!-- Source EN PDF p.159; unit 1931 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.159; unit 1932 -->

Valeur de retour

<!-- Source EN PDF p.159; unit 1933 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.159; unit 1934 -->

[Exigences]

<!-- Source EN PDF p.159; unit 1935 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.159; unit 1936 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.159; unit 1937 -->

### 8.5 Types de données API au niveau fonctionnel {#85---functional-level-api-data-types}

<!-- Source EN PDF p.159; unit 1938 -->

#### 8.5.1  opMode_t {#851--opmode_t}

<!-- Source EN PDF p.159; unit 1939 -->

- Description -Définition du mode de travail des statistiques d'information AF

<!-- Source EN PDF p.159; unit 1940 -->

Définition

<!-- Source EN PDF p.159; unit 1941 -->

```text
 typedef enum opMode_e {
     OP_AUTO   = 0,
     OP_MANUAL = 1,
     OP_SEMI_AUTO = 2,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.159; unit 1942 -->

Membre

<!-- Source EN PDF p.160; unit 1943 -->

| Nom du membre | Descriptif |
|---|---|
| OP_AUTO | Mode Autofocus, en exécutant l'algorithme AF intégré |
| OP_MANUAL | Mode de mise au point manuelle, arrêter l'algorithme AF intégré |
| OP_SEMI_AUTO | Mode semi-autofocus, appel API position zoom pour effectuer un autofocus |

<!-- Source EN PDF p.160; unit 1944 -->

#### 8.5.2  rk_aiq_af_zoomrange {#852--rk_aiq_af_zoomrange}

<!-- Source EN PDF p.160; unit 1945 -->

-Description -Définition de la plage de valeurs de zoom

<!-- Source EN PDF p.160; unit 1946 -->

Définition

<!-- Source EN PDF p.160; unit 1947 -->

```text
 typedef struct {
     int min_pos;
     int max_pos;
     float min_fl;
     float max_fl;
 } rk_aiq_af_zoomrange;
```

<!-- Source EN PDF p.160; unit 1948 -->

Membre

<!-- Source EN PDF p.160; unit 1949 -->

| Nom du membre | Descriptif |
|---|---|
| min_pos | zoom minimum |
| max_pos | zoommax |
| min_fl | Longueur focale minimale |
| max_fl | Longueur focale maximale |

<!-- Source EN PDF p.160; unit 1950 -->

#### 8.5.3  rk_aiq_af_focusrange {#853--rk_aiq_af_focusrange}

<!-- Source EN PDF p.160; unit 1951 -->

-Description -Définition de la plage de valeurs de focus

<!-- Source EN PDF p.160; unit 1952 -->

Définition

<!-- Source EN PDF p.160; unit 1953 -->

```text
 typedef struct {
     int min_pos;
     int max_pos;
 } rk_aiq_af_focusrange;
```

<!-- Source EN PDF p.160; unit 1954 -->

Membre

<!-- Source EN PDF p.160; unit 1955 -->

| Nom du membre | Descriptif |
|---|---|
| min_pos | Concentration minimale |
| max_pos | Thème Max |

<!-- Source EN PDF p.161; unit 1956 -->

#### 8.5.4  rk_aiq_af_result_t {#854--rk_aiq_af_result_t}

<!-- Source EN PDF p.161; unit 1957 -->

Description Définition des résultats de recherche AF

<!-- Source EN PDF p.161; unit 1958 -->

Définition

<!-- Source EN PDF p.161; unit 1959 -->

```text
 typedef enum rk_aiq_af_sec_stat_e
 {
     RK_AIQ_AF_SEARCH_INVAL   = 0,
     RK_AIQ_AF_SEARCH_RUNNING = 1,
     RK_AIQ_AF_SEARCH_END     = 2
 } rk_aiq_af_sec_stat_t;
 typedef struct {
     rk_aiq_af_sec_stat_t stat;
     int32_t final_pos;
 } rk_aiq_af_result_t;
```

<!-- Source EN PDF p.161; unit 1960 -->

Membre

<!-- Source EN PDF p.161; unit 1961 -->

| Nom du membre | Descriptif |
|---|---|
| statistique | État de la mise en œuvre |
| final_pos | Lieu de focalisation final |

<!-- Source EN PDF p.161; unit 1962 -->

### 8.6 Référence API au niveau du module {#86---module-level-api-reference}

<!-- Source EN PDF p.161; unit 1963 -->

#### 8.6.1  rk_aiq_user_api2_af_SetAttrib {#861--rk_aiq_user_api2_af_setattrib}

<!-- Source EN PDF p.161; unit 1964 -->

-Désignation -Déterminez les propriétés de focus.

<!-- Source EN PDF p.161; unit 1965 -->

-Grammar

<!-- Source EN PDF p.161; unit 1966 -->

```text
 XCamReturn
 rk_aiq_user_api2_af_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_af_attrib_t
 attr);
```

<!-- Source EN PDF p.161; unit 1967 -->

-Paramètres

<!-- Source EN PDF p.161; unit 1968 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du paramètre de focalisation | Entrée |

<!-- Source EN PDF p.161; unit 1969 -->

Valeur de retour

<!-- Source EN PDF p.162; unit 1970 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.162; unit 1971 -->

[Exigences]

<!-- Source EN PDF p.162; unit 1972 -->

En-tête : rk_aiq_user_api2_af.h

<!-- Source EN PDF p.162; unit 1973 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.162; unit 1974 -->

#### 8.6.2  rk_aiq_user_api2_af_GetAttrib {#862--rk_aiq_user_api2_af_getattrib}

<!-- Source EN PDF p.162; unit 1975 -->

Description Obtient les propriétés de focus.

<!-- Source EN PDF p.162; unit 1976 -->

-Grammar

<!-- Source EN PDF p.162; unit 1977 -->

```text
 XCamReturn
 rk_aiq_user_api2_af_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_af_attrib_t
 *attr);
```

<!-- Source EN PDF p.162; unit 1978 -->

-Paramètres

<!-- Source EN PDF p.162; unit 1979 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du paramètre de focalisation | Sortie |

<!-- Source EN PDF p.162; unit 1980 -->

Valeur de retour

<!-- Source EN PDF p.162; unit 1981 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.162; unit 1982 -->

[Exigences]

<!-- Source EN PDF p.162; unit 1983 -->

En-tête : rk_aiq_user_api2_af.h

<!-- Source EN PDF p.162; unit 1984 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.163; unit 1985 -->

### 8.7 Types de données API au niveau du module {#87---module-level-api-data-types}

<!-- Source EN PDF p.163; unit 1986 -->

#### 8.7.1  RKAIQ_AF_MODE {#871--rkaiq_af_mode}

<!-- Source EN PDF p.163; unit 1987 -->

-Description -Définit le mode d'exploitation de focus

<!-- Source EN PDF p.163; unit 1988 -->

Définition

<!-- Source EN PDF p.163; unit 1989 -->

```text
 typedef enum _RKAIQ_AF_MODE
 {
     RKAIQ_AF_MODE_NOT_SET = -1,
     RKAIQ_AF_MODE_AUTO,
     RKAIQ_AF_MODE_MACRO,
     RKAIQ_AF_MODE_INFINITY,
     RKAIQ_AF_MODE_FIXED,
     RKAIQ_AF_MODE_EDOF,
     RKAIQ_AF_MODE_CONTINUOUS_VIDEO,
     RKAIQ_AF_MODE_CONTINUOUS_PICTURE,
     RKAIQ_AF_MODE_ONESHOT_AFTER_ZOOM,
 } RKAIQ_AF_MODE;
```

<!-- Source EN PDF p.163; unit 1990 -->

Membre

<!-- Source EN PDF p.163; unit 1991 -->

| Nom du membre | Descriptif |
|---|---|
| RKAIQ_AF_MODE_NOT_SET | Le mode focus n'est pas défini |
| RKAIQ_AF_MODE_AUTO | Mode Autofocus |
| RKAIQ_AF_MODE_MACRO | Mode de mise au point macro |
| RKAIQ_AF_MODE_INFINITY | Mode de focalisation longue |
| RKAIQ_AF_MODE_FIXED | Mode de mise au point fixe |
| RKAIQ_AF_MODE_EDOF | Profondeur du mode de focalisation sur le terrain |
| RKAIQ_AF_MODE_CONTINUOUS_VIDEO | Mode de mise au point continue lisse |
| RKAIQ_AF_MODE_CONTINUOUS_PICTURE | Mode de mise au point continue rapide |
| RKAIQ_AF_MODE_ONESHOT_AFTER_ZOOM | Mode semi-autofocus, réglage de la position du zoom, déclencher automatiquement un focus |

<!-- Source EN PDF p.163; unit 1992 -->

#### 8.7.2  RKAIQ_AF_HWVER {#872--rkaiq_af_hwver}

<!-- Source EN PDF p.163; unit 1993 -->

-Description -Définit le mode d'exploitation de focus

<!-- Source EN PDF p.163; unit 1994 -->

Définition

<!-- Source EN PDF p.164; unit 1995 -->

```text
 typedef enum _RKAIQ_AF_HWVER
 {
     RKAIQ_AF_HW_V20 = 0,
     RKAIQ_AF_HW_V30,
     RKAIQ_AF_HW_VMAX
 } RKAIQ_AF_HWVER;
```

<!-- Source EN PDF p.164; unit 1996 -->

Membre

<!-- Source EN PDF p.164; unit 1997 -->

| Nom du membre | Descriptif |
|---|---|
| RKAIQ_AF_HW_V20 | AF hardware version 2.0 |
| RKAIQ_AF_HW_V30 | AF hardware version 3.0 |

<!-- Source EN PDF p.164; unit 1998 -->

#### 8.7.3  rk_aiq_af_algo_meas_v30_t {#873--rk_aiq_af_algo_meas_v30_t}

<!-- Source EN PDF p.164; unit 1999 -->

- Description -Définition du mode de travail des statistiques d'information AF

<!-- Source EN PDF p.164; unit 2000 -->

Définition

<!-- Source EN PDF p.164; unit 2001 -->

```text
 typedef struct {
     unsigned char af_en;
     unsigned char rawaf_sel;
     unsigned char gamma_en;
     unsigned char gaus_en;
     unsigned char v1_fir_sel;
     unsigned char hiir_en;
     unsigned char viir_en;
     unsigned char v1_fv_outmode;    // 0 square, 1 absolute
     unsigned char v2_fv_outmode;    // 0 square, 1 absolute
     unsigned char h1_fv_outmode;    // 0 square, 1 absolute
     unsigned char h2_fv_outmode;    // 0 square, 1 absolute
     unsigned char ldg_en;
     unsigned char accu_8bit_mode;   //fix to 1
     unsigned char ae_mode;
     unsigned char y_mode;           //fix to 0
     unsigned char line_en[RKAIQ_RAWAF_LINE_NUM];
     unsigned char line_num[RKAIQ_RAWAF_LINE_NUM];
     unsigned char window_num;
     unsigned short wina_h_offs;
     unsigned short wina_v_offs;
     unsigned short wina_h_size;
     unsigned short wina_v_size;
     unsigned short winb_h_offs;
     unsigned short winb_v_offs;
     unsigned short winb_h_size;
     unsigned short winb_v_size;
     unsigned short gamma_y[RKAIQ_RAWAF_GAMMA_NUM];
     // [old version param]
     unsigned short thres;
     unsigned char shift_sum_a;
     unsigned char shift_sum_b;
     unsigned char shift_y_a;
     unsigned char shift_y_b;
```

<!-- Source EN PDF p.165; unit 2002 -->

```text
     /**********[Vertical IIR (v1 & v2)]************/
     short v1_iir_coe[9];
     short v1_fir_coe[3];
     short v2_iir_coe[3];
     short v2_fir_coe[3];
     /**********[Horizontal IIR (h1 & h2)]************/
     short h1_iir1_coe[6];
     short h2_iir1_coe[6];
     short h1_iir2_coe[6];
     short h2_iir2_coe[6];
     /**********[Focus value statistic param]**********/
     // level depended gain
     // input8 lumi, output8bit gain
     unsigned char h_ldg_lumth[2];    //luminance thresh
     unsigned char h_ldg_gain[2];     //gain for [minLum,maxLum]
     unsigned short h_ldg_gslp[2];    //[slope_low,-slope_high]
     unsigned char v_ldg_lumth[2];
     unsigned char v_ldg_gain[2];
     unsigned short v_ldg_gslp[2];
     // coring
     unsigned short v_fv_thresh;
     unsigned short h_fv_thresh;
     // left shift, more needed if outmode=square
     unsigned char v1_fv_shift; //only for sel1
     unsigned char v2_fv_shift;
     unsigned char h1_fv_shift;
     unsigned char h2_fv_shift;
     /**********[High light]**********/
     unsigned short highlit_thresh;
 }  rk_aiq_af_algo_meas_v30_t;
```

<!-- Source EN PDF p.165; unit 2003 -->

Membre

<!-- Source EN PDF p.166; unit 2004 -->

| Nom du membre | Descriptif |
|---|---|
| af_en | Si les statistiques d'information AF sont activées, 0 est désactivé, 1 est sur |
| rawaf_sel | Sélectionnez le canal des statistiques d'information AF, la plage de valeurs est 0-3, la sélection longue/medium/court/synthétique du canal correspondant au mode HDR, la sélection générale du canal moyen AF, le mode non HDR est réglé à 0 et le mode HDR est réglé à 1 |
| gamma_en | Module Gamma permet l'interrupteur, 0 est éteint, 1 est activé |
| gaus_en | Le réglage doit être fixé à 1 |
| v1_fir_sel | Le réglage doit être fixé à 1 |
| hiir_en | interrupteur H1/H2 activation canal, 0 est désactivé, 1 est activé |
| viir_en | interrupteur d'activation de canal V1/V2, 0 est désactivé et 1 est activé. Notez que lorsque le gamma_en est ouvert, le viir_en doit être réglé à 1 |
| v1_fv_outmode | Sélection de mode de sortie V1 canal FV, 0 pour mode carré, 1 pour mode valeur absolue |
| v2_fv_outmode | Sélection du mode de sortie FV canal V2, 0 pour le mode carré, 1 pour le mode valeur absolue |
| ldg_en | Fonction LDG activer interrupteur, 0 est désactivé, 1 est activé |
| accu_8bit_mode | Le réglage doit être fixé à 1 |
| ae_mode | Lorsque le ae_mode est réglé à 1, RAWAF permet de calculer la luminosité en moyenne 15x15, en multipliant la logique du module RAWAE_BIG |
| y_mode | Le réglage doit être fixé à 0 |
| sobel_sel | Le réglage doit être fixé à 0 |
| v_dnscl_mode | Sélection de modes large et étroit, réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| from_awb | La valeur des données statistiques de l'AF est obtenue auprès de l'AWB |
| from_ynr | Les données statistiques de l'AF sont obtenues à partir du fichier YNR |
| ae_config_use | Configuration fixe 0 |
| line_en | Actuellement inopérant |
| line_num | Actuellement inopérant |
| window_num | Le nombre de fenêtres en vigueur, lorsque la window_num est 1, WinA (fenêtre principale) prend effet; Lorsque la window_num est 2, Wina (fenêtre principale) et Winb (fenêtre indépendante) prennent effet |
| wina_h_offs | La coordonnée horizontale du premier pixel dans le coin supérieur gauche de WinA (fenêtre principale), qui doit être supérieure ou égale à 2 |
| wina_v_offs | La coordonnée verticale du premier pixel dans le coin supérieur gauche du wina (fenêtre principale), qui doit être supérieure ou égale à 1 |

<!-- Source EN PDF p.167; unit 2005 -->

| Nom du membre | Descriptif |
|---|---|
| wina_h_size | la largeur de la fenêtre de Wina (fenêtre principale), qui doit être inférieure à la largeur d'image -2-wina_h_offs; La valeur doit également être un multiple de 15; |
| wina_v_size | la hauteur de la fenêtre de Wina (fenêtre principale), qui doit être inférieure à la hauteur de l'image -2-wina_v_offs; La valeur doit également être un multiple de 15; |
| winb_h_offs | La coordonnée horizontale du premier pixel dans le coin supérieur gauche du winb (fenêtre séparée), qui doit être supérieure ou égale à 2 |
| winb_v_offs | La coordination verticale du premier pixel dans le coin supérieur gauche du winb (fenêtre autonome), qui doit être supérieure ou égale à 1 |
| winb_h_size | La largeur de la fenêtre de wumb (fenêtre indépendante), qui doit être inférieure à la largeur de l'image -2-wina_h_offs |
| winb_v_size | La hauteur de la fenêtre du winb (fenêtre indépendante), qui doit être inférieure à la hauteur de l'image -2-wina_v_offs |
| gamma_y | La valeur y du tableau gamma, la plage de valeurs est de 0-1023; Le segment de coordonnées x est de 0 à 1023: 16 16 16 16 32 32 32 64 64 64 128 128 128 128 128 128 |
| les thres | Le seuil statistique de gain de la force de frappe b (fenêtre indépendante), lorsque la valeur fv calculée est inférieure à cette valeur, la valeur fv est changée à 0, ce qui peut réduire l'influence du bruit, et la plage de valeurs est de 0-0xFFF |
| shift_sum_a | Actuellement indisponible, réglage fixe à 0 |
| shift_y_a | Actuellement indisponible, réglage fixe à 0 |
| v1_iir_coe[9] | Le coefficient 3X3 IIR pour le canal V1 est réglé en fonction de la sortie de l'outil AF Filter Factor Generation |
| v1_fir_coe[3] | Le facteur FIR 1x3 pour le canal V1 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| v2_iir_coe[3] | Le coefficient RII 1x3 pour le canal V2 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| v2_fir_coe[3] | Le facteur FIR 1x3 pour le canal V2 est réglé en fonction de la sortie de l'outil AF Filter Factor Generation |
| h1_iir1_coe[6] | Le coefficient 1X6 IIR1 pour le canal H1, réglé selon la sortie de l'outil AF Filter Factor Generation |
| h2_iir1_coe[6] | Le coefficient 1X6 IIR1 pour le canal H2 est réglé en fonction de la sortie de l'outil AF Filter Factor Generation |
| h1_iir2_coe[6] | Le coefficient 1X6 IIR2 pour le canal H1 est réglé en fonction de la sortie de l'outil AF Filter Factor Generation |
| h2_iir2_coe[6] | 1X6 coefficient IIR2 pour canal H2, réglé selon la sortie de l'outil de génération de coefficients de filtre AF |

<!-- Source EN PDF p.168; unit 2006 -->

| Nom du membre | Descriptif |
|---|---|
| h_ldg_lumth[2] | Le coefficient de seuil de luminosité du module ldg utilisé pour les canaux H1/H2, 0 est défini pour la zone noire gauche, 1 est défini pour la zone de mise en évidence droite, et la plage de valeurs est de 0~255 |
| h_ldg_gain[2] | La valeur de gain minimum du module ldg utilisé pour les canaux H1/H2, 0 est la valeur de réglage de la zone noire gauche, 1 est la valeur de réglage de la zone de mise en évidence droite, la plage de valeurs est 0~255 |
| h_ldg_gslp[2] | Le coefficient de pente du module ldg utilisé pour les canaux H1/H2, 0 est défini pour la zone noire gauche, 1 est défini pour la zone de mise en évidence droite et la plage de valeurs est de 0~65535 |
| v_ldg_lumth[2] | Le coefficient de luminosité du module ldg utilisé pour les canaux V1/V2, 0 est défini pour la zone noire gauche, 1 est la zone de mise en évidence droite et la plage de valeurs est 0~255 |
| v_ldg_gain[2] | La valeur de gain minimum du module ldg utilisé pour les canaux V1/V2, 0 est la zone sombre gauche, 1 est la zone de surbrillance droite, la plage de valeurs est 0~255 |
| v_ldg_gslp[2] | La valeur de gain minimum du module ldg utilisé pour les canaux V1/V2, 0 est la zone sombre gauche, 1 est la zone de surbrillance droite, la plage de valeurs est 0~255 |
| v_fv_thresh | Pour le seuil statistique AF des canaux V1/V2, lorsque la valeur fv calculée est inférieure à cette valeur, la valeur fv est changée à 0, ce qui peut réduire l'influence du bruit et la plage de valeurs est 0-0x0FFF |
| h_fv_thresh | Pour le seuil statistique AF utilisé pour les canaux H1/H2, lorsque la valeur fv calculée est inférieure à cette valeur, la valeur fv est changée à 0, ce qui peut réduire l'influence du bruit, et la plage de valeurs est de 0-0x0FFF |
| v1_fv_shift | La valeur de la valeur de la merde de la valeur fv utilisée pour le canal V1 déplacera la valeur fv à droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| v2_fv_shift | La valeur de la valeur fv utilisée pour le canal V2 de la merde de bits déplacera la valeur fv à droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| h1_fv_shift | La valeur de la valeur fv utilisée pour le canal H1 de la merde de bits déplacera la valeur fv vers la droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| h2_fv_shift | La valeur de bit de merde de la valeur fv utilisée pour le canal H2 déplacera la valeur fv à droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| highlit_thresh | Indique le seuil des statistiques de points forts, lorsqu'il est supérieur à cette valeur, il est considéré comme un point fort et il est inclus dans les statistiques, et seul le nombre de points forts dans chaque domaine est accumulé, et la plage de valeurs est 0- 0x0FFF |

<!-- Source EN PDF p.169; unit 2007 -->

#### 8.7.4  rk_aiq_af_attrib_t {#874--rk_aiq_af_attrib_t}

<!-- Source EN PDF p.169; unit 2008 -->

-Description - Informations de configuration de focus

<!-- Source EN PDF p.169; unit 2009 -->

Définition

<!-- Source EN PDF p.169; unit 2010 -->

```text
 typedef struct rk_aiq_af_attrib_s {
     rk_aiq_uapi_sync_t sync;
     RKAIQ_AF_MODE AfMode;
     RKAIQ_AF_HWVER AfHwVer;
     bool contrast_af;
     bool laser_af;
     bool pdaf;
     int h_offs;
     int v_offs;
     unsigned int h_size;
     unsigned int v_size;
     short fixedModeDefCode;
     short macroModeDefCode;
     short infinityModeDefCode;
     union {
         rk_aiq_af_algo_meas_v20_t manual_meascfg;
         rk_aiq_af_algo_meas_v30_t manual_meascfg_v30;
     };
 } rk_aiq_af_attrib_t;
```

<!-- Source EN PDF p.169; unit 2011 -->

Membre

<!-- Source EN PDF p.170; unit 2012 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour plus d'informations sur les API asynchrones synchrones, consultez les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| Mode d'accès | Mode de mise au point |
| contrast_af | Activer la mise au point du contraste |
| laser_af | Activer la focalisation laser |
| Pdaf | Activer la mise au point de la phase |
| h_offs | La coordination horizontale de départ de la fenêtre de mise au point |
| v_offs | La coordination verticale de départ de la fenêtre de mise au point |
| h_size | Largeur de la fenêtre de mise au point |
| v_size | Hauteur de la fenêtre de mise au point |
| fixedModeDefCode | Valeur du code de focalisation |
| macroModeDefCode | La valeur du code stop en mode macrofocus est 0-value |
| infinityModeDefCode | La valeur de code de départ en mode focus à longue portée avec une plage de focus de -64 |
| manual_meascfg | Configuration des statistiques de Focus personnalisé AF2.0 |
| manual_meascfg_v30 | Configuration des statistiques de Focus personnalisé AF3.0 |

<!-- Source EN PDF p.170; unit 2013 -->

### 8.8 Instructions supplémentaires {#88---additional-instructions}

<!-- Source EN PDF p.170; unit 2014 -->

#### 8.8.1 Vérification du pilote du module moteur VCM {#881--vcm-motor-module-driver-verification}

<!-- Source EN PDF p.170; unit 2015 -->

1\. Indique si le courant de démarrage et le courant de terminaison du lecteur VCM sont correctement définis,

<!-- Source EN PDF p.170; unit 2016 -->

Tout d'abord, il est nécessaire d'obtenir des informations pertinentes sur le courant de départ et le courant de terminaison de l'usine de module.

<!-- Source EN PDF p.170; unit 2017 -->

Ensuite, sélectionnez quelques modules pour confirmer si l'information est correcte, comme suit :

<!-- Source EN PDF p.170; unit 2018 -->

En dts, réglez le courant de démarrage et le courant de terminaison à la plage maximale que le VCM peut supporter.

<!-- Source EN PDF p.170; unit 2019 -->

Passez le mode focus en mode manuel, réglez progressivement la position VCM à partir de 64, lorsque l'objectif commence à se déplacer et que l'objet téléfocus (plus de 10 mètres) est clair, enregistrez la valeur de position actuelle,

<!-- Source EN PDF p.170; unit 2020 -->

Le courant de démarrage est (vcm_max_mA - vcm_min_mA) \* (64 - curPos) / 64.

<!-- Source EN PDF p.170; unit 2021 -->

Continuer à ajuster la position de la VCM, et lorsque l'objet proche de la focalisation (10cm ou 20cm) est clair, enregistrer la valeur de position actuelle,

<!-- Source EN PDF p.170; unit 2022 -->

Le courant de terminaison est (vcm_max_mA - vcm_min_mA) \* (64 - curPos) / 64.

<!-- Source EN PDF p.170; unit 2023 -->

2\. Si la position de résidence finale est stable lorsque le MCV est déplacé dans différentes directions.

<!-- Source EN PDF p.171; unit 2024 -->

Passez du mode focus au mode manuel, sélectionnez une position, passez de 0 à cette position et de 64 à cette position, comparez si les deux images sont cohérentes dans la clarté et si les statistiques AF sont proches.

<!-- Source EN PDF p.171; unit 2025 -->

3\. La question de savoir si le temps nécessaire pour déplacer la lentille est correct.

<!-- Source EN PDF p.171; unit 2026 -->

#### 8.8.2 Vérification de l ' entraînement du module moteur électrique {#882--electric-motor-module-drive-verification}

<!-- Source EN PDF p.171; unit 2027 -->

1\. Indique si plusieurs mouvements à une seule étape et un mouvement à plusieurs étapes finissent par rester dans la même position

<!-- Source EN PDF p.171; unit 2028 -->

1\. d'abord sélectionner une position de zoom/focus pour que l'image atteigne l'état le plus clair, enregistrer la position actuelle du moteur et saisir une image A;

<!-- Source EN PDF p.171; unit 2029 -->

2\. Laisser le moteur zoom ou focus reculer un certain nombre de marches, puis déplacer le moteur zoom ou focus en une seule marche jusqu'à ce qu'il atteigne la position du moteur zoom/focus enregistrée, et saisir une image B;

<!-- Source EN PDF p.171; unit 2030 -->

3\. Laisser le moteur zoom ou focus revenir en arrière un certain nombre de pas, déplacer le moteur zoom ou focus une fois, atteindre la position du moteur zoom/focus enregistrée, et saisir une image C;

<!-- Source EN PDF p.171; unit 2031 -->

4\. Comparer si la clarté de l'image A, de l'image B et de l'image C est cohérente et si le champ de vision est cohérent;

<!-- Source EN PDF p.171; unit 2032 -->

2\. Indique si le moteur se déplace au hasard et finit par rester dans la même position

<!-- Source EN PDF p.171; unit 2033 -->

1\. d'abord sélectionner une position de zoom/focus pour que l'image atteigne l'état le plus clair, enregistrer la position actuelle du moteur et saisir une image A;

<!-- Source EN PDF p.171; unit 2034 -->

2\. Deuxièmement, laissez le moteur zoom ou focus se déplacer au hasard dans le script, déplacez-le 400 à 500 fois, retournez à la position du moteur zoom/focus d'origine et prenez une image B;

<!-- Source EN PDF p.171; unit 2035 -->

3\. Comparer l'image A et l'image B pour déterminer si la clarté est cohérente et si le champ de vision est cohérent;

<!-- Source EN PDF p.171; unit 2036 -->

3\. La position de résidence finale du moteur en mouvement est-elle la même?

<!-- Source EN PDF p.171; unit 2037 -->

1\. d'abord sélectionner une position de zoom/focus pour que l'image atteigne l'état le plus clair, enregistrer la position actuelle du moteur et saisir une image A;

<!-- Source EN PDF p.171; unit 2038 -->

2\. Deuxièmement, laissez le moteur zoom et focus se déplacer au hasard en même temps à travers le script, déplacez 400 à 500 fois, retournez à la position du moteur zoom/focus d'origine, et prenez une image B;

<!-- Source EN PDF p.171; unit 2039 -->

3\. Comparer l'image A et l'image B pour déterminer si la clarté est cohérente et si le champ de vision est cohérent;

<!-- Source EN PDF p.171; unit 2040 -->

## 9. IMGPROC {#9---imgproc}

<!-- Source EN PDF p.171; unit 2041 -->

### 9.1 Aperçu général {#91---overview}

<!-- Source EN PDF p.171; unit 2042 -->

imgproc se réfère au module qui affecte l'effet de l'image.

<!-- Source EN PDF p.172; unit 2043 -->

### 9.2 Fusionner {#92---merge}

<!-- Source EN PDF p.172; unit 2044 -->

#### 9.2.1 Description de la caractéristique {#921--description-of-the-feature}

<!-- Source EN PDF p.172; unit 2045 -->

Fusion est un module qui combine plusieurs cadres d'une image en un seul cadre.

<!-- Source EN PDF p.172; unit 2046 -->

#### 9.2.2 Concepts importants {#922--important-concepts}

<!-- Source EN PDF p.172; unit 2047 -->

Entrée en vigueur dans et seulement en mode HDR.

<!-- Source EN PDF p.172; unit 2048 -->

#### 9.2.3 Référence API de niveau fonctionnel {#923--functional-level-api-reference}

<!-- Source EN PDF p.172; unit 2049 -->

#### 9.2.4 Référence API au niveau du module {#924--module-level-api-reference}

<!-- Source EN PDF p.172; unit 2050 -->

9.2.4.1  rk_aiq_user_api2_amerge_SetAttrib

<!-- Source EN PDF p.172; unit 2051 -->

-Désignation -Déterminez la propriété de fusion.

<!-- Source EN PDF p.172; unit 2052 -->

-Grammar

<!-- Source EN PDF p.172; unit 2053 -->

```text
 XCamReturn
 rk_aiq_user_api2_amerge_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 amerge_attrib_t attr);
```

<!-- Source EN PDF p.172; unit 2054 -->

-Paramètres

<!-- Source EN PDF p.172; unit 2055 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | La propriété du paramètre de fusion | Entrée |

<!-- Source EN PDF p.172; unit 2056 -->

Valeur de retour

<!-- Source EN PDF p.172; unit 2057 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.172; unit 2058 -->

[Exigences]

<!-- Source EN PDF p.172; unit 2059 -->

En-tête : rk_aiq_user_api2_amerge.h

<!-- Source EN PDF p.172; unit 2060 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.173; unit 2061 -->

9.2.4.2  rk_aiq_user_api2_amerge_GetAttrib

<!-- Source EN PDF p.173; unit 2062 -->

Description Obtenir la propriété de fusion.

<!-- Source EN PDF p.173; unit 2063 -->

-Grammar

<!-- Source EN PDF p.173; unit 2064 -->

```text
 XCamReturn
 rk_aiq_user_api2_amerge_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 amerge_attrib_t* attr);
```

<!-- Source EN PDF p.173; unit 2065 -->

-Paramètres

<!-- Source EN PDF p.173; unit 2066 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | La propriété du paramètre de fusion | Sortie |

<!-- Source EN PDF p.173; unit 2067 -->

Valeur de retour

<!-- Source EN PDF p.173; unit 2068 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.173; unit 2069 -->

[Exigences]

<!-- Source EN PDF p.173; unit 2070 -->

En-tête : rk_aiq_user_api2_amerge.h

<!-- Source EN PDF p.173; unit 2071 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.173; unit 2072 -->

#### 9.2.5 Types de données API au niveau du module {#925--module-level-api-data-types}

<!-- Source EN PDF p.173; unit 2073 -->

9.2.5.1  merge_OpMode_t

<!-- Source EN PDF p.173; unit 2074 -->

-Description -Définition du mode de fusion

<!-- Source EN PDF p.173; unit 2075 -->

Définition

<!-- Source EN PDF p.173; unit 2076 -->

```text
 typedef enum merge_OpModeV21_e {
     MERGE_OPMODE_API_OFF = 0,
     MERGE_OPMODE_MANU    = 1,
 } merge_OpModeV21_t;
```

<!-- Source EN PDF p.173; unit 2077 -->

Membre

<!-- Source EN PDF p.174; unit 2078 -->

| Nom du membre | Descriptif |
|---|---|
| MERGE_OPMODE_API_OFF | API est désactivée en mode, et l'algorithme est en mode AUTO, en utilisant le paramètre |
| MERGE_OPMODE_MANU | Mode manuel |

<!-- Source EN PDF p.174; unit 2079 -->

9.2.5.2  MergeBaseFrame_t

<!-- Source EN PDF p.174; unit 2080 -->

Description Définition des propriétés du cadre de référence lors du mélange

<!-- Source EN PDF p.174; unit 2081 -->

Définition

<!-- Source EN PDF p.174; unit 2082 -->

```text
 typedef enum MergeBaseFrame_e {
     BASEFRAME_LONG  = 0,
     BASEFRAME_SHORT = 1,
 } MergeBaseFrame_t;
```

<!-- Source EN PDF p.174; unit 2083 -->

Membre

<!-- Source EN PDF p.174; unit 2084 -->

| Nom du membre | Descriptif |
|---|---|
| BASEFRAME_LONG | Lors du mélange, les cadres longs sont utilisés comme référence |
| BASEFRAME_SHORT | Lors du mélange, les cadres courts sont utilisés comme référence |

<!-- Source EN PDF p.174; unit 2085 -->

9.2.5.3  MergeCurrCtlData_t

<!-- Source EN PDF p.174; unit 2086 -->

-Description -Définit les attributs de contrôle de fusion.

<!-- Source EN PDF p.174; unit 2087 -->

Définition

<!-- Source EN PDF p.174; unit 2088 -->

```text
 typedef struct MergeCurrCtlData_s {
     float Envlv;
     float MoveCoef;
 } MergeCurrCtlData_t;
```

<!-- Source EN PDF p.174; unit 2089 -->

Membre

<!-- Source EN PDF p.174; unit 2090 -->

| Nom du membre | Descriptif |
|---|---|
| Envlv | La luminosité ambiante actuelle varie de 0,1 à 0,000001 |
| Déplacer le coef | Le coefficient de mouvement actuel, la plage de valeurs : [0,1], la précision est de 0,000001, et la valeur est temporairement fixée. |

<!-- Source EN PDF p.175; unit 2091 -->

9.2.5.4  mMergeOECurveV21_t

<!-- Source EN PDF p.175; unit 2092 -->

-Description -Définition de la propriété Manual Merge Overexposure Curve

<!-- Source EN PDF p.175; unit 2093 -->

Définition

<!-- Source EN PDF p.175; unit 2094 -->

```text
 typedef struct mMergeOECurveV21_s {
     float Smooth;
     float Offset;
 } mMergeOECurveV21_t;
```

<!-- Source EN PDF p.175; unit 2095 -->

Membre

<!-- Source EN PDF p.175; unit 2096 -->

| Nom du membre | Descriptif |
|---|---|
| Lisse | La pente de la courbe de surexposition, la plage de valeurs [0,1], la valeur par défaut est 0,4 et la précision est 0,01. |
| Décalage | La valeur de décalage de la courbe de surexposition est dans la plage [108 280], la valeur par défaut est 210 et la précision est 0,1. |

<!-- Source EN PDF p.175; unit 2097 -->

9.2.5.5  mMergeMDCurveV21_t

<!-- Source EN PDF p.175; unit 2098 -->

Description Définition des propriétés de la courbe de mouvement en mode frame long

<!-- Source EN PDF p.175; unit 2099 -->

Définition

<!-- Source EN PDF p.175; unit 2100 -->

```text
 typedef struct mMergeMDCurveV21_s {
     float LM_smooth;
     float LM_offset;
     float MS_smooth;
     float MS_offset;
 } mMergeMDCurveV21_t;
```

<!-- Source EN PDF p.175; unit 2101 -->

Membre

<!-- Source EN PDF p.176; unit 2102 -->

| Nom du membre | Descriptif |
|---|---|
| LM_smooth | La pente de la courbe de mouvement entre le cadre long et le cadre moyen, la plage de valeur est [0,1], la valeur par défaut est 0,4 et la précision est 0,01. Sur la plate-forme RK356x, cette valeur est invalide. |
| LM_offset | La valeur de décalage de la courbe de mouvement entre le cadre long et le cadre moyen est dans la plage de [0,26,1], la valeur par défaut est 0,38, et la précision est 0,01. Sur la plate-forme RK356x, cette valeur est invalide |
| MS_smooth | La pente de la courbe de mouvement entre les cadres moyens et courts, la plage de valeur est [0,1], la valeur par défaut est 0,4 et la précision est 0,01. |
| MS_offset | La valeur de l'écart de courbe de mouvement entre le cadre moyen et le cadre court est [0,26,1], la valeur par défaut est 0,38, et la précision est 0,01. |

<!-- Source EN PDF p.176; unit 2103 -->

9.2.5.6  mMergeAttrV21_t

<!-- Source EN PDF p.176; unit 2104 -->

-Description -Définit l'attribut de fusion manuelle dans RK3588.

<!-- Source EN PDF p.176; unit 2105 -->

Définition

<!-- Source EN PDF p.176; unit 2106 -->

```text
 typedef struct mMergeAttrV21_s {
     mMergeOECurveV21_t OECurve;
     mMergeMDCurveV21_t MDCurve;
 } mMergeAttrV21_t;
```

<!-- Source EN PDF p.176; unit 2107 -->

Membre

<!-- Source EN PDF p.176; unit 2108 -->

| Nom du membre | Descriptif |
|---|---|
| OECOurve | Paramètre de courbe de surexposition |
| MDCurve | Paramètre du profil de mouvement |

<!-- Source EN PDF p.176; unit 2109 -->

9.2.5.7  mergeAttrV21_t

<!-- Source EN PDF p.176; unit 2110 -->

-Description - Configurer l'attribut fusion sous la puce RK356x

<!-- Source EN PDF p.176; unit 2111 -->

Définition

<!-- Source EN PDF p.176; unit 2112 -->

```text
 typedef struct mergeAttrV21_s {
     merge_OpModeV21_t    opMode;
     mMergeAttrV21_t      stManual;
     MergeCurrCtlData_t   CtlInfo;
 } mergeAttrV21_t;
```

<!-- Source EN PDF p.176; unit 2113 -->

Membre

<!-- Source EN PDF p.177; unit 2114 -->

| Nom du membre | Descriptif |
|---|---|
| opMode | Sélection du mode |
| stManual | Propriété de fusion manuelle |
| CtlInfo | Paramètres de quantité de contrôle |

<!-- Source EN PDF p.177; unit 2115 -->

9.2.5.8  mLongFrameModeData_t

<!-- Source EN PDF p.177; unit 2116 -->

- Description -Définit les propriétés des paramètres de contrôle en mode frame long

<!-- Source EN PDF p.177; unit 2117 -->

Définition

<!-- Source EN PDF p.177; unit 2118 -->

```text
 typedef struct mLongFrameModeData_s {
     mMergeOECurveV21_t OECurve;
     mMergeMDCurveV21_t MDCurve;
 } mLongFrameModeData_t;
```

<!-- Source EN PDF p.177; unit 2119 -->

Membre

<!-- Source EN PDF p.177; unit 2120 -->

| Nom du membre | Descriptif |
|---|---|
| OECOurve | Paramètres de courbe de surexposition |
| MDCurve | Paramètres du profil de mouvement |

<!-- Source EN PDF p.177; unit 2121 -->

9.2.5.9  mMergeMDCurveV30Short_t

<!-- Source EN PDF p.177; unit 2122 -->

Description Définition des propriétés de la courbe de mouvement en mode image courte

<!-- Source EN PDF p.177; unit 2123 -->

Définition

<!-- Source EN PDF p.177; unit 2124 -->

```text
 typedef struct mMergeMDCurveV30Short_s{
     float Coef;
     float ms_thd0;
     float lm_thd0;
 } mMergeMDCurveV30Short_t;
```

<!-- Source EN PDF p.177; unit 2125 -->

Membre

<!-- Source EN PDF p.178; unit 2126 -->

| Nom du membre | Descriptif |
|---|---|
| Coef | Coefficient de contrôle, plage de valeurs [0,1], valeur par défaut est 0,05, précision 0,0001. |
| ms_thd0 | Le coefficient de contrôle moyen et court a une plage de valeurs de [0,1], et la valeur par défaut est 0,0 et la précision est 0,1. |
| lm_thd0 | Le coefficient de contrôle moyen de long cadre a une plage de valeur de [0,1], la valeur par défaut est 0,0 et la précision est 0,1. |

<!-- Source EN PDF p.178; unit 2127 -->

9.2.5.10  mShortFrameModeData_t

<!-- Source EN PDF p.178; unit 2128 -->

-Description -Définition des propriétés des paramètres de contrôle en mode image courte

<!-- Source EN PDF p.178; unit 2129 -->

Définition

<!-- Source EN PDF p.178; unit 2130 -->

```text
 typedef struct mShortFrameModeData_s {
     mMergeOECurveV21_t      OECurve;
     mMergeMDCurveV30Short_t MDCurve;
 } mShortFrameModeData_t;
```

<!-- Source EN PDF p.178; unit 2131 -->

Membre

<!-- Source EN PDF p.178; unit 2132 -->

| Nom du membre | Descriptif |
|---|---|
| OECOurve | Paramètres de courbe de surexposition |
| MDCurve | Paramètres du profil de mouvement |

<!-- Source EN PDF p.178; unit 2133 -->

9.2.5.11  mMergeAttrV30_t

<!-- Source EN PDF p.178; unit 2134 -->

-Description -Définition de l'attribut de fusion manuelle dans RK3588

<!-- Source EN PDF p.178; unit 2135 -->

Définition

<!-- Source EN PDF p.178; unit 2136 -->

```text
 typedef struct mMergeAttrV30_s {
     MergeBaseFrame_t      BaseFrm;
     mLongFrameModeData_t  LongFrmModeData;
     mShortFrameModeData_t ShortFrmModeData;
 } mMergeAttrV30_t;
```

<!-- Source EN PDF p.178; unit 2137 -->

Membre

<!-- Source EN PDF p.178; unit 2138 -->

| Nom du membre | Descriptif |
|---|---|
| BaseFrm | Cadre de référence utilisé |
| LongFrmModeData | Lorsque la valeur de référence est un cadre long, les données de contrôle |

<!-- Source EN PDF p.179; unit 2139 -->

9.2.5.12  MergeOECurveV10_t

<!-- Source EN PDF p.179; unit 2140 -->

Description Définition des propriétés de la courbe de surexposition de fusion automatique

<!-- Source EN PDF p.179; unit 2141 -->

Définition

<!-- Source EN PDF p.179; unit 2142 -->

```text
 typedef struct MergeOECurveV10_s {
     float EnvLv[MERGE_ENVLV_STEP_MAX];
     float Smooth[MERGE_ENVLV_STEP_MAX];
     float Offset[MERGE_ENVLV_STEP_MAX];
 } MergeOECurveV10_t;
```

<!-- Source EN PDF p.179; unit 2143 -->

Membre

<!-- Source EN PDF p.179; unit 2144 -->

| Nom du membre | Descriptif |
|---|---|
| EnvLv | luminosité ambiante, plage de valeurs [0,1], 0: tout noir, 1: le plus lumineux. |
| Lisse | La pente de la courbe de surexposition, la plage de valeurs [0,1], la valeur par défaut est 0,4 et la précision est 0,01. |
| Décalage | La valeur de décalage de la courbe de surexposition est dans la plage [108 280], la valeur par défaut est 210 et la précision est 0,1. |

<!-- Source EN PDF p.179; unit 2145 -->

9.2.5.13  MergeMDCurveV10_t

<!-- Source EN PDF p.179; unit 2146 -->

Description Définition des propriétés de la courbe de mouvement en mode frame long

<!-- Source EN PDF p.179; unit 2147 -->

Définition

<!-- Source EN PDF p.179; unit 2148 -->

```text
 typedef struct MergeMDCurveV10_s {
     float MoveCoef[MERGE_ENVLV_STEP_MAX];
     float LM_smooth[MERGE_ENVLV_STEP_MAX];
     float LM_offset[MERGE_ENVLV_STEP_MAX];
     float MS_smooth[MERGE_ENVLV_STEP_MAX];
     float MS_offset[MERGE_ENVLV_STEP_MAX];
 } MergeMDCurveV10_t;
```

<!-- Source EN PDF p.179; unit 2149 -->

Membre

<!-- Source EN PDF p.180; unit 2150 -->

| Nom du membre | Descriptif |
|---|---|
| Déplacer le coef | Le degré de mouvement de l'écran, la plage de valeurs [0,1], où 0 représente un stationnaire complet, 1 représente un mouvement complet |
| LM_smooth | La pente de la courbe de mouvement entre les cadres longs et moyens, la plage de valeur est [0,1], et la valeur par défaut est 0,4. En mode HDR x2, il ne prend pas effet |
| LM_offset | La valeur de décalage de la courbe de mouvement entre les cadres longs et moyens est comprise entre [0,26,1] et la valeur par défaut est 0,38. En mode HDR x2, il ne prend pas effet |
| MS_smooth | La pente de la courbe de mouvement entre les cadres moyens et courts, la plage de valeurs est [0,1], et la valeur par défaut est 0,4. |
| MS_offset | La valeur de l'offset de courbe de mouvement entre le cadre moyen et le cadre court est [0.26,1], et la valeur par défaut est 0,38. |

<!-- Source EN PDF p.180; unit 2151 -->

9.2.5.14  MergeEachChnCurveV12_t

<!-- Source EN PDF p.180; unit 2152 -->

Description Définir les propriétés de la courbe de détection sous-canal en mode frame long

<!-- Source EN PDF p.180; unit 2153 -->

Définition

<!-- Source EN PDF p.180; unit 2154 -->

```text
 typedef struct MergeEachChnCurveV12_s {
     float EnvLv[MERGE_ENVLV_STEP_MAX];
     float Smooth[MERGE_ENVLV_STEP_MAX];
     float Offset[MERGE_ENVLV_STEP_MAX];
 } MergeEachChnCurveV12_t;
```

<!-- Source EN PDF p.180; unit 2155 -->

Membre

<!-- Source EN PDF p.180; unit 2156 -->

| Nom du membre | Descriptif |
|---|---|
| EnvLv | luminosité ambiante, plage de valeurs [0,1], 0: tout noir, 1: le plus lumineux. |
| Lisse | La pente de la courbe de surexposition sous-canale, la plage de valeurs [0,1], la valeur par défaut est 0,4 et la précision est 0,01. |
| Décalage | La valeur offset de la courbe de surexposition sous-canale, la plage de valeurs [0,1], la valeur par défaut est 0,38 et la précision est 0,01. |

<!-- Source EN PDF p.180; unit 2157 -->

9.2.5.15  LongFrameModeDataV12_t

<!-- Source EN PDF p.180; unit 2158 -->

- Description -Définit les propriétés des paramètres de contrôle en mode frame long

<!-- Source EN PDF p.180; unit 2159 -->

Définition

<!-- Source EN PDF p.181; unit 2160 -->

```text
 typedef struct LongFrameModeDataV12_s {
     bool                   EnableEachChn;
     MergeOECurveV10_t      OECurve;
     MergeMDCurveV10_t      MDCurve;
     MergeEachChnCurveV12_t EachChnCurve;
     float                  OECurve_damp;
     float                  MDCurveLM_damp;
     float                  MDCurveMS_damp;
 } LongFrameModeDataV12_t;
```

<!-- Source EN PDF p.181; unit 2161 -->

Membre

<!-- Source EN PDF p.181; unit 2162 -->

| Nom du membre | Descriptif |
|---|---|
| Activer chaqueChn | Interrupteur de détection de canaux fractionnés |
| OECOurve | Paramètres de courbe de surexposition |
| MDCurve | Paramètres du profil de mouvement |
| ChaqueChnCurve | Paramètres de la courbe de détection de canaux de partage |
| MDCurveLM_damp | Le coefficient de lissage de la variation de la courbe de mouvement entre les cadres longs et les cadres moyens est la proportion du paramètre frame actuel, la plage de valeurs est [0,1], et la valeur par défaut est 0,9. En mode HDR x2, il ne prend pas effet |
| MDCurveMS_damp | Le coefficient de lissage du changement de courbe de mouvement entre le cadre moyen et le cadre court est la proportion du paramètre courant, la plage de valeurs est [0,1] et la valeur par défaut est 0,9. |

<!-- Source EN PDF p.181; unit 2163 -->

9.2.5.16  MergeMDCurveV11Short_t

<!-- Source EN PDF p.181; unit 2164 -->

Description Définition des propriétés de la courbe de mouvement en mode image courte

<!-- Source EN PDF p.181; unit 2165 -->

Définition

<!-- Source EN PDF p.181; unit 2166 -->

```text
 typedef struct MergeMDCurveV11Short_s{
     float Coef;
     float ms_thd0;
     float lm_thd0;
 } MergeMDCurveV11Short_t;
```

<!-- Source EN PDF p.181; unit 2167 -->

Membre

<!-- Source EN PDF p.182; unit 2168 -->

| Nom du membre | Descriptif |
|---|---|
| Coef | Coefficient de contrôle, plage de valeurs [0,1], valeur par défaut est 0,05, précision 0,0001. |
| ms_thd0 | Le coefficient de contrôle moyen et court a une plage de valeurs de [0,1], et la valeur par défaut est 0,0 et la précision est 0,1. |
| lm_thd0 | Le coefficient de contrôle moyen de long cadre a une plage de valeur de [0,1], la valeur par défaut est 0,0 et la précision est 0,1. |

<!-- Source EN PDF p.182; unit 2169 -->

9.2.5.17  ShortFrameModeData_t

<!-- Source EN PDF p.182; unit 2170 -->

-Description -Définition des propriétés des paramètres de contrôle en mode image courte

<!-- Source EN PDF p.182; unit 2171 -->

Définition

<!-- Source EN PDF p.182; unit 2172 -->

```text
 typedef struct ShortFrameModeData_s {
     MergeOECurveV10_t      OECurve;
     MergeMDCurveV11Short_t MDCurve;
     float                  OECurve_damp;
     float                  MDCurve_damp;
 } ShortFrameModeData_t;
```

<!-- Source EN PDF p.182; unit 2173 -->

Membre

<!-- Source EN PDF p.182; unit 2174 -->

| Nom du membre | Descriptif |
|---|---|
| OECOurve | Paramètres de courbe de surexposition |
| MDCurve | Paramètres du profil de mouvement |
| OECurve_damp | Le coefficient de lissage du changement de la courbe de surexposition est la proportion du paramètre courant, la plage de valeurs est [0,1] et la valeur par défaut est 0,9. |
| MDCurve_damp | Le coefficient de lissage de la variation de la courbe de mouvement est la proportion du paramètre courant, la plage de valeurs est [0,1], et la valeur par défaut est 0,9. |

<!-- Source EN PDF p.182; unit 2175 -->

9.2.5.18  CalibDbV2_merge_V12_t

<!-- Source EN PDF p.182; unit 2176 -->

-Description -Définition de la propriété automerge

<!-- Source EN PDF p.182; unit 2177 -->

Définition

<!-- Source EN PDF p.183; unit 2178 -->

```text
 typedef struct CalibDbV2_merge_V12_s {
     MergeBaseFrame_t       BaseFrm;
     float                  ByPassThr;
     LongFrameModeDataV12_t LongFrmModeData;
     ShortFrameModeData_t   ShortFrmModeData;
 } CalibDbV2_merge_V12_t;
```

<!-- Source EN PDF p.183; unit 2179 -->

Membre

<!-- Source EN PDF p.183; unit 2180 -->

| Nom du membre | Descriptif |
|---|---|
| BaseFrm | Cadre de référence utilisé |
| ParPassThr | contourner le seuil de module actuel, plage de valeurs [0,1]. Si la différence de pourcentage entre la luminosité ambiante actuelle et la luminosité ambiante du cadre précédent est inférieure à ByPassThr, les paramètres de ce module ne sont pas mis à jour. |
| LongFrmModeData | Lorsque la valeur de référence est un cadre long, les données de contrôle |

<!-- Source EN PDF p.183; unit 2181 -->

9.2.5.19  MergeCurrCtlData_t

<!-- Source EN PDF p.183; unit 2182 -->

Description de la puce RK3588 sous configuration d'attribut de fusion

<!-- Source EN PDF p.183; unit 2183 -->

Définition

<!-- Source EN PDF p.183; unit 2184 -->

```text
 typedef struct mergeAttrV30_s {
     merge_OpModeV21_t    opMode;
     mMergeAttrV30_t      stManual;
     MergeCurrCtlData_t   CtlInfo;
 } mergeAttrV30_t;
```

<!-- Source EN PDF p.183; unit 2185 -->

Membre

<!-- Source EN PDF p.183; unit 2186 -->

| Nom du membre | Descriptif |
|---|---|
| opMode | Sélection du mode |
| stManual | Propriété de fusion manuelle |
| CtlInfo | Paramètres de quantité de contrôle |

<!-- Source EN PDF p.183; unit 2187 -->

9.2.5.20  mergeAttr_t

<!-- Source EN PDF p.183; unit 2188 -->

-Description -La propriété fusion est configurée

<!-- Source EN PDF p.183; unit 2189 -->

Définition

<!-- Source EN PDF p.184; unit 2190 -->

```text
 typedef struct mergeAttr_s {
     rk_aiq_uapi_sync_t  sync;
     mergeAttrV21_t      attrV21;
     mergeAttrV30_t      attrV30;
 } mergeAttr_t;
```

<!-- Source EN PDF p.184; unit 2191 -->

Membre

<!-- Source EN PDF p.184; unit 2192 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| attrV21 | L'attribut fusion sous la puce RK356x est invalide dans la puce RK3588 |
| attrV30 | L'attribut fusion sous la puce RK3588 est invalide dans la puce RK356x |

<!-- Source EN PDF p.184; unit 2193 -->

### 9,3 RDC {#93---drc}

<!-- Source EN PDF p.184; unit 2194 -->

#### 9.3.1 Description de la caractéristique {#931--description-of-the-feature}

<!-- Source EN PDF p.184; unit 2195 -->

DRC (High Dynamic Range Compression), qui compresse les images haute bit vers les images basse bit.

<!-- Source EN PDF p.184; unit 2196 -->

#### 9.3.2 Concepts importants {#932--important-concepts}

<!-- Source EN PDF p.184; unit 2197 -->

Le DRC peut être utilisé en mode linéaire ou HDR.

<!-- Source EN PDF p.184; unit 2198 -->

#### 9.3.3 Référence API au niveau des caractéristiques {#933--feature-level-api-reference}

<!-- Source EN PDF p.184; unit 2199 -->

9.3.3.1  rk_aiq_uapi2_setDrcGain

<!-- Source EN PDF p.184; unit 2200 -->

Description

<!-- Source EN PDF p.184; unit 2201 -->

Réglez rapidement les paramètres de courbe de DrcGain.

<!-- Source EN PDF p.184; unit 2202 -->

-Grammar

<!-- Source EN PDF p.184; unit 2203 -->

```text
 XCamReturn rk_aiq_uapi2_setDrcGain(const rk_aiq_sys_ctx_t* ctx, float Gain, float
 Alpha, float Clip);
```

À ce moment, le mode de l'api est DRC_OPMODE_DRC_GAIN, après avoir appelé l'interface, les paramètres de l'interface seront stockés dans stDrcGain, les trois paramètres qui constituent la courbe DrcGain sont déterminés par stDrcGain, et les autres paramètres du module RDC sont encore déterminés par les paramètres du module RDC dans le fichier json.

<!-- Source EN PDF p.184; unit 2204 -->

-Paramètres

<!-- Source EN PDF p.185; unit 2205 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Gain | Plage de valeurs de gain : [1,8] | Entrée |
| Alpha | Plage de valeurs alpha : [0,1] | Entrée |
| Couper | Plage de valeurs du clip : [0,64] | Entrée |

<!-- Source EN PDF p.185; unit 2206 -->

Valeur de retour

<!-- Source EN PDF p.185; unit 2207 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.185; unit 2208 -->

[Exigences]

<!-- Source EN PDF p.185; unit 2209 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.185; unit 2210 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.185; unit 2211 -->

9.3.3.2  rk_aiq_uapi2_getDrcGain

<!-- Source EN PDF p.185; unit 2212 -->

Description

<!-- Source EN PDF p.185; unit 2213 -->

Obtenez les paramètres associés à la courbe rapide de DrcGain.

<!-- Source EN PDF p.185; unit 2214 -->

Les paramètres liés à la courbe DrcGain obtenue par l'API sont les paramètres de stDrcGain, et seulement lorsque le mode api est réglé sur DRC_OPMODE_DRC_GAIN, les paramètres réellement utilisés sont les paramètres courants.

<!-- Source EN PDF p.185; unit 2215 -->

-Grammar

<!-- Source EN PDF p.185; unit 2216 -->

```text
 XCamReturn rk_aiq_uapi2_getDrcGain(const rk_aiq_sys_ctx_t* ctx, float Gain, float
 Alpha, float Clip);
```

<!-- Source EN PDF p.185; unit 2217 -->

-Paramètres

<!-- Source EN PDF p.186; unit 2218 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Gain | Plage de valeurs de gain : [1,8] | Sortie |
| Alpha | Plage de valeurs alpha : [0,1] | sortie |
| Couper | Plage de valeurs du clip : [0,64] | sortie |

<!-- Source EN PDF p.186; unit 2219 -->

Valeur de retour

<!-- Source EN PDF p.186; unit 2220 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.186; unit 2221 -->

[Exigences]

<!-- Source EN PDF p.186; unit 2222 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.186; unit 2223 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.186; unit 2224 -->

9.3.3.3  rk_aiq_uapi2_setDrcHiLit

<!-- Source EN PDF p.186; unit 2225 -->

Description

<!-- Source EN PDF p.186; unit 2226 -->

Réglez rapidement les paramètres de DrcHiLit.

<!-- Source EN PDF p.186; unit 2227 -->

Dans ce cas, le mode de l'API est DRC_OPMODE_HILIT, après avoir appelé l'interface, les paramètres de l'interface seront stockés dans stHiLit, les paramètres de HiLight seront déterminés par stHiLit, et d'autres paramètres du module DRC seront encore déterminés par les paramètres du module DRC dans le fichier json.

<!-- Source EN PDF p.186; unit 2228 -->

-Grammar

<!-- Source EN PDF p.186; unit 2229 -->

```text
 XCamReturn rk_aiq_uapi2_setDrcHiLit(const rk_aiq_sys_ctx_t* ctx, float Strength);
```

<!-- Source EN PDF p.186; unit 2230 -->

-Paramètres

<!-- Source EN PDF p.186; unit 2231 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Résistance | Plage de valeurs d'intensité: [0,1] | Entrée |

<!-- Source EN PDF p.186; unit 2232 -->

Valeur de retour

<!-- Source EN PDF p.187; unit 2233 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.187; unit 2234 -->

[Exigences]

<!-- Source EN PDF p.187; unit 2235 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.187; unit 2236 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.187; unit 2237 -->

9.3.3.4  rk_aiq_uapi2_getDrcHiLit

<!-- Source EN PDF p.187; unit 2238 -->

Description

<!-- Source EN PDF p.187; unit 2239 -->

Obtenez les paramètres pertinents pour DrcHiLit rapide.

<!-- Source EN PDF p.187; unit 2240 -->

Les paramètres DrcHiLit obtenus par l'API sont les paramètres de stHiLit, et seulement lorsque le mode API est réglé sur DRC_OPMODE_HILIT, les paramètres actuellement utilisés sont les paramètres réellement utilisés.

<!-- Source EN PDF p.187; unit 2241 -->

-Grammar

<!-- Source EN PDF p.187; unit 2242 -->

```text
 XCamReturn rk_aiq_uapi2_getDrcHiLit(const rk_aiq_sys_ctx_t* ctx, float Strength);
```

<!-- Source EN PDF p.187; unit 2243 -->

-Paramètres

<!-- Source EN PDF p.187; unit 2244 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Résistance | Plage de valeurs d'intensité: [0,1] | sortie |

<!-- Source EN PDF p.187; unit 2245 -->

Valeur de retour

<!-- Source EN PDF p.187; unit 2246 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.187; unit 2247 -->

[Exigences]

<!-- Source EN PDF p.187; unit 2248 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.187; unit 2249 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.187; unit 2250 -->

9.3.3.5  rk_aiq_uapi2_setDrcLocalData

<!-- Source EN PDF p.187; unit 2251 -->

Description

<!-- Source EN PDF p.187; unit 2252 -->

Réglez rapidement les paramètres de DrcLocalData.

<!-- Source EN PDF p.188; unit 2253 -->

Dans ce cas, le mode de l'API est DRC_OPMODE_LOCAL_TMO, après avoir appelé l'API, les paramètres d'interface seront stockés dans stLocalDataV30, les paramètres de LocalData seront déterminés par stLocalDataV30, et d'autres paramètres du module DRC seront encore déterminés par les paramètres du module DRC dans le fichier Json.

<!-- Source EN PDF p.188; unit 2254 -->

-Grammar

<!-- Source EN PDF p.188; unit 2255 -->

```text
 XCamReturn rk_aiq_uapi2_setDrcLocalData(const rk_aiq_sys_ctx_t* ctx, float
 LocalWeit, float GlobalContrast, float LoLitContrast，int LocalAutoEnable, float
 LocalAutoWeit);
```

<!-- Source EN PDF p.188; unit 2256 -->

-Paramètres

<!-- Source EN PDF p.188; unit 2257 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| LocalWeit | Plage de valeurs de LocalWeit : [0,1] | Entrée |
| GlobalContrast | Plage de valeurs GlobalContrast: [0,1] | Entrée |
| LoLitContrast | Plage de valeurs LoLitContrast : [0,1] | Entrée |
| LocalAutoActivable | Plage de valeurs de commutateur local automatique : [0,1] | Entrée |
| LocalAutoWeit | Plage de valeurs de LocalWeit automatique : [0,1] | Entrée |

<!-- Source EN PDF p.188; unit 2258 -->

Valeur de retour

<!-- Source EN PDF p.188; unit 2259 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.188; unit 2260 -->

[Exigences]

<!-- Source EN PDF p.188; unit 2261 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.188; unit 2262 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.188; unit 2263 -->

9.3.3.6  rk_aiq_uapi2_getDrcLocalData

<!-- Source EN PDF p.188; unit 2264 -->

Description

<!-- Source EN PDF p.188; unit 2265 -->

Obtenir les paramètres liés à DrcLocalData.

<!-- Source EN PDF p.188; unit 2266 -->

Les paramètres LocalData obtenus par l'API sont les paramètres de stLocalDataV30 et ne sont utilisés que lorsque le mode API est défini à DRC_OPMODE_LOCAL_TMO.

<!-- Source EN PDF p.189; unit 2267 -->

-Grammar

<!-- Source EN PDF p.189; unit 2268 -->

```text
 XCamReturn rk_aiq_uapi2_getDrcLocalData(const rk_aiq_sys_ctx_t* ctx, float*
 LocalWeit, float* GlobalContrast, float* LoLitContrast，int* LocalAutoEnable,
 float* LocalAutoWeit);
```

<!-- Source EN PDF p.189; unit 2269 -->

-Paramètres

<!-- Source EN PDF p.189; unit 2270 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| LocalWeit | Plage de valeurs de LocalWeit : [0,1] | sortie |
| GlobalContrast | Plage de valeurs GlobalContrast: [0,1] | sortie |
| LoLitContrast | Plage de valeurs LoLitContrast : [0,1] | sortie |
| ocalAutoEnable | Plage de valeurs de commutateur local automatique : [0,1] | sortie |
| LocalAutoWeit | Plage de valeurs de LocalWeit automatique : [0,1] | sortie |

<!-- Source EN PDF p.189; unit 2271 -->

Valeur de retour

<!-- Source EN PDF p.189; unit 2272 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.189; unit 2273 -->

[Exigences]

<!-- Source EN PDF p.189; unit 2274 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.189; unit 2275 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.189; unit 2276 -->

#### 9.3.4 Référence API au niveau du module {#934--module-level-api-reference}

<!-- Source EN PDF p.189; unit 2277 -->

9.3.4.1  rk_aiq_user_api2_adrc_SetAttrib

<!-- Source EN PDF p.189; unit 2278 -->

- Description -Déterminez les propriétés du logiciel RDC.

<!-- Source EN PDF p.189; unit 2279 -->

-Grammar

<!-- Source EN PDF p.189; unit 2280 -->

```text
 XCamReturn
 rk_aiq_user_api2_adrc_SetAttrib(RkAiqAlgoContext* ctx,
                            drc_attrib_t attr);
```

<!-- Source EN PDF p.190; unit 2281 -->

-Paramètres

<!-- Source EN PDF p.190; unit 2282 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure des biens logiciels de la RDC | Entrée |

<!-- Source EN PDF p.190; unit 2283 -->

Valeur de retour

<!-- Source EN PDF p.190; unit 2284 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.190; unit 2285 -->

[Exigences]

<!-- Source EN PDF p.190; unit 2286 -->

En-tête : rk_aiq_user_api2_adrc.h

<!-- Source EN PDF p.190; unit 2287 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.190; unit 2288 -->

Description

<!-- Source EN PDF p.190; unit 2289 -->

9.3.4.2  rk_aiq_user_api2_adrc_GetAttrib

<!-- Source EN PDF p.190; unit 2290 -->

-Description Obtenir les propriétés du logiciel RDC.

<!-- Source EN PDF p.190; unit 2291 -->

-Grammar

<!-- Source EN PDF p.190; unit 2292 -->

```text
 XCamReturn
 rk_aiq_user_api2_adrc_GetAttrib(RkAiqAlgoContext* ctx,
                            drc_attrib_t* attr);
```

<!-- Source EN PDF p.190; unit 2293 -->

-Paramètres

<!-- Source EN PDF p.190; unit 2294 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure des biens logiciels de la RDC | Sortie |

<!-- Source EN PDF p.190; unit 2295 -->

Valeur de retour

<!-- Source EN PDF p.190; unit 2296 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.190; unit 2297 -->

[Exigences]

<!-- Source EN PDF p.190; unit 2298 -->

En-tête : rk_aiq_user_api2_adrc.h

<!-- Source EN PDF p.191; unit 2299 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.191; unit 2300 -->

Description

<!-- Source EN PDF p.191; unit 2301 -->

#### 9.3.5 Types de données API au niveau du module {#935--module-level-api-data-types}

<!-- Source EN PDF p.191; unit 2302 -->

9.3.5.1  AdrcVersion_t

<!-- Source EN PDF p.191; unit 2303 -->

-Description -Définition des attributs de version RDC

<!-- Source EN PDF p.191; unit 2304 -->

Définition

<!-- Source EN PDF p.191; unit 2305 -->

```text
 typedef enum AdrcVersion_e {
     ADRC_VERSION_356X = 0,
     ADRC_VERSION_3588 = 1,
     ADRC_VERSION_MAX
 } AdrcVersion_t;
```

<!-- Source EN PDF p.191; unit 2306 -->

Membre

<!-- Source EN PDF p.191; unit 2307 -->

| Nom du membre | Descriptif |
|---|---|
| ADRC_VERSION_356X | RK356x |
| ADRC_VERSION_3588 | RK3588 |
| ADRC_VERSION_MAX | Mode de version maximal |

<!-- Source EN PDF p.191; unit 2308 -->

9.3.5.2  drc_OpMode_t

<!-- Source EN PDF p.191; unit 2309 -->

-Description -Définition du mode d'exploitation RDC

<!-- Source EN PDF p.191; unit 2310 -->

Définition

<!-- Source EN PDF p.191; unit 2311 -->

```text
 typedef enum drc_OpMode_e {
     DRC_OPMODE_API_OFF   = 0,
     DRC_OPMODE_MANU      = 1,
     DRC_OPMODE_DRC_GAIN  = 2,
     DRC_OPMODE_HILIT     = 3,
     DRC_OPMODE_LOCAL_TMO = 4,
 } drc_OpMode_t;
```

<!-- Source EN PDF p.191; unit 2312 -->

Membre

<!-- Source EN PDF p.192; unit 2313 -->

| Nom du membre | Descriptif |
|---|---|
| DRC_OPMODE_API_OFF | En mode automatique, tous les paramètres du module Drc sont déterminés par json |
| DRC_OPMODE_MANU | En mode manuel, tous les paramètres du module Drc sont déterminés par stManualV30 |
| DRC_OPMODE_DRC_GAIN | En mode DrcGain, certains paramètres de DrcGain sont déterminés par stDrcGain, et d'autres paramètres sont déterminés par les paramètres pertinents dans le fichier json |
| DRC_OPMODE_HILIT | En mode HiLit, certains paramètres de HiLight sont déterminés par stHiLit, et d'autres paramètres sont déterminés par des paramètres pertinents dans le fichier json |
| DRC_OPMODE_LOCAL_TMO | En mode LocalTMO, certains paramètres de LocalData sont déterminés par stLocalDataV30, et d'autres paramètres sont déterminés par des paramètres pertinents dans le fichier json |

<!-- Source EN PDF p.192; unit 2314 -->

9.3.5.3  mDrcGain_t

<!-- Source EN PDF p.192; unit 2315 -->

-Description -Définition manuelle des propriétés des paramètres de DrcGain

<!-- Source EN PDF p.192; unit 2316 -->

Définition

<!-- Source EN PDF p.192; unit 2317 -->

```text
 typedef struct mDrcGain_s {
     float DrcGain;
     float Alpha;
     float Clip;
 } mDrcGain_t;
```

<!-- Source EN PDF p.192; unit 2318 -->

Membre

<!-- Source EN PDF p.192; unit 2319 -->

| Nom du membre | Descriptif |
|---|---|
| DrcGain | Valeur manuelle DrcGain, plage de valeurs [1,8], valeur par défaut est 1, précision 0,01 |
| Alpha | Valeur alpha manuelle, plage de valeurs [0,1], valeur par défaut 0,2, précision 0,01 |
| Couper | Valeur manuelle de la pince, plage de valeurs [0,64], valeur par défaut est 16, précision 0,01 |

<!-- Source EN PDF p.192; unit 2320 -->

9.3.5.4  mDrcHiLit_t

<!-- Source EN PDF p.192; unit 2321 -->

-Description -Définition des propriétés manuelles du paramètre Drc HiLit

<!-- Source EN PDF p.192; unit 2322 -->

Définition

<!-- Source EN PDF p.193; unit 2323 -->

```text
 typedef struct mDrcHiLit_s {
     float Strength;
 } mDrcHiLit_t;
```

<!-- Source EN PDF p.193; unit 2324 -->

Membre

<!-- Source EN PDF p.193; unit 2325 -->

| Nom du membre | Descriptif |
|---|---|
| Résistance | Valeur manuelle de résistance, plage de valeurs [0,1], valeur par défaut est 0, précision 0,01 |

<!-- Source EN PDF p.193; unit 2326 -->

9.3.5.5  mLocalDataV21_t

<!-- Source EN PDF p.193; unit 2327 -->

-Description -Définition de l'attribut de paramètre local RDC sous RK356x

<!-- Source EN PDF p.193; unit 2328 -->

Définition

<!-- Source EN PDF p.193; unit 2329 -->

```text
 typedef struct mLocalDataV21_s {
     float LocalWeit;
     float GlobalContrast;
     float LoLitContrast;
 } mLocalDataV21_t;
```

<!-- Source EN PDF p.193; unit 2330 -->

Membre

<!-- Source EN PDF p.193; unit 2331 -->

| Nom du membre | Descriptif |
|---|---|
| LocalWeit | La valeur par défaut de la valeur de LocalWeit dans la plage de 0,1 est 1, et la précision est 0,01 |
| GlobalContrast | Valeur GlobalContrast manuelle, la plage de valeurs est 0,1, la valeur par défaut est 0 et la précision est 0,01 |
| LoLitContrast | Valeur LoLitContrast manuelle dans la plage de 0,1, la valeur par défaut est 0, et la précision est 0,01 |

<!-- Source EN PDF p.193; unit 2332 -->

9.3.5.6  mLocalDataV30_t

<!-- Source EN PDF p.193; unit 2333 -->

-Description -Définition de l'attribut de paramètre local RDC sous RK356x

<!-- Source EN PDF p.193; unit 2334 -->

Définition

<!-- Source EN PDF p.194; unit 2335 -->

```text
 typedef struct mLocalDataV30_s {
     float         LocalWeit;
     int           LocalAutoEnable;
     float         LocalAutoWeit;
     float         GlobalContrast;
     float         LoLitContrast;
 } mLocalDataV30_t;
```

<!-- Source EN PDF p.194; unit 2336 -->

Membre

<!-- Source EN PDF p.194; unit 2337 -->

| Nom du membre | Descriptif |
|---|---|
| LocalWeit | Valeur manuelle de LocalWeit, plage de valeurs [0,1], valeur par défaut est 1, précision 0,01. |
| LocalAutoActivable | Interrupteur automatique local, plage de valeurs [0,1], valeur par défaut est 1, précision 1 |
| LocalAutoWeit | Valeur automatique de LocalWeit, plage de valeurs [0,1], valeur par défaut 0,4, précision 0,01. |
| GlobalContrast | Valeur manuelle GlobalContrast, plage de valeurs [0,1], valeur par défaut 0, précision 0,01. |
| LoLitContrast | Valeur LoLitContrast manuelle, plage de valeurs [0,1], valeur par défaut 0, précision 0.01. |

<!-- Source EN PDF p.194; unit 2338 -->

9.3.5.7  mDrcLocalV21_t

<!-- Source EN PDF p.194; unit 2339 -->

-Description -Définition de l'attribut de paramètre local RDC sous RK356x

<!-- Source EN PDF p.194; unit 2340 -->

Définition

<!-- Source EN PDF p.194; unit 2341 -->

```text
 typedef struct mDrcLocalV21_s {
     mLocalDataV21_t LocalData;
     float           curPixWeit;
     float           preFrameWeit;
     float           Range_force_sgm;
     float           Range_sgm_cur;
     float           Range_sgm_pre;
     int             Space_sgm_cur;
     int             Space_sgm_pre;
 } mDrcLocalV21_t;
```

<!-- Source EN PDF p.194; unit 2342 -->

Membre

<!-- Source EN PDF p.195; unit 2343 -->

| Nom du membre | Descriptif |
|---|---|
| Données locales | Régler manuellement LocalData à |
| curPixWeit | Le poids à deux faces du point courant, la plage de valeurs est [0,1], la valeur par défaut est 0,37 et la précision est 0,001. |
| preFrameWeit | Le poids bilatéral du cadre précédent, la plage de valeurs est [0,1], la valeur par défaut est 0,8 et la précision est 0,001 |
| Range_force_sgm | La réciproque de la plage de valeurs bi-face sigma, la plage de valeurs est [0,1], la valeur par défaut est 0 et la précision est 0,0001. |
| Range_sgm_cur | La réciproque de la sigma dans l'espace aérien bilatéral de la trame précédente peut être de 0,1, avec une valeur par défaut de 0,2 et une précision de 0,0001. |
| Range_sgm_pre | La réciproque de la sigma dans l'espace aérien bilatéral du cadre précédent, la plage de valeurs est [0,1], la valeur par défaut est 0,2 et la précision est 0,0001. |
| Space_sgm_cur | La réciproque de la plage de valeurs bidirectionnelles du cadre courant, la plage de valeurs est [0,4095], la valeur par défaut est 4068 et la précision est 1. |
| Space_sgm_pre | La réciproque de la plage de valeurs bi-face sigma dans le cadre précédent, la plage de valeurs est [0,4095], la valeur par défaut est 3068 et la précision est 1. |

<!-- Source EN PDF p.195; unit 2344 -->

9.3.5.8  mDrcLocalV30_t

<!-- Source EN PDF p.195; unit 2345 -->

-Description -Définit l'attribut de paramètre local RDC dans RK3588

<!-- Source EN PDF p.195; unit 2346 -->

Définition

<!-- Source EN PDF p.195; unit 2347 -->

```text
 typedef struct mDrcLocalV30_s {
     mLocalDataV30_t LocalData;
     float           curPixWeit;
     float           preFrameWeit;
     float           Range_force_sgm;
     float           Range_sgm_cur;
     float           Range_sgm_pre;
     int             Space_sgm_cur;
     int             Space_sgm_pre;
 } mDrcLocalV30_t;
```

<!-- Source EN PDF p.195; unit 2348 -->

Membre

<!-- Source EN PDF p.196; unit 2349 -->

| Nom du membre | Descriptif |
|---|---|
| Données locales | Paramètres de données locales manuels |
| curPixWeit | Le poids bilatéral du point courant, la plage de valeurs [0,1], la valeur par défaut est 0,37 et la précision est 0,001 |
| preFrameWeit | Le poids bilatéral du cadre précédent, la plage de valeurs [0,1], la valeur par défaut est 0,8 et la précision est 0,001 |
| Range_force_sgm | La réciproque de la plage de valeurs bilatérales sigma, la plage de valeurs [0,1], la valeur par défaut est 0 et la précision est 0,0001 |
| Range_sgm_cur | La réciproque de la sigma bilatérale de l'espace aérien dans le cadre précédent, la plage de valeurs [0,1], la valeur par défaut est 0,2 et la précision est 0,0001 |
| Range_sgm_pre | La réciproque de la sigma bilatérale de l'espace aérien dans le cadre précédent, la plage de valeurs [0,1], la valeur par défaut est 0,2 et la précision est 0,0001 |
| Space_sgm_cur | La réciproque de la plage de valeurs bilatérales sigma du cadre courant, la plage de valeurs [0,4095], la valeur par défaut est 4068 et la précision est 1 |
| Space_sgm_pre | La réciproque de la plage de valeurs précédente à deux faces sigma, la plage de valeurs [0,4095], la valeur par défaut est 3068 et la précision est 1 |

<!-- Source EN PDF p.196; unit 2350 -->

9.3.5.9  CompressMode_t

<!-- Source EN PDF p.196; unit 2351 -->

Description Définition du mode manuel, mode de fonctionnement de la courbe de DrcCompress

<!-- Source EN PDF p.196; unit 2352 -->

Définition

<!-- Source EN PDF p.196; unit 2353 -->

```text
 typedef enum CompressMode_s {
     COMPRESS_AUTO   = 0,
     COMPRESS_MANUAL = 1,
 } CompressMode_t;
```

<!-- Source EN PDF p.196; unit 2354 -->

Membre

<!-- Source EN PDF p.196; unit 2355 -->

| Nom du membre | Descriptif |
|---|---|
| COMPRESS_AUTO | Mode manuel, mode courbe de compression automatique |
| COMPRESS_MANUAL | Mode manuel, mode manuel de courbe de compression |

<!-- Source EN PDF p.196; unit 2356 -->

9.3.5.10  mDrcCompress_t

<!-- Source EN PDF p.196; unit 2357 -->

-Description -Définition de la propriété de paramètre manuel DrcCompress

<!-- Source EN PDF p.196; unit 2358 -->

Définition

<!-- Source EN PDF p.197; unit 2359 -->

```text
 typedef struct mDrcCompress_s {
     CompressMode_t Mode;
     uint16_t       Manual_curve[17];
 } mDrcCompress_t;
```

<!-- Source EN PDF p.197; unit 2360 -->

Membre

<!-- Source EN PDF p.197; unit 2361 -->

| Nom du membre | Descriptif |
|---|---|
| Mode | Fonction de commutation |
| Manual_curve | En mode manuel, courbe de compression manuelle |

<!-- Source EN PDF p.197; unit 2362 -->

9.3.5.11  mdrcAttr_V21_t

<!-- Source EN PDF p.197; unit 2363 -->

-Description -Définition des propriétés manuelles de la DRC sous la puce RK356x

<!-- Source EN PDF p.197; unit 2364 -->

Définition

<!-- Source EN PDF p.197; unit 2365 -->

```text
 typedef struct mdrcAttr_V21_s {
     bool           Enable;
     mDrcGain_t     DrcGain;
     mDrcHiLit_t    HiLight;
     mDrcLocalV21_t LocalSetting;
     mDrcCompress_t CompressSetting;
     int            Scale_y[ADRC_Y_NUM];
     float          Edge_Weit;
     bool           OutPutLongFrame;
     int            IIR_frame;
 } mdrcAttr_V21_t;
```

<!-- Source EN PDF p.197; unit 2366 -->

Membre

<!-- Source EN PDF p.198; unit 2367 -->

| Nom du membre | Descriptif |
|---|---|
| Activer | Commutateur manuel de DRC |
| DrcGain | Paramètres manuels de DrcGain |
| HiLight | Paramètres HiLit manuels |
| Localisation locale | Paramètres locaux manuels |
| Réglage de la compression | Paramètres de courbe de compression |
| Scale_y | Tableau d'échelle corrigé des gains, plage de valeurs [0,2048], précision 1. |
| Edge_Weit | La valeur de l'échelle de réponse de bord est dans la plage de valeurs [0,1], la valeur par défaut est 0,02 et la précision est 0,01. Utilisé pour réduire le bord de contraste |
| Cadre de sortie | Seulement sortie interrupteur à cadre long, 0: désactivé, 1: allumé. |
| IIR_frame | Le nombre d'images du filtre IIR, la plage de valeurs [1,1000], la valeur par défaut est 2. |

<!-- Source EN PDF p.198; unit 2368 -->

9.3.5.12  mdrcAttr_V30_t

<!-- Source EN PDF p.198; unit 2369 -->

-Description -Définit les attributs DRC manuels sous la puce RK3588

<!-- Source EN PDF p.198; unit 2370 -->

Définition

<!-- Source EN PDF p.198; unit 2371 -->

```text
 typedef struct mdrcAttr_V30_s {
     bool           Enable;
     mDrcGain_t     DrcGain;
     mDrcHiLit_t    HiLight;
     mDrcLocalV30_t LocalSetting;
     mDrcCompress_t CompressSetting;
     int            Scale_y[ADRC_Y_NUM];
     float          Edge_Weit;
     bool           OutPutLongFrame;
     int            IIR_frame;
 } mdrcAttr_V30_t;
```

<!-- Source EN PDF p.198; unit 2372 -->

Membre

<!-- Source EN PDF p.199; unit 2373 -->

| Nom du membre | Descriptif |
|---|---|
| Activer | Commutateur manuel de DRC |
| DrcGain | Paramètres manuels de DrcGain |
| HiLight | Paramètres HiLit manuels |
| Localisation locale | Paramètres locaux manuels |
| Réglage de la compression | Paramètres de courbe de compression |
| Scale_y | Tableau d'échelle corrigé des gains, plage de valeurs [0,2048], précision 1. |
| Edge_Weit | La valeur de l'échelle de réponse de bord est dans la plage de valeurs [0,1], la valeur par défaut est 0,02 et la précision est 0,01. Utilisé pour réduire le bord de contraste |
| Cadre de sortie | Seulement sortie interrupteur à cadre long, 0: désactivé, 1: allumé. |
| IIR_frame | Le nombre d'images du filtre IIR, la plage de valeurs [1,1000], la valeur par défaut est 2. |

<!-- Source EN PDF p.199; unit 2374 -->

9.3.5.13  DrcInfo_t

<!-- Source EN PDF p.199; unit 2375 -->

-Description -Définition des propriétés des paramètres de contrôle de la RDC

<!-- Source EN PDF p.199; unit 2376 -->

Définition

<!-- Source EN PDF p.199; unit 2377 -->

```text
 typedef struct DrcInfo_s {
     float EnvLv;
     float ISO;
 } DrcInfo_t;
```

<!-- Source EN PDF p.199; unit 2378 -->

Membre

<!-- Source EN PDF p.199; unit 2379 -->

| Nom du membre | Descriptif |
|---|---|
| EnvLv | Brilliance ambiante actuelle |
| ISO | ISO actuelle |

<!-- Source EN PDF p.199; unit 2380 -->

9.3.5.14  drcAttr_t

<!-- Source EN PDF p.199; unit 2381 -->

Description Définition des propriétés RDC

<!-- Source EN PDF p.199; unit 2382 -->

Définition

<!-- Source EN PDF p.200; unit 2383 -->

```text
 typedef struct drcAttr_s {
     rk_aiq_uapi_sync_t sync;
     AdrcVersion_t      Version;
     drc_OpMode_t       opMode;
     mdrcAttr_V21_t     stManualV21;
     mdrcAttr_V30_t     stManualV30;
     mDrcGain_t         stDrcGain;
     mDrcHiLit_t        stHiLit;
     mLocalDataV21_t    stLocalDataV21;
     mLocalDataV30_t    stLocalDataV30;
     DrcInfo_t          Info;
 } drcAttr_t;
```

<!-- Source EN PDF p.200; unit 2384 -->

Membre

<!-- Source EN PDF p.200; unit 2385 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| Version | Informations sur la version |
| opMode | Modèle d'API |
| stManualV21 | L'attribut manuel DRC sur la puce RK356x prend effet lorsque opMode est DRC_OPMODE_MANU |
| stManualV30 | Le RK3588 est un attribut manuel DRC sur la puce, et les paramètres prennent effet lorsque opMode est DRC_OPMODE_MANU |
| stDrcGain | Propriété de DrcGain, qui prend effet lorsque opMode est DRC_OPMODE_DRC_GAIN |
| stHiLit | L'attribut Hillitt, le paramètre est en vigueur lorsque Optmod est Dirk_Optmod_Hillit |
| stLocalDataV21 | L'attribut LocalData de la puce RK356x prend effet lorsque opMode est DRC_OPMODE_LOCAL_TMO |
| stLocalDataV30 | L'attribut LocalData de la puce RK3588 prend effet lorsque opMode est réglé sur DRC_OPMODE_LOCAL_TMO |
| Informations | Informations sur les paramètres de contrôle |

<!-- Source EN PDF p.200; unit 2386 -->

### 9.4 Élimination du bruit {#94---noise-removal}

<!-- Source EN PDF p.200; unit 2387 -->

#### 9.4.1 Description de la caractéristique {#941--description-of-the-feature}

<!-- Source EN PDF p.200; unit 2388 -->

Le bruit d'image désigne les informations d'interférence inutiles ou indésirables qui existent dans les données d'image. La dénigrement d'image est le processus de réduction du bruit dans les images numériques.

<!-- Source EN PDF p.201; unit 2389 -->

#### 9.4.2 Référence API de niveau fonctionnel {#942--functional-level-api-reference}

<!-- Source EN PDF p.201; unit 2390 -->

9.4.2.1  rk_aiq_uapi2_setNRMode

<!-- Source EN PDF p.201; unit 2391 -->

- Description - Réglez le mode de dénoyage.

<!-- Source EN PDF p.201; unit 2392 -->

-Grammar

<!-- Source EN PDF p.201; unit 2393 -->

```text
 XCamReturn rk_aiq_uapi2_setNRMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.201; unit 2394 -->

-Paramètres

<!-- Source EN PDF p.201; unit 2395 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode de travail | Entrée |

<!-- Source EN PDF p.201; unit 2396 -->

Valeur de retour

<!-- Source EN PDF p.201; unit 2397 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.201; unit 2398 -->

[Exigences]

<!-- Source EN PDF p.201; unit 2399 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.201; unit 2400 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.201; unit 2401 -->

9.4.2.2  rk_aiq_uapi2_getNRMode

<!-- Source EN PDF p.201; unit 2402 -->

Description Obtenir le mode de dénigrement actuel.

<!-- Source EN PDF p.201; unit 2403 -->

-Grammar

<!-- Source EN PDF p.201; unit 2404 -->

```text
 XCamReturn rk_aiq_uapi2_getNRMode(const rk_aiq_sys_ctx_t* ctx, opMode_t* mode);
```

<!-- Source EN PDF p.201; unit 2405 -->

-Paramètres

<!-- Source EN PDF p.201; unit 2406 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode de travail | Sortie |

<!-- Source EN PDF p.201; unit 2407 -->

Valeur de retour

<!-- Source EN PDF p.202; unit 2408 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.202; unit 2409 -->

[Exigences]

<!-- Source EN PDF p.202; unit 2410 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.202; unit 2411 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.202; unit 2412 -->

9.4.2.3  rk_aiq_uapi2_setANRStrth

<!-- Source EN PDF p.202; unit 2413 -->

- Description - Réglez l'intensité de dénomination normale.

<!-- Source EN PDF p.202; unit 2414 -->

-Grammar

<!-- Source EN PDF p.202; unit 2415 -->

```text
 XCamReturn rk_aiq_uapi2_setANRStrth(const rk_aiq_sys_ctx_t* ctx, unsigned int
 level);
```

<!-- Source EN PDF p.202; unit 2416 -->

-Paramètres

<!-- Source EN PDF p.202; unit 2417 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Intensité dénaturée, plage de valeurs 0,0-100,0, valeur par défaut 50. | Entrée |

<!-- Source EN PDF p.202; unit 2418 -->

Valeur de retour

<!-- Source EN PDF p.202; unit 2419 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.202; unit 2420 -->

[Exigences]

<!-- Source EN PDF p.202; unit 2421 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.202; unit 2422 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.202; unit 2423 -->

9.4.2.4  rk_aiq_uapi2_getANRStrth

<!-- Source EN PDF p.202; unit 2424 -->

-Description Obtenir une intensité de dénomination normale.

<!-- Source EN PDF p.202; unit 2425 -->

-Grammar

<!-- Source EN PDF p.202; unit 2426 -->

```text
 XCamReturn rk_aiq_uapi2_getANRStrth(const rk_aiq_sys_ctx_t* ctx, unsigned int*
 level);
```

<!-- Source EN PDF p.202; unit 2427 -->

-Paramètres

<!-- Source EN PDF p.203; unit 2428 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Intensité dénaturée, plage de valeurs 0,0-100,0, valeur par défaut 50. | Sortie |

<!-- Source EN PDF p.203; unit 2429 -->

Valeur de retour

<!-- Source EN PDF p.203; unit 2430 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.203; unit 2431 -->

[Exigences]

<!-- Source EN PDF p.203; unit 2432 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.203; unit 2433 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.203; unit 2434 -->

9.4.2.5  rk_aiq_uapi2_setMSpaNRStrth

<!-- Source EN PDF p.203; unit 2435 -->

- Description - Réglez l'intensité de dénomination de l'espace aérien.

<!-- Source EN PDF p.203; unit 2436 -->

-Grammar

<!-- Source EN PDF p.203; unit 2437 -->

```text
 XCamReturn rk_aiq_uapi2_setMSpaNRStrth(const rk_aiq_sys_ctx_t* ctx, bool on,
 unsigned int level);
```

<!-- Source EN PDF p.203; unit 2438 -->

-Paramètres

<!-- Source EN PDF p.203; unit 2439 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Commutateur | Entrée |
| niveau | Intensité dénaturée, plage de valeurs 0,0-100,0, valeur par défaut 50. | Entrée |

<!-- Source EN PDF p.203; unit 2440 -->

Valeur de retour

<!-- Source EN PDF p.203; unit 2441 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.203; unit 2442 -->

[Exigences]

<!-- Source EN PDF p.203; unit 2443 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.203; unit 2444 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.204; unit 2445 -->

9.4.2.6  rk_aiq_uapi2_getMSpaNRStrth

<!-- Source EN PDF p.204; unit 2446 -->

-Description Obtenir l'intensité de dénomination de l'espace aérien.

<!-- Source EN PDF p.204; unit 2447 -->

-Grammar

<!-- Source EN PDF p.204; unit 2448 -->

```text
 XCamReturn rk_aiq_uapi2_getMSpaNRStrth(const rk_aiq_sys_ctx_t* ctx, bool *on,
 unsigned int *level);
```

<!-- Source EN PDF p.204; unit 2449 -->

-Paramètres

<!-- Source EN PDF p.204; unit 2450 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Commutateur | Sortie |
| niveau | Intensité dénaturée, plage de valeurs 0,0-100,0, valeur par défaut 50. | Sortie |

<!-- Source EN PDF p.204; unit 2451 -->

Valeur de retour

<!-- Source EN PDF p.204; unit 2452 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.204; unit 2453 -->

[Exigences]

<!-- Source EN PDF p.204; unit 2454 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.204; unit 2455 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.204; unit 2456 -->

9.4.2.7  rk_aiq_uapi2_setMTNRStrth

<!-- Source EN PDF p.204; unit 2457 -->

- Description -Déterminez l'intensité de dénigrement du domaine temporel.

<!-- Source EN PDF p.204; unit 2458 -->

-Grammar

<!-- Source EN PDF p.204; unit 2459 -->

```text
 XCamReturn rk_aiq_uapi2_setMTNRStrth(const rk_aiq_sys_ctx_t* ctx, bool on,
 unsigned int level);
```

<!-- Source EN PDF p.204; unit 2460 -->

-Paramètres

<!-- Source EN PDF p.204; unit 2461 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Commutateur | Entrée |
| niveau | Intensité dénaturée, plage de valeurs 0,0-100,0, valeur par défaut 50. | Entrée |

<!-- Source EN PDF p.204; unit 2462 -->

Valeur de retour

<!-- Source EN PDF p.205; unit 2463 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.205; unit 2464 -->

[Exigences]

<!-- Source EN PDF p.205; unit 2465 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.205; unit 2466 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.205; unit 2467 -->

9.4.2.8  rk_aiq_uapi2_getMTNRStrth

<!-- Source EN PDF p.205; unit 2468 -->

-Description Obtenir l'intensité de dénigrement du domaine temporel.

<!-- Source EN PDF p.205; unit 2469 -->

-Grammar

<!-- Source EN PDF p.205; unit 2470 -->

```text
 XCamReturn rk_aiq_uapi2_getMTNRStrth(const rk_aiq_sys_ctx_t* ctx, bool *on，
 unsigned int *level);
```

<!-- Source EN PDF p.205; unit 2471 -->

-Paramètres

<!-- Source EN PDF p.205; unit 2472 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Commutateur | Sortie |
| niveau | Intensité dénaturée, plage de valeurs 0,0-100,0, valeur par défaut 50. | Sortie |

<!-- Source EN PDF p.205; unit 2473 -->

Valeur de retour

<!-- Source EN PDF p.205; unit 2474 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.205; unit 2475 -->

[Exigences]

<!-- Source EN PDF p.205; unit 2476 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.205; unit 2477 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.206; unit 2478 -->

#### 9.4.3 Référence API au niveau du module {#943--module-level-api-reference}

<!-- Source EN PDF p.206; unit 2479 -->

9.4.3.1  rk_aiq_user_api2_abayer2dnrV2_SetAttrib

<!-- Source EN PDF p.206; unit 2480 -->

-Description -Déterminez les propriétés de l'algorithme de dénoyage.

<!-- Source EN PDF p.206; unit 2481 -->

-Grammar

<!-- Source EN PDF p.206; unit 2482 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.206; unit 2483 -->

-Paramètres

<!-- Source EN PDF p.206; unit 2484 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.206; unit 2485 -->

Valeur de retour

<!-- Source EN PDF p.206; unit 2486 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.206; unit 2487 -->

[Exigences]

<!-- Source EN PDF p.206; unit 2488 -->

En-têtes : rk_aiq_user_api2_abayer2dnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.206; unit 2489 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.206; unit 2490 -->

9.4.3.2  rk_aiq_user_api2_abayer2dnrV2_GetAttrib

<!-- Source EN PDF p.206; unit 2491 -->

Description Obtenir les propriétés de l'algorithme de dénoisage.

<!-- Source EN PDF p.206; unit 2492 -->

-Grammar

<!-- Source EN PDF p.206; unit 2493 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.206; unit 2494 -->

-Paramètres

<!-- Source EN PDF p.207; unit 2495 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.207; unit 2496 -->

Valeur de retour

<!-- Source EN PDF p.207; unit 2497 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.207; unit 2498 -->

[Exigences]

<!-- Source EN PDF p.207; unit 2499 -->

En-têtes : rk_aiq_user_api2_abayer2dnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.207; unit 2500 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.207; unit 2501 -->

9.4.3.3  rk_aiq_user_api2_abayer2dnrV2_SetStrength

<!-- Source EN PDF p.207; unit 2502 -->

- Description - Réglez la force de dénoyage.

<!-- Source EN PDF p.207; unit 2503 -->

-Grammar

<!-- Source EN PDF p.207; unit 2504 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_strength_v2_t *pStrength)
```

<!-- Source EN PDF p.207; unit 2505 -->

-Paramètres

<!-- Source EN PDF p.207; unit 2506 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Pour les structures liées à l'intensité de dénomination, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.207; unit 2507 -->

Valeur de retour

<!-- Source EN PDF p.207; unit 2508 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.207; unit 2509 -->

[Exigences]

<!-- Source EN PDF p.208; unit 2510 -->

En-têtes : rk_aiq_user_api2_abayer2dnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.208; unit 2511 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.208; unit 2512 -->

9.4.3.4  rk_aiq_user_api2_abayer2dnrV2_GetStrength

<!-- Source EN PDF p.208; unit 2513 -->

Description Obtenir le pouvoir de dénouer.

<!-- Source EN PDF p.208; unit 2514 -->

-Grammar

<!-- Source EN PDF p.208; unit 2515 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.208; unit 2516 -->

-Paramètres

<!-- Source EN PDF p.208; unit 2517 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pPercnt | Déçois le pointeur de la structure de résistance, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.208; unit 2518 -->

Valeur de retour

<!-- Source EN PDF p.208; unit 2519 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.208; unit 2520 -->

[Exigences]

<!-- Source EN PDF p.208; unit 2521 -->

En-têtes : rk_aiq_user_api2_abayer2dnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.208; unit 2522 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.208; unit 2523 -->

9.4.3.5  rk_aiq_user_api2_abayertnrV2_SetAttrib

<!-- Source EN PDF p.208; unit 2524 -->

-Description -Déterminez les propriétés de l'algorithme de dénoyage.

<!-- Source EN PDF p.208; unit 2525 -->

-Grammar

<!-- Source EN PDF p.208; unit 2526 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.208; unit 2527 -->

-Paramètres

<!-- Source EN PDF p.209; unit 2528 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.209; unit 2529 -->

Valeur de retour

<!-- Source EN PDF p.209; unit 2530 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.209; unit 2531 -->

[Exigences]

<!-- Source EN PDF p.209; unit 2532 -->

En-têtes : rk_aiq_user_api2_abayertnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.209; unit 2533 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.209; unit 2534 -->

9.4.3.6  rk_aiq_user_api2_abayertnrV2_GetAttrib

<!-- Source EN PDF p.209; unit 2535 -->

Description Obtenir les propriétés de l'algorithme de dénoisage.

<!-- Source EN PDF p.209; unit 2536 -->

-Grammar

<!-- Source EN PDF p.209; unit 2537 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.209; unit 2538 -->

-Paramètres

<!-- Source EN PDF p.209; unit 2539 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.209; unit 2540 -->

Valeur de retour

<!-- Source EN PDF p.209; unit 2541 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.209; unit 2542 -->

[Exigences]

<!-- Source EN PDF p.209; unit 2543 -->

En-têtes : rk_aiq_user_api2_abayertnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.209; unit 2544 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.210; unit 2545 -->

9.4.3.7  rk_aiq_user_api2_abayertnrV2_SetStrength

<!-- Source EN PDF p.210; unit 2546 -->

- Description - Réglez la force de dénoyage.

<!-- Source EN PDF p.210; unit 2547 -->

-Grammar

<!-- Source EN PDF p.210; unit 2548 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.210; unit 2549 -->

-Paramètres

<!-- Source EN PDF p.210; unit 2550 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Déçois le pointeur de la structure de résistance, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.210; unit 2551 -->

Valeur de retour

<!-- Source EN PDF p.210; unit 2552 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.210; unit 2553 -->

[Exigences]

<!-- Source EN PDF p.210; unit 2554 -->

En-têtes : rk_aiq_user_api2_abayertnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.210; unit 2555 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.210; unit 2556 -->

9.4.3.8  rk_aiq_user_api2_abayertnrV2_GetStrength

<!-- Source EN PDF p.210; unit 2557 -->

Description Obtenir le pouvoir de dénouer.

<!-- Source EN PDF p.210; unit 2558 -->

-Grammar

<!-- Source EN PDF p.210; unit 2559 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.210; unit 2560 -->

-Paramètres

<!-- Source EN PDF p.211; unit 2561 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Déçois le pointeur de la structure de résistance, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.211; unit 2562 -->

Valeur de retour

<!-- Source EN PDF p.211; unit 2563 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.211; unit 2564 -->

[Exigences]

<!-- Source EN PDF p.211; unit 2565 -->

En-têtes : rk_aiq_user_api2_abayertnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.211; unit 2566 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.211; unit 2567 -->

9.4.3.9  rk_aiq_user_api2_aynrV3_SetAttrib

<!-- Source EN PDF p.211; unit 2568 -->

-Description -Déterminez les propriétés de l'algorithme de dénoyage.

<!-- Source EN PDF p.211; unit 2569 -->

-Grammar

<!-- Source EN PDF p.211; unit 2570 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_attrib_v3_t* attr);
```

<!-- Source EN PDF p.211; unit 2571 -->

-Paramètres

<!-- Source EN PDF p.211; unit 2572 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.211; unit 2573 -->

Valeur de retour

<!-- Source EN PDF p.211; unit 2574 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.211; unit 2575 -->

[Exigences]

<!-- Source EN PDF p.211; unit 2576 -->

En-têtes : rk_aiq_user_api2_aynr_v3.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.212; unit 2577 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.212; unit 2578 -->

9.4.3.10  rk_aiq_user_api2_aynrV3_GetAttrib

<!-- Source EN PDF p.212; unit 2579 -->

Description Obtenir les propriétés de l'algorithme de dénoisage.

<!-- Source EN PDF p.212; unit 2580 -->

-Grammar

<!-- Source EN PDF p.212; unit 2581 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_attrib_v3_t* attr);
```

<!-- Source EN PDF p.212; unit 2582 -->

-Paramètres

<!-- Source EN PDF p.212; unit 2583 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.212; unit 2584 -->

Valeur de retour

<!-- Source EN PDF p.212; unit 2585 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.212; unit 2586 -->

[Exigences]

<!-- Source EN PDF p.212; unit 2587 -->

En-têtes : rk_aiq_user_api2_aynr_v3.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.212; unit 2588 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.212; unit 2589 -->

9.4.3.11  rk_aiq_user_api2_aynrV3_SetStrength

<!-- Source EN PDF p.212; unit 2590 -->

- Description - Réglez la force de dénoyage.

<!-- Source EN PDF p.212; unit 2591 -->

-Grammar

<!-- Source EN PDF p.212; unit 2592 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_strength_v3_t* pStrength);
```

<!-- Source EN PDF p.212; unit 2593 -->

-Paramètres

<!-- Source EN PDF p.213; unit 2594 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Déçois le pointeur de la structure de résistance, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.213; unit 2595 -->

Valeur de retour

<!-- Source EN PDF p.213; unit 2596 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.213; unit 2597 -->

[Exigences]

<!-- Source EN PDF p.213; unit 2598 -->

En-têtes : rk_aiq_user_api2_aynr_v3.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.213; unit 2599 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.213; unit 2600 -->

9.4.3.12  rk_aiq_user_api2_aynrV3_GetStrength

<!-- Source EN PDF p.213; unit 2601 -->

Description Obtenir le pouvoir de dénouer.

<!-- Source EN PDF p.213; unit 2602 -->

-Grammar

<!-- Source EN PDF p.213; unit 2603 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_strength_v3_t* pStrength);
```

<!-- Source EN PDF p.213; unit 2604 -->

-Paramètres

<!-- Source EN PDF p.213; unit 2605 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Déçois le pointeur de la structure de résistance, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.213; unit 2606 -->

Valeur de retour

<!-- Source EN PDF p.213; unit 2607 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.213; unit 2608 -->

[Exigences]

<!-- Source EN PDF p.214; unit 2609 -->

En-têtes : rk_aiq_user_api2_aynr_v3.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.214; unit 2610 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.214; unit 2611 -->

9.4.3.13  rk_aiq_user_api2_acnrV2_SetAttrib

<!-- Source EN PDF p.214; unit 2612 -->

-Description -Déterminez les propriétés de l'algorithme de dénoyage.

<!-- Source EN PDF p.214; unit 2613 -->

-Grammar

<!-- Source EN PDF p.214; unit 2614 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.214; unit 2615 -->

-Paramètres

<!-- Source EN PDF p.214; unit 2616 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.214; unit 2617 -->

Valeur de retour

<!-- Source EN PDF p.214; unit 2618 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.214; unit 2619 -->

[Exigences]

<!-- Source EN PDF p.214; unit 2620 -->

En-têtes : rk_aiq_user_api2_acnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.214; unit 2621 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.214; unit 2622 -->

9.4.3.14  rk_aiq_user_api2_acnrV2_GetAttrib

<!-- Source EN PDF p.214; unit 2623 -->

Description Obtenir les propriétés de l'algorithme de dénoisage.

<!-- Source EN PDF p.214; unit 2624 -->

-Grammar

<!-- Source EN PDF p.214; unit 2625 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.214; unit 2626 -->

-Paramètres

<!-- Source EN PDF p.215; unit 2627 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.215; unit 2628 -->

Valeur de retour

<!-- Source EN PDF p.215; unit 2629 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.215; unit 2630 -->

[Exigences]

<!-- Source EN PDF p.215; unit 2631 -->

En-têtes : rk_aiq_user_api2_acnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.215; unit 2632 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.215; unit 2633 -->

9.4.3.15  rk_aiq_user_api2_acnrV2_SetStrength

<!-- Source EN PDF p.215; unit 2634 -->

- Description - Réglez la force de dénoyage.

<!-- Source EN PDF p.215; unit 2635 -->

-Grammar

<!-- Source EN PDF p.215; unit 2636 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.215; unit 2637 -->

-Paramètres

<!-- Source EN PDF p.215; unit 2638 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Déçois le pointeur de la structure de résistance, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.215; unit 2639 -->

Valeur de retour

<!-- Source EN PDF p.215; unit 2640 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.215; unit 2641 -->

[Exigences]

<!-- Source EN PDF p.215; unit 2642 -->

En-têtes : rk_aiq_user_api2_acnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.216; unit 2643 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.216; unit 2644 -->

9.4.3.16  rk_aiq_user_api2_acnrV2_GetStrength

<!-- Source EN PDF p.216; unit 2645 -->

Description Obtenir le pouvoir de dénouer.

<!-- Source EN PDF p.216; unit 2646 -->

-Grammar

<!-- Source EN PDF p.216; unit 2647 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.216; unit 2648 -->

-Paramètres

<!-- Source EN PDF p.216; unit 2649 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Déçois le pointeur de la structure de résistance, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.216; unit 2650 -->

Valeur de retour

<!-- Source EN PDF p.216; unit 2651 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.216; unit 2652 -->

[Exigences]

<!-- Source EN PDF p.216; unit 2653 -->

En-têtes : rk_aiq_user_api2_acnr_v2.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.216; unit 2654 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.216; unit 2655 -->

#### 9.4.4 Types de données API au niveau du module {#944--module-level-api-data-types}

<!-- Source EN PDF p.216; unit 2656 -->

9.4.4.1  rk_aiq_bayer2dnr_attrib_v2_t

<!-- Source EN PDF p.216; unit 2657 -->

-Description -Définition des paramètres du module de dénouement

<!-- Source EN PDF p.216; unit 2658 -->

Définition

<!-- Source EN PDF p.217; unit 2659 -->

```text
 typedef struct rk_aiq_bayer2dnr_attrib_v2_s {
     rk_aiq_uapi_sync_t sync;
 Abayer2dnr_OPMode_V2_t eMode;
     Abayer2dnr_Auto_Attr_V2_t stAuto;
     Abayer2dnr_Manual_Attr_V2_t stManual;
 } rk_aiq_bayer2dnr_attrib_v2_t;
```

<!-- Source EN PDF p.217; unit 2660 -->

Membre

<!-- Source EN PDF p.217; unit 2661 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| eMode | Mode module de dénising Bayer2DNR |
| stAuto | Paramètres de mode automatique du module de dénisage Bayer2DNR |
| stManual | Paramètres manuels du mode de dénoçage du module Bayer2DNR |

<!-- Source EN PDF p.217; unit 2662 -->

9.4.4.2  Abayer2dnr_OPMode_V2_t

<!-- Source EN PDF p.217; unit 2663 -->

-Description -Définition du mode du module de dénomination

<!-- Source EN PDF p.217; unit 2664 -->

Définition

<!-- Source EN PDF p.217; unit 2665 -->

```text
 typedef enum Abayer2dnr_OPMode_V2_e {
     ABAYER2DNR_OP_MODE_INVALID           = 0,
     ABAYER2DNR_OP_MODE_AUTO              = 1,
     ABAYER2DNR_OP_MODE_MANUAL            = 2,
     ABAYER2DNR_OP_MODE_REG_MANUAL        = 3,
     ABAYER2DNR_OP_MODE_MAX
 } Abayer2dnr_OPMode_V2_t;
```

<!-- Source EN PDF p.217; unit 2666 -->

Membre

<!-- Source EN PDF p.217; unit 2667 -->

| Nom du membre | Descriptif |
|---|---|
| ABAYER2DNR_OP_MODE_INVALID | Bayer Domaine 2DNR Module de dénising Mode non valide |
| ABAYER2DNR_OP_MODE_AUTO | Bayer Domaine 2DNR Dénoisement Module Mode Auto |
| ABAYER2DNR_OP_MODE_MANUAL | Bayer Domain 2DNR Dénoisement Module Mode manuel Algorithme Paramètres |
| ABAYER2DNR_OP_MODE_REG_MANUAL | Bayer domaine 2DNR désonisant les paramètres de registre de module pour le mode manuel |
| ABAYER2DNR_OP_MODE_MAX | Bayer domaine 2DNR dénigrer le mode module maximum, est un mode invalide |

<!-- Source EN PDF p.218; unit 2668 -->

9.4.4.3  Abayer2dnr_Auto_Attr_V2_t

<!-- Source EN PDF p.218; unit 2669 -->

-Description -Définition des propriétés automatiques du module de désossage

<!-- Source EN PDF p.218; unit 2670 -->

Définition

<!-- Source EN PDF p.218; unit 2671 -->

```text
 typedef struct Abayer2dnr_Auto_Attr_V2_s
 {
     RK_Bayer2dnr_Params_V2_t st2DParams;
     RK_Bayer2dnr_Params_V2_Select_t st2DSelect;
 } Abayer2dnr_Auto_Attr_V2_t;
```

<!-- Source EN PDF p.218; unit 2672 -->

Membre

<!-- Source EN PDF p.218; unit 2673 -->

| Nom du membre | Descriptif |
|---|---|
| Les | Bayer2DNR module chaque ISO correspond au paramètre d'attribut algorithme |
| st2DSelect | Le module bayer2dnr calcule le paramètre d'attribut |

<!-- Source EN PDF p.218; unit 2674 -->

9.4.4.4  Abayer2dnr_Manual_Attr_V2_t

<!-- Source EN PDF p.218; unit 2675 -->

-Description -Définition des propriétés manuelles pour le module de désossage

<!-- Source EN PDF p.218; unit 2676 -->

Définition

<!-- Source EN PDF p.218; unit 2677 -->

```text
 typedef struct Abayer2dnr_Manual_Attr_V2_s
 {
     RK_Bayer2dnr_Params_V2_Select_t st2DSelect;
     RK_Bayer2dnr_Fix_V2_t st2Dfix;
 } Abayer2dnr_Manual_Attr_V2_t;
```

<!-- Source EN PDF p.218; unit 2678 -->

Membre

<!-- Source EN PDF p.218; unit 2679 -->

| Nom du membre | Descriptif |
|---|---|
| st2DSelect | Valeur du paramètre d'algorithme Bayer2DNR |
| St2Dfix | Bayer2DNR valeur d'enregistrement en mode manuel |

<!-- Source EN PDF p.218; unit 2680 -->

9.4.4.5  RK_Bayer2dnr_Params_V2_t

<!-- Source EN PDF p.218; unit 2681 -->

-Description -Définition du mode automatique du module de désennuagement et des paramètres correspondants de l'attribut ISO

<!-- Source EN PDF p.218; unit 2682 -->

Définition

<!-- Source EN PDF p.219; unit 2683 -->

```text
 typedef struct RK_Bayer2dnr_Params_V2_s
 {
     int enable;
     float iso[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int   lumapoint[16];
     int   sigma[RK_BAYER2DNR_V2_MAX_ISO_NUM][16];
     float filter_strength[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     float edgesofts[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     float ratio[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     float weight[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int   gauss_guide[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int pix_diff[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int diff_thld[RK_BAYER2DNR_V2_MAX_ISO_NUM];
 } RK_Bayer2dnr_Params_V2_t;
```

<!-- Source EN PDF p.219; unit 2684 -->

Membre

<!-- Source EN PDF p.220; unit 2685 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| activer | Paramètres de débogage | Le commutateur du module est activé. 1: Le module est allumé, 0: Le module est fermé. |
| ISO | Paramètres de débogage | Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 engins sont pris en charge |
| Lumatine | Données d'étalonnage | Différente luminosité de pixel correspond à différents points de courbe de sigma de bruit. Un total de 16 points |
| Sigma | Données d'étalonnage | Différente luminosité de pixel correspond à différents points de courbe de sigma de bruit. Un total de 16 points |
| gauss_guide | Paramètres de débogage | Indique si la direction gaussienne est activée. 1: Activer. 0: Fermé. |
| filter_strength | Paramètres de débogage | Paramètres de vitesse de dénigrement. La plage de valeurs est [0, 16], plus la valeur est élevée, plus la puissance de dénouement est grande. |
| les fils de fer ou de fer | Paramètres de débogage | Influe sur les poids de l'espace aérien. La valeur varie de 1 à 16, et la valeur par défaut est 1. |
| Taux | Paramètres de débogage | Des poids de seuil souples. La plage de valeurs est 0, 1.0. Plus la valeur est faible, plus la puissance de dénomination est grande |
| Poids | Paramètres de débogage | Plus le poids de sortie du filtre est élevé, plus l'intensité de dénouement est élevée. |
| pix_diff | Paramètres de débogage | 5x5 seuil de différence de pixel de fenêtre pour le filtrage bilatéral; valeur de configuration par défaut 0x3fff. |
| diff_thld | Paramètres de débogage | Le seuil de différence carrée pour le calcul des distances euclidiennes pour le filtrage bilatéral est de 0x3ff; |

<!-- Source EN PDF p.220; unit 2686 -->

9.4.4.6  RK_Bayer2dnr_Params_V2_Select_t

<!-- Source EN PDF p.220; unit 2687 -->

-Description -Définition des propriétés de l'algorithme en mode manuel du module de désossage

<!-- Source EN PDF p.220; unit 2688 -->

Définition

<!-- Source EN PDF p.220; unit 2689 -->

```text
 typedef struct RK_Bayer2dnr_Params_V2_Select_s
 {
     int enable;
     int lumapoint[16];
     int sigma[16];
     float filter_strength;
     float edgesofts;
     float ratio;
     float weight;
     int gauss_guide;
     int pix_diff;
     int diff_thld;
 } RK_Bayer2dnr_Params_V2_Select_t;
```

<!-- Source EN PDF p.221; unit 2690 -->

Membres

<!-- Source EN PDF p.221; unit 2691 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| activer | Paramètres de débogage | Le commutateur du module est activé. 1: Module ouvert, 0: Module désactivé. |
| Lumatine | Données d'étalonnage | La luminosité de Pixel différente correspond à différents points de courbe SIGMA. Au total, 16 points. |
| Sigma | Données d'étalonnage | La luminosité de Pixel différente correspond à différents points de courbe SIGMA. Au total, 16 points. |
| gauss_guide | Paramètres de débogage | Indique si le guidage gaussien est activé. 1: Activer. 0: Fermer. |
| filter_strength | Paramètres de débogage | Paramètres de force déçoise. La plage de valeurs [0, 16], plus la valeur est grande, plus la force de dénouement est grande. |
| les fils de fer ou de fer | Paramètres de débogage | Influe sur les poids de l'espace aérien. La plage de valeurs est [1, 16], et la valeur par défaut est 1. |
| Taux | Paramètres de débogage | Des poids de seuil souples. La plage de valeurs est [0, 1.0]. Plus la valeur est faible, plus la force de dénouement est grande. |
| Poids | Paramètres de débogage | Plus le poids de sortie du filtre est élevé, plus l'intensité de dénouement est élevée. |
| pix_diff | Paramètres de débogage | 5x5 seuil de différence de pixel de fenêtre pour le filtrage bilatéral; valeur de configuration par défaut 0x3fff. |
| diff_thld | Paramètres de débogage | Le seuil de différence carrée pour le calcul des distances euclidiennes pour le filtrage bilatéral est de 0x3ff; |

<!-- Source EN PDF p.221; unit 2692 -->

9.4.4.7  RK_Bayer2dnr_Fix_V2_t

<!-- Source EN PDF p.221; unit 2693 -->

-Description -Définition de la configuration du registre en mode manuel pour le module de désennui

<!-- Source EN PDF p.221; unit 2694 -->

Définition

<!-- Source EN PDF p.221; unit 2695 -->

```text
 typedef struct RK_Bayer2dnr_Fix_V2_s {
     //ISP_BAYNR_3A00_CTRL
     uint8_t baynr_lg2_mode;
     uint8_t baynr_gauss_en;
     uint8_t baynr_log_bypass;
     uint8_t baynr_en;
     // ISP_BAYNR_3A00_DGAIN0-2
     uint16_t baynr_dgain[3];
     // ISP_BAYNR_3A00_PIXDIFF
     uint16_t baynr_pix_diff;
     // ISP_BAYNR_3A00_THLD
     uint16_t baynr_diff_thld;
     uint16_t baynr_softthld;
     // ISP_BAYNR_3A00_W1_STRENG
     uint16_t bltflt_streng;
     uint16_t baynr_reg_w1;
     // ISP_BAYNR_3A00_SIGMAX0-15
     uint16_t sigma_x[16];
     // ISP_BAYNR_3A00_SIGMAY0-15
     uint16_t sigma_y[16];
     // ISP_BAYNR_3A00_WRIT_D
     uint16_t weit_d[3];
     uint16_t lg2_lgoff;
     uint16_t lg2_off;
     uint32_t dat_max;
 } RK_Bayer2dnr_Fix_V2_t;
 } RK_Bayer2dnr_Fix_V23_t;
```

<!-- Source EN PDF p.222; unit 2696 -->

Membres

<!-- Source EN PDF p.223; unit 2697 -->

| Paramètre | Largeur du bit | Description du paramètre |
|---|---|---|
| baynr_gauss_en | 1 | Gaussian 3x3 Filtre guidé Interrupteur Activer la position; 1: Allumer le filtrage; 0: Éteignez le filtrage; La valeur par défaut est 0; |
| baynr_log_bypass | 1 | log transform if to perfect the control bit, HDR hardware interne fored stopdown; 1: Activer le contournement de la transformation log, c'est-à-dire désactiver la transformation log; 0: Désactiver le contournement de la conversion log, c'est-à-dire activer la transformation log; La valeur par défaut est 0; |
| baynr_en | 1 | Interrupteur de réduction du bruit Bayer enclenche bit; 1: Allumez la réduction du bruit; 0: Éteignez la réduction du bruit; La valeur de configuration par défaut est 0; |
| baynr_dgain | 18 | En mode HDR, le paramètre correspondant au gain de trois images, 10 bits décimaux. |
| baynr_pix_diff | 14 | 5x5 seuil de différence de pixel de fenêtre pour le filtrage bilatéral; valeur de configuration par défaut 0x3fff |
| baynr_diff_thld | 10 | Le seuil de différence carrée pour le calcul de la distance euclidienne pour le filtrage bilatéral a une valeur de configuration par défaut de 0x3ff; |
| baynr_softthld | 10 | Valeur de poids du seuil mou, plus grande valeur, plus grand seuil, plus de bruit retenu, 10 bits décimal, valeur de configuration par défaut 0xa; |
| bltflt_streng | 12 | l'intensité de réduction du bruit du filtrage bilatéral; décimale 8bit; valeur de configuration par défaut 0xa3 |
| baynr_reg_w1 | 10 | La valeur de poids de sortie du filtre, plus la valeur est grande, plus la valeur de sortie est filtrée et plus la valeur d'origine est faible. Places décimales 10bit, valeur de configuration par défaut 0x3ff; |
| sigma_x | 16 | Les 16 niveaux de luminosité de la courbe de bruit devraient être configurés pour s'assurer que l'interpolation des deux valeurs est à la puissance de 2; |
| sigma_y | 16 | 16 niveaux de sigma sonore pour la courbe du bruit; Les paramètres de configuration sont étalonnés. |
| weit_d | 10 | Les valeurs de masse de l'espace aérien représentent les valeurs de poids des différents endroits. Decimal 10bit; Les valeurs de configuration par défaut sont 0x178, 0x249, 0x31d; |

<!-- Source EN PDF p.224; unit 2698 -->

9.4.4.8  rk_aiq_bayer2dnr_strength_v2_t

<!-- Source EN PDF p.224; unit 2699 -->

-Description -Définition de la structure de configuration d'intensité de dénomination du module de dénomination

<!-- Source EN PDF p.224; unit 2700 -->

Définition

<!-- Source EN PDF p.224; unit 2701 -->

```text
 typedef struct rk_aiq_bayer2dnr_strength_v2_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_bayer2dnr_strength_v2_t;
```

<!-- Source EN PDF p.224; unit 2702 -->

Membre

<!-- Source EN PDF p.224; unit 2703 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| Pourcentage | Intensité dénaturée, la plage de valeurs est de 0,0-1,0. |

<!-- Source EN PDF p.224; unit 2704 -->

9.4.4.9  rk_aiq_bayertnr_attrib_v2_t

<!-- Source EN PDF p.224; unit 2705 -->

-Description -Définition des paramètres du module de désossage

<!-- Source EN PDF p.224; unit 2706 -->

Définition

<!-- Source EN PDF p.224; unit 2707 -->

```text
 typedef struct rk_aiq_bayertnr_attrib_v2_s {
     rk_aiq_uapi_sync_t sync;
     Abayertnr_OPMode_V2_t eMode;
     Abayertnr_Auto_Attr_V2_t stAuto;
     Abayertnr_Manual_Attr_V2_t stManual;
 } rk_aiq_bayertnr_attrib_v2_t;
```

<!-- Source EN PDF p.224; unit 2708 -->

Membre

<!-- Source EN PDF p.224; unit 2709 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| eMode | Mode du module de dénising Bayertnr |
| stAuto | Paramètres de mode automatique du module de dénising Bayertnr |
| stManual | Paramètres manuels du mode de fonctionnement du module de dénisage Bayertnr |

<!-- Source EN PDF p.225; unit 2710 -->

9.4.4.10  Abayertnr_OPMode_V2_t

<!-- Source EN PDF p.225; unit 2711 -->

-Description -Définition du mode du module de dénomination

<!-- Source EN PDF p.225; unit 2712 -->

Définition

<!-- Source EN PDF p.225; unit 2713 -->

```text
 typedef enum Abayertnr_OPMode_V2_e {
     ABAYERTNRV2_OP_MODE_INVALID           = 0,
     ABAYERTNRV2_OP_MODE_AUTO              = 1,
     ABAYERTNRV2_OP_MODE_MANUAL            = 2,
     ABAYERTNRV2_OP_MODE_REG_MANUAL        = 3,
     ABAYERTNRV2_OP_MODE_MAX
 } Abayertnr_OPMode_V2_t;
```

<!-- Source EN PDF p.225; unit 2714 -->

Membre

<!-- Source EN PDF p.225; unit 2715 -->

| Nom du membre | Descriptif |
|---|---|
| ABAYERTNRV2_OP_MODE_INVALID | Bayer Domaine TNR Module Dénoisement Mode Invalid |
| ABAYERTNRV2_OP_MODE_AUTO | Bayer Domaine TNR Dénoisement Module Mode Auto |
| ABAYERTNRV2_OP_MODE_MANUAL | Bayer domaine TNR désonorisation module mode manuel paramètres algorithme |
| ABAYERTNRV2_OP_MODE_MAX | Le mode module de dénigrement maximum du domaine Bayer TNR est un mode invalide |

<!-- Source EN PDF p.225; unit 2716 -->

9.4.4.11  Abayertnr_Auto_Attr_V2_t

<!-- Source EN PDF p.225; unit 2717 -->

-Description -Définition des propriétés automatiques du module de désossage

<!-- Source EN PDF p.225; unit 2718 -->

Définition

<!-- Source EN PDF p.225; unit 2719 -->

```text
 typedef struct Abayertnr_Auto_Attr_V2_s
 {
     int bayernr3DEn;
     RK_Bayertnr_Params_V2_t st3DParams;
     RK_Bayertnr_Params_V2_Select_t st3DSelect;
 } Abayertnr_Auto_Attr_V2_t;
```

<!-- Source EN PDF p.225; unit 2720 -->

Membre

<!-- Source EN PDF p.226; unit 2721 -->

| Nom du membre | Descriptif |
|---|---|
| bayernr3DEn | Le module Bayer3dnr permet le commutateur |
| st3DPArams | Bayer3DNR module mode automatique chaque paramètre d'attribut d'algorithme correspondant ISO |
| st3DSelect | Le module baier3dnr calcule le paramètre attribut |

<!-- Source EN PDF p.226; unit 2722 -->

9.4.4.12  Abayertnr_Manual_Attr_V23_t

<!-- Source EN PDF p.226; unit 2723 -->

-Description -Définition des propriétés manuelles pour le module de désossage

<!-- Source EN PDF p.226; unit 2724 -->

Définition

<!-- Source EN PDF p.226; unit 2725 -->

```text
 typedef struct Abayertnr_Manual_Attr_V2_s
 {
     int bayernr3DEn;
     RK_Bayertnr_Params_V2_Select_t st3DSelect;
     RK_Bayertnr_Fix_V2_t st3DFix;
 } Abayertnr_Manual_Attr_V2_t;
```

<!-- Source EN PDF p.226; unit 2726 -->

Membre

<!-- Source EN PDF p.226; unit 2727 -->

| Nom du membre | Descriptif |
|---|---|
| bayernr3DEn | Le module Bayer3dnr permet le commutateur |
| st3DSelect | Valeur du paramètre de l'algorithme de mode manuel Bayer3DNR |
| St3Dfix | Bayer3DNR valeur d'enregistrement en mode manuel |

<!-- Source EN PDF p.226; unit 2728 -->

9.4.4.13  RK_Bayertnr_Params_V2_t

<!-- Source EN PDF p.226; unit 2729 -->

-Description -Définition du mode automatique du module de désennuagement et des paramètres correspondants de l'attribut ISO

<!-- Source EN PDF p.226; unit 2730 -->

Définition

<!-- Source EN PDF p.226; unit 2731 -->

```text
 typedef struct RK_Bayertnr_Params_V2_s
 {
     int enable;
     float iso[RK_BAYERNR_V2_MAX_ISO_NUM];
     //calib
     int   lumapoint[16];
     int   sigma[RK_BAYERNR_V2_MAX_ISO_NUM][16];
     int   lumapoint2[16];
     int   lo_sigma[RK_BAYERNR_V2_MAX_ISO_NUM][16];
     int   hi_sigma[RK_BAYERNR_V2_MAX_ISO_NUM][16];
     //tuning
     int   thumbds[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_enable[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   hi_enable[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_med_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_gsbay_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_gslum_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   hi_med_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   hi_gslum_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   global_pk_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   global_pksq[RK_BAYERNR_V2_MAX_ISO_NUM];
     float lo_filter_strength[RK_BAYERNR_V2_MAX_ISO_NUM];
     float hi_filter_strength[RK_BAYERNR_V2_MAX_ISO_NUM];
     float soft_threshold_ratio[RK_BAYERNR_V2_MAX_ISO_NUM];
     float hi_wgt_comp[RK_BAYERNR_V2_MAX_ISO_NUM];
     float clipwgt[RK_BAYERNR_V2_MAX_ISO_NUM];
     float hidif_th[RK_BAYERNR_V2_MAX_ISO_NUM];
 } RK_Bayertnr_Params_V2_t;
```

<!-- Source EN PDF p.227; unit 2732 -->

Membre

<!-- Source EN PDF p.228; unit 2733 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| Activer | Paramètres de débogage | Module Activer le commutateur |
| iso | Paramètres de débogage | Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seulement 13 |
| lumapoint / sigma | Paramètres d'étalonnage | La valeur de la courbe de bruit correspondant à une luminosité différente. Au total, 16 points. Lumapoint correspond à la luminosité du pixel, et sigma correspond à la valeur de la courbe sonore |
| Lumapoint2 / lo_sigma | Paramètres d'étalonnage | La valeur de la courbe de bruit correspondant à une luminosité différente. Au total, 16 points. Lumapoint2 correspond à la luminosité des pixels, et lo_sigma correspond à la valeur de la courbe sonore |
| Lumapoint2 / hi_sigma | Paramètres d'étalonnage | La valeur de la courbe de bruit correspondant à une luminosité différente. Un total de 16 points. lumapoint2 correspond à la luminosité du pixel, et hi_sigma correspond à la valeur de courbe sonore |
| Pouces | Paramètres de débogage | Échelle de prélèvement inférieure |
| lo_enable | Paramètres de débogage | Le mouvement basse fréquence détermine s'il est ouvert ou non, 1 s'ouvre, 0 se ferme. Il est activé par défaut. |
| hi_enable | Paramètres de débogage | Jugement du mouvement haute fréquence, ouverture ou non. Il est activé par défaut |
| lo_med_en | Paramètres de débogage | Interrupteur interne à basse fréquence, 1 marche, 0 arrêt. Il est activé par défaut |
| lo_gsbay_en | Paramètres de débogage | Interrupteur interne à basse fréquence, 1 marche, 0 arrêt. Il est activé par défaut |
| lo_gslum_en | Paramètres de débogage | Interrupteur interne à basse fréquence, 1 marche, 0 arrêt. Il est activé par défaut |
| hi_med_en | Paramètres de débogage | Interrupteur interne à haute fréquence, 1 marche, 0 arrêt. Il est activé par défaut |
| hi_gslum_en | Paramètres de débogage | Interrupteur interne à haute fréquence, 1 marche, 0 arrêt. Il est activé par défaut |
| global_pk_en | Paramètres de débogage | Indique s'il faut utiliser PK global pour le dénouement du domaine temporel, 1 est utilisé, 0 n'est pas utilisé. Actuellement, seulement 0. |

<!-- Source EN PDF p.229; unit 2734 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| global_pksq | Paramètres de débogage | La valeur carrée du pk global, qui est utilisé lorsque le global_pk_en est 1. La valeur par défaut est 1024 et la plage de valeurs est [0, 268435455] |
| lo_filter_strength | Paramètres de débogage | L'exercice à haute fréquence détermine la force. En fin de compte, elle affecte Hi Sigma, qui à son tour affecte l'intensité de dénigrement dans le domaine temporel. La valeur par défaut est 1, et la plage de valeurs est [0,0, 16,0] |
| hi_filter_strength | Paramètres de débogage | L'exercice à haute fréquence détermine la force. En fin de compte, elle affecte Hi Sigma, qui à son tour affecte l'intensité de dénigrement dans le domaine temporel. La valeur par défaut est 1, et la plage de valeurs est [0,0, 16,0] |
| soft_threshold_ratio | Paramètres de débogage | Des poids de seuil souples. Plus la valeur est élevée, plus le bruit est retenu et la plage de valeurs est [0,0 1,0], et la valeur par défaut est 0 |
| hi_wgt_comp | Paramètres de débogage | La valeur du coefficient proportionnel de la compensation du poids de superposition n'est utile que lorsque la fréquence élevée est activée; La valeur par défaut est 0,16 et la plage de valeurs est [0,0, 1,0]. |
| clipwgt | Paramètres de débogage | La valeur limite de poids de l'image superposée. La valeur par défaut est 0,03215, et la plage de valeurs est [0,0, 1,0]. |
| hidif_th | Paramètres de débogage | Seuil de différence de fréquence élevée. La valeur par défaut est 32767, et la plage de valeurs est [0, 65535]. |

<!-- Source EN PDF p.229; unit 2735 -->

9.4.4.14  RK_Bayertnr_Params_V2_Select_t

<!-- Source EN PDF p.229; unit 2736 -->

Description Définition de la structure de propriété de l'algorithme en mode manuel pour le module Denoising

<!-- Source EN PDF p.229; unit 2737 -->

Définition

<!-- Source EN PDF p.229; unit 2738 -->

```text
 typedef struct RK_Bayertnr_Params_V2_Select_s
 {
     int enable;
     //calib
     int lumapoint[16];
     int sigma[16];
     int lumapoint2[16];
     int lo_sigma[16];
     int hi_sigma[16];
     //tuning
     int thumbds;
     int lo_enable;
     int hi_enable;
     int lo_med_en;
     int lo_gsbay_en;
     int lo_gslum_en;
     int hi_med_en;
     int hi_gslum_en;
     int global_pk_en;
     int global_pksq;
     float lo_filter_strength;
     float hi_filter_strength;
     float soft_threshold_ratio;
     float clipwgt;
     float hi_wgt_comp;
     float hidif_th;
 } RK_Bayertnr_Params_V2_Select_t;
```

<!-- Source EN PDF p.230; unit 2739 -->

Membre

<!-- Source EN PDF p.231; unit 2740 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| Activer | Paramètres de débogage | Le module permet le commutateur |
| lumapoint / sigma | Paramètres d'étalonnage | La valeur de la courbe de bruit correspondant à une luminosité différente. Au total, 16 points. Lumapoint correspond à la luminosité du pixel, et sigma correspond à la valeur de la courbe sonore |
| Lumapoint2 / lo_sigma | Paramètres d'étalonnage | La valeur de la courbe de bruit correspondant à une luminosité différente. Au total, 16 points. Lumapoint2 correspond à la luminosité des pixels, et lo_sigma correspond à la valeur de la courbe sonore |
| Lumapoint2 / hi_sigma | Paramètres d'étalonnage | La valeur de la courbe de bruit correspondant à une luminosité différente. Au total, 16 points. Lumapoint2 correspond à la luminosité des pixels, et hi_sigma correspond à la valeur de la courbe sonore |
| Pouces | Paramètres de débogage | Taux de réduction de l'échantillonnage |
| lo_enable | Paramètres de débogage | Le mouvement basse fréquence détermine s'il est ouvert ou non, 1 s'ouvre, 0 se ferme. Il est activé par défaut. |
| hi_enable | Paramètres de débogage | Jugement de mouvement haute fréquence s'il faut ouvrir, 1 ouvrir, 0 désactive. Il est activé par défaut. |
| lo_med_en | Paramètres de débogage | Interrupteur interne de sous-module basse fréquence, 1 marche, 0 marche. Il est activé par défaut. |
| lo_gsbay_en | Paramètres de débogage | Interrupteur interne de sous-module basse fréquence, 1 marche, 0 marche. Il est activé par défaut. |
| lo_gslum_en | Paramètres de débogage | Interrupteur interne de sous-module basse fréquence, 1 marche, 0 marche. Il est activé par défaut. |
| hi_med_en | Paramètres de débogage | Interrupteur interne de sous-module haute fréquence, 1 marche, 0 marche. Il est activé par défaut. |
| hi_gslum_en | Paramètres de débogage | Interrupteur interne de sous-module haute fréquence, 1 marche, 0 marche. Il est activé par défaut. |
| global_pk_en | Paramètres de débogage | Indique s'il faut utiliser PK global pour le dénouement du domaine temporel, 1 est utilisé, 0 n'est pas utilisé. Actuellement, seulement 0. |
| global_pksq | Paramètres de débogage | La valeur carrée du pk global, qui est utilisé lorsque le global_pk_en est 1. La valeur par défaut est 1024 et la plage de valeurs est [0, 268435455] |

<!-- Source EN PDF p.232; unit 2741 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| lo_filter_strength | Paramètres de débogage | L'exercice à haute fréquence détermine la force. En fin de compte, elle affecte Hi Sigma, qui à son tour affecte l'intensité de dénigrement dans le domaine temporel. Valeur par défaut 1, plage de valeurs[0,0, 16,0] |
| hi_filter_strength | Paramètres de débogage | L'exercice à haute fréquence détermine la force. En fin de compte, elle affecte Hi Sigma, qui à son tour affecte l'intensité de dénigrement dans le domaine temporel. Valeur par défaut 1, plage de valeurs[0,0, 16,0] |
| soft_threshold_ratio | Paramètres de débogage | Des poids de seuil souples. Plus la valeur est élevée, plus le bruit est retenu et la plage de valeurs est [0,0 1,0], et la valeur par défaut est 0. |
| hi_wgt_comp | Paramètres de débogage | La valeur du coefficient proportionnel de la compensation du poids de superposition n'est utile que lorsque la fréquence élevée est activée; La valeur par défaut est 0,16 et la plage de valeurs est [0,0, 1,0]. |
| clipwgt | Paramètres de débogage | La valeur limite de poids de l'image superposée. La valeur par défaut est 0,03215, et la plage de valeurs est 0,0, 1.0. |
| hidif_th | Paramètres de débogage | Seuil de différence de fréquence élevée. La valeur par défaut est 32767 et la plage de valeurs est 0, 65535. |

<!-- Source EN PDF p.232; unit 2742 -->

9.4.4.15  RK_Bayertnr_Params_V23_Select_t

<!-- Source EN PDF p.232; unit 2743 -->

Description Définition de la structure d'attribut de l'algorithme en mode manuel pour le module de désossage

<!-- Source EN PDF p.232; unit 2744 -->

Définition

<!-- Source EN PDF p.232; unit 2745 -->

```text
 typedef struct RK_Bayertnr_Params_V23_Select_s
 {
     int enable;
     //calib
     int lumapoint[16];
     int sigma[16];
     int lumapoint2[16];
     int lo_sigma[16];
     int hi_sigma[16];
     //tuning
     int thumbds_w;
     int thumbds_h;
     int lo_enable;
     int hi_enable;
     int lo_med_en;
     int lo_gsbay_en;
     int lo_gslum_en;
     int hi_med_en;
     int hi_gslum_en;
     int trans_en;
     int wgt_use_mode;
     int wgt_mge_mode;
     int hi_guass;
     int kl_guass;
     bool global_pk_en;
     int global_pksq;
     float lo_filter_strength;
     float hi_filter_strength;
     float soft_threshold_ratio;
     float lo_clipwgt;
     float hi_wgt_comp;
     int   hidif_th;
     float lo_filter_rat0;
     int   lo_filter_thed0;
     int hi_filter_abs_ctrl;
     int hi_filter_filt_bay;
     int hi_filter_filt_avg;
     int hi_filter_filt_mode;
     float hi_filter_rat0;
     int   hi_filter_thed0;
     float hi_filter_rat1;
     int   hi_filter_thed1;
```

<!-- Source EN PDF p.233; unit 2746 -->

```text
     int   guass_guide_coeff0;
     int   guass_guide_coeff1;
     int   guass_guide_coeff2;
     int   guass_guide_coeff3;
 } RK_Bayertnr_Params_V23_Select_t;
```

<!-- Source EN PDF p.233; unit 2747 -->

Membres

<!-- Source EN PDF p.234; unit 2748 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| Activer | Paramètres de débogage | Module Activer le commutateur |
| lumapoint / sigma | Paramètres d'étalonnage | Valeurs de courbe de bruit pour différentes luminosités. Au total, 16 points. LumaPoint correspond à la luminosité de Pixel, et Sigma correspond à la valeur de la courbe de bruit |
| Lumapoint2 / lo_sigma | Paramètres d'étalonnage | Valeurs de courbe de bruit pour différentes luminosités. Un total de 16 points. lumapoint2 correspond à la luminosité du pixel, et lo_sigma correspond à la valeur de courbe sonore |
| Lumapoint2 / hi_sigma | Paramètres d'étalonnage | Valeurs de courbe de bruit pour différentes luminosités. Un total de 16 points. lumapoint2 correspond à la luminosité du pixel, et hi_sigma correspond à la valeur de courbe sonore |
| thumbds_w thumbds_h | Paramètres de débogage | Le rapport de réduction ne prend actuellement en charge que trois modes : 4x4, 8x4 et 8x8. Mode 8x4 par défaut. |
| lo_enable | Paramètres de débogage | Le mouvement basse fréquence détermine si le mouvement est activé, 1 allumé, 0 éteint. Ouvrir par défaut. |
| hi_enable | Paramètres de débogage | Le mouvement à haute fréquence détermine si le mouvement est activé, 1 allumé, 0 éteint. Ouvrir par défaut. |
| lo_med_en | Paramètres de débogage | Interrupteur interne à basse fréquence, 1 marche, 0 arrêt. Ouvrir par défaut. |
| lo_gsbay_en | Paramètres de débogage | Interrupteur interne à basse fréquence, 1 marche, 0 arrêt. Ouvrir par défaut. |
| lo_gslum_en | Paramètres de débogage | Interrupteur interne à basse fréquence, 1 marche, 0 arrêt. Ouvrir par défaut. |
| hi_med_en | Paramètres de débogage | Interrupteur interne à haute fréquence, 1 marche, 0 arrêt. Ouvrir par défaut. |
| hi_gslum_en | Paramètres de débogage | Interrupteur interne à haute fréquence, 1 marche, 0 arrêt. Ouvrir par défaut. |
| global_pk_en | Paramètres de débogage | Si PK global est utilisé pour la réduction du bruit dans le domaine temporel, 1 est utilisé et 0 n'est pas. Actuellement, seulement 0. |
| global_pksq | Paramètres de débogage | La valeur carrée du pk global, qui est utilisé seulement lorsque le global_pk_en est 1. La valeur par défaut est 1024 et la plage de valeurs est [0, 268435455] |

<!-- Source EN PDF p.235; unit 2749 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| lo_filter_strength | Paramètres de débogage | Force de jugement du mouvement haute fréquence. Enfin, elle affecte HI Sigma, qui à son tour affecte la force de dénigrement du domaine temporel. Valeur par défaut 1, plage de valeurs [0,0, 16,0] |
| hi_filter_strength | Paramètres de débogage | Force de jugement du mouvement haute fréquence. Enfin, elle affecte HI Sigma, qui à son tour affecte la force de dénigrement du domaine temporel. Valeur par défaut 1, plage de valeurs [0,0, 16,0] |
| soft_threshold_ratio | Paramètres de débogage | Des poids de seuil souples. Plus la valeur est grande, plus le bruit est retenu et la plage de valeurs [0,0 1,0], la valeur par défaut est 0. |
| hi_wgt_comp | Paramètres de débogage | La valeur du coefficient d'échelle du complément de poids superposé n'est utile que lorsque la haute fréquence est activée; La valeur par défaut est 0,16 et la plage de valeurs est [0,0, 1,0]. |
| lo_clipwgt | Paramètres de débogage | La valeur limite de poids pour la superposition de l'image. La valeur par défaut est 0,03215, et la plage de valeurs est [0,0, 1,0]. |
| hidif_th | Paramètres de débogage | Seuil de différence de fréquence élevée. La valeur par défaut est 32767, et la plage de valeurs est [0, 65535]. |
| trans_en | Paramètres de débogage | Indique si l'enregistrement de la bande passante est activé. 0: Ne pas activer, 1: Activer. mode linéaire peut être défini. Le mode HDR est recommandé pour configurer 0. |
| wgt_use_mode | Paramètres de débogage | Indique s'il faut activer la fonction d'optimisation lors de la fusion du poids. 0: Ne pas activer, 1: Activer. |
| wgt_mge_mode | Paramètres de débogage | Le calcul du poids à haute fréquence tourne sur la fonction d'optimisation. 0: Ne pas activer, 1: Activer. |
| hi_guass | Paramètres de débogage | SIGMA haute fréquence utilise des données filtrées, ou des données brutes non filtrées. 0: Utiliser les données brutes, 1: Utiliser les données filtrées. |
| kl_guass | Paramètres de débogage | PK sigma recherche des données filtrées ou des données brutes non filtrées. 0: Utiliser les données brutes, 1: Utiliser les données filtrées. |
| lo_filter_rat0 | Paramètres de débogage | Lors du calcul du poids du jugement de mouvement à basse fréquence, la valeur de différence doit être soustraite du paramètre de proportion de données. range [0,0, 16.0], valeur par défaut 1. |
| lo_filter_thed0 | Paramètres de débogage | Lors du calcul du poids du jugement de mouvement à basse fréquence, le paramètre de compensation des données doit être soustrait de la valeur de différence. valeur variance [0, 4095], valeur par défaut 0. |

<!-- Source EN PDF p.236; unit 2750 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| hi_filter_rat0 | Paramètres de débogage | La proportion de données à soustraire lors du calcul du premier poids du mouvement haute fréquence. plage de valeurs [0,0, 16,0], valeur par défaut 1. |
| hi_filter_thed0 | Paramètres de débogage | Lorsque le premier poids est calculé pour le jugement de mouvement haute fréquence, la valeur de compensation des données doit être soustraite de la valeur de différence. valeur plage [0, 4095], valeur par défaut 256. |
| hi_filter_rat1 | Paramètres de débogage | Lors du calcul du deuxième poids du jugement de mouvement à haute fréquence, la proportion de données à soustraire de la valeur de différence. valeur plage [0,0, 16.0], valeur par défaut 1. |
| hi_filter_thed1 | Paramètres de débogage | Lors du calcul du deuxième poids du jugement de mouvement à haute fréquence, la valeur de compensation des données à soustraire de la valeur de différence est . valeur variance [0, 4095], et la valeur par défaut est 1024. |
| hi_filter_abs_ctrl | Paramètres de débogage | Sélection de la position absolue pour le calcul du poids à haute fréquence. 0: Différence-&gt;median-&gt;Gaussian-&gt;abs 1: Différence-&gt;median-&gt;abs-&gt;Gaussian par défaut 0. |
| hi_filter_filt_bay | Paramètres de débogage | Lors du calcul des poids à haute fréquence, Gaussian détermine si les 4 canaux des données de Bayer sont calculés séparément. 1: Calcul séparé, 4 canaux font 3x3 Gaussian 0: 4 canaux ne sont pas calculés séparément, faire 5x7 Gaussian. valeur par défaut 0. |
| hi_filter_filt_avg | Paramètres de débogage | Indique si la fonction de filtrage 5x5 est activée lors du calcul du poids haute fréquence. 0: pas dessus, 1: dessus. La valeur par défaut est 0. |
| hi_filter_filt_mode | Paramètres de débogage | Sélection du mode filtre lors du calcul des poids à haute fréquence. plage [0, 4]. La valeur par défaut est 4. |
| guass_guide_coeff0 | Paramètres de débogage | Opérateurs de filtres gaussiens. portée [0, 64]. Les valeurs par défaut sont 16,8,16,8. |

<!-- Source EN PDF p.236; unit 2751 -->

9.4.4.16  RK_Bayertnr_Fix_V2_t

<!-- Source EN PDF p.236; unit 2752 -->

-Description -Définition de la configuration du registre en mode manuel pour le module de désennui

<!-- Source EN PDF p.236; unit 2753 -->

Définition

<!-- Source EN PDF p.237; unit 2754 -->

```text
 typedef struct RK_Bayertnr_Fix_V2_s {
     // BAY3D_BAY3D_CTRL 0x2c00
     uint8_t bay3d_exp_sel;
     uint8_t bay3d_soft_st;
     uint8_t bay3d_soft_mode;
     uint8_t bay3d_bwsaving_en;
     uint8_t bay3d_loswitch_protect;
     uint8_t bay3d_glbpk_en;
     uint8_t bay3d_logaus3_bypass_en;
     uint8_t bay3d_logaus5_bypass_en;
     uint8_t bay3d_lomed_bypass_en;
     uint8_t bay3d_hichnsplit_en;
     uint8_t bay3d_hiabs_pssel;
     uint8_t bay3d_higaus_bypass_en;
     uint8_t bay3d_himed_bypass_en;
     uint8_t bay3d_lobypass_en;
     uint8_t bay3d_hibypass_en;
     uint8_t bay3d_bypass_en;
     uint8_t bay3d_en_i;
     // BAY3D_BAY3D_KALRATIO 0x2c04
     uint16_t bay3d_softwgt;
     uint16_t bay3d_hidif_th;
     // BAY3D_BAY3D_GLBPK2 0x2c08
     uint32_t bay3d_glbpk2;
     // BAY3D_BAY3D_WGTLMT 0x2c10
     uint16_t bay3d_wgtlmt;
     uint16_t bay3d_wgtratio;
     // BAY3D_BAY3D_SIG_X0  0x2c14 - 0x2c30
     uint16_t bay3d_sig0_x[16];
     // BAY3D_BAY3D_SIG0_Y0 0x2c34 - 0x2c50
     uint16_t bay3d_sig0_y[16];
     // BAY3D_BAY3D_SIG_X0  0x2c54 - 0x2c70
     uint16_t bay3d_sig1_x[16];
     // BAY3D_BAY3D_SIG1_Y0 0x2c74 - 0x2c90
     uint16_t bay3d_sig1_y[16];
     // BAY3D_BAY3D_SIG2_Y0 0x2c94 - 0x2cb0
     uint16_t bay3d_sig2_y[16];
     //BAY3D_BAY3D_LODIF_STAT0 0x2cb4 -0x2cb8
     uint64_t ro_sum_lodif;
     //BAY3D_BAY3D_LODIF_STAT0 0x2cbc -0x2cc0
     uint64_t ro_sum_hidif0;
     //BAY3D_BAY3D_MI_ST 0x2CC8
     uint8_t sw_bay3dmi_st_linemode;
     uint8_t sw_bay3d_mi2cur_linecnt;
 } RK_Bayertnr_Fix_V2_t;
```

<!-- Source EN PDF p.238; unit 2755 -->

Membre

<!-- Source EN PDF p.239; unit 2756 -->

| Paramètre | Largeur du bit | Description du paramètre |
|---|---|---|
| bay3d_soft_st | 1 | Le démarrage du mode de démarrage de l'impulsion, écrit lors de l'activation 1. |
| bay3d_soft_mode | 1 | Activer les bits pour le mode logiciel. 1: Activer le mode logiciel; 0: Éteignez le mode logiciel; Valeur de configuration par défaut 0x0; |
| bay3d_bwsaving_en | 1 | L'optimisation de la largeur de bande permet des bits, non-HDR est efficace. 1: Activer l'optimisation; 0: Étendre l'optimisation; La valeur de configuration par défaut 0x0; |
| bay3d_loswitch_protect | 1 | Pas encore soutenu. |
| bay3d_glbpk_en | 1 | si la réduction du bruit dans le domaine temporel de Bayer utilise le pk global; 1: Utiliser les valeurs de pk global; 0: Utiliser une valeur locale de pk; La valeur de configuration par défaut est 1; |
| bay3d_logaus3_bypass_en | 1 | si la basse fréquence est filtrée par Gaussian dans le domaine de luminosité post-étape; 1: Ne pas faire; 0: Do; La valeur de configuration par défaut 0x0; |
| bay3d_logaus5_bypass_en | 1 | si les basses fréquences sont filtrées par Gaussian sur le domaine pré-baiser; 1: Ne pas faire; 0: Do; La valeur de configuration par défaut 0x0; |
| bay3d_lomed_bypass_en | 1 | si la basse fréquence est filtrée pour la médiane; 1: Ne pas faire; 0: Do; La valeur de configuration par défaut 0x0; |
| bay3d_hichnsplit_en | 1 | Le filtre gaussien qui le sélectionne lorsque le jugement à haute fréquence est effectué sur le domaine de baier ou le domaine de luminosité, et ce bit d'activation est activé lorsque seul le jugement de mouvement à haute fréquence est ouvert; 1: filtrage gaussien dans le domaine de baier; 0: filtrage gaussien dans le domaine de luminosité; La valeur de configuration par défaut 0x0; |

<!-- Source EN PDF p.240; unit 2757 -->

| Paramètre | Largeur du bit | Description du paramètre |
|---|---|---|
| bay3d_hiabs_pssel | 1 | Indique s'il faut faire une valeur absolue avant le filtrage gaussien lors du jugement des hautes fréquences, et ouvrir ce niveau d'activation lorsque l'on ouvre seulement le jugement de mouvement haute fréquence; 1: Do; 0: Ne pas faire; La valeur de configuration par défaut 0x0; |
| bay3d_higaus_bypass_en | 1 | si le filtrage gaussien est effectué à haute fréquence; 1: Ne pas faire; 0: Do; La valeur de configuration par défaut 0x0; |
| bay3d_himed_bypass_en | 1 | si la haute fréquence est filtrée à la valeur médiane; 1: Ne pas faire; 0: Do; La valeur de configuration par défaut 0x0; |
| bay3d_lobypass_en | 1 | Mouvement haute fréquence détermine si elle est ouverte ; 1: Fermer ; 0: Ouvrir ; Valeur de configuration par défaut 0x0 ; Actuellement, ce bit ne supporte pas les changements dynamiques, et la valeur par défaut est toujours 0. |
| bay3d_hibypass_en | 1 | Mouvement haute fréquence détermine si elle est ouverte; 1: Fermer; 0: Ouvrir; La valeur de configuration par défaut 0x0; |
| bay3d_bypass_en | 1 | Le contournement de Bayer permet une réduction du bruit dans le domaine du temps; 1: le contournement ouvert, équivalent à Bayer3d, ne fait rien. 0: Fermez le contournement; La valeur de configuration par défaut est 0; |
| bay3d_en_i | 1 | Interruptage du bit pour la réduction du bruit dans le domaine de Bayer; 1: Allumer la réduction du bruit dans le domaine de temps; 0: Interdire la réduction du bruit dans le domaine de temps; La valeur de configuration par défaut est 0; |
| bay3d_softwgt | 10 | La valeur de poids du seuil mou, plus la valeur est grande, plus le seuil est grand, plus le bruit est élevé. Places décimales 10bit, valeur de configuration par défaut 0x100; |
| bay3d_hidif_th | 16 | Compter le seuil pour le nombre de valeurs de différence de fréquence élevée. Valeur de configuration par défaut 0xffff |
| bay3d_glbpk2 | 28 | La valeur carrée du pk global, qui est utilisé seulement lorsque le pk_en est 0. Valeur de configuration par défaut 0x800; |
| bay3d_wgtlmt | 10 | Valeur limite de poids pour les superpositions d'images. Les places décimales sont de 10 chiffres, valeur de configuration par défaut 0x380; |

<!-- Source EN PDF p.241; unit 2758 -->

| Paramètre | Largeur du bit | Description du paramètre |
|---|---|---|
| bay3d_wgtratio | 10 | La valeur du coefficient d'échelle du complément de poids superposé n'est utile que lorsque la haute fréquence est activée; les positions décimales sont de 10 chiffres, valeur de configuration par défaut 0x0; |
| bay3d_sig0_x0-15 | 16 | Les 16 niveaux de luminosité de la courbe de bruit devraient être configurés pour s'assurer que la différence entre les deux valeurs est à la puissance de 2; |
| bay3d_sig0_y0-15 | 14 | 16 niveaux de sigma sonore pour la courbe du bruit; Les paramètres de configuration sont étalonnés. |
| bay3d_sig1_x0-15 | 16 | Les 16 niveaux de luminosité des courbes de bruit à haute et basse fréquence devraient être configurés pour garantir que la différence entre les deux valeurs soit de 2; |
| bay3d_sig1_y0-15 | 14 | 16 niveaux SIGMA de bruit pour les courbes de bruit à haute fréquence; Les paramètres de configuration sont étalonnés. |
| bay3d_sig2_y0-15 | 14 | 16 niveaux de sigma sonore pour les courbes de bruit basse fréquence; Les paramètres de configuration sont étalonnés. |

<!-- Source EN PDF p.241; unit 2759 -->

9.4.4.17  rk_aiq_bayertnr_strength_v2_t

<!-- Source EN PDF p.241; unit 2760 -->

-Description -Définition de la structure de configuration d'intensité de dénomination du module de dénomination

<!-- Source EN PDF p.241; unit 2761 -->

Définition

<!-- Source EN PDF p.241; unit 2762 -->

```text
 typedef struct rk_aiq_bayertnr_strength_v2_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_bayertnr_strength_v2_t;
```

<!-- Source EN PDF p.241; unit 2763 -->

Membre

<!-- Source EN PDF p.241; unit 2764 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| Pourcentage | Intensité dénaturée, la plage de valeurs est de 0,0-1,0. |

<!-- Source EN PDF p.241; unit 2765 -->

9.4.4.18  rk_aiq_ynr_attrib_v3_t

<!-- Source EN PDF p.241; unit 2766 -->

-Description -Définition des paramètres du module de dénouement

<!-- Source EN PDF p.241; unit 2767 -->

Définition

<!-- Source EN PDF p.242; unit 2768 -->

```text
 typedef struct rk_aiq_ynr_attrib_v3_s {
     rk_aiq_uapi_sync_t sync;
     Aynr_OPMode_V3_t eMode;
     Aynr_Auto_Attr_V3_t stAuto;
     Aynr_Manual_Attr_V3_t stManual;
 } rk_aiq_ynr_attrib_v3_t;
```

<!-- Source EN PDF p.242; unit 2769 -->

Membre

<!-- Source EN PDF p.242; unit 2770 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| eMode | Mode du module Ynr Denoising |
| stAuto | Paramètres de mode automatique du module de dénising YNR |
| stManual | Paramètres de mode manuel du module Ynr Denoising |

<!-- Source EN PDF p.242; unit 2771 -->

9.4.4.19  Aynr_OPMode_V3_t

<!-- Source EN PDF p.242; unit 2772 -->

-Description -Définition du mode du module de dénomination

<!-- Source EN PDF p.242; unit 2773 -->

Définition

<!-- Source EN PDF p.242; unit 2774 -->

```text
 typedef enum Aynr_OPMode_V3_e {
     AYNRV3_OP_MODE_INVALID           = 0,
     AYNRV3_OP_MODE_AUTO              = 1,
     AYNRV3_OP_MODE_MANUAL            = 2,
     AYNRV3_OP_MODE_REG_MANUAL        = 3,
     AYNRV3_OP_MODE_MAX
 } Aynr_OPMode_V3_t;
```

<!-- Source EN PDF p.242; unit 2775 -->

Membre

<!-- Source EN PDF p.242; unit 2776 -->

| Nom du membre | Descriptif |
|---|---|
| AYNRV3_OP_MODE_INVALID | Y-domaine yrn module de désonisation mode invalide |
| AYNRV3_OP_MODE_AUTO | Y-Domaine YNR Dénoisage du module Mode automatique |
| AYNRV3_OP_MODE_MANUAL | Paramètres d'algorithme Y-domaine pour le mode manuel du module de désonisation de ynr |
| AYNRV3_OP_MODE_REG_MANUAL | Y-domaine Paramètres d'enregistrement pour le mode manuel du module de désonisation de yrn |
| AYNRV3_OP_MODE_MAX | Y-domaine yrn mode module de désonisation maximum, est un mode invalide |

<!-- Source EN PDF p.243; unit 2777 -->

9.4.4.20  Aynr_Auto_Attr_V3_t

<!-- Source EN PDF p.243; unit 2778 -->

-Description -Définition des propriétés automatiques du module de désossage

<!-- Source EN PDF p.243; unit 2779 -->

Définition

<!-- Source EN PDF p.243; unit 2780 -->

```text
 typedef struct Aynr_Auto_Attr_V3_s
 {
     RK_YNR_Params_V3_t stParams;
     RK_YNR_Params_V3_Select_t stSelect;
 } Aynr_Auto_Attr_V3_t;
```

<!-- Source EN PDF p.243; unit 2781 -->

Membre

<!-- Source EN PDF p.243; unit 2782 -->

| Nom du membre | Descriptif |
|---|---|
| stParams | Chaque ISO du module yrn correspond au paramètre d'attribut algorithme |
| stSelect | Le module yrn calcule le paramètre d'attribut |

<!-- Source EN PDF p.243; unit 2783 -->

9.4.4.21  Aynr_Manual_Attr_V3_t

<!-- Source EN PDF p.243; unit 2784 -->

-Description -Définition des propriétés manuelles pour le module de désossage

<!-- Source EN PDF p.243; unit 2785 -->

Définition

<!-- Source EN PDF p.243; unit 2786 -->

```text
 typedef struct Aynr_Manual_Attr_V3_s
 {
     RK_YNR_Params_V3_Select_t stSelect;
     RK_YNR_Fix_V3_t stFix;
 } Aynr_Manual_Attr_V3_t;
```

<!-- Source EN PDF p.243; unit 2787 -->

Membre

<!-- Source EN PDF p.243; unit 2788 -->

| Nom du membre | Descriptif |
|---|---|
| stSelect | Valeur du paramètre Algorithme |
| stFix | Valeur du registre YNNR |

<!-- Source EN PDF p.243; unit 2789 -->

9.4.4.22  RK_YNR_Params_V3_t

<!-- Source EN PDF p.243; unit 2790 -->

-Description -Définition des paramètres d'attribut de chaque algorithme correspondant ISO dans le mode automatique du module de dénivellation YNR

<!-- Source EN PDF p.243; unit 2791 -->

Définition

<!-- Source EN PDF p.244; unit 2792 -->

```text
 typedef struct RK_YNR_Params_V3_s
 {
     int enable;
     char version[64];
     float iso[RK_YNR_V3_MAX_ISO_NUM];
     RK_YNR_Params_V3_Select_t arYnrParamsISO[RK_YNR_V3_MAX_ISO_NUM];
 } RK_YNR_Params_V3_t;
```

<!-- Source EN PDF p.244; unit 2793 -->

Membre

<!-- Source EN PDF p.244; unit 2794 -->

| Nom du membre | Descriptif |
|---|---|
| activer | Le module yrn permet le commutateur |
| version | Numéro de version du module yrn |
| iso | Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, il ne prend en charge que 13 fichiers |
| RK_YNR_Params_V3_Select_t | Paramètres d'algorithme du module YYNR |

<!-- Source EN PDF p.244; unit 2795 -->

9.4.4.23  RK_YNR_Params_V3_Select_t

<!-- Source EN PDF p.244; unit 2796 -->

-Description -Définition des propriétés de l'algorithme en mode manuel du module de désossage

<!-- Source EN PDF p.244; unit 2797 -->

Définition

<!-- Source EN PDF p.244; unit 2798 -->

```text
 typedef struct RK_YNR_Params_V3_Select_s
 {
     int enable;
     float lci;
     float hci;
     float sigma[YNR_V3_ISO_CURVE_POINT_NUM];
     short lumaPoint[YNR_V3_ISO_CURVE_POINT_NUM];
     float lo_lumaPoint[6];
     float lo_ratio[6];
     float hi_lumaPoint[6];
     float hi_ratio[6];
     // low frequency
     float rnr_strength[17];
     int ynr_bft3x3_bypass;
     int ynr_lbft5x5_bypass;
     int ynr_lgft3x3_bypass;
     int ynr_flt1x1_bypass;
     int ynr_sft5x5_bypass;
     float low_bf1;
     float low_bf2;
     float low_thred_adj;
     float low_peak_supress;
     float low_edge_adj_thresh;
     float low_lbf_weight_thresh;
     float low_center_weight;
     float low_dist_adj;
     float low_weight;
     float low_filt1_strength;
     float low_filt2_strength;
     float low_bi_weight;
```

<!-- Source EN PDF p.245; unit 2799 -->

```text
     // high frequency
     float base_filter_weight1;
     float base_filter_weight2;
     float base_filter_weight3;
     float high_thred_adj;
     float high_weight;
     float high_direction_weight[8];
     float hi_min_adj;
     float hi_edge_thed;
     //local gain control
     float ynr_global_gain_alpha;
     float ynr_global_gain;
     float ynr_adjust_thresh;
     float ynr_adjust_scale;
 } RK_YNR_Params_V3_Select_t;
```

<!-- Source EN PDF p.245; unit 2800 -->

Membres

<!-- Source EN PDF p.246; unit 2801 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| activer | Paramètres de débogage | Le module yrn permet l'interrupteur, 1: le module est allumé, 0: le module est éteint. |
| Ici | Données d'étalonnage | Influe sur le facteur d'influence du bruit à basse fréquence. Plus la valeur est grande, plus le bruit est grand et plus la force de dénouement est forte. |
| hci | Données d'étalonnage | Influe sur le facteur d'influence du bruit à haute fréquence. Plus la valeur est grande, plus le bruit est grand et plus la force de dénouement est forte. |
| Sigma | Données d'étalonnage | Courbe de sigma sonore. |
| lumaPoint | Données d'étalonnage | La luminosité de Pixel différente correspond à différents points de courbe SIGMA. Au total, 16 points. |
| rnr_strength | Paramètres de débogage | Au centre de l'image, différentes forces de dénouement sont placées dans la direction du rayon r du cercle. Il est principalement configuré pour le bruit LSC. La plage de valeurs est [0, 16.0], et la valeur par défaut est 1. |
| ynr_bft3x3_bypass | Paramètres de débogage | Fonction de contournement interne du sous-module 0: fonction active 1: dérivation fonctionnelle En général, tous les sous-modules sont activés et ces valeurs sont définies à 0. |
| ynr_lbft5x5_bypass | Paramètres de débogage | Fonction de contournement interne du sous-module 0: fonction active 1: dérivation fonctionnelle En général, tous les sous-modules sont activés et ces valeurs sont définies à 0. |
| ynr_lgft3x3_bypass | Paramètres de débogage | Fonction de contournement interne du sous-module 0: fonction active 1: dérivation fonctionnelle En général, tous les sous-modules sont activés et ces valeurs sont définies à 0. |
| ynr_flt1x1_bypass | Paramètres de débogage | Fonction de contournement interne du sous-module 0: fonction active 1: dérivation fonctionnelle En général, tous les sous-modules sont activés et ces valeurs sont définies à 0. |

<!-- Source EN PDF p.247; unit 2802 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| ynr_sft5x5_bypass | Paramètres de débogage | Fonction de contournement interne du sous-module 0: fonction active 1: dérivation fonctionnelle En général, tous les sous-modules sont activés et ces valeurs sont définies à 0. |
| low_bf1 | Paramètres de débogage | Figure originale 3x3 force de filtrage bilatérale, plus la valeur est grande, plus la dénouement est forte. Plage de valeurs [0.01, 32], valeur par défaut 1. |
| low_bf2 | Paramètres de débogage | La force de filtrage bilatérale 5x5 de la petite image dans le cadre précédent, plus la valeur est grande, plus la dénouement est forte. Plage de valeurs [0.01, 32], valeur par défaut 1. |
| low_thred_adj | Paramètres de débogage | Plus la valeur du seuil mou à basse fréquence est élevée, plus la force de réduction du bruit à basse fréquence est importante. La plage de valeurs est [0, 31], et la valeur par défaut est 0.5. |
| low_peak_supress | Paramètres de débogage | Contrôle la force avec laquelle le bruit isolé est éliminé, plus la valeur est faible, plus la force de dénouement est grande. La plage de valeurs est [0, 1], et la valeur par défaut est 0.5. |
| low_edge_adj_thresh | Paramètres de débogage | Le seuil du facteur de réglage pour la détection des bords de la petite parcelle sert à limiter la valeur maximale qui peut être prise pour le facteur de réglage. Plus la valeur est petite, plus la force de désossage est grande et plus l'image est floue. entier dans la plage [0, 1023], valeur par défaut 7. |
| low_lbf_weight_thresh | Paramètres de débogage | Utilisé pour limiter le poids du filtrage bilatéral 5x5. Plus la valeur est élevée, plus la réduction du bruit à basse fréquence est faible. La plage de valeurs est [0,0, 1,0]. Valeur par défaut 0,25. |
| low_center_weight | Paramètres de débogage | Le poids du point central pendant le filtrage bilatéral 5x5, plus la valeur est faible, plus la réduction du bruit est forte. La plage de valeurs est [0,1], et la valeur par défaut est 0.5. |
| low_dist_adj | Paramètres de débogage | Facteur bilatéral de réglage du poids de distance de filtre. Plus la valeur est faible, plus la dénomination est forte. La plage de valeurs est [0, 1270], et la valeur par défaut est 8.0. |
| low_weight | Paramètres de débogage | Le poids du résultat de dénigrement à basse fréquence, plus la valeur est grande, plus la force de réduction du bruit à basse fréquence est élevée. La plage de valeurs est [0, 1], et la valeur par défaut est 0.5. |

<!-- Source EN PDF p.248; unit 2803 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| low_filt1_strength | Paramètres de débogage | Le poids du noyau filtrant pour le filtrage gaussien du graphique original. La plage de valeurs est [0,1.0], et la valeur par défaut est 0,7. |
| low_filt2_strength | Paramètres de débogage | Les poids des grains de filtration pour le filtrage gaussien des résultats du filtrage bilatéral. La plage de valeurs est [0,1.0], et la valeur par défaut est 0,85. |
| low_bi_weight | Paramètres de débogage | Les premiers poids de filtres bilatéraux utilisés dans le traitement des seuils souples. Plus la valeur est élevée, plus la réduction du bruit est importante. La plage de valeurs est [0, 1], et la valeur par défaut est 0.3. |
| base_filter_weight1 | Paramètres de débogage | Le coefficient du filtre directionnel. En général, il n'y a guère besoin d'ajustement |
| high_thred_adj | Paramètres de débogage | Plus la valeur est élevée, plus l'intensité de la réduction du bruit à haute fréquence est élevée. La plage de valeurs est 0, 31.0 et la valeur par défaut est 1.0 |
| high_weight | Paramètres de débogage | Poids de dénouement haute fréquence, notez que cette valeur représente la proportion des composants à haute fréquence conservés et, plus la valeur est faible, plus la réduction du bruit est forte. La plage de valeurs est 0, 1, et la valeur par défaut est 0.78. |
| high_direction_weight | Paramètres de débogage | Plus la valeur est élevée dans une certaine direction, plus la réduction du bruit est forte dans cette direction. |
| hi_min_adj | Paramètres de débogage | Le rapport de toutes les valeurs de variance moins la plus petite valeur de variance, plus la valeur est grande, plus les bords sont aiguisés. La plage de valeurs est 0,0, 1,0, et la valeur par défaut est 0,9 |
| hi_edge_thed | Paramètres de débogage | Plus le seuil est faible, plus la réduction du bruit à haute fréquence est importante. Un entier dans la plage de 0, 255, avec la valeur par défaut de 100. |
| ynr_global_gain_alpha | Paramètres de débogage | Ynr déniant le mode local et la configuration de force interpolée du mode global. Généralement, la valeur par défaut est utilisée, aucune configuration, et tous utilisent la méthode de gain local. La plage de valeurs est [0.0 1.0], et la valeur par défaut est 0 |
| ynr_global_gain | Paramètres de débogage | Ynr déniant le mode local et la configuration de force interpolée du mode global. Généralement, la valeur par défaut est utilisée, aucune configuration, et tous utilisent la méthode de gain local. La plage de gains est [0,0 64,0]. Valeur par défaut 1. |

<!-- Source EN PDF p.249; unit 2804 -->

| Nom du membre | Type de paramètre | Descriptif |
|---|---|---|
| ynr_adjust_thresh | Paramètres de débogage | Contrôle de la force de Denoise pour le bruit supérieur au seuil ynr_adjust_thresh. Le bruit dans la zone de déplacement est important et le seuil approprié &lt; BR/&gt; est fixé pour augmenter l'intensité de la dénigrement YNR dans la zone de déplacement. Plage de valeurs [0.0, 1.0], valeur par défaut 1. |
| ynr_adjust_scale | Paramètres de débogage | Contrôle de la force de Denoise pour le bruit supérieur au seuil ynr_adjust_thresh. Le bruit dans la zone de déplacement est important et le seuil approprié &lt; BR/&gt; est fixé pour augmenter l'intensité de la dénigrement YNR dans la zone de déplacement. Plage de valeurs [0, 16.0], valeur par défaut 1 |
| lo_lumaPoint / lo_ratio | Paramètres de débogage | Brillance différente de Pixel, réglage fin de la Sigma basse fréquence |
| hi_lumaPoint / hi_ratio | Paramètres de débogage | Brillance différente des pixels, réglage fin de la Sigma haute fréquence |

<!-- Source EN PDF p.249; unit 2805 -->

9.4.4.24  RK_YNR_Fix_V3_t

<!-- Source EN PDF p.249; unit 2806 -->

-Description -Définition de la configuration du registre en mode manuel pour le module de désennui

<!-- Source EN PDF p.249; unit 2807 -->

Définition

<!-- Source EN PDF p.249; unit 2808 -->

```text
 typedef struct RK_YNR_Fix_V3_s {
     // YNR_2700_GLOBAL_CTRL (0x0000)
     uint8_t ynr_rnr_en;
     uint8_t ynr_gate_dis;
     uint8_t ynr_thumb_mix_cur_en;
     uint8_t ynr_global_gain_alpha;
     uint16_t ynr_global_gain;
     uint8_t ynr_flt1x1_bypass_sel;
     uint8_t ynr_sft5x5_bypass;
     uint8_t ynr_flt1x1_bypass;
     uint8_t ynr_lgft3x3_bypass;
     uint8_t ynr_lbft5x5_bypass;
     uint8_t ynr_bft3x3_bypass;
     uint8_t ynr_en;
```

<!-- Source EN PDF p.249; unit 2809 -->

```text
     // YNR_2700_RNR_MAX_R  (0x0004)
     uint8_t ynr_local_gainscale;
     uint16_t ynr_rnr_max_r;
     // YNR_2700_RNR_MAX_R  (0x0008)
     uint16_t ynr_rnr_center_coorv;
     uint16_t ynr_rnr_center_coorh;
     // YNR_2700_RNR_MAX_R  (0x000c)
     uint8_t ynr_localgain_adj;
     uint16_t ynr_localgain_adj_thresh;
     // YNR_2700_LOWNR_CTRL0 (0x0010)
     uint16_t ynr_low_bf_inv[2];
     // YNR_2700_LOWNR_CTRL1  (0x0014)
     uint8_t ynr_low_peak_supress;
     uint16_t ynr_low_thred_adj;
     // YNR_2700_LOWNR_CTRL2 (0x0018)
     uint16_t ynr_low_dist_adj;
     uint16_t ynr_low_edge_adj_thresh;
     // YNR_2700_LOWNR_CTRL3 (0x001c)
     uint8_t ynr_low_bi_weight;
     uint8_t ynr_low_weight;
     uint16_t ynr_low_center_weight;
     // YNR_2700_HIGHNR_CTRL0 (0x0020)
     uint8_t ynr_hi_min_adj;
     uint16_t ynr_high_thred_adj;
     // YNR_2700_HIGHNR_CTRL1  (0x0024)
     uint8_t ynr_high_retain_weight;
     uint8_t ynr_hi_edge_thed;
     // YNR_2700_HIGHNR_BASE_FILTER_WEIGHT  (0x0028)
     uint8_t ynr_base_filter_weight[3];
     // YNR_2700_HIGHNR_BASE_FILTER_WEIGHT  (0x002c)
     uint32_t ynr_frame_full_size;
     uint16_t ynr_lbf_weight_thres;
     // YNR_2700_GAUSS1_COEFF  (0x0030)
     uint16_t ynr_low_gauss1_coeff[3];
     // YNR_2700_GAUSS2_COEFF  (0x0034)
     uint16_t ynr_low_gauss2_coeff[3];
     // YNR_2700_DIRECTION_W_0_3  (0x0038 - 0x003c)
     uint8_t ynr_direction_weight[8];
     // YNR_2700_SGM_DX_0_1 (0x0040 - 0x0060)
     uint16_t ynr_luma_points_x[17];
     // YNR_2700_LSGM_Y_0_1 (0x0070- 0x0090)
     uint16_t ynr_lsgm_y[17];
     // YNR_2700_HSGM_Y_0_1 (0x00a0- 0x00c0)
     uint16_t ynr_hsgm_y[17];
     // YNR_2700_RNR_STRENGTH03 (0x00d0- 0x00e0)
     uint16_t ynr_rnr_strength[17];
 } RK_YNR_Fix_V3_t;
```

<!-- Source EN PDF p.251; unit 2810 -->

Membres

<!-- Source EN PDF p.252; unit 2811 -->

| Nom du membre | Largeur du bit (entier. Décimal) | Descriptif |
|---|---|---|
| ynr_low_bf_inv[0] | 5.9 | Utilisé pour contrôler la force de dénouement, notez la réciprocité de la valeur de cette configuration de registre, donc plus la valeur est petite, plus la force de dénouement est grande. Une valeur de 512 représente 1x la force de dénouement et 256 signifie 2x la force de dénouement. Plage de valeurs:[1, 16383] |
| ynr_low_bf[1] | 5.9 | Pour contrôler l'intensité de dénoyage, notez la réciprocité de la vitesse de valeur configurée pour ce registre, donc plus la valeur est basse, plus l'intensité de dénoyage est grande. Une valeur de 512 représente 1x le dénouement et 256 signifie 2x l'effort de dénouer |
| ynr_low_thred_adj | 5.6 | La force de réglage du seuil mou à basse fréquence, plus la force de réduction du bruit à basse fréquence est élevée. Plage de valeurs:[0, 2047] |
| ynr_low_peak_supress | 1.7 | Contrôle la force avec laquelle de grands bruits isolés sont enlevés, plus la valeur est élevée, plus la force est forte. Plage de valeurs : [0, 128] |
| ynr_low_edge_adj_thresh | 11.0 | Le seuil du facteur de réglage pour la détection des bords de la petite parcelle, qui est utilisé pour limiter la valeur maximale que peut prendre le facteur de réglage. Plage de valeurs:[1, 1024] |
| ynr_low_center_weight | 1.10 | Le poids du point central pendant le filtrage bilatéral 5x5, plus la valeur est faible, plus la réduction du bruit est forte. Plage de valeurs:[1, 1024] |
| sw_ynr_lbf_weight_thres | 10.0 | Le poids utilisé pour limiter la valeur de filtrage bilatéral 5x5, plus la valeur qui rend la réduction du bruit à basse fréquence plus faible. Plage de valeurs: [0, 1023] |
| ynr_low_dist_adj | 7.2 | Facteur de réglage du poids de la distance de filtre bilatérale Fourchette de valeurs :[1, 511] |
| ynr_low_weight | 1.7 | Le poids du résultat de dénigrement à basse fréquence, plus la valeur que plus puissante la réduction du bruit à basse fréquence. Plage de valeurs : [0, 128] |
| ynr_low_gauss1_coeff[3] | 1.8 | La plage de poids du noyau filtrant pour le filtrage gaussien du graphique original est [0,256] |
| ynr_low_gauss2_coeff[3] | 1.8 | Gamme de poids des grains de filtre gaussien pour les résultats de filtrage gaussien du filtrage bilatéral [0, 256] |

<!-- Source EN PDF p.253; unit 2812 -->

| Nom du membre | Largeur du bit (entier. Décimal) | Descriptif |
|---|---|---|
| ynr_low_bi_weight | 1.7 | Le premier poids de filtre bilatéral utilisé dans le traitement des seuils souples, plus la valeur est élevée, plus la réduction du bruit est importante. Plage de valeurs : [0, 128] |
| ynr_base_filter_weight[3] | 1.6 | Le coefficient de la plage de valeurs du filtre directionnel:[0, 64] |
| ynr_high_thred_adj | 5.6 | Plus la valeur est élevée, plus l'intensité de la réduction du bruit à haute fréquence est élevée. Plage de valeurs [0, 2047] |
| ynr_high_retain_weight | 1.7 | Poids de dénouement haute fréquence, notez que cette valeur représente la proportion de la composante haute fréquence qui est retenue, donc plus la valeur est élevée, plus la réduction du bruit est faible. Plage de valeurs [0, 128] |
| ynr_direction_weight[8] | 1.4 | Plus la valeur est élevée dans une certaine direction, plus la réduction du bruit est forte dans cette direction. Plage de valeurs [0,16] |
| ynr_hi_min_adj | 0.6 | Le rapport de toutes les valeurs de variance moins la plus petite valeur de variance, plus la valeur est grande, plus les bords sont aiguisés. Plage de valeurs [6,60] |
| ynr_hi_edge_thed | 10.0 | Plus le seuil est faible, plus la réduction du bruit à haute fréquence est importante. Plage de valeurs [0,023] |
| ynr_rnr_max_r | 14.0 | Il est utilisé pour ajuster la résistance à la réduction du bruit radial et pour stocker la valeur de 1/((rows/2)^2+(cols/2)^2), où les 9 premiers bits sont la mantissa M et les 5 derniers bits sont la plage exponentielle de valeur E [1, 16383] |
| ynr_rnr_strength[17] | 4.4 | Utilisé pour contrôler la force de réduction du bruit radial, il y a un total de 17 points de données, divisés en 16 segments, représentant l'intensité de dénouement du point central de l'image aux quatre coins de l'image. Plage de valeurs [0, 15] |
| ynr_global_gain | 6.4 | Le gain global configuré externement contrôle l'intensité globale de réduction du bruit du YNR, et plus la valeur est élevée, plus la force de réduction du bruit est forte. Plage de valeurs [0,023] |

<!-- Source EN PDF p.254; unit 2813 -->

| Nom du membre | Largeur du bit (entier. Décimal) | Descriptif |
|---|---|---|
| ynr_global_gain_alpha | 1.3 | Contrôle la proportion de la valeur de gain passée par le module gain et la valeur de gain configurée externement, plus grande est la valeur qui utilise le gain global externe. Plage de valeurs [0, 8] |
| ynr_bft3x3_bypass | 1 | Éteignez le filtrage bilatéral 3x3 lorsque défini à 1 Plage de valeurs 0 ou 1 |
| ynr_lbft5x5_bypass | 1 | Éteignez le filtrage bilatéral 5x5 lorsque défini à 1 Plage de valeurs 0 ou 1 |
| ynr_lgft3x3_bypass | 1 | Quand 1, éteignez le filtre gaussien 3x3 |
| ynr_flt1x1_bypass | 1 | Lorsque 1, éteignez la plage de valeurs de traitement de seuil souple basse fréquence 0 ou 1 |
| ynr_sft5x5_bypass | 1 | Éteignez l'annulation de bruit haute fréquence de 1x5 lorsqu'il est de 5 valeurs de la plage 0 ou 1 |

<!-- Source EN PDF p.254; unit 2814 -->

9.4.4.25  rk_aiq_ynr_strength_v3_t

<!-- Source EN PDF p.254; unit 2815 -->

-Description -Définition de la structure de configuration d'intensité de dénomination du module de dénomination

<!-- Source EN PDF p.254; unit 2816 -->

Définition

<!-- Source EN PDF p.254; unit 2817 -->

```text
 typedef struct rk_aiq_ynr_strength_v3_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
     bool strength_enable;
 } rk_aiq_ynr_strength_v3_t;
```

<!-- Source EN PDF p.254; unit 2818 -->

Membre

<!-- Source EN PDF p.254; unit 2819 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| Pourcentage | Intensité dénaturée, la plage de valeurs est de 0,0-1,0. |

<!-- Source EN PDF p.254; unit 2820 -->

9.4.4.26  rk_aiq_cnr_attrib_v2_t

<!-- Source EN PDF p.254; unit 2821 -->

-Description -Définition des paramètres du module de désossage

<!-- Source EN PDF p.254; unit 2822 -->

Définition

<!-- Source EN PDF p.255; unit 2823 -->

```text
 typedef struct rk_aiq_cnr_attrib_v2_s {
     rk_aiq_uapi_sync_t sync;
     AcnrV2_OPMode_t eMode;
     Acnr_Auto_Attr_V2_t stAuto;
     Acnr_Manual_Attr_V2_t stManual;
 } rk_aiq_cnr_attrib_v2_t;
```

<!-- Source EN PDF p.255; unit 2824 -->

Membre

<!-- Source EN PDF p.255; unit 2825 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| eMode | Mode module de dénising du CNR |
| stAuto | Paramètres de mode automatique du module de dénising CNR |
| stManual | Paramètres manuels du module de dénisage du CNR |

<!-- Source EN PDF p.255; unit 2826 -->

9.4.4.27  AcnrV2_OPMode_t

<!-- Source EN PDF p.255; unit 2827 -->

-Description -Définition des propriétés du mode du module de dénouement

<!-- Source EN PDF p.255; unit 2828 -->

Définition

<!-- Source EN PDF p.255; unit 2829 -->

```text
 typedef enum AcnrV2_OPMode_e {
     ACNRV2_OP_MODE_INVALID           = 0,
     ACNRV2_OP_MODE_AUTO              = 1,
     ACNRV2_OP_MODE_MANUAL            = 2,
     ACNRV2_OP_MODE_REG_MANUAL        = 3,
     ACNRV2_OP_MODE_MAX
 } AcnrV2_OPMode_t;
```

<!-- Source EN PDF p.255; unit 2830 -->

Membre

<!-- Source EN PDF p.255; unit 2831 -->

| Nom du membre | Descriptif |
|---|---|
| ACNRV2_OP_MODE_INVALID | Mode invalid du module de désonisation du domaine UV CNR |
| ACNRV2_OP_MODE_AUTO | Domaine UV CNR mode module de désonisation automatique |
| ACNRV2_OP_MODE_MANUAL | Paramètres d'algorithme du domaine UV pour le mode manuel du module de désondation CNR |
| ACNRV2_OP_MODE_REG_MANUAL | Paramètres du registre de domaine UV pour le mode manuel du module de désonorisation CNR |
| ACNRV2_OP_MODE_MAX | Le mode module de dénigrement CNR de domaine UV est un mode invalide |

<!-- Source EN PDF p.256; unit 2832 -->

9.4.4.28  Acnr_Auto_Attr_V2_t

<!-- Source EN PDF p.256; unit 2833 -->

-Description -Définition des propriétés automatiques du module de désossage

<!-- Source EN PDF p.256; unit 2834 -->

Définition

<!-- Source EN PDF p.256; unit 2835 -->

```text
 typedef struct Acnr_Auto_Attr_V2_s
 {
     all ISO params and select param
 RK_CNR_Params_V2_t stParams;
     RK_CNR_Params_V2_Select_t stSelect;
 } Acnr_Auto_Attr_V2_t;
```

<!-- Source EN PDF p.256; unit 2836 -->

Membre

<!-- Source EN PDF p.256; unit 2837 -->

| Nom du membre | Descriptif |
|---|---|
| stParams | Chaque ISO du module CNR correspond au paramètre d'attribut algorithme |
| stSelect | Le module CNR calcule le paramètre attribut |

<!-- Source EN PDF p.256; unit 2838 -->

9.4.4.29  Acnr_Manual_Attr_V2_t

<!-- Source EN PDF p.256; unit 2839 -->

-Description -Définition des propriétés manuelles pour le module de désossage

<!-- Source EN PDF p.256; unit 2840 -->

Définition

<!-- Source EN PDF p.256; unit 2841 -->

```text
 typedef struct Acnr_Manual_Attr_V2_s
 {
     RK_CNR_Params_V2_Select_t stSelect;
 RK_CNR_Fix_V2_t stFix;
 } Acnr_Manual_Attr_V2_t;
```

<!-- Source EN PDF p.256; unit 2842 -->

Membre

<!-- Source EN PDF p.256; unit 2843 -->

| Nom du membre | Descriptif |
|---|---|
| stSelect | Valeurs des paramètres de l'algorithme |
| stSelect | Valeur de l'enregistrement |

<!-- Source EN PDF p.257; unit 2844 -->

9.4.4.30  RK_CNR_Params_V2_t

<!-- Source EN PDF p.257; unit 2845 -->

-Description -Définition du mode automatique du module de désennuagement et des paramètres correspondants de l'attribut ISO

<!-- Source EN PDF p.257; unit 2846 -->

Définition

<!-- Source EN PDF p.257; unit 2847 -->

```text
 typedef struct RK_CNR_Params_V2_s
 {
     int enable;
     float iso[RK_CNR_V2_MAX_ISO_NUM];
     int hf_bypass[RK_CNR_V2_MAX_ISO_NUM];
     int lf_bypass[RK_CNR_V2_MAX_ISO_NUM];
     // gain
     float global_gain[RK_CNR_V2_MAX_ISO_NUM];
     float global_gain_alpha[RK_CNR_V2_MAX_ISO_NUM];
     float local_gain_scale[RK_CNR_V2_MAX_ISO_NUM];
     // strength adj by gain
     int gain_adj_strength_ratio[RK_CNR_V2_MAX_ISO_NUM]
 [RKCNR_V2_SGM_ADJ_TABLE_LEN];
     //
     float color_sat_adj[RK_CNR_V2_MAX_ISO_NUM];
     float color_sat_adj_alpha[RK_CNR_V2_MAX_ISO_NUM];
     // step1
     // median filter
     float hf_spikes_reducion_strength[RK_CNR_V2_MAX_ISO_NUM];
     // bilateral filter
     float hf_denoise_strength[RK_CNR_V2_MAX_ISO_NUM];
     float hf_color_sat[RK_CNR_V2_MAX_ISO_NUM];
     float hf_denoise_alpha[RK_CNR_V2_MAX_ISO_NUM];
     int  hf_bf_wgt_clip[RK_CNR_V2_MAX_ISO_NUM];
```

<!-- Source EN PDF p.257; unit 2848 -->

```text
     // step2
     // median filter
     float thumb_spikes_reducion_strength[RK_CNR_V2_MAX_ISO_NUM];
     // bilateral filter
     float thumb_denoise_strength[RK_CNR_V2_MAX_ISO_NUM];
     float thumb_color_sat[RK_CNR_V2_MAX_ISO_NUM];
     // step3
     // bilateral filter
     float lf_denoise_strength[RK_CNR_V2_MAX_ISO_NUM];
     float lf_color_sat[RK_CNR_V2_MAX_ISO_NUM];
     float lf_denoise_alpha[RK_CNR_V2_MAX_ISO_NUM];
     // bilateral filter kernels
     float kernel_5x5[5];
 } RK_CNR_Params_V2_t;
```

<!-- Source EN PDF p.258; unit 2849 -->

Membre

<!-- Source EN PDF p.259; unit 2850 -->

| Nom du paramètre | Type de paramètre | Description du paramètre |
|---|---|---|
| Activer | Paramètres de débogage | Le commutateur du module est activé. 1: Le module est allumé, 0: Le module est fermé. |
| iso | Paramètres de débogage | Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge. |
| hf_bypass | Paramètres de débogage | Paramétrage de réduction du bruit à haute fréquence. 0: Pas de contournement, 1: contournement. |
| lf_bypass | Paramètres de débogage | Brouillage de réduction du bruit à basse fréquence.0:Pas de contournement, 1:parpasse. |
| global_gain | Paramètres de débogage | La configuration de résistance d'interpolation en mode local et en mode global est dénouée par le CNR. En général, la valeur par défaut est utilisée et la méthode de gain local est utilisée sans configuration. La plage de valeurs est de 0,0 à 64.0, et la valeur par défaut est 1. |
| global_gain_alpha | Paramètres de débogage | La configuration de résistance d'interpolation en mode local et en mode global est dénouée par le CNR. En général, la valeur par défaut est utilisée et la méthode de gain local est utilisée sans configuration. La plage de valeurs est de 0.0 1.0, et la valeur par défaut est 0. |
| global_gain_scale | Paramètres de débogage | Pour amplifier la force de dénuisage du CNR, la valeur par défaut est généralement utilisée et il n'est pas facile de l'ajuster. La plage de valeurs est de 0, 128, et la valeur par défaut est 1. |
| gain_adj_strength_ratio | Paramètres de débogage | Régler l'intensité du filtre en fonction de la valeur de gain locale. Plus la valeur est faible, plus le bruit est fort. La plage de valeurs est [1, 255], la valeur par défaut est 255. |
| color_sat_adj | Paramètres de débogage | Le rapport UV du filtrage bilatéral basé sur l'ajustement du gradient, 1~255. Plus la valeur est petite, plus la suppression de bruit de couleur est bonne. Valeurs valides : [1, 255]. La valeur par défaut est 40. |
| color_sat_adj_alpha | Paramètres de débogage | color_sat_adj Rapport ajusté. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est 0, 1.0. La valeur par défaut est 0,8. |
| hf_spikes_reducion_strength | Paramètres de débogage | Intensité médiane du filtre à haute fréquence. Plus la valeur est élevée, plus le filtrage médian est fort. La plage de valeurs est 0, 1.0. La valeur par défaut est 0.5. |

<!-- Source EN PDF p.260; unit 2851 -->

| Nom du paramètre | Type de paramètre | Description du paramètre |
|---|---|---|
| hf_denoise_strength | Paramètres de débogage | Intensité du filtre bilatéral à haute fréquence. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est [1, 1023]. La valeur par défaut est 10. |
| hf_color_sat | Paramètres de débogage | Facteur d'échelle UV pour le filtrage bilatéral à haute fréquence. Plus la valeur est basse, plus la saturation de couleur diminue. La plage de valeurs est 0,0, 7,9. La valeur par défaut est 1.5. |
| hf_denoise_alpha | Paramètres de débogage | Le poids du point central du filtre bilatéral à haute fréquence. Valeurs valides : 0,0, 1,0. La valeur par défaut est 0. |
| hf_bf_wgt_clip | Paramètres de débogage | Dénuement minimum à haute fréquence. Plus la valeur est élevée, plus la dénomination est forte. La plage de valeurs est 0, 255. La valeur par défaut est 0. |
| thumb_spikes_reducion_strength | Paramètres de débogage | Intensité médiane du filtre à vignettes. Plus la valeur est élevée, plus le filtrage médian est fort. Valeurs valides : 0,0, 1,0. La valeur par défaut est 0.5. |
| thumb_denoise_strength | Paramètres de débogage | Intensité du filtre bilatéral de la vignette. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est [1, 1023]. La valeur par défaut est 8. |
| thumb_color_sat | Paramètres de débogage | Le facteur d'échelle UV du filtrage double face de vignette, plus la saturation en couleur diminue. La plage de valeurs est 0,0, 7,9. La valeur par défaut est 4. |
| lf_denoise_strength | Paramètres de débogage | Intensité de filtrage bilatérale basse fréquence. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est [1, 1023]. La valeur par défaut est 8. |
| lf_color_sat | Paramètres de débogage | Le rapport UV du filtrage bilatéral à basse fréquence est dû à. Plus la valeur est basse, plus la saturation de couleur diminue. La plage de valeurs est 0,0, 7,9. La valeur par défaut est 4. |
| lf_denoise_alpha | Paramètres de débogage | Le poids du point central du filtre bilatéral à basse fréquence. Valeurs valides : 0,0, 1,0. La valeur par défaut est 0.5. |
| kernel_5x5 | Paramètres de débogage | 5x5 noyau de filtre bilatéral. |

<!-- Source EN PDF p.261; unit 2852 -->

9.4.4.31  RK_CNR_Params_V2_Select_t

<!-- Source EN PDF p.261; unit 2853 -->

-Description -Définition des propriétés de l'algorithme en mode manuel du module de désossage

<!-- Source EN PDF p.261; unit 2854 -->

Définition

<!-- Source EN PDF p.261; unit 2855 -->

```text
 typedef struct RK_CNR_Params_V2_Select_s
 {
     int enable;
     // bypass
     int hf_bypass;
     int lf_bypass;
     // gain
     // gain
     float global_gain;
     float global_gain_alpha;
     float local_gain_scale;
     // strength adj by gain
     int gain_adj_strength_ratio[RKCNR_V2_SGM_ADJ_TABLE_LEN];
     //
     float color_sat_adj;
     float color_sat_adj_alpha;
     // step1
     // median filter
     float hf_spikes_reducion_strength;
     // bilateral filter
     float hf_denoise_strength;
     float hf_color_sat;
     float hf_denoise_alpha;
     int hf_bf_wgt_clip;
     // step2
     // median filter
     float thumb_spikes_reducion_strength;
     // bilateral filter
     float thumb_denoise_strength;
     float thumb_color_sat;
     // step3
     // bilateral filter
     float lf_denoise_strength;
     float lf_color_sat;
     float lf_denoise_alpha;
     // bilateral filter kernels
     float kernel_5x5[5];
 } RK_CNR_Params_V2_Select_t;
```

<!-- Source EN PDF p.262; unit 2856 -->

Membre

<!-- Source EN PDF p.263; unit 2857 -->

| Nom du paramètre | Type de paramètre | Description du paramètre |
|---|---|---|
| Activer | Paramètres de débogage | Le commutateur du module est activé. 1: Le module est allumé, 0: Le module est fermé. |
| iso | Paramètres de débogage | Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge. |
| hf_bypass | Paramètres de débogage | Paramétrage de réduction du bruit à haute fréquence. 0: Pas de contournement, 1: contournement. |
| lf_bypass | Paramètres de débogage | Brouillage de réduction du bruit à basse fréquence.0:Pas de contournement, 1:parpasse. |
| global_gain | Paramètres de débogage | La configuration de résistance d'interpolation en mode local et en mode global est dénouée par le CNR. En général, la valeur par défaut est utilisée et la méthode de gain local est utilisée sans configuration. La plage de valeurs est de 0,0 à 64.0, et la valeur par défaut est 1. |
| global_gain_alpha | Paramètres de débogage | La configuration de résistance d'interpolation en mode local et en mode global est dénouée par le CNR. En général, la valeur par défaut est utilisée et la méthode de gain local est utilisée sans configuration. La plage de valeurs est de 0.0 1.0, et la valeur par défaut est 0. |
| global_gain_scale | Paramètres de débogage | Pour amplifier la force de dénuisage du CNR, la valeur par défaut est généralement utilisée et il n'est pas facile de l'ajuster. La plage de valeurs est de 0, 128, et la valeur par défaut est 1. |
| gain_adj_strength_ratio | Paramètres de débogage | Régler l'intensité du filtre en fonction de la valeur de gain locale. Plus la valeur est faible, plus le bruit est fort. La plage de valeurs est [1, 255], la valeur par défaut est 255. |
| color_sat_adj | Paramètres de débogage | Le rapport UV du filtrage bilatéral basé sur l'ajustement du gradient, 1~255. Plus la valeur est petite, plus la suppression de bruit de couleur est bonne. Valeurs valides : [1, 255]. La valeur par défaut est 40. |
| color_sat_adj_alpha | Paramètres de débogage | color_sat_adj Rapport ajusté. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est 0, 1.0. La valeur par défaut est 0,8. |
| hf_spikes_reducion_strength | Paramètres de débogage | Intensité médiane du filtre à haute fréquence. Plus la valeur est élevée, plus le filtrage médian est fort. La plage de valeurs est 0, 1.0. La valeur par défaut est 0.5. |

<!-- Source EN PDF p.264; unit 2858 -->

| Nom du paramètre | Type de paramètre | Description du paramètre |
|---|---|---|
| hf_denoise_strength | Paramètres de débogage | Intensité du filtre bilatéral à haute fréquence. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est [1, 1023]. La valeur par défaut est 10. |
| hf_color_sat | Paramètres de débogage | Facteur d'échelle UV pour le filtrage bilatéral à haute fréquence. Plus la valeur est basse, plus la saturation de couleur diminue. La plage de valeurs est 0,0, 7,9. La valeur par défaut est 1.5. |
| hf_denoise_alpha | Paramètres de débogage | Le poids du point central du filtre bilatéral à haute fréquence. Valeurs valides : 0,0, 1,0. La valeur par défaut est 0. |
| hf_bf_wgt_clip | Paramètres de débogage | Dénuement minimum à haute fréquence. Plus la valeur est élevée, plus la dénomination est forte. La plage de valeurs est 0, 255. La valeur par défaut est 0. |
| thumb_spikes_reducion_strength | Paramètres de débogage | Intensité médiane du filtre à vignettes. Plus la valeur est élevée, plus le filtrage médian est fort. Valeurs valides : 0,0, 1,0. La valeur par défaut est 0.5. |
| thumb_denoise_strength | Paramètres de débogage | Intensité du filtre bilatéral de la vignette. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est [1, 1023]. La valeur par défaut est 8. |
| thumb_color_sat | Paramètres de débogage | Le facteur d'échelle UV du filtrage double face de vignette, plus la saturation en couleur diminue. La plage de valeurs est 0,0, 7,9. La valeur par défaut est 4. |
| lf_denoise_strength | Paramètres de débogage | Intensité de filtrage bilatérale basse fréquence. Plus la valeur est élevée, plus la suppression du bruit de couleur est bonne. La plage de valeurs est [1, 1023]. La valeur par défaut est 8. |
| lf_color_sat | Paramètres de débogage | Le rapport UV du filtrage bilatéral à basse fréquence est dû à. Plus la valeur est basse, plus la saturation de couleur diminue. La plage de valeurs est 0,0, 7,9. La valeur par défaut est 4. |
| lf_denoise_alpha | Paramètres de débogage | Le poids du point central du filtre bilatéral à basse fréquence. Valeurs valides : 0,0, 1,0. La valeur par défaut est 0.5. |
| kernel_5x5 | Paramètres de débogage | 5x5 noyau de filtre bilatéral. |

<!-- Source EN PDF p.265; unit 2859 -->

9.4.4.32  RK_CNR_Fix_V2_t

<!-- Source EN PDF p.265; unit 2860 -->

-Description -Définition de la configuration du registre en mode manuel pour le module de désennui

<!-- Source EN PDF p.265; unit 2861 -->

Définition

<!-- Source EN PDF p.265; unit 2862 -->

```text
 typedef struct RK_CNR_Fix_V2_s {
     //ISP_CNR_2800_CTRL
     uint8_t cnr_thumb_mix_cur_en;
     uint8_t cnr_lq_bila_bypass;
     uint8_t cnr_hq_bila_bypass;
     uint8_t cnr_exgain_bypass;
     uint8_t cnr_en_i;
     // ISP_CNR_2800_EXGAIN
     uint8_t cnr_global_gain_alpha;
     uint16_t cnr_global_gain;
     // ISP_CNR_2800_GAIN_PARA
     uint8_t cnr_gain_iso;
     uint8_t cnr_gain_offset;
     uint8_t cnr_gain_1sigma;
     // ISP_CNR_2800_GAIN_UV_PARA
     uint8_t cnr_gain_uvgain1;
     uint8_t cnr_gain_uvgain0;
     // ISP_CNR_2800_LMED3
     uint8_t cnr_lmed3_alpha;
     // ISP_CNR_2800_LBF5_GAIN
     uint8_t cnr_lbf5_gain_y;
     uint8_t cnr_lbf5_gain_c;
     // ISP_CNR_2800_LBF5_WEITD0_4
     uint8_t cnr_lbf5_weit_d[5];
     // ISP_CNR_2800_HMED3
     uint8_t cnr_hmed3_alpha;
     // ISP_CNR_2800_HBF5
     uint8_t cnr_hbf5_weit_src;
     uint8_t cnr_hbf5_min_wgt;
     uint16_t cnr_hbf5_sigma;
     // ISP_CNR_2800_LBF3
     uint8_t cnr_lbf5_weit_src;
     uint16_t cnr_lbf3_sigma;
     //ISP_CNR_2800_SIGMA0-SIGMA3
     uint8_t cnr_sigma_y[13];
 } RK_CNR_Fix_V2_t;
```

<!-- Source EN PDF p.266; unit 2863 -->

Membres

<!-- Source EN PDF p.267; unit 2864 -->

| Nom du paramètre | Description du paramètre |
|---|---|
| cnr_thumb_mix_cur_en | La vignette du cadre courant est mélangée avec le signal d'activation de l'image précédente : 1'b1 : mix activé 1'b0:mix est désactivé C'est les registres d'affichage qui sont lus en arrière. |
| cnr_lq_bila_bypass | Paramètre bilatéral 3x3 basse fréquence active le signal 1'b1 : le contournement est activé, out_data égal à in_data dans ce filtre 3x3. 1'b0: Le contournement est désactivé. C'est les registres d'affichage qui sont lus en arrière. |
| cnr_hq_bila_bypass | Signal de contournement bilatéral 5x5 haute fréquence : le contournement est activé, out_data égal à in_data dans ce filtre 5x5. 0: Le contournement est désactivé. C'est les registres d'affichage qui sont lus en arrière. |
| cnr_exgain_bypass | sw_cnr_exgain_bypass Paramètre de gain externe activé signal 1: Le contournement est activé, et la valeur de gain externe est fixée à sw_cnr_egain_mux 0: le contournement est désactivé, et le gain externe est utilisé. La version actuelle ne supporte pas le contournement de la désactivation. C'est les registres d'affichage qui sont lus en arrière. |
| cnr_en_i | Module CNR active le signal 1: activé; 0: désactivé |
| cnr_global_gain | La configuration de résistance d'interpolation en mode local et en mode global est dénouée par le CNR. En général, la valeur par défaut est utilisée et la méthode de gain local est utilisée sans configuration. La plage de valeurs est de 0,0 à 64.0, et la valeur par défaut est 1. |
| cnr_global_gain_alpha | La configuration de résistance d'interpolation en mode local et en mode global est dénouée par le CNR. En général, la valeur par défaut est utilisée et la méthode de gain local est utilisée sans configuration. La plage de valeurs est de 0.0 1.0, et la valeur par défaut est 0. |
| cnr_gain_iso | Amplifiez le gain externe, la plage est de 0 ~ 128 |
| cnr_gain_offset | Le gain offset du filtre passe-bas dans l'étalonnage du gain, dans la gamme de 0~16 |
| cnr_gain_1sigma | Amplifier les données de sortie du filtre passe-haut dans l'étalonnage des gains |
| cnr_gain_uvgain1 | paramètre uvgain 1 |
| cnr_gain_uvgain0 | paramètre uvgain 0 |
| cnr_lmed3_alpha | Poids de in_data dans le filtre médian à basse fréquence, allant de 0 ~ 16 |
| cnr_lbf5_gain_y; | Gain en Y du filtre bilatéral lbf5x5 |
| cnr_lbf5_gain_c; | Gain UV du filtre bilatéral lbf5x5 |
| cnr_lbf5_weit_d[0] | Le poids spatial de pix12, la plage est de 1~128 |

<!-- Source EN PDF p.268; unit 2865 -->

| Nom du paramètre | Description du paramètre |
|---|---|
| cnr_lbf5_weit_d[1] | Le poids spatial de pix7,11,13,17, la plage est 0~128 |
| cnr_lbf5_weit_d[2] | Le poids spatial de pix6,8,16,18, la plage est de 0~128 |
| cnr_lbf5_weit_d[3] | Poids spatial de la distance 4 ou 5, plage 0~128 |
| cnr_lbf5_weit_d[4] | poids spatial, plage 0~128 |
| cnr_hmed3_alpha | Poids de in_data dans le filtre médian haute fréquence, allant de 0 ~ 16 |
| cnr_hbf5_weit_src | Le poids de in_data de hbf5x5 varie de 0 ~ 128 |
| cnr_hbf5_min_wgt | hbf5x5 weit_r limite inférieure |
| cnr_hbf5_sigma | Valeur de Sigma de hbf5x5 |
| cnr_lbf5_weit_src | Le poids de in_data de lbf3x3 varie de 0 ~ 128 |
| cnr_lbf3_sigma | Valeur sigma de lbf3x3 |

<!-- Source EN PDF p.268; unit 2866 -->

9.4.4.33  rk_aiq_cnr_strength_v2_t

<!-- Source EN PDF p.268; unit 2867 -->

-Description -Définition de la structure de configuration d'intensité de dénomination du module de dénomination

<!-- Source EN PDF p.268; unit 2868 -->

Définition

<!-- Source EN PDF p.268; unit 2869 -->

```text
 typedef struct rk_aiq_cnr_strength_v2_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_cnr_strength_v2_t;
```

<!-- Source EN PDF p.268; unit 2870 -->

Membre

<!-- Source EN PDF p.268; unit 2871 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| Pourcentage | Intensité dénaturée, la plage de valeurs est de 0,0-1,0. |

<!-- Source EN PDF p.268; unit 2872 -->

### 9.5 BLC {#95---blc}

<!-- Source EN PDF p.268; unit 2873 -->

#### 9.5.1 Description de la caractéristique {#951--description-of-the-feature}

<!-- Source EN PDF p.268; unit 2874 -->

#### 9.5.2 Référence API de niveau fonctionnel {#952--functional-level-api-reference}

<!-- Source EN PDF p.268; unit 2875 -->

9.5.2.1  rk_aiq_user_api2_ablc_SetAttrib

<!-- Source EN PDF p.269; unit 2876 -->

-Description -Déterminez la propriété du paramètre blc

<!-- Source EN PDF p.269; unit 2877 -->

-Grammar

<!-- Source EN PDF p.269; unit 2878 -->

```text
 XCamReturn
 rk_aiq_user_api2_ablc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_blc_attrib_t *attr);
```

<!-- Source EN PDF p.269; unit 2879 -->

-Paramètres

<!-- Source EN PDF p.269; unit 2880 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | attribut paramètre blc | Entrée |

<!-- Source EN PDF p.269; unit 2881 -->

Valeur de retour

<!-- Source EN PDF p.269; unit 2882 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.269; unit 2883 -->

[Exigences]

<!-- Source EN PDF p.269; unit 2884 -->

Fichiers en-tête: rk_aiq_user_api2_ablc.h, RkAiqHandleInt.h, rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.269; unit 2885 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.269; unit 2886 -->

9.5.2.2  rk_aiq_user_api2_ablc_GetAttrib

<!-- Source EN PDF p.269; unit 2887 -->

-Description Obtenir les propriétés des paramètres BLC

<!-- Source EN PDF p.269; unit 2888 -->

-Grammar

<!-- Source EN PDF p.269; unit 2889 -->

```text
 XCamReturn
 rk_aiq_user_api2_ablc_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_blc_attrib_t *attr);
```

<!-- Source EN PDF p.269; unit 2890 -->

-Paramètres

<!-- Source EN PDF p.269; unit 2891 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | attribut paramètre blc | Entrée |

<!-- Source EN PDF p.270; unit 2892 -->

Valeur de retour

<!-- Source EN PDF p.270; unit 2893 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.270; unit 2894 -->

[Exigences]

<!-- Source EN PDF p.270; unit 2895 -->

Fichiers en-tête: rk_aiq_user_api2_ablc.h, RkAiqHandleInt.h, rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.270; unit 2896 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.270; unit 2897 -->

#### 9.5.3 Types de données API au niveau du module {#953--module-level-api-data-types}

<!-- Source EN PDF p.270; unit 2898 -->

9.5.3.1  rk_aiq_blc_attrib_t

<!-- Source EN PDF p.270; unit 2899 -->

-Description - Paramètres du module BLC

<!-- Source EN PDF p.270; unit 2900 -->

Définition

<!-- Source EN PDF p.270; unit 2901 -->

```text
 typedef struct rk_aiq_blc_attrib_s {
     rk_aiq_uapi_sync_t sync;
     AblcOPMode_t eMode;
     AblcParams_t stBlc0Auto;
     AblcParams_t stBlc1Auto;
     AblcManualAttr_t stBlc0Manual;
     AblcManualAttr_t stBlc1Manual;
 } rk_aiq_blc_attrib_t;
```

<!-- Source EN PDF p.270; unit 2902 -->

Membre

<!-- Source EN PDF p.270; unit 2903 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| eMode | Mode module BLC |
| stBlc0Auto | paramètre de mode automatique blc0 |
| stBlc0Manual | paramètre mode manuel blc0 |
| stBlc1Auto | blc1 Paramètre de mode automatique |
| stBlc1Manual | paramètre mode manuel blc1 |

<!-- Source EN PDF p.271; unit 2904 -->

9.5.3.2  AblcOPMode_t

<!-- Source EN PDF p.271; unit 2905 -->

-Description -Définition des propriétés du mode du module de dénouement

<!-- Source EN PDF p.271; unit 2906 -->

Définition

<!-- Source EN PDF p.271; unit 2907 -->

```text
 typedef enum AblcOPMode_e {
     ABLC_OP_MODE_OFF         = 0,
     ABLC_OP_MODE_AUTO             = 1,
     ABLC_OP_MODE_MANUAL           = 2,
     ABLC_OP_MODE_MAX
 } AblcOPMode_t;
```

<!-- Source EN PDF p.271; unit 2908 -->

Membre

<!-- Source EN PDF p.271; unit 2909 -->

| Nom du membre | Descriptif |
|---|---|
| ABLC_OP_MODE_OFF | Mode du module BLC non valide |
| ABLC_OP_MODE_AUTO | Mode automatique du module BLC |
| ABLC_OP_MODE_MANUAL | Paramètres d'algorithme pour le mode manuel du module BLC |
| ABLC_OP_MODE_MAX | Mode module BLC maximum, qui est un mode invalide |

<!-- Source EN PDF p.271; unit 2910 -->

9.5.3.3  AblcParams_t

<!-- Source EN PDF p.271; unit 2911 -->

-Description - Paramètres de mode automatique du module BLC

<!-- Source EN PDF p.271; unit 2912 -->

Définition

<!-- Source EN PDF p.271; unit 2913 -->

```text
 typedef struct AblcParams_s {
     bool enable;
     int len;
     float* iso;
     float* blc_r;
     float* blc_gr;
     float* blc_gb;
     float* blc_b;
 } AblcParams_t;
```

<!-- Source EN PDF p.271; unit 2914 -->

Membre

<!-- Source EN PDF p.272; unit 2915 -->

| Nom du membre | Descriptif |
|---|---|
| activer | Module activer le commutateur 1: activer; 0: handicap; |
| len | iso correspond à la longueur du tableau |
| iso | Notation ISO |
| blc_r | Correspondance ISO différente, valeur BLC. Pointeur de l'image |
| blc_gr | Correspondance ISO différente, valeur BLC. Pointeur de l'image |
| blc_gb | Correspondance ISO différente, valeur BLC. Pointeur de l'image |
| blc_b | Correspondance ISO différente, valeur BLC. Pointeur de l'image |

<!-- Source EN PDF p.272; unit 2916 -->

9.5.3.4  AblcManualAttr_t

<!-- Source EN PDF p.272; unit 2917 -->

-Description - Paramètres de mode manuel du module BLC

<!-- Source EN PDF p.272; unit 2918 -->

Définition

<!-- Source EN PDF p.272; unit 2919 -->

```text
 typedef struct AblcSelect_s {
     bool enable;
     short int blc_r;
     short int blc_gr;
     short int blc_gb;
     short int blc_b;
 } AblcSelect_t;
 typedef AblcSelect_t AblcManualAttr_t;
```

<!-- Source EN PDF p.272; unit 2920 -->

Membre

<!-- Source EN PDF p.272; unit 2921 -->

| Nom du membre | Descriptif |
|---|---|
| activer | Module activer le commutateur 1: activer; 0: handicap; |
| blc_r | Propriétés du canal du module R de BLC |
| blc_gr | blc module gr propriétés du canal |
| blc_gb | Propriétés du canal BLC module GB |
| blc_b | Propriétés du canal du module BLC |

<!-- Source EN PDF p.273; unit 2922 -->

### 9.6 Dehaze & Enhance {#96---dehazeenhance}

<!-- Source EN PDF p.273; unit 2923 -->

#### 9.6.1 Description de la caractéristique {#961--description-of-the-feature}

<!-- Source EN PDF p.273; unit 2924 -->

Dehaze &amp; Enhanced contient 2 modes:

<!-- Source EN PDF p.273; unit 2925 -->

Le Dehaze est amélioré par un changement dynamique du contraste et de la luminosité de l'image.

<!-- Source EN PDF p.273; unit 2926 -->

Améliorer le contraste des zones locales de l'image.

<!-- Source EN PDF p.273; unit 2927 -->

Dehaze et Enhanced sont mutuellement exclusifs.

<!-- Source EN PDF p.273; unit 2928 -->

#### 9.6.2 Référence API de niveau fonctionnel {#962--functional-level-api-reference}

<!-- Source EN PDF p.273; unit 2929 -->

9.6.2.1  rk_aiq_uapi2_setDehazeModuleEnable

<!-- Source EN PDF p.273; unit 2930 -->

Description

<!-- Source EN PDF p.273; unit 2931 -->

Réglez le commutateur de module de haze pour contrôler stAuto.DehazeTuningPara.Enable ou stManual.Enable (automatiquement modifié selon le mode api actuel).

<!-- Source EN PDF p.273; unit 2932 -->

-Grammar

<!-- Source EN PDF p.273; unit 2933 -->

```text
 XCamReturn rk_aiq_uapi2_setDehazeModuleEnable(const rk_aiq_sys_ctx_t* ctx, bool
 on);
```

<!-- Source EN PDF p.273; unit 2934 -->

Paramètre

<!-- Source EN PDF p.273; unit 2935 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Fonction de commutation. | Entrée |

<!-- Source EN PDF p.273; unit 2936 -->

Valeur de retour

<!-- Source EN PDF p.273; unit 2937 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le tableau de code d'erreur pour plus de détails |

<!-- Source EN PDF p.273; unit 2938 -->

-Démandé

<!-- Source EN PDF p.273; unit 2939 -->

Fichiers en-tête :rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.273; unit 2940 -->

Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.274; unit 2941 -->

9.6.2.2  rk_aiq_uapi2_setDehazeEnable

<!-- Source EN PDF p.274; unit 2942 -->

Description

<!-- Source EN PDF p.274; unit 2943 -->

Réglez le commutateur de fonction Dehaze pour contrôler stAuto.DehazeTuningPara.dehaze_setting.en ou stManual.dehaze_setting.en (automatiquement modifié selon le mode API actuel).

<!-- Source EN PDF p.274; unit 2944 -->

-Grammar

<!-- Source EN PDF p.274; unit 2945 -->

```text
 XCamReturn rk_aiq_uapi2_setDehazeEnable(const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.274; unit 2946 -->

Paramètre

<!-- Source EN PDF p.274; unit 2947 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Fonction de commutation. | Entrée |

<!-- Source EN PDF p.274; unit 2948 -->

Valeur de retour

<!-- Source EN PDF p.274; unit 2949 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | réussir |
| Non-0 | Échec, voir le tableau de code d'erreur pour plus de détails |

<!-- Source EN PDF p.274; unit 2950 -->

-Démandé

<!-- Source EN PDF p.274; unit 2951 -->

Fichiers en-tête :rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.274; unit 2952 -->

Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.274; unit 2953 -->

9.6.2.3  rk_aiq_uapi2_setMDehazeStrth

<!-- Source EN PDF p.274; unit 2954 -->

Description

<!-- Source EN PDF p.274; unit 2955 -->

Réglez la force manuelle de dégât, basée sur 50, plus de 50 augmentera la force de dégât, moins de 50 réduira l'intensité de déhachage.

<!-- Source EN PDF p.274; unit 2956 -->

DEHAZE_API_AUTO et DEHAZE_API_MANUAL sont tous deux configurés en mode API.

<!-- Source EN PDF p.274; unit 2957 -->

Avant d'utiliser cette API, vous devez vous assurer que la fonction Dehaze prend effet ou appeler les rk_aiq_uapi2_setDehazeModuleEnable et rk_aiq_uapi2_setDehazeEnable avant d'utiliser cette API (voir Case 6 dans sample_adehaze_module.cpp pour le processus).

<!-- Source EN PDF p.274; unit 2958 -->

-Grammar

<!-- Source EN PDF p.274; unit 2959 -->

```text
 XCamReturn rk_aiq_uapi2_setMDehazeStrth(const rk_aiq_sys_ctx_t* ctx, unsigned int
 level);
```

<!-- Source EN PDF p.274; unit 2960 -->

-Paramètres

<!-- Source EN PDF p.275; unit 2961 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Grade, plage de valeurs [1100], valeur par défaut est 50, précision 1. | Entrée |

<!-- Source EN PDF p.275; unit 2962 -->

Valeur de retour

<!-- Source EN PDF p.275; unit 2963 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.275; unit 2964 -->

[Exigences]

<!-- Source EN PDF p.275; unit 2965 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.275; unit 2966 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.275; unit 2967 -->

9.6.2.4  rk_aiq_uapi2_getMDehazeStrth

<!-- Source EN PDF p.275; unit 2968 -->

Description

<!-- Source EN PDF p.275; unit 2969 -->

Obtenez la force manuelle de dégât.

<!-- Source EN PDF p.275; unit 2970 -->

-Grammar

<!-- Source EN PDF p.275; unit 2971 -->

```text
 XCamReturn rk_aiq_uapi2_getMDehazeStrth(const rk_aiq_sys_ctx_t* ctx, unsigned
 int* level);
```

<!-- Source EN PDF p.275; unit 2972 -->

-Paramètres

<!-- Source EN PDF p.275; unit 2973 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Grade, plage de valeurs [1100], valeur par défaut est 50, précision 1. | Sortie |

<!-- Source EN PDF p.275; unit 2974 -->

Valeur de retour

<!-- Source EN PDF p.275; unit 2975 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.275; unit 2976 -->

[Exigences]

<!-- Source EN PDF p.275; unit 2977 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.275; unit 2978 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.276; unit 2979 -->

9.6.2.5  rk_aiq_uapi2_setEnhanceEnable

<!-- Source EN PDF p.276; unit 2980 -->

Description

<!-- Source EN PDF p.276; unit 2981 -->

Réglez le commutateur de fonction Dehaze pour contrôler stAuto.DehazeTuningPara.enhance_setting.en ou stManual.enhance_setting.en (automatiquement modifié selon le mode API actuel).

<!-- Source EN PDF p.276; unit 2982 -->

-Grammar

<!-- Source EN PDF p.276; unit 2983 -->

```text
 XCamReturn rk_aiq_uapi2_setEnhanceEnable(const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.276; unit 2984 -->

-Paramètres

<!-- Source EN PDF p.276; unit 2985 -->

| Valeur de retour | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| sur | Fonction de commutation. | Entrée |

<!-- Source EN PDF p.276; unit 2986 -->

Valeur de retour

<!-- Source EN PDF p.276; unit 2987 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.276; unit 2988 -->

-Démandé

<!-- Source EN PDF p.276; unit 2989 -->

Fichiers en-tête :rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.276; unit 2990 -->

Fichiers de bibliothèque :librkaiq.so

<!-- Source EN PDF p.276; unit 2991 -->

9.6.2.6  rk_aiq_uapi2_setMEnhanceStrth

<!-- Source EN PDF p.276; unit 2992 -->

Description

<!-- Source EN PDF p.276; unit 2993 -->

Réglez la force d'amélioration manuelle du contraste, basée sur 50, supérieure à 50 pour améliorer le contraste, inférieure à 50 pour diminuer le contraste.

<!-- Source EN PDF p.276; unit 2994 -->

DEHAZE_API_AUTO et DEHAZE_API_MANUAL sont tous deux configurés en mode API.

<!-- Source EN PDF p.276; unit 2995 -->

Avant d'utiliser cette API, vous devez vous assurer que la fonction Améliorer prend effet, ou appeler les rk_aiq_uapi2_setDehazeModuleEnable et rk_aiq_uapi2_setEnhanceEnable avant d'utiliser cette API (voir Case 9 dans sample_adehaze_module.cpp pour le processus).

<!-- Source EN PDF p.276; unit 2996 -->

-Grammar

<!-- Source EN PDF p.276; unit 2997 -->

```text
 XCamReturn rk_aiq_uapi2_setMEnhanceStrth(const rk_aiq_sys_ctx_t* ctx, unsigned
 int level);
```

<!-- Source EN PDF p.276; unit 2998 -->

-Paramètres

<!-- Source EN PDF p.277; unit 2999 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Grade, plage de valeurs [1100], valeur par défaut est 50, précision 1. | Entrée |

<!-- Source EN PDF p.277; unit 3000 -->

Valeur de retour

<!-- Source EN PDF p.277; unit 3001 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.277; unit 3002 -->

[Exigences]

<!-- Source EN PDF p.277; unit 3003 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.277; unit 3004 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.277; unit 3005 -->

9.6.2.7  rk_aiq_uapi2_getMEnhanceStrth

<!-- Source EN PDF p.277; unit 3006 -->

Description

<!-- Source EN PDF p.277; unit 3007 -->

Obtenez une amélioration manuelle du contraste.

<!-- Source EN PDF p.277; unit 3008 -->

-Grammar

<!-- Source EN PDF p.277; unit 3009 -->

```text
 XCamReturn rk_aiq_uapi2_getMEnhanceStrth(const rk_aiq_sys_ctx_t* ctx, unsigned
 int *level);
```

<!-- Source EN PDF p.277; unit 3010 -->

-Paramètres

<!-- Source EN PDF p.277; unit 3011 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Grade, plage de valeurs [1100], valeur par défaut est 50, précision 1. | Sortie |

<!-- Source EN PDF p.277; unit 3012 -->

Valeur de retour

<!-- Source EN PDF p.277; unit 3013 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.277; unit 3014 -->

[Exigences]

<!-- Source EN PDF p.277; unit 3015 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.277; unit 3016 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.278; unit 3017 -->

#### 9.6.3 Référence API au niveau du module {#963--module-level-api-reference}

<!-- Source EN PDF p.278; unit 3018 -->

9.6.3.1  rk_aiq_user_api2_adehaze_v12_setSwAttrib

<!-- Source EN PDF p.278; unit 3019 -->

Description

<!-- Source EN PDF p.278; unit 3020 -->

Définir les paramètres de dhaze.

<!-- Source EN PDF p.278; unit 3021 -->

-Grammar

<!-- Source EN PDF p.278; unit 3022 -->

```text
 XCamReturn  rk_aiq_user_api2_adehaze_setSwAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 const adehaze_sw_v2_t* attr);
```

<!-- Source EN PDF p.278; unit 3023 -->

-Paramètres

<!-- Source EN PDF p.278; unit 3024 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de dégazage | Entrée |

<!-- Source EN PDF p.278; unit 3025 -->

Valeur de retour

<!-- Source EN PDF p.278; unit 3026 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.278; unit 3027 -->

9.6.3.2  rk_aiq_user_api2_adehaze_getSwAttrib

<!-- Source EN PDF p.278; unit 3028 -->

Description

<!-- Source EN PDF p.278; unit 3029 -->

Obtient les paramètres de dézatage actuels.

<!-- Source EN PDF p.278; unit 3030 -->

-Grammar

<!-- Source EN PDF p.278; unit 3031 -->

```text
 XCamReturn  rk_aiq_user_api2_adehaze_getSwAttrib(const rk_aiq_sys_ctx_t*
 sys_ctx,adehaze_sw_v2_t* attr);
```

<!-- Source EN PDF p.278; unit 3032 -->

-Paramètres

<!-- Source EN PDF p.278; unit 3033 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Paramètres de dégazage | Sortie |

<!-- Source EN PDF p.278; unit 3034 -->

Valeur de retour

<!-- Source EN PDF p.279; unit 3035 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.279; unit 3036 -->

#### 9.6.4 Types de données API au niveau du module {#964--module-level-api-data-types}

<!-- Source EN PDF p.279; unit 3037 -->

9.6.4.1  dehaze_api_mode_t

<!-- Source EN PDF p.279; unit 3038 -->

-Description -Définition du mode d'exploitation du module dehaze

<!-- Source EN PDF p.279; unit 3039 -->

Définition

<!-- Source EN PDF p.279; unit 3040 -->

```text
 typedef enum dehaze_api_mode_e {
     DEHAZE_API_AUTO   = 0,
     DEHAZE_API_MANUAL = 1,
 } dehaze_api_mode_t;
```

<!-- Source EN PDF p.279; unit 3041 -->

Membre

<!-- Source EN PDF p.279; unit 3042 -->

| Nom du membre | Descriptif |
|---|---|
| DEHAZE_API_AUTO | Mode Déhazé automatique |
| DEHAZE_API_MANUAL | Mode de dégazage manuel |

<!-- Source EN PDF p.279; unit 3043 -->

9.6.4.2  DehazeDataV21_t

<!-- Source EN PDF p.279; unit 3044 -->

-Description -Définition des propriétés automatiques des paramètres de débogage

<!-- Source EN PDF p.279; unit 3045 -->

Définition

<!-- Source EN PDF p.279; unit 3046 -->

```text
 typedef struct DehazeDataV21_s{
     float* EnvLv;
     int    EnvLv_len;
     float* dc_min_th;
     int    dc_min_th_len;
     float* dc_max_th;
     int    dc_max_th_len;
     float* yhist_th;
     int    yhist_th_len;
     float* yblk_th;
     int    yblk_th_len;
     float* dark_th;
     int    dark_th_len;
     float* bright_min;
     int    bright_min_len;
     float* bright_max;
     int    bright_max_len;
     float* wt_max;
     int    wt_max_len;
     float* air_min;
     int    air_min_len;
     float* air_max;
     int    air_max_len;
     float* tmax_base;
     int    tmax_base_len;
     float* tmax_off;
     int    tmax_off_len;
     float* tmax_max;
     int    tmax_max_len;
     float* cfg_wt;
     int    cfg_wt_len;
     float* cfg_air;
     int    cfg_air_len;
     float* cfg_tmax;
     int    cfg_tmax_len;
     float* dc_weitcur;
     int    dc_weitcur_len;
     float* bf_weight;
     int    bf_weight_len;
     float* range_sigma;
     int    range_sigma_len;
     float* space_sigma_pre;
     int    space_sigma_pre_len;
     float* space_sigma_cur;
     int    space_sigma_cur_len;
 } DehazeDataV21_t;
```

<!-- Source EN PDF p.280; unit 3047 -->

Membres

<!-- Source EN PDF p.281; unit 3048 -->

| Nom du membre | Descriptif |
|---|---|
| EnvLv | Brillante ambiante |
| EnvLv_len | Longueur du tableau EnvLv |
| dc_min_th | La plage statistique de WT est adaptative, la plage de valeurs est [16, 120] et la valeur par défaut est 64. |
| dc_min_th_len | Longueur du tableau dc_min_th |
| dc_max_th | La plage statistique de zone d'exposition élevée adaptative WT, la plage de valeur est [170, 255] et la valeur par défaut est 192. |
| dc_max_th_len | Longueur du tableau dc_max_th |
| yhist_th | La plage statistique de la zone d'exposition élevée du composant y est [170, 255], et la valeur par défaut est 249. |
| yhist_th_len | Longueur du tableau yhist_th |
| yblk_th | Le seuil de la proportion du nombre de blocs de composants y est de 0,002, 0,01, et la valeur par défaut est de 0,002. |
| yblk_th_len | Longueur du tableau yblk_th |
| dark_th | WT s'adapte au seuil minimum du bloc de composants Y, la plage de valeurs est [230, 250] et la valeur par défaut est 250. |
| dark_th_len | Longueur du tableau dark_th |
| bright_min | La valeur minimale du seuil d'adaptation de l'AIR, qui varie de 160 à 200, et la valeur par défaut est de 180. |
| bright_min_len | Longueur du tableau bright_min |
| bright_max | La valeur maximale du seuil d'adaptation de l'air varie de 210 à 250, et la valeur par défaut est 240. |
| bright_max_len | Longueur du tableau bright_max |
| wt_max | La valeur maximale de WT est de 0,75 et 0,9, et la valeur par défaut est de 0,9. |
| wt_max_len | Longueur du tableau wt_max |
| air_min | La valeur minimale de l'adaptation de l'air varie de 200 à 220, et la valeur par défaut est de 200. |
| air_min_len | Longueur du tableau air_min |
| air_max | La valeur adaptative maximale de l'air est 230 et 250, et la valeur par défaut est 250. |
| air_max_len | Longueur du tableau air_max |
| tmax_base | La valeur par défaut de tmax est 125, et la configuration correspondante est la suivante : 200 (131), 210 (125), 220 (119), 230 (114), 240 (109), 250 (105) et 131-105 sont recommandés |

<!-- Source EN PDF p.282; unit 3049 -->

| Nom du membre | Descriptif |
|---|---|
| tmax_base_len | Longueur du tableau tmax_base |
| tmax_off | La valeur fixe de tmax est adaptative, la plage de valeurs est [0,1, 0,5], et la valeur par défaut est 0,1. |
| tmax_off_len | Longueur du tableau tmax_off |
| tmax_max | La valeur maximale de tmax est de 0,1, 0,5, et la valeur par défaut est de 0,5. |
| tmax_max_len | Longueur du tableau tmax_max |
| cfg_wt | Le logiciel est configuré avec wt, la force de dégât des images, la plage de valeurs [0, 1], la valeur par défaut 0.8. |
| cfg_wt_len | Longueur du tableau cfg_wt |
| cfg_air | Le logiciel configure le coefficient de lumière atmosphérique et aérienne, et la plage de valeurs est [0, 255], et la valeur par défaut est 210. |
| cfg_air_len | Longueur du tableau cfg_air |
| cfg_tmax | Le logiciel configure tmax, la valeur maximale de dégazage, la plage de valeur est [0, 1], et la valeur par défaut est 0.2. |
| cfg_tmax_len | Longueur du tableau cfg_tmax |
| bf_weight | Le poids composite des deux filtres bilatéraux peut être compris entre [0, 1] et la valeur par défaut est 0,5. |
| bf_weight_len | Longueur du tableau bf_weight |
| dc_weitcur | Le poids de la partie canal sombre, la plage de valeurs est [0, 1], et la valeur par défaut. |
| dc_weitcur_len | Longueur du tableau dc_weitcur |
| range_sigma | La valeur sigma de la plage de filtres bilatéraux, la plage de valeurs est [0, 1], et la valeur par défaut est 0,4. |
| range_sigma_len | Longueur du tableau range_sigma |
| space_sigma_pre | Lorsque les données de l'IIR sont utilisées comme référence, la valeur sigma de l'espace aérien filtré double face peut être dans la plage [0, 1], et la valeur par défaut est 0.4. |
| space_sigma_pre_len | Longueur du tableau space_sigma_pre |
| space_sigma_cur | Lorsque les données actuelles sont utilisées comme référence, la valeur sigma de l'espace aérien filtré bilatéral peut être dans la plage [0, 1], et la valeur par défaut est 0,8. |
| space_sigma_cur_len | Longueur du tableau space_sigma_cur |

<!-- Source EN PDF p.283; unit 3050 -->

9.6.4.3  Dehaze_Setting_V21_t

<!-- Source EN PDF p.283; unit 3051 -->

-Description -Définition des paramètres de la fonction dehaze automatique

<!-- Source EN PDF p.283; unit 3052 -->

Définition

<!-- Source EN PDF p.283; unit 3053 -->

```text
 typedef struct Dehaze_Setting_V21_s{
     bool            en;
     bool            air_lc_en;
     float           stab_fnum;
     float           sigma;
     float           wt_sigma;
     float           air_sigma;
     float           tmax_sigma;
     float           pre_wet;
     DehazeDataV21_t DehazeData;
 } Dehaze_Setting_V21_t;
```

<!-- Source EN PDF p.283; unit 3054 -->

Membre

<!-- Source EN PDF p.283; unit 3055 -->

| Nom du membre | Descriptif |
|---|---|
| en | Fonction de commutation |
| air_lc_en | Indique s'il faut utiliser Airlight Base pour éteindre la valeur minimale sur Airlight |
| stab_fnum | La valeur maximale pour la stabilisation du cadre |
| Sigma | Sigma contrôlé par l'IIR |
| wt_sigma | Coefficient de filtre WT inter-cadre |
| air_sigma | Coefficient de filtrage AIR inter-cadre |
| tmax_sigma | Coefficient de filtrage Tmax entre les cadres |
| pre_wet | Facteur de filtre IIR des données de référence |
| Données de déhaze | paramètres de débogage dehaze |

<!-- Source EN PDF p.283; unit 3056 -->

9.6.4.4  EnhanceDataV21_t

<!-- Source EN PDF p.283; unit 3057 -->

-Description -Définition des propriétés du paramètre Auto-Enhance debug

<!-- Source EN PDF p.283; unit 3058 -->

Définition

<!-- Source EN PDF p.284; unit 3059 -->

```text
 typedef struct EnhanceDataV21_s{
     float* EnvLv;
     int    EnvLv_len;
     float* enhance_value;
     int    enhance_value_len;
     float* enhance_chroma;
     int    enhance_chroma_len;
 } EnhanceDataV21_t;
```

<!-- Source EN PDF p.284; unit 3060 -->

Membre

<!-- Source EN PDF p.284; unit 3061 -->

| Nom du membre | Descriptif |
|---|---|
| EnvLv | Brillante ambiante |
| EnvLv_len | La longueur du tableau de luminosité ambiante |
| enhance_value | Dynamique du contraste universel, plage de valeurs [0,16], plage recommandée [1, 2] |
| enhance_value_len | Longueur du tableau enhance_value |
| enhance_chroma | Paramètres de réglage améliorés pour la chromaticité, plage de valeurs [0, 16], plage recommandée [1, 2] |
| enhance_chroma_len | Longueur du tableau enhance_chroma |

<!-- Source EN PDF p.284; unit 3062 -->

9.6.4.5  Enhance_Setting_V21_t

<!-- Source EN PDF p.284; unit 3063 -->

-Description -Définition des attributs des paramètres de fonction d'amélioration automatique

<!-- Source EN PDF p.284; unit 3064 -->

Définition

<!-- Source EN PDF p.284; unit 3065 -->

```text
 typedef struct Enhance_Setting_V21_s{
     bool             en;
     float            enhance_curve[CALIBDB_ADEHAZE_ENHANCE_CURVE_KNOTS_NUM];
     EnhanceDataV21_t EnhanceData;
 } Enhance_Setting_V21_t;
```

<!-- Source EN PDF p.284; unit 3066 -->

Membre

<!-- Source EN PDF p.284; unit 3067 -->

| Nom du membre | Descriptif |
|---|---|
| en | Amélioration de l'interrupteur de fonction. 0: Arrêt, 1: En marche. |
| enhance_curve | Courbe basse fréquence. |
| Améliorer les données | améliorer les paramètres de débogage. |

<!-- Source EN PDF p.285; unit 3068 -->

9.6.4.6  Hist_setting_V21_t

<!-- Source EN PDF p.285; unit 3069 -->

Description Définition des propriétés des paramètres de débogage automatique de l'hist

<!-- Source EN PDF p.285; unit 3070 -->

Définition

<!-- Source EN PDF p.285; unit 3071 -->

```text
 typedef struct HistDataV21_s{
     float* EnvLv;
     int    EnvLv_len;
     float* hist_gratio;
     int    hist_gratio_len;
     float* hist_th_off;
     int    hist_th_off_len;
     float* hist_k;
     int    hist_k_len;
     float* hist_min;
     int    hist_min_len;
     float* hist_scale;
     int    hist_scale_len;
     float* cfg_gratio;
     int    cfg_gratio_len;
 } HistDataV21_t;
```

<!-- Source EN PDF p.285; unit 3072 -->

Membre

<!-- Source EN PDF p.286; unit 3073 -->

| Nom du membre | Descriptif |
|---|---|
| EnvLv | Brillante ambiante |
| EnvLv_len | Longueur du tableau EnvLv |
| hist_gratio | Histogramme stretch multiple, coefficient de contrôle de l'égalisation de l'histogramme, plage de valeurs [0, 32] |
| hist_gratio_len | Longueur du tableau hist_gratio |
| hist_th_off | Le seuil statistique de l'histogramme varie de 0 à 255 et la valeur par défaut est de 64 |
| hist_th_off_len | Longueur du tableau hist_th_off |
| hist_k | Le seuil d'agrandissement adaptatif de l'histogramme varie de 0 à 7 et est de 2 |
| hist_k_len | Longueur du tableau hist_k |
| hist_min | La valeur minimale du seuil statistique de l'histogramme varie de 0,2 à 0,016. |
| hist_min_len | Longueur du tableau hist_min |
| hist_scale | Coefficients de contrôle de l'égalisation des histogrammes, plage de valeurs [0, 32] |
| hist_scale_len | Longueur du tableau hist_scale |
| cfg_gratio | Le logiciel configure l'histogramme stretch multiple, le coefficient de contrôle d'égalisation de l'histogramme et la plage de valeurs [0, 32] |
| cfg_gratio_len | Longueur du tableau cfg_gratio |

<!-- Source EN PDF p.286; unit 3074 -->

9.6.4.7  Hist_setting_V21_t

<!-- Source EN PDF p.286; unit 3075 -->

-Description -Définition des attributs de paramètres de fonction automatique d'hist

<!-- Source EN PDF p.286; unit 3076 -->

Définition

<!-- Source EN PDF p.286; unit 3077 -->

```text
 typedef struct Hist_setting_V21_s{
     bool          en;
     bool          hist_para_en;
     HistDataV21_t HistData;
 } Hist_setting_V21_t;
```

<!-- Source EN PDF p.286; unit 3078 -->

Membre

<!-- Source EN PDF p.287; unit 3079 -->

| Nom du membre | Descriptif |
|---|---|
| en | Interrupteur de fonction Hist |
| hist_para_en | Interrupteur de commande d'étirement d'histogramme |
| HistData | paramètres de débogage de l'hist |

<!-- Source EN PDF p.287; unit 3080 -->

9.6.4.8  CalibDbDehazeV21_t

<!-- Source EN PDF p.287; unit 3081 -->

-Description -Définition des propriétés du paramètre de débogage du module automatique de haze

<!-- Source EN PDF p.287; unit 3082 -->

Définition

<!-- Source EN PDF p.287; unit 3083 -->

```text
 typedef struct CalibDbDehazeV21_s{
     bool                  Enable;
     float                 cfg_alpha;
     float                 ByPassThr;
     Dehaze_Setting_V21_t  dehaze_setting;
     Enhance_Setting_V21_t enhance_setting;
     Hist_setting_V21_t    hist_setting;
 } CalibDbDehazeV21_t;
```

<!-- Source EN PDF p.287; unit 3084 -->

Membre

<!-- Source EN PDF p.287; unit 3085 -->

| Nom du membre | Descriptif |
|---|---|
| Activer | Fonction de commutation |
| cfg_alpha | Proportion de la configuration manuelle du logiciel, la plage de valeurs est 0, 1, la valeur par défaut est 1, et la précision est 0,01 |
| dehaze_setting | Paramètre de fonction automatique Dehaze |
| enhance_setting | Paramètres de fonction d'amélioration automatique |
| hist_setting | Paramètres de fonction automatique d'hist |

<!-- Source EN PDF p.287; unit 3086 -->

9.6.4.9  CalibDbV2_dehaze_v21_t

<!-- Source EN PDF p.287; unit 3087 -->

Description Définition des propriétés du module dehaze automatique

<!-- Source EN PDF p.287; unit 3088 -->

Définition

<!-- Source EN PDF p.287; unit 3089 -->

```text
 typedef struct CalibDbV2_dehaze_V21_s{
     CalibDbDehazeV21_t DehazeTuningPara;
 } CalibDbV2_dehaze_V21_t;
```

<!-- Source EN PDF p.287; unit 3090 -->

Membre

<!-- Source EN PDF p.288; unit 3091 -->

| Nom du membre | Descriptif |
|---|---|
| DehazeTuningPara | Paramètres de débogage automatique du module dehaze |

<!-- Source EN PDF p.288; unit 3092 -->

9.6.4.10  mDehazeDataV21_t

<!-- Source EN PDF p.288; unit 3093 -->

-Description -Définition manuelle des propriétés de DehazeData

<!-- Source EN PDF p.288; unit 3094 -->

Définition

<!-- Source EN PDF p.288; unit 3095 -->

```text
 typedef struct mDehazeDataV21_s {
     float dc_min_th;
     float dc_max_th;
     float yhist_th;
     float yblk_th;
     float dark_th;
     float bright_min;
     float bright_max;
     float wt_max;
     float air_min;
     float air_max;
     float tmax_base;
     float tmax_off;
     float tmax_max;
     float cfg_wt;
     float cfg_air;
     float cfg_tmax;
     float dc_weitcur;
     float bf_weight;
     float range_sigma;
     float space_sigma_pre;
     float space_sigma_cur;
 } mDehazeDataV21_t;
```

<!-- Source EN PDF p.288; unit 3096 -->

Membre

<!-- Source EN PDF p.289; unit 3097 -->

| Nom du membre | Descriptif |
|---|---|
| dc_min_th | Plage statistique adaptative WT, plage de valeurs [16, 120], valeur par défaut 64, précision 0,1. |
| dc_max_th | Plage statistique de zone d'exposition élevée, plage de valeurs [170, 255], valeur par défaut 192, précision 0,1. |
| yhist_th | Gamme statistique de la zone d'exposition élevée de la composante y, plage de valeurs [170, 255], valeur par défaut 249, précision 0,1 |
| yblk_th | Y seuil proportionnel du bloc de composants, plage de valeurs [0.002, 0.01], valeur par défaut 0.002, précision 0,1. |
| dark_th | WT adaptative Y composant bloc seuil minimum, plage de valeurs [230, 250], valeur par défaut 250, précision 0,1 |
| bright_min | La valeur minimale du seuil d'adaptation de l'AIR, la plage de valeurs [160, 200], la valeur par défaut est 180 et la précision est 0,1. |
| bright_max | La valeur maximale du seuil d'adaptation de l'AIR, la plage de valeurs [210, 250], la valeur par défaut est 240 et la précision est 0,1. |
| wt_max | La limite maximale de valeur de l'adaptation wt, la plage de valeur est [0,75, 0,9], la valeur par défaut est 0,9 et la précision est 0,001. |
| air_min | La limite minimale de valeur de l'adaptation de l'air, la plage de valeur [200, 220], la valeur par défaut est 200 et la précision est 0,001. |
| air_max | La limite maximale de valeur de l'adaptation AIR, la plage de valeur [230, 250], la valeur par défaut est 250 et la précision est 0,001. |
| tmax_base | tmax valeur de base adaptative, par défaut 125, configuration correspondante comme suit, 200 (131), 210 (125), 220 (119), 230 (114), 240 (109), 250 (105), recommandation 131-105 |
| tmax_off | Tmax valeur fixe adaptative, plage de valeurs [0,1, 0,5], valeur par défaut 0,1, précision 0,1. |
| tmax_max | La valeur maximale de l'adaptation tmax, la plage de valeurs est [0,1, 0,5], la valeur par défaut est 0,5 et la précision est 0,1. |
| cfg_wt | Configuration du logiciel wt, force de dégazage d'image, plage de valeurs [0, 1], valeur par défaut 0,8, précision 0,001. |
| cfg_air | Configuration du logiciel air, coefficient de lumière atmosphérique, plage de valeurs [0, 255], valeur par défaut 210, précision 0,001 |
| cfg_tmax | Configuration du logiciel tmax, valeur maximale de dégazage, plage de valeurs [0, 1], valeur par défaut 0,2, précision 0,001. |
| bf_weight | Les poids combinés des deux filtres bilatéraux ont une plage de valeurs de [0, 1], une valeur par défaut de 0,5 et une précision de 0,1. |
| dc_weitcur | Le poids bilatéral de la partie canal sombre, la plage de valeurs [0, 1], la valeur par défaut est 1, et la précision est 0,1. |
| range_sigma | Plage de filtres bilatéraux sigma valeur, plage de valeurs [0, 1], valeur par défaut 0,4, précision 0,1. |

<!-- Source EN PDF p.290; unit 3098 -->

| Nom du membre | Descriptif |
|---|---|
| space_sigma_pre | Lorsque l'on utilise les données de l'IIR comme référence, la valeur de sigma de l'espace aérien filtré bilatéral se situe dans la plage [0, 1], la valeur par défaut est 0,4 et la précision est 0,1. |
| space_sigma_cur | Lorsque les données actuelles sont utilisées comme référence, la valeur de sigma de l'espace aérien filtre bilatéral se situe dans la plage de valeurs [0, 1], la valeur par défaut est 0,8 et la précision est 0,1. |

<!-- Source EN PDF p.290; unit 3099 -->

9.6.4.11  mDehaze_setting_v21_t

<!-- Source EN PDF p.290; unit 3100 -->

Description Définition des propriétés de la fonction dehaze manuelle

<!-- Source EN PDF p.290; unit 3101 -->

Définition

<!-- Source EN PDF p.290; unit 3102 -->

```text
 typedef struct mDehaze_setting_v21_s {
     bool             en;
     bool             air_lc_en;
     float            stab_fnum;
     float            sigma;
     float            wt_sigma;
     float            air_sigma;
     float            tmax_sigma;
     float            pre_wet;
     mDehazeDataV21_t DehazeData;
 } mDehaze_setting_V21_t;
```

<!-- Source EN PDF p.290; unit 3103 -->

Membre

<!-- Source EN PDF p.291; unit 3104 -->

| Nom du membre | Descriptif |
|---|---|
| en | Fonction de commutation |
| air_lc_en | Indique s'il faut utiliser Airlight Base pour faire un minimum de coupure toggle |
| stab_fnum | La valeur maximale de stabilisation du cadre, la plage de valeurs est [0,31], la valeur par défaut est 8, et la précision est 0,01 |
| Sigma | Sigma contrôlé par l'IIR, la plage de valeurs est 0,25, la valeur par défaut est 6, et la précision est 1. |
| wt_sigma | Le coefficient de filtre wt entre les images, la plage de valeurs est [0,255], la valeur par défaut est 8, et la précision est 1. |
| air_sigma | Le coefficient de filtrage de l'air inter-cadre peut être 0,25, la valeur par défaut est 12, et la précision est 1 |
| tmax_sigma | Coefficient de filtrage Tmax entre les images, la plage de valeurs est [0,1], la valeur par défaut est 0,01 et la précision est 0,0001 |
| pre_wet | Données de référence coefficient de filtre IIR, plage de valeurs [0,1], valeur par défaut 0,01, précision 0,0001. |
| Données de déhaze | paramètre debug dehaze |

<!-- Source EN PDF p.291; unit 3105 -->

9.6.4.12  mEnhanceDataV21_t

<!-- Source EN PDF p.291; unit 3106 -->

-Description -Définition d'une propriété de manuel AméliorData

<!-- Source EN PDF p.291; unit 3107 -->

Définition

<!-- Source EN PDF p.291; unit 3108 -->

```text
 typedef struct mEnhanceDataV21_s {
     float enhance_value;
     float enhance_chroma;
 } mEnhanceDataV21_t;
```

<!-- Source EN PDF p.291; unit 3109 -->

Membre

<!-- Source EN PDF p.291; unit 3110 -->

| Nom du membre | Descriptif |
|---|---|
| enhance_value | Force de contraste générale, plage de valeurs [0,16], valeur par défaut 1.0, précision 0.001. |
| enhance_chroma | Paramètres de réglage améliorés pour la chromaticité, plage de valeurs [0,16], valeur par défaut 1.0, précision 0.001. |

<!-- Source EN PDF p.292; unit 3111 -->

9.6.4.13  mEnhance_setting_v21_t

<!-- Source EN PDF p.292; unit 3112 -->

-Description -Définition de la propriété de fonctionnalité d'amélioration manuelle

<!-- Source EN PDF p.292; unit 3113 -->

Définition

<!-- Source EN PDF p.292; unit 3114 -->

```text
 typedef struct mEnhance_Setting_V21_s {
     bool              en;
     float             enhance_curve[CALIBDB_ADEHAZE_ENHANCE_CURVE_KNOTS_NUM];
     mEnhanceDataV21_t EnhanceData;
 } mEnhance_Setting_V21_t;
```

<!-- Source EN PDF p.292; unit 3115 -->

Membre

<!-- Source EN PDF p.292; unit 3116 -->

| Nom du membre | Descriptif |
|---|---|
| en | Améliorer le commutateur de fonction |
| enhance_curve | Courbe basse fréquence |
| Améliorer les données | améliorer les paramètres de débogage |

<!-- Source EN PDF p.292; unit 3117 -->

9.6.4.14  mHistDataV21_t

<!-- Source EN PDF p.292; unit 3118 -->

-Description -Définition de la propriété manuel HistData

<!-- Source EN PDF p.292; unit 3119 -->

Définition

<!-- Source EN PDF p.292; unit 3120 -->

```text
 typedef struct mHistDataV21_s {
     float hist_gratio;
     float hist_th_off;
     float hist_k;
     float hist_min;
     float hist_scale;
     float cfg_gratio;
 } mHistDataV21_t;
```

<!-- Source EN PDF p.292; unit 3121 -->

Membre

<!-- Source EN PDF p.293; unit 3122 -->

| Nom du membre | Descriptif |
|---|---|
| hist_gratio | Multiplicateur d'étirement d'histogramme, coefficient de contrôle d'équilibre d'histogramme, plage de valeurs [0, 32], valeur par défaut, précision 0,01. |
| hist_th_off | Seuil statistique histogramme, plage de valeurs [0, 255], valeur par défaut 64, précision 0,01. |
| hist_k | Amplification adaptative du seuil d'histogramme, plage de valeurs [0, 7], valeur par défaut 2, précision 0,01. |
| hist_min | La valeur minimale du seuil statistique de l'histogramme, la plage de valeurs [0,2], la valeur par défaut est 0,016 et la précision est 0,01. |
| hist_scale | Coefficient de contrôle d'équilibre histogramme, plage de valeurs [0, 32], valeur par défaut 0,9, précision 0,01. |
| cfg_gratio | Le logiciel configure le multiplicateur d'étirement d'histogramme, le coefficient de contrôle d'égalisation d'histogramme, la plage de valeurs [0, 32), la valeur par défaut 1, la précision 0,01. |

<!-- Source EN PDF p.293; unit 3123 -->

9.6.4.15  mHist_setting_v21_t

<!-- Source EN PDF p.293; unit 3124 -->

-Description -Définition manuelle des attributs de fonction Hist

<!-- Source EN PDF p.293; unit 3125 -->

Définition

<!-- Source EN PDF p.293; unit 3126 -->

```text
 typedef struct mHist_setting_V21_s {
     bool           en;
     bool           hist_para_en;
     mHistDataV21_t HistData;
 } mHist_setting_V21_t;
```

<!-- Source EN PDF p.293; unit 3127 -->

Membre

<!-- Source EN PDF p.293; unit 3128 -->

| Nom du membre | Descriptif |
|---|---|
| en | Interrupteur de fonction du histre. |
| hist_para_en | Interrupteur de commande d'étirement. |
| HistData | Paramètres de débogage de l'hist. |

<!-- Source EN PDF p.293; unit 3129 -->

9.6.4.16  mDehazeAttr_t

<!-- Source EN PDF p.293; unit 3130 -->

Description Définition des propriétés manuelles du module dehaze

<!-- Source EN PDF p.293; unit 3131 -->

Définition

<!-- Source EN PDF p.294; unit 3132 -->

```text
 typedef struct mDehazeAttr_s {
     bool                   Enable;
     float                  cfg_alpha;
     mDehaze_Setting_V21_t  dehaze_setting;
     mEnhance_Setting_V21_t enhance_setting;
     mHist_setting_V21_t    hist_setting;
 } mDehazeAttr_t;
```

<!-- Source EN PDF p.294; unit 3133 -->

Membre

<!-- Source EN PDF p.294; unit 3134 -->

| Nom du membre | Descriptif |
|---|---|
| Activer | Fonction de commutation. |
| cfg_alpha | Rapport de configuration manuel du logiciel, plage de valeurs [0,1], valeur par défaut 1, précision 0,01. |
| dehaze_setting | Paramètres de fonction de dhaze manuel |
| enhance_setting | Paramètres de fonction d'amélioration manuelle |
| hist_setting | Paramètres de fonction manuel Hist |

<!-- Source EN PDF p.294; unit 3135 -->

9.6.4.17  adehaze_sw_v2_t

<!-- Source EN PDF p.294; unit 3136 -->

-Description -Définition de l'attribut dehaze

<!-- Source EN PDF p.294; unit 3137 -->

Définition

<!-- Source EN PDF p.294; unit 3138 -->

```text
 typedef struct adehaze_sw_V2_s {
     rk_aiq_uapi_sync_t     sync;
     dehaze_api_mode_t      mode;
     CalibDbV2_dehaze_V21_t stAuto;
     mDehazeAttr_t          stManual;
     DehazeManuAttr_t       stDehazeManu;
     EnhanceManuAttr_t      stEnhanceManu;
 } adehaze_sw_V2_t;
```

<!-- Source EN PDF p.294; unit 3139 -->

Membre

<!-- Source EN PDF p.294; unit 3140 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la description de l'aperçu/de l'API. |
| mode | Schéma de l'API. |
| stAuto | Paramètres automatiques du module de déhaze. |
| stManual | Paramètres manuels du module de déhaze. |
| stDehazeManu | Paramètre de niveau de déhachage, ne pas utiliser. |
| stEnhanceManu | Paramètre de niveau contrast, ne pas utiliser. |

<!-- Source EN PDF p.295; unit 3141 -->

### 9.7 CCRP {#97---cproc}

<!-- Source EN PDF p.295; unit 3142 -->

#### 9.7.1 Description de la caractéristique {#971--description-of-the-feature}

<!-- Source EN PDF p.295; unit 3143 -->

CPRO (Color Processing) fournit une fonction de réglage de couleur de base en éclaircissant dans une certaine plage.Le réglage du degré, du contraste, de la saturation et de la chromaticité pour obtenir le réglage de la couleur préférée, ce module agit sur l'image du domaine YUV.

<!-- Source EN PDF p.295; unit 3144 -->

#### 9.7.2 Référence API de niveau fonctionnel {#972--functional-level-api-reference}

<!-- Source EN PDF p.295; unit 3145 -->

#### 9.7.3 Référence API au niveau du module {#973--module-level-api-reference}

<!-- Source EN PDF p.295; unit 3146 -->

9.7.3.1  rk_aiq_user_api2_acp_SetAttrib

<!-- Source EN PDF p.295; unit 3147 -->

Description

<!-- Source EN PDF p.295; unit 3148 -->

Définir les propriétés du module cpro

<!-- Source EN PDF p.295; unit 3149 -->

-Grammar

<!-- Source EN PDF p.295; unit 3150 -->

```text
 XCamReturn rk_aiq_user_api2_acp_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
```

<!-- Source EN PDF p.295; unit 3151 -->

-Paramètres

<!-- Source EN PDF p.295; unit 3152 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du module cproc | Entrée |

<!-- Source EN PDF p.295; unit 3153 -->

Valeur de retour

<!-- Source EN PDF p.295; unit 3154 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.295; unit 3155 -->

[Exigences]

<!-- Source EN PDF p.295; unit 3156 -->

En-tête : rk_aiq_user_api2_acp.h

<!-- Source EN PDF p.295; unit 3157 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.295; unit 3158 -->

9.7.3.2  rk_aiq_user_api2_acp_GetAttrib

<!-- Source EN PDF p.295; unit 3159 -->

Description

<!-- Source EN PDF p.295; unit 3160 -->

Obtient les propriétés actuelles du module CPRO

<!-- Source EN PDF p.296; unit 3161 -->

-Grammar

<!-- Source EN PDF p.296; unit 3162 -->

```text
 XCamReturn rk_aiq_user_api2_acp_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
                                         acp_attrib_t* attr);
```

<!-- Source EN PDF p.296; unit 3163 -->

-Paramètres

<!-- Source EN PDF p.296; unit 3164 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du module cproc | Sortie |

<!-- Source EN PDF p.296; unit 3165 -->

Valeur de retour

<!-- Source EN PDF p.296; unit 3166 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.296; unit 3167 -->

[Exigences]

<!-- Source EN PDF p.296; unit 3168 -->

En-tête : rk_aiq_user_api2_acp.h

<!-- Source EN PDF p.296; unit 3169 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.296; unit 3170 -->

#### 9.7.4 Types de données API au niveau du module {#974--module-level-api-data-types}

<!-- Source EN PDF p.296; unit 3171 -->

9.7.4.1  acp_attrib_t

<!-- Source EN PDF p.296; unit 3172 -->

-Description -Définition des paramètres du module CPPOC

<!-- Source EN PDF p.296; unit 3173 -->

Définition

<!-- Source EN PDF p.296; unit 3174 -->

```text
    typedef struct acp_attrib_s {
        uint8_t brightness; /* 0 ~ 255 */
        uint8_t contrast; /* 0 ~ 255 */
        uint8_t saturation; /* 0 ~ 255 */
        uint8_t hue; /* 0 ~ 255 */
    } acp_attrib_t;
```

<!-- Source EN PDF p.296; unit 3175 -->

Membre

<!-- Source EN PDF p.297; unit 3176 -->

| Nom du membre | Descriptif |
|---|---|
| luminosité | Luminosité, plage: [0,255], plage correspondante: [-128,127], valeur par défaut 128 |
| contraste | Contraste, plage : [0,255], multiplicateur correspondant : [0,992], valeur par défaut est 128 |
| saturation | Saturation, plage : [0,255], multiplicateur correspondant : [0,992], valeur par défaut est 128 |
| teinte | Chromaticité, plage: [0,255], degré correspondant [-90,87.188], valeur par défaut 128 |

<!-- Source EN PDF p.297; unit 3177 -->

### 9.8 IE {#98---ie}

<!-- Source EN PDF p.297; unit 3178 -->

#### 9.8.1 Description de la caractéristique {#981--description-of-the-feature}

<!-- Source EN PDF p.297; unit 3179 -->

IE (Image Effect) fournit des paramètres d'effet spéciaux pour les images, comme les effets en noir et blanc. Ce module agit sur les images de domaine YUV.

<!-- Source EN PDF p.297; unit 3180 -->

#### 9.8.2 Référence API de niveau fonctionnel {#982--functional-level-api-reference}

<!-- Source EN PDF p.297; unit 3181 -->

#### 9.8.3 Référence API au niveau du module {#983--module-level-api-reference}

<!-- Source EN PDF p.297; unit 3182 -->

9.8.3.1  rk_aiq_user_api2_aie_SetAttrib

<!-- Source EN PDF p.297; unit 3183 -->

Description

<!-- Source EN PDF p.297; unit 3184 -->

Définir les propriétés du module IE

<!-- Source EN PDF p.297; unit 3185 -->

-Grammar

<!-- Source EN PDF p.297; unit 3186 -->

```text
 XCamReturn rk_aiq_user_api2_aie_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
                                         aie_attrib_t attr);
```

<!-- Source EN PDF p.297; unit 3187 -->

-Paramètres

<!-- Source EN PDF p.297; unit 3188 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du module IE | Entrée |

<!-- Source EN PDF p.297; unit 3189 -->

Valeur de retour

<!-- Source EN PDF p.297; unit 3190 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.297; unit 3191 -->

[Exigences]

<!-- Source EN PDF p.298; unit 3192 -->

En-tête : rk_aiq_user_api2_aie.h

<!-- Source EN PDF p.298; unit 3193 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.298; unit 3194 -->

9.8.3.2  rk_aiq_user_api2_aie_GetAttrib

<!-- Source EN PDF p.298; unit 3195 -->

Description

<!-- Source EN PDF p.298; unit 3196 -->

Obtient les propriétés actuelles du module IE

<!-- Source EN PDF p.298; unit 3197 -->

-Grammar

<!-- Source EN PDF p.298; unit 3198 -->

```text
 XCamReturn rk_aiq_user_api2_aie_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
                                         aie_attrib_t* attr);
```

<!-- Source EN PDF p.298; unit 3199 -->

-Paramètres

<!-- Source EN PDF p.298; unit 3200 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du module IE | Sortie |

<!-- Source EN PDF p.298; unit 3201 -->

Valeur de retour

<!-- Source EN PDF p.298; unit 3202 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.298; unit 3203 -->

[Exigences]

<!-- Source EN PDF p.298; unit 3204 -->

En-tête : rk_aiq_user_api2_aie.h

<!-- Source EN PDF p.298; unit 3205 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.298; unit 3206 -->

#### 9.8.4 Types de données API au niveau du module {#984--module-level-api-data-types}

<!-- Source EN PDF p.298; unit 3207 -->

9.8.4.1  aie_attrib_t

<!-- Source EN PDF p.298; unit 3208 -->

-Description -Définition des paramètres du module IE

<!-- Source EN PDF p.298; unit 3209 -->

Définition

<!-- Source EN PDF p.298; unit 3210 -->

```text
   typedef struct aie_attrib_s {
        rk_aiq_ie_effect_t mode;
   } aie_attrib_t;
```

<!-- Source EN PDF p.298; unit 3211 -->

Membre

<!-- Source EN PDF p.299; unit 3212 -->

| Nom du membre | Descriptif |
|---|---|
| mode | Type d'effet |

<!-- Source EN PDF p.299; unit 3213 -->

9.8.4.2  rk_aiq_ie_effect_t

<!-- Source EN PDF p.299; unit 3214 -->

-Description -Définition du type d'effet IE

<!-- Source EN PDF p.299; unit 3215 -->

Définition

<!-- Source EN PDF p.299; unit 3216 -->

```text
    typedef enum rk_aiq_ie_effect_e {
        RK_AIQ_IE_EFFECT_NONE,
        RK_AIQ_IE_EFFECT_BW,
        RK_AIQ_IE_EFFECT_NEGATIVE,
        RK_AIQ_IE_EFFECT_SEPIA,
        RK_AIQ_IE_EFFECT_EMBOSS,
       RK_AIQ_IE_EFFECT_SKETCH,
        RK_AIQ_IE_EFFECT_SHARPEN, /*!< deprecated */
   } rk_aiq_ie_effect_t;
```

<!-- Source EN PDF p.299; unit 3217 -->

Membre

<!-- Source EN PDF p.299; unit 3218 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_IE_EFFECT_NONE | Pas d'effets spéciaux |
| RK_AIQ_IE_EFFECT_BW | Effet noir et blanc |
| RK_AIQ_IE_EFFECT_NEGATIVE | Effet négatif, non supporté |
| RK_AIQ_IE_EFFECT_SEPIA | Effet brun foncé |
| RK_AIQ_IE_EFFECT_EMBOSS | Effet embossé |
| RK_AIQ_IE_EFFECT_SKETCH | Effet de schéma |
| RK_AIQ_IE_EFFECT_SHARPEN | non pris en charge |

<!-- Source EN PDF p.299; unit 3219 -->

### 9.9 CSM {#99---csm}

<!-- Source EN PDF p.299; unit 3220 -->

#### 9.9.1 Description de la caractéristique {#991--description-of-the-feature}

<!-- Source EN PDF p.299; unit 3221 -->

CSM (Color Space Matrix) peut définir les paramètres lors de la conversion RGB en YUV.

<!-- Source EN PDF p.300; unit 3222 -->

#### 9.9.2 Référence API de niveau fonctionnel {#992--functional-level-api-reference}

<!-- Source EN PDF p.300; unit 3223 -->

#### 9.9.3 Référence API au niveau du module {#993--module-level-api-reference}

<!-- Source EN PDF p.300; unit 3224 -->

9.9.3.1  rk_aiq_user_api2_acsm_SetAttrib

<!-- Source EN PDF p.300; unit 3225 -->

Description

<!-- Source EN PDF p.300; unit 3226 -->

Définir les propriétés du module CSM

<!-- Source EN PDF p.300; unit 3227 -->

-Grammar

<!-- Source EN PDF p.300; unit 3228 -->

```text
 XCamReturn rk_aiq_user_api2_acsm_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acsm_attrib_t attr);
```

<!-- Source EN PDF p.300; unit 3229 -->

-Paramètres

<!-- Source EN PDF p.300; unit 3230 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriété du module CSM | Entrée |

<!-- Source EN PDF p.300; unit 3231 -->

Valeur de retour

<!-- Source EN PDF p.300; unit 3232 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.300; unit 3233 -->

[Exigences]

<!-- Source EN PDF p.300; unit 3234 -->

En-tête : rk_aiq_user_api2_acsm.h

<!-- Source EN PDF p.300; unit 3235 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.300; unit 3236 -->

Précautions

<!-- Source EN PDF p.300; unit 3237 -->

Lorsque attr.param.op_mode = RK_AIQ_OP_MODE_AUTO, utilisez les paramètres par défaut CSM intégrés de l'AIQ et lorsque attr.param.op_mode = RK_AIQ_OP_MODE_MANUAL, vous pouvez configurer les paramètres CSM.

<!-- Source EN PDF p.300; unit 3238 -->

attr.param.full_range ne peut être configuré que pour TRUE, et la plage limite peut être configurée dans le module CGC.

<!-- Source EN PDF p.300; unit 3239 -->

9.9.3.2  rk_aiq_user_api2_acsm_GetAttrib

<!-- Source EN PDF p.300; unit 3240 -->

Description

<!-- Source EN PDF p.300; unit 3241 -->

Obtient les propriétés actuelles du module CSM

<!-- Source EN PDF p.300; unit 3242 -->

-Grammar

<!-- Source EN PDF p.301; unit 3243 -->

```text
 XCamReturn rk_aiq_user_api2_acsm_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acsm_attrib_t* attr);
```

<!-- Source EN PDF p.301; unit 3244 -->

-Paramètres

<!-- Source EN PDF p.301; unit 3245 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriété du module CSM | Sortie |

<!-- Source EN PDF p.301; unit 3246 -->

Valeur de retour

<!-- Source EN PDF p.301; unit 3247 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.301; unit 3248 -->

[Exigences]

<!-- Source EN PDF p.301; unit 3249 -->

En-tête : rk_aiq_user_api2_acsm.h

<!-- Source EN PDF p.301; unit 3250 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.301; unit 3251 -->

#### 9.9.4 Types de données API au niveau du module {#994--module-level-api-data-types}

<!-- Source EN PDF p.301; unit 3252 -->

9.9.4.1  rk_aiq_uapi_acsm_attrib_t

<!-- Source EN PDF p.301; unit 3253 -->

-Description -Définition des paramètres du module CSM

<!-- Source EN PDF p.301; unit 3254 -->

Définition

<!-- Source EN PDF p.301; unit 3255 -->

```text
   typedef struct rk_aiq_uapi_acsm_attrib_s {
       rk_aiq_uapi_sync_t sync;
       rk_aiq_acsm_params_t param;
   } rk_aiq_uapi_acsm_attrib_t;
```

<!-- Source EN PDF p.301; unit 3256 -->

Membre

<!-- Source EN PDF p.301; unit 3257 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| rk_aiq_acsm_params_t | paramètre csm |

<!-- Source EN PDF p.302; unit 3258 -->

9.9.4.2  rk_aiq_acsm_params_t

<!-- Source EN PDF p.302; unit 3259 -->

-Description -Définition des paramètres du module CSM

<!-- Source EN PDF p.302; unit 3260 -->

Définition

<!-- Source EN PDF p.302; unit 3261 -->

```text
 typedef struct __csm_param {
     RKAiqOPMode_t op_mode;
     bool full_range;
     uint8_t y_offset;
     uint8_t c_offset;
     float coeff[RK_AIQ_CSM_COEFF_NUM];
 } Csm_Param_t;
```

<!-- Source EN PDF p.302; unit 3262 -->

Membre

<!-- Source EN PDF p.302; unit 3263 -->

| Nom du membre | Descriptif |
|---|---|
| op_mode | mode, RK_AIQ_OP_MODE_AUTO ou RK_AIQ_OP_MODE_MANUAL |
| full_range | Indique s'il faut afficher la gamme complète, valeur par défaut : TRUE. Note : ISP30 Cet attribut ne peut être TRUE que. Il est recommandé de configurer la plage de limites par l'API du module CGC. |
| y_offset | Valeur de compensation de luminance, plage : [0,63], valeur par défaut : 0 |
| c_offset | Valeur de décalage Chroma, plage : [0,255], valeur par défaut : 0 |
| de la valeur des produits | Matrice de conversion RGB en YUV 3x3, plage: [-2, 1.992], valeurs par défaut: [ 0,299, 0,587, 0,114, - 0,169, -0,331, 0,5, 0,5, -0,419, -0,081] |

<!-- Source EN PDF p.302; unit 3264 -->

### 9.10 Aiguilles {#910---sharpen}

<!-- Source EN PDF p.302; unit 3265 -->

#### 9.10.1 Description de la caractéristique {#9101--description-of-the-feature}

<!-- Source EN PDF p.302; unit 3266 -->

Le module Sharpen est utilisé pour améliorer la clarté d'une image, y compris pour ajuster les propriétés d'affûtage des bords de l'image et améliorer le détail de l'image et des textures.

<!-- Source EN PDF p.303; unit 3267 -->

#### 9.10.2 Référence API de niveau fonctionnel {#9102--functional-level-api-reference}

<!-- Source EN PDF p.303; unit 3268 -->

9.10.2.1  rk_aiq_uapi2_setSharpness

<!-- Source EN PDF p.303; unit 3269 -->

Description

<!-- Source EN PDF p.303; unit 3270 -->

Réglez le niveau d'affûtage.

<!-- Source EN PDF p.303; unit 3271 -->

-Grammar

<!-- Source EN PDF p.303; unit 3272 -->

```text
 XCamReturn rk_aiq_uapi2_setSharpness(const rk_aiq_sys_ctx_t* ctx, unsigned int
 level);
```

<!-- Source EN PDF p.303; unit 3273 -->

-Paramètres

<!-- Source EN PDF p.303; unit 3274 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Plage de valeurs de niveau d'approfondissement : [0,100] La valeur par défaut est 50 | Entrée |

<!-- Source EN PDF p.303; unit 3275 -->

Valeur de retour

<!-- Source EN PDF p.303; unit 3276 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.303; unit 3277 -->

[Exigences]

<!-- Source EN PDF p.303; unit 3278 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.303; unit 3279 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.303; unit 3280 -->

9.10.2.2  rk_aiq_uapi2_getSharpness

<!-- Source EN PDF p.303; unit 3281 -->

Description

<!-- Source EN PDF p.303; unit 3282 -->

Obtenez le niveau d'affûtage.

<!-- Source EN PDF p.303; unit 3283 -->

-Grammar

<!-- Source EN PDF p.303; unit 3284 -->

```text
 XCamReturn rk_aiq_uapi2_getSharpness(const rk_aiq_sys_ctx_t* ctx, unsigned int*
 level);
```

<!-- Source EN PDF p.303; unit 3285 -->

-Paramètres

<!-- Source EN PDF p.303; unit 3286 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| niveau | Niveau d'affûtage | Sortie |

<!-- Source EN PDF p.304; unit 3287 -->

Valeur de retour

<!-- Source EN PDF p.304; unit 3288 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.304; unit 3289 -->

[Exigences]

<!-- Source EN PDF p.304; unit 3290 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.304; unit 3291 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.304; unit 3292 -->

#### 9.10.3 Référence API au niveau du module {#9103--module-level-api-reference}

<!-- Source EN PDF p.304; unit 3293 -->

9.10.3.1  rk_aiq_user_api2_asharpV4_SetAttrib

<!-- Source EN PDF p.304; unit 3294 -->

- Description -Déterminez les propriétés de l'algorithme d'affûtage.

<!-- Source EN PDF p.304; unit 3295 -->

-Grammar

<!-- Source EN PDF p.304; unit 3296 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_attrib_v4_t* attr);
```

<!-- Source EN PDF p.304; unit 3297 -->

-Paramètres

<!-- Source EN PDF p.304; unit 3298 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.304; unit 3299 -->

Valeur de retour

<!-- Source EN PDF p.304; unit 3300 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.304; unit 3301 -->

[Exigences]

<!-- Source EN PDF p.304; unit 3302 -->

En-têtes : rk_aiq_user_api2_asharp_v4.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.304; unit 3303 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.305; unit 3304 -->

9.10.3.2  rk_aiq_user_api2_asharpV4_GetAttrib

<!-- Source EN PDF p.305; unit 3305 -->

Description Obtient les propriétés de l'algorithme d'affûtage.

<!-- Source EN PDF p.305; unit 3306 -->

-Grammar

<!-- Source EN PDF p.305; unit 3307 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_attrib_v4_t* attr);
```

<!-- Source EN PDF p.305; unit 3308 -->

-Paramètres

<!-- Source EN PDF p.305; unit 3309 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres pour la dénomination | Entrée |

<!-- Source EN PDF p.305; unit 3310 -->

Valeur de retour

<!-- Source EN PDF p.305; unit 3311 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.305; unit 3312 -->

[Exigences]

<!-- Source EN PDF p.305; unit 3313 -->

En-têtes : rk_aiq_user_api2_asharp_v4.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.305; unit 3314 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.305; unit 3315 -->

9.10.3.3  rk_aiq_user_api2_asharpV4_SetStrength

<!-- Source EN PDF p.305; unit 3316 -->

-Désignation - Réglez la force d'affûtage.

<!-- Source EN PDF p.305; unit 3317 -->

-Grammar

<!-- Source EN PDF p.305; unit 3318 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_strength_v4_t *pStrength);
```

<!-- Source EN PDF p.305; unit 3319 -->

-Paramètres

<!-- Source EN PDF p.305; unit 3320 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Pointeur de la structure de résistance à l'affûtage, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.306; unit 3321 -->

Valeur de retour

<!-- Source EN PDF p.306; unit 3322 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.306; unit 3323 -->

[Exigences]

<!-- Source EN PDF p.306; unit 3324 -->

En-têtes : rk_aiq_user_api2_asharp_v4.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.306; unit 3325 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.306; unit 3326 -->

9.10.3.4  rk_aiq_user_api2_asharpV4_GetStrength

<!-- Source EN PDF p.306; unit 3327 -->

Description Obtenir la puissance d'affûtage.

<!-- Source EN PDF p.306; unit 3328 -->

-Grammar

<!-- Source EN PDF p.306; unit 3329 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_strength_v4_t *pStrength);
```

<!-- Source EN PDF p.306; unit 3330 -->

-Paramètres

<!-- Source EN PDF p.306; unit 3331 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| pStrength | Pointeur de la structure de résistance à l'affûtage, la plage de valeurs en pourcentage de la structure est de 0,0-1,0 | Entrée |

<!-- Source EN PDF p.306; unit 3332 -->

Valeur de retour

<!-- Source EN PDF p.306; unit 3333 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.306; unit 3334 -->

[Exigences]

<!-- Source EN PDF p.306; unit 3335 -->

En-têtes : rk_aiq_user_api2_asharp_v4.h, RkAiqHandleIntV3x.h

<!-- Source EN PDF p.306; unit 3336 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.307; unit 3337 -->

#### 9.10.4 Types de données API au niveau du module {#9104--module-level-api-data-types}

<!-- Source EN PDF p.307; unit 3338 -->

9.10.4.1  rk_aiq_sharp_attrib_v4_t

<!-- Source EN PDF p.307; unit 3339 -->

-Description -Définir les paramètres du module d'affûtage

<!-- Source EN PDF p.307; unit 3340 -->

Définition

<!-- Source EN PDF p.307; unit 3341 -->

```text
 typedef struct rk_aiq_sharp_attrib_v4_s {
     rk_aiq_uapi_sync_t sync;
     Asharp4_OPMode_t eMode;
     Asharp_Auto_Attr_V4_t stAuto;
     Asharp_Manual_Attr_V4_t stManual;
 } rk_aiq_sharp_attrib_v4_t;
```

<!-- Source EN PDF p.307; unit 3342 -->

Membre

<!-- Source EN PDF p.307; unit 3343 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| eMode | Propriétés du module d'affûtage |
| stAuto | Paramètres du mode automatique du module d'affûtage |

<!-- Source EN PDF p.307; unit 3344 -->

9.10.4.2  Asharp4_OPMode_t

<!-- Source EN PDF p.307; unit 3345 -->

Description

<!-- Source EN PDF p.307; unit 3346 -->

Définition

<!-- Source EN PDF p.307; unit 3347 -->

```text
 typedef enum Asharp4_OPMode_e {
     ASHARP4_OP_MODE_INVALID           = 0,
     ASHARP4_OP_MODE_AUTO              = 1,
     ASHARP4_OP_MODE_MANUAL            = 2,
     ASHARP4_OP_MODE_REG_MANUAL        = 3,
     ASHARP4_OP_MODE_MAX
 } Asharp4_OPMode_t;
```

<!-- Source EN PDF p.307; unit 3348 -->

Membre

<!-- Source EN PDF p.308; unit 3349 -->

| Nom du membre | Descriptif |
|---|---|
| ASHARP4_OP_MODE_INVALID | Mode du module d'affûtage non valide |
| ASHARP4_OP_MODE_AUTO | Mode automatique du module d'affûtage |
| ASHARP4_OP_MODE_MANUAL | Paramètres d'algorithme pour le mode manuel du module d'affûtage |
| ASHARP4_OP_MODE_REG_MANUAL | Paramètres d'enregistrement |
| ASHARP4_OP_MODE_MAX | Le mode module d'affûtage maximum, qui est un mode invalide |

<!-- Source EN PDF p.308; unit 3350 -->

9.10.4.3  Asharp_Auto_Attr_V4_t

<!-- Source EN PDF p.308; unit 3351 -->

-Description -Définition du mode automatique du module d'affûtage, et de chaque paramètre d'attribut correspondant à l'algorithme ISO

<!-- Source EN PDF p.308; unit 3352 -->

Définition

<!-- Source EN PDF p.308; unit 3353 -->

```text
 typedef struct Asharp_Auto_Attr_V4_s
 {
     RK_SHARP_Params_V4_t stParams;
     RK_SHARP_Params_V4_Select_t stSelect;
 } Asharp_Auto_Attr_V4_t;
```

<!-- Source EN PDF p.308; unit 3354 -->

Membre

<!-- Source EN PDF p.308; unit 3355 -->

| Nom du membre | Descriptif |
|---|---|
| stParams | Chaque ISO du module SHARP correspond au paramètre d'attribut de l'algorithme |
| stSelect | Le module Sharp calcule le paramètre attribut |

<!-- Source EN PDF p.308; unit 3356 -->

9.10.4.4  Asharp_Manual_Attr_V4_t

<!-- Source EN PDF p.308; unit 3357 -->

Description Définition des propriétés manuelles pour le module d'affûtage

<!-- Source EN PDF p.308; unit 3358 -->

Définition

<!-- Source EN PDF p.309; unit 3359 -->

```text
 typedef struct Asharp_Manual_Attr_V4_s
 {
     RK_SHARP_Params_V4_Select_t stSelect;
     RK_SHARP_Fix_V4_t stFix;
 } Asharp_Manual_Attr_V4_t;
```

<!-- Source EN PDF p.309; unit 3360 -->

Membre

<!-- Source EN PDF p.309; unit 3361 -->

| Nom du membre | Descriptif |
|---|---|
| stSelect | Sharp Définit manuellement les paramètres de l'algorithme |
| stFix | Valeur du registre de pointes |

<!-- Source EN PDF p.309; unit 3362 -->

9.10.4.5  RK_SHARP_Params_V4_t

<!-- Source EN PDF p.309; unit 3363 -->

Description Définition des propriétés manuelles pour le module d'affûtage

<!-- Source EN PDF p.309; unit 3364 -->

Définition

<!-- Source EN PDF p.309; unit 3365 -->

```text
 typedef struct RK_SHARP_Params_V4_s
 {
     int enable;
     int iso[RK_SHARP_V4_MAX_ISO_NUM];
     short luma_point        [RK_SHARP_V4_LUMA_POINT_NUM];
     short luma_sigma        [RK_SHARP_V4_MAX_ISO_NUM]
 [RK_SHARP_V4_LUMA_POINT_NUM];
     float pbf_gain          [RK_SHARP_V4_MAX_ISO_NUM];
     float pbf_add           [RK_SHARP_V4_MAX_ISO_NUM];
     float pbf_ratio         [RK_SHARP_V4_MAX_ISO_NUM];
     float gaus_ratio        [RK_SHARP_V4_MAX_ISO_NUM];
     float sharp_ratio       [RK_SHARP_V4_MAX_ISO_NUM];
     short hf_clip        [RK_SHARP_V4_MAX_ISO_NUM][RK_SHARP_V4_LUMA_POINT_NUM];
     float bf_gain           [RK_SHARP_V4_MAX_ISO_NUM];
     float bf_add            [RK_SHARP_V4_MAX_ISO_NUM];
     float bf_ratio          [RK_SHARP_V4_MAX_ISO_NUM];
     short local_sharp_strength  [RK_SHARP_V4_MAX_ISO_NUM]
 [RK_SHARP_V4_LUMA_POINT_NUM];
     float prefilter_coeff[RK_SHARP_V4_MAX_ISO_NUM][RK_SHARP_V4_PBF_DIAM *
 RK_SHARP_V4_PBF_DIAM];
     float GaussianFilter_coeff   [RK_SHARP_V4_MAX_ISO_NUM][RK_SHARP_V4_RF_DIAM *
 RK_SHARP_V4_RF_DIAM];
     float hfBilateralFilter_coeff    [RK_SHARP_V4_MAX_ISO_NUM]
 [RK_SHARP_V4_BF_DIAM * RK_SHARP_V4_BF_DIAM];
 } RK_SHARP_Params_V4_t;
```

<!-- Source EN PDF p.310; unit 3366 -->

Membre

<!-- Source EN PDF p.311; unit 3367 -->

| Nom du paramètre | Type de paramètre | Brève description |
|---|---|---|
| Activer | Paramètres de débogage | Le module Sharp permet l'interrupteur. 1: Module ouvert, 0: Module désactivé. |
| iso | Paramètres de débogage | Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge. |
| pbf_gain | Paramètres de débogage | Le sigma préfiltré est multiplié par le rapport, plus la valeur est grande, plus le filtrage est fort, moins le bruit et moins le détail sont importants. Plage de valeurs [0.0, 2.0], valeur par défaut 1.0. |
| pbf_add | Paramètres de débogage | Le décalage de la superposition de sigma préfiltrée, plus la valeur est grande, plus le filtrage est fort, moins le bruit est élevé et moins les détails sont détaillés. Plage de valeurs [0, 1023], valeur par défaut 0. |
| pbf_ratio | Paramètres de débogage | Les poids de fusion préfiltre, plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. La plage de valeurs est [0.0, 1.0], et la valeur par défaut est 0.5. |
| gaus_ratio | Paramètres de débogage | L'image guidée du filtrage bilatéral haute fréquence est le résultat de la fusion du filtrage gaussien et de l'image originale. Plus la valeur est grande, plus le poids du filtre bilatéral gaussien est élevé. Plage de valeurs [0.0, 1.0], valeur par défaut 0. |
| sharp_ratio | Paramètres de débogage | Aiguiser la force, plus la valeur est élevée, plus l'affûtage est fort. Plage de valeurs [0.0, 16], valeur par défaut 6. |
| bf_gain | Paramètres de débogage | La proportion de sigma de filtrage bilatéral haute fréquence s'est multipliée, plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. Plage de valeurs [0.0, 2.0], valeur par défaut 1.0. |
| bf_add | Paramètres de débogage | Découpe de la superposition de sigma de filtrage bilatéral haute fréquence. Plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. Plage de valeurs [0, 1023], valeur par défaut 0. |
| bf_add | Paramètres de débogage | Poids de fusion de filtres bilatéraux à haute fréquence. Plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. La plage de valeurs est [0.0, 1.0], et la valeur par défaut est 0.5. |

<!-- Source EN PDF p.312; unit 3368 -->

| Nom du paramètre | Type de paramètre | Brève description |
|---|---|---|
| luma_point / luma_sigma | Paramètres de débogage | Différente luminosité de pixel correspond à différentes courbes SIGMA de bruit. luma_point est la valeur de luminosité de la courbe dans la plage [0, 1023]. luma_sigma est la valeur d'intensité sonore dans la plage [0, 1023]. |
| luma_point / hf_clip | Paramètres de débogage | Gamme de clips de valeurs haute fréquence de luminosité de pixel différents. Plus la valeur est élevée, plus la résistance maximale autorisée à l'affûtage est forte. La plage de valeurs est [0, 1023]. Valeur par défaut 256. |
| luma_point / local_sharp_strength | Paramètres de débogage | Calculer la proportion de différentes luminosités de pixel, des poids de superposition haute fréquence. Plus la valeur est élevée, plus les hautes fréquences permettent de superposer et plus l'image est nette. La plage de valeurs est [0, 1023]. Valeur par défaut 512. |
| prefilter_coeff | Paramètres de débogage | Opérateurs de préfiltre. |
| GaussianFilter_coeff | Paramètres de débogage | Les opérateurs de filtres gaussiens. |
| hfBilateralFilter_coeff | Paramètres de débogage | Opérateurs de filtrage bilatéraux à haute fréquence. |

<!-- Source EN PDF p.312; unit 3369 -->

9.10.4.6  RK_SHARP_Params_V4_Select_t

<!-- Source EN PDF p.312; unit 3370 -->

-Description -Définit les propriétés du module d'affûtage en mode algorithme manuel

<!-- Source EN PDF p.312; unit 3371 -->

Définition

<!-- Source EN PDF p.312; unit 3372 -->

```text
 typedef struct RK_SHARP_Params_V4_Select_s
 {
     int enable;
     short luma_point    [RK_SHARP_V4_LUMA_POINT_NUM];
     short luma_sigma    [RK_SHARP_V4_LUMA_POINT_NUM];
     float pbf_gain      ;
     float pbf_add       ;
     float pbf_ratio     ;
     float gaus_ratio    ;
     float sharp_ratio   ;
     short hf_clip       [RK_SHARP_V4_LUMA_POINT_NUM];
     float bf_gain       ;
     float bf_add        ;
     float bf_ratio      ;
     short local_sharp_strength        [RK_SHARP_V4_LUMA_POINT_NUM];
     float prefilter_coeff[RK_SHARP_V4_PBF_DIAM * RK_SHARP_V4_PBF_DIAM];
     float GaussianFilter_coeff   [RK_SHARP_V4_RF_DIAM * RK_SHARP_V4_RF_DIAM];
     float hfBilateralFilter_coeff    [RK_SHARP_V4_BF_DIAM * RK_SHARP_V4_BF_DIAM];
```

<!-- Source EN PDF p.313; unit 3373 -->

```text
 } RK_SHARP_Params_V4_Select_t;
```

<!-- Source EN PDF p.313; unit 3374 -->

Membre

<!-- Source EN PDF p.314; unit 3375 -->

| Nom du paramètre | Type de paramètre | Brève description |
|---|---|---|
| Activer | Paramètres de débogage | Le module Sharp permet l'interrupteur. 1: Module ouvert, 0: Module désactivé. |
| iso | Paramètres de débogage | Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge. |
| pbf_gain | Paramètres de débogage | Le sigma préfiltré est multiplié par le rapport, plus la valeur est grande, plus le filtrage est fort, moins le bruit et moins le détail sont importants. Plage de valeurs [0.0, 2.0], valeur par défaut 1.0. |
| pbf_add | Paramètres de débogage | Le décalage de la superposition de sigma préfiltrée, plus la valeur est grande, plus le filtrage est fort, moins le bruit est élevé et moins les détails sont détaillés. Plage de valeurs [0, 1023], valeur par défaut 0. |
| pbf_ratio | Paramètres de débogage | Les poids de fusion préfiltre, plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. La plage de valeurs est [0.0, 1.0], et la valeur par défaut est 0.5. |
| gaus_ratio | Paramètres de débogage | L'image guidée du filtrage bilatéral haute fréquence est le résultat de la fusion du filtrage gaussien et de l'image originale. Plus la valeur est grande, plus le poids du filtre bilatéral gaussien est élevé. Plage de valeurs [0.0, 1.0], valeur par défaut 0. |
| sharp_ratio | Paramètres de débogage | Aiguiser la force, plus la valeur est élevée, plus l'affûtage est fort. Plage de valeurs [0.0, 16], valeur par défaut 6. |
| bf_gain | Paramètres de débogage | La proportion de sigma de filtrage bilatéral haute fréquence s'est multipliée, plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. Plage de valeurs [0.0, 2.0], valeur par défaut 1.0. |
| bf_add | Paramètres de débogage | Découpe de la superposition de sigma de filtrage bilatéral haute fréquence. Plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. Plage de valeurs [0, 1023], valeur par défaut 0. |
| bf_add | Paramètres de débogage | Poids de fusion de filtres bilatéraux à haute fréquence. Plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés. La plage de valeurs est [0.0, 1.0], et la valeur par défaut est 0.5. |

<!-- Source EN PDF p.315; unit 3376 -->

| Nom du paramètre | Type de paramètre | Brève description |
|---|---|---|
| luma_point / luma_sigma | Paramètres de débogage | Différente luminosité de pixel correspond à différentes courbes SIGMA de bruit. luma_point est la valeur de luminosité de la courbe dans la plage [0, 1023]. luma_sigma est la valeur d'intensité sonore dans la plage [0, 1023]. |
| luma_point / hf_clip | Paramètres de débogage | Gamme de clips de valeurs haute fréquence de luminosité de pixel différents. Plus la valeur est élevée, plus la résistance maximale autorisée à l'affûtage est forte. La plage de valeurs est [0, 1023]. Valeur par défaut 256. |
| luma_point / local_sharp_strength | Paramètres de débogage | Calculer la proportion de différentes luminosités de pixel, des poids de superposition haute fréquence. Plus la valeur est élevée, plus les hautes fréquences permettent de superposer et plus l'image est nette. La plage de valeurs est [0, 1023]. Valeur par défaut 512. |
| prefilter_coeff | Paramètres de débogage | Opérateurs de préfiltre. |
| GaussianFilter_coeff | Paramètres de débogage | Les opérateurs de filtres gaussiens. |
| hfBilateralFilter_coeff | Paramètres de débogage | Opérateurs de filtrage bilatéraux à haute fréquence. |

<!-- Source EN PDF p.315; unit 3377 -->

9.10.4.7  RK_SHARP_Fix_V4_t

<!-- Source EN PDF p.315; unit 3378 -->

-Description -Définit la configuration du registre en mode manuel pour le module d'affûtage

<!-- Source EN PDF p.315; unit 3379 -->

Définition

<!-- Source EN PDF p.315; unit 3380 -->

```text
 typedef struct RK_SHARP_Fix_V4_s
 {
     // SHARP_SHARP_EN (0x0000)
     uint8_t sharp_clk_dis;
     uint8_t sharp_exgain_bypass;
     uint8_t sharp_center_mode;
     uint8_t sharp_bypass;
     uint8_t sharp_en;
     // SHARP_SHARP_RATIO  (0x0004)
     uint8_t sharp_sharp_ratio;
     uint8_t sharp_bf_ratio;
     uint8_t sharp_gaus_ratio;
     uint8_t sharp_pbf_ratio;
     // SHARP_SHARP_LUMA_DX (0x0008)
     uint8_t sharp_luma_dx[7];
     // SHARP_SHARP_PBF_SIGMA_INV_0 (0x000c - 0x0014)
     uint16_t sharp_pbf_sigma_inv[8];
     // SHARP_SHARP_BF_SIGMA_INV_0 (0x0018 -  0x0020)
     uint16_t sharp_bf_sigma_inv[8];
     // SHARP_SHARP_SIGMA_SHIFT (0x00024)
     uint8_t sharp_bf_sigma_shift;
     uint8_t sharp_pbf_sigma_shift;
     // SHARP_SHARP_EHF_TH_0 (0x0028 -  0x0030)
     uint16_t sharp_ehf_th[8];
     // SHARP_SHARP_CLIP_HF_0 (0x0034 -  0x003c)
     uint16_t sharp_clip_hf[8];
     // SHARP_SHARP_PBF_COEF (0x00040)
     uint8_t sharp_pbf_coef[3];
     // SHARP_SHARP_BF_COEF (0x00044)
     uint8_t sharp_bf_coef[3];
     // SHARP_SHARP_GAUS_COEF (0x00048 - 0x0004c)
     uint8_t sharp_gaus_coef[6];
 } RK_SHARP_Fix_V4_t;
```

<!-- Source EN PDF p.316; unit 3381 -->

Membre

<!-- Source EN PDF p.317; unit 3382 -->

| Nom du paramètre | Description du paramètre |
|---|---|
| sharp_clk_dis | Le réglage de la porte clk du module pointu, qui n'est pas supporté en ce moment, est 0 par défaut. |
| sharp_exgain_bypass | Si le module de gain local externe est contourné, ce paramètre n'est pas supporté pour le moment, et la valeur par défaut est 0. |
| sharp_center_mode | Indique s'il faut aiguiser avec le point central de l'image comme coordonnées. La configuration n'est pas prise en charge pour le moment, la valeur par défaut est 0. |
| sharp_bypass | Aiguillage du module de dérivation 1 : contournement ; 0 :pas de contournement |
| sharp_en | Module d'affûtage activer 1: activer; 0 :désactiver |
| sharp_sharp_ratio | sharp_ratio: Résistance au affûtage, 0~15,9 |
| sharp_bf_ratio | Poids de fusion bilatéral du filtre, 0~1,0 |
| sharp_gaus_ratio | gaus_ratio: Poids de fusion du filtre gaussien, plage de valeurs [0,0, 1,0] |
| sharp_pbf_ratio | Poids bilatéraux de fusion préfiltrée La plage de valeurs est [0,0, 1,0] et la valeur par défaut est 0,5 |
| sharp_luma_dx7 | La distance entre le point 6 et le point 7. La distance réelle est égale à 2^sw_sharp_luma_dx7. |
| sharp_luma_dx6 | La distance entre les points 5 et 6. La distance réelle est égale à 2^sw_sharp_luma_dx6. |
| sharp_luma_dx5 | La distance entre les points 4 et 5. La distance réelle est égale à 2^sw_sharp_luma_dx5. |
| sharp_luma_dx4 | La distance entre le point 3 et le point 4. La distance réelle est égale à 2^sw_sharp_luma_dx4. |
| sharp_luma_dx3 | La distance entre le point 2 et le point 3. La distance réelle est égale à 2^sw_sharp_luma_dx3. |
| sharp_luma_dx2 | La distance entre le point 1 et le point 2. La distance réelle est égale à 2^sw_sharp_luma_dx2. |
| sharp_luma_dx1 | La distance entre 0 et 1 point. La distance réelle est égale à 2^sw_sharp_luma_dx1. Note: La distance totale doit être égale à 1024. |
| sharp_pbf_sigma_inv | Sigma de pbf pointu inverse |
| sharp_bf_sigma_inv | Sigma bf arnaque inverse |
| sharp_pbf_coef | Module d'affûtage bilatéral avec cœur filtre |
| sharp_bf_coef | Nucleus de filtres bilatéraux |
| sharp_gaus_coef | Amande de filtre gaussien |

<!-- Source EN PDF p.318; unit 3383 -->

9.10.4.8  rk_aiq_sharp_strength_v4_t

<!-- Source EN PDF p.318; unit 3384 -->

-Description -Définition de la structure de configuration d'intensité de dénomination pour le module d'affûtage

<!-- Source EN PDF p.318; unit 3385 -->

Définition

<!-- Source EN PDF p.318; unit 3386 -->

```text
 typedef struct rk_aiq_sharp_strength_v4_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_sharp_strength_v4_t;
```

<!-- Source EN PDF p.318; unit 3387 -->

Membre

<!-- Source EN PDF p.318; unit 3388 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour la sélection de mode asynchrone synchrone, voir la section Description de l'aperçu/API |
| Pourcentage | Forte aiguise, la plage de valeurs est de 0,0-1,0. |

<!-- Source EN PDF p.318; unit 3389 -->

### 9.11 Gamma {#911---gamma}

<!-- Source EN PDF p.318; unit 3390 -->

#### 9.11.1 Description de la caractéristique {#9111--description-of-the-feature}

<!-- Source EN PDF p.318; unit 3391 -->

Le module gamma effectue la conversion non linéaire des images dans l'espace de luminance pour s'adapter au périphérique de sortie. RK3588 prend en charge la courbe gamma du domaine de log 49 points avec abscisse comme suit:

<!-- Source EN PDF p.318; unit 3392 -->

```text
 int X_isp30[49] = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 10, 12, 14, 16, 20, 24, 28, 32,
 40, 48, 56, 64, 80, 96, 112, 128, 160, 192, 224, 256, 320, 384, 448, 512, 640,
 768, 896, 1024, 1280, 1536, 1792, 2048, 2304, 2560, 2816, 3072, 3328, 3584, 3840,
 4095};
```

<!-- Source EN PDF p.318; unit 3393 -->

#### 9.11.2 Référence API au niveau des fonctionnalités {#9112--feature-level-api-reference}

<!-- Source EN PDF p.318; unit 3394 -->

9.11.2.1  rk_aiq_uapi2_setGammaCoef

<!-- Source EN PDF p.318; unit 3395 -->

Description

<!-- Source EN PDF p.318; unit 3396 -->

Réglez rapidement les courbes gamma avec GammaCoef et SlopeAtZero. La courbe gamma est générée comme suit:

<!-- Source EN PDF p.318; unit 3397 -->

```text
 for(int i = 0; i < 49; i++) {
     Y_isp30[i] = 4095 * pow(X_isp30[i] / 4095, 1 / GammaCoef + SlopeAtZero);
     Y_isp30[i] = LIMIT_VALUE(Y_isp30[i], 4095, 0);
  }
```

<!-- Source EN PDF p.318; unit 3398 -->

-Grammar

<!-- Source EN PDF p.319; unit 3399 -->

```text
 XCamReturn rk_aiq_uapi2_setGammaCoef(const rk_aiq_sys_ctx_t* ctx, float
 GammaCoef, float SlopeAtZero);
```

<!-- Source EN PDF p.319; unit 3400 -->

-Paramètres

<!-- Source EN PDF p.319; unit 3401 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| GammaCoef | Coefficient de gamma, plage de valeurs [0,100], valeur par défaut 2.2, précision 0,01 | Entrée |
| PenteAtZero | Pente de surface sombre, plage de valeurs [-0.05,0.05], valeur par défaut 0, précision 0,001 | Entrée |

<!-- Source EN PDF p.319; unit 3402 -->

Valeur de retour

<!-- Source EN PDF p.319; unit 3403 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.319; unit 3404 -->

[Exigences]

<!-- Source EN PDF p.319; unit 3405 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.319; unit 3406 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.319; unit 3407 -->

Description

<!-- Source EN PDF p.319; unit 3408 -->

Si la courbe Gamma de l'API n'est pas commutée en fonction de la scène, si la scène change, réglez la courbe gamma à nouveau dans l'API.

<!-- Source EN PDF p.319; unit 3409 -->

#### 9.11.3 Types de données API au niveau des caractéristiques {#9113--feature-level-api-data-types}

<!-- Source EN PDF p.319; unit 3410 -->

#### 9.11.4 Référence API au niveau du module {#9114--module-level-api-reference}

<!-- Source EN PDF p.319; unit 3411 -->

9.11.4.1  rk_aiq_user_api2_agamma_SetAttrib

<!-- Source EN PDF p.319; unit 3412 -->

-Description -Déterminez les propriétés du logiciel gamma.

<!-- Source EN PDF p.319; unit 3413 -->

-Grammar

<!-- Source EN PDF p.319; unit 3414 -->

```text
 XCamReturn
 rk_aiq_user_api2_agamma_v11_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, const
 rk_aiq_gamma_v11_attrib_t* attr);
```

<!-- Source EN PDF p.319; unit 3415 -->

-Paramètres

<!-- Source EN PDF p.320; unit 3416 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure de propriété du logiciel Gamma | Entrée |

<!-- Source EN PDF p.320; unit 3417 -->

Valeur de retour

<!-- Source EN PDF p.320; unit 3418 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.320; unit 3419 -->

[Exigences]

<!-- Source EN PDF p.320; unit 3420 -->

En-tête : rk_aiq_user_api2_agamma.h

<!-- Source EN PDF p.320; unit 3421 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.320; unit 3422 -->

Description

<!-- Source EN PDF p.320; unit 3423 -->

Si la courbe Gamma de l'API n'est pas commutée en fonction de la scène, si la scène change, réglez la courbe gamma à nouveau dans l'API.

<!-- Source EN PDF p.320; unit 3424 -->

9.11.4.2  rk_aiq_user_api2_agamma_GetAttrib

<!-- Source EN PDF p.320; unit 3425 -->

Description Obtenir les propriétés du logiciel gamma.

<!-- Source EN PDF p.320; unit 3426 -->

-Grammar

<!-- Source EN PDF p.320; unit 3427 -->

```text
 XCamReturn
 rk_aiq_user_api2_agamma_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_gamma_attrib_t* attr);
```

<!-- Source EN PDF p.320; unit 3428 -->

-Paramètres

<!-- Source EN PDF p.320; unit 3429 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure de propriété du logiciel Gamma | Sortie |

<!-- Source EN PDF p.320; unit 3430 -->

Valeur de retour

<!-- Source EN PDF p.320; unit 3431 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.320; unit 3432 -->

[Exigences]

<!-- Source EN PDF p.320; unit 3433 -->

En-tête : rk_aiq_user_api2_agamma.h

<!-- Source EN PDF p.321; unit 3434 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.321; unit 3435 -->

Description

<!-- Source EN PDF p.321; unit 3436 -->

#### 9.11.5 Types de données API au niveau du module {#9115--module-level-api-data-types}

<!-- Source EN PDF p.321; unit 3437 -->

9.11.5.1  rk_aiq_gamma_op_mode_t

<!-- Source EN PDF p.321; unit 3438 -->

-Description -Définition du mode d'exploitation Gamma

<!-- Source EN PDF p.321; unit 3439 -->

Définition

<!-- Source EN PDF p.321; unit 3440 -->

```text
 typedef enum rk_aiq_gamma_op_mode_s {
     RK_AIQ_GAMMA_MODE_OFF             = 0,
     RK_AIQ_GAMMA_MODE_MANUAL          = 1,
     RK_AIQ_GAMMA_MODE_FAST            = 2,
 } rk_aiq_gamma_op_mode_t;
```

<!-- Source EN PDF p.321; unit 3441 -->

Membre

<!-- Source EN PDF p.321; unit 3442 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_GAMMA_MODE_OFF | Mode de désactivation de l'API |
| RK_AIQ_GAMMA_MODE_MANUAL | Mode manuel de l'API |
| RK_AIQ_GAMMA_MODE_FAST | Mode rapide de l'API |

<!-- Source EN PDF p.321; unit 3443 -->

9.11.5.2  Agamma_api_Fast_t

<!-- Source EN PDF p.321; unit 3444 -->

Description Définition de la propriété Gamma en mode rapide

<!-- Source EN PDF p.321; unit 3445 -->

Réglez rapidement les courbes gamma avec GammaBeef et SlopeAtZero. La courbe gamma est générée comme suit:

<!-- Source EN PDF p.321; unit 3446 -->

```text
 for(int i = 0; i < 49; i++) {
     Y_isp30[i] = 4095 * pow(X_isp30[i] / 4095, 1 / GammaCoef + SlopeAtZero);
     Y_isp30[i] = LIMIT_VALUE(Y_isp30[i], 4095, 0);
  }
```

<!-- Source EN PDF p.321; unit 3447 -->

Définition

<!-- Source EN PDF p.321; unit 3448 -->

```text
 typedef struct Agamma_api_Fast_s {
     bool  en;
     float GammaCoef;
     float SlopeAtZero;
 } Agamma_api_Fast_t;
```

<!-- Source EN PDF p.321; unit 3449 -->

Membre

<!-- Source EN PDF p.322; unit 3450 -->

| Nom du membre | Descriptif |
|---|---|
| en | Fonction de commutation |
| GammaCoef | coefficient gamma, plage de valeurs de 0, 100, valeur par défaut de 2,2 et précision de 0,01 |
| PenteAtZero | La pente de la zone sombre peut être 0,05 et 0,05, la valeur par défaut est 0, et la précision est 0,001 |

<!-- Source EN PDF p.322; unit 3451 -->

9.11.5.3  GammaType_t

<!-- Source EN PDF p.322; unit 3452 -->

-Description -Définition de la propriété de type espacement de la courbe Gamma

<!-- Source EN PDF p.322; unit 3453 -->

Définition

<!-- Source EN PDF p.322; unit 3454 -->

```text
 typedef enum GammaType_e {
    GAMMATYPE_LOG = 0,
    GAMMATYPE_EQU = 1,
 } GammaType_t;
```

<!-- Source EN PDF p.322; unit 3455 -->

Membre

<!-- Source EN PDF p.322; unit 3456 -->

| Nom du membre | Descriptif |
|---|---|
| GAMMATYPE_LOG | Non-disparus uniformément |
| GAMMATYPE_EQU | Etendue |

<!-- Source EN PDF p.322; unit 3457 -->

9.11.5.4  Agamma_api_manualV21_t

<!-- Source EN PDF p.322; unit 3458 -->

-Description -Définit l'attribut gamma manuel sous RK356x

<!-- Source EN PDF p.322; unit 3459 -->

Définition

<!-- Source EN PDF p.322; unit 3460 -->

```text
 typedef struct Agamma_api_manualV21_s {
    bool        Gamma_en;
    GammaType_t Gamma_out_segnum;
    uint16_t    Gamma_out_offset;
    uint16_t    Gamma_curve[CALIBDB_AGAMMA_KNOTS_NUM];
 } Agamma_api_manualV21_t;
```

<!-- Source EN PDF p.322; unit 3461 -->

Membre

<!-- Source EN PDF p.323; unit 3462 -->

| Nom du membre | Descriptif |
|---|---|
| Gamma_en | Fonction de commutation |
| Gamma_out_segnum | Type manuel d'espacement de l'axe des X Gamma Curve, valeur par défaut GAMMATYPE_LOG |
| Gamma_out_offset | Coefficient manuel de correction de la courbe de gamma, plage de valeurs [-2048, 2048], valeur par défaut 0, précision 1. |
| Gamma_curve | Courbe manuelle de gamma, plage de valeurs [0,4095], précision 1 |

<!-- Source EN PDF p.323; unit 3463 -->

9.11.5.5  Agamma_api_manualV30_t

<!-- Source EN PDF p.323; unit 3464 -->

-Description -Définit l'attribut gamma manuel sous RK3588

<!-- Source EN PDF p.323; unit 3465 -->

Définition

<!-- Source EN PDF p.323; unit 3466 -->

```text
 typedef struct Agamma_api_manualV30_s {
    bool     Gamma_en;
    uint16_t Gamma_out_offset;
    uint16_t Gamma_curve[CALIBDB_AGAMMA_KNOTS_NUM_V30];
 } Agamma_api_manualV30_t;
```

<!-- Source EN PDF p.323; unit 3467 -->

Membre

<!-- Source EN PDF p.323; unit 3468 -->

| Nom du membre | Descriptif |
|---|---|
| Gamma_en | Fonction de commutation |
| Gamma_out_offset | Coefficient manuel de correction de la courbe de gamma, plage de valeurs [-2048, 2048], valeur par défaut 0, précision 1. |
| Gamma_curve | Courbe manuelle de gamma, plage de valeurs [0,4095], précision 1 |

<!-- Source EN PDF p.323; unit 3469 -->

9.11.5.6  rk_aiq_gamma_attrV21_t

<!-- Source EN PDF p.323; unit 3470 -->

-Description -Définit l'attribut Gamma sur le RK356x

<!-- Source EN PDF p.323; unit 3471 -->

Définition

<!-- Source EN PDF p.323; unit 3472 -->

```text
 typedef struct rk_aiq_gamma_attrV21_s {
    rk_aiq_gamma_op_mode_t mode;
    Agamma_api_manualV21_t stManual;
    Agamma_api_Fast_t      stFast;
 } rk_aiq_gamma_attrV21_t;
```

<!-- Source EN PDF p.323; unit 3473 -->

Membre

<!-- Source EN PDF p.324; unit 3474 -->

| Nom du membre | Descriptif |
|---|---|
| mode | Modèle d'API |
| stManual | Paramètre manuel Gamma |
| stFast | Paramètre en mode rapide |

<!-- Source EN PDF p.324; unit 3475 -->

9.11.5.7  rk_aiq_gamma_attrV30_t

<!-- Source EN PDF p.324; unit 3476 -->

-Description -Définit l'attribut Gamma sous RK3588

<!-- Source EN PDF p.324; unit 3477 -->

Définition

<!-- Source EN PDF p.324; unit 3478 -->

```text
 typedef struct rk_aiq_gamma_attrV30_s {
    rk_aiq_gamma_op_mode_t mode;
    Agamma_api_manualV30_t stManual;
    Agamma_api_Fast_t      stFast;
 } rk_aiq_gamma_attrV30_t;
```

<!-- Source EN PDF p.324; unit 3479 -->

Membre

<!-- Source EN PDF p.324; unit 3480 -->

| Nom du membre | Descriptif |
|---|---|
| mode | Schéma de l'API |
| stManual | Paramètre manuel Gamma |
| stFast | Paramètres du mode rapide |

<!-- Source EN PDF p.324; unit 3481 -->

9.11.5.8  rk_aiq_gamma_attr_t

<!-- Source EN PDF p.324; unit 3482 -->

-Description -Définition de la propriété Gamma

<!-- Source EN PDF p.324; unit 3483 -->

Définition

<!-- Source EN PDF p.324; unit 3484 -->

```text
 typedef struct rk_aiq_gamma_attr_s {
     rk_aiq_uapi_sync_t     sync;
     rk_aiq_gamma_attrV21_t atrrV21;
     rk_aiq_gamma_attrV30_t atrrV30;
 } rk_aiq_gamma_attr_t;
```

<!-- Source EN PDF p.324; unit 3485 -->

Membre

<!-- Source EN PDF p.325; unit 3486 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| atrrV21 | puce RK356x sous attribut gamma manuel |
| atrrV30 | puce RK3588 sous attribut gamma manuel |

<!-- Source EN PDF p.325; unit 3487 -->

### 9.12 CCM {#912---ccm}

<!-- Source EN PDF p.325; unit 3488 -->

#### 9.12.1 Description de la caractéristique {#9121--description-of-the-feature}

<!-- Source EN PDF p.325; unit 3489 -->

Le module CCM (Color Correction Matrix) effectue le traitement de la correction de couleur sur les images.

<!-- Source EN PDF p.325; unit 3490 -->

#### 9.12.2 Référence API au niveau des caractéristiques {#9122--feature-level-api-reference}

<!-- Source EN PDF p.325; unit 3491 -->

9.12.2.1  rk_aiq_uapi2_setCCMMode

<!-- Source EN PDF p.325; unit 3492 -->

- Description -Déterminez le mode d'exploitation CCM.

<!-- Source EN PDF p.325; unit 3493 -->

-Grammar

<!-- Source EN PDF p.325; unit 3494 -->

```text
 XCamReturn rk_aiq_uapi2_setCCMMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.325; unit 3495 -->

-Paramètres

<!-- Source EN PDF p.325; unit 3496 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mode | mode de fonctionnement; plage de valeurs: {OP_AUTO, OP_MANUAL} | Entrée |

<!-- Source EN PDF p.325; unit 3497 -->

Valeur de retour

<!-- Source EN PDF p.325; unit 3498 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.325; unit 3499 -->

[Exigences]

<!-- Source EN PDF p.325; unit 3500 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.325; unit 3501 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.325; unit 3502 -->

-Exemple

<!-- Source EN PDF p.326; unit 3503 -->

Se référer à "sample_set_ccm_manual" / "sample_set_ccm_auto" dans sample_accm_module.cpp pour définir le mode manuel/automatique.

<!-- Source EN PDF p.326; unit 3504 -->

9.12.2.2  rk_aiq_uapi2_getCCMMode

<!-- Source EN PDF p.326; unit 3505 -->

Description Obtenir le mode d'exploitation CCM.

<!-- Source EN PDF p.326; unit 3506 -->

-Grammar

<!-- Source EN PDF p.326; unit 3507 -->

```text
 XCamReturn rk_aiq_uapi2_getCCMMode(const rk_aiq_sys_ctx_t* ctx, opMode_t *mode);
```

<!-- Source EN PDF p.326; unit 3508 -->

-Paramètres

<!-- Source EN PDF p.326; unit 3509 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mode | mode de fonctionnement; plage de valeurs: {OP_AUTO, OP_MANUAL} | Sortie |

<!-- Source EN PDF p.326; unit 3510 -->

Valeur de retour

<!-- Source EN PDF p.326; unit 3511 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.326; unit 3512 -->

[Exigences]

<!-- Source EN PDF p.326; unit 3513 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.326; unit 3514 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.326; unit 3515 -->

-Exemple

<!-- Source EN PDF p.326; unit 3516 -->

Pour le mode de travail, se référer à "sample_get_ccm_mode" dans sample_accm_module.cpp.

<!-- Source EN PDF p.326; unit 3517 -->

9.12.2.3  rk_aiq_uapi2_setMCcCoef

<!-- Source EN PDF p.326; unit 3518 -->

-Description -Définissez la matrice CCM en mode manuel, y compris la matrice de correction des couleurs et l'offset de canal R/G/B.

<!-- Source EN PDF p.326; unit 3519 -->

-Grammar

<!-- Source EN PDF p.326; unit 3520 -->

```text
 XCamReturn rk_aiq_uapi2_setMCcCoef(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_ccm_matrix_t *mccm);
```

<!-- Source EN PDF p.326; unit 3521 -->

-Paramètres

<!-- Source EN PDF p.327; unit 3522 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mccm | Matrice CCM en mode manuel, y compris la matrice de correction des couleurs et le décalage R/G/B | Entrée |

<!-- Source EN PDF p.327; unit 3523 -->

Valeur de retour

<!-- Source EN PDF p.327; unit 3524 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.327; unit 3525 -->

[Exigences]

<!-- Source EN PDF p.327; unit 3526 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.327; unit 3527 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.327; unit 3528 -->

-Exemple

<!-- Source EN PDF p.327; unit 3529 -->

Se référer à "sample_set_ccm_manual_matrix" dans sample_accm_module.cpp pour configurer une matrice CCM manuelle.

<!-- Source EN PDF p.327; unit 3530 -->

9.12.2.4  rk_aiq_uapi2_getMCcCoef

<!-- Source EN PDF p.327; unit 3531 -->

-Description - Acquérir la matrice CCM, y compris la matrice de correction des couleurs et le décalage R/G/B canal.

<!-- Source EN PDF p.327; unit 3532 -->

-Grammar

<!-- Source EN PDF p.327; unit 3533 -->

```text
 XCamReturn rk_aiq_uapi2_getMCcCoef(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_ccm_matrix_t *mccm);
```

<!-- Source EN PDF p.327; unit 3534 -->

-Paramètres

<!-- Source EN PDF p.327; unit 3535 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mccm | Matrice CCM, y compris la matrice de correction des couleurs et le décalage entre les canaux R/G/B | Sortie |

<!-- Source EN PDF p.327; unit 3536 -->

Valeur de retour

<!-- Source EN PDF p.327; unit 3537 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.328; unit 3538 -->

[Exigences]

<!-- Source EN PDF p.328; unit 3539 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.328; unit 3540 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.328; unit 3541 -->

-Exemple

<!-- Source EN PDF p.328; unit 3542 -->

Consultez « sample_get_ccm_manual_matrix » dans sample_accm_module.cpp pour obtenir la matrice CCM.

<!-- Source EN PDF p.328; unit 3543 -->

9.12.2.5  rk_aiq_uapi2_getACcmSat

<!-- Source EN PDF p.328; unit 3544 -->

Description Obtenir la saturation CCM en mode automatique.

<!-- Source EN PDF p.328; unit 3545 -->

-Grammar

<!-- Source EN PDF p.328; unit 3546 -->

```text
 XCamReturn rk_aiq_uapi2_getACcmSat(const rk_aiq_sys_ctx_t* ctx,  float
 *finalsat);
```

<!-- Source EN PDF p.328; unit 3547 -->

-Paramètres

<!-- Source EN PDF p.328; unit 3548 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| finale | Saturation, mode manuel est 0 | Sortie |

<!-- Source EN PDF p.328; unit 3549 -->

Valeur de retour

<!-- Source EN PDF p.328; unit 3550 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.328; unit 3551 -->

[Exigences]

<!-- Source EN PDF p.328; unit 3552 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.328; unit 3553 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.328; unit 3554 -->

-Exemple

<!-- Source EN PDF p.328; unit 3555 -->

Se référer à "sample_get_accm_sat" en sample_accm_module.cpp pour la saturation CCM en mode automatique.

<!-- Source EN PDF p.328; unit 3556 -->

9.12.2.6  rk_aiq_uapi2_getACcmMatrixName

<!-- Source EN PDF p.328; unit 3557 -->

Description Obtenir le nom de la matrice CCM en mode automatique.

<!-- Source EN PDF p.328; unit 3558 -->

-Grammar

<!-- Source EN PDF p.328; unit 3559 -->

```text
 XCamReturn rk_aiq_uapi2_getACcmMatrixName(const rk_aiq_sys_ctx_t* ctx, char
 **ccm_name);
```

<!-- Source EN PDF p.329; unit 3560 -->

-Paramètres

<!-- Source EN PDF p.329; unit 3561 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| ccm_name | Nom de la matrice CCM | Sortie |

<!-- Source EN PDF p.329; unit 3562 -->

Valeur de retour

<!-- Source EN PDF p.329; unit 3563 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.329; unit 3564 -->

[Exigences]

<!-- Source EN PDF p.329; unit 3565 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.329; unit 3566 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.329; unit 3567 -->

-Exemple

<!-- Source EN PDF p.329; unit 3568 -->

Se référer à "sample_get_accm_matrix_name" dans sample_accm_module.cpp pour obtenir la saturation CCM en mode automatique.

<!-- Source EN PDF p.329; unit 3569 -->

#### 9.12.3 Types de données API au niveau fonctionnel {#9123--functional-level-api-data-types}

<!-- Source EN PDF p.329; unit 3570 -->

9.12.3.1  opMode_t

<!-- Source EN PDF p.329; unit 3571 -->

-Description -Définition du mode d'exploitation CCM.

<!-- Source EN PDF p.329; unit 3572 -->

Définition

<!-- Source EN PDF p.329; unit 3573 -->

```text
 typedef enum opMode_e {
     OP_AUTO = 0,
     OP_MANUAL = 1,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.329; unit 3574 -->

Membre

<!-- Source EN PDF p.329; unit 3575 -->

| Nom du membre | Descriptif |
|---|---|
| OP_AUTO | Mode automatique |
| OP_MANUAL | Mode manuel |
| OP_INVAL | Valeur non valable |

<!-- Source EN PDF p.330; unit 3576 -->

9.12.3.2  rk_aiq_ccm_matrix_t

<!-- Source EN PDF p.330; unit 3577 -->

Description Définition de la matrice CCM.

<!-- Source EN PDF p.330; unit 3578 -->

Définition

<!-- Source EN PDF p.330; unit 3579 -->

```text
 typedef struct rk_aiq_ccm_matrix_s {
     float  ccMatrix[9];
     float  ccOffsets[3];
 } rk_aiq_ccm_matrix_t;
```

<!-- Source EN PDF p.330; unit 3580 -->

Membre

<!-- Source EN PDF p.330; unit 3581 -->

| Nom du membre | Descriptif |
|---|---|
| ccMatrix | matrice de correction de couleur en mode manuel; plage de valeurs: [-8, 7.992] |
| ccOffsets | Décompressé des composants RGB en mode manuel; plage de valeurs: [4096, 4095] |

<!-- Source EN PDF p.330; unit 3582 -->

#### 9.12.4 Référence API au niveau du module {#9124--module-level-api-reference}

<!-- Source EN PDF p.330; unit 3583 -->

9.12.4.1  rk_aiq_user_api2_accm_v2_SetAttrib

<!-- Source EN PDF p.330; unit 3584 -->

-Désignation -Définir les propriétés CCM.

<!-- Source EN PDF p.330; unit 3585 -->

-Grammar

<!-- Source EN PDF p.330; unit 3586 -->

```text
 XCamReturn
 rk_aiq_user_api2_accm_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ccm_attrib_t attr);
```

<!-- Source EN PDF p.330; unit 3587 -->

-Paramètres

<!-- Source EN PDF p.330; unit 3588 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Les paramètres de propriété de CCM | Entrée |

<!-- Source EN PDF p.330; unit 3589 -->

Valeur de retour

<!-- Source EN PDF p.330; unit 3590 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.331; unit 3591 -->

[Exigences]

<!-- Source EN PDF p.331; unit 3592 -->

En-têtes : rk_aiq_user_api2_accm.h, rk_aiq_uapi_accm_int.h

<!-- Source EN PDF p.331; unit 3593 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.331; unit 3594 -->

-Exemple

<!-- Source EN PDF p.331; unit 3595 -->

Se référer à "sample_ccm_setCcmAttr" dans sample_accm_module.cpp pour définir les propriétés CCM.

<!-- Source EN PDF p.331; unit 3596 -->

9.12.4.2  rk_aiq_user_api2_accm_GetAttrib

<!-- Source EN PDF p.331; unit 3597 -->

Description Obtenir les propriétés CCM.

<!-- Source EN PDF p.331; unit 3598 -->

-Grammar

<!-- Source EN PDF p.331; unit 3599 -->

```text
 XCamReturn
 rk_aiq_user_api2_accm_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ccm_attrib_t *attr);
```

<!-- Source EN PDF p.331; unit 3600 -->

-Paramètres

<!-- Source EN PDF p.331; unit 3601 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres du CCM | Sortie |

<!-- Source EN PDF p.331; unit 3602 -->

Valeur de retour

<!-- Source EN PDF p.331; unit 3603 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.331; unit 3604 -->

[Exigences]

<!-- Source EN PDF p.331; unit 3605 -->

En-têtes : rk_aiq_user_api2_accm.h, rk_aiq_uapi_accm_int.h

<!-- Source EN PDF p.331; unit 3606 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.331; unit 3607 -->

-Exemple

<!-- Source EN PDF p.331; unit 3608 -->

Pour obtenir les attributs CCM, consultez « sample_ccm_getCcmAttr » dans sample_accm_module.cpp.

<!-- Source EN PDF p.331; unit 3609 -->

9.12.4.3  rk_aiq_user_api2_accm_QueryCcmInfo

<!-- Source EN PDF p.331; unit 3610 -->

- Description - Demande d'information sur le CCM.

<!-- Source EN PDF p.331; unit 3611 -->

-Grammar

<!-- Source EN PDF p.332; unit 3612 -->

```text
 XCamReturn
 rk_aiq_user_api2_accm_QueryCcmInfo(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ccm_querry_info_t *ccm_querry_info);
```

<!-- Source EN PDF p.332; unit 3613 -->

-Paramètres

<!-- Source EN PDF p.332; unit 3614 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| ccm_querry_info | Contenu de la requête CCM | Sortie |

<!-- Source EN PDF p.332; unit 3615 -->

Valeur de retour

<!-- Source EN PDF p.332; unit 3616 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.332; unit 3617 -->

[Exigences]

<!-- Source EN PDF p.332; unit 3618 -->

En-têtes : rk_aiq_user_api2_accm.h, rk_aiq_uapi_accm_int.h

<!-- Source EN PDF p.332; unit 3619 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.332; unit 3620 -->

-Exemple

<!-- Source EN PDF p.332; unit 3621 -->

Consultez « sample_query_ccm_info » dans sample_accm_module.cpp pour obtenir des renseignements sur le CCM.

<!-- Source EN PDF p.332; unit 3622 -->

#### 9.12.5 Types de données API au niveau du module {#9125--module-level-api-data-types}

<!-- Source EN PDF p.332; unit 3623 -->

9.12.5.1  rk_aiq_ccm_op_mode_t

<!-- Source EN PDF p.332; unit 3624 -->

-Description -Définition du mode d'exploitation CCM.

<!-- Source EN PDF p.332; unit 3625 -->

Définition

<!-- Source EN PDF p.332; unit 3626 -->

```text
 typedef enum rk_aiq_ccm_op_mode_s {
     RK_AIQ_CCM_MODE_INVALID                     = 0,
     RK_AIQ_CCM_MODE_MANUAL                      = 1,
     RK_AIQ_CCM_MODE_AUTO                        = 2,
     RK_AIQ_CCM_MODE_MAX
 } rk_aiq_ccm_op_mode_t;
```

<!-- Source EN PDF p.332; unit 3627 -->

Membre

<!-- Source EN PDF p.333; unit 3628 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_CCM_MODE_INVALID | Mode CCM non valide |
| RK_AIQ_CCM_MODE_MANUAL | Mode manuel CCM |
| RK_AIQ_CCM_MODE_AUTO | Mode automatique CCM |

<!-- Source EN PDF p.333; unit 3629 -->

9.12.5.2  rk_aiq_ccm_mccm_attrib_t

<!-- Source EN PDF p.333; unit 3630 -->

Description Définition des propriétés CCM manuelles.

<!-- Source EN PDF p.333; unit 3631 -->

Définition

<!-- Source EN PDF p.333; unit 3632 -->

```text
 typedef struct rk_aiq_ccm_mccm_attrib_s {
     float  ccMatrix[9];
     float  ccOffsets[3];
     float  y_alpha_curve[17];
     float low_bound_pos_bit;
 } rk_aiq_ccm_mccm_attrib_t;
```

<!-- Source EN PDF p.333; unit 3633 -->

Membre

<!-- Source EN PDF p.333; unit 3634 -->

| Nom du membre | Descriptif |
|---|---|
| ccMatrix | matrice de correction des couleurs; plage de valeurs: [-8, 7.992] |
| ccOffsets | Dépassement de l ' élément RGB; plage de valeurs: [4096, 4095] |
| y_alpha_curve | Configuration d'intensité de la courbe de correction de l'intensité de couleur liée à la luminosité du pixel (12bit). Valeurs valides : [0x0, 0x400], 0x400 indique 1 fois l'intensité, 0x0 indique aucune correction |
| low_bound_pos_bit | La plage de luminosité du point d'inflexion de la courbe de réglage de la luminosité du pixel (12bit) est [0, 2^low_bound_pos_bit] et [4095-2^low_bound_pos_bit, 4095]. Valeurs valides : [0,10] |

<!-- Source EN PDF p.333; unit 3635 -->

9.12.5.3  rk_aiq_ccm_color_inhibition_t

<!-- Source EN PDF p.333; unit 3636 -->

-Description -Définissez le niveau de suppression de couleur CCM.

<!-- Source EN PDF p.333; unit 3637 -->

Définition

<!-- Source EN PDF p.334; unit 3638 -->

```text
 typedef struct rk_aiq_ccm_color_inhibition_s {
     float sensorGain[RK_AIQ_ACCM_COLOR_GAIN_NUM];
     float level[RK_AIQ_ACCM_COLOR_GAIN_NUM];
 } rk_aiq_ccm_color_inhibition_t;
```

<!-- Source EN PDF p.334; unit 3639 -->

Membre

<!-- Source EN PDF p.334; unit 3640 -->

| Nom du membre | Descriptif |
|---|---|
| sensorGain | Composante du gain d'exposition |
| niveau | niveau de suppression des couleurs; plage de valeurs : [0,100]; valeur par défaut est 0 |

<!-- Source EN PDF p.334; unit 3641 -->

9.12.5.4  rk_aiq_ccm_color_saturation_t

<!-- Source EN PDF p.334; unit 3642 -->

Description Définition du niveau de saturation de couleur CCM automatique.

<!-- Source EN PDF p.334; unit 3643 -->

Définition

<!-- Source EN PDF p.334; unit 3644 -->

```text
 typedef struct rk_aiq_ccm_color_saturation_s {
     float sensorGain[RK_AIQ_ACCM_COLOR_GAIN_NUM];
     float level[RK_AIQ_ACCM_COLOR_GAIN_NUM];
 } rk_aiq_ccm_color_saturation_t;
```

<!-- Source EN PDF p.334; unit 3645 -->

Membre

<!-- Source EN PDF p.334; unit 3646 -->

| Nom du membre | Descriptif |
|---|---|
| sensorGain | Composante du gain d'exposition |
| niveau | niveau de saturation de couleur; plage de valeurs: [0,100]; valeur par défaut est 100 |

<!-- Source EN PDF p.334; unit 3647 -->

9.12.5.5  rk_aiq_ccm_accm_attrib_t

<!-- Source EN PDF p.334; unit 3648 -->

Description Définition des propriétés automatiques CCM.

<!-- Source EN PDF p.334; unit 3649 -->

Définition

<!-- Source EN PDF p.334; unit 3650 -->

```text
 typedef struct rk_aiq_ccm_accm_attrib_s {
     rk_aiq_ccm_color_inhibition_t color_inhibition;
     rk_aiq_ccm_color_saturation_t color_saturation;
 } rk_aiq_ccm_accm_attrib_t;
```

<!-- Source EN PDF p.334; unit 3651 -->

Membre

<!-- Source EN PDF p.335; unit 3652 -->

| Nom du membre | Descriptif |
|---|---|
| color_inhibition | Niveau de suppression de couleur CCM |
| color_saturation | Niveau de saturation de couleur CCM |

<!-- Source EN PDF p.335; unit 3653 -->

9.12.5.6  rk_aiq_ccm_attrib_t

<!-- Source EN PDF p.335; unit 3654 -->

Description Définition des propriétés CCM.

<!-- Source EN PDF p.335; unit 3655 -->

Définition

<!-- Source EN PDF p.335; unit 3656 -->

```text
 typedef struct rk_aiq_ccm_attrib_s {
     rk_aiq_uapi_sync_t sync;
     bool byPass;
     rk_aiq_ccm_op_mode_t mode;
     rk_aiq_ccm_mccm_attrib_t stManual;
     rk_aiq_ccm_accm_attrib_t stAuto;
     CalibDbV2_Ccm_Para_V2_t stTool;
 } rk_aiq_ccm_attrib_t;
```

<!-- Source EN PDF p.335; unit 3657 -->

Membre

<!-- Source EN PDF p.335; unit 3658 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Signaux synchrones/synchrones, voir la description de définition de rk_aiq_uapi_sync_t, voir la section **Aperçu/Description de l'API" |
| byPass | Passer le traitement des modules; true skip CCM, fausse CCC activer |
| mode | sélection du mode de travail; plage de valeurs: {RK_AIQ_CCM_MODE_MANUAL, RK_AIQ_CCM_MODE_AUTO}, qui indique le mode manuel et automatique |
| stManual | Configuration du paramètre de propriété en mode manuel |
| stAuto | Configuration automatique des paramètres de propriété en mode |
| stTool | Configuration du paramètre en mode outil, pas besoin de configurer |

<!-- Source EN PDF p.335; unit 3659 -->

9.12.5.7  rk_aiq_ccm_querry_info_t

<!-- Source EN PDF p.335; unit 3660 -->

-Description -Définition des informations de recherche CCM

<!-- Source EN PDF p.335; unit 3661 -->

Définition

<!-- Source EN PDF p.336; unit 3662 -->

```text
 typedef struct rk_aiq_ccm_querry_info_s {
     bool ccm_en;
     float  ccMatrix[9];
     float  ccOffsets[3];
     float  y_alpha_curve[CCM_CURVE_DOT_NUM];
     float low_bound_pos_bit;
     float color_inhibition_level;
     float color_saturation_level;
     float finalSat;
     char  ccmname1[25];
     char  ccmname2[25];
 } rk_aiq_ccm_querry_info_t;
```

<!-- Source EN PDF p.336; unit 3663 -->

Membre

<!-- Source EN PDF p.336; unit 3664 -->

| Nom du membre | Descriptif |
|---|---|
| ccm_en | CCM activé true activé, faux non activé |
| ccMatrix | Matrice de correction effective CCM; plage de valeurs: [-8.7.992] |
| ccOffsets | Compensation effective des composantes RGB; plage de valeurs: [4096,4095] |
| y_alpha_curve | Configuration d'intensité de la courbe de correction de l'intensité de couleur liée à la luminosité du pixel (12bit). Plage de valeurs : [0x0, 0x400]. 0x400 indique 1 fois l'intensité, et 0x0 indique aucune correction |
| low_bound_pos_bit | La plage de luminosité du point d'inflexion de la courbe de réglage de la luminosité du pixel (12bit) est [0, 2^low_bound_pos_bit] et [4095-2^low_bound_pos_bit, 4095]. Valeurs valides : [0,10] |
| color_inhibition_level | Niveau de suppression de couleur CCM (mode automatique seulement) |
| color_saturation_level | Niveau de saturation de couleur CCM (mode automatique seulement) |
| finalSat | Valeur de saturation correspondant à la matrice courante (seul le mode automatique est pris en charge) |
| ccmname1 | Nom de la matrice d'étalonnage utilisée pour interpoler le calcul de la matrice courante (mode automatique seulement) |
| Nom de domaine | Nom de la matrice d'étalonnage utilisée pour interpoler le calcul de la matrice courante (mode automatique seulement) |

<!-- Source EN PDF p.337; unit 3665 -->

### 9.13 3DLUT {#913---3dlut}

<!-- Source EN PDF p.337; unit 3666 -->

#### 9.13.1 Description de la caractéristique {#9131--description-of-the-feature}

<!-- Source EN PDF p.337; unit 3667 -->

Le module 3DLUT (3D de recherche) effectue la cartographie en couleurs des images dans l'espace RGB.

<!-- Source EN PDF p.337; unit 3668 -->

#### 9.13.2 Référence API de niveau fonctionnel {#9132--functional-level-api-reference}

<!-- Source EN PDF p.337; unit 3669 -->

9.13.2.1  rk_aiq_uapi2_setLut3dMode

<!-- Source EN PDF p.337; unit 3670 -->

- Description -Déterminez le mode d'exploitation 3DLUT.

<!-- Source EN PDF p.337; unit 3671 -->

-Grammar

<!-- Source EN PDF p.337; unit 3672 -->

```text
 XCamReturn rk_aiq_uapi2_setLut3dMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.337; unit 3673 -->

-Paramètres

<!-- Source EN PDF p.337; unit 3674 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mode | mode de fonctionnement; plage de valeurs: {OP_AUTO, OP_MANUAL} | Entrée |

<!-- Source EN PDF p.337; unit 3675 -->

Valeur de retour

<!-- Source EN PDF p.337; unit 3676 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.337; unit 3677 -->

[Exigences]

<!-- Source EN PDF p.337; unit 3678 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.337; unit 3679 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.337; unit 3680 -->

-Exemple

<!-- Source EN PDF p.337; unit 3681 -->

Se référer à "sample_set_a3dlut_manual" / "sample_set_a3dlut_auto" dans sample_a3dlut_module.cpp pour définir le mode manuel/automatique.

<!-- Source EN PDF p.337; unit 3682 -->

9.13.2.2  rk_aiq_uapi2_getLut3dMode

<!-- Source EN PDF p.337; unit 3683 -->

Description Obtenir le mode de travail 3DLUT.

<!-- Source EN PDF p.337; unit 3684 -->

-Grammar

<!-- Source EN PDF p.338; unit 3685 -->

```text
 XCamReturn rk_aiq_uapi2_getLut3dMode(const rk_aiq_sys_ctx_t* ctx, opMode_t
 *mode);
```

<!-- Source EN PDF p.338; unit 3686 -->

-Paramètres

<!-- Source EN PDF p.338; unit 3687 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mode | Mode de travail | Sortie |

<!-- Source EN PDF p.338; unit 3688 -->

Valeur de retour

<!-- Source EN PDF p.338; unit 3689 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.338; unit 3690 -->

[Exigences]

<!-- Source EN PDF p.338; unit 3691 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.338; unit 3692 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.338; unit 3693 -->

-Exemple

<!-- Source EN PDF p.338; unit 3694 -->

Se référer à "sample_get_a3dlut_mode" dans sample_a3dlut_module.cpp pour définir le mode manuel/automatique.

<!-- Source EN PDF p.338; unit 3695 -->

9.13.2.3  rk_aiq_uapi2_setM3dLut

<!-- Source EN PDF p.338; unit 3696 -->

- Description Installez une table de recherche 3D manuelle 3DLUT.

<!-- Source EN PDF p.338; unit 3697 -->

-Grammar

<!-- Source EN PDF p.338; unit 3698 -->

```text
 XCamReturn rk_aiq_uapi2_setM3dLut(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_lut3d_table_t *mlut);
```

<!-- Source EN PDF p.338; unit 3699 -->

-Paramètres

<!-- Source EN PDF p.338; unit 3700 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mlut | Table de recherche 3D | Entrée |

<!-- Source EN PDF p.338; unit 3701 -->

Valeur de retour

<!-- Source EN PDF p.338; unit 3702 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.339; unit 3703 -->

[Exigences]

<!-- Source EN PDF p.339; unit 3704 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.339; unit 3705 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.339; unit 3706 -->

-Exemple

<!-- Source EN PDF p.339; unit 3707 -->

Reportez-vous à la "sample_set_a3dlut_manual_lut" de sample_a3dlut_module.cpp pour configurer la table de recherche 3D manuelle 3DLUT.

<!-- Source EN PDF p.339; unit 3708 -->

9.13.2.4  rk_aiq_uapi2_getM3dLut

<!-- Source EN PDF p.339; unit 3709 -->

-Description Obtenir la table de recherche 3DLUT 3D.

<!-- Source EN PDF p.339; unit 3710 -->

-Grammar

<!-- Source EN PDF p.339; unit 3711 -->

```text
 XCamReturn rk_aiq_uapi2_getM3dLut(const rk_aiq_sys_ctx_t* ctx,
  rk_aiq_lut3d_table_t *mlut);
```

<!-- Source EN PDF p.339; unit 3712 -->

-Paramètres

<!-- Source EN PDF p.339; unit 3713 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| mlut | Table de recherche 3D | Sortie |

<!-- Source EN PDF p.339; unit 3714 -->

Valeur de retour

<!-- Source EN PDF p.339; unit 3715 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.339; unit 3716 -->

[Exigences]

<!-- Source EN PDF p.339; unit 3717 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.339; unit 3718 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.339; unit 3719 -->

-Exemple

<!-- Source EN PDF p.339; unit 3720 -->

Voir "sample_get_a3dlut_lut" dans sample_a3dlut_module.cpp pour les tables de recherche 3DLUT 3D.

<!-- Source EN PDF p.339; unit 3721 -->

9.13.2.5  rk_aiq_uapi2_getA3dLutStrth

<!-- Source EN PDF p.339; unit 3722 -->

-Description Obtenir 3DLUT pour ajuster l'intensité.

<!-- Source EN PDF p.339; unit 3723 -->

-Grammar

<!-- Source EN PDF p.339; unit 3724 -->

```text
 XCamReturn rk_aiq_uapi2_getA3dLutStrth(const rk_aiq_sys_ctx_t* ctx, float alpha);
```

<!-- Source EN PDF p.340; unit 3725 -->

-Paramètres

<!-- Source EN PDF p.340; unit 3726 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| alpha | Intensité de modulation 3DLUT | Sortie |

<!-- Source EN PDF p.340; unit 3727 -->

Valeur de retour

<!-- Source EN PDF p.340; unit 3728 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.340; unit 3729 -->

[Exigences]

<!-- Source EN PDF p.340; unit 3730 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.340; unit 3731 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.340; unit 3732 -->

-Exemple

<!-- Source EN PDF p.340; unit 3733 -->

Voir "sample_get_a3dlut_strength" dans sample_a3dlut_module.cpp pour l'intensité de réglage 3DLUT.

<!-- Source EN PDF p.340; unit 3734 -->

9.13.2.6  rk_aiq_uapi2_getA3dLutName

<!-- Source EN PDF p.340; unit 3735 -->

-Description Obtenir le nom de la table 3DLUT en mode automatique.

<!-- Source EN PDF p.340; unit 3736 -->

-Grammar

<!-- Source EN PDF p.340; unit 3737 -->

```text
 XCamReturn rk_aiq_uapi2_getA3dLutName(const rk_aiq_sys_ctx_t* ctx, char *name);
```

<!-- Source EN PDF p.340; unit 3738 -->

-Paramètres

<!-- Source EN PDF p.340; unit 3739 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| nom | Nom de la table 3DLUT | Sortie |

<!-- Source EN PDF p.340; unit 3740 -->

Valeur de retour

<!-- Source EN PDF p.340; unit 3741 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.340; unit 3742 -->

[Exigences]

<!-- Source EN PDF p.340; unit 3743 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.341; unit 3744 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.341; unit 3745 -->

-Exemple

<!-- Source EN PDF p.341; unit 3746 -->

Reportez-vous à "sample_get_a3dlut_lutname" dans sample_a3dlut_module.cpp pour obtenir le nom de la table 3DLUT en mode automatique.

<!-- Source EN PDF p.341; unit 3747 -->

#### 9.13.3 Types de données d'API au niveau fonctionnel {#9133--functional-level-api-data-types}

<!-- Source EN PDF p.341; unit 3748 -->

9.13.3.1  opMode_t

<!-- Source EN PDF p.341; unit 3749 -->

Description Définition du mode d'exploitation 3DLUT.

<!-- Source EN PDF p.341; unit 3750 -->

Définition

<!-- Source EN PDF p.341; unit 3751 -->

```text
 typedef enum opMode_e {
     OP_AUTO = 0,
     OP_MANUALl = 1,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.341; unit 3752 -->

Membre

<!-- Source EN PDF p.341; unit 3753 -->

| Nom du membre | Descriptif |
|---|---|
| OP_AUTO | Mode automatique |
| OP_MANUALl | Mode manuel |
| OP_INVAL | Valeur non valable |

<!-- Source EN PDF p.341; unit 3754 -->

9.13.3.2  rk_aiq_lut3d_table_t

<!-- Source EN PDF p.341; unit 3755 -->

Description Définition d'une table de recherche 3DLUT 3D.

<!-- Source EN PDF p.341; unit 3756 -->

Définition

<!-- Source EN PDF p.341; unit 3757 -->

```text
 typedef struct rk_aiq_lut3d_table_s{
     unsigned short look_up_table_r[729];
     unsigned short look_up_table_g[729];
     unsigned short look_up_table_b[729];
 } rk_aiq_lut3d_table_t;
```

<!-- Source EN PDF p.341; unit 3758 -->

Membre

<!-- Source EN PDF p.342; unit 3759 -->

| Nom du membre | Descriptif |
|---|---|
| look_up_table_r | Table de recherche R canal en mode manuel; plage de valeurs: [0x0, 0x3ff] |
| look_up_table_g | Table de recherche de canal G en mode manuel; plage de valeurs : [0x0, 0xfff] |
| look_up_table_b | Tableau de recherche B-canal en mode manuel; plage de valeurs : [0x0, 0x3ff] |

<!-- Source EN PDF p.342; unit 3760 -->

#### 9.13.4 Référence API au niveau du module {#9134--module-level-api-reference}

<!-- Source EN PDF p.342; unit 3761 -->

9.13.4.1  rk_aiq_user_api2_a3dlut_SetAttrib

<!-- Source EN PDF p.342; unit 3762 -->

- Description -Définir la propriété 3DLUT.

<!-- Source EN PDF p.342; unit 3763 -->

-Grammar

<!-- Source EN PDF p.342; unit 3764 -->

```text
 XCamReturn rk_aiq_user_api2_a3dlut_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lut3d_attrib_t attr);
```

<!-- Source EN PDF p.342; unit 3765 -->

-Paramètres

<!-- Source EN PDF p.342; unit 3766 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres 3DLUT | Entrée |

<!-- Source EN PDF p.342; unit 3767 -->

Valeur de retour

<!-- Source EN PDF p.342; unit 3768 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.342; unit 3769 -->

[Exigences]

<!-- Source EN PDF p.342; unit 3770 -->

En-têtes : rk_aiq_user_api2_a3dlut.h, rk_aiq_uapi_a3dlut_int.h

<!-- Source EN PDF p.342; unit 3771 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.342; unit 3772 -->

-Exemple

<!-- Source EN PDF p.342; unit 3773 -->

Reportez-vous à "sample_3dlut_set3dlutAttr" dans sample_a3dlut_module.cpp pour définir l'attribut 3DLUT.

<!-- Source EN PDF p.343; unit 3774 -->

9.13.4.2  rk_aiq_user_api2_a3dlut_GetAttrib

<!-- Source EN PDF p.343; unit 3775 -->

-Description Obtenir l'attribut 3DLUT.

<!-- Source EN PDF p.343; unit 3776 -->

-Grammar

<!-- Source EN PDF p.343; unit 3777 -->

```text
 XCamReturn
 rk_aiq_user_api2_a3dlut_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lut3d_attrib_t *attr);
```

<!-- Source EN PDF p.343; unit 3778 -->

-Paramètres

<!-- Source EN PDF p.343; unit 3779 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés des paramètres 3DLUT | Sortie |

<!-- Source EN PDF p.343; unit 3780 -->

Valeur de retour

<!-- Source EN PDF p.343; unit 3781 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.343; unit 3782 -->

[Exigences]

<!-- Source EN PDF p.343; unit 3783 -->

En-têtes : rk_aiq_user_api2_a3dlut.h, rk_aiq_uapi_a3dlut_int.h

<!-- Source EN PDF p.343; unit 3784 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.343; unit 3785 -->

-Exemple

<!-- Source EN PDF p.343; unit 3786 -->

Consultez "sample_3dlut_get3dlutAttr" etc. dans sample_a3dlut_module.cpp pour obtenir les attributs 3DLUT.

<!-- Source EN PDF p.343; unit 3787 -->

9.13.4.3  rk_aiq_user_api2_a3dlut_Query3dlutInfo

<!-- Source EN PDF p.343; unit 3788 -->

Description Obtenir des renseignements sur le 3DLUT.

<!-- Source EN PDF p.343; unit 3789 -->

-Grammar

<!-- Source EN PDF p.343; unit 3790 -->

```text
 XCamReturn
 rk_aiq_user_api2_a3dlut_Query3dlutInfo(const RkAiqAlgoContext *ctx,
 rk_aiq_lut3d_querry_info_t *lut3d_querry_info );
```

<!-- Source EN PDF p.343; unit 3791 -->

-Paramètres

<!-- Source EN PDF p.344; unit 3792 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| lut3d_querry_info | Contenu de la requête 3DLUT | Sortie |

<!-- Source EN PDF p.344; unit 3793 -->

Valeur de retour

<!-- Source EN PDF p.344; unit 3794 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.344; unit 3795 -->

[Exigences]

<!-- Source EN PDF p.344; unit 3796 -->

En-têtes : rk_aiq_user_api2_a3dlut.h, rk_aiq_uapi_a3dlut_int.h

<!-- Source EN PDF p.344; unit 3797 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.344; unit 3798 -->

-Exemple

<!-- Source EN PDF p.344; unit 3799 -->

Pour obtenir des renseignements sur le 3DLUT, consultez la section « sample_query_a3dlut_info » de sample_a3dlut_module.cpp.

<!-- Source EN PDF p.344; unit 3800 -->

#### 9.13.5 Types de données API au niveau du module {#9135--module-level-api-data-types}

<!-- Source EN PDF p.344; unit 3801 -->

9.13.5.1  rk_aiq_lut3d_op_mode_t

<!-- Source EN PDF p.344; unit 3802 -->

-Description -Définition du mode d'exploitation 3DLUT

<!-- Source EN PDF p.344; unit 3803 -->

Définition

<!-- Source EN PDF p.344; unit 3804 -->

```text
 typedef enum rk_aiq_lut3d_op_mode_s {
     RK_AIQ_LUT3D_MODE_INVALID                     = 0,
     RK_AIQ_LUT3D_MODE_MANUAL                      = 1,
     RK_AIQ_LUT3D_MODE_AUTO                        = 2,
     RK_AIQ_LUT3D_MODE_MAX
 } rk_aiq_lut3d_op_mode_t;
```

<!-- Source EN PDF p.344; unit 3805 -->

Membre

<!-- Source EN PDF p.344; unit 3806 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_LUT3D_MODE_INVALID | Mode 3DLUT non valide |
| RK_AIQ_LUT3D_MODE_MANUAL | Mode manuel 3DLUT |
| RK_AIQ_LUT3D_MODE_AUTO | 3DLUT Mode Auto |

<!-- Source EN PDF p.345; unit 3807 -->

9.13.5.2  rk_aiq_lut3d_mlut3d_attrib_t

<!-- Source EN PDF p.345; unit 3808 -->

-Description -Définit les attributs 3DLUT manuels

<!-- Source EN PDF p.345; unit 3809 -->

Définition

<!-- Source EN PDF p.345; unit 3810 -->

```text
 typedef struct rk_aiq_lut3d_mlut3d_attrib_s {
     unsigned short look_up_table_r[729];
     unsigned short look_up_table_g[729];
     unsigned short look_up_table_b[729];
 } rk_aiq_lut3d_mlut3d_attrib_t;
```

<!-- Source EN PDF p.345; unit 3811 -->

Membre

<!-- Source EN PDF p.345; unit 3812 -->

| Nom du membre | Descriptif |
|---|---|
| look_up_table_r | Table de recherche R canal en mode manuel; plage de valeurs: [0x0, 0x3ff] |
| look_up_table_g | Table de recherche de canal G en mode manuel; plage de valeurs : [0x0, 0xfff] |
| look_up_table_b | Tableau de recherche B-canal en mode manuel; plage de valeurs : [0x0, 0x3ff] |

<!-- Source EN PDF p.345; unit 3813 -->

9.13.5.3  rk_aiq_lut3d_attrib_t

<!-- Source EN PDF p.345; unit 3814 -->

-Description -Définit les attributs 3DLUT

<!-- Source EN PDF p.345; unit 3815 -->

Définition

<!-- Source EN PDF p.345; unit 3816 -->

```text
 typedef struct rk_aiq_lut3d_attrib_s {
     rk_aiq_uapi_sync_t sync;
     bool byPass;
     rk_aiq_lut3d_op_mode_t mode;
     rk_aiq_lut3d_mlut3d_attrib_t stManual;
 } rk_aiq_lut3d_attrib_t;
```

<!-- Source EN PDF p.345; unit 3817 -->

Membre

<!-- Source EN PDF p.346; unit 3818 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Signaux synchrones/synchrones, voir la description de définition de rk_aiq_uapi_sync_t, voir la section **Aperçu/Description de l'API" |
| byPass | Passer le traitement de module; true skips 3DLUT, false 3DLUT permet |
| mode | sélection de mode de travail; plage de valeurs: {RK_AIQ_LUT3D_MODE_MANUAL, RK_AIQ_LUT3D_MODE_AUTO}, indiquant le mode manuel et automatique |
| stManual | Configuration du paramètre de propriété en mode manuel |

<!-- Source EN PDF p.346; unit 3819 -->

9.13.5.4  rk_aiq_lut3d_querry_info_t

<!-- Source EN PDF p.346; unit 3820 -->

-Description -Définition des informations de requête 3DLUT

<!-- Source EN PDF p.346; unit 3821 -->

Définition

<!-- Source EN PDF p.346; unit 3822 -->

```text
 typedef struct rk_aiq_lut3d_querry_info_s {
     bool lut3d_en;
     float alpha;
     char name[25];
     unsigned short look_up_table_r[729];
     unsigned short look_up_table_g[729];
     unsigned short look_up_table_b[729];
 } rk_aiq_lut3d_querry_info_t;
```

<!-- Source EN PDF p.346; unit 3823 -->

Membre

<!-- Source EN PDF p.346; unit 3824 -->

| Nom du membre | Descriptif |
|---|---|
| lut3d_en | 3DLUT activé; true activé, false non activé |
| alpha | 3DLUT intensité de régulation; plage de valeurs: [0, 1.0], plus la valeur est grande, plus l'intensité est grande; 1,0 |
| nom | Nom de table 3DLUT, seul le mode automatique est pris en charge |
| look_up_table_r | Table de recherche de canal R; plage de valeurs : [0x0, 0x3ff] |
| look_up_table_g | Table de recherche de canal G; plage de valeurs : [0x0, 0xfff] |
| look_up_table_b | Table de recherche B-canal; plage de valeurs: [0x0, 0x3ff] |

<!-- Source EN PDF p.347; unit 3825 -->

### 9.14 HAPDES {#914---ldch}

<!-- Source EN PDF p.347; unit 3826 -->

#### 9.14.1 Description de la caractéristique {#9141--description-of-the-feature}

<!-- Source EN PDF p.347; unit 3827 -->

LDCH effectue un traitement de restauration sur les images avec distorsion, et le module corrige seulement la distorsion d'image dans la direction horizontale.

<!-- Source EN PDF p.347; unit 3828 -->

#### 9.14.2 Référence API de niveau fonctionnel {#9142--functional-level-api-reference}

<!-- Source EN PDF p.347; unit 3829 -->

9.14.2.1  rk_aiq_uapi_setLdchEn

<!-- Source EN PDF p.347; unit 3830 -->

Description Exclusivité de la fonction de correction de distorsion horizontale.

<!-- Source EN PDF p.347; unit 3831 -->

-Grammar

<!-- Source EN PDF p.347; unit 3832 -->

```text
 XCamReturn rk_aiq_uapi2_setLdchEn(const rk_aiq_sys_ctx_t* ctx, bool en);
```

<!-- Source EN PDF p.347; unit 3833 -->

-Paramètres

<!-- Source EN PDF p.347; unit 3834 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| en | Interrupteur de correction | Entrée |

<!-- Source EN PDF p.347; unit 3835 -->

Valeur de retour

<!-- Source EN PDF p.347; unit 3836 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.347; unit 3837 -->

[Exigences]

<!-- Source EN PDF p.347; unit 3838 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.347; unit 3839 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.347; unit 3840 -->

9.14.2.2  rk_aiq_uapi2_setLdchCorrectLevel

<!-- Source EN PDF p.347; unit 3841 -->

- Description -Déterminez le niveau de correction de distorsion horizontale.

<!-- Source EN PDF p.347; unit 3842 -->

-Grammar

<!-- Source EN PDF p.347; unit 3843 -->

```text
 XCamReturn rk_aiq_uapi2_setLdchCorrectLevel(const rk_aiq_sys_ctx_t* ctx, int
 correctLevel);
```

<!-- Source EN PDF p.347; unit 3844 -->

-Paramètres

<!-- Source EN PDF p.348; unit 3845 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| correctLevel | Niveau de correction, plage de valeurs: [0~255] | Entrée |

<!-- Source EN PDF p.348; unit 3846 -->

Valeur de retour

<!-- Source EN PDF p.348; unit 3847 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.348; unit 3848 -->

[Exigences]

<!-- Source EN PDF p.348; unit 3849 -->

En-tête : rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.348; unit 3850 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.348; unit 3851 -->

#### 9.14.3 Référence API au niveau du module {#9143--module-level-api-reference}

<!-- Source EN PDF p.348; unit 3852 -->

9.14.3.1  rk_aiq_user_api2_aldch_SetAttrib

<!-- Source EN PDF p.348; unit 3853 -->

-Désignation -Définissez la propriété FEC.

<!-- Source EN PDF p.348; unit 3854 -->

-Grammar

<!-- Source EN PDF p.348; unit 3855 -->

```text
 XCamReturn
 rk_aiq_user_api2_aldch_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ldch_attrib_t attr);
```

<!-- Source EN PDF p.348; unit 3856 -->

-Paramètres

<!-- Source EN PDF p.348; unit 3857 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | attribut paramètre de ldch | Entrée |

<!-- Source EN PDF p.348; unit 3858 -->

Valeur de retour

<!-- Source EN PDF p.348; unit 3859 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.348; unit 3860 -->

[Exigences]

<!-- Source EN PDF p.348; unit 3861 -->

En-tête : rk_aiq_user_api2_aldch.h

<!-- Source EN PDF p.348; unit 3862 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.349; unit 3863 -->

9.14.3.2  rk_aiq_user_api2_aldch_GetAttrib

<!-- Source EN PDF p.349; unit 3864 -->

-Description Obtenir l'attribut FEC.

<!-- Source EN PDF p.349; unit 3865 -->

-Grammar

<!-- Source EN PDF p.349; unit 3866 -->

```text
 XCamReturn
 rk_aiq_user_api2_aldch_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ldch_attrib_t attr);
```

<!-- Source EN PDF p.349; unit 3867 -->

-Paramètres

<!-- Source EN PDF p.349; unit 3868 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | attribut paramètre de ldch | Entrée |

<!-- Source EN PDF p.349; unit 3869 -->

Valeur de retour

<!-- Source EN PDF p.349; unit 3870 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.349; unit 3871 -->

[Exigences]

<!-- Source EN PDF p.349; unit 3872 -->

En-tête : rk_aiq_user_api2_aldch.h

<!-- Source EN PDF p.349; unit 3873 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.349; unit 3874 -->

#### 9.14.4 Types de données API au niveau du module {#9144--module-level-api-data-types}

<!-- Source EN PDF p.349; unit 3875 -->

9.14.4.1  rk_aiq_ldch_attrib_t

<!-- Source EN PDF p.349; unit 3876 -->

-Description - Configuration de l'attribut ldch

<!-- Source EN PDF p.349; unit 3877 -->

Définition

<!-- Source EN PDF p.349; unit 3878 -->

```text
 typedef struct rk_aiq_ldch_cfg_s {
     rk_aiq_uapi_sync_t sync;
     unsigned int en;
     int correct_level;
 } rk_aiq_ldch_cfg_t;
```

<!-- Source EN PDF p.349; unit 3879 -->

Membre

<!-- Source EN PDF p.350; unit 3880 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Fonctionnalité synchrone/synchrone de l'interface, voir la description de définition rk_aiq_uapi_sync_t, voir la section **Aperçu/Description API" |
| en | Activer/désactiver ldch |
| correct_level | Définir le niveau de correction du LDCH : [0~255] |

<!-- Source EN PDF p.350; unit 3881 -->

### 9.15 DeBayer {#915---debayer}

<!-- Source EN PDF p.350; unit 3882 -->

#### 9.15.1 Description de la caractéristique {#9151--description-of-the-feature}

<!-- Source EN PDF p.350; unit 3883 -->

DeBaye complète l'image avec des attributs CFA collectés par le capteur pour être restaurés dans une image RGB avec des informations pixel complètes via un algorithme d'interpolation.

<!-- Source EN PDF p.350; unit 3884 -->

Le module prend en charge les données brutes de Bayer et comprend quatre modes de configuration : RGGB, BGGR, GRBG et gbrg. D'autres données CFA, telles que CCCB, RGB-IR et autres CFA, ne sont pas prises en charge pour le moment.

<!-- Source EN PDF p.350; unit 3885 -->

#### 9.15.2 Référence API au niveau du module {#9152--module-level-api-reference}

<!-- Source EN PDF p.350; unit 3886 -->

9.15.2.1  rk_aiq_user_api_adebayer_SetAttrib

<!-- Source EN PDF p.350; unit 3887 -->

- Description -Définissez la propriété démosaïque.

<!-- Source EN PDF p.350; unit 3888 -->

-Grammar

<!-- Source EN PDF p.350; unit 3889 -->

```text
 XCamReturn
 rk_aiq_user_api2_adebayer_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 adebayer_attrib_t attr);
```

<!-- Source EN PDF p.350; unit 3890 -->

-Paramètres

<!-- Source EN PDF p.350; unit 3891 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Aller aux propriétés de la mosaïque | Entrée |

<!-- Source EN PDF p.350; unit 3892 -->

Valeur de retour

<!-- Source EN PDF p.350; unit 3893 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.350; unit 3894 -->

[Exigences]

<!-- Source EN PDF p.351; unit 3895 -->

En-tête : rk_aiq_user_api2_adebayer.h

<!-- Source EN PDF p.351; unit 3896 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.351; unit 3897 -->

9.15.2.2  rk_aiq_user_api_adebayer_GetAttrib

<!-- Source EN PDF p.351; unit 3898 -->

-Description Obtenir la propriété démosaic.

<!-- Source EN PDF p.351; unit 3899 -->

-Grammar

<!-- Source EN PDF p.351; unit 3900 -->

```text
 XCamReturn
 rk_aiq_user_api2_adebayer_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 adebayer_attrib_t *attr);
```

<!-- Source EN PDF p.351; unit 3901 -->

-Paramètres

<!-- Source EN PDF p.351; unit 3902 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Aller aux propriétés de la mosaïque | Sortie |

<!-- Source EN PDF p.351; unit 3903 -->

Valeur de retour

<!-- Source EN PDF p.351; unit 3904 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.351; unit 3905 -->

[Exigences]

<!-- Source EN PDF p.351; unit 3906 -->

En-tête : rk_aiq_uapi2_adebayer_int.h

<!-- Source EN PDF p.351; unit 3907 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.351; unit 3908 -->

#### 9.15.3 Type de données {#9153--data-type}

<!-- Source EN PDF p.351; unit 3909 -->

9.15.3.1  rk_aiq_debayer_op_mode_t

<!-- Source EN PDF p.351; unit 3910 -->

-Description -Définit le mode de fonctionnement du débayeur.

<!-- Source EN PDF p.351; unit 3911 -->

Définition

<!-- Source EN PDF p.352; unit 3912 -->

```text
 typedef enum rk_aiq_debayer_op_mode_s {
     RK_AIQ_DEBAYER_MODE_INVALID                     = 0,        /**<
 initialization value */
     RK_AIQ_DEBAYER_MODE_MANUAL                      = 1,        /**< run manual
 lens shading correction */
     RK_AIQ_DEBAYER_MODE_AUTO                        = 2,        /**< run auto
 lens shading correction */
     RK_AIQ_DEBAYER_MODE_MAX
 } rk_aiq_debayer_op_mode_t;
```

<!-- Source EN PDF p.352; unit 3913 -->

Membre

<!-- Source EN PDF p.352; unit 3914 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_DEBAYER_MODE_INVALID | Mode de désactivation |
| RK_AIQ_DEBAYER_MODE_MANUAL | Mode manuel de désobéissement |
| RK_AIQ_DEBAYER_MODE_AUTO | Mode automatique Debayer |

<!-- Source EN PDF p.352; unit 3915 -->

9.15.3.2  adebayer_attrib_manual_t

<!-- Source EN PDF p.352; unit 3916 -->

Description Définition des propriétés configurables en mode manuel de débayage.

<!-- Source EN PDF p.352; unit 3917 -->

Définition

<!-- Source EN PDF p.352; unit 3918 -->

```text
 typedef struct adebayer_attrib_manual_s {
     int8_t      filter1[5];
     int8_t      filter2[5];
     uint8_t     gain_offset;
     uint8_t     sharp_strength;
     uint8_t     hf_offset;
     uint8_t     offset;
     uint8_t     clip_en;
     uint8_t     filter_g_en;
     uint8_t     filter_c_en;
     uint8_t     thed0;
     uint8_t     thed1;
     uint8_t     dist_scale;
     uint8_t     cnr_strength;
     uint8_t     shift_num;
 } adebayer_attrib_manual_t;
```

<!-- Source EN PDF p.352; unit 3919 -->

Membre

<!-- Source EN PDF p.353; unit 3920 -->

| Nom du membre | Descriptif |
|---|---|
| filtre1 | Filtre à gradient de basse fréquence. Plage de valeurs: [-8,7] |
| filtre2 | Filtres à gradient haute fréquence. Plage de valeurs: [-8,7] |
| gain_offset | Calculer le décalage du gradient lors de l'affinage des poids dans le coefficient d'interpolation du canal G. Plage de valeurs : [0,15] |
| sharp_strength | Le canal G interpole la force d'affûtage, et plus la valeur est élevée, plus la force d'affûtage est grande. Valeurs valides : [0,4] |
| hf_offset | Contrôle de la direction de l'interpolation : Les zones plates sont sujettes à des pseudo-textures avec des valeurs plus petites, et les valeurs plus grandes sont plus susceptibles d'être alias aux bords. Plage de valeurs: [0,4095] |
| décaissé | Découpe du clip G-channel. Plus la valeur est élevée, plus la plage de clips est grande. Plage de valeurs: [0,65535] |
| clip_en | Interpolation du canal G, 0: désactivé, 1: allumé; |
| filter_g_en | Interrupteur de dispersion du canal G, 0: désactivé, 1: allumé; |
| filter_c_en | Interrupteur de suppression de faux couleurs, 0: désactivé, 1: allumé; |
| ,e0 | Plus la valeur est élevée, plus la probabilité de choisir le poids à haute fréquence est faible. Plage de valeurs : [0,16] |
| d'une | Contrôler le choix des poids de haute et de basse fréquence, plus la valeur est élevée, plus la probabilité de choisir des poids de basse fréquence est faible. Plage de valeurs : [0,16] |
| dist_scale | Plus la valeur est élevée, plus la probabilité de choisir le poids à haute fréquence est faible. Plage de valeurs : [0,16] |
| cnr_strength | Plus la valeur est élevée, plus la force est grande. Valeurs valides : [0,9] |
| shift_num | Plus la valeur est petite, plus la gamme du clip d'aberration chromatique est grande. La plage de valeurs est [0,4] |

<!-- Source EN PDF p.353; unit 3921 -->

9.15.3.3  adebayer_attrib_auto_t

<!-- Source EN PDF p.353; unit 3922 -->

-Description -Définition des propriétés configurables en mode debayer automatique.

<!-- Source EN PDF p.353; unit 3923 -->

Définition

<!-- Source EN PDF p.354; unit 3924 -->

```text
 typedef struct adebayer_attrib_auto_s {
     uint8_t     sharp_strength[9];
     uint8_t     low_freq_thresh;
     uint8_t     high_freq_thresh;
 } adebayer_attrib_auto_t;
```

<!-- Source EN PDF p.354; unit 3925 -->

Membre

<!-- Source EN PDF p.354; unit 3926 -->

| Nom du membre | Descriptif |
|---|---|
| enhance_strength[9] | Amélioration de la texture détaillée à différents indices ISO 0 - Indice ISO 50 1 - Indice ISO 100 2 - Indice ISO 200 3 - Indice ISO 400 4 - Indice ISO 800 5 - Indice ISO 1600 6 - Indice ISO 3200 7 - Indice ISO 6400 8 - Indice ISO 12800 Plus la valeur est élevée, plus les détails et la clarté sont élevés et plus la gamme de valeurs sera améliorée par pseudo-détails : [0~7] |
| low_freq_thresh | Seuil de sélection du poids à basse fréquence. Plus la valeur est élevée, plus la probabilité de choisir un poids basse fréquence est faible. Plage de valeurs : [0~15] |
| high_freq_thresh | Seuil de sélection du poids à haute fréquence. Plus la valeur est élevée, plus la probabilité de choisir un poids haute fréquence est faible. Plage de valeurs : [0~15] |

<!-- Source EN PDF p.354; unit 3927 -->

9.15.3.4  adebayer_attrib_t

<!-- Source EN PDF p.354; unit 3928 -->

-Description -Définit les attributs configurables de débayer.

<!-- Source EN PDF p.354; unit 3929 -->

Définition

<!-- Source EN PDF p.354; unit 3930 -->

```text
 typedef struct adebayer_attrib_s {
     rk_aiq_uapi_sync_t          sync;
     uint8_t                     enable;
     rk_aiq_debayer_op_mode_t    mode;
     adebayer_attrib_manual_t    stManual;
     adebayer_attrib_auto_t      stAuto;
 } adebayer_attrib_t;
```

<!-- Source EN PDF p.354; unit 3931 -->

Membre

<!-- Source EN PDF p.355; unit 3932 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour plus de détails sur le mode interface synchrone/synchrone, voir la description de l'API/Aperçu rk_aiq_uapi_sync_t |
| activer | Le module de débayage permet l'interrupteur, 0: dérivation, 1: allumé; |
| mode | Mode de travail du débayeur |
| stManual | Propriétés de configuration Debaye en mode commande manuelle |
| stAuto | Propriétés de configuration en mode de contrôle automatique du débayeur |

<!-- Source EN PDF p.355; unit 3933 -->

### 9.16 DPCC {#916---dpcc}

<!-- Source EN PDF p.355; unit 3934 -->

#### 9.16.1 Description de la caractéristique {#9161--description-of-the-feature}

<!-- Source EN PDF p.355; unit 3935 -->

Détecter et éliminer les pixels morts dans les images. Pour plus de détails, veuillez consulter la « Description des fonctions » de la section 4.6 « DPC » du document Rockchip_Tuning_Guide_ISP30.

<!-- Source EN PDF p.355; unit 3936 -->

#### 9.16.2 Référence API au niveau du module {#9162--module-level-api-reference}

<!-- Source EN PDF p.355; unit 3937 -->

9.16.2.1  rk_aiq_user_api2_adpcc_SetAttrib

<!-- Source EN PDF p.355; unit 3938 -->

- Description -Déterminez les propriétés du logiciel DPCC.

<!-- Source EN PDF p.355; unit 3939 -->

-Grammar

<!-- Source EN PDF p.355; unit 3940 -->

```text
 XCamReturn
 rk_aiq_user_api2_adpcc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_dpcc_attrib_V20_t *attr);
```

<!-- Source EN PDF p.355; unit 3941 -->

-Paramètres

<!-- Source EN PDF p.355; unit 3942 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure des propriétés du logiciel DPCC | Entrée |

<!-- Source EN PDF p.355; unit 3943 -->

Valeur de retour

<!-- Source EN PDF p.355; unit 3944 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.356; unit 3945 -->

[Exigences]

<!-- Source EN PDF p.356; unit 3946 -->

En-tête : rk_aiq_user_api2_adpcc.h

<!-- Source EN PDF p.356; unit 3947 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.356; unit 3948 -->

Description

<!-- Source EN PDF p.356; unit 3949 -->

9.16.2.2  rk_aiq_user_api2_adpcc_GetAttrib

<!-- Source EN PDF p.356; unit 3950 -->

Description Obtenir les propriétés du logiciel DPCC.

<!-- Source EN PDF p.356; unit 3951 -->

-Grammar

<!-- Source EN PDF p.356; unit 3952 -->

```text
 XCamReturn
 rk_aiq_user_api2_adpcc_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_dpcc_attrib_V20_t *attr);
```

<!-- Source EN PDF p.356; unit 3953 -->

-Paramètres

<!-- Source EN PDF p.356; unit 3954 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure des propriétés du logiciel DPCC | Sortie |

<!-- Source EN PDF p.356; unit 3955 -->

Valeur de retour

<!-- Source EN PDF p.356; unit 3956 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.356; unit 3957 -->

[Exigences]

<!-- Source EN PDF p.356; unit 3958 -->

En-tête : rk_aiq_user_api2_adpcc.h

<!-- Source EN PDF p.356; unit 3959 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.356; unit 3960 -->

Description

<!-- Source EN PDF p.356; unit 3961 -->

#### 9.16.3 Type de données {#9163--data-type}

<!-- Source EN PDF p.356; unit 3962 -->

9.16.3.1  rk_aiq_dpcc_attrib_V20_t

<!-- Source EN PDF p.356; unit 3963 -->

Description Définition de l'attribut d'élimination du pixel mort.

<!-- Source EN PDF p.356; unit 3964 -->

Définition

<!-- Source EN PDF p.357; unit 3965 -->

```text
 typedef struct rk_aiq_dpcc_attrib_V20_s {
     AdpccOPMode_t eMode;
     Adpcc_Auto_Attr_t stAuto;
     Adpcc_Manual_Attr_t stManual;
     rk_aiq_uapi_sync_t sync;
 } rk_aiq_dpcc_attrib_V20_t;
```

<!-- Source EN PDF p.357; unit 3966 -->

Membre

<!-- Source EN PDF p.357; unit 3967 -->

| Nom du membre | Descriptif |
|---|---|
| eMode | Définir le mode d'exploitation DPCC, voir AdpccOPMode_t pour plus de détails |
| stAuto | Réglage des paramètres pour le mode automatique |
| stManual | Réglage du paramètre pour le mode manuel |
| synchronisation | Fonctionnalité synchrone/synchrone de l'interface, voir la description de définition rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |

<!-- Source EN PDF p.357; unit 3968 -->

9.16.3.2  AdpccOPMode_t

<!-- Source EN PDF p.357; unit 3969 -->

-Description -Définition du mode d'exploitation DPCC

<!-- Source EN PDF p.357; unit 3970 -->

Définition

<!-- Source EN PDF p.357; unit 3971 -->

```text
 typedef enum AdpccOPMode_e {
     ADPCC_OP_MODE_INVALID        = 0,
     ADPCC_OP_MODE_AUTO           = 1,
     ADPCC_OP_MODE_MANUAL         = 2,
     ADPCC_OP_MODE_TOOL           = 3,
     ADPCC_OP_MODE_MAX
 } AdpccOPMode_t;
```

<!-- Source EN PDF p.357; unit 3972 -->

Membre

<!-- Source EN PDF p.357; unit 3973 -->

| Nom du membre | Descriptif |
|---|---|
| ADPCC_OP_MODE_INVALID | Modèle d'API non valide |
| ADPCC_OP_MODE_AUTO | Mode automatique de l'API |
| ADPCC_OP_MODE_MANUAL | Mode manuel de l'API |
| ADPCC_OP_MODE_TOOL | Mode d'outil de l'API |
| ADPCC_OP_MODE_MAX |  |

<!-- Source EN PDF p.358; unit 3974 -->

9.16.3.3  Adpcc_basic_params_select_t

<!-- Source EN PDF p.358; unit 3975 -->

-Description -Définition des propriétés de base du paramètre DPCC

<!-- Source EN PDF p.358; unit 3976 -->

Définition

<!-- Source EN PDF p.358; unit 3977 -->

```text
 typedef struct Adpcc_basic_params_select_s
 {
     int           iso;
     unsigned char stage1_enable;
     unsigned char grayscale_mode;
     unsigned char enable;
     unsigned char sw_rk_out_sel;
     unsigned char sw_dpcc_output_sel;
     unsigned char stage1_rb_3x3;
     unsigned char stage1_g_3x3;
     unsigned char stage1_incl_rb_center;
     unsigned char stage1_incl_green_center;
     unsigned char stage1_use_fix_set;
     unsigned char stage1_use_set_3;
     unsigned char stage1_use_set_2;
     unsigned char stage1_use_set_1;
     unsigned char sw_rk_red_blue1_en;
     unsigned char rg_red_blue1_enable;
     unsigned char rnd_red_blue1_enable;
     unsigned char ro_red_blue1_enable;
     unsigned char lc_red_blue1_enable;
     unsigned char pg_red_blue1_enable;
     unsigned char sw_rk_green1_en;
     unsigned char rg_green1_enable;
     unsigned char rnd_green1_enable;
     unsigned char ro_green1_enable;
     unsigned char lc_green1_enable;
     unsigned char pg_green1_enable;
     unsigned char sw_rk_red_blue2_en;
     unsigned char rg_red_blue2_enable;
     unsigned char rnd_red_blue2_enable;
     unsigned char ro_red_blue2_enable;
     unsigned char lc_red_blue2_enable;
     unsigned char pg_red_blue2_enable;
     unsigned char sw_rk_green2_en;
     unsigned char rg_green2_enable;
     unsigned char rnd_green2_enable;
     unsigned char ro_green2_enable;
     unsigned char lc_green2_enable;
     unsigned char pg_green2_enable;
     unsigned char sw_rk_red_blue3_en;
     unsigned char rg_red_blue3_enable;
     unsigned char rnd_red_blue3_enable;
     unsigned char ro_red_blue3_enable;
     unsigned char lc_red_blue3_enable;
     unsigned char pg_red_blue3_enable;
     unsigned char sw_rk_green3_en;
     unsigned char rg_green3_enable;
     unsigned char rnd_green3_enable;
     unsigned char ro_green3_enable;
     unsigned char lc_green3_enable;
     unsigned char pg_green3_enable;
     unsigned char sw_mindis1_rb;
     unsigned char sw_mindis1_g;
     unsigned char line_thr_1_rb;
     unsigned char line_thr_1_g;
     unsigned char sw_dis_scale_min1;
     unsigned char sw_dis_scale_max1;
     unsigned char line_mad_fac_1_rb;
     unsigned char line_mad_fac_1_g;
     unsigned char pg_fac_1_rb;
     unsigned char pg_fac_1_g;
     unsigned char rnd_thr_1_rb;
     unsigned char rnd_thr_1_g;
     unsigned char rg_fac_1_rb;
     unsigned char rg_fac_1_g;
     unsigned char sw_mindis2_rb;
     unsigned char sw_mindis2_g;
     unsigned char line_thr_2_rb;
     unsigned char line_thr_2_g;
     unsigned char sw_dis_scale_min2;
     unsigned char sw_dis_scale_max2;
     unsigned char line_mad_fac_2_rb;
     unsigned char line_mad_fac_2_g;
     unsigned char pg_fac_2_rb;
     unsigned char pg_fac_2_g;
     unsigned char rnd_thr_2_rb;
     unsigned char rnd_thr_2_g;
     unsigned char rg_fac_2_rb;
     unsigned char rg_fac_2_g;
     unsigned char sw_mindis3_rb;
     unsigned char sw_mindis3_g;
     unsigned char line_thr_3_rb;
     unsigned char line_thr_3_g;
     unsigned char sw_dis_scale_min3;
     unsigned char sw_dis_scale_max3;
     unsigned char line_mad_fac_3_rb;
     unsigned char line_mad_fac_3_g;
     unsigned char pg_fac_3_rb;
     unsigned char pg_fac_3_g;
     unsigned char rnd_thr_3_rb;
     unsigned char rnd_thr_3_g;
     unsigned char rg_fac_3_rb;
     unsigned char rg_fac_3_g;
     unsigned char ro_lim_3_rb;
     unsigned char ro_lim_3_g;
     unsigned char ro_lim_2_rb;
     unsigned char ro_lim_2_g;
     unsigned char ro_lim_1_rb;
     unsigned char ro_lim_1_g;
     unsigned char rnd_offs_3_rb;
     unsigned char rnd_offs_3_g;
     unsigned char rnd_offs_2_rb;
     unsigned char rnd_offs_2_g;
     unsigned char rnd_offs_1_rb;
     unsigned char rnd_offs_1_g;
 } Adpcc_basic_params_select_t;
```

<!-- Source EN PDF p.360; unit 3978 -->

9.16.3.4  Adpcc_basic_params_t

<!-- Source EN PDF p.360; unit 3979 -->

-Description -Définition des propriétés de base du paramètre DPCC

<!-- Source EN PDF p.360; unit 3980 -->

Définition

<!-- Source EN PDF p.360; unit 3981 -->

```text
 typedef struct Adpcc_basic_params_s
 {
     Adpcc_basic_params_select_t arBasic[DPCC_MAX_ISO_LEVEL];
 } Adpcc_basic_params_t;
```

<!-- Source EN PDF p.360; unit 3982 -->

Membre

<!-- Source EN PDF p.360; unit 3983 -->

| Nom du membre | Descriptif |
|---|---|
| arBasic | Les paramètres de base de DPCC sont: |

<!-- Source EN PDF p.360; unit 3984 -->

9.16.3.5  Adpcc_bpt_params_t

<!-- Source EN PDF p.360; unit 3985 -->

-Description -Définition des propriétés automatiques DPCC

<!-- Source EN PDF p.360; unit 3986 -->

Définition

<!-- Source EN PDF p.360; unit 3987 -->

```text
 typedef struct Adpcc_bpt_params_s
 {
     unsigned char      bpt_rb_3x3;
     unsigned char      bpt_g_3x3;
     unsigned char      bpt_incl_rb_center;
     unsigned char      bpt_incl_green_center;
     unsigned char      bpt_use_fix_set;
     unsigned char      bpt_use_set_3;
     unsigned char      bpt_use_set_2;
     unsigned char      bpt_use_set_1;
     unsigned char      bpt_cor_en;
     unsigned char      bpt_det_en;
     unsigned short int bp_number;
     unsigned short int bp_table_addr;
     unsigned short int bpt_v_addr;
     unsigned short int bpt_h_addr;
     unsigned int       bp_cnt;
 } Adpcc_bpt_params_t;
```

<!-- Source EN PDF p.361; unit 3988 -->

9.16.3.6  dpcc_pdaf_point_t

<!-- Source EN PDF p.361; unit 3989 -->

Description

<!-- Source EN PDF p.361; unit 3990 -->

Définition

<!-- Source EN PDF p.361; unit 3991 -->

```text
 typedef struct dpcc_pdaf_point_s
 {
     unsigned char y;
     unsigned char x;
 } dpcc_pdaf_point_t;
```

<!-- Source EN PDF p.361; unit 3992 -->

Le module n'est pas encore mis en œuvre

<!-- Source EN PDF p.361; unit 3993 -->

9.16.3.7  Adpcc_pdaf_params_t

<!-- Source EN PDF p.361; unit 3994 -->

Description Définition des propriétés du mode PDAF en mode automatique

<!-- Source EN PDF p.361; unit 3995 -->

Définition

<!-- Source EN PDF p.361; unit 3996 -->

```text
 typedef struct Adpcc_pdaf_params_s
 {
     unsigned char      sw_pdaf_en;
     unsigned char      pdaf_point_en[DPCC_PDAF_POINT_NUM];
     unsigned short int pdaf_offsety;
     unsigned short int pdaf_offsetx;
     unsigned char      pdaf_wrapy;
     unsigned char      pdaf_wrapx;
     unsigned short int pdaf_wrapy_num;
     unsigned short int pdaf_wrapx_num;
     dpcc_pdaf_point_t  point[DPCC_PDAF_POINT_NUM];
     unsigned char      pdaf_forward_med;
 } Adpcc_pdaf_params_t;
```

<!-- Source EN PDF p.361; unit 3997 -->

Le module n'est pas encore mis en œuvre.

<!-- Source EN PDF p.361; unit 3998 -->

9.16.3.8  CalibDb_Dpcc_Fast_Mode_t

<!-- Source EN PDF p.361; unit 3999 -->

Description Définition de la propriété en mode rapide en mode automatique

<!-- Source EN PDF p.361; unit 4000 -->

Définition

<!-- Source EN PDF p.362; unit 4001 -->

```text
 typedef struct CalibDb_Dpcc_Fast_Mode_s
 {
     int fast_mode_en;
     int ISO[CALIBDB_DPCC_MAX_ISO_LEVEL];
     int fast_mode_single_en;
     int fast_mode_single_level[CALIBDB_DPCC_MAX_ISO_LEVEL];
     int fast_mode_double_en;
     int fast_mode_double_level[CALIBDB_DPCC_MAX_ISO_LEVEL];
     int fast_mode_triple_en;
     int fast_mode_triple_level[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_Fast_Mode_t;
```

<!-- Source EN PDF p.362; unit 4002 -->

Membre

<!-- Source EN PDF p.362; unit 4003 -->

| Nom du membre | Descriptif |
|---|---|
| Fast_mode_enable | Fonction de commutateur Fast_mode, 0: désactivé, 1: activé |
| ISO | ISO Environnement |
| fast_mode_single_en | Interrupteur de suppression de pixel mort, 0: éteint, 1: allumé |
| fast_mode_single_level | Force d'enlèvement de pixel mort, plage de valeurs [0, 10] |
| fast_mode_double_en | Double interrupteur de suppression de pixel mort, 0: désactivé, 1: activé |
| fast_mode_double_level | Force de suppression double mort du pixel, plage de valeurs [0, 10] |
| fast_mode_triple_en | Interrupteur de suppression multi-morts, 0: désactivé, 1: activé |
| fast_mode_triple_level | Force d'enlèvement de pixel mort multiple, plage de valeurs [0, 10] |

<!-- Source EN PDF p.362; unit 4004 -->

9.16.3.9  CalibDb_Dpcc_Sensor_t

<!-- Source EN PDF p.362; unit 4005 -->

Description Définition de la propriété en mode rapide en mode automatique

<!-- Source EN PDF p.362; unit 4006 -->

Définition

<!-- Source EN PDF p.362; unit 4007 -->

```text
 typedef struct CalibDb_Dpcc_Sensor_s
 {
     float en;
     float max_level;
     float iso[CALIBDB_DPCC_MAX_ISO_LEVEL];
     float level_single[CALIBDB_DPCC_MAX_ISO_LEVEL];
     float level_multiple[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_Sensor_t;
```

<!-- Source EN PDF p.362; unit 4008 -->

Membre

<!-- Source EN PDF p.363; unit 4009 -->

| Nom du membre | Descriptif |
|---|---|
| en | Fonction de commande DPCC du capteur, 0: désactivé, 1: activé |
| max_level | Force maximale pour supprimer les pixels morts |
| iso | ISO Environnement |
| level_single | Supprimer la force individuelle de pixel mort |
| level_multiple | Supprimer plusieurs forces de pixel morts |

<!-- Source EN PDF p.363; unit 4010 -->

9.16.3.10  Adpcc_bpt_params_select_t

<!-- Source EN PDF p.363; unit 4011 -->

-Description -Définit la propriété en mode rapide sélectionnée en mode automatique

<!-- Source EN PDF p.363; unit 4012 -->

Définition

<!-- Source EN PDF p.363; unit 4013 -->

```text
 typedef Adpcc_bpt_params_t Adpcc_bpt_params_select_t;
```

<!-- Source EN PDF p.363; unit 4014 -->

9.16.3.11  Adpcc_pdaf_params_select_t

<!-- Source EN PDF p.363; unit 4015 -->

-Description -Définit les propriétés du mode PDAF sélectionnées en mode automatique

<!-- Source EN PDF p.363; unit 4016 -->

Définition

<!-- Source EN PDF p.363; unit 4017 -->

```text
 typedef Adpcc_pdaf_params_t Adpcc_pdaf_params_select_t
```

<!-- Source EN PDF p.363; unit 4018 -->

9.16.3.12  Adpcc_Auto_Attr_t

<!-- Source EN PDF p.363; unit 4019 -->

-Description -Définition des propriétés automatiques DPCC

<!-- Source EN PDF p.363; unit 4020 -->

Définition

<!-- Source EN PDF p.363; unit 4021 -->

```text
 typedef struct Adpcc_Auto_Attr_s
 {
     Adpcc_basic_params_t        stBasicParams;
     Adpcc_bpt_params_t          stBptParams;
     Adpcc_pdaf_params_t         stPdafParams;
     CalibDb_Dpcc_Fast_Mode_t    stFastMode;
     CalibDb_Dpcc_Sensor_t       stSensorDpcc;
     Adpcc_basic_params_select_t stBasicSelect;
     Adpcc_bpt_params_select_t   stBptSelect;
     Adpcc_pdaf_params_select_t  stPdafSelect;
 } Adpcc_Auto_Attr_t;
```

<!-- Source EN PDF p.363; unit 4022 -->

Membre

<!-- Source EN PDF p.364; unit 4023 -->

| Nom du membre | Descriptif |
|---|---|
| stBasicParams | Paramètres de base en mode automatique |
| stBptParams | Paramètre pixel mort en mode automatique |
| stPdafParams | Paramètres du mode PDAF automatique |
| stFastMode | Paramètre en mode rapide automatique |
| stSensorDpcc | Paramètres de fonction du capteur mort pixel en mode automatique |
| stBasicSelect | Paramètres de base sélectionnés en mode automatique |
| stBptSelect | Paramètre pixel mort sélectionné en mode automatique |
| stPdafSelect | Le paramètre mode PDAF sélectionné en mode automatique |

<!-- Source EN PDF p.364; unit 4024 -->

9.16.3.13  Adpcc_fast_mode_attr_t

<!-- Source EN PDF p.364; unit 4025 -->

-Description -Définit la propriété Quick Mode en mode manuel

<!-- Source EN PDF p.364; unit 4026 -->

Définition

<!-- Source EN PDF p.364; unit 4027 -->

```text
 typedef struct Adpcc_fast_mode_attr_s
 {
     bool fast_mode_en;
     bool fast_mode_single_en;
     int  fast_mode_single_level;
     bool fast_mode_double_en;
     int  fast_mode_double_level;
     bool fast_mode_triple_en;
     int  fast_mode_triple_level;
 } Adpcc_fast_mode_attr_t;
```

<!-- Source EN PDF p.364; unit 4028 -->

Membre

<!-- Source EN PDF p.364; unit 4029 -->

| Nom du membre | Descriptif |
|---|---|
| Fast_mode_en | Fonction de commutateur Fast_mode |
| fast_mode_single_en | Interrupteur de suppression de pixel mort unique |
| fast_mode_single_level | Force d'enlèvement de pixel mort, plage de valeurs [0, 10] |
| fast_mode_double_en | Double pixel mort de suppression interrupteur |
| fast_mode_double_level | Force de suppression double mort du pixel, plage de valeurs [0, 10] |
| fast_mode_triple_en | Interrupteur de suppression multi-morts |
| fast_mode_triple_level | Force d'enlèvement de pixel mort multiple, plage de valeurs [0, 10] |

<!-- Source EN PDF p.365; unit 4030 -->

9.16.3.14  Adpcc_sensor_dpcc_attr_t

<!-- Source EN PDF p.365; unit 4031 -->

Description Définition des propriétés des fonctions du capteur de pixel mort en mode manuel

<!-- Source EN PDF p.365; unit 4032 -->

Définition

<!-- Source EN PDF p.365; unit 4033 -->

```text
 typedef struct Adpcc_sensor_dpcc_attr_s
 {
     bool en;
     int  max_level;
     int  single_level;
     int  double_level;
 } Adpcc_sensor_dpcc_attr_t;
```

<!-- Source EN PDF p.365; unit 4034 -->

Membre

<!-- Source EN PDF p.365; unit 4035 -->

| Nom du membre | Descriptif |
|---|---|
| en | Fonction de commutateur du capteur dpcc |
| max_level | Force maximale pour supprimer les pixels morts |
| single_level | Supprimer la force individuelle de pixel mort |
| double_level | Supprimer plusieurs forces de pixel morts |

<!-- Source EN PDF p.365; unit 4036 -->

9.16.3.15  Adpcc_Manual_Attr_t

<!-- Source EN PDF p.365; unit 4037 -->

-Description -Définition des propriétés manuelles DPCC

<!-- Source EN PDF p.365; unit 4038 -->

Définition

<!-- Source EN PDF p.365; unit 4039 -->

```text
 typedef struct Adpcc_Manual_Attr_s
 {
     unsigned char enable;
     Adpcc_onfly_cfg_t stOnfly;
     Adpcc_bpt_params_select_t   stBpt;
     Adpcc_pdaf_params_select_t  stPdaf;
     Adpcc_sensor_dpcc_attr_t    stSensorDpcc;
 } Adpcc_Manual_Attr_t;
```

<!-- Source EN PDF p.365; unit 4040 -->

Membre

<!-- Source EN PDF p.366; unit 4041 -->

| Nom du membre | Descriptif |
|---|---|
| activer | Commutateur DPCC mode manuel |
| stOnfly | Module ISP DPCC en mode manuel Paramètres dynamiques de détection et de correction des pixels morts |
| stBptParams | Paramètres statiques de la fonction de correction des pixels morts du module DPCC en mode manuel |
| stPdafParams | ISP Module DPCC PDAF Paramètres fonctionnels SPC en mode manuel |
| stSensorDpcc | Paramètres de la fonction de correction du pixel mort du module DPCC côté capteur en mode manuel |

<!-- Source EN PDF p.366; unit 4042 -->

9.16.3.16  Adpcc_onfly_cfg_t

<!-- Source EN PDF p.366; unit 4043 -->

-Description -Définition manuelle des paramètres de base DPCC

<!-- Source EN PDF p.366; unit 4044 -->

Définition

<!-- Source EN PDF p.366; unit 4045 -->

```text
 typedef struct Adpcc_onfly_cfg_s {
    Adpcc_onfly_mode_t mode;
    Adpcc_fast_mode_attr_t fast_mode;
    Adpcc_basic_cfg_params_t expert_mode;
 } Adpcc_onfly_cfg_t;
```

<!-- Source EN PDF p.366; unit 4046 -->

Membre

<!-- Source EN PDF p.366; unit 4047 -->

| Nom du membre | Descriptif |
|---|---|
| mode | Mode rapide ou mode expert |
| mode rapide | Paramètres de mode rapide en mode manuel |
| expert_mode | Paramètres du mode expert |

<!-- Source EN PDF p.366; unit 4048 -->

9.16.3.17  Adpcc_onfly_mode_t

<!-- Source EN PDF p.366; unit 4049 -->

-Description -Définition manuelle des paramètres de base DPCC

<!-- Source EN PDF p.366; unit 4050 -->

Définition

<!-- Source EN PDF p.366; unit 4051 -->

```text
 typedef enum Adpcc_onfly_mode_e {
     ADPCC_ONFLY_MODE_FAST        = 0,                   /**< dpcc manual fast
 mode */
     ADPCC_ONFLY_MODE_EXPERT      = 1,                   /**< dpcc manual expert
 mode */
     ADPCC_ONFLY_MODE_MAX                                /**< max */
 } Adpcc_onfly_mode_t;
```

<!-- Source EN PDF p.367; unit 4052 -->

Membre

<!-- Source EN PDF p.367; unit 4053 -->

| Nom du membre | Descriptif |
|---|---|
| ADPCC_ONFLY_MODE_FAST | Mode rapide |
| ADPCC_ONFLY_MODE_EXPERT | Mode expert |
| ADPCC_ONFLY_MODE_MAX | Réglage des paramètres non valide |

<!-- Source EN PDF p.367; unit 4054 -->

9.16.3.18  CalibDb_Dpcc_Pdaf_t

<!-- Source EN PDF p.367; unit 4055 -->

-Description -Définition des paramètres d'attribut fonctionnels PDAF SPC de l'outil

<!-- Source EN PDF p.367; unit 4056 -->

Définition

<!-- Source EN PDF p.367; unit 4057 -->

```text
 typedef struct CalibDb_Dpcc_Pdaf_s
 {
     unsigned char      en;
     unsigned char      point_en[16];
     unsigned short int offsetx;
     unsigned short int offsety;
     unsigned char      wrapx;
     unsigned char      wrapy;
     unsigned short int wrapx_num;
     unsigned short int wrapy_num;
     unsigned char      point_x[16];
     unsigned char      point_y[16];
     unsigned char      forward_med;
 } CalibDb_Dpcc_Pdaf_t;
```

<!-- Source EN PDF p.367; unit 4058 -->

9.16.3.19  CalibDb_Dpcc_set_RK_t

<!-- Source EN PDF p.367; unit 4059 -->

-Description -Définition des propriétés de l'algorithme RK

<!-- Source EN PDF p.367; unit 4060 -->

Définition

<!-- Source EN PDF p.367; unit 4061 -->

```text
 typedef struct CalibDb_Dpcc_set_RK_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_sw_mindis[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_sw_mindis[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char sw_dis_scale_min[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char sw_dis_scale_max[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RK_t;
```

<!-- Source EN PDF p.367; unit 4062 -->

Membre

<!-- Source EN PDF p.368; unit 4063 -->

| Nom du membre | Descriptif |
|---|---|
| rb_enable | Commutateur de détection de pixel mort de canal rouge et bleu |
| g_enable | Interrupteur de détection de pixels morts à canal vert |
| rb_sw_mindis | Seuil de pixel mort du canal rouge et bleu1 |
| g_sw_mindis | Seuil de pixel mort du canal vert 1 |
| sw_dis_scale_min | Seuil de pixel mort 2 |
| sw_dis_scale_max | Seuil de pixel mort3 |

<!-- Source EN PDF p.368; unit 4064 -->

9.16.3.20  CalibDb_Dpcc_set_LC_t

<!-- Source EN PDF p.368; unit 4065 -->

-Description -Définition des propriétés de l'algorithme LC

<!-- Source EN PDF p.368; unit 4066 -->

Définition

<!-- Source EN PDF p.368; unit 4067 -->

```text
 typedef struct CalibDb_Dpcc_set_LC_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_line_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_line_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_line_mad_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_line_mad_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_LC_t;
```

<!-- Source EN PDF p.368; unit 4068 -->

Membre

<!-- Source EN PDF p.368; unit 4069 -->

| Nom du membre | Descriptif |
|---|---|
| rb_enable | Commutateur de détection de pixel mort de canal rouge et bleu |
| g_enable | Interrupteur de détection de pixels morts à canal vert |
| rb_line_thr | Seuil de pixel mort du canal rouge et bleu1 |
| g_line_thr | Seuil de pixel mort du canal vert 1 |
| rb_line_mad_fac | Seuil de pixel mort du canal rouge et bleu2 |
| g_line_mad_fac | Seuil de pixel mort du canal vert 2 |

<!-- Source EN PDF p.368; unit 4070 -->

9.16.3.21  CalibDb_Dpcc_set_PG_t

<!-- Source EN PDF p.368; unit 4071 -->

Description Définition des propriétés de l'algorithme PG

<!-- Source EN PDF p.368; unit 4072 -->

Définition

<!-- Source EN PDF p.369; unit 4073 -->

```text
 typedef struct CalibDb_Dpcc_set_PG_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_pg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_pg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_PG_t;
```

<!-- Source EN PDF p.369; unit 4074 -->

Membre

<!-- Source EN PDF p.369; unit 4075 -->

| Nom du membre | Descriptif |
|---|---|
| rb_enable | Commutateur de détection de pixel mort de canal rouge et bleu |
| g_enable | Interrupteur de détection de pixels morts à canal vert |
| rb_pg_fac | Seuils de pixel morts des canaux rouge et bleu |
| g_pg_fac | Seuil de pixel mort du canal vert |

<!-- Source EN PDF p.369; unit 4076 -->

9.16.3.22  CalibDb_Dpcc_set_RND_t

<!-- Source EN PDF p.369; unit 4077 -->

-Description -Définition des propriétés de l'algorithme RND

<!-- Source EN PDF p.369; unit 4078 -->

Définition

<!-- Source EN PDF p.369; unit 4079 -->

```text
 typedef struct CalibDb_Dpcc_set_RND_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_rnd_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_rnd_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_rnd_offs[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_rnd_offs[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RND_t;
```

<!-- Source EN PDF p.369; unit 4080 -->

Membre

<!-- Source EN PDF p.369; unit 4081 -->

| Nom du membre | Descriptif |
|---|---|
| rb_enable | Commutateur de détection de pixel mort de canal rouge et bleu |
| g_enable | Interrupteur de détection de pixels morts à canal vert |
| rb_rnd_thr | Seuil de pixel mort du canal rouge et bleu1 |
| g_rnd_thr | Seuil de pixel mort du canal vert 1 |
| rb_rnd_offs | Seuil de pixel mort du canal rouge et bleu2 |
| g_rnd_offs | Seuil de pixel mort du canal vert 2 |

<!-- Source EN PDF p.370; unit 4082 -->

9.16.3.23  CalibDb_Dpcc_set_RG_t

<!-- Source EN PDF p.370; unit 4083 -->

-Description -Définition des propriétés de l'algorithme RK

<!-- Source EN PDF p.370; unit 4084 -->

Définition

<!-- Source EN PDF p.370; unit 4085 -->

```text
 typedef struct CalibDb_Dpcc_set_RG_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_rg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_rg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RG_t;
```

<!-- Source EN PDF p.370; unit 4086 -->

Membre

<!-- Source EN PDF p.370; unit 4087 -->

| Nom du membre | Descriptif |
|---|---|
| rb_enable | Commutateur de détection de pixel mort de canal rouge et bleu |
| g_enable | Interrupteur de détection de pixels morts à canal vert |
| rb_rg_fac | Seuils de pixel morts des canaux rouge et bleu |
| g_rg_fac | Seuil de pixel mort du canal vert |

<!-- Source EN PDF p.370; unit 4088 -->

9.16.3.24  CalibDb_Dpcc_set_RO_t

<!-- Source EN PDF p.370; unit 4089 -->

-Description -Définition des propriétés de l'algorithme RO

<!-- Source EN PDF p.370; unit 4090 -->

Définition

<!-- Source EN PDF p.370; unit 4091 -->

```text
 typedef struct CalibDb_Dpcc_set_RO_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_ro_lim[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_ro_lim[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RO_t;
```

<!-- Source EN PDF p.370; unit 4092 -->

Membres

<!-- Source EN PDF p.370; unit 4093 -->

| Nom du membre | Descriptif |
|---|---|
| rb_enable | Commutateur de détection de pixel mort de canal rouge et bleu |
| g_enable | Interrupteur de détection de pixels morts à canal vert |
| rb_ro_lim | Seuils de pixel morts des canaux rouge et bleu |
| g_ro_lim | Seuil de pixel mort du canal vert |

<!-- Source EN PDF p.371; unit 4094 -->

9.16.3.25  CalibDb_Dpcc_set_t

<!-- Source EN PDF p.371; unit 4095 -->

Description Définition des propriétés de l'état du pixel mort

<!-- Source EN PDF p.371; unit 4096 -->

Définition

<!-- Source EN PDF p.371; unit 4097 -->

```text
 typedef struct CalibDb_Dpcc_set_s
 {
     CalibDb_Dpcc_set_RK_t  rk;
     CalibDb_Dpcc_set_LC_t  lc;
     CalibDb_Dpcc_set_PG_t  pg;
     CalibDb_Dpcc_set_RND_t rnd;
     CalibDb_Dpcc_set_RG_t  rg;
     CalibDb_Dpcc_set_RO_t  ro;
 } CalibDb_Dpcc_set_t;
```

<!-- Source EN PDF p.371; unit 4098 -->

Membre

<!-- Source EN PDF p.371; unit 4099 -->

| Nom du membre | Descriptif |
|---|---|
| rk | Algorithme RK |
| Lc | Algorithme de CL |
| Pg | Algorithme PG |
| er | Algorithme RND |
| rg | Algorithme RG |
| o | Algorithme RO |

<!-- Source EN PDF p.371; unit 4100 -->

9.16.3.26  CalibDb_Dpcc_Expert_Mode_t

<!-- Source EN PDF p.371; unit 4101 -->

-Description -Définition des propriétés du mode expert de l'outil

<!-- Source EN PDF p.371; unit 4102 -->

Définition

<!-- Source EN PDF p.371; unit 4103 -->

```text
 typedef struct CalibDb_Dpcc_Expert_Mode_s
 {
     float              iso[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_Enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      grayscale_mode;
     unsigned char      rk_out_sel[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      dpcc_out_sel[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_rb_3x3[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_g_3x3[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_inc_rb_center[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_inc_g_center[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_fix_set[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_set3[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_set2[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_set1[CALIBDB_DPCC_MAX_ISO_LEVEL];
     CalibDb_Dpcc_set_t set[3];
 } CalibDb_Dpcc_Expert_Mode_t;
```

<!-- Source EN PDF p.372; unit 4104 -->

Membres

<!-- Source EN PDF p.372; unit 4105 -->

| Nom du membre | Descriptif |
|---|---|
| iso | ISO Environnement |
| stage1_Enable | Valeur par défaut 1 |
| grayscale_mode | Interrupteur en mode noir et blanc, 0: éteint, 1: allumé |
| rk_out_sel | Mode de jugement du pixel mort RK, 0: mode 1, 1: mode 2, 2: mode 3 |
| dpcc_out_sel | Mode de correction du pixel mort, 0: médiane, 1: mode RK |
| stage1_rb_3x3 | Valeur par défaut : 0 |
| stage1_g_3x3 | Valeur par défaut : 0 |
| stage1_inc_rb_center | Valeur par défaut 1 |
| stage1_inc_g_center | Valeur par défaut 1 |
| stage1_use_fix_set | Interrupteur de pixel mort intégré, 0: éteint, 1: allumé |
| stage1_use_set3 | Le troisième pixel mort de l'arrêt de la condition dans le set_cell, 0: désactivé, 1: ouvert |
| stage1_use_set2 | Le deuxième pixel mort condition de jugement interrupteur dans le set_cell, 0: désactivé, 1: sur |
| stage1_use_set1 | Le premier interrupteur mort de la condition de jugement pixel dans le set_cell, 0: désactivé, 1: sur |

<!-- Source EN PDF p.372; unit 4106 -->

9.16.3.27  CalibDb_Dpcc_t

<!-- Source EN PDF p.372; unit 4107 -->

-Description -Définition des propriétés de l'outil DPCC

<!-- Source EN PDF p.372; unit 4108 -->

Définition

<!-- Source EN PDF p.372; unit 4109 -->

```text
 typedef struct CalibDb_Dpcc_s
 {
     int                        enable;
     char                       version[64];
     CalibDb_Dpcc_Fast_Mode_t   fast;
     CalibDb_Dpcc_Expert_Mode_t expert;
     CalibDb_Dpcc_Pdaf_t        pdaf;
     CalibDb_Dpcc_Sensor_t      sensor_dpcc;
 } CalibDb_Dpcc_t;
```

<!-- Source EN PDF p.372; unit 4110 -->

Membre

<!-- Source EN PDF p.373; unit 4111 -->

| Nom du membre | Descriptif |
|---|---|
| activer | Fonction de commutation |
| version | Version |
| rapide | Mode rapide |
| expert | Mode expert |
| Pdaf | Condition de pixel mort en mode fonction PADF SPC |
| sensor_dpcc | Paramètres de correction du pixel mort du module DPCC côté capteur |

<!-- Source EN PDF p.373; unit 4112 -->

9.16.3.28  rk_aiq_dpcc_attrib_t

<!-- Source EN PDF p.373; unit 4113 -->

-Description -Définition des propriétés DPCC

<!-- Source EN PDF p.373; unit 4114 -->

Définition

<!-- Source EN PDF p.373; unit 4115 -->

```text
 typedef struct rk_aiq_dpcc_attrib_s
 {
     AdpccOPMode_t       eMode;
     Adpcc_Auto_Attr_t   stAuto;
     Adpcc_Manual_Attr_t stManual;
     CalibDb_Dpcc_t      stTool;
 } rk_aiq_dpcc_attrib_t;
```

<!-- Source EN PDF p.373; unit 4116 -->

Membre

<!-- Source EN PDF p.373; unit 4117 -->

| Nom du membre | Descriptif |
|---|---|
| eMode | Modèle d'API |
| stAuto | Mode DPCC automatique |
| stManual | Mode DPCC manuel |
| stTool | Outils Mode DPCC |

<!-- Source EN PDF p.373; unit 4118 -->

### 9.17 LSC {#917---lsc}

<!-- Source EN PDF p.373; unit 4119 -->

#### 9.17.1 Description de l'élément {#9171--description-of-the-feature}

<!-- Source EN PDF p.373; unit 4120 -->

La correction de l'ombrage des lentilles est de résoudre la situation des ombres autour de l'objectif en raison des caractéristiques optiques de l'objectif, en raison de la réfraction optique inégale de l'objectif.

<!-- Source EN PDF p.374; unit 4121 -->

#### 9.17.2 Référence API au niveau du module {#9172--module-level-api-reference}

<!-- Source EN PDF p.374; unit 4122 -->

9.17.2.1  rk_aiq_user_api2_alsc_SetAttrib

<!-- Source EN PDF p.374; unit 4123 -->

- Description -Déterminez les propriétés de correction de l'ombre de la lentille.

<!-- Source EN PDF p.374; unit 4124 -->

-Grammar

<!-- Source EN PDF p.374; unit 4125 -->

```text
 XCamReturn
 rk_aiq_user_api2_alsc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lsc_attrib_t attr);
```

<!-- Source EN PDF p.374; unit 4126 -->

-Paramètres

<!-- Source EN PDF p.374; unit 4127 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés de correction de l'ombre de lentille | Entrée |

<!-- Source EN PDF p.374; unit 4128 -->

Valeur de retour

<!-- Source EN PDF p.374; unit 4129 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.374; unit 4130 -->

[Exigences]

<!-- Source EN PDF p.374; unit 4131 -->

En-tête : rk_aiq_user_api2_alsc.h

<!-- Source EN PDF p.374; unit 4132 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.374; unit 4133 -->

9.17.2.2  rk_aiq_user_api2_alsc_GetAttrib

<!-- Source EN PDF p.374; unit 4134 -->

Description Obtenir les propriétés de correction d'ombre de l'objectif.

<!-- Source EN PDF p.374; unit 4135 -->

-Grammar

<!-- Source EN PDF p.374; unit 4136 -->

```text
 XCamReturn
 rk_aiq_user_api2_adebayer_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lsc_attrib_t *attr);
```

<!-- Source EN PDF p.374; unit 4137 -->

-Paramètres

<!-- Source EN PDF p.375; unit 4138 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés de correction de l'ombre de lentille | Sortie |

<!-- Source EN PDF p.375; unit 4139 -->

Valeur de retour

<!-- Source EN PDF p.375; unit 4140 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.375; unit 4141 -->

[Exigences]

<!-- Source EN PDF p.375; unit 4142 -->

En-tête : rk_aiq_user_api2_alsc.h

<!-- Source EN PDF p.375; unit 4143 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.375; unit 4144 -->

#### 9.17.3 Type de données {#9173--data-type}

<!-- Source EN PDF p.375; unit 4145 -->

9.17.3.1  rk_aiq_lsc_attrib_t

<!-- Source EN PDF p.375; unit 4146 -->

Description Définir les propriétés de correction de l'ombre de la lentille ISP.

<!-- Source EN PDF p.375; unit 4147 -->

Définition

<!-- Source EN PDF p.375; unit 4148 -->

```text
 typedef struct rk_aiq_lsc_attrib_s {
     bool byPass;
     rk_aiq_lsc_op_mode_t mode;
     rk_aiq_lsc_mlsc_attrib_t stManual;
     rk_aiq_uapi_sync_t sync;
 } rk_aiq_lsc_attrib_t;
```

<!-- Source EN PDF p.375; unit 4149 -->

Membre

<!-- Source EN PDF p.375; unit 4150 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Fonctionnalité synchrone/synchrone de l'interface, voir la description de définition rk_aiq_uapi_sync_t, voir la section **Aperçu/Description API" |
| contour | Module LSC activer 1: hors 0: activer |
| mode | Paramètres du mode |
| stManual | Paramètres en mode manuel |

<!-- Source EN PDF p.376; unit 4151 -->

9.17.3.2  rk_aiq_lsc_op_mode_t

<!-- Source EN PDF p.376; unit 4152 -->

- Description -Définition du mode de fonctionnement de correction de l'ombre de la lentille ISP.

<!-- Source EN PDF p.376; unit 4153 -->

Définition

<!-- Source EN PDF p.376; unit 4154 -->

```text
 typedef enum rk_aiq_lsc_op_mode_s {
     RK_AIQ_LSC_MODE_INVALID                     = 0,        /**< initialization
 value */
     RK_AIQ_LSC_MODE_MANUAL                      = 1,        /**< run manual lens
 shading correction */
     RK_AIQ_LSC_MODE_AUTO                        = 2,        /**< run auto lens
 shading correction */
     RK_AIQ_LSC_MODE_MAX
 } rk_aiq_lsc_op_mode_t;
```

<!-- Source EN PDF p.376; unit 4155 -->

Membre

<!-- Source EN PDF p.376; unit 4156 -->

| Nom du membre | Descriptif |
|---|---|
| RK_AIQ_LSC_MODE_INVALID | Mode non valide |
| RK_AIQ_LSC_MODE_MANUAL | Mode manuel |
| RK_AIQ_LSC_MODE_AUTO | Mode automatique |

<!-- Source EN PDF p.376; unit 4157 -->

9.17.3.3  rk_aiq_lsc_table_t

<!-- Source EN PDF p.376; unit 4158 -->

-Description -Définissez la table de correction de l'ombre de la lentille ISP.

<!-- Source EN PDF p.376; unit 4159 -->

Définition

<!-- Source EN PDF p.376; unit 4160 -->

```text
 typedef struct rk_aiq_lsc_table_s {
     unsigned short r_data_tbl[LSC_DATA_TBL_SIZE];
     unsigned short gr_data_tbl[LSC_DATA_TBL_SIZE];
     unsigned short gb_data_tbl[LSC_DATA_TBL_SIZE];
     unsigned short b_data_tbl[LSC_DATA_TBL_SIZE];
 } rk_aiq_lsc_table_t;
```

<!-- Source EN PDF p.376; unit 4161 -->

Membre

<!-- Source EN PDF p.377; unit 4162 -->

| Nom du membre | Descriptif |
|---|---|
| r_data_tbl | Tableau de correction des composants R Le nombre d'éléments est [17x17] plage de valeurs [1~7.99] bits entiers plus élevés de 3bits plus bas 8bit décimales |
| gr_data_tbl | Le nombre d'éléments dans le tableau de correction des composants GR est [17x17] valeur plage [1~7.99] bits entiers 3bit plus élevés moins 8bit décimales |
| gb_data_tbl | Tableau de correction des composants GB Le nombre d'éléments est [17x17] plage de valeurs [1~7.99] 3bits plus élevés bit inférieur 8bit décimales |
| b_data_tbl | Le nombre d'éléments dans le tableau de correction des composants B est [17x17] valeur plage [1~7.99] 3bits plus élevé entier bit moins 8bit décimales |

<!-- Source EN PDF p.379; unit 4163 -->

### 9.18 CPG {#918---gic}

<!-- Source EN PDF p.379; unit 4164 -->

#### 9.18.1 Description de la caractéristique {#9181--description-of-the-feature}

<!-- Source EN PDF p.379; unit 4165 -->

Le module GIC est utilisé pour corriger le déséquilibre entre les deux canaux de Gr et Gb et améliorer la qualité d'image de certaines scènes.

<!-- Source EN PDF p.379; unit 4166 -->

#### 9.18.2 Référence API au niveau du module {#9182--module-level-api-reference}

<!-- Source EN PDF p.379; unit 4167 -->

9.18.2.1  rk_aiq_user_api2_agic_v2_SetAttrib

<!-- Source EN PDF p.379; unit 4168 -->

-Description -Déterminez les propriétés du logiciel GIC.

<!-- Source EN PDF p.379; unit 4169 -->

-Grammar

<!-- Source EN PDF p.379; unit 4170 -->

```text
 XCamReturn rk_aiq_user_api2_agic_v2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 const rkaiq_gic_v2_api_attr_t* attr);
```

<!-- Source EN PDF p.379; unit 4171 -->

-Paramètres

<!-- Source EN PDF p.379; unit 4172 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure des biens logiciels du CPG | Entrée |

<!-- Source EN PDF p.379; unit 4173 -->

Valeur de retour

<!-- Source EN PDF p.379; unit 4174 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.379; unit 4175 -->

[Exigences]

<!-- Source EN PDF p.379; unit 4176 -->

En-tête : rk_aiq_user_api2_agic.h

<!-- Source EN PDF p.379; unit 4177 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.379; unit 4178 -->

Description

<!-- Source EN PDF p.379; unit 4179 -->

Pas.

<!-- Source EN PDF p.380; unit 4180 -->

9.18.2.2  rk_aiq_user_api2_agic_v2_GetAttrib

<!-- Source EN PDF p.380; unit 4181 -->

Description Obtenir les propriétés du logiciel gamma.

<!-- Source EN PDF p.380; unit 4182 -->

-Grammar

<!-- Source EN PDF p.380; unit 4183 -->

```text
 XCamReturn rk_aiq_user_api2_agic_v2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rkaiq_gic_v2_api_attr_t* attr);
```

<!-- Source EN PDF p.380; unit 4184 -->

-Paramètres

<!-- Source EN PDF p.380; unit 4185 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Structure des biens logiciels GIC | Sortie |

<!-- Source EN PDF p.380; unit 4186 -->

Valeur de retour

<!-- Source EN PDF p.380; unit 4187 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.380; unit 4188 -->

[Exigences]

<!-- Source EN PDF p.380; unit 4189 -->

En-tête : rk_aiq_user_api2_agic.h

<!-- Source EN PDF p.380; unit 4190 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.380; unit 4191 -->

Description

<!-- Source EN PDF p.380; unit 4192 -->

#### 9.18.3 Types de données API au niveau du module {#9183--module-level-api-data-types}

<!-- Source EN PDF p.380; unit 4193 -->

9.18.3.1  rkaiq_gic_api_op_mode_t

<!-- Source EN PDF p.380; unit 4194 -->

-Description -Définition du mode d'exploitation GIC

<!-- Source EN PDF p.380; unit 4195 -->

Définition

<!-- Source EN PDF p.380; unit 4196 -->

```text
   typedef enum rkaiq_gic_api_op_mode_e {
       RKAIQ_GIC_API_OPMODE_OFF    = 0,
       RKAIQ_GIC_API_OPMODE_AUTO   = 1,
       RKAIQ_GIC_API_OPMODE_MANUAL = 2,
   } rkaiq_gic_api_op_mode_t;
```

<!-- Source EN PDF p.380; unit 4197 -->

Membre

<!-- Source EN PDF p.381; unit 4198 -->

| Nom du membre | Descriptif |
|---|---|
| RKAIQ_GIC_API_OPMODE_OFF | Mode désactivé du CPG |
| RKAIQ_GIC_API_OPMODE_AUTO | Mode manuel de l'API |
| RKAIQ_GIC_API_OPMODE_MANUAL | Mode manuel |

<!-- Source EN PDF p.381; unit 4199 -->

9.18.3.2  rkaiq_gic_v2_param_selected_t

<!-- Source EN PDF p.381; unit 4200 -->

-Description -Définition des propriétés automatiques/manuelles sous RK3588

<!-- Source EN PDF p.381; unit 4201 -->

Définition

<!-- Source EN PDF p.381; unit 4202 -->

```text
   typedef struct rkaiq_gic_v2_param_selected_s {
       uint32_t iso;
       uint8_t bypass;
       uint8_t gr_ratio;
       uint16_t min_busy_thre;
       uint16_t min_grad_thr1;
       uint16_t min_grad_thr2;
       uint16_t k_grad1;
       uint16_t k_grad2;
       uint16_t gb_thre;
       uint16_t maxCorV;
       uint16_t maxCorVboth;
       uint16_t dark_thre;
       uint16_t dark_threHi;
       uint16_t k_grad1_dark;
       uint16_t k_grad2_dark;
       uint16_t min_grad_thr_dark1;
       uint16_t min_grad_thr_dark2;
       float NoiseScale;
       float NoiseBase;
       float noiseCurve_0;
       float noiseCurve_1;
       float globalStrength;
       uint16_t diff_clip;
   } rkaiq_gic_v2_param_selected_t;
```

<!-- Source EN PDF p.381; unit 4203 -->

Membre

<!-- Source EN PDF p.382; unit 4204 -->

| Nom du membre | Descriptif |
|---|---|
| iso | Œuvres environnementales |
| contour | Réservé, sans utilisation |
| gr_ratio | Réservé, sans utilisation |
| min_busy_thre | Capacité de détection de zone occupée, plage de valeurs [0, 1023], valeur par défaut 160 |
| min_grad_thr1 | Le seuil de nombre des zones non bordées est 1, la valeur de contrôle d'intensité GIC, la plage de valeurs [0, 1023], et la valeur par défaut est 32 |
| min_grad_thr2 | Le seuil de nombre des zones non bordées est 2, la valeur de contrôle d'intensité GIC, la plage de valeurs [0, 1023], et la valeur par défaut est 32 |
| k_grad1 | Le seuil de réponse du bord ( gradient horizontal et vertical) est 1, la plage de valeurs est [0, 15], et la valeur par défaut est 5 |
| k_grad2 | Le seuil de réponse du bord ( gradient horizontal et vertical) est 2, la plage de valeurs est [0, 15], et la valeur par défaut est 1 |
| gb_thre | Facteur d'échelle pour l'échelle, plage de valeurs [0, 15], valeur par défaut 7 |
| maxCorV | Limiter la valeur de compensation maximale de GB dans la zone de bordure, la plage de valeurs est [0, 1023], et la valeur par défaut est 40 |
| maxCorVboth | Limiter la valeur de compensation maximale de GB dans les zones plates (non-côtées), la plage de valeurs est [0, 1023], et la valeur par défaut est 8 |
| dark_thre | Définir la valeur seuil de la zone sombre 1, la plage de valeurs [0,047], la valeur par défaut 120 |
| dark_threHi | Définir la valeur seuil de la zone sombre 2, la plage de valeurs [0, 2047], la valeur par défaut est 240 |
| k_grad1_dark | La valeur seuil du bord ( gradient horizontal et vertical) de la partie sombre de l'image est 1, la plage de valeurs est [0, 15], et la valeur par défaut est 6 |
| k_grad2_dark | Le seuil du degré de réponse du bord ( gradient horizontal et vertical) de la partie sombre de l'image est 2, la plage de valeurs est [0, 15], et la valeur par défaut est 1 |
| min_grad_thr_dark1 | Le seuil pour le nombre de zones non marginales dans la partie sombre de l'image est 1, la plage de valeurs est [0, 1023], et la valeur par défaut est 64 |
| min_grad_thr_dark2 | Le seuil de nombre du nombre de zones non marginales dans la partie sombre de l'image est 2, la plage de valeurs [0, 1023], et la valeur par défaut est 32 |
| noiseCurve_0 | Paramètres de courbe du bruit 1 |
| noiseCurve_1 | Paramètre de profil sonore 2 |
| globalStrength | Le contrôle global ajuste l'intensité de la valeur de compensation GB, la plage de valeurs [0, 2], la valeur par défaut 1 |

<!-- Source EN PDF p.383; unit 4205 -->

| Nom du membre | Descriptif |
|---|---|
| BruitÉcaille | Selon la courbe du bruit, obtenir l'écart type du bruit de point courant et utiliser noise_std *noise_scale pour déterminer la valeur de compensation maximale GB |
| Base sonore | Punir le seuil de réglage du bord d'image, selon le premier gradient et le deuxième résultat de calcul du gradient plus le noise_offset, puis comparer tant qu'une direction gradx&gt;2*grady est considérée comme un bord, ne pas ajuster |
| diff_clip | Limiter la valeur maximale de compensation du GB maximal |

<!-- Source EN PDF p.383; unit 4206 -->

9.18.3.3  rkaiq_gic_v2_api_attr_t

<!-- Source EN PDF p.383; unit 4207 -->

-Description -Définition des attributs GIC

<!-- Source EN PDF p.383; unit 4208 -->

Définition

<!-- Source EN PDF p.383; unit 4209 -->

```text
   typedef struct rkaiq_gic_v2_api_attr_s {
       rk_aiq_uapi_sync_t sync;
       uint8_t gic_en;
       rkaiq_gic_api_op_mode_t op_mode;
       uint32_t iso_cnt;
       rkaiq_gic_v2_param_selected_t auto_params[RKAIQ_GIC_MAX_ISO_CNT];
       rkaiq_gic_v2_param_selected_t manual_param;
   } rkaiq_gic_v2_api_attr_t;
```

<!-- Source EN PDF p.383; unit 4210 -->

Membre

<!-- Source EN PDF p.383; unit 4211 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| gic_en | Commutateur |
| op_mode | Mode de travail |
| iso_cnt | Nombre d'ISO dans le paramètre automatique |
| auto_params | Paramètres automatiques, un ensemble par ISO, le logiciel calcule automatiquement sur la base de l'interpolation ISO |
| manual_param | Paramètres manuels, utilisation fixe de ce groupe de paramètres |

<!-- Source EN PDF p.384; unit 4212 -->

### 9.19 CGJ {#919---cgc}

<!-- Source EN PDF p.384; unit 4213 -->

#### 9.19.1 Description de la caractéristique {#9191--description-of-the-feature}

<!-- Source EN PDF p.384; unit 4214 -->

CGC (Color Gamut Compression) peut définir les paramètres de compression de la gamme de couleurs.

<!-- Source EN PDF p.384; unit 4215 -->

#### 9.19.2 Référence API de niveau fonctionnel {#9192--functional-level-api-reference}

<!-- Source EN PDF p.384; unit 4216 -->

#### 9.19.3 Référence API au niveau du module {#9193--module-level-api-reference}

<!-- Source EN PDF p.384; unit 4217 -->

9.19.3.1  rk_aiq_user_api2_acgc_SetAttrib

<!-- Source EN PDF p.384; unit 4218 -->

Description

<!-- Source EN PDF p.384; unit 4219 -->

Définir les propriétés du module CGC

<!-- Source EN PDF p.384; unit 4220 -->

-Grammar

<!-- Source EN PDF p.384; unit 4221 -->

```text
 XCamReturn rk_aiq_user_api2_acgc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acgc_attrib_t attr);
```

<!-- Source EN PDF p.384; unit 4222 -->

-Paramètres

<!-- Source EN PDF p.384; unit 4223 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du module CGC | Entrée |

<!-- Source EN PDF p.384; unit 4224 -->

Valeur de retour

<!-- Source EN PDF p.384; unit 4225 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.384; unit 4226 -->

[Exigences]

<!-- Source EN PDF p.384; unit 4227 -->

En-tête : rk_aiq_user_api2_acgc.h

<!-- Source EN PDF p.384; unit 4228 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.384; unit 4229 -->

Précautions

<!-- Source EN PDF p.384; unit 4230 -->

attr.param.op_mode = RK_AIQ_OP_MODE_AUTO, les paramètres par défaut intégrés de l'AIQ sont utilisés et attr.param.op_mode = RK_AIQ_OP_MODE_MANUAL, les paramètres CGC peuvent être configurés.

<!-- Source EN PDF p.385; unit 4231 -->

9.19.3.2  rk_aiq_user_api2_acgc_GetAttrib

<!-- Source EN PDF p.385; unit 4232 -->

Description

<!-- Source EN PDF p.385; unit 4233 -->

Obtient les propriétés actuelles du module CGC

<!-- Source EN PDF p.385; unit 4234 -->

-Grammar

<!-- Source EN PDF p.385; unit 4235 -->

```text
 XCamReturn rk_aiq_user_api2_acgc_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acgc_attrib_t* attr);
```

<!-- Source EN PDF p.385; unit 4236 -->

-Paramètres

<!-- Source EN PDF p.385; unit 4237 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriété du module CGC | Sortie |

<!-- Source EN PDF p.385; unit 4238 -->

Valeur de retour

<!-- Source EN PDF p.385; unit 4239 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.385; unit 4240 -->

[Exigences]

<!-- Source EN PDF p.385; unit 4241 -->

En-tête : rk_aiq_user_api2_acgc.h

<!-- Source EN PDF p.385; unit 4242 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.385; unit 4243 -->

#### 9.19.4 Types de données API au niveau du module {#9194--module-level-api-data-types}

<!-- Source EN PDF p.385; unit 4244 -->

9.19.4.1  rk_aiq_uapi_acgc_attrib_t

<!-- Source EN PDF p.385; unit 4245 -->

-Description -Définition des paramètres de l'API du module CGC

<!-- Source EN PDF p.385; unit 4246 -->

Définition

<!-- Source EN PDF p.385; unit 4247 -->

```text
 typedef struct rk_aiq_uapi_acgc_attrib_s {
     rk_aiq_uapi_sync_t sync;
     rk_aiq_acgc_params_t param;
 } rk_aiq_uapi_acgc_attrib_t;
```

<!-- Source EN PDF p.385; unit 4248 -->

Membre

<!-- Source EN PDF p.386; unit 4249 -->

| Nom du membre | Descriptif |
|---|---|
| synchronisation | Pour les définitions de rk_aiq_uapi_sync_t, voir la section Description de l'aperçu/API |
| rk_aiq_acgc_params_t | paramètre cgc |

<!-- Source EN PDF p.386; unit 4250 -->

9.19.4.2  rk_aiq_acgc_params_t

<!-- Source EN PDF p.386; unit 4251 -->

-Description -Définition des paramètres du module CGC

<!-- Source EN PDF p.386; unit 4252 -->

Définition

<!-- Source EN PDF p.386; unit 4253 -->

```text
 typedef struct __cgc_param {
     RKAiqOPMode_t op_mode;
     bool cgc_ratio_en;
     bool cgc_yuv_limit;
 } Cgc_Param_t;
 typedef Cgc_Param_t rk_aiq_acgc_params_t;
```

<!-- Source EN PDF p.386; unit 4254 -->

Membre

<!-- Source EN PDF p.386; unit 4255 -->

| Nom du membre | Descriptif |
|---|---|
| op_mode | mode, RK_AIQ_OP_MODE_AUTO (en utilisant les paramètres intégrés de l'AIQ) ou RK_AIQ_OP_MODE_MANUAL (en utilisant les paramètres configurables par l'utilisateur) |
| cgc_ratio_en | Indique s'il faut activer le mode de compression gamut, valeur par défaut : FALSE |
| cgc_yuv_limit | Indique s'il faut afficher la plage limite, si cgc_yuv_limit = FALSE, contourner CGC, valeur par défaut : FALSE |

<!-- Source EN PDF p.386; unit 4256 -->

## 10. Statistiques {#10---statistics}

<!-- Source EN PDF p.386; unit 4257 -->

### 10.1 Aperçu général {#101---overview}

<!-- Source EN PDF p.386; unit 4258 -->

ISP30 prend en charge le traitement des données d'image pour obtenir les informations statistiques pertinentes requises par l'algorithme de contrôle AWB/AE/AF 3A, qui est à peu près comme suit:

<!-- Source EN PDF p.387; unit 4259 -->

![Figure technique originale — PDF p.387](/assets/localized/figures/en/e0061909610ccb7d02e2.webp)

<!-- Source EN PDF p.387; unit 4260 -->

### 10.2 Description de la caractéristique {#102---description-of-the-feature}

<!-- Source EN PDF p.387; unit 4261 -->

#### 10.2.1 Statistiques de l ' AE {#1021--ae-statistics}

<!-- Source EN PDF p.387; unit 4262 -->

Les statistiques du matériel AE comprennent principalement les éléments suivants :

<!-- Source EN PDF p.387; unit 4263 -->

Statistiques histogrammes pondérées en 256 segments et statistiques moyennes en R/G/B/Y en nombres partiels, basées sur le domaine RAW;

<!-- Source EN PDF p.387; unit 4264 -->

10.2.1.1 Statistiques AE basées sur des graphiques bruts

<!-- Source EN PDF p.387; unit 4265 -->

Les statistiques du module sont divisées en statistiques de luminosité des blocs et en statistiques d'histogramme. Selon la taille des blocs pris en charge et s'il existe des statistiques indépendantes de sous-fenêtre, le mode statistique peut être divisé en mode grand et en mode lite.

<!-- Source EN PDF p.387; unit 4266 -->

mode grand : support maximum 15X15 blocage non indépendant de sous-fenêtre, support minimum 1X1 blocage non indépendant de sous-fenêtre, chaque bloc peut afficher une moyenne de luminance des canaux R/B 10bit et une moyenne de canal G 12bit, par défaut jusqu'à un blocage 15X15; En même temps, 4 sous-fenêtres indépendantes peuvent être configurées, chaque sous-fenêtre indépendante peut afficher la somme de luminosité des canaux R/B 29 bits et de la somme des canaux G 32 bits, et la luminosité moyenne doit être divisée par le nombre de pixels de chaque sous-fenêtre indépendante dans le logiciel. Dans ce mode, les statistiques d'histogramme pondérées sont basées sur le nombre de carreaux et les poids attribués correspondants, et le nombre effectif de pixels dans chaque segment de luminance est de 28bit.

<!-- Source EN PDF p.387; unit 4267 -->

mode lite: support maximum 5X5 blocage de sous-fenêtre non indépendant, support minimum 1X1 blocage de sous-fenêtre non indépendant, chaque bloc peut afficher une luminosité moyenne de canal R/B 10bit et une moyenne de canal G 12bit, par défaut jusqu'à un blocage de 5X5; La configuration de fenêtres pour enfants autonomes n'est pas prise en charge. Dans ce mode, les statistiques histogramme pondérées sont basées sur le nombre de tuiles et les poids correspondants assignés, et le nombre effectif de pixels dans chaque segment de luminance est de 28bit.

<!-- Source EN PDF p.388; unit 4268 -->

3588 plate-forme, mode d'exposition non HDR par défaut, mode BIG (15X15 sous-fenêtre non indépendante), mode HDR 2-frame, mode BIG (15X15 sous-fenêtre non indépendante), mode HDR 3-frame, mode BIG pour cadres courts et longs (15X15 sous-fenêtre non indépendante), cadre moyen en mode LITE (5X5 sous-fenêtre non indépendante)

<!-- Source EN PDF p.388; unit 4269 -->

#### 10.2.2 Statistiques de l'AWB {#1022--awb-statistics}

<!-- Source EN PDF p.388; unit 4270 -->

Statistiques sur le matériel de la Banque mondiale Source :

<!-- Source EN PDF p.388; unit 4271 -->

En mode HDR multi-images, prendre en charge la sélection de 1 des 3 canaux de L/M/S.

<!-- Source EN PDF p.388; unit 4272 -->

En mode linéaire, il n'y a qu'un seul canal de données.

<!-- Source EN PDF p.388; unit 4273 -->

Effectuer des statistiques sur les données après Raw-BLC-LSC

<!-- Source EN PDF p.388; unit 4274 -->

Les statistiques matérielles de l'AWB comprennent les statistiques en points blancs et les statistiques en nombre

<!-- Source EN PDF p.388; unit 4275 -->

Statistiques en points blancs

<!-- Source EN PDF p.388; unit 4276 -->

Enregistrer la valeur cumulative et le nombre de RGins et de BGains dans les zones blanches de 7 sources lumineuses et 2 tailles dans la fenêtre principale

<!-- Source EN PDF p.388; unit 4277 -->

Enregistrer la valeur cumulative et le nombre de RGins et de BGains dans les zones blanches de 4 sources lumineuses et 2 tailles dans la sous-fenêtre

<!-- Source EN PDF p.388; unit 4278 -->

Le RGin et le BGain dans les 4 champs UV ou XY sont ajoutés à la boîte, et le nombre de RGins est ajouté

<!-- Source EN PDF p.388; unit 4279 -->

Statistiques de découpe Image 15x15 tuiles, R, G, B moyenne de tous les points ou points blancs pour chaque bloc

<!-- Source EN PDF p.388; unit 4280 -->

#### 10.2.3 Statistiques AF {#1023--af-statistics}

<!-- Source EN PDF p.388; unit 4281 -->

Statistiques sur les matériels de l'AFHW :

<!-- Source EN PDF p.388; unit 4282 -->

En mode multi-images HDR, prendre en charge la sélection de 1 des 3 canaux de L/M/S. En même temps, les données après synthèse 3 canaux sont prises en charge comme entrée.

<!-- Source EN PDF p.388; unit 4283 -->

En mode linéaire, il n'y a qu'un seul canal de données.

<!-- Source EN PDF p.388; unit 4284 -->

Prise en charge de la sortie FV de 2 bandes de fréquences configurables horizontalement et de la sortie FV de 2 bandes de fréquences configurables dans le sens vertical

<!-- Source EN PDF p.388; unit 4285 -->

ISP30 AF Statistiques matérielles Schéma de bloc du module

<!-- Source EN PDF p.388; unit 4286 -->

![Figure technique originale — PDF p.388](/docs/rockchip-isp30-development/assets/en-p388-X2040.jpg)

<!-- Source EN PDF p.389; unit 4287 -->

### 10.3 Référence API {#103---api-reference}

<!-- Source EN PDF p.389; unit 4288 -->

#### 10.3.1  rk_aiq_uapi_sysctl_get3AStatsBlk {#1031--rk_aiq_uapi_sysctl_get3astatsblk}

<!-- Source EN PDF p.389; unit 4289 -->

Description

<!-- Source EN PDF p.389; unit 4290 -->

Obtenir des statistiques 3A synchrones.

<!-- Source EN PDF p.389; unit 4291 -->

-Grammar

<!-- Source EN PDF p.389; unit 4292 -->

```text
 XCamReturn
 rk_aiq_uapi_sysctl_get3AStatsBlk(const rk_aiq_sys_ctx_t* ctx, rk_aiq_isp_stats_t
 **stats, int timeout_ms);
```

<!-- Source EN PDF p.389; unit 4293 -->

-Paramètres

<!-- Source EN PDF p.389; unit 4294 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| statistiques | Pointeur de la structure statistique | Sortie |
| timeout_ms | Temps mort, -1 signifie une attente infinie jusqu'à ce qu'il y ait une statistique | Entrée |

<!-- Source EN PDF p.389; unit 4295 -->

Valeur de retour

<!-- Source EN PDF p.389; unit 4296 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.389; unit 4297 -->

[Exigences]

<!-- Source EN PDF p.389; unit 4298 -->

En-tête : rk_aiq_user_api_sysctl.h

<!-- Source EN PDF p.389; unit 4299 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.389; unit 4300 -->

#### 10.3.2  rk_aiq_uapi_sysctl_release3AStatsRef {#1032--rk_aiq_uapi_sysctl_release3astatsref}

<!-- Source EN PDF p.389; unit 4301 -->

Description

<!-- Source EN PDF p.389; unit 4302 -->

Relâchez les informations statistiques 3A acquises et utilisez-les avec le rk_aiq_uapi_sysctl_get3AStatsBlk.

<!-- Source EN PDF p.389; unit 4303 -->

-Grammar

<!-- Source EN PDF p.389; unit 4304 -->

```text
 void
 rk_aiq_uapi_sysctl_release3AStatsRef(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_isp_stats_t *stats);
```

<!-- Source EN PDF p.390; unit 4305 -->

-Paramètres

<!-- Source EN PDF p.390; unit 4306 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| statistiques | Pointeur de la structure statistique | Entrée |

<!-- Source EN PDF p.390; unit 4307 -->

Valeur de retour

<!-- Source EN PDF p.390; unit 4308 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.390; unit 4309 -->

[Exigences]

<!-- Source EN PDF p.390; unit 4310 -->

En-tête : rk_aiq_user_api_sysctl.h

<!-- Source EN PDF p.390; unit 4311 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.390; unit 4312 -->

Code de référence

<!-- Source EN PDF p.390; unit 4313 -->

sdk: externe/camera_engine_rkaiq/rkisp_demo/demo/af_algo_demo

<!-- Source EN PDF p.390; unit 4314 -->

### 10.4 Type de données {#104---data-type}

<!-- Source EN PDF p.390; unit 4315 -->

#### 10.4.1  rk_aiq_isp_stats_t {#1041--rk_aiq_isp_stats_t}

<!-- Source EN PDF p.390; unit 4316 -->

-Description -QAI 3A statistiques

<!-- Source EN PDF p.390; unit 4317 -->

Définition

<!-- Source EN PDF p.390; unit 4318 -->

```text
 typedef struct {
     rk_aiq_isp_aec_stats_t aec_stats;
     rk_aiq_isp_awb_stats2_v3x_t awb_stats_v3x;
     rk_aiq_isp_af_stats_t  af_stats;
 } rk_aiq_isp_stats_t;
```

<!-- Source EN PDF p.390; unit 4319 -->

Membre

<!-- Source EN PDF p.390; unit 4320 -->

| Nom du membre | Descriptif |
|---|---|
| aec_stats | Statistiques |
| rk_aiq_isp_awb_stats2_v3x_t | Statistiques |
| af_stats | af statistiques |

<!-- Source EN PDF p.391; unit 4321 -->

#### 10.4.2  RKAiqAecStats_t {#1042--rkaiqaecstats_t}

<!-- Source EN PDF p.391; unit 4322 -->

Description Définition des données AE, voir la description de la fonction de la section AE pour plus de détails.

<!-- Source EN PDF p.391; unit 4323 -->

Définition

<!-- Source EN PDF p.391; unit 4324 -->

```text
 typedef struct RKAiqAecStats_s {
     RkAiqAecHwStatsRes_t ae_data;
     RKAiqAecExpInfo_t ae_exp;
 } RKAiqAecStats_t;
```

<!-- Source EN PDF p.391; unit 4325 -->

Membre

<!-- Source EN PDF p.391; unit 4326 -->

| Nom du membre | Descriptif |
|---|---|
| ae_data | Statistiques du matériel du module AE |
| ae_exp | Informations sur l'exposition des capteurs de module AE |

<!-- Source EN PDF p.391; unit 4327 -->

10.4.2.1  RKAiqAecExpInfo_t

<!-- Source EN PDF p.391; unit 4328 -->

-Description - Information sur le paramètre d'exposition du module AE

<!-- Source EN PDF p.391; unit 4329 -->

Définition

<!-- Source EN PDF p.391; unit 4330 -->

```text
 typedef struct RKAiqAecExpInfo_s {
     RkAiqExpParamComb_t LinearExp;
     RkAiqExpParamComb_t HdrExp[3];
     RkAiqIrisParamComb_t Iris;
     uint16_t line_length_pixels;
     uint32_t frame_length_lines;
     float pixel_clock_freq_mhz;
     CISFeature_t CISFeature;
     RKAiqExpI2cParam_t exp_i2c_params;
 } RKAiqAecExpInfo_t;
```

<!-- Source EN PDF p.391; unit 4331 -->

Membre

<!-- Source EN PDF p.392; unit 4332 -->

| Nom du membre | Descriptif |
|---|---|
| Exp linéaire | Informations sur les paramètres d'exposition pour les modes non HDR, y compris les valeurs réelles d'exposition et les valeurs de registre en format RK |
| HdrExp | Les informations relatives aux paramètres d'exposition pour le mode HDR, y compris les valeurs réelles d'exposition et les valeurs de registre en format RK, supportent jusqu'à 3 expositions-cadres |
| exp_i2c_params | La valeur du registre des capteurs du paramètre exposition, le paramètre de valeur du registre d'exposition utilisé par les systèmes tiers d'AE |
| line_length_pixels | hts, dont la valeur est déterminée par la séquence de configuration du capteur |
| frame_length_lines | vts, dont la valeur est déterminée par la séquence de configuration du capteur |
| pixel_clock_freq_mhz | pclk, en MHz, dont la valeur est déterminée par la séquence de configuration du capteur |

<!-- Source EN PDF p.392; unit 4333 -->

Précautions

<!-- Source EN PDF p.392; unit 4334 -->

HdrExp représente l'information sur les paramètres d'exposition en mode HDR et supporte jusqu'à 3TO1. HDR 2TO1: L' sous-subscrit 0 indique les paramètres d'exposition à cadre court, l' sous-subscrit 1 indique les paramètres d'exposition à cadre long, l' sous-subscrit 2 est invalide; l' sous-subscrit 0 indique les paramètres d'exposition à cadre court, l' sous-subscrit 1 indique les paramètres d'exposition à cadre moyen et l' sous-subscrit 2 indique les paramètres d'exposition à cadre long.

<!-- Source EN PDF p.392; unit 4335 -->

10.4.2.1.1 RkAiqExpParamComb_t

<!-- Source EN PDF p.392; unit 4336 -->

- Description - Détails des paramètres d'exposition du module AE

<!-- Source EN PDF p.392; unit 4337 -->

Membre

<!-- Source EN PDF p.392; unit 4338 -->

```text
 typedef struct {
     RkAiqExpRealParam_t exp_real_params; real value
     RkAiqExpSensorParam_t exp_sensor_params;//RK reg value
 } RkAiqExpParamComb_t;
```

<!-- Source EN PDF p.392; unit 4339 -->

| Nom du membre | Descriptif |
|---|---|
| exp_real_params | La valeur physique réelle de la composante exposition |
| exp_sensor_params | La valeur du capteur pour le composant d'exposition, après la mise en place de l'exposition RK |

<!-- Source EN PDF p.392; unit 4340 -->

```text
 typedef struct RkAiqExpRealParam_s {
     float integration_time;
     float analog_gain;
     float digital_gain;
     float isp_dgain;
     int   iso;
     int   dcg_mode;
 } RkAiqExpRealParam_t;
```

<!-- Source EN PDF p.393; unit 4341 -->

| Nom du membre | Descriptif |
|---|---|
| integration_time | Temps d'intégration de l'exposition en secondes (s) |
| analog_gain | Le gain analogique/Total du capteur en multiples |
| digital_gain | Le gain numérique du capteur, en multiples, est configuré à 1x lorsque le gain numérique du capteur compense la précision du gain analogique, et la valeur globale du gain est écrite au analog_gain |
| isp_dgain | Le gain numérique ISP, en multiples, est actuellement invalide, et la valeur par défaut est 1x |
| iso | La valeur de gain total, ISO représente le gain du système, en constante 50 fois multiple, ISO = Gain total * 50 |
| dcg_mode | Gain de conversion double |

<!-- Source EN PDF p.393; unit 4342 -->

```text
 typedef struct RkAiqExpSensorParam_s {
     unsigned short fine_integration_time;
     unsigned short coarse_integration_time;
     unsigned short analog_gain_code_global;
     unsigned short digital_gain_global;
     unsigned short isp_digital_gain;
 } RkAiqExpSensorParam_t;
```

<!-- Source EN PDF p.393; unit 4343 -->

| Nom du membre | Descriptif |
|---|---|
| fine_integration_time | La valeur de registre fractionnaire de ligne du temps d'intégration de l'exposition du capteur, qui est seulement nécessaire si le capteur supporte les lignes décimales |
| coarse_integration_time | La valeur de registre correspondant au temps d'intégration de l'exposition du capteur, dans le nombre de lignes |
| analog_gain_code_global | Valeurs d'enregistrement correspondant au gain analogique du capteur |
| digital_gain_global | Valeurs d'enregistrement correspondant au gain numérique du capteur |
| isp_digital_gain | Valeur de registre de gain numérique FSI, temporairement invalide |

<!-- Source EN PDF p.393; unit 4344 -->

Précautions

<!-- Source EN PDF p.393; unit 4345 -->

Le gain numérique de différents capteurs a des effets différents, certains pour augmenter la portée de sensibilité, et d'autres pour compléter la précision du gain analogique. Par conséquent, le gain numérique n'est pas énuméré séparément pour cette période, et sa taille et les valeurs de registre correspondantes sont toutes intégrées dans le gain analogique.

<!-- Source EN PDF p.393; unit 4346 -->

Le mode gain de conversion double a trois états, une valeur de -1 signifie que le capteur ne supporte pas DCG, une valeur de 0 indique LCG, et une valeur de 1 indique HCG

<!-- Source EN PDF p.393; unit 4347 -->

10.4.2.1.2 RKAiqExpI2cParam_t

<!-- Source EN PDF p.393; unit 4348 -->

-Description -Module AE I2c paramètres d'exposition (généralement utilisés par des entités tierces)

<!-- Source EN PDF p.393; unit 4349 -->

Définition

<!-- Source EN PDF p.394; unit 4350 -->

```text
 #define MAX_I2CDATA_LEN 64
 typedef struct RKAiqExpI2cParam_s {
     bool           bValid;
     unsigned int   nNumRegs;
     unsigned int   RegAddr[MAX_I2CDATA_LEN];
     unsigned int   AddrByteNum[MAX_I2CDATA_LEN];
     unsigned int   RegValue[MAX_I2CDATA_LEN];
     unsigned int   ValueByteNum[MAX_I2CDATA_LEN];
     unsigned int   DelayFrames[MAX_I2CDATA_LEN];
 } RKAiqExpI2cParam_t;
```

<!-- Source EN PDF p.394; unit 4351 -->

Membre

<!-- Source EN PDF p.394; unit 4352 -->

| Nom du membre | Descriptif |
|---|---|
| bValid | Paramètre I2c efficace enable bit true: utilisez RKAiqExpI2cParam_t pour définir la valeur d'enregistrement (généralement utilisée par un tiers AE); false: Enregistrer la valeur en utilisant les paramètres d'enregistrement au format RK |
| nNumRegs | Nombre de valeurs d'enregistrement fixées |
| AddrByteNum | La longueur du bit de l'adresse du registre, le nombre maximum d'éléments est 64 |
| Valeur de la réserve | Un tableau de valeurs de registre avec un nombre maximum d'éléments de 64 |
| ValeurByteNum | La longueur du bit de la valeur de registre, le nombre maximum d'éléments est 64 |
| Cadre de retard | Enregistrer la valeur différée tableau d'images avec un maximum de 64 |

<!-- Source EN PDF p.394; unit 4353 -->

Précautions

<!-- Source EN PDF p.394; unit 4354 -->

Ce paramètre de registre n'est valide que si l'application AE tierce est vraie et que bValid est vraie, sinon le paramètre de registre au format RK dans le RkAiqExpParamComb_t est utilisé par défaut

<!-- Source EN PDF p.394; unit 4355 -->

Le nombre maximal de valeurs d'enregistrement qui peuvent être définies est de 64

<!-- Source EN PDF p.394; unit 4356 -->

10.4.2.1.3 RkAiqIrisParamComb_t

<!-- Source EN PDF p.394; unit 4357 -->

-Description - Paramètres d'ouverture du module AE

<!-- Source EN PDF p.394; unit 4358 -->

Définition

<!-- Source EN PDF p.394; unit 4359 -->

```text
 typedef struct {
     RkAiqPIrisParam_t   PIris;
     RkAiqDCIrisParam_t  DCIris;
 } RkAiqIrisParamComb_t;
 typedef struct {
     int            step;
     int            gain;
     bool           update;
 } RkAiqPIrisParam_t;
 typedef struct {
     int        pwmDuty; //percent value,range = 0-100
     bool       update;
 } RkAiqDCIrisParam_t;
```

<!-- Source EN PDF p.395; unit 4360 -->

Membre

<!-- Source EN PDF p.395; unit 4361 -->

| Nom du membre | Enfants membres | Descriptif |
|---|---|---|
| Piris | étape gain mise à jour | Paramètres d'ouverture P : P ouverture pas registre valeur P ouverture pas équivalent gain valeur P ouverture pas mise à jour drapeau |
| DCIris | Mise à jour de pwmDuty | Paramètres d'ouverture DC : valeur du cycle de service PWM, plage de valeurs : 1~100 indicateur d'ouverture DC |

<!-- Source EN PDF p.395; unit 4362 -->

10.4.2.2  RkAiqAecHwStatsRes_t

<!-- Source EN PDF p.395; unit 4363 -->

-Description - Statistiques du matériel du module AE

<!-- Source EN PDF p.395; unit 4364 -->

Définition

<!-- Source EN PDF p.395; unit 4365 -->

```text
 typedef struct RkAiqAecHwStatsRes_s {
     Aec_Stat_Res_t chn[3];
     Aec_Stat_Res_t extra;
     struct yuvae_stat yuvae;
     struct sihist_stat sihist;
 } RkAiqAecHwStatsRes_t;
```

<!-- Source EN PDF p.395; unit 4366 -->

Membre

<!-- Source EN PDF p.395; unit 4367 -->

| Nom du membre | Descriptif |
|---|---|
| Chn[3] | Le module AE est basé sur les statistiques du graphique brut (après BLC et AWB), compatible avec les modes HDR et non HDR, et supporte jusqu'à 3TO1 S/M/L |
| supplémentaire | Le module AE est basé sur les statistiques du graphique brut (avant Debayer), et en mode HDR, il représente les statistiques du cadre synthétisé |
| yuvae | Le module AE est basé sur les informations de bloc du diagramme RGB avant gamma [non supporté par la plateforme 3588]. |
| Sihist | Le module AE est basé sur l'information histographique du diagramme RGB pré-gamma [non supporté par la plate-forme 3588] |

<!-- Source EN PDF p.395; unit 4368 -->

Précautions

<!-- Source EN PDF p.395; unit 4369 -->

Aec_Stat_Res_t chn[3]: Représente les statistiques des 3 premiers chemins de données brutes du module HDR Merge. Pour le mode non HDR, l'index correspondant est 0 et tous les autres index sont invalides; le mode HDR 2TO1, lorsque l'index est 0, signifie des statistiques sur le chemin de données à cadre court, l'index 1 indique des statistiques sur le chemin de données à cadre long et l'index 2 est invalide; dans le mode HDR 3TO1, l'index 0 est pour les statistiques sur le chemin de données à cadre court, l'index 1 pour les statistiques sur le chemin de données à cadre moyen et l'index 2 pour le chemin de données à cadre long

<!-- Source EN PDF p.396; unit 4370 -->

statistiques. Le module de statistiques brutes basé sur des graphiques a déjà un module BLC AWB, de sorte que les statistiques brutes sont affectées par la valeur de gain de BLC et AWB. Aec_Stat_Res_t extra: En mode HDR, extra représente les statistiques de graphique brut après le calcul de HDR. Le module statistique comprend avant BLC, AWB, HDRMERGE, TMO et d'autres modules, de sorte que les informations statistiques de ce module sont affectées par le gain de BLC, AWB, HDRMERGE, TMO et d'autres modules. En outre, lorsque le module AF est activé, cette partie des statistiques est invalide.

<!-- Source EN PDF p.396; unit 4371 -->

Pour la plateforme 3588, les informations de bloc et les informations d'histogramme basées sur des placettes RGB prégamma ne sont pas prises en charge

<!-- Source EN PDF p.396; unit 4372 -->

10.4.2.2.1 Aec_Stat_Res_t

<!-- Source EN PDF p.396; unit 4373 -->

-Description -Le module AE est basé sur les statistiques du graphique brut

<!-- Source EN PDF p.396; unit 4374 -->

Définition

<!-- Source EN PDF p.396; unit 4375 -->

```text
 typedef struct Aec_Stat_Res_s {
     //rawae
     struct rawaebig_stat rawae_big;
     struct rawaelite_stat rawae_lite;
     //rawhist
     struct rawhist_stat rawhist_big;
     struct rawhist_stat rawhist_lite;
 } Aec_Stat_Res_t;
```

<!-- Source EN PDF p.396; unit 4376 -->

Membre

<!-- Source EN PDF p.396; unit 4377 -->

| Nom du membre | Descriptif |
|---|---|
| rawae_big | Statistiques de découpage en mode Big basé sur des graphiques RAW |
| rawae_lite | Statistiques de découpage en mode Lite basées sur des graphiques RAW |
| rawhist_big | Statistiques de l'histogramme en mode BIG basées sur des graphiques RAW |
| rawhist_lite | Statistiques histogramme en mode Lite basées sur des graphiques RAW |

<!-- Source EN PDF p.396; unit 4378 -->

Précautions

<!-- Source EN PDF p.396; unit 4379 -->

Pour plus de détails sur la différence entre les modes BIG et LITE, se reporter au module de description de fonction. Il convient de noter que la principale différence entre les modes grand et lite est le nombre de blocs de statistiques par bloc de luminosité moyenne et si des statistiques indépendantes de luminosité moyenne sous-fenêtre sont prises en charge. Les statistiques de l'histogramme en mode BIG et LITE basées sur les tracés RAW ont la même structure de données.

<!-- Source EN PDF p.396; unit 4380 -->

3588 plate-forme, mode d'exposition non HDR par défaut, mode de configuration BIG (15X15 sous-fenêtre non autonome); mode de cadre HDR 2, chaque cadre est mode BIG (15X15 sous-fenêtre non indépendante); mode de cadre HDR 3, mode de cadre BIG pour les cadres courts et longs (15X15 sous-fenêtre non autonome), mode LITE pour cadre moyen (5X5 sous-fenêtre non autonome)

<!-- Source EN PDF p.397; unit 4381 -->

10.4.2.2.2 rawaebig_stat

<!-- Source EN PDF p.397; unit 4382 -->

-Description - Les statistiques en mode grand basé sur le graphique brut comprennent la luminosité moyenne R/G/B de sous-fenêtres non indépendantes 15X15 et la somme de la luminosité R/G/B de 4 sous-fenêtres indépendantes

<!-- Source EN PDF p.397; unit 4383 -->

Définition

<!-- Source EN PDF p.397; unit 4384 -->

```text
 struct rawaebig_stat {
     unsigned short channelr_xy[RAWAEBIG_WIN_NUM];
     unsigned short channelg_xy[RAWAEBIG_WIN_NUM];
     unsigned short channelb_xy[RAWAEBIG_WIN_NUM];
     unsigned int   channely_xy[RAWAEBIG_WIN_NUM]; //not HW!
     unsigned long int wndx_sumr[RAWAEBIG_SUBWIN_NUM];
     unsigned long int wndx_sumg[RAWAEBIG_SUBWIN_NUM];
     unsigned long int wndx_sumb[RAWAEBIG_SUBWIN_NUM];
     unsigned short wndx_channelr[RAWAEBIG_SUBWIN_NUM]; //not HW!
     unsigned short wndx_channelg[RAWAEBIG_SUBWIN_NUM]; //not HW!
     unsigned short wndx_channelb[RAWAEBIG_SUBWIN_NUM]; //not HW!
     unsigned char wndx_channely[RAWAEBIG_SUBWIN_NUM]; //not HW!
 };
 #define RAWAEBIG_WIN_NUM    225
 #define RAWAEBIG_SUBWIN_NUM  4
```

<!-- Source EN PDF p.397; unit 4385 -->

Membre

<!-- Source EN PDF p.397; unit 4386 -->

| Nom du membre | Descriptif |
|---|---|
| channelr_xy | L'information de luminosité moyenne du canal R du mode BIG, carrelage non indépendant de la sous-fenêtre. Nombre de bits valides : 10bit. |
| channelg_xy | Information sur la luminance moyenne du canal G pour les blocs de sous-fenêtres non indépendants en grand mode. Nombre de bits valides : 12bit. |
| channelb_xy | Les informations de luminosité moyennes du canal B du mode BIG sont non indépendantes des tuiles de sous-fenêtre. Nombre de bits valides : 10bit. |
| wndx_sumr | luminosité et informations des canaux R pour les sous-fenêtres indépendantes en grand mode. Nombre de bits valides: 29bit. |
| wndx_sumg | Brillance du canal G et informations pour les sous-fenêtres indépendantes en mode BIG. Nombre de bits valides: 32bit. |
| wndx_sumb | B-canal luminosité et informations pour une sous-fenêtre séparée en grand mode. Nombre de bits valides: 29bit. |

<!-- Source EN PDF p.397; unit 4387 -->

Précautions

<!-- Source EN PDF p.397; unit 4388 -->

Les statistiques en mode Big basé sur le graphique brut, ne contiennent que les statistiques des canaux R/G/B 3, si vous avez besoin de statistiques sur les canaux Y, vous pouvez ajouter du code dans le logiciel pour calculer en fonction des valeurs statistiques R/G/B.

<!-- Source EN PDF p.397; unit 4389 -->

Les statistiques du mode BIG basées sur le graphique RAW, contenant des sous-fenêtres non indépendantes de 15X15, des sous-fenêtres non indépendantes ont une limite de taille minimale et la taille minimale requise est 16X4.

<!-- Source EN PDF p.398; unit 4390 -->

Statistiques en mode BIG basées sur le graphique RAW, contenant 4 sous-fenêtres indépendantes, dont les positions peuvent se chevaucher ou non, avec une taille maximale requise, qui ne doit pas dépasser 2k x 1k.

<!-- Source EN PDF p.398; unit 4391 -->

Les paramètres channely_xy, wndx_channelr, wndx_channelg, wndx_channelb et wndx_channely dans la structure sont tous des paramètres de calcul logiciel, qui doivent être calculés en ajoutant du code par logiciel et calculés en fonction des valeurs statistiques matérielles.

<!-- Source EN PDF p.398; unit 4392 -->

10.4.2.2.3 rawaelite_stat

<!-- Source EN PDF p.398; unit 4393 -->

Description - Les statistiques du mode lite basées sur le graphique brut incluent 5X5 non indépendant sous-bloc de fenêtre R/G/B luminosité moyenne

<!-- Source EN PDF p.398; unit 4394 -->

Définition

<!-- Source EN PDF p.398; unit 4395 -->

```text
 struct rawaelite_stat {
     unsigned short channelr_xy[RAWAELITE_WIN_NUM];
     unsigned short channelg_xy[RAWAELITE_WIN_NUM];
     unsigned short channelb_xy[RAWAELITE_WIN_NUM];
     unsigned int   channely_xy[RAWAELITE_WIN_NUM]; not HW!
 };
 #define RAWAELITE_WIN_NUM  25
```

<!-- Source EN PDF p.398; unit 4396 -->

Membre

<!-- Source EN PDF p.398; unit 4397 -->

| Nom du membre | Descriptif |
|---|---|
| channelr_xy | Mode Lite non indépendant sous-fenêtre carrelage canal R moyenne des informations de luminance. Nombre de bits valides : 10bit. |
| channelg_xy | Mode Lite non indépendant sous-fenêtre carrelage g-canal information moyenne de luminance. Nombre de bits valides : 12bit. |
| channelb_xy | Mode Lite non indépendant sous-fenêtre carrelage canal B informations de luminance moyenne. Nombre de bits valides : 10bit. |

<!-- Source EN PDF p.398; unit 4398 -->

Précautions

<!-- Source EN PDF p.398; unit 4399 -->

Les statistiques en mode lite basées sur le graphique brut ne contiennent que les sous-fenêtres R/G/B 3 non indépendantes 5X5, si vous avez besoin de statistiques sur les canaux Y, vous pouvez ajouter du code dans le logiciel pour calculer selon la valeur statistique R/G/B. Les sous-fenêtres non autonomes ont une limite de taille minimale, ce qui nécessite une taille minimale de 16X4.

<!-- Source EN PDF p.398; unit 4400 -->

Le channely_xy dans la structure est un paramètre de calcul logiciel, qui doit être ajouté pour calculer en fonction de la valeur statistique matérielle.

<!-- Source EN PDF p.398; unit 4401 -->

10.4.2.2.4 rawhist_stat

<!-- Source EN PDF p.398; unit 4402 -->

-Description - Statistiques de l'histogramme basées sur les placettes RAW

<!-- Source EN PDF p.398; unit 4403 -->

Définition

<!-- Source EN PDF p.399; unit 4404 -->

```text
 struct rawhist_stat {
     unsigned int bins[RAWHIST_BIN_N_MAX];
 };
 #define RAWHIST_BIN_N_MAX  256
```

<!-- Source EN PDF p.399; unit 4405 -->

Membre

<!-- Source EN PDF p.399; unit 4406 -->

| Nom du membre | Descriptif |
|---|---|
| bacs | L'histogramme est segmenté, avec un total de 256 segments, et le nombre de bits valides dans chaque segment: 28bit |

<!-- Source EN PDF p.399; unit 4407 -->

#### 10.4.3  rk_aiq_isp_awb_stats2_v3x_t {#1043--rk_aiq_isp_awb_stats2_v3x_t}

<!-- Source EN PDF p.399; unit 4408 -->

-Description -Définition des statistiques matérielles de l'équilibre blanc, y compris les statistiques en points blancs et les statistiques en morceaux

<!-- Source EN PDF p.399; unit 4409 -->

Statistiques en points blancs

<!-- Source EN PDF p.399; unit 4410 -->

enregistrer la valeur cumulative et le nombre de RGins et de BGain dans les zones blanches de 7 sources lumineuses et de 2 tailles dans la fenêtre principale;

<!-- Source EN PDF p.399; unit 4411 -->

enregistrer la valeur cumulative et le nombre de RGin et de BGain dans la zone blanche de 4 sources lumineuses et de 2 tailles dans la sous-fenêtre;

<!-- Source EN PDF p.399; unit 4412 -->

4 boîtes supplémentaires de domaine UV ou XY dans le RGin, la valeur cumulative BGain et le nombre;

<!-- Source EN PDF p.399; unit 4413 -->

histogramme de luminosité du point blanc;

<!-- Source EN PDF p.399; unit 4414 -->

Statistiques de découpe Image 15x15 blocs (comme montré dans le schéma de bloc AWB) avec des moyens R, G, B de tous les points ou points blancs pour chaque bloc

<!-- Source EN PDF p.399; unit 4415 -->

![Figure technique originale — PDF p.399](/docs/rockchip-isp30-development/assets/en-p399-X2080.webp)

<!-- Source EN PDF p.399; unit 4416 -->

Figure AWB schéma de bloc

<!-- Source EN PDF p.399; unit 4417 -->

Définition

<!-- Source EN PDF p.400; unit 4418 -->

```text
 typedef struct rk_aiq_isp_awb_stats2_v3x_s {
     //method1
     rk_aiq_awb_stat_wp_res_light_v201_t light[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
     int WpNo2[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
     //method2
     rk_aiq_awb_stat_blk_res_v201_t   blockResult[RK_AIQ_AWB_GRID_NUM_TOTAL];
     //window in pixel domain
     rk_aiq_awb_stat_wp_res_light_v201_t
 multiwindowLightResult[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
     //window in xy or uv domain
     rk_aiq_awb_stat_wp_res_v201_t
 excWpRangeResult[RK_AIQ_AWB_STAT_WP_RANGE_NUM_V201];
     //wpno histogram
     unsigned int WpNoHist[RK_AIQ_AWB_WP_HIST_BIN_NUM];
 } rk_aiq_isp_awb_stats2_v3x_t;
```

<!-- Source EN PDF p.400; unit 4419 -->

Membre

<!-- Source EN PDF p.400; unit 4420 -->

| Nom du membre | Descriptif |
|---|---|
| Lumière | Les statistiques en points blancs se rapportent à différentes sources lumineuses dans la fenêtre principale, jusqu'à RK_AIQ_AWB_MAX_WHITEREGIONS_NUM; |
| Numéro de code | Le nombre de points blancs à l'intersection du domaine XY et du domaine UV sous différentes sources de lumière dans la fenêtre principale, sans décimales. |
| blockResult | L'image d'accumulation RGB de chaque bloc est également découpée, avec un total de 15x15 blocs (RK_AIQ_AWB_GRID_NUM_TOTAL), comme le montre le diagramme de bloc AWB |
| multiwindowLightResult | Statistiques en points blancs sous différentes sources lumineuses dans plusieurs sous-fenêtres (seulement les 4 premières sources lumineuses sont enregistrées, toutes les sources lumineuses peuvent être enregistrées par la méthode du multiplexage par division temporelle), jusqu'à 4 sous-fenêtres |
| excWpRangeResult | Statistiques des points qui tombent dans la zone excludeWpRange (seulement les quatre premières régions de la excludeWpRange sont enregistrées), jusqu'à 4 régions |
| C'est pas vrai. | Histogramme à points blancs Nombre de points blancs par bac, pas de décimales. La valeur du point blanc de la grande boîte XY ou de la boîte XY est déterminée par le registre xyRangeTypeForWpHist. |

<!-- Source EN PDF p.400; unit 4421 -->

Précautions

<!-- Source EN PDF p.400; unit 4422 -->

Si l'utilisateur veut obtenir les résultats des statistiques globales de points blancs de la fenêtre principale, les résultats des statistiques de points blancs de toutes les sources lumineuses peuvent être facilement convertis.

<!-- Source EN PDF p.401; unit 4423 -->

#### 10.4.4  rk_aiq_awb_stat_wp_res_light_v201_t {#1044--rk_aiq_awb_stat_wp_res_light_v201_t}

<!-- Source EN PDF p.401; unit 4424 -->

Description Définition du résultat statistique de points blancs sous une source lumineuse

<!-- Source EN PDF p.401; unit 4425 -->

Définition

<!-- Source EN PDF p.401; unit 4426 -->

```text
 typedef struct rk_aiq_awb_stat_wp_res_light_v201_s {
     rk_aiq_awb_stat_wp_res_v201_t xYType[RK_AIQ_AWB_XY_TYPE_MAX_V201];
 } rk_aiq_awb_stat_wp_res_light_v201_t;
```

<!-- Source EN PDF p.401; unit 4427 -->

Membre

<!-- Source EN PDF p.401; unit 4428 -->

| Nom du membre | Descriptif |
|---|---|
| Type XY | Les statistiques point blanc des boîtes XY de différentes tailles sous une source lumineuse, jusqu'à RK_AIQ_AWB_XY_TYPE_MAX_V201 boîtes, c'est-à-dire, 2 boîtes |

<!-- Source EN PDF p.401; unit 4429 -->

#### 10.4.5  rk_aiq_awb_stat_wp_res_v201_t {#1045--rk_aiq_awb_stat_wp_res_v201_t}

<!-- Source EN PDF p.401; unit 4430 -->

-Description -Définition du résultat statistique de point blanc sous la case XY d'une certaine taille d'une source lumineuse, et du résultat statistique de point non blanc dans la zone de point non blanc

<!-- Source EN PDF p.401; unit 4431 -->

Définition

<!-- Source EN PDF p.401; unit 4432 -->

```text
 typedef struct rk_aiq_awb_stat_wp_res_v201_s {
     long long WpNo;
     long long RgainValue;
     long long BgainValue;
 } rk_aiq_awb_stat_wp_res_v201_t;
```

<!-- Source EN PDF p.401; unit 4433 -->

Membre

<!-- Source EN PDF p.401; unit 4434 -->

| Nom du membre | Descriptif |
|---|---|
| Numéro de la commande | Nombre de points blancs, nombre entier de bits 22 bits, 10 bits décimales. où WpNo = ISP matériel statistiques point blanc / 2^10. |
| Valeur de la marge | Cumul des canaux R point blanc, nombre entier de bits 22 bits, 10ibit décimales |
| Valeur | Somme cumulée du canal G point blanc, bits entiers 22 bits, 10ibit décimales |

<!-- Source EN PDF p.402; unit 4435 -->

#### 10.4.6  rk_aiq_awb_stat_blk_res_v201_t {#1046--rk_aiq_awb_stat_blk_res_v201_t}

<!-- Source EN PDF p.402; unit 4436 -->

-Description -Définissez les résultats statistiques pour chaque bloc.

<!-- Source EN PDF p.402; unit 4437 -->

Si blkMeasureMode = =RK_AIQ_AWB_BLK_STAT_MODE_ALL_V201, le résultat enregistré est la somme cumulative de tous les points du bloc;

<!-- Source EN PDF p.402; unit 4438 -->

Si blkMeasureMode = =RK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201, le résultat de l'enregistrement est la somme cumulative de tous les points blancs du bloc;

<!-- Source EN PDF p.402; unit 4439 -->

où blkMeasureMode est le registre qui contrôle le contenu statistique du bloc.

<!-- Source EN PDF p.402; unit 4440 -->

Définition

<!-- Source EN PDF p.402; unit 4441 -->

```text
 typedef struct rk_aiq_awb_stat_blk_res_v201_s {
     long long WpNo;
     long long Rvalue;
     long long Gvalue;
     long long Bvalue;
 } rk_aiq_awb_stat_blk_res_v201_t;
```

<!-- Source EN PDF p.402; unit 4442 -->

Membre

<!-- Source EN PDF p.402; unit 4443 -->

| Nom du membre | Descriptif |
|---|---|
| Numéro de la commande | Le nombre de points dans le bloc |
| Valeur | L'accumulation de tous les canaux R point dans le bloc |
| Valeur | L'accumulation de tous les canaux RG point dans le bloc |
| Valeur | L'accumulation de tous les canaux RB point dans le bloc et |

<!-- Source EN PDF p.402; unit 4444 -->

#### 10.4.7  rk_aiq_af_algo_stat_v30_t {#1047--rk_aiq_af_algo_stat_v30_t}

<!-- Source EN PDF p.402; unit 4445 -->

-Description -Définition des statistiques AF

<!-- Source EN PDF p.402; unit 4446 -->

Définition

<!-- Source EN PDF p.402; unit 4447 -->

```text
 typedef struct {
     unsigned int wndb_luma;
     unsigned int wndb_sharpness;
     unsigned int winb_highlit_cnt;
     unsigned int wnda_luma[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_v1[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_v2[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_h1[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_h2[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wina_highlit_cnt[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int int_state;
     struct timeval focus_starttim;
     struct timeval focus_endtim;
     struct timeval zoom_starttim;
     struct timeval zoom_endtim;
     int64_t sof_tim;
     int focusCode;
     int zoomCode;
     bool focusCorrection;
     bool zoomCorrection;
     float angleZ;
 } rk_aiq_af_algo_stat_v30_t;
```

<!-- Source EN PDF p.403; unit 4448 -->

Membre

<!-- Source EN PDF p.403; unit 4449 -->

| Nom du membre | Descriptif |
|---|---|
| wndb_luma | La valeur de luminosité de la fenêtre autonome, |
| wndb_sharpness | La valeur de clarté de la fenêtre autonome |
| winb_highlit_cnt | La valeur de point fort de la fenêtre autonome |
| wnda_luma | La valeur de luminosité de la sous-fenêtre 15*15 sous la fenêtre principale |
| wnda_fv_v1 | V1 valeur de clarté de 15*15 sous la fenêtre principale |
| wnda_fv_v2 | Valeur de netteté V2 de 15*15 sous la fenêtre principale |
| wnda_fv_h1 | Valeur de clarté H1 de 15*15 sous la fenêtre principale |
| wnda_fv_h2 | Valeur de clarté H2 de 15*15 sous la fenêtre principale |
| wina_highlit_cnt | La valeur de point culminant de la sous-fenêtre 15*15 sous la fenêtre principale |
| int_state | L'algorithme RK AF est utilisé, qui peut être ignoré |
| focus_starttim | L'algorithme RK AF est utilisé, qui peut être ignoré |
| focus_endtim | L'algorithme RK AF est utilisé, qui peut être ignoré |
| zoom_starttim | L'algorithme RK AF est utilisé, qui peut être ignoré |
| zoom_endtim | L'algorithme RK AF est utilisé, qui peut être ignoré |
| sof_tim | Le temps de début de la trame de ce cadre de données en ns |
| focusCode | L'algorithme RK AF est utilisé, qui peut être ignoré |
| zoomCode | L'algorithme RK AF est utilisé, qui peut être ignoré |
| focusCorrection | L'algorithme RK AF est utilisé, qui peut être ignoré |
| zoomCorrection | L'algorithme RK AF est utilisé, qui peut être ignoré |
| angleZ | L'algorithme RK AF est utilisé, qui peut être ignoré |

<!-- Source EN PDF p.404; unit 4450 -->

## 11. Déboguer & FAQ {#11---debug--faq}

<!-- Source EN PDF p.404; unit 4451 -->

### 11.1 Comment obtenir le numéro de version {#111---how-to-get-the-version-number}

<!-- Source EN PDF p.404; unit 4452 -->

AIQ fournit la date de sortie de la version, la version AIQ, la version IQ parser et les informations de version de chaque module d'algorithme de ISP.

<!-- Source EN PDF p.404; unit 4453 -->

11.1.10.1 Obtenez des informations abrégées sur la version

<!-- Source EN PDF p.404; unit 4454 -->

```text
 strings librkaiq.so | grep -w AIQ
 AIQ: v0.1.6
```

<!-- Source EN PDF p.404; unit 4455 -->

11.1.1.2 Obtenir des informations complètes sur la version

<!-- Source EN PDF p.404; unit 4456 -->

1\. La bibliothèque aiq du SDK est compilée dans la version de publication par défaut, et vous devez la modifier dans la version Debug, recompiler la bibliothèque aiq et la mettre à jour sur l'appareil.

<!-- Source EN PDF p.404; unit 4457 -->

```text
SDK/external/camera_engine_rkaiq/CMakeLists.txt:
```

<!-- Source EN PDF p.404; unit 4458 -->

```text
if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
add_definitions(-DBUILD_TYPE_DEBUG)
endif()
```

<!-- Source EN PDF p.404; unit 4459 -->

Passé à :

<!-- Source EN PDF p.404; unit 4460 -->

```text
#if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
add_definitions(-DBUILD_TYPE_DEBUG)
#endif()
```

<!-- Source EN PDF p.404; unit 4461 -->

2\. Sous le niveau d'impression par défaut, la bibliothèque AIQ chargée et en cours d'exécution ne sera pas imprimée, vous pouvez définir le niveau de log du module xcore pour imprimer les informations de la version AIQ:

<!-- Source EN PDF p.404; unit 4462 -->

```text
 export persist_camera_engine_log=0x1000000ff2
```

<!-- Source EN PDF p.404; unit 4463 -->

3\. Les informations relatives à la version imprimée au début de l'AIQ sont les suivantes :

<!-- Source EN PDF p.404; unit 4464 -->

```text
 ************************** VERSION INFOS **************************
 version release date: 2020-06-05
                  AIQ: v0.1.6
            IQ PARSER: v1.0.0
 RK INTEGRATED ALGO MODULES:
                  AWB: v0.0.9
                  AEC: v0.1.1
                   AF: v0.0.9
                 AHDR: v0.0.9
                  ANR: v0.0.9
               ASHARP: v0.0.9
              ADEHAZE: v0.0.9
               AGAMMA: v0.0.9
               A3DLUT: v0.0.9
                 ABLC: v0.0.9
                 ACCM: v0.0.9
                 ACGC: v0.0.9
                  ACP: v0.0.9
             ADEBAYER: v0.0.1
                ADPCC: v0.0.9
                 AGIC: v0.0.9
                  AIE: v0.0.1
                ALDCH: v0.0.9
                 ALSC: v0.0.9
                 AORB: v0.0.9
                 AR2Y: v0.0.9
                  ASD: v0.0.9
                 AWDR: v0.0.9
 ************************ VERSION INFOS END ************************
```

<!-- Source EN PDF p.405; unit 4465 -->

#### 11.1.1 Description de la règle de correspondance des numéros de version {#1111--version-number-matching-rule-description}

<!-- Source EN PDF p.405; unit 4466 -->

Les règles de correspondance entre l'AIQ et IQ Tool et le pilote ISP sont les suivantes:

<!-- Source EN PDF p.405; unit 4467 -->

v A . B. C

<!-- Source EN PDF p.405; unit 4468 -->

où B est la représentation de base-16, bit[0:3] identifie la version correspondante de AIQ et IQ Tool, et bit[4:7] identifie la version correspondante du pilote AIQ et ISP, par exemple:

<!-- Source EN PDF p.405; unit 4469 -->

Le pilote ISP:v 1. 0x3.0 correspond à AIQ:v1.0x30.0 et AIQ:v1.0x40.0.

<!-- Source EN PDF p.405; unit 4470 -->

IQ tool:v 1. 0x3.0 correspond à AIQ:v1.0x33.0 et AIQ:v1.0x30.0, où le numéro de version C de l'AIQ n'est pas 0, il peut y avoir un décalage de version, pour l'IQ Tool matching, il est recommandé d'utiliser la version AIQ avec le numéro de version 0 de C en premier.

<!-- Source EN PDF p.405; unit 4471 -->

### 11.2 Registre des QAI {#112---aiq-log}

<!-- Source EN PDF p.405; unit 4472 -->

#### 11.2.1 Aperçu général {#1121--overview}

<!-- Source EN PDF p.405; unit 4473 -->

AIQ utilise 64bits pour représenter le niveau log de tous les modules, et les bitmaps et descriptions de chaque module sont les suivants:

<!-- Source EN PDF p.405; unit 4474 -->

```text
 bit: [63-39]   38      37       36    35   34     33    32    31
 mean:  [U]   [CAMHW][ANALYZER][XCORE][ASD][ACGC][AFEC][AORB][ASHARP]
 bit:  30   29   28     27     26       25      24   23       22
 mean:[AIE][ACP][ACSM][ALDCH][A3DLUT][ADEHAZE][AWDR][AGAMMA][ACCM]
 bit:      21     20    19   18    17    16     15   14  13   12
 mean:[ADEBAYER][AGIC][ALSC][ANR][AHDR][ADPCC][ABLC][AF][AWB][AEC]
 bit:    11-4        3-0
 mean:[sub modules][level]
     [U] means unused now.
     [level] : use 4 bits to define log levels.
     each module log has following ascending levels:
     0: error
     1: warning
     2: info
     3: debug
     4: verbose
     5: low1
     6-7: unused, now the same as debug
     [sub modules] : use bits 4-11 to define the sub modules of each module,
 thespecific meaning of each bit is decided by the module itself. These bitsis
 designed to implement the sub module's log switch.
     [modules] : AEC, AWB, AF ...
     set debug level example:
     eg. set module af log level to debug, and enable all sub modules of af:
     Android:
     setprop persist.vendor.rkisp.log 0x4ff4
     Linux:
     export persist_camera_engine_log=0x4ff4
     And if only want enable the sub module 1 log of af:
     Android:
     setprop persist.vendor.rkisp.log 0x4014
     Linux:
     export persist_camera_engine_log=0x4014
```

<!-- Source EN PDF p.406; unit 4475 -->

Comme expliqué ci-dessus, le niveau de commutation de chaque module est contrôlé en configurant la variable d'environnement persist_camera_engine_log dans l'environnement Linux.

<!-- Source EN PDF p.407; unit 4476 -->

| Module | Déboguer le journal | Registre des verbes |
|---|---|---|
| AE | exportation persist_camera_engine_log=0x1ff3 | Exportation persist_camera_engine_log=0x1ff4 |
| AWB | exportation persist_camera_engine_log=0x2ff3 | exportation persist_camera_engine_log=0x2ff4 |
| AF | Exportation persist_camera_engine_log=0x4ff3 | Exportation persist_camera_engine_log=0x4ff4 |
| HDR | Exportation persist_camera_engine_log=0x20ff3 | Exportation persist_camera_engine_log=0x20ff3 |
| NR | Exportation persist_camera_engine_log=0x40ff3 | Exportation persist_camera_engine_log=0x40ff4 |
| Dehaze | exportation persist_camera_engine_log=0x2000ff3 | exportation persist_camera_engine_log=0x2000ff3 |
| Écarlate | Exportation persist_camera_engine_log=0x80000ff3 | Exportation persist_camera_engine_log=0x80000ff4 |
| CAMHW | Exportation persist_camera_engine_log=0x4000000ff3 | Exportation persist_camera_engine_log=0x4000000ff4 |
|  |  |  |
|  |  |  |
|  |  |  |

<!-- Source EN PDF p.407; unit 4477 -->

Pour afficher le niveau courant du journal, exécutez la commande suivante :

<!-- Source EN PDF p.407; unit 4478 -->

```text
    [root@RV1126_RV1109:/]# echo $persist_camera_engine_log
    0x4014
```

<!-- Source EN PDF p.407; unit 4479 -->

#### 11.2.2 AE {#1122--ae}

<!-- Source EN PDF p.407; unit 4480 -->

11.2.2.1 Guide de configuration

<!-- Source EN PDF p.407; unit 4481 -->

| Niveau du journal | Description et suggestions habilitantes |
|---|---|
| Erreur | Activé par défaut Erreur critique |
| Avertissement | Non activé par erreur Warn par défaut, l'algorithme peut avoir une gestion d'exception pour l'erreur, et l'algorithme peut continuer à fonctionner |
| Informations | Non activé par défaut Informations de débogage de base : Informations de sortie image par image : Aucun Informations sur l'événement : Les informations d'état et de fréquence de l'image dans l'algorithme ne sont généralement imprimées que lors de l'initialisation, du changement de résolution et de la modification des paramètres de configuration Suggestion : Il est utilisé pour connaître l'état et la valeur de vitesse de l'algorithme |

<!-- Source EN PDF p.408; unit 4482 -->

| Niveau du journal | Description et suggestions habilitantes |
|---|---|
| Débogues | Non activé par défaut Informations de débogage de base (augmentation par rapport au niveau Info) : informations de sortie image par image : numéro d'image, exposition appariée avec image, statistiques AE appariées avec image (breille d'image) et valeur de résultat d'exposition Informations sur l'événement : Suggestion : Déboguer des problèmes tels que la luminosité d'image scintillement avec luminosité d'image continue, exposition, et autres informations |
| Verbeux | Non activé par défaut Informations de débogage de base (relatives à l'augmentation du niveau de débogage) : Informations de sortie image par image : informations de résultat liées à l'opération de l'algorithme Informations sur l'événement : Suggestion : Généralement, il n'est pas activé et il est activé lorsque le niveau de débogage ne peut pas juger le problème |

<!-- Source EN PDF p.408; unit 4483 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| bit[4] | Niveau de log lié à la configuration des paramètres AE Suggestion : Lors de la lecture des paramètres de réglage IQ ou API, vous pouvez vérifier si les paramètres de configuration sont corrects en fonction du log. |
| bit[5] | Le module de traitement de l'information AE enregistre le commutateur, qui calcule l'environnement et les indicateurs liés à l'image selon les statistiques AE. Suggestion : Lisez les informations sur la luminosité relatives aux valeurs statistiques. |
| bit[6] | Commutateur de log du module de calcul de l'exposition AE. Suggestion : Lire l'information relative aux résultats de l'exposition |
| bit[7] | niveau log associé à l'algorithme d'ouverture Airis, Suggestion: Problèmes avec ouverture variable. |
| [8:11] | vide |

<!-- Source EN PDF p.408; unit 4484 -->

11.2.2.2 Interprétation des registres

<!-- Source EN PDF p.408; unit 4485 -->

En raison des limites d'espace, seul le niveau de débogage (0x1ff3, correspondant aux informations sur le niveau de débogage de tous les sous-modules d'AE) est interprété ici.

<!-- Source EN PDF p.408; unit 4486 -->

Mode linéaire AE LOG

<!-- Source EN PDF p.409; unit 4487 -->

![Figure technique originale — PDF p.409](/docs/rockchip-isp30-development/assets/en-p409-X2117.webp)

<!-- Source EN PDF p.409; unit 4488 -->

Figure 3-1 LOG DES MODES LINEAIRES

<!-- Source EN PDF p.409; unit 4489 -->

La figure 3-1 montre un exemple de LOG AE en mode linéaire. Ligne1:

<!-- Source EN PDF p.409; unit 4490 -->

```text
Cur-Exp: FrmId=270,gain=0x36a,time=0x576,envChange=0,dcg=-1,pirs=0
```

<!-- Source EN PDF p.409; unit 4491 -->

Informations sur les paramètres d'exposition pour le cadre actuel.

<!-- Source EN PDF p.409; unit 4492 -->

| Nom du membre | Descriptif |
|---|---|
| C'est vrai. | Le numéro de cadre du cadre actuel |
| gain | L'exposition du capteur gagne la valeur de registre pour le cadre actuel |
| heure | La valeur de registre du temps d'exposition du capteur pour le cadre actuel |
| envChange | Indique si la luminosité ambiante a changé brusquement dans le cadre actuel. 0: Pas de changement soudain de luminosité ambiante; 1: mutation de luminosité ambiante |
| dcg | Mode DCG correspondant au cadre actuel. -1: Le capteur ne supporte pas le mode DCG ou ne commute pas le mode DCG à l'intérieur du capteur; 0: mode LCG; 1: mode HCG |
| piments | La position du moteur p-iris d'ouverture du stepper correspondant au cadre actuel. Si la fonction Airis est désactivée, ce paramètre est invalide et sans signification. |

<!-- Source EN PDF p.409; unit 4493 -->

Ligne2:

<!-- Source EN PDF p.409; unit 4494 -->

```text
Last-Res:FrmId=269,gain=0x356,time=0x576,pirs=0
```

<!-- Source EN PDF p.409; unit 4495 -->

Les nouveaux paramètres d'exposition définis par la dernière série d'AE sont certains des mêmes que ceux de (1), et ne seront pas répétés ici. En comparant les données LOG du paramètre d'exposition de la ligne1 et de la ligne2, nous pouvons savoir si l'exposition actuelle est conforme à la nouvelle exposition, c'est-à-dire si la nouvelle exposition a pris effet. Ligne3:

<!-- Source EN PDF p.409; unit 4496 -->

```text
================================= Linear-AE (enter)===============================
```

<!-- Source EN PDF p.409; unit 4497 -->

Entrez le module de contrôle de l'algorithme AE, Linear-AE indique que le mode d'exposition linéaire actuel est présent.

<!-- Source EN PDF p.409; unit 4498 -->

Ligne4:

<!-- Source EN PDF p.409; unit 4499 -->

```text
Framenum=270
```

<!-- Source EN PDF p.409; unit 4500 -->

```text
Cur gain=6.826667,time=0.029987,pirisGain=0,RawMeanluma=29.564444,YuvMeanluma=34.875557,Is Converged=0
```

<!-- Source EN PDF p.410; unit 4501 -->

| Nom du membre | Descriptif |
|---|---|
| Cadre | Le numéro de cadre du cadre actuel |
| gain | La valeur de gain d'exposition du capteur correspondant au cadre actuel |
| heure | La valeur de temps d'exposition du capteur correspondant au cadre actuel |
| pirisGain | La valeur de gain équivalente de l'ouverture p-iris correspondant au cadre courant. Si la fonction Airis est désactivée, ce paramètre est invalide et sans signification. |
| Mélanuma brut | La luminosité de l'image RAW avant Debayer correspondant au cadre courant a été soustraite du niveau noir et multipliée par AWB Gain. |
| YuvMeanluma | La luminosité de la figure RGB avant gamma correspondant au cadre courant est utilisée pour juger de l'influence du module après le débayeur sur la luminosité. |
| Est-ce que c'est convergé? | Si l'exposition du cadre actuel a convergé. 0: exposition ne convergent pas; 1: L'exposition a convergé |

<!-- Source EN PDF p.410; unit 4502 -->

Ligne 5 :

<!-- Source EN PDF p.410; unit 4503 -->

```text
AecClmExecute: NewExposure(0.180993) SplitGain(6.033096) SplitIntegrationTime(0.030000) SplitPirisGain(0)
```

<!-- Source EN PDF p.410; unit 4504 -->

| Nom du membre | Descriptif |
|---|---|
| Nouvelle exposition | La nouvelle valeur d'exposition dérivée de l'algorithme de contrôle AE |
| Gain de fractionnement | Nouvelle prise d'exposition du capteur |
| Temps d'intégration fractionné | Temps d'exposition nouveau du capteur |
| SplitPirisGain | Nouvelle valeur de gain équivalente à l'ouverture P-IRIS. Si la fonction Airis est désactivée, ce paramètre est invalide et sans signification. |

<!-- Source EN PDF p.410; unit 4505 -->

Ligne6:

<!-- Source EN PDF p.410; unit 4506 -->

```text
calc result:SetPoint=22.000000,gain=6.023529,time=0.029987,piris=0,reggain=854,regtime=1398
```

<!-- Source EN PDF p.410; unit 4507 -->

La nouvelle exposition qui est finalement établie

<!-- Source EN PDF p.411; unit 4508 -->

| Nom du membre | Descriptif |
|---|---|
| Définir le point | Valeur de luminosité de la cible |
| gain | La valeur finale du gain d'exposition |
| heure | La valeur finale du nouveau temps d'exposition |
| piris | La valeur finale de gain de la nouvelle ouverture P-IRIS. Si la fonction Airis est désactivée, ce paramètre est invalide et sans signification. |
| de la régaine | La valeur de registre correspondant à la valeur finale du gain d'exposition |
| temps de régulation | La valeur de registre correspondant à la nouvelle valeur finale de temps d'exposition |

<!-- Source EN PDF p.411; unit 4509 -->

En résumé, vous pouvez connaître la luminosité du cadre actuel RawMeanLuma et le point de réglage correspondant de la luminosité de la cible. La nouvelle exposition est calculée en comparant la luminosité de l'image avec la luminosité cible. LOG HDR Mode AE :

<!-- Source EN PDF p.411; unit 4510 -->

![Figure technique originale — PDF p.411](/docs/rockchip-isp30-development/assets/en-p411-X2122.webp)

<!-- Source EN PDF p.411; unit 4511 -->

Figure 3-2 LOG AE du mode HDR

<!-- Source EN PDF p.411; unit 4512 -->

Ligne1:

<!-- Source EN PDF p.411; unit 4513 -->

```text
Cur-Exp: FrmId=22,S-gain=0x0,S-time=0x2b6,M-gain=0xb,M-time=0x1a5e,L-gain=0x0,L- time=0x0,envChange=1,dcg=-1--1--1,Piris=0
```

<!-- Source EN PDF p.411; unit 4514 -->

Informations sur les paramètres d'exposition pour le cadre actuel.

<!-- Source EN PDF p.412; unit 4515 -->

| Nom du membre | Descriptif |
|---|---|
| C'est vrai. | Le numéro de cadre du cadre actuel |
| Gonflement S/M/L | L'exposition du capteur gagne une valeur de registre correspondant à chaque cadre du HDR actuel. S/M est valide en mode HDR 2 frame; En mode HDR 3, les deux S/M/L sont valides |
| Temps S/M/L | La valeur de registre du temps d'exposition du capteur pour chaque cadre du HDR actuel. S/M est valide en mode HDR 2 frame; En mode HDR 3, les deux S/M/L sont valides |
| envChange | Indique si la luminosité ambiante a changé brusquement dans le cadre actuel. 0: Pas de changement soudain de luminosité ambiante; 1: mutation de luminosité ambiante |
| dcg | Le mode DCG correspondant au cadre actuel correspond à 3 cadres courts, moyens et longs. En mode HDR 2, les deux premières valeurs sont valables, représentant respectivement le mode DCG des cadres courts et longs; En mode HDR 3, les trois valeurs représentent le mode DCG court, moyen et long. -1: Le capteur ne supporte pas le mode DCG ou ne commute pas le mode DCG à l'intérieur du capteur; 0: mode LCG; 1: mode HCG |
| piments | La position du moteur p-iris d'ouverture du stepper correspondant au cadre actuel. Si la fonction Airis est désactivée, ce paramètre est invalide et sans signification. |

<!-- Source EN PDF p.412; unit 4516 -->

Ligne2:

<!-- Source EN PDF p.412; unit 4517 -->

```text
Last-Res:FrmId=20,S-gain=0x5,S-time=0x8ca,M-gain=0x11,M-time=0x1a5e,L-gain=0x0,L- time=0x0
```

<!-- Source EN PDF p.412; unit 4518 -->

Les nouveaux paramètres d'exposition définis par la dernière série d'AE sont certains des mêmes que ceux du paragraphe (1) et ne seront pas répétés ici. En comparant les données LOG du paramètre d'exposition de Line1 et Line2, nous pouvons savoir si l'exposition actuelle est compatible avec la nouvelle exposition, c'est-à-dire si la nouvelle exposition a pris effet.

<!-- Source EN PDF p.412; unit 4519 -->

Ligne3:

<!-- Source EN PDF p.412; unit 4520 -->

```text
================================= HDR-AE (enter)===============================
```

<!-- Source EN PDF p.412; unit 4521 -->

Entrez le module de contrôle de l'algorithme AE, HDR-AE indique que le mode d'exposition HDR actuel est présent.

<!-- Source EN PDF p.412; unit 4522 -->

Ligne4:

<!-- Source EN PDF p.412; unit 4523 -->

```text
AecRun: SMeanLuma=9.342692, MMeanLuma=37.698597,LMeanLuma=0.000000,TmoMeanluma=37.571430,Isconverged=0,Longfr m=0
```

<!-- Source EN PDF p.413; unit 4524 -->

| Nom du membre | Descriptif |
|---|---|
| S/M/LMeanLuma | La luminance moyenne de chaque cadre du HDR actuel. S/M est valide en mode HDR 2 frame; En mode HDR 3, les deux S/M/L sont valides. |
| TmoMeanluma | La sortie de luminance moyenne du module TMO dans le cadre actuel. |
| Convergé | Si l'exposition de chaque cadre du RDH actuel converge. 0: exposition ne convergent pas; 1: exposition a convergé. |
| Fûts longs | L'état du mode de cadre long du cadre actuel. 0: Le mode frame long est éteint; 1: le mode frame long est activé. |

<!-- Source EN PDF p.413; unit 4525 -->

Ligne5:

<!-- Source EN PDF p.413; unit 4526 -->

```text
Framenum=22 Cur Piris=0, Sgain=1.000000,Stime=0.002570,mgain=1.462177,mtime=0.025000,lgain=1.000000,ltime=0.000000
```

<!-- Source EN PDF p.413; unit 4527 -->

| Nom du membre | Descriptif |
|---|---|
| Cadre | Le numéro de cadre du cadre actuel. |
| S/m/lgain | L'exposition du capteur gagne la valeur correspondant au cadre actuel. En mode HDR 2, s/m est valide; en mode HDR 3, les deux s/m/l sont valides. |
| S/m/l fois | La valeur de temps d'exposition du capteur correspondant au cadre courant. En mode HDR 2, s/m est valide; en mode HDR 3, les deux s/m/l sont valides. |
| piris | La valeur de gain équivalente de l'ouverture p-iris correspondant au cadre courant. Si la fonction Airis est désactivée, ce paramètre est invalide et sans signification. |

<!-- Source EN PDF p.413; unit 4528 -->

Ligne6:

<!-- Source EN PDF p.413; unit 4529 -->

```text
S-HighLightLuma=197.250000,S-Target=100.000000,S-GlobalLuma=9.342692,S-Target=19.959433
```

<!-- Source EN PDF p.413; unit 4530 -->

Algorithme de contrôle de cadre court LOG

<!-- Source EN PDF p.413; unit 4531 -->

| Nom du membre | Descriptif |
|---|---|
| S-HighLightLuma | La luminosité de la zone en surbrillance du cadre court actuel. |
| Objectif S | La luminosité de la zone de mise en évidence du cadre court actuel. |
| S-GlobalLuma | Brillante moyenne de la zone actuelle à cadre court. |
| Objectif S | La luminosité cible de la zone actuelle à cadre court. |

<!-- Source EN PDF p.413; unit 4532 -->

Ligne7:

<!-- Source EN PDF p.413; unit 4533 -->

```text
L-LowLightLuma=29.626642,L-Target=48.572094,L-GlobalLuma=37.698597,L-Target=77.620155
```

<!-- Source EN PDF p.413; unit 4534 -->

Algorithme de contrôle de cadre long LOG

<!-- Source EN PDF p.414; unit 4535 -->

| Nom du membre | Descriptif |
|---|---|
| L-LowLightLuma | Brillante zone sombre de cadre long actuel |
| Objectif L | Brillant de cible pour la zone sombre de cadre long actuelle. |
| L-GlobalLuma | Brillante moyenne de la zone mondiale du cadre long actuel. |
| Objectif L | La luminosité de la zone actuelle du cadre long. |

<!-- Source EN PDF p.414; unit 4536 -->

Ligne8:

<!-- Source EN PDF p.414; unit 4537 -->

```text
calc result:piris=0,sgain=1.000000,stime=0.005081,mgain=1.862087,mtime=0.025000,lgain=0.000000,lti me=0.000000
```

<!-- Source EN PDF p.414; unit 4538 -->

AE contrôle la sortie du résultat d'exposition par l'algorithme

<!-- Source EN PDF p.414; unit 4539 -->

| Nom du membre | Descriptif |
|---|---|
| S/m/lgain | La valeur finale de l'exposition du nouveau capteur est plus élevée. En mode HDR 2 frame, s/m est valide; en mode HDR 3, les deux s/m/l sont valides |
| S/m/l fois | La valeur finale du temps d'exposition du nouveau capteur. En mode HDR 2 frame, s/m est valide; en mode HDR 3, les deux s/m/l sont valides |
| piris | La nouvelle ouverture P-IRIS est équivalente à la valeur de gain. Si la fonction Airis est désactivée, ce paramètre est invalide et sans signification. |

<!-- Source EN PDF p.414; unit 4540 -->

#### 11.2.3 AWB {#1123--awb}

<!-- Source EN PDF p.414; unit 4541 -->

11.2.3.1 Guide de configuration

<!-- Source EN PDF p.414; unit 4542 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Erreur | Activé par défaut Erreur critique |
| Avertissement | Activé par erreur Warn par défaut, pour laquelle il peut y avoir une manipulation d'exception en interne. |
| Informations | Non activé par défaut Informations de débogage de base: Informations de sortie image par image: Résultats wbgain Informations sur l'événement: Suggestion: |

<!-- Source EN PDF p.415; unit 4543 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| debug | Non activé par défaut Informations de base sur le débogage (relatives à l'augmentation du niveau d'Info): Informations de sortie du cadre par image: état de convergence de la balance blanche, luminosité ambiante, nombre de points blancs, informations de température de couleur totale, probabilité des quatre premières sources lumineuses à haute probabilité, etc Informations sur l'événement: L'information d'attribut pertinente est imprimée après que l'API AWS soit appelée Recommandation:Quand il y a une limite sur la taille du journal de sortie, ce niveau peut être utilisé pour obtenir des informations clés sur le journal de débogage |
| Verbeux | Non activé par défaut Informations de débogage de base (relatives à l'augmentation du niveau de débogage): Informations de sortie image par image: statistiques point blanc (gain de balance blanche, nombre de points blancs) de chaque source lumineuse, et résultats intermédiaires liés à la stratégie, etc Informations sur l'événement: Suggestion:Il est recommandé d'utiliser ce niveau pour attraper le journal complet des débogages |

<!-- Source EN PDF p.415; unit 4544 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| Bit[4:11] | vide |

<!-- Source EN PDF p.415; unit 4545 -->

11.2.3.2 Interprétation des registres

<!-- Source EN PDF p.415; unit 4546 -->

Voir -Rockchip_Color_Optimization_Guide_ISP2x_CN

<!-- Source EN PDF p.415; unit 4547 -->

#### 11.2.4 AF {#1124--af}

<!-- Source EN PDF p.415; unit 4548 -->

11.2.4.1 Guide de configuration

<!-- Source EN PDF p.415; unit 4549 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Erreur | Activé par défaut Erreur critique |
| Avertissement | Non activé par défaut Erreur Warn, pour laquelle il peut y avoir une manipulation d'exception en interne. |
| Informations | Non activé par défaut Informations de débogage de base : Informations de sortie image par image : Le résultat final de l'algorithme de recherche de focus Informations sur l'événement : suggestion : |

<!-- Source EN PDF p.416; unit 4550 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| debug | Non activé par défaut Informations de débogage de base (augmenté par rapport au niveau Info): Informations de sortie image par image: valeur statistique FV, informations de position du mouvement moteur Informations sur l'événement: Déclencheur de focus, recherche de position claire, zoom, focus suivant, focus Suggestion: Il est recommandé d'utiliser ce niveau pour attraper le journal complet des débogages |
| Verbeux | Non activé par défaut Informations de débogage de base (relatives à l'augmentation du niveau de débogage) : Aucun Informations de sortie image par image: Informations sur l'événement: Recommandation:Aucune |

<!-- Source EN PDF p.416; unit 4551 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| Bit[4:11] | vide |

<!-- Source EN PDF p.416; unit 4552 -->

11.2.4.2 Interprétation des registres

<!-- Source EN PDF p.416; unit 4553 -->

#### 11.2.5 MERGE {#1125--merge}

<!-- Source EN PDF p.416; unit 4554 -->

11.2.5.1 Guide de configuration

<!-- Source EN PDF p.416; unit 4555 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Informations | Non activé par défaut Informations de débogage de base: Informations de sortie image par image: Non encore utilisé Informations sur l'événement: Pas encore utilisé suggestion:Shut down |
| debug | Non activé par défaut Informations de débogage de base : Informations de sortie image par image : Fusionner les informations de débogage Information sur l'événement : Pas encore utilisé suggestion :Actuellement, vous pouvez activer lorsque la luminosité de l'écran ne répond pas aux attentes, ou le rapport de contraste n'est pas suffisant après TMO |
| Verbeux | Non activé par défaut Informations de débogage de base (augmentation par rapport à la note de verbe): Informations de sortie image par image: Informations sur l'exposition Merge Informations sur l'événement: Non encore utilisé Suggestion:Lorsque l'écran clignote, confirmez depuis le journal AE que TMO est activé lors de la mise en clignotant pour le personnel RK d'utiliser des débogages |

<!-- Source EN PDF p.417; unit 4556 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| Bit[4:11] | vide |

<!-- Source EN PDF p.417; unit 4557 -->

11.2.5.2 Interprétation des registres

<!-- Source EN PDF p.417; unit 4558 -->

Lorsque le mode est linéaire, le niveau de log de fusion est le suivant:

<!-- Source EN PDF p.417; unit 4559 -->

![Figure technique originale — PDF p.417](/docs/rockchip-isp30-development/assets/en-p417-X2143.webp)

<!-- Source EN PDF p.417; unit 4560 -->

Lorsque le mode est HDR et que le cadre de base est long, le niveau de log de fusion est 10000000ff3

<!-- Source EN PDF p.417; unit 4561 -->

![Figure technique originale — PDF p.417](/docs/rockchip-isp30-development/assets/en-p417-X2144.webp)

<!-- Source EN PDF p.418; unit 4562 -->

| Nom | Descriptif |
|---|---|
| ID de la trame | Numéro de cadre |
| HDRFrameNum | Nombre de cadres HDR |
| LongFrmMode | Interrupteur de mode image longue, 0: désactivé, 1: allumé |
| FusionApiMode | Modèle d'API |
| EnvLv | Brillante ambiante |
| Déplacer le coef | Variables de mouvement |
| contour | Le bouton de contournement du cadre actuel, 0: désactivé, 1: activé |
| BaseFrm | Mode frame de base, 0: mode frame long, 1: mode frame court |
| OECurve_smooth | La pente de la courbe de surexposition du cadre courant, la plage de valeurs [0,200], est obtenue par la normalisation inverse des paramètres dans JSON, avec un coefficient de 200. |
| OECurve_offset | La valeur de compensation de la courbe de surexposition du cadre courant, dans la plage [108 280]. |
| MDCurveMS_smooth | La pente de la courbe de mouvement entre le cadre et le cadre court dans le cadre courant, la plage de valeur est [0,200], qui est obtenue par la normalisation inverse des paramètres dans JSON avec un coefficient de 200. |
| MDCurveMS_offset | La valeur de décalage de la courbe de mouvement entre le cadre et le cadre court du cadre courant est comprise entre [0,26 100], ce qui est obtenu par la normalisation inverse des paramètres dans JSON avec un coefficient de 100. |
| MDCurveLM_smooth | La pente de la courbe de mouvement entre le cadre de longueur du cadre actuel et le cadre intermédiaire, la plage de valeur est [0,200], obtenue par la normalisation inverse des paramètres dans JSON, avec un coefficient de 200. |
| MDCurveLM_offset | La valeur de décalage de la courbe de mouvement entre le cadre actuel de longueur du cadre et le cadre moyen est comprise entre [0,26 100], ce qui est obtenu par la normalisation inverse des paramètres dans JSON avec un coefficient de 100. |

<!-- Source EN PDF p.418; unit 4563 -->

Lorsque le mode est HDR et que le cadre de base est court, le niveau de log de fusion est 10000000ff3

<!-- Source EN PDF p.418; unit 4564 -->

![Figure technique originale — PDF p.418](/docs/rockchip-isp30-development/assets/en-p418-X2148.webp)

<!-- Source EN PDF p.419; unit 4565 -->

| Nom | Descriptif |
|---|---|
| ID de la trame | Numéro de cadre |
| HDRFrameNum | Nombre de cadres HDR |
| LongFrmMode | Interrupteur de mode image longue, 0: désactivé, 1: allumé |
| FusionApiMode | Modèle d'API |
| EnvLv | Brillante ambiante |
| Déplacer le coef | Variables de mouvement |
| contour | Le bouton de contournement du cadre actuel, 0: désactivé, 1: activé |
| BaseFrm | Mode frame de base, 0: mode frame long, 1: mode frame court |
| OECurve_smooth | La pente de la courbe de surexposition du cadre courant, la plage de valeurs [0,200], est obtenue par la normalisation inverse des paramètres dans JSON, avec un coefficient de 200. |
| OECurve_offset | La valeur de compensation de la courbe de surexposition du cadre courant, dans la plage [108 280]. |
| MDCurve_Coef | Le coefficient de contrôle du cadre actuel, la plage de valeurs [0,1], la valeur par défaut est 0,05 et la précision est 0,0001. |
| MDCurve_ms_thd0 | Le coefficient de contrôle des cadres courts dans le cadre courant est de [0,1], et la valeur par défaut est 0,0 et la précision est 0,1. |
| MDCurve_lm_thd0 | Le coefficient de contrôle du cadre dans la longueur du cadre actuel est de la plage [0,1], et la valeur par défaut est 0,0 et la précision est 0,1. |

<!-- Source EN PDF p.419; unit 4566 -->

#### 11.2.6 RDC {#1126--drc}

<!-- Source EN PDF p.419; unit 4567 -->

11.2.6.1 Guide de configuration

<!-- Source EN PDF p.419; unit 4568 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Informations | Non activé par défaut Informations de débogage de base: Informations de sortie image par image: Non encore utilisé Informations sur l'événement: Pas encore utilisé suggestion:Shut down |
| debug | Non activé par défaut Informations de débogage de base: Informations de sortie image par image: DRC Informations de débogage Informations sur l'événement: Non encore utilisé Recommandation: Activer lorsque la luminosité de l'image ne répond pas aux attentes, ou le rapport de contraste n'est pas suffisant après TMO |

<!-- Source EN PDF p.420; unit 4569 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Verbeux | Non activé par défaut Informations de base sur le débogage (augmentation par rapport à la note de Verbose) : Informations de sortie image par image : informations relatives à l'exposition en RDC Informations sur l'événement : Non encore utilisé Suggestion : Lorsque l'écran clignote, confirmez depuis le journal AE que TMO est activé lors du clignotement pour le personnel de RK d'utiliser des débogages |

<!-- Source EN PDF p.420; unit 4570 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| Bit[4:11] | vide |

<!-- Source EN PDF p.420; unit 4571 -->

11.2.6.2 Interprétation des journaux

<!-- Source EN PDF p.420; unit 4572 -->

Quand le niveau de log RDC est 20ff3

<!-- Source EN PDF p.420; unit 4573 -->

![Figure technique originale — PDF p.420](/docs/rockchip-isp30-development/assets/en-p420-X2155.webp)

<!-- Source EN PDF p.421; unit 4574 -->

| Nom | Descriptif |
|---|---|
| ID de la trame | Numéro de cadre |
| HDRFrameNum | Nombre de cadres HDR |
| LongFrmMode | Interrupteur de mode image longue, 0: désactivé, 1: allumé |
| DRCApiMode | Modèle d'API |
| EnvLv | Brillante ambiante |
| contour | Le bouton de contournement du cadre actuel, 0: désactivé, 1: activé |
| Activer | Commutateur RDC |
| DrcGain | Le bloc courant de la trame RDC gain, plage de valeur [1,8]. |
| Alpha | La valeur actuelle de l'image DrcGain Alpha, la plage de valeurs [0,1]. |
| Couper | La valeur actuelle de la trame DrcGain Clip, plage de valeurs [0,64.] |
| Résistance | HiLight met en évidence le détail de la zone du cadre actuel, plage de valeurs [0,1]. |
| CompresseurMode | Le cadre actuel Mode CompressSetting. |
| LocalWeit | Poids local du cadre actuel, plage de valeurs [0, 1], 0:Global, 1: Tous Local, valeur par défaut 0. |
| LocalAutoActivable | Le cadre actuel est automatiquement le commutateur LocalWeit, la plage de valeur est [0,1], la valeur par défaut est 1, et la précision est 1. |
| LocalAutoWeit | Le cadre actuel a automatiquement une valeur LocalWeit, la plage de valeurs est [0,1], la valeur par défaut est 0,4 et la précision est 0,01. |
| GlobalContrast | Le rapport de contraste global du cadre actuel, la plage de valeurs [0,1], la valeur par défaut est 0 et la précision est 0,01. |
| LoLitContrast | Le rapport de contraste du cadre courant dans la zone à faible volume, la plage de valeurs est [0,1], la valeur par défaut est 0 et la précision est 0,01. |

<!-- Source EN PDF p.421; unit 4575 -->

#### 11.2.7 NR et Sharp {#1127--nrsharp}

<!-- Source EN PDF p.421; unit 4576 -->

11.2.7.1 Guide de configuration

<!-- Source EN PDF p.421; unit 4577 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| erreur | Activé par défaut Informations de débogage de base : Informations de sortie de trame par image : Erreurs critiques dans les impressions qui peuvent provoquer l'écrasement du logiciel Informations sur l'événement : Non encore utilisé Recommandé :Découvrez le |

<!-- Source EN PDF p.422; unit 4578 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Informations | Non activé par défaut Informations de débogage de base : Informations de sortie image par image : toutes les informations d'appel de fonction, aucune valeur de registre n'est imprimée. Plus d'informations dans l'ensemble. Informations sur l'événement : Non encore utilisé Recommandation : Il n'est pas recommandé d'activer cet élément lorsque l'effet n'est pas anormal et qu'il n'y a pas d'erreur. Il est généralement recommandé d'utiliser la commande io pour imprimer les valeurs du registre. |
| debug | Non activé par défaut Informations de débogage de base (relatives à l'augmentation du niveau Info) : Informations de sortie image par image : Toutes les informations d'appel de fonction, y compris l'impression de valeur de registre, les informations d'impression de valeur de registre sont plus. Informations sur l'événement : Non encore utilisé Recommandation : Lorsqu'il y a une erreur grave dans l'effet, il est recommandé d'activer cette option et de la fournir à l'utilisation de rk debug. |

<!-- Source EN PDF p.422; unit 4579 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| Bit[4:11] | vide |

<!-- Source EN PDF p.422; unit 4580 -->

11.2.7.2 Interprétation des journaux

<!-- Source EN PDF p.422; unit 4581 -->

#### 11.2.8 Dhz&Ehz {#1128--dhzehz}

<!-- Source EN PDF p.422; unit 4582 -->

11.2.8.1 Guide de configuration

<!-- Source EN PDF p.422; unit 4583 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Informations | Non activé par défaut Informations de débogage de base: Informations de sortie image par image: Non encore utilisé Informations sur l'événement: Pas encore utilisé suggestion: |
| debug | Non activé par défaut Informations de débogage de base (relatives à l'augmentation du niveau d'Info) : Informations de sortie image par image : DHZ &amp; Informations sur l'événement : suggestion : |

<!-- Source EN PDF p.423; unit 4584 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Verbeux | Non activé par défaut Informations de base sur le débogage (augmentation par rapport à la note de Verbose): Informations de sortie image par image: Non encore utilisé Informations sur l'événement: Non encore utilisé Suggestion: |

<!-- Source EN PDF p.423; unit 4585 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| Bit[4:11] | vide |

<!-- Source EN PDF p.423; unit 4586 -->

11.2.8.2 Interprétation des registres

<!-- Source EN PDF p.423; unit 4587 -->

Lorsque la fonction Enhance est activée, le niveau de log Dehaze est de 2000ff3

<!-- Source EN PDF p.423; unit 4588 -->

![Figure technique originale — PDF p.423](/docs/rockchip-isp30-development/assets/en-p423-X2168.webp)

<!-- Source EN PDF p.423; unit 4589 -->

| Nom | Descriptif |
|---|---|
| ID de la trame | Numéro de cadre |
| byPassProc | Le bouton de contournement du cadre actuel, 0: désactivé, 1: activé |
| ISO | ISO |
| Module Dehaze en | Commutateur de module Dehaze |
| Déhaze en | Interrupteur de fonction Dehaze |
| Améliorer fr | Commutateur de fonction amélioré |
| Hist en | Interrupteur de fonction Hist |
| EnvLv | La luminosité ambiante du cadre actuel |
| enhance_value | Le cadre actuel a une force de contraste générale, la plage de valeurs [0,16] et la plage recommandée [1, 2]. |
| enhance_chroma | Paramètres de réglage améliorés pour la chromaticité du cadre courant, plage de valeurs [0,16], plage recommandée [1, 2]. |
| enhance_value_reg | Le cadre actuel a une valeur générique de force de contraste. |
| enhance_chroma_reg | La valeur REG du paramètre de réglage amélioré pour la chromaticité du cadre actuel. |

<!-- Source EN PDF p.423; unit 4590 -->

Lorsque la fonction Dehaze est activée et que cfg_alpha=0, le niveau de log Dehaze est de 2000ff3

<!-- Source EN PDF p.424; unit 4591 -->

![Figure technique originale — PDF p.424](/docs/rockchip-isp30-development/assets/en-p424-X2172.webp)

<!-- Source EN PDF p.424; unit 4592 -->

| Nom | Descriptif |
|---|---|
| ID de la trame | Numéro de cadre |
| byPassProc | Le bouton de contournement du cadre actuel, 0: désactivé, 1: activé |
| ISO | ISO |
| Module Dehaze en | Commutateur de module Dehaze |
| Déhaze en | Interrupteur de fonction Dehaze |
| Améliorer fr | Commutateur de fonction amélioré |
| Hist en | Interrupteur de fonction Hist |
| cfg_alpha | La proportion de configuration du logiciel, la plage de valeurs [0,1], la valeur par défaut est 1, et la précision est 0,01. |
| EnvLv | La luminosité ambiante du cadre actuel |
| air_max | La limite maximale de l'adaptation actuelle du cadre AIR, la plage de valeurs [230, 250], la valeur par défaut est 250. |
| air_min | La limite de valeur minimale de l'adaptation actuelle du cadre AIR, la plage de valeur [230, 250], la valeur par défaut est 200. |
| tmax_base | La valeur de base adaptative actuelle du cadre tmax, par défaut 125, la configuration correspondante est la suivante : 200 (131), 210 (125), 220 (119), 230 (114), 240 (109), 250 (105), 131-105 |
| wt_max | La limite maximale de valeur de l'adaptation actuelle du cadre en wt, la plage de valeurs [0,75, 0,9], la valeur par défaut est 0,9. |

<!-- Source EN PDF p.424; unit 4593 -->

Lorsque la fonction Dehaze est activée et que cfg_alpha=1, le niveau de log Dehaze est de 2000ff3

<!-- Source EN PDF p.424; unit 4594 -->

![Figure technique originale — PDF p.424](/docs/rockchip-isp30-development/assets/en-p424-X2173.webp)

<!-- Source EN PDF p.425; unit 4595 -->

| Nom | Descriptif |
|---|---|
| ID de la trame | Numéro de cadre |
| byPassProc | Le bouton de contournement du cadre actuel, 0: désactivé, 1: activé |
| ISO | ISO |
| Module Dehaze en | Commutateur de module Dehaze |
| Déhaze en | Interrupteur de fonction Dehaze |
| Améliorer fr | Commutateur de fonction amélioré |
| Hist en | Interrupteur de fonction Hist |
| cfg_alpha | La proportion de configuration du logiciel, la plage de valeurs [0,1], la valeur par défaut est 1, et la précision est 0,01. |
| EnvLv | La luminosité ambiante du cadre actuel |
| cfg_air | Le logiciel de cadre actuel configure air, coefficient de lumière atmosphérique, plage de valeurs [0, 255], valeur par défaut 210. |
| cfg_tmax | Le logiciel de frame actuel configure tmax, la valeur maximale de dégazage, la plage de valeur [0, 1] et la valeur par défaut est de 0.2. |
| cfg_wt | Le logiciel de cadre actuel configure wt, la force de dhazing d'image, la plage de valeurs [0, 1], la valeur par défaut 0.8. |

<!-- Source EN PDF p.425; unit 4596 -->

Lorsque la fonction Hist est activée, le niveau de log Dehaze est 2000ff3

<!-- Source EN PDF p.425; unit 4597 -->

![Figure technique originale — PDF p.425](/docs/rockchip-isp30-development/assets/en-p425-X2176.webp)

<!-- Source EN PDF p.426; unit 4598 -->

| Nom | Descriptif |
|---|---|
| ID de la trame | Numéro de cadre |
| byPassProc | Le bouton de contournement du cadre actuel, 0: désactivé, 1: activé |
| ISO | ISO |
| Module Dehaze en | Commutateur de module Dehaze |
| Déhaze en | Interrupteur de fonction Dehaze |
| Améliorer fr | Commutateur de fonction amélioré |
| Hist en | Interrupteur de fonction Hist |
| cfg_alpha | La proportion de configuration du logiciel, la plage de valeurs [0,1], la valeur par défaut est 1, et la précision est 0,01. |
| EnvLv | La luminosité ambiante du cadre actuel |
| hist_para_en | Le cadre actuel histogramme stretch control interrupteur. |
| hist_gratio | Le multiplicateur d'étirement de l'histogramme actuel, coefficient de contrôle de l'égalisation de l'histogramme, plage de valeurs [0, 32]. |
| hist_th_off | Le seuil statistique de l'histogramme du cadre courant, la plage de valeurs [0, 255], la valeur par défaut est 64. |
| hist_k | Le cadre actuel histogramme adaptatif de seuil grossissement, plage de valeurs [0, 7), valeur par défaut 2. |
| hist_min | La valeur minimale du seuil statistique de l'histogramme du cadre courant, la plage de valeurs [0,2] et la valeur par défaut est 0,016. |
| hist_scale | Le coefficient de contrôle de l'égalisation de l'histogramme de cadre actuel, la plage de valeurs [0, 32]. |
| cfg_gratio | Le logiciel frame actuel configure le multiplicateur d'étirement de l'histogramme et le coefficient de contrôle de l'égalisation de l'histogramme, ainsi que la plage de valeurs [0, 32]. |

<!-- Source EN PDF p.426; unit 4599 -->

#### 112,9 CamHW {#1129--camhw}

<!-- Source EN PDF p.426; unit 4600 -->

11.2.9.1 Guide de configuration

<!-- Source EN PDF p.426; unit 4601 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Erreur | Activé par défaut Erreur critique |
| Avertissement | Non activé par défaut Erreur d'avertissement, l'algorithme peut avoir une gestion d'exception pour l'erreur. |

<!-- Source EN PDF p.427; unit 4602 -->

| Niveau du journal | Description et recommandations habilitantes |
|---|---|
| Informations | Non activé par défaut Informations de débogage de base : Informations de sortie image par image : Informations sur l'événement : Suggestion : |
| Débogues | Non activé par défaut Informations de débogage de base (augmentation par rapport au niveau d'Info): Informations de sortie image par image: Informations sur l'événement: Suggestion: |
| Verbeux | Non activé par défaut Informations de débogage de base (augmentation par rapport au niveau de débogage) : Informations de sortie image par image : Informations sur l'événement : Suggestion :存在单次大量信息输出,谨慎使用 |
| Faible1 | Non activé par défaut Informations de débogage de base (augmentation par rapport au niveau de débogage) : Informations de sortie image par image : Informations sur l'événement : Information sur le chemin d'appel de fonction Suggestion : |

<!-- Source EN PDF p.428; unit 4603 -->

| Sous modules bit | Description et recommandations habilitantes |
|---|---|
| bit[4] | 30 commutateur de log sous-module. Responsable de la partie de contrôle du processus HWI. suggestion: Il est recommandé de permettre l'ensemble des sous-modules suivants. |
| bit[5] | Isp30Params et Isp30PolThread sous-module log commutateurs. Responsable du traitement des paramètres ISP, flux de données, événements, etc. suggestion: Les paramètres suspects ne correspondent pas à l'image vidéo, les réglages de la chronologie sont anormaux et d'autres problèmes En mode de lecture hors ligne, déconnection du flux de données et autres problèmes |
| bit[6] | Le commutateur de log du sous-module SensorHw. Responsable des parties liées au capteur de caméra. suggestion: Paramètres d'exposition au SIC suspect et autres problèmes |
| bit[7] | Interrupteur de log sous-module FlashLight. Responsable de la partie de contrôle de la lumière de remplissage. suggestion: Remplir les problèmes de contrôle de la lumière. |
| bit[8] | Le commutateur de log sous-module LensHw. Responsable de la partie commande du moteur de lentille. suggestion: Commande du moteur et autres questions |
| bit[9] | 30SpThread sous-module interrupteur. Les modules internes sont réservés à l'utilisation. |
| Bit[10:11] | vide |

<!-- Source EN PDF p.428; unit 4604 -->

11.2.9.2 Interprétation des journaux

<!-- Source EN PDF p.428; unit 4605 -->

Sous-module CamHwIsp20

<!-- Source EN PDF p.428; unit 4606 -->

![Figure technique originale — PDF p.428](/docs/rockchip-isp30-development/assets/en-p428-X2185.webp)

<!-- Source EN PDF p.428; unit 4607 -->

Le journal ci-dessus n'est imprimé qu'une fois que la bibliothèque AIQ est chargée, à partir de laquelle on peut obtenir la relation de liaison entre le capteur de caméra, ISP et ISPP, et les informations sont obtenues par l'analyse de la topologie des nœuds médias, à partir de laquelle on peut savoir si le capteur de caméra est détecté normalement.

<!-- Source EN PDF p.428; unit 4608 -->

![Figure technique originale — PDF p.428](/docs/rockchip-isp30-development/assets/en-p428-X2186.webp)

<!-- Source EN PDF p.429; unit 4609 -->

La figure log ci-dessus montre les nouveaux paramètres configurés par le calque HWI pour le pilote ISP, actuellement configuré pour tous les cadres, et la signification spécifique est affichée dans le tableau suivant:

<!-- Source EN PDF p.429; unit 4610 -->

| Nom du membre | Descriptif |
|---|---|
| ISPPARAM ENS | Module activant bit, définition bit du module se référer à HWI/ISP20/rk_isp20_hw.H |
| en_up | Module active la mise à jour bit, correspondant à un peu de 1, indique que le module permet bit doit être mis à jour |
| cfg_up | Mise à jour du paramètre module bit, correspondant à 1 pour indiquer que le paramètre module doit être mis à jour |
| dispositif | Le nœud vidéo correspondant au module de paramètres ISP |

<!-- Source EN PDF p.429; unit 4611 -->

![Figure technique originale — PDF p.429](/docs/rockchip-isp30-development/assets/en-p429-X2190.webp)

<!-- Source EN PDF p.429; unit 4612 -->

Le log ci-dessus montre que le calque HWI configure de nouveaux paramètres pour le pilote ISPP, et en gros chaque cadre sera configuré, expliquant spécifiquement le module ISP susmentionné.

<!-- Source EN PDF p.429; unit 4613 -->

Le sous-module de fil de la série Isp20Pol

<!-- Source EN PDF p.429; unit 4614 -->

![Figure technique originale — PDF p.429](/docs/rockchip-isp30-development/assets/en-p429-X2191.webp)

<!-- Source EN PDF p.429; unit 4615 -->

Le journal des figures ci-dessus commence un rechapage du cadre lorsque le mode de rechapage est démarré, tant qu'il fonctionne en mode de rechapage, chaque cadre sera imprimé en fonctionnement normal, la signification spécifique étant la suivante:

<!-- Source EN PDF p.429; unit 4616 -->

| Nom du membre | Descriptif |
|---|---|
| cadre | ID de cadre, qui indique le nombre de cadres RAW, à partir de 0. |
| sof_ts | Le chronomètre de la SOF pour le cadre |
| frame_ts | Recueillir l'horodatage du délai d'achèvement du DDR |
| lecture | Le nombre de relires des ISP |

<!-- Source EN PDF p.429; unit 4617 -->

![Figure technique originale — PDF p.429](/docs/rockchip-isp30-development/assets/en-p429-X2192.webp)

<!-- Source EN PDF p.429; unit 4618 -->

Le log ci-dessus est le processus de rotation du RAW buf en mode relisure, tant qu'il fonctionne en mode relisure, le log sera imprimé chaque cadre, la signification spécifique est la suivante:

<!-- Source EN PDF p.430; unit 4619 -->

| Membres | Descriptif |
|---|---|
| handle_rx_buf | Une fois que le ISP a traité un cadre, il est retourné à VICAP/isp_tx |
| dev_index | Le numéro d'index des dispositifs de cadre long, moyen et court, lorsque le dev_index dans le log de handle_tx_buf et handle_rx_buf est le même, indique les mêmes données |
| séquence | Numéro de cadre, à partir de 0 |

<!-- Source EN PDF p.430; unit 4620 -->

Sous-module CapteurHw

<!-- Source EN PDF p.430; unit 4621 -->

![Figure technique originale — PDF p.430](/docs/rockchip-isp30-development/assets/en-p430-X2195.webp)

<!-- Source EN PDF p.430; unit 4622 -->

Le log ci-dessus est un mode linéaire lors de la mise en place de la nouvelle exposition au processus de commande du capteur, et il sera appelé lorsqu'il y aura une nouvelle exposition, la signification spécifique est la suivante:

<!-- Source EN PDF p.430; unit 4623 -->

| Membres | Descriptif |
|---|---|
| frameid | numéro de cadre d'événement sof |
| handle_sof | La fonction de rappel d'événement de sof, une fois par cadre, où le réglage d'exposition est géré |
| Taille exp_list | Combien de nouveaux temps d'exposition dans la liste d'exposition ne sont pas fixés à Driver |
| Taille gain_list | Combien de nouveaux gains d'exposition dans la liste d'exposition ne sont pas définis à Driver |
| working_mode | Mode d'exploitation actuel, 0 est normal |
| set_time | Si le message SOF comporte un nouveau temps d'exposition, il faut le régler au pilote |
| set_gain | S'il y a un nouveau gain d'exposition dans le message SOF doit être réglé au pilote |
| A-gain, heure | Nouveau temps d'exposition, gain valeur du registre |

<!-- Source EN PDF p.430; unit 4624 -->

### 11.3 Comment acquérir des images brutes/YUV {#113---how-to-acquire-rawyuv-images}

<!-- Source EN PDF p.430; unit 4625 -->

Les données brutes se rapportent spécifiquement à la sortie de données du SIC, qui n'a subi aucun traitement d'image. Pour les capteurs de Bayer brut, les données brutes sont des données de Bayer rgb à 8/12/14 bits. En général, les données brutes du SIC doivent être obtenues dans les situations suivantes:

<!-- Source EN PDF p.430; unit 4626 -->

1\. Si la sortie de données YUV après traitement par le ISP est anormale, vous voulez
Intercepter dynamiquement si le problème d'analyse des données brutes est entré par le FSI
est un problème de la CEI
2\. Avant de déboguer l'effet qualité de l'image, les données brutes CIS doivent être
recueilli pour l'étalonnage des paramètres du module

<!-- Source EN PDF p.431; unit 4627 -->

#### 11.3.1 Format de stockage des données brutes {#1131--raw-data-storage-format}

<!-- Source EN PDF p.431; unit 4628 -->

11.3.1.1 Format de stockage non compact

<!-- Source EN PDF p.431; unit 4629 -->

Pour l'arrangement de stockage des données brutes12 en mémoire, en prenant un fragment de mémoire de 4 octets comme exemple, les données sont stockées comme suit:

<!-- Source EN PDF p.431; unit 4630 -->

![Figure technique originale — PDF p.431](/docs/rockchip-isp30-development/assets/en-p431-X2199.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Boutons de mots mémoire | Pixels | Morceaux de pixel |
|---|---|---|
| 31:20 | Pixel 0 | 11:0 |
| 19:16 | Pixel 0 | - - - - |
| 15:4 | Pixel 1 | 11:0 |
| 3:0 | Pixel 1 | - - - - |

<!-- Source EN PDF p.431; unit 4631 -->

11.3.1.2 Format de stockage compact

<!-- Source EN PDF p.431; unit 4632 -->

Pour l'arrangement de stockage des données brutes12 en mémoire, en prenant un fragment de mémoire de 4 octets comme exemple, les données sont stockées comme suit:

<!-- Source EN PDF p.431; unit 4633 -->

![Figure technique originale — PDF p.431](/docs/rockchip-isp30-development/assets/en-p431-X2200.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Boutons de mots mémoire | Pixels | Morceaux de pixel |
|---|---|---|
| 31:24 | Pixel3 | 7:0 |
| 23:12 | Pixel2 | 11:0 |
| 11:0 | Pixel1 | 11:0 |

<!-- Source EN PDF p.431; unit 4634 -->

11.3.1.3 RK-RAW V1.0

<!-- Source EN PDF p.431; unit 4635 -->

![Figure technique originale — PDF p.431](/assets/localized/figures/en/6254985e26f279e667fd.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Nom du paramètre | Tapez | Longueur (octet) | Descriptif |
|---|---|---|---|
| Identification | non signé court | 2 | Fixe 0x8080 |
| Longueur de l'en-tête | non signé court | 2 | Fixé 128 |
| Indice de la trame | non signé int | 4 | Indice de la trame |
| Largeur | non signé court | 2 | Largeur de l'image |
| Hauteur | non signé court | 2 | Hauteur de l'image |
| Profondeur du bit | omble non signé | 1 | Profondeur du bit d'image |
| Format Bayer | omble non signé | 1 | 0: BGGR; 1: GBRG; 2: GRBG; 3: RGGB |
| Nombre de cadres HDR | omble non signé | 1 | 1: linéaire, court; 2: HDR2, long+court; 3: HDR3, long+medium+court |
| Type de cadre actuel | omble non signé | 1 | 1 court; 2 moyen; 3 long |
| Type de stockage | omble non signé | 1 | 0 emballé; 1 déballé |
| Tranche de ligne | non signé court | 2 | Les octets |
| Démarche efficace | non signé court | 2 | Les octets |
| Réservé | omble non signé | 107 | Réservé |
| DONNÉES ROUTIÈRES | RAW | W * H * BPP | DONNÉES ROUTIÈRES |

<!-- Source EN PDF p.432; unit 4636 -->

11.3.1.4 RK-RAW V2.0

<!-- Source EN PDF p.432; unit 4637 -->

Le format RK-RAW V2.0 est constitué d'un identifiant de démarrage, d'un bloc de données et d'un identifiant de fin.

<!-- Source EN PDF p.432; unit 4638 -->

Définition du bloc de format

<!-- Source EN PDF p.432; unit 4639 -->

Un bloc de données se compose de trois parties : ID identifiant, longueur du bloc et données de bloc. Chaque ID identifiant a une valeur fixe unique.

<!-- Source EN PDF p.432; unit 4640 -->

![Figure technique originale — PDF p.432](/docs/rockchip-isp30-development/assets/en-p432-X2208.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Article | Tapez | Longueur (octet) | Par défaut | Descriptif |
|---|---|---|---|---|
| Identificateur de démarrage | u16 | 2 | 0xFF00 | Démarrer le fichier |
| identificateur de bloc | u16 | 2 | 0xFF01 | Informations brutes |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF02 | Données brutes en mode normal |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF03 | HDR2/HDR3 image courte brute |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF04 | HDR2 long/HDR3 moyen brut |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF05 | HDR3 à cadre long |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF06 | Statistiques cadres |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF07 | Format du registre des FSI |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF08 | Registres des FSI |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF09 | Format du registre ISPP |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF0a | Registres ISPP |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| identificateur de bloc | u16 | 2 | 0xFF0b | Information sur la plate-forme |
| Longueur du bloc | u32 | 4 | - |  |
| Données de blocage |  |  |  |  |
| ... |  |  |  |  |
| identificateur de fin | u16 | 2 | 0x00FF | Fin du fichier |

<!-- Source EN PDF p.432; unit 4641 -->

Tous les blocs du graphique ne sont pas requis, et vous pouvez choisir une combinaison de plusieurs d'entre eux. Par exemple, un fichier RKRawV2 peut contenir seulement des 'Blocks de Raw', 'Blocks de Raw' et 'Frame Statistics Blocks', et nous recommandons d'inclure au moins ces trois blocs parce que ces fichiers sont significatifs.

<!-- Source EN PDF p.432; unit 4642 -->

Définition du bloc brut

<!-- Source EN PDF p.432; unit 4643 -->

![Figure technique originale — PDF p.432](/assets/localized/figures/en/0ecbb9704eaf13f314a9.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Article | Tapez | Longueur (octet) | Par défaut | Descriptif |
|---|---|---|---|---|
| Version | u16 | 2 | 0x0200 | 0x0200=v2.0 |
| Nom du capteur | chaîne | 32 | - | Modèle de capteur |
| Scène/lumière | chaîne | 32 | - | Capturer la scène/la source lumineuse |
| Numéro de cadre | u32 | 4 | - | Numéro de cadre |
| Largeur | u16 | 2 | - | Largeur de l'image, pixels |
| Hauteur | u16 | 2 | - | Hauteur de l'image, pixels |
| Profondeur du bit | u8 | 1 | - | Profondeur du bit d'image |
| Format Bayer | u8 | 1 | - | 0 BGGR; 1 GBRG; 2 GRBG; 3 RGGB |
| Nombre de cadres HDR | u8 | 1 | - | 1 linéaire; 2 longs+courts; 3 longs+moyens+courts |
| Format de stockage | u8 | 1 | - | 0 emballé; 1 déballé |
| Tranche de ligne | u16 | 2 | - | Les octets |
| Démarche efficace | u16 | 2 | - | Les octets |
| Endianité | u8 | 1 | - | 0 grand-endian; 1 petit-endian |

<!-- Source EN PDF p.432; unit 4644 -->

Définition du bloc RAW

<!-- Source EN PDF p.433; unit 4645 -->

Ce segment de données peut stocker des données d'image brutes, ou tampon fd ou adresse virtuelle pointant vers les données d'image brutes. Lorsque vous utilisez l'API pertinente, vous devez passer des paramètres pour indiquer le type de données stockées dans le bloc de données, voir rk_aiq_rawbuf_type_t pour plus de détails.

<!-- Source EN PDF p.433; unit 4646 -->

![Figure technique originale — PDF p.433](/assets/localized/figures/en/fcb113aaa154735815ed.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Article | Tapez | Longueur (octet) | Descriptif |
|---|---|---|---|
| Données brutes | - | hauteur* largeur*N; non emballé N=2; emballé N=bpp/8 | Données brutes, 0xFF02–0xFF05 |

<!-- Source EN PDF p.433; unit 4647 -->

Définition du bloc Statistiques de cadre

<!-- Source EN PDF p.433; unit 4648 -->

![Figure technique originale — PDF p.433](/docs/rockchip-isp30-development/assets/en-p433-X2214.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Article | Tapez | Longueur (octet) | Par défaut | Descriptif |
|---|---|---|---|---|
| Version | u16 | 2 | 0x0200 | Montant brut: 0x0200=v2.0 |
| Numéro de cadre | u32 | 4 | - | Numéro de cadre |
| Normal_Exp | flotteur | 4 | - | Temps d'obturateur linéaire |
| Normal_Gain | flotteur | 4 | - | Gain d'exposition linéaire |
| Normal_Exp_REG | u32 | 4 | - | Registre du SENSOR à volets linéaires |
| Normal_Gain_REG | u32 | 4 | - | Gain linéaire Registre du SENSOR |
| HDR_Exp_L | flotteur | 4 | - | temps d'obturateur long HDR3 |
| HDR_Gain_L | flotteur | 4 | - | HDR3 gain long |
| HDR_Exp_L_REG | u32 | 4 | - | Registre du SENSOR à obturateur long HDR3 |
| HDR_Gain_L_REG | u32 | 4 | - | HDR3 gain long registre SENSOR |
| HDR_Exp_M | flotteur | 4 | - | HDR3 moyenne/HDR2 temps d'obturateur long |
| HDR_Gain_M | flotteur | 4 | - | HDR3 moyenne/HDR2 gain long |
| HDR_Exp_M_REG | u32 | 4 | - | HDR3 moyenne/HDR2 obturateur long Registre du SENSOR |
| HDR_Gain_M_REG | u32 | 4 | - | HDR3 medium/HDR2 long obturateur Registre SENSOR (motivation de la source; conflits de noms de champs Gain, vérifier) |
| HDR_Exp_S | flotteur | 4 | - | HDR3/HDR2 temps d'obturateur court |
| HDR_Gain_S | flotteur | 4 | - | HDR3/HDR2 gain court |
| HDR_Exp_S_REG | u32 | 4 | - | HDR3/HDR2 SENSOR registre |
| HDR_Gain_S_REG | u32 | 4 | - | HDR3/HDR2 SENSOR registre de l'obturateur court (motivation de la source; conflits de noms de champ Gain, vérifier) |
| AWB_Rgain | flotteur | 4 | - | Gains d'équilibre blanc |
| AWB_Bgain | flotteur | 4 | - | Gains d'équilibre blanc |

<!-- Source EN PDF p.433; unit 4649 -->

Définition du bloc de format d'enregistrement

<!-- Source EN PDF p.433; unit 4650 -->

![Figure technique originale — PDF p.433](/docs/rockchip-isp30-development/assets/en-p433-X2215.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Article | Tapez | Longueur (octet) | Par défaut | Descriptif |
|---|---|---|---|---|
| Version | u16 | 2 | 0x0200 | 0x0200=v2.0 |
| Numéro de cadre | u32 | 4 | - | Adresse de base du registre (comme dans la figure) |
| Adresse de base | u32 | 4 | - | Adresse de base du registre |
| Adresse offset | u32 | 4 | - | Adresse de départ offset |
| Nombre | u32 | 4 | - | Nombre de registres |

<!-- Source EN PDF p.433; unit 4651 -->

Définition du bloc d'enregistrement

<!-- Source EN PDF p.433; unit 4652 -->

![Figure technique originale — PDF p.433](/assets/localized/figures/en/301e0dc72e840eaec30b.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Article | Tapez | Longueur (octet) | Descriptif |
|---|---|---|---|
| Données du registre | - | - | Données d'enregistrement, 0xFF08/0xFF0a |

<!-- Source EN PDF p.433; unit 4653 -->

Définition du bloc d'information de la plate-forme

<!-- Source EN PDF p.433; unit 4654 -->

![Figure technique originale — PDF p.433](/assets/localized/figures/en/2229d989f447b5210308.webp)

transcription modifiable (le chiffre original a déjà des étiquettes chinoises):

| Article | Tapez | Longueur (octet) | Descriptif |
|---|---|---|---|
| Modèle de puce | chaîne | 32 |  |
| Version du ISP | chaîne | 32 |  |
| Version AIQ | chaîne | 32 |  |

<!-- Source EN PDF p.434; unit 4655 -->

#### 11.3.2 Méthode d'acquisition des données brutes/YUV {#1132--rawyuv-data-acquisition-method}

<!-- Source EN PDF p.435; unit 4656 -->

## 12. Le Conseil de sécurité Code d'erreur {#12---error-code}

<!-- Source EN PDF p.435; unit 4657 -->

| Code d'erreur | Descriptif |
|---|---|
| 0 | Succès |
| -1 | Échec |
| -2 | Paramètre non valide |
| -3 | Hors de mémoire |
| -4 | L'opération du fichier a échoué |
| -5 | Erreur avec le module analyseur |
| -6 | Erreur du module ISP |
| -7 | Erreur avec le pilote du capteur |
| -8 | Erreur d'exploitation du fil |
| -9 | Erreur d'exploitation de la OICTL |
| -10 | Erreur de calendrier |
| -20 | Délai |
| -21 | Hors de portée |
| -255 | Erreur inconnue |

<!-- Source EN PDF p.436; unit 4658 -->

## 13. Abréviations {#13---abbreviations}

<!-- Source EN PDF p.436; unit 4659 -->

| Abréviation | Nom complet |
|---|---|
| CIS | Capteur d'image de la caméra |
| RkAiq | Qualité automatique de l'image Rockchip |
| ISP | Processus de signalisation d'image |
| IQ Tunning | Tuning de la qualité d'image |

{% endraw %}
