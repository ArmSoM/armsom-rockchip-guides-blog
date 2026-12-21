---
title: RK3506 の産業用 HMI：CM1 と Forge1 の開発方針を選ぶ
description: 家族のガイドとRK3506J製品の間の境界を尊重しながら、ディスプレイ、ネットワーク、フィールドインターフェイスを計画します。
excerpt: 家族のガイドとRK3506J製品の間の境界を尊重しながら、ディスプレイ、ネットワーク、フィールドインターフェイスを計画します。
translation_key: rk3506-industrial-hmi-hardware
slug: rk3506-industrial-hmi-hardware
lang: ja
date: '2026-11-09'
last_modified_at: '2026-12-01'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- Rockchip
- ArmSoM
- ハードウェア設計
image: /assets/hardware-design-series/rk3506-industrial-hmi-hardware-en.svg
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506 の産業用 HMI：CM1 と Forge1 の開発方針を選ぶ

![読書ガイド](/assets/hardware-design-series/rk3506-industrial-hmi-hardware-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3506 Hardware Design Guide_V1.0_20240904_CN.pdf`・V1.0・§1–5

## シリコンとボードを最初に識別する {#identify-the-silicon-and-board-first}

V1.0のPDFページ3は、RK3506G2とRK3506B/Jを明示的にリストするので、Jは含まれています。 B/Gディレクトリ内のストレージは、ガイド全体をB/Gに制限しません。 ピンアウト、パワー、DDR、ボード接続は、バリアント固有のチェックを要求します。

CM1はモジュールのアプローチによって注文のインターフェイスおよび機械化に適します;Forge1は産業適用プラットホームを提供します。 リスト表示、接触、ネットワーキング、分野コミュニケーション、可聴周波およびエンクロージャの選択の前に条件を囲んで下さい。

## HMIインターフェイスを分割 {#divide-the-hmi-interfaces}

| 機能 | 一緒にレビュー |
| --- | --- |
| ディスプレイとタッチ | ビデオ インターフェイス、タイミング、バックライト、接触コントローラー、ドライバー |
| イーサネット | MAC/PHYの時計、力、調整、コネクター、分離 |
| フィールドコミュニケーション | トランシーバー、分離、終了および接地 |
| オーディオ | レベル、地上ループ、アナログ/デジタルノイズカップリング |
| メンテナンス | シリアルアクセス、プログラミング、バージョン識別、エンクロージャアクセス |

第三章は、MIPI、USB2.0、FlexBus、DSMC、RMII、ストレージおよびオーディオPCB設計を別々にカバーします。 これらの章は、すべてのボードがすべての関数を露出するという意味ではありません。

## 稼働環境のレイアウト {#layout-for-the-operating-environment}

外部コネクタ、保護装置、および機密回路を完全なパスとして見直して下さい。 ESD の部品は適切なリターン道を必要とします; ケーブルの表示、調整装置および可聴周波ルートは非審議の配置を必要とします。 章4-5は、製品認証を終わらない熱とESD/EMIレビュー入力を提供します。

## 試作から展開まで {#from-prototype-to-deployment}

各インターフェイスを単独で検証し、画面の更新、ネットワーク化、フィールドデータ取得を組み合わせます。 起動時間、応答、通信エラー、熱を録音します。 指定した供給範囲内で起動および回復をテストして下さい。 未サポートの工業用グレードラベルは、テストを交換できません。

CM1 では、IO ボード上でソフトウェアと周辺操作を確立します。 Forge1 では、既に実装されているインターフェースを確認します。 カスタムキャリアは、独自の供給、保護、コネクタ検証を要求します。

## ソースの図 {#source-illustration}

[![ソースイラスト — rk3506](/assets/localized/figures/en/eeef761f533f9e46fd1a.webp)](/assets/localized/figures/en/eeef761f533f9e46fd1a.webp)

中国語オリジナル、英語の数字が付属の素材にマッチしない RK3506G EVB EVB の RK3506J/CM1/Forge1。 参照設計、ArmSoM板の回路図ではない。

`RK3506 Hardware Design Guide_V1.0_20240904_CN.pdf`・PDF p. 19. .

## 製品と開発リソース {#products-and-development-resources}

- **CM1** — [製品ページ](https://www.armsom.org/product-page/cm1)・[ドキュメント](https://docs.armsom.org/armsom-cm1)
- **Forge1** — [製品ページ](https://www.armsom.org/armsom-forge1)・[ドキュメント](https://docs.armsom.org/armsom-forge1)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)


## 続きを読みます {#continue-reading}

- [RK3506 ハードウェア設計シリーズ](/ja/articles/rk3506-hardware-design-series/)
