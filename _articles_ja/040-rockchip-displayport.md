---
title: Rockchipディスプレイポート完全ガイド:RK3576 MST、RK3588 SSTおよびデバッグ
description: 完全な DP デバイス ツリー、SST/MST、Type-C、HPD、パネル、HDR/HDCP、クロック ソース、DP ステータス、帯域幅リファレンス。
translation_key: 040-rockchip-displayport
slug: 040-rockchip-displayport
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- RK3576
- RK3588
- ディスプレイポート
- MST
- SST
- タイプC
keywords: ArmSoMのRockchipRK3576 RK3588 DisplayPort DP MST SST
excerpt: 完全な DP デバイス ツリー、SST/MST、Type-C、HPD、パネル、HDR/HDCP、クロック ソース、DP ステータス、帯域幅リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipディスプレイポート完全ガイド:RK3576 MST、RK3588 SSTおよびデバッグ

これはRockchipプラットフォームのリファレンスです。 ソース製品スコープは、RK3576 / Linuxカーネル6.1とRK3588 / Linuxカーネル5.1.10または6.1です。 ArmSoMプロジェクトでは、各ボードのSoC、露出されたDP / Type-Cインターフェイス、PDコントローラ、PHY配線、SDK / BSPパッチおよびカーネル構成を確認します。 これは、すべてのArmSoMボードが記述されたモードをサポートしていることを意味しません。 NoSoMボードは、ハードウェアの動作や性能を示すものではありません。

出典: 中国語の Rockchip DisplayPort ガイド (カバー V1.3.0、改訂表 V1.3.3) および英語版 V1.2.1。明示的に承認されているように、新しい中国の団体が共通のベースラインです。特に、詳細な SST/MST ノード/設定セクション §2.1 ～ 2.4、dclk ソース §2.9、および DP ステータス §3.10 は、新しい中国語のソースから翻訳されており、古い英語版には存在しません。中国語では 17 のオリジナルの数字が使用されます。英語とロシア語は、対応する 17 の英語 PDF のオリジナルを使用します。新しい説明に対する追加の独立した図は見つかりませんでした。コードとコマンドは新しい中国語のソースに従っており、元のコメントは保持されています。

[編集メモ](/docs/rockchip-displayport/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . Rockchipディスプレイポートの紹介 {#1-introduction-to-rockchip-displayport}

### 1.1 特徴 {#11-features}

Rockchip RK3576 および RK3588 DP インターフェイスの機能は次リストされています:

| 機能 | RK3576 | RK3588 |
| --- | --- | --- |
| バージョン | 1.4a | 1.4a |
| SST | サポートされています | サポートされています |
| MST | サポートされています | サポートされていません |
| DSC | サポートされていません | サポートされていません |
| 最大解像度 | 4K@120Hz | 8K@30Hz |
| メインリンクレーン | 1/2/4レーン | 1/2/4レーン |
| メインリンク速度 | 8.1/5.4/2.7/1.62 Gbps/レーン | 8.1/5.4/2.7/1.62 Gbps/レーン |
| AUX_CH | 1 M | 1 M |
| カラーフォーマット | RGB/YUV444/YUV422/YUV420 | RGB/YUV444/YUV422/YUV420 |
| 色の深さ | 8/10ビット(RGBのみ6ビット) | 8/10ビット(RGBのみ6ビット) |
| ディスプレイ分割モード | サポートされています | サポートされています |
| HDCP | HDCP2.2/HDCP1.3 | HDCP2.2/HDCP1.3 |
| Type-Cのサポート | DP 代替モード | DP 代替モード |
| I2S | サポートされています | サポートされています |
| SPDIF | サポートされています | サポートされています |
| HDR | サポートされています | サポートされています |
| DPデュアルモード(DP++) | サポートされていません | サポートされていません |

注:

1. RK3576とRK3528がDP1.2と後方互換性のある状態です。

RK3576は1つの物理的なDPインターフェイスしか持っていませんが、内部的にMSTモードの3つの表示ストリームを受け入れます。これらは、ストリーム-0、ストリーム-1、ストリーム-2と呼ばれ、物理的なインタフェースからそれらを区別します。各ストリームの最大機能は次のとおりです。

| DPストリームチャンネル | 最大幅 | 最大高さ | 最大ピクセルクロック |
| --- | --- | --- | --- |
| ストリーム-0 | 4096 | 4096 | 1188MHz |
| ストリーム-1 | 2560 | 2560 | 300MHz |
| ストリーム-2 | 1920 | 1920 | 150MHz |

### 1.2 DPとVOP間の接続 {#12-connections-between-dp-and-vop}

RK3576は3つのVOPのビデオ ポートおよび1つのDPのコントローラーを持っています。MSTモードでは、DPのコントローラーはVOPからの3つの表示ストリームまで受け取ることができます。各 Stream-0/1/2はビデオ ポート0/1/2からデータを受け取ることができます。SSTモードはstream-0だけを使用します;MSTモードはstream-0/1/2を使用することができます。

![RK3576 VOPとDPストリーム接続](/docs/rockchip-displayport/assets/en-p6-1.webp)

RK3588は4つのVOPのビデオ ポートおよび2つのDPのコントローラーを備えています。ビデオ ポート0/1/2だけは次としてDP0/1に、出力できます。

![RK3588 VOPとデュアルDP接続](/docs/rockchip-displayport/assets/en-p7-1.webp)

2つのRK3588 DPインターフェイスはMSTをサポートせず、内部でStream-0のみを受け入れます。 MSTのないプラットフォームでは、ビデオポートは、したがって、デフォルトでDPインターフェイスの Stream-0に出力します。

### 1.3 DP出力 {#13-dp-output}

アプリケーションに応じて、DP 出力には Type-C コネクタ、標準 DP コネクタ、または別のブリッジ/コンバータ チップを使用できます。

![DP出力インターフェイスオプション](/docs/rockchip-displayport/assets/en-p8-1.webp)

MSTモードでは、MSTモニターのダイッシュチェーンを使用して、RK3576は最大3つのモニターを接続できます。

![MSTモニターデイジーチェーン](/docs/rockchip-displayport/assets/en-p8-2.webp)

デイジーチェーンの最後のモニターのみが SST モニターにできます。前述のすべてのモニターは MST をサポートする必要があります。

または、MST ハブ経由で接続します。

![MSTハブ接続](/docs/rockchip-displayport/assets/en-p9-1.webp)

MST HUB を使用する場合、接続される DP モニターは SST モニターまたは MST モニターのいずれかになります。

### 1.4 ソースコードのパス {#14-source-code-paths}

U-Boot ドライバー コード:

```text
drivers/video/drm/dw-dp.c
drivers/phy/phy-rockchip-usbdp.c
```

カーネルドライバーコード:

```text
drivers/gpu/drm/rockchip/dw-dp.c
drivers/phy/rockchip/phy-rockchip-usbdp.c
```

RK3576 参照 DTS 構成:

```text
arch/arm64/boot/dts/rockchip/rk3576-evb1.dtsi
arch/arm64/boot/dts/rockchip/rk3576-test2.dtsi
```

RK3588 参照 DTS 構成:

```text
arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi

arch/arm64/boot/dts/rockchip/rk3588-evb3-lp5.dtsi
arch/arm64/boot/dts/rockchip/rk3588-nvr-demo.dtsi
```

### 1.5 ドライバーのロード {#15-driver-loading}

次のログは、ドライバーのロードが完了したかどうかを示します。

```text
RK3576:
 [1.991964] rockchip-drm display-subsystem: bound 27e40000.dp (ops 0xffffffc0094a1570) //DP
驱动加载完成

RK3588:
 [2.472282] rockchip-drm display-subsystem: bound fde50000.dp (ops dw_dp_component_ops)
//DP0 驱动加载完成
 [2.472319] rockchip-drm display-subsystem: bound fde60000.dp (ops dw_dp_component_ops)
//DP1 驱动加载完成
```

## 2. . 機能構成 {#2-functional-configuration}

基本的な DTS ノード構造は、MST をサポートする DP プラットフォームと SST のみをサポートするプラットフォームの間で異なります。

### 2.1 SSTノードの構成 {#21-sst-node-configuration}

RK3588 などの SST 専用プラットフォームでは、1 つの DP コント ローラーは 1 つの DP 出力のみをサポートしています。単一のポートの子ノードは、その出力に利用可能な表示パスを記述するのに十分です。

```text
dp0: dp@fde50000 {
   compatible = "rockchip,rk3588-dp";

   ...

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;
         dp0_in_vp0: endpoint@0 {
           reg = <0>;

           remote-endpoint = <&vp0_out_dp0>;
           status = "disabled";
         };

         dp0_in_vp1: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&vp1_out_dp0>;
           status = "disabled";
         };

         dp0_in_vp2: endpoint@2 {
           reg = <2>;

           remote-endpoint = <&vp2_out_dp0>;
           status = "disabled";
         };
      };
   ...
   };
};
```

### 2.2 MSTノードの構成 {#22-mst-node-configuration}

RK3576 などの MST 対応プラットフォームでは、一つの DP コントローラーは 3 つの表示ストリームをサポートしています。単一のポートノードは複数の DP チャネルのパスを記述できません。そのため、複数の子ノードが必要です。

```text
dp: dp@27e40000 {
   compatible = "rockchip,rk3576-dp";

   ...
   dp0: dp0 {
      status = "disabled";

      ports {
         #address-cells = <1>;
         #size-cells = <0>;

         port@0 {
           reg = <0>;
           #address-cells = <1>;
           #size-cells = <0>;


           dp0_in_vp0: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&vp0_out_dp0>;
              status = "disabled";
           };

           dp0_in_vp1: endpoint@1 {
              reg = <1>;
            remote-endpoint = <&vp1_out_dp0>;
            status = "disabled";
         };


         dp0_in_vp2: endpoint@2 {
            reg = <2>;
            remote-endpoint = <&vp2_out_dp0>;
            status = "disabled";
         };
      };
   };
};

dp1: dp1 {
   status = "disabled";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         dp1_in_vp0: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&vp0_out_dp1>;

            status = "disabled";
         };

         dp1_in_vp1: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&vp1_out_dp1>;
            status = "disabled";
         };

         dp1_in_vp2: endpoint@2 {
            reg = <2>;
            remote-endpoint = <&vp2_out_dp1>;

            status = "disabled";
         };
      };
   };
};

dp2: dp2 {
   status = "disabled";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
           reg = <0>;
           #address-cells = <1>;
           #size-cells = <0>;


           dp2_in_vp0: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&vp0_out_dp2>;
              status = "disabled";
           };

           dp2_in_vp1: endpoint@1 {
              reg = <1>;
              remote-endpoint = <&vp1_out_dp2>;
              status = "disabled";
           };


           dp2_in_vp2: endpoint@2 {
              reg = <2>;
              remote-endpoint = <&vp2_out_dp2>;
              status = "disabled";
           };
         };
      };
   };
};
```

dp0/1/2 子ノードは、それぞれ Stream-0/1/2 によってサポートされる表示パスを記述します。

SST のみの DTS 設定と比較して、MST プラットフォームには追加レベルの DP チャネル子ノードがあります。

### 2.3 DP の有効化 {#23-enabling-dp}

DP と USB3.0 は PHY を共有します。 PHY レーンの設定は、出力が Type-C か非 Type-C であるかによって異なります。

#### 2.3.1 DP Alt モード (Type-C) {#231-dp-alt-mode-type-c}

DisplayPort Alt Mode は、PD (Power Delivery) ステート マシンを介してモニターと通信し、レーンをマッピングし、HPD 情報を伝達します。次の図は、PD を介して DP モードに入り、attention コマンドを使用して HPD 情報を転送する様子を示しています。

![DP AltモードとHPD通知へのPDエントリー](/docs/rockchip-displayport/assets/en-p14-1.webp)

2.3.1.1 SST コントローラーの構成

RK3588 などの SST 専用プラットフォームの場合:

```text
&dp0 {
   status = "okay";
};


&dp0_in_vp2 {
   status = "okay";
};
```

この例では、DP0 を有効にして VOP Video Port2 にバインドします。これは参照構成のみです。実際の設計では、必要に応じて DP0 または DP1 を有効にし、必要なビデオポート (0/1/2) にバインドします。

2.3.1.2 MST コントローラの設定

RK3576のようなMST対応プラットフォームの場合:

```text
&dp {
   status = "okay";
};


&dp0 {
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};
```

MST 対応プラットフォームでは、DP デバイス ノード、目的の DP ストリーム チャネル、およびそのチャネルにバインドされた VOP ビデオ ポートを有効にする必要があります。この例では、Stream-0 を有効にして、VOP Video Port2 にバインドします。

MST 対応プラットフォームでは、SST モードは常に DP Stream-0 を使用します。したがって、dp0 を有効にする必要があります。実際の使用状況に応じて dp1 と dp2 を設定します。

2.3.1.3 PHY構成

PHY の設定は、MST なしでもプラットフォームと同じです。以下の例では、RK3588 usbdp phy0 を使用します。

```text
&usbdp_phy0 {
   status = "okay";

   orientation-switch;
   /* DP related config */
   svid = <0xff01>;
   sbu1-dc-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
   sbu2-dc-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
   /* DP related config */

   port {
      #address-cells = <1>;
      #size-cells = <0>;
      usbdp_phy0_orientation_switch: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&usbc0_orien_sw>;

      };

      /* DP related config */
      usbdp_phy0_dp_altmode_mux: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&dp_altmode_mux>;
      };
      /* DP related config */
   };
};
```

`sbu1-dc-gpios` および `sbu2-dc-gpios`:

Type-C の SBU1 と SBU2 は DP AUX_CH と多重されます。通常の向きでは、AUX_CH_P は SBU1 を使用し、AUX_CH_N は SBU2 を使用します (ソースではこの SUB2 と綴られています)。逆方向では、AUX_CH_P は SBU2 を使用し、AUX_CH_N は SBU1 を使用します。 DP では、AUX_CH_P をプルダウンし、AUX_CH_N をプルアップする必要があります。マッピングはコネクタの方向に応じて変化します。 Rockchip は 2 つの GPIO を使用して、SBU1 と SBU2 のプルアップ/プルダウン状態を制御します (DTS では sbu1-dc-gpios と sbu2-dc-gpios)。これらの GPIO は、以下に示す TYPEC0_SBU1_DC や TYPEC0_SBU2_DC などの回路図に従って構成します。 PHY ドライバーは、現在の方向に一致するように出力レベルを調整します。

![SBU1/SBU2の引き込みおよびプルダウン回路](/docs/rockchip-displayport/assets/en-p16-1.webp)

`svid`:

DP の場合、固定値は 0xff01 です。

2.3.1.4 PD コントローラーの構成

Type-C は、CC 検出と PD ネゴシエーションを通じてレーンと HPD 状態を構成します。 PD コントローラーも設定します。

```text
&i2c2 {
   status = "okay";


   usbc0: fusb302@22 {
      compatible = "fcs,fusb302";
      reg = <0x22>;
interrupt-parent = <&gpio3>;
interrupts = <RK_PB4 IRQ_TYPE_LEVEL_LOW>;
pinctrl-names = "default";

pinctrl-0 = <&usbc0_int>;
vbus-supply = <&vbus5v0_typec>;
status = "okay";

ports {
   #address-cells = <1>;
   #size-cells = <0>;

   port@0 {
      reg = <0>;
      usbc0_role_sw: endpoint@0 {
         remote-endpoint = <&dwc3_0_role_switch>;

      };
   };
};

usb_con: connector {
   compatible = "usb-c-connector";
   label = "USB-C";
   data-role = "dual";
   power-role = "dual";
   try-power-role = "sink";
   op-sink-microwatt = <1000000>;
   sink-pdos =
      <PDO_FIXED(5000, 1000, PDO_FIXED_USB_COMM)>;

   source-pdos =
      <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;

   /* DP related config */
   altmodes {
      #address-cells = <1>;
      #size-cells = <0>;

      altmode@0 {
         reg = <0>;
         svid = <0xff01>;
         vdo = <0xffffffff>;

      };
   };
   /* DP related config */

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         usbc0_orien_sw: endpoint {
            remote-endpoint = <&usbdp_phy0_orientation_switch>;
         };
           };

           /* DP related config */

           port@1 {
              reg = <1>;
              dp_altmode_mux: endpoint {
                 remote-endpoint = <&usbdp_phy0_dp_altmode_mux>;
              };
           };
           /* DP related config */
         };
      };
   };
};
```

altmode@0 では、svid は 0xff01、vdo は 0xffffffff に固定されます。

ソースには、サポートされている PD チップとして fusb302 と Hub311 がリストされています。それらのドライバーはそれぞれ /drivers/usb/typec/tcpm/fusb302.c と /drivers/usb/typec/tcpm/tcpci_husb311.c です。

#### 2.3.2 DP レガシー モード {#232-dp-legacy-mode}

標準の DP コネクタまたは別のコンバーターを介して、非 Type-C 出力では、構成手順は基本的に同じで、HPD ピンが必要です。IOMUX 構成または通常の GPIO を使用して、専用の DP_HPD ピンのいずれかを使用してください。

2.3.2.1 SST モードでの HPD 構成

RK3588などのMSTのないプラットフォームでは、以下のように専用のDP_HPDピンを設定してください。

```text
&dp1 {
   pinctrl-0 = <&dp1m2_pins>;
   pinctrl-names = "default";

   status = "okay";
};

&dp1_in_vp2 {
   status = "okay";
};
```

HPD 検出に通常の GPIO を使用するには:

```text
&dp1 {
   pinctrl-names = "default";

   pinctrl-0 = <&dp1_hpd>;
   hpd-gpios = <&gpio1 RK_PB5 GPIO_ACTIVE_HIGH>;
   status = "okay";
};
&dp1_in_vp2 {
   status = "okay";
};


&pinctrl {
   dp {
      dp1_hpd: dp1-hpd {
         rockchip,pins = <1 RK_PB5 RK_FUNC_GPIO &pcfg_pull_down>;
      };
   };
};
```

2.3.2.2 MST モードでの HPD 設定

RK3576などのMST対応プラットフォームでは、以下の通り専用のDP_HPDピンを設定してください。

```text
&dp {
   pinctrl-0 = <&dp1m2_pins>;
   pinctrl-names = "default";

   status = "okay";
};

&dp0 {
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};
```

HPD 検出に通常の GPIO を使用するには:

```text
&dp {
   pinctrl-names = "default";
   pinctrl-0 = <&dp_hpd>;

   hpd-gpios = <&gpio1 RK_PB5 GPIO_ACTIVE_HIGH>;
   status = "okay";
};

&dp0 {
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};


&pinctrl {
   dp {
      dp_hpd: dp-hpd {
         rockchip,pins = <1 RK_PB5 RK_FUNC_GPIO &pcfg_pull_down>;
      };
   };
};
```

どちらの構成でも、HPD は DP インターフェイス全体に属し、デバイス ノード上で構成されます。

2.3.2.3 PHY構成

DP と USB 3.0 は PHY を共有します。非 Type-C DP 出力の場合、DTS は DP に割り当てられる PHY レーンとその順序を指定する必要があります。 DP は 2 つまたは 4 つの PHY レーンを使用できます。

物理 PHY レーン番号は次のようにピンに対応します。

| ピン名 | SSRX1 | SSTX1 | SSRX2 | SSTX2 |
| --- | --- | --- | --- | --- |
| PHYレーン | 0 | 1 | 2 | 3 |

4 つの DP レーンの場合は、次の DTS プロパティを使用します。

```text
rockchip,dp-lane-mux = <x x x x>；
```

2 つの DP レーンの場合は、次を使用します。

```text
rockchip,dp-lane-mux = <x x>；
```

インデックスは DP レーンを示し、値は PHY レーンを示します。

2レーンまたは4レーンのハードウェアの場合、設計は通常、以下のOPTION1またはOPTION2を使用します。

![PHYレーンOPTION1/OPTION2マッピング](/docs/rockchip-displayport/assets/en-p20-1.webp)

上記のピン マッピング テーブルの編集可能な転記:

| ピン名 | Type-C機能 | DP x4レーンOPTION1 | DP x4レーンOPTION2 | USB30 HOST + DP x2レーンOPTION1 | USB30 HOST + DP x2レーンOPTION2 |
| --- | --- | --- | --- | --- | --- |
| TYPEC0_SBU1/DP0_AUXP | TYPEC0_SBU1 | DP0_AUXP | DP0_AUXP | DP0_AUXP | DP0_AUXP |
| TYPEC0_SBU2/DP0_AUXN | TYPEC0_SBU2 | DP0_AUXN | DP0_AUXN | DP0_AUXN | DP0_AUXN |
| TYPEC0_SSRX1P/DP0_TX0P | TYPEC0_SSRX1P | DP0_TX0P | DP0_TX2P | TYPEC0_SSRX1P | DP0_TX0P |
| TYPEC0_SSRX1N/DP0_TX0N | TYPEC0_SSRX1N | DP0_TX0N | DP0_TX2N | TYPEC0_SSRX1N | DP0_TX0N |
| TYPEC0_SSTX1P/DP0_TX1P | TYPEC0_SSTX1P | DP0_TX1P | DP0_TX3P | TYPEC0_SSTX1P | DP0_TX1P |
| TYPEC0_SSTX1N/DP0_TX1N | TYPEC0_SSTX1N | DP0_TX1N | DP0_TX3N | TYPEC0_SSTX1N | DP0_TX1N |
| TYPEC0_SSRX2P/DP0_TX2P | TYPEC0_SSRX2P | DP0_TX2P | DP0_TX0P | DP0_TX2P | TYPEC0_SSRX2P |
| TYPEC0_SSRX2N/DP0_TX2N | TYPEC0_SSRX2N | DP0_TX2N | DP0_TX0N | DP0_TX2N | TYPEC0_SSRX2N |
| TYPEC0_SSTX2P/DP0_TX3P | TYPEC0_SSTX2P | DP0_TX3P | DP0_TX1P | DP0_TX3P | TYPEC0_SSTX2P |
| TYPEC0_SSTX2N/DP0_TX3N | TYPEC0_SSTX2N | DP0_TX3N | DP0_TX1N | DP0_TX3N | TYPEC0_SSTX2N |
| TYPEC0_USB20_OTG_DP | TYPEC0_USB20_OTG_DP |  |  | TYPEC0_USB20_OTG_DP | TYPEC0_USB20_OTG_DP |
| TYPEC0_USB20_OTG_DM | TYPEC0_USB20_OTG_DM |  |  | TYPEC0_USB20_OTG_DM | TYPEC0_USB20_OTG_DM |

4レーン DP、OPTION1 マッピング:

| DPレーン | PHYレーン | ピン名 |
| --- | --- | --- |
| 0 | 0 | SSRX1 |
| 1 | 1 | SSTX1 |
| 2 | 2 | SSRX2 |
| 3 | 3 | SSTX2 |

DP レーンは DP レーン番号を示します。

DTS 構成:

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <0 1 2 3>;
   status = "okay";

};
```

4レーン DP、OPTION2 マッピング:

| DPレーン | PHYレーン | ピン名 |
| --- | --- | --- |
| 0 | 2 | SSRX2 |
| 1 | 3 | SSTX2 |
| 2 | 0 | SSRX1 |
| 3 | 1 | SSTX1 |

DP レーンは DP レーン番号を示します。

DTS 構成:

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <2 3 0 1>;
   status = "okay";

};
```

2レーンDP、OPTION1マッピング:

| DPレーン | PHYレーン | ピン名 |
| --- | --- | --- |
| 0 | 2 | SSRX2 |
| 1 | 3 | SSTX2 |

2 レーン DP 構成:

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <2 3>;
   status = "okay";

};
```

2レーンDP、OPTION2マッピング:

| DPレーン | PHYレーン | ピン名 |
| --- | --- | --- |
| 0 | 0 | SSRX1 |
| 1 | 1 | SSTX1 |

2 レーン DP 構成:

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <0 1>;
   status = "okay";

};
```

### 2.4 パネルをDPに接続する {#24-connecting-a-panel-to-dp}

DPがeDPパネルに接続すると、PSR、マルチSST、ALPMなどのeDP固有の機能がサポートされていません。以下のパネル構成を参考にして、実際のハードウェアに適応してください。

#### 2.4.1 SSTモードのパネル構成 {#241-panel-configuration-in-sst-mode}

RK3588のようなSST専用プラットフォームの構成:

```text
/ {
   ...
   panel-edp {

      compatible = "simple-panel";
      backlight = <&backlight>;
      power-supply = <&vcc3v3_lcd_edp>;
      prepare-delay-ms = <120>;
      enable-delay-ms = <120>;
      unprepare-delay-ms = <120>;
      disable-delay-ms = <120>;
      width-mm = <120>;
      height-mm = <160>;

      panel-timing {
         clock-frequency = <200000000>;
         hactive = <1536>;

         vactive = <2048>;
         hfront-porch = <12>;
         hsync-len = <16>;
         hback-porch = <48>;
         vfront-porch = <8>;
         vsync-len = <4>;
         vback-porch = <8>;
         hsync-active = <0>;
         vsync-active = <0>;
         de-active = <0>;
         pixelclk-active = <0>;
      };


      port {
         panel_in_edp: endpoint {
           remote-endpoint = <&dp0_out>;
         };
      };
   };
   ...

};

&dp0 {
   force-hpd;
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};

&dp0_out {

   remote-endpoint = <&panel_in_edp>;
};

&usbdp_phy0 {
   rockchip,dp-lane-mux = <0 1 2 3>;
   status = "okay";
};
```

#### 2.4.2 MST 対応プラットフォームのパネル構成 {#242-panel-configuration-on-mst-capable-platforms}

RK3576 などの MST 対応プラットフォームのリファレンス構成:

```text
/ {
   ...

   panel-edp {
      compatible = "simple-panel";
      backlight = <&backlight>;
      power-supply = <&vcc3v3_lcd_edp>;
      prepare-delay-ms = <120>;
      enable-delay-ms = <120>;
      unprepare-delay-ms = <120>;
      disable-delay-ms = <120>;
      width-mm = <120>;
      height-mm = <160>;

      panel-timing {
         clock-frequency = <200000000>;

         hactive = <1536>;
         vactive = <2048>;
         hfront-porch = <12>;
         hsync-len = <16>;
         hback-porch = <48>;
         vfront-porch = <8>;
         vsync-len = <4>;
         vback-porch = <8>;
         hsync-active = <0>;
         vsync-active = <0>;
         de-active = <0>;
         pixelclk-active = <0>;

      };

      port {
         panel_in_edp: endpoint {
           remote-endpoint = <&dp0_out_panel>;
         };
      };
   };
   ...
};

&dp {

   force-hpd;
   status = "okay";
};

&dp0 {
   status = "okay";

   ports {
      port@1 {
         reg = <1>;

         dp0_out_panel: endpoint {
           remote-endpoint = <&panel_in_edp>;

         };
      };
   };
};

&dp0_in_vp2 {
   status = "okay";
};

&usbdp_phy {
   rockchip,dp-lane-mux = <0 1 2 3>;
   status = "okay";

};
```

SST 設定と MST 設定の両方で、force-hpd は DP インターフェイス全体の HPD を記述し、デバイス ノードに属します。表示パスの設定は DP ストリームに固有です。 MST プラットフォームは、対応する子ノードを変更する必要があります。

MST 対応プラットフォームでは、パネルの接続は現在 SST モードのみをサポートしています。したがって、表示パスは dp0 で表される Stream-0 を使用する必要があります。

ソースは、ドライバーが常に接続するようにeDPパネルを扱いますようにdp0で強制的に馬力が記述されます。このプロパティはオプションです:パネルがHPDを露出し、HPDアサーションとAUXアクセスが要求を注文しているかどうかを確認してください。 AUXアクセスがHPDアサーションに従う必要がある場合は、強制的な馬力を設定しないでください。それ以外の場合、AUXはHPDが高れ、失敗する前にアクセスすることができます。 HPDピンが必要な場合は、DPDレガシーの手順に従ってください(D)。 モードは、上記のセクションを参照してください。

pane-timing は、サポートされるタイミングを指定します。パネルに EDID がない場合、または EDID から読み出すタイミングが不正確な場合に設定します。それ以外の場合は、タイミングを EDID から直接取得できます。

パネルとボードの設計に従って電源シーケンスとバックライトを構成します。

### 2.5 DP ブート ロゴ {#25-dp-boot-logo}

ブート ロゴ サポートを構成すると、電源投入前に接続されたモニターに U-Boot 中にロゴが表示されます。それ以外の場合、アプリケーション イメージはシステムの起動後にのみ表示されます。次の構成を追加します。

```text
&route_dp0 {
   status = "okay";

   connect = <&vp2_out_dp0>;
};
```

ここで、connect プロパティは、U-Boot 中に DP を VOP Port2 にバインドします。したがって、DTSI 構成ではそのバインディングを許可する必要があります。

```text
&dp0_in_vp2 {
   status = "okay";
};
```

注:

1. ソースは Type-C 経由の DP ブート ロゴをサポートしていません。

2. MST 対応プラットフォームでは、ブート ロゴは SST モードでのみサポートされます。

### 2.6 DP コネクタ分割モード {#26-dp-connector-split-mode}

コネクタ分割モードでは、DP0とDP1をそれぞれ送信する、同じ左右の半分に画像が分割されます。 この図では、DP0は左半分とDP1右側の半分です。

![DPコネクタスプリットディスプレイ](/docs/rockchip-displayport/assets/en-p26-1.webp)

構成:

```text
&dp0 {
   split-mode;
   status = "okay";

};

&dp0_in_vp2 {
   status = "okay";
};

&dp1 {
   status = "okay";
};
```

左半分のDPノードに分割モードを追加し、出力ビデオポートに結合します。 この例では、DP0は左とDP1右です。 2つのDPインターフェイスは、1つのコネクタとして扱われます。 DP0とDP1の両方が添付されている場合のみ、接続され、画像が表示されます。 どちらを切断すると、結合されたコネクタが切断され、出力を停止します。 DP出力の両方が同じタイミングで、同じモニターが推奨されます。

ユーザー空間モードテストまたは DRM 状態ノード (`cat /sys/kernel/debug/dri/0/state`) には、DP コネクタが 1 つだけ表示されます。

分割モードにU-Bootロゴを表示するには、左半分のDP0など、次のようにします。

```text
&route_dp0 {
   split-mode;
   status = "okay";

   connect = <&vp2_out_dp0>;
};

&route_dp1 {
   status = "disabled";
}
```

RK3576は1つのDPインターフェイスしかなく、この形式のコネクタスプリットモードをサポートしていません。 ソースは、RK3576固有のスプリットモード機能が後で文書化されると述べています。 この機能が必要な場合は、Rockchipにお問い合わせください。 これは、現在のサポート保証ではなく、ソースステートメントです。

### 2.7 HDR {#27-hdr}

HDR は、ドライバー設定なしの SST モードでデフォルトでサポートされます。 MST モードの HDR は、ソースで説明されている実装ではサポートされていません。

### 2.8 HDCP {#28-hdcp}

DP ドライバーは、DRM を通じて HDCP を実装します。 HDCP を使用するには、ユーザー空間で DRM インターフェイスを呼び出す必要があります。

HDCP1.3 は、デフォルトでは追加の構成なしで DP ドライバーでサポートされています。 HDCP キープログラミングについては、Rockchip_RK3588_Developer_Guide_HDCP_CN を参照してください。

HDCP2.2は、認証用に別々のHDCP2コントローラーを使用します。そのコントローラがDTS設定を必要とすることを有効化します。

RK3588、DP0/DP1 は HDCP0 に接続します:

![RK3588 HDCP0およびDP0/DP1](/docs/rockchip-displayport/assets/en-p27-1.webp)

これらのノードを DP HDCP2.2 で有効化します。

```text
&hdcp0 {
   status = "okay";

};
```

RK3576では、DPはHDCP1に接続します:

![RK3576 DPおよびHDCP1](/docs/rockchip-displayport/assets/en-p28-1.webp)

これらのノードを DP HDCP2.2 で有効化します。

```text
&hdcp1 {
   status = "okay";

};
```

ドライバー構成以外にも、HDCP2.2では、ユーザスペースHDCP2.2アプリケーションを有効にし、HDCPコントローラー用のファームウェアを生成する必要があります。 Rockchip_RK3588_Developer_Guide_HDCP_CNを参照してください。

### 2.9 dclk ソース構成 {#29-dclk-source-configuration}

DisplayPort は、さまざまなピクセルクロックで複数の解像度をサポートするモニターを一般的に駆動します。各ピクセルクロックで VOP Video Port に正確な dclk を提供するには、dclk ソースは通常、RK3588 V0PLL や RK3576 VPLL などの VOP にのみ利用可能な PLL を使用します。デフォルトの GPLL が代わりに使用される場合、dclk が整数部で入手できない解像度はクロックをオンにしてフィルタアウトすることができます。

#### 2.9.1 RK3576 dclk ソース {#291-rk3576-dclk-source}

RK3576では、/arch/arm64/boot/dts/rockchip/rk3576-evb.dtsiはデフォルトでVPLLにVP0のdclkソースを設定します。

```text
&vp0 {
      assigned-clocks = <&cru DCLK_VP0_SRC>;

      assigned-clock-parents = <&cru PLL_VPLL>;
};
```

DPがVP0にバインドされている場合、そのdclkソースはVPLLで、必要な周波数分裂を許可します。 DPが別のVPを使用する必要がある場合は、例えばVP1は、この構成を使用します。

```text
&vp0 {
      /delete-property/ assigned-clocks;
      /delete-property/ assigned-clock-parents;

};

&vp1 {
      assigned-clocks = <&cru DCLK_VP1_SRC>;
      assigned-clock-parents = <&cru PLL_VPLL>;
};
```

VP0からdclk-sourceの設定を削除し、VP1に追加します。

#### 2.9.2 RK3588 dclk ソース {#292-rk3588-dclk-source}

RK3588では、/arch/arm64/boot/dts/rockchip/rk3588s.dtsiはデフォルトでV0PLLにVP2のdclkソースを設定します。

```text
vp2: port@2 {
......
      assigned-clocks = <&cru DCLK_VOP2_SRC>;

      assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

DPがVP2にバインドされている場合、そのdclkソースはV0PLLで、必要な周波数分裂を許可します。 DP が別のVP を使用する必要がある場合、例えば VP1 を使う場合は、次のコマンドを使います:

```text
&vp2 {
      /delete-property/ assigned-clocks;
      /delete-property/ assigned-clock-parents;

};

&vp1 {
      assigned-clocks = <&cru DCLK_VP1_SRC>;
      assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

RK3588 に DP0 および DP1 があります。 両方が同時に使用され、異なるVP にバインドされている場合は、DP0 から VP0 および DP1 へ VP1 まで、VP0 と VP1 は、V0PLL を DCLK ソースとして使用することができる。 それ以外の場合は、VP 時計構成は 1 つの他と干渉し、表示エラーを引き起こします。

## 3. . 一般的なデバッグ方法 {#3-common-debugging-methods}

### 3.1 コネクタの状態を確認する {#31-checking-connector-status}

/sys/class/drm ディレクトリには、ドライバーによって登録されたカードがリストされます。次の出力では、card0-DP-1 と Card0-DP-2 は DP ディスプレイ デバイスです。

```text
rk3588_s:/ # ls /sys/class/drm/
card0    card0-DP-2 card0-HDMI-A-1 card0-Writeback-1 renderD128 version

card0-DP-1 card0-DSI-1 card0-HDMI-A-2 card1 renderD129
```

たとえば、card0-DP-1 には次のものが含まれます。

```text
rk3588_s:/ # ls /sys/class/drm/card0-DP-1/
device dpms edid enabled modes power status subsystem uevent
```

有効: インターフェースが有効かどうかを確認します。

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/enabled
disabled
```

ステータス: 接続状態を確認します:

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/status
disconnected
```

モード: デバイスがサポートする解像度をリストします:

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/modes
1440x900
1280x1024

1280x1024
1280x960
1152x864
1024x768
1024x768
832x624
800x600
800x600
640x480
640x480
720x400
```

edid: 次のコマンドを使用してデバイスの EDID を保存します。

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/edid > /data/edid.bin
```

### 3.2 DP の強制的なオンまたはオフ {#32-forcing-dp-on-or-off}

```text
#强制禁⽤ DP
rk3588_s:/ # echo off > /sys/class/drm/card0-DP-1/status
#强制使能 DP

rk3588_s:/ # echo on > /sys/class/drm/card0-DP-1/status
#恢复热插拔检测
rk3588_s:/ # echo detect > /sys/class/drm/card0-DP-1/status
```

### 3.3 DPCD の読み書き {#33-reading-and-writing-dpcd}

DPCD は AUX_CH からアクセスします。読み取り/書き込みノードは次のように実装されます。

```text
/drivers/gpu/drm/drm_dp_aux_dev.c
```

この関数を使用する前に、必要なビルド オプションが有効になっていることを確認してください。

```text
CONFIG_DRM_DP_AUX_CHARDEV=y
```

DPCD の読み取り:

```text
#if 后⾯为 aux 节点，当注册两个 DP 接⼝时，会有 /dev/drm_dp_aux0 和 /dev/drm_dp_aux1
#skip 值为起始的 DPCD 寄存器地址
#count 值为要读取的 DPCD 寄存器的数量

dd if=/dev/drm_dp_aux0 bs=1 skip=$((0x00200)) count=2 status=none | od -tx1
#如下为读取地址为  0x00200 开始的 2 个 DPCD 寄存器的内容
rk3588_s:/ # dd if=/dev/drm_dp_aux1 bs=1 skip=$((0x00200)) count=2 status=none | od -tx1
0000000 01 00
0000002
```

DPCD レジスタの書き込み:

```text
#echo 后为要写⼊的值, 如下为需要写⼊两个  16 进制的值，分别为 0x0a, 0x80
#of 后⾯为 aux 节点，当注册两个 DP 接⼝时，会有 /dev/drm_dp_aux0 和 /dev/drm_dp_aux1

#seek 后为起始的 DPCD 寄存器地址
#count 值为要写⼊的 DPCD 寄存器的数量
#如下指令为把  0x0a 和 0x80 两个值写⼊ 0x100 起始的两个 DPCD 寄存器处
echo -e -n "\x0a\x80" | dd of=/dev/drm_dp_aux0 bs=1 seek=$((0x100)) count=2 status=none
```

### 3.4 Type-Cのデバッグ {#34-type-c-debugging}

PD コントローラーは Type-C HPD を検出します。ソフトウェア フローは主に TCPM によって処理されます。次のように TCPM 検出ログを取得します。

```text
rk3588_s:/ # ls -l /sys/kernel/debug/usb/
total 0
-r--r--r-- 1 root root 0 1970-01-01 00:00 devices

drwxr-xr-x 18 root root 0 1970-01-01 00:00 fc000000.usb
drwxr-xr-x 2 root root 0 1970-01-01 00:00 fc400000.usb
-r--r--r-- 1 root root 0 1970-01-01 00:00 fusb302-2-0022
drwxr-xr-x 4 root root 0 1970-01-01 00:00 ohci
-r--r--r-- 1 root root 0 1970-01-01 00:00 tcpm-2-0022
drwxr-xr-x 2 root root 0 1970-01-01 00:00 usbmon
drwxr-xr-x 2 root root 0 2021-01-01 12:00 uvcvideo
drwxr-xr-x 3 root root 0 1970-01-01 00:00 xhci
```

/sys/kernel/debug/usb/ では、fusb302-2-0022 が PD コントローラー ノードで、tcpm-2-0022 が TCPM ノードです。次のコマンドを使用して TCPM ログを読み取ります。

```text
cat /sys/kernel/debug/usb/tcpm-2-0022
```

tcpm-2-0022 では、2 は i2c バスを示し、0022 は PD コントローラの i2c アドレスを示します。

次のコマンドを使用して PD コントローラーのログを読み取ります。

```text
cat /sys/kernel/debug/usb/fusb302-2-0022
```

fusb302-2-0022 では、2 は i2c バスを示し、0022 は PD コントローラのアドレスを示します。このノードは fusb302 に対応します。他のコントローラーには異なるノード名が付いています。

ログ以外にも、Type-C ノードで詳細情報が入手できます。

```text
console:/ # ls /sys/class/typec
port0 port0-partner
```

port0 は SoC 側の Type-C インターフェイスを表します。 port0-partner は、そのインターフェイスを介して接続されたデバイスのディレクトリです。

Type-C 接続の方向:

```text
cat /sys/class/typec/port0/orientation
reverse
```

port0-partner の下に複数のディレクトリが存在する場合があります。 DP Alt Mode ディレクトリには、displayport サブディレクトリが含まれており、svid は 0xff01 です。

```text
ls -l /sys/class/typec/port0-partner/port0-partner.0/
total 0

-r--r--r-- 1 root root 4096 2022-04-14 14:50 active
-r--r--r-- 1 root root 4096 2022-04-14 14:50 description
drwxr-xr-x 2 root root 0 2022-04-14 14:50 displayport
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 driver ->
../../../../../../../../../bus/typec/drivers/typec_displayport
-r--r--r-- 1 root root 4096 2022-04-14 14:50 mode
drwxr-xr-x 2 root root 0 2022-04-14 14:50 mode1
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 port -> ../../port0.0
drwxr-xr-x 2 root root 0 2022-04-14 14:50 power
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 subsystem ->

../../../../../../../../../bus/typec
-r--r--r-- 1 root root 4096 2022-04-14 14:50 svid
-rw-r--r-- 1 root root 4096 2022-04-14 14:50 uevent
-r--r--r-- 1 root root 4096 2022-04-14 14:50 vdo
```

```text
cat /sys/class/typec/port0-partner/port0-partner.0/svid
ff01
```

現在のピン割り当てを読み取ります。

```text
cat /sys/class/typec/port0-partner/port0-partner.0/displayport/pin_assignment
C [D]
#当前连接的设备⽀出  C assignment 和 D assignment, ⽬前配置的是 D assignment
```

これらの手順は、TCPM を使用する PD コントローラーに適用されます。 TCPM に準拠していない PD コントローラーの場合は、ベンダーとの情報インターフェースを確認してください。

### 3.5 DP レジスタの読み取り {#35-reading-dp-registers}

RK3588 DPは登録します:

```text
#dp0 控制器
cat /sys/kernel/debug/regmap/fde50000.dp/registers
#usbdp phy0

cmn_reg0000 - cmn_reg015D:
io -4 -r -l 1400 0xfed88000
trsv_reg0200 - trsv_reg03C3:
io -4 -r -l 1808 0xfed88800
trsv_reg0400 - trsv_reg0435:
io -4 -r -l 212 0xfed89000
trsv_reg0600 - trsv_reg07C3:
io -4 -r -l 1808 0xfed89800
trsv_reg0800 - trsv_reg0835:
io -4 -r -l 212 0xfed8A000
#dp1 控制器
cat /sys/kernel/debug/regmap/fde60000.dp/registers
#usbdp phy1

cmn_reg0000 - cmn_reg015D:
io -4 -r -l 1400 0xfed98000
trsv_reg0200 - trsv_reg03C3:
io -4 -r -l 1808 0xfed98800
trsv_reg0400 - trsv_reg0435:
io -4 -r -l 212 0xfed99000
trsv_reg0600 - trsv_reg07C3:
io -4 -r -l 1808 0xfed99800
trsv_reg0800 - trsv_reg0835:
io -4 -r -l 212 0xfed9A000
# vo0_grf
cat /sys/kernel/debug/regmap/dummy-syscon@fd5a6000/registers
```

RK3576 DPは登録します:

```text
#dp 控制器
cat /sys/kernel/debug/regmap/27e40000.dp/registers
#usbdp phy

cmn_reg0000 - cmn_reg015D:
io -4 -r -l 1400 0x2b018000
trsv_reg0200 - trsv_reg03C3:
io -4 -r -l 1808 0x2b018800
trsv_reg0400 - trsv_reg0435:
io -4 -r -l 212 0x2b019000
trsv_reg0600 - trsv_reg07C3:
io -4 -r -l 1808 0x2b019800
trsv_reg0800 - trsv_reg0835:
io -4 -r -l 212 0x2b01a000
# vo1_grf
cat /sys/kernel/debug/regmap/dummy-syscon@0x0000000026036000/registers
```

PHY レジスタは、DP モニタが接続され、正常に表示されているときにのみダンプできます。

### 3.6 VOP ステータスの確認 {#36-checking-vop-status}

次のコマンドを使用して VOP ステータスをクエリします。

```text
cat /sys/kernel/debug/dri/0/summary
```

結果の VOP ステータスは次のとおりです。

![ソースVOP-status例](/docs/rockchip-displayport/assets/en-p33-1.webp)

ビデオ ポートx: 現在のビデオ ポートの状態。

コネクタ: 現在ビデオ ポートに接続されている出力インターフェイス。

表示モード: ビデオ ポートの現在の出力タイミング。

Clusterx-winx (Esmartx-winx): レイヤー情報。

カーネル 6.1 以降では、出力は次のようになります。

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/summary
Video Port0: ACTIVE

   Connector:DP-2 Encoder: DP-MST 0
      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750
   Esmart0-win0: ACTIVE
      win_id: 0
      format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.601] color-range[Limited]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]

      zpos: 0
      src: pos[0, 0] rect[1280 x 720]
      dst: pos[0, 0] rect[1280 x 720]
      buf[0]: addr: 0x0000000001017000 pitch: 5120 offset: 0
Video Port1: ACTIVE
   Connector:DP-5 Encoder: DP-MST 1
      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750

   Esmart1-win0: ACTIVE
      win_id: 1
      format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.601] color-range[Limited]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 1
      src: pos[0, 0] rect[1280 x 720]
      dst: pos[0, 0] rect[1280 x 720]
      buf[0]: addr: 0x00000000001e1000 pitch: 5120 offset: 0
Video Port2: ACTIVE
   Connector:DP-6 Encoder: DP-MST 2
      bus_format[100a]: RGB888_1X24

      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750
   Esmart2-win0: ACTIVE
win_id: 2
format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
color: SDR[0] color-encoding[BT.601] color-range[Limited]

rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
csc: y2r[0] r2y[0] csc mode[0]
zpos: 2
src: pos[0, 0] rect[1280 x 720]
dst: pos[0, 0] rect[1280 x 720]
buf[0]: addr: 0x00000000015e2000 pitch: 5120 offset: 0
```

概要にはエンコーダ情報も含まれるようになりました。

RK3576は1つのSSTのエンコーダーおよび3つのMSTのエンコーダーを登録します。3つのMSTのエンコーダーはDPの表示ストリームに次のように対応します。

```text
DP-MST 0 --> Stream-0
DP-MST 1 --> Stream-1

DP-MST 2 --> Stream-2
```

MSTエンコーダは、DPがMSTモードで動作していることを示しています。 TMDS-xxxエンコーダにバインドしたDPコネクタはSSTモードを示します。 たとえば:

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/summary
Video Port0: ACTIVE
   Connector:DP-1 Encoder: TMDS-184

      bus_format[1018]: RGB101010_1X30
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750
   Esmart0-win0: ACTIVE
      win_id: 0
      format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.601] color-range[Limited]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]

      zpos: 0
      src: pos[0, 0] rect[1280 x 720]
      dst: pos[0, 0] rect[1280 x 720]
      buf[0]: addr: 0x000000000090f000 pitch: 5120 offset: 0
Video Port1: DISABLED
Video Port2: DISABLED
```

### 3.7 表示時計の確認 {#37-checking-display-clocks}

完全なクロック ツリーを読み取ります。

```text
cat /sys/kernel/debug/clk/clk_summary
```

DP AUX 16M クロックを読み取ります。

```text
cat /sys/kernel/debug/clk/clk_summary | grep -e "clk_aux16m_"
```

VOP dclk を読み取ります。

```text
cat /sys/kernel/debug/clk/clk_summary | grep -e "dclk"
```

### 3.8 DRM ログレベルの調整 {#38-adjusting-drm-log-levels}

DRM では、次のロギング カテゴリが定義されています。必要なカテゴリを動的に有効にします。

```text
enum drm_debug_category {
      /**
      * @DRM_UT_CORE: Used in the generic drm code: drm_ioctl.c, drm_mm.c,

      * drm_memory.c, ...
      */
      DRM_UT_CORE      = 0x01,
      /**
      * @DRM_UT_DRIVER: Used in the vendor specific part of the driver: i915,
      * radeon, ... macro.
      */
      DRM_UT_DRIVER    = 0x02,
      /**
      * @DRM_UT_KMS: Used in the modesetting code.
      */
      DRM_UT_KMS       = 0x04,
      /**

      * @DRM_UT_PRIME: Used in the prime code.
      */
      DRM_UT_PRIME     = 0x08,
      /**
      * @DRM_UT_ATOMIC: Used in the atomic code.
      */
      DRM_UT_ATOMIC    = 0x10,
      /**
      * @DRM_UT_VBL: Used for verbose debug message in the vblank code.
      */
      DRM_UT_VBL       = 0x20,
      /**

      * @DRM_UT_STATE: Used for verbose atomic state debugging.
      */
      DRM_UT_STATE     = 0x40,
      /**
      * @DRM_UT_LEASE: Used in the lease code.
      */
      DRM_UT_LEASE     = 0x80,
      /**
      * @DRM_UT_DP: Used in the DP code.
      */
      DRM_UT_DP        = 0x100,
      /**
      * @DRM_UT_DRMRES: Used in the drm managed resources code.

      */
      DRM_UT_DRMRES    = 0x200,
};
```

DP デバッグ、特にコミット失敗には、ATOMIC ログが一般的に使用されます。

```text
echo 0x10 > /sys/module/drm/parameters/debug
```

DPCD 読み取り/書き込みログの場合は、次を実行します。

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

### 3.9 DP ドライバーのデバッグログ {#39-dp-driver-debug-logging}

DP ドライバーは、デバッグメッセージの drm_dbg_dp を使用します。 動的 DP ロギングを有効にします。

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

### 3.10 DP ステータスの読み取り {#310-reading-dp-status}

次のコマンドを使用して DP ステータスを読み取ります。

```text
cat /sys/kernel/debug/dri/0/dw-dp0/dp_status
```

dw-dp0 は物理 DP インターフェイスを識別します。 RK3576 は 1 つの物理的な DP インターフェイスを持っています、従って dw-dp0 を使用します。 RK3588 は 2 つ、dw-dp0 および dw-dp1 によって表されます。

通常のDP出力でRK3576では、コマンドは生成します。

```text
HPD:
      force hpd: no
      gpio hpd: no

      usbdp hpd: no
      hpd status: plug
AUX: normal
LINK:
      link lanes: 4
      link rate: 5400 MHz
      ssc: enable
      cr done:yes
      eq done:yes
DP mode: SST
DP Stream0: active
      Video Info:
            video enable: yes
            video format: RGB_10BIT

            scan mode: process
            hactive: 3840 hfp: 176   hsync: 88   hblank: 560  hsync
pol: 1
            vactive: 2160 vfp: 8     vsync: 10   vblank: 90   vsync
pol: 1
      MSA Info:
            misc0 : 0x40
            misc1 : 0x00
            Pixel Encoding/Colorimetry format: RGB
            Color Depth: 10 bpc
      SDP Bank00 Info:
            vertical ctrl: no

            horizontal ctrl: no
      SDP Bank01 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank02 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank03 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank04 Info:
            vertical ctrl: no
            horizontal ctrl: no

      SDP Bank05 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank06 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank07 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank08 Info:
            vertical ctrl: no
            horizontal ctrl: no

      SDP Bank09 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank10 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank11 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank12 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank13 Info:
     vertical ctrl: no
     horizontal ctrl: no
SDP Bank14 Info:

     vertical ctrl: no
     horizontal ctrl: no
SDP Bank15 Info:
     vertical ctrl: no
     horizontal ctrl: no
```

#### 3.10.1 HPD ステータス {#3101-hpd-status}

HPD 情報には、HPD のタイプと状態が含まれます。

Force hpd: yes は、force-hpd が DTS で構成されていることを意味します。

gpio hpd: yes は、通常の GPIO が DTS で HPD ピンとして構成されていることを意味します。

usbdp hpd: yes は、Type-C HPD 状態が TCPM を通じて DP ドライバーに配信されることを意味します。

hpd ステータス: プラグは HPD がアサートされていることを意味します。 unplug は、HPD がアサートされていないことを意味します。

#### 3.10.2 AUX ステータス {#3102-aux-status}

AUX: 通常は通常の AUX アクセスを示します。間違っている場合は、AUX アクセス エラーを示します。

#### 3.10.3 リンクステータス {#3103-link-status}

「リンク」セクションでは、トレーニング後のリンクについて説明します。

リンク レーン: トレーニング後に選択されたレーン数 (1、2、または 4)。

リンクレート: トレーニング後に選択されたレート: 1620MHz、2700MHz、5400MHz または 8100MHz。

ssc:enable は SSC が有効であることを意味します。 disable は無効であることを意味します。

crned:yes は、リンク トレーニングのクロック回復フェーズがパスしたことを意味します。

eqned:yes は、リンク トレーニングのチャネル等化フェーズが合格したことを意味します。

#### 3.10.4 DP モードのステータス {#3104-dp-mode-status}

DP モード: SST または MST は、現在の DP トランスポート モードを示します。

#### 3.10.5 DP ストリームのステータス {#3105-dp-stream-status}

SST 専用インターフェイスには 1 つの DP ストリームの情報があります。 MST 対応インターフェイスには、複数のストリームの情報が含まれています。

DP Streamx: active は、この DP ストリームが有効であることを意味します。

ビデオ情報では、現在の DP コントローラーの出力構成について説明します。

ビデオ有効: はい、VOP によって提供される画像を出力します。 no は、継続的に生成される DP コントローラー パターンを出力します。

ビデオフォーマットは色深度と形式を表します。例えば、RGB_10BITは10ビットの深さのRGBデータを意味します。

スキャンモード: ソースはプログレッシブ値プリプロセスを綴ります。 interlace はインターレース走査を示します。

hactive、hfp、hsync、hblank、hsync pol、vatctive、vfp、vsync、vblank、および vsync pol は、現在の出力スキャン タイミングを示します。ソースのスペル vactive は保持されます。

MSA 情報は、出力 DP ストリーム構成を DPRX に伝えます。

misc0: 生の、デコードされていないmisc0データ。

misc1: ソースでは、これを生の、デコードされていない misc0 データとして説明しています。一貫性のないフィールド名はレビューのために保持されます。

ピクセル エンコーディング/測色フォーマットは、測色と範囲を記述します。 RGB は RGB フルレンジを意味します。 CEA RGB は RGB 制限範囲を意味します。

YUVオプションには、YCBCR 422 BT601、YCBCR 422 BT709、YCBCR 444 BT601、YCBCR 444 BT709が含まれます。これらは、限られた範囲を使用します。 ソースは、YUV420、BT2020またはYUV限定範囲は、VSC SDPが必要です。この場合、このフィールドはVSC SDPを使用します。

色深度は、送信される色の深度を表します。ソースには 6 bpc、8 bpc、および 12 bpc がリストされています。カラー情報が VSC SDP で送信される場合、VSC SDP を使用することが示されます。

SDP Bankx Info は、SDP Bankx が SDP パケットの送信に使用されるかどうかを示します。

垂直 Ctrl: Yes は、このバンクの SDP が vblank 中に送信されることを意味します。 no は、vblank 中に送信されないことを意味します。

水平 Ctrl: Yes は、hblank 中の送信を意味します。 no は、hblank 中に送信がないことを意味します。

ヘッダー: SDP パケットヘッダー。 DP 仕様に従ってデコードします。

ペイロード: SDP ペイロード; DP 仕様に従ってデコードします。

以下は、YUV420で送信される4K60HzのDPストリーム情報の一部です。

```text
DP mode: SST
DP Stream0: active
      Video Info:

           video enable: yes
           video format: YCBCR420_8BIT
           scan mode: process
           hactive: 3840 hfp: 178   hsync: 88   hblank: 560   hsync
pol: 1
           vactive: 2160 vfp: 8     vsync: 10   vblank: 90    vsync
pol: 1
      MSA Info:
           misc0 : 0x20
           misc1 : 0x40

           Pixel Encoding/Colorimetry format: use VSC SDP
           Color Depth: use VSC SDP
      SDP Bank00 Info:
           vertical ctrl: no
           horizontal ctrl: no
      SDP Bank01 Info:
           vertical ctrl: yes
           horizontal ctrl: no
           header: 00 07 05 13
           payload: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 31 81 00 00 00 00
00 00 00 00 00 00 00 00 00 00
```

YUV420 では、ピクセルエンコーディング/カラーメトリフォーマットとカラーディフュージョンショーの両方が VSC SDP を使用します。 SDP Bank01 情報によると、SDP Bank01 は vblank 中に VSC SDP を送信します。

### 3.11 DP MST情報の読み取り {#311-reading-dp-mst-information}

次のコマンドを使用して DP MST 情報を読み取ります。

```text
cat /sys/kernel/debug/dri/0/dw-dp0/dp_mst_info
```

dw-dp0 は、物理 DP インターフェイスを記述します。RK3576 は 1 つだけを持ち、dw-dp0 を使用します。RK3588 は DP MST をサポートせず、このノードを使用しません。

コマンドは、通常表示する3つのRK3576 MST出力で、次のようになります。

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/dw-dp0/dp_mst_info
      mstb - [000000003a17fc25]: num_ports: 4
      port 3 - [00000000099bbb63] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:

false, conn: 00000000c74ff83b
      port 2 - [00000000505d66cf] (output - MST BRANCHING): ddps: 1, ldps: 0, sdp: 0/0,
fec: true, conn: 00000000b57a2623
           mstb - [0000000090afd0f3]: num_ports: 3
           port 1 - [00000000072aa867] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0,
fec: false, conn: 000000005ba2b268
           port 8 - [0000000046d78f33] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/2,
fec: true, conn: 000000002668a7af
           port 0 - [00000000a70f650f] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec:
false, conn: 0000000000000000
      port 1 - [000000003fd2f64a] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 000000005ff7f122

      port 0 - [00000000c8a5769d] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000

*** Atomic state info ***
payload_mask: 7, max_payloads: 3, start_slot: 1, pbn_div: 60
| idx | port | vcpi | slots | pbn | dsc | sink name |
   1     1    1 06 - 10 266 N          U27U2D
   2     8    2 11 - 15 266 N      DELL U2723QE

   3     3    3 01 - 05 266 N         U28E590

*** DPCD Info ***
dpcd: 14 1e c4 81 01 11 01 83 2a 3f 04 00 00 00 84
faux/mst: 00 01
mst ctrl: 07
branch oui: 90cc24 devid: SYNAS revision: hw: 1.0 sw: 5.5
payload table: 03 03 03 03 03 03 01 01 01 01 01 02 02 02 02 02 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00

*** Connector path info ***

connector name | connector path
DP-2        mst:185-1
DP-3        mst:185-2
DP-6        mst:185-3
DP-5        mst:185-2-8
DP-7        mst:185-2-1
```

#### 3.11.1 MST ポート情報 {#3111-mst-port-info}

最初の部分では、デバイスの接続トポロジについて説明します。

```text
      mstb - [000000003a17fc25]: num_ports: 4
      port 3 - [00000000099bbb63] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 00000000c74ff83b

      port 2 - [00000000505d66cf] (output - MST BRANCHING): ddps: 1, ldps: 0, sdp: 0/0,
fec: true, conn: 00000000b57a2623
           mstb - [0000000090afd0f3]: num_ports: 3
           port 1 - [00000000072aa867] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0,
fec: false, conn: 000000005ba2b268
           port 8 - [0000000046d78f33] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/2,
fec: true, conn: 000000002668a7af
           port 0 - [00000000a70f650f] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec:
false, conn: 0000000000000000
      port 1 - [000000003fd2f64a] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 000000005ff7f122
      port 0 - [00000000c8a5769d] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000
```

DP-outputセクション(ソース cites セクション 1.1.3)で説明されているように、RK3576 MSTはMST HUBまたはMSTモニターが必要です。各入出力ポートには独立した番号があります。次のHUBには1つの入力と3つの出力があります。 ソースは誤って両方のグループが出力を呼び出します。

![MST HUB 物理的なポート番号](/docs/rockchip-displayport/assets/en-p39-1.webp)

これらは外部デバイスに接続する物理ポートです。 DP は、出力ポート番号よりも小さい入力ポート番号を使用して、物理ポート番号 0 ～ 7 を割り当てます。 MST ハブの番号は通常 0 から始まります。このハブには 4 つのポートがあります。ポート 0 は入力、ポート 1/2/3 は出力です。 Port2 は SST モニターに接続し、次のトポロジを生成します。

```text
      mstb - [00000000c8269fca]: num_ports: 4
      port 3 - [0000000007690f7c] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0, fec: false,
conn: 00000000d0584c6f

      port 2 - [00000000812cc57a] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 000000001ef4a070
      port 1 - [00000000efb170aa] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0, fec: false,
conn: 000000001455081f
      port 0 - [000000005aa73543] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000
```

MST モニタには通常、以下に示すように 1 つの DP 入力と 1 つの DP 出力があります。ソースは両方に対して「input」を繰り返します。

![物理的および論理的な港を監察するMST](/docs/rockchip-displayport/assets/en-p40-1.webp)

ここで、Port0 は入力、Port1 は出力、Port8 は内部モニター出力です。このような内部ポートは論理ポートであり、8 ～ 15 の番号が付けられます。追加のモニターをデイジーチェーン接続しない場合、トポロジは次のようになります。

```text
      mstb - [0000000019f71241]: num_ports: 3
      port 1 - [0000000095fb1fc0] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0, fec: false,
conn: 000000004d03ffa2

      port 8 - [00000000a66da753] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/2, fec:
true, conn: 000000009a417589
      port 0 - [000000009a0122a8] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000
```

#### 3.11.2 原子状態情報 {#3112-atomic-state-info}

MST モードでは、基本的な DP パケットはマルチストリーム トランスポート パケット（MTP）です。これには、タイム スロットとも呼ばれる、0 ～ 63 の番号が付けられた 64 個のリンク シンボルが含まれています。タイムスロット 0 は MTPH です。残りのスロットは表示ストリーム データを伝送します。 MTPフォーマットを以下に示します。

![MTP パケットとタイムスロット](/docs/rockchip-displayport/assets/en-p41-1.webp)

以下のペイロード情報では、port は MST デバイスのポート番号、vcpi はディスプレイ ストリーム番号、slots はそのストリームが占有するタイムスロット、pbn はその帯域幅割り当て、sink name はモニタ名です。

```text
| idx | port | vcpi | slots | pbn | dsc | sink name |
   1     1    1 06 - 10 266 N          U27U2D
   2     8    2 11 - 15 266 N      DELL U2723QE

   3     3    3 01 - 05 266 N         U28E590
```

#### 3.11.3 DPCD 情報 {#3113-dpcd-info}

このセクションには DPCD データが含まれます。詳細なタイムスロット割り当てを記録するペイロード テーブルに特に注意してください。

```text
*** DPCD Info ***
dpcd: 14 1e c4 81 01 11 01 83 2a 3f 04 00 00 00 84
faux/mst: 00 01

mst ctrl: 07
branch oui: 90cc24 devid: SYNAS revision: hw: 1.0 sw: 5.5
payload table: 03 03 03 03 03 03 01 01 01 01 01 02 02 02 02 02 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00
```

#### 3.11.4 コネクタパス情報 {#3114-connector-path-info}

コネクタ名は動的に登録された DP コネクタです。コネクタパスは、それに対応するパスです。ソースでは、これらを connecor と connecotr と誤って綴っています。

```text
*** Connector path info ***
connector name | connector path

DP-2        mst:185-1
DP-3        mst:185-2
DP-6        mst:185-3
DP-5        mst:185-2-8
DP-7        mst:185-2-1
```

## 4. . よくある質問 {#4-faq}

### 4.1 DP接続後、表示されない、または異常な表示が発生する {#41-no-display-or-abnormal-display-after-connecting-dp}

まず、次のログを確認します。

```text
[  14.857002] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to
1920x1080p60, type: 10(if:200) for vp2 dclk: 148500000
[  14.857149] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out2 div: 2

dclk_core2 div: 2
[  14.857868] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop2 to
148500000, get 148500000
[  14.872406] dw-dp fde50000.dp: full-training link: 2 lanes at 5400 MHz
[  14.893269] dw-dp fde50000.dp: clock recovery succeeded
[  14.899797] dw-dp fde50000.dp: channel equalization succeeded
```

#### 4.1.1 DP リンクトレーニングが成功しました {#411-dp-link-training-succeeded}

このログは、DP 接続が検出され、リンク トレーニングが成功し、画像出力が開始されたことを意味します。表示が空白または異常な場合は、次の原因が考えられます。

(1) 不正確な dclk 除算

次のログは、25.175MHz dclk を要求しますが、20MHz を受け取ります。このクロック割り当ての問題については、さらに分析するために完全なログとクロック ツリー ログを収集します。

```text
[ 268.733803] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_disable] Crtc atomic disable
vp2
[ 268.759178] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to

640x480p60, type: 10(if:200) for vp2 dclk: 25175000
[ 268.759447] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out2 div: 2
dclk_core2 div: 2
[ 268.759665] rockchip_rk3588_pll_set_rate: Invalid rate : 25175000 for pll clk pll_v0pll
[ 268.759715] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop2 to
25175000, get 20000000
[ 268.775591] dw-dp fde50000.dp: full-training link: 4 lanes at 2700 MHz
[ 268.790059] dw-dp fde50000.dp: clock recovery succeeded
[ 268.795376] dw-dp fde50000.dp: channel equalization succeeded
```

(2) 層が割り当てられていない

ユーザー空間にレイヤーが割り当てられていない場合は、`cat /sys/kernel/debug/dri/0/summary` を実行します。以下に示すように、出力にレイヤー情報が含まれていない場合は、ユーザー空間をさらに調査してください。

```text
rk3588_s:/ # cat /sys/kernel/debug/dri/0/summary
Video Port0: DISABLED

Video Port1: DISABLED
Video Port2: DISABLED
Video Port3: ACTIVE
   Connector: DSI-1
      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[0] color_space[0], eotf:0
   Display mode: 1080x1920p60
      clk[132000] real_clk[132000] type[48] flag[a]
      H: 1080 1095 1099 1129
      V: 1920 1935 1937 1952
```

#### 4.1.2 DP 接続中 {#412-dp-connected}

このセクションの先頭にあるログが存在しない場合は、まず DP 接続ステータスを読み取ります。

```text
cat /sys/class/drm/card0-DP-1/status
```

DP が接続されている場合は、まずログでエラーを検査し、調査してください。エラーが記録されない場合は、DRM ATOMIC ログを有効にして問題を再現します。アトミック チェック ステージが失敗したために drm アトミック コミットが途中で返されているかどうかを確認します。

#### 4.1.3 DP が切断されました {#413-dp-disconnected}

標準 DP ポートの場合は、HPD 構成とハードウェア接続を確認します。 Type-C の場合は、以下の接続障害分析を使用します。

### 4.2 Type-C接続の失敗 {#42-type-c-connection-failure}

ここで、Type-C 接続の失敗とは、CC または PD 段階でのエラーを意味します。まず DP 接続ステータスを取得します。

```text
cat /sys/class/drm/card0-DP-1/status
```

接続に失敗すると切断状態となります。

デバッグ ノードを通じて TCPM ログを読み取ります。

```text
cat /sys/kernel/debug/usb/tcpm-2-0022
```

通常の接続では、次のログが生成されます。

```text
[  25.026952] AMS DISCOVER_IDENTITY start
[  25.026967] PD TX, header: 0x176f

[  25.035314] PD TX complete, status: 0
[  25.042866] PD RX, header: 0x524f [1]
[  25.042880] Rx VDM cmd 0xff00a041 type 1 cmd 1 len 5
[  25.042894] AMS DISCOVER_IDENTITY finished
[  25.042898] cc:=4
[  25.052343] Identity: 04e8:a020.0212
[  25.052364] AMS DISCOVER_SVIDS start
[  25.052372] PD TX, header: 0x196f
[  25.061314] PD TX complete, status: 0
[  25.067667] PD RX, header: 0x344f [1]
[  25.067680] Rx VDM cmd 0xff00a042 type 1 cmd 2 len 3
[  25.067695] AMS DISCOVER_SVIDS finished
[  25.067705] cc:=4

[  25.077097] SVID 1: 0xff01
[  25.077114] SVID 2: 0x4e8
[  25.077129] AMS DISCOVER_MODES start
[  25.077135] PD TX, header: 0x1b6f
[  25.086092] PD TX complete, status: 0
[  25.092224] PD RX, header: 0x264f [1]
[  25.092237] Rx VDM cmd 0xff01a043 type 1 cmd 3 len 2

[  25.092252] AMS DISCOVER_MODES finished
[  25.092256] cc:=4
[  25.101432] Alternate mode 0: SVID 0xff01, VDO 1: 0x00000c05
[  25.101517] AMS DISCOVER_MODES start
[  25.101526] PD TX, header: 0x1d6f
[  25.109717] PD TX complete, status: 0
[  25.114919] PD RX, header: 0x284f [1]
[  25.114937] Rx VDM cmd 0x4e8a043 type 1 cmd 3 len 2
[  25.114951] AMS DISCOVER_MODES finished
[  25.114956] cc:=4
[  25.124604] Alternate mode 1: SVID 0x04e8, VDO 1: 0x00000001
[  25.125676] AMS DFP_TO_UFP_ENTER_MODE start

[  25.125686] PD TX, header: 0x1f6f
[  25.134560] PD TX complete, status: 0
[  25.137903] PD RX, header: 0x1a4f [1]
[  25.137917] Rx VDM cmd 0xff01a144 type 1 cmd 4 len 1
[  25.137930] AMS DFP_TO_UFP_ENTER_MODE finished
[  25.137936] cc:=4
[  25.145828] AMS STRUCTURED_VDMS start
[  25.145836] PD TX, header: 0x216f
[  25.154942] PD TX complete, status: 0
[  25.161111] PD RX, header: 0x2c4f [1]
[  25.161125] Rx VDM cmd 0xff01a150 type 1 cmd 16 len 2 //STATUS UPDATE
[  25.161138] AMS STRUCTURED_VDMS finished
[  25.161142] cc:=4

[  25.171888] AMS STRUCTURED_VDMS start
[  25.171911] PD TX, header: 0x236f
[  25.182016] PD TX complete, status: 0
[  25.185550] PD RX, header: 0x1e4f [1]
[  25.185563] Rx VDM cmd 0xff01a151 type 1 cmd 17 len 1 //CONFIGURATION
[  25.185577] AMS STRUCTURED_VDMS finished
[  25.185581] cc:=4
[  26.392673] PD RX, header: 0x204f [1]
[  26.392687] Rx VDM cmd 0xff018106 type 0 cmd 6 len 2 //ATTENTION
```

完全な通常のシーケンス交換DISCOVER_IDENTITY、DISCOVER_MODES、DFP_TO_UFP_ENTER_MODE、STATUS UPDATE、CONFIGURATION、ATTENTIONコマンド。 これらの取引所が不在である場合、PD交渉は異常です。

このシーケンスが失敗した場合、ソースは、より高い PD コントローラー I2C 速度でテストすることを提案しています。問題が解決しない場合は、さらに分析するために完全な TCPM および PD コントローラーのログを提供してください。

### 4.3 AUX_CHの失敗 {#43-aux_ch-failure}

AUX_CH の失敗は DPCD の読み込み/書き込みおよび EDID の失敗を引き起こします。 ログには以下が含まれる場合があります。

```text
[ 1368.952182] dw-dp fde50000.dp: failed to probe DP link: -110
```

不明な場合は、次の DRM デバッグ ログ スイッチを有効にします。

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

dmesgを使用してDPCDアクセスログを読み取ります。通常のアクセスでは ret は 0 になります (ソースは DPCD を DPCP と誤って綴ります)。

```text
[ 6329.554538] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_probe] fde50000.dp: 0x00000
AUX -> (ret= 1) 12

[ 6329.554939] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_read] fde50000.dp: 0x00000
AUX -> (ret= 15) 12 14 c2 81 01 01 01 81 02 02 06 00 00 00 81
[ 6329.555383] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_probe] fde50000.dp: 0x00000
AUX -> (ret= 1) 12
```

AUX_CH エラーの場合、ret にはエラー型の値が格納されます。

```text
[  31.116976] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_probe] fde50000.dp: 0x00000
AUX -> (ret=-110)
```

考えられる原因は次のとおりです。

#### 4.3.1 間違った aux16m クロック {#431-incorrect-aux16m-clock}

aux16m の親は GPLL で、通常は 1188MHz に設定されます。デフォルトの aux16m レートを以下に示します。

```text
root@RK3588:/# cat /sys/kernel/debug/clk/clk_summary | grep "aux16m"
       clk_aux16m_1        1      2     0   15840000     0    0
50000

       clk_aux16m_0        1      2     0   15840000     0    0
50000
```

GPLL が 1188MHz でなく、aux16m もデフォルト以外の場合は、/drivers/clk/rockchip/ の SDK または再構成された VOP DCLK 親からの変更を確認します。

#### 4.3.2 異常な PHY 電源オン/オフフロー {#432-abnormal-phy-power-onoff-flow}

これは通常、USB と Type-C が PHY を共有する場合に発生します。 Type-C がある方向では動作するが、もう一方の方向では失敗する場合は、USB PHY がプラグを抜いたときに終了していない可能性があり、次の挿入時に再初期化できません。 USB の挿入/取り外し中の PHY の電源オン/オフ、およびコネクタを逆にした後の PHY の再初期化を検証するログを追加します。次のパッチはロギングを示しています。

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-usbdp.c b/drivers/phy/rockchip/phy-rockchip-usbdp.c

index c6fc4a2aa558..6b35e12f40aa 100644
--- a/drivers/phy/rockchip/phy-rockchip-usbdp.c
+++ b/drivers/phy/rockchip/phy-rockchip-usbdp.c
@@ -823,6 +823,7 @@ static int udphy_power_on(struct rockchip_udphy *udphy, u8 mode)
 {
      int ret;


+     dev_info(udphy->dev, "%s status:%x, mode:%x\n", __func__, udphy->status, mode);
      if (!(udphy->mode & mode)) {
            dev_info(udphy->dev, "mode 0x%02x is not support\n", mode);
            return 0;
@@ -859,6 +860,7 @@ static int udphy_power_off(struct rockchip_udphy *udphy, u8 mode)
 {
      int ret;

+     dev_info(udphy->dev, "%s status:%x, mode:%x\n", __func__, udphy->status, mode);
      if (!(udphy->mode & mode)) {
            dev_info(udphy->dev, "mode 0x%02x is not support\n", mode);
            return 0;

@@ -883,6 +885,7 @@ static int rockchip_dp_phy_power_on(struct phy *phy)
      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret, dp_lanes;

+     dev_info(udphy->dev, "%s\n", __func__);
      mutex_lock(&udphy->mutex);

      dp_lanes = udphy_dplane_get(udphy);
@@ -914,6 +917,7 @@ static int rockchip_dp_phy_power_off(struct phy *phy)
      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret;

+     dev_info(udphy->dev, "%s\n", __func__);

      mutex_lock(&udphy->mutex);
      ret = udphy_dplane_enable(udphy, 0);
      if (ret)
@@ -1028,6 +1032,7 @@ static int rockchip_u3phy_init(struct phy *phy)
      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret = 0;

+     dev_info(udphy->dev, "%s\n", __func__);
      mutex_lock(&udphy->mutex);
      /* DP only or high-speed, disable U3 port */
      if (!(udphy->mode & UDPHY_MODE_USB) || udphy->hs) {
@@ -1047,6 +1052,7 @@ static int rockchip_u3phy_exit(struct phy *phy)

      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret = 0;

+     dev_info(udphy->dev, "%s\n", __func__);
      mutex_lock(&udphy->mutex);
      /* DP only or high-speed */
      if (!(udphy->mode & UDPHY_MODE_USB) || udphy->hs)
@@ -1363,6 +1369,7 @@ static int rk3588_udphy_init(struct rockchip_udphy *udphy)
      const struct rockchip_udphy_cfg *cfg = udphy->cfgs;
      int ret;

+     dev_info(udphy->dev, "%s\n", __func__);
      /* enable rx lfps for usb */
if (udphy->mode & UDPHY_MODE_USB)
     grfreg_write(udphy->udphygrf, &cfg->grfcfg.rx_lfps, true);
```

#### 4.3.3 DP デュアルモード アダプタの障害 {#433-dp-dual-mode-adapter-failure}

DP デュアル モードでは、DP 出力と HDMI TMDS 送信の両方をサポートする DP ポートが必要で、AUX は DP AUX と DDC (I2C) の両方をサポートします。

RK3588 DPはDPのデュアル モードを支えません。二重モード ケーブルを接続することは、通常標準的なDPにHDMIケーブルかコンバーターと、AUX_CHの間違いを引き起こすことができます。AUX_CHがそのようなケーブルと失敗し、ケーブルは2.0の下のHDMI版を支えます、それは二重モード アダプターであるかもしれません。源はHDMI 2.0を支えるアダプターを試みることを推薦します;実質の活動的なコンバーターの設計を単に保障するだけでなく、版のラベルを単に保証するのと同じ保証として確認して下さい。

#### 4.3.4 信号干渉 {#434-signal-interference}

これは、USB DP/DM 信号が DP AUX と干渉する場合、直接 Type-C 接続でよく発生します。ハードウェア診断として、USB DP/DM を切断し、問題が再発するかどうかを確認します。情報源が説明する解決策は、適切な信号間シールドを備えた高品質の Type-C ケーブル、またはデータに USB DP/DM を使用しないことです。

#### 4.3.5 ハードウェア障害 {#435-hardware-failure}

ハードウェアパス、AUX の差動信号伝達およびはんだの接合箇所を最初に確認して下さい。それから AUX_CH の周辺回路が DP の指定に続くことを点検して下さい。 コンバーターの破片が使用されるら、周囲の回路を最初に確認して下さい。

### 4.4 4K 120Hz 出力の設定 {#44-configuring-4k-120hz-output}

RK3588 VOP ACLK は 500M にデフォルトでデフォルトです。 4K 120Hz のような高ピクセルクロック出力は、その性能を上回ることができ、次の表示エラーを生成します。

![高ピクセルクロック表示エラーのソース写真](/docs/rockchip-displayport/assets/en-p48-1.webp)

この問題に対して、ソースは VOP ACLK を 800M に引き上げます。

```text
&vop {
   assigned-clocks = <&cru ACLK_VOP>;

   assigned-clock-rates = <800000000>;
};
```

次のコマンドを使用して VOP ACLK を読み取ります。

```text
cat /sys/kernel/debug/clk/clk_summary | grep "aclk_vop"
```

### 4.5 DP 帯域幅の計算 {#45-dp-bandwidth-calculation}

#### 4.5.1 SST 帯域幅 {#451-sst-bandwidth}

以下を使用して、DP レーンごとに必要な帯域幅を計算します。

```text
bandwidth_per_lane = pixel_clk * bit_per_pixel * 1.25 / lane_count
```

bit_per_pixelはピクセルごとのビットの数、1.25はPHYの符号化の要因であり、lane_countは利用できる車線の数です。その結果bandwidth_per_laneは車線ごとの最低の必須率です。現在の車線率がより小さい場合、DPのドライバーはそれにピクセル時計が付いている表示モードをろ過します。

アダプターまたはドックの場合は、レーン レートとレーン数が帯域幅要件を満たしていることを確認してください。それ以外の場合は、より高いレートおよび/またはより多くのレーンを備えたアダプターまたはドックを使用してください。

例えば、5.4 Gbps/lane までの 2 つの車線が付いているドックは 4K@60Hz、594MHz ピクセル時計および RGB888 のための次の各車線の帯域幅を提供しなければなりません:

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 2 = 8.91 Gbps/lane > 5.4 Gbps/lane
```

このドックは、594MHzピクセルクロックで4K@60Hz RGB888を出力することはできません。 4レーンドックを使用して、利用可能なPHY帯域幅を増加させ、または必要な帯域幅を減らすためにYUV420を出力します。

#### 4.5.2 MST 帯域幅 {#452-mst-bandwidth}

MST は、SST と同じストリームごと、レーンごとの帯域幅計算式を使用します。ただし、結合されたストリームはリンク帯域幅内にとどまる必要があり、MTPH ヘッダーも帯域幅を消費します。

RK3576の4レーンの最大リンクは、8.1Gbpsで:

MTP には 64 個のタイム スロットがあり、そのうちの 1 つは MTPH によって占有されるため、レーンごとの最大ペイロード帯域幅は次のようになります。

```text
bandwidth_per_lane_max = 8.1 * 63 / 64 = 7.97 Gbps
```

4096x2160@60Hz の場合、594MHz ピクセルクロックと RGB888 の帯域幅は 1 レーンあたりです。

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 4 = 4.46 Gbps
```

2560x1440@60Hz の場合、297MHz ピクセルクロックと RGB888 のソースは、次の式を与えます。その数値は 594 と述べています。この矛盾は、黙って修正されていない、保存されます。

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 4 = 2.23 Gbps
```

1920x1080@60Hz の場合、148.5MHz ピクセルクロックと RGB888 のソースは、次の式を与えます。 再び、その数値は 594 ではなく、指定されたピクセルクロックを言います。

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 4 = 1.12 Gbps
```

RK3576の最大の4車線8.1Gbpsリンクと同時4096x2160@60Hz、2560x1440@60Hzおよび1920x1080@60Hzストリームでは、ソースは、以下の各車線帯域幅を合計します。

```text
bandwidth_per_lane_total = 4.46 + 2.23 + 1.12 = 7.81 Gbps < 7.97 Gbps
```

ソースは、MSTモードでRK3576の最大3出力機能としてこれを識別します。

### 4.6 DP タイミング制限 {#46-dp-timing-limits}

標準以外の解像度の場合、ポーチが短すぎるとディスプレイ出力が妨げられる可能性があります。説明されている DP ドライバーには、少なくとも 16 の HBP と少なくとも 9 の HSYNC が必要です。これらの最小値を下回る値は、サポートされている最小値まで引き上げられます。

### 4.7 MST の制限事項 {#47-mst-limitations}

#### 4.7.1 能力の制限 {#471-capability-limits}

各RK3576 DPストリームの最大機能:

| DPストリームチャンネル | 最大幅 | 最大高さ | 最大ピクセルクロック |
| --- | --- | --- | --- |
| ストリーム-0 | 4096 | 2160 | 1188MHz |
| ストリーム-1 | 2560 | 1440 | 300MHz |
| ストリーム-2 | 1920 | 1080 | 150MHz |

各RK3576 VOPのビデオ ポートの最高の機能:

| VOPビデオポート | 最大幅 | 最大高さ | 最大ピクセルクロック |
| --- | --- | --- | --- |
| ビデオポート0 | 4096 | 2160 | 1200MHz |
| ビデオポート1 | 2560 | 1600 | 300MHz |
| ビデオポート2 | 1920 | 1080 | 150MHz |

サポートされている解像度が最大で3つの独立したディスプレイでは、VOPとDPの制限に基づいてビデオポート0 -> DP Stream-0、ビデオポート1 -> DP Stream-1、ビデオポート2 -> DP Stream-2を推奨しています。 DTS の設定:

```text
&dp0 {
   status = "okay";
};


&dp0_in_vp0 {
   status = "okay";
};

&dp0_in_vp1 {
   status = "disabled";
};

&dp0_in_vp2 {
   status = "disabled";
};


&dp1 {
   status = "okay";
};

&dp1_in_vp0 {
   status = "disabled";
};
&dp1_in_vp1 {
   status = "okay";
};


&dp1_in_vp2 {
   status = "disabled";
};

&dp2 {
   status = "okay";
};

&dp2_in_vp0 {
   status = "disabled";
};


&dp2_in_vp1 {
   status = "disabled";
};

&dp2_in_vp2 {
   status = "okay";
};
```

RK3576 MSTによる3つの映し出された表示のために、最高は1920x1080@60Hzです。 推奨パスはビデオポート2→DPストリーム-0、ビデオポート2→DPストリーム1、ビデオポート2→DPストリーム-2です。

```text
&dp0 {
   status = "okay";

};

&dp0_in_vp0 {
   status = "disabled";
};

&dp0_in_vp1 {
   status = "disabled";
};

&dp0_in_vp2 {
   status = "okay";
};


&dp1 {
   status = "okay";
};

&dp1_in_vp0 {
   status = "disabled";
};

&dp1_in_vp1 {
   status = "disabled";
};


&dp1_in_vp2 {
   status = "okay";
};

&dp2 {
   status = "okay";
};

&dp2_in_vp0 {
   status = "disabled";
};


&dp2_in_vp1 {
   status = "disabled";
};

&dp2_in_vp2 {
   status = "okay";
};
```

#### 4.7.2 解像度フィルタリング {#472-resolution-filtering}

Linux DRM では、MST コネクタは動的に登録され、DP Stream-0/1/2 は 3 つのエンコーダとして登録されます。コネクタが接続されたとき、どのエンコーダが使用されるかはまだわかりません。上記の独立ディスプレイ構成では、解像度は 3 つのストリームのいずれもサポートしていない場合にのみフィルターされます。

![MSTの解像度フィルタリング図](/docs/rockchip-displayport/assets/en-p53-1.webp)

DP ストリームと VOP ビデオ ポートは機能が異なるため、一部の解像度は特定のパスに出力できません。たとえば、3840x2160@60Hz は、Video Port2 -> DP Stream-2 では正常に表示できません。

したがって、ユーザースペースは、選択したディスプレイ パスの解像度を制限するか、接続されたディスプレイの最大解像度が DP Stream-2 の能力を超えないようにする必要があります。

{% endraw %}
