---
title: Rockchipアンドロイド3Aモジュール開発者ガイド
description: Rockchip Android 3Aモジュール開発者ガイド — V1.0.0
excerpt: Rockchipアンドロイド3Aモジュール開発者ガイド
translation_key: 231-rockchip-android-3a-module
slug: 231-rockchip-android-3a-module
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
- AEC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipアンドロイド3Aモジュール開発者ガイド

中国語RK-KF-YF-793 V1.0.0の完全4チャプター技術版:ビルド、有効化、パラメータ、トラブルシューティング。 アプリケーションのアプリケータは、すべてのチップ/オールカーネルのバージョンを言う。これは、現在の互換性の約束ではなく、歴史あるソーススコープである。 中国語の元帳のみが、英語の元図はありません。 Monospaced オーディオパス図は、元の中国語-PDF図の作物を伴う編集可能なコードのままです。これらはローカライズされたアートワークであると主張されていません。 法的、聴衆、内容の修正および重複の材料は、技術的なパラメーターではなく、省略されます。 コマンド、録音、ハードウェアテストは行いません。

編集ノート:ページ分割コード/テーブルが結合され、UUIDs内のPDFラインラップが修復され、4.1ヘディングの最終文字が復元されます。 ソースは、attenuate_timeとすべての5 DOAの説明空白のままです。 supEnergy2は「ポイント1」と述べています。 fRk1/fRk2は、拡張のスロープと非アクティブと言います。 HardThreshold/PrioriRatioケーシングは、アルゴリズムのセマティクスではなく保持されます。 コードコメント、UUID、パラメータ名、ログ、ソースの楕円が保存されます。 セキュリティ: adb root/remount および setenforce 0 は、正規のデバッグデバイスのみです。後者は SELinux の執行を無効化し、テスト後のポリシーを復元します。 オーディオダンプには、プライベート録画が含まれている場合があります。アクセス制限と削除は不要です。

<!-- source:cn p2 unit:0 -->

## 1. . ビルド {#1-build}

<!-- source:cn p3 unit:1 -->

### 1.1 プロジェクトBoardConfig.mkの検索 {#11-locate-the-projects-boardconfigmk}

<!-- source:cn p3 unit:2 -->

BoardConfig.mkの位置は、チップとランチで選択した製品によって異なります。 例: チップ rk3588、製品 rk3588_u。

<!-- source:cn p3 unit:3 -->

```text
# echo $TARGET_PRODUCT
# rk3588_u
```

<!-- source:cn p3 unit:4 -->

BoardConfig.mkはdevice/rockchip/rk3588/rk3588_u/BoardConfig.mkです。

<!-- source:cn p3 unit:5 -->

### 1.2 ビルドスイッチの追加 {#12-add-the-build-switch}

<!-- source:cn p3 unit:6 -->

プロジェクトのBoardConfig.mkに次のスイッチを追加して、ハードウェア/ロックチップ/オーディオ/プリプロセスが構築されます。

<!-- source:cn p3 unit:7 -->

```text
BOARD_USE_AUDIO_PREPROCESS := true
```

<!-- source:cn p3 unit:8 -->

## 2. . 有効活用 {#2-enable}

<!-- source:cn p3 unit:9 -->

### 2.1 効果を宣言する {#21-declare-the-effects}

<!-- source:cn p3 unit:10 -->

frameworks/av/media/libeffects/data/audio_effects.xml を修正して、次の効果コレクションを宣言します。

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

### 2.2 効果を有効にする {#22-enable-the-effects}

<!-- source:cn p4 unit:14 -->

効果の詳細については、Rockchip_Developer_Guide_Microphone_Array_Tuning.pdfを参照してください。 効果を有効にする前に、次の2つの変更を行います。

<!-- source:cn p4 unit:15 -->

1) tinyalsa_halの録画フレームの長さを16 msに設定し、ラウンドダウンします。

<!-- source:cn p4 unit:16 -->

```text
period_size = (int)(rate * 0.016 / 4) * 4
```

<!-- source:cn p4 unit:17 -->

48000Hz、period_size = (int)(48000 * 0.016 / 4) * 4 = 768。 44100 Hz、period_size = (int) (44100 * 0.016 / 4) * 4 = 704。 それから対応するpcmの設定をhardware/rockchip/audio/tinyalsa_hal/audio_hw.cで更新して下さい。

<!-- source:cn p4 unit:18 -->

```text
static struct pcm_config pcm_config_in = {
    // ...
    .rate = 48000,
    .period_size = 768,
};
```

<!-- source:cn p4 unit:19 -->

2) MICチャンネルのカウントを変更します。

<!-- source:cn p5 unit:20 -->

MICチャンネルのカウントを確認した後、以下の設定を更新します。例:2チャンネルMIC、hardware/rockchip/audio/tinyalsa_hal/audio_hw.cで。

<!-- source:cn p5 unit:21 -->

```text
#define PCM_CAPTURE_CHANNELS 2
```

<!-- source:cn p5 unit:22 -->

現在は2チャンネルで対応しています。

<!-- source:cn p5 unit:23 -->

#### 2.2.1 AEC(エーシーエーシー) {#221-aec}

<!-- source:cn p5 unit:24 -->

| <code>effect</code> | 説明 |
| --- | --- |
| <code>preproc_aec_normal</code> | AECモジュール |
| <code>preproc_aec_delay</code> | AEC遅延推定サブモジュール |
| <code>preproc_aec_array_reset</code> | AEC入力オーディオチャンネルを注文する |
| <code>preproc_ref_hw</code> | ハードウェアのループバックの参照 |
| <code>preproc_ref_sw_dlp</code> | DLPを用いたソフトウェアループバックリファレンス |
| <code>preproc_ref_sw_alp_playback</code> | ソフトウェアループバック: バッファ Aloop データ |
| <code>preproc_ref_sw_alp_capture</code> | ソフトウェアループバック:Aloopデータの取得 |

<!-- source:cn p5 unit:25 -->

AECは、echoをキャンセルするためのループバックリファレンス信号が必要です。そのため、実際のオーディオパスまたはトポロジー用に設定します。

<!-- source:cn p5 unit:26 -->

1) ハードウェアのループバック。 図では、SPKの前に「L1][R1」と参照データが読み込まれている(CPU DAI1)。 [L2][R2]... は、MICデータである。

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

![オーディオ](/docs/rockchip-android-3a-module/assets/cn-diagram-27.webp)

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

![オーディオ](/docs/rockchip-android-3a-module/assets/cn-diagram-28.webp)

![オーディオ](/docs/rockchip-android-3a-module/assets/cn-diagram-29.webp)

<!-- source:cn p6 unit:30 -->

参照チャンネル数を変更します。例:hardware/rockchip/audio/tinyalsa_hal/audio_hw.cの2つの参照チャンネル。

<!-- source:cn p6 unit:31 -->

```text
#define PCM_REFERENCE_CHANNELS 2
```

<!-- source:cn p6 unit:32 -->

frameworks/av/media/libeffects/data/audio_effects.xml を修正して、以下の効果に適切なストリームを結合します。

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

2) 再生時にDLPを使用したソフトウェアループバックは、同じcpu daiを使用して再生および録音するときに適用されます。 図では、DLP でバッファされている参照データである [L2][R2]... は MIC データです。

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

![オーディオ](/docs/rockchip-android-3a-module/assets/cn-diagram-35.webp)

<!-- source:cn p6 unit:36 -->

カーネルの設定を変更してDLPを構築します。

<!-- source:cn p6 unit:37 -->

```text
CONFIG_SND_SOC_ROCKCHIP_DLP_PCM
```

<!-- source:cn p6 unit:38 -->

対応するcpu daiでDLPを有効にするには、dtsの設定を変更します。

<!-- source:cn p7 unit:39 -->

```text
&i2s {
        rockchip,digital-loopback;
};
```

<!-- source:cn p7 unit:40 -->

可能なcpuのdai値は、i2s0_8ch、i2s1_8ch、i2s2_2ch、i2s3_2ch、sai0、sai1を含みます。 tinyalsa_hal で対応するルート設定を追加します。 異なる音符名は、異なる設定ファイルを使用します。 sound_card_config_listを確認してください。 マッチがない場合、default_config.h が使用されます。 例:2チャンネルMIC+2チャンネル参照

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

利用可能なオプションは、以下に記載されています。 MIC およびリファレンスチャンネルのカウントを構成します。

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

参照チャンネル数を変更します。例:hardware/rockchip/audio/tinyalsa_hal/audio_hw.cの2つの参照チャンネル。

<!-- source:cn p8 unit:45 -->

```text
#define PCM_REFERENCE_CHANNELS 2
```

<!-- source:cn p8 unit:46 -->

frameworks/av/media/libeffects/data/audio_effects.xml を修正して、以下の効果に適切なストリームを結合します。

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

3) Aloop を使用したソフトウェアのループバックは、再生と録音が異なる cpu dai インターフェイスを使用するときに適用されます。 [L1][R1]... Aloop でバッファされた参照データです。 [L2][R2]... MIC データは、. MICとリファレンスデータは、ステップ#4で組み合わせられます。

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

![オーディオ](/docs/rockchip-android-3a-module/assets/cn-diagram-49.webp)

<!-- source:cn p9 unit:50 -->

カーネルの設定を変更して、Aloop をビルドします。

<!-- source:cn p9 unit:51 -->

```text
CONFIG_SND_DRIVERS
CONFIG_SND_ALOOP
```

<!-- source:cn p9 unit:52 -->

参照チャンネル数: Aloop のデフォルトは 2 つのチャネルに制限されるため、設定は必要ありません。 ファイル名: hardware/rockchip/audio/tinyalsa_hal/audio_hw.c.

<!-- source:cn p9 unit:53 -->

```text
#define PCM_REFERENCE_CHANNELS 0
```

<!-- source:cn p9 unit:54 -->

frameworks/av/media/libeffects/data/audio_effects.xml を修正して、以下の効果に適切なストリームを結合します。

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

#### 2.2.2 BFの特長 {#222-bf}

<!-- source:cn p10 unit:57 -->

| <code>effect</code> | 説明 |
| --- | --- |
| <code>preproc_bf_fast_aec</code> | BF 線形残留エコーのキャンセル; 更にウェイクアップパスでエコーを抑制 |
| <code>preproc_bf_wakeup</code> | BF ウェイクアップモジュール |
| <code>preproc_bf_dereverb</code> | BFのdereverberationモジュール |
| <code>preproc_bf_nlp</code> | BF非線形残留エコーの呼び出し経路におけるさらなるエコー抑制のためのキャンセル(廃止) |
| <code>preproc_bf_aes</code> | BF非線形残留品チョ取り解除 |
| <code>preproc_bf_agc</code> | BF自動ゲイン制御 |
| <code>preproc_bf_anr</code> | BF騒音抑制 |
| <code>preproc_bf_gsc</code> | BF は、さらなるノイズ抑制のためのポスト フィルターをビームフォーミングします。実際の結果に応じて有効 |
| <code>preproc_bf_gsc_method</code> | BF: 無効に GSC の LMS を選択します。; 有効に LMS よりも計算を必要とする RLS を選択します。 |
| <code>preproc_bf_fix</code> | BF固定方向ビーム |
| <code>preproc_bf_dtd</code> | BFシングル/ダブルトーク検出 |
| <code>preproc_bf_cng</code> | BF コンフォートノイズモジュール |
| <code>preproc_bf_eq</code> | BF EQの調節 |
| <code>preproc_bf_chn_select</code> | BFはMICの拡張のシナリオをカスタマイズしました |
| <code>preproc_bf_howling</code> | BF ハウリング抑制; シナリオで要求されるように有効 |
| <code>preproc_bf_doa</code> | BF音源ローカリゼーションは、ソースの方向を推定し、必要に応じて有効 |
| <code>preproc_bf_wind</code> | BF風騒音抑制;必要に応じて有効 |
| <code>preproc_bf_ainr</code> | BF AIノイズ低減、ANRを強制的に無効化 |

<!-- source:cn p10 unit:58 -->

preproc_bf_fast_aec と preproc_bf_aes を有効にするには、まず AEC を構成します。 frameworks/av/media/libeffects/data/audio_effects.xmlを変更して、以下の効果にストリームを結合します。

<!-- source:cn p10 unit:59 -->

1) ウェイクアップのための推奨BF効果:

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

2) 音声通話のための推奨BF効果:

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

3) 必要に応じて他の効果を結合します。

<!-- source:cn p11 unit:65 -->

#### 2.2.3 RXの {#223-rx}

<!-- source:cn p11 unit:66 -->

| <code>effect</code> | 説明 |
| --- | --- |
| <code>preproc_rx_anr</code> | 騒音抑制;シナリオで要求されるように可能 |
| <code>preproc_rx_howling</code> | 抑圧のハウリング;シナリオで要求されるように有効 |

<!-- source:cn p11 unit:67 -->

frameworks/av/media/libeffects/data/audio_effects.xml を修正して、必要な効果をストリームにバインドします。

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

### 2.3 検証 {#23-verification}

<!-- source:cn p12 unit:70 -->

1) dpisys media.audio_flinger を使用したAudioFlinger で登録確認。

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

2) 対応するストリームにバインディングをチェックします。 録音や音声通話中に、dumpsys media.audio_flinger を調べます。 例:Aloopソフトウェア参照による音声通話。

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

## 3. . パラメーター {#3-parameters}

<!-- source:cn p16 unit:79 -->

デフォルトは rkaudio_effect_preprocess.xml 、SDK のハードウェア/ロックチップ/audio/preprocess/で貯えられ、装置に /vendor/etc/ に取付けられて。

<!-- source:cn p16 unit:80 -->

### 3.1 パラメーターの説明 {#31-parameter-descriptions}

<!-- source:cn p16 unit:81 -->

Rockchip_Developer_Guide_Microphone_Array_Tuning.pdf を参照して下さい。 統合後、rkaudio_effect_preprocess.xml にデフォルトでパラメータを指定。次の記述は、その文書とXMLファイルを参照します。

<!-- source:cn p16 unit:82 -->

### 3.2 パラメーター構成 {#32-parameter-configuration}

<!-- source:cn p16 unit:83 -->

#### 3.2.1 AECモジュールのパラメーター {#321-aec-module-parameters}

<!-- source:cn p16 unit:84 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>pos</code> | リファレンスチャネル位置: 0 は、MIC のデータの前に参照チャンネルを配置します。 1 は、その後にそれらを配置します。 |
| <code>drop_ref_channel</code> | 参照チャネルの数が処理されない。 |
| <code>delay_len</code> | 遅延推定が無効にされた場合、デフォルトのハードウェア設定遅延ポイント; 有効にすると、初期の遅延推定ポイント。 |
| <code>look_ahead</code> | MIC-sideの緩衝長さ。 MIC取得が参照を遅延させる既知のときだけ構成します。それ以外の場合は0で残します。 |
| <code>filter_len</code> | リニアACCフィルタの長さ。 より長いフィルターはより正確にエコーを推定しますが、よりゆっくりと収束し、より多くの計算を必要とします。 典型的な値: 2/4/6/8. |
| <code>Array_list</code> | オーディオチャンネルの注文。 preproc_aec_array_reset が必要です。 |

<!-- source:cn p16 unit:85 -->

遅延推定サブモジュールパラメータ(preproc_aec_delayが必要です)。

<!-- source:cn p17 unit:86 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>max_frame</code> | 最大推定フレーム数; 通常 16. |
| <code>least_delay</code> | 最小推定フレーム数。MaxFrameが特に大きい場合を除き、0を使用してください。 |
| <code>jump_frame</code> | 初期スキップされたフレーム; 通常 12. |
| <code>delay_offset</code> | MICの遅れを作ることから余分推定遅れを防ぐフレームのオフセットは参照を遅らせます;普通1. |
| <code>mic_amp_thr</code> | 最小のMICエネルギー閾値;それ以下は遅延推定を更新しません。 普通 50. |
| <code>ref_amp_thr</code> | 最小参照エネルギー閾値;それ以下遅延推定を更新しません。 普通 50. |
| <code>start_freq</code> | 遅延推定のための頻度を始めて下さい。 主要なスピーチバンドを選択し、実際のキャプチャ結果に調整します。 通常500。 |
| <code>end_freq</code> | 遅延推定のためのエンド周波数。 主要なスピーチバンドを選択し、実際のキャプチャ結果に調整します。 通常4000。 |
| <code>smooth_factor</code> | 滑らかな要因、通常[0.95,1)。 遅延推定値を安定させる値が高い。値が小さくなると、値が更新される。 普通 0.97/0.99. |

<!-- source:cn p17 unit:87 -->

#### 3.2.2 BFモジュールの変数 {#322-bf-module-parameters}

<!-- source:cn p17 unit:88 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>ref_pos</code> | リファレンスチャネル位置: 0 は、MIC のデータの前に参照チャンネルを配置します。 1 は、その後にそれらを配置します。 |
| <code>targ</code> | preproc_bf_fixが有効になったら、ピックアップ方向。 |
| <code>drop_ref_channel</code> | 参照チャネルの数が処理されない。 |

<!-- source:cn p17 unit:89 -->

1) AESパラメータ(preproc_bf_aesが必要です)。

<!-- source:cn p18 unit:90 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>beta_up</code> | 上昇率:より大きい価値は非線形抑制を増強します。 推奨: 0.001-0.01. |
| <code>beta_down</code> | 落下率: より大きい価値は非線形抑制を弱めます。 推奨: 0.001-0.01. |
| <code>beta_up_low</code> | 低帯域の上昇率; 動作とbeta_upとして範囲. |
| <code>beta_down_low</code> | 低帯域下降率、beta_down の動作と範囲。 |
| <code>low_freq</code> | 低周波帯域分裂 |
| <code>high_freq</code> | 高周波数帯域分裂 |
| <code>thd_flag</code> | 1 は、調和的な歪み抑制を可能にします。 0 は無効にします。 |
| <code>hard_flag</code> | 1 は、ハードモードを有効にします。, エコー抑制を強化するが、潜在的に過剰抑制スピーチ. |
| <code>limit_ratio_0</code> | 各バンドの最低残留エコー比; 推奨 [1.0f, 5.0f]. より大きな値がエコーキャンセルを強化します。 下の3つの列は、low_freqとhigh_freqによって分割された低・中・高帯域です。 |
| <code>limit_ratio_1</code> | 各バンドの残響除去率;推奨[1.0f,3.0f]。 値が大きいとキャンセルが強化されます。 low_freqとhigh_freqの3つの列は、低・中・高帯域です。 |
| <code>thd_split_freq_0</code> | ハーモニック・抑制バンド。 未使用の場合は、全行を0に設定します。 各行は1つのバンドです。列1、列2の端で開始します。 [0,1/2 *サンプルレート]を超える範囲。 |
| <code>thd_split_freq_1</code> | 上記と同じです。 |
| <code>thd_split_freq_2</code> | 上記と同じです。 |
| <code>thd_split_freq_3</code> | 上記と同じです。 |
| <code>thd_sup_degree_0</code> | バンドのハーモニック抑制比率は上記です。 オールゼロバンドの行は、その対応する比率行を無効にします。 列は、バンド内の第2から第11回調和を生むことができるときに関連する基礎の抑制を指定します。 推奨値 [0.001f,1.0f]; より大きな値が抑制を強化します。 |
| <code>thd_sup_degree_1</code> | 上記と同じです。 |
| <code>thd_sup_degree_2</code> | 上記と同じです。 |
| <code>thd_sup_degree_3</code> | 上記と同じです。 |
| <code>hard_split_freq_0</code> | 硬変モードバンドと平均ゲインを計算するために使用されるバンド。 列 1/2 は [0,1/2*sample 率] で両方起動/終了です。 ほとんどの4つのハードモードバンドで構成します。最後の行は、下にある HardThreshold で使用される平均的なバンドを定義します。 |
| <code>hard_split_freq_1</code> | 上記と同じです。 |
| <code>hard_split_freq_2</code> | 上記と同じです。 |
| <code>hard_split_freq_3</code> | 上記と同じです。 |
| <code>hard_split_freq_4</code> | 上記と同じです。 |
| <code>hard_threshold</code> | 硬モードの活性化のしきい値: 4 つのしきい値は上の4つのバンドに一致します。 しきい値で平均的な利益を比較します。もしゲインが下がれば、ハードモードはそのバンドに有効になります。 |

<!-- source:cn p19 unit:93 -->

2) AGC パラメータ(preproc_bf_agc が必要です)。

<!-- source:cn p19 unit:94 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>attack_time</code> | 推奨20-600 ms。 攻撃時間: AGC が上昇する時間が必要。 |
| <code>release_time</code> | 推奨20-600 ms。 リリース時間:AGCの利益が下落するのに必要な時間。 |
| <code>attenuate_time</code> |  |
| <code>max_gain</code> | 推奨 0-50 dB. リニアセグメントのゲインも最大ゲイン。 |
| <code>max_peak</code> | 範囲 0〜-87 dB。 AGC後の最高発話エネルギー。 |
| <code>fRth0</code> | 範囲 0〜-87 dB。 ノイズゲートのしきい値; 下のスピーチは増幅されません。 |
| <code>fRth1</code> | 範囲 0〜-87 dB。 遠距離エネルギー閾値の末期; 上記ではmax_gainを受信します。 |
| <code>fRth2</code> | 範囲 0〜-87 dB。 圧迫力の閾値の始まり。それを超えると、スピーチゲインは徐々に0 dBに落ちます。 |
| <code>fRk0</code> | 拡張セグメントの斜面。 |
| <code>fRk1</code> | 拡張セグメントのスロープ(非アクティブパラメータ)。 |
| <code>fRk2</code> | 拡張セグメントのスロープ(非アクティブパラメータ)。 |
| <code>fLineGainDb</code> | dB (非アクティブパラメータ)のリニアセグメントブースト。 |
| <code>swSmL0</code> | 拡張セグメント(非アクティブパラメータ)のタイムドメインスムースポイント。 |
| <code>swSmL1</code> | 線形区分(非アクティブ変数)のタイムドメインのスムースポイント。 |
| <code>swSmL2</code> | 圧縮セグメント(非アクティブパラメータ)のタイムドメインスムースポイント。 |

<!-- source:cn p19 unit:95 -->

3) ANR パラメータ (preproc_bf_anr が必要です)。

<!-- source:cn p20 unit:96 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>noiseFactor</code> | ノイズ推定レベル、通常[0.5f,1.5f];より大きい値は騒音を徹底的に除去します。 |
| <code>swU</code> | ノイズ推定フレームタイムスライス、通常[2,20]。 値が高いと、静止ノイズ推定が向上しますが、突然の騒音に対する低収差が低下します。 残った値が急激な騒音で、リスクの発音が急激に加速します。 |
| <code>psiMin</code> | 音声プレゼンス確率閾値、[0.0f,1.0f]; より大きい値はノイズ抑制を強化します。 |
| <code>psiMax</code> | 音声プレゼンス確率閾値、[0.0f,1.0f]; より大きい値はノイズ抑制を強化します。 |
| <code>fGmin</code> | ノイズ抑制値の最小値、[0.0f,1.0f]、小値が抑制値を強化します。 |
| <code>supFreq1</code> | 一定周波数ノイズ抑制ポイント1、[0,1/2*sample率];常にノイズを抑制する。 |
| <code>supFreq2</code> | 一定周波数ノイズ抑制ポイント2、[0,1/2*sample率];常にノイズを抑制する。 |
| <code>supEnergy1</code> | 一定周波数抑制ポイント1、通常100000のためのエネルギーしきい値。 周波数型エネルギーが超過すると、一定周波数ノイズ推定が更新されます。 |
| <code>supEnergy2</code> | 一定周波数抑制ポイント1、通常100000のためのエネルギーしきい値。 周波数型エネルギーが超過すると、一定周波数ノイズ推定が更新されます。 |
| <code>interV</code> | フレームのサンプリング間隔、普通[2,20]。 より大きい価値は推定騒音をより多くの静止した、swUに類似させます。 |
| <code>biasMin</code> | ノイズ補正、通常[1.0f, 2.0f]; より大きい値が抑制を強化します。 |
| <code>updateFrm</code> | 速いコンバージェンスの長さ、普通15:最初の15フレームの間に急速なコンバージェンス。 |
| <code>nPreGammaThr</code> | 純ノイズの確率閾値、通常(3.0f、5.0f)。より大きな値が抑制を強化します。 |
| <code>nPreZetaThr</code> | 純粋ノイズの確率閾値、通常(1.0f、3.0f)。より大きな値が抑制を強化します。 |
| <code>sabsGammaThr0</code> | 発音確率閾値、通常(0.5f,1.5f)、より大きな値が抑制を強化します。 |
| <code>sabsGammaThr1</code> | 発音確率閾値、通常(2.f,4.0f)、より大きな値が抑制を強化します。 |
| <code>infSmooth</code> | 入力信号の円滑な係数、(0.0f、1.0f)。 |
| <code>probSmooth</code> | 音声プレゼンス確率のスムース係数(0.0f,1.0f)。 |
| <code>compCoeff</code> | 騒音補償、通常[1.0f, 2.0f]、平均ノイズ推定下バンド用。 より大きな値が抑制を強化します。 |
| <code>prioriMin</code> | 優先SNR、(0.0f、0.5f) の最小値で、ノイズ抑制が低減されます。 |
| <code>postMax</code> | ポスターSNRの最大値; 通常40。 |
| <code>prioriRatio</code> | 優先SNRのスムース係数(0.0f,1.0f)、より大きな値がノイズ抑制を強化します。 |
| <code>prioriRatioLow</code> | 優先SNRのスムース係数(0.0f,1.0f)、より大きな値がノイズ抑制を強化します。 |
| <code>splitBand</code> | バンドスプリットインデックス, [0,32]. このインデックスの下、優先順位の SNR を優先的に RatioLow で滑らかにし、PririRatio を使用。 |
| <code>prioriSmooth</code> | 優先SNRのスムース係数(0.0f,1.0f)、より大きな値がノイズ抑制を強化します。 |
| <code>tranMode</code> | 衝動騒音モード: 0 無効にされる、1 検出ベースの取り外し、2 推定ベースの取り外し。 |

<!-- source:cn p21 unit:99 -->

4) ダーバーレーションパラメータ(preproc_bf_dereverbが必要です)。

<!-- source:cn p21 unit:100 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>rlsLg</code> | ウォームアップのdereverberationのためのRLSフィルター順序。 限界以内に、より高い注文は悪化を高め、計算を高めます。 推奨:4. |
| <code>curveLg</code> | 呼出しのdereverberationのための配分カーブの発注。 より高い値が、悪化を強化するが、過剰抑制リスクを増加させる。 推奨: 10. |
| <code>delay</code> | RLS フィルター遅延は、初期の残量がどれだけ保持されるかを制御します。 推奨:2. |
| <code>forgetting</code> | RLS の忘れの要因。 より小さい値は、ダーバーテーションを強化するが、過剰抑制リスクを増加させる。 推奨:0.98-0.999. |
| <code>t60</code> | 推定残響時間秒数。 より大きな価値は、悪化を強化するが、過剰抑制リスクを増加させる。 推奨:低収支の0.68、中・高収差1.5。 |
| <code>coCoeff</code> | 過剰な圧迫を防ぐための相互干渉調整。 より小さい値が効果を強化します。 推奨:低収支用2、中・高収差1 |

<!-- source:cn p21 unit:101 -->

5) 快適ノイズパラメータ(preproc_bf_cngが必要です)。

<!-- source:cn p21 unit:102 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>fGain</code> | 推奨 0-50 dB. 応用快適ノイズ振幅比; デフォルト 2. |
| <code>fMpy</code> | 推奨 0-50 dB. 白ノイズランダム生成振幅; デフォルト5. |
| <code>fSmoothAlpha</code> | 範囲 0.0f-1.0f。 快適ノイズスムース; デフォルト 0.92. |
| <code>fSpeechGain</code> | 範囲 0.0f-1.0f。 音の音の音声テクスチャシミュレーションの度; デフォルト 0.3. |

<!-- source:cn p21 unit:103 -->

6) DTD パラメータ (preproc_bf_dtd が必要です)。

<!-- source:cn p21 unit:104 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>ksiThd_high</code> | シングル/ダブルトークの決定天井; 上記は、単一の話として分類します。 |
| <code>ksiThd_low</code> | 決定フロア;下では、シングルトークとして分類します。 |

<!-- source:cn p21 unit:105 -->

7) DOA パラメータ(preproc_bf_doa が必要です)。

<!-- source:cn p22 unit:106 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>rad</code> |  |
| <code>start_freq</code> |  |
| <code>end_freq</code> |  |
| <code>lg_num</code> |  |
| <code>lg_pitch_num</code> |  |

<!-- source:cn p22 unit:107 -->

8) EQ パラメータ(preproc_bf_eq が必要です)。

<!-- source:cn p22 unit:108 -->

| アドバンテージ | 説明 |
| --- | --- |
| <code>shwParaLen</code> | フィルター係数の数。 |
| <code>filter_bank_0</code> | フィルター係数。 |
| <code>filter_bank_1</code> | フィルター係数。 |
| <code>filter_bank_2</code> | フィルター係数。 |
| <code>filter_bank_3</code> | フィルター係数。 |
| <code>filter_bank_4</code> | フィルター係数。 |

<!-- source:cn p22 unit:109 -->

### 3.3 パラメータ調整 {#33-parameter-tuning}

<!-- source:cn p22 unit:110 -->

ユーザデバッグビルドを使用して、PCがADBを介して接続できるようにします。 PC上で次の2つのコマンドを実行します。

<!-- source:cn p22 unit:111 -->

```text
adb root
adb remount
```

<!-- source:cn p22 unit:112 -->

#### 3.3.1 パラメータの更新 {#331-update-parameters}

<!-- source:cn p22 unit:113 -->

rkaudio_effect_preprocess.xmlを変更し、対応するデバイスディレクトリにプッシュします。

<!-- source:cn p22 unit:114 -->

```text
adb push rkaudio_effect_preprocess.xml /vendor/etc/
```

<!-- source:cn p22 unit:115 -->

#### 3.3.2 出力分析 {#332-analyze-output}

<!-- source:cn p22 unit:116 -->

録音を再起動して結果を確認し、音声通話を再起動して、遠距離出力を確認します。 直接入力/出力をダンプし、データをストリームを分析することもできます。

<!-- source:cn p22 unit:117 -->

```text
setenforce 0
setprop vendor.audio.preproc.debug 1
```

<!-- source:cn p22 unit:118 -->

次に、次の2つのファイルをエクスポートし、Audacityまたは別のPCツールでそれらを分析します。

<!-- source:cn p23 unit:119 -->

```text
/data/misc/audioserver/preproc_input_xxxhz_xxxch.pcm
/data/misc/audioserver/preproc_output_xxxhz_xxxch.pcm
```

<!-- source:cn p23 unit:120 -->

xxxhz は、サンプルレートと xxxch チャンネル数を記述します。 余分ではファイル、輸入、未加工データ、それからサンプル率およびチャネルの計算を置きます。 結果が要件を満たしたら、ハードウェア/ロックチップ/オーディオ/プリプロセス/でrkaudio_effect_preprocess.xmlを更新して下さい。

<!-- source:cn p23 unit:121 -->

## 4. Q&A {#4-qa}

<!-- source:cn p23 unit:122 -->

### 4.1 DLPを追加した後、指定されたMIC +リファレンスチャンネルのカウントで録音が無効パラメータエラーで失敗します {#41-after-adding-dlp-recording-with-the-specified-mic--reference-channel-count-fails-with-an-invalid-parameter-error}

<!-- source:cn p23 unit:123 -->

例:2つのMICチャネルと2つの参照チャネル。

<!-- source:cn p23 unit:124 -->

```text
# tinycap /sdcard/mic.wav -D xxx -c 4 -r 48000
Unable to open PCM device (cannot set hw params: Invalid argument)
Captured 0 frames
```

<!-- source:cn p23 unit:125 -->

xxxは、猫/proc/asound/cardsによって示されている対応するサウンドカードのインデックスです。

<!-- source:cn p23 unit:126 -->

#### 4.1.1 ルート設定の確認 {#411-check-route-configuration}

<!-- source:cn p23 unit:127 -->

(1) ルートの設定が出来るか確認して下さい。

<!-- source:cn p23 unit:128 -->

```text
# tinymix -D xxx "Software Digital Loopback Mode" "4CH: 2 Mics + 2 Loopbacks"
```

<!-- source:cn p23 unit:129 -->

エラーが発生した場合は、次の3つのポイントを確認してください。

<!-- source:cn p23 unit:130 -->

```text
Invalid mixer control: Software Digital Loopback Mode
```

<!-- source:cn p23 unit:131 -->

現在のカーネルが DLP サポートを含むかどうかを確認してください。SDK を更新するか、パッチを適用します。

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

カーネルでDLPが有効になっているか確認してください。

<!-- source:cn p23 unit:134 -->

```text
CONFIG_SND_SOC_ROCKCHIP_DLP_PCM
```

<!-- source:cn p23 unit:135 -->

対応するcpu daiでdtsでDLPを有効にします。

<!-- source:cn p23 unit:136 -->

```text
&i2s {
        rockchip,digital-loopback;
};
```

<!-- source:cn p24 unit:137 -->

cpu dai は i2s0_8ch、i2s1_8ch、i2s2_2ch、i2s3_2ch、sai0、sai1 などです。 (2) 経路が影響を受けたかどうかを確認します。

<!-- source:cn p24 unit:138 -->

```text
# tinymix -D xxx
...
13      ENUM    1       Software Digital Loopback Mode           4CH: 2 Mics + 2
Loopbacks
...
```

<!-- source:cn p24 unit:139 -->

#### 4.1.2 サウンドカードの確認 {#412-check-the-sound-card}

<!-- source:cn p24 unit:140 -->

dts で区切られたコーデック ダイ ドライバーが 4 チャンネルのキャプチャのサポートを宣言しているかどうかを確認してください。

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

ない場合は、"rockchip,multicodecs-card" を使用し、補助仮想コーデックを結合します。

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
