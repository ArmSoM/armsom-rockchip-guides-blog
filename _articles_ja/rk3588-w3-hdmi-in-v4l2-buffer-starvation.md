---
title: ArmSoM W3 の HDMI IN が数フレームで止まるときの V4L2 バッファ追跡
description: 推論開始後にプレビューが止まる場合、同じ入力でキャプチャーだけを試します。次にアプリが取得して返したバッファ番号を追います。
excerpt: 推論開始後にプレビューが止まる場合、同じ入力でキャプチャーだけを試します。次にアプリが取得して返したバッファ番号を追います。
translation_key: rk3588-w3-hdmi-in-v4l2-buffer-starvation
slug: rk3588-w3-hdmi-in-v4l2-buffer-starvation
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK3588
- HDMI RX
- V4L2
image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image_alt: アプリが 0～3 を保持しています。処理完了後に再びキューへ戻すと再利用できます。
---

## 入力変化と処理待ちを分ける

W3 は RK3588 内蔵の HDMI RX を使います。保護のない安定したテスト信号を接続して他の収録アプリを閉じ、受信ノードを名前で特定します。下の `videoX` を置き換え、入力タイミングを確認して 120 フレームを表示や推論なしで破棄します。

## 番号ごとに記録する

実際に確保されたバッファ数を調べます。`DQBUF` 成功時に index、sequence、単調時計の時刻を記録し、最後の利用者が処理を終えたら同じ番号を `QBUF` で戻して結果を残します。確保した 4 個がすべてアプリ側にあれば空きはありません。

```bash
v4l2-ctl --list-devices
dev=/dev/videoX
v4l2-ctl -d "$dev" -D
v4l2-ctl -d "$dev" --query-dv-timings
v4l2-ctl -d "$dev" --get-fmt-video
v4l2-ctl -d "$dev" --stream-mmap=4 --stream-poll \
  --stream-count=120 --stream-to=/dev/null
```

![アプリが 0～3 を保持しています。処理完了後に再びキューへ戻すと再利用できます。](/assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp)

*アプリが 0～3 を保持しています。処理完了後に再びキューへ戻すと再利用できます。*

## 非同期処理を切り分ける

アプリのメモリにコピーした直後に元のバッファを返してみます。改善したら推論、異常終了、フレーム破棄時の参照解放を確認します。ゼロコピーでは読出し完了まで待たないと処理中のデータが上書きされます。

入力タイミング照会時の ENOLINK は信号なし、ENOLCK は同期できない状態、ERANGE は対応範囲外のタイミングを表します。

**収録だけでも止まります**

前後のタイミングと解像度変更イベント、最後の成功処理とエラーを確認します。非ブロッキング時の `EAGAIN` が一度出ただけで信号断とは判断できません。

## 技術資料と関連記事

- Rockchip · HDMI RX V1.1.7 · RK-KF-YF-321 · p. 12–13, 23
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 ハードウェア資料](https://docs.armsom.org/armsom-w3)
- [RockchipHDMI RXガイド:RK3588キャプチャ、TIF /カメラ、HDCPとトラブルシューティング](/ja/articles/070-rockchip-hdmi-rx/)
- [V4L2 · QBUF / DQBUF](https://docs.kernel.org/userspace-api/media/v4l/vidioc-qbuf.html)
- [V4L2 · QUERY_DV_TIMINGS](https://docs.kernel.org/userspace-api/media/v4l/vidioc-query-dv-timings.html)
