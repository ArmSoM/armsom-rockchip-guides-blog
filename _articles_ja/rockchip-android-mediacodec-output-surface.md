---
title: Rockchip Android で音声だけ再生されるときに MediaCodec の出力を追う
description: 通常のオーディオは、いくつかの入力の問題を除外することができますが、ビデオのデコード、色変換、および表面表示パスが正常であることを証明することはできません。
excerpt: 通常のオーディオは、いくつかの入力の問題を除外することができますが、ビデオのデコード、色変換、および表面表示パスが正常であることを証明することはできません。 Rockchip Android デバイスにプレーヤーを移植する場合は、アプリケーションによって実際に選択されるコーデック コンポーネントと出力ターゲットから始める必要があります。
translation_key: rockchip-android-mediacodec-output-surface
slug: rockchip-android-mediacodec-output-surface
lang: ja
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Rockchip Android デバイスにプレーヤーを移植する場合は、アプリケーションによって実際に選択されるコーデック コンポーネントと出力ターゲットから始める必要があります。

## 再生の基本的な事実を記録する

ビデオの MIME タイプ、解像度、プロファイル、実際のコーデック名、および出力が Surface に出力されるか、アプリケーションによってバッファから読み取られるかを保存します。システムの機能内の短いクリップをベースラインとして選択します。同じチップの MPP サンプルを Linux 上で再生することはできますが、ハードウェアの機能を知る手がかりとしてのみ使用できます。

## 最初のフレームに沿って表示を検索します

出力形式の変更を受け付けたか、出力バッファを取得したか、バッファ解放時にレンダリングが必要かどうかを確認する。 Surface のライフ サイクルは、画面を回転したり、背景に切り替えたり、ページを再構築したりすると変更される可能性があります。最初はページを切り替えずに再生し、その後切り替え動作を繰り返します。

## プレミアを見るだけでなく回復を確認する

テスト一時停止継続、前後再開、縦横画面切り替え、秒再生。各サーフェスの作成と破棄を最初のフレーム レコードに対応させます。このようにして、ビデオがサポートされていないことと、インターフェイスが復元された後に画像が失われるという 2 つのタイプの問題を区別できます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Android MediaCodec API](https://developer.android.com/reference/android/media/MediaCodec)
- [Rockchip MPP とコーデックの例](https://github.com/rockchip-linux/mpp)

## 関連する記事

- [Orange Pi で再生できる 4K 動画とカクつく動画の仕様を比べる](/ja/articles/orange-pi-4k-codec-profile-limit/)
- [会議端末に NanoPC-T6 と ArmSoM Sige7 を選ぶ際の映像・音声経路の確認](/ja/articles/friendlyelec-nanopc-t6-meeting-terminal/)
