---
title: 'Rockchip VI ドライバー: ISP、VICAP、センサーおよびカメラのデバッグ'
description: Linux 4.19 カメラ パイプライン、CIS/VCM/フラッシュ/レンズ ドライバー、メモリと遅延の最適化、デバッグ、および 5 つの付録すべてに関する完全な V1.0.7 プラットフォーム リファレンス。
translation_key: 074-rockchip-vi-driver
slug: 074-rockchip-vi-driver
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- VI
- ISP
- VICAP
- カメラ
- Linux
keywords: ArmSoMのRockchipVI ISP VICAP RK3568 RV1126のLinuxのカメラ
excerpt: Linux 4.19 カメラ パイプライン、CIS/VCM/フラッシュ/レンズ ドライバー、メモリと遅延の最適化、デバッグ、および 5 つの付録すべてに関する完全な V1.0.7 プラットフォーム リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip VI ドライバー: ISP、VICAP、センサーおよびカメラのデバッグ

## ArmSoM の適用性とソース範囲 {#armsom-applicability-and-source-scope}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェア検証レポートではありません。 RKISP モジュール、全体的なカメラ ワークフロー、およびカメラ ドライバーのデバッグ用の関連 API について説明します。提供されるソースは **Rockchip_Driver_Guide_VI_EN_v1.0.7.pdf**、V1.0.7、133 ページです。対応する中国語の PDF は提供されていません。中国語とロシア語はこの英語のソースの完全な翻訳であり、3 つの版すべてでオリジナルの英語の図が使用されています。

カバー製品表名 RV1126/RV1109 Linux 4.19; 以下のアプリケータテーブルは、RK3566 / RK3568が含まれています。 以下は両方とも保持されます。 これは、すべてのArmSoMボードまたはBSPとの互換性を確立しません。 適応前に、SOC、Linux 4.19ベンダーSDK/BSP、ISP/VICAPトポロジー、カメラコネクタ、レーンルーティング、センサー/ VCM/フラッシュパワーとクロック、DTSおよびIQ/AIQバージョンを確認してください。 基板固有のハードウェアテストは行いません。 下記のすべての測定値、ログ、コマンドはArmSoMテスト結果ではなく、ソース例です。

> ソースの整合性は、黙って修正されていません: RK356xの最大解像度でPDFページ6と13のdisagreeの機能テーブル;いくつかの段落は、製品スコープがRV1109を言うように、RV1106と言う. hsync-acitve、pclk-ative、hieght、/dev/medio0などのソースのスペルは、ターゲットBSPに対してチェックする必要があります。例を適用する前に、編集レコードに従ってください。 IMUMは、ソースの最適化は、生産の推奨事項ではありません。

[編集メモ](/docs/rockchip-vi-driver/EDITORIAL-NOTES.md) · [ArmSoM 公式ドキュメント](https://docs.armsom.org/) · [Linux メディア ユーザー空間 API](https://www.kernel.org/doc/html/latest/userspace-api/media/index.html)

### オリジナル製品範囲（PDF ページ 1） {#original-product-scope-pdf-page-1}

| チップ名 | カーネルのバージョン |
| --- | --- |
| RV1126/RV1109 | Linux 4.19 |

### オリジナルの適用性マトリックス（PDF ページ 2） {#original-applicability-matrix-pdf-page-2}

| プラットフォーム | Linux カーネル 4.19 |
| --- | --- |
| RV1126 | Y |
| RV1109 | Y |
| RK3566 | Y |
| RK3568 | Y |


## チップのVIの違い {#vi-difference-of-the-chip}

<!-- Source: English PDF p6, table unit 1 -->

| SOC | VI IP | VI インターフェース | ベイヤー CIS 最大解像度 | 特徴 |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 3072x2048 | 最大 3 フレームの HDR |
| RK3566 | ISP21 Lite:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x2304 | HDRなし |
| RK3568 | ISP21:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x2304 | 最大 2 フレームの HDR |
| RV1126 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4416x3312 | 最大 3 フレームの HDR |

## カメラ ソフトウェア ドライバー カタログの説明 {#camera-software-driver-catalog-description}

Linux カーネル 4.19

- `arch/arm/boot/dts` — DTS 構成ファイル

- `drivers/phy/rockchip`

- `drivers/phy/rockchip/phy-rockchip-mipi-rx.c` — mipi dphy ドライバー

- `drivers/phy/rockchip/phy-rockchip-csi2-dphy-common.h`

- `drivers/phy/rockchip/phy-rockchip-csi2-dphy-hw.c`

- `drivers/phy/rockchip/phy-rockchip-csi2-dphy.c`

- `drivers/media`

- `drivers/media/platform/rockchip/cif`

- `drivers/media/platform/rockchip/isp`

- `drivers/media/platform/rockchip/isp/dev` — プローブ、非同期登録、クロック、パイプライン、iommu、media/v4l2 フレームワークを含む

- `drivers/media/platform/rockchip/isp/capture` — mp/sp/rawwr 設定および vb2、フレーム割り込み処理を含む

- `drivers/media/platform/rockchip/isp/dmarx` — rawrd 構成および vb2、フレーム割り込み処理を含む

- `drivers/media/platform/rockchip/isp/isp_params` — 3A関連のパラメータ設定

- `drivers/media/platform/rockchip/isp/isp_stats` — 3A 関連の統計

- `drivers/media/platform/rockchip/isp/isp_mipi_luma` — mipi データの明るさの統計

- `drivers/media/platform/rockchip/isp/regs` — レジスタ関連の読み取りおよび書き込み操作

- `drivers/media/platform/rockchip/isp/rkisp` — isp サブ開発およびエンティティの登録

- `drivers/media/platform/rockchip/isp/csi` — CSI サブ開発および MIPI 構成

- `drivers/media/platform/rockchip/isp/bridge` — ブリッジ subdev、isp、ispp の対話型ブリッジ

- `drivers/media/platform/rockchip/ispp`

- `drivers/media/platform/rockchip/ispp/dev` — プローブ、非同期登録、クロック、パイプライン、iommu、media/v4l2 フレームワークを含む

- `drivers/media/platform/rockchip/ispp/stream` — 4 つのビデオ出力構成と vb2、フレーム割り込み処理を含む

- `drivers/media/platform/rockchip/ispp/rkispp` — ispp サブ開発およびエンティティの登録

- `drivers/media/platform/rockchip/ispp/params` — TNR/NR/SHP/FEC/ORB パラメータ設定

- `drivers/media/platform/rockchip/ispp/stats` — ORB 統計

- `drivers/media/i2c`

- `drivers/media/i2c/os04a10.c` — CIS (cmos イメージ センサー) ドライバー

## ISPとVICAP間のリンク関係 {#link-relationship-between-isp-and-vicap}

RV1126/RV1109 および RK356X プラットフォームでは、VICAP と ISP は 2 つの独立したイメージ処理 IP です。VICAP によって収集された画像が ISP によって処理されている場合は、VICAP 対応するインタフェースの v4l2 サブデバイスは、ISP に対応するノードへのリンクをドライバーレベルで生成する必要があります。 、 ISP ドライバーにパラメーターを提供するには、ISP ドライバが使用するためのパラメーターを提供します。ISP ドライバーの説明と RKISP ドライバーのドライバーの RCAP 説明と、ICAP ガイドの構成図は、ISP の特定のブロックとして参照してください。

![オリジナル英語図1、PDFページ7](/docs/rockchip-vi-driver/assets/en-p7-X177.webp)

*オリジナルの英語図 1、PDF ページ 7*

## RKISPドライバー {#rkisp-driver}

### フレームワークの簡単な説明 {#brief-description-of-the-framework}

RKISP ドライバーは、主に v4l2/メディア フレームワークに基づいて、ハードウェア構成、割り込み処理、バッファー回転の制御、およびサブデバイス (MIPI DPHY やセンサーなど) の電源オン/オフの制御を実装します。

次のブロック図は、RKISP ドライバーのトポロジを示しています。

![オリジナル英語図2、PDFページ8](/docs/rockchip-vi-driver/assets/en-p8-X184.jpg)

*オリジナルの英語の図 2、PDF ページ 8*

<!-- Source: English PDF p9, table unit 41 -->

| 名前 | タイプ | 説明 |
| --- | --- | --- |
| rkisp_mainpath | v4l2_vdevcapture | フォーマット: YUV、RAW ベイヤー;サポート: 作物 |
| rkisp_selfpath | v4l2_vdevcapture | フォーマット: YUV、RGB;サポート: 作物 |
| rkisp-isp-subdev | v4l2_subdev | 内部の isp ブロック; サポート: ソース/シンク パッドの作物。 シンク パッドのフォーマットは、入力フォーマットをセンサーに等しい、サイズは入力サイズをセンサーします。 出力形式が生のベイヤである場合、ソース パッドのフォーマットは vdev 出力フォーマットと等しくなければなりません。そうでなければ YUYV2X8 でなければなりません。 サイズはシンク パッドのサイズよりも等しく/非です。 |
| rkisp-ミピルマ | v42_vdevcapture | RAW画像の輝度を提供する |
| rkisp-統計 | v4l2_vdevcapture | 画像の色の統計情報を提供します。 |
| rkisp-入力パラメータ | v4l2_vdevoutput | AWB、BLC.... 画像拡張ブロックのパラメータを受け入れます。 |
| rkisp_rawrd0_m | v4l2_vdevoutput | DDR から ISP に読み取られた RAW イメージ。通常は HDR 中間フレームに使用されます。 |
| rkisp_rawrd1_l | v4l2_vdevoutput | DDR から ISP に読み取られた RAW イメージ。通常は HDR ロング フレームに使用されます。 |
| rkisp_rawrd2_s | v4l2_vdevoutput | DDR から ISP に読み取られた RAW イメージ。通常は HDR ショート フレームに使用されます。 |
| rkisp-csi-subdev | v4l2_subdev | MIPI CSI 構成 |
| rkisp_rawwr0 | v4l2_vdevcapture | センサーから DDR への Raw 画像の書き込み (通常は HDR 中間フレームに使用) |
| rkisp_rawwr1 | v4l2_vdevcapture | センサーからの DDR への RAW イメージの書き込み (通常は HDR ロング フレームに使用) |
| rkisp_rawwr2 | v4l2_vdevcapture | センサーから DDR への RAW イメージの書き込み (通常は HDR ショート フレームに使用) |
| rkisp_rawwr3 | v4l2_vdevcapture | センサーから DDR への RAW イメージの書き込み |
| ロックチップ-mipi-dphy-rx | v4l2_subdev | MIPI-DPHY の設定。 |
| rkisp-ブリッジ-ispp | v4l2_subdev | ISP が ISPP に yuv イメージを出力 |
| rkispp_input_image | v4l2_vdevoutput | Yuv イメージが DDR から ISPP に読み取られる |
| rkisp-isp-subdev | v4l2_subdev | シンクパッドのフォーマットとサイズは、ISP出力に等しい。 対応サイズは4416x3312、最小サイズは66x258です |
| rkispp_m_bypass | v4l2_vdevキャプチャ | フル解像度と yuv 形式 |
| rkispp_scale0 | v4l2_vdevキャプチャ | 完全またはスケールの決断およびyuvのフォーマット スケールの範囲:[1 8] yuv422 2080のための比率3264最高の幅 yuv420 |
| rkispp_scale1 | v4l2_vdevキャプチャ | 完全なかスケールの決断およびyuvのフォーマット スケールの範囲:[2 8]の比率1280最高の幅 |
| rkispp_scale2 | v4l2_vdevキャプチャ | 完全なかスケールの決断およびyuvのフォーマット スケールの範囲:[2 8]の比率1280最高の幅 |

### ISP HDR モードの説明 {#isp-hdr-mode-description}

RKISP2はHDR 3フレームまたは2フレーム モードを出力するためにMIPIセンサーを受信するサポートします、ハードウェアは3か2のdmatxを通してDDRにデータを収集し、そして3か2のdmarxを通してISPを読み、ISPは3か2フレームの統合を、ドライブ チェーンします道は次のとおりです:

![オリジナル英語図3、PDFページ10](/docs/rockchip-vi-driver/assets/en-p10-X190.webp)

*オリジナルの英語の図 3、PDF ページ 10*

![オリジナル英語図4、PDFページ10](/docs/rockchip-vi-driver/assets/en-p10-X191.webp)

*オリジナルの英語の図 4、PDF ページ 10*

CSIサブデフは、CSIのソースパッドに対応するget_fmtを介して複数のパッドフォーマットでセンサードライバの出力情報を取得します。

MIPI センサー ドライバーの特定の構成を参照してください。 ドライバーの移行手順

<!-- Source: English PDF p11, table unit 50 -->

| 名前 | 名前 | 説明 |
| --- | --- | --- |
| rkisp-isp-サブ開発 | センサーパッド0 | ISP キャプチャ センサー vc0 (デフォルト) ワイドおよびハイフォーマット出力、一般的に使用されるリニア モード |
| rkisp_rawwr0 | センサーパッド1 | Rawwr0 の捕獲センサー vcX 広く、高フォーマットの出力 |
| rkisp_rawwr1 | センサーパッド2 | Rawwr1 はセンサー vcX を広く、高フォーマットの出力捕獲します |
| rkisp_rawwr2 | センサーパッド3 | Rawwr2 はセンサー vcX を広く、高フォーマットの出力捕獲します |
| rkisp_rawwr3 | センサーパッド4 | Rawwr3 はセンサー vcX を広く、高フォーマットの出力捕獲します |

## RKVICAP ドライバー {#rkvicap-driver}

### フレームの説明 {#frame-description}

RKVICAP ドライバーは、主に v4l2/メディア フレームワークに基づいて、ハードウェア構成、割り込み処理、バッファー回転の制御、およびサブデバイス (mipi dphy やセンサーなど) の電源オン/オフの制御を実装します。

RV1126/RV1109 の場合、VICAP には 2 つの IP コアがあり、1 つは VICAP FULL と呼ばれ、もう 1 つは VICAP LITE と呼ばれます。 VICAP FULL には dvp/mipi/lvds の 3 つのインターフェイスがあります。dvp は mipi または lvds インターフェイスと同時に動作できますが、mipi と lvds は同時に動作できません。VICAP LITE には VICAP FULL インターフェイスと同時に動作できる lvds インターフェイスのみがあります。 VICAP FULL dvp インターフェイスは rkvicap_dvp ノードに対応し、VICAP FULL mipi/lvds インターフェイスは rkvicap_mipi_lvds ノードに対応し、VICAP LITE は rkvicap_lite_mipi_lvds ノードに対応します。各ノードは個別に収集できます。

RK356Xチップでは、VICAPは1つのコアしかなく、2つのインターフェイス、dvp、およびmipiを持っています。 dvpインターフェイスはrkvicap_dvpノードに対応しており、 mipiインターフェースはrkvicap_mipi_lvdsノード(RV1126/RV1109のVICAP FULLと同じ名前)に対応し、各ノードは独立して収集することができます。

データをVCAPからispドライバに同期させるためには、VICAPドライバーが生成した論理sditfノードをispによって生成された仮想ノードデバイスにリンクする必要があります。 DVPインターフェイスはrkvicap_dvp_sditfノードに対応し、VICAP FULLのmipi/lvdsインターフェイスはrkvicap_mipi_lvds_sditfノードに対応し、VICAP LITEはrkvicap_lite_sditfに対応しています。

各インターフェイスの特定の dts リンク方法を参照してください。 CIS デバイス登録 (DTS)

次の図は、RKVICAP によって駆動されるデバイスのトポロジを示しています。

![オリジナル英語図5、PDFページ12](/docs/rockchip-vi-driver/assets/en-p12-X201.webp)

*オリジナルの英語の図 5、PDF ページ 12*

## チップバージョンが違う {#chip-version-different}

<!-- Source: English PDF p13, table unit 61 -->

| SOC | VI IP | VI インターフェース | ベイヤー CIS 最大解像度 | 特徴 |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 3072x2048 | 最大 3 フレームの HDR |
| RK3566 | ISP21 Lite:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x3072 | HDRなし |
| RK3568 | ISP21:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x3072 | 最大 2 フレームの HDR |
| RV1126 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4416x3312 | 最大 3 フレームの HDR |

## CIS（cmosイメージセンサー）ドライバー {#cis-cmos-image-sensor-driver}

### CIS デバイス登録 (DTS) {#cis-device-registration-dts}

#### 単一登録 {#single-registration}

##### MIPIインターフェース {#mipi-interface}

RV1126およびRV1106プラットフォームでは、csi_dphy0およびcsi_dphy1に対応した2つの独立した完全な標準的な物理 mipi csi2 dphys が、dts (RV1126.dtsi を参照) で、以下の特徴があります。

最大データ レーンは 4 レーンです。

最大料金は 2.5Gbps/レーンです。

RK356Xプラットフォームでは、標準物理 mipi csi2 dphy が 1 つだけあります。これは、2 つのモードで動作する: フルモードと分割モード、 3 つの論理 dphy に分割できる (rk3568.dtsi 参照)。 csi2_dphy0/csi2_dphy1/csi2_dphy2 (rk3568.dtsi 参照)。この機能は、次のようになります。

#####  フルモード {#full-mode}

csi2_dphy0、csi2_dphy0、csi2_dphy1/csi2_dphy2は相互に排他的であり、同時に使用できません。

最大データ レーンは 4 レーンです。

最大料金は 2.5Gbps/レーンです。

##### 分割モード {#split-mode}

csi2_dphy1とcsi2_dphy2のみを使用し、csi2_dphy0と相互に排他的に使用し、同時に使用することはできません。

csi2_dphy1 と csi2_dphy2 は同時に使用できます。

csi2_dphy1とcsi2_dphy2の最大データレーンは2レーンです。

csi2_dphy1は、物理的なdphyのlane0/lane1に対応します。

csi2_dphy2は、物理的なdphyのlane2/lane3に対応します。

最大料金 2.5Gbps/レーン

特定の dts の使用例については、次の例を参照してください。

##### ISPへのリンク {#link-to-isp}

##### RV1126/RV1106のプラットホーム {#rv1126rv1106-platform}

RV1126 isp と os04a10 を以下の例に取ります。

##### リンク関係: センサー->csi_dphy->isp->ispp {#link-relationship-sensor-csi_dphy-isp-ispp}

arch/arm/boot/dts/RV1126-evb-v10.dtsi

##### 構成のポイント {#configuration-points}

data-lanes は使用するレーンの数を指定する必要があります。指定しない場合、mipi タイプとして認識されません。

```text
  cam_ircut0: cam_ircut {
      status = "okay";
      compatible = "rockchip,ircut";
      ircut-open-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;
      ircut-close-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
  };
  os04a10: os04a10@36 {
      // Need to be consistent with the matching string in the driver
      compatible = "ovti,os04a10";
      reg = <0x36>;// sensor I2CDevice address, 7 bits
      clocks = <&cru CLK_MIPICSI_OUT>;// sensor clickinConfiguration
      clock-names = "xvclk";
      power-domains = <&power RV1126_PD_VI>;
      pinctrl-names = "rockchip,camera_default";
      pinctrl-0 = <&mipi_csi_clk0>;// pinctl Set up
      //power supply
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // power Pin assignment and effective level
      pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
      // Module number, this number should not be repeated
      rockchip,camera-module-index = <1>;
      // Module orientation which are "back" and "front"
      rockchip,camera-module-facing = "front";
      // name of moudle
      rockchip,camera-module-name = "CMK-OT1607-FV1";
      // lens name
      rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
      //ir cut device
      ir-cut = <&cam_ircut0>;
      port {
          ucam_out0: endpoint {
              // mipi dphy port
              remote-endpoint = <&mipi_in_ucam0>;
              // number of mipi lane，1lane is <1>, 4lanei s <1 2 3 4>
              data-lanes = <1 2 3 4>;
          };
      };
   };
  &csi_dphy0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // mipi lane number，1lane is <1>, 4lane is <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // name of isp port
                  remote-endpoint = <&isp_in>;
              };
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  // name of mipi dphy port
                  remote-endpoint = <&csidphy0_out>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_out: endpoint@1 {
                  reg = <1>;
                  // ispp port name, isp output to ispp
                  remote-endpoint = <&ispp0_in>;
              };
          };
      };
  };
  &rkispp {
      status = "okay";
  };
  &rkispp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          Ispp0_in: endpoint@0 {
              reg = <0>;
              // isp port name, ispp input
              remote-endpoint = <&isp0_out>;
          };
      };
  };
```

##### RK356Xプラットフォーム {#rk356x-platform}

rk3566 isp と gc8034 4lane を例として説明してみましょう。

##### リンク関係: センサー->csi2_dphy0->isp 構成ポイント {#link-relationship-sensor-csi2_dphy0-isp-configuration-points}

csi2_dphy_hwノードを有効にするために必要なデータレーンの設定が必要

```text
      /* full mode: lane0-3 */
      gc8034: gc8034@37 {
          //Need to be consistent with the matching string in the driver
          compatible = "galaxycore,gc8034";
          status = "okay";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // sensor mclk Source configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RK3568_PD_VI>;
          //sensor mclk pinctl set up
          pinctrl-names = "default";
          pinctrl-0 = <&cif_clk>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio4 RK_PB2 GPIO_ACTIVE_LOW>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "back";
          // moudle name
          rockchip,camera-module-name = "RK-CMK-8M-2-v1";
          // lens name
          rockchip,camera-module-lens-name = "CK8401";
          port {
              gc8034_out: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&dphy0_in>;
                  // csi2 dphy lane number，1lane is <1>, 4lane is <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
      };
      &csi2_dphy_hw {
         status = "okay";
      };
      &csi2_dphy0 {
          //csi2_dphy0 is not used simultaneously with csi2_dphy1/csi2_dphy2, mutually exclusive
          status = "okay";
          /*
           * dphy0 only used for full mode,
           * full mode and split mode are mutually exclusive
           */
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_in: endpoint@1 {
                      reg = <1>;
                      // The port name of the sensor
                      remote-endpoint = <&gc8034_out>;
                      // csi2 dphy lane number
                      data-lanes = <1 2 3 4>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_out: endpoint@1 {
                      reg = <1>;
                      // The port name of the isp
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
              // The port name of csi2 dphy
              remote-endpoint = <&dphy0_out>;
          };
      };
  };
```

##### VICAPへのリンク {#link-to-vicap}

##### RV1126/RV1109のプラットホーム {#rv1126rv1109-platform}

mipi os04a10 4lane リンク vicap を例に挙げます。

##### リンク関係: sensor->csi dphy->mipi csi host->vicap 設定ポイント: {#link-relationship-sensor-csi-dphy-mipi-csi-host-vicap-configuration-points}

data-lanes は使用するレーンの数を指定する必要があります。指定しない場合、mipi タイプとして認識されません。 dphy は csi ホスト ノードにリンクする必要があります。

```text
  os04a10: os04a10@36 {
          // Need to be consistent with the matching string in the driver
          compatible = "ovti,os04a10";
          // sensor I2C device address, 7 bits
          reg = <0x36>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //sensor mclk pinctlset up
          pinctrl-names = "rockchip,camera_default";
          pinctrl-0 = <&mipicsi_clk0>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // lens name
          rockchip,camera-module-lens-name = "M12-40IRC-4MP-F16";
          // ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&mipi_in_ucam0>;
                  // csi2 dphy lane number，1lane is <1>, 4lane is  <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  &csi_dphy0 {
      //csi2_dphy0 is not simultaneous use with csi2_dphy1/csi2_dphy2 , mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // csi2 dphy lane number
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // csi2 host port name
                  remote-endpoint = <&mipi_csi2_input>;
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
                  // csi2 dphy port name
                  remote-endpoint = <&csidphy0_out>;
                  // csi2 host lane number
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // Port name on the vicap side
                  remote-endpoint = <&cif_mipi_in>;
                  // csi2 host lane number
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          cif_mipi_in: endpoint {
              // csi2 hostport name
              remote-endpoint = <&mipi_csi2_output>;
              // vicap lane number
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* sditf endpoint */
          mipi_lvds_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //mipi csi2 dphy lane number, consistent with sensor
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //Endpoint name of vicap sditf
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

##### RK356Xプラットフォーム {#rk356x-platform-1}

例として、rk3566 evb2 mipi csi2 dphy のレーン 2/レーン 3 をリンクする gc5025 2lane を取り上げます。

##### リンク関係: sensor->csi2 dphy->mipi csi host->vicap 設定ポイント {#link-relationship-sensor-csi2-dphy-mipi-csi-host-vicap-configuration-points}

data-lanes は使用するレーンの数を指定する必要があります。指定しない場合、mipi タイプとして認識されません。 dphy は csi ホスト ノードにリンクする必要があります。 csi2 dphy ハードウェア ノードを有効にする必要があります。

```text
  /* split mode: lane:2/3 */
  gc5025: gc5025@37 {
          status = "okay";
          // Need to be consistent with the matching string in the driver
          compatible = "galaxycore,gc5025";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // sensor mclkSource configuration
          clocks = <&pmucru CLK_WIFI>;
          clock-names = "xvclk";
          //sensor mclk pinctlset up
          pinctrl-names = "default";
          pinctrl-0 = <&refclk_pins>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio3 RK_PA5 GPIO_ACTIVE_LOW>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_LOW>;
          //sensor Related power domain enable
          power-domains = <&power RK3568_PD_VI>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "TongJu";
          // lens name
          rockchip,camera-module-lens-name = "CHT842-MD";
          port {
              gc5025_out: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&dphy2_in>;
                  // csi2 dphy lane name，2lane is <1 2>, 4lane is <1 2 3 4>
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
          status = "okay";
   };
  &csi2_dphy2 {
      //csi2_dphy0 is not used simultaneously with csi2_dphy1/csi2_dphy2, mutually
  exclusivee;can be used in parallel with csi2_dphy1
      status = "okay";
      /*
       * dphy2 only used for split mode,
       * can be used  concurrently  with dphy1
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&gc5025_out>;
                  // csi2 dphy lane name
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  // csi2 host port name
                  remote-endpoint = <&mipi_csi2_input>;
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
                  // csi2 dphy port name
                  remote-endpoint = <&dphy2_out>;
                  // csi2 host lane number
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // vicapport name
                  remote-endpoint = <&cif_mipi_in>;
                  // csi2 host lane number
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              // csi2 hostport name
              remote-endpoint = <&mipi_csi2_output>;
              // vicap lane number
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          mipi_lvds_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //mipi csi2 dphy lane number，consistent with sensor
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //vicap mipi sditf port name
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

##### LVDSインターフェース {#lvds-interface}

##### VICAPへのリンク {#link-to-vicap-1}

##### RV1126/RV1109のプラットホーム {#rv1126rv1109-platform-1}

imx327 4lane を例にとると、リンク関係は次のようになります。

##### リンク関係: sensor->csi dphy->vicap 設定ポイント {#link-relationship-sensor-csi-dphy-vicap-configuration-points}

dphy は CSI ホスト ノードにリンクする必要はありません。リンクしないとデータが受信されません。データ レーンでは、使用する特定のレーン数を指定する必要があります。指定しないと、データが受信されなくなります。バス タイプは 3 に設定する必要があります。そうしないと、LVDS インターフェイスとして認識されず、リンクの確立に失敗します。

```text
  imx327: imx327@1a {
          // Need to be consistent with the matching string in the driver
          compatible = "sony,imx327";
          // sensor I2C device address, 7 bits
          reg = <0x1a>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //sensor mclk pinctlset up
          pinctrl-names = "default";
          pinctrl-0 = <&mipicsi_clk0>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // lens name
          rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
          // ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&mipi_in_ucam0>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
  };
  &csi_dphy0 {
      //csi2_dphy0 is not simultaneous use with csi2_dphy1/csi2_dphy2, mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // vicap liteport name
                  remote-endpoint = <&cif_lite_lvds_in>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
      };
  };
  &rkcif_lite_mipi_lvds {
      status = "okay";
      port {
          /* lvds endpoint */
          cif_lite_lvds_in: endpoint {
              // csi2 dphy port name
              remote-endpoint = <&csidphy0_out>;
              //csi2 dphy lvds lane name，1lane is <1>, 4lane is <4>，must be specified
              data-lanes = <4>;
              //Type of lvds interface, must be specified
              bus-type = <3>;
          };
      };
  };
  &rkcif_lite_sditf {
      status = "okay";
      port {
          /* lvds endpoint */
          lite_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //csi2 dphy lane number， consistent with sensor
              data-lanes = <4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //lite vicap lvds sditf port name
                  remote-endpoint = <&lite_sditf>;
              };
          };
      };
  };
```

##### DVP インターフェイス VICAP へのリンク {#dvp-interface-link-to-vicap}

RV1126/RV1106/RK356X プラットフォームでは、DVP の各関連インターフェイスのdts構成は同じです。

##### BT601 {#bt601}

ar0230 BT601を例にとって、リンク関係は次の通りです。

##### リンク関係：センサー→vicap 設定ポイント {#link-relationship-sensor-vicap-configuration-points}

hsync-active/vsync-active は、BT601 インターフェイスを識別するために v4l2 フレームワークの非同期登録用に構成する必要があります。構成されていない場合は、BT656 インターフェイスとして識別されます。 pclk-sample/bus-width はオプションです。センサー ドライバーの g_mbus_config インターフェイスでは、現在のセンサーの hsync-acitve/vsync-active/pclk-ative の有効な極性をフラグで示す必要があります。そうでない場合、データは受信されません。 BT601 関連の gpio に対応する iomux を実行するには、pinctrl を引用符で囲む必要があります。そうしないと、データの受信に失敗します。

g_mbus_configインターフェイスのサンプルコードは以下の通りです。

```text
  static int ar0230_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_PARALLEL;
      config->flags = V4L2_MBUS_HSYNC_ACTIVE_HIGH |
              V4L2_MBUS_VSYNC_ACTIVE_HIGH |
              V4L2_MBUS_PCLK_SAMPLE_FALLING;
      return 0;
  }
```

DTS の構成例は次のとおりです。

```text
  ar0230: ar0230@10 {
          // Need to be consistent with the matching string in the driver
          compatible = "aptina,ar0230";
          // sensor I2C device address, 7 bits
          reg = <0x10>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          power-domains = <&power RV1126_PD_VI>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
          //Configure dvp related data pins and clock pins
          pinctrl-names = "default";
          pinctrl-0 = <&cifm0_dvp_ctl>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "back";
          // module name
          rockchip,camera-module-name = "CMK-OT0836-PT2";
          // lens name
          rockchip,camera-module-lens-name = "YT-2929";
          port {
              cam_para_out1: endpoint {
                  remote-endpoint = <&cif_para_in>;
              };
          };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //sensor port endpoint name
              remote-endpoint = <&cam_para_out1>;
              //Sensor configuration parameters
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //Sensor configuration parameters
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //dvp sditf port name
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

##### BT656/BT1120 {#bt656bt1120}

BT656/BT1120のdtsの使用は同じです。

ava fpga bt1120 を例として、リンク関係は次のとおりです。

##### リンク関係：センサー→vicap 設定ポイント {#link-relationship-sensor-vicap-configuration-points-1}

同期/vsync-active を設定しないと、非同期登録時に、v4l2 フレームワークが BT601 として認識される。

pclk-sample/bus-width はオプションです。

センサードライバのg_mbus_configインターフェイスでは、現在のセンサーのpclk-ativeの有効な極性は、フラグによって示されなければならない、そうでなければデータは受信されません。

v4l2_subdev_video_opsのクエリストされたインターフェイスは、現在のインターフェイスがATSCインターフェイスであることを示す、実装されなければ、データは受信されません。

bt656/bt1120 関連の gpio に対応する iomux を実行するには、pinctrl を引用符で囲む必要があります。そうしないと、データの受信に失敗します。

g_mbus_configインターフェイスのサンプルコードは以下の通りです。

```text
  static int avafpga_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_BT656;
      config->flags = V4L2_MBUS_PCLK_SAMPLE_RISING;
      return 0;
  }
```

querystd インターフェイスの例は次のとおりです。

```text
  static int avafpga_querystd(struct v4l2_subdev *sd, v4l2_std_id *std)
  {
      *std = V4L2_STD_ATSC;
      return 0;
  }
```

dts の設定例は次のとおりです。

```text
  avafpga: avafpga@70 {
      // Need to be consistent with the matching string in the driver
      compatible = "ava,fpga";
      // sensor I2C device address, 7 bits
      reg = <0x10>;
      // sensor mclkSource configuration
      clocks = <&cru CLK_CIF_OUT>;
      clock-names = "xvclk";
      //sensor Related power domain enable
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // powerdownPin assignment and effective level
      power-domains = <&power RV1126_PD_VI>;
      pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
      //Configure dvp related data pins and clock pins
      pinctrl-names = "default";
      pinctrl-0 = <&cifm0_dvp_ctl>;
      // Module number, this number should not be repeated
      rockchip,camera-module-index = <0>;
      // Module orientation, there are "back" and "front"
      rockchip,camera-module-facing = "back";
      // module name
      rockchip,camera-module-name = "CMK-OT0836-PT2";
      // lens name
      rockchip,camera-module-lens-name = "YT-2929";
      port {
          cam_para_out2: endpoint {
              remote-endpoint = <&cif_para_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //sensor port endpoint name
              remote-endpoint = <&cam_para_out2>;
              //Sensor configuration parameters，Optional
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //dvp sditf port name
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

#### マルチセンサー登録 {#multi-sensor-registration}

単一のハードウェア isp が複数のデバイスを仮想化し、複数の生のセンサー データを時分割多重で処理します。

##### RV1126/RV1106プラットフォームのリンク関係では、isp0->ispp0とisp1->ispp1は固定構成RV1126.dtsi Mipiをispまたはcifにispのオプションです。 {#on-the-rv1126rv1106-platform-link-relationship-isp0-ispp0-and-isp1-ispp1-are-fixed-configuration-rv1126dtsi-mipi-into-isp-or-cif-into-isp-is-optional}

E.g:

##### センサー0->csi_dphy0->csi2->vicap->isp0->ispp0 センサー1->csi_dphy1->isp1->ispp1 {#sensor0-csi_dphy0-csi2-vicap-isp0-ispp0-sensor1-csi_dphy1-isp1-ispp1}

例参照 arch/arm/boot/dts/RV1109-evb-ddr3-v12-facial-gate.dts gc2053->csi_dphy0->csi2->isp1->ispp1 ov2718->csi_dphy1->isp0->ispp0->ispp0 異なる解像度で非常に重要な設定

```dts
&rkispp { status = "okay"; /* the max input w h and fps of mulit sensor */ max-input = <2688 1520 30>;//Take the maximum width and height and frame rate of different sensors };
```

##### RK3566/RK3568のプラットホームで {#on-the-rk3566rk3568-platform}

E.g:

ov5695->dphy1->isp_vir0

dphy2->csi2->vicap->isp_vir1

```text
  ov5695: ov5695@36 {
          status = "okay";
          ...
          port {
              ov5695_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
  };
  gc5025: gc5025@37 {
          status = "okay";
          ...
          port {
              gc5025_out: endpoint {
                  remote-endpoint = <&dphy2_in>;
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
          status = "okay";
   };
  &csi2_dphy1 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&ov5695_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&isp0_in>;
              };
          };
      };
  };
  &csi2_dphy2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc5025_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&mipi_csi2_input>;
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
                  remote-endpoint = <&dphy2_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          mipi_lvds_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <2592 1944 30>;
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dphy1_out>;
              };
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp1_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

### CISドライバーの説明 {#cis-driver-description}

カメラ センサーは I2C を使用してホストと通信します。センサー ドライバーは現在、I2C デバイス ドライバーに従って実装されています。センサー ドライバーは、v4l2 subdev メソッドを使用してホスト ドライバーと対話します。

#### データ型の簡単な説明 {#brief-description-of-data-type}

##### i2c_driver を指示して下さい {#struct-i2c_driver}

【説明】

i2c デバイスドライバー情報の定義

【定義】

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p36, table unit 176 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | デバイスドライバモデルドライバーは、DTS登録デバイスと一致するドライバ名とof_match_tableを主として含んでいます。 of_match_table の互換性のあるフィールドが dts ファイル内の互換性のあるフィールドにマッチすると、.probe 関数は呼び出されます。 |
| @id_table | このドライバがサポートするI2Cデバイスのリスト カーネルがof_match_tableと一致するdts登録デバイスを使用しない場合、カーネルはこのテーブルを使用してマッチングします |
| @プローブ | デバイス バインディングのコールバック |
| @削除 | デバイスのバインド解除のコールバック |

【例】

```text
  #if IS_ENABLED(CONFIG_OF)
  static const struct of_device_id os04a10_of_match[] = {
      { .compatible = "ovti,os04a10" },
      {},
  };
  MODULE_DEVICE_TABLE(of, os04a10_of_match);
  #endif
  static const struct i2c_device_id os04a10_match_id[] = {
      { "ovti,os04a10", 0 },
      { },
  };
  static struct i2c_driver os04a10_i2c_driver = {
      .driver = {
          .name = OS04A10_NAME,
          .pm = &os04a10_pm_ops,
          .of_match_table = of_match_ptr(os04a10_of_match),
      },
      .probe      = &os04a10_probe,
      .remove     = &os04a10_remove,
      .id_table   = os04a10_match_id,
  };
  static int __init sensor_mod_init(void)
  {
      return i2c_add_driver(&os04a10_i2c_driver);
  }
  static void __exit sensor_mod_exit(void)
  {
      i2c_del_driver(&os04a10_i2c_driver);
  }
  device_initcall_sync(sensor_mod_init);
  module_exit(sensor_mod_exit);
```

##### v4l2_subdev_ops を指示して下さい {#struct-v4l2_subdev_ops}

【説明】

サブ開発用の ops コールバックを定義します。

[定義]

```text
  struct v4l2_subdev_ops {
      const struct v4l2_subdev_core_ops   *core;
      ……
      const struct v4l2_subdev_video_ops  *video;
      ……
      const struct v4l2_subdev_pad_ops    *pad;
  };
```

【主要メンバー】

<!-- Source: English PDF p37, table unit 186 -->

| メンバー名 | 説明 |
| --- | --- |
| .core | サブ開発用のコア運用コールバックを定義する |
| .ビデオ | v4l デバイスがビデオ モードで開かれたときに使用されるコールバック。 |
| .pad | v4l2-subdev パッド レベルの操作 |

【例】

```text
  static const struct v4l2_subdev_ops os04a10_subdev_ops = {
      .core   = &os04a10_core_ops,
      .video  = &os04a10_video_ops,
      .pad    = &os04a10_pad_ops,
  };
```

##### v4l2_subdev_core_ops を指示して下さい {#struct-v4l2_subdev_core_ops}

【説明】

サブ開発用のコア運用コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_core_ops {
      ……
      int (*s_power)(struct v4l2_subdev *sd, int on);
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
          unsigned long arg);
  #endif
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p38, table unit 195 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_power | サブデバイスを省電力モード (on == 0) または通常動作モード (on == 1) に設定します。 |
| .ioctl | V4L2 コアの ioctl() syscall ハンドラーの最後で呼び出されます。ドライバーで使用されるプライベート ioctl のサポートを提供するために使用されます。 |
| .compat_ioctl32 | 32 ビット アプリケーションが 64 ビット カーネルを使用するときに、ユーザー空間との間で受け渡されるデータを修正するために呼び出されます。ユーザー空間との間で受け渡されるデータを修正するために。 |

【例】

```text
  static const struct v4l2_subdev_core_ops os04a10_core_ops = {
      .s_power = os04a10_s_power,
      .ioctl = os04a10_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = os04a10_compat_ioctl32,
  #endif
  };
```

##### 現在、モジュール情報の問い合わせとOTP情報の問い合わせ設定を実現するために、以下のプライベートioctlを使用しています。 {#at-present-the-following-private-ioctl-is-used-to-realize-the-query-of-module-information-and-the-query-setting-of-otp-information}

<!-- Source: English PDF p39, table unit 199 -->

| プライベート ioctl | 説明 |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | モジュール情報を入手し、rkmodule_infを指示するを参照してください。 |
| RKMODULE_AWB_CFG | AWB のスイッチセンサーの補償機能; モジュールが金色の AWB 値を燃やさないと、ここで設定できます。詳細は struct rkmodule awb_cfg を参照してください。 |
| RKMODULE_LSC_CFG | LSC のスイッチ センサーの補償機能; struct rkmodule_lsc_cfg を参照して下さい; |
| PREISP_CMD_SET_HDRAE_EXP | HDR の露出の設定の詳しい参照は preisp_hdrae_exp_s を指示します |
| RKMODULE_SET_HDR_CFG | HDRモードをセットして、ノーマルモードとHDRモードを切り替えます。 設定情報の正常およびHDR 2グループに適応させるドライブが必要な場合は、詳細はrkmodule_hdr_cfgを指示してください |
| RKMODULE_GET_HDR_CFG | 現在のHDRモードを取得するには、詳細はrkmodule_hdr_cfgの指示を参照してください。 |
| RKMODULE_SET_CONVERSION_GAIN | imx347、os04a10などの変換ゲイン機能付きセンサーなど、リニアモードの変換ゲインを設定します。センサーが変換ゲインをサポートしていない場合、実装されない可能性があります。 |

##### v4l2_subdev_video_ops を指示して下さい {#struct-v4l2_subdev_video_ops}

【説明】

v4l デバイスがビデオ モードで開かれたときに使用されるコールバック。

【定義】

```text
  struct v4l2_subdev_video_ops {
      ……
      int (*s_stream)(struct v4l2_subdev *sd, int enable);
      ……
      int (*g_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_frame_interval *interval);
      int (*g_mbus_config)(struct v4l2_subdev *sd,
                 struct v4l2_mbus_config *cfg);
   ……
  };
```

【主要メンバー】

<!-- Source: English PDF p40, table unit 206 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_frame_interval | VIDIOC_SUBDEV_G_FRAME_INTERVAL ioctlハンドラコードのコールバック |
| .s_stream | ビデオストリームが開始されるか停止することをドライバーに通知するために使用されます。 |
| .g_mbus_config | サポートされているメディアバス構成を取得する |

【例】

```text
  static const struct v4l2_subdev_video_ops os04a10_video_ops = {
      .s_stream = os04a10_s_stream,
      .g_frame_interval = os04a10_g_frame_interval,
      .g_mbus_config = os04a10_g_mbus_config,
  };
```

##### v4l2_subdev_pad_ops を指示して下さい {#struct-v4l2_subdev_pad_ops}

【説明】

v4l2-subdev パッド レベルの操作

【定義】

```text
  struct v4l2_subdev_pad_ops {
      ……
      int (*enum_mbus_code)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_mbus_code_enum *code);
      int (*enum_frame_size)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_size_enum *fse);
      int (*get_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*set_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*enum_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_interval_enum *fie);
      int (*get_selection)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_selection *sel);
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p41, table unit 215 -->

| メンバー名 | 説明 |
| --- | --- |
| . enum_mbus_code | VIDIOC_SUBDEV_ENUM_MBUS_CODE ioctlハンドラコードのコールバック。 |
| . enum_frame_size | VIDIOC_SUBDEV_ENUM_FRAME_SIZE ioctlハンドラコードのコールバック。 |
| .s_fmt | VIDIOC_SUBDEV_S_FMT ioctlハンドラコードのコールバック。 |
| .g_fmt | VIDIOC_SUBDEV_G_FMT ioctlハンドラコードのコールバック |
| .enum_frame_interval | VIDIOC_SUBDEV_ENUM_FRAME_INTERVAL() ioctlハンドラコードのコールバック。 |
| .get_selection | VIDIOC_SUBDEV_G_SELECTION() ioctlハンドラコードのコールバック。 |

【例】

```text
  static const struct v4l2_subdev_pad_ops os04a10_pad_ops = {
      .enum_mbus_code = os04a10_enum_mbus_code,
      .enum_frame_size = os04a10_enum_frame_sizes,
      .enum_frame_interval = os04a10_enum_frame_interval,
      .get_fmt = os04a10_get_fmt,
      .set_fmt = os04a10_set_fmt,
  };
```

##### v4l2_ctrl_ops を指示して下さい {#struct-v4l2_ctrl_ops}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p41, table unit 224 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | 実際に新しい制御値を設定します。 |

【例】

```text
  static const struct v4l2_ctrl_ops os04a10_ctrl_ops = {
      .s_ctrl = os04a10_set_ctrl,
  };
```

RKISP ドライバーでは、フレームワークによって提供されるユーザー コントロールを使用する必要があります。カメラ センサー ドライバーは次の制御機能を実装する必要があります。CIS ドライバー V4L2 コントロール リスト 1 を参照してください。

##### xxxx_mode を指示して下さい {#struct-xxxx_mode}

【説明】

センサーは各モードの情報をサポートできます。

この構造はセンサー ドライバーでよく見られますが、v4l2 標準では必須ではありません。

【定義】

```text
  struct xxxx_mode {
      u32 bus_fmt;
      u32 width;
      u32 height;
      struct v4l2_fract max_fps;
      u32 hts_def;
      u32 vts_def;
      u32 exp_def;
      const struct regval *reg_list;
      u32 hdr_mode;
      u32 vc[PAD_MAX];
  };
```

【主要メンバー】

<!-- Source: English PDF p42, table unit 235 -->

| メンバー名 | 説明 |
| --- | --- |
| .bus_fmt | センサー出力フォーマット、参照 MEDIA_BUS_FMTのテーブル |
| .width | 有効な画像幅。現在設定されているセンサーの幅出力と一致している必要があります。 |
| .高さ | 有効な画像の高さ。現在構成されているセンサーの高さ出力と一致する必要があります。 |
| .max_fps | 画像 FPS、分母/分子は fps |
| hts_def | デフォルトの HTS (有効な画像幅 + HBLANK) |
| vts_def | デフォルトの VTS (有効画像高 + VBLANK) |
| exp_def | デフォルトの露出時間 |
| *reg_list | 登録リスト |
| .hdr_mode | センサー動作モード、リニアモードをサポート、2 フレーム合成 HDR、3 フレーム合成 HDR |
| .vc[PAD_MAX] | MIPI VC チャネルの構成 |

【例】

```text
   enum os04a10_max_pad {
      PAD0, /* link to isp */
      PAD1, /* link to csi rawwr0 | hdr x2:L x3:M */
      PAD2, /* link to csi rawwr1 | hdr    x3:L */
      PAD3, /* link to csi rawwr2 | hdr x2:M x3:S */
      PAD_MAX,
  };
  static const struct os04a10_mode supported_modes[] = {
      {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 300372,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0984,
          .reg_list = os04a10_linear12bit_2688x1520_regs,
          .hdr_mode = NO_HDR,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
      }, {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 225000,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0658,
          .reg_list = os04a10_hdr12bit_2688x1520_regs,
          .hdr_mode = HDR_X2,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0,//L->csi wr0
          .vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1,//M->csi wr2
      },
  };
```

##### v4l2_mbus_framefmt を指示して下さい {#struct-v4l2_mbus_framefmt}

【説明】

メディアバス上のフレームフォーマット

【定義】

```text
  struct v4l2_mbus_framefmt {
      __u32           width;
      __u32           height;
      __u32           code;
      __u32           field;
      __u32           colorspace;
      __u16           ycbcr_enc;
      __u16           quantization;
      __u16           xfer_func;
      __u16           reserved[11];
  };
```

【主要メンバー】

<!-- Source: English PDF p44, table unit 245 -->

| メンバー名 | 説明 |
| --- | --- |
| 幅 | フレーム幅 |
| 高さ | フレーム高さ |
| コード | MEDIA_BUS_FMTテーブルへの参照 |
| フィールド | V4L2_FIELD_NONE:フレーム出力モードV4L2_FIELD_INTERLACED:フィールド出力モード |

【例】

##### rkmodule_base_inf を指示して下さい {#struct-rkmodule_base_inf}

【説明】

基本的なモジュール情報。上位層はこの情報を使用して IQ と照合します。

【定義】

```text
  struct rkmodule_base_inf {
      char sensor[RKMODULE_NAME_LEN];
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p44, table unit 253 -->

| メンバー名 | 説明 |
| --- | --- |
| センサー | センサー名、センサードライバーから取得 |
| モジュール | モジュール名、DTS 設定から取得、モジュール データの対象 |
| レンズ | レンズ名、DTS 設定から取得、モジュール データに応じて |

【例】

##### rkmodule_fac_inf を指示して下さい {#struct-rkmodule_fac_inf}

【説明】

モジュール OTP ファクトリー情報

【定義】

```text
  struct rkmodule_fac_inf {
      __u32 flag;
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
      __u32 year;
      __u32 month;
      __u32 day;
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p45, table unit 261 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうか |
| モジュール | モジュール名、OTP から番号を取得、番号からモジュール名を取得 |
| レンズ | レンズ名、OTPから番号を取得、番号からレンズ名を取得 |
| 年 | 製造年（2012 年の場合は 12 など） |
| 月 | 生産月 |
| 日 | 製造日 |

【例】

##### rkmodule_awb_inf を指示して下さい {#struct-rkmodule_awb_inf}

【説明】

モジュールOTP awb測定情報

【定義】

```text
  struct rkmodule_awb_inf {
      __u32 flag;
      __u32 r_value;
      __u32 b_value;
      __u32 gr_value;
      __u32 gb_value;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p46, table unit 269 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうか |
| r_value | 現在のモジュールのAWB R測定情報 |
| b_value | AWB B 現在のモジュールの測定情報 |
| gr_value | 現在のモジュールのAWB GR測定情報 |
| gb_value | 現在のモジュールの AWB GB 測定情報 |
| golden_r_value | 代表的なモジュールの AWB R 測定情報 (プログラムされていない場合は 0 に設定) |
| golden_b_value | AWB B 典型的なモジュールの測定情報（プログラムされていない場合、0 に設定） |
| golden_gr_value | 代表的なモジュールの AWB GR 測定情報（プログラムされていない場合は 0 に設定） |
| golden_gb_value | 代表的なモジュールの AWB GB 測定情報（プログラムされていない場合は 0 に設定） |

【例】

##### rkmodule_lsc_inf を指示して下さい {#struct-rkmodule_lsc_inf}

【説明】

モジュール OTP lsc 測定情報

【定義】

```text
  struct rkmodule_lsc_inf {
      __u32 flag;
      __u16 lsc_w;
      __u16 lsc_h;
      __u16 decimal_bits;
      __u16 lsc_r[RKMODULE_LSCDATA_LEN];
      __u16 lsc_b[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gr[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gb[RKMODULE_LSCDATA_LEN];
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p47, table unit 277 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうか |
| lsc_w | lsc テーブルの実際の幅 |
| lsc_h | lsc テーブルの実際の高さ |
| decimal_bits | lsc 測定情報の小数点以下の桁数。それが利用できない場合は、0 に設定します。 |
| lsc_r | lsc r測定情報 |
| lsc_b | lsc b 測定情報 |
| lsc_gr | lsc gr測定情報 |
| lsc_gb | lsc gb測定情報 |

【例】

##### rkmodule_af_inf を指示して下さい {#struct-rkmodule_af_inf}

【説明】

モジュール OTP af 測定情報

【定義】

```text
  struct rkmodule_af_inf {
      __u32 flag; // Whether this group of information is a valid flag
      __u32 vcm_start; // vcm start current
      __u32 vcm_end; // vcm termination current
      __u32 vcm_dir; // vcm measurement direction
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p47, table unit 285 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうか |
| vcm_start | vcm 開始電流 |
| vcm_end | vcm 終了電流 |
| vcm_dir | vcm決定方向 |

【例】

##### rkmodule_inf を指示して下さい {#struct-rkmodule_inf}

【説明】

モジュール情報

【定義】

```text
  struct rkmodule_inf {
      struct rkmodule_base_inf base;
      struct rkmodule_fac_inf fac;
      struct rkmodule_awb_inf awb;
      struct rkmodule_lsc_inf lsc;
      struct rkmodule_af_inf af;
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p48, table unit 293 -->

| メンバー名 | 説明 |
| --- | --- |
| ベース | モジュールの基本情報 |
| ファック | モジュール OTP ファクトリー情報 |
| あーあ | モジュールOTP awb測定情報 |
| LSC | モジュール OTP lsc 測定情報 |
| AF | モジュール OTP af 測定情報 |

【例】

##### rkmodule_awb_cfg を指示して下さい {#struct-rkmodule_awb_cfg}

【説明】

モジュール OTP awb 構成情報

【定義】

```text
  struct rkmodule_awb_cfg {
      __u32 enable;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p48, table unit 301 -->

| メンバー名 | 説明 |
| --- | --- |
| 有効にする | awb 補正が有効かどうかを識別します |
| golden_r_value | 代表的なモジュールのAWB R測定情報 |
| golden_b_value | 代表的なモジュールのAWB B測定情報 |
| golden_gr_value | 代表的なモジュールのAWB GR測定情報 |
| golden_gb_value | 代表的なモジュールのAWB GB測定情報 |

【例】

##### rkmodule_lsc_cfg を指示して下さい {#struct-rkmodule_lsc_cfg}

【説明】

モジュール OTP lsc 構成情報

【定義】

```text
  struct rkmodule_lsc_cfg {
      __u32 enable;
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p49, table unit 309 -->

| メンバー名 | 説明 |
| --- | --- |
| 有効にする | lsc 補正が有効かどうかを識別します |

【例】

##### rkmodule_hdr_cfg を指示して下さい {#struct-rkmodule_hdr_cfg}

【説明】

hdr設定情報

【定義】

```text
  struct rkmodule_hdr_cfg {
      __u32 hdr_mode;
      struct rkmodule_hdr_esp esp;
  } __attribute__ ((packed));
  struct rkmodule_hdr_esp {
      enum hdr_esp_mode mode;
      union {
          struct {
              __u32 padnum;
              __u32 padpix;
          } lcnt;
          struct {
              __u32 efpix;
              __u32 obpix;
          } idcd;
      } val;
  };
```

【主要メンバー】

<!-- Source: English PDF p50, table unit 317 -->

| メンバー名 | 説明 |
| --- | --- |
| hdr_mode | NO_HDR=0 //normalモード HDR_X2=5 //hdr 2フレームモード HDR_X3=6 //HDR 3フレームモード |
| rkmodule_hdr_esp を指示して下さい | HDR特別モード |
| 列の hdr_esp_mode | HDR_NORMAL_VC=0 //ノーマル仮想チャンネルモード HDR_LINE_CNT=1 //ラインカウンターモード (AR0239) HDR_ID_CODE=2 //識別コードモード(IMX327) |

【例】

##### preisp_hdrae_exp_s を指示して下さい {#struct-preisp_hdrae_exp_s}

【説明】

HDR露出パラメータ

【定義】

```text
  struct preisp_hdrae_exp_s {
      unsigned int long_exp_reg;
      unsigned int long_gain_reg;
      unsigned int middle_exp_reg;
      unsigned int middle_gain_reg;
      unsigned int short_exp_reg;
      unsigned int short_gain_reg;
      unsigned int long_exp_val;
      unsigned int long_gain_val;
      unsigned int middle_exp_val;
      unsigned int middle_gain_val;
      unsigned int short_exp_val;
      unsigned int short_gain_val;
      unsigned char long_cg_mode;
      unsigned char middle_cg_mode;
      unsigned char short_cg_mode;
  };
```

【主要メンバー】

<!-- Source: English PDF p51, table unit 325 -->

| メンバー名 | 説明 |
| --- | --- |
| long_exp_reg | ロングフレーム露光レジスタ値 |
| long_gain_reg | ロングフレームゲインレジスタ値 |
| middle_exp_reg | 中フレーム露光レジスタ値 |
| middle_gain_reg; | 中間フレームゲインレジスタ値 |
| short_exp_reg | ショートフレーム露光レジスタ値 |
| short_gain_reg | ショートフレームゲインレジスタ値 |
| long_cg_mode | ロングフレーム変換ゲイン、0 LCG、1 HCG |
| middle_cg_mode | ミドルフレーム変換ゲイン、0 LCG、1 HCG |
| short_cg_mode | ショートフレーム変換ゲイン、0 LCG、1 HCG |

【説明】

preisp_hdrae_exp_s構造では、[キーメンバー]によって説明されたいくつかのパラメータに注意を払う必要があります。 暴露とレジスタに値を得るための式は、iq xmlにあります。 特定の変換のためのiq xmlフォーマットの説明を参照してください。 変換ゲインは、この機能をサポートするセンサー自体が必要です。 senosrがコンバージョンゲインをサポートしていない場合は、変換パラメータ、HDR2Xのために、あなたは2つの変数を渡すフレームと、ショートフレームと2つのパラメータをレジスタにセットする必要があります。

【例】

#### APIの簡単な説明 {#api-brief-description}

##### xxxx_set_fmt {#xxxx_set_fmt}

【説明】

センサーの出力フォーマットを設定します。

[文法]

```text
  static int xxxx_set_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[パラメータ]

<!-- Source: English PDF p51, table unit 337 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *fmt | パッドレベルのメディアバスフォーマット構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p52, table unit 339 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_get_fmt {#xxxx_get_fmt}

【説明】

センサーの出力フォーマットを取得します。

[文法]

```text
  static int xxxx_get_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[パラメータ]

<!-- Source: English PDF p52, table unit 346 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *fmt | パッドレベルのメディアバスフォーマット構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p52, table unit 348 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

MEDIA_BUS_FMTテーブルへの参照

##### xxxx_enum_mbus_code {#xxxx_enum_mbus_code}

【説明】

センサー出力バス形式を列挙します。

[文法]

```text
  static int xxxx_enum_mbus_code(struct v4l2_subdev *sd,
                                 struct v4l2_subdev_pad_config *cfg,
                                 struct v4l2_subdev_mbus_code_enum *code)
```

[パラメータ]

<!-- Source: English PDF p53, table unit 356 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *コード | メディア バス フォーマットの列挙構造体ポインタ | 出力 |

[戻り値]

<!-- Source: English PDF p53, table unit 358 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

さまざまな画像タイプに対応するフォーマットをまとめた次の表は、MEDIA_BUS_FMT 表 を参照

##### xxxx_enum_frame_sizes {#xxxx_enum_frame_sizes}

【説明】

センサーの出力サイズを列挙します。

[文法]

```text
  static int xxxx_enum_frame_sizes(struct v4l2_subdev *sd,
                              struct v4l2_subdev_pad_config *cfg,
                              struct v4l2_subdev_frame_size_enum *fse)
```

[パラメータ]

<!-- Source: English PDF p53, table unit 366 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *fse | メディアバスフレームサイズ構造体ポインタ | 出力 |

[戻り値]

<!-- Source: English PDF p53, table unit 368 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_g_frame_interval {#xxxx_g_frame_interval}

【説明】

センサー出力のfpsを取得します。

[文法]

```text
  static int xxxx_g_frame_interval(struct v4l2_subdev *sd,
                                   struct v4l2_subdev_frame_interval *fi)
```

[パラメータ]

<!-- Source: English PDF p54, table unit 375 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *フィ | パッドレベルのフレームレート構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p54, table unit 377 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_s_stream {#xxxx_s_stream}

【説明】

ストリームの入出力を設定します。

[文法]

```text
  static int xxxx_s_stream(struct v4l2_subdev *sd, int on)
```

[パラメータ]

<!-- Source: English PDF p54, table unit 384 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| に | 1: ストリーム出力を開始します。 0：ストリーム出力を停止 | 入力 |

[戻り値]

<!-- Source: English PDF p54, table unit 386 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_runtime_resume {#xxxx_runtime_resume}

【説明】

センサーの電源がオンになったときのコールバック関数。

[文法]

```text
  static int xxxx_runtime_resume(struct device *dev)
```

[パラメータ]

<!-- Source: English PDF p55, table unit 393 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *開発 | デバイス構造ポインタ | 入力 |

[戻り値]

<!-- Source: English PDF p55, table unit 395 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_runtime_suspend {#xxxx_runtime_suspend}

【説明】

センサーの電源がオフになったときのコールバック関数。

[文法]

```text
  static int xxxx_runtime_suspend(struct device *dev)
```

[パラメータ]

<!-- Source: English PDF p55, table unit 402 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *開発 | デバイス構造ポインタ | 入力 |

[戻り値]

<!-- Source: English PDF p55, table unit 404 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_set_ctrl {#xxxx_set_ctrl}

【説明】

各コントロールの値を設定します。

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p56, table unit 411 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2_ctrlの構造のポインター | 入力 |

[戻り値]

<!-- Source: English PDF p56, table unit 413 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxx_enum_frame_interval {#xxx_enum_frame_interval}

【説明】

センサーがサポートするフレーム間隔パラメーターを列挙します。

[文法]

```text
  static int xxxx_enum_frame_interval(struct v4l2_subdev *sd,
                      struct v4l2_subdev_pad_config *cfg,
                      struct v4l2_subdev_frame_interval_enum *fie)
```

[パラメータ]

<!-- Source: English PDF p56, table unit 420 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | サブデバイスインスタンス | 入力 |
| *cfg | パッド設定パラメータ | 入力 |
| *フィー | フレーム間隔パラメータ | 出力 |

[戻り値]

<!-- Source: English PDF p56, table unit 422 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_g_mbus_config {#xxxx_g_mbus_config}

【説明】

サポートされているバス構成を取得します。たとえば、MIPI を使用する場合、センサーが複数の MIPI 送信モードをサポートしている場合、センサーが現在使用している MIPI モードに従ってパラメータをアップロードできます。

[文法]

```text
  static int xxxx_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
```

[パラメータ]

<!-- Source: English PDF p57, table unit 429 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *構成 | バス構成パラメータ | 出力 |

[戻り値]

<!-- Source: English PDF p57, table unit 431 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_get_selection {#xxxx_get_selection}

【説明】

トリミングパラメータを設定します。 ISP 入力の幅には 16 の位置合わせが必要で、高さには 8 の位置合わせが必要です。センサー出力解像度がアライメントを満たしていない場合、またはセンサー出力解像度が標準解像度ではない場合、この機能を実装して入力 ISP 解像度をクロップすることができます。

[文法]

```text
  static int xxxx_get_selection(struct v4l2_subdev *sd,
  struct v4l2_subdev_pad_config *cfg,
  struct v4l2_subdev_selection *sel)
```

[パラメータ]

<!-- Source: English PDF p57, table unit 438 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | サブデバイスインスタンス | 入力 |
| *cfg | パッド設定パラメータ | 入力 |
| *セル | 切断パラメータ | 出力 |

[戻り値]

<!-- Source: English PDF p57, table unit 440 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### ドライブの移行手順 {#drive-migration-steps}

##### 1. 標準 I2C サブデバイス ドライバー部分を実装します。 {#1-implement-the-standard-i2c-sub-device-driver-part}

1.1 i2c_driver命令に従って次のメンバーを実装する:

構造体 driver.name

構造体 driver.pm

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明: 1)。 CIS 機器リソースの取得は、主に DTS ファイルで定義されたリソースを分析することです。「CIS デバイス登録 (DTS)」を参照してください。

1.1) RK の私的リソース定義は、命名方法は次のとおりです。ロックチップ、カメラモジュールxxx、リソースのこの部分は、ドライバーが IQ 効果パラメータの一致を決定するためにユーザー モードの camera_engine にアップロードされます。

1.2) CIS 機器リソース定義、RK 関連のリファレンス ドライバーには通常、次の項目が含まれます。

<!-- Source: English PDF p58, table unit 452 -->

| メンバー名 | 説明 |
| --- | --- |
| CIS デバイスの動作基準クロック | 外部の独立した水晶発振器ソリューションを取得する必要はありません。 RK リファレンス デザインは通常、AP 出力クロックを使用します。このソリューションを取得する必要があり、一般名は xvclk です。 |
| CIS デバイス制御 GPIO | 例: レスト ピン、パワーダウン ピン |
| CIS機器制御電源 | 実際のハードウェア設計に従って、gpio、レギュレータなどの適合するソフトウェア電源制御リソースを取得します。 |

1.3) CIS デバイス ID 番号のチェック。上記の手順で必要なリソースを取得した後、ドライバーがデバイス ID 番号を読み取ってハードウェアの精度をチェックすることをお勧めします。もちろん、この手順は必要ありません。

1.4) CIS v4l2 機器およびメディア エンティティの初期化。

v4l2 サブデバイス: v4l2_i2c_subdev_init、RK CIS ドライバーは、ユーザーモード rk_aiq のデバイスノードをアクセスし、このデバイスノードを介して露出制御を実現するために、サブデベロッパーが必要です。

媒体の実体: media_entity_init

2\. 主に次の3メンバーを実装するv4l2サブデバイスドライバを実装するためのv4l2_subdev_opsの指示を参照してください。

```text
  struct v4l2_subdev_core_ops
  struct v4l2_subdev_video_ops
  struct v4l2_subdev_pad_ops
```

2.1 コールバック関数の実装を説明するために、v4l2_subdev_core_ops を指示する参照。これは主に次のコールバックを実行します。

```text
.s_power.ioctl
.compat_ioctl32
```

主に ioctl によって実装される RK プライベート制御コマンドには次のものが含まれます。

<!-- Source: English PDF p59, table unit 464 -->

| メンバー名 | 説明 |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | DTSファイル(モジュール名など)で定義されたモジュール情報、このコマンドでcamera_engineをアップロード |
| RKMODULE_AWB_CFG | モジュールOTP情報を有効にすると、camera_engineは典型的なモジュールAWBの口径測定値をこのコマンドで送信し、CISのドライバーは現在のモジュールAWB口径測定値と相関し、R/B利益値を生成し、CIS MWBモジュールにセットします。 |
| RKMODULE_LSC_CFG | モジュールOTP情報が有効化されると、camera_engineはLSCの校正値を制御し、このコマンドで有効にすることができます。 |
| PREISP_CMD_SET_HDRAE_EXP | HDR 露出設定の詳細は、このドキュメントを参照してください。 preisp_hdrae_exp_s |
| RKMODULE_SET_HDR_CFG | HDR モードを設定します。通常と HDR の切り替えを実現できます。HDR と通常の 2 セットの構成情報を調整するために駆動する必要があります。詳細については、このドキュメントを参照してください。 struct rkmodule_hdr_cfg |
| RKMODULE_GET_HDR_CFG | 現在のHDRモードを取得し、このドキュメントのstruct rkmodule_hdr_cfgを参照してください |
| RKMODULE_SET_CONVERSION_GAIN | 変換ゲイン機能を備えた imx347、os04a10 センサーなどのリニア モードの変換ゲインを設定します。高い変換変換ゲインは、低照度下でより良い S/N 比を得ることができます。センサーが変換ゲインをサポートしていない場合、実現できない可能性があります。 |

2.2 コールバック関数の実現について説明するために、v4l2_subdev_video_ops を指示する参照。これは主に次のコールバック関数を実現しています。

<!-- Source: English PDF p60, table unit 466 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_stream | データストリームを切り替える機能です。 mipi clk が連続モードの場合、データ ストリームはこのコールバック関数で開かれている必要があります。データストリームが事前にオープンされている場合、MIPI LP ステータスは認識されません。 |
| .g_frame_interval | フレーム間隔パラメータ(フレームレート)の取得 |
| .g_mbus_config | バス構成を取得します。 MIPI インターフェイスの場合、センサー ドライバーが異なるレーン構成をサポートしている場合、または HDR をサポートしている場合、このインターフェイスは現在のセンサー動作モードで MIPI 構成を返します。 |

2.3 コールバック関数の実現について説明するために、主に次のコールバック関数を実現するために、v4l2_subdev_pad_ops を指示する参照:

<!-- Source: English PDF p60, table unit 468 -->

| メンバー名 | 説明 |
| --- | --- |
| .enum_mbus_code | 現在の CIS ドライバーでサポートされているデータ形式を列挙します。 |
| .enum_frame_size | 現在の CIS ドライバーでサポートされている解像度を列挙します。 |
| .get_fmt | RKISP ドライバーは、このコールバックを通じて CIS によって出力されたデータ形式を取得します。これは実現する必要があります。 Bayer raw センサー、SOC yuv センサー、および BW raw センサーによって出力されるデータ タイプの定義については、フィールド出力モードのサポートについては MEDIA_BUS_FMT テーブルを参照してください。struct v4l2_mbus_framefmt の定義を参照してください。 |
| .set_fmt | 実現する必要があるCISドライバーの出力データ形式と解像度を設定します。 |
| .enum_frame_interval | センサーがサポートするフレーム間隔 (解像度を含む) を列挙します。 |
| .get_selection | トリミングパラメータを設定します。ISP 入力の幅には 16 の位置合わせが必要で、高さには 8 の位置合わせが必要です。 |

2.4 struct v4l2_ctrl_opsの実装の説明を参照し、主に次のコールバックを実行します。

<!-- Source: English PDF p60, table unit 470 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | RKISP ドライバーと camera_engine は、異なるコマンドを設定することで CIS の露出制御を実現します。 |

各コントロール ID を実装するには、CIS ドライバー V4L2 コントロールのリストを参照してください。次の ID は情報取得カテゴリに属し、実装のこの部分は標準の整数メニュー コントロールに従って実装されます。

<!-- Source: English PDF p61, table unit 472 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_LINK_FREQ | 標準定義のinCISドライバV4L2コントロールリストを参照してください。現在、RKISPドライバは、このコマンドに応じてMIPIバス周波数を取得します。 |
| V4L2_CID_PIXEL_RATE | MIPI バスのため: pixel_rate = link_freq * 2 * nr_of_lanes/bits_per_sample |
| V4L2_CID_HBLANK | 標準定義の inCIS ドライバー V4L2 制御リストを参照してください。 |
| V4L2_CID_VBLANK | CIS ドライバー V4L2 コントロール リストの標準定義を参照してください。 |

RK camera_engineは、上記のコマンドで露出を計算するために必要な情報を取得し、その公式は次のようになります。

##### 計算式 {#formula}

```text
line_time = HTS / PIXEL_RATE;
PIXEL_RATE = HTS * VTS * FPS
HTS = sensor_width_out + HBLANK;
VTS = sensor_height_out + VBLANK;
```

それらの中、次のIDは制御カテゴリに属し、RK camera_engineは、このタイプのコマンドでCISを制御します

<!-- Source: English PDF p61, table unit 480 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_VBLANK | VBLANK を調整し、フレーム レートと最大露光時間を調整します。 |
| V4L2_CID_EXPOSURE | 露光時間を設定します。単位は露光ライン数です。 |
| V4L2_CID_ANALOGUE_GAIN | 露出ゲインを設定します。実際の合計ゲイン = アナログ ゲイン * デジタル ゲイン。単位：ゲインレジスタ値 |

##### 3. . CIS ドライバーは、ハードウェアのデータインタフェース情報の定義を含まない。 CISデバイスとAP間のインターフェース接続関係は、DTSデバイスノードのポートによって反映されます。 ポート情報に関するCISデバイス登録(DTS)の記述を参照してください。 4. . CIS リファレンスドライバーリスト {#3-cis-driver-does-not-involve-the-definition-of-hardware-data-interface-information-the-interface-connection-relationship-between-cis-device-and-ap-is-reflected-by-the-port-of-the-dts-device-node-refer-to-cis-device-registration-dts--description-of-port-information-4-cis-reference-driver-list}

## VCMドライブ {#vcm-drive}

### VCM デバイス登録 (DTS) {#vcm-device-registration-dts}

##### RK VCM ドライバーのプライベートパラメーターの説明: {#rk-vcm-driver-private-parameter-description}

<!-- Source: English PDF p62, table unit 485 -->

| 名前 | 説明 |
| --- | --- |
| 始動電流 | VCM は、モジュール レンズの可動ストロークの最近端から移動するようにモジュール レンズを駆動するだけです (モジュール遠焦点)。このときのVCMドライバICの出力電流値を起動電流とします。 |
| 定格電流 | VCM はモジュール レンズをモジュール レンズの可動ストロークの遠端まで押し込むだけです (モジュールは焦点に近い)。このときの VCM ドライバー IC の出力電流値が定格電流として定義されます。 |
| VCM電流出力モード | VCM動作中に発振が発生します。 VCM ドライバ IC の電流出力の変化では、発振を最小限に抑えるために vcm の発振周期を考慮する必要があります。出力モードによって、出力電流が目標値に変化する時間が決まります。 |

```text
  vm149c: vm149c@0c { // vcm driver configuration, this set up is required when supporting AF
      compatible = "silicon touch,vm149c";
      status = "okay";
      reg = <0x0c>;
      rockchip,vcm-start-current = <0>;// Starting current of the motor
      rockchip,vcm-rated-current = <100>; // Motor rated current
      rockchip,vcm-step-mode = <4>; // Current output mode of motor drive IC
      rockchip,camera-module-index = <0>; // Module number
      rockchip,camera-module-facing = "back"; // Module orientation, there are "back" and "front"
  };
  ov13850: ov13850@10 {
      ......
      lens-focus = <&vm149c>; // vcm driver set up, need to have this set up when supporting AF
      ......
  };
```

### VCM ドライバーの説明 {#vcm-driver-description}

#### データ型の簡単な説明 {#brief-description-of-data-type-1}

##### i2c_driver を指示して下さい {#struct-i2c_driver-1}

【説明】

i2c デバイスドライバー情報の定義

【定義】

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p63, table unit 495 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | デバイスドライバモデルドライバーは、DTS登録デバイスと一致するドライバ名とof_match_tableを主として含んでいます。 of_match_table の互換性のあるフィールドが dts ファイル内の互換性のあるフィールドにマッチすると、.probe 関数は呼び出されます。 |
| @id_table | このドライバがサポートするI2Cデバイスのリスト カーネルがof_match_tableと一致するdts登録デバイスを使用しない場合、カーネルはこのテーブルを使用してマッチングします |
| @プローブ | デバイス バインディングのコールバック |
| @削除 | デバイスのバインド解除のコールバック |

【例】

```text
  static const struct i2c_device_id vm149c_id_table[] = {
      { VM149C_NAME, 0 },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(i2c, vm149c_id_table);
  static const struct of_device_id vm149c_of_table[] = {
      { .compatible = "silicon touch,vm149c" },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(of, vm149c_of_table);
  static const struct dev_pm_ops vm149c_pm_ops = {
      SET_SYSTEM_SLEEP_PM_OPS(vm149c_vcm_suspend, vm149c_vcm_resume)
      SET_RUNTIME_PM_OPS(vm149c_vcm_suspend, vm149c_vcm_resume, NULL)
  };
  static struct i2c_driver vm149c_i2c_driver = {
      .driver = {
          .name = VM149C_NAME,
          .pm = &vm149c_pm_ops,
          .of_match_table = vm149c_of_table,
      },
      .probe = &vm149c_probe,
      .remove = &vm149c_remove,
      .id_table = vm149c_id_table,
  };
  module_i2c_driver(vm149c_i2c_driver);
```

##### v4l2_subdev_core_ops を指示して下さい {#struct-v4l2_subdev_core_ops-1}

【説明】

サブ開発用のコア運用コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
                             unsigned long arg);
  #endif
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p64, table unit 504 -->

| メンバー名 | 説明 |
| --- | --- |
| .ioctl | V4L2 コアの ioctl() syscall ハンドラーの最後で呼び出されます。ドライバーで使用されるプライベート ioctl のサポートを提供するために使用されます。 |
| .compat_ioctl32 | 32 ビット アプリケーションが 64 ビット カーネルを使用するときに、ユーザー空間との間で受け渡されるデータを修正するために呼び出されます。ユーザー空間との間で受け渡されるデータを修正するために。 |

【例】

```text
  static const struct v4l2_subdev_core_ops vm149c_core_ops = {
      .ioctl = vm149c_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = vm149c_compat_ioctl32
  #endif
  };
```

現在、モーターの動きの時間情報を問い合わせるために、次のプライベート ioctl が使用されています。

```text
RK_VIDIOC_VCM_TIMEINFO
```

##### v4l2_ctrl_ops を指示して下さい {#struct-v4l2_ctrl_ops-1}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
     int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
     int (*try_ctrl)(struct v4l2_ctrl *ctrl);
     int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p65, table unit 515 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | この制御の新しい値を取得します。 一般的に、揮発性(通常読み取り専用)制御に関連しているだけでなく、電流信号強度を継続的に返す制御など。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは必須です。 これらのオプスが呼び出されると、ctrl-&gt;handler- &gt;lock が保持されているため、そのハンドラが保有する制御にアクセスできない。 |

【例】

```text
  static const struct v4l2_ctrl_ops vm149c_vcm_ctrl_ops = {
      .g_volatile_ctrl = vm149c_get_ctrl,
      .s_ctrl = vm149c_set_ctrl,
  };
```

vm149c_get_ctrlおよびvm149c_set_ctrlは、次の制御をサポートしています

```text
V4L2_CID_FOCUS_ABSOLUTE
```

#### APIの簡単な説明 {#api-brief-description-1}

##### xxxx_get_ctrl {#xxxx_get_ctrl}

【説明】

モーターの移動位置を取得します。

[文法]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p65, table unit 527 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p66, table unit 529 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_set_ctrl {#xxxx_set_ctrl-1}

【説明】

モーターの移動位置を設定します。

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p66, table unit 536 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p66, table unit 538 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
xxxx_ioctl xxxx_compat_ioctl
```

【説明】

カスタム ioctl の実現機能には、主にモーターの動作の時間情報を取得することが含まれます。

カスタムRK_VIDIOC_COMPAT_VCM_TIMEINFOを実装しました。

[文法]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[パラメータ]

<!-- Source: English PDF p66, table unit 546 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p67, table unit 548 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### ドライブの移行手順 {#drive-migration-steps-1}

##### 1. 標準の i2c サブデバイス ドライバー部分を実装します。 {#1-implement-the-standard-i2c-sub-device-driver-part-1}

1.1 struct i2c_driverの説明によると、次の部品は主に実現します。

構造体 driver.name

構造体 driver.pm

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明:

1\。 VCM 機器リソースの取得。主に DTS リソースを取得します。VCM デバイス登録（DTS）を参照してください。

1.1) RK プライベート リソース定義、rockchip、camera-module-xxx などの命名方法。主に、一致する機器パラメータとカメラ機器を提供します。

1.2) VCM パラメータ定義、rockchip、vcm-xxx などの命名方法。主にハードウェア パラメータに関連し、開始電流、定格電流、動作モード、パラメータはモータ動作の範囲と速度に関連します。

2\。 VCM v4l2 デバイスとメディア エンティティの初期化。

v4l2 サブデバイス: v4l2_i2c_subdev_init、RK VCM ドライバーは、ユーザーモード camera_engine のデバイスノードをアクセスし、このデバイスノードを介してフォーカス制御を実現するために、サブデベロッパが必要です。

媒体の実体: media_entity_init;

3\。 RK AF アルゴリズムは、モジュール レンズの可動ストローク全体の位置パラメータを [0,64] として定義します。 VCM駆動電流に対するモジュールレンズ全体の可動ストロークの対応変動範囲は[起動電流、定格電流]となります。これら 2 つの間のマッピング変換関係を関数内で実装することをお勧めします。

##### 2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。 {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数の実装を説明するために、主に次のコールバック関数を実行するために、v4l2_subdev_core_opsを参照してください。

```text
.ioctl.compat_ioctl32
```

このコールバックは主に、以下を含む RK プライベート制御コマンドを実装します。

<!-- Source: English PDF p68, table unit 572 -->

| メンバー名 | 説明 |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | camera_engineはレンズの動きに必要な時間を得るためにこのコマンドを使用し、レンズが止まる時とCISフレームの露出期間がこのコマンドに基づいてレンズの移動時間と重複するかどうかを判断します。レンズの移動時間とレンズの移動距離、VCMドライバ ic 現在の出力モードは関連しています。 |

2.2 コールバック関数を実装する v4l2_ctrl_ops の説明を参照します。これは、主に次のコールバック関数を実行します。

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl と .s_ctrl は、標準 v4l2 制御で次のコマンドを実行します。

<!-- Source: English PDF p68, table unit 576 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | camera_engineは、このコマンドを使用してレンズの絶対位置を設定および取得します。 RK AFアルゴリズムでは、レンズの可動ストローク全体の位置パラメータは[0,64]として定義されます。 |

## フラッシュライトドライバー {#flashlight-driver}

### FLASHLight Device Registration (DTS) {#flashlight-device-registration-dts}

##### SGM378 DTSの参照: {#sgm378-dts-reference}

```text
  &i2c1 {
      ...
      sgm3784: sgm3784@30 {//Flash equipment
          #address-cells = <1>;
          #size-cells = <0>;
          compatible = "sgmicro,gsm3784";
          reg = <0x30>;
          rockchip,camera-module-index = <0>;//The flash corresponds to the camera module number
          rockchip,camera-module-facing = "back";//The flash corresponds to the orientation of the camera module
          enable-gpio = <&gpio2 RK_PB4 GPIO_ACTIVE_HIGH>;//enable gpio
          strobe-gpio = <&gpio1 RK_PA3 GPIO_ACTIVE_HIGH>;//flash trigger gpio
          status = "okay";
          sgm3784_led0: led@0 {//led0 device information
              reg = <0x0>;//index
              led-max-microamp = <299200>;//Torch mode maximum current
              flash-max-microamp = <1122000>;//flash mode maximum current
              flash-max-timeout-us = <1600000>;//maximum flash time
          };
          sgm3784_led1: led@1 {//led1 device information
              reg = <0x1>;//index
              led-max-microamp = <299200>;//Torch mode maximum current
              flash-max-microamp = <1122000>;//flash mode maximum current
              flash-max-timeout-us = <1600000>;//maximum flash time
          };
      };
      ...
      ov13850: ov13850@10 {
          ...
          flash-leds = <&sgm3784_led0 &sgm3784_led1>;//The flash device is hooked to the camera
          ...
      };
      ...
  }
```

##### GPIO, PWM control dts reference: {#gpio-pwm-control-dts-reference}

```text
  flash_ir: flash-ir {
          status = "okay";
          compatible = "led,rgb13h";
          label = "pwm-flash-ir";
          led-max-microamp = <20000>;
          flash-max-microamp = <20000>;
          flash-max-timeout-us = <1000000>;
          pwms=<&pwm3 0 25000 0>;
          //enable-gpio = <&gpio0 RK_PA1 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &i2c1 {
      imx415: imx415@1a {
          ...
          flash-leds = <&flash_ir>;
          ...
      }
  }
```

##### 注: {#note}

1\。ソフトウェアは補助光の種類に応じて処理フローを区別する必要があります。赤外線補助光の場合、ハードウェア タイプを識別するために dts 補助光ノード ラベルに ir という単語が含まれている必要があり、LED 補助光の ir フィールドは削除できます。

2\。このシングルピン制御のハードウェア回路には 2 つの状況があり、1 つは明るさを固定する場合と、GPIO 制御を直接使用する場合です。もう 1 つは、pwm を使用して制御可能な輝度で、デューティ サイクル、dts pwms または Enable-gpio を調整して輝度を設定し、2 つの構成のいずれかを選択します。

### FLASHLight driver description {#flashlight-driver-description}

#### データ型の簡単な説明 {#brief-description-of-data-type-2}

##### i2c_driver を指示して下さい {#struct-i2c_driver-2}

【説明】

i2c デバイスドライバー情報の定義

【定義】

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p70, table unit 597 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | デバイスドライバモデルドライバーは、DTS登録デバイスと一致するドライバ名とof_match_tableを主として含んでいます。 of_match_table の互換性のあるフィールドが dts ファイル内の互換性のあるフィールドにマッチすると、.probe 関数は呼び出されます。 |
| @id_table | このドライバがサポートするI2Cデバイスのリスト カーネルがof_match_tableと一致するdts登録デバイスを使用しない場合、カーネルはこのテーブルを使用してマッチングします |
| @プローブ | デバイス バインディングのコールバック |
| @削除 | デバイスのバインド解除のコールバック |

【例】

```text
  static const struct i2c_device_id sgm3784_id_table[] = {
      { SGM3784_NAME, 0 },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(i2c, sgm3784_id_table);
  static const struct of_device_id sgm3784_of_table[] = {
      { .compatible = "sgmicro,sgm3784" },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(of, sgm3784_of_table);
  static const struct dev_pm_ops sgm3784_pm_ops = {
      SET_RUNTIME_PM_OPS(sgm3784_runtime_suspend, sgm3784_runtime_resume, NULL)
  };
  static struct i2c_driver sgm3784_i2c_driver = {
      .driver = {
          .name = sgm3784_NAME,
          .pm = &sgm3784_pm_ops,
          .of_match_table = sgm3784_of_table,
      },
      .probe = &sgm3784_probe,
      .remove = &sgm3784_remove,
      .id_table = sgm3784_id_table,
  };
  module_i2c_driver(vm149c_i2c_driver);
```

##### v4l2_subdev_core_ops を指示して下さい {#struct-v4l2_subdev_core_ops-2}

【説明】

サブ開発用のコア運用コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p71, table unit 607 -->

| メンバー名 | 説明 |
| --- | --- |
| .ioctl | V4L2 コアの ioctl() syscall ハンドラーの最後で呼び出されます。ドライバーで使用されるプライベート ioctl のサポートを提供するために使用されます。 |
| .compat_ioctl32 | 32 ビット アプリケーションが 64 ビット カーネルを使用するときに、ユーザー空間との間で受け渡されるデータを修正するために呼び出されます。ユーザー空間との間で受け渡されるデータを修正するために。 |

【例】

```text
  static const struct v4l2_subdev_core_ops sgm3784_core_ops = {
      .ioctl = sgm3784_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = sgm3784_compat_ioctl32
  #endif
  };
```

現在、フラッシュ点灯時間情報の問い合わせには以下のプライベート ioctl を使用しています。

```text
RK_VIDIOC_FLASH_TIMEINFO
```

##### v4l2_ctrl_ops を指示して下さい {#struct-v4l2_ctrl_ops-2}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p72, table unit 618 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | この制御の新しい値を取得します。 一般的に、揮発性(通常読み取り専用)制御に関連しているだけでなく、電流信号強度を継続的に返す制御など。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは必須です。 これらのオプスが呼び出されると、ctrl-&gt;handler- &gt;lock が保持されているため、そのハンドラが保有する制御にアクセスできない。 |

【例】

```text
  static const struct v4l2_ctrl_ops sgm3784_ctrl_ops[LED_MAX] = {
      [LED0] = {
          .g_volatile_ctrl = sgm3784_led0_get_ctrl,
          .s_ctrl = sgm3784_led0_set_ctrl,
      },
      [LED1] = {
          .g_volatile_ctrl = sgm3784_led1_get_ctrl,
          .s_ctrl = sgm3784_led1_set_ctrl,
      }
  };
```

#### APIの簡単な説明 {#api-brief-description-2}

##### xxxx_set_ctrl {#xxxx_set_ctrl-2}

【説明】

フラッシュモード、電流、フラッシュタイムアウト時間を設定します。

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p72, table unit 628 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p72, table unit 630 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_get_ctrl {#xxxx_get_ctrl-1}

【説明】

Get the flash fault status.

[文法]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p73, table unit 637 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p73, table unit 639 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
xxxx_ioctl xxxx_compat_ioctl
```

【説明】

カスタム ioctl の実装機能には、主にフラッシュ ライトの時刻情報の取得、

カスタムRK_VIDIOC_COMPAT_FLASH_TIMEINFOを実装しました。

[文法]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[パラメータ]

<!-- Source: English PDF p73, table unit 647 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p73, table unit 649 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### ドライブの移行手順 {#drive-migration-steps-2}

通常のgpioが直接ledsを制御するためには、kernel/drivers/leds/leds-rgb13h.cおよびkernel/Documentation/devicetree/bindings/leds/leds-rgb13h.txtを参照してください

懐中電灯ドライバーICは以下のように移植できます。

##### 1. 標準の i2c サブデバイス ドライバー部分を実装します。 {#1-implement-the-standard-i2c-sub-device-driver-part-2}

1.1 struct i2c_driverの説明によると、次の部品は主に実現します。

構造体 driver.name

構造体 driver.pm

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明:

1\。フラッシュライト デバイス リソースの取得 (主に DTS リソースを取得するため) については、「フラッシュライト デバイス登録 (DTS)」を参照してください。

1.1) RK プライベート リソース定義、rockchip、camera-module-xxx などの命名方法。主に、一致する機器パラメータとカメラ機器を提供します。

. . フラッシュ装置の名前:

デュアル LED フラッシュの場合は、led0 と LED1 のデバイス名を使用して区別します。

```text
  /* NOTE: to distinguish between two led
   * name: led0 meet the main led
   * name: led1 meet the secondary led
   */
  snprintf(sd->name, sizeof(sd->name),
           "m%02d_%s_%s_led%d %s",
           flash->module_index, facing,
           SGM3784_NAME, i, dev_name(sd->dev));
```

3\。 FLASH v4l2 デバイスとメディア エンティティの初期化。

v4l2 サブデバイス: v4l2_i2c_subdev_init、RK の懐中電灯のドライバーは、ユーザーモード camera_engine がアクセスする独自のデバイスノードを持っているように subdev を必要とし、このデバイスノードを介して led 制御を実現しました。

媒体の実体: media_entity_init;

##### 2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。 {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-1}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数の実装を説明するために、主に次のコールバック関数を実行するために、v4l2_subdev_core_opsを参照してください。

```text
.ioctl.compat_ioctl32
```

このコールバックは主に、以下を含む RK プライベート制御コマンドを実装します。

<!-- Source: English PDF p75, table unit 676 -->

| メンバー名 | 説明 |
| --- | --- |
| RK_VIDIOC_FLASH_TIMEINFO | camera_engineは、LEDが点灯する時間を取得するため、このコマンドを使用して、CISフレームの露出時間がフラッシュが点灯した後にかどうかを判断します。 |

2.2 コールバック関数を実装する v4l2_ctrl_ops の説明を参照します。これは、主に次のコールバック関数を実行します。

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl と .s_ctrl は、標準 v4l2 制御で次のコマンドを実行します。

<!-- Source: English PDF p75, table unit 680 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_FLASH_FAULT | フラッシュ障害情報の取得 |
| V4L2_CID_FLASH_LED_MODE | LEDモードV4L2_FLASH_LED_MODE_NONE V4L2_FLASH_LED_MODE_TORCH V4L2_FLASH_LED_MODE_FLASHを置きます |
| V4L2_CID_FLASH_STROBE | 懐中電灯のオンを制御する |
| V4L2_CID_FLASH_STROBE_STOP | 制御発光禁止 |
| V4L2_CID_FLASH_TIMEOUT | フラッシュモードの最大連続発光時間を設定します。 |
| V4L2_CID_FLASH_INTENSITY | フラッシュモードの電流を設定する |
| V4L2_CID_FLASH_TORCH_INTENSITY | トーチモード電流を設定する |

## FOCUS ZOOM P-IRISドライバー {#focus-zoom-p-iris-driver}

ここでいう駆動とは、ステッピングモーターにより制御されるオートフォーカス（FOCUS）、ズーム（ZOOM）、オートアイリス（P-IRIS）のことを指します。同じステッピング モーター制御方法とハードウェア設計要素により、3 つの機能ドライブが 1 つのドライブに統合されています。 SPI 制御チップなど、使用されるドライバー チップに応じて、ドライバーを SPI フレーム サブデバイスにパッケージ化できます。この章では、MP6507 および MS41908 ドライバー チップ周辺でドライバーが実装する必要があるデータ構造、フレームワーク、および注意事項について説明します。

### MP6507デバイス登録(DTS) {#mp6507-device-registrationdts}

```text
  mp6507: mp6507 {
      status = "okay";
      compatible = "monolithicpower,mp6507";
      #pwm-cells = <3>;
      pwms = <&pwm6 0 25000 0>,
             <&pwm10 0 25000 0>,
             <&pwm9 0 25000 0>,
             <&pwm8 0 25000 0>;
      pwm-names = "ain1","ain2","bin1","bin2";
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
      iris_en-gpios  = <&gpio0 RK_PC2 GPIO_ACTIVE_HIGH>;
      focus_en-gpios  = <&gpio0 RK_PC3 GPIO_ACTIVE_HIGH>;
      zoom_en-gpios  = <&gpio0 RK_PC0 GPIO_ACTIVE_HIGH>;
      iris-step-max = <80>;
      focus-step-max = <7500>;
      zoom-step-max = <7500>;
      iris-start-up-speed = <1200>;
      focus-start-up-speed = <1200>;
      focus-max-speed = <2500>;
      zoom-start-up-speed = <1200>;
      zoom-max-speed = <2500>;
      focus-first-speed-step = <8>;
      zoom-first-speed-step = <8>;
      focus-speed-up-table = < 1176 1181 1188 1196
                               1206 1217 1231 1246
                               1265 1286 1309 1336
                               1365 1396 1429 1464
                               1500 1535 1570 1603
                               1634 1663 1690 1713
                               1734 1753 1768 1782
                               1793 1803 1811 1818>;
      focus-speed-down-table = < 1796 1788 1779 1768
                                 1756 1743 1728 1712
                                 1694 1674 1653 1630
                                 1605 1580 1554 1527
                                 1500 1472 1445 1419
                                 1394 1369 1346 1325
                                 1305 1287 1271 1256
                                 1243 1231 1220 1211
                                 1203 1195 1189 1184
                                 1179 1175>;
      zoom-speed-up-table = < 1198 1205 1212 1220
                              1228 1238 1249 1260
                              1272 1285 1299 1313
                              1328 1343 1359 1375
                              1390 1406 1421 1436
                              1450 1464 1477 1489
                              1500 1511 1521 1529
                              1537 1544 1551>;
      zoom-speed-down-table = < 1547 1540 1531 1522
                                1511 1499 1487 1473
                                1458 1443 1426 1409
                                1392 1375 1357 1340
                                1323 1306 1291 1276
                                1262 1250 1238 1227
                                1218 1209 1202 1195
                                1189 1184 1179 1175
                                1171 1168>;
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          lens-focus = <&mp6507>;
          ...
      }
  }
  &pwm6 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm6m1_pins_pull_up>;
  };
  &pwm8 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm8m1_pins_pull_down>;
      center-aligned;
  };
  &pwm9 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm9m1_pins_pull_down>;
      center-aligned;
  };
  &pwm10 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm10m1_pins_pull_down>;
  };
```

##### RK プライベート定義の説明: {#rk-private-definition-description}

<!-- Source: English PDF p78, table unit 688 -->

| メンバー名 | 説明 |
| --- | --- |
| ロックチップ、カメラ-モジュール-インデックス | カメラのシリアル番号、フィールド一致カメラ |
| ロックチップ、カメラ-モジュール-面 | カメラの向き、フィールドマッチングカメラ |
| iris_en-gpiosの | IRIS が GPIO を有効にする |
| focus_en-gpiosの | フォーカス有効 GPIO |
| zoom_en-gpiosの | ズーム有効 GPIO |
| ロックチップ、アイリス - ステップマックス | P-IRIS ステッピング モーターは最大ステップ数を移動します |
| ロックチップ、フォーカス-ステップ-マックス | フォーカスステッピングモーターが移動できる最大ステップ数 |
| ズームステップ-最高 | ズームステッピングモーターが移動できる最大ステップ数 |
| アイリス起動速度 | IRISで使用するステッピングモーターの起動速度 |
| フォーカス-起動-速度 | フォーカスで使用されるステッピングモーターの開始速度 |
| 焦点最高速度 | フォーカスで使用されるステッピングモーターの最大動作速度 |
| ズーム起動速度 | ズームで使用するステッピングモーターの起動速度 |
| ズームマックス - 最大速度 | ズームで使用するステッピングモーターの最高動作速度 |
| 焦点優先速度ステップ | フォーカスを開始する速度のステップ数と、その後の加速間隔でステップ数が比例して増加するため、各速度段階の実行時間ができるだけ同じになります。 |
| ズームファーストスピードステップ | ズームの開始速度で段数が増加し、その後の加速間隔で段数が比例して増加し、各速度ステージの実行時間がほぼ同じに近いため |
| 焦点速度- アップテーブル | フォーカス加速度カーブはテーブルルックアップ方式を採用し、パラメータを調整して加速度カーブを生成し、生成される台形加速度カーブまたはS字型加速度カーブデータテーブルを構成します。単一のデータを設定または設定しない場合は、 を押すだけです。 開始速度は一定の速度で実行されます。加速曲線の最小値はモーターの最大開始速度を超えず、最大値はステッピング モーターの最大動作速度を超えません。 |
| フォーカス速度ダウンテーブル | フォーカス減速曲線、減速曲線の最大値は加速曲線の最大値より小さくなければなりません。加速曲線が無効な場合、減速曲線も無効になり、プロセス全体が開始速度で一定速度で実行されます。減速カーブが設定されていない場合、減速カーブは減速されます。カーブは加速カーブから対称的に取得されます。 |
| ズームスピードアップテーブル | ズーム加速曲線はテーブルの検索方法を採用し、加速曲線を生成するためのパラメータを調整し、生成された台形加速曲線またはS字型加速曲線データテーブルを設定します。 単一のデータを設定または設定しない場合は、直接プレス 開始速度が一定の速度で実行されます。加速曲線の最小値は、モータの最大の開始速度を超えず、最大値は、ステップバイモータの最大動作速度を上回らない。 |
| ズーム速度ダウンテーブル | ズーム減速曲線の場合、減速曲線の最大値は加速曲線の最大値より小さくなければなりません。加速曲線が無効な場合、減速曲線も無効になり、プロセス全体が開始速度で一定速度で実行されます。減速カーブが設定されていない場合、減速カーブは減速されます。カーブは加速カーブから対称的に取得されます。 |

#### データ型の簡単な説明 {#brief-description-of-data-type-3}

##### platform_driver を指示して下さい {#struct-platform_driver}

【説明】

プラットフォームデバイスドライバー情報の定義

【定義】

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

【主要メンバー】

<!-- Source: English PDF p80, table unit 698 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | device_driverドライバは、DTS登録デバイスと一致するドライバの名前とof_match_tableを主成分としています。 of_match_table の互換性のあるフィールドが dts ファイルで対応するフィールドにマッチすると、.probe 関数は呼び出されます。 |
| @id_table | カーネルがof_match_tableとdtsの登録機器をマッチングに使用することができない場合、カーネルは一致するテーブルを使用します |
| @プローブ | デバイス バインディングのコールバック |
| @削除 | デバイスのバインド解除のコールバック |

【例】

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id motor_dev_of_match[] = {
      { .compatible = "monolithicpower,mp6507", },
      {},
  };
  #endif
  static struct platform_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .owner = THIS_MODULE,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe = motor_dev_probe,
      .remove = motor_dev_remove,
  };
  module_platform_driver(motor_dev_driver);
```

##### v4l2_subdev_core_ops を指示して下さい {#struct-v4l2_subdev_core_ops-3}

【説明】

サブ開発用のコア運用コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p81, table unit 707 -->

| メンバー名 | 説明 |
| --- | --- |
| .ioctl | V4L2 コアの ioctl() syscall ハンドラーの最後で呼び出されます。ドライバーで使用されるプライベート ioctl のサポートを提供するために使用されます。 |
| .compat_ioctl32 | 32 ビット アプリケーションが 64 ビット カーネルを使用するときに、ユーザー空間との間で受け渡されるデータを修正するために呼び出されます。ユーザー空間との間で受け渡されるデータを修正するために。 |

【例】

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### v4l2_ctrl_ops を指示して下さい {#struct-v4l2_ctrl_ops-3}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p81, table unit 716 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | この制御の新しい値を取得します。 一般的に、揮発性(通常読み取り専用)制御に関連しているだけでなく、電流信号強度を継続的に返す制御など。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは必須です。 これらのオプスが呼び出されると、ctrl-&gt;handler- &gt;lock が保持されているため、そのハンドラが保有する制御にアクセスできない。 |

【例】

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### APIの簡単な説明 {#api-brief-description-3}

##### xxxx_set_ctrl {#xxxx_set_ctrl-3}

【説明】

焦点、ズームレンズ、Pの開きの位置を置くために標準的なv4l2_controlを呼ぶ。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p82, table unit 724 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | フォーカスを制御します。0 は最小の焦点距離を意味し、鮮明なクローズアップを意味します |
| V4L2_CID_ZOOM_ABSOLUTE | ズーム倍率を制御します。0 はズーム倍率が最小で、視野が最大であることを意味します。 |
| V4L2_CID_IRIS_ABSOLUTE | P 絞り開口部のサイズを制御します。0 は絞りが閉じていることを意味します |

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p82, table unit 728 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p82, table unit 730 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### xxxx_get_ctrl {#xxxx_get_ctrl-2}

【説明】

焦点、ズームレンズおよびPの開きの現在の位置を得るために標準的なv4l2_controlを呼ぶ。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p82, table unit 735 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | フォーカスを制御します。0 は最小の焦点距離を意味し、鮮明なクローズアップを意味します |
| V4L2_CID_ZOOM_ABSOLUTE | ズーム倍率を制御します。0 はズーム倍率が最小で、視野が最大であることを意味します。 |
| V4L2_CID_IRIS_ABSOLUTE | P 絞り開口部のサイズを制御します。0 は絞りが閉じていることを意味します |

[文法]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p83, table unit 739 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p83, table unit 741 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
xxxx_ioctl xxxx_compat_ioctl
```

【説明】

カスタム ioctl の実現機能には、主にフォーカス、ズーム、P 絞りの取得時刻情報（移動開始と終了のタイムスタンプ）が含まれます。使用するレンズには位置決め装置が無いため、必要に応じてレンズモーターの位置を再設定する必要があります。

##### 実装されたカスタマイズ: {#implemented-customization}

<!-- Source: English PDF p83, table unit 746 -->

| メンバー名 | 説明 |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | フォーカス時間情報。現在のフレームがフォーカス後の有効フレームであるかどうかを確認するために使用されます。 |
| RK_VIDIOC_ZOOM_TIMEINFO | ズーム時間情報。現在のフレームがズーム後の有効フレームであるかどうかを確認するために使用されます。 |
| RK_VIDIOC_IRIS_TIMEINFO | 現在のフレームが絞り調整後の有効フレームであるかどうかを確認するために使用される絞りの時間情報 |
| RK_VIDIOC_FOCUS_CORRECTION | ピント位置補正（リセット） |
| RK_VIDIOC_ZOOM_CORRECTION | ズーム位置補正（リセット） |
| RK_VIDIOC_IRIS_CORRECTION | アイリス位置補正（リセット） |

[文法]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[パラメータ]

<!-- Source: English PDF p84, table unit 750 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p84, table unit 752 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### ドライブの移行手順 {#drive-migration-steps-3}

SPI 制御ドライバーチップでは、デバイスドライバの移植に SPI フレームワークを使用できます。 RKリファレンスドライバーは、MP6507 を使用しており、直接 pwm を使用して制御波形を出力し、電力増幅に MP6507 を使用するので、プラットフォームフレームワークは直接移植されます。 ドライバーの参照: /kernel/drivers/media/i2c/mp6507.c

移行手順は次のとおりです。

##### 1. 標準プラットフォームのサブデバイス ドライバー部分を実装します。 {#1-implement-the-standard-platform-sub-device-driver-part}

1.1 struct platform_driverの説明によると、次の部品は主に実現します。

構造体 driver.name

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明:

1\. 主にDTSリソースを取得する機器リソースの取得、MP6507デバイス登録(DTS)を参照してください。

1.1) RK プライベート リソース定義、rockchip、camera-module-xxx などの命名方法。主に、一致する機器パラメータとカメラ機器を提供します。

1.2) pwm の設定を取得します。モーターの制御方法によると、AB フェーズの相差は 90 度です。これは B フェーズの PWM 設定の中心を一直線に並べることによって達成することができます。 dts pwm ノードで中心整列を設定します。 詳細は、seeMP6507 デバイス登録(DTS)。

![オリジナル英語図6、PDFページ85](/docs/rockchip-vi-driver/assets/en-p85-X457.webp)

*オリジナルの英語の図 6、PDF ページ 85*

励起シーケンス。出力軸回転はCWです。

| フェーズ/ステップ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| A | + | + | − | − |
| A̅ | − | − | + | + |
| B | − | + | + | − |
| B̅ | + | − | − | + |

1.3) イネーブル ピンを取得するには、MP6507 は 4 つの PWM を使用してステッピング モーター制御波形を生成する必要があります。ハードウェア PWM には制限があるため、フォーカス、ズーム、P アイリス ステッピング モーターはそれぞれ MP6507 ドライバーを使用して駆動するため、gpio を使用して有効にします。MP6507 ドライバーに対応して、PWM 時分割多重化を実現できます。もちろん、これには欠点もあります。同時に駆動できるステッピング モーターは 1 つだけであり、他の 2 つのステッピング モーターは前の動作が終了するまで動作を継続する必要があります。  1.4) 各モーターの最大ステップ、最大始動速度、最大動作速度、加速度曲線データなどのハードウェア関連の制約とリソースを取得します。

2\. hrtimer_init、タイマーの初期化、pwm は連続的なモード、タイマーのタイミングを、出力 pwm 波形の指定数に達するの後で、タイマーの中断は pwm を閉まり、加速プロセスはまた指定の波形の数の後でタイミングを書き入れる必要があります pwm 頻度を、従ってステップパー モーターの加速を実現するために変更する装置中断します;

3 円 init_completionは、同期機構が完成し、前回のモータ動作終了後にのみ次のモータ動作を行うことができます。

4\。 v4l2 デバイスとメディア エンティティの初期化。

v4l2 サブデバイス: v4l2_i2c_subdev_init は、ドライバは、ユーザモード rkaiq がアクセスするための独自のデバイスノードを持ち、このデバイスノードを介してモーターの制御を実現するために subdev が必要です。

媒体の実体: media_entity_init;

5 円 フラッシュ装置の名前:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

##### 2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。 {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-2}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数の実装を説明するために、主に次のコールバック関数を実行するために、v4l2_subdev_core_opsを参照してください。

```text
  .ioctl
  .compat_ioctl32
```

このコールバックは主に、以下を含む RK プライベート制御コマンドを実装します。

<!-- Source: English PDF p86, table unit 783 -->

| メンバー名 | 説明 |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | フォーカス時間情報。現在のフレームがフォーカス後の有効フレームであるかどうかを確認するために使用されます。 |
| RK_VIDIOC_ZOOM_TIMEINFO | ズーム時間情報。現在のフレームがズーム後の有効フレームであるかどうかを確認するために使用されます。 |
| RK_VIDIOC_IRIS_TIMEINFO | 現在のフレームが絞り調整後の有効フレームであるかどうかを確認するために使用される絞りの時間情報 |
| RK_VIDIOC_FOCUS_CORRECTION | ピント位置補正（リセット） |
| RK_VIDIOC_ZOOM_CORRECTION | ズーム位置補正（リセット） |
| RK_VIDIOC_IRIS_CORRECTION | アイリス位置補正（リセット） |

2.2 コールバック関数を実装する v4l2_ctrl_ops の説明を参照します。これは、主に次のコールバック関数を実行します。

```text
.g_volatile_ctrl
.s_ctrl
```

.g_volatile_ctrl と .s_ctrl は、標準 v4l2 制御で次のコマンドを実行します。

<!-- Source: English PDF p86, table unit 788 -->

| パラメータ名 | 説明 |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | フォーカスを制御します。0 は最小の焦点距離を意味し、鮮明なクローズアップを意味します |
| V4L2_CID_ZOOM_ABSOLUTE | ズーム倍率を制御します。0 はズーム倍率が最小で、視野が最大であることを意味します。 |
| V4L2_CID_IRIS_ABSOLUTE | P 絞り開口部のサイズを制御します。0 は絞りが閉じていることを意味します** |

##### 3. . ステッピング モーター加速のカーブのための参照: {#3-reference-for-stepping-motor-acceleration-curve}

3.1 台形曲線 図のように、単純に等間隔・等速度で加減速することができます。

![オリジナル英語図7、PDFページ86](/docs/rockchip-vi-driver/assets/en-p86-X460.webp)

*オリジナルの英語の図 7、PDF ページ 86*

3.2 S字カーブ

台形加速度が理想的でない場合は、S 字加速度を考慮できます。次の式を参照できます。 Speed = Vmin + ((Vmax-Vmin) / (1 + exp(-fac * (i-Num) / Num));    このうち、Vmin はモーターの始動速度を指します。 Vmax はモーターの目標速度を指します。 fac は曲線係数で、一般に 4 ～ 6 の範囲で、値が大きいほど曲線の中央が急になります。 i は速度セグメント番号です。加速するために 32 セグメントに分割する場合、値は 0 ～ 31 です。 Num は速度セグメント数の半分です。 32 セグメントに分割すると、num は 16

![オリジナル英語図8、PDFページ87](/docs/rockchip-vi-driver/assets/en-p87-X463.webp)

*オリジナルの英語の図 8、PDF ページ 87*

### MS41908デバイス登録(DTS) {#ms41908-device-registrationdts}

PIRIS、FOCUS、ZOOM、ZOOM1、DC-IRIS、FOCUS、ズームレンズ、MS41908 の組合せが PIRIS、FOCUS、ズームレンズ、ZOOM1、DC-IRIS の機能構成可能になされるあるために複数の回を荷を積んで運転することができるのでドライバーの破片の組合せはより複雑になるために dts を引き起こします。各変数の説明を読んで下さい。

```text
  &spi0 {
      status = "okay";
      pinctrl-names = "default";
      pinctrl-0 = <&spi0m0_clk &spi0m0_cs0n &spi0m0_miso &spi0m0_mosi>;
      //If pinctrl is not configured, confirm whether the default pinctrl is the actual pin group
      assigned-clocks = <&pmucru CLK_SPI0>;
      assigned-clock-rates = <100000000>;
      ms41908: ms41908@00 {
          status = "okay";
          compatible = "relmon,ms41908";
          reg = <0>;
          pinctrl-names = "default";
          focus-start-up-speed = <800>;
          zoom-start-up-speed = <800>;
          focus-step-max = <3160>;
          zoom-step-max = <1520>;
          focus-backlash = <18>;
          vd_fz-period-us = <10000>;
          vd_fz-gpios = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
          use-focus;
          use-zoom;
          focus-used-pin = "cd";
          zoom-used-pin = "ab";
      };
  };
  &i2c1 {
      imx335: imx335@1a{
          ...
          lens-focus = <&ms41908>;
          //Multiple device registration，lens-focus = <&ms41908_0 &ms41908_1>;
          ...
      };
  };
```

#### 基本的な説明： {#basic-description}

<!-- Source: English PDF p88, table unit 800 -->

| メンバー名 | 説明 |
| --- | --- |
| pinctrl-0 | 実際のピン構成に従ってSPIピン定義は、ピンはspi機能ag. pinctrl-0 = &lt;&amp;spi0m0_clk &amp;spi0m0_cs0n &amp;spi0m0_miso &amp;spi0m0_mosi&gt;にマッピングすることができます; |
| 割り当てられたクロックの割り当てられたクロック率 | SPI クロック構成、100MHz で構成することをお勧めします |
| 登録 | reg = &lt;0&gt;; cs0 reg = &lt;1&gt; を使用します。 cs1を使用するには |
| ロックチップ、カメラモジュールインデックス | カメラのシリアル番号、カメラに一致するフィールド |
| ロックチップ、カメラモジュール側 | カメラの向き、フィールドマッチングカメラ |
| リセット-GPIO | ms41908のリセット端子はハードウェアが固定されプルアップされている場合は設定できません |
| vd_fz-period-usの特長 | ステッピングモーター駆動レジスタの更新に必要なパルス信号の周期です。 2台のステッピングモーターのパルス信号は同じです。モーターの動作時間が vd 期間を超えると脱調が発生しますが、ドライブはモーターの単一動作サイクル時間が vd 期間内であることを保証します。 |

#### フォーカスの説明： {#focus-description}

<!-- Source: English PDF p89, table unit 802 -->

| メンバー名 | 説明 |
| --- | --- |
| 使用フォーカス | フォーカス機能を使用するかどうか |
| フォーカスピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| フォーカスバックラッシュ | 歯車ギャップによる誤差、モータ方向が変化したときに補正される段数、実際のレンズ試験によると得られたデータ |
| フォーカス・スタートアップ・スピード | ステッピング モーターの開始速度 (PPS) |
| フォーカスステップマックス | モーターの有効動作範囲、単位はステップ数です。 |
| フォーカス- PPW | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| 焦点phmode | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| 焦点マイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| フォーカス・リバック・距離 | 位置を正確にするには、フォーカス カーブが同じ方向に進む必要があります。たとえば、現在位置が 100 です。90 に戻りたい場合は、80 に戻ってから 90 に戻る必要があります。位置は正確です。ここで設定するパラメータは、複数のコールバックのステップ数です。 |
| フォーカス-1- 2相励磁 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。焦点-1-2相励起; |
| 反対側に焦点を当てる | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。フォーカス方向の反対。 |

##### フォトカプラの説明： {#optocoupler-description}

<!-- Source: English PDF p90, table unit 804 -->

| メンバー名 | 説明 |
| --- | --- |
| フォーカス写真 | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| 焦点- pia | フォトカプラの A ピンはフォトダイオードを駆動します。フォトカプラを校正する場合はプルアップする必要があり、通常動作中はプルダウンする必要があります。そうしないと、フォトダイオードがイメージングに影響を与えます。 |
| フォーカスパイ | ハードウェアの設計時に、直接接地することができます。 GPIO によって制御されるように設計されている場合は、ピンを Low レベルに設定する必要があります。 |
| フォーカス- 最小pos | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| フォーカス- 最小pos | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### ズーム説明： {#zoom-description}

<!-- Source: English PDF p91, table unit 807 -->

| メンバー名 | 説明 |
| --- | --- |
| ズームを使用する | ズーム機能を使用するかどうか |
| ズームレンズ - 中古ピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| ズームバックラッシュ | ギアギャップによる誤差、モーターの方向が変わった際の補正ステップ数、テストで得られたデータ |
| ズームアップスタートアップスピード | ステッピング モーターの開始速度 (PPS) |
| ズームステップマックス | モーターの有効動作範囲、単位はステップ数です。 |
| ズーム - ppw | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| ズーム - phmode | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| ズームマイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| zoom-1- 2phase-励起 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。ズーム-1-2相励磁; |
| ズーム方向反対側 | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。ズーム方向の反対。 |

##### フォトカプラの説明： {#optocoupler-description-1}

<!-- Source: English PDF p91, table unit 809 -->

| メンバー名 | 説明 |
| --- | --- |
| ズームレンズ- pic | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| ズーム - 最小pos | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| ズーム - 最小pos | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### ZOOM1 説明: {#zoom1-description}

<!-- Source: English PDF p92, table unit 812 -->

| メンバー名 | 説明 |
| --- | --- |
| 利用-ズーム1 | ズーム1の機能を使用するかどうか、一部のレンズは2つのズームの制御をサポートします |
| zoom1- 中古ピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| zoom1-バックラッシュ | ギアギャップによる誤差、モーターの方向が変わった際の補正ステップ数、テストで得られたデータ |
| zoom1- スタートアップ速度 | ステッピング モーターの開始速度 (PPS) |
| ズーム1ステップマックス | モーターの有効動作範囲、単位はステップ数です。 |
| ズーム1- ppw | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| ズーム1- phmode | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| ズーム1マイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| zoom1-1- 2phase-励起 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。ズーム1-1-2相励磁; |
| zoom1- dir- 反対 | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。ズーム1-方向-反対; |

##### フォトカプラの説明： {#optocoupler-description-2}

<!-- Source: English PDF p93, table unit 814 -->

| メンバー名 | 説明 |
| --- | --- |
| ズーム1-写真 | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| ズーム1 - ピア | フォトカプラの A ピンはフォトダイオードを駆動します。フォトカプラを校正する場合はプルアップする必要があり、通常動作中はプルダウンする必要があります。そうしないと、フォトダイオードがイメージングに影響を与えます。 |
| ズーム1パイ | ハードウェアの設計時に、直接接地することができます。 GPIO によって制御されるように設計されている場合は、ピンを Low レベルに設定する必要があります。 |
| ズーム1-最小位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| ズーム1-最小位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### ピリスの説明： {#piris-description}

<!-- Source: English PDF p94, table unit 817 -->

| メンバー名 | 説明 |
| --- | --- |
| 使用-p-虹彩 | P-IRISの機能を使用するかどうか |
| piris-中古ピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| piris-バックラッシュ | 歯車ギャップによる誤差、モータ方向が変化したときに補正される段数、実際のレンズ試験によると得られたデータ |
| piris- スタートアップスピード | ステッピング モーターの開始速度 (PPS) |
| piris-ステップマックス | モーターの有効動作範囲、単位はステップ数です。 |
| ピリス-ppw | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| piris- phmode(ピリス) | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| パイリスマイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| piris-1- 2phase-励起 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。 piris-1-2相励起。 |
| piris-方向-反対側 | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。 piris-dir-opposite; |

##### フォトカプラの説明： {#optocoupler-description-3}

<!-- Source: English PDF p95, table unit 819 -->

| メンバー名 | 説明 |
| --- | --- |
| ピリス写真 | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| ピリスピア | フォトカプラの A ピンはフォトダイオードを駆動します。フォトカプラを校正する場合はプルアップする必要があり、通常動作中はプルダウンする必要があります。そうしないと、フォトダイオードがイメージングに影響を与えます。 |
| ピリパイ | ハードウェアの設計時に、直接接地することができます。 GPIO によって制御されるように設計されている場合は、ピンを Low レベルに設定する必要があります。 |
| piris- 最小限のpos | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| piris- 最小限のpos | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### DCIRISの説明： {#dciris-description}

<!-- Source: English PDF p95, table unit 822 -->

| メンバー名 | 説明 |
| --- | --- |
| dc- iris(リリス) | DC-IRISの機能を使用するかどうか |
| vd_iris-ギポス | DC アパーチャ関連レジスタを有効にするための同期パルス ピン |
| dc-iris-予約済み-極性 | DC 絞り極性設定。0 が絞りが完全に開いていることを意味する場合、このプロパティを逆に設定できます。 |
| dc-iris- max-log - ドキュメント | DC アイリスの目標値の範囲は 0 ～ 1023 です。実際の有効範囲は比較的狭い場合があります。このパラメータは有効範囲を制限するように設定できます。 |

#### データ型の簡単な説明 {#brief-description-of-data-type-4}

##### spi_driver を指示して下さい {#struct-spi_driver}

【説明】

プラットフォームデバイスドライバー情報の定義

【定義】

```text
  struct spi_driver {
          int (*probe)(struct spi_device *spi);
          int (*remove)(struct spi_device *spi);
          struct device_driver driver;
          const struct spi_device_id *id_table;
  };
```

【主要メンバー】

<!-- Source: English PDF p96, table unit 830 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | device_driverドライバは、DTS登録デバイスと一致するドライバの名前とof_match_tableを主成分としています。 of_match_table の互換性のあるフィールドが dts ファイルで対応するフィールドにマッチすると、.probe 関数は呼び出されます。 |
| @id_table | カーネルがof_match_tableとdtsの登録機器をマッチングに使用することができない場合、カーネルは一致するテーブルを使用します |
| @プローブ | デバイス バインディングのコールバック |
| @削除 | デバイスのバインド解除のコールバック |

【例】

```text
  static const struct spi_device_id motor_match_id[] = {
      {"relmon,ms41908", 0 },
      { }
  };
  static struct spi_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe      = &motor_dev_probe,
      .remove     = &motor_dev_remove,
      .id_table   = motor_match_id,
  };
```

##### v4l2_subdev_core_ops を指示して下さい {#struct-v4l2_subdev_core_ops-4}

【説明】

サブ開発用のコア運用コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p97, table unit 839 -->

| メンバー名 | 説明 |
| --- | --- |
| .ioctl | V4L2 コアの ioctl() syscall ハンドラーの最後で呼び出されます。ドライバーで使用されるプライベート ioctl のサポートを提供するために使用されます。 |
| .compat_ioctl32 | 32 ビット アプリケーションが 64 ビット カーネルを使用するときに、ユーザー空間との間で受け渡されるデータを修正するために呼び出されます。ユーザー空間との間で受け渡されるデータを修正するために。 |

【例】

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### v4l2_ctrl_ops を指示して下さい {#struct-v4l2_ctrl_ops-4}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p97, table unit 848 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | この制御の新しい値を取得します。 一般的に、関連する揮発性(通常は読み取り専用)のみが、電流信号強度を継続的に返す制御などを制御します。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは必須です。 これらのオプスが呼び出されると、ctrl-&gt;handler- &gt;lock が保持されているため、そのハンドラが保有する制御にアクセスできない。 |

【例】

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### APIの簡単な説明 {#api-brief-description-4}

##### xxxx_set_ctrl {#xxxx_set_ctrl-4}

【説明】

焦点、ズームレンズ、Pの開きの位置を置くために標準的なv4l2_controlを呼ぶ

ドライバーは次の v4l2 標準コマンドを実装します。

<!-- Source: English PDF p98, table unit 856 -->

| パラメータ名 | 説明 |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | フォーカスを制御します。0 は最小焦点距離を意味し、近くはクリアです |
| V4L2_CID_ZOOM_ABSOLUTE | ズーム倍率を制御します。0 はズーム倍率が最小で、画角が最大であることを意味します |
| V4L2_CID_IRIS_ABSOLUTE | 絞り開口部のサイズを制御します。0 は絞りが閉じていることを意味します |
| V4L2_CID_ZOOM_CONTINUOUS | ズーム倍率を制御します。zoom1、複数のズーム グループが制御される場合に使用されます。 |

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p98, table unit 860 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

```text
xxxx_ioctl xxxx_compat_ioctl
```

【説明】

カスタム ioctl の実現機能には、主にフォーカス、ズーム、P 絞りの取得時刻情報（移動開始と終了のタイムスタンプ）が含まれます。使用するレンズには位置決め装置が無いため、必要に応じてレンズモーターの位置を再設定する必要があります。

##### ドライバーはカスタム コマンドを実装します:： {#the-driver-implements-custom-commands}

<!-- Source: English PDF p99, table unit 865 -->

| パラメータ名 | 説明 |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | フォーカス時間情報。現在のフレームがフォーカス後の有効フレームであるかどうかを確認するために使用されます。 |
| RK_VIDIOC_ZOOM_TIMEINFO | ズーミングの時間情報。ズーミング終了後、現在のフレームが有効フレームであるかどうかを確認するために使用されます。 |
| RK_VIDIOC_IRIS_TIMEINFO | 現在のフレームがP絞り調整後の有効フレームであるかどうかを確認するために使用される絞りの時間情報 |
| RK_VIDIOC_ZOOM1_TIMEINFO | ズームグループが複数ある場合、ズーム終了後、現在のフレームが有効フレームであるかどうかを確認するためにzoom1の時間情報を使用します。 |
| RK_VIDIOC_IRIS_CORRECTION | 絞り位置のリセット、P-IRIS でのみ機能します |
| RK_VIDIOC_FOCUS_CORRECTION | フォーカス位置のリセット |
| RK_VIDIOC_ZOOM_CORRECTION | ズーム位置リセット |
| RK_VIDIOC_ZOOM1_CORRECTION | ダブルズームレンズ、第2群ズーム位置リセット |
| RK_VIDIOC_FOCUS_SET_POSITION | フォーカス位置を設定する |
| RK_VIDIOC_ZOOM_SET_POSITION | フォローフォーカスパラメータを設定し、ズームカーブに応じた多段階ズームとフォーカス連動を実現します。 |

注:

1\。ギヤギャップによるモータの絶対位置の不正確さを解決するため、一方を正方向、他方を負方向に固定することで、ギヤの初期位置が正方向に固定されるようになりました。モーターがマイナス方向に進むときは、ギア以上に進む必要があります。クリアランス ステップ数が n で、次に正方向のステップ数が n であるため、ギアは正方向に固着したままになります。これをコールバックと呼びます。コールバックにより、絶対位置の精度が保証されます。ただし、コールバックステップの数はギアギャップよりも大きくなります。マニュアルフォーカスやオートフォーカスの際、マイナス方向に何度も移動するとコールバックが続くとジクジク感を与えるため、マイナス方向に移動するたびにコールバックすることはできません。新しく追加された RK_VIDIOC_FOCUS_SET_POSITION インターフェイスと RK_VIDIOC_ZOOM_SET_POSITION インターフェイスは、コールバックするかどうか af アルゴリズムによって決定されます。標準の v4l2 コマンド V4L2_CID_FOCUS_ABSOLUTE および V4L2_CID_ZOOM_ABSOLUTE はコールバックせず、手動モードでのみ使用されます。 RK_VIDIOC_ZOOM_SET_POSITION にはフォーカスとズームのパラメータが含まれます。ズーム処理中にフォーカスが同期して調整されるため、非常に自然な画像が得られます。

2\。初期段階のギヤギャップを解消するには、フォーカスバックラッシを設定することで、マイナス方向に歩く際にギヤギャップを多くステップさせてギヤギャップを相殺します。ただし、レンズギアギャップの個体差によりキャリブレーションに誤差があり、キャリブレーション作業負荷が大きいため、このパラメータは破棄する。ドライブは設計を維持しており、モーターの位置精度が高くない場合でも使用できます。

[文法]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[パラメータ]

<!-- Source: English PDF p100, table unit 874 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p100, table unit 876 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### ドライブの移行手順 {#drive-migration-steps-4}

SPI 制御ドライバーチップでは、デバイスドライバの移行に SPI フレームワークを使用できます。, MS41908 参照として. ドライバー参照: /kernel/drivers/media/spi/ms41908.c

移行手順は次のとおりです。

##### 1.標準のspiサブデバイスドライバー部分を実装します。 {#1implement-the-standard-spi-sub-device-driver-part}

1.1 struct spi_driverの説明によると、次の部品は主に実現します。

構造体 driver.name

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ機能実装の詳細説明：

1) 主にDTSリソースを取得する機器リソース取得、参照MS41908デバイス登録(DTS)。

1.1) RK プライベート リソース定義、rockchip、camera-module-xxx などの命名方法。主に、一致する機器パラメータとカメラ機器を提供します。

1.2) チップの機能要件に従って定義されるモーター関連の構成パラメーターを取得し、モーターの動作に関連するパラメーターを構成可能にすることを試みます。

2\。 hrtimer_init、タイマーの初期化、ms41908は、トリガー信号としてvd信号を使用します。タイマーは、操作のために便利な各vdの期間を固定するために使われます。 ms41908のレジスタは、vd信号後に効果を取ります。 レジスタ値が変更されるたびに、vd信号の前に進んでください。 構成レジスタ。 設定レジスタ。 動作速度と登録手順の回数がvdの範囲を超えてなければならないことに注意してください。

3)init_completion、同期機構は完了によって実現されます。同じモーターのために、前の操作が終わるの後でだけ次の操作をすることができます。

4 円 v4l2 デバイスとメディアの実体を初期化

v4l2 サブデバイス: v4l2_i2c_subdev_init は、ドライバは、ユーザモード rkaiq がアクセスするための独自のデバイスノードを持ち、このデバイスノードを介してモーターの制御を実現するために subdev が必要です。

媒体の実体: media_entity_init;

5 円 装置名:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

##### 2.v4l2 サブデバイス ドライバーを実装します。主に次の 2 つのメンバーを実装します。 {#2implement-v4l2-sub-device-driver-mainly-implement-the-following-2-members}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数を実装する v4l2_subdev_core_ops の指示を参照して下さい、主に次のコールバック関数を実行します。

```text
  .ioctl
  .compat_ioctl32
```

2.2 コールバック関数を実装する v4l2_ctrl_ops の指示を参照し、主に次のコールバック関数を実行します。

```text
.g_volatile_ctrl
.s_ctrl
```

## DC-IRISドライブ {#dc-iris-drive}

DC-IRISはP-IRISに比べて絞り開口の大きさを正確に知ることができません。通常、シーンはデフォルトで完全に開いています。露出を最小に調整しても露出オーバーのままで、絞り調整に入ります。露出を最大に設定しても、画像は露出不足のままで、絞り調整に入ります。 DC-IRIS モーターは DC モーターであり、ホール素子の負帰還を通じてモーターの調整速度を緩衝します。ドライブの場合、モーターが PWM によって制御されている限り、PWM デューティ サイクルが 20% 未満の場合、アイリスは完全に閉じるまでゆっくりと閉じます。デューティサイクルが小さいほど、アイリスが早く閉じます。デューティ サイクルが 40% よりも大きい場合、絞りはゆっくりと開きます。デューティ サイクルが大きいほど、開く速度は速くなります。絞り20%～40%の範囲はホールド状態となります。ここでの 20% と 40% は固定値ではなく、pwm の周波数と実際のハードウェア デバイスの精度に関係します。参照ドライバー: /kernel/drivers/media/i2c/hall-dc-motor.c

### DC-IRIS デバイス登録 (DTS) {#dc-iris-device-registration-dts}

```text
  hal_dc_motor: hal_dc_motor{
          status = "okay";
          compatible = "rockchip,hall-dc";
          pwms = <&pwm6 0 2500 0>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &pwm6 {
          status = "okay";
          pinctrl-names = "active";
          pinctrl-0 = <&pwm6m0_pins_pull_down>;
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          lens-focus = <&hal_dc_motor>;
          ...
      }
  }
```

#### データ型の簡単な説明 {#brief-description-of-data-type-5}

##### platform_driver を指示して下さい {#struct-platform_driver-1}

【説明】

プラットフォームデバイスドライバー情報の定義

【定義】

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

【主要メンバー】

<!-- Source: English PDF p103, table unit 917 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | device_driverドライバは、DTS登録デバイスと一致するドライバの名前とof_match_tableを主成分としています。 of_match_table の互換性のあるフィールドが dts ファイルで対応するフィールドにマッチすると、.probe 関数は呼び出されます。 |
| @id_table | カーネルがof_match_tableとdtsの登録機器をマッチングに使用することができない場合、カーネルは一致するテーブルを使用します |
| @プローブ | デバイス バインディングのコールバック |
| @削除 | デバイスのバインド解除のコールバック |

【例】

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id motor_dev_of_match[] = {
      { .compatible = "rockchip,hall-dc", },
      {},
  };
  #endif
  static struct platform_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .owner = THIS_MODULE,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe = motor_dev_probe,
      .remove = motor_dev_remove,
  };
  module_platform_driver(motor_dev_driver);
```

##### v4l2_subdev_core_ops を指示して下さい {#struct-v4l2_subdev_core_ops-5}

【説明】

サブ開発用のコア運用コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p104, table unit 926 -->

| メンバー名 | 説明 |
| --- | --- |
| .ioctl | V4L2 コアの ioctl() syscall ハンドラーの最後で呼び出されます。ドライバーで使用されるプライベート ioctl のサポートを提供するために使用されます。 |
| .compat_ioctl32 | 32 ビット アプリケーションが 64 ビット カーネルを使用するときに、ユーザー空間との間で受け渡されるデータを修正するために呼び出されます。ユーザー空間との間で受け渡されるデータを修正するために。 |

【例】

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### v4l2_ctrl_ops を指示して下さい {#struct-v4l2_ctrl_ops-5}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p104, table unit 935 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

【例】

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### APIの簡単な説明 {#api-brief-description-5}

##### xxxx_set_ctrl {#xxxx_set_ctrl-5}

【説明】

標準の v4l2_control のアイリスの位置を、DC のアイリスは実際にイリスの特定の位置を知ることができません、ここに置かれる値は pwm の義務の比率です。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p105, table unit 943 -->

| パラメータ名 | 説明 |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | アイリスを制御するPWMのデューティサイクルを範囲(0~100)で設定します。 |

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p105, table unit 947 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p105, table unit 949 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
xxxx_ioctl xxxx_compat_ioctl
```

【説明】

現在、実装するプライベート定義はなく、空の関数を実装するには v4l2 フレームワークの登録が必要です。

[文法]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[パラメータ]

<!-- Source: English PDF p105, table unit 956 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p105, table unit 958 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### ドライブの移行手順 {#drive-migration-steps-5}

ドライバー参照: /kernel/drivers/media/i2c/hall-dc-motor.c

移行手順は次のとおりです。

##### 1. 標準プラットフォームのサブデバイス ドライバー部分を実装します。 {#1-implement-the-standard-platform-sub-device-driver-part-1}

1.1 struct platform_driverの説明によると、次の部品は主に実現します。

構造体 driver.name

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明:

1\。デバイス リソースの取得 (主に DTS リソースを取得するため) は、DC-IRIS デバイス登録 (DTS) を参照します。

1.1) RK プライベート リソース定義、rockchip、camera-module-xxx などの命名方法。主に、一致する機器パラメータとカメラ機器を提供します。 1.2 へ) pwm リソースを取得するには、pwm ノードが有効になっているかどうかに注意してください。

2\。 v4l2 デバイスとメディア エンティティの初期化。

v4l2 サブデバイス: v4l2_i2c_subdev_init は、ドライバは、ユーザモード rkaiq がアクセスするための独自のデバイスノードを持ち、このデバイスノードを介してモーターの制御を実現するために subdev が必要です。

媒体の実体: media_entity_init;

3 円 フラッシュ装置の名前:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

##### 2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。 {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-3}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数の実装を説明するために、主に次のコールバック関数を実行するために、v4l2_subdev_core_opsを参照してください。

```text
  ioctl
  .compat_ioctl32
```

現在、コールバックには特定のコマンドを実装する必要はありませんが、v4l2 のサブデバイスとして操作関数を実装する必要があるため、ここでは空の関数が実装されています。

2.2 コールバック関数を実装する v4l2_ctrl_ops の説明を参照します。これは、主に次のコールバック関数を実行します。

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl と .s_ctrl は、標準 v4l2 制御で次のコマンドを実行します。

<!-- Source: English PDF p107, table unit 985 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | アイリスを制御するPWMのデューティサイクルを範囲(0~100)で設定します。 |

## RK-IRCUTドライバー {#rk-ircut-driver}

IRCUT は 2 本のワイヤによって制御されます。 3.5v〜6vの電源が2本のワイヤーに適用されます。 IRCUT は、IRCUT 電源の正極と負極を反転し、100ms±10% の電源投入時間を満たすことで切り替えることができます。ドライバーは 2 つの GPIO を介してモータードライバーの電流出力方向を制御します。 gpio コマンドはオープン (赤線) とクローズ (黒線) です。電流は開いた状態から閉じた状態に流れ、日中は赤外線カットフィルターが機能します。電流は近くから開き、白いガラス板で夜間に機能します。

### RK-IRCUT デバイス登録 (DTS) {#rk-ircut-device-registration-dts}

```text
  cam_ircut0: cam_ircut {
          status = "okay";
          compatible = "rockchip,ircut";
          ircut-open-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;
          ircut-close-gpios  = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          ir-cut = <&cam_ircut0>;
          ...
      }
  }
```

#### データ型の簡単な説明 {#brief-description-of-data-type-6}

##### platform_driver を指示して下さい {#struct-platform_driver-2}

【説明】

プラットフォームデバイスドライバー情報の定義

【定義】

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

【主要メンバー】

<!-- Source: English PDF p108, table unit 997 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | device_driverドライバは、DTS登録デバイスと一致するドライバの名前とof_match_tableを主成分としています。 of_match_table の互換性のあるフィールドが dts ファイルで対応するフィールドにマッチすると、.probe 関数は呼び出されます。 |
| @id_table | カーネルがof_match_tableとdtsの登録機器をマッチングに使用することができない場合、カーネルは一致するテーブルを使用します |
| @プローブ | デバイス バインディングのコールバック |
| @削除 | デバイスのバインド解除のコールバック |

【例】

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id ircut_of_match[] = {
      { .compatible = "rockchip,ircut", },
      {},
  };
  #endif
  static struct platform_driver ircut_driver = {
      .driver = {
          .name = RK_IRCUT_NAME,
          .of_match_table = of_match_ptr(ircut_of_match),
      },
      .probe = ircut_probe,
      .remove = ircut_drv_remove,
  };
  module_platform_driver(ircut_driver);
```

##### v4l2_subdev_core_ops を指示して下さい {#struct-v4l2_subdev_core_ops-6}

【説明】

サブ開発用のコア運用コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

【主要メンバー】

<!-- Source: English PDF p109, table unit 1006 -->

| メンバー名 | 説明 |
| --- | --- |
| .ioctl | V4L2 コアの ioctl() syscall ハンドラーの最後で呼び出されます。ドライバーで使用されるプライベート ioctl のサポートを提供するために使用されます。 |
| .compat_ioctl32 | 32 ビット アプリケーションが 64 ビット カーネルを使用するときに、ユーザー空間との間で受け渡されるデータを修正するために呼び出されます。ユーザー空間との間で受け渡されるデータを修正するために。 |

【例】

```text
  static const struct v4l2_subdev_core_ops ircut_core_ops = {
      .ioctl = ircut_ioctl,
  };
  static const struct v4l2_subdev_ops ircut_subdev_ops = {
      .core   = &ircut_core_ops,
  };
```

##### v4l2_ctrl_ops を指示して下さい {#struct-v4l2_ctrl_ops-6}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p110, table unit 1015 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

【例】

```text
  static const struct v4l2_ctrl_ops ircut_ctrl_ops = {
      .s_ctrl = ircut_s_ctrl,
  };
```

#### APIの簡単な説明 {#api-brief-description-6}

##### xxxx_set_ctrl {#xxxx_set_ctrl-6}

【説明】

IRCUT を切り替えるには、標準 v4l2_control を呼び出します。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p110, table unit 1023 -->

| パラメータ名 | 説明 |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 は CLOSE 状態で、赤外線が入ることができます。 3 は OPEN 状態であり、赤外線は入りません。 |

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p110, table unit 1027 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p110, table unit 1029 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
xxxx_ioctl xxxx_compat_ioctl
```

【説明】

現在、実装するプライベート定義はなく、空の関数を実装するには v4l2 フレームワークの登録が必要です。

[文法]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[パラメータ]

<!-- Source: English PDF p111, table unit 1036 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p111, table unit 1038 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### ドライブの移行手順 {#drive-migration-steps-6}

ドライバー参照: /kernel/drivers/media/i2c/rk_ircut.c

移行手順は次のとおりです。

##### 1. 標準プラットフォームのサブデバイス ドライバー部分を実装します。 {#1-implement-the-standard-platform-sub-device-driver-part-2}

1.1 struct platform_driverの説明によると、次の部品は主に実現します。

構造体 driver.name

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明:

1\。機器リソースの取得（主に DTS リソースを取得するため）は、RK-IRCUT 機器登録 (DTS) を参照します。

1.1) RK プライベート リソース定義、rockchip、camera-module-xxx などの命名方法。主に、一致する機器パラメータとカメラ機器を提供します。

1.2) gpio リソースのオープンとクローズを取得します。

2\. init_completionは、同期機構が完成しました。100msがIRCUTを切り替えるので、動作が再び実行される前に、最後のIRCUTスイッチが完了していることを確実にするために、完了同期機構が必要です。

3\。ワークキューを作成し、スイッチング操作をワークキューに配置して、長期的なブロックを回避します。

4\。 v4l2 デバイスとメディア エンティティの初期化。

v4l2 サブデバイス: v4l2_i2c_subdev_init は、ドライバは、ユーザーモード rkaiq がアクセスするための独自のデバイスノードを持ち、このデバイスノードを介して IRCUT を制御するために subdev が必要です。

媒体の実体: media_entity_init;

```text
  sd->entity.function = MEDIA_ENT_F_LENS;
  sd->entity.flags = 1;//flag is fixed to 1, used to distinguish other sub-devices of MEDIA_ENT_F_LENS type
```

5 円 装置名:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           ircut->module_index, facing,
           RK_IRCUT_NAME);
```

##### 2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。 {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-4}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数の実装を説明するために、主に次のコールバック関数を実行するために、v4l2_subdev_core_opsを参照してください。

```text
  .ioctl
  .compat_ioctl32
```

このコールバックは現時点ではプライベートコマンドを実装する必要はありませんが、v4l2 フレームワークの登録に必要なため、空の関数を実装しており、将来必要に応じて関数の内容を補完することができます。

2.2 コールバック関数を実装する v4l2_ctrl_ops の説明を参照します。これは、主に次のコールバック関数を実行します。

```text
.s_ctrl
```

.s_ctrlは、標準のv4l2制御で次のコマンドを実行します。

<!-- Source: English PDF p112, table unit 1072 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 は CLOSE 状態で、赤外線が入ることができます。 3 は OPEN 状態であり、赤外線は入りません。 |

## media-ctl v4l2-ctl ツール {#media-ctl-v4l2-ctl-tool}

media-ctl ツールは、/dev/medio0 などのメディア デバイスを通じて動作します。メディア トポロジ内の各ノードの形式、サイズ、リンクを管理します。

v4l2-ctl ツールは /dev/video0 や /dev/video1 などのビデオデバイス用です。set_fmt、reqbuf、qbuf、dqbuf、stream_on、stream_off などの一連の操作をビデオデバイスで行います。

具体的な使用方法については、コマンドのヘルプ情報を参照してください。以下に一般的な使用法をいくつか示します。

1 円 プリントトポロジ

```text
  media-ctl -p -d /dev/media0
```

注: isp2 には多数のデバイス ノードがあり、media0/media1/media2 ノードが存在する可能性があります。デバイス情報を 1 つずつ列挙して表示する必要があります。

. . リンク集

```text
  media-ctl -l'"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[0]'
  media-ctl -l'"rkisp-isp-subdev":2->"rkisp_mainpath":0[1]'
```

Note: ispp のパスを切断し、main_path にリンクし、main_path から生のイメージをつかんで下さい。メディア-ctl はデバイスを指定するために -d を加えません。デフォルトは /dev/media0 デバイスです。どのデバイス rkisp-isp-subdev がノード上で空いているか確認する必要があります。

3 円 変更する fmt/size

```text
  media-ctl -d /dev/media0 \
  --set-v4l2'"ov5695 7-0036":0[fmt:SBGGR10_1X10/640x480]'
```

注: カメラ デバイス ノード (ov5695 7-0036) がどのメディア デバイスにマウントされているかを確認する必要があります。

4 円 フィートを置き、フレームをつかんで下さい

```text
  v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=720,height=480,pixelformat=NV12 \
  --stream-mmap=3 \
  --stream-skip=3 \
  --stream-to=/tmp/cif.out \
  --stream-count=1 \
  --stream-poll
```

5 円 露出、利益および他の制御を置いて下さい

```text
  v4l2-ctl -d /dev/video3 --set-ctrl'exposure=1216,analogue_gain=10'
```

Note: isp ドライバーはカメラのサブデバイスの制御コマンドを呼び出します。そのため、指定されたデバイスを video3 (main_path または self_path) として設定することで、Viccap はカメラのサブデバイスの制御コマンドを呼び出すことはありません。また、取得ノードのコントロールコマンドを直接設定しても失敗します。正しい方法は、カメラデバイスノードが /dev/v4l-subdevX で、ターミナルノードを直接構成することです。

## RV1109/RV1126の記憶最適化ガイド {#rv1109rv1126-memory-optimization-guide}

```text
MIPI -> DDR_1 -> ISP -> DDR_2 -> ISPP(TNR) -> DDR_3 -> ISPP(NR&Sharp) -> DDR_4 -> ISPP(FEC) -> DDR_5
```

1\. DDR_1: Vicap の生データはddr に書かれているか、isp mipi の生データはddr に書かれており、isp は処理のために ddr から生データを読み込みます

占有メモリ: buf_cnt * buf_size * N、(N = 1:リニアモード、2:HDR2フレームモード3:HDr3フレームモード)。

buf_size: アリグ(幅 * bpp/8, 256) *高さ; //bppはビット幅、未加工8未加工10または未加工12です

buf_cnt: デフォルトでは4つ、aiqライブラリコードhwi/isp20/CamHwIsp20.h、3を少なくとも定義します。

```text
#define ISP_TX_BUF_NUM 4
#define VIPCAP_TX_BUF_NUM 4
```

2\. DDR_2: isp fbc yuv420 と ゲインデータがddrに書かれ、isppは処理のためにddrから読みます

占有メモリ: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt: tnr 3to1モードの4つのbufs、2to1モードの3つのbufsは、モードをiq xmlで構成します

3\. DDR_3: ispp tnr fbc yuv420 と ddr に書かれたデータを取得, ispp NR&Sharp 再び ddr から読み、プロセスを読み込みます

占有メモリ: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt:2、最小限の

4\. DDR_4: ispp NR&Sharp yuyvデータはddrに書かれており、ispp fecはddrから読み込まれています

占有メモリ: buf_size * buf_cnt (fec 関数は開いて記憶を占有しません)

```text
buf_size: width * height * 2
```

buf_cnt:2、最小限の

5\. DDR_5: ispp 4チャンネル出力イメージバッファ、バッファサイズは、解像度、フォーマット、およびユーザーが設定したbuf_cntに従って計算されます。

上記のbuf_cntは、メモリを最適に構成できる場所です

isp cma メモリの予約サイズ。より多くのメモリを構成し、カメラ アプリの実行後に実際のサイズを取得できます。

```text
  isp_reserved: isp {
      compatible = "shared-dma-pool";
      inactive;
      reusable;
      size = <0x10000000>;//256M and need 4M align
  };
  enable cma debug
  +++ b/arch/arm/configs/rv1126_defconfig
  @@ -62,6 +62,8 @@ CONFIG_IOSCHED_BFQ=y
   CONFIG_KSM=y
   CONFIG_DEFAULT_MMAP_MIN_ADDR=32768
   CONFIG_CMA=y
  +CONFIG_CMA_DEBUG=y
  +CONFIG_CMA_DEBUGFS=y
  one page is 4K, 26091 page is 104364K and need 4M align, so config 104M to
  isp_reserved
  [root@RV1126_RV1109:/sys/kernel/debug/cma/cma-isp@0]# ls
  alloc  base_pfn  bitmap  count free  maxchunk order_per_bit  used
  [root@RV1126_RV1109:/sys/kernel/debug/cma/cma-isp@0]# cat used
  26091
```

## RV1109/RV1126の遅れの最適化ガイド {#rv1109rv1126-delay-optimization-guide}

##### 1、vicap待機ラインの設定 {#1config-vicap-wait-line}

dts 上の vicap ノードへの wait-line の設定、たとえば高さが 1520、wait-line が 760 の場合、バッファは画像の半分が収集された後に事前に isp に出力されます。 ISP がバッファを読み取る速度に応じて待機ラインを調整します。

```text
&rkcif_mipi_lvds {
      wait-line = <760>;
};
```

動的構成をサポートする次のコマンドによって構成することもできます。

```text
  echo 1000 > /sys/devices/platform/rkcif_mipi_lvds/wait_line
```

注: 待機ライン構成が小さすぎ、isp がバッファ メモリにアクセスするのが早すぎ、一部のデータがまだ収集されていません。データを収集していないバッファ部分は、前のイメージによってバッファリングされます。画面が急激に変化した場合、画像の端が異常に分割された状態になります。実際のテストに基づいて適切な待機列を選択する必要があります。

##### 2、isp待機ラインの設定 {#2config-isp-wait-line}

dts 上の isp ノードへの wait-line を設定します。たとえば、高さは 1520、wait-line は 760 で、画像は 760 行目に処理されて ispp に出力されます。  ISP の処理時間と ISPP の処理時間に応じて待機ラインを調整します。

```text
&rkisp_vir0 {
      wait-line = <760>;
};
```

また、config /sys/module/video_rkisp/parameters/wait_line をデバッグし、isp ビデオが開く前に設定します。

注: FBC 圧縮形式を使用しているため、待機ラインの構成が小さすぎ、ISPP の処理速度が ISP よりも速いため、保留状態が発生します。モーション機能、マルチセンサーは対応しておりません。

##### 3、ispp wait-line を 4 つのストリーム出力に設定する {#3config-ispp-wait-line-for-four-streams-output}

dts 上の ispp ノードに wait-line を設定します。たとえば、高さは 1520、wait-line は 896 で、画像は 896 行目に処理されてバックエンドに出力されます。  ISPP の処理時間 (nr または fec) とバックエンドの処理時間に応じて待機ラインを調整します。

```text
&rkispp_vir0 {
     status = "okay";
     wait-line = <896>;
};
```

また、config /sys/module/video_rkispp/parameters/wait_line をデバッグし、ispp ビデオが開く前に設定します。

注: 待機ラインの構成が小さすぎ、バックエンドの処理速度が ISPP よりも速い場合、バックエンドの画像処理が異常になります。マルチセンサーには対応していません。

##### 4、ハードウェア処理速度の向上 {#4improve-hardware-processing-speed}

1）isp/ispp clkの改善

drivers/media/platform/rockchip/isp/hw.c

```text
static const struct isp_clk_info rv1126_isp_clk_rate[] = {
{
.clk_rate = 20,
.refer_data = 0,
}, {
.clk_rate = 600,
.refer_data = 1920, //width
}, {
.clk_rate = 600,
.refer_data = 2688,
}, {
.clk_rate = 600,
.refer_data = 3072,
}, {
.clk_rate = 600,
.refer_data = 3840,
}
};
```

drivers/media/platform/rockchip/ispp/hw.c

```text
static const struct ispp_clk_info rv1126_ispp_clk_rate[] = {
{
.clk_rate = 150,
.refer_data = 0,
}, {
.clk_rate = 500,
.refer_data = 1920 //width
}, {
.clk_rate = 500,
.refer_data = 2688,
}, {
.clk_rate = 500,
.refer_data = 3072,
}, {
.clk_rate = 500,
.refer_data = 3840,
}
};
```

2）iommu を無効にし、予約されたメモリを使用する

```text
   &rkisp_mmu {          status = "disabled";    };
  &rkisp {
        memory-region = <&isp_reserved>;
  };
  &rkispp_mmu {          status = "disabled";   };
  &rkispp {
        memory-region = <&isp_reserved>;
  };
```

## FAQ {#faq}

### ドライバーのバージョン番号を取得する方法 {#how-to-get-the-driver-version-number}

カーネル起動ログから取得

```text
  rkisp ffb50000.rkisp: rkisp driver version: v00.01.00
  rkispp ffb60000.rkispp: rkispp driver version: v00.01.00
```

取得者

```text
  cat /sys/module/video_rkisp/parameters/version
  cat /sys/module/video_rkispp/parameters/version
```

### RKISPドライバのロード状況の判断方法 {#how-to-judge-the-rkisp-driver-loading-status}

RKISP ドライバーが正常にロードされると、ビデオおよびメディア デバイスが /dev/ ディレクトリに存在します。システム内には複数の /dev/video デバイスが存在する可能性があり、RKISP によって登録されたビデオ ノードは /sys を通じてクエリできます。

```text
  localhost ~ # grep'' /sys/class/video4linux/video*/name
```

media-ctl コマンドを使用してトポロジを出力し、パイプラインが正常かどうかを確認することもできます。

カメラドライバーが正常にロードされているかどうかを確認します。すべてのカメラが登録されると、カーネルは次のログを出力します。

```text
  localhost ~ # dmesg | grep Async
  [0.682982] RKISP: Async subdev notifier completed
```

カーネルに Async subdev notifier completed のログ行がないことがわかった場合は、まずセンサーに関連エラーがあるかどうか、および I2C 通信が成功しているかどうかを確認してください。

### CIS で出力された RAW および YUV データをキャプチャする方法 {#how-to-capture-raw-and-yuv-data-output-by-cis}

ドライバーの開発が完了したら、標準の v4l2-ctl コマンドを使用してドライバーを直接操作し、CIS の出力データを取得できます。 v4l2-ctl の使用法ヘルプ：https://www.mankier.com/1/v4l2-ctl を参照してください。

##### 例： {#example}

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

-d：デバイス名を指定

--set-fmt-video: センサーの出力解像度と一致しなければならない解像度を設定します。 センサーの現在の解像度は、メディアctl -p -d /dev/mediaXを介して表示することができます。

ピクセルフォーマット:BG12、NV12のような出力データ フォーマット。

--stream-mmap：mmap バッファ番号。

--stream-count：キャプチャしたフレーム数。同一ファイル内に複数のフレームも存在します。

--stream-to：ストレージパスを指定します。

--stream-skip：スキップされたフレーム数。

#### 装備サポート一覧 {#list-of-equipment-support}

##### RV1109/RV1126 {#rv1109rv1126}

<!-- Source: English PDF p119, table unit 1185 -->

| デバイス | インターフェース | フォーマット | デバイスノード名 | 生で出力 | YUVを出力 |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | ビデオ0~ビデオ3 | 非コンパクト生 | いいえ |
| VICAP | MIPI/LVDS | RAW | ビデオ0~ビデオ3 | 非コンパクト生 コンパクト生 | いいえ |
| VICAP | DVP / MIPI / LVDS | YUV | ビデオ0~ビデオ3 | いいえ | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | 非コンパクト生 コンパクト生 | いいえ |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | 非コンパクト生 | nv12 nv16 |
| ISPP | DDR のみを読み取ります | YUV | rkispp_m_bypass rkispp_scale0 rkispp_scale1 rkispp_scale2 | いいえ | nv12 nv16 |

##### RK356X {#rk356x}

<!-- Source: English PDF p119, table unit 1187 -->

| デバイス | インターフェース | フォーマット | デバイスノード名 | 生で出力 | YUVを出力 |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | ビデオ0~ビデオ3 | 非コンパクト生 | いいえ |
| VICAP | MIPI/LVDS | RAW | ビデオ0~ビデオ3 | 非コンパクト生 コンパクト生 | いいえ |
| VICAP | DVP / MIPI / LVDS | YUV | ビデオ0~ビデオ3 | いいえ | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | 非コンパクト生 コンパクト生 | いいえ |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | 非コンパクト生 | nv12 nv16 |

注:

1 円 デバイスノード名クエリコマンド: media-ctl -p -d /dev/mediaX (X は 0, 1, 2, 3 を参照)

#### 生データの保存形式 {#raw-data-storage-format}

##### 非コンパクトな保存形式 RAW {#non-compact-storage-format-raw}

非コンパクトタイプとは、センサーから出力された raw10 および raw12 データを 16 ビットで上位ビットに揃えて保存することを指します。メモリ内の raw12 データの格納配置については、4 バイトのメモリ セグメントを例として、データの格納方法は次のとおりです。

![オリジナル英語図9、PDFページ120](/docs/rockchip-vi-driver/assets/en-p120-X579.webp)

*オリジナルの英語の図 9、PDF ページ 120*

##### コンパクトな保存形式 RAW {#compact-storage-format-raw}

メモリ内の raw12 データの格納配置については、4 バイトのメモリ セグメントを例として、データの格納方法は次のとおりです。

![オリジナル英語図10、PDFページ120](/docs/rockchip-vi-driver/assets/en-p120-X580.webp)

*オリジナルの英語図 10、PDF ページ 120*

##### 重要な注意事項： {#important-reminder}

ISP メインパス デバイスの場合、入力データが Raw10、Raw12 の場合、統合出力は Raw12 の非コンパクト ストレージ形式 RAW になります。

#### 参考ユースケース： {#reference-use-case}

##### VICAP 出力生 {#vicap-output-raw}

1、デフォルト値はコンパクトです。次のコマンドを使用して、コンパクト形式と非コンパクト形式を切り替えることができます。

```text
      echo 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

このうち、0は非コンパクトタイプ、1はコンパクトタイプを意味します。複数のチャネルを同時に使用するデバイスの場合、コマンドを次のように変更できます。

```text
      echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

echo の後の数字は、チャネル vc0、vc1、vc2、vc3 のデータ ストレージ タイプに順番に対応します。

2、video0～3はvc0～vc3に対応します。

3、v4l2-ctlコマンド

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### ISP maipath 出力非コンパクト Raw {#isp-maipath-output-non-compact-raw}

1、メインパスのイメージをキャプチャする必要があります。 ISP のデフォルトの出力リンクは rkisp-bridge-ispp です。次のコマンドに従ってメインパスに切り替える必要があります。

```text
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[0]'
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp_mainpath":0[1]'
```

注: -d が使用されない場合、デフォルトで media0 ノードが使用されます。 rkisp-isp-subdev が media0 にない場合は、それが配置されているメディア ノードに -d を指定する必要があります。

「rkisp-bridge-ispp」の後ろの 0 は、pad0、シンク、および v4l2 関連ドキュメントを参照するための詳細な手順を意味します。

2\. isp 出力フォーマットのデフォルトは YUYV8_2X8 です。 次のコマンドを使用して、Bayer RAW に切り替えます。

```text
      media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[fmt:SBGGR12_1X12/2688x1520]'
```

注: rkisp-isp-subdev ノードは必ずしも media0 にあるわけではありません。 -d でデバイスを指定します。rkisp-isp-subdev がどのメディア ノードにあるかを確認する必要があります。

「rkisp-isp-subdev」の後ろの 2 は、pad2、ソースを意味します。詳細な手順については、v4l2 関連ドキュメントを参照してください。

変更後、変更が有効になるかどうかを調べるために、メディアctl -p -d /dev/mediaX(X=0,1,2,...)を使用し、効果を取ると、元の生データがそのままに取得します。

3、v4l2-ctlコマンド

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### VICAP出力YUV： {#vicap-output-yuv}

入力データのみが YUV 形式です。入力が RAW 形式の場合、vicap は YUV 形式を出力できません。

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### ISP出力YUV： {#isp-output-yuv}

```text
  v4l2-ctl -d /dev/video5  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

注:

1\。 ISP の場合、メインパスまたはセルフパスを取得できます。video5 は単なる例です。実際のパラメータに従って設定してください。 2. ISP 入力データが Raw の場合、ISP は Raw データを YUV データに変換できます。これにはさまざまな画像処理操作も含まれます。このような画像処理操作では、RK AIQ が ISP のさまざまな画像処理モジュールを制御する必要があります。現在のコマンドはデータ フロー部分のみであり、画像処理モジュールのパラメータはドライバーのデフォルト値を採用しており、画像効果は一般に異常な状態にあります。

##### ISPP出力YUV： {#ispp-output-yuv}

ispp 入力データ ソース rkisp-bridge-ispp；

rkisp_mainpath、rkisp_selfpathおよびrkispp_input_imageリンクは閉鎖する必要があります。

rkisp-isp-subdev Pad2: ソース形式は fmt:YUYV8_2X8 でなければなりません。

isp はデフォルトで ispp にリンクされており、参照コマンドは次のとおりです。

```text
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp_mainpath":0[0]'
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp_selfpath":0[0]'
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[1]'
  media-ctl -d /dev/media1 -l '"rkispp_input_image":0->"rkispp-subdev":0[1]'
  v4l2-ctl -d /dev/video13 \
  --set-fmt-video=width=2688,height=1520,pixelformat=NV12 \
  --stream-mmap=3 --stream-to=/tmp/nv12.out --stream-count=20 --stram-poll
```

Note: -d デバイス名はスクリーンショットの要件に応じて次のノードを選択でき、対応するノード名はメディア・ctl -p -d /dev/mediaX で確認できます。

<!-- Source: English PDF p122, table unit 1235 -->

| ノード | 出力能力 |
| --- | --- |
| rkispp_m_bypass | フル解像度と yuv 形式 |
| rkispp_scale0 | 完全なかスケールの決断およびyuv formatScaleの範囲:[1 8]の比率、3264最高の幅 |
| rkispp_scale1 | 完全なかスケールの決断およびyuv formatScaleの範囲:[2 8]の比率、1280最高の幅 |
| rkispp_scale2 | 完全なかスケールの決断およびyuv formatScaleの範囲:[2 8]の比率、1280最高の幅 |

### CISドライバーの出力解像度を切り替える方法 {#how-to-switch-cis-driver-output-resolution}

1、複数の解像度をサポートするセンサードライバーの場合、別の解像度の生データをキャプチャする必要がある場合、次のコマンドを使用してセンサーが現在使用している解像度を切り替えることができます。

```text
  media-ctl -d /dev/media0 --set-v4l2 '"m01_f_os04a10 1-0036-1":0[fmt:SBGGR12_1X12/2688x1520]'
```

注:m01_f_os04a10 1-0036-1はセンサー ノードの名前で、そして必須のフォーマットに従って、フォーマット構成がセンサー ドライバーで支えられる提供される

2、vicap の場合はセンサー ノードのみを設定する必要があります。isp の場合は isp の入出力形式も設定する必要があります。参考コマンドは以下の通りです。

```text
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[crop:(0,0)/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[crop:(0,0)/2688x1520]'
```

### CISの露出パラメータの設定方法 {#how-to-set-the-exposure-parameters-of-cis}

1、 センサーノード名をメディアctl -p -d /dev/mediaX で表示し、ノード名の形式は /dev/v4l-subdevX で、参照コマンドは次のようになります。

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl 'exposure=1216,analogue_gain=10'
```

個別に設定することもできます：

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl exposure=1216
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl analogue_gain=10
```

2、最大露出はセンサー vts によって制限されます。最大制限は vts-4 または vts-10 である可能性があります。センサーのマニュアルに従って、さまざまなセンサーが制限されます。現在のフレームレートが 30fps で、最大露出時間が 33.3ms であると仮定すると、40ms の露出を設定したい場合、40ms の露出を設定するには vts を増やす必要があります。 vts_30fps * 30fps = vts_25fps * 25fps のように比例的に変換できます。対応する 25fps vts を変換するには、(vts-height) が vblank で、変換された vblank をセンサー ドライバーに設定して、より大きな露出を設定します。コマンド リファレンスは次のとおりです。

vts は、有効ラインとブランキングラインを含むフレーム長です。

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl vertical_blanking=200
```

### 白黒カメラをサポートする方法 {#how-to-support-black-and-white-cameras}

CIS ドライバーは、白黒センサーの出力形式を次の 3 つの形式のいずれかに変更する必要があります。

```text
  MEDIA_BUS_FMT_Y8_1X8 (sensor 8bit output)
  MEDIA_BUS_FMT_Y10_1X10 (sensor 10bit output)
  MEDIA_BUS_FMT_Y12_1X12 (sensor 12bit output)
```

つまり、上記の形式は、xxxx_get_fmtとxxxx_enum_mbus_codeの関数で返されます。

RKISP ドライバーは、白黒画像の取得をサポートするために、これら 3 つの形式に対して特別な設定を行います。

さらに、アプリケーション層が Y8 形式の画像を取得する必要がある場合は、SP パスのみが Y8 形式の出力をサポートできるため、SP パスのみを使用できます。

### 奇数フィールドと偶数フィールドの合成をサポートする方法 {#how-to-support-odd-and-even-field-synthesis}

RKISP ドライバーは奇数および偶数フィールド合成機能をサポートしており、制限要件は次のとおりです。

1\。 MIPI インターフェイス: 出力フレーム カウント番号 (フレーム開始およびフレーム終了ショート パケットから) をサポート。RKISP ドライバーはこれを使用して現在のフィールドのパリティを判断します。

2\. BT656インターフェイス:出力標準SAV/EAVをサポート, つまり, bit6はオッズとフィールドフラグ情報であり、RKISPドライバは、この機能を使用して、現在のフィールドのパーティー性を決定します。

3\. RKISP ドライバーの RKISP1_selfpath のビデオデバイスノードはこの機能を持っていますが、他のビデオデバイスノードはこの機能を持っていません。アプリレイヤーが他のデバイスノードを誤って呼び出せば、ドライバは次のエラーメッセージをプロンプトで処理します。

```text
"Only selfpath support interlaced"
```

RKISP_selfpath情報は、メディアctl -pで見ることができます:

```text
  entity 3: rkisp_selfpath (1 pad, 1 link)
       type Node subtype V4L flags 0
        device node name /dev/video1
      pad0: Sink
         <- "rkisp-isp-subdev":2 [ENABLED]
```

##### デバイスドライバーは次のように実装されます。 {#the-device-driver-is-implemented-as-follows}

デバイスドライバformat.fieldは、現在のデバイスの出力形式が奇数でフィールドであっても、つまり、その形式であるV4L2_FIELD_INTERLACEDに設定する必要があります。 フィールドフォーマットは、機能xxxx_get_fmtで返されます。 driver/media/i2c/tc35874x.cドライバを参照することができます。

### デバッグ情報の表示方法 {#how-to-view-debug-information}

1\。メディア パイプライン情報を確認します。これは dts カメラの設定に対応します。

```text
  media-ctl -p -d /dev/mediaX (X = 0, 1, 2 ..)
```

2\。 proc 情報を表示します。これは pre-isp/ispp の単一状態とフレームの入出力情報です。cat は数回実行できます。

```text
  cat /proc/rkisp*
```

3\。ドライバーのデバッグ情報を表示し、デバッグ レベルを isp および ispp ノードに設定します。レベルの値が大きいほど、より多くの情報が得られます。

```text
  echo n> /sys/module/video_rkisp/parameters/debug (n = 0, 1, 2, 3; 0 is off)
  echo n> /sys/module/video_rkispp/parameters/debug
  echo 8 > /proc/sys/kernel/printk
```

4 円 レジスタ情報をチェックし、Regファイルをプルアウト

RV1109/RV1126のための

```text
      io -4 -l 0x10000 0xffb50000> /tmp/isp.reg
      io -4 -l 0x1000 0xffb60000> /tmp/ispp.reg
```

RK3566/RK3568のための

```text
      io -4 -l 0x10000 0xfdff0000> /tmp/isp.reg
```

5 円 デバッグ情報を提供する手順

1 円 問題の場所 1->2->4->3 2. 問題の生成 3->Start->Reproduce->1->2->4

6、proc情報の説明

```text
  [root@RV1126_RV1109:/]# cat /proc/rkisp*
  rkisp-vir0 Version:v01.06.00
  clk_isp    400000000
  aclk_isp   500000000
  hclk_isp   250000000
  Interrupt  Cnt:7521 ErrCnt:0
  Input      rkcif_mipi_lvds Format:SBGGR10_1X10 Size:2688x1520@30fps Offset(0,0)
  Isp Read   mode:frame2 (frame:1522 rate:33ms idle time:10ms) cnt(total:1522
  X1:1503 X2:18 X3:-1)
  Output     rkispp0 Format:FBC420 Size:2688x1520 (frame:1522 rate:32ms)
  DPCC0      ON(0x5)
  DPCC1      ON(0x5)
  DPCC2      ON(0x5)
  BLS        ON(0x1)
  SDG        OFF(0x80446197)
  LSC        ON(0x1)
  AWBGAIN    ON(0x80446197) (gain: 0x01110111, 0x028a0202)
  DEBAYER    ON(0x7000111)
  CCM        ON(0x80000001)
  GAMMA_OUT  ON(0x80000001)
  CPROC      ON(0xf)
  IE         OFF(0x0) (effect: BLACKWHITE)
  WDR        OFF(0x30cf0)
  HDRTMO     ON(0xa4f05a27)
  HDRMGE     ON(0x80000005)
  RAWNR      ON(0x80100001)
  GIC        OFF(0x0)
  DHAZ       ON(0x80101119)
  3DLUT      OFF(0x2)
  GAIN       ON(0x80010111)
  LDCH       OFF(0x0)
  CSM        FULL(0x80446197)
  SIAF       OFF(0x0)
  SIAWB      OFF(0x0)
  YUVAE      ON(0x400100f3)
  SIHST      ON(0x38000107)
  RAWAF      ON(0x7)
  RAWAWB     ON(0x776887)
  RAWAE0     ON(0x40000003)
  RAWAE1     ON(0x400000f5)
  RAWAE2     ON(0x400000f5)
  RAWAE3     ON(0x400000f5)
  RAWHIST0   ON(0x40000501)
  RAWHIST1   ON(0x60000501)
  RAWHIST2   ON(0x60000501)
  RAWHIST3   ON(0x60000501)
  Monitor    OFF Cnt:0
```

clk_isp: ispクロック周波数

割り込み: mipi 割り込み、ISP 内の各モジュールの割り込み、データが増加し、ISP にデータがあることを示す、ErrCnt エラー割り込み統計情報が含まれます。

入力: 入力ソース、入力フォーマット、解像度、クロップ情報

ISP 読み取り: モード: 1 または hdr2/3、フレーム: シーケンス番号、レート: フレーム間隔、アイドル/作業中: ISP 作業状態、時間: ISP ハードウェア作業時間、CNT: 合計、1 回、2 回、3 回のリードバック数

出力：出力オブジェクト、出力フォーマット、解像度、フレーム：シーケンス番号、レート：フレーム間隔

その他：ispの各モジュールのスイッチ状態

監視: 異常の検出とリセット

```text
  [root@RV1126_RV1109:/]# cat /proc/rkisp*
  rkispp-vir0 Version:v01.06.00
  clk_ispp   350000000
  aclk_ispp  500000000
  hclk_ispp  250000000
  Interrupt  Cnt:79532 ErrCnt:0
  Input      rkisp0 Format:FBC420 Size:2688x1520 (frame:26510 rate:32ms
  delay:13ms)
  Output     rkispp_m_bypass Format:NV12 Size:2688x1520 (frame:26509 rate:32ms
  delay:30ms)
  TNR        ON(0xf00000f) (mode: 3to1) (global gain: disable) (frame:26510
  time:8ms idle) CNT:0x0 STATE:0x1e000000
  NR         ON(0x57) (external gain: enable) (frame:26510 time:6ms working)
  0x5f0:0x19 0x5f4:0x780f
  SHARP      ON(0x19) (YNR input filter: ON) (local ratio: OFF) 0x630:0x19
  FEC        OFF(0x2) (frame:0 time:0ms idle) 0xc90:0x0
  ORB        OFF(0x0)
  Monitor    ON Cnt:0
```

clk_ispp: isppクロック周波数

割り込み: ispp での処理割り込み、データ増分は ispp に入力されているデータがあることを示します、ErrCnt エラー割り込み統計

入力: 入力ソース、入力フォーマット、解像度、フレーム: シーケンス番号、レート: フレーム間隔、遅延: 入力フレーム時間 - mipi フレーム時間

出力: 出力オブジェクト、出力形式、解像度、フレーム: シーケンス番号、レート: フレーム間隔、遅延: 出力フレーム時間 - mipi フレーム時間、出力フレーム バッファーにも関連

その他: isppの各モジュールのスイッチステータス、フレーム: シーケンス番号、時刻: モジュールのハードウェア動作時間、アイドル/ワーキング: モジュールの動作状態

監視: 異常の検出とリセット

```text
  [root@RV1126_RV1109:/]# cat /proc/rkcif_mipi_lvds
  Driver Version:v00.01.0a
  Work Mode:ping pong
  Monitor Mode:idle
  aclk_cif:500000000
  hclk_cif:250000000
  dclk_cif:297000000
  Input Info:
          src subdev:m01_f_os04a10 1-0036-1
          interface:mipi csi2
          lanes:4
          vc channel: 0 1
          hdr mode: hdr_x2
          format:SBGGR10_1X10/2688x1520@30
          crop.bounds:(0, 0)/2688x1520
  Output Info:
          format:BG10/2688x1520(0,0)
          compact:enable
          frame amount:264
          early:10 ms
          single readout:30 ms
          total readout:30 ms
          rate:33 ms
          fps:30
          irq statistics:
                          total:515
                          csi over flow:0
                          csi bandwidth lack:0
                          all err count:0
                          frame dma end:515
```

作業モード： rv1109 以降、デフォルトでピンポンが使用され、ピンポン モードが推奨されます。

モニターモード: モニターモード。監視モードをオンにした後、mipi が異常を検出した場合は、vicap をリセットします。

入力情報: 入力情報の概要

src subdev: 入力デバイス。一般に、カメラの向き、インデックス番号、デバイス名、i2c バス、7 ビットのスレーブ アドレス、その他の情報を含むセンサー デバイスを指します。

インターフェイス: データ物理インターフェイス、mipi、lvds、dvp など。

vc チャネル: 実際に使用される vc チャネルは、mipi プロトコル上のマルチチャネル伝送の仮想チャネルを指します。

hdrモード:センサーの働くモードは正常な、hdr_x2、hdr_x3に分けられます。

形式: 入力データ型

crop.bounds: トリミングパラメータは、入力ソースのデータを適切に整列するために、センサードライバ .get_selection で設定できます。

出力情報: 出力情報の概要

形式: 出力データ型

コンパクト: デフォルトのコンパクト出力。関連する定義については、次の章を参照してください。 CIS によって出力された RAW および YUV データをキャプチャする方法

フレーム量:

初期: ウェイクアップモードでは、wait_lineラインデータが収集された後、バッファは事前に処理のためのispに送信されます。 デフォルトモードは、フレームが収集された後に処理するispを送信することです。 初期のフレームが収集される前に、バッファに送信されるISPの最適化された時間です。 モード構成の指示を上げる: RV1109/RV1126 遅延の最適化ガイド

シングル読み出し: hdr モードでは、単一フレームの送信時間はロング フレームの送信時間となります。

total readout: hdr モードでは、ロングフレーム送信の開始とショートフレーム送信の終了の間の時間差が、コンポジットフレームの本来の送信時間になります。

rate: フレーム間隔時間。

fps: フレームレート。

irq 統計: 割り込み情報

total: フレーム終了とエラーを含む割り込みの総数

csi over flow: オーバーフローによる割り込み数

csi 帯域幅不足: 帯域幅不足の中断数

Frame dma end: フレーム終了割り込みの数。この割り込みの数は、ストリーム開始から開始してセンサーによって出力されたフレームの数に等しくなります。

## 付録 A CIS ドライバ V4L2 コントロールのリスト {#appendix-a-cis-driver-v4l2-controls-list}

<!-- Source: English PDF p129, table unit 1327 -->

| CID | 説明 |
| --- | --- |
| V4L2_CID_VBLANK | 縦型ブランク。 イメージデータが生成されていないフレームの後にアイドル期間。 垂直型ブランキングの単位はラインです。 各線には、同じサブデバイスでV4L2_CID_PIXEL_RATE制御によって定義されるピクセルレートで画像幅と水平型を長さに並べます。 |
| V4L2_CID_HBLANK | 水平ブランキング。画像データの各ラインの後の、画像データが生成されないアイドル期間。水平ブランキングの単位はピクセルです。 |
| V4L2_CID_EXPOSURE | カメラセンサーの露光時間を決定します。露光時間はフレーム間隔によって制限されます。 |
| V4L2_CID_ANALOGUE_GAIN | アナログ ゲインは、ピクセル マトリクス内のすべての色成分に影響を与えるゲインです。ゲイン演算は、A/D 変換の前にアナログ領域で実行されます。 |
| V4L2_CID_PIXEL_RATE | サブデベロッパのソースパッド内のピクセルレート。 読み専用で、単位はピクセル/秒です。 余分移動バス: pixel_rate = link_freq * 2 * nr_of_lanes/bits_per_sample |
| V4L2_CID_LINK_FREQ | データバスの頻度。 ピクセル配列のメディアバスピクセルコード、バスタイプ(クロックサイクル/サンプル)と組み合わせて、データバス周波数はピクセル配列(またはデバイスがイメージセンサーではない場合、他の場所で)のピクセルレート(V4L2_CID_PIXEL_RATE)を定義します。 フレームレートはピクセルクロック、画像幅、高さ、水平および垂直ブランクから計算できます。 ピクセルレート制御はピクセル配列を含むサブデバ以外の場所で定義できますが、フレームレートはその情報から取得できません。 これはピクセル配列のみで、垂直と水平の空白情報が正確であると仮定できるためです。ピクセル配列では他の空白は許可されていません。 目的の水平および縦の空白を選ぶことによってフレーム率の選択は行なわれます。 この制御の単位はHzです。 |

## 付録B MEDIA_BUS_FMTのテーブル {#appendix-b-media_bus_fmt-table}

<!-- Source: English PDF p130, table unit 1329 -->

| CISセンサータイプ | センサー出力フォーマット |
| --- | --- |
| バイエル RAW | MEDIA_BUS_FMT_SBGGR10_1X10 MEDIA_BUS_FMT_SRGGB10_1X10 MEDIA_BUS_FMT_SGBRG10_1X10 MEDIA_BUS_FMT_SGRBG10_1X10 MEDIA_BUS_FMT_SRGGB12_1X12 MEDIA_BUS_FMT_SBGGR12_1X12 MEDIA_BUS_FMT_SGBRG12_1X12 MEDIA_BUS_FMT_SGRBG12_1X12 MEDIA_BUS_FMT_SRGGB8_1X8 MEDIA_BUS_FMT_SBGGR8_1X8 MEDIA_BUS_FMT_SGBRG8_1X8 MEDIA_BUS_FMT_SGRBG8_1X8 |
| YUV | MEDIA_BUS_FMT_YUYV8_2X8 MEDIA_BUS_FMT_YVYU8_2X8 MEDIA_BUS_FMT_UYVY8_2X8 MEDIA_BUS_FMT_VYUY8_2X8 MEDIA_BUS_FMT_YUYV10_2X10 MEDIA_BUS_FMT_YVYU10_2X10 MEDIA_BUS_FMT_UYVY10_2X10 MEDIA_BUS_FMT_VYUY10_2X10 MEDIA_BUS_FMT_YUYV12_2X12 MEDIA_BUS_FMT_YVYU12_2X12 MEDIA_BUS_FMT_UYVY12_2X12 MEDIA_BUS_FMT_VYUY12_2X12 |
| Y (白黒) のみが生の白黒センサーです | MEDIA_BUS_FMT_Y8_1X8 MEDIA_BUS_FMT_Y10_1X10 MEDIA_BUS_FMT_Y12_1X12 |

## 付録 C CIS リファレンス ドライバ リスト {#appendix-c-cis-reference-driver-list}

<!-- Source: English PDF p131, table unit 1331 -->

| CISデータインターフェース | CIS 出力データ型 | フレーム/フィールド | 参照ドライブ |
| --- | --- | --- | --- |
| MIPI | バイエル RAW | フレーム | 0.3M ov7750.c gc0403.c 1.2M ov9750.c jx-h65.c 2M ov2685.c ov2680.c ov2735.c gc2385.c gc2355.c gc2053.c sc2239.c sc210iot.c 4M gc4c33.c 5M ov5695.c ov5648.c ov5670.c gc5024.c gc5025.c gc5035.c 8M ov8858.c imx378.c imx317.c imx219.c gc8034.c 13M ov13850.c imx258.c |
| MIPI | ベイヤー生HDR | フレーム | 2M imx307.c imx327.c gc2093.c ov02k10の特長 ov2718.c sc200ai.c sc2310.c jx-f37.c 4M ov4689.c os04a10.c imx347.c sc4238.c 5M imx335.c 8M imx334.c imx415.c |
| MIPI | YUV | フレーム | 2M gc2145.c |
| MIPI | RAW帯域幅 | フレーム | 0.3M ov7251.c 1M ov9281.c 1.3M sc132gs.c |
| MIPI | YUV | フィールド | tc35874x.c |
| ITU.BT601 | バイエル RAW |  | 2M imx323.c ar0230.c |
| ITU.BT601 | YUV |  | 0.3M gc0329.c gc0312.c gc032a.c 2M gc2145.c gc2155.c gc2035.c bf3925.c |
| ITU.BT601 | RAW帯域幅 |  |  |
| ITU.BT656 | バイエル RAW |  | 2M imx323(対応可能) |

## 付録D VCMドライバICリファレンスドライバリスト {#appendix-d-vcm-driver-ic-reference-driver-list}

##### 参照ドライブ {#reference-drive}

vm149c.c

dw9714.c

fp5510.c

## 付録E フラッシュライトドライバICリファレンスドライバリスト {#appendix-e-flash-light-driver-ic-reference-driver-list}

##### 参照ドライブ {#reference-drive-1}

sgm3784.c

leds-rgb13h.c (GPIO 制御)

{% endraw %}
