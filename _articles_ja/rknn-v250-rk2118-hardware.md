---
title: RK2118 NPUのクイックスタート、パート1:ハードウェア、接続、シリアルコンソール
description: RK2118 NPUのクイックスタート、パート1:ハードウェア、接続、シリアルコンソール、RKNN2 V2.5.0
excerpt: RK2118 NPUのクイックスタート、パート1:ハードウェア、接続、シリアルコンソール
translation_key: rknn-v250-rk2118-hardware
slug: rknn-v250-rk2118-hardware
lang: ja
date: '2026-10-28'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RK2118
- RKNN
- ツールキット2
- RTスレッド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

ソースRK_EVB1_RK2118G_V20(RK2118)評価板のプラットフォーム参照。 対応するArmSoMボードが確認されていないため、これらの配線指示をRK3588/RK3576に直接適用しないでください。 中国語と英語の1〜2(ページ4〜7)の章に基づいて、RKNN2 RK2118 QuickStart V2.5.0。 その後のSDKはRT-Threadを使用しています。Linuxカーネルや検証済みBSPはここで指定されていません。 ArmSoM ハードウェアテストは行いません。

ソース比較: PDF は V2.5.0 です。 中国の接続手順は、USB2.0 HOST 書き込みポートを呼び出します。後編セクションでは USB フラッシュドライブにも使用できます。英語の接続手順は、書き込みポートステートメントを省略します。 ボードの回路図とフラッシュガイドを事前に確認し、このワーディングからポートモードを侵入しないでください。 中国語は、英語、ロシア語、ドイツ語の英語のシーケンスに従う一方で、ソースシーケンスを保持します。 中国語版は中国語版PDF5文字を、他の言語では英語PDF5文字をご使用ください。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<!-- rk2118-series:start -->

**RK2118のクイックスタート・シリーズ・1/5**

**RK2118 NPUのクイックスタート、パート1:ハードウェア、接続、シリアルコンソール**

[RK2118 NPU クイックスタート, パート 2: ホスト環境とツールキット2 インストール](/ja/articles/rknn-v250-rk2118-host-environment/)

[RK2118 NPU クイックスタート, パート 3: RT-スレッドと DSP ファームウェア](/ja/articles/rknn-v250-rk2118-firmware/)

[RK2118 NPU クイックスタート, パート 4: モデル変換, USB 入力と推論結果](/ja/articles/rknn-v250-rk2118-model-demo/)

[RK2118 NPU クイックスタート, パート 5: Docker, FAQ と参照](/ja/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

## 1. . 導入事例 {#1-introduction}

このドキュメントは、RKNN-Toolkit2をコンピュータで素早く使用してモデル変換を実行し、Rockchip開発ボードにデプロイする方法に関する初心者のための詳細な導入を提供します。

サポートされているプラットフォーム: RK2118

## 2. . 開発ボードの準備 {#2-prepare-development-board}

この章では、開発ボードをコンピュータに接続する方法を説明し、3つの部分に分けられます。

- ハードウェアチェックリスト

- 開発ボードと接続ツールの紹介

- 開発ボードをコンピュータに接続する

### 2.1 ハードウェアチェックリスト {#21-hardware-checklist}

| ハードウェア | 数量: |
| --- | --- |
| コンピュータ | 1 |
| RK_EVB1_RK2118G_V20の開発板 | 1 |
| USB-Aデータケーブル | 1 |
| USB-Cデータケーブル | 1 |
| RK2118の電源アダプタ | 1 |

注:以下のセクションでは、RK_EVB1_RK2118G_V20開発ボードはRK2118と略しています。

### 2.2 開発ボード入門 {#22-introduction-to-development-board}

・・・ 開発ボード**

![図2-1 RK_EVB1_RK2118G_V20開発ボード](/assets/images/rknn-v250/rk2118/en/p005-figure-01.webp)

図2-1 RK_EVB1_RK2118G_V20開発ボード

![図2-2 RK_EVB1_RK2118G_V20開発ボード](/assets/images/rknn-v250/rk2118/en/p005-figure-02.webp)

図2-2 RK_EVB1_RK2118G_V20開発ボード

2 . 開発ボードとコンピュータを接続するためのデータケーブル**

![図2-3 USB-C USBデータケーブル](/assets/images/rknn-v250/rk2118/en/p006-figure-01.webp)

図2-3 USB-C USBデータケーブル

![図2-4 USB-A USBデータケーブル](/assets/images/rknn-v250/rk2118/en/p006-figure-02.webp)

図2-4 USB-A USBデータケーブル

3。 電源アダプタ**

![図2-5 12V-2A出力付き電源アダプタ](/assets/images/rknn-v250/rk2118/en/p006-figure-03.webp)

図2-5 12V-2A出力付き電源アダプタ

### 2.3 開発ボードをコンピュータに接続 {#23-connect-the-development-board-to-the-computer}

このセクションでは、RK2118開発ボードを例に示す接続プロセスです。

- Ubuntu 18.04、Ubuntu 20.04、またはUbuntu 22.04オペレーティングシステムでコンピュータを用意します。

- 開発ボード上のデータケーブルインターフェースの型と位置は、生産バッチ間で異なる場合がありますのでご注意ください。 提供された回路図または文書を参照して、電源インターフェイスを見つけて、開発ボードの電源アダプタを接続します。

- 電源スイッチをアクティブ化し、開発ボードのシステムが起動するのを待ちます。

- USB Type-Cケーブルを使用して、開発ボードの「SYSTEM DEBUG」ポートをコンピュータに接続します。

- コンピュータ上でシリアル通信ツールを活用し、RK2118の状態を監視します。 例えば、'minicom' アプリケーションを使用してシリアル接続を確立できます。 シリアルポートのバウドレートは1500000 8N1に設定する必要があります。

{% endraw %}
