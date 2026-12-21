---
title: RK3588SデータシートV1.3:ダウンロード、ブロック図とハードウェア読書ガイド
description: RK3588SデータシートV1.3をダウンロードして、ブロック図、パッケージ、熱データ、文書化の矛盾を見直してください。
excerpt: RK3588SデータシートV1.3をダウンロードして、ブロック図、パッケージ、熱データ、文書化の矛盾を見直してください。
translation_key: rk3588s-datasheet-v13
slug: rk3588s-datasheet-v13
lang: ja
date: '2026-11-01'
author: ArmSoM
category: production
products:
- CM7S
- Sige7S
tags:
- RK3588S
- CM7S
- Sige7S
- ArmSoM
- Rockchip
image: /assets/rk3588s/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

供給された**Rockchip RK3588SデータシートV1.3を準拠したガイドです。2022-03-10、35ページ**。 CM7S や Sige7S のスキーマ、機械ファイル、現在の SDK のドキュメントの交換はシリコンリファレンスではありません。 最新リビジョンとして提示されていない

[PDF(V1.3、約2.46 MiB)](/assets/rk3588s/Rockchip-RK3588S-Datasheet-V1.3-20220310.pdf)をダウンロード・[編集可能な英語の技術的なテキストと表をダウンロード](/docs/rk3588s/technical-reference-en.md)

テクニカルリファレンスは、PDFページ6〜35をカバーします。 カバー材料、リビジョン履歴、免責条項および繰り返しヘッダー/フッターは抽出物から省略されます。 パラメーターとソースの曖昧さが保持されます。 複雑なマージされたセルのスコープを解決するためにPDFを相談してください。

## 情報を見つける場所 {#where-to-find-the-information}

| PDFページ | コンテンツ | 利用条件 |
|---|---|---|
| 6–16 章 1 | CPU、メモリ、コーデック、NPU、グラフィック、インターフェイスおよびブロック図 | 建築・能力評価 |
| 17–28 チャプター2 | 注文、マーキング、パッケージ、ピンリスト | パッケージおよび信号の同一証明 |
| 29–34 チャプター3 | 評価、運用条件、IO、PLA、PHYおよびACD | シリコン電気検査 |
| 35、第4章 | 熱管理および抵抗 | 熱仮定 |

## 図表とパッケージ図面をブロックする {#block-diagram-and-package-drawings}

![RK3588Sブロック図、PDFページ16](/assets/rk3588s/block-diagram.webp)

![ページのトップへ 17](/assets/rk3588s/top-marking.webp)

![パッケージ トップとボトムビュー、PDFページ 18](/assets/rk3588s/package-top-bottom.webp)

![パッケージ 側面図および次元、PDFのページ 19](/assets/rk3588s/package-side-dimensions.webp)

オリジナルの寸法を保持する英語の図面。 ソースは、FCCSP1253L、17×17 mmボディ、0.26 mmボールと0.4 mmピッチを仕様します。 これらは、CM7SまたはSige7S板寸法ではなく、チップパッケージ寸法です。

## 格付けは設計対象ではありません {#ratings-are-not-design-targets}

セクション3.1は、潜在的な損傷に関連する絶対的な制限を与えます。 セクション3.2はシーケンシングとハードウェア設計の指導と一緒に操作条件を推薦しました。 IO のしきい値は供給ドメインに依存します。GPIO は 5V の許容範囲ではありません。

CPU、GPU、NPU 周波数のエントリは、このリビジョンで TBD のままです。 これらは、新しい製品ページから周波数に置き換えないでください。それらは別のソースと日付です。

## コンテキスト内の熱値の解釈 {#interpret-thermal-values-in-context}

| パラメータ | V1.3 典型的な値 | ユニット |
|---|---|---|
| 接合部〜周囲θJA | 8.2 | °C/W |
| ジャンクション・ツー・ボード θJB | 3.7 | °C/W |
| 接合部-ケース θJC | 0.01 | °C/W |

ソースは、10層、200×130 mm PCBおよび25°Cの包囲された参照のシミュレーションデータを記述します。 これらはArmSoMシステム測定ではなく、任意のエンクロージャの温度上昇を予測できません。 セクション4.1は、125°Cの下の接合温度を必要とします。それは125°Cの周囲の評価ではありません。

## ソースのディスクレパンチは保持しました {#source-discrepancies-retained}

- カバーは V1.3 と述べています。 ページ 20 のヘッダーは V1.2 を示しています。
- 機能リストは5つのSPIコントローラーを言います。ブロック図は6× SPIと言います。 TRM とピンのマルチプレックスを確認します。
- HDMI/eDP カウントはブロック図との調整を必要とします。このだけでボードのデュアル出力を約束しないでください。
- このページ34は、テーブル3〜10秒、図インデックス番号もボディと異なる。
- 未透明条件の熱値、負電流の分/最大エントリーおよび繰り返し PHY 行は印刷されるままです。

CM7Sのキャリアのために、モジュール ピンおよび力の条件と始まります。 Sige7S のアプリケーションでは、ボードインターフェイス、画像、ドライバーから始めましょう。 シリコンのドキュメントでは、限界を説明していますが、ボードの検証を置き換えません。


## さらなる読書と製品リソース {#further-reading-and-product-resources}

- [RK3588S 説明: 8 CPU コア、6 TOPS NPU および ArmSoM プラットフォーム](/ja/articles/rk3588s-chip-guide/)
- [CM7S と Sige7S：RK3588S 開発プラットフォームの選び方](/ja/articles/cm7s-sige7s-rk3588s-selection/)
- [RK3588SエッジAIとマルチメディア:CM7SまたはSige7Sで製品を計画](/ja/articles/rk3588s-edge-ai-multimedia/)

### 製品と開発リソース {#products-and-development-resources}

- [CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)
- [Rockchip RKNN-ツールキット2](https://github.com/airockchip/rknn-toolkit2)・[RKNN-LLM](https://github.com/airockchip/rknn-llm)
