---
title: Guide du développeur de Rockchip Android EQ/DRC
description: Rockchip Android EQ/DRC Developer Guide — V1.1.0
excerpt: Guide du développeur de Rockchip Android EQ/DRC
translation_key: 232-rockchip-android-eq-drc
slug: 232-rockchip-android-eq-drc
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
- EQ
- DRC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur de Rockchip Android EQ/DRC

Texte technique complet de la source chinoise RK-KF-YF-774 V1.1.0, couvrant la construction, l'activation et les paramètres. La portée source est toutes les versions de puces/cerneaux, et non une revendication de test de compatibilité actuel. Seule une source chinoise existe; il n'y a pas de chiffres originaux en anglais ni d'illustrations bitmap dans ce document. Tous les codes, configurations et journaux sont modifiables, les commentaires sources étant conservés. Le contenu juridique/de contact, le public, la révision et le duplicata sont omis. Aucune commande ni aucun test audio/hardware n'ont été effectués.

Notes d'édition/de sécurité : UUID wraps, l'exemple Java de page-split et les commentaires enveloppés sont restaurés. La source dit -deux commandes, mais énumère trois; les trois sont conservés. Les variables d'égalisation/mEqualizer originales, l'orthographe du channnel et les listes prédéfinies sont conservées. Utilisez adb root, remount et setenforce 0 uniquement sur les périphériques userdebug autorisés; sauvegardez les paramètres, restaurez l'application de SELinux après les tests et ne transportez pas les paramètres de débogage directement dans la production.

<!-- source:cn p2 unit:0 -->

## 1. Construire {#1-build}

<!-- source:cn p2 unit:1 -->

### 1.1 Localiser le BoardConfig.mk du projet {#11-locate-the-projects-boardconfigmk}

<!-- source:cn p2 unit:2 -->

L'emplacement BoardConfig.mk dépend de la puce et du produit sélectionné avec le déjeuner.

<!-- source:cn p3 unit:3 -->

Exemple : puce rk3588, produit rk3588_u.

<!-- source:cn p3 unit:4 -->

```text
# echo $TARGET_PRODUCT
# rk3588_u
```

<!-- source:cn p3 unit:5 -->

Ensuite, BoardConfig.mk est à device/rockchip/rk3588/rk3588_u/BoardConfig.mk.

<!-- source:cn p3 unit:6 -->

### 1.2 Ajouter le commutateur de construction {#12-add-the-build-switch}

<!-- source:cn p3 unit:7 -->

Ajouter le commutateur suivant au BoardConfig.mk du projet afin que le matériel/rockchip/audio/eqdrc soit construit.

<!-- source:cn p3 unit:8 -->

```text
BOARD_USE_AUDIO_EQDRC := true
```

<!-- source:cn p3 unit:9 -->

## 2. Activer {#2-enable}

<!-- source:cn p3 unit:10 -->

### 2.1 Déclarer l'effet {#21-declare-the-effect}

<!-- source:cn p3 unit:11 -->

Déclarez EQ/DRC dans frameworks/av/media/libeffects/data/audio_effects.xml.

<!-- source:cn p3 unit:12 -->

```text
<libraries>
    <!-- 保留已有内容, 添加下面的配置项 -->
    <library name="rkeqdrc" path="librkeqdrc.so"/>
</libraries>
<effects>
    <!-- 保留已有内容, 添加下面的配置项 -->
    <effect name="eqdrc" library="rkeqdrc" uuid="79fe72b2-4182-44c1-b2ea-0002a5d5c51b"/>
</effects>
```

<!-- source:cn p3 unit:13 -->

### 2.2 Activer l'effet {#22-enable-the-effect}

<!-- source:cn p3 unit:14 -->

Choisissez la méthode de fixation en fonction de la portée souhaitée de l'effet.

<!-- source:cn p3 unit:15 -->

#### 2.2.1 Reliure dynamique {#221-dynamic-binding}

<!-- source:cn p3 unit:16 -->

Bind EQ/DRC dynamiquement lors de la création de MediaPlayer ou AudioTrack. Cela affecte le flux audio individuel.

<!-- source:cn p3 unit:17 -->

```text
import android.media.MediaPlayer;
import android.media.audiofx.RockchipEqualizer;

MediaPlayer mediaPlayer = new MediaPlayer();
RockchipEqualizer equalizer = new RockchipEqualizer(0,
mediaPlayer.getAudioSessionId());
equalizer.setEnabled(true);
```

<!-- source:cn p3 unit:18 -->

#### 2.2.2 Reliure HAL en flux {#222-stream-hal-binding}

<!-- source:cn p3 unit:19 -->

Reliure en spécifiant le type de flux dans audio_effects.xml. Cela affecte globalement les flux audio de ce type, par exemple les flux de sortie musicale.

<!-- source:cn p4 unit:20 -->

```text
<!-- 如果没有声明 postprocess, 则直接添加下面的配置, 忽略下面的注释 -->
<postprocess>
    <!-- 保留已有内容, 添加下面的配置项 -->
    <stream type="music">
        <apply effect="eqdrc"/>
    </stream>
</postprocess>
```

<!-- source:cn p4 unit:21 -->

Plusieurs types de flux de sortie peuvent également être liés.

<!-- source:cn p4 unit:22 -->

```text
<!-- 如果没有声明 postprocess, 则直接添加下面的配置, 忽略下面的注释 -->
<postprocess>
    <!-- 保留已有内容, 添加下面的配置项 -->
    <stream type="music">
        <apply effect="eqdrc"/>
    </stream>
    <stream type="voice_call">
        <apply effect="eqdrc"/>
    </stream>
</postprocess>
```

<!-- source:cn p4 unit:23 -->

Les types de flux de sortie suivants sont actuellement disponibles:

<!-- source:cn p4 unit:24 -->

```text
/** All output stream types which support effects.
 * This need to be kept in sync with the xsd streamOutputType.
 */
template <>
constexpr std::pair<audio_stream_type_t, const char*>
STREAM_NAME_MAP<audio_stream_type_t>[] = {
        {AUDIO_STREAM_VOICE_CALL, "voice_call"},
        {AUDIO_STREAM_SYSTEM, "system"},
        {AUDIO_STREAM_RING, "ring"},
        {AUDIO_STREAM_MUSIC, "music"},
        {AUDIO_STREAM_ALARM, "alarm"},
        {AUDIO_STREAM_NOTIFICATION, "notification"},
        {AUDIO_STREAM_BLUETOOTH_SCO, "bluetooth_sco"},
        {AUDIO_STREAM_ENFORCED_AUDIBLE, "enforced_audible"},
        {AUDIO_STREAM_DTMF, "dtmf"},
        {AUDIO_STREAM_TTS, "tts"},
        {AUDIO_STREAM_ASSISTANT, "assistant"},
};
```

<!-- source:cn p4 unit:25 -->

### 2.3 Vérification {#23-verification}

<!-- source:cn p4 unit:26 -->

#### 2.3.1 Enregistrement des effets de contrôle {#231-check-effect-registration}

<!-- source:cn p4 unit:27 -->

Vérifiez si l'effet déclaré est enregistré avec AudioFlinger en utilisant des supports de dumpsys.audio_flinger.

<!-- source:cn p5 unit:28 -->

```text
# dumpsys media.audio_flinger
[...]
Libraries loaded:
  path: /vendor/lib/soundfx/librkeqdrc.so
  EQ DRC / Rockchip Electronics Co. Ltd.
    UUID: 79fe72b2-4182-44c1-b2ea-0002a5d5c51b
    TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
    apiVersion: 00020000
    flags: 00820204
[...]
```

<!-- source:cn p5 unit:29 -->

#### 2.3.2 Reliure de l'effet de contrôle {#232-check-effect-binding}

<!-- source:cn p5 unit:30 -->

Vérifiez si l'effet requis est lié au flux de sortie correct. Lire l'audio dans une application Android et inspecter les médias de dumpsys.audio_flinger.

<!-- source:cn p5 unit:31 -->

```text
# dumpsys media.audio_flinger
[...]
Output thread 0xb40000784395ba60, name AudioOut_D, tid 642, type 0 (MIXER):
  I/O handle: 13
  Standby: no
  [...]
  1 Effect Chains
    1 effects for session 49
        [...]
        Effect ID 11:
                Session State Registered Enabled Suspended:
                00049   003   y          y       n
                Descriptor:
                - UUID: 79fe72b2-4182-44c1-b2ea-0002a5d5c51b
                - TYPE: 34805d32-2e6d-4d1e-9296-0002a5d5c51b
                - apiVersion: 00000000
                [...]
                - name: EQ DRC
                - implementor: Rockchip Electronics Co. Ltd.
                [...]
        Effect ID 11 HAL dump:
  [...]
[...]
```

<!-- source:cn p5 unit:32 -->

## 3. Paramètres {#3-parameters}

<!-- source:cn p5 unit:33 -->

### 3.1 Fichiers et répertoires de paramètres {#31-parameter-files-and-directories}

<!-- source:cn p5 unit:34 -->

#### 3.1.1 Fichiers de paramètres {#311-parameter-files}

<!-- source:cn p5 unit:35 -->

Les paramètres par défaut sont stockés dans les deux fichiers binaires suivants.

<!-- source:cn p5 unit:36 -->

```text
rkaudio_effect_eqdrc_44100hz_2ch.bin
rkaudio_effect_eqdrc_48000hz_2ch.bin
```

<!-- source:cn p5 unit:37 -->

D'autres fichiers de paramètres prédéfinis sont également pris en charge.

<!-- source:cn p6 unit:38 -->

```text
rkaudio_effect_eqdrc_48000hz_2ch_classroom.bin
rkaudio_effect_eqdrc_48000hz_2ch_meeting.bin
rkaudio_effect_eqdrc_48000hz_2ch_standard.bin
```

<!-- source:cn p6 unit:39 -->

#### 3.1.2 Répertoires de paramètres {#312-parameter-directories}

<!-- source:cn p6 unit:40 -->

Le SDK stocke par défaut dans hardware/rockchip/audio/eqdrc/configs/ et les installe dans /vendor/etc/. Sur userdebug builds, l'outil PC pousse les fichiers vers /vendor/etc/. Lorsqu'une application utilise la configuration par défaut (préréglage 0), ses paramètres sont enregistrés dans /data/vendor/audio/. Lorsque EQ/DRC est créé, il charge d'abord les paramètres de ce répertoire; s'il est absent, il charge le répertoire par défaut.

<!-- source:cn p6 unit:41 -->

### 3.2 Description des paramètres {#32-parameter-descriptions}

<!-- source:cn p6 unit:42 -->

Voir Rockchip_Developer_Audio_Effect_Tool.pdf.

<!-- source:cn p6 unit:43 -->

### 3.3 Réglage des paramètres {#33-parameter-tuning}

<!-- source:cn p6 unit:44 -->

Deux méthodes sont prises en charge : l'application et l'accordage PC-tool. Choisissez au besoin.

<!-- source:cn p6 unit:45 -->

#### 3.3.1 Tuning avec une application personnalisée {#331-tuning-with-a-custom-app}

<!-- source:cn p6 unit:46 -->

Si EQ/DRC est lié dans audio_effects.xml, cette instance effectue le traitement d'effet. Une liaison EQ/DRC supplémentaire de l'application agit alors comme canal d'ajustement des paramètres.

<!-- source:cn p6 unit:47 -->

```text
import android.media.MediaPlayer;
import android.media.audiofx.RockchipEqualizer;

MediaPlayer mediaPlayer = new MediaPlayer();
// 绑定
RockchipEqualizer equalizer = new RockchipEqualizer(0,
mediaPlayer.getAudioSessionId());
// 使能
equalizer.setEnabled(true);
```

<!-- source:cn p6 unit:48 -->

Appelez l'android.media.audiofx.RockchipEqualizer.Settings APIs. L'exemple suivant définit les paramètres de l'EQ.

<!-- source:cn p6 unit:49 -->

```text
// 获取所有配置
RockchipEqualizer.Settings settings = equalizer.getProperties();
// 使能 EQ10
settings.setEq10Enabled(1);

// 获取当前 EQ, 总共 2 channnel 的 EQ
Collection<RockchipEqualizer.Settings.Eq> eqs = settings.getEqs();
// 创建 EQ 迭代器
Iterator<RockchipEqualizer.Settings.Eq> eqsIterator = eqs.iterator();
// 遍历所有 channel 的 EQ
while (eqsIterator.hasNext()) {
    RockchipEqualizer.Settings.Eq eq = eqsIterator.next();
    Log.d(TAG, "eq: " + eq.toString());

    // 获取当前 channel 的 EQ 的所有 band 配置
    Collection<RockchipEqualizer.Settings.Eq.EqBand> eqBands = eq.getBands();
    // 创建 band 迭代器
    Iterator<RockchipEqualizer.Settings.Eq.EqBand> eqBandsIterator =
eqBands.iterator();
    // 遍历当前 channel 的 EQ 的所有 band 配置
    while (eqBandsIterator.hasNext()) {
        RockchipEqualizer.Settings.Eq.EqBand eqBand = eqBandsIterator.next();
        Log.d(TAG, "band: " + eqBand.toString());
        // 设置 band 参数, 具体可以看对应的 set API
        // eqBand.setBoost(0); 滤波器中心频率增益，单位 dB
        // eqBand.setFilter(0); 0 表示 Parametric，1 表示 LowShelf，2 表示 HighShelf，3 表示 GeneralLP，4 表示 GeneralHP
        // eqBand.setFc(0); 滤波器的中心频率，单位 Hz
        // eqBand.setQ(0); filter 为 Parametric 时，Q 为品质因数，范围为[0.01, 16]； filter 为 LowShelf/HighShelf时，Q 为Slope，范围为[0.01, 2]
        // eqBand.setEnabled(0); 是否启用该滤波器，1 表示启用，0 表示bypass
    }
}

// 更新配置
equalizer.setProperties(settings);
```

<!-- source:cn p7 unit:51 -->

Vous pouvez également charger un préréglage directement. Sans sélection explicite, "custom" est utilisé ; seul ce préréglage permet les modifications de paramètres ci-dessus.

<!-- source:cn p7 unit:52 -->

```text
mEqualizer.usePreset(0); // 使用 "custom" 预设
mEqualizer.usePreset(1); // 使用 "standard" 预设
mEqualizer.usePreset(2); // 使用 "meeting" 预设
mEqualizer.usePreset(3); // 使用 "classical" 预设
mEqualizer.usePreset(4); // 使用 "classroom" 预设
```

<!-- source:cn p7 unit:53 -->

#### 3.3.2 Tuning avec l'outil PC {#332-tuning-with-the-pc-tool}

<!-- source:cn p7 unit:54 -->

Le réglage de l'outil PC nécessite une compilation de l'utilisateur et une connexion adb du PC au périphérique.

<!-- source:cn p7 unit:55 -->

1) Emplacement de l'outil. L'outil PC est normalement dans RKTools/windows/AudioEffect_Tool.rar dans le SDK.

<!-- source:cn p7 unit:56 -->

2) Fonctions d'outils supplémentaires. charge les paramètres de n'importe quel répertoire; sauvegarde des paramètres courants dans n'importe quel répertoire; push utilise adb push pour stocker les paramètres dans /vendor/etc/ sur l'appareil; pull utilise adb pull pour enregistrer les paramètres actuels de l'appareil dans le répertoire sélectionné. Voir Rockchip_Developer_Audio_Effect_Tool.pdf pour plus de détails.

<!-- source:cn p7 unit:57 -->

Remarque : push/pull utilisent les noms de fichiers rkaudio_effect_eqdrc_xhz_ych.bin, où x/y sont le nombre de taux d'échantillonnage/canal de l'outil.

<!-- source:cn p7 unit:58 -->

3) Procédure d'écoute. Avant de mettre au point, exécutez les deux commandes suivantes sur le PC.

<!-- source:cn p7 unit:59 -->

```text
adb root
adb remount
adb shell setenforce 0
```

<!-- source:cn p8 unit:60 -->

Ouvrez AudioEffect_tool.exe. SampleRate doit correspondre au taux de pcm_config existant dans le matériel/puce/audio/tinyalsa_hal/.

<!-- source:cn p8 unit:61 -->

```text
static struct pcm_config pcm_config = {
    // ...
    .rate = 48000,
    // ...
};
```

<!-- source:cn p8 unit:62 -->

NumChan doit correspondre aux canaux pcm_config existants dans le matériel/puce/audio/tinyalsa_hal/.

<!-- source:cn p8 unit:63 -->

```text
static struct pcm_config pcm_config = {
    .channels = 2,
    // ...
};
```

<!-- source:cn p8 unit:64 -->

Cliquez en option sur Tirer pour enregistrer les paramètres actuels de l'appareil. Cliquez sur charger et sélectionnez le répertoire des paramètres. Jouer l'audio dans une application Android, ajuster les paramètres et cliquer sur pousser pour mettre à jour l'appareil. Sur l'appareil, logcat affiche le journal de chargement des paramètres.

<!-- source:cn p8 unit:65 -->

```text
# logcat | grep eqdrc
06-19 07:33:12.286   714  2068 D eqdrc   : eqdrc_fx_process : reload profile
from tuner
```

<!-- source:cn p8 unit:66 -->

Vérifiez les résultats en écoutant ou en utilisant des appareils de test audio tels que AP. Si les résultats sont satisfaisants, cliquez sur Enregistrer pour stocker les paramètres dans le SDK; sinon répéter le réglage.

{% endraw %}
