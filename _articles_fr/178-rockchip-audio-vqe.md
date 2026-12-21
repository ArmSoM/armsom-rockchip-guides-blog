---
title: 'Rockchip VQE: modules, interfaces et paramètres complets'
description: 'Rockchip VQE: modules, interfaces et paramètres complets — V1.7.0'
excerpt: 'Rockchip VQE: modules, interfaces et paramètres complets'
translation_key: 178-rockchip-audio-vqe
slug: 178-rockchip-audio-vqe
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
reference_products:
- P2pro
products: []
tags:
- ArmSoM
- Rockchip
- Audio
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de la plateforme ArmSoM en préservant la source technique complète de Rockchip. Vérifier le support, SoC, SDK/BSP, noyau et matériel/bibliothèque audio; aucun support universel n'est réclamé. Les résultats/logs de la source ne sont pas des tests ArmSoM. Aucune commande ou validation matérielle n'est effectuée.

Source V1.7.0 explique les interfaces, modules et paramètres VQE; la portée est toutes les séries/générales. Le chinois utilise des chiffres chinois; l'anglais/russe/allemand utilise des originaux anglais. Les tests ont eu lieu dans le studio Rockchip et ne sont que des résultats de référence.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

## 1. Aperçu général {#1-overview}

### 1.1 Caractéristiques de l'algorithme audio {#11-audio-algorithm-features}

Algorithme de réseau multimicrophone, y compris l'annulation d'écho AEC, le faisceau formant BF, la réduction du bruit de parole ANR, gain automatique AGC, etc. Comprend principalement les scénarios d'application suivants: L'annulation d'écho AEC est utilisé pour éliminer le son joué par l'enceinte collectée par le microphone Beamforming BF est utilisé pour améliorer la voix et supprimer le bruit cohérent et le bruit environnemental Réduction du bruit de parole ANR est utilisé pour éliminer le bruit environnemental collecté par le microphone Gain automatique AGC est utilisé pour améliorer le signal de niveau vocal

## 2. Description de l'algorithme audio {#2-audio-algorithm-description}

Le traitement acoustique multimicrophone complète principalement les tâches d'annulation d'écho et d'amélioration vocale

### 2.1 Description du module d'algorithme audio {#21-audio-algorithm-module-description}

L'algorithme complet comprend les modules de processus comme le montre la figure 1, y compris les parties suivantes:

#### 2.1.1 Modules auxiliaires {#211-auxiliary-modules}

Ces modules comprennent un filtre passe-haut, une pré-emphase, une désemphase et d'autres modules. Parmi eux, le module de filtre passe-haut est utilisé pour filtrer le bruit du circuit basse fréquence, et la pré-accentuation est utilisée pour améliorer l'énergie haute fréquence de la voix et améliorer le rapport signal-bruit haute fréquence pendant le processus de transmission, puis le restaurer à l'extrémité de sortie par une désaccentuation.

#### 2.1.2 Module AEC {#212-aec-module}

Le module AEC comprend le module MDF et le module Retard. Le module MDF appartient à l'algorithme d'annulation linéaire de l'écho et est utilisé pour éliminer les échos.Le module Delay est un module d'estimation des retards, qui sert à estimer le délai entre le signal de l'écho et le signal du microphone.

#### 2.1.3 Module de mise en forme {#213-beamforming-module}

Le module Beamforming (ci-après dénommé BF) comprend le module FAST_AEC, le module WAKEUP, le module ANR, le module Dereverb, le module AES, le module AGC, le module GNC, le module DTD, le module Howling, le module EQ et le module DOA. Module FAST_AEC : algorithme d'annulation d'écho linéaire, utilisé pour supprimer le module d'écho résiduel WAKEUP : RK sur mesure, complète principalement le mot de réveil spécifique pour réveiller la machine Module ANR : module de réduction du bruit, utilisé pour supprimer le bruit environnemental, le bruit du vent, le bruit d'impact Module de déverbération : module de déréverbération, utilisé pour éliminer la réverbération environnementale Module AES : algorithme d'annulation d'écho résiduel, utilisé pour supprimer davantage l'écho résiduel ; Module GSC : module de faisceau, qui est activé par défaut lorsque l'entrée est multi-microphone audio. Lorsque Fix/GSC/CHN_SELECT est en outre activé, le faisceau de direction fixe/faisceau de faisceau postfiltrage/médicant étendu personnalisé est activé; Module AGC: module de gain automatique, utilisé pour contrôler le signal de niveau vocal Module GNC: module de bruit de confort, utilisé pour ajouter le bruit de confort Module DTD: module de détection double conversation, utilisé pour détecter l'état de l'appel vocal Module de hurlement: module de hurlement, utilisé pour supprimer le hurlement généré par l'auto-excitation; Module EQ: module d'égalisation, a) Module DAO: module de localisation des sources sonores, utilisé pour localiser la direction de la source sonore;

### 2.2 Processus d'algorithme audio {#22-audio-algorithm-process}

L'algorithme de réseau multimicrophone fournit deux canaux de voix différents.

#### 2.2.1 Processus de réveil {#221-wake-up-process}

Ce processus effectue la réponse et le positionnement de la machine par réveil, et produit l'audio de l'emplacement de la personne de réveil. Le processus spécifique est illustré à la figure 1.

![Figure technique originale](/assets/localized/figures/en/c4d0a8ef803334be32d3.webp)

Figure 1 Schéma du bloc du système de réveil

1. Après que le tableau recueille des informations du tableau, l'écho linéaire est d'abord éliminé par le module AEC, et le BF intégré FAST_AEC effectue une suppression d'écho supplémentaire;

2. La voix est renforcée par la sortie du faisceau fixe;

3. Le module Derevb est connecté pour supprimer la réverbération résiduelle;

4. La source sonore est située à travers le module de réveil;

5. La voix localisée est envoyée au module de post-traitement GSC pour post-filtrage (Note : la flèche bleue est le processus de reconnaissance du nuage, et la voix localisée est directement envoyée à la sortie AGC);

6. La voix traitée est ensuite envoyée au module ANR pour une réduction supplémentaire du bruit;

7. Enfin, il est envoyé au module AGC pour obtenir un gain de voix et envoyé à la fin distante pour communication.

#### 2.2.2 Processus d'appel {#222-calling-process}

Ce processus ne se réveille pas. Sauf pour le module Wakeup, les autres modules sont similaires au processus de wake-up. Le processus spécifique est illustré à la figure 2.

![Figure technique originale](/assets/localized/figures/en/c580444d7f45774ba7c4.webp)

Figure 2 Schéma de bloc du système de processus d'appel

1. Après que le tableau recueille des informations du tableau, l'écho linéaire est d'abord éliminé par le module AEC;

2. Les modules ANR/AINR, Derevb et AES sont reliés pour effectuer respectivement le bruit, l'estimation de la réverbération et l'élimination résiduelle de l'écho;

3. La voix améliorée par la sortie du faisceau supporte la localisation des sources sonores et la prise de son directionnelle;

4. Enfin, il est envoyé aux modules AGC et EQ pour obtenir un gain de voix et envoyé à la fin distante pour l'appel.

### 2.3 Affichage des effets de l'algorithme audio {#23-audio-algorithm-running-effect-display}

#### 2.3.1 Effet du module AEC {#231-aec-module-effect}

L'algorithme d'appel multi-microphone fournit deux canaux de voix différents. Les effets produits par les deux canaux sont les suivants. Notez que l'audio de test utilise le haut-parleur WV2215, le microphone utilise le MSM261D4030H1CPM, et l'environnement de test est le studio Rockchip. Les courbes de réponse et de distorsion de fréquence de l'enceinte sont les suivantes : Figure 3 WV2215

![Figure technique originale](/assets/localized/figures/en/957256d13b3219ef4e68.webp)

![Figure technique originale](/assets/localized/figures/en/fe93493b42e41f09ba43.webp)

Les statistiques des effets de l'algorithme sont effectuées à l'aide de la méthode de réveil plus bruit. Le canal de gauche est l'entrée originale et le canal de droite est la sortie après traitement par algorithme. Parmi eux, la figure de gauche est la figure du domaine de fréquence, et la figure de droite est le résultat statistique du domaine de temps dans la gamme de bruit pur. Effet d'annulation de l'écho linéaire Ce qui suit est le résultat du traitement de l'écho linéaire. Il est à noter que l'audio n'est pas mesuré dans un environnement acoustique professionnel et qu'il y a du bruit environnemental. Le résultat est à titre de référence seulement.

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p008-figure-03.webp)

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p008-figure-04.webp)

Figure 4 Diagramme de bloc du système d'annulation d'écho linéaire Dans ce scénario, l'annulation d'écho est d'environ 30dB en moyenne. Effet d'annulation non linéaire de l'écho Le résultat suivant est le résultat du traitement non linéaire de l'écho. Il convient de noter que l'audio n'est pas mesuré dans un environnement acoustique professionnel et que les résultats ne sont que des références.

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p008-figure-05.webp)

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p008-figure-06.webp)

Figure 5 Schéma de bloc du système d'annulation d'écho non linéaire Dans ce scénario, l'annulation d'écho est en moyenne d'environ 40dB.

#### 2.3.2 Effet du module BF {#232-bf-module-effect}

Voici un test d'interférence. Le site d'essai est Rockchip Studio. La valeur de décibel à 1 m de la source sonore d'essai est 70dB. La source sonore d'essai est à 5 m du réseau de microphone. La valeur de décibel à 1 m de la source sonore d'interférence est 64dB. La source sonore d'interférence est à 1m du tableau de microphone : Effet du processus de réveil Voici un test de réveil dans un environnement général. Les résultats sont à titre indicatif seulement:

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p009-figure-01.webp)

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p009-figure-02.webp)

Figure 6 Schéma d'effet du processus de réveil Dans ce scénario, l'élimination du bruit de fond est en moyenne d'environ 28dB. Remarque : Le réveil vocal utilise uniquement des poutres fixes pour éviter les dommages vocaux. Effet du processus d'appel Voici un test d'appel dans un environnement général, les résultats sont à titre indicatif seulement :

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p009-figure-03.webp)

![Figure technique originale](/docs/rockchip-audio-vqe/assets/en-p009-figure-04.webp)

Figure 7 Diagramme d'effet du processus d'appel Dans ce scénario, l'élimination moyenne du bruit de fond est d'environ 36dB.

## 3. Description de l'appel d'interface d'algorithme audio {#3-audio-algorithm-interface-call-description}

Le processus d'appel de cette bibliothèque est le suivant :

1. Paramètres de réglage : Cette étape est utilisée pour définir les paramètres audio ouverts à l'algorithme du microphone. Parmi eux, le réglage des paramètres liés à l'AEC doit être ajusté en fonction de la cavité audio du produit, des caractéristiques de l'appareil et des exigences d'utilisation. Lors de l'utilisation, il est nécessaire de définir des paramètres en fonction des caractéristiques de chaque produit. Les paramètres par défaut peuvent être utilisés pour l'intégration initiale, puis les paramètres sont ajustés en fonction de l'effet. Le paramètre doit être ajusté à travers le fichier rkaudio_preprocess.h, et le nom du chemin de fichier est utilisé comme paramètre d'entrée pour l'initialisation.

2. Initialisation :

Cette étape est utilisée après l'ouverture de l'appel, avant le traitement du cadre de signal sonore par cadre. La fonction d'interface d'initialisation s'appelle rkaudio_preprocess_init, et l'appel spécifique est le suivant :

```text
st_ptr = rkaudio_preprocess_init(mSampleRate, mBitPerSample, num_src_channel,
num_ref_channel, &param);
```

Parmi eux, mSampleRate prend en charge les taux d'échantillonnage 8kHz, 16kHz, 24kHz, 32kHz, 44.1kHz et 48kHz, la profondeur de bit audio mBitPerSample est de 16bit, num_src_channel est le nombre de canaux micro, num_ref_channel est le nombre de canaux rééchantillonnés, et param est un paramètre d'entrée. Ce paramètre est configuré par rkaudio_preprocess.h et sera décrit en détail plus tard. L'initialisation complète l'initialisation des paramètres internes de l'algorithme et des requêtes de mémoire connexes. Si l'initialisation est réussie, la structure st_ptr est retournée. Si l'initialisation échoue, la structure sera NULL.

3. Traitement de la trame : Cette étape consiste à traiter le signal vocal d'appel en temps réel. L'unité est le cadre. Lorsque chaque cadre est fixé à 16ms et que le taux d'échantillonnage est de 16k échantillons, chaque cadre contient 256 échantillons. Le traitement des cadres comprend la fonction d'interface rkaudio_preprocess_short, et l'appel spécifique est le suivant:

```text
out_size = rkaudio_preprocess_short(st_ptr, (short*)in, out, in_size / 2, &is_wakeup);
```

Parmi eux, st_ptr est la structure générée après initialisation, dans est l'audio d'entrée, l'unité est octet, out est l'audio de sortie, l'unité est courte, et in_size est le nombre d'octets lus dans un cadre, c'est-à-dire 256 * num_channel * 2 .

4. Destruction et libération : Cette étape est utilisée pour libérer les variables de mémoire de l'algorithme après la fin de l'appel. Les fonctions d'interface sont rkaudio_preprocess_destory(st_ptr) et rkaudio_param_deinit(&amp;param).

## 4. Instructions de débogage des paramètres de l'algorithme audio {#4-audio-algorithm-parameter-debugging-instructions}

L'algorithme du tableau multi-microphone est configuré à travers le fichier rkaudio_preprocess.h.

### 4.1 Paramètres des modules globaux {#41-global-module-parameter-settings}

Les paramètres sont principalement divisés en modules AEC et BF, parmi lesquels le module AEC est configuré par la fonction rkaudio_aec_param_init() et le module BF est configuré par la fonction rkaudio_preprocess_param_init(). Voici le réglage de base du nombre de canaux d'entrée audio.

```text
#define NUM_CHANNEL 4      /* Set the total number of channels, that is, the sum of mic
channels and recollection channels */
#define NUM_REF_CHANNEL 2  /* Set the number of recollection channels, here set 2
recollection channels */
#define NUM_DROP_CHANNEL 0 /* Set the number of recollection channels not to be processed,
set to 0 for no discard, set to N (N>0) for discarding the last N channels of the
recollection path */
#define REF_POSITION 0     /* Recollection position, 0 for the recollection channel at the
front of the mic data, 1 for the back */
static short Array[NUM_CHANNEL] = { 0, 1, 2, 3}; /* Set the channel order for irregular
microphone adjustment */
```

### 4.2 Paramètres du module AEC {#42-aec-module-parameter-settings}

Le module AEC est configuré par la fonction rkaudio_aec_param_init() et les principaux paramètres sont les suivants : Les interrupteurs de chaque sous-module sont principalement commandés par model_aec_en, notamment : EN_DELAY, EN_ARRAY_RESET. Pour plus de détails, veuillez consulter les commentaires de code ci-dessous.

```text
param->pos              /* The position of the acquisition channel, assigned by the macro
REF_POSITION */
param->drop_ref_channel /* The number of acquisition channels not processed, assigned by the
macro NUM_DROP_CHANNEL */
param->model_aec_en     /* Set to 0 to disable submodules other than linear AEC, set
EN_DELAY to enable delay estimation, soft acquisition must be enabled, set EN_ARRAY_RESET to
enable input audio channel order reordering */
param->delay_len        /* The default hard acquisition delay point when delay estimation is
not enabled, and the starting delay estimation point when delay estimation is enabled */
param->look_ahead       /* The length of the cached microphone data, unless it is known that
the acquisition microphone signal is later than the acquisition signal, it can be
configured, otherwise it is set to 0 by default */
param->Array_list       /* Configure the order of audio channels, assigned by the array
Array */
param->filter_len       /* Configure the linear AEC filter length. The longer the setting,
the more accurate the echo estimation, but the slower the convergence speed and the greater
the computing power. Generally, it can be configured to 2/4/6/8 */
param->delay_para = rkaudio_delay_param_init() /* Delay estimation submodule parameter
setting */
```

### 4.3 Réglages des paramètres du sous-module d'estimation des retards {#43-delay-estimation-submodule-parameter-settings}

Le module de retard est configuré par la fonction rkaudio_delay_param_init(). Les principaux paramètres sont les suivants:

```text
param->MaxFrame     /* The maximum estimated number of frames for delay estimation. It is
recommended to set it to 16 in general scenarios */
param->LeastDelay   /* The minimum estimated number of frames for delay estimation. It is
recommended to set it to 0 when MaxFrame is not particularly large */
param->JumpFrame    /* The initial number of skipped frames. It is generally set to 12 */
param->DelayOffset  /* The number of offset frames, which is used to prevent the microphone
signal from being delayed later than the collected signal due to excessive delay estimation.
It is generally set to 1 */
param->MicAmpThr    /* The minimum energy threshold of the mic end. If it is lower than this
value, the delay estimation result will not be updated. It is generally set to 50 */
param->RefAmpThr    /* The minimum energy threshold of the ref end. If it is lower than this
value, the delay estimation result will not be updated. It is generally set to 50 */
param->StartFreq    /* The frequency of the start frequency band of delay estimation.
Generally, the frequency band where voice is concentrated is selected. It is adjusted
according to the actual sound reception effect. It is generally set to 500 */
param->EndFreq      /* The frequency of the delay estimation termination band, generally
select the voice concentration band, adjust according to the actual sound reception effect,
generally set to 4000 */
param->SmoothFactor /* Smoothing coefficient, generally set to [0.95,1). The higher the
delay estimation result, the more stable it is, and the lower the delay estimation result,
the faster it is updated. Generally set to 0.97/0.99 */
```

### 4.4 Paramètres du module BF {#44-bf-module-parameter-settings}

Les sous-modules du module BF comprennent principalement : EN_Fastaec, EN_Wakeup, EN_Dereverberation, EN_AES, EN_Agc, EN_Anr, EN_STDT, EN_CNG, EN_EQ, EN_HOWLING, EN_DOA, EN_WIND, EN_AINR, etc. Pour plus de détails, veuillez consulter les commentaires de code ci-dessous.

```text
typedef enum RKPreprocessEnable_
{
    EN_Fastaec = 1 << 0,         /* Linear residual echo cancellation module, this function
is used to further eliminate echo in the wake-up channel */
    EN_Wakeup = 1 << 1, /* Wake-up module */
    EN_Dereverberation = 1 << 2, /* De-reverberation module */
    EN_Nlp = 1 << 3,             /* Non-linear residual echo cancellation module, this
function is used to further eliminate echo in the call channel (this module has been
deprecated) */
    EN_AES = 1 << 4,             /* Non-linear residual echo cancellation module */
    EN_Agc = 1 << 5,             /* Automatic gain control module */
    EN_Anr = 1 << 6,             /* Noise suppression module */
    EN_GSC = 1 << 7,             /* Beam post-filter module, used to further eliminate
noise, whether to open or not depends on the actual effect */
    GSC_Method = 1 << 8,         /* If closed, GSC uses the LMS method, and if opened, GSC
uses the RLS method. The computing power of RLS is higher than that of the LMS algorithm */
    EN_Fix = 1 << 9,             /* Enable fixed direction beam */
    EN_STDT = 1 << 10,           /* Single and double talk detection module */
    EN_CNG = 1 << 11,            /* Comfort noise module */
    EN_EQ = 1 << 12,             /* EQ adjustment module */
    EN_CHN_SELECT = 1 << 13,     /* For customized expansion of MIC demand scenarios */
    EN_HOWLING = 1 << 14,        /* Howling removal module, whether to open or not depends
on the actual scenario requirements */
    EN_DOA = 1 << 15,            /* Sound source localization module, used to estimate the
direction of the sound source, whether to open it depends on the actual scene requirements
*/
    EN_WIND = 1 << 16,           /* Wind noise removal module, whether to open it depends on
the actual scene requirements */
    EN_AINR = 1 << 17,           /* AI noise reduction module, if this module is turned on,
the ANR module will be forced to close */
} RKPreprocessEnable;
```

Le module BF est configuré par la fonction rkaudio_preprocess_param_init(). Les principaux paramètres sont les suivants:

```text
param->model_bf_en /* Submodule switch. Setting it to 0 means that the bf module does not
turn on any module in the non-multi-microphone case. When it is in the multi-microphone
case, the beam module will be run by default. The remaining submodules can be turned on and
off as needed */
param->Targ = 0; /* When EN_Fix is turned on, set the pickup direction */
param->ref_pos = REF_POSITION; /* The position of the acquisition channel, assigned by the
macro REF_POSITION */
param->num_ref_channel = NUM_REF_CHANNEL; /* The total number of acquisition channels,
assigned by the macro NUM_REF_CHANNEL */
param->drop_ref_channel = NUM_DROP_CHANNEL; /* The number of acquisition channels not
processed, assigned by the macro NUM_DROP_CHANNEL */
param->anr_para = rkaudio_anr_param_init_tx();        /* ANR module parameter configuration
*/
param->dereverb_para = rkaudio_dereverb_param_init(); /* De-reverberation module parameter
configuration */
param->aes_para = rkaudio_aes_param_init();           /* AES module parameter configuration
*/
param->dtd_para = rkaudio_dtd_param_init();           /* DTD module parameter configuration
*/
param->agc_para = rkaudio_agc_param_init();           /* AGC module parameter configuration
*/
param->cng_para = rkaudio_cng_param_init();           /* CNG module parameter configuration
*/
param->eq_para = rkaudio_eq_param_init();             /* EQ module parameter configuration
*/
param->howl_para = rkaudio_howl_param_init_tx();      /* Howl module parameter configuration
*/
param->doa_para = rkaudio_doa_param_init();           /* DOA module parameter configuration
*/
```

### 4.5 Paramètres du module ANR {#45-anr-module-parameter-settings}

Le module de réduction du bruit est utilisé pour réduire le bruit de la voix et éliminer le bruit ambiant. Il est configuré par la fonction rkaudio_anr_param_init() :

```text
param->noiseFactor /* Noise estimation level, generally in the range of [0.5f, 1.5f]. The
larger the value, the cleaner the noise elimination */
param->swU /* Noise estimation frame time slice, generally in the range of [2, 20]. The
larger the setting, the more accurate the estimation of stable noise, and the slower the
convergence of sudden noise; on the contrary, the faster the convergence of sudden noise,
but it is easy to cause voice over-elimination */
param->PsiMin /* Voice existence probability judgment threshold, in the range of [0.0f,
1.0f]. The larger the setting, the stronger the noise elimination effect */
param->PsiMax /* Voice existence probability judgment threshold, in the range of [0.0f,
1.0f]. The larger the setting, the stronger the noise elimination effect */
param->fGmin /* Minimum noise elimination value, value range [0.0f, 1.0f], the smaller the
setting, the stronger the noise elimination effect */

param->Sup_Freq1 /* Constant frequency noise suppression point 1, value range [0, 1/2*sample
rate], always suppress the set point noise */
param->Sup_Freq2 /* Constant frequency noise suppression point 2, value range [0, 1/2*sample
rate], always suppress the set point noise */
param->Sup_Energy1 /* Energy threshold corresponding to constant frequency noise suppression
point 1, generally 100000, when the frequency energy exceeds this value, the constant
frequency noise estimate will be updated */
param->Sup_Energy2 /* Energy threshold corresponding to constant frequency noise suppression
point 1, generally 100000, when the frequency energy exceeds this value, the constant
frequency noise estimate will be updated */

param->InterV /* Take the frame interval, generally in the range of [2,20]. The larger the
setting, the smoother the estimated noise, similar to the swU function */
param->BiasMin /* Noise compensation, generally in the range of [1.0f, 2.0f]. The larger the
setting, the stronger the noise elimination effect */
param->UpdateFrm /* Fast convergence length, generally set to 15, fast convergence in the
first 15 frames */
param->NPreGammaThr /* Pure noise probability estimation threshold, generally in the range
of (3.0f, 5.0f). The larger the setting, the stronger the noise elimination effect */
param->NPreZetaThr /* Pure noise probability estimation threshold, generally in the range of
(1.0f, 3.0f). The larger the setting, the stronger the noise elimination effect */
param->SabsGammaThr0 /* Speech non-existence probability estimation threshold, generally in
the range of (0.5f, 1.5f). The larger the setting, the stronger the noise elimination effect
*/
param->SabsGammaThr1 /* Threshold for probability estimation of speech absence, generally in
the range of (2.f, 4.0f), the larger the setting, the stronger the noise elimination
effect*/
param->InfSmooth /* Input signal smoothing coefficient, in the range of (0.0f, 1.0f) */
param->ProbSmooth /* Speech presence probability smoothing coefficient, in the range of
(0.0f, 1.0f) */
param->CompCoeff /* Noise compensation, generally in the range of [1.0f, 2.0f], for
frequency bands below the average noise estimate, compensation is performed, the larger the
setting, the stronger the noise elimination effect */
param->PrioriMin /* Priori signal-to-noise ratio minimum value, in the range of (0.0f,
0.5f), the larger the setting, the weaker the noise elimination effect */
param->PostMax /* Posteriori signal-to-noise ratio maximum value, generally set to 40 */
param->PrioriRatio /* Priori signal-to-noise ratio smoothing coefficient, value range (0.0f,
1.0f), the larger the setting, the stronger the noise elimination effect */
param->PrioriRatioLow /* Priori signal-to-noise ratio smoothing coefficient, value range
(0.0f, 1.0f), the larger the setting, the stronger the noise elimination effect */
param->SplitBand /* Split-band index, value range [0, 32], for the priori signal-to-noise
ratio below this index, use PrioriRatioLow for smoothing, otherwise use PrioriRatio */
param->PrioriSmooth /* Priori signal-to-noise ratio smoothing coefficient, value range
(0.0f, 1.0f), the larger the setting, the stronger the noise elimination effect */
param->TranMode /* Impulse noise switch, set to 0 for off, set to 1 for using the detection
elimination method, set to 2 for using the estimation elimination method */
```

### 4.6 Paramètres du module AINR {#46-ainr-module-parameter-settings}

Par rapport à l'algorithme ANR classique, le module AINR a été amélioré pour éliminer divers bruits non stationnaires (comme le bruit de vent, le bruit d'impact, etc.). Le son après la réduction du bruit de l'IA est plus naturel. Il complète l'ANR traditionnel et peut fonctionner indépendamment ou simultanément avec la réduction du bruit en collaboration.

```text
param->mode = 2; /* Post-processing mode, optional modes 1 and 2, default mode 2. Mode 1 has
better voice protection and smoothing than mode 2, and is suitable for far-field small voice
scenarios; mode 2 has a greater noise reduction depth than mode 1, and is suitable for large
background noise scenarios */
param->alpha1 = 0.35; /* Smoothing coefficient, generally set to 0.35, value range [0,0.65]
*/
param->mini_gain = 0.01; /* Ambient sound retention ratio, value range [0.0,1.0], generally
set range [0.005,0.1], the larger the value, the greater the ambient sound retention */
param->pregain = 1.0; /* Pre-gain before the input audio is sent to AINR, the default value
is 1.0, and the value can be increased or decreased when the front-end gain is too low or
too high, resulting in abnormal effects */
/* The following are reserved parameters for expansion */
param->alpha2 = 0; /* Reserved parameters */
param->preserve1 = 0.0; /* Preserve parameter. When mode==1, this parameter is used as the
noise threshold. The larger the value, the more noise is eliminated. The recommended value
is: 1.0 */
param->preserve2 = 0.0; /* Preserve parameter. When mode==1, this parameter is used as the
voice threshold. The smaller the value, the more voice is preserved. The recommended value
range is: [4,6] */
param->preserve3 = 0; /* Preserve parameter */
param->preserve4 = 0; /* Preserve parameter */
```

### 4.7 Paramètres du module de dé-réverbération {#47-de-reverberation-module-parameter-settings}

Le module de dé-réverbération est utilisé pour éliminer la réverbération. Le module est configuré par rkaudio_dereverb_param_init():

```text
param->rlsLg /* RLS filter order, used for wake-up module reverberation. Within a certain
range, the larger the order, the stronger the reverberation effect and the greater the
computing power consumption. The recommended value is: 4 */
param->curveLg /* Distribution curve order, used for call module reverberation. The larger
the order, the stronger the reverberation effect and the easier it is to over-cancel. The
recommended value is: 10 */
param->delay /* RLS filter delay, which determines the degree of early reverberation
retention. The recommended value is: 2 */
param->forgetting /* RLS filter forgetting factor. The smaller the factor, the stronger the
rls reverberation ability and the easier it is to over-cancel. The recommended range is:
0.98-0.999 */
param->T60 /* Reverberation time estimation value (unit: s). The larger the value, the
stronger the reverberation ability, but the easier it is to over-eliminate. The recommended
value is 0.68 for low reverberation scenes and 1.5 for medium and high reverberation scenes.
*/
param->coCoeff /* Mutual coherence adjustment coefficient to prevent over-elimination. The
smaller the value, the stronger the ability. The recommended value is 2 for low
reverberation scenes and 1 for medium and high reverberation scenes. */
```

### 4.8 Paramètres du module AES {#48-aes-module-parameter-settings}

Le module AES est utilisé pour le traitement non linéaire. Ce module est configuré via rkaudio_aes_param_init().

```text
param->Beta_Up /* Rise speed, the larger the value, the stronger the nonlinear suppression,
the recommended range is 0.001-0.01 */
param->Beta_Down /* Decline speed, the larger the value, the weaker the nonlinear
suppression, the recommended range is 0.001-0.01 */
param->Beta_Up_Low /* Low frequency rise speed, characteristics and values ••are the same as
Beta_Up */
param->Beta_Down_Low /* Low frequency fall speed, characteristics and values ••are the same
as Beta_Down */
param->low_freq /* Low frequency segment */
param->high_freq /* High frequency segment */
param->THD_Flag /* Set to 1 to enable harmonic distortion suppression, set to 0 to disable
*/
param->HARD_Flag /* Set to 1 to enable Hard mode, which is stronger for echo cancellation
suppression, but may also cause voice over-cancellation */
int i, j;

/**
 * The 3 columns correspond to the low frequency segment, the middle frequency segment, and
the high frequency segment (set by the low_freq and high freq above
 * The first row indicates the minimum value of the residual echo ratio of each frequency
band. The recommended value range is [1.0f, 5.0f]. The larger the setting, the stronger the
echo cancellation effect
 * The second row indicates the ratio of residual echo elimination of each frequency band.
The recommended value range is [1.0f, 3.0f]. The larger the setting, the stronger the echo
cancellation effect
 */
param->LimitRatio[2][3]
/**
 * Harmonic suppression frequency band, up to 4 frequency bands can be set. If not needed,
this row can be set to 0
 * Each row represents a frequency band. The first column indicates the starting point of
the frequency band, and the second column indicates the ending point of the frequency band.
The value range is [0,1/2*sample rate]
 */
param->ThdSplitFreq[4][2]

/**
 * The degree of harmonic suppression corresponds to the four frequency bands in the table
above, and the corresponding elimination ratio is configured. When there are all 0 rows
above, the settings of the corresponding rows in the table will also be invalid.
 * From the first column to the last column, they represent the ratio of the corresponding
fundamental frequency to be eliminated when the frequency band may become the second to
eleventh harmonics. The generally recommended value range is
 * [0.001f, 1.0f]. The larger the setting, the stronger the elimination effect.
 */
param->ThdSupDegree[4][10]

/**
 * The frequency band configured as Hard mode and the frequency band for calculating the
average gain. The first column indicates the start and the second column indicates the end.
The value range is
 * [0, 1/2*sample rate]. The frequency band configured as Hard mode can be set to a maximum
of 4. The last line is the frequency band for calculating the average gain.
 * This frequency band will be used in the next parameter HardThreshold.
 */
param->HardSplitFreq[5][2]

/**
 * The threshold for turning on Hard mode. The 4 thresholds correspond to the 4 frequency
bands configured in the previous parameter.
 * Use the average gain frequency band to compare with the threshold configured by this
parameter. When the average gain is lower than the threshold, the corresponding frequency
band will turn on the Hard mode.
 */
param->HardThreshold[4]
```

### 4.9 Paramètres du module AGC {#49-agc-module-parameter-settings}

Le module AGC est utilisé pour améliorer la parole et est configuré par la fonction rkaudio_agc_param_init() :

```text
param->attack_time = 400.0; /* Recommended range: 20~600ms. Trigger time, that is, the time
required for AGC gain to rise */
param->release_time = 400.0; /* Recommended range: 20~600ms. Release time, that is, the time
required for AGC gain to fall */
param->max_gain = 30.0; /* Recommended range: 0~50dB. Maximum gain, also the linear gain */
param->max_peak = -3.0; /* Value range: 0~-87dB. The maximum energy of the output speech
after AGC processing */
param->fRth0 = -65.0f; /* Value range: 0~-87dB. Noise gate threshold, speech below this
value will not be gained */
param->fRth1 = -60.0f; /* Value range: 0~-87dB. Energy dB threshold at the end of expansion
segment, speech above this value is gained at max_gain */
param->fRth2 = -35.0f; /* Value range: 0~-87dB. Energy dB threshold at the start of
compression segment, speech gain above this value gradually decreases to 0dB */
```

Note 1: Le segment de compression doit satisfaire aux conditions suivantes: fRth2 + max_gain doit être inférieur à 0dB et inférieur à max_peak, sinon un clippage se produira. Note 2: Les paramètres ci-dessus sont des paramètres valides pour le débogage AGC, et tous les autres paramètres sont obsolètes. Comme les versions précédentes peuvent continuer à utiliser les anciens paramètres obsolètes pour la compatibilité, les versions ultérieures des paramètres supprimeront progressivement les paramètres obsolètes. C'est pourquoi, ceci est spécialement indiqué ici.

### 4.10 Réglage des paramètres GNC {#410-cng-parameter-setting}

Le réglage des paramètres de bruit confortable (CNG) est utilisé pour ajouter un bruit blanc confortable pendant l'appel. Il n'existe que dans le processus d'enregistrement, et ce module est généralement désactivé.

```text
param->fSmoothAlpha /* Value range: 0.0f~1.0f, apply comfort noise smoothness, default 0.92
*/
param->fSpeechGain /* Value range: 0.0f~1.0f, apply comfort noise speech texture simulation
degree, default 0.3 */
param->fGain /* Recommended range: 0~50dB, apply comfort noise amplitude ratio, default 2 */
param->fMpy /* Recommended range: 0~50dB, white noise random number generation amplitude,
default 5 */
```

### 4.11 Réglage des paramètres du module DTD {#411-dtd-module-parameter-setting}

Le paramètre DTD sert à déterminer si la voix est en un seul haut-parleur ou en deux-parleurs.

```text
param->ksiThd_high = 0.70f /* Single-speaker and double-speaker judgment threshold, ceil
threshold, above this threshold, it is judged as single-speaker */
param->ksiThd_low = 0.50f; /* floor threshold, below this threshold, it is judged as single-
speaker */
```

Note : Cette valeur est le seuil de départ, et l'algorithme actuel utilise une mise à jour adaptative.

### 4.12 Exemple de paramètre recommandé {#412-recommended-parameter-example}

Les paramètres recommandés pour le réveil sont les suivants:

```text
param->model_bf_en = EN_Wakeup | EN_Fastaec | EN_STDT | EN_Agc;
```

Les paramètres recommandés pour les appels vocaux sont les suivants:

```text
param->model_bf_en = EN_Fastaec | EN_STDT | EN_AES | EN_Anr | EN_Dereverberation | EN_Agc;
```

{% endraw %}

## Tests et acceptation de la mise en réseau des téléphones portables {#microphone-array-testing-and-acceptance}

- [Essais de la matrice de microphone ArmSoM : haut-parleurs, cohérence d'enregistrement et fonctions vocales](/fr/articles/rockchip-microphone-array-test/)
