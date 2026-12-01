---
title: RK3576のマルチカメラ同期:AI前のCSI帯域幅
description: CSI配線、V4L2タイムスタンプ、モデルスループットを分離するArmSoM Sige5およびCM5のための実用的なカメラの立ち上げ方法。
translation_key: 013-camera-sync-on-rk3576
slug: camera-sync-on-rk3576
date: 2026-10-14
author: ArmSoM 編集部
category: camera
products:
- Sige5
- CM5
tags:
- RK3576
- CSI
- V4L2
- Sige5
- CM5
keywords: RK3576 CSIのカメラ、ArmSoM Sige5のカメラ、CM5 V4L2
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3576のマルチカメラ同期:AI前のCSI帯域幅

![CSIカメラ同期パイプライン](/assets/013-camera-sync.svg)

ArmSoM Sige5 は 4 レーン MIPI CSI の入力を 2 レーンにリストします。 CM5 は 4 レーンと 2 レーンの入力を 1 つリストします。これらはインターフェイス機能です。2 つのアービトラリー センサーが同期するか、AI パイプラインがフレームレートを完全に維持するという約束ではありません。

## 立ち上げシーケンス {#bring-up-sequence}

1 つのセンサーと文書化されたデバイス ツリー エンドポイントから始めます。 2 番目のセンサーを追加する前に、メディア トポロジ、ピクセル フォーマット、タイムスタンプを確認してください。

```bash
v4l2-ctl --list-devices
media-ctl -p
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=300 \
  --stream-to=/tmp/capture.raw --verbose
```

ドロップされたフレームとタイムスタンプ デルタを測定します。 2 つのセンサーがハードウェア同期を必要とする場合は、キャリア上のトリガーとクロックの要件を公開します。ソフトウェアのタイムスタンプの調整は、共有露出エッジと同等ではありません。

## Raspberry PiやJetson Nanoとの違いは何ですか {#what-differs-from-raspberry-pi-and-jetson-nano}

カメラライブラリ、ISPチューニングファイルとGStreamer要素はプラットフォーム固有のものです。 Raspberry Pi libcameraパイプラインまたはJetson Argusアプリケーションは、単にRK3576で実行されません。 V4L2 / media-Controllerの設定、Rockchip ISPサポート、およびアプリケーションレベルの同期テストの計画。

## 参考資料 {#references}

- [Sige5 ハードウェア仕様](https://docs.armsom.org/armsom-sige5)
- [CM5 ハードウェア仕様](https://docs.armsom.org/armsom-cm5)
- [ArmSoMカメラリソース](https://docs.armsom.org/)

## 公開前の確認 {#pre-publication-check}

- [ ] ドキュメント センサー モード、レーン数、リンク周波数、ピクセル形式。
- [ ] タイムスタンプとフレーム落ちの証拠を含めます。
- [ ] ワークロードを測定せずにマルチカメラ AI スループットを主張することは避けてください。
