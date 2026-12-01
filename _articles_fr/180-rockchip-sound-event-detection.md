---
title: 'Rockchip SED: AED, bébé cri, alarmes et API de rupture de verre'
description: 'Rockchip SED: AED, bébé cri, alarmes et API de bris de verre — V1.6.0'
excerpt: 'Rockchip SED: AED, bébé cri, alarmes et API de rupture de verre'
translation_key: 180-rockchip-sound-event-detection
slug: 180-rockchip-sound-event-detection
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- ArmSoM
- Rockchip
- Audio
- SED
- RKNN
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Contenu V1.6.0 chinois complet; champ d'application de la source toutes les séries/générales. Référence de la plateforme ArmSoM uniquement : vérifier SoC, SDK/BSP, entrée audio, bibliothèques et versions de modèles RKNN/NPU. Pas de soutien universel. Seul un PDF chinois existe; d'autres langues sont des traductions complètes. La performance/latence de la source n'est pas une mesure ArmSoM; aucune commande audio/NPU exécutée.

> Incohérences de la source conservées : un résultat de 8bits de caractères décrit quatre statuts en tant qu'octets; SedBuzParam/RKAGParam/RKSedEnable diffère des noms de type ultérieurs; les exemples EN_BCD diffèrent de ceux du num EN_SED. frm_len90 est une solution de conflit avec buzzer_decision_len100 qui doit être inférieure à frm_len; vérifiez les en-têtes et configurez conjointement. La formule dB=20*log10(X) omet l'amplitude de référence alors que le texte définit32767 as0dB; vérifie la normalisation.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

## 1. Aperçu général {#1-overview}

Ce guide décrit la détection d'événements sonores : détection de cryptes pour bébés, détection d'événements anormaux et détection de Buzz. Les trois modules partagent une interface mais fonctionnent indépendamment; chacun peut être activé ou désactivé.

## 2. Fonctions {#2-functions}

### 2.1 Détection anormale d'événements (DEA) {#21-abnormal-event-detectionaed}

AED détecte des sons anormaux en temps réel : niveau sonore et rapport signal-bruit, supportant 8k et 16k entrées. La détection de sons louds renvoie 1 au-dessus du seuil dB configuré, sinon 0. La détection SNR distingue le signal du bruit ambiant constant et de l'enregistrement du bruit au sol, en retournant 1 au-dessus de son seuil, sinon 0. Les décibels mesurent le rapport des quantités avec des unités identiques; l'amplitude est la magnitude absolue des données audio. La relation source est:

`dB = 20 * log10(X)`

Les rapports d'amplitude correspondent à l'addition/soustraction dB : l'amplitude double ajoute 6dB. L'amplitude 16bits en pleine échelle 32767 est définie comme 0dB, de sorte que les valeurs dB ici sont inférieures à 0dB. SNR est le rapport signal/bruit: avec un bruit à 0dB et un signal 6dB plus élevé, SNR est 6dB.

### 2.2 Détection d'événements par sono-événement de l'IA detectionSound {#22-ai-sound-event-detectionsound-event-detectionsed}

SED détecte les pleurs de bébé, les alarmes de buzz et les bris de verre en temps réel, en utilisant seulement 16k entrée. Un modèle RCNN avec une attention multi-tête analyse environ 1,5s de son. La source rapporte de meilleurs résultats au-dessus de 6dB SNR.

#### 2.2.1 Détection de cry pour bébés (BCD) {#221-baby-cry-detectionbcd}

BCD utilise l'apprentissage profond pour détecter les pleurs de bébé en temps réel. Les résultats s'améliorent avec un taux de RNS élevé; la latence de détection à partir du début du cri est d'environ 2s.

#### 2.2.2 Détection de la buzz (BUZ) {#222-buzz-detectionbuz}

BUZ détecte les alarmes courantes, y compris les alarmes de fumée, de fuite d'air et de cambriolage, en utilisant un apprentissage profond. Le SNR plus élevé améliore les résultats; la latence due à l'alarme est d'environ 2s.

#### 2.2.3 Détection par rupture de verre (GBS) {#223-glass-broken-detectiongbs}

GBS utilise l'apprentissage profond pour la détection en temps réel des bris de verre. Le RNS plus élevé améliore les résultats; la latence due à l'apparition de la vitre de rupture est d'environ 0,6s.

## 3. API {#3-apis}

API : rkaudio_sed_init initialise SED ; rkaudio_sed_destroy détruit ; rkaudio_sed_process lance la détection ; rkaudio_sed_init_res retourne les résultats d'initialisation.

### 3.1 rkaudio_sed_init {#31-rkaudio_sed_init}

Description: initialiser et retourner la poignée SED utilisée par rkaudio_sed_process. Détruisez-le avec rkaudio_sed_destroy après utilisation. Syntaxe : vide *rkaudio_sed_init(int fs, int bit, int chan, RKAudioSedParam *param). Paramètres:

| Paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| fs | Taux d'échantillonnage : AED supporte 8k/16k; BCD, BUZ et GBS seulement 16k. | Entrée |
| mors | Bits par échantillon, normalement16bit. | Entrée |
| chan | Nombre de canaux; seul le premier canal est utilisé pour l'entrée multicanal. | Entrée |
| param | Paramètres de SED; voir RKAudioSedParam. Construisez avec rkaudio_sed_param_init ou des fonctions personnalisées/coefficients initiaux. | Entrée |

Valeur de retour & #160;:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| NULL | Échec. |
| non NULL | Succès. |

### 3.2 rkaudio_sed_destroy {#32-rkaudio_sed_destroy}

Description: détruire la poignée SED. Syntaxe : vide rkaudio_sed_destroy(évit *st_). Paramètres:

| Paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| - Oui. | Poignée retournée par rkaudio_sed_init. | Entrée |

Valeur de retour : aucune.

### 3.3 rkaudio_sed_init_res {#33-rkaudio_sed_init_res}

Description: Rapporter les résultats de l'initialisation de la poignée de SED. Syntaxe: char rkaudio_sed_init_res(vert* st_). Paramètres:

| Paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| - Oui. | Poignée retournée par rkaudio_sed_init. | Entrée |

Retourne un char 8 bits. À partir du bas, l'original appelle le premier champ un octet pour agc, le second pour aed, le troisième pour sed et le quatrième pour fir; 1 signifie une initialisation réussie et 0 échec. La terminologie de l'octet est en conflit avec un type de retour 8bit et nécessite une vérification SDK.

### 3.4 rkaudio_sed_process {#34-rkaudio_sed_process}

Description: Détecter les événements sonores et stocker les résultats dans res. Syntaxe: int rkaudio_sed_process(évitez *st_, court *in, int in_size, RKAudioSedRes *res). Paramètres:

| Paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| - Oui. | Poignée retournée par rkaudio_sed_init. | Entrée |
| dans | Pointeur de données d'entrée. | Entrée |
| in_size | Longueur d'entrée: multiple de 128 pour8k, multiple de 256 pour16k. | Entrée |
| Rés | Pointeur de structure des résultats, attribué à l'extérieur; voir RKAudioSedRes. | Sortie |

Valeur de retour & #160;:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| &gt;=0 | Succès; longueur des données traitées. |
| &lt;0 | Échec. |

### 3.5 rkaudio_sed_param_init {#35-rkaudio_sed_param_init}

Initialiser les paramètres SED, activer les sous-modules et appeler leurs fonctions d'initialisation des paramètres. Le code source et les valeurs par défaut sont fournis et peuvent être ajustés pour tenir compte des données réelles. Détruire avec rkaudio_sed_param_destroy après utilisation. Pour modifier les paramètres ou l'activation du module pendant le fonctionnement, détruire et réinitialiser SED. Syntaxe: RKAudioSedParam *rkaudio_sed_param_init(). Renvoie le pointeur de paramètres ; voir RKAudioSedParam.

### 3.6 rkaudio_sed_param_destroy {#36-rkaudio_sed_param_destroy}

Détruisez les paramètres de la DED. Syntaxe: vide rkaudio_sed_param_destroy(RKAudioSedParam *param). Paramètres : pointeur de paramètres SED.

### 3.7 rkaudio_sed_param_aed {#37-rkaudio_sed_param_aed}

Initialiser les paramètres AED, appelés par rkaudio_sed_param_init et détruits par rkaudio_sed_param_destroy. Syntaxe: SedAedParam *rkaudio_sed_param_aed(). Renvoie le pointeur de paramètres AED.

### 3.8 rkaudio_sed_param {#38-rkaudio_sed_param}

Initialiser les paramètres BCD/BUZ/GBS, appelés par rkaudio_sed_param_init et détruits par rkaudio_sed_param_destroy. Syntaxe source : SedBuzParam *rkaudio_sed_param(). Description de la source de retour : pointeur de paramètres BUZ.

### 3.9 rkaudio_agc_param_init {#39-rkaudio_agc_param_init}

Initialiser les paramètres AGC dans rkaudio_sed_param_init; détruits par rkaudio_sed_param_destroy. Syntaxe: RKAGCParam* rkaudio_agc_param_init().

Renvoie le pointeur de paramètres AGC.

### 3.10 rkaudio_sed_lsd_db {#310-rkaudio_sed_lsd_db}

Retourner le niveau sonore AED en dB. Syntaxe : flotter rkaudio_sed_lsd_db(éviter *st_). Retour : valeur dbfs.

### 3.11 rkaudio_sed_bcd_model_set {#311-rkaudio_sed_bcd_model_set}

Réglez le chemin du modèle RKNN à l'écharpe. Syntaxe: int rkaudio_sed_bcd_model_set(char *model_path). Retourne 0 en cas de succès, -1 en cas d'échec.

## 4. Paramètres {#4-parameters}

### 4.1 JUMP_FRAME {#41-jump_frame}

Intervalle de détection de la DEE dans les cadres. Les valeurs plus grandes réduisent les détections par seconde et le calcul. Pour 20 cadres, l'intervalle est de

0,016*20 = 0,32s, soit environ trois détections par seconde. Gamme recommandée: 15-25. Les cadres supprimés conservent le résultat précédent. Définition:

```text
#define JUMP_FRAME 20
```

### 4.2 RKAudioSedParam {#42-rkaudiosedparam}

Paramètres de l'algorithme SED. Définition:

```text
typedef struct RKAudioSedParam_
{
    int model_en;
    RKSEDAGCParam *agc_param;
    SedAedParam   *aed_param;
    SedParam      *sed_param;
    RKFIRParam    *fir_param;
} RKAudioSedParam;
```

Membres:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| model_en | Activer les sous-modules par des drapeaux bit; voir RKSedEnable. Pour AED+BCD, utilisez EN_AED &#124; EN_BCD (noms de sources). |
| SedAedParam | Paramètres du module; voir SedAedParam. |
| SedParam | Paramètres du module; voir SedParam. |
| RKSEDAGCParam | Paramètres du module; voir RKSEDAGCParam. |
| RKFIRPAram | Paramètres du module; voir RKFIRPAram. |

### 4.3 Parasol de Séd {#43-sedaedparam}

Paramètres de l'algorithme AED. Définition:

```text
typedef struct SedAedParam_
{
    float    snr_db;
    float    lsd_db;
    int      policy;
    float    smooth_param;
} SedAedParam;
```

Membres:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| snr_db | Seuil de la déclaration de la langue officielle en situation irrégulière; renvoie1 au-dessus. |
| lsd_db | Seuil de sons louds; retourne1 au-dessus. Maximum 0dB. |
| politique générale | Sensibilité SNR [0,2], par défaut1. Les valeurs plus élevées sont plus sensibles et atteignent le seuil plus facilement. |
| smooth_param | Coefficient de lissage à niveau de l'échelle lourd (0,1); plus élevé signifie une fenêtre plus grande. |

### 4.4 SedParam {#44-sedparam}

Paramètres BCD/BUZ/GBS. Définition:

```text
typedef struct SedParam_
{
    int      frm_len;
    int      nclass;
    int      babycry_decision_len;
    int      buzzer_decision_len;
    int      glassbreaking_decision_len;
    float    babycry_confirm_prob;
    float    buzzer_confirm_prob;
    float    glassbreaking_confirm_prob;
} SedParam;
```

Membres:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| frm_len | Total des cadres statistiques [60 120], recommandé90. Plus longue augmente la latence; plus courte augmente les détections de faux/défauts. |
| nclasse | Nombre de classes activées en SED; set1 pour la détection de bébé-cri seul. |
| babycry_decision_len | Cry confirmation frames, en dessous de frm_len, [40,80], recommandé60. Plus longue augmente la latence/miss; plus courte augmente les faux positifs. |
| buzzer_decision_len | Cadres de confirmation Buzzer, sous frm_len, recommandé100. Plus longue augmente la latence/miss; plus courte augmente les faux positifs. |
| glassbreaking_decision_len | Cadres de confirmation de rupture de verre, sous frm_len et au-dessus JUMP_FRAME, recommandé25-50. Plus longue augmente la latence/miss; plus courte augmente les faux positifs. |
| babycry_confirm_prob | Probabilité de confirmation [0,75,0.95], recommandée0,85. Plus élevé réduit les faux positifs, mais augmente les erreurs. |
| buzzer_confirm_prob | Probabilité de confirmation (0,1), recommandée0,5. Plus élevé réduit les faux positifs, mais augmente les erreurs. |
| glassbreaking_confirm_prob | Probabilité de confirmation (0,1), recommandée0.8. Plus élevé réduit les faux positifs, mais augmente les erreurs. |

### 4.5 RKAudioSedRes {#45-rkaudiosedres}

Structure des résultats de la DEE. Définition:

```text
typedef struct RKAudioSedRes_
{
    int snr_res;
    int lsd_res;
    int bcd_res;
    int buz_res;
    int gbs_res;
} RKAudioSedRes;
```

Membres:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| snr_res | SNR seuil: 1 détecté/seuil atteint, 0 non. |
| lsd_res | seuil sonore élevé: 1 détecté/seuil atteint, 0 non. |
| bcd_res | bébé pleurant: 1 détecté/seuil rencontré, 0 non. |
| buz_res | alarme: 1 détecté/seuil satisfait, 0 non. |
| gbs_res | rupture de verre: 1 détecté/seuil atteint, 0 non. |

### 4.6 RKAudioSedEnable {#46-rkaudiosedenable}

Assigner à model_en pour activer le module correspondant. Combiner des drapeaux pour plusieurs modules, p.ex. EN_AED &#124; EN_BCD tel qu'écrit dans la source. Définition:

```text
typedef enum RKAudioSedEnable_
{
    EN_AGC = 1 << 0,
    EN_AED = 1 << 1,
    EN_SED = 1 << 2,
    EN_FIR = 1 << 3,
} RKAudioSedEnable;
```

Membres:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| EN_AGC | Activer le module AGC. Recommandé pour un faible volume d'entrée. |
| EN_AED | Activer le module AED. |
| EN_SED | Activer le module SED. |
| EN_FIR | Activer le module FIR. |

### 4.7 RKSEDAGCParam {#47-rksedagcparam}

Paramètres AGC; les modifications ne sont pas recommandées. Définition:

```text
typedef struct RKSEDAGCParam_
{
    float    attack_time;
    float    release_time;
    float    max_gain;
    float    max_peak;
    float    fRth0;
    float    fRk0;
    float    fRth1;
    int      fs;
    int      frmlen;
    float    attenuate_time;
    float    fRth2;
    float    fRk1;
    float    fRk2;
    float    fLineGainDb;
    int      swSmL0;
    int      swSmL1;
    int      swSmL2;
} RKSEDAGCParam;
```

Membres:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| attack_time | Temps nécessaire pour réduire les gains d'AGC. |
| release_time | Le temps nécessaire pour augmenter les gains d'AGC. |
| max_gain | Gain maximal et linéaire de la région, dB. |
| max_peak | Puissance maximale de sortie de la parole après AGC; unité dB. Les feuilles de source ne sont pas précisées. |
| fRth0 | Seuil d'énergie de sortie/démarrage linéaire, dB. |
| fRk0 | Pente de dilatation (inutilisée). |
| fRth1 | Seuil d'énergie de démarrage/extrémité linéaire, dB. |
| fs | Taux d'échantillonnage (inutilisé). |
| frmlen | Longueur de la trame de traitement (inutilisée). |
| attenuate_time | Temps d'atténuation du bruit jusqu'à ce que le gain atteigne1 (inutilisé). |
| fRth2 | Seuil d'énergie de démarrage par compression, dB. |
| fRk1 | Pente de dilatation (inutilisée). |
| fRk2 | Pente de dilatation (inutilisée). |
| fLineGainDb | Augmentation du gain de la région linéaire en dB (inutilisée). |
| swSmL0 | points de lissage du temps de dilatation (non utilisés). |
| swSmL1 | points lissants linéaires (inutilisés). |
| swSmL2 | points de lissage du temps de compression (inutilisés). |

### 4.8 RKFIRParam {#48-rkfirparam}

Paramètres RIP; les modifications ne sont pas recommandées. Définition:

```text
typedef struct RKFIRParam_
{
    int fir_len;
    float* fir_coeffs;
} RKFIRParam;
```

Membres:

| Valeur de Membre / Valeur de Retour | Descriptif |
| --- | --- |
| fir_len | Longueur de la FIR. |
| fir_coeffs | Coefficients FIR. |

{% endraw %}
