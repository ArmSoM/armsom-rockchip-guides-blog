---
title: RockchipRK3588Cデータシート:仕様、ピン、電気限界
description: RockchipRK3588Cデータシート:仕様、ピン、電気限界 — Rev1.3
excerpt: RockchipRK3588Cデータシート:仕様、ピン、電気限界
translation_key: 214-rockchip-rk3588c-datasheet
slug: 214-rockchip-rk3588c-datasheet
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588C
- データシート
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3588Cデータシート:仕様、ピン、電気限界

プラットフォームのArmSoMは、RK3588Cのプラットフォームリファレンスです。 チップ機能がボードの互換性を確立しません。実際のデバイス、回路図、レール、BSP を確認します。 ハードウェアテストは行いません。 ソース図とシミュレート熱値がRockchip材料です。 SDK/kernel のバージョンを指定していません。 唯一の供給元は、CNディレクトリに保存された2024-12-12、33ページ日付の英語RK3588CデータシートRev1.3です。すべての数字は英語のオリジナルです。

## 1.1 {#11}

RK3588C NVR および端付属品装置のための低電力、高性能プロセッサです。 NEONコプロセッサーで、それぞれ4コアと4コアのCortex-A76コアを統合します。 ハードウェアエンジンは、要求の厳しいアプリケーションを加速します。 ビデオ解読はH.265および VP9 8K@30fpsの8K@60fps、H.264、および AV1 4K@60fpsで H.264とH.265エンコーディングは、8K@30fpsをサポートしています。高品質のJPEGエンコーディング/デコードと専用の画像のプリプロセスとポスト処理も統合されています。 3D GPUはOpenGLES 1.1、2.0、3.2、OpenCLを2.2、Vulkan 1.2まで対応しています。 MMU を搭載した専用の 2D エンジンで、ディスプレイ操作を加速します。 NPUは混合されたサポートします INT4/INT8/INT16/FP16 業務と業務 6 TOPS ;TensorFlow、MXNet、PyTorch、Caffeのモデルを変換することができます。 4チャンネルの外部メモリインターフェースがサポート LPDDR4/LPDDR4X 帯域幅の要求。 包括的な周辺インターフェースセットは、フレキシブルなアプリケーションをサポートします。

## 1.2.1 {#121}

マイクロプロセッサ。 4 ARM Cortex-A76 MPCore と 4 ARM Cortex-A55 MPCore アプリケーションプロセッサーは、高性能、低電力、キャッシュを組み合わせます。 DSU(DynamIQ共有ユニット)は、DynamiIQクラスタ用のL3メモリシステム、制御ロジック、外部インタフェースが含まれています。 ARMv8-A の命令セットは媒体/信号処理および ARMv8 の暗号の延長のための ARM ネオン高度 SIMD を含む十分に、実装されます; TrustZone は支えられます。 各 A76 は 64KB L1 命令、64KB L1 データおよび 512KB L2 のキャッシュがあります; 各 A55 に 32KB L1 命令、32KB L1 データおよび 128KB L2 のキャッシュがあります。 コアは、3MB L3 を 8 個分に分けて共有します。 独立した電力ドメインは、内部電源スイッチをサポートし、外部に制御されたオン/オフ動作を異なるアプリケーション向けにサポートします。 PD_CPU_0 / 2/3は、それぞれA55コア1/2 / 3 / 4、PD_CPU_4/5/6/7からA76コア1/2 / 3 / 4に対応します。 それぞれNEON、FPUおよびL1 / L2命令/データキャッシュが含まれます。 DVFS:A76_0+A76_1、A76_2+A76_3、およびDSU+Cortex-A55を支える3つの別々の電圧ドメイン。

## 1.2.2 {#122}

メモリ組織。 SPI、eMMC または SD/MMC を介してオンチップブートROMブートをブートし、USB OTG を介してシステムコードをダウンロードします。 共有メモリはVD_LOGIC、VD_PMUのPMU SRAMで低電力アプリケーションを提供しています。 外部の動的メモリはJEDEC LPDDR4/LPDDR4X、最大2つのランク/チップがチャネルごとに選択し、32GBまでの総アドレス空間に相当します。 SDRAMは、パワーダウンと自己リフレッシュをサポートします。 eMMCインターフェイスはJEDEC eMMC 5.1/5.0と十分に従います、4.51およびより前の後方互換性があります;HS400、HS200、DDR50およびレガシー モードは1 -、4または8ビット バスを使用します。 SD/MMCは4ビット バスのSD3.0およびMC 4.51を支えます。 FSPI は、シリアルフラッシュから1～2～4ビットバスと2チップ選択でデータを転送します。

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

ビデオ入力。 1つの8/10/12/16ビット標準DVPインターフェイスは150MHzまで、BT.601/BT.656/BT.1120を支え、構成可能なpixel_clk/hsync/vsyncの極性があります。

## 1.2.9 {#129}

インターフェイスを表示します。 1つのHDMI2.1 TXはX3/x4 FRL、HDMI2.1 TMDSおよびより前の指定、FRL率3/6/8/10/12Gbps、10bitまでの7680x4320@60Hz、RGB/YUV、DSC1.2aおよびHDCP2.3.3. 1つのHDMI2.0/eDP1.4 TXコンボはHDMIかeDPを一度に許可します。 eDPはx1/x2/x4および1.62/2.7/5.4Gbpsを支えます。 HDMIは10bitまでのRGB/YUVの4096x2160@60Hz、DSC1.2aおよびHDCP2.3に達します;eDPはRGB/YCbCr4の4K@60Hzに達します:4/YCbCr4:2、部品ごとの8/10ビットおよびHDCP1.3。 HDMI タイミングは CTA-861 に従うべきです; 標準外 HSYNC/HBP/HFP は 4 つのピクセルに合わせるべきです。 1つのDP TX1.4aはUSB3.1 Gen1と結合します、サポート1/2/4車線、1.62/2.7/5.4/8.1Gbps、7680x4320@30Hz、10bitまでのRGB/YUV、SST、タイプC DPのAltモードおよびHDCP2.3/1.3。 DPのタイミングはCTA-861に従うべきです;標準外HSYNC/HBP/HFPの最低は16ピクセルです。 BT.1120出力は1920x1080@60Hzおよび150MHzに達します。

## 1.2.10 {#1210}

ビデオ出力プロセッサ。 最高の出力:ビデオ ポート0 7680x4320@60Hz;ポート1およびポート2各4096x4320@60Hz;ポート3 2048x1080@60Hz。 クラスタ0/1/2/3 各サポート4096x4320の入出力、AFBCD、RGB/YUV/YUYVの4–1/4および回転をスケーリング。 ESMART0/1/2/3 各サポート4096x4320の入出力、RGB/YUV/YUYVのスケール8–1/8および4地域。 オーバーレイは、RGBまたはYUVで最大8層(クラスター+4つのESMART)を組み合わせます。 後処理はHDR10/HLG、HDR2SDR/SDR2HDRおよび3D-LUT/P2I/CSC/BCSH/DITHER/CABC/GAMMA/COLORBARを支えます。 書き込みバックは、ARGB8888 / RGB888 / RGB565 / YUV420を1920x1080まで使用しています。 VOP タイミングは、HACTIVE を 4 ピクセルに合わせる必要があります。 分割モードでは、MIPIデュアルチャンネルモードまたはYUV420、POST HSYNC / HBP / HFPは2ピクセルに合わせなければなりません。 MIPI DSCのビデオ モードはPST HSYNC/HBP/HFPを少なくとも16ピクセルおよびDSC_SYS_CTRL HSYNC/HBP/HFPを少なくとも8ピクセル要求します。

## 1.2.11 {#1211}

オーディオインターフェイス。 I2S0は4 TXまたは4 RXチャネルまで対応しています。I2S1は8 TXおよび8 RXチャネルまで対応しています。 両方とも16-32ビット解像度、192kHz、ソフトウェア選択可能なマスター/スレーブ、I2Sノーマル/左/右調整、PCM初期/late1/late2/late3およびTDMノーマル、ハーフサイクル/ワンサイクル/ 2サイクル左シフトまたは右シフト。 I2S/PCM/TDMは同時に動作しません。 I2S2/I2S3 各サポート2 TXと2 RXチャンネル、16-32ビット、192kHz、プログラム可能なマスター/スレーブ、同じ3 I2Sと4 PCMフォーマット; I2SとPCMは同時に実行できません。 SPDIF0/1は1つの32ビットの場所に2つの16ビットのサンプルを、出力バイフェーズのステレオ、32ビット 緩衝で左/右に16–31ビット データ、移動の線形PCM 16/20/24ビットおよびサポート非線形PCMを詰めます。 PDM0/1は、最大8チャンネル、16～24ビット解像度、192kHzおよびマスターがモードを受信します。 デジタル オーディオ コーデックには、DAC チャネルとボリューム制御ごとの 3 つの混合モード、16 ビット サンプリング、I2S/PCM マスター/スレーブ、2 つのデジタル DAC チャネルと 2 つのデジタル DAC チャネルがあります。 VADはI2S/PDMの音声データを読み込み、振幅を検出し、マイクロホン配列データを保存し、組み合わせたレベルの中断をサポートします。

## 1.2.12 {#1212}

接続性。 SDIOは4ビットバスでSDIO3.0をサポートしています。 10/100/1000MbpsおよびRMIIの2つのGMACsサポートRGMIIは10/100Mbps、完全か半二重で、支えます。 USB3.1 Gen1 (USB3.2 Gen1 と USB3.0 に相当) は 5Gbps に達する。 1 つの OTG インターフェイス、USB3OTG_0 は、DP TX と結合します; 1 つのホスト インターフェイス、USB3OTG_2 は、PIPE PHY2 と結合します。 コンプライアンス:USB3.0リビジョン1.0、USB2.0を除くUSB3OTG_2、xHCI1.1。 転送には、ストリーム、中断、および非連続で制御、バルクが含まれます。同時入力/出力がサポートされています。 記述子キャッシュとデータプリフェッチは、高レイテンシシステムの性能を向上させます。 USB3OTG_2 と USB3.1 U0/U1/U2/U3 を除く、電源管理は USB2.0 LPM をサポートしています。 デバイス機能により、最大10 INおよび6 OUTエンドポイント、制御エンドポイント0を含む各カウントが提供されます。最大16の転送リソース、1つのエンドポイントまで。アプリケーション/USBセット構成モードの柔軟なエンドポイント構成。ハードウェアERDYとバースト処理。自動コントローラーデータの動きによるストリームベースのバルクエンドポイント。データのバッファを使用してインスタンス化エンドポイント; バッファインフルエンザをサポートした柔軟な記述子、バッファインフルエンザモード、複数の転送、 同時/制御転送と散乱バッファリング。 xHCIホストは、最大64デバイス、1つのストラクター、USB2.0ポートを除く1つのUSB3OTG_2、1つのスーパースピードポートと標準/オープンソースxHCI /クラスドライバをサポートしています。 DRDの特徴は静的な装置/ホスト操作およびIDベースのUSB3.1/USB2.0 OTG A/B操作;USB3OTG_2はUSB3.1 Gen1だけを支えます。 SRP、HNP、RSPはサポートしていません。 USB2.0 PHYは電池充満検出を支えます;USB3OTG_0サポート タイプC/DPのAltモード;USB3OTG_2 PHYはPCIe/SATAを共有します。 2つのUSB2.0ホストはUSB2.0に、サポート高/フル/低速480/12/1.5MbpsおよびEHCI1.0/OHCI1.0a従います。 3つのコンボのPIPE PHYsサポートPCIe2.1/SATA3.0/USB3.1のコントローラー:PHY0およびPHY1はそれぞれSATAかPCIe2.1を選びます;PHY2はSATA、PCIe2.1またはUSB3.1 Gen1を選びます。 各PCIe2.1インターフェイスは5Gbpsで1レーンを、PCI Express Base2.1に続いてRoot Complexだけを支えます。 各SATAインターフェイスに1つの6Gbpsの港が、eSATAを支え、シリアルATA3.1/AHCI1.3.1に従います。 PCIe3.0は、ベース3.0、RC / EP、2.5Gbps(1.1)、5Gbps(2.1)および8Gbps(3.0; ソースプリント8Gps)、および1x2または2x1レーンとしての集計/防爆を以下に追従します。 5つのSPIコントローラー(SPI0–SPI4)は2つの破片選択の出力およびソフトウェア選択可能なシリアル マスター/スレーブ操作を提供します。 Nine I2C マスター I2C0-I2C8 サポート 7/10 ビットのアドレス指定およびプログラム可能な時計 100kbit/s 標準モードか 400kbit/s の最高モード。 それぞれ10 UARTs UART0–UART9にそれぞれ別の64バイトTX/RX FIFOs、5/6/7/8ビットは/受諾、標準的な開始/停止/parityの4MbpsおよびすべてのUARTの自動流れ制御のための選択可能な入力クロックを送信します。 分離したUSB2.0 OTGはUSB2.0 (ソースはUSB3OTG_2を除外します)、xHCI1.1のストリーム/中断/隔離の移動、記述子のキャッシュ、データ予報および電池充満検出を含む制御/バルク。 SRP/HNP/RSP なし、静的デバイス/ホストおよび ID ベースの OTG A/B の役割を提供します。エンドポイント 0、16 転送リソース、柔軟な構成、xHCI ホストを含む 10 インチと 6 アウトエンドポイントまで 64 デバイス、1 つの割り込み機 1 つ USB2.0 ポート。

## 1.2.13 {#1213}

その他の機能。 複数のGPIOグループが、すべてのGPIO、レベル/エッジのトリガー、構成可能なレベルの極性、上昇/落下/ブースエッジのサポートを中断し、選択可能な弱プルアップ/プルダウンと駆動強度。 TS-ADCは、ユーザー定義と自動モードをサポートしています。 ユーザ定義モードでは、start_of_conversionはソフトウェア制御やハードウェア生成が完全に行われます。 自動モードはプログラム可能な高/低警報中断のしきい値およびシステム保存の温度を提供します。 セブンTS-ADCチャンネルは、独自に構成可能な温度基準を持っています。範囲は、-40-125°C、解像度1°Cです。 SARADCは12ビット解像度で1MS/sと4つのシングルエンド入力まで対応しています。 OTPは、32Kbitを4kアドレス空間非保護(ソース用語保持)で提供しています。 セキュアモードは、読み書きやプログラムの単語マスクをサポートしています。プログラミングは32ビットで、ほとんどの16ワードで読みます。読み込み/プログラムのステータスは読みやすく、失敗したプログラムのアドレスが記録されます。 パッケージ: FCCSP766L、ボディ17mm x 19mmの球の直径0.3mm、ピッチ0.6mm及び0.65mm。

## 1.3 ブロック図 {#13-block-diagram}

![1-1. . ブロック図(英語オリジナル)](/docs/rockchip-rk3588c-datasheet/images/figure-1-1.webp)

1-1. . ブロック図(英語オリジナル)

図は、1MB共有メモリ、6つのPVTMユニット、8chマーク付きの2つのSPDIFユニット、システムレジスタ、組み込みSRAM / ROM / OTPをラベル付けます。 テキストは5つのSPIコントローラーとeDP1.4を言うが、6つのSPIユニットとeDP1.3は言います。 これらのソースの矛盾は明示的です。 図のSD3.0/MMC4.5はテキストのMMC4.51と異なっています。

## 2. . パッケージ {#2-package}

### 2.1 注文 {#21-ordering}

RK3588C: RoHS、ED-FCCSP 17x19 766L、トレイ、アプリケーションプロセッサーによる840PCS。

### 2.2 マーキング {#22-markings}

Rockchipはブランドです。 RKXXXX チップ名。 ABC サブコントラクターコード。 XXXXXXXXX はダイロットです。 YYWW 日付コード; NXXXXXX FXX OSAT サブロット。 コーナーマークは、最初のピンを識別します。

![2-1. インフォメーション パッケージマーク(英語オリジナル)](/docs/rockchip-rk3588c-datasheet/images/figure-2-1.webp)

2-1. インフォメーション パッケージマーク(英語オリジナル)

![2-2. . パッケージトップビュー(英語オリジナル)](/docs/rockchip-rk3588c-datasheet/images/figure-2-2.webp)

2-2. . パッケージトップビュー(英語オリジナル)

### 2.3 寸法 {#23-dimensions}

![2-3. . パッケージの最下図(英語オリジナル)。](/docs/rockchip-rk3588c-datasheet/images/figure-2-3.webp)

2-3. . パッケージの最下図(英語オリジナル)。

![2-4. . パッケージ側ビュー(英語オリジナル)](/docs/rockchip-rk3588c-datasheet/images/figure-2-4.webp)

2-4. . パッケージ側ビュー(英語オリジナル)

![2-5. . パッケージ寸法(英語オリジナル)](/docs/rockchip-rk3588c-datasheet/images/figure-2-5.webp)

2-5. . パッケージ寸法(英語オリジナル)

| シンボル | 最小mm | チップ mm | 最高 mm | 最低のインチ | Typ のインチ | 最高のインチ |
| --- | --- | --- | --- | --- | --- | --- |
| A | 1.04 | 1.150 | 1.221 | 0.041 | 0.045 | 0.048 |
| A1 | 0.160 | 0.210 | 0.260 | 0.006 | 0.008 | 0.010 |
| A2 | 0.860 | 0.940 | 0.990 | 0.034 | 0.037 | 0.039 |
| A3 | 0.570 | 0.600 | 0.630 | 0.022 | 0.024 | 0.025 |
| c | 0.300 | 0.340 | 0.380 | 0.012 | 0.013 | 0.015 |
| D | 16.900 | 17.000 | 17.100 | 0.665 | 0.669 | 0.673 |
| E | 18.900 | 19.000 | 19.100 | 0.744 | 0.748 | 0.752 |
| D1 | — | 16.200 | — | — | 0.638 | — |
| E1 | — | 18.000 | — | — | 0.709 | — |
| e1 | — | 0.600 | — | — | 0.024 | — |
| e2 | — | 0.650 | — | — | 0.026 | — |
| b | 0.260 | 0.310 | 0.360 | 0.010 | 0.012 | 0.014 |

不適当な許容(mm/inch): aaa 0.150/0.006; ccc 0.200/0.008; ddd 0.150/0.006; eee 0.150/0.006; fff 0.080/0.003。 Typ は、NOM のソースに対応します。

### 2.4–2.5 {#2425}

湿気の感受性 MSL3; 鉛の終わり/球材料 SnAgCu。

### 2.6 完全なピン テーブル {#26-complete-pin-table}

| ピン名 | ピン | ピン名 | ピン |
| --- | --- | --- | --- |
| VSS_1 | A1 | RFU3 | F22 |
| DDR_CH1_DQ10_C | A2 | I2S0_SDO2/I2S0_SDI3/PDM0_SDI1_M0/GPIO1_D1 | F23 |
| DDR_CH1_DQ8_C | A3 | PDM1_CLK1_M1/PCIE30X1_0_WAKEN_M2/SATA0_ACT_LED_M1/UART4_TX_M2/SPI0_CLK_M2/GPIO1_B3 | F24 |
| DDR_CH1_DQ14_C | A4 | VOP_POST_EMPTY/I2C4_SDA_M3/UART6_RTSN_M1/PWM0_M2/SPI4_CLK_M2/GPIO1_A2 | F25 |
| DDR_CH1_DQ12_C | A5 | VSS_40 | F26 |
| DDR_CH1_DM0_C | A6 | PCIE30_PORT0_TX0N | F27 |
| DDR_CH1_DQ5_C | A7 | PCIE30_PORT0_TX0P | F28 |
| DDR_CH1_DQ0_C | A8 | VSS_39 | F21 |
| DDR_CH1_DQ2_C | A9 | DDR_CH0_DQ13_B | G1 |
| VSS_2 | A10 | DDR_CH0_DQ14_B | G2 |
| DDR_CH1_A2_D | A13 | VSS_41 | G3 |
| DDR_CH1_DQ2_D | A15 | DDR_CH0_DQS1N_B | G5 |
| DDR_CH1_DQ0_D | A16 | VSS_42 | G6 |
| DDR_CH1_DQ12_D | A17 | VSS_43 | G7 |
| DDR_CH1_DQ14_D | A18 | DDR_CH1_A2_C | G8 |
| DDR_CH1_DQ8_D | A19 | VSS_44 | G9 |
| DDR_CH1_DQ10_D | A20 | VSS_45 | G10 |
| DDR_CH1_DM0_D | A21 | DDR_CH1_A5_C | G11 |
| PDM1_SDI0_M1/PCIE30X1_1_PERSTN_M2/PWM3_IR_M3/SPI2_CS0_M0/GPIO1_A7 | A23 | VSS_46 | G12 |
| I2C8_SDA_M2/UART1_CTSN_M1/PWM15_IR_M3/GPIO1_D7 | A25 | VSS_47 | G13 |
| I2C8_SCL_M2/UART1_RTSN_M1/PWM14_M2/GPIO1_D6 | A26 | DDR_CH1_A1_D | G14 |
| SPDIF0_TX_M0/I2C5_SCL_M3/UART1_TX_M1/GPIO1_B6 | A27 | VSS_48 | G15 |
| VSS_3 | A28 | VSS_49 | G16 |
| DDR_CH0_DQ9_A | AA1 | DDR_CH1_LP4/4X_CS0_D | G17 |
| DDR_CH0_DQ8_A | AA2 | VSS_50 | G18 |
| VSS_117 | AA3 | VSS_51 | G19 |
| VSS_118 | AA4 | DDR_CH1_DQ6_D | G20 |
| DDR_CH0_DQ13_A | AA5 | RFU1 | G21 |
| DDR_CH0_DQ12_A | AA6 | RFU4 | G22 |
| VSS_119 | AA7 | VSS_52 | G23 |
| VSS_120 | AA8 | VSS_53 | G24 |
| VSS_121 | AA21 | VSS_54 | G25 |
| VCCIO5_1V8 | AA22 | VSS_55 | G26 |
| GMAC1_MDC/I2C8_SCL_M4/UART7_RTSN_M1/PWM14_M0/SPI1_CS0_M1/GPIO3_C2 | AA23 | PCIE30_PORT0_RX1N | G27 |
| EMMC_RSTN/I2C2_SCL_M2/UART5_RTSN_M1/GPIO2_A3 | AA24 | PCIE30_PORT0_RX1P | G28 |
| EMMC_CLKOUT/GPIO2_A1 | AA25 | DDR_CH0_DQ7_B | H1 |
| GMAC1_RXD3/SDIO_D3_M1/I2S3_SDO/AUDDSM_RN/FSPI_D3_M2/UART8_RX_M1/SPI4_CS0_M1/GPIO3_A3 | AA26 | DDR_CH0_DQ12_B | H2 |
| EMMC_D7/FSPI_CS1N_M0/GPIO2_D7 | AA27 | VSS_56 | H3 |
| I2S1_MCLK_M1/JTAG_TCK_M2/I2C1_SCL_M0/UART2_TX_M0/PCIE30X1_1_CLKREQN_M0/GPIO0_B5 | AA28 | DDR_CH0_DQS0P_B | H4 |
| DDR_CH0_DM1_A | AB1 | DDR_CH0_DQS0N_B | H5 |
| DDR_CH0_DQ11_A | AB2 | VSS_57 | H6 |
| VSS_122 | AB3 | VSS_58 | H7 |
| VSS_123 | AB5 | DDR_CH1_ZQ_C | H8 |
| AVSS_2 | AB8 | VSS_59 | H9 |
| VCCIO3_1V8 | AB21 | VSS_60 | H10 |
| EMMC_D6/FSPI_CS0N_M0/GPIO2_D6 | AB26 | VSS_61 | H11 |
| EMMC_D2/FSPI_D2_M0/GPIO2_D2 | AB27 | VSS_62 | H12 |
| DDR_CH0_DQ10_A | AC1 | VSS_63 | H13 |
| VSS_124 | AC2 | VSS_64 | H14 |
| VSS_125 | AC3 | VSS_65 | H15 |
| DDR_CH0_DQS1N_A | AC4 | VSS_66 | H16 |
| DDR_CH0_DQS1P_A | AC5 | VSS_67 | H17 |
| VSS_126 | AC6 | VSS_68 | H18 |
| AVSS_3 | AC7 | DDR_CH1_ZQ_D | H19 |
| HDMI_TX0_VDD_0V75 | AC8 | VSS_69 | H20 |
| VCCIO6_1V8 | AC21 | VSS_70 | H21 |
| ETH0_REFCLKO_25M/I2S2_SDI_M0/I2C6_SCL_M2/SPI1_CS0_M0/GPIO2_C3 | AC22 | VSS_71 | H22 |
| EMMC_CMD/FSPI_CLK_M0/GPIO2_A0 | AC23 | VSS_72 | H23 |
| VSS_127 | AC24 | PCIE30_PORT0_REF_CLKP | H24 |
| EMMC_DATA_STROBE/I2C2_SDA_M2/UART5_CTSN_M1/GPIO2_A2 | AC25 | PCIE30_PORT0_REF_CLKN | H25 |
| EMMC_D1/FSPI_D1_M0/GPIO2_D1 | AC26 | VSS_73 | H26 |
| EMMC_D4/I2C1_SCL_M3/UART5_RX_M2/GPIO2_D4 | AC27 | PCIE30_PORT0_RX0N | H27 |
| EMMC_D0/FSPI_D0_M0/GPIO2_D0 | AC28 | PCIE30_PORT0_RX0P | H28 |
| SDMMC_D0/PDM1_SDI3_M0/JTAG_TCK_M1/I2C3_SCL_M4/UART2_TX_M1/PWM8_M1/GPIO4_D0 | AD2 | DDR_CH0_DQ1_B | J1 |
| SDMMC_D1/PDM1_SDI2_M0/JTAG_TMS_M1/I2C3_SDA_M4/UART2_RX_M1/PWM9_M1/GPIO4_D1 | AD3 | DDR_CH0_DQ0_B | J2 |
| SDMMC_CMD/PDM1_CLK1_M0/MCU_JTAG_TCK_M0/UART5_RX_M0/PWM7_IR_M1/GPIO4_D4 | AD4 | DDR_CH0_DQ2_B | J3 |
| VSS_128 | AD5 | VSS_74 | J4 |
| VSS_129 | AD6 | DDR_CH0_LP4/4X_CS0_B | J5 |
| AVSS_4 | AD7 | VSS_75 | J6 |
| HDMI_TX0_VDD_IO_1V8 | AD8 | DDR_CH0_ZQ_B | J7 |
| HDMI/eDP_TX1_VDD_0V75 | AD9 | VSS_76 | J8 |
| HDMI/eDP_TX1_AVDD_0V75 | AD10 | VSS_77 | J21 |
| VSS_130 | AD11 | PCIE30_PORT0_RESREF | J22 |
| VSS_131 | AD12 | AVSS1_1 | J23 |
| VDD_GPU_9 | AD13 | PCIE20_2_REFCLKP | J24 |
| VDD_GPU_10 | AD14 | PCIE20_2_REFCLKN | J25 |
| VSS_132 | AD15 | AVSS1_2 | J26 |
| VSS_133 | AD16 | PCIE20_2_TXP/SATA30_2_TXP/USB30_SSTXP | J27 |
| VSS_134 | AD17 | PCIE20_2_TXN/SATA30_2_TXN/USB30_SSTXN | J28 |
| VSS_135 | AD18 | DDR_CH0_DQ3_B | K2 |
| VSS_136 | AD19 | VSS_78 | K3 |
| VSS_137 | AD20 | VSS_79 | K5 |
| VSS_138 | AD21 | VSS_80 | K7 |
| VSS_139 | AD22 | DDR_CH01_VDDQ_CKE | K8 |
| VSS_140 | AD23 | VSS_81 | K21 |
| RFU8 | AD24 | PCIE30_PORT0_AVDD0V75 | K22 |
| GMAC0_TXD2/SDIO_D3_M0/I2C8_SDA_M1/UART6_CTSN_M0/GPIO2_B1 | AD25 | AVSS1_3 | K23 |
| EMMC_D3/FSPI_D3_M0/GPIO2_D3 | AD26 | AVSS1_4 | K24 |
| EMMC_D5/I2C1_SDA_M3/UART5_TX_M2/GPIO2_D5 | AD27 | AVSS1_5 | K25 |
| HDMI_TX0_D3N | AE1 | AVSS1_6 | K26 |
| AVSS_5 | AE2 | PCIE20_2_RXN/SATA30_2_RXN/USB30_SSRXN | K27 |
| SDMMC_CLK/PDM1_CLK0_M0/TEST_CLKOUT_M0/MCU_JTAG_TMS_M0/UART5_TX_M0/GPIO4_D5 | AE3 | PCIE20_2_RXP/SATA30_2_RXP/USB30_SSRXP | K28 |
| SDMMC_D3/PDM1_SDI0_M0/JTAG_TMS_M0/I2C8_SDA_M0/UART5_RTSN_M0/PWM10_M1/GPIO4_D3 | AE4 | DDR_CH0_CKB_B | L1 |
| SDMMC_D2/PDM1_SDI1_M0/JTAG_TCK_M0/I2C8_SCL_M0/UART5_CTSN_M0/GPIO4_D2 | AE5 | DDR_CH0_CK_B | L2 |
| AVSS_6 | AE6 | VSS_82 | L3 |
| AVSS_7 | AE7 | DDR_CH0_A3_B | L4 |
| HDMI/eDP_TX1_VDD_IO_1V8 | AE8 | DDR_CH0_A2_B | L5 |
| HDMI_TX0_VDD_CMN_1V8 | AE10 | VSS_83 | L6 |
| VSS_141 | AE11 | DDR_CH0_LP4/4X_CS1_B | L7 |
| VSS_142 | AE12 | VSS_84 | L8 |
| VSS_143 | AE13 | PCIE30_PORT0_AVDD1V8 | L21 |
| VSS_144 | AE14 | PCIE20_SATA30_USB30_2_AVDD_0V85 | L22 |
| VSS_145 | AE15 | AVSS1_7 | L23 |
| VSS_146 | AE16 | PCIE20_1_REFCLKP | L24 |
| VDD_LOGIC_10 | AE17 | PCIE20_1_REFCLKN | L25 |
| VDD_LOGIC_11 | AE18 | AVSS1_8 | L26 |
| VDD_LOGIC_12 | AE19 | PCIE20_1_RXP/SATA30_1_RXP | L27 |
| VDD_LOGIC_13 | AE20 | PCIE20_1_RXN/SATA30_1_RXN | L28 |
| VSS_147 | AE21 | DDR_CH0_CKB_A | M1 |
| VSS_148 | AE22 | DDR_CH0_CK_A | M2 |
| RFU7 | AE23 | VSS_85 | M3 |
| GMAC0_RXD2/SDIO_D0_M0/UART6_RX_M0/GPIO2_A6 | AE24 | VSS_86 | M4 |
| GMAC0_TXD3/SDIO_CMD_M0/I2C3_SCL_M3/GPIO2_B2 | AE25 | DDR_CH0_A1_B | M5 |
| LITCPU_AVS/SPI3_CLK_M2/GPIO0_D3 | AE26 | DDR_CH0_A0_B | M6 |
| I2S1_SDO2_M1/PDM0_SDI2_M1/PWM3_IR_M0/I2C1_SCL_M2/HDMI_TX0_SDA_M1/SPI3_CS0_M2/SATA_CPDET/GPIO0_D4 | AE27 | VSS_87 | M7 |
| I2S1_LRCK0_M1/PWM0_M0/I2C2_SCL_M0/SPI0_CS1_M0/PCIE30X1_1_PERSTN_M0/GPIO0_B7 | AE28 | VSS_88 | M8 |
| AVSS_8 | AF1 | PCIE20_SATA30_1_AVDD_1V8 | M21 |
| HDMI_TX0_D3P | AF2 | PCIE20_SATA30_1_AVDD_0V85 | M22 |
| AVSS_9 | AF3 | AVSS1_9 | M23 |
| AVSS_10 | AF4 | PCIE20_0_REFCLKP | M24 |
| AVSS_11 | AF5 | PCIE20_0_REFCLKN | M25 |
| AVSS_12 | AF6 | AVSS1_10 | M26 |
| AVSS_13 | AF7 | PCIE20_1_TXN/SATA30_1_TXN | M27 |
| AVSS_14 | AF8 | PCIE20_1_TXP/SATA30_1_TXP | M28 |
| AVSS_15 | AF9 | DDR_CH0_A4_A | N2 |
| HDMI/eDP_TX1_VDD_CMN_1V8 | AF10 | DDR_CH0_A5_A | N3 |
| USB20_AVDD_3V3 | AF11 | VSS_89 | N5 |
| AVSS_16 | AF12 | VSS_90 | N7 |
| AVSS_17 | AF13 | VSS_91 | N8 |
| AVSS_18 | AF14 | PCIE20_SATA30_0_AVDD_1V8 | N21 |
| TYPEC0_DP0_VDDH_1V8 | AF15 | PCIE20_SATA30_0_AVDD_0V85 | N22 |
| SARADC_AVDD_1V8 | AF17 | TVSS | N23 |
| VSS_149 | AF18 | AVSS1_11 | N24 |
| CIF_VSYNC/BT1120_D9/I2S1_SDO2_M0/PCIE20X1_2_BUTTON_RSTN/I2C7_SDA_M3/UART8_CTSN_M0/PWM15_IR_M1/GPIO4_B3 | AF20 | AVSS1_12 | N25 |
| VCCIO6 | AF21 | AVSS1_13 | N26 |
| GMAC0_PPSCLK/TEST_CLKOUT_M1/HDMI_TX1_CEC_M0/UART9_RX_M0/SPI1_CS1_M0/GPIO2_C4 | AF22 | PCIE20_0_TXP/SATA30_0_TXP | N27 |
| SPDIF1_TX_M1/I2S1_SDO0_M0/PCIE30X1_0_BUTTON_RSTN/SATA2_ACT_LED_M0/I2C6_SCL_M3/UART8_RX_M0/SPI0_CS1_M1/GPIO4_B1 | AF23 | PCIE20_0_TXN/SATA30_0_TXN | N28 |
| GMAC0_RXCLK/SDIO_D2_M0/I2C8_SCL_M1/UART6_RTSN_M0/GPIO2_B0 | AF24 | VSS_92 | P2 |
| CIF_D15/I2C7_SDA_M2/UART9_CTSN_M2/PWM10_M2/SPI0_CLK_M3/GPIO3_D3 | AF25 | DDR_CH0_DQ3_A | P3 |
| I2S1_SDI2_M1/PDM0_SDI0_M1/I2C6_SDA_M0/UART1_RTSN_M2/PWM6_M0/SPI0_MISO_M0/PCIE30X4_WAKEN_M0/GPIO0_C7 | AF26 | DDR_CH0_A4_B | P4 |
| I2S1_LRCK1_M1/PDM0_CLK1_M1/PWM2_M0/UART0_RX_M0/I2C4_SDA_M2/DP0_HPDIN_M1/PCIE30X1_0_WAKEN_M0/GPIO0_C4 | AF27 | DDR_CH0_A5_B | P5 |
| HDMI_TX0_D0P | AG1 | VSS_93 | P6 |
| HDMI_TX0_D0N | AG2 | DDR_CH0_LP4/4X_CKE0_B | P7 |
| AVSS_19 | AG3 | VSS_94 | P8 |
| HDMI_TX0_REXT | AG4 | OSC_1V8 | P21 |
| HDMI_TX1_SBDN/EDP_TX1_AUXN | AG5 | VSS_95 | P22 |
| USB20_HOST0_REXT | AG6 | TSADC_SHUT_ORG/TSADC_SHUT/GPIO0_A1 | P23 |
| AVSS_20 | AG7 | PMIC_SLEEP1/GPIO0_A2 | P24 |
| USB20_HOST0_DP | AG8 | SPI2_MOSI_M2/I2C0_SDA_M0/GPIO0_A6 | P25 |
| USB20_AVDD_1V8 | AG9 | AVSS1_14 | P26 |
| USB20_DVDD_0V75 | AG10 | PCIE20_0_RXN/SATA30_0_RXN | P27 |
| TYPEC0_USB20_VBUSDET | AG11 | PCIE20_0_RXP/SATA30_0_RXP | P28 |
| TYPEC0_USB20_OTG_ID | AG12 | DDR_CH0_DQ2_A | R1 |
| TYPEC0_DP0_VDD_0V85 | AG14 | DDR_CH0_DQ1_A | R2 |
| TYPEC0_DP0_VDDA_0V85 | AG15 | DDR_CH0_DQ5_A | R3 |
| AVSS_21 | AG17 | VSS_96 | R4 |
| BT1120_D11/PCIE30X4_WAKEN_M1/SATA1_ACT_LED_M0/UART9_RX_M1/PWM12_M1/SPI3_MISO_M1/GPIO4_B5 | AG18 | DDR_CH0_LP4/4X_CKE1_A | R5 |
| CIF_CLKIN/BT1120_CLKOUT/I2S1_SDI3_M0/I2C6_SDA_M3/UART8_TX_M0/SPI2_CS1_M1/GPIO4_B0 | AG20 | DDR_CH0_LP4/4X_CKE1_B | R6 |
| BT1120_D12/PCIE30X4_PERSTN_M1/SATA0_ACT_LED_M0/I2C5_SCL_M1/PWM13_M1/SPI3_MOSI_M1/GPIO4_B6 | AG21 | VSS_97 | R7 |
| RFU6 | AG22 | VSS_98 | R8 |
| CIF_HREF/BT1120_D8/I2S1_SDO1_M0/PCIE30X1_1_BUTTON_RSTN/I2C7_SCL_M3/UART8_RTSN_M0/PWM14_M1/SPI0_CS0_M1/GPIO4_B2 | AG23 | PMU_0V75 | R21 |
| GMAC0_TXCLK/SDIO_CLK_M0/I2C3_SDA_M3/GPIO2_B3 | AG24 | PMUIO2 | R22 |
| RFU5 | AG25 | PMIC_INT_L/GPIO0_A7 | R23 |
| CIF_D12/PCIE20X1_2_WAKEN_M0/HDMI_TX0_SDA_M2/I2C5_SDA_M0/UART4_RX_M1/PWM8_M2/SPI3_CLK_M3/GPIO3_D0 | AG26 | SPI2_MISO_M2/I2C0_SCL_M0/GPIO0_B3 | R24 |
| I2S1_SCLK0_M1/JTAG_TMS_M2/I2C1_SDA_M0/UART2_RX_M0/PCIE30X1_1_WAKEN_M0/GPIO0_B6 | AG27 | SDMMC_DET/GPIO0_A4 | R25 |
| I2S1_SCLK1_M1/PDM0_CLK0_M1/PWM1_M0/I2C2_SDA_M0/SPI0_MOSI_M0/PCIE30X1_0_CLKREQN_M0/GPIO0_C0 | AG28 | VSS_99 | R26 |
| HDMI_TX0_D1P | AH1 | XOUT_24M | R27 |
| HDMI_TX0_D1N | AH2 | XIN_24M | R28 |
| AVSS_22 | AH3 | DDR_CH0_DQ4_A | T2 |
| HDMI/eDP_TX1_REXT | AH4 | VSS_100 | T3 |
| HDMI_TX1_SBDP/EDP_TX1_AUXP | AH5 | VSS_101 | T5 |
| USB20_HOST1_REXT | AH6 | VSS_102 | T7 |
| USB20_HOST0_DM | AH8 | VSS_103 | T8 |
| USB20_OTG1_REXT | AH9 | PMUIO1_1V8 | T21 |
| TYPEC0_USB20_OTG0_REXT | AH11 | REFCLK_OUT/GPIO0_A0 | T27 |
| TYPEC0_DP0_REXT | AH12 | DDR_CH0_DQS0N_A | U1 |
| SARADC_IN1 | AH14 | DDR_CH0_DQS0P_A | U2 |
| SARADC_IN3 | AH15 | VSS_104 | U3 |
| SARADC_IN2 | AH17 | DDR_CH0_LP4/4X_CKE0_A | U4 |
| CIF_CLKOUT/BT1120_D10/I2S1_SDO3_M0/PCIE30X4_CLKREQN_M1/DP0_HPDIN_M0/SPDIF0_TX_M1/UART9_TX_M1/PWM11_IR_M1/GPIO4_B4 | AH18 | DDR_CH0_A3_A | U5 |
| BT1120_D14/PCIE20X1_2_WAKEN_M1/HDMI_TX0_SDA_M0/I2C8_SCL_M3/SPI3_CS0_M1/GPIO4_C0 | AH20 | VSS_105 | U6 |
| BT1120_D15/SPDIF1_TX_M2/PCIE20X1_2_PERSTN_M1/HDMI_TX0_CEC_M0/I2C8_SDA_M3/PWM6_M1/SPI3_CS1_M1/GPIO4_C1 | AH21 | DDR_CH0_A1_A | U7 |
| VSS_150 | AH22 | VSS_106 | U8 |
| GMAC0_TXEN/I2S2_LRCK_M0/I2C2_SDA_M1/UART1_RTSN_M0/SPI1_CLK_M0/GPIO2_C0 | AH23 | PMUIO2_1V8 | U21 |
| GMAC0_RXD0/I2C2_SCL_M1/UART1_CTSN_M0/SPI1_MISO_M0/GPIO2_C1 | AH24 | VSS_107 | U22 |
| CIF_D14/I2C7_SCL_M2/UART9_RTSN_M2/SPI0_MOSI_M3/GPIO3_D2 | AH25 | I2S1_SDO1_M1/I2C0_SDA_M2/UART1_RX_M2/SPI3_MOSI_M2/HDMI_TX1_CEC_M1/GPIO0_D2 | U23 |
| GMAC1_TXD1/I2S2_MCLK_M1/UART2_CTSN/GPIO3_B4 | AH26 | I2S1_SDI3_M1/PDM0_SDI1_M1/I2C6_SCL_M0/UART1_CTSN_M2/PWM7_IR_M0/SPI3_MISO_M2/PCIE30X4_PERSTN_M0/GPIO0_D0 | U24 |
| PMIC_SLEEP_3/GPIO0_C1 | AH27 | PMIC_SLEEP_5/GPIO0_C3 | U25 |
| HDMI_TX0_D2P | AJ1 | SPI2_CS0_M2/I2C1_SDA_M1/PWM5_M0/UART0_TX_M1/GPIO0_B1 | U26 |
| HDMI_TX0_D2N | AJ2 | SPI2_CS1_M2/I2C1_SCL_M1/UART0_RX_M1/GPIO0_B0 | U27 |
| AVSS_23 | AJ3 | SPI2_CLK_M2/SDMMC_PWREN/PMU_DEBUG/GPIO0_A5 | U28 |
| AVSS_24 | AJ4 | DDR_CH0_DQ0_A | V2 |
| AVSS_25 | AJ5 | DDR_CH0_DM0_A | V3 |
| AVSS_26 | AJ6 | VSS_108 | V4 |
| AVSS_27 | AJ7 | DDR_CH0_LP4/4X_CS1_A | V5 |
| AVSS_28 | AJ8 | DDR_CH0_LP4/4X_CS0_A | V6 |
| AVSS_29 | AJ9 | DDR_CH0_RESET_A | V7 |
| AVSS_30 | AJ10 | VSS_109 | V8 |
| AVSS_31 | AJ11 | VSS_110 | V21 |
| AVSS_32 | AJ12 | EMMCIO_1V8 | V22 |
| AVSS_33 | AJ14 | GMAC1_TXD2/SDIO_D0_M1/I2S3_MCLK/FSPI_D0_M2/I2C6_SDA_M4/PWM10_M0/SPI4_MISO_M1/GPIO3_A0 | V23 |
| SARADC_IN0_BOOT | AJ15 | I2S1_SDI1_M1/NPU_AVS/UART0_RTSN/PWM5_M1/SPI0_CLK_M0/PCIE30X4_CLKREQN_M0/SATA_CP_POD/GPIO0_C6 | V24 |
| VSS_151 | AJ17 | PMIC_SLEEP6/PDM0_SDI3_M1/GPIO0_D6 | V25 |
| BT1120_D13/PCIE20X1_2_CLKREQN_M1/HDMI_TX0_SCL_M0/I2C5_SDA_M1/SPI3_CLK_M1/GPIO4_B7 | AJ18 | I2S1_SDI0_M1/GPU_AVS/UART0_TX_M0/I2C4_SCL_M2/DP1_HPDIN_M1/PWM4_M0/PCIE30X1_0_PERSTN_M0/GPIO0_C5 | V26 |
| CIF_D6/BT1120_D6/I2S1_SDI1_M0/I2C5_SCL_M2/UART3_RX_M2/SPI2_CLK_M1/GPIO4_A6 | AJ19 | CLK32K_IN/CLK32K_OUT0/GPIO0_B2 | V27 |
| CIF_D2/BT1120_D2/I2S1_LRCK_M0/PCIE30X1_1_PERSTN_M1/SPI0_CLK_M1/GPIO4_A2 | AJ20 | DDR_CH0_DQ7_A | W1 |
| CIF_D1/BT1120_D1/I2S1_SCLK_M0/PCIE30X1_1_WAKEN_M1/UART9_CTSN_M1/SPI0_MOSI_M1/GPIO4_A1 | AJ21 | DDR_CH0_DQ6_A | W2 |
| GMAC0_RXD3/SDIO_D1_M0/UART6_TX_M0/GPIO2_A7 | AJ22 | VSS_111 | W3 |
| GMAC0_RXD1/I2C6_SDA_M2/UART9_TX_M0/SPI1_MOSI_M0/GPIO2_C2 | AJ23 | VSS_112 | W5 |
| CIF_D11/PCIE20X1_2_CLKREQN_M0/HDMI_TX0_SCL_M2/I2C5_SCL_M0/SPI3_MOSI_M3/GPIO3_C7 | AJ24 | DDR_CH0_ZQ_A | W8 |
| GMAC1_PPSCLK/UART7_RX_M1/SPI1_CLK_M1/GPIO3_C1 | AJ25 | VSS_113 | W21 |
| GMAC1_PTP_REF_CLK/HDMI_TX1_HPD_M1/I2C3_SCL_M1/SPI1_MOSI_M1/GPIO3_B7 | AJ26 | I2S1_SDO3_M1/CPU_BIG1_AVS/I2C1_SDA_M2/HDMI_TX0_SCL_M1/SPI3_CS1_M2/SATA_MP_SWITCH/GPIO0_D5 | W26 |
| GMAC1_RXD2/SDIO_D2_M1/I2S3_LRCK/AUDDSM_LP/FSPI_D2_M2/UART8_TX_M1/SPI4_CLK_M1/GPIO3_A2 | AJ27 | PMIC_SLEEP2/GPIO0_A3 | W27 |
| GMAC1_TXD3/SDIO_D1_M1/I2S3_SCLK/AUDDSM_LN/FSPI_D1_M2/I2C6_SCL_M4/PWM11_IR_M0/SPI4_MOSI_M1/GPIO3_A1 | AJ28 | NPOR | W28 |
| HDMI_TX1_D3N/EDP_TX1_D3N | AK1 | DDR_CH0_DQ14_A | Y1 |
| HDMI_TX1_D3P/EDP_TX1_D3P | AK2 | DDR_CH0_DQ15_A | Y2 |
| HDMI_TX1_D0P/EDP_TX1_D0P | AK3 | VSS_114 | Y3 |
| HDMI_TX1_D1P/EDP_TX1_D1P | AK4 | DDR_CH0_A2_A | Y4 |
| HDMI_TX1_D2P/EDP_TX1_D2P | AK5 | DDR_CH0_A0_A | Y5 |
| USB20_HOST1_DM | AK6 | VSS_115 | Y6 |
| USB20_OTG1_DM | AK7 | VSS_116 | Y7 |
| TYPEC0_USB20_OTG_DM | AK8 | VCCIO2_1V8 | Y8 |
| TYPEC0_SSRX1N/DP0_TX0N | AK9 | VCCIO5 | Y21 |
| TYPEC0_SSTX1P/DP0_TX1P | AK10 | CIF_D8/FSPI_CS0N_M2/PCIE30X4_CLKREQN_M2/HDMI_TX1_CEC_M2/UART5_TX_M1/SPI3_CS0_M3/GPIO3_C4 | Y22 |
| TYPEC0_SBU1/DP0_AUXP | AK11 | GMAC1_MCLKINOUT/I2S2_LRCK_M1/UART3_RX_M1/PWM13_M0/GPIO3_B6 | Y23 |
| TYPEC0_SSRX2N/DP0_TX2N | AK12 | GMAC1_TXD0/I2S2_SDO_M1/UART2_RTSN/GPIO3_B3 | Y24 |
| TYPEC0_SSTX2P/DP0_TX3P | AK13 | ETH1_REFCLKO_25M/I2C4_SCL_M0/GPIO3_A6 | Y25 |
| CIF_D5/BT1120_D5/I2S1_SDI0_M0/PCIE30X1_0_PERSTN_M1/I2C3_SDA_M2/UART3_TX_M2/SPI2_MOSI_M1/GPIO4_A5 | AK14 | PMIC_SLEEP_4/GPIO0_C2 | Y26 |
| CIF_D4/BT1120_D4/PCIE30X1_0_WAKEN_M1/I2C3_SCL_M2/UART0_RX_M2/SPI2_MISO_M1/GPIO4_A4 | AK15 | I2S1_SDO0_M1/CPU_BIG0_AVS/I2C0_SCL_M2/UART0_CTSN/UART1_TX_M2/SPI0_CS0_M0/HDMI_TX0_CEC_M1/GPIO0_D1 | Y27 |
| CIF_D3/BT1120_D3/PCIE30X1_0_CLKREQN_M1/UART0_TX_M2/GPIO4_A3 | AK16 | DDR_CH0_VDDQ_0 | 1E1 |
| CIF_D7/BT1120_D7/I2S1_SDI2_M0/I2C5_SDA_M2/SPI2_CS0_M1/GPIO4_A7 | AK17 | DDR_CH01_PLL_AVDD1V8 | 1E2 |
| GMAC0_RXDV_CRS/PWM2_M2/GPIO4_C2 | AK18 | VSS_175 | 1E3 |
| GMAC0_MCLKINOUT/I2S2_SDO_M0/I2C7_SCL_M1/PWM4_M1/GPIO4_C3 | AK19 | DDR_CH1_VDD_5 | 1E4 |
| GMAC0_TXD1/I2S2_SCLK_M0/I2C5_SDA_M4/UART1_TX_M0/GPIO2_B7 | AK20 | VDD_LOGIC_0 | 1E5 |
| PCIE30X4_BUTTON_RSTN/DP1_HPDIN_M0/MCU_JTAG_TMS_M1/UART9_TX_M2/PWM11_IR_M3/SPI0_CS1_M3/GPIO3_D5 | AK21 | VSS_176 | 1E6 |
| CIF_D13/PCIE20X1_2_PERSTN_M0/UART4_TX_M1/PWM9_M2/SPI0_MISO_M3/GPIO3_D1 | AK22 | VDD_CPU_BIG_3 | 1E7 |
| CIF_D9/FSPI_CS1N_M2/PCIE30X4_WAKEN_M2/HDMI_TX1_SDA_M1/UART5_RX_M1/SPI3_CS1_M3/GPIO3_C5 | AK23 | VDD_CPU_BIG_4 | 1E8 |
| CIF_D10/PCIE30X4_PERSTN_M2/HDMI_TX1_SCL_M1/SPI3_MISO_M3/GPIO3_C6 | AK24 | VDD_CPU_BIG_5 | 1E9 |
| GMAC1_PPSTRIG/I2C3_SDA_M1/UART7_TX_M1/SPI1_MISO_M1/GPIO3_C0 | AK25 | VDD_CPU_BIG_6 | 1E10 |
| GMAC1_RXD1/PWM9_M0/GPIO3_B0 | AK26 | PLL_AVDD1V8 | 1E11 |
| GMAC1_RXCLK/SDIO_CLK_M1/FSPI_CLK_M2/I2C4_SDA_M0/UART8_CTSN_M1/GPIO3_A5 | AK27 | VSS_153 | 1A1 |
| GMAC1_TXCLK/SDIO_CMD_M1/I2S3_SDI/AUDDSM_RP/UART8_RTSN_M1/SPI4_CS1_M1/GPIO3_A4 | AK28 | VSS_154 | 1A2 |
| AVSS_34 | AL1 | VSS_155 | 1A3 |
| HDMI_TX1_D0N/EDP_TX1_D0N | AL2 | VSS_156 | 1A4 |
| HDMI_TX1_D1N/EDP_TX1_D1N | AL3 | VSS_157 | 1A5 |
| HDMI_TX1_D2N/EDP_TX1_D2N | AL4 | VSS_158 | 1A6 |
| AVSS_35 | AL5 | VSS_159 | 1A7 |
| USB20_HOST1_DP | AL6 | VSS_160 | 1A8 |
| USB20_OTG1_DP | AL7 | VSS_161 | 1A9 |
| TYPEC0_USB20_OTG_DP | AL8 | VSS_162 | 1A10 |
| TYPEC0_SSRX1P/DP0_TX0P | AL9 | VSS_163 | 1A11 |
| TYPEC0_SSTX1N/DP0_TX1N | AL10 | VSS_164 | 1B1 |
| TYPEC0_SBU2/DP0_AUXN | AL11 | DDR_CH1_VDDQ_0 | 1B2 |
| TYPEC0_SSRX2P/DP0_TX2P | AL12 | DDR_CH1_VDDQ_1 | 1B3 |
| TYPEC0_SSTX2N/DP0_TX3N | AL13 | DDR_CH1_VDDQ_2 | 1B4 |
| CIF_D0/BT1120_D0/I2S1_MCLK_M0/PCIE30X1_1_CLKREQN_M1/UART9_RTSN_M1/SPI0_MISO_M1/GPIO4_A0 | AL14 | DDR_CH1_VDDQ_3 | 1B5 |
| GMAC0_TXD0/I2S2_MCLK_M0/I2C5_SCL_M4/UART1_RX_M0/GPIO2_B6 | AL15 | DDR_CH1_VDDQ_4 | 1B6 |
| GMAC0_MDIO/UART9_CTSN_M0/PWM6_M2/GPIO4_C5 | AL16 | DDR_CH01_PLL_AVSS_2 | 1B7 |
| GMAC0_MDC/I2C7_SDA_M1/UART9_RTSN_M0/PWM5_M2/GPIO4_C4 | AL18 | VSS_165 | 1B8 |
| HDMI_TX0_HPD_M1/MCU_JTAG_TCK_M1/UART9_RX_M2/SPI0_CS0_M3/GPIO3_D4 | AL20 | VCCIO4 | 1B9 |
| GMAC1_MDIO/I2C8_SDA_M4/UART7_CTSN_M1/PWM15_IR_M0/SPI1_CS1_M1/GPIO3_C3 | AL21 | VCCIO4_1V8 | 1B10 |
| GMAC1_TXEN/I2S2_SCLK_M1/UART3_TX_M1/PWM12_M0/GPIO3_B5 | AL23 | VCCIO1_1V8 | 1B11 |
| GMAC1_RXDV_CRS/UART2_TX_M2/PWM2_M1/GPIO3_B1 | AL25 | VSS_166 | 1C1 |
| GMAC1_RXD0/PWM8_M0/GPIO3_A7 | AL26 | DDR_CH01_PLL_DVDD | 1C2 |
| GMAC1_TXER/I2S2_SDI_M1/UART2_RX_M2/PWM3_IR_M1/GPIO3_B2 | AL27 | DDR_CH1_VDD_0 | 1C3 |
| VSS_152 | AL28 | DDR_CH1_VDD_1 | 1C4 |
| DDR_CH0_DM0_B | B1 | DDR_CH1_VDD_2 | 1C5 |
| DDR_CH1_DQ11_C | B2 | DDR_CH1_VDD_3 | 1C6 |
| DDR_CH1_DQ9_C | B3 | DDR_CH1_VDDQ_CK | 1C7 |
| DDR_CH1_DQ15_C | B4 | VSS_167 | 1C8 |
| DDR_CH1_DQ13_C | B5 | VSS_168 | 1C9 |
| DDR_CH1_DQ7_C | B6 | VSS_169 | 1C10 |
| DDR_CH1_DQ6_C | B7 | VSS_170 | 1C11 |
| DDR_CH1_DQ4_C | B8 | DDR_CH0_VDDQ_CK | 1D1 |
| DDR_CH1_DQ3_C | B9 | DDR_CH01_PLL_AVSS_1 | 1D2 |
| DDR_CH1_CK_C | B10 | VSS_171 | 1D3 |
| VSS_4 | B11 | DDR_CH1_VDD_4 | 1D4 |
| DDR_CH1_CK_D | B12 | VSS_172 | 1D5 |
| DDR_CH1_A3_D | B13 | VSS_173 | 1D6 |
| DDR_CH1_A4_D | B14 | VSS_174 | 1D7 |
| DDR_CH1_DQ3_D | B15 | VDD_CPU_BIG_0 | 1D8 |
| DDR_CH1_DQ1_D | B16 | VDD_CPU_BIG_1 | 1D9 |
| DDR_CH1_DQ7_D | B17 | VDD_CPU_BIG_2 | 1D10 |
| DDR_CH1_DQ13_D | B18 | PCIE20_SATA30_USB30_2_AVDD_1V8 | 1D11 |
| DDR_CH1_DQ15_D | B19 | DDR_CH0_VDDQ_1 | 1F1 |
| DDR_CH1_DQ9_D | B20 | DDR_CH0_VDD_0 | 1F2 |
| DDR_CH1_DQ11_D | B21 | DDR_CH0_VDD_1 | 1F3 |
| VSS_5 | B22 | VSS_177 | 1F4 |
| HDMI_TX1_SCL_M2/SPI2_MISO_M0/GPIO1_A4 | B23 | VDD_LOGIC_1 | 1F5 |
| PDM1_CLK0_M1/PCIE30X1_0_PERSTN_M2/UART7_RX_M2/SPI0_CS0_M2/GPIO1_B4 | B24 | VSS_178 | 1F6 |
| SPDIF1_TX_M0/SATA2_ACT_LED_M1/I2C5_SDA_M3/UART1_RX_M1/PWM13_M2/GPIO1_B7 | B25 | VDD_CPU_BIG_7 | 1F7 |
| HDMI_TX1_HPD_M0/SPI2_CLK_M0/GPIO1_A6 | B26 | VDD_CPU_BIG_8 | 1F8 |
| PDM1_SDI3_M1/PCIE30X4_PERSTN_M3/UART4_RX_M2/SPI0_MOSI_M2/GPIO1_B2 | B27 | VDD_CPU_BIG_9 | 1F9 |
| PDM1_SDI2_M1/PCIE30X4_WAKEN_M3/SPI0_MISO_M2/GPIO1_B1 | B28 | VDD_CPU_BIG_10 | 1F10 |
| DDR_CH0_DQ5_B | C1 | PLL_AVSS | 1F11 |
| DDR_CH0_DQ6_B | C2 | DDR_CH0_VDDQ_2 | 1G1 |
| VSS_6 | C3 | DDR_CH0_VDD_2 | 1G2 |
| VSS_7 | C4 | DDR_CH0_VDD_3 | 1G3 |
| VSS_8 | C5 | VSS_179 | 1G4 |
| VSS_9 | C6 | VDD_LOGIC_2 | 1G5 |
| VSS_10 | C7 | VSS_180 | 1G6 |
| VSS_11 | C8 | VSS_181 | 1G7 |
| DDR_CH1_DQ1_C | C9 | VSS_182 | 1G8 |
| DDR_CH1_CKB_C | C10 | VSS_183 | 1G9 |
| VSS_12 | C11 | VSS_184 | 1G10 |
| DDR_CH1_CKB_D | C12 | PLL_DVDD0V75 | 1G11 |
| DDR_CH1_A5_D | C13 | DDR_CH0_VDDQ_3 | 1H1 |
| VSS_13 | C14 | DDR_CH0_VDD_4 | 1H2 |
| VSS_14 | C15 | VSS_185 | 1H3 |
| VSS_15 | C17 | VSS_186 | 1H4 |
| VSS_16 | C18 | VDD_LOGIC_3 | 1H5 |
| VSS_17 | C20 | VSS_187 | 1H6 |
| DDR_CH1_DM1_D | C21 | VSS_188 | 1H7 |
| PCIE30X1_0_CLKREQN_M2/UART7_TX_M2/SPI0_CS1_M2/GPIO1_B5 | C22 | VDD_CPU_LIT_0 | 1H8 |
| PDM1_SDI1_M1/PCIE30X4_CLKREQN_M3/SPI2_CS1_M0/GPIO1_B0 | C23 | VDD_CPU_LIT_1 | 1H9 |
| PCIE30X1_1_CLKREQN_M2/DP0_HPDIN_M2/I2C2_SDA_M4/UART6_RX_M1/SPI4_MISO_M2/GPIO1_A0 | C24 | VSS_189 | 1H10 |
| HDMI_TX0_HPD_M0/SPI2_MOSI_M0/GPIO1_A5 | C25 | VSS_190 | 1H11 |
| HDMI_TX1_SDA_M2/I2C4_SCL_M3/UART6_CTSN_M1/PWM1_M2/SPI4_CS0_M2/GPIO1_A3 | C26 | DDR_CH0_VDDQ_4 | 1J1 |
| I2S0_SDO0/I2C4_SCL_M4/UART4_CTSN/GPIO1_C7 | C27 | DDR_CH0_VDD_5 | 1J2 |
| PDM0_CLK0_M0/I2C4_SDA_M4/PWM15_IR_M2/GPIO1_C6 | C28 | VSS_191 | 1J3 |
| DDR_CH0_DQ11_B | D1 | VDD_LOGIC_4 | 1J4 |
| DDR_CH0_DQ4_B | D2 | VDD_LOGIC_5 | 1J5 |
| VSS_18 | D3 | VSS_192 | 1J6 |
| DDR_CH1_DM1_C | D5 | VDD_CPU_LIT_2 | 1J7 |
| DDR_CH1_DQS1N_C | D6 | VDD_CPU_LIT_3 | 1J8 |
| DDR_CH1_DQS0N_C | D8 | VDD_CPU_LIT_4 | 1J9 |
| VSS_19 | D9 | VDD_CPU_LIT_5 | 1J10 |
| DDR_CH1_LP4/4X_CS1_C | D11 | VSS_193 | 1J11 |
| VSS_20 | D12 | VSS_194 | 1K1 |
| DDR_CH1_LP4/4X_CKE0_C | D14 | VSS_195 | 1K2 |
| VSS_21 | D15 | VSS_196 | 1K3 |
| DDR_CH1_A0_D | D17 | VDD_LOGIC_6 | 1K4 |
| VSS_22 | D18 | VDD_LOGIC_7 | 1K5 |
| DDR_CH1_DQS0N_D | D20 | VDD_LOGIC_8 | 1K6 |
| DDR_CH1_DQS1N_D | D21 | VSS_197 | 1K7 |
| RFU0 | D22 | VSS_198 | 1K8 |
| PCIE30X1_1_WAKEN_M2/DP1_HPDIN_M2/SATA1_ACT_LED_M1/I2C2_SCL_M4/UART6_TX_M1/SPI4_MOSI_M2/GPIO1_A1 | D23 | VSS_199 | 1K9 |
| I2S0_LRCK/UART4_RTSN/GPIO1_C5 | D24 | VSS_200 | 1K10 |
| I2C3_SDA_M0/UART3_RX_M0/SPI4_MISO_M0/GPIO1_C0 | D25 | VSS_201 | 1K11 |
| I2S0_SCLK/I2C6_SCL_M1/UART3_CTSN/PWM7_IR_M2/SPI4_CS0_M0/GPIO1_C3 | D26 | VCCIO2 | 1L1 |
| VSS_23 | D27 | VSS_202 | 1L2 |
| DDR_CH0_DQ9_B | E1 | VSS_203 | 1L3 |
| DDR_CH0_DQ10_B | E2 | VSS_204 | 1L4 |
| VSS_24 | E3 | VSS_205 | 1L5 |
| DDR_CH0_DM1_B | E4 | VDD_LOGIC_9 | 1L6 |
| DDR_CH1_DQS1P_C | E6 | VSS_206 | 1L7 |
| VSS_25 | E7 | VSS_207 | 1L8 |
| DDR_CH1_DQS0P_C | E8 | VDD_NPU_0 | 1L9 |
| DDR_CH1_A3_C | E9 | VDD_NPU_1 | 1L10 |
| VSS_26 | E10 | VSS_208 | 1L11 |
| DDR_CH1_LP4/4X_CS0_C | E11 | OTP_VDDOTP_0V75 | 1M1 |
| DDR_CH1_A1_C | E12 | VSS_209 | 1M2 |
| VSS_27 | E13 | VDD_GPU_0 | 1M3 |
| DDR_CH1_LP4/4X_CKE1_C | E14 | VDD_GPU_1 | 1M4 |
| DDR_CH1_LP4/4X_CKE0_D | E15 | VDD_GPU_2 | 1M5 |
| VSS_28 | E16 | VSS_210 | 1M6 |
| DDR_CH1_LP4/4X_CS1_D | E17 | VSS_211 | 1M7 |
| DDR_CH1_DQ5_D | E18 | VSS_212 | 1M8 |
| VSS_29 | E19 | VDD_NPU_2 | 1M9 |
| DDR_CH1_DQS0P_D | E20 | VDD_NPU_3 | 1M10 |
| DDR_CH1_DQS1P_D | E21 | VSS_213 | 1M11 |
| RFU2 | E22 | VSS_214 | 1N1 |
| I2S0_SDI0/GPIO1_D4 | E23 | VSS_215 | 1N2 |
| I2C3_SCL_M0/UART3_TX_M0/SPI4_MOSI_M0/GPIO1_C1 | E24 | VSS_216 | 1N3 |
| I2S0_MCLK/I2C6_SDA_M1/UART3_RTSN/PWM3_IR_M2/SPI4_CLK_M0/GPIO1_C2 | E25 | VDD_GPU_3 | 1N4 |
| VSS_30 | E26 | VDD_GPU_4 | 1N5 |
| PCIE30_PORT0_TX1N | E27 | VDD_GPU_5 | 1N6 |
| PCIE30_PORT0_TX1P | E28 | VSS_217 | 1N7 |
| DDR_CH0_DQ15_B | F1 | VSS_218 | 1N8 |
| DDR_CH0_DQ8_B | F2 | VDD_NPU_4 | 1N9 |
| VSS_31 | F3 | VDD_NPU_5 | 1N10 |
| VSS_32 | F4 | VSS_219 | 1N11 |
| DDR_CH0_DQS1P_B | F5 | HDMI_TX0_AVDD_0V75 | 1P1 |
| VSS_33 | F7 | AVSS_1 | 1P2 |
| VSS_34 | F8 | VSS_220 | 1P3 |
| DDR_CH1_A4_C | F9 | VDD_GPU_6 | 1P4 |
| VSS_35 | F11 | VDD_GPU_7 | 1P5 |
| DDR_CH1_A0_C | F12 | VDD_GPU_8 | 1P6 |
| VSS_36 | F14 | VSS_221 | 1P7 |
| DDR_CH1_LP4/4X_CKE1_D | F15 | VSS_222 | 1P8 |
| VSS_37 | F17 | VSS_223 | 1P9 |
| DDR_CH1_DQ4_D | F18 | VSS_224 | 1P10 |
| VSS_38 | F20 | VSS_225 | 1P11 |

## 3. . 電気仕様 {#3-electrical-specifications}

### 3.1 絶対評価 {#31-absolute-ratings}

絶対最大/最小評価を超過することは、チップを永久に損傷させることができます。 絶対最大条件への長期暴露は、信頼性を減らすことができます。 これらは、動作制限をお勧めしません。

| パラメータ | 関連パワーグループ | 分 | マックス | ユニット |
| --- | --- | --- | --- | --- |
| CPU用電源電圧 | VDD_CPU_BIG VDD_CPU_LIT | -0.3 | 1.1 | V |
| CPUメモリの電源電圧 | VDD_CPU_BIG VDD_CPU_LIT | -0.3 | 1.1 | V |
| GPU の電源電圧 | VDD_GPU | -0.3 | 1.1 | V |
| GPUメモリの電源電圧 | VDD_GPU | -0.3 | 1.1 | V |
| NPU の電源電圧 | VDD_NPU | -0.3 | 1.1 | V |
| NPUメモリの電源電圧 | VDD_NPU | -0.3 | 1.1 | V |
| コアロジック、VCODEC、VCODECメモリの電源電圧 | VDD_LOGIC | -0.3 | 0.95 | V |
| 0.75Vの供給の電圧 | PMU_0V75 PLL_DVDD0V75 USB20_DVDD_0V75 HDMI_TX0_VDD_0V75 HDMI_TX0_AVDD_0V75 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_VDD_0V75 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_AVDD_0V75 PCIE30_PORT0_AVDD0V75 OTP_VDDOTP_0V75 | -0.3 | 0.95 | V |
| 0.85Vの供給の電圧 | DDR_CH0_VDD DDR_CH1_VDD DDR_CH01_PLL_DVDD TYPEC0_DP0_VDD_0V85 TYPEC0_DP0_VDDA_0V85 PCIE20_SATA30_0_AVDD_0V85 PCIE20_SATA30_1_AVDD_0V85 PCIE20_SATA30_USB30_2_AVDD_0V85 | -0.3 | 1.00 | V |
| 1.8Vの供給の電圧 | DDR_CH01_PLL_AVDD1V8 PLL_AVDD1V8 USB20_AVDD_1V8 TYPEC0_DP0_VDDH_1V8 HDMI_TX0_VDD_CMN_1V8 HDMI_TX0_VDD_IO_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_VDD_CMN_1V8 HDMI/HDMI/HDMI/HDMI/ eDP_TX1_VDD_IO_1V8 PCIE20_SATA30_0_AVDD_1V8 PCIE20_SATA30_1_AVDD_1V8 PCIE20_SATA30_USB30_2_AVDD_1V8 PCIE30_PORT0_AVDD1V8 SARADC_AVDD_1V8 OSC_1V8 | -0.5 | 1.98 | V |
| 3.3Vの供給の電圧 | USB20_AVDD_3V3 | -0.5 | 3.63 | V |
| 1.8V GPIO供給電圧だけ | PMUIO1_1V8 EMMCIO_1V8 VCCIO1_1V8 VCCIO3_1V8 | -0.5 | 1.98 | V |
| 1.8V/3.3V GPIOの供給の電圧 | PMUIO2 VCCIO2 VCCIO4 VCCIO5 VCCIO6 | -0.5 | 3.63 | V |
| DDR IO (LPDDR4/4X 0.6V) のための供給電圧 | DDR_CH0_VDDQ DDR_CH0_VDDQ_CK DDR_CH1_VDDQ DDR_CH1_VDDQ_CK | -0.3 | 0.7 | V |
| DDR IO (LPDDR4/4X 1.1V) のための供給電圧 | DDR_CH01_VDDQ_CKE | -0.3 | 1.25 | V |
| 保管温度 | テスタグ | -40 | 125 | ℃ |
| 最高の接合温度 | ツイート | NA | 125 | ℃ |

### 3.2 推奨動作条件 {#32-recommended-operating-conditions}

| パラメータ | シンボル | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- |
| CPU BigCore 0/1 および記憶のための電圧 | VDD_CPU_BIG | 0.75 | 0.75 | 0.95 | V |
| CPU LitCore、DSUおよび記憶のための電圧 | VDD_CPU_LIT | 0.75 | 0.75 | 0.95 | V |
| GPUおよび記憶のための電圧 | VDD_GPU | 0.75 | 0.75 | 0.85 | V |
| NPUおよび記憶のための電圧 | VDD_NPU | 0.75 | 0.75 | 0.85 | V |
| 論理、VCODECおよびVCODECの記憶のための電圧 | VDD_LOGIC | 0.675 | 0.75 | 0.825 | V |
| PMUの電圧 | PMU_0V75 | 0.675 | 0.75 | 0.825 | V |
| デジタルGPIO力(1.8Vだけ) | PMUIO1_1V8, VCCIO1_1V8, VCCIO3_1V8 | 1.65 | 1.8 | 1.95 | V |
| デジタルGPIO力(3.3V/1.8V) | PMUIO2, VCCIO2, VCCIO4, VCCIO5, VCCIO6 | 2.7 1.65 | 3.3 1.8 | 3.6 1.95 | V |
| eMMC IO 力(1.8V) | EMMCIO_1V8 | 1.65 | 1.8 | 1.95 | V |
| DDR CH0の論理力(0.85V) | DDR_CH0_VDD, DDR_CH1_VDD, | 0.675 | 0.85 | 0.935 | V |
| DDR CH01_PLL の力(0.85V) | DDR_CH01_PLL_DVDD | 0.675 | 0.85 | 0.8925 | V |
| DDR CH01_PLL の力(1.8V) | DDR_CH01_PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| LPDDR4 IO VDDQ パワー | DDR_CH0_VDDQ, DDR_CH0_VDDQ_CK, DDR_CH1_VDDQ, DDR_CH1_VDDQ_CK | 0.57 | 0.6 | 0.63 | V |
| LPDDR4保持IO VDDQパワー | DDR_CH01_VDDQ_CKE | 1.045 | 1.1 | 1.155 | V |
| PLLのアナログ力(0.75V) | PLL_DVDD0V75 | 0.675 | 0.75 | 0.8925 | V |
| PLLのアナログ力(1.8V) | PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| USB 2.0 アナログ出力(0.75V) | USB20_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| USB 2.0 アナログ出力(1.8V) | USB20_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| USB 2.0 アナログ出力(3.3V) | USB20_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |
| USB&DPアナログパワー(0.85V) | TYPEC0_DP0_VDD_0V85, TYPEC0_DP0_VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| USB&DPアナログパワー(1.8V) | TYPEC0_DP0_VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |
| コンボのPIPE PHYのアナログ力(0.85V) | PCIE20_SATA30_0_AVDD_0V85, PCIE20_SATA30_1_AVDD_0V85, PCIE20_SATA30_USB30_2_AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| コンボのPIPE PHYのアナログ力(1.8V) | PCIE20_SATA30_0_AVDD_1V8, PCIE20_SATA30_1_AVDD_1V8, PCIE20_SATA30_USB30_2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| PCIe30 アナログ出力(0.75V) | PCIE30_PORT0_AVDD0V75 | 0.7125 | 0.75 | 0.8925 | V |
| PCIe30 アナログ出力(1.8V) | PCIE30_PORT0_AVDD1V8 | 1.71 | 1.8 | 1.89 | V |
| HDMI/eDP TX デジタル力(0.75V) | HDMI_TX0_VDD_0V75、HDMI/eDP_TX1_VDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP TXのアナログ力(0.75V) | HDMI_TX0_AVDD_0V75、HDMI/eDP_TX1_AVDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP TXのアナログ力(1.8V) | HDMI_TX0_VDD_CMN_1V8、HDMI/eDP_TX1_VDD_CMN_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI/eDP TXのアナログ力(1.8V) | HDMI_TX0_VDD_IO_1V8、HDMI/eDP_TX1_VDD_IO_1V8 | 1.62 | 1.8 | 1.98 | V |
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

VDDOとDVDDはIO製品に拘りません。 負のプルアップ電流 MIN/MAXポジションを保持します。 デュアル電圧 GPIO 値が 3.3V モードを最初にリストし、その後 1.8V.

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
| ACカップリングコンデンサ(SATA) | CAC_COUPLING | 6 | NA | 12 | nF |
| 出力上昇時間 20%から80% | トル | 25 | NA | NA | ps |
| 出力は20%から80%に落下時間 | TF | 25 | NA | NA | ps |
| 送信機の短絡の限界 | ITX_SHORT | NA | NA | 20 | mA |
| 出力差動のスカウ | TSKEW_DIFF | -15 | NA | 15 | ps |
| 受信機 |  |  |  |  |  |
| 入力電圧振動 | VRXDPP_C | 250 | NA | 1200 | mVpp |
| 入力差動インピーダンス | RRXD_C | 80 | 100 | 120 | ユム |
| 単一終了する入力抵抗の一致 | RRXD_C_MS | NA | NA | 5 | % |

### 3.7 サラデック {#37-saradc}

| パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| 解像度 |  |  | NA | 12 | NA | ビット |
| Anglog入力範囲 | AIN |  | AVSS18 | NA | AVDD18 | V |
| 差動非線形性 | DNL | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±1.0 | ±3.0 | LSB |
| Integral 非線形性 | INL | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±2.0 | ±6.0 | LSB |
| トップオフセット電圧エラー | EOT | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±10 | ±20 | LSB |
| 最下オフセット電圧誤差 | EOB | PD = 低F = 1MS / s FCLK = 20MHz FSOC = 1MHz の発火 = 10kHz ランプ波 | NA | ±10 | ±20 | LSB |

### 3.8 TSADCの {#38-tsadc}

| パラメータ | シンボル | 試験条件 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| 精度 -40°C〜125°C | TJACC | 臨時雇用者:-40 _ 125°C 供給:1.62V _ 1.98V | NA | ±3 | ±5 | ℃ |
| センシング温度範囲 | TRANGE |  | -40 | NA | 125 | ℃ |
| 解像度 | TLSB |  | NA | 1 | NA | ℃ |

## 4. . 熱管理 {#4-thermal-management}

信頼性と操作性のために、絶対最大ジャンクション温度は125°Cの下のままでなければなりません。 以下はシミュレーション参照です。物理テストは優先されます。 参照PCB:JEDEC 2S2P、114.3mm x 76.2mm x 1.6mm、包囲された25°C。

| パラメータ | シンボル | 典型的な | ユニット |
| --- | --- | --- | --- |
| 接合部から周囲熱抵抗 | 𝜽 𝑱𝑨 | 15.6 | (℃/𝑾) |
| ジャンクション・ツー・ボードの熱抵抗 | 𝜽 𝑱𝑩 | 4.6 | (℃/𝑾) |
| 接合部対ケース熱抵抗 | 𝜽 𝑱𝑪 | 0.03 | (℃/𝑾) |

## ソース資格 {#source-qualifications}

VOP テキストは、この variant が MIPI ディスプレイ インターフェイスをリストしないにもかかわらず、MIPI デュアルチャネル/DSC タイミング条件を保持します。これは、アクセス可能な MIPI ポートの証拠ではなく、ソースの一貫性です。 機能リストは、描画が0.310mmの指名を付与しながら、0.3mmボールサイズを述べています。 ソースは、FCCSP766L の機能とED-FCCSP 17x19 766L の注文に使用します。 絶対テーブルは、125°Cの最大接合温度をリストします。熱テキストは、125°Cの下のコメントを述べています。 レジスタマップのチャプターは提供されていません。

## 公式リファレンス {#official-references}

- [ArmSoM](https://docs.armsom.org/)
- [Rockchip](https://www.rock-chips.com/)

{% endraw %}
