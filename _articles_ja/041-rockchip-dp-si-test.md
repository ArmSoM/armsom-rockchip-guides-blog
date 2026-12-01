---
title: RockchipDP信号のテスト:RK3576/RK3588 USBDP PHYの登録および調整
description: オリジナルのレジスタ テーブルとソースの不一致を含む、DP PHY 振幅、イコライゼーション、スルー レート、SSC、AUX、およびドライバー構成に関する完全なソース由来のリファレンス。
translation_key: 041-rockchip-dp-si-test
slug: 041-rockchip-dp-si-test
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products:
- Sige5
- Sige7
tags:
- Rockchip
- ディスプレイポート
- RK3576
- RK3588
- USBDP PHY
keywords: ArmSoMのRockchip瑞芯微 RK3576 RK3588 DP PHY SSC AUX信号の完全性
excerpt: オリジナルのレジスタ テーブルとソースの不一致を含む、DP PHY 振幅、イコライゼーション、スルー レート、SSC、AUX、およびドライバー構成に関する完全なソース由来のリファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RockchipDP信号のテスト:RK3576/RK3588 USBDP PHYの登録および調整

この完全なリファレンスは、Rockchip DP Signal Test Guide V1.0.0 (RK-KF-YF-C13) から派生したもので、Linux 5.10/6.1 上の Rockchip BSP を備えた RK3576/RK3588 をカバーしています。公式文書では、ArmSoM [Sige5](https://docs.armsom.org/armsom-sige5) では RK3576、[Sige7](https://docs.armsom.org/armsom-sige7) では RK3588 と特定されています。これはプラットフォームのリファレンスとして残ります。使用前にボードのルーティング、PHY インスタンス、DP/Type-C インターフェイス、SDK/BSP コミット、カーネルとドライバーのバージョンを確認してください。 ArmSoM ハードウェア検証は実行されていません。

中国語の PDF (13 ページ) のみが提供されました。英語とロシア語はその情報源の完全な翻訳です。情報源には独立した技術的な数値はありません。すべてのレジスタ テーブルは編集可能です。英語のオリジナルの数字は主張されていません。指定された表紙の通知、連絡先の詳細、対象読者および改訂履歴は省略されています。技術バージョンと完全な技術本体は保持されます。

**操作前に確認してください:** `io -4` の例はハードウェア レジスタに直接書き込みます。これらはユニバーサルなボード構成ではありません。ソースには、スペースが欠落し、ビット幅、オフセット、ヘッダーが一貫していないコマンドが含まれています。これらはトレーサビリティのために保持されます。係争中の行をコピーして実行しないでください。以下の編集メモを読み、まず TRM/BSP と照らし合わせて確認してください。

## 1. . DP PHYの概要 {#1-dp-phy-overview}

RK3576 と RK3588 は、DP と USB 間で USBDP PHY を共有します。このガイドでは、PHY が DP に使われるときに信号調整について説明します。ベースアドレスは以下にリストされています。各レジスタアドレスは、選択した PHY ベースとレジスタオフセットです。

<!-- Source PDF page 4 -->

| USBDP PHY | USBDP PHY ベース アドレス |
|---|---|
| RK3588 USBDP PHY0 | 0xfed88000 |
| RK3588 USBDP PHY1 | 0xfed98000 |
| RK3576 USBDP の PHY | 0x2b018000 |

## 2. . DP信号調整 {#2-dp-signal-tuning}

IO コマンドは、RK3588 PHY0 の Lane0 を使用します。その他のレーンには、異なるオフセットが必要です。RK3588 PHY1 と RK3576 は、異なるベースアドレス(ソースは後者の RK3756 をスペルします。メモを参照してください)。登録は通常、いくつかの機能を果たします。調整を組み合わせる前に、現在の値を読み、新しいチューニングビットを OR に記述して、以前の設定を記述してください。

### 2.1 DP振幅制御 {#21-dp-amplitude-control}

#### 2.1.1 DP TX ドライバーのメインタップレベル {#211-dp-tx-driver-main-tap-level}

ソースは、電圧を調整するときに最初にこのレジスタを調整することを推奨しています。オフセットを以下に示します。 bit5 で設定が有効になり、デフォルトは `0x0f` です。

```text
lane0: 0x0810[5:0]
lane1: 0x1010[5:0]
lane2: 0x1810[5:0]
lane3: 0x2010[5:0]
```

以下の調整範囲とコマンドは Lane0 に適用されます。たとえば、Lane1 のアドレスは `0xfed89010` (`0xfed88810 + 0x800`) です。

<!-- Source PDF page 5 -->

| 振幅 | コマンド [reg offset 0x0810、bit 5:0] |
|---|---|
| 4'b1010 : 1200mv (最大) | io -4 0xfed88810 0x2a |
| 4'b1001: | io -4 0xfed88810 0x29 |
| 4'b1000: | io -4 0xfed888100x28 |
| 4'b0111: | io -4 0xfed88810 0x27 |
| 4'b0110 : | io -4 0xfed88810 0x26 |
| 4'b0101: | io -4 0xfed88810 0x25 |
| 4'b0100: | io -4 0xfed88810 0x24 |
| 4'b0011: | io -4 0xfed88810 0x23 |
| 4'b0010 : | io -4 0xfed88810 0x22 |
| 4'b0001: | io -4 0xfed88810 0x21 |
| 4'b0000: 400mv (分) | io -4 0xfed88810 0x20 |

#### 2.1.2 DP TX PMOS 電流制御 {#212-dp-tx-pmos-current-control}

電圧調整が不十分な場合は電流レジスタを調整してください。イネーブルビットはビット[1:0]で、デフォルトは`{0x1, 0xe7}`です。表に調整範囲を示します。

```text
lane0: enable: 0x0818[1:0]; control: 0x081c[7:5]={3'b000 ~ 3'b111}
lane1: enable: 0x1018[1:0]; control: 0x101c[7:5]
lane2: enable: 0x1818[1:0]; control: 0x181c[7:5]
lane3: enable: 0x2018[1:0]; control: 0x201c[7:5]
```

<!-- Source PDF page 6 -->

| 振幅 | コマンド [reg offset 0x081c、bit 7:5] |
|---|---|
| 3'b111: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0xe5 |
| 3'b110: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0xc5 |
| 3'b101: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0xa5 |
| 3'b100: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x85 |
| 3'b011 : | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x65 |
| 3'b010 : | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x45 |
| 4'b001: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x25 |
| 4'b000: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x05 |

### 2.2 DP イコライゼーション {#22-dp-equalization}

#### 2.2.1 DP TX ディエンファシス {#221-dp-tx-de-emphasis}

オフセットは以下に示されます。Bit4は、ビットです。デフォルトは`0x0`、または0 dBです。レベルとソースの推奨事項は以下の通りです。

```text
lane0: 0x0814[4:0]
lane1: 0x1014[4:0]
lane2: 0x1814[4:0]
lane3: 0x2014[4:0]
```

<!-- Source PDF page 6 -->

| レベル | コマンド [reg offset 0x0814、bit 4:0] |
|---|---|
| 5'b10000: 0 dB | io -4 0xfed88814 0x10 |
| 5'b11011:-5 dB (5 Gbpsの速度上の使用に推薦して下さい) | io -4 0xfed88814 0x1b |
| 5'b10101:-2.8 dB (10 Gbpsの速度上の使用に推薦して下さい) | io -4 0xfed88814 0x15 |
| 5'b11001: -6.9 dB (使用することを推薦しません) | io -4 0xfed88814 0x19 |

#### 2.2.2 DP TX プリシュートレベル {#222-dp-tx-preshoot-level}

ビット 6 は設定を有効にします。デフォルトは `0x0` です。このレジスタは TX PMOS 電流制御と共有されます。コマンドは Lane0 に適用されます。他のレーンのオフセットを調整します。たとえば、レーン 1 (`0xfed88818 + 0x800`) の `0xfed89018` です。

```text
lane0: 0x0818[6:2]
lane1: 0x1018[6:2]
lane2: 0x1818[6:2]
lane3: 0x2018[6:2]
```

<!-- Source PDF page 7 -->

| レベル | コマンド [reg offset 0x0818、bit 6:2] |
|---|---|
| 5'b1000000: 0 dB (デフォルト、5 Gbps速度を超える使用を推奨) | io -4 0xfed88818 0x40 |
| 5'b1011000: -1.6 dB (10 Gbpsの速度上の使用に推薦して下さい) | io -4 0xfed88818 0x58 |
| 5'b11001: -6.9 dB (使用することを推薦しません) | io -4 0xfed88818 0x64 |

### 2.3 DP TX スルーレート {#23-dp-tx-slew-rate}

#### 2.3.1 スルーレート制御の高速化 {#231-faster-slew-rate-control}

デフォルトは `{0xe7, 0x60}` です。設定を有効にし、駆動強度を制御するためのレジスタ オフセットが続きます。

```text
lane0: enable: 0x081c[1:0]={2'b11}; strength: 0x0820[5:3]={3'b111 ~ 3'b000}
lane1: enable: 0x101c[1:0]; strength: 0x1020[5:3]
lane2: enable: 0x181c[1:0]; strength: 0x1820[5:3]
lane3: enable: 0x201c[1:0]; strength: 0x2020[5:3]
```

次の調整範囲と IO コマンドは、Lane0 に適用されます。他のレーンには異なるオフセットが必要です。たとえば、レーン 1 (`0xfed8881c + 0x800`) には `0xfed8901c` が必要です。

<!-- Source PDF page 8 -->

| 振幅 | コマンド [reg offset 0x081c、bit 7:5] |
|---|---|
| 3'b111: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x78 |
| 3'b110: | io -4 0xfed8881c 0xe7 io -4 0xfed888200x70 |
| 3'b101: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x68 |
| 3'b100: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x60 |
| 3'b011 : | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x58 |
| 3'b010 : | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x50 |
| 4'b001: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x48 |
| 4'b000: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x40 |

#### 2.3.2 低速スルーレート制御 {#232-slower-slew-rate-control}

デフォルトは `{0xe7, 0x60}` です。設定を有効にし、駆動強度を制御するためのレジスタ オフセットが続きます。

```text
lane0: enable: 0x081c[1:0]={2'b10}; strength: 0x0820[5:3]={3'b111 ~ 3'b000}
lane1: enable: 0x101c[1:0]; strength: 0x1020[5:3]
lane2: enable: 0x181c[1:0]; strength: 0x1820[5:3]
lane3: enable: 0x201c[1:0]; strength: 0x2020[5:3]
```

次の調整範囲と IO コマンドは、Lane0 に適用されます。他のレーンには異なるオフセットが必要です。たとえば、レーン 1 (`0xfed8881c + 0x800`) には `0xfed8901c` が必要です。

注: このレジスタは TX PMOS 電流制御と共有されます。

<!-- Source PDF page 9 -->

| 振幅 | コマンド [reg offset 0x081c、bit 7:5] |
|---|---|
| 3'b111: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x78 |
| 3'b110: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x70 |
| 3'b101: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x68 |
| 3'b100: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x60 |
| 3'b011 : | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x58 |
| 3'b010 : | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x50 |
| 4'b001: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x48 |
| 4'b000: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x40 |

### 2.4 DP TX SSC 制御 {#24-dp-tx-ssc-control}

#### 2.4.1 PLL SSC 変調偏差 {#241-pll-ssc-modulation-deviation}

デフォルトは `0x19` です。各レートのオフセットと調整範囲は次のとおりです。

```text
RBR: 0x03F0[5:0]
HBR: 0x03F4[5:0]
HBR2: 0x03F8[5:0]
HBR3: 0x03FC[5:0]
```

<!-- Source PDF page 9 -->

| レベル | コマンド [reg offset 0x03F0, bit5:0] |
|---|---|
| 6'b000000: | io -4 0xfed883f0 0x00 |
| 6'b000001: | io -4 0xfed883f0 0x01 |
| ... | ... |
| 4'b111110: | io -4 0xfed883f0 0x3e |
| 4'b111111: | io -4 0xfed883f0 0x3f |

#### 2.4.2 PLL SSC 変調周波数 {#242-pll-ssc-modulation-frequency}

デフォルトは `0x0f` ですが、 HBR3 のデフォルトは `0x3c` です。 HBR3 は 2 ビットで左シフトを必要とします。 ソースオフセットリストはコマンドテーブルと異なる。 どちらも以下に保持され、使用前に検証が必要です。

```text
RBR: 0x0404[4:0]
HBR: 0x0408[4:0]
HBR2: 0x040c[4:0]
HBR3: 0x0410[6:2] (default=0x3c)
```

<!-- Source PDF page 10 -->

| レベル | コマンド [reg offset 0x0400、bit4:0] |
|---|---|
| 5'b00000: | io -4 0xfed88400 0x00 (HBR3:io -4 0xfed88410 0x00) |
| 5'b00001: | io -4 0xfed88400 0x01 (HBR3:io -4 0xfed88410 0x04) |
| ... | ... |
| 5'b11110: | io -4 0xfed88400 0x1e (HBR3:io -4 0xfed88410 0x38) |
| 5'b11111: | io -4 0xfed88400 0x1f (HBR3:io -4 0xfed88410 0x3c) |

### 2.5 DP TX AUX 振幅制御 {#25-dp-tx-aux-amplitude-control}

デフォルトは `0x36` です。調整範囲は以下の通りとなります。

```text
aux swing: 0x0024[6:3]
```

<!-- Source PDF page 11 -->

| レベル | コマンド [reg offset 0x0024, bit6:3] (bit[2:0] = 0x6(デフォルト)) |
|---|---|
| 4'b0000: 0 mVpp | io -4 0xfed88024 0x06 |
| 4'b0001: | io -4 0xfed88024 0x0e |
| 4'b0010: | io -4 0xfed88024 0x16 |
| 4'b0011: | io -4 0xfed88024 0x1e |
| 4'b0100: | io -4 0xfed88024 0x26 |
| 4'b0101: | io -4 0xfed88024 0x2e |
| 4'b0110: | io -4 0xfed88024 0x36 |
| 4'b0111: 390 mVpp | io -4 0xfed88024 0x3e |
| 4'b1000: | io -4 0xfed88024 0x46 |
| 4'b1001: | io -4 0xfed88024 0x4e |
| 4'b1010: | io -4 0xfed88024 0x56 |
| 4'b1011: | io -4 0xfed88024 0x5e |
| 4'b1100: | io -4 0xfed88024 0x66 |
| 4'b1101: | io -4 0xfed88024 0x6e |
| 4'b1110: | io -4 0xfed88024 0x76 |
| 4'b1111: 880 mVpp | io -4 0xfed88024 0x7e |

## 3. . ドライバー構成パラメータの調整 {#3-adjusting-driver-configuration-parameters}

カーネルドライバー: `drivers/phy/rockchip/phy-rockchip-usbdp.c`。 U-Boot ドライバー: `drivers/phy/phy-rockchip-usbdp.c`。スイングとプリエンファシスを制御するレジスタは次のように表されます。

```text
struct dp_tx_drv_ctrl {
    u32 trsv_reg0204;
    u32 trsv_reg0205;
    u32 trsv_reg0206;
    u32 trsv_reg0207;
};
```

各レーンのレジスターオフセットが続きます。ソースは最後の 2 つの見出しで `trsv_reg0206` を繰り返しています。これはメモに保存され文書化されます。

<!-- Source PDF page 12 -->

|  | trsv_reg0204 | trsv_reg0205 | trsv_reg0206 | trsv_reg0206 |
|---|---|---|---|---|
| レーン0 | 0x0810 | 0x0814 | 0x0818 | 0x081C |
| レーン1 | 0x1010 | 0x1014 | 0x1018 | 0x101C |
| レーン2 | 0x1810 | 0x1814 | 0x1818 | 0x181C |
| レーン3 | 0x2010 | 0x2014 | 0x2018 | 0x201C |

RBR、HBR、HBR2、HBR3の4つのレベルがあります。 次の配列はスイングとプリエンファシスを設定します。 標準DPのコネクターのため:

<!-- Source PDF page 12 -->

|  | RK3576の設定 | RK3588の設定 |
|---|---|---|
| RBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr |
| HBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr |
| HBR2 | rk3588_dp_tx_drv_ctrl_hbr2 | rk3588_dp_tx_drv_ctrl_hbr2 |
| HBR3 | rk3588_dp_tx_drv_ctrl_hbr3 | rk3588_dp_tx_drv_ctrl_hbr3 |

Type-C 出力の場合:

<!-- Source PDF page 12 -->

|  | RK3576の設定 | RK3588の設定 |
|---|---|---|
| RBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec |
| HBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec |
| HBR2 | rk3588_dp_tx_drv_ctrl_hbr2 | rk3588_dp_tx_drv_ctrl_hbr2 |
| HBR3 | rk3588_dp_tx_drv_ctrl_hbr3 | rk3588_dp_tx_drv_ctrl_hbr3 |

各アレイは 4×4 で、スイングとプリエンファシス レベルの組み合わせのレジスタ設定を保存します。 SSC は次のように構成されます。

```text
static const struct reg_sequence rk3588_udphy_24m_refclk_cfg[] = {
    ......
    {0x03f0, 0x0a}, {0x03f4, 0x07},
    {0x03f8, 0x07}, {0x03fc, 0x0c},
    {0x0404, 0x12}, {0x0408, 0x1a},
    {0x040c, 0x1a}, {0x0410, 0x3f},
    ......
};
```

AUX 振幅は次のように設定されます。

```text
static const struct reg_sequence rk3588_udphy_init_sequence[] = {
    ......
    {0x0024, 0x6e},
};
```

## 編集上の注意と使用制限 {#editorial-notes-and-usage-limitations}

ソースは、他の場所で RK3576 を特定しているにもかかわらず、§2 に `RK3756` と書いています。 `4'b001`、`4'b111110`、`5'b1000000` などのビット幅形式、およびプリシュート レベルとレジスタ値の間のマッピングは、検証待ちの印刷物として残ります。スルーレート表の見出しには `0x081c, bit 7:5` と記載されていますが、テキストには `0x0820[5:3]` と記載されています。 SSC 変調周波数の場合、RBR オフセットは `0x0404` としてリストされますが、コマンドでは `0xfed88400` が使用されます。 HBR3 の上位値も 2 ビット シフト命令と矛盾しているようです。修正を推測しないでください。

目視検査により、5 ページには `io -4 0xfed888100x28` が印刷され、8 ページには引数を区切るスペースなしで `io -4 0xfed888200x70` が印刷されることが確認されます。これらは抽出の欠陥ではなくソースの欠陥であり、実行可能なコマンドとして提示されるのではなく保持されます。レジスタへの書き込みは、アクティブな DP/USB 動作に影響を与える可能性があります。回復可能なテスト環境でマスク、共有ビット、ドライバーの状態を検証します。 [詳しい編集記録](/docs/rockchip-dp-si-test/EDITORIAL-NOTES.md)。
