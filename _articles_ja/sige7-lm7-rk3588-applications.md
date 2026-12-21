---
title: Sige7とLM7:試作から製品までの6つのRK3588アプリケーションパス
description: Sige7とLM7:試作から製品までの6つのRK3588アプリケーションパス。 仕様、統合ガイダンス、および応用アイデアを記述しました。
excerpt: Sige7とLM7:試作から製品までの6つのRK3588アプリケーションパス。 仕様、統合ガイダンス、および応用アイデアを記述しました。
translation_key: sige7-lm7-rk3588-applications
slug: sige7-lm7-rk3588-applications
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- AIM7
- Sige7
- LM7
- Rockchip
- ArmSoM
image: /assets/rk3588/sige7.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Sige7とLM7はRK3588を共有していますが、異なる開発ルートをサポートしています。 Sige7は、アプリケーションを実行するための既製のポートを備えたSBCです。 LM7はカスタムベースボード用のLGAモジュールです。 性能は異なるため、性能は異なる。

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

## フォームファクターを最初に選択する {#choose-the-form-factor-first}

| おすすめ | 開始ポイント | 主な業務 |
|---|---|---|
| ネットワーク、表示、SSDをすぐに接続 | Sige7 | 画像、周辺機器、アプリケーション検証 |
| 注文のエンクロージャおよびコネクター | LM7 マッチング開発キット | ベースボード、アセンブリおよびシステム設計 |
| 取り外し可能なモジュール | マッチングキャリア付きAIM7 | コネクター、ピンアウトおよびキャリアの検証 |

Sige7 のドキュメントは、ネットワーク/ストレージ重いタスクを評価するために便利なデュアル 2.5GbE と PCIe 3.0 x4 M.2 スロットをリストします。 LM7はカスタムベースボードの作業のための45×50mmフットプリントを備えた506ピンLGAモジュールとして文書化されています。 インターフェイス仕様は、エンドツーエンドのスループット保証ではありません。

## 1. . ローカルストレージと機器のデータハブ {#1-local-storage-and-equipment-data-hub}

SSD とネットワークデバイスを Sige7 に接続して、ファイルサービス、アーカイブ、またはエッジキャッシュを行えます。 実際のファイルプロトコル、ファイルサイズ、クライアントの通貨と持続的な書き込みをテストします。イーサネットリンクレートはコピー速度ではありません。 複数のドライブはコントローラー、力および冷却の検討を必要とします; 1つのM.2スロットは完全なNASの設計ではないです。

## 2. . マルチカメライベント解析 {#2-multi-camera-event-analysis}

業務に必要な速度、プリプロセスおよびインフェールでビデオ、サンプルフレームをキャプチャまたは受信し、その後、レビューのためのイベントを保持します。 カメラ、デコード、メモリ、NPU、ストレージが共同でストリーム容量を決定します。 抗議されたカメラのカウントを誘発するのではなく、通貨、ロギングフレーム、温度を追加する前に、1つのストリームを検証します。

## 3. . 展示ターミナルと看板 {#3-exhibition-terminals-and-signage}

ビデオ、Web UI、ローカルコンテンツ管理を組み合わせる アップデートとパワー損失の回復を追加する前に、画面、タッチ入力、フォーマット、自動起動を検証します。 チップHDMI入力サポートは、選択したボードがキャプチャコネクタを露出しないことを意味します。入力と出力を別々にチェックします。

## 4. . 産業ビジョン支援 {#4-industrial-vision-assistance}

制御された照明およびカメラの位置を使って、分類、カウントするか、または出現の点検を評価して下さい。 結果を表示し、オペレータに送信するか、またはビジネスシステムに送信する。 受諾には、誤った警報、ミス、全レイテンシ、難易度のサンプルが含まれます。 安全・検査認証の要求ではなく、開発方向です。

## 5. .. ロボット高レベルコンピューティング {#5-robot-high-level-computing}

RK3588 は、認識、地図、タスクの計画を専用のモーションコントローラーと一緒に使用します。 モーターループと安全保護は、適切な制御システムに属しています。通常のLinuxスケジューリングは、非リアルタイムの保証ではありません。 電池の電力、ジッタ、熱設計およびカメラの同時性を点検して下さい。

## 6. .. カスタム商用端末 {#6-custom-commercial-terminals}

![ArmSoM LM7 LGAモジュール](/assets/rk3588/lm7.webp)

アプリケーションが機能したら、LM7はエンクロージャ、専門ポートおよび生産テスト ポイントのまわりで設計されている基板を支えることができます。 電力シーケンシング、ルーティング、製造性、はんだ付け/作業とプログラミングを計画する。 LM7 の文書は 4V±5% モジュールの供給を規定します: Sige7 のボードレベルの電力整理を LM7 に直接転送しません。

## 試作から生産まで {#from-prototype-to-production}

ハードウェアのリビジョン、イメージ、カーネル、モデル、ランタイムをフリーズします。 回復エントリ、シリアル番号、ログ、更新を定義します。 意図された周囲条件および実質の負荷の下で最終的なエンクロージャを修飾して下さい。 未処理の費用、電力、寿命の優位性が要求されず、各製品の温度範囲は独自のハードウェア参照を必要とします。

## シリーズ・製品リンク {#series-and-product-links}

- [RK3588 説明: 8 CPU コア、6 TOPS NPU および高速拡張](/ja/articles/rk3588-chip-guide/)
- [AIM7 は、Jetson Nano/Orin の代替手段として:ハードウェアレビューと RKNN 移行](/ja/articles/aim7-jetson-nano-orin-alternative/)
- [RK3588データシート V1.4:ダウンロード、ブロック図、パッケージおよび電気ガイド](/ja/articles/rk3588-datasheet-v14/)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)・[Sige7](https://docs.armsom.org/armsom-sige7)・[LM7](https://docs.armsom.org/armsom-lm7)

## 参考資料 {#references}

- [RockchipRK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://docs.armsom.org/armsom-lm7)
- [NVIDIA Jetson モジュール](https://developer.nvidia.com/embedded/jetson-modules)
- [RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
