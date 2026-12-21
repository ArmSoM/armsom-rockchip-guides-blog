---
title: 完全なRockchipRK808 PMICガイド:ピン、シーケンシング、DTS、パワーおよびデバッギング
description: 完全なRockchipRK808 PMICガイド:ピン、シーケンシング、DTS、パワーとデバッギング - V1.0.1
excerpt: 完全なRockchipRK808 PMICガイド:ピン、シーケンシング、DTS、パワーとデバッギング - V1.0.1
translation_key: 120-rockchip-rk808-pmic
slug: 120-rockchip-rk808-pmic
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK808
- PMIC
- DTS
- 規制当局
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipRK808 PMICガイド:ピン、シーケンシング、DTS、パワーおよびデバッギング

中国のソースV1.0.1、カーネルスコープ3.10 / 4.4 / 4.19。 技術的なプレファスは、RK808サブモジュールの概念、関数、DTS構成とトラブルシューティングを紹介します。 完全な技術的な体が保持されます。 英語PDFは使用できません。 すべての4つの言語は中国語PDFオリジナル図を使用しています。 すでに英語ラベルをベアリングしています。 プラットフォーム参照:実際のArmSoM PMIC、SoC、パワーツリー、ピン、SDK/BSP、およびすべての腕は、腕テストを行いませんでした。 腕は、すべてのハードウェアをサポートしていません。

> 電圧、ピンモード、書き込みを登録すると、電源オフや損傷ハードウェアが使用できます。これらは、実行されていないソース例です。 ソース`0.737.5`、電圧/シーケンステーブル、`regulator-ramp-delay` 12500対例6001の違い、およびクレームされた4つの関数対実際のリストカウントは、補正を推測することなく保持されます。 ピンテーブルのデフォルトアクティブハイIDT対アクティブロープロセ、VCC10行VCC11供給、OSC32KOUTタイプIとデータシートに対する不完全なVCCA説明を確認します。 ソースのLDO7シーケンス値1.8 / OFFオムツV。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . 基本情報 {#1-basics}

### 1.1 概要 {#11-overview}

RK808は高性能のPMIC統合4の高現在のDCDCDCs、8 LDOsの2 SWITCH出力、1 RTCおよび調節可能なパワーアップシーケンシングです。システム パワーレールはDCDCとLDOタイプに一般に分けられます。彼らの一般的な特性は続きます;詳細についてはさらなる参照を相談して下さい。

1. DCDC: 大きい入出力電圧相違で有効、しかし比較的高いさざ波および費用を使って; 従って大きい電圧低下および高現在の負荷のために使用される。 2 つの共通モードはよいさざ波/transient 応答のが、効率を下げる、および PFM のより高い効率のがより弱い負荷機能の PWM です。

2. LDO: 大きい入出力電圧相違の低い効率、しかし安価。システムを最大限に活用して下さい転換の効率を改善するために: 1.1V LDO の出力のために、その入力は VCCIO_3.3V DCDC によって供給することができます。回路が許可するところ、LDO の入力を DCDC の出力に、考慮にパワーアップのシーケンスを取るために接続して下さい。

### 1.2 関数 {#12-functions}

ユーザの視点から、RK808 関数は 4 つの部分として記述されます:

1. 規制:個々のDCDCDCおよびLDOの供給の状態を制御します。

2. rtc: 時計保管、タイミングおよび関連機能を提供します。

3. clk: 32.768KHZクロック出力; 一つは、常にオンで制御できません。一方、ソフトウェア制御です。

### 1.3 ピン機能 {#13-pin-functions}

![中国語PDFオリジナル・p5](/docs/rockchip-rk808-pmic/assets/cn-p005-figure-01.webp)

*中国語PDFオリジナル・p5*

下記の説明でSLEEPとINTピンに特に注意を払ってください。

![中国語PDFオリジナル・p6](/docs/rockchip-rk808-pmic/assets/cn-p006-figure-01.webp)

*中国語PDFオリジナル・p6*

![中国語PDFオリジナル・p7](/docs/rockchip-rk808-pmic/assets/cn-p007-figure-01.webp)

*中国語PDFオリジナル・p7*

![中国語PDFオリジナル・p8](/docs/rockchip-rk808-pmic/assets/cn-p008-figure-01.webp)

*中国語PDFオリジナル・p8*

![中国語PDFオリジナル・p9](/docs/rockchip-rk808-pmic/assets/cn-p009-figure-01.webp)

*中国語PDFオリジナル・p9*

上記元のテーブルの編集可能転写。

| ピン番号。 | 名前 | アクセサリー | 機能ブロック | タイプ | I/O | 説明 | PU/PD |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 9 | VCCRTC | VCCRTC/AGND | RTC | パワー | O | RTCの電源 | NO |
| 65 | OSC32KIN | VCCRTC/DGND | RTC | アナログ | I | 32KHz水晶発振器の入力 | NO |
| 66 | OSC32KOUT | VCCRTC/DGND | RTC | アナログ | I | 32KHz水晶発振器出力 | NO |
| 68 | CLK32KOUT1 | VCCRTC/DGND | RTC | デジタル | O | 32KHzクロック出力1、オープンドレイン、常にオン | NO |
| 67 | CLK32KOUT2 | VCCRTC/DGND | RTC | デジタル | O | 32KHzクロック出力2、オープンドレイン | PD |
| 37 | VREF | VCCA/REFGND | REFERENCE | アナログ | O | バンドギャップの電圧 | PD |
| 64 | VREFGND | REFGND | REFERENCE | アナログ | ガンド | 参照の地面 | NO |
| 36 | VCCA | VCCA/GNDA | アナログ力 | パワー | I | 電源(ソース不完全な) | NO |
| 6 | VPPOTP | VPPOTP/GNDA | アナログ力 | パワー | I | OTPの電源 | NO |
| 45 | VCC1 | VCC1/GND1 | BUCK1 | パワー | I/O | BUCK1 DC-DCの電源 | NO |
| 44 | VCC1 | VCC1/GND1 | BUCK1 | パワー | I/O | BUCK1 DC-DCの電源 | NO |
| 43 | SW1 | VCC1/GND1 | BUCK1 | パワー | I/O | BUCK1 DC-DCスイッチ出力 | PD |
| 42 | SW1 | VCC1/GND1 | BUCK1 | パワー | I/O | BUCK1 DC-DCスイッチ出力 | PD |
| 41 | GND1 | VCC1/GND1 | BUCK1 | パワー | ガンド | グラウンド | NO |
| 40 | GND1 | VCC1/GND1 | BUCK1 | パワー | ガンド | グラウンド | NO |
| 39 | VFB1 | VCC1/REFGND | BUCK1 | アナログ | I | BUCK1 DC-DCスイッチの出力フィードバック電圧 | PD |
| 23 | VCC2 | VCC2/GND2 | BUCK2 | パワー | I | BUCK2 DC-DCの電源 | NO |
| 24 | VCC2 | VCC2/GND2 | BUCK2 | パワー | I | BUCK2 DC-DCの電源 | NO |
| 25 | SW2 | VCC2/GND2 | BUCK2 | パワー | I/O | BUCK2 DC-DCスイッチ出力 | PD |
| 26 | SW2 | VCC2/GND2 | BUCK2 | パワー | I/O | BUCK2 DC-DCスイッチ出力 | PD |
| 27 | GND2 | VCC2/GND2 | BUCK2 | パワー | ガンド | グラウンド | NO |
| 28 | GND2 | VCC2/GND2 | BUCK2 | パワー | ガンド | グラウンド | NO |
| 29 | VFB2 | VCC2/REFGND | BUCK2 | アナログ | I | BUCK2 DC-DCスイッチの出力フィードバック電圧 | PD |
| 59 | VCC3 | VCC3/GND3 | BUCK3 | パワー | I | BUCK3 DC-DCの電源 | NO |
| 58 | SW3 | VCC3/GND3 | BUCK3 | パワー | I/O | BUCK3 DC-DCスイッチ出力 | PD |
| 57 | GND3 | VCC3/GND3 | BUCK3 | パワー | ガンド | グラウンド | NO |
| 56 | VFB3 | VCC3/REFGND | BUCK3 | アナログ | I | BUCK3 DC-DCスイッチの出力フィードバック電圧 | PD |
| 60 | VCC4 | VCC4/GND4 | BUCK4 | パワー | I | BUCK4 DC-DCの電源 | NO |
| 61 | SW4 | VCC4/GND4 | BUCK4 | パワー | I/O | BUCK4 DC-DCスイッチ出力 | PD |
| 62 | GND4 | VCC4/GND4 | BUCK4 | パワー | ガンド | グラウンド | NO |
| 63 | VFB4 | VCC4/REFGND | BUCK4 | アナログ | I | BUCK4 DC-DCスイッチの出力フィードバック電圧 | PD |
| 47 | NC |  |  |  |  |  |  |
| 46 | GND5 | VCCA/GND5 | LDO1–8, SWITCH1,2 | パワー | ガンド | グラウンド | NO |
| 48 | NC |  |  |  |  |  |  |
| 32 | VCC6 | VCC6/AGND | LDO1–8, SWITCH1,2 | パワー | I | LDO1、LDO2の電源 | NO |
| 4 | VCC7 | VCC7/AGND | LDO1–8, SWITCH1,2 | パワー | I | LDO3、LDO7の電源 | NO |
| 8 | VCC8 | VCC8/AGND | LDO1–8, SWITCH1,2 | パワー | I | SWITCH1の電源 | NO |
| 13 | VCC9 | VCC9/AGND | LDO1–8, SWITCH1,2 | パワー | I | LDO4、LDO5の電源 | NO |
| 1 | VCC10 | VCC11/AGND | LDO1–8, SWITCH1,2 | パワー | I | LDO6の電源 | NO |
| 16 | VCC11 | VCC11/AGND | LDO1–8, SWITCH1,2 | パワー | I | LDO8の電源 | NO |
| 10 | VCC12 | VCC12/AGND | LDO1–8, SWITCH1,2 | パワー | I | SWITCH2の電源 | NO |
| 31 | VLDO1 | VCC7/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO1の調整器出力 | PD |
| 33 | VLDO2 | VCC7/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO2の調整器出力 | PD |
| 3 | VLDO3 | VCC8/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO3の調整器出力 | PD |
| 12 | VLDO4 | VCC9/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO4の調整器出力 | PD |
| 14 | VLDO5 | VCC10/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO5の調整器出力 | PD |
| 2 | VLDO6 | VCC9/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO6の調整器出力 | PD |
| 5 | VLDO7 | VCC11/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO7の調整器出力 | PD |
| 15 | VLDO8 | VCC11/AGND | LDO1–8, SWITCH1,2 | パワー | O | LDO8の調整器出力 | PD |
| 7 | VSWOUT1 | VCC8/AGND | LDO1–8, SWITCH1,2 | パワー | O | SWITCH1出力 | PD |
| 11 | VSWOUT2 | VCC12/AGND | LDO1–8, SWITCH1,2 | パワー | O | SWITCH2出力 | PD |
| 30 | AGND | パワーパッド | アナログの地面 | パワー | ガンド | アナログの地面 | NO |
| 35 | VLDOA | パワーパッド | LDOA | パワー | I/O | 内部アナログ回路の供給 | NO |
| 38 | DGND | パワーパッド | デジタル地上 | パワー | ガンド | デジタル地上 | NO |
| 17 | VDDIO | VDDIO/DGND | IO | パワー | I/O | デジタルI/Oの供給 | NO |
| 50 | SLEEP | VDDIO/DGND | IO | デジタル | I | アクティブ/スリープトランジション制御信号 | NO |
| 20 | NRESPWRON | VDDIO/DGND | IO | デジタル | I/O | AP/外部デジタルコアのリセット(RTCを除く) | パワーオフ状態のPD |
| 49 | INT | VDDIO/DGND | IO | デジタル | O | 中断された旗;I2Cによってプログラム可能な極性は、デフォルトで活動的な高い | プログラマブル PU/PD |
| 51 | PWRON | VCCRTC/DGND | IO | デジタル | I | 外部スイッチオン制御(ONボタン) | NO |
| 18 | SDA | VDDIO/DGND | IO | デジタル | I/O | I2Cデータ信号 | NO |
| 19 | SCL | VDDIO/DGND | IO | デジタル | I/O | I2Cクロック信号 | NO |
| 52 | BOOT0 | VCCRTC/DGND | IO | デジタル | I | パワーアップシーケンス選択 | NO |
| 53 | BOOT1 | VCCRTC/DGND | IO | デジタル | I | パワーアップシーケンス選択 | NO |
| 55 | EXT_EN | VCCRTC/DGND | IO | デジタル | O | 出力は、2つの電池細胞の塗布の外的なBUCKを可能にします | PD |
| 22 | DVS1 | VDDIO/DGND | IO | デジタル | I | BUCK1 DVS/normal-voltage 移行; I2Cプログラム可能な極性、デフォルト活性高 | NO |
| 21 | DVS2 | VDDIO/DGND | IO | デジタル | I | BUCK2 DVS/normal-voltage 移行; I2Cプログラム可能な極性、デフォルト活性高 | NO |
| 54 | DVSOK | VDDIO/DGND | IO | デジタル | O | BUCK1/BUCK2の力よい旗は動的電圧設定の後で置きます | PD |
| 34 | VDC | VDC/AGND | IO | デジタル | I | アダプター電圧検出入力 | NO |

### 1.4 重要な概念 {#14-important-concepts}

I2Cアドレス: 7ビット スレーブアドレス `0x1b`. PMIC は 3 つのオペレーティング モードがあります。

1. PMICの正常なモード:正常なシステム操作の間にPMICは正常なモードであり、pmic_sleepは低いです。

2. PMICスリープモード:PMICは、システムが中断したときに独自の消費量を減らすために眠りに入ります。 通常、一部の出力が減少または無効化され、製品のために構成可能です。 スタンバイ中にpmic_sleepを上げて睡眠に入ります。 SoCが覚醒すると、pmic_sleepは低速でPMIC出口が眠ります。

3. PMIC の操業停止モード: システム操業停止の間に、PMIC はシステム全体を出力します。 AP は I2C を締めるのための pmic_sleep を構成し、そして操業停止を書き入れるために pmic_sleep を上げます。

pmic_sleep ピン:

通常は、PMICを通常のモードで保つ、通常は低く、それを眠りまたは操業停止に引き起こすことを上げます。

**pmic_int:** 通常、高; 割込みは低速に駆動し、割込みが処理されるまで低くなります。

**pmic_pwron:** このピンにハードウェア電源キーを接続して下さい;ドライバーはそれによって出版物/解放を検出します。

** DCDC モード:** PWM (力PWM) および PFM の横に、自動は PWM と PFM の間で動的に転換します。 PMIC は PWM および AUTO PWM/PFM を支えます。 AUTO はより高い効率が、より悪いさざ波/transient 応答を備えています。 安定性のために、操作の間に PWM を使用して中断される間 AUTO PWM/PFM に転換して下さい。

**DCDC3の電圧:**この特別な柵はレジスタによって電圧を変えることができません;外的なディバイダーの抵抗器はそれを設定します。電圧を変えるために外的なハードウェアを変えて下さい。Rockchipの設計は一般にVCC_DDRのためにそれを使用します。

** DCDC および LDO の電圧調節の範囲:**

1. 連続的なDCDCDC電圧範囲:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.45 |
| 1.8 ~ 3.3 | 100 | 1.8、1.9、2.0、2.2....、3.3 |

2. 連続的な LDO の電圧:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.8 ~ 3.4 | 100 | 0.8、0.9、1.0、1.1、1.2、 ...... 3.4 |

### 1.5 電源オン条件とシーケンス {#15-power-on-conditions-and-sequence}

1. 電源オン条件: PMIC の次の力のいずれか:

- 低いから高いへのENの転移。
- ENは高く、RTC警報割込みは起こります。
- ENは高く、PWRONのキーを押します。

2. 電源シーケンシング: SoCプラットフォームは異なるレールシーケンスを要求できます。 現在のシーケンスは以下に示されています。 特定のデータシートの最新の適用データシートを参照してください。

![中国語PDFオリジナル・p11](/docs/rockchip-rk808-pmic/assets/cn-p011-figure-01.webp)

*中国語PDFオリジナル・p11*


元のイメージから区切るシーケンステーブル。ブランク、X、OTP、ON/OFFは保持されます。

| レール | 00 シーケンス | 00 デフォルトの電圧 | 01 シーケンス | 01 デフォルトの電圧 | 10 シーケンス | 10 デフォルトの電圧 | 11 シーケンス | 11 デフォルトの電圧 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BUCK1 | 4 | 1.1V/ON | 4 | 1.2V/ON | 4 | 1.0V/ON | OTP | OTP |
| BUCK2 | 5 | 1.1V/ON | 5 | 1.2V/ON | 4 | 1.0V/ON | OTP | OTP |
| BUCK3 | 2 | 1.2V/ON | 2 | 1.2V/ON | 3 | 1.2V/ON | OTP | OTP |
| BUCK4 | 1 | 3.0V/ON | 1 | 3.0V/ON | 1 | 3.0V/ON | OTP | OTP |
| LDO1 |  | 3.3V/OFF |  | 3.3V/OFF | 1 | 3.3V/ON | OTP | OTP |
| LDO2 |  | 3.3V/OFF | 2 | 3.3V/ON |  | 3.3V/OFF | OTP | OTP |
| LDO3 | 3 | 1.1V/ON | 3 | 1.2V/ON | 2 | 1.0V/ON | OTP | OTP |
| LDO4 | 3 | 2.5V/ON |  | 2.5V/OFF | 2 | 1.8V/ON | OTP | OTP |
| LDO5 |  | 2.8V/OFF |  | 2.8V/OFF |  | 2.8V/OFF | OTP | OTP |
| LDO6 |  | 1.2V/OFF |  | 1.2V/OFF |  | 1.2V/OFF | OTP | OTP |
| LDO7 |  | 1.8/OFF(オプション) |  | 1.8V/OFF |  | 1.8V/OFF | OTP | OTP |
| LDO8 |  | 3.3V/OFF |  | 1.8V/OFF |  | 3.3V/OFF | OTP | OTP |
| SWITCH1 | 1 | 3.0V/ON | 1 | 3.0V/ON | 5 | 3.0V/ON | OTP | OTP |
| SWITCH2 |  | 3.0V/OFF |  | 3.0V/OFF |  | 3.0V/OFF | OTP | OTP |

## 2. . 設定 {#2-configuration}

### 2.1 ドライバーとメニュー設定 {#21-drivers-and-menuconfig}

#### 2.1.1 3.10 kernelConfiguration {#211-310-kernelconfiguration}

RK808のドライバーファイル:

```text
drivers/mfd/rk808.c
drivers/mfd/rk808-irq.c
drivers/rtc/rtc-rk808.c
```

参照 RK808 DTS ファイル:

```text
arch/arm/boot/dts/rk808.dtsi
arch/arm/boot/dts/rk3288-evb-android-rk808-edp.dts
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
```

#### 2.1.2 4.4 kernelConfiguration {#212-44-kernelconfiguration}

RK808のドライバーファイル:

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
```

参照 RK808 DTS ファイル:

```text
arch/arm64/boot/dts/rockchip/rk3399-evb-rev3.dtsi
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_COMMON_CLK_RK808
```

#### 2.1.3 4.19 kernelConfiguration {#213-419-kernelconfiguration}

RK808のドライバーファイル:

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_COMMON_CLK_RK808
```

### 2.2 DTSの設定 {#22-dts-configuration}

#### 2.2.1 3.10 カーネル DTS の設定 {#221-310-kernel-dts-configuration}

DTS構成は、I2Cの添付ファイル、メインプロパティ、レギュレータ、rtcおよびパワーオフセクションで構成されています。

```text
&i2c1 {
    rk808: rk808@1b {
        reg = <0x1b>;
        status = "okay";
    };
};

/include/ "rk808.dtsi"
&rk808 {
    gpios = <&gpio0 GPIO_A4 GPIO_ACTIVE_HIGH>,
            <&gpio0 GPIO_B3 GPIO_ACTIVE_LOW>;
    rk808,system-power-controller;

    rtc {
        status = "disabled";
    };

    regulators {
        rk808_dcdc1_reg: regulator@0 {
            regulator-always-on;
            regulator-boot-on;
            regulator-min-microvolt = <750000>;
            regulator-max-microvolt = <1400000>;
            regulator-init-microvolt = <1300000>;
            regulator-name = "vdd_arm";
            regulator-state-mem {
                regulator-off-in-suspend;
            };
        };
        rk808_dcdc2_reg: regulator@1 {
                    .............
        };
        rk808_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

1. I2C 添付ファイル: 適切な i2c ノードの下に完全な RK808 ノードを配置し、`status = "okay";` を設定します。

2. 主な特性 — 以下を変更しません。

`rk808,system-power-controller`: は、RK808がシステム電源オフを管理していると宣言します。

構成可能:gpiosはpmic_intを最初に指定し、pmic_sleep秒。

3. 規制当局

- `regulator-name`: 供給名;回路図に一致します。 regulator_getはこの名前を使用します。

- `regulator-min-microvolt`:操作の間に最低の調節可能な電圧。

- `regulator-max-microvolt`:操作の間に最高の調節可能な電圧。

- `regulator-initial-mode`:DCDCのランタイム モード、普通1:1 =力PWM;2 =自動PWM/PFM。

- `regulator-state-mode`:DCDCはモードを、普通中断します2:1 =力PWM;2 =自動PWM/PFM。

- `regulator-initial-state`: 中断状態; でなければなりません 3.

- `regulator-boot-on`: 規制当局を登録する際にレールを有効にします。

- `regulator-always-on`: 操作中にレールを取り外し、登録時に有効にします。

- `regulator-state-enabled`: 中断の間に動力を与えられる保って下さい; 電源遮断に調整装置状態disabledと取り替えて下さい。

- `regulator-state-uv`:柵が動力を与えられた残っているときスタンバイの電圧。

注:

規制-min-microvolt が調整装置-max-microvolt と同等にすると、フレームワークは、ユーザーが介入することなく、登録時にレールを電圧で有効化します。

規制-boot-on またはレギュレータ・アウェイ・オン・プレゼントでは、フレームワークは登録時にレールを有効とします。最小限の電圧と最大電圧が等しい場合は、その電圧を設定します。異なる場合、レールは PMIC ハードウェア・デフォルト電源電圧で残っています。

4. rtc: RTC が不要な場合(例: ボックス製品)、上記に示すノードを追加し、明示的に `status = "disabled"` を設定してください。RTC を有効にするには、RTC ノード全体を削除したり、`status = "okay"` を設定したりします。

5. パワーオフ: RK808 ドライバーはシャットダウンを介し、 PMIC 出力をオフにするために I2C 上に書き込みます。 rk808_shutdown は、シャットダウン電圧を印刷し、RTC の中断を無効にするなど、準備作業のための syscore のシャットダウンとして登録されています。

```text
static void rk808_shutdown(void)
{
    int ret,i,val;
    u16 reg = 0;
    struct rk808 *rk808 = g_rk808;

    printk("%s\n",__func__);
    /***************get dc1\dc2 voltage *********************/
    for(i=0;i<2;i++){
    reg = rk808_reg_read(rk808,rk808_BUCK_SET_VOL_REG(i));
    reg &= BUCK_VOL_MASK;
    val = 712500 + reg * 12500;
    printk("%s,line=%d dc[%d]= %d\n", __func__,__LINE__,(i+1),val);
    }
    /*****************************************************/
    ret = rk808_set_bits(rk808, RK808_INT_STS_MSK_REG1,(0x3<<5),(0x3<<5));
//close rtc int when power off
    ret = rk808_clear_bits(rk808, RK808_RTC_INT_REG,(0x3<<2)); //close rtc int when power off
    mutex_lock(&rk808->io_lock);
    mdelay(100);
}

static struct syscore_ops rk808_syscore_ops = {
    .shutdown = rk808_shutdown,
};
```

rk808_device_shutdownは実際のI2Cの書き込みを実行して、PMIC出力をOFFにします。

```text
static void rk808_device_shutdown(void)
{
    int ret,i;
    u8 reg = 0;
    struct rk808 *rk808 = g_rk808;
    for(i=0;i < 10;i++){
        printk("%s\n",__func__);
        ret = rk808_i2c_read(rk808,RK808_DEVCTRL_REG,1,&reg);
        if(ret < 0)
            continue;
        ret = rk808_i2c_write(rk808, RK808_DEVCTRL_REG, 1,(reg |(0x1 <<3)));
        if (ret < 0) {
            printk("rk808 power off error!\n");
            continue;
        }
    }
    while(1)wfi();
}
EXPORT_SYMBOL_GPL(rk808_device_shutdown);
```

#### 2.2.2 4.4 カーネル DTS の設定 {#222-44-kernel-dts-configuration}

DTSには、i2cの添付ファイル、メインプロパティ、rtc、clk、レギュレータセクションが含まれます。

```text
&i2c1 {
    status = "okay";
    rk808: pmic@1b {
        compatible = "rockchip,rk808";
        reg = <0x1b>;
        interrupt-parent = <&gpio1>;
        interrupts = <21 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l &pmic_dvs2>;
        rockchip,system-power-controller;
        wakeup-source;
        #clock-cells = <1>;
        clock-output-names = "rk808-clkout1", "rk808-clkout2";

        vcc1-supply = <&vcc3v3_sys>;
        vcc2-supply = <&vcc3v3_sys>;
        vcc3-supply = <&vcc3v3_sys>;
        vcc4-supply = <&vcc3v3_sys>;
        vcc6-supply = <&vcc3v3_sys>;
        vcc7-supply = <&vcc3v3_sys>;
        vcc8-supply = <&vcc3v3_sys>;
        vcc9-supply = <&vcc3v3_sys>;
        vcc10-supply = <&vcc3v3_sys>;
        vcc11-supply = <&vcc3v3_sys>;
        vcc12-supply = <&vcc3v3_sys>;
        vddio-supply = <&vcc1v8_pmu>;

        regulators {
            vdd_log: DCDC_REG1 {
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1350000>;
                regulator-ramp-delay = <6001>;
                regulator-name = "vdd_log";
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <900000>;
                };
            };
            vdd_cpu_l: DCDC_REG2 {
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1350000>;
                regulator-ramp-delay = <6001>;
                regulator-name = "vdd_cpu_l";
                regulator-state-mem {
                    regulator-off-in-suspend;
                };
            };
            vcc_ddr: DCDC_REG3 {
                .................
            };
            .............................
        };
    };
};
```

1. i2c 添付ファイル: 対応する i2c ノードの RK808 ノードをフル配置し、`status = "okay";` を設定します。

2. 主な特性

変更しないでください:

```text
compatible = "rockchip,rk808";
reg = <0x1b>;
rockchip,system-power-controller;
wakeup-source;
#clock-cells = <1>;
```

ピンクセルルールに従って設定可能:

- 割込み親:pmic_intを所有するGPIOのコントローラー。
- 中断: そのコントローラーのpmic_intのピン索引そして極性。
- pinctrl-name: 変更しない; "default" として固定される。
- pinctrl-0: ピンクリップで定義されている pmic_int ピン参照。

3. rtc: メニュー設定で選択しても必要がない場合は、DTS の rtc ノードを追加し、`status = "disabled"` を明示的にセットします。 ドライバは有効になりません。 ブート時のエラーログはこの場合に無視できます。 有効にするには、ノードを削除するか、`status = "okay"` を設定します。

4. 規制当局

- `regulator-compatible`: ドライバーマッチングに必要な名前; 変更は、負荷が失敗する原因.

- `regulator-name`: 供給名;回路図に一致します。 regulator_getはこの名前を使用します。

- `regulator-init-microvolt`:U-Bootの初期電圧;カーネルで無効。

- `regulator-min-microvolt`:操作の間に最低の調節可能な電圧。

- `regulator-max-microvolt`:操作の間に最高の調節可能な電圧。

- `regulator-initial-mode`:DCDCのランタイム モード、普通1:1 =力PWM;2 =自動PWM/PFM。

- `regulator-mode`:DCDCはモードを、普通中断します2:1 =力PWM;2 =自動PWM/PFM。

- `regulator-initial-state`: 中断状態; でなければなりません 3.

- `regulator-boot-on`: 規制当局を登録する際にレールを有効にします。

- `regulator-always-on`: 操作中にレールを取り外し、登録時に有効にします。

- `regulator-ramp-delay`:DCDC電圧上昇時間; ソース固定値12500。

- `regulator-on-in-suspend`: 中断の間に電源を保って下さい; 電源遮断に調整装置オフ・イン・サスペンドと取り替えて下さい。

- `regulator-suspend-microvolt`:柵が動力を与えられた残っているときスタンバイの電圧。

5. パワーオフ

Kernel 4.4は、RTCの割込みや特別なレジスタの設定など、事前の操作を行うpm_power_off_prepareを使用します。登録されたsyscoreのシャットダウンは、実際のPMICパワーオフを実行します。

6. clk: 以下のように、RK808クロックを使用してノードを参照します。

`clocks = <&rk808 1>;`

ファースト引数: &rk808、固定。第二引数:クロックインデックス、0または1のみ; 0 = rk808-clkout1、1 = rk808-clkout2。

#### 2.2.3 4.19 カーネル DTS の設定 {#223-419-kernel-dts-configuration}

カーネル4.4 DTS の設定を参照してください。違い: カーネル 4.19 は gpio の子ノードを必要としませんが、他のモジュールは RK808 ピンを `gpios = <&rk808 0 GPIO_ACTIVE_LOW>;` で参照します。

### 2.3 機能インターフェイス {#23-function-interfaces}

次のインターフェイスは共通の調整装置操作をカバーします: 有効にして下さい、無効にしましたり電圧を置き、そして電圧を得ます。

1. 規制当局を入手:

`struct regulator *regulator_get(struct device *dev, const char *id)`

デフォルトで dev の NULL を使用します。 id は DTS のレギュレータ名にマッチします。

2. リリースの調整装置:

`void regulator_put(struct regulator *regulator)`

3. 規制当局を有効にする:

`int regulator_enable(struct regulator *regulator)`

4. 無効な調整装置:

`int regulator_disable(struct regulator *regulator)`

5. 電圧調整器を得て下さい:

`int regulator_get_voltage(struct regulator *regulator)`

6. 調整器電圧を置いて下さい:

`int regulator_set_voltage(struct regulator *regulator, int min_uV, int max_uV)`

呼び出し側は、min_uV = max_uV を確実にしなければなりません。

7. 例

```text
struct regulator *rdev_logic;

rdev_logic = regulator_get(NULL, "vdd_logic");          // 获取vdd_logic
regulator_enable(rdev_logic);                           // 使能vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // 设置电压1.1v
regulator_disable(rdev_logic);                          // 关闭vdd_logic
regulator_put(rdev_logic);                              // 释放vdd_logic
```

Kernel 4.4と 4.19は、デベロッパの割り当てられたリソースを管理するために、レギュレータ・インタフェースのプレフィックスされたdevm_も提供しています。

## 3. . デリバリー {#3-debug}

### 3.1 3.10 カーネル {#31-310-kernel}

PMIC ドライバーロジックは比較的単純です。最終レジスタ設定はメインフォーカスです。一般的なデバッグ方法は、RK808 が `/sys/rk808/rk808_test` を介して登録を検査することです。

読む: `echo r [addr] > /sys/rk808/rk808_test`

執筆: `echo w [addr] [value] > /sys/rk808/rk808_test`

書き込み後、成功を検証するために戻って読んでください。

### 3.2 4.4 カーネル {#32-44-kernel}

コマンドの形式はカーネル3.10から変更されません。パスが異なるだけです。カーネル4.4は`/sys/rk8xx/rk8xx_dbg`を使用します。

### 3.3 4.19 カーネル {#33-419-kernel}

カーネル4.4コマンドを参照してください。

{% endraw %}
