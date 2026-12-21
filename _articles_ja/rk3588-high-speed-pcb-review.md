---
title: RK3588 の高速 PCB レビュー：層構成・インピーダンス・配線
description: V1.3ガイドの章3を使用して、完全なチャンネルとその参照平面のレビューを構成します。
excerpt: V1.3ガイドの章3を使用して、完全なチャンネルとその参照平面のレビューを構成します。
translation_key: rk3588-high-speed-pcb-review
slug: rk3588-high-speed-pcb-review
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
image: /assets/hardware-design-series/rk3588-high-speed-pcb-review-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3588 の高速 PCB レビュー：層構成・インピーダンス・配線

![読書ガイド](/assets/hardware-design-series/rk3588-high-speed-pcb-review-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3588 Hardware Design Guide-CN-V1.3-20230213.pdf`・V1.3・§2–5

## 製造の前提を固定して下さい {#fix-the-manufacturing-assumptions}

レイヤー数よりもスタックアップです。 誘電性の厚さ、材料、銅および許容はインピーダンスおよび損失を定める。 インターフェイスターゲット、参照層およびファクトリケーターが付いているトレースの幾何学を一致させて下さい、そして制約としてそれらを記録して下さい。 参照板のトレース幅をコピーしても、そのインピーダンスを再現しません。

ソースは、§3.1 でスタックアップとエスケープをカバーします。, §3.2 の一般的なルーティング, 8GT/s の信号と§3.3 の上記, および §3.4 のインタフェース固有のルール. 数値制限は、関連するセクションを要求します。

## 頻繁に逃されたチャネルの転移を3つ見ました {#three-frequently-missed-channel-transitions}

1. **BGAおよびコネクター パッド:**ローカルキャパシタンスの変更のインピーダンス;参照平面の処置は実際のフットプリントおよび積み重ねを必要とします。
2. **バイアスとレイヤーの変更:** 単独で信号ではなく、スタブと戻り電流トランジションを調べます。
3. **カップリングおよび保護部品:**電気機能およびパッドの不連続問題両方問題。 ESD保護を追加すると、高速マージンが自動的に保存されません。

ガイドはガラス織効果をもたらします。 素材や形状の依存性は、これまでのところの長さ補正を加わることで解決できません。

## 成果物のレビュー {#review-deliverables}

| チェック | 証拠 |
| --- | --- |
| 参照の継続性 | 重要な経路に沿っての検査 |
| インピーダンスと長さ | 製作者確認された値、モード固有の制限とマージン |
| ビアスおよびコネクター | カウント、位置、部品およびモデル |
| パワーとパスを返す | ループ、地面およびシールド接続の分解 |
| 試験可能性 | チャネルを物理的に妨げないアクセス方法 |

長蛇の試験ポイントブランチを判断しないでください。 不要なカップリングやメンダーを単に同じ長さを達成しないで。

## ルールから測定まで移動 {#move-from-rules-to-measurements}

DRCはエンコードされたルールのみをチェックします。チャンネルマージンは表示できません。 シグナルインテグレーションチェック、列挙またはトレーニング、ターゲットレート操作、および実際のケーブルとエンクロージャを使用して、持続的な転送を計画します。 低速の作業が高速で失敗した場合は、チャンネル、供給、ソフトウェアを別々に調査します。

キャリアはArmSoMモジュールのチャネルの一部だけです。 同様に、Sige7の成功したアプリケーションテストは別のPCBを認証しません。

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
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S 対 RK3588S2: ハードウェアのリビジョンの前にチェックするもの](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)


<!-- rk3588-hardware-v13-20261109 -->

## RK3588高速PCB:パッドと8GT /秒を超えるビア {#rk3588-high-speed-pcb-pads-and-vias-above-8gts}

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§3.2;§3.3

## 該当するレートを識別する {#identify-the-applicable-rates}

セクション3.3は、DP1.4 8.1Gbps、HDMI2.1 12GbpsおよびPCIe3 8GT/sなどのリンクをアドレスします。 これらのレートで関連するBGAパッドは、R = 10milで無効な参照L2を使用します。 これは、すべての信号の下に地面を除去する要件ではありません。 PCB全体に1つの規則を適用するのではなく、下位リンクやその他のスタックアップを削減します。

## 無効化後の戻りパスを保存します {#preserve-return-paths-after-voiding}

L2がコンデンサーの下で取り除かれる場合、L3は地面を提供しなければなりません;L2/L3が取除かれると、L4は近くの地上のステッチと地面を、提供しなければなりません。 EVBスタックや部品に寸法を合わせます。 関連する高速トレースは1.5inよりも長い必要性のガラス編みの注意、例えば角度のルーティング。 シミュレーションや測定でモジュール/キャリア/コネクターチャネルを全値評価。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 参考 BGA void | R=10mil; 適当な≥8GT/sリンク |
| ガラス織レビュー | 8GT/s および長さ >1.5in |
| 角度例 | 10°–35° |
| 放射状による参照 | ドリル0.1mm;パッド0.2mm |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588高速PCB:パッドと8GT /秒を超えるバイス・3-36](/assets/rk3588-hardware-series/rk3588-en-p204.webp)](/assets/rk3588-hardware-series/rk3588-en-p204.webp)

オリジナル・PDF 204・3-36

[![RK3588高速PCB:パッドと8GT /秒を超えるビアス・3-40](/assets/rk3588-hardware-series/rk3588-en-p206.webp)](/assets/rk3588-hardware-series/rk3588-en-p206.webp)

オリジナル・PDF 206・3-40

[![RK3588 高速基板: 8GT/s の上のパッドそしてビア · 3-41](/assets/rk3588-hardware-series/rk3588-en-p207.webp)](/assets/rk3588-hardware-series/rk3588-en-p207.webp)

オリジナル・PDF 207・3-41

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 スタッキングとファンアウト:HDI 対ルーホール](/ja/articles/rk3588-pcb-stackup-fanout/)
- [RK3588 電源基板と PDN: 銅、リターン、デカップリング](/ja/articles/rk3588-power-pcb-pdn-design/)
