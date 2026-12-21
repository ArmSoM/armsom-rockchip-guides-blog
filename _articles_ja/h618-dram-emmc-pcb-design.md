---
title: H618 DDRとeMMC:テンプレート、インピーダンス、PCBレビュー
description: H618 DDRとeMMC:テンプレート、インピーダンス、PCBレビュー — ソースベースの回路の制約、パラメータ、検証。
excerpt: H618 DDRとeMMC:テンプレート、インピーダンス、PCBレビュー
translation_key: h618-dram-emmc-pcb-design
slug: h618-dram-emmc-pcb-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- H618
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/06e838e3ca268dff118d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# H618 DDRとeMMC:テンプレート、インピーダンス、PCBレビュー

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

**設計V1.0 §1.5–1.6の§2.1–2.5; PDF 9–10、14–16; PCBのチェックリストV1.0**

## メモリ構成を最初に修正 {#fix-the-memory-configuration-first}

ガイドは、DDR4、DDR3/3L、LPDDR3およびLPDDR4、単一の32ビットチャネル、2つの破片は4GBまで選択し、リストします。 テンプレートを実際の部分やファームウェアにマッチさせます。 ソースは、SoCとDRAM ZQピンで240Ω、1%プルダウンを指定します。 8ビットのデータグループを交換するとき、関連するDQMと差分DQSを交換してください。 4層の基準は、4/4milトップエスケープと8/16mil内部列を経由して使用しています。 ボードの厚さの変更は、テンプレート参照ジオメトリを保存する必要があります。

## DDRルーティングとパスを返す {#ddr-routing-and-return-paths}

最上位の信号参照連続的なGND;底信号は連続的なVCC-DRAMを参照します。 CK/DQSは100Ω差分で、4層設計の内径ルーティングに90Ω許容;チェックリストは別途100Ω±10%を状態にしているので、選択したテンプレートに対してこれを解決します。 差動信号を他のネットから 4W に、シングルエンドトレース 50Ω 2W 間隔で、4W よりもはるかに Vref を離れた。 フライバイの例では、SoCクロックと最速デバイスで100Ωを横断2.2pFを使用します。 CK/CS は 4 つの装置の上に、アドレス/制御が飛ぶままに、Tee を使用します。 ピン近くの小さなコンデンサーを経由して、優先的に供給し、地面にすべてのデコープラーを与えます。

## eMMCは長さの一致以上を必要とします {#emmc-needs-more-than-length-matching}

CMDからVCC-PCへのCLKおよび10kΩの33Ωを使用して下さい。 同じレールからSoC GPIOドメインとeMMC VCCQを供給します。 NC/RFU は、ルーティングの利便性を決して接続しません。 テキストは、完全なピンリストなしでeMMC5.0ピンを接地しました:実際のデバイスデータシートを参照してください。 ルーティングは、CLK ≤300mil、50Ωおよび≥2Wの間隔への≤2000mil、D0-D7/DSの不一致です;保護されたCLK/DSはまたは≥3Wを提供します。 VCC/VCCQの幅は層の変更の少なくとも2つのビアが付いている≥12milです。 速度を高速にするためのポイントツーポイント; eMMC のデュアルレイアウトチェーンエンドで、ブランチを最小限に抑えます。


## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![H618 DDRとeMMC:テンプレート、インピーダンス、PCBレビュー・H618-デザイン・PDF 14](/assets/localized/figures/en/06e838e3ca268dff118d.webp)](/assets/localized/figures/en/06e838e3ca268dff118d.webp)

[![H618 DDRとeMMC:テンプレート、インピーダンス、PCBレビュー・H618-デザイン・PDF 15](/assets/localized/figures/en/0558d80da1c681e75540.webp)](/assets/localized/figures/en/0558d80da1c681e75540.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [H618 最小システム: AXP313A、24MHz クロックとブート選択](/ja/articles/h618-power-clock-boot-design/)
- [H618 インターフェイス: USB、HDMI、イーサネットおよびESD レイアウト](/ja/articles/h618-interfaces-esd-layout/)
- [H618 立ち上げ・安定性:書き込み、DDRおよび故障分離](/ja/articles/h618-bringup-stability-validation/)
- [H618・シリーズ指数](/ja/articles/h618-hardware-design-series/)
