---
title: Rockchip Android MediaCodec ベンダーのパラメーター
description: Rockchip Android MediaCodec ベンダーのパラメーター
excerpt: Rockchip Android MediaCodec ベンダーのパラメーター
translation_key: 270-rockchip-mediacodec-vendor-parameters
slug: 270-rockchip-mediacodec-vendor-parameters
lang: ja
date: '2026-10-30'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国のソースRK-SM-YF-E12 V1.0.0に基づいて、この記事はすべてのデコーダーとエンコーダの拡張をカバーしています。 ソースは、Android 12以降でCodec2を使用し、Linux 4.19、5.1、6.1をリストします。 追加のトンネルには、カーネル≥ 5.10が必要です。 「すべてのチップ」ステートメントは、プラットフォームを記述し、ArmSoMボードの全てのサポートを検証しません。 SoC、Android BSP、ドライバー、インターフェースをマッチングします。 ハードウェア検証は行われていません。性能図はソースクレームです。 唯一のテクニカル図には、英語のラベルが既に存在しており、4つの言語で保持されています。

## 1 デコーダ拡張 {#1-decoder-extensions}

### 1.1 低い潜伏の解読 {#11-low-latency-decoding}

リアルタイムで画像を出力し、参照順序を解析・無視することで、リアルタイムで操作が素早く出力できます。 レイテンシに敏感な鋳造とライブストリーミングに適しています。 モードは「1つの入力、1つの出力」であり、Bフレームストリームには不適性です。転送/後方参照は、アウトオブオーダー出力を引き起こす可能性があります。

```java
mediaFormat.setInteger("low-latency", 1);
```

```cpp
c2_info("enable lowLatency, enable mpp fast-out mode");
```

前回のログは、有効化を確認します。

### 1.2 マルチメディアのトンネルを掘る {#12-multimedia-tunneling}

デコダーは、表示ドライバに直接トンネルを確立し、Android SurfaceFlinger を迂回します。 高ビットレート/高フレームレート再生は、ディスプレイフレームワークオーバーヘッドとリソースを解放し、低レイテンシ出力はVOPに直接同期します。 [Androidのマルチメディアトンネリング](https://source.android.google.cn/docs/devices/tv/multimedia-tunneling?hl=zh-cn)を参照してください。

#### パッチ構成 {#patch-configuration}

カーネルの≥ 5.10は要求されます。 最初にボードDTSで`rkvtunnel`を有効にします:

```diff
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
index 8c1d0f37b8a3..8bd65c9ed85b 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
@@ -846,6 +846,10 @@ &usbhost_dwc3_0 {
     status = "disabled";
 };
+&rkvtunnel {
+    status = "okay";
+};
+
 /* vp0 & vp3 are not used on this board */
 &vp0 {
     /delete-property/ rockchip,plane-mask;
```

次に、`media_codecs.xml` でトンネルを掘った再生機能を定義します。 このRK3588 AVCの例は、対応するチップとデコーダーに適応しなければなりません。

```diff
~/3_android_14/vendor/rockchip/common/vpu/etc$ git diff .
diff --git a/vpu/etc/media_codecs_c2_rk3588.xml b/vpu/etc/media_codecs_c2_rk3588.xml
index 28c1f947..d01da2d5 100644
--- a/vpu/etc/media_codecs_c2_rk3588.xml
+++ b/vpu/etc/media_codecs_c2_rk3588.xml
@@ -20,6 +20,7 @@
 </Settings>
 <Decoders>
     <MediaCodec name="c2.rk.avc.decoder" type="video/avc">
+        <Feature name="tunneled-playback" required="true"/>
         <Alias name="OMX.rk.video_decoder.avc" />
         <Limit name="size" min="64x64" max="7680x4320" />
         <Limit name="alignment" value="2x2" />
```

#### 応用分野 {#application}

リストされた同期モードは、AUDIO_HW_SYNC、HW_AV_SYNC、REALTIMEです。最初の2つはシステムチューナードライバに依存します。 実装は、リアルタイムレンダリングのみをサポートしています。レイテンシを優先し、各デコードされた出力を即座に表示します。 プセドコード:

```java
// 1. get tunneled codec name
format.setFeatureEnabled(MediaCodecInfo.CodecCapabilities.FEATURE_TunneledPlayback, true);
MediaCodecList mcl = new MediaCodecList(MediaCodecList.ALL_CODECS);
String codecName = mcl.findDecoderForFormat(format);
// 2. start tunneled video playback
MediaCodec mCodec = MediaCodec.createByCodecName(codecName);
mCodec.configure(format, mSurface, null, 0);
mCodec.start();
while (!isEOS) {
    int inIndex = mCodec.dequeueInputBuffer(0);
    if (inIndex >= 0) {
        ByteBuffer buffer = mCodec.getInputBuffer(inIndex);
        int sampleSize = mExtractor.readSampleData(buffer, 0);
        if (sampleSize > 0) {
            mCodec.queueInputBuffer(inIndex, 0, sampleSize,
                mExtractor.getSampleTime(), 0);
            mExtractor.advance();
        } else {
            mCodec.queueInputBuffer(inIndex, 0, 0,
                0, MediaCodec.BUFFER_FLAG_END_OF_STREAM);
            isEOS = true;
        }
    }
}
mCodec.stop();
mCodec.release();
```

### 1.3 イグノーH264フレームシーケンス連続チェック {#13-ignore-h264-frame-sequence-continuity-checks}

リアルタイムの会議や監視ストリームは、フレームやパケットを失う可能性があります。 デフォルトでは、連続したPOCはGOPの誤差を全てマークし、次のキーフレームまでエラーフレームを破棄します。 ハードウェアの誤りを修正は、時々、チェックが無効にできるように、軽度の損失を回復することができます。 重度の損失は、腐敗を引き起こします。 POC チェックは標準のデコード動作なので、これは明示的なユーザオプションです。 軽度の損失による散乱のために、下記の設定を使用して、そのログを確認します。

```cpp
mediaFormat.setInteger("vendor.disable-dpb-check.value", 1);
c2_info("disable poc discontinuous check");
```

## 2 エンコーダ拡張 {#2-encoder-extensions}

### 2.1 仮面スケーラブルコーディング(TSVC) {#21-temporal-scalable-coding-tsvc}

SVCは、解像度や動きの滑らかさなどの詳細を追加し、異なる品質レベルのために組み合わせたレイヤーにビデオを分割します。 優れたネットワーク上の貧しいネットワークと強化層のベースレイヤーをデコードします。 エラーは、解像度とフレームレートを進行的に削減することで処理できます。 ソースクレームの許容差は20%のパケット損失です。 レイヤーを下げるというステートメントは、エラー検出/補正のために高層情報を使用するため、独自に検証されていないソースの説明として保持されます。 SVCは、テンセントルームやMicrosoftチームを含む監視および会議で使用されます。 Rockchip は 2–4 レイヤーで TSVC を実行します。例は 3 つを選択します。 ログや生成されたビットストリームを検証します。

```cpp
mediaFormat->setString("ts-schema", "android.generic.3");
c2_info("setupTemporalLayers: layers %d", layerCount);
```

### 2.2 QPの範囲 {#22-qp-range}

QPは1から51までの範囲です。 低いQPは一般により高いビットレートで質を改善します;より高いQPは両方を下げます。 バランス品質とファイルサイズ。 例では、IフレームとPフレームの10〜40、ログまたはビットストリームで確認します。

```cpp
mediaFormat->setInt32("video-qp-i-min", 10);
mediaFormat->setInt32("video-qp-i-max", 40);
mediaFormat->setInt32("video-qp-p-min", 10);
mediaFormat->setInt32("video-qp-p-max", 30);
c2_info("setupQp: qpInit %d i %d-%d p %d-%d", qpInit, iMin, iMax, pMin, pMax);
```

### 2.3 回転 {#23-rotation}

対応角度は90、180、270度です。 この例は出力90度時計回りを回転させます。ログを通して確認します。

```cpp
mediaFormat->setInt32("rotation", 90);
c2_info("setupRotation: degrees %d", degrees);
```

### 2.4 スケール {#24-scaling}

エンコーダーのハードウェア自体は、このスケーリングを実行しません。 RGA は入力を前処理し、少しずつエンコーディング時間を増加させます。 720P出力例:

```cpp
mediaFormat->setInt32("vendor.input-scalar.width", 1280);
mediaFormat->setInt32("vendor.input-scalar.height", 720);
c2_info("setupBaseCodec: coding %s w %d h %d hor %d ver %d",
        toStr_Coding(mCodingType), mSize->width, mSize->height, mHorStride,
        mVerStride);
```

### 2.5 複数枚 {#25-multiple-slices}

ソースは、最小H264 / H265コーディングユニットとしてマクロブロック(MB)を記述します。連続MBは1つのNALUを生成するスライスを形成します。 デフォルトでは、フレームは1つのスライスを占めます。 スライスはフレームの全部または一部を保持し、MBカウントまたは累積バイトによって分割することができます。 それぞれ独自のヘッダーを追加し、より細かい分割がビットレートを増加させます。 実際のコーデック規格に対するこのマクロブロックの用語を確認してください。

用途は、1500バイトのパケットなど、1 MTU制限; (2) RK3588などのマルチコアエンコーダの同時スライスエンコード; (3)小型補正領域およびネットワーク損失下でのコスト。 バイトベースの分割はデフォルトでサポートされています。

```cpp
mediaFormat->setInt32("vendor.slice-size.value", 1500);
c2_info("setupSliceSize: slice-size %d", c2Size->value);
```

### 2.6 大型フレームを再エンコーディング {#26-re-encoding-oversized-frames}

大型フレームはネットワークに負担をかけます。このオプションはビットレートを滑らかにしますが、フレーム毎の時間が増える可能性があります。 ソースは「ほとんどの3つのレトリーで」と言いますが、コードでは`1500`を使用します。 この競合は保存されます。SDKを検証した3回再試行設定として扱うのではなく、確認します。

```cpp
mediaFormat->setInt32("vendor.reenc-times.value", 1500);
c2_info("setupReencTimes: reenc-times %d", reencTime->value);
```

### 2.7 RK3576/RK3588のスマートな符号化 {#27-smart-encoding-on-rk3576rk3588}

帯域幅を保存し、品質を向上させるために設計された:

- 1.0 は、フレームの複雑性、ROI シェアおよび最小/最大ビットレートを使用して定量化を適応させます。
- 2.0 は、静的、弱くテクスチャーされたシーンの豊富な統計と安定した速度制御を追加します。
- ネオラルネットワークを利用して、ROIを識別し品質を高めます。

ソースは、RK3576/RK3588 のサポートを制限します。 MediaCodec パラメータは 1.0 と 2.0 を露出します。 クレームされたビットレートの改善は 21%+、85%+ および 90%+ で、大幅な動き、小感情や静的なシーンに使用されます。 これらはArmSoM測定ではありません。 モーションシーンで品質を優先する例です。

```cpp
mediaFormat->setInt32("vendor.super-encoding-mode.value", 1);
// 设置值：
// 1 ===== 普通运动场景，画质优先，追求更高的 psnr 和 vmaf 值
// 2 ===== 普通运动场景，码率优先，追求更高的视频压缩率
// 3 ===== IPC 相对静止场景，画质优先，追求更高的 psnr 和 vmaf 值
// 4 ===== IPC 相对静止场景，码率优先，追求更高的视频压缩率
c2_info("setupSuperMode: setup super mode %d", superMode);
```

モード1/2は、通常の動きのために品質/ビットレートを優先します。モード3/4は、比較的静的なIPCシーンの品質/ビットレートを優先します。 品質の優先目標は、PSNR/VMAFを向上し、優先順位をビットレートして、より大きな圧縮を狙います。

### 2.8 Microsoft MVCTプロトコル認証 {#28-microsoft-mvct-protocol-certification}

![MVCT拡張アーキテクチャ(中国語PDFの英語図)](/docs/rockchip-mediacodec-vendor-parameters/images/pdf-p08-1.webp)

MVCT拡張アーキテクチャ(中国語PDFの英語図)

MVCT(Microsoft Codec Validation Tool)は、TSVC、ロング/ショート参照フレーム、パーフレームQP、複数のスライス、ダイナミックビットレート/解像度をカバーする、チーム認証のコーデックプロトコル部分です。 証明は媒体、カメラおよび可聴周波条件と、要求し、長く、です:

1. MVCT: 拡張機能を実行し、エンコードされたプレフィックスNAL情報を追加し、フルスイートを渡します。
2. VCT: 通常のパフォーマンス、CPU使用量およびメモリ消費量を維持しながら、ストレステスト同時コーデックとディスプレイ。
3. ハードウェアの認証:オーディオ、カメラ、光学、および関連ハードウェア。

ソースは、RK3588、RK3399、PX30がプロトコルと関連チームデバイスをサポートし、Microsoftの推奨国産チップに含まれているRK3588が、そのプロトコルと関連チームデバイスをサポートしている状態です。 ArmSoM製品に認証しません。 ソースはMCVTを綴る。そのツールリンクは保持される。

[MVCTテストツール(ソースリンク)](https://install.appcenter.ms/orgs/ic3-media-platform/apps/microsoft-codec-validation-tool-mcvt/distribution_groups/external%20partners)・[ArmSoMのドキュメント](https://docs.armsom.org/)

{% endraw %}
