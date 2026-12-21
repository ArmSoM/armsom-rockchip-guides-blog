---
title: 'Rockchip MIPI DSI2 開発者ガイド: パネル、DSC、プロトコル、信号のデバッグ'
description: 完全なRK3576/RK3588 MIPI DSI2の参照:D/C-PHY、DSC/PPSのパネル構成、単一/デュアル チャネル、プロトコル波形、FAQ、ドライバーパッチおよび信号変数。
translation_key: 050-rockchip-mipi-dsi2
slug: 050-rockchip-mipi-dsi2
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- Rockchip
- RK3576
- RK3588
- ミラー DSI2
excerpt: 完全なRK3576/RK3588 MIPI DSI2の参照:D/C-PHY、DSC/PPSのパネル構成、単一/デュアル チャネル、プロトコル波形、FAQ、ドライバーパッチおよび信号変数。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip MIPI DSI2 開発者ガイド: パネル、DSC、プロトコル、信号のデバッグ

この完全なリファレンスは、74 ページの中国語 V2.3.0 ソースに準拠しており、英語とロシア語に完全に翻訳されています。対応する英語の PDF は提供されていませんでした。 3 つのバージョンはすべて、埋め込まれたラベルを保持したまま、オリジナルの中国語 PDF 図を使用します。これは ArmSoM プラットフォームのリファレンスです。このソースは、RK3576 カーネル 6.1 および RK3588 カーネル 5.10/6.1 をカバーしています。実際のボード、SDK/BSP、パネル、電源シーケンス、インターフェイス配線を確認します。ボードレベルのハードウェア検証は実行されませんでした。ユニバーサル ArmSoM ボードのサポートは主張されていません。

例、波形、測定値はソース文書からのものであり、ArmSoM テストからのものではありません。レジスタの書き込み、PHY 電圧/タイミングの変更、およびパッチにより、ディスプレイやシステムが中断される可能性があります。ハードウェア コマンドは実行されませんでした。コード、コメント、コマンド、パラメータはソース テキストを保持します。ソースの競合はサイレントに修正されません。

[編集メモ](/docs/rockchip-mipi-dsi2/EDITORIAL-NOTES.md) · [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.6, block 0 -->

## 1. . 導入事例 {#1-introduction}

<!-- Source CN PDF p.6, block 1 -->

DSI-2 は、MIPI Alliance によって定義された一連の通信プロトコルに属します。 DWC-MIPI-DSI2 は、MIPI-DSI2 仕様で定義されているすべてのプロトコル機能を実装するデジタル コントローラー コアです。 D-PHY および C-PHY 物理インターフェイスと 2 つのディスプレイ ストリーム圧縮 (DSC) データ パスをサポートします。

<!-- Source CN PDF p.6, block 2 -->

![ソース技術図 — PDF 6](/docs/rockchip-mipi-dsi2/assets/cn-p06-figure1.webp)

<!-- Source CN PDF p.6, block 3 -->

## 2. . MIPI-DSI2の特徴 {#2-mipi-dsi2-features}

<!-- Source CN PDF p.6, block 4 -->

1 円 MIPI® ディスプレイシリアルインタフェース 2 (DSI-2) バージョン 1.1 のアライアンス仕様

<!-- Source CN PDF p.6, block 5 -->

. . MIPI® コマンドセット(DCS)バージョン1.4のアライアンス仕様

<!-- Source CN PDF p.6, block 6 -->

3\. . D-PHY v2.0 の MIPI® Alliance 仕様

<!-- Source CN PDF p.6, block 7 -->

4 円 MIPI® C-PHY v1.1 のアライアンス仕様

<!-- Source CN PDF p.6, block 8 -->

5 円 D-PHY と C-PHY の 3 つのデータ トリオス上の 4 つのデータ レーン

<!-- Source CN PDF p.6, block 9 -->

6 円 データレーン0による双方向通信とエスケープモード

<!-- Source CN PDF p.6, block 10 -->

. . C-PHY の D-PHY および非連続クロック モードの連続的および非連続クロック モード

<!-- Source CN PDF p.6, block 11 -->

8 円 送信パケットの終了(EoTp)

<!-- Source CN PDF p.6, block 12 -->

9 円 スクランブル

<!-- Source CN PDF p.6, block 13 -->

10 円 VESA DSC 1.1/1.2aの特長

<!-- Source CN PDF p.6, block 14 -->

11 日 D-PHY の車線ごとの 4.5 Gbps まで

<!-- Source CN PDF p.6, block 15 -->

.12\. 最大 2.0 C-PHY のトリオあたりの Gsps

<!-- Source CN PDF p.7, block 16 -->

## 3. . RK3576とRK3588 DSIインタフェースの違い {#3-differences-between-the-rk3576-and-rk3588-dsi-interfaces}

<!-- Source CN PDF p.7, block 17 -->

| 特徴 | RK3576 | RK3588 |
|---|---|---|
| デュアルチャンネル | サポートされていません | サポートされています |
| 最大解像度 | 2560x1600@60Hz | 4096x2304@60Hz |
| データレーン | 1/2/4レーン | 1/2/4/8レーン |
| 最大車線率 | D-PHY: 2.5Gbps/車線 C-PHY: 1.7Gsps/車線 | D-PHY: 4.5Gbps/車線 C-PHY: 2.0Gsps/車線 |
| カラーフォーマット | RGB | RGB |
| 最大色深度 | 10 bit | 10 bit |
| DSC | サポートされていません | VESA DSC 1.1/1.2aをサポート |
| C-PHY | サポートされています | サポートされています |

<!-- Source CN PDF p.7, block 18 -->

## 4. . MIPI DSI-2 ホストと MIPI DSI ホストの違い {#4-differences-between-mipi-dsi-2-host-and-mipi-dsi-host}

<!-- Source CN PDF p.7, block 19 -->

MIPI DSI-2 は、すべての MIPI DSI プロトコル機能をサポートし、さらに MIPI C-PHY もサポートします。

<!-- Source CN PDF p.7, block 20 -->

![ソース技術図 — PDF 7](/assets/localized/figures/en/b770af64c02422c119fb.webp)

元の図の編集可能な転写:

| DSI | D-PHY 1.01 | D-PHY 1.1 | D-PHY1.2 | D-PHY2.0 | C-PHY1.0 |
|---|---|---|---|---|---|
| DSI1.0 | はい | はい | はい | はい | いいえ |
| DSI1.1 | はい | はい | はい | はい | いいえ |
| DSI1.2 | はい | はい | はい | はい | いいえ |
| DSI1.3 | はい | はい | はい | はい | いいえ |
| DSI-2 1.0 | はい | はい | はい | はい | はい |

<!-- Source CN PDF p.7, block 21 -->

## 5. .. MIPI DPHYの違い {#5-mipi-dphy-differences}

<!-- Source CN PDF p.7, block 22 -->

RK3588 MIPI DPHY バージョンは以前のプラットフォームとは異なり、最大 4.5 Gbps の帯域幅をサポートします。

<!-- Source CN PDF p.8, block 23 -->

![ソース技術図 - PDF 8](/docs/rockchip-mipi-dsi2/assets/cn-p08-figure1.webp)

<!-- Source CN PDF p.8, block 24 -->

## 6. .. 用途例 {#6-applications}

<!-- Source CN PDF p.8, block 25 -->

MIPI DSI は、差動信号を使用して、良好なハードウェア互換性を維持しながら、ピン数とハードウェア設計の複雑さを削減します。 MIPI DSI ベースの IP は、低消費電力と低 EMI も特徴です。

<!-- Source CN PDF p.8, block 26 -->

次の図は、その応用分野を示しています。

<!-- Source CN PDF p.8, block 27 -->

![ソース技術図 - PDF 8](/assets/localized/figures/en/d61db0456e0da6b96483.webp)

<!-- Source CN PDF p.8, block 28 -->

## 7. . ドライバーコード {#7-driver-code}

<!-- Source CN PDF p.8, block 29 -->

### 7.1 Uブート {#71-u-boot}

<!-- Source CN PDF p.8, block 30 -->

#### 7.1.1 ドライバーの場所 {#711-driver-location}

<!-- Source CN PDF p.9, block 31 -->

```text
drivers/video/drm/dw_mipi_dsi2.c
drivers/video/drm/samsung_mipi_dcphy.c
```

<!-- Source CN PDF p.9, block 32 -->

#### 7.1.2 ドライバーの構成 {#712-driver-configuration}

<!-- Source CN PDF p.9, block 33 -->

```text
CONFIG_DRM_ROCKCHIP_DW_MIPI_DSI2=y
CONFIG_DRM_ROCKCHIP_SAMSUNG_MIPI_DCPHY=y
```

<!-- Source CN PDF p.9, block 34 -->

### 7.2 カーネル {#72-kernel}

<!-- Source CN PDF p.9, block 35 -->

#### 7.2.1 ドライバーの場所 {#721-driver-location}

<!-- Source CN PDF p.9, block 36 -->

```text
MIPI DSI-2 host controller:
drivers/gpu/drm/rockchip/dw-mipi-dsi2-rockchip.c
MIPI DCPHY:
drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
```

<!-- Source CN PDF p.9, block 37 -->

#### 7.2.2 ドライバの設定 {#722-driver-configuration}

<!-- Source CN PDF p.9, block 38 -->

```text
cONFIG_ROCKCHIP_DW_MIPI_DSI=y
CONFIG_PHY_ROCKCHIP_SAMSUNG_DCPHY=y
```

<!-- Source CN PDF p.9, block 39 -->

#### 7.2.3 参照デバイスツリー {#723-reference-device-trees}

<!-- Source CN PDF p.9, block 40 -->

DTS パス:

<!-- Source CN PDF p.9, block 41 -->

```text
arch/arm64/boot/dts/rockchip/rk3588-evb.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb3-lp5.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb4-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb2-lp5.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb4-lp4x.dtsi
```

<!-- Source CN PDF p.9, block 42 -->

DTS 構成シナリオ:

<!-- Source CN PDF p.10, block 43 -->

```text
rk3588-evb1: dsi0->dphy->1080p_panel && dsi1->dphy->1080p_panel;
rk3588-evb2: dsi1->dphy->1080p_panel;
rk3588-evb3: dsi0->dphy->1080p_panel && dsi1->cphy->cphy_panel;
rk3588-evb4: dsi0->dphy->1080p_panel;
rk3588s-evb1: dsi0->dphy->1080p_panel && dsi1->dphy->cmd_no_dsc_panel;
rk3588s-evb2: dsi0->cphy->cphy_panel & dsi1->dphy->1080p_panel;
rk3588s-evb4: dsi0->dphy->1080p_panel && dsi1->dphy->cmd_dsc_panel;
```

<!-- Source CN PDF p.10, block 44 -->

## 8. . DSI のコントローラーおよびパネル構成 {#8-dsi-controller-and-panel-configuration}

<!-- Source CN PDF p.10, block 45 -->

### 8.1 DTS 構成 {#81-dts-configuration}

<!-- Source CN PDF p.10, block 46 -->

```text
&dsi0 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
};
&dsi0_panel {
    status = "okay";
    compatible = "simple-panel-dsi";
    reg = <0>;
    power-supply = <&vcc3v3_lcd_n>;
    backlight = <&backlight>;
    reset-gpios = <&gpio2 RK_PB4 GPIO_ACTIVE_LOW>;
    reset-delay-ms = <10>;
    enable-delay-ms = <10>;
    prepare-delay-ms = <10>;
    unprepare-delay-ms = <10>;
    disable-delay-ms = <60>;
    dsi,flags = <(MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_VIDEO_BURST |
        MIPI_DSI_MODE_LPM | MIPI_DSI_MODE_EOT_PACKET)>;
    dsi,format = <MIPI_DSI_FMT_RGB888>;
    dsi,lanes = <4>;
    //phy-c-option;
    //compressed-data;
    //slice-width = <720>;
    //slice-height = <65>;
    //version-major = <1>;
    //version-minor = <1>;
    panel-init-sequence = [
        ...
        05 78 01 11
        05 00 01 29
    ];
    panel-exit-sequence = [
        05 00 01 28
        05 00 01 10
    ];
    disp_timings0: display-timings {
        native-mode = <&dsi0_timing0>;
        dsi0_timing0: timing0 {
            clock-frequency = <132000000>;
            hactive = <1080>;
            vactive = <1920>;
            hfront-porch = <15>;
            hsync-len = <4>;
            hback-porch = <30>;
            vfront-porch = <15>;
            vsync-len = <2>;
            vback-porch = <15>;
            hsync-active = <0>;
            vsync-active = <0>;
            de-active = <0>;
            pixelclk-active = <0>;
        };
    };
};
```

<!-- Source CN PDF p.11, block 48 -->

### 8.2 設定の詳細 {#82-configuration-details}

<!-- Source CN PDF p.11, block 49 -->

#### 8.2.1 一般的な構成 {#821-general-configuration}

<!-- Source CN PDF p.11, block 50 -->

| プロパティ | 説明 | 値 |
|---|---|---|
| ロックチップ、車線レート | 手動で MIPI レーンレートを指定する | 対応ユニット:D-PHY:Mbps/laneまたはKbps/lane C-PHY:Msps/laneまたはKsps/lane 800Mbps:ロックチップ、車線 = &lt;800&gt;;またはロックチップ、車線 = &lt;800000&gt;; |
| 自動計算 | 自動計算モードを有効にする | ブール型文字列（ソース文言） |
| ホールドモードを無効にする | TE を設定せずにフレーム更新を許可する | ブール型文字列（ソース文言） |
| サポート-psr | PSRを有効にする | ブール型文字列（ソース文言） |
| 互換性のある | 互換性のある | シンプルパネル-DSI |
| 電源 | パネル電源[オプション] | 関連するレギュレーターへの参照 |
| バックライト | バックライト | バックライトリファレンス |
| GPIO を有効にする | パネル対応 GPIO [オプション] | GPIOリファレンス |
| リセット-GPIO | パネルリセット GPIO | GPIOリファレンス |
| リセット遅延ミリ秒 | パネルの順序の遅れ | パネル仕様を参照してください |
| 有効遅延ms | パネルの順序の遅れ | パネル仕様を参照してください |
| 準備遅延ms | パネルの順序の遅れ | パネル仕様を参照してください |
| 未準備の遅延ms | パネルの順序の遅れ | パネル仕様を参照してください |
| 無効遅延ミリ秒 | パネルの順序の遅れ | パネル仕様を参照してください |
| dsi,フラグ | DSI2の動作モード | コマンド: MIPI_DSI_MODE_LPM \|MIPI_DSI_MODE_EOT_PACKET |
| dsi,フラグ | DSI2の動作モード | 映像モード:MIPI_DSI_MODE_VIDEO \|MIPI_DSI_MODE_VIDEO_BURST \|MIPI_DSI_MODE_LPM \|MIPI_DSI_MODE_EOT_PACKET |
| dsi、フォーマット | ピクセルデータフォーマット | MIPI_DSI_FMT_RGB888 |
| dsi、フォーマット | ピクセルデータフォーマット | MIPI_DSI_FMT_RGB666 |
| dsi、フォーマット | ピクセルデータフォーマット | MIPI_DSI_FMT_RGB666_PACKED |
| dsi、フォーマット | ピクセルデータフォーマット | MIPI_DSI_FMT_RGB565 |
| dsi、レーン | MIPI データレーンの数 | 1/2/3 トリオ [cphy] |
| dsi、レーン | MIPI データレーンの数 | 6トリオ [デュアルチャンネルCPHY] |
| dsi、レーン | MIPI データレーンの数 | 1/2/3/4 レーン [dphy] |
| dsi、レーン | MIPI データレーンの数 | 8レーン[デュアルチャネルDPHY] |
| phy-c-オプション | C-PHYパネル[オプション] | ブール型文字列（ソース文言） |
| 圧縮データ | DSC付きパネル[オプション] | ブール型文字列（ソース文言） |
| スライス幅 | DSC スライス幅 [オプション] | パネル仕様を参照してください |
| スライスの高さ | DSC スライス高さ [オプション] | パネル仕様を参照してください |
| バージョンメジャー | DSC バージョン [オプション] | パネル仕様を参照してください |
| バージョンマイナー | DSC バージョン [オプション] | パネル仕様を参照してください |
| パネル初期化シーケンス | パネルの電源オンの初期化の順序 | [hex] data_type delay_ms payload_lenthのペイロード |
| パネル終了シーケンス | パネルの電源遮断の順序 | [hex] data_type delay_ms payload_lenthのペイロード |
| 表示タイミング | パネルタイミング | パネル仕様を参照してください |

<!-- Source CN PDF p.13, block 53 -->

#### 8.2.2 表示タイミング {#822-display-timing}

<!-- Source CN PDF p.13, block 54 -->

![ソース技術図 — PDF 13](/docs/rockchip-mipi-dsi2/assets/cn-p13-figure1.webp)

<!-- Source CN PDF p.13, block 55 -->

#### 8.2.3 dsi、フラグ {#823-dsiflags}

<!-- Source CN PDF p.13, block 56 -->

##### 8.2.3.1 クロックの種類 {#8231-clock-type}

<!-- Source CN PDF p.13, block 57 -->

MIPI DSI 仕様のセクション 5.6.1「クロック要件」では、すべての DSI トランスミッターとレシーバーがクロック レーンでの連続クロック動作をサポートする必要があり、オプションで非連続動作をサポートできると規定されています。したがって、ディスプレイ アプリケーションでクロック レーンが連続的に動作するか非連続的に動作するかは、周辺機器の要件によって決まります。

<!-- Source CN PDF p.13, block 58 -->

デフォルトでは、MIPI DPHY クロック レーンは継続的に動作し、DSI ディスプレイ システムのマスターとスレーブの両方でサポートされる動作です。ペリフェラルがホスト クロックに依存している場合、以下に示すように、クロック レーンが継続的に動作する必要があります。

<!-- Source CN PDF p.14, block 59 -->

![ソース技術図 — PDF 14](/docs/rockchip-mipi-dsi2/assets/cn-p14-figure1.webp)

<!-- Source CN PDF p.14, block 60 -->

電力の節約が重要な場合、特に送信中は、非連続クロック モードにより、データ転送が不要な場合の電力の無駄を回避できます。以下に示すように、MIPI_DSI_CLOCK_NON_CONTINUOUS を dsi,flags に追加して、MIPI DPHY クロック レーンを非連続動作用に構成します。

<!-- Source CN PDF p.14, block 61 -->

![ソース技術図 — PDF 14](/docs/rockchip-mipi-dsi2/assets/cn-p14-figure2.webp)

<!-- Source CN PDF p.14, block 62 -->

##### 8.2.3.2 EOTP {#8232-eotp}

<!-- Source CN PDF p.14, block 63 -->

DSI 仕様 V1.0 以前は Eotp をサポートしていません。 V1.0 より新しい仕様に準拠するデバイスは、Eotp の生成と検出をサポートする必要があります。ソースでは、RK3588/RK3576 DSI バージョンを V2.0 として説明しています。古いデバイスとの相互運用性を確保するには、ホストが生成と検出を有効または無効にできる必要があります。最終的に、Eotp を有効にするかどうかは、パネルのサポートによって異なります。

<!-- Source CN PDF p.14, block 64 -->

Eotp は、データリンク上の高速伝送の終了を示す短いパケットです。その主な目的は、高速通信の堅牢性を向上させることです。したがって、DSI は LP モードで Eotp を送信する必要はありません。

<!-- Source CN PDF p.15, block 65 -->

他の DSI パケットとは異なり、Eotp には固定フォーマットがあります。

<!-- Source CN PDF p.15, block 66 -->

```text
Data Type = DI [5:0] = 0b001000
Virtual Channel = DI [7:6] = 0b00
Payload Data [15:0] = 0x0F0F
ECC [7:0] = 0x01
```

<!-- Source CN PDF p.15, block 67 -->

MIPI_DSI_MODE_EOT_PACKET を dsi,flags に追加すると、SoC MIPI DSI TX が高速モードで Eotp を送信するかどうかを制御します。次の波形は、HSDT モードで Eotp をキャプチャします。

<!-- Source CN PDF p.15, block 68 -->

![ソース技術図 - PDF 15](/docs/rockchip-mipi-dsi2/assets/cn-p15-figure1.webp)

<!-- Source CN PDF p.15, block 69 -->

##### 8.2.3.3 BLANK_HS_EN {#8233-blank_hs_en}

<!-- Source CN PDF p.15, block 70 -->

データ レーンでは、通常、以下に示すように 1 つのラインに 2 つの LP11 ブランキング期間が含まれます。

<!-- Source CN PDF p.15, block 71 -->

![ソース技術図 - PDF 15](/docs/rockchip-mipi-dsi2/assets/cn-p15-figure2.webp)

<!-- Source CN PDF p.16, block 72 -->

一部のディスプレイ モジュールまたは外部 MIPI ブリッジ チップは、Hblank 中の 2 つの LP-11 間隔をサポートしません。 HFP または HBP が高速モードのままになるように、BLK_HFP_HS_EN または BLK_HBP_HS_EN を dsi,flags に追加します。

<!-- Source CN PDF p.16, block 73 -->

![ソース技術図 - PDF 16](/docs/rockchip-mipi-dsi2/assets/cn-p16-figure1.webp)

<!-- Source CN PDF p.16, block 74 -->

#### 8.2.4 パネル電源投入シーケンス {#824-panel-power-on-sequence}

<!-- Source CN PDF p.16, block 75 -->

![ソース技術図 - PDF 16](/docs/rockchip-mipi-dsi2/assets/cn-p16-figure2.webp)

<!-- Source CN PDF p.17, block 76 -->

#### 8.2.5 パネル電源オフシーケンス {#825-panel-power-off-sequence}

<!-- Source CN PDF p.17, block 77 -->

![ソース技術図 - PDF 17](/docs/rockchip-mipi-dsi2/assets/cn-p17-figure1.webp)

<!-- Source CN PDF p.17, block 78 -->

#### 8.2.6 一般的な初期化シーケンスのデータ型 {#826-common-initialization-sequence-data-types}

<!-- Source CN PDF p.17, block 79 -->

| データ型 | 説明 | パケットサイズ |
|---|---|---|
| 0x03 | 汎用の短い WRITE、パラメータなし | ショート |
| 0x13 | Generic Short WRITE、1 パラメータ | ショート |
| 0x23 | Generic Short WRITE、2 パラメータ | ショート |
| 0x29 | 一般的な長い書き込み | ロング |
| 0x05 | DCS ショート WRITE、パラメータなし | ショート |
| 0x15 | DCSショートWRITE、1パラメータ | ショート |
| 0x07 | DCSショートWRITE、1パラメータ、DSC EN | ショート |
| 0x0a | DCS ロング WRITE、PPS、128 バイト | ロング |

<!-- Source CN PDF p.18, block 80 -->

## 9. . DSIビデオモードのタイミング {#9-timing-for-dsi-video-mode}

<!-- Source CN PDF p.18, block 81 -->

![ソース技術図 - PDF 18](/docs/rockchip-mipi-dsi2/assets/cn-p18-figure1.webp)

<!-- Source CN PDF p.18, block 82 -->

## 日 時 バンド幅 {#10-bandwidth}

<!-- Source CN PDF p.18, block 83 -->

MIPI DSI ドライバーは、次の式を使用して各動作モードの帯域幅を自動的に計算します。デバッグ中に、ロックチップ、DTS dsi ノード内のレーンレートを使用して、結果を微調整します。ユニットは、D-PHY または C-PHY 用の Ksps/Msps の Kbps/Mbps である場合があります。以下の例では、RK3588 MIPI DSI DPHY が DSC なしで 4K@60 をサポートできるので、帯域幅が若干大きい場合、その範囲は HY を上回る可能性があります。

<!-- Source CN PDF p.19, block 84 -->

![ソース技術図 — PDF 19](/docs/rockchip-mipi-dsi2/assets/cn-p19-figure1.webp)

元の図の編集可能な転写:

| パラメータ | 値 |
|---|---|
| 解像度 | 3840x2160 |
| ハクト / hfp / hsync / hbp | 3840 / 176 / 88 / 296 |
| vact / vfp / vsync / vbp | 2160 / 8 / 10 / 72 |
| bpp / レーン | 24 / 4 |

```text
Htotal = hact + hfp + hsync + hbp = 4400
Vtotal = vact + vfp + vsync + vbp = 2250
Pixel-CLK = Htotal * Vtotal * framerate = 4400 * 2250 * 60
D-PHY Video Burst: BW = Htotal * Vtotal * framerate * BPP * 10 / lanes / 9
= 4400 * 2250 * 60 * 24 * 10 / 4 / 9 = 3.96 Gbps
D-PHY Non Burst Sync Pulse/Event: BW = Htotal * Vtotal * framerate * BPP / lanes
= 4400 * 2250 * 60 * 24 / 4 = 3.57 Gbps
C-PHY Video Burst: BW = Htotal * Vtotal * framerate * BPP * 10 / lanes / 9 / 2.28
= 4450 * 2250 * 60 * 24 * 10 / 3 / 9 / 2.28 = 2.32 Gbps
C-PHY Non Burst Sync Pulse/Event: BW = Htotal * Vtotal * framerate * BPP / lanes / 2.28
= 4450 * 2250 * 60 * 24 / 3 / 2.28 = 2.11 Gbps
```

元の C-PHY 置換では、Htotal=4400 ではなく 4450 が使用されます。結果の単位は Gbps ですが、本文では C-PHY に Gsps を使用しています。両方の不一致は維持されます。これらは測定結果でも修正された計算結果でもありません。

<!-- Source CN PDF p.19, block 85 -->

## 11.11.11 ドキュメンテーション {#11-dsc}

<!-- Source CN PDF p.19, block 86 -->

DSCは、ディスプレイストリーム圧縮を意味します。 次の図は、リアルタイムで動作する完全なDSCシステムを示しています。 比類のないピクセルは、ラスタースキャンの注文にエンコーダーを入力します。 その出力ビットストリームは、ディスプレイリンクをリアルタイムでデコーダーに転送します。 デコーダーは、ビデオピクセルを再構築し、ディスプレイモジュールに送信します。 デコーダーは、エンコーダーに入る画像と同じデータ形式を持っています。 RK3588には2つのDSCエンコーダがあり、高解像度ディスプレイを低解像度で表示し、MISIを低解像度に変換し、より高画質と低解像度を向上することができます。

<!-- Source CN PDF p.19, block 87 -->

![ソース技術図 — PDF 19](/docs/rockchip-mipi-dsi2/assets/cn-p19-figure2.webp)

<!-- Source CN PDF p.19, block 88 -->

### 11.1 スライス {#111-slice}

<!-- Source CN PDF p.19, block 89 -->

エンコードを高速化し、圧縮歪みを低減するために、DSC はすべてのフレームをスライスに分割し、同時にエンコードします。 1、2、4、8、またはそれ以上のスライスをサポートできます。単位はスライス/ラインです。1 ラインはピクセルの 1 つのラスター スキャン ラインを意味します。スライスの幅と高さも異なる場合があります。以下の右上と右下の例には両方とも 1 行に 4 つのスライスが含まれていますが、上の例では長いストリップが使用され、下の例では短い長方形が使用されています。スライス ジオメトリは、ソースおよびシンク DSC 実装によってサポートされるスライス数とその圧縮/解凍レートによって異なります。 RK3588 DSC0 は最大 8 スライス、DSC1 は最大 2 スライスをサポートします。

<!-- Source CN PDF p.20, block 90 -->

![ソース技術図 - PDF 20](/docs/rockchip-mipi-dsi2/assets/cn-p20-figure1.webp)

<!-- Source CN PDF p.20, block 91 -->

RK3588 DSCが特定の解像度とスライス数をサポートするかどうかを判断するには、次の式を使用します。

<!-- Source CN PDF p.20, block 92 -->

```text
DSC_8K: active_slice_num * slice_width <= 960 * 8
DSC_4K: active_slice_num * slice_width <= 2048 * 2
```

<!-- Source CN PDF p.20, block 93 -->

### 11.2 DSC エンコーディング {#112-dsc-encoding}

<!-- Source CN PDF p.20, block 94 -->

圧縮前に、ソースとシンクはサポートされるスライス数に同意し、画像を等しいグリッド領域に分割します。 3840x2160 の画像の場合、両方のデバイスが 8 スライスをサポートしている場合は、4 列と 2 行に分割できます。 DSC エンコーダに 4 つの独立した並列圧縮コアがある場合、左側に示す 8 つのスライスを 4 つのグループに配置して同時に圧縮し、低帯域幅と低遅延で 4K コンテンツを送信できます。

<!-- Source CN PDF p.20, block 95 -->

![ソース技術図 - PDF 20](/docs/rockchip-mipi-dsi2/assets/cn-p20-figure2.webp)

<!-- Source CN PDF p.21, block 96 -->

### 11.3 DSC 帯域幅 {#113-dsc-bandwidth}

<!-- Source CN PDF p.21, block 97 -->

4Kp60 の場合、次の表は、DSC を有効にする前と後の MIPI D/C-PHY 帯域幅を比較しています。 DSC は、リンク帯域幅を非圧縮要件の 3 分の 1 から 2 分の 1 に削減できます。

<!-- Source CN PDF p.21, block 98 -->

![ソース技術図 - PDF 21](/assets/localized/figures/en/74d8e14f53ef9a7f31bf.webp)

元の図の編集可能な転写:

| 3840×2160 / 60Hz | 24ビットRGB | DSC 8ビットRGB |
|---|---|---|
| D-PHY ビデオ バースト | 3.96 x 4 Gbps | 1.32 x 4 Gbps |
| C-PHYビデオバースト | 2.32×3Gsps | 0.774×3Gsps |

<!-- Source CN PDF p.21, block 99 -->

RK3588 MIPI DSIが1440x3120p60、4レーンディスプレイモジュールをDSCで運転したときに、元の帯域幅とその帯域幅の1分の1を使用して、次のソース波形を測定しました。

<!-- Source CN PDF p.21, block 100 -->

![ソース技術図 - PDF 21](/docs/rockchip-mipi-dsi2/assets/cn-p21-figure2.webp)

<!-- Source CN PDF p.21, block 101 -->

### 11.4 PPS {#114-pps}

<!-- Source CN PDF p.21, block 102 -->

PPS の長さは 128 バイトです。次の表に、DSC システムに必要な重要な情報を示します。

<!-- Source CN PDF p.21, block 103 -->

1\。 DSC バージョン。

<!-- Source CN PDF p.21, block 104 -->

2\。 DSC 圧縮前の BPC。

<!-- Source CN PDF p.21, block 105 -->

3\。 DSC 圧縮後の BPP。

<!-- Source CN PDF p.21, block 106 -->

4\。圧縮前の元の入力画像の幅と高さ。

<!-- Source CN PDF p.21, block 107 -->

5\。 DSC スライスの幅と高さ。

<!-- Source CN PDF p.22, block 108 -->

![ソース技術図 - PDF 22](/docs/rockchip-mipi-dsi2/assets/cn-p22-figure1.webp)

元の図の編集可能な転写:

PPS例: 1600×2560、スライス40。 以下のトランジストは、すべての完全に表示されたフィールドとPA1–PA31をトランクします。 その後、PPSは、ソース図から不在に承認されていません。

| フィールド | 12月 | 16進数 |
| --- | --- | --- |
| force_reg_dsc_version_major[3:0] | 1 | 1 |
| force_reg_dsc_version_minor[3:0] | 1 | 1 |
| force_reg_pps_identifier[7:0] | 0 | 00 |
| force_reg_bits_per_component[3:0] | 8 | 8 |
| force_reg_linebuf_depth[3:0] | 9 | 9 |
| force_reg_block_pred_enable | 1 | 1 |
| force_reg_convert_rgb | 1 | 1 |
| force_reg_simple_422 | 0 | 0 |
| force_reg_vbr_enable | 0 | 0 |
| force_reg_bits_per_pixel[9:0] | 128 | 80 |
| force_reg_pic_height[15:0] | 2560 | 0A00 |
| force_reg_pic_width[15:0] | 1600 | 0640 |
| force_reg_slice_height[15:0] | 40 | 28 |
| force_reg_slice_width[15:0] | 1600 | 0640 |
| force_reg_chunk_size[15:0] | 1600 | 0640 |
| force_reg_initial_xmit_delay[9:0] | 512 | 0200 |
| force_reg_initial_dec_delay[15:0] | 1057 | 0421 |
| force_reg_initial_scale_value[5:0] | 32 | 0020 |
| force_reg_scale_inc_interval[15:0] | 1488 | 05D0 |
| force_reg_scale_dec_interval[11:0] | 22 | 0016 |
| force_reg_first_line_bpg_offset[4:0] | 12 | 0C |
| force_reg_nfl_bpg_offset[15:0] | 631 | 0277 |
| force_reg_slice_bpg_offset[15:0] | 218 | 00DA |
| force_reg_initial_offset[15:0] | 6144 | 1800 |
| force_reg_final_offset[15:0] | 4320 | 10E0 |
| force_reg_flatness_min_qp[4:0] | 3 | 03 |
| force_reg_flatness_max_qp[4:0] | 12 | 0C |

| PA | 16進数 | PPS |
| --- | --- | --- |
| PA1 | 11 | PPS1 |
| PA2 | 00 | PPS2 |
| PA3 | 00 | PPS3 |
| PA4 | 89 | PPS4 |
| PA5 | 30 | PPS5 |
| PA6 | 80 | PPS6 |
| PA7 | 0A | PPS7 |
| PA8 | 00 | PPS8 |
| PA9 | 06 | PPS9 |
| PA10 | 40 | PPS10 |
| PA11 | 00 | PPS11 |
| PA12 | 28 | PPS12 |
| PA13 | 06 | PPS13 |
| PA14 | 40 | PPS14 |
| PA15 | 06 | PPS15 |
| PA16 | 40 | PPS16 |
| PA17 | 02 | PPS17 |
| PA18 | 00 | PPS18 |
| PA19 | 04 | PPS19 |
| PA20 | 21 | PPS20 |
| PA21 | 00 | PPS21 |
| PA22 | 20 | PPS22 |
| PA23 | 05 | PPS23 |
| PA24 | D0 | PPS24 |
| PA25 | 00 | PPS25 |
| PA26 | 16 | PPS26 |
| PA27 | 00 | PPS27 |
| PA28 | 0C | PPS28 |
| PA29 | 02 | PPS29 |
| PA30 | 77 | PPS30 |
| PA31 | 00 | PPS31 |

<!-- Source CN PDF p.22, block 109 -->

### 11.5 例 {#115-examples}

<!-- Source CN PDF p.22, block 110 -->

#### 11.5.1 DSC を有効にする場合 {#1151-when-to-enable-dsc}

<!-- Source CN PDF p.22, block 111 -->

次の顧客指定の表示モジュール パラメータは、MIPI DSI 表示プロジェクトで DSC を有効にできる場合を示しています。

<!-- Source CN PDF p.22, block 112 -->

1\。このモジュールには 4 つのデータ レーンを備えた DPHY インターフェイスがあり、レーンあたり最大 1Gbps をサポートします。

<!-- Source CN PDF p.22, block 113 -->

2\。ビデオ バースト モードを使用します。元の帯域幅: 1.866Gbps、24 ビット RGB、60 フレーム/秒;

<!-- Source CN PDF p.22, block 114 -->

3\。 1 スライスの DSC をサポートします。

<!-- Source CN PDF p.22, block 115 -->

4\。目標レートは676Mbps/レーンです。

<!-- Source CN PDF p.23, block 116 -->

![ソース技術図 - PDF 23](/docs/rockchip-mipi-dsi2/assets/cn-p23-figure1.webp)

元の図の編集可能な転写:

| パラメータ | 値 |
|---|---|
| フレームレート | 60Hz |
| ピクセルクロック | 84.5 MHz |
| MIPI レーン | 1ポート×4レーン |
| MIPI速度 | 676M sps |
| HSW / HBP / HACT / HFP | 20 / 40 / 1600 / 118 |
| VSW / VBP / VACT / VFP | 4 / 18 / 2560 / 60 |

<!-- Source CN PDF p.23, block 117 -->

#### 11.5.2 デュアルチャネル MIPI の DSC の有効化 {#1152-enabling-dsc-for-dual-channel-mipi}

<!-- Source CN PDF p.23, block 118 -->

次の図は、DSC を備えた 2560x2560p120 デュアル MIPI ディスプレイ モジュールを使用した顧客設計のディスプレイ パスを示しています。

<!-- Source CN PDF p.23, block 119 -->

![ソース技術図 - PDF 23](/docs/rockchip-mipi-dsi2/assets/cn-p23-figure2.webp)

<!-- Source CN PDF p.24, block 120 -->

## 日 時 ディスプレイルート {#12-display-route}

<!-- Source CN PDF p.24, block 121 -->

![ソース技術図 - PDF 24](/docs/rockchip-mipi-dsi2/assets/cn-p24-figure1.webp)

<!-- Source CN PDF p.24, block 122 -->

### 12.1 DSC を使用した MIPI {#121-mipi-with-dsc}

<!-- Source CN PDF p.24, block 123 -->

![ソース技術図 - PDF 24](/docs/rockchip-mipi-dsi2/assets/cn-p24-figure2.webp)

<!-- Source CN PDF p.25, block 124 -->

### 12.2 DSC バイパスを備えた MIPI {#122-mipi-with-dsc-bypass}

<!-- Source CN PDF p.25, block 125 -->

![ソース技術図 - PDF 25](/docs/rockchip-mipi-dsi2/assets/cn-p25-figure1.webp)

<!-- Source CN PDF p.25, block 126 -->

### 12.3 DTS 構成 {#123-dts-configuration}

<!-- Source CN PDF p.25, block 127 -->

例:VP3 に添付した DSI0:

<!-- Source CN PDF p.25, block 128 -->

```text
&dsi0_in_vp2 {
    status = "disabled";
};
&dsi0_in_vp3 {
    status = "okay";
};
```

<!-- Source CN PDF p.25, block 129 -->

例:VP2 に添付した DSI1:

<!-- Source CN PDF p.25, block 130 -->

```text
&dsi1_in_vp2 {
    status = "okay";
};
&dsi1_in_vp3 {
    status = "disabled";
};
```

<!-- Source CN PDF p.26, block 131 -->

## 日 時 ブートロゴ {#13-boot-logo}

<!-- Source CN PDF p.26, block 132 -->

### 13.1 route_dsi0 {#131-route_dsi0}

<!-- Source CN PDF p.26, block 133 -->

たとえば、vp3->dsi0 または vp3->dsc0->dsi0:

<!-- Source CN PDF p.26, block 134 -->

```text
&route_dsi0 {
    status = "okay";
    connect = <&vp3_out_dsi0>;
};
```

<!-- Source CN PDF p.26, block 135 -->

### 13.2 route_dsi1 {#132-route_dsi1}

<!-- Source CN PDF p.26, block 136 -->

たとえば、vp2->dsi1 または vp2->dsc1->dsi1 のようになります。

<!-- Source CN PDF p.26, block 137 -->

```text
&route_dsi1 {
    status = "okay";
    connect = <&vp2_out_dsi1>;
};
```

<!-- Source CN PDF p.26, block 138 -->

### 13.3 route_dsi0 && route_dsi1 {#133-route_dsi0--route_dsi1}

<!-- Source CN PDF p.26, block 139 -->

たとえば、(vp3->dsi0 または vp3->dsc0->dsi0) && (vp2->dsi1 または vp2->dsc1->dsi1):

<!-- Source CN PDF p.26, block 140 -->

```text
&route_dsi0 {
    status = "okay";
    connect = <&vp3_out_dsi0>;
};
&route_dsi1 {
    status = "okay";
    connect = <&vp2_out_dsi1>;
};
```

<!-- Source CN PDF p.26, block 141 -->

## 日 時 DSI のポスト {#14-dsi-host}

<!-- Source CN PDF p.26, block 142 -->

DSI は手動計算モードと自動計算モードをサポートしています。ドライバーのデフォルトは手動です。ユーザーは、次の特性を持つ自動計算を選択できます。

<!-- Source CN PDF p.26, block 143 -->

ホストは、ビデオ モードのフレーム タイミングを満たすために、必要なすべての情報とタイミング パラメータを IPI および PPI インターフェイスから自動的に抽出します。自動計算には次のような利点があります。

<!-- Source CN PDF p.27, block 144 -->

ユーザーがレジスタセットを設定する必要はありません。

<!-- Source CN PDF p.27, block 145 -->

これにより構成が簡素化され、コントローラーの予期しない動作が発生する可能性が低くなります。

<!-- Source CN PDF p.27, block 146 -->

これにより、コントローラーが出力フレームを適応させながら、IPI フレームを動的に変更することができます。

<!-- Source CN PDF p.27, block 147 -->

次の例では、ポートはディスプレイ インターフェイスをパネルにリンクします。構成の詳細については、次のドキュメントを参照してください。

<!-- Source CN PDF p.27, block 148 -->

```text
Documentation/devicetree/bindings/graph.txt
```

<!-- Source CN PDF p.27, block 149 -->

### 14.1 単一 DSI {#141-single-dsi}

<!-- Source CN PDF p.27, block 150 -->

![ソース技術図 - PDF 27](/docs/rockchip-mipi-dsi2/assets/cn-p27-figure1.webp)

<!-- Source CN PDF p.27, block 151 -->

#### 14.1.1 DSI0 {#1411-dsi0}

<!-- Source CN PDF p.27, block 152 -->

```text
&dsi0 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi0_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi: endpoint {
                    remote-endpoint = <&dsi_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi>;
            };
        };
    };
};
&mipi_dcphy0 {
    status = "okay";
};
```

<!-- Source CN PDF p.28, block 154 -->

#### 14.1.2 DSI1 {#1412-dsi1}

<!-- Source CN PDF p.28, block 155 -->

```text
&dsi1 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi1_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi1: endpoint {
                    remote-endpoint = <&dsi1_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi1_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi1>;
            };
        };
    };
};
&mipi_dcphy1 {
    status = "okay";
};
```

<!-- Source CN PDF p.29, block 157 -->

### 14.2 デュアルチャネル DSI {#142-dual-channel-dsi}

<!-- Source CN PDF p.29, block 158 -->

MODE1:

<!-- Source CN PDF p.29, block 159 -->

![ソース技術図 - PDF 29](/docs/rockchip-mipi-dsi2/assets/cn-p29-figure1.webp)

<!-- Source CN PDF p.29, block 160 -->

MODE2:

<!-- Source CN PDF p.29, block 161 -->

![ソース技術図 - PDF 29](/docs/rockchip-mipi-dsi2/assets/cn-p29-figure2.webp)

<!-- Source CN PDF p.29, block 162 -->

デュアルチャネル動作の場合は、強調表示されているプロパティに注目してください:rockchip,dual-channel = `<&dsi1>` および dsi,lanes = `<8>`; DPHY パネルの場合。 CPHY パネルのレーン数を 6 に設定します。ソースの完全な DTS 例は次のとおりです。

<!-- Source CN PDF p.29, block 163 -->

```text
&dsi0 {
    status = "okay";
    rockchip,dual-channel = <&dsi1>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi0_panel {
        status = "okay";
        compatible = "simple-panel-dsi";
        dsi,lanes = <8>;
        ...
        display-timings {
            native-mode = <&timing0>;
            timing0: timing0 {
                clock-frequency = <260000000>;
                hactive = <1440>;
                vactive = <2560>;
                hfront-porch = <150>;
                hsync-len = <30>;
                hback-porch = <60>;
                vfront-porch = <8>;
                vsync-len = <4>;
                vback-porch = <4>;
                hsync-active = <0>;
                vsync-active = <0>;
                de-active = <0>;
                pixelclk-active = <0>;
            };
        };
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi0: endpoint {
                    remote-endpoint = <&dsi0_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi0_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi0>;
            };
        };
    };
};
&dsi1 {
    status = "okay";
};
&mipi_dcphy0 {
    status = "okay";
};
&mipi_dcphy1 {
    status = "okay";
};
```

<!-- Source CN PDF p.31, block 167 -->

### 14.3 デュアルリンク DSI {#143-dual-link-dsi}

<!-- Source CN PDF p.31, block 168 -->

![ソース技術図 - PDF 31](/docs/rockchip-mipi-dsi2/assets/cn-p31-figure1.webp)

<!-- Source CN PDF p.31, block 169 -->

```text
&dsi0 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi0_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi: endpoint {
                    remote-endpoint = <&dsi_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi>;
            };
        };
    };
};
&dsi1 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi1_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi1: endpoint {
                    remote-endpoint = <&dsi1_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi1_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi1>;
            };
        };
    };
};
&mipi_dcphy0 {
    status = "okay";
};
&mipi_dcphy1 {
    status = "okay";
};
```

<!-- Source CN PDF p.33, block 173 -->

### 14.4 DSI アプリケーションのシナリオ {#144-dsi-application-scenarios}

<!-- Source CN PDF p.33, block 174 -->

#### 14.4.1 DSI + SerDer 設計 {#1441-dsi--serder-design}

<!-- Source CN PDF p.33, block 175 -->

![ソース技術図 - PDF 33](/docs/rockchip-mipi-dsi2/assets/cn-p33-figure1.webp)

<!-- Source CN PDF p.33, block 176 -->

#### 14.4.2 マルチディスプレイ構成 {#1442-multi-display-composition}

<!-- Source CN PDF p.33, block 177 -->

![ソース技術図 - PDF 33](/docs/rockchip-mipi-dsi2/assets/cn-p33-figure2.webp)

<!-- Source CN PDF p.34, block 178 -->

## 15. . DC-PHY(DC-PHY)の特長 {#15-dc-phy}

<!-- Source CN PDF p.34, block 179 -->

デフォルト構成では D-PHY を使用します。パネル構成セクションで説明したように、次の設定により C-PHY が選択されます。

<!-- Source CN PDF p.34, block 180 -->

```text
dsi0_panel: panel@0 {
    ...
    phy-c-option;
    ...
};
```

<!-- Source CN PDF p.34, block 181 -->

### 15.1 D-PHY {#151-d-phy}

<!-- Source CN PDF p.34, block 182 -->

![ソース技術図 - PDF 34](/docs/rockchip-mipi-dsi2/assets/cn-p34-figure1.webp)

<!-- Source CN PDF p.34, block 183 -->

1\。 D-PHY ではレーンあたり最大 4.5 Gbps。

<!-- Source CN PDF p.34, block 184 -->

2\。 D-PHY ポートには最大 4 つのレーンがあり、各レーンは 2 本の差動ワイヤで構成されます。

<!-- Source CN PDF p.34, block 185 -->

3\。 D はローマ数字の 500 を表します。当初、D-PHY の最大データ レートは 1G (DDR) で、対応する 500MHz クロックがありました。最新の D-PHY レートはこれらの値を超えているため、D はもはやその重要性を持っていません。

<!-- Source CN PDF p.35, block 186 -->

### 15.2 C-PHY {#152-c-phy}

<!-- Source CN PDF p.35, block 187 -->

![ソース技術図 - PDF 35](/docs/rockchip-mipi-dsi2/assets/cn-p35-figure1.webp)

<!-- Source CN PDF p.35, block 188 -->

1\。 C-PHY ではトリオあたり最大 2.0 Gsps。

<!-- Source CN PDF p.35, block 189 -->

2\。 C-PHY ポートには最大 3 つのレーンがあり、各レーンは 3 線トリオで構成されます (ソースではこれを「ツリー ワイヤ トリオ」と綴っています)。

<!-- Source CN PDF p.35, block 190 -->

3\。 C-PHY には個別のクロック レーンがありません。そのクロックは通信タイミングに組み込まれています。

<!-- Source CN PDF p.35, block 191 -->

4\。 C はチャネル制限を意味します。チャネル数は 3 に制限されています。C-PHY には 3 つのレーンがあり、それぞれが 3 線式伝送を使用します。

<!-- Source CN PDF p.35, block 192 -->

## 16.16.(日) 動的フレームレートの切換え {#16-dynamic-frame-rate-switching}

<!-- Source CN PDF p.35, block 193 -->

MIPI DSIは、120fpsと60fpsのダイナミックでシームレスなフレームレート切り替えに対応しています。詳細はRockchip_RK3588_Developer_Guide_Vsync_Adjust_CNをご覧ください。

<!-- Source CN PDF p.35, block 194 -->

![ソース技術図 - PDF 35](/docs/rockchip-mipi-dsi2/assets/cn-p35-figure2.webp)

<!-- Source CN PDF p.36, block 195 -->

## 17. . プレッシャー {#17-psr}

<!-- Source CN PDF p.36, block 196 -->

MIPI DSI が COMMAND モードで動作し、パネルに GRAM が含まれている場合、消費電力を削減するために静的フレームの表示中はホスト DSI 出力が無効になる場合があります。パネルは GRAM からそのフレームを更新し続けます。新しいフレームによって表示内容が変更されるたびに、ホストは出力を有効にし、パネルの GRAM をリフレッシュして表示を更新する必要があります。

<!-- Source CN PDF p.36, block 197 -->

![ソース技術図 — PDF 36](/docs/rockchip-mipi-dsi2/assets/cn-p36-figure1.webp)

<!-- Source CN PDF p.36, block 198 -->

## 18. . プロトコル解析 {#18-protocol-analysis}

<!-- Source CN PDF p.36, block 199 -->

### 18.1 DSI レイヤーの定義 {#181-dsi-layer-definitions}

<!-- Source CN PDF p.36, block 200 -->

![ソース技術図 — PDF 36](/assets/localized/figures/en/de47cf16672255ec1806.webp)

<!-- Source CN PDF p.37, block 201 -->

### 18.2Dオプション {#182-d-option}

<!-- Source CN PDF p.37, block 202 -->

#### 18.2.1 車線の状態とラインレベル {#1821-lane-states-and-line-levels}

<!-- Source CN PDF p.37, block 203 -->

![ソース技術図 — PDF 37](/assets/localized/figures/en/a01dafd21e7353037ab2.webp)

<!-- Source CN PDF p.37, block 204 -->

次の表に、通常の DPHY 動作中に発生する可能性のあるすべてのレーン状態を示します。

<!-- Source CN PDF p.37, block 205 -->

![ソース技術図 — PDF 37](/docs/rockchip-mipi-dsi2/assets/cn-p37-figure2.webp)

元の図の編集可能な転写:

| 州 | Dp-Line | Dnライン | HSバースト | LPコントロール | LPエスケープ |
|---|---|---|---|---|---|
| HS-0 | HS 低 | HSハイ | ディファレンシャル-0 | N/A (1) | N/A (1) |
| HS-1 | HSハイ | HS 低 | ディファレンシャル-1 | N/A (1) | N/A (1) |
| LP-00 | 低LP | 低LP | N/A | 橋 | 宇宙 |
| LP-01 | 低LP | LP 高 | N/A | HS-リクエスト | マーク-0 |
| LP-10 | LP 高 | 低LP | N/A | LP-リクエスト | マーク-1 |
| LP-11 | LP 高 | LP 高 | N/A | 停止 | N/A (2) |

(1) 高速伝送中、低電力受信機は LP-00 を監視します。 (2) エスケープ モード中の LP-11 はラインを停止に戻します (コントロール モード LP-11)。

<!-- Source CN PDF p.38, block 206 -->

#### 18.2.2 グローバル操作フロー図 {#1822-global-operation-flow-diagram}

<!-- Source CN PDF p.38, block 207 -->

![ソース技術図 - PDF 38](/docs/rockchip-mipi-dsi2/assets/cn-p38-figure1.webp)

<!-- Source CN PDF p.38, block 208 -->

DSI データ レーンは、次の 3 つのモードに入ることができます。

<!-- Source CN PDF p.38, block 209 -->

1\。エスケープ モード (このモードでは Dp0/Dn0 のみが動作します)。

<!-- Source CN PDF p.38, block 210 -->

. . バスのターンアラウンドリクエスト(Dp0/Dn0のみこのモードで動作します)。

<!-- Source CN PDF p.38, block 211 -->

3\。高速データ伝送。

<!-- Source CN PDF p.38, block 212 -->

これらのモードとそのエントリ シーケンスは以下で定義されます。

<!-- Source CN PDF p.38, block 213 -->

![ソース技術図 - PDF 38](/docs/rockchip-mipi-dsi2/assets/cn-p38-figure2.webp)

元の図の編集可能な転写:

| モード | エントリー | 終了 |
|---|---|---|
| エスケープモード | LP-11 → LP-10 → LP-00 → LP-01 → LP-00 | LP-00 → LP-10 → LP-11 (Mark-1) |
| 高速データ伝送 | LP-11 → LP-01 → LP-00 → HS-0 | （HS-0またはHS-1）→LP-11 |
| バス折り返しリクエスト | LP-11 → LP-10 → LP-00 → LP-10 → LP-00 | ハイゼット |

<!-- Source CN PDF p.38, block 214 -->

##### 18.2.2.1 エスケープモード {#18221-escape-modes}

<!-- Source CN PDF p.38, block 215 -->

データ レーンが LP モードで動作している間、データ レーン 0 はエスケープ モードに使用されます。 LP-11→LP-10→LP-00→LP-01→LP-00を通じてエスケープモードに入り、LP-00→LP-10→LP-11を通じて終了します。

<!-- Source CN PDF p.39, block 216 -->

![ソース技術図 — PDF 39](/docs/rockchip-mipi-dsi2/assets/cn-p39-figure1.webp)

<!-- Source CN PDF p.39, block 217 -->

###### 18.2.2.1.1 エスケープコマンド {#182211-escape-commands}

<!-- Source CN PDF p.39, block 218 -->

データ レーンがエスケープ モードに入ると、トランスミッターは要求されたアクションを示す 8 ビットのエスケープ コマンドを送信します。コマンドは以下にリストされています。

<!-- Source CN PDF p.39, block 219 -->

![ソース技術図 — PDF 39](/docs/rockchip-mipi-dsi2/assets/cn-p39-figure2.webp)

元の図の編集可能な転写:

| エスケープコマンド | タイプ | 最初→最後のビットを送信 | DN | D0 |
|---|---|---|---|---|
| 低電力データ送信 | モード | 1110 0001 b | - | X |
| 超低電力モード | モード | 0001 1110 b | X | X |
| 未定義-1 (1) | モード | 1001 1111 b | - | - |
| 未定義-2 (1) | モード | 1101 1110 b | - | - |
| リモートアプリケーションのリセット | トリガー | 0110 0010 b | - | X |
| 了承する | トリガー | 0010 0001 b | - | X |
| 不明-5 (1) | トリガー | 1010 0000 b | - | - |

(1) この Escape コマンドはディスプレイ モジュールには実装されていません。 n=1; X = サポートされています。 -= サポートされていません。

<!-- Source CN PDF p.39, block 220 -->

###### 18.2.2.1.2 LPDT {#182212-lpdt}

<!-- Source CN PDF p.39, block 221 -->

レーンがエスケープ モードに入り、低電力データ送信 (LPDT) シーケンスをディスプレイ モジュールに送信した後、SoC MIPI DSI TX は LPDT モードでデータを送信できるようになります。これは通常、初期化シーケンスが MIPI 表示モジュールにダウンロードされる方法です。

<!-- Source CN PDF p.40, block 222 -->

![ソース技術図 - PDF 40](/docs/rockchip-mipi-dsi2/assets/cn-p40-figure1.webp)

<!-- Source CN PDF p.40, block 223 -->

次のオシロスコープのキャプチャは、LPDT を示しています。

<!-- Source CN PDF p.40, block 224 -->

![ソース技術図 - PDF 40](/docs/rockchip-mipi-dsi2/assets/cn-p40-figure2.webp)

<!-- Source CN PDF p.41, block 225 -->

###### 18.2.2.1.3 ULPS {#182213-ulps}

<!-- Source CN PDF p.41, block 226 -->

![ソース技術図 - PDF 41](/docs/rockchip-mipi-dsi2/assets/cn-p41-figure1.webp)

<!-- Source CN PDF p.41, block 227 -->

##### 18.2.2.2 HSDT {#18222-hsdt}

<!-- Source CN PDF p.41, block 228 -->

DPHY クロック レーンが高速クロック モードで動作すると、ディスプレイ モジュールは高速データ送信を開始できます。すべてのデータ レーンは同時にこのモードに入りますが、同時に終了する必要はありません。エントリーシーケンスは次のとおりです。

<!-- Source CN PDF p.41, block 229 -->

LP-11 -> LP-01 -> LP-00 -> HS-0 -> SoT(0001_1101)。

<!-- Source CN PDF p.41, block 230 -->

```text
1. Start: LP-11
2. HS-Request: LP-01
3. HS-Settle: LP-00 -> HS-0 (RX: Lane Termination Enable)
4. Rx Synchronization: SoT(0001_1101)
5. End: High-Speed Data Transmission (HSDT) - Ready to receive High-Speed Data Load
```

<!-- Source CN PDF p.41, block 231 -->

高速データ送信を終了するには、最後のペイロード データの直後に差動状態を反転し、その状態を Ths-trail の間保持します。

<!-- Source CN PDF p.41, block 232 -->

![ソース技術図 - PDF 41](/docs/rockchip-mipi-dsi2/assets/cn-p41-figure2.webp)

<!-- Source CN PDF p.41, block 233 -->

次のオシロスコープのキャプチャは HSDT を示しています。

<!-- Source CN PDF p.42, block 234 -->

![ソース技術図 — PDF 42](/docs/rockchip-mipi-dsi2/assets/cn-p42-figure1.webp)

<!-- Source CN PDF p.42, block 235 -->

##### 18.2.2.3 BTA {#18223-bta}

<!-- Source CN PDF p.42, block 236 -->

ディスプレイ モジュールから情報を取得するために、最初の SoC DPHY データ レーンはバス ターンアラウンドを実行します。以下に手順を示します。

<!-- Source CN PDF p.42, block 237 -->

![ソース技術図 — PDF 42](/docs/rockchip-mipi-dsi2/assets/cn-p42-figure2.webp)

元の図の編集可能な転写:

BTA 手順: MCU は LP-11 から開始し、LP-11 → LP-10 → LP-00 → LP-10 → LP-00 とターンアラウンドを要求します。モジュールが D0P/N を駆動するのを待ち、その後、それらのレーン (High-Z) の駆動を停止します。モジュールは、LP-00 → LP-10 → LP-11 を経て、Stop に入ります。

<!-- Source CN PDF p.42, block 238 -->

次のオシロスコープのキャプチャは、HSDT 中にディスプレイ モジュールから読み戻しているときの BTA を示しています。

<!-- Source CN PDF p.43, block 239 -->

![ソース技術図 - PDF 43](/docs/rockchip-mipi-dsi2/assets/cn-p43-figure1.webp)

<!-- Source CN PDF p.43, block 240 -->

#### 18.2.3 エンディアンポリシー {#1823-endian-policy}

<!-- Source CN PDF p.43, block 241 -->

LP と HS の両方のデータ送信では、データは長いパケットと短いパケットにパッケージ化され、ディスプレイ モジュールに送信されます。

<!-- Source CN PDF p.43, block 242 -->

##### 18.2.3.1 スパ {#18231-spa}

<!-- Source CN PDF p.43, block 243 -->

![ソース技術図 - PDF 43](/docs/rockchip-mipi-dsi2/assets/cn-p43-figure2.webp)

<!-- Source CN PDF p.43, block 244 -->

例:

<!-- Source CN PDF p.43, block 245 -->

![ソース技術図 - PDF 43](/docs/rockchip-mipi-dsi2/assets/cn-p43-figure3.webp)

<!-- Source CN PDF p.44, block 246 -->

###### 18.2.3.1.1 LPDT-SPa {#182311-lpdt-spa}

<!-- Source CN PDF p.44, block 247 -->

次のオシロスコープのキャプチャは、LPDT モードでディスプレイ モジュールに送信された上記の SPa を示しています。

<!-- Source CN PDF p.44, block 248 -->

![ソース技術図 - PDF 44](/docs/rockchip-mipi-dsi2/assets/cn-p44-figure1.webp)

<!-- Source CN PDF p.44, block 249 -->

###### 18.2.3.1.2 HSDT-SPa {#182312-hsdt-spa}

<!-- Source CN PDF p.44, block 250 -->

次のオシロスコープのキャプチャは、HSDT モードでディスプレイ モジュールに送信された上記の SPa を示しています。

<!-- Source CN PDF p.44, block 251 -->

![ソース技術図 - PDF 44](/docs/rockchip-mipi-dsi2/assets/cn-p44-figure2.webp)

<!-- Source CN PDF p.45, block 252 -->

##### 18.2.3.2LPa {#18232-lpa}

<!-- Source CN PDF p.45, block 253 -->

![ソース技術図 - PDF 45](/docs/rockchip-mipi-dsi2/assets/cn-p45-figure1.webp)

<!-- Source CN PDF p.45, block 254 -->

例:

<!-- Source CN PDF p.45, block 255 -->

![ソース技術図 - PDF 45](/docs/rockchip-mipi-dsi2/assets/cn-p45-figure2.webp)

<!-- Source CN PDF p.46, block 256 -->

###### 18.2.3.2.1 LPDT-LPa {#182321-lpdt-lpa}

<!-- Source CN PDF p.46, block 257 -->

次のオシロスコープのキャプチャは、LPDT モードでディスプレイ モジュールに送信された上記の LPa を示しています。

<!-- Source CN PDF p.46, block 258 -->

![ソース技術図 - PDF 46](/docs/rockchip-mipi-dsi2/assets/cn-p46-figure1.webp)

<!-- Source CN PDF p.46, block 259 -->

###### 18.2.3.2.2 HSDT-LPa {#182322-hsdt-lpa}

<!-- Source CN PDF p.46, block 260 -->

次のオシロスコープのキャプチャは、HSDT モードでディスプレイ モジュールに送信された上記の LPa を示しています。

<!-- Source CN PDF p.46, block 261 -->

![ソース技術図 - PDF 46](/docs/rockchip-mipi-dsi2/assets/cn-p46-figure2.webp)

<!-- Source CN PDF p.46, block 262 -->

##### 18.2.3.3 DI {#18233-di}

<!-- Source CN PDF p.46, block 263 -->

SPa と LPa には両方とも、パケットが長いか短いかを判断するデータ識別 (DI) が含まれています。 DI はパケット ヘッダーに属し、次の 2 つの部分で構成されます。

<!-- Source CN PDF p.47, block 264 -->

![ソース技術図 — PDF 47](/docs/rockchip-mipi-dsi2/assets/cn-p47-figure1.webp)

元の図の編集可能な転写:

| DIフィールド | ビット | 幅 |
|---|---|---|
| VC（バーチャルチャンネル） | DI[7:6] | 2 |
| DT (データ型) | DI[5:0] | 6 |

<!-- Source CN PDF p.47, block 265 -->

現在 MIPI プロトコルで定義されているほとんどのデータ型を以下に示します。

<!-- Source CN PDF p.48, block 266 -->

![ソース技術図 - PDF 48](/docs/rockchip-mipi-dsi2/assets/cn-p48-figure1.webp)

元の図の編集可能な転写:

| データ型(16進数) | バイナリ | 説明 | パケットサイズ |
| --- | --- | --- | --- |
| 0x01 | 00 0001 | 同期イベント：V同期開始 | ショート |
| 0x11 | 01 0001 | 同期イベント：V同期終了 | ショート |
| 0x21 | 10 0001 | 同期イベント：H 同期開始 | ショート |
| 0x31 | 11 0001 | 同期イベント：H 同期終了 | ショート |
| 0x07 | 00 0111 | 圧縮モードコマンド | ショート |
| 0x08 | 00 1000 | 送信終了パケット (EoTp) | ショート |
| 0x02 | 00 0010 | カラーモード(CM)オフコマンド | ショート |
| 0x12 | 01 0010 | カラーモード（CM）オンコマンド | ショート |
| 0x22 | 10 0010 | ペリフェラルコマンドのシャットダウン | ショート |
| 0x32 | 11 0010 | 周辺機器コマンドをオンにする | ショート |
| 0x03 | 00 0011 | 汎用の短い WRITE、パラメータなし | ショート |
| 0x13 | 01 0011 | Generic Short WRITE、1 パラメータ | ショート |
| 0x23 | 10 0011 | Generic Short WRITE、2 パラメータ | ショート |
| 0x04 | 00 0100 | 汎用 READ、パラメータなし | ショート |
| 0x14 | 01 0100 | 汎用 READ、1 パラメータ | ショート |
| 0x24 | 10 0100 | 汎用 READ、2 パラメータ | ショート |
| 0x05 | 00 0101 | DCS ショート WRITE、パラメータなし | ショート |
| 0x15 | 01 0101 | DCSショートWRITE、1パラメータ | ショート |
| 0x06 | 00 0110 | DCS 読み取り、パラメータなし | ショート |
| 0x16 | 01 0110 | 実行キュー | ショート |
| 0x37 | 11 0111 | 最大返信パケット サイズの設定 | ショート |
| 0x27 | 10 0111 | スクランブルモードコマンド | ショート |
| 0x09 | 00 1001 | ヌルパケット、データなし | ロング |
| 0x19 | 01 1001 | ブランキングパケット、データなし | ロング |
| 0x29 | 10 1001 | 汎用ロングライト | ロング |
| 0x39 | 11 1001 | DCS の長い書き込み/ write_LUT コマンドパケット | ロング |
| 0x0A | 00 1010 | ピクチャーパラメータセット | ロング |
| 0x0B | 00 1011 | 圧縮ピクセルストリーム | ロング |
| 0x0C | 00 1100 | 緩やかにパックされたピクセル ストリーム、20 ビット YCbCr、4:2:2 フォーマット | ロング |

<!-- Source CN PDF p.49, block 267 -->

#### 18.2.4 ビデオモードインターフェイスのタイミング {#1824-video-mode-interface-timing}

<!-- Source CN PDF p.49, block 268 -->

##### 18.2.4.1 垂直表示タイミング（ビデオモード） {#18241-vertical-display-timing-video-mode}

<!-- Source CN PDF p.49, block 269 -->

![ソース技術図 - PDF 49](/docs/rockchip-mipi-dsi2/assets/cn-p49-figure1.webp)

<!-- Source CN PDF p.49, block 270 -->

##### 18.2.4.2 水平表示タイミング（ビデオモード） {#18242-horizontal-display-timing-video-mode}

<!-- Source CN PDF p.49, block 271 -->

![ソース技術図 - PDF 49](/docs/rockchip-mipi-dsi2/assets/cn-p49-figure2.webp)

<!-- Source CN PDF p.50, block 272 -->

##### 18.2.4.3 同期パルスを使用した非バーストモード {#18243-non-burst-mode-with-sync-pulses}

<!-- Source CN PDF p.50, block 273 -->

![ソース技術図 — PDF 50](/docs/rockchip-mipi-dsi2/assets/cn-p50-figure1.webp)

<!-- Source CN PDF p.50, block 274 -->

次のオシロスコープのキャプチャは、非バースト同期パルス動作を示しています。

<!-- Source CN PDF p.50, block 275 -->

![ソース技術図 — PDF 50](/docs/rockchip-mipi-dsi2/assets/cn-p50-figure2.webp)

<!-- Source CN PDF p.51, block 276 -->

##### 18.2.4.4 バーストモード {#18244-burst-mode}

<!-- Source CN PDF p.51, block 277 -->

![ソース技術図 — PDF 51](/docs/rockchip-mipi-dsi2/assets/cn-p51-figure1.webp)

<!-- Source CN PDF p.51, block 278 -->

次のオシロスコープのキャプチャは、ビデオ バースト動作を示しています。

<!-- Source CN PDF p.51, block 279 -->

![ソース技術図 — PDF 51](/docs/rockchip-mipi-dsi2/assets/cn-p51-figure2.webp)

<!-- Source CN PDF p.52, block 280 -->

## 19. . 共通の問題 {#19-common-issues}

<!-- Source CN PDF p.52, block 281 -->

### 19.1 VOP タイミングとコネクタ情報の検査 {#191-inspecting-vop-timing-and-connector-information}

<!-- Source CN PDF p.52, block 282 -->

```text
console:/ # cat /d/dri/0/summary
Video Port0: DISABLED
Video Port1: DISABLED
Video Port2: DISABLED
Video Port3: ACTIVE
    Connector: DSI-2
        bus_format[100a]: RGB888_1X24
        overlay_mode[0] output_mode[0] color_space[0]
    Display mode: 1080x1920p60
        clk[132000] real_clk[132000] type[48] flag[a]
        H: 1080 1095 1099 1129
        V: 1920 1935 1937 1952
    Cluster3-win0: ACTIVE
        win_id: 6
        format: AB24 little-endian (0x34324241) SDR[0] color_space[0] glb_alpha[0xff]
        rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
        csc: y2r[0] r2y[0] csc mode[0]
        zpos: 0
        src: pos[0, 0] rect[1080 x 1920]
        dst: pos[0, 0] rect[1080 x 1920]
        buf[0]: addr: 0x000000000376e000 pitch: 4352 offset: 0
```

<!-- Source CN PDF p.52, block 283 -->

### 19.2 DSI2クロックツリーの見解 {#192-inspecting-the-dsi2-clock-tree}

<!-- Source CN PDF p.52, block 284 -->

MIPI が DSC なしで動作する場合、そのインターフェイスはクロック サイクルごとに 4 ピクセルを転送します。クロックは次の条件を満たす必要があります。

<!-- Source CN PDF p.52, block 285 -->

video_timing_pixel_rate / 4 = mipi_pixel_clock × K = dclk_out × K = dclk_core

<!-- Source CN PDF p.52, block 286 -->

MIPI が DSC で動作する場合、クロックは次の条件を満たす必要があります。

<!-- Source CN PDF p.52, block 287 -->

mipi_pixel_clock = cds_clk / 2

<!-- Source CN PDF p.52, block 288 -->

注: デフォルトでは K = 1 です。デュアルチャネル MIPI 表示モードの場合は K = 2。

<!-- Source CN PDF p.52, block 289 -->

```text
console:/ # cat /d/clk/clk_summary | grep vop
    clk_vop_pmu 0 0 0 24000000 0 0 50000
          dclk_vop3 1 2 0 33000000 0 0 50000
          dclk_vop1_src 0 1 0 594000000 0 0 50000
             dclk_vop1 0 1 0 594000000 0 0 50000
          dclk_vop0_src 0 1 0 594000000 0 0 50000
             dclk_vop0 0 1 0 594000000 0 0 50000
             aclk_vop_low_root 1 1 0 396000000 0 0 50000
             hclk_vop_root 2 4 0 198000000 0 0 50000
                hclk_vop 1 3 0 198000000 0 0 50000
          aclk_vop_root 1 1 0 500000000 0 0 50000
             aclk_vop_doby 0 0 0 500000000 0 0 50000
             aclk_vop_sub_src 1 1 0 500000000 0 0 50000
                aclk_vop 1 4 0 500000000 0 0 50000
             pclk_vop_root 3 5 0 100000000 0 0 50000
          dclk_vop2_src 1 1 0 148500000 0 0 50000
             dclk_vop2 1 2 0 148500000 0 0 50000
console:/ # cat /d/clk/clk_summary | grep dsi
                pclk_dsihost1 1 2 0 100000000 0 0 50000
                pclk_dsihost0 1 2 0 100000000 0 0 50000
    clk_dsihost1 1 2 0 351000000 0 0 50000
    clk_dsihost0 1 2 0 351000000 0 0 50000
console:/ # cat /d/clk/clk_summary | grep mipi
          mipi1_clk_src 0 0 0 33000000 0 0 50000
             mipi1_pixclk 0 0 0 33000000 0 0 50000
          mipi0_clk_src 0 0 0 148500000 0 0 50000
             mipi0_pixclk 0 0 0 148500000 0 0 50000
    clk_usbdpphy_mipidcpphy_ref 5 5 0 24000000 0 0 50000
    clk_mipi_camaraout_m4 0 0 0 24000000 0 0 50000
    clk_mipi_camaraout_m3 0 0 0 24000000 0 0 50000
    clk_mipi_camaraout_m2 0 0 0 24000000 0 0 50000
    clk_mipi_camaraout_m0 0 0 0 24000000 0 0 50000
          clk_mipi_camaraout_m1 0 0 0 37125000 0 0 50000
                pclk_mipi_dcphy1 1 1 0 100000000 0 0 50000
                pclk_mipi_dcphy0 1 1 0 100000000 0 0 50000
console:/ #
```

<!-- Source CN PDF p.53, block 291 -->

### 19.3 設定された DSI レーン レートの検査 {#193-inspecting-the-configured-dsi-lane-rate}

<!-- Source CN PDF p.53, block 292 -->

DSI レーン レートを指定するには 2 つの方法があります。 1 つはドライバーの自動計算です。

<!-- Source CN PDF p.53, block 293 -->

```text
dmesg | grep dsi
[ 77.369812] dw-mipi-dsi2 fde20000.dsi: [drm:dw_mipi_dsi2_encoder_enable] final DSI-Link
bandwidth: 879 x 4 Mbps
```

<!-- Source CN PDF p.53, block 294 -->

もう 1 つは、このプロパティを使用して手動で指定することです。

<!-- Source CN PDF p.53, block 295 -->

```text
&dsi0 {
    ...
    rockchip,lane-rate = <1000>;
    ...
}
```

<!-- Source CN PDF p.54, block 296 -->

### 19.4 MIPI DSI2 HOST には内部カラーバー機能はありません。これらのコマンドで VOP2 色のバーを使用 {#194-mipi-dsi2-host-has-no-internal-color-bar-function-use-vop2-color-bars-with-these-commands}

<!-- Source CN PDF p.54, block 297 -->

表示ルートに適切なコマンドを選択します。

<!-- Source CN PDF p.54, block 298 -->

#### 19.4.1 RK3588 {#1941-rk3588}

<!-- Source CN PDF p.54, block 299 -->

```text
vp0:
io -4 0xfdd90c08 0x1 && io -4 0xfdd90000 0xffffffff
vp1:
io -4 0xfdd90d08 0x1 && io -4 0xfdd90000 0xffffffff
vp2:
io -4 0xfdd90e08 0x1 && io -4 0xfdd90000 0xffffffff
vp3:
io -4 0xfdd90f08 0x1 && io -4 0xfdd90000 0xffffffff
```

<!-- Source CN PDF p.54, block 300 -->

#### 19.4.2 RK3576 {#1942-rk3576}

<!-- Source CN PDF p.54, block 301 -->

```text
vp0:
io -4 0x27d00c08 0x1 && io -4 0x27d00000 0xffffffff
vp1:
io -4 0x27d00d08 0x1 && io -4 0x27d00000 0xffffffff
vp2:
io -4 0x27d00e08 0x1 && io -4 0x27d00000 0xffffffff
```

<!-- Source CN PDF p.54, block 302 -->

### 19.5 表示出力が異常なときMIPI DSI2-panelの通信を点検して下さい {#195-checking-mipi-dsi2panel-communication-when-display-output-is-abnormal}

<!-- Source CN PDF p.54, block 303 -->

U ブート:

<!-- Source CN PDF p.54, block 304 -->

```text
--- a/drivers/video/drm/rockchip_panel.c
+++ b/drivers/video/drm/rockchip_panel.c
@@ -260,6 +260,7 @@ static void panel_simple_prepare(struct rockchip_panel *panel)
    struct rockchip_panel_priv *priv = dev_get_priv(panel->dev);
    struct mipi_dsi_device *dsi = dev_get_parent_platdata(panel->dev);
    int ret;
+ u8 mode;
    if (priv->prepared)
        return;
@@ -285,6 +286,8 @@ static void panel_simple_prepare(struct rockchip_panel *panel)
    if (plat->delay.init)
        mdelay(plat->delay.init);
+ mipi_dsi_dcs_get_power_mode(dsi, &mode);
+ printf("===>mode: 0x%x\n", mode);
    if (plat->on_cmds) {
        if (priv->cmd_type == CMD_TYPE_SPI)
            ret = rockchip_panel_send_spi_cmds(panel->state,
@@ -298,6 +301,8 @@ static void panel_simple_prepare(struct rockchip_panel *panel)
            printf("failed to send on cmds: %d\n", ret);
    }
+ mipi_dsi_dcs_get_power_mode(dsi, &mode);
+ printf("===>mode: 0x%x\n", mode);
    priv->prepared = true;
 }
```

<!-- Source CN PDF p.55, block 306 -->

カーネル:

<!-- Source CN PDF p.55, block 307 -->

```text
--- a/drivers/gpu/drm/panel/panel-simple.c
+++ b/drivers/gpu/drm/panel/panel-simple.c
@@ -506,6 +506,7 @@ static int panel_simple_prepare(struct drm_panel *panel)
    unsigned int delay;
    int err;
    int hpd_asserted;
+ u8 mode;
    if (p->prepared)
        return 0;
@@ -554,6 +555,8 @@ static int panel_simple_prepare(struct drm_panel *panel)
        }
    }
+ mipi_dsi_dcs_get_power_mode(p->dsi, &mode);
+ printk("===>mode: 0x%x\n", mode);
    if (p->desc->init_seq)
        if (p->dsi)
            panel_simple_xfer_dsi_cmd_seq(p, p->desc->init_seq);
@@ -561,6 +564,9 @@ static int panel_simple_prepare(struct drm_panel *panel)
    if (p->desc->delay.init)
        msleep(p->desc->delay.init);
+ mipi_dsi_dcs_get_power_mode(p->dsi, &mode);
+ printk("===>mode: 0x%x\n", mode);
+
    p->prepared = true;
    return 0;
```

<!-- Source CN PDF p.55, block 308 -->

通常の通信では次のメッセージが生成されます。それ以外の場合は、パネルのタイミングをチェックし、パネルの準備が整っていることを確認します。

<!-- Source CN PDF p.56, block 309 -->

```text
===> mode: 0x8
===> mode: 0x9c
```

<!-- Source CN PDF p.56, block 310 -->

#### 19.5.1 2 get_power_mode の読まれたバックの波形 {#1951-two-get_power_mode-readback-waveforms}

<!-- Source CN PDF p.56, block 311 -->

##### 19.5.1.1 通常のパネル応答 0x08 (0x11 と 0x29 は送信されません) {#19511-normal-panel-response-0x08-0x11-and-0x29-not-sent}

<!-- Source CN PDF p.56, block 312 -->

![ソース技術図 - PDF 56](/docs/rockchip-mipi-dsi2/assets/cn-p56-figure1.webp)

<!-- Source CN PDF p.57, block 313 -->

##### 19.5.1.2 通常のパネル応答 0x9c (0x11 と 0x29 は送信済み) {#19512-normal-panel-response-0x9c-0x11-and-0x29-already-sent}

<!-- Source CN PDF p.57, block 314 -->

![ソース技術図 - PDF 57](/docs/rockchip-mipi-dsi2/assets/cn-p57-figure1.webp)

<!-- Source CN PDF p.57, block 315 -->

### 19.6 DRM ドライバーがバインドされない {#196-drm-driver-does-not-bind}

<!-- Source CN PDF p.57, block 316 -->

このコマンドを使用して、コンポーネントのバインドに失敗したかどうかを確認します。たとえば、DP PHY を無効にすると、DP がバインドできなくなる可能性があります。

<!-- Source CN PDF p.57, block 317 -->

```text
/sys/kernel/debug/device_component/display-subsystem <
master name status
-------------------------------------------------------------
display-subsystem bound
device name status
-------------------------------------------------------------
fdd90000.vop bound
fde20000.dsi bound
fde30000.dsi bound
fde50000.dp bound
```

<!-- Source CN PDF p.57, block 318 -->

### 19.7 バックライトドライバープローブの障害 {#197-backlight-driver-probe-failure}

<!-- Source CN PDF p.57, block 319 -->

```text
console:/ # dmesg | grep backlight
[ 3.164274] pwm-backlight: probe of backlight failed with error -16
```

<!-- Source CN PDF p.58, block 320 -->

### 19.8 コマンドモード表示モジュール用の TE の設定 {#198-configuring-te-for-a-command-mode-display-module}

<!-- Source CN PDF p.58, block 321 -->

涙を防ぐため、ディスプレイコントローラのリフレッシュレートは、ディスプレイモジュールがGRAMから画像を読み取り速度に一致する必要があります。 RK3588とRK3576は、ディスプレイモジュールからの外部TEフィードバックのみをサポートします。

<!-- Source CN PDF p.58, block 322 -->

#### 19.8.1 ハードウェア TE {#1981-hardware-te}

<!-- Source CN PDF p.58, block 323 -->

MIPI DSI には、TE として多重化できる専用ピンがあります。

<!-- Source CN PDF p.58, block 324 -->

```text
&dsi0 {
    ...
    /* 显示模组TE信号连接到MIPI_TE0 */
    pinctrl-names = "default";
    pinctrl-0 = <&mipi_te0>;
    ...
};
&dsi1 {
    ...
    /* 显示模组TE信号连接到MIPI_TE1，only RK3588 support dsi1 */
    pinctrl-names = "default";
    pinctrl-0 = <&mipi_te1>;
    ...
};
```

<!-- Source CN PDF p.58, block 325 -->

#### 19.8.2 ソフトウェア TE {#1982-software-te}

<!-- Source CN PDF p.58, block 326 -->

ハードウェア TE ピンが別の機能に使用されている場合、別の空き GPIO が入力として機能し、ディスプレイ システムに TE 割り込みを通知できます。

<!-- Source CN PDF p.58, block 327 -->

```text
&dsi0 {
    status = "okay";
    te-gpios = <&gpio0 RK_PC4 GPIO_ACTIVE_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&lcd_te_gpio>;
};
```

<!-- Source CN PDF p.58, block 328 -->

次のキャプチャは、ディスプレイ モジュールの TE 周波数と一致する MIPI DSI データ フィールド レートを示しています。

<!-- Source CN PDF p.59, block 329 -->

![ソース技術図 - PDF 59](/docs/rockchip-mipi-dsi2/assets/cn-p59-figure1.webp)

<!-- Source CN PDF p.59, block 330 -->

### 19.9 デュアルチャネル MIPI のマスター/スレーブの順序を逆転する {#199-reversing-masterslave-order-for-dual-channel-mipi}

<!-- Source CN PDF p.59, block 331 -->

ハードウェア設計で 2 つの MIPI ポートが逆になっている場合は、次の構成を使用してソフトウェアで順序を修正します。

<!-- Source CN PDF p.59, block 332 -->

```text
&dsi0 {
    ...
    rockchip,data-swap;
    rockchip,dual-channel = <&dsi1>;
    ...
};
&dsi1 {
    status = "okay";
};
```

<!-- Source CN PDF p.59, block 333 -->

### 19.10 デバッグノード {#1910-debug-nodes}

<!-- Source CN PDF p.59, block 334 -->

MIPI DSI 信号テストでは信号調整が必要な場合があります。関連するデバッグ ノード パスは次のとおりです。

<!-- Source CN PDF p.59, block 335 -->

```text
dcphy0：
cd /sys/devices/platform/feda0000.phy/
dcphy1：
cd /sys/devices/platform/fedb0000.phy/
```

<!-- Source CN PDF p.60, block 336 -->

#### 19.10.1パッチ {#19101-patch}

<!-- Source CN PDF p.60, block 337 -->

```diff
diff --git a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
index cd6b615228d9..26bb1d030d08 100644
--- a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
@@ -219,6 +219,25 @@
 #define RX_S0D3_DESKEW_CON4 (0xF50)
 #define RX_S0D3_ADI_STAT0 (0XFEC)
 #define MIPI_DCPHY_MAX_REGISGER RX_S0D3_ADI_STAT0
+#define REG_400M_MASK GENMASK(6, 4)
+#define REG_400M(x) UPDATE(x, 6, 4)
+#define REG_645M_MASK GENMASK(2, 0)
+#define REG_645M(x) UPDATE(x, 2, 0)
+
+#define BIAS_CON4 0x0010
+#define I_MUX_SEL_MASK GENMASK(6, 5)
+#define I_MUX_SEL(x) UPDATE(x, 6, 5)
+#define CAP_PEAKING_MASK GENMASK(14, 8)
+#define RES_UP_MASK GENMASK(7, 4)
+#define RES_UP(x) UPDATE(x, 7, 4)
+#define RES_DN_MASK GENMASK(3, 0)
+#define RES_DN(x) UPDATE(x, 3, 0)
+#define T_HS_ZERO_MASK GENMASK(15, 8)
+#define T_HS_PREPARE_MASK GENMASK(7, 0)
+#define T_HS_EXIT_MASK GENMASK(15, 8)
+#define T_HS_TRAIL_MASK GENMASK(7, 0)
+#define T_TA_GET_MASK GENMASK(7, 4)
+#define T_TA_GO_MASK GENMASK(3, 0)
 struct samsung_mipi_dphy_timing {
    unsigned int max_lane_mbps;
@@ -1780,10 +1799,10 @@ static struct v4l2_subdev *get_remote_sensor(struct v4l2_subdev *sd);
 static int samsung_mipi_dcphy_power_on(struct phy *phy)
 {
    struct samsung_mipi_dcphy *samsung = phy_get_drvdata(phy);
- enum phy_mode mode = phy_get_mode(phy);
    int on = 0;
    struct v4l2_subdev *sensor_sd = NULL;
+ samsung->mode = phy_get_mode(phy);
    pm_runtime_get_sync(samsung->dev);
    reset_control_assert(samsung->apb_rst);
    udelay(1);
@@ -1801,7 +1820,7 @@ static int samsung_mipi_dcphy_power_on(struct phy *phy)
                     RKMODULE_SET_QUICK_STREAM, &on);
    }
- switch (mode) {
+ switch (samsung->mode) {
    case PHY_MODE_MIPI_DPHY:
        samsung_mipi_dphy_power_on(samsung);
        break;
@@ -2381,6 +2400,467 @@ static const struct regmap_config samsung_mipi_dcphy_regmap_config = {
    .max_register = MIPI_DCPHY_MAX_REGISGER,
 };
+static ssize_t
+reg_645m_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, BIAS_CON2, &val);
+ level = (val & REG_645M_MASK) >> 4;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+reg_645m_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 7)
+ val = 7;
+
+ regmap_update_bits(samsung->regmap, BIAS_CON2, REG_645M_MASK, REG_645M(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(reg_645m);
+
+static ssize_t
+reg_400m_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, BIAS_CON2, &val);
+ level = (val & REG_400M_MASK) >> 4;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+reg_400m_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 7)
+ val = 7;
+
+ regmap_update_bits(samsung->regmap, BIAS_CON2, REG_400M_MASK, REG_400M(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(reg_400m);
+
+static ssize_t
+cap_peaking_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, COMBO_MD0_ANA_CON0, &val);
+ level = (val & CAP_PEAKING_MASK) >> 12;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+cap_peaking_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 7)
+ val = 7;
+
+ regmap_update_bits(samsung->regmap, DPHY_MC_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+
+ return count;
+}
+static DEVICE_ATTR_RW(cap_peaking);
+
+static ssize_t
+res_up_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, COMBO_MD0_ANA_CON0, &val);
+ level = (val & RES_UP_MASK) >> 4;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+res_up_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 15)
+ val = 15;
+
+ regmap_update_bits(samsung->regmap, DPHY_MC_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD0_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD1_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD2_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, DPHY_MD3_ANA_CON0, RES_UP_MASK, RES_UP(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(res_up);
+
+static ssize_t
+res_dn_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, COMBO_MD0_ANA_CON0, &val);
+ level = (val & RES_DN_MASK);
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+res_dn_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 15)
+ val = 15;
+
+ regmap_update_bits(samsung->regmap, DPHY_MC_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD0_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD1_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD2_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, DPHY_MD3_ANA_CON0, RES_DN_MASK, RES_DN(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(res_dn);
+
+static ssize_t
+output_voltage_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, BIAS_CON4, &val);
+ level = (val & I_MUX_SEL_MASK) >> 5;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+output_voltage_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 3)
+ val = 3;
+
+ regmap_update_bits(samsung->regmap, BIAS_CON4,
+ I_MUX_SEL_MASK, I_MUX_SEL(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(output_voltage);
+
+static ssize_t
+hs_exit_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_exit;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON2, &val);
+ hs_exit = (val & GENMASK(15, 8)) >> 8;
+
+ return sprintf(buf, "%d\n", hs_exit);
+
+}
+
+static ssize_t hs_exit_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_exit;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_exit = T_HS_EXIT(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_exit);
+
+static ssize_t
+hs_trail_or_post_3_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_trail;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON2, &val);
+ hs_trail = val & GENMASK(7, 0);
+
+ return sprintf(buf, "%d\n", hs_trail);
+
+}
+
+static ssize_t hs_trail_or_post_3_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_trail;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_trail = T_HS_TRAIL(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_trail_or_post_3);
+
+static ssize_t
+hs_zero_or_prebegin_3_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_zero;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON1, &val);
+ hs_zero = (val & GENMASK(15, 8)) >> 8;
+
+ return sprintf(buf, "%d\n", hs_zero);
+
+}
+
+static ssize_t hs_zero_or_prebegin_3_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_zero;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_zero = T_HS_ZERO(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_zero_or_prebegin_3);
+
+static ssize_t
+hs_prepare_or_prepare_3_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_prepare;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON1, &val);
+ hs_prepare = val & GENMASK(7, 0);
+
+ return sprintf(buf, "%d\n", hs_prepare);
+}
+
+static ssize_t hs_prepare_or_prepare_3_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_prepare;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_prepare = T_HS_PREPARE(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_prepare_or_prepare_3);
+
+static ssize_t
+lpx_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int lpx;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON0, &val);
+ lpx = (val & GENMASK(11, 4)) >> 4;
+
+ return sprintf(buf, "%d\n", lpx);
+
+}
+
+static ssize_t lpx_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long lpx = 0;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ lpx |= T_LPX(val);
+ /* T_LP_EXIT_SKEW/T_LP_ENTRY_SKEW unconfig */
+ regmap_write(samsung->regmap, COMBO_MD0_TIME_CON0, lpx);
+ regmap_write(samsung->regmap, COMBO_MD1_TIME_CON0, lpx);
+ regmap_write(samsung->regmap, COMBO_MD2_TIME_CON0, lpx);
+
+ if (!samsung->c_option) {
+ regmap_write(samsung->regmap, DPHY_MC_TIME_CON0, lpx);
+ regmap_write(samsung->regmap, DPHY_MD3_TIME_CON0, lpx);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(lpx);
+
+static struct attribute *samsung_mipi_dcphy_cts_attrs[] = {
+ &dev_attr_lpx.attr,
+ &dev_attr_hs_prepare_or_prepare_3.attr,
+ &dev_attr_hs_zero_or_prebegin_3.attr,
+ &dev_attr_hs_trail_or_post_3.attr,
+ &dev_attr_hs_exit.attr,
+ &dev_attr_output_voltage.attr,
+ &dev_attr_res_up.attr,
+ &dev_attr_res_dn.attr,
+ &dev_attr_cap_peaking.attr,
+ &dev_attr_reg_400m.attr,
+ &dev_attr_reg_645m.attr,
+ NULL
+};
+
+static const struct attribute_group samsung_mipi_dcphy_cts_attr_group = {
+ .attrs = samsung_mipi_dcphy_cts_attrs,
+};
+
+static int samsung_mipi_dcphy_cts_sysfs_add(struct samsung_mipi_dcphy *samsung)
+{
+ struct device *dev = samsung->dev;
+ int ret;
+
+ ret = sysfs_create_group(&dev->kobj, &samsung_mipi_dcphy_cts_attr_group);
+ if (ret) {
+ dev_err(dev, "failed to register sysfs. err: %d\n", ret);
+ return ret;
+ };
+
+ return 0;
+}
+
+
 static int samsung_mipi_dcphy_probe(struct platform_device *pdev)
 {
    struct device *dev = &pdev->dev;
@@ -2474,6 +2954,7 @@ static int samsung_mipi_dcphy_probe(struct platform_device *pdev)
    samsung->stream_off = samsung_dcphy_rx_stream_off;
    mutex_init(&samsung->mutex);
    pm_runtime_enable(dev);
+ samsung_mipi_dcphy_cts_sysfs_add(samsung);
    return 0;
 }
diff --git a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h
index b5e827d7cfc1..a53356c0eed6 100644
--- a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h
+++ b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h
@@ -48,6 +48,7 @@ struct samsung_mipi_dcphy {
    struct clk *pclk;
    struct regmap *regmap;
    struct regmap *grf_regmap;
+ int mode;
    struct reset_control *m_phy_rst;
    struct reset_control *s_phy_rst;
    struct reset_control *apb_rst;
```

<!-- Source CN PDF p.70, block 357 -->

#### 19.10.2 ドライブの強さ {#19102-drive-strength}

<!-- Source CN PDF p.70, block 358 -->

##### 19.10.2.1 出力電圧選択端子(400mV/200mV/530mV) {#191021-output-voltage-selection-pin-400mv200mv530mv}

<!-- Source CN PDF p.70, block 359 -->

```text
echo level > output_voltage
```

<!-- Source CN PDF p.70, block 360 -->

ドライバーのデフォルト:

<!-- Source CN PDF p.70, block 361 -->

1 円 D-PHY: 2'b00 の

<!-- Source CN PDF p.70, block 362 -->

. . 電圧: 2'b10

<!-- Source CN PDF p.70, block 363 -->

レベルの参考:

<!-- Source CN PDF p.70, block 364 -->

1\. 2b'00 : 400mV

<!-- Source CN PDF p.70, block 365 -->

2\. 2b'01 : 200mV

<!-- Source CN PDF p.70, block 366 -->

3\. 2b'10 : 530mV

<!-- Source CN PDF p.70, block 367 -->

4\. 2b'11 : 530mV

<!-- Source CN PDF p.70, block 368 -->

##### 19.10.2.2 LP コモンモード電圧 {#191022-lp-common-mode-voltage}

<!-- Source CN PDF p.70, block 369 -->

```text
echo level > reg_645m
```

<!-- Source CN PDF p.70, block 370 -->

レベルの参考:

<!-- Source CN PDF p.70, block 371 -->

LP機能制御端子基準電圧：645mV

<!-- Source CN PDF p.71, block 372 -->

1\. 3'b000: 605mV

<!-- Source CN PDF p.71, block 373 -->

2\. 3'b001: 625mV

<!-- Source CN PDF p.71, block 374 -->

3\. 3'b010: 635mV

<!-- Source CN PDF p.71, block 375 -->

4\. 3'b011: 645mV

<!-- Source CN PDF p.71, block 376 -->

5\. 3'b100: 655mV

<!-- Source CN PDF p.71, block 377 -->

6\. 3'b101: 665mV

<!-- Source CN PDF p.71, block 378 -->

7\. 3'b110: 685mV

<!-- Source CN PDF p.71, block 379 -->

8\. 3'b111: 725mV

<!-- Source CN PDF p.71, block 380 -->

##### 19.10.2.3 HS コモンモード電圧 {#191023-hs-common-mode-voltage}

<!-- Source CN PDF p.71, block 381 -->

```text
echo level > reg_400m
```

<!-- Source CN PDF p.71, block 382 -->

レベルの参考:

<!-- Source CN PDF p.71, block 383 -->

1\. 3'b000: 380mV / 230mV

<!-- Source CN PDF p.71, block 384 -->

2\. 3'b001: 390mV / 220mV

<!-- Source CN PDF p.71, block 385 -->

3\. 3'b010: 400mV / 210mV

<!-- Source CN PDF p.71, block 386 -->

4\. 3'b011: 410mV / 200mV

<!-- Source CN PDF p.71, block 387 -->

5\. 3'b100: 420mV / 190mV

<!-- Source CN PDF p.71, block 388 -->

6\. 3'b101: 430mV / 180mV

<!-- Source CN PDF p.71, block 389 -->

7\. 3'b110: 440mV / 170mV

<!-- Source CN PDF p.71, block 390 -->

8\. 3'b111: 450mV / 160mV

<!-- Source CN PDF p.71, block 391 -->

##### 19.10.2.4 HS 差動モード電圧 {#191024-hs-differential-mode-voltage}

<!-- Source CN PDF p.71, block 392 -->

高速差動電圧は、以下の構成可能なプルアップ抵抗とプルダウン抵抗によって決定されます。

<!-- Source CN PDF p.71, block 393 -->

VREGは、共通モード電圧(REG_400Mレジスタフィールド)に対応しています。

<!-- Source CN PDF p.71, block 394 -->

###### 19.10.2.4.1 高速ドライバのプルアップ抵抗制御 {#1910241-high-speed-driver-pull-up-resistor-control}

<!-- Source CN PDF p.71, block 395 -->

```text
echo level > res_up
```

<!-- Source CN PDF p.71, block 396 -->

レベルの参考:

<!-- Source CN PDF p.71, block 397 -->

1 円 4'b0000: 43 オーム

<!-- Source CN PDF p.71, block 398 -->

. . 4'b0001: 46オーム

<!-- Source CN PDF p.71, block 399 -->

3\. . 4'b0010:49オーム

<!-- Source CN PDF p.71, block 400 -->

4 円 4'b0011:52オーム

<!-- Source CN PDF p.72, block 401 -->

5 円 4'b0100: 56オーム

<!-- Source CN PDF p.72, block 402 -->

6 円 4'b0101: 60オーム

<!-- Source CN PDF p.72, block 403 -->

. . 4'b0110:66オーム

<!-- Source CN PDF p.72, block 404 -->

8 円 4'b0111: 73オーム

<!-- Source CN PDF p.72, block 405 -->

9 円 4'b1000:30オーム

<!-- Source CN PDF p.72, block 406 -->

10 円 4'b1001: 31.2 ω

<!-- Source CN PDF p.72, block 407 -->

11 日 4'b1010:32.5オーム

<!-- Source CN PDF p.72, block 408 -->

.12\. 4'b1011:34オーム

<!-- Source CN PDF p.72, block 409 -->

. . . 4'b1100: 35.5オーム

<!-- Source CN PDF p.72, block 410 -->

14\. . 4'b1101:37オーム

<!-- Source CN PDF p.72, block 411 -->

15円 4'b1110:39オーム

<!-- Source CN PDF p.72, block 412 -->

16 円 4'b1111:41 ω

<!-- Source CN PDF p.72, block 413 -->

###### 19.10.2.4.2 高速ドライバのプルダウン抵抗制御 {#1910242-high-speed-driver-pull-down-resistor-control}

<!-- Source CN PDF p.72, block 414 -->

```text
echo level > res_dn
```

<!-- Source CN PDF p.72, block 415 -->

レベルの参考:

<!-- Source CN PDF p.72, block 416 -->

1 円 4'b0000: 43 オーム

<!-- Source CN PDF p.72, block 417 -->

. . 4'b0001: 46オーム

<!-- Source CN PDF p.72, block 418 -->

3\. . 4'b0010:49オーム

<!-- Source CN PDF p.72, block 419 -->

4 円 4'b0011:52オーム

<!-- Source CN PDF p.72, block 420 -->

5 円 4'b0100: 56オーム

<!-- Source CN PDF p.72, block 421 -->

6 円 4'b0101: 60オーム

<!-- Source CN PDF p.72, block 422 -->

. . 4'b0110:66オーム

<!-- Source CN PDF p.72, block 423 -->

8 円 4'b0111: 73オーム

<!-- Source CN PDF p.72, block 424 -->

9 円 4'b1000:30オーム

<!-- Source CN PDF p.72, block 425 -->

10 円 4'b1001: 31.2 ω

<!-- Source CN PDF p.72, block 426 -->

11 日 4'b1010:32.5オーム

<!-- Source CN PDF p.72, block 427 -->

.12\. 4'b1011:34オーム

<!-- Source CN PDF p.72, block 428 -->

. . . 4'b1100: 35.5オーム

<!-- Source CN PDF p.72, block 429 -->

14\. . 4'b1101:37オーム

<!-- Source CN PDF p.72, block 430 -->

15円 4'b1110:39オーム

<!-- Source CN PDF p.72, block 431 -->

16 円 4'b1111:41 ω

<!-- Source CN PDF p.73, block 432 -->

##### 19.10.2.5 キャップピーキング {#191025-cap-peaking}

<!-- Source CN PDF p.73, block 433 -->

![ソース技術図 — PDF 73](/docs/rockchip-mipi-dsi2/assets/cn-p73-figure1.webp)

元の図の編集可能な転写:

関連レジスタ: `M%_COMBO_MD#_ANA_CON0`、オフセット `0x0708`、範囲 `[31:0]`、D-PHY デフォルト `0x0000_7333`、C-PHY デフォルト `0x0000_1188`。

| フィールド | 範囲 | アクセスタグ | RTLタグ | D-PHY | C-PHY |
| --- | --- | --- | --- | --- | --- |
| RESERVED0 | [31:16] | RWi | RWi | 0x0 | 0x0 |
| RESERVED1 | [15] | R/W |  | 0x0 | 0x0 |
| EDGE_CON | [14:12] | R/W |  | 0x7 | 0x1 |
| RESERVED2 | [11:10] | R/W |  | 0x0 | 0x0 |
| EDGE_CON_DIR | [9] | R/W |  | 0x1 | 0x0 |
| EDGE_CON_EN | [8] | R/W |  | 0x1 | 0x1 |
| RES_UP | [7:4] | R/W |  | 0x3 | 0x8 |
| RES_DN | [3:0] | R/W |  | 0x3 | 0x8 |

ソース注: すべての `M%_COMBO_MD#_ANA_CON0`、`M%_DPHY_MD#_ANA_CON0`、および `M%_DPHY_MC_ANA_CON0` は同じ設定を使用する必要があります。左の概念図は電流、EL強度、時間、ピーキング効果、キャリア掃き出し効果を示しています。

<!-- Source CN PDF p.73, block 434 -->

![ソース技術図 — PDF 73](/docs/rockchip-mipi-dsi2/assets/cn-p73-figure2.webp)

元の図の編集可能な転写:

| フィールド | 値 | 意味 |
| --- | --- | --- |
| EDGE_CON | 3'b111 | 高強度キャップピーキング |
| EDGE_CON | 3'b011 | 中強度のキャップピーキング |
| EDGE_CON | 3'b001 | 低強度のキャップピーキング |
| EDGE_CON | 3'b000 | 、EDGE_CON_EN/EDGE_CON_DIRの独立者を離れて |
| EDGE_CON_DIR | 1'b0 | D-PHY は後方へ (より遅い遷移)。 C-PHY フォワード (より高速な移行) |
| EDGE_CON_DIR | 1'b1 | D-PHY フォワード (より高速な遷移)。 C-PHY 後方 (より遅い移行) |
| EDGE_CON_EN | 1'b0 | 障害者 |
| EDGE_CON_EN | 1'b1 | 有効 |

`EDGE_CON` は温度計コーディングを使用します。 `RES_UP` と `RES_DN` は高速プルアップ/プルダウン抵抗を制御します。等しいコードは等しい抵抗を持ちます。テーブルにはソース図の値が保存されていますが、これは一部のレベルで本体の値 43/46/49/52/56/60/66 オームとは異なります。彼らは黙って和解しているわけではない。

| RES_UP / RES_DN | オーム | デフォルト |
| --- | --- | --- |
| 4'b0000 | 42 |  |
| 4'b0001 | 44 |  |
| 4'b0010 | 46 |  |
| 4'b0011 | 49 | D-PHY |
| 4'b0100 | 52 |  |
| 4'b0101 | 58 |  |
| 4'b0110 | 64 |  |
| 4'b0111 | 73 |  |
| 4'b1000 | 30 | C-PHY |
| 4'b1001 | 31.2 |  |
| 4'b1010 | 32.5 |  |
| 4'b1011 | 34 |  |
| 4'b1100 | 35.5 |  |
| 4'b1101 | 37 |  |
| 4'b1110 | 39 |  |
| 4'b1111 | 41 |  |

<!-- Source CN PDF p.73, block 435 -->

```text
echo level > cap_peaking
level: 0~7
```

<!-- Source CN PDF p.73, block 436 -->

#### 19.10.3 信号のタイミング {#19103-signal-timing}

<!-- Source CN PDF p.73, block 437 -->

以下の赤い長方形内の信号パラメータはすべて調整できます。

<!-- Source CN PDF p.73, block 438 -->

![ソース技術図 — PDF 73](/docs/rockchip-mipi-dsi2/assets/cn-p73-figure3.webp)

<!-- Source CN PDF p.74, block 439 -->

![ソース技術図 — PDF 74](/docs/rockchip-mipi-dsi2/assets/cn-p74-figure1.webp)

<!-- Source CN PDF p.74, block 440 -->

リードバック値を基準にして信号カウント値を調整します (Tlpx など)。

<!-- Source CN PDF p.74, block 441 -->

```text
cat lpx
```

<!-- Source CN PDF p.74, block 442 -->

##### 19.10.3.1 Tlpx {#191031-tlpx}

<!-- Source CN PDF p.74, block 443 -->

```text
echo count > lpx
```

<!-- Source CN PDF p.74, block 444 -->

##### 19.10.3.2 Ths_prepare_or_prepare_3 {#191032-ths_prepare_or_prepare_3}

<!-- Source CN PDF p.74, block 445 -->

```text
echo count > hs_prepare_or_prepare_3
```

<!-- Source CN PDF p.74, block 446 -->

##### 19.10.3.3 Ths_zero_or_prebegin_3 {#191033-ths_zero_or_prebegin_3}

<!-- Source CN PDF p.74, block 447 -->

```text
echo count > hs_zero_or_prebegin_3
```

<!-- Source CN PDF p.74, block 448 -->

##### 19.10.3.4 Ths_trail_or_post_3 {#191034-ths_trail_or_post_3}

<!-- Source CN PDF p.74, block 449 -->

```text
echo count > hs_trail_or_post_3
```

<!-- Source CN PDF p.74, block 450 -->

##### 19.10.3.5 Ths_exit {#191035-ths_exit}

<!-- Source CN PDF p.74, block 451 -->

```text
echo count > hs_exit
```

{% endraw %}

