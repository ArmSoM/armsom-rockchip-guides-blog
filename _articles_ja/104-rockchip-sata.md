---
title: '完全なRockchipLinux SATA開発者ガイド: DTS、Uボット、レート制限とFBS'
description: '完全なRockchipLinux SATA開発者ガイド: DTS、Uボット、レートリミットとFBS — RK-KF-YF-148 V2.4.0、RK3566/RK3568/RK3588/RK3576'
translation_key: 104-rockchip-sata
slug: 104-rockchip-sata
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- SATA
- Uブート
- FBS
- DTS
excerpt: '完全なRockchipLinux SATA開発者ガイド: DTS、Uボット、レートリミットとFBS — RK-KF-YF-148 V2.4.0、RK3566/RK3568/RK3588/RK3576'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipLinux SATA開発者ガイド: DTS、Uボット、レート制限とFBS

本記事は中国語版・英語版 RK-KF-YF-148 V2.4.0 の技術本文（中国語版 4～13 ページ、英語版 5～14 ページ）を収録します。対象範囲は RK356X／カーネル 4.19、RK3588・RK3588S・RK356X／カーネル 5.10、RK3576／カーネル 6.1 です。本文には複数プラットフォームのカーネル 6.1 ドライバー設定と U-Boot パッチもあります。コードは既存の四言語版と同様に中国語資料の例に従います。ArmSoM 製品では実際の SATA 配線、共有 PHY、電源、PM 拡張チップ、SDK／BSP、カーネル、U-Boot のブランチを確認してください。本記事はプラットフォーム資料であり、ArmSoM での性能、スリープ、パッチ互換性を検証したものではありません。どちらの原資料にも独立した技術図はなく、技術表はすべて編集可能なテキストとして掲載しています。

> ソースの問題は保持されます: `status = <okay>;`、物理名の巻き込み式クローズドクォート、および重複項目6を§2で行います。これらは検証されず、直接コンパイル可能なDTSです。 PHY共有と代替ボードルーティングは、特定のSoC /ボードに依存します。 「ミューチュアル排他的」は、システム内のすべてのコントローラーが排他的ではありません。 パッチリンクアクセスは無効です。 停止、睡眠、ドライバーまたは登録例が実行されていません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)

## 1. . チップリソース {#1-chip-resources}

RK3566

| リソース | モード | PMチップの拡張 | 共有 PHY | 注意事項 |
| --- | --- | --- | --- | --- |
| SATA1 | 6G/3G/1.5G | 対応する(5枚) | USB、QSGMII |  |
| SATA2 | 6G/3G/1.5G | 対応する(5枚) | PCIE、QSGMII の特長 |  |

RK3568

| リソース | レート | PMチップの拡張 | 共有 PHY | 注意事項 |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | 対応する(5枚) | USB |  |
| SATA1 | 6G/3G/1.5G | 対応する(5枚) | USB、QSGMII |  |
| SATA2 | 6G/3G/1.5G | 対応する(5枚) | PCIE、QSGMII の特長 |  |

RK3588S

| リソース | モード | PMチップの拡張 | 共有 PHY | 注意事項 |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | 対応する(5枚) | PCIE |  |
| SATA2 | 6G/3G/1.5G | 対応する(5枚) | PCIE、USB の |  |

RK3588

| リソース | レート | PMチップの拡張 | 共有 PHY | 注意事項 |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | 対応する(5枚) | PCIE |  |
| SATA1 | 6G/3G/1.5G | 対応する(5枚) | PCIE |  |
| SATA2 | 6G/3G/1.5G | 対応する(5枚) | PCIE、USB の |  |

RK3576

| リソース | レート | PMチップの拡張 | 共有 PHY | 注意事項 |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | 対応する(5枚) | PCIE |  |
| SATA1 | 6G/3G/1.5G | 対応する(5枚) | PCIE、USB の |  |

## 2. . DTSの設定 {#2-dts-configuration}

RK3566

| リソース | 参考構成 | コントローラーノード | PHY ノード |
| --- | --- | --- | --- |
| SATA1 | rk3568.dtsi | sata1の特長 | combphy1_usq |
| SATA2 | rk3568.dtsi | sata2の特長 | combphy2_psq |

RK3568

| リソース | 参考構成 | コントローラーノード | PHY ノード |
| --- | --- | --- | --- |
| SATA0 | rk3568.dtsi | sata0の特長 | combphy0_us |
| SATA1 | rk3568.dtsi | sata1の特長 | combphy1_usq |
| SATA2 | rk3568.dtsi | sata2の特長 | combphy2_psq |

RK3588

| リソース | 参考構成 | コントローラーノード | PHY ノード |
| --- | --- | --- | --- |
| SATA0 | rk3588s.dtsi | sata0の特長 | combphy0_ps |
| SATA1 | rk3588.dtsi | sata1の特長 | combphy1_ps |
| SATA2 | rk3588s.dtsi | sata2の特長 | combphy2_psu |

RK3588s

| リソース | 参考構成 | コントローラーノード | PHY ノード |
| --- | --- | --- | --- |
| SATA0 | rk3588s.dtsi | sata0の特長 | combphy0_ps |
| SATA2 | rk3588s.dtsi | sata2の特長 | combphy2_psu |

RK3576

| リソース | 参考構成 | コントローラーノード | PHY ノード |
| --- | --- | --- | --- |
| SATA0 | rk3576.dtsi | sata0の特長 | combphy0_ps |
| SATA1 | rk3576.dtsi | sata1の特長 | combphy1_psu |

1. `compatible = "rockchip,rk-ahci", "snps,dwc-ahci";` 必須のデフォルト設定;対応するドライバ:`drivers/ata/ahci_platform.c`。

2. `phy-names = "sata-phy“;`

必須で変更されてはならない: AHCI ドライバーは、対応するコンボフィノードを見つけるために "sata-phy" という名前を使用します。

3. `status = <okay>;` 必須:SATAコントローラーノードと対応する物理ノードの両方を有効にします。

4. `assigned-clock-rates = <100000000>;` 必須: 利用できる参照のクロック周波数は 24000000、25000000 および 100000000 です; 100000000 は推薦されます。

5. `pinctrl-0 = <&sata_pm_reset>;`

```text
sata_pm_reset: sata-pm-reset {
    rockchip,pins = <4 RK_PD2 RK_FUNC_GPIO &pcfg_output_high>;
};

&combphy1_usq {
    pinctrl-names = "default";
    pinctrl-0 = <&sata_pm_reset>;
};
```

オプション: 外部PMチップがSATAポートを拡張する場合、PMチップをリセットするためにGPIOが必要になる場合があります。rk3568-nvr-demo-v10.dtsiの設定を参照してください。

6. `pinctrl-0 = <&sata2_pins>;`

```text
&sata0 {
    pinctrl-names = "default";
    pinctrl-0 = <&sata0_pins>;
};

&sata1 {
    pinctrl-names = "default";
    pinctrl-0 = <&sata1_pins>;
};

&sata2 {
    pinctrl-names = "default";
    pinctrl-0 = <&sata2_pins>;
};
```

オプション: 対応する sata コントローラー ノードに pinctrl 設定を追加して、SATA ACT LED を有効にします。

6. `dma-coherent;` は、オプション: RK3576 は、SDK のデフォルトで有効化され、DTS で構成可能。このパラメータは他のプラットフォームでは構成されていない。重複項目数はソースからである。

## 3. メニュー設定 {#3-menuconfig-configuration}

SATA 関数を正しく使うには、以下のオプションを有効にします。

カーネル 4.19 とカーネル 5.10 の場合:

```text
CONFIG_ATA=y
CONFIG_SATA_AHCI=y
CONFIG_SATA_AHCI_PLATFORM=y
CONFIG_PHY_ROCKCHIP_NANENG_COMBO_PHY=y
```

カーネル6.1の場合:

```text
CONFIG_ATA=y
CONFIG_SATA_AHCI=y
CONFIG_AHCI_DWC=y
CONFIG_PHY_ROCKCHIP_NANENG_COMBO_PHY=y
```

## 4. . UボットでSATAサポート {#4-sata-support-in-u-boot}

### 4.1 DTSの変更 {#41-dts-changes}

参照されたphp_grfおよびpipe_phyx_grfノードとともに、コンボフィーとSataコントローラーを有効にします。以下はRK3588 SATA0構成例です。

```text
diff --git a/arch/arm/dts/rk3588-u-boot.dtsi b/arch/arm/dts/rk3588-u-boot.dtsi
index 3fe8054aac..29cb50e122 100644
--- a/arch/arm/dts/rk3588-u-boot.dtsi
+++ b/arch/arm/dts/rk3588-u-boot.dtsi
@@ -192,6 +192,16 @@
        status = "okay";
 };

+&sata0 {
+       u-boot,dm-pre-reloc;
+       status = "okay";
+};
+
+&combphy0_ps {
+       u-boot,dm-pre-reloc;
+       status = "okay";
+};
+
 /* Support SPL-PINCTRL:
  * 1. ioc
  * 2. pinctrl(sdmmc)
```

### 4.2 編集 {#42-compilation}

RK356xは rk3568-sata.config を使用します。 コマンドのビルド:

```text
./make.sh rk3568-sata
```

RK3588(s) は rk3588-sata.config を使用します。 コマンドのビルド:

```text
./make.sh rk3588-sata
```

## 5. .. よくある質問 {#5-frequently-asked-questions}

### 5.1 PMファームウェアはSATAからダウンロードできますか? {#51-can-pm-firmware-be-downloaded-through-sata}

RK356X と RK3588 は、JMB575 のファームウェアのダウンロードの両方をサポートしています。 ソースパッチリンク: [JMB575 ファームウェアのダウンロードパッチ](https://redmine.rock-chips.com/documents/108) (検証されていない利用可能なアクセス)。

### 5.2 SATAのパフォーマンスはどのようにテストされますか? {#52-how-is-sata-performance-tested}

RK-KF-YF-138、Rockchip_RK3568_Reference_SATA_Performance_CN を参照して下さい。

### 5.3 デフォルトSDKがSATAデバイスを検出しないのはなぜですか? {#53-why-does-the-default-sdk-not-detect-the-sata-device}

ソフトウェアケース1:最初のSDKリリースでubootだけを更新すると、この問題が発生する可能性があります。カーネルの物理ドライバも更新してください。

```text
commit b3f78165e536d35b2337063093bb33a018ff518d
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Wed Dec 23 16:17:31 2020 +0800

    phy: rockchip: naneng-combphy: Reset phy if not being used

    Change-Id: Ia62481ebf5aa5684c359fd00a3933bb02e2caaff
    Signed-off-by: Shawn Lin <shawn.lin@rock-chips.com>
```

ソフトウェアケース2:SATAとPCIEは相互に排他的です。 DTSでPCIEを無効にします。 ハードウェアケース:SATAとPCIEは相互に排他的です。 両方のオプションをサポートするレイアウトは、信号に影響を与えることができます。 PCIEのトレースブランチを削除します。

### 5.4 SATAは1.5Gまたは3Gに制限される方法か。 {#54-how-is-sata-limited-to-15g-or-3g}

PHY ドライバーはデフォルトで 6G をサポートします。それを変更して、最大 PHY レートを制限します。異なるプラットフォームの参照パッチは続きます。 RK356X: 1.5G に制限します。

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 08445c1890eb..3df0e0e05ab4 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -604,7 +604,7 @@ static const struct rockchip_combphy_grfcfg rk3568_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c3 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x4407 },
        /* pipe-grf */
-       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x2220 },
+       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x0000 },
        .pipe_sgmii_mac_sel     = { 0x0040, 1, 1, 0x00, 0x01 },
        .pipe_xpcs_phy_ready    = { 0x0040, 2, 2, 0x00, 0x01 },
        .u3otg0_port_en         = { 0x0104, 15, 0, 0x0181, 0x1100 },
```

RK356X: 3G に限界。

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 08445c1890eb..3df0e0e05ab4 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -604,7 +604,7 @@ static const struct rockchip_combphy_grfcfg rk3568_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c3 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x4407 },
        /* pipe-grf */
-       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x2220 },
+       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x1110 },
        .pipe_sgmii_mac_sel     = { 0x0040, 1, 1, 0x00, 0x01 },
        .pipe_xpcs_phy_ready    = { 0x0040, 2, 2, 0x00, 0x01 },
        .u3otg0_port_en         = { 0x0104, 15, 0, 0x0181, 0x1100 },
```

RK3588(S):1.5Gに限界。

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 6f7aa8ebc292..062116ad09e8 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -868,8 +868,8 @@ static const struct rockchip_combphy_grfcfg rk3588_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c1 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x0407 },
        /* pipe-grf */

-       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x22 },
-       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x2 },

+       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x00 },
+       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x0 },
         };

 static const struct clk_bulk_data rk3588_clks[] = {
```

RK3588(S): 3G までの限界。

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 6f7aa8ebc292..062116ad09e8 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -868,8 +868,8 @@ static const struct rockchip_combphy_grfcfg rk3588_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c1 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x0407 },
        /* pipe-grf */

-       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x22 },
-       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x2 },

+       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x11 },
+       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x1 },
         };

 static const struct clk_bulk_data rk3588_clks[] = {
```

### 5.5 RK356XでFBSが有効になっているのは? {#55-how-is-fbs-enabled-on-rk356x}

外部PMチップを使用する場合は、読み書き性能を向上できます。

カーネル 4.19 とカーネル 5.10 の場合、次のパッチを適用し、dtsi sata ノードを `compatible = "rockchip,rk-ahci", "snps,dwc-ahci";` に変更します。

```text
diff --git a/drivers/ata/ahci_platform.c b/drivers/ata/ahci_platform.c
index 3aab2e3d57f3..1825b33cc274 100644
--- a/drivers/ata/ahci_platform.c
+++ b/drivers/ata/ahci_platform.c
@@ -62,6 +62,9 @@ static int ahci_probe(struct platform_device *pdev)
        if (of_device_is_compatible(dev->of_node, "hisilicon,hisi-ahci"))
                hpriv->flags |= AHCI_HFLAG_NO_FBS | AHCI_HFLAG_NO_NCQ;

+       if (of_device_is_compatible(dev->of_node, "rockchip,rk-ahci"))
+               hpriv->flags |= AHCI_HFLAG_YES_FBS;
+
        port = acpi_device_get_match_data(dev);
        if (!port)
                port = &ahci_port_info;
@@ -88,6 +91,7 @@ static const struct of_device_id ahci_of_match[] = {
        { .compatible = "snps,dwc-ahci", },
        { .compatible = "hisilicon,hisi-ahci", },
        { .compatible = "cavium,octeon-7130-ahci", },
+       { .compatible = "rockchip,rk-ahci", },
        {},
 };
```

Kernel 6.1は異なるドライバを使用します。次のUボットパッチでこれを実装します。RK356X Uブートパッチ:

```text
diff --git a/arch/arm/mach-rockchip/rk3568/rk3568.c b/arch/arm/mach-rockchip/rk3568/rk3568.c
index 3b33322a6c7..89e0eb3ca5a 100644
--- a/arch/arm/mach-rockchip/rk3568/rk3568.c
+++ b/arch/arm/mach-rockchip/rk3568/rk3568.c
@@ -61,6 +61,13 @@ DECLARE_GLOBAL_DATA_PTR;

 #define EBC_PRIORITY_REG       (0xfe158008)

+#define SATA0_BASE_ADDR                        0xfc000000
+#define SATA1_BASE_ADDR                        0xfc400000
+#define SATA2_BASE_ADDR                        0xfc800000
+#define SATA_PI                                0xC
+#define SATA_PORT_CMD                  0x118
+#define SATA_FBS_ENABLE                        BIT(22)
+
 enum {
        /* PMU_GRF_GPIO0C_IOMUX_L */
        GPIO0C1_SHIFT           = 4,
@@ -945,6 +952,15 @@ int arch_cpu_init(void)
        writel((0x77771111), GRF_BASE + GRF_GPIO1C_IOMUX_L);
        writel((0x07770111), GRF_BASE + GRF_GPIO1C_IOMUX_H);
 #endif
+       /*
+        * Set SATA FBSCP and PORTS_IMPL for kernel drivers
+        */
+       writel(SATA_FBS_ENABLE, SATA0_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA0_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA1_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA1_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA2_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA2_BASE_ADDR + SATA_PI);
 #endif

        return 0;
```

RK3576 Uブートパッチ:

```text
diff --git a/arch/arm/mach-rockchip/rk3576/rk3576.c b/arch/arm/mach-rockchip/rk3576/rk3576.c
index c664c743f36..5758af56b13 100644
--- a/arch/arm/mach-rockchip/rk3576/rk3576.c
+++ b/arch/arm/mach-rockchip/rk3576/rk3576.c
@@ -94,6 +94,12 @@ DECLARE_GLOBAL_DATA_PTR;
 #define PMU1_CRU_GATE_CON03    0x080C
 #define PMU1_CRU_SOFTRST_CON03 0x0a0C

+#define SATA0_BASE_ADDR                        0x2a240000
+#define SATA1_BASE_ADDR                        0x2a250000
+#define SATA_PI                                0xC
+#define SATA_PORT_CMD                  0x118
+#define SATA_FBS_ENABLE                        BIT(22)
+
 #ifdef CONFIG_ARM64
 #include <asm/armv8/mmu.h>

@@ -400,6 +406,14 @@ int arch_cpu_init(void)
         * Module: GMAC0/1, MMU0/1(PCIe, SATA, USB3)
         */
        writel(0xffffff00, SYS_SGRF_BASE + SYS_SGRF_SOC_CON20);
+#else
+       /*
+        * Set SATA FBSCP and PORTS_IMPL for kernel drivers
+        */
+       writel(SATA_FBS_ENABLE, SATA0_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA0_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA1_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA1_BASE_ADDR + SATA_PI);
 #endif

 #if defined(CONFIG_ROCKCHIP_EMMC_IOMUX)
```

RK3588 Uブートパッチ:

```text
diff --git a/arch/arm/mach-rockchip/rk3588/rk3588.c b/arch/arm/mach-rockchip/rk3588/rk3588.c
index e42a1aef996..986bf56519b 100644
--- a/arch/arm/mach-rockchip/rk3588/rk3588.c
+++ b/arch/arm/mach-rockchip/rk3588/rk3588.c
@@ -102,6 +102,13 @@ DECLARE_GLOBAL_DATA_PTR;
 #define MMU600PHP_TCU_PRIORITY_REG     0xfdf3a808
 #define QOS_PRIORITY_LEVEL(h, l)       ((((h) & 7) << 8) | ((l) & 7))

+#define SATA0_BASE_ADDR                        0xfe210000
+#define SATA1_BASE_ADDR                        0xfe220000
+#define SATA2_BASE_ADDR                        0xfe230000
+#define SATA_PI                                0xC
+#define SATA_PORT_CMD                  0x118
+#define SATA_FBS_ENABLE                        BIT(22)
+
 #ifdef CONFIG_ARM64
 #include <asm/armv8/mmu.h>

@@ -1067,6 +1074,16 @@ int arch_cpu_init(void)
         */
        writel(QOS_PRIORITY_LEVEL(4, 4), MMU600PHP_TBU_PRIORITY_REG);
        writel(QOS_PRIORITY_LEVEL(4, 4), MMU600PHP_TCU_PRIORITY_REG);
+
+       /*
+        * Set SATA FBSCP and PORTS_IMPL for kernel drivers
+        */
+       writel(SATA_FBS_ENABLE, SATA0_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA0_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA1_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA1_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA2_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA2_BASE_ADDR + SATA_PI);
 #endif

        /* Select usb otg0 phy status to 0 that make rockusb can work at high-speed */
```

### 5.6 ディスクがスタンバイまたはスリープに入れる方法は? {#56-how-is-a-disk-put-into-standby-or-sleep}

停止中、ディスクをスタンバイまたはスリープして、破産した電力除去から損傷を避けるようにします。 下のコマンドの後、ディスクが回転を停止し、待機または眠りに入るのに10秒かかることがあります。 アクセスは再びそれを覚ます。 操業停止中に、ディスクをアンマウントして、さらなるシステムが読み込まれたり書きしたりするのを防ぐことができます。

```text
待机： busybox hdparm -y /dev/block/sda
休眠： busybox hdparm -Y /dev/block/sda
```

{% endraw %}
