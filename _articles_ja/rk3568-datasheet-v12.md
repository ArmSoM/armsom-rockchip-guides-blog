---
title: 'RK3568データシートV1.2 説明: インターフェイス、制限、ArmSoM Sige3 プロジェクト'
description: ゲートウェイ、ディスプレイ、およびコンパクトなビジョンプロジェクトをRK3568 CPU / NPU、メディア、共有PCIe / SATA / USBリソースと電気限界、Sige3を使用して開発開始点として使用。
excerpt: ゲートウェイ、ディスプレイ、およびコンパクトなビジョンプロジェクトをRK3568 CPU / NPU、メディア、共有PCIe / SATA / USBリソースと電気限界、Sige3を使用して開発開始点として使用。
translation_key: rk3568-datasheet-v12
slug: rk3568-datasheet-v12
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- ArmSoM
image: /assets/datasheet-series-20261110/rk3568-datasheet-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

タスク重視のガイドでは、キー仕様、制限、元の図をソースに説明しています。 ページごとの翻訳や、完全ピン/登録マニュアルではありません。 ベンダー例はArmSoM測定ではありません。 実際のボードのリビジョン、スキーマティック、SDK/BSP、カーネル、およびドライバを実際に適用する前にチェックし、この記事では新しいハードウェア検証が行われなかった。

**主なソース:** `Rockchip RK3568 Datasheet V1.2-20210601.pdf`·PDF 62ページ.

## ワークロードで始まり、インターフェイスを割り当てます {#start-with-the-workload-then-allocate-interfaces}

RK3568は、4つのCortex-A55のコア、専用メディアエンジンと幅広い組込みインターフェースを組み合わせたものです。 ネットワーク、ディスプレイ、ストレージ、およびインフェレンスリソースを一緒に割り当てます。 ArmSoM 文書は、RK3568B2 ボードとして Sige3 を識別します。この古い RK3568 V1.2 データシートは、建築的参考書です。 Sige3 のドキュメントに対して B2 リビジョン、組み込みメモリ、および露出したインターフェイスを確認してください。



[![RK3568ベンダーブロック図](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

*RK3568 ベンダーブロック図 — オリジナル英語図 `Rockchip RK3568 Datasheet V1.2-20210601.pdf`、PDF p。 日 時 分



## デザインを導く指定 {#specifications-that-guide-the-design}

| ブロック | ソース仕様 | デザインインプリケーション |
| --- | --- | --- |
| CPU | 4× Cortex-A55;ARMv8;ネオンおよびTrustZone | 予算の申込み、コミュニケーションおよび媒体のスケジューリングは別に分けます |
| NPU | までの流れ 1 TOPS; INT8/INT16/FP16/BFP16 | オペレータ、量子化およびツールチェーンのサポートをチェックします。 TOPSはフレームレートを予測しません |
| GPU | Mali-G52 1-Core-2EE; OpenGL ES 1.1/2.0/3.2、OpenCL 2.0、Vulkan 1.1 | 利用可能な API はイメージとドライバーに依存します。 |
| メモリ | 32ビット; DDR3/DDR3L/DDR4/LPDDR3/LPDDR4/LPDDR4X;8GB までのアドレス | メモリタイプは代替品です。アドレス制限は、ボードの容量ではありません |
| 映像ビデオ | H.264/H.265 は 4096×2304@60fps までの解読を解除します。 1920×1080@60fps でエンコーディング | Codec の制限は同時マルチストリームスループットを確立しません |
| カメラ | MIPI CSI 1×4レーンまたは2×2レーン;2.5Gbps/車線まで | マッチセンサー、コネクター、時計、力およびドライバー |
| イーサネット | 2 MACs;ギガビットRGMIIか速いイーサネットRMII | MACは、PHY、磁気、および適切なルーティングを必要とします |

最大CPU/GPU周波数は、PDF pで`TBD`のままです。 56.56.(昭和36年) 別の製品に広告される頻度は、このデータシートの結論として差し込む必要はありません。 一部の機能は、製品構成やサードパーティのライセンスに依存します。

## SATA、USB、PCIeは、合計が加算されません。 {#sata-usb-and-pcie-are-not-additive-totals}

16–17ページでは、マルチPHYリソースの3つの定義を行います。 ボードを選択するか、キャリアを設計する前に同時に動作しなければならないパスを描画します。

| リソース | そのリソース内の代替関数 |
| --- | --- |
| マルチPHY0 | USB3.0 OTG/SATA0 |
| マルチPHY1 | USB3.0 ホスト/SATA1/QSGMII/SGMII |
| マルチPHY2 | PCIe2.1/SATA2/QSGMII/SGMII |
| 別のPCIe3.0 PHY | 2車線; 1×x2または2×x1のコントローラーの整理 |

速いUSB、SATAのデータディスクおよびPCIeの拡張を必要とする設計は各パスおよび装置通りPHYモードの物理的接続を点検しなければなりません。 チップに存在するインターフェースは、Sige3 ですべての組み合わせが露出されているという意味ではありません。

## 3つの便利なアプリケーション・ディレクション {#three-useful-application-directions}

**設備ゲートウェイと軽量サービス** 分離取得、プロトコル変換、バッファリング、管理インターフェイス。 パケットロスを検証し、パワーロスの回復と複数のサービスを実行する前に、書き込みを持続可能にする。 設置場所のフィールドバストランシーバーと絶縁を選択します。

**情報ディスプレイとオペレータ端末。** HDMI、MIPI DSI、LVDS、eDP、RGB、EBCはいくつかの表示パスを提供します。 ソースは3つの同時表示をリストしますが、LVDSはデュアルMIPIモードでは利用できません。 解像度だけでは不十分です:タイミング、タッチ、回転、平面、レンダリングバックエンドをチェックします。

**正確なエッジビジョン。** キャプチャ、サイズ変更、カラー変換、NPU推論とパイプラインとしてのレポートをテストします。 成功したPC側の輸出は、すべてのオペレータがボード上で加速することを証明しません。 エンドツーエンドレイテンシ、CPUフォールバック、フレームを1つの推論ステップではなく測定します。

## 電気・熱境界 {#electrical-and-thermal-boundaries}

実際の供給に合わせるGPIO構成が必要です。 マッチングコネクタ形状は、1.8Vと3.3V信号を交換できません。 ソースは0〜80°Cの周囲動作をリストします。その熱支部は125°C未満の接合温度を必要とします。 周囲温度と接合温度は異なる量であり、組み立てられた製品のための産業評価を確立しません。

熱抵抗図は、指定された参照PCBシミュレーション/環境を使用します。 エンクロージャ、拡張板および熱パッドによって、熱テストのワークロードおよび回転を再度測定して下さい。 USBデバイス、ストレージ、および電源予算の表示を含みます。

## 再現性のあるSige3評価 {#a-reproducible-sige3-evaluation}

ボードのリビジョン、イメージチェックサム、カーネル、デバイスツリー、ドライバ、アプリケーションのバージョンを記録します。 コールドブート、個々のインターフェイス、熱安定化および予期しない力の損失の回復の後の結合された負荷、操作をテストして下さい。 Sige3はRK3568B2の開発の開始点です;結果は別のRK3568板を自動的に修飾しません。


## 製品と開発リソース {#products-and-development-resources}

- **Sige3** — [製品](https://www.armsom.org/sige3)・[ドキュメント](https://docs.armsom.org/armsom-sige3)


## さらなる読書 {#further-reading}



<!-- datasheet-series-20261110 -->

## データシートシリーズとオリジナルPDF {#datasheet-series-and-original-pdf}

- [RK3568の概要](/ja/articles/rk3568-datasheet-v12/)
- [RK3568 パッケージとピン:全636ボール代](/ja/articles/rk3568-package-pin-reference/)
- [RK3568アーキテクチャ:DDR、ディスプレイ、共有PHY](/ja/articles/rk3568-architecture-phy-resource-planning/)
- [RK3568電気・熱ガイド:供給、I/Oおよび熱抵抗](/ja/articles/rk3568-electrical-power-thermal/)
- [PDFファイルのダウンロード](/assets/datasheet-series-20261110/Rockchip-RK3568-Datasheet-V1.2-20210601.pdf)


<!-- datasheet-related-20261110 -->
## その他のチップデータシート {#other-chip-datasheets}

これらのリンクは、クロスプラットフォームの読み取りをサポートし、電気条件とピンは交換できません。

- [RK3506B](/ja/articles/rk3506b-datasheet-v10/)
- [RK3576](/ja/articles/rk3576-datasheet-v10/)
- [RK3588](/ja/articles/rk3588-datasheet-v14/)
- [RK3528](/ja/articles/rk3528-datasheet-v10/)
- [RK730](/ja/articles/rk730-audio-codec-design/)
