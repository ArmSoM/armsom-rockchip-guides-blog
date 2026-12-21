---
title: RK3506のパワードメイン:G2、B/Jおよびキャリア境界
description: 'RK3506 の電力ドメイン: G2、B/J およびキャリアの境界。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。'
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-power-domains-design
slug: rk3506-power-domains-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/7774ca24073f73b1a7c4.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506のパワードメイン:G2、B/Jおよびキャリア境界

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

**RK3506ハードウェア設計Guide_V1.0_20240904_CN.pdf**・§1.2;§2.1.9;§2.2;§3.3.2

## パッケージから始める {#start-with-the-package}

ガイドは、明示的にRK3506G2およびRK3506B/Jをカバーします。 G2はQFN128Lをパッケージ内の128MB DDR3Lで使用しました。 B / JはFBGA333Lを外部DDRと使用しています。 G2は、B/JがUSB、MIPI、SARADC、OTP、ACODEC用の別々のピンを持っているので、いくつかのアナログ供給を組み合わせます。 したがって、他のパッケージのパワーネットリストをコピーする正当化しない論理ブロック名。 J の variant の CM1 および Forge1 の開発は、このガイドを実際の製品スキーマとコネクターの定義と共に使用できます。

## シーケンスとバックパワー {#sequence-and-back-powering}

供給ルールは、同じ電圧の供給が一緒に上昇して、1つのブロック内のより高い電圧の前に低電圧です。 内部ブロック間のロザー依存関係は、周辺機器を最初から出力する権限を付与しません。 周辺機器の電源を切る前に、電源を分離し、周辺機器への漏れを回避するために、プルアップを接続します。 PMUIOは3.3Vで固定されます;VCCIO1–4はガイドに従ってハードウェア検出を用いる1.8V/3.3Vを受け入れます。 レベル、シーケンシング、非電力状態をまだ見直し、レベル翻訳を省略する理由ではありません。 各ドメイン供給ピンで少なくとも1つの100nFか1μFローカルデコープラーを保って下さい。

## 電源ツリーはDC電圧以上 {#a-power-tree-is-more-than-dc-voltage}

分離し、RK801-1 PMICのスキームは、異なるシーケンスとリセットパスを持っています。マッチングリファレンスを全体として使用してください。 LOGIC_DVDD と DDR_VDDQ それぞれ 30μF の合計容量以上を必要とします。 DDR バックの例では、1000mA、±1.5% の精度と1A/μs で最大負荷ステップを10%→80% に±5%以内にrippleを指定します。 B/J USB の参照 AC 限界は 0.9V <25mV、1.8V <50mV および 3.3V <200mV> です。 これらは、製品測定ではなく、ソース要件です。 印刷されたページ27では、G2は、テーブル2-11と対立した対立を組み合わせました。実際のPinOutと参照の回路図を使用してマッピングを解決します。

## セブンPDNターゲットインピーダンスグループ {#seven-pdn-target-impedance-groups}

| ソーステーブル/ターゲット | 100kHz–1MHz / Ω | 1–30MHz / Ω | 30–100MHz / Ω |
| --- | --- | --- | --- |
| 3-1 RK3506B VDD_CPU | ≤0.045 | ≤0.08 | ≤0.25 |
| 3-2 RK3506G VDD_CPU | ≤0.045 | ≤0.08 | ≤0.25 |
| 3-3 RK3506B VDD_0V9 | ≤0.05 | ≤0.06 | ≤0.15 |
| 3-4 RK3506G VDD_0V9 | ≤0.05 | ≤0.1 | ≤0.35 |
| 3-5 RK3562B VCC_DDR * | ≤0.045 | ≤0.1 | ≤0.3 |
| 3-6 RK3562G VCC_DDR * | ≤0.06 | ≤0.09 | ≤0.25 |
| 3-7 DDR装置 VCC_DDR | ≤0.04 | ≤0.04 | ≤0.08 |

出典:PDF107-108、113、118–119。 *表3-5/3-6およびその紹介テキストは、RK3562B/Gと言います。一方、隣接する曲線3-65/3-66は、RK3506B/Gを言います。 これは、ソースモデルの名前の競合です。値と元のラベルの両方を保存し、これらの2行を確認したRK3506 DDRの受け入れ制限として扱うことはありません。 他のテーブルは、G2に静かに変更するのではなく、ソースのスペルRK3506Gを保持します。 ターゲットインピーダンスは、スタックアップ、パッケージ、デカップリング、ロードスペクトラムで検証するためのパワーネットワーク設計の推奨事項です。それは、電力消費量やプロセッサ性能を乗り越えません。

## パワー銅とデカップリング距離 {#power-copper-and-decoupling-distances}

| レール | DCDC-to-SoCの幅 | SoCの有効幅 | DCR |
| --- | --- | --- | --- |
| VDD_CPU | ≥160mil | ≥55mil | ≤30mΩ |
| VDD_0V9 | ≥100mil | ≥30mil | ≤30mΩ |
| VCC_DDR | ≥80mil | ≥30mil | ≤30mΩ |

ソース: §3.3.2. DCDC出力では、少なくとも4 0503層の転移を経由して使用してください。≥6は推奨されます。 各電源ピンに電源を通す 100nFのデカップリング パッドの端から電源中心への距離は≤12milです;1μFのためにそれは≤50milです。 地面を地面に通す各デカップリングの地上パッドに与えて下さい。 対応するパワーピンの背後にある重要なBデバイスコンデンサを配置し、参照デカップリングを外さない。 偽物は、いくつかのパワーピンの40mil以内にGNDを経由しますが、キャプション3-44と3-58は50mil:競合を記録し、確認されたテンプレートに従う。

## ベンダー開発ボードピーク電流記録 {#vendor-development-board-peak-current-record}

| ネットショップ | 電圧/V | ピーク電流/ A | 源のピーク期の力/W | 周波数 |
| --- | --- | --- | --- | --- |
| VDD_CPU | 0.95 | 0.7 | 0.76 | 1.5GHz |
| VDD_0V9 | 0.9 | 0.5 | 0.54 | — |
| VCC_DDR | 1.35 | 0.6 | 0.945 | 800MHz |

ソース:テーブル2-12、PDF51。 装置は脱熱器なしでベール板の100°Cのジャンクション・の温度でRK3506G2です;読書は15分後に安定した操作を記録しました。 各モジュールは独自の極端なワークロードを実行しているため、行を追加すると同時ボードの消費が確立されません。 `VCC_DDR`は`DDR_VDDQ`および統合されたDDR力を含んでいます。 リストされた電源は、 タブレートされた電圧×電流を等しくせず、 ソースは会計基準を説明しません。 想定される力を計算するのではなく、数値を保存し、フラグを立てます。 これらは、ArmSoM測定や最終保証シリコンの制限はありません。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3506 パワードメイン: G2、B/J、キャリア境界線・PDF 36](/assets/localized/figures/en/7774ca24073f73b1a7c4.webp)](/assets/localized/figures/en/7774ca24073f73b1a7c4.webp)

PDF 61 データシート

[![RK3506 パワードメイン: G2、B/J、キャリア境界線・PDF 42](/assets/localized/figures/en/c2dede1529b50bb4b5d3.webp)](/assets/localized/figures/en/c2dede1529b50bb4b5d3.webp)

PDF 42 データシート

[![RK3506 パワードメイン: G2、B/J、キャリア境界線・PDF 47](/assets/localized/figures/en/8014cca5d2f05952e85f.webp)](/assets/localized/figures/en/8014cca5d2f05952e85f.webp)

PDF 74 データシート

[![RK3506 パワードメイン: G2、B/J、キャリア境界線・PDF 49](/assets/localized/figures/en/cd5a9031883008e548cc.webp)](/assets/localized/figures/en/cd5a9031883008e548cc.webp)

PDF 49 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3506-hardware-design-series/)
- [RK3506 最小システム:クロック、リセット、回復](/ja/articles/rk3506-clock-boot-reset-design/)
- [RK3506 DDR、eMMCおよびFSPI:回路とルーティング](/ja/articles/rk3506-ddr-storage-hardware-design/)
- [RK3506 ディスプレイ, USB, RM_IO 割賦](/ja/articles/rk3506-display-usb-io-design/)
- [RK3506 音声設計:SAI、PDM、ASRC、DSM](/ja/articles/rk3506-audio-hardware-design/)
- [RK3506 産業用インターフェース:RMII、FlexBus、DSMC、制御](/ja/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 熱、ESDおよび生産レビュー](/ja/articles/rk3506-thermal-esd-production-design/)
