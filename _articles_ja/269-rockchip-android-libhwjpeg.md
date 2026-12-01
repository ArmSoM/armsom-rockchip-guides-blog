---
title: 'Rockchip Android libhwjpeg: JPEGエンコーディングとデコード'
description: JPEGハードウェアAPI、同期および非同期デコード、dmaBuffer所有権、完全なソース例。
excerpt: JPEGハードウェアAPI、同期および非同期デコード、dmaBuffer所有権、完全なソース例。
translation_key: 269-rockchip-android-libhwjpeg
slug: 269-rockchip-android-libhwjpeg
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

## 応用性とソース {#applicability-and-source}

このプラットフォームリファレンスは、RK-SM-YF-E10 V1.0.0、中国のRockchipAndroid Libhwjpegインターフェイス文書を保存します。 ソースはLinux 4.19と 5.10をリストし、「すべてのチップ」と言います。 ワーディングは、すべてのArmSoMボードの承認ではなく、ソースクレームです。 Android BSP が MPP/libhwjpeg の実装とヘッダをマッチングするかどうかを確認します。 本記事ではArmSoMハードウェアやコード実行がテストされていない。 英語版PDFや技術的な図は付属していません。

| ソースチップの範囲 | カーネルのバージョン |
| --- | --- |
| すべてのチップ(ソースワーキング、BSPのアプリケーパビリティ検証) | Linux-4.19, Linux-5.10 の特長 |

## 1 概要 {#1-overview}

libhwjpegライブラリは、MPP(メディアプロセスプラットフォーム)でJPEGロジックをラップすることで、ハードウェアJPEGエンコーディングとRockchipプラットフォーム上でデコードをサポートしています。 `MpiJpegEncoder`はハードウェアエンコーディングをラップします。 `MpiJpegDecoder`は、画像やMJPEGストリームのハードウェアデコードをラップします。 プロジェクトディレクトリは:

- `inc`: libhwjpeg ヘッダ。
- `src`: 実装。
- `test`:テスト例。

プロジェクトの`bp`ビルドファイルを使用し、Android SDK環境に直接構築できます。

## 2 MpiJpegデコーダ {#2-mpijpegdecoder}

`MpiJpegDecoder`はプラットホームJPEGハードウェアデコーダーを包み、同期および非同期解読を用いるJPGイメージかMJPEGの流れを、受け入れます。

```cpp
decodePacket(char* data, size_t size, OutputFrame_t *frameOut);
decodeFile(const char *inputFile, const char *outputFile);
```

`decodePacket` と `decodeFile` は同期です。デコード出力が使用可能になるまでブロックします。 `OutputFrame_t`は出力フレームを、幅、高さ、物理的なアドレスおよびバーチャル アドレスを含む包みます。

```cpp
sendpacket(char* data, size_t size);
getoutframe(OutputFrame_t *frameOut);
```

`sendpacket`および`getoutframe`は非同期解読のために協力します。 2つのアプリケーションスレッドを開始します。`sendpacket` を介して入力を送信し、他のアプリケーションは `getoutframe` を介して非同期的に出力を取得します。

### デコーダノート {#decoder-notes}

1. デフォルト出力はRAW NV12です。
2. ハードウェアで装飾されたYUV出力はデフォルトで整列されます。 ディスプレイの前に、バッファの仮想幅と高さを使用して実際の画像をクロップします。そうしないと緑の境界が表示されることがあります。 libhwjpegは、以下のプロパティを通じて内部クロップを提供します。
3. `OutFrame` バッファは出力 dmaBuffers をラップし、内部で再使用しています。 解読したフレームを表示した後、`deinitOutputFrame`でリリースします。
4. 出力は、内部に割り当てられた回転バッファプールを使用します。 `decodePacket` 引数の `OutputFrame_t->outputPhyAddr` から外部の dmaBuffer fd も受け付けています。

```sh
setprop hwjpeg_dec_debug 0x10
```

### デコーダ例 {#decoder-example}

```cpp
MpiJpegDecoder decoder;
MpiJpegDecoder::OutputFrame_t frameOut;

memset(&frameOut, 0, sizeof(frameOut));

err = decoder.prepareDecoder();
if (!err) {
    ALOGE("failed to prepare JPEG decoder");
    goto cleanUp;
}

err = decoder.decodePacket(data, size, &frameOut);
if (!err) {
    ALOGE("failed to decode packet");
    goto cleanUp;
}

/* TODO - Get diaplay for the frameOut.
 * - frame address: frameOut.MemVirAddr
 * - frame size: frameOut.OutputSize */

/* output buffer count within limits, so release frame buffer if one
frame has been display successfully. */
decoder.deinitOutputFrame(&frameOut);

decoder.flushBuffer();
```

## 3 MpiJpegEncoderの {#3-mpijpegencoder}

`MpiJpegEncoder`はJPEGハードウェアのエンコーディングをラップします。 その主なインターフェイスは続きます。

```cpp
encodeFrame(char *data, OutputPacket_t *packetOut);
encodeFile(const char *inputFile, const char *outputFile);
```

`encodeFrame`および`encodeFile`は同期的にそしてブロックを符号化します。 `OutputPacket_t`は、エンコードされた出力とメモリアドレス情報を取り込みます。

```cpp
encode(EncInInfo *inInfo, EncOutInfo *outInfo);
```

`encode`インターフェイスはcameraHalのために設計されています。 発信者から供給される入力および出力されたdmaBuffer fdsを受け入れます。 JPEG出力には、コード化されたサムネイル、APP1 EXIFヘッダー、関連情報が含まれています。

`OutputPacket_t` バッファは内部で再使用されます。 エンコーディングが完了したら、出力を`deinitOutputPacket`でリリースします。

### エンコーダ例 {#encoder-example}

```cpp
MpiJpegEncoder encoder;
MpiJpegEncoder::OutputPacket_t pktOut;

memset(&pktOut, 0, sizeof(pktOut));

err = encoder.prepareEncoder();
if (!err) {
    ALOGE("failed to prepare JPEG encoder");
    goto cleanUp;
}

err = encoder.updateEncodeCfg(
    720 /*width*/, 1080 /*height*/, MpiJpegEncoder::INPUT_FMT_YUV420SP);
if (!err) {
    ALOGE("failed to update encode config");
    goto cleanUp;
}

err = encoder.encodeFrame(data, &pktOut);
if (!err) {
    ALOGE("failed to encode packet");
    goto cleanUp;
}

/* TODO - Get diaplay for the PacketOut.
 * - Pakcet address: pktOut.data
 * - Pakcet size: pktOut.size */

/* output buffer count within limits, so release frame buffer if one
frame has been display successful. */
encoder.deinitOutputPacket(&pktOut);

encoder.flushBuffer();
```

## ソースの問題が確認される {#source-issues-to-verify}

どちらの例も、返り値の規則とクリーンアップラベルが excerpt で定義されていないにもかかわらず、ソースの `if (!err)` テストと `goto cleanUp` を保存します。 それらは、独立したプログラムを完了しない、ソースの抜粋です。 `diaplay` と `Pakcet` のコメント typos は保持されます。 実際のSDKヘッダーに対してfdを運ぶために`OutputFrame_t->outputPhyAddr`の使用を確認してください。フィールドのセマティクスを名前からのみ劣らないでください。

公正な参考: [RockchipMPP](https://github.com/rockchip-linux/mpp)、 [ArmSoM文書](https://docs.armsom.org/)。

{% endraw %}
