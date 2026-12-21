---
title: Orange Pi で再生できる 4K 動画とカクつく動画の仕様を比べる
description: 「4K」はピクセルの寸法を表すものであり、エンコード タイプ、ビット深度、クロマ フォーマット、フレーム レート、またはピーク ビットレートを決定するものではありません。
excerpt: 「4K」はピクセルの寸法を表すものであり、エンコード タイプ、ビット深度、クロマ フォーマット、フレーム レート、またはピーク ビットレートを決定するものではありません。同じサイズの 2 つのビデオは、ハ​​ードウェアとプレーヤーにまったく異なる圧力をかける可能性があります。 Orange Pi または ArmSoM 再生端末を構築するには、まず、失敗したファイル用のストリーム データ カードを作成します。
translation_key: orange-pi-4k-codec-profile-limit
slug: orange-pi-4k-codec-profile-limit
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

同じサイズの 2 つのビデオは、ハ​​ードウェアとプレーヤーにまったく異なる圧力をかける可能性があります。 Orange Pi または ArmSoM 再生端末を構築するには、まず、失敗したファイル用のストリーム データ カードを作成します。

## メディア情報を読む

ffprobe を使用して、codec_name、プロファイル、pix_fmt、フレーム レート、サイズ、その他のフィールドを表示し、コンテナとオーディオ トラックを記録します。並べて比較するには、再生可能なファイルを選択します。一方が 8 ビット 4:2:0 で、もう一方がより高いビット深度または異なるクロマ フォーマットである場合は、正確なデコード機能とソフトウェア パスを確認する必要があります。

## 分解と表示不動を区別する

ターゲット プレーヤーの診断情報を使用して、ハード ソリューションが実際に選択されているかどうかを確認し、デコードされたフレーム、ドロップされたフレーム、および表示出力のリフレッシュ レートをそれぞれ確認します。 LAN の再生が停止した場合は、同じファイルを使用してローカルで再テストし、ネットワーク ジッターの干渉を軽減します。

## フィルムライブラリテスト集を作成する

実際のソースからさまざまなエンコーディング、フレーム レート、ビット深度、オーディオ トラックの短いサンプルを収集し、組み合わせごとに起動時間と連続再生パフォーマンスを記録します。承認されている特定の組み合わせを概説することは、「すべての 4K ビデオをサポートする」という一般的な記述よりも維持が容易です。

## 2 つのサンプルのビデオ パラメータをそれぞれ読み取ります

~~~sh
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,profile,pix_fmt,width,height,avg_frame_rate -of default=noprint_wrappers=1 sample.mp4
~~~

sample.mp4 を独自のテスト ファイルに置き換えます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [FFmpeg の ffprobe ドキュメント](https://ffmpeg.org/ffprobe.html)
- [Rockchip MPP とコーデックの例](https://github.com/rockchip-linux/mpp)
- [Orange Pi 5 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## 関連する記事

- [Rockchip Android で音声だけ再生されるときに MediaCodec の出力を追う](/ja/articles/rockchip-android-mediacodec-output-surface/)
- [Rockchip カメラの映像で最初の 1 枚を待つ時間と GOP の関係](/ja/articles/rockchip-rtsp-first-picture-gop/)
