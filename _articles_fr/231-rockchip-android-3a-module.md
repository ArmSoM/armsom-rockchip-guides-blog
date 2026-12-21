---
title: Guide du développeur de module 3A Android Rockchip
description: Rockchip Android 3A Module Guide de développeur — V1.0.0
excerpt: Guide du développeur de module 3A Android Rockchip
translation_key: 231-rockchip-android-3a-module
slug: 231-rockchip-android-3a-module
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- Audio
- AEC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur de module 3A Android Rockchip

Compléter l'édition technique en quatre chapitres de la source chinoise RK-KF-YF-793 V1.0.0 datée : construction, activation, paramètres et dépannage. Sa table d'applicabilité indique toutes les versions de chips/all kernel; c'est la portée de source historique, pas une promesse de compatibilité actuelle. Il n'existe qu'une source chinoise, sans chiffres originaux anglais. Les diagrammes audio-pathes monospaces restent des codes modifiables, accompagnés de cultures originales de diagrammes chinois-PDF; ces derniers ne sont pas censés être des oeuvres d'art localisées. Le contenu juridique, le public, la révision et les duplicata sont omis, et non les paramètres techniques. Aucune commande, enregistrement ou tests matériels n'a été effectué.

Notes de rédaction : code/tables à partage de page sont joints, la ligne PDF enveloppe à l'intérieur UUIDs réparés, et le caractère final de la rubrique 4.1 restauré. La source laisse attenuate_time et les cinq descriptions de DAO vierges; elles restent vierges. supEnergy2 dit -- point 1; fRk1/fRk2 disent pente d'expansion et inactive; HardThreshold/PrioriRatio boyau est conservé plutôt que de deviner la sémantique algorithme. Les commentaires de code, UUID, noms de paramètres, journaux et ellipses sources sont conservés. Sécurité : adb root/remount et setenforce 0 ne sont que pour les dispositifs de débogage autorisés ; ce dernier désactive l'application de SELinux, donc restaurer la politique après test. Les dumps audio peuvent contenir des enregistrements privés : restreindre l'accès et les supprimer lorsque ce n'est plus nécessaire.

<!-- source:cn p2 unit:0 -->

## 1. Construire {#1-build}

<!-- source:cn p3 unit:1 -->

### 1.1 Localiser le BoardConfig.mk du projet {#11-locate-the-projects-boardconfigmk}

<!-- source:cn p3 unit:2 -->

L'emplacement BoardConfig.mk dépend de la puce et du produit sélectionné avec le déjeuner. Exemple : puce rk3588, produit rk3588_u.

<!-- source:cn p3 unit:3 -->

```text
# echo $TARGET_PRODUCT
# rk3588_u
```

<!-- source:cn p3 unit:4 -->

Ensuite, BoardConfig.mk est à device/rockchip/rk3588/rk3588_u/BoardConfig.mk.

<!-- source:cn p3 unit:5 -->

### 1.2 Ajouter le commutateur de construction {#12-add-the-build-switch}

<!-- source:cn p3 unit:6 -->

Ajouter le commutateur suivant au BoardConfig.mk du projet afin que le matériel/puce/audio/préprocess soit construit.

<!-- source:cn p3 unit:7 -->

```text
BOARD_USE_AUDIO_PREPROCESS := true
```

<!-- source:cn p3 unit:8 -->

## 2. Activer {#2-enable}

<!-- source:cn p3 unit:9 -->

### 2.1 Déclarer les effets {#21-declare-the-effects}

<!-- source:cn p3 unit:10 -->

Modifier frameworks/av/media/libeffects/data/audio_effects.xml pour déclarer la collecte d'effet suivante.

<!-- source:cn p3 unit:11 -->

```text
<libraries>
    <!-- 保留已有内容, 添加下面的配置项 -->
    <library name="rkpreprocess" path="librkpreprocess.so"/>
</libraries>
<effects>
    <!-- 保留已有内容, 添加下面的配置项 -->
    <effect name="preproc_aec_normal" library="rkpreprocess" uuid="bb392ec0-8d4d-11e0-a896-0002a5d5c51b"/>
    <effect name="preproc_aec_delay" library="rkpreprocess" uuid="55fa4ede-4adb-45fe-80b9-0002a5d5c51b"/>
    <effect name="preproc_aec_array_reset" library="rkpreprocess"
uuid="49cd17f2-819f-4acd-9541-0002a5d5c51b"/>
    <effect name="preproc_bf_fast_aec" library="rkpreprocess" uuid="b5bfc822-0b26-4230-adcb-0002a5d5c51b"/>
    <effect name="preproc_bf_wakeup" library="rkpreprocess" uuid="9ed2a703-5336-4a49-9bbf-0002a5d5c51b"/>
    <effect name="preproc_bf_dereverb" library="rkpreprocess" uuid="bd266323-f95b-4c4f-ab34-0002a5d5c51b"/>
    <effect name="preproc_bf_nlp" library="rkpreprocess" uuid="53e4a6d1-4e6b-4421-afbc-0002a5d5c51b"/>
    <effect name="preproc_bf_aes" library="rkpreprocess" uuid="3ad36ef7-2f2a-42cc-afa3-0002a5d5c51b"/>
    <effect name="preproc_bf_agc" library="rkpreprocess" uuid="aa8130e0-66fc-11e0-bad0-0002a5d5c51b"/>
    <effect name="preproc_bf_anr" library="rkpreprocess" uuid="20b2732e-28e9-4b6b-968a-0002a5d5c51b"/>
    <effect name="preproc_bf_gsc" library="rkpreprocess" uuid="19d4a390-7e23-488b-8568-0002a5d5c51b"/>
    <effect name="preproc_bf_gsc_method" library="rkpreprocess" uuid="79dbccc7-d690-4ed3-be87-0002a5d5c51b"/>
    <effect name="preproc_bf_fix" library="rkpreprocess" uuid="8e8fe0d9-e335-4a75-847a-0002a5d5c51b"/>
    <effect name="preproc_bf_dtd" library="rkpreprocess" uuid="97ef38d0-9346-48d3-aeed-0002a5d5c51b"/>
    <effect name="preproc_bf_cng" library="rkpreprocess" uuid="c0c12199-fccb-45a0-a912-0002a5d5c51b"/>
    <effect name="preproc_bf_eq" library="rkpreprocess" uuid="5f4428b2-6827-4a06-842f-0002a5d5c51b"/>
    <effect name="preproc_bf_chn_select" library="rkpreprocess" uuid="874978b4-1b82-470f-be80-0002a5d5c51b"/>
    <effect name="preproc_bf_howling" library="rkpreprocess" uuid="22075603-4d9d-40a6-bfac-0002a5d5c51b"/>
    <effect name="preproc_bf_doa" library="rkpreprocess" uuid="50404545-a180-40ad-a8f4-0002a5d5c51b"/>
    <effect name="preproc_bf_wind" library="rkpreprocess" uuid="2b8fea18-547e-4af7-85c9-0002a5d5c51b"/>
    <effect name="preproc_bf_ainr" library="rkpreprocess" uuid="a2913959-f123-43bc-ad9c-0002a5d5c51b"/>
    <effect name="preproc_rx_anr" library="rkpreprocess" uuid="9b6b4c6f-9fba-453b-9f33-0002a5d5c51b"/>
    <effect name="preproc_rx_howling" library="rkpreprocess" uuid="f55efb11-dc37-4844-a160-0002a5d5c51b"/>
    <effect name="preproc_ref_hw" library="rkpreprocess" uuid="b95396ba-60ed-424d-8ec7-0002a5d5c51b"/>
    <effect name="preproc_ref_sw_dlp" library="rkpreprocess" uuid="7583028a-e283-4cb5-9c0f-0002a5d5c51b"/>
    <effect name="preproc_ref_sw_alp_playback" library="rkpreprocess"
uuid="d3cb7c9b-79a1-4a84-b26c-0002a5d5c51b"/>
    <effect name="preproc_ref_sw_alp_capture" library="rkpreprocess"
uuid="4f7f9f58-122b-4dc6-831d-0002a5d5c51b"/>
</effects>
```

<!-- source:cn p4 unit:13 -->

### 2.2 Activer les effets {#22-enable-the-effects}

<!-- source:cn p4 unit:14 -->

Pour les détails sur les effets, voir Rockchip_Developer_Guide_Microphone_Array_Tuning.pdf. Avant de permettre les effets, apporter les deux changements suivants :

<!-- source:cn p4 unit:15 -->

1) Réglez la longueur de cadre d'enregistrement tinyalsa_hal sur 16 ms, arrondie vers le bas.

<!-- source:cn p4 unit:16 -->

```text
period_size = (int)(rate * 0.016 / 4) * 4
```

<!-- source:cn p4 unit:17 -->

À 48000 Hz, period_size = (int) (48000 * 0,016 / 4) * 4 = 768. À 44100 Hz, period_size = (int) (44100 * 0,016 / 4) * 4 = 704. Puis mettez à jour la configuration pcm correspondante dans hardware/rockchip/audio/tinyalsa_hal/audio_hw.c.

<!-- source:cn p4 unit:18 -->

```text
static struct pcm_config pcm_config_in = {
    // ...
    .rate = 48000,
    .period_size = 768,
};
```

<!-- source:cn p4 unit:19 -->

2) Changez le nombre de canaux MIC.

<!-- source:cn p5 unit:20 -->

Après avoir confirmé le nombre de canaux MIC, mettez à jour la configuration ci-dessous; exemple : 2 canaux MIC, dans hardware/rockchip/audio/tinyalsa_hal/audio_hw.c.

<!-- source:cn p5 unit:21 -->

```text
#define PCM_CAPTURE_CHANNELS 2
```

<!-- source:cn p5 unit:22 -->

Un seul CMI est actuellement géré en 2 canaux.

<!-- source:cn p5 unit:23 -->

#### 2.2.1 AEC {#221-aec}

<!-- source:cn p5 unit:24 -->

| <code>effect</code> | Descriptif |
| --- | --- |
| <code>preproc_aec_normal</code> | Module AEC |
| <code>preproc_aec_delay</code> | Sous-module de l'évaluation des délais de la CVE |
| <code>preproc_aec_array_reset</code> | Récommander les canaux audio d'entrée AEC |
| <code>preproc_ref_hw</code> | Référence du retour de boucle matérielle |
| <code>preproc_ref_sw_dlp</code> | Référence du logiciel en boucle avec DLP |
| <code>preproc_ref_sw_alp_playback</code> | Loopback logiciel: tampon données Aloop |
| <code>preproc_ref_sw_alp_capture</code> | Loopback logiciel: acquérir des données Aloop |

<!-- source:cn p5 unit:25 -->

AEC a besoin d'un signal de référence loopback pour annuler l'écho, donc configurez-le pour le chemin audio ou la topologie réelle.

<!-- source:cn p5 unit:26 -->

1) Le retour du matériel. Dans les diagrammes, [L1][R1]... est une référence de données en boucle d'avant le SPK vers une interface audio (CPU DAI1); [L2][R2]... est des données MIC.

<!-- source:cn p5 unit:27 -->

```text
HAL                 | Kernel                             | Hardware
                    |                                    |
                    |                      +----------+  |
+----------------+  | [L1][R1]...          | CPU DAI0 |  |               +-----+
| Output Stream  *------------------------>*          *----\------------>* SPK |
+----------------+  |                      +----------+  |  \            +-----+
                    |                                    |  |(Wired)
                    |                      +----------+  |  |
+----------------+  | [L2][R2][L1][R1]...  | CPU DAI1 |  |  v [L2][R2]...+-----+
| Input Stream   *<========================*          *<====+<-----------* MIC |
+----------------+  |                      +----------+  |               +-----+
                    |                                    |
```

![Audio](/docs/rockchip-android-3a-module/assets/cn-diagram-27.webp)

<!-- source:cn p5 unit:28 -->

```text
HAL                 | Kernel                             | Hardware
                    |                                    |
                    |                      +----------+  |
+----------------+  | [L1][R1]...          | CPU DAI0 |  |               +-----+
| Output Stream  *------------------------>*          *----\------------>* SPK |
+----------------+  |                      +----------+  |  \            +-----+
                    |                                    |  |
                    |                     +------------+ |  |(Wired)
                    |                     | Combo DAI  | |  |
                    |                     |+----------+| |  |
                    |                     || CPU DAI1 || |  /
                    |                     ||          *<---/
+----------------+  | [L2][R2][L1][R1]... |+----------+| |
| Input Stream   *<=======================*            | |
+----------------+  |                     |+----------+| |
                    |                     || CPU DAI2 || |    [L2][R2]...+-----+
                    |                     ||          *<-----------------* MIC |
                    |                     |+----------+| |               +-----+
                    |                     +------------+ |
```

![Audio](/docs/rockchip-android-3a-module/assets/cn-diagram-28.webp)

![Audio](/docs/rockchip-android-3a-module/assets/cn-diagram-29.webp)

<!-- source:cn p6 unit:30 -->

Changez le nombre de canaux de référence; exemple: 2 canaux de référence dans hardware/rockchip/audio/tinyalsa_hal/audio_hw.c.

<!-- source:cn p6 unit:31 -->

```text
#define PCM_REFERENCE_CHANNELS 2
```

<!-- source:cn p6 unit:32 -->

Modifier frameworks/av/media/libeffects/data/audio_effects.xml pour lier les flux appropriés aux effets suivants.

<!-- source:cn p6 unit:33 -->

```text
<!-- 如果没有声明 preprocess, 则直接添加下面的配置, 并忽略下面的注释 -->
<preprocess>
    <stream type="mic">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_aec_normal"/>
        <apply effect="preproc_ref_hw"/>
    </stream>
    <stream type="voice_communication">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_aec_normal"/>
        <apply effect="preproc_ref_hw"/>
    </stream>
</preprocess>
```

<!-- source:cn p6 unit:34 -->

2) Le loopback logiciel utilisant DLP s'applique lorsque la lecture et l'enregistrement utilisent le même cpu dai. Dans le diagramme, [L1][R1]... est des données de référence tamponnées dans DLP; [L2][R2]... est des données MIC.

<!-- source:cn p6 unit:35 -->

```text
HAL                 | Kernel                             | Hardware
                    |                                    |
                    |                      +----------+  |
+----------------+  | [L1][R1]...          | CPU DAI0 |  |
| Output Stream  *-------------------------*---\      |  |
+----------------+  |                      |    \     |  |
                    |                      |    |(DLP)|  |
+----------------+  | [L2][R2][L1][R1]...  |    v     |  |  [L2][R2]...  +-----+
| Input Stream   *<========================*====+<----*------------------* MIC |
+----------------+  |                      |          |  |               +-----+
                    |                      +----------+  |
```

![Audio](/docs/rockchip-android-3a-module/assets/cn-diagram-35.webp)

<!-- source:cn p6 unit:36 -->

Modifier la configuration du noyau pour construire DLP.

<!-- source:cn p6 unit:37 -->

```text
CONFIG_SND_SOC_ROCKCHIP_DLP_PCM
```

<!-- source:cn p6 unit:38 -->

Modifier la configuration dts pour activer DLP sur le cpu dai correspondant.

<!-- source:cn p7 unit:39 -->

```text
&i2s {
        rockchip,digital-loopback;
};
```

<!-- source:cn p7 unit:40 -->

Les valeurs possibles de cpu dai comprennent i2s0_8ch, i2s1_8ch, i2s2_2ch, i2s3_2ch, sai0 et sai1. Ajouter la configuration de route correspondante dans tinyalsa_hal. Différents noms de cartes son utilisent différents fichiers de configuration; vérifiez sound_card_config_list. Si aucun n'est utilisé, default_config.h est utilisé. Exemple : référence MIC 2 canaux + 2 canaux.

<!-- source:cn p7 unit:41 -->

```text
diff --git a/tinyalsa_hal/codec_config/default_config.h
b/tinyalsa_hal/codec_config/default_config.h
index a554492..114e3d2 100755
--- a/tinyalsa_hal/codec_config/default_config.h
+++ b/tinyalsa_hal/codec_config/default_config.h
@@ -198,6 +202,10 @@ const struct config_control
default_main_mic_capture_controls[] = {
         .ctl_name = "Capture MIC Path",
         .str_val = "Main Mic",
     },
+    {
+        .ctl_name = "Software Digital Loopback Mode",
+        .str_val = "4CH: 2 Mics + 2 Loopbacks",
+    },
 };

 const struct config_control default_hands_free_mic_capture_controls[] = {
```

<!-- source:cn p7 unit:42 -->

Les options disponibles sont énumérées ci-dessous, les configurer pour le compte de MIC et le compte de canal de référence.

<!-- source:cn p7 unit:43 -->

```text
static const char *const dlp_text[] = {
        "Disabled",
        "2CH: 1 Loopback + 1 Mic",
        "2CH: 1 Mic + 1 Loopback",
        "2CH: 1 Mic + 1 Loopback-mixed",
        "2CH: 2 Loopbacks",
        "4CH: 2 Mics + 2 Loopbacks",
        "4CH: 2 Mics + 1 Loopback-mixed",
        "4CH: 4 Loopbacks",
        "6CH: 4 Mics + 2 Loopbacks",
        "6CH: 4 Mics + 1 Loopback-mixed",
        "6CH: 6 Loopbacks",
        "8CH: 6 Mics + 2 Loopbacks",
        "8CH: 6 Mics + 1 Loopback-mixed",
        "8CH: 8 Loopbacks",
        "10CH: 8 Mics + 2 Loopbacks",
        "10CH: 8 Mics + 1 Loopback-mixed",
        "16CH: 8 Mics + 8 Loopbacks",
};
```

<!-- source:cn p7 unit:44 -->

Changez le nombre de canaux de référence; exemple: 2 canaux de référence dans hardware/rockchip/audio/tinyalsa_hal/audio_hw.c.

<!-- source:cn p8 unit:45 -->

```text
#define PCM_REFERENCE_CHANNELS 2
```

<!-- source:cn p8 unit:46 -->

Modifier frameworks/av/media/libeffects/data/audio_effects.xml pour lier les flux appropriés aux effets suivants.

<!-- source:cn p8 unit:47 -->

```text
<!-- 如果没有声明 preprocess, 则直接添加下面的配置, 并忽略下面的注释 -->
<preprocess>
    <stream type="mic">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_aec_normal"/>
        <apply effect="preproc_ref_sw_dlp"/>
    </stream>
    <stream type="voice_communication">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_aec_normal"/>
        <apply effect="preproc_ref_sw_dlp"/>
    </stream>
</preprocess>
```

<!-- source:cn p8 unit:48 -->

3) Le loopback logiciel utilisant Aloop s'applique lorsque la lecture et l'enregistrement utilisent différentes interfaces cpu dai. [L1][R1]... est des données de référence tamponnées dans Aloop; [L2][R2]... est des données MIC. Les données de CMI et de référence sont combinées à l'étape no 4.

<!-- source:cn p8 unit:49 -->

```text
HAL                 | Kernel                             | Hardware
                    |                                    |
  <Far End In>      |                      +----------+  |
+------*---------+  | [L1][R1]...          | CPU DAI0 |  |               +-----+
| Output Stream  *------------------------>*          *----------------->* SPK |
+------*---------+  |                      +----------+  |               +-----+
       | Step#1     |                                    |
       |[L1][R1]... |                                    |
       v            |                                    |
+------*--------+   |                      +----------+  |
|               |   |                      | Aloop    |  |
|(optional pre  *------------------------->* Playback |  |
|  resampler)   |   |                      | PCM      |  |
+---------------+   |                      +----------+  |
                    |                        |#cable0    |
                    |                        |           |
                    |                        v           |
+---------------+   |                      +-*--------+  |
|               |   | Step#2               | Aloop    |  |
|(optional post *<-------------------------* Capture  |  |
|  resampler)   |   |                      | PCM      |  |
+-----*-*-------+   |                      +----------+  |
Step#4| ^ Step#3    |                                    |
<AEC> | |[L2][R2]...|                                    |
      v |           |                      +----------+  |            <Near End>
+-----*-*--------+  | Step#2'              | CPU DAI1 |  |  [L2][R2]...  +-----+
| Input Stream   *<------------------------*          *<-----------------* MIC |
+-----*----------+  |                      +----------+  |               +-----+
  <Far End Out>     |                                    |
```

![Audio](/docs/rockchip-android-3a-module/assets/cn-diagram-49.webp)

<!-- source:cn p9 unit:50 -->

Modifier la configuration du noyau pour construire Aloop.

<!-- source:cn p9 unit:51 -->

```text
CONFIG_SND_DRIVERS
CONFIG_SND_ALOOP
```

<!-- source:cn p9 unit:52 -->

Nombre de canaux de référence : aucune configuration n'est nécessaire car Aloop par défaut sur 2 canaux. Fichier : hardware/rockchip/audio/tinyalsa_hal/audio_hw.c.

<!-- source:cn p9 unit:53 -->

```text
#define PCM_REFERENCE_CHANNELS 0
```

<!-- source:cn p9 unit:54 -->

Modifier frameworks/av/media/libeffects/data/audio_effects.xml pour lier les flux appropriés aux effets suivants.

<!-- source:cn p9 unit:55 -->

```text
<!-- 如果没有声明 preprocess, 则直接添加下面的配置, 并忽略下面的注释 -->
<preprocess>
    <stream type="mic">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_aec_normal"/>
        <apply effect="preproc_ref_sw_alp_capture"/>
    </stream>
    <stream type="voice_communication">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_aec_normal"/>
        <apply effect="preproc_ref_sw_alp_capture"/>
    </stream>
</preprocess>

<!-- 如果没有声明 postprocess, 则直接添加下面的配置, 并忽略下面的注释 -->
<postprocess>
    <stream type="voice_call">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_ref_sw_alp_playback"/>
    </stream>
</postprocess>
```

<!-- source:cn p9 unit:56 -->

#### 2.2.2 BF {#222-bf}

<!-- source:cn p10 unit:57 -->

| <code>effect</code> | Descriptif |
| --- | --- |
| <code>preproc_bf_fast_aec</code> | BF annulation linéaire de l'écho résiduel; supprime encore l'écho dans le chemin de réveil |
| <code>preproc_bf_wakeup</code> | Module de réveil BF |
| <code>preproc_bf_dereverb</code> | Module de déréverbération BF |
| <code>preproc_bf_nlp</code> | BF annulation non linéaire de l'écho résiduel pour une suppression supplémentaire de l'écho dans le chemin d'appel (déprécié) |
| <code>preproc_bf_aes</code> | BF annulation non linéaire des échos résiduels |
| <code>preproc_bf_agc</code> | Contrôle automatique des gains de BF |
| <code>preproc_bf_anr</code> | BF suppression du bruit |
| <code>preproc_bf_gsc</code> | BF faisceau formant post-filtre pour la suppression du bruit; permettre selon les résultats réels |
| <code>preproc_bf_gsc_method</code> | BF: désactivé sélectionne LMS pour GSC; activé sélectionne RLS, ce qui nécessite plus de calcul que LMS |
| <code>preproc_bf_fix</code> | BF faisceau de direction fixe |
| <code>preproc_bf_dtd</code> | Détection BF à double ou simple conversation |
| <code>preproc_bf_cng</code> | Module BF confort-bruit |
| <code>preproc_bf_eq</code> | Ajustement BF EQ |
| <code>preproc_bf_chn_select</code> | Scénarios d'expansion de MIC personnalisés BF |
| <code>preproc_bf_howling</code> | Suppression des hurlements BF; activer comme le requiert le scénario |
| <code>preproc_bf_doa</code> | BF estime la direction de la source de localisation des sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources de sources |
| <code>preproc_bf_wind</code> | BF suppression du bruit du vent; activer au besoin |
| <code>preproc_bf_ainr</code> | Réduction du bruit de l'IA BF; la désactivation forcée de l'ANR |

<!-- source:cn p10 unit:58 -->

Pour activer preproc_bf_fast_aec et preproc_bf_aes, configurez d'abord AEC. Modifier frameworks/av/media/libeffects/data/audio_effects.xml pour lier les flux aux effets ci-dessous.

<!-- source:cn p10 unit:59 -->

1) Effets BF recommandés pour le réveil:

<!-- source:cn p10 unit:60 -->

```text
<!-- 如果没有声明 preprocess, 则直接添加下面的配置, 并忽略下面的注释 -->
<preprocess>
    <stream type="mic">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_bf_wakeup"/>
        <apply effect="preproc_bf_fast_aec"/>
        <apply effect="preproc_bf_dtd"/>
        <apply effect="preproc_bf_agc"/>
    </stream>
    <stream type="voice_communication">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_bf_wakeup"/>
        <apply effect="preproc_bf_fast_aec"/>
        <apply effect="preproc_bf_dtd"/>
        <apply effect="preproc_bf_agc"/>
    </stream>
</preprocess>
```

<!-- source:cn p11 unit:62 -->

2) Effets BF recommandés pour les appels téléphoniques :

<!-- source:cn p11 unit:63 -->

```text
<!-- 如果没有声明 preprocess, 则直接添加下面的配置, 并忽略下面的注释 -->
<preprocess>
    <stream type="mic">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_bf_fast_aec"/>
        <apply effect="preproc_bf_dtd"/>
        <apply effect="preproc_bf_aes"/>
        <apply effect="preproc_bf_anr"/>
        <apply effect="preproc_bf_agc"/>
        <apply effect="preproc_bf_dereverb"/>
    </stream>
    <stream type="voice_communication">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_bf_fast_aec"/>
        <apply effect="preproc_bf_dtd"/>
        <apply effect="preproc_bf_aes"/>
        <apply effect="preproc_bf_anr"/>
        <apply effect="preproc_bf_agc"/>
        <apply effect="preproc_bf_dereverb"/>
    </stream>
</preprocess>
```

<!-- source:cn p11 unit:64 -->

3) Relier les autres effets au besoin.

<!-- source:cn p11 unit:65 -->

#### 2.2.3 RX {#223-rx}

<!-- source:cn p11 unit:66 -->

| <code>effect</code> | Descriptif |
| --- | --- |
| <code>preproc_rx_anr</code> | Suppression du bruit; activer comme le prévoit le scénario |
| <code>preproc_rx_howling</code> | Suppression des hurlements; activer comme le requiert le scénario |

<!-- source:cn p11 unit:67 -->

Modifier frameworks/av/media/libeffects/data/audio_effects.xml pour lier les flux aux effets requis ci-dessous.

<!-- source:cn p11 unit:68 -->

```text
<!-- 如果没有声明 preprocess, 则直接添加下面的配置, 并忽略下面的注释 -->
<preprocess>
    <stream type="mic">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_rx_anr"/>
        <apply effect="preproc_rx_howling"/>
    </stream>
    <stream type="voice_communication">
        <!-- 保留已有内容, 添加下面的配置项 -->
        <apply effect="preproc_rx_anr"/>
        <apply effect="preproc_rx_howling"/>
    </stream>
</preprocess>
```

<!-- source:cn p12 unit:69 -->

### 2.3 Vérification {#23-verification}

<!-- source:cn p12 unit:70 -->

1) Vérifiez l'enregistrement avec AudioFlinger en utilisant dumpsys media.audio_flinger.

<!-- source:cn p12 unit:71 -->

```text
# dumpsys media.audio_flinger
[...]
Libraries loaded:
 [...]
 Library rkpreprocess
  path: /vendor/lib/soundfx/librkpreprocess.so
  Aloop Capture / Rockchip Electronics Co. Ltd.
    UUID: 4f7f9f58-122b-4dc6-831d-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  Aloop Playback / Rockchip Electronics Co. Ltd.
    UUID: d3cb7c9b-79a1-4a84-b26c-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820204
  Digital Loopback / Rockchip Electronics Co. Ltd.
    UUID: 7583028a-e283-4cb5-9c0f-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  HW Loopback / Rockchip Electronics Co. Ltd.
    UUID: b95396ba-60ed-424d-8ec7-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  RX HOWLING / Rockchip Electronics Co. Ltd.
    UUID: f55efb11-dc37-4844-a160-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  RX ANR / Rockchip Electronics Co. Ltd.
    UUID: 9b6b4c6f-9fba-453b-9f33-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  BF AINR / Rockchip Electronics Co. Ltd.
    UUID: a2913959-f123-43bc-ad9c-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  BF WIND / Rockchip Electronics Co. Ltd.
    UUID: 2b8fea18-547e-4af7-85c9-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  BF DOA / Rockchip Electronics Co. Ltd.
    UUID: 50404545-a180-40ad-a8f4-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
BF HOWLING / Rockchip Electronics Co. Ltd.
  UUID: 22075603-4d9d-40a6-bfac-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF CHN Select / Rockchip Electronics Co. Ltd.
  UUID: 874978b4-1b82-470f-be80-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF EQ / Rockchip Electronics Co. Ltd.
  UUID: 5f4428b2-6827-4a06-842f-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF CNG / Rockchip Electronics Co. Ltd.
  UUID: c0c12199-fccb-45a0-a912-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF DTD / Rockchip Electronics Co. Ltd.
  UUID: 97ef38d0-9346-48d3-aeed-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF FIX / Rockchip Electronics Co. Ltd.
  UUID: 8e8fe0d9-e335-4a75-847a-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF GSC Method / Rockchip Electronics Co. Ltd.
  UUID: 79dbccc7-d690-4ed3-be87-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF GSC / Rockchip Electronics Co. Ltd.
  UUID: 19d4a390-7e23-488b-8568-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF ANR / Rockchip Electronics Co. Ltd.
  UUID: 20b2732e-28e9-4b6b-968a-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF AGC / Rockchip Electronics Co. Ltd.
  UUID: aa8130e0-66fc-11e0-bad0-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF AES / Rockchip Electronics Co. Ltd.
  UUID: 3ad36ef7-2f2a-42cc-afa3-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
  apiVersion: 00020000
  flags: 00820203
BF NLP / Rockchip Electronics Co. Ltd.
  UUID: 53e4a6d1-4e6b-4421-afbc-0002a5d5c51b
  TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  BF De-Reverberation / Rockchip Electronics Co. Ltd.
    UUID: bd266323-f95b-4c4f-ab34-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  BF Wakeup / Rockchip Electronics Co. Ltd.
    UUID: 9ed2a703-5336-4a49-9bbf-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  BF Fast AEC / Rockchip Electronics Co. Ltd.
    UUID: b5bfc822-0b26-4230-adcb-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  AEC Array Reset / Rockchip Electronics Co. Ltd.
    UUID: 49cd17f2-819f-4acd-9541-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  AEC Delay / Rockchip Electronics Co. Ltd.
    UUID: 55fa4ede-4adb-45fe-80b9-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
  AEC Normal / Rockchip Electronics Co. Ltd.
    UUID: bb392ec0-8d4d-11e0-a896-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820203
[...]
```

<!-- source:cn p14 unit:74 -->

2) Vérifier la liaison au flux correspondant. Pendant l'enregistrement ou un appel vocal, inspecter les médias de dumpsys.audio_flinger. Exemple : appel vocal avec référence du logiciel Aloop.

<!-- source:cn p14 unit:75 -->

```text
<preprocess>
    <stream type="voice_communication">
        <apply effect="preproc_aec_normal"/>
        <apply effect="preproc_bf_fast_aec"/>
        <apply effect="preproc_bf_aes"/>
        <apply effect="preproc_bf_anr"/>
        <apply effect="preproc_bf_dereverb"/>
        <apply effect="preproc_rx_anr"/>
        <apply effect="preproc_ref_sw_alp_capture"/>
    </stream>
</preprocess>

<postprocess>
    <stream type="voice_call">
        <apply effect="preproc_ref_sw_alp_playback"/>
    </stream>
</postprocess>
```

<!-- source:cn p15 unit:76 -->

```text
# dumpsys media.audio_flinger
[...]
Output thread 0xb40000784395ba60, name AudioOut_D, tid 642, type 0 (MIXER):
  I/O handle: 13
  Standby: no
  [...]
  1 Effect Chains
    1 effects for session 249
        In buffer    Out buffer                           Active tracks:
        0x78439e0000   0x7843d34000 -> 0xb400007730317020   1
        Effect ID 75:
                [...]
                - UUID: d3cb7c9b-79a1-4a84-b26c-0002a5d5c51b
                [...]
                - name: Aloop Playback
                [...]
  [...]
[...]
Input thread 0xb40000784388dc60, name AudioIn_2E, tid 6501, type 3 (RECORD):
  I/O handle: 30
  Standby: no
  [...]
  1 Effect Chains
    7 effects for session 257
        In buffer    Out buffer         Active tracks:
        nullptr   nullptr   0
        Effect ID 139:
                [...]
                - UUID: bb392ec0-8d4d-11e0-a896-0002a5d5c51b
                [...]
                - name: AEC Normal
                [...]
        Effect ID 147:
                [...]
                - UUID: b5bfc822-0b26-4230-adcb-0002a5d5c51b
                [...]
                - name: BF Fast AEC
                [...]
        Effect ID 155:
                [...]
                - UUID: 3ad36ef7-2f2a-42cc-afa3-0002a5d5c51b
                [...]
                - name: BF AES
                [...]
        Effect ID 163:
                [...]
                - UUID: 20b2732e-28e9-4b6b-968a-0002a5d5c51b
                [...]
                - name: BF ANR
                [...]
        Effect ID 171:
                [...]
                - UUID: bd266323-f95b-4c4f-ab34-0002a5d5c51b
                [...]
                - name: BF De-Reverberation
                [...]
        Effect ID 179:
                [...]
                - UUID: 9b6b4c6f-9fba-453b-9f33-0002a5d5c51b
                [...]
                - name: RX ANR
                [...]
        Effect ID 187:
                [...]
                - UUID: 4f7f9f58-122b-4dc6-831d-0002a5d5c51b
                [...]
                - name: Aloop Capture
                [...]
  [...]
[...]
```

<!-- source:cn p16 unit:78 -->

## 3. Paramètres {#3-parameters}

<!-- source:cn p16 unit:79 -->

Les valeurs par défaut sont dans rkaudio_effect_preprocess.xml, stockées dans le matériel/puce/audio/préprocess/ dans le SDK et installées sur /vendor/etc/ sur l'appareil.

<!-- source:cn p16 unit:80 -->

### 3.1 Description des paramètres {#31-parameter-descriptions}

<!-- source:cn p16 unit:81 -->

Se référer à Rockchip_Developer_Guide_Microphone_Array_Tuning.pdf. Après intégration, les paramètres sont par défaut rkaudio_effect_preprocess.xml; les descriptions suivantes se réfèrent à ce document et à ce fichier XML.

<!-- source:cn p16 unit:82 -->

### 3.2 Configuration du paramètre {#32-parameter-configuration}

<!-- source:cn p16 unit:83 -->

#### 3.2.1 Paramètres du module AEC {#321-aec-module-parameters}

<!-- source:cn p16 unit:84 -->

| Attribut | Descriptif |
| --- | --- |
| <code>pos</code> | Position du canal de référence : 0 place les canaux de référence avant les données MIC ; 1 les place après. |
| <code>drop_ref_channel</code> | Nombre de canaux de référence non traités. |
| <code>delay_len</code> | Avec une estimation de retard désactivée, le point de retard par défaut matériel-référence; lorsque activé, le point de retard initial-estimation. |
| <code>look_ahead</code> | Longueur du tampon côté CMI. Configurer seulement lorsque l'acquisition de MIC est connue pour retarder la référence; sinon, laisser à 0. |
| <code>filter_len</code> | Longueur du filtre AEC linéaire. Les filtres plus longs estiment l'écho plus précisément mais convergent plus lentement et nécessitent plus de calcul. Valeurs typiques: 2/4/6/8. |
| <code>Array_list</code> | Commande de canaux audio; nécessite preproc_aec_array_reset. |

<!-- source:cn p16 unit:85 -->

Paramètres du sous-module d'estimation des retards (exige preproc_aec_delay).

<!-- source:cn p17 unit:86 -->

| Attribut | Descriptif |
| --- | --- |
| <code>max_frame</code> | Nombre maximal de cadres d'estimation; normalement 16. |
| <code>least_delay</code> | Nombre minimal de cadres d'estimation; utiliser 0 sauf si MaxFrame est particulièrement grand. |
| <code>jump_frame</code> | Les cadres initialement évanouis; normalement 12. |
| <code>delay_offset</code> | Décomposition dans les cadres empêchant un retard estimé excessif de faire des CMI retardent la référence; normalement 1. |
| <code>mic_amp_thr</code> | Seuil minimal d'énergie MIC; en dessous de ce seuil, l'estimation des retards n'est pas mise à jour. Normalement 50. |
| <code>ref_amp_thr</code> | Seuil minimal d'énergie de référence; en dessous de ce seuil, l'estimation des retards n'est pas mise à jour. Normalement 50. |
| <code>start_freq</code> | Fréquence de début pour l'estimation des retards. Sélectionnez la bande de parole principale et ajustez-vous aux résultats réels de capture; normalement 500. |
| <code>end_freq</code> | Fréquence de fin pour l'estimation des retards. Sélectionnez la bande de parole principale et ajustez-vous aux résultats réels de capture; normalement 4000. |
| <code>smooth_factor</code> | Facteur lissant, habituellement [0,95,1). Des valeurs plus élevées stabilisent les estimations des retards; des valeurs plus faibles sont mises à jour plus rapidement. Normalement 0,97/0.99. |

<!-- source:cn p17 unit:87 -->

#### 3.2.2 Paramètres du module BF {#322-bf-module-parameters}

<!-- source:cn p17 unit:88 -->

| Attribut | Descriptif |
| --- | --- |
| <code>ref_pos</code> | Position du canal de référence : 0 place les canaux de référence avant les données MIC ; 1 les place après. |
| <code>targ</code> | Direction de ramassage lorsque preproc_bf_fix est activé. |
| <code>drop_ref_channel</code> | Nombre de canaux de référence non traités. |

<!-- source:cn p17 unit:89 -->

1) Paramètres AES (exige preproc_bf_aes).

<!-- source:cn p18 unit:90 -->

| Attribut | Descriptif |
| --- | --- |
| <code>beta_up</code> | Taux de montée : des valeurs plus grandes renforcent la suppression non linéaire. Recommandé : 0,001-0,01. |
| <code>beta_down</code> | Taux d'automne : les valeurs plus élevées affaiblissent la suppression non linéaire. Recommandé : 0,001-0,01. |
| <code>beta_up_low</code> | Taux de montée en bande basse; comportement et plage comme beta_up. |
| <code>beta_down_low</code> | Taux de chute de bande basse; comportement et plage comme beta_down. |
| <code>low_freq</code> | Division de bande basse fréquence. |
| <code>high_freq</code> | Division bande haute fréquence. |
| <code>thd_flag</code> | 1 permet la suppression de la distorsion harmonique ; 0 la désactive. |
| <code>hard_flag</code> | 1 permet le mode dur, renforçant la suppression de l'écho mais potentiellement sursupprimant la parole. |
| <code>limit_ratio_0</code> | Rapport minimal écho-résidus dans chaque bande; recommandé [1,0f, 5,0f]. Les valeurs plus grandes renforcent l'annulation de l'écho. Les trois colonnes sont les bandes basses, moyennes et hautes divisées par low_freq et high_freq. |
| <code>limit_ratio_1</code> | Rapport d'élimination résiduelle-écho dans chaque bande; recommandé [1,0f, 3,0f]. Les valeurs plus grandes renforcent l'annulation. Les trois colonnes sont des bandes basses, moyennes et hautes divisées par low_freq et high_freq. |
| <code>thd_split_freq_0</code> | Bandes de suppression harmonique. Réglez une ligne entièrement à 0 si elle n'est pas utilisée. Chaque ligne est une bande : commencer dans la colonne 1, terminer dans la colonne 2; les deux gammes dépassent [0,1 % et 1 % du taux d'échantillonnage]. |
| <code>thd_split_freq_1</code> | Comme ci-dessus. |
| <code>thd_split_freq_2</code> | Comme ci-dessus. |
| <code>thd_split_freq_3</code> | Comme ci-dessus. |
| <code>thd_sup_degree_0</code> | Rapport de suppression harmonique pour les bandes ci-dessus. Une ligne de bande tout-zéro désactive sa ligne de rapport correspondante. Les colonnes précisent la suppression du fondamental pertinent lorsqu'il peut générer la 2e à la 11e harmonique dans la bande. Recommandé [0.001f,1.0f]; les valeurs plus grandes renforcent la suppression. |
| <code>thd_sup_degree_1</code> | Comme ci-dessus. |
| <code>thd_sup_degree_2</code> | Comme ci-dessus. |
| <code>thd_sup_degree_3</code> | Comme ci-dessus. |
| <code>hard_split_freq_0</code> | Les bandes à mode dur et la bande utilisée pour calculer le gain moyen. Les colonnes 1/2 sont de début/fin, toutes deux dans [0,1/2* taux d'échantillon]. Configurez au plus quatre bandes en mode dur; la dernière ligne définit la bande de gain moyen utilisée par HardThreshold ci-dessous. |
| <code>hard_split_freq_1</code> | Comme ci-dessus. |
| <code>hard_split_freq_2</code> | Comme ci-dessus. |
| <code>hard_split_freq_3</code> | Comme ci-dessus. |
| <code>hard_split_freq_4</code> | Comme ci-dessus. |
| <code>hard_threshold</code> | Seuils d'activation en mode dur: quatre seuils correspondent aux quatre bandes ci-dessus. Comparer le gain moyen avec le seuil; si le gain est inférieur, le mode Hard active pour cette bande. |

<!-- source:cn p19 unit:93 -->

2) Paramètres AGC (exige preproc_bf_agc).

<!-- source:cn p19 unit:94 -->

| Attribut | Descriptif |
| --- | --- |
| <code>attack_time</code> | Recommandé 20-600 ms. Temps d'attaque : temps nécessaire pour que l'AGC gagne à s'élever. |
| <code>release_time</code> | Recommandé 20-600 ms. Temps de sortie: temps nécessaire pour que l'AGC gagne à tomber. |
| <code>attenuate_time</code> |  |
| <code>max_gain</code> | Recommandé 0-50 dB. Gain maximal, aussi le gain linéaire-segment. |
| <code>max_peak</code> | Gamme 0 à -87 dB. L'énergie maximale de la parole après AGC. |
| <code>fRth0</code> | Gamme 0 à -87 dB. Seuil de la porte du bruit; la parole en dessous n'est pas amplifiée. |
| <code>fRth1</code> | Gamme 0 à -87 dB. Seuil d'énergie de fin d'expansion; la parole au-dessus reçoit max_gain. |
| <code>fRth2</code> | Gamme 0 à -87 dB. Seuil d'énergie de démarrage de la compression; au-dessus de lui, le gain de parole tombe progressivement à 0 dB. |
| <code>fRk0</code> | Délai d'expansion-segment. |
| <code>fRk1</code> | Pente de l'expansion-segment (paramètre inactif). |
| <code>fRk2</code> | Pente de l'expansion-segment (paramètre inactif). |
| <code>fLineGainDb</code> | Boost du segment linéaire dans dB (paramètre inactif). |
| <code>swSmL0</code> | Points de lissage du domaine temporel dans le segment d'expansion (paramètre inactif). |
| <code>swSmL1</code> | Points de lissage du domaine temporel dans le segment linéaire (paramètre inactif). |
| <code>swSmL2</code> | Points de lissage du domaine temporel dans le segment de compression (paramètre inactif). |

<!-- source:cn p19 unit:95 -->

3) Paramètres ANR (exige preproc_bf_anr).

<!-- source:cn p20 unit:96 -->

| Attribut | Descriptif |
| --- | --- |
| <code>noiseFactor</code> | Niveau d'estimation du bruit, normalement [0,5f,1,5f]; les valeurs plus élevées éliminent le bruit plus soigneusement. |
| <code>swU</code> | Tranche de temps de la période d'estimation du bruit, normalement [2,20]. Des valeurs plus élevées améliorent l'estimation du bruit stationnaire, mais la convergence lente pour le bruit brusque. Les valeurs inférieures convergent plus rapidement pour le bruit brusque mais risquent la sursuppression de la parole. |
| <code>psiMin</code> | Seuil de probabilité de présence de la parole, [0,0f,1,0f]; des valeurs plus grandes renforcent la suppression du bruit. |
| <code>psiMax</code> | Seuil de probabilité de présence de la parole, [0,0f,1,0f]; des valeurs plus grandes renforcent la suppression du bruit. |
| <code>fGmin</code> | Valeur minimale de suppression sonore, [0,0f,1,0f]; les valeurs plus petites renforcent la suppression. |
| <code>supFreq1</code> | Le point 1, [0,1** vitesse d'échantillonnage], qui supprime toujours le bruit à ce moment-là. |
| <code>supFreq2</code> | Le point 2, [0,5* vitesse d'échantillonnage], qui supprime toujours le bruit à ce moment-là, est un point de suppression du bruit à fréquence constante. |
| <code>supEnergy1</code> | Seuil d'énergie pour la suppression à fréquence constante, point 1, normalement 100000. Lorsque l'énergie de la bobine de fréquence dépasse celle-ci, l'estimation du bruit à fréquence constante est mise à jour. |
| <code>supEnergy2</code> | Seuil d'énergie pour la suppression à fréquence constante, point 1, normalement 100000. Lorsque l'énergie de la bobine de fréquence dépasse celle-ci, l'estimation du bruit à fréquence constante est mise à jour. |
| <code>interV</code> | Intervalle d'échantillonnage de la trame, normalement [2,20]. Les valeurs plus grandes rendent le bruit estimé plus stationnaire, semblable à swU. |
| <code>biasMin</code> | La compensation du bruit, normalement [1.0f, 2.0f] ; des valeurs plus grandes renforcent la suppression. |
| <code>updateFrm</code> | Longueur de convergence rapide, normalement 15 : convergence rapide au cours des 15 premières montures. |
| <code>nPreGammaThr</code> | Seuil de probabilité du bruit pur, normalement (3,0f,5,0f); des valeurs plus grandes renforcent la suppression. |
| <code>nPreZetaThr</code> | Seuil de probabilité du bruit pur, normalement (1,0f,3,0f); des valeurs plus grandes renforcent la suppression. |
| <code>sabsGammaThr0</code> | Seuil de probabilité d'absence de parole, normalement (0,5f,1,5f); des valeurs plus grandes renforcent la suppression. |
| <code>sabsGammaThr1</code> | Le seuil de probabilité d'absence de parole, normalement (2.f,4.0f); les valeurs plus grandes renforcent la suppression. |
| <code>infSmooth</code> | Coefficient de lissage du signal d'entrée, (0,0f,1,0f). |
| <code>probSmooth</code> | Coefficient de lissage de la probabilité de présence de la parole (0,0f,1,0f). |
| <code>compCoeff</code> | La compensation du bruit, normalement [1,0f, 2,0f], pour les bandes inférieures à l'estimation moyenne du bruit. Les valeurs plus grandes renforcent la suppression. |
| <code>prioriMin</code> | Les valeurs minimales de SNR a priori (0,0f, 0,5f); les valeurs plus élevées affaiblissent la suppression du bruit. |
| <code>postMax</code> | Maximum a postiori SNR; normalement 40. |
| <code>prioriRatio</code> | A priori, le coefficient de lissage SNR (0,0f,1,0f); des valeurs plus grandes renforcent la suppression du bruit. |
| <code>prioriRatioLow</code> | A priori, le coefficient de lissage SNR (0,0f,1,0f); des valeurs plus grandes renforcent la suppression du bruit. |
| <code>splitBand</code> | Indice de partage de bandes, [0,32]. Sous cet indice, lisser a priori SNR avec PrioriRatioLow; utiliser autrement PrioriRatio. |
| <code>prioriSmooth</code> | A priori, le coefficient de lissage SNR (0,0f,1,0f); des valeurs plus grandes renforcent la suppression du bruit. |
| <code>tranMode</code> | Mode bruit impulsif: 0 désactivé, 1 élimination basée sur la détection, 2 suppression basée sur l'estimation. |

<!-- source:cn p21 unit:99 -->

4) Paramètres de dégénérescence (exige preproc_bf_dereverb).

<!-- source:cn p21 unit:100 -->

| Attribut | Descriptif |
| --- | --- |
| <code>rlsLg</code> | Ordre du filtre RLS pour la déverbération du réveil. Dans les limites, les ordres plus élevés renforcent la déverbération et augmentent le calcul. Recommandé : 4. |
| <code>curveLg</code> | Commande de distribution-courbe pour déverbération d'appel. Des valeurs plus élevées renforcent la déréverbération mais augmentent le risque de sursursurpression. Recommandé : 10. |
| <code>delay</code> | Le délai de filtration RLS contrôle la quantité de réverbération précoce retenue. Recommandé : 2. |
| <code>forgetting</code> | Le facteur d'oubli de la SRS. Les valeurs plus petites renforcent la déréverbération mais augmentent le risque de sursursurpression. Recommandé : 0,98-0,999. |
| <code>t60</code> | Temps estimé de réverbération en secondes. Les valeurs plus grandes renforcent la déréverbération mais augmentent le risque de sursursurpression. Recommandé : 0,68 pour une faible réverbération, 1,5 pour une réverbération moyenne/élevée. |
| <code>coCoeff</code> | Ajustement de la cohérence mutuelle pour prévenir la sursuppression. Des valeurs plus petites renforcent l'effet. Recommandé : 2 pour une réverbération faible, 1 pour une réverbération moyenne/élevée. |

<!-- source:cn p21 unit:101 -->

5) Paramètres de bruit de confort (exige preproc_bf_cng).

<!-- source:cn p21 unit:102 -->

| Attribut | Descriptif |
| --- | --- |
| <code>fGain</code> | Recommandé 0-50 dB. Rapport d'amplitude du bruit de confort appliqué; par défaut 2. |
| <code>fMpy</code> | Recommandé 0-50 dB. Amplitude de génération aléatoire du bruit blanc; par défaut 5. |
| <code>fSmoothAlpha</code> | Plage 0,0f-1.0f. Lissage confort-bruit; par défaut 0,92. |
| <code>fSpeechGain</code> | Plage 0,0f-1.0f. Degré de simulation de la texture vocale dans le bruit de confort; par défaut 0,3. |

<!-- source:cn p21 unit:103 -->

6) Paramètres DTD (exige preproc_bf_dtd).

<!-- source:cn p21 unit:104 -->

| Attribut | Descriptif |
| --- | --- |
| <code>ksiThd_high</code> | Plafond de décision pour un ou deux discours; au-dessus, classer comme un seul discours. |
| <code>ksiThd_low</code> | Plancher de décision; sous celui-ci, on classe les discussions en une seule fois. |

<!-- source:cn p21 unit:105 -->

7) Paramètres de la DAO (exige preproc_bf_doa).

<!-- source:cn p22 unit:106 -->

| Attribut | Descriptif |
| --- | --- |
| <code>rad</code> |  |
| <code>start_freq</code> |  |
| <code>end_freq</code> |  |
| <code>lg_num</code> |  |
| <code>lg_pitch_num</code> |  |

<!-- source:cn p22 unit:107 -->

8) Paramètres EQ (exige preproc_bf_eq).

<!-- source:cn p22 unit:108 -->

| Attribut | Descriptif |
| --- | --- |
| <code>shwParaLen</code> | Nombre de coefficients de filtration. |
| <code>filter_bank_0</code> | Coefficients de filtration. |
| <code>filter_bank_1</code> | Coefficients de filtration. |
| <code>filter_bank_2</code> | Coefficients de filtration. |
| <code>filter_bank_3</code> | Coefficients de filtration. |
| <code>filter_bank_4</code> | Coefficients de filtration. |

<!-- source:cn p22 unit:109 -->

### 3.3 Réglage des paramètres {#33-parameter-tuning}

<!-- source:cn p22 unit:110 -->

Utilisez une compilation de débogage utilisateur et assurez-vous que le PC peut se connecter via ADB. Exécutez les deux commandes suivantes sur le PC.

<!-- source:cn p22 unit:111 -->

```text
adb root
adb remount
```

<!-- source:cn p22 unit:112 -->

#### 3.3.1 Paramètres de mise à jour {#331-update-parameters}

<!-- source:cn p22 unit:113 -->

Modifier rkaudio_effect_preprocess.xml et le pousser dans le répertoire de périphérique correspondant.

<!-- source:cn p22 unit:114 -->

```text
adb push rkaudio_effect_preprocess.xml /vendor/etc/
```

<!-- source:cn p22 unit:115 -->

#### 3.3.2 Analyser la sortie {#332-analyze-output}

<!-- source:cn p22 unit:116 -->

Recommencer l'enregistrement pour vérifier les résultats, ou redémarrer l'appel vocal pour vérifier la sortie lointaine. Vous pouvez aussi décharger les entrées/sorties et analyser leurs flux de données directement.

<!-- source:cn p22 unit:117 -->

```text
setenforce 0
setprop vendor.audio.preproc.debug 1
```

<!-- source:cn p22 unit:118 -->

Exportez ensuite les deux fichiers suivants et analysez-les avec Audacity ou un autre outil PC.

<!-- source:cn p23 unit:119 -->

```text
/data/misc/audioserver/preproc_input_xxxhz_xxxch.pcm
/data/misc/audioserver/preproc_output_xxxhz_xxxch.pcm
```

<!-- source:cn p23 unit:120 -->

xxxhz indique la fréquence d'échantillonnage et le nombre de canaux xxxch. Dans Audacity, sélectionnez Fichier, Importer, Données brutes, puis définissez le taux d'échantillonnage et le nombre de canaux. Une fois les résultats atteints, mettre à jour rkaudio_effect_preprocess.xml dans matériel/puce/audio/préprocess/.

<!-- source:cn p23 unit:121 -->

## 4. Q&A {#4-qa}

<!-- source:cn p23 unit:122 -->

### 4.1 Après l'ajout de DLP, l'enregistrement avec le nombre de canaux de référence MIC + spécifié échoue avec une erreur de paramètre invalide {#41-after-adding-dlp-recording-with-the-specified-mic--reference-channel-count-fails-with-an-invalid-parameter-error}

<!-- source:cn p23 unit:123 -->

Exemple : 2 canaux MIC et 2 canaux de référence.

<!-- source:cn p23 unit:124 -->

```text
# tinycap /sdcard/mic.wav -D xxx -c 4 -r 48000
Unable to open PCM device (cannot set hw params: Invalid argument)
Captured 0 frames
```

<!-- source:cn p23 unit:125 -->

xxx est l'indice correspondant de la carte son affiché par le chat /proc/asound/cards.

<!-- source:cn p23 unit:126 -->

#### 4.1.1 Vérifier la configuration de l'itinéraire {#411-check-route-configuration}

<!-- source:cn p23 unit:127 -->

(1) Vérifiez si l'itinéraire peut être défini.

<!-- source:cn p23 unit:128 -->

```text
# tinymix -D xxx "Software Digital Loopback Mode" "4CH: 2 Mics + 2 Loopbacks"
```

<!-- source:cn p23 unit:129 -->

Si une erreur survient, cochez ces trois points :

<!-- source:cn p23 unit:130 -->

```text
Invalid mixer control: Software Digital Loopback Mode
```

<!-- source:cn p23 unit:131 -->

Vérifiez si le noyau actuel inclut le support DLP; sinon mettre à jour le SDK ou appliquer le patch.

<!-- source:cn p23 unit:132 -->

```text
# grep rockchip,digital-loopback -r ./sound/soc/rockchip/
./sound/soc/rockchip/rockchip_sai.c:    if (device_property_read_bool(&pdev->dev,
"rockchip,digital-loopback"))
./sound/soc/rockchip/rockchip_i2s.c:    if (device_property_read_bool(&pdev->dev,
"rockchip,digital-loopback"))
./sound/soc/rockchip/rockchip_i2s_tdm.c:        if
(device_property_read_bool(dev, "rockchip,digital-loopback")) {
```

<!-- source:cn p23 unit:133 -->

Vérifiez si DLP est activé dans le noyau.

<!-- source:cn p23 unit:134 -->

```text
CONFIG_SND_SOC_ROCKCHIP_DLP_PCM
```

<!-- source:cn p23 unit:135 -->

Activer DLP sur le cpu dai correspondant dans dts.

<!-- source:cn p23 unit:136 -->

```text
&i2s {
        rockchip,digital-loopback;
};
```

<!-- source:cn p24 unit:137 -->

cpu dai peut être i2s0_8ch, i2s1_8ch, i2s2_2ch, i2s3_2ch, sai0, sai1, etc. (2) Vérifier si l'itinéraire a pris effet.

<!-- source:cn p24 unit:138 -->

```text
# tinymix -D xxx
...
13      ENUM    1       Software Digital Loopback Mode           4CH: 2 Mics + 2
Loopbacks
...
```

<!-- source:cn p24 unit:139 -->

#### 4.1.2 Vérifier la carte son {#412-check-the-sound-card}

<!-- source:cn p24 unit:140 -->

Vérifiez si le pilote dai lié en dts déclare la prise en charge de la capture 4 canaux.

<!-- source:cn p24 unit:141 -->

```text
// ...
demo_sound: demo-sound {
    compatible = "simple-audio-card";
    // ...
    simple-audio-card,codec {
        sound-dai = <&demo>;
    };
    // ...
};

// ...
// 或者
demo_sound: demo-sound {
    compatible = "rockchip,multicodecs-card";
    // ...
    rockchip,codec = <&demo>;
    // ...
};
```

<!-- source:cn p24 unit:142 -->

```text
struct snd_soc_dai_driver demo_dai = {
    // 没有 capture, 或者 channels_max 小于 4 channel, 则说明不支持
    .capture = {
        .channels_min = 1,
        .channels_max = 2,
    },
    // ...
};
```

<!-- source:cn p24 unit:143 -->

Sinon, utilisez "rockchip,multicodecs-card" et liez également un codec virtuel auxiliaire.

<!-- source:cn p24 unit:144 -->

```text
// 修改前 (例1)
#if 0
demo_sound: demo-sound {
    status = "okay";
    compatible = "simple-audio-card";
    simple-audio-card,format = "i2s";
    simple-audio-card,name = "rockchip,demo-codec";
    simple-audio-card,mclk-fs = <256>;
    simple-audio-card,cpu {
        sound-dai = <&i2s>;
    };
    simple-audio-card,codec {
        sound-dai = <&demo>;
    };
};
#endif

// 修改前 (例2)
#if 0
demo_sound: demo-sound {
    status = "okay";
    compatible = "rockchip,multicodecs-card";
    rockchip,format = "i2s";
    rockchip,card-name = "rockchip,demo-codec";
    rockchip,mclk-fs = <256>;
    rockchip,cpu = <&i2s>;
    rockchip,codec = <&demo>;
};
#endif
```

<!-- source:cn p25 unit:146 -->

```text
// 修改后
// 声明虚拟 codec 节点
demo_aux: demo-aux {
    status = "okay";
    compatible = "rockchip,dummy-codec";
    sound-name-prefix = "demo-aux";
    #sound-dai-cells = <0>;
};

// 使用 "rockchip,multicodecs-card" 绑定 codec 和虚拟 codec
demo_sound: demo-sound {
    status = "okay";
    compatible = "rockchip,multicodecs-card";
    rockchip,format = "i2s";
    rockchip,card-name = "rockchip,demo-codec";
    rockchip,mclk-fs = <256>;
    rockchip,cpu = <&i2s>;
    rockchip,codec = <&demo &demo_aux>;
};
```

{% endraw %}
