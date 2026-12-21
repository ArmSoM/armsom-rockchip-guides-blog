---
title: ArmSoMAIM7の4カメラプレビュー:RK3588ビジョンプロトタイプ
description: 接続する 2 IMX219 と 2 OV13850 カメラと AIM7 と AIM-IO. デモを見て、セットアップ、プレビュー図とロボティクス、マシンビジョンのワークフローを調べます。
excerpt: 接続する 2 IMX219 と 2 OV13850 カメラと AIM7 と AIM-IO. デモを見て、セットアップ、プレビュー図とロボティクス、マシンビジョンのワークフローを調べます。
translation_key: armsom-aim7-four-camera-preview
slug: armsom-aim7-four-camera-preview
lang: ja
date: '2026-11-12'
author: ArmSoM 編集部
category: projects
products:
- AIM7
tags:
- ArmSoM
- AIM7
- RK3588
- MIPI-CSI
- IMX219
- OV13850
- コンピュータビジョン
image: /assets/armsom-aim7-four-camera-preview/cover.jpg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

4台のカメラ、4つの視点、1つの表示。 このデモでは、**ArmSoM AIM7とAIM-IOキャリアボード**が2台、IMX219とOV13850カメラを同時に搭載し、RK3588プラットフォームでMIPI-CSIプレビューを同時実行できます。

ロボティクス、マシンビジョン、プロトタイプは複数のカメラの位置で、これは実用的なスタートポイントです。ビューを接続し、それらを一緒に調べて、キャプチャ、分析、ソフトウェアを制御する前にセットアップを洗練します。

![AIM7 4カメラのデモのための元の中国カバー](/assets/armsom-aim7-four-camera-preview/cover.jpg)

## デモを見る:4つのプレビューウィンドウの設定 {#watch-the-demo-configuration-to-four-preview-windows}

<video controls playsinline preload="metadata" width="1920" height="1080" poster="/assets/armsom-aim7-four-camera-preview/cover.jpg" style="display:block;width:100%;height:auto;aspect-ratio:16/9;margin:1.5rem auto;background:#101820" aria-label="Four-camera preview on ArmSoM AIM7: an RK3588 vision prototype">
  <source src="/assets/armsom-aim7-four-camera-preview/demo.mp4" type="video/mp4">
  <a href="/assets/armsom-aim7-four-camera-preview/demo.mp4">オリジナルデモのダウンロード・再生</a>
</video>

※原本ArmSoMのデモは、中国製本ラベルを貼り合わせた約34秒。 ドキュメント、プレビュープログラムの起動と4つのライブカメラビューが表示されます。*

上部の2つのウィンドウはIMX219カメラを表示します。下2つはOV13850のカメラを示します。 レンズの前面におもちゃを移動すると、視点間の位置やスケール、オクルージョンの違いがわかります。 カメラの配置やカバレッジを把握し、センサーが1つしか撮らないことを確認するのではなく、カメラの配置やカバレッジを評価できます。

## この4カメラのセットアップで何? {#what-is-in-this-four-camera-setup}

| コンポーネント | 実証構成 | 役割・役割 |
| --- | --- | --- |
| コンピューティングプラットフォーム | ArmSoM AIM7、RockchipRK3588 | カメラドライバー、画像処理、プレビューアプリケーション |
| キャリアボード | AIM-IO | カメラ、ディスプレイ、周辺接続 |
| 最上カメラ | 2つの× Raspberry Piのカメラ モジュールV2、IMX219 | 2つの視点 |
| ボトムカメラ | 2つの×のArmSoMのカメラ モジュール1、OV13850 | 2つの追加視点 |
| ディスプレイ | 1920×1080、等しく大きさの窓4 | 保存された画像のアスペクト比でサイドバイサイドビューイング |
| プレビュー出力 | 640×480/カメラ1台にスケールアップ | この例のマルチウィンドウプレビュー |

AIM7は、Cortex-A76と4つのCortex-A55 CPUコアを4つと組み合わせ、6 TOPS(INT8)までのNPU定格のNPUで動作します。 キャリアボードを通して接続が露出されます。 この記事では、**AIM7とAIM-IOの組み合わせに懸念しています。配線と画像の設定は、すべてのキャリアに適用することを想定できません。 [AIM7製品仕様](https://www.armsom.org/aim7)

[![AIM7と4つのカメラプレビューウィンドウでAIM-IO物理的セットアップ](/assets/armsom-aim7-four-camera-preview/demo-still.webp)](/assets/armsom-aim7-four-camera-preview/demo-still.webp)

※付属の素材から4つのプレビューウィンドウと、元の配線と画面コンテンツを保持します。*

## プレビュー図はどういう意味ですか? {#what-do-the-preview-figures-mean}

正式なドキュメントレコードは、IMX219 および OV13850** の 25 FPS の約 *15 FPS の構成で記録します。 これらの図は、実証済みの画像モード、ソフトウェア、表示のアレンジを記述します。 それらは、すべての4カメラやAIの推論ベンチマークでフル解像度録画の約束ではありません。 [公式4カメラプレビュー手順](https://docs.armsom.org/zh/armsom-aim7#aim-io-四路摄像头同时预览)

一度に複数の画像を表示しても、センサー間のハードウェアフレーム同期が確立されていない。 ステレオ計測、高速解析、ステッチ、融合は、タイムスタンプ、露出、トリガー、校正、エンドツーエンドレイテンの別々の評価を必要とします。

キャプチャとプレビューをビデオで示します。 AI認識性能、長時間の安定性、マルチストリーム録画スループットを確立しません。 プロジェクトの解像度、フレームレート、冷却条件、アルゴリズム負荷でこれらの要件を検証します。

## ワークフローを再生成:デバイスを識別し、プレビュー {#reproduce-the-workflow-identify-devices-then-preview}

1. AIM7、AIM-IO、指定されたカメラモジュール、リボンケーブル、ディスプレイ、適切な電源をマッチングします。 カメラリボンを取り付ける前に電源を切り離します。
2. AIM7 のドキュメントでマッチングイメージを選択します。 文書化された配線、再起動および点検の検出に従って `/boot/uEnv/uEnvarmsom-aim7-io.txt` の 4 つのカメラのオーバーレイを有効にして下さい。
3. IMX219モジュール名が`imx219_rpi-camera-v2_default.json`と3Aサービスが稼働していることを確認します。
4. 正式なドキュメントから4ウィンドウスクリプトをダウンロードします。 ボードのグラフィカルデスクトップ内にある**ターミナルでディレクトリを開きます。** このGTKの例では、グラフィカルなセッションが必要です。テキストのみのTTYログインはデスクトップウィンドウを提供していません。

正式な指示は、次の起動コマンドを使用します。 依存関係をインストールするには、適切なパッケージリポジトリへのアクセスが必要です。

```bash
sudo apt-get install -y python3-gi gir1.2-gtk-3.0 gir1.2-gstreamer-1.0 gir1.2-gst-plugins-base-1.0
sudo systemctl restart rkaiq_3A.service
python3 aim7-four-camera-preview.py
```

`Ctrl+C`を押して停止します。 たとえば、`/dev/video53`、`/dev/video62`、`/dev/video44`、`/dev/video71` を使用しますが、デバイス番号は画像間で変更できます。 `v4l2-ctl --list-devices`と`media-ctl -p`のトポロジーを備えたデバイスを調べ、必要なメディアデバイスを選択します。 実際のISP出力ノードのスクリプトを更新します。 公式の指示では、この4カメラの例がAIM5で検証されていないことも述べています。

## プロジェクトの4つの視点がどこにあるの? {#where-could-four-viewpoints-take-your-project}

### ロボティクス・モバイルデバイス: 初診 {#robotics-and-mobile-devices-check-coverage-first}

異なる方向にカメラを配置し、シャシがビューをブロックするか、ギャップをターゲットに移動するかどうかを調べます。 プレビューは、認識、トラッキング、センサー融合の実装方法を決定する前に、取り付け位置を絞り込みます。

### マシンビジョンのプロトタイプ:異なる表面を検査 {#machine-vision-prototypes-inspect-different-surfaces}

照明、焦点および配置を評価するために、ワークの前後、側面またはアセンブリ領域でカメラを目指します。 欠陥検査アプリケーションは、代表的なサンプル、検証済みのアルゴリズム、トリガーを必要とします。 実証実験では、検出精度や生産サイクル測定が不要。

### 教育と開発:イメージングパイプラインに従う {#education-and-development-follow-the-imaging-pipeline}

一つのプラットフォームで2つのセンサータイプを使用して、デバイスツリー、V4L2ノード、ISP処理、3AおよびGStreamerによる実験をサポートしています。 単一カメラおよび複数のカメラ操作を比較し、それからイメージの節約、録音または他の仕事に適用を拡張して下さい。

### Edge AI: キャプチャ作業後に不本性を追加 {#edge-ai-add-inference-after-capture-works}

キャプチャが安定したら、サポートされているモデルをデプロイするために[ArmSoM RKNN開発ガイド](https://docs.armsom.org/advanced-manual/rknn-sdk)を使用します。 正しい状態とレイテンシーを1つのストリームでチェックし、より多くのストリームを追加し、完全なパイプラインを測定します。 6 TOPSの評価はハードウェア仕様です。モデル結果は、オペレータ、量子化、入力サイズ、リソーススケジューリングに依存します。

## ビジョンアプリケーションの構築を開始 {#start-building-your-vision-application}

カメラレイアウトとソフトウェアパイプラインをチェックするために、このデモを使用して、アプリケーションのニーズに合ったキャプチャと処理ワークフローを開発します。

- [Arm SoM AIM7](https://www.armsom.org/aim7)
- [AIM7、AIM-IO、4カメラチュートリアル](https://docs.armsom.org/zh/armsom-aim7#aim-io-四路摄像头同时预览)
- [RKNNモデル展開ガイド](https://docs.armsom.org/advanced-manual/rknn-sdk)
- [ArmSoM Server のローカル端末の使用](/ja/articles/armsom-server-hdmi-tty-console/)

プラットフォーム選択やプロジェクトに関するお問い合わせは、カメラのカウント、ターゲット解像度、同期要件、および意図したアルゴリズムで[sales@ArmSoM.org](mailto:sales@armsom.org)に問い合わせて、システム全体が評価できるようにします。
