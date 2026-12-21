---
title: RockchipPCIe開発者ガイド:リソース、DTS、EP、DMA、デバッグとトラブルシューティング
description: RockchipPCIe開発者ガイド:リソース、DTS、EP、DMA、デバッグとトラブルシューティング — V6.29.0
excerpt: RockchipPCIe開発者ガイド:リソース、DTS、EP、DMA、デバッグとトラブルシューティング — V6.29.0
translation_key: 107-rockchip-pcie
slug: 107-rockchip-pcie
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- DMA
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipPCIe開発者ガイド:リソース、DTS、EP、DMA、デバッグとトラブルシューティング

Rockchipプラットフォームリファレンス、V6.29.0 ソース。実際のArmSoMボード SoC、PCIe配線/PHY、SDK/BSP、カーネル、周辺機器および電力設計を確認します。これは、ユニバーサルボードのサポートを認証しません。例、レジスタ、パッチはソース材料ではなく、ArmSoMハードウェア検証です。中国語は中国図を使用しています。他の言語は英語図を使用します。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## ソースチップとカーネルのカバレッジ {#source-chip-and-kernel-coverage}

<!-- Source PDF p.2: technical product-version table, not audience/revision history -->

| チップ | カーネルのバージョン |
| --- | --- |
| RK1808 | 4.4, 4.19 |
| RK3528 | 4.19, 5.10, 6.1 |
| RK3562 | 5.10, 6.1 |
| RK3566/RK3568 | 4.19, 5.10, 6.1 |
| RK3576 | 6.1 |
| RK3588 | 5.4, 5.10, 6.1 |

RK3399は、異なるPCIeコントローラーIPを使用し、このガイドの外にあります。 Rockchip_RK3399_Developer_Guide_PCIe_CNを参照してください。

<!-- en PDF p.11 -->

## 1. . チップリソース紹介 {#1-chip-resource-introduction}

<!-- en PDF p.11 -->

アドレスは、チップ内の各コントローラーによって割り当てられるバー(ベースアドレス登録)スペースの範囲です。各チップのTRM(技術参照マニュアル)でPCIe章の下にある内部アドレスマッピングセクションを参照してください。 参照するキーワードは、PCIeアウトバウンドメモリです。 各コントローラの対応テーブルには、32ビットバーと64ビットバーの両方の開始アドレス(Baseアドレス)と合計サイズ(Address length)が含まれています。 メモ: 周辺エリア(EM)と共有スペース(M)は、このスペースを構成しません。

<!-- en PDF p.11 -->

### 1.1 RK1808 {#11-rk1808}

<!-- en PDF p.11 -->

| リソース | モード | レーン スプリット | DMA | IOMMU | ASPM | 備考 | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 2レーン | RC/EP | いいえ | 2 読み込みチャネル + 2 書き込みチャネル | いいえ | L0s/L1 | 内部クロック | 65535 |

<!-- en PDF p.11 -->

### 1.2 RK3528 {#12-rk3528}

<!-- en PDF p.11 -->

| リソース | モード | レーン スプリット | DMA | IOMMU | ASPM | 備考 | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | いいえ | いいえ | ALL | 内部クロック | 32 |

<!-- en PDF p.11 -->

### 1.3 RK3562 {#13-rk3562}

<!-- en PDF p.11 -->

| リソース | モード | レーン スプリット | DMA | IOMMU | ASPM | 備考 | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | いいえ | いいえ | ALL | 内部クロック | 32 |

<!-- en PDF p.12 -->

### 1.4 RK3566 {#14-rk3566}

<!-- en PDF p.12 -->

| リソース | モード | レーン スプリット | DMA | IOMMU | ASPM | 備考 | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | いいえ | いいえ | L0s/L1 | 内部クロック | 65535 |

<!-- en PDF p.12 -->

### 1.5 RK3568 {#15-rk3568}

<!-- en PDF p.12 -->

#### 1.5.1 コントローラー {#151-controller}

<!-- en PDF p.12 -->

| リソース | モード | レーン スプリット | DMA | IOMMU | ASPM | 備考 | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | いいえ | いいえ | L0s/L1 | 内部クロック | 65535 |
| PCIe Gen3 x 2レーン | RC/EP | 1レーンRC + 1レーンRC | 2 読まれたチャネル + 2 はチャネルを書きます | いいえ | ALL | 外部オシレーター、pcie30phy だけを支えて下さい | 65535 |
| PCIe Gen3 x 1レーン | RC | 1レーンRC | いいえ | いいえ | ALL | 外部オシレーター、pcie30phy だけを支えて下さい | 65535 |

<!-- en PDF p.12 -->

#### 1.5.2 フィ {#152-phy}

<!-- en PDF p.12 -->

| リソース | DTSノード | 参照クロック | 分割 | コンボの機能 |
| --- | --- | --- | --- | --- |
| pcie30phyの特長 | フィ@fe8c0000 | 外部リンク | 2Lane: デフォルト 1Lane + 1Lane: ロックチップ、複式アパート | PCIe専用 |
| combphy2_psq | フィ@fe840000 | 内部/外部 | - | SATA/RGMII とコンボ |

<!-- en PDF p.12 -->

説明:pcie30phy 2Laneのデフォルト設定は、分割後のPCIe Gen3 x 2レーン、 "PCIe Gen3 x 2レーン"と "PCIe Gen3 x 1レーン"コントローラそれぞれ1ランです。 pcie30phyは、SRNS No SSCの別の refclkアーキテクチャをサポートし、設定基準は1ランです。

<!-- en PDF p.13 -->

付録「RK3568 pcie30phy SRNSパッチ」セクション、標準的な信号の測定キットおよび周辺圧力テストによって信号の一貫性を保障することを推薦します。

<!-- en PDF p.13 -->

### 1.6 RK3576 {#16-rk3576}

<!-- en PDF p.13 -->

| リソース | モード | レーンの割れ目は支えられます | DMA 対応 | IOMMU 対応 | ASPM 対応 | 備考 | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | いいえ | はい | ALL | 内部クロック | 32 |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | いいえ | はい | ALL | 内部クロック | 32 |

<!-- en PDF p.13 -->

### 1.7 RK3588 {#17-rk3588}

<!-- en PDF p.13 -->

RK3588 は、同じハードウェア IP を共有している 5 つの PCIe コントローラーを特色にしますが、異なる構成を持っています。 4レーンDMモードコントローラーの1つがエンドポイント(EP)として使用できますが、もう2レーンと3レーンコントローラはルートコンプレックス(RC)として機能するだけです。 本体のRK3588には、PCIe PHYの2種類が搭載されています。 1つのタイプは、合計4レーンの2つのポートを含むPCIe 3.0 PHYです。 別のタイプは、PCIe 2.0 PHY で、それぞれ1つのレーンで構成され、SATA と USB と組み合わせて使用されます。 4車線PCIe 3.0 PHYは実際の条件に従って割れることができます。 分割後、対応するコントローラーは適切に設定され、ドライバーを変更することなく、全ての構成がデバイスツリーソース(DTS)で完了します。 使用法の限定:

<!-- en PDF p.13 -->

1. PCIe 3.0 PHY を分割した後、PCIe 3.0 x4 コントローラーは 2レーンモードで動作するときの PCIe 3.0 PHY のポート0 と固定され、1レーンモードで動作する際のポート0 lane0 でのみ固定することができます。

<!-- en PDF p.13 -->

2. PCIe 3.0 PHY を分割した後、PCIe 3.0 x2 コントローラーは 2レーンモードで動作する PCIe 3.0 PHY のポート1 と固定され、1レーンモードで動作するときにのみポート1 lane0 とペアリングできます。

<!-- en PDF p.13 -->

3. PCIe 3.0 PHY が 4 1 レーン単位に分割されると、PCIe 3 PHY の port0 lane1 は PCIe 2 x1 l0 コントローラーと固定的にペアリングでき、port1 lane1 は PCIe 2 x1 l1 コントローラーとのみ固定してペアリングできます。

<!-- en PDF p.13 -->

4. EPモードで動作するPCIe 3.0 x4コントローラーは、4レーンモードまたは2レーンモードをPCIe 3.0 PHYのport0で使用でき、PCIe 3.0 PHYのポート1の2レーンはRCとして他のコントローラーと協力することができます。 デフォルトでは、一般的なクロックを基準時計として使用する場合、それはEPモードで動作するPCIe 3.0 PHYポート0のlane0のためにはできません。 つまり、RCレーン1が他のコントローラと衝突する可能性があるため、他のコントローラと衝突してRCを動作させるため、他のコントローラと接続します。

<!-- en PDF p.13 -->

5. RK3588 PCIe 3.0 PHY の 1 つの港だけが使用される場合、他の港はまだ動力を与えられる必要があり、reclk のような他の信号は基づかせることができます。

<!-- en PDF p.14 -->

![オリジナル英語図 — 14](/docs/rockchip-pcie/assets/en-p014-figure-01.webp)

*オリジナル英語図 — 14*

<!-- en PDF p.15 -->

#### 1.7.1 コントローラー {#171-controller}

<!-- en PDF p.15 -->

| リソース | モード | DTSノード | 利用可能なPHY | 内部 DMA | 対応ASPM | 対応する IOMMU | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen3 x 4レーン | RC/EP | pcie3x4:pcie@fe150000 | pcie30phyの特長 | 2 読み込みチャネル + 2 書き込みチャネル | ALL | はい | 63353 |
| PCIe Gen3 x 2レーン | RCのみ | pcie3x2:pcie@fe160000 | pcie30phyの特長 | いいえ | ALL | はい | 63353 |
| PCIe Gen3 x 1レーン | RCのみ | pcie2x1l0:pcie@fe170000 | pcie30phy、combphy1_ps | いいえ | ALL | はい | 63353 |
| PCIe Gen3 x 1レーン | RCのみ | pcie2x1l1:pcie@fe180000 | pcie30phy、combphy2_psu | いいえ | ALL | はい | 63353 |
| PCIe Gen3 x 1レーン | RCのみ | pcie2x1l2:pcie@fe190000 | combphy0_ps | いいえ | ALL | はい | 63353 |

<!-- en PDF p.15 -->

#### 1.7.2 フィ {#172-phy}

<!-- en PDF p.15 -->

| リソース | DTSノード | 参照クロック | 分割 | コンボ サポート |
| --- | --- | --- | --- | --- |
| pcie30phyの特長 | フィ@fee80000 | 外部リンク | 4Lane1: PHY_MODE_PCIE_AGGREGATION 2Lane+2Lane: PHY_MODE_PCIE_NANBNB 2Lane+1Lane+1Lane: PHY_MODE_PCIE_NANBBI 1Lane4: PHY_MODE_PCIE_NABIBI | PCIe の特定 |
| combphy0_ps | フィ@fee00000 | 内部/外部 | - | SATAと組み合わせる |
| combphy1_ps | フィ@fee10000 | 内部/外部 | - | SATAと組み合わせる |
| combphy2_psu | フィ@フェー20000 | 内部/外部 | - | SATA/USB3 と組み合わせる |

<!-- en PDF p.15 -->

説明:pcie30phyは独立したreclkアーキテクチャをサポートしていません。

<!-- en PDF p.15 -->

### 1.8 RK3588S {#18-rk3588s}

<!-- en PDF p.15 -->

RK3588SのPCIeインターフェースは、シングルレーンコントローラー2台と1対1対応のPCIe 2.0で使用できるシングルレーンcomboPHYsを1対1で使用しています。

<!-- en PDF p.16 -->

#### 1.8.1 コントローラー {#181-controller}

<!-- en PDF p.16 -->

| リソース | モード | DTSノード | 利用可能なPHY | 内部 DMA | ASPM | IOMMU | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen3 x 1レーン | RCのみ | pcie2x1l1:pcie@fe180000 | combphy2_psu | いいえ | ALL | はい | 65535 |
| PCIe Gen3 x 1レーン | RCのみ | pcie2x1l2:pcie@fe190000 | combphy0_ps | いいえ | ALL | はい | 65535 |

<!-- en PDF p.16 -->

#### 1.8.2 フィ {#182-phy}

<!-- en PDF p.16 -->

| リソース | DTSノード | 参照クロック | スプリット | SATA/USB3 とコンボ |
| --- | --- | --- | --- | --- |
| combphy0_ps | フィ@fee00000 | 内部/外部 | - | SATAと組み合わせる |
| combphy2_psu | フィ@フェー20000 | 内部/外部 | - | SATA/USB3 と組み合わせる |

<!-- en PDF p.16 -->

## 2. . DTS の設定 {#2-dts-configuration}

<!-- en PDF p.16 -->

### 2.1 構成のキー ポイント {#21-configuration-key-points}

<!-- en PDF p.16 -->

PCIe の構成は大抵固定され、ボードレベル DTS で設定する必要がある多くの変数はありません。設定の次のキーポイントを参照してください。

<!-- en PDF p.16 -->

1. コントローラー/PHY 有効: スキームを決定した後、スキーマティック ダイアグラムに従って正しいコントローラーと PHY を有効にします。コントローラーのインデックスと PHY は、RK3588 の PCIe2x1l0 が combphy0_ps に応答しないため、シーケンシャル的に一致できないことに注意してください。

<!-- en PDF p.16 -->

2. コントローラー: コントローラー(RK3588のPCIe2x1l0およびPCIe2x1l1)は複数のPHY選択を、機構の設計に従って正しく「物理的」構成しますあります;

<!-- en PDF p.16 -->

3. コントローラー:RCとして、回路図のPCIEの「PERSTn」信号に対応する「リセット-gpios」を構成する必要が通常あります。

<!-- en PDF p.16 -->

4. コントローラー:RCとして、PCIEの「PWREN」gpio信号によって制御される固定調整装置に対応する「vpcie3v3供給」を構成する必要があるかもしれません;

<!-- en PDF p.16 -->

5. コントローラー:EPとして使用される場合、EPモードの対応する文字列に「互換性のある」を変更する必要があります。

<!-- en PDF p.16 -->

6. PHY: PCIe30phy には、別々に使用できる 4 つのレーンの合計があり、スキームに従って「ロックチップ、pcie30-phymode」モードを正しく設定する必要があります。

<!-- en PDF p.17 -->

### 2.2 RK1808 DTSの構成 {#22-rk1808-dts-configuration}

<!-- en PDF p.17 -->

RK1808 の DTS 構成では、すべての実装モードには、参照できる SDK の evb コードに例が記載されています。以下の表のパターンに従って、適切なコンテンツを、使用するための製品ボードレベルの dts にコピーすることができます。

<!-- en PDF p.17 -->

| リソース | モード | 参照の構成 | コントローラーノード | フィ・ノード | 備考 |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 2レーン | RC | rk1808-evb.dtsi | pcie0@fc400000の特長 | コンフィ | usbdrd_dwc3とusbdrd3を無効にする必要があります |
| PCIe Gen2 x 2レーン | EP | 互換性 = "ロックチップ、rk1808-pcie-ep"、"snps、dw-pcie" を rk1808-evb.dtsi の pcie0 ノードに追加します。 | pcie0@fc400000の特長 | コンフィ | usbdrd_dwc3とusbdrd3を無効にする必要があります |

<!-- en PDF p.17 -->

### 2.3 RK3528 DTSの構成 {#23-rk3528-dts-configuration}

<!-- en PDF p.17 -->

RK3528 の DTS 構成では、実装モードは、SDK の evb コードで参照するすべての例を持ち、下表に示すモードに従ってマッチングコンテンツをコピーして、製品ボードレベルの dts で使用することができます。

<!-- en PDF p.17 -->

| リソース | モード | 参照の構成 | コントローラーノード | フィ・ノード | 注記 |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RC | rk3528-evb2-ddr3-v10.dtsi | pcie2x1@fe4f0000の | combphy_pu | - |

<!-- en PDF p.17 -->

### 2.4 RK356X DTSの構成 {#24-rk356x-dts-configuration}

<!-- en PDF p.17 -->

RK356x の DTS 構成では、実装モードは、参照用の SDK の evb コードに例を記載し、以下の表のパターンに応じてマッチングコンテンツを選択し、製品ボードレベルの DTS にコピーして使用することができます。

<!-- en PDF p.17 -->

#### 2.4.1 RK3562 の dts {#241-rk3562-dts}

<!-- en PDF p.17 -->

| リソース | モード | 参照の構成 | コントローラーノード | フィ・ノード |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RC | rk3562-evb1-lp4x-v10.dtsi | pcie2x1@ff500000の特長 | combphy_pu |

<!-- en PDF p.18 -->

#### 2.4.2 RK3566 の dts {#242-rk3566-dts}

<!-- en PDF p.18 -->

| リソース | モード | 参照の構成 | コントローラーノード | フィ・ノード |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RC | rk3566-evb1-ddr4-v10.dtsi | pcie2x1@fe260000の | combphy2_psq |

<!-- en PDF p.18 -->

#### 2.4.3 RK3568 の dts {#243-rk3568-dts}

<!-- en PDF p.18 -->

| リソース | モード | 参照の構成 | コントローラーノード | フィ・ノード |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RC | rk3568-evb2-lp4x-v10.dtsi | pcie2x1@fe260000の | combphy2_psq |
| PCIe Gen3 x 2レーン | RC | rk3568-evb1-ddr4-v10.dtsi | pcie3x2@fe280000の | pcie30phyの特長 |
| PCIe Gen3 分割 1レーン + 1レーン | RC | rk3568-evb6-ddr3-v10.dtsi | pcie3x2@fe280000 pcie3x1@fe270000 | pcie30phyの特長 |
| PCIe Gen3 x 2レーン | EP | rk3568-iotest-ddr3-v10.dts | pcie3x2@fe280000の | pcie30phyの特長 |

<!-- en PDF p.18 -->

#### 2.4.4 RK3576 の dts {#244-rk3576-dts}

<!-- en PDF p.18 -->

| リソース | モード | 参照の構成 | コントローラーノード | フィ・ノード |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RC | rk3576-test1.dtsi | pcie0@2a200000の特長 | combphy0_ps |
| PCIe Gen2 x 1レーン | RC | rk3576-test1.dtsi | pcie1@2a210000の | combphy1_psu |

<!-- en PDF p.18 -->

### 2.5 RK3588 DTSの構成 {#25-rk3588-dts-configuration}

<!-- en PDF p.18 -->

RK3588 コントローラーと PHY には、SDK の evb コードにリストされていない多数の組み合わせがあります。構成は、キーポイントに基づいて行うことができます。いくつかの典型的な例は、参照のためにここに提供されます。注記: PCIe 3.0 PHY を分割する場合、3.0 PHY の参照クロックチップの有効ピンは、電源ノードを介してすべての分割されたコントローラーによって一括管理する必要があります。これは、次の方法で達成することができます。

<!-- en PDF p.18 -->

1. すべてのコントローラーを持つことは共通のvpcie3v3供給の参照を共有します、または

<!-- en PDF p.18 -->

2. プロパティレギュレータ・ルージョンとレギュレータ・ブートオンでvpcie3v3-supplyノードを構成します。 そうしないと、有効化シグナルはハードウェア設計の「常に有効な状態」状態にハードワイヤーで固定されるべきです。

<!-- en PDF p.19 -->

#### 2.5.1 例1 PCIe 3.0 4-Lane Rootコンプレックス(RC) + 2 PCIe 2.0 (comboPHY) (RK3588 EVB1) {#251-example-1-pcie-30-4-lane-root-complex-rc--2-pcie-20-combophy-rk3588-evb1}

<!-- en PDF p.19 -->

```text
/ {
    vcc3v3_pcie30: vcc3v3-pcie30 {
        compatible = "regulator-fixed";
        regulator-name = "vcc3v3_pcie30";
        regulator-min-microvolt = <3300000>;
        regulator-max-microvolt = <3300000>;
        enable-active-high;
        gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
        startup-delay-us = <5000>;
        vin-supply = <&vcc12v_dcin>;
    };
};

&combphy1_ps {
    status = "okay";
};

&combphy2_psu {
    status = "okay";
};

&pcie2x1l0 {
    phys = <&combphy1_ps PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA5 GPIO_ACTIVE_HIGH>;
    status = "okay";
};

&pcie2x1l1 {
    phys = <&combphy2_psu PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA2 GPIO_ACTIVE_HIGH>;
    pinctrl-names = "default";
    pinctrl-0 = <&rtl8111_isolate>;
    status = "okay";
};

&pcie30phy {
    rockchip,pcie30-phymode = <PHY_MODE_PCIE_AGGREGATION>;
    status = "okay";
};

&pcie3x4 {
    reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};
```

<!-- en PDF p.20 -->

#### 2.5.2 例2 PCIe 3.0 PHY 2ランRC、3 PCIe 2.0 1-Lane (comboPHY) に分割 {#252-example-2-pcie-30-phy-split-into-2-2-lane-rc-3-pcie-20-1-lane-combophy}

<!-- en PDF p.20 -->

```text
/ {
    vcc3v3_pcie30: vcc3v3-pcie30 {
        compatible = "regulator-fixed";
        regulator-name = "vcc3v3_pcie30";
        regulator-min-microvolt = <3300000>;
        regulator-max-microvolt = <3300000>;
        enable-active-high;
        gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
        startup-delay-us = <5000>;
        vin-supply = <&vcc12v_dcin>;
    };
};

&combphy0_ps {
    status = "okay";
};

&combphy1_ps {
    status = "okay";
};

&combphy2_psu {
    status = "okay";
};

&pcie2x1l0 {
    phys = <&combphy1_ps PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA5 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l1 {
    phys = <&combphy2_psu PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA2 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l2 {
    reset-gpios = <&gpio4 RK_PC1 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie30phy {
    rockchip,pcie30-phymode = <PHY_MODE_PCIE_NANBNB>;
    status = "okay";
};
&pcie3x2 {
    reset-gpios = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie3x4 {
    num-lanes = <2>;
    reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};
```

<!-- en PDF p.21 -->

#### 2.5.3 例3:PCIe 3.0 PHY は 4 つの単一の車線に分割しました、PCIe 2.0 の単一車線(Combo PHY)を使用して 1 つ {#253-example-3-pcie-30-phy-split-into-4-single-lanes-one-using-pcie-20-single-lane-combo-phy}

<!-- en PDF p.21 -->

注: ハードウェア指向、pcie2x1l0/pcie2x1l1 インターフェイス PCIe 3.0 PHY 対応する TX/RX 信号、dts は combphy1_ps/combphy2_psu ノードを無効にします。 参照コード:

<!-- en PDF p.21 -->

```text
/ {
    vcc3v3_pcie30: vcc3v3-pcie30 {
        compatible = "regulator-fixed";
        regulator-name = "vcc3v3_pcie30";
        regulator-min-microvolt = <3300000>;
        regulator-max-microvolt = <3300000>;
        enable-active-high;
        gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
        startup-delay-us = <5000>;
        vin-supply = <&vcc12v_dcin>;
    };
};

&combphy0_ps {
    status = "okay";
};

&pcie2x1l0 {
    phys = <&pcie30phy>;
    reset-gpios = <&gpio4 RK_PA5 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l1 {
    phys = <&pcie30phy>;
    reset-gpios = <&gpio4 RK_PA2 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l2 {
    reset-gpios = <&gpio4 RK_PC1 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie30phy {
    rockchip,pcie30-phymode = <PHY_MODE_PCIE_NABIBI>;
    status = "okay";
};

&pcie3x2 {
    num-lanes = <1>;
    reset-gpios = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie3x4 {
    num-lanes = <1>;
    reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};
```

<!-- en PDF p.22 -->

#### 2.5.4 IOMMU サポートを有効にする {#254-enable-iommu-support}

<!-- en PDF p.22 -->

PCIe IOMMUの設定を追加

<!-- en PDF p.22 -->

```text
# Enable PCIe IOMMU
--- a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
@@ -3370,7 +3370,7 @@
mmu600_pcie: iommu@fc900000 {
    compatible = "arm,smmu-v3";
    reg = <0x0 0xfc900000 0x0 0x200000>;
    interrupts = <GIC_SPI 369 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 371 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 374 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 367 IRQ_TYPE_LEVEL_HIGH>;
                interrupt-names = "eventq", "gerror", "priq", "cmdq-sync";
                #iommu-cells = <1>;
-               status = "disabled";
+               status = "okay";
};

# Controllers requiring IOMMU should reference iommu-map as needed, ensuring numerical matching with msi-map
--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -548,6 +548,7 @@
                num-viewport = <8>;
                max-link-speed = <3>;
                msi-map = <0x0000 &its1 0x0000 0x1000>;
+               iommu-map = <0x0000 &mmu600_pcie 0x0000 0x1000>;
                num-lanes = <4>;
                phys = <&pcie30phy>;
                phy-names = "pcie-phy";
@@ -603,6 +604,7 @@
                num-viewport = <8>;
                max-link-speed = <3>;
                msi-map = <0x1000 &its1 0x1000 0x1000>;
+               iommu-map = <0x1000 &mmu600_pcie 0x1000 0x1000>;
                num-lanes = <2>;
                phys = <&pcie30phy>;
                phy-names = "pcie-phy";
@@ -658,6 +660,7 @@
                num-viewport = <4>;
                max-link-speed = <2>;
                msi-map = <0x2000 &its0 0x2000 0x1000>;
+               iommu-map = <0x2000 &mmu600_pcie 0x2000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy1_ps PHY_TYPE_PCIE>;
                phy-names = "pcie-phy";
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
index 9e19b61..b77a073 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
@@ -6319,6 +6319,7 @@
                num-viewport = <4>;
                max-link-speed = <2>;
                msi-map = <0x3000 &its0 0x3000 0x1000>;
+               iommu-map = <0x3000 &mmu600_pcie 0x3000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy2_psu PHY_TYPE_PCIE>;
                phy-names = "pcie-phy";
@@ -6373,6 +6374,7 @@
                num-viewport = <4>;
                max-link-speed = <2>;
                msi-map = <0x4000 &its0 0x4000 0x1000>;
+               iommu-map = <0x4000 &mmu600_pcie 0x4000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy0_ps PHY_TYPE_PCIE>;
                phy-names = "pcie-phy";
```

<!-- en PDF p.23 -->

Kernel5.10_PCIe_MMU_support.zip または Kernel6.1_PCIe_MMU_support.zip をこのドキュメントの付録に記載された「開発リソース取得アドレス」から取得し、圧縮パッケージに含まれるパッチを適用します。 Note: Linuxカーネルの初期化をサポートできないため

<!-- en PDF p.24 -->

IOMMUシステムと複数のバージョンを同時に組み合わせて、このパッチは変更のためにカスタマイズされています。 グラフィックやマルチメディア関連のIPが要求されていない場合は、パッチが省略でき、CONFIG_ROCKCHIP_IOMMUコンフィグ項目は無効にすることができます。

<!-- en PDF p.24 -->

### 2.6 DTSプロパティの説明 {#26-dts-property-description}

<!-- en PDF p.24 -->

#### 2.6.1 共通コントローラー DTS の構成 {#261-common-controller-dts-configurations}

<!-- en PDF p.24 -->

1. 互換性 = <?>; オプションの構成項目: この項目は、PCIe インターフェイスが RC モードまたは EP モードを使用しているかどうかを設定します。 のために、RCとして機能するRK3568は、それは互換性のある = "ロックチップ、rk3568-pcie"、snps、dw-pcie"として構成されなければならない;そしてそれがEPモードに変える必要があるならば、それは互換 = "ロックチップ、rk3568-pcie-ep"、"snps、dw-pcie"に変えるべきである;同様にRK1808、RK3588のために、ちょうどrk3568フィールドをと交換する rk1808とrk3588それぞれ。

<!-- en PDF p.24 -->

2. reset-gpios = <&gpio3 13 GPIO_ACTIVE_HIGH>; 必須設定項目: この項目は、PCIeインターフェイスのPERSTNリセット信号を設定します。 それはスロットかはんだ付けされた装置であるかどうか、回路図上のピンを見つけて正しく設定してください。 そうでなければ、リンクの確立が安定しない可能性は非常に高いです。 また、特別なリマインダー、PCIeインターフェイスの複数のレーンが分割されている場合は、各ノードは異なるラインで構成する必要があります。

<!-- en PDF p.24 -->

3. num-lanes = <4>; オプションの構成項目: この設定は、デフォルトでチップレベルのdtsiで構成されているPCIeデバイスで使用されるレーンの数を設定します。そして調整する必要はありません。 分割可能な物理と組み合わせて使用した場合、実際のハードウェアに従って設定することをお勧めします。

<!-- en PDF p.24 -->

4. max-link-speed = <2>; オプションの構成項目: この設定は、PCIe の帯域幅バージョンを設定します。1 は Gen1、2 は Gen2 を表し、3 は Gen3 を示します。この設定はチップに関連していることに注意すべきであり、原則的に、各ボードのために構成する必要はありません。そのため、チップレベルの dtsi で既に設定されているので、テスト手段として、または顧客のボード設計が異常な後ダウングレードの手段として。

<!-- en PDF p.24 -->

5. ステータス = <okay>; 必須設定項目: この構成は、pcie コントローラーノードと対応する phy ノードで同時に有効化する必要があります。

<!-- en PDF p.24 -->

6. vpcie3v3-supply = <&vdd_pcie3v3>; オプションの構成項目: PCIe周辺機器(原則として、当社のハードウェア参照回路は12V電源と制御用のPCIeスロットの3V3電源を組み合わせるために使用されます。そのため、3v3電源を設定した後、12V電源が一緒に制御されます)。 ボードレベルがPCIe / 規制当局の3V3V3電源を制御する必要がある場合は、関連するディスクリファレンスを参照して、その周辺機器の構成を指示します。

<!-- en PDF p.25 -->

また、PCIe3.0コントローラーである場合、一般に外部100M水晶チップが必要で、この結晶チップの電源は、ハードウェア設計のPCIe周辺機器の3V3と共有されます。 そのため、この項目を構成した後、周辺機器の3V3電源の確認に加え、外部結晶チップのクロック出力が正常かどうか確認する必要があります。 一般的に、外面の結晶チップは、クロックを出力する安定した期間を必要とします。 そのため、時計チップのマニュアルで指定された最小値と、テストマージンを持つベースでは、電源ノードの起動遅延値の値を指定します。 また、電源オフ後にゆっくりと放電するハードウェア設計では、電源ノードのオフオン・デレイ・us 属性の値を指定して、電源とオフ操作が十分に行われるようにします。 rk3568を例にすると、rk3568-evb1-ddr4-v10.dtsiファイル内のvcc3v3_pcieノードに詳細な例が紹介されます。

<!-- en PDF p.25 -->

7. phys 任意構成項目:コントローラーによって使用されるphyの手本参照を構成するのに使用される、あるコントローラーは複数のphysに(RK3588のpcie2x1l0およびpcie2x1l1)、異なったphyの参照方法が変わるかもしれないことに注意されるべきである、comboPHYは次として同じ時間の生理学の働くモードを、指定する必要があります:

<!-- en PDF p.25 -->

```text
phys = <&pcie30phy>;
phys = <&combphy1_ps PHY_TYPE_PCIE>;
```

<!-- en PDF p.25 -->

8. ロックチップ、防備;オプション構成項目:これはRK3568チップのユニークな構成です。 2レーンのpcie3x2を2レーンコントローラーに分割して使用することができます。 特定のコンフィギュレーション方法は、pcie3x1とpcie3x2コントローラノードとpcie30phyをdtsで有効化し、ロックチップ、bifurcationプロパティをpcie3x2とpcie3x1ノードの両方に追加することです。 参照のために、rk3568-evb6-ddr3-v10.dtsiを参照してください。 それ以外の場合は、デフォルトではpcie3x1コントローラーは使用できません。 今回は、lane0はpcie3x2コントローラーで、lane1はpcie3x1コントローラーで使われ、ハードウェアレイアウトは当社の回路図に厳密に従う必要があります。また、このモードの2レーンコントローラはRCモードで同時に動作しなければなりません。 また、PCIe 3.0が2つの単一レーンに分割され、2つの異なる周辺機器に接続された後、特別な注意が必要です。クリスタルと電源は同じルートで制御されます。この時点で、vpcie3v3-supplyをコントローラーの1つに構成しないでください。そうしないと、3v3電圧動作の権利が得られるコントローラは、他のコントローラーに接続された周辺機器の正常な初期化に干渉する原因になります。 今回は、vpcie3v3-supplyに対応するレギュレータを規制boot-onとレギュレータ・アウェイ・オンとして設定する必要があります。

<!-- en PDF p.25 -->

9. prsnt-gpios = <&gpio4 15 GPIO_ACTIVE_LOW>; オプションの構成項目: 有効レベルが検出された場合、周辺回路と関連周辺回路があるかどうかの認識を駆動するために使用される、デバイス検出プロセスはスキップされます。 PCIe電気特性プロトコル文書によると、このgpioは、デバイスが低くなるときに接続されていることを示しています。 基板設計が反対の場合、GPIO_ACTIVE_HIGHに修正して、高レベルなデバイスが接続されていることを示すことができます。 この信号は、PCIe3 と PCIe3 を同じセットで使用せずに同じボードタイプをサポートするために使用されます。pcie コントローラーの初期化中に rcu スタブルのシステム例外を回避します。

<!-- en PDF p.25 -->

10. ロックチップ、パースト・インアクティブ・ミリム = <500>;

<!-- en PDF p.26 -->

オプションの構成項目: デバイスのリセット時間を設定するために使用されます #PERST リセット信号, ミリ秒で. PCIe Express Card Electromechanical Specによると, 下流デバイス電力の最小要件は、安定化し、リリース #PERST は 100ms です, この項目が構成されていない場合, RK ドライバーは 200ms の設定にデフォルト. それはまだ周辺機器の作業要件を満たしていない場合, それは、実際の測定に基づいて、適切な調整することができます.

<!-- en PDF p.26 -->

11. ロックチップ、s2r-perst-inactive-ms = <1>; オプション: スリープウェイクアップ中に#PERSTのリセット時間、ミリ秒単位。省略すると、ロックチップ、パーストインアクティブミリムが等しい。 周辺者が睡眠中に動力を与えられた場合、例えばWi-Fiは、#PERSTは既にリセットで保持されます。 ウェイクアップリセット時間は、0までも短縮できます。

<!-- en PDF p.26 -->

<!-- en PDF p.26 -->

12. ロックチップ、待ち合わせ-リンク-ms = <1>; オプション構成項目: デバイスのリリース後待機時間を設定するために使用されます #PERST リセット信号、ミリ秒で。 この設定は、周辺機器の長い内部初期化のためにシステムがタイミングを外すことを防ぐための内部初期化のための長い時間を必要とするいくつかの周辺機器に使用されます。 現在、この設定が必要な一般的なものは、FPGAと一部のAIコンピューティングカードです。

<!-- en PDF p.26 -->

13. 対応-clkreq; オプションの構成項目: RCモードでのみ有効で、CLKREQN pinctrl iomux が関数 io として設定されていることを確認してください。この属性が存在する場合は、root ポートから下り流デバイス CLKREQN への信号経路の存在を 指定し、ホストブリッジ ドライバー プログラムは CLKREQN シグナルの存在に応じてプログラムできます。例えば、 CLKREQN シグナルがなければ、root ポートが LKREQN にセットされていない場合は、ホストブリッジ ドライバ プログラムが PM1 をサポートしていません。

<!-- en PDF p.26 -->

14. ロックチップ、lpbk-master 特別デバッグ構成: この設定は、PCIe コントローラーを使用して、シミュレーションされたループバックマスター環境を構築し、スレーブモデルを入力するテストの下のデバイスを許可する、それがシミュレートされた検証ラボ RX ループ要件ではないかどうかを構成しない。 また、Gen3 コントローラーは、ループバック スレーブ モードにコンプライアンス モードを構成する必要があることに注意してください。 読者がどのようなループバック テストが何であるかを理解していない場合は、この設定は、この設定が、この問題について尋ねるかどうかは、この設定ではありません。

<!-- en PDF p.26 -->

15. ロックチップ、コンプライアンスモード。 特別なコンプライアンス信号テスト構成:力の順守モードまたはパワーサイクルなしでSMAフィクスチャを使用してテストを入力する。 2要素配列はテストモードとプリセットを指定します。 SMAではロックチップ、コンプライアンスモード=<0 0>;。 はんだ付けされた装置のために両方の価値を修理します: ロックチップ、compliance-mode=<mode preset>;. モード 1, 2, 3 平均 2.5GT, 5.0GT, 8GT. 5GT と 8GT でのみ, プリセット 0–10 は P0-P10 プロトコルの重点設定を表します。 PCIe TX のエンファシスプリセット付録を参照してください。.

<!-- en PDF p.26 -->

<!-- en PDF p.26 -->

16. ロックチップ、キープパワーインサスペンド

<!-- en PDF p.27 -->

オプションの構成項目:RCモードでのみ有効で、周辺者の電源をオフにし、睡眠中にリセットすることを達成しました。システムが眠る後に周辺機器をオフラインで動作させることができます。このモードは、pcieノードがvpcie3v3-supplyを参照する必要があります。

<!-- en PDF p.27 -->

#### 2.6.2 comboPHY dts の設定 {#262-combophy-dts-configuration}

<!-- en PDF p.27 -->

Note: 下記の設定は、RK1808のコンボフィーノードには適用されません。コンボフィノード番号は、Maxの関係を表し、サフィックスは、それぞれp、s、u、q、PCIe、SATA、USB、QSGMIIを表す多重関係を示します。

<!-- en PDF p.27 -->

1. lockchip、ext-refclk 特別デバッグ構成: この設定はコンボフィーの特異的であることに注意してください。 デフォルトでは、コンボフィーは SoC 内部クロック方式を使用します。 例えば、RK356Xでは、デフォルトで24MHzクロックソースを使用するrk3568.dtsiノードを参照することができます。 24MHzクロックソースに加えて、25Mと100Mもサポートし、割り当てられたクロックレート= <24000000>値を希望する周波数に調整する必要があります。 内部クロックソーススキームは最も費用対効果の高いものですので、SDKのデフォルトスキームとして使用されます。 しかし、コンボフィーは外部クリスタルチップクロックソース入力のオプションを引き続き保持します。 時計のスキームを提供するために外部クロッククリスタルチップを使用する必要がある場合は、基板レベルのdtsでPCIeコントローラーが使用するコンボフィーノードにロックチップ、ext-refclkを追加し、割り当てられたクロックレート=ノードに追加して、外部クロックチップ入力の周波数を指定することに注目を払う必要があります。また、24M、25M、100M 3つのギアのみをサポートする。

<!-- en PDF p.27 -->

2. ロックチップ、enable-ssc 特別デバッグ構成: この設定は PCIe が使用するコンフィフィフィフィックノードの対象に特に注意してください。デフォルトでは、コンボフィ出力クロックはスプレッドスペクトラムクロックを有効にしません。 一部の EMI の問題を避ける必要がある場合は、この設定項目を対応するコンフィフィ ノードに追加して SSC を有効にしてください。

<!-- en PDF p.27 -->

#### 2.6.3 PCIe30 PHY DTSの構成 {#263-pcie30-phy-dts-configuration}

<!-- en PDF p.27 -->

1. lockchip、pcie30-phymode オプション設定項目: この設定は、デフォルトは4Lane共有である、適切に設定する必要があるPCIe30 PHYの併用使用モードです。 詳細なオプションコンテンツについては、include/dt-bindings/phy/phy-snps-pcie3.hを参照してください。

<!-- en PDF p.28 -->

```text
/*
 * pcie30_phy_mode[2:0]
 * bit2: aggregation
 * bit1: bifurcation for port 1
 * bit0: bifurcation for port 0
 */
#define PHY_MODE_PCIE_AGGREGATION 4 /* PCIe3x4 */
#define PHY_MODE_PCIE_NANBNB    0   /* P1:PCIe3x2  +  P0:PCIe3x2 */
#define PHY_MODE_PCIE_NANBBI    1   /* P1:PCIe3x2  +  P0:PCIe3x1*2 */
#define PHY_MODE_PCIE_NABINB    2   /* P1:PCIe3x1*2 + P0:PCIe3x2 */
#define PHY_MODE_PCIE_NABIBI    3   /* P1:PCIe3x1*2 + P0:PCIe3x1*2 */
```

<!-- en PDF p.28 -->

### 2.7 数値図に基づくDTSを埋める {#27-fill-dts-based-on-schematic-diagram}

<!-- en PDF p.28 -->

#### 2.7.1 速度の低いIO記述 {#271-low-speed-io-description}

<!-- en PDF p.28 -->

PCIeモジュールのチップ信号接続、データラインと参照クロック差分ペアに加えて、次の低速IOを含む場合があります。

<!-- en PDF p.28 -->

| 低い速度IOの名前 | 機能 | 説明 |
| --- | --- | --- |
| PERSTN | GPIO の出力 | 必須、dts "reset-gpios" 項目を設定する |
| WAKEN | GPIO (PMU ドメイン) 入力 | オプション、機能ドライバーは、PCIeコントローラードライバーが処理しない対応するGPIO割込みおよびウェイクアップソースを登録します。 |
| PWREN | GPIO の出力 | オプションで、dts "vpcie3v3-supply" 項目を設定 |
| CLKREQN | FUNCTION | L1SS をサポートする際に使用、dts の「supports-clkreq」項目を設定 |
| PRSNTN | GPIO入力 | オプションで、dts の "prsnt-gpios" 項目を設定 |

<!-- en PDF p.28 -->

説明: CLKREQN は PCIe の機能機能を使用します。この信号は L1SS 機能だけに必要です。そうしないと、接続されていないままにすることができ、使用すると対応する dts 属性が追加されなければなりません。GPIO ピンでは、それらを ピンセル内の PCIe 関数として構成しないようにします。特定の使用のために、対応する dts 設定を参照してください。PERSTN 信号はプロトコルによって必要な必須信号です。他の信号は、実際のプロジェクト要件に従って構成されます。ピントロールピント ピント ピント ピント ピント の ピン PCIe EPモードの説明は、ドキュメントの関連セクション「Rockchip_Developer_Guide_PCIE_EP_Standard_Card_CN」を参照してください。

<!-- en PDF p.29 -->

#### 2.7.2 DTS の構成方法 {#272-dts-configuration-method}

<!-- en PDF p.29 -->

回路図は、IO信号の観点からハードウェアを記述します。これはPHYインデックスに強く関連しています。RK3588のコントローラとPHYインデックスが一貫していないことを以前述べました。そのため、回路図図を調べるときに特別な注意が必要です。ここでは、フィリングとサンプルの提案がいくつかあります。回路図からDTSノードへのPHYとコントローラーに対応する方法を示します。ハードウェア回路図に基づいてDTSで充填するための推奨手順は次のとおりです。

<!-- en PDF p.29 -->

1. ハードウェアエンジニアがPCIeデバイスを何台使用しているか、複数のPCIeインターフェースが割り当てられているかを確認します。

<!-- en PDF p.29 -->

2. PHY 出力が特定のデバイスで使用される PCIe データ ラインに対応する回路図で識別します。

<!-- en PDF p.29 -->

3. どのコントローラーと PHY が現在のデバイスが使用するのかを決定し、DTS で有効にします。

<!-- en PDF p.29 -->

4. DTS の現在の PCIe インターフェイスで使用されるコントローラーの "phy" 属性とモードが正しく選択されていることを確認します。例えば、 pcie2x1ln コントローラは comboPHY を選択し、 PHY_TYPE_PCIE を指定する必要があります。

<!-- en PDF p.29 -->

5. 同一コンボファイは、SATA、USB、RGMIIなどの複数のコントローラーで共有することができます。また、対応する他のコントローラーがDTSで無効になっているかご確認ください。

<!-- en PDF p.29 -->

6. 現在の PHY に複数の作業モードがあり、設定が正しい場合は、正しいモード構成を必要とする pcie30phy の異なる分割の組み合わせなどを決定します。

<!-- en PDF p.29 -->

7. 現在のPCIeインターフェースで使用している「PERSTn」信号がどのGPIOであるかを決定し、正しくコントローラーDTSノードに構成します。

<!-- en PDF p.29 -->

8. 現在のPCIeインターフェースで使用している「PWREN」信号をGPIOが制御し、正しくコントローラーDTSノードに構成するかを決定します(この設定は、オンボード周辺機器のDTSにも配置できます)。

<!-- en PDF p.29 -->

9. 周辺操作に必要な他のハードウェアの設定。次の図は、RK3588 pcie30phy と、その可能なコントローラーであり、コントローラを表す赤いボックス、PHY 信号を表すピンクボックス、周辺信号を表す緑のボックスです。使用される実際のコントローラーは、周辺信号の接続によって確認することができ、またはそれが正しいかどうかを理解するためにハードウェアエンジニアでチェックすることができます。図は、RK3588 evb1、PCIe3.04e と PCIe4ex4e のスロットが使用される他のコントローラから、すなわち、PCIe4ex3e と接続されていない、

<!-- en PDF p.30 -->

![オリジナル英語図 — 30](/docs/rockchip-pcie/assets/en-p030-figure-01.webp)

*オリジナル英語図30*

<!-- en PDF p.30 -->

次の図は、RK3588 comboPHYとその可能なコントローラであり、コントローラーを表す赤いボックス、PHY信号を表すピンクボックス、周辺信号を代表する緑色のボックスです。 使用される実際のコントローラーは、周辺信号の接続によって確認することができ、またはそれが正しいかどうかを理解するためにハードウェアエンジニアでチェックすることができます。 この図では、Mux0 の PHY (combphy0_ps) は PCIe ではなく SATA モードで動作します。 Mux1 の PHY (combphy1_ps) は PCIe30x1_0 (DTS は pcie2x1l0) で動作し、実際のデバイスが接続されているかどうかを決定する必要がある PCIe モードで動作するかもしれません。 Mux2 の PHY (combphy2_psu) は、動作する機能します。 PCIeネットワークカードを接続するためのPCIeモードでのpcie2x1l1)という名前のPCIe30x1_1(DTS)。

<!-- en PDF p.31 -->

![オリジナル英語図 — 31](/docs/rockchip-pcie/assets/en-p031-figure-01.webp)

*オリジナル英語図 — 31*

<!-- en PDF p.31 -->

次の図は、RK3588 GPIOに対応する信号PCIE30X4_PWREN_Hによって配置することができ、RK3588 evb1のPCIe3.0インターフェイス電源を示し、次にpcie3x4コントローラーDTSに記入しました。

<!-- en PDF p.32 -->

![オリジナル英語図 — 32](/docs/rockchip-pcie/assets/en-p032-figure-01.webp)

*オリジナル英語図 — 32*

<!-- en PDF p.32 -->

### 2.8 Wi-Fi モジュール デバイスツリー ライティング例 {#28-wi-fi-module-device-tree-writing-example}

<!-- en PDF p.32 -->

Wi-Fi モジュールは一般に、PCIe2.0 インターフェイスに接続しているため、コンボフィーの多重化関係は複雑で、その電力使用量、スリープモード、およびリセット要件は他のデバイスとは異なる。 参照のためのデバイスツリーライティング例は次のとおりです。

<!-- en PDF p.32 -->

1. Wi-Fi モジュールで使われるコンボフィーを理解するための回路図を確認します。コンボフィノード番号はMux関係を示し、サフィックスはp、s、u、q、PCIe、SATA、USB、QSGMIIを表す多重な関係を示します。 この図を例にすると、Wi-Fi は PCIe と SATA の多重化 PCIE20/SATA30 Mux0 に接続されているため、設定された combphy0_ps ノードでなければなりません。

<!-- en PDF p.33 -->

![オリジナル英語図 — 33](/docs/rockchip-pcie/assets/en-p033-figure-01.webp)

*オリジナル英語図 — 33*

<!-- en PDF p.33 -->

2. dtsファイルを検索して、このコンボフィー関数を使用して他のコントローラーノードが信号干渉を防ぐために無効になっていることを確認します。

<!-- en PDF p.33 -->

3. 移動する wifi_reg_on 信号から wireless_wlan PCIe 3.3v のパワーコントロールノードにノードを出力します。

<!-- en PDF p.33 -->

4. 消費電力L1.xを実現する必要がある場合は、「RCモードPM L1サブステートサポート」セクションを参照してください。

<!-- en PDF p.33 -->

5. Wi-Fi がワイヤレス・ウェイクアップ機能を導入する必要がある場合は、wifi_reg_on ピンがスリープ時に高ままであることを確認し、wifi_host_wake ピンは、メインコントローラーへの中断の覚醒を発生させるための非電源オフ PMU IO に接続されます。詳細なハードウェア接続とソフトウェア変更については、当社の SDK リリース文書「Rockchip_Developer_Guide_Linux_WIFI_BT_CN.pdf」の関連セクションを参照してください。

<!-- en PDF p.33 -->

```text
+ vcc3v3_pcie20_wifi: vcc3v3-pcie20-wifi {
+     compatible = "regulator-fixed";
+     regulator-name = "vcc3v3_pcie20_wifi";
+     regulator-min-microvolt = <3300000>;
+     regulator-max-microvolt = <3300000>;
+     enable-active-high;
+    /*
+     * wifi_reg_on is enabled after vbat and vddio are stable, pulled high before reset-gpios, so
+     * it is placed in the PCIe power node to meet the module timing, referring to wifi_poweren_gpio.
+     */
+     pinctrl-0 = <&wifi_poweren_gpio>;
+     startup-delay-us = <5000>;
+     vin-supply = <&vcc12v_dcin>;
+   };

    wireless_wlan: wireless-wlan {
        compatible = "wlan-platdata";
        wifi_chip_type = "ap6275p";
        pinctrl-names = "default";
        pinctrl-0 = <&wifi_host_wake_irq>;
        WIFI,host_wake_irq = <&gpio0 RK_PA0 GPIO_ACTIVE_HIGH>;
+       /* Note: The wifi_reg_on pin also needs to be configured here for the WiFi driver to control */
+       WIFI,poweren_gpio = <&gpio0 RK_PC7 GPIO_ACTIVE_HIGH>;
        status = "okay";
    };
+
+&sata0 {
+    status = "disabled" /* sata0 and pcie2x1l2 share combphy0_ps, ensure it is disabled */
+}
+
+&combphy0_ps {
+    status = "okay"; /* Ensure phy is enabled */
+};
+
+&pcie2x1l2 {
+    reset-gpios = <&gpio3 RK_PD1 GPIO_ACTIVE_HIGH>;
+    rockchip,skip-scan-in-resume;
+    rockchip,perst-inactive-ms = <500>; /* Refer to the Wi-Fi module manual for the required #PERST reset time */
+    vpcie3v3-supply = <&vcc3v3_pcie20_wifi>;
+    status = "okay";
+};

&pinctrl {
     wireless-wlan {
         wifi_poweren_gpio: wifi-poweren-gpio {
+            //PCIE REG ON: Be sure to configure it as pull-up
+            rockchip,pins = <0 RK_PC7 RK_FUNC_GPIO &pcfg_pull_up>;
         };
     };
};
```

<!-- en PDF p.34 -->

## 3. メニュー構成 {#3-menuconfig-configuration}

<!-- en PDF p.34 -->

1. PCIe 関連の機能を使用するには、次の設定を有効にします。

<!-- en PDF p.34 -->

```text
CONFIG_PCI=y
CONFIG_PCI_DOMAINS=y
CONFIG_PCI_DOMAINS_GENERIC=y
CONFIG_PCI_SYSCALL=y
CONFIG_PCI_BUS_ADDR_T_64BIT=y
CONFIG_PCI_MSI=y
CONFIG_PCI_MSI_IRQ_DOMAIN=y
CONFIG_PHY_ROCKCHIP_SNPS_PCIE3=y
CONFIG_PHY_ROCKCHIP_NANENG_COMBO_PHY=y
CONFIG_PCIE_DW=y
CONFIG_PCIE_DW_HOST=y
CONFIG_PCIE_DW_ROCKCHIP=y
CONFIG_PCIEPORTBUS=y
CONFIG_PCIE_PME=y
CONFIG_GENERIC_MSI_IRQ=y
CONFIG_GENERIC_MSI_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN_HIERARCHY=y
```

<!-- en PDF p.35 -->

2. NVMe デバイス(PCIe インターフェースに基づく SSD)、PCIe-to-AHCI デバイス(SATA)、PCIe-to-USB デバイス(XHCI)がデフォルト設定で有効になっているので、必ずご確認ください。Ethernet カード、WiFi などの他のデバイスについては、関連する設定を自分で確認してください。

<!-- en PDF p.35 -->

```text
CONFIG_BLK_DEV_NVME=y
CONFIG_SATA_PMP=y
CONFIG_SATA_AHCI=y
CONFIG_SATA_AHCI_PLATFORM=y
CONFIG_ATA_SFF=y
CONFIG_ATA=y
CONFIG_USB_XHCI_PCI=y
CONFIG_USB_XHCI_HCD=y
```

<!-- en PDF p.35 -->

特別注: デフォルトカーネルは、drivers/ata/ahci.c にリストされている PCIe-to-SATA デバイスのみに対応しています。このリストを超えたデバイスについては、元のメーカーや販売代理店からサポートを依頼してください。

<!-- en PDF p.35 -->

## 4. . 標準EP機能開発 {#4-standard-ep-function-development}

<!-- en PDF p.35 -->

RKシリーズチップのPCIeコントローラーはEPモードをサポートしており、チップを標準PCIe EP製品に開発することができます。EP機能の実装については、「Rockchip_Developer_Guide_PCIE_EP_Standard_Card」を参照してください。

<!-- en PDF p.35 -->

## 5. .. RCモード PM L1 の補助的なサーフェス {#5-rc-mode-pm-l1-substates-support}

<!-- en PDF p.35 -->

RK の主なコントローラーと接続された周辺機器が PCIe PM L1 サブステートをサポートしていることが確認されると、PM L1 サブステート機能を有効にすることでパワー消費量のさらなる最適化が達成できます。特にマザーボード設計がスロット接続されていないデバイスを伴う場合は、PM L1 サブステート機能を有効にしないため、一部のデバイスが正しく機能しない場合は、特に、PM L1 サブステート機能を有効にしないでください。

<!-- en PDF p.36 -->

注意 RK PCIe L1SS 機能には、Tpower_on のタイミングが少なく、10us のタイミングが調整可能で、ほとんどの周辺機器と理論的に互換性があります。ただし、この仕様の厳しい要件は一部の周辺機器に含まれているため、関連する周辺機器メーカーの仕様制約をさらに確認することをお勧めします。 ハードウェア回路設計はPM L1のサブステートを支持します:内部参照クロック方式:ルートコンプレックス(RC)のCLKREQN信号およびエンドポイント(EP)のCLKREQN信号は両端で相互接続されます。外部参照クロック方式:ルートコンプレックス(RC)のCLKREQN信号は、CLOCK_GENの有効ピン(OE)に接続されます。 CLOCK_GENの有効ピン(OE)がアクティブに高ければ、インバータを追加する必要があります。

<!-- en PDF p.36 -->

![オリジナル英語図 — 36](/docs/rockchip-pcie/assets/en-p036-figure-01.webp)

*オリジナル英語図 — 36*

<!-- en PDF p.36 -->

システムは、デフォルトでPM L1サブステートのサポートを有効にしません。: "supports-clkreq;"プロパティはdtsに追加されません。 カーネルマクロ構成CONFIG_PCIEASPM_POWER_SUPERSAVE=n。

<!-- en PDF p.37 -->

システム 有効PM L1のサブステート サポートは、RC/EPサポートPM L1サブステートと、ASPMの列の下にある「Chip Resource Introduction」セクションで利用可能なRCサポートステータスを確認します。 CLKREQN信号のハードウェア構成:「Hardware Circuit Design Support PM L1サブステート」に準拠していることを確認してください。 CLKREQN信号のソフトウェア構成:CLKREQNイオムックスを機能IOに設定します。 コントローラーノードのソフトウェア構成は、「サポート・クレック・アンド・」プロパティーを追加し、詳細は「DTS Configurable Item 11」の説明を参照します。PM L1サブステートのサポートを有効にします: 方法1: カーネルマクロ設定 CONFIG_PCIEASPM_POWER_SUPERSAVE=y 方法2: WIFIなどの周辺機器によっては、ドライバー内のPM L1サブステートを有効にできます。 説明:上記の条件が厳密に満たされていない場合、カーネルのマクロ設定を有効にするように試みが行われた場合、PCIeリンクは異常な状態に入り、ウェイクアップに失敗する可能性があります。 カーネルソースコードが最新で、L1SSのサポートパッチが含まれていることを確認してください:コミットe18dfa93 PCI:ロックチップ:dw:サポートPM L1クロック除去。

<!-- en PDF p.37 -->

## 6. .. プラグ・プラグ・イベントのGPIOベースの検出機構 {#6-gpio-based-detection-mechanism-for-plug-and-unplug-events}

<!-- en PDF p.37 -->

### 6.1 ハードウェア要件 {#61-hardware-requirements}

<!-- en PDF p.37 -->

1. PCIeスロットのPRSNTN_1は、検出ピンとして機能するためにメインコントローラーのGPIOに接続する必要があります。

<!-- en PDF p.37 -->

2. PCIeデバイスの電源は、電源オン/オフのためのソフトウェアによって制御可能でなければなりません。

<!-- en PDF p.37 -->

### 6.2 ソフトウェア要件 {#62-software-requirements}

<!-- en PDF p.37 -->

1. 応募作品には、以下の事項を必ずご記入の上、パッチの事業内容にご連絡ください。

<!-- en PDF p.38 -->

```text
commit 4de1a0c19e0f9804ba22e7f5e544fea317913957
Author: Shawn Lin <shawn.lin@rockchip.com>
Date:   Tue Mar 12 16:38:46 2024 +0800

    PCI: rockchip: dw: Add gpio based hotplug
    Change-Id: I49c57755d11cc43bbf7cf9eb23542f5e1e11aaa3

commit 86f3010d7f523c9f5a2e88d9f8f1871ed89da098
Author: Vidya Sagar <vidyas@nvidia.com>
Date:   Sat Oct 1 00:57:45 2022 +0530

    FROMLIST: PCI/hotplug: Add GPIO PCIe hotplug driver
    Change-Id: Iafa798ee4d98f195f5d33d80120da0c569132548
```

<!-- en PDF p.38 -->

2. カーネルは、次の設定が有効になっていることを確認する必要があります。

<!-- en PDF p.38 -->

```text
CONFIG_HOTPLUG_PCI=y
CONFIG_HOTPLUG_PCI_GPIO=y
```

<!-- en PDF p.38 -->

3. DTS 構成参照を次の通りにして下さい

<!-- en PDF p.38 -->

```text
&pcie0 {
  reset-gpios = <&gpio4 RK_PC7 GPIO_ACTIVE_HIGH>;
  vpcie3v3-supply = <&vcc3v3_pcie0>;
  hotplug-gpios = <&gpio4 RK_PC4 IRQ_TYPE_EDGE_BOTH>;
  pinctrl-names = "default";
  pinctrl-0 = <&hot_plug0>;
  status = "okay";
};

&pinctrl {
  pcie {
      hot_plug0: hot-plug0 {
          rockchip,pins = <4 RK_PC4 RK_FUNC_GPIO &pcfg_pull_up>;
      };
  };
};
```

<!-- en PDF p.38 -->

### 6.3 使用制限 {#63-usage-restrictions}

<!-- en PDF p.38 -->

1. 電源を入れたままPCIeデバイスのホットプラグを差し込み、デバイスやコントローラーを簡単に損傷できます。 装置取り外し後の荷役と電源オフの手順には、時間が必要で、急速熱プラグは禁止されています。 再発行前に次の削除ログが表示されるまで待つ:

<!-- en PDF p.39 -->

```text
[   35.680289][  T134] pcieport 0000:00:00.0: Hot-UnPlug Event
[   35.680361][  T134] pcieport 0000:00:00.0: Power Status = 1
[   35.827183][  T134] rk-pcie 2a200000.pcie: rk_pcie_slot_disable
[   35.827303][  T134] pcieport 0000:00:00.0: Hot-UnPlug Event
[   35.827323][  T134] pcieport 0000:00:00.0: Power Status = 0
[   35.827334][  T134] pcieport 0000:00:00.0: Device is already removed
```

<!-- en PDF p.39 -->

2. データの完全性およびシステム安定性を確保するため、システムが削除されるようにデバイスにアクセスを停止することを確実にする必要があります。

<!-- en PDF p.39 -->

3. スイッチのダウンストリームデバイスの個々のホットプラグをサポートすることはできません。このようなニーズがある場合、スイッチは、下流デバイスの個々のホットプラグをサポートしていることを確認し、次に「単一の下流デバイスをオンラインで再スキャンまたは交換する方法」セクションを参照して、再スキャン処理のための一般的なアプリケーションの問題で、同じ効果を達成することができます。

<!-- en PDF p.39 -->

4. 睡眠やスタンバイ状態のデバイスの差し込みや除去を検知するサポートは行いません。

<!-- en PDF p.39 -->

## 7. . カーネル DMATEST {#7-kernel-dmatest}

<!-- en PDF p.39 -->

開発前に、対象となるPCIeコントローラーがDMA転送をサポートするかどうかを確認してください。詳細は「Chip Resource Introduction」セクションを参照してください。 RK PCIe DMAは、カーネルmodule_paraメカニズムに基づいてテスト機構を提供し、Linuxのdmatestフレームワークに類似しています。これは、カーネルレベルのPCIe DMAアプリケーション用にさらなる開発できます。 カーネルバージョンの要件には、少なくとも次のコミットが含まれます。そうでない場合は、パッチのビジネスにお問い合わせください:

<!-- en PDF p.39 -->

```text
commit a7c40cb119703e566d9d5befb8c1a7b0533dd7b7
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Tue Jan 17 17:46:48 2023 +0800

    PCI: rockchip: dw-dmatest: Suppport rc dma

    1.Set rc dma as default
    2.Changet to ep dma by sending command:
            echo 0 > ./sys/module/pcie_dw_dmatest/parameters/is_rc

    Change-Id: I9b16c328c08f220772e487c7c796b8898d74ae10
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- en PDF p.39 -->

マクロの構成をテストして下さい

<!-- en PDF p.39 -->

```text
CONFIG_PCIE_DW_DMATEST=y
CONFIG_ROCKCHIP_PCIE_DMA_OBJ=n
```

<!-- en PDF p.39 -->

環境のPCIe相互接続モデルをセットアップして下さい:

<!-- en PDF p.40 -->

お客様がRK RC - FPGA EP環境を独自のRKローカルテスト設定にセットアップしたのはRK RC(RK dmatest構成) - RK EP (RKチップ相互接続構成) ノート:MPSの設定は、RCとEPの両方が予約メモリを必要とする256Bであり、0x3c000でテストメモリの64MBを予約することをお勧めします(テスト用のデフォルト設定アドレス)他の関連しないPCIeコントローラーのテストを無効にすることをお勧めします 詳細はpcie-dw-misc-dmatest.cソースコードを参照ください。

<!-- en PDF p.40 -->

```text
static int size = 0x20;
module_param(size, int, 0644);
MODULE_PARM_DESC(size, "each packet size in bytes");

static unsigned int cycles_count = 1;
module_param(cycles_count, uint, 0644);
MODULE_PARM_DESC(cycles_count, "how many erase cycles to do (default 1)");

static bool irq;
module_param(irq, bool, 0644);
MODULE_PARM_DESC(irq, "Using irq? (default: false)");

static unsigned int chn_en = 1;
module_param(chn_en, uint, 0644);
MODULE_PARM_DESC(chn_en, "Each bits for one dma channel, up to 2 channels, (default enable chanel 0)");

static unsigned int rw_test = 3;
module_param(rw_test, uint, 0644);
MODULE_PARM_DESC(rw_test, "Read/Write test, 1-read 2-write 3-both(default 3)");

static unsigned int bus_addr = 0x3c000000;
module_param(bus_addr, uint, 0644);
MODULE_PARM_DESC(bus_addr, "Dmatest chn0 bus_addr(remote), chn1 add offset 0x100000, (default 0x3c000000)");

static unsigned int local_addr = 0x3c000000;
module_param(local_addr, uint, 0644);
MODULE_PARM_DESC(local_addr, "Dmatest chn0 local_addr(local), chn1 add offset 0x100000, (default 0x3c000000)");

static unsigned int test_dev;
module_param(test_dev, uint, 0644);
MODULE_PARM_DESC(test_dev, "Choose dma_obj device,(default 0)");

static bool is_rc = true;
module_param_named(is_rc, is_rc, bool, 0644);
MODULE_PARM_DESC(is_rc, "Test port is rc(default true)");
```

<!-- en PDF p.41 -->

例参照1:RCデバイス、チャンネル0、データ書き込み、データ粒度1MB、ループカウント1000、ローカルアドレス0x3c000000、リモートアドレス0x3c000000000000:

<!-- en PDF p.41 -->

```text
echo 0 > ./sys/module/pcie_dw_dmatest/parameters/test_dev
echo 1 > ./sys/module/pcie_dw_dmatest/parameters/is_rc
echo 1 > ./sys/module/pcie_dw_dmatest/parameters/chn_en
echo 1 > ./sys/module/pcie_dw_dmatest/parameters/rw_test
echo 0x100000 > ./sys/module/pcie_dw_dmatest/parameters/size
echo 1000 > ./sys/module/pcie_dw_dmatest/parameters/cycles_count
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/local_addr
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/bus_addr
echo run > ./sys/module/pcie_dw_dmatest/parameters/dmatest
```

<!-- en PDF p.41 -->

例参照2:EPデバイス、チャンネル0/1(デュアルスレッド操作)、読み取り/書き込みデータ、データ粒度8KB、ループカウント10000、ローカルアドレス0x3c000000、リモートアドレス0x3c000000000:

<!-- en PDF p.41 -->

```text
echo 0 > ./sys/module/pcie_dw_dmatest/parameters/test_dev
echo 0 > ./sys/module/pcie_dw_dmatest/parameters/is_rc
echo 3 > ./sys/module/pcie_dw_dmatest/parameters/chn_en
echo 3 > ./sys/module/pcie_dw_dmatest/parameters/rw_test
echo 0x2000 > ./sys/module/pcie_dw_dmatest/parameters/size
echo 10000 > ./sys/module/pcie_dw_dmatest/parameters/cycles_count
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/local_addr
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/bus_addr
echo run > ./sys/module/pcie_dw_dmatest/parameters/dmatest
```

<!-- en PDF p.41 -->

## 8. . カーネルの安定性統計 {#8-kernel-stability-statistics}

<!-- en PDF p.41 -->

PCIe デバイスは、長時間の動作中に期待される動作から逸脱する可能性があります。解析のための debugfs 情報を取得します。コミット pcie: ロックチップ: dw: デバッグサポートを追加 含まれます。 それ以外の場合は、付属の Appendix で説明されている Redmine から 0001-pcie-rockchip-dw-Add-debugfs-support.patch を取得します。 使用法:

<!-- en PDF p.41 -->

<!-- en PDF p.41 -->

1. 起動列挙ログに、またはdtsiから直接見つけることができる問題のあるデバイスのコントローラアドレスノードを特定します。

<!-- en PDF p.41 -->

2. fe16000.pcie を例にとり、 /sys/kernel/debug/fe160000.pcie ディレクトリに移動します。

<!-- en PDF p.41 -->

3. echo は、すべてのイベント統計機能を無効化するために、 > err_event を無効にします。

<!-- en PDF p.41 -->

4. echo clear > err_event で、イベントの全ての統計情報カウンターをクリアします。

<!-- en PDF p.41 -->

5. echo は、全てのイベント統計機能を有効にするには、 > err_event を有効にします。

<!-- en PDF p.41 -->

6. デバイスエイジングを開始して、例外的なケースを再現します。再生後、猫のdufifoと猫のerr_eventを実行してください。

<!-- en PDF p.42 -->

7. エクスポートされた情報と、この文書の付録にあるDebugfs Export Information Parsing Table を比較して、問題を大体識別します。

<!-- en PDF p.42 -->

## 9. . カーネルAERサポートとインジェクションテストサポート {#9-kernel-aer-support-and-injection-test-support}

<!-- en PDF p.42 -->

AER(Advanced Error Reporting)は、Linuxフレームワークが提供する標準コンポーネントです。さまざまなユーザースペースデーモンに通信エラーを根本化し、障害のある処理メカニズムを確立します。複雑なビジネス環境では、AERインジェクションテストは、例外処理手順を改善するために、さまざまなAERイベントを事前にシミュレートできます。

<!-- en PDF p.42 -->

1. カーネル AER とインジェクション サポートを有効にすると、システム内の /dev/aer_inject ノードを作成します。

<!-- en PDF p.42 -->

```text
CONFIG_PCIEAER=y
CONFIG_PCIEAER_INJECT=y
```

<!-- en PDF p.42 -->

2. カーネルのcmdlineの設定

<!-- en PDF p.42 -->

```text
#Use RK3588-EVB Linux for example,  add pcie_pme=nomsi
--- a/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
@@ -12,7 +12,7 @@ aliases {
        };

        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all";
+               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all pcie_pme=nomsi";
        };
```

<!-- en PDF p.42 -->

3. 正しいサービスを入手して、aer irqサービスを登録してください

<!-- en PDF p.42 -->

```text
# check the cmdline for sure we set pcie_pme=nomsi
cat /proc/cmdline
# check the irq
root@debian:/userdata# cat /proc/interrupts | grep aerdrv
 60:      0      0      0      0      0      0     0     0     INTx   0 Edge      PCIe PME, aerdrv, PCIe bwctrl
 63:      0      0      0      1      0      0     0     0     INTx   0 Edge      PCIe PME, aerdrv
110:      0      0      0      0      0      0     0     0     INTx   0 Edge      PCIe PME, aerdrv
```

<!-- en PDF p.42 -->

4. 本文書の付録に記載された「開発資源取得アドレス」から、AER 注射ツールをアーインジェクトします。

<!-- en PDF p.43 -->

5. 対象となるPCIeデバイスのアドレスを調べてテストを行います。

<!-- en PDF p.43 -->

```text
# Use lspci to obtain the PCIe device address. Example with network card 01:00.0:
00:00.0 PCI bridge: Rockchip Electronics Co., Ltd Device 3576 (rev 01)
01:00.0 Network controller: Broadcom Inc. and subsidiaries Device 449d (rev 02)
```

<!-- en PDF p.43 -->

4. スクリプト(例)を作成します。

<!-- en PDF p.43 -->

```text
# Example script name: aer.txt, content:

AER
BUS 1 DEV 0 FN 0        // BUS, DEV, FN correspond to the BDF of the DUT (Device Under Test)
COR_STATUS BAD_TLP      // Test correctable error: bad TLP
HEADER_LOG 0 1 2 3

AER
BUS 1 DEV 0 FN 0        // BUS, DEV, FN correspond to the BDF of the DUT
UNCOR_STATUS COMP_ABORT // Test uncorrectable error: completion abort
HEADER_LOG 4 5 6 7
```

<!-- en PDF p.43 -->

正しい間違いのために、BAD_TLPの横に、有効なタイプは下記のものを含んでいます:RCVR、BAD_DLLP、REP_ROLL、REP_TIMER。 誤ったエラーについては、COMP_ABORTの横に、有効なタイプは下記のものを含んでいます: TRAIN、DLP、POISON_TLP、FCP、COMP_TIME、UNX_COM、RX_OVE、MALF_TLP、ECRC、UNSUP。単一のスクリプトはさまざまな注射構成を実行できます。必要に応じてカスタマイズします。

<!-- en PDF p.43 -->

5. テストスクリプトを実行します。

<!-- en PDF p.43 -->

```text
root@rk3576-buildroot:/data# ./aer-inject aer.txt
[  459.689869] pcieport 0000:00:00.0: aer_inject: Injecting errors 00000040/00000000 into device 0000:01:00.0
[  459.690302] pcieport 0000:00:00.0: AER: Corrected error message received from 0000:01:00.0
[  459.690376] pci 0000:01:00.0: PCIe Bus Error: severity=Corrected, type=Data Link Layer, (Receiver ID)
[  459.690404] pci 0000:01:00.0:   device [14e4:449d] error status/mask=00000040/00002000
[  459.690434] pci 0000:01:00.0:    [ 6] BadTLP
```

<!-- en PDF p.43 -->

## 日 時 カーネルエラーインジェクションテストサポート {#10-kernel-error-injection-test-support}

<!-- en PDF p.43 -->

PCIeリンクがRCエンドポイント機能ドライバのテストを必要とする場合、ビジネスモデル/EPエンドポイントファームウェア/デュプレックスハードウェアIPエラー耐性、エラーインジェクションテストは、2つのパーティ間の相互作用中に発生する可能性のあるエラーの種類をシミュレートし、デュアルエンドソフトウェアとIPの安定性を評価することができます。 使用法方法:

<!-- en PDF p.43 -->

```text
(1) The following commit needs to be included
commit fe835d5fd3329ba629f8c4290c818ef4b8f9895d
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Wed Sep 4 17:04:37 2024 +0800

    PCI: rockchip: dw: Add fault injection support
    Change-Id: Ib214cc1be565bf16bafb6a847215572f35c43753

(2) The functionality described in the "Kernel Stability Statistical Information" section of this document needs to be enabled, and the corresponding controller directory needs to be entered

(3) echo "einj_number enable_or_disable error_type error_number" > fault_injection
    |-------------------|----------------------------------------------------------|
    | Value             |         Meaning                                            |
    |-------------------|----------------------------------------------------------|
    |einj_number:       |Error injection group number, only supports 0 to 6, other values are invalid                         |
    |-------------------|----------------------------------------------------------|
    |enable_or_disable: |Enable or disable error injection, 0 means disable, 1 means enable, other values are invalid      |
    |-------------------|----------------------------------------------------------|
    |error_type:        |Error injection type selection, choose the error type corresponding to the einj_number group number as described in the appendix|
    |-------------------|----------------------------------------------------------|
    |error_number:      |Error injection quantity, only supports 0 to 255, other values are invalid                         |
    |-------------------|----------------------------------------------------------|
    For example, echo "2 1 2 128" > fault_injection, represents enabling einj2 and injecting 128 NAK DLLP packets

(4) Start the PCIe link transmission, for example, NVMe: dd if=/dev/nvme0n1 of=/dev/null bs=1M count=5000

(5) Check if the error occurs: cat err_event
    Rx Recovery Request: 0x1f
    ...
    Tx Nak DLLP: 0x80

(6) Analyze the dual-end software and hardware to see if there are any unexpected software or hardware exceptions
```

<!-- en PDF p.44 -->

## 11.11.11 カーネル PMU パーフ サポート {#11-kernel-pmu-perf-support}

<!-- en PDF p.44 -->

### 11.1 ソフトウェアと構成 {#111-software-and-configuration}

<!-- en PDF p.44 -->

```text
(1) The following five commits must be included:
commit 0270f32f207f5682a729c17e977eb87bba83823e
Author: Shuai Xue <xueshuai@linux.alibaba.com>
Date:   Fri Dec 8 10:56:50 2023 +0800
    UPSTREAM: PCI: Move pci_clear_and_set_dword() helper to PCI header
    Change-Id: I35125190a4dd8ba25e6ec14b4712750605c22285

commit 1b627c690ade9a72e3cd488e2e11edffb5d0e879
Author: Shuai Xue <xueshuai@linux.alibaba.com>
Date:   Fri Dec 8 10:56:49 2023 +0800

    UPSTREAM: PCI: Add Alibaba Vendor ID to linux/pci_ids.h
    Change-Id: I86188f119a42548ab777df0449f7d0a933f34d12

commit dcfa6c8947baeac74ab44ea8f03d3831a062c14b
Author: Shuai Xue <xueshuai@linux.alibaba.com>
Date:   Fri Dec 8 10:56:51 2023 +0800

    BACKPORT: drivers/perf: add DesignWare PCIe PMU driver
    Change-Id: I470f4dc2791168760517c77dd31a4dacd7dab591

commit 6cb6a00862fa29f815412634569e2015f86e397a
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Tue Sep 3 16:24:36 2024 +0800

    perf/dwc_pcie: Add support for Rockchip vendor devices
    Change-Id: I6fde80440d2fa058b38a7d927eb846f477812b5f

commit 50cb3fcd18fb9defe23ba95eb3962a287e957166
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Tue Sep 3 16:24:36 2024 +0800

    PCI: rockchip: dw: Add dwc pmu support for rockchip
    Change-Id: Ia27ee055aa3e63deeb7fd646411c3542b7019288

(2) The kernel must enable the CONFIG_PERF_EVENTS configuration.
(3) The system must integrate the perf tool; if not available, it can be downloaded from the development resource access address mentioned in the appendix of this document.
```

<!-- en PDF p.45 -->

### 11.2 使用法の指示 {#112-usage-instructions}

<!-- en PDF p.45 -->

```text
(1) List all configurations supported by DWC PCIe PMU
root@rk3576-buildroot:/# /userdata/perf list | grep dwc_rootport
  dwc_rootport_0/CFG_RCVRY/                          [Kernel PMU event] #Percentage of time link is in rcvry state
  dwc_rootport_0/L0/                                 [Kernel PMU event] #Percentage of time link is in L0 state
  dwc_rootport_0/L1/                                 [Kernel PMU event] #Percentage of time link is in L1 state
  dwc_rootport_0/L1_1/                               [Kernel PMU event] #Percentage of time link is in L1.1 state
  dwc_rootport_0/L1_2/                               [Kernel PMU event] #Percentage of time link is in L1.2 state
  dwc_rootport_0/L1_AUX/                             [Kernel PMU event] #Status not supported by RK
  dwc_rootport_0/RX_L0S/                             [Kernel PMU event] #Percentage of time RX is in L0s state
  dwc_rootport_0/Rx_CCIX_TLP_Data_Payload/           [Kernel PMU event] #RK does not support CCIX data statistics
  dwc_rootport_0/Rx_PCIe_TLP_Data_Payload/           [Kernel PMU event] #RX TLP data volume
  dwc_rootport_0/TX_L0S/                             [Kernel PMU event] #Percentage of time TX is in L0s state
  dwc_rootport_0/TX_RX_L0S/                          [Kernel PMU event] #Percentage of time both TX and RX are in L0s state
  dwc_rootport_0/Tx_CCIX_TLP_Data_Payload/           [Kernel PMU event] #RK does not support CCIX data statistics
  dwc_rootport_0/Tx_PCIe_TLP_Data_Payload/           [Kernel PMU event] #TX TLP data volume
  dwc_rootport_0/one_cycle/                          [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/rx_ack_dllp,lane=?/                 [Kernel PMU event] #Number of DLLPs acknowledged by RX
  dwc_rootport_0/rx_atomic,lane=?/                   [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/rx_ccix_tlp,lane=?/                 [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/rx_completion_with_data,lane=?/     [Kernel PMU event] #RX completion packets with data
  dwc_rootport_0/rx_completion_without_data,lane=?/  [Kernel PMU event] #RX completion packets without data
  dwc_rootport_0/rx_duplicate_tl,lane=?/             [Kernel PMU event] #Number of RX/TL dup errors
  dwc_rootport_0/rx_io_read,lane=?/                  [Kernel PMU event] #Number of ior packets on RX
  dwc_rootport_0/rx_io_write,lane=?/                 [Kernel PMU event] #Number of iow packets on RX
  dwc_rootport_0/rx_memory_read,lane=?/              [Kernel PMU event] #Number of memr packets on RX
  dwc_rootport_0/rx_memory_write,lane=?/             [Kernel PMU event] #Number of memw packets on RX
  dwc_rootport_0/rx_message_tlp,lane=?/              [Kernel PMU event] #Number of messages received on RX
  dwc_rootport_0/rx_nulified_tlp,lane=?/             [Kernel PMU event] #Number of TLPs discarded due to errors on RX
  dwc_rootport_0/rx_tlp_with_prefix,lane=?/          [Kernel PMU event] #Number of TLPs with prefix on RX
  dwc_rootport_0/rx_update_fc_dllp,lane=?/           [Kernel PMU event] #Number of flow control packets received on RX
  dwc_rootport_0/tx_ack_dllp,lane=?/                 [Kernel PMU event] #Number of DLLPs acknowledged by TX
  dwc_rootport_0/tx_atomic,lane=?/                   [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/tx_ccix_tlp,lane=?/                 [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/tx_completion_with_data,lane=?/     [Kernel PMU event] #TX completion packets with data
  dwc_rootport_0/tx_completion_without_data,lane=?/  [Kernel PMU event] #TX completion packets without data
  dwc_rootport_0/tx_configuration_read,lane=?/       [Kernel PMU event] #Number of cfg-r packets on TX
  dwc_rootport_0/tx_configuration_write,lane=?/      [Kernel PMU event] #Number of cfg-w packets on TX
  dwc_rootport_0/tx_io_read,lane=?/                  [Kernel PMU event] #Number of ior packets on TX
  dwc_rootport_0/tx_io_write,lane=?/                 [Kernel PMU event] #Number of iow packets on TX
  dwc_rootport_0/tx_memory_read,lane=?/              [Kernel PMU event] #Number of memr packets on TX
  dwc_rootport_0/tx_memory_write,lane=?/             [Kernel PMU event] #Number of memw packets on TX
  dwc_rootport_0/tx_message_tlp,lane=?/              [Kernel PMU event] #Number of messages received on TX
  dwc_rootport_0/tx_nulified_tlp,lane=?/             [Kernel PMU event] #Number of TLPs discarded due to errors on TX
  dwc_rootport_0/tx_tlp_with_prefix,lane=?/          [Kernel PMU event] #Number of TLPs with prefix sent by TX
  dwc_rootport_0/tx_update_fc_dllp,lane=?/           [Kernel PMU event] #Number of flow control packets sent by TX

(2) Start a perf feature, using time-based statistics for RX TLP as an example
 /userdata/perf stat -a -e dwc_rootport_0/Rx_PCIe_TLP_Data_Payload/

(3) Initiate transmission
root@rk3576-buildroot:/# dd if=/dev/nvme0n1 of=/dev/null bs=1M count=5000
dd if=/dev/nvme0n1 of=/dev/null bs=1M count=5000
5000+0 records in
5000+0 records out
5242880000 bytes (5.2 GB, 4.9 GiB) copied, 14.9016 s, 352 MB/s

(4) View statistics
Performance counter stats for 'system wide':
5221423060      dwc_rootport_0/Rx_PCIe_TLP_Data_Payload/     (50.01%)
28.298528222 seconds time elapsed

(5) Similarly, test the data volume of TX TLP, and calculate the average RX/TX bandwidth
PCIe RX Bandwidth = Rx_PCIe_TLP_Data_Payload / duration
PCIe TX Bandwidth = Tx_PCIe_TLP_Data_Payload / duration

(6) Statistics for Lane events
Since each Lane has the same events, to avoid generating a large amount of redundant information, it is recommended to specify the Lane ID, for example:
 /userdata/perf stat -a -e dwc_rootport_0/rx_memory_read,lane=1/
```

<!-- en PDF p.48 -->

## 日 時 一般的なアプリケーションの問題 {#12-common-application-issues}

<!-- en PDF p.48 -->

### 12.1 ルーティングポジションが最適でないとレーンを絡めることはできますか? {#121-can-lanes-be-interwoven-when-the-routing-position-is-not-optimal}

<!-- en PDF p.48 -->

1. レーンのインターウェイブ(ラン・リバース)のサポートは、ハードウェアプロトコルの動作であり、ソフトウェアの変更は必要ありません。ただし、以下の制限があります。4レーンの場合、RKプラットフォームは現在、RCのレーン[0.1.2.3]がEPのレーン[3.2.1.0]に対応しているという完全なリバース・インターウェイブのみをサポートしており、他のすべてのシナリオはサポートされていません。

<!-- en PDF p.48 -->

![オリジナル英語図 — 48](/docs/rockchip-pcie/assets/en-p048-figure-01.webp)

*オリジナル英語図 — 48*

<!-- en PDF p.48 -->

2レーンの場合、同様にRCのレーン[0.1]はEPのレーン[1.0]に対応しています。

<!-- en PDF p.48 -->

2. RC lane0 TX や lane1 RX などの同じ側面のレーンの異なるグループから信号を結合することはサポートされていません。外部デバイスを接続するために、レーンのグループに組み込むことはできません。

<!-- en PDF p.49 -->

### 12.2 同じ車線上の差動信号は絡み合えるか? {#122-can-differential-signals-on-the-same-lane-be-intertwined}

<!-- en PDF p.49 -->

PN の反転(ラン極性)をサポートし、通常、RC TX+ は EP RX+ に接続します。RC TX+ などの PN の反転配線をサポートし、PCIe コントローラーが自動的に検出するので、追加のソフトウェア処理は必要ありません。例えば、RC の lane1 TX が EP RX- に接続できないような TX/RX のインターウィンをサポートしていません。

<!-- en PDF p.49 -->

### 12.3 単一の PCIe インターフェイス サポート割れるか、またはマージできますか。 {#123-can-a-single-pcie-interface-support-splitting-or-merging}

<!-- en PDF p.49 -->

RKチップのPCIeポートは分割とマージの機能をサポートできます。詳細は「Chip Resource はじめに」セクションを参照し、特定の方法の説明をdtsします。

<!-- en PDF p.49 -->

### 12.4 PCIe 3.0インターフェイスサポートはどのようなクロック入力モードですか? {#124-what-clock-input-modes-does-pcie-30-interface-support}

<!-- en PDF p.49 -->

PCIe 3.0 の PHY の入力クロックモードは、HCSL、LPHCSL、または追加のレベルの変換回路実装を備えた LVDS などの他の差動信号、PHY 仕様を満たすように設計されているすべてのもの。

<!-- en PDF p.49 -->

![オリジナル英語の数字 — 49](/docs/rockchip-pcie/assets/en-p049-figure-01.webp)

*オリジナル英語の数字 — 49*

<!-- en PDF p.49 -->

![オリジナル英語の数字 — 49](/docs/rockchip-pcie/assets/en-p049-figure-02.webp)

*オリジナル英語の数字 — 49*

<!-- en PDF p.50 -->

![オリジナル英語図 — 50](/docs/rockchip-pcie/assets/en-p050-figure-01.webp)

*オリジナル英語図 — 50*

<!-- en PDF p.50 -->



**音源図の編集可能**

| シンボル | パラメータ | 分 | マックス | 単位 | 条件: |
| --- | --- | --- | --- | --- | --- |
| FREF_CLK | 参照のクロック頻度 | 19.2 | 200 | MHz | 連続しない; データブックで示されるようにプロトコルごと |
| FREF_OFFSET | 参照クロック周波数オフセット | -100 | 100 | ppmの | SATA以外のプロトコル |
| RMSJREF_CLK <= 8 Gbps | 参照時計 ランダムジッタ |  | 1.6 | ps_rms | 12 kHzから20 MHzまでの統合RJ |
| RMSJREF_CLK <= 8 Gbps | 参照時計 ランダムジッタ |  | 1.2 | ps_rms | 2 MHzから20 MHzまでの統合RJ |
| DJREF_CLK <= 8 Gbps | 参照時計の決定的なジッタ |  | 2.8 | ps, pp | 0.75-10 MHz (オフセット)、a |
| DJREF_CLK <= 8 Gbps | 参照時計の決定的なジッタ |  | 5.6 | ps, pp | 0.2–50 MHz (オフセット)、a |
| DCREF_CLK | デューティーサイクル | 40 | 60 | % |  |
| VCMREF_CLK | 共通モード入力レベル | 0 | フィードバック | V | 差分入力 |
| VDREF_CLK | 差分入力スイング | 300 | 2*Vp | mVppd | 差動入力はVDREF_CLKおよびVDSEREF_CLK両方に会わなければなりません |
| VDSEREF_CLK | 差動時計の単一味方された電圧 | 0 | フィードバック |  | 差動入力はVDREF_CLKおよびVDSEREF_CLK両方に会わなければなりません |
| SKEWDIF_CLK | 差時計入力スカウ |  | 100 | ps |  |
| SWREF_CLK | 差時計入力の袖口率 | 0.1 |  | 電圧: V/ns | 20–80% |

PCIe では、CEM 仕様の要件に従います。フットノート a: DJ ノイズ制限は、分割された参照クロックとその調和からオフセット内で適用されます。空白のセルは、ソースとして空白のままです。

1.2 Vサポートは、シリコンの特性評価とソースの検証を保留しています。それは検証されていないArmSoMの動作ポイントです。

| dvp/vpdig/vptxX | 分 | タイプ | マックス |
| --- | --- | --- | --- |
| フィードバック | 1.8 V -10% | 1.8 V | 1.8 V +10% |
| フィードバック | 1.5 V -5% | 1.5 V | 1.5 V +10% |
| フィードバック | 1.2 V -5% | 1.2 V | 1.2 V +10% |
| dvp/vpdig/vptxX | 0.9 V -7% | 0.9 V | 0.9 V +10% |

### 12.5 PCIeスイッチは存在していますか? 御社の推奨事項はありますか? {#125-does-pcie-switch-support-exist-are-there-any-recommendations-from-your-company}

<!-- en PDF p.50 -->

### 12.6 システム内のコントローラとデバイス間での対応を決定する方法 {#126-how-to-determine-the-correspondence-between-controllers-and-devices-in-the-system}

<!-- en PDF p.50 -->

たとえば、RK3568 チップをとります。 PCIe2x1 コントローラーは、0x0~0xf の間の周辺機器のバスアドレスを割り当て、PCIe3x1 コントローラーは 0x10~0x1f 間でバスアドレスを割り当て、PCIe3x2 コントローラーは 0x20~0x2f 間のバスアドレスを割り当てます。 lspci の出力から、各デバイスに割り当てられたバスアドレス(ハイビット)が確認できます。これにより、対応を決定できます。2番目の列クラスはデバイスタイプで、3番目の列 VID:PID です。クラスタイプは https://pci-ids.ucw.cz/read/PD/, およびベンダー VID および製品 PID で参照することができます http://pci-ids.ucw.cz/v2.2/pci.ids

<!-- en PDF p.50 -->

```text
console:/ # lspci
21:00.0 Class 0108: 144d:a808
20:00.0 Class 0604: 1d87:3566
11:00.0 Class 0c03: 1912:0014
10:00.0 Class 0604: 1d87:3566
01:00.0 Class 0c03: 1912:0014
00:00.0 Class 0604: 1d87:3566
```

<!-- en PDF p.50 -->

各コントローラーは、16台のデバイスをダウンストリーム(スイッチを含む)に接続できるため、一般的に要件を満たすことができるという点で、16のレベルのバスダウンストリームをリザーブするのがわかります。リーダーは、必要な場合は、次の説明をスキップできます。調整が必要な場合は、rk3568.dtsiの3つのコントローラーのバスレンジ割り当てを調整し、重複がないことを確認してください。

<!-- en PDF p.51 -->

また、バスレンジを調整すると、デバイスのMSI(-X)RID間隔が変化するので、msiマップを調節してください。

<!-- en PDF p.51 -->

```text
bus-range = <start address   end address>

msi-map = < start address in bus-range << 8
            &its
            start address in bus-range << 8
            total number of buses allocated in bus-range << 8>
```

<!-- en PDF p.51 -->

例えば、バスレンジが0x30〜0x60に調整されている場合は、このコントローラのデバイス下りが0x30から0x60までのバスアドレスを割り当てられ、合計0x30バスで、msi-map = <0x3000 &its 0x3000 0x3000>を設定することができます。したがって、3つのコントローラーのバスレンジとmsi-mapが互いに重複しないようにするには、バスと各msi-mapが必須であり、バスと各msi-mapが相互に互換性のあることを確認する必要があります。

<!-- en PDF p.51 -->

### 12.7 PCIeデバイスのリンク状況を判断する方法 {#127-how-to-determine-the-link-status-of-a-pcie-device}

<!-- en PDF p.51 -->

サーバが公開したlspciツールを使用して、対応するデバイスのlinkStatを探し、速度が速度を示す場所、幅はレーンの数を指します。他の情報を解析する必要がある場合は、インターネットを参照してください。

<!-- en PDF p.51 -->

### 12.7a MSIの配分容量(中国語源の補足) {#127a-msi-allocation-capacity-chinese-source-supplement}

この段落は、中国V6.29.0 §12.8(p.46)に存在しますが、対応する英語版から欠損します。 PCIeデバイスに割り当てられた番号は、割込み制御子リソースに依存します。 各コントローラーのすべての下流デバイスの場合、RK1808/RK3566/RK3568/RK3588は、合計65535 MSIの割り込みを提供します。 RK3528/RK3562/RK3576は32の合計を提供します。 これらは、ソースクレームではなく、ArmM結果は測定されません。

### 12.8 レガシーイントモードをサポートしているの? レガシーインタの使用をインタの侵入を強制する方法は? {#128-does-it-support-legacy-int-mode-how-to-force-the-use-of-legacy-inta-to-intd-interrupts}

<!-- en PDF p.51 -->

従来の INT モードをサポートしています。ただし、Linux PCIe プロトコルスタックのデフォルト優先度は MSI-X、MSI、レガシー INT なので、従来使用しているデバイスは Legacy INT ではありません。 デバッグとテストが必要な場合は、カーネルのDocumentation/admin-guide/kernel-parameters.txtドキュメントを参照してください。このドキュメントでは、「pci=option[,option...] [PCI] さまざまな PCIサブシステムオプション」が、MSIがcmdlineで無効にできること、およびシステムがLegaacy INT割り当てメカニズムの使用を強制するデフォルトであることを説明します。 たとえば、RK356X Android プラットフォームを服用すると、追加の項目 pci=nomsi は、arch/arm64/boot/dts/rockchip/rk3568-android.dtsi の cmdline パラメータに追加できます。このオプションには、アイテムの前後にスペースがあるべきではないことに注意してください。

<!-- en PDF p.51 -->

```text
bootargs = "...... pci=nomsi ......";
```

<!-- en PDF p.51 -->

正常に追加された場合、 lspci -vvv は、このデバイスが MSI と MSI-X が無効 (有効) であること、 INT A の割込みは 80 である割込み番号で割り当てられます。 cat /proc/interrupts は 80 割込みの状態を表示するために使用されます。

<!-- en PDF p.52 -->

```text
01:00.0 Class 0108: Device 14a4:22f1 (rev 01) (prog-if 02)
        Subsystem: Device 1b4b:1093
...
        Interrupt: pin A routed to IRQ 80
...
        Capabilities: [50] MSI: Enable- Count=1/1 Maskable+ 64bit+
                Address: 0000000000000000  Data: 0000
                Masking: 00000000  Pending: 00000000
...
        Capabilities: [b0] MSI-X: Enable- Count=19 Masked-
                Vector table: BAR=0 offset=00002000
                PBA: BAR=0 offset=00003000
```

<!-- en PDF p.52 -->

### 12.9 CPUが32ビットアドレスモードで実行した場合、バースペースにアクセスする方法は? {#129-how-to-access-bar-space-if-the-cpu-runs-in-32-bit-address-mode}

<!-- en PDF p.52 -->

デフォルトでは、チップはPCIeコントローラーのBARスペースを割り当てます。これは32ビットのアドレス範囲を超えています。ただし、当社のチップは32ビット以下のバーアドレスを予約し、各コントローラの異なる制限があります。たとえば、RK3568チップは、各コントローラーのローポジションバーアドレスの32MBのみを持っています。 RK3568 CPUが32ビットアドレスモードで動作する場合、低アドレス領域を有効にして、各PCIeノードの範囲を割り当てる必要があります。次の例は、1MB構成スペース、1MB IO空間、および30MB 32ビットMEMスペースを設定するように変更されています。

<!-- en PDF p.52 -->

```text
&pcie2x1 {
        ranges = <0x00000800 0x0 0xF4000000 0x0 0xF4000000 0x0 0x100000
                  0x81000000 0x0 0xF4100000 0x0 0xF4100000 0x0 0x100000
                  0x82000000 0x0 0xF4200000 0x0 0xF4200000 0x0 0x1e00000>;
}

&pcie3x1 {
        ranges = <0x00000800 0x0 0xF2000000 0x0 0xF2000000 0x0 0x100000
                  0x81000000 0x0 0xF2100000 0x0 0xF2100000 0x0 0x100000
                  0x82000000 0x0 0xF2200000 0x0 0xF2200000 0x0 0x1e00000>;
}

&pcie3x2 {
        ranges = <0x00000800 0x0 0xF0000000 0x0 0xF0000000 0x0 0x100000
                  0x81000000 0x0 0xF0100000 0x0 0xF0100000 0x0 0x100000
                  0x82000000 0x0 0xF0200000 0x0 0xF0200000 0x0 0x1e00000>;
}
```

<!-- en PDF p.52 -->

各スペースのサイズを調整する必要がある場合は、付録の「PCIeアドレススペース構成の説明」セクションを参照してください。

<!-- en PDF p.53 -->

### 12.10 CPUドメインアドレスとPCIeバスドメインアドレスをチップによって周辺機器に割り当て、対応するかどうかを確認する方法 {#1210-how-to-view-the-cpu-domain-address-and-pcie-bus-domain-address-allocated-to-peripherals-by-the-chip-and-how-do-they-correspond}

<!-- en PDF p.53 -->

lspci コマンドを使用して、各デバイスの CPU ドメインアドレスと PCIe バスのドメインアドレスを表示できます。

<!-- en PDF p.53 -->

```text
root@linaro-alip: /home/linaro# lspci -Vs 0002:21:00.0 -X
0002:21 :00.0 Non-Volatile memory controller: Intel Corporation SSD Pro 7600p/ 760p/E 6100p Series (rev 03) (prog-if 02 [NVM Express] )
    Subsystem: Intel Corporation SSD Pro 7600p/ 760p/E 6100p Series
    Flags: bus master, fast devsel, latency 0, IRQ 114
    Memory at 380900000 (64-bit, non-prefetchable) [size=16K]
    Capabilities: [40] Power Management version 3
    ....

00: 86 80 a6 f1 06 04 10 00 03 02 08 01 00 00 00 00
10: 04 00 90 80 00 00 00 00 00 00 00 00 00 00 00 00
20: 00 00 00 00 00 00 00 00 00 00 00 00 86 80 0b 39
30: 00 00 00 00 40 00 00 00 00 00 00 00 72 01 00 00
```

<!-- en PDF p.53 -->

CPU ドメインアドレスは、チップが 0x380900000 である周辺機器に割り当てられていることを観察することができます。 CPU が周辺機器にアクセスする必要がある場合は、IO コマンドや devmem コマンドを使用して 0x380900000 を読み込みます。対応する PCIe バスドメインアドレスは、0x380900000 から読み込むことができます。このアドレスは、PCIe の周辺機器の BAR0 アドレス (オフセット 0x10 から 0x14) に 0x380900000 を "00" に表示します。このアドレスは、このアドレスは、0x380800000 です。 二つの間の対応は、例えば、pcie3x2 を取る rk3568.dtsi で定義されます。

<!-- en PDF p.53 -->

```text
ranges = <0x00000800 0x0 0x80000000 0x3 0x80000000 0x0 0x800000
          0x81000000 0x0 0x80800000 0x3 0x80800000 0x0 0x100000  IO space
          0x83000000 0x0 0x80900000 0x3 0x80900000 0x0 0x3f700000>; Memory space
```

<!-- en PDF p.53 -->

たとえば、メモリセグメントの詳細な割り当てを確認できます。 最初のセグメント 0x83000000 は、このメモリセグメントが 64 ビット非プリフェッチ スペースであることを示しています。 0x3 0x80900000 は、チップが割り当てられた CPU ドメインアドレスです。つまり、0x0000000380900000; 0x0 0x80900000 は、割り当てられた CPU ドメインアドレスに対応する PCIe バス ドメイン アドレスです。すなわち、0x0000000080900000; 0x3f700000 はこのメモリセグメントの合計サイズです。 そのため、CPUと変換されたPCIeバスドメインアドレスが発行するCPUドメインアクセスアドレスと、ハードウェアでATUによって自動的に変換される0x300000000のオフセット関係があります。 アドレススペースの設定の詳細については、付録の「PCIeアドレススペース構成の説明」セクションを参照してください。

<!-- en PDF p.54 -->

### 12.11 シングルダウンストリームデバイスを回復する方法や、デバイスをオンラインで交換する方法? {#1211-how-to-rescan-a-single-downstream-device-or-replace-a-device-online}

<!-- en PDF p.54 -->

次の2つの要件がある場合、下流デバイスを再列挙する必要があります。

<!-- en PDF p.54 -->

1. ダウンストリームデバイスは、異なるステージでバースペースの変更を経験する可能性があります。

<!-- en PDF p.54 -->

2. 破損した後、下流デバイスのオンライン交換。

<!-- en PDF p.54 -->

```text
(1) Identify the downstream device that needs to be replaced or rescanned. Currently, we take the device with BDF 01:00.0 as an example.
console:/ # /data/lspci -k
00:00.0 Class 0604: Device 1d87:3566 (rev 01)
        Kernel driver in use: pcieport
01:00.0 Class 0c03: Device 1912:0014 (rev 03)

(2) Perform the remove operation on the device, and you can see the corresponding device node and the PCIe driver it runs are uninitialized.
console:/ # echo 1 > /sys/bus/pci/devices/0000\:01\:00.0/remove
[   30.624938] xhci_hcd 0000:01:00.0: remove, state 4
[   30.624985] usb usb8: USB disconnect, device number 1
[   30.625741] xhci_hcd 0000:01:00.0: USB bus 8 deregistered
[   30.626115] xhci_hcd 0000:01:00.0: remove, state 4
[   30.626142] usb usb7: USB disconnect, device number 1
[   30.640977] xhci_hcd 0000:01:00.0: USB bus 7 deregistered
[   32.055886] vcc5v0_otg: disabling
[   32.055920] vcc3v3_lcd1_n: disabling

(3) Check again to confirm that the device is no longer detected.
console:/ # /data/lspci -k
00:00.0 Class 0604: Device 1d87:3566 (rev 01)
        Kernel driver in use: pcieport

(4) Initiate a bus rescan. You can choose either of the following two commands. After execution, the new device will be recognized.
console:/ #  echo 1 > /sys/bus/pci/devices/0000\:00\:00.0/rescan
console:/ #  echo 1 > /sys/bus/pci/rescan
[   33.222240] pci 0000:01:00.0: BAR 0: assigned [mem 0x300900000-0x300900fff 64bit]
[   33.222606] xhci_hcd 0000:01:00.0: xHCI Host Controller
[   33.224875] xhci_hcd 0000:01:00.0: new USB bus registered, assigned bus number 7
[   33.225468] xhci_hcd 0000:01:00.0: hcc params 0x002841eb hci version 0x100 quirks 0x0000000000000090
[   33.226318] usb usb7: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 4.19
[   33.226329] usb usb7: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   33.226345] usb usb7: Product: xHCI Host Controller
[   33.226355] usb usb7: Manufacturer: Linux 4.19.172 xhci-hcd
[   33.226364] usb usb7: SerialNumber: 0000:01:00.0
[   33.227661] hub 7-0:1.0: USB hub found
[   33.227716] hub 7-0:1.0: 1 port detected
[   33.228252] xhci_hcd 0000:01:00.0: xHCI Host Controller
[   33.228581] xhci_hcd 0000:01:00.0: new USB bus registered, assigned bus number 8
[   33.226816] xhci_hcd 0000:01:00.0: Host supports USB 3.0 SuperSpeed
[   33.228678] usb usb8: We don't know the algorithms for LPM for this host, disabling LPM.
[   33.228783] usb usb8: New USB device found, idVendor=1d6b, idProduct=0003, bcdDevice= 4.19
[   33.228796] usb usb8: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   33.228803] usb usb8: Product: xHCI Host Controller
[   33.228809] usb usb8: Manufacturer: Linux 4.19.172 xhci-hcd
[   33.228814] usb usb8: SerialNumber: 0000:01:00.0
[   33.229360] hub 8-0:1.0: USB hub found
[   33.229406] hub 8-0:1.0: 4 ports detected
[   33.556216] usb 7-1: new high-speed USB device number 2 using xhci_hcd
[   33.700886] usb 7-1: New USB device found, idVendor=2109, idProduct=3431, bcdDevice= 4.20
[   33.700913] usb 7-1: New USB device strings: Mfr=0, Product=1, SerialNumber=0
[   33.700920] usb 7-1: Product: USB2.0 Hub
[   33.702398] hub 7-1:1.0: USB hub found
[   33.702642] hub 7-1:1.0: 4 ports detected
```

<!-- en PDF p.55 -->

### 12.12 PCIe周辺機器と機能ドライバのキャッシュコヒーレンスを処理する方法? {#1212-how-to-handle-cache-coherence-for-pcie-peripherals-and-their-function-drivers}

<!-- en PDF p.55 -->

末尾にホストシステムへのアクセスリクエストを送るとき、Snoop と No Snoop の PCIe プロトコル定義によると、TLP パケットは、ホストシステムのハードウェアの援助がキャッシュコヒーレンスを維持するために必要なかどうかを示すために No Snoop 属性ビットを設定する必要があります。

<!-- en PDF p.55 -->

| ノップビットなし | キャッシュコヒーレンシータイプ | 管理モデル | 備考 |
| --- | --- | --- | --- |
| 0 | ノップス | ハードウェアはキャッシュの一貫性を保証します | Cfg パケット、I/O パケット、メッセージパケット、MSI(-x) パケットを 0 に設定する必要があります。 |
| 1 | ノップなし | 周辺ドライバーはキャッシュコヒーレンスを維持 | - |

<!-- en PDF p.55 -->

周辺機器がホストメモリに書き込みを行う TLP パケットを発行する場合、Snoop ビットが 0 の場合、ホストシステムを入力すると、RC は、アドレスが別の CPU のキャッシュ内で落ちるかどうかを確認します。 そのため、データが物理的メモリに書かれているとキャッシュされたこのアドレスを持っているすべてのCPUで無効な動作を実行しなければなりません。 周辺機器が TLP パケットをホストメモリから取得し、末尾に送信すると、No Snoop ビットが 0 の場合、RC は、TLP パケット内のデータが別の CPU によってキャッシュされたかを判断するために、すべての CPU のキャッシュをチェックします。 もしそうなら、データの取得前にフラッシュ操作を行わなければなりません。 RKプラットフォームのアーキテクチャのチップは、スヌープタイプをサポートせず、スヌープセット1で均一に処理されます。 そのため、実行中の関数ドライバーはキャッシュの一貫性を維持する必要があります。 Snoopタイプをサポートするため、チップはキャッシュの一貫性を確保できます。

<!-- en PDF p.56 -->

| PCIeキャッシュコヒーレンスをサポートしていないプラットフォーム | PCIeキャッシュコヒーレンスを支えるプラットフォーム |
| --- | --- |
| RK1808, RK3528, RK3562, RK3566, RK3568, RK3588(s) | RK3576 |

<!-- en PDF p.56 -->

### 12.13 PCIeデバイスは、Beaconメソッドを使用してホストコントローラをWake Upしますか? {#1213-does-pcie-device-support-using-beacon-method-to-wake-up-the-host-controller}

<!-- en PDF p.56 -->

RKプラットフォームは、PCIeデバイスからビーコンを送信することにより、L2状態のホストコントローラをwakingサポートしません。 ウェイクアップ機能の必要性がある場合は、実装するGPIOウェイクアップソースメソッドとして#WAKE信号を使用してください。

<!-- en PDF p.56 -->

### 12.14 コマンドでRK PCIe EPからMSIインタールプを初期化する方法 {#1214-how-to-initiate-msi-interrupts-from-rk-pcie-ep-via-command}

<!-- en PDF p.56 -->

事前テストの確認:RCとEPの両方のサポートとMSIキャップ、RK RCおよびRK EPを有効にするには、デフォルトでMSIキャップが有効になっています。EPの関数ドライバはRC上で実行され、MSIがRK PCIe EPクライアントレジスタPCIE_CLIENT_MSI_GEN_CONは、32ビットレジスタが32 MSI割に対応しています。 RK3588を例として取得します。

<!-- en PDF p.56 -->

```text
io -4 0xFE150038 1
```

<!-- en PDF p.56 -->

これに加えて、それはまた可能です: アウトバウンド ATU の設定、CPU はメモリ書き込みを開始したり、DMA 転送を介してメモリ書き込みを開始するための書き込みを記述する書き込み、その他のノート: 一部の PC は Linux や Windows システムを含む 1 つの MSI 割込みのみを要求することができます。, 主に PC BIOS 構成によって制限されています。, など: インテル BIOS の仮想化と VT-d 構成 インタールプト 再マッパー サポート RK3588 RC までリクエストできます 32 MSI 割込み

<!-- en PDF p.56 -->

### 12.15 コマンドでRK PCIe EPからMSI-Xインタールプを初期化する方法? {#1215-how-to-initiate-msi-x-interrupts-from-rk-pcie-ep-via-command}

<!-- en PDF p.56 -->

原則 PCは、標準のMSI-XキャップマッピングBAR4を介してMSIテーブルを設定しています。 RK3568例

<!-- en PDF p.57 -->

```text
# After loading the driver, the msix configuration status can be viewed from the device side by executing the following two commands to see the MSI-X table
io -4 0xfe280270 0x10001      # Enable Dbi writeable during testing
io -4 -l 0x100 0xf6300000
io -4 0xfe280270 0x10000

f6300000:  fee02004 00000000 00000024 00000000
f6300010:  fee08004 00000000 00000024 00000000
f6300020:  fee01004 00000000 00000024 00000000
f6300030:  fee02004 00000000 00000025 00000000
f6300040:  fee08004 00000000 00000025 00000000
f6300050:  fee01004 00000000 00000025 00000000
f6300060:  fee02004 00000000 00000026 00000000
f6300070:  fee04004 00000000 00000026 00000000
f6300080:  00000000 00000000 00000000 00000001
f6300090:  00000000 00000000 00000000 00000001
f63000a0:  00000000 00000000 00000000 00000001
f63000b0:  00000000 00000000 00000000 00000001
f63000c0:  00000000 00000000 00000000 00000001
f63000d0:  00000000 00000000 00000000 00000001
f63000e0:  00000000 00000000 00000000 00000001
f63000f0:  00000000 00000000 00000000 00000001

# Since the current business does not provide an MSI-X interface example, MSI-X can be triggered in the following way
# Set device outbound, the default RK EP outbound configuration CPU addr is 0xf0000000, unchanged during testing, or Bar outbound configuration can be completed through the kernel interface
io -4 0xf6300014 0xfee00000    # Points to the output address of the previous io -4 -l 0x100 0xf5300000
io -4 0xf6300018 0x0

# Trigger MSI-X
io -4 0xf0002004 0x24
io -4 0xf0008004 0x24
io -4 0xf0001004 0x24
io -4 0xf0002004 0x25
io -4 0xf0008004 0x25
io -4 0xf0001004 0x25
io -4 0xf0002004 0x26
io -4 0xf0004004 0x26
```

<!-- en PDF p.57 -->

RK3588の例

<!-- en PDF p.57 -->

```text
# After loading the driver, the msix configuration status can be viewed from the device side by executing the following two commands to see the MSI-X table
io -4 0xfe150270 0x10001       # Enable Dbi writeable during testing
io -4 -l 0x100 0xf5300000
io -4 0xfe150270 0x10000

f5300000:  fee02004 00000000 00000024 00000000
f5300010:  fee08004 00000000 00000024 00000000
f5300020:  fee01004 00000000 00000024 00000000
f5300030:  fee02004 00000000 00000025 00000000
f5300040:  fee08004 00000000 00000025 00000000
f5300050:  fee01004 00000000 00000025 00000000
f5300060:  fee02004 00000000 00000026 00000000
f5300070:  fee04004 00000000 00000026 00000000
f5300080:  00000000 00000000 00000000 00000001
f5300090:  00000000 00000000 00000000 00000001
f53000a0:  00000000 00000000 00000000 00000001
f53000b0:  00000000 00000000 00000000 00000001
f53000c0:  00000000 00000000 00000000 00000001
f53000d0:  00000000 00000000 00000000 00000001
f53000e0:  00000000 00000000 00000000 00000001
f53000f0:  00000000 00000000 00000000 00000001

# Since the current business does not provide an MSI-X interface example, MSI-X can be triggered in the following way
# Set device outbound, the default RK EP outbound configuration CPU addr is 0xf0000000, unchanged during testing, or Bar outbound configuration can be completed through the kernel interface
io -4 0xf5300014 0xfee00000    # Points to the output address of the previous io -4 -l 0x100 0xf5300000
io -4 0xf5300018 0x0

# Trigger MSI-X
io -4 0xf0002004 0x24
io -4 0xf0008004 0x24
io -4 0xf0001004 0x24
io -4 0xf0002004 0x25
io -4 0xf0008004 0x25
io -4 0xf0001004 0x25
io -4 0xf0002004 0x26
io -4 0xf0004004 0x26
```

<!-- en PDF p.58 -->

### 12.16 32bits-npマッピングアドレススペースを変更し、増加する方法? {#1216-how-to-modify-and-increase-the-32bits-np-mapping-address-space}

<!-- en PDF p.58 -->

背景 PCIe mmio 空間は、CPU 開始 PCIe 転送用のマッピングされたアドレス空間で、専用の物理アドレスを持ち、Dram はこのスペースのセグメントを含んでいません。各 PCIe コントローラーには専用の mmio スペースがあり、通常は 32bits アドレス領域の 32MB と 64bits アドレス領域の 1GB が使用されます。PCIe の範囲は CPU アクセスアドレスと PCI ドメイン 仮想アドレスの間のマッピングです。このアドレスは、Dio ドメインが優先されるアドレスを経由しないため、すべてのアドレスを優先するアドレスに制限します。

<!-- en PDF p.59 -->

アドレス、PCIe mmio スペースで 1 つ 1 つに対応する 1 つ 1 つずつ対応する 制限された 32 ビット非プリフェッチ可能な (32bits-np) ドメイン アドレス空間を拡張するには、他の PCIe コントローラー間で 32bits-np ドメインアドレスを共有します。 理由: 32bits-np ドメインを拡張するために必要な物理 MMIO アドレスは、同じコントローラーの *64 ビットの物理 MMIO スペースから借りなければなりません。 物理MMIOは、他のPCIeコントローラーからアドレスを使用できます。 32bits-npドメインアドレススペースをさらに拡大するには、TRMのシステムマップセクションで、他のIPに割り当てられた32ビットの物理MMIOアドレスの利用可能な大きなブロックを特定してください。利用可能な場合は、そのようなアドレスを32bits-npドメインアドレスとして提供するために借ります。利用できない場合は、追加の割り当てのための4GB範囲内の予約メモリ領域を使用します。 デフォルト設定は、RK3588 を例にとらえています。

<!-- en PDF p.59 -->

```text
[    5.325570] pci_bus 0000:00: root bus resource [mem 0xf0200000-0xf0ffffff]
           # RC 14MB 32bits-np mem
[    5.325577] pci_bus 0000:00: root bus resource [mem 0x900000000-0x93fffffff pref]
          # RC 1GB 64bits-pref mem
```

<!-- en PDF p.59 -->

問題: 32bits-np Spaceのデフォルト割り当ては不十分なログです。

<!-- en PDF p.59 -->

```text
[   11.646077] pci 0000:01:00.0: reg 0x10: [mem 0x00000000-0x00ffffff 64bit]   # Dev requires a total of 26MB 32bits-np, and will eventually align to a requirement of 32MB space
[   11.646113] pci 0000:01:00.0: reg 0x18: [mem 0x00000000-0x007fffff 64bit]
[   11.646150] pci 0000:01:00.0: reg 0x20: [mem 0x00000000-0x001fffff 64bit]
...
[   11.971710] pci 0000:01:00.0: BAR 0: no space for [mem size 0x01000000 64bit]
[   11.971713] pci 0000:01:00.0: BAR 0: failed to assign [mem size 0x01000000 64bit]
[   11.971717] pci 0000:01:00.0: BAR 2: no space for [mem size 0x00800000 64bit]
[   11.971720] pci 0000:01:00.0: BAR 2: failed to assign [mem size 0x00800000 64bit]
[   11.971723] pci 0000:01:00.0: BAR 4: no space for [mem size 0x00200000 64bit]
[   11.971726] pci 0000:01:00.0: BAR 4: failed to assign [mem size 0x00200000 64bit]
```

<!-- en PDF p.59 -->

パッチソリューションリファレンスは、PCIe の専用のメモリ領域を確認し、欠落したメモ範囲リソースを追加します。例1: RK3588 pcie3x4 変更の 240MB 32bits-np マッピングスペースの設定、カーネル rk3588.dtsi 対応ノード範囲の属性を以下のように変更します。

<!-- en PDF p.59 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xf0000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xf0100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0x9 0x00000000 0x0 0x0f000000
          0xc3000000 0x9 0x10000000 0x9 0x10000000 0x0 0x30000000>;
```

<!-- en PDF p.59 -->

例2:RK3588s pcie2x1l2 の 240MB 32bits-np マッピングスペースの設定を変更し、カーネルの rk3588s.dtsi 対応ノード範囲属性を以下のように変更します。

<!-- en PDF p.60 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xf4000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xf4100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0xa 0x00000000 0x0 0x0f000000
          0xc3000000 0xa 0x10000000 0xa 0x10000000 0x0 0x30000000>;
```

<!-- en PDF p.60 -->

例3:RK3588 pcie2x1l0 の240MB 32bits-npマッピングスペースの設定の変更、カーネルのrk3588.dtsi対応ノードレンジ属性の変更:

<!-- en PDF p.60 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xff000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xff100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0x9 0x80000000 0x0 0x0f000000
          0xc3000000 0x9 0x90000000 0x9 0x90000000 0x0 0x30000000>;
```

<!-- en PDF p.60 -->

例4:RK3568 pcie3x2 の240MB 32bits-npマッピングスペースの設定を変更し、カーネルのrk356x.dtsi対応ノードレンジ属性を以下のように変更します。

<!-- en PDF p.60 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xf0000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xf0100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0x3 0x80000000 0x0 0x0f000000
          0xc3000000 0x3 0x90000000 0x3 0x90000000 0x0 0x30000000>;
```

<!-- en PDF p.60 -->

例5: 例1に基づいて、256Mマッピングメモリを0x30000000に追加し、必要に応じてメモリを予約します。

<!-- en PDF p.60 -->

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
index a10dad37f9cf..d1b16e13c459 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -233,6 +233,15 @@ wireless_wlan: wireless-wlan {
                WIFI,poweren_gpio = <&gpio3 RK_PB1 GPIO_ACTIVE_HIGH>;
                status = "okay";
        };
+
+       reserved-memory {
+               #address-cells = <2>;
+               #size-cells = <2>;
+               ranges;
+               pcie3x4_range: pcie3x4-range@30000000 {
+                       reg = <0x0 0xdfe00000 0x0 0x10200000>;
+               };
+       };
 };

 &backlight {
diff --git a/arch/arm64/boot/dts/rockchip/rk3588.dtsi b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
index ad414c61fd38..096f16740e11 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -601,10 +601,11 @@ pcie3x4: pcie@fe150000 {
                phys = <&pcie30phy>;
                phy-names = "pcie-phy";
                power-domains = <&power RK3588_PD_PCIE>;
-               ranges = <0x00000800 0x0 0xf0000000 0x0 0xf0000000 0x0 0x100000
-                         0x81000000 0x0 0xf0100000 0x0 0xf0100000 0x0 0x100000
-                         0x82000000 0x0 0xf0200000 0x0 0xf0200000 0x0 0xe00000
-                         0xc3000000 0x9 0x00000000 0x9 0x00000000 0x0 0x40000000>;
+                ranges = <0x00000800 0x0 0xdfe00000 0x0 0xf0000000 0x0 0x100000
+                          0x81000000 0x0 0xdff00000 0x0 0xf0100000 0x0 0x100000
+                          0x82000000 0x0 0xe0000000 0x9 0x00000000 0x0 0x20000000 // Extended to 512MB
+                          0xc3000000 0x9 0x20000000 0x9 0x20000000 0x0 0x20000000>;
                reg = <0x0 0xfe150000 0x0 0x10000>,
                      <0xa 0x40000000 0x0 0x400000>;
                reg-names = "pcie-apb", "pcie-dbi";
```

<!-- en PDF p.61 -->

### 12.17 最大ペイロードサイズを設定する方法? {#1217-how-to-configure-maximum-payload-size}

<!-- en PDF p.61 -->

PCIeはTLPの形でデータを送信し、最大ペイロードサイズ(MPSとして参照)はPCIeデバイスのTLPが転送できるバイトの最大数を決定します。 MPSのサイズはPCIeリンクの両端にあるデバイスによって交渉され、PCIeデバイスがTLPを送るとき、その最大ペイロードはMPSの価値を超えません。 カーネルは、DTS に基づいて設定を「[PCI] さまざまな PCI サブシステムオプション」に提供します。詳細な参照については、「Documentation/admin-guide/kernel-parameters.txt」のドキュメントを参照してください。関連する構成は次のとおりです。

<!-- en PDF p.61 -->

```text
pcie_bus_tune_off  # Disable MPS adjustment, use the device's default value
pcie_bus_safe      # Enable MPS adjustment, set the maximum MPS value supported by all devices
pcie_bus_perf      # Enable MPS adjustment, set the maximum MPS based on the parent bus and its own capability
pcie_bus_peer2peer # Enable MPS adjustment, set all devices to have an MPS of 128B
```

<!-- en PDF p.61 -->

説明: カーネルのデフォルト設定機構は、最大ペイロードサイズは pcie_bus_tune_off です。通常、dts ブートラグに pci=pcie_bus_safe 属性を直接追加することができます。

<!-- en PDF p.61 -->

### 12.18 推定デバイスのID番号を修正する方法 {#1218-how-to-fix-the-id-numbers-of-enumerated-devices}

<!-- en PDF p.61 -->

同一タイプの複数のPCIeデバイスが複数のネットワークカードなどのシステムに表示される場合、初期化の順番は固定されません。そのため、デバイスeth0が実際に固定されていない状態です。同じ状況もNVMeなどに適用されます。ユーザーが列挙されたデバイスのIDを修正したい場合は、対応する機能ドライバを変更する必要があります。変更のための理論的根拠は、デバイスバス番号がDTSによって割り当てられていることです。次の2つの例は参考にすることができます:

<!-- en PDF p.61 -->

```text
If RK3588 is connected to three network cards and wants to fix the order as follows:
pcie2x1l0: pcie@fe170000 => eth1
pcie2x1l2: pcie@fe190000 => eth2
pcie2x1l1: pcie@fe180000 => eth3

By querying dtsi, it is known that:
pcie2x1l0 node: bus-range = <0x20 0x2f> -> The bus number allocated to the network card is 0x21 -> eth1
pcie2x1l2 node: bus-range = <0x40 0x4f> -> The bus number allocated to the network card is 0x41 -> eth2
pcie2x1l1 node: bus-range = <0x30 0x3f> -> The bus number allocated to the network card is 0x31 -> eth3

Modify the corresponding function driver to change the name registered to the network subsystem before the register_netdev function is called.
--- a/drivers/net/ethernet/realtek/r8168/r8168_n.c
+++ b/drivers/net/ethernet/realtek/r8168/r8168_n.c
@@ -25481,6 +25481,18 @@ static const struct net_device_ops rtl8168_netdev_ops = {
 };
 #endif

+static void pci_bus_nr_2_id(struct pci_dev *pdev, struct net_device *ndev )
+{
+
+       dev_info(&pdev->dev, "%s pdev->bus->number = 0x%x\n",
+                __func__, pdev->bus->number);
+
+       if(pdev->bus->number == 0x21)
+               strcpy(ndev->name, "eth1");
+       if(pdev->bus->number == 0x41)
+               strcpy(ndev->name, "eth2");
+       if(pdev->bus->number == 0x31)
+               strcpy(ndev->name, "eth3");
+}
+
 static int __devinit
 rtl8168_init_one(struct pci_dev *pdev,
                  const struct pci_device_id *ent)
@@ -25624,7 +25636,7 @@ rtl8168_init_one(struct pci_dev *pdev,
                 rtl8168_set_eeprom_sel_low(tp);

         rtl8168_get_mac_address(dev);
-
+        pci_bus_nr_2_id(pdev, dev); // The modification must be before register_netdev()
         tp->fw_name = rtl_chip_fw_infos[tp->mcfg].fw_name;

Similarly, NVMe storage can be modified in a similar way.
--- a/drivers/nvme/host/core.c
+++ b/drivers/nvme/host/core.c
@@ -5169,6 +5169,19 @@ static void nvme_free_ctrl(struct device *dev)
                nvme_put_subsystem(subsys);
 }

+static void pci_bus_nr_2_id(struct pci_dev *pdev, struct nvme_ctrl *ctrl)
+{
+       dev_info(&pdev->dev, "%s pdev->bus->number = 0x%x\n",
+                __func__, pdev->bus->number);
+
+       if(pdev->bus->number == 0x21)
+               ctrl->instance = 1; //pcie2x1l0 -> nvme1
+       if(pdev->bus->number == 0x41)
+               ctrl->instance = 2; //pcie2x1l2 -> nvme2
+       if(pdev->bus->number == 0x31)
+               ctrl->instance = 3; //pcie2x1l1 -> nvme3
+}
+
 /*
  * Initialize a NVMe controller structures.  This needs to be called during
  * earliest initialization so that we have the initialized structured around
@@ -5178,6 +5191,7 @@ int nvme_init_ctrl(struct nvme_ctrl *ctrl, struct device *dev,
                const struct nvme_ctrl_ops *ops, unsigned long quirks)
 {
        int ret;
+       struct pci_dev *pdev = container_of(dev, struct pci_dev, dev);

        ctrl->state = NVME_CTRL_NEW;
        clear_bit(NVME_CTRL_FAILFAST_EXPIRED, &ctrl->flags);
@@ -5214,6 +5228,8 @@ int nvme_init_ctrl(struct nvme_ctrl *ctrl, struct device *dev,
                goto out;
        ctrl->instance = ret;

+       pci_bus_nr_2_id(pdev, ctrl);
        device_initialize(&ctrl->ctrl_device);
        ctrl->device = &ctrl->ctrl_device;
        ctrl->device->devt = MKDEV(MAJOR(nvme_ctrl_base_chr_devt),
```

<!-- en PDF p.63 -->

### 12.19 PCIeテストモードを入力する方法? {#1219-how-to-enter-pcie-test-mode}

<!-- en PDF p.63 -->

標準テスト スイートは、ロックチップ、コンプライアンスモード プロパティの説明のための「コントローラー DTS のコンモン構成」を参照してください。周辺 TX 信号アイ ダイアグラムは直接測定用の TX 信号をワイヤリングし、結果は通常標準テスト スイートからの結果と直接比較することはできませんが、同じモデルのデバイス間で比較するためにのみ使用できます。シグナル メトリクスは PCIe 標準プロトコルを参照する必要があります。特別なソフトウェア設定は必要ありません。帯域幅テストは、PSIe パラメータを使用して、または PHYM パラメータを記述することができません。

<!-- en PDF p.64 -->

PCIe Gen3 のほとんどの TX/RX パラメータは PHY チューニングの結果であり、調整のためにサポートされていません。 PCIe 2.0 PHY パラメーターは、ソフトウェア PCIe Gen1/2 PHY による調整には推奨されません。通常、ソフトウェアパラメーターは、一般的にコンボフィーを使用するので、通常、より調整を許さない最適な適合パラメータです。 悪い信号品質が見つかる場合は: シグナルテスト方法が標準化されているかどうかを確認しますか? PCB 必ず RK EVB 仕様に準拠しているかどうかを確認すると、それは重要な決定的なハードウェアであることを確認します。

<!-- en PDF p.64 -->

### 12.20 二次睡眠状態のPCIe操作を維持する方法 {#1220-how-to-keep-pcie-operational-during-secondary-sleep-state}

<!-- en PDF p.64 -->

PCIe の既定のスリープ・復帰手順は次のとおりです。PME_Turn_Off パケットを送信して両端を L2 状態に移し、基準クロックの出力と EP 電源を停止して D3 cold 状態にします。Trust Firmware が関連するバスと PLL の電源を落とし、復帰後にデバイスを再スキャンして列挙します。Wi-Fi など、ホストのウェイクアップを必要とするデバイスは二次スタンバイ中も通電を維持する必要があります。そのため、その電源は PCIe ノードの vpcie3v3-supply ではなく Wi-Fi 機能ドライバーで制御します。電源だけでなくクロックやリンクの停止も許容しないデバイスでは、さらに次の対応が必要です。

<!-- en PDF p.64 -->

1. PCIeドライバーのスリープウェイク機能についてコメントアウトします。

<!-- en PDF p.64 -->

```text
--- a/drivers/pci/controller/dwc/pcie-dw-rockchip.c
+++ b/drivers/pci/controller/dwc/pcie-dw-rockchip.c
@@ -1902,6 +1902,8 @@ static int __maybe_unused rockchip_dw_pcie_suspend(struct device *dev)
        struct dw_pcie *pci = rk_pcie->pci;
        u32 status;

+       return 0;
+
        /*
         * This is as per PCI Express Base r5.0 r1.0 May 22-2019,
         * 5.2 Link State Power Management (Page #440).
@@ -1997,6 +1999,8 @@ static int __maybe_unused rockchip_dw_pcie_resume(struct device *dev)
        struct dw_pcie *pci = rk_pcie->pci;
        int ret;

+       return 0;
```

<!-- en PDF p.64 -->

2. PCIe PDを常にオンにし、バスの電源は常にオンにします。

<!-- en PDF p.64 -->

```text
# 1. Query the power-domains node referenced by the PCIe controller node in the dtsi
pcie0: pcie@2a200000 {
    ...
    power-domains = <&power RK3576_PD_PHP>;
    ...
};

# 2. Configure this power-domain node to always be on, and modify the power control in the sleep state
--- a/arch/arm64/boot/dts/rockchip/rk3576.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3576.dtsi
@@ -1717,11 +1717,8 @@
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "disabled";

    rockchip,sleep-debug-en = <0>;
    rockchip,sleep-mode-config = <
            (0
-           | RKPM_SLP_ARMOFF_LOGOFF
-           | RKPM_SLP_PMU_PMUALIVE_32K
-           | RKPM_SLP_PMU_DIS_OSC
+           | RKPM_SLP_ARMOFF_DDRPD
            | RKPM_SLP_PMIC_LP
-           | RKPM_SLP_32K_EXT
            )
    >;

@@ -2325,7 +2325,7 @@
power-domain@RK3576_PD_PHP {
    reg = <RK3576_PD_PHP>;
    #address-cells = <1>;
    #size-cells = <0>;
    pm_qos = <&qos_mmu0>,
             <&qos_mmu1>;
-
+   rockchip,always-on;
    power-domain@RK3576_PD_SUBPHP {
        reg = <RK3576_PD_SUBPHP>;
    };
```

<!-- en PDF p.65 -->

3. 技術的なチームに連絡して、バスとPLAを生きたまま更新されたb31ファームウェアを入手してください。 その後、U-bootファームウェアを再コンパイルします。

<!-- en PDF p.66 -->

## 日 時 異常のトラブルシューティング {#13-troubleshooting-anomalies}

<!-- en PDF p.66 -->

### 13.1 ドライバーのローディングの失敗 {#131-driver-loading-failure}

<!-- en PDF p.66 -->

```text
[    0.417008] rk-pcie 3c0000000.pcie: Linked as a consumer to regulator.14
[    0.417477] rk-pcie 3c0800000.pcie: Linked as a consumer to regulator.14
[    0.417648] rk-pcie 3c0800000.pcie: phy init failed
```

<!-- en PDF p.66 -->

例外の理由: このコントローラの対応する物理ノードは、dts で正しく機能しない。

<!-- en PDF p.66 -->

```text
[    0.195567] rochchip_p3phy_init: lock failed 0x6890000, check input refclk and power supply
[    0.195585] phy phy-fe8c0000.phy.8: phy init failed --> -110
[    0.195599] rk-pcie 3c0800000.pcie: fail to init phy, err -110
[    0.195611] rk-pcie 3c0800000.pcie: phy init failed
```

<!-- en PDF p.66 -->

例外の理由: PCIe 3.0 PHY の電源か入力クロックは異常で、 物理が正しく機能しない原因になります。

<!-- en PDF p.66 -->

### 13.2 トレーニング障害 {#132-training-failure}

<!-- en PDF p.66 -->

```text
PCIe Link Fail logs are repeatedly showing "PCIe Linking..." and the LTSSM state machine may differ

rk-pcie 3c0000000.pcie: PCIe Linking... LTSSM is 0x0
rk-pcie 3c0000000.pcie: PCIe Linking... LTSSM is 0x0
rk-pcie 3c0000000.pcie: PCIe Linking... LTSSM is 0x0

Alternatively, there may be a "PCIe Link up" printout, but the LTSSM state machine's bit16 and bit17 are not equal to 0x3, and the values from bit0 to bit8 are not greater than 0x11
[    3.108325] rk-pcie fe150000.pcie: Looking up vpcie3v3-supply from device tree
[    3.126926] rk-pcie fe150000.pcie: missing legacy IRQ resource
[    3.126940] rk-pcie fe150000.pcie: IRQ msi not found
[    3.126944] rk-pcie fe150000.pcie: use outband MSI support
[    3.126947] rk-pcie fe150000.pcie: Missing *config* reg space
[    3.126954] rk-pcie fe150000.pcie: host bridge /pcie@fe150000 ranges:
[    3.126965] rk-pcie fe150000.pcie:      err 0x00f0000000..0x00f00fffff -> 0x00f0000000
[    3.126972] rk-pcie fe150000.pcie:       IO 0x00f0100000..0x00f01fffff -> 0x00f0100000
[    3.126979] rk-pcie fe150000.pcie:      MEM 0x00f0200000..0x00f0ffffff -> 0x00f0200000
[    3.126984] rk-pcie fe150000.pcie:      MEM 0x0900000000..0x090fffffff -> 0x0900000000
[    3.127007] rk-pcie fe150000.pcie: Missing *config* reg space
[    3.127028] rk-pcie fe150000.pcie: invalid resource
[    3.387304] rk-pcie fe150000.pcie: PCIe Link up, LTSSM is 0x0

If the link is truly successful, logs similar to the following should be visible, with "PCIe Link up" printout and LTSSM state machine's bit16 and bit17 equal to 0x3, and values from bit0 to bit8 greater than or equal to 0x11
[    2.410536] rk-pcie 3c0000000.pcie: PCIe Link up, LTSSM is 0x130011
```

<!-- en PDF p.67 -->

例外の原因: トレーニング障害、作業状態や信号異常にない周辺機器。 まず、低速の io が正しく設定されていないかを確認してください。 PERSTN: は、DTS のリセット gpios プロパティに対応するため、デフォルトでは使用されていない高低 CLKREQN との間のレベルを切り替える必要があります。 レベルは通常低い WAKEN: デフォルトでは使用されていません。 レベルは通常高い第二に、周辺機器の 3V3 電源が供給されるかどうかを調べます。電源容量が十分にあるかどうか、電源に異常な騒音があるかどうか、電源に電力を供給するかどうか、周辺機器が必要であるかどうかを要求します。 12Vの電源。 最後に、リセット信号と電源タイミングがデバイスのスペックに抵触しているかどうかをテストします。これらのソリューションのどれも機能しない場合は、当社のハードウェアに提供されるように、信号整合の問題を特定し、アイダイアグラムやPCBのテストを要求する必要があり、あなたの会社は、研究室からテストTX互換性信号テストレポートを入手することをお勧めする場合に最善です。 また、pcie-dw-rockchip.c で RK_PCIE_DBG を解析するためのログをキャプチャできるようにすることをお勧めします。複数のコントローラーが同時に使用されている場合は、ログを簡単に分析できるようにするため、ログをキャプチャする前に使用されるか問題がないデバイスに対応するコントローラを無効にしてください。このログには、「rk-pcie 3c0000000.ie: fifo_status = 0x144001」に似た情報が含まれます。 fifo_statusの最後の2桁は、PCIeリンクのLTSSM状態マシンで、異常な状況を判断するために使用できる。 チップのPCIe LTSSM状態のマシン情報は、ドキュメントの最後に付録に参照することができます。

<!-- en PDF p.67 -->

### 13.3 PCIe3.0コントローラーの初期化装置システム例外 {#133-pcie30-controller-initialization-device-system-exception}

<!-- en PDF p.67 -->

```text
[   21.523506] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[   21.523557] rcu:     1-...0: (0 ticks this GP) idle=652/1/0x4000000000000000 softirq=30/30 fqs=2097
[   21.523579] rcu:     3-...0: (5 ticks this GP) idle=4fa/1/0x4000000000000000 softirq=35/36 fqs=2097
[   21.523590] rcu:     (detected by 2, t=6302 jiffies, g=-1151, q=98)
[   21.523610] Task dump for CPU 1:
[   21.523622] rk-pcie         R  running task        0    55      2 0x0000002a
[   21.523640] Call trace:
[   21.523666]  __switch_to+0xe0/0x128
[   21.523682]  0x43752cfcfe820900
[   21.523694] Task dump for CPU 3:
[   21.523704] kworker/u8:0    R  running task        0     7      2 0x0000002a
[   21.523737] Workqueue: events_unbound enable_ptr_key_workfn
[   21.523751] Call trace:
[   21.523767]  __switch_to+0xe0/0x128
[   21.523786]  event_xdp_redirect+0x8/0x90
[   21.523816] rcu: INFO: rcu_sched detected stalls on CPUs/tasks:
[   21.523840] rcu:     1-...0: (50 ticks this GP) idle=652/1/0x4000000000000000 softirq=7/30 fqs=2099
[   21.523859] rcu:     3-...0: (55 ticks this GP) idle=4fa/1/0x4000000000000000 softirq=5/36 fqs=2099
[   21.523870] rcu:     (detected by 2, t=6302 jiffies, g=-1183, q=1)
[   21.523887] Task dump for CPU 1:
[   21.523898] rk-pcie         R  running task        0    55      2 0x0000002a
[   21.523915] Call trace:
[   21.523931]  __switch_to+0xe0/0x128
[   21.523944]  0x43752cfcfe820900
[   21.523955] Task dump for CPU 3:
[   21.523965] kworker/u8:0    R  running task        0     7      2 0x0000002a
[   21.523990] Workqueue: events_unbound enable_ptr_key_workfn
[   21.524004] Call trace:
```

<!-- en PDF p.68 -->

例外原因:このログの近くにシステムがスタックしている場合、それはPCIe3.0のPHYが異常に動作していることを示しています。順番で確認してください:外部結晶チップのクロック入力が異常かどうか。クロックや振幅が異常な場合は、その効果がロックに失敗する原因になります。 PCIE30_AVDD_0V9とPCIE30_AVDD_1V8の電圧が要件を満たしているかどうかを確認してください。 ボードレベルのDTSでPCIe用の低速IO構成がないか確認してください。もしあれば、それらを削除して再度テストしてください。そして、これらのIOの特定の使用状況を理解するために「低速IO命令」セクションを参照してください。RK3588 pcie30phyの場合、ポートが1つだけ使用されている場合は、他のポートも電源が必要です。要件を満たしているかどうかを確認してください。

<!-- en PDF p.68 -->

### 13.4 PCIe2.0コントローラーの初期化装置システム例外 {#134-pcie20-controller-initialization-device-system-exception}

<!-- en PDF p.68 -->

```text
[   21.523870] rcu:     (detected by 2, t=6302 jiffies, g=-1183, q=1)
[   21.523887] Task dump for CPU 1:
[   21.523898] rk-pcie         R  running task        0    55      2 0x0000002a
[   21.523915] Call trace:
[   21.523931]  __switch_to+0xe0/0x128
[   21.523944]  0x43752cfcfe820900
[   21.523955] Task dump for CPU 3:
[   21.523965] kworker/u8:0    R  running task        0     7      2 0x0000002a
[   21.523990] Workqueue: events_unbound enable_ptr_key_workfn
[   21.524004] Call trace:
```

<!-- en PDF p.68 -->

例外原因:このログの近くにシステムがハングすると、PCIe2.0のPHYが異常に動作していることを示します。 RK3568のcombphy2_psq PHYを例にとらえ、次の順序で確認してください。PCIE30_AVDD_0V9およびPCIE30_AVDD_1V8の電圧が要件を満たしているかどうかを確認してください。 ボードレベルのDTSでPCIe低速IOの設定がないかチェックします。そうすると、削除して再度テストします。そして、これらのIOの特定の使用状況を理解するために「低速IO命令」セクションを参照してください。 combphy2_psqドライバーphy-rockchip-naneng-combphy.cを修正し、PHYのいくつかの内部構成をチェックするためにrockchip_combphy_init機能の最後に次のコードを追加します。

<!-- en PDF p.69 -->

```text
val = readl(priv->mmio + (0x27 << 2));
dev_err(priv->dev, "TXPLL_LOCK is 0x%x PWON_PLL is 0x%x\n",
val & BIT(0), val & BIT(1));
val = readl(priv->mmio + (0x28 << 2));
dev_err(priv->dev, "PWON_IREF is 0x%x\n", val & BIT(7));
```

<!-- en PDF p.69 -->

まず、もしそうでなければTXPLL_LOCKが1であるかどうかを確認します。 PHYがロックを終わらなかったことを示します。 第二に、チェックしてください。 PWON_IREFが1の場合、PHY時計が異常であることを示します。 この時点で、コンボフィークロック周波数を切り替えて、rk3568.dtsi年にcombphy2_psqの割り当てられたクロックレートを変更し、テストのために25Mまたは100Mに調整します。 上記の手順が無効な場合は、測定用のクレック差動信号ピンに PHY 内部クロックをバイパスします。バイパスはrockchip_combphy_pcie_init関数の終了時に追加され、次のコードは異なるチップに従って設定されます。

<!-- en PDF p.69 -->

```text
/* For RK356X, RK3588 */
u32 val;
val = readl(priv->mmio + (0xd << 2));
val |= BIT(5);
writel(val,priv->mmio + (0xd << 2));

/* For RK3528 */
u32 val;
val = readl(priv->mmio + 0x108);
val |= BIT(29);
writel(val, priv->mmio + 0x108);
```

<!-- en PDF p.69 -->

設定後、combphy2_psqクロック周波数を24M、25M、100Mに順番に構成し、オシロスコープを使用してPCIe refclkの差動信号ピンから時計状況を測定し、周波数、振幅、およびジッタが要件を満たしているかどうかを確認します。 特別注意: PCIe 2.0インターフェイスはSATAまたはUSBインターフェースで多重化されているため、同時に不正確に有効になっている場合は、同様のログも起動プロセス中に表示されます。

<!-- en PDF p.69 -->

```text
naneng-combphy 2b060000.phy: phy type select 2 overwriting type 4
rk-pcie 2a210000.pcie: PHY is reused by other controller, check the dts
```

<!-- en PDF p.69 -->

### 13.5 PCIe周辺記憶棒資源配分異常 {#135-pcie-peripheral-memory-bar-resource-allocation-anomalies}

<!-- en PDF p.69 -->

周辺メモリリソース配分異常は主に3つのカテゴリに分けられます。アドレススペースはプラットフォームの制限を上回ります。各プラットフォームのアドレス空間のサイズは、「共通アプリケーションの問題」セクションで「チップがサポートするバースペースアドレスドメインが大きい」で相談できます。 この種類の異常の典型的なログは、特性キーワードのスペースがないので、バス21の周辺機器がRKプラットフォームから64ビットメモリ領域の3GBを要求し、限界を超えるとリソースを割り当てることができないことを示すために示されています。それが商用デバイスである場合、RKチップではサポートされません。カスタムデバイスであれば、BAR容量エンコーディングが変更できるかどうかを確認するために、デバイスベンダーにお問い合わせください。

<!-- en PDF p.70 -->

```text
3.286864] pci 0002:20:00.0: bridge configuration invalid ([bus 01-ff]), reconfiguring
3.286886] scanning [bus 00-00] behind bridge, pass 1
3.288165] pci 0002:21 :00.0: supports D1 D2
3.288170] pci 0002:21 :00.0: PME# supported from DO D1 D3hot
3.298238] pci bus 0002:21: busn res: [bus 21-2f] end is updated to 21
3.298441] pci 0002:21:00.0: BAR 1: no space for [mem size 0xe0000000 ]
3.298456] pci 0002:21:00.0: BAR 1: failed to assign [mem size 0xe0000000 ]
3.298473] pci 0002:21:00.0: BAR 2: assigned [mem 0x380900000- 0x38090ffff pref ]
3.298488] pci 0002:21:00.0: PCI bridge to [bus 21]
```

<!-- en PDF p.70 -->

違法クラスタイプ。その特徴的なキーワードはクラス0x000000であり、lspci出力は、すべてのBARリソースが割り当てられていない状態にあることを示しています。この問題への正しいアプローチは、モジュールのサプライヤーに連絡し、正しくモジュールのクラスタイプを構成することです。変更できない場合や一時的なソリューションとして、ソフトウェアの修理を試みるパッチを参照することができます。この例外モジュールのVIDとPIDに記入する必要があります。そして、そのクラスの種類を「Common」と定義する手順を参照してください。

<!-- en PDF p.70 -->

```text
[    2.335899] pci 0000:02:04.0: [13fe:1730] type 00 class 0x000000
[    2.335986] pci 0000:02:04.0: reg 0x10: [io  0x0000-0x00ff]
[    2.336023] pci 0000:02:04.0: reg 0x14: [mem 0x00000000-0x0000007f]
[    2.336058] pci 0000:02:04.0: reg 0x18: [mem 0x00000000-0x000000ff]
[    2.342340] pci_bus 0000:02: busn_res: [bus 02-ff] end is updated to 02
[    2.342444] pci 0000:00:00.0: BAR 8: assigned [mem 0xf4200000-0xf42fffff]
[    2.342484] pci 0000:00:00.0: BAR 6: assigned [mem 0xf4300000-0xf430ffff pref]
[    2.342496] pci 0000:00:00.0: BAR 7: assigned [io  0x1000-0x1fff]
[    2.342510] pci 0000:01:00.0: BAR 8: assigned [mem 0xf4200000-0xf42fffff]
[    2.342519] pci 0000:01:00.0: BAR 7: assigned [io  0x1000-0x1fff]
[    2.342529] pci 0000:01:00.0: PCI bridge to [bus 02]
[    2.342546] pci 0000:01:00.0:   bridge window [io  0x1000-0x1fff]
[    2.342572] pci 0000:01:00.0:   bridge window [mem 0xf4200000-0xf42fffff]
[    2.342616] pci 0000:00:00.0: PCI bridge to [bus 01-ff]
[    2.342631] pci 0000:00:00.0:   bridge window [io  0x1000-0x1fff]
[    2.342645] pci 0000:00:00.0:   bridge window [mem 0xf4200000-0xf42fffff]
[    2.344896] pcieport 0000:00:00.0: Signaling PME with IRQ 87

lspci -vvv:

0000: 02:04.0 Non-VGA unclassified device: Advantech Co. Ltd Device 1730
Subsystem: Advantech Co. Ltd Device 1730
Flags: medium devsel, IRQ 255
I/O ports at[<unassigned> _disabled] [size=256]
Memory at <unassigned> (32-bit, non-prefetchabie) [disabled] [size=128]
Memory at <unassigned> (32-bit, non-prefetchable) [disabled] [size=256]
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -207,6 +207,13 @@ static void quirk_mmio_always_on(struct pci_dev *dev)
 DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_ANY_ID, PCI_ANY_ID,
                                PCI_CLASS_BRIDGE_HOST, 8, quirk_mmio_always_on);

+static void quirk_class_id_fixup(struct pci_dev *dev)
+{
+       dev->class = 0x123456; /* Fixup your own class id ! */
+}
+
+DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_FOO, PCI_DEVICE_ID_BAR, 8, quirk_class_id_fixup); /* Please Add Correct Vendor ID and Device ID ! */
```

<!-- en PDF p.71 -->

周辺バーレジスタは異常な状態にあるため、異常な状態にあるため、 [mem と error update は特徴的なキーワードであり、 lspci は未割り当てのバーを示しています。 周辺機器が異常な状態にあるため、バーアドレスを書き込み、読み戻すと失敗します。 原因には、低電力サポートの問題、非Gen1 RC 操作または他のモジュールの障害が含まれます。

<!-- en PDF p.71 -->

```text
[    2.460092] pci 0002:21:00.0: calc_l1ss_pwron: Invalid T_PwrOn scale: 3
[    2.472049] pci_bus 0002:21: busn_res: [bus 21-2f] end is updated to 21
[    2.472089] pci 0002:20:00.0: BAR 8: assigned [mem 0xf2200000-0xf23fffff]
[    2.472105] pci 0002:20:00.0: BAR 6: assigned [mem 0xf2400000-0xf240ffff pref]
[    2.472124] pci 0002:21:00.0: BAR 0: assigned [mem 0xf2200000-0xf23fffff 64bit]
[    2.472139] pci 0002:21:00.0: BAR 0: error updating (0xf2200004 != 0xffffffff)
[    2.472153] pci 0002:21:00.0: BAR 0: error updating (high 0x000000 != 0xffffffff)
```

<!-- en PDF p.71 -->

このような問題については、まずモジュールの電源の制御タイミング、#PERSTリセット信号、100M参照時計がモジュールマニュアルの要件を満たしているかどうかを測定します。例えば、QCNFA765モジュールが一定の電源方式を使用している場合は、タイミング異常を引き起こし、この問題に起因するモジュールの作業異常につながります。ハードウェア周辺設計とインターフェイスのタイミングがモジュールマニュアルの要件を満たしている場合は、次のパッチを順番に試します。それでも有効なサプライヤーであれば、分析モジュールの助けを借りる理由を解決します。

<!-- en PDF p.71 -->

1. PID と VID がデバイスの実 ID を埋める必要があるこのモジュールの ASPM 機能を無効にします。

<!-- en PDF p.71 -->

```text
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@ -2356,6 +2356,7 @ static void quirk_disable_aspm_l0s_l1(struct pci_dev *dev) * disable both L0s and L1 for now to be safe.
*/
DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_ASMEDIA, 0x1080, quirk_disable_aspm_l0s_l1);
+DECLARE_PCI_FIXUP_FINAL(PID, VID, quirk_disable_aspm_l0s_l1);  /* Please Add Correct Vendor ID and Device ID to disable L0s and L1 ASPM */
```

<!-- en PDF p.71 -->

2. 対応する制御モードをGen1に制限し、次の例のように、dtsiの対応するノードの最大リンク速度を変更します。

<!-- en PDF p.72 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
@@ -4552,7 +4552,7 @@
        num-ib-windows = <8>;
        num-ob-windows = <8>;
        num-viewport = <4>;
-       max-link-speed = <2>;
+       max-link-speed = <1>;
        msi-map = <0x4000 &its0 0x4000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy0_ps PHY_TYPE_PCIE>;
```

<!-- en PDF p.72 -->

3. 周辺電源の安定性時間と#PERSTリセット時間を次の例に示すように増加します。

<!-- en PDF p.72 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -159,7 +159,7 @@
                regulator-max-microvolt = <3300000>;
                enable-active-high;
                gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
-               startup-delay-us = <5000>;
+               startup-delay-us = <500000>;
                vin-supply = <&vcc12v_dcin>;
        }; /* vcc3v3_pcie30 */

@@ -551,6 +551,7 @@
 &pcie3x4 {
        reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
        vpcie3v3-supply = <&vcc3v3_pcie30>;
+       rockchip,perst-inactive-ms = <1000>;
        status = "okay";
 };
```

<!-- en PDF p.72 -->

4. Qualcomm WiFiモジュールのシリーズには、影響を受けるモジュールパッケージAR9xxxシリーズとQCA9xxxシリーズを含む異常が含まれていることが知られています。非Qualcommシリーズモジュールはこのパッチを必要としません。

<!-- en PDF p.72 -->

```text
--- a/drivers/pci/pcie/aspm.c
+++ b/drivers/pci/pcie/aspm.c
@@ -192,12 +192,56 @@ static void pcie_clkpm_cap_init(struct pcie_link_state *link, int blacklist)
    link->clkpm_disable = blacklist ? 1 : 0;
 }

+static int pcie_downgrade_link_to_gen1(struct pci_dev *parent)
+{
+   u16 reg16;
+   u32 reg32;
+   int ret;
+
+   /* Check if link is capable of higher speed than 2.5 GT/s */
+   pcie_capability_read_dword(parent, PCI_EXP_LNKCAP, &reg32);
+   if ((reg32 & PCI_EXP_LNKCAP_SLS) <= PCI_EXP_LNKCAP_SLS_2_5GB)
+       return 0;
+
+   /* Check if link speed can be downgraded to 2.5 GT/s */
+   pcie_capability_read_dword(parent, PCI_EXP_LNKCAP2, &reg32);
+   if (!(reg32 & PCI_EXP_LNKCAP2_SLS_2_5GB)) {
+       pci_err(parent, "ASPM: Bridge does not support changing Link Speed to 2.5 GT/s\n");
+       return -EOPNOTSUPP;
+   }
+
+   /* Force link speed to 2.5 GT/s */
+   ret = pcie_capability_clear_and_set_word(parent, PCI_EXP_LNKCTL2,
+                        PCI_EXP_LNKCTL2_TLS,
+                        PCI_EXP_LNKCTL2_TLS_2_5GT);
+   if (!ret) {
+       /* Verify that new value was really set */
+       pcie_capability_read_word(parent, PCI_EXP_LNKCTL2, &reg16);
+       if ((reg16 & PCI_EXP_LNKCTL2_TLS) != PCI_EXP_LNKCTL2_TLS_2_5GT)
+           ret = -EINVAL;
+   }
+
+   if (ret) {
+       pci_err(parent, "ASPM: Changing Target Link Speed to 2.5 GT/s failed: %d\n", ret);
+       return ret;
+   }
+
+   pci_info(parent, "ASPM: Target Link Speed changed to 2.5 GT/s due to quirk\n");
+   return 0;
+}
+
 static bool pcie_retrain_link(struct pcie_link_state *link)
 {
    struct pci_dev *parent = link->pdev;
    unsigned long end_jiffies;
    u16 reg16;

+   if ((link->downstream->dev_flags & PCI_DEV_FLAGS_NO_RETRAIN_LINK_WHEN_NOT_GEN1) &&
+       pcie_downgrade_link_to_gen1(parent)) {
+       pci_err(parent, "ASPM: Retrain Link at higher speed is disallowed by quirk\n");
+       return false;
+   }
+
    pcie_capability_read_word(parent, PCI_EXP_LNKCTL, &reg16);
    reg16 |= PCI_EXP_LNKCTL_RL;
    pcie_capability_write_word(parent, PCI_EXP_LNKCTL, reg16);
diff --git a/drivers/pci/quirks.c b/drivers/pci/quirks.c
index 653660e3ba9e..4999ad9d08b8 100644
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -3553,23 +3553,46 @@ static void mellanox_check_broken_intx_masking(struct pci_dev *pdev)
 DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_MELLANOX, PCI_ANY_ID,
            mellanox_check_broken_intx_masking);

-static void quirk_no_bus_reset(struct pci_dev *dev)
+static void quirk_no_bus_reset_and_no_retrain_link(struct pci_dev *dev)
 {
-   dev->dev_flags |= PCI_DEV_FLAGS_NO_BUS_RESET;
+   dev->dev_flags |= PCI_DEV_FLAGS_NO_BUS_RESET |
+             PCI_DEV_FLAGS_NO_RETRAIN_LINK_WHEN_NOT_GEN1;
 }

 /*
- * Some Atheros AR9xxx and QCA988x chips do not behave after a bus reset.
+ * Atheros AR9xxx and QCA9xxx chips do not behave after a bus reset and also
+ * after retrain link when PCIe bridge is not in GEN1 mode at 2.5 GT/s speed.
  * The device will throw a Link Down error on AER-capable systems and
  * regardless of AER, config space of the device is never accessible again
  * and typically causes the system to hang or reset when access is attempted.
+ * Or if config space is accessible again then it contains only dummy values
+ * like fixed PCI device ID 0xABCD or values not initialized at all.
+ * Retrain link can be called only when using GEN1 PCIe bridge or when
+ * PCIe bridge has forced link speed to 2.5 GT/s via PCI_EXP_LNKCTL2 register.
+ * To reset these cards it is required to do PCIe Warm Reset via PERST# pin.
  * https://lore.kernel.org/r/20140923210318.498dacbd@dualc.maya.org/
+ * https://lore.kernel.org/r/87h7l8axqp.fsf@toke.dk/
+ * https://www.mail-archive.com/ath9k-devel@lists.ath9k.org/msg07529.html
  */
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0030, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0032, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x003c, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0033, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0034, quirk_no_bus_reset);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x002e,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0030,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0032,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0033,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0034,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x003c,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0042,
+            quirk_no_bus_reset_and_no_retrain_link);
+
+static void quirk_no_bus_reset(struct pci_dev *dev)
+{
+   dev->dev_flags |= PCI_DEV_FLAGS_NO_BUS_RESET;
+}

 /*
  * Root port on some Cavium CN8xxx chips do not successfully complete a bus
diff --git a/include/linux/pci.h b/include/linux/pci.h
index 86c799c97b77..fdbf7254e4ab 100644
--- a/include/linux/pci.h
+++ b/include/linux/pci.h
@@ -227,6 +227,8 @@ enum pci_dev_flags {
    PCI_DEV_FLAGS_NO_FLR_RESET = (__force pci_dev_flags_t) (1 << 10),
    /* Don't use Relaxed Ordering for TLPs directed at this device */
    PCI_DEV_FLAGS_NO_RELAXED_ORDERING = (__force pci_dev_flags_t) (1 << 11),
    /* Device does honor MSI masking despite saying otherwise */
    PCI_DEV_FLAGS_HAS_MSI_MASKING = (__force pci_dev_flags_t) (1 << 12),
+   /* Don't Retrain Link for device when bridge is not in GEN1 mode */
+   PCI_DEV_FLAGS_NO_RETRAIN_LINK_WHEN_NOT_GEN1 = (__force pci_dev_flags_t) (1 << 13),
 };
```

<!-- en PDF p.75 -->

スイッチの無効なポートは、いくつかのリソースを占めています。 RK3588 を例にすると、各ルートポートは、32ビットバースペースの 16MB を割り当てることができます。 ASM2812 などのスイッチは、以下のログに示すように、32ビットバースペースの 2MB に適用される。 lspciの結果によると、バス12のスイッチの2/3/a/bをポートするデバイスはありませんが、32ビットバースペースの8MBの追加合計を占めています。通常のデバイスに不十分な32ビットバーリソースをもたらします。

<!-- en PDF p.75 -->

```text
[   22.005666] pci 0001:12:00.0: BAR 8: no space for [mem size 0x00600000]
[   22.040400] pci 0001:12:00.0: BAR 8: failed to assign [mem size 0x00600000]
[   22.040402] pci 0001:12:08.0: BAR 8: no space for [mem size 0x00600000]
[   22.040406] pci 0001:12:08.0: BAR 8: failed to assign [mem size 0x00600000]
[   22.067370] pci 0001:12:00.0: BAR 9: assigned [mem 0x940000000-0x9401fffff 64bit pref]
[   22.067373] pci 0001:12:02.0: BAR 8: no space for [mem size 0x00200000]
[   22.080018] pci 0001:12:02.0: BAR 8: failed to assign [mem size 0x00200000]
[   22.080022] pci 0001:12:02.0: BAR 9: assigned [mem 0x940200000-0x9403fffff 64bit pref]
[   22.093658] pci 0001:12:03.0: BAR 8: no space for [mem size 0x00200000]
[   22.093661] pci 0001:12:03.0: BAR 8: failed to assign [mem size 0x00200000]
[   22.093663] pci 0001:12:03.0: BAR 9: assigned [mem 0x940400000-0x9405fffff 64bit pref]
[   22.106310] pci 0001:12:08.0: BAR 9: assigned [mem 0x940600000-0x9407fffff 64bit pref]
[   22.106313] pci 0001:12:0a.0: BAR 8: no space for [mem size 0x00200000]
[   22.120756] pci 0001:12:0a.0: BAR 8: failed to assign [mem size 0x00200000]
[   22.130702] pci 0001:12:0a.0: BAR 9: assigned [mem 0x940800000-0x9409fffff 64bit pref]
[   22.130705] pci 0001:12:0b.0: BAR 8: no space for [mem size 0x00200000]
[   22.144573] pci 0001:12:0b.0: BAR 8: failed to assign [mem size 0x00200000]

lspci -vvt
-+-[0003:30]---00.0-[31]----00.0  Realtek Semiconductor Co., Ltd. Device [10ec:8125]
 +-[0001:10]---00.0-[11-18]----00.0-[12-18]--+-00.0-[13]----00.0  Aquantia Corp. Device
 |                                           +-02.0-[14]--
 |                                           +-03.0-[15]--
 |                                           +-08.0-[16]----00.0  Aquantia Corp. Device
 |                                           +-0a.0-[17]--
 |                                           \-0b.0-[18]--
 \-[0000:00]---00.0-[01-ff]----00.0  ASMedia Technology Inc. Device [1b21:1164]

lspci -nn
0000:00:00.0 PCI bridge [0604]: Fuzhou Rockchip Electronics Co., Ltd Device [1d87:3588] (rev 01)
0000:01:00.0 SATA controller [0106]: ASMedia Technology Inc. Device [1b21:1164] (rev 02)
0001:10:00.0 PCI bridge [0604]: Fuzhou Rockchip Electronics Co., Ltd Device [1d87:3588] (rev 01)
0001:11:00.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:00.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:02.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:03.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:08.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:0a.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:0b.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:13:00.0 Ethernet controller [0200]: Aquantia Corp. Device [1d6a:14c0] (rev 03)
0001:16:00.0 Ethernet controller [0200]: Aquantia Corp. Device [1d6a:14c0] (rev 03)
0003:30:00.0 PCI bridge [0604]: Fuzhou Rockchip Electronics Co., Ltd Device [1d87:3588] (rev 01)
0003:31:00.0 Ethernet controller [0200]: Realtek Semiconductor Co., Ltd. Device [10ec:8125] (rev 05)
```

<!-- en PDF p.76 -->

このような問題に対処するには、スイッチのファームウェア設定がダウンストリームデバイスなしでポートのバースペースを閉じるために変更できるかどうかを確認するには、スイッチメーカーと交渉することをお勧めします。 スイッチのファームウェアが閉鎖できない場合、製品のトポロジーは比較的固定されています(つまり、スイッチの各スロットにデバイスのランダムなインサートはありません)、フィルタリング用の次のパッチを試してみることができます。

<!-- en PDF p.76 -->

```text
diff --git a/drivers/pci/probe.c b/drivers/pci/probe.c
index ece90a2..53bef6b 100644
--- a/drivers/pci/probe.c
+++ b/drivers/pci/probe.c
@@ -2794,6 +2794,37 @@ void __weak pcibios_fixup_bus(struct pci_bus *bus)
        /* nothing to do, expected to be removed in the future */
 }

+struct scan_blacklist_devfn {
+       u8 bus; /* bus number */
+       u8 dev; /* device number */
+       u8 func; /* function number */
+};
+
+#define ANY 0xff
+
+/* Please fill in the actual devices to be filtered in the sbl table, taking the above log as an example, filtering ports 2/3/a/b of bus12 */
+static struct scan_blacklist_devfn sbl[] = {
+       {12, 0x2, ANY},
+       {12, 0x3, ANY},
+       {12, 0xa, ANY},
+       {12, 0xb, ANY},
+};
+
+static bool pci_scan_check_blacklist(u8 bus, unsigned int devfn)
+{
+       int i;
+
+       for (i = 0; i < ARRAY_SIZE(sbl); i++) {
+               if (bus == sbl[i].bus && PCI_SLOT(devfn) == sbl[i].dev) {
+                       if (sbl[i].func == ANY)
+                               return true;
+                       else
+                               return sbl[i].func == PCI_FUNC(devfn);
+               }
+       }
+
+       return false;
+}
+
 /**
  * pci_scan_child_bus_extend() - Scan devices below a bus
  * @bus: Bus to scan for devices
@@ -2819,6 +2850,9 @@ static unsigned int pci_scan_child_bus_extend(struct pci_bus *bus,

        /* Go find them, Rover! */
        for (devfn = 0; devfn < 256; devfn += 8) {
+               if (pci_scan_check_blacklist(bus->number, devfn))
+                       continue;
+
                nr_devs = pci_scan_slot(bus, devfn);
```

<!-- en PDF p.77 -->

### 13.6 PCIe周辺IOバーリソース配分異常 {#136-pcie-peripheral-io-bar-resource-allocation-anomaly}

<!-- en PDF p.77 -->

列挙中、次のIO BARアドレススペースが異常に書き込まれ、同様のエラーログが報告され、割り当てられた[ioとエラーの更新、またはファームウェアバグなどの特徴的なキーワードが報告されます。 IO BARアドレス空間の制限のためのデバイスマニュアルをチェックすることをお勧めします。

<!-- en PDF p.77 -->

```text
dmesg | grep "0002:22"
[    2.324600] pci_bus 0002:22: extended config space not accessible
[    2.324764] pci 0002:22:00.0: [13f6:0111] type 00 class 0x040100
[    2.324873] pci 0002:22:00.0: [Firmware Bug]: reg 0x10: invalid BAR (can't size)
[    2.325445] pci 0002:22:00.0: supports D1 D2
[    2.331041] pci_bus 0002:22: busn_res: [bus 22-2f] end is updated to 22
```

<!-- en PDF p.77 -->

または:

<!-- en PDF p.77 -->

```text
console:/ $ dmesg | grep "0002:22"
[    2.434085] [  T117] pci_bus 0002:22: extended config space not accessible
[    2.434629] [  T117] pci 0002:22:00.0: [13f6:0111] type 00 class 0x040100
[    2.434842] [  T117] pci 0002:22:00.0: reg 0x10: initial BAR value 0x0000d000 invalid
[    2.434869] [  T117] pci 0002:22:00.0: reg 0x10: [io  size 0x0100]
[    2.435536] [  T117] pci 0002:22:00.0: supports D1 D2
[    2.458229] [  T117] pci_bus 0002:22: busn_res: [bus 22-2f] end is updated to 22
[    2.458542] [  T117] pci 0002:22:00.0: BAR 0: assigned [io  0x1000-0x10ff]
[    2.458581] [  T117] pci 0002:22:00.0: BAR 0: error updating (0x80801001 != 0x001001)
[    2.463002] [  T117] snd_cmipci 0002:22:00.0: enabling device (0080 -> 0081)
```

<!-- en PDF p.78 -->

コメント: PCIサウンドカードCMI8738を使用するときに上記のログは異常なプリントです。 PCIのネイティブデザインはX86アーキテクチャを目的としているため、IO BARアドレスの長さは通常小さいです。 CMI8738サウンドカードIO BAR0アドレスは0xFF00の範囲に制限されていますので、次のパッチを参照することができます。

<!-- en PDF p.78 -->

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3568.dtsi b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
index 9dc057637177..a060dcbf7df5 100644
--- a/arch/arm64/boot/dts/rockchip/rk3568.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
@@ -2311,7 +2311,7 @@
                phy-names = "pcie-phy";
                power-domains = <&power RK3568_PD_PIPE>;
                ranges = <0x00000800 0x0 0x80000000 0x3 0x80000000 0x0 0x800000
-                         0x81000000 0x0 0x80800000 0x3 0x80800000 0x0 0x100000
+                         0x81000000 0x0 0x00000000 0x3 0x80800000 0x0 0x100000
                          0x83000000 0x0 0x80900000 0x3 0x80900000 0x0 0x3f700000>;
                reg = <0x3 0xc0800000 0x0 0x400000>,
                      <0x0 0xfe280000 0x0 0x10000>;
```

<!-- en PDF p.78 -->

### 13.7 MSI/MSI-X 利用不能 {#137-msimsi-x-unavailability}

<!-- en PDF p.78 -->

周辺ドライバーの移植(主にWiFiを参照)の開発過程で、ホストサイド機能ドライバはMSIまたはMSI-X割込みを利用できず、異常なプロセスにつながることが考えられます。 トラブルシューティング手順を以下に追記:前述のメニュー設定、特にMSIに関連する設定を正しく選択できるように確認します。 rk3568.dtsiのノードが無効に設定されているか確認してください。 lspci -vvv を実行して、対応するデバイスがサポートしているか確認し、MSI または MSI-X を有効にしました。 このデバイスを例に挙げると、報告された機能により、現在では1のみ使用している32 64ビットのMSIをサポートしているが、有効化- は有効でないと表示されている。 正しく有効にすると、有効化+ が表示され、アドレスは 0x00000000fd4400XX と同じアドレスが表示されます。 この状況は、一般的にロードされていないデバイスドライバやMSI-Xをロード中に要求する失敗によって引き起こされます。 上記以外のドライバを参照し、pci_alloc_irq_vectorsなどの機能を使用してリクエストし、詳細を成熟したPCIe周辺ドライバの慣行と組み合わせて、カーネルのドキュメント/ PCI/MSI- HOWTO.txtドキュメントを記述およびトラブルシューティング例外を参照することができます。

<!-- en PDF p.78 -->

```text
Capabilities: [58] MSI: Enable- Count=1/32 Maskable- 64bit+
                Address: 0000000000000000  Data: 0000
```

<!-- en PDF p.78 -->

MSI または MSI-X が正しく適用されている場合は、次のコマンドを使用して、割込み数をエクスポートし、通常かどうかを確認します。 cat /proc/interrupts 。対応するドライバーの ITS-MSI 割込み (最後の列の要求ドライバ名に基づいて、たとえば、xhci_hcd ドライバーは、これらの MSI 割り込みをリクエストします)。理論的に、各通信伝送は ITS を増加させます。デバイスに通信や通信がない場合、または通信が異常な場合は、0 カウントがカウントされるか、通信速度が 0 になるかどうかはカウントされません。

<!-- en PDF p.79 -->

```text
229: 0 0 0 0 0 0 ITS-MSI 524288 Edge xhci_hcd
```

<!-- en PDF p.79 -->

MSIやMSI-Xの割込みを受けられない機能ドライバーが原因となる確率的イベントであれば、次の試みができます。 まず、対応する割込み番号を表示するには、 cat /proc/interrupts を実行します。 229を例にとって、別のCPUにテストを割く。 例えば、コマンド echo 2 > /proc/irq/229/smp_affinity_list を使って CPU2 に切り替えます。 プロトコルアナライザを使用して、プロトコル信号をキャプチャし、周辺機器がMSIまたはMSI-Xの中断をホストに送信し、例外につながるかどうかを確認します。 プロトコルアナライザは、一般的にはははんだ付けされたデバイスに対するシグナル取得をサポートしていません。 デバイスベンダーから金指板カードを購入し、当社のEVBでテストとシグナル取得を実行する必要があります。 また、当社のEVBは標準インターフェースの金指板カードのみに対応しています。 テストの下の装置がM.2インターフェイス装置(共通タイプに主A、キーB、キーM、キーB+M、キーE)、別のキーの出現そしてサイズのための付属装置の「M.2ハードウェア インターフェイス」セクションを参照し、アダプター板の対応するモデルを購入すると。

<!-- en PDF p.79 -->

### 13.8 周辺列挙と通信時のエラー報告 {#138-error-reporting-during-peripheral-enumeration-and-communication}

<!-- en PDF p.79 -->

以下は、通常の列挙後に通信中に突然のデバイスエラーが発生していたRK3566-EVB2のNVMeデバイスのログです。 デバイスに関係なく、通常列挙され有効にできる場合は、nvme 0000:01:00.0 と同様のログを見ることができます。デバイスを有効にします(0000 -> 0002)。 これにより、通信中にデバイスがエラーを報告する場合、次の3つの側面を検討してください。 発動器を使用して、任意の電圧低下を支配するために、トリガーされた周辺機器の電源を測定します。 発振器を使用して、発動の周辺機器のリセットをルールするために、発動機付けされた周辺機器の#PERST信号を測定します。 発動機付きPCIe PHYの0v9と1v8電源を測定するために、オシロスコープを使用して、PHY電源異常を除外します。 特別なリマインダー: RK EVB に信号の多重化の多くが、使用ジャンパーを複数の PCIe #PERST 制御信号を他の周辺IOs、ハードウェアと確認して下さい。 例えば、RK3566- EVB2 ジャンパーは異常で修正が必要だと認識しています。

<!-- en PDF p.79 -->

```text
[    2.426038] pci 0000:00:00.0:   bridge window [mem 0x300900000-0x3009fffff]
[    2.426183] pcieport 0000:00:00.0: of_irq_parse_pci: failed with rc=-22
[    2.427493] pcieport 0000:00:00.0: Signaling PME with IRQ 106
[    2.427712] pcieport 0000:00:00.0: AER enabled with IRQ 115
[    2.427899] pcieport 0000:00:00.0: of_irq_parse_pci: failed with rc=-22
[    2.428202] nvme nvme0: pci function 0000:01:00.0
[    2.428259] nvme 0000:01:00.0: enabling device (0000 -> 0002)
[    2.535404] nvme nvme0: missing or invalid SUBNQN field.
[    2.535522] nvme nvme0: Shutdown timeout set to 8 seconds
...
[   48.129408] print_req_error: I/O error, dev nvme0n1, sector 0
[   48.137197] nvme 0000:01:00.0: enabling device (0000 -> 0002)
[   48.137299] nvme nvme0: Removing after probe failure status: -19
[   48.147182] Buffer I/O error on dev nvme0n1, logical block 0, async page read
[   48.162900] nvme nvme0: failed to set APST feature (-19)
```

<!-- en PDF p.80 -->

### 13.9 周辺列挙プロセスにおけるファームウェアの例外 {#139-firmware-exception-during-peripheral-enumeration-process}

<!-- en PDF p.80 -->

デバイスが、バースペースを割り当てるときに列挙プロセス中に次の2種類のエラーを報告する場合、一般的に、デバイスのバースペースとプロトコルとの互換性のためであり、特別な処理を必要とする。 drivers/pci/quirks.cファイルを変更して、対応するデックス処理を追加する必要があります。特定の情報は、デバイスメーカーに相談する必要があります。現在、JMB585チップが提供するソリューションは、その問題を解決するために繰り返し読み込まれることが知られています。この機能は、その例外を解決することができます。

<!-- en PDF p.80 -->

```text
Type 1:
[    2.379768] rk-pcie 3c0000000.pcie: PCIe Link up, LTSSM is 0x30011
[    2.380155] rk-pcie 3c0000000.pcie: PCI host bridge to bus 0000:00
[    2.380187] pci_bus 0000:00: root bus resource [bus 00-0f]
[    2.380204] pci_bus 0000:00: root bus resource [??? 0x300000000-0x3007fffff flags 0x0] (bus address [0x00000000-0x007fffff])
[    2.380217] pci_bus 0000:00: root bus resource [io  0x0000-0xfffff] (bus address
[0x800000-0x8fffff])
[    2.380230] pci_bus 0000:00: root bus resource [mem 0x300900000-0x33fffffff] (bus address
[0x00900000-0x3fffffff])
[    2.394983] pci 0000:01:00.0: [Firmware Bug] reg 0x10: invalid BAR (can't size)

Type 2:
[    2.548219] pci 0000:01:00.0: [10ec:b723] type 00 class 0x028000
[    2.548389] pci 0000:01:00.0: reg 0x10: initial BAR value 0x00000000 invalid
[    2.548426] pci 0000:01:00.0: reg 0x10: [io  size 0x0100]
[    2.548549] pci 0000:01:00.0: reg 0x18: [mem 0x00000000-0x00003fff 64bit]
[    2.549132] pci 0000:01:00.0: supports D1 D2
[    2.549138] pci 0000:01:00.0: PME# supported from D0 D1 D2 D3hot D3cold
```

<!-- en PDF p.80 -->

### 13.10 PCIeデバイスバーアドレススペースにアクセスして、例外を引き起こします {#1310-accessing-pcie-device-bar-address-space-after-remapping-causes-exceptions}

<!-- en PDF p.80 -->

1. まず、カーネルがioremapを使用してPCIe周辺に割り当てられたBARアドレスをマップし、メモセットやmemcpyを使って読書と書き込み操作を行うと、アライメントの障害エラーが発生します。また、mmapがPCIe周辺機器に割り当てられたBARアドレスをユーザスペースにマップするために使用されている場合、メモセットまたはメモ帳は、読み書き操作に使用されます。これはシグバグエラーを生成します。 そのため、memcpy は、デバイスメモリタイプ(nGnRE)をサポートしていない ARM64 の DC ZVA のようなアライメントの最適化の問題やメムセットの使用指示を持っているということです。

<!-- en PDF p.81 -->

```text
[    69.195811] Unhandled fault: alignment fault (0x96000061) at 0xffffff8009800000
[    69.195829] Internal error: : 96000061 [#1] PREEMPT SMP
[    69.363352] Modules linked in:
[    69.363655] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.19.172 #691
[    69.364205] Hardware name: Rockchip rk3568 evb board (DT)
[    69.364688] task: ffffffc00a300000 task.stack: ffffffc00a2dc000
[    69.365227] PC is at __memset+0x16c/0x190
[    69.365593] LR is at snda_alloc_res+0xac/0xfc
[    69.366054] pc : [<ffffff800839a2ac>] lr : [<ffffff80085055b8>] pstate: 404000c5
[    69.366713] sp : ffffffc00a2df810
```

<!-- en PDF p.81 -->

ソリューション: memset_io または memset_fromio/memset_toio API を代わりに使用してください。ユーザスペース操作が必要な場合は、ループの割り当てを使用してコピーまたはクリアメモリを使用します。さらに、プログラムが上記の例外をトリガーする場合、カーネルの設定で CONFIG_ROCKCHIP_ARM64_ALIGN_FAULT_FIX を有効にすることを強くお勧めします。

<!-- en PDF p.81 -->

2. 次に、BAR スペース割込み操作が次の同様の例外をトリガーした場合、RK3588 では、コンパイラが 4 つのアドレスへの連続アクセスを最適化し、プラットフォームがサポートしていない 16 バイトのアクセスに最適化するからです。

<!-- en PDF p.81 -->

```text
[14037.477507][    C3] SError Interrupt on CPU3, code 0xbe000011 -- SError
[14037.477512][    C3] CPU: 3 PID: 2037 Comm: memtest Not tainted 5.10.110 #1690
[14037.477514][    C3] Hardware name: Rockchip RK3588 EVB1 LP4 V10 Board (DT)
[14037.477516][    C3] pstate: 00001000 (nzcv daif -PAN -UAO -TCO BTYPE=--)
[14037.477518][    C3] pc : 0000000000405d58
[14037.477519][    C3] lr : 0000000000405fb4
[14037.477521][    C3] sp : 0000007fc48effd0
[14037.477522][    C3] x29: 0000007fc48effd0 x28: 0000000000000000
[14037.477529][    C3] x27: 0000000000452000 x26: 000000000048b000
[14037.477533][    C3] x25: 000000000048b000 x24: 0000000000000018
[14037.477537][    C3] x23: 0000000000489030 x22: 0000000000400280
[14037.477541][    C3] x21: 0000000000000000 x20: 0000000000400eb8
[14037.477545][    C3] x19: 0000000000400df0 x18: 0000000000000000
[14037.477549][    C3] x17: 0000000000417e00 x16: 0000000000489030
[14037.477554][    C3] x15: 000000000572c738 x14: 0000000000000000
[14037.477558][    C3] x13: 0000000000000150 x12: 000000000048b000
[14037.477562][    C3] x11: 0000000000000000 x10: 0000200000000000
[14037.477566][    C3] x9 : 00003fffffffffff x8 : 00000000000000de
[14037.477570][    C3] x7 : 0000000000000000 x6 : 000000000048af30
[14037.477574][    C3] x5 : 00000000f0000000 x4 : 0000000000000000
[14037.477578][    C3] x3 : 0000000000000001 x2 : 0000000000000001
[14037.477582][    C3] x1 : 0000000000489058 x0 : 0000000000000000
[14037.477587][    C3] Kernel panic - not syncing: Asynchronous SError Interrupt
[14037.477589][    C3] CPU: 3 PID: 2037 Comm: memtest Not tainted 5.10.110 #1690
[14037.477590][    C3] Hardware name: Rockchip RK3588 EVB1 LP4 V10 Board (DT)
[14037.477592][    C3] Call trace:
[14037.477593][    C3]  dump_backtrace+0x0/0x1a8
[14037.477594][    C3]  show_stack+0x18/0x28
[14037.477596][    C3]  dump_stack_lvl+0xcc/0xf4
[14037.477598][    C3]  dump_stack+0x18/0x58
[14037.477600][    C3]  panic+0x170/0x36c
[14037.477602][    C3]  nmi_panic+0x8c/0x90
[14037.477603][    C3]  arm64_serror_panic+0x78/0x84
[14037.477605][    C3]  arm64_is_fatal_ras_serror+0x34/0xc8
[14037.477607][    C3]  do_serror+0x6c/0x98
[14037.477608][    C3]  el0_error_naked+0x14/0x1c
[14037.477622][    C2] CPU2: stopping
[14037.477684][    C0] CPU0: stopping
[14037.477711][    C1] CPU1: stopping
[14037.477718][    C1] CPU: 1 PID: 0 Comm: swapper/1 Not tainted 5.10.110 #1690
[14037.477720][    C1] Hardware name: Rockchip RK3588 EVB1 LP4 V10 Board (DT)
[14037.477722][    C1] Call trace:
[14037.477729][    C1]  dump_backtrace+0x0/0x1a8
[14037.477734][    C1]  show_stack+0x18/0x28
[14037.477739][    C7] CPU7: stopping
[14037.477744][    C1]  dump_stack_lvl+0xcc/0xf4
[14037.477749][    C6] CPU6: stopping
[14037.477753][    C1]  dump_stack+0x18/0x58
[14037.477760][    C1]  local_cpu_stop+0x60/0x70
[14037.477764][    C1]  ipi_handler+0x1a4/0x310
[14037.477769][    C4] CPU4: stopping
[14037.477778][    C1]  handle_percpu_devid_fasteoi_ipi+0x7c/0x1c8
```

<!-- en PDF p.82 -->

addr を想定して、プログラム内の PCIe デバイス BAR アドレスを再マップし、このアドレスに 4 つの連続アドレス割り当て操作を実行します。コード ポイント 1、2、3 のいずれかでメモリ障壁() を追加してください。

<!-- en PDF p.82 -->

```text
/* If used in user space, the following implementation of barrier is required */
# define barrier() __asm__ __volatile__("": : :"memory")

*((u32 *)((void *)addr + 0x0)) = 0x11111111;
/* Code Point 1 */
*((u32 *)((void *)addr + 0x4)) = 0x44444444;
/* Code Point 2 */
*((u32 *)((void *)addr + 0x8)) = 0x88888888;
/* Code Point 3 */
*((u32 *)((void *)addr + 0xc)) = 0xcccccccc;
```

<!-- en PDF p.82 -->

3. すべてのPCIeデバイスBARアドレスにアクセスするには、一般的には2つの条件に厳密に遵守する必要があります。 禁止非均等なアドレス アクセスされたアドレス たとえば、長さがDWordアクセスである場合、アドレスは単語整列されず、少なくともDWordまたはQWord整列されなければならないなど、アクセスされたアドレスは、コンパイラの最適化に注意を払う必要があります。 そのため、ユーザースペースプログラムが読み書きを避けるために-O0コンパイルの最適化レベルの使用を必要とする場合は、L-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F-F

<!-- en PDF p.83 -->

### 13.11 PCIe から USB デバイス ドライバー (xhci) 読み込み例外 {#1311-pcie-to-usb-device-driver-xhci-loading-exception}

<!-- en PDF p.83 -->

一部の商用で利用可能なPCIe to USBチップ、VL805、リンクの確立後にドライバのロード例外を体験してください。 主な例外ポイントは、xHCIチップリセットの待ち時間を完了する失敗です。これは、コンバージョンチップのファームウェアのアップグレードの必要性に起因する可能性があります。 テストはPCプラットフォームで行うことができます。ファームウェアのアップグレードが必要な場合は、サプライヤーにお問い合わせください。

<!-- en PDF p.83 -->

```text
[ 6.289987] pci 0000:01:00.0: xHCI HW not ready after 5 sec (HC bug?) status = 0x811
[ 6.531098] xhci_hcd 0000:01:00.0: xHCI Host Controller
[ 6.531803] xhci_hcd 0000:01:00.0: new USB bus registered, assigned bus number 3
[ 16.532539] xhci_hcd 0000:01:00.0: can't setup: -110
[ 16.533033] xhci_hcd 0000:01:00.0: USB bus 3 deregistered
[ 16.533712] xhci_hcd 0000:01:00.0: init 0000:01:00.0 fail, -110
[ 16.534281] xhci_hcd: probe of 0000:01:00.0 failed with error -110
```

<!-- en PDF p.83 -->

問題が主張している場合は、drivers/usb/host/pci-quirks.cの次のパッチを試すことができます

<!-- en PDF p.83 -->

```text
diff --git a/drivers/usb/host/pci-quirks.c b/drivers/usb/host/pci-quirks.c
index 3ea435c..cca536d 100644
--- a/drivers/usb/host/pci-quirks.c
+++ b/drivers/usb/host/pci-quirks.c
@@ -1085,8 +1085,11 @@ static void quirk_usb_early_handoff(struct pci_dev *pdev)
    /* Skip Netlogic mips SoC's internal PCI USB controller.
     * This device does not need/support EHCI/OHCI handoff
     */
-   if (pdev->vendor == 0x184e) /* vendor Netlogic */
+   if ((pdev->vendor == 0x184e) ||
+       (pdev->vendor == PCI_VENDOR_ID_VIA && pdev->device == 0x3483)) {
+       /* Taking VL805 as an example, other chips should fill in the correct vendor ID and device ID */
+       dev_warn(&pdev->dev, "bypass xhci quirk for VL805\n");
        return;
+   }
    if (pdev->class != PCI_CLASS_SERIAL_USB_UHCI &&
            pdev->class != PCI_CLASS_SERIAL_USB_OHCI &&
            pdev->class != PCI_CLASS_SERIAL_USB_EHCI &&
```

<!-- en PDF p.83 -->

### 睡眠のWakeupの間に13.12 PCIe 3.0インターフェイス システム異常に {#1312-pcie-30-interface-system-anomaly-during-sleep-wake-up}

<!-- en PDF p.83 -->

スリープウェイクアップテストは、次のログに示され、3.3v電源が睡眠中にオフになったときにクロッククリスタルへの電源が異常に影響されたことである。 問題は3つの側面から対処してください:vpcie3v3-supplyの電源構成がdtsで、電源の最大と最小の設定が不当であるかどうか、異常な電力操作につながるかどうかは、それが睡眠前にオフになったかどうか、またはそれが再び睡眠障害後にオンにされていない場合、または電力低下が不十分であった場合は、クロッククリスタルを測定します。 クロッククリスタルチップを誤動作させる 3.3v電源の電源と外部電源への結晶を変化させます

<!-- en PDF p.84 -->

異常を除去

<!-- en PDF p.84 -->

```text
[   17.406781] PM: suspend entry (deep)
[   17.406839] PM: Syncing filesystems ... done.
[   17.471710] Freezing user space processes ... (elapsed 0.002 seconds) done.
[   17.474337] OOM killer disabled.
[   17.474343] Freezing remaining freezable tasks ... (elapsed 0.001 seconds) done.
[   17.476200] Suspending console(s) (use no_console_suspend to debug)
[   17.479152] android_work: sent uevent USB_STATE=DISCONNECTED
[   17.480290] [WLAN_RFKILL]: Enter rfkill_wlan_suspend
[   17.501382] rk-pcie 3c0000000.pcie: fail to set vpcie3v3 regulator
[   17.501406] dpm_run_callback(): genpd_suspend_noirq+0x0/0x18 returns -22
[   17.501418] PM: Device 3c0000000.pcie failed to suspend noirq: error -22
[   38.506580] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[   38.506601] rcu:  1-...0: (1 GPs behind) idle=25a/1/0x4000000000000000 softirq=4657/4657 fqs=2100
[   38.506604] rcu:  (detected by 0, t=6302 jiffies, g=4609, q=17)
[   38.506613] Task dump for CPU 1:
[   38.506617] kworker/u8:4    R  running task        0  1380      2 0x0000002a
[   38.506642] Workqueue: events_unbound async_run_entry_fn
[   38.506647] Call trace:
[   38.506657]  __switch_to+0xe4/0x138
[   38.506667]  pci_pm_resume_noirq+0x0/0x120
[  101.523233] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[  101.523250] rcu:  1-...0: (1 GPs behind) idle=25a/1/0x4000000000000000 softirq=4657/4657 fqs=8402
[  101.523253] rcu:  (detected by 0, t=25207 jiffies, g=4609, q=17)
[  101.523260] Task dump for CPU 1:
[  101.523264] kworker/u8:4    R  running task        0  1380      2 0x0000002a
[  101.523284] Workqueue: events_unbound async_run_entry_fn
[  101.523288] Call trace:
[  101.523297]  __switch_to+0xe4/0x138
[  101.523307]  pci_pm_resume_noirq+0x0/0x120
```

<!-- en PDF p.84 -->

### 13.13 PCIeデバイスがPMモードに移行すると、モジュールの例外が発生します {#1313-pcie-device-transition-to-pm-mode-causes-module-exception}

<!-- en PDF p.84 -->

スリープから目覚めした時にD3ホットからD0へ設定を切り替えることができないWi-Fiモジュールが観察され、スリープウェイクプロセスの失敗が起きている。PCIeコントローラードライバーがリンクを強制してL2を入力し、リセットすると、リンクとデバイスは、起動後にL0とD0状態に戻すことができますので、プロトコルスタックがD0状態にモジュールをセットできるかどうかは、起動後の使用には影響しません。そのため、パッチが修復されるように、パッチが装備されていることを試みることができます。

<!-- en PDF p.84 -->

```text
[ 848.869840] PM: Some devices failed to suspend, or early wake event detected
[ 848.871600] rtl88x2ce 0000:01:00.0: Refused to change power state, currently in D3
[ 848.946128] rtl88x2ce 0000:01:00.0: Refused to change power state, currently in D3
[ 848.962770] rtl88x2ce 0000:01:00.0: Refused to change power state, currently in D3
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -1859,6 +1865,15 @@ static void quirk_d3hot_delay(struct pci_dev *dev, unsigned int delay)
                 dev->d3_delay);
 }

+ /* Some devices report short delay it actually need, fix them! */
+static void quirk_wifi_pm(struct pci_dev *dev)
+{
+       /* Ask your vendor how long it takes for D3 to D0 !!! */
+       if (dev->vendor == PCI_VENDOR_ID_FOO && dev->device == PCI_DEVICE_ID_BAR)
+               quirk_d3hot_delay(dev, 200); /* e.g 200ms, can be more for test */
+}
+
+DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_FOO, PCI_DEVICE_ID_BAR, quirk_wifi_pm);
+/* Please Add your own PID and VID */
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -1334,6 +1334,12 @@ DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_AL, PCI_ANY_ID,
 DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_VIA, PCI_ANY_ID,
                                PCI_CLASS_STORAGE_IDE, 8, quirk_no_ata_d3);

+/* Some Wireless devices cannot transit from D3 to D0 by writing PCI_PM_CTRL */
+DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_FOO, PCI_DEVICE_ID_BAR,
+                             PCI_CLASS_NOT_DEFINED, 8, quirk_no_ata_d3);
+/* Please Add your own PID and VID */
--- a/drivers/pci/pci.c
+++ b/drivers/pci/pci.c
@@ -818,7 +818,7 @@ static int pci_raw_set_power_state(struct pci_dev *dev, pci_power_t state)
        if (!dev->pm_cap)
            return -EIO;
+       /* Block all requests to D3hot */
+       if (state == PCI_D3hot)
+           return 0;
```

<!-- en PDF p.85 -->

### 13.14 PCIe周辺睡眠障害とコネクティビティの問題 {#1314-pcie-peripheral-sleep-wake-up-failures-and-connectivity-issues}

<!-- en PDF p.85 -->

原則として、PCIe周辺機器は睡眠中に電源遮断されるべきです。ハードウェアの制限が遅い電力ダウンプロセスで行われる場合、迅速なウェイクアップは、再電力化に伴う不十分な電力除去につながり、周辺モジュールが故障する原因を引き起こします。この問題は一般的ですが、異常な電力損失を防ぐため、問題が比較的顕著になっている、電源に大きなカップリングコンデンサを追加しました。以下のリスクテストパッチを適用することができます。問題は、一般的には、問題が再現できるかどうかを証明することができます。

<!-- en PDF p.85 -->

```text
--- a/kernel/cpu.c
+++ b/kernel/cpu.c
@@ -1724,11 +1724,11 @@ int freeze_secondary_cpus(int primary)
                if (cpu == primary)
                        continue;

-               if (pm_wakeup_pending()) {
+               //if (pm_wakeup_pending()) {
                        pr_info("Wakeup pending. Abort CPU freeze\n");
                        error = -EBUSY;
                        break;
-               }
+               //}

                trace_suspend_resume(TPS("CPU_OFF"), cpu, true);
                error = _cpu_down(cpu, 1, CPUHP_OFFLINE);
```

<!-- en PDF p.86 -->

このような問題に対処するには、2つの強力なアプローチが必要です。PCIeモジュールの排出回路をハードウェア側で変更し、合理的な放電期間を確保し、最大限の放電時間tを提供します。ソフトウェア側では、電力供給と周辺機器のパワーダウンの遅延を追加して、システムを再活性化する前に渡したtが、以下の例のように、ウェイクアップ時に示されているようにします。

<!-- en PDF p.86 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
@@ -63,6 +63,7 @@
                enable-active-high;
                gpio = <&gpio0 RK_PD4 GPIO_ACTIVE_HIGH>;
                startup-delay-us = <5000>;
+               off-on-delay-us = <500000>; //The maximum duration t provided by hardware
                vin-supply = <&dc_12v>;
        };
```

<!-- en PDF p.86 -->

### 13.15 デバイスは、レガシーの中断番号0に割り当て {#1315-device-allocated-to-legacy-interrupt-number-0}

<!-- en PDF p.86 -->

```text
0002:21:00.0 Serial controller: Device 1c00:3853 (rev 10) (prog-if 05 [16850])
        Subsystem: Device 1c00:3853
        Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Interrupt: pin A routed to IRQ 0
        Region 0: I/O ports at 1000 [disabled] [size=256]
        Region 1: Memory at 380900000 (32-bit, prefetchable) [disabled] [size=32K]
        Region 2: I/O ports at 100100 [disabled] [size=4]
        [virtual] Expansion ROM at 380908000 [disabled] [size=32K]
        Capabilities: [60] Power Management version 3
```

<!-- en PDF p.87 -->

実際にデフォルトでは割り当てられていない状態である、Pin A が、従来の割込み番号 0 に割り当てられていることを観察できます。 原則、カーネルのcmdlineでMSI割込みが無効になっているかどうかにかかわらず、Pciバスドライバーが読み込まれるときにPCIeプロトコルスタックはpci_assign_irq関数を呼び出し、周辺設定スペースの0x3dレジスタを読み、ピン値を決定します。 読み込まれたピン値に基づいて、マッピングが実行され、マップされた仮想割込み番号が割り当てられ、周辺設定スペースの0x3cレジスタに書かれています。 そのため、従来の割込み数が切り出せない状況では、一般的には遭遇しないと予想される。 この場合、周辺機器は、通常、デバイスドライバの通常の実行に影響を与える、従来のタイプの割込みを発行することはできません。 現在、一部の顧客は、非LinuxプラットフォームからLinuxにPCIeデバイスドライバを移植する際に、pciバスドライバモデルにうまく適応していないことが判明し、pci_assign_irq関数が呼び出されていないため、従来の割込みの割り当てが重要になっています。

<!-- en PDF p.87 -->

### 13.16 IOアドレス空間にアクセスできない 周辺機器に割り当てられた {#1316-inability-to-access-the-io-address-space-allocated-to-peripherals}

<!-- en PDF p.87 -->

```text
0002:21:00.0 Serial controller: Device 1c00:3853 (rev 10) (prog-if 05 [16850])
        Subsystem: Device 1c00:3853
        Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Interrupt: pin A routed to IRQ 0
        Region 0: I/O ports at 1000 [disabled] [size=256]
        Region 1: Memory at 380900000 (32-bit, prefetchable) [disabled] [size=32K]
        Region 2: I/O ports at 100100 [disabled] [size=4]
        [virtual] Expansion ROM at 380908000 [disabled] [size=32K]
        Capabilities: [60] Power Management version 3

0002:21:00.0 Serial Controler; device 1c00:3853 (rev 10)
00: 00 1c 53 38 00 00 10 00 10 05 00 07 00 00 00 00
10: 01 00 80 80 08 00 90 80 01 01 80 80 00 00 00 00
20: 00 00 00 00 00 00 00 00 00 00 00 00 00 1c 53 38
30: 00 00 00 00 60 00 00 00 00 00 00 00 00 01 00 00

console:/ # cat /proc/ioports
00000000-000fffff : I/O
  00001000-00001fff : PCI Bus 0002:21
    00001000-00001007 : 0002:21:00.0
    00001008-0000100f : 0002:21:00.2
    00001010-00001017 : 0002:21:00.2
```

<!-- en PDF p.87 -->

対応するPCIeバスが0x80800000である間、lspciはこの周辺機器のIOポート割り当てアドレスを示すことが0x1000であることを観察することができます。 rk3568.dtsi の定義に一致しません。 PCIe3x2を例にすると、IOポートの定義された物理開始アドレスは0x380800000で、0x80800000のPCIeバスの開始アドレスに対応する。 そのため、IOコマンドやdevmemコマンドを直接使用して、物理アドレス 0x1000 にアクセスしたり、ioremap の後のアドレスにアクセスするためのソフトウェアは、それ以外の例外が発生することはありません。

<!-- en PDF p.88 -->

これまでの理由からこの状況は発生します。x86 PCIeでは、IOポートアドレスとメモリポートアドレスは、IOポートアドレスの16M以下のアドレスセグメントと別々に分けられます。ARMプラットフォームで使用されるPCIe IOアドレスポートは、メモリポートによってシミュレートされます。 そのため、PCIeプロトコルスタックは、そのアドレスを16M以下に制限し、X86プラットフォームでより一貫して作るため、IOポートアドレスを計算する際に変換のレイヤーを作成しました。変換の原則は、IOポートの開始アドレスとして、4Kで整列した0x1000を使用することです。言い換えれば、IOポートはlspciで見られる0x1000に、物理アドレス0x380800000に対応するためです。 そのため、IOコマンドやdevmemコマンドを使用する場合は、0x380800000に直接アクセスすることができます。同様に、割り当てられたIOポートアドレスが0x101010の場合、この原則に従って、アクセスされるべき必要な実際の物理的アドレスは0x380800010です。 自分のドライバーを書いて、アクセスするための実際のIOポートアドレスを取得したい場合は、シリアルポートドライバ8250_port.cと8250_pci.cの参照ができます。pci_ioremap_barとrequest_regionのの組み合わせを使用して、IOmap後のIOポートとCPUアドレスの実際の物理的アドレスを取得する機能。

<!-- en PDF p.88 -->

### 13.17 PCSATAデバイスディスク番号へのIeは修正されていません {#1317-pcie-to-sata-device-disk-numbers-are-not-fixed}

<!-- en PDF p.88 -->

ドライバーの初期化がスレッドベースであるため、複数のPCIeコントローラーに接続された外部SATAチップの初期化順序は固定されません。実際には、各SATAチップの下に複数のハードディスク識別子が固定されていますが、複数のSATAチップ間のハードディスク識別子は固定されません。例えば、1つの起動時に、最初のSATAチップの下にある4つのハードディスクがsda~sddであり、第2SATAチップ下にある4つのハードディスクはSATAチップがハードディスクがSDA-SATAチップの下にあるか、SATAチップがハードディスクがハードディスクがSDA-SDチップのハードディスクが4つになる可能性があります。 これらのハードディスクの順序を完全に修正するには、アプリケーションレイヤーでハードディスクパスを横断し、コントローラアドレス(例、fe160000.pcie)に従ってSATAチップを修正し、注文を修正するためのシンボリックリンクを作成することができます。 アプリケーションレイヤーを簡素化したい場合は、CONFIG_PCIE_RK_THREADED_INITを削除することによりスレッドの初期化を無効にすることもできます。

<!-- en PDF p.88 -->

```text
ls -al /sys/block/sd*

rwxrwxrwx    1 root     root             0 Jan  1 00:00 /sys/block/sda -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata2/host1/target1:0:0/1:0:0:0/block/sda

lrwxrwxrwx    1 root     root             0 Jan  1 00:00 /sys/block/sdb -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata3/host2/target2:0:0/2:0:0:0/block/sdb

lrwxrwxrwx    1 root     root             0 Jan  1 00:03 /sys/block/sdc -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata4/host3/target3:0:0/3:0:0:0/block/sdc

lrwxrwxrwx    1 root     root             0 Jan  1 00:00 /sys/block/sdd -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata5/host4/target4:0:0/4:0:0:0/block/sdd
```

<!-- en PDF p.89 -->

### 13.18 PCIeデバイスはリンクができませんが、列挙不能 {#1318-pcie-devices-can-link-but-fail-to-enumerate}

<!-- en PDF p.89 -->

デバイスがリンクできるが、列挙されていない場合、例えば、lspciはルートポートのバス0を見ることができるが、次のレベルのバス1などではない。

<!-- en PDF p.89 -->

```text
rk-pcie fe150000.pcie: PCIe Link up, LTSSM is 0x30011
rk-pcie fe150000.pcie: PCI host bridge to bus 0000:00
pci_bus 0000:00: root bus resource [bus 00-0f]
pci_bus 0000:00: root bus resource [??? 0xf0000000-0xf00fffff flags 0x0]
pci_bus 0000:00: root bus resource [io  0x300000-0x3fffff] (bus address [0xf0100000-0xf01fffff])
pci_bus 0000:00: root bus resource [mem 0xf0200000-0xf0ffffff]
pci_bus 0000:00: root bus resource [mem 0x900000000-0x93fffffff pref]
pci 0000:00:00.0: [1d87:3588] type 01 class 0x060400
pci 0000:00:00.0: reg 0x10: [mem 0x00000000-0x3fffffff]
pci 0000:00:00.0: reg 0x14: [mem 0x00000000-0x3fffffff]
pci 0000:00:00.0: reg 0x38: [mem 0x00000000-0x0000ffff pref]
pci 0000:00:00.0: supports D1 D2
pci 0000:00:00.0: PME# supported from D0 D1 D3hot

lspci
0000:00:00.0 PCI bridge: Fuzhou Rockchip Electronics Co., Ltd Device 3588 (rev 01) (prog-if 00 [Normal decode])
```

<!-- en PDF p.89 -->

そのため、次のレベルのデバイスのベンダーIDが、つまりバス1のデバイスが違法な値であることを確認します。 pci_bus_generic_read_dev_vendor_idファイルのdrivers/pci/probe.c機能にプリント確認を追加してください。プロトコルスタックは、違法IDの4種類にデフォルトで設定されています。

<!-- en PDF p.89 -->

```text
--- a/drivers/pci/probe.c
+++ b/drivers/pci/probe.c
@@ -2314,6 +2314,8 @@ bool pci_bus_generic_read_dev_vendor_id(struct pci_bus *bus, int devfn, u32 *l,
        if (pci_bus_read_config_dword(bus, devfn, PCI_VENDOR_ID, l))
                return false;

+       dev_info(&bus->dev, "vendor id is 0x%x\n", *l);
+
        /* Some broken boards return 0 or ~0 if a slot is empty: */
        if (*l == 0xffffffff || *l == 0x00000000 ||
            *l == 0x0000ffff || *l == 0xffff0000)
```

<!-- en PDF p.89 -->

現在、ZX-200スイッチチップは、リセットを解除した後にビンをロードして実行する時間が長くなります。これにより、内部プログラムが完全に実行されていないため、RCがリンクアップ後に列挙したときに0の違法IDが読まれている可能性があります。 同様の状況が発生した場合は、次のパッチでそれを修正してみてください。 パッチはまだ問題が解決しない場合は、デバイスメーカーに連絡して特定の理由を調査するのに役立ちます。

<!-- en PDF p.90 -->

```text
--- a/drivers/pci/controller/dwc/pcie-dw-rockchip.c
+++ b/drivers/pci/controller/dwc/pcie-dw-rockchip.c
@@ -814,7 +814,7 @@ static int rk_pcie_establish_link(struct dw_pcie *pci)
                         * that LTSSM max timeout is 24ms per period, we can wait a bit
                         * more for Gen switch.
                         */
-                       msleep(50);
+                       msleep(1000);
                        /* In case link drop after linkup, double check it */
                        if (dw_pcie_link_up(pci)) {
                                dev_info(pci->dev, "PCIe Link up, LTSSM is 0x%x\n",
```

<!-- en PDF p.90 -->

### 13.19 PCIe デバイスは、列挙がりがちなが、アクセスが異常である {#1319-pcie-devices-can-be-enumerated-but-access-is-abnormal}

<!-- en PDF p.90 -->

一部のデバイスには、システムによる列挙を確率的に導くことができる十分な#PERSTリセット時間がないかもしれませんが、異常な操作。例えば、PCIeスイッチを使用して、展開し、次にRTL8111ネットワークカードを接続すると、次の異常情報が発生しました。この場合、DTSにロックチップ、perst-inactive-msプロパティを追加することにより、#PERSTリセット時間を増加させる必要があります。詳細は、DTSのプロパティセクションを参照してください。

<!-- en PDF p.90 -->

```text
[    8.739794] enP4p67s0f0: 0xffffffc0127bd000, 86:41:ff:d2:48:a0, IRQ 133
[   10.178084] ------------[ cut here ]------------
[   10.178100] WARNING: CPU: 6 PID: 691 at drivers/net/ethernet/realtek/r8168/r8168_n.c:7291 rtl8168_wait_phy_ups_resume+0x6c/0x88
[   10.178104] Modules linked in:
[   10.178112] CPU: 6 PID: 691 Comm: dhcpcd Not tainted 5.10.66 #1
[   10.178116] Hardware name: Rockchip RK3588 NVR DEMO LP4 V10 Board (DT)
[   10.178121] pstate: 60400089 (nZCv daIf +PAN -UAO -TCO BTYPE=--)
[   10.178127] pc : rtl8168_wait_phy_ups_resume+0x6c/0x88
[   10.178132] lr : rtl8168_wait_phy_ups_resume+0x54/0x88
[   10.178135] sp : ffffffc01358ba30
[   10.178139] x29: ffffffc01358ba30 x28: 0000000000001043
[   10.178145] x27: 0000000000000000 x26: 0000000000008914
[   10.178151] x25: 0000000000000000 x24: ffffff8102e10c38
[   10.178157] x23: 0000000000418958 x22: 0000000000000002
[   10.178163] x21: ffffff8102e109c0 x20: 0000000000000064
[   10.178168] x19: 0000000000000007 x18: 0000000000000000
[   10.178174] x17: 0000000000000000 x16: 0000000000000000
[   10.178179] x15: 000000000000000a x14: 00000000000b49d2
[   10.178186] x13: 0000000000000006 x12: ffffffffffffffff
[   10.178191] x11: 0000000000000010 x10: ffffffc09358b767
[   10.178197] x9 : ffffffc0104d3868 x8 : 0000000000000000
[   10.178202] x7 : 663a31343a363820 x6 : 00000000ffff0000
[   10.178208] x5 : 0000000000000004 x4 : 000000000000ffff
[   10.178213] x3 : 0000000000000006 x2 : ffffffc011dcbbb8
[   10.178219] x1 : ffffffc01358b9f0 x0 : 0000000000005dc3
[   10.178225] Call trace:
[   10.178231]  rtl8168_wait_phy_ups_resume+0x6c/0x88
[   10.178236]  rtl8168_exit_oob+0x2e8/0x36c
[   10.178241]  rtl8168_open+0x1c8/0x37c
[   10.178247]  __dev_open+0x154/0x17c
[   10.178252]  __dev_change_flags+0xfc/0x1ac
[   10.178257]  dev_change_flags+0x30/0x70
[   10.178263]  devinet_ioctl+0x288/0x51c
[   10.178268]  inet_ioctl+0x1b8/0x1e8

Output of lspci -vvv:
0003:31:00.0 Class 0108: Device 8086:f1a5 (rev ff) (prog-if ff)
        !!! Unknown header type 7f
```

<!-- en PDF p.91 -->

### 13.20 NVMe デバイスは、長期運用の下で異常を展示 {#1320-nvme-device-exhibits-anomalies-under-long-term-operation}

<!-- en PDF p.91 -->

```text
[186825.261896] nvme nvme0: Abort status: 0x0
[187047.435152] nvme nvme0: Abort status: 0x0
[187052.740828] nvme nvme0: I/O 256 QID 1 timeout, aborting
[187082.743811] nvme nvme0: I/O 256 QID 1 timeout, reset controller
[187092.649150] nvme nvme0: Abort status: 0x0
[187389.590726] nvme nvme0: I/O 709 QID 2 timeout, aborting
[187396.088472] nvme nvme0: Abort status: 0x0
[187419.670448] nvme nvme0: I/O 736 QID 2 timeout, aborting
[187430.034886] nvme nvme0: Abort status: 0x0
[187449.750258] nvme nvme0: I/O 736 QID 2 timeout, reset controller
```

<!-- en PDF p.91 -->

ストレステスト中に、NVMe デバイス内の異常が観察されます。上記のログから、NVMe デバイスが返したデバイスの状態が 0 であることがわかります。これは、リンク異常にいたら 0xf になります。そのため、この時点でリンクの問題を除く。この場合、デバイスの動作温度を優先的に考慮してください。最初に、カーネル NVMe の温度制御の設定 CONFIG_NVME_HWMON を有効にします。次に、hwmons ノードを nvmon と idmnVMe で確認し、NVMe を 制御する場合には、NVMe を 制御します。 各NVMeデバイス猫/sys/class/hwmon/hwmon8/*inputの温度カウントを読んで、ストレステスト中に温度変化を観察し、それがデバイスの定格動作温度を超えたかどうかを確認します。 動作温度が制限を超えると判断された場合、冷却条件を改善したり、ユーザースペースで対応するハードディスク温度制御戦略を実行します。

<!-- en PDF p.91 -->

```text
[ 3836.614828] sysrq: Show Blocked State
[ 3836.614921] task:binder:306_2    state:D stack:    0 pid:  329 ppid:     1 flags:0x04000009
[ 3836.614925] Call trace:
[ 3836.614932] __switch_to+0x118/0x148
[ 3836.614936] __schedule+0x538/0x7a4
[ 3836.614938] schedule+0x9c/0xe0
[ 3836.614940] schedule_timeout+0x8c/0xf4
[ 3836.614942] io_schedule_timeout+0x48/0x6c
[ 3836.614944] wait_for_common_io+0x7c/0x100
[ 3836.614945] wait_for_completion_io_timeout+0x10/0x1c
[ 3836.614949] submit_bio_wait+0x70/0xb4
[ 3836.614952] blkdev_issue_discard+0x88/0xd8
[ 3836.614954] blk_ioctl_discard+0x100/0x108
[ 3836.614955] blkdev_common_ioctl+0x388/0x664
[ 3836.614957] blkdev_ioctl+0x16c/0x20c
[ 3836.614959] block_ioctl+0x34/0x44
[ 3836.614962] __arm64_sys_ioctl+0x90/0xc8
[ 3836.614964] el0_svc_common+0xac/0x1ac
[ 3836.614965] do_el0_svc+0x1c/0x28
[ 3836.614968] el0_svc+0x10/0x1c
[ 3836.614970] el0_sync_handler+0x68/0xac
[ 3836.614972] el0_sync+0x160/0x180
```

<!-- en PDF p.92 -->

nvme nvme0とは別に:I/O 736 QID 2のタイムアウト、上図のプリントもトリガーされている場合は、中絶。 この時点で、それは、フルディスクフォーマットまたは同期バッチ削除と異常前に、特に大容量NVMeが十分に行われるかどうかを分析する必要があります。 解決策は次のとおりです。

<!-- en PDF p.92 -->

```text
(1) Set the CONFIG_DEFAULT_HUNG_TASK_TIMEOUT to a slightly larger number of seconds, for example, 120, to avoid the block-mq blockage detection
(2) Adjust the software timeout times for the admin queue and io queue in the NVMe protocol stack
--- a/drivers/nvme/host/core.c
+++ b/drivers/nvme/host/core.c
@@ -41,12 +41,12 @@ struct nvme_ns_info {
        bool is_removed;
 };

-unsigned int admin_timeout = 60;
+unsigned int admin_timeout = 120;
 module_param(admin_timeout, uint, 0644);
 MODULE_PARM_DESC(admin_timeout, "timeout in seconds for admin commands");
 EXPORT_SYMBOL_GPL(admin_timeout);

-unsigned int nvme_io_timeout = 30;
+unsigned int nvme_io_timeout = 120;
 module_param_named(io_timeout, nvme_io_timeout, uint, 0644);
```

<!-- en PDF p.92 -->

以下のログに類似した場合には、NVMe デバイスで異常を示す。root が特定され、解決できない場合は、リセット手順を試みることができます。

<!-- en PDF p.92 -->

```text
nvme nvme0: I/O 528 QID 10 timeout, reset controller
nvme nvme0: controller is down; will reset: CSTS=0xffffffff, PCI_STATUS=0x10
--- a/drivers/nvme/host/pci.c
+++ b/drivers/nvme/host/pci.c
@@ -11,6 +11,9 @@
 #include <linux/blk-mq.h>
 #include <linux/blk-mq-pci.h>
 #include <linux/blk-integrity.h>
+#ifdef CONFIG_ARCH_ROCKCHIP
+#include <linux/aspm_ext.h>
+#endif
 #include <linux/dmi.h>
 #include <linux/init.h>
 #include <linux/interrupt.h>
@@ -132,6 +135,7 @@ struct nvme_dev {
        void __iomem *bar;
        unsigned long bar_mapped_size;
        struct work_struct remove_work;
+       struct pci_saved_state *state;
        struct mutex shutdown_lock;
        bool subsystem;
        u64 cmb_size;
@@ -1324,6 +1328,21 @@ static void nvme_warn_reset(struct nvme_dev *dev, u32 csts)
                 "Try \"nvme_core.default_ps_max_latency_us=0 pcie_aspm=off pcie_port_pm=off\" and report a bug\n");
 }
+
+static struct pci_dev *nvme_get_rc(struct pci_dev *pdev)
+{
+       struct pci_dev *rc;
+
+       /* Walk bus to get root port */
+       rc = pdev;
+       while (rc->bus->parent) {
+               rc = rc->bus->self;
+               if (!rc)
+                       break;
+       }
+
+       return rc;
+}
+
 static enum blk_eh_timer_return nvme_timeout(struct request *req)
 {
        struct nvme_iod *iod = blk_mq_rq_to_pdu(req);
@@ -1344,6 +1363,9 @@ static enum blk_eh_timer_return nvme_timeout(struct request *req)
         * Reset immediately if the controller is failed
         */
        if (nvme_should_reset(dev, csts)) {
+               rockchip_dw_pcie_pm_ctrl_for_user(nvme_get_rc(to_pci_dev(dev->dev)),
+                                                 ROCKCHIP_PCIE_PM_CTRL_RESET);
+               pci_restore_state(to_pci_dev(dev->dev));
                nvme_warn_reset(dev, csts);
                nvme_dev_disable(dev, false);
                nvme_reset_ctrl(&dev->ctrl);
@@ -1839,9 +1861,18 @@ static int nvme_pci_configure_admin_queue(struct nvme_dev *dev)
        lo_hi_writeq(nvmeq->sq_dma_addr, dev->bar + NVME_REG_ASQ);
        lo_hi_writeq(nvmeq->cq_dma_addr, dev->bar + NVME_REG_ACQ);

+       pci_save_state(to_pci_dev(dev->dev));
+
        result = nvme_enable_ctrl(&dev->ctrl);
-       if (result)
-               return result;
+       if (result) {
+               rockchip_dw_pcie_pm_ctrl_for_user(nvme_get_rc(to_pci_dev(dev->dev)),
+                                                 ROCKCHIP_PCIE_PM_CTRL_RESET);
+               pci_restore_state(to_pci_dev(dev->dev));
+               /* Try again */
+               result = nvme_enable_ctrl(&dev->ctrl);
+               if (result)
+                       return result;
+       }

        nvmeq->cq_vector = 0;
        nvme_init_queue(nvmeq, 0);
@@ -3135,10 +3166,12 @@ static unsigned long check_vendor_combination_bug(struct pci_dev *pdev)
 static void nvme_async_probe(void *data, async_cookie_t cookie)
 {
        struct nvme_dev *dev = data;
+       struct pci_dev *pdev = to_pci_dev(dev->dev);

        flush_work(&dev->ctrl.reset_work);
        flush_work(&dev->ctrl.scan_work);
        nvme_put_ctrl(&dev->ctrl);
+       dev->state = pci_store_saved_state(pdev);
 }
```

<!-- en PDF p.94 -->

## 日 時 エクステンション {#14-appendix}

<!-- en PDF p.94 -->

### 14.1 LTSSMの州機械 {#141-ltssm-state-machine}

<!-- en PDF p.94 -->

| 状態記述子 | ステートコード(6'h) | 備考 |
| --- | --- | --- |
| S_DETECT_QUIET | 0x00 | 周辺機器のRX終了抵抗は検出されず、正常に動作しない |
| S_DETECT_ACTIVE | 0x01 | - |
| S_POLL_ACTIVE | 0x02 | - |
| S_POLL_COMPLIANCE | 0x03 | コンプライアンステストモード。 シグナル異常による非テストモードでの入力を誤って行います |
| S_POLL_CONFIG | 0x04 | - |
| S_PRE_DETECT_QUIET | 0x05 | - |
| S_DETECT_WAIT | 0x06 | - |

<!-- en PDF p.95 -->

| 状態記述子 | ステートコード(6'h) | 備考 |
| --- | --- | --- |
| S_CFG_LINKWD_START | 0x07 | - |
| S_CFG_LINKWD_ACEPT | 0x08 | レーンシーケンス検出プロセス |
| S_CFG_LANENUM_WAIT | 0x09 | - |
| S_CFG_LANENUM_ACEPT | 0x0a | - |
| S_CFG_COMPLETE | 0x0b | 物理的な層の検出の完全な |
| S_CFG_IDLE | 0x0c | - |
| S_RCVRY_LOCK | 0x0d | 率の切換えプロセス |
| S_RCVRY_SPEED | 0x0e | - |
| S_RCVRY_RCVRCFG | 0x0f | - |
| S_RCVRY_IDLE | 0x10 | - |
| S_RCVRY_EQ0 | 0x20 | - |
| S_RCVRY_EQ1 | 0x21 | - |
| S_RCVRY_EQ2 | 0x22 | - |
| S_RCVRY_EQ3 | 0x23 | - |
| S_L0 | 0x11 | リンクの正常な操作の状態L0 |
| S_L0S | 0x12 | - |
| S_L123_SEND_EIDLE | 0x13 | - |
| S_L1_IDLE | 0x14 | - |
| S_L2_IDLE | 0x15 | - |
| S_L2_WAKE | 0x16 | - |
| S_DISABLED_ENTRY | 0x17 | - |
| S_DISABLED_IDLE | 0x18 | - |
| S_DISABLED | 0x19 | - |
| S_LPBK_ENTRY | 0x1a | - |
| S_LPBK_ACTIVE | 0x1b | ループバックテストモード、一般にテスト環境で入力 |
| S_LPBK_EXIT | 0x1c | - |
| S_LPBK_EXIT_TIMEOUT | 0x1d | - |

<!-- en PDF p.96 -->

| 状態記述子 | ステートコード(6'h) | 備考 |
| --- | --- | --- |
| S_HOT_RESET_ENTRY | 0x1e | 周辺は熱リセットプロセスを開始 |
| S_HOT_RESET | 0x1f | - |

<!-- en PDF p.97 -->

### 14.2 デバッグ情報分析表 {#142-debugfs-exported-information-analysis-table}

<!-- en PDF p.97 -->

| イベントシンボル | 意味 |
| --- | --- |
| EBUF オーバーフロー | - |
| EBUF アンダーラン | - |
| エラーをデコードする | パケットの解読エラー、信号異常 |
| 異常エラーの実行 | 極性エラー、0秒〜1秒の比で8bit/10bitエンコーディング、Gen2シグナル異常値の不均衡 |
| SKP OS のパーティーエラー | SKPシーケンスパーリティエラー、Gen3シグナル異常 |
| SYNC ヘッダーエラー | 非同期パケットヘッダーエラー、信号問題 |
| CTL SKP OS のパーソナリティエラー | SKPシーケンスパーリティエラー、Gen3シグナル異常制御 |
| EI Infer の検出 | 信号の交差話の検出 |
| 受信機の間違い | 受信機の端の間違い |
| Rx 回復要求 | RX信号は、周辺機器からのリクエストを受信し、信号補正のための回復状態に入る |
| N_FTSのタイムアウト | 周辺機器のn_ftsは標準を満たしていないため、L0sはL0異常に戻り、回復状態に入ります |
| エラーをフラム | フレーム形式 解読エラー、信号異常 |
| エラーを取り除きます | 障害物エラー、信号異常 |
| マネージドTLP | 誤ったTLPパケットを受信する |
| LCRC の間違い | 信号異常CRCをリンクして下さい |
| ダイバーシティ | DLLP パケットを誤って、異常に信号を信号 |
| 再生数 ロールオーバー | 多岐に渡る再送信パケット、リプレイバッファオーバーフロー |
| タイムアウトを再生 | エラーパケット再送信タイムアウト |
| Rx ナック DLLP | ダウンストリームからDLLPを受信し、アクセスを拒否する |
| テックス・ナック DLLP | ダウンストリーム送信されたDLLPは拒否されます |
| エントリー TLP | 再送信されたTLPのパケット数、エラー率を表示できます |
| FCタイムアウト | フロー制御更新タイムアウト |
| 毒 TLP | 誤ったTLPタイプを報告する、おそらくリンク理由やRAMのビットフリップによる |

<!-- en PDF p.98 -->

| イベントシンボル | 意味 |
| --- | --- |
| ECRC エラー | 端CRC、信号異常 |
| サポートされていないリクエスト | サポートされていないリクエストタイプのTLPパケットを受信し、周辺機器へのアクセスが拒否されます。 |
| 完全アブソート | デバイスはRCからのリクエストを受信しますが、内部エラーが発生し、アクセス要求の終了を要求します。 |
| 完了タイムアウト | 周辺関連リソースの読み込み、TLP のタイムアウト |
| 共通のでき事信号の状態 | 現在のコントローラーの PM モードを読み込む |

<!-- en PDF p.99 -->

### 14.3 エラーインジェクション比較表 {#143-error-injection-configuration-comparison-table}

<!-- en PDF p.99 -->

| 団体番号 einj_number | グループ概要 | エラータイプ error_type | エラーの意味 |
| --- | --- | --- | --- |
| 0 | CRC エラー | 0x0 | TLP LCRC エラーパケット |
| 0 | CRC エラー | 0x1 | ACK/NAK DLLP エラーパケットの 16b CRC |
| 0 | CRC エラー | 0x2 | 16b アップデートのCRC-FC DLLPエラーパケット |
| 0 | CRC エラー | 0x3 | TLP ECRCエラーパケット |
| 0 | CRC エラー | 0x4 | TLP FCRCの間違いのパケット(128b/130bitの符号化) |
| 0 | CRC エラー | 0x5 | TXの極性間違いTSOS (128b/130bitの符号化) |
| 0 | CRC エラー | 0x6 | TXの極性間違いSKPOS (128b/130bitの符号化) |
| 0 | CRC エラー | 0x8 | RX LCRCの間違いのパケット |
| 0 | CRC エラー | 0xb | RX ECRCエラーパケット |
| 1 | パケットシーケンスエラー | 0x0 | TLP SEQ# エラー |
| 1 | パケットシーケンスエラー | 0x1 | DLLP SEQ# エラー ACK_NAK_DLLP |
| 2 | DLLP エラー | 0x0 | DLLP ACK/NAK Packet[1]のブロック伝送 |
| 2 | DLLP エラー | 0x1 | アップデートFC DLLPパケットのブロック伝送[1] |
| 2 | DLLP エラー | 0x2 | 常にNAK DLLP Packet[1] を送信します。 |
| 3 | シンボルエラー | 0x0 | 変換同期ヘッダー (128bit/130bitエンコーディング) |
| 3 | シンボルエラー | 0x1 | TS1 注文セットエラー |
| 3 | シンボルエラー | 0x2 | TS2 注文セットエラー |
| 3 | シンボルエラー | 0x3 | FTS 注文設定エラー |
| 3 | シンボルエラー | 0x4 | E-idle 注文設定エラー |

<!-- en PDF p.100 -->

| 団体番号 einj_number | グループ概要 | エラータイプ error_type | エラーの意味 |
| --- | --- | --- | --- |
| 3 | シンボルエラー | 0x5 | END/EDB シンボルエラー |
| 3 | シンボルエラー | 0x6 | STP/SDP シンボルエラー |
| 3 | シンボルエラー | 0x7 | SKP 注文セットエラー |
| 4 | フロー制御FCエラー | 0x0 | 投稿 TLP ヘッダークレジット |
| 4 | フロー制御FCエラー | 0x1 | 未投稿のTLPヘッダークレジット |
| 4 | フロー制御FCエラー | 0x2 | TLP ヘッダー クレジット |
| 4 | フロー制御FCエラー | 0x4 | 投稿 TLPデータクレジット |
| 4 | フロー制御FCエラー | 0x5 | 非投稿されたTLPデータクレジット |
| 4 | フロー制御FCエラー | 0x6 | TLPデータクレジットの完了 |
| 5 | 特別なTLPの間違い | 0x0 | 複雑なTLPパケットを生成するためにNAK DLLPとしてACK DLLPを扱います |
| 5 | 特別なTLPの間違い | 0x1 | 無効なTLPのパケット、元のパケットをリトリートプロセスに送信 |
| 6 | パケットヘッダーのチェックエラー | 0x0 | TLP ヘッダーエラーを生成する |
| 6 | パケットヘッダーのチェックエラー | 0x1 | TLPプレフィックスの4つの単語の最初のセットでエラーを生成 |
| 6 | パケットヘッダーのチェックエラー | 0x2 | TLPプレフィックスのDwordsの第2セットのエラー |

<!-- en PDF p.100 -->

[1] ゼロにカウントして停止しない、手動コマンドは停止する必要がございます。

<!-- en PDF p.101 -->

### 14.4 PCIe TX の空想プリセット値テーブル {#144-pcie-tx-emphasis-preset-value-table}

<!-- en PDF p.101 -->

| プリセット番号 | プレシュート(dB) | 脱空症(dB) |
| --- | --- | --- |
| P0 | 0 | -6.0 ± 1.5 dB |
| P1 | 0 | -3.5 ± 1 dB |
| P2 | 0 | -4.4 ± 1.5 dB |
| P3 | 0 | -2.5 ± 1 dB |
| P4 | 0 | 0 |
| P5 | 1.9 ± 1 dB | 0 |
| P6 | 2.5 ± 1 dB | 0 |
| P7 | 3.5 ± 1 dB | -6.0 ± 1.5 dB |
| P8 | 3.5 ± 1 dB | -3.5 ± 1 dB |
| P9 | 3.5 ± 1 dB | 0 |
| P10 | 0 | x |

<!-- en PDF p.101 -->

### 14.5 開発資源取得アドレス {#145-development-resource-acquisition-address}

<!-- en PDF p.101 -->

Redmineの許可を得た後、https://redmine.rock-chips.com/documents/107に直接アクセスして、前述のさまざまな材料を入手することができます。

<!-- en PDF p.101 -->

### 14.6 PCIeアドレススペース構成の詳細な説明 {#146-detailed-explanation-of-pcie-address-space-configuration}

<!-- en PDF p.101 -->

DTSのPCIeアドレス空間の詳細な構成については、以下のリンクを参照してください。 解釈または変更:https://elinux.org/Device_Tree_Usage#PCI_Host_Bridge

<!-- en PDF p.101 -->

### 14.7 M.2インターフェイス ハードウェア {#147-m2-interface-hardware}

<!-- en PDF p.101 -->

キーB + Mの金指はキーBまたはキーMのアダプター板のスロットを利用でき、キーA + Eの金の指はキーAかキーEのアダプター板のスロットを利用することができます。他のタイプの金指板のために、インターフェイスに従って対応するモデル アダプター板スロットを厳しく選んで下さい。

<!-- en PDF p.102 -->

![原文英数字 — 102](/docs/rockchip-pcie/assets/en-p102-figure-01.webp)

*オリジナル英語図 — 102*

<!-- en PDF p.102 -->

### 14.8 ボードレベルの構成可能なタイミング {#148-board-level-configurable-timing}

<!-- en PDF p.102 -->

![原文英数字 — 102](/docs/rockchip-pcie/assets/en-p102-figure-02.webp)

*オリジナル英語図 — 102*

<!-- en PDF p.103 -->

| 調節可能な時間 | アイコン | DTS プロパティ | 説明(Linuxカーネルフェーズ) |
| --- | --- | --- | --- |
| パワー安定 | t1 | スタートアップ・ディレイ・ユー | このプロパティは、PCIe ノードの vpcie3v3-supply で参照される電力ノードで構成されます。 |
| テフパール | t2 | ロックチップ、パースト・インアクティブ・ミリ | このプロパティは、PCIe ノードで構成されます。設定されていない場合は、デフォルトでは 200ms に設定され、起動時に効果が出るようになります。 |
| テフパール | t2 | ロックチップ、s2r-perst-inactive-ms | このプロパティは、PCIe ノードで構成されます。設定されていない場合、ロックチップ、perst-inactive-ms と同じ値にデフォルトで、ハイバネーションから再開したときに効果が生じる。 |
| 電気ひしゃくから | t3 | ロックチップ、待ち合わせ用リンク | このプロパティは、PCIe ノードで設定されます。 設定されていない場合は、デフォルトでは 1ms に、リンクが毎回開始されるのを待ちます。 |

<!-- en PDF p.103 -->

### 14.9 RK3568 PCIe30PHY SRNSパッチ {#149-rk3568-pcie30phy-srns-patch}

<!-- en PDF p.103 -->

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c b/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c
index 2392bcb..fa3244e 100644
--- a/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c
+++ b/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c
@@ -19,12 +19,15 @@
 #include <dt-bindings/phy/phy.h>

 #define GRF_PCIE30PHY_CON4 0x10
+#define GRF_PCIE30PHY_CON5 0x14
 #define GRF_PCIE30PHY_CON6 0x18

@@ -97,6 +100,17 @@
                 (0x1 << 15) | (0x1 << 31));
    }

+
+   /* rx0_cmn_refclk_mode disabled */
+   regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON5, (0x0) | (0x1 << 25));
+   /* rx1_cmn_refclk_mode disabled */
+   regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON6, (0x0) | (0x1 << 25));
+
    regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON4,
             (0x0 << 14) | (0x1 << (14 + 16))); //sdram_ld_done
    regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON4,
```

{% endraw %}
