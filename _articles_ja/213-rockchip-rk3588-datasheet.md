---
title: RockchipRK3588データシート:仕様、ピン、電気限界
description: RockchipRK3588データシート:仕様、ピン、電気限界 — Rev 2.0 / Rev 1.7
excerpt: RockchipRK3588データシート:仕様、ピン、電気限界
translation_key: 213-rockchip-rk3588-datasheet
slug: 213-rockchip-rk3588-datasheet
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- データシート
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3588データシート:仕様、ピン、電気限界

このArmSoMプラットフォームのリファレンスは、ボードの互換性の要求ではなく、RK3588チップを記述しています。 正確なデバイス、回路図、パワーレール、BSP を確認します。 数値と性能データはRockchip参照材料であり、ArmSoMハードウェアテストは行いません。 SDK やカーネルのバージョンを指定しない

ソース: RK3588データシートRev 2.0 (2025-04-25、CNディレクトリファイル、35ページ)およびRev 1.7(2023-11-17、ENディレクトリファイル、34ページ)。 どちらも英語のオリジナルです。 Rev 2.0 はプライマリです。古い違いは以下に保持されます。 数字は全て英語のRev 2.0オリジナルから。

## 1.1 {#11}

RK3588 ARMベースのPC、エッジコンピューティングデバイス、パーソナルモバイルインターネットデバイスなどのデジタルマルチメディアアプリケーション向けの低電力、高性能プロセッサです。 NEONコプロセッサーで、それぞれ4コアと4コアのCortex-A76コアを統合します。 ハードウェアエンジンは、要求の厳しいアプリケーションを加速します。 ビデオ解読はH.265および VP9 8K@30fpsの8K@60fps、H.264、および AV1 4K@60fpsで H.264とH.265エンコーディングは、8K@30fpsをサポートしています。高品質のJPEGエンコーディング/デコードと専用の画像のプリプロセスとポスト処理も統合されています。 3D GPUはOpenGLES 1.1、2.0、3.2、OpenCLを2.2、Vulkan 1.2まで対応しています。 MMU を搭載した専用の 2D エンジンで、ディスプレイ操作を加速します。 ハードウェアベースのISPは、最大48メガピクセルをサポートし、HDR、3A、LCS、3DNR、2DNR、シャープニング、デヘイズ、魚眼補正、ガンマ補正を加速します。 NPUは混合されたサポートします INT4/INT8/INT16/FP16 業務と業務 6 TOPS ;TensorFlow、MXNet、PyTorch、Caffeのモデルを変換することができます。 4チャンネルの外部メモリインターフェースがサポート LPDDR4/LPDDR4X/LPDDR5/LPDDR5X 帯域幅の要求。 包括的な周辺インターフェースセットは、フレキシブルなアプリケーションをサポートします。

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

ビデオ入力。 それぞれDPHY/CPHYコンボPHYsはそれぞれDPHY 1.2 (4車線、2.5Gbps/車)またはCPHY 1.1 (3車線、2.5Gsps/車線)のいずれかを使用します。 それぞれ4つの付加的なCSI DPHY 1.2単位は2.5Gbps/laneで2車線を提供します;組は4車線に結合します。 カメラの組み合わせは、2 DCPHY + 4 2レーン CSI DPHY = 6 カメラ; 2 DCPHY + 1 4レーン + 2 レーン CSI DPHY = 5; または 2 DCPHY + 2 4 レーン CSI DPHY = 4。 1つの標準8/10/12/16ビットDVPは、150MHz、BT.601/BT.656/BT.1120まで、構成可能なpixel_clk/hsync/vsyncの極性を受け付けます。 シングルポートHDMI 2.0 RX PHYは、サイドバンドチャネルなしで4レーンを持っています。 HDMI 2.0 レート スパン 3.4-6Gbps;HDMI 1.4 は 250Mbps–3.4Gbps にスパンします。 HDMI 2.0 は 2160p@60Hz RGB/YCbCr4:4:4/YCbCr4:2:2 のためにスクランブル TMDS を使用し、YCbCr4:2:0 はリンク速度の下の 2160p@60Hz のために支えます。 HDMI 1.4bは、1080p@120Hz、3840x2160p@24/25/30Hz、4096x2160p@24Hz、および340MHz TMDSクロックまでの3DモードまでのすべてのCEA-861-Eフォーマットをサポートしています。 HDCP2.3.1.4 対応

## 1.2.9 {#129}

イメージ信号プロセッサ。 VICAPは、BT601 / BT656 / BT1120と6つのMIPI CSI / DSIインターフェイスをそれぞれ4つのIDまでサポートしています。 CSIフォーマットRAW8/10/12/14およびYUV422。 HDR仮想チャンネル、識別コード、ラインカウンターモード。 ISP0/1までのRAWパススルー。 デュアルISP、32M 6528x4898@30、または16M 4672x3504@30と1つのISPで最大入力は48M 8064x6048@15です。 処理には3Aの統計(AE/ヒストグラム、AF、AWB)、FPN固定パターン騒音除去、BLCの黒レベル補正、DPCC静的/動的欠陥ピクセル - 膀胱補正、PDAF相変異オートフォーカス、LSCレンズシェーディング、Bayer-2DNR空間/Bayer-3DNRの一時的な生の消毒、CACクロマチック - 補正、 3フレームHDRのmerging、DRCの動的範囲の圧縮/トンのマッピング、GIC緑のimbalanceの訂正、クロム処理の訂正、CCM/CSM色のマトリックスおよびRGB2YUVの出力ガンマの訂正、自動解凍/効果の強化、顧客3DLUTパレット、横だけLDCHレンズ排出の訂正、YUV-2DNRの空間のdenoising、 シャープニングと境界フィルタリング、CMSKプライバシーマスク、ローカルGAIN、ISPは複数のセンサーで再利用します。 Fisheyeの訂正はラスターYUV422SP/YUV422I/YUV420SPを受け入れ、同じラスターのフォーマットかFBCE YUV422SP/YUV420SPを出力します。 格子密度は16x8か32x16の4までの減少の要因です128x128–4095x4095、bicubic Yおよびbilinear Cの補間。

## 1.2.10 {#1210}

インターフェイスを表示します。 HDMI/eDP TXコンボは、各サポートx1/x2/x4をインターフェイスしますが、HDMIとeDPは同じインターフェイスで同時に動作しません。 HDMI FRL レート:3/6/8/10/12Gbps; eDP:1.62/2.7/5.4Gbps。 HDMIは7680x4320@60Hz、eDP 4K@60Hzに達します。 HDMIは10ビット、DSC1.2aおよびHDCP2.3までのRGB/YUVを支えます;eDPはRGB/YCbCr4:4/YCbCr4:2、部品ごとの8/10ビットおよびHDCP1.3を支えます。 HDMI タイミングは CTA-861 に従うべきです; 標準外タイミングのために、HSYNC/HBP/HFP は 4 つのピクセルに合わせるべきです。 2つのDP TX1.4aインターフェイスはUSB3.1 Gen1と結合し、1/2/4レーン、1.62/2.7/5.4/8.1Gbpsのシリアライズ、10ビットまでの7680x4320@30Hz、RGB/YUV、SST、タイプC DPのAltモードおよびHDCP2.3/1.3を支えます。 CTA-861のタイミングを追って、標準外HSYNC/HBP/HFPミニマは16ピクセルです。 2つのMIPIインターフェイスはDPHY2.0を4レーンで支えます 4.5Gbps/laneかCPHY1.1まで3つのtriosと4K@60Hzの左右の二重表示モード、RGB 10ビットおよびDSC1.1/1.2aまでのRGB。 HSYNC/HBP/HFP のミニマは 4 つのピクセルです; HTOTAL/HACTIVE は 4 つのピクセルに合わせなければなりません; HSYNC/HBP/HFP はまた 4 つのピクセルに合わせるべきです(この最後の推薦の綴りの HYSNC を)。 BT.1120出力は1920x1080@60Hzおよび150MHzまで支えます。

## 1.2.11 {#1211}

ビデオ出力プロセッサ。 最高の出力:ビデオ ポート0 7680x4320@60Hz;ポート1およびポート2各4096x4320@60Hz;ポート3 2048x1080@60Hz。 クラスタ0/1/2/3 各サポート4096x4320の入出力、AFBCD、RGB/YUV/YUYVの4–1/4および回転をスケーリング。 ESMART0/1/2/3 各サポート4096x4320の入出力、RGB/YUV/YUYVのスケール8–1/8および4地域。 オーバーレイは、RGBまたはYUVで最大8層(クラスター+4つのESMART)を組み合わせます。 後処理はHDR10/HLG、HDR2SDR/SDR2HDRおよび3D-LUT/P2I/CSC/BCSH/DITHER/CABC/GAMMA/COLORBARを支えます。 書き込みバックは、ARGB8888 / RGB888 / RGB565 / YUV420を1920x1080まで使用しています。 VOP タイミングは、HACTIVE を 4 ピクセルに合わせる必要があります。 分割モードでは、MIPIデュアルチャンネルモードまたはYUV420、POST HSYNC / HBP / HFPは2ピクセルに合わせなければなりません。 MIPI DSCのビデオ モードはPST HSYNC/HBP/HFPを少なくとも16ピクセルおよびDSC_SYS_CTRL HSYNC/HBP/HFPを少なくとも8ピクセル要求します。

## 1.2.12 {#1212}

オーディオインターフェイス。 8チャンネル I2S0 は 8 TX または 8 RX チャネルまで対応します。I2S1 は 8 TX および 8 RX チャネルまで対応しています。 両方とも16-32ビット解像度、192kHz、ソフトウェア選択可能なマスター/スレーブ、I2Sノーマル/左/右調整、PCM初期/late1/late2/late3およびTDMノーマル、ハーフサイクル/ワンサイクル/ 2サイクル左シフトまたは右シフト。 I2S/PCM/TDMは同時に動作しません。 I2S2/I2S3 各サポート2 TXと2 RXチャンネル、16-32ビット、192kHz、プログラム可能なマスター/スレーブ、同じ3 I2Sと4 PCMフォーマット; I2SとPCMは同時に実行できません。 SPDIF0/1は1つの32ビットの場所に2つの16ビットのサンプルを、出力バイフェーズのステレオ、32ビット 緩衝で左/右に16–31ビット データ、移動の線形PCM 16/20/24ビットおよびサポート非線形PCMを詰めます。 PDM0/1は、最大8チャンネル、16～24ビット解像度、192kHzおよびマスターがモードを受信します。 デジタル オーディオ コーデックには、DAC チャネルとボリューム制御ごとの 3 つの混合モード、16 ビット サンプリング、I2S/PCM マスター/スレーブ、2 つのデジタル DAC チャネルと 2 つのデジタル DAC チャネルがあります。 VADはI2S/PDMの音声データを読み込み、振幅を検出し、マイクロホン配列データを保存し、組み合わせたレベルの中断をサポートします。

## 1.2.13 {#1213}

接続性。 SDIOは4ビットバスでSDIO3.0をサポートしています。 10/100/1000MbpsおよびRMIIの2つのGMACsサポートRGMIIは10/100Mbps、完全か半二重で、支えます。 USB3.1 Gen1 (USB3.2 Gen1 と USB3.0 に相当) は、5Gbps に達する。 2つのOTGインターフェイス、USB3OTG_0/1は、DP TXと結合します;1つのホスト・インタフェース、USB3OTG_2は、PIPE PHY2と結合します。 コンプライアンス:USB3.0リビジョン1.0、USB2.0を除くUSB3OTG_2、xHCI1.1。 転送には、ストリーム、中断、および非連続で制御、バルクが含まれます。同時入力/出力がサポートされています。 記述子キャッシュとデータプリフェッチは、高レイテンシシステムの性能を向上させます。 USB3OTG_2 と USB3.1 U0/U1/U2/U3 を除く、電源管理は USB2.0 LPM をサポートしています。 デバイス機能により、最大10 INおよび6 OUTエンドポイント、制御エンドポイント0を含む各カウントが提供されます。最大16の転送リソース、1つのエンドポイントまで。アプリケーション/USBセット構成モードの柔軟なエンドポイント構成。ハードウェアERDYとバースト処理。自動コントローラーデータの動きによるストリームベースのバルクエンドポイント。データのバッファを使用してインスタンス化エンドポイント; バッファインフルエンザをサポートした柔軟な記述子、バッファインフルエンザモード、複数の転送、 同時/制御転送と散乱バッファリング。 xHCIホストは、最大64デバイス、1つのストラクター、USB2.0ポートを除く1つのUSB3OTG_2、1つのスーパースピードポートと標準/オープンソースxHCI /クラスドライバをサポートしています。 DRDの特徴は静的な装置/ホスト操作およびIDベースのUSB3.1/USB2.0 OTG A/B操作;USB3OTG_2はUSB3.1 Gen1だけを支えます。 SRP、HNP、RSPはサポートしていません。 USB2.0 PHYは電池充満検出を支えます;USB3OTG_0/1サポート タイプC/DPの Altモード;USB3OTG_2 PHYはPCIe/SATAを共有します。 2つのUSB2.0ホストはUSB2.0に、サポート高/フル/低速480/12/1.5MbpsおよびEHCI1.0/OHCI1.0a従います。 3つのコンボのPIPE PHYsサポートPCIe2.1/SATA3.0/USB3.1のコントローラー:PHY0およびPHY1はそれぞれSATAかPCIe2.1を選びます;PHY2はSATA、PCIe2.1またはUSB3.1 Gen1を選びます。 各PCIe2.1インターフェイスは5Gbpsで1レーンを、PCI Express Base2.1に続いてRoot Complexだけを支えます。 各SATAインターフェイスに1つの6Gbpsの港が、eSATAを支え、シリアルATA3.1/AHCI1.3.1に従います。 PCIe3.0は、ベース3.0、RC / EPをサポート、2.5Gbps(1.1)、5Gbps(2.1)および8Gbps(3.0;ソースプリント8Gps)、および1x4、2x2、4x1または1x2x1x1x1レーンとしての集計/防爆をフォローします。 SPI は、ソースの「6 コントローラー (SPI0–SPI4)」として、未解決のカウント/範囲の不整合性; 2 つのチップ選択出力とソフトウェア選択可能なシリアルマスター/スレーブがサポートされています。 Nine I2C マスター I2C0-I2C8 サポート 7/10 ビットのアドレス指定およびプログラム可能な時計 100kbit/s 標準モードか 400kbit/s の最高モード。 それぞれ10 UARTs UART0–UART9にそれぞれ別の64バイトTX/RX FIFOs、5/6/7/8ビットは/受諾、標準的な開始/停止/parityの4MbpsおよびすべてのUARTsの自動流れ制御のための選択可能な入力クロックを送信します。

## 1.2.14 {#1214}

その他の機能。 複数のGPIOグループが、すべてのGPIO、レベル/エッジのトリガー、構成可能なレベルの極性、上昇/落下/ブースエッジのサポートを中断し、選択可能な弱プルアップ/プルダウンと駆動強度。 TS-ADCは、ユーザー定義と自動モードをサポートしています。 ユーザ定義モードでは、start_of_conversionはソフトウェア制御やハードウェア生成が完全に行われます。 自動モードはプログラム可能な高/低警報中断のしきい値およびシステム保存の温度を提供します。 セブンTS-ADCチャンネルは、独自に構成可能な温度基準を持っています。範囲は、-40-125°C、解像度1°Cです。 SARADCは12ビット解像度で1MS/s/8シングルエンド入力まで対応しています。 OTPは、32Kbitを4kアドレス空間非保護(ソース用語保持)で提供しています。 セキュアモードは、読み書きやプログラムの単語マスクをサポートしています。プログラミングは32ビットで、ほとんどの16ワードで読みます。読み込み/プログラムのステータスは読みやすく、失敗したプログラムのアドレスが記録されます。 パッケージ: FCBGA1088L、ボディ23mm x 23mmの球の直径0.36mmのピッチ0.65mm。

## 1.3 ブロック図 {#13-block-diagram}

![1-1. . ブロック図(英語オリジナル)](/docs/rockchip-rk3588-datasheet/images/figure-1-1.webp)

1-1. . ブロック図(英語オリジナル)

追加図ラベル:1MB共有メモリ、6 PVTMブロック、SPDIFブロック2個、システムレジスタ、組み込みSRAM、ROM、OTP。 図は、SD3.0/MMC4.5 をラベル付けし、§1.2.2 は MMC4.51 を指定します。 これらのラベルは区別し続けます。

## 2. . パッケージ情報 {#2-package-information}

### 2.1 注文 {#21-ordering}

RK3588およびRK3588-Dは皿によって600PCSとして供給されるRoHS迎合的なFCBGA1088L装置です。 RK3588はアプリケーションプロセッサです。 RK3588-Dは、Dolby機能を追加します。

### 2.2 注目のトップ {#22-top-marking}

Rockchip = ブランド; RKXXXX = チップ名; ABC = サブコントラクターコード; XXXXXX = ロット番号を死ぬ; DEFG = 日付コード; NXXX FXX = OSATサブロット情報. コーナーマーカーは最初のピンを識別します。

![2-1. インフォメーション パッケージマーク(英語オリジナル)](/docs/rockchip-rk3588-datasheet/images/figure-2-1.webp)

2-1. インフォメーション パッケージマーク(英語オリジナル)

### 2.3 寸法 {#23-dimensions}

![2-2. . パッケージトップビュー(英語オリジナル)](/docs/rockchip-rk3588-datasheet/images/figure-2-2.webp)

2-2. . パッケージトップビュー(英語オリジナル)

![2-3. . パッケージの最下図(英語オリジナル)。](/docs/rockchip-rk3588-datasheet/images/figure-2-3.webp)

2-3. . パッケージの最下図(英語オリジナル)。

![2-4. . パッケージ側ビュー(英語オリジナル)](/docs/rockchip-rk3588-datasheet/images/figure-2-4.webp)

2-4. . パッケージ側ビュー(英語オリジナル)

![2-5. . パッケージ寸法(英語オリジナル)](/docs/rockchip-rk3588-datasheet/images/figure-2-5.webp)

2-5. . パッケージ寸法(英語オリジナル)

| シンボル | 最小mm | チップ mm | 最高 mm | 最低のインチ | Typ のインチ | 最高のインチ |
| --- | --- | --- | --- | --- | --- | --- |
| A | 1.727 | 1.885 | 2.043 | 0.068 | 0.074 | 0.080 |
| A1 | 0.20 | 0.25 | 0.30 | 0.008 | 0.010 | 0.012 |
| A2 | 1.485 | 1.635 | 1.785 | 0.058 | 0.064 | 0.070 |
| c | 0.56 | 0.66 | 0.76 | 0.022 | 0.026 | 0.030 |
| D | 22.90 | 23.00 | 23.15 | 0.902 | 0.906 | 0.911 |
| E | 22.90 | 23.00 | 23.15 | 0.902 | 0.906 | 0.911 |
| D1 | — | 21.45 | — | — | 0.844 | — |
| E1 | — | 21.45 | — | — | 0.844 | — |
| e | — | 0.65 | — | — | 0.026 | — |
| b | 0.31 | 0.36 | 0.41 | 0.012 | 0.014 | 0.016 |

デッサンはこれらの非割れた許容(mm/インチ): aaa 0.20/0.008; ccc 0.35/0.014; ddd 0.15/0.006; eee 0.20/0.008; fff 0.08/0.003; MD/ME=34/34。 上記はNOMのオリジナルに準じる寸法列です。

### 2.4～2.5 湿気感度と球材 {#2425-moisture-sensitivity-and-ball-material}

MSL3; 鉛の終わり/球材料 SnAgCu。

### 2.6 ピンリストの完全リスト {#26-complete-pin-list}

表2-1、ソースページ20〜28。 シグナル名と多重化の代替手段は、リテラル識別子です。

| ピン名 | ピン | ピン名 | ピン |
| --- | --- | --- | --- |
| VSS_1 | A1 | VSS_12 | C5 |
| DDR_CH1_DQ10_C | A2 | VSS_13 | C6 |
| DDR_CH1_DQ8_C | A3 | VSS_14 | C7 |
| DDR_CH1_DQ14_C | A4 | VSS_15 | C8 |
| DDR_CH1_DQ12_C | A5 | VSS_16 | C9 |
| DDR_CH1_DQ4_C | A6 | DDR_CH0_DQ15_B | D1 |
| DDR_CH1_DQ6_C | A7 | DDR_CH0_DQ8_B | D2 |
| DDR_CH1_DQ0_C | A8 | VSS_34 | D3 |
| DDR_CH1_DQ2_C | A9 | DDR_CH1_DM1_C | D4 |
| DDR_CH1_A4_C | A10 | DDR_CH1_DQS1N_C | D5 |
| VSS_2 | A11 | DDR_CH1_WCK1P_C | D7 |
| DDR_CH1_CKB_C | A12 | DDR_CH1_DQS0N_C | D9 |
| DDR_CH1_CKB_D | A13 | DDR_CH1_A6_C | D10 |
| VSS_3 | A14 | DDR_CH1_LP4/4X_CKE0/LP5_CS0_C | D11 |
| DDR_CH1_A4_D | A15 | DDR_CH1_A3_C | D13 |
| DDR_CH1_DQ2_D | A16 | DDR_CH1_A6_D | D14 |
| DDR_CH1_DQ0_D | A17 | DDR_CH1_LP4/4X_CKE0/LP5_CS0_D | D16 |
| DDR_CH1_DQ6_D | A18 | DDR_CH1_WCK0N_D | D17 |
| DDR_CH1_DQ4_D | A19 | DDR_CH1_LP4/4X_CS1_D | D19 |
| DDR_CH1_DQ12_D | A20 | DDR_CH1_DM0_D | D20 |
| DDR_CH1_DQ14_D | A21 | DDR_CH1_DQS1P_D | D21 |
| DDR_CH1_DQ8_D | A22 | DDR_CH1_DM1_D | D22 |
| DDR_CH1_DQ10_D | A23 | VSS_35 | D23 |
| PCIE30X1_1_CLKREQN_M2/DP0_HPDIN_M2/I2C2_SDA_M4/UART6_RX_M1/SPI4_MISO_M2/GPIO1_A0_d | A24 | VSS_36 | D24 |
| PCIE30X1_1_WAKEN_M2/DP1_HPDIN_M2/SATA1_ACT_LED_M1/I2C2_SCL_M4/UART6_TX_M1/SPI4_MOSI_M2/GPIO1_A1_d | A25 | PDM1_SDI2_M1/PCIE30X4_WAKEN_M3/SPI0_MISO_M2/GPIO1_B1_d | D25 |
| VOP_POST_EMPTY/I2C4_SDA_M3/UART6_RTSN_M1/PWM0_M2/SPI4_CLK_M2/GPIO1_A2_d | A26 | PDM1_SDI3_M1/PCIE30X4_PERSTN_M3/UART4_RX_M2/SPI0_MOSI_M2/GPIO1_B2_d | D26 |
| HDMI_TX1_SDA_M2/I2C4_SCL_M3/UART6_CTSN_M1/PWM1_M2/SPI4_CS0_M2/GPIO1_A3_d | A27 | PDM1_CLK1_M1/PCIE30X1_0_WAKEN_M2/SATA0_ACT_LED_M1/UART4_TX_M2/SPI0_CLK_M2/GPIO1_B3_d | D27 |
| PCIE30_PORT1_REF_CLKP | A28 | I2S0_SDI0/GPIO1_D4_d | D28 |
| PCIE30_PORT1_TX0N | A30 | PDM0_CLK0_M0/I2C4_SDA_M4/PWM15_IR_M2/GPIO1_C6_d | D29 |
| PCIE30_PORT1_RX0N | A32 | I2S0_LRCK/I2C2_SCL_M3/UART4_RTSN/GPIO1_C5_d | D30 |
| PCIE30_PORT1_RESREF | A33 | VSS_37 | D31 |
| VSS_4 | A34 | PCIE30_PORT0_TX0P | D32 |
| DDR_CH0_DQ14_A | AA1 | PCIE30_PORT0_TX0N | D33 |
| DDR_CH0_DQ15_A | AA2 | DDR_CH0_DQ13_B | E1 |
| VSS_248 | AA3 | DDR_CH0_DQ14_B | E2 |
| DDR_CH0_DQS1N_A | AA4 | VSS_38 | E3 |
| DDR_CH0_DQS1P_A | AA5 | DDR_CH0_DM1_B | E4 |
| VSS_249 | AA6 | DDR_CH1_DQS1P_C | E5 |
| VCCIO2_1V8 | AA7 | VSS_39 | E6 |
| AVSS_15 | AA8 | DDR_CH1_WCK1N_C | E7 |
| HDMI/eDP_TX0_VDD_0V75 | AA9 | VSS_40 | E8 |
| AVSS_16 | AA10 | DDR_CH1_DQS0P_C | E9 |
| VSS_250 | AA11 | DDR_CH1_RESET_C | E10 |
| VDD_GPU_MEM_0 | AA12 | DDR_CH1_LP4/4X_CKE1/LP5_CS1_C | E11 |
| VDD_GPU_0 | AA13 | VSS_41 | E12 |
| VDD_GPU_7 | AA14 | DDR_CH1_A2_C | E13 |
| VDD_GPU_11 | AA15 | DDR_CH1_A3_D | E14 |
| VSS_251 | AA16 | DDR_CH1_LP4/4X_CKE1/LP5_CS1_D | E16 |
| VSS_252 | AA17 | DDR_CH1_WCK0P_D | E17 |
| VSS_253 | AA18 | VSS_42 | E18 |
| VSS_254 | AA19 | DDR_CH1_LP4/4X_CS0_D | E19 |
| VSS_255 | AA20 | VSS_43 | E20 |
| VSS_256 | AA21 | DDR_CH1_DQS1N_D | E21 |
| VSS_257 | AA22 | VSS_44 | E22 |
| VSS_258 | AA23 | VSS_45 | E23 |
| VSS_259 | AA24 | PDM1_CLK0_M1/PCIE30X1_0_PERSTN_M2/UART7_RX_M2/SPI0_CS0_M2/GPIO1_B4_u | E24 |
| MIPI_CSI1_AVCC0V75 | AA25 | PCIE30X1_0_CLKREQN_M2/UART7_TX_M2/SPI0_CS1_M2/GPIO1_B5_u | E25 |
| MIPI_CSI1_AVCC1V8 | AA26 | MIPI_CAMERA1_CLK_M0/SPDIF0_TX_M0/PCIE30X2_WAKEN_M3/HDMI_RX_HPDIN_M2/I2C5_SCL_M3/UART1_TX_M1/GPIO1_B6_u | E26 |
| HDMI_TX0_HPD_M1/PCIE30X2_PERSTN_M2/HDMI_RX_HPDIN_M1/MCU_JTAG_TCK_M1/UART9_RX_M2/SPI0_CS0_M3/GPIO3_D4_d | AA27 | MIPI_CAMERA2_CLK_M0/SPDIF1_TX_M0/PCIE30X2_PERSTN_M3/HDMI_RX_CEC_M2/SATA2_ACT_LED_M1/I2C5_SDA_M3/UART1_RX_M1/PWM13_M2/GPIO1_B7_u | E27 |
| GMAC1_PTP_REF_CLK/HDMI_TX1_HPD_M1/I2C3_SCL_M1/SPI1_MOSI_M1/GPIO3_B7_d | AA28 | I2S0_SDI1/PDM0_SDI3_M0/I2C1_SDA_M4/UART4_RX_M0/PWM1_M1/SPI1_CS0_M2/GPIO1_D3_d | E28 |
| GMAC1_TXD2/SDIO_D0_M1/I2S3_MCLK/FSPI_D0_M2/I2C6_SDA_M4/PWM10_M0/SPI4_MISO_M1/GPIO3_A0_u | AA29 | I2S0_SDO0/I2C4_SCL_M4/UART4_CTSN/GPIO1_C7_d | E29 |
| GMAC1_TXD3/SDIO_D1_M1/I2S3_SCLK/AUDDSM_LN/FSPI_D1_M2/I2C6_SCL_M4/PWM11_IR_M0/SPI4_MOSI_M1/GPIO3_A1_u | AA30 | PDM0_CLK1_M0/I2C2_SDA_M3/PWM11_IR_M2/SPI4_CS1_M0/GPIO1_C4_d | E30 |
| VSS_260 | AA31 | I2S0_SCLK/I2C6_SCL_M1/UART3_CTSN/PWM7_IR_M2/SPI4_CS0_M0/GPIO1_C3_d | E31 |
| EMMC_D5/I2C1_SDA_M3/UART5_TX_M2/GPIO2_D5_u | AA32 | VSS_46 | E32 |
| EMMC_D3/FSPI_D3_M0/GPIO2_D3_u | AA33 | PCIE30_PORT0_REF_CLKP | E33 |
| EMMC_RSTN/I2C2_SCL_M2/UART5_RTSN_M1/GPIO2_A3_d | AA34 | PCIE30_PORT0_REF_CLKN | E34 |
| DDR_CH0_DQ9_A | AB1 | DDR_CH0_DQ4_B | F1 |
| DDR_CH0_DQ8_A | AB2 | DDR_CH0_DQ12_B | F2 |
| VSS_261 | AB3 | VSS_47 | F3 |
| DDR_CH0_DM1_A | AB4 | DDR_CH0_DQS1N_B | F4 |
| VSS_262 | AB5 | DDR_CH0_DQS1P_B | F5 |
| AVSS_17 | AB6 | VSS_48 | F7 |
| AVSS_18 | AB7 | DDR_CH1_DM0_C | F8 |
| AVSS_19 | AB8 | VSS_49 | F9 |
| HDMI/eDP_TX0_AVDD_0V75 | AB9 | VSS_50 | F10 |
| AVSS_20 | AB10 | VSS_51 | F11 |
| VSS_263 | AB11 | DDR_CH1_A1_C | F12 |
| VDD_GPU_MEM_1 | AB12 | VSS_52 | F13 |
| VDD_GPU_1 | AB13 | VSS_53 | F14 |
| VDD_GPU_6 | AB14 | VSS_54 | F15 |
| VDD_GPU_10 | AB15 | VSS_55 | F16 |
| VSS_264 | AB16 | DDR_CH1_ZQ_D | F18 |
| VSS_265 | AB17 | VSS_56 | F19 |
| VSS_266 | AB18 | VSS_57 | F20 |
| VSS_267 | AB19 | VSS_58 | F21 |
| VSS_268 | AB20 | VSS_59 | F22 |
| VDD_NPU_6 | AB21 | VSS_60 | F23 |
| VDD_NPU_5 | AB22 | MIPI_CAMERA3_CLK_M0/HDMI_RX_SCL_M2/I2C8_SCL_M2/UART1_RTSN_M1/PWM14_M2/GPIO1_D6_u | F24 |
| VDD_NPU_2 | AB23 | MIPI_CAMERA4_CLK_M0/PCIE30X2_CLKREQN_M3/HDMI_RX_SDA_M2/I2C8_SDA_M2/UART1_CTSN_M1/PWM15_IR_M3/GPIO1_D7_u | F25 |
| VSS_269 | AB24 | I2S0_SDO1/I2C7_SCL_M0/UART6_TX_M2/SPI1_MISO_M2/GPIO1_D0_d | F26 |
| MIPI_CSI0_AVCC0V75 | AB25 | I2S0_SDO2/I2S0_SDI3/PDM0_SDI1_M0/I2C7_SDA_M0/UART6_RX_M2/SPI1_MOSI_M2/GPIO1_D1_d | F27 |
| MIPI_CSI0_AVCC1V8 | AB26 | I2S0_SDO3/I2S0_SDI2/PDM0_SDI2_M0/I2C1_SCL_M4/UART4_TX_M0/PWM0_M1/SPI1_CLK_M2/GPIO1_D2_d | F28 |
| VSS_270 | AB27 | I2S0_MCLK/I2C6_SDA_M1/UART3_RTSN/PWM3_IR_M2/SPI4_CLK_M0/GPIO1_C2__d | F30 |
| PCIE30X4_BUTTON_RSTN/DP1_HPDIN_M0/MCU_JTAG_TMS_M1/UART9_TX_M2/PWM11_IR_M3/SPI0_CS1_M3/GPIO3_D5_d | AB28 | VSS_61 | F31 |
| VSS_271 | AB29 | PCIE30_PORT0_RX1P | F32 |
| GMAC0_PPSTRING/FSPI_CS1N_M1/HDMI_TX1_SCL_M0/I2C4_SCL_M1/UART7_TX_M0/GPIO2_B5_u | AB30 | PCIE30_PORT0_RX1N | F33 |
| GMAC0_PTP_REFCLK/FSPI_CS0N_M1/HDMI_TX1_SDA_M0/I2C4_SDA_M1/UART7_RX_M0/GPIO2_B4_u | AB31 | DDR_CH0_DQ6_B | G1 |
| VSS_272 | AB32 | DDR_CH0_DQ5_B | G2 |
| GMAC0_MDIO/I2C0_SCL_M1/UART9_CTSN_M0/PWM6_M2/SPI3_MOSI_M0/GPIO4_C5_d | AB33 | VSS_62 | G3 |
| GMAC0_MDC/I2C7_SDA_M1/UART9_RTSN_M0/PWM5_M2/SPI3_MISO_M0/GPIO4_C4_d | AB34 | DDR_CH0_DM0_B | G4 |
| DDR_CH0_DQ10_A | AC1 | VSS_63 | G6 |
| DDR_CH0_DQ11_A | AC2 | DDR_CH1_ZQ_C | G8 |
| VSS_273 | AC3 | DDR_CH1_WCK0P_C | G9 |
| VSS_274 | AC4 | VSS_64 | G10 |
| AVSS_21 | AC5 | DDR_CH1_LP4/4X_CS0_C | G11 |
| HDMI/eDP_TX0_VDD_CMN_1V8 | AC6 | DDR_CH1_A0_C | G12 |
| HDMI/eDP_TX0_VDD_IO_1V8 | AC7 | DDR_CH1_A2_D | G13 |
| AVSS_22 | AC8 | DDR_CH1_A1_D | G14 |
| HDMI/eDP_TX1_AVDD_0V75 | AC9 | VSS_65 | G15 |
| AVSS_23 | AC10 | DDR_CH1_DQS0N_D | G16 |
| VSS_275 | AC11 | DDR_CH1_WCK1N_D | G18 |
| VSS_276 | AC12 | VSS_66 | G19 |
| VDD_GPU_2 | AC13 | VCCIO1_1V8 | G20 |
| VDD_GPU_5 | AC14 | VSS_67 | G21 |
| VDD_GPU_9 | AC15 | VSS_68 | G22 |
| VSS_277 | AC16 | PCIE30_PORT0_AVDD1V8 | G23 |
| VDD_LOGIC_5 | AC17 | PCIE30_PORT0_AVDD0V75 | G24 |
| VDD_LOGIC_4 | AC18 | VSS_69 | G25 |
| VDD_LOGIC_3 | AC19 | PDM0_SDI0_M0/SPI1_CS1_M2/GPIO1_D5_d | G26 |
| VSS_278 | AC20 | I2C3_SCL_M0/UART3_TX_M0/SPI4_MOSI_M0/GPIO1_C1_z | G27 |
| VSS_279 | AC21 | I2C3_SDA_M0/UART3_RX_M0/SPI4_MISO_M0/GPIO1_C0_z | G29 |
| VDD_NPU_4 | AC22 | PCIE20_2_REFCLKN | G30 |
| VDD_NPU_1 | AC23 | PCIE20_2_REFCLKP | G31 |
| VSS_280 | AC24 | VSS_70 | G32 |
| VCCIO6_1V8 | AC25 | PCIE30_PORT0_RX0P | G33 |
| VCCIO6 | AC26 | PCIE30_PORT0_RX0N | G34 |
| VSS_281 | AC27 | DDR_CH0_DQ0_B | H1 |
| GMAC1_TXD0/I2S2_SDO_M1/UART2_RTSN/GPIO3_B3_u | AC28 | DDR_CH0_DQ7_B | H2 |
| GMAC1_TXD1/I2S2_MCLK_M1/UART2_CTSN/GPIO3_B4_u | AC29 | VSS_71 | H3 |
| GMAC0_PPSCLK/TEST_CLKOUT_M1/HDMI_TX1_CEC_M0/UART9_RX_M0/SPI1_CS1_M0/GPIO2_C4_d | AC30 | DDR_CH0_WCK1P_B | H4 |
| GMAC0_RXD3/SDIO_D1_M0/FSPI_D1_M1/UART6_TX_M0/GPIO2_A7_u | AC31 | DDR_CH0_WCK1N_B | H5 |
| GMAC0_RXD2/SDIO_D0_M0/FSPI_D0_M1/UART6_RX_M0/GPIO2_A6_u | AC32 | VSS_72 | H6 |
| GMAC0_TXD2/SDIO_D3_M0/FSPI_D3_M1/I2C8_SDA_M1/UART6_CTSN_M0/GPIO2_B1_u | AC33 | DDR_CH0_ZQ_B | H7 |
| GMAC0_TXD3/SDIO_CMD_M0/I2C3_SCL_M3/GPIO2_B2_u | AC34 | DDR_CH1_WCK0N_C | H9 |
| SDMMC_D1/PDM1_SDI2_M0/JTAG_TMS_M1/I2C3_SDA_M4/UART2_RX_M1/PWM9_M1/GPIO4_D1_u | AD1 | VSS_73 | H10 |
| SDMMC_D0/PDM1_SDI3_M0/JTAG_TCK_M1/I2C3_SCL_M4/UART2_TX_M1/PWM8_M1/GPIO4_D0_u | AD2 | DDR_CH1_LP4/4X_CS1_C | H11 |
| OTP_VDDOTP_0V75 | AD3 | VSS_74 | H12 |
| NC | AD4 | DDR_CH1_VDDQ_CKE | H13 |
| AVSS_24 | AD5 | VSS_75 | H14 |
| HDMI/eDP_TX1_VDD_CMN_1V8 | AD6 | DDR_CH1_A0_D | H15 |
| HDMI/eDP_TX1_VDD_IO_1V8 | AD7 | DDR_CH1_DQS0P_D | H16 |
| AVSS_25 | AD8 | DDR_CH1_WCK1P_D | H18 |
| HDMI/eDP_TX1_VDD_0V75 | AD9 | VSS_76 | H19 |
| AVSS_26 | AD10 | VCCIO4_1V8 | H20 |
| VSS_282 | AD11 | VCCIO4 | H21 |
| VSS_283 | AD12 | VSS_77 | H22 |
| VDD_GPU_3 | AD13 | PCIE30_PORT1_AVDD1V8 | H23 |
| VDD_GPU_4 | AD14 | PCIE30_PORT1_AVDD0V75 | H24 |
| VDD_GPU_8 | AD15 | VSS_78 | H25 |
| VSS_284 | AD16 | VSS_79 | H26 |
| VDD_LOGIC_0 | AD17 | AVSS_1 | H28 |
| VDD_LOGIC_1 | AD18 | PCIE20_2_TXN/SATA30_2_TXN/USB30_SSTXN | H29 |
| VDD_LOGIC_2 | AD19 | PCIE20_2_TXP/SATA30_2_TXP/USB30_SSTXP | H30 |
| VSS_285 | AD20 | AVSS_2 | H31 |
| VSS_286 | AD21 | PCIE20_1_REFCLKP | H32 |
| VDD_NPU_3 | AD22 | PCIE20_1_REFCLKN | H33 |
| VDD_NPU_0 | AD23 | DDR_CH0_DQ2_B | J1 |
| VSS_287 | AD24 | DDR_CH0_DQ1_B | J2 |
| VSS_288 | AD25 | VSS_80 | J3 |
| VSS_289 | AD26 | VSS_81 | J4 |
| GMAC1_RXD2/SDIO_D2_M1/I2S3_LRCK/AUDDSM_LP/FSPI_D2_M2/UART8_TX_M1/SPI4_CLK_M1/GPIO3_A2_u | AD27 | VSS_82 | J5 |
| GMAC1_TXCLK/SDIO_CMD_M1/I2S3_SDI/AUDDSM_RP/UART8_RTSN_M1/SPI4_CS1_M1/GPIO3_A4_d | AD28 | VSS_83 | J6 |
| GMAC1_TXEN/I2S2_SCLK_M1/UART3_TX_M1/PWM12_M0/GPIO3_B5_u | AD29 | DDR_CH0_DQS0N_B | J7 |
| ETH0_REFCLKO_25M/I2S2_SDI_M0/I2C6_SCL_M2/SPI1_CS0_M0/GPIO2_C3_d | AD30 | DDR_CH0_DQS0P_B | J8 |
| GMAC0_RXD1/I2C6_SDA_M2/UART9_TX_M0/SPI1_MOSI_M0/GPIO2_C2_d | AD31 | VSS_84 | J10 |
| GMAC0_RXD0/I2C2_SCL_M1/UART1_CTSN_M0/SPI1_MISO_M0/GPIO2_C1_d | AD32 | VSS_85 | J11 |
| GMAC0_TXD0/I2S2_MCLK_M0/I2C5_SCL_M4/UART1_RX_M0/GPIO2_B6_d | AD33 | VSS_86 | J12 |
| GMAC0_TXD1/I2S2_SCLK_M0/I2C5_SDA_M4/UART1_TX_M0/GPIO2_B7_d | AD34 | VSS_87 | J13 |
| SDMMC_CLK/PDM1_CLK0_M0/TEST_CLKOUT_M0/MCU_JTAG_TMS_M0/UART5_TX_M0/GPIO4_D5_d | AE1 | VSS_88 | J14 |
| SDMMC_CMD/PDM1_CLK1_M0/MCU_JTAG_TCK_M0/UART5_RX_M0/PWM7_IR_M1/GPIO4_D4_u | AE2 | VSS_89 | J15 |
| VSS_290 | AE3 | VSS_90 | J16 |
| HDMI_RX_VPH3V3 | AE4 | VSS_91 | J18 |
| HDMI_RX_DVDD3V3 | AE5 | VSS_92 | J19 |
| AVSS_27 | AE6 | VSS_93 | J20 |
| AVSS_28 | AE7 | VSS_94 | J21 |
| HDMI_RX_AVDD0V75 | AE8 | VSS_95 | J22 |
| AVSS_29 | AE9 | VSS_96 | J23 |
| VSS_291 | AE11 | VSS_97 | J24 |
| VSS_292 | AE12 | VSS_98 | J25 |
| VSS_293 | AE13 | AVSS_3 | J27 |
| VSS_294 | AE14 | AVSS_4 | J28 |
| VSS_295 | AE15 | AVSS_5 | J29 |
| VSS_296 | AE16 | PCIE20_2_RXN/SATA30_2_RXN/USB30_SSRXN | J30 |
| VSS_297 | AE18 | PCIE20_2_RXP/SATA30_2_RXP/USB30_SSRXP | J31 |
| VSS_298 | AE19 | AVSS_6 | J32 |
| VSS_299 | AE20 | PCIE20_1_RXP/SATA30_1_RXP | J33 |
| VSS_300 | AE21 | PCIE20_1_RXN/SATA30_1_RXN | J34 |
| VDD_NPU_MEM_0 | AE22 | DDR_CH0_A4_B | K1 |
| VDD_NPU_MEM_1 | AE23 | DDR_CH0_DQ3_B | K2 |
| VSS_301 | AE24 | VSS_99 | K3 |
| VSS_302 | AE26 | DDR_CH0_WCK0N_B | K4 |
| GMAC1_RXD3/SDIO_D3_M1/I2S3_SDO/AUDDSM_RN/FSPI_D3_M2/UART8_RX_M1/SPI4_CS0_M1/GPIO3_A3_u | AE27 | DDR_CH0_WCK0P_B | K5 |
| GMAC1_TXER/I2S2_SDI_M1/UART2_RX_M2/PWM3_IR_M1/GPIO3_B2_d | AE28 | VSS_100 | K6 |
| GMAC1_MCLKINOUT/I2S2_LRCK_M1/UART3_RX_M1/PWM13_M0/GPIO3_B6_d | AE29 | DDR_CH0_RESET_B | K7 |
| CLK32K_OUT1/GPIO2_C5_d | AE30 | VSS_101 | K8 |
| GMAC0_RXDV_CRS/UART7_RTSN_M0/PWM2_M2/SPI3_CS0_M0/GPIO4_C2_d | AE31 | VSS_102 | K9 |
| GMAC0_RXCLK/SDIO_D2_M0/FSPI_D2_M1/I2C8_SCL_M1/UART6_RTSN_M0/GPIO2_B0_u | AE32 | DDR_CH1_VDDQ_0 | K11 |
| GMAC0_TXCLK/SDIO_CLK_M0/FSPI_CLK_M1/I2C3_SDA_M3/GPIO2_B3_d | AE33 | DDR_CH1_VDDQ_1 | K12 |
| GMAC0_TXEN/I2S2_LRCK_M0/I2C2_SDA_M1/UART1_RTSN_M0/SPI1_CLK_M0/GPIO2_C0_d | AE34 | DDR_CH1_VDDQ_2 | K13 |
| SDMMC_D3/PDM1_SDI0_M0/JTAG_TMS_M0/I2C8_SDA_M0/UART5_RTSN_M0/PWM10_M1/GPIO4_D3_u | AF1 | DDR_CH1_VDDQ_3 | K14 |
| SDMMC_D2/PDM1_SDI1_M0/JTAG_TCK_M0/I2C8_SCL_M0/UART5_CTSN_M0/GPIO4_D2_u | AF2 | DDR_CH1_VDDQ_4 | K15 |
| HDMI_RX_REXT | AF3 | DDR_CH1_PLL_AVDD1V8 | K16 |
| AVSS_30 | AF4 | VSS_103 | K18 |
| HDMI_RX_CLKN | AF5 | VDD_LOGIC_8 | K19 |
| HDMI_RX_CLKP | AF6 | VDD_LOGIC_9 | K20 |
| AVSS_31 | AF7 | VSS_104 | K21 |
| AVSS_32 | AF8 | VSS_105 | K22 |
| AVSS_33 | AF11 | VDD_CPU_BIG1_9 | K23 |
| AVSS_34 | AF12 | VDD_CPU_BIG1_0 | K24 |
| AVSS_35 | AF13 | AVSS_7 | K26 |
| AVSS_36 | AF14 | PCIE20_SATA30_USB30_2_AVDD_1V8 | K27 |
| AVSS_37 | AF15 | PCIE20_SATA30_USB30_2_AVDD_0V85 | K28 |
| AVSS_38 | AF16 | CLK32K_IN/CLK32K_OUT0/GPIO0_B2_u | K29 |
| TSADC_TEST_OUT_TS | AF18 | SPI2_CS0_M2/I2C1_SDA_M1/PWM5_M0/UART0_TX_M1/GPIO0_B1_z | K30 |
| MIPI_D/C_PHY1_VREG | AF19 | AVSS_8 | K31 |
| MIPI_D/C_PHY0_VREG | AF20 | AVSS_9 | K32 |
| AVSS_39 | AF21 | PCIE20_1_TXP/SATA30_1_TXP | K33 |
| VSS_303 | AF22 | PCIE20_1_TXN/SATA30_1_TXN | K34 |
| VSS_304 | AF24 | VSS_106 | L1 |
| VSS_305 | AF25 | DDR_CH0_A5_B | L2 |
| VSS_306 | AF27 | VSS_107 | L3 |
| VSS_307 | AF28 | DDR_CH0_LP4/4X_CKE1/LP5_CS1_B | L4 |
| VSS_308 | AF29 | DDR_CH0_LP4/4X_CKE0/LP5_CS0_B | L5 |
| VSS_309 | AF30 | VSS_108 | L6 |
| VSS_310 | AF31 | DDR_CH0_LP4/4X_CS0_B | L7 |
| VSS_311 | AF32 | DDR_CH0_LP4/4X_CS1_B | L8 |
| GMAC0_TXER/I2C0_SDA_M1/UART7_CTSN_M0/PWM7_IR_M3/SPI3_CLK_M0/GPIO4_C6_d | AF33 | VSS_109 | L9 |
| GMAC0_MCLKINOUT/I2S2_SDO_M0/I2C7_SCL_M1/PWM4_M1/SPI3_CS1_M0/GPIO4_C3_d | AF34 | DDR_CH0_VDDQ_CK | L10 |
| HDMI_TX0_SBDN/eDP_TX0_AUXN | AG1 | DDR_CH1_VDD_0 | L11 |
| HDMI_TX0_SBDP/eDP_TX0_AUXP | AG2 | DDR_CH1_VDD_1 | L12 |
| AVSS_40 | AG3 | DDR_CH1_VDD_2 | L13 |
| HDMI_RX_D0N | AG4 | DDR_CH1_VDD_3 | L14 |
| HDMI_RX_D0P | AG5 | DDR_CH1_PLL_DVDD | L15 |
| AVSS_41 | AG6 | DDR_CH1_PLL_AVSS | L16 |
| AVSS_42 | AG7 | DDR_CH1_VDD_MIF_0 | L17 |
| USB20_HOST0_REXT | AG9 | DDR_CH1_VDD_MIF_1 | L18 |
| AVSS_43 | AG10 | VSS_110 | L19 |
| USB20_AVDD_1V8 | AG11 | VSS_111 | L20 |
| AVSS_44 | AG12 | VSS_112 | L21 |
| TYPEC1_DP1_VDDH_1V8 | AG13 | VSS_113 | L22 |
| TYPEC0_DP0_VDDH_1V8 | AG14 | VDD_CPU_BIG1_8 | L23 |
| AVSS_45 | AG15 | VDD_CPU_BIG1_1 | L24 |
| TYPEC1_DP1_REXT | AG16 | VSS_114 | L25 |
| AVSS_46 | AG18 | AVSS_10 | L26 |
| MIPI_D/C_PHY1_VDD | AG19 | PCIE20_SATA30_1_AVDD_1V8 | L27 |
| MIPI_D/C_PHY0_VDD | AG20 | PCIE20_SATA30_1_AVDD_0V85 | L28 |
| AVSS_47 | AG21 | SPI2_MISO_M2/I2C0_SCL_M0/GPIO0_B3_z | L29 |
| AVSS_48 | AG22 | SPI2_CS1_M2/I2C1_SCL_M1/UART0_RX_M1/GPIO0_B0_z | L30 |
| CIF_D13/PCIE20X1_2_PERSTN_M0/HDMI_RX_CEC_M1/UART4_TX_M1/PWM9_M2/SPI0_MISO_M3/GPIO3_D1_d | AG23 | AVSS_11 | L31 |
| CIF_D15/PCIE30X2_WAKEN_M2/HDMI_RX_SDA_M1/I2C7_SDA_M2/UART9_CTSN_M2/PWM10_M2/SPI0_CLK_M3/GPIO3_D3_d | AG24 | PCIE20_0_REFCLKP | L32 |
| CIF_D14/PCIE30X2_CLKREQN_M2/HDMI_RX_SCL_M1/I2C7_SCL_M2/UART9_RTSN_M2/SPI0_MOSI_M3/GPIO3_D2_d | AG25 | PCIE20_0_REFCLKN | L33 |
| CIF_D10/PCIE30X4_PERSTN_M2/HDMI_TX1_SCL_M1/SPI3_MISO_M3/GPIO3_C6_u | AG26 | DDR_CH0_CKB_B | M1 |
| GMAC1_RXD1/MIPI_CAMERA3_CLK_M1/PWM9_M0/GPIO3_B0_u | AG28 | DDR_CH0_CK_B | M2 |
| GMAC1_RXD0/MIPI_CAMERA2_CLK_M1/PWM8_M0/GPIO3_A7_u | AG29 | VSS_115 | M3 |
| VSS_312 | AG30 | DDR_CH0_A1_B | M5 |
| MIPI_CSI1_D0P | AG31 | VSS_116 | M6 |
| MIPI_CSI1_D0N | AG32 | DDR_CH0_A6_B | M7 |
| MIPI_CSI0_D0P | AG33 | DDR_CH0_A0_B | M8 |
| MIPI_CSI0_D0N | AG34 | VSS_117 | M9 |
| HDMI_TX0_D3N/eDP_TX0_D3N | AH2 | DDR_CH0_VDDQ_0 | M10 |
| HDMI_TX0_D3P/eDP_TX0_D3P | AH3 | DDR_CH0_PLL_AVSS | M11 |
| AVSS_49 | AH4 | DDR_CH0_PLL_AVDD1V8 | M12 |
| HDMI_RX_D1N | AH5 | DDR_CH1_VDDQ_CK | M13 |
| HDMI_RX_D1P | AH6 | VSS_118 | M14 |
| AVSS_50 | AH8 | VSS_119 | M15 |
| USB20_HOST1_REXT | AH9 | VDD_CPU_BIG0_0 | M16 |
| USB20_DVDD_0V75 | AH10 | VDD_CPU_BIG0_9 | M17 |
| AVSS_51 | AH11 | VSS_120 | M18 |
| AVSS_52 | AH12 | VDD_CPU_BIG0_MEM_0 | M19 |
| TYPEC1_DP1_VDD_0V85 | AH13 | VSS_121 | M20 |
| TYPEC0_DP0_VDDA_0V85 | AH14 | VDD_CPU_BIG1_MEM_0 | M21 |
| AVSS_53 | AH15 | VSS_122 | M22 |
| TYPEC0_DP0_REXT | AH16 | VDD_CPU_BIG1_7 | M23 |
| SARADC_AVDD_1V8 | AH18 | VDD_CPU_BIG1_2 | M24 |
| MIPI_D/C_PHY1_VDD_1V2 | AH19 | VSS_123 | M25 |
| MIPI_D/C_PHY0_VDD_1V2 | AH20 | AVSS_12 | M26 |
| AVSS_54 | AH21 | PCIE20_SATA30_0_AVDD_1V8 | M27 |
| AVSS_55 | AH22 | PCIE20_SATA30_0_AVDD_0V85 | M28 |
| AVSS_56 | AH23 | TVSS | M29 |
| CIF_D12/PCIE20X1_2_WAKEN_M0/HDMI_TX0_SDA_M2/I2C5_SDA_M0/UART4_RX_M1/PWM8_M2/SPI3_CLK_M3/GPIO3_D0_u | AH24 | PMIC_INT_L/GPIO0_A7_u | M30 |
| CIF_D9/FSPI_CS1N_M2/PCIE30X4_WAKEN_M2/HDMI_TX1_SDA_M1/UART5_RX_M1/SPI3_CS1_M3/GPIO3_C5_u | AH25 | NPOR_u | M31 |
| CIF_D8/FSPI_CS0N_M2/PCIE30X4_CLKREQN_M2/HDMI_TX1_CEC_M2/UART5_TX_M1/SPI3_CS0_M3/GPIO3_C4_u | AH26 | AVSS_13 | M32 |
| ETH1_REFCLKO_25M/MIPI_CAMERA1_CLK_M1/I2C4_SCL_M0/GPIO3_A6_d | AH27 | PCIE20_0_TXN/SATA30_0_TXN | M33 |
| GMAC1_RXDV_CRS/MIPI_CAMERA4_CLK_M1/UART2_TX_M2/PWM2_M1/GPIO3_B1_d | AH29 | PCIE20_0_TXP/SATA30_0_TXP | M34 |
| GMAC1_RXCLK/SDIO_CLK_M1/MIPI_CAMERA0_CLK_M1/FSPI_CLK_M2/I2C4_SDA_M0/UART8_CTSN_M1/GPIO3_A5_d | AH30 | DDR_CH0_CKB_A | N1 |
| MIPI_CSI1_D1P | AH31 | DDR_CH0_CK_A | N2 |
| MIPI_CSI1_D1N | AH32 | VSS_124 | N3 |
| MIPI_CSI0_D1P | AH33 | DDR_CH0_A3_B | N4 |
| MIPI_CSI0_D1N | AH34 | DDR_CH0_A2_B | N5 |
| HDMI_TX0_D0N/eDP_TX0_D0N | AJ1 | VSS_125 | N6 |
| HDMI_TX0_D0P/eDP_TX0_D0P | AJ2 | DDR_CH0_LP4/4X_CKE1/LP5_CS1_A | N7 |
| AVSS_57 | AJ3 | DDR_CH0_VDDQ_CKE | N8 |
| HDMI_RX_D2N | AJ4 | VSS_126 | N9 |
| HDMI_RX_D2P | AJ5 | DDR_CH0_VDDQ_1 | N10 |
| AVSS_58 | AJ7 | VSS_127 | N11 |
| AVSS_59 | AJ8 | DDR_CH0_PLL_DVDD | N12 |
| AVSS_60 | AJ9 | DDR_CH0_VDD_MIF_0 | N13 |
| USB20_AVDD_3V3 | AJ10 | VSS_128 | N14 |
| AVSS_61 | AJ11 | VSS_129 | N15 |
| AVSS_62 | AJ12 | VDD_CPU_BIG0_1 | N16 |
| TYPEC1_DP1_VDDA_0V85 | AJ13 | VDD_CPU_BIG0_8 | N17 |
| TYPEC0_DP0_VDD_0V85 | AJ14 | VSS_130 | N18 |
| AVSS_63 | AJ15 | VDD_CPU_BIG0_MEM_1 | N19 |
| AVSS_64 | AJ16 | VSS_131 | N20 |
| AVSS_65 | AJ18 | VDD_CPU_BIG1_MEM_1 | N21 |
| MIPI_D/C_PHY1_VDD_1V8 | AJ19 | VSS_132 | N22 |
| MIPI_D/C_PHY0_VDD_1V8 | AJ20 | VDD_CPU_BIG1_6 | N23 |
| AVSS_66 | AJ21 | VDD_CPU_BIG1_3 | N24 |
| AVSS_67 | AJ22 | VSS_133 | N25 |
| AVSS_68 | AJ23 | VSS_134 | N26 |
| CIF_D11/PCIE20X1_2_CLKREQN_M0/HDMI_TX0_SCL_M2/I2C5_SCL_M0/SPI3_MOSI_M3/GPIO3_C7_u | AJ24 | OSC_1V8 | N27 |
| BT1120_D14/PCIE20X1_2_WAKEN_M1/HDMI_TX0_SDA_M0/I2C8_SCL_M3/SPI3_CS0_M1/GPIO4_C0_u | AJ25 | PMUIO1_1V8 | N28 |
| BT1120_D11/PCIE30X4_WAKEN_M1/HDMI_RX_CEC_M0/SATA1_ACT_LED_M0/UART9_RX_M1/PWM12_M1/SPI3_MISO_M1/GPIO4_B5_d | AJ26 | VSS_135 | N29 |
| BT1120_D12/PCIE30X4_PERSTN_M1/HDMI_RX_HPDIN_M0/SATA0_ACT_LED_M0/I2C5_SCL_M1/PWM13_M1/SPI3_MOSI_M1/GPIO4_B6_d | AJ27 | SPI2_MOSI_M2/I2C0_SDA_M0/GPIO0_A6_z | N30 |
| BT1120_D13/PCIE20X1_2_CLKREQN_M1/HDMI_TX0_SCL_M0/I2C5_SDA_M1/SPI3_CLK_M1/GPIO4_B7_u | AJ28 | SPI2_CLK_M2/SDMMC_PWREN/PMU_DEBUG/GPIO0_A5_d | N31 |
| VSS_313 | AJ30 | AVSS_14 | N32 |
| MIPI_CSI1_CLK0P | AJ31 | PCIE20_0_RXP/SATA30_0_RXP | N33 |
| MIPI_CSI1_CLK0N | AJ32 | PCIE20_0_RXN/SATA30_0_RXN | N34 |
| MIPI_CSI0_CLK0P | AJ33 | VSS_136 | P1 |
| MIPI_CSI0_CLK0N | AJ34 | DDR_CH0_A5_A | P2 |
| HDMI_TX0_D1N/eDP_TX0_D1N | AK2 | VSS_137 | P3 |
| HDMI_TX0_D1P/eDP_TX0_D1P | AK3 | DDR_CH0_A2_A | P4 |
| AVSS_69 | AK4 | DDR_CH0_A3_A | P5 |
| AVSS_70 | AK5 | VSS_138 | P6 |
| USB20_HOST0_DP | AK6 | DDR_CH0_LP4/4X_CKE0/LP5_CS0_A | P7 |
| AVSS_71 | AK7 | VSS_139 | P8 |
| TYPEC1_USB20_OTG_ID | AK8 | VSS_140 | P9 |
| TYPEC1_USB20_OTG_DP | AK9 | DDR_CH0_VDDQ_2 | P10 |
| AVSS_72 | AK10 | VSS_141 | P11 |
| AVSS_73 | AK11 | DDR_CH0_VDD_3 | P12 |
| AVSS_74 | AK12 | DDR_CH0_VDD_MIF_1 | P13 |
| AVSS_75 | AK13 | VSS_142 | P14 |
| AVSS_76 | AK14 | VSS_143 | P15 |
| SARADC_IN5 | AK15 | VDD_CPU_BIG0_2 | P16 |
| SARADC_IN2 | AK16 | VDD_CPU_BIG0_7 | P17 |
| SARADC_IN7 | AK17 | VSS_144 | P18 |
| MIPI_DPHY1_RX_D0P/MIPI_CPHY1_RX_TRIO0_B | AK18 | VSS_145 | P19 |
| MIPI_DPHY1_RX_D1P/MIPI_CPHY1_RX_TRIO1_A | AK19 | VSS_146 | P20 |
| MIPI_DPHY1_RX_CLKP/MIPI_CPHY1_RX_TRIO1_C | AK20 | VSS_147 | P21 |
| MIPI_DPHY1_RX_D2P/MIPI_CPHY1_RX_TRIO2_B | AK21 | VSS_148 | P22 |
| MIPI_DPHY1_RX_D3P/NO_USE | AK22 | VDD_CPU_BIG1_5 | P23 |
| AVSS_77 | AK23 | VDD_CPU_BIG1_4 | P24 |
| BT1120_D15/SPDIF1_TX_M2/PCIE20X1_2_PERSTN_M1/HDMI_TX0_CEC_M0/I2C8_SDA_M3/PWM6_M1/SPI3_CS1_M1/GPIO4_C1_d | AK24 | VSS_149 | P25 |
| CIF_HREF/BT1120_D8/I2S1_SDO1_M0/PCIE30X1_1_BUTTON_RSTN/I2C7_SCL_M3/UART8_RTSN_M0/PWM14_M1/SPI0_CS0_M1/GPIO4_B2_u | AK25 | VSS_150 | P26 |
| CIF_CLKIN/BT1120_CLKOUT/I2S1_SDI3_M0/PCIE30X2_PERSTN_M1/I2C6_SDA_M3/UART8_TX_M0/SPI2_CS1_M1/GPIO4_B0_d | AK26 | PMU_0V75 | P27 |
| CIF_D5/BT1120_D5/I2S1_SDI0_M0/PCIE30X1_0_PERSTN_M1/I2C3_SDA_M2/UART3_TX_M2/SPI2_MOSI_M1/GPIO4_A5_d | AK27 | PMUIO2 | P28 |
| VSS_314 | AK28 | I2S1_MCLK_M1/JTAG_TCK_M2/I2C1_SCL_M0/UART2_TX_M0/PCIE30X1_1_CLKREQN_M0/GPIO0_B5_d | P29 |
| VSS_315 | AK29 | I2S1_SDI0_M1/GPU_AVS/UART0_TX_M0/I2C4_SCL_M2/DP1_HPDIN_M1/PWM4_M0/PCIE30X1_0_PERSTN_M0/GPIO0_C5_u | P30 |
| CIF_D0/BT1120_D0/I2S1_MCLK_M0/PCIE30X1_1_CLKREQN_M1/UART9_RTSN_M1/SPI0_MISO_M1/GPIO4_A0_d | AK30 | SDMMC_DET/GPIO0_A4_u | P31 |
| MIPI_CSI1_D2P | AK31 | TSADC_SHUT_ORG/TSADC_SHUT/GPIO0_A1_z | P32 |
| MIPI_CSI1_D2N | AK32 | REFCLK_OUT/GPIO0_A0_d | P33 |
| MIPI_CSI0_D2P | AK33 | VSS_151 | P34 |
| MIPI_CSI0_D2N | AK34 | DDR_CH0_A4_A | R1 |
| HDMI_TX0_D2N/eDP_TX0_D2N | AL1 | DDR_CH0_DQ3_A | R2 |
| HDMI_TX0_D2P/eDP_TX0_D2P | AL2 | VSS_152 | R3 |
| AVSS_78 | AL3 | VSS_153 | R5 |
| AVSS_79 | AL4 | DDR_CH0_LP4/4X_CS0_A | R6 |
| AVSS_80 | AL5 | DDR_CH0_LP4/4X_CS1_A | R7 |
| USB20_HOST0_DM | AL6 | VSS_154 | R8 |
| USB20_HOST1_DP | AL7 | VSS_155 | R9 |
| TYPEC1_USB20_VBUSDET | AL8 | DDR_CH0_VDDQ_3 | R10 |
| TYPEC1_USB20_OTG_DM | AL9 | VSS_156 | R11 |
| TYPEC1_SBU1/DP1_AUXP | AL10 | DDR_CH0_VDD_2 | R12 |
| AVSS_81 | AL11 | VSS_157 | R13 |
| TYPEC0_USB20_OTG_DP | AL12 | VDD_VDENC_0 | R14 |
| AVSS_82 | AL13 | VSS_158 | R15 |
| TYPEC0_USB20_OTG_ID | AL14 | VDD_CPU_BIG0_3 | R16 |
| TYPEC0_SBU1/DP0_AUXP | AL15 | VDD_CPU_BIG0_6 | R17 |
| SARADC_IN1 | AL16 | VSS_159 | R18 |
| SARADC_IN6 | AL17 | VSS_160 | R19 |
| MIPI_DPHY1_RX_D0N/MIPI_CPHY1_RX_TRIO0_A | AL18 | VSS_161 | R20 |
| MIPI_DPHY1_RX_D1N/MIPI_CPHY1_RX_TRIO0_C | AL19 | VSS_162 | R21 |
| MIPI_DPHY1_RX_CLKN/MIPI_CPHY1_RX_TRIO1_B | AL20 | VSS_163 | R22 |
| MIPI_DPHY1_RX_D2N/MIPI_CPHY1_RX_TRIO2_A | AL21 | VSS_164 | R23 |
| MIPI_DPHY1_RX_D3N/MIPI_CPHY1_RX_TRIO2_C | AL22 | VSS_165 | R24 |
| AVSS_83 | AL23 | VSS_166 | R25 |
| MIPI_CAMERA0_CLK_M0/SPDIF1_TX_M1/I2S1_SDO0_M0/PCIE30X1_0_BUTTON_RSTN/SATA2_ACT_LED_M0/I2C6_SCL_M3/UART8_RX_M0/SPI0_CS1_M1/GPIO4_B1_u | AL24 | VSS_167 | R26 |
| VSS_316 | AL25 | PMUIO2_1V8 | R27 |
| CIF_CLKOUT/BT1120_D10/I2S1_SDO3_M0/PCIE30X4_CLKREQN_M1/DP0_HPDIN_M0/SPDIF0_TX_M1/UART9_TX_M1/PWM11_IR_M1/GPIO4_B4_u | AL26 | VSS_168 | R28 |
| CIF_D6/BT1120_D6/I2S1_SDI1_M0/PCIE30X2_CLKREQN_M1/I2C5_SCL_M2/UART3_RX_M2/SPI2_CLK_M1/GPIO4_A6_d | AL27 | I2S1_SCLK_M1/JTAG_TMS_M2/I2C1_SDA_M0/UART2_RX_M0/PCIE30X1_1_WAKEN_M0/GPIO0_B6_d | R29 |
| CIF_D4/BT1120_D4/PCIE30X1_0_WAKEN_M1/I2C3_SCL_M2/UART0_RX_M2/SPI2_MISO_M1/GPIO4_A4_d | AL28 | PDM0_CLK1_M1/PWM2_M0/UART0_RX_M0/I2C4_SDA_M2/DP0_HPDIN_M1/PCIE30X1_0_WAKEN_M0/GPIO0_C4_d | R30 |
| CIF_D3/BT1120_D3/PCIE30X1_0_CLKREQN_M1/UART0_TX_M2/GPIO4_A3_d | AL29 | PMIC_SLEEP2/GPIO0_A3_d | R31 |
| CIF_D1/BT1120_D1/I2S1_SCLK_M0/PCIE30X1_1_WAKEN_M1/UART9_CTSN_M1/SPI0_MOSI_M1/GPIO4_A1_d | AL30 | PMIC_SLEEP1/GPIO0_A2_d | R32 |
| MIPI_CSI1_D3P | AL31 | VSS_169 | R33 |
| MIPI_CSI1_D3N | AL32 | XIN_24M | R34 |
| MIPI_CSI0_D3P | AL33 | DDR_CH0_DQ2_A | T1 |
| MIPI_CSI0_D3N | AL34 | DDR_CH0_DQ1_A | T2 |
| HDMI/eDP_TX0_REXT | AM2 | VSS_170 | T3 |
| HDMI_TX1_D3P/eDP_TX1_D3P | AM3 | DDR_CH0_RESET_A | T4 |
| AVSS_84 | AM4 | DDR_CH0_A6_A | T5 |
| HDMI_TX1_D1P/eDP_TX1_D1P | AM5 | VSS_171 | T6 |
| USB20_HOST1_DM | AM7 | DDR_CH0_A0_A | T7 |
| AVSS_85 | AM8 | DDR_CH0_A1_A | T8 |
| AVSS_86 | AM9 | VSS_172 | T9 |
| TYPEC1_SBU2/DP1_AUXN | AM10 | DDR_CH0_VDDQ_4 | T10 |
| TYPEC0_USB20_OTG_DM | AM12 | VSS_173 | T11 |
| TYPEC0_USB20_VBUSDET | AM14 | DDR_CH0_VDD_1 | T12 |
| TYPEC0_SBU2/DP0_AUXN | AM15 | VSS_174 | T13 |
| SARADC_IN0_BOOT | AM16 | VDD_VDENC_1 | T14 |
| SARADC_IN4 | AM17 | VSS_175 | T15 |
| AVSS_87 | AM18 | VDD_CPU_BIG0_4 | T16 |
| AVSS_88 | AM20 | VDD_CPU_BIG0_5 | T17 |
| AVSS_89 | AM22 | VSS_176 | T18 |
| AVSS_90 | AM23 | VSS_177 | T19 |
| AVSS_91 | AM24 | VSS_178 | T20 |
| CIF_VSYNC/BT1120_D9/I2S1_SDO2_M0/PCIE20X1_2_BUTTON_RSTN/I2C7_SDA_M3/UART8_CTSN_M0/PWM15_IR_M1/GPIO4_B3_u | AM25 | VDD_CPU_LIT_MEM_1 | T21 |
| AVSS_92 | AM26 | VDD_CPU_LIT_MEM_0 | T22 |
| CIF_D7/BT1120_D7/I2S1_SDI2_M0/PCIE30X2_WAKEN_M1/I2C5_SDA_M2/SPI2_CS0_M1/GPIO4_A7_d | AM27 | VSS_179 | T23 |
| AVSS_93 | AM28 | VSS_180 | T24 |
| CIF_D2/BT1120_D2/I2S1_LRCK_M0/PCIE30X1_1_PERSTN_M1/SPI0_CLK_M1/GPIO4_A2_d | AM29 | VSS_181 | T25 |
| VSS_317 | AM30 | VSS_182 | T26 |
| MIPI_CSI1_CLK1P | AM31 | VSS_183 | T27 |
| MIPI_CSI1_CLK1N | AM32 | I2S1_LRCK_M1/PWM0_M0/I2C2_SCL_M0/SPI0_CS1_M0/PCIE30X1_1_PERSTN_M0/GPIO0_B7_d | T28 |
| MIPI_CSI0_CLK1P | AM33 | I2S1_SDI1_M1/NPU_AVS/UART0_RTSN/PWM5_M1/SPI0_CLK_M0/PCIE30X4_CLKREQN_M0/SATA_CP_POD/GPIO0_C6_u | T29 |
| MIPI_CSI0_CLK1N | AM34 | PMIC_SLEEP5/GPIO0_C3_d | T30 |
| HDMI/eDP_TX1_REXT | AN1 | PDM0_CLK0_M1/PWM1_M0/I2C2_SDA_M0/SPI0_MOSI_M0/PCIE30X1_0_CLKREQN_M0/GPIO0_C0_d | T31 |
| HDMI_TX1_SBDP/eDP_TX1_AUXP | AN2 | PMIC_SLEEP4/GPIO0_C2_d | T32 |
| HDMI_TX1_D0P/eDP_TX1_D0P | AN4 | VSS_184 | T33 |
| HDMI_TX1_D1N/eDP_TX1_D1N | AN5 | XOUT_24M | T34 |
| HDMI_TX1_D2P/eDP_TX1_D2P | AN6 | DDR_CH0_DQ0_A | U1 |
| AVSS_94 | AN7 | DDR_CH0_DQ7_A | U2 |
| TYPEC1_SSRX1P/DP1_TX0P | AN8 | VSS_185 | U3 |
| TYPEC1_SSTX1N/DP1_TX1N | AN9 | DDR_CH0_DQS0N_A | U4 |
| TYPEC1_SSRX2P/DP1_TX2P | AN10 | DDR_CH0_DQS0P_A | U5 |
| TYPEC1_SSTX2N/DP1_TX3N | AN11 | DDR_CH0_VDD_0 | U11 |
| AVSS_95 | AN12 | VSS_186 | U12 |
| TYPEC0_SSRX1P/DP0_TX0P | AN13 | VSS_187 | U13 |
| TYPEC0_SSTX1N/DP0_TX1N | AN14 | VDD_VDENC_2 | U14 |
| TYPEC0_SSRX2P/DP0_TX2P | AN15 | VSS_188 | U15 |
| TYPEC0_SSTX2N/DP0_TX3N | AN16 | VSS_189 | U16 |
| SARADC_IN3 | AN17 | VSS_190 | U17 |
| MIPI_DPHY1_TX_D0P/MIPI_CPHY1_TX_TRIO0_B | AN18 | PLL_AVDD1V8 | U18 |
| MIPI_DPHY1_TX_D1P/MIPI_CPHY1_TX_TRIO1_A | AN19 | PLL_AVSS | U19 |
| MIPI_DPHY1_TX_CLKP/MIPI_CPHY1_TX_TRIO1_C | AN20 | VSS_191 | U20 |
| MIPI_DPHY1_TX_D2P/MIPI_CPHY1_TX_TRIO2_B | AN21 | VDD_CPU_LIT_7 | U21 |
| MIPI_DPHY1_TX_D3P/NO_USE | AN22 | VDD_CPU_LIT_0 | U22 |
| AVSS_96 | AN23 | VSS_192 | U23 |
| MIPI_DPHY0_TX_D0P/MIPI_CPHY0_TX_TRIO0_B | AN24 | VSS_193 | U24 |
| MIPI_DPHY0_TX_D1P/MIPI_CPHY0_TX_TRIO1_A | AN25 | VSS_194 | U30 |
| MIPI_DPHY0_TX_CLKP/MIPI_CPHY0_TX_TRIO1_C | AN26 | VSS_195 | U31 |
| MIPI_DPHY0_TX_D2P/MIPI_CPHY0_TX_TRIO2_B | AN27 | PMIC_SLEEP3/GPIO0_C1_d | U32 |
| MIPI_DPHY0_TX_D3P/NO_USE | AN28 | LITCPU_AVS/SPI3_CLK_M2/GPIO0_D3_u | U33 |
| MIPI_DPHY0_RX_D0P/MIPI_CPHY0_RX_TRIO0_B | AN29 | VSS_196 | U34 |
| HDMI_TX1_D3N/eDP_TX1_D3N | AN3 | DDR_CH0_DQ6_A | V1 |
| MIPI_DPHY0_RX_D1P/MIPI_CPHY0_RX_TRIO1_A | AN30 | DDR_CH0_DQ5_A | V2 |
| AVSS_97 | AN31 | VSS_197 | V3 |
| MIPI_DPHY0_RX_CLKP/MIPI_CPHY0_RX_TRIO1_C | AN32 | VSS_198 | V4 |
| MIPI_DPHY0_RX_D2P/MIPI_CPHY0_RX_TRIO2_B | AN33 | VSS_199 | V5 |
| MIPI_DPHY0_RX_D3P/NO_USE | AN34 | DDR_CH0_WCK0N_A | V6 |
| AVSS_98 | AP1 | DDR_CH0_WCK0P_A | V7 |
| HDMI_TX1_D0N/eDP_TX1_D0N | AP4 | VSS_200 | V8 |
| HDMI_TX1_D2N/eDP_TX1_D2N | AP6 | VSS_201 | V9 |
| TYPEC1_USB20_OTG1_REXT | AP7 | VSS_202 | V10 |
| TYPEC1_SSRX1N/DP1_TX0N | AP8 | VSS_203 | V11 |
| TYPEC1_SSTX1P/DP1_TX1P | AP9 | VDD_VDENC_MEM_0 | V12 |
| TYPEC1_SSRX2N/DP1_TX2N | AP10 | VDD_VDENC_MEM_1 | V13 |
| TYPEC1_SSTX2P/DP1_TX3P | AP11 | VDD_VDENC_3 | V14 |
| TYPEC0_USB20_OTG0_REXT | AP12 | VSS_204 | V15 |
| TYPEC0_SSRX1N/DP0_TX0N | AP13 | VDD_LOGIC_6 | V16 |
| TYPEC0_SSTX1P/DP0_TX1P | AP14 | VDD_LOGIC_7 | V17 |
| TYPEC0_SSRX2N/DP0_TX2N | AP15 | VSS_205 | V18 |
| TYPEC0_SSTX2P/DP0_TX3P | AP16 | VSS_206 | V19 |
| AVSS_99 | AP17 | PLL_DVDD0V75 | V20 |
| MIPI_DPHY1_TX_D0N/MIPI_CPHY1_TX_TRIO0_A | AP18 | VDD_CPU_LIT_6 | V21 |
| MIPI_DPHY1_TX_D1N/MIPI_CPHY1_TX_TRIO0_C | AP19 | VDD_CPU_LIT_1 | V22 |
| HDMI_TX1_SBDN/eDP_TX1_AUXN | AP2 | VSS_207 | V23 |
| MIPI_DPHY1_TX_CLKN/MIPI_CPHY1_TX_TRIO1_B | AP20 | VSS_208 | V24 |
| MIPI_DPHY1_TX_D2N/MIPI_CPHY1_TX_TRIO2_A | AP21 | VSS_209 | V25 |
| MIPI_DPHY1_TX_D3N/MIPI_CPHY1_TX_TRIO2_C | AP22 | EMMCIO_1V8 | V26 |
| AVSS_100 | AP23 | VSS_210 | V27 |
| MIPI_DPHY0_TX_D0N/MIPI_CPHY0_TX_TRIO0_A | AP24 | I2S1_SDO3_M1/CPU_BIG1_AVS/I2C1_SDA_M2/HDMI_TX0_SCL_M1/SPI3_CS1_M2/SATA_MP_SWITCH/GPIO0_D5_u | V28 |
| MIPI_DPHY0_TX_D1N/MIPI_CPHY0_TX_TRIO0_C | AP25 | I2S1_SDO2_M1/PDM0_SDI2_M1/PWM3_IR_M0/I2C1_SCL_M2/HDMI_TX0_SDA_M1/SPI3_CS0_M2/PCIE30X2_PERSTN_M0/SATA_CPDET/GPIO0_D4_u | V29 |
| MIPI_DPHY0_TX_CLKN/MIPI_CPHY0_TX_TRIO1_B | AP26 | VSS_211 | V30 |
| MIPI_DPHY0_TX_D2N/MIPI_CPHY0_TX_TRIO2_A | AP27 | I2S1_SDI2_M1/PDM0_SDI0_M1/I2C6_SDA_M0/UART1_RTSN_M2/PWM6_M0/SPI0_MISO_M0/PCIE30X4_WAKEN_M0/GPIO0_C7_d | V31 |
| MIPI_DPHY0_TX_D3N/MIPI_CPHY0_TX_TRIO2_C | AP28 | EMMC_D2/FSPI_D2_M0/GPIO2_D2_u | V32 |
| MIPI_DPHY0_RX_D0N/MIPI_CPHY0_RX_TRIO0_A | AP29 | EMMC_D7/FSPI_CS1N_M0/GPIO2_D7_u | V33 |
| MIPI_DPHY0_RX_D1N/MIPI_CPHY0_RX_TRIO0_C | AP30 | EMMC_CLKOUT/GPIO2_A1_d | V34 |
| MIPI_DPHY0_RX_CLKN/MIPI_CPHY0_RX_TRIO1_B | AP31 | DDR_CH0_DQ4_A | W1 |
| MIPI_DPHY0_RX_D2N/MIPI_CPHY0_RX_TRIO2_A | AP32 | VSS_212 | W2 |
| MIPI_DPHY0_RX_D3N/MIPI_CPHY0_RX_TRIO2_C | AP33 | VSS_213 | W3 |
| AVSS_101 | AP34 | DDR_CH0_WCK1P_A | W4 |
| DDR_CH0_DQ11_B | B1 | DDR_CH0_WCK1N_A | W5 |
| DDR_CH1_DQ11_C | B2 | VSS_214 | W6 |
| DDR_CH1_DQ9_C | B3 | VSS_215 | W7 |
| DDR_CH1_DQ15_C | B4 | DDR_CH0_ZQ_A | W8 |
| DDR_CH1_DQ13_C | B5 | VSS_216 | W9 |
| VSS_5 | B6 | VSS_217 | W10 |
| DDR_CH1_DQ5_C | B7 | VSS_218 | W11 |
| DDR_CH1_DQ7_C | B8 | VSS_219 | W12 |
| DDR_CH1_DQ1_C | B9 | VDD_VDENC_5 | W13 |
| DDR_CH1_DQ3_C | B10 | VDD_VDENC_4 | W14 |
| DDR_CH1_A5_C | B11 | VSS_220 | W15 |
| DDR_CH1_CK_C | B12 | VSS_221 | W16 |
| DDR_CH1_CK_D | B13 | VSS_222 | W17 |
| DDR_CH1_A5_D | B14 | VSS_223 | W18 |
| DDR_CH1_DQ3_D | B15 | VSS_224 | W19 |
| DDR_CH1_DQ1_D | B16 | VSS_225 | W20 |
| DDR_CH1_DQ7_D | B17 | VDD_CPU_LIT_5 | W21 |
| DDR_CH1_DQ5_D | B18 | VDD_CPU_LIT_2 | W22 |
| VSS_6 | B19 | VSS_226 | W23 |
| DDR_CH1_DQ13_D | B20 | VSS_227 | W24 |
| DDR_CH1_DQ15_D | B21 | VCCIO5_1V8 | W25 |
| DDR_CH1_DQ9_D | B22 | VCCIO5 | W26 |
| DDR_CH1_DQ11_D | B23 | VSS_228 | W27 |
| VSS_7 | B24 | PMIC_SLEEP6/PDM0_SDI3_M1/GPIO0_D6_d | W28 |
| HDMI_TX1_SCL_M2/SPI2_MISO_M0/GPIO1_A4_d | B25 | I2S1_SDO1_M1/I2C0_SDA_M2/UART1_RX_M2/HDMI_RX_SCL_M0/SPI3_MOSI_M2/PCIE30X2_WAKEN_M0/HDMI_TX1_CEC_M1/GPIO0_D2_u | W29 |
| HDMI_TX0_HPD_M0/SPI2_MOSI_M0/GPIO1_A5_d | B26 | I2S1_SDO0_M1/CPU_BIG0_AVS/I2C0_SCL_M2/UART0_CTSN/UART1_TX_M2/HDMI_RX_SDA_M0/SPI0_CS0_M0/PCIE30X2_CLKREQN_M0/HDMI_TX0_CEC_M1/GPIO0_D1_u | W30 |
| VSS_8 | B27 | I2S1_SDI3_M1/PDM0_SDI1_M1/I2C6_SCL_M0/UART1_CTSN_M2/PWM7_IR_M0/SPI3_MISO_M2/PCIE30X4_PERSTN_M0/GPIO0_D0_d | W31 |
| PCIE30_PORT1_REF_CLKN | B28 | EMMC_D6/FSPI_CS0N_M0/GPIO2_D6_u | W32 |
| PCIE30_PORT1_TX1N | B29 | EMMC_D1/FSPI_D1_M0/GPIO2_D1_u | W33 |
| PCIE30_PORT1_TX0P | B30 | EMMC_CMD/FSPI_CLK_M0/GPIO2_A0_u | W34 |
| PCIE30_PORT1_RX1N | B31 | DDR_CH0_DQ12_A | Y1 |
| PCIE30_PORT1_RX0P | B32 | DDR_CH0_DQ13_A | Y2 |
| VSS_9 | B33 | VSS_229 | Y3 |
| PCIE30_PORT0_RESREF | B34 | DDR_CH0_DM0_A | Y4 |
| DDR_CH0_DQ9_B | C1 | VSS_230 | Y5 |
| DDR_CH0_DQ10_B | C2 | VSS_231 | Y6 |
| VSS_10 | C3 | VCCIO2 | Y7 |
| VSS_11 | C4 | VSS_232 | Y8 |
| VSS_17 | C10 | VSS_233 | Y9 |
| VSS_18 | C11 | VSS_234 | Y10 |
| VSS_19 | C12 | VSS_235 | Y11 |
| VSS_20 | C13 | VSS_236 | Y12 |
| VSS_21 | C14 | VSS_237 | Y13 |
| VSS_22 | C15 | VSS_238 | Y14 |
| VSS_23 | C16 | VSS_239 | Y15 |
| VSS_24 | C17 | VSS_240 | Y16 |
| VSS_25 | C18 | VSS_241 | Y17 |
| DDR_CH1_RESET_D | C19 | VSS_242 | Y18 |
| VSS_26 | C20 | VSS_243 | Y19 |
| VSS_27 | C21 | VSS_244 | Y20 |
| VSS_28 | C22 | VDD_CPU_LIT_4 | Y21 |
| VSS_29 | C23 | VDD_CPU_LIT_3 | Y22 |
| HDMI_TX1_HPD_M0/SPI2_CLK_M0/GPIO1_A6_d | C24 | VSS_245 | Y23 |
| PDM1_SDI0_M1/PCIE30X1_1_PERSTN_M2/PWM3_IR_M3/SPI2_CS0_M0/GPIO1_A7_u | C25 | VSS_246 | Y24 |
| VSS_30 | C26 | VCCIO3_1V8 | Y26 |
| PDM1_SDI1_M1/PCIE30X4_CLKREQN_M3/SPI2_CS1_M0/GPIO1_B0_u | C27 | GMAC1_PPSCLK/PCIE30X2_BUTTON_RSTN/UART7_RX_M1/SPI1_CLK_M1/GPIO3_C1_d | Y27 |
| VSS_31 | C28 | VSS_247 | Y28 |
| PCIE30_PORT1_TX1P | C29 | GMAC1_PPSTRIG/I2C3_SDA_M1/UART7_TX_M1/SPI1_MISO_M1/GPIO3_C0_d | Y29 |
| VSS_32 | C30 | GMAC1_MDIO/MIPI_TE1/I2C8_SDA_M4/UART7_CTSN_M1/PWM15_IR_M0/SPI1_CS1_M1/GPIO3_C3_d | Y30 |
| PCIE30_PORT1_RX1P | C31 | GMAC1_MDC/MIPI_TE0/I2C8_SCL_M4/UART7_RTSN_M1/PWM14_M0/SPI1_CS0_M1/GPIO3_C2_d | Y31 |
| VSS_33 | C32 | EMMC_D4/I2C1_SCL_M3/UART5_RX_M2/GPIO2_D4_u | Y32 |
| PCIE30_PORT0_TX1P | C33 | EMMC_D0/FSPI_D0_M0/GPIO2_D0_u | Y33 |
| PCIE30_PORT0_TX1N | C34 | EMMC_DATA_STROBE/I2C2_SDA_M2/UART5_CTSN_M1/GPIO2_A2_d | Y34 |

## 3. . 電気仕様 {#3-electrical-specifications}

### 3.1 絶対評価 {#31-absolute-ratings}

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
| 0.75Vの供給の電圧 | PMU_0V75 PLL_DVDD0V75 USB20_DVDD_0V75 HDMI/HDMI/HDMI/HDMI/ eDP_TX0_VDD_0V75 HDMI/HDMI/HDMI/HDMI/ eDP_TX0_AVDD_0V75 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_VDD_0V75 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_AVDD_0V75 HDMI_RX_AVDD0V75 MIPI_CSI0_AVCC0V75 MIPI_CSI1_AVCC0V75 PCIE30_PORT0_AVDD0V75 PCIE30_PORT1_AVDD0V75 OTP_VDDOTP_0V75 | -0.3 | 0.95 | V |
| 0.85Vの供給の電圧 | DDR_CH0_VDD DDR_CH0_VDD_MIF DDR_CH0_PLL_DVDD DDR_CH1_VDD DDR_CH1_VDD_MIF DDR_CH1_PLL_DVDD TYPEC0_DP0_VDD_0V85 TYPEC0_DP0_VDDA_0V85 TYPEC1_DP1_VDD_0V85 TYPEC1_DP1_VDDA_0V85 MIPI_D/C_PHY0_VDD MIPI_D/C_PHY1_VDD PCIE20_SATA30_0_AVDD_0V85 PCIE20_SATA30_1_AVDD_0V85 PCIE20_SATA30_USB30_2_AVDD_0V85 | -0.3 | 1.00 | V |
| 1.2Vの供給の電圧 | MIPI_D/C_PHY0_VDD_1V2 MIPI_D/C_PHY1_VDD_1V2 | -0.3 | 1.35 | V |
| 1.8Vの供給の電圧 | DDR_CH0_PLL_AVDD1V8 DDR_CH1_PLL_AVDD1V8 PLL_AVDD1V8 USB20_AVDD_1V8 TYPEC0_DP0_VDDH_1V8 TYPEC1_DP1_VDDH_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX0_VDD_CMN_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX0_VDD_IO_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_VDD_CMN_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_VDD_IO_1V8 MIPI_CSI0_AVCC1V8 MIPI_CSI1_AVCC1V8 MIPI_D/C_PHY0_VDD_1V8 MIPI_D/C_PHY1_VDD_1V8 PCIE20_SATA30_0_AVDD_1V8 PCIE20_SATA30_1_AVDD_1V8 PCIE20_SATA30_USB30_2_AVDD_1V8 PCIE30_PORT0_AVDD1V8 PCIE30_PORT1_AVDD1V8 SARADC_AVDD_1V8 OSC_1V8 | -0.5 | 1.98 | V |
| 3.3Vの供給の電圧 | USB20_AVDD_3V3 HDMI_RX_DVDD3V3 HDMI_RX_VPH3V3 | -0.5 | 3.63 | V |
| 1.8V GPIO供給電圧だけ | PMUIO1_1V8 EMMCIO_1V8 VCCIO1_1V8 VCCIO3_1V8 | -0.5 | 1.98 | V |
| 1.8V/3.3V GPIOの供給の電圧 | PMUIO2 VCCIO2 VCCIO4 VCCIO5 VCCIO6 | -0.5 | 3.63 | V |
| DDR IO (LPDDR4/4X 0.6V; LPDDR5/5X 0.5V) のための供給の電圧 | DDR_CH0_VDDQ DDR_CH0_VDDQ_CK DDR_CH1_VDDQ DDR_CH1_VDDQ_CK | -0.3 | 0.7 | V |
| DDR IO (LPDDR4/4X 1.1V; LPDDR5/5X 1.05V) のための供給の電圧 | DDR_CH0_VDDQ_CKE DDR_CH1_VDDQ_CKE | -0.3 | 1.25 | V |
| 保管温度 | テスタグ | -40 | 125 | ℃ |
| 最高の接合温度 | ツイート | NA | 125 | ℃ |

絶対最大または最小限の超過は、デバイスを永久に損傷することができます。 絶対最大条件への延長された露出は信頼性を損なうことができます。

### 3.2 推奨動作条件 {#32-recommended-operating-conditions}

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
| デジタルGPIO力(1.8Vだけ) | PMUIO1_1V8, VCCIO1_1V8, VCCIO3_1V8 | 1.65 | 1.8 | 1.95 | V |
| デジタルGPIO力(3.3V/1.8V) | PMUIO2, VCCIO2, VCCIO4, VCCIO5, VCCIO6 | 2.7 1.65 | 3.3 1.8 | 3.6 1.95 | V |
| eMMC IO 力(1.8V) | EMMCIO_1V8 | 1.65 | 1.8 | 1.95 | V |
| DDR CH0の論理力(0.85V) | DDR_CH0_VDD, DDR_CH0_VDD_MIF, DDR_CH1_VDD, DDR_CH1_VDD_MIF, | 0.675 | 0.85 | 0.935 | V |
| DDR CH0_PLL の力(0.85V) | DDR_CH0_PLL_DVDD, DDR_CH1_PLL_DVDD | 0.675 | 0.85 | 0.8925 | V |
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
| USB&DPアナログパワー(0.85V) | TYPEC0_DP0_VDD_0V85, TYPEC0_DP0_VDDA_0V85, TYPEC1_DP1_VDD_0V85, TYPEC1_DP1_VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| USB&DPアナログパワー(1.8V) | TYPEC0_DP0_VDDH_1V8, TYPEC1_DP1_VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |
| コンボのPIPE PHYのアナログ力(0.85V) | PCIE20_SATA30_0_AVDD_0V85, PCIE20_SATA30_1_AVDD_0V85, PCIE20_SATA30_USB30_2_AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| コンボのPIPE PHYのアナログ力(1.8V) | PCIE20_SATA30_0_AVDD_1V8, PCIE20_SATA30_1_AVDD_1V8, PCIE20_SATA30_USB30_2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| PCIe30 アナログ出力(0.75V) | PCIE30_PORT0_AVDD0V75, PCIE30_PORT1_AVDD0V75 | 0.7125 | 0.75 | 0.8925 | V |
| PCIe30 アナログ出力(1.8V) | PCIE30_PORT0_AVDD1V8, PCIE30_PORT1_AVDD1V8 | 1.71 | 1.8 | 1.89 | V |
| MIPI CSI DPHY アナログ出力(0.75V) | MIPI_CSI0_AVCC0V75, MIPI_CSI1_AVCC0V75 | 0.675 | 0.75 | 0.825 | V |
| MIPI CSI DPHY アナログ出力(1.8V) | MIPI_CSI0_AVCC1V8, MIPI_CSI1_AVCC1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI DCPHY アナログ出力(0.85V) | MIPI_D/C_PHY0_VDD, MIPI_D/C_PHY1_VDD | 0.7125 | 0.85 | 0.8925 | V |
| MIPI DCPHY アナログ出力(1.2V) | MIPI_D/C_PHY0_VDD_1V2, MIPI_D/C_PHY1_VDD_1V2 | 1.14 | 1.2 | 1.26 | V |
| MIPI DCPHY アナログ出力(1.8V) | MIPI_D/C_PHY0_VDD_1V8, MIPI_D/C_PHY1_VDD_1V8 | 1.71 | 1.8 | 1.89 | V |
| HDMI RXのアナログ力(0.75V) | HDMI_RX_AVDD0V75 | 0.675 | 0.75 | 0.825 | V |
| HDMI RXのアナログ力(3.3V) | HDMI_RX_DVDD3V3 | 3.135 | 3.3 | 3.465 | V |
| HDMI RXのアナログ力(3.3V) | HDMI_RX_VPH3V3 | 3.135 | 3.3 | 3.465 | V |
| HDMI/eDP TX デジタル力(0.75V) | HDMI/eDP_TX0_VDD_0V75、HDMI/eDP_TX1_VDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP TXのアナログ力(0.75V) | HDMI/eDP_TX0_AVDD_0V75、HDMI/eDP_TX1_AVDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP TXのアナログ力(1.8V) | HDMI/eDP_TX0_VDD_CMN_1V8、HDMI/eDP_TX1_VDD_CMN_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI/eDP TXのアナログ力(1.8V) | HDMI/eDP_TX0_VDD_IO_1V8、HDMI/eDP_TX1_VDD_IO_1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC アナログ出力(1.8V) | SARADC_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| OTPのアナログ力(0.75V) | OTP_VDDOTP_0V75 | 0.675 | 0.75 | 0.825 | V |
| OSC アナログ出力(1.8V) | OSC_1V8 | 1.65 | 1.8 | 1.95 | V |
| OSC入力クロック周波数 |  | NA | 24 | NA | MHz |
| 最高のCPUの頻度 |  | NA | NA | 2.2-2.4 | GHzの |
| 最高のGPUの頻度 |  | NA | NA | 1000 | MHz |
| 最高のNPUの頻度 |  | NA | NA | 1000 | MHz |
| 周囲の実用温度 | TA | 0 | NA | 80 | ℃ |

デュアル電圧 GPIO 行は、3.3V モード値と 1.8V モード値の秒をリストします。 絶対評価は推奨動作範囲ではありません。 NAおよび空白の細胞は、ソースの意味を保持します。 未指定の制限は劣りません。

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

### 3.4 一般的なIO電気特性 {#34-general-io-electrical-characteristics}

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

3.3と3.4へのノート:VDDOとDVDDの両方のデノートIO電源。 負のプルアップ電流は、元のMIN/MAX配置を保持します。列を交換しないでください。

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

PLL注記1:pは入力ディバイダー値です。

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
| ACカップリングコンデンサ(SATA) |  | 6 | NA | 12 | nF |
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
| 共通のモード干渉 50MHz-450MHz | ΔVCMRX (LF) | -50 | NA | 50 | mV |
| 共通のモード干渉 50MHz-450MHz | ΔVCMRX (LF) | -25 | NA | 25 | mV |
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
| センシング温度範囲 | TRANGE |  | -40 | NA | 125 | ℃ |
| 解像度 | TLSB |  | NA | 1 | NA | ℃ |

## 4. . 熱管理 {#4-thermal-management}

信頼性および操作のために、絶対最高の接合温度は下方に残さなければなりません 125°C . . . パッケージの熱値はシミュレーション参照であり、物理的テストに対してチェックする必要があります。 参照 PCBに10の層、次元があります 114mm x 101mm , で 25°C 周囲。

| パラメータ | シンボル | 典型的な | ユニット |
| --- | --- | --- | --- |
| 接合部から周囲熱抵抗 | 𝜽 𝑱𝑨 | 8.7 | (℃/𝑾) |
| ジャンクション・ツー・ボードの熱抵抗 | 𝜽 𝑱𝑩 | 3.5 | (℃/𝑾) |
| 接合部対ケース熱抵抗 | 𝜽 𝑱𝑪 | 0.12 | (℃/𝑾) |

## バージョンの和解とソースの曖昧さ {#version-reconciliation-and-source-ambiguities}

- Rev 1.7 は、周囲の動作を 20–85°C にリストします。 Rev 2.0 は 0–80°C を指定します。 現在のテーブルは2.0を使用しています。古い範囲は現在の保証ではありません。
- ボールE26では、GPIO1_B6_dは2.0でGPIO1_B6_uに変更します。 ボールに他の多重化された関数は、このボールに取り付けたままです。
- PMUIO2_1V8/VCCIO2_1V8/VCCIO4_1V8/VCCIO5_1V8/VCCIO6_1V8は旧電圧テーブルの名称を変更しました PMUIO2/VCCIO2/VCCIO4/VCCIO5/VCCIO6.
- LPDDR5Xおよび表示/VOPのタイミングの条件は加えられます。 カメラCPHYの単語ングは、2.5Gbpsから2.5Gsps/レーンに変更します。 古いブロック図は、Mali-G610 MC4 と述べています。 新しい図と機能テキストは、MP4 と言います。
- Rev 1.7 §1.2.10 は、BT.1120 の 8bit までの RGB を記述します。Rev 2.0 はこの文を削除します。 旧バージョン情報としてのみ、追加の現在の機能ではありません。
- ソースは、MIPI CSI DPHYとSARADCの3-10を繰り返します。 HF共通モード干渉のマキシマ(100/50mV)と2つのLF範囲(-50-50/-25-25mV)をさらに条件なく提供します。 両列は残ります。
- ソースは、DDR IO VOH=0.25V を MIN と VOL=0.2V に MAX に配置します。レイアウトは保持されます。 TSADC試験条件は、精度の行のみに適用されます。
- セクション4は、125°Cの下の接合温度を要求します。, 絶対的なテーブルリストの最大125°C.. どちらのワーディングも保持されます。 このデータシートには、登録マップのチャプターは含まれていません。

## 公式リファレンス {#official-references}

- [ArmSoM ドキュメント](https://docs.armsom.org/)
- [Rockchip](https://www.rock-chips.com/)

{% endraw %}
