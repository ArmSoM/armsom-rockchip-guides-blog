---
title: 'H618 最小システム: AXP313A、24MHz クロックとブートの選択'
description: 'H618 最小システム: AXP313A、24MHz クロックおよびブートの選択 — ソースベースの回路の制約、パラメータおよび検証。'
excerpt: 'H618 最小システム: AXP313A、24MHz クロックとブートの選択'
translation_key: h618-power-clock-boot-design
slug: h618-power-clock-boot-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- H618
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/a2ad81e0496f9ba4775b.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# H618 最小システム: AXP313A、24MHz クロックとブートの選択

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

**設計V1.0 §1.1–1.4、§2.1–2.3、§2.11; PDF 5–9、14–15、19**

## BROMからオペレーティングシステムまで {#from-brom-to-the-operating-system}

リセット後、BROMは電力、クロック、バス、リセット、ストレージを初期化します。 UARTとDRAMの初期化情報はSRAMに読み込まれ、Boot0、U-Boot、および周辺機器とのオペレーティングシステムが続きます。 アクセシブルなシリアル診断、ブートストラップ、リカバリは最小限のシステムに属しています。 JTAG-SELには、内部プルアップがあります。低力PG;高機能で、PF/PGのソフトウェア選択を可能とし、PFにデフォルト設定します。 AP-RESETをVCC-PLLに引き込み、RCおよびESDの保護を維持して下さい。

## パワーとシーケンシング {#power-and-sequencing}

リファレンスは、あらかじめプログラムされたAXP313Aを使用します。 VDD-SYSは8msのVCC-PLLを追記し、VCC-PLLとVCC-DRAMがVDD-DRAMを先行しない。 内部リセットと24MHzクロックは安定した供給を追跡します。 CPU の電力は DVFS のために分けられます; GPU および SYS は独立電圧スケールされない柵を共有します。 本リファレンスは、CPU のレギュレータとロードで 22μF を使用し、SYS/GPU 付近の 2 個の 22μF と VCC-DRAM 付近の 10μF 以上を 2 回使用しています。 LDOの評価を超える高出力Wi-FiまたはeMMC負荷用の別々の供給を評価します。

## 時計とソースの矛盾 {#clock-and-source-inconsistencies}

DCXOは24MHzだけを支えます。 水晶許容差は他のWi-Fiのfanoutおよび≤20ppmの≤10ppmです。 DXLDO-OUT に 220nF を装着。 18pF コンデンサは、汎用値ではなく、試作例です。DXIN/DXOUT を 400mil 以下に保つと、地上シールドが行えます。 ソースは、1.5A PMU 機能に対する 1.6A SYS + GPU 負荷をリストします。これは、ヘッドルームの要求ではなく明確化が必要です。 カバーとリビジョンレコードがV1.0と言う間、そのコンテンツページはV2.1と言います。このシリーズはV1.0としてソースを識別します。

## 変数参照 {#parameter-reference}

| アイテム | ソース参照 |
| --- | --- |
| ブート媒体; PC3/4/5/6 | MLC の NAND/SLC の NAND: 1/1/1/1/1; eMMC のユーザ: 0/1/1/1/1; eMMC のブート:1/0/1; SPI_NOR: 1/1/0/1; SPI_NAND: 1/1/1/0 |
| モジュール供給の最低 | >=1.78V; 公称1.8V ±1% |

## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![H618 最小システム: AXP313A、24MHz クロックとブートの選択・H618-デザイン・PDF 6](/assets/localized/figures/en/a2ad81e0496f9ba4775b.webp)](/assets/localized/figures/en/a2ad81e0496f9ba4775b.webp)

[![H618 最小システム: AXP313A、24MHz クロックとブートの選択・H618-デザイン・PDF 9](/assets/localized/figures/en/700bf5e96801797b600a.webp)](/assets/localized/figures/en/700bf5e96801797b600a.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [H618 DDR と eMMC: テンプレート、インピーダンス、PCB レビュー](/ja/articles/h618-dram-emmc-pcb-design/)
- [H618 インターフェイス: USB、HDMI、イーサネットおよびESD レイアウト](/ja/articles/h618-interfaces-esd-layout/)
- [H618 立ち上げ・安定性:書き込み、DDRおよび故障分離](/ja/articles/h618-bringup-stability-validation/)
- [H618・シリーズ指数](/ja/articles/h618-hardware-design-series/)

<!-- editable-source-tables -->

## 付録: ソースAXP313A供給テーブル {#appendix-source-axp313a-supply-table}

設計 V1.0・PDF 8

CPU/SYS は、ソースの「±5%」ではなく「+5%」を使用します。 サインは静かに修正されません。 上記SWS+GPUの現在の競合をご覧ください。 DRAM は、DDR3 の例で、ユニバーサルでない。

| レール | 電圧 | 精度(ソース) | Ripple/noise(リップル) | シナリオピーク | PMU容量 |
| --- | --- | --- | --- | --- | --- |
| CPU | 0.9V | 0.9V+5% | <90mV | 1.8A | 3A |
| SYS+GPU | 0.94V | 0.94V+5% | <90mV | 1.6A | 1.5A |
| DRAM | 1.5V | 1.5V±10% | <125mV | 1A | 2A |
| モジュール | 1.8V | 1.8V±1% | <30mV | 100mA | 300mA |
| IO の正常 | 3.3V | 3.3V±10% | <125mV | 200mA | 500mA |
