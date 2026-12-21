---
title: 'Rockchip LVDS: 電気的特性、シングル/デュアルチャネル構成およびデバッグ'
description: JEIDA/VESA タイミング、サポートされているプラットフォーム、5 つの表示シナリオ、DTS 構成および電圧設定を含む完全な LVDS テクニカル リファレンス。
translation_key: 049-rockchip-lvds
slug: 049-rockchip-lvds
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- LVDS
- JEIDA
- VESA
- RK356X
- RK3288
keywords: ArmSoM Rockchip LVDS デュアル LVDS JEIDA VESA DTS
excerpt: JEIDA/VESA タイミング、サポートされているプラットフォーム、5 つの表示シナリオ、DTS 構成および電圧設定を含む完全な LVDS テクニカル リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip LVDS: 電気的特性、シングル/デュアルチャネル構成およびデバッグ

## ArmSoM の適用性 {#armsom-applicability}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェア テスト レポートではありません。ソース製品の表には、RK3126、RK3128、および RK3288 (Linux 4.4)、さらに RK3326/PX30、RK3368、および RK356X (Linux 4.19 以降) が含まれています。サポート表には RK3562 もリストされています。適応するには、露出した LVDS 信号、PHY/VP ルーティング、ターゲット SDK ドライバー、パネルのタイミング、電源、およびバックライトをチェックする必要があります。これは、すべての ArmSoM ボードが LVDS をサポートしているという主張ではありません。ハードウェア検証は実行されませんでした。

中国語と英語の PDF はどちらも V1.2.0 で、それぞれ 22 ページと 24 ページあります。中国語は中国の情報源に従います。英語は英語のソースに従います。英語の本文全体をロシア語に翻訳します。対応する技術セクションとソースの相違点は保持されます。中国語は中国語のオリジナルの図を使用し、英語とロシア語は英語のオリジナルの図を使用します。

[編集メモ](/docs/rockchip-lvds/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)

> ソースの不一致: シナリオ テーブルの行 4 では LVDS0 が 2 回名前付けされていますが、後の図と構成では LVDS0/LVDS1 が使用されています。元のテーブル値は検証のために保持されます。 RK3288 vopl の例には最後のセミコロンがありません。黙って修復されたわけではありません。

## ソース製品のバージョン {#source-product-versions}

| SoC | Linux |
| --- | --- |
| RK3126 | 4.4 |
| RK3128 | 4.4 |
| RK3288 | 4.4 |
| RK3326/PX30 | 4.19以降 |
| RK3368 | 4.19以降 |
| RK356X | 4.19以降 |

## 1. . 基本コンセプト {#1-basic-concepts}

LVDS (Low Voltage Differential Signaling) は、高速シリアル データ通信で信号を伝送するために使用される低電圧差動信号伝送技術です。ディスプレイ、画像伝送、データ通信などの分野で広く応用されています。

LVDS は、電気的特性とインターフェイス規格を定義する物理層信号伝送技術です。 VESA および JEIDA 組織は、データリンク上の LVDS の伝送方法を規定しています。送信データ量と送信シーケンスに応じて、JEIDA-18、JEIDA-24、VESA-24などに分類できます。

LVDS の場合、1 クロック サイクルで 7 ビットのデータを送信できます。以下に、さまざまな一般的な LVDS フォーマットのタイミングを簡単に紹介します。

1 円 圭田18

```text
Slot     0    1     2     3     4     5    6
       __________                _________________
Clock         \_______________________/

       ______ ______ ______ ______ ______ ______ ______
DATA0 ><__G0__><__R5__><__R4__><__R3__><__R2__><__R1__><__R0__><
DATA1 ><__B1__><__B0__><__G5__><__G4__><__G3__><__G2__><__G1__><
DATA2 ><_CTL2_><_CTL1_><_CTL0_><__B5__><__B4__><__B3__><__B2__><
```

. . 圭田-24

```text
Slot     0    1     2     3     4     5    6
      ___________                _________________
Clock         \_______________________/

      ______ ______ ______ ______ ______ ______ ______
DATA0 ><__G2__><__R7__><__R6__><__R5__><__R4__><__R3__><__R2__><
DATA1 ><__B3__><__B2__><__G7__><__G6__><__G5__><__G4__><__G3__><
DATA2 ><_CTL2_><_CTL1_><_CTL0_><__B7__><__B6__><__B5__><__B4__><
DATA3 ><_CTL3_><__B1__><__B0__><__G1__><__G0__><__R1__><__R0__><
```

3\. . VESA-24の特長

```text
Slot     0    1     2     3     4     5    6
      ___________                _________________

Clock         \_______________________/
       ______ ______ ______ ______ ______ ______ ______
DATA0 ><__G0__><__R5__><__R4__><__R3__><__R2__><__R1__><__R0__><
DATA1 ><__B1__><__B0__><__G5__><__G4__><__G3__><__G2__><__G1__><
DATA2 ><_CTL2_><_CTL1_><_CTL0_><__B5__><__B4__><__B3__><__B2__><
DATA3 ><_CTL3_><__B7__><__B6__><__G7__><__G6__><__R7__><__R6__><
```

このうち、CTL2 は DE イネーブル信号、CTL1 は VSYNC フィールド同期信号、CTL0 は HSYNC ライン同期信号です。  CTL3 は追加の目的のために予約されている信号であり、通常は無視できます。

DTS のパネルノードでは、bus-format 属性で採用する LVDS フォーマットを指定することができ、対応関係は以下のとおりです。

MEDIA_BUS_FMT_RGB666_1X7X3_SPWG : jeida-18

MEDIA_BUS_FMT_RGB888_1X7X4_JEIDA : ジェイダ -24

MEDIA_BUS_FMT_RGB888_1X7X4_SPWG : vesa-24

## 2. . 電気特性 {#2-electrical-characteristics}

![ソース技術図 — PDF 5](/docs/rockchip-lvds/assets/en-p5-X49.webp)

LVDS ドライバーの一般的な実装回路を上の図に示します。本質的には、定電流源によって駆動される差動増幅回路です。

まずDC出力特性を考えます。理想的な差動増幅回路の場合、コモンモード電圧 Vcm は次の形式で表すことができます。

`V_cm = (U_a + U_b) / 2`

ここで、U_a は図の A のアースに対する DC 電圧、U_b は図の B のアースに対する DC 電圧です。

理想的な差動増幅回路では、U_a = U_b、つまり受信端の 100 Ω 抵抗の両端に電圧差がないと考えられ、DC 絶縁の特性が示されます。

次にAC出力特性を考えます。 AB の両端に発生する微小交流信号 u_ab は、受信端の 100 Ω 抵抗の両端に電圧降下を生じ、交流通過の特性を示します。

一般的な要件は、LVDS の駆動強度を調整することです。駆動力の向上を例に挙げると、定電流源の電流を大きくしたり、負荷抵抗を大きくしたりするなど、さまざまな実現方法があります。

上記の解析は回路解析の観点からのものです。実際のアプリケーションでは、一部の LVDS PHY は、これらの操作を完了するための追加構成を提供します。たとえば、差電圧 u_ab を大きくすることで、LVDS の駆動強度を高めることができます (電圧差が大きいほど、電流が大きくなります)。

実際のアプリケーションでは、伝送線路の影響も考慮する必要があります。差動ラインの容量と抵抗を最適化する（小さくする）ことによっても、LVDS の駆動強度をある程度高めることができます。

## 3. . プラットフォームサポート {#3-platform-support}

| プラットフォーム | LVDS0をサポート | LVDS1をサポート |
| --- | --- | --- |
| RK3568 | Y | Y |
| RK3567 | Y | Y |
| RK3566 | Y | N |
| RK3562 | Y | N |
| RK3368 | Y | N |
| RK3326 / PX30 | Y | N |
| RK3288 | Y | Y |
| RK3128 | Y | N |
| RK3126 | Y | N |

## 4. . アプリケーションシナリオの概要 {#4-application-scenario-overview}

さまざまな使用シナリオに応じて、LVDS の使用法を次の表にまとめます。

| いいえ。 | パネル | LVDSインターフェース | ビデオポートの割り当て | 最大解像度 | 説明 | 参考構成 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | LVDS0 / LVDS1 | VP1 → LVDS0/1; VP2 → LVDS0/1 | 1280x800 | 単一チャネルLVDSのパネル | rk3567-evb2-lp4x-v10-single-channel-lvds.dts rk3568-evb1-ddr4-v10-single-channel-lvds.dts |
| 2 | 1 | LVDS0 + LVDS1 | VP1 → LVDS0 + LVDS1; VP2 → LVDS0 + LVDS1 | 1920x1080 | デュアル LVDS、デュアルチャネル LVDS | rk3567-evb2-lp4x-v10-dual-channel-lvds.dts |
| 3 | 2 | LVDS0 + LVDS1 | VP1 → LVDS0, VP2 → LVDS1; VP2 → LVDS0, VP1 → LVDS1 | パネルあたり 1280x800 | シングルチャンネルLVDSパネルに接続された2つのVP | rk3567-evb2-lp4x-v10-two-vp-two-separate-single-channel-lvds.dts rk3568-evb1-ddr4-v10-two-vp-two-separate-single-channel-lvds.dts |
| 4 | 2 | LVDS0 + LVDS1 | VP1 → LVDS0, VP1 → LVDS0; VP2 → LVDS0, VP2 → LVDS0 | パネルあたり 1280x800 | 1つのVP、2つの単一チャネルLVDSのパネル、各表示の半分VPの内容 | rk3567-evb2-lp4x-v10-one-vp-two-single-channel-lvds.dts rk3568-evb1-ddr4-v10-one-vp-two-single-channel-lvds.dts |
| 5 | 2 | LVDS0 + LVDS1 | VP1 → LVDS0 + LVDS1; VP2 → LVDS0 + LVDS1 | パネルあたり 1280x800 | 1 つの VP、2 つのシングル チャネル LVDS パネル、両方とも同一のコンテンツを表示 (コネクタ ミラー) | この記事の関連セクションを参照してください |

これら 5 つのシナリオの実際の効果を次の図に示します。

![ソース技術図 — PDF 9](/docs/rockchip-lvds/assets/en-p9-X66.jpg)

RK356X の場合、ビデオ ポートと LVDS の割り当て関係は次の図に示されています。

![ソース技術図 — PDF 10](/docs/rockchip-lvds/assets/en-p10-X69.webp)

## 5. .. 異なるシナリオのLVDS構成例 {#5-lvds-configuration-examples-for-different-scenarios}

このセクションでは、さまざまな LVDS の構成例を紹介します。 LVDS 出力にはさまざまな組み合わせがありますが、実際に考慮する必要があるのは次の 2 点のみです。

デュアルチャネル LVDS、つまり Dual LVDS かどうか。

実際の LVDS がどの VP に対応するか。

デュアル LVDS の場合、2 つの LVDS ノードを有効にする必要があり、デュアル LVDS が使用されていることを示すためにデュアルチャネル属性を LVDS0 ノードに追加する必要があります。

```text
&lvds0 {
   status = "okay";

   dual-channel;
};
```

また、LVDS がどの VP に対応するかを確認する必要があります。デュアル LVDS の場合、LVDS0 と LVDS1 の両方が VP1 を使用するか、両方が出力として VP2 を使用します。残りの場合、構成は特定のシナリオに従って実行されます。

```text
/*
 * Example 1: Two VPs are respectively connected to a single-channel LVDS panel

 * VP1 -> LVDS0, VP2 -> LVDS1
 */
&lvds0_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "okay";
};

/*
 * Example 2: Two VPs are respectively connected to a single-channel LVDS panel (in reverse
order)

 * VP2 -> LVDS0, VP1 -> LVDS1
 */
&lvds0_in_vp2 {
   status = "okay";
};

&lvds1_in_vp1 {
   status = "okay";
};
```

### 5.1 シングルチャネル LVDS 構成 {#51-single-channel-lvds-configuration}

シングルチャネル LVDS を構成する場合、次のパラメータを確認する必要があります。

パネルのタイミング、出力フォーマット、対応するイネーブル ピン、および PWM バックライト ピン

LVDS0とLVDS1のどちらから出力するか

VP1 または VP2 から LVDS に出力するかどうか

RK356X のシングルチャネル LVDS の場合、次の図に示すように、LVDS と VP の間に 4 つの割り当て関係があります。

![ソース技術図 — PDF 12](/docs/rockchip-lvds/assets/en-p12-X81.webp)

LVDS0 を出力する VP1 を例として、DTS 構成プロセスを簡単に紹介します。

1\。パネル ノードを設定し、パネル タイミング、出力フォーマット、イネーブル、およびバックライト ピンを構成し、パネルを LVDS ノードに関連付けます。

```text
panel {
   compatible = "simple-panel";

   backlight = <&backlight>;
   power-supply = <&vcc3v3_lcd0_n>;
   enable-delay-ms = <20>;
   prepare-delay-ms = <20>;
   unprepare-delay-ms = <20>;
   disable-delay-ms = <20>;
   bus-format = <MEDIA_BUS_FMT_RGB666_1X7X3_SPWG>;
   width-mm = <217>;
   height-mm = <136>;

   display-timings {
      native-mode = <&timing0>;
      timing0: timing0 {

         clock-frequency = <67000000>;
         hactive = <800>;
         vactive = <1280>;
         hback-porch = <60>;
         hfront-porch = <60>;

         vback-porch = <4>;
         vfront-porch = <2>;
         hsync-len = <8>;
         vsync-len = <8>;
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
         panel_in_lvds0: endpoint {
           remote-endpoint = <&lvds0_out_panel>;
         };
      };
   };
};
```

2\。対応する LVDS ノードを有効にして、それをパネル ノードに関連付けます。

```text
&lvds0 {
   status = "okay";
   ports {

      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

3\。 LVDS が出力される VP を指定します。

```text
&lvds0_in_vp1 {
   status = "okay";

 };
```

### 5.2 デュアル LVDS (デュアルチャネル LVDS) 構成 {#52-dual-lvds-dual-channel-lvds-configuration}

このセクションの構成は RK356X に適用されます。

1\。 LVDS0 の lvds ノードにデュアルチャネル属性を追加して、デュアル LVDS が使用されていることを示します。

```text
&lvds0 {
   status = "okay";
   dual-channel;


   ports {
      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

2\。ビデオポートの割り当て方法を指定します。 RK356X のデュアル LVDS の場合、VP1 または VP2 のいずれかに出力するように選択できます。次の図は、考えられるすべての割り当て方法を示しています。

![ソース技術図 — PDF 14](/docs/rockchip-lvds/assets/en-p14-X88.webp)

次の例は、VP1、つまり図の方法 1 を使用した出力を示しています。

```text
&lvds0_in_vp1 {
   status = "okay";
};


&lvds1_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "disabled";
};
```

3\。 LVDS チャネルの出力順序を指定します。

```text
panel {
   /* ... Relevant panel parameters are filled in here */


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         dual-lvds-odd-pixels; /* Output odd pixels */
         panel_in_lvds0: endpoint {
           remote-endpoint = <&lvds0_out_panel>;
         };
      };
      port@1 {
         reg = <1>;
         dual-lvds-even-pixels; /* Output even pixels */

         panel_in_lvds1: endpoint {
           remote-endpoint = <&lvds1_out_panel>;
         };
      };
   };
};
```

この例では、LVDS0 は、dual-lvds-odd-pixels、つまり奇数ピクセルを出力します。 LVDS1 は、dual-lvds-even-pixels、つまり偶数ピクセルを出力します。実際には、それらの順序は必要に応じて入れ替えることができます。

### 5.3 RK3288 に適用可能なデュアル LVDS (デュアルチャネル LVDS) 構成 {#53-dual-lvds-dual-channel-lvds-configuration-applicable-to-rk3288}

このセクションは RK3288 に適用されます。

1\。デュアルチャネル属性を lvds ノードに追加して、デュアル LVDS が使用されていることを示します。

```text
&lvds {
   status = "okay";
   dual-channel;


   ports {
      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

2\。 LVDS が出力される VOP を指定します (vopb または vopl)。

```text
/* Output on vopb */
&lvds_in_vopb {

   status = "okay";
};

/* Or, output on vopl */
&lvds_in_vopl {
   status = "okay";
}
```

3\。 LVDS チャネルの出力順序を指定します。 RK3288 の場合、rockchip,data-swap 属性を lvds ノードに追加して、出力順序を入れ替えることができます。

```text
&lvds {
   rockchip,data-swap;

};
```

### 5.4 それぞれが独立したシングルチャネル LVDS パネルに接続された 2 つの VP の構成 {#54-configuration-for-two-vps-each-connected-to-an-independent-single-channel-lvds-panel}

この場合、シングルチャネル LVDS 構成に従って各シングルチャネル LVDS を構成するだけで済みます。

この場合、デュアルチャネル属性を設定しないでください。設定しないと、デュアル LVDS として認識されます。

実際の使用では、Video Port の割り当て方法を指定する必要があります。次の図に示すように、2 つの割り当て方法が考えられます。

![ソース技術図 - PDF 17](/docs/rockchip-lvds/assets/en-p17-X100.webp)

次の DTS の例は、図の方法 1 と方法 2 にそれぞれ対応します。

```text
/*
 * VP1 -> LVDS0, VP2 -> LVDS1

 */
&lvds0_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "okay";
};

/*
 * Or, VP2 -> LVDS0, VP1 -> LVDS1
 */
&lvds0_in_vp2 {

   status = "okay";
};

&lvds1_in_vp1 {
   status = "okay";
};
```

### 5.5 2 つのシングルチャネル LVDS パネルに接続された 1 つの VP の構成 {#55-configuration-for-one-vp-connected-to-two-single-channel-lvds-panels}

このシナリオでは、1 つの VP が 2 つのシングルチャネル LVDS パネルに接続されており、各パネルには VP のコンテンツの半分が表示されます。

この場合、現在はデュアル LVDS の拡張機能として実装されていることに注意してください。したがって、その構成方法はデュアル LVDS の構成方法と似ています。

1\。 LVDS0 の lvds ノードにデュアルチャネル属性を追加します。

```text
&lvds0 {
   status = "okay";
   dual-channel;


   ports {
      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

2\。ビデオポートの割り当て方法を指定します。 RK356X 上の 2 つのシングルチャネル LVDS パネルに接続された 1 つの VP のシナリオでは、VP1 または VP2 のいずれかに出力するように選択できます。可能な割り当て方法を次の図に示します。

![ソース技術図 — PDF 19](/docs/rockchip-lvds/assets/en-p19-X106.webp)

次の例は、VP1、つまり図の方法 1 を使用した出力を示しています。

```text
&lvds0_in_vp1 {
   status = "okay";

};

&lvds1_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "disabled";
};
```

3\。 LVDS チャネルの出力順序を指定します。

```text
panel {
   /*... Relevant panel parameters are filled in here */


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         dual-lvds-left-pixels; /* Output the left-half content */
         panel_in_lvds0: endpoint {

           remote-endpoint = <&lvds0_out_panel>;
         };
      };
      port@1 {
         reg = <1>;
         dual-lvds-right-pixels; /* Output the right-half content */
         panel_in_lvds1: endpoint {
           remote-endpoint = <&lvds1_out_panel>;
         };
      };
   };
};
```

現在の実装では、出力順序を区別するために、dual-lvds-left-pixels 属性と Dual-lvds-right-pixels 属性を追加定義しました。実際の使用に応じて変更できます。

### 5.6 2 つのシングルチャネル LVDS パネルに接続された 1 つの VP の構成 (コネクタミラー) {#56-configuration-for-one-vp-connected-to-two-single-channel-lvds-panels-connector-mirror}

このシナリオでは、1 つの VP が 2 つのシングルチャネル LVDS パネルに接続されており、各パネルは同じタイミング パラメータを持ち、まったく同じコンテンツを表示します。

各パネルのタイミングの構成については、シングル チャネル LVDS 構成を参照できます。

ビデオ ポートと LVDS の割り当て方法に関しては、VP1 または VP2 のいずれかから出力するように指定できます。

![ソース技術図 - PDF 21](/docs/rockchip-lvds/assets/en-p21-X112.webp)

```text
/* Output using VP1 */
&lvds0_in_vp1 {
   status = "okay";

};

&lvds1_in_vp1 {
   status = "okay";
};

/* Or, output using VP2 */
&lvds0_in_vp2 {
   status = "okay";
};

&lvds1_in_vp2 {

   status = "okay";
};
```

## 6. .. LVDS デバッグ方法 {#6-lvds-debugging-method}

VOP のサマリー ノードを使用すると、現在の LVDS コネクタ情報を表示できます。

```text
cat /sys/kernel/debug/dri/0/summary
```

デュアル LVDS が有効になり、ドライバーが正常にロードされると、LVDS-DUAL という名前のコネクタ ノードが表示されます。

![ソース技術図 - PDF 22](/docs/rockchip-lvds/assets/en-p22-X115.webp)

1 つの VP が 2 つのシングルチャネル LVDS パネルに接続され、各パネルが VP のコンテンツの半分を表示するシナリオでは、LVDS-DUAL としても表示されることに注意してください。

2 つのシングルチャネル LVDS パネルを使用すると、異なる LVDS コネクタ ノードが表示されます。

![ソース技術図 - PDF 23](/docs/rockchip-lvds/assets/en-p23-X120.webp)

現時点では、LVDS コネクタがどの VP に割り当てられるかは、特定の構成によって異なります。

## 7. . よくある質問 {#7-faq}

### 7.1 LVDS1 チャネルに出力がない {#71-no-output-on-lvds1-channel}

まず、VOP サマリーの出力情報をチェックして、LVDS1 が正しく有効になっていることを確認します。それでも出力がない場合は、ローダーを更新してみてください。

### 7.2 デュアル LVDS によるぼやけた/ギザギザのコンテンツ出力 {#72-blurredjagged-content-output-by-dual-lvds}

LVDS0 と LVDS1 の出力が反転する可能性があります。 DTS 構成内のデュアル lvds-奇数ピクセル属性とデュアル lvds-偶数ピクセル属性の位置を交換してみることができます。

### 7.3 表示内容が白黒になる {#73-display-content-is-blackwhite}

ハードウェアの接続と、バックライト ピンとイネーブル ピンの出力が正しいかどうかを確認してください。

### 7.4 LVDS コモンモード/差動モード電圧の変更 {#74-modify-lvds-common-modedifferential-mode-voltage}

RK356X の場合、PHY に対応する DTS 属性を変更します。

このうち、inno,lvds-vcom はコモンモード電圧、inno,lvds-vod は差動モード電圧です。

RK356X のコモンモード電圧は次のとおりです。

1000 mV

950 mV (デフォルト値)

900 mV

850 mV

RK356X の差動モード電圧は次のとおりです。

400 mV

350 mV (デフォルト値)

300 mV

250 mV

```text
&video_phy0 {
      inno,lvds-vcom = <1000>; /* 1000mV */
      inno,lvds-vod = <400>; /* 400mV */

};
```

{% endraw %}

