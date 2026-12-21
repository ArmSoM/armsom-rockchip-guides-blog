---
title: RK3528データシートV1.0:ArmSoM Sige1でメディアと軽量のLinuxプロジェクト
description: RK3528 CPU、ビデオ、ディスプレイ、ストレージ、USB / PCIeのトレードオフを、実用的なSige1評価計画で理解します。
excerpt: RK3528 CPU、ビデオ、ディスプレイ、ストレージ、USB / PCIeのトレードオフを、実用的なSige1評価計画で理解します。
translation_key: rk3528-datasheet-v10
slug: rk3528-datasheet-v10
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige1
tags:
- RK3528
- ハードウェア設計
- ArmSoM
image: /assets/datasheet-series-20261110/rk3528-datasheet-p14.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

タスク重視のガイドでは、キー仕様、制限、元の図をソースに説明しています。 ページごとの翻訳や、完全ピン/登録マニュアルではありません。 ベンダー例はArmSoM測定ではありません。 実際のボードのリビジョン、スキーマティック、SDK/BSP、カーネル、およびドライバを実際に適用する前にチェックし、この記事では新しいハードウェア検証が行われなかった。

**主なソース:** `Rockchip RK3528 Datasheet V1.0-20230522.pdf`·PDF 28ページ.

## RK3528が何をするのか {#what-rk3528-is-intended-to-do}

V1.0データシートは、IPTV、OTT、マルチメディア機器用のRK3528を位置付けています。 四Cortex-A53コアは、専用のブロックプロセスビデオとグラフィックスを実行しながらアプリケーションとネットワークを実行します。 ArmSoM は、Sige1 の RK3528 を検証します。, 有用なソフトウェア評価の開始点. チップブロック図は、Sige1に装着したコネクタのリストではありません。



[![RK3528ベンダーブロック図](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)

*RK3528 ベンダーブロック図 — オリジナル英語図 `Rockchip RK3528 Datasheet V1.0-20230522.pdf`、PDF p。 日 時



## 仕様と境界 {#specifications-and-their-boundaries}

| アイテム | ソース情報 | 選択チェック |
| --- | --- | --- |
| CPU / GPU | 4× Cortex-A53;マリ450;OpenGL ES 1.1/2.0、OpenVG 1.1 | 現代のVulkanアプリケーションとの互換性を確立しません |
| メモリ | 32ビット; DDR3(L)/LPDDR3/DDR4/LPDDR4 (4X); 4GB アドレス | 実際の容量とタイプは、ボードに依存します |
| eMMC | eMMC 5.1、HS400、CMDのキュー | コントローラー機能がフラッシュライト速度を維持しない |
| デコード | H.264/H.265/AVS2 4K×2K@60fpsまで | マッチ形式、プロファイル、ビット深さ、プレーヤーパス |
| エンコーダ | H.264/H.265 1920×1080@60fps JPEGエンコーディング | カメラ入力とドライバーサポートを別々に検証 |
| ディスプレイ | HDMI 2.0b;CVBS 480i/576i;HDR10、HLGの鮮やかなHDR | モニター、カラーフォーマット、帯域幅、ソフトウェアを組み合わせて検証 |
| 通信ネットワーク | ギガビットMACと高速イーサネットMAC / PYリソース | Sige1コネクターおよび回路図を指示して下さい |

このデータシートは、NPU クレームの基準はありません。 Sige1はRKNN NPU認定プラットフォームとしてここに提示すべきではありません。 CPU 上でアルゴリズムを実行すると、専用の NPU 加速とは異なる。

## USBとPCIeリソースのどちらを選ぶか {#choosing-between-usb-and-pcie-resources}

注意点 p. 13 は 2 つの組合せを与えます: `1× USB2 Host + 1× USB2 OTG + PCIe`、か `1× USB2 Host + 1× USB3.0`。 USB3 と PCIe を独立した同時リソースとして予算を負わない。 USBカメラ、外部ディスク、または拡張コントローラーの場合、最初にルーティングしてBSP PHY設定を2秒チェックします。

PCIe2.1セクションでは、ベース仕様の改訂3.0も言及していますが、2.5/5.0Gbpsの単一レーンレートをリストします。 こちらの不備は、8.0Gbps PCIe Gen3のサポートとして解釈されるものではありません。

## 3 Sige1 プロジェクト指示 {#three-sige1-project-directions}

**デジタルサイネージと情報端末:** 代表的なメディアを選択し、ハードウェアのデコード、字幕構成、回転および音声/ビデオ同期を確認します。 それからテストオフラインの再生、更新ロールバックおよびスケジュールされた回復。 最大デコード解像度は、同じアプリケーションで複雑なブラウザアニメーションを円滑に保証しません。

**ローカルメディアと軽量サービス:** ファイル共有、機器ダッシュボード、再生管理の評価。 ネットワーク、ストレージ、プロトコルのオーバーヘッドを別々に測定します。 ディスク全体、破損したファイルと電源損失の動作を定義します。 長期的信頼性の証拠ではなく、転送速度1本で処理する。

**デバイス通信と教育:** ボード上に露出したように文書化されたインターフェイスのみを使用します。 周辺機器を接続する前に電圧と多重化をチェックします。 サービス管理、ログの回転、 watchdog および更新を含んで下さい従って Linux 装置は維持可能まま。

## メディアクレームで条件を保ちましょう {#keep-the-conditions-with-media-claims}

どのプロファイル、ビット深さ、コンテナも、コーデックのサポートは、ほとんどすべてのプロファイル、ビット深さ、およびコンテナを暗示しません。 メディアのプロパティ、プレーヤーのバージョン、デコードデバイス、CPU負荷、フレーム、温度、再生時間をまとめて記録します。 エンコーディングのために、ビットレート制御、レイテンシー、画像の品質も検討します。

HDMIセクションは文字通り`10.2bps`の帯域幅を提供し、そのコンテキストに矛盾します。 この記事では、その文から欠落したユニットや派手な出力機能を供給するのは無声ではありません。 正式な仕様と選択した出力モードを随時更新。

## 電力、温度および修正点検 {#power-temperature-and-revision-checks}

いくつかの電気限界は`TBD`、`NA`温度フィールドとです。熱支部は125°Cの下の接合温度を別に要求します。 値が制限されていない動作ではなく、接合温度は周囲温度ではありません。 基板の必要な供給を選択し、エンクロージャを確定する前に、持続負荷の下で冷却を検証します。

Sige1 のリビジョン、イメージ、カーネル、ドライバーのバージョンを録音し、それぞれテスト表示、ネットワーク化、ストレージをテストし、同時実行します。 RK3528ハードウェア設計の記事は回路図とPCBルールをカバーしています。このガイドは、データシートの選択と検証の質問に変わります。


## 製品と開発リソース {#products-and-development-resources}

- **Sige1** — [製品](https://www.armsom.org/sige1)・[ドキュメント](https://docs.armsom.org/armsom-sige1)

<!-- datasheet-series-20261110 -->

## データシートシリーズとオリジナルPDF {#datasheet-series-and-original-pdf}

- [RK3528の概要](/ja/articles/rk3528-datasheet-v10/)
- [RK3528アーキテクチャ:メモリ、4Kビデオと共有PHY](/ja/articles/rk3528-architecture-memory-media/)
- [RK3528 パッケージとピン: 401 ボールの割り当て](/ja/articles/rk3528-package-pin-reference/)
- [RK3528電気・熱ガイド:供給、I/Oおよび熱抵抗](/ja/articles/rk3528-electrical-power-thermal/)
- [PDFファイルのダウンロード](/assets/datasheet-series-20261110/Rockchip-RK3528-Datasheet-V1.0-20230522.pdf)


<!-- datasheet-related-20261110 -->
## その他のチップデータシート {#other-chip-datasheets}

これらのリンクは、クロスプラットフォームの読み取りをサポートし、電気条件とピンは交換できません。

- [RK3506B](/ja/articles/rk3506b-datasheet-v10/)
- [RK3576](/ja/articles/rk3576-datasheet-v10/)
- [RK3588](/ja/articles/rk3588-datasheet-v14/)
- [RK3568](/ja/articles/rk3568-datasheet-v12/)
- [RK730](/ja/articles/rk730-audio-codec-design/)
