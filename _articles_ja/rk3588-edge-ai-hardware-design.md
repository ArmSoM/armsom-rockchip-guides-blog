---
title: RK3588 のエッジ AI ハードウェア：電源・冷却・拡張を一体で設計
description: RK3588 ハードウェアガイドを使用して、AI プロトタイプを検証可能な製品にレビューフレームワークとして変えます。
excerpt: RK3588 ハードウェアガイドを使用して、AI プロトタイプを検証可能な製品にレビューフレームワークとして変えます。
translation_key: rk3588-edge-ai-hardware-design
slug: rk3588-edge-ai-hardware-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- Rockchip
- ArmSoM
- ハードウェア設計
image: /assets/hardware-design-series/rk3588-edge-ai-hardware-design-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3588 のエッジ AI ハードウェア：電源・冷却・拡張を一体で設計

![読書ガイド](/assets/hardware-design-series/rk3588-edge-ai-hardware-design-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3588 Hardware Design Guide-CN-V1.3-20230213.pdf`・V1.3・§2–5

## アプリケーション負荷を最初に定義する {#define-the-application-load-first}

エッジデバイスはモデルよりも多く動作します。 キャプチャ、プリプロセッシング、NPUインフェレンス、ディスプレイ、ネットワークおよびストレージはリソースの競合をします。 ハードウェアを選択する前に入力カウント、解像度、レイテンシー、動作時間、周囲温度を指定します。 下のシナリオはArmSoMのベンチマークではなく、計画例です。

V1.3ガイドは、第2章のスキーマをカバーし、第4章と第5章のESD/EMIの熱設計。 EVB値とベンダーの熱シミュレーションは、AIM7、Sige7、またはLM7の結果を測定しません。

## ワークロードをテストに翻訳する {#translate-workloads-into-tests}

| シナリオ | 主なリソース | 観察する |
| --- | --- | --- |
| 外観検査 | カメラ、メモリ、NPU、ネットワーク | ドロップされたフレーム、エンドツーエンドのレイテンシー、供給の一時的なもの |
| マルチメディアターミナル | 解読、表示、可聴周波、接触 | ディスプレイの組み合わせ、温度、長期安定性 |
| 取得装置 | ネットワーク、ストレージ、外部IO | 持続的な書き込み、パワーロスと回復 |

基板、周辺起動ピーク、コンバージョンロスを予算に。ケーブルとコネクタの電圧低下を確認してください。 プロセッサの典型的な力は完全なプロダクト供給の評価ではないです。 異なる規制当局トポロジーから番号を混入しないでください。

## 冷却は機械設計で属します {#cooling-belongs-in-mechanical-design}

ヒートソースからヒートシンク、エンクロージャ、周囲へのパスを定義します。 インターフェイス材料、圧力、絶縁材および気流を点検して下さい。 クローズドエンクロージャはオープンベンチと異なる。 周囲温度とチップの温度、周波数、推論遅延およびフレーム損失をピーク結果ではなく、時間をかけてログします。

保護がアクティブかどうかを投げるログが表示されます。 落下性能は熱伝達および力をチェックすることを必要とします; 不満の保護はよりよいベンチマークへの健全なルートではないです。

## ArmSoM開発パスを選択する {#choose-an-armsom-development-path}

AIM7、Sige7、LM7をドキュメント化された機械工とインターフェイスから評価。 エンクロージャかキャリアを凍らせている前にモデル、ビデオ パイプラインおよび周辺機器を造ります。 ジェットソンマイグレーションは、CUDAの依存関係とモデル展開の別々の評価を必要とします。同様のフォームファクターはソフトウェアの互換性を確立しません。

ハンドオーバーには、インターフェイス構成、BSP、モデルバージョン、ケーブル、およびサステナブルロードレコードが含まれる必要があります。 クレームは、実際にテストした設定のみに適用されるべきです。

## ソースの図 {#source-illustration}

[![ソースイラスト — rk3588](/assets/hardware-design-series/rk3588-en.webp)](/assets/hardware-design-series/rk3588-en.webp)

英語の原資料に掲載された図です。リファレンス設計を示すもので、ArmSoM ボードの回路図ではありません。

`RK3588 hardware design guide-EN-V1.3-20230213.pdf`・PDF p. 25. .

## 製品と開発リソース {#products-and-development-resources}

- **AIM7** — [製品ページ](https://www.armsom.org/aim7)・[ドキュメント](https://docs.armsom.org/armsom-aim7)
- **Sige7** — [製品ページ](https://www.armsom.org/sige7)・[ドキュメント](https://docs.armsom.org/armsom-sige7)
- **LM7** — [製品ページ](https://www.armsom.org/lm7)・[ドキュメント](https://docs.armsom.org/armsom-lm7)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)


<!-- rk3588-hardware-v13-20261109 -->

## RK3588の端AIハードウェア:ワークロードから検証まで {#rk3588-edge-ai-hardware-from-workload-to-validation}

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§1.3;§2.2.5.3;§4

## リソースを最初に割り当てる {#allocate-resources-first}

NVR、視野および複数の表示システムは記憶、貯蔵、ネットワーキングおよび力を共有します。 NVR図は、AIM7、Sige7、LM7のインターフェイスリストではなく、SoCリファレンスです。 カメラ、ビデオフォーマット、推論タスク、トラフィック、書き込みを調節し、コントローラー、PHY、ピン、供給を割り当てます。 キャリア設計前のPCIe/SATA/USBの多重交換を解決して下さい。

## 段階のテスト {#test-in-stages}

コールドブート、UART、回復をチェックし、個々の周辺機器を個別に確認し、最後にサステンドロードを組み合わせます。 表2-12は、安定した動作の15分後に記録された熱シンクなしでベアボード上の100°Cジャンクション温度でモジュールのストレスケースを別々に報告します。 彼らの合計はArmSoMシステム力を測定しません。 記録供給の小型、温度、時計、低下フレームおよび間違い。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ソーステスト | 100°C; 15分;脱熱器無し |
| CPU BIG0/BIG1の例 | 0.980V;各4.00A |
| GPU の例 | 0.850V; 6.50A |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588の端AIハードウェア:ワークロードから検証まで・1-3](/assets/rk3588-hardware-series/rk3588-en-p26.webp)](/assets/rk3588-hardware-series/rk3588-en-p26.webp)

オリジナル・PDF 26・1-3

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588クロック:24MHz、32kHzとレイアウト](/ja/articles/rk3588-clock-hardware-design/)
