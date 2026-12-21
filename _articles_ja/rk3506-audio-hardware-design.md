---
title: RK3506の可聴周波設計:SAI、PDM、ASRCおよびDSM
description: RK3506の可聴周波設計:SAI、PDM、ASRCおよびDSM。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-audio-hardware-design
slug: rk3506-audio-hardware-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/12ba923d8ee01f719762.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506の可聴周波設計:SAI、PDM、ASRCおよびDSM

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

**RK3506ハードウェア設計Guide_V1.0_20240904_CN.pdf**・§2.3.7;§3.3.13

## 時計とデータパスを最初に描画する {#draw-clock-and-data-paths-first}

SAI0–3 は外部のみです。SAI4 は内部的に ACODEC ADC に接続します。 SAI0/1 は 5TX+5RX レーンと SAI2/3 を 2TX+2RX レーンに結合できますが、これらのモードは追加のコントローラーではありません。 SAI2 M0/M1は同じインターフェイスのための代わりです。 SAI3は内部DSMか外的なIOを選びます;DSMは外的なSAI3を除外します。 ソースは、最初に 16-32bit SAI サンプルと 8–32bit を記述します。 TRM および実際の SDK で選択したモードを確認します。

## デジタルマイクと非同期クロック {#digital-microphones-and-asynchronous-clocks}

PDMはマスターレシーバーとして機能し、4つのデータラインの各チャネルで2つのチャネルを操作します。最大8個のマイクロホン、6個のマイクロフォンと2つのループバックチャンネルです。 PDM_CLKは33Ωシリーズの終了を、SAI MCLK/SCLK/LRCKが通常22Ωを推奨している間推薦します。 異なるインタフェースルールをマージしないでください。 異なるサンプルレートまたは非同期クロックからの同等なわずかなレートを処理する、8〜8〜8のコンバージョン比8〜384kHzおよび変換比をカバーする2つのASRCブロック。 ASRCは、外部ポートではなく内部処理リソースです。

## 品質のターゲットのアナログパスを選択します。 {#choose-the-analog-path-for-the-quality-target}

低コストのHMIプロンプトは、RCフィルタとアンプを介してDSMを使用することができます。より高い忠実度は、外部コーデック/DACを好む。 ACODECは、マイク入力を1つに分けて提供します。 出力は、2.2μF VCM および AVDD1V6 コンデンサを保管します。入力参照は 1μF シリーズ コンデンサーを使用します。 デイジーチェーンとしてマルチデバイスSAI / PDMクロックを計画, ガードクロックは、別途地面ビアスと別々に300mil離れて、LCD、DDR、スイッチング電源とRFからオーディオを離れた保ちます. ミュートノイズ、チャネルマッピング、同時キャプチャ/再生、長期同期、ウェイクアップを検証します。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3506 音声設計:SAI、PDM、ASRC、DSM・PDF 66](/assets/localized/figures/en/12ba923d8ee01f719762.webp)](/assets/localized/figures/en/12ba923d8ee01f719762.webp)

PDF 61 データシート

[![RK3506の可聴周波設計:SAI、PDM、ASRCおよびDSM ·PDF 71](/assets/localized/figures/en/22070cf75306415ef478.webp)](/assets/localized/figures/en/22070cf75306415ef478.webp)

PDF 71 データシート

[![RK3506 音声設計:SAI、PDM、ASRC、DSM・PDF 73](/assets/localized/figures/en/917b9361a188a0ad600f.webp)](/assets/localized/figures/en/917b9361a188a0ad600f.webp)

PDF 73 データシート

[![RK3506の可聴周波設計:SAI、PDM、ASRCおよびDSM · PDF 74](/assets/localized/figures/en/0d88f175b9e04a94a93c.webp)](/assets/localized/figures/en/0d88f175b9e04a94a93c.webp)

PDF 74 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3506-hardware-design-series/)
- [RK3506 最小システム:クロック、リセット、回復](/ja/articles/rk3506-clock-boot-reset-design/)
- [RK3506 パワードメイン: G2, B/J およびキャリア境界](/ja/articles/rk3506-power-domains-design/)
- [RK3506 DDR、eMMCおよびFSPI:回路とルーティング](/ja/articles/rk3506-ddr-storage-hardware-design/)
- [RK3506 ディスプレイ, USB, RM_IO 割賦](/ja/articles/rk3506-display-usb-io-design/)
- [RK3506 産業用インターフェース:RMII、FlexBus、DSMC、制御](/ja/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 熱、ESDおよび生産レビュー](/ja/articles/rk3506-thermal-esd-production-design/)
