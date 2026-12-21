---
title: RockchipRK3588S2データシート:仕様、ピン、電気限界
description: RockchipRK3588S2データシート:仕様、ピン、電気限界 — Rev1.2
excerpt: RockchipRK3588S2データシート:仕様、ピン、電気限界
translation_key: 217-rockchip-rk3588s2-datasheet
slug: 217-rockchip-rk3588s2-datasheet
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588S2
- データシート
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3588S2データシート:仕様、ピン、電気限界

このArmSoMプラットフォームのリファレンスは、ボードの互換性の要求ではなく、RK3588S2チップを記述しています。 正確なデバイス、回路図、パワーレール、BSP を確認します。 数値と性能データはRockchip参照材料であり、ArmSoMハードウェアテストは行いません。 SDK やカーネルのバージョンを指定しない

出典:英語RK3588S2 Rev1.2、2024-12-12、およびRev1.0、2023-11-01、各35ページ、それぞれCN/ENディレクトリ。 Rev1.2は一次的であり、全ての数字は英語の原点です。

## 1.1 {#11}

RK3588S2 ARMベースのPC、エッジコンピューティングデバイス、パーソナルモバイルインターネットデバイスなどのデジタルマルチメディアアプリケーション向けの低電力、高性能プロセッサです。 NEONコプロセッサーで、それぞれ4コアと4コアのCortex-A76コアを統合します。 ハードウェアエンジンは、要求の厳しいアプリケーションを加速します。 ビデオ解読はH.265および VP9 8K@30fpsの8K@60fps、H.264、および AV1 4K@60fpsで H.264とH.265エンコーディングは、8K@30fpsをサポートしています。高品質のJPEGエンコーディング/デコードと専用の画像のプリプロセスとポスト処理も統合されています。 3D GPUはOpenGLES 1.1、2.0、3.2、OpenCLを2.2、Vulkan 1.2まで対応しています。 MMU を搭載した専用の 2D エンジンで、ディスプレイ操作を加速します。 ハードウェアベースのISPは、最大48メガピクセルをサポートし、HDR、3A、LCS、3DNR、2DNR、シャープニング、デヘイズ、魚眼補正、ガンマ補正を加速します。 NPUは混合されたサポートします INT4/INT8/INT16/FP16 業務と業務 6 TOPS ;TensorFlow、MXNet、PyTorch、Caffeのモデルを変換することができます。 4チャンネルの外部メモリインターフェースがサポート LPDDR4/LPDDR4X/LPDDR5/LPDDR5X 帯域幅の要求。 包括的な周辺インターフェースセットは、フレキシブルなアプリケーションをサポートします。

## 1.2.1 {#121}

マイクロプロセッサ。 4 ARM Cortex-A76 MPCore と 4 ARM Cortex-A55 MPCore アプリケーションプロセッサーは、高性能、低電力、キャッシュを組み合わせます。 DSU(DynamIQ共有ユニット)は、DynamiIQクラスタ用のL3メモリシステム、制御ロジック、外部インタフェースが含まれています。 ARMv8-A の命令セットは媒体/信号処理および ARMv8 の暗号の延長のための ARM ネオン高度 SIMD を含む十分に、実装されます; TrustZone は支えられます。 各 A76 は 64KB L1 命令、64KB L1 データおよび 512KB L2 のキャッシュがあります; 各 A55 に 32KB L1 命令、32KB L1 データおよび 128KB L2 のキャッシュがあります。 コアは、3MB L3 を 8 個分に分けて共有します。 独立した電力ドメインは、内部電源スイッチをサポートし、外部に制御されたオン/オフ動作を異なるアプリケーション向けにサポートします。 PD_CPU_0 / 2/3は、それぞれA55コア1/2 / 3 / 4、PD_CPU_4/5/6/7からA76コア1/2 / 3 / 4に対応します。 それぞれNEON、FPUおよびL1 / L2命令/データキャッシュが含まれます。 DVFS:A76_0+A76_1、A76_2+A76_3、およびDSU+Cortex-A55を支える3つの別々の電圧ドメイン。

## 1.2.2 {#122}

メモリ組織。 SPI、eMMC または SD/MMC を介してオンチップブートROMブートをブートし、USB OTG を介してシステムコードをダウンロードします。 共有メモリはVD_LOGIC、VD_PMUのPMU SRAMで低電力アプリケーションを提供しています。 外部の動的メモリは、JEDEC LPDDR4/LPDDR4X/LPDDR5/LPDDR5X、4つの16ビットチャネルと、2つのランク/チップがチャネルごとに選択し、32GBまでの総アドレス空間まで対応します。 SDRAMは、パワーダウンと自己リフレッシュをサポートします。 eMMCインターフェイスはJEDEC eMMC 5.1/5.0と完全に従います、および4.51およびより前のと後方互換です;HS400、HS200、DDR50およびレガシーモードは1 -、4または8ビットバスを使用します。 SD/MMCは4ビット バスとSD3.0およびMMC 4.51を支えます。 FSPI は、シリアルフラッシュから1～2～4ビットバスと2チップ選択でデータを転送します。

## 1.2.3 {#123}

システムコンポーネント。 3つのCortex-M0 MCUsは統合されます:VD_PMUに16KBのcache+16KB TCM、VD_NPUに16KBのcache+64KB TCMがあり、PD_CENTERに32KB TCMがあります。 プログラマブル・割込みコントローラーは、CPU GIC IRQ ラインを PMU_M0 および DDR_M0 に接続します。JTAG デバッグ・コントローラーは統合されます。 CRUは18 PLLと1つの24MHzのオシレーターの入力と時計を生成し、個々のコンポーネントをゲートし、グローバルおよび個々のソフトウェアのリセットをサポートしています。 PMUは周波数調整、自動クロックの格子および力ドメイン切換え、複数の波源、10の別々の電圧ドメインおよび45ソフトウェア転換可能な電力ドメインを使用して構成できる操作モードを提供します。 安全かつ18個の無担保タイマーが64ビットカウンター、割込み操作、フリーランス/ユーザー定義カウントおよび読み取り可能な作業状態のそれぞれ12個あります。 16 PWM (PWM0–PWM15) サポート中断、プログラム可能なバスクロックの先行は、さらに分割、32ビットタイマー/カウンター、キャプチャ、連続/ワンショットおよび参照モードおよび可変的なデューティ波形によって続きます。 PWM3/7/11/15は赤外線のために最大限に活用されます。 5つの watchdog は CPU/MCU に機能します。各 32 ビットのカウンターは、プリセット値がゼロにカウントされます。 タイムアウトは、ソフトウェアがそれをクリアされていない場合は、直ちにまたは最初の中断をリセットし、その後、第二のタイムアウトにリセットします。 割込みコントローラは12 PPIと480 SPIのソースと16ソフトウェアトリガー割り込みを受け付けています。固定偏光は、SPIとPPIの低レベルのための高レベルであり、ソフトウェアプログラム可能な優先度は、ソースごとに優先されます。 3つのマイクロコードプログラム化されたDMACsはリンクリストの散布者/gatherおよび記憶に記憶に、記憶にperipheralおよび周辺記憶に移動を支えます。 それぞれに8つのチャネル、32の周辺ハードウェア要求、1チャンネルのプログラム可能なセキュリティを備えた2つの中断された出力およびTrustZoneがあります。 2つの暗号エンジンはLLI DMAを支えます;ハードウェアパッドを入れられたSHA-1、SHA-256/224のSHA-512/384、MD5およびSM3;SHA-1/SHA-256/SHA-512/MD5/SM3を使用してハードウェアパッドを入れられたHMAC;AES-128/192/256暗号化/復号; AES および SM4 モード ECB/CBC/OFB/CFB/CTR/CTS/CCM/GCM/CBC-MAC/CMAC; ECB/CBC/OFB/CFB のDES/TDES; RSA/ECC/SM2 PKA 操作は 4096 ビットまで及び無作為に生成します。 セキュリティには、すべてのDDRタイプ、セキュアOTP/debug/DFT/OS、および非CPUマスター向けのソフトウェア選択可能なセキュア/非セキュリティモードのキーラダー、スクランブルが含まれています。 一部のスレーブは、安全なマスターのみを受け入れます。他のプログラムは、プログラムされたクラスのいずれかを受け入れます。 共有SRAMの一部が安全です。 外部DDRは、各マスターがプログラム可能なアクセスで16地域に分割します。 3つのメールボックスは、CPUとMCUを接続します。それぞれに、データワード、コマンドワードレジスタ、割込みフラグを組み合わせる4つの要素が含まれています。 入居者数を32台に表示するソフトウェアロックレジスタがあります。 ハードウェアはGZIP、LZ4(一般およびレガシーフレームフォーマット)、DEFLATEおよびZLIBを分解し、LZ4 Hash32を検証し、悪意のあるメモリ破壊を防ぐため、分解された出力サイズを制限します。

## 1.2.4 {#124}

映像コーデック リアルタイムの解読はMPEG-1/2/4、H.263、H.264、H.265、VC-1、VP9、VP8、MVCおよびAV1を、埋め込まれたMMUおよびより低い決断の並列の多重チャネルの解読支えます。 ソースマーカー2を含む、ソースプロファイル、レベル、解像度、およびレートを保持する次の機能タプル。 H.265/H.264リアルタイムエンコーディングは、最大8K@30fpsと並列マルチチャネル動作をサポートし、低解像度で動作します。

| リファレンス | フォーマット | 解像度 |  |
| --- | --- | --- | --- |
| H.264 AVC/MVC Main10 L6.0の特長 | 日経BP社(株) | 7680x4320 | ② |
| VP9のプロフィール0/2 L6.1 | 日経BP社(60fps) | 7680x4320 |  |
| H.265 HEVC/MVC Main10 L6.1 の特長 | 日経BP社(60fps) | 7680x4320 |  |
| AVS2のプロフィール0/2 L10.2.6 | 日経BP社(60fps) | 7680x4320 |  |
| AV1の主要なプロフィール8/10bit L5.3 | フォーマル・ファイバ・ジャパン(FPS) | 3840x2160 |  |
| MPEG-2 MPの特長 | 1080p@60fps | 1920x1088 |  |
| MPEG-1 MPの特長 | 1080p@60fps | 1920x1088 |  |
| VC-1 AP レベル 3 | 1080p@60fps | 1920x1088 |  |
| VP8バージョン2 | 1080p@60fps | 1920x1088 |  |

## 1.2.5 {#125}

JPEGコード エンコーダは、ベースラインシーケンシャルDCT、サイズ96x96–8192x8192(67Mピクセル)、最大90万画素/秒、4エンコーダユニットを使用します。 解読は48x48–65536x65536、YUV400/YUV411/YUV420/YUV422/YUV440/YUV444およびMJPEGの1080P@280fpsまでの1080,000,000ピクセル/s.を受け入れます。 ソースは、デコーダー見出しの下に「4つのエンコーダユニット」と述べています。 つまり、言葉遣いは、無声で修正されていない、ソースの矛盾として保持されます。

## 1.2.6 {#126}

神経処理ユニット。 6 TOPSまでのアクセラレータが届きます。 3つのNPUコアは、それぞれ3つ、つまり2つ、あるいは独立して動作する。 対応する演算は整数 4/8/16、float16、Bfloat16、tf32 です。 内部バッファリングは384KBx3です。 複数のタスクとシナリオが並列で実行されます。 サポートされているフレームワークには、TensorFlow、Caffe、Tflite、Pytorch、Onnx NN、Android NN が含まれます。 別の電圧ドメインが1つでDVFSをサポートしています。

## 1.2.7 {#127}

グラフィックエンジン。 ARM Mali-G610 MP4 3DエンジンはOpenGLES 1.1/2.0/3.2、OpenCL 2.2およびVulkan 1.2をサポートしています。 4つのシェーダーコアは階層タイルを共有します。 MMUと4x256KB L2キャッシュが含まれています。 組み込みMCUと別のDVFS電圧ドメインのValhall、AFBC 1.3、シリアル線デバッグを使用します。 2DエンジンはARGB/RGB888/RGB565/YUV420/YUV422/BPPを受け入れ、ARGB/RGB888/RGB565/YUV420/YUV422;最高の源/destinationのサイズは8192x8192/4096x4096です。 ブロック転送、透明度、勾配/パターンフィリング、グローバルおよびピクセルアルファ(色とアルファチャネル別)、フェーディング、任意の非整数のスケーリングを1/8から8まで回転0/90/180/270度、X/Y回転でミラーリング、ROP2 / ROP3 / ROP4と4k / 64k / 64kページMMUをサポートしています。 画像処理プロセッサーは、UV交換とUV交換による平面/セミプランYUV420/YUV422を出力します。 半平面YUV420/YUV422とUV交換とタイルモードを出力します。 ダウンサンプル YUV422 から YUV420; までの移動画像を 1920x1080 およびデインターレースまで処理します。

## 1.2.8 {#128}

ビデオ入力。 1つのMIPI DPHY/CPHYコンボPHYは、DPHY1.2を4レーンでサポートしています。 5Gbps /レーンまたはCPHY1.1で3つのトリオスで2.5Gsps /trio。 4つのCSI DPHY1.2インターフェイスはそれぞれ2車線を提供します。5Gbps/lane;組は4車線に結合します。 カメラの組み合わせ: 1 つの DCPHY と 4 つの 2 レーン CSI DPHY は 5 つのカメラをサポートし、1 つの DCPHY プラス 2 つの 4 レーン CSI DPHY は 3 つをサポートしています。 1つの標準8/10/12/16ビットDVPは構成可能なpixel_clk/hsync/vsyncの極性と、BT.601/BT.656/BT.1120まで、150MHz、BT.601/BT.656/BT.1120を受け入れます。

## 1.2.9 {#129}

イメージ信号プロセッサ。 VICAPは、BT601 / BT656 / BT1120と6つのMIPI CSI / DSIインターフェイスをそれぞれ4つのIDまでサポートしています。 CSIフォーマットRAW8/10/12/14およびYUV422。 HDR仮想チャンネル、識別コード、ラインカウンターモード。 ISP0/1までのRAWパススルー。 デュアルISP、32M 6528x4898@30、または16M 4672x3504@30と1つのISPで最大入力は48M 8064x6048@15です。 処理には3Aの統計(AE/ヒストグラム、AF、AWB)、FPN固定パターン騒音除去、BLCの黒レベル補正、DPCC静的/動的欠陥ピクセル - 膀胱補正、PDAF相変異オートフォーカス、LSCレンズシェーディング、Bayer-2DNR空間/Bayer-3DNRの一時的な生の消毒、CACクロマチック - 補正、 3フレームHDRのmerging、DRCの動的範囲の圧縮/トンのマッピング、GIC緑のimbalanceの訂正、クロム処理の訂正、CCM/CSM色のマトリックスおよびRGB2YUVの出力ガンマの訂正、自動解凍/効果の強化、顧客3DLUTパレット、横だけLDCHレンズ排出の訂正、YUV-2DNRの空間のdenoising、 シャープニングと境界フィルタリング、CMSKプライバシーマスク、ローカルGAIN、ISPは複数のセンサーで再利用します。 Fisheyeの訂正はラスターYUV422SP/YUV422I/YUV420SPを受け入れ、同じラスターのフォーマットかFBCE YUV422SP/YUV420SPを出力します。 格子密度は16x8か32x16の4までの減少の要因です128x128–4095x4095、bicubic Yおよびbilinear Cの補間。

## 1.2.10 {#1210}

インターフェイスを表示します。 1つのHDMI / eDP TXコンボインターフェースは1 / x2 / x4をサポートしていますが、HDMIとeDPは同じインターフェイスで同時に動作することはできません。 HDMI FRL レート:3/6/8/10/12Gbps; eDP:1.62/2.7/5.4Gbps。 HDMIは7680x4320@60Hz、eDP 4K@60Hzに達します。 HDMIは10ビット、DSC1.2aおよびHDCP2.3までのRGB/YUVを支えます;eDPはRGB/YCbCr4:4/YCbCr4:2、部品ごとの8/10ビットおよびHDCP1.3を支えます。 HDMI タイミングは CTA-861 に従うべきです; 標準外タイミングのために、HSYNC/HBP/HFP は 4 つのピクセルに合わせるべきです。 1つのDP TX1.4aインターフェイスはUSB3.1 Gen1とサポート1/2/4車線、1.62/2.7/5.4/8.1Gbpsのシリアライズ、10ビットまでの7680x4320@30Hz、RGB/YUV、SST、タイプC DPのアルト モードおよびHDCP2.3/1.3.と結合します。 CTA-861のタイミングを追って、標準外HSYNC/HBP/HFPミニマは16ピクセルです。 2つのMIPIインターフェイスはDPHY2.0を4レーンで支えます 4.5Gbps/laneかCPHY1.1まで3つのtriosと4K@60Hzの左右の二重表示モード、RGB 10ビットおよびDSC1.1/1.2aまでのRGB。 HSYNC/HBP/HFP のミニマは 4 つのピクセルです; HTOTAL/HACTIVE は 4 つのピクセルに合わせなければなりません; HSYNC/HBP/HFP はまた 4 つのピクセルに合わせるべきです(この最後の推薦の綴りの HYSNC を)。 BT.1120出力は1920x1080@60Hzおよび150MHzまで支えます。 BT.1120は、RGBを最大8bit対応しています。

## 1.2.11 {#1211}

ビデオ出力プロセッサ。 最高の出力:ビデオ ポート0 7680x4320@60Hz;ポート1およびポート2各4096x4320@60Hz;ポート3 2048x1080@60Hz。 クラスタ0/1/2/3 各サポート4096x4320の入出力、AFBCD、RGB/YUV/YUYVの4–1/4および回転をスケーリング。 ESMART0/1/2/3 各サポート4096x4320の入出力、RGB/YUV/YUYVのスケール8–1/8および4地域。 オーバーレイは、RGBまたはYUVで最大8層(クラスター+4つのESMART)を組み合わせます。 後処理はHDR10/HLG、HDR2SDR/SDR2HDRおよび3D-LUT/P2I/CSC/BCSH/DITHER/CABC/GAMMA/COLORBARを支えます。 書き込みバックは、ARGB8888 / RGB888 / RGB565 / YUV420を1920x1080まで使用しています。 VOP タイミングは、HACTIVE を 4 ピクセルに合わせる必要があります。 分割モードでは、MIPIデュアルチャンネルモードまたはYUV420、POST HSYNC / HBP / HFPは2ピクセルに合わせなければなりません。 MIPI DSCのビデオ モードはPST HSYNC/HBP/HFPを少なくとも16ピクセルおよびDSC_SYS_CTRL HSYNC/HBP/HFPを少なくとも8ピクセル要求します。

## 1.2.12 {#1212}

オーディオインターフェイス。 I2S0/I2S1は8 TXおよび8 RXチャネルまでのサポートをします。 両方とも16-32ビット解像度、192kHz、ソフトウェア選択可能なマスター/スレーブ、I2Sノーマル/左/右調整、PCM初期/late1/late2/late3およびTDMノーマル、ハーフサイクル/ワンサイクル/ 2サイクル左シフトまたは右シフト。 I2S/PCM/TDMは同時に動作しません。 I2S2/I2S3 各サポート2 TXと2 RXチャンネル、16-32ビット、192kHz、プログラム可能なマスター/スレーブ、同じ3 I2Sと4 PCMフォーマット; I2SとPCMは同時に実行できません。 SPDIF0/1は1つの32ビットの場所に2つの16ビットのサンプルを、出力バイフェーズのステレオ、32ビット 緩衝で左/右に16–31ビット データ、移動の線形PCM 16/20/24ビットおよびサポート非線形PCMを詰めます。 PDM0/1は、最大8チャンネル、16～24ビット解像度、192kHzおよびマスターがモードを受信します。 デジタル オーディオ コーデックには、DAC チャネルとボリューム制御ごとの 3 つの混合モード、16 ビット サンプリング、I2S/PCM マスター/スレーブ、2 つのデジタル DAC チャネルと 2 つのデジタル DAC チャネルがあります。 VADはI2S/PDMの音声データを読み込み、振幅を検出し、マイクロホン配列データを保存し、組み合わせたレベルの中断をサポートします。

## 1.2.13 {#1213}

接続性。 SDIOは4ビットバスでSDIO3.0をサポートしています。 10/100/1000MbpsおよびRMIIの1つのGMACサポートRGMIIは10/100Mbps、完全か半二重で支えます。 USB3.1 Gen1 (USB3.2 Gen1 と USB3.0 に相当) は、5Gbps に達する。 1 つの OTG インターフェイス、USB3OTG_0 は、DP TX と結合します; 1 つのホスト インターフェイス、USB3OTG_2 は、PIPE PHY2 と結合します。 コンプライアンス:USB3.0リビジョン1.0、USB2.0を除くUSB3OTG_2、xHCI1.1。 転送には、ストリーム、中断、および非連続で制御、バルクが含まれます。同時入力/出力がサポートされています。 記述子キャッシュとデータプリフェッチは、高レイテンシシステムの性能を向上させます。 USB3OTG_2 と USB3.1 U0/U1/U2/U3 を除く、電源管理は USB2.0 LPM をサポートしています。 デバイス機能により、最大10 INおよび6 OUTエンドポイント、制御エンドポイント0を含む各カウントが提供されます。最大16の転送リソース、1つのエンドポイントまで。アプリケーション/USBセット構成モードの柔軟なエンドポイント構成。ハードウェアERDYとバースト処理。自動コントローラーデータの動きによるストリームベースのバルクエンドポイント。データのバッファを使用してインスタンス化エンドポイント; バッファインフルエンザをサポートした柔軟な記述子、バッファインフルエンザモード、複数の転送、 同時/制御転送と散乱バッファリング。 xHCIホストは、最大64デバイス、1つのストラクター、USB2.0ポートを除く1つのUSB3OTG_2、1つのスーパースピードポートと標準/オープンソースxHCI /クラスドライバをサポートしています。 DRDの特徴は静的な装置/ホスト操作およびIDベースのUSB3.1/USB2.0 OTG A/B操作;USB3OTG_2はUSB3.1 Gen1だけを支えます。 SRP、HNP、RSPはサポートしていません。 USB2.0 PHYは電池充満検出を支えます;USB3OTG_0サポート タイプC/DPのAltモード;USB3OTG_2 PHYはPCIe/SATAを共有します。 2つのUSB2.0ホストはUSB2.0に、サポート高/フル/低速480/12/1.5MbpsおよびEHCI1.0/OHCI1.0a従います。 2つのコンボのPIPE PHYsサポートPCIe2.1/SATA3.0/USB3.1のコントローラー:PHY0はSATAかPCIe2.1を選びます;PHY2はSATA、PCIe2.1またはUSB3.1 Gen1を選びます。 各PCIe2.1インターフェイスは5Gbpsで1レーンを、PCI Express Base2.1に続いてRoot Complexだけを支えます。 各SATAインターフェイスに1つの6Gbpsの港が、eSATAを支え、シリアルATA3.1/AHCI1.3.1に従います。 5つのSPIコントローラー(SPI0–SPI4)は提供されます;2つの破片選択の出力およびソフトウェア選択可能なシリアルマスター/スレーブは支えられます。 Nine I2C マスター I2C0-I2C8 サポート 7/10 ビットのアドレス指定およびプログラム可能な時計 100kbit/s 標準モードか 400kbit/s の最高モード。 それぞれ10 UARTs UART0–UART9にそれぞれ別の64バイトTX/RX FIFOs、5/6/7/8ビットは/受諾、標準的な開始/停止/parityの4MbpsおよびすべてのUARTsの自動流れ制御のための選択可能な入力クロックを送信します。

## 1.2.14 {#1214}

その他の機能。 複数のGPIOグループが、すべてのGPIO、レベル/エッジのトリガー、構成可能なレベルの極性、上昇/落下/ブースエッジのサポートを中断し、選択可能な弱プルアップ/プルダウンと駆動強度。 TS-ADCは、ユーザー定義と自動モードをサポートしています。 ユーザ定義モードでは、start_of_conversionはソフトウェア制御やハードウェア生成が完全に行われます。 自動モードはプログラム可能な高/低警報中断のしきい値およびシステム保存の温度を提供します。 セブンTS-ADCチャンネルは、独自に構成可能な温度基準を持っています。範囲は、-40-125°C、解像度1°Cです。 SARADCは12ビット解像度で1MS/s、6つのシングルエンド入力まで対応しています。 OTPは、32Kbitを4kアドレス空間非保護(ソース用語保持)で提供しています。 セキュアモードは、読み書きやプログラムの単語マスクをサポートしています。プログラミングは32ビットで、ほとんどの16ワードで読みます。読み込み/プログラムのステータスは読みやすく、失敗したプログラムのアドレスが記録されます。 パッケージ: FCCSP1253L、ボディ17mm x 17mmの球の直径0.26mmのピッチ0.4mm。

## 1.3 ブロック図 {#13-block-diagram}

![1-1. . ブロック図(英語オリジナル)](/docs/rockchip-rk3588s2-datasheet/images/figure-1-1.webp)

1-1. . ブロック図(英語オリジナル)

追加図ラベル:1MB共有メモリ、6 PVTMブロック、SPDIFブロック2個、システムレジスタ、組み込みSRAM、ROM、OTP。 図は、SD3.0/MMC4.5 をラベル付けし、§1.2.2 は MMC4.51 を指定します。 これらのラベルは区別し続けます。

## 2. . パッケージ情報 {#2-package-information}

### 2.1 注文 {#21-ordering}

RK3588S2およびRK3588S2-DVはRoHS対応のFCCSP1253Lの塗布プロセッサ、皿による900pcsです。 DV 部分は、Dolby Vision と Dolby Audio をサポートしています。この区別は、他の variant の互換性保証ではありません。

### 2.2 注目のトップ {#22-top-marking}

Rockchipは、ブランドを識別します。 RKXXXX チップ; ABC サブコントラクター; XXXXXX ダイロット; DEFG 日付コード; NXXXXXX FXX OSAT サブロット。 ドットはピン1 を識別します。 伝説がDEFGを呼び出しながら、写真は日付位置でYWWを表示します。

![2-1. インフォメーション パッケージマーク(英語オリジナル)](/docs/rockchip-rk3588s2-datasheet/images/figure-2-1.webp)

2-1. インフォメーション パッケージマーク(英語オリジナル)

![2-2. . パッケージマーク(英語オリジナル)](/docs/rockchip-rk3588s2-datasheet/images/figure-2-2.webp)

2-2. . パッケージマーク(英語オリジナル)

### 2.3 寸法 {#23-dimensions}

Source 図2-4 は、下と側ビューの 2 回使用しています。ファイル名は区別します。 値はmmとインチで保存されます。

![2-3. . パッケージトップビュー(英語オリジナル)](/docs/rockchip-rk3588s2-datasheet/images/figure-2-3.webp)

2-3. . パッケージトップビュー(英語オリジナル)

![2-4-ボトム。 パッケージの最下図(英語オリジナル)。](/docs/rockchip-rk3588s2-datasheet/images/figure-2-4-bottom.webp)

2-4-ボトム。 パッケージの最下図(英語オリジナル)。

![2-4-side. (片側) パッケージ側ビュー(英語オリジナル)](/docs/rockchip-rk3588s2-datasheet/images/figure-2-4-side.webp)

2-4-side. (片側) パッケージ側ビュー(英語オリジナル)

![2-5. . パッケージ寸法(英語オリジナル)](/docs/rockchip-rk3588s2-datasheet/images/figure-2-5.webp)

2-5. . パッケージ寸法(英語オリジナル)

| シンボル | mm 分 | mm ノム | mm 最高 | インチ 分 | インチ ノム | インチマックス |
| --- | --- | --- | --- | --- | --- | --- |
| A | 1.163 | 1.240 | 1.317 | 0.046 | 0.049 | 0.052 |
| A1 | 0.120 | 0.170 | 0.220 | 0.005 | 0.007 | 0.009 |
| A2 | 1.012 | 1.070 | 1.128 | 0.040 | 0.042 | 0.044 |
| A3 | 0.570 | 0.600 | 0.630 | 0.022 | 0.024 | 0.025 |
| c | 0.420 | 0.470 | 0.520 | 0.017 | 0.019 | 0.020 |
| D | 16.900 | 17.000 | 17.100 | 0.665 | 0.669 | 0.673 |
| E | 16.900 | 17.000 | 17.100 | 0.665 | 0.669 | 0.673 |
| D1 | — | 16.400 | — | — | 0.646 | — |
| E1 | — | 16.400 | — | — | 0.646 | — |
| e | — | 0.400 | — | — | 0.016 | — |
| b | 0.210 | 0.260 | 0.310 | 0.008 | 0.010 | 0.012 |
| aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa を する |  | 0.100 |  |  | 0.004 |  |
| カートン |  | 0.150 |  |  | 0.006 |  |
| ドッディ |  | 0.130 |  |  | 0.005 |  |
| イー |  | 0.150 |  |  | 0.006 |  |
| ふりがな |  | 0.050 |  |  | 0.002 |  |
| MD/ME |  | 42/42 |  |  |  |  |

### 2.4～2.5 湿気と仕上げ {#2425-moisture-and-finish}

湿気の感受性: MSL3。 鉛の終わり/球材料:SnAgCu。

### 2.6 ピンリスト {#26-pin-list}

All1253パッケージピンは続きます。 ラップされた信号名が再結合されます。接尾辞と代替関数名は変更されません。

| ピン名 | ピン | ピン名 | ピン |
| --- | --- | --- | --- |
| VSS_1 | A1 | AVSS_98 | AY9 |
| VSS_2 | A2 | DDR_CH0_DQS0N_B | B1 |
| DDR_CH1_DQS1P_C | A3 | DDR_CH0_DQS0P_B | B2 |
| DDR_CH1_DQS1N_C | A4 | VSS_4 | B3 |
| DDR_CH1_ZQ_C | A5 | VSS_5 | B5 |
| DDR_CH1_WCK1N_C | A6 | DDR_CH1_WCK1P_C | B6 |
| DDR_CH1_A3_C | A7 | DDR_CH1_A6_C | B7 |
| DDR_CH1_DQS0P_C | A9 | VSS_6 | B8 |
| DDR_CH1_A4_C | A10 | DDR_CH1_DQS0N_C | B9 |
| DDR_CH1_DQ10_C | A12 | VSS_7 | B10 |
| DDR_CH1_LP4/4X_CKE1/LP5_CS1_C | A13 | VSS_8 | B11 |
| DDR_CH1_A5_C | A15 | DDR_CH1_DQ9_C | B12 |
| DDR_CH1_DQ14_C | A16 | DDR_CH1_RESET_C | B13 |
| DDR_CH1_LP4/4X_CKE0/LP5_CS0_C | A18 | VSS_9 | B14 |
| DDR_CH1_LP4/4X_CS1_C | A19 | DDR_CH1_LP4/4X_CS0_C | B15 |
| DDR_CH1_DQ2_C | A20 | DDR_CH1_DQ15_C | B16 |
| DDR_CH1_A1_C | A21 | VSS_10 | B17 |
| DDR_CH1_LP4/4X_CS1_D | A23 | DDR_CH1_A0_C | B18 |
| DDR_CH1_DQ0_D | A24 | VSS_11 | B19 |
| DDR_CH1_A0_D | A26 | DDR_CH1_DQ0_C | B20 |
| DDR_CH1_A1_D | A27 | VSS_12 | B21 |
| DDR_CH1_DQ3_D | A28 | DDR_CH1_A2_C | B22 |
| DDR_CH1_A2_D | A30 | VSS_13 | B23 |
| DDR_CH1_LP4/4X_CKE1/LP5_CS1_D | A31 | DDR_CH1_DQ2_D | B24 |
| DDR_CH1_DQ15_D | A32 | DDR_CH1_RESET_D | B25 |
| DDR_CH1_A6_D | A33 | VSS_14 | B26 |
| DDR_CH1_LP4/4X_CKE0/LP5_CS0_D | A35 | VSS_15 | B27 |
| DDR_CH1_A3_D | A36 | DDR_CH1_DQ5_D | B28 |
| DDR_CH1_WCK1P_D | A37 | VSS_16 | B29 |
| DDR_CH1_A5_D | A38 | DDR_CH1_LP4/4X_CS0_D | B30 |
| DDR_CH1_WCK0N_D | A39 | VSS_17 | B31 |
| DDR_CH1_ZQ_D | A40 | DDR_CH1_DQ12_D | B32 |
| DDR_CH1_DQS0N_D | A41 | DDR_CH1_A4_D | B33 |
| VSS_3 | A42 | VSS_18 | B34 |
| DDR_CH0_CKB_A | AA1 | VSS_19 | B35 |
| DDR_CH0_CK_A | AA2 | VSS_20 | B36 |
| VSS_296 | AA3 | DDR_CH1_WCK1N_D | B37 |
| DDR_CH0_DQ1_B | AA5 | VSS_21 | B38 |
| VSS_297 | AA6 | DDR_CH1_WCK0P_D | B39 |
| VSS_298 | AA7 | VSS_22 | B40 |
| VSS_299 | AA8 | DDR_CH1_DQS0P_D | B41 |
| VSS_300 | AA9 | VSS_23 | B42 |
| VSS_301 | AA10 | HDMI_TX0_SBDP/EDP_TX0_AUXP | BA1 |
| VSS_302 | AA11 | HDMI_TX0_D3P/EDP_TX0_D3P | BA2 |
| VSS_303 | AA12 | AVSS_116 | BA3 |
| DDR_CH0_PLL_AVSS | AA14 | HDMI_TX0_D0N/EDP_TX0_D0N | BA4 |
| VSS_304 | AA19 | HDMI_TX0_D1P/EDP_TX0_D1P | BA5 |
| VSS_305 | AA22 | AVSS_117 | BA6 |
| VSS_306 | AA23 | HDMI_TX0_D2N/EDP_TX0_D2N | BA7 |
| PLL_AVSS | AA26 | TYPEC0_SBU1/DP0_AUXP | BA8 |
| VDD_CPU_LIT_MEM_1 | AA28 | AVSS_118 | BA9 |
| VDD_CPU_LIT_MEM_2 | AA29 | TYPEC0_SSRX1N/DP0_TX0N | BA10 |
| VDD_CPU_LIT_MEM_3 | AA30 | TYPEC0_SSTX1N/DP0_TX1N | BA11 |
| VSS_307 | AA31 | AVSS_119 | BA12 |
| VSS_308 | AA37 | TYPEC0_SSRX2N/DP0_TX2N | BA13 |
| VSS_309 | AA38 | TYPEC0_SSTX2N/DP0_TX3N | BA14 |
| VSS_310 | AA39 | AVSS_120 | BA15 |
| VSS_311 | AA40 | MIPI_DPHY1_TX_D0N/MIPI_CPHY1_TX_TRIO0_A | BA16 |
| EMMC_D2/FSPI_D2_M0/GPIO2_D2_u | AA41 | MIPI_DPHY1_TX_D1P/MIPI_CPHY1_TX_TRIO1_A | BA17 |
| EMMC_D3/FSPI_D3_M0/GPIO2_D3_u | AA42 | AVSS_121 | BA18 |
| VSS_312 | AB2 | MIPI_DPHY1_TX_CLKN/MIPI_CPHY1_TX_TRIO1_B | BA19 |
| DDR_CH0_DQ3_A | AB3 | MIPI_DPHY1_TX_D2P/MIPI_CPHY1_TX_TRIO2_B | BA20 |
| DDR_CH0_DQ1_A | AB4 | AVSS_122 | BA21 |
| DDR_CH0_DQ4_A | AB5 | MIPI_DPHY1_TX_D3N/MIPI_CPHY1_TX_TRIO2_C | BA22 |
| VSS_313 | AB6 | MIPI_DPHY1_RX_D0P/MIPI_CPHY1_RX_TRIO0_B | BA23 |
| VSS_314 | AB9 | AVSS_123 | BA24 |
| VSS_315 | AB10 | MIPI_DPHY1_RX_D1N/MIPI_CPHY1_RX_TRIO0_C | BA25 |
| VSS_316 | AB11 | MIPI_DPHY1_RX_CLKP/MIPI_CPHY1_RX_TRIO1_C | BA26 |
| VSS_317 | AB12 | AVSS_124 | BA27 |
| DDR_CH0_PLL_DVDD | AB14 | MIPI_DPHY1_RX_D2N/MIPI_CPHY1_RX_TRIO2_A | BA28 |
| VSS_318 | AB19 | MIPI_DPHY1_RX_D3P/NO_USE | BA29 |
| VSS_319 | AB20 | AVSS_125 | BA30 |
| VSS_320 | AB21 | MIPI_DPHY0_TX_D0N/MIPI_CPHY0_TX_TRIO0_A | BA31 |
| VSS_321 | AB22 | MIPI_DPHY0_TX_D1P/MIPI_CPHY0_TX_TRIO1_A | BA32 |
| VSS_322 | AB23 | AVSS_126 | BA33 |
| VSS_323 | AB24 | MIPI_DPHY0_TX_CLKN/MIPI_CPHY0_TX_TRIO1_B | BA34 |
| PLL_AVDD1V8 | AB25 | MIPI_DPHY0_TX_D2P/MIPI_CPHY0_TX_TRIO2_B | BA35 |
| VDD_CPU_LIT_1 | AB31 | AVSS_127 | BA36 |
| VSS_324 | AB32 | MIPI_DPHY0_TX_D3N/MIPI_CPHY0_TX_TRIO2_C | BA37 |
| VSS_325 | AB33 | MIPI_CSI0_D0P | BA38 |
| VSS_326 | AB34 | MIPI_CSI0_D1P | BA40 |
| EMMCIO_1V8_1 | AB35 | MIPI_CSI0_CLK0N | BA41 |
| VSS_327 | AB36 | MIPI_CSI0_D2N | BA42 |
| VSS_328 | AB37 | AVSS_128 | BB1 |
| VSS_329 | AB38 | HDMI_TX0_D3N/EDP_TX0_D3N | BB2 |
| VSS_330 | AB39 | HDMI_TX0_D0P/EDP_TX0_D0P | BB4 |
| VSS_331 | AB40 | HDMI_TX0_D1N/EDP_TX0_D1N | BB5 |
| EMMC_CLKOUT/GPIO2_A1_d | AB41 | HDMI_TX0_D2P/EDP_TX0_D2P | BB7 |
| EMMC_D4/I2C1_SCL_M3/UART5_RX_M2/GPIO2_D4_u | AB42 | TYPEC0_SBU2/DP0_AUXN | BB8 |
| DDR_CH0_LP4/4X_CS1_A | AC1 | TYPEC0_SSRX1P/DP0_TX0P | BB10 |
| DDR_CH0_A1_A | AC2 | TYPEC0_SSTX1P/DP0_TX1P | BB11 |
| VSS_332 | AC3 | TYPEC0_SSRX2P/DP0_TX2P | BB13 |
| VSS_333 | AC4 | TYPEC0_SSTX2P/DP0_TX3P | BB14 |
| VSS_334 | AC5 | MIPI_DPHY1_TX_D0P/MIPI_CPHY1_TX_TRIO0_B | BB16 |
| VSS_335 | AC6 | MIPI_DPHY1_TX_D1N/MIPI_CPHY1_TX_TRIO0_C | BB17 |
| VDD_VDENC_6 | AC16 | MIPI_DPHY1_TX_CLKP/MIPI_CPHY1_TX_TRIO1_C | BB19 |
| VSS_336 | AC17 | MIPI_DPHY1_TX_D2N/MIPI_CPHY1_TX_TRIO2_A | BB20 |
| VSS_337 | AC18 | MIPI_DPHY1_TX_D3P/NO_USE | BB22 |
| VSS_338 | AC22 | MIPI_DPHY1_RX_D0N/MIPI_CPHY1_RX_TRIO0_A | BB23 |
| VSS_339 | AC23 | MIPI_DPHY1_RX_D1P/MIPI_CPHY1_RX_TRIO1_A | BB25 |
| VSS_340 | AC24 | MIPI_DPHY1_RX_CLKN/MIPI_CPHY1_RX_TRIO1_B | BB26 |
| VSS_341 | AC25 | MIPI_DPHY1_RX_D2P/MIPI_CPHY1_RX_TRIO2_B | BB28 |
| VSS_342 | AC26 | MIPI_DPHY1_RX_D3N/MIPI_CPHY1_RX_TRIO2_C | BB29 |
| VDD_CPU_LIT_2 | AC27 | MIPI_DPHY0_TX_D0P/MIPI_CPHY0_TX_TRIO0_B | BB31 |
| VDD_CPU_LIT_3 | AC28 | MIPI_DPHY0_TX_D1N/MIPI_CPHY0_TX_TRIO0_C | BB32 |
| VDD_CPU_LIT_4 | AC29 | MIPI_DPHY0_TX_CLKP/MIPI_CPHY0_TX_TRIO1_C | BB34 |
| VDD_CPU_LIT_5 | AC30 | MIPI_DPHY0_TX_D2N/MIPI_CPHY0_TX_TRIO2_A | BB35 |
| VDD_CPU_LIT_6 | AC31 | MIPI_DPHY0_TX_D3P/NO_USE | BB37 |
| VCCIO5_1 | AC33 | MIPI_CSI0_D0N | BB38 |
| VCCIO5_2 | AC34 | MIPI_CSI0_CLK0P | BB41 |
| EMMCIO_1V8_2 | AC35 | AVSS_129 | BB42 |
| SPI2_CS1_M2/I2C1_SCL_M1/UART0_RX_M1/GPIO0_B0_z | AC37 | DDR_CH0_ZQ_B | C1 |
| SDMMC_DET/GPIO0_A4_u | AC38 | VSS_24 | C2 |
| TSADC_SHUT_ORG/TSADC_SHUT/GPIO0_A1_z | AC39 | DDR_CH0_WCK0N_B | C3 |
| EMMC_DATA_STROBE/I2C2_SDA_M2/UART5_CTSN_M1/GPIO2_A2_d | AC40 | DDR_CH0_WCK0P_B | C4 |
| VSS_343 | AC41 | VSS_25 | C6 |
| DDR_CH0_LP4/4X_CKE1/LP5_CS1_A | AD1 | VSS_26 | C7 |
| VSS_344 | AD2 | DDR_CH1_WCK0P_C | C8 |
| VSS_345 | AD3 | VSS_27 | C9 |
| VSS_346 | AD5 | DDR_CH1_DQ11_C | C10 |
| VSS_347 | AD6 | VSS_28 | C11 |
| VSS_348 | AD8 | VSS_29 | C12 |
| VSS_349 | AD9 | DDR_CH1_DQ12_C | C13 |
| VSS_350 | AD10 | VSS_30 | C14 |
| VSS_351 | AD11 | VSS_31 | C15 |
| VSS_352 | AD12 | DDR_CH1_DQ5_C | C16 |
| VSS_353 | AD13 | DDR_CH1_DQ4_C | C17 |
| VSS_354 | AD14 | VSS_32 | C18 |
| VDD_VDENC_7 | AD15 | VSS_33 | C19 |
| VSS_355 | AD19 | VSS_34 | C20 |
| VSS_356 | AD20 | DDR_CH1_CK_C | C21 |
| VSS_357 | AD22 | VSS_35 | C22 |
| VSS_358 | AD23 | DDR_CH1_CK_D | C23 |
| VSS_359 | AD24 | VSS_36 | C24 |
| VSS_360 | AD25 | DDR_CH1_DQ1_D | C25 |
| VDD_CPU_LIT_7 | AD26 | VSS_37 | C26 |
| VDD_CPU_LIT_8 | AD27 | DDR_CH1_DQ6_D | C27 |
| CLK32K_IN/CLK32K_OUT0/GPIO0_B2_u | AD38 | VSS_38 | C28 |
| PMIC_SLEEP2/GPIO0_A3_d | AD39 | DDR_CH1_DQ7_D | C29 |
| EMMC_RSTN/I2C2_SCL_M2/UART5_RTSN_M1/GPIO2_A3_d | AD40 | VSS_39 | C30 |
| EMMC_D6/FSPI_CS0N_M0/GPIO2_D6_u | AD41 | DDR_CH1_DQ14_D | C32 |
| EMMC_D5/I2C1_SDA_M3/UART5_TX_M2/GPIO2_D5_u | AD42 | DDR_CH1_DM1_D | C33 |
| DDR_CH0_DM0_A | AE1 | DDR_CH1_DQ13_D | C34 |
| DDR_CH0_DQ6_A | AE2 | VSS_40 | C35 |
| DDR_CH0_DQ5_A | AE5 | DDR_CH1_DQS1N_D | C36 |
| VSS_361 | AE6 | VSS_41 | C37 |
| VSS_362 | AE7 | VSS_42 | C39 |
| VSS_363 | AE8 | AVSS_1 | C41 |
| VSS_364 | AE9 | PCIE20_2_RXN/SATA30_2_RXN/USB30_SSRXN | C42 |
| VSS_365 | AE10 | DDR_CH0_A3_B | D2 |
| VSS_366 | AE11 | VSS_43 | D3 |
| VSS_367 | AE12 | VSS_44 | D4 |
| VSS_368 | AE13 | VSS_45 | D7 |
| VSS_369 | AE14 | DDR_CH1_WCK0N_C | D8 |
| VSS_370 | AE15 | DDR_CH1_DQ8_C | D10 |
| VSS_371 | AE16 | VSS_46 | D11 |
| VSS_372 | AE19 | DDR_CH1_DM1_C | D13 |
| VSS_373 | AE20 | VSS_47 | D14 |
| VSS_374 | AE22 | VSS_48 | D15 |
| VSS_375 | AE23 | DDR_CH1_DQ7_C | D16 |
| VSS_376 | AE24 | DDR_CH1_DQ6_C | D17 |
| VSS_377 | AE25 | VSS_49 | D18 |
| VSS_378 | AE26 | VSS_50 | D19 |
| VDD_CPU_LIT_9 | AE27 | DDR_CH1_CKB_C | D21 |
| VSS_379 | AE38 | VSS_51 | D22 |
| VSS_380 | AE39 | DDR_CH1_CKB_D | D23 |
| VSS_381 | AE40 | DDR_CH1_DQ4_D | D25 |
| EMMC_D7/FSPI_CS1N_M0/GPIO2_D7_u | AE41 | VSS_52 | D26 |
| EMMC_CMD/FSPI_CLK_M0/GPIO2_A0_u | AE42 | DDR_CH1_DM0_D | D27 |
| DDR_CH0_A2_A | AF1 | DDR_CH1_DQ9_D | D29 |
| VSS_382 | AF2 | VSS_53 | D30 |
| DDR_CH0_DQ7_A | AF3 | VSS_54 | D31 |
| DDR_CH0_DQ14_A | AF4 | VSS_55 | D32 |
| DDR_CH0_DQ15_A | AF5 | DDR_CH1_DQ8_D | D34 |
| VSS_383 | AF6 | DDR_CH1_DQS1P_D | D36 |
| VSS_384 | AF7 | VOP_POST_EMPTY/I2C4_SDA_M3/UART6_RTSN_M1/PWM0_M2/SPI4_CLK_M2/GPIO1_A2_d | D38 |
| VSS_385 | AF8 | SPI2_CLK_M0/GPIO1_A6_d | D39 |
| VSS_386 | AF9 | UART7_TX_M2/SPI0_CS1_M2/GPIO1_B5_u | D40 |
| VSS_387 | AF10 | PCIE20_2_TXN/SATA30_2_TXN/USB30_SSTXN | D41 |
| VDD_LOGIC_5 | AF12 | PCIE20_2_RXP/SATA30_2_RXP/USB30_SSRXP | D42 |
| VDD_LOGIC_6 | AF13 | DDR_CH0_A4_B | E1 |
| VSS_388 | AF16 | VSS_56 | E2 |
| VSS_389 | AF17 | DDR_CH0_WCK1P_B | E3 |
| VSS_390 | AF19 | DDR_CH0_WCK1N_B | E4 |
| VSS_391 | AF20 | VSS_57 | E5 |
| VSS_392 | AF21 | VSS_58 | E6 |
| VSS_393 | AF26 | VSS_59 | E8 |
| VSS_394 | AF27 | VSS_60 | E9 |
| VSS_395 | AF28 | VSS_61 | E10 |
| VSS_396 | AF29 | VSS_62 | E12 |
| VSS_397 | AF30 | DDR_CH1_DQ13_C | E13 |
| VSS_398 | AF31 | VSS_63 | E16 |
| VSS_399 | AF32 | DDR_CH1_DM0_C | E17 |
| VSS_400 | AF33 | VSS_64 | E18 |
| VSS_401 | AF34 | VSS_65 | E19 |
| RESERVED | AF35 | DDR_CH1_DQ1_C | E20 |
| VCCIO5_1V8 | AF36 | VSS_66 | E21 |
| VSS_402 | AF37 | VSS_67 | E23 |
| VSS_403 | AF38 | VSS_68 | E25 |
| VSS_404 | AF39 | VSS_69 | E27 |
| VSS_405 | AF40 | DDR_CH1_DQ10_D | E29 |
| VSS_406 | AF41 | VSS_70 | E30 |
| DDR_CH0_RESET_A | AG1 | VSS_71 | E31 |
| DDR_CH0_A5_A | AG2 | DDR_CH1_DQ11_D | E32 |
| VSS_407 | AG3 | VSS_72 | E33 |
| VSS_408 | AG4 | VSS_73 | E34 |
| VSS_409 | AG5 | VSS_74 | E37 |
| VSS_410 | AG6 | VSS_75 | E38 |
| VSS_411 | AG7 | VSS_76 | E39 |
| VSS_412 | AG8 | AVSS_2 | E40 |
| VSS_413 | AG15 | PCIE20_2_TXP/SATA30_2_TXP/USB30_SSTXP | E41 |
| VSS_414 | AG16 | DDR_CH0_LP4/4X_CKE1/LP5_CS1_B | F1 |
| VSS_415 | AG17 | VSS_77 | F2 |
| VSS_416 | AG18 | VSS_78 | F3 |
| VSS_417 | AG19 | VSS_79 | F4 |
| VSS_418 | AG20 | VSS_80 | F8 |
| VSS_419 | AG21 | VSS_81 | F9 |
| VSS_420 | AG22 | VSS_82 | F10 |
| VSS_421 | AG23 | VSS_83 | F13 |
| VSS_422 | AG24 | VSS_84 | F14 |
| VSS_423 | AG25 | VSS_85 | F15 |
| VSS_424 | AG28 | VSS_86 | F16 |
| VSS_425 | AG29 | VSS_87 | F19 |
| VSS_426 | AG31 | DDR_CH1_DQ3_C | F20 |
| VSS_427 | AG32 | VSS_88 | F21 |
| VSS_428 | AG33 | VSS_89 | F23 |
| VSS_429 | AG34 | VSS_90 | F29 |
| VSS_430 | AG35 | VSS_91 | F31 |
| PMIC_SLEEP4/GPIO0_C2_d | AG36 | VSS_92 | F33 |
| LITCPU_AVS/SPI3_CLK_M2/GPIO0_D3_u | AG37 | VSS_93 | F34 |
| I2S1_SDI0_M1/GPU_AVS/UART0_TX_M0/I2C4_SCL_M2/PWM4_M0/GPIO0_C5_u | AG38 | VSS_94 | F35 |
| I2S1_SDI3_M1/PDM0_SDI1_M1/I2C6_SCL_M0/UART1_CTSN_M2/PWM7_IR_M0/SPI3_MISO_M2/GPIO0_D0_d | AG39 | VSS_95 | F36 |
| VSS_431 | AG40 | MIPI_CAMERA2_CLK_M0/SPDIF1_TX_M0/SATA2_ACT_LED_M1/I2C5_SDA_M3/UART1_RX_M1/PWM13_M2/GPIO1_B7_u | F37 |
| I2S1_SDO1_M1/I2C0_SDA_M2/UART1_RX_M2/SPI3_MOSI_M2/GPIO0_D2_u | AG41 | VSS_96 | F38 |
| PMIC_SLEEP6/PDM0_SDI3_M1/GPIO0_D6_d | AG42 | VSS_97 | F39 |
| VSS_432 | AH2 | AVSS_3 | F40 |
| VSS_433 | AH3 | PCIE20_2_REFCLKP | F41 |
| VSS_435 | AH5 | PCIE20_2_REFCLKN | F42 |
| VSS_436 | AH7 | DDR_CH0_DM1_B | G2 |
| VSS_437 | AH8 | VSS_98 | G3 |
| VSS_438 | AH9 | DDR_CH0_DQ10_B | G4 |
| VSS_439 | AH10 | DDR_CH0_DQ8_B | G5 |
| VDD_LOGIC_7 | AH11 | VSS_99 | G6 |
| VDD_LOGIC_8 | AH12 | VSS_100 | G8 |
| VDD_LOGIC_9 | AH13 | VSS_101 | G9 |
| VDD_LOGIC_10 | AH14 | VSS_102 | G10 |
| VDD_LOGIC_11 | AH15 | VSS_103 | G12 |
| VSS_440 | AH16 | VSS_104 | G20 |
| VSS_441 | AH17 | VSS_105 | G21 |
| VDD_GPU_1 | AH18 | VSS_106 | G22 |
| VDD_GPU_2 | AH19 | DDR_CH1_VDDQ_CKE | G24 |
| VDD_GPU_3 | AH20 | VSS_107 | G25 |
| VDD_GPU_4 | AH21 | VSS_108 | G26 |
| VDD_LOGIC_12 | AH23 | VCCIO4_1V8_1 | G27 |
| VDD_LOGIC_13 | AH24 | VCCIO4_1V8_2 | G28 |
| VDD_NPU_MEM_1 | AH25 | VSS_109 | G29 |
| VDD_NPU_MEM_2 | AH26 | VCCIO4 | G31 |
| VSS_442 | AH28 | PCIE20_SATA30_0_AVDD_1V8 | G34 |
| VSS_443 | AH29 | AVSS_4 | G36 |
| VSS_444 | AH36 | SPI2_MISO_M0/GPIO1_A4_d | G37 |
| TSADC_TEST_OUT_TS | AH37 | MIPI_CAMERA4_CLK_M0/I2C8_SDA_M2/UART1_CTSN_M1/PWM15_IR_M3/GPIO1_D7_u | G38 |
| PMIC_SLEEP5/GPIO0_C3_d | AH38 | PDM1_SDI2_M1/SPI0_MISO_M2/GPIO1_B1_d | G39 |
| I2S1_MCLK_M1/JTAG_TCK_M2/I2C1_SCL_M0/UART2_TX_M0/PCIE20X1_1_CLKREQN_M0/GPIO0_B5_d | AH39 | PCIE20X1_1_CLKREQN_M2/DP0_HPDIN_M2/I2C2_SDA_M4/UART6_RX_M1/SPI4_MISO_M2/GPIO1_A0_d | G40 |
| VSS_434 | AH4 | AVSS_5 | G41 |
| I2S1_SCLK_TX_M1/JTAG_TMS_M2/I2C1_SDA_M0/UART2_RX_M0/PCIE20X1_1_WAKEN_M0/GPIO0_B6_d | AH40 | DDR_CH0_A6_B | H1 |
| I2S1_SDO0_M1/CPU_BIG0_AVS/I2C0_SCL_M2/UART0_CTSN/UART1_TX_M2/SPI0_CS0_M0/HDMI_TX0_CEC_M1/GPIO0_D1_u | AH41 | DDR_CH0_LP4/4X_CKE0/LP5_CS0_B | H2 |
| I2S1_SDI1_M1/NPU_AVS/UART0_RTSN/PWM5_M1/SPI0_CLK_M0/SATA_CP_POD/GPIO0_C6_u | AH42 | VSS_110 | H3 |
| DDR_CH0_DQ2_A | AJ1 | VSS_111 | H4 |
| DDR_CH0_DQ0_A | AJ2 | VSS_112 | H5 |
| DDR_CH0_DQ12_A | AJ3 | VSS_113 | H6 |
| VSS_445 | AJ5 | VSS_114 | H11 |
| DDR_CH0_DQ11_A | AJ6 | VSS_115 | H12 |
| VSS_446 | AJ7 | DDR_CH1_VDDQ_1 | H14 |
| VSS_447 | AJ8 | DDR_CH1_VDDQ_2 | H15 |
| VSS_448 | AJ9 | DDR_CH1_VDDQ_3 | H16 |
| VSS_449 | AJ10 | DDR_CH1_VDDQ_4 | H18 |
| VSS_450 | AJ11 | DDR_CH1_VDDQ_5 | H20 |
| VSS_451 | AJ12 | VSS_116 | H22 |
| VDD_LOGIC_14 | AJ15 | DDR_CH1_VDDQ_CK | H24 |
| VSS_452 | AJ16 | VSS_117 | H25 |
| VDD_GPU_MEM_1 | AJ18 | VDD_LOGIC_1 | H27 |
| VDD_GPU_5 | AJ19 | VSS_118 | H29 |
| VDD_GPU_6 | AJ20 | VCCIO1_1V8 | H31 |
| VDD_GPU_7 | AJ21 | PCIE20_SATA30_USB30_2_AVDD_1V8 | H34 |
| VDD_NPU_MEM_3 | AJ25 | PCIE20_SATA30_0_AVDD_0V85 | H36 |
| VSS_453 | AJ26 | AVSS_6 | H37 |
| VSS_454 | AJ27 | PDM1_SDI0_M1/PCIE20X1_1_PERSTN_M2/PWM3_IR_M3/SPI2_CS0_M0/GPIO1_A7_u | H38 |
| VSS_455 | AJ28 | PDM1_SDI1_M1/SPI2_CS1_M0/GPIO1_B0_u | H39 |
| VSS_456 | AJ29 | AVSS_7 | H40 |
| VSS_457 | AJ30 | PCIE20_0_TXP/SATA30_0_TXP | H41 |
| VDD_LOGIC_15 | AJ31 | PCIE20_0_TXN/SATA30_0_TXN | H42 |
| VDD_LOGIC_16 | AJ32 | DDR_CH0_LP4/4X_CS0_B | J1 |
| VCCIO6_1V8 | AJ34 | VSS_119 | J2 |
| VSS_458 | AJ35 | DDR_CH0_DQ9_B | J3 |
| PMU_0V75_1 | AJ36 | DDR_CH0_DQ11_B | J4 |
| PMU_0V75_2 | AJ37 | DDR_CH0_DQ14_B | J5 |
| VSS_459 | AJ38 | VSS_120 | J6 |
| VSS_460 | AJ39 | VSS_121 | J7 |
| VSS_461 | AJ40 | VSS_122 | J8 |
| VSS_462 | AJ41 | VSS_123 | J9 |
| DDR_CH0_LP4/4X_CKE0/LP5_CS0_A | AK1 | VSS_124 | J10 |
| VSS_463 | AK2 | VSS_125 | J12 |
| DDR_CH0_DQ13_A | AK3 | VSS_126 | J14 |
| DDR_CH0_DM1_A | AK4 | VSS_127 | J15 |
| DDR_CH0_DQ8_A | AK5 | VSS_128 | J16 |
| VSS_464 | AK6 | DDR_CH1_VDD_1 | J18 |
| VSS_465 | AK7 | DDR_CH1_VDD_MIF_1 | J20 |
| NC | AK9 | VSS_129 | J22 |
| VCCIO2 | AK10 | VSS_130 | J24 |
| VCCIO2_1V8 | AK11 | VSS_131 | J26 |
| HDMI/eDP_TX0_VDD_IO_1V8 | AK12 | VDD_LOGIC_2 | J27 |
| VDD_LOGIC_17 | AK15 | VSS_132 | J29 |
| VSS_466 | AK16 | VSS_133 | J30 |
| VDD_GPU_MEM_2 | AK18 | VSS_134 | J31 |
| VDD_GPU_8 | AK21 | PCIE20_SATA30_USB30_2_AVDD_0V85 | J36 |
| VSS_467 | AK22 | AVSS_8 | J38 |
| VDD_NPU_MEM_4 | AK25 | AVSS_9 | J39 |
| VSS_468 | AK26 | AVSS_10 | J40 |
| VDD_NPU_1 | AK27 | PCIE20_0_RXN/SATA30_0_RXN | J41 |
| VDD_NPU_2 | AK28 | PCIE20_0_RXP/SATA30_0_RXP | J42 |
| VDD_NPU_3 | AK29 | DDR_CH0_DQS1P_B | K1 |
| VSS_469 | AK30 | DDR_CH0_DQS1N_B | K2 |
| I2S1_LRCK_TX_M1/PWM0_M0/I2C2_SCL_M0/SPI0_CS1_M0/PCIE20X1_1_PERSTN_M0/GPIO0_B7_d | AK39 | VSS_135 | K3 |
| VSS_470 | AK40 | VSS_136 | K6 |
| MIPI_CSI1_D1P | AK41 | VSS_137 | K7 |
| MIPI_CSI1_D1N | AK42 | DDR_CH0_VDDQ_CK_1 | K9 |
| DDR_CH0_A3_A | AL2 | VSS_138 | K10 |
| VSS_471 | AL3 | VSS_139 | K11 |
| VSS_472 | AL4 | VSS_140 | K12 |
| VSS_473 | AL5 | VSS_141 | K14 |
| HDMI/eDP_TX0_VDD_CMN_1V8 | AL14 | VSS_142 | K17 |
| AVSS_24 | AL15 | DDR_CH1_VDD_2 | K18 |
| VSS_474 | AL16 | DDR_CH1_VDD_MIF_2 | K20 |
| VDD_GPU_MEM_3 | AL18 | VSS_143 | K22 |
| VDD_GPU_9 | AL21 | VSS_144 | K23 |
| VSS_475 | AL22 | VSS_145 | K25 |
| VDD_NPU_4 | AL28 | VSS_146 | K26 |
| VDD_NPU_5 | AL29 | VDD_CPU_BIG0_MEM_1 | K27 |
| VDD_NPU_6 | AL30 | VDD_CPU_BIG0_MEM_2 | K28 |
| VDD_LOGIC_18 | AL31 | VDD_CPU_BIG0_MEM_3 | K29 |
| VCCIO6_1 | AL33 | VDD_CPU_BIG0_MEM_4 | K30 |
| VSS_476 | AL35 | VSS_147 | K31 |
| I2S1_LRCK_RX_M1/PDM0_CLK1_M1/PWM2_M0/UART0_RX_M0/I2C4_SDA_M2/DP0_HPDIN_M1/GPIO0_C4_d | AL38 | VSS_148 | K32 |
| I2S1_SDO2_M1/PDM0_SDI2_M1/PWM3_IR_M0/I2C1_SCL_M2/HDMI_TX0_SDA_M1/SPI3_CS0_M2/SATA_CPDET/GPIO0_D4_u | AL39 | VSS_149 | K33 |
| I2S1_SDI2_M1/PDM0_SDI0_M1/I2C6_SDA_M0/UART1_RTSN_M2/PWM6_M0/SPI0_MISO_M0/GPIO0_C7_d | AL40 | AVSS_11 | K34 |
| MIPI_CSI1_D0N | AL41 | AVSS_12 | K35 |
| MIPI_CSI1_D0P | AL42 | AVSS_13 | K36 |
| DDR_CH0_ZQ_A | AM1 | AVSS_14 | K37 |
| DDR_CH0_A6_A | AM2 | AVSS_15 | K38 |
| VSS_477 | AM4 | AVSS_16 | K39 |
| VSS_478 | AM5 | AVSS_17 | K40 |
| HDMI/eDP_TX0_VDD_0V75_1 | AM13 | PCIE20_0_REFCLKN | K41 |
| AVSS_25 | AM14 | DDR_CH0_A5_B | L1 |
| AVSS_26 | AM15 | VSS_150 | L2 |
| VSS_479 | AM16 | VSS_151 | L3 |
| VSS_480 | AM17 | VSS_152 | L5 |
| VDD_GPU_10 | AM21 | VSS_153 | L6 |
| VDD_GPU_11 | AM22 | DDR_CH0_VDDQ_CK_2 | L9 |
| VSS_481 | AM23 | VSS_154 | L10 |
| VSS_482 | AM25 | VSS_155 | L11 |
| VSS_483 | AM27 | VSS_156 | L12 |
| VDD_NPU_7 | AM30 | VSS_157 | L14 |
| VSS_484 | AM31 | DDR_CH1_PLL_AVDD1V8 | L15 |
| VSS_485 | AM32 | DDR_CH1_VDD_3 | L18 |
| VCCIO6_2 | AM33 | DDR_CH1_VDD_MIF_3 | L20 |
| MIPI_CSI0_AVCC1V8 | AM35 | VSS_158 | L22 |
| MIPI_CSI0_AVCC0V75 | AM37 | VSS_159 | L23 |
| PMIC_SLEEP3/GPIO0_C1_d | AM38 | VSS_160 | L24 |
| I2S1_SDO3_M1/CPU_BIG1_AVS/I2C1_SDA_M2/HDMI_TX0_SCL_M1/SPI3_CS1_M2/SATA_MP_SWITCH/GPIO0_D5_u | AM39 | VSS_161 | L32 |
| I2S1_SCLK_RX_M1/PDM0_CLK0_M1/PWM1_M0/I2C2_SDA_M0/SPI0_MOSI_M0/GPIO0_C0_d | AM40 | VSS_162 | L33 |
| VSS_486 | AM41 | AVSS_18 | L34 |
| DDR_CH0_DQS0P_A | AN1 | AVSS_19 | L35 |
| DDR_CH0_DQS0N_A | AN2 | VSS_163 | L36 |
| VSS_487 | AN3 | MIPI_CAMERA3_CLK_M0/I2C8_SCL_M2/UART1_RTSN_M1/PWM14_M2/GPIO1_D6_u | L37 |
| DDR_CH0_DQ10_A | AN4 | MIPI_CAMERA1_CLK_M0/SPDIF0_TX_M0/I2C5_SCL_M3/UART1_TX_M1/GPIO1_B6_u | L38 |
| DDR_CH0_DQ9_A | AN5 | I2C4_SCL_M3/UART6_CTSN_M1/PWM1_M2/SPI4_CS0_M2/GPIO1_A3_d | L39 |
| VSS_488 | AN6 | PCIE20X1_1_WAKEN_M2/I2C2_SCL_M4/UART6_TX_M1/SPI4_MOSI_M2/GPIO1_A1_d | L40 |
| VSS_489 | AN7 | AVSS_20 | L41 |
| OTP_VDDOTP_0V75 | AN8 | PCIE20_0_REFCLKP | L42 |
| HDMI/eDP_TX0_AVDD_0V75 | AN10 | DDR_CH0_LP4/4X_CS1_B | M1 |
| AVSS_27 | AN11 | VSS_164 | M2 |
| HDMI/eDP_TX0_VDD_0V75_2 | AN12 | VSS_165 | M5 |
| AVSS_28 | AN13 | DDR_CH0_VDDQ_CKE_1 | M6 |
| AVSS_29 | AN14 | DDR_CH0_VDDQ_CKE_2 | M7 |
| AVSS_30 | AN15 | VSS_166 | M8 |
| VSS_490 | AN17 | VSS_167 | M9 |
| AVSS_31 | AN18 | VSS_168 | M10 |
| VDD_GPU_12 | AN21 | VSS_169 | M12 |
| VDD_GPU_13 | AN22 | VSS_170 | M14 |
| VSS_491 | AN23 | DDR_CH1_PLL_DVDD | M16 |
| VSS_492 | AN25 | VSS_171 | M17 |
| VDD_NPU_8 | AN30 | VSS_172 | M19 |
| VSS_493 | AN31 | VSS_173 | M21 |
| VSS_494 | AN32 | VSS_174 | M22 |
| VSS_495 | AN33 | VSS_175 | M23 |
| VSS_496 | AN34 | VDD_CPU_BIG0_1 | M24 |
| VSS_497 | AN35 | VDD_CPU_BIG0_2 | M25 |
| MIPI_CSI0_CLK1P | AN37 | VDD_CPU_BIG0_3 | M28 |
| MIPI_CSI0_CLK1N | AN38 | VDD_CPU_BIG0_4 | M29 |
| VSS_500 | AN39 | VDD_CPU_BIG0_5 | M30 |
| VSS_501 | AN40 | AVSS_21 | M33 |
| MIPI_CSI1_CLK0N | AN41 | AVSS_22 | M34 |
| MIPI_CSI1_CLK0P | AN42 | VSS_176 | M35 |
| VSS_502 | AP2 | VSS_177 | M36 |
| VSS_503 | AP5 | PDM1_CLK1_M1/SATA0_ACT_LED_M1/UART4_TX_M2/SPI0_CLK_M2/GPIO1_B3_d | M37 |
| VSS_504 | AP6 | PDM1_SDI3_M1/UART4_RX_M2/SPI0_MOSI_M2/GPIO1_B2_d | M38 |
| AVSS_32 | AP7 | PDM1_CLK0_M1/UART7_RX_M2/SPI0_CS0_M2/GPIO1_B4_u | M39 |
| AVSS_33 | AP8 | HDMI_TX0_HPD_M0/SPI2_MOSI_M0/GPIO1_A5_d | M40 |
| AVSS_34 | AP9 | I2S0_LRCK_RX/PDM0_CLK0_M0/I2C4_SDA_M4/PWM15_IR_M2/GPIO1_C6_d | M41 |
| AVSS_35 | AP10 | I2S0_SCLK_TX/I2C6_SCL_M1/UART3_CTSN/PWM7_IR_M2/SPI4_CS0_M0/GPIO1_C3_d | M42 |
| AVSS_36 | AP11 | DDR_CH0_DQ2_B | N1 |
| AVSS_37 | AP16 | DDR_CH0_DQ13_B | N2 |
| TYPEC0_DP0_VDDA_0V85_1 | AP18 | VSS_178 | N3 |
| AVSS_38 | AP22 | DDR_CH0_DQ12_B | N5 |
| SARADC_AVDD_1V8 | AP23 | DDR_CH0_DQ15_B | N6 |
| VSS_505 | AP25 | VSS_179 | N7 |
| VSS_506 | AP27 | VSS_180 | N9 |
| VDD_NPU_9 | AP30 | VSS_181 | N11 |
| AVSS_39 | AP31 | VSS_182 | N12 |
| AVSS_40 | AP32 | DDR_CH1_PLL_AVSS | N15 |
| VSS_507 | AP33 | VSS_183 | N16 |
| VSS_508 | AP34 | VSS_184 | N17 |
| VSS_509 | AP35 | VSS_185 | N18 |
| VSS_510 | AP37 | VSS_186 | N21 |
| VSS_511 | AP38 | VSS_187 | N22 |
| VSS_512 | AP39 | VDD_CPU_BIG0_6 | N24 |
| VSS_513 | AP40 | VDD_CPU_BIG0_7 | N25 |
| MIPI_CSI1_D3N | AP41 | AVSS_23 | N33 |
| MIPI_CSI1_D3P | AP42 | VSS_188 | N34 |
| SDMMC_CLK/PDM1_CLK0_M0/TEST_CLKOUT_M0/MCU_JTAG_TMS_M0/UART5_TX_M0/GPIO4_D5_d | AR1 | OSC_1V8_1 | N35 |
| SDMMC_D1/PDM1_SDI2_M0/JTAG_TMS_M1/I2C3_SDA_M4/UART2_RX_M1/PWM9_M1/GPIO4_D1_u | AR2 | OSC_1V8_2 | N36 |
| VSS_514 | AR3 | PMUIO1_1V8_1 | N37 |
| VSS_515 | AR4 | VSS_189 | N38 |
| DDR_CH0_WCK0N_A | AR5 | VSS_190 | N39 |
| DDR_CH0_WCK0P_A | AR6 | VSS_191 | N40 |
| AVSS_41 | AR9 | I2C3_SCL_M0/UART3_TX_M0/SPI4_MOSI_M0/GPIO1_C1_z | N41 |
| AVSS_42 | AR16 | I2S0_SDI0/GPIO1_D4_d | N42 |
| AVSS_43 | AR18 | DDR_CH0_RESET_B | P1 |
| TYPEC0_DP0_VDDA_0V85_2 | AR19 | VSS_192 | P2 |
| AVSS_44 | AR20 | DDR_CH0_DQ5_B | P3 |
| AVSS_45 | AR21 | DDR_CH0_DQ4_B | P4 |
| AVSS_46 | AR22 | DDR_CH0_DQ7_B | P5 |
| TYPEC0_DP0_VDDH_1V8 | AR23 | VSS_193 | P6 |
| AVSS_47 | AR25 | VSS_194 | P7 |
| MIPI_D/C_PHY1_VDD | AR27 | VSS_195 | P8 |
| MIPI_D/C_PHY1_VDD_1V8_1 | AR30 | VSS_196 | P9 |
| MIPI_D/C_PHY0_VDD | AR33 | DDR_CH0_VDDQ_1 | P10 |
| MIPI_D/C_PHY1_VDD_1V2_1 | AR34 | VSS_197 | P12 |
| MIPI_D/C_PHY0_VDD_1V2_2 | AR35 | VDD_VDENC_1 | P15 |
| GMAC1_PPSTRIG/I2C3_SDA_M1/UART7_TX_M1/SPI1_MISO_M1/GPIO3_C0_d | AR36 | VSS_198 | P16 |
| GMAC1_TXD3/SDIO_D1_M1/I2S3_SCLK/AUDDSM_LN/FSPI_D2_M2/I2C6_SCL_M4/PWM11_IR_M0/SPI4_MOSI_M1/GPIO3_A1_u | AR37 | VSS_199 | P17 |
| GMAC1_TXD2/SDIO_D0_M1/I2S3_MCLK/FSPI_D0_M2/I2C6_SDA_M4/PWM10_M0/SPI4_MISO_M1/GPIO3_A0_u | AR38 | VSS_200 | P18 |
| GMAC1_RXD1/I2S2_SCLK_RX_M1/MIPI_CAMERA3_CLK_M1/PWM9_M0/GPIO3_B0_u | AR39 | VSS_201 | P19 |
| VSS_516 | AR40 | VDD_CPU_BIG0_8 | P23 |
| VSS_517 | AR41 | VSS_202 | P25 |
| SDMMC_D3/PDM1_SDI0_M0/JTAG_TMS_M0/I2C8_SDA_M0/UART5_RTSN_M0/PWM10_M1/GPIO4_D3_u | AT1 | VSS_203 | P26 |
| VSS_518 | AT2 | VSS_204 | P27 |
| DDR_CH0_WCK1N_A | AT3 | VSS_205 | P28 |
| DDR_CH0_WCK1P_A | AT4 | VSS_206 | P29 |
| VSS_519 | AT5 | VSS_207 | P30 |
| VSS_520 | AT6 | VSS_208 | P31 |
| AVSS_48 | AT7 | VSS_209 | P32 |
| AVSS_49 | AT8 | VSS_210 | P33 |
| USB20_AVDD_3V3 | AT10 | VSS_211 | P34 |
| USB20_DVDD_0V75_1 | AT11 | PDM0_SDI0_M0/SPI1_CS1_M2/GPIO1_D5_d | P38 |
| USB20_DVDD_0V75_2 | AT12 | I2S0_LRCK_TX/I2C2_SCL_M3/UART4_RTSN/GPIO1_C5_d | P39 |
| USB20_AVDD_1V8_1 | AT13 | I2S0_SDO3/I2S0_SDI2/PDM0_SDI2_M0/I2C1_SCL_M4/UART4_TX_M0/PWM0_M1/SPI1_CLK_M2/GPIO1_D2_d | P40 |
| USB20_AVDD_1V8_2 | AT14 | I2S0_SDO0/I2C4_SCL_M4/UART4_CTSN/GPIO1_C7_d | P41 |
| CIF_HREF/BT1120_D8/I2S1_SDO1_M0/PCIE20X1_1_BUTTON_RSTN/I2C7_SCL_M3/UART8_RTSN_M0/PWM14_M1/SPI0_CS0_M1/GPIO4_B2_u | AT15 | DDR_CH0_A2_B | R1 |
| AVSS_50 | AT16 | DDR_CH0_A1_B | R2 |
| TYPEC0_DP0_VDD_0V85 | AT18 | VSS_212 | R3 |
| AVSS_51 | AT19 | VSS_213 | R4 |
| AVSS_52 | AT20 | VSS_214 | R8 |
| AVSS_53 | AT21 | DDR_CH0_VDDQ_2 | R10 |
| AVSS_54 | AT22 | VDD_VDENC_2 | R15 |
| AVSS_55 | AT23 | VSS_215 | R16 |
| MIPI_D/C_PHY1_VREG | AT27 | VSS_216 | R20 |
| AVSS_56 | AT29 | VSS_217 | R21 |
| MIPI_D/C_PHY0_VDD_1V8_2 | AT30 | VDD_CPU_BIG0_9 | R23 |
| MIPI_D/C_PHY0_VREG | AT33 | VDD_CPU_BIG0_10 | R24 |
| VSS_521 | AT36 | VSS_218 | R25 |
| GMAC1_RXD0/MIPI_CAMERA2_CLK_M1/PWM8_M0/GPIO3_A7_u | AT37 | VDD_CPU_BIG1_1 | R26 |
| GMAC1_RXD2/SDIO_D2_M1/I2S3_LRCK/AUDDSM_LP/FSPI_D2_M2/UART8_TX_M1/SPI4_CLK_M1/GPIO3_A2_u | AT38 | VDD_CPU_BIG1_2 | R27 |
| GMAC1_TXCLK/SDIO_CMD_M1/I2S3_SDI/AUDDSM_RP/UART8_RTSN_M1/SPI4_CS1_M1/GPIO3_A4_d | AT39 | VDD_CPU_BIG1_3 | R28 |
| GMAC1_RXD3/SDIO_D3_M1/I2S3_SDO/AUDDSM_RN/FSPI_D3_M2/UART8_RX_M1/SPI4_CS0_M1/GPIO3_A3_u | AT40 | VDD_CPU_BIG1_4 | R29 |
| MIPI_CSI1_D2P | AT41 | VDD_CPU_BIG1_5 | R30 |
| MIPI_CSI1_D2N | AT42 | VDD_CPU_BIG1_6 | R31 |
| SDMMC_CMD/PDM1_CLK1_M0/MCU_JTAG_TCK_M0/UART5_RX_M0/PWM7_IR_M1/GPIO4_D4_u | AU1 | VDD_CPU_BIG1_7 | R32 |
| VSS_522 | AU2 | VDD_CPU_BIG1_8 | R33 |
| VSS_523 | AU3 | VSS_219 | R35 |
| VSS_524 | AU4 | PMUIO1_1V8_2 | R36 |
| USB20_HOST1_REXT | AU6 | I2C3_SDA_M0/UART3_RX_M0/SPI4_MISO_M0/GPIO1_C0_z | R38 |
| TYPEC0_USB20_OTG0_REXT | AU7 | I2S0_SDI1/PDM0_SDI3_M0/I2C1_SDA_M4/UART4_RX_M0/PWM1_M1/SPI1_CS0_M2/GPIO1_D3_d | R39 |
| AVSS_57 | AU8 | VSS_220 | T2 |
| CIF_D5/BT1120_D5/I2S1_SDI0_M0/I2C3_SDA_M2/UART3_TX_M2/SPI2_MOSI_M1/GPIO4_A5_d | AU15 | VSS_221 | T3 |
| AVSS_58 | AU16 | VSS_222 | T4 |
| AVSS_59 | AU18 | DDR_CH0_VDDQ_3 | T10 |
| AVSS_60 | AU19 | DDR_CH0_VDD_1 | T12 |
| AVSS_61 | AU21 | DDR_CH0_VDD_2 | T13 |
| MIPI_CAMERA0_CLK_M0/SPDIF1_TX_M1/I2S1_SDO0_M0/SATA2_ACT_LED_M0/I2C6_SCL_M3/UART8_RX_M0/SPI0_CS1_M1/GPIO4_B1_u | AU22 | VDD_VDENC_3 | T15 |
| BT1120_D11/UART9_RX_M1/PWM12_M1/SPI3_MISO_M1/GPIO4_B5_d | AU23 | VSS_224 | T16 |
| AVSS_62 | AU24 | VSS_225 | T17 |
| AVSS_63 | AU25 | VSS_226 | T18 |
| AVSS_64 | AU27 | VSS_227 | T20 |
| AVSS_65 | AU28 | VSS_228 | T21 |
| AVSS_66 | AU29 | VSS_229 | T24 |
| CIF_D11/PCIE20X1_2_CLKREQN_M0/HDMI_TX0_SCL_M2/I2C5_SCL_M0/SPI3_MOSI_M3/GPIO3_C7_u | AU30 | VSS_230 | T25 |
| AVSS_67 | AU31 | VDD_CPU_BIG1_9 | T26 |
| CIF_D8/FSPI_CS0N_M2/UART5_TX_M1/SPI3_CS0_M3/GPIO3_C4_u | AU34 | VSS_231 | T35 |
| VSS_525 | AU35 | VSS_232 | T36 |
| VSS_526 | AU38 | VSS_233 | T37 |
| VSS_527 | AU39 | VSS_234 | T38 |
| VSS_528 | AU40 | VSS_235 | T39 |
| MIPI_CSI1_CLK1P | AU41 | VSS_236 | T40 |
| MIPI_CSI1_CLK1N | AU42 | XIN_24M | T41 |
| SDMMC_D2/PDM1_SDI1_M0/JTAG_TCK_M0/I2C8_SCL_M0/UART5_CTSN_M0/GPIO4_D2_u | AV1 | XOUT_24M | T42 |
| SDMMC_D0/PDM1_SDI3_M0/JTAG_TCK_M1/I2C3_SCL_M4/UART2_TX_M1/PWM8_M1/GPIO4_D0_u | AV2 | VSS_223 | T7 |
| DDR_CH0_DQS1N_A | AV3 | DDR_CH0_A0_A | U1 |
| DDR_CH0_DQS1P_A | AV4 | DDR_CH0_A0_B | U2 |
| VSS_529 | AV5 | DDR_CH0_DQ0_B | U3 |
| USB20_HOST0_DM | AV6 | DDR_CH0_DQ6_B | U4 |
| USB20_HOST1_DP | AV7 | DDR_CH0_DQ3_B | U5 |
| AVSS_68 | AV8 | VSS_237 | U6 |
| AVSS_69 | AV9 | VSS_238 | U7 |
| TYPEC0_USB20_VBUSDET | AV10 | VSS_239 | U8 |
| SARADC_IN2 | AV11 | DDR_CH0_VDD_3 | U12 |
| AVSS_70 | AV12 | DDR_CH0_VDD_4 | U13 |
| SARADC_IN3 | AV13 | VDD_VDENC_4 | U15 |
| AVSS_71 | AV14 | VSS_240 | U16 |
| AVSS_72 | AV15 | VSS_241 | U17 |
| AVSS_73 | AV16 | VSS_242 | U18 |
| CIF_D6/BT1120_D6/I2S1_SDI1_M0/I2C5_SCL_M2/UART3_RX_M2/SPI2_CLK_M1/GPIO4_A6_d | AV18 | VSS_243 | U20 |
| CIF_D0/BT1120_D0/I2S1_MCLK_M0/PCIE20X1_1_CLKREQN_M1/UART9_RTSN_M1/SPI0_MISO_M1/GPIO4_A0_d | AV19 | VSS_244 | U21 |
| AVSS_74 | AV21 | VSS_245 | U22 |
| BT1120_D13/PCIE20X1_2_CLKREQN_M1/HDMI_TX0_SCL_M0/I2C5_SDA_M1/SPI3_CLK_M1/GPIO4_B7_u | AV22 | VSS_246 | U23 |
| CIF_VSYNC/BT1120_D9/I2S1_SDO2_M0/PCIE20X1_2_BUTTON_RSTN/I2C7_SDA_M3/UART8_CTSN_M0/PWM15_IR_M1/GPIO4_B3_u | AV23 | VSS_247 | U24 |
| AVSS_75 | AV25 | VSS_248 | U25 |
| CIF_D2/BT1120_D2/I2S1_LRCK_TX_M0/PCIE20X1_1_PERSTN_M1/SPI0_CLK_M1/GPIO4_A2_d | AV26 | VDD_CPU_BIG1_10 | U26 |
| CIF_CLKOUT/BT1120_D10/I2S1_SDO3_M0/DP0_HPDIN_M0/SPDIF0_TX_M1/UART9_TX_M1/PWM11_IR_M1/GPIO4_B4_u | AV27 | I2S0_SCLK_RX/PDM0_CLK1_M0/I2C2_SDA_M3/PWM11_IR_M2/SPI4_CS1_M0/GPIO1_C4_d | U35 |
| AVSS_76 | AV29 | I2S0_MCLK/I2C6_SDA_M1/UART3_RTSN/PWM3_IR_M2/SPI4_CLK_M0/GPIO1_C2_d | U36 |
| CIF_D10/SPI3_MISO_M3/GPIO3_C6_u | AV30 | I2S0_SDO1/I2C7_SCL_M0/UART6_TX_M2/SPI1_MISO_M2/GPIO1_D0_d | U37 |
| HDMI_TX0_HPD_M1/MCU_JTAG_TCK_M1/UART9_RX_M2/SPI0_CS0_M3/GPIO3_D4_d | AV31 | I2S0_SDO2/I2S0_SDI3/PDM0_SDI1_M0/I2C7_SDA_M0/UART6_RX_M2/SPI1_MOSI_M2/GPIO1_D1_d | U38 |
| AVSS_77 | AV32 | VSS_249 | U39 |
| AVSS_78 | AV33 | VSS_250 | U40 |
| CIF_D9/FSPI_CS1N_M2/UART5_RX_M1/SPI3_CS1_M3/GPIO3_C5_u | AV34 | VSS_251 | U41 |
| GMAC1_TXD1/I2S2_MCLK_M1/UART2_CTSN/GPIO3_B4_u | AV35 | DDR_CH0_CKB_B | V1 |
| VSS_530 | AV36 | DDR_CH0_CK_B | V2 |
| ETH1_REFCLKO_25M/MIPI_CAMERA1_CLK_M1/I2C4_SCL_M0/GPIO3_A6_d | AV37 | VSS_252 | V3 |
| GMAC1_RXCLK/SDIO_CLK_M1/MIPI_CAMERA0_CLK_M1/FSPI_CLK_M2/I2C4_SDA_M0/UART8_CTSN_M1/GPIO3_A5_d | AV38 | DDR_CH0_DM0_B | V5 |
| GMAC1_RXDV_CRS/I2S2_LRCK_RX_M1/MIPI_CAMERA4_CLK_M1/UART2_TX_M2/PWM2_M1/GPIO3_B1_d | AV39 | VSS_253 | V6 |
| GMAC1_MDC/MIPI_TE0/I2C8_SCL_M4/UART7_RTSN_M1/PWM14_M0/SPI1_CS0_M1/GPIO3_C2_d | AV40 | VSS_254 | V7 |
| VSS_531 | AV41 | VSS_255 | V8 |
| VSS_532 | AW3 | DDR_CH0_VDDQ_4 | V10 |
| VSS_533 | AW4 | DDR_CH0_VDD_MIF_1 | V12 |
| USB20_HOST0_REXT | AW5 | DDR_CH0_VDD_MIF_2 | V13 |
| USB20_HOST0_DP | AW6 | DDR_CH0_VDD_MIF_3 | V14 |
| USB20_HOST1_DM | AW7 | VSS_256 | V16 |
| AVSS_79 | AW8 | VSS_257 | V17 |
| AVSS_80 | AW9 | VSS_258 | V19 |
| TYPEC0_USB20_OTG_ID | AW10 | VSS_259 | V23 |
| TYPEC0_DP0_REXT | AW11 | VSS_260 | V24 |
| AVSS_81 | AW12 | VSS_261 | V25 |
| SARADC_IN5 | AW13 | VDD_CPU_BIG1_MEM_1 | V26 |
| AVSS_82 | AW14 | VDD_CPU_BIG1_MEM_2 | V27 |
| SARADC_IN0_BOOT | AW15 | VDD_CPU_BIG1_MEM_3 | V28 |
| AVSS_83 | AW16 | VDD_CPU_BIG1_MEM_4 | V29 |
| AVSS_84 | AW17 | VSS_262 | V30 |
| CIF_D1/BT1120_D1/I2S1_SCLK_TX_M0/PCIE20X1_1_WAKEN_M1/UART9_CTSN_M1/SPI0_MOSI_M1/GPIO4_A1_d | AW18 | VSS_263 | V31 |
| CIF_D4/BT1120_D4/I2S1_LRCK_RX_M0/I2C3_SCL_M2/UART0_RX_M2/SPI2_MISO_M1/GPIO4_A4_d | AW19 | VSS_264 | V32 |
| AVSS_85 | AW21 | VSS_265 | V33 |
| BT1120_D12/SATA0_ACT_LED_M0/I2C5_SCL_M1/PWM13_M1/SPI3_MOSI_M1/GPIO4_B6_d | AW22 | VSS_266 | V34 |
| BT1120_D14/PCIE20X1_2_WAKEN_M1/HDMI_TX0_SDA_M0/I2C8_SCL_M3/SPI3_CS0_M1/GPIO4_C0_u | AW23 | PMUIO2_1 | V35 |
| AVSS_86 | AW25 | PMUIO2_2 | V36 |
| CIF_D7/BT1120_D7/I2S1_SDI2_M0/I2C5_SDA_M2/SPI2_CS0_M1/GPIO4_A7_d | AW26 | PMUIO2_1V8_1 | V37 |
| CIF_CLKIN/BT1120_CLKOUT/I2S1_SDI3_M0/I2C6_SDA_M3/UART8_TX_M0/SPI2_CS1_M1/GPIO4_B0_d | AW27 | VSS_267 | V38 |
| AVSS_87 | AW28 | VSS_268 | V39 |
| AVSS_88 | AW29 | VSS_269 | V40 |
| MCU_JTAG_TMS_M1/UART9_TX_M2/PWM11_IR_M3/SPI0_CS1_M3/GPIO3_D5_d | AW30 | TVSS | V41 |
| CIF_D12/PCIE20X1_2_WAKEN_M0/HDMI_TX0_SDA_M2/I2C5_SDA_M0/UART4_RX_M1/PWM8_M2/SPI3_CLK_M3/GPIO3_D0_u | AW31 | NPOR | V42 |
| AVSS_89 | AW32 | VSS_270 | W2 |
| AVSS_90 | AW33 | VSS_271 | W5 |
| GMAC1_TXER/I2S2_SDI_M1/UART2_RX_M2/PWM3_IR_M1/GPIO3_B2_d | AW34 | VSS_272 | W7 |
| GMAC1_TXD0/I2S2_SDO_M1/UART2_RTSN/GPIO3_B3_u | AW35 | VSS_273 | W8 |
| AVSS_91 | AW36 | VSS_274 | W9 |
| GMAC1_MCLKINOUT/I2S2_LRCK_TX_M1/UART3_RX_M1/PWM13_M0/GPIO3_B6_d | AW37 | DDR_CH0_VDDQ_5 | W10 |
| GMAC1_PPSCLK/UART7_RX_M1/SPI1_CLK_M1/GPIO3_C1_d | AW38 | VDD_VDENC_5 | W16 |
| GMAC1_MDIO/MIPI_TE1/I2C8_SDA_M4/UART7_CTSN_M1/PWM15_IR_M0/SPI1_CS1_M1/GPIO3_C3_d | AW39 | VDD_VDENC_MEM_1 | W17 |
| AVSS_92 | AW40 | VSS_275 | W18 |
| MIPI_CSI0_D3P | AW41 | VSS_276 | W19 |
| MIPI_CSI0_D3N | AW42 | VSS_277 | W22 |
| HDMI_TX0_SBDN/EDP_TX0_AUXN | AY1 | VSS_278 | W23 |
| AVSS_93 | AY2 | VSS_279 | W24 |
| HDMI/eDP_TX0_REXT | AY3 | VSS_280 | W26 |
| AVSS_94 | AY4 | VDD_LOGIC_3 | W33 |
| AVSS_95 | AY5 | REFCLK_OUT/GPIO0_A0_d | W38 |
| AVSS_96 | AY7 | SPI2_MOSI_M2/I2C0_SDA_M0/GPIO0_A6_z | W39 |
| AVSS_97 | AY8 | SPI2_CS0_M2/I2C1_SDA_M1/PWM5_M0/UART0_TX_M1/GPIO0_B1_z | W40 |
| TYPEC0_USB20_OTG_DM | AY10 | PMIC_SLEEP1/GPIO0_A2_d | W41 |
| TYPEC0_USB20_OTG_DP | AY11 | PMIC_INT_L/GPIO0_A7_u | W42 |
| AVSS_99 | AY12 | DDR_CH0_A4_A | Y1 |
| SARADC_IN1 | AY13 | DDR_CH0_LP4/4X_CS0_A | Y2 |
| AVSS_100 | AY14 | VSS_281 | Y3 |
| SARADC_IN4 | AY15 | VSS_282 | Y4 |
| AVSS_101 | AY16 | VSS_283 | Y5 |
| AVSS_102 | AY17 | VSS_284 | Y6 |
| AVSS_103 | AY18 | DDR_CH0_VDDQ_6 | Y10 |
| CIF_D3/BT1120_D3/I2S1_SCLK_RX_M0/UART0_TX_M2/GPIO4_A3_d | AY19 | VSS_285 | Y11 |
| AVSS_104 | AY21 | DDR_CH0_PLL_AVDD1V8 | Y14 |
| AVSS_105 | AY22 | VDD_VDENC_MEM_2 | Y17 |
| AVSS_106 | AY23 | VSS_286 | Y18 |
| AVSS_107 | AY25 | VSS_287 | Y19 |
| BT1120_D15/SPDIF1_TX_M2/PCIE20X1_2_PERSTN_M1/HDMI_TX0_CEC_M0/I2C8_SDA_M3/PWM6_M1/SPI3_CS1_M1/GPIO4_C1_d | AY26 | VSS_288 | Y22 |
| CIF_D13/PCIE20X1_2_PERSTN_M0/UART4_TX_M1/PWM9_M2/SPI0_MISO_M3/GPIO3_D1_d | AY27 | VSS_289 | Y23 |
| AVSS_108 | AY28 | VSS_290 | Y24 |
| AVSS_109 | AY29 | PLL_DVDD0V75 | Y26 |
| CIF_D14/I2C7_SCL_M2/UART9_RTSN_M2/SPI0_MOSI_M3/GPIO3_D2_d | AY30 | VSS_291 | Y28 |
| CIF_D15/I2C7_SDA_M2/UART9_CTSN_M2/PWM10_M2/SPI0_CLK_M3/GPIO3_D3_d | AY31 | VSS_292 | Y29 |
| AVSS_110 | AY32 | VSS_293 | Y30 |
| AVSS_111 | AY33 | VSS_294 | Y31 |
| GMAC1_PTP_REF_CLK/I2C3_SCL_M1/SPI1_MOSI_M1/GPIO3_B7_d | AY34 | VSS_295 | Y32 |
| GMAC1_TXEN/I2S2_SCLK_TX_M1/UART3_TX_M1/PWM12_M0/GPIO3_B5_u | AY35 | VDD_LOGIC_4 | Y33 |
| AVSS_112 | AY36 | PMUIO2_1V8_2 | Y37 |
| AVSS_113 | AY37 | SPI2_MISO_M2/I2C0_SCL_M0/GPIO0_B3_z | Y38 |
| AVSS_114 | AY39 | SPI2_CLK_M2/SDMMC_PWREN/PMU_DEBUG/GPIO0_A5_d | Y39 |
| MIPI_CSI0_D1N | AY40 | EMMC_D1/FSPI_D1_M0/GPIO2_D1_u | Y40 |
| AVSS_115 | AY41 | EMMC_D0/FSPI_D0_M0/GPIO2_D0_u | Y41 |
| MIPI_CSI0_D2P | AY42 |  |  |

## 3. . 電気仕様 {#3-electrical-specifications}

### 3.1 絶対評価 {#31-absolute-ratings}

これらの限界を超過することは装置を永久に損なうことができます;絶対maximaの損ないの信頼性への延長された露出。

| パラメータ | 関連パワーグループ | 分 | マックス | ユニット |
| --- | --- | --- | --- | --- |
| CPU用電源電圧 | VDD_CPU_BIG0 VDD_CPU_BIG1 VDD_CPU_LIT | -0.3 | 1.1 | V |
| CPUメモリの電源電圧 | VDD_CPU_BIG0_MEM VDD_CPU_BIG1_MEM VDD_CPU_LIT_MEM | -0.3 | 1.1 | V |
| GPU の電源電圧 | VDD_GPU | -0.3 | 1.1 | V |
| GPUメモリの電源電圧 | VDD_GPU_MEM | -0.3 | 1.1 | V |
| NPU の電源電圧 | VDD_NPU | -0.3 | 1.1 | V |
| NPUメモリの電源電圧 | VDD_NPU_MEM | -0.3 | 1.1 | V |
| VCODECの電源電圧 | VDD_VDENC | -0.3 | 0.95 | V |
| VCODECメモリの電源電圧 | VDD_VDENC_MEM | -0.3 | 0.95 | V |
| コアロジックの電源電圧 | VDD_LOGIC | -0.3 | 0.95 | V |
| 0.75Vの供給の電圧 | PMU_0V75 PLL_DVDD0V75 USB20_DVDD_0V75 HDMI/eDP_TX0_VDD_0V75 HDMI/eDP_TX0_AVDD_0V75 MIPI_CSI0_AVCC0V75 OTP_VDDOTP_0V75 | -0.3 | 0.95 | V |
| 0.85Vの供給の電圧 | DDR_CH0_VDD DDR_CH0_VDD_MIF DDR_CH0_PLL_DVDD DDR_CH1_VDD DDR_CH1_VDD_MIF DDR_CH1_PLL_DVDD TYPEC0_DP0_VDD_0V85 TYPEC0_DP0_VDDA_0V85 MIPI_D/C_PHY0_VDD MIPI_D/C_PHY1_VDD PCIE20_SATA30_0_AVDD_0V85 PCIE20_SATA30_USB30_2_AVDD_0V85 | -0.3 | 1.00 | V |
| 1.2Vの供給の電圧 | MIPI_D/C_PHY_VDD_1V2 | -0.3 | 1.35 | V |
| 1.8Vの供給の電圧 | DDR_CH0_PLL_AVDD1V8 DDR_CH1_PLL_AVDD1V8 PLL_AVDD1V8 USB20_AVDD_1V8 TYPEC0_DP0_VDDH_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX0_VDD_CMN_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX0_VDD_IO_1V8 MIPI_CSI0_AVCC1V8 MIPI_D/C_PHY_VDD_1V8 PCIE20_SATA30_0_AVDD_1V8 PCIE20_SATA30_USB30_2_AVDD_1V8 SARADC_AVDD_1V8 OSC_1V8 | -0.5 | 1.98 | V |
| 3.3Vの供給の電圧 | USB20_AVDD_3V3 | -0.5 | 3.63 | V |
| 1.8V GPIO供給電圧だけ | PMUIO1_1V8 EMMCIO_1V8 VCCIO1_1V8 | -0.5 | 1.98 | V |
| 1.8V/3.3V GPIOの供給の電圧 | PMUIO2 VCCIO2 VCCIO4 VCCIO5 VCCIO6 | -0.5 | 3.63 | V |
| DDR IO (LPDDR4/4X 0.6V; LPDDR5/5X 0.5V) のための供給の電圧 | DDR_CH0_VDDQ DDR_CH0_VDDQ_CK DDR_CH1_VDDQ DDR_CH1_VDDQ_CK | -0.3 | 0.7 | V |
| DDR IO (LPDDR4/4X 1.1V; LPDDR5/5X 1.05V) のための供給の電圧 | DDR_CH0_VDDQ_CKE DDR_CH1_VDDQ_CKE | -0.3 | 1.25 | V |
| 保管温度 | テスタグ | -40 | 125 | ℃ |
| 最高の接合温度 | ツイート | NA | 125 | ℃ |

### 3.2 推奨動作 {#32-recommended-operation}

| パラメータ | シンボル | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- |
| CPU BigCoreの電圧 0 | VDD_CPU_BIG0 | 0.55 | 0.75 | 1.05 | V |
| CPU BigCore 0 の記憶のための電圧 | VDD_CPU_BIG0_MEM | 0.675 | 0.75 | 1.05 | V |
| CPU BigCore 1の電圧 | VDD_CPU_BIG1 | 0.55 | 0.75 | 1.05 | V |
| CPU BigCore 1 の記憶のための電圧 | VDD_CPU_BIG1_MEM | 0.675 | 0.75 | 1.05 | V |
| CPU LitCoreおよびDSUのための電圧 | VDD_CPU_LIT | 0.55 | 0.75 | 0.95 | V |
| CPU LitCoreおよびDSUの記憶のための電圧 | VDD_CPU_LIT_MEM | 0.675 | 0.75 | 0.95 | V |
| GPUの電圧 | VDD_GPU | 0.55 | 0.75 | 0.95 | V |
| GPUの記憶のための電圧 | VDD_GPU_MEM | 0.675 | 0.75 | 0.95 | V |
| NPUの電圧 | VDD_NPU | 0.55 | 0.75 | 0.95 | V |
| NPUの記憶のための電圧 | VDD_NPU_MEM | 0.675 | 0.75 | 0.95 | V |
| VCODECの電圧 | VDD_VDENC | 0.675 | 0.75 | 0.825 | V |
| VCODECの記憶のための電圧 | VDD_VDENC_MEM | 0.675 | 0.75 | 0.825 | V |
| 論理のための電圧 | VDD_LOGIC | 0.675 | 0.75 | 0.825 | V |
| PMUの電圧 | PMU_0V75 | 0.675 | 0.75 | 0.825 | V |
| デジタルGPIO力(1.8Vだけ) | PMUIO1_1V8, VCCIO1_1V8 | 1.65 | 1.8 | 1.95 | V |
| デジタルGPIO力(3.3V/1.8V) | PMUIO2, VCCIO2, VCCIO4, VCCIO5, VCCIO6 | 2.7 1.65 | 3.3 1.8 | 3.6 1.95 | V |
| eMMC IO 力(1.8V) | EMMCIO_1V8 | 1.65 | 1.8 | 1.95 | V |
| DDR CH0の論理力(0.85V) | DDR_CH0_VDD, DDR_CH0_VDD_MIF, DDR_CH1_VDD, DDR_CH1_VDD_MIF | 0.675 | 0.85 | 0.935 | V |
| DDR CH0_PLL の力(0.85V) | DDR_CH0_PLL_DVDD, DDR_CH1_PLL_DVDD | 0.675 | 0.75 | 0.8925 | V |
| DDR CH0_PLL の力(1.8V) | DDR_CH0_PLL_AVDD1V8, DDR_CH1_PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| LPDDR4 IO VDDQ パワー | DDR_CH0_VDDQ, DDR_CH0_VDDQ_CK, DDR_CH1_VDDQ, DDR_CH1_VDDQ_CK | 0.57 | 0.6 | 0.63 | V |
| LPDDR4保持IO VDDQパワー | DDR_CH0_VDDQ_CKE, DDR_CH1_VDDQ_CKE | 1.045 | 1.1 | 1.155 | V |
| LPDDR5 IO VDDQ パワー | DDR_CH0_VDDQ, DDR_CH0_VDDQ_CK, DDR_CH1_VDDQ, DDR_CH1_VDDQ_CK | 0.475 | 0.5 | 0.525 | V |
| LPDDR5保持IO VDDQパワー | DDR_CH0_VDDQ_CKE, DDR_CH1_VDDQ_CKE | 1.0 | 1.05 | 1.1 | V |
| PLLのアナログ力(0.75V) | PLL_DVDD0V75 | 0.675 | 0.75 | 0.8925 | V |
| PLLのアナログ力(1.8V) | PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| USB 2.0 アナログ出力(0.75V) | USB20_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| USB 2.0 アナログ出力(1.8V) | USB20_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| USB 2.0 アナログ出力(3.3V) | USB20_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |
| USB&DPアナログパワー(0.85V) | TYPEC0_DP0_VDD_0V85, TYPEC0_DP0_VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| USB&DPアナログパワー(1.8V) | TYPEC0_DP0_VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |
| コンボのPIPE PHYのアナログ力(0.9V) | PCIE20_SATA30_0_AVDD_0V85, PCIE20_SATA30_USB30_2_AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| コンボのPIPE PHYのアナログ力(1.8V) | PCIE20_SATA30_0_AVDD_1V8, PCIE20_SATA30_USB30_2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI CSI DPHY アナログ出力(0.75V) | MIPI_CSI0_AVCC0V75 | 0.675 | 0.75 | 0.825 | V |
| MIPI CSI DPHY アナログ出力(1.8V) | MIPI_CSI0_AVCC1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI DCPHY アナログ出力(0.85V) | MIPI_D/C_PHY_VDD, MIPI_D/C_PHY1_VDD | 0.7125 | 0.85 | 0.8925 | V |
| MIPI DCPHY アナログ出力(1.2V) | MIPI_D/C_PHY_VDD_1V2 | 1.14 | 1.2 | 1.26 | V |
| MIPI DCPHY アナログ出力(1.8V) | MIPI_D/C_PHY_VDD_1V8 | 1.71 | 1.8 | 1.89 | V |
| HDMI/eDP TX デジタル力(0.75V) | HDMI/eDP_TX0_VDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP TXのアナログ力(0.75V) | HDMI/eDP_TX0_AVDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP TXのアナログ力(1.8V) | HDMI/eDP_TX0_VDD_CMN_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI/eDP TXのアナログ力(1.8V) | HDMI/eDP_TX0_VDD_IO_1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC アナログ出力(1.8V) | SARADC_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| OTPのアナログ力(0.75V) | OTP_VDDOTP_0V75 | 0.675 | 0.75 | 0.825 | V |
| OSC アナログ出力(1.8V) | OSC_1V8 | 1.65 | 1.8 | 1.95 | V |
| OSC入力クロック周波数 |  | NA | 24 | NA | MHz |
| 最高のCPUの頻度 |  | NA | NA | 2.2-2.4 | GHzの |
| 最高のGPUの頻度 |  | NA | NA | 1000 | MHz |
| 最高のNPUの頻度 |  | NA | NA | 1000 | MHz |
| 周囲の実用温度 | TA | 0 | NA | 80 | ℃ |

### 3.3 DC 特性 {#33-dc-characteristics}

|  | パラメータ | シンボル | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| デジタル 3.3V/1.8V GPIO @3.3V | 入力低電圧 | VIL | VSS | NA | 0.3*VDDOの | V |
| デジタル 3.3V/1.8V GPIO @3.3V | 入力高圧 | VIH | 0.7*VDDOの | NA | VDDO | V |
| デジタル 3.3V/1.8V GPIO @3.3V | 出力低電圧 | VOL | VSS | NA | . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . | V |
| デジタル 3.3V/1.8V GPIO @3.3V | 出力高圧 | VOH | 0.75*DVDDの | NA | DVDD | V |
| デジタル 3.3V/1.8V GPIO @3.3V | プルアップ抵抗器 | RRPU | 10 | NA | 100 | カム |
| デジタル 3.3V/1.8V GPIO @3.3V | プルダウン抵抗器 | RRPD | 10 | NA | 100 | カム |
| デジタル 3.3V/1.8V GPIO @1.8V | 入力低電圧 | VIL | VSS | NA | 0.3*VDDOの | V |
| デジタル 3.3V/1.8V GPIO @1.8V | 入力高圧 | VIH | 0.7*VDDOの | NA | VDDO | V |
| デジタル 3.3V/1.8V GPIO @1.8V | 出力低電圧 | VOL | VSS | NA | . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . | V |
| デジタル 3.3V/1.8V GPIO @1.8V | 出力高圧 | VOH | 0.75*DVDDの | NA | DVDD | V |
| デジタル 3.3V/1.8V GPIO @1.8V | プルアップ抵抗器 | RRPU | 10 | NA | 50 | カム |
| デジタル 3.3V/1.8V GPIO @1.8V | プルダウン抵抗器 | RRPD | 10 | NA | 50 | カム |
| デジタル1.8VだけGPIO @1.8V | 入力低電圧 | VIL | VSS | NA | 0.3*VDDOの | V |
| デジタル1.8VだけGPIO @1.8V | 入力高圧 | VIH | 0.7*VDDOの | NA | VDDO | V |
| デジタル1.8VだけGPIO @1.8V | 出力低電圧 | VOL | VSS | NA | . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . | V |
| デジタル1.8VだけGPIO @1.8V | 出力高圧 | VOH | 0.75*DVDDの | NA | DVDD | V |
| デジタル1.8VだけGPIO @1.8V | プルアップ抵抗器 | RRPU | 10 | NA | 50 | カム |
| デジタル1.8VだけGPIO @1.8V | プルダウン抵抗器 | RRPD | 10 | NA | 50 | カム |
| eMMC IO @1.8V の特長 | 入力低電圧 | VIL | VSS | NA | 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文: 注文 | V |
| eMMC IO @1.8V の特長 | 入力高圧 | VIH | 0.75*DVDDの | NA | DVDD | V |
| eMMC IO @1.8V の特長 | 出力低電圧 | VOL | VSS | NA | 0.45 | V |
| eMMC IO @1.8V の特長 | 出力高圧 | VOH | DVDD-0.45 | NA | DVDD | V |
| eMMC IO @1.8V の特長 | プルアップ抵抗器 | RRPU | 10 | NA | 50 | カム |
| eMMC IO @1.8V の特長 | プルダウン抵抗器 | RRPD | 10 | NA | 50 | カム |
| DDR IO(ディド・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ | 入力低電圧 | VIL | NA | NA | ヴェフ-0.14 | V |
| DDR IO(ディド・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ | 入力高圧 | VIH | フレフ+0.14 | NA | NA | V |
| DDR IO(ディド・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ | 出力ログ電圧 | VOL | NA | NA | 0.2 | V |
| DDR IO(ディド・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ | 出力高圧 | VOH | 0.25 | NA | NA | V |
| DDR IO(ディド・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ | 入力低電流 | IIL | -100/-500 | NA | 100/500 | 客室/ホット uA |
| DDR IO(ディド・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ディ・ | 入力高い流れ | IIH | -100/-500 | NA | 100/500 | 客室/ホット uA |

### 3.4 総合IO {#34-general-io}

|  | パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- | --- |
| デジタル 3.3V/1.8V GPIO @3.3V | 入力漏れ電流 | IPAD | DVDD=Max、VPAD=0VまたはDVDD | -10 | NA | 10 | uA |
| デジタル 3.3V/1.8V GPIO @3.3V | Schmitt Trigger操作用のHysteresis | VH |  | 電圧: 0.08* VDDO | NA | NA | V |
| デジタル 3.3V/1.8V GPIO @3.3V | 入力プルアップ抵抗器電流 | IRPU | VPAD = 0V | -20 | NA | -180 | uA |
| デジタル 3.3V/1.8V GPIO @3.3V | 入力プルダウン抵抗電流 | IRPD | VPAD = VDDO の | 20 | NA | 180 | uA |
| デジタル 3.3V/1.8V GPIO @1.8V | 入力漏れ電流 | IPAD | DVDD=Max、VPAD=0VまたはDVDD | -10 | NA | 10 | uA |
| デジタル 3.3V/1.8V GPIO @1.8V | Schmitt Trigger操作用のHysteresis | VH |  | 0.1* VDDOの | NA | NA | V |
| デジタル 3.3V/1.8V GPIO @1.8V | 入力プルアップ抵抗器電流 | IRPU | VPAD = 0V | -20 | NA | -180 | uA |
| デジタル 3.3V/1.8V GPIO @1.8V | 入力プルダウン抵抗電流 | IRPD | VPAD = VDDO の | 20 | NA | 180 | uA |
| デジタル1.8VだけGPIO @1.8V | 入力漏れ電流 | IPAD | DVDD=Max、VPAD=0VまたはDVDD | -10 | NA | 10 | uA |
| デジタル1.8VだけGPIO @1.8V | Schmitt Trigger操作用のHysteresis | VH |  | 0.1* VDDOの | NA | NA | V |
| デジタル1.8VだけGPIO @1.8V | 入力プルアップ抵抗器電流 | IRPU | VPAD = 0V | -20 | NA | -170 | uA |
| デジタル1.8VだけGPIO @1.8V | 入力プルダウン抵抗電流 | IRPD | VPAD = VDDO の | 20 | NA | 170 | uA |
| eMMC IO @1.8V の特長 | 入力漏れ電流 | IPAD | DVDD=Max、VPAD=0VまたはDVDD | -10 | NA | 10 | uA |
| eMMC IO @1.8V の特長 | Schmitt Trigger操作用のHysteresis | VH |  | 0.1* DVDD | NA | NA | V |
| eMMC IO @1.8V の特長 | 入力プルアップ抵抗器電流 | IRPU | VPAD = 0V | -20 | NA | -170 | uA |
| eMMC IO @1.8V の特長 | 入力プルダウン抵抗電流 | IRPD | VPAD = VDDO の | 20 | NA | 170 | uA |

VDDOとDVDDはIO供給を記述する。 負のプルアップ電流 MIN/MAX エントリは、ソースの位置を保持します。

### 3.5.1 入出力 {#351-int-pll}

| パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| 入力クロック周波数 | FFIN |  | 4.5 | - | 300 | MHz |
| 参照の頻度(FFIN/p) | FFREE |  | 4.5 | 7 | 12 | MHz |
| PLLの出力の頻度 | FFOUT |  | 35.2 | - | 4500 | MHz |
| VCOの出力頻度 | FFVCO |  | 2250 | - | 4500 | MHz |
| ロックの時間 | TLT | FFINとFFOUTの全ての範囲で測定。 リセットB=ハイ | - | - | 150 | サイクル |

### 3.5.2 FRAC PLL(FRAC PLL) {#352-frac-pll}

| パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| 入力クロック周波数 | FFIN |  | 6 | - | 300 | MHz |
| 参照の頻度(FFIN/p) | FFREE |  | 6 | 20 | 30 | MHz |
| PLLの出力の頻度 | FFOUT |  | 35.2 | - | 4500 | MHz |
| VCOの出力頻度 | FFVCO |  | 2250 | - | 4500 | MHz |
| ロックの時間 | TLT | FFINとFFOUTの全ての範囲で測定。 リセットB=ハイ | - | - | 500 | サイクル |

### 3.5.3 DDR PLLの特長 {#353-ddr-pll}

| パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| 入力クロック周波数 | FFIN |  | 6 | - | 300 | MHz |
| 参照の頻度(FFIN/p) | FFREE |  | 6 | 20 | 30 | MHz |
| PLLの出力の頻度 | FFOUT |  | 51.6 | - | 6600 | MHz |
| VCOの出力頻度 | FFVCO |  | 3300 | - | 6600 | MHz |
| ロックの時間 | TLT | FFINとFFOUTの全ての範囲で測定。 リセットB=ハイ | - | - | 500 | サイクル |

Note1: p は入力ディバイダーの値です。

### 3.6 PCIe2/SATA(PCIe2/SATA)の仕様 {#36-pcie2sata}

| パラメータ | シンボル | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- |
| 送信機 |  |  |  |  |  |
| 差動ピークピークピークTX出力電圧スイング | VTX_DIFF_PP | 800 | 1000 | 1200 | mV |
| 差動ピークピークピークピークピークピークピークピークピーク低電力TX出力電圧スイング | VTX_DIFF_PP_LOW | 400 | NA | 1200 | mV |
| 出力インピーダンス | RTX_DIFF_DC | 80 | 100 | 120 | オーム |
| 単一の終えられた出力抵抗の一致 | RTX_DC_OFFSET | NA | NA | 5 | % |
| 送信機出力共通モード電圧 | VTX_DC_CM | 400 | NA | 800 | mV |
| TXPとTXMの両時間とアンプの最大値の誤差 | VTX_CM_AC_PP_ACTIVE | NA | NA | 50 | mV |
| 受信機の検出の間に許可される電圧変化の量 | VTX_RCV_DETECT | NA | NA | 600 | mV |
| TXデエンファシス | VTX_DE_RATIO | 3.0 | 3.5 | 4.0 | dB |
| ACカップリングのコンデンサー(USB3.1/PCIe) | CAC_COUPLING | 75 | NA | 200 | nF |
| ACカップリングコンデンサ(SATA) | CAC_COUPLING | 6 | NA | 12 | nF |
| 出力上昇時間 20%から80% | トル | 25 | NA | NA | ps |
| 出力は20%から80%に落下時間 | TF | 25 | NA | NA | ps |
| 送信機の短絡の限界 | ITX_SHORT | NA | NA | 20 | mA |
| 出力差動のスカウ | TSKEW_DIFF | -15 | NA | 15 | ps |
| 受信機 |  |  |  |  |  |
| 入力電圧振動 | VRXDPP_C | 250 | NA | 1200 | mVpp |
| 入力差動インピーダンス | RRXD_C | 80 | 100 | 120 | ユム |
| 単一終了する入力抵抗の一致 | RRXD_C_MS | NA | NA | 5 | % |

### 3.7 MIPI CDPHYの特長 {#37-mipi-cdphy}

| パラメータ | シンボル | 説明 | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LP-RX | VIH | 論理1入力電圧 | すべての条件 | 880 | NA | NA | mV |
| LP-RX | VIL | 論理0入力電圧、ULPS州ではない | すべての条件 | NA | NA | 550 | mV |
| スクワットの口径測定 | ツクエスケーラ(初期) | 送信機が初期のスキュー校正モードのスカウキャリブレーションパターンを駆動する期間 | >1.5Gbps | NA | NA | 100 | スタッフ |
| スクワットの口径測定 | ツクエスケーラ(初期) | 送信機が初期のスキュー校正モードのスカウキャリブレーションパターンを駆動する期間 | >1.5Gbps | 2^15 | NA | NA | UI |
| スクワットの口径測定 | ツケスカル(ペリオディク) | 送信機が周期的なスキュー口径測定モードのスカウキャリブレーションパターンを運転する期間 | >1.5Gbps (任意) | NA | NA | 10 | スタッフ |
| スクワットの口径測定 | ツケスカル(ペリオディク) | 送信機が周期的なスキュー口径測定モードのスカウキャリブレーションパターンを運転する期間 | >1.5Gbps (任意) | 2^13 | NA | NA | UI |

### 3.8 MIPI CSI DPHYの特長 {#38-mipi-csi-dphy}

| パラメータ | シンボル | 分 | タイプ | マックス | 単位 |
| --- | --- | --- | --- | --- | --- |
| 450 MHzを越えて共通のモード干渉 | ΔVCMRX (HF) | NA | NA | 100 | mV |
| 450 MHzを越えて共通のモード干渉 | ΔVCMRX (HF) | NA | NA | 50 | mV |
| 共通のモード干渉 50MHz- 450MHz | ΔVCMRX (LF) | -50 | NA | 50 | mV |
| 共通のモード干渉 50MHz- 450MHz | ΔVCMRX (LF) | -25 | NA | 25 | mV |
| 共通モード終了 | CCM | NA | NA | 60 | pF |
| 入力パルス拒絶 | eSPIKE | NA | NA | 300 | ヴィデオ |
| 最小パルス幅応答 | TMIN-RX | 20 | NA | NA | ns |
| ピーク干渉振幅 | VINT | NA | NA | 200 | mV |
| 干渉周波数 | fINT | 450 | NA | NA | MHz |

### 3.9 サラデック {#39-saradc}

| パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| 解像度 |  |  | NA | 12 | NA | ビット |
| Anglog入力範囲 | AIN |  | AVSS18 | NA | AVDD18 | V |
| 差動非線形性 | DNL | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±1.0 | ±3.0 | LSB |
| Integral 非線形性 | INL | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±2.0 | ±6.0 | LSB |
| トップオフセット電圧エラー | EOT | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±10 | ±20 | LSB |
| 最下オフセット電圧誤差 | EOB | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±10 | ±20 | LSB |

### 3.10 TSADCの {#310-tsadc}

| パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| 精度 -40°C〜125°C | TJACC | 臨時雇用者:-40 _ 125°C 供給:1.62V _ 1.98V | NA | ±3 | ±5 | ℃ |
| センシング温度範囲 | TRANGE |  | -40 | 25 | 125 | ℃ |
| 解像度 | TLSB |  | NA | 1 | NA | ℃ |

## 4. . 熱管理 {#4-thermal-management}

信頼性および操作のために、絶対最高の接合温度は下方に残さなければなりません 125°C . . . パッケージの熱値はシミュレーション参照であり、物理的テストに対してチェックする必要があります。 参照 PCBに10の層、次元があります 200mm x 130mm , で 25°C 周囲。

| パラメータ | シンボル | 典型的な | ユニット |
| --- | --- | --- | --- |
| 接合部から周囲熱抵抗 | 𝜽 𝑱𝑨 | 8.2 | (℃/𝑾) |
| ジャンクション・ツー・ボードの熱抵抗 | 𝜽 𝑱𝑩 | 3.7 | (℃/𝑾) |
| 接合部対ケース熱抵抗 | 𝜽 𝑱𝑪 | 0.01 | (℃/𝑾) |

## バージョンの調整 {#version-reconciliation}

Rev1.0 周囲の動作範囲は-20 to85°Cであった; Rev1.2 は0〜80°C を指定する。 これらは、変更可能なボードの評価ではなく、異なるバージョンの制限です。 Rev1.2はLPDDR5X、表示/出力のタイミングの条件およびRK3588S2-DVを加えます。 古い絶対/推奨GPIOレールラベルPMUIO2_1V8/VCCIO2_1V8/VCCIO4_1V8/VCCIO5_1V8/VCCIO6_1V8は同じ数値の限界とPMUIO2/VCCIO2/VCCIO4/987009783VCCIO5/VCCIO6になります。 旧出典は、LPDDR4/LPDDR4X/LPDDR5 のみを記載しました。

## ソース資格 {#source-qualifications}

ブロック図は6つのSPIブロックをラベル付けします。 §1.2.13は5つのSPIコントローラーSPI0–SPI4を指しています。 ソースは条件なしで2つのHF共通モード干渉のmaximaおよび2つのLFの範囲を与えます;すべての列は残ります。 絶対最大接合温度は、テーブルの125°Cであり、熱予報は125°Cが必要です。 このデータシートは、登録マップのチャプターは提供していません。

## 公式リファレンス {#official-references}

- [ArmSoM](https://docs.armsom.org/)
- [Rockchip](https://www.rock-chips.com/)

{% endraw %}
