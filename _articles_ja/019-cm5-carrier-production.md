---
title: ArmSoM CM5 キャリアボード設計：Raspberry Pi の試作から製品へ
description: CM5 キャリアボードの設計で確認すべき信号品質、放熱、電源、リビジョン管理を整理します。
translation_key: 019-cm5-carrier-production
slug: cm5-carrier-production
date: 2026-10-14
author: ArmSoM 編集部
category: production
products:
- CM5
tags:
- CM5
- RK3576
- キャリアボード
- 製品化
keywords: ArmSoM CM5のキャリアの設計、RK3576のproductization
last_modified_at: '2026-12-01'
lang: ja
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# ArmSoM CM5 キャリアボード設計：Raspberry Pi の試作から製品へ

![CM5製品化パス](/assets/019-cm5-production.svg)

CM5 は RK3576 を搭載した 55 × 40 mm のコンピュートモジュールです。製品開発の期間を短縮できますが、キャリアボード側では電源シーケンス、高速配線、コネクターの選定、放熱経路、製造検査を設計・検証する必要があります。

## 立ち上げの順序 {#bring-up-order}

まずは電源レールとシリアルコンソールから始めます。一度に 1 つの高速インターフェイスを追加し、負荷がかかっている状態で USB、PCIe、カメラ、ディスプレイ、イーサネットを検証します。改訂されたピン マップを保持します。 Raspberry Pi 回路図を信号名だけでコピーしないでください。

```bash
uname -a
cat /proc/device-tree/model
dmesg | grep -iE 'pcie|usb|dwc3|eth|drm'
```

ArmSoM は CM5 v1.2 の 21 番ピンに関する問題が v1.3 で修正されたと案内しています。量産資料ではモジュールのリビジョンを固定し、影響する信号配線を検証してください。

## そのまま差し替えられるとは限らない理由 {#why-it-is-not-a-drop-in}

モジュールには RK3576 の演算機能と資料に記載された CSI／PCIe／USB リソースがありますが、実際のコネクター構成と電気的な動作はキャリアボードの設計によって決まります。Jetson Nano のキャリアボードの前提条件、CUDA への依存、起動ツールをそのまま流用することはできません。

## 参考資料 {#references}

- [CM5 の製品資料](https://docs.armsom.org/armsom-cm5)
- [CM5-IO キャリアボード](https://docs.armsom.org/armsom-cm5-io)
- [RK3576の概要](https://docs.armsom.org/blog/rk3576-sbc)

## 公開前の確認 {#pre-publication-check}

- [ ] モジュール リビジョンとピン マップをフリーズします。
- [ ] 信号品質、熱設計、EMC の検証担当と責任範囲を明確にします。
- [ ] キャリアボード上で復旧手順と工場での書き込み手順を検証します。

<!-- hardware-design-series expansion -->

![読書ガイド](/assets/hardware-design-series/cm5-carrier-production-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3576_Hardware_Design_Guide_V1.1_20240528_CN.pdf` · V1.1 · §2.1、§2–3

## コネクタを配置する前に信号を割り当てます {#allocate-signals-before-placing-connectors}

要件ごとに、機能、信号、モジュールのピン、電源ドメイン、ソフトウェア設定、検証方法を記録します。カメラには CSI データだけでなく、制御、クロック、リセット、電源も必要です。ディスプレイではタッチ入力、バックライト、電源投入順序も検討します。コネクターの形が同じでも、電気的な互換性があるとは限りません。

RK3576 の設計ガイドはチップの制約、CM5 の資料はモジュールの機能範囲、キャリアボードの回路図は実際の接続を定義します。モジュールに実装済みの DDR やコア電源回路を重複して設計しないでください。Raspberry Pi から移行する場合は、外形だけで直接交換できると判断せず、ピン割り当て、電源、機構、ドライバー、OS イメージを確認する必要があります。

## 4 つのデザイン成果物 {#four-design-deliverables}

| 成果物 | 答えなければならない質問 |
| --- | --- |
| ピン割り当て | マルチプレクサの競合、予約ピンの誤用、または電圧の不一致はありますか? |
| 電力バジェット | モジュールと周辺機器のピーク負荷と起動はカバーされていますか? |
| PCB の制約 | 各インターフェイスにはどのようなインピーダンス、長さの予算、基準面、およびコネクタが適用されますか? |
| テストマトリックス | 起動、回復、発熱、同時実行性、電力損失はどのようにテストされますか? |

原資料の第 2～3 章は設計レビューの枠組みとして利用できますが、各数値は対象のインターフェースと配線構成に合わせる必要があります。リファレンスボードのチャネル全体の許容値をすべてキャリアボードに割り当てないでください。モジュール、基板間コネクター、ケーブルも、その許容値の一部を消費します。

## エンクロージャへのデザインのリカバリ {#design-recovery-into-the-enclosure}

機構設計を確定する前に、シリアル接続、復旧用の操作部、書き込み端子へのアクセス方法を決めます。組み立て後の製品にも、管理された復旧手段を残してください。まず動作確認済みのモジュールと IO ボードでイメージを検証し、その後、同じモジュール、イメージ、周辺機器を新しいキャリアボードに移します。

初回起動後は、USB のホットプラグ、ストレージ、表示設定の変更、カメラを個別に検証し、その後、実際の用途を想定した負荷で組み合わせます。成功時のスクリーンショットだけでなく、障害、電源条件、周囲温度も記録してください。

## プロトタイプからパイロット生産への移行 {#move-from-prototype-to-pilot-production}

モジュールのリビジョン、部品表、コネクターの型番、基板の層構成、OS イメージを固定します。各個体のシリアル番号と検査結果を記録してください。起動成功、インターフェース動作、継続負荷での安定性は、それぞれ別の検査項目として扱います。モジュールのリビジョンや周辺機器を変更した場合は、影響する検査を再評価します。

CM5 の演算機能とメモリーを活用すれば、独自のインターフェース、筐体、アプリケーションの設計に集中できます。ただし、すべての他社製キャリアボードとの互換性を保証するものではなく、本記事もハードウェアの検証完了を示すものではありません。

## ソースの図 {#source-illustration}

[![ソースイラスト — rk3576](/assets/hardware-design-series/rk3576-en.webp)](/assets/hardware-design-series/rk3576-en.webp)

英語の原資料に掲載された図です。リファレンス設計を示すもので、ArmSoM ボードの回路図ではありません。

`RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf` · PDF p. 22.

## 製品と開発リソース {#products-and-development-resources}

- **CM5** — [製品ページ](https://www.armsom.org/cm5)・[ドキュメント](https://docs.armsom.org/armsom-cm5)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)
