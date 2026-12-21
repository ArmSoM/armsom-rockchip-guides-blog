---
title: RK3588S のハードウェア設計：リファレンス回路から CM7S キャリアボードへ
description: RK3588S V1.2 ハードウェアガイドを使用して、モジュール、キャリア、および製品の全責任を分離します。
excerpt: RK3588S V1.2 ハードウェアガイドを使用して、モジュール、キャリア、および製品の全責任を分離します。
translation_key: rk3588s-cm7s-carrier-design
slug: rk3588s-cm7s-carrier-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM7s
- Sige7s
tags:
- Rockchip
- ArmSoM
- ハードウェア設計
image: /assets/hardware-design-series/rk3588s-cm7s-carrier-design-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3588S のハードウェア設計：リファレンス回路から CM7S キャリアボードへ

![読書ガイド](/assets/hardware-design-series/rk3588s-cm7s-carrier-design-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3588S Hardware Design Guide-V1.2-20231214.pdf`・V1.2・§1–5

## モジュールは境界線を変えます {#a-module-changes-the-boundary}

CM7sはRK3588Sの計算のプラットホームを統合します。 EVBの回路図の卸売コピーではなく、実際のピン、機械式、コネクタ、および電力要件でキャリアを始めます。 チップレベルのDDRエスケープとレギュレータ回路は、システムの説明を説明します。キャリアワークは、周辺機器、接続、保護、エンクロージャ冷却に焦点を当てています。

RK3588S と RK3588 は、同一のインターフェースを露出しません。 RK3588S2 ピン定義は、RK3588S 定義をサイレントに置き換える必要はない。 チップ名、モジュールリビジョン、ドキュメント版をロックします。

## 3つの責任を割り当てる {#assign-three-levels-of-responsibility}

| レベル | 主な業務 | 証拠 |
| --- | --- | --- |
| モジュール | プロセッサ、メモリ、起動および電源の実装を統合 | CM7sの回路図とリビジョン |
| キャリア | 信号、周辺電力、コネクタおよび保護 | モジュールのピンアウトおよびキャリア回路 |
| 製品 | ケーブル、冷却、エンクロージャ、EMCおよびワークロード | 機械設計と検証計画 |

モジュール境界では、電圧ドメインを引き続きチェックし、タイミングをリセットして有効化し、未使用ピンと多重化します。 統合は、それらの義務を取らない。

## カメラを検証し、組み合わせを表示 {#validate-camera-and-display-combinations}

特定のパネルまたはセンサーで始まります。 ビデオレーン、予備制御バス、クロック、リセット、バックライト、センサーパワーのほか。 レコード解像度、フレームレート、レーン構成、ケーブルおよびコネクタ、そしてドライバーとデバイスツリーにマッチします。 SoC インターフェイスのカウントはキャリアレベルの通貨を確立しません。

## アクティブインターフェースで冷却をテスト {#test-cooling-with-the-interfaces-active}

同時AI、ビデオ、ディスプレイ、ストレージは、アイドルデスクトップから異なる負荷を作成します。 ヒートシンク、エンクロージャ、空気への熱路を定義し、機械的および絶縁材の整理を残します。 周囲温度とシステム温度、回転およびアプリケーションスループットを録音します。 ショートピークは、パフォーマンスを持続させません。

Sige7s または CM7s IO プラットフォームは、アプリケーションベースラインを確立することができます。 コネクターとメカニックが異なり、テスト済みの設定のみに結果が適用され、カスタムキャリアで再チェックする必要があります。

## ソースの図 {#source-illustration}

[![ソースイラスト — rk3588s](/assets/localized/figures/en/8a57a886df9f10d90566.webp)](/assets/localized/figures/en/8a57a886df9f10d90566.webp)

中国語オリジナル、英語の数字が付属の素材にマッチしない 参照設計、ArmSoM板の回路図ではない。

`RK3588S Hardware Design Guide-V1.2-20231214.pdf`・PDF p. 17. .

## 製品と開発リソース {#products-and-development-resources}

- **CM7s** — [製品ページ](https://www.armsom.org/cm7s)・[ドキュメント](https://docs.armsom.org/armsom-cm7s)
- **Sige7s** — [製品ページ](https://www.armsom.org/sige7s)・[ドキュメント](https://docs.armsom.org/armsom-sige7s)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)


<!-- rk3588s-hardware-v12-20261109 -->

## RK3588SおよびCM7Sキャリアの設計:資源および検証 {#rk3588s-and-cm7s-carrier-design-resources-and-validation}

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§1.2～1.5;§2.2.5.3

## モジュールキャリアからSoCボードを分離 {#separate-soc-boards-from-module-carriers}

タブレット図は、CM7SまたはSige7Sのコネクタリストではなく、SoC参照です。 CM7Sはコンピュートコアを統合し、コネクタ定義からキャリア設計を開始します。 Sige7Sはソフトウェア、表示および周辺評価のための開始ポイントを提供します。 リストカメラ、ビデオフォーマット、推論、ネットワークトラフィック、ストレージの負荷、そしてピン、PHY、パワー、BSPを確認します。

## 段階のテスト {#test-in-stages}

コールドブート、UART、回復をチェックし、個々の周辺機器を個別に確認し、最後にサステンドロードを組み合わせます。 表2-12は、安定した動作の15分後に記録された熱シンクなしでベアボード上の100°Cジャンクション温度でモジュールのストレスケースを別々に報告します。 彼らの合計はArmSoMシステム力を測定しません。 記録供給の小型、温度、時計、低下フレームおよび間違い。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ソーステスト | 100°C; 15分;脱熱器無し |
| CPU BIG0/BIG1の例 | 0.980V;各4.00A |
| GPU の例 | 0.850V; 6.50A |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588SおよびCM7Sキャリアの設計:リソースと検証・1-1](/assets/localized/figures/en/7c94cb64d79d9e982eda.webp)](/assets/localized/figures/en/7c94cb64d79d9e982eda.webp)

中国語オリジナル・PDF 17・1-1

[![RK3588SおよびCM7Sキャリアの設計:リソースと検証・1-4](/assets/localized/figures/en/38c908acd0dfb6373e98.webp)](/assets/localized/figures/en/38c908acd0dfb6373e98.webp)

中国語オリジナル・PDF 20・1-4

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588Sクロック:24MHz、32kHzとレイアウト](/ja/articles/rk3588s-clock-hardware-design/)
