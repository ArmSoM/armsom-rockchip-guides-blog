---
title: 'Rockchip HDMI 完全開発者ガイド: DRM、PHY、HDCP、Android およびトラブルシューティング'
description: 'Rockchip HDMI 完全開発者ガイド: DRM、PHY、HDCP、Android およびトラブルシューティング'
translation_key: 047-rockchip-hdmi
slug: 047-rockchip-hdmi
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- HDMI
- Rockchip
- DRM
- HDCP
- RK3588
- RK3576
keywords: ArmSoM Rockchi HDMI DRM PHY HDCP Android RK3588 RK3576
excerpt: 'Rockchip HDMI 完全開発者ガイド: DRM、PHY、HDCP、Android およびトラブルシューティング'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip HDMI 完全開発者ガイド: DRM、PHY、HDCP、Android およびトラブルシューティング

これは、中国語 V1.2.0 PDF (50 ページ) に基づく Rockchip HDMI プラットフォーム リファレンスです。英語の原本は提供されませんでした。英語とロシア語は完全な翻訳であり、すべての言語でローカライズされた代替テキストを含む中国語の PDF 図が使用されます。ソース製品の表には、RK322X/RK3328/RK3368/RK3399/RK3288/RK3528/RK356X/RK3588 および Linux 6.1/5.10/4.19/4.4 がリストされています。この本文では RK3576 についても説明しています。このグループ化されたテーブルは、すべての SoC/カーネルの組み合わせを確立するわけではありません。 ArmSoM で使用する前に、ボードの HDMI ルーティングとコネクタの可用性、SDK/BSP、カーネル ドライバー、PHY および Android/HWC のバージョンを確認してください。 ArmSoM ハードウェア検証は実行されませんでした。 50kHz I2C 測定、4K UI パフォーマンス、ログ、および認定診断は、ArmSoM テストではなくソースに属します。

[編集メモ](/docs/rockchip-hdmi/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . RockchipプラットフォームのHDMI {#1-hdmi-on-rockchip-platforms}

さまざまな Rockchip プラットフォームの HDMI 機能を以下に示します。

| 特徴 | RK3288 | RK3368 | RK322X | RK3328 | RK3399 | RK3528 | RK356X | RK3588 | RK3576 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 最大出力解像度 | 3840x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 7680x4320p60 | 4096x2160p120 |
| インターレースモード | N | N | Y | Y | Y | Y | Y | Y | Y |
| 4K60/50Hzのカラーフォーマット | RGB YCbCr444 YCbCr422 YCbCr420 (RK3288Wだけ) | YCbCr420 | YCbCr420 | YCbCr420 | RGB YCbCr444 YCbCr422 YCbCr420 | RGB YCbCr444 YCbCr422 YCbCr420 | RGB YCbCr444 YCbCr422 YCbCr420 | RGB YCbCr444 YCbCr420 | RGB YCbCr444 YCbCr422 YCbCr420 |
| 10ビット深度をサポート | Y | N | Y | Y | Y | Y | Y | Y | Y |
| HDMIバージョン | HDMI2.0 | HDMI2.0 | HDMI2.0 | HDMI2.0 | HDMI2.0 | HDMI2.0 | HDMI2.0 | HDMI2.1 | HDMI2.1 |

DRM:

DRM (ダイレクト レンダリング マネージャー) は、DRI (ダイレクト レンダリング インフラストラクチャ) のコンポーネントです。 Linux カーネル 4.4 以降では DRM が使用されます。 HDMI ドライバーのパスは次のとおりです。

```text
kernel/drivers/gpu/drm/rockchip/dw_hdmi-Rockchip.c
kernel/drivers/gpu/drm/rockchip/inno_hdmi.c

kernel/drivers/gpu/drm/bridge/synopsys/
```

## 2. . DRMフレームワークのHDMI {#2-hdmi-in-the-drm-framework}

### 2.1 HDMI ソフトウェア構成 {#21-hdmi-software-configuration}

#### 2.1.1 HDMI を有効にする {#211-enabling-hdmi}

HDMI を有効にするには、以下を追加します。

```text
&hdmi {
   status = "okay";

};
```

#### 2.1.2 VOPのバインド {#212-binding-a-vop}

Rockchip プラットフォームでは、HDMI、DP、CVBS などのディスプレイ インターフェイスの画像データは VOP から取得されます。

![中国産の原料、p.の技術的な図。 5月5日](/docs/rockchip-hdmi/assets/cn-p5-1.webp)

RK3288 や RK3399 などの 2 つの VOP を持つプラットフォームは、VOPB (4K) と VOPL (2K のみ) を提供します。これらは、2 つのディスプレイ インターフェイスにバインドでき、その割り当ては交換できます。各ディスプレイ インターフェイスは 1 つの VOP に結合することができます。

![中国産の原料、p.の技術的な図。 6 の 6](/docs/rockchip-hdmi/assets/cn-p6-1.webp)

DTS でディスプレイ ノードを有効にすると、そのインターフェイスの VOPB ポートと VOPL ポートの両方が有効になります。未使用の VOP ポートを無効にします。たとえば、HDMI を VOPB にバインドする場合は、次を追加します。

```text
&hdmi_in_vopl {
   status = "disabled";
};
```

逆に、HDMI を VOPL にバインドする場合は、次を追加します。

```text
&hdmi_in_vopb {
   status = "disabled";
};
```

この手順は、VOP が 1 つだけのプラットフォームでは不要です。

VOP2以降では、複数のVOPではなく複数のVP(Video Port)出力を含む1つのVOPがあります。

RK356X VOP-to-HDMI パスは以下の通りです。

![中国産の原料、p.の技術的な図。 6 の 6](/docs/rockchip-hdmi/assets/cn-p6-2.webp)

HDMIはVP0かVP1に結合できます。4K出力のためにVP0は推薦されます:

```text
&hdmi_in_vp0 {
   status = "okay";
};


&hdmi_in_vp1 {
   status = "disabled";
};
```

RK3588 VOP-to-HDMI パスは以下の通りです。

![中国産の原料、p.の技術的な図。 七五三十七](/docs/rockchip-hdmi/assets/cn-p7-1.webp)

RK3588 は、同一のパフォーマンスで 2 つの HDMITX インスタンスを実装しています。それぞれは VP0、VP1 または VP2 にバインドできます。

4Kまでの出力が十分である場合、HDMI0 と HDMI1 をそれぞれ VP0 および VP1 に結合して下さい:

```text
&hdmi0_in_vp0 {
   status = "okay";
};


&hdmi0_in_vp1 {
   status = "disabled";
};

&hdmi0_in_vp2 {
   status = "disabled";
};

&hdmi1_in_vp1 {
   status = "okay";
};
&hdmi1_in_vp0 {
   status = "disabled";
};


&hdmi1_in_vp2 {
   status = "disabled";
};
```

RK3588 で出力される 8K は、VP0 と VP1 を組み合わせる必要があります。 DTS では、HDMI インターフェイスを 8K から VP0 に結合します。 HDMI0 の例:

```text
&hdmi0_in_vp0 {
   status = "okay";
};


&hdmi0_in_vp1 {
   status = "disabled";
};

&hdmi0_in_vp2 {
   status = "disabled";
};
```

また、VOP ACLK を 800M に設定します。ソースは §3.1.4 を参照しています (古い相互参照。クロック構成は §2.1.4 にあります)。

RK3588 HDMIおよびeDPはCOMBPHYを共有します。 HDMI0 および eDP0 では、hdptxphy_hdmi0 は HDMI PHY ノードであり、hdptxphy0 は DTS の eDP PHY ノードです。

```text
hdptxphy0: phy@fed60000 {
   compatible = "rockchip,rk3588-hdptx-phy";

   reg = <0x0 0xfed60000 0x0 0x2000>;
   clocks = <&cru CLK_USB2PHY_HDPTXRXPHY_REF>, <&cru PCLK_HDPTX0>;
   clock-names = "ref", "apb";
   resets = <&cru SRST_P_HDPTX0>, <&cru SRST_HDPTX0_INIT>,
      <&cru SRST_HDPTX0_CMN>, <&cru SRST_HDPTX0_LANE>;
   reset-names = "apb", "init", "cmn", "lane";
   rockchip,grf = <&hdptxphy0_grf>;
   #phy-cells = <0>;
   status = "disabled";
};

hdptxphy_hdmi0: hdmiphy@fed60000 {
   compatible = "rockchip,rk3588-hdptx-phy-hdmi";

   reg = <0x0 0xfed60000 0x0 0x2000>;
   clocks = <&cru CLK_USB2PHY_HDPTXRXPHY_REF>, <&cru PCLK_HDPTX0>;
   clock-names = "ref", "apb";
   clock-output-names = "clk_hdmiphy_pixel0";
   #clock-cells = <0>;
   resets = <&cru SRST_HDPTX0>, <&cru SRST_P_HDPTX0>,
      <&cru SRST_HDPTX0_INIT>, <&cru SRST_HDPTX0_CMN>,
      <&cru SRST_HDPTX0_LANE>, <&cru SRST_HDPTX0_ROPLL>,
      <&cru SRST_HDPTX0_LCPLL>;
   reset-names = "phy", "apb", "init", "cmn", "lane", "ropll",
          "lcpll";
   rockchip,grf = <&hdptxphy0_grf>;
   #phy-cells = <0>;
   status = "disabled";
};
```

そのため、HDMI を使用する場合は、対応する eDP と eDP PHY を無効にします。 HDMI0 の例:

```text
&hdmi0 {
   status = "okay";
};


&hdptxphy_hdmi0 {
   status = "okay";
};

&edp0 {
   status = "disabled";
};

&hdptxphy0 {
   status = "disabled";
};
```

#### 2.1.3 ブートロゴの有効化 {#213-enabling-the-boot-logo}

U-Bootロゴが無効になっている場合、カーネルはブートロゴを表示できません。システムブートやアプリケーションが表示された後にのみ画像が表示されます。 U-Bootロゴを有効にするには、DTSでroute_hdmiを有効にしてください。

```text
&route_hdmi {
   status = "okay";

};
```

デュアル VOP プラットフォームでは、以下の connect で指定された VOP が HDMI にバインドされた VOP と一致する必要があります。一致しない場合、画像が破損する可能性があります。出典は §3.1.2 を参照しています。ここでの対応する結合セクションは §2.1.2 です。

```text
route_hdmi: route-hdmi {
   status = "disabled";
   logo,uboot = "logo.bmp";

   logo,kernel = "logo_kernel.bmp";
   logo,mode = "center";
   charge_logo,mode = "center";
   connect = <&vopb_out_hdmi>;
};
```

#### 2.1.4 VOP dclk を PLL にバインドする {#214-binding-vop-dclk-to-a-pll}

VOP/VP の dclk の PLL クロック ソースを HDMI に指定します。 RK322X、RK3328 および RK3528 HDMI は VOP/VP の固定インスタンスにバインドされ、常に HDMI PHY PLL を dclk ソースとして使用しているので、設定は必要ありません。

##### 2.1.4.1 RK3288 の PLL 結合 {#2141-pll-binding-on-rk3288}

RK3288 の VOPB／VOPL dclk には GPLL または CPLL を使用できます。いずれの PLL も分数分周に対応しないため、RK3288 の HDMI 出力は、594M を整数分周して得られる 4K60、1080P60、720P60 などの標準解像度に限られます。次は VOPB dclk に GPLL、VOPL dclk に CPLL を使う例です。

```text
&vopb {
      assigned-clocks = <&cru DCLK_VOP0>;
      assigned-clock-parents = <&cru PLL_GPLL>;

};

&vopl {
      assigned-clocks = <&cru DCLK_VOP1>;
      assigned-clock-parents = <&cru PLL_CPLL>;
};
```

##### 2.1.4.2 RK3399 の PLL 結合 {#2142-pll-binding-on-rk3399}

RK3399では、HDMI VOPのdclkをVPLLに結合します。 デュアルディスプレイの場合、他のVOP dclkをCPLLに結合します。 これは、任意のdclk周波数と独立した解像度を可能にします。 HDMIがVOPBにバインドされる場合の構成:

```text
&vopb {
   assigned-clocks = <&cru DCLK_VOP0_DIV>;
   assigned-clock-parents = <&cru PLL_VPLL>;

};
&vopl {
   assigned-clocks = <&cru DCLK_VOP1_DIV>;
   assigned-clock-parents = <&cru PLL_CPLL>;
}；
```

HDMI が VOPL にバインドされている場合:

```text
&vopb {
   assigned-clocks = <&cru DCLK_VOP0_DIV>;

   assigned-clock-parents = <&cru PLL_CPLL>;
};
&vopl {
   assigned-clocks = <&cru DCLK_VOP1_DIV>;
   assigned-clock-parents = <&cru PLL_VPLL>;
};
```

##### 2.1.4.3 RK356X の PLL 結合 {#2143-pll-binding-on-rk356x}

RK356Xでは、HDMIに結合されたVPのdclkはHPLLを使用する必要があります。 VP0の例:

```text
&vop {
      status = "okay";
      assigned-clocks = <&cru DCLK_VOP0>;

      assigned-clock-parents = <&pmucru PLL_HPLL>;
};
```

##### 2.1.4.4 RK3588/RK3576 の PLL 結合 {#2144-pll-binding-on-rk3588rk3576}

4K60 の上の RK3588 の出力のために、VOP ACLK を 800MHz に置きました:

```text
&vop {
      assigned-clocks = <&cru ACLK_VOP>;
      assigned-clock-rates = <800000000>;

      status = "okay";
};
```

RK3576 VOP ACLKは、専用の設定を必要としません。

RK3588 HDMI0/1は§2.1.2で記述されるようにVP0/1/2に結合できます。彼らのdclkの源はGPLL、HDMI0 PHY PLL、HDMI1 PHY PLLかV0PLLである場合もあります。

割り当てポリシーと制限については、Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf の §10.11 を参照してください。

RK3588/RK3576 の非標準解像度をサポートするために、VOP dclk ソースとして PHY PLL を使用します。

RK3588 DTSの設定:

```text
&display_subsystem {
   clocks = <&hdptxphy_hdmi_clk0>, <&hdptxphy_hdmi_clk1>;

   clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};

&hdptxphy_hdmi_clk0 {
   status = "okay";
};

&hdptxphy_hdmi_clk1 {
   status = "okay";
};
```

RK3576 DTSの設定:

```text
&display_subsystem {
   clocks = <&hdptxphy_hdmi>;
   clock-names = "hdmi0_phy_pll";

};
```

猫/sys/kernel/debug/clk/clk_summaryを実行して、DTSクロックの割り当てが有効になったことを検証します。

例えば、VP0 dclk が HDMI0 PHY PLL にバインドされると、dclk_vop0 はクロックツリーの clk_hdmiphy_pixel0 の下にある。

```text
xin24m                    26    28     0   24000000     0
  0 50000
  clk_usbdpphy_mipidcpphy_ref 2  2     0   24000000     0

  0 50000
  clk_usb2phy_hdptxrxphy_ref 11 11     0   24000000     0
  0 50000
    clk_hdmiphy_pixel0    2      3     0  594000000     0
  0 50000
      dclk_vop0           2      4     0  594000000     0
  0 50000
```

#### 2.1.5 の HDCP を RK3288/RK3399/RK3528/RK356X に有効活用して下さい {#215-enabling-hdcp-on-rk3288rk3399rk3528rk356x}

##### 2.1.5.1 HDCP 1.4 の有効化 {#2151-enabling-hdcp-14}

```text
&hdmi {
   hdcp1x-enable = <1>;

}
```

HDCP 1.4 を有効にした後、SDK RKTools ディレクトリ内のツールを使用して対応するキーをプロビジョニングします。ツールは Android のバージョンによって異なる場合があります。 FAE およびツールの README を参照してください。お客様ご自身で Digital Content Protection LLC からキーを取得する必要があります。

次のノードは HDCP を有効または無効にします。

```text
echo 1 > /sys/class/misc/hdmi_hdcp1x/enable
```

1 HDCP を有効にします。 0 は無効にします。

HDCP を有効にした後、次の方法を使用して動作を確認します。

次のノードから HDCP ステータスを読み取ります。

```text
cat /sys/class/misc/hdmi_hdcp1x/status
```

ステータス値の意味は次のとおりです。

| ステータスノード値 | 説明 |
| --- | --- |
| hdcpを無効にする | HDCP が無効になっています。 |
| hdcp_auth_start | HDCP認証を開始しました。 |
| hdcp_auth_success | 認証は成功しました。暗号化された映像の送信が始まります。 |
| hdcp_auth_fail | HDCP認証に失敗しました |

HDCP 1.4 をサポートしていないテレビと、HDCP 1.4 をサポートしているテレビを 1 台テストします。 HDCP を有効にすると、サポートされている TV では正常に表示されているのに、サポートされていない TV でピンク色の画面が表示される場合、ソースは HDCP が動作しているとみなします。

##### 2.1.5.2 HDCP 2.2 の有効化 {#2152-enabling-hdcp-22}

RK3288/RK3399/RK3528/RK356XはDRMの下でHDCP 2.2を支えます。 HDCP 1.4 は、最初に正しく動作しなければなりません。 HDCP 2.2 を以下のように有効化します。

HDCP 2.2 キーパッケージングツールとパッチパッケージを FAE から入手します。 README に従ってキーをパッケージ化し、パッチを適用します。

イメージを再構築してフラッシュし、次の方法で HDCP 2.2 を有効または無効にします。

```text
echo 1 > /sys/class/misc/hdcp2_node/enable
```

有効にした後、次の方法を使用して HDCP 2.2 を確認します。

HDCP 2.2 をサポートしていないテレビとサポートしているテレビを 1 台テストします。 HDCP を有効にすると、サポートされていない TV では白い画面が生成され、サポートされている TV では通常の出力が生成される場合、ソースは HDCP が動作しているとみなします。

HDCP 2.2 ステータスを次から読み取ります。

```text
cat /sys/class/misc/hdcp2_node/status
```

| ステータス値 | 説明 |
| --- | --- |
| hdcp2認証成功 | 認証に成功しました。 |
| hdcp2 を有効にしません | HDCP 2.2が無効になっています。 |
| hdcp2 認証なし | HDMI が切断されているか、デバイスが HDCP 2.2 をサポートしていません。 |
| すでに認証は成功していません | 認証に失敗しました。 |

認証が失敗した場合は、ソースで説明されている Redmine 問題トラッカーに次のログ ファイルをアップロードします。

```text
/cache/hdcp_tx0.log
```

あるいは、次のコマンドを使用してログをキャプチャします。

```text
logcat -s HDMI_HDCP2
dmesg | grep hdcp
```

#### 2.1.6 RK3588/RK3576 の HDCP の採用 {#216-enabling-hdcp-on-rk3588rk3576}

RK3588/RK3576サポートHDCP 1.4/2.3。DRM HDCPインターフェイスを介していずれかを有効にします。DRMプロパティ制御の有効化とレポートステータス。ベンダービジネス連絡先を介してhdcptest.cデモを入手してください。 デバッグ中に適度に使用できる。

Android モードテストのソース パス:

```text
external/libdrm/tests/modetest/
```

Linux では、Buildroot によってビルドされた modetest を使用します。 rootfs を構築した後のソース パスは次のようになります。

```text
buildroot/output/rockchip_rk3588/build/libdrm-2.4.115/testst/modetest/
```

modetest を使用した HDCP テストでは、次のプロパティが使用されます。

```text
Content Protection:
           flags: enum
           enums: Undesired=0 Desired=1 Enabled=2

           value: 2

Undesired：关闭hdcp
Desired：开启hdcp
Enabled：hdcp已经开启并认证成功

hdcp_encrypted:
           flags: range
           values: 0 2
           value: 2

hdcp认证等级：
   0：hdcp未认证。

   1：hdcp1.4。
   2：hdcp2.3。
```

モードテスト -w を使用して HDCP を有効にまたは無効にします。 事例:

```text
modetest -w 423:"Content Protection":1
------->开启hdcp，优先2.3，若电视不⽀持2.3或2.3认证失败，⾃动切换到1.4。


modetest -w 423:"Content Protection":0
------->关闭hdcp。
```

423 は HDMI コネクタ ID です。 modetest -c を使用してクエリします。

```text
rk3588_s:/ # modetest -c
trying to open device 'i915'...failed
trying to open device 'amdgpu'...failed

trying to open device 'radeon'...failed
trying to open device 'nouveau'...failed
trying to open device 'vmwgfx'...failed
trying to open device 'omapdrm'...failed
trying to open device 'exynos'...failed
trying to open device 'tilcdc'...failed
trying to open device 'msm'...failed
trying to open device 'sti'...failed
trying to open device 'tegra'...failed
trying to open device 'imx-drm'...failed
trying to open device 'rockchip'...done
Connectors:
id    encoder status   name        size (mm)  modes encoders

423   422  connected   HDMI-A-1    0x0        6     422
 modes:
      name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot)
 1920x1080 60 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync,
pvsync; type: preferred
 1920x1080 50 1920 2448 2492 2640 1080 1084 1089 1125 148500 flags: phsync,

pvsync; type: driver
 1280x720 60 1280 1390 1430 1650 720 725 730 750 74250 flags: phsync, pvsync;
type: driver
 1280x720 50 1280 1720 1760 1980 720 725 730 750 74250 flags: phsync, pvsync;
type: driver
 720x576 50 720 732 796 864 576 581 586 625 27000 flags: nhsync, nvsync; type:
driver
 720x480 60 720 736 798 858 480 489 495 525 27000 flags: nhsync, nvsync; type:
driver
```

詳細な手順については、Rockchip_RK3588_Developer_Guide_HDCP_CN.pdf を参照してください。

#### 2.1.7 DDC I2C 速度の設定 {#217-configuring-ddc-i2c-speed}

HDMI の接続/取り外し中に EDID の読み取りが失敗する場合は、DDC I2C 速度を下げてみてください。

```text
[ 163.026743] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.130075] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.233407] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!

[ 163.336741] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.440074] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.440110] dwhdmi-rockchip fdea0000.hdmi: failed to get edid
```

I2C の速度は、クロックの High および Low の継続時間によって調整されます。次の構成は、ArmSoM ハードウェアではなく、ソース環境で測定された 50kHz に対応します。

```text
&hdmi {
   ddc-i2c-scl-high-time-ns = <9625>;

   ddc-i2c-scl-low-time-ns = <10000>;
}
```

速度を変えるために比例して値の両方をスケールします。 例えば、100kHz の場合:

```text
&hdmi {
   ddc-i2c-scl-high-time-ns = <4812>;
   ddc-i2c-scl-low-time-ns = <5000>;

}
```

#### 2.1.8 HDMI 信号強度の設定 {#218-configuring-hdmi-signal-strength}

PCB 配線が異なれば、必要なドライブ強度も異なる場合があります。調整は、テレビの互換性の問題を調査するときに役立つ場合があります。

##### 2.1.8.1 RK322X/RK3328/RK3528/RK356Xの信号構成 {#2181-signal-configuration-on-rk322xrk3328rk3528rk356x}

###### 2.1.8.1.1 RK322X信号構成 {#21811-rk322x-signal-configuration}

DTSロックチップ、物理テーブルプロパティを使用してRK322X HDMI信号強度を設定します。 フォーマット:

```text
rockchip,phy-table =
     <165000000 0xaa 0x00 0x44 0x44 0x00 0x00 0x00

             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <340000000 0xaa 0x15 0x6a 0xaa 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <594000000 0xaa 0x15 0x7a 0xaa 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>;
```

例として上記の 340000000 行を使用すると、次のようになります。

| パラメータ | 説明 |
| --- | --- |
| 340000000 | この行の最大 TMDS クロック。情報源はまた、これは 165MHz 以下に適用され、340000000 の値と矛盾すると述べています。どちらも検証待ちのまま保持されます。 |
| 0xaa | データ レーン 0 スルー レート: bit[1:0] データ レーン 1 スルー レート: bit[3:2] データ レーン 2 スルー レート: bit[5:4] クロック レーン スルー レート: bit[7:6] スルー レート: 立ち上がり/立ち下がり時間を調整します。値を大きくすると短くなります。 |
| 0x15 | データ レーン 0 プリエンファシス: bit[1:0] データ レーン 1 プリエンファシス: bit[3:2] データ レーン 2 プリエンファシス: bit[5:4] プリエンファシス: 値が大きいほどプリエンファシスが増加します。 |
| 0x6a | データ レーン 2 スイング: ビット [3:0] クロック レーン スイング: ビット [7:4] スイング: 値を大きくすると振幅が増加します。 |
| 0xaa | データ レーン 0 スイング: ビット [3:0] データ レーン 1 スイング: ビット [7:4] スイング: 値を大きくすると振幅が増加します。 |
| 後続のすべてのゼロ値 | 未使用 |

###### 2.1.8.1.2 RK3328信号構成 {#21812-rk3328-signal-configuration}

DTSロックチップ、物理テーブルプロパティを使用してRK3328 HDMI信号強度を設定します。 フォーマット:

```text
rockchip,phy-table =
     <165000000 0x07 0x0a 0x0a 0x0a 0x00 0x00 0x08
             0x08 0x08 0x00 0xac 0xcc 0xcc 0xcc>,

     <340000000 0x0b 0x0d 0x0d 0x0d 0x07 0x15 0x08
             0x08 0x08 0x3f 0xac 0xcc 0xcd 0xdd>,
     <594000000 0x10 0x1a 0x1a 0x1a 0x07 0x15 0x08
             0x08 0x08 0x00 0xac 0xcc 0xcc 0xcc>;
```

例として上記の 340000000 行を使用すると、次のようになります。

| パラメータ | 説明 |
| --- | --- |
| 340000000 | この行の最大 TMDS クロック。情報源はまた、これは 165MHz 以下に適用され、340000000 の値と矛盾すると述べています。どちらも検証待ちのまま保持されます。 |
| 0x0b | クロック レーン スイング スイング: 値を大きくすると振幅が増加します。 |
| 0x0d | データ レーン 2 スイング スイング: 値を大きくすると振幅が増加します。 |
| 0x0d | データ レーン 1 のスイング スイング: 値を大きくすると振幅が増加します。 |
| 0x0d | データ レーン0 スイング スイング: 値を大きくすると振幅が増加します。 |
| 0x07 | データ レーン 0 プリエンファシス モード: ビット [0] データ レーン 1 プリエンファシス モード: ビット [1] データ レーン 2 プリエンファシス モード: ビット [2] プリエンファシス モード:0 -- フル モード 1 -- ハーフ モード |
| 0x15 | データ レーン 0 のプリエンファシス レベル: ビット [1:0] データ レーン 1 のプリエンファシス レベル: ビット [3:2] データ レーン 2 のプリエンファシス レベル: ビット [5:4] プリエンファシス レベル: 値が大きいほど強度が増加します。ゼロはそれを無効にします。 |
| 0x08 | データ レーン 2 プリエンファシス スイング: ビット[4:0] プリエンファシス スイング: 値を大きくすると振幅が増加します。 |
| 0x08 | データ レーン 1 のプリエンファシス スイング: bit[4:0] プリエンファシス スイング: 値を大きくすると振幅が増加します。 |
| 0x08 | データ レーン 0 のプリエンファシス スイング: bit[4:0] プリエンファシス スイング: 値を大きくすると振幅が増加します。 |
| 0x3f | データ レーン 0 プリエンファシス ドライバー パス ゲート: bit[0]、メイン ドライバー パス ゲート: bit[1] データ レーン 1 プリエンファシス ドライバー パス ゲート: bit[2]、メイン ドライバー パス ゲート: bit[3] データ レーン 2 プリエンファシス ドライバー パス ゲート: bit[4]、メイン ドライバー パス ゲート: bit[5] クロック レーン プリエンファシス ドライバー パス ゲート: bit[6]、メイン ドライバー パス ゲート: bit[7] パスを有効にするには 1 を書き込みます。 |
| 0xac | データ レーン 2 プリエンファシス 2 番目の遅延ゲート: bit[0]、プリエンファシス 1 番目の遅延ゲート: ビット[1] データ レーン 2 メイン ドライバーの 2 番目の遅延ゲート: ビット[2]、メイン ドライバーの 1 番目の遅延ゲート: ビット[3] クロック レーン プリエンファシスの 2 番目の遅延ゲート: ビット[4]、プリエンファシスの 1 番目の遅延ゲート: ビット[5] クロック レーン メイン ドライバーの 2 番目の遅延ゲート: ビット[6]、メイン ドライバーの 1 番目の遅延ゲート: ビット[7] 遅延を有効にするには 1 を書き込みます。 |

| パラメータ | 説明 |
| --- | --- |
| 0xcc | データ レーン 0 プリエンファシス 2 番目の遅延ゲート: bit[0]、プリエンファシス 1 番目の遅延ゲート: ビット[1] データ レーン 0 メイン ドライバー 2 番目の遅延ゲート: ビット[2]、メイン ドライバー 1 番目の遅延ゲート: ビット[3] データ レーン 1 プリエンファシス 2 番目の遅延ゲート: ビット[4]、プリエンファシス 1 番目の遅延ゲート: ビット[5] データ レーン 1 メイン ドライバー 2 番目の遅延ゲート: ビット[6]、メイン ドライバーの最初の遅延ゲート: ビット[7] 遅延を有効にするには 1 を書き込みます。 |
| 0xcd | データ レーン 2 遅延時間: bit[3:0] クロック レーン遅延時間: bit[7:4] 遅延時間: 値を大きくすると遅延が増加します。 |
| 0xdd | データ レーン 0 遅延時間: bit[3:0] データ レーン 1 遅延時間: bit[7:4] 遅延時間: 値が大きいほど遅延が増加します。 |

###### 2.1.8.1.3 RK3528信号構成 {#21813-rk3528-signal-configuration}

DTSロックチップ、物理テーブルプロパティを使用してRK3528 HDMI信号強度を設定します。 フォーマット:

```text
rockchip,phy-table =
     <165000000 0x03 0x04 0x0c 0x12 0x00 0x00 0x00

             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <340000000 0x03 0x04 0x0c 0x12 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <594000000 0x02 0x08 0x0d 0x18 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>;
```

例として上記の 340000000 行を使用すると、次のようになります。

| パラメータ | 説明 |
| --- | --- |
| 340000000 | この行の最大 TMDS クロック。情報源はまた、これは 165MHz 以下に適用され、340000000 の値と矛盾すると述べています。どちらも検証待ちのまま保持されます。 |
| 0x03 | クロックレーン電流バイアス制御: 0x00:320uA 0x0f:920uA 40uAステップ |
| 0x04 | データレーン電流バイアス制御: 0x00:320uA 0x0f:920uA 40uAステップ |
| 0x0c | クロック レーン スイング: ビット[4:0] スイング: 値を大きくすると振幅が増加します。 |
| 0x12 | データ レーン スイング: ビット[4:0] ESD イベント検出しきい値: ビット[7:5] スイング: 値を大きくすると振幅が増加します。 ESD イベント検出しきい値: 値を大きくすると、しきい値が増加します。 |
| 0x00 | プリカーソル プリエンファシス:bit[2:0] ポストカーソル プリエンファシス:bit[7:4] プリエンファシス: 値を大きくすると強度が増加します。ゼロはそれを無効にします。 |
| 後続のすべてのゼロ値 | 未使用 |

##### 2.1.8.2 RK3288/RK3368/RK3399/RK356Xの信号構成 {#2182-signal-configuration-on-rk3288rk3368rk3399rk356x}

RK3288/RK3368/RK3399/RK356XをDTSのロックチップ、phy-tableによって構成します。 フォーマット:

`<PIXELCLOCK PHY_CKSYMTXCTRL PHY_TXTERM PHY_VLEVCTRL>`.

PIXELCLOCK は、その行がカバーする最大ピクセル クロック周波数です。

PHY_CKSYMTXCTRL(登録0x09)はHDMIの事前エンファシスとエッジゲレンデを調整します。プレエンファシスまたはスループの増加により、データ上昇/落下ゲレンデが増加し、移行時間を短縮します。

ビット[0]: クロックイネーブル。ビット[3:1]: データのプリエンファシス。ビット[4:5]: DATA スループ ブースト (ソース ビット範囲の表記は保持されます)。

PHY_TXTERM (登録0x19)は終了抵抗を調節します。

Bit[0:2]: 値が大きいほど、終端抵抗が大きくなります。

PHY_VLEVCTRL (登録0x0e)はHDMI信号の広さを調整します。Bit[0:4]はtmds_clk +/-振幅を制御します。低値が大きい振幅を与えます。Bit[5:9]は、同じ逆の関係とtmds_data +/-振幅を制御します。

例:

```text
&hdmi {
rockchip,phy-table =
   <74250000 0x8009 0x0004 0x0272>,

   <165000000 0x802b 0x0004 0x0209>,
   <297000000 0x8039 0x0005 0x028d>,
   <594000000 0x8039 0x0000 0x019d>,
   <000000000 0x0000 0x0000 0x0000>;
};
```

行 <74250000 0x8009 0x0004 0x0272> ピクセルクロックで適用します 74.25MHz (720p): PHY_CKSYMTXCTRL=0x8009、PHY_TXTERM=0x0004 と PHY_VLEVCTRL=0x0272. 変更後、変更を確認するには、Cat /sys/kernel/debug/dw-hdmi/phy で値を登録します。

#### 2.1.9 特別な解像度の追加 {#219-adding-special-resolutions}

##### 2.1.9.1 タイミング定義の追加 {#2191-adding-timing-definitions}

DRMは既にほとんどのタイミングをサポートしていますが、HDMI画面を回転させるなど、いくつかの特殊な解像度は欠落することがあります。 kernel/drivers/gpu/drm/drm_edid.cのdrm_dmt_modesへのエントリ:

```text
/* 0x58 - 4096x2160@59.94Hz RB */
{ DRM_MODE("4096x2160", DRM_MODE_TYPE_DRIVER, 556188, 4096, 4104,

     4136, 4176, 0, 2160, 2208, 2216, 2222, 0,
     DRM_MODE_FLAG_PHSYNC | DRM_MODE_FLAG_NVSYNC) },
```

| パラメータ | 説明 |
| --- | --- |
| "4096x2160" | モード名: hdisplay x vdisplay |
| DRM_MODE_TYPE_DRIVER | モード タイプ: DRM_MODE_TYPE_DRIVER を置いて下さい |
| 556188 | ピクセルクロック |
| 4096 | 水平アクティブピクセル |
| 4104 | 水平同期開始 |
| 4136 | 水平同期終了 |
| 4176 | 1 行あたりの総ピクセル数 |
| 0 | hskew、通常は0 |
| 2160 | フレームあたりのアクティブなライン |
| 2208 | 垂直同期開始 |
| 2216 | 垂直同期終了 |
| 2222 | フレームごとの総ライン数 |
| 0 | vscan、通常は0 |
| 更新 | 表示フレームレート |
| DRM_MODE_FLAG_PHSYNC \| DRM_MODE_FLAG_NVSYNC | hsync/vsync 極性; フラグは: DRM_MODE_FLAG_PHSYNC (1&lt;&lt;0) DRM_MODE_FLAG_NHSYNC (1&lt;&lt;1) DRM_MODE_FLAG_PVSYNC (1&lt;&lt;2) DRM_MODE_FLAG_NVSYNC (1&lt;&lt;3) DRM_MODE_FLAG_INTERLACE (1&lt;&lt;4) |

上の表は各パラメータを説明しています。ソースではタイミングの定義について §3.2.4 を参照しています。この参照はこの版の番号と一致しないため、確認する必要があります。

##### 2.1.9.2 RK322X/RK3328/RK3528 に PLL の設定を追加 {#2192-adding-pll-settings-on-rk322xrk3328rk3528}

RK322X/RK3328/RK3528 に特別な解像度を追加するには、HDMI-PHY-PLL の設定が必要です。 ソースは、計算の §2.1.5.2 を参照しています。 そのセクションでは HDCP を懸念しているため、クロスリファレンスは未解決です。

DRM で PHY 設定を追加する場合は、PRE-PLL テーブル pre_pll_cfg_table に行を追加します。 POST-PLLテーブルpost_pll_cfg_tableは、PHY対応の解像度をすべてカバーし、追加の行を必要としません。 パス:

```text
kernel/drivers/phy/rockchip/phy-Rockchip-inno-hdmi-phy.c
```

```text
static const struct pre_pll_config pre_pll_cfg_table[] = {
   { 27000000, 27000000, 1, 90, 3, 2, 2, 10, 3, 3, 4, 0, 0},
   { 27000000, 33750000, 1, 90, 1, 3, 3, 10, 3, 3, 4, 0, 0},
   { 40000000, 40000000, 1, 80, 2, 2, 2, 12, 2, 2, 2, 0, 0},
   { 40000000, 50000000, 1, 100, 2, 2, 2, 1, 0, 0, 15, 0, 0},
   { 59341000, 59341000, 1, 98, 3, 1, 2, 1, 3, 3, 4, 0, 0xE6AE6B},

   { 59400000, 59400000, 1, 99, 3, 1, 1, 1, 3, 3, 4, 0, 0},
   { 59341000, 74176250, 1, 98, 0, 3, 3, 1, 3, 3, 4, 0, 0xE6AE6B},
   { 59400000, 74250000, 1, 99, 1, 2, 2, 1, 3, 3, 4, 0, 0},
   { 65000000, 65000000, 1, 130, 2, 2, 2, 1, 0, 0, 12, 0, 0},
   { 65000000, 81250000, 3, 325, 0, 3, 3, 1, 0, 0, 10, 0, 0},
   { 71000000, 71000000, 3, 284, 0, 3, 3, 1, 0, 0, 8, 0, 0},
   { 71000000, 88750000, 3, 355, 0, 3, 3, 1, 0, 0, 10, 0, 0},
   { 74176000, 74176000, 1, 98, 1, 2, 2, 1, 2, 3, 4, 0, 0xE6AE6B},
   { 74250000, 74250000, 1, 99, 1, 2, 2, 1, 2, 3, 4, 0, 0},
   { 74176000, 92720000, 4, 494, 1, 2, 2, 1, 3, 3, 4, 0, 0x816817},
   { 74250000, 92812500, 4, 495, 1, 2, 2, 1, 3, 3, 4, 0, 0},
   { 83500000, 83500000, 2, 167, 2, 1, 1, 1, 0, 0, 6, 0, 0},

   { 83500000, 104375000, 1, 104, 2, 1, 1, 1, 1, 0, 5, 0, 0x600000},
   { 85750000, 85750000, 3, 343, 0, 3, 3, 1, 0, 0, 8, 0, 0},
   { 88750000, 88750000, 3, 355, 0, 3, 3, 1, 0, 0, 8, 0, 0},
   { 88750000, 110937500, 1, 110, 2, 1, 1, 1, 1, 0, 5, 0, 0xF00000},
   {108000000, 108000000, 1, 90, 3, 0, 0, 1, 0, 0, 5, 0, 0},
   {108000000, 135000000, 1, 90, 0, 2, 2, 1, 0, 0, 5, 0, 0},
   {119000000, 119000000, 1, 119, 2, 1, 1, 1, 0, 0, 6, 0, 0},
   {119000000, 148750000, 1, 99, 0, 2, 2, 1, 0, 0, 5, 0, 0x2AAAAA},
   {148352000, 148352000, 1, 98, 1, 1, 1, 1, 2, 2, 2, 0, 0xE6AE6B},
   {148500000, 148500000, 1, 99, 1, 1, 1, 1, 2, 2, 2, 0, 0},
   {148352000, 185440000, 4, 494, 0, 2, 2, 1, 3, 2, 2, 0, 0x816817},
   {148500000, 185625000, 4, 495, 0, 2, 2, 1, 3, 2, 2, 0, 0},
   {162000000, 162000000, 1, 108, 0, 2, 2, 1, 0, 0, 4, 0, 0},

   {162000000, 202500000, 1, 135, 0, 2, 2, 1, 0, 0, 5, 0, 0},
   {296703000, 296703000, 1, 98, 0, 1, 1, 1, 0, 2, 2, 0, 0xE6AE6B},
   {297000000, 297000000, 1, 99, 0, 1, 1, 1, 0, 2, 2, 0, 0},
   {296703000, 370878750, 4, 494, 1, 2, 0, 1, 3, 1, 1, 0, 0x816817},
   {297000000, 371250000, 4, 495, 1, 2, 0, 1, 3, 1, 1, 0, 0},
   {593407000, 296703500, 1, 98, 0, 1, 1, 1, 0, 2, 1, 0, 0xE6AE6B},
   {594000000, 297000000, 1, 99, 0, 1, 1, 1, 0, 2, 1, 0, 0},
   {593407000, 370879375, 4, 494, 1, 2, 0, 1, 3, 1, 1, 1, 0x816817},
   {594000000, 371250000, 4, 495, 1, 2, 0, 1, 3, 1, 1, 1, 0},
   {593407000, 593407000, 1, 98, 0, 2, 0, 1, 0, 1, 1, 0, 0xE6AE6B},
   {594000000, 594000000, 1, 99, 0, 2, 0, 1, 0, 1, 1, 0, 0},
   {    ~0UL,  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}

};

static const struct post_pll_config post_pll_cfg_table[] = {
   {33750000, 1, 40, 8, 1},
   {33750000, 1, 80, 8, 2},
   {33750000, 1, 10, 2, 4},
   {74250000, 1, 40, 8, 1},
   {74250000, 18, 80, 8, 2},
   {74250000, 1, 20, 4, 8},
   {148500000, 2, 40, 4, 3},
   {148500000, 1, 10, 2, 8},
   {297000000, 4, 40, 2, 3},
   {297000000, 2, 20, 2, 8},

   {594000000, 8, 40, 1, 3},
   {594000000, 4, 20, 1, 8},
   {    ~0UL, 0, 0, 0, 0}
};
```

pre_pll_config を指示し、post_pll_config を指示する定義は続きます。 Linux 4.4/4.19 では、Linux 3.10 から ext_pll_config_tab を効果的に分割します。

```text
struct pre_pll_config {
   unsigned long pixclock;

   unsigned long tmdsclock;
   u8 prediv;
   u16 fbdiv;
   u8 tmds_div_a;
   u8 tmds_div_b;
   u8 tmds_div_c;
   u8 pclk_div_a;
   u8 pclk_div_b;
   u8 pclk_div_c;
   u8 pclk_div_d;
   u8 vco_div_5_en;
   u32 fracdiv;
};


struct post_pll_config {
   unsigned long tmdsclock;
   u8 prediv;
   u16 fbdiv;
   u8 postdiv;
   u8 version;
};
```

pre_pll_config変数:

| パラメータ | 説明 |
| --- | --- |
| ピククロック | HDMI出力モードのピクセルクロック |
| tmdsクロック | HDMI出力モードのTMDSクロック |
| プレディブ | 前pll-前分周器 |
| fbdiv | pre-pll-フィードバック分周器 |
| tmds_div_a | tmds-ディビデラ |
| tmds_div_b | tmds-ディバイダーb |
| tmds_div_c | tmds-ディバイダーc |
| pclk_div_a | pclk-ディビデラ |
| pclk_div_b | pclk-ディバイダーb |
| pclk_div_c | pclk-分周器 |
| pclk_div_d | pclk-分周器 |
| vco_div_5_en | pin_hd20_pclkがVCO / 5から直接来るかどうか;特定の時計に使用されます |
| フラクディブ | pre-pll-フラクショナルフィードバック分周器 |

post_pll_config変数:

| パラメータ | 説明 |
| --- | --- |
| tmdsクロック | HDMI出力モードのTMDSクロック |
| プレディブ | ポスト PLL プレディバイダ |
| fbdiv | post-pll-フィードバック分周器 |
| ポストディビジョン | ポスト PLL ポストディバイダ |
| バージョン | チップ リビジョン: クロックとリビジョンによって POST-PLL を選択します。 1: RK322X および初期の RK322XH サンプル (TMDS &lt;=74.25MHz)。 2: TMDS &lt;=74.25MHz での生産 RK322XH。 3: RK322X/RK322XH (TMDS >74.25MHz)、同一の設定を使用。 4: 一部の RK322X 部品は POST VCO=1080MHz では不安定ですが、270MHz では安定しているため、個別の処理が必要です。 8: RK3528 固有の設定。 |

TMDS CLOCK=74.25MHz は、RK3328 シリコンの製造に向け、PST-PLL の設定を以下のように選択します。

(1) post_pll_cfg_table の TMDS のブロック間隔を調べて下さい。 74.25MHzでは、33.75MHz < TMDS CLOCK <= 74.25MHzは、以下の2つのエントリを選択します。

```text
{74250000, 1, 40, 8, 1},
{74250000, 18, 80, 8, 2},
```

(2)チップリビジョンで選択します。TMDS CLOCK <= 74.25MHz で RK3328 を生成するために、version=2 を選択し、次のようになります。

```text
{74250000, 18, 80, 8, 2},
```

(3) 最終的な値は、prediv=18, fbdiv=80, postdiv=8 です。Linux 3.10 ドライバーでは、ppll_nd, ppll_nf, ppll_no に ext_pll_config_tab を指示します。これは、RK3328 と TMDS CLOCK <= 74.25MHz の生産なので、RK322XH_V1_PLL_TABLE へのエントリを追加します。

##### 2.1.9.3 新規設定をRK3288/RK3368/RK3399/RK356Xに追加 {#2193-adding-pll-settings-on-rk3288rk3368rk3399rk356x}

RK3288/RK3368/RK3399/RK356X の HDMI-PHY-PLL の設定は rockchip_mpll_cfg および rockchip_mpll_cfg_420 で貯えられます:

```text
static const struct dw_hdmi_mpll_config rockchip_mpll_cfg[] = {
   {

      30666000, {
         { 0x00b3, 0x0000 },
         { 0x2153, 0x0000 },
         { 0x40f3, 0x0000 },
      },
   }, {
      36800000, {
         { 0x00b3, 0x0000 },
         { 0x2153, 0x0000 },
         { 0x40a2, 0x0001 },
      },
   }, {

      46000000, {
         { 0x00b3, 0x0000 },
         { 0x2142, 0x0001 },
         { 0x40a2, 0x0001 },
      },
   }, {
```

パス:

```text
kernel/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
```

rockchip_mpll_cfgはRGB/YUV444/YUV422を構成します;rockchip_mpll_cfg_420はYUV420を構成します。

dw_hdmi_mpll_configの定義:

```text
struct dw_hdmi_mpll_config {
      unsigned long mpixelclock;

      struct {
           u16 cpce;
           u16 gmp;
      } res[DW_HDMI_RES_MAX];
};
```

パラメータの説明:

| パラメータ | 説明 |
| --- | --- |
| ピクセルクロック | ピクセルクロック |
| CPCE | OPMODE_PLLCFGレジスタ値 |
| GMP | PLLGMPCTRLレジスタ値 |

最初に rockchip_mpll_cfg エントリを例に使用します。

```text
static const struct dw_hdmi_mpll_config rockchip_mpll_cfg[] = {
   {
      30666000, {

         { 0x00b3, 0x0000 },
         { 0x2153, 0x0000 },
         { 0x40f3, 0x0000 },
      },
   }, {
```

HDMI ドライバーは、まず、色フォーマットが YUV420 かどうかを確認します。もしそうなら、rockchip_mpll_cfg_420 を選択します。そうでなければ、rockchip_mpll_cfg を選択します。30666000 は、30666000 以下にピクセルクロックへのエントリが適用されることを意味します。 {0x00b3、0x0000}、0x0000} と {0x40f3、0x0000} は 8-、10-bit および 12bit の各ソースに対応する 8 ビットの実装モードと 8bit の動作をサポートしているだけです。

パラメータ値は、PHYデータシートが必要です。HDMI-PHY-PLL設定を追加するには、FAEに必須ピクセルクロックを提供し、上記の規則に従って、供給された構成をrockchip_mpll_cfgまたはrockchip_mpll_cfg_420に追加します。

##### 2.1.9.4 RK3588/RK3576 に PLL の設定を追加する {#2194-adding-pll-settings-on-rk3588rk3576}

RK3588/RK3576 ドライバーは PLL の周波数を自動的に計算します。 解像度を追加すると、別の PLL 構成は必要ありません。

PLL の割り当てについては、§2.1.4 を参照してください。

#### 2.1.10 オーディオを有効にする {#2110-enabling-audio}

RK3368 と RK3288 では、HDMI サウンドカードとコーデックはデフォルトで共有されます。この設定を検証します。

```text
&hdmi_analog_sound {
      status = "okay";

}
```

RK3399、HDMIおよびDPの共有のサウンド カード:

```text
&hdmi_dp_sound {
         status = "okay";

};
```

### 2.2 Android 表示フレームワークの構成 {#22-android-display-framework-configuration}

Rockchip は、製品要件に合わせてディスプレイを構成するために、Android ディスプレイ フレームワークにシステム プロパティを追加します。

#### 2.2.1 プライマリおよびセカンダリのディスプレイ インターフェイス {#221-primary-and-secondary-display-interfaces}

| プロパティ | 機能 |
| --- | --- |
| sys.hwc.device.primary ベンダー.hwc.device.primary (Android 9.0 以降で使用) | プライマリ ディスプレイ インターフェイスの割り当て |
| sys.hwc.device.extend Vendor.hwc.device.extend (Android 9.0 以降で使用) | セカンダリ ディスプレイ インターフェイスの割り当て |

これら 2 つのプロパティを製品構成ディレクトリの system.prop に追加します。次に例を示します。

```text
device/rockchip/rk3368/rk3368_box/system.prop
```

デフォルトでは、これらのプロパティが設定されていない場合、CVBS/MIPI/LVDSなどのホットプラグサポートなしでインターフェイスが初期化され、ホットプラグ対応のHDMI/DPインターフェイスが二次になります。 通常、各ロールは1つのインタフェースを持っています。 例えば、RK3399 BOX SDKはHDMIプライマリとDPセカンダリにデフォルトです。

```text
sys.hwc.device.primary=HDMI-A
sys.hwc.device.extend=DP
```

Android 9.0 以降、プロパティは次のように変更されます。

```text
vendor.hwc.device.primary=HDMI-A
vendor.hwc.device.extend=DP
```

プライマリまたはセカンダリなロールに複数のインターフェイスが割り当てられている場合、ホットプラグ対応デバイスは優先されます。例えば、デフォルトのRK3368 BOX SDKの設定は次のとおりです。

```text
sys.hwc.device.primary=HDMI-A,TV
```

Android 9.0 以降、プロパティは次のように変更されます。

```text
vendor.hwc.device.primary=HDMI-A,TV
```

HDMI が接続されている場合、プライマリ ディスプレイは HDMI を使用します。切断された状態では CVBS が使用されます。プライマリ フレームバッファの解像度は動的に変更できないため、2 つ以上のインターフェイスがプライマリとして機能する場合は明示的に設定します。インターフェース名は hardware/rockchip/hwcomposer/drmresources.cpp で定義されます。

```text
struct type_name connector_type_names[] = {
   { DRM_MODE_CONNECTOR_Unknown, "unknown" },//未知接⼝
   { DRM_MODE_CONNECTOR_VGA, "VGA" }, //VGA

   { DRM_MODE_CONNECTOR_DVII, "DVI-I" },//DVI，暂不⽀持
   { DRM_MODE_CONNECTOR_DVID, "DVI-D" },//DVI，暂不⽀持
   { DRM_MODE_CONNECTOR_DVIA, "DVI-A" },//DVI，暂不⽀持
   { DRM_MODE_CONNECTOR_Composite, "composite" },//不⽀持
   { DRM_MODE_CONNECTOR_SVIDEO, "s-video" },//S端⼦

   { DRM_MODE_CONNECTOR_LVDS, "LVDS" },//LVDS
   { DRM_MODE_CONNECTOR_Component, "component" },//分量信号YPbPr
   { DRM_MODE_CONNECTOR_9PinDIN, "9-pin DIN" },//不⽀持
   { DRM_MODE_CONNECTOR_DisplayPort, "DP" },//DP
   { DRM_MODE_CONNECTOR_HDMIA, "HDMI-A" },//HDMI A型⼝
   { DRM_MODE_CONNECTOR_HDMIB, "HDMI-B" },//HDMI B型⼝，不⽀持
   { DRM_MODE_CONNECTOR_TV, "TV" },// CVBS
   { DRM_MODE_CONNECTOR_eDP, "eDP" },//EDP
   { DRM_MODE_CONNECTOR_VIRTUAL, "Virtual" },//不⽀持
   { DRM_MODE_CONNECTOR_DSI, "DSI" },//MIPI
};
```

#### 2.2.2 プライマリインターフェイスとセカンダリインターフェイスのクエリ {#222-querying-primary-and-secondary-interfaces}

これらの読み取り専用プロパティは、それぞれプライマリ出力インターフェイスとセカンダリ出力インターフェイスの名前を返します。

| プロパティ | 機能 |
| --- | --- |
| sys.hwc.device.main ベンダー.hwc.device.main (Android 9.0 以降で使用) | プライマリ出力インターフェイスのクエリ |
| sys.hwc.device.aux ベンダー.hwc.device.main (Android 9.0 以降で使用) | セカンダリ出力インターフェイスのクエリ |

#### 2.2.3 フレームバッファ解像度 {#223-framebuffer-resolution}

フレームバッファ解像度は、HDMI 出力解像度ではなく、UI の描画に使用される解像度です。それらが異なる場合、スケーリングが適用されます。フレームバッファ解像度を次のように設定します。

```text
persist.sys.framebuffer.main=1920x1080
```

Android 9.0 以降、プロパティは次のように変更されます。

```text
persist.vendor.framebuffer.main=1920x1080
```

#### 2.2.4 解像度フィルタリング {#224-resolution-filtering}

初期解像度リストは不必要に大きくなる可能性があります。したがって、SDK HWC モジュールは、ホワイトリストを使用してフィルタリングします。

```text
device/rockchip/common/resolution_white.xml
```

HWC は、この構成ファイルを上方に渡す前に、この構成ファイルを使用して初期リストをフィルタリングします。 XML 内の各解像度ブロックは、許可される解像度を定義します。フィールドは次のとおりです。

| フィールド | 説明 |
| --- | --- |
| 時計 | ピクセルクロック |
| ディスプレイ | 水平アクティブピクセル |
| hsync_start | 水平同期開始 |
| hsync_end | 水平同期終了 |
| h合計 | 1 行あたりの総ピクセル数 |
| スキュー | 水平方向の歪み、通常は 0 |
| vディスプレイ | フレームあたりのアクティブなライン |
| vsync_start | 垂直同期開始 |
| vsync_end | 垂直同期終了 |
| vtotal | フレームごとの総ライン数 |
| vscan | フレームスキャン値、通常は0 |
| 更新 | 表示フレームレート |
| フラグ | 旗の定義: DRM_MODE_FLAG_PHSYNC (1&lt;&lt;0) DRM_MODE_FLAG_NHSYNC (1&lt;&lt;1) DRM_MODE_FLAG_PVSYNC (1&lt;&lt;2) DRM_MODE_FLAG_NVSYNC (1&lt;&lt;3) DRM_MODE_FLAG_INTERLACE (1&lt;&lt;4) |
| ヴィック | HDMI によって定義される VIC。未定義の場合は0を使用します |

タイミングの定義を以下に示します。

![中国産の原料、p.の技術的な図。 日 時 時 分](/docs/rockchip-hdmi/assets/cn-p31-1.webp)

#### 2.2.5 HDMI 設定オプション {#225-hdmi-settings-options}

システム設定アプリは、UI を通じて HDMI 解像度やその他のプロパティを変更できます。

Android 7.x では、デフォルトで HDMI 設定が表示されます。 Android 8.x 以降の場合、デバイスの下の製品ディレクトリにこのプロパティを追加します。

```text
BOARD_SHOW_HDMI_SETTING := true
```

デフォルトでは、UI にはセカンダリ ディスプレイ設定のみが表示されます。これを変更するには、package/apps/Settings の HdmiSettings.java を編集します。

```text
int value = SystemProperties.getInt("persist.hdmi.ui.state", ???);
```

交換してください？セカンダリ ディスプレイ UI の場合は 0、プライマリ ディスプレイ UI の場合は 1、または両方の場合は 2。

### 2.3 一般的なデバッグ方法 {#23-common-debugging-methods}

#### 2.3.1 VOP ステータスの検査 {#231-inspecting-vop-status}

次のコマンドを使用して VOP ステータスを検査します。

```text
cat /sys/kenrel/debug/dri/0/summary
```

![中国産の原料、p.の技術的な図。 日 時 分](/docs/rockchip-hdmi/assets/cn-p32-1.webp)

上のログは、HDMIに接続されたRK3399から出力されます。 3種類の情報を提供します。

VOP ステータス: VOPB は有効で、VOPL は無効です。

コネクタの状態: VOPB は HDMI を供給します。 bus_format=0x2025 は YUV444 8 ビットを意味します。 output_mode=0x0f は VOP 出力バスが ROCKCHIP_OUT_MODE_AAAA を使用しており、 1920x1080P60 を出力します。一般的な bus_format 値はカーネル uapi/linux/media-bus-format.h で定義されます。

```text
#define MEDIA_BUS_FMT_RGB888_1X24  0x100a //RGB888
#define MEDIA_BUS_FMT_RGB101010_1X30 0x1018 //RGB101010
#define MEDIA_BUS_FMT_YUV8_1X24    0x2025 //YUV444 8bit

#define MEDIA_BUS_FMT_YUV10_1X30   0x2016 //YUV444 10bit
#define MEDIA_BUS_FMT_UYYVYY8_0_5X24 0x2026 //YUV420 8bit
#define MEDIA_BUS_FMT_UYYVYY10_0_5X30 0x2027 //YUV420 10bit
```

output_mode の共通値は drivers/gpu/drm/rockchip/rockchip_drm_vop.h で定義されます:

```text
#define ROCKCHIP_OUT_MODE_P888 0
#define ROCKCHIP_OUT_MODE_P666 1
#define ROCKCHIP_OUT_MODE_P565 2

#define ROCKCHIP_OUT_MODE_S888 8
#define ROCKCHIP_OUT_MODE_S888_DUMMY 12
#define ROCKCHIP_OUT_MODE_YUV420 14
/* for use special outface */
#define ROCKCHIP_OUT_MODE_AAAA 15
```

レイヤー構成: win0 と win2 が有効になっています。win2 は 29x37 の ARGB バッファ、29x37 の宛先ウィンドウと左上の座標 (385,543) を使用します。win0 は 3840x2160 の NV12 バッファー、1920x1080 の宛先ウィンドウと左上の座標 (0,0) を使用します。

#### 2.3.2 コネクタの状態の検査 {#232-inspecting-connector-status}

/sys/class/drm は、ドライバーが登録されたグラフィックデバイスをリストします。以下の RK3399 BOX ディレクトリには、HDMI と DP を表す card0-HDMI-A-1 と card0-DP-1 が含まれています。

![中国産の原料、p.の技術的な図。 ツイート](/docs/rockchip-hdmi/assets/cn-p33-1.webp)

たとえば、card0-HDMI-A-1 には次のものが含まれます。

有効: 有効状態。

ステータス: 接続状態。

モード: 現在の出力解像度。

モード: 接続されたデバイスでサポートされている解像度。

Audioformat: 接続されたデバイスでサポートされているオーディオ形式。

Edid: 接続デバイスの EDID; cat edid > /data/edid.bin で保存します。

#### 2.3.3 HDMI 動作の検査 {#233-inspecting-hdmi-operation}

次のコミットが存在する場合、HDMI 動作を検査できます。

```text
commit eaca91814449199b1e6ad0b9fe0bba2215497c97
Author: Zheng Yang <zhengyang@rock-chips.com>

Date: Mon Nov 27 16:56:21 2017 +0800

      drm: bridge: dw-hdmi: add hdmi status debugfs node
```

現在の HDMI 出力ステータスを次のコマンドで読み取ります。

```text
cat /sys/kernel/debug/dw-hdmi/status
```

![中国産の原料、p.の技術的な図。 ツイート](/docs/rockchip-hdmi/assets/cn-p33-2.webp)

![中国産の原料、p.の技術的な図。 日 時 時 分](/docs/rockchip-hdmi/assets/cn-p34-1.webp)

HDMI 出力ステータスは PHY 状態を報告します。詳細は、PHY が有効な場合にのみ表示されます。

Pixel Clk は、現在の出力ピクセル クロックです。

TMDS Clk は、現在の HDMI キャラクター レートです。

色フォーマットはRGB、YUV444、YUV422またはYUV420です。

色深度は 8 ビット、10 ビット、12 ビット、または 16 ビットです。

Colorimeryは色規格を識別します: ITU.BT601、ITU.BIT709 または ITU.BT2020 (保持されるソースの綴り)。

EOTF は、HDR 電気光学伝達関数を識別します。

| EOTF | 意味 |
| --- | --- |
| サポートされていません | HDMI は HDR 情報を送信できません |
| 未定義 | 未定義 |
| オフ | HDR 情報は送信されませんでした |
| SDR | SDR カーブ |
| ST2084 | ST2084 EOTFの特長 |
| HLG | HLG EOTF |

(x0,y0),(x1,y1),(x2,y2),(white x,white y), max lum,min lum,max cll,maxfall は静的 HDR 記述子の値です。 ソースの状態は、EOTF 値 SDR, ST2084 または HLG のみ表示されます。

次のコマンドを使用して HDMI コントローラ レジスタを読み取ります。

```text
cat /sys/kenrel/debug/dw-hdmi/ctrl
```

会員登録も変更可能です。 0xF8 を 0x1000 を登録するために書き込むため:

```text
echo 1000 f8 > /sys/kenrel/debug/dw-hdmi/ctrl
```

RK3288/RK3368/RK3399 の HDMI PHY の記録を読んで下さい:

```text
cat /sys/kenrel/debug/dw-hdmi/phy
```

PHY は、コントローラーの書き込みに似ています。 0x8002 を 0x06 を登録するために書き込む:

```text
echo 06 8002 > /sys/kenrel/debug/dw-hdmi/phy
```

#### 2.3.4 HDMI CEC ステータスの検査 {#234-inspecting-hdmi-cec-status}

次のコマンドを使用して HDMI CEC ステータスを読み取ります。

```text
cat /sys/kernel/debug/cec/cec0/status
```

![中国産の原料、p.の技術的な図。 日 時 分](/docs/rockchip-hdmi/assets/cn-p35-1.webp)

上記の出力は次のことを意味します。

構成済み: CEC アダプターが構成されているかどうか。 1=はい、0=いいえ。

構成: 構成が進行中かどうか。 1=進行中、0=終了または未開始。

phys_addr:CECの物理的な住所;f.f.f.fは物理的なアドレスが得られることを意味しません。

LA の数: 論理アドレス数。通常は 1 ですが、まれに 2 になります。

LAマスクは、境界論理アドレスを(<1<logical_address)と表しています。例えば、4で右にシフトした0x0010は、アドレス4、すなわち11で右にシフトされた0x0800は、アドレス11を示す1になります。0x0000は、誰がバインドされるかを意味します。

has CEC follower は、受信した CEC メッセージがユーザー空間によって処理されることを意味します。パススルー モードでは、カーネルが CEC コア メッセージを処理せず、すべてのメッセージをユーザー空間に転送することを意味します。

pending transfers は、送信を待機している CEC メッセージの数です。

#### 2.3.5 HDMI の強制的なオンまたはオフ {#235-forcing-hdmi-on-or-off}

HDMIを強制的にオンにします:

```text
echo on > /sys/class/drm/card0-HDMI-A-1/status
```

HDMIを強制的にオフにします:

```text
echo off > /sys/class/drm/card0-HDMI-A-1/status
```

ホットプラグ検出を復元します。

```text
echo detect > /sys/class/drm/card0-HDMI-A-1/status
```

#### 2.3.6 コマンドラインからの解像度の設定 {#236-setting-resolution-from-the-command-line}

Android の解像度は、コマンド ラインからプロパティを設定することで変更できます。以下で説明するように、[設定] で解像度を変更すると、対応するプロパティも更新されます。

##### 2.3.6.1 Android 7.x および 8.x の解像度 {#2361-resolution-on-android-7x-and-8x}

| プロパティ | 説明 |
| --- | --- |
| persist.sys.resolution.main | タイミングを使用して主解像度を設定します。ソース参照 §3.2.4 (ここでは §2.2.4)。 |
| persist.sys.resolution.aux | タイミングを使用して二次解像度を設定します。ソース参照 §3.2.4 (ここでは §2.2.4)。 |
| sys.display.タイムライン | 表示タイムラインを更新します。新しい解像度ごとに 1 ずつ増加します。 |

persist.sys.resolution.mainとpersist.sys.resolution.auxを通じてプライマリ/セカンダリの解像度を設定します。 各変更後、sys.display.timelineを1ずつ増やし、マウスを動かすなどUIアップデートをトリガーして適用します。 事例:

4K60を設定:

```text
setprop persist.sys.resolution.main 3840x2160@60-3840-4016-4104-4400-2160-2168-2178-2250-5
setprop sys.display.timeline 1
```

1080p60を設定します。

```text
setprop persist.sys.resolution.main 1920x1080@60-1920-2008-2052-2200-1080-1084-1089-1125-5
setprop sys.display.timeline 2
```

720P60 を設定します。

```text
setprop persist.sys.resolution.main 1280x720@60.00-1390-1430-1650-725-730-750-5

setprop sys.display.timeline 3
```

480P60 を設定します。

```text
setprop persist.sys.resolution.main 720x480@59.94-736-798-858-489-495-525-a
setprop sys.display.timeline 4
```

##### 2.3.6.2 Android 9.0 以降の解像度 {#2362-resolution-on-android-90-and-later}

新旧の Android 9.0 リリースでは、HWC バージョンに応じて異なる解像度プロパティが使用されます。新しい Android 9.0 SDK 以降の Android バージョンでは、新しいプロパティが使用されます。

```text
commit 6f772a162893dd0242b6644fa32166e1ac15b2c0
Author: libin <bin.li@rock-chips.com>
Date: Wed May 12 15:00:05 2021 +0800


   DrmConnector : Add UpdateDisplayMode function

   In order to adapt to the three-screen version.

   The hwc switching resolution will be in accordance with
the following priority:
 1.persist.vendor.resolution.<Connector-type>-<Connector-ID>
 2.persist.vendor.resolution.main(aux)

 3.baseparameter(if exist)
 4.use "Auto"

Version: 1.1.137

Signed-off-by: libin <bin.li@rock-chips.com>
Change-Id: I73e216047ed5423929d7a091572d717c4ffdf50c
```

上記のコミットを含む HWC は、新しいプロパティを使用します。

| プロパティ | 説明 |
| --- | --- |
| persist.vendor.resolution.HDMI-A-0 | HDMI0の解像度を設定します。HDMI1のHDMI-A-1を使用します。値はそのタイミングです。 ソース参照§3.2.4(ここでは、§2.2.4)。 |
| ベンダー.ディスプレイ.タイムライン | 表示タイムラインを更新します。新しい解像度ごとに 1 ずつ増加します。 |

上記の変更を行わないと、HWC は古いプロパティを使用します。

| プロパティ | 説明 |
| --- | --- |
| persist.vendor.resolution.main | タイミングを使用して主解像度を設定します。ソース参照 §3.2.4 (ここでは §2.2.4)。 |
| persist.vendor.resolution.aux | タイミングを使用して二次解像度を設定します。ソース参照 §3.2.4 (ここでは §2.2.4)。 |
| ベンダー.ディスプレイ.タイムライン | 表示タイムラインを更新します。新しい解像度ごとに 1 ずつ増加します。 |

persist.vendor.resolution.mainとpersist.vendor.resolution.auxを通じてプライマリ/セカンダリの解像度を設定します。 各変更後、vendor.display.timeline を 1 ずつ増やし、マウスを動かすことで UI の更新をトリガーします。 事例:

4K60を設定:

```text
setprop persist.vendor.resolution.main 3840x2160@60-3840-4016-4104-4400-2160-2168-2178-2250-5

setprop vendor.display.timeline 1
```

1080p60を設定します。

```text
setprop persist.vendor.resolution.main 1920x1080@60-1920-2008-2052-2200-1080-1084-1089-1125-5

setprop vendor.display.timeline 2
```

720P60 を設定します。

```text
setprop persist.vendor.resolution.main 1280x720@60.00-1390-1430-1650-725-730-750-5
setprop vendor.display.timeline 3
```

480P60 を設定します。

```text
setprop persist.vendor.resolution.main 720x480@59.94-736-798-858-489-495-525-
a
setprop vendor.display.timeline 4
```

#### 2.3.7 コマンドラインからの色の設定 {#237-setting-color-from-the-command-line}

Android カラー出力は、コマンドライン プロパティを通じて設定できます。以下で説明するように、[設定] で色を変更すると、これらのプロパティも更新されます。

##### 2.3.7.1 Android 7.x および 8.x のカラー {#2371-color-on-android-7x-and-8x}

| プロパティ | 説明 |
| --- | --- |
| 永続化.sys.color.main | 形式深さとして第一次色を、例えば置きます。 8ビットコンポーネント(24ビットRGB)のRGB-8bit フォーマット: RGB、YCBCR444、YCBCR422、YCBCR420。 深さ: 8bit、10bit。 |
| persist.sys.color.aux | 二次色を設定します。パラメータはプライマリと一致します。 |
| sys.display.タイムライン | 表示タイムラインを更新します。新しい解像度ごとに 1 ずつ増加します。 |

persist.sys.color.main と persist.sys.color.aux を使用してプライマリ/セカンダリーカラーを設定します。 変更後1でsys.display.timelineを増加させ、マウスを動かすなどのUI更新をトリガーします。 事例:

```text
setprop persist.sys.color.main RGB-8bit
setprop sys.display.timeline 1
```

出力を 8 ビット コンポーネント深度の RGB (24 ビット RGB) に設定します。

##### 2.3.7.2 Android 9.0 以降のカラー {#2372-color-on-android-90-and-later}

§2.3.6.2 の解像度設定 (ソースには §3.3.6.2 と記載されています) と同様に、古い Android バージョンと新しい Android バージョンでは異なる色のプロパティが使用されます。

```text
commit 6f772a162893dd0242b6644fa32166e1ac15b2c0
Author: libin <bin.li@rock-chips.com>

Date: Wed May 12 15:00:05 2021 +0800

   DrmConnector : Add UpdateDisplayMode function

   In order to adapt to the three-screen version.
The hwc switching resolution will be in accordance with
the following priority:

 1.persist.vendor.resolution.<Connector-type>-<Connector-ID>
 2.persist.vendor.resolution.main(aux)
 3.baseparameter(if exist)
 4.use "Auto"

Version: 1.1.137

Signed-off-by: libin <bin.li@rock-chips.com>
Change-Id: I73e216047ed5423929d7a091572d717c4ffdf50c
```

上記のコミットを含む HWC は、新しいプロパティを使用します。

| プロパティ | 説明 |
| --- | --- |
| persist.vendor.color.HDMI-A-0 | HDMI0色を設定し、HDMI1用HDMI-A-1を使用してください。 フォーマット: 色深さ、例えば。 8ビットコンポーネント(24ビットRGB)のRGB-8bit フォーマット: RGB、YCBCR444、YCBCR422、YCBCR420。 深さ: 8bit、10bit。 |
| ベンダー.ディスプレイ.タイムライン | 表示タイムラインを更新します。新しい解像度ごとに 1 ずつ増加します。 |

上記の変更を行わないと、HWC は古いプロパティを使用します。

| プロパティ | 説明 |
| --- | --- |
| persist.vendor.color.main | 形式深さとして第一次色を、例えば置きます。 8ビットコンポーネント(24ビットRGB)のRGB-8bit フォーマット: RGB、YCBCR444、YCBCR422、YCBCR420。 深さ: 8bit、10bit。 |
| persist.vendor.color.aux | 二次色を設定します。パラメータはプライマリと一致します。 |
| ベンダー.ディスプレイ.タイムライン | 表示タイムラインを更新します。新しい解像度ごとに 1 ずつ増加します。 |

persist.vendor.color.mainとpersist.vendor.color.auxを使用してプライマリ/セカンダリ色を設定します。 各変更後、vendor.display.timeline を 1 ずつ増やし、マウスを動かすなど UI の更新をトリガーします。 事例:

```text
setprop persist.vendor.color.main RGB-8bit
setprop vendor.display.timeline 1
```

8 ビット コンポーネント深度 (24 ビット RGB) で RGB 出力を設定します。

#### 2.3.8 オーバースキャン設定 {#238-overscan-settings}

テレビの違いにより、画像が画面からはみ出したり、黒い境界線が残ったりすることがあります。これを修正するには、オーバースキャン スケーリングを調整します。

Android では、コマンドライン プロパティまたは設定を通じてオーバースキャンを変更できます。以下で説明するように、設定は対応するプロパティも更新します。

##### 2.3.8.1 Android 7.x および 8.x でのオーバースキャン {#2381-overscan-on-android-7x-and-8x}

| プロパティ | 説明 |
| --- | --- |
| persist.sys.overscan.main | プライマリオーバースキャンを設定します。形式: 左、上、右、下をオーバースキャンします。これらは、左、上、右、下のオーバースキャン値を指定します。最小値 = 1;最大値はpersist.sys.overscan.max、または未設定の場合は100です。 |
| persist.sys.overscan.aux | 二次オーバースキャンを設定します。パラメータはプライマリと一致します。 |

例:

```text
setprop persist.sys.overscan.main "overscan 70,70,70,70"
```

オーバースキャンを 4 方向すべてで 70 に設定します。

##### 2.3.8.2 Android 9.0 以降のオーバースキャン {#2382-overscan-on-android-90-and-later}

§2.3.6.2 (ソース参照: §3.3.6.2) のように、Android バージョンに従ってプロパティを選択します。

新しいプロパティ:

| プロパティ | 説明 |
| --- | --- |
| persist.vendor.overscan.HDMI-A-0 | HDMI0 のオーバースキャン (ソースは色を言います); HDMI1 のための HDMI-A-1 を使用して下さい。 フォーマット: オーバースキャン左、上、右、下は値を指定して下さい。 これらは左、上、右および下は過スキャンの価値を割り当てます。 最小=1; 最高は persist.vendor.overscan.max、または unset なら 100 です。 |

古いプロパティ:

| プロパティ | 説明 |
| --- | --- |
| persist.vendor.overscan.main | プライマリオーバースキャンを設定します。形式: 左、上、右、下をオーバースキャンします。これらは、左、上、右、下のオーバースキャン値を指定します。最小値 = 1;最大値はpersist.vendor.overscan.max、または未設定の場合は100です。 |
| persist.vendor.overscan.aux | 二次オーバースキャンを設定します。パラメータはプライマリと一致します。 |

例:

```text
setprop persist.vendor.overscan.main "overscan 70,70,70,70"
```

オーバースキャンを 4 方向すべてで 70 に設定します。

#### 2.3.9 明るさ、コントラスト、彩度、色相 {#239-brightness-contrast-saturation-and-hue}

Android では、コマンドライン プロパティと設定を通じてこれらのパラメーターがサポートされています。以下で説明するように、設定は対応するプロパティを更新します。

##### 2.3.9.1 Android 7.x および 8.x の明るさ、コントラスト、彩度、色相 {#2391-brightness-contrast-saturation-and-hue-on-android-7x-and-8x}

| BCSH | 範囲 | 説明 |
| --- | --- | --- |
| 明るさ | 整数 0 ～ 100、デフォルトは 50 | persist.sys.brightness.mainpersist.sys.brightness.aux |
| コントラスト | 整数 0 ～ 100、デフォルトは 50 | persist.sys.contrast.mainpersist.sys.contrast.aux |
| 彩度 | 整数 0 ～ 100、デフォルトは 50 | persist.sys.saturation.mainpersist.sys.saturation.aux |
| 色相 | 整数 0 ～ 100、デフォルトは 50 | persist.sys.hue.mainpersist.sys.hue.aux |

例:

```text
setprop persist.sys.brightness.main 70
setprop vendor.display.timeline 1
```

persist.sys.brightness.main を通じてプライマリ ディスプレイの明るさを設定します。変更するたびに、vendor.display.timeline を 1 ずつインクリメントし、マウスの移動などの UI 更新をトリガーします。この古い Android セクションのソースのベンダー プロパティは、検証が行われるまで保持されます。

##### 2.3.9.2 Android 9.0 以降の明るさ、コントラスト、彩度、色相 {#2392-brightness-contrast-saturation-and-hue-on-android-90-and-later}

§2.3.6.2 (ソース参照: §3.3.6.2) のように、Android バージョンに従ってプロパティを選択します。

新しいプロパティ:

| BCSH | 範囲 | 説明 |
| --- | --- | --- |
| 明るさ | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.brightness.HDMI-A-0 |
| コントラスト | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.contrast.HDMI-A-0 |
| 彩度 | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.saturation.HDMI-A-0 |
| 色相 | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.hue.HDMI-A-0 |

古いプロパティ:

| BCSH | 範囲 | 説明 |
| --- | --- | --- |
| 明るさ | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.brightness.mainpersist.vendor.brightness.aux |
| コントラスト | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.contrast.mainpersist.vendor.contrast.aux |
| 彩度 | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.saturation.mainpersist.vendor.saturation.aux |
| 色相 | 整数 0 ～ 100、デフォルトは 50 | persist.vendor.hue.mainpersist.vendor.hue.aux |

例:

```text
setprop persist.vendor.brightness.main 70
setprop sys.display.timeline 1
```

persist.vendor.brightness.main を使用してプライマリ ディスプレイの明るさを設定し、変更するたびに Vendor.display.timeline を 1 ずつ増分してから、マウスの移動などの UI 更新をトリガーします。

### 2.4 トラブルシューティング {#24-troubleshooting}

#### 2.4.1 接続または解像度の変更後に信号がない、サポートされていない形式、不安定な画像または色の点/線が表示される {#241-no-signal-unsupported-format-unstable-picture-or-colored-dotslines-after-connection-or-resolution-changes}

(1) 現在の HDMI 解像度を確認します (§2.3.2、ソース参照 §3.3.2)。

(2) HDMI 解像度を下げ、TV が正常に表示されるかどうかを確認します (§2.3.6、ソース参照 §3.3.6)。

(3) 正常な HDMI ケーブルを試してください。

(4) ステップ 2 または 3 でイメージが復元される場合、通常は物理信号の互換性が関係します。さらに分析するためにハードウェアを検査し、HDMI 信号を測定します。

(5) HDMI 信号が要件を満たさない場合は、HDMI PHY 設定を調整します (§2.1.8、ソースは§3.1.7 を参照)。

#### 2.4.2 ビデオ再生中に信号がないか、サポートされていない形式が発生する {#242-no-signal-or-unsupported-format-during-video-playback}

カーネル DTS がビデオ関連の DDR 周波数スケーリングを有効にするかどうかを確認します。その場合は、auto-freq-en = <0> を設定します。この診断テストの自動スケーリングを無効にします。

```text
dmc: dmc {
     compatible = "rockchip,rk3328-dmc";

     devfreq-events = <&dfi>;
     clocks = <&cru SCLK_DDRCLK>;
     clock-names = "dmc_clk";
     operating-points-v2 = <&dmc_opp_table>;
     ddr_timing = <&ddr_timing>;
     upthreshold = <40>;
     downdifferential = <20>;
     system-status-freq = <
           /*system status   freq(KHz)*/
           SYS_STATUS_NORMAL 786000
           SYS_STATUS_REBOOT 786000
           SYS_STATUS_SUSPEND 786000
           SYS_STATUS_VIDEO_1080P 786000

           SYS_STATUS_VIDEO_4K 786000
           SYS_STATUS_VIDEO_4K_10B 933000
           SYS_STATUS_PERFORMANCE 933000
           SYS_STATUS_BOOST  933000
     >;
     auto-min-freq = <786000>;
     auto-freq-en = <0>;
     #cooling-cells = <2>;
     status = "disabled";
```

#### 2.4.3 一部のテレビで信号がない、黒い画面または破損が発生する {#243-no-signal-black-screen-or-corruption-on-some-tvs}

(1) 現在の HDMI 解像度を確認します (§2.3.2、ソース参照 §3.3.2)。

(2) HDMI 解像度を下げて、ディスプレイを確認します (§2.3.6、ソース参照 §3.3.6)。

(3) 正常な HDMI ケーブルを試してください。

(4) ステップ 2 または 3 の後の回復は、通常、HDMI の物理信号の互換性を示します。ハードウェアを検査し、HDMI 信号をテストします。

(5) 信号が要件を満たさない場合は、HDMI PHY 設定を調整します (§2.1.8、ソースリファレンス §3.1.7)。

(6) HDMI 信号が要件を満たしている場合は、次のレジスタ値を変更してみてください。

```text
kernel\drivers\gpu\drm\bridge\synopsys\dw-hdmi.c
/* HDMI Initialization Step B.4 */
static void dw_hdmi_enable_video_path(struct dw_hdmi *hdmi)
{

   /* control period minimum duration */
   hdmi_writeb(hdmi, 12, HDMI_FC_CTRLDUR);
```

重度に223までのHDMI_FC_CTRLDURを増加させ、通常のディスプレイが戻ってくるかどうかを確認します。

#### 2.4.4 EDID 読み取りが失敗した場合のデフォルトの解決策 {#244-default-resolution-when-edid-reads-fail}

```text
Commit 727e0fe68d8f422698f4e257cb7c04f90b8692c0
Author: xuhuicong xhc@rock-chips.com

Date: Tue Sep 26 17:32:56 2017 +0800
drm/edid: output common tv resolution and hdmi mode if no read the correct edid
Change-Id: Ib7379340e8c1d59382553d21b60165fe5fb371e8
Signed-off-by: xuhuicong xhc@rock-chips.com
```

上記コミットの提示で、def_modesを必要なVICに変更します。以下の例では、720P60に4対応しています。

```text
kernel\drivers\gpu\drm\bridge\synopsys\dw-hdmi.c
```

```text
static int dw_hdmi_connector_get_modes(struct drm_connector *connector)
{
   struct dw_hdmi *hdmi = container_of(connector, struct dw_hdmi,

                  connector);
   struct edid *edid;
   struct drm_display_mode *mode;
   const u8 def_modes[6] = {4, 16, 31, 19, 17, 2};
   struct drm_display_info *info = &connector->display_info;
```

#### 2.4.5 特定の出力解像度の強制 {#245-forcing-a-specific-output-resolution}

EDID制限を無視し、RK3288/RK3368/RK3399/RK356Xの解像度を強制するには、このコミットをチェックしてください。

```text
commit b318f175080ca98173d75fcf436beeee64092303
Author: Algea Cao <algea.cao@rock-chips.com>
Date: Fri Nov 17 09:55:52 2023 +0800


   drm/bridge: synopsys: Support hdmi force output

   Support hdmi output specific resolution and color format
   regardless of whether hdmi is connected.

   Signed-off-by: Algea Cao <algea.cao@rock-chips.com>
   Change-Id: I228a74d128aa818166f589798897729473d97610
```

RK3588/RK3576 では、このコミットをチェックします。

```text
commit ed5631fa515a297b45cef5a1330b516f56e113dc
Author: Algea Cao <algea.cao@rock-chips.com>

Date: Thu Dec 28 10:16:17 2023 +0800

   drm/bridge: dw-hdmi-qp: Support hdmi force output

   Support hdmi output specific resolution and color format
   regardless of whether hdmi is connected.

   Signed-off-by: Algea Cao <algea.cao@rock-chips.com>
   Change-Id: I3f18aeb04427846e06b6a4397a4c6df77bbbcab2
```

これらのコミットを使用して、必要な解像度とカラー形式を DTS で直接構成します。

```text
&hdmi {
      status = "okay";

      force-output;
      force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
      force_timing {
           clock-frequency = <594000000>;
           hactive = <3840>;
           vactive = <2160>;
           hback-porch = <296>;
           hfront-porch = <176>;
           vback-porch = <72>;
           vfront-porch = <8>;
           hsync-len = <88>;
           vsync-len = <10>;
           hsync-active = <1>;

           vsync-active = <1>;
           de-active = <0>;
           pixelclk-active = <0>;
      };
};
```

(1) Force-output: HDMI 出力を強制するフラグ。

(2)force-bus-format: 指定されたカラーフォーマットを強制します。

(3) force_timing:指定の決断のタイミングを強制して下さい。

これらのコミットが存在しない場合は、次の変更を適用します。

![中国産の原料、p.の技術的な図。 480 の](/docs/rockchip-hdmi/assets/cn-p46-1.webp)

読みやすいソースコードの転写。スクリーンショット自体はトリミングされています。これは完全に適用可能なパッチではありません。

```text
diff --git a/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c b/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c
index 5ed021b..9a7f18c 100644
--- a/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c
+++ b/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c
@@ -2497,7 +2497,7 @@ static int dw_hdmi_connector_get_modes(struct drm_connector *connector)
                                             connector);
        struct edid *edid;
        struct drm_display_mode *mode;
-       const u8 def_modes[6] = {4, 16, 31, 19, 17, 2};
+       const u8 def_modes[6] = {107, 16, 31, 19, 17, 2};
        struct hdr_static_metadata *metadata =
                        &connector->display_info.hdmi.hdr_panel_metadata;
        int i, ret = 0;
@@ -2506,6 +2506,7 @@ static int dw_hdmi_connector_get_modes(struct drm_connector *connector)
                return 0;

        edid = drm_get_edid(connector, hdmi->ddc);
+       edid = NULL;
        if (edid) {
                dev_dbg(hdmi->dev, "got edid: width[%d] x height[%d]\n",
                        edid->width_cm, edid->height_cm);
diff --git a/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c b/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
index bdc96cd4..6653dfa 100644
--- a/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
+++ b/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
@@ -488,10 +488,12 @@ dw_hdmi_rockchip_mode_valid(struct drm_connector *connector,
         * If sink max TMDS Clock < 340MHz, we should check the mode pixel
         * clock > 340MHz is YCbCr420 or not.
         */
+#if 0
        if (mode->clock > 340000 &&
            connector->display_info.max_tmds_clock < 340000 &&
            !drm_mode_is_420(&connector->display_info, mode))
                return MODE_BAD;
+#endif

        if (!encoder) {
```

(1) 最初に def_mode 配列要素を、目的の解像度 VIC に設定します。

(2) EDID = NULL を設定し、EDID が読み込まれているかどうかに関係なく、EDID のパスを強制し、def_modes を使用する。

(3) 強制4Kの場合は、図に示したコードもコメントアウトして4Kの制限を解除します。

4K30 以上のモードで HDMI 2.0 解像度を強制する場合は、シンクが SCDC 通信を必要とするかどうかを確認してください。その場合、HDMI DDC が機能する必要があります。強制出力は HDMI ホットプラグをサポートしていません。

#### 2.4.6 リカバリ中に HDMI が表示されない {#246-no-hdmi-display-in-recovery}

Recovery はデュアル ディスプレイもホットプラグもサポートしていません。 HDMI 出力の場合、存在しない場合は以下の変更を追加し、HDMI が既に接続されている状態で起動します。

![中国産の原料、p.の技術的な図。 480 の](/docs/rockchip-hdmi/assets/cn-p46-2.webp)

読みやすいソースコードの転写。スクリーンショット自体はトリミングされています。これは完全に適用可能なパッチではありません。

```text
diff --git a/minui/graphics_drm.cpp b/minui/graphics_drm.cpp
index 03e33b7..f4d5fc7 100644
--- a/minui/graphics_drm.cpp
+++ b/minui/graphics_drm.cpp
@@ -295,6 +295,7 @@ static drmModeConnector *find_main_monitor(int fd, drmModeRes *resources,
    int modes;
    /* Look for LVDS/eDP/DSI connectors. Those are the main screens. */
    unsigned kConnectorPriority[] = {
+       DRM_MODE_CONNECTOR_HDMIA,
        DRM_MODE_CONNECTOR_LVDS,
        DRM_MODE_CONNECTOR_eDP,
        DRM_MODE_CONNECTOR_DSI,
```

#### 2.4.7 設定で HDMI 解像度を変更できない {#247-settings-cannot-change-hdmi-resolution}

(1) プライマリ/セカンダリの割り当てと設定構成を確認します (§2.2.1 および §2.2.5、ソース参照 §3.2.1 および §3.2.5)。

(2) 解像度のプロパティを確認します (§2.3.6、ソース参照 §3.3.6)。

(3) Android 9.x 以降は RkOutputManager が必要です。このコミットに RK3399 コードを更新してください。

![中国産の原料、p.の技術的な図。 人気カテゴリー](/docs/rockchip-hdmi/assets/cn-p47-1.webp)

読みやすいソースコードの転写。スクリーンショット自体はトリミングされています。これは完全に適用可能なパッチではありません。

```text
commit 3550c7dd16aea55c67b58e45d42301d94216f665
Author: Wh <wanghang@rock-chips.com>
Date:   Wed Apr 3 15:56:06 2019 +0800

    rk3399: mid add hdmi config

    Change-Id: I0705b537f9fe110bb06ae6390caaa8886f8d36a6
    Signed-off-by: wh <wanghang@rock-chips.com>

wh@ubuntu:~/3399_9.0/device/rockchip/rk3399$
```

(4) 他の Android 9.0 プラットフォームには、対応するパッチが必要です。プロジェクトのソース コマンドとランチ コマンドを実行した後、get_build_var DEVICE_MANIFEST_FILE を実行してアクティブなマニフェストを特定します。 device/rockchip/common/manifest.xml が出力される場合は、そのファイルに次の内容を追加します。

```text
<hal format="hidl">
   <name>rockchip.hardware.outputmanager</name>
   <transport>hwbinder</transport>

   <version>1.0</version>
   <interface>
      <name>IRkOutputManager</name>
      <instance>default</instance>
   </interface>
</hal>
```

#### 2.4.8 不十分な DDR 帯域幅 {#248-insufficient-ddr-bandwidth}

4K などの高解像度でのちらつきや緑色の線の書き込みについては、カーネル ログで以下を確認してください。

```text
[drm:vop_isr] ERROR POST_BUF_EMPTY irq err
```

このログは、DDR 帯域幅が不十分であることを示しています。 Rockchip_RK3399_Developer_Guide_Android7.1_Software_CN&EN.pdf の §9.7 を参照してください。

#### 2.4.9 4K UIの問題 {#249-4k-ui-issues}

(1) 4K UIは必要ですか?

この情報源は、リソースの使用を理由に 4K UI を推奨しておらず、その環境では約 4K25Hz の制限があると報告しています。これは ArmSoM ベンチマークではありません。 4K UI は、4K ビデオを再生したり、4K 画像を表示したりするためだけに必要ありません。デフォルトのプレーヤーと画像ビューアがこれらの用途をサポートしています。

(2) 4K UIはどのように構成されていますか?

§2.2.3 に従ってフレームバッファ解像度を 4K に設定します (ソース参照 §3.2.3)。

(3) 4K UI を有効にした後のちらつき: DDR 帯域幅を調査します。出典は §3.4.10 を参照しています。ここの帯域幅のトラブルシューティング セクションは §2.4.8 です。

#### 2.4.10 HDMI 設定リストに 4K 解像度がない {#2410-no-4k-resolution-in-the-hdmi-settings-list}

(1) テレビが4Kに対応していることを確認します。

(2) カーネル HDMI モード リストに 4K が含まれているかどうかを確認します。

```text
cat /sys/class/drm/card0-HDMI-A-1/modes
```

(3) そうでない場合は、HDMI がデュアル VOP RK3288/RK3399 の VOPB にバインドされていることを確認します。あるいは、テレビが 4K50/60 の YUV420 をサポートしていない可能性があり、プラットフォームの機能を超えています。第 1 章の最大解像度の表を参照してください。

(4) カーネルには 4K がリストされているが、設定にはリストされていない場合は、解像度許可リスト (§2.2.4、ソース参照 §3.2.4) を確認してください。

#### 2.4.11 RK3588 HDMI 設定に 8K モードがない {#2411-no-8k-mode-in-rk3588-hdmi-settings}

(1) テレビが HDMI 2.1 モードを使用しているか、ゲーム モードを使用しているかを確認します。ほとんどの 8K TV では、8K モードを公開する前に手動で選択する必要があります。

(2) VOP ACLK=800MHz (§2.1.4.4; ソース参照 §3.1.5) を確認します。

#### 2.4.12 RK3588/RK3576 の 8K/4K120 でのちらつきまたは出力異常 {#2412-flicker-or-abnormal-output-at-8k4k120-on-rk3588rk3576}

(1) HDMI ケーブルを確認してください。ソースには、HDMI 2.1 モード用の HDMI 2.1 ケーブルが必要です。

(2) レビューのために HDMI 回路図と PCB 図面を Rockchip ハードウェア サポートに提供します。

(3) 外部の研究所との SI テストを手配するか、業務連絡先を通じて Rockchip ハードウェア ラボによるテストを依頼します。

#### 2.4.13 HDMI 認証申請の完了 {#2413-completing-an-hdmi-certification-application}

HDMI 認証機関は通常、申請フォーム (通常は Excel ワークブック) を提供します。

まず、ワークシートの下部にあるタブを調べます。次に例を示します。

![中国産の原料、p.の技術的な図。 人件数: 48](/docs/rockchip-hdmi/assets/cn-p48-1.webp)

各 HDMI 機能には、それぞれのシートに情報が必要です。サポートされていない機能については、シートを完成させる必要はありません。一般的なシートは次のとおりです。

[一般] は通常必須であり、HDMI 入出力数および HDCP/CEC サポートなどの基本的なデバイス情報が含まれます。これらの回答により、後でどのシートが必要になるかが決まります。たとえば、HDMI_input_count=0 は HDMI 入力がないことを意味するため、Sink CDF は不要です。

![中国産の原料、p.の技術的な図。 日 時 時 分](/docs/rockchip-hdmi/assets/cn-p49-1.webp)

ソース CDF は、HDMI 出力を備えたデバイスに必要であり、そのカウントが「一般」に入力されます。通常、サポートされている出力解像度、カラー形式、および関連機能を要求します。

![中国産の原料、p.の技術的な図。 日 時 時 分](/docs/rockchip-hdmi/assets/cn-p49-2.webp)

HDMI 入力を備えたデバイスにはシンク CDF が必要です。通常、サポートされている入力解像度、カラー形式、および EDID 情報を要求します。

デバイスが HDMI リピーターとして機能する場合は、リピーター CDF が必要です。情報筋は、Rockchip ソリューションは通常、この製品形式を使用しないと述べています。

各シートは通常、通常のExcelテーブルのように完成したいくつかのテーブルが含まれています。 例: Source CDF の Video テーブル:

![中国産の原料、p.の技術的な図。 日 時 分](/docs/rockchip-hdmi/assets/cn-p50-1.webp)

実際のデバイスに従ってすべてのフィールドを入力します。上記の Source_HDMI_YCbCr の場合、列はフィールド、その説明、許可される値、および申請者の回答を示します。 HDMI が YCbCr を出力できるかどうかを尋ねます。サポートされている場合は Y を選択し、サポートされていない場合は N を選択します。

フォームに含まれるフィールドが多すぎて、ここで個別に説明できません。ベンダーの Redmine トラッカーの特定のフィールドについて質問を提起します。

{% endraw %}
