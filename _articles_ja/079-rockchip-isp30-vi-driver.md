---
title: RockchipISP30 VIドライバV1.1.5:センサー、VICAPおよびカメラのデバッグ
description: RK3588のマルチカメラパイプライン、CISおよびレンズのドライバー、RAWの貯蔵、VICAPの調整、露出の診断およびすべての5つの付属語をカバーする完全なV1.1.5参照。
translation_key: 079-rockchip-isp30-vi-driver
slug: 079-rockchip-isp30-vi-driver
lang: ja
date: '2026-10-19'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- ISP30
- VI
- VICAP
- カメラ
- Linux
keywords: ArmSoMのRockchip ISP30 VI RK3588 VICAPのカメラのドライバー
excerpt: RK3588のマルチカメラパイプライン、CISおよびレンズのドライバー、RAWの貯蔵、VICAPの調整、露出の診断およびすべての5つの付属語をカバーする完全なV1.1.5参照。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipISP30 VIドライバV1.1.5:センサー、VICAPおよびカメラのデバッグ

## ArmSoM の適用性とソース範囲 {#armsom-applicability-and-source-scope}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェア テスト レポートではありません。ソースは **Rockchip_Driver_Guide_VI_EN_v1.1.5.pdf**、V1.1.5、PDF 230 ページ (最後のページは空白) です。中国語の PDF は提供されませんでした。中国語とロシア語はこの英語の情報源を完全に翻訳し、英語のオリジナルの図を使用します。すべての測定値、コマンド、ログはソースの例です。ボード固有のハードウェア検証は実行されませんでした。

ソース製品表とアプリケータの行列はスコープによって異なります。本体は、RK3588/RK3588SとRV1106をさらに議論しています。ArmSoM Sige7は、RK3588ボードとして正式にドキュメント化されていますが、このソースコードのレガシーSDK、カーネルドライバ、APIとの互換性は確認できません。適応前に、正確なボードとSOC、ベンダーSDK/BROカーネル(419)、およびパワーポイント(DAI)をチェックしてください。

既存のV1.0.7の記事とは別々に、V1.1.5版です。 新しくなったCIS第8章とCIS第10章の両方が保持され、その違いを含みます。 RK356xの制限、ノードのスペル、リセットの説明、露出の式が無声修正ではなく記録されるなどのソースの不整合性。 メモリ/IOMMU/クロックの最適化例では、ターゲット固有の検証が必要です。

[編集メモ](/docs/rockchip-isp30-vi-driver/EDITORIAL-NOTES.md) · [以前の V1.0.7 リファレンス](/ja/articles/074-rockchip-vi-driver/) · [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [Sige ファミリの公式セットアップ](https://docs.armsom.org/sige-family-started)

### 独自の技術範囲（PDF 2ページ） {#original-technical-scope-pdf-page-2}

| チップ | カーネル |
| --- | --- |
| RV1126/RV1109 | Linux 4.19 |

| チップ | ソフトウェアシステム | サポート |
| --- | --- | --- |
| RV1126 | Linux カーネル 4.19 / カーネル 5.10 | Y |
| RV1109 | Linux カーネル 4.19 / カーネル 5.10 | Y |
| RK3566 | Linux カーネル 5.10 | Y |
| RK3568 | Linux カーネル 5.10 | Y |
| RK3562 | Linux カーネル 5.10 | Y |

## 1. . チップのVIの違い {#1-vi-difference-of-the-chip}

<!-- Source: English PDF p8, table unit 1 -->

| SOC | VI IP | VI インターフェース | ベイヤー CIS 最大解像度 | 特徴 |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 3072x2048 | 最大 3 フレームの HDR |
| RK3566 | ISP21 Lite:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x2304 | HDRなし |
| RK3568 | ISP21:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x2304 | 最大 2 フレームの HDR |
| RV1126 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4416x3312 | 最大 3 フレームの HDR |
| RK3588 | ヴィキャップ:1 ISP30:2 FEC:2 | MIPI DPHY: 4 x 2Lanes または 2 x 4Lanes 2.5Gbps/Lane MIPI DCPHY: 2 x 4Lanes dphy か 2 x 3Lanes cphy 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4672x3504 シングル ISP 8192x6144 デュアル ISP 合成 | 最大 3 フレームの HDR |

<!-- Source: English PDF p9, table unit 2 -->

| SOC | VI IP | VI インターフェース | ベイヤー CIS 最大解像度 | 特徴 |
| --- | --- | --- | --- | --- |
| RK3588S | ヴィキャップ:1 ISP30:2 FEC:2 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane MIPI DCPHY: 2 x 4Lanes dphy か 2 x 3Lanes cphy 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4672x3504 シングル ISP 8192x6144 デュアル ISP 合成 | 最大 3 フレームの HDR |
| RV1106 | 電圧:1 ISP32:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 3072x1728 | 最大 2 フレームの HDR |
| RK3562 | 電圧:1 ISP32_LITE:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4224x3136 | 最大 2 フレームの HDR |

## 2. . カメラソフトウェアドライバのカタログ説明 {#2-camera-software-driver-catalog-description}

Linux カーネル 4.19

<p style="white-space:pre-wrap">|-- Arch/arm/boot/dts DTS 構成ファイル</p>

<p style="white-space:pre-wrap">|-- ドライバー/phy/rockchip</p>

<p style="white-space:pre-wrap">|-- phy-rockchip-mipi-rx.c mipi dphy ドライバー</p>

<p style="white-space:pre-wrap">|-- phy-rockchip-csi2-dphy-common.h</p>

<p style="white-space:pre-wrap">|-- phy-rockchip-csi2-dphy-hw.c</p>

<p style="white-space:pre-wrap">|-- phy-rockchip-csi2-dphy.c</p>

<p style="white-space:pre-wrap">|-- ドライバー/メディア</p>

<p style="white-space:pre-wrap">|-- プラットフォーム/ロックチップ/cif</p>

<p style="white-space:pre-wrap">|-- プラットフォーム/ロックチップ/isp</p>

<p style="white-space:pre-wrap">|-- dev プローブ、非同期登録、クロック、パイプライン、iommu、media/v4l2 フレームワークを含む</p>

<p style="white-space:pre-wrap">|-- キャプチャ mp/sp/rawwr 設定および vb2、フレーム割り込み処理を含む</p>

<p style="white-space:pre-wrap">|-- dmarx rawrd 設定および vb2、フレーム割り込み処理を含む</p>

<p style="white-space:pre-wrap">|--- isp_params 3A 関連のパラメーター設定</p>

<p style="white-space:pre-wrap">|--- isp_stats 3A関連統計</p>

<p style="white-space:pre-wrap">|--- isp_mipi_lumaマイピデータ明るさの統計</p>

<p style="white-space:pre-wrap">|-- regs レジスタ関連の読み取りおよび書き込み操作</p>

<p style="white-space:pre-wrap">|-- rkisp isp subdev とエンティティの登録</p>

<p style="white-space:pre-wrap">|-- csi csi subdev および mipi 構成</p>

<p style="white-space:pre-wrap">|-- ブリッジ ブリッジ サブ開発、isp、ispp の対話型ブリッジ</p>

<p style="white-space:pre-wrap">|-- プラットフォーム/rockchip/ispp</p>

<p style="white-space:pre-wrap">|-- dev プローブ、非同期登録、クロック、パイプライン、iommu、media/v4l2 フレームワークを含む</p>

<p style="white-space:pre-wrap">|-- ストリーム 4 ビデオ出力構成と vb2、フレーム割り込み処理を含む</p>

<p style="white-space:pre-wrap">|-- rkispp ispp サブ開発とエンティティの登録</p>

<p style="white-space:pre-wrap">|-- params TNR/NR/SHP/FEC/ORB パラメータ設定</p>

<p style="white-space:pre-wrap">|-- stats ORB 統計</p>

<p style="white-space:pre-wrap">|-- i2c</p>

<p style="white-space:pre-wrap">|-- os04a10.c CIS (cmos イメージセンサー) ドライバー</p>

## 3. . ISPとVICAPの関係をリンク {#3-link-relationship-between-isp-and-vicap}

RV1126/RV1109 および RK356X プラットフォームでは、VICAP と ISP は 2 つの独立したイメージ処理 IP です。VICAP によって収集された画像が ISP によって処理されている場合は、VICAP 対応するインタフェースの v4l2 サブデバイスは、ISP に対応するノードへのリンクをドライバーレベルで生成する必要があります。 、 ISP ドライバーにパラメーターを提供するには、ISP ドライバが使用するためのパラメーターを提供します。ISP ドライバーの説明と RKISP ドライバーのドライバーの RCAP 説明と、ICAP ガイドの構成図は、ISP の特定のブロックとして参照してください。

![ISPとVICAP接続トポロジー — オリジナル英語図, PDFページ 10](/docs/rockchip-isp30-vi-driver/assets/en-p10-X243.webp)

*ISP と VICAP の接続トポロジ — オリジナルの英語図、PDF ページ 10*

## 4. . RKISPドライバー {#4-rkisp-driver}

### 4.1 フレームワークの簡単な説明 {#41-brief-description-of-the-framework}

RKISP ドライバーは、主に v4l2/メディア フレームワークに基づいて、ハードウェア構成、割り込み処理、バッファー回転の制御、およびサブデバイス (MIPI DPHY やセンサーなど) の電源オン/オフの制御を実装します。

次のブロック図は、RKISP ドライバーのトポロジを示しています。

![RKISPドライバートポロジー — オリジナル英語図、PDFページ11](/docs/rockchip-isp30-vi-driver/assets/en-p11-X249.jpg)

*RKISP ドライバー トポロジ — オリジナルの英語図、PDF ページ 11*

<!-- Source: English PDF p12, table unit 40 -->

| 名前 | タイプ | 説明 |
| --- | --- | --- |
| rkisp_mainpath | v4l2_vdevcapture | フォーマット: YUV、RAW ベイヤー;サポート: クロップ、スケール(生の場合はなし) |
| rkisp_selfpath | v4l2_vdevcapture | フォーマット: YUV、RGB;サポート: クロップ、スケール(生の場合はなし) |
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

<!-- Source: English PDF p13, table unit 41 -->

| 名前 | タイプ | 説明 |
| --- | --- | --- |
| rkispp_scale0 | v4l2_vdevキャプチャ | フルまたはスケール解像度と yuv フォーマット スケール範囲:[1 8] 比率 3264 (yuv422 の場合) 最大幅 2080 (yuv420 の場合) rv1126 の場合のみ最大幅 |
| rkispp_scale1 | v4l2_vdevキャプチャ | フルまたはスケール解像度および yuv フォーマット スケール範囲:[2 8] 比率 1280 最大幅 (rv1126 のみ) |
| rkispp_scale2 | v4l2_vdevキャプチャ | フルまたはスケール解像度および yuv フォーマット スケール範囲:[2 8] 比率 1280 最大幅 (rv1126 のみ) |

### 4.2 ISP HDR モードの説明 {#42-isp-hdr-mode-description}

RKISP2はHDR 3フレームまたは2フレーム モードを出力するためにMIPIセンサーを受信するサポートします、ハードウェアは3か2のdmatxを通してDDRにデータを収集し、そして3か2のdmarxを通してISPを読み、ISPは3か2フレームの統合を、ドライブ チェーンします道は次のとおりです:

![3フレームHDRパス — オリジナル英語図, PDFページ 13](/docs/rockchip-isp30-vi-driver/assets/en-p13-X256.webp)

*3 フレーム HDR パス — オリジナルの英語図、PDF ページ 13*

![2フレームHDRパス — オリジナル英語図, PDFページ 13](/docs/rockchip-isp30-vi-driver/assets/en-p13-X257.webp)

*2 フレーム HDR パス — オリジナルの英語図、PDF ページ 13*

CSIサブデフは、CSIのソースパッドに対応するget_fmtを介して複数のパッドフォーマットでセンサードライバの出力情報を取得します。

MIPI センサー ドライバーの特定の構成を参照してください。 ドライバーの移行手順

<!-- Source: English PDF p14, table unit 48 -->

| 名前 | 名前 | 説明 |
| --- | --- | --- |
| rkisp-isp-サブ開発 | センサーパッド0 | ISP キャプチャ センサー vc0 (デフォルト) ワイドおよびハイフォーマット出力、一般的に使用されるリニア モード |
| rkisp_rawwr0 | センサーパッド1 | Rawwr0 の捕獲センサー vcX 広く、高フォーマットの出力 |
| rkisp_rawwr1 | センサーパッド2 | Rawwr1 はセンサー vcX を広く、高フォーマットの出力捕獲します |
| rkisp_rawwr2 | センサーパッド3 | Rawwr2 はセンサー vcX を広く、高フォーマットの出力捕獲します |
| rkisp_rawwr3 | センサーパッド4 | Rawwr3 はセンサー vcX を広く、高フォーマットの出力捕獲します |

## 5. .. RKVICAP ドライバー {#5-rkvicap-driver}

### 5.1 フレームの説明 {#51-frame-description}

RKVICAP ドライバーは、主に v4l2/メディア フレームワークに基づいて、ハードウェア構成、割り込み処理、バッファー回転の制御、およびサブデバイス (mipi dphy やセンサーなど) の電源オン/オフの制御を実装します。

RV1126/RV1109 の場合、VICAP には 2 つの IP コアがあり、1 つは VICAP FULL と呼ばれ、もう 1 つは VICAP LITE と呼ばれます。 VICAP FULL には dvp/mipi/lvds の 3 つのインターフェイスがあります。dvp は mipi または lvds インターフェイスと同時に動作できますが、mipi と lvds は同時に動作できません。VICAP LITE には VICAP FULL インターフェイスと同時に動作できる lvds インターフェイスのみがあります。 VICAP FULL dvp インターフェイスは rkvicap_dvp ノードに対応し、VICAP FULL mipi/lvds インターフェイスは rkvicap_mipi_lvds ノードに対応し、VICAP LITE は rkvicap_lite_mipi_lvds ノードに対応します。各ノードは個別に収集できます。

RK356Xチップでは、VICAPは1つのコアしかなく、2つのインターフェイス、dvp、およびmipiを持っています。 dvpインターフェイスはrkvicap_dvpノードに対応しており、 mipiインターフェースはrkvicap_mipi_lvdsノード(RV1126/RV1109のVICAP FULLと同じ名前)に対応し、各ノードは独立して収集することができます。

データをVCAPからispドライバに同期させるためには、VICAPドライバーが生成した論理sditfノードをispによって生成された仮想ノードデバイスにリンクする必要があります。 DVPインターフェイスはrkvicap_dvp_sditfノードに対応し、VICAP FULLのmipi/lvdsインターフェイスはrkvicap_mipi_lvds_sditfノードに対応し、VICAP LITEはrkvicap_lite_sditfに対応しています。

各インターフェイスの特定の dts リンク方法を参照してください。 CIS デバイス登録 (DTS)

次の図は、RKVICAP によって駆動されるデバイスのトポロジを示しています。

![VICAPインターフェイストポロジー — オリジナルの英語図、PDFページ 15](/docs/rockchip-isp30-vi-driver/assets/en-p15-X267.webp)

*VICAP インターフェイス トポロジ — オリジナルの英語図、PDF ページ 15*

## 6. RK3588 VIの構造 {#6-rk3588-vi-structure}

## 7. . ハードウェアブロック {#7-hardware-block}

![RK3588 VIハードウェアブロック — オリジナルの英語図, PDF ページ 16](/docs/rockchip-isp30-vi-driver/assets/en-p16-X270.webp)

※RK3588 VI ハードウェアブロック — オリジナル英語図、PDF ページ 16*

### 7.1 マルチセンサーのサポート {#71-multi-sensor-support}

1 つのハードウェア ISP は最大 4 つの多重化をサポートし、ISP 多重化でサポートされる解像度は次のとおりです。

2方向の多重化:最大解像度は3840x2160で、DTSは2方向のrkisp_virデバイスの設定に対応しています。

3方向または4方向の多重化:最大解像度は2560x1536であり、DTSは3方向または4方向のrkisp_virデバイスの設定に対応しています。

ハードウェアは、最大 7 つのセンサー (6MIPI + 1DVP) の取得をサポートしており、マルチセンサー ソフトウェア パスは次のとおりです。

![RK3588マルチセンサーパス — オリジナル英語図, PDFページ 16](/docs/rockchip-isp30-vi-driver/assets/en-p16-X271.webp)

※RK3588マルチセンサーパス — オリジナル英語図, PDFページ 16*

ブロック図の説明:

1\. RK3588は、csi2_dcphy0/csi2_dcphy1のノード名で2つのDCPHYをサポートしています。各dcphyハードウェアは同時にRX / TXをサポートし、カメラ入力にRXが使用されます。 DPHY/CPHYプロトコルの多重化をサポート。同じdcphyのTX/RXは同時にDPHYしか使用できないか、またCPHYを同時に使うことができることを指摘すべきである。他のDCPHYパラメータはRK3588データシートで見つけることができる。2. RK3588は2つのDPYハードウェアを支えます、ここに私達はそれをdphy0_hw/dphy1_hw、DPHYのハードウェアはフル モードおよび割れたモード モード モードで働かせることができます。 1. dphy0_hw 1. 完全なモード: ノードの名前はcsi2_dphy0であり、4レーンまで支えられます。 2. 分割モード:csi2_dphy1(0/1レーン使用)とcsi2_dphy2(2/3 LANE使用)の2つのPHYに分割し、各PHYは最大2レーンをサポートしています。 3. dphy0_hw がフルモードを使用するとき、リンクは csi2_dphy1 リンクに従って構成される必要がありますが、ノード名 csi2_dphy1 は csi2_dphy0 に修正する必要があります。ソフトウェアは PHY の順序番号によって区別され、PHY によって使用されるモードを区別します。 2. dphy1_hw 1. フルモード: ノード名は csi2_dphy3 を使用し、4レーンまでのサポートを行います。2. 分割モード: csi2_dphy4 (0/1レーンを使用して)、csi2_dphy5 (2/3 LANE を使用して)、2つの PHY に分割します。3. dphy1_hw がフルモードを使用する際、リンクは csi2_dphy4 リンクに従って構成する必要がありますが、ノード名 csi2_dphy4 は csi2_dphy3 に修正する必要があります。ソフトウェアは PHY シーケンス番号で使われるモードを区別することです。 3. 上記の MIPI PHY ノードを使用するには、対応する物理ノードを構成する必要があります。 (csi2_dcphy0_hw/csi2_dcphy1_hw/csi2_dphy0_hw/csi2_dphy1_hw) 4。 各 MIPI PHY は、MIPI プロトコルを解析するために CSI2 モジュールを必要とし、ノード名は mipi0_csi2~mipi5_csi2. 5. RK3588のすべてのカメラデータは、VicCapを介してISPにリンクする必要があります。 RK3588は1つのVICAPハードウェアだけをサポートし、このVICAPは6つのMIPI PHYsの同時入力と1つのDVPデータをサポートしています、従って私達はrkcif_mipi_lvds~rkcif_mipi_lvds5、rkcif_dvp、等のような7つのノードにVICAPを分け、各ノードの結合の関係はブロック図のノードのシリアル番号と厳密な調和で構成される必要があります。 6. 各VICAPノードとISPのリンク関係は、仮想XXX_sditfに対応するリンク関係を示します。 7. RK3588は2 ISPハードウェアをサポートし、各ISPデバイスは複数の仮想ノードを仮想化することができ、ソフトウェアは処理のためにISPに向けてDDRから各画像データを読み取ります。 マルチカメラシナリオの場合、それは2つのISPの間でデータを均等に配布することをお勧めします。 8. パススルーと読み戻りモード: 1. パススルー: データをVICAPによって収集されることを意味します, 処理のためにISPに直接送信, DDRに保存されていません. HDRパススルー時に留意すべきです, ショートフレームのみ真のパススルーです, ロングフレームは、DDRが存在する必要があります, そして、ISPはDDRから読みます. 2. 読み戻す: これは、データがVICAPを介してDDRに収集され、アプリケーションがデータを取得した後、バッファアドレスをISPにプッシュし、ISPはDRから画像データを取得します。 3. DTSを再び設定するとき、 1つの仮想ノードのみが構成されている場合、パススルーモードはISPハードウェアのデフォルトで使用され、複数の仮想ノードが構成されている場合、読み取りモードはデフォルトで使用されます。

### 7.2 デュアル ISP 合成は 8K 解像度をサポート {#72-dual-isp-synthesis-supports-8k-resolution}

VICAP はセンサー 8K データを収集し、左右の画像を 2 つの ISP に送信して処理し、DDR に出力します。そのプロセスは次のとおりです。

![デュアルISP 8K合成 — オリジナル英語図, PDFページ 18](/docs/rockchip-isp30-vi-driver/assets/en-p18-X281.webp)

*デュアル ISP 8K 合成 — オリジナルの英語図、PDF ページ 18*

解像度が 16M (4672x3504) を超える場合、1 つの画像を処理するために 2 つの ISP を同時に使用する必要があり、サポートされるカメラは 1 つだけです。

1\. rk3588s.dtsiファイルから、rkisp0、rkisp1、およびrkisp_uniteの3つの定義を調べることができます。処理される解像度が16Mを超える場合、rkisp0とrkisp1ノードを閉じ、対応するiommuノードを修正しながら、rkisp_uniteを有効にする必要があります。

2\. rkisp_uniteノードを使用して、解像度に関係なく、同時に2つの画像に同じ画像をクロップし、処理のために2つのISPを送信し、出力に合成することができます。

3\. . DTS構成の参照 待链接

### 7.3 8 メッシュ MIPI センサーのサポート {#73-8-mesh-mipi-sensor-support}

RK3588のハードウェアは、RK1608のスプライシングによって拡大することができる6つのmipiセンサーまで、RK1608サポート4 MIPI入力(1、2、4lane)、2つのMIPI出力(1, 2, 4lane)、RK1608スプライス3 +オリジナルの5 MIPIは8 MIPIセンサー入力を達成することができます。

![RK1608 8-MIPIセンサー接続 — オリジナル英語図, PDFページ 18](/docs/rockchip-isp30-vi-driver/assets/en-p18-X282.png)

※RK1608 8-MIPIセンサー接続 — オリジナル英語図, PDFページ 18*

ソフトウェアは、カーネルの defconfig で RK1608 ドライバーを有効にする必要があります。

```text
  CONFIG_VIDEO_ROCKCHIP_PREISP=y
  CONFIG_VIDEO_PREISP_DUMMY_SENSOR=y
```

dts リンク上で、RK1608 は RK1608 dphy ノードを抽象化し、それを仮想 preisp_dmy センサーとして入力します。 RK1608 dphy は、通常のセンサーと同様に RK3588 dcphy に接続され、RK1608-&gt;dcphy-&gt;csi-&gt;cif lvds リンクを形成します。 RK1608 で物理的にハングされたセンサーは、SDITF デバイスの入力として、dts の rkcif_mipi_lvdsx_sditf、rkcif_mipi_lvdsx_sditf_vir1、rkcif_mipi_lvdsx_sditf_vir2、および rkcif_mipi_lvdsx_sditf_vir3 port0 に直接ハングされます。

SDITF の出力は元のパスと一致しており、対応する ISP ノードです。 DTS リンクは次のように表示されます。

![RK1608 DTSリンクトポロジー — 原文英数字 PDF ページ 19](/docs/rockchip-isp30-vi-driver/assets/en-p19-X288.png)

※RK1608 DTSリンクトポロジー — オリジナル英語図, PDFページ 19*

RK1608のdts構成は主に次のように入力および出力チャネルおよび決断を含むrk1608-dpy装置ノードに、あります:

```text
  #define LINK_FREQ               700000000
      mipidphy0: mipidphy0 {
      compatible =  "rockchip,rk1608-dphy";
          status = "okay";
          //rockchip,grf = <&grf>;
          id = <0>;  //RK1608 internal ID (0-2, spliced sequentially by ID)
          cam_nums = <1>;
          in_mipi = <1>;         //Input MIPI channel of the first sensor (0-3)
          out_mipi = <0>;        //Output MIPI channel (0-1)
          link-freqs = /bits/ 64 <LINK_FREQ>; //MIPI rate
          sensor_i2c_bus = <5>;     //The 8-mesh pattern is invalid
          sensor_i2c_addr = <0x1a>; //The 8-mesh pattern is invalid
          sensor-name = "IMX464";
          rockchip,camera-module-index = <9>; //Same as ordinary sensor
          rockchip,camera-module-facing = "back";
          rockchip,camera-module-name = "TongJu";
          rockchip,camera-module-lens-name = "CHT842-MD";
          /* virtual-sensor mode */
          virtual-sub-sensor-config-0 {  //Configuration information for the second
  sensor
              id = <1>;  //RK1608 internal ID (0-2, spliced by ID)
              in_mipi = <2>;
              out_mipi = <1>;
          };
          virtual-sub-sensor-config-1 { //Configuration information for the third
  sensor
              id = <2>;  //RK1608 internal ID (0-2, spliced by ID)
              in_mipi = <3>;
              out_mipi = <1>;
          };
          /* multi-sensor mode end */
          format-config-0 {
              data_type = <0x2b>;
              mipi_lane = <2>;     //The number of lanes connected to the sensor
              mipi_lane_out = <4>; //The number of lanes output by RK1608
              field = <1>;      //The following is the same as the normal sensor
  configuration
              colorspace = <8>;
              code = <MEDIA_BUS_FMT_SRGGB10_1X10>;
              width = <2712>;  //Sensor output resolution
              height= <1538>;
              hactive = <2712>; //RK1608 output resolution, the same width, height
  is n*sensor
              vactive = <4614>;
              htotal = <3616>; //After increasing the width and height of blank,
  30% of the blank is generally required
              vtotal = <4710>;
              inch0-info = <2712 1538 0x2b 0x2b 1>; //Sensor output resolution
              outch0-info = <2712 4614 0x2b 0x2b 1>; //RK1608 output resolution
              hcrop = <2560>; //Single resolution after cropping
              vcrop = <1520>;
          };
          ...
```

センサーの DTS 構成リファレンスは次のとおりです。

```text
  &rkcif_mipi_lvds_sditf {
      #address-cells = <1>;
      #size-cells = <0>;
      status = "okay";
      rockchip,combine-index = <0>; //Order in RK1608 stitching diagram
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_lvds_sditf_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&imx464_out7>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_lvds_sditf: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&isp0_vir0>;
              };
          };
      };
  };
```

## 8. . CIS(CMOSイメージセンサー)ドライバー {#8-cis-cmos-image-sensor-driver}

### 8.1 CIS デバイス登録 (DTS) {#81-cis-device-registration-dts}

#### 8.1.1 MIPIインターフェース {#811-mipi-interface}

RV1126およびRV1106プラットフォームでは、DTS(RV1126.DTSIを参照してください)のcsi_dphy0およびcsi_dphy1に対応する2つの別々で完全な標準的な物理的MIPI CSI2 DPYsがあります。

データレーンは最大 4 レーンです。

最高速度 2.5Gbps/レーン。

RK356Xプラットフォームでは、フルモードと分割モードの2つのモードで動作できる唯一の標準的な物理 mipi csi2 dphy があり、3つの論理dphys csi2_dphy0/csi2_dphy1/csi2_dphy2 (rk3568.dtsi を参照)、次の特性で動作します。

**フルモード**

csi2_dphy0、csi2_dphy0およびcsi2_dphy1/csi2_dphy2を同時に使用して下さい;

データレーンは最大 4 レーン。

最高速度 2.5Gbps/レーン。

**分割モード**

csi2_dphy1とcsi2_dphy2だけを使用し、同時にcsi2_dphy0と相互に排他的に使用して下さい;

csi2_dphy1 と csi2_dphy2 は同時に使用できます。

csi2_dphy1とcsi2_dphy2の最大データレーンは2レーンです。

物理的なDPYに対応するcsi2_dphy1 lane0/lane1;

csi2_dphy2車線2/LANE3は物理的なDPYに相当します;

最大料金 2.5Gbps/レーン

特定の DTS の使用例については、次の例を参照してください。

##### 8.1.1.1 リンク ISP {#8111-link-isp}

###### 8.1.1.1.1 RV1126/RV1106 {#81111-rv1126rv1106}

RV1126 ISPとOS04A10の一例です。

**リンク関係: センサー&gt;csi_dphy-&gt;isp-&gt;ispp**

arch/arm/boot/dts/rv1126-evb-v10.dtsi

**構成の基本事項**

データ レーンは、使用されるレーンの特定の数を示す必要があります。そうでない場合、データ レーンは mipi タイプとして認識されません。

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
      compatible = "ovti,os04a10";// It needs to match the matching string in the
  driver
      reg = <0x36>;// sensor I2C device address, 7 bits
      clocks = <&cru CLK_MIPICSI_OUT>;// Sensor clickin configuration
      clock-names = "xvclk";
      power-domains = <&power RV1126_PD_VI>;
      pinctrl-names = "rockchip,camera_default";
      pinctrl-0 = <&mipi_csi_clk0>;// PINCTL settings
      //power supply
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // Power pin assignment and active level
      pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
      // Module number, which should not be repeated
      rockchip,camera-module-index = <1>;
      // Module orientation, with "back" and "front"
      rockchip,camera-module-facing = "front";
      // Module name
      rockchip,camera-module-name = "CMK-OT1607-FV1";
      // Lens name
      rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
      //IR CUT equipment
      ir-cut = <&cam_ircut0>;
      port {
          ucam_out0: endpoint {
              // The port name on the mipi dphy side
              remote-endpoint = <&mipi_in_ucam0>;
              // MIPI lanes number, 1 lane is <1>,
              4lane is <1 2 3 4 >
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
                  // The port name on the sensor side
                  remote-endpoint = <&ucam_out0>;
                  // MIPI lanes number, 1 lane is <1>, 4lane is
  <1 2 3 4 >,data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // The port name on the ISP side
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
                  // The port name on the mipi dphy side
                  remote-endpoint = <&csidphy0_out>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_out: endpoint@1 {
                  reg = <1>;
                  // ISP port name, ISP output to ISP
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
              // ISP port name, ISPP input
              remote-endpoint = <&isp0_out>;
          };
      };
  };
```

###### 8.1.1.1.2 RK356X {#81112-rk356x}

以下は、RK3566 ISPとGC8034 4LANEの一例です。

**リンク関係: センサー&gt;csi2_dphy0-&gt;isp構成要素**

データレーンを構成する必要がある

csi2_dphy_hwノードが有効化されるように要求します

```text
   /* full mode: lane0-3 */
      gc8034: gc8034@37 {
          // It needs to match the matching string in the driver
          compatible = "galaxycore,gc8034";
          status = "okay";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          power-domains = <&power RK3568_PD_VI>;
          //Sensor McLk pinctl settings
          pinctrl-names = "default";
          pinctrl-0 = <&cif_clk>;
          // Reset pin assignment and active level
          reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio4 RK_PB2 GPIO_ACTIVE_LOW>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "back";
          // Module name
          rockchip,camera-module-name = "RK-CMK-8M-2-v1";
          // Lens name
          rockchip,camera-module-lens-name = "CK8401";
          port {
              gc8034_out: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&dphy0_in>;
                  // CSI2 dphy lane number, 1lane is <1>,
                  4lane is <1 2 3 4>, data-lanes = <1 2 3 4>;
              };
          };
      };
      &csi2_dphy_hw {
         status = "okay";
      };
      &csi2_dphy0 {
          //csi2_dphy0 is not used at the same time as
          csi2_dphy1/csi2_dphy2, mutually exclusive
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
                      // The port name on the sensor side
                      remote-endpoint = <&gc8034_out>;
                      // CSI2 dphy lanes, 1 lane is <1 >, 4 lanes is <1 2 3 4 >,
  which needs to be consistent with the sensor side
                          data-lanes = <1 2 3 4>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_out: endpoint@1 {
                      reg = <1>;
                      // The port name on the ISP side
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
              // The port name of the CSI2 dphy side
              remote-endpoint = <&dphy0_out>;
          };
      };
  };
```

##### 8.1.1.2 VICAP のリンク {#8112-link-vicap}

###### 8.1.1.2.1 RV1126/RV1109 {#81121-rv1126rv1109}

MIPI OS04A10 4レーンズリンクVICAPを例に挙げます。

**リンク関係: sensor-&gt;csi dphy-&gt;mipi csi host-&gt;vicap 構成ポイント:**

データ レーンは、使用されるレーンの特定の数を示す必要があります。そうでない場合、データ レーンは MIPI タイプとして認識されません。

dphy は CSI ホスト ノードにリンクする必要があります。

```text
  os04a10: os04a10@36 {
          // It needs to match the matching string in the driver
          compatible = "ovti,os04a10";
          // sensor I2C device address, 7 bits
          reg = <0x36>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //Sensor McLk pinctl settings
          pinctrl-names = "rockchip,camera_default";
          pinctrl-0 = <&mipicsi_clk0>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "front";
          // Module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // Lens name
          rockchip,camera-module-lens-name = "M12-40IRC-4MP-F16";
          // Ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&mipi_in_ucam0>;
                  // CSI2 dphy lanes number, 1lane is <1>, 4lane is <1 2 3 4 >
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  &csi_dphy0 {
      //csi2_dphy0 is not used at the same time as csi2_dphy1/csi2_dphy2, mutually exclusive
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
                  // The port name on the sensor side
                  remote-endpoint = <&ucam_out0>;
                  // CSI2 dphy lanes, 1 lane is <1 >, 4 lanes is <1 2 3 4 >, which
  needs to be consistent with the sensor side
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // The port name of the CSI2 host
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
                  // The port name of the CSI2 host
                  remote-endpoint = <&csidphy0_out>;
                  // CSI2 host lanes, 1 lane is <1>,
                  4lane is <1 2 3 4 >, which needs to be
                  consistent with the sensor side
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // The port name on the vicap side
                  remote-endpoint = <&cif_mipi_in>;
                  // CSI2 host lanes, 1 lane is <1>,
                  4lane is <1 2 3 4 >, which needs to be
                  consistent with the sensor side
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
              // The port name of the CSI2 host
              remote-endpoint = <&mipi_csi2_output>;
              // The number of lanes on the vicap side,
              1 lane is <1 >, 4lane is < 1 2 3 4 >,
              which needs to be consistent with the sensor side
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* sditf endpoint */
          mipi_lvds_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //The number of lanes of MIPI CSI2 dphy,
              consistent with the sensor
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
                  //The endpoint name of the Vicap SDITF
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

###### 8.1.1.2.2 RK356X {#81122-rk356x}

GC5025 2laneリンクrk3566 EVB2マイピCSI2 dphyのlane2/lane3の例をとって下さい:

**リンク関係: sensor-&gt;csi2 dphy-&gt;mipi CSI host-&gt;vicap 構成の要点**

データ レーンは、使用されるレーンの特定の数を示す必要があります。そうでない場合、データ レーンは MIPI タイプとして認識されません。

dphy は CSI ホスト ノードにリンクする必要があります。

CSI2 dphy HW ノードは有効化する必要があります。

```text
  /* split mode: lane:2/3 */
  gc5025: gc5025@37 {
          status = "okay";
          // It needs to match the matching string in the driver
          compatible = "galaxycore,gc5025";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // Sensor mclk source configuration
          clocks = <&pmucru CLK_WIFI>;
          clock-names = "xvclk";
          //Sensor McLk pinctl settings
          pinctrl-names = "default";
          pinctrl-0 = <&refclk_pins>;
          // Reset pin assignment and active level
          reset-gpios = <&gpio3 RK_PA5 GPIO_ACTIVE_LOW>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_LOW>;
          // The sensor dependent power domain is enabled
          power-domains = <&power RK3568_PD_VI>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          // Module number, which should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "front";
          // Module name
          rockchip,camera-module-name = "TongJu";
          // Lens name
          rockchip,camera-module-lens-name = "CHT842-MD";
          port {
              gc5025_out: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&dphy2_in>;
                  // CSI2 dphy lanes number, 2lanes are <1 2>, 4lanes are <1 2 3 4
  >
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
           status = "okay";
   };
  &csi2_dphy2 {
      //csi2_dphy2 is not used at the same time as csi2_dphy0, mutually exclusive;
  Can be used in parallel with csi2_dphy1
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
                  // The port name on the sensor side
                  remote-endpoint = <&gc5025_out>;
                  // CSI2 dphy lanes, 2lane is <1 2>, 4lane is <1 2 3 4 >, which
  needs to be consistent with the sensor side
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  // The port name of the CSI2 host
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
                  // The port name on the CSI2 dphy side
                  remote-endpoint = <&dphy2_out>;
                  // CSI2 host lanes, 2 lanes are <1 2>, 4lanes are <1 2 3 4 >,
  which need to be consistent with the sensor side
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // The port name on the vicap side
                  remote-endpoint = <&cif_mipi_in>;
                  // CSI2 host lanes, 1 lane is <1>, 4lane is <1 2 3 4 >, which
  needs to be consistent with the sensor side
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              // The port name of the CSI2 host
              remote-endpoint = <&mipi_csi2_output>;
              // The number of lanes on the vicap side, 2lane is <1 2>, 4lane is <1
  2 3 4 >, which needs to be consistent with the sensor side
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          mipi_lvds_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //The number of lanes of MIPI CSI2 dphy, consistent with the sensor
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
                  //The endpoint name of Vicap Mipi SDITF
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

###### 8.1.1.2.3 RK3588 {#81123-rk3588}

IMX464 を DPY1 に接続して例として取得

データ レーンは、使用されるレーンの特定の数を示す必要があります。そうでない場合、データ レーンは mipi タイプとして認識されません。

dphy は CSI ホストノードにリンクする必要があります。csi2_dphy3 は、使用している mipi4_csi2 に対応しています。

csi2_dphy3は単なる論理ノードであり、物理ノードcsi2_dphy1_hwに依存する必要があります。

rkcif_mipi_lvds4は、生体ノードの1つであり、物理ノード rkcif と対応する iommu を設定する必要があります。

rkcif_mipi_lvds4_sditfは仮想子ノードで、ISPをリンクするために使用されるrkcif_mipi_lvds4仮想ノードです。

センサードライバは、一般的に、AVDD / DVDD / DOVDD 3電源動作を実現しています。 電源がRAK809に似ていると、LDOや他の外部電源が直接設定できる場合は、有効ピンはGPIOによって制御され、あなたは、同じ電源を使用して複数のデバイスに適した、パワーノードとして構成されているvcc_mipicsi1を参照することができます。 つまり、DVD電源が別々に供給されることをお勧めします。 パワーは、DVDの不足や、DVDの交換時に、DVDの電源が異なる場合、DVDや、DVDの交換が比較的多く、DVDの電源が、DVDの交換時に、またはDVDの交換が行われる場合があります。

```text
      / {
          vcc_mipicsi1: vcc-mipicsi1-regulator {
              compatible = "regulator-fixed";
              gpio = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
              pinctrl-names = "default";
              pinctrl-0 = <&mipicsi1_pwr>;
              regulator-name = "vcc_mipicsi1";
              enable-active-high;
          };
      };
      &csi2_dphy1_hw {
          status = "okay";
      };
      &csi2_dphy3 {
          status = "okay";
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  mipi_in_ucam: endpoint@1 {
                      reg = <1>;
                      remote-endpoint = <&imx464_out>;
                      data-lanes = <1 2 3 4>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  csidphy3_out: endpoint@0 {
                      reg = <0>;
                      remote-endpoint = <&mipi4_csi2_input>;
                  };
              };
          };
      };
      &i2c4 {
          status = "okay";
          pinctrl-0 = <&i2c4m3_xfer>;
          imx464: imx464@36 {
              compatible = "sony,imx464";
              status = "okay";
              reg = <0x36>;
              clocks = <&cru CLK_MIPI_CAMARAOUT_M4>;
              clock-names = "xvclk";
              pinctrl-names = "default";
              pinctrl-0 = <&mipim0_camera4_clk>;
              avdd-supply = <&vcc_mipicsi1>;
              reset-gpios = <&gpio1 RK_PD6 GPIO_ACTIVE_HIGH>;
              pwdn-gpios = <&gpio3 RK_PC1 GPIO_ACTIVE_HIGH>;
              rockchip,camera-module-index = <0>;
              rockchip,camera-module-facing = "back";
              rockchip,camera-module-name = "CMK-OT1980-PX1";
              rockchip,camera-module-lens-name = "SHG102";
              port {
                  imx464_out: endpoint {
                      remote-endpoint = <&mipi_in_ucam>;
                      data-lanes = <1 2 3 4>;
                  };
              };
          };
      };
      &mipi4_csi2 {
          status = "okay";
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  mipi4_csi2_input: endpoint@1 {
                      reg = <1>;
                      remote-endpoint = <&csidphy3_out>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  mipi4_csi2_output: endpoint@0 {
                      reg = <0>;
                      remote-endpoint = <&cif_mipi_in4>;
                  };
              };
          };
      };
      &pinctrl {
          cam {
              mipicsi1_pwr: mipicsi1-pwr {
                  rockchip,pins =
                      /* camera power en */
                      <4 RK_PA6 RK_FUNC_GPIO &pcfg_pull_none>;
              };
          };
      };
      &rkcif {
          status = "okay";
      };
      &rkcif_mipi_lvds4 {
          status = "okay";
          port {
              cif_mipi_in4: endpoint {
                  remote-endpoint = <&mipi4_csi2_output>;
              };
          };
      };
      &rkcif_mipi_lvds4_sditf {
          status = "okay";
          port {
              mipi4_lvds_sditf: endpoint {
                  remote-endpoint = <&isp0_vir0>;
              };
          };
      };
      &rkcif_mmu {
          status = "okay";
      };
      #if 1
      &rkisp0 {
          status = "okay";
          /* the max input w h and fps of mulit sensor */
          //max-input = <2688 1520 30>;多摄sensor分辨率不一样，需要配置
      };
      &isp0_mmu {
          status = "okay";
      };
      #else //sensor分辨率大于16M(4672x3504)需要2个isp合成处理
      /* dual isp case need width 32 align， height 8 align */
      &rkisp_unite_mmu {
          status = "okay";
      };
      &rkisp_unite {
             status = "okay";
      };
      &rkisp0_vir0 {
             status = "okay";
             rockchip,hw = <&rkisp_unite>;
      };
      #endif
      &rkisp0_vir0 {
          status = "okay";
          port {
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_vir0: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&mipi4_lvds_sditf>;
              };
          };
      };
```

###### 8.1.1.2.4 RV1106 {#81124-rv1106}

DTS 構成は arch/arm/boot/dts/rv1106-evb-cam.dtsi を参照してください

###### 8.1.1.2.5 ***RK3562 {#81125-rk3562}

DTS 構成は arch/arm64/boot/dts/rockchip/rk3562-evb1-cam.dtsi を参照してください

#### 8.1.2 LVDSインターフェース {#812-lvds-interface}

##### 8.1.2.1 VICAP のリンク {#8121-link-vicap}

###### 8.1.2.1.1 RV1126/RV1109 {#81211-rv1126rv1109}

たとえば、IMX327 4lane を呼び出して、リンク関係は次のようになります。

**リンク関係: sensor-&gt;csi dphy-&gt;vicap 構成の要点**

dphy は CSI ホスト ノードをリンクする必要はありません。リンクしないとデータを受信できません。

データ レーンは、使用される特定のレーン数を示す必要があります。そうでない場合、データは受信されません。

バス タイプは 3 に設定する必要があります。そうしないと、LVDS インターフェイスとして認識されず、リンクの確立に失敗します。

```text
  imx327: imx327@1a {
          // It needs to match the matching string in the driver
          compatible = "sony,imx327";
          // sensor I2C device address, 7 bits
          reg = <0x1a>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //Sensor McLk pinctl settings
          pinctrl-names = "default";
          pinctrl-0 = <&mipicsi_clk0>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
          // Reset pin assignment and active level
          reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "front";
          // Module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // Lens name
          rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
          // Ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&mipi_in_ucam0>;
                  //CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >,
  must be specified
                  data-lanes = <4>;
                  //The type of LVDS interface, which must be specified
                  bus-type = <3>;
              };
          };
  };
  &csi_dphy0 {
      //csi2_dphy0 is not used at the same time as csi2_dphy1/csi2_dphy2, mutually exclusive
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
                  // The port name on the sensor side
                  remote-endpoint = <&ucam_out0>;
                  //CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >,
  must be specified
                  data-lanes = <4>;
                  //The type of LVDS interface, which must be specified
                  bus-type = <3>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // The port name of the vicap lite side
                  remote-endpoint = <&cif_lite_lvds_in>;
                  // CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >,
  must be specified
                  data-lanes = <4>;
                  // The type of LVDS interface, which must be specified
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
              // The port name of the CSI2 dphy end
              remote-endpoint = <&csidphy0_out>;
              // CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >, must
  be specified
              data-lanes = <4>;
              //The type of LVDS interface, which must be specified
              bus-type = <3>;
          };
      };
  };
  &rkcif_lite_sditf {
      status = "okay";
      port {
          /* lvds endpoint */
          lite_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //CSI2 dphy has the number of lanes, which is the same as the sensor
              data-lanes = <4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &isp0_mmu {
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
                  //The endpoint name of the lite vicap lvds sditf
                  remote-endpoint = <&lite_sditf>;
              };
          };
      };
  };
```

デュアル ISP 処理を使用する必要がある場合は、次のように変更できます。

```text
  &rkisp {
      status = "disabled";
  };
  &isp0_mmu {
      status = "disabled";
  };
  &rkisp_unite {
      status = "okay";
  };
  &rkisp_unite_mmu {
      status = "okay";
  };
  &rkisp0_vir0 {
      status = "okay";
      /* hw is referenced as a unite node*/
      rockchip,hw = <&rkisp_unite>;
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp0_vir0: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&mipi4_lvds_sditf>;
          };
      };
  };
```

#### 8.1.3 DVP インターフェース {#813-dvp-interface}

##### 8.1.3.1 VICAP のリンク {#8131-link-vicap}

RV1126/RV1109/RK356X/RK3588 プラットフォームでは、DVP の各関連インターフェイスの dts 構成が同じです。

###### 8.1.3.1.1 BT601 {#81311-bt601}

たとえば、AR0230 BT601 をとってみると、リンク関係は次のようになります。

**リンク関係: sensor-&gt;vicap Configuration Essentials**

hsync-active/vsync-active は、設定されていない場合は、BT601 インターフェイスを非同期的に登録して識別するために、v4l2 フレームワークのために構成されなければならない。それはBT656 インタフェースとして認識される。

pclk-sample/bus-width オプション。

現在のセンサーのhsync-acitve/vsync-active/pclk-ativeの有効な極性は、センサー主導のg_mbus_configインターフェイスのフラグで示されなければ、データは受信されません;

ピンクセルは、BT601関連のGPIOの対応するIOMUXを作るためにペアを参照する必要があります。そうしないと、データが受信されないようになります。

g_mbus_config インターフェイスのサンプルコードは以下の通りです。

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

DTS 構成の例は次のとおりです。

```text
  ar0230: ar0230@10 {
          // It needs to match the matching string in the driver
          compatible = "aptina,ar0230";
          // sensor I2C device address, 7 bits
          reg = <0x10>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          power-domains = <&power RV1126_PD_VI>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
          //Configure the DVP-related data pins and clock pins
          pinctrl-names = "default";
          pinctrl-0 = <&cifm0_dvp_ctl>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "back";
          // Module name
          rockchip,camera-module-name = "CMK-OT0836-PT2";
          // Lens name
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
              //The name of the sensor endpoint
              remote-endpoint = <&cam_para_out1>;
              //Relevant configuration parameters on the sensor side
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
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //Relevant configuration parameters on the sensor side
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
                  //The endpoint name of the DVD SDITF
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

###### 8.1.3.1.2 BT656/BT1120 {#81312-bt656bt1120}

BT656/BT1120 DTSの使い方は一貫してあります。

Ava FPGA BT1120を例にとらえ、リンク関係は次の通りです。

链接关系:センサー-&gt;vicap

設定の要点

hsync-active/vsync-active は設定しません。そうしないと、v4l2 フレームワークは非同期に登録する際に BT601 として認識されます。

pclk-sample/bus-width オプション。

現在のセンサーのpclk-ativeの有効な極性はセンサー主導のg_mbus_configインターフェイスの旗変数によって、そうでなければデータが受け取られません示されなければなりません;

v4l2_subdev_video_opsのクエリストされたインターフェイスは、現在のインターフェースがATSCインタフェースであることを示す、実装されなければ、データは受信されません。

RKMODULE_GET_BT656_MBUS_INFO、BT656/BT1120を実装しなければならないのは、このioctl、インタフェース互換、実装参照drivers/media/i2c/nvp6158_drv/nvp6158_v4l2.cと呼ばれています

ピンクセルは、BT656/BT1120関連のGPIOのIOMUXを実装するために、ペアを参照する必要があります。それ以外の場合は、データを受信できません。

g_mbus_config インターフェイスのサンプルコードは以下の通りです。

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

DTS 構成の例は次のとおりです。

```text
  avafpga: avafpga@70 {
      // It needs to match the matching string in the driver
      compatible = "ava,fpga";
      // sensor I2C device address, 7 bits
      reg = <0x10>;
      // Sensor mclk source configuration
      clocks = <&cru CLK_CIF_OUT>;
      clock-names = "xvclk";
      //The sensor dependent power domain is enabled
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // Powerdown pin assignment and active level
      power-domains = <&power RV1126_PD_VI>;
      pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
      //Configure the DVP-related data pins and clock pins
      pinctrl-names = "default";
      pinctrl-0 = <&cifm0_dvp_ctl>;
      // Module number, which should not be repeated
      rockchip,camera-module-index = <0>;
      // Module orientation, with "back" and "front"
      rockchip,camera-module-facing = "back";
      // Module name
      rockchip,camera-module-name = "CMK-OT0836-PT2";
      // Lens name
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
              //The name of the sensor endpoint
              remote-endpoint = <&cam_para_out2>;
              //Sensor-side related configuration parameters, optional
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
              //ISP virtual device port name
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
                  //The endpoint name of the DVD SDITF
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

###### 8.1.3.1.3 RV1106 DVP DTSノート {#81313-rv1106-dvp-dts-notes}

前の構成の説明を参照してください。基本的には変更されていませんが、実際のハードウェア リンク構成に従って MCLK およびその他のハードウェア リソースに注意してください。

RV1106はDVPと正しいPINCTRLの両方のPINCTRLをサポートし、ハードウェアの使用状況に基づいてDTSで参照する必要があります。 エム・ツー:

BT1120、16bitデータサポートBT656、8bitデータサポートBT601、8/10/12bitデータ この一連のピンが存在し、Mpi dphyピンのマルチプレックス、Mpi dphyの動作状態がTTLモードで構成されるため、rkcif_dvpノードはmipi dphyノードを参照する必要があります。

```text
  &rkcif_dvp {
      status = "okay";
      rockchip,dphy_hw = <&csi2_dphy_hw>;
          ......
```

}；

M1: BT656、8bitデータサポートBT601、8/10データをMIPIと同じ時間で使用することができます。

注: 現在、RK プラットフォームの DVD データは高度に調整されているため、ハードウェアが要求どおりに設計されずに収集できないことを防ぐために、ハードウェアを設計する際には RK ハードウェア デザイン リファレンス ガイドを詳細に読む必要があります。

#### 8.1.4 マルチセンサーの登録 {#814-multi-sensor-registration}

単一のハードウェア ISP は、複数のデバイスを仮想化することで、多重化された複数の生のセンサー データを処理します。

RV1109/RV1126/RK356X VICAP は DVP RAW データを収集するためにのみ非コンパクトに格納することができます。 ISP 処理 RAW は、DVP RAW データの事前計算のために、デフォルトでコンパクトなストレージに基づいています。 ISP/VICAP RAW ストレージ フォーマットを構成する方法は、を参照してください。 待链接

##### 8.1.4.1 RV1126/RV1109 {#8141-rv1126rv1109}

**リンク関係 isp0-&gt;ispp0 および isp1-&gt;ispp1 は固定構成 rv1126.dtsi**

RV1109/RV1126 ISP/ISPP、帯域幅が許せば最大 4 方向多重化は、RV1126.DTSI の rkisp_vir0~rkisp_vir4/rkispp_vir0~rkispp_vir4 によって追加できます。

**ISP への MIPI または ISP への CIF はオプションです。**

RV1109/RV1126は2つのPHYインターフェイスを支えます、各PHYはMIPI/LVDSとして多重になり、4LANEまで支えます。

RV1109/RV1126は1つのDVPインターフェイスを支え、BT601/BT656/BT1120を支える。

ISP は MIPI または DVP 入力をサポートしています。MIPI/DVP は 2 つのうち 1 つだけを選択でき、同時に動作することはできません。

VICAP は MIPI/LVDS/DVP をサポートします。MIPI/LVDS は多重化関係であり、同時に使用することはできません。DVP は前者と同時に使用できます。

Vicap Lite は LVDS のみをサポートします。

上記ハードウェア構成の理解により、RV1109/RV1126は現在3までのRAWセンサー入力ISP処理をサポートしています。

###### 8.1.4.1.1 デュアルエントリー ISP 処理用センサー 0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 センサー1(mipi)-&gt;csi_dphy1-&gt;isp1-&gt;ispp1 {#81411-dual-entry-isp-processing-sensor0mipi-csi_dphy0-csi2-vicap-isp0-ispp0-sensor1mipi-csi_dphy1-isp1-ispp1}

例参照:arch/arm/boot/dts/rv1109-evb-ddr3-v12-facial-gate.dts gc2053-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp1-&gt;ispp1 ov2718-&gt;csi_dphy1-&gt;isp0-&gt;ispp0 異なる解像度については、次の構成が重要である

```dts
&rkispp {
         status = "okay";
         /* the max input w h and fps of mulit sensor */
         max-input = <2688 1520 30>;// Maximum width and height and frame rate for different sensors
};
```

###### 8.1.4.1.2 3 エントリ ISP 処理 sensor0（mipi）-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0センサー1（mipi）-&gt;csi_dphy1-&gt;isp1-&gt;ispp1 センサー2（DVP）-&gt;vicap-&gt;isp2-&gt;ispp2 {#81412-three-entry-isp-processing-sensor0mipi-csi_dphy0-csi2-vicap-isp0-ispp0-sensor1mipi-csi_dphy1-isp1-ispp1-sensor2dvp-vicap-isp2-ispp2}

または

センサー0 (mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 センサー1 (lvds)-&gt;csi_dphy1-&gt;vicap lite-&gt;isp1-&gt;ispp1 センサー2 (DVP)-&gt;vicap-&gt;isp2-&gt;ispp2-9870

参考例:

bf2253-0(mipi)-&gt;dphy0-&gt;csi2-&gt;vicap(mipi)-&gt;isp0-&gt;ispp0 bf2253-1(mipi)-&gt;dphy1-&gt;isp1-&gt;ispp1 gc1054(dvp)-&gt;vicap(dvp)-&gt;isp2-&gt;ispp2

```text
  &i2c1 {
      status = "okay";
       clock-frequency = <400000>;
      gc1054: gc1054@21 {
                 compatible = "galaxycore,gc1054";
              reg = <0x21>;
                 clocks = <&cru CLK_CIF_OUT>;
              clock-names = "xvclk";
              power-domains = <&power RV1126_PD_VI>;
              pwdn-gpios  = <&gpio3 RK_PA5 GPIO_ACTIVE_HIGH>;
              reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
              rockchip,grf = <&grf>;
              pinctrl-names = "default";
              pinctrl-0 = <&cifm0_dvp_ctl>;
              rockchip,camera-module-index = <0>;
              rockchip,camera-module-facing = "back";
              rockchip,camera-module-name = "GC1054_B";
              rockchip,camera-module-lens-name = "GC1054_LEN";
                 port {
                      cam_para_out1: endpoint {
                      remote-endpoint = <&cif_para_in>;
                          bus-width = <10>;
                          hsync-active = <1>;
                          vsync-active = <1>;
              };
          };
      };
      bf2253_isp0: bf2253_isp0@6d {
            compatible = "ovti,bf2253_isp0";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            pinctrl-0   = <&mipicsi_clk0>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio1 RK_PD4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <1>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                cam_out1: endpoint {
                      remote-endpoint = <&mipi_in_ucam>;
                      data-lanes = <1>;
                  };
            };
       };
  };
  &i2c3 {
      status = "okay";
      clock-frequency = <400000>;
      pinctrl-names = "default";
      pinctrl-0 = <&i2c3m2_xfer>;
      bf2253_isp1: bf2253_isp1@6d {
            compatible = "ovti,bf2253_isp1";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            //pinctrl-names = "rockchip,camera_sleep";
            pinctrl-0 = <&mipicsi_clk1>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio3 RK_PA4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio2 RK_PA0 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <2>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                 cam_out0: endpoint {
                     remote-endpoint = <&csi_dphy1_input>;
                     data-lanes = <1>;
                 };
            };
       };
  };
  &csi_dphy0 {
      status = "okay";
      ports {
          port@0 {
              mipi_in_ucam: endpoint@1 {
                  remote-endpoint = <&cam_out1>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy0_out: endpoint@0 {
                  remote-endpoint = <&mipi_csi2_input>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &csi_dphy1 {
      status = "okay";
      ports {
          port@0 {
              csi_dphy1_input: endpoint@1 {
                  remote-endpoint = <&cam_out0>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy1_output: endpoint@0 {
                  remote-endpoint = <&isp_in1>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          port@0 {
              mipi_csi2_input: endpoint@1 {
                  remote-endpoint = <&csi_dphy0_out>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              mipi_csi2_output: endpoint@0 {
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          lvds_sditf: endpoint {
              remote-endpoint = <&isp_in0>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_dvp {
          status = "okay";
          //iommus = <&rkcif_mmu>;
          ///delete-property/ memory-region;
          port {
                  /* Parallel bus endpoint */
                  cif_para_in: endpoint {
                          remote-endpoint = <&cam_para_out1>;
                          bus-width = <8>;
                          hsync-active = <1>;
                          vsync-active = <1>;
                  };
          };
  };
  &rkcif_dvp_sditf {
          status = "okay";
          port {
                  /* Parallel bus endpoint */
          dvp_sditf: endpoint {
                          remote-endpoint = <&isp_in2>;
                  };
          };
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in0: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&lvds_sditf>;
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
              isp_in1: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&csi_dphy1_output>;
              };
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in2: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
  &rkispp_vir0 {
      status = "okay";
  };
  &rkispp_vir1 {
      status = "okay";
  };
  &rkispp_vir2 {
          status = "okay";
  };
  &rkcif {
          status = "okay";
  };
  rkisp: rkisp@ffb50000 {
      status = "okay";
  };
  &rkispp {
      status = "okay";
      max-input = <1600 1200 30>;
      memory-region = <&isp_reserved>;
      /* the max input w h and fps of mulit sensor */
  };
   rkcif_mmu: iommu@ffae0800{
      status = "disabled";
  };
   rkisp_mmu: iommu@ffb51a00 {
      status = "disabled";
  };
  &rkispp_mmu {
      status = "disabled";
  };
```

##### 8.1.4.2 RK3566/RK3568 {#8142-rk3566rk3568}

帯域幅が許すとき、最大4倍のRK356X ISPはRK3568.DTSIでrkisp_vir0~rkisp_vir4によって加えることができます

**ISP への MIPI または ISP への CIF はオプションです。**

RK356X は 1 つの 4 レーン PHY インターフェイスをサポートしており、これを 2 つの 2 レーン PHY に分割できます。 rk356x は 1 つの DVD インターフェイスをサポートし、BT601/BT656/BT1120 をサポートします。ISP は MIPI または DVP 入力をサポートします。MIPI/DVP は 2 つのうち 1 つだけを選択でき、同時に動作することはできません。 VICAP は MIPI/DVP をサポートします: MIPI と DVP を同時に使用できます。上記のハードウェア構成を理解することで、RK356X は現在、ISP 処理で最大 3 つの RAW センサーをサポートしています。

###### 8.1.4.2.1 デュアル インテーク ISP 処理: {#81421-dual-intake-isp-processing}

参考例：

ov5695-&gt;dphy1-&gt;isp_vir0 gc5025-&gt;dphy2-&gt;csi2-&gt;vicap-&gt;isp_vir1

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

###### 8.1.4.2.2 スリーショット ISP 処理: {#81422-three-shot-isp-processing}

参考例：

gc2053(mipi)-&gt;dphy1-&gt;isp0 sc1330(dvp)-&gt;vicap(dvp)-&gt;isp1 ov5695(mipi)-&gt;dphy2-&gt;csi2-&gt;vicap(mipi)-&gt;isp2

```text
  &i2c2 {
      status = "okay";
      pinctrl-0 = <&i2c2m1_xfer>;
      /* split mode: lane0/1 */
      gc2053: gc2053@37 {
          status = "okay";
          compatible = "galaxycore,gc2053";
          reg = <0x37>;
          clocks = <&cru CLK_CAM0_OUT>;
          clock-names = "xvclk";
          /* Set pinctl of xvclk in &pinctl */
          power-domains = <&power RK3568_PD_VI>;
          reset-gpios = <&gpio4 RK_PB1 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PD0 GPIO_ACTIVE_LOW>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          rockchip,camera-module-index = <0>;
          rockchip,camera-module-facing = "front";
          rockchip,camera-module-name = "rgbd";
          rockchip,camera-module-lens-name = "Optics";
          port {
              gc2053_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &i2c3 {
      status = "okay";
      pinctrl-0 = <&i2c3m0_xfer>;
      sc1330: sc1330@32 {
          status = "okay";
          compatible = "smartsens,sc1330";
          reg = <0x32>;
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          power-domains = <&power RK3568_PD_VI>;
          pinctrl-names = "default";
          /* conflict with gmac1m1_rgmii_pins & cif_clk*/
          pinctrl-0 = <&cif_clk &cif_dvp_clk &cif_dvp_bus10>;
          /*avdd-supply = <&vcc2v8_dvp>;*/
          /*dovdd-supply = <&vcc1v8_dvp>;*/
          /*dvdd-supply = <&vcc1v8_dvp>;*/
          reset-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PC7 GPIO_ACTIVE_LOW>;
          rockchip,camera-module-index = <2>;
          rockchip,camera-module-facing = "back";
          rockchip,camera-module-name = "default";
          rockchip,camera-module-lens-name = "default";
          port {
              sc1330_out: endpoint {
                  remote-endpoint = <&dvp_in_bcam>;
              };
          };
      };
  };
  &i2c4 {
      status = "okay";
      pinctrl-0 = <&i2c4m0_xfer>;
      clock-frequency = <1000000>;
      /* split mode: lane:2/3 */
      ov5695: ov5695@36 {
                  status = "okay";
                  compatible = "ovti,ov5695";
                  reg = <0x36>;
                  clocks = <&cru CLK_CAM0_OUT>;
                  clock-names = "xvclk";
                  power-domains = <&power RK3568_PD_VI>;
                  pinctrl-names = "default";
                  pinctrl-0 = <&cif_clk>;
                  reset-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_HIGH>;
                  pwdn-gpios = <&gpio4 RK_PC6 GPIO_ACTIVE_HIGH>;
                  rockchip,camera-module-index = <1>;
                  rockchip,camera-module-facing = "front";
                  rockchip,camera-module-name = "TongJu";
                  rockchip,camera-module-lens-name = "CHT842-MD";
                  port {
                          ov5695_out: endpoint {
                                  remote-endpoint = <&dphy2_in>;
                                  data-lanes = <1 2>;
                          };
                  };
      };
  };
  &csi2_dphy_hw {
      status = "okay";
  };
  &csi2_dphy1 {
      status = "okay";
      /*
       * dphy1 only used for split mode,
       * can be used  concurrently  with dphy2
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc2053_out>;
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
                  remote-endpoint = <&ov5695_out>;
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
  &rkcif {
      status = "okay";
  };
  &rkcif_mmu {
      status = "okay";
  };
  &rkcif_mipi_lvds {
      status = "okay";
      /* csi2 link to rkcif, using rkcif to capture stream */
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
              remote-endpoint = <&isp2_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          dvp_in_bcam: endpoint {
              remote-endpoint = <&sc1330_out>;
              bus-width = <10>;
              vsync-active = <0>;
              hsync-active = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      /* parallel endpoint */
      port {
          dvp_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              bus-width = <10>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <1920 1080 30>;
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
              remote-endpoint = <&dphy1_out>;
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp1_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&dvp_sditf>;
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp2_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&mipi_lvds_sditf>;
          };
      };
  };
```

##### 8.1.4.3 RK3588 {#8143-rk3588}

1 円 RK3588マルチセンサーサポートの指示待链接を参照してください

2\。 arch/arm64/boot/dts/rockchip/rk3588-evb1-cam-6x.dtsi を参照してください。

3 円 デュアルISPユニットモード用

1）デュアルカメラをサポート、最大解像度7424x2160

2）3/4カメラをサポート、最大解像度4864x1536

DTS 構成は、上記の結合モードの単一カメラ構成の説明で説明されており、次のように構成されます。 ISP ノード

```text
&rkisp0_vir1 {
     status = "okay";
     rockchip,hw = <&rkisp_unite>;
   //Other omissions
};
&rkisp0_vir2 {
     status = "okay";
     rockchip,hw = <&rkisp_unite>;
   //Other omissions
};
```

##### 8.1.4.4 RV1106 {#8144-rv1106}

dts リファレンス arch/arm/boot/dts/rv1106-evb-dual-cam.dtsi

ハードウェア ISP はデュアル カメラをサポートし、最大解像度は 1080p です。この解像度より大きい場合は、単一のフレーム 2 リードバックで処理する必要があります。欠点として、より多くの ISP スループットが消費され、帯域幅が増加し、出力フレーム レートが低くなります。

##### 8.1.4.5 RK3562 {#8145-rk3562}

dts リファレンス arch/arm64/boot/dts/rockchip/rk3562-evb2-ddr4-v10-dual-camera.dts

デュアルカメラ、最大解像度は 3840x2160

3 つのカメラ、最大解像度は 3840x2160 2688x1536 および 2688x1536

4 台のカメラ、最大解像度は 2688x1536

### 8.2 CIS ドライバーの説明 {#82-cis-driver-description}

カメラ センサーは I2C を使用してメイン コントロールと対話し、センサー ドライバーは現在 I2C デバイス ドライバー モードに従って実装されており、センサー ドライバーは V4l2 subdev メソッドも使用してホスト ドライバーとの対話を実現します。

#### 8.2.1 データ型の簡単な説明 {#821-a-brief-description-of-the-data-type}

##### 8.2.1.1 struct i2c_driver を指示します {#8211-struct-i2c_driver}

【説明】

I2Cデバイスドライバー情報の定義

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

<!-- Source: English PDF p63, table unit 302 -->

| メンバー名 | 説明 |
| --- | --- |
| @ドライバー | デバイスドライバモデルドライバーは、DTS登録デバイスと一致するドライバ名とof_match_tableを主成分としています。 .probe 関数は、of_match_table の互換性のあるフィールドが DTS ファイルの互換フィールドにマッチしたときに呼び出されます。 |
| @id_table | このドライバがサポートするI2Cデバイスのリスト カーネルがof_match_tableと一致するdts登録デバイスを使用しない場合、カーネルは一致するようにテーブルを使用します |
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
      .probe        = &os04a10_probe,
      .remove        = &os04a10_remove,
      .id_table    = os04a10_match_id,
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

##### 8.2.1.2 は v4l2_subdev_ops を指示します {#8212-struct-v4l2_subdev_ops}

【説明】

サブ開発用の ops コールバックを定義します。

【定義】

```text
  struct v4l2_subdev_ops {
      const struct v4l2_subdev_core_ops    *core;
      ……
      const struct v4l2_subdev_video_ops    *video;
      ……
      const struct v4l2_subdev_pad_ops    *pad;
  };
```

【主要メンバー】

<!-- Source: English PDF p64, table unit 312 -->

| メンバー名 | 説明 |
| --- | --- |
| .core | サブ開発用のコア運用コールバックを定義する |
| .ビデオ | v4l デバイスがビデオ モードで開かれたときに使用されるコールバック。 |
| .pad | v4l2-subdev パッド レベルの操作 |

【例】

```text
  static const struct v4l2_subdev_ops os04a10_subdev_ops = {
      .core    = &os04a10_core_ops,
      .video    = &os04a10_video_ops,
      .pad    = &os04a10_pad_ops,
  };
```

##### 8.2.1.3 struct v4l2_subdev_core_ops を指示します {#8213-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p65, table unit 321 -->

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

現在、モジュール情報のクエリと OTP 情報の設定には、次のプライベート IOCTL が使用されます。

<!-- Source: English PDF p66, table unit 325 -->

| プライベート ioctl | 説明 |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | モジュール情報については、rkmodule_inf を指示するを参照してください。 |
| RKMODULE_AWB_CFG | AWB へのスイッチセンサーの補償機能; モジュールが金色の awb 値をフラッシュしないと、この設定を設定できます。 struct rkmodule_awb_cfg を参照してください。 |
| RKMODULE_LSC_CFG | LSC のためのスイッチ センサーの補償機能; 詳しい参照は rkmodule_lsc_cfg を指示します; |
| PREISP_CMD_SET_HDRAE_EXP | HDR 露出設定は、preisp_hdrae_exp_s を参照して詳細です |
| RKMODULE_SET_HDR_CFG | HDRモードを設定すると、通常のHDRモードとHDRモードの間で切り替えることができます。 ドライバーの適応の正常およびHDR 2グループの設定情報を参照する必要があります。 詳細はrkmodule_hdr_cfgを指示します |
| RKMODULE_GET_HDR_CFG | 現在のHDRモード struct rkmodule_hdr_cfg に詳細な参照を得る |
| RKMODULE_SET_CONVERSION_GAIN | 変換ゲイン機能付きIMX347、OS04A10センサーなどのリニアモードのコンバージョンゲインを設定し、センサはコンバージョンゲインをサポートしていないため、実装できません。 |

##### 8.2.1.4 struct v4l2_subdev_video_ops {#8214-struct-v4l2_subdev_video_ops}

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

<!-- Source: English PDF p67, table unit 332 -->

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

##### 8.2.1.5 struct v4l2_subdev_pad_ops {#8215-struct-v4l2_subdev_pad_ops}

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

<!-- Source: English PDF p68, table unit 341 -->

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

##### 8.2.1.6 struct v4l2_ctrl_ops を指示します {#8216-struct-v4l2_ctrl_ops}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p68, table unit 350 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | 実際に新しい制御値を設定します。 |

【例】

```text
  static const struct v4l2_ctrl_ops os04a10_ctrl_ops = {
      .s_ctrl = os04a10_set_ctrl,
  };
```

RKISP ドライバーは、フレームワークによって提供されるユーザー制御機能の使用を要求し、カメラセンサー ドライバーは、次の制御機能を実装しなければなりません。:CIS驱动V4L2 コントロール 列表1待链接

##### 8.2.1.7 struct xxxx_mode {#8217-struct-xxxx_mode}

【説明】

センサーは各モードの情報をサポートできます。

この構造はセンサー ドライバーでよく見られますが、V4L2 標準では必須ではありません。機能が増加するにつれて、要求に応じて構造に変数を追加できます。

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

<!-- Source: English PDF p69, table unit 361 -->

| メンバー名 | 説明 |
| --- | --- |
| .bus_fmt | センサー出力フォーマットは、toMEDIA_BUS_FMT 表 待链接を参照します |
| .width | 有効な画像幅は、センサーによって現在設定されている幅出力と一致している必要があります。 |
| .高さ | 有効な画像の高さは、センサーによって現在設定されている HEIGHT 出力と一致している必要があります。 |
| .max_fps | 画像 FPS、分母/分子は fps |
| hts_def | デフォルトの HTS は、有効な画像幅 + HBLANK です。 |
| vts_def | デフォルトの VTS は、有効な画像の高さ + VBLANK です。 |
| exp_def | デフォルトの露出時間 |
| *reg_list | レジスタ一覧 |
| .hdr_mode | センサー動作モード、リニアモードをサポート、2 フレーム合成 HDR、3 フレーム合成 HDR |
| .vc[PAD_MAX] | MIPI VC チャネルを構成する |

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

##### 8.2.1.8 構造 v4l2_mbus_framefmt {#8218-struct-v4l2_mbus_framefmt}

【説明】

メディアバス上のフレームフォーマット

【定義】

```text
  struct v4l2_mbus_framefmt {
      __u32            width;
      __u32            height;
      __u32            code;
      __u32            field;
      __u32            colorspace;
      __u16            ycbcr_enc;
      __u16            quantization;
      __u16            xfer_func;
      __u16            reserved[11];
  };
```

【主要メンバー】

<!-- Source: English PDF p71, table unit 371 -->

| メンバー名 | 説明 |
| --- | --- |
| 幅 | フレーム幅 |
| 高さ | フレーム高さ |
| コード | toMEDIA_BUS_FMT 表 を参照して下さい |
| フィールド | V4L2_FIELD_NONE:フレーム出力モードV4L2_FIELD_INTERLACED:フィールド出力モード |

【例】

##### 8.2.1.9 struct rkmodule_base_inf を指示します {#8219-struct-rkmodule_base_inf}

【説明】

モジュールの基本情報。上位層はこの情報を使用して IQ と照合します。

【定義】

```text
  struct rkmodule_base_inf {
      char sensor[RKMODULE_NAME_LEN];
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p71, table unit 379 -->

| メンバー名 | 説明 |
| --- | --- |
| センサー | センサードライバーから取得したセンサーの名前 |
| モジュール | モジュール名は DTS 設定から取得され、モジュール情報が優先されます。 |
| レンズ | DTS 構成から取得されたレンズ名はモジュール データの影響を受けます。 |

【例】

##### 8.2.1.10 struct rkmodule_fac_inf {#82110-struct-rkmodule_fac_inf}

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

<!-- Source: English PDF p72, table unit 387 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうかの識別 |
| モジュール | モジュール名、OTP から番号を取得、番号からモジュール名を取得 |
| レンズ | レンズ名、OTP から番号を取得、番号からレンズ名を取得 |
| 年 | 製造年（2012 年の場合は 12 など） |
| 月 | 生産月 |
| 日 | 製造日 |

【例】

##### 8.2.1.11 は rkmodule_awb_inf を指示します {#82111-struct-rkmodule_awb_inf}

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

<!-- Source: English PDF p73, table unit 395 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうかの識別 |
| r_value | 現在のモジュールの AWB R 測定情報 |
| b_value | 現在のモジュールの AWB B 測定情報 |
| gr_value | 現在のモジュールの AWB GR 測定情報 |
| gb_value | 現在のモジュールの AWB GB 測定情報 |
| golden_r_value | 一般的なモジュールの AWB R 測定情報は、焼き付けられていない場合、0 に設定されます。 |
| golden_b_value | 一般的なモジュールの AWB B 測定情報は、焼き付けられていない場合、0 に設定されます。 |
| golden_gr_value | 一般的なモジュールの AWB GR 測定情報は、焼き付けられていない場合、0 に設定されます。 |
| golden_gb_value | 一般的なモジュールの AWB GB 測定情報は、焼き付けられていない場合、0 に設定されます。 |

【例】

##### 8.2.1.12 は rkmodule_lsc_inf を指示します {#82112-struct-rkmodule_lsc_inf}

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

<!-- Source: English PDF p74, table unit 403 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうかの識別 |
| lsc_w | LSC テーブルの実際の幅 |
| lsc_h | LSCテーブルの実際の高さ |
| decimal_bits | LSC測定情報が取得できない場合、小数点以下の桁数は0となります。 |
| lsc_r | LSC R アッセイ情報 |
| lsc_b | LSC B アッセイ情報 |
| lsc_gr | LSC GR アッセイ情報 |
| lsc_gb | LSC GB アッセイ情報 |

【例】

##### 8.2.1.13 struct rkmodule_af_inf {#82113-struct-rkmodule_af_inf}

【説明】

モジュール OTP af 測定情報

【定義】

```text
  struct rkmodule_af_inf {
      __u32 flag; // The identity of whether the group information is valid
      __u32 vcm_start; // VCM start-up current
      __u32 vcm_end; // VCM terminates the current
      __u32 vcm_dir; // VCM determination direction
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p74, table unit 411 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうかの識別 |
| vcm_start | VCM起動電流 |
| vcm_end | VCM は電流を終了します |
| vcm_dir | VCM決定方向 |

【例】

##### 8.2.1.14 struct rkmodule_inf {#82114-struct-rkmodule_inf}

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

<!-- Source: English PDF p75, table unit 419 -->

| メンバー名 | 説明 |
| --- | --- |
| ベース | モジュールの基本情報 |
| ファック | モジュール OTP ファクトリー情報 |
| あーあ | モジュールOTP awb測定情報 |
| LSC | モジュール OTP lsc 測定情報 |
| AF | モジュール OTP af 測定情報 |

【例】

##### 8.2.1.15 struct rkmodule_awb_cfg {#82115-struct-rkmodule_awb_cfg}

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

<!-- Source: English PDF p76, table unit 427 -->

| メンバー名 | 説明 |
| --- | --- |
| 有効にする | AWB補正が有効かどうかを識別します |
| golden_r_value | 代表的なモジュールのAWB R測定情報 |
| golden_b_value | 代表的なモジュールのAWB B判定情報 |
| golden_gr_value | 代表的なモジュールのAWB GR判定に関する情報 |
| golden_gb_value | 代表的なモジュールのAWB GB測定情報 |

【例】

##### 8.2.1.16 は rkmodule_lsc_cfg を指示します {#82116-struct-rkmodule_lsc_cfg}

【説明】

【定義】

【主要メンバー】

【例】

【説明】

【定義】

【主要メンバー】

【例】

## 9. . 破片版の別の {#9-chip-version-different}

<!-- Source: English PDF p77, table unit 439 -->

| SOC | VI IP | VI インターフェース | ベイヤー CIS 最大解像度 | 特徴 |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 3072x2048 | 最大 3 フレームの HDR |
| RK3566 | ISP21 Lite:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x3072 | HDRなし |
| RK3568 | ISP21:1 VICAPフル:1 | MIPI DPHY: 2 x 2Lanes または 1 x 4Lanes 2.5Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4096x3072 | 最大 2 フレームの HDR |
| RV1126 | ISP20 (ISP + ISPP): 1 ビンキャップ フル:1 ビンキャップ ライト:1 | MIPI DPHY: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601/BT656/BT1120 pclk: 150MHz | 4416x3312 | 最大 3 フレームの HDR |

## 日 時 CIS(cmosイメージセンサー)ドライバー {#10-cis-cmos-image-sensor-driver}

### 10.1 CIS デバイス登録 (DTS) {#101-cis-device-registration-dts}

#### 10.1.1 単一登録 {#1011-single-registration}

##### 10.1.1.1 MIPIインターフェース {#10111-mipi-interface}

RV1126およびRV1106プラットフォームでは、csi_dphy0およびcsi_dphy1に対応した2つの独立した完全な標準的な物理 mipi csi2 dphys が、dts (RV1126.dtsi を参照) で、以下の特徴があります。

最大データ レーンは 4 レーンです。

最大料金は 2.5Gbps/レーンです。

RK356Xプラットフォームでは、標準物理 mipi csi2 dphy が 1 つだけあります。これは、2 つのモードで動作する: フルモードと分割モード、 3 つの論理 dphy に分割できる (rk3568.dtsi 参照)。 csi2_dphy0/csi2_dphy1/csi2_dphy2 (rk3568.dtsi 参照)。この機能は、次のようになります。

**フルモード**

csi2_dphy0、csi2_dphy0、csi2_dphy1/csi2_dphy2は相互に排他的であり、同時に使用できません。

最大データ レーンは 4 レーンです。

最大料金は 2.5Gbps/レーンです。

**分割モード**

csi2_dphy1とcsi2_dphy2のみを使用し、csi2_dphy0と相互に排他的に使用し、同時に使用することはできません。

csi2_dphy1 と csi2_dphy2 は同時に使用できます。

csi2_dphy1とcsi2_dphy2の最大データレーンは2レーンです。

csi2_dphy1は、物理的なdphyのlane0/lane1に対応します。

csi2_dphy2は、物理的なdphyのlane2/lane3に対応します。

最大料金 2.5Gbps/レーン

特定の dts の使用例については、次の例を参照してください。

###### 10.1.1.1.1 ISPへのリンク {#101111-link-to-isp}

**RV1126/RV1106のプラットホーム**

RV1126 isp と os04a10 を以下の例に取ります。

**リンク関係: センサー&gt;csi_dphy-&gt;isp-&gt;ispp**

arch/arm/boot/dts/RV1126-evb-v10.dtsi

**設定のポイント**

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

**RK356Xのプラットホーム**

rk3566 isp と gc8034 4lane を例として説明してみましょう。

**リンク関係: センサー&gt;csi2_dphy0-&gt;isp構成ポイント**

データレーンを構成する必要がある

csi2_dphy_hwノードを有効にする必要があります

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

###### 10.1.1.1.2 VICAP へのリンク {#101112-link-to-vicap}

**RV1126/RV1109のプラットホーム**

mipi os04a10 4lane リンク vicap を例に挙げます。

**リンク関係: sensor-&gt;csi dphy-&gt;mipi csi host-&gt;vicap 設定ポイント:**

data-lanes は使用するレーンの数を指定する必要があります。指定しない場合、mipi タイプとして認識されません。

dphy は csi ホスト ノードにリンクする必要があります。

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

**RK356Xのプラットホーム**

例として、rk3566 evb2 mipi csi2 dphy のレーン 2/レーン 3 をリンクする gc5025 2lane を取り上げます。

**リンク関係: sensor-&gt;csi2 dphy-&gt;mipi csi host-&gt;vicap 設定ポイント**

data-lanes は使用するレーンの数を指定する必要があります。指定しない場合、mipi タイプとして認識されません。

dphy は csi ホスト ノードにリンクする必要があります。

csi2 dphy ハードウェア ノードを有効にする必要があります。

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

##### 10.1.1.2 LVDSインターフェース {#10112-lvds-interface}

###### 10.1.1.2.1 VICAP へのリンク {#101121-link-to-vicap}

**RV1126/RV1109のプラットホーム**

imx327 4lane を例にとると、リンク関係は次のようになります。

**リンク関係: sensor-&gt;csi dphy-&gt;vicap 構成ポイント**

dphy は CSI ホスト ノードにリンクする必要はありません。リンクしないとデータが受信されません。

データ レーンでは、使用する特定のレーン数を指定する必要があります。指定しないと、データが受信されなくなります。

バス タイプは 3 に設定する必要があります。そうしないと、LVDS インターフェイスとして認識されず、リンクの確立に失敗します。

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

##### 10.1.1.3 DVP インターフェース {#10113-dvp-interface}

###### 10.1.1.3.1 VICAP へのリンク {#101131-link-to-vicap}

RV1126/RV1106/RK356X プラットフォームでは、DVP の各関連インターフェイスのdts構成は同じです。

**BT601**

ar0230 BT601を例にとって、リンク関係は次の通りです。

**リンク関係: センサー-&gt;vicap 構成ポイント**

hsync-active/vsync-active は、BT601 インターフェイスを識別するために v4l2 フレームワークの非同期登録用に構成する必要があります。構成されていない場合は、BT656 インターフェイスとして識別されます。

pclk-sample/bus-width はオプションです。

センサードライバのg_mbus_configインターフェイスでは、現在のセンサーのhsync-acitve/vsync-active/pclk-ativeの有効偏光度がフラグで示されなければ、データは受信されません。

pinctrl は、BT601 関連の gpio の対応する iomux を行うために引用する必要があります。そうしないと、データを受信する失敗につながるでしょう。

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

**BT656/BT1120**

BT656/BT1120のdtsの使用は同じです。

ava fpga bt1120 を例として、リンク関係は次のとおりです。

**リンク関係: センサー-&gt;vicap 構成ポイント**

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

#### 10.1.2 マルチセンサーの登録 {#1012-multi-sensor-registration}

単一のハードウェア isp が複数のデバイスを仮想化し、複数の生のセンサー データを時分割多重で処理します。

rv1109/rv1126/rk356x vicap が dvp raw データを収集する場合、非コンパクト ストレージにのみ保存できます。デフォルトで ISP 処理 raw はコンパクト ストレージに保存されます。isp での dvp raw データ処理の注意事項については、「ISP/VICAP RAW ストレージ形式の設定方法」を参照してください。

#### 10.1.3 RV1126/RV1109 {#1013-rv1126rv1109}

**リンク関係、isp0-&gt;ispp0 および isp1-&gt;ispp1 は固定構成 RV1126.dtsi**

rv1109/rv1126 isp/ispp、帯域幅が許せば4チャンネルまで多重化できます、rkisp_vir0~rkisp_vir4/rkispp_vir0~rkispp_vir4を自分でrv1126.dtsiに付けることができます。

**isp への Mipi または isp への cif はオプションです。**

rv1109/rv1126は2つの生理学的なインターフェイスを支えます、各生理学はmipi/lvdsとして再使用することができ、そして4レーンrv1109/rv1126サポート1のdvpインターフェイスを支え、BT601/BT656/BT1120 ISPを支えます: mipiかdvpの入力を支えて下さい、mipi/dvpは現時点で働くことができません。Vvpvpは、vpvpdpを同時に支えます。vpvpvpは3vpvpを、同じように、vpvpvpvpを支えます:vpvpvpvpvpvpvpvpvpvpdvpを同時に支えます。

##### 10.1.3.1 ISP 処理へのダブルカメラ {#10131-double-camera-into-isp-processing}

センソール0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 センサー1(mipi)-&gt;csi_dphy1-&gt;isp1-&gt;ispp1**

例参照arch/arm/boot/dts/RV1109-evb-ddr3-v12-facial-gate.dts gc2053-&gt;csi_dphy0-&gt;csi2-&gt;cif-&gt;isp1-&gt;ispp1 ov2718-&gt;csi_dphy1-&gt;isp0-&gt;ispp0 次の構成は異なった決断のために非常に重要です

```dts
&rkispp {
     status = "okay";
     /* the max input w h and fps of mulit sensor */
     max-input = <2688 1520 30>;//Take the maximum width and height and frame rate of different sensors
};
```

##### 10.1.3.2 3 台のカメラによる ISP 処理 {#10132-three-camera-into-isp-processing}

sensor0（mipi）-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0センサー1（mipi）-&gt;csi_dphy1-&gt;isp1-&gt;ispp1 センサー2（DVP）-&gt;vicap-&gt;isp2-&gt;ispp2

または

センサー0 (mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 センサー1 (lvds)-&gt;csi_dphy1-&gt;vicap lite-&gt;isp1-&gt;ispp1 センサー2 (DVP)-&gt;vicap-&gt;isp2-&gt;ispp2-9870

例： bf2253-0(mipi)-&gt;dphy0-&gt;csi2-&gt;vicap(mipi)-&gt;isp0-&gt;ispp0 bf2253-1(mipi)-&gt;dphy1-&gt;isp1-&gt;ispp1 gc1054(dvp)-&gt;vicap(dvp)-&gt;isp2-&gt;ispp2

```text
  &i2c1 {
      status = "okay";
      clock-frequency = <400000>;
      gc1054: gc1054@21 {
              compatible = "galaxycore,gc1054";
              reg = <0x21>;
              clocks = <&cru CLK_CIF_OUT>;
              clock-names = "xvclk";
              power-domains = <&power RV1126_PD_VI>;
              pwdn-gpios  = <&gpio3 RK_PA5 GPIO_ACTIVE_HIGH>;
              reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
              rockchip,grf = <&grf>;
              pinctrl-names = "default";
              pinctrl-0 = <&cifm0_dvp_ctl>;
              rockchip,camera-module-index = <0>;
              rockchip,camera-module-facing = "back";
              rockchip,camera-module-name = "GC1054_B";
              rockchip,camera-module-lens-name = "GC1054_LEN";
              port {
                      cam_para_out1: endpoint {
                      remote-endpoint = <&cif_para_in>;
                          bus-width = <10>;
                          hsync-active = <1>;
                          vsync-active = <1>;
              };
          };
      };
      bf2253_isp0: bf2253_isp0@6d {
            compatible = "ovti,bf2253_isp0";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            pinctrl-0   = <&mipicsi_clk0>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio1 RK_PD4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <1>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                cam_out1: endpoint {
                      remote-endpoint = <&mipi_in_ucam>;
                      data-lanes = <1>;
                  };
            };
       };
  };
  &i2c3 {
      status = "okay";
      clock-frequency = <400000>;
      pinctrl-names = "default";
      pinctrl-0 = <&i2c3m2_xfer>;
      bf2253_isp1: bf2253_isp1@6d {
            compatible = "ovti,bf2253_isp1";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            //pinctrl-names = "rockchip,camera_sleep";
            pinctrl-0 = <&mipicsi_clk1>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio3 RK_PA4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio2 RK_PA0 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <2>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                 cam_out0: endpoint {
                     remote-endpoint = <&csi_dphy1_input>;
                     data-lanes = <1>;
                 };
            };
       };
  };
  &csi_dphy0 {
      status = "okay";
      ports {
          port@0 {
              mipi_in_ucam: endpoint@1 {
                  remote-endpoint = <&cam_out1>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy0_out: endpoint@0 {
                  remote-endpoint = <&mipi_csi2_input>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &csi_dphy1 {
      status = "okay";
      ports {
          port@0 {
              csi_dphy1_input: endpoint@1 {
                  remote-endpoint = <&cam_out0>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy1_output: endpoint@0 {
                  remote-endpoint = <&isp_in1>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          port@0 {
              mipi_csi2_input: endpoint@1 {
                  remote-endpoint = <&csi_dphy0_out>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              mipi_csi2_output: endpoint@0 {
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          lvds_sditf: endpoint {
              remote-endpoint = <&isp_in0>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_dvp {
          status = "okay";
          //iommus = <&rkcif_mmu>;
          ///delete-property/ memory-region;
          port {
                  /* Parallel bus endpoint */
                  cif_para_in: endpoint {
                          remote-endpoint = <&cam_para_out1>;
                          bus-width = <8>;
                          hsync-active = <1>;
                          vsync-active = <1>;
                  };
          };
  };
  &rkcif_dvp_sditf {
          status = "okay";
          port {
                  /* Parallel bus endpoint */
          dvp_sditf: endpoint {
                          remote-endpoint = <&isp_in2>;
                  };
          };
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in0: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&lvds_sditf>;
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
              isp_in1: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&csi_dphy1_output>;
              };
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in2: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
  &rkispp_vir0 {
      status = "okay";
  };
  &rkispp_vir1 {
      status = "okay";
  };
  &rkispp_vir2 {
          status = "okay";
  };
  &rkcif {
          status = "okay";
  };
  rkisp: rkisp@ffb50000 {
      status = "okay";
  };
  &rkispp {
      status = "okay";
      max-input = <1600 1200 30>;
      memory-region = <&isp_reserved>;
      /* the max input w h and fps of mulit sensor */
  };
   rkcif_mmu: iommu@ffae0800{
      status = "disabled";
  };
   rkisp_mmu: iommu@ffb51a00 {
      status = "disabled";
  };
  &rkispp_mmu {
      status = "disabled";
  };
```

#### 10.1.4 RK3566/RK3568 {#1014-rk3566rk3568}

rk356x isp, 最大 4 チャネルは、帯域幅が許せば多重化することができます, あなたは自分でrkisp_vir0〜rkisp_vir4にrk3568.dtsiを追加することができます.

**isp への Mipi または isp への cif はオプションです。**

rk356xは1 4lane phyインターフェイスをサポートし、この物理は2lane phy rk356xサポート1 dvpインターフェイスに分けることができます。BT601/BT656/BT1120 ISPは、mipiまたはdvp入力をサポートしています: mipi/dvpは2から1を選択し、同じ時間vicapサポートで動作することができません。 mipiとdvpは、現在3kpを同時に使用しているのは、mpiとdvpが同時に動作するようにします。

##### 10.1.4.1 ISP 処理へのダブルカメラ: {#10141-double-camera-into-isp-processing}

E.g:

ov5695-&gt;dphy1-&gt;isp_vir0

ジック5025-&gt;dphy2-&gt;csi2-&gt;vicap-&gt;isp_vir1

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

##### 10.1.4.2 3 台のカメラによる ISP 処理 {#10142-three-camera-into-isp-processing}

例： gc2053(mipi)-&gt;dphy1-&gt;isp0 sc1330(dvp)-&gt;vicap(dvp)-&gt;isp1 ov5695(mipi)-&gt;dphy2-&gt;csi2-&gt;vicap(mipi)-&gt;isp2

```text
  &i2c2 {
      status = "okay";
      pinctrl-0 = <&i2c2m1_xfer>;
      /* split mode: lane0/1 */
      gc2053: gc2053@37 {
          status = "okay";
          compatible = "galaxycore,gc2053";
          reg = <0x37>;
          clocks = <&cru CLK_CAM0_OUT>;
          clock-names = "xvclk";
          /* Set pinctl of xvclk in &pinctl */
          power-domains = <&power RK3568_PD_VI>;
          reset-gpios = <&gpio4 RK_PB1 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PD0 GPIO_ACTIVE_LOW>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          rockchip,camera-module-index = <0>;
          rockchip,camera-module-facing = "front";
          rockchip,camera-module-name = "rgbd";
          rockchip,camera-module-lens-name = "Optics";
          port {
              gc2053_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &i2c3 {
      status = "okay";
      pinctrl-0 = <&i2c3m0_xfer>;
      sc1330: sc1330@32 {
          status = "okay";
          compatible = "smartsens,sc1330";
          reg = <0x32>;
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          power-domains = <&power RK3568_PD_VI>;
          pinctrl-names = "default";
          /* conflict with gmac1m1_rgmii_pins & cif_clk*/
          pinctrl-0 = <&cif_clk &cif_dvp_clk &cif_dvp_bus10>;
          /*avdd-supply = <&vcc2v8_dvp>;*/
          /*dovdd-supply = <&vcc1v8_dvp>;*/
          /*dvdd-supply = <&vcc1v8_dvp>;*/
          reset-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PC7 GPIO_ACTIVE_LOW>;
          rockchip,camera-module-index = <2>;
          rockchip,camera-module-facing = "back";
          rockchip,camera-module-name = "default";
          rockchip,camera-module-lens-name = "default";
          port {
              sc1330_out: endpoint {
                  remote-endpoint = <&dvp_in_bcam>;
              };
          };
      };
  };
  &i2c4 {
      status = "okay";
      pinctrl-0 = <&i2c4m0_xfer>;
      clock-frequency = <1000000>;
      /* split mode: lane:2/3 */
      ov5695: ov5695@36 {
                  status = "okay";
                  compatible = "ovti,ov5695";
                  reg = <0x36>;
                  clocks = <&cru CLK_CAM0_OUT>;
                  clock-names = "xvclk";
                  power-domains = <&power RK3568_PD_VI>;
                  pinctrl-names = "default";
                  pinctrl-0 = <&cif_clk>;
                  reset-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_HIGH>;
                  pwdn-gpios = <&gpio4 RK_PC6 GPIO_ACTIVE_HIGH>;
                  rockchip,camera-module-index = <1>;
                  rockchip,camera-module-facing = "front";
                  rockchip,camera-module-name = "TongJu";
                  rockchip,camera-module-lens-name = "CHT842-MD";
                  port {
                          ov5695_out: endpoint {
                                  remote-endpoint = <&dphy2_in>;
                                  data-lanes = <1 2>;
                          };
                  };
      };
  };
  &csi2_dphy_hw {
      status = "okay";
  };
  &csi2_dphy1 {
      status = "okay";
      /*
       * dphy1 only used for split mode,
       * can be used  concurrently  with dphy2
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc2053_out>;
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
                  remote-endpoint = <&ov5695_out>;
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
  &rkcif {
      status = "okay";
  };
  &rkcif_mmu {
      status = "okay";
  };
  &rkcif_mipi_lvds {
      status = "okay";
      /* csi2 link to rkcif, using rkcif to capture stream */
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
              remote-endpoint = <&isp2_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          dvp_in_bcam: endpoint {
              remote-endpoint = <&sc1330_out>;
              bus-width = <10>;
              vsync-active = <0>;
              hsync-active = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      /* parallel endpoint */
      port {
          dvp_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              bus-width = <10>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <1920 1080 30>;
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
              remote-endpoint = <&dphy1_out>;
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp1_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&dvp_sditf>;
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp2_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&mipi_lvds_sditf>;
          };
      };
  };
```

### 10.2 CIS ドライバーの説明 {#102-cis-driver-description}

カメラ センサーは I2C を使用してホストと通信します。センサー ドライバーは現在、I2C デバイス ドライバーに従って実装されています。センサー ドライバーは、v4l2 subdev メソッドを使用してホスト ドライバーと対話します。

#### 10.2.1 データ型の簡単な説明 {#1021-brief-description-of-data-type}

##### 10.2.1.1 struct i2c_driver を指示します {#10211-struct-i2c_driver}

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

<!-- Source: English PDF p113, table unit 594 -->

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

##### 10.2.1.2 は v4l2_subdev_ops を指示します {#10212-struct-v4l2_subdev_ops}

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

<!-- Source: English PDF p114, table unit 604 -->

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

##### 10.2.1.3 struct v4l2_subdev_core_ops を指示します {#10213-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p115, table unit 613 -->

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

現在、モジュール情報の問い合わせとOTP情報の問い合わせ設定を実現するために、以下のプライベートioctlを使用しています。

<!-- Source: English PDF p116, table unit 617 -->

| プライベート ioctl | 説明 |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | モジュール情報を入手し、rkmodule_infを指示するを参照してください。 |
| RKMODULE_AWB_CFG | AWB のスイッチセンサーの補償機能; モジュールが金色の AWB 値を燃やさないと、ここで設定できます。詳細は struct rkmodule awb_cfg を参照してください。 |
| RKMODULE_LSC_CFG | LSC のスイッチ センサーの補償機能; struct rkmodule_lsc_cfg を参照して下さい; |
| PREISP_CMD_SET_HDRAE_EXP | HDR の露出の設定の詳しい参照は preisp_hdrae_exp_s を指示します |
| RKMODULE_SET_HDR_CFG | HDRモードをセットして、ノーマルモードとHDRモードを切り替えます。 設定情報の正常およびHDR 2グループに適応させるドライブが必要な場合は、詳細はrkmodule_hdr_cfgを指示してください |
| RKMODULE_GET_HDR_CFG | 現在のHDRモードを取得するには、詳細はrkmodule_hdr_cfgの指示を参照してください。 |
| RKMODULE_SET_CONVERSION_GAIN | imx347、os04a10などの変換ゲイン機能付きセンサーなど、リニアモードの変換ゲインを設定します。センサーが変換ゲインをサポートしていない場合、実装されない可能性があります。 |

##### 10.2.1.4 struct v4l2_subdev_video_ops {#10214-struct-v4l2_subdev_video_ops}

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

<!-- Source: English PDF p117, table unit 624 -->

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

##### 10.2.1.5 struct v4l2_subdev_pad_ops {#10215-struct-v4l2_subdev_pad_ops}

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

<!-- Source: English PDF p118, table unit 633 -->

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

##### 10.2.1.6 は v4l2_ctrl_ops を指示します {#10216-struct-v4l2_ctrl_ops}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p118, table unit 642 -->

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

##### 10.2.1.7 struct xxxx_mode {#10217-struct-xxxx_mode}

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

<!-- Source: English PDF p119, table unit 653 -->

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

##### 10.2.1.8 v4l2_mbus_framefmt を指示して下さい {#10218-struct-v4l2_mbus_framefmt}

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

<!-- Source: English PDF p121, table unit 663 -->

| メンバー名 | 説明 |
| --- | --- |
| 幅 | フレーム幅 |
| 高さ | フレーム高さ |
| コード | MEDIA_BUS_FMTテーブルへの参照 |
| フィールド | V4L2_FIELD_NONE:フレーム出力モードV4L2_FIELD_INTERLACED:フィールド出力モード |

【例】

##### 10.2.1.9 struct rkmodule_base_inf を指示します {#10219-struct-rkmodule_base_inf}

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

<!-- Source: English PDF p121, table unit 671 -->

| メンバー名 | 説明 |
| --- | --- |
| センサー | センサー名、センサードライバーから取得 |
| モジュール | モジュール名、DTS 設定から取得、モジュール データの対象 |
| レンズ | レンズ名、DTS 設定から取得、モジュール データに応じて |

【例】

##### 10.2.1.10 は rkmodule_fac_inf を指示します {#102110-struct-rkmodule_fac_inf}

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

<!-- Source: English PDF p122, table unit 679 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうか |
| モジュール | モジュール名、OTP から番号を取得、番号からモジュール名を取得 |
| レンズ | レンズ名、OTPから番号を取得、番号からレンズ名を取得 |
| 年 | 製造年（2012 年の場合は 12 など） |
| 月 | 生産月 |
| 日 | 製造日 |

【例】

##### 10.2.1.11 は rkmodule_awb_inf を指示します {#102111-struct-rkmodule_awb_inf}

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

<!-- Source: English PDF p123, table unit 687 -->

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

##### 10.2.1.12 は rkmodule_lsc_inf を指示します {#102112-struct-rkmodule_lsc_inf}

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

<!-- Source: English PDF p124, table unit 695 -->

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

##### 10.2.1.13 は rkmodule_af_inf を指示します {#102113-struct-rkmodule_af_inf}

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

<!-- Source: English PDF p124, table unit 703 -->

| メンバー名 | 説明 |
| --- | --- |
| 旗 | グループ情報が有効かどうか |
| vcm_start | vcm 開始電流 |
| vcm_end | vcm 終了電流 |
| vcm_dir | vcm決定方向 |

【例】

##### 10.2.1.14 は rkmodule_inf を指示します {#102114-struct-rkmodule_inf}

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

<!-- Source: English PDF p125, table unit 711 -->

| メンバー名 | 説明 |
| --- | --- |
| ベース | モジュールの基本情報 |
| ファック | モジュール OTP ファクトリー情報 |
| あーあ | モジュールOTP awb測定情報 |
| LSC | モジュール OTP lsc 測定情報 |
| AF | モジュール OTP af 測定情報 |

【例】

##### 10.2.1.15 は rkmodule_awb_cfg を指示します {#102115-struct-rkmodule_awb_cfg}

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

<!-- Source: English PDF p126, table unit 719 -->

| メンバー名 | 説明 |
| --- | --- |
| 有効にする | awb 補正が有効かどうかを識別します |
| golden_r_value | 代表的なモジュールのAWB R測定情報 |
| golden_b_value | 代表的なモジュールのAWB B測定情報 |
| golden_gr_value | 代表的なモジュールのAWB GR測定情報 |
| golden_gb_value | 代表的なモジュールのAWB GB測定情報 |

【例】

##### 10.2.1.16 は rkmodule_lsc_cfg を指示します {#102116-struct-rkmodule_lsc_cfg}

【説明】

モジュール OTP lsc 構成情報

【定義】

```text
  struct rkmodule_lsc_cfg {
      __u32 enable;
  } __attribute__ ((packed));
```

【主要メンバー】

<!-- Source: English PDF p126, table unit 727 -->

| メンバー名 | 説明 |
| --- | --- |
| 有効にする | lsc 補正が有効かどうかを識別します |

【例】

##### 10.2.1.17 は rkmodule_hdr_cfg を指示します {#102117-struct-rkmodule_hdr_cfg}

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

<!-- Source: English PDF p127, table unit 736 -->

| メンバー名 | 説明 |
| --- | --- |
| hdr_mode | NO_HDR=0 //normalモード HDR_X2=5 //hdr 2フレームモード HDR_X3=6 //HDR 3フレームモード |
| rkmodule_hdr_esp を指示して下さい | HDR特別モード |
| 列の hdr_esp_mode | HDR_NORMAL_VC=0 //ノーマル仮想チャンネルモード HDR_LINE_CNT=1 //ラインカウンターモード (AR0239) HDR_ID_CODE=2 //識別コードモード(IMX327) |

【例】

##### 10.2.1.18 は preisp_hdrae_exp_s を指示します {#102118-struct-preisp_hdrae_exp_s}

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

<!-- Source: English PDF p128, table unit 744 -->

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

#### 10.2.2 APIの簡単な説明 {#1022-api-brief-description}

##### 10.2.2.1 xxxx_set_fmt {#10221-xxxx_set_fmt}

【説明】

センサーの出力フォーマットを設定します。

[文法]

```text
  static int xxxx_set_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[パラメータ]

<!-- Source: English PDF p128, table unit 756 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *fmt | パッドレベルのメディアバスフォーマット構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p129, table unit 758 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.2 xxxx_get_fmt {#10222-xxxx_get_fmt}

【説明】

センサーの出力フォーマットを取得します。

[文法]

```text
  static int xxxx_get_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[パラメータ]

<!-- Source: English PDF p129, table unit 765 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *fmt | パッドレベルのメディアバスフォーマット構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p129, table unit 767 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

MEDIA_BUS_FMTテーブルへの参照

##### 10.2.2.3 xxxx_enum_mbus_code {#10223-xxxx_enum_mbus_code}

【説明】

センサー出力バス形式を列挙します。

[文法]

```text
  static int xxxx_enum_mbus_code(struct v4l2_subdev *sd,
                                 struct v4l2_subdev_pad_config *cfg,
                                 struct v4l2_subdev_mbus_code_enum *code)
```

[パラメータ]

<!-- Source: English PDF p130, table unit 775 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *コード | メディア バス フォーマットの列挙構造体ポインタ | 出力 |

[戻り値]

<!-- Source: English PDF p130, table unit 777 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

さまざまな画像タイプに対応するフォーマットをまとめた次の表は、MEDIA_BUS_FMT 表 を参照

##### 10.2.2.4 xxxx_enum_frame_sizes {#10224-xxxx_enum_frame_sizes}

【説明】

センサーの出力サイズを列挙します。

[文法]

```text
  static int xxxx_enum_frame_sizes(struct v4l2_subdev *sd,
                              struct v4l2_subdev_pad_config *cfg,
                              struct v4l2_subdev_frame_size_enum *fse)
```

[パラメータ]

<!-- Source: English PDF p130, table unit 785 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *cfg | subdev パッド情報構造体ポインタ | 入力 |
| *fse | メディアバスフレームサイズ構造体ポインタ | 出力 |

[戻り値]

<!-- Source: English PDF p130, table unit 787 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.5 xxxx_g_frame_interval {#10225-xxxx_g_frame_interval}

【説明】

センサー出力のfpsを取得します。

[文法]

```text
  static int xxxx_g_frame_interval(struct v4l2_subdev *sd,
                                   struct v4l2_subdev_frame_interval *fi)
```

[パラメータ]

<!-- Source: English PDF p131, table unit 794 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| *フィ | パッドレベルのフレームレート構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p131, table unit 796 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.6 xxxx_s_stream {#10226-xxxx_s_stream}

【説明】

ストリームの入出力を設定します。

[文法]

```text
  static int xxxx_s_stream(struct v4l2_subdev *sd, int on)
```

[パラメータ]

<!-- Source: English PDF p131, table unit 803 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| に | 1: ストリーム出力を開始します。 0：ストリーム出力を停止 | 入力 |

[戻り値]

<!-- Source: English PDF p131, table unit 805 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.7 xxxx_runtime_resume {#10227-xxxx_runtime_resume}

【説明】

センサーの電源がオンになったときのコールバック関数。

[文法]

```text
  static int xxxx_runtime_resume(struct device *dev)
```

[パラメータ]

<!-- Source: English PDF p132, table unit 812 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *開発 | デバイス構造ポインタ | 入力 |

[戻り値]

<!-- Source: English PDF p132, table unit 814 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.8 xxxx_runtime_suspend {#10228-xxxx_runtime_suspend}

【説明】

センサーの電源がオフになったときのコールバック関数。

[文法]

```text
  static int xxxx_runtime_suspend(struct device *dev)
```

[パラメータ]

<!-- Source: English PDF p132, table unit 821 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *開発 | デバイス構造ポインタ | 入力 |

[戻り値]

<!-- Source: English PDF p132, table unit 823 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.9 xxxx_set_ctrl {#10229-xxxx_set_ctrl}

【説明】

各コントロールの値を設定します。

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p133, table unit 830 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2_ctrlの構造のポインター | 入力 |

[戻り値]

<!-- Source: English PDF p133, table unit 832 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.10 xxx_enum_frame_interval {#102210-xxx_enum_frame_interval}

【説明】

センサーがサポートするフレーム間隔パラメーターを列挙します。

[文法]

```text
  static int xxxx_enum_frame_interval(struct v4l2_subdev *sd,
                      struct v4l2_subdev_pad_config *cfg,
                      struct v4l2_subdev_frame_interval_enum *fie)
```

[パラメータ]

<!-- Source: English PDF p133, table unit 839 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | サブデバイスインスタンス | 入力 |
| *cfg | パッド設定パラメータ | 入力 |
| *フィー | フレーム間隔パラメータ | 出力 |

[戻り値]

<!-- Source: English PDF p133, table unit 841 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.11 xxxx_g_mbus_config {#102211-xxxx_g_mbus_config}

【説明】

サポートされているバス構成を取得します。たとえば、MIPI を使用する場合、センサーが複数の MIPI 送信モードをサポートしている場合、センサーが現在使用している MIPI モードに従ってパラメータをアップロードできます。

[文法]

```text
  static int xxxx_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
```

[パラメータ]

<!-- Source: English PDF p134, table unit 848 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *構成 | バス構成パラメータ | 出力 |

[戻り値]

<!-- Source: English PDF p134, table unit 850 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 10.2.2.12 xxxx_get_selection {#102212-xxxx_get_selection}

【説明】

トリミングパラメータを設定します。 ISP 入力の幅には 16 の位置合わせが必要で、高さには 8 の位置合わせが必要です。センサー出力解像度がアライメントを満たしていない場合、またはセンサー出力解像度が標準解像度ではない場合、この機能を実装して入力 ISP 解像度をクロップすることができます。

[文法]

```text
  static int xxxx_get_selection(struct v4l2_subdev *sd,
  struct v4l2_subdev_pad_config *cfg,
  struct v4l2_subdev_selection *sel)
```

[パラメータ]

<!-- Source: English PDF p134, table unit 857 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | サブデバイスインスタンス | 入力 |
| *cfg | パッド設定パラメータ | 入力 |
| *セル | 切断パラメータ | 出力 |

[戻り値]

<!-- Source: English PDF p135, table unit 859 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### 10.2.3 ドライブの移行手順 {#1023-drive-migration-steps}

・・・ 標準の I2C サブデバイスドライバ部分を実装します。**

1.1 i2c_driver命令に従って次のメンバーを実装する:

構造体 driver.name

構造体 driver.pm

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明: 1)。 CIS 機器リソースの取得は、主に DTS ファイルで定義されたリソースを分析することです。「CIS デバイス登録 (DTS)」を参照してください。

1.1) RK の私的リソース定義は、命名方法は次のとおりです。ロックチップ、カメラモジュールxxx、リソースのこの部分は、ドライバーが IQ 効果パラメータの一致を決定するためにユーザー モードの camera_engine にアップロードされます。

1.2) CIS 機器リソース定義、RK 関連のリファレンス ドライバーには通常、次の項目が含まれます。

<!-- Source: English PDF p135, table unit 871 -->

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

<!-- Source: English PDF p136, table unit 883 -->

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

<!-- Source: English PDF p137, table unit 885 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_stream | データストリームを切り替える機能です。 mipi clk が連続モードの場合、データ ストリームはこのコールバック関数で開かれている必要があります。データストリームが事前にオープンされている場合、MIPI LP ステータスは認識されません。 |
| .g_frame_interval | フレーム間隔パラメータ(フレームレート)の取得 |
| .g_mbus_config | バス構成を取得します。 MIPI インターフェイスの場合、センサー ドライバーが異なるレーン構成をサポートしている場合、または HDR をサポートしている場合、このインターフェイスは現在のセンサー動作モードで MIPI 構成を返します。 |

2.3 コールバック関数の実現について説明するために、主に次のコールバック関数を実現するために、v4l2_subdev_pad_ops を指示する参照:

<!-- Source: English PDF p137, table unit 887 -->

| メンバー名 | 説明 |
| --- | --- |
| .enum_mbus_code | 現在の CIS ドライバーでサポートされているデータ形式を列挙します。 |
| .enum_frame_size | 現在の CIS ドライバーでサポートされている解像度を列挙します。 |
| .get_fmt | RKISP ドライバーは、このコールバックを通じて CIS によって出力されたデータ形式を取得します。これは実現する必要があります。 Bayer raw センサー、SOC yuv センサー、および BW raw センサーによって出力されるデータ タイプの定義については、フィールド出力モードのサポートについては MEDIA_BUS_FMT テーブルを参照してください。struct v4l2_mbus_framefmt の定義を参照してください。 |
| .set_fmt | 実現する必要があるCISドライバーの出力データ形式と解像度を設定します。 |
| .enum_frame_interval | センサーがサポートするフレーム間隔 (解像度を含む) を列挙します。 |
| .get_selection | トリミングパラメータを設定します。ISP 入力の幅には 16 の位置合わせが必要で、高さには 8 の位置合わせが必要です。 |

2.4 struct v4l2_ctrl_opsの実装の説明を参照し、主に次のコールバックを実行します。

<!-- Source: English PDF p137, table unit 889 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | RKISP ドライバーと camera_engine は、異なるコマンドを設定することで CIS の露出制御を実現します。 |

各コントロール ID を実装するには、CIS ドライバー V4L2 コントロールのリストを参照してください。次の ID は情報取得カテゴリに属し、実装のこの部分は標準の整数メニュー コントロールに従って実装されます。

<!-- Source: English PDF p138, table unit 891 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_LINK_FREQ | 標準定義のinCISドライバV4L2コントロールリストを参照してください。現在、RKISPドライバは、このコマンドに応じてMIPIバス周波数を取得します。 |
| V4L2_CID_PIXEL_RATE | MIPI バスのため: pixel_rate = link_freq * 2 * nr_of_lanes/bits_per_sample |
| V4L2_CID_HBLANK | 標準定義の inCIS ドライバー V4L2 制御リストを参照してください。 |
| V4L2_CID_VBLANK | CIS ドライバー V4L2 コントロール リストの標準定義を参照してください。 |

RK camera_engineは、上記のコマンドで露出を計算するために必要な情報を取得し、その公式は次のようになります。

| 計算式 |
| --- |
| `line_time = HTS / PIXEL_RATE;` |
| `PIXEL_RATE = HTS * VTS * FPS` |
| `HTS = sensor_width_out + HBLANK;` |
| `VTS = sensor_height_out + VBLANK;` |

それらの中、次のIDは制御カテゴリに属し、RK camera_engineは、このタイプのコマンドでCISを制御します

<!-- Source: English PDF p138, table unit 899 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_VBLANK | VBLANK を調整し、フレーム レートと最大露光時間を調整します。 |
| V4L2_CID_EXPOSURE | 露光時間を設定します。単位は露光ライン数です。 |
| V4L2_CID_ANALOGUE_GAIN | 露出ゲインを設定します。実際の合計ゲイン = アナログ ゲイン * デジタル ゲイン。単位：ゲインレジスタ値 |

3 円 CIS ドライバーは、ハードウェアのデータインタフェース情報の定義を含まない。 CISデバイスとAP間のインターフェース接続関係は、DTSデバイスノードのポートによって反映されます。 ポート情報に関するCISデバイス登録(DTS)の記述を参照してください。 4. . CIS リファレンスドライバーリスト

## 11.11.11 VCMドライブ {#11-vcm-drive}

### 11.1 VCM デバイス登録 (DTS) {#111-vcm-device-registration-dts}

**RK VCM ドライバーのプライベート パラメーターの説明:**

<!-- Source: English PDF p139, table unit 904 -->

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

### 11.2 VCM ドライバーの説明 {#112-vcm-driver-description}

#### 11.2.1 データ型の簡単な説明 {#1121-brief-description-of-data-type}

##### 11.2.1.1 struct i2c_driver {#11211-struct-i2c_driver}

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

<!-- Source: English PDF p140, table unit 914 -->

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

##### 11.2.1.2 は v4l2_subdev_core_ops を指示します {#11212-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p141, table unit 923 -->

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

##### 11.2.1.3 は v4l2_ctrl_ops を指示します {#11213-struct-v4l2_ctrl_ops}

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

<!-- Source: English PDF p142, table unit 934 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | このコントロールの新しい値を取得します。通常、継続的に変化する現在の信号強度を返すコントロールなど、揮発性 (通常は読み取り専用) コントロールにのみ関連します。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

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

#### 11.2.2 APIの簡単な説明 {#1122-api-brief-description}

##### 11.2.2.1 xxxx_get_ctrl {#11221-xxxx_get_ctrl}

【説明】

モーターの移動位置を取得します。

[文法]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p142, table unit 946 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p143, table unit 948 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 11.2.2.2 xxxx_set_ctrl {#11222-xxxx_set_ctrl}

【説明】

モーターの移動位置を設定します。

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p143, table unit 955 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p143, table unit 957 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
11.2.2.3   xxxx_ioctl xxxx_compat_ioctl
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

<!-- Source: English PDF p144, table unit 965 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p144, table unit 967 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### 11.2.3 ドライブの移行手順 {#1123-drive-migration-steps}

・・・ 標準のi2cサブデバイスドライバパートを実装します。**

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

**2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。**

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数の実装を説明するために、主に次のコールバック関数を実行するために、v4l2_subdev_core_opsを参照してください。

```text
.ioctl.compat_ioctl32
```

このコールバックは主に、以下を含む RK プライベート制御コマンドを実装します。

<!-- Source: English PDF p145, table unit 991 -->

| メンバー名 | 説明 |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | camera_engineはレンズの動きに必要な時間を得るためにこのコマンドを使用し、レンズが止まる時とCISフレームの露出期間がこのコマンドに基づいてレンズの移動時間と重複するかどうかを判断します。レンズの移動時間とレンズの移動距離、VCMドライバ ic 現在の出力モードは関連しています。 |

2.2 コールバック関数を実装する v4l2_ctrl_ops の説明を参照します。これは、主に次のコールバック関数を実行します。

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl と .s_ctrl は、標準 v4l2 制御で次のコマンドを実行します。

<!-- Source: English PDF p145, table unit 995 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | camera_engineは、このコマンドを使用してレンズの絶対位置を設定および取得します。 RK AFアルゴリズムでは、レンズの可動ストローク全体の位置パラメータは[0,64]として定義されます。 |

## 日 時 FlashLight ドライバー {#12-flashlight-driver}

### 12.1 FLASHLight デバイス登録 (DTS) {#121-flashlight-device-registration-dts}

**SGM378 DTS 参照:**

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

**GPIO、PWM 制御 dts リファレンス:**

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

**注:**

1\。ソフトウェアは補助光の種類に応じて処理フローを区別する必要があります。赤外線補助光の場合、ハードウェア タイプを識別するために dts 補助光ノード ラベルに ir という単語が含まれている必要があり、LED 補助光の ir フィールドは削除できます。

2\。このシングルピン制御のハードウェア回路には 2 つの状況があり、1 つは明るさを固定する場合と、GPIO 制御を直接使用する場合です。もう 1 つは、pwm を使用して制御可能な輝度で、デューティ サイクル、dts pwms または Enable-gpio を調整して輝度を設定し、2 つの構成のいずれかを選択します。

### 12.2 FLASHLightドライバーの説明 {#122-flashlight-driver-description}

#### 12.2.1 データ型の簡単な説明 {#1221-brief-description-of-data-type}

##### 12.2.1.1 は i2c_driver を指示します {#12211-struct-i2c_driver}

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

<!-- Source: English PDF p147, table unit 1016 -->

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

##### 12.2.1.2 は v4l2_subdev_core_ops を指示します {#12212-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p148, table unit 1026 -->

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

##### 12.2.1.3 は v4l2_ctrl_ops を指示します {#12213-struct-v4l2_ctrl_ops}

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

<!-- Source: English PDF p149, table unit 1037 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | このコントロールの新しい値を取得します。通常、継続的に変化する現在の信号強度を返すコントロールなど、揮発性 (通常は読み取り専用) コントロールにのみ関連します。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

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

#### 12.2.2 APIの簡単な説明 {#1222-api-brief-description}

##### 12.2.2.1 xxxx_set_ctrl {#12221-xxxx_set_ctrl}

【説明】

フラッシュモード、電流、フラッシュタイムアウト時間を設定します。

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p150, table unit 1047 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p150, table unit 1049 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 12.2.2.2 xxxx_get_ctrl {#12222-xxxx_get_ctrl}

【説明】

Get the flash fault status.

[文法]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p150, table unit 1056 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p150, table unit 1058 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
12.2.2.3   xxxx_ioctl xxxx_compat_ioctl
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

<!-- Source: English PDF p151, table unit 1066 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p151, table unit 1068 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### 12.2.3 ドライブの移行手順 {#1223-drive-migration-steps}

通常のgpioが直接ledsを制御するためには、kernel/drivers/leds/leds-rgb13h.cおよびkernel/Documentation/devicetree/bindings/leds/leds-rgb13h.txtを参照してください

懐中電灯ドライバーICは以下のように移植できます。

・・・ 標準のi2cサブデバイスドライバパートを実装します。**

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

**2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。**

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 コールバック関数の実装を説明するために、主に次のコールバック関数を実行するために、v4l2_subdev_core_opsを参照してください。

```text
.ioctl.compat_ioctl32
```

このコールバックは主に、以下を含む RK プライベート制御コマンドを実装します。

<!-- Source: English PDF p152, table unit 1095 -->

| メンバー名 | 説明 |
| --- | --- |
| RK_VIDIOC_FLASH_TIMEINFO | camera_engineは、LEDが点灯する時間を取得するため、このコマンドを使用して、CISフレームの露出時間がフラッシュが点灯した後にかどうかを判断します。 |

2.2 コールバック関数を実装する v4l2_ctrl_ops の説明を参照します。これは、主に次のコールバック関数を実行します。

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl と .s_ctrl は、標準 v4l2 制御で次のコマンドを実行します。

<!-- Source: English PDF p153, table unit 1099 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_FLASH_FAULT | フラッシュ障害情報の取得 |
| V4L2_CID_FLASH_LED_MODE | LEDモードV4L2_FLASH_LED_MODE_NONE V4L2_FLASH_LED_MODE_TORCH V4L2_FLASH_LED_MODE_FLASHを置きます |
| V4L2_CID_FLASH_STROBE | 懐中電灯のオンを制御する |
| V4L2_CID_FLASH_STROBE_STOP | 制御発光禁止 |
| V4L2_CID_FLASH_TIMEOUT | フラッシュモードの最大連続発光時間を設定します。 |
| V4L2_CID_FLASH_INTENSITY | フラッシュモードの電流を設定する |
| V4L2_CID_FLASH_TORCH_INTENSITY | トーチモード電流を設定する |

## 日 時 フォクスズーム P-IRIS ドライバー {#13-focus-zoom-p-iris-driver}

ここでいう駆動とは、ステッピングモーターにより制御されるオートフォーカス（FOCUS）、ズーム（ZOOM）、オートアイリス（P-IRIS）のことを指します。同じステッピング モーター制御方法とハードウェア設計要素により、3 つの機能ドライブが 1 つのドライブに統合されています。 SPI 制御チップなど、使用されるドライバー チップに応じて、ドライバーを SPI フレーム サブデバイスにパッケージ化できます。この章では、MP6507 および MS41908 ドライバー チップ周辺でドライバーが実装する必要があるデータ構造、フレームワーク、および注意事項について説明します。

### 13.1 MP6507デバイス登録(DTS) {#131-mp6507-device-registrationdts}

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

**RK プライベート定義の説明:**

<!-- Source: English PDF p156, table unit 1107 -->

| メンバー名 | 説明 |
| --- | --- |
| ロックチップ、カメラモジュールインデックス | カメラのシリアル番号、フィールド一致カメラ |
| ロックチップ、カメラモジュール向き | カメラの向き、フィールドマッチングカメラ |
| iris_en-gpiosの | IRIS が GPIO を有効にする |
| focus_en-gpiosの | フォーカス有効 GPIO |
| zoom_en-gpiosの | ズーム有効 GPIO |
| ロックチップ、アイリス - ステップマックス | P-IRIS ステッピング モーターは最大ステップ数を移動します |
| ロックチップ、フォーカス-ステップ-マックス | フォーカスステッピングモーターが移動できる最大ステップ数 |
| ズームステップ最大値 | ズームステッピングモーターが移動できる最大ステップ数 |
| アイリス起動速度 | IRISで使用するステッピングモーターの起動速度 |
| フォーカス-起動-速度 | フォーカスで使用されるステッピングモーターの開始速度 |
| フォーカス最大速度 | フォーカスで使用されるステッピングモーターの最大動作速度 |
| ズーム起動速度 | ズームで使用するステッピングモーターの起動速度 |
| ズーム最大速度 | ズームで使用するステッピングモーターの最高動作速度 |
| フォーカス-ファーストスピード-ステップ | フォーカスを開始する速度のステップ数と、その後の加速間隔でステップ数が比例して増加するため、各速度段階の実行時間ができるだけ同じになります。 |
| ズーム-初速-ステップ | ズームの開始速度で段数が増加し、その後の加速間隔で段数が比例して増加し、各速度ステージの実行時間がほぼ同じに近いため |
| フォーカス高速化テーブル | フォーカス加速度カーブはテーブルルックアップ方式を採用し、パラメータを調整して加速度カーブを生成し、生成される台形加速度カーブまたはS字型加速度カーブデータテーブルを構成します。単一のデータを設定または設定しない場合は、 を押すだけです。 開始速度は一定の速度で実行されます。加速曲線の最小値はモーターの最大開始速度を超えず、最大値はステッピング モーターの最大動作速度を超えません。 |

<!-- Source: English PDF p157, table unit 1108 -->

| メンバー名 | 説明 |
| --- | --- |
| フォーカス速度ダウンテーブル | フォーカス減速曲線、減速曲線の最大値は加速曲線の最大値より小さくなければなりません。加速曲線が無効な場合、減速曲線も無効になり、プロセス全体が開始速度で一定速度で実行されます。減速カーブが設定されていない場合、減速カーブは減速されます。カーブは加速カーブから対称的に取得されます。 |
| ズーム高速化テーブル | ズーム加速度曲線はテーブルルックアップ方式を採用し、パラメータを調整して加速度曲線を生成し、生成された台形加速度曲線またはS字型加速度曲線データテーブルを構成します。単一のデータを設定しない場合、または設定しない場合は、直接押してください。 開始速度は一定の速度で実行されます。加速曲線の最小値はモーターの最大開始速度を超えず、最大値はステッピング モーターの最大動作速度を超えません。 |
| ズーム速度ダウンテーブル | ズーム減速曲線の場合、減速曲線の最大値は加速曲線の最大値より小さくなければなりません。加速曲線が無効な場合、減速曲線も無効になり、プロセス全体が開始速度で一定速度で実行されます。減速カーブが設定されていない場合、減速カーブは減速されます。カーブは加速カーブから対称的に取得されます。 |

#### 13.1.1 データ型の簡単な説明 {#1311-brief-description-of-data-type}

##### 13.1.1.1 struct platform_driver {#13111-struct-platform_driver}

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

<!-- Source: English PDF p158, table unit 1116 -->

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

##### 13.1.1.2 は v4l2_subdev_core_ops を指示します {#13112-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p159, table unit 1125 -->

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

##### 13.1.1.3 は v4l2_ctrl_ops を指示します {#13113-struct-v4l2_ctrl_ops}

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

<!-- Source: English PDF p159, table unit 1134 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | このコントロールの新しい値を取得します。通常、継続的に変化する現在の信号強度を返すコントロールなど、揮発性 (通常は読み取り専用) コントロールにのみ関連します。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

【例】

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### 13.1.2 APIの簡単な説明 {#1312-api-brief-description}

##### 13.1.2.1 xxxx_set_ctrl {#13121-xxxx_set_ctrl}

【説明】

焦点、ズームレンズ、Pの開きの位置を置くために標準的なv4l2_controlを呼ぶ。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p160, table unit 1142 -->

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

<!-- Source: English PDF p160, table unit 1146 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p160, table unit 1148 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

##### 13.1.2.2 xxxx_get_ctrl {#13122-xxxx_get_ctrl}

【説明】

焦点、ズームレンズおよびPの開きの現在の位置を得るために標準的なv4l2_controlを呼ぶ。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p161, table unit 1153 -->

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

<!-- Source: English PDF p161, table unit 1157 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 出力 |

[戻り値]

<!-- Source: English PDF p161, table unit 1159 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
13.1.2.3   xxxx_ioctl xxxx_compat_ioctl
```

【説明】

カスタム ioctl の実現機能には、主にフォーカス、ズーム、P 絞りの取得時刻情報（移動開始と終了のタイムスタンプ）が含まれます。使用するレンズには位置決め装置が無いため、必要に応じてレンズモーターの位置を再設定する必要があります。

**実装されたカスタマイズ:**

<!-- Source: English PDF p162, table unit 1164 -->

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

<!-- Source: English PDF p162, table unit 1168 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p162, table unit 1170 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### 13.1.3 ドライブの移行手順 {#1313-drive-migration-steps}

SPI 制御ドライバーチップでは、デバイスドライバの移植に SPI フレームワークを使用できます。 RKリファレンスドライバーは、MP6507 を使用しており、直接 pwm を使用して制御波形を出力し、電力増幅に MP6507 を使用するので、プラットフォームフレームワークは直接移植されます。 ドライバーの参照: /kernel/drivers/media/i2c/mp6507.c

移行手順は次のとおりです。

・・・ 標準プラットフォームのサブデバイスドライバの部分を実装します。**

1.1 struct platform_driverの説明によると、次の部品は主に実現します。

構造体 driver.name

ドライバーを指示して下さい。 of_match_table

プローブ機能

削除機能

1.2 プローブ関数実装の詳細な説明:

1\. 主にDTSリソースを取得する機器リソースの取得、MP6507デバイス登録(DTS)を参照してください。

1.1) RK プライベート リソース定義、rockchip、camera-module-xxx などの命名方法。主に、一致する機器パラメータとカメラ機器を提供します。

1.2) pwm の設定を取得します。モーターの制御方法によると、AB フェーズの相差は 90 度です。これは B フェーズの PWM 設定の中心を一直線に並べることによって達成することができます。 dts pwm ノードで中心整列を設定します。 詳細は、seeMP6507 デバイス登録(DTS)。

![モータ励起シーケンスと風化接続 — オリジナル英語図, PDFページ 163](/docs/rockchip-isp30-vi-driver/assets/en-p163-X756.webp)

*モーターの励磁シーケンスと巻線の接続 — オリジナルの英語図、PDF ページ 163*

励起シーケンス。出力軸回転はCWです。

| フェーズ/ステップ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| A | + | + | − | − |
| A̅ | − | − | + | + |
| B | − | + | + | − |
| B̅ | + | − | − | + |

1.3) イネーブル ピンを取得するには、MP6507 は 4 つの PWM を使用してステッピング モーター制御波形を生成する必要があります。ハードウェア PWM には制限があるため、フォーカス、ズーム、P アイリス ステッピング モーターはそれぞれ MP6507 ドライバーを使用して駆動するため、gpio を使用して有効にします。MP6507 ドライバーに対応して、PWM 時分割多重化を実現できます。もちろん、これには欠点もあります。同時に駆動できるステッピング モーターは 1 つだけであり、他の 2 つのステッピング モーターは前の動作が終了するまで動作を継続する必要があります。 1.4) 各モーターの最大ステップ、最大始動速度、最大動作速度、加速度曲線データなどのハードウェア関連の制約とリソースを取得します。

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

**2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。**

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

<!-- Source: English PDF p164, table unit 1201 -->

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

<!-- Source: English PDF p164, table unit 1206 -->

| パラメータ名 | 説明 |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | フォーカスを制御します。0 は最小の焦点距離を意味し、鮮明なクローズアップを意味します |
| V4L2_CID_ZOOM_ABSOLUTE | ズーム倍率を制御します。0 はズーム倍率が最小で、視野が最大であることを意味します。 |
| V4L2_CID_IRIS_ABSOLUTE | P 絞り開口部のサイズを制御します。0 は絞りが閉じていることを意味します** |

3。 ステッピングモーター加速曲線の参照:**

3.1 台形曲線 図のように、単純に等間隔・等速度で加減速することができます。

![台形モーター加速 — 原画、PDF 165](/docs/rockchip-isp30-vi-driver/assets/en-p165-X763.webp)

*台形モーターの加速度 — オリジナルの英語図、PDF ページ 165*

3.2 S 字カーブ 台形加速度が理想的でない場合は、S 字加速度を考慮することができます。次の式を参照できます。 Speed = Vmin + ((Vmax-Vmin) / (1 + exp(-fac * (i-Num) / Num)));

その中で、

Vmin はモーターの開始速度を指します。 Vmax はモーターの目標速度を指します。 fac は曲線係数で、通常 4 ～ 6 の範囲で、値が大きいほど曲線の中央が急になります。 i は速度セグメント番号です。加速するために 32 セグメントに分割する場合、値は 0 ～ 31 です。 Num は速度セグメント数の半分です。 32 セグメントに分割すると、num は 16

![モータSカーブ加速 — 原文英図, PDFページ 165](/docs/rockchip-isp30-vi-driver/assets/en-p165-X764.webp)

*モーターの S 字加速度 — 英語の原図、PDF ページ 165*

### 13.2 MS41908デバイス登録(DTS) {#132-ms41908-device-registrationdts}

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

#### 13.2.1 基本的な説明： {#1321-basic-description}

<!-- Source: English PDF p167, table unit 1219 -->

| メンバー名 | 説明 |
| --- | --- |
| pinctrl-0 | 実際のピン構成に従ってSPIピン定義は、ピンはspi機能ag. pinctrl-0 = &lt;&amp;spi0m0_clk &amp;spi0m0_cs0n &amp;spi0m0_miso &amp;spi0m0_mosi&gt;にマッピングすることができます; |
| 割り当てられたクロック 割り当てられたクロックレート | SPI クロック構成、100MHz で構成することをお勧めします |
| 登録 | reg = &lt;0&gt;; cs0 reg = &lt;1&gt; を使用します。 cs1を使用するには |
| ロックチップ、カメラモジュールインデックス | カメラのシリアル番号、カメラに一致するフィールド |
| ロックチップ、カメラモジュール側 | カメラの向き、フィールドマッチングカメラ |
| リセット-GPIO | ms41908のリセット端子はハードウェアが固定されプルアップされている場合は設定できません |
| vd_fz-period-usの特長 | ステッピングモーター駆動レジスタの更新に必要なパルス信号の周期です。 2台のステッピングモーターのパルス信号は同じです。モーターの動作時間が vd 期間を超えると脱調が発生しますが、ドライブはモーターの単一動作サイクル時間が vd 期間内であることを保証します。 |

#### 13.2.2 フォーカスの説明： {#1322-focus-description}

<!-- Source: English PDF p168, table unit 1221 -->

| メンバー名 | 説明 |
| --- | --- |
| 使用フォーカス | フォーカス機能を使用するかどうか |
| フォーカス使用ピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| フォーカスバックラッシュ | 歯車ギャップによる誤差、モータ方向が変化したときに補正される段数、実際のレンズ試験によると得られたデータ |
| フォーカス-起動-速度 | ステッピング モーターの開始速度 (PPS) |
| フォーカスステップ最大値 | モーターの有効動作範囲、単位はステップ数です。 |
| フォーカス-ppw | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| フォーカス-phモード | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| フォーカスマイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| フォーカス-リバック-距離 | 位置を正確にするには、フォーカス カーブが同じ方向に進む必要があります。たとえば、現在位置が 100 です。90 に戻りたい場合は、80 に戻ってから 90 に戻る必要があります。位置は正確です。ここで設定するパラメータは、複数のコールバックのステップ数です。 |
| フォーカス-1- 2相励磁 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。焦点-1-2相励起; |
| 反対側に焦点を当てる | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。フォーカス方向の反対。 |

**フォトカプラの説明：**

<!-- Source: English PDF p169, table unit 1223 -->

| メンバー名 | 説明 |
| --- | --- |
| フォーカス写真 | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| フォーカスピア | フォトカプラの A ピンはフォトダイオードを駆動します。フォトカプラを校正する場合はプルアップする必要があり、通常動作中はプルダウンする必要があります。そうしないと、フォトダイオードがイメージングに影響を与えます。 |
| フォーカスパイ | ハードウェアの設計時に、直接接地することができます。 GPIO によって制御されるように設計されている場合は、ピンを Low レベルに設定する必要があります。 |
| フォーカスミニ位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| フォーカスミニ位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### 13.2.3 ズームの説明： {#1323-zoom-description}

<!-- Source: English PDF p170, table unit 1226 -->

| メンバー名 | 説明 |
| --- | --- |
| ズームを使用する | ズーム機能を使用するかどうか |
| ズーム使用ピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| ズームバックラッシュ | ギアギャップによる誤差、モーターの方向が変わった際の補正ステップ数、テストで得られたデータ |
| ズーム起動速度 | ステッピング モーターの開始速度 (PPS) |
| ズームステップ最大値 | モーターの有効動作範囲、単位はステップ数です。 |
| ズーム-ppw | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| ズーム-phモード | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| ズームマイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| ズーム-1-2相励磁 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。ズーム-1-2相励磁; |
| ズーム方向反対側 | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。ズーム方向の反対。 |

**フォトカプラの説明：**

<!-- Source: English PDF p170, table unit 1228 -->

| メンバー名 | 説明 |
| --- | --- |
| ズーム写真 | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| ズーム最小位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| ズーム最小位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### 13.2.4 ZOOM1 説明: {#1324-zoom1-description}

<!-- Source: English PDF p171, table unit 1231 -->

| メンバー名 | 説明 |
| --- | --- |
| ズーム1を使用 | ズーム1の機能を使用するかどうか、一部のレンズは2つのズームの制御をサポートします |
| ズーム1-使用ピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| ズーム1-バックラッシュ | ギアギャップによる誤差、モーターの方向が変わった際の補正ステップ数、テストで得られたデータ |
| ズーム1-起動-速度 | ステッピング モーターの開始速度 (PPS) |
| ズーム1ステップ最大 | モーターの有効動作範囲、単位はステップ数です。 |
| ズーム1-ppw | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| ズーム1相モード | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| ズーム1-マイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| ズーム1-1-2相励磁 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。ズーム1-1-2相励磁; |
| ズーム1-反対側 | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。ズーム1-方向-反対; |

**フォトカプラの説明：**

<!-- Source: English PDF p171, table unit 1233 -->

| メンバー名 | 説明 |
| --- | --- |
| ズーム1-写真 | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| ズーム1ピア | フォトカプラの A ピンはフォトダイオードを駆動します。フォトカプラを校正する場合はプルアップする必要があり、通常動作中はプルダウンする必要があります。そうしないと、フォトダイオードがイメージングに影響を与えます。 |
| ズーム1パイ | ハードウェアの設計時に、直接接地することができます。 GPIO によって制御されるように設計されている場合は、ピンを Low レベルに設定する必要があります。 |
| ズーム1-最小位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| ズーム1-最小位置 | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### 13.2.5 PIRIS の説明： {#1325-piris-description}

<!-- Source: English PDF p172, table unit 1236 -->

| メンバー名 | 説明 |
| --- | --- |
| 使用-p-虹彩 | P-IRISの機能を使用するかどうか |
| ピリス使用ピン | 各 ms41908 チップは 2 つのステッピング モーターを駆動でき、実際のハードウェア接続構成に従って、対応するピン グループは「ab」および「cd」と呼ばれます。 |
| ピリス・バックラッシュ | 歯車ギャップによる誤差、モータ方向が変化したときに補正される段数、実際のレンズ試験によると得られたデータ |
| piris-起動-速度 | ステッピング モーターの開始速度 (PPS) |
| ピリスステップマックス | モーターの有効動作範囲、単位はステップ数です。 |
| ピリス-ppw | ms41908 の出力 pwm デューティ サイクルを 0 ～ 255 で設定します。値が大きいほど駆動能力が強くなり、モーター負荷に応じて調整します。 |
| ピリス-PHモード | ms41908 出力 PWM 波形位相補正を設定します。通常は設定されません。状況によって異なります。 |
| ピリスマイクロ | 64、128、256 のサブディビジョンに分割されるマイクロステップの数を設定します。デフォルトは 256 のサブディビジョンです。 |
| piris-1-2phase-励起 | デフォルトのモーター励磁モードは 2-2 相励磁ですが、このパラメータは 1-2 相励磁 ag を使用して設定できます。 piris-1-2相励起。 |
| piris-方向-反対側 | 現在のモーターの移動方向が実際のフォーカス カーブと逆の場合、このパラメーターを設定してモーターの移動方向を逆転させることができます。 piris-dir-opposite; |

**フォトカプラの説明：**

<!-- Source: English PDF p173, table unit 1238 -->

| メンバー名 | 説明 |
| --- | --- |
| ピリス写真 | レベル遷移を検出するために、opocouplerのCピンが使用されます。 レベル遷移のジャンクションポイントは、opocouplerの原点です |
| ピリスピア | フォトカプラの A ピンはフォトダイオードを駆動します。フォトカプラを校正する場合はプルアップする必要があり、通常動作中はプルダウンする必要があります。そうしないと、フォトダイオードがイメージングに影響を与えます。 |
| ピリパイ | ハードウェアの設計時に、直接接地することができます。 GPIO によって制御されるように設計されている場合は、ピンを Low レベルに設定する必要があります。 |
| ピリス・ミン・ポス | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |
| ピリス・ミン・ポス | フォトカプラの原点の左右のステップ数を測定し、dts に入力する必要があります。これは実際よりも大きくなる可能性があります。 |

注: フォトカプラの位置決めのないレンズでは、フォトカプラのパラメータを設定する必要はありません。

#### 13.2.6 DCIRIS の説明： {#1326-dciris-description}

<!-- Source: English PDF p173, table unit 1241 -->

| メンバー名 | 説明 |
| --- | --- |
| 使用 DC アイリス | DC-IRISの機能を使用するかどうか |
| vd_iris-gpiosの | DC アパーチャ関連レジスタを有効にするための同期パルス ピン |
| DC-iris-reserved-極性 | DC 絞り極性設定。0 が絞りが完全に開いていることを意味する場合、このプロパティを逆に設定できます。 |
| dc-iris-max-log | DC アイリスの目標値の範囲は 0 ～ 1023 です。実際の有効範囲は比較的狭い場合があります。このパラメータは有効範囲を制限するように設定できます。 |

#### 13.2.7 データ型の簡単な説明 {#1327-brief-description-of-data-type}

##### 13.2.7.1 struct spi_driver {#13271-struct-spi_driver}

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

<!-- Source: English PDF p174, table unit 1249 -->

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

##### 13.2.7.2 は v4l2_subdev_core_ops を指示します {#13272-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p175, table unit 1258 -->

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

##### 13.2.7.3 は v4l2_ctrl_ops を指示します {#13273-struct-v4l2_ctrl_ops}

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

<!-- Source: English PDF p176, table unit 1267 -->

| メンバー名 | 説明 |
| --- | --- |
| .g_volatile_ctrl | このコントロールの新しい値を取得します。一般に、継続的に変化する現在の信号強度を返すコントロールなど、揮発性 (通常は読み取り専用) コントロールにのみ関連します。 |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

【例】

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### 13.2.8 APIの簡単な説明 {#1328-api-brief-description}

##### 13.2.8.1 xxxx_set_ctrl {#13281-xxxx_set_ctrl}

【説明】

焦点、ズームレンズ、Pの開きの位置を置くために標準的なv4l2_controlを呼ぶ

ドライバーは次の v4l2 標準コマンドを実装します。

<!-- Source: English PDF p176, table unit 1275 -->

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

<!-- Source: English PDF p176, table unit 1279 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

```text
13.2.8.2   xxxx_ioctl xxxx_compat_ioctl
```

【説明】

カスタム ioctl の実現機能には、主にフォーカス、ズーム、P 絞りの取得時刻情報（移動開始と終了のタイムスタンプ）が含まれます。使用するレンズには位置決め装置が無いため、必要に応じてレンズモーターの位置を再設定する必要があります。

**ドライバーはカスタム コマンドを実装します::**

<!-- Source: English PDF p177, table unit 1284 -->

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

<!-- Source: English PDF p178, table unit 1294 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p178, table unit 1296 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### 13.2.9 ドライブの移行手順 {#1329-drive-migration-steps}

SPI 制御ドライバーチップでは、デバイスドライバの移行に SPI フレームワークを使用できます。, MS41908 参照として. ドライバー参照: /kernel/drivers/media/spi/ms41908.c

移行手順は次のとおりです。

**1.標準の spi サブデバイス ドライバー部分を実装します。**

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

**2.v4l2 サブデバイス ドライバーを実装します。主に次の 2 つのメンバーを実装します。**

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

## 日 時 DC-IRISドライブ {#14-dc-iris-drive}

DC-IRISはP-IRISに比べて絞り開口の大きさを正確に知ることができません。通常、シーンはデフォルトで完全に開いています。露出を最小に調整しても露出オーバーのままで、絞り調整に入ります。露出を最大に設定しても、画像は露出不足のままで、絞り調整に入ります。 DC-IRIS モーターは DC モーターであり、ホール素子の負帰還を通じてモーターの調整速度を緩衝します。ドライブの場合、モーターが PWM によって制御されている限り、PWM デューティ サイクルが 20% 未満の場合、アイリスは完全に閉じるまでゆっくりと閉じます。デューティサイクルが小さいほど、アイリスが早く閉じます。デューティ サイクルが 40% よりも大きい場合、絞りはゆっくりと開きます。デューティ サイクルが大きいほど、開く速度は速くなります。絞り20%～40%の範囲はホールド状態となります。ここでの 20% と 40% は固定値ではなく、pwm の周波数と実際のハードウェア デバイスの精度に関係します。参照ドライバー: /kernel/drivers/media/i2c/hall-dc-motor.c

### 14.1 DC-IRIS デバイス登録 (DTS) {#141-dc-iris-device-registration-dts}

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

#### 14.1.1 データ型の簡単な説明 {#1411-brief-description-of-data-type}

##### 14.1.1.1 struct platform_driver {#14111-struct-platform_driver}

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

<!-- Source: English PDF p181, table unit 1336 -->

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

##### 14.1.1.2 は v4l2_subdev_core_ops を指示します {#14112-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p182, table unit 1345 -->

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

##### 14.1.1.3 は v4l2_ctrl_ops を指示します {#14113-struct-v4l2_ctrl_ops}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p182, table unit 1354 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

【例】

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### 14.1.2 APIの簡単な説明 {#1412-api-brief-description}

##### 14.1.2.1 xxxx_set_ctrl {#14121-xxxx_set_ctrl}

【説明】

標準の v4l2_control のアイリスの位置を、DC のアイリスは実際にイリスの特定の位置を知ることができません、ここに置かれる値は pwm の義務の比率です。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p183, table unit 1362 -->

| パラメータ名 | 説明 |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | アイリスを制御するPWMのデューティサイクルを範囲(0~100)で設定します。 |

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p183, table unit 1366 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p183, table unit 1368 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
14.1.2.2   xxxx_ioctl xxxx_compat_ioctl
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

<!-- Source: English PDF p184, table unit 1375 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p184, table unit 1377 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### 14.1.3 ドライブの移行手順 {#1413-drive-migration-steps}

ドライバー参照: /kernel/drivers/media/i2c/hall-dc-motor.c

移行手順は次のとおりです。

・・・ 標準プラットフォームのサブデバイスドライバの部分を実装します。**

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

**2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。**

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

<!-- Source: English PDF p185, table unit 1403 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | アイリスを制御するPWMのデューティサイクルを範囲(0~100)で設定します。 |

## 15. . RK-IRCUTドライバー {#15-rk-ircut-driver}

IRCUT は 2 本のワイヤによって制御されます。 3.5v〜6vの電源が2本のワイヤーに適用されます。 IRCUT は、IRCUT 電源の正極と負極を反転し、100ms±10% の電源投入時間を満たすことで切り替えることができます。ドライバーは 2 つの GPIO を介してモータードライバーの電流出力方向を制御します。 gpio コマンドはオープン (赤線) とクローズ (黒線) です。電流は開いた状態から閉じた状態に流れ、日中は赤外線カットフィルターが機能します。電流は近くから開き、白いガラス板で夜間に機能します。

### 15.1 RK-IRCUT デバイス登録 (DTS) {#151-rk-ircut-device-registration-dts}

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

#### 15.1.1 データ型の簡単な説明 {#1511-brief-description-of-data-type}

##### 15.1.1.1 struct platform_driver を指示します {#15111-struct-platform_driver}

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

<!-- Source: English PDF p187, table unit 1415 -->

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

##### 15.1.1.2 は v4l2_subdev_core_ops を指示します {#15112-struct-v4l2_subdev_core_ops}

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

<!-- Source: English PDF p188, table unit 1424 -->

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

##### 15.1.1.3 struct v4l2_ctrl_ops {#15113-struct-v4l2_ctrl_ops}

【説明】

ドライバーが提供する必要がある制御操作。

【定義】

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

【主要メンバー】

<!-- Source: English PDF p188, table unit 1433 -->

| メンバー名 | 説明 |
| --- | --- |
| .s_ctrl | 実際に新しい制御値を設定します。 s_ctrlは強制的に設定されます。これらのオプスが呼び出されると、ctrl-&gt;handler-&gt;lockが保持されますので、そのハンドラーが所有するコントロールにアクセスすることはできません。 |

【例】

```text
  static const struct v4l2_ctrl_ops ircut_ctrl_ops = {
      .s_ctrl = ircut_s_ctrl,
  };
```

#### 15.1.2 APIの簡単な説明 {#1512-api-brief-description}

##### 15.1.2.1 xxxx_set_ctrl {#15121-xxxx_set_ctrl}

【説明】

IRCUT を切り替えるには、標準 v4l2_control を呼び出します。

次の v4l2 標準コマンドが実装されています。

<!-- Source: English PDF p189, table unit 1441 -->

| パラメータ名 | 説明 |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 は CLOSE 状態で、赤外線が入ることができます。 3 は OPEN 状態であり、赤外線は入りません。 |

[文法]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[パラメータ]

<!-- Source: English PDF p189, table unit 1445 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *Ctrl | v4l2 制御構造体ポインター | 入力 |

[戻り値]

<!-- Source: English PDF p189, table unit 1447 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

```text
15.1.2.2   xxxx_ioctl xxxx_compat_ioctl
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

<!-- Source: English PDF p190, table unit 1454 -->

| パラメータ名 | 説明 | 入力と出力 |
| --- | --- | --- |
| *SD | v4l2 サブ開発構造体ポインター | 入力 |
| cmd | ioctl command | 入力 |
| *arg/arg | Parameter pointer | 出力 |

[戻り値]

<!-- Source: English PDF p190, table unit 1456 -->

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| 0ではありません | 失敗しました |

#### 15.1.3 ドライブの移行手順 {#1513-drive-migration-steps}

ドライバー参照: /kernel/drivers/media/i2c/rk_ircut.c

移行手順は次のとおりです。

・・・ 標準プラットフォームのサブデバイスドライバの部分を実装します。**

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

**2. v4l2 サブデバイス ドライバーを実装します。これは主に次の 2 つのメンバーを実装します。**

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

<!-- Source: English PDF p191, table unit 1488 -->

| メンバー名 | 説明 |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 は CLOSE 状態で、赤外線が入ることができます。 3 は OPEN 状態であり、赤外線は入りません。 |

## 16.media-ctl v4l2-ctl ツール {#16-media-ctl-v4l2-ctl-tool}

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

Note: ispp のパスを切断し、main_path にリンクし、main_path から生のイメージをつかんで下さい。メディアctl はデバイスを指定するために -d を加えません。デフォルトは /dev/media0 デバイスで、どのデバイス rkisp-isp-subdev がノード上で空いているかを確認する必要があります。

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

Note: isp ドライバーは、カメラのサブデバイスの制御コマンドを呼び出します。そのため、指定されたデバイスを video3 (main_path または self_path) として設定することで、vicap はカメラのサブデバイスの制御コマンドを呼び出すことはありません。また、取得ノードのコントロールコマンドを直接設定すると失敗します。正しい方法は、カメラデバイスノードが /dev/v4l-subdevX で、ターミナルノードを直接構成することです。

## 17. RV1109/RV1126の記憶最適化ガイド {#17-rv1109rv1126-memory-optimization-guide}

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

設定のバイキャップ装置 ROCKCHIP_CIF_USE_NONE_DUMMY_BUF は 1 つの内部buf を減らすために

2\. DDR_2: isp fbc yuv420 と ゲインデータがddrに書かれ、isppは処理のためにddrから読みます

占有メモリ: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt: tnr 3to1モードの4つのbufs、2to1モードの3つのbufsは、モードをiq xmlで構成します

モーション機能がオンの場合、1 スケール出力、mxn ダウンサンプリングは 4x8 および 8x8 IQ XML 構成オプションをサポートします。

buf_size:ALIGN(幅/m、16) *(高さ/n) * 1.5

buf_cnt: デフォルト6、AIQ self_pathビデオリクエストbufに依存します。

3\. DDR_3: ispp tnr fbc yuv420 と ddr に書かれたデータを取得, ispp NR&amp;Sharp 再び ddr から読み、プロセスを読み込みます

占有メモリ: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt:2、最小限の

4\. DDR_4: ispp NR&amp;Sharp yuyvデータはddrに書かれており、ispp fecは処理のためにddrから読み込まれています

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

## 18. RV1109/RV1126の遅れの最適化ガイド {#18-rv1109rv1126-delay-optimization-guide}

**1、vicap 待機ラインの設定**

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

**2、isp 待機ラインの設定**

dts 上の isp ノードへの wait-line を設定します。たとえば、高さは 1520、wait-line は 760 で、画像は 760 行目に処理されて ispp に出力されます。 ISP の処理時間と ISPP の処理時間に応じて待機ラインを調整します。

```text
&rkisp_vir0 {
wait-line = <760>;
};
```

また、config /sys/module/video_rkisp/parameters/wait_line をデバッグし、isp ビデオが開く前に設定します。

注: FBC 圧縮形式を使用しているため、待機ラインの構成が小さすぎ、ISPP の処理速度が ISP よりも速いため、保留状態が発生します。モーション機能、マルチセンサーは対応しておりません。

**3、ispp wait-line を 4 つのストリーム出力に設定します**

dts 上の ispp ノードに wait-line を設定します。たとえば、高さは 1520、wait-line は 896 で、画像は 896 行目に処理されてバックエンドに出力されます。 ISPP の処理時間 (nr または fec) とバックエンドの処理時間に応じて待機ラインを調整します。

```text
&rkispp_vir0 {
     status = "okay";
     wait-line = <896>;
};
```

また、config /sys/module/video_rkispp/parameters/wait_line をデバッグし、ispp ビデオが開く前に設定します。

注: 待機ラインの構成が小さすぎ、バックエンドの処理速度が ISPP よりも速い場合、バックエンドの画像処理が異常になります。マルチセンサーには対応していません。

**4、ハードウェア処理速度の向上**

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
&rkisp_mmu {
status = "disabled";
};
  &rkisp {
        memory-region = <&isp_reserved>;
  };
&rkispp_mmu {
status = "disabled";   };
  &rkispp {
        memory-region = <&isp_reserved>;
  };
```

## 19. . よくある質問 {#19-faq}

### 19.1 ドライバーのバージョンを個別にアップデートする方法 {#191-how-to-update-the-driver-version-separately}

1.新しいSDKカーネルパッチをフォーマットします

```text
git format-patch A..B drivers/media/common drivers/media/v4l2-core drivers/media/platform/rockchip drivers/media/i2c include/uapi/linux/rkisp2-config.h include/uapi/linux/rkisp21-config.h include/uapi/linux/rkispp-config.h include/uapi/linux/rkcif-config.h include/uapi/linux/rk-camera-module.h include/uapi/linux/rk_vcm_head.h include/uapi/linux/videodev2.h include/uapi/linux/media-bus-format.h -o tmp_patch
```

2.古いSDKカーネルにパッチを追加します

```text
git am tmp_patch/*
```

Note:A は古いカーネルコミット ID,B は新しいカーネルコミット ID,tmp_patch が出力パッチです。

### 19.2 ドライバーのバージョン番号を取得する方法 {#192-how-to-get-the-driver-version-number}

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

### 19.3 RKISPドライバのロード状況の判断方法 {#193-how-to-judge-the-rkisp-driver-loading-status}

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

### 19.4 ISP/VICAP RAW ストレージ形式を設定する方法 {#194-how-to-configure-ispvicap-raw-storage-format}

isp：

**rv1109/rv1126:**

3 つのモード:

0: raw12/raw10/raw8 8bit memory compact

1: raw12/raw10 16 ビットメモリ 1 ピクセルビッグエンディアン

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
| 3| 2| 1| 0| -| -| -| -|11|10| 9| 8| 7| 6| 5| 4|
```



2: raw12/raw10 16 ビットメモリ 1 ピクセルビッグアライン

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0| -| -| -| -|
```



**rk356x:**

3 つのモード:

0: raw12/raw10/raw8 8bit memory compact

1: raw12/raw10 16 ビットメモリ 1 ピクセルわずかに整列

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
| -| -| -| -|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
```



2: raw12/raw10 16 ビットメモリ 1 ピクセルビッグアライン

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0| -| -| -| -|
```



制御命令:

aiq はストレージ モードの制御を強化します。aiq プログラムを開始すると、センサー モデルに応じてサポートされるストレージ モードが設定されます。

rv1109/rv1126： aiq バージョン v0x1.0x71.1 以降をサポート rk356x： aiq バージョン v2.60.01 以降をサポート

ユーザーは、ストリーミング デバイスで ioctl を実行することで、ストレージ形式を制御することもできます。 include/uapi/linux/rkisp2-config.h には関連する定義があります。

```text
  #define RKISP_CMD_GET_CSI_MEMORY_MODE \
      _IOR('V', BASE_VIDIOC_PRIVATE + 100, int)
  #define RKISP_CMD_SET_CSI_MEMORY_MODE \
      _IOW('V', BASE_VIDIOC_PRIVATE + 101, int)
  enum isp_csi_memory {
      CSI_MEM_COMPACT = 0,
      CSI_MEM_WORD_BIG_END = 1,
      CSI_MEM_WORD_LITTLE_ALIGN = 1,
      CSI_MEM_WORD_BIG_ALIGN = 2,
  };
```

副キャップ：

**rv1109/rv1126/rk356x:**

3 つのモード:

0: raw12/raw10/raw8 8bit memory compact

1: raw12/raw10 16 ビット メモリ、rv1126/rv1109/rk356x の場合は 1 ピクセル下位配置

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
| -| -| -| -|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
```



2: raw12/raw10 16 ビット メモリ、rv1126/rv1109/rk356x の場合、1 ピクセル高位置合わせ

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0| -| -| -| -|
```



注: rv1109/rv1126/rk356x dvp は非コンパクト モードのみをサポートしており、低整列または高整列に設定できます。

制御命令:

aiq はストレージ モードの制御を強化します。aiq プログラムを開始すると、センサー モデルに応じてサポートされるストレージ モードが設定されます。

rv1109/rv1126： aiq バージョン v0x1.0x71.1 以降をサポート rk356x： aiq バージョン v2.60.01 以降をサポート

ユーザーは、ストリーミング デバイスで ioctl を実行することで、ストレージ形式を制御することもできます。 include/uapi/linux/rkcif-config.h には関連する定義があります。

```text
  #define RKCIF_CMD_GET_CSI_MEMORY_MODE \
      _IOR('V', BASE_VIDIOC_PRIVATE + 0, int)
  #define RKCIF_CMD_SET_CSI_MEMORY_MODE \
      _IOW('V', BASE_VIDIOC_PRIVATE + 1, int)
  enum cif_csi_lvds_memory {
      CSI_LVDS_MEM_COMPACT = 0,
      CSI_LVDS_MEM_WORD_LOW_ALIGN = 1,
      CSI_LVDS_MEM_WORD_HIGH_ALIGN = 2,
  };
```

vicap の場合、次のコマンドで設定できますが、デバッグのみに使用されます。

非コンパクトとして構成され、各番号がチャネルに対応します

```text
  echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

低アライメント向けに構成

```text
  echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/is_high_align
```

高度なアライメントを実現するように構成

```text
  echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/is_high_align
```

### 19.5 VICAP 異常リセットの設定方法 {#195-how-to-configure-vicap-abnormal-reset}

vicap ドライバーにはリセット メカニズムがあり、vicap で異常な状況が発生したときに vicap で cru リセット操作を実行するために使用されます。具体的な使い方は以下の通りです。

**kernel-4.19 の設定方法は次のとおりです。**

リセット メカニズムを開始するには、rockchip パラメータと cif-monitor パラメータを dts 上の cif 関連インターフェイス デバイス ノードに追加する必要があります。 dts がこのパラメータを設定しない場合、リセット メカニズムはデフォルトでは有効になりません。

```text
  &rkcif_mipi_lvds {
      status = "okay";
      /* rockchip,cif-monitor = <index0 index1 index2 index3 index4>; */
      rockchip,cif-monitor = <2 2 5 1000 5>;
      port {
          /* MIPI CSI-2 endpoint */
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2 3 4>;
          };
      };
  };
```

Index0: リセット モードを説明するために使用されます。現在 4 つの主要なモードがあり、ステータスは次のとおりです。

<!-- Source: English PDF p201, table unit 1632 -->

| モード | 道順 |
| --- | --- |
| アイドル状態 | 使用しないモニター |
| 続ける | これは、mipi エラーや電流遮断を vicap でリアルタイムに継続的に監視するために使用されます。エラーまたは割り込みが発生すると、vicap リセットが実行されます。監視タイマは、index1 で設定したフレーム数が到着したフレームの終了時に初期化され、監視を開始します。対応するフレーム番号に達すると、モニタリングをトリガーできません。タイマーは、index2 で設定された周期でサンプリングと検出を実行します。 |
| トリガー | リセットは、vicap で csi2 プロトコル レベルの mipi エラーが発生した場合にのみトリガーされます。 mipiエラーレポートの数をindex4で設定します。 Index4 の数に達すると、フレームの終わりで監視タイマーの初期化が中断されます。 Index2 パラメータで設定された期間に達すると、vicap のリセットが実現されます。 |
| ホットプラグ | ホットプラグモードは、n4/tp6188のような車載用アダプタチップを中心に実装されています。これは、画像のフラグメントや切断の問題を解決するために使用される、プラグとアンプルを解除します。このモードには、継続モードの機能が搭載されています。つまり、Vicap Mipiエラーのリアルタイム連続監視と、エラーやカットオフが発生した場合のVICAPリセット、フレームの終了時に監視タイマーが初期化されます。フレームのインデックスが1に設定された時点のフレーム数が始まり、モニタリングが開始されます。 対応するフレーム番号が到達されていない場合、トリガー監視はできません。タイマーは、index2 で設定された期間にサンプリング検出を実行します。 続行の違いは、mipi がエラーを報告し、フローを継続しない場合です。vicap によって収集されたセンサーがリセットされ、RKMODULE_SET_VICAP_RST_INFO コマンドで有効になっている場合は、Viccap は RKMODULE_GET_VICAP_RST_INFO を介してこの情報を取得した後、リセット操作がトリガーされます。 |

Index1: 続行またはホットプラグの場合、index1 フレームを収集した後、監視タイマーを開始します。

Index2: フレームを単位とする監視タイマーの周期。監視周期は Index2 フレームです。

Index3: 遅延リセットの時間パラメータ。 vicap csi2 エラーが検出された後、監視は定義された時間内で継続されます。エラーが検出され、それ以上増加しなくなった場合はリセットが行われます。定義された時間が経過すると、誤差がまだ増加しているかどうかに関係なく、リセット操作がただちに実行されます。時間の単位はミリ秒です。

Index4: mipi csi err の発生数を設定するために使用され、この数に達するとリセットがトリガーされます。

mipi と dvp の両方で異常検出をサポートするには、異常検出メカニズムが変更されており、次の送信を含めるように更新する必要があります。

```text
  media: rockchip: rkcif reset all dev when trigger reset event
      move monitor param to rkcif node
      ag &rkcif {
          status = "okay";
          rockchip,cif-monitor = <3 200 1000 5 0>;
          /*
           * index 0: monitor mode
           *     val: 0 idle
           *          1 Continue mode, detect cut of stream or csi2 err
           *          2 trigger mode, detect csi2 err
           *          3 Hotplug, detect hot plug or cut off stream or csi2 err
           * index 1: monitor cycle
           *     val: timer of monitor cycle, unit ms
           * index 2: error interval
           *     val: time of error keeping, such as 1000,
           *          mean atfer one second error still occur,force reset dev,
           *          the max timer to wait error stop
           * index 3: err_ref_cnt:
           *     val: timer error ref val for reset
           * index 4: reset_by_user
           *     val: set val 1 to control reset by user
           */
      };
      Signed-off-by: Zefa Chen <zefa.chen@rock-chips.com>
      Change-Id: If4da872c7ee3c5140f94e5cf331cab84005361d2
```

詳細: 1) rkcif_ mipi_lvds からの「rockchip、cif モニター」構成が rkcif ノードに移動されました。 2) インデックス 1 を削除し、代わりにストリームの開始後に検出を開始します。 3) 1 に設定されたreset_by_user のパラメーターを追加します。これは、ドライバーがアクティブにリセットせず、アプリケーションがリセットするのを待つことを示します。アプリケーションは、ビデオ ノードの ioctl「RKCIF_CMD_ET_RESET_INFO」を定期的にトレーニングして、リセット ステータスを取得します。ステータスが 1 の場合、リセットが必要であることを示します。アプリケーションは、適切なタイミングで ioctl "RKCIF_CMD_SET_RESET" を呼び出して、リセット アクションを実行できます。

**kernel-5.10 の設定方法は次のとおりです。**

drivers/media/rockchip/cif/Kconfig は、異常検出の構成を追加します。これは、デフォルト値に直接変更することも、defconfig に追加してデフォルト値をオーバーライドすることもできます。具体的なパラメータは次のとおりです。

<!-- Source: English PDF p203, table unit 1643 -->

| ROCKCHIP_CIF_USE_MONITOR | 異常監視メカニズムを有効にするかどうか。顧客が有効にする必要があり、デフォルトでは無効になっています。 |
| --- | --- |
| ROCKCHIP_CIF_MONITOR_MODE | カーネル 4.19 に従って定義された異常監視のモード |
| ROCKCHIP_CIF_MONITOR_START_FRAME | どのフレームから検出を開始するかは0に設定することを推奨します |
| ROCKCHIP_CIF_MONITOR_CYCLE | フレーム間隔で測定される検出サイクル。フレームレートが 25fps で 4 に設定されている場合、検出周期は 40ms * 4 です。プロジェクトの評価に基づいて、検出周期は 400ms 程度にすることが推奨されます。 |
| ROCKCHIP_CIF_MONITOR_KEEP_TIME | 遅延リセットのタイムパラメータ。 実行時に、vicap csi2 でエラーを発見した後、連続監視は定義された時間内で行われます。 エラーが検出されなくなり、増加しなくなった場合は、リセットを実行します。 定義された時間の後、エラーがまだ増加しているかどうかにかかわらず、リセット操作は即座に実行されます。 パラメータ単位はmsです |
| ROCKCHIP_CIF_MONITOR_ERR_CNT | 一般に、MIPI エラー統計の数を指します。デフォルト設定は 5 で、5 * 2 エラーをカウントした後にリセットがトリガーされることを示します。 |
| ROCKCHIP_CIF_RESET_BY_USER | 1 に設定すると、異常の検出のみを行い、積極的なリセットは行わず、適切なタイミングでアプリケーションにリセットするように通知します。 |

ユーザー制御のリセットの場合、次の 2 つの点に注意する必要があります。 1）リセット イベントは mipi csi2 ノードを介して渡され、対応するノードはメディア ctl - p - d/dev/mediaX (X は 0、1、2、3 などを指します) を通じて検出され、リセット イベントをリッスンします。 2）ビデオノードを開き、stream_cif_mipi_id0~3 を任意の 1 つとして選択でき、これらのノードはすべて同じハードウェア (通常は stream_cif_mipi_id0) に属し、リセット操作を行うようにリセット ioctl を設定します。

デモ:

```text
  #include <stdio.h>
  #include <stdlib.h>
  #include <getopt.h>
  #include <fcntl.h>
  #include <unistd.h>
  #include <sys/ioctl.h>
  #include <linux/videodev2.h>
  #include "rkcif-config.h"
  int subscribe_event(int fd, int event)
  {
      int ret = 0;
      struct v4l2_event_subscription sub;
      if (fd < 0) {
          printf("fd is err\n");
          return -1;
      }
      sub.type = event;
      sub.id = 0;
      ret = ioctl(fd, VIDIOC_SUBSCRIBE_EVENT, &sub);
      if (ret < 0) {
          printf("VIDIOC_SUBSCRIBE_EVENT fail\n");
          return -1;
      }
      return 0;
  }
  int unsubscribe_event(int fd, int event)
  {
      int ret = 0;
      struct v4l2_event_subscription sub;
      if (fd < 0) {
          printf("fd is err\n");
          return -1;
      }
      sub.type = event;
      sub.id = 0;
      ret = ioctl(fd, VIDIOC_UNSUBSCRIBE_EVENT, &sub);
      if (ret < 0) {
          printf("VIDIOC_SUBSCRIBE_EVENT fail\n");
          return -1;
      }
      return 0;
  }
  int main(int argc, char **argv)
  {
      char *dev;
      int ret;
      int fd = -1;
      int fd_cif = -1;
      int i = 0;
      struct v4l2_event event;
      char *dev_cif;
      if (argc != 3) {
          printf("invalid input\n");
          for (i = 0; i < argc; i++)
              printf("argv[%d]:%s\n", i, argv[i]);
          return -1;
      }
      dev = argv[1];
      fd = open(dev, O_RDWR, 0);
      if (fd < 0) {
          printf("open dev:%s fail\n", dev);
          return -1;
      }
      dev_cif = argv[2];
      fd_cif = open(dev_cif, O_RDWR, 0);
      if (fd_cif < 0) {
          printf("open dev:%s fail\n", dev_cif);
          return -1;
      }
      ret = subscribe_event(fd, V4L2_EVENT_RESET_DEV);
      if (ret < 0)
          goto end;
      while (1) {
              printf("VIDIOC_DQEVENT ready %d\n", ret);
          ret = ioctl(fd, VIDIOC_DQEVENT, &event);
              if (ret) {
                      printf("VIDIOC_DQEVENT err %d\n", ret);
                      goto end;
                 }
          printf("VIDIOC_DQEVENT event %x, %d\n", event.type, event.reserved[0]);
          if (event.type == V4L2_EVENT_RESET_DEV) {
              ret = ioctl(fd_cif, RKCIF_CMD_SET_RESET, &event.reserved[0]);
              if (ret) {
                          printf("RKCIF_CMD_SET_RESET err %d\n", ret);
                          goto end;
              }
                 }
      }
  end:
      ret = unsubscribe_event(fd, V4L2_EVENT_RESET_DEV);
      close(fd);
      close(fd_cif);
      return 0;
  }
```

### 19.6 CIS によって出力された RAW および YUV データをキャプチャする方法 {#196-how-to-capture-raw-and-yuv-data-output-by-cis}

ドライバー開発が完了すると、CISの出力データを取得するには、標準v4l2-ctlコマンドでドライバーを直接操作できます。 v4l2-ctl の使用ヘルプ:https://www.mankier.co m/1/v4l2-ctl

**例：**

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

#### 19.6.1 機器サポート一覧 {#1961-list-of-equipment-support}

##### 19.6.1.1 RV1109/RV1126 {#19611-rv1109rv1126}

<!-- Source: English PDF p206, table unit 1662 -->

| デバイス | インターフェース | フォーマット | デバイスノード名 | 生で出力 | YUVを出力 |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | ビデオ0~ビデオ3 | 非コンパクト生 | いいえ |
| VICAP | MIPI/LVDS | RAW | ビデオ0~ビデオ3 | 非コンパクト生 コンパクト生 | いいえ |
| VICAP | DVP / MIPI / LVDS | YUV | ビデオ0~ビデオ3 | いいえ | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | 非コンパクト生 コンパクト生 | いいえ |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | 非コンパクト生 | nv12 nv16 |
| ISPP | DDR のみを読み取ります | YUV | rkispp_m_bypass rkispp_scale0 rkispp_scale1 rkispp_scale2 | いいえ | nv12 nv16 |

##### 19.6.1.2 RK356X {#19612-rk356x}

<!-- Source: English PDF p207, table unit 1664 -->

| デバイス | インターフェース | フォーマット | デバイスノード名 | 生で出力 | YUVを出力 |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | ビデオ0~ビデオ3 | 非コンパクト生 | いいえ |
| VICAP | MIPI/LVDS | RAW | ビデオ0~ビデオ3 | 非コンパクト生 コンパクト生 | いいえ |
| VICAP | DVP / MIPI / LVDS | YUV | ビデオ0~ビデオ3 | いいえ | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | 非コンパクト生 コンパクト生 | いいえ |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | 非コンパクト生 | nv12 nv16 |

注:

1 円 デバイスノード名クエリコマンド: media-ctl -p -d /dev/mediaX (X は 0, 1, 2, 3 を参照)

#### 19.6.2 生データの保存形式 {#1962-raw-data-storage-format}

##### 19.6.2.1 非コンパクトな保存形式 RAW {#19621-non-compact-storage-format-raw}

非コンパクトタイプとは、センサーから出力された raw10 および raw12 データを 16 ビットで上位ビットに揃えて保存することを指します。メモリ内の raw12 データの格納配置については、4 バイトのメモリ セグメントを例として、データの格納方法は次のとおりです。

![ノンコンパクトRAWメモリレイアウト — オリジナル英語図、PDFページ 207](/docs/rockchip-isp30-vi-driver/assets/en-p207-X900.webp)

*非コンパクト RAW メモリ レイアウト — オリジナルの英語図、PDF ページ 207*

##### 19.6.2.2 コンパクトストレージフォーマット RAW {#19622-compact-storage-format-raw}

メモリ内の raw12 データの格納配置については、4 バイトのメモリ セグメントを例として、データの格納方法は次のとおりです。

![コンパクトRAWメモリレイアウト — オリジナル英語図、PDFページ207](/docs/rockchip-isp30-vi-driver/assets/en-p207-X901.webp)

*コンパクトな RAW メモリ レイアウト — オリジナルの英語図、PDF ページ 207*

**重要なお知らせ：**

ISP メインパス デバイスの場合、入力データが Raw10、Raw12 の場合、統合出力は Raw12 の非コンパクト ストレージ フォーマット RAW になります。

#### 19.6.3 参考ユースケース： {#1963-reference-use-case}

##### 19.6.3.1 VICAP 出力生 {#19631-vicap-output-raw}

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

##### 19.6.3.2 ISP maipath 出力の非コンパクト Raw {#19632-isp-maipath-output-non-compact-raw}

1、メインパスのイメージをキャプチャする必要があります。 ISP のデフォルトの出力リンクは rkisp-bridge-ispp です。次のコマンドに従ってメインパスに切り替える必要があります。

```text
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[0]'
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp_mainpath":0[1]'
```

注: -d が使用されない場合、デフォルトで media0 ノードが使用されます。 rkisp-isp-subdev が media0 にない場合は、それが配置されているメディア ノードに -d を指定する必要があります。

「rkisp-bridge-ispp」の後ろの 0 は、pad0、シンク、および v4l2 関連ドキュメントを参照するための詳細な手順を意味します。

2、isp 出力フォーマット 默认是YUYV8_2X8、使用如下命令切换到bayer の未加工 格式:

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

##### 19.6.3.3 VICAP 出力 YUV： {#19633-vicap-output-yuv}

入力データのみが YUV 形式です。入力が RAW 形式の場合、vicap は YUV 形式を出力できません。

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### 19.6.3.4 ISP出力YUV： {#19634-isp-output-yuv}

```text
  v4l2-ctl -d /dev/video5  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

注:

1\。 ISP の場合、メインパスまたはセルフパスを取得できます。video5 は単なる例です。実際のパラメータに従って設定してください。 2. ISP 入力データが Raw の場合、ISP は Raw データを YUV データに変換できます。これにはさまざまな画像処理操作も含まれます。このような画像処理操作では、RK AIQ が ISP のさまざまな画像処理モジュールを制御する必要があります。現在のコマンドはデータ フロー部分のみであり、画像処理モジュールのパラメータはドライバーのデフォルト値を採用しており、画像効果は一般に異常な状態にあります。

##### 19.6.3.5 ISPP 出力 YUV： {#19635-ispp-output-yuv}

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

<!-- Source: English PDF p210, table unit 1718 -->

| rkispp_m_bypass | フル解像度と yuv 形式 |
| --- | --- |
| rkispp_scale0 | 完全なかスケールの決断およびyuv formatScaleの範囲:[1 8]の比率、3264最高の幅 |
| rkispp_scale1 | 完全なかスケールの決断およびyuv formatScaleの範囲:[2 8]の比率、1280最高の幅 |
| rkispp_scale2 | 完全なかスケールの決断およびyuv formatScaleの範囲:[2 8]の比率、1280最高の幅 |

### 19.7 CISドライバの出力解像度を切り替える方法 {#197-how-to-switch-cis-driver-output-resolution}

1、複数の解像度をサポートするセンサードライバーの場合、別の解像度の生データをキャプチャする必要がある場合、次のコマンドを使用してセンサーが現在使用している解像度を切り替えることができます。

```text
  media-ctl -d /dev/media0 --set-v4l2 '"m01_f_os04a10 1-0036-1":0[fmt:SBGGR12_1X12/2688x1520]'
```

注:m01_f_os04a10 1-0036-1はセンサー ノードの名前で、そして必須のフォーマットに従って、フォーマット構成がセンサー ドライバーで支えられていることを与えられます

2、vicap の場合はセンサー ノードのみを設定する必要があります。isp の場合は isp の入出力形式も設定する必要があります。参考コマンドは以下の通りです。

```text
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[crop:(0,0)/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[crop:(0,0)/2688x1520]'
```

### 19.8 CIS の露出パラメータの設定方法 {#198-how-to-set-the-exposure-parameters-of-cis}

1、 センサーノード名をメディアctl -p -d /dev/mediaX で表示し、ノード名の形式は /dev/v4l- subdevX です。参照コマンドは以下の通りです。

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

### 19.9 白黒カメラをサポートする方法 {#199-how-to-support-black-and-white-cameras}

CIS ドライバーは、白黒センサーの出力形式を次の 3 つの形式のいずれかに変更する必要があります。

```text
  MEDIA_BUS_FMT_Y8_1X8 (sensor 8bit output)
  MEDIA_BUS_FMT_Y10_1X10 (sensor 10bit output)
  MEDIA_BUS_FMT_Y12_1X12 (sensor 12bit output)
```

つまり、上記の形式は、xxxx_get_fmtとxxxx_enum_mbus_codeの関数で返されます。

RKISP ドライバーは、白黒画像の取得をサポートするために、これら 3 つの形式に対して特別な設定を行います。

さらに、アプリケーション層が Y8 形式の画像を取得する必要がある場合は、SP パスのみが Y8 形式の出力をサポートできるため、SP パスのみを使用できます。

### 19.10 奇数フィールドと偶数フィールドの合成をサポートする方法 {#1910-how-to-support-odd-and-even-field-synthesis}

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

**デバイス ドライバーは次のように実装されます:**

デバイスドライバformat.fieldは、現在のデバイスの出力形式が奇数でフィールドであっても、つまり、その形式であるV4L2_FIELD_INTERLACEDに設定する必要があります。 フィールドフォーマットは、機能xxxx_get_fmtで返されます。 driver/media/i2c/tc35874x.cドライバを参照することができます。

### 19.11 デバッグ情報の表示方法 {#1911-how-to-view-debug-information}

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

1 円 問題の場所 1-&gt;2-&gt;4-&gt;3

. . 問題の3-&gt;Start-&gt;Reproduce-&gt;1-&gt;2-&gt;4を再produce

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
  Input      rkisp0 Format:FBC420 Size:2688x1520 (frame:26510 rate:32ms delay:13ms)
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

**フレーム量:**

初期: ウェイクアップモードでは、wait_lineラインデータが収集された後、バッファは事前に処理のためのispに送信されます。 デフォルトモードは、フレームが収集された後に処理するispを送信することです。 初期のフレームが収集される前に、バッファに送信されるISPの最適化された時間です。 モード構成の指示を Wake up に:RV1109/RV1126 遅れの最適化ガイド

シングル読み出し: hdr モードでは、単一フレームの送信時間はロング フレームの送信時間となります。

total readout: hdr モードでは、ロングフレーム送信の開始とショートフレーム送信の終了の間の時間差が、コンポジットフレームの本来の送信時間になります。

rate: フレーム間隔時間。

fps: フレームレート。

irq 統計: 割り込み情報

total: フレーム終了とエラーを含む割り込みの総数

csi over flow: オーバーフローによる割り込み数

csi 帯域幅不足: 帯域幅不足の中断数

Frame dma end: フレーム終了割り込みの数。この割り込みの数は、ストリーム開始から開始してセンサーによって出力されたフレームの数に等しくなります。

### 19.12 ちらつきの問題のトラブルシューティング方法 {#1912-how-to-troubleshoot-flicker-issues}

フリッカーの原因を調査するには、まず AE ログから解析できるフリッカーの原因を確認します。

AE ログの印刷は次のようにオンになります。

1、ターミナル(シリアルポートまたはadbシェル)実行: persist_camera_engine_log = 0x1ff3をエクスポート

2、ステップ1、rkisp_demo、RkLunch.shおよび他のプログラムの同じターミナルでlibrkaiq.soを踏んで下さい。

3、手順 1 と 2 を行っても AE ログを出力できません。デフォルトのコンパイル方法ではログがコンパイルされない可能性があります。次の修正を参照してください。

```text
  czf@ISP:~/rk356x_sdk/external/camera_engine_rkaiq$ git diff
  diff --git a/CMakeLists.txt b/CMakeLists.txt
  index 46fba20..f5ea67f 100755
  --- a/CMakeLists.txt
  +++ b/CMakeLists.txt
  @ -6,9 +6,9 @ if(NOT CMAKE_BUILD_TYPE)
  FORCE)
  endif()
  -if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
  #if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
  add_definitions(-DBUILD_TYPE_DEBUG)
  -endif()
  #endif()
```

AEログには、MeanLuma（明るさ統計）、TmoMeanLuma（TMO後の明るさ統計）、露出パラメータなどの情報が含まれています。これらのパラメータ情報により、フリッカーの原因を事前に解析できます。

![AE露出ログ例 — 原文英図, PDF ページ 217](/docs/rockchip-isp30-vi-driver/assets/en-p217-X940.webp)

*AE 曝露ログの例 — オリジナルの英語の図、PDF ページ 217*

編集可能なスクリーンショットの転写 (中央のドットは表示されたスペースを表します)。

```text
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7028:==================================HDR-AE·(enter)===============================
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7049:·AecRun:·SMeanLuma=0.280734,·MMeanLuma=4.009174,LMeanLuma=0.000000,TmoMeanLuma=6.188991,Isconverged=0,Longfrm=0
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7058:·>>>·Framenum=5·Cur·Piris=128,·sgain=1.000000,Stime=0.000505,mgain=1.000000,mtime=0.003005,lgain=1.000000,ltime=0.003000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:3887:·S-HighLightLuma=16.500000,S-Target=110.000000,S-GlobalLuma=0.280734,S-Target=15.662778
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:4264:·T-LowLightLuma=3.848156,T-Target=50.000000,L-GlobalLuma=4.009174,L-Target=75.000000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:5725:·AecHdrClmExecute:·sgain=1.000000,stime=0.002510,mgain=2.148907,mtime=0.020000,lgain=0.000000,ltime=0.000000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7162:·calc·result:·piris=128,sgain=1.000000,stime=0.002514,mgain=2.137962,mtime=0.020000,lgain=0.000000,ltime=0.000000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7166:==================================(exit)===============================
```

フリッカー解析:

1\。 TMO合成によるちらつきは下図のとおりです。ログをフィルタリングした後、ショート フレームとミディアム フレームの統計値 (2 フレーム モードでの中フレームの統計値はロング フレームの統計値です) は安定していることが明確にわかりますが、TMO 後の統計値にはジャンプがあり、TMO の関連パラメーターが一部のシナリオでは適用できないことを示しています。このステップでは、チューニングガイドドキュメントを参照してパラメータを調整できます。それでも解決できない場合は、RK の IQ エンジニアにお問い合わせください。

![TMOの明るさはログの例をジャンプします — 元の英語図、PDFページ217](/docs/rockchip-isp30-vi-driver/assets/en-p217-X941.webp)

*TMO 輝度ジャンプ ログの例 — オリジナルの英語図、PDF ページ 217*

編集可能なスクリーンショットの転写 (中央のドットは表示されたスペースを表します)。

```text
AecRun: SMeanLuma=3.642202, MMeanLuma=59.557796,LMeanLuma=0.000000,TmoMeanLuma=46.662384,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.638532, MMeanLuma=59.590824,LMeanLuma=0.000000,TmoMeanLuma=46.708256,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.644037, MMeanLuma=59.631191,LMeanLuma=0.000000,TmoMeanLuma=46.691742,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.642202, MMeanLuma=59.647705,LMeanLuma=0.000000,TmoMeanLuma=46.713760,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.638532, MMeanLuma=59.598164,LMeanLuma=0.000000,TmoMeanLuma=64.000000,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.640367, MMeanLuma=59.543118,LMeanLuma=0.000000,TmoMeanLuma=46.702751,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.644037, MMeanLuma=59.620182,LMeanLuma=0.000000,TmoMeanLuma=46.719265,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.631193, MMeanLuma=59.620182,LMeanLuma=0.000000,TmoMeanLuma=46.746788,Isconverged=1,Longfrm=0
```

2\。 raw の統計値は非常に安定しており、TMO 後の統計値も非常に安定していますが、依然として画面にちらつきが見られ、isp の後続のモジュールにちらつきを引き起こす問題があることを示しています。トラブルシューティング後のさらなる分析については、RK エンジニアにお問い合わせください。 。

3\。時間とゲインが同時に変化するときにちらつきが発生する場合は、時間ゲインの有効時間の設定に問題がある可能性があります。一般に、センサーが有効になるまでの時間は n+2 であり、ゲインは n+2、n+1 の方が頻繁です。ゲイン有効フレームの時間がわかっている場合は、テスト用に iq ファイルにパラメータを入力できます。以下は、iq ファイルの説明の XML バージョンです。値 2 は n+2 が有効であることを意味し、n は n 番目のフレームのフレーム ヘッダーが露出パラメータを設定することを意味します。 json バージョンのパラメータも同様です。ドキュメントの構成を自分で参照してください。

```text
  <EXP_DELAY index="1" type="struct" size="[1 1]">
         <Normal index="1" type="struct" size="[1 1]">
              <time_delay index="1" type="double" size="[1 1]">
              [2 ]
          </time_delay>
              <gain_delay index="1" type="double" size="[1 1]">
              [2 ]
          </gain_delay>
              <dcg_delay index="1" type="double" size="[1 1]">
              [1 ]
          </dcg_delay>
        </Normal>
        <Hdr index="1" type="struct" size="[1 1]">
           <time_delay index="1" type="double" size="[1 1]">
              [2]
           </time_delay>
           <gain_delay index="1" type="double" size="[1 1]">
              [2]
           </gain_delay>
           <dcg_delay index="1" type="double" size="[1 1]">
              [1]
           </dcg_delay>
        </Hdr>
  </EXP_DELAY>
```

有効なフレームが特定できない場合は、iq ファイルの AE モジュールにテスト用の AecSyncTest ノードがあります。このモジュールの原理は、特定のフレーム数で切り替えられる 2 セットの露出パラメータです。 2 つのパラメーター セットの時間を同じ値に設定し、ゲインを異なる値に設定して、AE ログの MeanLuma 統計値と対応する時間ゲイン パラメーター値を分析できます。

4\。点滅時に時間が安定し、ゲイン値がコールバックされる場合は、ゲインの換算式に問題があるか、センサー自体の直線性が比較的悪い可能性があります。

4.1 変換式はセンサーの変換命令とドライバーの書き込みに関係します。詳細な手順については、センサー情報入力ガイドを参照してください。 AEログ上のタイムゲインをレジスタに換算した値を計算し、ドライバが出力するタイムゲインレジスタの値と比較することで、自分で計算したレジスタの値がプログラムで計算した値と一致しているかどうかを確認できます。矛盾している場合は変換式やドライバを確認する必要があります。問題があるかどうかを確認するため。

4.2 直線性の問題では、生の画像を取得し、画像表示ツールを使用して画像統計を取得することで直線性を確認できます。

4.2.1 時間直線性テスト:

. . フロストガラス付きカバー(薄い紙タオルで交換できます。この機能は、線路領域全体に画像光を均等に作ることです)、それぞれ1にゲイン値を固定し、10ms、20ms、および30msの生のマップをそれぞれ1に取得します(一般的なソフトウェアの統計値は8bit、範囲0~255)、レコードフォーム

b.レンズは完全に黒です。生の画像を取得します。この画像の統計値が黒レベル値です。 (精度要件が高くないため、ここでの時間ゲイン値は必要ありません。あまり誇張しないでください。たとえば、テストのゲインは 1x に設定され、黒レベルの生のマップは 1000x に設定されます。これは統計値に影響を与えるため、お勧めできません)

. . 表では、ステップaで記録された統計値からbの黒レベルを割込み、引き込みされた黒レベルと露光時間の統計値の折れ線グラフを作成します。 直線線か直線に近い場合、直線性はよいと見なすことができます。

注：

1 円 ドライバーにsupported_modesがあります。 設定テーブルには、vts_def(フィールドブランキングを含むデフォルト設定のフレーム長さ)とフレームレートがあります。 露出時間は2つのパラメーターで簡単に変換できます。 フレームレートが30fpsであると仮定すると、vts_defは1200で、フレーム間隔は1s/30fps=33.333msであり、10msに対応する露出動作は10/33.333*1200=360行であり、露出パラメータの設定はCISの露出パラメータを設定する方法を参照します

2\。ステップ a でキャプチャした生画像の統計値は、黒レベルより大きく 180 未満である必要があります。

4.2.2 ゲインの直線性

. . 曇りガラスを覆い、時間値を10msに固定します。 統計値を取得するには、1x 2x 4x 8xなどのゲイン値の生グラフをつかむ(一般的なソフトウェアの統計値は8bit、範囲は0~255)、テーブルを記録します。 統計値が180未満の場合、時間値を調整でき、セクションでテストを行うことができます。

b.レンズは完全に黒です。生の画像を取得します。この画像の統計値が黒レベル値です。 (精度要件が高くないため、ここでの時間ゲイン値は必要ありません。あまり誇張しないでください。たとえば、テストのゲインは 1x に設定され、黒レベルの生のマップは 1000x に設定されます。これは統計値に影響を与えるため、お勧めできません)

値。

. . 表では、ステップaで記録された統計値からbの黒レベルを割込み、引き込みされた黒レベルと露光時間の統計値の折れ線グラフを作成します。 直線線か直線に近い場合、直線性はよいと見なすことができます。

減算された黒レベルとゲインの統計値を示す折れ線グラフ。直線または直線に近い場合、直線性は良好であると考えられます。

注：

1\。ステップ a でキャプチャした生画像の統計値は、黒レベルより大きく 180 未満である必要があります。

2\。特定のゲイン値の線形性に問題があると思われる場合は、このセクションの線形性を個別にテストできます。ゲイン区間全体の線形性をテストする必要はありません。

5\。屋外の日差しが強い場合など、高輝度な環境ではちらつきが発生する場合があります。露出値とレジスタ変換に問題がある可能性があります。たとえば、アプリケーション層は 5 行と考えていますが、レジスタ変換により実際の効果は 4 行になる可能性があります。輝度偏差の列があり、屋外の強い光環境では、列の輝度偏差によりちらつきが発生しやすくなります。ドライバーが正しく実装されているかどうか、センサーマニュアルの露出計算の記述と照らし合わせて注意深く確認する必要があります。

### 19.13 光源での紫色のオーバーフローの問題をトラブルシューティングする方法 {#1913-how-to-troubleshoot-the-problem-of-purple-overflow-at-the-light-source}

1 円 リニアモード

リニア モードでは、光源は紫色になります。センサーのゲイン値が不正な値に設定されており、異常な画像が発生する可能性があります。駆動変換のゲイン値レジスタがセンサのマニュアルに記載されている制限条件を満たしているか確認する必要があります。

. . HDRモード

HDR モードでは、主に次の 2 つの理由が考えられます。

2.1 ショートフレーム画像のオフセットにより、HDR 合成の位置がずれます。この場合、カーネル ログに mipi 関連のエラーがあるかどうかを確認できます。 mipi エラーがない場合は、センサーに設定されている露出パラメータに問題がないかさらに確認します。 HDR センサーには通常、長時間フレーム露光と短時間フレーム露光に対してより多くの制限があります。これらの制限については、センサー情報入力ガイドを参照してください。ドライバがセンサに書き込んだレジスタ値を出力し、センサのマニュアルに記載されている制限条件と比較し、条件を満たさないレジスタ値がないか確認します。

2.2 長フレームと短フレームの露出パラメータの比率が実際の画像の有効比率と一致しません。この場合、2.1を参照して露出パラメータの変換に問題がないか確認してください。さらに一般的な問題は、ほとんどのセンサーには短いフレームの最大露出に制限があることです。センサーの最大露出が 2ms で、iq ファイル内のセンサー情報と AEC パラメーターが最大ショート フレームまたはショート フレームを設定していないと仮定します。最大制限条件は駆動制限より大きく設定されています。たとえば、AEC は 3ms の短いフレーム露出を分解する場合があります。ドライブに設定すると、実際の最大値は 2ms にのみ設定できますが、ドライブは AEC に直接エラーを返さないため、AEC は設定が成功したと判断し、3ms と露出パラメータが TMO モジュールに渡され、合成画像の比率と明るさが不正確になります。短いフレームがマージされる場所は、通常、光源に現れる露出オーバー領域です。つまり、共通の光源は紫です。

したがって、画像光源は紫色となり、AECで分解された露出パラメータが実際にセンサーに設定されている露出パラメータと異なっているかどうかを確認することがポイントとなります。

### 19.14 センサー情報入力ガイド {#1914-sensor-info-filling-guide}

imx290 を例に挙げます。

```text
[imx290]
CISAgainRange=1 31.6
CISDgainRange=1 125.89
```

アナログゲイン（again）のみを使用する場合、明るさが不十分な場合、通常はデジタルゲイン（dgain）を使用して補います。 rk の一般的なアプローチは、dgain と再度混合して発行し、ドライバーによって再び dgain と dgain を分離し、対応するセンサー レジスタに設定することです。

Imx290 のマニュアルでは、ゲイン値の分布について次のように説明されています。

0dB から 30 dB:アナログの利益 30 dB (ステップ ピッチ 0.3dB)

30.3 dBへの72 dB:アナログの利益30dB + 42dBへのデジタル利益(ステップ ピッチ0.3dB)

つまり、やはり 30dB、dgain 42dB

式によると:

```text
db = 20 * log10(gain multiple format)
reg_gain = 20 * log10(gain multiple forma) * 10 / 3
```

複数の単位を再度計算 = 10^(30db/20)=31.6 x

```text
        Dgain = 10^(42db/20) = 125.89 x
CISExtraAgainRange=2 63.2
```

CISExtraAgainRange は、again * dcg 比率の範囲値です。一部のセンサーは HCG/LCG をサポートしています。 HCG は、暗い環境でもより優れた信号対雑音比を得ることができます。ドライバーが関連機能を実装している場合は、対応する変換ゲイン値をここに入力する必要があります。 Imx290 のマニュアルでは、変換効率比の一般的な値が 2 であると説明されています。つまり、2x が再び設定され、HCG モードが設定されている場合、実際のゲイン値は 4x であるため、CISExtraAgainRange=2*[1 31.6]、ドライバーが HCG/LCG を実装していない場合は、デフォルトで入力します [1 1]。

```text
CISIspDgainRange=1 1
```

Isp dgain，現在は使用されていません。デフォルト値を押してください

```text
CISMinFps=10
```

フレームを 5fps にダウングレードする必要があり、センサーが 5fps までのフレームをサポートすると仮定した場合、最小許容フレーム レートも、iq 構成または API を通じてフレームをダウングレードする前に、同期的に 5 に変更する必要があります。

```text
CISTimeRegMin=1
```

リニアモードでは露光ラインの最小単位になります。説明についてはセンサーのマニュアルを参照してください。

```text
CISLinTimeRegMaxFac=1.00 2.00
```

リニアモードでの最大露光ライン、説明についてはセンサーのマニュアルを参照してください。

```text
CISTimeRegOdevity=1 0
```

リニア モードの露光ラインのパリティは、センサーのマニュアルに記載されているように、shs1 を 1 つ増やすことができ、露光ラインも 1 つ増やすことができます。

Imx290 マニュアルには、次のものがあります。 descriptionIntegration 時間 = 1 フレーム期間 - (SHS1 + 1) X(1H 期間)

Rkフレームワークは、現在、Aiqからドライバーにラインタイムで暴露ユニットを送信します。 センサーの部分が半ライン単位の場合、ライン単位に変換する必要があります。 imx290の露出式から、ラインユニットであることがわかります。 上記の式は、露出線の下の再記述されます: time_lines = vts -shs1 - 1

センサーマニュアルのshs1の記述より、制限は1~(vts-2)と同じ1~(1フレームあたりのライン数-2)となっています。

したがって、CISTimeRegMin = vts -shs1 - 1 = vts -（vts-2）- 1 = 1

```text
CISLinTimeRegMaxFac = vts - shs1 - 1 = vts - 1 - 1 = vts - 2
```

Vts は、垂直ブランキングを含むフレーム内の総ライン数です。マニュアルごとに説明が若干異なります。 1 フレーム期間とフレームあたりのライン数はどちらも vts を表します。

```text
CISHdrTimeRegMin=1
```

Hdr 最小露出ライン、説明についてはセンサーのマニュアルを参照してください。

```text
CISHdrTimeRegMax=8 0 0
```

Hdr 最大露出ライン。この変数が増加するのは、一部のセンサーにはショート フレームの最大露光ラインに制限があり、ロング フレーム露光の減少によって増加することはなく、フレーム レートの減少によって増加することもできないためです。 Imx290 はそのようなセンサーです。ソニーの標準構成によれば、ショートフレーム露光ラインの最大数は 8 ラインです。 imx307 DOL ドキュメントには、露出比減少モードについて説明されています。内部構成によると、ショートフレーム露光ラインの最大数は 222 ラインです。 imx290 DOL ドキュメントには説明がありません。詳細についてはソニーにお問い合わせください。サポート。

```text
CISHdrTimeRegOdevity=1.00 0.00
CISHdrTimeRegSumFac=1.00 6.00
```

Sony DOL ドキュメントには次のような説明があります。

![DOL2フレームの設定と露出の式 — オリジナル英語図, PDFページ 222](/docs/rockchip-isp30-vi-driver/assets/en-p222-X957.webp)

*DOL の 2 フレーム設定と露出公式 — オリジナルの英語図、PDF ページ 222*

| アイテム | シンボル | 設定レジスタ | 設定値・条件 |
| --- | --- | --- | --- |
| フレームセット数 | FSC | VMAX | VMAX×2 |
| SEF1のシャッタータイミング | SHS1 | SHS1 | 2つ以上およびRHS1 - 2つ以下 |
| SEF1の読み出しのタイミング | RHS1 | RHS1 | 2n+5 (n = 0, 1, 2 ...) および RHS1 ≤ FSC - BRL × 2 - 21 |
| LEFのシャッタータイミング | SHS2 | SHS2 | RHS1 + 2以上およびFSC - 2以下 |

| アイテム | シンボル | 計算式 | ユニット | 備考 |
| --- | --- | --- | --- | --- |
| LEF露光時間 | t_LEF | FSC - (SHS2 + 1) | H | - |
| SEF1の暴露時間 | t_SEF1 | RHS1 - (SHS1 + 1) | H | - |
| 露出率 | - | t_LEF / t_SEF1 | - | 2つのフレームを組み合わせる |

CISHdrTimeRegMin：

長いフレームの最小露出値は、次の表から計算できます。

長いフレームの露出= FSC-SHS2-1=FSC- (FSC-2) - 1=1

ショートフレームの露出= RHS1-SHS1-1=RHS1-(SHS1-2)-1=1

したがって、HDR での最小露出動作は 1 です。

CISHdrTimeRegOdevity： 表から、shs1 と shs2 には 2n や 2n+1 のような制限がないため、対応するエクスポージャー ラインを 1 つ増やすことができます。

CISHdrTimeRegSumFac：

長尺フレーム露出の合計=(FSC-SHS2-1)+(RHS1-SHS1-1)

SHS2 と SHS1 は、同時に最小値を取得し、長尺フレームと短枠の両方の露出を最大限に活用します。

長尺フレーム露出の合計 =(FSC-(RHS1+2)-1) + (RHS1-2-1)=FSC-6

DOL hdr の 2 フレームの場合、FSC=2vts であるため、長いフレームと短いフレームの最大露出合計は =2vts-6 となります。

つまり、CISHdrTimeRegSumFac=[2 6]ですが、計算の便宜上、Sony の DOL hdr ドライバーは vts によってアップロードされた aec として FSC を使用します。つまり、アップロードされた vts は実際には 2 倍になっているため、CISHdrTimeRegSumFac= [1 6]

```text
CISTimeRegUnEqualEn=1
```

ロングフレームとショートフレームの時間を等しくできるかどうかですが、imx290 ショートフレームの制限により、いかなる状況でも等しくすることはできません。

```text
CISHdrGainIndSetEn=1
```

ロング フレームとショート フレームのゲインを同じに設定する必要があるかどうか。1 は異なる値に設定できることを意味し、0 はロング フレームとショート フレームのゲインが同じである必要があることを意味します。詳細についてはセンサーの説明を参照してください。一部のセンサーはロング フレームとショート フレームのレジスターのセットを共有し、一部のセンサーはロング フレームとショート フレームで異なるゲインを持ちます。ただし、設計上の理由から、2 セットのレジスタは同じ値に設定する必要があります。分解が正確であることを明らかにするには、このパラメータを正確に入力する必要があります。

注:

imx290 は FPGC PFGC_1 値の設定に注意を払う必要があります。, DOL ドキュメントには特定の説明があります。.

```text
FullResolution=1920x1080
GainRange=1 2 20 20 1 0 20 2 4 10 0 1 20 40 4 8 5 -20 1 40 60 8 16 2.5 -40 1 60 80 16 32 1.25 -60 1 80 100 32 64 0.625 -80 1 100 120 64 128 0.3125 -100 1 120 140 128 256 0.15625 -120 1 140 160 256 512 0.078125 -140 1 160 180 512 1024 0.0390625 -160 1 180 200
IsLinear=0
```

Rk プラットフォームは、倍数でのゲイン値設定と sony db モードでのゲイン値設定をサポートしています。 0 は db が使用されることを意味します。 db メソッドを imx290 に直接使用することも、上記の GainRange 分解式を使用することもできます。結局のところ、GainRange 分解式にはわずかな誤差が生じます。非線形曲線は複数の線形曲線に分解されます。

```text
NonLinear=DB_MODE
PatternMode=RGGB
TimeFactor=0 0 1 0.5
```

時間分解式。この式を保持することをお勧めします。計算が式を満たさない場合、センサー ドライバーが変換を行います。

```text
hdr_dcg_ratio=2
normal_dcg_ratio=2
```

DCG 比率については上で説明しました

```text
SensorFlip=0
```

デフォルトのミラー フリップ状態、ビット 0 ミラー、ビット 1 フリップ

## 20. . 付録 A CIS ドライバー V4L2 コントロール リスト {#20-appendix-a-cis-driver-v4l2-controls-list}

<!-- Source: English PDF p224, table unit 1960 -->

| CID | 説明 |
| --- | --- |
| V4L2_CID_VBLANK | 縦型ブランク。 イメージデータが生成されていないフレームの後にアイドル期間。 垂直型ブランキングの単位はラインです。 各線には、同じサブデバイスでV4L2_CID_PIXEL_RATE制御によって定義されるピクセルレートで画像幅と水平型を長さに並べます。 |
| V4L2_CID_HBLANK | 水平ブランキング。画像データの各ラインの後の、画像データが生成されないアイドル期間。水平ブランキングの単位はピクセルです。 |
| V4L2_CID_EXPOSURE | カメラセンサーの露光時間を決定します。露光時間はフレーム間隔によって制限されます。 |
| V4L2_CID_ANALOGUE_GAIN | アナログ ゲインは、ピクセル マトリクス内のすべての色成分に影響を与えるゲインです。ゲイン演算は、A/D 変換の前にアナログ領域で実行されます。 |
| V4L2_CID_PIXEL_RATE | サブデベロッパのソースパッド内のピクセルレート。 読み専用で、単位はピクセル/秒です。 旧 mipi バス:pixel_rate = link_freq * 2 * nr_of_lanes/bits_per_sample |
| V4L2_CID_LINK_FREQ | データバスの頻度。 ピクセル配列のメディアバスピクセルコード、バスタイプ(クロックサイクル/サンプル)と組み合わせて、データバス周波数はピクセル配列(またはデバイスがイメージセンサーではない場合、他の場所で)のピクセルレート(V4L2_CID_PIXEL_RATE)を定義します。 フレームレートはピクセルクロック、画像幅、高さ、水平および垂直ブランクから計算できます。 ピクセルレート制御はピクセル配列を含むサブデバ以外の場所で定義できますが、フレームレートはその情報から取得できません。 これはピクセル配列のみで、垂直と水平の空白情報が正確であると仮定できるためです。ピクセル配列では他の空白は許可されていません。 目的の水平および縦の空白を選ぶことによってフレーム率の選択は行なわれます。 この制御の単位はHzです。 |

## 21. . 付録B MEDIA_BUS_FMTのテーブル {#21-appendix-b-media_bus_fmt-table}

<!-- Source: English PDF p225, table unit 1962 -->

| CISセンサータイプ | センサー出力フォーマット |
| --- | --- |
| バイエル RAW | MEDIA_BUS_FMT_SBGGR10_1X10 MEDIA_BUS_FMT_SRGGB10_1X10 MEDIA_BUS_FMT_SGBRG10_1X10 MEDIA_BUS_FMT_SGRBG10_1X10 MEDIA_BUS_FMT_SRGGB12_1X12 MEDIA_BUS_FMT_SBGGR12_1X12 MEDIA_BUS_FMT_SGBRG12_1X12 MEDIA_BUS_FMT_SGRBG12_1X12 MEDIA_BUS_FMT_SRGGB8_1X8 MEDIA_BUS_FMT_SBGGR8_1X8 MEDIA_BUS_FMT_SGBRG8_1X8 MEDIA_BUS_FMT_SGRBG8_1X8 |
| YUV | MEDIA_BUS_FMT_YUYV8_2X8 MEDIA_BUS_FMT_YVYU8_2X8 MEDIA_BUS_FMT_UYVY8_2X8 MEDIA_BUS_FMT_VYUY8_2X8 MEDIA_BUS_FMT_YUYV10_2X10 MEDIA_BUS_FMT_YVYU10_2X10 MEDIA_BUS_FMT_UYVY10_2X10 MEDIA_BUS_FMT_VYUY10_2X10 MEDIA_BUS_FMT_YUYV12_2X12 MEDIA_BUS_FMT_YVYU12_2X12 MEDIA_BUS_FMT_UYVY12_2X12 MEDIA_BUS_FMT_VYUY12_2X12 |
| Y (白黒) のみが生の白黒センサーです | MEDIA_BUS_FMT_Y8_1X8 MEDIA_BUS_FMT_Y10_1X10 MEDIA_BUS_FMT_Y12_1X12 |

## 22. . 付録CIS参照ドライバリスト {#22-appendix-c-cis-reference-driver-list}

<!-- English PDF p226; continuation p227 follows. -->

| CISインターフェース | 出力タイプ | フレーム/フィールド | リファレンスドライバー |
| --- | --- | --- | --- |
| MIPI | バイエル RAW | フレーム | 0.3M: ov7750.c, gc0403.c 0.9M jx_h62.c 1.2M ov9750.c jx-h65.c 2M ov2685.c ov2680.c ov2735.c ov02g10.c ov02b10.c gc2385.c gc2355.c gc2053.c sc2232.c sc2239.c スカッシュ223a sc210iot.c sp250a.c 4M gc4c33.c jx_k04.c os04c10.c sc401ai.c 5M ov5695.c ov5648.c ov5670.c gc5024.c gc5025.c gc5035.c hm5040.c sc5239.c hynix_hi556.c 8M ov8858.c |

<!-- Source: English PDF p227, table unit 1973 -->

| CISデータインターフェース | CIS 出力データ型 | フレーム/フィールド | 参照ドライブ |
| --- | --- | --- | --- |
|  |  |  | os08a10.c os08a20.c sc8220 imx378.c imx317.c imx219.c gc8034.c hynix_hi846.c s5kgm1sp.c s5k4h7yx.c 13M ov13850.c ov13b10.c imx258.c ov12d2q.c |
| MIPI | ベイヤー生HDR | フレーム | 2M imx307.c imx327.c imx462.c gc2093.c ov02k10 ov2718.c sc200ai.c sc2310.c jx-f37.c 4M ov4689.c os04a10.c imx347.c imx464.c sc4238.c 5M imx335.c os05a20.c sc500ai.c 8M imx334.c imx415.c |
| MIPI | YUV | フレーム | 2M gc2145.c |

<!-- Source: English PDF p228, table unit 1974 -->

| CISデータインターフェース | CIS 出力データ型 | フレーム/フィールド | 参照ドライブ |
| --- | --- | --- | --- |
| MIPI | RAW帯域幅 | フレーム | 0.3M ov7251.c 1M ov9281.c 1.3M sc132gs.c |
| MIPI | YUV | フィールド | tc35874x.c |
| ITU.BT601 | バイエル RAW |  | 2M imx323.c ar0230.c |
| ITU.BT601 | YUV |  | 0.3M gc0329.c gc0312.c gc032a.c 2M gc2145.c gc2155.c gc2035.c bf3925.c |
| ITU.BT601 | RAW帯域幅 |  | 0.3M sc031gs.c 1.3M sc032gs.c |
| ITU.BT656 | バイエル RAW |  | 2M imx323(対応可能) |

## 23. . 付録D VCMのドライバーのicの参照のドライバーのリスト {#23-appendix-d-vcm-driver-ic-reference-driver-list}

| リファレンスドライバー |
| --- |
| vm149c.c |
| dw9714.c |
| dw9718.c |
| fp5510.c |
| gt9760s.c |
| fp5501.c (ステップモーター) |
| mp6507.c (ステップモーター) |
| ms41908.c (ステップモーター) |

## 24. . 付録Eフラッシュライトドライバーicリファレンスドライバリスト {#24-appendix-e-flash-light-driver-ic-reference-driver-list}

| リファレンスドライバー |
| --- |
| sgm3784.c |
| leds-rgb13h.c (GPIO 制御) |

{% endraw %}
