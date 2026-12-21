---
title: 'RK3399 USB 開発者ガイド: コントローラー、PHYs、インターフェイス回路および DTS'
description: 'RK3399 USB 開発者ガイド: コントローラー、PHYs、インターフェイス回路および DTS — V2.0.0'
translation_key: 166-rockchip-rk3399-usb
slug: 166-rockchip-rk3399-usb
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- タイプC
- PHY
- DTS
excerpt: 'RK3399 USB 開発者ガイド: コントローラー、PHYs、インターフェイス回路および DTS — V2.0.0'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Rockchip RK3399 USB V2.0.0、中国語、英語の版からの完全な技術的な内容。 スコープ: RK3399、Linux 4.4+ これは、すべてのボード上のサポートの主張ではなく、ArmSoMプラットフォームリファレンスです。 基板、SDK/BSP、カーネルブランチ、USB/DPピン、VBUS 供給、Type-C コントローラーを確認します。 いいえArmSoMハードウェア検証が行われました。結果と出力はソース例です。 中国語は中国オリジナルの図を使用しています。英語、ロシア語、ドイツ語は英語のオリジナル図を使用します。

ソースの概要: このガイドでは、RK3399 USB DTS の設定を説明し、Linux カーネルのバージョン全体で使用しています。 RK3399 は USB 3.1 Gen1 および DisplayPort を支える 2 つのタイプ C インターフェイスと 2 つの USB 2.0 のホスト・インタフェースがあります。 各 Type-C インターフェイスに、USB2.0/1.1/1.0 の後ろ向きの互換性と、周辺およびホストを支える独自の USB 3.1 Gen1 OTG コントローラーがあります。 これらをタイプA USB 3.0/2.0 + DP、マイクロUSB 3.0/2.0および他の物理的なインターフェイスに単純化できます。 カーネルドライバは一般的なハードウェア設計をサポートしていますが、USB DTSは実際の回路に一致しなければなりません。

> サポートとデバッグのステータスは、現在のSDKではなく、ソースドキュメント期間を記述します。 パワーと配線は、コンポーネントの評価に準拠しなければなりません。 コマンドは、レビューと適応されたテストデバイスが必要です。ここで実行されたものはどれもありませんでした。 ソースには、RK3599、RK3588 Type-C0/1、R3399、USBDeviec、powr-roleのスペル/コピーの一貫性が含まれています。 それらは、ボードのサポートの証拠ではなく、追跡可能であり続けます。 RK3399 TRMと実際のSDKを確認してください。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux)

## 1. . RK3399 USBのコントローラーおよびPHYの紹介 {#1-rk3399-usb-controller-and-phy-introduction}

RK3599は5つの独立したUSBのコントローラーを、下記のもの支えます:2 USB 2.0 HOSTのコントローラー、2 USB 3.1 OTGのコントローラーおよび1 USB 2.0のHOST HSICのコントローラー。 表1-1 RK3399 USBのコントローラーのリスト

| チップ/コントローラー | USB 2.0 のポスト(EHCI&amp;OHCI) | USB 3.1 OTG (DWC3&amp;xHCI) | USB 2.0 ホスト HSIC(EHCI) |
| --- | --- | --- | --- |
| RK3399 | 2 | 2 | 1 |

RK3399は5 USB PHYsを、下記のもの支えます:2 USB 2.0のコンボPHYs、2 USB 3.1/DPのコンボPHYsおよび1 HSIC PHY。 表1-2 RK3399 USB PHYサポート リスト

| チップ/PHY | USB 2.0コンボPHY | USB3.1/DPのコンボPHY | 高精度液体 |
| --- | --- | --- | --- |
| RK3399 | 2 [2×ポート] | 2 | 1 |

注:

1. 表では、N は N 独立した USB のコントローラーおよび USB PHYs のためのサポートを示します;

2. 表では、 [2×ポート] は 2 つの PHY が 2 つの USB ポートをサポートしていることを示します。つまり、2 つの USB インターフェイスに対応するためです。

3. 表では「EHCI」 &amp; OHCI は、USB コントローラーが EHCI コントローラーと OHCI コントローラーを統合していることを示しています。 DWC3&amp;xHCI 「USB コントローラーが統合する」 DWC3 コントローラーおよび xHCI コントローラー;

4. USB 3.1 Gen1の物理的な層の移動率は5Gbpsであり、USB 2.0の物理的な層の移動率は480Mbpsです;

5. USB 3.1/DP のコンボ PHY は 4 つの x レーンを支えます。同時に USB 3.1 + DP 2 x lanes を支えます; RK3399 USB のコントローラーおよび PHY (HSIC を除いて)の内部関係の関係、また対応する共通の USB の物理的なインターフェイスは図 1 1-1 で示されます。

![オリジナルテクニカルフィギュア1、英語PDFページ6](/docs/rockchip-rk3399-usb/assets/en-p006-figure-01.webp)

※オリジナルテクニカルフィギュア1、英語PDF6*

図1-1 RK3399 USBコントローラーとPHY接続の回路図:

1. RK3399は2つのタイプCインターフェイス、2タイプA USB 2.0インターフェイスおよび1つのUSB 2.0 HSICインターフェイスを同時に支えることができます;

2. RK3399は1つのDPのコントローラーだけを支え、SDKのデフォルト設計はDPのコントローラーをタイプC0に接続します。 実際の製品アプリケーションでは、ソフトウェアでType-C1に切り替えることができますが、一つだけ選択できます。

3. USB 3.1 OTG コントローラーと DP コントローラーは、USB3.1/DP のコンボ PHY を共有します。これは、完全に機能的な Type-C インターフェイスを形成するか、または独立して使用することができる (例えば、一般的な Type-A USB 3.1 インターフェイス + DP インターフェイス [2 x lanes])。

4. USB 3.1/DPのコンボPHYはUSB 3.1 Gen1だけを支え、USB 2.0と後方に互換性がありません。 そのため、チップ設計のUSB 2.0 PHYと組み合わせて、完全なUSBをサポート

3.1 プロトコル関数。 チップの内部ハードウェアモジュールに、PHYの2つの部分は独立しており、電源も独立しています。 それらの中、USB 3.1/DPコンボPHY0はUSB2のコンボPHY0のport0と結合するために固定され、USB 3.1/DPコンボPHY1はUSB2コンボPHY1のport0と結合する固定です。 この組み合わせの関係は、Linux USB DTS に反映されます。

5. RK3399 USB がサポートするインタフェースの種類は、図1-1 で説明する Type- C/A USB インターフェイスタイプに制限されていないことに注意してくださいが、Type-C USB 2.0/3.1、Type-A USB 2.0/3.1、マイクロ USB 2.0/3.1 など、一般的な USB インターフェースをすべてサポートできます。 特定の情報については、RK3399 USB対応インターフェースタイプを参照してください。 異なるUSB回路設計とインタフェースタイプに適応するために、LinuxカーネルUSBドライバはソフトウェア対応であり、開発者は、製品USBハードウェア回路に従ってLinux USB DTSを正しく設定して、対応するUSBインターフェイス機能を有効にする必要があります。 詳細なUSB DTS設定方法は、RK3399 USB DTSの設定を参照してください。

## 2. . RK3399 USBはインターフェイス タイプを支えました {#2-rk3399-usb-supported-interface-types}

RK3399 USBは図2-1で示されているように共通のUSBインターフェイスのタイプを支えることができます。 製品設計中、USBハードウェア回路は、実際のアプリケーションシナリオ要件に応じて柔軟に設計することができます。

![オリジナルテクニカルフィギュア2、英語PDFページ7](/docs/rockchip-rk3399-usb/assets/en-p007-figure-01.webp)

※オリジナルテクニカルフィギュア2、英語PDFページ7*

図2-1 USBインターフェースタイプ RK3399対応

### 2.1 タイプCインターフェイスタイプ {#21-type-c-interface-types}

#### 2.1.1 タイプC USB 3.1及びDPのフル機能インターフェイス {#211-type-c-usb-31--dp-full-function-interface}

RK3588 Type-C0/1は、以下の図2-2で示すように、機能フル機能のType-Cインタフェース機能をサポートしています。Type-C PDのサポート(外部タイプCコントローラーチップが必要です) USB 3.1 Gen1 5Gbpsデータ転送サポート for DP Alternate Mode

![オリジナルテクニカルフィギュア3、英語PDFページ8](/docs/rockchip-rk3399-usb/assets/en-p008-figure-01.webp)

※オリジナルテクニカルフィギュア3、英語PDFページ8*

図2-2 Type-C USB 3.1/DP インターフェース Type-C インターフェイスの男性と女性用のピン定義は、図2〜3で示します。

![オリジナルテクニカルフィギュア4、英語PDFページ8](/docs/rockchip-rk3399-usb/assets/en-p008-figure-02.webp)

※オリジナルテクニカルフィギュア4、英語PDFページ8*

図2-3 Type-Cインタフェーステーブル2-1ピンの定義は、タイプCインターフェイスの記述

| ピン | 名前 | 説明 | ピン | 名前 | 説明 |
| --- | --- | --- | --- | --- | --- |
| A1 | GND | グラウンド | B12 | GND | グラウンド |
| A2 | ステンレス1 | 超高速差動信号 TX1+ | B11 | ステンレススケップ1 | 超高速差動信号 RX1+ |
| A3 | ステンレス1 | 超高速差動信号 TX1- | B10 | SSRXn1の特長 | 超高速差動信号 RX1- |
| A4 | VBUS | USBバスの電力 | B9 | VBUS | USBバスの電力 |
| A5 | CC1 | 構成チャネル | B8 | SBU2 | サイドバンド使用(SBU) |
| A6 | ドップ1 | USB 2.0の差動信号D1+ | B7 | ダン2 | USB 2.0の差動信号D2- |
| A7 | ダン1 | USB 2.0の差動信号D1- | B6 | ドップ2 | USB 2.0の差動信号D2+ |
| A8 | SBU1 | サイドバンド使用(SBU) | B5 | CC2 | 構成チャネル |
| A9 | VBUS | USBバスの電力 | B4 | VBUS | USBバスの電力 |
| A10 | ステンレススケルン2 | 超高速差動信号 RX2- | B3 | ステンレス2 | 超高速差動信号 TX2- |
| A11 | ステンレススケジューリング2 | 超高速差動信号 RX2+ | B2 | ステンレス2 | 超高速差動信号 TX2+ |
| A12 | GND | グラウンド | B1 | GND | グラウンド |

表2-2 RK3399タイプC0とタイプCインターフェイス間の関係の関係

| RK3399のタイプC0ピン | タイプCインターフェイス ピン | 関係の記述 |
| --- | --- | --- |
| TYPEC0_TX1P/TX1M | A2/A3 | USB 3.1 Tx1 または DP Tx lane0 に使用可能 |
| TYPEC0_RX1P/RX1M | B11/B10 | USB 3.1 Rx1 または DP Tx lane1 に使用可能 |
| TYPEC0_RX2P/RX2M | A11/A10 | USB 3.1 Rx2 または DP Tx lane2 に使用可能 |
| TYPEC0_TX2P/TX2M | B2/B3 | USB 3.1 Tx2 または DP Tx lane3 に使用可能 |
| TYPEC0_DP/DM | A6/A7, B6/B7 | A6とB6が並列するRK3399 TYPEC0_OTG_DP/DMに接続すると、A7とB7が並列化されます。 |
| TYPEC0_SBU1/SBU2 | A8/B8 | DPの交流モードだけに使用するRK3399 USBDP PHYの補助に接続される |
| TYPEC0_SBU1_DC/SBU2_DC | A8/B8 | DP AUX伝送時のプルアップを制御するために使用(注:GPIOに接続する必要性無し) |
| TYPEC0_CC1/CC2 | A5/B5 | 外部タイプCコントローラチップ(HUSB311/FUSB302)に接続し、R3399 SoCのCC1/CC2に接続する必要はありません |
| TYPEC0_U2VBUSDET | A4/A9/B4/B9 | Type-C インターフェイス VBUS は、RK3399 SoC の VBUSDET に接続する前に、3V への電圧変換回路を介して変換されます |

注:

1. RK3399チップのCC1/CC2は使用されていません。ハードウェア設計中にデフォルトでフローティングを残すことができます。

2. RK3399の破片の内部USBDP PHYはTYPEC0_SBU1_DC/SBU2_DCの引き込み制御を、RK3588と異なっている付加的なGPIOを必要としないで支えます;

3. RK3399 チップは内部で 1 つの DP コントローラーのみをサポートしているため、Type-C0 と Type-C1 は、RK3588 (RK3588 は 2 つの独立した DP コントローラーをサポートしています) と異なる DP 機能も同時にサポートできません。

4. RK3399のタイプCソフトウェア ドライバーはTYPEC0_U2VBUSDETのための一定した電源方式を支えません、従ってハードウェア回路の設計はタイプCインターフェイスVBUSに電圧変換回路を通ってTYPEC0_U2VBUSDETを接続しUSB装置モード熱プラグおよびBC 1.2充満検出機能を支えるために、RK3588と異なっています;

5. RK3399とRK3588サポートタイプC USB&amp;DPフル機能インターフェイスが両方ありますが、USBDP PHYレーンの多重交換関係は、表2-3で示されているように異なります。 表2-3 USBDP PHY車線はRK3399とRK3588間の多重関係を結合します

| USBDP PHYレーン | RK3399 USB のUSB | RK3399 DPの特長 | RK3588 USB のUSB | RK3588 DPの特長 |
| --- | --- | --- | --- | --- |
| レーン0 | USB3 Tx1の特長 | DP TX0の特長 | USB3 Rx1の特長 | DP TX0の特長 |
| レーン1 | USB3 Rx1の特長 | DP TX1の特長 | USB3 Tx1の特長 | DP TX1の特長 |
| レーン2 | USB3 Rx2の特長 | DP TX2の特長 | USB3 Rx2の特長 | DP TX2の特長 |
| レーン3 | USB3 Tx2の特長 | DP TX3の特長 | USB3 Tx2の特長 | DP TX3の特長 |

#### 2.1.2 Type-C to Type-A USB および DP インターフェイス {#212-type-c-to-type-a-usb--dp-interface}

RK3399 Type-C0 は、独立した Type-A USB 3.1 インターフェイスと DP インターフェイスに分割できます。例えば:

1. Type-A USB 3.1 (USBDP PHY0のlane0/1 を使用して) + DP 1.3 (USBDP PHY0の車線2/3を使用して)

2. Type-A USB 3.1 (USBDP PHY0のlane0/1 を使用して) + VGA への DP (USBDP PHY0 の車線2/3 を使用して)。 RK3588 Type-C0 は、独立した Type-A USB 2.0 インターフェイスと、DP (4 x lanes) インターフェースに分割することもできます。例えば: Type-A USB 2.0 (USBDP PHY を使用していません) + DP 4 x レーンを HDMI2.0 に (USBDP PHY の lane0/1/2/3 を使用して)。 注意:

1. Rockchip がリリースした SDK Linux-4.4/4.19 カーネル Type-C ドライバーは、デフォルトでは USB と DP の分割使用をサポートしていません。 ソフトウェア変更については、Type-C から Type-A USB &amp; DP DTS の構成を参照してください。

2. RK3399は1つのDPコントローラー、Type-C0およびType-C1だけを同時に支えないと考慮します。 そのため、ハードウェア設計では、USB&amp;DP機能とUSBのみ対応のType-C1を優先してソフトウェア開発の作業負荷を軽減することをお勧めします。

3. 理論的には、Type-A USB 3.1 が lane2/lane3 と DP が lane0/lane1 を使用する組み合わせをサポートする RK3399 もサポートできますが、開発作業負荷を増加させるカーネル DTS 設定自体を変更するソフトウェア開発者が必要です。 そのため、特別なハードウェア設計検討がない限り、上記2つの従来型の組み合わせを優先することをお勧めします。

#### 2.1.3 タイプC USB 2.0 インターフェイスだけ {#213-type-c-usb-20-only-interface}

RK3399は、Type-C USB 2.0 にのみインターフェイスを簡素化できます。 図2-4に示すように:Type-C PD(外部タイプCコントローラーチップが必要)をサポートUSB 2.0 480Mbpsデータ転送はDPの代替モードをサポートしていません。この設計アプローチは、主にハードウェア回路の設計を簡素化することを目的としていますが、最大のUSB転送速度を削減します。 同時に、このインターフェイス設計に対応するために、Linux USB DTS への重要な変更が必要です。 設定は、DTS のみの Type-C USB 2.0 を参照してください。

![オリジナルテクニカルフィギュア5、英語PDFページ12](/docs/rockchip-rk3399-usb/assets/en-p012-figure-01.webp)

※オリジナルテクニカルフィギュア5、英語PDF12*

図2-4 Type-C USB 2.0 インターフェイスのみ

### 2.2 Type-A インターフェイスタイプ {#22-type-a-interface-type}

#### 2.2.1 タイプ-A USB 3.1 インターフェイス {#221-type-a-usb-31-interface}

RK3399は、タイプC0からタイプA USB 3.1までの2種類のUSB 3.1インターフェイスをサポートできます。

![オリジナルテクニカルフィギュア6、英語PDFページ12](/docs/rockchip-rk3399-usb/assets/en-p012-figure-02.webp)

※オリジナルテクニカルフィギュア6、英語PDF12*

図2-5 Type-A USB 3.1 インターフェイス

#### 2.2.2 タイプ-A USB 2.0 インターフェイス {#222-type-a-usb-20-interface}

RK3399はタイプC0にタイプA USB 2.0のタイプC1へのタイプA USB 2.0のタイプC1にUSB 2.0 USB 2.0 HOST0 USB 2.0 HOST1を支えます

![オリジナルテクニカルフィギュア7、英語PDF13ページ](/docs/rockchip-rk3399-usb/assets/en-p013-figure-01.webp)

※オリジナルテクニカルフィギュア7、英語PDF13*

図2-6 Type-A USB 2.0 インターフェース

### 2.3 マイクロ インターフェイスのタイプ {#23-micro-interface-types}

#### 2.3.1 マイクロUSB 3.1インターフェイス {#231-micro-usb-31-interface}

RK3399 Type-C0/1は、マイクロUSB 3.1のインターフェース設計をサポートできます。 しかし、マイクロUSB 3.1インターフェースで占める基板面積が大きいことを考えると、現在では製品に使われない。 マイクロUSB 3.1とType-A USB 3.1のピンの違いは、主にID電圧レベルのハードウェア自動検出とOTG Device/HOSTモードの自動切り替えに使用されるOTG IDピンの追加です。 OTG ID ピンは RK3399 TYPEC0_ID ピン (Type_C1 は TYPEC1_ID に対応) に接続し、ID は内部でチップ内の 1.8V の高電圧レベルまで引き込まれるので、外部回路のプルアップは不要です。

![オリジナルテクニカルフィギュア8、英語PDF13ページ](/docs/rockchip-rk3399-usb/assets/en-p013-figure-02.webp)

※オリジナルテクニカルフィギュア8、英語PDF13*

図2-7 マイクロUSB 3.1インターフェイス

#### 2.3.2 マイクロUSB 2.0インターフェイス {#232-micro-usb-20-interface}

RK3399 Type-C0はマイクロUSB 2.0のインターフェイス設計を支えることができます。 ハードウェア回路設計を簡素化する上で主に設計アプローチを目的としていますが、最大USB転送速度を削減します。 マイクロUSB 2.0とType-A USB 2.0のピンの違いは、主にID電圧レベルのハードウェア自動検出とOTGデバイス/HOSTモード間の切り替えに使用されるOTG IDピンの追加です。 OTG ID ピンは、RK3399 TYPEC0_ID ピンに接続する必要があります。 チップ内の1.8Vの高電圧レベルまでは既にIDが引き出されますので、外部回路のプルアップは不要です。

![オリジナルテクニカルフィギュア9、英語PDFページ14](/docs/rockchip-rk3399-usb/assets/en-p014-figure-01.webp)

※オリジナルテクニカルフィギュア9、英語PDF14*

図2-8マイクロUSB 2.0インターフェイス

## 3. . RK3399のタイプC USBの使用法のノート {#3-rk3399-type-c-usb-usage-notes}

1. RK3399 タイプC USB 3.1 USB 2.0 港および USB 3.1 港の使用法のノートの特徴に分けること RK3399 USB 3.1コントローラーには、(1)デバイスとホスト機能が同時使用をサポートしていません。 (2)ホストモードでは、USB 2.0ホストポートとUSB 3.1ホストポートを独立して同時に使用できます。 (3)デバイスモードでは、USB 2.0デバイスとUSB 3.1デバイスは同時に動作しません。 USB 3.1 コントローラーの上記の設計特徴に基づいて、製品アプリケーションでは、USB 3.1 を分割した後、ホスト アプリケーション要件とデバイス アプリケーション要件がすべてあることが明らかである場合は、分割して使用するのが適しています。 それ以外の場合は、デバイス機能の制限を回避するためにUSB 2.0ポートとUSB 3.1ポートを分割しないようにすることをお勧めします。

2. RK3399 Type-C USB 3.1 &amp; DP は独立したインターフェイス使用上のノートに分裂します RK3399 タイプC は独立したタイプ A USB 3.1 インターフェイスおよび DP インターフェイスに、下記の主要な適用シナリオと分けることができます: USB 3.1 + DP 2 x lanes および USB 2.0 + DP 4 x lanes。 RockchipプラットフォームでリリースされたSDKソフトウェアソリューションは、USB &amp; DPの使用方法を完全にサポートしていません。 特定の使用音については、Type-C のセクションを Type-A USB&amp;DP DTS の構成を参照してください。

3. RK3399 TYPEC0_U2VBUSDETハードウェア設計ノートTYPEC0_U2VBUSDETはUSBデバイスシナリオのためにUSBデバイスの接続と接続を検知するために使用されます。 TYPEC0_USB20_VBUSDETの設計ノートは次のとおりです: (1) RK3399のSomasrom USBのファームウェアのダウンロード機能を支えるためには、システムが動力を与えられたとき、そして浮遊する残らないとき、TYPEC0_U2VBUSDETが外的に高いと引っ張られることを保障する必要があります; (2) RK3399 チップ入力エンド TYPEC0_U2VBUSDET の高電圧範囲は [1.4V ～ 3.3V]; (3) ソフトウェア (Linux-4.4/4.19/5.10) はまだ TYPEC0_U2VBUSDET が常に供給される Type-C インターフェイスソリューションをサポートしていません(固定プルアップ)。 そのため、ハードウェア設計では、電圧変換回路がTYPEC0_U2VBUSDETをType-CインタフェースのVBUSピンに接続するために使用されることが必要です。 TYPEC0_U2VBUSDETが常に動力を与えられたら、USBデバイスとBC 1.2充電検出のホットプラグ機能に異常を引き起こします。

4. RK3399はタイプCインターフェイス使用法のノートを両方RK3399タイプC0/1 USBのコントローラー サポートUSB 3.1 OTGの機能およびUSB 2.0/1.1/1.0と後方に互換性があります。 しかし、カーネルのUSBガジェットフレームワークの制限が制限されるため、デバイス機能として1つのUSBコントローラーのみがサポートされます。そのため、SDKはOTGモードをサポートするType-C0にデフォルトで設定されています。 実用的なアプリケーション: (1) ファームウェアのダウンロードは、Type-C0 インターフェイスの使用のみをサポートし、変更できません。 (2) ADB のデフォルトでは、Type-C0 を使用します。 Type-C1 で変更したい場合、Type-C1 の OTG モードをサポートするセクションメソッドを参照してください。 (3) 理論的には、デュアルタイプC USB OTG 機能がサポートされています。 しかし、Rockchipプラットフォームは、OTG0/1 間でデバイスモードを動的に切り替えるためのソフトウェアソリューションをサポートしていません。 そのため、製品内のデバイスモードとしてType-C0やType-C1の使用を固定することをお勧めします。 デュアルタイプC OTGスキームをサポートする必要がある場合は、開発者はこの機能を実行する必要があります。 一般的な考え方は: アプリケーションレイヤーは、カーネルの Type-C0/C1 USB モードをリアルタイムで取得し、USB モードに基づいてカーネルノードを動的に構成します。 /config/usb_gadget/g1/UDC (この機能は、USB Gadget ドライバーと対応する Type-C USB コントローラードライバーをバインドすることです)。

## 4. . RK3399 USB DTSの設定 {#4-rk3399-usb-dts-configuration}

RK3399 USB DTS 構成は破片レベルの USB のコントローラー/PHY DTSI 構成および板レベル DTS の設定を渡します。 チップレベルの構成は、USBコントローラーとPHYの共通リソースと属性を主に管理します。reg、クロック、リセット、 grf、中断、およびコントローラー固有の属性を含みます。 基板レベルの構成は、主にVBUS制御、Type-Cコントローラチップ(FUSB302など)、ハードウェア回路に関連する特殊な属性を構成します。

### 4.1 USBチップレベルDTSI構成 {#41-usb-chip-level-dtsi-configuration}

RK3399 DTSIファイル内のUSBコントローラーとPHYに関連するメインノードは、以下の表に示されています。USB DTSIノード構成は、USBコントローラとPHYの一般的なリソースと属性に関して、開発者はそれらを変更しないことをお勧めしています。 表4-1 RK3399 USBインターフェイスとUSB DTSのノード間の対応

| USBインターフェイス名(回路図) | USB のコントローラー DTS ノード | USB PHY DTS ノード |
| --- | --- | --- |
| TYPEC0 | usbdrd3_0 usbdrd_dwc3_0 | u2phy0_otg tcphy0_usb3 |
| TYPEC1 | usbdrd3_1 usbdrd_dwc3_1 | u2phy1_otg tcphy1_usb3 |
| USB20_HOST0 | usb_host0_ehci usb_host0_ohci | u2phy0_host |
| USB20_HOST1 | usb_host1_ehci usb_host1_ohci | u2phy1_host |

USB コントローラー DTSI ノードは、次のようにします。(Linux-4.19 カーネルを例として使用) arch/arm64/boot/dts/rockchip/rk3399.dtsi

```text
/* USB3.1 OTG0 DWC3 Controller, support USB3.1/2.0/1.1/1.0 */
usbdrd3_0: usb@fe800000 {
        compatible = "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_0: usb@fe800000 {
                compatible = "snps,dwc3";
                ......
                dr_mode = "otg"; /* Type-C0 defaults to OTG mode */
                phys = <&u2phy0_otg>, <&tcphy0_usb3>;  /* Configure USB2.0 and USB3.1 PHY
properties */
                phy-names = "usb2-phy", "usb3-phy";
                ......
        };
};

/* USB3.1 OTG1 DWC3 Controller, support USB3.1/2.0/1.1/1.0 */
usbdrd3_1: usb@fe900000 {
        compatible = "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_1: usb@fe900000 {
                compatible = "snps,dwc3";
                ......
                dr_mode = "host"; /* Type-C1 defaults to Host mode */
                phys = <&u2phy1_otg>, <&tcphy1_usb3>; /* Configure USB2.0 and USB3.1 PHY
properties */
                phy-names = "usb2-phy", "usb3-phy";
                ......
        };
};

/* USB2.0 HOST0 EHCI Controller, support USB2.0 only */
usb_host0_ehci: usb@fe380000 {
        compatible = "generic-ehci";
        ......
        phys = <&u2phy0_host>;
        ......
};

/* USB2.0 Host0 OHCI Controller, support USB1.1/1.0*/
usb_host0_ohci: usb@fe3a0000 {
        compatible = "generic-ohci";
        ......
        phys = <&u2phy0_host>;
        ......
};

/* USB2.0 HOST1 EHCI Controller, support USB2.0 only */
usb_host1_ehci: usb@fe3c0000 {
        compatible = "generic-ehci";
        ......
        phys = <&u2phy1_host>;
        ......
};

/* USB2.0 HOST1 OHCI Controller, support USB1.1/1.0 */
usb_host1_ohci: usb@fe3e0000 {
        compatible = "generic-ohci";
        ......
        phys = <&u2phy1_host>;
        ....
};
```

USB PHY DTSIノードは、次のようにします(Linux-4.19カーネルを例として使用) arch/arm64/boot/dts/rockchip/rk3399.dtsi

```text
/* USB2.0 Combo PHY0/1 */
grf: syscon@ff770000 {
        compatible = "rockchip,rk3399-grf", "syscon", "simple-mfd";
        ......
        u2phy0: usb2-phy@e450 {
                compatible = "rockchip,rk3399-usb2phy";
                ......
                u2phy0_host: host-port { /* For USB2.0 HOST0 */
                        #phy-cells = <0>;
                        ......
                };

                u2phy0_otg: otg-port { /* For Type-C0 OTG's USB2 port */
                        #phy-cells = <0>;
                        ......
                };
        };

        u2phy1: usb2-phy@e460 {
                compatible = "rockchip,rk3399-usb2phy";
                ......
                u2phy1_host: host-port { /* For USB2.0 HOST1 */
                        #phy-cells = <0>;
                        ......
                };

                u2phy1_otg: otg-port { /* For Type-C1 OTG's USB2 port */
                        #phy-cells = <0>;
                        ......
                };
        };
};

/* USB3.1/DP Combo PHY0 */
tcphy0: phy@ff7c0000 {
        compatible = "rockchip,rk3399-typec-phy";
        ......
        tcphy0_dp: dp-port { /* For Type-C0's Display function */
                #phy-cells = <0>;
        };

        tcphy0_usb3: usb3-port { /* For Type-C0's USB3.1 function */
                #phy-cells = <0>;
        };
};

/* USB3.1/DP Combo PHY1 */
tcphy1: phy@ff800000 {
        compatible = "rockchip,rk3399-typec-phy";
        ......
        tcphy1_dp: dp-port {  /* For Type-C1's Display function */
                #phy-cells = <0>;
        };

        tcphy1_usb3: usb3-port { /* For Type-C1's USB3.1 function */
                #phy-cells = <0>;
        };
};
```

注:

1. USB PHYとUSBコントローラーは、ワンツーワンの対応をしており、ペアで設定する必要があります。 USB PHYとチップのコントローラー間の内部接続関係については、RK3399 USBコントローラーとPHY導入を参照してください。 DTSI ノードでは、対応する USB PHY は USB コントローラーノードの「phys」プロパティと関連しています。

2. Linux-4.19 以降、USB DWC3 コントローラードライバーは大幅にアップグレードを経ています。そのため、DWC3 コントローラのチップレベルの構成は異なるカーネルバージョンと大きく異なります。主に、次のように反映されています。Linux-4.4 カーネル rk3399.dtsi では、 DWC3の「パワードメイン」属性と「レシート」属性は、Linux-4.19 以降では、DWC3 コントローラー usbdrd3_x の親ノードに設置され、これらの2つの属性は、DWC3 コントローラー usbdrd_dwc3_x (ほとんどの USB アプリケーション開発者にとっては、この変更は無視できます) の子ノードに移動されます。

3. RockchipプラットフォームのデフォルトでリリースされたSDKは、タイプC0をOTGモードとして使用し、デバイス/ホストモード間の動的切り替えをサポートし、Type-C1はホストモードに制限されます。 お客様が、Type-C1 USB Device ADB 機能をサポートするなど、タイプC1 を OTG モードとして使用する必要がある場合は、使用制限やソフトウェア変更方法の詳細な理解のために、 Type-C1 で OTG モードをサポートするための RK3399 Type-C USB 利用ノートとメソッドを参照してください。

### 4.2 Type-C USB 3.1/DP のフル機能 DTS 構成 {#42-type-c-usb-31dp-full-function-dts-configuration}

Type-C USB 3.1/DP のフル機能インターフェイスは方向検出、PD (力配達)、USB の役割の転換および DP の交流モードのような機能を達成するために外的な Type-C のコントローラーの破片との協同を要求します。 異なる Type-C コントローラーチップをサポートするために、Type-C コントローラチップの関連する DTS ノードが正しく設定されている必要があります。 SDK Linux-4.4/Linux-4.19 の初期では標準 TCPM ソフトウェアフレームワークと TCPCI プロトコルをサポートしていないため、FUSB302 のみ対応可能です。 カーネルバージョンの最新バージョンでは、標準のTCPMソフトウェアフレームワークとTCPCIプロトコルをサポートしており、TCPCI規格に基づくType-Cコントローラチップ(HUSB311など)に対応しています。 異なるカーネルバージョンでは、Type-C コントローラーチップの DTS 設定方法が異なります。 以下は、Rockchipプラットフォーム、FUSB302、HUSB311 に適応したメインタイプCコントローラチップのDTS設定方法で、異なるLinuxカーネルバージョンで行います。

#### 4.2.1 Linux-4.4 Type-C USB 3.1 & DP フル機能 DTS 設定 [FUSB302] {#421-linux-44-type-c-usb-31--dp-full-feature-dts-configuration-fusb302}

EVB の RK3399 の Type-C0 インターフェイスを例に捉えること: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
&i2c4 {
        fusb0: fusb30x@22 { /* Configure FUSB302 chip hardware information */
                compatible = "fairchild,fusb302";
                reg = <0x22>;
                pinctrl-names = "default";
                pinctrl-0 = <&fusb0_int>;
                int-n-gpios = <&gpio1 2 GPIO_ACTIVE_HIGH>;
                vbus-5v-gpios = <&gpio1 18 GPIO_ACTIVE_HIGH>;
                status = "okay";
        };
};

&tcphy0 { /* Enable Type-C0 USB3.1 PHY */
        extcon = <&fusb0>; /* Configure extcon property for receiving Type-C notifier from
FUSB302 driver */
        status = "okay";
};

&u2phy0 { /* Enable Type-C0 USB2.0 PHY */
        status = "okay";
        extcon = <&fusb0>; /* Configure extcon property for receiving Type-C DRD notifier
from FUSB302 driver */
        u2phy0_otg: otg-port {
                status = "okay";
        };
};

&usbdrd3_0 { /* Enable USB3 controller parent node */
        status = "okay";
        extcon = <&fusb0>; /* Configure extcon property for receiving Type-C DRD notifier
from FUSB302 driver */
};

&usbdrd_dwc3_0 { /* Enable USB3 controller child node */
        status = "okay";
};

&pinctrl {
    fusb30x { /* Configure interrupt and vbus gpio pinctrl for FUSB302 driver */
                fusb0_int: fusb0-int {
                        rockchip,pins = <1 2 RK_FUNC_GPIO &pcfg_pull_up>,
                                        <1 18 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};
```

#### 4.2.2 Linux-4.19 Type-C USB 3.1 & DP フル機能DTS構成[FUSB302] {#422-linux-419-type-c-usb-31--dp-full-function-dts-configurationfusb302}

Type-C [FUSB302] の Linux-4.19 DTS 構成は、基本的に Linux-4.4 と同じで、DWC3 コントローラーノードの "extcon" 属性参照の場所のみの違いが異なります。

```text
&usbdrd3_0 {
        status = "okay";
};

&usbdrd_dwc3_0 {
        status = "okay";
        extcon = <&fusb0>; /* In Linux-4.19, the extcon attribute is placed within the DWC3
sub-node */
};
```

#### 4.2.3 Linux-4.19 Type-C USB 3.1&DP 機能DTS構成[HUSB311] {#423-linux-419-type-c-usb-31dp-full-function-dts-configurationhusb311}

最新のLinux-4.19カーネルは、HUSB311とET7303、2 Type-Cコントローラチップの両方をサポートできます。 HUSB311とET7303の両方が4Eの同じI2Cデバイスアドレスを持っていることを考えると、DTS構成は基本的に同じです。ノード名と変更する必要がある「互換性のある」属性のみで。 そのため、説明の一例としてHUSB311を使用します。 ハードウェア設計の推奨事項: FUSB302 の RK3399 EVB IND は HUSB311 に直接交換することができます。 ソフトウェア変更ノート: HUSB311 と ET7303 チップは、カーネル Type-C ドライバー TCPM フレームワークに基づいており、開発から最新のコードと同期するために Linux-4.19 が必要です。 完全なカーネルコードを同期させることができない場合は、少なくとも次のディレクトリは同期する必要があります。

```text
kernel/include/linux/usb
kernel/drivers/usb/typec
kernel/drivers/usb/dwc3
```

さらに、以下のパッチは手動で更新する必要があります。

```text
0001-usb-typec-tcpm-add-vdm-retry-mechanism.patch
0002-arm64-dts-rockchip-rk3399-ind-support-type-c-port-co.patch
0003-arm64-rockchip_defconfig-enable-tcpm-and-husb311-and.patch
```

資料ダウンロードは、下記よりお願いいたします。 RK3399_Linux -4.19_TypeC- HUSB311-ET7303 -修正のための参考デザイン"。 リンクをダウンロード: https://redmine.rockchip.com.cn/documents/113 型C0の適応を取る HUSB311 に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の は の に の に の に の に の に の に の の に の は ? RK3399 IND EVB の例: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
/* Include header files */
#include "dt-bindings/usb/pd.h"

/* Optional configuration for hardware schemes where vbus is controlled by gpio */
vcc_otg_vbus: otg-vbus-regulator {
        compatible = "regulator-fixed";
        gpio = <&gpio1 RK_PC2 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&otg_vbus_drv>;
        regulator-name = "vcc_otg_vbus";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
};

&i2c4 {
        /* For et7303, modify to usbc0: et7303@4e */
        usbc0: husb311@4e {
                /* For et7303, compatible = "etek,et7303" */
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                /* Interrupt gpio configuration, please modify according to the schematic
design */
                interrupt-parent = <&gpio1>;
                interrupts = <2 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&husb311_int>;
                /*
                 * Vbus configuration
                 * If vbus is controlled by gpio, then vbus-supply = <&vcc_otg_vbus>
configuration is needed;
                 * If vbus is output by RK817/RK818/bq25700/other charge ic, then no vbus-
supply = <&vcc_otg_vbus> configuration is needed;
                 */
                vbus-supply = <&vcc_otg_vbus>;
                status = "okay";

                usb_con: connector {
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        /*
                         * source-pdos: PDO_FIXED(voltage(mV), current(mA),
PDO_FIXED_USB_COMM)
                         * When the motherboard acts as Source, the list of voltage/current
that the motherboard vbus can output, for RK platforms, use default values
                         */
                        source-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /*
                         * sink-pdos: <PDO_FIXED(voltage(mV), current(mA),
PDO_FIXED_USB_COMM)>
                         * When the motherboard acts as Sink, the list of voltage/current
that the motherboard can support.
                         * If there is a PD fast-charging requirement, sink-pdos
configuration depends on the maximum voltage/current of the charger ic input and the
motherboard's capacity
                         * If the voltage is too high, it may burn the motherboard, please
communicate with the hardware engineer for this detail.
                         * Below is the configuration for the maximum charging
voltage(20v)/current(3A) supported by the motherboard, please modify appropriately according
to the hardware design and actual requirements.
                         * For example, if the motherboard only supports a maximum charging
voltage(12v)/current(3A), 15v/3A and 20V/3A must be removed.
                         */
                        sink-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(9000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(12000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(15000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(20000, 3000, PDO_FIXED_USB_COMM)>;
                         /* If there is no PD fast-charging requirement, sink-pdos
configuration can be as follows. */
                        sink-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /* Charging power(op-sink-microwatt) = max_vol(mV) * max_cur(mA),
use default */
                        op-sink-microwatt = <10000000>;

                        /* RK3399 platform needs to configure dp altmodes, default
configuration is okay */
                        altmodes {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                altmode@0 {
                                        reg = <0>;
                                        svid = <0xff01>;
                                        vdo = <0xffffffff>;
                                };
                        };
                };
        };
};

&pinctrl {
        husb311 {
                husb311_int: husb311-int {
                        rockchip,pins = <1 RK_PA2 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };

        usb {
                otg_vbus_drv: otg-vbus-drv {
                        /* Optional, if there is no vcc_otg_vbus, this configuration is not
needed */
                        rockchip,pins = <1 RK_PC2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

&cdn_dp {
        status = "okay";
        extcon = <&husb0>;
        phys = <&tcphy0_dp>;
};

bq25700: bq25700@6b {
        compatible = "ti,bq25703";
        reg = <0x6b>;
        extcon = <&husb0>;
        ......
};

&tcphy0 {
        extcon = <&husb0>;
        status = "okay";
};
&u2phy0 {
        status = "okay";
        extcon = <&husb0>;
};

&usbdrd_dwc3_0 {
        status = "okay";
        extcon = <&husb0>;
};
```

RK817/RK818/bq25700および他のPMICs DTSの構成指示によって制御されるUSB VBUS

```text
/* rk818 */
rk818: pmic@1c {
        extcon = <&usbc0>;
};

/* rk817 */
rk817: pmic@20 {
        charger {
                extcon = <&usbc0>;
        };
};

/* bq25700 */
bq25700: bq25700@09 {
        extcon = <&usbc0>;
};
```

#### 4.2.4 Linux-5.10 Type-C USB 3.1 & DP フル機能DTS構成 [FUSB302] {#424-linux-510-type-c-usb-31--dp-full-function-dts-configuration-fusb302}

Linux-5.10 Type-C ドライバーは、Linux と大きく異なる標準の TCPM フレームワークを利用しています。

4.19 以前のカーネルバージョン。 Linux-5.10 Type-C ドライバーは、リモートエンドポイントと登録コールバック機構を採用し、以前の extcon メカニズムを置き換えます。 その結果、Linux-5.10 Type-C に関連する DTS 構成では、「extcon」プロパティは不要です。 また、Linux-5.10 RK3399のType-CインタフェースのDP機能がまだ完了していないことを指摘する必要があります。 そのため、Linux-5.10のtcphy0ノードとusb_conノードにdp_altmodeノードが追加されていない。 RK3399 IND EVB の Type-C0 インターフェイスを例に挙げる: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
/* Configure VBUS gpio regulator for Type-C USB Host mode VBUS 5V output control */
vbus_typec: vbus-typec-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpio1 18 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_typec0_en>;
        regulator-name = "vbus_typec";
        vin-supply = <&vcc5v0_sys>;
};

/* Configure FUSB302 chip hardware information */
&i2c4 {
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio1>;
                interrupts = <RK_PA2 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;
                        /* Used to associate USB controller for USB role switching
functionality */
                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector { /* Used to describe PD protocol related information */
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;
                        sink-pdos =
                                <PDO_FIXED(5000, 2500, PDO_FIXED_USB_COMM)>;
                        source-pdos =
                                <PDO_FIXED(5000, 1500, PDO_FIXED_USB_COMM)>;

                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;
                                /* Used to associate Type-C PHY for orientation switching
functionality */
                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&tcphy0_orientation_switch>;
                                        };
                                };
                                /* TODO Associate Type-C PHY for dp_altmode functionality */
                        };
                };
        };
};

/* Enable Type-C0 USB3.1 PHY */
&tcphy0 {
        status = "okay";
        orientation-switch; /* Used to enable Type-C PHY driver to register orientation
switch callback function */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                tcphy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>; /* Associate FUSB302 for
orientation switching functionality */
                };
        };
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        status = "okay";

        u2phy0_otg: otg-port {
                status = "okay";
        };
};

/* Enable USB3 controller parent node */
&usbdrd3_0 {
        status = "okay";
};

/* Enable USB3 controller child node */
&usbdrd_dwc3_0 {
        status = "okay";
        usb-role-switch; /* Used to enable DWC3 driver to register USB Role Switch callback
function */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>; /* Associate FUSB302 for USB
role switching functionality */
                };
        };
};
&pinctrl {
        usb-typec {
                usbc0_int: usbc0-int { /* Configure FUSB302 driver interrupt gpio pinctrl */
                        rockchip,pins = <1 RK_PA2 RK_FUNC_GPIO &pcfg_pull_up>;
                };

                vcc5v0_typec0_en: vcc5v0-typec0-en { /* Configure FUSB302 driver VBUS gpio
pinctrl */
                        rockchip,pins =
                                <1 RK_PC2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};
```

#### 4.2.5 Linux-5.10 Type-C USB 3.1 & DP フル機能DTS構成[HUSB311] {#425-linux-510-type-c-usb-31--dp-full-function-dts-configurationhusb311}

FUSB302チップをHUSB311チップに置き換え、Linux-5.10 Type-C USB 3.1 &amp; DPフル機能DTS構成[FUSB302]に基づいて簡単な修正を行います。 変更を参照してください。

```text
// Configure the external Type-C controller chip HUSB311
&i2c2 {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

### 4.3 Type-C から Type-A への USB 及び DP DTS の構成 {#43-usb--dp-dts-configuration-for-type-c-to-type-a}

Type-C のハードウェア設計ソリューションは Type-A USB &amp; DP に次の機能があります。Type-C は USB と DP の 2 つの独立したインタフェースに分割されます。USB 3.1 + DP 2 x レーンをサポートします。USB 2.0 + DP 4 x レーンをサポートします。これは、以下の2つの異なる実装スキームにさらに詳しくすることができます。

1. USB 3.1 &amp; DP DTS の構成はタイプC からタイプA にタイプします

2. Type-C から Type-A Note への USB 2.0 &amp; DP DTS の構成: Rockchipがリリースした RK3399 SDK Linux-4.4/4.19 カーネルは、USB と DP の使用を分割するデフォルト方法をサポートせず、特別なドライバドライバ/extcon/extcon-pd- virtual.c のマニュアル追加が必要です。 このドライバーの役割は、タイプCコントローラチップドライバを交換し、Type-C PHYドライバ、DPコントローラードライバ、USBコントローラードライバに通知を送信することです。 この機能要件がある場合は、RockchipのRedmineプラットフォームに要求事項を提出してください。

RockchipがリリースしたRK3399 SDK Linux-5.10カーネルはまだUSBとDPの使用の分割をサポートしていないため、特別なドライバを追加する方法を採用しなくなったことを計画しています。 機能開発中。 RK3399 TypeCのリファレンスデザインのためのダウンロードアドレスをUSB2.0 + DP 4xlanesハードウェアとソフトウェア:https://redmine.rockchip.com.cn/documents/113

#### 4.3.1 Type-C から Type-A への USB 3.1 及び DP DTS の構成 {#431-usb-31--dp-dts-configuration-for-type-c-to-type-a}

このソリューションは、Type-A USB 3.1 (Type-C PHY の lane0/1 を使用して) + DP 1.3 (Type-C PHY の lane2/3 を使用して) をサポートしています。 Type-C0 から Type-A USB 3.1 &amp; DP DTS への Linux-4.4/4.19 DTS リファレンス設定:

```text
/* Configure virtual pd driver to send notifications to Type-C PHY driver and DP driver */
vpd0:virtual-pd0{
        compatible = "linux,extcon-pd-virtual";
        pinctrl-names = "default";
        pinctrl-0 = <&vpd0_int>;
        dp-det-gpios = <&gpio4 25 GPIO_ACTIVE_LOW>; /* Configure DP hot-plug detection GPIO
*/
        hdmi-5v-gpios = <&gpio4 29 GPIO_ACTIVE_LOW>; /* Configure HDMI 5V control GPIO */

        /* 0: positive, 1: negative*/
        vpd,init-flip = <0>;
        /* 0: u2, 1: u3*/
        vpd,init-ss = <1>;
        /* 0: dfp, 1: ufp, 2: dp, 3: dp&ufp */
        vpd,init-mode = <3>;
        status = "okay";
};

&pinctrl {
        vpd {
                vpd0_int: vpd0-int { /* Configure GPIO pinctrl */
                        rockchip,pins =
                                <4 25 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

/* Enable DP controller */
&cdn_dp {
        status = "okay";
        extcon = <&vpd0>; /* Configure extcon property to receive notifications from virtual
PD driver */
        dp_vop_sel = <1>;
};

/* Enable Type-C0 PHY */
&tcphy0 {
        extcon = <&vpd0>; /* Configure extcon property to receive notifications from virtual
PD driver */
        status = "okay";
};

/* Enable USB2 PHY */
&u2phy0 {
        status = "okay";
        /* No need to configure extcon property here */

        u2phy0_otg: otg-port {
                status = "okay";
        };
};

/* Enable USB controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>;  /* extcon is optional, only used for Linux-4.4 and Micro
interface. If using Type-A interface, no need to configure, see Note1 */
        status = "okay";
};

/* Enable USB controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Configure as otg mode */
        phys = <&u2phy0_otg>, <&tcphy0_usb3>; /* Must configure U2 and U3 PHY */
        phy-names = "usb2-phy", "usb3-phy";
        extcon = <&u2phy0>;  /* extcon is only used for Linux-4.19 */
        status = "okay";
};
```

#### 4.3.2 Type-C to Type-A USB 2.0 および DP DTS の設定 {#432-type-c-to-type-a-usb-20--dp-dts-configuration}

このソリューションは、タイプ-A USB 2.0 (Type-C PHY を使用せずに) + DP 4 レーンを HDMI2.0 にサポートします(Type-C PHY の lane0/1/2/3 を使用して)。 Linux-4.4/4.19 Type-C0 から Type-A USB 2.0 &amp; DP DTS リファレンス構成:

```text
/* Configure a virtual pd driver to send notifications to the Type-C PHY driver and DP
driver */
vpd0:virtual-pd0{
        compatible = "linux,extcon-pd-virtual";
        pinctrl-names = "default";
        pinctrl-0 = <&vpd0_int>;
        dp-det-gpios = <&gpio4 25 GPIO_ACTIVE_LOW>; /* Configure DP hot-plug detection GPIO
*/
        hdmi-5v-gpios = <&gpio4 28 GPIO_ACTIVE_LOW>; /* Configure HDMI 5V control GPIO */

        /* 0: positive, 1: negative*/
        vpd,init-flip = <0>;
        /* 0: u2, 1: u3*/
        vpd,init-ss = <0>;
        /* 0: dfp, 1: ufp, 2: dp, 3: dp&ufp */
        vpd,init-mode = <2>;
        status = "okay";
};

&pinctrl {
        vpd {
                vpd0_int: vpd0-int { /* Configure GPIO pinctrl */
                        rockchip,pins =
                                <4 25 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

/* Enable DP controller */
&cdn_dp {
        status = "okay";
        extcon = <&vpd0>; /* Configure extcon property for receiving notifications from the
virtual PD driver */
        dp_vop_sel = <1>;
};

/* Enable Type-C0 PHY */
&tcphy0 {
        extcon = <&vpd0>; /* Configure extcon property for receiving notifications from the
virtual PD driver */
        status = "okay";
};

/* Enable USB2 PHY */
&u2phy0 {
        status = "okay";
        /* No need to configure extcon property here */

        u2phy0_otg: otg-port {
                status = "okay";
        };
};

/* Enable USB controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>;  /* extcon is optional, only used for Linux-4.4 and Micro
interface. If using Type-A interface, no configuration is needed, see Note1 */
        status = "okay";
};

/* Enable USB controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Configure as otg mode */
        maximum-speed = "high-speed"; /* Configure to support high-speed */
        phys = <&u2phy0_otg>, <&tcphy0_usb3>; /* Must configure U2 and U3 PHY */
        phy-names = "usb2-phy", "usb3-phy";
        extcon = <&u2phy0>;  /* extcon is only used for Linux-4.19 */
        status = "okay";
};
```

Note1: システム ブートの後に Type-A インターフェイスを使用する場合、アプリケーション レイヤーは、カーネルが提供する OTG モード スイッチ ノードを介して、Peripheral モードまたは Host モードで動作するように USB コントローラーを設定する必要があります。 設定方法については、RK3399 USB OTGモードスイッチコマンドを参照してください。

### 4.4 Type-C から Type-A への USB 専用 DTS 構成 {#44-usb-only-dts-configuration-for-type-c-to-type-a}

USB 専用 Type-C から Type-A までのハードウェア設計スキームには、次の特徴があります。USB3.1/2.0 の機能のみをサポートし、DP 機能をサポートしていません。OTG モードへの自動切り替えをサポートしていませんが、ソフトウェアの強制スイッチを OTG モードにサポートします。外部の Type-C コントローラーチップは必要ありません。具体的には、4 つの異なる実装スキームに詳しく説明できます。

1. USB 3.1 OTG DTS Type-C から Type-A への構成

2. USB 3.1 Type-C のホスト専用 DTS 構成を Type-A にホストオン

3. USB 2.0 OTG DTS Type-C から Type-A への構成

4. USB 2.0 ホスト専用 DTS 設定タイプ C から Type-A

#### 4.4.1 Type-C to Type-A USB 3.1 OTG DTS 設定 {#441-type-c-to-type-a-usb-31-otg-dts-configuration}

Type-C to Type-A USB 3.1 OTG ソリューションは、通常、Type-A USB 3.1 OTG 機能をサポートする RK3399 プラットフォームの Type-C0 USB に、通常は、DP 機能ではなく Type-A USB 3.1 OTG をサポートしている。 システム ブートの後、USB コントローラーは OTG モードか装置モードにデフォルトで、そして自動的に装置/ホスト モードの間で転換しません。 設計が起動後にホスト機能にデフォルトでUSBを要求する場合、アプリケーションレイヤーは、カーネルが提供するインターフェイスを介してホストモードで動作するようにUSBコントローラーを積極的に設定する必要があります。 ソフトウェアを介してOTGモードを切り替える方法は、RK3399 USB OTGモードの切り替えコマンドを参照してください。 ハードウェア設計の推奨事項: VBUSは、GPIO/PMICを介して常に電源または制御されるように設計することができ、セクションUSBホストVBUS制御方法を参照してください。そして、Type-Cの3つの電源が適切に有効にする必要があります。 Linux-4.4 ソフトウェア構成 DTS ノート: Type-C コントローラーチップ(例、FUSB302/HUSB311)ノードを構成しないようにしてください。Type-A USB 3.1 は外部チップを必要としません。Linux-4.4 カーネルでは、tcphy と u2phy ノード、または extcon プロパティで USB コントローラーの親ノード usbdrd3 を設定しないでください。 Linux-4.4 カーネルの USB コントローラーの "dr_mode" プロパティは、"otg" として設定する必要があります。

Linux-4.4 カーネル u2phy0_otg ノードでは、ホストモード出力 5V) として OTG で使用する "vbus-supply" プロパティー (オプション) を設定します。Linux-4.19 ソフトウェア構成 DTS ノート: Type-C コントローラーチップ (例:FUSB302/HUSB311) ノードは、Type-A USB 3.1 が外部チップを必要としません。Linux-4.19 カーネルでは、 tcphy および u2phy ノードの "extcon" プロパティーを構成しません。Linux-4.19 カーネル USB コントローラーのサブノード usbdrd_dwc3_0 では、OTG モードのソフトウェア切り替えをサポートする「extcon」プロパティーを追加します。Linux-4.19 カーネル内の USB コントローラーの "dr_mode" プロパティは "otg" として設定する必要があります。Linux-4.19 カーネル u2phy0_otg ノードでは、 「vbus-supply」プロパティ(オプションで、ホストモード出力5V)としてOTGに使用されます。 Linux-5.10ソフトウェア構成DTSノート:Type-Cコントローラチップ(例、FUSB302/HUSB311)ノードを構成しないでください。Type-A USB 3.1は外部チップを必要としません。 Linux-5.10カーネルでは、tcphyノードの「orientation-switch」と関連プロパティは構成しません。 Linux-5.10 カーネル USB コントローラーのサブノード usbdrd_dwc3_0 では、 "usb-role-switch" と関連プロパティを構成しませんが、「extcon」プロパティを追加します。Linux-5.10 カーネル内の USB コントローラーの "dr_mode" プロパティは "otg" として設定する必要があります。Linux-5.10 カーネル u2phy0_otg ノードで、"vbus-supply" を設定してください(オプション) ホストモード出力5V)としてOTGに使用されます。 Type-C0 USBをType-A USB 3.1 OTGモードに指定する(USB VBUSはGPIO3_PC6)

```text
/* Configure VBUS gpio regulator for OTG USB Host mode control of VBUS 5V output */
vcc_otg_vbus: otg-vbus-regulator {
                compatible = "regulator-fixed";
                gpio = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
                pinctrl-names = "default";
                pinctrl-0 = <&otg_vbus_drv>;
                regulator-name = "vcc_otg_vbus";
                regulator-min-microvolt = <5000000>;
                regulator-max-microvolt = <5000000>;
                enable-active-high;
};

&pinctrl {
        usb {
                otg_vbus_drv: otg-vbus-drv { /* Configure VBUS gpio pinctrl */
                        rockchip,pins = <3 RK_PC6 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Enable Type-C0 USB3.1 PHY */
&tcphy0 {
        /* Do not configure extcon property, and do not configure orientation-switch and its
related properties */
        status = "okay";
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        /* Do not configure extcon property */
        status = "okay";

        u2phy0_otg: otg-port {
                vbus-supply = <&vcc_otg_vbus>; /* Optional configuration, used for PHY
driver control of OTG VBUS output 5V */
                status = "okay";
        };
};

/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        /* Do not configure parent node's extcon property */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller subnode */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Used to support OTG device/host mode switching */
        extcon = <&u2phy0>; /* Optional configuration, only used for Linux-4.19/5.10 to
support software switching of OTG mode */
        status = "okay";
};
```

注: VBUS GPIO はオプションの設定です。 RK3399プラットフォームは、VBUSが常に動力を与えられたハードウェア設計をサポートすることができます(つまり、VBUSはシステムブートの後に高ままです)。 常に動力を与えられたスキームでは、u2phy0_otg ノードの "vbus-supply" プロパティは構成する必要はありませんが、「rockchip,vbus-always-on」プロパティが追加されなければならない。そうしないと、USB ADB が正しく接続されていない問題が発生する可能性があります。 Type-C0 USB を例にとると、DTS の設定は次のようにします(Type-C1 USB の場合、対応する u2phy1_otg ノードが変更される必要があります)。

```text
&u2phy0_otg {
        rockchip,vbus-always-on;
};
```

#### 4.4.2 Type-C to Type-A USB 3.1 ホストのみ DTS 設定 {#442-type-c-to-type-a-usb-31-host-only-dts-configuration}

Type-C to Type-A USB 3.1 ホスト ソリューションは、RK3399 プラットフォームの Type-C1 USB に広く適用されます。 例えば、RK3399 IND EVB プラットフォームの Type-C1 USB は Type-A USB 3.1 ホストインターフェースとしてデフォルトで設計されています。 ハードウェア設計の推奨事項:対応するUSB VBUS 5Vは、一定の電源かGPIOによって制御することができ、それはUSB 3.1スーパースピード機能をサポートするために、Type-C1の3つの電源が適切に有効である必要があることが必要です。 Linux-4.4/4.19 ソフトウェア構成 DTS ノート: Type-C コントローラーチップ (例えば、FUSB302/HUSB311) のノードを構成しないで下さい。Type-A USB 3.1 が外部チップを必要としないため、外部チップは除外されません。tcphy および u2phy ノードの extcon 属性を構成し、Linux-4.4/4.19 カーネルで USB コントローラー 親ノード usbdrd3 を Linux-4.4/4.19 カーネルで設定しないでください。 Linux-4.4/4.19 カーネル内の USB コントローラーの "dr_mode" 属性は、"host" として構成されるべきだ。Linux-4.4/4.19 カーネルの u2phy ノードでは、"phy-supply" 属性(オプション、USB VBUS 出力 5V を制御するために使用される)を設定し、Linux-5.10 ソフトウェア構成 DTS ノート: Type-C コントローラチップ (例: Type-C コントローラ チップのノードを構成しない Type-A USB 3.1 が外部チップを必要としないため、FUSB302/HUSB311)は外部チップを必要としません。Linux-5.10 カーネルの tcphy ノードの "orientation-switch" と関連する属性は構成しないでください。 Linux-5.10 カーネルの USB コントローラーの子ノード usbdrd_dwc3_0 の "extcon" 属性も、Linux-5.10 カーネル内の USB コントローラーの "dr_mode" 属性は "host" として設定する必要があります。Linux-5.10 カーネルの u2phy ノードでは、"phy-supply" 属性を構成します(オプションで、USB VBUS 出力 5V" を制御するために使用されます)。 Type-C1 を Type-A USB 3.1 ホストインターフェースの設定に取り込む RK3399 IND EVB プラットフォームの例: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
/* Enable Type-C1 USB3.1 PHY */
&tcphy1 {
        /* Do not configure extcon attribute */
        status = "okay";
};

/* Enable Type-C1 USB2.0 PHY */
&u2phy1 {
        status = "okay";
        /* Do not configure extcon attribute */

        u2phy1_otg: otg-port {
                status = "okay";
                /* phy-supply attribute is optional */
        };
};

/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_1 {
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_1 {
        dr_mode = "host"; /* Configure dr_mode as host, indicating support only for Host
only mode */
        status = "okay";
        /* Do not configure extcon attribute, nor usb-role-switch and its related attributes
*/
};
```

#### 4.4.3 Type-C to Type-A USB 2.0 OTG DTS 設定 {#443-type-c-to-type-a-usb-20-otg-dts-configuration}

Type-C to Type-A USB 2.0 OTG ソリューションは、通常、RK3399 プラットフォームの Type-C0 USB に適用されます。これは、Type-C の単純バージョンを Type-A USB 3.1 OTG に見なすことができ、Type-A USB 2.0 OTG のみに対応しています。 システム ブートの後、USB コントローラーは OTG モードか装置モードにデフォルトで、そして自動的に装置/ホスト モードの間で転換しません。 設計が起動後にホスト機能にデフォルトでUSBを要求する場合、アプリケーションレイヤーは、カーネルが提供するインターフェイスを介してUSBコントローラーをホストモードに積極的に設定する必要があります。 OTGモードのソフトウェア切り替えについては、RK3399 USB OTGモード切換コマンドを参照してください。 ハードウェア設計の推奨事項: VBUS は、常に GPIO/PMIC を介して電源または制御されるように設計することができ、セクション USB ホスト VBUS 制御方法を参照してください。Type-C の 3 つの電源がオフになっていると、タイプ C の電力消費を減らす必要があります。 DTSのソフトウェア構成については、Type-C から Type-A USB 3.1 OTG DTS の設定を参照し、さらには特別な注意を払ってください。

1. tcphy ノードを無効にします。

2. USB コントローラーノードは、「dr_mode」プロパティ、 "maximum-speed" プロパティ、および "phys" プロパティーを設定する必要があります。 Type-C0 USB 設定を Type-C から Type-A USB 2.0 OTG (GPIO3_PC6 で制御される USB VBUS) に例として取得します。

```text
/* Configure VBUS gpio regulator for OTG USB Host mode control of VBUS 5V output */
vcc_otg_vbus: otg-vbus-regulator {
                compatible = "regulator-fixed";
                gpio = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
                pinctrl-names = "default";
                pinctrl-0 = <&otg_vbus_drv>;
                regulator-name = "vcc_otg_vbus";
                regulator-min-microvolt = <5000000>;
                regulator-max-microvolt = <5000000>;
                enable-active-high;
};

&pinctrl {
        usb {
                otg_vbus_drv: otg-vbus-drv { /* Configure VBUS gpio pinctrl */
                        rockchip,pins = <3 RK_PC6 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Disable Type-C0 USB3.1 PHY */
&tcphy0 {
        status = "disabled";
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        /* Do not configure extcon properties */
        status = "okay";

        u2phy0_otg: otg-port {
                vbus-supply = <&vcc_otg_vbus>; /* Optional configuration for PHY driver
control of OTG VBUS output 5V */
                status = "okay";
        };
};

/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        /* Do not configure parent node's extcon properties */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* For supporting OTG device/host mode switching */
        maximum-speed = “high-speed”; /* maximum-speed property configured as high-speed */
        phys = <&u2phy0_otg>; /* phys property only references USB2 PHY node */
        phy-names = "usb2-phy";
        extcon = <&u2phy0>; /* Optional configuration, only used for Linux-4.19/5.10 support
software switching OTG mode */
        status = "okay";
};
```

#### 4.4.4 USB 2.0 ホストオンのみ DTS 構成タイプ C から Type-A {#444-usb-20-host-only-dts-configuration-for-type-c-to-type-a}

Type-C から Type-A への USB 2.0 ホスト専用ソリューションには、システムに入った後、ホスト機能のみをサポートし、デバイス機能をサポートしていませんが、ファームウェアのフラッシュにも対応できます。 実際の製品では、少なくともUSBデバイスADB機能が通常必要とされていることを考えると、このスキームは実際の製品であまり一般的に使われません。 ハードウェア設計の推奨事項:対応するUSB VBUS 5Vは、GPIOによって一定の供給または制御することができ、Type-Cの3つの電源がオフになっていると、タイプC PHYの消費電力を削減する必要があります。 ソフトウエア構成DTSの検討のためのType-CへのタイプCのためのUSB 3.1 OTG DTS構成を参照して下さい、付加的に特別な注意を払って下さい:

1. tcphy ノードを無効にします。

2. USB コントローラーノードは、"dr_mode" プロパティ、 "maximum-speed" プロパティ、および "phys" プロパティーを設定する必要があります。Type-C0 USB 設定を Type-C から Type-A USB 2.0 ホスト専用 (一定の電源として設計された USB VBUS で) に例として取得します。

```text
/* Disable Type-C0 USB3.1 PHY */
&tcphy0 {
        status = "disabled";
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        /* Do not configure the extcon property */
        status = "okay";

        u2phy0_otg: otg-port {
                /* The vbus-supply property is an optional configuration, not needed for
constant VBUS supply designs */
                status = "okay";
        };
};

/* Enable the parent node of Type-C0 USB3.1 controller */
&usbdrd3_0 {
        /* Do not configure the extcon property of the parent node */
        status = "okay";
};

/* Enable the child node of Type-C0 USB3.1 controller */
&usbdrd_dwc3_0 {
        dr_mode = "host"; /* Used to support OTG device/host mode switching */
        maximum-speed = “high-speed”; /* Configure the maximum-speed property as high-speed
*/
        phys = <&u2phy0_otg>; /* The phys property only references the USB2 PHY node */
        phy-names = "usb2-phy";
        /* The extcon property does not need to be configured, as OTG mode switching
functionality is not required */
        status = "okay";
};
```

### 4.5 マイクロUSB DTS構成へのCのタイプC {#45-type-c-to-micro-usb-dts-configuration}

#### 4.5.1 マイクロUSB 3.1 OTGモードDTSの構成へのタイプC {#451-type-c-to-micro-usb-31-otg-mode-dts-configuration}

マイクロUSB 3.1インターフェイスは外的なタイプCのコントローラーの破片のための必要性なしでOTGケーブルおよびソフトウェア自動切換えのハードウェア自動検出を、支えます。 そのため、Type-Cインタフェースと比較して、マイクロUSB 3.1インターフェースのハードウェア設計コストが下がります。 しかし、タイプCと比較してマイクロUSB 3.1インタフェースの大型サイズが大きいため、ほとんどの組込み機器の設計に集中していないため、実際の製品では限られた使用量での使用が制限されています。 ハードウェア設計の推奨事項:対応するUSB VBUS 5VはGPIOによって制御されます;RK3399 TYPEC0_IDは、IDピン電圧の変化を検出し、OTGモードを切り替えるためにマイクロUSB 3.1インターフェイスのIDピンに接続されています。 Type-C から Micro USB 3.1 OTG モード DTS の設定は Type-C と Type-A USB に本質的に同じです

3.1 OTG DTS 構成、および 3 つの主要な相違:

1. Linux-4.4 カーネル USB コントローラーの親ノード usbdrd3 では、extcon プロパティは以下のように設定する必要があります。

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>; /* Only used for Linux-4.4 OTG mode switching */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Used to support OTG device/host mode */
        status = "okay";
};
```

2. Linux-4.19/5.10 カーネル USB コントローラーの子ノード usbdrd_dwc3 では、extcon プロパティは以下のように設定する必要があります。

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Used to support OTG device/host mode */
        extcon = <&u2phy0>; /* Only used for Linux-4.19/5.10 OTG mode switching */
        status = "okay";
};
```

3. u2phy0_otgノードでは、VBUS 5Vの切り替えを制御するために使用される「vbus-supply」プロパティが必要です。

#### 4.5.2 マイクロUSB 2.0 OTGモードDTSの構成へのタイプC {#452-type-c-to-micro-usb-20-otg-mode-dts-configuration}

マイクロ USB 2.0 インターフェイスは、外部の Type-C コントローラーチップを必要としない OTG デバイス/ホストモード間の OTG ケーブルおよびソフトウェア自動切換えのハードウェア自動検出をサポートできます。 そのため、Type-Cインタフェースと比較して、マイクロUSB 2.0インターフェースのハードウェア設計コストが下がりますが、最大速度はUSB 2.0 480Mbpsのみに対応しています。 ハードウェア設計の推奨事項:対応するUSB VBUS 5VはGPIOによって制御されます;RK3399 TYPEC0_IDはIDピン電圧の変化を検出し、OTGモードを転換するためにマイクロUSB 2.0インターフェイスのIDピンに接続されます;タイプCの3つの電源はタイプC PHYのパワー消費を減らすためにオフにされるべきです。 Type-C から Micro USB 2.0 OTG モードへの DTS 構成は Type-C と Type-A USB に本質的に同じです

2.0 OTG DTS の構成は、3 つの主要な相違と、:

1. Linux-4.4 カーネル USB コントローラーの親ノード usbdrd3 では、以下のように extcon プロパティを設定する必要があります。

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>; /* Only used for Linux-4.4 OTG mode switching */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* For supporting OTG device/host mode switching */
        maximum-speed = “high-speed”; /* The maximum-speed property is configured as
high-speed */
        phys = <&u2phy0_otg>; /* The phys property only references the USB2 PHY node
*/
        phy-names = "usb2-phy";
        status = "okay";
};
```

2. Linux-4.19/5.10 カーネル USB コントローラーの子ノード usbdrd_dwc3 では、extcon プロパティは

下記のように構成される:

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* For supporting OTG device/host mode switching */
        maximum-speed = “high-speed”; /* The maximum-speed property is configured as
high-speed */
        phys = <&u2phy0_otg>; /* The phys property only references the USB2 PHY node
*/
        phy-names = "usb2-phy";
        extcon = <&u2phy0>; /* Only used for Linux-4.19/5.10 OTG mode switching */
        status = "okay";
};
```

3. u2phy0_otgノードでは、VBUS 5Vのオン/オフを制御するための「vbus-supply」プロパティが必要です。

### 4.6 Type-A USB 2.0 ホスト DTS 構成 {#46-type-a-usb-20-host-dts-configuration}

RK3399は2つのUSB2.0ホスト・インタフェースを、EHCI&amp;OHCI USB2.0のコントローラーに対応する支えます。 Type-C インターフェイスのさまざまなハードウェア設計ソリューションと比較して、USB2.0 ホストインターフェースは、一般的に 1 つの設計ソリューションしかなく、タイプ A USB2.0 ホストインターフェースと、コントローラ DTS 構成および PHY DTS 設定を含む対応する DTS 構成が 1 つだけあります。 実際のスキームでは、開発者は、対応するUSB2.0コントローラーノードとPHYノードを有効にするために、ハードウェア回路設計とセクションUSBチップレベルのDTSI Configuration Table 4-1を参照し、正しくPHYノードの「phy-supply」属性を設定する必要があります。 VBUS 5V 出力の PHY ドライバー制御に用いられる属性です。 Rockchipプラットフォームは、複数のVBUS制御方法をサポートしています。 セクションUSBホストVBUS制御方法を参照してください。 Type-A USB 2.0 ホスト DTS の設定は、異なるカーネルバージョンの同じです。 USB20_HOST0 IND EVB の RK3399 インターフェイスを例に挙げる: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
rk809: pmic@20 {
        ....
        regulators {
                vcc5v0_usb: SWITCH_REG1 { /* Configure USB VBUS regulator */
                        regulator-always-on;
                        regulator-boot-on;
                        regulator-name = "vcc5v0_usb";
                        regulator-state-mem {
                                regulator-on-in-suspend;
                        };
                };
        };
};

&usb_host0_ehci { /* Enable USB2.0 EHCI Controller, supporting USB2.0 only */
        status = "okay";
};

&usb_host0_ohci { /* Enable USB2.0 OHCI Controller, supporting USB1.1/1.0 */
        status = "okay";
};

&u2phy0 {
        status = "okay";

        u2phy0_host: host-port {
                phy-supply = <&vcc5v0_usb>; /* Used for PHY driver control of USB VBUS
output 5V */
                status = "okay";
        };
};
```

注: PHY ドライバー制御用 PHY ドライバー制御用として、PHY 自体の電源制御には使用していません。

## 5. .. RK3399 USB 3.1 USB 2.0 への強制 {#5-rk3399-usb-31-forcing-to-usb-20}

この機能はUSB 3.0 Tx/Rxと接続したときにUSB 2.0の速度で動作するようにUSBを強制する機能を示します。 このアプリケーションシナリオは、ハードウェア設計の問題がUSB 3.0を誤動作またはUSB 3.0の機能が無効にする必要がある特定のシナリオで、USB 2.0のサポートのみを必要とする場合に一般的に使用されます。 標準機能ではないため、SDK ドライバーはデフォルトではサポートしていません。 Rockchipは、このような要件を持つ顧客のための別のパッチの形でこの機能を解放します。 こちらの機能が必要な場合は、Rockchip社のRedmineプラットフォームへリクエストをお送りください。

## 6. .. RK3399 USB OTGモード切替コマンド {#6-rk3399-usb-otg-mode-switching-commands}

RK3399 SDKは、USBメモリのOTG IDピンレベルやType-Cインタフェースに関係なく、ホストモードまたは周辺モードに切り替えるUSB OTGをサポートしました。 Linux-4.4 USB OTG モード スイッチング コマンド 古いインタフェースの使用方法:

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb@fe800000/rk_usb_force_mode
#2.Force peripheral mode
  echo peripheral > /sys/kernel/debug/usb@fe800000/rk_usb_force_mode
```

新しいインターフェイス使用法方法:

```text
#1.Force host mode
  echo host > /sys/devices/platform/usb0/dwc3_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/usb0/dwc3_mode
```

Linux-4.19/5.10 USB OTGモード 切り替えコマンド (Legacy)

```text
#1.Force host mode
  echo host > /sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
```

Linux-5.10 カーネルの新しい切り替えコマンド

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fe800000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fe800000.usb/mode
```

注:

1. OTGモードの切り替えコマンドは、RK3399 Type-C0 USB コントローラーのみに使用できます。 開発者がType-C1をOTG(推奨しない)として使用する必要がある場合は、単にType-C1に対応するUSBノードで切り替えコマンドにUSBノード名を置き換えてください。

2. Linux-5.10 カーネルに追加された新しい切り替えコマンドは、古い切り替えコマンドの使用制限を解決できます(USB DTS の正しい構成と、Type-C インターフェイスではないハードウェア回路設計のみのアプリケーション性に依存します)。

## 7. . RK3399 USB DTS構成の考察 {#7-rk3399-usb-dts-configuration-considerations}

### 7.1 Linux-4.4との間のUSB 3.0 DTS構成の違い {#71-differences-in-usb-30-dts-configuration-between-linux-44-and}

Linux-4.19 の特長

Linux-4.19 の USB DWC3 コントローラードライバーは Linux-4.4 と比較して大幅にアップグレードされ、USB DWC3 対応する DTS 設定に変更が加えられました。 Linux-4.4 および Linux-4.19 の DWC3 DTS の主な違いは次のとおりです。

1. DWC3の「パワードメイン」、「レシート」、「エクセコン」プロパティには、異なる参照場所があります。 Linux-4.4 カーネルでは、これらの 3 つのプロパティは、Linux-4.19 カーネルの一方、DWC3 コントローラー (usbdrd3) の親ノードに置かれ、これらの 3 つのプロパティは、DWC3 コントローラ (usbdrd_dwc3) の子ノードに移動しました。

2. Type-C を Type-A USB DTS に構成する場合、Linux-4.19 カーネルは、USB コントローラーの子ノード (usbdrd_dwc3) にある「extcon」プロパティ構成を追加して、OTG モードのソフトウェア切り替えをサポートするようにします。これは Linux-4.4 カーネルでは要求されません。

### 7.2 Linux-5.10 間の Type-C DTS 構成の違い {#72-differences-in-type-c-dts-configurations-between-linux-510}

以前のカーネル

Linux-5.10 の Type-C ドライバーは、以前のカーネルと比較して、コントローラードライバの大きな違いをもたらす、新しい TCPM フレームワークを採用しています。 その結果、DTS の設定も異なります。 TCPMは、以前のカーネルのextcon通信とは異なり、コールバック機構を使用してUSB PHY/Controllerと通信します。 DTS の設定の主な違いは以下の通りです。

1. Type-C コントローラーチップ(例、FUSB302)は、usb-role-switch と関連付けるポートサブノードを追加しました。

2. Type-C コントローラーチップ(例、FUSB302)は、Type-C データロール、パワー ロール、シンク・プド、ソース・プド、およびalt モード関連情報を説明するコネクタサブノードを追加しました。 詳細は、Linux-5.10 Type-C USB 3.1&amp;DP のフル機能DTS Configuration[FUSB302]を参照してください。

### 7.3 Linux USB DTSの重要な属性 {#73-important-attributes-of-linux-usb-dts}

1. USB コントローラーの "usb-role-switch" は、標準 Type-C インターフェイス (PD コントローラーチップ付き) にのみ使用され、dr_mode = "otg" と組み合わせて使用する必要があります。 dr_mode プロパティが "host" として設定されている場合、 "usb-role-switch" 属性も削除されなければ、異常な DP 機能を引き起こす可能性があります。

2. USB2 PHYの「vbus-supply」および「phy-supply」の特性は両方5VのVBUSの出力を制御するのに使用されています、それらは異なった使用法があります。VBUSの動的転換を支えるOTGの港のために「vbus-supply」が使用されます。 「phy-supply」はUSB2 HOSTの港、 そしてVBUS 5Vはシステムが動力をあげた後常にあります;

3. "extcon" 属性の主要関数の 1 つが、OTG モードを動的に切り替えることです。 Linux の

4.19 カーネルは、USB コントローラーのサブノード(usbdrd_dwc3)で「extcon」属性設定を追加して、OTG モードのソフトウェア切り替えをサポートする必要があります。

4. USB3.1 が USB2.0 に強制されると、次の 2 つの USB コントローラーの属性が追加される必要があります。

```text
"snps,usb2-lpm-disable"   /* Compatible with USB drives that do not support U2 LPM */
"snps,dis_u2_susphy_quirk" /* Disable the USB controller's automatic suspend of usb2
phy functionality */
```

### 7.4 型C1でOTGモードをサポートするための方法 {#74-method-for-supporting-otg-mode-on-type-c1}

セクションでは、RK3399 Type-C USB 利用ノートでは、カーネルUSB Gadget ドライバーフレームワークが 1 つの USB コントローラーをデバイス機能としてサポートしているため、デフォルトでは RK3399 SDK が OTG モードで Type-C0 を使用して USB 周辺関数をサポートしていると述べています。 実際の製品では、タイプC1は、アプリケーション要件に基づいてUSB周辺機能をサポートするOTGモードとして設定できます。 注意:

1. ハードウェア設計では、TYPEC1_U2VBUSDETはUSBインターフェイスのVBUSピンに接続する必要があります。そうでなければ、OTG1装置機能は正しく使用できません。

2. ファームウェアのダウンロードは、Type-C0 インターフェイスを使用し、変更できません。

3. デュアルタイプC USB OTGソリューションは、まだサポートされていません。 そのため、Type-C1 OTGモードをサポートしたい場合は、対応するUSBコントローラーノードの「dr_mode」属性を「ホスト」に設定してください。 Linux-4.4/4.19 タイプC1 OTG DTSの修正方法:

```text
&usbdrd_dwc3_0 {
        status = "okay";
        dr_mode = "host";  /* Configure Type-C0 USB controller as host mode */
        extcon = <&fusb1>; /* Note: The extcon property should be configured according to
the actual hardware circuit design */
};

&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* Configure Type-C1 USB controller as OTG mode */
        extcon = <&fusb1>; /* Note: The extcon property should be configured according to
the actual hardware circuit design */
};
```

Linux-5.10 Type-C1 OTG DTS 変更方法:

```text
&usbdrd_dwc3_0 {
        status = "okay";
        /delete-property/ usb-role-switch; /* The usb-role-switch property needs to be
deleted, otherwise it will cause DP anomalies */
        dr_mode = "host";  /* Configure Type-C0 USB controller as host mode */
};

&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* Configure Type-C1 USB controller as OTG mode */
        usb-role-switch;  /* Configure Type-C related properties */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_1_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc1_role_sw>;
                };
        };
};
```

## 8. . USBホストVBUSの制御方法 {#8-control-methods-for-usb-host-vbus}

RK3399プラットフォーム上のUSB VBUS電源用のハードウェア回路設計には、主に3つのスキームが含まれています。

1. GPIOを使用して、VBUS 5V電源電圧を出力する電力規制チップを制御する。 VBUS GPIO制御は、Rockchipプラットフォーム用の一般的なソリューションであり、Type-C USBインタフェース、Type-A USBインタフェース、マイクロUSBインターフェイスなどに使用できます。 異なるインタフェースは、以下の通り、異なるDTS構成スキームに対応しています。 (1) VBUS GPIO DTSの Type-C USB インターフェイスの設定については、Type-C USB 3.1/DP 機能 DTS 設定を参照してください。 (2) VBUS GPIO DTS の Type-A USB インターフェースの設定については、Type-C から Type-A USB のみ DTS 構成を参照して下さい。 (3) マイクロ USB インターフェイスの VBUS GPIO DTS 構成のため、 設定は、Type-C から Micro USB DTS の設定を参照してください。

2. PMIC(RK817/RK818など)を使用してVBUS 5Vの電源電圧を出力します。 (1) PMICが使用した場合にはRK8xx (RK809を除く)、DTSはVBUS属性を設定する必要はありません。 設定されている場合、VBUS の電源が異常な状態になります。 この方式では、ドライバーはVBUS電源を制御するためにPMICドライバにEXTCON_USB_VBUS_EN通知を送信します。 (2) PMICが他のベンダーからチップを使用している場合は、drivers/power/rk818_charger.cでドライバの実装を参照して、EXTCON_USB_VBUS_EN通知ロジックを受信してください。 (3) PMICがRK809を使用した場合、このPMICはVBUS出力5V電源機能のみと充電機能がないため、VBUSが使用している場合 EXTCON_USB_VBUS_EN通知の送信方法の使用には適していません。 代わりに、USB2 PHYノードの「vbus-supply」として設定する必要があります。USB2 PHYはRK809 VBUSスイッチを制御する。 参照構成は次の通りです:

```text
rk809: pmic@20 {
        regulators {
                vcc5v0_host: SWITCH_REG1 {
                        regulator-name = "vcc5v0_host";
                };
        };
};
&u2phy {
        status = "okay";
        u2phy_host: host-port {
                status = "okay";
        };
        u2phy_otg: otg-port {
                vbus-supply = <&vcc5v0_host>;
                status = "okay";
        };
};
```

3. 電源をオンにした後、ハードウェアは、一般的にUSBホストインターフェースに使用されるソフトウェア制御の必要性のないVbus 5V電源電圧を直接出力します。

## 9. . タイプCコントローラーチップサポートリスト {#9-type-c-controller-chip-support-list}

表9-1 タイプCのコントローラーの破片サポート リスト

| タイプCのコントローラーの破片 モデル | Linux-4.4 の | Linux-4.19 の特長 | Linux-5.10 | 説明 |
| --- | --- | --- | --- | --- |
| FUSB302 | サポートされています | サポートされています | サポートされています | RKプラットフォームで最も一般的に使用される |
| ET7301B | サポートされています | サポートされています | サポートされています | FUSB302note1のハードウェアおよびソフトウェアと十分に互換性がある |
| ET7303 | サポートされていません | サポートされています | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはRT1711note2に非常に類似しました |
| HUSB311 | サポートされていません | サポートされています | サポートされています | FUSB302と互換性のあるハードウェアを優先的に使用することをお勧めしますが、ソフトウェアドライバは互換性ノート3ではありません |
| RT1711H | サポートされていません | サポートされています | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはET7303note4に非常に類似しました |
| ANX7411 | サポートされていません | サポートされていません | デバッグ | RK3588 の進歩の適応 |
| WUSB3801 | SDK は、一部のプロジェクトで使用されていません | サポートされていません | サポートされていません | 単一線通信機構、高い誤差率、安定した通信を保証することができない習慣。 |

注意1. Linux-4.4 は TCPM ソフトウェアフレームワークをサポートしていません。そのため、FUSB302/ET7301B のみ対応可能です。 ハードウェアやソフトウェアを変更することなく、直接交換できます。

Linux-4.19/5.10 は TCPCI 標準に基づいて設計されたすべての Type-C コントローラーチップと、TCPM ソフトウェアフレームワークおよび TCPCI プロトコルをサポート (例: ET7303/HUSB311/RT1711H)。注2。 小さなパッケージET7303(元の工場が現在大型パッケージを提供していないことが理解されています)は、RKプラットフォームで検証されています。 カーネルは、CONFIG_TYPEC_ET7303を別々に有効化し、詳細なDTS設定は、セクションLinux-4.19タイプC USB 3.1&amp;DPフル機能DTS構成[HUSB311]とLinux-5.10タイプC USB 3.1&amp;DPフル機能DTS構成[HUSB311]を参照してください。 I2C デバイスは HUSB311 と ET7303 のアドレスが 0x4E なので、DTS の設定は基本的に同じで、ノード名と互換性のある = "etek,et7303" 属性を変更する必要があります。注3. RK3399の掘削機FUSB302回路の設計はHUSB311のために適しておらず、飛行ワイヤーを要求します。 RK3399 IND ボード上の FUSB302 は、HUSB311 と直接交換することができます。 カーネルは、CONFIG_TYPEC_HUSB311を別々に使用し、詳細なDTS構成は、セクションLinux-4.19タイプC USB 3.1&amp;DPフル機能DTS構成[HUSB311]とLinux-5.10タイプC USB 3.1&amp;DPフル機能DTS構成[HUSB311]を参照してください。注4. RT1711HはFUSB302/ET7303と互換性があるハードウェアであり、ソフトウェア ドライバーはET7303に非常に類似しています。 カーネルはCONFIG_TYPEC_RT1711Hを別々に有効化し、DTSの設定は基本的にHUSB311/ET7303と同じで、I2Cデバイスは0x4Eである両方をアドレスします。ノード名と互換性のある= "richtek,rt1711h"の属性を変更する必要があります。

## 日 時 参照文書 {#10-reference-documents}

1. kernel/Documentation/devicetree/bindings/usb/generic.txt

2. kernel/Documentation/devicetree/bindings/usb/dwc3.txt

3. カーネル/ドキュメント/デバイスツリー/バインド/usb/rockchip、dwc3.txt

4. kernel/Documentation/devicetree/bindings/usb/usb-ehci.txt

5. kernel/Documentation/devicetree/bindings/usb/usb-ohci.txt

6. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-typec.txt

7. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb2.txt

8. カーネル/ドキュメント/デバイスツリー/バインド/コネクタ/usb-connector.yaml

9. カーネル/ドキュメント/デバイスツリー/バインド/usb/fcs、fusb302.txt

{% endraw %}
