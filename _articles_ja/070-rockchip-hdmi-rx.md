---
title: RockchipHDMI RXガイド:RK3588キャプチャ、TIF /カメラ、HDCPとトラブルシューティング
description: RK3588 HDMI RX、予約メモリ、オーディオ、EDID、HDCP、CEC、TIF/Cameraの統合を構成します。信号の障害を調査し、完全なコマンド、ログ、パッチを使用して問題を再起動します。
translation_key: 070-rockchip-hdmi-rx
slug: 070-rockchip-hdmi-rx
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- HDMI入力
- HDMI受信
- アンドロイド
- Linux
keywords: ArmSoMRockchipHDMI RK3588 HDMI RX HDCP
excerpt: RK3588 HDMI RX、予約メモリ、オーディオ、EDID、HDCP、CEC、TIF/Cameraの統合を構成します。信号の障害を調査し、完全なコマンド、ログ、パッチを使用して問題を再起動します。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipHDMI RXガイド:RK3588キャプチャ、TIF /カメラ、HDCPとトラブルシューティング

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェアでテストされたチュートリアルではありません。例、ログ、レイテンシーの数値、およびサポートに関する主張は、元の文書に属します。これらを ArmSoM に適応させる前に、正確な SoC、ボード HDMI 入力ルーティング、ブリッジ チップ/配線、クロックと電源、SDK/BSP、カーネル、Android HAL を確認してください。すべてのボードのサポートを推測してはなりません。中国語の PDF のみが提供されました。英語とロシア語はその技術本文を完全に翻訳しており、3 つの記事すべてに中国語のオリジナルの図が使用されています。画像内のテキストは英語として表現されていません。コードとソース言語のコメントは保存されます。フラッシュ、登録、許可、または SELinux コマンドは実行されませんでした。

ソース技術バージョン: V1.1.7. RK3588ネイティブHDMI RXカバー4K60/4K30/1080P60 / 720P60, ホットプラグ, 録音, EDID, HDCP 1.4 / 2.3とCEC. RK3588Sは、このブロックを欠い. RK3576 HDMI-to-MIPIの例では、非ネイティブHDMI RXはありません.

| チッププラットフォーム | カーネル | アンドロイド |
| --- | --- | --- |
| RK3588 (RK3588SにHDMI RXがありません) | Linux 5.10 | 12.0 |

[編集メモ](/docs/rockchip-hdmi-rx/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . HDMI の概要 {#1-hdmi-in-overview}

### 1.1 HDMI RXの機能 {#11-hdmi-rx-features}

HDMI 1.4b/2.0 RX: 最大 4K@60fps

対応フォーマット: RGB888/YUV420/YUV422/YUV444、8ビット

ピクセルクロック：最大600MHz

HDCP1.4/2.3

CECハードウェアエンジン

E-EDID設定

S/PDIF：2チャンネル出力

I2S：2/4/6/8チャンネル出力

注意: RK3588S には HDMI RX モジュールは含まれていません。

### 1.2 HDMI IN ブロック図 {#12-hdmi-in-block-diagram}

![HDMI RXアーキテクチャ — 中国 PDF p. 5月5日](/docs/rockchip-hdmi-rx/assets/cn-p5-1.webp)

HDMI RXアーキテクチャ — 中国 PDF p. 5月5日

アプリケーションに応じて、HDMI RX は TIF またはカメラ フレームワークのいずれかと統合できます。 TIF は画像転送の遅延を短縮します。 Camera は標準の Camera API を公開し、記録とダウンストリームの画像処理アルゴリズムとの統合を簡素化します。

## 2. . HDMI RX ドライバーコードと DTS 設定 {#2-hdmi-rx-driver-code-and-dts-configuration}

### 2.1 SDK バージョン要件 {#21-sdk-version-requirements}

HDMI IN のサポートは今後も進化する可能性があります。ソースでは、SDK を該当する最新リリースにアップグレードすることを推奨しています。次のように SDK バージョンをクエリします。

```text
rk3588_s:/ # getprop | grep rksdk
[ro.rksdk.version]: [ANDROID12_RKR9]
```

### 2.2 ドライバーコードとカーネル構成 {#22-driver-code-and-kernel-configuration}

ドライバーコード:

```text
drivers/media/platform/rockchip/hdmirx/
```

カーネル構成:

```text
CONFIG_VIDEO_ROCKCHIP_HDMIRX=y
```

### 2.3 DTS 構成 {#23-dts-configuration}

SDK の RK3588 EVB1 DTS 設定を参照してください。

```text
arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
```

#### 2.3.1 HDMI RX コントローラー {#231-hdmi-rx-controller}

```text
/* Should work with at least 128MB cma reserved above. */
&hdmirx_ctrler {
   status = "okay";


   /* Effective level used to trigger HPD: 0-low, 1-high */
   hpd-trigger-level = <1>;
   hdmirx-det-gpios = <&gpio2 RK_PB5 GPIO_ACTIVE_LOW>;
   pinctrl-names = "default";
   pinctrl-0 = <&hdmim1_rx &hdmirx_det>;
};

hdmi {
   hdmirx_det: hdmirx-det {
      rockchip,pins = <2 RK_PB5 RK_FUNC_GPIO &pcfg_pull_up>;
   };

};
```

ボード設定は実際の回路接続と一致する必要があります。

hpd-trigger-level: HPD をトリガーするアクティブレベル。 `<1>` は、RK3588 制御ピンとHDMIポート HPD が同じレベルを持っていることを意味します。 `<0>` は、逆のレベルを意味します。

![HPD制御回路 — 中国PDF p. 七五三十七](/assets/localized/figures/en/e4b1bb4e68e734b8b902.webp)

HPD制御回路 — 中国PDF p. 七五三十七

hdmirx-det-gpios: HDMI プラグ検出ピン。ハードウェアに応じて GPIO とアクティブ レベルを設定します。アクティブロー動作の場合は、pinctrl で内部プルアップを構成します。

![HDMI の挿切回路 — 中国 PDF p. 七五三十七](/docs/rockchip-hdmi-rx/assets/cn-p7-2.webp)

HDMI の挿切回路 — 中国 PDF p. 七五三十七

#### 2.3.2 予約済みメモリ {#232-reserved-memory}

RK3588 HDMI RXは、物理的に複雑なメモリだけを使用できます。CMAメモリの少なくとも128 MBを予約してください。それを増やすには、DTSで予約記憶サイズを変更します。

注: この計算は3840x2160、RGB888および4つの回転緩衝を仮定します。

```text
/* If hdmirx node is disabled, delete the reserved-memory node here. */
reserved-memory {
   #address-cells = <2>;

   #size-cells = <2>;
   ranges;

   /* Reserve 128MB memory for hdmirx-controller@fdee0000 */
   cma {
      compatible = "shared-dma-pool";
      reusable;
      /* Start address: 256 * 0x100000, Length: 128 * 0x100000 */
      reg = <0x0 (256 * 0x100000) 0x0 (128 * 0x100000)>;
      linux,cma-default;
   };
};
```

#### 2.3.3 オーディオ設定 {#233-audio-configuration}

サウンドカード構成を DTS に追加します。

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
index 4aa6a8ce9364..84c9c51d3b7f 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -47,6 +47,26 @@ play-pause-key {
           };
      };
+     hdmiin_dc: hdmiin-dc {
+          compatible = "rockchip,dummy-codec";
+          #sound-dai-cells = <0>;
+     };
+
+     hdmiin-sound {
+          compatible = "simple-audio-card";

+          simple-audio-card,format = "i2s";
+          simple-audio-card,name = "rockchip,hdmiin";
+          simple-audio-card,bitclock-master = <&dailink0_master>;
+          simple-audio-card,frame-master = <&dailink0_master>;
+          status = "okay";
+          simple-audio-card,cpu {
+                sound-dai = <&i2s7_8ch>;
+          };
+          dailink0_master: simple-audio-card,codec {
+                sound-dai = <&hdmiin_dc>;
+          };
+     };
+

      pcie20_avdd0v85: pcie20-avdd0v85 {
           compatible = "regulator-fixed";
           regulator-name = "pcie20_avdd0v85";
@@ -460,6 +480,10 @@ &i2s6_8ch {
      status = "okay";
 };
+&i2s7_8ch {
+     status = "okay";
+};
+
```

HAL で HDMIIN サウンドカード情報を指定します。

```text
diff --git a/tinyalsa_hal/audio_hw.c b/tinyalsa_hal/audio_hw.c
index ea97bee..509d140 100644

--- a/tinyalsa_hal/audio_hw.c
+++ b/tinyalsa_hal/audio_hw.c
@@ -362,6 +362,7 @@ struct dev_proc_info HDMI_IN_NAME[] =
 {
   {"realtekrt5651co", "tc358749x-audio"},
+  {"rockchiphdmiin", NULL},
   {NULL, NULL}, /* Note! Must end with NULL, else will cause crash */
 };
```

ソースに記述されたデフォルトSDKには、これらの設定が既に含まれています。サウンドカード名が変更された場合は、対応する情報はHALのHDMI_IN_NAME配列に追加します。

#### 2.3.4 HDCP 構成 {#234-hdcp-configuration}

RK3588は2つのHDCP2.3のコントローラー、hdcp0およびhdcp1を持っています。 ソースは、それぞれに3つのポートがあり、次の割り当てをリストします。

hdcp0: DPTX0およびDPTX1

hdcp1:HDMIRX、HDMITX0およびHDMITX1

HDMIRXがHDCP2.3を必要とする場合hdcp1を有効にします。

HDCP1.4のみサポート:

```text
&hdmirx_ctrler {
   status = "okay";

   hdcp1x-enable;
};
```

以下のようにHDCP2.3を有効にします。デフォルトでは、HDCP1.4の互換性も提供します。

```text
&hdcp1 {
   status = "okay";
};


&hdmirx_ctrler {
   status = "okay";
   hdcp2x-enable;
};
```

#### 2.3.5 CEC 構成 {#235-cec-configuration}

```text
&hdmirx_ctrler {
   status = "okay";
   cec-enable;

};
```

### 2.4 EDID設定 {#24-edid-configuration}

RK3588は、設定可能なEDIDをサポートしています。 ソースドライバのEDIDには、次の解像度が含まれます。

```text
3840x2160P60、3840x2160P50、3840x2160P30、3840x2160P25、3840x2160P24、
1920x1080P60、1920x1080P50、1920x1080P30、1920x1080i60、1920x1080i50、
1600x900P60、1440x900P60、1280x800P60、

1280x720P60、1280x720P50、1024x768P60、
720x576P50、720x480P60、720x576i50、720x480i60、
800x600P60、640x480P60
```

サポートされている入力形式は次のとおりです。

```text
RGB888、YUV420、YUV422、YUV444
```

ソースは、上位層アプリケーションによって選択可能な 2 つの EDID グループを提供します。

edid_init_data_340M: 340M の下のピクセル時計が付いている決断、主に 4K60 YUV420 を含む HDMI1.4 決断。

edid_init_data_600M: ピクセルクロック594Mの解像度, 4K60 YUV422/YUV444/RGB888をサポート.

カスタム EDID 要件の場合は、対応する配列をドライバーで直接編集します。

drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c

```text
static u8 edid_init_data_340M[] = {
   0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
   0x49, 0x70, 0x88, 0x35, 0x01, 0x00, 0x00, 0x00,

   0x2D, 0x1F, 0x01, 0x03, 0x80, 0x78, 0x44, 0x78,
   ...
};

static u8 edid_init_data_600M[] = {
   0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
   0x49, 0x70, 0x88, 0x35, 0x01, 0x00, 0x00, 0x00,
   0x2D, 0x1F, 0x01, 0x03, 0x80, 0x78, 0x44, 0x78,
   ...
};
```

あるいは、ビデオ ノードの ioctl インターフェイスを通じて EDID を動的に構成します。

```text
static const struct v4l2_ioctl_ops hdmirx_v4l2_ioctl_ops = {
   ...

   .vidioc_g_edid = hdmirx_get_edid,
   .vidioc_s_edid = hdmirx_set_edid,
   ...
};
```

EDID は EDID エディタで編集してドライバーに置き換えることができます。ソースでは、グラフィカル EDID エディタを別途入手することを提案しています。

## 3. . HDMIビデオアーキテクチャ {#3-hdmi-in-video-architecture}

### 3.1 HDMI IN ビデオワークフロー {#31-hdmi-in-video-workflow}

![APK のオープン/クローズフロー — 中国 PDF p. 日 時 時](/assets/localized/figures/en/98a52d8f790f107a36c8.webp)

APK のオープン/クローズフロー — 中国 PDF p. 日 時 時

### 3.2 主要な HDMI RX ドライバーのアーキテクチャ {#32-main-hdmi-rx-driver-architecture}

以下の割込みおよびdelayed_workハンドラに特に注意を払う:

hdmirx_5v_det_irq_handler:5 Vの検出の中断はHDMIのinsertionおよび取り外しを検出するのに使用されるHDMIIRX_DET_L GPIOによって、誘発しました。

hdmirx_hdmi_irq_handler:HDMI RXのコントローラーの中断、主に初期化/構成およびHDMI信号変更の監視の間に使用されて。

hdmirx_dma_irq_handler:HDMI RX DMAの中断、主にイメージの下検分の間に緩衝回転のために使用しました。

hdmirx_delayed_work_hotplug:5 V 検出中断に関連付けられている delayed_work; ホットプラグ イベントに対応する HDMI RX を設定します。

hdmirx_delayed_work_res_change: コントローラーを再構成し、HDMI RX コントローラーが信号変更の中断を検出したときに信号ロックを待ちます。

解像度変更の流れ：

![解像度変更の流れ — 中国PDF p. 日 時 分](/assets/localized/figures/en/70eae6c8e641aa2f2a88.webp)

解像度変更の流れ — 中国PDF p. 日 時 分

ホットプラグの流れ:

![Hotplug の流れ — 中国 PDF p. 日 時 時](/assets/localized/figures/en/6b9f4305e54a0f029fbd.webp)

Hotplug の流れ — 中国 PDF p. 日 時 時

### 3.3 画像バッファの回転 {#33-image-buffer-rotation}

![画像バッファロー — 中国 PDF p. 日 時 分](/docs/rockchip-hdmi-rx/assets/cn-p15-1.webp)

画像バッファロー — 中国 PDF p. 日 時 分

QBuf / DQBuf: ユーザーは QBuf を通じて空きバッファを送信し、DQBuf を通じて画像データで満たされたバッファを取得します。

ライン フラグ irq: 割り込みは、ソースで幅/2、またはフレームの半分として指定されている、設定されたライン数の後に生成されます。割り込みハンドラはバッファを更新します。 HDMI RX に書き込まれた物理バッファ アドレスはすぐには有効になりませんが、次の vsync で有効になります。 vblank は短いため、その間の更新が遅すぎる可能性があり、次のフレームが前のフレームを上書きする可能性があります。したがって、バッファは事前に更新されます。ソースの幅/2 の文言は検証のために保持されます。

DMAアイドルのirq: DMAアイドル割込みはフレームエンド割と同等です。1フレームが移送された後に起こります。バッファはvb_doneリストに追加され、DQBufを介して検索待ちます。

ストリーム: ストリーミングを開始します。, 最初に curr_buf を使用して.

ストリーム オフ: ユーザーがストリーム オフを要求した後、ドライバーはストリームを停止する前に割り込みを待ってから、すべてのバッファを返します。

### 3.4 画像転送の遅延 {#34-image-transfer-latency}

ソースは、TIF と高速表示で約 20–30 ms の遅延を報告しています。これは ArmSoM の測定ではありません。

情報源は、カメラ フレームワークでの表示遅延が約 100 ～ 120 ms であると報告しています。これは ArmSoM の測定ではありません。

## 4. . HDCP の HDMI {#4-hdmi-in-hdcp}

HDCP1.4 と HDCP2.3 キーは、公式の HDCP ライセンスチャネルを介して別途購入する必要があります。 RK3588 には、ソースに応じて内蔵の HDCP キーが含まれていません。

### 4.1 HDCP1.4 {#41-hdcp14}

#### 4.1.1 DTS 構成 {#411-dts-configuration}

HDCP 設定セクションを参照して、hdcp1x-enable; を設定します。

#### 4.1.2 プログラミングキー {#412-programming-keys}

SDK からキー分割および変換ツールを入手します。

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z 工具包下面有 KeyConvertor key 的拆
分和转换工具，更新到   KeyConvertor-V2.0.5 可以拆分成一个bin文件只有一个key.
```

SDK からキー プログラミング ツールを入手します。

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z
```

まず、分割/変換ツールを使用して元のキー ファイルから必要なキーを抽出し、抽出したキーを .skf プログラミング ファイルに変換します。

Rockchip プログラミング ツールを使用しない場合は、各ファイルに 1 つのキーが含まれるようにキーを分割します。ツールのファイルごとのキー フィールドに 1 を入力し、ファイルを抽出します。 .skfへの変換は不要です。

![HDCP のキー変換ツール — 中国 PDF p. 16 日](/assets/localized/figures/en/eae4c0b90f6adbae7599.webp)

HDCP のキー変換ツール — 中国 PDF p. 16 日

デバイスをLoaderモードにします。 プログラミングツールでhdcp1.4HdmirxとRK3588を選択します。 RK3588は、HDCP1.4キー用のAES暗号化を追加します。 AESはオプションです:SEED暗号化のみが使用されていません。 AESはSEEDの上に適用される。 ソースはより安全であるようにこれを記述します。 .skfファイルをインポートし、キーをプログラムするために書き込みます。

注: 1 つのキーをプログラムした後、ツールは自動的に次のキーに進みます。

![HDCP 1.4プログラミング設定 — 中国語PDF p. 17 日](/assets/localized/figures/en/5a2bc2f83317f545a9cd.webp)

HDCP 1.4プログラミング設定 — 中国語PDF p. 17 日

HDCP1.4 主構造:

```text
一个HDCP 1.4 KEY有308 Bytes，分别如下：
8 Bytes KSV: 5 Bytes KSV + 3 Bytes 0x0组成;
280 Bytes DPK;

20 Bytes SHA.
```

#### 4.1.3 HDCP1.4 ステータスの確認 {#413-checking-hdcp14-status}

```text
cat /sys/class/misc/hdmirx_hdcp/status


HDCP Disable: hdcp1.4 没使能
HDCP1.4: Authenticated start: 认证过程中
HDCP1.4: Authenticated success: 认证成功
HDCP1.4: Authenticated failed: 认证失败
HDCP1.4: Unknown status: 未知状态
```

### 4.2 HDCP2.3 {#42-hdcp23}

HDCP2.3ファームウェアパッケージツールは、ソースワークフローに別途供給されます。 Redmineを最初に使用してHDCP2.3ツールパッケージを入手してください。

#### 4.2.1 DTS 構成 {#421-dts-configuration}

HDCP 設定セクションを参照して、hdcp2x-enable; を設定します。

#### 4.2.2 ファームウェアのパッケージ化とサービスの開始 {#422-packaging-firmware-and-starting-the-service}

Linux で WC_HDCP2_BASE_ESM_Firmware を抽出します。 hdcp_receivers.bin をルートとツール/ディレクトリにコピーします。 HDMITX も必要であれば、同じディレクトリに hdcp_transmitter.bin をコピーします。

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .

cp ../hdcp_receivers.bin tools/
```

build_rockchip_fw.sh を実行して、ファームウェアと RX キーをパッケージ化します。

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

パッケージ化プロセスでは、次の入力を求められます。

(1) ファームウェアの種類を選択します。HDMIRXとHDMITXの両方のファームウェア1 -build。 ソース名は、生成されたファイル./firmware/hdpc2_hdmi.fwをここに表示します。 その後の指示は、hdcp2_hdmi.fwを使用します。 このファイル名の矛盾を確認します。

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP

Choose the fw type: 1
```

(2) たとえば10または100などのRXキーを作成するには、その個数を指定します。個々のキーは、./rxkeys/hdcpkeys?-?/の下のfw_hdcp_receivers_*.binとして生成されます。カスタムプログラミングツールを使用する場合、これらは直接プログラムできます。

```text
Create Rx Key Number:
10
......

Create 10 keys to tools/rxkeys/hdcpkeys1-10/
```

(3) Rockchip プログラミング ツールの場合は、キーを ./rxkeys/hdcpkeys?-?/ の下の .skf ファイルにパッケージ化します。それ以外の場合は「n」と答えてください。

```text
Do want to pack these keys to .skf file? [y/n]:
y


10 file packed to ./rxkeys/hdcpkeys1-10/hdcprxkeys1-10.skf
```

HDCP2.3 RXのキーをプログラミング:

(1) デバイス/ロックチップ/rk3588/ に hdcp2_hdmi.fw を置きます。ビルドはベンダー/ファームウェア/ hdcp2_hdmi.fw にコピーします。

(2) RKDevInfoTool.exeでは、HDCP2X_HDMIRXを選択し、生成されたhdcprxkeys1-10.skfをインポートします。 ローダーモードでプログラム。 各キーの後、ツールは自動的に次の1つに進んで待機します。

(3) HDCP2.3 キーはこのワークフローで AES の暗号化を必要としません。RK3588 と hdcp2x hdmirx のみを選択します。

![HDCP 2.3プログラミング設定 — 中国語PDF p. 日 時](/assets/localized/figures/en/72b2fd93cd922a008e9c.webp)

HDCP 2.3プログラミング設定 — 中国語PDF p. 日 時

hdcp2_rx_txサービス

サービスは起動時に自動的にロードされます。認証が失敗した場合は、`logcat | grep HDCP2` でログを検査します。

#### 4.2.3 HDCP2.3の状態の確認 {#423-checking-hdcp23-status}

```text
cat /sys/class/misc/hdmirx_hdcp/status

HDCP Disable: HDCP没使能

HDCP2.3: Authenticated success: 认证成功
HDCP2.3: Authenticated failed: 认证失败
HDCP2.3: No dectypted: 源端没有开启HDCP2.x
```

### 4.3 HDCP キーのプログラミング {#43-programming-hdcp-keys}

(1) SDK の RKTools/windows/ から Rockchip のプログラミング ツールを使用します。

(2) あるいは、Rockchip の libhdcp.so を使用してキー プログラミング アプリケーションを開発します。アプリケーションはそのインターフェイスを呼び出してキーを暗号化し、ベンダーのストレージに書き込みます。このライブラリは、ソースで説明されているデフォルトの SDK には含まれていません。 Redmine 経由でリクエストしてください。

libhdcp.so は次のインターフェイスを提供します。

```text
enum HDCP_KEY_ID {
   HDCP1X_KEY_HDMITX_RK33 = 0,
   HDCP1X_KEY_HDMITX_RK3588,

   HDCP1X_KEY_HDMIRX_RK3588,
   HDCP1X_KEY_HDMIRX_RK628,
   HDCP1X_KEY_DP_RK3588,
   HDCP2X_KEY_HDMIRX_RK3588,
};
/*
 * Encrypt the key, but is not written to vendor

 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 * keyout: The encrypted key
 * keyout_size: HDCP1.x 314, HDCP2.x 1000
 */
int hdcp_key_process(enum HDCP_KEY_ID id, uint8_t *keyin, int keyin_size, uint8_t
*keyout, int keyout_size);

/*
 * Encrypt key and write it to vendor

 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 */
int hdcp_key_process_and_write(enum HDCP_KEY_ID id, uint8_t *keyin, int
keyin_size);

/*
 * Write key to vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key

 * size: key size
 */
int hdcp_key_write(enum HDCP_KEY_ID id, uint8_t *key, int size);

/*
 * Read key from vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * len: key length
 */
int hdcp_key_read(enum HDCP_KEY_ID id, uint8_t *key, int *len);
```

## 5. .. セリウムのHDMI {#5-hdmi-in-cec}

device/rockchip/common に次の変更を加えます。

TX: ro.hdmi.device_type=4 (再生; ソースは、プレイヤーバックを綴ります).

RX: ro.hdmi.device_type=0 (テレビ).

```text
diff --git a/device.mk b/device.mk
index d600bf1..a5e9ae3 100644
--- a/device.mk
+++ b/device.mk
@@ -699,10 +699,10 @@ endif
 endif


 # hdmi cec
-ifneq ($(filter atv box, $(strip $(TARGET_BOARD_PLATFORM_PRODUCT))), )
+ifneq ($(filter atv box tablet, $(strip $(TARGET_BOARD_PLATFORM_PRODUCT))), )
 PRODUCT_COPY_FILES += \

frameworks/native/data/etc/android.hardware.hdmi.cec.xml:$(TARGET_COPY_OUT_VENDOR
)/etc/permissions/android.hardware.hdmi.cec.xml
-PRODUCT_PROPERTY_OVERRIDES += ro.hdmi.device_type=4
+PRODUCT_PROPERTY_OVERRIDES += ro.hdmi.device_type=0
 PRODUCT_PACKAGES += \
      hdmi_cec.$(TARGET_BOARD_PLATFORM)


+DEVICE_MANIFEST_FILE +=
device/rockchip/common/manifests/android.hardware.tv.cec@1.0-service.xml
 # HDMI CEC HAL
 PRODUCT_PACKAGES += \
diff --git a/manifests/android.hardware.tv.cec@1.0-service.xml
b/manifests/android.hardware.tv.cec@1.0-service.xml
new file mode 100644
index 00000000..5afa59d7
--- /dev/null
+++ b/manifests/android.hardware.tv.cec@1.0-service.xml
@@ -0,0 +1,11 @@
+<manifest version="1.0" type="device">

+  <hal format="hidl">
+     <name>android.hardware.tv.cec</name>
+     <transport>hwbinder</transport>
+     <version>1.0</version>
+     <interface>
+        <name>IHdmiCec</name>
+        <instance>default</instance>
+     </interface>
+  </hal>
+</manifest>
```

## 6. .. APKでHDMIを適応させる {#6-adapting-the-hdmi-in-apk}

### 6.1 APKソースパス {#61-apk-source-paths}

パッケージ/アプリ/テレビ/ partner_support/サンプル: テレビソースのデータサービスを提供します, フレームワークを介してHALとプレビューAPKと相互作用. これは、ブート時に隠れたサービスとして実行し、ランチャーアイコンを持っていません.

パッケージ/アプリ/rkCamera2: フレームワークを介してテレビソースサービスと相互作用プレビューAPK. そのランチャー名は、HdmiInです. 製品開発者は、一般的に、独自のプレビューAPKでそれを置き換えます.

ハードウェア/ロックチップ/tv_input: ドライバーとコマンドを交換するHALコードは、オン/オフストリーム、ホットプラグイベント、解像度の変更をストリームします。

HDMI IN は、ソースで説明されているデフォルトの SDK コードでは無効になっています。次のプロパティを設定して有効にし、上記の APK を含む関連モジュールをビルドします。

```text
vim device/rockchip/rk3588/BoardConfig.mk
BOARD_HDMI_IN_SUPPORT := true
```

BOARD_HDMI_IN_SUPPORT の有効化は、デフォルトでvendor.hwc.enable_sideband_stream_2_mode を構成します。 ソースは l (大文字 L) としてその値を表示します。 ビルド設定に対して意図した値を確認してください。 起動したら、getprop を使用して設定したことを確認します。

### 6.2 HdmiIn プレビュー APK {#62-hdmiin-preview-apk}

MainActivity は TIF プレビューを使用し、Android の TV 入力フレームワークの一部を再利用し、HDMI-to-MIPI および HDMI RX パスをサポートします。カスタム プレビュー APK は標準の TvView ウィジェットを使用する必要があります。 HDMI-to-MIPI ドライバーの構成については、ソース参照の Android 12+ HDMIIN Bridge Chip Developer Guide を参照してください。

```text
String INPUT_ID =
"com.example.partnersupportsampletvinput/.SampleTvInputService/HW0";
Uri channelUri = TvContract.buildChannelUriForPassthroughInput(INPUT_ID);

//tvinput.hdmiin.type取值0为HDMI RX，1为HDMI TO MIPI。需在tune之前设置，不设置默认为HDMI
RX
//SystemProperties.set("tvinput.hdmiin.type", "1");
tvView.tune(INPUT_ID, channelUri);
```

重要:HDMI-to-MIPI で製品が、HDMI RX では、RK3576 や RK3588 などの HDMI RX が DTS で無効になっている製品では、tvinput.hdmiin.type を設定する必要があります。それ以外の場合は TIF は黒い画面を表示し、HDMI-to-MIPI をプレビューできません。 RK3576 例:

```text
device/rockchip/rk3576/device.mk
PRODUCT_PROPERTY_OVERRIDES += \

   tvinput.hdmiin.type=1
```

TIF プレビューでは、vtunnel とvendor.hwc.enable_sideband_stream_2_mode を有効にします。次の DTS は、デフォルト RK3588 EVB1 の vtunnel を有効にします。他の製品に DTS を調整します。

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
index a10dad37f9cf..b3dd3a8bbb19 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -275,6 +275,10 @@ &dp1_in_vp2 {
      status = "okay";
 };

+&rkvtunnel {
+     status = "okay";
+};
+
 /*
 * mipi_dcphy0 needs to be enabled

 * when dsi0 is enabled
diff --git a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
index fa4a7e35099e..e3acf575aefd 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -8,6 +8,10 @@
 #include "rk3588-vccio3-pinctrl.dtsi"

 / {
+     rkvtunnel: rkvtunnel {
+           compatible = "rockchip,video-tunnel";
+           status = "disabled";
+     };
      aliases {
           dp0 = &dp0;

           dp1 = &dp1;
diff --git a/arch/arm64/configs/rockchip_defconfig
b/arch/arm64/configs/rockchip_defconfig
index c742a4cc4fe5..039173d51bbe 100644
--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -684,6 +684,7 @@ CONFIG_ROCKCHIP_MPP_IEP2=y
 CONFIG_ROCKCHIP_MPP_JPGDEC=y
 CONFIG_ROCKCHIP_MPP_AV1DEC=y
 CONFIG_ROCKCHIP_MPP_VDPP=y
+CONFIG_ROCKCHIP_VIDEO_TUNNEL=y
 CONFIG_SOUND=y
 CONFIG_SND=y

 CONFIG_SND_DYNAMIC_MINORS=y
```

重要: TIF は 5 つの回転緩衝を要求します。 3840x2160 BGR888、RGB888 または NV24 の理論的な CMA サイズは 3840 * 2160 * 3 * 5 = 121500KB ≈ 119M です。 システムはまた CMA を消費し、片付けはより多くの、例えば 256M のための割り当てることができます。予約された記憶を高めるためにセクション 2.3.2 を見て下さい。

次の例では、logcat が cma: メモリ不足を報告し、割り当てられた CMA バッファを読み取ると 5 つ未満であることが示されています。これは、予約された CMA メモリが不十分であることを示します。

```text
rk3588_u:/ # cat /d/dma_buf/bufinfo | grep cma
24883200   00000002   00080007    00000002    cma  00000416

   cma
24883200   00000002   00080007    00000002    cma  00000415
   cma
24883200   00000002   00080007    00000002    cma  00000414
   cma
24883200   00000002   00080007    00000002    cma  00000413
   cma
rk3588_u:/ #

W tv_input_Sideband: dequeueBuffer 259 do allocateBuffer
I android.hardware.graphics.allocator-V1-service: alloc_format: FMT:0x113,MOD:0
I android.hardware.graphics.allocator-V1-service: mali_gralloc_adjust_dimensions:
alloc_format=FMT:0x113,MOD:0 usage=0x11000000a0000833 alloc_width=3840,

alloc_height=2160
D cma  : __cma_alloc(cma 00000000a43238b2, count 6075, align 8)
E cma  : __cma_alloc: cma: alloc failed, req-size: 6075 pages, ret: -12
I cma  : number of available pages:
1@543+1@575+4@588+2@598+2@606+2@638+2@1694+2@1726+2@1758+2@1766+2@1774+2@1782+2@1
790+2@1798+2@1806+2@1814+2@1822+2@1830+2@1838+2@1846+2@1854+2@1862+2@1870+2@1878+

2@1886+2@1894+2@1902+2@1910+2@1918+2@1926+2@1934+2@1942+2@1950+2@1958+2@1966+2@19
74+2@1982+2@1990+2@1998+2@2006+2@2014+2@2022+2@2030+2@2038+2@2046+2@2054+2@2062+2
@2070+2@2078+2@2086+2@2094+2@2102+2@2110+2@2118+2@2126+2@2134+2@2142+2@2150+2@215
8+2@2166+2@2174+2@2182+114@2190+69@8379+69@14523+69@20667+5957@26811=> 6402 free
of 32768 total pages
D cma  : __cma_alloc(): returned 0000000000000000
E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: cma: Out of memory
E DMABUFHEAPS: No ion heap of name cma exists
E DMABUFHEAPS: No ion heap of name cma exists
E android.hardware.graphics.allocator-V1-service: libdmabufheap allocation failed
for cma heap
E android.hardware.graphics.allocator-V1-service: buffer allocation failed: Out

of memory
E android.hardware.graphics.allocator-V1-service: buffer allocation failed: Out
of memory
E GraphicBufferAllocator: Failed to allocate (3840 x 2160) layerCount 1 format 40
usage 11000000a0000833: 1
```

RockchipCamera2 はカメラ プレビューを使用し、HDMI-to-MIPI と HDMI RX の両方をサポートします。通常、アプリアイコンをタップするとMainActivityが起動します。カメラ パイプラインを使用するには、まず次のプロパティで HDMI IN カメラ サポートを有効にします。

```text
vim device/rockchip/rk3588/BoardConfig.mk
CAMERA_SUPPORT_HDMI := true
```

また、persist.sys.hdmiinmode を 2 に設定します。HdmiIn をタップすると、カメラベースのプレビュー用に RockchipCamera2 が起動します。システムのカメラアプリも使用できます。

### 6.3 TIF とカメラのプレビュー {#63-tif-versus-camera-preview}

|  | TIF | カメラ |
| --- | --- | --- |
| 利点 | 低遅延 | アプリは後処理用のプレビュー データを取得できます |
| 短所 | 画面回転、分割画面、ピクチャインピクチャ、または独立したディスプレイはありません。アプリはプレビュー バッファーを取得できません。 screencap スクリーンショットはサポートされていません | TIFよりも遅延が長い |

(1) TIF は、画像の画像処理をサポートしていません。カメラに切り替えて使用してください。MainActivity TIF の例では、どこからでもタップして、カメラの画像の画像処理に切り替えるダイアログで PIP を選択します。 CAMERA_SUPPORT_HDMI := 既にカメラプレビューパスを有効にする必要があります。

(2) TIF は、Google の標準 MediaProjectionManager で作成された仮想ディスプレイを介した録画とスクリーンショットをサポートします。 screenrecord コマンドもサポートされています。

これらの記録/スクリーンショット機能、または ADB を介した PC へのミラーリングについては、次のプロパティを構成します。

```text
vim device/rockchip/rk3588/device.mk
PRODUCT_PROPERTY_OVERRIDES += debug.sf.enable_hwc_vds=true
```

デバイスの下の製品ディレクトリが上書きされている場合は、その製品のディレクトリ内の設定を適用します。起動後、ADB を通じて `getprop debug.sf.enable_hwc_vds` を実行し、true が返されることを確認します。 (3) TIF は、ボリュームと電源のショートカット スクリーンショットを含む、ADB スクリーンキャップを使用したスクリーンショットをサポートしていません。 (2) で説明した MediaProjectionManager 仮想表示メソッドを使用します。

## 7. . ドライバーデバッグ {#7-driver-debugging}

### 7.1 デバッグツールの入手 {#71-obtaining-debugging-tools}

デバッグには v4l2-ctl が必要です。ソースによって記述されている SDK には、ファームウェアを構築するときに自動的に SDK が組み込まれます。その SDK ディレクトリは次のとおりです。

```text
hardware/rockchip/camera/etc/tools/
```

### 7.2 デバッグコマンドの例 {#72-debugging-command-examples}

問題を診断するときにデバッグ ログを有効にします。ロギングセクションを参照してください。

#### 7.2.1 HDMIRX ビデオノードのリスト {#721-listing-hdmirx-video-nodes}

```text
grep -H hdmirx /sys/class/video4linux/video*/name
```

#### 7.2.2 rk_hdmirx装置を見つける {#722-finding-the-rk_hdmirx-device}

v4l2-ctl -d を使用して、ビデオノードと -D を選択して、その情報を表示します。 ドライバー名をチェックして、rk_hdmirx デバイスを識別します。

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 -D
Driver Info:

      Driver name : rk_hdmirx
      Card type   : rk_hdmirx
      Bus info    : fdee0000.hdmirx-controller
      Driver version : 5.10.66
      Capabilities : 0x84201000
           Video Capture Multiplanar
           Streaming
           Extended Pix Format
           Device Capabilities
      Device Caps : 0x04201000
           Video Capture Multiplanar
           Streaming
Extended Pix Format
```

#### 7.2.3 保存されたドライバータイミングの取得 {#723-retrieving-stored-driver-timings}

デバイスが信号にロックしたときに保存されたタイミングを取得します。

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 --get-dv-timings
DV timings:

      Active width: 3840
      Active height: 2160
      Total width: 4400
      Total height: 2250
      Frame format: progressive
      Polarities: -vsync -hsync
      Pixelclock: 594024000 Hz (60.00 frames per second)
      Horizontal frontporch: 172
      Horizontal sync: 92
      Horizontal backporch: 296
      Vertical frontporch: 8
      Vertical sync: 10
      Vertical backporch: 72

      Standards:
      Flags:
```

#### 7.2.4 リアルタイムでのタイミングのクエリ {#724-querying-timings-in-real-time}

HDMI RX レジスタからタイミングを直接読み取ります。

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 --query-dv-timings
      Active width: 3840
      Active height: 2160

      Total width: 4400
      Total height: 2250
      Frame format: progressive
      Polarities: -vsync -hsync
      Pixelclock: 594024000 Hz (60.00 frames per second)
      Horizontal frontporch: 172
      Horizontal sync: 92
      Horizontal backporch: 296
      Vertical frontporch: 8
      Vertical sync: 10
      Vertical backporch: 72
      Standards:

      Flags:
```

query-dv-timings がデバッグ レベル 2 で実行されると、次の例のように、dmesg は詳細なタイミング、ピクセル形式、色深度、および TMDS クロック情報を表示します。

```text
[16750.029542][ T2247] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
YUV422
[16750.029581][ T2247] fdee0000.hdmirx-controller: hdmirx_get_colordepth:

color_depth: 24, reg_val:4
[16750.029592][ T2247] fdee0000.hdmirx-controller: get timings from dma
[16750.029602][ T2247] fdee0000.hdmirx-controller: act:3840x2160,
total:4400x2250, fps:60, pixclk:594024000
[16750.029610][ T2247] fdee0000.hdmirx-controller: hfp:172, hs:92, hbp:296,
vfp:8, vs:10, vbp:72
[16750.029618][ T2247] fdee0000.hdmirx-controller: tmds_clk:594024000
[16750.029626][ T2247] fdee0000.hdmirx-controller: interlace:0, fmt:1, vic:127,
color:24, mode:hdmi
[16750.029633][ T2247] fdee0000.hdmirx-controller: deframer_st:0x11
[16750.029643][ T2247] fdee0000.hdmirx-controller: query_dv_timings:
3840x2160p60.00 (4400x2250)
```

#### 7.2.5 解像度と画像フォーマットの問い合わせ {#725-querying-resolution-and-image-format}

現在の解像度と画像形式をクエリします。

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 --get-fmt-video
Format Video Capture Multiplanar:

      Width/Height : 3840/2160
      Pixel Format : 'NV16'
      Field        : None
      Number of planes : 1
      Flags        : premultiplied-alpha, 000000fe
      Colorspace   : Unknown (1025fcdc)
      Transfer Function : Unknown (00000020)
      YCbCr Encoding : Unknown (000000ff)
      Quantization : Default
      Plane 0      :
        Bytes per Line : 3840
        Size Image : 16588800
```

#### 7.2.6 画像ストリームの開始 {#726-starting-the-image-stream}

実際のセットアップに適したビデオ ノード、解像度、ピクセル形式でストリーミングを開始します。

```text
v4l2-ctl --verbose -d /dev/video17 \
--set-fmt-video=width=3840,height=2160,pixelformat='NV16' \
--stream-mmap=4
```

フォーマットのマッピング: RGB888 -&gt; 'RGB3'、YUV422 -&gt; 'NV16'、YUV420 -&gt; 'NV12'、YUV444 -&gt; 'NV24'。

#### 7.2.7 画像ファイルのキャプチャ {#727-capturing-an-image-file}

イメージ ファイルをデバイスに保存し、adb pull を使用して PC に取得し、7yuv や YUView などのツールを使用して検査します。

```text
v4l2-ctl --verbose -d /dev/video17 \
--set-fmt-video=width=3840,height=2160,pixelformat='NV16' \
--stream-mmap=4 --stream-skip=3 \

--stream-to=/data/4k60_nv16.yuv \
--stream-count=5 --stream-poll
```

#### 7.2.8 通常のストリーミングログ {#728-normal-streaming-log}

受付が正常に機能している場合は、ログはフレームレートを報告します。 ソース例:

```text
VIDIOC_QUERYCAP: ok
VIDIOC_G_FMT: ok
VIDIOC_S_FMT: ok

Format Video Capture Multiplanar:
      Width/Height : 3840/2160
      Pixel Format : 'NV16'
      Field        : None
      Number of planes : 1
      Flags        : premultiplied-alpha, 000000fe
      Colorspace   : Unknown (1025fcdc)
      Transfer Function : Unknown (00000020)
      YCbCr Encoding : Unknown (000000ff)
      Quantization : Default
      Plane 0      :
        Bytes per Line : 3840
        Size Image : 16588800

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
idx: 0 seq: 0 bytesused: 16588800 ts: 103.172405

idx: 1 seq: 1 bytesused: 16588800 ts: 103.189072 delta: 16.667 ms
idx: 2 seq: 2 bytesused: 16588800 ts: 103.205738 delta: 16.666 ms
idx: 3 seq: 3 bytesused: 16588800 ts: 103.222404 delta: 16.666 ms
idx: 0 seq: 4 bytesused: 16588800 ts: 103.239070 delta: 16.666 ms fps: 60.00
idx: 1 seq: 5 bytesused: 16588800 ts: 103.255736 delta: 16.666 ms fps: 60.00
idx: 2 seq: 6 bytesused: 16588800 ts: 103.272402 delta: 16.666 ms fps: 60.00
```

## 8. . トラブルシューティング {#8-troubleshooting}

### 8.1 ロギングの有効化 {#81-enabling-logging}

次のコマンドを使用して、HDMI RX ドライバーのデバッグ レベルを 0 から 3 に設定します。

```text
echo 2 > /sys/module/rockchip_hdmirx/parameters/debug
dmesg -n 8
```

電源オンとブートからログをログにするには、ソースコードを変更し、関連するカーネルコンポーネントを再構築/フラッシュする推奨ソースです。 参照パッチ:

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index c763a9558169..bd7f3effb45a 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -34,7 +34,7 @@
 #include "rk_hdmirx_cec.h"

static struct class *hdmirx_class;
-static int debug;
+static int debug = 2;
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

注: デバッグ レベル 3 は、大量の出力が生成されるため、通常は推奨されません。

### 8.2 ioによるレジスタの読み書き {#82-reading-and-writing-registers-with-io}

io ツールは HDMI RX レジスタにアクセスできます。次のカーネル構成を有効にします。

```text
CONFIG_DEVMEM=y
```

io を使用した登録クエリの例:

```text
// 通过以下命令可查看io使用帮忙：
io -h


rk3588_s:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 80008000 00008000
```

### 8.3 HDMI RXステータスの問い合わせ {#83-querying-hdmi-rx-status}

信号ロック、画像フォーマット、タイミング、ピクセル クロックを含む現在の HDMI RX ステータスをクエリします。

```text
rk3588_s:/ # cat /d/hdmirx/status
status: plugin

Clk-Ch:Lock Ch0:Lock   Ch1:Lock    Ch2:Lock
Ch0-Err:0  Ch1-Err:0   Ch2-Err:0
Color Format: YUV422         Store Format: YUV422 (8 bit)
Mode: 3840x2160p60 (4400x2250) hfp:172 hs:92 hbp:296 vfp:8 vs:10
vbp:72
Pixel Clk: 594024000
```

HDMI RX コントローラ レジスタをクエリします。

```text
rk3588_s:/ # cat /d/hdmirx/ctrl

--------------------hdmirx ctrl--------------------

00000000: 48515258 30313130 6c753031 01000310
00000010: Reserved 31353138 30333039 32303231
00000020: WO...... 00211f01 198b7b25
00000040: WO...... 00001001 00000000
00000050: 00000001
...
---------------------------------------------------
```

HDMI RX PHY レジスタをクエリします。

```text
rk3588_s:/ # cat /d/hdmirx/phy

--------------------hdmirx phy---------------------

0000004f: 01000000
0000100f: 01000000
0000110f: 01000000
0000120f: 01000000
0000130f: 01000000
0000104a: 01002600
...
---------------------------------------------------
```

表示層情報をクエリします。

```text
rk3588_s:/ # cat /d/dri/0/summary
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
   Esmart3-win0: ACTIVE //HDMI-IN预览图层
      win_id: 11
      format: RG24 little-endian (0x34324752) SDR[0] color_space[0]
glb_alpha[0xff]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]

      zpos: 0
      src: pos[0, 0] rect[1920 x 1080]
      dst: pos[0, 0] rect[1080 x 1920]
      buf[0]: addr: 0x00000000f070a000 pitch: 5760 offset: 0
   Cluster3-win0: ACTIVE
      win_id: 6
      format: AB24 little-endian (0x34324241)[AFBC] SDR[0] color_space[0]
glb_alpha[0xff]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 1
      src: pos[0, 0] rect[1080 x 1920]
      dst: pos[0, 0] rect[1080 x 1920]

      buf[0]: addr: 0x00000000ef903000 pitch: 4352 offset: 0
```

### 8.4 HDMI IN 信号がロックしない {#84-hdmi-in-signal-does-not-lock}

HDMI IN がロックできない場合のログの例:

```text
[ 285.949990][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal not lock, tmds_clk_ratio:0
```

診断手順:

HDMIIRX_DET_Lを測定し、HDMIが差し込み、削除されたときにそのレベルが回路設計と変更に一致していることを確認してください。

HDMI コネクタでは、HDMI が差し込み、取り外されたときに落ちるときに HDMI_RX_HPD_PORT が上昇していることを確認します。

HDMI が接続されている状態で、オシロスコープを使用して正常な TMDS 出力を確認します。

成功するSCDC通信のログを確認してください。 tmds_clk_ratioが340Mを超えると1つである必要があるというソースの状態です。 ソースがピクセルクロック594Mで4K60を出力した場合、ログはtmds_clk_ratio:0、SCDC通信が失敗しました。 HDMI DDC通信や再試行錯誤を調べます。

レジスタステータスのクエリ:

```text
console:/ # io -4 0xfdee0050
fdee0150: 00000001 // bit0：1表示HPD拉高，0表示HPD拉低


// 0x0594：bit[3:0]表示scdc_ch2locked、scdc_ch1locked、scdc_ch0locked、
scdc_clockdetected；
// 0x0598：bit[31]:scdc_err_det1_valid，bit[15]:scdc_err_det0_valid，低bit为误码数量
统计；
// 0x059c：bit[31]:scdc_erdet_lane0_valid，bit[15]:scdc_err_det2_valid，低bit为误码
数量统计；
console:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 80008000 00008000 // 正常锁定时的值
```

ホットプラグ後にデバイスが断続的にのみロックする場合は、ロック待機タイムアウトを増やして、ロックが完了できるかどうかを確認してください。

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index 39e4e15a6e17..a612fe30bda4 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -1264,7 +1264,7 @@ static int hdmirx_wait_lock_and_get_timing(struct
rk_hdmirx_dev *hdmirx_dev)
      u32 mu_status, scdc_status, dma_st10, cmu_st;
      struct v4l2_device *v4l2_dev = &hdmirx_dev->v4l2_dev;

-     for (i = 0; i < 300; i++) {
+     for (i = 0; i < 600; i++) {
           mu_status = hdmirx_readl(hdmirx_dev, MAINUNIT_STATUS);
           scdc_status = hdmirx_readl(hdmirx_dev, SCDC_REGBANK_STATUS3);
           dma_st10 = hdmirx_readl(hdmirx_dev, DMA_STATUS10);
@@ -1283,7 +1283,7 @@ static int hdmirx_wait_lock_and_get_timing(struct

rk_hdmirx_dev *hdmirx_dev)
           hdmirx_tmds_clk_ratio_config(hdmirx_dev);
      }

-     if (i == 300) {
+     if (i == 600) {
           v4l2_err(v4l2_dev, "%s signal not lock, tmds_clk_ratio:%d\n",
                       __func__, hdmirx_dev->tmds_clk_ratio);
           v4l2_err(v4l2_dev, "%s mu_st:%#x, scdc_st:%#x, dma_st10:%#x\n",
```

解像度変更後にデバイスが頻繁にロックに失敗する場合は、HPD を上げる前に遅延を追加して、それが改善するかどうかを確認してください。

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index 8183485a6e4c..27b900e90501 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -2768,6 +2768,7 @@ static void hdmirx_delayed_work_res_change(struct
work_struct *work)
           hdmirx_submodule_init(hdmirx_dev);
           hdmirx_update_bits(hdmirx_dev, SCDC_CONFIG, POWERPROVIDED,
                             POWERPROVIDED);
+          msleep(300);
           hdmirx_hpd_ctrl(hdmirx_dev, true);
           hdmirx_phy_config(hdmirx_dev);
           hdmirx_audio_setup(hdmirx_dev);
```

一部の信号発生器または信号源の信号品質が低い場合があります。その後、HDMI RX は個々のチャネルで高いエラー数を検出し、ロックできなくなります。レジスタ 0xfdee0594 ～ 0xfdee059c を読み取り、エラーをチェックします。

```text
rk3588_s:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 80008000 00008000 //正常数值


rk3588_s:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 804c8001 00008aff //检测到误码，分别对应ch1、ch0、ch2统计的误
码总数
```

1 つのチャネルのエラーによってロックが妨げられる場合、ソースは互換性を向上させるためにドライバーの内部エラー チェックを無効にする次の方法を提供します。これは診断上の回避策であり、信号が仕様を満たしていることを証明するものではありません。

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c

index 606a08cd00505..6236196991c2a 100755
--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -1416,11 +1416,7 @@ static void hdmirx_controller_init(struct rk_hdmirx_dev
*hdmirx_dev)
                   CED_GBCHECKEN_QST |
                   CED_CTRLCHECKEN_QST |
                   CED_CHLOCKMAXER_QST_MASK,
-                  CED_VIDDATACHECKEN_QST|
-                  // CED_DATAISCHECKEN_QST |
-                  CED_GBCHECKEN_QST |
-                  CED_CTRLCHECKEN_QST |

-                  CED_CHLOCKMAXER_QST(0x10));
+                  0);
 }

 static void hdmirx_format_change(struct rk_hdmirx_dev *hdmirx_dev)
```

### 8.5 画像が表示されない、または黒い画面が表示される {#85-no-image-or-black-screen}

HDMI IN で画像が表示されない問題は、ドライバーの障害と上位層/アプリケーションの障害の 2 つのカテゴリに分類されます。以下は基本的な診断シーケンスです。

ドライバーは次のことをチェックします。

(1) カーネル ログで信号ロックと正しい解像度を確認します。スイッチを使用している場合は、スイッチもロックされ、正常に出力されることを確認してください。ホットプラグ ログの例を参照してください。

(2) すべてのチャンネルがロックされており、解像度がソースと一致しているかどうかを確認します: `cat /d/hdmirx/status`。

(3) ログまたはレジスタを使用してストリームオンを確認します。ソースは、`io -4 0xfdee4414` によって読み取られた値のビット 1 を、通常のストリームオンを示すものとして参照します。ドライバーに対して正確なビット状態を検証します。

(4) ログレベル 3 を設定し、フレームデータをチェックします。ログエントリは半フレームごとに出力されます。

上位層のチェック:

(1) 問題が発生したおおよその時間を記録する実行日。

(2) `cat /d/dri/0/summary` で表示レイヤーを検査します。

(3) `dumpsys SurfaceFlinger` を実行します。

(4) logcat の出力を保存します。

(5) (2)でストリーミングと表示レイヤーを確認したら、以下のコマンドで画像をキャプチャします。

```text
android12：
rm -rf data/system/dumpimage

mkdir data/system/dumpimage
chmod 777 data/system/dumpimage
setprop vendor.hdmiin.debug.dump 1
setprop vendor.hdmiin.debug.dumpnum 5
1s后立⻢
setprop vendor.hdmiin.debug.dumpnum 0
2s后立⻢
setprop vendor.hdmiin.debug.dump 0

android13：
rm -rf data/system/dumpimage
mkdir data/system/dumpimage
chmod 777 data/system/dumpimage

setprop vendor.tvinput.debug.dump 1
setprop vendor.tvinput.debug.dumpnum 10
半s后立⻢
setprop vendor.tvinput.debug.dumpnum 0
等个2s后
setprop vendor.tvinput.debug.dump 0
```

data/system/dumpimage の下にあるファイルを確認し、そのディレクトリをアーカイブし、診断用にアーカイブを提供します。ファイルが表示されない場合は、SELinux が原因である可能性があります。ソースでは、setenforce 0 に続いてコマンドを繰り返すことを提案しています。このような寛容モードのテストは、運用セキュリティ構成としてではなく、制御されたデバッグ環境でのみ使用してください。

(6) 障害状態を保持し、無関係なアクションを避け、上記の情報を提供します。サポートにすぐに連絡できず、デバイスがその状態を維持できない場合、次の緊急コマンドは 10 秒間の情報を取得します。以前の情報、特に logcat を保存した後にのみ実行してください。logcat -c が実行され、以前のログが削除されます。情報筋は、必要な場合を除いてこの手順を避け、最初にサポートに連絡することをアドバイスしています。

```text
setprop vendor.tvinput.debug.level 3
logcat -c
logcat

抓10s
setprop vendor.tvinput.debug.level 0
```

特殊なケース: ストリーミングおよびキャプチャされた画像は正常ですが、ディスプレイが黒になります。 AVMUTE がアクティブになっている可能性があります。次のコマンドで診断します。

(1) AVMUTE ステータス ビットを確認します。

```text
io -4 0xfdee4458 //bit25 avmute statue
io -4 0xfdee1030 //bit 0 GCP Set_AVMUTE bit4 GCP Clear_AVMUTE
```

(2) AVMUTE カラーを変更して確認します。デフォルトは黒です:

```text
io -4 0xfdee0430 0xff00 //设置RGB格式avmute为红色,yuv格式为其他颜色，若变色说明是
avmute导致。
```

一部の Web ページまたは広告では HDCP 暗号化が使用されます。シンクが HDCP を有効にしていない場合、AVMUTE が発生する可能性があります。

### 8.6 不安定な信号とロックの喪失 {#86-unstable-signal-and-loss-of-lock}

一部のソースでは、プレビュー中に断続的に黒く点滅する場合や、ログにロック/解決の試みとその後のストリーミングの失敗が繰り返し示される場合があります。情報源は、信号発生器、TV ボックス、DVD プレーヤーについてこれを報告しています。考えられる原因は次のとおりです。ロック喪失ログの例を参照してください。

ソースは HDCP で暗号化しますが、シンクは HDCP を有効にしていないため、ロックが防止されます。

一般的な HDCP 暗号化ソースには、Apple コンピュータ、DVD プレーヤー、TV ボックスなどがあります。

低品質のケーブルや過度に長いケーブル、またはコネクタが緩んでいると、SoC での HDMI 信号が非準拠になる可能性があります。

ケーブルを交換し、安定性をテストして、特定のケーブルのみが故障するかどうかを判断します。

上流のスイッチの過度の駆動強度またはスイングにより、PCB トレースで反射が発生する可能性があります。

スイッチのベンダーと調整して、スイッチの駆動強度、スイング、終端を適切に調整します。

割り込み設定が敏感すぎると、信号の変化が検出されたときに切断/再試行がトリガーされる可能性があります。

プレビューを閉じて、どの割り込みがトリガーされたかを調べて、それを無効にすることで動作が変わるかどうかを確認します。情報源では、Redmine を介して調整されたデバッグを推奨しています。

ソース出力は、最初の期間は不安定になる可能性があります。

遅延を追加し、信号が安定した後でのみ解像度を報告します。

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index a69f8f6bd577..ede8d91f06dc 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -1674,7 +1675,7 @@ static int hdmirx_wait_lock_and_get_timing(struct
rk_hdmirx_dev *hdmirx_dev)
      }

      hdmirx_reset_dma(hdmirx_dev);
-     usleep_range(200*1000, 200*1010);
+     usleep_range(500*1000, 500*1010);
      hdmirx_format_change(hdmirx_dev);

      return 0;
```

### 8.7 ソース解像度の変更が失敗する {#87-source-resolution-change-fails}

この情報源は、中国国内のオペレーティング システムを使用する Apple コンピュータ、NVIDIA グラフィックス カード、および一部のラップトップでこれを報告しています。解像度の変更中、ドライバーは通常、再接続するために HPD を下げてから上げます。ソースデバイスはこれをシンクの削除と解釈し、変更をキャンセルする可能性があります。 HPD を GPIO として構成し、解像度が変更されても HPD が高い状態を維持できるようにします。

Redmine: rk3588_hdmirx_config_hpd_as_gpio_config_scdc_pwr_asap_230513.patch で対応するパッチをリクエストします。

### 8.8 不正な TMDSCLK 測定 {#88-incorrect-tmdsclk-measurement}

これは 4K@60 RGB 入力で一般的に報告されます。ソースは 594M で TMDSCLK を供給しますが、ドライバーの測定値は 148.5M であり、不正確なフレーム レートとオーディオ サンプル レートが生成されます。 TMDSCLK エラー ログを参照してください。

Redmine: rk3588_a12_hdmirx_patch_fps_err_0714.patch でパッチをリクエストします。

### 8.9 特殊なソースシナリオで黒が点滅する {#89-black-flashes-in-special-source-scenarios}

Youku やソースのスペル ブリブリなどの特定の Web ページを開いたり、ウィンドウのサイズを変更したりすると、信号が変化したりエラーが増加したりして、間接的に中断やロックの喪失が発生する可能性があります。

(1) 割り込みにより再接続がトリガーされます。プレビューを閉じてログ内の割り込みを特定し、その割り込みを無効にすることで問題が解決するかどうかを確認します。情報源は Redmine の問題を送信することを推奨しています。

(2) エラーの増加によりロックが失われます。信号がロックされないセクションで説明されているように、エラー チェックを無効にします。

## 9. . 典型的なログ {#9-typical-logs}

通常はデバッグ レベル 2 を設定して関連する dmesg 出力を取得するか、ロギング セクションで説明されているようにコードを変更します。

### 9.1 ホットプラグログ {#91-hot-plug-log}

```text
// 检测到拔出动作
[29830.165185][ T2655] fdee0000.hdmirx-controller: hdmirx_delayed_work_hotplug:
plugin:0

// 关闭中断
[29830.165203][ T2655] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
disable
// 拉低HPD
[29830.165211][ T2655] fdee0000.hdmirx-controller: hdmirx_hpd_ctrl: disable,
hpd_trigger_level:1
[29830.177109][ T598] fdee0000.hdmirx-controller: hdmirx_query_dv_timings port
has no link!
...
// 检测到插入动作
[29843.128833][ T2655] fdee0000.hdmirx-controller: hdmirx_delayed_work_hotplug:
plugin:1

// 拉高hpd
[29843.139653][ T2655] fdee0000.hdmirx-controller: hdmirx_hpd_ctrl: enable,
hpd_trigger_level:1
...
[29843.247796][ T2655] fdee0000.hdmirx-controller: wait_reg_bit_status: i:0,
time: 10ms
[29843.286353][ T2655] fdee0000.hdmirx-controller: wait_reg_bit_status: i:38,
time: 50ms
[29843.286373][ T2655] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_audio_interrupts_setup: 1
// HDMI信号锁定
[29843.703996][ T2655] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal lock ok, i:54!

...
// 图像格式
[30098.978794][ T2655] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
YUV422
[30098.978803][ T2655] fdee0000.hdmirx-controller: hdmirx_get_colordepth:
color_depth: 24, reg_val:4
// 详细分辨率timing
[30098.978813][ T2655] fdee0000.hdmirx-controller: get timings from ctrl
[30098.978819][ T2655] fdee0000.hdmirx-controller: act:1920x1080,
total:2200x1125, fps:60, pixclk:148500000
[30098.978825][ T2655] fdee0000.hdmirx-controller: hfp:84, hs:48, hbp:148, vfp:4,
vs:5, vbp:36

// TMDS CLK
[30098.978829][ T2655] fdee0000.hdmirx-controller: tmds_clk:148500000
[30098.978835][ T2655] fdee0000.hdmirx-controller: interlace:0, fmt:1, vic:127,
color:24, mode:hdmi
[30098.978840][ T2655] fdee0000.hdmirx-controller: deframer_st:0x11
...
// 上报分辨率变化事件
[30099.023034][ T2655] fdee0000.hdmirx-controller: hdmirx_format_change: New
format: 1920x1080p60.00 (2200x1125)
[30099.023039][ T2655] fdee0000.hdmirx-controller: hdmirx_format_change: queue
res_chg_event
```

### 9.2 解像度変更ログ {#92-resolution-change-log}

```text
// 信号变化，检测到数据误码中断
[ 312.662740][ C4] fdee0000.hdmirx-controller: avpunit_0_int_handler:
avp0_st:0x700000

[ 312.662750][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
// TMDS信号变化中断
[ 312.662756][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 312.662760][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 312.688916][ T196] fdee0000.hdmirx-controller: hdmirx_delayed_work_audio: no
supported fs(0), cur_state 0
[ 312.688928][ T196] rk_hdmirx fdee0000.hdmirx-controller: audio off
// 进入切换分辨率流程，当前HDMI状态为插入
[ 312.723309][ T196] fdee0000.hdmirx-controller:
hdmirx_delayed_work_res_change: plugin:1

[ 312.723316][ T196] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
disable
[ 312.724986][ C4] fdee0000.hdmirx-controller: mu0_st:0x4000000
[ 312.724991][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
// 相关配置完成后拉高HPD
[ 312.725000][ T196] fdee0000.hdmirx-controller: hdmirx_hpd_ctrl: enable,
hpd_trigger_level:1
...
// 信号锁定
fdee0000.hdmirx-controller: hdmirx_wait_lock_and_get_timing signal lock ok, i:2!
...
// 获取新的分辨率，图像格式等

[ 312.849040][ T196] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
YUV420
[ 312.849049][ T196] fdee0000.hdmirx-controller: hdmirx_get_colordepth:
color_depth: 24, reg_val:4
[ 312.849056][ T196] fdee0000.hdmirx-controller: get timings from ctrl
[ 312.849060][ T196] fdee0000.hdmirx-controller: act:3840x2160,
total:4400x2250, fps:60, pixclk:296996000
[ 312.849064][ T196] fdee0000.hdmirx-controller: hfp:84, hs:48, hbp:148, vfp:8,
vs:10, vbp:72
[ 312.849067][ T196] fdee0000.hdmirx-controller: tmds_clk:296996000
[ 312.849070][ T196] fdee0000.hdmirx-controller: interlace:0, fmt:3, vic:127,
color:24, mode:hdmi
```

### 9.3 信号ロック解除エラーログ {#93-signal-unlocked-error-log}

```text
// 信号未锁定
[ 285.949990][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal not lock, tmds_clk_ratio:0

[ 285.950011][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing mu_st:0x0, scdc_st:0x0, dma_st10:0x10
...
// 读取到错误的分辨率
[ 257.222739][ T193] fdee0000.hdmirx-controller: get timings from dma
[ 257.222744][ T193] fdee0000.hdmirx-controller: act:39024x0, total:17732x1,
fps:8375, pixclk:148500000
[ 257.222749][ T193] fdee0000.hdmirx-controller: hfp:4294904560, hs:184,
hbp:41260, vfp:1, vs:0, vbp:0
[ 257.222753][ T193] fdee0000.hdmirx-controller: tmds_clk:148500000
[ 257.222758][ T193] fdee0000.hdmirx-controller: interlace:0, fmt:0, vic:127,
color:24, mode:dvi

// 连续读取到错误分辨率
[ 257.254994][ T193] fdee0000.hdmirx-controller: hdmirx_try_to_get_timings: res
not stable!
```

### 9.4 ドライバーストリームオン/オフログ {#94-driver-stream-onoff-log}

```text
// 开流使能dma，获取到30帧数据打印
[ 2360.096789][ T473] fdee0000.hdmirx-controller: hdmirx_start_streaming:
start_stream cur_buf y_addr:0x10700000, uv_addr:0x10700000

[ 2360.096813][ T473] fdee0000.hdmirx-controller: hdmirx_start_streaming: enable
dma
[ 2360.689582][ T205] fdee0000.hdmirx-controller: rcv frames
...
// 关流
[ 2475.818301][ T473] fdee0000.hdmirx-controller: stream start stopping
[ 2475.818575][ T205] fdee0000.hdmirx-controller: hdmirx_dma_irq_handler: stop
stream!
[ 2475.818613][ T473] fdee0000.hdmirx-controller: stream stopping finished
```

### 9.5 HDMI IN ストリーム出力 {#95-hdmi-in-stream-output}

```text
// 查看数据流打印需要将log等级开到3，每隔半帧打印一句log，打印如下：
[ 2778.207227][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080

[ 2778.215891][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.223889][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.232559][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.240557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.249222][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.257226][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.265887][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.273887][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.282557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
```

### 9.6 信号ロック解除エラーログ {#96-signal-unlocked-error-log}

```text
// 信号未锁定
[ 285.949990][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal not lock, tmds_clk_ratio:0

[ 285.950011][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing mu_st:0x0, scdc_st:0x0, dma_st10:0x10
...
// 读取到错误的分辨率
[ 257.222739][ T193] fdee0000.hdmirx-controller: get timings from dma
[ 257.222744][ T193] fdee0000.hdmirx-controller: act:39024x0, total:17732x1,
fps:8375, pixclk:148500000
[ 257.222749][ T193] fdee0000.hdmirx-controller: hfp:4294904560, hs:184,
hbp:41260, vfp:1, vs:0, vbp:0
[ 257.222753][ T193] fdee0000.hdmirx-controller: tmds_clk:148500000
[ 257.222758][ T193] fdee0000.hdmirx-controller: interlace:0, fmt:0, vic:127,
color:24, mode:dvi

// 连续读取到错误分辨率
[ 257.254994][ T193] fdee0000.hdmirx-controller: hdmirx_try_to_get_timings: res
not stable!
```

### 9.7 ロック成功後のロックの喪失 {#97-loss-of-lock-after-successful-locking}

```text
// 驱动开流
[140.628993][ T1525] fdee0000.hdmirx-controller: hdmirx_start_streaming:
start_stream cur_buf y_addr:0x10b00000, uv_addr:0x10b00000

[140.629009][ T1525] fdee0000.hdmirx-controller: hdmirx_start_streaming: enable
dma
[140.632067][ T198] fdee0000.hdmirx-controller: line_flag_int_handler: last have
no dma_idle_irq
[141.223426][ T198] fdee0000.hdmirx-controller: rcv frames
// 预览3s后检测到信号变化
[144.955132][ C4] fdee0000.hdmirx-controller: mu0_st:0xc0000000
[144.955142][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
[144.955173][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[144.955179][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler: en_fiq
[144.958942][ T1525] fdee0000.hdmirx-controller: stream start stopping
...

// 锁定后报TMDSVALID_STABLE_CHG、TMDSQPCLK_LOCKED_CHG、TMDSQPCLK_OFF_CHG、AVP1中断
[ 176.865529][ T55] fdee0000.hdmirx-controller: hdmirx_format_change: New
format: 1920x1200p59.99 (2592x1242)
[ 176.873290][ T55] fdee0000.hdmirx-controller: hdmirx_format_change: queue
res_chg_event
[ 176.873311][ T55] fdee0000.hdmirx-controller: hdmirx_set_ddr_store_fmt:
pix_fmt: RGB888, DMA_CONFIG1:0x12000001
[ 176.873317][ T55] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
enable
[ 176.873355][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler: hdmi
irq not handled!
[ 176.873358][ C4] fdee0000.hdmirx-controller: avp0:0x0, avp1:0x0, mu0:0x0,
mu2:0x0, pk0:0x800, pk2:0x0, scdc:0x0
[ 177.389362][ C4] fdee0000.hdmirx-controller: avpunit_0_int_handler:

avp0_st:0x200000
[ 177.389378][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
[ 177.389397][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 177.389403][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.390164][ C4] fdee0000.hdmirx-controller: mu0_st:0x10
[ 177.390185][ C4] fdee0000.hdmirx-controller: mainunit_0_int_handler:
TMDSQPCLK_LOCKED_CHG
[ 177.390189][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.392165][ C4] fdee0000.hdmirx-controller: mu0_st:0x10

[ 177.392185][ C4] fdee0000.hdmirx-controller: mainunit_0_int_handler:
TMDSQPCLK_OFF_CHG
[ 177.392190][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.393391][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
[ 177.393410][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 177.393415][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.397433][ C4] fdee0000.hdmirx-controller: avpunit_1_int_handler:
avp1_st:0x40000000
[ 177.397445][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq

[ 177.397994][ C4] fdee0000.hdmirx-controller: avpunit_1_int_handler:
avp1_st:0x80000000
[ 177.398002][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
```

### 9.8 TMDSCLK測定誤差 {#98-tmdsclk-measurement-error}

```text
// 源端实际输入4k@60 实际tmdsclk为594M
[147.366197][ T192] fdee0000.hdmirx-controller: get timings from ctrl
[147.366201][ T192] fdee0000.hdmirx-controller: act:3840x2160, total:4400x2250,

fps:16, pixclk:153864000
[147.366206][ T192] fdee0000.hdmirx-controller: hfp:176, hs:88, hbp:296, vfp:8,
vs:10, vbp:72
[147.366210][ T192] fdee0000.hdmirx-controller: tmds_clk:153864000,
pix_clk:153864000
[147.366214][ T192] fdee0000.hdmirx-controller: interlace:0, fmt:0, vic:0,
color:24, mode:hdmi
...
// 由于tmdsclk统计错误导致音频采样率错误
[152.555134][ T187] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_delayed_work_audio: audio underflow and overflow 0x3000000, with fs
invalid 12400
[152.555191][ T187] rk_hdmirx fdee0000.hdmirx-controller: hdmirx_audio_fifo_init
[152.758428][ T192] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_delayed_work_audio: audio underflow and overflow 0x3000000, with fs
invalid 12400

[152.758458][ T192] rk_hdmirx fdee0000.hdmirx-controller: hdmirx_audio_fifo_init
[152.965070][ T192] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_delayed_work_audio: audio underflow and overflow 0x3000000, with fs
invalid 12400
[152.965093][ T192] rk_hdmirx fdee0000.hdmirx-controller: hdmirx_audio_fifo_init
```

### 9.9 ホットプラグまたは解像度変更時の再起動 {#99-reboots-on-hot-plug-or-resolution-change}

Null ポインタ エラーが発生し、プラグを外した後に再起動します。

```text
[ 453.482730][ T819] fdee0000.hdmirx-controller: hdmirx_set_fmt: req(3840,
2160), out(3840, 2160), fmt:0x33524742

[ 453.482745][ T819] fdee0000.hdmirx-controller: hdmirx_get_content_type:
Graphics
[ 453.482752][ T819] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
RGB888
[ 453.987489][ T819] fdee0000.hdmirx-controller: C-Plane 0 size: 24883200,
Total imagesize: 24883200
[ 453.987524][ T819] fdee0000.hdmirx-controller: hdmirx_set_fmt: req(3840,
2160), out(3840, 2160), fmt:0x33524742
[ 453.987539][ T819] fdee0000.hdmirx-controller: hdmirx_get_content_type:
Graphics
[ 453.987545][ T819] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
RGB888
[ 454.111292][ C3] hrtimer: interrupt took 15194002 ns

[ 454.144120][ T3686] Unable to handle kernel paging request at virtual address
ffffffc0c684007d
DDR 73dffea49e typ 23/09/20-14:18:32,fwver: v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB

[ 4088.362084][T31719] Unable to handle kernel paging request at virtual address
0000000200000077
[ 4088.364060][ T268] dw-hdcp fde70000.hdcp: hdcp reset
[ 4088.366597][T31719] Mem abort info:

[ 4088.366599][T31719] ESR = 0x96000005
[ 4088.366601][T31719] EC = 0x25: DABT (current EL), IL = 32 bits
[ 4088.366602][T31719] SET = 0, FnV = 0
[ 4088.366604][T31719] EA = 0, S1PTW = 0
[ 4088.366604][T31719] Data abort info:
[ 4088.366606][T31719] ISV = 0, ISS = 0x00000005
[ 4088.366607][T31719] CM = 0, WnR = 0
[ 4088.366609][T31719] user pgtable: 4k pages, 39-bit VAs, pgdp=000000010318c000
[ 4088.366614][T31719] [0000000200000077] pgd=0000000000000000
[ 4088.367094][ T580] Unable to handle kernel write to read-only memory at
virtual address ffffffc008105928
[ 4088.367373][T31719] , p4d=0000000000000000
[ 4088.367375][ C1] ------------[ cut here ]------------
[ 4088.367386][ C1] WARNING: CPU: 1 PID: 0 at kernel/workqueue.c:1660
queue_delayed_work_on+0xb4/0x114
```

HDMIRX 関連の割り込みと、プラグを抜いた後の再起動:

```text
[ 417.412262][ T827] fdee0000.hdmirx-controller: C-Plane 0 size: 24883200,
Total imagesize: 24883200

[ 417.412293][ T827] fdee0000.hdmirx-controller: hdmirx_set_fmt: req(3840,
2160), out(3840, 2160), fmt:0x33524742
[ 417.412308][ T827] fdee0000.hdmirx-controller: hdmirx_get_content_type:
Graphics
[ 417.412314][ T827] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
RGB888
[ 417.666427][ C4] fdee0000.hdmirx-controller: mu0_st:0xc0000000
[ 417.666443][ C4] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
disable
[ 417.666468][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 417.666581][ T3437] ------------[ cut here ]------------
DDR 73dffea49e typ 23/09/20-14:18:32,fwver: v1.14

LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
```

挿入後にストリーミングが開始されると再起動します。

```text
[  31.300604][ T556] fdee0000.hdmirx-controller: hdmirx_get_color_range:
color_range: limit
[  31.300662][ T556] fdee0000.hdmirx-controller: hdmirx_get_color_space: video

standard: xvYCC601
[  31.316905][ T556] fdee0000.hdmirx-controller: hdmirx_start_streaming:
start_stream cur_buf y_addr:0x10900000, uv_addr:0x10900000
[  31.316924][ T556] fdee0000.hdmirx-controller: hdmirx_start_streaming: enable
dma
[ 417.666581][ T3437] ------------[ cut here ]------------
DDR 73dffea49e typ 23/09/20-14:18:32,fwver: v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
```

挿入後の黒または緑の画面。プラグを抜き差ししたり、ソースを変更したりしても、画像は復元されません。

ソースは、バスの故障なしでHDMIRXの障害を引き起こしているいくつかの入力を報告します。 DMAは、データを転送し、黒い画面を作り出します。 ログレベル3を設定し、DMA関連の割込みが通常交互に変化するかどうかを確認します。 dma_idle_irqを欠損しても、この問題の指示も行われます。

通常のログ:

```text
[ 2778.207227][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.215891][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.223889][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080

[ 2778.232559][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.240557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.249222][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
```

異常なログ:

```text
[ 2778.215891][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.232559][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540

[ 2778.249222][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.265887][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.282557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
```

## 日 時 再起動の問題のためのパッチ {#10-patches-for-reboot-problems}

SDK を更新すると、ソースに応じて HDMIRX 関連の再起動の可能性を減らすことができます。それらを排除するとは主張しません。提出されたコードは次のバージョンに含まれています。

| SDKバージョン | カーネル |
| --- | --- |
| android-12.0-mid-rkr14 | 5.10 |
| android-13.0-mid-rkr6 | 5.10 |
| android-14.0-mid-rkr1 | 6.1 |
| linux-5.10-gen-rkr5 | 5.10 |

注: NVR-sdk-v1.7 には、ソースで説明されている最新の再起動パッチは含まれていません。それらは個別に供給する必要があります。

SDK がリストされているバージョンのいずれかにアップグレードされていない場合は、ソースによって参照される個別のパッチを適用します: https://redmine.rock-chips.com/documents/130.

カーネル5.10

方法 1: 独自の変更を保存し、git am を使用して対応するパッチを適用し、変更を手動で復元します。

方法 2: ../hdmirx/ の下のドライバー ソースを置き換え、パッチ 0009、0010、および 0022 を適用して、独自の変更を復元します。これはソースのアップグレード手順であり、この記事の準備中に実行されるアクションではありません。

rkbin

ソースは、rk3588_bl31_v1.41.elf に言及し、少なくとも v1.39 以降バージョンを必要とするので、ベースラインとして rk3588_bl31_v1.39.elf という名前を付けます。 包括的な/排他的な言葉遣いは矛盾しています。 推測するのではなく、実際の SDK に必要な BL31 バージョンを検証してください。

バージョンを確認します: `vim rkbin/RKTRUST/RK3588TRUST.ini`。

ソースは通常 v1.42 を推奨しており、他の DDR の問題にも対処しています。パッチ速報: https://redmine.rock-chips.com/issues/441328.

ddr_binバージョンとBL31のマッチング版をアップデートします。

BL31を更新し、Uブートを書き込みした後、ブートログを調べて、交換を確認します。 ソースは、v1.42 用の次のビルドタイムスタンプを与えます。

```text
INFO: Preloader serial: 2
NOTICE: BL31: v2.3():v2.3-639-g87bcc5dfe:derrick.huang
NOTICE: BL31: Built : 18:06:16, Sep 9 2023
```

パッチを適用した後、次の重要な機能が一致していることを確認してください。

割り込み構成:

```text
static void hdmirx_interrupts_setup(struct rk_hdmirx_dev *hdmirx_dev, bool en)
{

   struct v4l2_bt_timings *bt = &hdmirx_dev->timings.bt;

   v4l2_dbg(1, debug, &hdmirx_dev->v4l2_dev, "%s: %sable\n",
         __func__, en ? "en" : "dis");

   if (en && bt->pixelclock > 590000000 && hdmirx_dev->pix_fmt != HDMIRX_YUV420)
{
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL,
              VMON_IRQ_THR_MASK, VMON_IRQ_THR_MASK);
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL2,
              VMON_IRQ_VERTICAL_MASK |
              VMON_IRQ_HORIZONAL_MASK,
              VMON_IRQ_VERTICAL_SEL(0x1f) |

              VMON_IRQ_HORIZONAL_SEL(0x1f));
      hdmirx_update_bits(hdmirx_dev, DEFRAMER_CONFIG0,
              VS_REMAPFILTER_EN_QST |
              VS_FILTER_ORDER_QST_MASK |
              HS_FILTER_ORDER_QST_MASK,
              VS_REMAPFILTER_EN_QST |
              VS_FILTER_ORDER_QST(0x3) |
              HS_FILTER_ORDER_QST(0x0));
   } else {
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL,
              VMON_IRQ_THR_MASK, 0);
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL2,

              VMON_IRQ_VERTICAL_MASK |
              VMON_IRQ_HORIZONAL_MASK,
              VMON_IRQ_VERTICAL_SEL(0x1f) |
              VMON_IRQ_HORIZONAL_SEL(0x0));
      hdmirx_update_bits(hdmirx_dev, DEFRAMER_CONFIG0,
              HS_FILTER_ORDER_QST_MASK,
              HS_FILTER_ORDER_QST(0x3));
   }
```

ストリームオン:

```text
static int hdmirx_start_streaming(struct vb2_queue *queue, unsigned int count)
{
   ...

   touch_flag = (hdmirx_dev->bound_cpu << 1) | 0x1;
   sip_hdmirx_config(HDMIRX_AUTO_TOUCH_EN, 0, touch_flag, 100);
   ...
   sip_hdmirx_config(HDMIRX_INFO_NOTIFY, 0, DMA_CONFIG6, HDMIRX_DMA_EN);
   ...
}
```

特別な変更

一部の顧客は、DP-to-HDMIなどのスイッチやブリッジを介して、経路内のより高い再起動確率を報告しました。 分析には、ブリッジベンダーの関与が必要です。 ソースは、Lontium LT8641(スイッチ)とLT8711(DP2HDMI)を特定し、RK3588ホットプラグシナリオの最適化を持っていること; 対応するファームウェアとテスト用のベンダーに相談してください。 これらは、Arm検証結果ではありません。

{% endraw %}
