---
title: 'CameraHAL3 でRockchip HDMI: RK628D ブリッジング、構成、デバッグ'
description: 続いて、RK628DドライバとCameraHAL3フローはDTS、XML、EDID、APK統合とログ、ArmSoMの適応を評価するための完全なソース例で実行します。
translation_key: 069-rockchip-hdmi-in-camerahal3
slug: 069-rockchip-hdmi-in-camerahal3
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- HDMI入力
- カメラHAL3
- アンドロイド
- Linux
keywords: ArmSoMRockchipHDMI RK628DカメラHAL3
excerpt: 続いて、RK628DドライバとCameraHAL3フローはDTS、XML、EDID、APK統合とログ、ArmSoMの適応を評価するための完全なソース例で実行します。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# CameraHAL3 でRockchip HDMI: RK628D ブリッジング、構成、デバッグ

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェアでテストされたチュートリアルではありません。例、ログ、レイテンシーの数値、およびサポートに関する主張は、元の文書に属します。これらを ArmSoM に適応させる前に、正確な SoC、ボード HDMI 入力ルーティング、ブリッジ チップ/配線、クロックと電源、SDK/BSP、カーネル、Android HAL を確認してください。すべてのボードのサポートを推測してはなりません。中国語の PDF のみが提供されました。英語とロシア語はその技術本文を完全に翻訳しており、3 つの記事すべてに中国語のオリジナルの図が使用されています。画像内のテキストは英語として表現されていません。コードとソース言語のコメントは保存されます。フラッシュ、登録、許可、または SELinux コマンドは実行されませんでした。

ソース技術バージョン: V1.1.0. 元の使用 RK628D と Android 9.0 例とホットプラグと適応 4KP30、1080P60、720P60、576P50 および 480P60 解像度. テーブルは、ソーススコープを記録します, すべての組み合わせの検証ではありません.

| チッププラットフォーム | カーネル | アンドロイド |
| --- | --- | --- |
| RK3288 / RK3326 / RK3368 / RK3399 / RK3566 / RK3568 | Linux 4.4 / 4.19 | 9.0 / 10.0 / 11.0 |

[編集メモ](/docs/rockchip-hdmi-in-camerahal3/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . ドライバーコードのHDMI {#1-hdmi-in-driver-code}

### 1.1 RK628D と HDMI を実装 {#11-implementing-hdmi-in-with-rk628d}

![RK APとRK628Dブロック図 — 中国PDF p. 日 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p4-1.webp)

RK APとRK628Dブロック図 — 中国PDF p. 日 時

RK628Dは、MFDドライバと個々のインタフェースモジュール用のドライバを持つMFDデバイスです。 RK628D HDMI RXからMIPI CSI TXがHDMI INに使用されます: RK628Dはカメラのようなデバイスとして扱われ、V4L2フレームワークで実装されたドライバ。 これは、ディスプレイDRMフレームワークとは異なり、COMBRXPHYおよびCOMBTHYドライバのみが再使用されます。 HDMI RX、RemotestoCSI PIL2フレームワーク内でMIL2のCRSが組み込まれているドライバは、V4L2内で実行されています。

関連するドライバー コード:

```text
drivers/mfd/rk628.c


drivers/gpu/drm/rockchip/rk628/rk628_combrxphy.c

drivers/gpu/drm/rockchip/rk628/rk628_combtxphy.c

drivers/media/i2c/rk628_csi.c
```

カーネル構成:

```text
CONFIG_MFD_RK628=y

CONFIG_VIDEO_RK628_CSI=y


CONFIG_DRM_ROCKCHIP_RK628=y
```

### 1.2 他のブリッジチップを使用した HDMI IN の実装 {#12-implementing-hdmi-in-with-other-bridge-chips}

その他のブリッジチップはMFDドライバを使用していません。V4L2フレームワークで直接I2Cデバイスドライバを実装しています。例としては、TC358743、TC358749、LT6911UXCなどがあります。

関連するドライバー コード:

```text
drivers/media/i2c/tc35874x.c


drivers/media/i2c/lt6911uxc.c
```

カーネル構成:

```text
CONFIG_VIDEO_TC35874X=y

CONFIG_VIDEO_LT6911UXC=y
```

## 2. . HDMIビデオフレームワーク {#2-hdmi-in-video-framework}

HDMI INビデオ実装では、RK628DをMIPI SoCカメラデバイスとして提示します。 ビデオデータは、カメラフレームワークを介して受信され、APKによって表示されます。 入出力処理と自動適応のHDMIは、アプリケーション要件でHDMIを満たすために追加されます。

### 2.1 HDMI IN APK ワークフロー {#21-hdmi-in-apk-workflow}

![APKワークフロー — 中国語PDF p. 6 の 6](/assets/localized/figures/en/6a092b74c452a0cdfb23.webp)

APKワークフロー — 中国語PDF p. 6 の 6

### 2.2 RK628Dのドライバーの建築 {#22-rk628d-driver-architecture}

RK628Dドライバは、初期化、ホットプラグ割込み処理、および解像度変更割込み処理の3つの主要な領域を持っています。 以下のフローチャートを参照してください。

![ドライバーホットプラグの流れ — 中国PDF p. 日 時 分](/assets/localized/figures/en/0ea578f6468dce01bbf2.webp)

ドライバーホットプラグの流れ — 中国PDF p. 日 時 分

![ドライバーの初期化フロー — 中国PDF p. 日 時 分](/assets/localized/figures/en/0602354d8379f3a0b009.webp)

ドライバーの初期化フロー — 中国PDF p. 日 時 分

![解像度変更の流れ — 中国PDF p. 日 時 分](/assets/localized/figures/en/0861302c784db5e2cd69.webp)

解像度変更の流れ — 中国PDF p. 日 時 分

## 3. . 設定 {#3-configuration}

HDMI IN では、SDK を指定されたバージョン以上にアップグレードし、実際のハードウェア接続に一致するようにボード構成を調整する必要があります。

### 3.1 SDK コードの要件 {#31-sdk-code-requirements}

注: コミット ID は異なる場合があります。

カーネル/コードには次のコミットが含まれている必要があります。

```text
git log drivers/gpu/drm/rockchip/rk628/
```

![RK628 DRM コミット履歴 - 中国 PDF p. 日 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p10-1.webp)

RK628 DRM コミット履歴 - 中国 PDF p. 日 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
wendingxian@ubuntu:~/rk3288_9.0_int/kernel$ git log drivers/gpu/drm/rockchip/rk628/
commit 2420e34afd4dbd0045e13222165b159bb62df151
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Wed Apr 21 10:19:19 2021 +0800

    drm: rockchip: rk628: the combrxphy cable mode wait for clk to stabilize

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I7502b8f71f4fcc376a925045adbe6148ebdc2d3f

commit 403cf034772cd268eb6554f577d98462c007a90f
Author: Shunqing Chen <csq@rock-chips.com>
Date:   Wed Apr 7 09:10:10 2021 +0800

    drm: rockchip: rk628: post_process: recalculate dst clock

    Signed-off-by: Shunqing Chen <csq@rock-chips.com>
    Change-Id: I93388ba499f0d74c5f5c549decc83f3225ae1b82

commit 71d16a0f377366d398af6b4f2ea7f53b4fbaf91b
Author: Guochun Huang <hero.huang@rock-chips.com>
Date:   Thu Jan 7 16:15:30 2021 +0800

    drm/rockchip/rk628: fix no_connector found when find_connector_by_bridge

    Change-Id: Id530565a1165957ffc1cb4604fe9a14fe7537ed5
    Signed-off-by: Guochun Huang <hero.huang@rock-chips.com>

commit 744285a44b5bdf864cad77dd18450c8ec0a1129e
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Mon Dec 14 15:25:19 2020 +0800

    drm: rockchip: rk628: add rk628 combrx-phy support for HDMIRX cable mode

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I4c02fb6add7cce5fef8a52853c35f113b53040ff
```

```text
git log drivers/media/i2c/rk628_csi.c
```

![RK628 CSIドライバは、中国PDF p. 11 をコミットします。](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p11-1.webp)

RK628 CSIドライバは、中国PDF p. 11 をコミットします。

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
wendingxian@ubuntu:~/rk3288_9.0_int/kernel$ git log drivers/media/i2c/rk628_csi.c
commit 57edf24f52778f6eafad004bc70bd1f71525a28c (HEAD -> develop-4.4)
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Wed Apr 28 16:25:13 2021 +0800

    media: i2c: rk628csi: upgrade the driver version to v0.0.3

    Modify RK628_CSI_PIXEL_RATE_LOW to 400M.

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I024a0c24f7e61e9314e9e6f24c78f24ec403e4e4

commit ed3d2ca11c2e0635b423d24977cdab6894e90400
Author: Shunhua Lan <lsh@rock-chips.com>
Date:   Sun Apr 25 18:48:28 2021 +0800

    media: i2c: rk628csi: fix mask for clkrate and fs audio align to 100

    Signed-off-by: Shunhua Lan <lsh@rock-chips.com>
    Change-Id: I15b290319463f1b41e6908e54caa99ef9c6db4f4

commit 2ac8d31dbbcfa7cd0b43d20834cd31341c6da7be
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Wed Apr 21 15:14:20 2021 +0800

    media: i2c: rk628csi: upgrade the driver version to v0.0.2

    1.The hpd effective level can be configured to be inverted, when the hpd
    output circuit is reversed.
```

hardware/rockchip/camera/ コードには、次のコミットが含まれている必要があります。

![CameraHAL 設定コミット — 中国語PDF p. 日 時 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p11-2.webp)

CameraHAL 設定コミット — 中国語PDF p. 日 時 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
commit 4bd9632ed59261e8fc43057b7545cedcde2d927a
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:16:59 2021 +0800

    Add rk628 configuration for each platform

    include:
    camera3_profiles_rk3288.xml
    camera3_profiles_rk3326.xml
    camera3_profiles_rk3368.xml
    camera3_profiles_rk3399.xml
    camera3_profiles_rk3399pro.xml
    camera3_profiles_rk356x.xml

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I8d13feca46739df37f7f01e3a02014106ee8e48c
```

device/rockchip/common/ コードには、次のコミットが含まれている必要があります。

![デバイス権限のコミット — 中国 PDF p. 日 時 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p11-3.webp)

デバイス権限のコミット — 中国 PDF p. 日 時 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
commit 17112e1430b0f10a88b57c73ad19203e58f0eeff (HEAD -> mid_9.0, rk/rk
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:26:48 2021 +0800

    ueventd.rockchip.rc: modify the /dev/v4l-subdev* permission to 666

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: Id4848209fd983f7e525761f19c7f0420b9fee747
```

RKDocs/common/ コードには次のコミットが含まれている必要があります。

![RKDocs APKコミット — 中国語PDF p. 日 時 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p12-1.webp)

RKDocs APKコミット — 中国語PDF p. 日 時 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
commit b1a130c7759b7f8588931acc82d5d9b88b38af45 (HEAD -> rk
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Fri May 7 17:27:12 2021 +0800

    add hdmi-in apk based on camerahal3

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I0dc677d4e0f4bb39fc693bdea73a2eb8a4087935
```

### 3.2 ボード構成 {#32-board-configuration}

SDK には、RK3288 RK628D EVB 用の DTS 設定が含まれています。以下のファイルを参照してください。

```text
arch/arm/boot/dts/rk3288-evb-rk628-hdmi2csi-avb.dts
```

#### 3.2.1 機能モジュール {#321-functional-modules}

RK628D HDMI INはCOMBRXPHY、COMBTXPHYおよびCSIを要求します、従ってDTSでこれらのモジュールを個別に有効化して下さい。rk628.dtsiのデフォルトで他のunmentionedモジュールを残して下さい;それらは有効にする必要はありません。特に、rk628_post_process、rk628_hdmiおよびrk628_hdmirxはRK628Dの表示道に属し、このHDMIのセットアップのために有効にされなかったりしないで下さい。

```text
&rk628_combrxphy {
      status = "okay";
};


&rk628_combtxphy {
      status = "okay";
};

&rk628_csi {
      status = "okay";
...
```

#### 3.2.2 ハードウェア接続 {#322-hardware-connections}

RK628DはI2Cデバイスで、対応するI2Cバスの下に置く必要があります。 主な接続設定は次のとおりです。

```text
&i2c1 {
      clock-frequency = <400000>;
      status = "okay";


      rk628: rk628@50 {
           reg = <0x50>;
           interrupt-parent = <&gpio7>;
           interrupts = <15 IRQ_TYPE_LEVEL_HIGH>;
           enable-gpios = <&gpio5 RK_PC2 GPIO_ACTIVE_HIGH>;
           reset-gpios = <&gpio7 RK_PB6 GPIO_ACTIVE_LOW>;
           status = "okay";
      };
};
```

reg: I2Cアドレス。典型的な7ビットRK628Dアドレスは0x50です。複数のRK628Dデバイスを使用する場合、GPIOストラップは、以下に示すように、I2Cアドレスを変更することができます。

![I2C スレーブアドレス GPIO マッピング — 中国 PDF p. 日 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p13-1.webp)

I2C スレーブアドレス GPIO マッピング — 中国 PDF p. 日 時 分

I2C アドレスには 7 ビットがあります。上位 4 ビットはデバイス (4b'1010) を識別し、下位 3 ビットはデバイス アドレスを形成し、GPIO を通じてプログラムできます。一般的なスレーブ アドレスは 7'b1010000 です。画像テキストには表 5-1 が引用されていますが、そのキャプションには表 5-2 と記載されています。元のマッピングは保持されます。

| アドレスビット | パッド名 | GPIO設定 |
| --- | --- | --- |
| cfg_slvadr[2] | IO_GPIO0a1 | GPIO0A_OE[1]=1’b1 |
| cfg_slvadr[1] | IO_GPIO0a0 | GPIO0A_OE[0]=1’b1 |
| cfg_slvadr[0] | IO_GPIO3b3 | GPIO3B_OE[2]=1’b1 |

割込み親/割込み:GPIOはRK628D割込み信号に接続しました。

enable-gpios: RK628D の電源制御 GPIO; 電源が常に供給されると省略されるかもしれません。

リセット-gpios: RK628Dリセット制御GPIO.

RK628_CSIモジュールは、以下の通りハードウェア接続設定が必要です。

```text
&rk628_csi {
      status = "okay";
      /*

      * If the hpd output level is inverted on the circuit,
      * the following configuration needs to be enabled.
      */
      /* hpd-output-inverted; */
      plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
      power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
...
```

hpd-output-inverted: HPD 出力を反転します。回路が HPD 出力レベルを反転する場合は、このオプションを有効にします。

![HPD回路 — 中国PDF p. 日 時 時](/assets/localized/figures/en/72bbece5154f7ecef299.webp)

HPD回路 — 中国PDF p. 日 時 時

plugin-det-gpios: HDMI プラグ検出 GPIO。回路がレベルを反転するかどうかを確認し、アクティブ レベルを正しく設定します。

![インサート検出回路 — 中国PDF p. 日 時 時](/assets/localized/figures/en/dcba2c7185cb985127ba.webp)

インサート検出回路 — 中国PDF p. 日 時 時

power-gpios: Rockchip ホスト上の MIPI RX 電源ドメインの電源制御 GPIO。常時電源が供給されている場合は省略可能です。

#### 3.2.3 画像受信パイプラインのDTS構成 {#323-dts-configuration-of-the-image-reception-pipeline}

カメラのような装置としてRK628D、TC35874x、LT6911および同じような橋を扱うため。カメラ センサーのように、それらはV4L2ベースのドライバーを必要とします。 MIPI SoCセンサーと同じ方法でデータ パイプラインを構成します。

RK3288の例: rk628 + isp1パイプライン:

```text
&rk628_csi {
   status = "okay";
   /*

   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&mipi_phy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;

      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&hdmiin_out0>;
            data-lanes = <1 2 3 4>;
         };
      };


      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_rx_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&isp_mipi_in>;
         };
      };
   };

};

&rkisp1 {
   status = "okay";
   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_rx_out>;
      };
   };

};

&isp_mmu {
```

```text
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&mipi_phy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;

      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&hdmiin_out0>;
           data-lanes = <1 2 3 4>;
         };
      };


      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_rx_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp_mipi_in>;
         };
      };
   };

};

&rkisp1 {
   status = "okay";
   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_rx_out>;
      };
   };

};

&isp_mmu {
   status = "okay";
};
```

RK356x 例: rk628 + isp2 パイプライン:

```text
&rk628_csi {
   status = "okay";

   /*
   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&csi2_dphy_hw {
   status = "okay";
};

&csi2_dphy0 {

   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&hdmiin_out0>;

           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp0_in>;
         };
      };

   };
};

&rkisp {
   status = "okay";
};

&rkisp_mmu {
   status = "okay";
};

&rkisp_vir0 {

   status = "okay";

   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp0_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&csidphy0_out>;
      };
   };
};
```

RK356xの例: rk628 + カプセルパイプライン:

```text
&rk628_csi {
   status = "okay";

   /*
   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&csi2_dphy_hw {
   status = "okay";
};
&csi2_dphy0 {
   status = "okay";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&hdmiin_out0>;

            data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&mipi_csi2_input>;
            data-lanes = <1 2 3 4>;
         };

      };
   };
};

&mipi_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {

         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_csi2_input: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&csidphy0_out>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;

         #address-cells = <1>;
         #size-cells = <0>;
```

```text
&csi2_dphy0 {
   status = "okay";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&hdmiin_out0>;

           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&mipi_csi2_input>;
           data-lanes = <1 2 3 4>;
         };

      };
   };
};

&mipi_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {

         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_csi2_input: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&csidphy0_out>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;

         #address-cells = <1>;
         #size-cells = <0>;
         mipi_csi2_output: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&cif_mipi_in>;

           data-lanes = <1 2 3 4>;
         };
      };
   };
};

&rkcif {
   status = "okay";
};

&rkcif_mipi_lvds {
   status = "okay";


   port {
      cif_mipi_in: endpoint {
         remote-endpoint = <&mipi_csi2_output>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&rkcif_mmu {
   status = "okay";
};
```

### 3.3 camera3_profiles.xmlの設定 {#33-camera3_profilesxml-configuration}

camera3_profiles.xmlはSDKのプラットフォーム固有のファイルに対応しています。

```text
hardware/rockchip/camera/etc/camera/camera3_profiles_rk3xxx.xml
```

構成に関する主な考慮事項を以下に示します。詳細については、SoC センサーの構成手順を参照してください。

name: ドライバー名と一致する必要があり、大文字と小文字が区別されます。

moduleId: ドライバーの DTS で構成されているインデックスに一致しなければなりません。

![カメラプロファイルXML - 中国PDF p。 日 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p19-1.webp)

カメラプロファイルXML - 中国PDF p。 日 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
</Profiles>
<Profiles cameraId="0" name="rk628-csi" moduleId="m00">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
```

![DTSモジュールインデックス — 中国PDF p. 日 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p20-1.webp)

DTSモジュールインデックス — 中国PDF p. 日 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
&rk628_csi {
    status = "okay";
    /*
     * If the hpd output level is inverted on the circuit,
     * the following configuration needs to be enabled.
     */
    /* hpd-output-inverted; */
    plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
    power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
    rockchip,camera-module-index = <0>;
    rockchip,camera-module-facing = "back";
    rockchip,camera-module-name = "RK628-CSI";
    rockchip,camera-module-lens-name = "NC";
```

scaler.availableStreamConfigurations / scaler.availableMinFrameDurations / scaler.availableStallDurations: ドライバーと最小フレーム間隔でサポートされている解像度を正しく設定します。ドライバに新しい解像度を追加する場合は、ここで設定を追加します。

![XML解像度とフレームの持続時間 — 中国語PDF p. 日 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p20-2.webp)

XML解像度とフレームの持続時間 — 中国語PDF p. 日 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
<scaler.availableStreamConfigurations value="BLOB,3840x2160,OUTPUT,
    BLOB,1920x1080,OUTPUT,
    BLOB,1280x720,OUTPUT,
    BLOB,720x576,OUTPUT,
    BLOB,720x480,OUTPUT,
    YCbCr_420_888,3840x2160,OUTPUT,
    YCbCr_420_888,1920x1080,OUTPUT,
    YCbCr_420_888,1280x720,OUTPUT,
    YCbCr_420_888,720x576,OUTPUT,
    YCbCr_420_888,720x480,OUTPUT,
    IMPLEMENTATION_DEFINED,3840x2160,OUTPUT,
    IMPLEMENTATION_DEFINED,1920x1080,OUTPUT,
    IMPLEMENTATION_DEFINED,1280x720,OUTPUT,
    IMPLEMENTATION_DEFINED,720x576,OUTPUT,
    IMPLEMENTATION_DEFINED,720x480,OUTPUT" />
<scaler.availableMinFrameDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667,
    YCbCr_420_888,3840x2160,33333333,
    YCbCr_420_888,1920x1080,16666667,
    YCbCr_420_888,1280x720,16666667,
    YCbCr_420_888,720x576,20000000,
    YCbCr_420_888,720x480,16666667,
    IMPLEMENTATION_DEFINED,3840x2160,33333333,
    IMPLEMENTATION_DEFINED,1920x1080,16666667,
    IMPLEMENTATION_DEFINED,1280x720,16666667,
    IMPLEMENTATION_DEFINED,720x576,20000000,
    IMPLEMENTATION_DEFINED,720x480,16666667"/>
<scaler.availableStallDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667"/>
```

sensor.orientation: 画像の回転角度;サポートされている値は 0、90、180、および 270 です。

![センサーの向きXML — 中国PDF p. 日 時 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p21-1.webp)

センサーの向きXML — 中国PDF p. 日 時 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
<sensor.maxAnalogSensitivity value="2400"/>
<sensor.orientation value="0"/>
<sensor.profileHueSatMapDimensions value="0,0,0"/>
```

### 3.4 さまざまなプラットフォームの受信機能 {#34-reception-capabilities-of-different-platforms}

ISP/VICAP のパフォーマンスはプラットフォームによって異なるため、最大画像受信能力は異なります。次のソース表を参照してください。

| チッププラットフォーム | 受信機 | サポートされる最大解像度 |
| --- | --- | --- |
| RK3288/RK3326/RK3368 | ISP | 1920x1080P60 |
| RK3399 | ISP | 3840x2160P30 (ISP オーバークロックが必要) |
| RK3566/RK3568 | vicap/isp | 3840x2160P30 |

#### 3.4.1 RK3399でIPPのオーバークロックの設定 {#341-configuring-isp-overclocking-on-rk3399}

PLL_NPLLを650Mに構成します:

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi

@@ -148,7 +148,7 @@
                  <50000000>, <100000000>,
                  <75000000>, <75000000>,
                  <816000000>, <816000000>,
-                 <600000000>, <200000000>,
+                 <650000000>, <200000000>,
                  <800000000>, <150000000>,
                  <75000000>, <37500000>,
                  <300000000>, <100000000>,
```

最大のサポートするRK3399 ISP周波数を650Mに変更します。

```text
--- a/drivers/media/platform/rockchip/isp1/dev.c
+++ b/drivers/media/platform/rockchip/isp1/dev.c
@@ -757,7 +757,7 @@ static const unsigned int rk3368_isp_clk_rate[] = {


 /* isp clock adjustment table (MHz) */
 static const unsigned int rk3399_isp_clk_rate[] = {
-     300, 400, 600
+     300, 400, 650
 };

 static struct isp_irqs_data rk1808_isp_irqs[] = {
```

ブリッジチップドライバーで ISP 周波数を構成します。

```text
#define RK628_CSI_PIXEL_RATE_HIGH 600000000
...


static int rk628_csi_set_fmt(struct v4l2_subdev *sd,
           struct v4l2_subdev_pad_config *cfg,
           struct v4l2_subdev_format *format)
{
...
      if ((mode->width == 3840) && (mode->height == 2160)) {
           v4l2_dbg(1, debug, sd,
                 "%s res wxh:%dx%d, link freq:%llu, pixrate:%u\n",
                 __func__, mode->width, mode->height,
                 link_freq_menu_items[1], RK628_CSI_PIXEL_RATE_HIGH);
           __v4l2_ctrl_s_ctrl(csi->link_freq, 1);
           __v4l2_ctrl_s_ctrl_int64(csi->pixel_rate,

                 RK628_CSI_PIXEL_RATE_HIGH);
      }
...
}
```

ISP ドライバーは、設定された周波数にさらに 25% のマージンを追加しているため、ドライバーに適切な RK628_CSI_PIXEL_RATE_HIGH 値を設定します。

```text
drivers/media/platform/rockchip/isp1/dev.c


static int __isp_pipeline_s_isp_clk(struct rkisp1_pipeline *p)
{
...
      ctrl = v4l2_ctrl_find(sd->ctrl_handler, V4L2_CID_PIXEL_RATE);
      if (!ctrl) {
           v4l2_warn(sd, "No pixel rate control in subdev\n");
           return -EPIPE;
      }

      /* calculate data rate */
      data_rate = v4l2_ctrl_g_ctrl_int64(ctrl) *
              dev->isp_sdev.in_fmt.bus_width;
      data_rate >>= 3;

      do_div(data_rate, 1000 * 1000);

      /* increase 25% margin */
      data_rate += data_rate >> 2;
...
}
```

#### 3.4.2 CMA メモリを使用するための ISP の設定 {#342-configuring-isp-to-use-cma-memory}

一部のプラットフォームで HDMI IN 画像を受信する場合、実際のシステム負荷により帯域幅が不足し、フレームのドロップや MIPI 受信の異常が発生する可能性があります。エラー ログの例は次のとおりです。

```text
[ 228.999567] rkisp1: MIPI mis error: 0x00800000
[ 228.999925] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 228.999976] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:

CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000081] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000187] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000294] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
```

この場合、DDR 周波数を上げます。それでも問題が解決しない場合は、問題を軽減するために ISP 用に CMA メモリを予約します。

rockchip_defconfigのCMAメモリの128 MBを予約:

```text
CONFIG_CMA=y
CONFIG_CMA_SIZE_MBYTES=128
```

ISP が CMA メモリを使用できるように、DTS で ISP IOMMU を無効にします。

```text
&isp_mmu {
      status = "disabled";

};
```

### 3.5 EDID設定 {#35-edid-configuration}

RK628Dは、設定可能なEDIDをサポートしています。 ソースコードドライバーのEDIDは、以下の解像度をサポートしています。

3840x2160P30, 1920x1080P60, 1920x1080P30, 1280x720P60, 720x576P50, 720x480P60.

サポートされている解像度を変更するには、ドライバー コードで EDID を直接編集します。

```text
drivers/media/i2c/rk628_csi.c

static u8 edid_init_data[] = {

      0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
      0x52, 0x62, 0x01, 0x88, 0x00, 0x88, 0x88, 0x88,
      0x1C, 0x15, 0x01, 0x03, 0x80, 0x00, 0x00, 0x78,
      0x0A, 0x0D, 0xC9, 0xA0, 0x57, 0x47, 0x98, 0x27,
      0x12, 0x48, 0x4C, 0x00, 0x00, 0x00, 0x01, 0x01,
      0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x01,
      0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x02, 0x3A,
      0x80, 0x18, 0x71, 0x38, 0x2D, 0x40, 0x58, 0x2C,
      0x45, 0x00, 0xC4, 0x8E, 0x21, 0x00, 0x00, 0x1E,
      0x01, 0x1D, 0x00, 0x72, 0x51, 0xD0, 0x1E, 0x20,
      0x6E, 0x28, 0x55, 0x00, 0xC4, 0x8E, 0x21, 0x00,
      0x00, 0x1E, 0x00, 0x00, 0x00, 0xFC, 0x00, 0x54,
      0x37, 0x34, 0x39, 0x2D, 0x66, 0x48, 0x44, 0x37,

      0x32, 0x30, 0x0A, 0x20, 0x00, 0x00, 0x00, 0xFD,
      0x00, 0x14, 0x78, 0x01, 0xFF, 0x1D, 0x00, 0x0A,
      0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x01, 0x7B,

      0x02, 0x03, 0x1A, 0x71, 0x47, 0x5F, 0x90, 0x22,
   0x04, 0x11, 0x02, 0x01, 0x23, 0x09, 0x07, 0x01,
...
```

## 4. . APKでHDMIを適応させる {#4-adapting-the-hdmi-in-apk}

### 4.1 APK ソースの取得とコンパイル {#41-obtaining-and-compiling-the-apk-source}

APK ソースは SDK ディレクトリで提供されます。

```text
RKDocs/common/hdmi-in/apk/rkCamera2_based_on_CameraHal3_V1.3.tar.gz
```

ソースをコピーして次の場所に抽出します。

```text
packages/apps/
```

RK3288 では、デバイス/ロックチップ/ rk3288/ の次の変更と同様に変更を行い、ビルド中の rkCamera2 APK を含めるようにします。

```text
diff --git a/device.mk b/device.mk
index 6667b5c..96f08f1 100644
--- a/device.mk

+++ b/device.mk
@@ -17,7 +17,8 @@
 PRODUCT_PACKAGES += \
   memtrack.$(TARGET_BOARD_PLATFORM) \
   WallpaperPicker \
-  Launcher3
+  Launcher3 \
+  rkCamera2

 #$_rbox_$_modify_$_zhengyang: add displayd
 PRODUCT_PACKAGES += \
```

### 4.2 APK ソースの適応 {#42-adapting-the-apk-source}

APK は、ioctl を使用して RK628D デバイスノードにアクセスし、現在の接続状態と解像度を取得します。 RK628D デバイスノードは、isp1、isp2、および Vicap パイプライン間で異なることができます。 実際のセットアップの APK ソースを更新します。 デバッグコマンドの例では、ノードを識別する方法について説明します。

```text
rkCamera2/jni/native.cpp
```

![C++デバイスオープン例 — 中国PDF p. 日 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p25-1.webp)

C++デバイスオープン例 — 中国PDF p. 日 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
static void openDevice(JNIEnv *env, jobject thiz)
{
    (void)*env;
    (void)thiz;

    char video_name[64];
    memset(video_name, 0, sizeof(video_name));
    strcat(video_name, "/dev/v4l-subdev2");

    camFd = open(video_name, O_RDWR);
    if (camFd < 0) {
        LOGE("open %s failed,erro=%s",video_name,strerror(errno));
    } else {
        LOGD("open %s success,fd=%d",video_name,camFd);
    }
}
```

現在の接続状態と解像度を取得するコードを以下に示します。

![C++ シグナル/フォーマットクエリ — 中国 PDF p. 日 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p25-2.webp)

C++ シグナル/フォーマットクエリ — 中国 PDF p. 日 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
static void getDeviceFormat(int *format)
{
    struct v4l2_control control;
    memset(&control, 0, sizeof(struct v4l2_control));
    control.id = V4L2_CID_DV_RX_POWER_PRESENT;
    int err = ioctl(camFd, VIDIOC_G_CTRL, &control);
    if (err < 0) {
        LOGV("Set POWER_PRESENT failed ,%d(%s)", errno, strerror(errno));
    }

    unsigned int noSignalAndSync = 0;
    ioctl(camFd, VIDIOC_G_INPUT, &noSignalAndSync);
    LOGV("noSignalAndSync ? %s",noSignalAndSync?"YES":"NO");

    struct v4l2_dv_timings dv_timings;
    memset(&dv_timings, 0, sizeof(struct v4l2_dv_timings));
    err = ioctl(camFd, VIDIOC_SUBDEV_QUERY_DV_TIMINGS, &dv_timings);
    if (err < 0) {
        LOGV("Set VIDIOC_SUBDEV_QUERY_DV_TIMINGS failed ,%d(%s)", errno, strerror(errno));
    }

    format[0] = dv_timings.bt.width;
    format[1] = dv_timings.bt.height;
    format[2] = control.value && !noSignalAndSync;
}
```

APK はデバイス ノードにアクセスするため、ソースは getenforce を使用して SELinux が無効になっているかどうかを確認するように要求します。スクリーンショットは、許可モードへの切り替えを示しています。これはソースのデバッグ手順であり、運用環境で保護を無効にすることを推奨するものではありません。

![SELinux デバッグ例 — 中国語PDF p. 日 時](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p25-3.webp)

SELinux デバッグ例 — 中国語PDF p. 日 時

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
rk3288:/ # getenforce
Enforcing
rk3288:/ # setenforce 0
rk3288:/ #
rk3288:/ # getenforce
Permissive
```

### 4.3 APK デバッグ前の準備 {#43-preparation-before-apk-debugging}

ドライバーデバッグセクションで説明されているように、最初のドライバのデバッグ。その後、カメラデバイスがCameraHalに正しく登録されていることを確認します。登録が間違っている場合は、設定セクションで説明するcamera3_profiles.xmlを調べます。

![カメラサービスステータス — 中国PDF p. 日 26](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p26-1.webp)

カメラサービスステータス — 中国PDF p. 日 26

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
rk3288:/ #
rk3288:/ # dumpsys media.camera

== Service global info: ==

Number of camera devices: 1
Number of normal camera devices: 1
    Device 0 maps to "0"
Active Camera Clients:
[]
Allowed user IDs: 0

== Camera service events log (most recent at top): ==
  04-08 11:08:31 : USER_SWITCH previous allowed user IDs: <None>, current allowed user IDs: 0
  01-18 08:50:15 : ADD device 0, reason: (Device status changed from 0 to 1)
  01-18 08:50:15 : ADD device 0, reason: (Device added)
```

## 5. .. ドライバーデバッグ {#5-driver-debugging}

SoC センサーの場合と同様にドライバーをデバッグします。詳細については、ソースでは次の Redmine ドキュメントを参照しています。

https://redmine.rock-chips.com/documents/53

### 5.1 デバッグツールの入手 {#51-obtaining-debugging-tools}

media-ctl ツールと v4l2-ctl ツールが必要です。ソースに記載されている SDK は、コンパイル中にそれらをファームウェアに自動的にコピーします。それらは次の場所に保存されます。

```text
hardware/rockchip/camera/etc/tools/
```

古い SDK バージョンの場合は、Redmine から入手します。

https://redmine.rock-chips.com/documents/104

adb Push を使用して、media-ctl と v4l2-ctl をデバイスの /vendor/bin/ にコピーします。

### 5.2 デバッグコマンドの例 {#52-debugging-command-examples}

次の例では、RK3288 + RK628D を使用して 1920x1080P を受信します。 実際のセットアップに合わせてコマンドを調整します。

パイプライン トポロジを検査します。

コマンドを実行して、メディア ノード トポロジを検査します。プラットフォームとパイプラインに応じて、ノードは /dev/media0 または /dev/media1 になります。

```text
media-ctl -d /dev/media0 –p
```

下記のRK628Dは/dev/v4l-subdev2および検出されたHDMIの決断1920x1080として装置を識別します。

```text
...
- entity 8: m00_b_rk628-csi rk628-csi (1 pad, 1 link)
         type V4L2 subdev subtype Sensor

         device node name /dev/v4l-subdev2
      pad0: Source
           [fmt:UYVY2X8/1920x1080]
           -> "rockchip-mipi-dphy-rx":0 [ENABLED]
...
```

パイプライン リンクを構成します。

リセットして起動すると、リンクはデフォルトで有効になります。 HDMI IN APKを開いて終了すると、接続が切断されます。トポロジ出力に [ENABLED] が表示されない場合にのみ再接続します。

```text
media-ctl -d /dev/media0 -l \
'"m00_b_rk628-csi rk628-csi":0->"rockchip-mipi-dphy-rx":0 [1]'

media-ctl -d /dev/media0 -l \
'"rockchip-mipi-dphy-rx":1->"rkisp1-isp-subdev":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-input-params":0->"rkisp1-isp-subdev":1 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_mainpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_selfpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":3->"rkisp1-statistics":0 [1]'
```

解像度を構成します。

```text
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":0[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \

--set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/1920x1080]'
```

画像ストリームを取得します。

結果の構成を検査します。

```text
media-ctl -d /dev/media0 –p
```

画像ストリームを取得します。

```text
v4l2-ctl --verbose -d /dev/video0 \
--set-fmt-video=width=1920,height=1080,pixelformat='NV12' \
--stream-mmap=4 \

--set-selection=target=crop,flags=0,top=0,left=0,width=1920,height=1080
```

YUV 画像ファイルをキャプチャします。 adb pull を使用してそれを取得し、7yuv などのツールで検査します。

```text
v4l2-ctl --verbose -d /dev/video0 \
--set-fmt-video=width=1920,height=1080,pixelformat='NV12' \
--stream-mmap=4 --stream-skip=5 --stream-count=10 \

--stream-to=/data/rk628_1920x1080.yuv --stream-poll
```

受信が正常に動作する場合、出力はフレームレートを報告します。 ログの例:

```text
VIDIOC_QUERYCAP: ok
VIDIOC_G_FMT: ok
VIDIOC_S_FMT: ok

Format Video Capture Multiplanar:
      Width/Height : 1920/1080
      Pixel Format : 'NV12'
      Field        : None
      Number of planes : 1
      Flags        :
      Colorspace   : Default
      Transfer Function : Default
      YCbCr Encoding : Default
      Quantization : Full Range
      Plane 0      :
        Bytes per Line : 1920
        Size Image : 3110400

VIDIOC_G_SELECTION: ok
VIDIOC_S_SELECTION: ok
VIDIOC_REQBUFS: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok

VIDIOC_STREAMON: ok
idx: 0 seq: 0 bytesused: 3110400 ts: 131.560377
idx: 1 seq: 1 bytesused: 3110400 ts: 131.577023 delta: 16.646 ms
idx: 2 seq: 2 bytesused: 3110400 ts: 131.593697 delta: 16.674 ms
idx: 3 seq: 3 bytesused: 3110400 ts: 131.610363 delta: 16.666 ms
idx: 0 seq: 4 bytesused: 3110400 ts: 131.627033 delta: 16.670 ms fps: 60.01
idx: 1 seq: 5 bytesused: 3110400 ts: 131.643721 delta: 16.688 ms fps: 59.99
idx: 2 seq: 6 bytesused: 3110400 ts: 131.660390 delta: 16.669 ms fps: 59.99
idx: 3 seq: 7 bytesused: 3110400 ts: 131.677058 delta: 16.668 ms fps: 59.99
```

## 6. .. トラブルシューティング {#6-troubleshooting}

### 6.1 ロギングの有効化 {#61-enabling-logging}

RK628D のログを次のコマンドで有効化し、カーネルログを取得します。 ソースは、ログコマンドのデムスをスペルします。 対象システム上の dmesg を確認します。

```text
echo 1 > /sys/module/rk628_csi/parameters/debug
```

電源投入時と起動時のログをキャプチャするには、ソースはコードを変更し、関連するカーネル コンポーネントを再ビルドしてフラッシュすることを推奨しています。

```text
diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index c763a9558169..bd7f3effb45a 100644
--- a/drivers/media/i2c/rk628_csi.c

+++ b/drivers/media/i2c/rk628_csi.c
@@ -34,7 +34,7 @@
 #include <video/videomode.h>
 #include "rk628_csi.h"

-static int debug;
+static int debug = 1;
 module_param(debug, int, 0644);
 MODULE_PARM_DESC(debug, "debug level (0-3)");

diff --git a/include/media/v4l2-common.h b/include/media/v4l2-common.h
index 1cc0c5ba16b3..e74f3a85f0b8 100644

--- a/include/media/v4l2-common.h
+++ b/include/media/v4l2-common.h
@@ -75,7 +75,7 @@
 #define v4l2_dbg(level, debug, dev, fmt, arg...)   \
      do {                                          \
           if (debug >= (level))                    \
-                v4l2_printk(KERN_DEBUG, dev, fmt , ## arg); \
+                v4l2_printk(KERN_INFO, dev, fmt , ## arg); \
      } while (0)
```

### 6.2 レジスタの読み取りと書き込み {#62-reading-and-writing-registers}

RK628レジスタデバッダノードは、以下に示します。この例では、RK628はI2C1と0x51のアドレスに接続されます。

```text
rk3288:/ # ls -l /d/regmap/
total 0
drwxr-xr-x 2 root root 0 1970-01-01 00:00 0-001b

drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-combrxphy
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-combtxphy
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-cru
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-csi
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-grf
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-hdmirx
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-key_map
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-rk628-pinctrl
drwxr-xr-x 2 root root 0 1970-01-01 00:00 2-001a
drwxr-xr-x 2 root root 0 1970-01-01 00:00 ff890000.i2s

drwxr-xr-x 2 root root 0 1970-01-01 00:00 ff96c000.video-phy
```

レジスタ ノードはデフォルトでは読み取り専用です。レジスタへの書き込みを有効にするために、ソースは次の変更を加えます。

```text
diff --git a/drivers/base/regmap/regmap-debugfs.c b/drivers/base/regmap/regmap-
debugfs.c
index 3f0a7e262d69..b819645edd84 100644

--- a/drivers/base/regmap/regmap-debugfs.c
+++ b/drivers/base/regmap/regmap-debugfs.c
@@ -259,7 +259,7 @@ static ssize_t regmap_map_read_file(struct file *file, char
__user *user_buf,
                         count, ppos);
 }

-#undef REGMAP_ALLOW_WRITE_DEBUGFS
+#define REGMAP_ALLOW_WRITE_DEBUGFS
 #ifdef REGMAP_ALLOW_WRITE_DEBUGFS
 /*
 * This can be dangerous especially when we have clients such as
```

レジスタの読み取り:

```text
rk3288:/ # cat /d/regmap/1-0051-cru/registers
c0000: 00001063

c0004: 00001442
c0008: 00000000
c000c: 00000007
c0010: 00007f00
c0020: 00006010
c0024: 00000581
c0028: 00ef348b
c002c: 00000007
c0030: 00007f00
...
```

レジスタを書き込みます。

```text
rk3288:/ # echo 0x000 0xffffffff > /d/regmap/1-0051-grf/registers
```

### 6.3 MFD デバイスのエラー {#63-mfd-device-errors}

RK628DはMFD装置です。 電源オン直後、COMBRXPHYなどの子デバイスは-517でプローブに失敗するので、親がプロービングを終わらせていないためです。 彼らは再びプローブされているので、これらの初期のエラーは、その後、不良プローブが成功した場合に無害です。

![MFDプローブログ — 中国PDF p. 日 時 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p31-1.webp)

MFDプローブログ — 中国PDF p. 日 時 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
0.950153] rk3x-i2c ff650000.i2c: Initialized RK3xxx I2C bus at e15c6000
0.951507] rk628 1-0051: GPIO lookup for consumer enable
0.951550] rk628 1-0051: using device tree for GPIO lookup
0.951677] rk628 1-0051: GPIO lookup for consumer reset
0.951696] rk628 1-0051: using device tree for GPIO lookup
0.998162] rk628-pinctrl rk628-pinctrl: bank->clk get error -517
0.998958] rk628-combrxphy rk628-combrxphy: failed to get pclk: -517
1.007020] rk628-hdmi rk628-hdmi: could not find pctldev for node /i2c@ff

1.008377] rk3x-i2c ff140000.i2c: Initialized RK3xxx I2C bus at e15c8000
1.009677] rk3x-i2c ff660000.i2c: Initialized RK3xxx I2C bus at e15ca000
1.010690] rk628-csi rk628-csi: could not find pctldev for node /i2c@ff14
```

### 6.4 Clk検出エラー {#64-clk-det-errors}

COMBRXPHYが信号を検出しない場合、誤ったHDMIプラグ検出またはHPDアクティブレベルは、ソースがHDMIを正常に出力することを防ぐことができます。 プラグインジェット - gpiosとrk628_csiの下で反転されたhpd出力をチェックしてください。 HPDレベルもマルチメーターで測定することができます。

エラーにより、再試行 2 までの再試行がトリガーされます。再試行後に動作が正常になった場合、ソースは信号が正常であるとみなします。

![時計検出のリトライログ - 中国PDF p. 日 時 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p31-2.webp)

時計検出のリトライログ - 中国PDF p. 日 時 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
0_b_rk628-csi rk628-csi: tx_5v_power_present hdp det gpio val:0x1!
628-combrxphy rk628-combrxphy: rk628_combrxphy_power_on
628-combrxphy rk628-combrxphy: clk det over cnt:10, reg_0x6654:0x501f000
628-combrxphy rk628-combrxphy: clock detected failed, cfg resistance manual!
628-combrxphy rk628-combrxphy: error,clock error!
hy phy-rk628-combrxphy.4: phy poweron failed --> -22
0_b_rk628-csi rk628-csi: hdmi rxphy power on failed
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:1
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:2
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:3
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:4
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:5
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:6
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:7
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:8
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:9
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:10
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:11
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:12
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:13
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:14
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:15
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup hdmi rxphy lock failed, retry:0
628-combrxphy rk628-combrxphy: rk628_combrxphy_power_on
628-combrxphy rk628-combrxphy: clock detected!
```

### 6.5 HDMI RXが正常に動作するかどうかの確認 {#65-determining-whether-hdmi-rx-works-normally}

COMBRXPHY が正常にロックされると、HDMI RX コントローラーはタイミングを解析できるようになります。これらのタイミングは計算されるため、小さな誤差 (通常は 1 単位) が発生する可能性があります。詳細なタイミング定義については、CEA 標準ドキュメントを参照してください。

![通常のHDMIタイミングログ — 中国PDF p. 日 時 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p31-3.webp)

通常のHDMIタイミングログ — 中国PDF p. 日 時 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
m00_b_rk628-csi rk628-csi: cnt_num:1000, tmds_cnt:3000, hs_cnt:15, vs_cnt:3667, hofs:192
m00_b_rk628-csi rk628-csi: SCDC_REGS1:0xffff0f00, act:1920x1080, total:2200x1125, fps:60,
m00_b_rk628-csi rk628-csi: hfp:88, hs:45, hbp:147, vfp:4, vs:5, vbp:36, interlace:0
m00_b_rk628-csi rk628-csi: rk628-csi_s_dv_timings: 1920x1080p60.0 (2200x1125)
m00_b_rk628-csi rk628-csi: enable_stream: disable
```

### 6.6 オープンサブデバイス権限エラー {#66-open-subdevice-permission-errors}

![デバイス権限エラーログ — 中国PDF p. 日 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p32-1.webp)

デバイス権限エラーログ — 中国PDF p. 日 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
D JNI     : JNI CAMERA CALL init
I HdmiInput-native: JNI OnLoad
I HdmiInput-native: Apk Version: V1.2
E HdmiInput-native: openDevice(91): open /dev/v4l-subdev2 failed,erro=Permission denied
D RockchipCamera2: remove take pic button
D RockchipCamera2: recreatTextureview
D RockchipCamera2: textureView remove
D RockchipCamera2: onResume
```

/dev/v4l-subdev* がソースで指定された 666 権限を持っているか確認してください。 デバイスシェルから問い合わせる:

```text
rk3288:/ # cat /vendor/ueventd.rc | grep subdev
/dev/v4l-subdev*   0666 media   camera
```

ソースに記載されている SDK には、このコミットがすでに含まれています。存在しない場合は、device/rockchip/common/ の次の変更を参照として使用してください。広範なデバイス権限には、運用環境で使用する前にセキュリティのレビューが必要です。

![特許申請書 - 中国語PDF p. 日 時 分](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p32-2.webp)

特許申請書 - 中国語PDF p. 日 時 分

表示されるスクリーンショット コードの転写 (ソースは部分的なスクリーンショットであり、切り取られたコンテンツは作成されたものではありません):

```text
wendingxian@ubuntu:~/rk3288_9.0_int/device/rockchip/common$ git show
commit 17112e1430b0f10a88b57c73ad19203e58f0eeff (HEAD -> mid_9.0, rk/rk/rk33/mid/9.0/develop)
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:26:48 2021 +0800

    ueventd.rockchip.rc: modify the /dev/v4l-subdev* permission to 666

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: Id4848209fd983f7e525761f19c7f0420b9fee747

diff --git a/ueventd.rockchip.rc b/ueventd.rockchip.rc
index 1914490b..52935d49 100755
--- a/ueventd.rockchip.rc
+++ b/ueventd.rockchip.rc
@@ -178,7 +178,7 @@
 /dev/ovr0                0664   system     system

 #for rk_isp1
-/dev/v4l-subdev*         0660   media      camera
+/dev/v4l-subdev*         0666   media      camera

 /dev/video0         0660   media      camera
 /dev/video1         0660   media      camera
```

{% endraw %}
