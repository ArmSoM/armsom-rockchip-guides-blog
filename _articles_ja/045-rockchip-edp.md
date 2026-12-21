---
title: RockchipeDPの完全な開発者ガイド:パネル、リンクの訓練、PSRおよび信号のデバッグ
description: eDPアーキテクチャ、DTS、EDIDタイミング、PSR、デュアルチャネル構成、デバッグコマンド、AUX/リンクトレーニング診断パッチを完了します。
translation_key: 045-rockchip-edp
slug: 045-rockchip-edp
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- eDP
- RK3288
- RK3399
- RK3568
- RK3588
- RK3576
- PSR
keywords: ArmSoMのRockchipeDPのパネル・リンクの訓練PSR RK3576 RK3588
excerpt: eDPアーキテクチャ、DTS、EDIDタイミング、PSR、デュアルチャネル構成、デバッグコマンド、AUX/リンクトレーニング診断パッチを完了します。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipeDPの完全な開発者ガイド:パネル、リンクの訓練、PSRおよび信号のデバッグ

これは Rockchip eDP プラットフォームのリファレンスです。ソース製品の表には、Linux カーネル 4.4 以降の RK3288/RK3399、4.19 以降の RK356x、5.10 以降の RK3588、および 6.1 以降の RK3576 がリストされています。 ArmSoM プロジェクトの場合は、実際のボード SoC、公開された eDP インターフェイス、パネルの電源/バックライト、HPD/PHY 配線、SDK/BSP、およびカーネル パッチを検証します。 SoC の機能は、すべてのボードでサポートを確立しているわけではありません。 ArmSoM ハードウェア検証は実行されませんでした。 470mW PSR の数値、ログ、表示写真はソースの例であり、ArmSoM の測定値ではありません。

ソース: RockchipeDPインターフェイス開発者ガイド、両方の言語でV2.3.0。中国語は中国ソースに従います。英語とロシア語は同じ技術的な章を保持し、英語のソースに従ってください。中国語の数字は中国語PDFから来ます。英語とロシアの数字は英語PDFから来ています。ソースコードの一貫性、RK3399レートテーブルを含む帯域幅の例は、サイレントな変更や構成定数なしで記録されます。

[編集メモ](/docs/rockchip-edp/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . プロフィール {#1-overview}

この文書は、主にRockchipプラットフォームプロセッサのeDPディスプレイインターフェイスに関連する一般的な問題のための基本的な機能、ワークフロー、および分析ガイドを紹介します。 目的は、エンジニアがRockchipプラットフォームのeDPインターフェースディスプレイドライバフレームワークとハードウェアインターフェイスのより良い理解を持っていることを可能にし、共通の問題の分析を通じて迅速に見つけ、最適化、解決することです。

## 2. eDP 基本的な導入 {#2-edp-basic-introduction}

### 2.1 DRM 表示フレームワーク {#21-drm-display-framework}

libdrm を介したアプリケーションと DRM ドライバー間の対話プロセスは次のとおりです。

![源の技術的な図(EN、6)](/docs/rockchip-edp/assets/en-p6-1.webp)

### 2.2 eDPインターフェイス システムフレームワーク {#22-edp-interface-system-framework}

次の図は、eDPの典型的なアプリケーションブロック図です。

![出典技術図(EN, 7)](/docs/rockchip-edp/assets/en-p7-1.webp)

eDPプロトコルは、埋め込まれたアプリケーションの方向にあるDP(ディスプレイポート)プロトコルの拡張であり、ラップトップ、タブレットコンピュータ、携帯電話などの製品分野に広く使用されています。

eDPのハードウェア インターフェイスは主にeDPの源および流し装置間の相互機能を達成する主要なリンク、AUX CHおよびHPDから成っています。

メインリンク: 1/2/4 ペアの差動信号で構成され、ビデオおよびオーディオ データ ストリームの送信に使用されます。

eDP v1.3はRBR 1.62G/HBR 2.7G/HBR2 5.4G bps/laneを、eDP v1.4はR216 2.16G/R243 2.43G/R324 3.24G/R432 4.32G bps/lane 4つの推薦された率を加えます。

AUX CH: ソースデバイスとシンクデバイスの間で、DPCD の読み書きや EDID 解析などの構成情報を 1 Mbps の伝送速度で交換するために使用される、一対の半二重差動データ伝送パス。

HPD: ソース側では、通常、ホットプラグ検出機能を備えた 1 つのピンで、シンク デバイスの接続ステータスを検出し、その HDP IRQ 要求に応答するために使用されます。

Sink デバイスが切断状態から接続状態に変化すると、HPD ピンが Low レベルから High レベルに変化する必要があります。

HPD は、シンク デバイスの動作ステータスを反映できます。 HPD が High の場合、通常、シンクが通常の表示の準備ができた状態にあることを示します。ハードウェア設計段階では、ソースとシンクの両端に HPD ピンを接続することをお勧めします。

### 2.3 eDPリンクトレーニング {#23-edp-link-training}

![出典技術図(EN、8)](/docs/rockchip-edp/assets/en-p8-1.webp)

上の図に示すように、リンク トレーニングのプロセスは次のとおりです。

1: シンクの電源がオンになると、HPD プラグ パルス信号がソースに送信されます。

2-3: ソースはシンク DPCD を読み取り、シンクのサポートされている機能を判断します。

4-5: ソースはシンク EDID を読み取り、シンクによってサポートされている表示タイミング情報を決定します。

6: ソースは、典型的なMAX_LINK_RATEおよびMAX_LANE_COUNTなどのDPCDにリンク構成を書きます;

7: ソースはリンク トレーニングを開始し、シンクはクロック リカバリとイコライゼーションを実行します。

8-9: ソースは DPCD を読み取ってリンク ステータスを取得し、リンク トレーニングの結果を決定します。失敗した場合はステップ 7 に戻ります。

10: リンク トレーニングが成功した後、ソースは MSA データを送信し、シンクはビデオ ストリーム構成を解析してストリーム クロックを回復します。

11: ソースはビデオ データ ストリームを送信します。

## 3. . RockchipプラットフォームeDPの紹介 {#3-introduction-to-rockchip-platform-edp}

### 3.1 機能のハイライト {#31-feature-highlights}

| 特徴 | RK3288 | RK3399 | RK3568 | RK3588 | RK3576 |
| --- | --- | --- | --- | --- | --- |
| eDPバージョン | v1.3 | v1.3 | v1.3 | v1.3 | v1.3 |
| DPモード | サポートされていません | サポートされていません | サポートされていません | v1.2 | v1.2 |
| 最大解像度 | 2560x1600@60Hz | 2560x1600@60Hz | 2560x1600@60Hz | 3840x2160@60Hz | 3840x2160@60Hz |
| メインリンクレーン | 1/2/4レーン | 1/2/4レーン | 1/2/4レーン | 1/2/4レーン | 1/2/4レーン |
| メインリンク速度 | 2.7/1.62 Gbps/レーン | 2.7/1.62 Gbps/レーン | 2.7/1.62 Gbps/レーン | 5.4/4.32/3.24/2.7/2.43/2.16/1.62 Gbps/レーン | 5.4/4.32/3.24/2.7/2.43/2.16/1.62 Gbps/レーン |
| AUX_CH | 1 M | 1 M | 1 M | 1 M | 1 M |
| カラーフォーマット | RGB | RGB | RGB | RGB/YUV444/YUV422 | RGB/YUV444/YUV422 |
| 色の濃さ | 8bpc | 8bpc | 8bpc | 8/10 bpc (RGB のみ 6 bpc) | 8/10ビット(RGBのみ6bpc) |
| ASSR | サポートされています | サポートされています | サポートされています | サポートされています | サポートされています |
| I2S | サポートされていません | サポートされていません | サポートされていません | サポートされています | サポートされています |
| SPDIF | サポートされていません | サポートされていません | サポートされていません | サポートされています | サポートされています |
| PSR | サポートされていません | サポートされていません | サポートされていません | サポートされています | サポートされています |
| ディスプレイ分割モード | サポートされていません | サポートされていません | サポートされていません | サポートされています | サポートされています |

### 3.2 VOPとeDPの関係 {#32-edp-connection-with-vop}

詳細は「VOP2プラットフォーム表示パスウェイ」のセクションで「Rockchip_Developer_Guide_DRM_Display_Driver_CN」のドキュメントを参照してください。

### 3.3 ドライバーファイル {#33-driver-files}

U-Boot ドライバー:

```text
/* Controller */
drivers/video/drm/analogix_dp.c
drivers/video/drm/analogix_dp.h

drivers/video/drm/analogix_dp_reg.c

/* PHY */
/* RK3568 */
drivers/phy/phy-rockchip-naneng-edp.c
/* RK3588/RK3576 */
drivers/phy/phy-rockchip-samsung-hdptx.c

/* Panel */
drivers/video/drm/rockchip_panel.c
```

カーネルドライバー:

```text
/* Controller */
drivers/gpu/drm/bridge/analogix/analogix_dp_core.c

drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
drivers/gpu/drm/bridge/analogix/analogix_dp_reg.h
drivers/gpu/drm/rockchip/analogix_dp-rockchip.c
include/drm/bridge/analogix_dp.h

/* PHY */
/* RK3568 */
drivers/phy/rockchip/phy-rockchip-naneng-edp.c
/* RK3588/RK3576 */
drivers/phy/rockchip/phy-rockchip-samsung-hdptx.c

/* Panel */

drivers/gpu/drm/panel/panel-simple.c
```

RK3288/RK3399 eDP PHY では、別々のドライバーはありません。Analogix DP コントローラードライバーには、PHY 関連の構成操作が含まれます。

## 4. . ソフトウェア構成 {#4-software-configuration}

### 4.1 モジュールの有効化 {#41-module-enable}

#### 4.1.1 コントローラーの DTS 構成 {#411-controller-dts-configuration}

eDPコントローラーのDTS構成は、接続されたディスプレイデバイスの種類に依存し、パネル(画面)とモニター(表示)のシナリオを区別します。次のテキストは、RK3588プラットフォームで出力されるeDP0を図形として使用します。

4.1.1.1 HPD 構成

eDPプロトコルはHPD機能を任意に指定していますが、HPDのレベルはSinkデバイスの動作状況を決定する上で重要な基礎であり、ハードウェア設計フェーズ中にHPD機能の設定を検討することをお勧めします。

画面端に異常がある場合、HPD は問題を回避するためにマスター コントロールに通知できます。

HPD を設定すると、AUX エラーやリンク トレーニングの失敗など、不当なタイミング設定によって引き起こされる表示異常を効果的に軽減できます。

ハードウェア設計が HDP 機能をサポートしていない場合は、強制 HPD 構成を有効にする必要があります。 HDP を必要とするデザインの場合、Rockchip プラットフォームは Function Pin HPD メソッドと GPIO HPD メソッドの両方をサポートできます。

HPDを強制する

```text
&edp0 {
 force-hpd;
};
```

機能ピン HPD:

```text
&edp0 {
 pinctrl-names = "default";
 pinctrl-0 = <&hdmim0_tx0_hpd>;

};
```

さまざまなプラットフォームの HPD 機能ピン pinctrl 構成は次のとおりであり、特定のハードウェア設計図に従って確認する必要があります。

|  | Pinctrl 設定 |
| --- | --- |
| RK3288 | edp_hpd (GPIO7_B3) |
| RK3399 | edp_hpd (GPIO4_C7) |
| RK3568 | edpdpm0_pins (GPIO4_C4) \| edpdpm1_pins (GPIO0_C2) |
| RK3588 | hdmim0_tx0_hpd (GPIO1_A5) \| hdmim0_tx1_hpd (GPIO1_A6) \| hdmim1_tx0_hpd (GPIO3_D4) \| hdmim1_tx1_hpd (GPIO3_B7) |
| RK3576 | edp_txm0_pins (GPIO4_C1) \| edp_txm1_pins (GPIO0_B6) |

GPIO HPD:

HPD 機能を実装するには、任意の GPIO を選択できます。

```text
&edp0 {
 pinctrl-names = "default";
 pinctrl-0 = <&edp0_hpd>;

 hpd-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_HIGH>;
};

&pinctrl {
 edp {
   edp0_hpd: edp0-hpd {
    rockchip,pins = <1 RK_PA5 0 &pcfg_pull_none>;
   };
 };
};
```

ソース デバイスとシンク デバイスがケーブルで接続されていないときにドライバーが状態を誤って接続済みと認識する異常が発生した場合は、対応する GPIO をプルダウンとして構成して安定性を向上させることができます。

```text
&pinctrl {
 edp {
   edp0_hpd: edp0-hpd {

    rockchip,pins = <1 RK_PA5 0 &pcfg_pull_down>;
   };
 };
};
```

4.1.1.2 パネルシナリオ

```text
&edp0 {
   status = "okay";
   pinctrl-names = "default";

   pinctrl-0 = <&hdmim0_tx0_hpd>;

   ports {
      port@1 {
         reg = <1>;

         edp_out_panel: endpoint {
           remote-endpoint = <&panel_in_edp>;
         };
      };
   };
};
```

4.1.1.3 監視シナリオ

RK3588/RK3576 プラットフォームの eDP インターフェイスは、DP モードをサポートできます。 DP として使用される場合、HPD (「HPD DTS 構成」を参照してください) を構成する必要があります。

DTS arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4-v10-hdmi2dp.dts(ネーミング理由:HDMIとeDP PHYはコンボであるため、このボードは直接HDMIソケットをDPソケットに変換し、eDPをDPとして使用しています):

```text
&edp1 {
   pinctrl-names = "default";
   pinctrl-0 = <&hdmim0_tx1_hpd>;

   status = "okay";
};
```

#### 4.1.2 PHY DTS 構成 {#412-phy-dts-configuration}

RK3568/RK3588/RK3576 では、PHY DTS の設定が必須で、RK3288/RK3399 は不要です。

```text
/* RK3568 */
&edp_phy {
      status = "okay";

};

/* RK3588/RK3576 */
&hdptxphy0 {
     status = "okay";
};

&hdptxphy_hdmi0 {
     status = "disabled";
};
```

RK3588 と RK3576 では、eDP と HDMI インターフェイスは PHY 上でコンボです。 eDP を使用する場合は、対応する HDMI PHY ノード hdptxphy_hdmi0/hdptxphy_hdmi1 が無効になっていることを確認してください。

RK3588およびRK3576では、eDP PHYは、Link Training Tableの構成をサポートし、信号の品質を最適化し、目図インジケータを調整するために使用されるデフォルト値を置き換えることができます。

```text
&hdptxphy0 {
      /* Single Vdiff Training Table (optional) */
      training-table = /bits/ 8 <

         /* voltage swing 0, pre-emphasis 0->3 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         /* voltage swing 1, pre-emphasis 0->2 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         /* voltage swing 2, pre-emphasis 0->1 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04

         /* voltage swing 3, pre-emphasis 0 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
      >;
      status = "okay";
};
```

RK3588 と RK3576 eDP は、 Source と Sink 間の Lane P/N シグナルが逆転するハードウェア設計のシナリオで使用できる、レーンの差動信号 P/N Swap 機能をサポートしています。参照構成は次のとおりです。

```text
&hdptxphy0 {
      /* swap lane1 P/N */

      lane-polarity-invert = <0 1 0 0>;
      status = "okay";
};
```

#### 4.1.3 パネル DTS 構成 {#413-panel-dts-configuration}

パネルのシナリオでは、eDP の表示タイミングはパネルのドライバーを通して伝達されます。 Rockchipのプラットホームの eDP パネルで使用されるドライバーは drivers/gpu/drm/panel/panel-simple.c です。

Kernel-5.10 以降については、Documentation/devicetree/bindings/display/panel/panel-simple.yaml にあるドキュメントを参照してください。

Kernel-4.19以降は、Documentation/devicetree/bindings/display/panel/simple-panel.txtのドキュメントを参照してください。

eDP を正常に表示するには、Panel Timing の出力が必要です。タイミング関連の情報については、ドキュメント「Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf」の「スキャン タイミングの説明」セクションを参照してください。

パネル タイミングを取得するには、次の方法があります。

EDID読み取りによる取得（推奨方法）

パネル データシートの信号タイミング仕様表から取得

スクリーンのメーカーに連絡してパネルのタイミングを入手する

注: 一部の画面では、EDID が破損しており、読み取れない場合があります。このような場合は、他の方法で Timing を取得することをお勧めします。

DTS を構成するには 2 つの方法があります。

Timing ノードを設定せず、EDID を通じて Timing を取得して出力する (推奨構成)

Timing ノードを構成し、構成された固定 Timing を通じて出力する

HPD と遅延の要件:

Timing ノードを設定せずにこの方法を使用する場合、タイミング異常による問題を防ぐために、ハードウェア設計で HPD を接続する必要があります。

Timing ノードの設定方法としては、HPD を接続することも推奨されます。

HPD が接続されていない場合は、パネルの電源投入タイミング要件を満たすように、prepare-delay-ms (VCC 電源投入から最初の AUX アクセスまでの間隔を制御) を設定する必要があります。

4.1.3.1 EDID DTS を使用した設定

カーネル6.1 対応する DTS は RK3588S EVB1 に例をつけて、arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi に設置しています。

```text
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

   port {
      panel_in_edp: endpoint {
         remote-endpoint = <&edp_out_panel>;
      };
   };

};
```

バックライト ノードの pwms の構成は、実際のハードウェア接続に応じて変更し、画像を表示する前にバックライトが適切に点灯するようにする必要があります。

詳細は、PWMモジュール参照文書Rockchip_Developer_Guide_Linux_PWM_CNを参照してください。

電源構成はパネルの電源用です。

シンクに異常があるシナリオでは、パネルまたはブリッジの電源を強制的にオン/オフしてデバイスをリセットするのが一般的な方法です。パネルの電源がメイン コントローラによって電源のオン/オフを制御できることを確認してください。

Enable-gpios/reset-gpios は、パネルのイネーブル/リセット ピンの構成に使用されます。実際のハードウェア回路設計に従って変更する必要があります。

(オプション) イネーブル ピンは通常、画面側の電源を有効にするために使用され、gpio 構成は電源回路の特定の設計によって異なります。

(オプション) リセット ピンは通常、画面側から直接引き出されており、リセット機能のトリガー条件はデータシートに指定されています。 gpio 構成は、リセット回路の特定の設計によって異なります。

遅延ミリ秒構成は、パネル データシートに指定されている電源オン/オフおよびリセットのタイミング要件を満たしている必要があります。

(オプション) イネーブル ピンを有効にした後、または無効にする前に、enable-lay-ms/disable-lay-ms を遅延制御に使用します。

(オプション) リセット ピンを有効にした後の遅延制御には、reset-delay-ms が使用されます。

(オプション) prepare-lay-ms/unprepare-lay-ms は、電源投入後または電源切断前の遅延制御に使用されます。

(以下の遅延msに関する説明はDocumentation/devicetree/bindings/display/panel/panel-simple.yamlより抜粋)

```text
......
 prepare-delay-ms:
   description: |

    the time (in milliseconds) that it takes for the panel to
    become ready and start receiving video data
 enable-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    display the first valid frame after starting to receive
    video data
 disable-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    turn the display off (no content is visible)
 unprepare-delay-ms:

   description: |
    the time (in milliseconds) that it takes for the panel
    to power itself down completely
 reset-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    reset itself completely
 init-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    send init command sequence after reset deassert
......
```

4.1.3.2 固定タイミング DTS 構成

DTS 固定パネル タイミングの利点:

インターフェイスは EDID 情報を読み取らなくなり、EDID 読み取りエラーによって引き起こされる例外を回避します。

要件に応じてタイミング パラメータを調整できるため、ピクセル アライメントやクロックの特別な周波数分割が必要な問題を回避できます。

DTS 固定パネル タイミングの欠点:

タイミング設定がパネルの要件を満たしていない場合、トレーニングの失敗や表示異常が発生します。

EDID データの乱れ、特殊なクロック周波数、タイミング パラメータの調整の必要性など、特定のパネルの特殊な場合には、タイミング DTS 構成を修正できます。

display_timing構造とその変数のDRMフレームワークの説明は、以下の例で、include/video/display_timing.hに見つけることができます。

```text
/*
 * Single "mode" entry. This describes one set of signal timings a display can
 * have in one setting. This struct can later be converted to struct videomode

 * (see include/video/videomode.h). As each timing_entry can be defined as a
 * range, one struct display_timing may become multiple struct videomodes.
 *
 * Example: hsync active high, vsync active low
 *
 *            Active Video
 * Video ______________________XXXXXXXXXXXXXXXXXXXXXXX____________________
 *  |<- sync ->|<- back ->|<----- active ----->|<- front ->|<- sync..
 *  |    |  porch |        |  porch |
 *
 * HSync _|¯¯¯¯¯¯¯¯¯¯¯|___________________________________________|¯¯¯¯¯¯¯¯¯
 *
 * VSync ¯|__________|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|_________

 */
struct display_timing {
   struct timing_entry pixelclock;

   struct timing_entry hactive; /* hor. active video */
   struct timing_entry hfront_porch; /* hor. front porch */
   struct timing_entry hback_porch; /* hor. back porch */
   struct timing_entry hsync_len; /* hor. sync len */

   struct timing_entry vactive; /* ver. active video */
   struct timing_entry vfront_porch; /* ver. front porch */
   struct timing_entry vback_porch; /* ver. back porch */

   struct timing_entry vsync_len; /* ver. sync len */

   enum display_flags flags; /* display flags */
};
```

Timing 基本パラメータの計算方法については、以下を参照してください。

本体の材質は、hsync_len+hback_porch+hactive+hfront_porch

hsync_start = hfront_porch + hactive

hsync_end = htotal - hback_porch = hsync_len + hactive + hfront_porch

対称 = vsync_len + vback_porch + Vactive + vfront_porch

vsync_start = vfront_porch + vactive

vsync_end = vtotal - vback_porch = vsync_len + Vactive + vfront_porch

Timing を取得すると、パネルノード内で設定され、タイミングパラメータは DRM フレームワークによる対応する display_timing 構造に認識され、以下のように設定参照されます。

```text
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

         remote-endpoint = <&edp_out_panel>;
      };
   };
};
```

クロック周波数プロパティ値によって VOP によって出力されるフレーム レートが決まり、計算には DRM フレームワークのタイミング属性 htotal および vtotal が必要です。

クロック周波数が分周できない特殊な場合は、数値をゼロにして、テスト用に MHz 単位に保持することができます。

フレームレート計算は、drivers/gpu/drm/drm_modes.c の drm_mode_vrefresh() 関数の実装を参照することができます。フレームレートは fr と表記され、計算式は次のとおりです。

```text
fr = clock / (htotal * vtotal)
```

```text
/**
 * drm_mode_vrefresh - get the vrefresh of a mode

 * @mode: mode
 *
 * Returns:
 * @modes's vrefresh rate in Hz, rounded to the nearest integer. Calculates the
 * value first if it is not yet set.
 */
int drm_mode_vrefresh(const struct drm_display_mode *mode)
{
   unsigned int num, den;


   if (mode->htotal == 0 || mode->vtotal == 0)
      return 0;

   num = mode->clock;
   den = mode->htotal * mode->vtotal;

   if (mode->flags & DRM_MODE_FLAG_INTERLACE)
      num *= 2;
   if (mode->flags & DRM_MODE_FLAG_DBLSCAN)
      den *= 2;
   if (mode->vscan > 1)
      den *= mode->vscan;


   return DIV_ROUND_CLOSEST_ULL(mul_u32_u32(num, 1000), den);
}
EXPORT_SYMBOL(drm_mode_vrefresh);
```

hsync-active/vsync-active/de-active/pixelclk-active プロパティは、同期シグナルの極性をhsync/vsync/denとピクセルclk(macro 定義は、以下のdisplay_flagsセクションを参照)決定します。

hsync-active = <0>; HSYNC信号が低アクティブであるという意味のDISPLAY_FLAGS_HSYNC_LOWをインケートする。そうでなければ、DISPLAY_FLAGS_HSYNC_HIGHで、HSYNC信号が高活性である。

vsync-active = <0>; VSYNC信号が低アクティブであるという意味のDISPLAY_FLAGS_VSYNC_LOWをインケートする。そうしないと、VSYNC信号が高活性であるというDISPLAY_FLAGS_VSYNC_HIGHである。

非アクティブ = <0>;

デン信号が低アクティブであるという DISPLAY_FLAGS_DE_LOW を指示します。そうしないと、デン信号が高活性であるという意味の DISPLAY_FLAGS_DE_HIGH です。

pixelclk-active = <0>;DISPLAY_FLAGS_PIXDATA_NEGEDGE をインケートし、データ信号はクロックの落下端で有効であることを意味します。そうしないと、それは DISPLAY_FLAGS_PIXDATA_POSEDGE です。つまり、データ信号はクロックの上昇端に有効であることを意味します。

4.1.3.2.1 EDID を介した書き込みタイミング

DTS パネル ノードにタイミング ノードが設定されていない場合 (EDID DTS 設定の使用例については、セクション 4.1.3.1 を参照)、デフォルトのアクションは、AUX チャネルを使用してパネル EDID 情報を読み取ることです。

ディスプレイを接続すると、次の情報が U-Boot シリアル ポートに出力されます。

```text
#Old version code prints other EDID information
Maximum visible display size: 26 cm x 17 cm
Power management features: no active off, no suspend, no standby

Established timings:
Standard timings:
2400x1600 59 Hz (detailed)
Monitor name: LQ123P1JX31
Detailed mode clock 252750 kHz, flags[a]
H: 2400 2448 2480 2560
V: 1600 1603 1613 1646
bus_format: 1009
```

```text
#New version does not print other EDID information
edp@fded0000: detailed mode clock 148500 kHz, flags[5]
   H: 1920 2008 2052 2200

   V: 1080 1084 1089 1125
bus_format: 100a
```

次のステートメントが U-Boot ログに表示されないことを確認することが重要です。存在する場合、DTS に対応するパネル ノードがまだタイミングで構成されており、インターフェイスが EDID 情報を読み取らないことを示します。

```text
Using display timing dts
```

上記の情報から、次のことが得られます。

時計周波数 = 252750 kHz

hactive = 2400 hsync_start = 2448 hsync_end = 2480 htotal = 2560

アクティブ = 1600 vsync_start = 1603 vsync_end = 1613 vtotal = 1646

フラグ = 0xa

Timing ノードの hsync-active/vsync-active/de-active/pixelclk-active および display_flags に対応する。

display_flagsの定義はinclude/video/display_timing.hで詳しく述べています:

```text
enum display_flags {
   DISPLAY_FLAGS_HSYNC_LOW = BIT(0),
   DISPLAY_FLAGS_HSYNC_HIGH = BIT(1),

   DISPLAY_FLAGS_VSYNC_LOW = BIT(2),
   DISPLAY_FLAGS_VSYNC_HIGH = BIT(3),

   /* data enable flag */
   DISPLAY_FLAGS_DE_LOW = BIT(4),
   DISPLAY_FLAGS_DE_HIGH = BIT(5),
   /* drive data on pos. edge */
   DISPLAY_FLAGS_PIXDATA_POSEDGE = BIT(6),
   /* drive data on neg. edge */
   DISPLAY_FLAGS_PIXDATA_NEGEDGE = BIT(7),
   DISPLAY_FLAGS_INTERLACED = BIT(8),
   DISPLAY_FLAGS_DOUBLESCAN = BIT(9),
   DISPLAY_FLAGS_DOUBLECLK = BIT(10),
   /* drive sync on pos. edge */
   DISPLAY_FLAGS_SYNC_POSEDGE = BIT(11),

   /* drive sync on neg. edge */
   DISPLAY_FLAGS_SYNC_NEGEDGE = BIT(12),
};
```

bus_format = 1009

現在使用されているカラー形式を指します。詳細は include/uapi/linux/media-bus-format.h にあります

```text
/* RGB - next is 0x1024 */
#define MEDIA_BUS_FMT_RGB444_1X12 0x1016

#define MEDIA_BUS_FMT_RGB444_2X8_PADHI_BE 0x1001
#define MEDIA_BUS_FMT_RGB444_2X8_PADHI_LE 0x1002
#define MEDIA_BUS_FMT_RGB555_2X8_PADHI_BE 0x1003
#define MEDIA_BUS_FMT_RGB555_2X8_PADHI_LE 0x1004
#define MEDIA_BUS_FMT_RGB565_1X16 0x1017
#define MEDIA_BUS_FMT_BGR565_2X8_BE 0x1005
#define MEDIA_BUS_FMT_BGR565_2X8_LE 0x1006
#define MEDIA_BUS_FMT_RGB565_2X8_BE 0x1007
#define MEDIA_BUS_FMT_RGB565_2X8_LE 0x1008
#define MEDIA_BUS_FMT_RGB666_1X18 0x1009
#define MEDIA_BUS_FMT_RBG888_1X24 0x100e
#define MEDIA_BUS_FMT_RGB666_1X24_CPADHI 0x1015
#define MEDIA_BUS_FMT_RGB666_1X7X3_SPWG 0x1010

#define MEDIA_BUS_FMT_BGR888_1X24 0x1013
#define MEDIA_BUS_FMT_BGR888_3X8 0x101b
#define MEDIA_BUS_FMT_GBR888_1X24 0x1014
#define MEDIA_BUS_FMT_RGB888_1X24 0x100a
#define MEDIA_BUS_FMT_RGB888_2X12_BE 0x100b
#define MEDIA_BUS_FMT_RGB888_2X12_LE 0x100c
#define MEDIA_BUS_FMT_RGB888_3X8 0x101c
#define MEDIA_BUS_FMT_RGB888_3X8_DELTA 0x101d
#define MEDIA_BUS_FMT_RGB888_1X7X4_SPWG 0x1011
#define MEDIA_BUS_FMT_RGB888_1X7X4_JEIDA 0x1012
```

4.1.3.2.2 データシートの計算に基づく

次の図は、DTS パネルの例「lg,lp079qx1-sp0v」に対応するデータシートからの抜粋です。

![出典技術図(EN、22)](/docs/rockchip-edp/assets/en-p22-1.webp)

上記のタイミング テーブルの編集可能な転記 (空白のノートは空白のままです):

| アイテム | 説明 | シンボル | 分。 | 典型的。 | 最大。 | ユニット | 注記 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | 周波数 | fCLK | - | 200.02 | - | MHz |  |
| 同期 | アクティブ | tWHA | - | 1536 | - | tCLK |  |
| 同期 | 期間 | tHP | - | 1612 | - | tCLK |  |
| 同期 | 幅アクティブ | tWH | - | 16 | - | tCLK |  |
| 垂直同期 | アクティブ | tWVA | - | 2048 | - | tHP |  |
| 垂直同期 | 期間 | tVP | - | 2068 | - | tHP |  |
| 垂直同期 | 幅アクティブ | tWV | - | 4 | - | tHP |  |
| データイネーブル | 横長のバックポーチ | tHBP | - | 48 | - | tCLK |  |
| データイネーブル | 横型フロントポーチ | tHFP | - | 12 | - | tCLK |  |
| データイネーブル | 縦長のバックポーチ | tVBP | - | 8 | - | tHP |  |
| データイネーブル | 縦長のフロントポーチ | tVFP | - | 8 | - | tHP |  |

パネル データシートの構成に従って、ユーザーは特定のアプリケーション要件に基づいて、データシートに指定されている上限および下限のしきい値範囲内で微調整できます。

前述したようにeDPパネルタイミングノードで固定された計算されたタイミングパラメータを参照し、指定されたタイミングに応じて出力します。

### 4.2 機能構成 {#42-feature-configuration}

#### 4.2.1 パネルセルフテストモード {#421-panel-self-test-mode}

このモードは通常、パネルのデバッグ段階で使用されます。パネルが異常に表示されているが、パネル セルフテスト モードが有効になっている場合は正常に表示される場合は、シンク側が正常に動作していることを示しており、ソース側で問題を確認する必要があります。詳細については、「一般的な問題と分析方法」を参照してください。

たとえば、RK3588S EVB1 arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi をとり、DTS は、パネルをテストしたプロパティを edp ノードに追加する必要があります。

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
index 8c1d0f37b8a3..e58dd8aae2ee 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
@@ -262,6 +262,7 @@ &dp0_sound{
 };

 &edp0 {
+     panel-self-test;
      force-hpd;
      status = "okay";
```

「lg,lp079qx1-sp0v」パネルの場合、パネル セルフテスト モードは、次の 2 つのイメージの間で動的に切り替わります。

![出典技術図(EN、23)](/docs/rockchip-edp/assets/en-p23-1.webp)

![出典技術図(EN、24)](/docs/rockchip-edp/assets/en-p24-1.webp)

#### 4.2.2 コントローラセルフテストモード {#422-controller-self-test-mode}

パネルのデバッグフェーズでこのモードは通常使用されます。 画面が異常に表示されているが、Controller Self-Test モードを有効にした後に正常に表示されている場合は、eDP コントローラーからの表示チェーン - > PHY -> パネルは正常です。 分析は、VOP 上で特にディスプレイチェーンの上流を行う必要があります。 VOP に関連する分析については、ドキュメント Rockchip_Developer_Guide_DRM_Display_Driver_CN を参照することができます。

DTS で RK3588S EVB1 arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi の例を取ると、edp ノードはプロパティのアナログ、ビデオ ビット を有効にする必要があります。

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi

index 8c1d0f37b8a3..07a9de32f910 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
@@ -262,6 +262,7 @@ &dp0_sound{
 };

 &edp0 {
+     analogix,video-bist-enable;
      force-hpd;
      status = "okay";
```

eDPコントローラーの自己テスト モードはデフォルトで次のイメージを表示します:

![出典技術図(EN、25)](/docs/rockchip-edp/assets/en-p25-1.webp)

#### 4.2.3 PSRモード {#423-psr-mode}

eDP v1.3 で導入された PSR (パネルの自己リフレッシュ)は、 Source と Sink の両方のオプション機能です。 Source と Sink の両端がこの機能をサポートしたときにのみ適切に有効にすることができます。

PSR 機能が有効になると、静的表示シナリオ (静的 Android デスクトップの表示など) 中に、ディスプレイ パイプライン (VOP -> eDP -> パネル) 内の VOP モジュールと eDP モジュールの両方が自動的に低電力状態になります。これにより、システム全体の消費電力が効果的に削減されます。 Kernel-6.1 DTS 構成 arch/arm64/boot/dts/rockchip/rk3576-evb1-v10-edp-NE160QAM-NX1.dts では、静的デスクトップを表示する eDP -> パネル (NE160QAM-NX1) 経由で接続された 1 台のディスプレイの場合、PSR を有効にすると、測定された平均システム電力は約 470mW 削減されました。

```text
commit 303b0de1b8fd9f33a8cbfa935e0885c53fe9f78c
Author: Damon Ding <damon.ding@rock-chips.com>

Date: Wed Jul 16 14:22:21 2025 +0800

   drm/bridge: analogix_dp: Add &analogix_dp_plat_data.disable_psr to check whether to
disable PSR

   First of all, since the PSR feature can help to reduce the power
   consumption, the Source device, which can support PSR function,
should enable PSR if the PSR capability of Sink device is detected
rather than depending on the user to add 'support-psr' DTS property
manually.


Different platforms that use the same Analogix DP bridge driver may
have different methods for parsing the PSR capability. Therefore, add
a new flag &analogix_dp_plat_data.disable_psr to disable PSR forcely,
which set in the platform side, should be more reasonable.

If the user truly does not want to enable PSR function or the Panel
has something wrong with it, the property 'rockchip,disable-psr' will
be helpful.

Fixes: 9622f2d0f10a ("drm/bridge: analogix_dp: disable PSR feature by default")
Change-Id: Id2fce34857df80de5a1ec97f342709a6e2840ed4

Signed-off-by: Damon Ding <damon.ding@rock-chips.com>
```

上記のコミットを含むカーネルバージョンでは、eDPインターフェイスドライバは、SDCDレジスタ(DP_PSR_SUPPORTatアドレス0x70)を介してSinkのPSRサポートをチェックします。 Sinkが機能をサポートしている場合は、ドライバーは自動的にソースエンドでPSR機能を有効にします。 SinkのDPCD(DP_PSR_SUPPORT)が1(サポート済み)として読み込まれる状況に遭遇した場合、PSRが動作する状態が確認できるため、PSRが実際に動作することを確認してください。 PSRが、PSRが動作するかどうかは、PSRが正しく動作するようにしてください。

```text
&edp {
   rockchip,disable-psr;

};
```

このコミットが含まれていない場合は、edp ノードの下で support-psr プロパティを構成して、PSR 機能を手動で有効にする必要があります。

```text
&edp {
   support-psr;
};
```

#### 4.2.4 コネクタ分割モード {#424-connector-split-mode}

VOP2 によって提供されるコネクタ分割機能は、MIPI デュアル チャネル モードに似たテクノロジであり、単一のビデオ ポートの出力を水平方向に半分に分割して、タイミングが一貫した 2 つの同一/異なるインターフェイスを駆動できるようにします (詳細については、ドキュメント「Rockchip_Developer_Guide_DRM_Display_Driver_CN」の「コネクタ分割」セクションを参照してください)。

デュアルeDPコネクタスプリットシナリオを例にとらえ、アプリケーションシナリオは次の通りです。

1. シングルVPは2つのタイミングで一貫性のあるeDP画面を駆動します。

2. それぞれ、左と右半画面の画像を表示する2つのeDPスクリーン。

3. DRMフレームワークは1つのコネクタのみを登録し、アプリケーションレイヤーはeDP0デバイスをクエリすることができます。

![出典技術図(EN, 27)](/docs/rockchip-edp/assets/en-p27-1.webp)

DTS 構成の例は Kernel-6.1 arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-display-v20.dtsi で、主な構成は次のとおりです。

両方の edp0 と edp1 は同じ VP で出力する必要があります。edp0_in_vp1 と edp1_in_vp1 を同時にインスタンスで有効化できるようにします。

コネクタ分割機能の左側に表示されるインターフェイスには、rockchip,split-mode プロパティを追加する必要があります。

```text
&edp0 {
   rockchip,split-mode;
   force-hpd;

   status = "okay";

   ports {
      port@1 {
         reg = <1>;

         edp0_out_i2c5_bu18tl82: endpoint {
           remote-endpoint = <&i2c5_bu18tl82_in_edp0>;
         };
      };
   };
};


&edp0_in_vp0 {
   status = "disabled";
};

&edp0_in_vp1 {
   status = "okay";
};

&edp0_in_vp2 {
   status = "disabled";
};


&edp1 {
   force-hpd;
   status = "okay";

   ports {
      port@1 {
         reg = <1>;

         edp1_out_i2c7_bu18tl82: endpoint {

           remote-endpoint = <&i2c7_bu18tl82_in_edp1>;
         };
      };
   };
};

&edp1_in_vp0 {
   status = "disabled";
};

&edp1_in_vp1 {
   status = "okay";

};

&edp1_in_vp2 {
   status = "disabled";
};
```

#### 4.2.5 デュアルチャンネルモード {#425-dual-channel-mode}

コネクタ分割機能は通常、単一の VP 駆動インターフェイスを 2 つの画面/モニターにマップしますが、2 つの同一のインターフェイスが単一の画面/モニターを駆動するシナリオでは、左側のディスプレイ インターフェイスの Rockchip,dual-channel プロパティを有効にする必要があります。

![出典技術図(EN、28)](/docs/rockchip-edp/assets/en-p28-1.webp)

デュアルチャネル モードは、同じ実装メカニズムを共有するコネクタ分割機能のサブセットとして理解できます。違いは、左側のコネクタがマップされている場合、タイミングは VP の実際の出力タイミングと一致するように設定する必要があるのに対し、分割モード プロパティが有効になっている場合は、実際の VP タイミングの 1/2 になるように設定されるという点です。

8レーン3840x2160@144Hz eDPパネルモジュールM280DCAを例にとらえ、データシートで必要なデータマッピングは以下の通りです。

| エリア | レーン | データストリーム |
| --- | --- | --- |
| 左 | レーン0 | ピクセル 1、5、9、……、1913、1917 |
|  | レーン1 | ピクセル 2、6、10、......、1914、1918 |
|  | レーン2 | ピクセル 3、7、11、……、1915、1919 |
|  | レーン3 | ピクセル 4、8、12、……、1916、1920 |
| 右 | レーン4 | ピクセル 1921,1925,1929, ...... ,3833,3837 |
|  | レーン5 | ピクセル 1922,1926,1930, ... ,3834,3838 |
|  | レーン6 | ピクセル 1923,1927,1931, ... ,3835,3839 |
|  | レーン7 | ピクセル 1924,1928,1932, ...... ,3836,3840 |

RK3588は、eDPを4レーンで3840x2160@60Hz、8レーンで3840x2160@144Hzのデュアルチャンネル機能で実現できます。 DTSはarch/arm64/boot/dts/rockchip/rk3588-evb1-lp4-v10-edp-8lanes-M280DCA.dtsにあり、主要な設定は次のとおりです。

両方の edp0 と edp1 は同じ VP から出力する必要があります。このオプションでは、edp0_in_vp0 と edp1_in_vp0 の両方を有効にします。

デュアルチャネル機能の左側のディスプレイのインターフェイスに、rockchip,dual-channel プロパティを追加する必要があります。

```text
/ {
   panel-edp {
      compatible = "simple-panel";

      backlight = <&backlight>;
      power-supply = <&vcc3v3_edp>;
      enable-gpios = <&gpio4 RK_PC1 GPIO_ACTIVE_HIGH>;
      prepare-delay-ms = <120>;
      enable-delay-ms = <120>;
      unprepare-delay-ms = <120>;
      disable-delay-ms = <120>;

      display-timings {
         native-mode = <&timing_4kp144>;
         timing_4kp144: timing0 {
           clock-frequency = <1360800000>;

           hactive = <3840>;
           vactive = <2160>;
           hfront-porch = <160>;
           hsync-len = <40>;
           hback-porch = <160>;
           vfront-porch = <40>;
           vsync-len = <10>;
           vback-porch = <40>;
           hsync-active = <0>;
           vsync-active = <0>;
            de-active = <0>;
            pixelclk-active = <0>;
         };


         timing_4kp120: timing1 {
            clock-frequency = <1188000000>;
            hactive = <3840>;
            vactive = <2160>;
            hfront-porch = <240>;
            hsync-len = <80>;
            hback-porch = <240>;
            vfront-porch = <40>;
            vsync-len = <10>;
            vback-porch = <40>;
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
            panel_in_edp0: endpoint {

               remote-endpoint = <&edp0_out_panel>;
            };
         };

         port@1 {
            reg = <1>;
            panel_in_edp1: endpoint {
               remote-endpoint = <&edp1_out_panel>;
            };
         };
      };
   };

};

&edp0 {
   force-hpd;
   status = "okay";
   dual-channel;

   ports {
      port@1 {
         reg = <1>;

         edp0_out_panel: endpoint {
            remote-endpoint = <&panel_in_edp>;
         };
      };
   };

};

&edp0 {
   force-hpd;
   rockchip,dual-channel;
   rockchip,data-swap;
   status = "okay";

   ports {
      port@1 {
         reg = <1>;


         edp0_out_panel: endpoint {
            remote-endpoint = <&panel_in_edp0>;
         };
      };
   };
};

&edp0_in_vp0 {
   status = "okay";
};

&edp0_in_vp1 {
   status = "disabled";

};

&edp0_in_vp2 {
   status = "disabled";
};

&edp1 {
   force-hpd;
   status = "okay";

   ports {
      port@1 {

         reg = <1>;

         edp1_out_panel: endpoint {
            remote-endpoint = <&panel_in_edp1>;
         };
      };
   };
};

&edp1_in_vp0 {
   status = "okay";
};
&edp1_in_vp1 {
   status = "disabled";
};


&edp1_in_vp2 {
   status = "disabled";
};
```

## 5. .. 一般的なデバッグテクニック {#5-common-debugging-techniques}

### 5.1 DRM コネクタのステータスを確認する {#51-check-drm-connector-status}

たとえば、RK3588S EVB1 を例にとり、対応する DTS ファイルについては arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi を参照してください。

Linux システムの /sys/class/drm ディレクトリに登録された DRM デバイスが表示される。下のログに示すように、Card0 は Rockchip プラットフォーム用の Display-subsystem デバイスを表し、card0-DP-1 と Card0-eDP-1 はそれぞれ DP インターフェイス装置と eDP インターフェースデバイスに対応しています。

```text
console:/ # cat /sys/class/drm/
card0-DP-1/   card0-eDP-1/   card1/        renderD129/
card0-Writeback-1/ card0/    renderD128/   version
```

たとえば、card0-eDP-1 をとって、そのディレクトリには次の内容が含まれています。

```text
console:/ # ls /sys/class/drm/card0-eDP-1/
device dpms edid enabled modes power status subsystem uevent
```

dpms: デバイスの電源ステータス。

```text
console:/ # cat /sys/class/drm/card0-eDP-1/dpms
On
```

edid: シンク機器から取得したEDID情報。

edid-decode コマンドを使用して解析できます。

```text
console:/ # edid-decode /sys/class/drm/card0-eDP-1/edid
edid-decode (hex):


00 ff ff ff ff ff ff 00 16 83 00 00 00 00 00 00
04 17 01 00 a5 10 0c 78 06 ef 05 a3 54 4c 99 26
0f 50 54 00 00 00 01 01 01 01 01 01 01 01 01 01
01 01 01 01 01 01 ea 4e 00 4c 60 00 14 80 0c 10
84 00 78 a0 00 00 00 18 00 00 00 10 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 fe 00 4c
50 30 37 39 51 58 31 2d 53 50 30 56 00 00 00 fc
00 43 6f 6c 6f 72 20 4c 43 44 0a 20 20 20 00 3f

----------------

Block 0, Base EDID:
 EDID Structure Version & Revision: 1.0
 Vendor & Product Identification:
   Manufacturer: ETC
   Model: 0
   Made in: week 4 of 2013
 Basic Display Parameters & Features:
   Digital display
   Maximum image size: 16 cm x 12 cm
   Gamma: 2.20
   Monochrome or grayscale display
   Default (sRGB) color space is primary color space

   First detailed timing is the preferred timing
 Color Characteristics:
   Red : 0.6396, 0.3300
   Green: 0.2998, 0.6005
   Blue : 0.1484, 0.0585
   White: 0.3134, 0.3291
 Established Timings I & II: none
 Standard Timings: none
 Detailed Timing Descriptors:
   DTD 1: 1536x2048 60.600861 Hz 3:4 125.323 kHz 202.020000 MHz (120
mm x 160 mm)
            Hfront 12 Hsync 16 Hback 48 Hpol N
            Vfront 8 Vsync 4 Vback 8 Vpol N

   Dummy Descriptor:
   Alphanumeric Data String: 'LP079QX1-SP0V'
   Display Product Name: 'Color LCD'
Checksum: 0x3f
```

edid-decode ツールが現在の SDK でサポートされていない場合は、それをバイナリ ファイルとして保存して解析できます。

```text
cat /sys/class/drm/card0-eDP-1/edid > /data/edid.bin
```

Web サイト https://hverkuil.home.xs4all.nl/edid-decode/edid-decode.html を通じてパネル「lg,lp079qx1-sp0v」の EDID を解析すると、次の結果が得られます。

```text
edid-decode (hex):

00 ff ff ff ff ff ff 00 16 83 00 00 00 00 00 00

04 17 01 00 a5 10 0c 78 06 ef 05 a3 54 4c 99 26
0f 50 54 00 00 00 01 01 01 01 01 01 01 01 01 01
01 01 01 01 01 01 ea 4e 00 4c 60 00 14 80 0c 10
84 00 78 a0 00 00 00 18 00 00 00 10 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 fe 00 4c
50 30 37 39 51 58 31 2d 53 50 30 56 00 00 00 fc
00 43 6f 6c 6f 72 20 4c 43 44 0a 20 20 20 00 3f

----------------
Block 0, Base EDID:
  EDID Structure Version & Revision: 1.0
  Vendor & Product Identification:

   Manufacturer: ETC
   Model: 0
   Made in: week 4 of 2013
  Basic Display Parameters & Features:
   Digital display
   Maximum image size: 16 cm x 12 cm
   Gamma: 2.20
   Monochrome or grayscale display
   Default (sRGB) color space is primary color space
   First detailed timing is the preferred timing
  Color Characteristics:
   Red : 0.6396, 0.3300

   Green: 0.2998, 0.6005
   Blue : 0.1484, 0.0585
   White: 0.3134, 0.3291
  Established Timings I & II: none
  Standard Timings: none
  Detailed Timing Descriptors:
   DTD 1: 1536x2048 60.600861 Hz 3:4 125.323 kHz 202.020000 MHz (120
mm x 160 mm)
             Hfront 12 Hsync 16 Hback 48 Hpol N
             Vfront 8 Vsync 4 Vback 8 Vpol N
   Dummy Descriptor:
   Alphanumeric Data String: 'LP079QX1-SP0V'
   Display Product Name: 'Color LCD'

Checksum: 0x3f

----------------
Preferred Video Timing if only Block 0 is parsed:
  DTD 1: 1536x2048 60.600861 Hz 3:4 125.323 kHz 202.020000 MHz (120
mm x 160 mm)
             Hfront 12 Hsync 16 Hback 48 Hpol N
             Vfront 8 Vsync 4 Vback 8 Vpol N

----------------
Native Video Resolution:
  1536x2048


----------------
edid-decode SHA: dc3a7b9f5453 2025-04-29 13:26:06

Warnings:

Block 0, Base EDID:
  EDID Structure Version & Revision: EDID 1.0 is deprecated, do not use.

Failures:

Block 0, Base EDID:
 Basic Display Parameters & Features: Digital Video Interface Standard set to
reserved value 0x25.
 Basic Display Parameters & Features: sRGB is signaled, but the chromaticities

do not match.
 Detailed Timing Descriptor #1: Mismatch of image size 120x160 mm vs display
size 160x120 mm.
 Display Descriptor #2: Has descriptor blocks other than detailed timings.
 Display Descriptor #3: Has descriptor blocks other than detailed timings.
 Display Descriptor #4: Has descriptor blocks other than detailed timings.
EDID:
 Base EDID: The DTD max image size is 120x160mm, which is larger than the
display size 160.0x120.0mm.

EDID conformity: FAIL
```

有効: デバイスの有効ステータス。

```text
console:/ # cat /sys/class/drm/card0-eDP-1/enabled
enabled
```

モード: サポートされている解像度のリスト。

```text
console:/ # cat /sys/class/drm/card0-eDP-1/modes
1536x2048
```

status: デバイスの接続ステータス。

```text
cat /sys/class/drm/card0-eDP-1/status
connected
```

### 5.2 コントローラ/PHY レジスタの表示 {#52-viewing-controllerphy-registers}

コントローラ/PHYのベースアドレスは、eDPプラットフォームごとに以下のようにします。

|  | RK3288 | RK3399 | RK3568 | RK3588 | RK3576 |
| --- | --- | --- | --- | --- | --- |
| コントローラー | 0xff970000 | 0xff970000 | 0xfe0c0000 | 0xfdec0000/0xfded0000 | 0x27dc0000 |
| PHY | 0xff970600 | 0xff970600 | 0xfdcb0000 | 0xfed60000/0xfed70000 | 0x2b000000 |

管理者登録をダンプする指示(例としてRK3576を使用して)

```text
io -4 -l 0x400 0x27dc0000
```

PHY レジスタをダンプする手順はプラットフォームによって異なります。

RK3288/RK3399

```text
io -4 -l 0x200 0xff970600
```

RK3568

```text
io -4 -l 0x100 0xfdcb0000
```

RK3588/RK3576

```text
cat /sys/kernel/debug/regmap/2b000000.phy/registers
```

### 5.3 VOPステータスの確認 {#53-checking-vop-status}

詳細は、ドキュメント「Rockchip_Developer_Guide_DRM_Display_Driver_CN」の「現在の表示ステータスをダンプする」セクションを参照してください。

### 5.4 クロック構成の表示 {#54-viewing-clock-configuration}

詳細は「Rockchip_Developer_Guide_DRM_Display_Driver_CN」のドキュメントの「表示電流時計」セクションを参照してください。

### 5.5 強制スイッチ eDP {#55-forced-switch-edp}

RK3576プラットフォームを例にすると、eDPディスプレイパスは「Check DRM Connector Status」で導入したステータスノードを使用して強制的に切り替えることができます。

```text
console:/ # echo off > /sys/class/drm/card0-eDP-1/status
console:/ # [ 480.579852][ T333] rockchip-vop2 27d00000.vop:

[drm:vop2_crtc_atomic_disable] Crtc atomic disable vp1
[ 480.589443][ T333] [WLAN_RFKILL]: wlan_early_suspend :enter
......
console:/ # echo on > /sys/class/drm/card0-eDP-1/status
console:/ # [ 503.199908][ T333] [WLAN_RFKILL]: wlan_late_resume :enter
[ 503.199952][ T333] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] Update mode
to 1536x2048p60, type: 14(if:eDP0, flag:0x0) for vp1 dclk: 200000000
[ 503.200223][ T333] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] set
dclk_vp1 to 200000000, get 200000000
```

### 5.6 DPCD の読み取りと書き込み {#56-reading-and-writing-dpcd}

DPCDの読み込みと書き込みはdrm_dp_aux_devで実装され、ドライバの詳細は /drivers/gpu/drm/drm_dp_aux_dev.c にあります。

CONFIG_DRM_DP_AUX_CHARDEV設定オプションを有効にした後、DPCDの読み込みと書き込みは、次のコマンドで実行できます。

アドレス 0x00000 から始まる 16 個の DPCD レジスタの値を読み取る

```text
console:/ # dd if=/dev/drm_dp_aux0 bs=1 skip=$((0x00000)) count=16 status=none | od -tx1
0000000 11 06 84 41 00 00 01 c0 02 00 00 00 0f 03 00 00
0000020
```

if: aux ノードを指定します。2つの eDP インターフェイスが登録されている場合は、 /dev/drm_dp_aux0 と /dev/drm_dp_aux1 が使用可能です。

Skip: DPCD レジスタの開始アドレスを設定します。

count: 読み取る DPCD レジスタの数を設定します。

値 0x0a および 0x80 を 0x100 から始まる 2 つの DPCD レジスタに書き込む

```text
console:/ # echo -e -n "\x0a\x80" | dd of=/dev/drm_dp_aux0 bs=1 seek=$((0x100)) count=2
status=none
```

の: aux ノードを指定します。 2 つの eDP インターフェイスが登録されると、2 つのノード /dev/drm_dp_aux0 と /dev/drm_dp_aux1 が使用可能です。

Seek: DPCD レジスタの開始アドレスを設定します。

count: 書き込む DPCD レジスタの数を設定します。

### 5.7 DRM ログカテゴリの調整 {#57-adjusting-drm-log-categories}

DRM によるデバッグ ログ レベルの解釈については、「drivers/gpu/drm/drm_print.c」を参照してください。

```text
/*
 * __drm_debug: Enable debug output.
 * Bitmask of DRM_UT_x. See include/drm/drm_print.h for details.

 */
unsigned long __drm_debug;
EXPORT_SYMBOL(__drm_debug);

MODULE_PARM_DESC(debug, "Enable debug output, where each bit enables a debug category.\n"
"\t\tBit 0 (0x01) will enable CORE messages (drm core code)\n"
"\t\tBit 1 (0x02) will enable DRIVER messages (drm controller code)\n"
"\t\tBit 2 (0x04) will enable KMS messages (modesetting code)\n"
"\t\tBit 3 (0x08) will enable PRIME messages (prime code)\n"
"\t\tBit 4 (0x10) will enable ATOMIC messages (atomic code)\n"
"\t\tBit 5 (0x20) will enable VBL messages (vblank code)\n"
"\t\tBit 7 (0x80) will enable LEASE messages (leasing code)\n"

"\t\tBit 8 (0x100) will enable DP messages (displayport code)");
```

必要に応じて、DRM ログ カテゴリを調整できます。 DPCD 読み取り/書き込みに関連する出力を表示する場合は、次のコマンドを入力します。

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

前述の __drm_debug 変数の値を直接変更することもできます (注: この方法は GKI バージョンの SDK には適用できません)。

```text
diff --git a/drivers/gpu/drm/drm_print.c b/drivers/gpu/drm/drm_print.c
index 5b93c11895bb..8da96cde8308 100644
--- a/drivers/gpu/drm/drm_print.c

+++ b/drivers/gpu/drm/drm_print.c
@@ -39,7 +39,7 @@
 * __drm_debug: Enable debug output.
 * Bitmask of DRM_UT_x. See include/drm/drm_print.h for details.
 */
-unsigned long __drm_debug;
+unsigned long __drm_debug = 0x100;
 EXPORT_SYMBOL(__drm_debug);
```

## 6. .. よくある質問 {#6-frequently-asked-questions}

### 6.1 帯域幅の計算方法 {#61-bandwidth-calculation-method}

eDPの各レーンが指定された表示モードの下でサポートする必要がある場合の帯域幅を計算します。次の式を使用します。

```text
bandwidth_per_lane = pixel_clk * bit_per_pixel * 1.25 / lane_count
```

ここでは、bit_per_pixel はピクセルごとのビット数を表し、1.25 は、eDP プロトコルによって規定される Lanes のデータエンコーディング効率であり、lane_count は利用可能なレーンの数です。計算された結果、bandwith_per_lane は、レーンごとに必要な最小帯域幅です。現在のレーン率が必要な最小帯域幅よりも低い場合、対応するピクセル ラック表示モードは eDP ドライバーによってフィルタリングされます。

例えば、2レーンの画面では、2K@60Hzの解像度と297MHzのピクセル・クラックは、RGB888フォーマットを使用するには、レーンごとの最小帯域幅が必要です。

```text
bandwidth_per_lane = 297 * 24 * 1.25 / 2 = 4.46 Gbps/lane
```

機能機能機能の導入を参考に、RK3399/RK3588/RK3576プラットフォームがこの画面をサポートできるかどうかを判断し、RK3288/RK3568はサポートしていない。

### 6.2 DCLK 精度の問題 {#62-dclk-accuracy-issues}

U-Boot ステージでは、次のログを調べて、期待と実際の DCLK の間に矛盾があるかどうかを確認します(例えば RK3588S EVB1 を使用して)。

```text
edp@fdec0000: detailed mode clock 200000 kHz, flags[a] //expected dclk rate
   H: 1536 1548 1564 1612
   V: 2048 2056 2060 2068

bus_format: 100e
VOP update mode to: 1536x2048p60, type: eDP0 for VP2
VP2 set crtc_clock to 200000KHz         //actual dclk rate
```

カーネル段階では、コマンド cat /sys/kernel/debug/dri/0/summary を実行して確認が行われます。

```text
console:/ # cat /sys/kernel/debug/dri/0/summary
Video Port1: DISABLED
Video Port2: ACTIVE

   Connector:eDP-1 Encoder: TMDS-463
      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Full]
   Display mode: 1536x2048p60
      dclk[200000 kHz] real_dclk[200000 kHz] aclk[500000 kHz] type[48] flag[a]
//dclk[expected] real_dclk[actual]
      H: 1536 1548 1564 1612
      V: 2048 2056 2060 2068
      Fixed H: 1536 1548 1564 1612
      Fixed V: 2048 2056 2060 2068
   Cluster2-win0: ACTIVE
      win_id: 4
      format: AB24 little-endian (0x34324241)_AFBC-16x16 pixel_blend_mode[0]

glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.709] color-range[Full]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 0
      src: pos[0, 0] rect[1536 x 2048]
      dst: pos[0, 0] rect[1536 x 2048]
      buf[0]: addr: 0x00000000f16bb000 pitch: 6144 offset: 0
```

実際の DCLK と期待値との間に差異がある場合は、まず実際に割り当てられた DCLK がパネルのデータシートに従って要件を満たしているかどうかを確認します。データシートの要件を満たしており、正常に表示され、フレーム レートが期待どおりであれば、矛盾は無視できます。

eDPパネルは、通常、ピクセルクロックの特定の「許容」を持ち、特定のエラー範囲内でフレームレートを維持することができます。

各チッププラットフォームのPLLは制限されており、すべてのモジュールのDCLKの正確な割り当てを保証することはできません。 原則として、 "nearest周波数分割"は、ドキュメントRockchip_Developer_Guide_Clock_CNを参照してください。

パネルがピクセル時計精度に非常に敏感で、実際のDCLKと予想値の間の矛盾により異常が発生したことを表示するスクリーンメーカーで確認された場合は、対応するVOP / VP DCLKをディスプレイ・エクスクルーシブ PLLに構成するために、ドキュメントRockchip_Developer_Guide_DRM_Display_Driver_CNのセクションVOPプラットフォームDCLK Clockを参照してください。

### 6.3 AUX エラーの分析と解決 {#63-aux-error-analysis-and-resolution}

```text
/* DEMO1 */
[  11.591242] Rockchip-dp fe0c0000.edp: AUX CH error occurred: 0x2 (1)
[  11.592663] Rockchip-dp fe0c0000.edp: AUX CH error occurred: 0x2 (1)

[  11.594057] Rockchip-dp fe0c0000.edp: AUX CH error occurred: 0x2 (1)
/* DEMO2 */
console:/ # dmesg | grep edp
[ 3.236549] Rockchip-dp fdec0000.edp: failed to read max link rate
[ 3.260422] Rockchip-dp fdec0000.edp: failed to read max link rate
[ 3.284163] Rockchip-dp fdec0000.edp: failed to read max link rate
```

次の点を確認してください。

#### 6.3.1 PHY 構成の確認 {#631-check-phy-configuration}

PHY DTS の設定を参照し、eDP0/eDP1 に対応した PHY ノードが正しく有効になっていることを確認します。

#### 6.3.2 パネル構成の確認 {#632-check-panel-configuration}

「パネル DTS 構成」を参照して、パネル DTS のすべての構成がデータシートの要件に準拠していることを確認してください。

また、電源構成がパネルの要件(特定の要件はパネルデータシートを参照)を満たしているかを、ドキュメントRockchip_Developer_Guide_Linux_IO_DOMAIN_CNで詳しく確認します。

特別な例外的な場合にリセット救済策を可能にするために、パネル電源はメイン コントローラによって制御されることが推奨されることに注意することが重要です。

#### 6.3.3 HPD ステータスと電源投入シーケンスの確認 {#633-confirm-hpd-status-and-power-on-sequence}

HPD の設定方法を確認し (HPD 設定を参照)、Force HPD、Function Pin HPD、および GPIO HPD から 1 つを選択します。

HPDを強制する

Force HPD モードでは、シンク エンドの準備完了ステータスをソース エンドに通知する HPD 信号がないため、電源投入シーケンスがデータシートの要件を満たさない状況が発生する可能性があります。

タイミング設定については、「パネル DTS 設定」セクションを参照して、オシロスコープを使用して、enable-lay-ms/reset-lay-ms/prepare-lay-ms/unprepare-lay-ms/disable-delay-ms の設定を確認する必要があります。

![ソース技術図(EN、41)](/docs/rockchip-edp/assets/en-p41-1.webp)

データシートに従ってすべてのタイミング要件が満たされているが、まだ AUX エラーが存在する場合は、T3 (図に示すように、必要な ≤ 200 を超えている場合でも)、つまり準備遅延ミリ秒を適切に延長して、ソースが AUX 通信を開始する前にシンク側の準備が整っていることを確認できます。以下に例を示します。

```text
&panel {
   prepare-delay-ms = <500>;
}
```

GPIO HPD

GPIO HPD モードでは、前述の電源投入シーケンスのチェックに加えて、指定された HPD PIN が他のモジュールによって占有されているかどうかを確認する必要もあります。コマンド cat /d/gpio を使用して確認できます。

```text
console:/ # cat /d/gpio
gpiochip1: GPIOs 32-63, parent: platform/ff730000.gpio1, gpio1:
 gpio-33 (            |?              ) out lo

 gpio-34 (            |int-n          ) in hi
 gpio-45 (            |enable         ) out lo
 gpio-46 (            |vsel           ) out lo
 gpio-49 (            |vsel           ) out lo
 gpio-50 (            |vbus-5v        ) out lo
 gpio-55 (            |reset          ) out lo
... ...
gpiochip5: GPIOs 511-511, parent: platform/rk805-pinctrl, rk817-gpio, can sleep:
```

さらに、GPIO HPD は、ピン プルダウン構成を通じて HPD 信号の安定した認識を保証することもできます。「HPD 構成」を参照してください。

#### 6.3.4 AUX ハードウェア設計のチェック {#634-check-aux-hardware-design}

AUX 差動線のプラス極とマイナス極が逆になっていないか確認してください。ハードウェア設計の見落としにより逆になった場合は、次の変更を参照してください。

U ブート:

```text
diff --git a/drivers/video/drm/analogix_dp_reg.c b/drivers/video/drm/analogix_dp_reg.c
index 292a5076705..373189e9157 100644

--- a/drivers/video/drm/analogix_dp_reg.c
+++ b/drivers/video/drm/analogix_dp_reg.c
@@ -1241,7 +1241,7 @@ ssize_t analogix_dp_aux_transfer(struct drm_dp_aux *aux, struct
drm_dp_aux_msg *
      }

      /* Enable AUX CH operation */
-     reg = AUX_EN;
+     reg = AUX_EN | 0x4;

      /* Zero-sized messages specify address-only transactions. */
      if (msg->size < 1)
```

カーネル:

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
index 810b5a2f6041..2dbde10033c5 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
@@ -1202,7 +1202,7 @@ ssize_t analogix_dp_transfer(struct analogix_dp_device *dp,
      }

      /* Enable AUX CH operation */
-     reg = AUX_EN;
+     reg = AUX_EN | 0x4;

      /* Zero-sized messages specify address-only transactions. */
      if (msg->size < 1)
```

eDP v1.2 と AUXリンクハードウェア設計のバージョン上にあるバージョンでは、AUX の差分線上のプルアップおよびプルダウン抵抗器は削除する必要があります。 AUX エラー例外がまだある場合は、AUX 信号ラインのシリーズの容量を減らすことができます。

### 6.4 リンクトレーニングのエラー分析と解決策 {#64-error-analysis-and-solutions-for-link-training}

eDPリンクトレーニングエラーは以下の通りです。

```text
# Link Training CR(Clock Recovery) phase failure
[ 1410.198900][ T318] rockchip-dp fdec0000.edp: CR Max reached (0,3,0)

[ 1410.202213][ T318] rockchip-dp fdec0000.edp: LT CR failed!
[ 1410.202227][ T318] rockchip-dp fdec0000.edp: eDP link training failed (-5)
[ 1410.202238][ T318] rockchip-dp fdec0000.edp: unable to do link train, ret=-5

# Link Training EQ(Channel Equalization) phase failure
[ 6673.100385][ T318] rockchip-dp fdec0000.edp: EQ Max loop
[ 6673.101511][ T318] rockchip-dp fdec0000.edp: LT EQ failed!
[ 6673.101515][ T318] rockchip-dp fdec0000.edp: eDP link training failed (-5)
[ 6673.101517][ T318] rockchip-dp fdec0000.edp: unable to do link train, ret=-5
[ 6673.101522][ T318] [drm:analogix_dp_bridge_atomic_enable] ERROR dp commit error, ret = -5
[ 6673.101533][ T318] rockchip-dp fdec0000.edp: failed to set bridge, retry: 0
```

eDPリンクトレーニングの主なループコードは、異なるバージョンのバリエーションが異なるため、ほぼ同じです。

```text
while (!retval && !training_finished) {
   switch (dp->link_train.lt_state) {

      case START:
         retval = analogix_dp_link_start(dp);
         if (retval)
           dev_err(dp->dev, "LT link start failed!\n");
         break;
      case CLOCK_RECOVERY:
         retval = analogix_dp_process_clock_recovery(dp);
         if (retval)
           dev_err(dp->dev, "LT CR failed!\n");
         break;
      case EQUALIZER_TRAINING:
         retval = analogix_dp_process_equalizer_training(dp);

         if (retval)
           dev_err(dp->dev, "LT EQ failed!\n");
         break;
      case FINISHED:
         training_finished = 1;
         break;
      case FAILED:
         return -EREMOTEIO;
   }
}
```

eDPリンクトレーニングは、START、CLOCK_RECOVERY、EQUALIZER_TRAININGの3つのステージに分けることができます。

START: トレーニング開始パラメータの初期化。

CLOCK_RECOVERY:リンク時計の回復。

EQUALIZER_TRAINING: 同等化をリンクして下さい。

リンク トレーニングが失敗したフェーズはログから判断できます。

#### 6.4.1 パネルプロトコルのサポートの確認 {#641-confirm-panel-protocol-support}

eDP パネルデータシートに示されているプロトコルバージョンで、機能機能セクションに記載されているRKプラットフォーム上のeDPインターフェイスのプロトコルサポートを比較します。 eDPインターフェイスがサポートされているプロトコルバージョンは、パネルのプロトコルバージョンよりも大きく、または等しくなければなりません。

#### 6.4.2 メインリンクのハードウェア設計の確認 {#642-checking-main-link-hardware-design}

メイン リンクの各レーンがソース エンドとシンク エンドの両方で 1 対 1 対応していることを確認します。ハードウェア設計に誤りがある場合は、以下の調整を参考にレーンの対応を修正してください。

```text
&edp0 {
   data-lanes = <3 2 1 0>;

};
```

メインリンクハードウェア設計は仕様に準じていることを確認します。 RKプラットフォームの公式ハードウェア設計ガイドを参照してください。例えば、RK3576用の「RockchipRK3576ハードウェア設計ガイド」を参照してください。

#### 6.4.3 ハードウェア上のスクリーンケーブルとインターフェースの適合性の確認 {#643-checking-the-screen-cable-and-interface-on-hardware-for-compliance}

スクリーンのケーブルとインターフェイスの仕様と規格は、スクリーンのメーカーに確認する必要があります。一般的な要件は次のとおりです。

スクリーンケーブルの長さは30cmを超えてはなりません

スクリーン ケーブルにはハードウェア上のシールド設計が必要です

スクリーンケーブルとインターフェース間の接続は正しく安定している必要があります。

#### 6.4.4 HPD ステータスと電源投入シーケンスの確認 {#644-confirming-hpd-status-and-power-up-sequence}

「HPD ステータスと電源投入シーケンスの確認」で前述したとおりです。

#### 6.4.5 プリエンファシスおよび電圧スイング構成の変更 {#645-modify-pre-emphasis-and-voltage-swing-configuration}

PE(プリエンファシック、プレエンファシス)とVS(電圧スイング、電圧スイング)構成は、eDP信号の品質に影響を及ぼす重要な要因です。 それらの構成の組み合わせは次のとおりです。

| 電圧スイングレベル | プレエンファシスレベル 0 Vdiff_pre_pp | プレエンファシスレベル1 Vdiff_pre_pp | プレエンファシスレベル2 Vdiff_pre_pp | プレエンファシスレベル3 Vdiff_pre_pp |
| --- | --- | --- | --- | --- |
| 0 | 必須 | 必須 | 必須 | オプション |
| 1 | 必須 | 必須 | 必須 | 許可されていません |
| 2 | 必須 | 必須 | 許可されていません | 許可されていません |
| 3 | オプション | 許可されていません | 許可されていません | 許可されていません |

6.4.5.1 初期設定の変更

eDPプロトコルは、PE Level 0/VS Level 0 として初期設定を指定します。次の PE/VS 初期設定を変更することで、異なる組み合わせを試みることができます。

```text
# define DP_TRAIN_MAX_SWING_REACHED (1 << 2)
# define DP_TRAIN_VOLTAGE_SWING_LEVEL_0 (0 << 0)
# define DP_TRAIN_VOLTAGE_SWING_LEVEL_1 (1 << 0)

# define DP_TRAIN_VOLTAGE_SWING_LEVEL_2 (2 << 0)
# define DP_TRAIN_VOLTAGE_SWING_LEVEL_3 (3 << 0)

# define DP_TRAIN_PRE_EMPHASIS_MASK (3 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_0 (0 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_1 (1 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_2 (2 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_3 (3 << 3)
```

Uboot 参照を次のように変更します。

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..0afb116104f 100644
--- a/drivers/video/drm/analogix_dp.c

+++ b/drivers/video/drm/analogix_dp.c
@@ -240,8 +240,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
      /* Set TX voltage-swing and pre-emphasis to minimum */
      for (lane = 0; lane < lane_count; lane++)
           dp->link_train.training_lane[lane] =
-                      DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
-                      DP_TRAIN_PRE_EMPH_LEVEL_0;
+                      DP_TRAIN_VOLTAGE_SWING_LEVEL_2 |
+                      DP_TRAIN_PRE_EMPH_LEVEL_1;
      analogix_dp_set_lane_link_training(dp);

      /* Set training pattern 1 */

@@ -254,8 +254,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
           return retval;

      for (lane = 0; lane < lane_count; lane++)
-          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_0 |
-                   DP_TRAIN_VOLTAGE_SWING_LEVEL_0;
+          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_1 |
+                   DP_TRAIN_VOLTAGE_SWING_LEVEL_2;

      retval = drm_dp_dpcd_write(&dp->aux, DP_TRAINING_LANE0_SET, buf,
                         lane_count);
```

カーネル参照の変更は次のようになります。

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c

index 4015073bbb39..10407e67c95f 100644
--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -435,8 +435,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
      /* Set TX voltage-swing and pre-emphasis to minimum */
      for (lane = 0; lane < lane_count; lane++)
           dp->link_train.training_lane[lane] =
-                            DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
-                            DP_TRAIN_PRE_EMPH_LEVEL_0;
+                            DP_TRAIN_VOLTAGE_SWING_LEVEL_2 |
+                            DP_TRAIN_PRE_EMPH_LEVEL_1;
      analogix_dp_set_lane_link_training(dp);


      /* Set training pattern 1 */
@@ -450,8 +450,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
           return retval;

      for (lane = 0; lane < lane_count; lane++)
-          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_0 |
-                   DP_TRAIN_VOLTAGE_SWING_LEVEL_0;
+          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_2 |
+                   DP_TRAIN_VOLTAGE_SWING_LEVEL_1;


      retval = drm_dp_dpcd_write(&dp->aux, DP_TRAINING_LANE0_SET, buf,
                         lane_count);
```

6.4.5.2 印刷用の設定を追加する

初期リンクトレーニングがVoltage_swingとプリエンファシスパラメータを設定した後に失敗した場合、リンクトレーニングの次のラウンドは、パネルで推奨されるパラメータに基づいていることに注意してください。 事前エンファシスおよび電圧スイングパラメータの後に続く設定を決定するために印刷を追加するには、次のことを参照してください。 Uboot参照は次のとおりです。

```text
diff --git a/drivers/video/drm/analogix_dp_reg.c b/drivers/video/drm/analogix_dp_reg.c
index d2cb10cc0e..c96495f5e9 100644
--- a/drivers/video/drm/analogix_dp_reg.c

+++ b/drivers/video/drm/analogix_dp_reg.c
@@ -1002,6 +1002,7 @@ void analogix_dp_set_lane_link_training(struct analogix_dp_device *dp)
               DP_TRAIN_PRE_EMPHASIS_SHIFT;
           phy_cfg.dp.voltage[lane] = vs;
           phy_cfg.dp.pre[lane] = pe;
+          printf("[Link Training] vs = %d pe = %d\n", vs, pe);
      }

      phy_cfg.dp.lanes = dp->link_train.lane_count;
```

カーネルリファレンスは次のとおりです。

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
index 42d1cbe28b40..ea5657770cfb 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
@@ -733,10 +733,14 @@ void analogix_dp_set_lane_link_training(struct analogix_dp_device *dp)
      u8 lane;
      int ret;

-     for (lane = 0; lane < dp->link_train.lane_count; lane++)
+     for (lane = 0; lane < dp->link_train.lane_count; lane++) {
           analogix_dp_write(dp,
                         ANALOGIX_DP_LN0_LINK_TRAINING_CTL + 4 * lane,
                         dp->link_train.training_lane[lane]);
+          printk("[Link Training] vs = %d pe = %d\n",

+                       (dp->link_train.training_lane[lane] &
DP_TRAIN_VOLTAGE_SWING_MASK) >> DP_TRAIN_VOLTAGE_SWING_SHIFT,
+                       (dp->link_train.training_lane[lane] &
DP_TRAIN_PRE_EMPHASIS_MASK) >> DP_TRAIN_PRE_EMPHASIS_SHIFT);
+     }
if (dp->phy) {
     union phy_configure_opts phy_cfg;
```

#### 6.4.6 速度を落とそうとする {#646-attempting-to-reduce-speed}

帯域幅の計算方法の詳細については、前項の「帯域幅の計算方法」を参照してください。

帯域幅が十分な場合は、次のように DTS 設定を参照してリンク レートの削減を試みることができます。

```text
&edp {
   force-hpd;

   status = "okay";
   ports {
      port@1 {
         reg = <1>;
         edp_out: endpoint {
           link-frequencies = <2700000000>;
           remote-endpoint = <&panel_in>;
         };
      };
   };
};
```

または、ドライバでリンク レートを強制的に指定すると、リンク レート マクロ定義は次のようになります。

```text
# define DP_LINK_BW_1_62  0x06
# define DP_LINK_BW_2_7 0x0a
# define DP_LINK_BW_5_4 0x14

# define DP_LINK_BW_8_1 0x1e
```

U-Boot 参照の変更:

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..35daf949017 100644

--- a/drivers/video/drm/analogix_dp.c
+++ b/drivers/video/drm/analogix_dp.c
@@ -665,6 +665,7 @@ static int analogix_dp_get_max_rx_bandwidth(struct analogix_dp_device
*dp,

           *bandwidth = data;
      }
+     *bandwidth = DP_LINK_BW_1_62;

      return 0;
 }
```

カーネル参照の変更:

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
index 4015073bbb39..f70898e0319e 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -851,6 +851,7 @@ static int analogix_dp_get_max_rx_bandwidth(struct analogix_dp_device
*dp,

           *bandwidth = data;
      }
+     *bandwidth = DP_LINK_BW_1_62;

      return 0;
 }
```

#### 6.4.7 CR/EQ フェーズ中の再試行回数を増やす {#647-increase-the-retry-count-during-the-creq-phase}

eDPプロトコルでは、CR/EQフェーズのレトリーの最大数が5ですが、リンクトレーニングの成功を確保するために、特定のディスプレイがよりレトリーを必要とする場合があります。

U-Boot 参照の変更は次のとおりです。

```text
diff --git a/drivers/video/drm/analogix_dp.h b/drivers/video/drm/analogix_dp.h
index c6cb113190e..f9312f7391d 100644
--- a/drivers/video/drm/analogix_dp.h

+++ b/drivers/video/drm/analogix_dp.h
@@ -460,9 +460,9 @@
 /* ANALOGIX_DP_LINK_POLICY */
 #define ALTERNATE_SR_ENABLE       (0x1 << 7)

-#define DP_TIMEOUT_LOOP_COUNT 100
-#define MAX_CR_LOOP 5
-#define MAX_EQ_LOOP 5
+#define DP_TIMEOUT_LOOP_COUNT 200
+#define MAX_CR_LOOP 10
+#define MAX_EQ_LOOP 10

 /* I2C EDID Chip ID, Slave Address */

 #define I2C_EDID_DEVICE_ADDR      0x50
```

カーネル参照の変更は次のとおりです。

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
index 879a56eab2b7..8d493a0f76d1 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
@@ -13,9 +13,9 @@
 #include <drm/drm_crtc.h>
 #include <drm/drm_bridge.h>
-#define DP_TIMEOUT_LOOP_COUNT 100
-#define MAX_CR_LOOP 5

-#define MAX_EQ_LOOP 5
+#define DP_TIMEOUT_LOOP_COUNT 200
+#define MAX_CR_LOOP 10
+#define MAX_EQ_LOOP 10
 #define MAX_PLL_LOCK_LOOP 5

 /* Training takes 22ms if AUX channel comm fails. Use this as retry interval */
```

#### 6.4.8 リセットパネル操作の追加 {#648-adding-reset-panel-operations}

U-Boot 参照の変更は次のとおりです。

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..91ff3fa2ae6 100644
--- a/drivers/video/drm/analogix_dp.c

+++ b/drivers/video/drm/analogix_dp.c
@@ -715,6 +715,12 @@ static int analogix_dp_init_training(struct analogix_dp_device *dp,
      /* All DP analog module power up */
      analogix_dp_set_analog_power_down(dp, POWER_ALL, 0);

+     if (dp->connector.panel->funcs->unprepare)
+          dp->connector.panel->funcs->unprepare(dp->connector.panel);
+
+     if (dp->connector.panel->funcs->prepare)
+          dp->connector.panel->funcs->prepare(dp->connector.panel);
+
      return 0;

 }
```

カーネル参照の変更は次のとおりです。

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
index 4015073bbb39..4dfc04a6ccae 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -910,6 +910,11 @@ static int analogix_dp_full_link_train(struct analogix_dp_device *dp,
      /* All DP analog module power up */
      analogix_dp_set_analog_power_down(dp, POWER_ALL, 0);

+     if (dp->plat_data->panel) {
+          analogix_dp_panel_unprepare(dp);
+          analogix_dp_panel_prepare(dp);
+     }
+
      dp->link_train.lt_state = START;
/* Process here */
```

#### 6.4.9 強制出力を試みる {#649-attempting-forced-output}

上記のすべての方法でリンク トレーニングを正常に実行できない場合は、強制出力を試して問題を確認することもできます。

U-Boot 参照の変更は次のとおりです。

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..5cf45165698 100644

--- a/drivers/video/drm/analogix_dp.c
+++ b/drivers/video/drm/analogix_dp.c
@@ -1035,6 +1035,7 @@ static int analogix_dp_connector_enable(struct rockchip_connector
*conn,
      u32 fmt_id;
      u32 val;
      int ret;
+     int i;

      drm_mode_copy(&video->mode, &conn_state->mode);

@@ -1097,8 +1098,11 @@ static int analogix_dp_connector_enable(struct rockchip_connector
*conn,

      ret = analogix_dp_set_link_train(dp, dp->video_info.max_lane_count,
                              dp->video_info.max_link_rate);
      if (ret) {
-          dev_err(dp->dev, "unable to do link train\n");
-          return ret;
+          dev_err(dp->dev, "unable to do link train, using default strength\n");
+          for (i = 0; i < dp->link_train.lane_count; i++) {
+                dp->link_train.training_lane[i] = DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
DP_TRAIN_PRE_EMPH_LEVEL_0;
+          }
+          analogix_dp_set_lane_link_training(dp);
      }


      ret = analogix_dp_enable_scramble(dp, 1);
```

カーネル参照の変更は次のとおりです。

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
index 4015073bbb39..b97cd40ef205 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -1341,6 +1341,7 @@ static int analogix_dp_commit(struct analogix_dp_device *dp)
 {
      struct video_info *video = &dp->video_info;
      int ret;
+     int i;
      ret = drm_dp_read_dpcd_caps(&dp->aux, dp->dpcd);
      if (ret < 0) {

@@ -1362,8 +1363,10 @@ static int analogix_dp_commit(struct analogix_dp_device *dp)

      ret = analogix_dp_train_link(dp);
      if (ret) {
-          dev_err(dp->dev, "unable to do link train, ret=%d\n", ret);
-          return ret;
+          dev_err(dp->dev, "unable to do link train, using default strength\n");
+          for (i = 0; i < dp->link_train.lane_count; i++)
+                dp->link_train.training_lane[i] = DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
DP_TRAIN_PRE_EMPH_LEVEL_0;
+          analogix_dp_set_lane_link_training(dp);
      }


      ret = analogix_dp_enable_scramble(dp, 1);
```

注:上記強制出力方法は、eDPプロトコル仕様に準拠していません。画面が点灯できる場合は、まだ危険が隠されることがあります。さらに解析のために、スクリーンメーカーに連絡することをお勧めします。

### 6.5 表示異常 (トレーニング成功) の分析と解決策 {#65-display-anomalies-training-successful-analysis-and-solutions}

リンク トレーニングが成功したにもかかわらず、画面が黒いままであるか、異常が表示される場合は、次の DEBUG 方法を順番に試してください。

#### 6.5.1 セルフテストモードを有効にする {#651-enable-self-test-mode}

詳細については、「パネルセルフテストモード」および「コントローラセルフテストモード」のセクションを参照してください。

#### 6.5.2 VOP ステータスが期待どおりかどうかを確認する {#652-confirm-if-the-vop-status-meets-expectations}

詳細については、上記の「VOP ステータスの確認」セクションを参照してください。

#### 6.5.3 クロック構成が期待を満たしているかどうかを確認する {#653-verify-if-the-clock-configuration-meets-expectations}

前のセクション「クロック構成の表示」を参照してください。

### 6.6 信号品質を最適化する方法 {#66-how-to-optimize-signal-quality}

#### 6.6.1 PE/VS レベル構成の最適化 {#661-optimizing-pevs-level-configuration}

詳細については、「PE/VS 構成の変更」セクションを参照してください。

#### 6.6.2 SSC 機能の有効化 {#662-enabling-ssc-feature}

SSC (スペクトラム拡散クロッキング) は、電磁干渉 (EMI) を低減し、電源ノイズの影響を軽減することで、信号の整合性を最適化します。

シンクエンドが SSC 機能をサポートする場合、RK プラットフォームはデフォルトでこの機能を有効にします。 SSC 機能の検出機能は次のとおりで、プリントを追加してサポートされているかどうかを確認できます。

```text
bool analogix_dp_ssc_supported(struct analogix_dp_device *dp)
{
   /* Check if SSC is supported by both sides */

   return dp->plat_data->ssc && dp->link_train.ssc;
}
```

SSC 機能を強制的に有効にする必要がある場合は、上記の関数が True を返すようにしてください。 Uboot とカーネルの両方を同時に変更する必要があります。

{% endraw %}
