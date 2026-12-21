---
title: RK3308 のハードウェアバリアント：P2 Pro オーディオ開発の互換性確認
description: V1.1 の比較を使用して、GF および SMIC S バージョン のアクセサリ、ドライブ強度、PMIC 選択および USB コンポーネントを確認します。
excerpt: V1.1 の比較を使用して、GF および SMIC S バージョン のアクセサリ、ドライブ強度、PMIC 選択および USB コンポーネントを確認します。
translation_key: rk3308-hardware-variant-compatibility
slug: rk3308-hardware-variant-compatibility
lang: ja
date: '2026-11-09'
last_modified_at: '2026-12-01'
author: ArmSoM 編集部
category: production
products:
- P2pro
tags:
- Rockchip
- ArmSoM
- ハードウェア設計
image: /assets/hardware-design-series/rk3308-hardware-variant-compatibility-en.svg
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3308 のハードウェアバリアント：P2 Pro オーディオ開発の互換性確認

![読書ガイド](/assets/hardware-design-series/rk3308-hardware-variant-compatibility-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3308系列芯片硬件电路兼容设计与差异化说明_V1.1_20230728_CN.pdf`・V1.1・§1–7

## ピンの互換性は回路を凍結しません {#pin-compatibility-does-not-freeze-the-circuit}

ソースグループ RK3308B/H GF と RK3308B-S/H-S として SMIC の変形. 互換性のあるボールポジションは、関連する回路とソフトウェアの変更を必要としています。 P2 Pro は RK3308B-S を使用しています。これは、設計評価の背景であり、終了する P2 Pro を修正するための指示ではありません。

## 重要な違いは4つあります {#four-important-differences}

| エリア | ソースステートメント | アクション |
| --- | --- | --- |
| 典型的な柵 | §1 ショー 1.0V 対立 0.9V レール用など VDD_LOG とりあえず VDD_CORE | マッチトポロジー、BOM、周波数の電圧表 |
| IOドライブ | GF は 4 つの設定; SMIC に 7 があります。 | 等しいmAのラベルは非均等なクロスバージョン ドライブ;測定によって荷を積まれる波形 |
| PMIC | RK816B-3 GF用; S リファレンス設計用 RK816B-6 | 接尾辞、デフォルトの電圧およびシーケンシングを一緒に点検して下さい |
| USB_EXTR | GF C15 は 133R 1% を使用します。SMIC C15 は NC です | 参照 R1400 は非人口を占めています。その指定子は普遍的なものではありません |

典型的な電圧はフル オペレーション限界ではないです。 セクション4は、参照-circuitのデフォルトとコンポーネントの変更を別々に記述します。 回路図、ポピートされたBOMおよびソフトウェアに一致して下さい。

## IO の電源を一致させて、構成を運転して下さい {#match-io-power-and-drive-configuration}

ソフトウェアドメインの設定前に、実際に接続されているレールを決定します。 任意の抵抗位置は、すべてのブランチがポップアップされるという意味ではありません。 弱いドライブは、遅いエッジとレベルのエラーを引き起こす可能性があります。 過剰なドライブは、オーバーシュートやリングを引き起こす可能性があります。 周辺機器、トレース、シリコンを交換した後に再び実際の負荷をテストします。

## 合併レールには特定の周波数制限があります {#merged-rails-have-specific-frequency-limits}

特定のVDD_CORE/VDD_LOGは、分離された供給を結合しました、§6は1.1Vおよび912MHzまでのGFをリストし、1.0Vおよび816MHzまでのSMIC。 これらの制限は、RK3308 または P2 Pro 以外のトポロジーに属しています。 別々のレール設計やボードの広告頻度でそれらを混同しないでください。

## オーディオ製品を有効にします {#validate-the-audio-product}

P2 Pro を使用して、キャプチャ、再生、ストレージ、ネットワークソフトウェアを確立します。 ハードウェアの変更、テストの可聴周波騒音、同時移動、USBの安定性、風邪のブートおよび中断された回復。 チップのマーキング、BOM、ファームウェア、波形を保存して、リビジョン依存の障害を診断します。

## ソースの図 {#source-illustration}

[![ソースイラスト — rk3308](/assets/hardware-design-series/rk3308-en.webp)](/assets/hardware-design-series/rk3308-en.webp)

英語の原資料に掲載された図です。リファレンス設計を示すもので、ArmSoM ボードの回路図ではありません。

`RK3308 Series Chips Hardware Circuit Compatibility Design and Differentiation Explanation_V1.1_20230728_EN.pdf`・PDF p. 11.11.11

## 製品と開発リソース {#products-and-development-resources}

- **P2 Pro** — [製品ページ](https://www.armsom.org/product-page/p2pro)・[ドキュメント](https://docs.armsom.org/armsom-p2pro)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)

## 続きを読みます {#continue-reading}

- [RK3308 ハードウェア設計シリーズ](/ja/articles/rk3308-hardware-design-series/)
