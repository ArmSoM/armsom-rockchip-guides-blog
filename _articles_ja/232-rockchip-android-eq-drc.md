---
title: Rockchip Android EQ/DRC 開発者ガイド
description: Rockchip Android EQ/DRC 開発者ガイド — V1.1.0
excerpt: Rockchip Android EQ/DRC 開発者ガイド
translation_key: 232-rockchip-android-eq-drc
slug: 232-rockchip-android-eq-drc
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
- オーディオ
- EQ
- DRC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android EQ/DRC 開発者ガイド

中国のRK-KF-YF-774 V1.1.0のソースからの完全な技術的なテキスト、ビルド、有効化および変数をカバーします。 ソーススコープは、現在の互換性テストの要求ではなく、すべてのチップ/オールカーネルバージョンです。 中国語のソースのみが存在します。このドキュメントには英語の元の数字やビットマップのイラストはありません。 すべてのコード、構成、ログは編集可能で、ソースコメントは保持されます。 法的・連絡、聴衆、リビジョン、コンテンツの複製等は省略されます。 コマンドやオーディオ/ハードウェアのテストは行いません。

編集/セキュリティノート: UUID ラップ、ページ分割 Java の例とラップコメントは復元されます。 ソースは「2つのコマンド」と書かれていますが、3つリストは保持されます。 元のイコライザー/mEqualizer 変数、channnel のスペルとプリセットリストが保存されます。 認証されたユーザーデバッグデバイスでのみ、adb root、remount、setenforce 0 を使用します。 パラメータをバックアップし、テスト後に SELinux の実行を復元し、デバッグ設定を直接生産に運びません。

<!-- source:cn p2 unit:0 -->

## 1. . ビルド {#1-build}

<!-- source:cn p2 unit:1 -->

### 1.1 プロジェクトBoardConfig.mkの検索 {#11-locate-the-projects-boardconfigmk}

<!-- source:cn p2 unit:2 -->

BoardConfig.mkの位置は、チップとランチで選択した製品によって異なります。

<!-- source:cn p3 unit:3 -->

例: チップ rk3588、製品 rk3588_u。

<!-- source:cn p3 unit:4 -->

```text
# echo $TARGET_PRODUCT
# rk3588_u
```

<!-- source:cn p3 unit:5 -->

BoardConfig.mkはdevice/rockchip/rk3588/rk3588_u/BoardConfig.mkです。

<!-- source:cn p3 unit:6 -->

### 1.2 ビルドスイッチの追加 {#12-add-the-build-switch}

<!-- source:cn p3 unit:7 -->

プロジェクトのBoardConfig.mkに次のスイッチを追加して、ハードウェア/ロックチップ/オーディオ/電子回路が構築されます。

<!-- source:cn p3 unit:8 -->

```text
BOARD_USE_AUDIO_EQDRC := true
```

<!-- source:cn p3 unit:9 -->

## 2. . 有効活用 {#2-enable}

<!-- source:cn p3 unit:10 -->

### 2.1 効果を宣言する {#21-declare-the-effect}

<!-- source:cn p3 unit:11 -->

frameworks/av/media/libeffects/data/audio_effects.xmlのEQ/DRCを宣言します。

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

### 2.2 効果を有効にします {#22-enable-the-effect}

<!-- source:cn p3 unit:14 -->

効果の目的の範囲に応じてバインディング方法を選択します。

<!-- source:cn p3 unit:15 -->

#### 2.2.1 動的結合 {#221-dynamic-binding}

<!-- source:cn p3 unit:16 -->

メディアプレイヤーやAudioTrackを作成するときに、EQ/DRCを動的に結合します。 これにより、個々のオーディオストリームに影響します。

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

#### 2.2.2 ストリーム HAL 結合 {#222-stream-hal-binding}

<!-- source:cn p3 unit:19 -->

audio_effects.xml のストリームタイプを指定することで結合します。 これにより、音楽出力ストリームなどのオーディオストリームが世界中で影響されます。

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

複数の出力ストリームタイプもバインドできます。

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

出力ストリームタイプは次の通りです。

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

### 2.3 検証 {#23-verification}

<!-- source:cn p4 unit:26 -->

#### 2.3.1 効果登録の確認 {#231-check-effect-registration}

<!-- source:cn p4 unit:27 -->

宣言されたエフェクトが、dumpsys media.audio_flinger を使って AudioFlinger に登録されているかどうかを確認してください。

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

#### 2.3.2 効果の結合をチェックする {#232-check-effect-binding}

<!-- source:cn p5 unit:30 -->

正しい出力ストリームに必須の効果がバインドされているかどうかを確認してください。 Androidアプリで音声を再生し、dumpsys media.audio_flingerを検査します。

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

## 3. . パラメーター {#3-parameters}

<!-- source:cn p5 unit:33 -->

### 3.1 パラメータファイルとディレクトリ {#31-parameter-files-and-directories}

<!-- source:cn p5 unit:34 -->

#### 3.1.1 パラメータファイル {#311-parameter-files}

<!-- source:cn p5 unit:35 -->

デフォルトパラメータは、次の2つのバイナリファイルに保存されます。

<!-- source:cn p5 unit:36 -->

```text
rkaudio_effect_eqdrc_44100hz_2ch.bin
rkaudio_effect_eqdrc_48000hz_2ch.bin
```

<!-- source:cn p5 unit:37 -->

その他のプリセットパラメータファイルもサポートされています。

<!-- source:cn p6 unit:38 -->

```text
rkaudio_effect_eqdrc_48000hz_2ch_classroom.bin
rkaudio_effect_eqdrc_48000hz_2ch_meeting.bin
rkaudio_effect_eqdrc_48000hz_2ch_standard.bin
```

<!-- source:cn p6 unit:39 -->

#### 3.1.2 パラメーターディレクトリ {#312-parameter-directories}

<!-- source:cn p6 unit:40 -->

SDK は、ハードウェア/ロックチップ/オーディオ/eqdrc/configs/ にデフォルトで保存し、/vendor/etc/ にインストールします。 ユーザデバッグビルドでは、PC ツールは /vendor/etc/ にファイルをプッシュします。 デフォルト設定(プリセット0)を使用すると、そのパラメータは /data/vendor/audio/ に保存されます。 EQ/DRC が作成されると、そのディレクトリからパラメータをロードします。 absent なら、デフォルトディレクトリを読み込みます。

<!-- source:cn p6 unit:41 -->

### 3.2 パラメーターの説明 {#32-parameter-descriptions}

<!-- source:cn p6 unit:42 -->

Rockchip_Developer_Audio_Effect_Tool.pdf を参照してください。

<!-- source:cn p6 unit:43 -->

### 3.3 パラメータ調整 {#33-parameter-tuning}

<!-- source:cn p6 unit:44 -->

アプリベースとPCツールチューニングの2つのメソッドがサポートされています。 必要に応じて選択してください。

<!-- source:cn p6 unit:45 -->

#### 3.3.1 カスタムアプリで調整 {#331-tuning-with-a-custom-app}

<!-- source:cn p6 unit:46 -->

EQ/DRC が audio_effects.xml にバインドされている場合、そのインスタンスは効果処理を実行します。 アプリから追加の EQ/DRC 結合が、パラメータ調整チャネルとして機能します。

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

対応するandroid.media.audiofx.RockchipEqualizer.Settings API を呼び出します。 以下は EQ パラメータを設定します。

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

プリセットを直接ロードすることもできます。 明示的な選択がなければ、「カスタム」が使用されます。プリセットのみで、上記のパラメータの変更が許可されます。

<!-- source:cn p7 unit:52 -->

```text
mEqualizer.usePreset(0); // 使用 "custom" 预设
mEqualizer.usePreset(1); // 使用 "standard" 预设
mEqualizer.usePreset(2); // 使用 "meeting" 预设
mEqualizer.usePreset(3); // 使用 "classical" 预设
mEqualizer.usePreset(4); // 使用 "classroom" 预设
```

<!-- source:cn p7 unit:53 -->

#### 3.3.2 PCツールで調整 {#332-tuning-with-the-pc-tool}

<!-- source:cn p7 unit:54 -->

PC-tool チューニングは、PCからデバイスへユーザーデバッグビルドとアdb 接続が必要です。

<!-- source:cn p7 unit:55 -->

1) 工具の位置。 パソコンツールは、SDKのRKTools/windows/AudioEffect_Tool.rarでは通常どおりです。

<!-- source:cn p7 unit:56 -->

2) 追加ツール関数。 ロードは、任意のディレクトリからパラメータを読み込む。 現在のパラメータを任意のディレクトリに保存します。 プッシュは、デバイス上の/vendor/etc/の保存パラメータにadbプッシュを使用します。 プルは、選択したディレクトリにデバイスの現在のパラメータを保存するためにadbプルを使用します。 詳細はRockchip_Developer_Audio_Effect_Tool.pdfをご覧ください。

<!-- source:cn p7 unit:57 -->

Note: プッシュ/プルは、x/y がツールのサンプルレート/チャンネル数である rkaudio_effect_eqdrc_xhz_ych.bin のファイル名を使用します。

<!-- source:cn p7 unit:58 -->

3) 調整手順。 チューニングする前に、PC上で以下の2つのコマンドを実行します。

<!-- source:cn p7 unit:59 -->

```text
adb root
adb remount
adb shell setenforce 0
```

<!-- source:cn p8 unit:60 -->

AudioEffect_tool.exe を開きます。 サンプルレートは、ハードウェア/ロックチップ/オーディオ/ tinyalsa_hal/の既存のpcm_configレートに一致しなければなりません。

<!-- source:cn p8 unit:61 -->

```text
static struct pcm_config pcm_config = {
    // ...
    .rate = 48000,
    // ...
};
```

<!-- source:cn p8 unit:62 -->

NumChan は、ハードウェア/ロックチップ/オーディオ/ tinyalsa_hal/ の既存の pcm_config チャネルに一致しなければなりません。

<!-- source:cn p8 unit:63 -->

```text
static struct pcm_config pcm_config = {
    .channels = 2,
    // ...
};
```

<!-- source:cn p8 unit:64 -->

任意にプルをクリックして現在のデバイスパラメータを保存します。 読み込みをクリックし、パラメータディレクトリを選択します。 Androidアプリでオーディオを再生し、パラメータを調整し、デバイスを更新するためにプッシュをクリックします。 デバイス上で、logcat はパラメーター・リロード・ログを表示します。

<!-- source:cn p8 unit:65 -->

```text
# logcat | grep eqdrc
06-19 07:33:12.286   714  2068 D eqdrc   : eqdrc_fx_process : reload profile
from tuner
```

<!-- source:cn p8 unit:66 -->

APなどの音声テスト機器を聴いたり、使用したりすることで結果をチェック。 結果が満足している場合は、SDK のハードウェア/ロックチップ/オーディオ/eqdrc/configs のパラメーターを保存します。 それ以外の場合は、チューニングを繰り返します。

{% endraw %}
