---
title: 'Rockchip IO-Domain: 電源マッピング、電圧レジスタ、DTS デバッグ'
description: 供給マッピング、GRF/PMUGRF、固定調整装置およびRK3399の電圧点検が付いている完全なIOドメイン ガイド。
translation_key: 072-rockchip-io-domain
slug: 072-rockchip-io-domain
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
products: []
tags:
- ArmSoM
- Rockchip
- IOドメイン
keywords: ArmSoM Rockchip Rockchip io ドメイン
excerpt: 供給マッピング、GRF/PMUGRF、固定調整装置およびRK3399の電圧点検が付いている完全なIOドメイン ガイド。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip IO-Domain: 電源マッピング、電圧レジスタ、DTS デバッグ

## ArmSoM の適用性とソース範囲 {#armsom-applicability-and-source-scope}

CN V1.0.1 に基づく、ArmSoM システムを適応させるためのプラットフォーム リファレンス。英語PDFはありません。ここでは、ボード、SDK/BSP、カーネル、または配線の組み合わせはハードウェア検証されていません。以下のソース範囲は、すべての ArmSoM ボードまたはカーネルがこれらの機能をサポートすると主張するものではありません。正確な SoC、ボード回路図、SDK/BSP、カーネル ドライバー、pinmux を確認してください。コマンド、パッチ、ログ、測定値はソース例であり、ArmSoM テスト結果ではありません。

英語の PDF は提供されませんでした。英語/ロシア語は中国語のソースを完全に翻訳し、ローカライズされたキャプション付きでオリジナルの中国語の図を使用します。

| ソースSoC | ソースカーネルスコープ |
| --- | --- |
| RK3188 | 4.4 |
| RK3288 | 4.4 |
| RK3036 | 4.4 |
| RK312x | 4.4 |
| RK322x | 4.4 |
| RK3368 | 3.10 |
| RK3368 | 4.4 |
| RK3366 | 4.4 |
| RK3399 | 4.4 |
| RV1108 | 3.10 |
| RV1108 | 4.4 |
| RK3228H | 3.10 |
| RK3328 | 4.4 |
| RK3326/PX30 | 4.4 |
| RK3308 | 4.4 |

IO 電源は 1.8v、3.3v、2.5v、または 5.0v を使用できます。一部の IO は複数のレベルをサポートします。 IO ドメインは、実際のハードウェア電圧範囲に従って電圧ドメイン レジスタを構成します。設定が正しくないと、正常な動作が妨げられます。次のソース表には、構成が必要なチップがリストされています。ピンの耐電圧を保証するものではありません。

[編集メモ](/docs/rockchip-io-domain/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.4, unit 0 -->

## 1. . ドライバーファイルとDTSノード {#1-driver-file-and-dts-nodes}

<!-- Source CN PDF p.4, unit 1 -->

### 1.1 ドライバーファイル {#11-driver-file}

<!-- Source CN PDF p.4, unit 2 -->

ドライバーの場所: `drivers/power/avs/rockchip-io-domain.c`。

<!-- Source CN PDF p.4, unit 3 -->

### 1.2 DTS ノード {#12-dts-nodes}

<!-- Source CN PDF p.4, unit 4 -->

カーネル 3.10 では、DTS ノードが結合されます。

<!-- Source CN PDF p.4, unit 5 -->

```text
io-domains {
    compatible = "rockchip,rk3368-io-voltage-domain";
    rockchip,grf = <&grf>;
    rockchip,pmugrf = <&pmugrf>;
    /*GRF_IO_VSEL*/
    dvp-supply = <&ldo7_reg>; /* DVPIO_VDD */
    wifi-supply = <&ldo7_reg>; /* APIO2_VDD */
    audio-supply = <&dcdc2_reg>; /* APIO3_VDD */
    sdcard-supply = <&ldo1_reg>; /* SDMMC0_VDD */
    gpio30-supply = <&dcdc2_reg>; /* APIO1_VDD */
    gpio1830-supply = <&dcdc2_reg>;/* ADIO4_VDD */
    /*PMU_GRF_IO_VSEL*/
    pmu-supply = <&ldo5_reg>; /* PMUIO_VDD */
    vop-supply = <&ldo5_reg>; /* LCDC_VDD */
};
```

<!-- Source CN PDF p.4, unit 6 -->

カーネル 4.4 では、GRF および PMUGRF DTS ノードは別個です。

<!-- Source CN PDF p.4, unit 7 -->

```text
&io_domains {
    status = "okay";
    dvp-supply = <&vcc_18>;
    audio-supply = <&vcc_io>;
    gpio30-supply = <&vcc_io>;
    gpio1830-supply = <&vcc_io>;
    sdcard-supply = <&vccio_sd>;
    wifi-supply = <&vccio_wl>;
};
&pmu_io_domains {
    status = "okay";
    pmu-supply = <&vcc_io>;
    vop-supply = <&vcc_io>;
};
```

<!-- Source CN PDF p.5, unit 8 -->

## 2. . TRMの記述 {#2-descriptions-in-the-trm}

<!-- Source CN PDF p.5, unit 9 -->

TRM で io-domain レジスタを見つけるのが難しい場合は、GRF/PMUGRF の章で `vsel`、`VSEL`、または `volsel` を検索してください。 PMUGRF の io-domain レジスタは PMU IO を制御します。

<!-- Source CN PDF p.5, unit 10 -->

2 つの構成可能な電圧範囲、1.8v と 3.3v について説明します。

<!-- Source CN PDF p.5, unit 11 -->

レジスタ値 1 は通常 1.62v ～ 1.98v に対応し、標準電圧は 1.8v です。

<!-- Source CN PDF p.5, unit 12 -->

レジスタ値 0 は通常 3.00v ～ 3.60v に対応し、標準電圧は 3.3v です。

<!-- Source CN PDF p.5, unit 13 -->

正確な電圧制限については、実際のチップのデータシートを使用してください。

<!-- Source CN PDF p.5, unit 14 -->

## 3. . ドライバーソフトウェアフロー {#3-driver-software-flow}

<!-- Source CN PDF p.5, unit 15 -->

`rockchip-io-domain.c` ドライバー フローには 2 つの主要な部分があります。

<!-- Source CN PDF p.5, unit 16 -->

### 3.1 初期化 {#31-initialization}

<!-- Source CN PDF p.5, unit 17 -->

プローブでは、ドライバーはサプライ名を使用して、DTS 内の対応するサプライ名で定義されているレギュレーターを取得します。次に、レギュレータ電圧から io-domain レジスタを設定します。ビットは 1.8V 範囲では 1、3.3V 範囲では 0 に設定されます。

<!-- Source CN PDF p.6, unit 18 -->

![テクニカル図 — 072、CN PDF p.6、cn-p06-initialization-flow.png をソース](/assets/localized/figures/en/698df68ba451aabc04bd.webp)

*技術図 — 072、ソース CN PDF p.6、cn-p06-initialization-flow.png.*

フロー: スタート → Supply_Name → 調整装置を入手? もし、そうなら、 io-domain を設定してください。 続行しますか? そうであれば、次の供給を処理します。 いいえ、終了。

<!-- Source CN PDF p.6, unit 25 -->

### 3.2 動的構成 {#32-dynamic-configuration}

<!-- Source CN PDF p.6, unit 26 -->

初期化中に、ドライバーはレギュレーターにバインドし、ノーティファイアーを登録します。レギュレータの電圧が変化するたびに、ノーティファイアは io ドメイン ドライバに関連するレジスタを更新するように指示し、動的な電圧ドメイン構成を有効にします。

<!-- Source CN PDF p.6, unit 27 -->

## 4. . io-domain の設定 {#4-configuring-io-domain}

<!-- Source CN PDF p.6, unit 28 -->

すべての IO 電源ドメインで設定が必要なわけではありません。一部の IO 電源ドメインでは電圧が固定されています。次の 3 つの手順では、io-domain のソフトウェア構成について説明します。

<!-- Source CN PDF p.7, unit 29 -->

### 4.1 rockchip-io-domain.txtの供給名を検索 {#41-find-the-supply-name-in-rockchip-io-domaintxt}

<!-- Source CN PDF p.7, unit 30 -->

DTS 構成が必要な IO 電源ドメインは、Linux カーネル ツリーの `Documentation/devicetree/bindings/power/rockchip-io-domain.txt` に記載されています。ドメインは、TRM とハードウェア回路図で異なる名前を持つ場合があります。この結合文書はそれらの名前をマップします。

<!-- Source CN PDF p.7, unit 31 -->

RK3399 では、ソーステキストは bt565、オーディオ、sdmmc、gpio1830 および PMUGRF の pmu1830 をリストします。下にある結合は、`bt656-supply` を使用しない bt565 を使用します。このソースの不透明度は保持されます。フレーズ「供給は、対応する回路図レールを識別します。

<!-- Source CN PDF p.7, unit 32 -->

rk3399 に考えられる供給品:

<!-- Source CN PDF p.7, unit 33 -->

`bt656-supply`:供給はAPIO2_VDDに接続しました。

<!-- Source CN PDF p.7, unit 34 -->

`audio-supply`:供給はAPIO5_VDDに接続しました。

<!-- Source CN PDF p.7, unit 35 -->

`sdmmc-supply`:供給はSDMMC0_VDDに接続しました。

<!-- Source CN PDF p.7, unit 36 -->

`gpio1830-supply`:供給はAPIO4_VDDに接続しました。

<!-- Source CN PDF p.7, unit 37 -->

rk3399 pmu-domain に考えられる供給:

<!-- Source CN PDF p.7, unit 38 -->

`pmu1830-supply`:供給はPMUIO2_VDDに接続しました。

<!-- Source CN PDF p.7, unit 39 -->

### 4.2 回路図で実際のドメイン電圧を見つける {#42-find-the-actual-domain-voltage-in-the-schematic}

<!-- Source CN PDF p.7, unit 40 -->

たとえば、RK3399-EVB の回路図と bt656 ドメインを使用して、バインディングマップは Bt656 から APIO2_VDD に。スキーマティックショーで APIO2_VDD をトレースする RK808 から VCC1V8_DVP が供給されることを示しています。

<!-- Source CN PDF p.7, unit 41 -->

![技術的な図 — 072、CN PDF p.7、cn-p07-figure1.png](/docs/rockchip-io-domain/assets/cn-p07-figure1.webp)

*技術図 — 072、ソース CN PDF p.7、cn-p07-figure1.png.*

<!-- Source CN PDF p.8, unit 42 -->

![技術的な図 — 072、CN PDF p.8、cn-p08-figure1.png ソース](/docs/rockchip-io-domain/assets/cn-p08-figure1.webp)

*技術図 — 072、ソース CN PDF p.8、cn-p08-figure1.png.*

<!-- Source CN PDF p.8, unit 43 -->

### 4.3 DTS の構成 {#43-configure-dts}

<!-- Source CN PDF p.8, unit 44 -->

特定された供給名と物理的ソースで、DTSのレギュレータ`vcc1v8_dvp`を見つけて、`bt656-supply = `<&vcc1v8_dvp>`;`を`rk3399-evb.dtsi`に追加します。 同じ方法で他のドメインを設定します。

<!-- Source CN PDF p.8, unit 45 -->

## 5. ハードウェア ピンによって制御されるドメインは通常、未構成のままになります。 {#5-domains-controlled-by-hardware-pins-are-normally-left-unconfigured}

<!-- Source CN PDF p.8, unit 46 -->

一部のRockchip IOドメインは、ハードウェアピンによって既に管理されています。カーネルDTSは通常、それらを構成しないため、既存のハードウェア状態が保存されます。 FlashとeMMC IOドメインは、この方法で一般的に制御されます。

<!-- Source CN PDF p.8, unit 47 -->

TRM レジスタの説明では、ピンによって制御されるドメインを識別し、ピンの入力電圧がドメイン構成をどのように決定するかを説明します。 GRF による構成は代替手段であり、2 つの制御方法が可能です。

<!-- Source CN PDF p.8, unit 48 -->

例えば、RK3368 TRMとRK3368-EVBのスキーマには、以下のレジスタとハードウェアピンの定義が含まれています。

<!-- Source CN PDF p.8, unit 49 -->

TRM レジスタの説明:

<!-- Source CN PDF p.8, unit 50 -->

![技術的な図 — 072、CN PDF p.8、cn-p08-figure2.png ソース](/docs/rockchip-io-domain/assets/cn-p08-figure2.webp)

*技術図 — 072、ソース CN PDF p.8、cn-p08-figure2.png.*

表示されているソース図の編集可能な転記。ヘッダーは編集用であり、レジスタ値は変更されません。

| ビット | アクセス | リセット | 分野・意味 |
| --- | --- | --- | --- |
| 14 | RW | 0x0 | flash_poc_controlのフラッシュIOドメインPOC制御選択0:gpio_0b5パッド1で制御:1、IO_VSELのビット2によって制御 |

<!-- Source CN PDF p.8, unit 51 -->

![技術的な図 — 072、CN PDF p.8、cn-p08-figure3.png ソース](/docs/rockchip-io-domain/assets/cn-p08-figure3.webp)

*技術図 — 072、ソース CN PDF p.8、cn-p08-figure3.png.*

表示されているソース図の編集可能な転記。ヘッダーは編集用であり、レジスタ値は変更されません。

| ビット | アクセス | リセット | 分野・意味 |
| --- | --- | --- | --- |
| 2 | RW | 0x1 | flash0_v18sel FLASH0 IOドメイン1.8V電圧選択1'b0:3.3V/2.5V 1'b1:1.8V |

<!-- Source CN PDF p.8, unit 52 -->

ハードウェア回路図:

<!-- Source CN PDF p.9, unit 53 -->

![技術的な図 — 072、CN PDF p.9、cn-p09-figure1.png](/docs/rockchip-io-domain/assets/cn-p09-figure1.webp)

*技術図 — 072、ソース CN PDF p.9、cn-p09-figure1.png.*

<!-- Source CN PDF p.9, unit 54 -->

![技術的な図 — 072、CN PDF p.9、cn-p09-figure2.png](/docs/rockchip-io-domain/assets/cn-p09-figure2.webp)

*技術図 — 072、ソース CN PDF p.9、cn-p09-figure2.png.*

表示されているソース図の編集可能な転記。ヘッダーは編集用であり、レジスタ値は変更されません。

| FLASH_VOL_SEL | FLASH_IOの電圧 |
| --- | --- |
| 1.8V または 2.5V または 3.3V | 1.8V ドライバー IO |
| 0V | 3.3V ドライバー IO |

回路図には、`FLASH_VOLTAGE_SEL=0 FLASH_IO=3.3V` と `FLASH_VOLTAGE_SEL=1 FLASH_IO=1.8V` というラベルも付けられています。これらはソース回路の注釈であり、ユニバーサル ピン公差ではありません。

<!-- Source CN PDF p.9, unit 55 -->

## 6. .. DTSから欠落した規制当局の取り扱い {#6-handling-a-regulator-missing-from-dts}

<!-- Source CN PDF p.9, unit 56 -->

関連するレギュレータが見つからない場合、設計では PMIC を使用せず、代わりに単純な固定電源を接続することがあります。固定レギュレータ定義を DTS に追加します。通常、3.3v と 1.8v の 2 つのレギュレータで十分です。

<!-- Source CN PDF p.9, unit 57 -->

次の例は `rk3229-evb.dts` からのものです。実際のハードウェアが 1.8v を使用するか 3.3v を使用するかを決定し、一致するレギュレータを選択します。

<!-- Source CN PDF p.9, unit 58 -->

```text
    regulators {
       compatible = "simple-bus";
       #address-cells = <1>;
       #size-cells = <0>;
       vccio_1v8_reg: regulator@0 {
           compatible = "regulator-fixed";
           regulator-name = "vccio_1v8";
           regulator-min-microvolt = <1800000>;
           regulator-max-microvolt = <1800000>;
           regulator-always-on;
       };
       vccio_3v3_reg: regulator@1 {
           compatible = "regulator-fixed";
           regulator-name = "vccio_3v3";
           regulator-min-microvolt = <3300000>;
           regulator-max-microvolt = <3300000>;
           regulator-always-on;
       };
    };
&io_domains {
    status = "okay";
    vccio1-supply = <&vccio_3v3_reg>;
    vccio2-supply = <&vccio_1v8_reg>;
    vccio4-supply = <&vccio_3v3_reg>;
};
```

<!-- Source CN PDF p.10, unit 60 -->

## 7. . よくある質問 {#7-frequently-asked-questions}

<!-- Source CN PDF p.10, unit 61 -->

### 7.1 ピンのドメイン レジスタが正しいかどうかを確認する {#71-check-whether-a-pins-domain-register-is-correct}

<!-- Source CN PDF p.10, unit 62 -->

予期しないピン電圧は、パワードメイン設定の問題を示すかもしれません。例えば、RK3399ソフトウェアでは、GPIO2_B1 Highを設定していますが、測定された電圧は間違っています。レジスタが読み込まれるとGPIO muxモードと高出力が確認されると、io-domainは誤って設定されます。上記の設定手順を再編集することでドメインレジスタをチェックしてください。

<!-- Source CN PDF p.10, unit 63 -->

まずは、回路図やデータシートからドメインを識別します。このRK3399例では、GPIO2_B1はAPIO2_VDDに所属し、VCC1V8_DVPに接続されています。

<!-- Source CN PDF p.10, unit 64 -->

![技術的な図 — 072、CN PDF p.10、cn-p10-figure1.png ソース](/docs/rockchip-io-domain/assets/cn-p10-figure1.webp)

*技術図 — 072、ソース CN PDF p.10、cn-p10-figure1.png.*

<!-- Source CN PDF p.11, unit 65 -->

![技術的な図 — 072、CN PDF p.11、cn-p11-figure1.png ソース](/docs/rockchip-io-domain/assets/cn-p11-figure1.webp)

*技術図 — 072、ソース CN PDF p.11、cn-p11-figure1.png.*

<!-- Source CN PDF p.11, unit 66 -->

`rockchip-io-domain.txt` で対応するソフトウェア名を見つけます。ここでのドメイン名は `bt656` です。

<!-- Source CN PDF p.11, unit 67 -->

![技術的な図 — 072、CN PDF p.11、cn-p11-figure2.png](/docs/rockchip-io-domain/assets/cn-p11-figure2.webp)

*技術図 — 072、ソース CN PDF p.11、cn-p11-figure2.png.*

スクリーンショットからのコピー可能なバインディングの抜粋 (ソースは `-supply` サフィックスやコロンなしで `gpio1830` を書き込みます。暗黙的に正規化しないでください):

```text
Possible supplies for rk3368 pmu-domains:
- pmu-supply:    The supply connected to PMUIO_VDD.
- vop-supply:    The supply connected to LCDC_VDD.

Possible supplies for rk3399:
- bt656-supply:  The supply connected to APIO2_VDD.
- audio-supply:  The supply connected to APIO5_VDD.
- sdmmc-supply:  The supply connected to SDMMC0_VDD.
- gpio1830      The supply connected to APIO4_VDD.

Possible supplies for rk3399 pmu-domains:
- pmu1830-supply:The supply connected to PMUIO2_VDD.
```

RK3368 PMUドメインは、PMUIO_VDD/LCDC_VDDにmpmu / vopをマップします。 RK3399は、bt656 / audio / sdmmc / gpio1830をAPIO2_VDD / APIO5_VDD / SDMMC0_VDD / APIO4_VDDにマップします。 PMUIO2_VDDにPMU供給マップ

<!-- Source CN PDF p.11, unit 68 -->

TRM 内のレジスタを見つけて、`io` または別の適切なツールを使用して読み取ります。塩基は通常 GRF または PMUGRF です。ここで、bt656 はオフセット `0xe640` のビット 0 であり、GRF ベース `0xff770000` です。シリアル端末で `io -4 0xff77e640` を実行します。 bit0 が 1 の場合、設定された範囲は 1.8v で、VCC1V8_DVP と一致しており、DTS エントリは正しいです。 bit0 が 0 の場合、3.3v が選択され、VCC1V8_DVP と矛盾するため、エントリは間違っています。これらのアドレスは、任意のボードではなく、ソースの RK3399 サンプルに適用されます。

<!-- Source CN PDF p.11, unit 69 -->

![技術的な図 — 072、CN PDF p.11、cn-p11-figure3.png ソース](/docs/rockchip-io-domain/assets/cn-p11-figure3.webp)

*技術図 — 072、ソース CN PDF p.11、cn-p11-figure3.png.*

表示されているソース図の編集可能な転記。ヘッダーは編集用であり、レジスタ値は変更されません。

| ビット | アクセス | リセット | 分野・意味 |
| --- | --- | --- | --- |
| 3 | RW | 0x0 | gpio1833_gpio4cd_ms |
| 2 | RW | 0x0 | sdmmc_gpio4b_ms |
| 1 | RW | 0x0 | audio_gpio3d4a_ms |
| 0 | RW | 0x0 | bt656_gpio2ab_ms |

スクリーンショットには `gpio1833_gpio4cd_ms` が表示されていますが、バインディングのスクリーンショットでは `gpio1830` が使用されています。両方のソース スペルを保持し、一致する TRM/BSP と照合して検証します。

<!-- Source CN PDF p.12, unit 70 -->

### 7.2 不正な io-domain レジスタ {#72-incorrect-io-domain-registers}

<!-- Source CN PDF p.12, unit 71 -->

不正なレジスタ構成の一般的な原因は次のとおりです。

<!-- Source CN PDF p.12, unit 72 -->

設定されたレギュレータ電圧が間違っています。

<!-- Source CN PDF p.12, unit 73 -->

レギュレータが設定されていないか、有効になっていません。

<!-- Source CN PDF p.12, unit 74 -->

レギュレーターは io-domain ドライバーよりも後でロードされるため、ドライバーの取得に失敗します。

{% endraw %}
